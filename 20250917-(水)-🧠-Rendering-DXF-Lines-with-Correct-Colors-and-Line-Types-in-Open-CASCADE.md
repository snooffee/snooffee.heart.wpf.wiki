
## **Step 1: Parse DXF entities in C#**

Your `ParseDxfEntities` method correctly reads lines, circles, and text from a DXF file.

Key points:

```csharp
if (isLine)
{
    switch (c)
    {
        case "10": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out x1); break;
        case "20": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out y1); break;
        case "11": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out x2); break;
        case "21": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out y2); break;
        case "62": int.TryParse(v, out color); break; // DXF color
        case "6": linetype = v; break;               // DXF line type string
    }
}
```

* `"6"` code in DXF is the **line type name** (CONTINUOUS, DASHED, CENTER, etc.)
* `"62"` is the **DXF color code**
* This data is stored in a **tuple**: `(x1, y1, x2, y2, color, linetype)`

---

## **Step 2: Prepare data arrays for C++/CLI**

Before calling `DrawLineBatch`, convert your lists into arrays:

```csharp
var lines = parsedData.lines;
double[] x1Arr = lines.Select(l => l.x1).ToArray();
double[] y1Arr = lines.Select(l => l.y1).ToArray();
double[] x2Arr = lines.Select(l => l.x2).ToArray();
double[] y2Arr = lines.Select(l => l.y2).ToArray();
int[] rArr = lines.Select(l => AcadColorToRgb(l.color).r).ToArray();
int[] gArr = lines.Select(l => AcadColorToRgb(l.color).g).ToArray();
int[] bArr = lines.Select(l => AcadColorToRgb(l.color).b).ToArray();
string[] lineTypes = lines.Select(l => l.linetype).ToArray();
double[] transparency = lines.Select(l => 0.0).ToArray(); // optional
```

* `AcadColorToRgb` converts DXF color index to RGB.
* `lineTypes` is passed to C++/CLI to control wire type.

---

## **Step 3: Call C++/CLI `DrawLineBatch`**

```csharp
IntPtr ctxPtr = viewer.NativeHandle; // your OCCT viewer context
int[] ids = ShapeDrawer.DrawLineBatch(
    ctxPtr,
    x1Arr, y1Arr, new double[x1Arr.Length], // z = 0 for 2D DXF
    x2Arr, y2Arr, new double[x1Arr.Length],
    lineTypes,
    rArr, gArr, bArr,
    transparency
);
```

* You pass the **line coordinates**, **line types**, **colors**, and optional **transparency**.
* Returns an array of integer IDs that track the `AIS_Shape` objects.

---

## **Step 4: Inside C++/CLI `DrawLineBatch`**

### 1️⃣ Convert managed data to native points

```cpp
gp_Pnt p1(x1[i], y1[i], z1[i]);
gp_Pnt p2(x2[i], y2[i], z2[i]);
```

* `gp_Pnt` is OCCT’s 3D point class.
* Z can be 0 for 2D DXF.

---

### 2️⃣ Build the OCCT edge

```cpp
GC_MakeSegment seg(p1, p2);
Handle(Geom_TrimmedCurve) geomLine = seg.Value();
Handle(AIS_Shape) aisLine = new AIS_Shape(BRepBuilderAPI_MakeEdge(geomLine));
aisLine->SetDisplayMode(AIS_WireFrame);
```

* Creates a **trimmed curve** for the line.
* Wraps it in an `AIS_Shape` for OCCT display.

---

### 3️⃣ Map DXF line type → OCCT

```cpp
Aspect_TypeOfLine occType = Aspect_TOL_SOLID; // default
System::String^ s = lineTypes[i]->Trim()->ToUpperInvariant();
if (s->IndexOf("DASH") >= 0)         occType = Aspect_TOL_DASH;
else if (s->IndexOf("DOT") >= 0)     occType = Aspect_TOL_DOT;
else if (s->IndexOf("CENTER") >= 0)  occType = Aspect_TOL_DOTDASH;
```

* `Aspect_TypeOfLine` is the **OCCT wire style** enum.
* For `DASH`, `DOT`, `DOTDASH` OCCT uses **predefined patterns**.
* Your `SetWireAspect` is the **correct call** — `SetLineAspect` alone won’t apply to edges.

---

### 4️⃣ Apply color and wire aspect

```cpp
double dr = r[i] / 255.0;
double dg = g[i] / 255.0;
double db = b[i] / 255.0;
Quantity_Color qcol(dr, dg, db, Quantity_TOC_RGB);

Handle(Prs3d_Drawer) drawer = aisLine->Attributes();
if (drawer.IsNull()) drawer = new Prs3d_Drawer();

Handle(Prs3d_LineAspect) lineAsp = new Prs3d_LineAspect(qcol, occType, 1.0);
drawer->SetWireAspect(lineAsp);
aisLine->SetAttributes(drawer);
```

* `SetWireAspect` **applies the style to wireframe edges**.
* Width, color, and transparency are controlled here.

---

### 5️⃣ Display line in OCCT context

```cpp
ctx->Display(aisLine, Standard_False);
ctx->SetColor(aisLine, qcol, Standard_False);
ctx->SetTransparency(aisLine, transparency[i], Standard_False);
ctx->UpdateCurrentViewer();
```

* `Display` shows the object in the viewer.
* `SetColor` and `SetTransparency` ensure the visual matches DXF data.

---

## **Step 5: Important Notes**

1. **Why `SetWireAspect` instead of `SetLineAspect`?**

   * `SetLineAspect` only affects **default presentation modes** or AIS shapes in some display contexts.
   * For edge/wireframe lines, `SetWireAspect` is **mandatory** to see the dashed/dotted style.

2. **Dash size / scale**

   * OCCT will scale the dash pattern automatically based on **viewer zoom**.
   * If lines appear too short/long, you might need to **subdivide the edge** manually or use a newer OCCT version.

3. **Performance**

   * Drawing thousands of lines individually can be slow. Consider **batching** if needed.
   * You already have a **batch method** using arrays, which is efficient.

4. **2D DXF rendering**

   * Set all Z coordinates to `0`.
   * The viewer should be orthographic for true 2D view.

---

## ✅ **Summary of Key Steps**

| Step | Action                                                     |
| ---- | ---------------------------------------------------------- |
| 1    | Parse DXF in C# → get coordinates, color, line type        |
| 2    | Convert C# lists → arrays                                  |
| 3    | Call `DrawLineBatch` (C++/CLI) with arrays                 |
| 4    | Inside C++/CLI: create AIS\_Shape for each line            |
| 5    | Map DXF line type → OCCT `Aspect_TypeOfLine`               |
| 6    | Create `Prs3d_LineAspect` with color + type                |
| 7    | Use `drawer->SetWireAspect(lineAsp)`                       |
| 8    | Display with `ctx->Display`, `SetColor`, `SetTransparency` |
| 9    | Update viewer with `ctx->UpdateCurrentViewer()`            |

---

# 🥔The code
## ShapeDrawer.h
```cpp
static array<int>^ DrawLineBatch(
    IntPtr ctxPtr,
    array<double>^ x1, array<double>^ y1, array<double>^ z1,
    array<double>^ x2, array<double>^ y2, array<double>^ z2,
    array<System::String^>^ lineTypes, // NEW: DXF line type
    array<int>^ r, array<int>^ g, array<int>^ b,
    array<double>^ transparency);
```
## ShapeDrawer.cpp
```cpp
// C++/CLI method in ShapeDrawer
array<int>^ ShapeDrawer::DrawLineBatch(
    System::IntPtr ctxPtr,
    array<double>^ x1, array<double>^ y1, array<double>^ z1,
    array<double>^ x2, array<double>^ y2, array<double>^ z2,
    array<System::String^>^ lineTypes,      // DXF linetype names
    array<int>^ r, array<int>^ g, array<int>^ b,
    array<double>^ transparency)
{
    if (ctxPtr == System::IntPtr::Zero)
        return gcnew array<int>(0);

    AIS_InteractiveContext* rawCtx =
        static_cast<AIS_InteractiveContext*>(ctxPtr.ToPointer());
    if (!rawCtx)
        return gcnew array<int>(0);

    Handle(AIS_InteractiveContext) ctx(rawCtx);

    int n = x1->Length;
    auto ids = gcnew array<int>(n);

    for (int i = 0; i < n; ++i)
    {
        gp_Pnt p1(x1[i], y1[i], z1[i]);
        gp_Pnt p2(x2[i], y2[i], z2[i]);
        if (p1.IsEqual(p2, 1e-9)) { ids[i] = 0; continue; }

        GC_MakeSegment seg(p1, p2);
        if (!seg.IsDone()) { ids[i] = 0; continue; }

        Handle(Geom_TrimmedCurve) geomLine = seg.Value();
        Handle(AIS_Shape) aisLine = new AIS_Shape(BRepBuilderAPI_MakeEdge(geomLine));
        aisLine->SetDisplayMode(AIS_WireFrame);

        // Map DXF linetype string to Aspect_TypeOfLine
        Aspect_TypeOfLine occType = Aspect_TOL_SOLID; // default
        if (lineTypes != nullptr && i < lineTypes->Length && lineTypes[i] != nullptr)
        {
            System::String^ s = lineTypes[i]->Trim()->ToUpperInvariant();
            if (s->IndexOf("DASH") >= 0)         occType = Aspect_TOL_DASH;
            else if (s->IndexOf("DASHED1") >= 0)     occType = Aspect_TOL_DASH;
            else if (s->IndexOf("DASHED2") >= 0)     occType = Aspect_TOL_DASH;
            else if (s->IndexOf("DOT") >= 0)     occType = Aspect_TOL_DOT;
            else if (s->IndexOf("CENTER") >= 0)  occType = Aspect_TOL_DOTDASH;
            else if (s->IndexOf("CENTER1") >= 0)  occType = Aspect_TOL_DOTDASH;
            else if (s->IndexOf("CENTER2") >= 0)  occType = Aspect_TOL_DOTDASH;
            else                                occType = Aspect_TOL_SOLID;
        }

        // Build per-line colour
        double dr = (r != nullptr && i < r->Length) ? (double)r[i] / 255.0 : 0.5;
        double dg = (g != nullptr && i < g->Length) ? (double)g[i] / 255.0 : 0.5;
        double db = (b != nullptr && i < b->Length) ? (double)b[i] / 255.0 : 0.5;
        Quantity_Color qcol(dr, dg, db, Quantity_TOC_RGB);

        // *** get current drawer or create new ***
        Handle(Prs3d_Drawer) drawer = aisLine->Attributes();
        

        // *** create new LineAspect with our colour + linetype ***
        Handle(Prs3d_LineAspect) lineAsp = 
            new Prs3d_LineAspect(qcol, occType, 1.0);
        
        drawer->SetWireAspect(lineAsp);
        aisLine->SetAttributes(drawer);

        // Display, then still apply colour & transparency via context
        ctx->Display(aisLine, Standard_False);
        ctx->SetColor(aisLine, qcol, Standard_False);

        // restore aspect
        aisLine->Attributes()->SetLineAspect(lineAsp);
        ctx->Redisplay(aisLine, Standard_False);


        if (transparency != nullptr && i < transparency->Length)
            ctx->SetTransparency(aisLine, transparency[i], Standard_False);

        ids[i] = (int)aisLine.get(); // track pointer as ID
    }

    ctx->UpdateCurrentViewer();
    return ids;
}
```

## Usage
```csharp
// ----- Parser that returns line & circle lists -----
private (List<(double x1, double y1, double x2, double y2, int color, string linetype)> lines,
 List<(double cx, double cy, double r, int color)> circles,
 List<(double x, double y, string value, double height, double rotation, int color)> texts)
ParseDxfEntities(string filePath)
{
    var linesList = new List<(double, double, double, double, int, string)>();
    var circlesList = new List<(double, double, double, int)>();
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

            double x1 = 0, y1 = 0, x2 = 0, y2 = 0;
            double cx = 0, cy = 0, r = 0;
            double tx = 0, ty = 0, height = 0, rotation = 0;
            string textValue = "";
            int color = 7;
            string linetype = "CONTINUOUS"; // DXFデフォルト線種

            bool isLine = entity == "LINE";
            bool isCircle = entity == "CIRCLE";
            bool isText = entity == "TEXT";

            while (true)
            {
                string? c = sr.ReadLine();
                string? v = sr.ReadLine();
                if (c == null || v == null) break;
                c = c.Trim(); v = v.Trim();
                if (c == "0") { pushCode = c; pushValue = v; break; }

                if (isLine)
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
            }

            if (isLine) linesList.Add((x1, y1, x2, y2, color, linetype));
            if (isCircle) circlesList.Add((cx, cy, r, color));
            if (isText) textsList.Add((tx, ty, textValue, height, rotation, color));
        }
    }

    return (linesList, circlesList, textsList);
}


// ----- Color mapper -----
private static (byte r, byte g, byte b) AcadColorToRgb(int index)
{
    return index switch
    {
        1 => (255, 0, 0),
        2 => (255, 255, 0),
        3 => (0, 255, 0),
        4 => (0, 255, 255),
        5 => (0, 0, 255),
        6 => (255, 0, 255),
        7 => (128, 128, 128),
        _ => (128, 128, 128)
    };
}
```