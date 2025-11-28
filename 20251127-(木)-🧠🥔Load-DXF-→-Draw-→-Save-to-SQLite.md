## **Step 1: Prepare the CAD Data Model**

**File:** `CadDataModel.cs`
**Purpose:** Represents each DXF entity in the database. Supports lines, arcs, circles, text, dimensions, etc.

✅ **Key points:**

* `Id`: Unique identifier for each entity.
* `Spec`: Type of file, e.g., `"Dxf"`.
* `ShapeType`: LINE, CIRCLE, ARC, TEXT…
* `Start_x`, `Start_y`, etc.: Geometry coordinates.
* `Text`: For storing dimension/text info, JSON if needed.

**Example snippet:**

```csharp
public class CadDataModel : BaseViewModel, IHasId
{
    [Key] 
    public Guid Id { get; set; }

    public string? Title { get; set; }
    public string? Spec { get; set; } = "CAD";
    public string? ShapeType { get; set; }

    public double Start_x { get; set; }
    public double Start_y { get; set; }
    public double Start_z { get; set; }
    public double End_x { get; set; }
    public double End_y { get; set; }
    public double End_z { get; set; }

    public double Radius { get; set; } // For circles/arcs
    public string? Text { get; set; }  // For texts/dimensions
    public uint Color { get; set; }    // DXF color

    public DateTime LastModified { get; set; } = DateTime.Now;
}
```

📌 **Tip:** All DXF entity types can inherit or be stored in this single table because you can use `ShapeType` to differentiate.

---

## **Step 2: Parse DXF Data**

**File:** `ParsedDxfData.cs`
**Purpose:** Hold parsed DXF entities in memory before drawing and saving.

```csharp
public class ParsedDxfData
{
    public List<(double x1, double y1, double x2, double y2, int color, string linetype)> LinesList { get; set; } 
        = new List<(double, double, double, double, int, string)>();

    public List<(double cx, double cy, double r, int color, string linetype)> CirclesList { get; set; } 
        = new List<(double, double, double, int, string)>();

    public List<(double cx, double cy, double r, double startAngle, double endAngle, int color, string linetype)> ArcsList { get; set; } 
        = new List<(double, double, double, double, double, int, string)>();

    public List<(double x, double y, string value, double height, double rotation, int color)> TextsList { get; set; } 
        = new List<(double, double, string, double, double, int)>();

    // Add others like Polylines, LwPolylines, Hatch, etc.
}
```

✅ **Tip:** Each list corresponds to one DXF entity type.

---

## **Step 3: Load and Draw DXF**

**File:** `DxfHelper.cs`
**Purpose:** Load DXF file, parse, draw on screen, and save asynchronously.

### **Full Async Pipeline**

```csharp
public async Task LoadDxfAsync(string filePath, ParsedDxfData parsed)
{
    if (viewer == null || string.IsNullOrEmpty(filePath) || !File.Exists(filePath)) 
        return;

    try
    {
        // 1️⃣ Parse DXF in background thread
        var (
            linesList,
            circlesList,
            arcsList,
            textsList
        ) = await Task.Run(() => ParseDxfEntities(filePath));

        // 2️⃣ Save to DB in parallel
        var saveTask = SaveParsedDxfToDatabaseAsync(filePath, parsed);

        // 3️⃣ Draw to Viewer
        if (viewer.NativeHandle != IntPtr.Zero)
        {
            ClearAllShapes(viewer.NativeHandle); 
            _dxfShapeDict.Clear();

            if (linesList.Count > 0)
                await DrawEntitiesBatch(linesList, async batch => await Line(viewer, batch));

            if (circlesList.Count > 0)
                await DrawEntitiesBatch(circlesList, async batch => await Circle(viewer, batch));

            if (arcsList.Count > 0)
                await DrawEntitiesBatch(arcsList, async batch => await Arc(viewer, batch));

            if (textsList.Count > 0)
                await DrawEntitiesBatch(textsList, async batch => await Text(viewer, batch));
        }

        // 4️⃣ Await DB save
        await saveTask;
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

🎯 **Key trick:**
We call `SaveParsedDxfToDatabaseAsync` **before drawing finishes**. Both tasks run in parallel → faster DXF handling.

---

## **Step 4: Save Parsed DXF to Database**

**File:** `DxfHelper.cs`

```csharp
public async Task SaveParsedDxfToDatabaseAsync(string filepath, ParsedDxfData parsed)
{
    var shapes = new List<CadDataModel>();
    string title = Path.GetFileName(filepath);
    DateTime now = DateTime.Now;

    CadDataModel CreateBase(string shapeType) => new CadDataModel
    {
        Id = Guid.NewGuid(),
        Spec = "Dxf",
        Title = title,
        LastModified = now,
        ShapeType = shapeType,
        Type = shapeType
    };

    foreach (var (x1, y1, x2, y2, color, linetype) in parsed.LinesList)
    {
        var m = CreateBase("LINE");
        m.Start_x = x1; m.Start_y = y1; m.End_x = x2; m.End_y = y2;
        m.Color = (uint)color; m.Text = linetype;
        shapes.Add(m);
    }

    foreach (var (cx, cy, r, color, linetype) in parsed.CirclesList)
    {
        var m = CreateBase("CIRCLE");
        m.Start_x = cx; m.Start_y = cy; m.Radius = r;
        m.Color = (uint)color; m.Text = linetype;
        shapes.Add(m);
    }

    // Repeat for arcs, texts, dimensions, etc.

    await Task.Run(() => ImportDatatoDatabase("CadTable", shapes));
}
```

📌 **Tip:** You can store JSON in `Text` field for complex shapes like polylines or splines.

---

## **Step 5: Database Helper**

**File:** `DbHelper.cs`

```csharp
public static async Task ImportDatatoDatabase(string tableName, List<CadDataModel> shapes)
{
    if (!AppDbConfig.TableMappings.TryGetValue(tableName, out var entityType))
        throw new InvalidOperationException($"Unknown table: {tableName}");

    await Task.Run(() => JsonHelper.PerformDatabaseUpdate(tableName, entityType, shapes, null));

    var dispatcher = Application.Current?.Dispatcher;
    if (dispatcher != null)
    {
        await dispatcher.InvokeAsync(() =>
        {
            if (Application.Current.MainWindow is MainWindow main)
                main.MarkAsUnsynced();
        });
    }
}
```

✅ **Key point:** Runs database insert **off the UI thread**. UI only updated for notifications.

---

## **Step 6: Parallel Processing Diagram**

```
┌──────────────┐
│ Load DXF file│
└───────┬──────┘
        │
        ▼
┌──────────────┐       ┌───────────────┐
│Parse DXF     │──────▶│Save to DB      │ (Background)
└───────┬──────┘       └───────────────┘
        │
        ▼
┌──────────────┐
│Draw to Viewer│ (UI Thread)
└──────────────┘
```

✅ **Parallel advantage:** You don’t wait for DB insert to complete → immediate drawing.

---

## **Step 7: Optional Enhancements**

* **Progress bar for DB save**
* **Batch insert**: speed up DB write
* **Use `IAsyncEnumerable`**: for extremely large DXF → draw while reading

## Finally the Usage 

```csharp
public async Task Load_DXF(string filePath)
{
    var dxfHelper = new DxfHelper(viewer, HostPanel, loadingOverlay);


    var parsedTuple = await Task.Run(() => dxfHelper.ParseDxfEntities(filePath));

    // Convert the tuple to ParsedDxfData
    var parsed = new ParsedDxfData
    {
        Faces3DList = parsedTuple.faces3DList,
        LwPolylinesList = parsedTuple.lwpolylinesList,
        HatchList = parsedTuple.hatchList,
        LinearDimensionsList = parsedTuple.linearDimensionsList,
        AngularDimensionsList = parsedTuple.angularDimensionsList,
        RadialDimensionsList = parsedTuple.radialDimensionsList,
        DiameterDimensionsList = parsedTuple.diameterDimensionsList,
        EllipsesList = parsedTuple.ellipsesList,
        SplinesList = parsedTuple.splinesList,
        PolylinesList = parsedTuple.polylinesList,
        VerticesList = parsedTuple.verticesList,
        ByBlocksList = parsedTuple.byBlocksList,
        SolidsList = parsedTuple.solidsList,
        ArcsList = parsedTuple.arcsList,
        PointsList = parsedTuple.pointsList,
        LinesList = parsedTuple.linesList,
        CirclesList = parsedTuple.circlesList,
        TextsList = parsedTuple.textsList
    };

    // Now call LoadDxfAsync safely
    await dxfHelper.LoadDxfAsync(filePath, parsed);

    
}

```

---

### **Icons Legend for Visual Steps**

* 🟢 **Parse DXF**
* 🔵 **Draw to Viewer**
* 🟠 **Save to SQLite**
* ⚡ **Parallel processing**

---

# 🥔CODE

## 🍄DxfHelper.cs
```csharp
using DxfOCC;
using DXFReader.Core.Header;
using Fw.Data;
using Fw.Helpers;
using Fw.Models;
using Fw.StaticMenu.DynamicMenuItem.ViewModels;
using System.Globalization;
using System.IO;
using System.Linq.Expressions;
using System.Text.Json;
using static DxfOCC.ShapeDrawer;
using static DxfOCC.ViewerManager;
using static Fw.Helpers.DbHelper;
using static Fw.Helpers.EntityDrawerHelper;
using static Fw.Helpers.MouseInteraction;
using static Fw.StaticMenu.DynamicMenuItem.Helpers.DxfHelper;
using Application = System.Windows.Application;

namespace Fw.StaticMenu.DynamicMenuItem.Helpers
{
    public class DxfHelper
    {
        private readonly dynamic viewer;
        private readonly dynamic HostPanel;
        private readonly dynamic loadingOverlay;

        public DxfHelper(dynamic viewer, dynamic hostPanel, dynamic loadingOverlay)
        {
            this.viewer = viewer;
            this.HostPanel = hostPanel;
            this.loadingOverlay = loadingOverlay;
        }
        private EnvViewModel<EnvSousahouhouModel> viewModelSousahouhou;
        private EnvViewModel<EnvHoujiyouModel> viewModelHoujiyou;

        // ============================================================
        #region --- DimensionItem Record ---
        // ============================================================
        public class DimensionItem
        {
            public double StartX { get; set; }
            public double StartY { get; set; }
            public double StartZ { get; set; }

            public double EndX { get; set; }
            public double EndY { get; set; }
            public double EndZ { get; set; }

            public double LeaderX { get; set; }
            public double LeaderY { get; set; }
            public double LeaderZ { get; set; }

            public string Text { get; set; } = string.Empty;
            public string Type { get; set; } = "Linear"; // Linear, Radial, Diameter, Angular
            public string DimColor { get; set; } = "Yellow";
        }
        #endregion

        // ============================================================
        #region --- Dimension Data Models ---
        // ============================================================
        public class LinearDimensionData
        {
            public double startX, startY, startZ;
            public double endX, endY, endZ;
            public double textX, textY, textHeight;
            public double rotationAngle;
            public int dimColor, textColor;
            public string linetype;
            public string text;
        }

        public class RadialDimensionData
        {
            public double centerX, centerY, centerZ;
            public double radius;
            public double textX, textY, textHeight;
            public double rotationAngle;
            public int dimColor, textColor;
            public string linetype;
            public string text;
        }

        public class DiameterDimensionData
        {
            public double centerX, centerY, centerZ;
            public double diameter;
            public double textX, textY, textHeight;
            public double rotationAngle;
            public int dimColor, textColor;
            public string linetype;
            public string text;
        }

        public class AngularDimensionData
        {
            public double vertexX, vertexY, vertexZ;
            public double line1X, line1Y, line1Z;
            public double line2X, line2Y, line2Z;
            public double textX, textY, textHeight;
            public double rotationAngle;
            public int dimColor, textColor;
            public string linetype;
            public string text;
        }
        #endregion


        // ✅ DXF Entity Parser
        public (
        List<(double x1, double y1, double z1, double x2, double y2, double z2, double x3, double y3, double z3, double x4, double y4, double z4, int color)> faces3DList,
        List<(List<(double x, double y, double bulge)> vertices, bool closed, int color)> lwpolylinesList,
		List<(List<(double x, double y)> boundaryPoints, int color, string patternName, bool isSolid)> hatchList,
		List<LinearDimensionData> linearDimensionsList,
        List<AngularDimensionData> angularDimensionsList,
        List<RadialDimensionData> radialDimensionsList,
        List<DiameterDimensionData> diameterDimensionsList,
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

            var faces3DList = new List<(double, double, double, double, double, double, double, double, double, double, double, double, int)>(1024);
            var lwpolylinesList = new List<(List<(double x, double y, double bulge)> vertices, bool closed, int color)>(512);
			var linearDimensionsList = new List<LinearDimensionData>(1024);
            var angularDimensionsList = new List<AngularDimensionData>(1024);
            var radialDimensionsList = new List<RadialDimensionData>(1024);
            var diameterDimensionsList = new List<DiameterDimensionData>(1024);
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
			var hatchList = new List<(List<(double x, double y)> boundaryPoints, int color, string patternName, bool isSolid)>(512);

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
                double z1 = 0, z2 = 0, z3 = 0, z4 = 0;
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

				// --- LWPOLYLINE special handling ---
				if (entity == "LWPOLYLINE")
				{
					var currentVertices = new List<(double x, double y, double bulge)>(32);
					bool isClosed = false;
					int localColor = 7;

					i++; // move to next pair after LWPOLYLINE
					while (i < pairs.Count)
					{
						var (c, v) = pairs[i];

						if (c == "0") break; // next entity

						if (c == "10") // X coordinate
						{
							double x = 0, y = 0, bulge = 0;

							double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out x);

							if (i + 1 < pairs.Count && pairs[i + 1].Item1 == "20")
							{
								double.TryParse(pairs[i + 1].Item2, NumberStyles.Float, CultureInfo.InvariantCulture, out y);
								i++; // skip Y
							}

							// Optional bulge (code 42)
							if (i + 1 < pairs.Count && pairs[i + 1].Item1 == "42")
							{
								double.TryParse(pairs[i + 1].Item2, NumberStyles.Float, CultureInfo.InvariantCulture, out bulge);
								i++;
							}

							currentVertices.Add((x, y, bulge));
						}
						else if (c == "70" && int.TryParse(v, out int flag))
						{
							isClosed = (flag & 1) != 0;
						}
						else if (c == "62")
						{
							int.TryParse(v, out localColor);
						}

						i++;
					}

					if (currentVertices.Count > 0)
						lwpolylinesList.Add((currentVertices, isClosed, localColor));

					i--; // outer loop continues correctly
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
                    double textX = 0, textY = 0, textZ = 0, textHeight = 2.5;
                    x1 = 0; y1 = 0;
                    x2 = 0; y2 = 0;
                    x3 = 0; y3 = 0;
                    x4 = 0; y4 = 0;
                    double x5 = 0, y5 = 0, z5 = 0;
                    double x6 = 0, y6 = 0, z6 = 0;
                    rotationAngle = 0.0;
                    string text = string.Empty;
                    linetype = string.Empty;
                    int dimColor = 7, textColor = 7;
                    string dimType = "LINEAR";

                    i++;
                    while (i < pairs.Count)
                    {
                        (code, value) = pairs[i];
                        if (code == "0") { i--; break; }

                        switch (code)
                        {
                            case "2":
                                if (!string.IsNullOrEmpty(value))
                                {
                                    string dimName = value.Trim().ToUpperInvariant();
                                    if (dimName.Contains("RADIAL")) dimType = "RADIUS";
                                    else if (dimName.Contains("DIAMETER")) dimType = "DIAMETER";
                                    else if (dimName.Contains("ANGULAR")) dimType = "ANGULAR";
                                    else dimType = "LINEAR";
                                }
                                break;

                            case "10": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out x1); break;
                            case "20": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out y1); break;
                            case "30": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out z1); break;

                            case "11": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out x2); break;
                            case "21": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out y2); break;
                            case "31": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out z2); break;

                            case "12": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out x3); break;
                            case "22": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out y3); break;
                            case "32": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out z3); break;

                            case "13": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out textX); break;
                            case "23": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out textY); break;
                            case "33": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out textZ); break;

                            case "14": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out x4); break;
                            case "24": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out y4); break;
                            case "34": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out z4); break;

                            case "15": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out x5); break;
                            case "25": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out y5); break;
                            case "35": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out z5); break;

                            case "16": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out x6); break;
                            case "26": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out y6); break;
                            case "36": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out z6); break;

                            case "1":
                            case "3":
                                text = value; break;

                            case "40": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out textHeight); break;
                            case "50": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out rotationAngle); break;

                            case "62": int.TryParse(value, out dimColor); break;
                            case "6": linetype = value; break;

                            case "70":
                                if (int.TryParse(value, out int flag))
                                {
                                    dimType = flag switch
                                    {
                                        0 or 1 => "LINEAR",
                                        2 => "ALIGNED",
                                        3 => "ANGULAR",
                                        4 => "DIAMETER",
                                        5 => "RADIUS",
                                        _ => "LINEAR"
                                    };
                                }
                                break;
                        }
                        i++;
                    }

                    // Add to lists
                    switch (dimType)
                    {
                        case "LINEAR":
                        case "ALIGNED":
                            linearDimensionsList.Add(new LinearDimensionData
                            {
                                startX = x1,
                                startY = y1,
                                startZ = z1,
                                endX = x2,
                                endY = y2,
                                endZ = z2,
                                textX = textX,
                                textY = textY,
                                textHeight = textHeight,
                                rotationAngle = rotationAngle,
                                dimColor = dimColor,
                                textColor = textColor,
                                linetype = linetype,
                                text = string.IsNullOrEmpty(text) ? "DIM" : text
                            });
                            linesList.Add((x1, y1, x2, y2, dimColor, linetype));
                            textsList.Add((textX, textY, string.IsNullOrEmpty(text) ? "DIM" : text, textHeight, rotationAngle, dimColor));
                            break;

                        case "RADIUS":
                            radialDimensionsList.Add(new RadialDimensionData
                            {
                                centerX = x1,
                                centerY = y1,
                                centerZ = z1,
                                radius = Math.Sqrt(Math.Pow(x2 - x1, 2) + Math.Pow(y2 - y1, 2)),
                                textX = textX,
                                textY = textY,
                                textHeight = textHeight,
                                rotationAngle = rotationAngle,
                                dimColor = dimColor,
                                textColor = textColor,
                                linetype = linetype,
                                text = string.IsNullOrEmpty(text) ? "DIM" : text
                            });
                            break;

                        case "DIAMETER":
                            diameterDimensionsList.Add(new DiameterDimensionData
                            {
                                centerX = x1,
                                centerY = y1,
                                centerZ = z1,
                                diameter = Math.Sqrt(Math.Pow(x2 - x1, 2) + Math.Pow(y2 - y1, 2)) * 2,
                                textX = textX,
                                textY = textY,
                                textHeight = textHeight,
                                rotationAngle = rotationAngle,
                                dimColor = dimColor,
                                textColor = textColor,
                                linetype = linetype,
                                text = string.IsNullOrEmpty(text) ? "DIM" : text
                            });
                            break;

                        case "ANGULAR":
                            angularDimensionsList.Add(new AngularDimensionData
                            {
                                vertexX = x1,
                                vertexY = y1,
                                vertexZ = z1,
                                line1X = x2,
                                line1Y = y2,
                                line1Z = z2,
                                line2X = x3,
                                line2Y = y3,
                                line2Z = z3,
                                textX = textX,
                                textY = textY,
                                textHeight = textHeight,
                                rotationAngle = rotationAngle,
                                dimColor = dimColor,
                                textColor = textColor,
                                linetype = linetype,
                                text = string.IsNullOrEmpty(text) ? "DIM" : text
                            });
                            break;
                    }
                }

				// --- HATCH entity handling ---
				if (entity == "HATCH")
				{
					string patternName = "SOLID"; // default pattern
					int localColor = 7;           // default color
					bool isSolid = false;         // default fill
					var loops = new List<List<(double x, double y)>>(); // all loops of this hatch
					List<(double x, double y)> currentLoop = null;

					i++; // move to next pair after HATCH
					while (i < pairs.Count)
					{
						(code, value) = pairs[i];

						if (code == "0")
							break; // end of HATCH

						switch (code)
						{
							case "2": // Hatch pattern name
								patternName = value.Trim();
								break;

							case "62": // Color number
								int.TryParse(value, out localColor);
								break;

							case "70": // Hatch flags
								if (int.TryParse(value, out int flag))
									isSolid = (flag & 1) != 0; // bit 1 = solid fill
								break;

							case "91": // Number of loops
									   // Optional: can pre-allocate loop list
								loops = new List<List<(double x, double y)>>(int.Parse(value));
								break;

							case "92": // Loop type
									   // 1 = polyline, 2 = external, etc.
									   // Start a new loop
								currentLoop = new List<(double x, double y)>();
								loops.Add(currentLoop);
								break;

							case "10": // X coordinate
								double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out double x);
								if (i + 1 < pairs.Count && pairs[i + 1].Item1 == "20")
								{
									double.TryParse(pairs[i + 1].Item2, NumberStyles.Float, CultureInfo.InvariantCulture, out double y);
									if (currentLoop == null)
									{
										// If no loop started, create default loop
										currentLoop = new List<(double x, double y)>();
										loops.Add(currentLoop);
									}
									currentLoop.Add((x, y));
									i++; // skip the Y coordinate pair
								}
								break;

								// Optional: handle bulges or arcs if needed (codes 42,43)
								// case "42": // start bulge
								// case "43": // end bulge
						}

						i++;
					}

					// Flatten loops for HatchDrawer
					foreach (var loop in loops)
					{
						if (loop.Count >= 3) // need at least 3 points to make a face
						{
							hatchList.Add((loop, localColor, patternName, isSolid));
						}
					}

					i--; // Adjust index so outer loop continues correctly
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
                        case "3DFACE":
                            if (c == "10") x1 = dval;
                            else if (c == "20") y1 = dval;
                            else if (c == "30") z1 = dval;
                            else if (c == "11") x2 = dval;
                            else if (c == "21") y2 = dval;
                            else if (c == "31") z2 = dval;
                            else if (c == "12") x3 = dval;
                            else if (c == "22") y3 = dval;
                            else if (c == "32") z3 = dval;
                            else if (c == "13") x4 = dval;
                            else if (c == "23") y4 = dval;
                            else if (c == "33") z4 = dval;
                            else if (c == "62") color = ival;
                            break;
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
                    case "3DFACE":
                        faces3DList.Add((x1, y1, z1, x2, y2, z2, x3, y3, z3, x4, y4, z4, color));
                        break;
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
                faces3DList,
                lwpolylinesList,
				hatchList,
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


        // ============================================================
        #region --- Dimension Builder ---
        // ============================================================
        public static class DimensionBuilder
        {
            public static List<DimensionItem> BuildAllDimensions(
                List<LinearDimensionData> linearList,
                List<RadialDimensionData> radialList,
                List<DiameterDimensionData> diameterList,
                List<AngularDimensionData> angularList)
            {
                var result = new List<DimensionItem>(linearList.Count + radialList.Count + diameterList.Count + angularList.Count);

                // Linear
                result.AddRange(linearList.Select(l => new DimensionItem
                {
                    StartX = l.startX,
                    StartY = l.startY,
                    EndX = l.endX,
                    EndY = l.endY,
                    Text = "Linear",
                    Type = "Linear"
                }));

                // Radial
                result.AddRange(radialList.Select(r => new DimensionItem
                {
                    StartX = r.centerX,
                    StartY = r.centerY,
                    LeaderX = r.centerX + r.radius,
                    LeaderY = r.centerY,
                    Text = "R",
                    Type = "Radial"
                }));

                // Diameter
                result.AddRange(diameterList.Select(d => new DimensionItem
                {
                    StartX = d.centerX - d.diameter / 2,
                    EndX = d.centerX + d.diameter / 2,
                    StartY = d.centerY,
                    EndY = d.centerY,
                    Text = "Φ",
                    Type = "Diameter"
                }));

                // Angular
                result.AddRange(angularList.Select(a => new DimensionItem
                {
                    StartX = a.vertexX,
                    StartY = a.vertexY,
                    LeaderX = a.line1X,
                    LeaderY = a.line1Y,
                    Text = "∠",
                    Type = "Angular"
                }));

                return result;
            }
        }
        #endregion


        // ✅ Load DXF and draw
        public async Task LoadDxfAsync(string filePath, ParsedDxfData parsed)
        {
            if (viewer == null) return; // viewer not ready yet

            if (string.IsNullOrEmpty(filePath) || !File.Exists(filePath)) return;

            try
            {
                // parse on background thread
                var (
                    faces3DList,
                    lwpolylinesList,
					hatchList,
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

                var saveTask = SaveParsedDxfToDatabaseAsync(filePath, parsed);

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
                        await Vertex(viewer, vertexBatch);  // Replace with actual method for drawing vertices
                    });

                }

                foreach (var (vertices, closed) in polylinesList)
                {
                    await Polyline(viewer, vertices, closed);
                }

				// --- Draw LWPOLYLINEs ---
				if (lwpolylinesList?.Count > 0)
				{
					foreach (var (vertices, closed, color) in lwpolylinesList)
					{
						// Merge outer color into vertices if the inner color is not already set
						var lwVerticesWithColor = vertices
							.Select(v => (v.x, v.y, 0.0, v.bulge, color))
							.ToList();

						await LwPolyline(viewer, lwVerticesWithColor, closed);
					}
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

				// --- Draw HATCH entities ---
				if (hatchList?.Count > 0)
				{
					await DrawEntitiesBatch(hatchList, async (batch) =>
					{
						foreach (var (boundaryPoints, color, patternName, isSolid) in batch)
						{
							await Hatch(viewer, new List<List<(double x, double y)>> { boundaryPoints }, color, patternName, isSolid);
						}

					});
				}

                // Batch and draw circles
                if (faces3DList?.Count > 0)
                {
                    await DrawEntitiesBatch(faces3DList, async (batch) =>
                    {
                        await Faces3D(viewer, batch);
                    });
                }

                // --- Draw Dimensions ---
                var allDimensions = DimensionBuilder.BuildAllDimensions(linearDimensionsList, radialDimensionsList, diameterDimensionsList, angularDimensionsList);
                foreach (var dim in allDimensions)
                    await Dimension(viewer, new List<DimensionItem> { dim });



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
                        // ✅ Use HostPanel dimensions
                        int width = Math.Max(HostPanel.Width, 1);
                        int height = Math.Max(HostPanel.Height, 1);

                        ResizeViewer(viewer.NativeHandle, width, height);

                        // ✅ reset camera to +Z, no twist, fit all
                        ViewHelperPublic.ResetView(viewer.ViewPtr);

                        SetShaded(viewer.NativeHandle);
                    });
                }

                await saveTask;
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
        public async Task SaveParsedDxfToDatabaseAsync(string filepath, ParsedDxfData parsed)
        {
            var shapes = new List<CadDataModel>();
            var now = DateTime.Now;
            string title = System.IO.Path.GetFileName(filepath);
            CadDataModel CreateBase(string shapeType)
            {
                return new CadDataModel
                {
                    Id = NpgsqlHelper.NewUuid7(),
                    Spec = "Dxf",
                    Title = title,
                    LastModified = now,
                    IsEdited = 1,
                    Deleteable = 0,
                    ShapeType = shapeType,
                    ModelType = shapeType,
                    Type = shapeType,
                };
            }

            // --- LINES ---
            if (parsed.LinesList != null)
            {
                foreach (var (x1, y1, x2, y2, color, linetype) in parsed.LinesList)
                {
                    var m = CreateBase("LINE");
                    m.Start_x = x1;
                    m.Start_y = y1;
                    m.End_x = x2;
                    m.End_y = y2;
                    m.Color = (uint)color;
                    m.PenStyle = 0;
                    m.Text = linetype;
                    shapes.Add(m);
                }
            }

            // --- CIRCLES ---
            if (parsed.CirclesList != null)
            {
                foreach (var (cx, cy, r, color, linetype) in parsed.CirclesList)
                {
                    var m = CreateBase("CIRCLE");
                    m.Start_x = cx;
                    m.Start_y = cy;
                    m.Radius = r;
                    m.Color = (uint)color;
                    m.Text = linetype;
                    shapes.Add(m);
                }
            }

            // --- ARCS ---
            if (parsed.ArcsList != null)
            {
                foreach (var (cx, cy, r, startAngle, endAngle, color, linetype) in parsed.ArcsList)
                {
                    var m = CreateBase("ARC");
                    m.Start_x = cx;
                    m.Start_y = cy;
                    m.Radius = r;
                    m.StartAngle = startAngle;
                    m.EndAngle = endAngle;
                    m.Color = (uint)color;
                    m.Text = linetype;
                    shapes.Add(m);
                }
            }

            // --- POINTS ---
            if (parsed.PointsList != null)
            {
                foreach (var (px, py, color) in parsed.PointsList)
                {
                    var m = CreateBase("POINT");
                    m.Start_x = px;
                    m.Start_y = py;
                    m.Color = (uint)color;
                    shapes.Add(m);
                }
            }

            // --- TEXTS ---
            if (parsed.TextsList != null)
            {
                foreach (var (tx, ty, textValue, height, rotation, color) in parsed.TextsList)
                {
                    var m = CreateBase("TEXT");
                    m.Start_x = tx;
                    m.Start_y = ty;
                    m.Height = height;
                    m.Angle = rotation;
                    m.Text = textValue;
                    m.Color = (uint)color;
                    shapes.Add(m);
                }
            }

            // --- LINEAR DIMENSIONS ---
            if (parsed.LinearDimensionsList != null)
            {
                foreach (var d in parsed.LinearDimensionsList)
                {
                    var m = CreateBase("DIMENSION_LINEAR");
                    m.Start_x = d.startX;
                    m.Start_y = d.startY;
                    m.Start_z = d.startZ;
                    m.End_x = d.endX;
                    m.End_y = d.endY;
                    m.End_z = d.endZ;
                    m.Text = d.text;
                    m.Height = d.textHeight;
                    m.Color = (uint)d.dimColor;
                    shapes.Add(m);
                }
            }

            // --- RADIAL DIMENSIONS ---
            if (parsed.RadialDimensionsList != null)
            {
                foreach (var d in parsed.RadialDimensionsList)
                {
                    var m = CreateBase("DIMENSION_RADIAL");
                    m.Start_x = d.centerX;
                    m.Start_y = d.centerY;
                    m.Start_z = d.centerZ;
                    m.Radius = d.radius;
                    m.Text = d.text;
                    m.Height = d.textHeight;
                    m.Color = (uint)d.dimColor;
                    shapes.Add(m);
                }
            }

            // --- DIAMETER DIMENSIONS ---
            if (parsed.DiameterDimensionsList != null)
            {
                foreach (var d in parsed.DiameterDimensionsList)
                {
                    var m = CreateBase("DIMENSION_DIAMETER");
                    m.Start_x = d.centerX;
                    m.Start_y = d.centerY;
                    m.Start_z = d.centerZ;
                    m.Radius = d.diameter / 2.0;
                    m.Text = d.text;
                    m.Height = d.textHeight;
                    m.Color = (uint)d.dimColor;
                    shapes.Add(m);
                }
            }

            // --- ANGULAR DIMENSIONS ---
            if (parsed.AngularDimensionsList != null)
            {
                foreach (var d in parsed.AngularDimensionsList)
                {
                    var m = CreateBase("DIMENSION_ANGULAR");
                    m.Start_x = d.vertexX;
                    m.Start_y = d.vertexY;
                    m.Start_z = d.vertexZ;

                    var payload = new
                    {
                        line1 = new { x = d.line1X, y = d.line1Y, z = d.line1Z },
                        line2 = new { x = d.line2X, y = d.line2Y, z = d.line2Z },
                        text = d.text,
                        rotation = d.rotationAngle
                    };
                    m.Text = JsonSerializer.Serialize(payload);
                    m.Color = (uint)d.dimColor;
                    shapes.Add(m);
                }
            }

            // --- LWPOLYLINES ---
            if (parsed.LwPolylinesList != null)
            {
                foreach (var (vertices, closed, color) in parsed.LwPolylinesList)
                {
                    var m = CreateBase("LWPOLYLINE");
                    m.Color = (uint)color;
                    var v = vertices.Select(pt => new { x = pt.x, y = pt.y, bulge = pt.bulge }).ToList();
                    m.Text = JsonSerializer.Serialize(new { closed, vertices = v });
                    shapes.Add(m);
                }
            }

            // --- POLYLINES ---
            if (parsed.PolylinesList != null)
            {
                foreach (var (vertices, closed) in parsed.PolylinesList)
                {
                    var m = CreateBase("POLYLINE");
                    var vlist = vertices.Select(pt => new { x = pt.x, y = pt.y, z = pt.z, color = pt.color }).ToList();
                    m.Text = JsonSerializer.Serialize(new { closed, vertices = vlist });
                    shapes.Add(m);
                }
            }

            // --- SPLINES ---
            if (parsed.SplinesList != null)
            {
                foreach (var (controlPoints, color, degree) in parsed.SplinesList)
                {
                    var m = CreateBase("SPLINE");
                    m.Color = (uint)color;
                    m.Text = JsonSerializer.Serialize(new { degree, controlPoints });
                    shapes.Add(m);
                }
            }

            // --- HATCH ---
            if (parsed.HatchList != null)
            {
                foreach (var (boundaryPoints, color, patternName, isSolid) in parsed.HatchList)
                {
                    var m = CreateBase("HATCH");
                    m.Color = (uint)color;
                    m.Text = JsonSerializer.Serialize(new { patternName, isSolid, boundary = boundaryPoints });
                    shapes.Add(m);
                }
            }

            // --- 3DFACE ---
            if (parsed.Faces3DList != null)
            {
                foreach (var face in parsed.Faces3DList)
                {
                    var (x1, y1, z1, x2, y2, z2, x3, y3, z3, x4, y4, z4, color) = face;
                    var m = CreateBase("3DFACE");
                    m.Color = (uint)color;
                    m.Text = JsonSerializer.Serialize(new[]
                    {
                new { x = x1, y = y1, z = z1 },
                new { x = x2, y = y2, z = z2 },
                new { x = x3, y = y3, z = z3 },
                new { x = x4, y = y4, z = z4 }
            });
                    shapes.Add(m);
                }
            }

            // --- SOLID ---
            if (parsed.SolidsList != null)
            {
                foreach (var s in parsed.SolidsList)
                {
                    var (x1, y1, x2, y2, x3, y3, x4, y4, color) = s;
                    var m = CreateBase("SOLID");
                    m.Color = (uint)color;
                    m.Text = JsonSerializer.Serialize(new[]
                    {
                new { x = x1, y = y1 },
                new { x = x2, y = y2 },
                new { x = x3, y = y3 },
                new { x = x4, y = y4 }
            });
                    shapes.Add(m);
                }
            }

            // --- BYBLOCK ---
            if (parsed.ByBlocksList != null)
            {
                foreach (var (x1, y1, x2, y2, color) in parsed.ByBlocksList)
                {
                    var m = CreateBase("BYBLOCK");
                    m.Start_x = x1;
                    m.Start_y = y1;
                    m.End_x = x2;
                    m.End_y = y2;
                    m.Color = (uint)color;
                    shapes.Add(m);
                }
            }

            // --- VERTICES ---
            if (parsed.VerticesList != null)
            {
                foreach (var (x, y, z, color) in parsed.VerticesList)
                {
                    var m = CreateBase("VERTEX");
                    m.Start_x = x;
                    m.Start_y = y;
                    m.Start_z = z;
                    m.Color = (uint)color;
                    shapes.Add(m);
                }
            }

            // --- Finally update database ---
            await Task.Run(() => ImportDatatoDatabase("CadTable", shapes));
        }
    }
}

```

## 🍄DbHelper.cs
```csharp
# region 🥔 MIT License
//
// Copyright (c) 2025 🥔
//
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software"), to deal
// in the Software without restriction, including without limitation the rights
// to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
// copies of the Software, and to permit persons to whom the Software is
// furnished to do so, subject to the following conditions:
//
// 1. The above copyright notice, along with this permission notice, must be 
// included in all copies or substantial portions of the Software, as well as
// any derivative works. This is done to ensure that anyone who uses or modifies
// the software is aware of the licensing terms under which it is distributed.
// The inclusion of this license allows future users to easily reference the 
// original terms of use, protecting both the software's authors and the recipients 
// from any legal disputes or misunderstandings. The copyright notice should remain 
// intact and be part of the software package, even when the software is modified
// or redistributed in altered forms.
//
// 2. The Software may be modified, but the license text and copyright notice
// must be retained in the modified version, including in documentation or
// other materials provided with the modified software. This clause allows others
// to modify the software for their purposes, ensuring that the original authors
// are acknowledged in the modified version. It also ensures that any modifications
// made by future contributors do not mislead users into thinking the software
// is from a different source. By keeping the license intact, it creates a 
// clear line of responsibility for the software, including both original and
// modified versions.
//
// 3. The software is provided "as is," without warranty of any kind, either
// express or implied, including but not limited to the warranties of
// merchantability, fitness for a particular purpose, and non-infringement. In
// no event shall the authors or copyright holders be liable for any claim,
// damages, or other liability, whether in an action of contract, tort, or otherwise,
// arising from, out of, or in connection with the software or the use or other
// dealings in the software. This is the most crucial part of the license, as it
// ensures that the software is provided without any guarantees. If a user
// encounters a problem or is harmed by using the software, the authors are
// not responsible for any loss, damage, or injury caused. It limits legal
// liability for the original authors, shielding them from lawsuits that could
// arise from unforeseen circumstances or errors in the software. This clause 
// ensures that users take full responsibility for how they use the software.
//
// 4. By using, copying, modifying, merging, publishing, distributing, sublicensing,
// or selling copies of the Software, you are agreeing to abide by the terms and
// conditions set forth in this license. This section reinforces that anyone 
// who engages with the software in any form must comply with the conditions 
// outlined in this license. It serves as a reminder that legal obligations 
// exist when distributing or using the software. This helps avoid misuse 
// of the software by setting clear terms about its intended use and redistribution.
//
// 5. The License also allows you to sublicense the Software. In doing so, you are
// allowed to transfer the rights and obligations of this license to others who
// use the Software, provided that they also adhere to the terms of the MIT License.
// This section acknowledges that the software can be sublicensed to third parties,
// with the condition that they must also agree to the terms of the MIT License. 
// The sublicensing provision allows for the distribution and commercial 
// redistribution of the software while ensuring that the original license 
// and terms continue to be applied to those who receive the software or 
// derivative works, making it a flexible and business-friendly open-source license.
//
// 6. The authors and copyright holders shall not be responsible for any legal action,
// including but not limited to claims related to intellectual property rights,
// contractual obligations, product liability, or other matters arising from
// the use, modification, or distribution of this Software. This clause provides
// additional legal protection to the authors of the software. It specifies that,
// despite contributing to the software, the authors cannot be held responsible
// for any legal actions related to the use of the software. This is particularly
// important for open-source projects, as it ensures that developers are not
// financially liable or legally accountable for issues that might arise in
// the use or distribution of the software, especially if the software is 
// modified or integrated into commercial products.
//
// IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM,
// DAMAGES, OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT, OR OTHERWISE,
// ARISING FROM, OUT OF, OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS
// IN THE SOFTWARE. By using this software, you accept all responsibility for its
// use in your own application, and you waive any claims or actions against the authors
// related to its use, modification, or distribution. This restates and reinforces
// that the authors are not liable for anything that happens with the software, 
// putting full responsibility on the end user and making it clear that they are
// responsible for the software’s implementation in their specific environment.
//
// This software is open-source and made freely available for use in both personal
// and commercial projects under the conditions specified in the MIT License.
// By utilizing this software, you are granted the rights and freedoms described
// herein to utilize, share, and adapt the Software for any purpose, subject to the
// compliance with the terms outlined in this license agreement. This means that 
// users can freely use the software, both for personal and commercial projects, 
// as string as they follow the terms of the MIT License, which permits flexibility 
// while safeguarding the interests of the original authors.
//
// This license grants wide-reaching permissions while protecting the original
// authors from liabilities and providing a clear understanding of the terms
// under which the Software may be used, modified, and shared. It is designed to
// be simple and permissive, ensuring that others can benefit from the Software
// in a flexible manner while acknowledging the original work and protecting the
// authors from legal exposure.
//
// The MIT License is one of the most permissive and commonly used open-source
// licenses, designed to maximize code usage while limiting the authors' liability.
//
// If you have any questions about the terms or usage of this license, you should
// consult a legal professional to fully understand your rights and obligations
// under the terms of the MIT License.
//
// Copyright © 2025 🥔
//
// The license statement above is placed at the top of the code to ensure
// that all users and developers who access or use the code understand their
// rights and responsibilities under the terms of the MIT License. By including
// this comprehensive license text at the beginning of your source code file,
// you make it clear that the code is open-source and grant others the necessary
// permissions to use, modify, and distribute the code. This also ensures that 
// the legal aspects of the software’s use are well-documented and transparent,
// offering legal protection to both the software authors and end users.
//
// All legal rights for the software, such as the ability to distribute and modify
// it, are provided under the MIT License, ensuring that the software remains 
// free and open-source while protecting the interests of the developers who contribute
// to it. The license ensures that all subsequent versions of the software adhere
// to the same conditions, promoting consistency in terms of usage and distribution.
//
// This license is designed to encourage the development of high-quality, widely
// used, open-source software by providing clear guidelines on the use of the code,
// promoting wide adoption while limiting legal exposure for developers. By choosing
// the MIT License, the authors express their intention for the software to be used
// freely, with minimal restrictions, while also protecting their own interests and
// clarifying the legal framework under which the software operates.
//
// This file contains multiple classes and converters used in the application
// to handle specific data manipulations and interactions with a SQLite database.
//
// Key Features:
// - This file allows the conversion and formatting of values in a way that is essential for the 
//   application’s data-binding scenarios, such as applying multiplication/division calculations 
//   based on user-defined parameters.
// - The MessageBoxHelper class simplifies the process of displaying consistent messages in the 
//   UI, ensuring that message boxes are localized and tailored to the application's needs.
// - The DBHelper class offers an abstraction layer over SQLite interactions, allowing the 
//   application to easily update and manage data stored in a local SQLite database.
// - The TypeCastingHelper class adds versatility in handling data collections and DbSets of varying types,
//   making it easier to work with dynamic lists and database contexts in a type-safe manner.
//
// The code is designed to be modular, supporting extendability in terms of both database 
// interactions and UI message management. The various converters and helpers can be reused 
// across different parts of the application where similar functionality is needed, promoting 
// clean and maintainable code.
#endregion
using Fw.Data;
using Fw.Models;
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;
using Npgsql;
using NpgsqlTypes;
using System.ComponentModel.DataAnnotations.Schema;
using System.Data.Common;
using System.Diagnostics;
using System.IO;
using System.Linq.Expressions;
using System.Reflection;
using System.Security.Cryptography;
using System.Text;
using System.Text.Json;
using System.Text.RegularExpressions;
using static Fw.Helpers.NpgsqlHelper;
using static Fw.StaticMenu.DynamicMenuItem.Helpers.DxfHelper;
namespace Fw.Helpers
{
    /// <summary>
    /// This static class contains helper methods for interacting with the Entity Framework DbContext and DbSets.
    /// It provides functionalities for operations such as retrieving the table name associated with a DbSet,
    /// and performing add, update, or delete operations on entities in the database.
    /// This class contains helper methods to interact with Entity Framework's DbContext and DbSet for CRUD operations.
    /// It includes functionalities such as retrieving the table name from the DbSet of a given entity type,
    /// and performing add, update, and delete operations on records in the database.
    /// </summary>
    public static class DbHelper
    {
        public static DateTime startTime;
        public static Guid GuidFromString(string input)
        {
            using (var md5 = MD5.Create())
            {
                var hash = md5.ComputeHash(Encoding.UTF8.GetBytes(input));
                return new Guid(hash); // first 16 bytes
            }
        }
        public static int ExtractNumber(string title)
        {
            if (string.IsNullOrWhiteSpace(title))
                return int.MinValue; // ensure empty titles appear last when descending

            // Extract the first number found in the string (e.g. "10段目" → 10)
            var match = Regex.Match(title, @"\d+");
            if (match.Success && int.TryParse(match.Value, out int number))
                return number;

            return int.MinValue;
        }
        public static string EnsureTempDbPath()
        {
            string tempFolderPath = AppDbConfig.TempFolderPath;
            string tempDbPath = Path.Combine(tempFolderPath, AppDbConfig.TempDbName);
            if (!Directory.Exists(tempFolderPath))
                Directory.CreateDirectory(tempFolderPath);
            return tempDbPath;
        }
        public static async Task CopyTableAsync(Type type, string tempDbPath)
        {
            string tableName = GetTableNameByTypeFromDbSet(type);
            await CreateTempTableAsync(type, tempDbPath, tableName).Run(_ => FetchDataFromMainDbAsync(type).RunAsync(dataList => InsertDataIntoTempDbAsync(type, dataList)));
        }
        private static async Task CreateTempTableAsync(Type type, string tempDbPath, string tableName)
        {
            var method = typeof(DbHelper)
                .GetMethod(nameof(CreateTableIfNotExistsAsync))
                ?.MakeGenericMethod(type);
            if (method != null)
                await (Task)method.Invoke(null, new object[] { tempDbPath, tableName });
        }
        private static async Task<IEnumerable<object>> FetchDataFromMainDbAsync(Type type)
        {
            var method = typeof(DbHelper)
                .GetMethod(nameof(FetchAllDataAsync))
                ?.MakeGenericMethod(type);
            using var db = new AppDbContext();
            var fetchTask = (Task)method?.Invoke(null, new object[] { db });
            await fetchTask.ConfigureAwait(false);
            var result = fetchTask.GetType().GetProperty("Result")?.GetValue(fetchTask);
            return (IEnumerable<object>)result;
        }
        public static async Task InsertDataIntoTempDbAsync(Type type, IEnumerable<object> data)
        {
            var method = typeof(DbHelper).GetMethod(nameof(InsertAsync))?.MakeGenericMethod(type);
            await Task.WhenAll(data.Select(item => ((Task)method.Invoke(null, new object[] { item, "potato" })).RunAsync(() => Task.CompletedTask)));
        }
        public static async Task<List<T>> FetchAllDataAsync<T>(AppDbContext dbContext) where T : class
        {
            return await dbContext.Set<T>().ToListAsync();
        }
        public static List<Type> GetAllEntityTypes()
        {
            using var dbContext = new AppDbContext();
            return dbContext.Model.GetEntityTypes().Select(t => t.ClrType).Distinct().ToList();
        }
        public static void SyncExistingModelsOnly()
        {
            using var mainDb = new AppDbContext();
            using var tempDb = new TempDbContext();
            var method = typeof(DbHelper).GetMethod(nameof(OptimizedSync));
            if (method == null)
                throw new InvalidOperationException("Could not find OptimizedSync method.");
            var typesToSkip = new HashSet<Type>
            {
                typeof(CadDataModel) 
            };
            var modelTypes = typeof(AppDbContext)
                .GetProperties()
                .Where(p => p.PropertyType.IsGenericType &&
                            p.PropertyType.GetGenericTypeDefinition() == typeof(DbSet<>))
                .Select(p => p.PropertyType.GetGenericArguments()[0])
                .ToList();
            var tableNames = GetExistingTableNames(tempDb);
            foreach (var modelType in modelTypes)
            {
                // ✅ Skip if in the skip list
                if (typesToSkip.Contains(modelType))
                    continue;

                var tableName = GetTableName(modelType);

                if (!tableNames.Contains(tableName, StringComparer.OrdinalIgnoreCase))
                    continue; // Skip if table doesn't exist in Temp DB

                var genericMethod = method.MakeGenericMethod(modelType);
                genericMethod.Invoke(null, new object[] { mainDb, tempDb });
            }
            // Inform MainWindow about unsynced changes
            if (System.Windows.Application.Current.MainWindow is MainWindow mainWindow)
            {
                mainWindow.MarkAsUnsynced();
            }
            // Notify FwData about the SQLite change
            FwData.GetInstatnce().RaiseSQLiteChangeRequested();
        }
        private static string GetTableName(Type entityType)
        {
            var entity = new AppDbContext().Model.FindEntityType(entityType);
            return entity?.GetTableName() ?? entityType.Name;
        }
        private static HashSet<string> GetExistingTableNames(DbContext db)
        {
            var connection = db.Database.GetDbConnection();
            connection.Open();

            var command = connection.CreateCommand();
            command.CommandText = "SELECT name FROM sqlite_master WHERE type = 'table';";

            var tableNames = new HashSet<string>();
            using var reader = command.ExecuteReader();
            while (reader.Read())
            {
                tableNames.Add(reader.GetString(0));
            }

            return tableNames;
        }
        public static void OptimizedSync<potato>(AppDbContext mainDb, TempDbContext tempDb) where potato : class
        {
            //var keyProp = GetProperty(typeof(potato), "Id");
            var keyProp = new[] { GetProperty(typeof(potato), "Id"), GetProperty(typeof(potato), "Spec") };
            var delProp = GetProperty(typeof(potato), "Deleteable");

            var tempData = LoadTempData<potato>(tempDb, keyProp, delProp);
            var mainDataDict = LoadMainData<potato>(mainDb, keyProp);

            var (toInsert, toUpdate, toDelete) = CategorizeChanges(tempData, mainDataDict, keyProp, delProp);

            ApplyChanges(mainDb, toInsert, toUpdate, toDelete);
        }
        private static PropertyInfo GetProperty(Type type, string propName)
        {
            var prop = type.GetProperty(propName);
            if (prop == null)
                throw new InvalidOperationException($"{type.Name} must have '{propName}' property.");
            return prop;
        }
        private static List<potato> LoadTempData<potato>(TempDbContext tempDb, PropertyInfo[] keyProp, PropertyInfo delProp) where potato : class
        {
            // Loads temp data into memory
            return tempDb.Set<potato>().AsNoTracking().ToList();
        }
        private static Dictionary<string, potato> LoadMainData<potato>(AppDbContext mainDb, PropertyInfo[] keyProps) where potato : class
        {
            // Loads main data into dictionary keyed by Id
            //return mainDb.Set<potato>().ToDictionary(x => Convert.ToInt64(keyProp.GetValue(x)), x => x);
            return mainDb.Set<potato>()
                 .ToDictionary(x => GetCompositeKey(x, keyProps), x => x);
        }
        private static (List<potato> toInsert, List<(potato existing, potato updated)> toUpdate, List<potato> toDelete)CategorizeChanges<potato>(List<potato> tempData,Dictionary<string, potato> mainDataDict,PropertyInfo[] keyProps,PropertyInfo delProp) where potato : class
        {
            var toInsert = new List<potato>();
            var toUpdate = new List<(potato, potato)>();
            var toDelete = new List<potato>();
            foreach (var temp in tempData)
            {
                var key = GetCompositeKey(temp, keyProps);
                var deleteable = Convert.ToInt32(delProp.GetValue(temp));
                if (mainDataDict.TryGetValue(key, out var main))
                {
                    //if (deleteable == -1)
                    //    toDelete.Add(main);
                    //else
                    toUpdate.Add((main, temp));
                }
                else
                {
                    if (deleteable != -1)
                        toInsert.Add(temp);
                }
            }
            return (toInsert, toUpdate, toDelete);
        }
        private static void ApplyChanges<potato>(AppDbContext mainDb,List<potato> toInsert,List<(potato existing, potato updated)> toUpdate,List<potato> toDelete) where potato : class
        {
            var set = mainDb.Set<potato>();

            if (toDelete.Count > 0)
                set.RemoveRange(toDelete);

            foreach (var (existing, updated) in toUpdate)
                mainDb.Entry(existing).CurrentValues.SetValues(updated);

            if (toInsert.Count > 0)
                set.AddRange(toInsert);

            mainDb.SaveChanges();
        }
        public static async Task CreateTableIfNotExistsAsync<T>(string dbPath, string tableName) where T : class
        {
            using var connection = new SqliteConnection($"Data Source={dbPath}");
            await connection.OpenAsync();

            var columnDefs = BuildColumnDefinitions<T>();
            // Wrap tableName in quotes to prevent SQL injection or reserved word issues
            var sql = $"CREATE TABLE IF NOT EXISTS \"{tableName}\" ({columnDefs});";

            await ExecuteNonQueryAsync(connection, sql);
        }
        private static async Task ExecuteNonQueryAsync(SqliteConnection connection, string sql)
        {
            using var command = new SqliteCommand(sql, connection);
            await command.ExecuteNonQueryAsync();
        }
        private static string BuildColumnDefinitions<potato>()
        {
            var properties = typeof(potato).GetProperties()
                .Where(p => p.CanRead)
                .ToList();

            return string.Join(", ", properties.Select(BuildColumnDefinition));
        }
        private static string BuildColumnDefinition(PropertyInfo prop)
        {
            string columnType = GetSQLiteType(prop.PropertyType);
            if (prop.Name.Equals("Id", StringComparison.OrdinalIgnoreCase) &&
                (prop.PropertyType == typeof(int) || prop.PropertyType == typeof(string)))
            {
                return $"{prop.Name} INTEGER PRIMARY KEY AUTOINCREMENT";
            }
            return $"{prop.Name} {columnType}";
        }
        public static async Task DeleteAsync<potato>(string columnName, object columnValue, string? dbKey = null) where potato : class
        {
            await DbContextHelper.UseTempDbContextAsync(async dbContext =>
            {
                var parameter = Expression.Parameter(typeof(potato), "x");
                var property = Expression.Property(parameter, columnName);
                var constant = Expression.Constant(columnValue);

                // Handle nullable or mismatched types
                Expression equal;
                if (property.Type != constant.Type)
                {
                    var convertedConstant = Expression.Convert(constant, property.Type);
                    equal = Expression.Equal(property, convertedConstant);
                }
                else
                {
                    equal = Expression.Equal(property, constant);
                }

                var predicate = Expression.Lambda<Func<potato, bool>>(equal, parameter);

                var entities = await dbContext.Set<potato>().Where(predicate).ToListAsync();
                if (entities.Any())
                {
                    dbContext.Set<potato>().RemoveRange(entities);
                }
            });
        }
        private static T Cloned<T>(T a) where T : class, new()
        {
            T b = new T();
            var c = typeof(T).GetProperties();
            foreach (var d in c)
            {
                if (!d.CanRead || !d.CanWrite)
                    continue;
                if (d.Name == "\x49\x64" && (d.PropertyType == typeof(int) || d.PropertyType == typeof(string)))
                    continue;
                try
                {
                    var e = d.GetValue(a, null);
                    d.SetValue(b, e, null);
                }
                catch { }
            }
            return b;
        }
        public static async Task InsertAsync<potato>(potato item, string? dbKey = null) where potato : class, new()
        {
            await DbContextHelper.UseTempDbContextAsync(async dbContext =>
            {
                await dbContext.Set<potato>().AddAsync(item);
            });
        }
        public static async Task InsertTempAsync<potato>(potato item, string? dbKey = null) where potato : class, IHasId, new()
        {
            await DbContextHelper.UseTempDbContextAsync(async dbContext =>
            {
                await TrySetDataIndexAsync(item, dbContext);
                AssignNewGuid(item);
                await dbContext.Set<potato>().AddAsync(item);
            });
        }
        private static async Task InsertNewItemsAsync<potato>(DbSet<potato> set, List<potato> newItems) where potato : class, IHasId, new()
        {
            await set.AddRangeAsync(newItems);
        }
        private static async Task TrySetDataIndexAsync<potato>(potato item, DbContext dbContext) where potato : class
        {
            var prop = typeof(potato).GetProperty("DataIndex");
            if (prop == null) return;
            var list = await dbContext.Set<potato>().AsNoTracking().ToListAsync();
            int maxIndex = list.Select(e => (int?)prop.GetValue(e)).Max() ?? 0;
            prop.SetValue(item, maxIndex + 1);
        }
        private static void AssignNewGuid<potato>(potato item) where potato : class, IHasId
        {
            item.Id = NewUuid7();
        }
        /// <summary>
        /// Upserts a collection of entities using Entity Framework in a performant batch operation.
        /// </summary>
        /// <typeparam name="potato">Entity type implementing IHasId.</typeparam>
        /// <param name="items">Entities to insert or update.</param>
        /// <param name="dbKey">Optional database key for context resolution.</param>
        /// <returns>A task representing the asynchronous operation.</returns>
        public static async Task UpdateDatabaseEFAsync<potato>(IEnumerable<potato> items, string? dbKey = null)where potato : class, IHasId, new()
        {
            if (items == null || !items.Any())
                return;
            await DbContextHelper.UseTempDbContextAsync(async context =>
            {
                var set = context.Set<potato>();
                var itemList = items.ToList();
                var existingMap = await GetExistingEntityMapAsync(set, itemList);
                var newItems = GetNewItems(itemList, existingMap);
                await InsertNewItemsAsync(set, newItems);
                UpdateExistingItems(context, itemList, existingMap);
            });
        }
        private static async Task<Dictionary<Guid, potato>> GetExistingEntityMapAsync<potato>(DbSet<potato> set,List<potato> itemList)where potato : class, IHasId, new()
        {
            var itemIds = itemList.Select(i => i.Id).ToHashSet();
            var existingEntities = await set.Where(e => itemIds.Contains(e.Id)).ToListAsync();
            return existingEntities.ToDictionary(e => e.Id);
        }
        private static List<potato> GetNewItems<potato>(List<potato> itemList,Dictionary<Guid, potato> existingMap)where potato : class, IHasId, new()
        {
            return itemList.Where(i => !existingMap.ContainsKey(i.Id)).ToList();
        }
        private static void UpdateExistingItems<potato>(DbContext context,List<potato> itemList,Dictionary<Guid, potato> existingMap)where potato : class, IHasId, new()
        {
            var itemMap = itemList.ToDictionary(i => i.Id);

            foreach (var existing in existingMap.Values)
            {
                if (itemMap.TryGetValue(existing.Id, out var updatedItem))
                {
                    context.Entry(existing).CurrentValues.SetValues(updatedItem);
                }
            }
        }
        public static async Task UpdateEFTempDatabase<T>(T item, string? dbKey = null) where T : class, IHasId
        {
            await DbContextHelper.UseTempDbContextAsync(async dbContext =>
            {
                var existingEntity = await dbContext.Set<T>().FindAsync(item.Id, item.Spec);
                if (existingEntity != null)
                {
                    dbContext.Entry(existingEntity).CurrentValues.SetValues(item);
                }
            });
        }
        public static async Task<bool> TableExistsAsync(string dbPath, string tableName)
        {
            using var connection = new SqliteConnection($"Data Source={dbPath}");
            await connection.OpenAsync();

            string sql = "SELECT name FROM sqlite_master WHERE type='table' AND name = @tableName;";
            using var command = new SqliteCommand(sql, connection);
            command.Parameters.AddWithValue("@tableName", tableName);

            var result = await command.ExecuteScalarAsync();
            return result != null && result != DBNull.Value;
        }
        public static bool HasColumn(this DbDataReader reader, string columnName)
        {
            for (int i = 0; i < reader.FieldCount; i++)
            {
                if (reader.GetName(i).Equals(columnName, StringComparison.OrdinalIgnoreCase))
                    return true;
            }
            return false;
        }
        public static async Task UpdateDatabaseWhereAsync<potato>(Dictionary<string, object> updatedValues,Dictionary<string, object> conditions,string? dbKey = null) where potato : class
        {
            try
            {
                using var dbContext = CreateDbContext(dbKey);
                var matchedEntities = GetMatchedEntities<potato>(dbContext, conditions);
                if (!matchedEntities.Any())
                {
                    Console.WriteLine("No Data");
                    return;
                }
                ApplyUpdatedValues(matchedEntities, updatedValues);
                await dbContext.SaveChangesAsync();
            }
            catch (Exception ex)
            {
                Console.Error.WriteLine($"Error updating database: {ex.Message}");
            }
        }
        public static int ToIntFromGuid(Guid guid)
        {
            // Only valid if your GuidFromString always encodes integer in same location
            return BitConverter.ToInt32(guid.ToByteArray(), 0);
        }
        private static TempDbContext CreateDbContext(string? dbKey)
        {
            // Future use of dbKey for choosing different databases.
            return new TempDbContext();
        }
        private static void ApplyUpdatedValues<T>(IEnumerable<T> entities, Dictionary<string, object> updatedValues) where T : class
        {
            foreach (var (propertyName, value) in updatedValues)
            {
                if (!GetWritableProperties<T>(updatedValues).TryGetValue(propertyName, out var propInfo))
                    continue;
                UpdateEntities(entities, propInfo, value);
            }
        }
        private static Dictionary<string, PropertyInfo> GetWritableProperties<T>(Dictionary<string, object> updatedValues) where T : class => typeof(T).GetProperties().Where(p => p.CanWrite && updatedValues.ContainsKey(p.Name)).ToDictionary(p => p.Name, p => p);
        private static void UpdateEntities<T>(IEnumerable<T> entities, PropertyInfo propInfo, object value) where T : class => SetPropertyForAll(entities, propInfo, ConvertValue(value, propInfo.PropertyType));
        private static object ConvertValue(object value, Type propertyType) => Convert.ChangeType(value, Nullable.GetUnderlyingType(propertyType) ?? propertyType);
        private static void SetPropertyForAll<T>(IEnumerable<T> entities, PropertyInfo propInfo, object convertedValue) where T : class
        {
            foreach (var entity in entities) propInfo.SetValue(entity, convertedValue);
        }
        private static List<potato> GetMatchedEntities<potato>(TempDbContext dbContext, Dictionary<string, object> conditions) where potato : class
        {
            var query = dbContext.Set<potato>().AsQueryable();

            foreach (var condition in conditions)
            {
                var parameter = Expression.Parameter(typeof(potato), "x");
                var property = Expression.Property(parameter, condition.Key);
                var constant = Expression.Constant(condition.Value);
                var equality = Expression.Equal(property, Expression.Convert(constant, property.Type));
                var lambda = Expression.Lambda<Func<potato, bool>>(equality, parameter);
                query = query.Where(lambda);
            }
            return query.ToList();
        }
        private static void ApplyUpdatedValues<potato>(object entity, Dictionary<string, object> updatedValues)
        {
            foreach (var update in updatedValues)
            {
                var property = typeof(potato).GetProperty(update.Key);

                if (property != null && property.CanWrite)
                {
                    try
                    {
                        object? convertedValue = ConvertToPropertyType(update.Value, property.PropertyType);
                        property.SetValue(entity, convertedValue);
                    }
                    catch (Exception ex)
                    {
                        Console.WriteLine($"Error setting property '{update.Key}': {ex.Message}");
                    }
                }
            }
        }
        private static object? ConvertToPropertyType(object value, Type targetType)
        {
            if (targetType.IsGenericType && targetType.GetGenericTypeDefinition() == typeof(Nullable<>))
            {
                if (value == null || string.IsNullOrWhiteSpace(value.ToString()))
                    return null;

                var innerType = Nullable.GetUnderlyingType(targetType)!;
                return Convert.ChangeType(value, innerType);
            }

            return Convert.ChangeType(value, targetType);
        }
        private static string GetSQLiteType(Type type)
        {
            if (type == typeof(int) || type == typeof(string)) return "INTEGER";
            if (type == typeof(double) || type == typeof(float) || type == typeof(decimal)) return "REAL";
            if (type == typeof(bool)) return "BOOLEAN";
            if (type == typeof(DateTime)) return "TEXT"; // stored as ISO 8601 string
            return "TEXT"; // default to TEXT for string and others
        }
        public static void NormalizeModelProperties<T>(IEnumerable<T> models)
        {
            foreach (var model in models)
            {
                var props = model.GetType()
                                 .GetProperties(BindingFlags.Public | BindingFlags.Instance)
                                 .Where(p => p.CanRead && p.CanWrite);

                foreach (var prop in props)
                {
                    var propType = prop.PropertyType;

                    if (propType == typeof(string))
                    {
                        var value = prop.GetValue(model) as string;
                        if (value == null)
                            prop.SetValue(model, "");
                    }
                    else if (propType == typeof(double) || propType == typeof(float))
                    {
                        var value = prop.GetValue(model);
                        if (value == null)
                            prop.SetValue(model, 0.0);
                    }
                    else if (propType == typeof(double?) || propType == typeof(float?))
                    {
                        var value = prop.GetValue(model);
                        if (value == null)
                            prop.SetValue(model, 0.0);
                    }
                    else if (propType == typeof(int) || propType == typeof(int?) ||
                             propType == typeof(string) ||
                             propType == typeof(uint) || propType == typeof(uint?))
                    {
                        var value = prop.GetValue(model);
                        if (value == null)
                            prop.SetValue(model, 0);
                    }
                }
            }
        }
        private static void LogError(string message)
        {
            // Implement logging here: log to file, event viewer, or monitoring system
            Console.WriteLine($"[ERROR] {DateTime.Now}: {message}");
        }
        private static void LogError(string message, Exception ex)
        {
            // Replace with your logging framework or file output
            Console.WriteLine($"[ERROR] {DateTime.Now:yyyy-MM-dd HH:mm:ss} {message}");
            Console.WriteLine(ex.ToString());
        }
        public static async Task<List<potato>> LoadDataFromDatabaseAllTimeAsync<potato>(Expression<Func<potato, bool>> whereCondition, string titleText, string spec) where potato : class, new()
        {
            try
            {
                titleText.Run(t =>
                {
                    if (string.IsNullOrWhiteSpace(t))
                        throw new ArgumentException("TitleText must not be empty.", nameof(titleText));
                });

                spec.Run(s =>
                {
                    if (string.IsNullOrWhiteSpace(s))
                        throw new ArgumentException("Spec must not be empty.", nameof(spec));
                });

                using var dbContext = new AppDbContext();

                dbContext.Run(db => EnsureAppDatabaseCreated(db));

               return await Task.FromResult(dbContext)
                    .RunAsync(async db =>
                    {
                        var query = GetQuery(whereCondition, titleText, spec);
                        var data = await FetchAppDataAsync(db, query).ConfigureAwait(false);
                        return data ?? new List<potato>();
                    })
                    .ConfigureAwait(false);
            }
            catch (UnauthorizedAccessException uaEx)
            {
                LogError("Access denied to file or directory: " + uaEx.Message);
                return new List<potato>();
            }
            catch (DbUpdateException dbEx)
            {
                LogError("Database access error: " + dbEx.Message);
                return new List<potato>();
            }
            catch (IOException ioEx)
            {
                LogError("File I/O error: " + ioEx.Message);
                return new List<potato>();
            }
            catch (Exception ex)
            {
                LogError("Unexpected error in LoadDataFromDatabaseAllTimeAsync: " + ex.Message);
                return new List<potato>();
            }
        }
        public static async Task<List<T>> LoadDataFromDatabaseAsync<T>(Expression<Func<T, bool>> whereCondition) where T : class, new()
        {
            try
            {
                if (whereCondition == null)
                    throw new ArgumentNullException(nameof(whereCondition), "Query condition cannot be null.");

                // Use a new instance of the AppDbContext to interact with the database.
                // The `using` statement ensures that the dbContext is disposed of properly after usage, 
                // which is critical for releasing database connections and resources.
                using var dbContext = new AppDbContext();

                // Ensure that the database is created if it doesn't already exist.
                // This is important for ensuring that the application is connected to a valid database.
                EnsureAppDatabaseCreated(dbContext);

                // Fetch the data from the database asynchronously, passing the generated query expression.
                // The await keyword ensures that the method doesn't block the thread while fetching data.
                // The result is returned as a list of entities that match the query.
                var result = await FetchAppDataAsync(dbContext, whereCondition);

                return result ?? new List<T>();

                /*
                // SignalR Call
                var signalR = new SignalRClient();
                await signalR.StartAsync();
                var result = await signalR.GetFilteredDataAsync(null, whereCondition, "Spec");

                return result ?? new List<T>();
                */
            }
            catch (DbUpdateException dbEx)
            {
                LogError("Database update error: " + dbEx.Message);
                return new List<T>();
            }
            catch (InvalidOperationException invEx)
            {
                LogError("Invalid database operation: " + invEx.Message);
                return new List<T>();
            }
            catch (Exception ex)
            {
                LogError("Unexpected error in LoadDataFromDatabaseAsync: " + ex.Message);
                return new List<T>();
            }
        }
        /// <summary>
        /// Generates an expression that represents the query condition to filter data from the database.
        /// This method returns a filter condition, either based on the provided `whereCondition`
        /// or, if it's null, a default condition that matches the `Spec` property with the provided `TitleText`.
        /// </summary>
        /// <typeparam name="T">The entity type to generate the query for. This must be a class.</typeparam>
        /// <param name="whereCondition">The expression to filter data, which can be null if no condition is provided.</param>
        /// <param name="TitleText">The default title text used for filtering if no condition is provided.</param>
        /// <returns>An expression representing the query condition to filter data from the database.</returns>
        public static Expression<Func<T, bool>> GetQuery<T>(Expression<Func<T, bool>> whereCondition, string TitleText, string spec) where T : class
        {
            // If the whereCondition is provided, use it, otherwise use the default query filtering by 'Spec' property and TitleText.
            // The 'EF.Property<string>(item, "Spec")' accesses the 'Spec' property dynamically using Entity Framework's reflection-based method.
            // This method allows the application to create an expression that matches the 'Spec' property against the 'TitleText' value.
            return whereCondition ?? (item => EF.Property<string>(item, spec) == TitleText && EF.Property<int>(item, "Deleteable") != -1);
        }
        public static Expression<Func<T, bool>> GetQuery<T>(Expression<Func<T, bool>> whereCondition) where T : class
        {
            // If the whereCondition is provided, use it, otherwise use the default query filtering by 'Spec' property and TitleText.
            // The 'EF.Property<string>(item, "Spec")' accesses the 'Spec' property dynamically using Entity Framework's reflection-based method.
            // This method allows the application to create an expression that matches the 'Spec' property against the 'TitleText' value.
            return whereCondition ?? (item => EF.Property<int>(item, "Deleteable") != -1);
        }
        /// <summary>
        /// Checks whether the specified temporary JSON file already exists.
        /// This method is useful for determining whether the data is already cached in the JSON file.
        /// </summary>
        /// <param name="tempJsonFile">The path to the temporary JSON file.</param>
        /// <returns>True if the file exists; otherwise, false.</returns>
        private static bool IsJsonFilePresent(string tempJsonFile)
        {
            // The File.Exists method checks if the file exists at the provided path.
            // It returns true if the file is present, indicating that the application can use the file instead of querying the database.
            return File.Exists(tempJsonFile);
        }
        /// <summary>
        /// Ensures that the directory for the temporary JSON file exists.
        /// If the directory does not exist, it creates the directory structure.
        /// </summary>
        /// <param name="tempJsonFile">The path to the temporary JSON file.</param>
        private static void EnsureDirectoryExists(string tempJsonFile)
        {
            // Get the directory part of the given file path by using Path.GetDirectoryName().
            // This method extracts the folder part of the file path, without the actual file name.
            // If the directory doesn’t exist, the next line will create it.
            if (!Directory.Exists(Path.GetDirectoryName(tempJsonFile)))
                // Directory.CreateDirectory() creates the directory structure at the given path.
                // If the directory already exists, this method does nothing, making it safe to call even if the directory is already present.
                Directory.CreateDirectory(Path.GetDirectoryName(tempJsonFile));
        }
        /// <summary>
        /// Ensures that the database is created if it doesn't already exist.
        /// This method is typically used during application startup to guarantee that the necessary database schema is present.
        /// </summary>
        /// <param name="dbContext">The database context to use for interacting with the database.</param>
        public static void EnsureTempDatabaseCreated(TempDbContext dbContext)
        {
            // The EnsureCreated method attempts to create the database if it doesn’t exist.
            // This method does not apply any migrations and is generally used for development purposes
            // to quickly set up the database with an empty schema if needed.
            dbContext.Database.EnsureCreated(); // Ensure the database is created if it doesn't exist.
        }
        public static void EnsureDatabaseCreated(AppDbContext dbContext)
        {
            // The EnsureCreated method attempts to create the database if it doesn’t exist.
            // This method does not apply any migrations and is generally used for development purposes
            // to quickly set up the database with an empty schema if needed.
            dbContext.Database.EnsureCreated(); // Ensure the database is created if it doesn't exist.
        }
        public static void EnsureAppDatabaseCreated(AppDbContext dbContext)
        {
            // The EnsureCreated method attempts to create the database if it doesn’t exist.
            // This method does not apply any migrations and is generally used for development purposes
            // to quickly set up the database with an empty schema if needed.
            dbContext.Database.EnsureCreated(); // Ensure the database is created if it doesn't exist.
        }
        /// <summary>
        /// Asynchronously fetches data from the database based on the provided query expression.
        /// This method uses the `query` expression to filter data from the DbSet of the entity type.
        /// </summary>
        /// <typeparam name="T">The entity type to fetch from the database.</typeparam>
        /// <param name="dbContext">The database context used to interact with the database.</param>
        /// <param name="query">The query expression to filter the data.</param>
        /// <returns>A task representing the asynchronous operation that returns the list of matching entities.</returns>
        public static async Task<List<T>> FetchTempDataAsync<T>(TempDbContext dbContext, Expression<Func<T, bool>> query) where T : class
        {
            // The `dbContext.Set<T>()` method provides access to the DbSet of the entity type T.
            // It represents a collection of entities that can be queried from the database.
            // `Where(query)` applies the filter expression to the DbSet, ensuring that only the records matching the query are retrieved.
            // The `ToListAsync()` method executes the query asynchronously and returns the result as a list.
            return await dbContext.Set<T>().Where(query).ToListAsync();
        }
        public static async Task<List<T>> FetchDataAsync<T>(AppDbContext dbContext, Expression<Func<T, bool>> query) where T : class
        {
            // The `dbContext.Set<T>()` method provides access to the DbSet of the entity type T.
            // It represents a collection of entities that can be queried from the database.
            // `Where(query)` applies the filter expression to the DbSet, ensuring that only the records matching the query are retrieved.
            // The `ToListAsync()` method executes the query asynchronously and returns the result as a list.
            return await dbContext.Set<T>().Where(query).ToListAsync();
        }
        public static async Task<List<T>> FetchAppDataAsync<T>(AppDbContext dbContext, Expression<Func<T, bool>> query) where T : class
        {
            // The `dbContext.Set<T>()` method provides access to the DbSet of the entity type T.
            // It represents a collection of entities that can be queried from the database.
            // `Where(query)` applies the filter expression to the DbSet, ensuring that only the records matching the query are retrieved.
            // The `ToListAsync()` method executes the query asynchronously and returns the result as a list.
            return await dbContext.Set<T>().Where(query).ToListAsync();
        }
        public static string GetTableNameByTypeFromDbSet(Type entityType)
        {
            using (var dbContext = new AppDbContext())
            {
                // Get all public instance properties of the context
                var dbSetProperty = dbContext.GetType()
                                             .GetProperties(BindingFlags.Public | BindingFlags.Instance)
                                             .FirstOrDefault(p =>
                                                 p.PropertyType.IsGenericType &&
                                                 p.PropertyType.GetGenericTypeDefinition() == typeof(DbSet<>) &&
                                                 p.PropertyType.GetGenericArguments()[0] == entityType);

                if (dbSetProperty == null)
                {
                    throw new InvalidOperationException($"DbSet for type '{entityType.Name}' not found in the context.");
                }

                // Check for [Table("CustomName")] attribute on the entity type
                var tableAttribute = entityType.GetCustomAttributes(typeof(TableAttribute), false)
                                               .FirstOrDefault() as TableAttribute;

                return tableAttribute?.Name ?? dbSetProperty.Name;
            }
        }
        /// <summary>
        /// Retrieves the table name associated with a DbSet for a specific entity type.
        /// This method uses reflection to find the corresponding DbSet in the DbContext,
        /// and checks for a Table attribute on the entity type to determine the table name.
        /// If the Table attribute is not present, the name of the DbSet property itself is returned.
        /// </summary>
        /// <typeparam name="T">The entity type for which the table name is to be retrieved.</typeparam>
        /// <returns>The name of the table associated with the given entity type.</returns>
        /// <exception cref="InvalidOperationException">Thrown when the DbSet for the entity type is not found in the DbContext.</exception>
        public static string GetTableNameFromDbSet<T>() where T : class
        {
            // The "using" statement ensures that the DbContext is properly disposed after use, 
            // which is critical for resource management in EF.
            // The AppDbContext is the database context that represents the connection to the database.
            // This is instantiated in a "using" block so that it gets disposed of after the method execution ends.
            using (var dbContext = new AppDbContext())
            {
                // Here, we use reflection to inspect the properties of the DbContext class.
                // The BindingFlags.Public flag ensures that only public properties are considered,
                // while BindingFlags.Instance ensures that we look at instance-level properties.
                // The GetProperties method returns all the public instance properties of the DbContext.
                // We then use LINQ's FirstOrDefault method to find the first property of type DbSet<T>.
                var dbSetProperty = dbContext.GetType()
                                             .GetProperties(BindingFlags.Public | BindingFlags.Instance)
                                             .FirstOrDefault(p => p.PropertyType == typeof(DbSet<T>));

                // If the DbSet property is not found in the DbContext, we throw an InvalidOperationException.
                // This ensures that if the DbSet for the provided entity type T is missing in the DbContext,
                // the method provides clear feedback to the developer that the DbSet is not present.
                if (dbSetProperty == null)
                {
                    // The exception message includes the name of the type of T (i.e., the entity type)
                    // to provide more context about the error, helping the developer troubleshoot the issue.
                    throw new InvalidOperationException($"DbSet for type '{typeof(T).Name}' not found in the context.");
                }

                // If the Table attribute is present on the entity type, we use reflection to retrieve it.
                // The Table attribute in Entity Framework specifies the name of the database table 
                // that the entity type is mapped to. If the Table attribute is found, we return its Name property.
                // If the Table attribute is not present, the code proceeds to return the name of the DbSet property.
                var tableAttribute = typeof(T).GetCustomAttributes(typeof(TableAttribute), false)
                                              .FirstOrDefault() as TableAttribute;

                // If the Table attribute is present, its Name property is returned.
                // If the Table attribute is not found, we return the name of the DbSet property as a fallback.
                return tableAttribute?.Name ?? dbSetProperty.Name;
            }
        }
        /// <summary>
        /// Performs add, update, and delete operations on the provided entity lists by interacting with the specified DbSet.
        /// This method calls the AddOrUpdateRecords and DeleteRecords methods to handle the CRUD operations.
        /// </summary>
        /// <typeparam name="T">The entity type, constrained to be a class that implements IHasId (i.e., the entity must have an Id property).</typeparam>
        /// <param name="envSetupList">The list of entities to be added or updated in the database.</param>
        /// <param name="deletedList">The list of entities to be deleted from the database.</param>
        /// <param name="dbSet">The DbSet of the entity type representing the collection of entities in the database.</param>
        public static async Task DbSet<T>(List<T> envSetupList, List<T> deletedList, DbSet<T> dbSet, string idPropertyName = "Id") where T : class, IHasId
        {
            /*
            var signalR = new SignalRClient();
            await signalR.StartAsync();
            await signalR.SendJsonDataToServer(envSetupList, deletedList);
            */

            // This method orchestrates the add or update and delete operations in the database.
            // It first calls AddOrUpdateRecords to handle adding and updating the entities in the provided list.
            // Then, it calls DeleteRecords to handle the deletion of records based on the provided list.
            if (envSetupList != null) AddOrUpdateRecords(envSetupList, dbSet, idPropertyName);

            // After adding or updating records, the DeleteRecords method is called to remove entities 
            // that are marked for deletion from the database.
            if (deletedList != null) DeleteRecords(deletedList, dbSet);
        }
        /// <summary>
        /// Adds or updates records in the database based on the provided list of entities.
        /// It checks each entity in the list to see if it exists in the database (by matching the Id),
        /// and either updates the record if it exists or adds it if it's a new entity.
        /// </summary>
        /// <typeparam name="T">The entity type, constrained to be a class that implements IHasId.</typeparam>
        /// <param name="envSetupList">The list of entities to be added or updated in the database.</param>
        /// <param name="dbSet">The DbSet of the entity type representing the collection of entities in the database.</param>
        private static void AddOrUpdateRecords<T>(List<T> envSetupList, DbSet<T> dbSet, string idPropertyName = "Id") where T : class, IHasId
        {
            if (envSetupList == null || envSetupList.Count == 0)
                return; // No data to process, safe early return
            try
            {
                // A new instance of AppDbContext is created to interact with the database.
                // We use "using" here to ensure that the context is disposed of properly after we finish interacting with the database.
                using (var dbContext = new AppDbContext())
                {
                    var entityType = typeof(T);
                    var idProperty = entityType.GetProperty(idPropertyName);
                    if (idProperty == null)
                        throw new InvalidOperationException($"Type '{entityType.Name}' does not contain a property named '{idPropertyName}'.");
                    //// Disable change tracking for better performance during bulk operations
                    //dbContext.ChangeTracker.AutoDetectChangesEnabled = false;
                    // =====================================================================================================================
                    // 💡 FULL EXPLANATION: BULK UPSERT (UPDATE OR INSERT) USING ENTITY FRAMEWORK CORE (EF CORE)
                    //
                    // This block of code is designed to efficiently "upsert" a collection of items — that means:
                    //   🟢 If an item already exists in the database (based on its ID), we update its values.
                    //   🟢 If it doesn't exist, we add it as a new entry.
                    //
                    // WHY THIS IS AN EFFICIENT WAY:
                    // ---------------------------------------------------------
                    // 🔹 Instead of checking for the existence of each item one-by-one using a database call (which is slow),
                    //     we grab all relevant existing entries in one go by matching against all input IDs at once.
                    // 🔹 We store the fetched results in a Dictionary for instant lookup (like using a super-fast address book!)
                    // 🔹 This avoids the performance overhead of EF tracking and querying individually in loops.
                    // 🔹 Helps with thousands of records (bulk), and avoids common pitfalls like LINQ-to-Entities translation errors.
                    //
                    // WHEN TO USE THIS:
                    //   ✅ You are importing or syncing data in bulk (like from JSON, CSV, external system).
                    //   ✅ You want to avoid repeated database queries.
                    //   ✅ You want to update what's already in DB and add what's new — in one efficient go.
                    //
                    // =====================================================================================================================
                    // 🔢 STEP 1 — Prepare a list of all non-null and unique IDs from the incoming list of data (envSetupList).
                    //
                    // What is envSetupList?
                    //   ↪️ It's a list of items you want to save to the database. Each item has an ID property.
                    //
                    // Why we extract IDs first?
                    //   ↪️ Because we want to quickly check: "Is this ID already in the database?" without asking the database for each one.
                    //
                    // Why we use HashSet?
                    //   ↪️ Because HashSet has very fast lookup (O(1) time). Think of it like a "super-efficient yes/no" list.
                    //
                    // Why filter nulls?
                    //   ↪️ Because null IDs usually mean "new item" that hasn't been saved before — can't match to existing.
                    // =====================================================================================================================
                    //var idsToCheck = envSetupList
                    //    .Select(x => new { x.Id, x.Spec })               // 📦 Grab the ID from every item in the incoming list
                    //    .Where(id => id != null)         // 🚫 Remove any null IDs (we can't find nulls in the database)
                    //    .ToHashSet();                    // ⚡ Convert to a HashSet for fast checking later
                    var idsToCheck = envSetupList
                        .Select(x => (x.Id, x.Spec))
                        .ToList();
                    // =====================================================================================================================
                    // 🔍 STEP 2 — Query the database ONCE to get all existing records that match the IDs we collected.
                    //
                    // Why this is better:
                    //   ✅ We don't use a loop to ask the database again and again.
                    //   ✅ Instead of calling `.Find(id)` for every single item (which is slow), we do one query with `WHERE IN (...)`.
                    //   ✅ EF Core is smart — it will translate this into one optimized SQL query.
                    //
                    // Why convert to Dictionary?
                    //   ↪️ Dictionary gives you instant access to an item by ID — you don’t have to loop and search.
                    // =====================================================================================================================
                    //var existingEntities = dbContext.Set<T>()                // 🔧 Tell EF Core: “Give me the full table of type T”
                    //    .Where(e => idsToCheck.Contains(new { e.Id, e.Spec }))               // 🧪 Only get entries whose ID exists in our input list
                    //    .ToDictionary(e => new { e.Id, e.Spec });                            // 📒 Convert results to Dictionary keyed by ID for fast lookup
                    var existingEntities = dbContext.Set<T>()
                        .AsEnumerable()  // 💡 Force in-memory to allow tuple matching
                        .Where(e => idsToCheck.Contains((e.Id, e.Spec)))
                        .ToDictionary(e => (e.Id, e.Spec));
                    // =====================================================================================================================
                    // 🔄 STEP 3 — Loop through the input list and decide: "Should we update or insert?"
                    //
                    // 🔁 For every item in envSetupList:
                    //     🧠 If its ID exists in the `existingEntities` dictionary → it's already in DB → we update the values.
                    //     🌱 If not found → it's a new item → we insert it into the DB.
                    //
                    // ⚠️ Remember: EF tracks changes automatically, so this will be picked up when you call SaveChanges() later.
                    // =====================================================================================================================
                    foreach (var item in envSetupList)
                    {
                        var key = (item.Id, item.Spec);
                        ////if (item.Id != null && existingEntities.TryGetValue(key, out var dbItem))
                        if (existingEntities.TryGetValue(key, out var dbItem))
                        {
                            dbContext.Entry(dbItem).CurrentValues.SetValues(item);
                        }
                        else
                        {
                            dbContext.Set<T>().Add(item);
                        }
                    }
                    // =====================================================================================================================
                    // ✅ FINAL NOTES (Why this is better than other methods)
                    //
                    // 🧵 Traditional methods like this are slow:
                    //      foreach (var item in list)
                    //      {
                    //          if (dbContext.Set<T>().Any(x => x.Id == item.Id))
                    //              Update();
                    //          else
                    //              Add();
                    //      }
                    //
                    // 🛑 Problems with above:
                    //     🚫 Each `Any()` call makes a database round-trip — very slow for 1000s of items.
                    //     🚫 It can cause translation errors if using reflection (`idProperty.GetValue(...)`) in LINQ-to-Entities.
                    //
                    // ✅ Our approach fixes this:
                    //     🔸 One efficient DB query (instead of thousands).
                    //     🔸 Fast memory lookup using Dictionary.
                    //     🔸 Works well for large-scale imports/updates.
                    //
                    // 🧼 Summary: Clean, scalable, and future-proof way of doing mass updates/inserts in EF Core.
                    //
                    // =====================================================================================================================
                    // SaveChanges persists all changes made in the context to the database.
                    // This includes adding new entities, updating existing entities, or deleting entities.
                    // All of the entities whose states have been changed (Added, Modified, or Deleted) will be saved to the database.

                    dbContext.SaveChanges();
                    // Re-enable change tracking if you need to continue working with dbContext later
                    dbContext.ChangeTracker.AutoDetectChangesEnabled = true;
                }
            }
            catch (DbUpdateException dbEx)
            {
                LogError($"Database update error in AddOrUpdateRecords<{typeof(T).Name}>: {dbEx.Message}", dbEx);
            }
            catch (InvalidOperationException invEx)
            {
                LogError($"Invalid operation in AddOrUpdateRecords<{typeof(T).Name}>: {invEx.Message}", invEx);
            }
            catch (Exception ex)
            {
                LogError($"Unexpected error in AddOrUpdateRecords<{typeof(T).Name}>: {ex.Message}", ex);
            }
        }
        /// <summary>
        /// Deletes records from the database that are present in the provided list of entities to be deleted.
        /// This method removes the entities from the DbSet and saves the changes to the database.
        /// </summary>
        /// <typeparam name="T">The entity type, constrained to be a class that implements IHasId.</typeparam>
        /// <param name="deletedList">The list of entities to be deleted from the database.</param>
        /// <param name="dbSet">The DbSet representing the collection of entities in the database.</param>
        private static void DeleteRecords<T>(List<T> deletedList, DbSet<T> dbSet) where T : class, IHasId
        {
            try
            {
                // A new instance of AppDbContext is created to interact with the database.
                // We use "using" here to ensure that the context is disposed of properly after we finish interacting with the database.
                using (var dbContext = new AppDbContext())
                {
                    // We first filter out the records that have an Id of 0, because such records are not valid for deletion.
                    // We use LINQ's Where method to filter the deletedList and select only those items whose Id is not zero.
                    var idsToDelete = deletedList.Where(item => item.Id != Guid.Empty).Select(item => item.Id).ToList();

                    // If there are any Ids to delete (i.e., if the list is not empty), we proceed with the deletion process.
                    if (idsToDelete.Any())
                    {
                        // RemoveRange removes all the entities in the DbSet that match any of the Ids in the idsToDelete list.
                        // This operation marks the entities for deletion, and when SaveChanges is called, 
                        // these entities will be removed from the database.
                        dbContext.Set<T>().RemoveRange(dbSet.Where(item => idsToDelete.Contains(item.Id)));

                        // SaveChanges commits the changes made to the DbContext, which in this case is deleting the entities from the database.
                        dbContext.SaveChanges();
                    }
                }
            }
            catch (DbUpdateException dbEx)
            {
                // Handle issues like foreign key constraint violations
                Console.Error.WriteLine($"[ERROR] Database update failed: {dbEx.Message}");
            }
            catch (InvalidOperationException invEx)
            {
                // Handle invalid operations such as null DbSets or disposed contexts
                Console.Error.WriteLine($"[ERROR] Invalid operation: {invEx.Message}");
            }
            catch (Exception ex)
            {
                // Catch any unexpected errors
                Console.Error.WriteLine($"[ERROR] An unexpected error occurred: {ex.Message}");
            }
        }
        public static async Task CreateTempUpdateTableAsync(NpgsqlConnection connection, NpgsqlTransaction transaction, string quotedTempTableName, List<ColumnInfo> columns)
        {
            var createTempTableSql = $@"
        CREATE TEMP TABLE {quotedTempTableName} (
            ""Id"" UUID NOT NULL,
            ""Spec"" TEXT NOT NULL,
            {string.Join(", ", columns.Where(c => c.Name != "Id" && c.Name != "Spec").Select(c => $"\"{c.Name}\" {c.DataType}"))},
            PRIMARY KEY (""Id"", ""Spec"")
        ) ON COMMIT DROP;
        ";

            await using var cmd = new NpgsqlCommand(createTempTableSql, connection, transaction);
            await cmd.ExecuteNonQueryAsync();
        }
        public static async Task CopyRowsIntoTempTableAsync(NpgsqlConnection connection,NpgsqlTransaction transaction,string quotedTempTableName,List<ColumnInfo> columns,List<Dictionary<string, object>> rows)
        {
            var copyColumns = new List<string> { "\"Id\"", "\"Spec\"" };
            copyColumns.AddRange(columns.Where(c => c.Name != "Id" && c.Name != "Spec").Select(c => $"\"{c.Name}\""));

            var copySql = $@"COPY {quotedTempTableName} ({string.Join(", ", copyColumns)}) FROM STDIN (FORMAT BINARY)";

            using var writer = connection.BeginBinaryImport(copySql);

            foreach (var row in rows)
            {
                writer.StartRow();

                //writer.Write(row["Id"].ToString(), NpgsqlDbType.Text);
                var id = row["Id"] is Guid g ? g : Guid.Parse(row["Id"].ToString());
                writer.Write(id, NpgsqlDbType.Uuid);
                writer.Write(row.TryGetValue("Spec", out var spec) && spec != null ? spec.ToString() : "");

                foreach (var col in columns.Where(c => c.Name != "Id" && c.Name != "Spec"))
                {
                    if (!row.TryGetValue(col.Name, out var value) || value == null)
                    {
                        writer.WriteNull();
                        continue;
                    }
                    WriteBinaryImportValue(writer, col.DataType, value);
                }
            }
            await writer.CompleteAsync();
        }
        public static async Task ExecuteUpdateFromTempAsync(NpgsqlConnection connection,NpgsqlTransaction transaction,string table,string quotedTempTableName,List<ColumnInfo> columns)
        {
            var schema = AppDbConfig.SchemaAzure;

            var setClauses = string.Join(", ", columns
                .Where(c => c.Name != "Id" && c.Name != "Spec")
                .Select(c => $"\"{c.Name}\" = temp.\"{c.Name}\""));

            var updateSql = $@"
                UPDATE ""{schema}"".""{table}"" AS main
                SET {setClauses}
                FROM {quotedTempTableName} AS temp
                WHERE main.""Id"" = temp.""Id""
                  AND main.""Spec"" = temp.""Spec"";";

            await using var cmd = new NpgsqlCommand(updateSql, connection, transaction);
            await cmd.ExecuteNonQueryAsync();
        }
        private static void WriteBinaryImportValue(NpgsqlBinaryImporter writer, string colType, object value)
        {
            colType = colType.ToLowerInvariant();

            switch (colType)
            {
                case "real":
                    writer.Write(Convert.ToSingle(value), NpgsqlDbType.Real);
                    break;

                case "double precision":
                    writer.Write(Convert.ToDouble(value), NpgsqlDbType.Double);
                    break;

                case "bigint":
                    writer.Write(Convert.ToInt64(value), NpgsqlDbType.Bigint);
                    break;

                case "integer":
                case "int":
                    writer.Write(Convert.ToInt32(value), NpgsqlDbType.Integer);
                    break;

                case "boolean":
                case "bool":
                    writer.Write(Convert.ToBoolean(value), NpgsqlDbType.Boolean);
                    break;

                case "text":
                case "char":
                case var s when s.StartsWith("varchar"):
                    writer.Write(value.ToString(), NpgsqlDbType.Text);
                    break;

                case var s when s.StartsWith("timestamp"):
                    var dt = ConvertDateTimeToUtc(value).AddHours(9);
                    writer.Write(dt, NpgsqlDbType.TimestampTz);
                    break;

                default:
                    writer.Write(value);
                    break;
            }
        }
        private static DateTime ConvertDateTimeToUtc(object value)
        {
            if (value is DateTime dt)
                return dt.Kind == DateTimeKind.Utc ? dt : dt.ToUniversalTime();

            if (value is DateTimeOffset dto)
                return dto.UtcDateTime;

            if (value is string s && DateTime.TryParse(s, out var parsed))
                return parsed.Kind == DateTimeKind.Utc ? parsed : parsed.ToUniversalTime();

            throw new InvalidCastException($"Cannot parse DateTime value '{value}'.");
        }
        public static NpgsqlBinaryImporter BeginBinaryImport(NpgsqlConnection connection, string table, List<ColumnInfo> columns)
        {
            return connection.BeginBinaryImport(
                $"COPY \"{AppDbConfig.SchemaAzure}\".\"{table}\" " +
                $"({string.Join(", ", columns.Select(c => $"\"{c.Name}\""))}) " +
                $"FROM STDIN (FORMAT BINARY)");
        }
        public static async Task WriteRowAsync(NpgsqlBinaryImporter writer, Dictionary<string, object> row, List<ColumnInfo> columns)
        {
            try
            {
                writer.StartRow();

                foreach (var column in columns)
                {
                    object preparedValue = PrepareValueForColumn(row, column);
                    WriteColumnValue(writer, preparedValue, column);
                }
            }
            catch (Exception ex)
            {
                Console.WriteLine($"ROW: {row}");
                Console.WriteLine($"Error while writing row: {ex.Message}");
            }

            await Task.CompletedTask;
        }
        private static object PrepareValueForColumn(Dictionary<string, object> row, ColumnInfo col)
        {
            // Force IsEdited = 0
            if (col.Name.Equals("IsEdited", StringComparison.OrdinalIgnoreCase))
                return 0;

            // Get value or NULL
            object value = row.ContainsKey(col.Name) ? row[col.Name] ?? DBNull.Value : DBNull.Value;

            // Force Id to UUID/Guid
            if (col.Name.Equals("Id", StringComparison.OrdinalIgnoreCase))
            {
                if (value == DBNull.Value)
                    return null;

                if (value is Guid g)
                    return g;

                if (value is string s && Guid.TryParse(s, out Guid guid))
                    return guid;

                throw new InvalidCastException($"Cannot convert value '{value}' to UUID for column '{col.Name}'.");
            }

            // UUID conversion (SQLite TEXT → PostgreSQL UUID)
            if (col.DataType.Equals("uuid", StringComparison.OrdinalIgnoreCase))
            {
                if (value == DBNull.Value)
                    return null;

                if (value is string s && Guid.TryParse(s, out Guid guid))
                    return guid;

                throw new InvalidCastException(
                    $"Cannot convert value '{value}' to UUID for column '{col.Name}'.");
            }

            // Convert LastModified string → DateTime
            if (col.Name.Equals("LastModified", StringComparison.OrdinalIgnoreCase) &&
                value is string strVal &&
                DateTime.TryParse(strVal, out var parsedDate))
            {
                return parsedDate;
            }

            // Convert numeric variations to float for "real"
            if (col.DataType.Equals("real", StringComparison.OrdinalIgnoreCase))
                return ConvertToFloat(value);

            return value;
        }
        private static object ConvertToFloat(object value)
        {
            if (value == null || value == DBNull.Value)
                return DBNull.Value;

            return value switch
            {
                float f => f,
                double d => (float)d,
                decimal dec => (float)dec,
                int i => (float)i,
                long l => (float)l,
                string s when float.TryParse(s, out var fParsed) => fParsed,
                _ => Convert.ToSingle(value)
            };
        }
        private static void WriteColumnValue(NpgsqlBinaryImporter writer, object value, ColumnInfo col)
        {
            if (value == null || value == DBNull.Value)
            {
                var clrType = GetClrTypeFromDataType(col.DataType);
                writer.Write(DBNull.Value, MapClrTypeToNpgsqlDbType(clrType));
            }
            else
            {
                writer.Write(value, MapClrTypeToNpgsqlDbType(value.GetType()));
            }
        }
        private static Type GetClrTypeFromDataType(string dataType)
        {
            if (string.IsNullOrEmpty(dataType)) return typeof(string);

            switch (dataType.ToLower())
            {
                case "int":
                case "int32":
                    return typeof(int);
                case "int64":
                case "long":
                    return typeof(long);
                case "float":
                case "single":
                    return typeof(float);
                case "double":
                    return typeof(double);
                case "decimal":
                    return typeof(decimal);
                case "bool":
                case "boolean":
                    return typeof(bool);
                case "datetime":
                case "timestamp":
                    return typeof(DateTime);
                case "string":
                default:
                    return typeof(string);
            }
        }
        private static NpgsqlDbType MapClrTypeToNpgsqlDbType(Type type)
        {
            if (type == typeof(int) || type == typeof(long))
                return NpgsqlDbType.Bigint;
            if (type == typeof(double))
                return NpgsqlDbType.Double;
            if (type == typeof(float))
                return NpgsqlDbType.Real;
            if (type == typeof(string))
                return NpgsqlDbType.Text;
            if (type == typeof(bool))
                return NpgsqlDbType.Boolean;
            if (type == typeof(DateTime))
                return NpgsqlDbType.Timestamp;
            if (type == typeof(byte[]))
                return NpgsqlDbType.Bytea;

            if (type == typeof(string)) return NpgsqlDbType.Text;
            if (type == typeof(int)) return NpgsqlDbType.Integer;
            if (type == typeof(long)) return NpgsqlDbType.Bigint;
            if (type == typeof(float)) return NpgsqlDbType.Real;
            if (type == typeof(double)) return NpgsqlDbType.Double;
            if (type == typeof(decimal)) return NpgsqlDbType.Numeric;
            if (type == typeof(bool)) return NpgsqlDbType.Boolean;
            if (type == typeof(DateTime)) return NpgsqlDbType.Timestamp;
            if (type == typeof(Guid)) return NpgsqlDbType.Uuid;

            // default fallback
            return NpgsqlDbType.Text;
        }
        public static async Task DropExistingTableAsync(NpgsqlConnection connection, string tableName)
        {
            var dropSql = $"""
                            DROP TABLE IF EXISTS "{AppDbConfig.SchemaAzure}"."{tableName}";
                            """;
            await using var cmd = new NpgsqlCommand(dropSql, connection);
            await cmd.ExecuteNonQueryAsync().ConfigureAwait(false);
        }
        public static List<string> BuildColumnDefinitions(Dictionary<string, Type> columns)
        {
            return columns.Select(kv =>
            {
                string columnName = kv.Key;

                // Force Id to UUID in PostgreSQL
                if (columnName.Equals("Id", StringComparison.OrdinalIgnoreCase))
                    return $"\"{columnName}\" UUID";

                // Force LastModified to TIMESTAMPTZ NOT NULL
                if (columnName.Equals("LastModified", StringComparison.OrdinalIgnoreCase))
                    return $"\"{columnName}\" TIMESTAMPTZ NOT NULL";

                // Otherwise use MapType
                return $"\"{columnName}\" {MapType(kv.Value)}";
            }).ToList();
        }
        private static string MapType(Type type)
        {
            return type switch
            {
                _ when type == typeof(int) => "BIGINT",
                _ when type == typeof(long) => "BIGINT",
                _ when type == typeof(double) => "DOUBLE PRECISION",
                _ when type == typeof(float) => "REAL",
                _ when type == typeof(string) => "TEXT",
                _ when type == typeof(bool) => "BOOLEAN",
                _ when type == typeof(DateTime) => "TIMESTAMP",
                _ when type == typeof(byte[]) => "BYTEA",
                _ when type == typeof(Guid) => "UUID",
                _ => "TEXT"
            };
        }
        public static List<string> GetPrimaryKeys()
        {
            return new List<string> { "Id", "Spec" };
        }
        public static async Task CreateTableInternalAsync(NpgsqlConnection connection,string tableName,List<string> columnDefs,List<string> primaryKeys)
        {
            var pkClause = $"PRIMARY KEY ({string.Join(", ", primaryKeys.Select(k => $"\"{k}\""))})";
            var sql = $"""
                        CREATE TABLE "{AppDbConfig.SchemaAzure}"."{tableName}" (
                            {string.Join(", ", columnDefs)},
                            {pkClause}
                        );
                        """;
            await using var cmd = new NpgsqlCommand(sql, connection);
            await cmd.ExecuteNonQueryAsync().ConfigureAwait(false);
        }
        public static async Task CreatePrimaryKeyIndexesAsync(NpgsqlConnection connection,string tableName,List<string> primaryKeys)
        {
            foreach (var col in primaryKeys)
            {
                var indexName = $"idx_{tableName.ToLower()}_{col.ToLower()}";

                var indexSql = $"""
                                CREATE INDEX IF NOT EXISTS "{indexName}"
                                ON "{AppDbConfig.SchemaAzure}"."{tableName}"("{col}");
                                """;

                await using var indexCmd = new NpgsqlCommand(indexSql, connection);
                await indexCmd.ExecuteNonQueryAsync().ConfigureAwait(false);
            }
        }
        public static List<(Guid Id, string Spec)> ExtractBatch(List<(Guid Id, string Spec)> keys,int batchStart,int batchSize)
        {
            return keys.Skip(batchStart).Take(batchSize).ToList();
        }
        //public static NpgsqlCommand BuildQueryCommand(NpgsqlConnection conn, string table, List<(Guid Id, string Spec)> batchKeys)
        //{
        //    var cmd = conn.CreateCommand();

        //    Guid[] ids = batchKeys.Select(x => x.Id).ToArray();
        //    string[] specs = batchKeys.Select(x => x.Spec ?? string.Empty).ToArray();

        //    cmd.CommandText = $@"
        //        SELECT t.*
        //        FROM ""{AppDbConfig.SchemaAzure}"".""{table}"" t
        //        JOIN (
        //            SELECT (id, spec) AS key
        //            FROM UNNEST(@ids, @specs) AS x(id, spec)
        //        ) AS u
        //        ON (t.""Id"", t.""Spec"") = u.key;
        //    ";

        //    var idsParam = cmd.CreateParameter();
        //    idsParam.ParameterName = "@ids";
        //    idsParam.NpgsqlDbType = NpgsqlTypes.NpgsqlDbType.Array | NpgsqlTypes.NpgsqlDbType.Uuid;
        //    idsParam.Value = ids;
        //    cmd.Parameters.Add(idsParam);

        //    var specsParam = cmd.CreateParameter();
        //    specsParam.ParameterName = "@specs";
        //    specsParam.NpgsqlDbType = NpgsqlTypes.NpgsqlDbType.Array | NpgsqlTypes.NpgsqlDbType.Text;
        //    specsParam.Value = specs;
        //    cmd.Parameters.Add(specsParam);

        //    return cmd;
        //}
        public static NpgsqlCommand BuildQueryCommand(NpgsqlConnection conn, string table, List<(Guid Id, string Spec)> batchKeys)
        {
            var cmd = conn.CreateCommand();
            var inClauses = new List<string>();
            for (int i = 0; i < batchKeys.Count; i++)
            {
                var idParam = $"@p{i}_id";
                var specParam = $"@p{i}_spec";

                inClauses.Add($"({idParam}, {specParam})");

                cmd.Parameters.AddWithValue(idParam, batchKeys[i].Id);
                cmd.Parameters.AddWithValue(specParam, batchKeys[i].Spec ?? string.Empty);
            }
            var whereClause = string.Join(", ", inClauses);
            cmd.CommandText = $"""
                                SELECT *
                                FROM "{AppDbConfig.SchemaAzure}"."{table}"
                                WHERE ("Id", "Spec") IN ({whereClause});
                                """;
            return cmd;
        }
        public static async Task ReadBatchResultAsync(NpgsqlDataReader reader,Dictionary<(Guid, string), Dictionary<string, object>> result)
        {
            while (await reader.ReadAsync())
            {
                var row = new Dictionary<string, object>(reader.FieldCount);
                for (int i = 0; i < reader.FieldCount; i++)
                {
                    row[reader.GetName(i)] = await reader.IsDBNullAsync(i) ? null : reader.GetValue(i);
                }

                // Get Id as Guid directly from row
                var id = row["Id"] is Guid g ? g : Guid.Parse(row["Id"].ToString()!);
                var spec = row["Spec"]?.ToString() ?? string.Empty;

                result[(id, spec)] = row;
            }
        }
        public static void ProcessIncomingRows(string table,IEnumerable<Dictionary<string, object>> pgRows,SqliteReaderHelper sqliteReader,ref List<Dictionary<string, object>> rowsToInsert,ref List<Dictionary<string, object>> rowsToUpdate,ref int skippedRows,ref int totalData,DateTime startTime)
        {
            int processed = 0;

            foreach (var row in pgRows)
            {
                processed++;
                if (processed % 100000 == 0)
                    Console.WriteLine($"{new string(' ', 10)}→ 処理済み {processed} 件 ({PotatoHelper.DurationText(DateTime.Now, startTime)})");

                var id = row["Id"].ToString();
                var spec = row["Spec"]?.ToString() ?? string.Empty;

                var localRow = sqliteReader.GetRowById(table, id, spec);

                if (localRow == null)
                {
                    skippedRows++; // Not inserting new rows currently, just skipping
                }
                else if (IsPostgresNewer(row, localRow))
                {
                    rowsToUpdate.Add(row);
                    totalData++;
                }
                else
                {
                    skippedRows++;
                }
            }
        }
        public static async Task InsertNewRowsAsync(string table,List<ColumnInfo> columns,SqliteReaderHelper sqliteReader,List<Dictionary<string, object>> rowsToInsert,DateTime startTime)
        {
            const int batchSize = 5000;

            if (rowsToInsert.Count == 0)
                return;

            for (int i = 0; i < rowsToInsert.Count; i += batchSize)
            {
                var batch = rowsToInsert.GetRange(i, Math.Min(batchSize, rowsToInsert.Count - i));
                await sqliteReader.InsertDicRowsAsync(table, columns, batch);
            }

            Console.ForegroundColor = ConsoleColor.Yellow;
            Console.WriteLine($"{new string(' ', 10)}● {rowsToInsert.Count} 件の新規レコードを SQLite に追加しました （{PotatoHelper.DurationText(DateTime.Now, startTime)}）");
            Console.ResetColor();
        }
        public static async Task UpdateExistingRowsAsync(string table,List<ColumnInfo> columns,SqliteReaderHelper sqliteReader,List<Dictionary<string, object>> rowsToUpdate,DateTime startTime)
        {
            const int batchSize = 5000;
            if (rowsToUpdate.Count == 0)
            {
                Console.WriteLine($"{new string(' ', 10)}● 更新が必要なレコードはありませんでした （{PotatoHelper.DurationText(DateTime.Now, startTime)}）");
                return;
            }
            Console.WriteLine($"{new string(' ', 10)}● {rowsToUpdate.Count} 件のレコードを SQLite に更新中...");
            for (int i = 0; i < rowsToUpdate.Count; i += batchSize)
            {
                var batch = rowsToUpdate.GetRange(i, Math.Min(batchSize, rowsToUpdate.Count - i));
                foreach (var updateRow in batch)
                    sqliteReader.UpdateRow(table, columns, updateRow);
            }
            Console.ForegroundColor = ConsoleColor.Green;
            Console.WriteLine($"{new string(' ', 10)}◎ {rowsToUpdate.Count} 件のレコードを SQLite に更新完了 （{PotatoHelper.DurationText(DateTime.Now, startTime)}）");
            Console.ResetColor();
        }
        public static void PrintSummary(string table, int skippedRows, DateTime startTime)
        {
            Console.ForegroundColor = ConsoleColor.Gray;
            Console.WriteLine($"{new string(' ', 10)}● 処理対象外（スキップ）レコード数: {skippedRows}");
            Console.ResetColor();
            Console.WriteLine($"{new string(' ', 10)}◎ テーブル '{table}' の同期が完了しました （{PotatoHelper.DurationText(DateTime.Now, startTime)} 経過）");
        }
        public static bool IsPostgresNewer(Dictionary<string, object> pgRow, Dictionary<string, object> localRow)
        {
            var localTimestamp = DateTime.Parse(localRow["LastModified"].ToString());
            var pgTimestamp = DateTime.Parse(pgRow["LastModified"].ToString());
            return pgTimestamp > localTimestamp;
        }
        // ✅ Asynchronous database reload
        public static async Task DbAsync()
        {
            var totalTransferredRows = 0;
            var errors = 0;
            try
            {
                // initialize environment
                var (sqliteReader, pgUploader, pgDownloader, localTables) = InitializeSyncEnvironment();

                // open a connection for CreateTable operations
                await using var pgConnection = new NpgsqlConnection(pgUploader._connectionString);
                await pgConnection.OpenAsync().ConfigureAwait(false);

                // Phase A: create missing tables and upload data
                var startTimeA = DateTime.Now;
                startTime = startTimeA; // if other code expects a static startTime variable; otherwise remove
                Console.ForegroundColor = ConsoleColor.DarkGreen;
                Logger.Log($"[開始Ａ] Create missing tables in PostgreSQL and upload data ({startTimeA:yyyy/MM/dd HH:mm:ss})");
                Console.ResetColor();

                // Create missing tables & upload. Returns (rowsTransferred, errorsOccurred)
                var (transferredA, errorsA) = await CreateMissingTablesAndUploadAsync(
                    sqliteReader, pgUploader, pgDownloader, pgConnection, localTables, startTimeA).ConfigureAwait(false);

                totalTransferredRows += transferredA;
                errors += errorsA;

                // Phase A summary
                var durationA = PotatoHelper.DurationText(DateTime.Now, startTimeA);
                if (transferredA > 0 || errorsA > 0)
                {
                    Console.ForegroundColor = ConsoleColor.DarkGreen;
                    Logger.Log($"[完成Ａ] {DateTime.Now:yyyy/MM/dd HH:mm:ss} テーブル作成/アップロード完了（{durationA}）");
                    Console.ResetColor();
                }

                // Phase B: Pull/post sync
                var startTimeB = DateTime.Now;
                startTime = startTimeB; // keep compatibility if needed elsewhere
                Console.ForegroundColor = ConsoleColor.Green;
                Logger.Log($"[開始Ｂ] Pull PostgreSQL changes and Sync local edits ({startTimeB:yyyy/MM/dd HH:mm:ss})");
                Console.ResetColor();

                var (transferredB, errorsB) = await SyncRemoteTablesAsync(sqliteReader, pgUploader, pgDownloader, startTimeB).ConfigureAwait(false);
                totalTransferredRows += transferredB;
                errors += errorsB;

                // Final summary
                NpgsqlHelper.Logger.LogFinalSummary(totalTransferredRows, errors, startTimeB);
            }
            catch (Exception ex)
            {
                Console.ForegroundColor = ConsoleColor.Yellow;
                Console.WriteLine($"[FATAL] Sync operation failed: {ex.Message}");
                Console.ResetColor();
                Console.WriteLine(ex);
            }
        }
        public static byte[] ConvertHexToBytes(string hex)
        {
            if (hex.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
                hex = hex[2..];

            int length = hex.Length;
            byte[] bytes = new byte[length / 2];

            for (int i = 0; i < length; i += 2)
                bytes[i / 2] = Convert.ToByte(hex.Substring(i, 2), 16);

            return bytes;
        }
        public static class GuidFactory
        {
            public static (
                Guid guid_1, Guid guid_2, Guid guid_3, Guid guid_4,
                Guid guid_5, Guid guid_6, Guid guid_7, Guid guid_8,
                Guid guid_9, Guid guid_10, Guid guid_11, Guid guid_12,
                Guid guid_13, Guid guid_14, Guid guid_15, Guid guid_16,
                Guid guid_17, Guid guid_18, Guid guid_19, Guid guid_20,
                Guid guid_21, Guid guid_22, Guid guid_23, Guid guid_24
            ) Create24()
            {
                var g = Enumerable.Range(0, 24)
                                  .Select(_ => NewUuid7())
                                  .ToArray();

                return (
                    g[0], g[1], g[2], g[3],
                    g[4], g[5], g[6], g[7],
                    g[8], g[9], g[10], g[11],
                    g[12], g[13], g[14], g[15],
                    g[16], g[17], g[18], g[19],
                    g[20], g[21], g[22], g[23]
                );
            }
        }
		private static string GetCompositeKey(object obj, PropertyInfo[] keyProps)
		{
			return string.Join("_", keyProps.Select(p => p.GetValue(obj)?.ToString() ?? ""));
		}
		private static string GetCompositeKey(Dictionary<string, object> row, string[] keyColumns)
		{
			return string.Join("_", keyColumns.Select(c =>
			{
				if (!row.TryGetValue(c, out var val) || val == null) return "";
				if (val is Guid g) return g.ToString();
				return val.ToString().Trim().ToLower(); // normalize to lowercase
			}));
		}
		public static async Task SyncFromCloudToLocalAsync()
		{
			Console.WriteLine("[SYNC] === Cloud → Local FULL sync started ===");

			var (sqliteReader, pgUploader, pgDownloader, localTables) = InitializeSyncEnvironment();

			var cloudTableNames = await pgDownloader.GetAllTableNamesAsync();
			var tableStartTime = DateTime.Now;
			foreach (var tableName in cloudTableNames)
			{
				try
				{
					Console.WriteLine($"[SYNC] Fetching cloud rows for table '{tableName}'");

					var cloudRows = await pgDownloader.GetRowsByLastModifiedAsync(tableName,null,">",tableStartTime);

					await using var sqliteConn = sqliteReader.GetConnection();

					await SyncFromCloudToLocalAsync(tableName,cloudRows,sqliteConn);

					Console.WriteLine($"[SYNC] Table '{tableName}' synced successfully ({cloudRows.Count} rows).");
				}
				catch (Exception ex)
				{
					Console.WriteLine($"[SYNC ERROR] Table '{tableName}' failed: {ex.Message}");
					Console.WriteLine(ex.StackTrace);
				}
			}
			Console.WriteLine("[SYNC] === Cloud → Local FULL sync completed ===");
		}
		public static async Task SyncFromCloudToLocalAsync(string tableName, List<Dictionary<string, object>> cloudRows, SqliteConnection sqliteConn)
		{
			Console.WriteLine($"[SYNC] Start pulling cloud → local for table {tableName}");

			string[] uniqueKeyColumns = new[] { "Id", "Spec" };

			// 1️⃣ Load local rows into memory (composite key → LastModified)
			var localRows = new Dictionary<string, DateTime>();
			using (var cmd = sqliteConn.CreateCommand())
			{
				cmd.CommandText = $"SELECT \"Id\", \"Spec\", \"LastModified\" FROM {tableName};";
				using var reader = cmd.ExecuteReader();
				while (reader.Read())
				{
					string compositeKey = $"{reader["Id"]}_{reader["Spec"]}".ToLower();
					DateTime lastModified = Convert.ToDateTime(reader["LastModified"]);
					localRows[compositeKey] = lastModified;
				}
			}

			Console.WriteLine($"[SYNC] Local rows = {localRows.Count}, Cloud rows = {cloudRows.Count}");

			// 2️⃣ Sync cloud rows using your existing Insert/Update methods
			foreach (var cloudRow in cloudRows)
			{
				string cloudKey = GetCompositeKey(cloudRow, uniqueKeyColumns);
				DateTime cloudModified = Convert.ToDateTime(cloudRow["LastModified"]);

				if (!localRows.TryGetValue(cloudKey, out var localModified))
				{
					// CASE 1: Local does not have the row → INSERT
					try
					{
						await InsertRowIntoLocalAsync(tableName, cloudRow, sqliteConn, uniqueKeyColumns);
						Console.WriteLine($"[SYNC] INSERTED → {cloudKey}");
					}
					catch (Exception ex)
					{
						Console.WriteLine($"[SYNC ERROR] INSERT failed for {cloudKey}: {ex.Message}");
					}
				}
				else if (cloudModified > localModified)
				{
					// CASE 2: Cloud is newer → UPDATE local
					try
					{
						await UpdateLocalRowAsync(tableName, cloudRow, sqliteConn, uniqueKeyColumns);
						Console.WriteLine($"[SYNC] UPDATED → {cloudKey}");
					}
					catch (Exception ex)
					{
						Console.WriteLine($"[SYNC ERROR] UPDATE failed for {cloudKey}: {ex.Message}");
					}
				}
				// CASE 3: Local is newer → skip
			}

			Console.WriteLine("[SYNC] Cloud → Local sync completed.");
		}
		private static async Task InsertRowIntoLocalAsync(string tableName, Dictionary<string, object> row, SqliteConnection sqliteConn, string[] uniqueKeyColumns)
		{
			string whereClause = string.Join(" AND ", uniqueKeyColumns.Select(c => $"\"{c}\" = @{c}"));
			using var checkCmd = sqliteConn.CreateCommand();
			checkCmd.CommandText = $"SELECT COUNT(1) FROM {tableName} WHERE {whereClause};";

			foreach (var key in uniqueKeyColumns)
				checkCmd.Parameters.AddWithValue($"@{key}", row[key] ?? DBNull.Value);

			var exists = Convert.ToInt32(await checkCmd.ExecuteScalarAsync()) > 0;
			if (exists) return;

			var columns = string.Join(", ", row.Keys.Select(k => $"\"{k}\""));
			var parameters = string.Join(", ", row.Keys.Select(k => $"@{k}"));
			using var cmd = sqliteConn.CreateCommand();
			cmd.CommandText = $"INSERT INTO {tableName} ({columns}) VALUES ({parameters});";

			foreach (var kvp in row)
				cmd.Parameters.AddWithValue($"@{kvp.Key}", kvp.Value ?? DBNull.Value);

			await cmd.ExecuteNonQueryAsync();
		}
		private static async Task UpdateLocalRowAsync(string tableName, Dictionary<string, object> row, SqliteConnection sqliteConn, string[] keyColumns)
		{
			var setClause = string.Join(", ",
				row.Keys.Except(keyColumns).Select(k => $"\"{k}\" = @{k}"));

			var whereClause = string.Join(" AND ", keyColumns.Select(k => $"\"{k}\" = @key_{k}"));

			using var cmd = sqliteConn.CreateCommand();
			cmd.CommandText = $"UPDATE {tableName} SET {setClause} WHERE {whereClause};";

			foreach (var kvp in row)
				if (!keyColumns.Contains(kvp.Key))
					cmd.Parameters.AddWithValue($"@{kvp.Key}", kvp.Value ?? DBNull.Value);

			foreach (var key in keyColumns)
				cmd.Parameters.AddWithValue($"@key_{key}", row[key] ?? DBNull.Value);

			await cmd.ExecuteNonQueryAsync();
		}
		public static async Task<bool> PostgresHasAnyTableAsync()
		{
			var (sqliteReader, pgUploader, pgDownloader, localTables) = InitializeSyncEnvironment();

			await using var pgConnection = new NpgsqlConnection(pgUploader._connectionString);
			await pgConnection.OpenAsync().ConfigureAwait(false);

			const string sql = @"
                SELECT EXISTS (
                    SELECT 1
                    FROM information_schema.tables
                    WHERE table_schema = 'public'
                );
            ";

			await using var cmd = new NpgsqlCommand(sql, pgConnection);
			var result = await cmd.ExecuteScalarAsync();
			return result != null && (bool)result;
		}
        public static async Task ImportDatatoDatabase(string tableName, List<CadDataModel> shapes)
        {
            if (!AppDbConfig.TableMappings.TryGetValue(tableName, out var entityType))
                throw new InvalidOperationException($"Unknown table name: {tableName}");

            // Run DB update on background thread
            await Task.Run(() =>
            {
                JsonHelper.PerformDatabaseUpdate(tableName, entityType, shapes, null);
            });

            // Inform MainWindow about unsynced changes
            // Marshal any UI updates onto the Dispatcher
            var dispatcher = System.Windows.Application.Current?.Dispatcher;

            if (dispatcher != null)
            {
                // Use InvokeAsync so it schedules on the UI thread
                await dispatcher.InvokeAsync(() =>
                {
                    if (System.Windows.Application.Current.MainWindow is MainWindow mainWindow)
                    {
                        mainWindow.MarkAsUnsynced();
                    }
                });
            }

        }
    }
}

```

## 🍄ParsedDxfData.cs
```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using static Fw.StaticMenu.DynamicMenuItem.Helpers.DxfHelper;

namespace Fw.Helpers
{
    public class ParsedDxfData
    {
        public List<(double x1, double y1, double z1,
                     double x2, double y2, double z2,
                     double x3, double y3, double z3,
                     double x4, double y4, double z4,
                     int color)> Faces3DList
        { get; set; }
            = new List<(double, double, double, double, double, double, double, double, double, double, double, double, int)>();

        public List<(List<(double x, double y, double bulge)> vertices, bool closed, int color)> LwPolylinesList { get; set; }
            = new List<(List<(double x, double y, double bulge)>, bool, int)>();

        public List<(List<(double x, double y)> boundaryPoints, int color, string patternName, bool isSolid)> HatchList { get; set; }
            = new List<(List<(double x, double y)>, int, string, bool)>();

        public List<LinearDimensionData> LinearDimensionsList { get; set; } = new List<LinearDimensionData>();
        public List<AngularDimensionData> AngularDimensionsList { get; set; } = new List<AngularDimensionData>();
        public List<RadialDimensionData> RadialDimensionsList { get; set; } = new List<RadialDimensionData>();
        public List<DiameterDimensionData> DiameterDimensionsList { get; set; } = new List<DiameterDimensionData>();

        public List<(double cx, double cy, double semiMajor, double semiMinor, double rotationAngle, int color, string linetype)> EllipsesList { get; set; }
            = new List<(double, double, double, double, double, int, string)>();

        public List<(List<(double x, double y, double z)> controlPoints, int color, int degree)> SplinesList { get; set; }
            = new List<(List<(double, double, double)>, int, int)>();

        public List<(List<(double x, double y, double z, int color)> vertices, bool closed)> PolylinesList { get; set; }
            = new List<(List<(double, double, double, int)>, bool)>();

        public List<(double x, double y, double z, int color)> VerticesList { get; set; }
            = new List<(double, double, double, int)>();

        public List<(double x1, double y1, double x2, double y2, int color)> ByBlocksList { get; set; }
            = new List<(double, double, double, double, int)>();

        public List<(double x1, double y1, double x2, double y2, double x3, double y3, double x4, double y4, int color)> SolidsList { get; set; }
            = new List<(double, double, double, double, double, double, double, double, int)>();

        public List<(double cx, double cy, double r, double startAngle, double endAngle, int color, string linetype)> ArcsList { get; set; }
            = new List<(double, double, double, double, double, int, string)>();

        public List<(double x, double y, int color)> PointsList { get; set; }
            = new List<(double, double, int)>();

        public List<(double x1, double y1, double x2, double y2, int color, string linetype)> LinesList { get; set; }
            = new List<(double, double, double, double, int, string)>();

        public List<(double cx, double cy, double r, int color, string linetype)> CirclesList { get; set; }
            = new List<(double, double, double, int, string)>();

        public List<(double x, double y, string value, double height, double rotation, int color)> TextsList { get; set; }
            = new List<(double, double, string, double, double, int)>();
    }
}


```

## 🍄CadDataModel.cs

```csharp
using Fw.Helpers;
using Fw.StaticMenu.DynamicMenuItem.ViewModels;
using System.ComponentModel;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace Fw.Models
{
    public class CadDataModel : BaseViewModel, IHasId
    {
        private Guid _id;
        private string? _title, _type, _spec;

        [Key]
        public Guid Id { get => _id; set => SetProperty(ref _id, value); }

        public string? Title { get => _title; set => SetProperty(ref _title, value); }

        public int Deleteable { get; set; }

        public int IsEdited { get; set; }

        // Store timestamp as ISO 8601 string for easy parsing and database compatibility
        public DateTime LastModified { get; set; } = DateTime.Now.AddYears(-1);

        [DefaultValue("CAD")]
        [Required]
        public string? Spec
        {
            get => _spec;
            set => SetProperty(ref _spec, value ?? "CAD");
        }
        public double Start_x { get; set; }
        public double Start_y { get; set; }
        public double Start_z { get; set; }
        public double End_x { get; set; }
        public double End_y { get; set; }
        public double End_z { get; set; }
        public double Angle { get; set; }
        public double Width { get; set; }
        public double PenStyle { get; set; }
        public double PenColor { get; set; }
        public double PenWidth { get; set; }



        public string Type { get => _type; set => SetProperty(ref _type, value); }

        #region  CADの共通クラス
        /// <summary>
        /// 種類
        /// </summary>
        public string? ModelType { get; set; }

        /// <summary>
        /// X軸の角度
        /// </summary>
        public double Angle_x { get; set; }

        /// <summary>
        /// Y軸の角度
        /// </summary>
        public double Angle_y { get; set; }

        /// <summary>
        /// Z軸の角度
        /// </summary>
        public double Angle_z { get; set; }

        /// <summary>
        /// X方向のサイズ
        /// </summary>
        public double Size_x { get; set; }

        /// <summary>
        /// Y方向のサイズ
        /// </summary>
        public double Size_y { get; set; }

        /// <summary>
        /// Z方向のサイズ
        /// </summary>
        public double Size_z { get; set; }

        /// <summary>
        /// 色
        /// </summary>
        public uint Color { get; set; }

        /// <summary>
        /// 透明度
        /// </summary>
        public double Transparency { get; set; }

        /// <summary>
        /// 形状の種類
        /// </summary>
        public string? ShapeType { get; set; }

        #endregion

        #region CADの線を表すクラス
        /// <summary>
        /// パターン
        /// </summary>
        public uint Pattern { get; set; }

        /// <summary>
        /// ピッチ
        /// </summary>
        public uint Pitch { get; set; }

        /// <summary>
        /// 波の高さ
        /// </summary>
        public uint WaveHeight { get; set; }

        /// <summary>
        /// 波の方向X
        /// </summary>
        public double WaveDirectionX { get; set; }

        /// <summary>
        /// 波の方向Y
        /// </summary>
        public double WaveDirectionY { get; set; }

        /// <summary>
        /// 波の方向Z
        /// </summary>
        public double WaveDirectionZ { get; set; }
        #endregion

        #region CADの円を表すクラス
        /// <summary>
        /// 中心点
        /// </summary>
        public double? CenterPoint { get; set; }

        /// <summary>
        /// 半径
        /// </summary>
        public double Radius { get; set; }

        /// <summary>
        /// 円弧の終了角度
        /// </summary>
        public double StartAngle { get; set; }
        public double? StartPoint { get; set; }

        /// <summary>
        /// 円弧の終了角度
        /// </summary>
        public double EndAngle { get; set; }
        public double? EndPoint { get; set; }

        /// <summary>
        /// 逆回転
        /// </summary>
        public bool IsClockwise { get; set; }

        /// <summary>
        /// 比率
        /// </summary>
        public double Ratio { get; set; }

        /// <summary>
        /// 傾斜
        /// </summary>
        public double Slope { get; set; }

        #endregion

        #region CADの文字列クラス
        /// <summary>
        /// テキスト
        /// </summary>
        public string? Text { get; set; }

        /// <summary>
        /// フォント名
        /// </summary>
        public string? FontName { get; set; }

        /// <summary>
        /// フォントのパス
        /// </summary>
        public string? FontPath { get; set; }

        /// <summary>
        /// 文字の高さ
        /// </summary>
        public double Height { get; set; }

        /// <summary>
        /// 太字かどうか
        /// </summary>
        public bool Bold { get; set; }

        /// <summary>
        /// 斜体かどうか
        /// </summary>
        public bool Italic { get; set; }

        #endregion

        #region CADのポイントクラス
        
        /// <summary>
        /// 仮点かどうかを示す
        /// </summary>
        public bool Kariten { get; set; }

        /// <summary>
        /// ポイントの種類
        /// </summary>
        public string? PointType { get; set; }

        /// <summary>
        /// 基準上側
        /// </summary>
        public double TopZ { get; set; } = 0.0;
        /// <summary>
        /// 基準下側
        /// </summary>
        public double BottomZ { get; set; } = 0.0;
        /// <summary>
        /// ３点標高上側
        /// </summary>
        public double TopPoint { get; set; }
        /// <summary>
        /// ３点標高下側
        /// </summary>
        public double BottomPoint { get; set; }

        /// <summary>
        /// 平面上側
        /// </summary>
        public double TopPlan { get; set; }
        /// <summary>
        /// 平面下側
        /// </summary>
        public double BottomPlan { get; set; }

        public string? Control { get; set; }

        #endregion

    }
}

```