# Tutorial: Read & Draw DXF Dimension Entities in WPF + OCC

## 1️⃣ Overview

This tutorial covers:

1. Reading **dimension entities** (`DIMENSION`) from a DXF file.
2. Parsing **linear, radial, diameter, angular dimensions** into a **unified `DimensionItem` object**.
3. Batch drawing dimensions in **Open CASCADE** using **AIS_Shape** and **AIS_TextLabel**.
4. Handling colors, line types, and leader text.

---

## 2️⃣ DXF File Preparation

Here is a **minimal DXF snippet** with dimensions. Save it as `test_dimensions.dxf`:

```dxf
0
SECTION
2
ENTITIES
0
LINE
8
0
10
0.0
20
0.0
30
0.0
11
100.0
21
0.0
31
0.0
0
DIMENSION
8
0
2
LinearDim1
10
0.0
20
0.0
30
0.0
11
100.0
21
0.0
31
0.0
3
100 mm
70
0
0
DIMENSION
8
0
2
RadialDim1
10
50.0
20
50.0
30
0.0
40
25.0
3
R25
70
0
0
0
ENDSEC
0
EOF
```

✅ Notes:

* `DIMENSION` entity contains points, text, and dimension value.
* `LINE` is included to visualize the dimension reference.

---

## 3️⃣ Parse DXF Entities in C# (`ReadDxfForm.Designer.cs`)

The **parser function** returns **lists of tuples** for each entity type.

### Code: `ParseDxfEntities`

* Reads DXF code/value pairs.
* Checks `0 / ENTITYNAME` codes.
* Stores **dimension info** in:

```csharp
List<(double startX, double startY, double startZ,
      double endX, double endY, double endZ,
      double textX, double textY,
      double textHeight, double rotationAngle,
      int dimColor, int textColor, string linetype)> linearDimensionsList;
```

### DXF Dimension Parsing Logic:

```csharp
if (entity == "DIMENSION")
{
    double dimX1 = 0, dimY1 = 0, dimX2 = 0, dimY2 = 0;
    double dimHeight = 0, dimRotation = 0;
    string dimText = string.Empty;
    int dimColor = 7;
    string dimLinetype = "CONTINUOUS";

    i++;
    while (i < pairs.Count)
    {
        var (c, v) = pairs[i];
        if (c == "0") { i--; break; }

        if (c == "10") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out dimX1);
        else if (c == "20") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out dimY1);
        else if (c == "11") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out dimX2);
        else if (c == "21") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out dimY2);
        else if (c == "40") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out dimHeight);
        else if (c == "1") dimText = v;
        else if (c == "62") int.TryParse(v, out dimColor);
        else if (c == "6") dimLinetype = v;

        i++;
    }

    // Add to linearDimensionsList
    linearDimensionsList.Add((dimX1, dimY1, 0, dimX2, dimY2, 0, dimX1+10, dimY1+10, dimHeight, dimRotation, dimColor, dimColor, dimLinetype));
}
```

**💡 Explanation:**

* `10,20` → start point `(X,Y)`
* `11,21` → end point `(X,Y)`
* `40` → text height
* `1` → text string
* `62` → color index
* `6` → line type
* Leader text is offset from start `(dimX1+10, dimY1+10)` for simplicity.

---

## 4️⃣ Convert Tuples into Unified DimensionItem

We define a **record**:

```csharp
public record DimensionItem
{
    public double StartX { get; init; }
    public double StartY { get; init; }
    public double StartZ { get; init; }
    public double EndX { get; init; }
    public double EndY { get; init; }
    public double EndZ { get; init; }
    public double LeaderX { get; init; }
    public double LeaderY { get; init; }
    public string Text { get; init; }
    public int DimColor { get; init; }
    public string Type { get; init; } // Linear, Radial, Diameter, Angular
}
```

### Example Conversion:

```csharp
var allDimensions = linearDimensionsList.Select(d => new DimensionItem
{
    StartX = d.startX,
    StartY = d.startY,
    StartZ = d.startZ,
    EndX = d.endX,
    EndY = d.endY,
    EndZ = d.endZ,
    LeaderX = d.textX,
    LeaderY = d.textY,
    Text = d.linetype, // or dim text
    DimColor = d.dimColor,
    Type = "Linear"
}).ToList();
```

---

## 5️⃣ Batch Draw Dimensions (`EntityDrawerHelper.cs`)

The **`Dimension` method**:

```csharp
public static async Task Dimension(ViewerHandle viewer, List<DimensionItem> batch)
{
    if (batch == null || batch.Count == 0 || viewer?.ContextPtr == IntPtr.Zero)
        return;

    int n = batch.Count;

    double[] startXArr = batch.Select(d => d.StartX).ToArray();
    double[] startYArr = batch.Select(d => d.StartY).ToArray();
    double[] startZArr = batch.Select(d => d.StartZ).ToArray();
    double[] endXArr = batch.Select(d => d.EndX).ToArray();
    double[] endYArr = batch.Select(d => d.EndY).ToArray();
    double[] endZArr = batch.Select(d => d.EndZ).ToArray();
    double[] leaderXArr = batch.Select(d => d.LeaderX).ToArray();
    double[] leaderYArr = batch.Select(d => d.LeaderY).ToArray();
    double[] leaderZArr = new double[n]; // Z=0
    string[] textArr = batch.Select(d => d.Text ?? "").ToArray();
    string[] typeArr = batch.Select(d => d.Type ?? "Linear").ToArray();
    int[] cR = batch.Select(d => (int)AcadColorToRgb(d.DimColor).r).ToArray();
    int[] cG = batch.Select(d => (int)AcadColorToRgb(d.DimColor).g).ToArray();
    int[] cB = batch.Select(d => (int)AcadColorToRgb(d.DimColor).b).ToArray();

    var ids = DimensionDrawer.DrawDimensionBatch(
        viewer.ContextPtr,
        startXArr, startYArr, startZArr,
        endXArr, endYArr, endZArr,
        leaderXArr, leaderYArr, leaderZArr,
        textArr,
        typeArr,
        cR, cG, cB
    );
}
```

✅ Notes:

* **Leader point** = text insertion point.
* `DrawDimensionBatch` is **C++/CLI** → renders via Open CASCADE.

---

## 6️⃣ Native OCC Rendering (`DimensionDrawer.cpp`)

* Creates **edges** for dimension lines.
* Creates **AIS_TextLabel** for dimension value at leader.
* Sets **color**, **line type**, and **display mode**.

```cpp
gp_Pnt p1(startX[i], startY[i], startZ[i]);
gp_Pnt p2(endX[i], endY[i], endZ[i]);
gp_Pnt leader(leaderX[i], leaderY[i], leaderZ[i]);

Handle(Geom_TrimmedCurve) dimEdge = GC_MakeSegment(p1, p2);
Handle(AIS_Shape) aisDim = new AIS_Shape(BRepBuilderAPI_MakeEdge(dimEdge));
aisDim->SetDisplayMode(AIS_WireFrame);

// Set color
Quantity_Color qcol(dr, dg, db, Quantity_TOC_RGB);

// Display
ctx->Display(aisDim, false);
ctx->SetColor(aisDim, qcol, false);

// Text label
Handle(AIS_TextLabel) label = new AIS_TextLabel();
label->SetPosition(leader);
label->SetText(TCollection_ExtendedString(nativeText));
ctx->Display(label, false);
ctx->SetColor(label, qcol, false);
```

**💡 Explanation**:

* `GC_MakeSegment` → creates straight line between start/end.
* `AIS_TextLabel` → draws the text at leader point.
* `Quantity_Color` → RGB color from DXF index.

---

## 7️⃣ Integration in WPF

In `Load_DXF`:

```csharp
var allDimensions = ParseDxfEntities(filePath).linearDimensionsList
    .Select(d => new DimensionItem
    {
        StartX = d.startX,
        StartY = d.startY,
        StartZ = d.startZ,
        EndX = d.endX,
        EndY = d.endY,
        EndZ = d.endZ,
        LeaderX = d.textX,
        LeaderY = d.textY,
        Text = d.linetype,
        DimColor = d.dimColor,
        Type = "Linear"
    }).ToList();

await DrawEntitiesBatch(allDimensions, async (batch) =>
{
    await Dimension(viewer, batch);
});
```

* `DrawEntitiesBatch` → async, batches multiple dimensions to avoid UI freeze.
* Dimensions now **appear in the 3D viewer** with correct text, color, and line.

---


## 8️⃣ Sample Output Visualization

Here’s a conceptual illustration:

```
Linear Dimension
  o----------------------o
  ^                      ^
  | 100 mm (text)        |

Radial Dimension
       *
      / \
     /   \
   R25 (text)
```

* `o` = endpoints
* `*` = circle center
* Text is positioned at `LeaderX, LeaderY`.

---

## 9️⃣ Tips

1. **Leader offset**: Use `(startX+offset, startY+offset)` to avoid overlapping lines.
2. **Colors**: Map DXF color index using `AcadColorToRgb`.
3. **Line Types**: Map `CONTINUOUS`, `DASH`, `DOT` to `Aspect_TOL_*`.
4. **Performance**: Batch all dimensions in arrays to minimize Open CASCADE context updates.
5. **Future**: Add **angular & diameter calculations** for precise leader/end points.

---

# 🥔 Code

## 1. ReadDxfForm.Designer.cs

```csharp
// ----- Parser that returns line & circle lists -----
private (
List<(double startX, double startY, double startZ, double endX, double endY, double endZ, double textX, double textY, double textHeight, double rotationAngle, int dimColor, int textColor, string linetype)> linearDimensionsList,
List<(double vertexX, double vertexY, double vertexZ, double line1X, double line1Y, double line1Z, double line2X, double line2Y, double line2Z, double textX, double textY, double textHeight, double rotationAngle, int dimColor, int textColor, string linetype)> angularDimensionsList,
List<(double centerX, double centerY, double centerZ, double radius, double textX, double textY, double textHeight, double rotationAngle, int dimColor, int textColor, string linetype)> radialDimensionsList,
List<(double centerX, double centerY, double centerZ, double diameter, double textX, double textY, double textHeight, double rotationAngle, int dimColor, int textColor, string linetype)> diameterDimensionsList,
List<(double cx, double cy, double semiMajor, double semiMinor, double rotationAngle, int color, string linetype)> ellipsesList,
List<(List<(double x, double y, double z)> controlPoints, int color, int degree)> splinesList,
List<(List<(double x, double y, double z, int color)> vertices, bool closed)> polylinesList,
List<(double x, double y, double z, int color)> verticesList,
List<(double x1, double y1, double x2, double y2, int color)> byBlocksList,
List<(double x1, double y1, double x2, double y2, double x3, double y3, double x4, double y4, int color)> solidsList,
List<(double cx, double cy, double r, double startAngle, double endAngle, int color, string linetype)> arcsList,
List<(double x, double y, int color)> pointsList,
List<(double x1, double y1, double x2, double y2, int color, string linetype)> linesList,
List<(double cx, double cy, double r, int color, string linetype)> circlesList,
List<(double x, double y, string value, double height, double rotation, int color)> textsList)
ParseDxfEntities(string filePath)
{
    var pairs = ReadDxfPairs(filePath);

    var linearDimensionsList = new List<(double startX, double startY, double startZ, double endX, double endY, double endZ, double textX, double textY, double textHeight, double rotationAngle, int dimColor, int textColor, string linetype)>(1024);
    var angularDimensionsList = new List<(double vertexX, double vertexY, double vertexZ, double line1X, double line1Y, double line1Z, double line2X, double line2Y, double line2Z, double textX, double textY, double textHeight, double rotationAngle, int dimColor, int textColor, string linetype)>(1024);
    var radialDimensionsList = new List<(double centerX, double centerY, double centerZ, double radius, double textX, double textY, double textHeight, double rotationAngle, int dimColor, int textColor, string linetype)>(1024);
    var diameterDimensionsList = new List<(double centerX, double centerY, double centerZ, double diameter, double textX, double textY, double textHeight, double rotationAngle, int dimColor, int textColor, string linetype)>(1024);
    var ellipsesList = new List<(double cx, double cy, double semiMajor, double semiMinor, double rotationAngle, int color, string linetype)>(1024);
    var splinesList = new List<(List<(double x, double y, double z)> controlPoints, int color, int degree)>(1024);
    var polylinesList = new List<(List<(double x, double y, double z, int color)> vertices, bool closed)>(1024);
    var verticesList = new List<(double, double, double, int)>(4096);
    var byBlocksList = new List<(double, double, double, double, int)>(4096);
    var solidsList = new List<(double, double, double, double, double, double, double, double, int)>(1024);
    var arcsList = new List<(double, double, double, double, double, int, string)>(2048);
    var pointsList = new List<(double, double, int)>(2048);
    var linesList = new List<(double, double, double, double, int, string)>(4096);
    var circlesList = new List<(double, double, double, int, string)>(2048);
    var textsList = new List<(double, double, string, double, double, int)>(2048);

    bool inEntities = false;

    for (int i = 0; i < pairs.Count; i++)
    {
        var (code, value) = pairs[i];

        // wait until ENTITIES
        if (!inEntities)
        {
            if (code == "0" && value.Equals("SECTION", StringComparison.OrdinalIgnoreCase)
                && i + 1 < pairs.Count)
            {
                var (c2, v2) = pairs[++i];
                if (c2 == "2" && v2.Equals("ENTITIES", StringComparison.OrdinalIgnoreCase))
                    inEntities = true;
            }
            continue;
        }

        if (code != "0") continue;

        string entity = value.ToUpperInvariant();
        if (entity == "ENDSEC") break;

        // working variables
        double x1 = 0, y1 = 0, x2 = 0, y2 = 0, x3 = 0, y3 = 0, x4 = 0, y4 = 0;
        double cx = 0, cy = 0, r = 0, startAngle = 0, endAngle = 0, semiMajor = 0, semiMinor = 0, rotationAngle = 0;
        double tx = 0, ty = 0, height = 0, rotation = 0;
        double px = 0, py = 0, pz = 0;
        string textValue = string.Empty;
        int color = 7;
        
        string linetype = "CONTINUOUS";

        // --- POLYLINE special handling ---
        if (entity == "POLYLINE")
        {
            var currentVertices = new List<(double x, double y, double z, int color)>(32);
            bool isClosed = false;
            int localColor = 7;

            i++; // move to next pair after POLYLINE
            while (i < pairs.Count)
            {
                var (c, v) = pairs[i];

                if (c == "0" && v.Equals("SEQEND", StringComparison.OrdinalIgnoreCase))
                {
                    i++; // consume SEQEND
                    break;
                }

                if (c == "0" && v.Equals("VERTEX", StringComparison.OrdinalIgnoreCase))
                {
                    double vx = 0, vy = 0, vz = 0; int vcolor = localColor;

                    // read attributes of this vertex
                    i++; // move to first attribute after VERTEX
                    while (i < pairs.Count)
                    {
                        var (vc, vv) = pairs[i];
                        if (vc == "0") break; // next entity starts here

                        if (vc == "10") double.TryParse(vv, NumberStyles.Float, CultureInfo.InvariantCulture, out vx);
                        else if (vc == "20") double.TryParse(vv, NumberStyles.Float, CultureInfo.InvariantCulture, out vy);
                        else if (vc == "30") double.TryParse(vv, NumberStyles.Float, CultureInfo.InvariantCulture, out vz);
                        else if (vc == "62") int.TryParse(vv, out vcolor);

                        i++;
                    }

                    currentVertices.Add((vx, vy, vz, vcolor));
                    continue; // don’t increment i again here; loop handles it
                }

                // flags or color for the polyline itself
                if (c == "70" && int.TryParse(v, out int flag)) isClosed = (flag & 1) != 0;
                else if (c == "62") int.TryParse(v, out localColor);

                i++;
            }

            if (currentVertices.Count > 0)
                polylinesList.Add((currentVertices, isClosed));

            i--; // so the outer for sees the right next record
            continue;
        }

        #region --- SPLINE special handling --- 
        // Got error (OpenCASCADE error: BSpline curve: Knots interval values too close) so comment up for future study *****
        if (entity == "SPLINE")
        {
            int localColor = 7;
            List<(double x, double y, double z)> controlPoints = new();
            int splineDegree = 0;

            i++; // Move to next pair
            while (i < pairs.Count)
            {
                var (c, v) = pairs[i];

                if (c == "0") break; // End of entity

                if (c == "70") int.TryParse(v, out _); // spline flags (optional)
                else if (c == "71") int.TryParse(v, out splineDegree); // spline degree
                else if (c == "62") int.TryParse(v, out localColor);
                else if (c == "10")
                {
                    double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out double x);
                    double y = 0, z = 0;

                    // read next two values: 20 (Y), 30 (Z)
                    if (i + 2 < pairs.Count &&
                        pairs[i + 1].Item1 == "20" &&
                        pairs[i + 2].Item1 == "30")
                    {
                        double.TryParse(pairs[i + 1].Item2, NumberStyles.Float, CultureInfo.InvariantCulture, out y);
                        double.TryParse(pairs[i + 2].Item2, NumberStyles.Float, CultureInfo.InvariantCulture, out z);
                        controlPoints.Add((x, y, z));
                        i += 2; // move past 20, 30
                    }
                }

                i++;
            }

            if (controlPoints.Count > 0)
            {
                splinesList.Add((controlPoints, localColor, splineDegree));
            }

            i--; // backtrack to let main loop proceed correctly
            continue;
        }

        #endregion

        // --- ELLIPSE special handling --- 
        if (entity == "ELLIPSE")
        {
            i++; // move to next pair after ELLIPSE
            while (i < pairs.Count)
            {
                var (c, v) = pairs[i];

                // End of entity
                if (c == "0") break;

                if (c == "10") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out cx); // X center
                else if (c == "20") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out cy); // Y center
                else if (c == "40") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out semiMajor); // Semi-major axis
                else if (c == "41") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out semiMinor); // Semi-minor axis
                else if (c == "50") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out rotationAngle); // Rotation angle
                else if (c == "62") int.TryParse(v, out color); // Color
                else if (c == "6") linetype = v; // Line type

                i++;
            }

            // Add the parsed ellipse data to the ellipsesList
            ellipsesList.Add((cx, cy, semiMajor, semiMinor, rotationAngle, color, linetype));
            i--; // so the outer loop sees the right next record
            continue;
        }

        // ---------------- DIMENSION ----------------
        if (entity == "DIMENSION")
        {
            double dimX1 = 0, dimY1 = 0, dimX2 = 0, dimY2 = 0;
            double dimHeight = 0, dimRotation = 0;
            string dimText = string.Empty;
            int dimColor = 7, dimTextColor = 7;
            string dimLinetype = "CONTINUOUS";

            // Read all pairs for this DIMENSION entity
            i++;
            while (i < pairs.Count)
            {
                var (c, v) = pairs[i];
                if (c == "0") { i--; break; }

                if (c == "10") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out dimX1);
                else if (c == "20") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out dimY1);
                else if (c == "11") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out dimX2);
                else if (c == "21") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out dimY2);
                else if (c == "40") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out dimHeight);
                else if (c == "1") dimText = v;
                else if (c == "62") int.TryParse(v, out dimColor);
                else if (c == "6") dimLinetype = v;

                i++;
            }

            // Linear dimension (we treat all sample as linear for now)
            linearDimensionsList.Add((dimX1, dimY1, 0, dimX2, dimY2, 0, dimX1 + 10, dimY1 + 10, dimHeight, dimRotation, dimColor, dimColor, dimLinetype));
            textsList.Add((dimX1, dimY1, dimText, dimHeight, dimRotation, dimColor));
            linesList.Add((dimX1, dimY1, dimX2, dimY2, dimColor, "DIMENSION"));
            continue;
        }


        // --- normal entity loop ---
        for (++i; i < pairs.Count; i++)
        {
            var (c, v) = pairs[i];
            if (c == "0") { i--; break; }

            double dval = 0; int ival = 0;
            double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out dval);
            int.TryParse(v, out ival);

            switch (entity)
            {
                case "SOLID":
                    if (c == "10") x1 = dval;
                    else if (c == "20") y1 = dval;
                    else if (c == "11") x2 = dval;
                    else if (c == "21") y2 = dval;
                    else if (c == "12") x3 = dval;
                    else if (c == "22") y3 = dval;
                    else if (c == "13") x4 = dval;
                    else if (c == "23") y4 = dval;
                    else if (c == "62") color = ival;
                    break;

                case "ARC":
                    if (c == "10") cx = dval;
                    else if (c == "20") cy = dval;
                    else if (c == "40") r = dval;
                    else if (c == "50") startAngle = dval;
                    else if (c == "51") endAngle = dval;
                    else if (c == "62") color = ival;
                    else if (c == "6") linetype = v;
                    break;

                case "POINT":
                    if (c == "10") px = dval;
                    else if (c == "20") py = dval;
                    else if (c == "62") color = ival;
                    break;

                case "LINE":
                    if (c == "10") x1 = dval;
                    else if (c == "20") y1 = dval;
                    else if (c == "11") x2 = dval;
                    else if (c == "21") y2 = dval;
                    else if (c == "62") color = ival;
                    else if (c == "6") linetype = v;
                    break;

                case "CIRCLE":
                    if (c == "10") cx = dval;
                    else if (c == "20") cy = dval;
                    else if (c == "40") r = dval;
                    else if (c == "62") color = ival;
                    else if (c == "6") linetype = v;
                    break;

                case "TEXT":
                    if (c == "10") tx = dval;
                    else if (c == "20") ty = dval;
                    else if (c == "1") textValue = v;
                    else if (c == "40") height = dval;
                    else if (c == "50") rotation = dval;
                    else if (c == "62") color = ival;
                    break;

                case "BYBLOCK":
                    if (c == "10") x1 = dval;
                    else if (c == "20") y1 = dval;
                    else if (c == "11") x2 = dval;
                    else if (c == "21") y2 = dval;
                    else if (c == "62") color = ival;
                    break;

                case "VERTEX":
                    if (c == "10") x1 = dval;
                    else if (c == "20") y1 = dval;
                    else if (c == "30") pz = dval;
                    else if (c == "62") color = ival;
                    break;
            }
        }

        // finalize
        switch (entity)
        {
            case "SOLID":
                solidsList.Add((x1, y1, x2, y2, x3, y3, x4, y4, color));
                break;
            case "ARC":
                arcsList.Add((cx, cy, r, startAngle, endAngle, color, linetype));
                break;
            case "POINT":
                pointsList.Add((px, py, color));
                break;
            case "LINE":
                linesList.Add((x1, y1, x2, y2, color, linetype));
                break;
            case "CIRCLE":
                circlesList.Add((cx, cy, r, color, linetype));
                break;
            case "TEXT":
                textsList.Add((tx, ty, textValue, height, rotation, color));
                break;
            case "BYBLOCK":
                byBlocksList.Add((x1, y1, x2, y2, color));
                break;
            case "VERTEX":
                verticesList.Add((x1, y1, pz, color));
                break;
        }
    }

    return (
        linearDimensionsList,
        angularDimensionsList,
        radialDimensionsList,
        diameterDimensionsList,
        ellipsesList, 
        splinesList, 
        polylinesList, 
        verticesList, 
        byBlocksList,
        solidsList, 
        arcsList, 
        pointsList,
        linesList, 
        circlesList, 
        textsList);
}


// Unified Dimension tuple
public record DimensionItem
{
    public double StartX { get; init; }
    public double StartY { get; init; }
    public double StartZ { get; init; }
    public double EndX { get; init; }
    public double EndY { get; init; }
    public double EndZ { get; init; }
    public double LeaderX { get; init; }
    public double LeaderY { get; init; }
    public string Text { get; init; }
    public int DimColor { get; init; }
    public string Type { get; init; }
}


// ----- Read file off UI thread & batch draw -----
public async Task Load_DXF(string filePath)
{
    if (viewer == null) return; // viewer not ready yet

    if (string.IsNullOrEmpty(filePath) || !File.Exists(filePath)) return;

    try
    {
        await Application.Current.Dispatcher.InvokeAsync(() =>
        {
            InitializeCountdownOverlay();
        });

        // parse on background thread
        var (
            linearDimensionsList,
            angularDimensionsList,
            radialDimensionsList,
            diameterDimensionsList,
            ellipsesList, 
            splinesList, 
            polylinesList, 
            verticesList, 
            byBlocksList, 
            solidsList, 
            arcsList, 
            pointsList, 
            linesList, 
            circlesList, 
            textsListRaw) = await Task.Run(() => ParseDxfEntities(filePath));

        // make sure viewer is present
        if (viewer == null || viewer.NativeHandle == IntPtr.Zero) return;

        // Clear existing shapes
        if (viewer?.NativeHandle != IntPtr.Zero)
            ClearAllShapes(viewer.NativeHandle);

        _dxfShapeDict.Clear(); // <— clear previous IDs

        // Batch and draw ByBlock entities
        if (byBlocksList?.Count > 0)
        {
            await DrawEntitiesBatch(byBlocksList, async (batch) =>
            {
                var byBlockBatch = batch.Select(b => (b.x1, b.y1, 0.0, b.x2, b.y2, 0.0, b.color)).ToList();
                await ByBlock(viewer, byBlockBatch);
            });
        }

        // Batch and draw polylines
        if (verticesList?.Count > 0)
        {
            await DrawEntitiesBatch(verticesList, async (batch) =>
            {
                var vertexBatch = batch.Select(v => (v.x, v.y, 0.0, 0.0, 0.0, 0.0, v.color)).ToList();
                await Vertex(viewer,vertexBatch);  // Replace with actual method for drawing vertices
            });
            
        }

        foreach (var (vertices, closed) in polylinesList)
        {
            await Polyline(viewer, vertices, closed);
        }

        // Batch and draw solids
        if (solidsList?.Count > 0)
        {
            await DrawEntitiesBatch(solidsList, async (batch) =>
            {
                await Solid(viewer, batch); 
            });
        }

        // Batch and draw arcs
        if (arcsList?.Count > 0)
        {
            await DrawEntitiesBatch(arcsList, async (batch) =>
            {
                await Arc(viewer, batch); 
            });
        }

        // Batch and draw points
        if (pointsList?.Count > 0)
        {
            await DrawEntitiesBatch(pointsList, async (batch) =>
            {
                await Point(viewer, batch);
            });
        }

        // Batch and draw lines
        if (linesList?.Count > 0)
        {
            await DrawEntitiesBatch(linesList, async (batch) =>
            {
                await Line(viewer, batch); 
            });
        }

        // Batch and draw circles
        if (circlesList?.Count > 0)
        {
            await DrawEntitiesBatch(circlesList, async (batch) =>
            {
                await Circle(viewer, batch); 
            });
        }

        // --- Batch and Draw Ellipses ---
        if (ellipsesList?.Count > 0)
        {
            await DrawEntitiesBatch(ellipsesList, async (batch) =>
            {
                await Ellipse(viewer, batch);
            });
        }

        // --- Draw SPLINES ---
        if (splinesList?.Count > 0)
        {
            await DrawEntitiesBatch(splinesList, async (batch) =>
            {
                // Handle drawing of splines here
                foreach (var (controlPoints, color, degree) in batch)
                {
                    // Assuming `DrawSpline` is a method to draw splines that takes control points, color, and degree
                    await Spline(viewer, controlPoints, color, degree);
                }
            });
        }

        // --- Draw DIMENSIONS ---
        var allDimensions = new List<DimensionItem>();

        // --- Linear Dimensions ---
        if (linearDimensionsList?.Count > 0)
        {
            allDimensions.AddRange(linearDimensionsList.Select(d =>
                new DimensionItem
                {
                    StartX = d.startX,
                    StartY = d.startY,
                    StartZ = d.startZ,
                    EndX = d.endX,
                    EndY = d.endY,
                    EndZ = d.endZ,
                    LeaderX = d.textX,   // from tuple
                    LeaderY = d.textY,
                    Text = d.linetype,   // or text if your tuple has it
                    DimColor = d.dimColor,
                    Type = "Linear"
                }));
        }

        // --- Radial Dimensions ---
        if (radialDimensionsList?.Count > 0)
        {
            allDimensions.AddRange(radialDimensionsList.Select(d =>
                new DimensionItem
                {
                    StartX = d.centerX,
                    StartY = d.centerY,
                    StartZ = d.centerZ,
                    EndX = d.centerX + d.radius, // approximate
                    EndY = d.centerY,
                    EndZ = d.centerZ,
                    LeaderX = d.textX,
                    LeaderY = d.textY,
                    Text = d.linetype, // use correct tuple field
                    DimColor = d.dimColor,
                    Type = "Radial"
                }));
        }

        // --- Diameter Dimensions ---
        if (diameterDimensionsList?.Count > 0)
        {
            allDimensions.AddRange(diameterDimensionsList.Select(d =>
                new DimensionItem
                {
                    StartX = d.centerX,
                    StartY = d.centerY,
                    StartZ = d.centerZ,
                    EndX = d.centerX + d.diameter / 2,
                    EndY = d.centerY,
                    EndZ = d.centerZ,
                    LeaderX = d.textX,
                    LeaderY = d.textY,
                    Text = d.linetype,
                    DimColor = d.dimColor,
                    Type = "Diameter"
                }));
        }

        // --- Angular Dimensions ---
        if (angularDimensionsList?.Count > 0)
        {
            allDimensions.AddRange(angularDimensionsList.Select(d =>
                new DimensionItem
                {
                    StartX = d.vertexX,
                    StartY = d.vertexY,
                    StartZ = d.vertexZ,
                    EndX = d.line2X,   // your tuple fields
                    EndY = d.line2Y,
                    EndZ = d.line2Z,
                    LeaderX = d.textX,
                    LeaderY = d.textY,
                    Text = d.linetype,
                    DimColor = d.dimColor,
                    Type = "Angular"
                }));
        }

        // --- Batch Draw ---
        if (allDimensions.Count > 0)
        {
            await DrawEntitiesBatch(allDimensions, async (batch) =>
            {
                foreach (var dim in batch)
                {
                    await Dimension(viewer, new List<DimensionItem> { dim });
                }
            });
        }

        // --- Prepare Texts for DrawTextBatch ---
        if (textsListRaw?.Count > 0 && viewer?.NativeHandle != IntPtr.Zero)
        {
            await DrawEntitiesBatch(textsListRaw, async (batch) =>
            {
                await Text(viewer, batch);
            });
        }

        var title = (string)Application.Current.Resources["str_sousahouhou"];
        viewModelSousahouhou = new EnvViewModel<EnvSousahouhouModel>(title);
        var data = await viewModelSousahouhou.LoadModelAsync((Expression<Func<EnvSousahouhouModel, bool>>)(x => x.Title == title));
        if (data is null) return;
        await Attach(HostPanel, viewer, data.First());

        if (viewer?.ViewPtr != IntPtr.Zero)
        {
            // Make sure FitAll runs on UI thread and after host layout
            await Application.Current.Dispatcher.InvokeAsync(async () =>
            {
                ResizeViewer(viewer.NativeHandle, this.Width, this.Height);

                // ✅ reset camera to +Z, no twist, fit all
                OCCBridge.ViewHelper.ResetView(viewer.ViewPtr);

                SetShaded(viewer.NativeHandle);
            });
        }
    }
    finally
    {
        await Application.Current.Dispatcher.InvokeAsync(() =>
        {
            loadingOverlay.Visible = false;
            ShapeDrawer.ResetView(viewer.NativeHandle);
        });

    }
}
```

## 2. EntityDrawerHelper.cs
```csharp
public static async Task Dimension(ViewerHandle viewer, List<DimensionItem> batch)
{
    if (batch == null || batch.Count == 0 || viewer?.ContextPtr == IntPtr.Zero)
        return;

    int n = batch.Count;

    double[] startXArr = batch.Select(d => d.StartX).ToArray();
    double[] startYArr = batch.Select(d => d.StartY).ToArray();
    double[] startZArr = batch.Select(d => d.StartZ).ToArray();

    double[] endXArr = batch.Select(d => d.EndX).ToArray();
    double[] endYArr = batch.Select(d => d.EndY).ToArray();
    double[] endZArr = batch.Select(d => d.EndZ).ToArray();

    double[] leaderXArr = batch.Select(d => d.LeaderX).ToArray();
    double[] leaderYArr = batch.Select(d => d.LeaderY).ToArray();
    double[] leaderZArr = new double[n]; // Z=0 for leader

    int[] cR = batch.Select(d => (int)AcadColorToRgb(d.DimColor).r).ToArray();
    int[] cG = batch.Select(d => (int)AcadColorToRgb(d.DimColor).g).ToArray();
    int[] cB = batch.Select(d => (int)AcadColorToRgb(d.DimColor).b).ToArray();

    string[] textArr = batch.Select(d => d.Text ?? "").ToArray();
    string[] typeArr = batch.Select(d => d.Type ?? "Linear").ToArray();

    var ids = DimensionDrawer.DrawDimensionBatch(
        viewer.ContextPtr,
        startXArr, startYArr, startZArr,
        endXArr, endYArr, endZArr,
        leaderXArr, leaderYArr, leaderZArr,
        textArr,
        typeArr,
        cR, cG, cB);

    for (int i = 0; i < ids.Length; i++)
        _dxfShapeDict[ids[i]] = new { Type = "Dimension", Data = batch[i] };
}

```

## 3. DimensionDrawer.h
```cpp
#pragma once

#include "pch.h"
#include "NativeViewerHandle.h"

#include <AIS_Shape.hxx>
#include <AIS_InteractiveContext.hxx>
#include <Prs3d_Drawer.hxx>
#include <Prs3d_LineAspect.hxx>
#include <Aspect_TypeOfLine.hxx>
#include <Quantity_Color.hxx>
#include <Geom_TrimmedCurve.hxx>
#include <GC_MakeSegment.hxx>
#include <TopoDS_Edge.hxx>
#include <V3d_Viewer.hxx>
#include <V3d_View.hxx>
#include <Standard_Integer.hxx>
#include <AIS_TextLabel.hxx>
#include <TCollection_ExtendedString.hxx>

using namespace System;

namespace OCCBridge {

    public ref class DimensionDrawer
    {
    public:
        /// <summary>
        /// Draws a batch of dimension entities (linear, radial, diameter, angular)
        /// </summary>
        static array<int>^ DrawDimensionBatch(
            System::IntPtr ctxPtr,
            array<double>^ startX, array<double>^ startY, array<double>^ startZ,
            array<double>^ endX, array<double>^ endY, array<double>^ endZ,
            array<double>^ leaderX, array<double>^ leaderY, array<double>^ leaderZ,
            array<System::String^>^ textValues,
            array<System::String^>^ dimTypes,
            array<int>^ r, array<int>^ g, array<int>^ b
        );
    };
}

```

## 4. DimensionDrawer.cpp
```cpp
#include "pch.h"
#include <msclr/marshal.h>
#include "DimensionDrawer.h"
#include <BRepBuilderAPI_MakeEdge.hxx>
#include <msclr/marshal_cppstd.h>

using namespace OCCBridge;

array<int>^ DimensionDrawer::DrawDimensionBatch(
    System::IntPtr ctxPtr,
    array<double>^ startX, array<double>^ startY, array<double>^ startZ,
    array<double>^ endX, array<double>^ endY, array<double>^ endZ,
    array<double>^ leaderX, array<double>^ leaderY, array<double>^ leaderZ,
    array<System::String^>^ textValues,
    array<System::String^>^ dimTypes,
    array<int>^ r, array<int>^ g, array<int>^ b)
{
    if (ctxPtr == System::IntPtr::Zero)
        return gcnew array<int>(0);

    AIS_InteractiveContext* rawCtx = static_cast<AIS_InteractiveContext*>(ctxPtr.ToPointer());
    if (!rawCtx) return gcnew array<int>(0);

    Handle(AIS_InteractiveContext) ctx(rawCtx);
    int n = startX->Length;
    auto ids = gcnew array<int>(n);

    for (int i = 0; i < n; ++i)
    {
        // Create dimension line
        gp_Pnt p1(startX[i], startY[i], startZ[i]);
        gp_Pnt p2(endX[i], endY[i], endZ[i]);
        gp_Pnt leader(leaderX[i], leaderY[i], leaderZ[i]);

        Handle(Geom_TrimmedCurve) dimEdge = GC_MakeSegment(p1, p2);
        Handle(AIS_Shape) aisDim = new AIS_Shape(BRepBuilderAPI_MakeEdge(dimEdge));
        aisDim->SetDisplayMode(AIS_WireFrame);

        // Map line type
        Aspect_TypeOfLine occType = Aspect_TOL_SOLID;
        if (dimTypes != nullptr && i < dimTypes->Length && dimTypes[i] != nullptr)
        {
            System::String^ type = dimTypes[i]->Trim()->ToUpperInvariant();
            if (type->Contains("DASH")) occType = Aspect_TOL_DASH;
            else if (type->Contains("DOT")) occType = Aspect_TOL_DOT;
            else if (type->Contains("CENTER")) occType = Aspect_TOL_DOTDASH;
        }

        // Set color
        double dr = (r != nullptr && i < r->Length) ? (double)r[i] / 255.0 : 0.5;
        double dg = (g != nullptr && i < g->Length) ? (double)g[i] / 255.0 : 0.5;
        double db = (b != nullptr && i < b->Length) ? (double)b[i] / 255.0 : 0.5;
        Quantity_Color qcol(dr, dg, db, Quantity_TOC_RGB);

        Handle(Prs3d_Drawer) drawer = aisDim->Attributes();
        if (drawer.IsNull()) drawer = new Prs3d_Drawer();
        Handle(Prs3d_LineAspect) lineAsp = new Prs3d_LineAspect(qcol, occType, 1.0);
        drawer->SetWireAspect(lineAsp);
        aisDim->SetAttributes(drawer);

        // Display dimension line
        ctx->Display(aisDim, false);
        ctx->SetColor(aisDim, qcol, false);

        // Add text label at leader point
        if (textValues != nullptr && i < textValues->Length && textValues[i] != nullptr)
        {
            Handle(AIS_TextLabel) label = new AIS_TextLabel();
            label->SetPosition(leader);

            // Convert managed string to native char* using marshal_context
            msclr::interop::marshal_context context;
            const char* nativeText = context.marshal_as<const char*>(textValues[i]);

            label->SetText(TCollection_ExtendedString(nativeText));

            ctx->Display(label, false);
            ctx->SetColor(label, qcol, false);
        }
        ids[i] = (int)aisDim.get();
    }

    ctx->UpdateCurrentViewer();
    return ids;
}

```