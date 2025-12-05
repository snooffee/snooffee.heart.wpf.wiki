✔ **Read shapes from DB**

✔ **Switch by ShapeType**

✔ **Call your existing drawing methods** (`Line(viewer, batch)`, `Circle(viewer, batch)`, etc.)

✔ **Plot everything back onto the OCCT viewer**

# ✅ 1. Database → Viewer Method

### ➜ `LoadDxfFromDatabaseAndPlotAsync(string title)`

```csharp
public async Task LoadDxfFromDatabaseAndPlotAsync(string title)
{
    if (viewer == null || viewer.NativeHandle == IntPtr.Zero)
        return;

    // ======================================
    // 1) Read DB
    // ======================================
    var data = await NpgsqlHelper.QueryAsync<CadDataModel>(
        "SELECT * FROM CadTable WHERE Title = @title",
        new { title });

    if (data == null || data.Count == 0)
        return;

    // ======================================
    // 2) Clear Viewer
    // ======================================
    ClearAllShapes(viewer.NativeHandle);
    _dxfShapeDict.Clear();

    // ======================================
    // 3) Group by ShapeType
    //    ⚠ Efficient for batch drawing
    // ======================================

    // ----- LINES -----
    var lines = data.Where(x => x.ShapeType == "LINE")
                    .Select(x => (x.Start_x, x.Start_y, x.End_x, x.End_y, (int)x.Color))
                    .ToList();

    if (lines.Count > 0)
        await Line(viewer, lines);


    // ----- CIRCLES -----
    var circles = data.Where(x => x.ShapeType == "CIRCLE")
                      .Select(x => (x.Start_x, x.Start_y, x.Radius, (int)x.Color))
                      .ToList();

    if (circles.Count > 0)
        await Circle(viewer, circles);


    // ----- ARCS -----
    var arcs = data.Where(x => x.ShapeType == "ARC")
                   .Select(x => (x.Start_x, x.Start_y, x.Radius, x.StartAngle, x.EndAngle, (int)x.Color))
                   .ToList();

    if (arcs.Count > 0)
        await Arc(viewer, arcs);


    // ----- POINTS -----
    var points = data.Where(x => x.ShapeType == "POINT")
                     .Select(x => (x.Start_x, x.Start_y, (int)x.Color))
                     .ToList();

    if (points.Count > 0)
        await Point(viewer, points);



    // ======================================
    // 4) Decode JSON shapes
    // ======================================

    // ---------- LWPOLYLINE ----------
    foreach (var m in data.Where(x => x.ShapeType == "LWPOLYLINE"))
    {
        var payload = JsonSerializer.Deserialize<LwPolylinePayload>(m.Text);

        var vertexList = payload.vertices
            .Select(v => (v.x, v.y, 0.0, v.bulge, (int)m.Color))
            .ToList();

        await LwPolyline(viewer, vertexList, payload.closed);
    }


    // ---------- POLYLINE ----------
    foreach (var m in data.Where(x => x.ShapeType == "POLYLINE"))
    {
        var payload = JsonSerializer.Deserialize<PolylinePayload>(m.Text);

        var vertexList = payload.vertices
            .Select(v => (v.x, v.y, v.z, false, (int)v.color))
            .ToList();

        await Polyline(viewer, vertexList, payload.closed);
    }


    // ---------- SPLINE ----------
    foreach (var m in data.Where(x => x.ShapeType == "SPLINE"))
    {
        var control = JsonSerializer.Deserialize<List<Point3>>(m.SplineControlPoints);
        await Spline(viewer, control.Select(p => (p.x, p.y, p.z)).ToList(), (int)m.Color, m.SplineDegree);
    }


    // ======================================
    // 5) Fit the camera
    // ======================================
    if (viewer.ViewPtr != IntPtr.Zero)
        ShapeDrawer.ResetView(viewer.NativeHandle);
}
```

---

# ✅ 2. JSON Payload Models

(put ANYWHERE in the same file or its own file)

```csharp
public class LwPolylinePayload
{
    public bool closed { get; set; }
    public List<LwVertex> vertices { get; set; }
}

public class LwVertex
{
    public double x { get; set; }
    public double y { get; set; }
    public double bulge { get; set; }
}

public class PolylinePayload
{
    public bool closed { get; set; }
    public List<PolylineVertex> vertices { get; set; }
}

public class PolylineVertex
{
    public double x { get; set; }
    public double y { get; set; }
    public double z { get; set; }
    public int color { get; set; }
}

public class Point3
{
    public double x { get; set; }
    public double y { get; set; }
    public double z { get; set; }
}
```

---

# 🔥 3. KeyUp to Trigger the Method
```csharp
panel.KeyUp += (_, e) => {
    char keyChar = e.KeyCode switch { Keys.A => 'A', Keys.B => 'B', Keys.C => 'C', Keys.D => 'D', Keys.E => 'E', Keys.F => 'F', Keys.H => 'H', Keys.I => 'I', Keys.K => 'K', Keys.L => 'L', Keys.M => 'M', Keys.O => 'O', Keys.P => 'P', Keys.R => 'R', Keys.S => 'S', Keys.T => 'T', Keys.U => 'U', Keys.Q => 'Q', Keys.W => 'W', Keys.Z => 'Z', Keys.Escape => (char)27, _ => '\0' };
    if (e.KeyCode == Keys.A) 
        ResetView(viewer.NativeHandle, 0, 0); 
    else OnKeyUp(viewer.NativeHandle, (sbyte)keyChar);

    if (e.KeyCode == Keys.J)
    {
        ReadDxfForm readDxfForm = new ReadDxfForm();
        var dxfHelper = new DxfHelper(viewer, readDxfForm.HostPanel, readDxfForm.loadingOverlay);
        dxfHelper.LoadDxfFromDatabaseAndPlotAsync("CAD");
    }
        
};
```

# 4. DxfHelper.cs 
```csharp
private EnvViewModel<CadDataModel> viewModel;
public async Task LoadDxfFromDatabaseAndPlotAsync(string title)
{
    if (viewer == null || viewer.NativeHandle == IntPtr.Zero)
        return;

    // ======================================
    // 1) Read DB
    // ======================================
    viewModel = new EnvViewModel<CadDataModel>(title);
    List<CadDataModel> data = await viewModel.LoadTempModelAsync((Expression<Func<CadDataModel, bool>>)(x => x.Title == title));

    if (data == null || data.Count == 0)
        return;

    // ======================================
    // 2) Clear Viewer
    // ======================================
    ClearAllShapes(viewer.NativeHandle);
    _dxfShapeDict.Clear();

    // ======================================
    // 3) Group by ShapeType
    //    ⚠ Efficient for batch drawing
    // ======================================

    // ----- LINES -----
    var lines = data
        .Where(x => x.Spec == "CAD")
        .Select(x =>
            (
                x.Start_x,
                x.Start_y,
                x.End_x,
                x.End_y,
                (int)x.Color,
                x.Type ?? "CONTINUOUS"
            )
        )
        .ToList();

    if (lines.Count > 0)
        await Line(viewer, lines);



    // ----- CIRCLES -----
    var circles = data.Where(x => x.ShapeType == "CIRCLE")
                      .Select(x => (x.Start_x, x.Start_y, x.Radius, (int)x.Color))
                      .ToList();

    //if (circles.Count > 0)await Circle(viewer, circles);


    // ----- ARCS -----
    var arcs = data.Where(x => x.ShapeType == "ARC")
                   .Select(x => (x.Start_x, x.Start_y, x.Radius, x.StartAngle, x.EndAngle, (int)x.Color))
                   .ToList();

    //if (arcs.Count > 0)await Arc(viewer, arcs);


    // ----- POINTS -----
    var points = data.Where(x => x.ShapeType == "POINT")
                     .Select(x => (x.Start_x, x.Start_y, (int)x.Color))
                     .ToList();

    if (points.Count > 0)
        await Point(viewer, points);



    // ======================================
    // 4) Decode JSON shapes
    // ======================================

    // ---------- LWPOLYLINE ----------
    foreach (var m in data.Where(x => x.ShapeType == "LWPOLYLINE"))
    {
        var payload = JsonSerializer.Deserialize<LwPolylinePayload>(m.Text);

        var vertexList = payload.vertices
            .Select(v => (v.x, v.y, 0.0, v.bulge, (int)m.Color))
            .ToList();

        await LwPolyline(viewer, vertexList, payload.closed);
    }


    // ---------- POLYLINE ----------
    //foreach (var m in data.Where(x => x.ShapeType == "POLYLINE"))
    //{
    //    var payload = JsonSerializer.Deserialize<PolylinePayload>(m.Text);

    //    var vertexList = payload.vertices
    //        .Select(v => (v.x, v.y, v.z, false, (int)v.color))
    //        .ToList();

    //    await Polyline(viewer, vertexList, payload.closed);
    //}


    // ---------- SPLINE ----------
    //foreach (var m in data.Where(x => x.ShapeType == "SPLINE"))
    //{
    //    var control = JsonSerializer.Deserialize<List<Point3>>(m.SplineControlPoints);
    //    await Spline(viewer, control.Select(p => (p.x, p.y, p.z)).ToList(), (int)m.Color, m.SplineDegree);
    //}


    // ======================================
    // 5) Fit the camera
    // ======================================
    if (viewer.ViewPtr != IntPtr.Zero)
        ShapeDrawer.ResetView(viewer.NativeHandle);
}


```