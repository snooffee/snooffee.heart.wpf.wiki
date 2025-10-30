# 🐞🥔Fixed and Completed Version

## 🔶 Revolve 2D → 3D in Open CASCADE — Complete Step-by-Step Guide

**Goal:** let the user click a 2D line to become the revolve axis (center line), drag-select a profile (wire or collection of connected edges), and instantly create a revolved 3D solid.
This guide gives full code for: `NativeViewerHandle`, `ShapeDrawer` (center-line display), `GeometryHelper` (selection helper), `ShapeRevolver`, and the `MouseHandler` integration.

---

## 🚦 High-level flow (what happens)

1. Turn on `isRevolveMode`.
2. **Mouse down**: pick the line under the cursor → set `native->revolveAxis` and display a dashed center line (`native->revolveAxisObj`).
3. **Mouse drag & mouse up**: rectangle selection collects profile edges → build a closed `TopoDS_Wire` → make a face → revolve that face around stored axis → display result.
4. Reset revolve state.

---

## 0 — Prerequisites & notes

* Assumes you already have an Open CASCADE viewer with `Handle(AIS_InteractiveContext)` and `Handle(V3d_View)` available.
* Add these files to the same namespace/project where `NativeViewerHandle`, `MouseHandler`, and helpers live (`OCCBridge` assumed).
* Keep lifetime: `NativeViewerHandle` instance is owned elsewhere (viewer); helper classes only store non-owning pointers to it. **Do not allocate or delete** `NativeViewerHandle` in helpers.

---

## 1 — `NativeViewerHandle.h` (state fields)

Add/adjust these fields to your `NativeViewerHandle` so revolve state is centralized.

```cpp
#pragma once

#include <AIS_Shape.hxx>
#include <TopoDS_Wire.hxx>

namespace OCCBridge {

    struct NativeViewerHandle {
        // --- existing members ---
        Handle(AIS_InteractiveContext) context;
        Handle(V3d_View) view;
        // ... other fields ...

        // 🔁 Revolve state
        bool isRevolveMode = false;                   // Revolve mode active
        Handle(AIS_Shape) revolvePreviewShape;        // Preview shape shown during revolve
        gp_Ax1 revolveAxis;                           // Axis about which the shape is revolved
        bool isRevolveAxisSet = false;                // True after user selects axis
        TopoDS_Wire revolveWire;                      // Wire being revolved
        double currentRevolveAngle = 360.0;           // Revolve angle in degrees

        // Visual handle for center/axis line (AIS_Shape)
        Handle(AIS_Shape) revolveAxisObj;             // Displayed center line AIS handle
        Handle(AIS_Shape) revolveAxisShape;           // (optional) original shape AIS handle
        bool isCenterLineSet = false;

        // For selection & dragging
        int dragStartX = 0;
        int dragStartY = 0;
        int dragEndX = 0;
        int dragEndY = 0;
        bool isDragging = false;

        // Other things your project already has
        std::vector<Handle(AIS_Shape)> persistedLines; // 2D lines stored in scene

        NativeViewerHandle()
        {
            // initialize what you need
            isRevolveMode = false;
            currentRevolveAngle = 360.0;
            isRevolveAxisSet = false;
            isCenterLineSet = false;
        }
    };

} // namespace OCCBridge
```

**Why:** centralizes revolve state and visual axis handle. `revolveAxisObj` is the AIS handle for the dashed center line — you can erase it later.

---

## 2 — `ShapeDrawer` helper: display center (dashed) line

Add or update `ShapeDrawer` with a function that shows a dashed, semi-transparent center line and returns its AIS handle so you can store it.

**ShapeDrawer.h**

```cpp
#pragma once
#include <AIS_InteractiveContext.hxx>
#include <TopoDS_Edge.hxx>
#include <AIS_Shape.hxx>

class ShapeDrawer
{
public:
    // Display edge as a dashed center line. Returns AIS_Shape handle (displayed).
    static Handle(AIS_Shape) DisplayCenterLine(const Handle(AIS_InteractiveContext)& context,
                                               const TopoDS_Edge& edge);

    // Keep your existing helpers (BuildWireFromSelection, HighlightSelectedObjects, etc.)
    static TopoDS_Wire BuildWireFromSelection(const AIS_ListOfInteractive& picked);
    static void HighlightSelectedObjects(const Handle(AIS_InteractiveContext)& context, const AIS_ListOfInteractive& picked);
};
```

**ShapeDrawer.cpp**

```cpp
#include "pch.h"
#include "ShapeDrawer.h"

#include <AIS_Shape.hxx>
#include <Prs3d_Drawer.hxx>
#include <Prs3d_LineAspect.hxx>
#include <Prs3d_ShadingAspect.hxx>
#include <Aspect_TypeOfLine.hxx>
#include <Quantity_Color.hxx>
#include <Standard_DefineHandle.hxx>
#include <iostream>

Handle(AIS_Shape) ShapeDrawer::DisplayCenterLine(
    const Handle(AIS_InteractiveContext)& context,
    const TopoDS_Edge& edge)
{
    if (edge.IsNull()) {
        std::cout << "⚠️ DisplayCenterLine: Null edge." << std::endl;
        return nullptr;
    }

    Handle(AIS_Shape) ais = new AIS_Shape(edge);

    // customize the drawer for dashed center-style line
    Handle(Prs3d_Drawer) drawer = ais->Attributes();
    Handle(Prs3d_LineAspect) lineAspect = new Prs3d_LineAspect(
        Quantity_Color(Quantity_NOC_GRAY), Aspect_TOL_DASH, 2.0);
    drawer->SetLineAspect(lineAspect);
    drawer->SetWireAspect(lineAspect);
    drawer->SetTransparency(0.45);

    ais->SetAttributes(drawer);

    // Show it in the context
    context->Display(ais, Standard_True);

    return ais;
}
```

**Why:** visually marks the chosen axis and returns the AIS handle you store in `native->revolveAxisObj`.

---

## 3 — `GeometryHelper` (rectangle selection and handling)

This is the helper that moves `PerformRectangleSelection` out of `MouseHandler`. It returns `true` when selection was processed (so `MouseHandler` will clear drag state & rubber band).

**GeometryHelper.h**

```cpp
#pragma once
#include <AIS_InteractiveContext.hxx>
#include <V3d_View.hxx>

namespace OCCBridge {
    struct NativeViewerHandle;

    class GeometryHelper
    {
    public:
        // Perform rectangle selection and handle extrude/revolve actions.
        // Returns true if selection was handled (caller should reset drag state/rubber band).
        static bool PerformRectangleSelection(
            NativeViewerHandle* native,
            const Handle(AIS_InteractiveContext)& context,
            const Handle(V3d_View)& view,
            int h, int w, int mouseY);
    };
}
```

**GeometryHelper.cpp**

```cpp
#include "pch.h"
#include "GeometryHelper.h"
#include "NativeViewerHandle.h"
#include "ShapeDrawer.h"
#include "ShapeExtruder.h"
#include "ShapeRevolver.h"

#include <AIS_Shape.hxx>
#include <BRepBuilderAPI_MakeWire.hxx>
#include <BRepBuilderAPI_MakeFace.hxx>
#include <BRepBndLib.hxx>
#include <Bnd_Box.hxx>
#include <TopExp_Explorer.hxx>
#include <iostream>

using namespace OCCBridge;

bool GeometryHelper::PerformRectangleSelection(
    NativeViewerHandle* native,
    const Handle(AIS_InteractiveContext)& context,
    const Handle(V3d_View)& view,
    int h,
    int w,
    int mouseY)
{
    if (native == nullptr || context.IsNull() || view.IsNull())
        return false;

    int xMin = std::min(native->dragStartX, native->dragEndX);
    int yMin = std::min(native->dragStartY, native->dragEndY);
    int xMax = std::max(native->dragStartX, native->dragEndX);
    int yMax = std::max(native->dragStartY, native->dragEndY);

    // Select
    context->Select(xMin, yMin, xMax, yMax, view, Standard_False);

    // Collect selected
    bool isAnyObjectSelected = false;
    AIS_ListOfInteractive picked;
    for (context->InitSelected(); context->MoreSelected(); context->NextSelected())
    {
        Handle(AIS_InteractiveObject) obj = context->SelectedInteractive();
        if (!obj.IsNull()) { picked.Append(obj); isAnyObjectSelected = true; }
    }

    ShapeDrawer::HighlightSelectedObjects(context, picked);

    // --- Extrude handling (unchanged) ---
    if (isAnyObjectSelected && native->isExtrudeMode)
    {
        for (AIS_ListOfInteractive::Iterator it(picked); it.More(); it.Next())
        {
            Handle(AIS_InteractiveObject) obj = it.Value();
            Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(obj);
            if (aisShape.IsNull()) continue;

            TopoDS_Shape shape = aisShape->Shape();
            if (shape.IsNull()) continue;

            if (shape.ShapeType() == TopAbs_EDGE)
            {
                TopoDS_Edge detectedEdge = TopoDS::Edge(shape);
                if (detectedEdge.IsNull()) { std::cout << "Edge invalid!" << std::endl; return true; }

                TopoDS_Wire wire = ShapeDrawer::BuildWireFromSelection(picked);
                if (wire.IsNull()) { wire = BRepBuilderAPI_MakeWire(detectedEdge); }

                native->activeWire = wire;
                native->isExtrudingActive = true;
                native->currentExtrudeHeight = 0.0;
                native->lastMouseY = mouseY;

                // compute centroid
                Bnd_Box bbox; BRepBndLib::Add(native->activeWire, bbox);
                Standard_Real xmin, ymin, zmin, xmax, ymax, zmax;
                bbox.Get(xmin, ymin, zmin, xmax, ymax, zmax);
                native->extrudeBasePoint = gp_Pnt((xmin+xmax)/2.0, (ymin+ymax)/2.0, (zmin+zmax)/2.0);

                break;
            }
            else if (shape.ShapeType() == TopAbs_WIRE)
            {
                ShapeExtruder::ExtrudeWireAndDisplay(context, TopoDS::Wire(shape));
                break;
            }
        }
        return true;
    }

    // --- Revolve handling ---
    if (isAnyObjectSelected && native->isRevolveMode && native->isRevolveAxisSet)
    {
        TopoDS_Wire revolveWire = ShapeDrawer::BuildWireFromSelection(picked);

        // fallback: single edge
        if (revolveWire.IsNull())
        {
            for (AIS_ListOfInteractive::Iterator it(picked); it.More(); it.Next())
            {
                Handle(AIS_InteractiveObject) obj = it.Value();
                Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(obj);
                if (aisShape.IsNull()) continue;
                TopoDS_Shape shape = aisShape->Shape();
                if (shape.IsNull()) continue;
                if (shape.ShapeType() == TopAbs_EDGE)
                {
                    revolveWire = BRepBuilderAPI_MakeWire(TopoDS::Edge(shape));
                    break;
                }
            }
        }

        if (revolveWire.IsNull()) { std::cout << "⚠️ No valid wire found for revolve." << std::endl; return true; }

        // ensure face can be made
        BRepBuilderAPI_MakeFace mkFace(revolveWire);
        if (!mkFace.IsDone()) { std::cout << "⚠️ Unable to make face from wire for revolve." << std::endl; return true; }

        // revolve using native->revolveAxis (set earlier at mouse down)
        ShapeRevolver revolver(native);
        revolver.RevolveWireAndDisplayFinal(context, revolveWire, native->currentRevolveAngle);

        native->revolveWire = revolveWire;
        native->isRevolveMode = false;
        native->isRevolveAxisSet = false;

        std::cout << "🌀 Revolve complete around selected axis." << std::endl;
        return true;
    }

    return false;
}
```

**Why:** This keeps geometry handling out of `MouseHandler` and avoids duplicating selection code. It relies on `native->revolveAxis` and `native->revolveAxisObj` set earlier by `OnMouseDown`.

---

## 4 — `ShapeRevolver` — the revolve worker

Implement a class that receives the `NativeViewerHandle*` in the constructor and uses it to revolve.

**ShapeRevolver.h**

```cpp
#pragma once
#include <AIS_Shape.hxx>
#include <BRepPrimAPI_MakeRevol.hxx>
#include <BRepBuilderAPI_MakeFace.hxx>
#include <TopoDS_Shape.hxx>
#include <TopoDS_Wire.hxx>
#include <TopoDS_Face.hxx>
#include <gp_Ax1.hxx>
#include <Standard_Type.hxx>
#include <Quantity_Color.hxx>
#include <iostream>

namespace OCCBridge {
    struct NativeViewerHandle;
}

class ShapeRevolver
{
public:
    explicit ShapeRevolver(OCCBridge::NativeViewerHandle* nativeHandle);

    // Revolve the selected wire or face around the axis stored in native
    bool RevolveWireAndDisplayFinal(const Handle(AIS_InteractiveContext)& context, double angleDeg);
    bool RevolveWireAndDisplayFinal(const Handle(AIS_InteractiveContext)& context, const TopoDS_Wire& wire, double angle);

private:
    OCCBridge::NativeViewerHandle* native;
};
```

**ShapeRevolver.cpp**

```cpp
#include "pch.h"
#include "ShapeRevolver.h"
#include "NativeViewerHandle.h"
#include <BRepBuilderAPI_MakeFace.hxx>
#include <BRepBuilderAPI_Transform.hxx>
#include <BRepPrimAPI_MakeRevol.hxx>

using namespace OCCBridge;

ShapeRevolver::ShapeRevolver(NativeViewerHandle* nativeHandle)
    : native(nativeHandle)
{
}

bool ShapeRevolver::RevolveWireAndDisplayFinal(const Handle(AIS_InteractiveContext)& context, double angleDeg)
{
    if (native->activeWire.IsNull() || !native->isRevolveAxisSet)
    {
        std::cout << "⚠️ No wire or axis selected for revolve." << std::endl;
        return false;
    }
    return RevolveWireAndDisplayFinal(context, native->activeWire, angleDeg);
}

bool ShapeRevolver::RevolveWireAndDisplayFinal(
    const Handle(AIS_InteractiveContext)& context,
    const TopoDS_Wire& wire,
    double angle)
{
    if (wire.IsNull())
    {
        std::cout << "⚠️ No wire provided for revolve." << std::endl;
        return false;
    }

    // require axis set and stored AIS handle optionally (for visual)
    if (!native->isRevolveAxisSet)
    {
        std::cout << "⚠️ Revolve axis not set." << std::endl;
        return false;
    }

    // Step 1: make face
    BRepBuilderAPI_MakeFace mkFace(wire);
    if (!mkFace.IsDone()) { std::cout << "⚠️ Unable to create face from wire." << std::endl; return false; }
    TopoDS_Face face = mkFace.Face();

    // Step 2: revolve using the stored axis
    BRepPrimAPI_MakeRevol makeRevol(face, native->revolveAxis, angle * (M_PI / 180.0));
    if (!makeRevol.IsDone()) { std::cout << "⚠️ Revolve failed." << std::endl; return false; }

    TopoDS_Shape revolved = makeRevol.Shape();

    // Step 3: display
    Handle(AIS_Shape) aisRevolved = new AIS_Shape(revolved);
    aisRevolved->SetColor(Quantity_NOC_YELLOW);
    aisRevolved->SetDisplayMode(AIS_Shaded);
    context->Display(aisRevolved, Standard_True);

    // Optionally erase the center line or keep it
    if (!native->revolveAxisObj.IsNull()) {
        context->Erase(native->revolveAxisObj, Standard_False);
        native->revolveAxisObj.Nullify();
    }

    std::cout << "✅ Revolve completed successfully." << std::endl;
    return true;
}
```

**Why:** uses `native->revolveAxis` set in `OnMouseDown`. Erases center line after operation.

---

## 5 — `MouseHandler` integration (OnMouseDown, OnMouseUp)

### OnMouseDown — select & display axis (center line)

Replace your previous axis-selection code with this (ensures you use the **clicked** object, not `persistedLines[0]`).

```cpp
void MouseHandler::OnMouseDown(IntPtr viewerHandlePtr, int x, int y, bool multipleselect)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || !native->view) { std::cout << "Invalid native or view\n"; return; }

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;
    if (context.IsNull() || view.IsNull()) return;

    if (native->isRevolveMode && !native->isRevolveAxisSet)
    {
        // Optional: remove old axis
        if (!native->revolveAxisObj.IsNull()) {
            context->Erase(native->revolveAxisObj, Standard_False);
            native->revolveAxisObj.Nullify();
            native->isRevolveAxisSet = false;
        }

        // Make sure a shape is detected at current cursor
        if (!context->HasDetected()) {
            std::cout << "⚠️ No shape detected under cursor." << std::endl;
            return;
        }

        Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
        if (detectedIO.IsNull()) { std::cout << "⚠️ No interactive object." << std::endl; return; }

        Handle(AIS_Shape) aisLine = Handle(AIS_Shape)::DownCast(detectedIO);
        if (aisLine.IsNull()) { std::cout << "⚠️ Detected not AIS_Shape." << std::endl; return; }

        TopoDS_Shape s = aisLine->Shape();
        TopoDS_Edge edge;
        if (s.ShapeType() == TopAbs_EDGE) edge = TopoDS::Edge(s);
        else if (s.ShapeType() == TopAbs_WIRE) { TopExp_Explorer exp(s, TopAbs_EDGE); if (exp.More()) edge = TopoDS::Edge(exp.Current()); }

        if (edge.IsNull()) { std::cout << "⚠️ Clicked shape not an edge." << std::endl; return; }

        // endpoints -> axis
        TopoDS_Vertex V1, V2; TopExp::Vertices(edge, V1, V2);
        gp_Pnt p1 = BRep_Tool::Pnt(V1), p2 = BRep_Tool::Pnt(V2);
        gp_Dir dir(p2.XYZ() - p1.XYZ());
        native->revolveAxis = gp_Ax1(p1, dir);
        native->isRevolveAxisSet = true;

        // display center line and store its handle
        Handle(AIS_Shape) centerLine = ShapeDrawer::DisplayCenterLine(context, edge);
        native->revolveAxisObj = centerLine;

        // Optionally keep reference
        native->persistedLines.push_back(centerLine);
        native->isCenterLineSet = true;

        std::cout << "✅ Revolve axis selected (clicked edge)." << std::endl;
        return;
    }

    // other mouse down behaviors ...
    HandleMouseDownAction(context, view, x, y, multipleselect);
}
```

### OnMouseUp — rectangle selection & call GeometryHelper

In your `OnMouseUp` replace the old selection block with:

```cpp
void MouseHandler::OnMouseUp(IntPtr viewerHandlePtr, int x, int y, int h, int w)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    native->dragEndX = x; native->dragEndY = y;

    // ... other mode handlers ...

    if (native->isDragging && native->dragEndX != 0) {
        bool handled = GeometryHelper::PerformRectangleSelection(native, context, view, h, w, y);
        if (handled) {
            ResetDragState();
            ClearRubberBand();
        }
    } else {
        HandleObjectDetection(context, view, x, y);
    }

    view->Redraw();
}
```

**Why:** ensures `native` pointer passed to helper is the same instance. Helper returns `true` if it processed selection so `MouseHandler` can reset UI state.

---

## 6 — Integration tips & common pitfalls

* ✅ **Forward declare** `NativeViewerHandle` in headers (e.g., `GeometryHelper.h`, `ShapeRevolver.h`). **Include** full `NativeViewerHandle.h` only in `.cpp` files that access members. This prevents circular includes.
* ✅ Always check `context->HasDetected()` before using `context->DetectedInteractive()` — avoids nulls.
* ✅ After revolve, erase or keep the center-line AIS object. We erased it in `ShapeRevolver` above to avoid polluting the scene.
* 🔎 If profile still appears incorrectly placed relative to axis, confirm the profile coordinates are in the same coordinate system as the axis (no un-intended local transforms). For most 2D drawn lines in the same view plane this works fine.
* ⚠️ `ShapeDrawer::BuildWireFromSelection(picked)` must not include the axis line (if the user selected the axis as part of the rectangle). If this happened earlier, consider a version of `BuildWireFromSelection` that accepts an optional `TopoDS_Edge* axisToExclude` to skip edges equal to the axis edge.

---

## 7 — Quick checklist to paste & compile

1. Add fields to `NativeViewerHandle.h` (section 1).
2. Add `ShapeDrawer::DisplayCenterLine` to `ShapeDrawer` (section 2).
3. Add `GeometryHelper.h/.cpp` and include `NativeViewerHandle.h` in `.cpp` (section 3).
4. Add `ShapeRevolver.h/.cpp` (section 4).
5. Replace `MouseHandler::OnMouseDown` and `OnMouseUp` parts (section 5).
6. Build — fix includes (`#include "GeometryHelper.h"`, `#include "ShapeDrawer.h"`, etc.) where needed.

---

## 8 — Example usage & keyboard flow (UX suggestion)

* Press `R` key → `native->isRevolveMode = true` (enter revolve mode).
* Click a line → it becomes the axis (dashed center line shows).
* Drag a rectangle around the profile → on mouse up the profile revolves and solid appears.
* Optionally show a small status text: `“Axis selected — select profile”`.

---

## 9 — Final notes & maintenance suggestions

* If you want to keep the axis after revolve, do not erase `native->revolveAxisObj` in `ShapeRevolver`.
* Consider adding a little preview (low-opacity revolved surface) during mouse-move as enhancement. That requires building `BRepPrimAPI_MakeRevol` with partial angle and showing a preview AIS_Shape (update and remove while moving).
* Consider adding `BuildWireFromSelection(picked, axisToExclude)` to prevent axis being included if user selects it accidentally.

---


---

# 🥔 Revolve 2D Geometry into 3D Using Open CASCADE (still got issue on Line Geometric revolve axis)

This tutorial explains how to implement a **revolve tool** in your OCC-based CAD application, where a user can:

1. Select a 2D wire or edge as a profile.
2. Select a line as the revolve axis.
3. Generate a 3D revolved solid immediately.

We’ll cover **NativeViewerHandle setup**, **ShapeRevolver**, **MouseHandler**, and the step-by-step logic.

---

## 1️⃣ Setup `NativeViewerHandle.h`

We need to store the **state variables** for the revolve operation:

```cpp
// Revolve state variables
bool isRevolveMode = false;                  // Is revolve mode active?
Handle(AIS_Shape) revolvePreviewShape;       // Preview shape while revolving
gp_Ax1 revolveAxis;                          // Axis around which to revolve
bool isRevolveAxisSet = false;               // True if axis has been selected
TopoDS_Wire revolveWire;                     // Wire selected for revolve
double currentRevolveAngle = 360.0;          // Revolve angle in degrees

NativeViewerHandle()
{
    hasFirstMateSelected = false;
    firstMateFace = nullptr;
    isRevolveMode = false;
    currentRevolveAngle = 360.0;
}
```

**Explanation:**

* `isRevolveMode` is activated when the user wants to revolve a profile.
* `revolveAxis` stores the axis defined by the first line selected.
* `revolveWire` stores the 2D profile to be revolved.

---

## 2️⃣ Create `ShapeRevolver.h`

This class handles the **actual revolve operation**.

```cpp
#pragma once
#include <AIS_Shape.hxx>
#include <BRepPrimAPI_MakeRevol.hxx>
#include <BRepBuilderAPI_MakeFace.hxx>
#include <TopoDS_Shape.hxx>
#include <TopoDS_Wire.hxx>
#include <TopoDS_Face.hxx>
#include <gp_Ax1.hxx>
#include <Standard_Type.hxx>
#include <Quantity_Color.hxx>
#include <iostream>

namespace OCCBridge {
    struct NativeViewerHandle;
}

class ShapeRevolver
{
public:
    explicit ShapeRevolver(OCCBridge::NativeViewerHandle* nativeHandle);

    // Revolve the wire stored in native handle
    bool RevolveWireAndDisplayFinal(const Handle(AIS_InteractiveContext)& context, double angleDeg);

    // Revolve a specific wire using a specific axis
    bool RevolveWireAndDisplayFinal(
        const Handle(AIS_InteractiveContext)& context,
        const TopoDS_Wire& wire,
        const gp_Ax1& axis,
        double angle);

private:
    OCCBridge::NativeViewerHandle* native;
};
```

**Explanation:**

* Two overloads: one for default `native->activeWire`, and one for a wire/axis pair.
* `native` pointer gives access to the current state (axis, profile, preview, etc.).

---

## 3️⃣ Implement `ShapeRevolver.cpp`

```cpp
#include "pch.h"
#include "ShapeRevolver.h"
#include "NativeViewerHandle.h"
#include <BRepBuilderAPI_MakeFace.hxx>

using namespace OCCBridge;

ShapeRevolver::ShapeRevolver(NativeViewerHandle* nativeHandle)
    : native(nativeHandle)
{
}

// Revolve using the wire stored in native
bool ShapeRevolver::RevolveWireAndDisplayFinal(const Handle(AIS_InteractiveContext)& context, double angleDeg)
{
    if (native->activeWire.IsNull() || !native->isRevolveAxisSet)
    {
        std::cout << "⚠️ No wire or axis selected for revolve." << std::endl;
        return false;
    }

    double angleRad = angleDeg * M_PI / 180.0;

    // Create a face if wire is closed
    BRepBuilderAPI_MakeFace makeFace(native->activeWire);
    TopoDS_Shape revolvedShape;

    if (makeFace.IsDone())
        revolvedShape = BRepPrimAPI_MakeRevol(makeFace.Face(), native->revolveAxis, angleRad);
    else
        revolvedShape = BRepPrimAPI_MakeRevol(native->activeWire, native->revolveAxis, angleRad);

    // Display the result
    Handle(AIS_Shape) aisSolid = new AIS_Shape(revolvedShape);
    aisSolid->SetColor(Quantity_NOC_ORANGE);
    aisSolid->SetDisplayMode(AIS_Shaded);
    context->Display(aisSolid, Standard_True);

    std::cout << "✅ Revolve finalized. Angle: " << angleDeg << "°" << std::endl;

    // Reset preview and selections
    native->revolvePreviewShape.Nullify();
    native->activeWire.Nullify();
    native->isRevolveAxisSet = false;

    return true;
}

// Revolve a specific wire with a specific axis
bool ShapeRevolver::RevolveWireAndDisplayFinal(
    const Handle(AIS_InteractiveContext)& context,
    const TopoDS_Wire& wire,
    const gp_Ax1& axisFromMouseDown,
    double angle)
{
    if (wire.IsNull())
    {
        std::cout << "⚠️ No wire provided for revolve." << std::endl;
        return false;
    }

    // Step 1: Make a face from wire
    BRepBuilderAPI_MakeFace mkFace(wire);
    if (!mkFace.IsDone())
    {
        std::cout << "⚠️ Unable to create face from wire." << std::endl;
        return false;
    }

    TopoDS_Face face = mkFace.Face();

    // Step 2: Revolve using the selected axis
    BRepPrimAPI_MakeRevol makeRevol(face, axisFromMouseDown, angle * (M_PI / 180.0));
    if (!makeRevol.IsDone())
    {
        std::cout << "⚠️ Revolve operation failed." << std::endl;
        return false;
    }

    TopoDS_Shape revolved = makeRevol.Shape();

    // Step 3: Display revolved shape
    Handle(AIS_Shape) aisRevolved = new AIS_Shape(revolved);
    aisRevolved->SetColor(Quantity_NOC_YELLOW);
    aisRevolved->SetDisplayMode(AIS_Shaded);
    context->Display(aisRevolved, Standard_True);

    std::cout << "✅ Revolve completed successfully around selected axis." << std::endl;
    return true;
}
```

**Explanation:**

* Converts angle to radians.
* Uses `BRepPrimAPI_MakeRevol` to generate the 3D solid.
* Automatically handles closed wires vs open edges.
* Clears preview and resets axis after completion.

---

## 4️⃣ Mouse Interaction Logic (`MouseHandler.cpp`)

### 4.1 `OnMouseDown` – Select Revolve Axis

```cpp
void MouseHandler::OnMouseDown(IntPtr viewerHandlePtr, int x, int y, bool multipleselect)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || !native->view) return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;
    if (context.IsNull() || view.IsNull()) return;

    if (native->isRevolveMode && !native->isRevolveAxisSet)
    {
        // Pick first available line as revolve axis
        TopoDS_Edge edge;
        if (!native->persistedLines.empty())
        {
            Handle(AIS_Shape) aisLine = native->persistedLines[0];
            TopoDS_Shape shape = aisLine->Shape();
            if (shape.ShapeType() == TopAbs_EDGE)
                edge = TopoDS::Edge(shape);
            else if (shape.ShapeType() == TopAbs_WIRE)
            {
                TopExp_Explorer exp(shape, TopAbs_EDGE);
                if (exp.More()) edge = TopoDS::Edge(exp.Current());
            }
        }

        if (!edge.IsNull())
        {
            TopoDS_Vertex V1, V2;
            TopExp::Vertices(edge, V1, V2);
            gp_Pnt p1 = BRep_Tool::Pnt(V1);
            gp_Pnt p2 = BRep_Tool::Pnt(V2);

            native->revolveAxis = gp_Ax1(p1, gp_Dir(p2.XYZ() - p1.XYZ()));
            native->isRevolveAxisSet = true;
            std::cout << "✅ Revolve axis selected." << std::endl;
        }
        else
            std::cout << "⚠️ No line available to select as revolve axis." << std::endl;

        return; // Wait for next click to select profile
    }

    HandleMouseDownAction(context, view, x, y, multipleselect);
}
```

**Explanation:**

* Always picks **first persisted line** as the revolve axis.
* Computes direction from the edge’s vertices.
* Sets `native->revolveAxis` and `isRevolveAxisSet`.

---

### 4.2 `OnMouseUp` – Select Wire/Profile and Revolve

```cpp
void MouseHandler::OnMouseUp(IntPtr viewerHandlePtr, int x, int y, int h, int w)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    native->dragEndX = x;
    native->dragEndY = y;

    // Step 1: Rectangle selection
    int xMin = std::min(native->dragStartX, native->dragEndX);
    int yMin = std::min(native->dragStartY, native->dragEndY);
    int xMax = std::max(native->dragStartX, native->dragEndX);
    int yMax = std::max(native->dragStartY, native->dragEndY);
    context->Select(xMin, yMin, xMax, yMax, view, Standard_False);

    AIS_ListOfInteractive picked;
    for (context->InitSelected(); context->MoreSelected(); context->NextSelected())
        picked.Append(context->SelectedInteractive());

    ShapeDrawer::HighlightSelectedObjects(context, picked);

    // Step 2: Revolve if axis is already set
    if (!picked.IsEmpty() && native->isRevolveMode && native->isRevolveAxisSet)
    {
        TopoDS_Wire revolveWire = ShapeDrawer::BuildWireFromSelection(picked);

        if (revolveWire.IsNull())
        {
            // fallback to first edge
            for (auto& obj : picked)
            {
                Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(obj);
                if (aisShape.IsNull()) continue;
                TopoDS_Shape shape = aisShape->Shape();
                if (shape.IsNull()) continue
```


;
if (shape.ShapeType() == TopAbs_EDGE)
{
revolveWire = BRepBuilderAPI_MakeWire(TopoDS::Edge(shape));
break;
}
}
}

```
    if (revolveWire.IsNull())
    {
        std::cout << "⚠️ No valid wire found for revolve." << std::endl;
        return;
    }

    // Revolve using ShapeRevolver
    ShapeRevolver revolver(native);
    revolver.RevolveWireAndDisplayFinal(context, revolveWire, native->revolveAxis, 360.0);

    // Reset state
    native->revolveWire = revolveWire;
    native->isRevolveMode = false;
    native->isRevolveAxisSet = false;

    std::cout << "🌀 Revolve complete." << std::endl;
}

// Reset drag state
ResetDragState();
ClearRubberBand();
```

}

```

**Explanation:**  
- Selects all objects within drag rectangle.  
- Builds a wire for revolve profile.  
- Calls `ShapeRevolver` to generate the revolved solid.  
- Resets revolve state for next operation.

---

## ✅ Summary

1. **Activate revolve mode** (`isRevolveMode = true`).  
2. **Mouse down** → select first line as revolve axis.  
3. **Mouse up** → select 2D profile (wire or edge).  
4. **Revolve** using `ShapeRevolver::RevolveWireAndDisplayFinal`.  
5. Automatically displays 3D solid and resets mode.  

This tutorial provides a **fully functional revolve workflow**, ready for integration into any OCC-based WPF or WinForms CAD application.  

---

# Original code
# 🥔 Revolve the 2D to 3D  using OCC

1. Setup NativeViewerHandle.h
```cpp
// 🔁 **Revolve state**
bool isRevolveMode = false;                         // Revolve mode active
Handle(AIS_Shape) revolvePreviewShape;              // Preview shape shown during revolve
gp_Ax1 revolveAxis;                                 // Axis around which the shape is revolved
bool isRevolveAxisSet = false;                      // True if axis is selected
TopoDS_Wire revolveWire;                            // Wire being revolved
double currentRevolveAngle = 360.0;                 // Revolve angle in degrees


NativeViewerHandle()
{
    hasFirstMateSelected = false;
    firstMateFace = nullptr;
    isRevolveMode = false;
    currentRevolveAngle = 360.0;
}
```

2. Setup ShapeRevolver.h
```cpp
#pragma once
#include <AIS_Shape.hxx>
#include <BRepPrimAPI_MakeRevol.hxx>
#include <BRepBuilderAPI_MakeFace.hxx>
#include <TopoDS_Shape.hxx>
#include <TopoDS_Wire.hxx>
#include <TopoDS_Face.hxx>
#include <gp_Ax1.hxx>
#include <Standard_Type.hxx>
#include <Quantity_Color.hxx>
#include <iostream>

namespace OCCBridge {
    struct NativeViewerHandle;
}

class ShapeRevolver
{
public:
    explicit ShapeRevolver(OCCBridge::NativeViewerHandle* nativeHandle);

    // Revolve the selected wire or face around the axis
    bool RevolveWireAndDisplayFinal(const Handle(AIS_InteractiveContext)& context, double angleDeg);
    bool RevolveWireAndDisplayFinal(
        const Handle(AIS_InteractiveContext)& context,
        const TopoDS_Wire& wire,
        const gp_Ax1& axis,
        double angle);

private:
    OCCBridge::NativeViewerHandle* native;
};

```

3. Setup ShapeRevolver.cpp
```cpp
#include "pch.h"
#include "ShapeRevolver.h"
#include "NativeViewerHandle.h"
#include <BRepBuilderAPI_MakeFace.hxx>

using namespace OCCBridge;

ShapeRevolver::ShapeRevolver(NativeViewerHandle* nativeHandle)
    : native(nativeHandle)
{
}

bool ShapeRevolver::RevolveWireAndDisplayFinal(const Handle(AIS_InteractiveContext)& context, double angleDeg)
{
    if (native->activeWire.IsNull() || !native->isRevolveAxisSet)
    {
        std::cout << "⚠️ No wire or axis selected for revolve." << std::endl;
        return false;
    }

    // Convert angle to radians
    double angleRad = angleDeg * M_PI / 180.0;

    // Prepare the shape: try to make a face if the wire is closed
    BRepBuilderAPI_MakeFace makeFace(native->activeWire);
    TopoDS_Shape solid;

    if (makeFace.IsDone())
        solid = BRepPrimAPI_MakeRevol(makeFace.Face(), native->revolveAxis, angleRad);
    else
        solid = BRepPrimAPI_MakeRevol(native->activeWire, native->revolveAxis, angleRad);

    // Display the solid
    Handle(AIS_Shape) aisSolid = new AIS_Shape(solid);
    aisSolid->SetColor(Quantity_NOC_ORANGE);
    aisSolid->SetDisplayMode(AIS_Shaded);
    context->Display(aisSolid, Standard_True);

    std::cout << "✅ Revolve finalized. Angle: " << angleDeg << "°" << std::endl;

    // Clear preview and selections
    native->revolvePreviewShape.Nullify();
    native->activeWire.Nullify();
    native->isRevolveAxisSet = false;

    return true;
}

bool ShapeRevolver::RevolveWireAndDisplayFinal(
    const Handle(AIS_InteractiveContext)& context,
    const TopoDS_Wire& wire,
    const gp_Ax1& axisFromMouseDown,
    double angle)
{
    if (wire.IsNull())
    {
        std::cout << "⚠️ No wire provided for revolve." << std::endl;
        return false;
    }

    // --------------------------------------------------
    // Step 1: Build face from wire
    // --------------------------------------------------
    BRepBuilderAPI_MakeFace mkFace(wire);
    if (!mkFace.IsDone())
    {
        std::cout << "⚠️ Unable to create face from wire for revolve." << std::endl;
        return false;
    }
    TopoDS_Face face = mkFace.Face();

    // --------------------------------------------------
    // Step 2: Move face relative to axis origin if needed
    // --------------------------------------------------
    gp_Trsf trsf;
    // Translate profile to place axis origin at desired point (optional if wire not aligned)
    // trsf.SetTranslation(gp_Pnt(0,0,0), axisFromMouseDown.Location());
    // Apply transformation if necessary
    // BRepBuilderAPI_Transform transform(face, trsf);
    // TopoDS_Shape transformedFace = transform.Shape();

    // --------------------------------------------------
    // Step 3: Revolve using the axis passed from mouse down
    // --------------------------------------------------
    BRepPrimAPI_MakeRevol makeRevol(face, axisFromMouseDown, angle * (M_PI / 180.0));
    if (!makeRevol.IsDone())
    {
        std::cout << "⚠️ Revolve operation failed." << std::endl;
        return false;
    }

    TopoDS_Shape revolved = makeRevol.Shape();

    // --------------------------------------------------
    // Step 4: Display revolved shape
    // --------------------------------------------------
    Handle(AIS_Shape) aisRevolved = new AIS_Shape(revolved);
    aisRevolved->SetColor(Quantity_NOC_YELLOW);
    aisRevolved->SetDisplayMode(AIS_Shaded);
    context->Display(aisRevolved, Standard_True);

    std::cout << "✅ Revolve completed successfully around the first selected line axis." << std::endl;
    return true;
}




```

4. Setup MouseHandler.cpp
4.1 OnMouseDown to select and set the revolve axis
```cpp
void MouseHandler::OnMouseDown(IntPtr viewerHandlePtr, int x, int y, bool multipleselect)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || !native->view) {
        std::cout << "Invalid NativeViewerHandle or view!" << std::endl;
        return;
    }

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    if (context.IsNull() || view.IsNull()) {
        std::cout << "AIS_InteractiveContext or V3d_View is null!" << std::endl;
        return;
    }

    // 🔁 Revolve selection workflow
    if (native->isRevolveMode)
    {
        // ===============================
        // Step 1: Select revolve axis
        // ===============================
        if (!native->isRevolveAxisSet)
        {
            // Step 1: Just pick the first available line (edge) as the revolve axis
            TopoDS_Edge edge;

            if (!native->persistedLines.empty())
            {
                // Take the first line from persisted 2D shapes
                Handle(AIS_Shape) aisLine = native->persistedLines[0];
                TopoDS_Shape shape = aisLine->Shape();

                // Make sure it is an edge
                if (shape.ShapeType() == TopAbs_EDGE)
                    edge = TopoDS::Edge(shape);
                else if (shape.ShapeType() == TopAbs_WIRE)
                {
                    // Take the first edge from the wire
                    TopExp_Explorer exp(shape, TopAbs_EDGE);
                    if (exp.More())
                        edge = TopoDS::Edge(exp.Current());
                }
            }

            if (!edge.IsNull())
            {
                // Extract the two vertices of the edge
                TopoDS_Vertex V1, V2;
                TopExp::Vertices(edge, V1, V2);

                gp_Pnt p1 = BRep_Tool::Pnt(V1);
                gp_Pnt p2 = BRep_Tool::Pnt(V2);

                // Create direction from p1 -> p2
                gp_Dir dir(p2.XYZ() - p1.XYZ());

                // Initialize the revolve axis
                native->revolveAxis = gp_Ax1(p1, dir);
                native->isRevolveAxisSet = true;

                std::cout << "✅ Revolve axis selected." << std::endl;
            }
            else
            {
                std::cout << "⚠️ No line available to select as revolve axis." << std::endl;
            }

            // Wait for next click to select the wire/profile
            return;
        }
    }


    HandleMouseDownAction(context, view, x, y, multipleselect);
}
```
4.2 OnMouseUp to select to drag and select the geometric for the revolve shape
```cpp
void MouseHandler::OnMouseUp(IntPtr viewerHandlePtr, int x, int y, int h, int w)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    native->dragEndX = x;
    native->dragEndY = y;

    if (native->isLineMode) {
        HandleLineMode(context, view, viewerHandlePtr, h, w, x, y);
        view->Redraw();
        return;
    }

    if (native->isCircleMode) {
        HandleCircleMode(context, view, viewerHandlePtr, h, w);
        view->Redraw();
        return;
    }

    if (native->isTrimMode) {
        HandleTrimMode(context);
        view->Redraw();
        return;
    }

    if (native->isRadiusMode) {
        HandleRadiusMode(context);
        view->Redraw();
        return;
    }

    if (native->isExtrudingActive) {
        HandleExtrudingMode(context, view);
        return;
    }
    /*if (native->isRevolveMode) {
        HandleRevolveMode(context, view);
        return;
    }*/

    if (native->isBooleanUnionMode || native->isBooleanCutMode || native->isBooleanIntersectMode) {
        HandleBooleanMode(context, view, x, y);
        view->Redraw();
        return;
    }

    if (native->isMoveMode && native->isMoving) {
        native->isMoving = false;
        native->movingObject.Nullify();
        view->Redraw();
        return;
    }

    if (native->isRotateMode && native->isRotating) {
        native->isRotating = false;
        native->rotatingObject.Nullify();
        view->Redraw();
        return;
    }

    // Default behavior
    if (native->isDragging && native->dragEndX != 0) {
        PerformRectangleSelection(context, view, h, w, y);
    }
    else {
        HandleObjectDetection(context, view, x, y);
    }

    view->Redraw();
}
```
```cpp
void MouseHandler::PerformRectangleSelection(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int h, int w, int y)
{
    int xMin = std::min(native->dragStartX, native->dragEndX);
    int yMin = std::min(native->dragStartY, native->dragEndY);
    int xMax = std::max(native->dragStartX, native->dragEndX);
    int yMax = std::max(native->dragStartY, native->dragEndY);

    // Perform selection
    context->Select(xMin, yMin, xMax, yMax, view, Standard_False);

    bool isAnyObjectSelected = false;  // Flag to track if any object was selected
    AIS_ListOfInteractive picked;
    for (context->InitSelected(); context->MoreSelected(); context->NextSelected()) {
        Handle(AIS_InteractiveObject) obj = context->SelectedInteractive();
        if (!obj.IsNull()) {
            picked.Append(obj);
            isAnyObjectSelected = true;  // Set flag if an object is selected
        }
    }

    // 🟨 Highlight selected objects visually, but only if there are selected objects
    ShapeDrawer::HighlightSelectedObjects(context, picked);

    if (isAnyObjectSelected && native->isExtrudeMode) {
        for (auto& obj : picked) {
            // Check if the object is of type AIS_Shape
            Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(obj);
            if (!aisShape.IsNull()) {
                TopoDS_Shape shape = aisShape->Shape();
                if (!shape.IsNull()) {
                    if (shape.ShapeType() == TopAbs_EDGE) {
                        // 🧱 Process the edge and extrude using helper
                        TopoDS_Edge detectedEdge = TopoDS::Edge(shape);
                        if (detectedEdge.IsNull()) {
                            std::cout << "Edge is invalid!" << std::endl;
                            return;
                        }
                        TopoDS_Wire wire = ShapeDrawer::BuildWireFromSelection(picked);
                        if (wire.IsNull())
                        {
                            // Wire is invalid so use  detectedEdge for extrusion
                            wire = BRepBuilderAPI_MakeWire(detectedEdge);
                        }

                        native->activeWire = wire;
                        native->isExtrudingActive = true;
                        native->currentExtrudeHeight = 0.0;
                        native->lastMouseY = y;

                        // Compute centroid as base
                        Bnd_Box bbox;
                        BRepBndLib::Add(native->activeWire, bbox);

                        Standard_Real xmin, ymin, zmin, xmax, ymax, zmax;
                        bbox.Get(xmin, ymin, zmin, xmax, ymax, zmax);

                        gp_Pnt pMin(xmin, ymin, zmin);
                        gp_Pnt pMax(xmax, ymax, zmax);

                        gp_Pnt centroid((xmin + xmax) / 2.0,
                            (ymin + ymax) / 2.0,
                            (zmin + zmax) / 2.0);

                        native->extrudeBasePoint = centroid;
                        /*std::cout << "Extrusion base point: "
                            << centroid.X() << ", "
                            << centroid.Y() << ", "
                            << centroid.Z() << std::endl;*/


                            //std::cout << "🟩 Extrude mode started. Move mouse up/down to set height.\n";
                    }
                    else if (shape.ShapeType() == TopAbs_WIRE)
                    {
                        // 🧱 Process the wire and extrude using helper
                        TopoDS_Wire detectedWire = TopoDS::Wire(shape);
                        ShapeExtruder::ExtrudeWireAndDisplay(context, detectedWire);
                    }
                    else
                    {
                        std::cout << "Detected shape is not a closed wire!" << std::endl;
                    }
                }
            }
        }
    }

    if (isAnyObjectSelected && native->isRevolveMode && native->isRevolveAxisSet)
    {
        // Step 1: Build single closed wire from selection
        TopoDS_Wire revolveWire = ShapeDrawer::BuildWireFromSelection(picked);

        // Fallback: if wire still null, try single edge
        if (revolveWire.IsNull())
        {
            for (auto& obj : picked)
            {
                Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(obj);
                if (aisShape.IsNull()) continue;
                TopoDS_Shape shape = aisShape->Shape();
                if (shape.IsNull()) continue;

                if (shape.ShapeType() == TopAbs_EDGE)
                {
                    revolveWire = BRepBuilderAPI_MakeWire(TopoDS::Edge(shape));
                    break;
                }
            }
        }

        if (revolveWire.IsNull())
        {
            std::cout << "⚠️ No valid wire found for revolve." << std::endl;
            return;
        }

        // Step 2: Make face from closed wire
        BRepBuilderAPI_MakeFace mkFace(revolveWire);
        if (!mkFace.IsDone())
        {
            std::cout << "⚠️ Unable to make face from wire for revolve." << std::endl;
            return;
        }

        TopoDS_Face face = mkFace.Face();

        // Step 3: Revolve using first selected line as axis
        ShapeRevolver revolver(native);
        revolver.RevolveWireAndDisplayFinal(context, revolveWire, native->revolveAxis, 360.0);

        // Step 4: Reset state
        native->revolveWire = revolveWire;
        native->isRevolveMode = false;
        native->isRevolveAxisSet = false;

        std::cout << "🌀 Revolve complete around first mouse-selected line." << std::endl;
    }


    // Reset drag state and clear rubber band after selection
    ResetDragState();
    ClearRubberBand();
}
```

