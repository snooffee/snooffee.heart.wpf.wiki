## **1️⃣ Project Setup**

**Requirements:**

* Visual Studio 2022 or newer
* Open CASCADE Technology (OCCT) 7.x or later
* .NET 6 WPF Project
* C++/CLI project for bridging OCCT to C#

**Step 1:** Create a **C++/CLI Bridge Project**

* Name it `DxfOCCBridge`
* Set **CLR support** in project properties
* Add references to OCCT libraries (`TKMath`, `TKG2d`, `TKG3d`, `TKBRep`, `TKGeomBase`, `TKTopAlgo`, etc.)

**Step 2:** Create a **WPF Project**

* Name it `WpfCadApp`
* Add reference to your C++/CLI project `DxfOCCBridge`

---

## **2️⃣ Implement LineDrawer in C++/CLI**

This class **wraps Open CASCADE drawing** and **raises events to C#**.

### **2.1 LineDrawer.h**

```cpp
#pragma once
#include <vcclr.h>
using namespace System;
#include <AIS_Shape.hxx>

namespace DxfOCC
{
    struct LineResult
    {
        Handle(AIS_Shape) ais;
        TopoDS_Edge edge;
    };
    class NativeViewerHandle;

    public ref class LineDrawer
    {
    public:
        // Event to notify C# when a line is created
        delegate void LineCreatedDelegate(
            double x1, double y1, double z1,
            double x2, double y2, double z2,
            int r, int g, int b,
            double thickness,
            System::String^ lineType
        );

        static event LineCreatedDelegate^ LineCreated;

        static void RaiseLineCreated(
            double x1, double y1, double z1,
            double x2, double y2, double z2,
            int r, int g, int b,
            double thickness,
            System::String^ lineType)
        {
            LineCreated(x1, y1, z1, x2, y2, z2, r, g, b, thickness, lineType);
        }

        static Handle(AIS_Shape) DrawLine(
            Handle(V3d_View) view,
            IntPtr viewerHandlePtr,
            double dragStartX, double dragStartY,
            double dragEndX, double dragEndY,
            int h, int w);
    };
}
```

✅ **Explanation:**

* `LineCreatedDelegate` → used to send **line coordinates, color, thickness, type** to C#
* `RaiseLineCreated` → invokes the event

---

### **2.2 LineDrawer.cpp**

```cpp
// Extract line endpoints
bool ExtractLinePoints(const TopoDS_Edge& edge,
    double& x1, double& y1, double& z1,
    double& x2, double& y2, double& z2)
{
    if (edge.IsNull()) return false;

    Standard_Real f, l;
    Handle(Geom_Curve) curve = BRep_Tool::Curve(edge, f, l);
    if (curve.IsNull()) return false;

    gp_Pnt p1 = curve->Value(f);
    gp_Pnt p2 = curve->Value(l);

    x1 = p1.X(); y1 = p1.Y(); z1 = p1.Z();
    x2 = p2.X(); y2 = p2.Y(); z2 = p2.Z();
    return true;
}

// Send line to C# with color, thickness, type
void SendLineToCSharp(Handle(AIS_Shape) ais,
    double x1, double y1, double z1,
    double x2, double y2, double z2)
{
    if (ais.IsNull()) return;

    Handle(Prs3d_Drawer) drawer = ais->Attributes();
    Handle(Prs3d_LineAspect) wireAspect = drawer->WireAspect();

    int r = 255, g = 0, b = 0;
    double thickness = 2.0;
    System::String^ lineType = "Solid";

    if (!wireAspect.IsNull())
    {
        Handle(Graphic3d_AspectLine3d) aspLine = wireAspect->Aspect();
        if (!aspLine.IsNull())
        {
            Quantity_Color col = aspLine->Color();
            r = (int)(col.Red() * 255);
            g = (int)(col.Green() * 255);
            b = (int)(col.Blue() * 255);

            thickness = aspLine->Width();

            switch (aspLine->Type())
            {
                case Aspect_TOL_SOLID: lineType = "Solid"; break;
                case Aspect_TOL_DASH: lineType = "Dash"; break;
                case Aspect_TOL_DOT: lineType = "Dot"; break;
                default: lineType = "Solid"; break;
            }
        }
    }

    DxfOCC::LineDrawer::RaiseLineCreated(
        x1, y1, z1, x2, y2, z2, r, g, b, thickness, lineType
    );
}

// Main DrawLine function
Handle(AIS_Shape) LineDrawer::DrawLine(
    Handle(V3d_View) view,
    IntPtr viewerHandlePtr,
    double dragStartX, double dragStartY,
    double dragEndX, double dragEndY,
    int h, int w)
{
    if (viewerHandlePtr == IntPtr::Zero) return nullptr;

    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull()) return nullptr;

    gp_Pnt start, end;
    ResolveLineEndpoints(native, view, (int)dragStartX, (int)dragStartY, (int)dragEndX, (int)dragEndY, start, end);

    if (start.IsEqual(end, 1e-9)) return nullptr;

    Handle(AIS_InteractiveContext) ctx = native->context;
    LineResult lr = MakeEdgeVisual(ctx, start, end);
    PersistSegment(native, lr);

    // Send line to C#
    double x1, y1, z1, x2, y2, z2;
    if (ExtractLinePoints(lr.edge, x1, y1, z1, x2, y2, z2))
    {
        SendLineToCSharp(lr.ais, x1, y1, z1, x2, y2, z2);
    }

    if (ShouldCloseLoop(native)) return FinalizeLoop(native);
    return lr.ais;
}
```

---

## **3️⃣ Hook C++ Event in WPF**

### **3.1 Attach Mouse Interaction**

```csharp
panel.MouseUp += (_, e) =>
{
    if (IsLeftButtonClick(e.Button))
    {
        OnMouseUp(viewer.NativeHandle, e.X, e.Y, panel.Height, panel.Width, false);
        DxfOCC.LineDrawer.LineCreated += OnLineCreated;
    }
};
```

### **3.2 OnLineCreated handler**

```csharp
private static async void OnLineCreated(
    double x1, double y1, double z1,
    double x2, double y2, double z2,
    int r, int g, int b,
    double thickness,
    string lineType)
{
    Color color = Color.FromArgb(r, g, b);

    var newItem = new CadDataModel
    {
        Title = "CAD",
        Spec = "CAD",
        Start_x = x1,
        Start_y = y1,
        Start_z = z1,
        End_x = x2,
        End_y = y2,
        End_z = z2,
        Width = thickness,
        Type = lineType,
        Deleteable = 0
    };

    var newItems = new List<CadDataModel> { newItem };
    var db = new EnvViewModel<CadDataModel>("");
    await db.AddtoTempDatabase(newItems);
}
```

✅ **Explanation:**

* Converts C++ line properties to C# model
* Saves to database asynchronously
* Captures color, thickness, and type

---

## **4️⃣ CadDataModel Example**

```csharp
public class CadDataModel
{
    public string Title { get; set; }
    public string Spec { get; set; }
    public double Start_x { get; set; }
    public double Start_y { get; set; }
    public double Start_z { get; set; }
    public double End_x { get; set; }
    public double End_y { get; set; }
    public double End_z { get; set; }
    public double Width { get; set; }
    public string Type { get; set; }
    public int Deleteable { get; set; }
}
```

---

## **5️⃣ Saving to SQLite Database**

```csharp
public class EnvViewModel<T>
{
    private string _dbPath;

    public EnvViewModel(string dbPath)
    {
        _dbPath = dbPath;
    }

    public async Task AddtoTempDatabase(List<T> items)
    {
        using var conn = new SQLiteConnection($"Data Source={_dbPath}");
        await conn.OpenAsync();
        using var tran = conn.BeginTransaction();

        foreach (var item in items)
        {
            var cmd = conn.CreateCommand();
            cmd.CommandText = @"
                INSERT INTO CadTable (Title, Spec, StartX, StartY, StartZ, EndX, EndY, EndZ, Width, Type, Deleteable)
                VALUES (@Title, @Spec, @StartX, @StartY, @StartZ, @EndX, @EndY, @EndZ, @Width, @Type, @Deleteable)";
            cmd.Parameters.AddWithValue("@Title", ((CadDataModel)item).Title);
            cmd.Parameters.AddWithValue("@Spec", ((CadDataModel)item).Spec);
            cmd.Parameters.AddWithValue("@StartX", ((CadDataModel)item).Start_x);
            cmd.Parameters.AddWithValue("@StartY", ((CadDataModel)item).Start_y);
            cmd.Parameters.AddWithValue("@StartZ", ((CadDataModel)item).Start_z);
            cmd.Parameters.AddWithValue("@EndX", ((CadDataModel)item).End_x);
            cmd.Parameters.AddWithValue("@EndY", ((CadDataModel)item).End_y);
            cmd.Parameters.AddWithValue("@EndZ", ((CadDataModel)item).End_z);
            cmd.Parameters.AddWithValue("@Width", ((CadDataModel)item).Width);
            cmd.Parameters.AddWithValue("@Type", ((CadDataModel)item).Type);
            cmd.Parameters.AddWithValue("@Deleteable", ((CadDataModel)item).Deleteable);
            await cmd.ExecuteNonQueryAsync();
        }

        tran.Commit();
    }
}
```

---


1. **Left-click / drag** → draw line, store all lines in a **temporary `List<CadDataModel>` (`newItems`)**. **Do not save to database yet.**
2. **Right-click** → indicates “finalize drawing”; then save **all lines in `newItems` to the database at once**.

This way, you can continuously draw lines without waiting for DB writes after every line.

Here’s how to implement it:

---

### **Step 1: Keep a static list to store new lines temporarily**

```csharp
// Add at class level
private static List<CadDataModel> newItems = new List<CadDataModel>();
```

---

### **Step 2: Modify MouseUp**

```csharp
panel.MouseUp += (_, e) =>
{
    if (IsLeftButtonClick(e.Button))
    {
        // Draw line
        OnMouseUp(viewer.NativeHandle, e.X, e.Y, panel.Height, panel.Width, false);

        // Subscribe to the line created event
        DxfOCC.LineDrawer.LineCreated += OnLineCreated;
    }
    else if (IsRightButtonClick(e.Button))
    {
        // Draw last segment if needed
        OnMouseUp(viewer.NativeHandle, e.X, e.Y, panel.Height, panel.Width, true);

        // Save all lines in newItems to database
        SaveAllLinesToDatabase();
    }

    ResetMouseFlags(mouseState);
};
```

---

### **Step 3: Modify OnLineCreated to store in `newItems`**

```csharp
private static void OnLineCreated(
    double x1, double y1, double z1,
    double x2, double y2, double z2,
    int r, int g, int b,
    double thickness,
    string lineType)
{
    Color color = Color.FromArgb(r, g, b);

    var newItem = new CadDataModel
    {
        Title = "CAD",
        Spec = "CAD",
        Start_x = x1,
        Start_y = y1,
        Start_z = z1,
        End_x = x2,
        End_y = y2,
        End_z = z2,
        Width = thickness,
        Type = lineType,
        Deleteable = 0
    };

    // Add to temporary list
    newItems.Add(newItem);

    // Do NOT save to database yet
}
```

---

### **Step 4: Save all lines to database on right-click**

```csharp
private static async void SaveAllLinesToDatabase()
{
    if (newItems.Count == 0) return;

    var db = new EnvViewModel<CadDataModel>("");
    await db.AddtoTempDatabase(newItems);

    // Clear temporary list after saving
    newItems.Clear();

    // Unsubscribe from LineCreated to avoid duplicates
    DxfOCC.LineDrawer.LineCreated -= OnLineCreated;
}
```

---

### ✅ **Explanation**

* **`newItems`** collects all lines drawn with left-click.
* **Right-click** acts as “commit” → database save in **one batch**.
* This avoids waiting for DB updates after each line.
* The `LineCreated` event **just adds to list**, never writes directly.

---

If you want, I can also provide a **full ready-to-use version of `Attach()` and all related methods** showing the **complete workflow for drawing multiple lines and saving all on right-click**, fully integrated.

Do you want me to do that?
