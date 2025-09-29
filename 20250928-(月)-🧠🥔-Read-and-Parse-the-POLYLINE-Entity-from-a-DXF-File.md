Sure! Here's a **complete, beginner-friendly, professional tutorial** that explains how to **read and parse a `POLYLINE` entity from a DXF file** — using **C#** — with clear structure, clean code, and step-by-step explanations.

---

# 📐 How to Parse `POLYLINE` Entities from a DXF File in C#

> ✅ **Goal**: Read `POLYLINE` entities from a DXF file, extract vertex data, and prepare for rendering.

---

## 🧠 What is a `POLYLINE` in DXF?

A `POLYLINE` entity in DXF represents a connected series of points — like a path or shape — which can be **open** or **closed**. It’s usually followed by multiple `VERTEX` entries, and then ends with a `SEQEND`.

### 📦 DXF Structure for POLYLINE

```plaintext
0
POLYLINE
8
LayerName
66
1               <== Tells us to expect VERTEX entries
70
1               <== Flags: 1 = closed polyline
0
VERTEX
10
1.0             <== X coordinate
20
2.0             <== Y coordinate
30
0.0             <== Z coordinate
0
VERTEX
10
5.0
20
2.0
30
0.0
0
SEQEND
```

---

## 🔧 Setup

We assume you have:

* A DXF file to read.
* A `.NET` project using C#.
* Using `System.IO` and `System.Globalization`.

---

## 📄 1. Define Data Structures

Define a list to store the polyline and its vertices.

```csharp
List<(List<(double x, double y, double z, int color)> vertices, bool isClosed)> polylinesList = new();
```

---

## 📚 2. Parsing Code – Step by Step

Here’s a complete function to extract `POLYLINE` and `VERTEX` data from the DXF file.

### ✅ Full Code

```csharp
using System.Globalization;
using System.IO;

public static class DxfParser
{
    public static List<(List<(double x, double y, double z, int color)> vertices, bool isClosed)> ParsePolylines(string filePath)
    {
        var polylinesList = new List<(List<(double x, double y, double z, int color)> vertices, bool isClosed)>();

        using var sr = new StreamReader(filePath);
        bool inEntities = false;
        string? pushCode = null;
        string? pushValue = null;

        while (true)
        {
            string? code, value;

            if (pushCode != null)
            {
                code = pushCode; value = pushValue;
                pushCode = pushValue = null;
            }
            else
            {
                code = sr.ReadLine(); value = sr.ReadLine();
                if (code == null || value == null) break;

                code = code.Trim(); value = value.Trim();
            }

            // 📁 Enter ENTITIES section
            if (!inEntities)
            {
                if (code == "0" && value.Equals("SECTION", StringComparison.OrdinalIgnoreCase))
                {
                    string? code2 = sr.ReadLine();
                    string? value2 = sr.ReadLine();
                    if (code2 == null || value2 == null) break;

                    code2 = code2.Trim(); value2 = value2.Trim();
                    if (code2 == "2" && value2.Equals("ENTITIES", StringComparison.OrdinalIgnoreCase))
                        inEntities = true;
                }
                continue;
            }

            if (code == "0" && value.Equals("POLYLINE", StringComparison.OrdinalIgnoreCase))
            {
                var currentPolylineVertices = new List<(double x, double y, double z, int color)>();
                bool isClosed = false;
                int color = 7;

                // 🌀 Start reading inside POLYLINE block
                while (true)
                {
                    string? innerCode = sr.ReadLine()?.Trim();
                    string? innerValue = sr.ReadLine()?.Trim();
                    if (innerCode == null || innerValue == null) break;

                    // 🛑 New entity or SEQEND
                    if (innerCode == "0")
                    {
                        if (innerValue.Equals("VERTEX", StringComparison.OrdinalIgnoreCase))
                        {
                            double vx = 0, vy = 0, vz = 0;

                            while (true)
                            {
                                string? vCode = sr.ReadLine()?.Trim();
                                string? vValue = sr.ReadLine()?.Trim();
                                if (vCode == null || vValue == null) break;

                                if (vCode == "0")
                                {
                                    pushCode = vCode;
                                    pushValue = vValue;
                                    break;
                                }

                                switch (vCode)
                                {
                                    case "10": double.TryParse(vValue, NumberStyles.Float, CultureInfo.InvariantCulture, out vx); break;
                                    case "20": double.TryParse(vValue, NumberStyles.Float, CultureInfo.InvariantCulture, out vy); break;
                                    case "30": double.TryParse(vValue, NumberStyles.Float, CultureInfo.InvariantCulture, out vz); break;
                                    case "62": int.TryParse(vValue, out color); break;
                                }
                            }

                            currentPolylineVertices.Add((vx, vy, vz, color));
                        }
                        else if (innerValue.Equals("SEQEND", StringComparison.OrdinalIgnoreCase))
                        {
                            break;
                        }
                        else
                        {
                            pushCode = innerCode;
                            pushValue = innerValue;
                            break;
                        }
                    }
                    else
                    {
                        switch (innerCode)
                        {
                            case "70":
                                if (int.TryParse(innerValue, out int flag))
                                    isClosed = (flag & 1) != 0;
                                break;
                            case "62":
                                int.TryParse(innerValue, out color);
                                break;
                        }
                    }
                }

                // ✅ Add completed polyline
                if (currentPolylineVertices.Count > 0)
                {
                    polylinesList.Add((currentPolylineVertices, isClosed));
                }
            }

            // 🚪 Exit ENTITIES section
            if (code == "0" && value.Equals("ENDSEC", StringComparison.OrdinalIgnoreCase))
            {
                break;
            }
        }

        return polylinesList;
    }
}
```

---

## 🧪 3. Example Usage

```csharp
var polylines = DxfParser.ParsePolylines("example.dxf");

foreach (var (vertices, isClosed) in polylines)
{
    Console.WriteLine($"Polyline (Closed: {isClosed})");
    foreach (var (x, y, z, color) in vertices)
    {
        Console.WriteLine($"  Point: ({x}, {y}, {z}) Color: {color}");
    }
}
```

---

## 🔎 Key Concepts Explained

| 🔢 Code          | Meaning                                                 |
| ---------------- | ------------------------------------------------------- |
| `0`              | New entity starts (like `POLYLINE`, `VERTEX`, `SEQEND`) |
| `10`, `20`, `30` | X, Y, Z coordinates                                     |
| `70`             | Flags (bit-coded). `1` = closed                         |
| `66`             | Indicates presence of vertices (optional)               |
| `62`             | Color index (AutoCAD indexed color)                     |
| `SEQEND`         | Marks the end of a `POLYLINE` sequence                  |

---

## 🧠 Extra Tips

* If Z values are not needed, you can omit `30` parsing.
* DXF format is **line-based**: alternating between code and value.
* Always trim and check for nulls to avoid exceptions.

---

# 🥔ReadDxfForm.cs
```csharp
// ----- Parser that returns line & circle lists -----
private (
 List<(List<(double x, double y, double z, int color)> vertices, bool closed)> polylinesList,
 List<(double x, double y, double z, int color)> verticesList,
 List<(double x1, double y1, double x2, double y2, int color)> byBlocksList,
 List<(double x1, double y1, double x2, double y2, double x3, double y3, double x4, double y4, int color)> solids,
 List<(double cx, double cy, double r, double startAngle, double endAngle, int color, string linetype)> arcs,
 List<(double x, double y, int color)> points, 
 List<(double x1, double y1, double x2, double y2, int color, string linetype)> lines,
 List<(double cx, double cy, double r, int color, string linetype)> circles,
 List<(double x, double y, string value, double height, double rotation, int color)> texts)
ParseDxfEntities(string filePath)
{
    var polylinesList = new List<(List<(double x, double y, double z, int color)> vertices, bool closed)>();
    var verticesList = new List<(double x, double y, double z, int color)>();
    var byBlocksList = new List<(double x1, double y1, double x2, double y2, int color)>();
    var solidsList = new List<(double, double, double, double, double, double, double, double, int)>();
    var arcsList = new List<(double cx, double cy, double r, double startAngle, double endAngle, int color, string linetype)>();
    var pointsList = new List<(double, double, int)>();
    var linesList = new List<(double, double, double, double, int, string)>();
    var circlesList = new List<(double, double, double, int, string)>();
    var textsList = new List<(double, double, string, double, double, int)>();

    using var sr = new StreamReader(filePath);
    bool inEntities = false;
    string? pushCode = null;
    string? pushValue = null;

    while (true)
    {
        string? code, value;
        if (pushCode != null)
        {
            code = pushCode; value = pushValue;
            pushCode = pushValue = null;
        }
        else
        {
            code = sr.ReadLine();
            value = sr.ReadLine();
            if (code == null || value == null) break;
            code = code.Trim();
            value = value.Trim();
        }

        if (!inEntities)
        {
            if (code == "0" && value.Equals("SECTION", StringComparison.OrdinalIgnoreCase))
            {
                string? code2 = sr.ReadLine();
                string? value2 = sr.ReadLine();
                if (code2 == null || value2 == null) break;
                code2 = code2.Trim(); value2 = value2.Trim();
                if (code2 == "2" && value2.Equals("ENTITIES", StringComparison.OrdinalIgnoreCase))
                    inEntities = true;
            }
            continue;
        }

        if (code == "0")
        {
            var entity = value.ToUpperInvariant();
            if (entity == "ENDSEC") break;

            double sx1 = 0, sy1 = 0, sx2 = 0, sy2 = 0, sx3 = 0, sy3 = 0, sx4 = 0, sy4 = 0;
            double x1 = 0, y1 = 0, x2 = 0, y2 = 0, x3 = 0, y3 = 0, x4 = 0, y4 = 0;
            double cx = 0, cy = 0, r = 0;
            double startAngle = 0, endAngle = 0;
            double tx = 0, ty = 0, height = 0, rotation = 0;
            double px = 0, py = 0, pz = 0;
            string textValue = "";
            int color = 7;
            string linetype = "CONTINUOUS";
            string layer = string.Empty;
            bool is3DPolyline = false;
            bool isClosed = false;

            bool isSolid = entity == "SOLID";
            bool isArc = entity == "ARC";
            bool isPoint = entity == "POINT";
            bool isLine = entity == "LINE";
            bool isCircle = entity == "CIRCLE";
            bool isText = entity == "TEXT";
            bool isByblock = entity == "BYBLOCK";
            bool isVertex = entity == "VERTEX";
            bool isPolyline = entity == "POLYLINE";

            while (true)
            {
                string? c = sr.ReadLine();
                string? v = sr.ReadLine();
                if (c == null || v == null) break;
                c = c.Trim(); v = v.Trim();
                if (c == "0") { pushCode = c; pushValue = v; break; }

                if (isSolid)
                {
                    switch (c)
                    {
                        case "10": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out sx1); break;
                        case "20": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out sy1); break;
                        case "11": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out sx2); break;
                        case "21": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out sy2); break;
                        case "12": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out sx3); break;
                        case "22": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out sy3); break;
                        case "13": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out sx4); break;
                        case "23": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out sy4); break;
                        case "62": int.TryParse(v, out color); break;
                    }
                }
                else if (isArc)
                {
                    switch (c)
                    {
                        case "10": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out cx); break;
                        case "20": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out cy); break;
                        case "40": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out r); break;
                        case "50": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out startAngle); break;
                        case "51": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out endAngle); break;
                        case "62": int.TryParse(v, out color); break;
                        case "6": linetype = v; break;
                    }
                }
                else if (isPoint)
                {
                    switch (c)
                    {
                        case "10": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out px); break;
                        case "20": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out py); break;
                        case "62": int.TryParse(v, out color); break;
                    }
                }
                else if (isLine)
                {
                    switch (c)
                    {
                        case "10": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out x1); break;
                        case "20": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out y1); break;
                        case "11": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out x2); break;
                        case "21": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out y2); break;
                        case "62": int.TryParse(v, out color); break;
                        case "6": linetype = v; break; // DXFの線種コード
                    }
                }
                else if (isCircle)
                {
                    switch (c)
                    {
                        case "10": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out cx); break;
                        case "20": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out cy); break;
                        case "40": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out r); break;
                        case "62": int.TryParse(v, out color); break;
                    }
                }
                else if (isText)
                {
                    switch (c)
                    {
                        case "10": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out tx); break;
                        case "20": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out ty); break;
                        case "1": textValue = v; break;
                        case "40": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out height); break;
                        case "50": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out rotation); break;
                        case "62": int.TryParse(v, out color); break;
                    }
                }
                else if (isByblock)
                {
                    switch (c)
                    {
                        case "10": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out x1); break;
                        case "20": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out y1); break;
                        case "11": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out x2); break;
                        case "21": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out y2); break;
                        case "62": int.TryParse(v, out color); break;
                    }

                    // Add BYBLOCK data to the byBlocksList
                    byBlocksList.Add((x1, y1, x2, y2, color));
                }
                else if (isVertex)
                {
                    // Handle vertex data
                    switch (c)
                    {
                        case "10": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out x1); break; // X-coordinate
                        case "20": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out y1); break; // Y-coordinate
                        case "30": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out pz); break; // Z-coordinate (if 3D)
                        case "62": int.TryParse(v, out color); break; // Color code for the vertex
                    }

                    // Add the vertex to the vertices list
                    verticesList.Add((x1, y1, pz, color));
                }
                else if (isPolyline)
                {
                    var currentPolylineVertices = new List<(double x, double y, double z, int color)>();
                    bool isInsidePolyline = true;
                    isClosed = false;
                    color = 7;

                    while (true)
                    {
                        string? cl = sr.ReadLine()?.Trim();
                        string? vl = sr.ReadLine()?.Trim();
                        if (cl == null || v == null) break;

                        if (cl == "0")
                        {
                            if (vl.Equals("VERTEX", StringComparison.OrdinalIgnoreCase))
                            {
                                double vx = 0, vy = 0, vz = 0;

                                while (true)
                                {
                                    string? vc = sr.ReadLine()?.Trim();
                                    string? vv = sr.ReadLine()?.Trim();
                                    if (vc == null || vv == null) break;
                                    if (vc == "0")
                                    {
                                        pushCode = vc;
                                        pushValue = vv;
                                        break;
                                    }

                                    switch (vc)
                                    {
                                        case "10": double.TryParse(vv, NumberStyles.Float, CultureInfo.InvariantCulture, out vx); break;
                                        case "20": double.TryParse(vv, NumberStyles.Float, CultureInfo.InvariantCulture, out vy); break;
                                        case "30": double.TryParse(vv, NumberStyles.Float, CultureInfo.InvariantCulture, out vz); break;
                                        case "62": int.TryParse(vv, out color); break;
                                    }
                                }

                                currentPolylineVertices.Add((vx, vy, vz, color));
                            }
                            else if (vl.Equals("SEQEND", StringComparison.OrdinalIgnoreCase))
                            {
                                break; // Done with this polyline
                            }
                            else
                            {
                                pushCode = cl;
                                pushValue = vl;
                                break;
                            }
                        }
                        else
                        {
                            switch (cl)
                            {
                                case "70":
                                    if (int.TryParse(vl, out int flag))
                                    {
                                        isClosed = (flag & 1) != 0;
                                    }
                                    break;
                                case "62":
                                    int.TryParse(vl, out color);
                                    break;
                            }
                        }
                    }

                    if (currentPolylineVertices.Count > 0)
                    {
                        polylinesList.Add((currentPolylineVertices, isClosed));
                    }
                }


            }

            if (isSolid) solidsList.Add((x1, y1, x2, y2, x3, y3, x4, y4, color));
            if (isArc) arcsList.Add((cx, cy, r, startAngle, endAngle, color, linetype));
            if (isPoint) pointsList.Add((px, py, color));
            if (isLine) linesList.Add((x1, y1, x2, y2, color, linetype));
            if (isCircle) circlesList.Add((cx, cy, r, color, linetype));
            if (isText) textsList.Add((tx, ty, textValue, height, rotation, color));
        }
    }

    return (polylinesList,verticesList, byBlocksList, solidsList, arcsList, pointsList, linesList, circlesList, textsList);
}

       
// ----- Read file off UI thread & batch draw -----
public async Task Load_DXF(string filePath)
{
    if (viewer == null) return; // viewer not ready yet

    if (string.IsNullOrEmpty(filePath) || !File.Exists(filePath)) return;

    try
    {
        StartCountdown(60);

        // parse on background thread
        var (polylinesList, verticesList, byBlocksList, solidsList, arcsList, pointsList, linesList, circlesList, textsListRaw) = await Task.Run(() => ParseDxfEntities(filePath));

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
                await DrawByBlockBatch(byBlockBatch);
            });
        }

        if (verticesList?.Count > 0)
        {
            await DrawEntitiesBatch(verticesList, async (batch) =>
            {
                var vertexBatch = batch.Select(v => (v.x, v.y, 0.0, 0.0, 0.0, 0.0, v.color)).ToList();
                await DrawVertexBatch(vertexBatch);  // Replace with actual method for drawing vertices
            });
        }

        // Batch and draw polylines
        foreach (var (vertices, closed) in polylinesList)
        {
            await DrawPolylineBatch(vertices, closed);
        }

        // Batch and draw solids
        if (solidsList?.Count > 0)
        {
            await DrawEntitiesBatch(solidsList, async (batch) =>
            {
                await DrawSolidBatch(batch); 
            });
        }

        // Batch and draw arcs
        if (arcsList?.Count > 0)
        {
            await DrawEntitiesBatch(arcsList, async (batch) =>
            {
                await DrawArcBatch(batch); 
            });
        }

        // Batch and draw points
        if (pointsList?.Count > 0)
        {
            await DrawEntitiesBatch(pointsList, async (batch) =>
            {
                await DrawPointBatch(batch);
            });
        }

        // Batch and draw lines
        if (linesList?.Count > 0)
        {
            await DrawEntitiesBatch(linesList, async (batch) =>
            {
                await DrawLineBatch(batch); 
            });
        }

        // Batch and draw circles
        if (circlesList?.Count > 0)
        {
            await DrawEntitiesBatch(circlesList, async (batch) =>
            {
                await DrawCircleBatch(batch); 
            });
        }

        // --- Prepare Texts for DrawTextBatch ---
        if (textsListRaw?.Count > 0 && viewer?.NativeHandle != IntPtr.Zero)
        {
            await DrawEntitiesBatch(textsListRaw, async (batch) =>
            {
                await DrawTextBatch(batch);
            });
        }

        if (viewer?.ViewPtr != IntPtr.Zero)
        {
            // Make sure FitAll runs on UI thread and after host layout
            await Application.Current.Dispatcher.InvokeAsync(async () =>
            {
                ResizeViewer(viewer.NativeHandle, this.Width, this.Height);

                // ✅ reset camera to +Z, no twist, fit all
                OCCBridge.ViewHelper.ResetView(viewer.ViewPtr);

                SetShaded(viewer.NativeHandle);

                var title = (string)Application.Current.Resources["str_sousahouhou"];
                viewModelSousahouhou = new EnvViewModel<EnvSousahouhouModel>(title);
                var data = await viewModelSousahouhou.LoadModelAsync((Expression<Func<EnvSousahouhouModel, bool>>)(x => x.Title == title));
                if (data is null) return;
                Attach(HostPanel, viewer, data.First());
            });
        }
    }
    finally
    {
        loadingOverlay.Visible = false;
        ShapeDrawer.ResetView(viewer.NativeHandle);
    }
}

private async Task DrawPolylineBatch(List<(double x, double y, double z, int color)> polylineVertices, bool isClosed)
{
    if (polylineVertices == null || polylineVertices.Count < 2 || viewer?.ContextPtr == IntPtr.Zero) return;

    int n = polylineVertices.Count;

    double[] xArr = polylineVertices.Select(p => p.x).ToArray();
    double[] yArr = polylineVertices.Select(p => p.y).ToArray();
    double[] zArr = polylineVertices.Select(p => p.z).ToArray();

    int[] rArr = polylineVertices.Select(p => (int)AcadColorToRgb(p.color).r).ToArray();
    int[] gArr = polylineVertices.Select(p => (int)AcadColorToRgb(p.color).g).ToArray();
    int[] bArr = polylineVertices.Select(p => (int)AcadColorToRgb(p.color).b).ToArray();

    double[] transparencyArr = new double[n]; // all 0 (opaque)
    bool[] closedArr = new bool[n];           // same value for all vertices
    for (int i = 0; i < n; i++) closedArr[i] = isClosed;

    var ids = PolylineDrawer.DrawPolylineBatch(
        viewer.ContextPtr,
        xArr, yArr, zArr,
        rArr, gArr, bArr,
        transparencyArr,
        closedArr);

    for (int i = 0; i < ids.Length; i++)
        _dxfShapeDict[ids[i]] = new { Type = "Polyline", Data = polylineVertices[i] };
}


private async Task DrawVertexBatch(List<(double x, double y, double z1, double z2, double z3, double z4, int color)> batch)
{
    if (batch == null || batch.Count == 0 || viewer?.ContextPtr == IntPtr.Zero) return;

    int n = batch.Count;

    // Prepare the arrays for coordinates (all z-coordinates are assumed to be 0 for 2D points)
    double[] xArr = batch.Select(b => b.x).ToArray();
    double[] yArr = batch.Select(b => b.y).ToArray();
    double[] zArr = new double[n];  // Z is assumed to be 0 for 2D points

    // Colors
    int[] rArr = batch.Select(b => (int)AcadColorToRgb(b.color).r).ToArray();
    int[] gArr = batch.Select(b => (int)AcadColorToRgb(b.color).g).ToArray();
    int[] bArr = batch.Select(b => (int)AcadColorToRgb(b.color).b).ToArray();

    // Transparency
    double[] tArr = new double[n]; // Default transparency (0 = fully opaque)

    // Call the method that interfaces with OpenCASCADE to draw the points
    var ids = VertexDrawer.DrawVertexBatch(
        viewer.ContextPtr,
        xArr, yArr, zArr,  // Coordinates
        rArr, gArr, bArr,   // Colors
        tArr);              // Transparency

    // Store the IDs of the drawn entities in the dictionary (optional)
    for (int i = 0; i < ids.Length; i++)
        _dxfShapeDict[ids[i]] = new { Type = "Vertex", Data = batch[i] };
}
```

## PolylineDrawer.cpp
```cpp
#include "pch.h"
#include "NativeViewerHandle.h"
#include "PolylineDrawer.h"
#include <AIS_InteractiveContext.hxx>
#include <V3d_Viewer.hxx>
#include <V3d_View.hxx>
#include <AIS_Shape.hxx>
#include <TopoDS_Edge.hxx>
#include <BRepBuilderAPI_MakeEdge.hxx>
#include <gp_Pnt.hxx>
#include <Quantity_Color.hxx>
#include <BRepBuilderAPI_MakePolygon.hxx>
#include <TopoDS_Compound.hxx>

using namespace OCCBridge;

array<int>^ PolylineDrawer::DrawPolylineBatch(
    IntPtr ctxPtr,
    array<double>^ x, array<double>^ y, array<double>^ z,
    array<int>^ r, array<int>^ g, array<int>^ b,
    array<double>^ transparency,
    array<bool>^ closed)
{
    if (ctxPtr == IntPtr::Zero) return gcnew array<int>(0);
    AIS_InteractiveContext* rawCtx = static_cast<AIS_InteractiveContext*>(ctxPtr.ToPointer());
    if (!rawCtx) return gcnew array<int>(0);
    if (x->Length < 2) return gcnew array<int>(0); // at least 2 points

    Handle(AIS_InteractiveContext) ctx(rawCtx);

    try
    {
        BRepBuilderAPI_MakePolygon polylineBuilder;
        for (int i = 0; i < x->Length; i++)
        {
            gp_Pnt pt(x[i], y[i], z[i]);
            polylineBuilder.Add(pt);
        }

        if (closed[0])
            polylineBuilder.Close();

        polylineBuilder.Build();

        Handle(AIS_Shape) aisShape = new AIS_Shape(polylineBuilder.Shape());

        Quantity_Color col(r[0] / 255.0, g[0] / 255.0, b[0] / 255.0, Quantity_TOC_RGB);
        ctx->SetColor(aisShape, col, Standard_False);
        ctx->SetTransparency(aisShape, transparency[0], Standard_False);
        ctx->Display(aisShape, Standard_False);

        array<int>^ ids = gcnew array<int>(1);
        ids[0] = (int)aisShape.get();

        ctx->UpdateCurrentViewer();
        return ids;
    }
    catch (...)
    {
        return gcnew array<int>(0);
    }
}

```

## VertexDrawer.cpp
```cpp
#include "pch.h"
#include "NativeViewerHandle.h"
#include "VertexDrawer.h"
#include <AIS_InteractiveContext.hxx>
#include <V3d_Viewer.hxx>
#include <V3d_View.hxx>
#include <AIS_Shape.hxx>
#include <TopoDS_Vertex.hxx>
#include <gp_Pnt.hxx>
#include <Quantity_Color.hxx>
#include <BRepBuilderAPI_MakeVertex.hxx>

using namespace OCCBridge;

array<int>^ VertexDrawer::DrawVertexBatch(
    IntPtr ctxPtr,
    array<double>^ x, array<double>^ y, array<double>^ z,    // Coordinates of the vertex
    array<int>^ r, array<int>^ g, array<int>^ b,              // Color
    array<double>^ transparency)                               // Transparency
{
    if (ctxPtr == IntPtr::Zero) return gcnew array<int>(0);
    AIS_InteractiveContext* rawCtx = static_cast<AIS_InteractiveContext*>(ctxPtr.ToPointer());
    if (!rawCtx) return gcnew array<int>(0);

    int n = x->Length;
    auto ids = gcnew array<int>(n);

    Handle(AIS_InteractiveContext) ctx(rawCtx);

    // Loop through the input data (vertices)
    for (int i = 0; i < n; i++)
    {
        try
        {
            // Define the position of the vertex (point)
            gp_Pnt point(x[i], y[i], z[i]);

            // Create the vertex
            TopoDS_Vertex vertex = BRepBuilderAPI_MakeVertex(point);

            // Create a shape for displaying
            Handle(AIS_Shape) aisShape = new AIS_Shape(vertex);

            // Set color based on the input data
            Quantity_Color col(r[i] / 255.0, g[i] / 255.0, b[i] / 255.0, Quantity_TOC_RGB);
            ctx->SetColor(aisShape, col, Standard_False);
            ctx->SetTransparency(aisShape, transparency[i], Standard_False);

            // Display the shape in the viewer
            ctx->Display(aisShape, Standard_False);
            ctx->Activate(aisShape, 1, Standard_True);

            ids[i] = (int)aisShape.get();
        }
        catch (...)
        {
            ids[i] = 0; // Mark failed vertex creation
        }
    }

    // Update the viewer to display all the newly created shapes
    ctx->UpdateCurrentViewer();
    return ids;
}

``