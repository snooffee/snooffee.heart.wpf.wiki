**Goal:** Parse `3DFACE` entities from an AC1009 (R12) DXF, feed them to your drawing pipeline, and render them in Open CASCADE (OCC) through a C++/CLI bridge. This tutorial contains *complete, copy-paste-ready* C# and C++ files, step-by-step integration instructions, build notes, and troubleshooting tips.



## 🧭 Overview (What you'll get)

* ✅ Changes to your **DXF parser** (`ParseDxfEntities`) to capture `3DFACE` entities.
* ✅ `Faces3D` C# async method to batch-send faces to native code.
* ✅ `Faces3DDrawer.h` and `Faces3DDrawer.cpp` C++/CLI files to create OCC faces and display them in the AIS context.
* ✅ Example call in `LoadDxfAsync` to batch-draw faces.
* ✅ Build & run notes, and troubleshooting.

---

## ▶️ Prerequisites

* Visual Studio with C++/CLI support and your existing `OCCBridge` project (C++/CLI) that already contains `NativeViewerHandle` and other drawers.
* Open CASCADE Technology (OCCT) library linked into your `OCCBridge` project.
* Your WPF app already uses the pattern shown (DrawXxxBatch native bridge + C# wrapper methods).

---

## 🗂️ Files you'll add / modify

* **C# (in your WPF project)**

  * Modify `ParseDxfEntities(...)` — add `faces3DList` collection and parsing logic.
  * Update `LoadDxfAsync(...)` tuple unpacking to include `faces3DList`.
  * Add `Faces3D(ViewerHandle viewer, List<...> batch)` async method.
  * Add batch call in `LoadDxfAsync`.

* **C++/CLI (in OCCBridge project)**

  * `Faces3DDrawer.h`  — header exposing `DrawFaces3DBatch`.
  * `Faces3DDrawer.cpp` — implementation using Open CASCADE to build faces and display them.

---

## 🛠 Step 1 — Update DXF Parser (C#)

Make these changes inside your existing `ParseDxfEntities(string filePath)` method.

1. **Add list variable** near other lists initialization:

```csharp
var faces3DList = new List<(double x1, double y1, double z1,
                             double x2, double y2, double z2,
                             double x3, double y3, double z3,
                             double x4, double y4, double z4,
                             int color)>(1024);
```

2. **Parse `3DFACE` attributes** in the main entity parsing `switch` (the same place you treat `SOLID`):

```csharp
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
```

3. **Finalize entity** — add to `faces3DList` in the final `switch (entity)`:

```csharp
case "3DFACE":
    faces3DList.Add((x1, y1, z1, x2, y2, z2, x3, y3, z3, x4, y4, z4, color));
    break;
```

4. **Return tuple** — include `faces3DList` in the `return` tuple from `ParseDxfEntities` (insert before `arcsList` or where appropriate). Also update the method signature usage sites accordingly.

---

## 🧩 Step 2 — Update `LoadDxfAsync` tuple unpacking (C#)

When you call `ParseDxfEntities`, update the receiving variables to include `faces3DList`. Example:

```csharp
var (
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
    faces3DList,   // <- NEW
    arcsList,
    pointsList,
    linesList,
    circlesList,
    textsListRaw) = await Task.Run(() => ParseDxfEntities(filePath));
```

---

## 🖼 Step 3 — Batch-call and wire `Faces3D` drawing (C#)

Add the batch call where you draw other entity batches (e.g., after solids/circles):

```csharp
// ---------------- FACES 3D ----------------
if (faces3DList?.Count > 0)
{
    await DrawEntitiesBatch(faces3DList, async (batch) =>
    {
        await Faces3D(viewer, batch);
    });
}
```

Then add the following `Faces3D` method (copy this entirely into your C# file):

```csharp
public static async Task Faces3D(ViewerHandle viewer, List<(double x1, double y1, double z1,
                                                             double x2, double y2, double z2,
                                                             double x3, double y3, double z3,
                                                             double x4, double y4, double z4,
                                                             int color)> batch)
{
    if (batch == null || batch.Count == 0 || viewer?.ContextPtr == IntPtr.Zero)
        return;

    int n = batch.Count;

    double[] x1 = batch.Select(f => f.x1).ToArray();
    double[] y1 = batch.Select(f => f.y1).ToArray();
    double[] z1 = batch.Select(f => f.z1).ToArray();

    double[] x2 = batch.Select(f => f.x2).ToArray();
    double[] y2 = batch.Select(f => f.y2).ToArray();
    double[] z2 = batch.Select(f => f.z2).ToArray();

    double[] x3 = batch.Select(f => f.x3).ToArray();
    double[] y3 = batch.Select(f => f.y3).ToArray();
    double[] z3 = batch.Select(f => f.z3).ToArray();

    double[] x4 = batch.Select(f => f.x4).ToArray();
    double[] y4 = batch.Select(f => f.y4).ToArray();
    double[] z4 = batch.Select(f => f.z4).ToArray();

    int[] r = batch.Select(f => (int)AcadColorToRgb(f.color).r).ToArray();
    int[] g = batch.Select(f => (int)AcadColorToRgb(f.color).g).ToArray();
    int[] b = batch.Select(f => (int)AcadColorToRgb(f.color).b).ToArray();

    double[] transparency = new double[n]; // opaque

    var ids = Faces3DDrawer.DrawFaces3DBatch(
        viewer.ContextPtr,
        x1, y1, z1,
        x2, y2, z2,
        x3, y3, z3,
        x4, y4, z4,
        r, g, b,
        transparency);

    for (int i = 0; i < ids.Length; i++)
        _dxfShapeDict[ids[i]] = new { Type = "3DFACE", Data = batch[i] };
}
```

---

## 🧩 Step 4 — Add C++/CLI Bridge files (OCCBridge project)

### ➕ `Faces3DDrawer.h`

```cpp
#pragma once
#include <vcclr.h>
using namespace System;

namespace OCCBridge
{
    public ref class Faces3DDrawer
    {
    public:
        /// Draws a batch of 3D faces (planar polygons with up to 4 vertices).
        static array<int>^ DrawFaces3DBatch(
            IntPtr ctxPtr,
            array<double>^ x1, array<double>^ y1, array<double>^ z1,
            array<double>^ x2, array<double>^ y2, array<double>^ z2,
            array<double>^ x3, array<double>^ y3, array<double>^ z3,
            array<double>^ x4, array<double>^ y4, array<double>^ z4,
            array<int>^ r, array<int>^ g, array<int>^ b,
            array<double>^ transparency);
    };
}
```

### ➕ `Faces3DDrawer.cpp`

```cpp
#include "pch.h"
#include "NativeViewerHandle.h"
#include "Faces3DDrawer.h"

#include <AIS_InteractiveContext.hxx>
#include <AIS_Shape.hxx>
#include <BRepBuilderAPI_MakePolygon.hxx>
#include <BRepBuilderAPI_MakeFace.hxx>
#include <TopoDS_Compound.hxx>
#include <BRep_Builder.hxx>
#include <gp_Pnt.hxx>
#include <Quantity_Color.hxx>
#include <TopoDS.hxx>

using namespace OCCBridge;

array<int>^ Faces3DDrawer::DrawFaces3DBatch(
    IntPtr ctxPtr,
    array<double>^ x1, array<double>^ y1, array<double>^ z1,
    array<double>^ x2, array<double>^ y2, array<double>^ z2,
    array<double>^ x3, array<double>^ y3, array<double>^ z3,
    array<double>^ x4, array<double>^ y4, array<double>^ z4,
    array<int>^ r, array<int>^ g, array<int>^ b,
    array<double>^ transparency)
{
    // Safety checks
    if (ctxPtr == IntPtr::Zero) return gcnew array<int>(0);
    AIS_InteractiveContext* rawCtx = static_cast<AIS_InteractiveContext*>(ctxPtr.ToPointer());
    if (!rawCtx) return gcnew array<int>(0);
    if (x1->Length == 0 || x2->Length == 0 || x3->Length == 0) return gcnew array<int>(0);

    Handle(AIS_InteractiveContext) ctx(rawCtx);
    int n = x1->Length;

    array<int>^ ids = gcnew array<int>(n);

    try
    {
        for (int i = 0; i < n; i++)
        {
            // Create polygon
            BRepBuilderAPI_MakePolygon polygon;
            gp_Pnt p1(x1[i], y1[i], z1[i]);
            gp_Pnt p2(x2[i], y2[i], z2[i]);
            gp_Pnt p3(x3[i], y3[i], z3[i]);
            polygon.Add(p1);
            polygon.Add(p2);
            polygon.Add(p3);

            // If 4th exists and not NaN, add
            if (i < x4->Length && !std::isnan(x4[i]))
            {
                gp_Pnt p4(x4[i], y4[i], z4[i]);
                polygon.Add(p4);
            }

            polygon.Close();

            // Create face
            TopoDS_Face face = BRepBuilderAPI_MakeFace(polygon.Wire());
            Handle(AIS_Shape) aisFace = new AIS_Shape(face);

            // Apply color
            Quantity_Color col(r[i] / 255.0, g[i] / 255.0, b[i] / 255.0, Quantity_TOC_RGB);
            ctx->SetColor(aisFace, col, Standard_False);

            // Apply transparency
            double tVal = (i < transparency->Length) ? transparency[i] : 0.0;
            ctx->SetTransparency(aisFace, tVal, Standard_False);

            // Display
            ctx->Display(aisFace, Standard_False);

            ids[i] = (int)aisFace.get();
        }

        ctx->UpdateCurrentViewer();
        return ids;
    }
    catch (...)
    {
        return gcnew array<int>(0);
    }
}
```

> 💡 **Important:** `Faces3DDrawer.cpp` uses `BRepBuilderAPI_MakePolygon` + `BRepBuilderAPI_MakeFace`. If four points are non-planar, `MakeFace` may still create a face but results could be unexpected. See troubleshooting below.

---

## 🧾 Step 5 — Build instructions (Visual Studio)

1. Add the two C++ files (`Faces3DDrawer.h/cpp`) to your `OCCBridge` project.
2. Make sure `pch.h` exists and includes the usual OCCT headers or at least windows includes.
3. Ensure your project links to OCCT libraries and the include directories are set.
4. Build `OCCBridge` as a mixed-mode DLL referenced by your WPF project.
5. In your WPF project, add a `using OCCBridge;` and make sure you can call `Faces3DDrawer.DrawFaces3DBatch` from C#.

---

## 🧰 Troubleshooting & Tips

* ❗ **Non-planar quads**: If the 4 vertices are not coplanar, `MakeFace` might fail or produce twisted geometry. Option: triangulate quads into two triangles (split 1–2–3 and 1–3–4).

* 🐞 **Null viewer/context**: Ensure `viewer.ContextPtr` is a valid `AIS_InteractiveContext*`. You already check this in C# before calling.

* ⚠️ **Large DXF meshes**: For thousands of faces batching is mandatory — keep using `DrawEntitiesBatch`. You can also group nearby faces into a compound for fewer AIS shapes.

* 🔄 **Selection & IDs**: We store `(int)aisShape.get()` in `_dxfShapeDict`. That value is the raw pointer cast to int — it works as an identifier but be careful on 64-bit (pointer truncation). If your app is x64, prefer to store `long` or `IntPtr` instead.

* 🎨 **Colors**: We convert from 0–255 ints to `Quantity_Color` floats. If your color index mapping differs, adapt `AcadColorToRgb` accordingly.

* 🧱 **Performance**: If you create thousands of individual `AIS_Shape` objects, the viewer update can be slow. Consider building a single compound for a group of faces and display as a single `AIS_Shape`.

---

## ✅ Optional improvements

* Triangulate non-planar quads automatically.
* Create a single `TopoDS_Compound` per batch and display one `AIS_Shape` for many faces to reduce viewer overhead.
* Add layer/layer-color handling and linetype visualization.
* Add per-face material or double-sided shading.

---
