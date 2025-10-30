cover two safe patterns (static helper function & helper instance that stores a non-owning pointer), the correct header/include organization (forward declaration vs full include), example code for each step, and important ownership & lifetime checks so you won't accidentally create or copy `native`.

# Goal

* Move `PerformRectangleSelection(...)` into `GeometryHelper`.
* Make sure `GeometryHelper` uses the existing `NativeViewerHandle* native` from `MouseHandler` (no new/native copy).
* Keep responsibilities clear: UI state (rubber band, drag state) stays in `MouseHandler`; geometry logic in `GeometryHelper`.

---

# Key rules to follow

1. **Do not create a new `NativeViewerHandle` inside the helper.** Always accept a `NativeViewerHandle*` parameter (or store a pointer passed from caller) and treat it as *non-owning*.
2. **Header design:** forward-declare `NativeViewerHandle` in `GeometryHelper.h`; include `NativeViewerHandle.h` only in `GeometryHelper.cpp`. This prevents circular includes.
3. **Null and lifetime checks:** the helper must check `native != nullptr` before using.
4. **Responsibility separation:** the helper returns boolean to tell `MouseHandler` whether it handled selection — `MouseHandler` will reset drag/rubberband etc.

---

# Pattern A — Static helper function (recommended simplest)

Use a static function that receives `NativeViewerHandle*` and `context/view`.

### GeometryHelper.h

```cpp
#pragma once

#include <AIS_InteractiveContext.hxx>
#include <V3d_View.hxx>

namespace OCCBridge {
    struct NativeViewerHandle; // forward declare – do not include native header here

    class GeometryHelper
    {
    public:
        // Performs the rectangle-selection + extrude/revolve handling.
        // Returns true if selection was processed (so caller should ResetDragState()/ClearRubberBand()).
        static bool PerformRectangleSelection(
            NativeViewerHandle* native,
            const Handle(AIS_InteractiveContext)& context,
            const Handle(V3d_View)& view,
            int h,
            int w,
            int mouseY);
    };
}
```

### GeometryHelper.cpp

```cpp
#include "pch.h"
#include "GeometryHelper.h"
#include "NativeViewerHandle.h"   // <- full definition required here
#include "ShapeDrawer.h"
#include "ShapeExtruder.h"
#include "ShapeRevolver.h"

using namespace OCCBridge;

// ... (implement PerformRectangleSelection exactly as refactored earlier) ...
// Ensure you check native != nullptr at top, and sleep/return false if null.
```

### Call site in MouseHandler::OnMouseUp

Replace the old inlined code with:

```cpp
if (native->isDragging && native->dragEndX != 0) {
    bool handled = GeometryHelper::PerformRectangleSelection(native, context, view, h, w, y);
    if (handled) {
        // only MouseHandler should reset UI state (rubber band, drag flags)
        ResetDragState();
        ClearRubberBand();
    }
}
else {
    HandleObjectDetection(context, view, x, y);
}
```

**Why this is good:** Easy to integrate, no lifetime management complexity, no helper instance needed.

---

# Pattern B — Helper instance that stores the `NativeViewerHandle*` (non-owning)

If you'd rather keep a helper object, store a pointer/reference passed in from `MouseHandler` — *do not allocate a new NativeViewerHandle inside helper*.

### GeometryHelper.h

```cpp
#pragma once

#include <AIS_InteractiveContext.hxx>
#include <V3d_View.hxx>

namespace OCCBridge {
    struct NativeViewerHandle;

    class GeometryHelper
    {
    public:
        explicit GeometryHelper(NativeViewerHandle* native) : m_native(native) {}

        // non-copying: we only store a non-owning pointer
        bool PerformRectangleSelection(const Handle(AIS_InteractiveContext)& context,
                                       const Handle(V3d_View)& view,
                                       int h, int w, int mouseY);

    private:
        NativeViewerHandle* m_native; // non-owning pointer — do NOT delete
    };
}
```

### GeometryHelper.cpp

```cpp
#include "pch.h"
#include "GeometryHelper.h"
#include "NativeViewerHandle.h"
#include "ShapeDrawer.h"
#include "ShapeExtruder.h"
#include "ShapeRevolver.h"

using namespace OCCBridge;

bool GeometryHelper::PerformRectangleSelection(const Handle(AIS_InteractiveContext)& context,
                                               const Handle(V3d_View)& view,
                                               int h, int w, int mouseY)
{
    if (m_native == nullptr || context.IsNull() || view.IsNull())
        return false;

    // perform selection logic identical to earlier code, using m_native instead of native.
    // return true if handled.
}
```

### MouseHandler usage

Create the helper once (e.g., as member) or temporary:

```cpp
// As a member in MouseHandler.h:
// std::unique_ptr<GeometryHelper> geomHelper;

// In constructor or init:
geomHelper = std::make_unique<GeometryHelper>(this->native); // pass pointer (do not create new NativeViewerHandle)

// Use in OnMouseUp:
if (native->isDragging && native->dragEndX != 0) {
    bool handled = geomHelper->PerformRectangleSelection(context, view, h, w, y);
    if (handled) {
        ResetDragState();
        ClearRubberBand();
    }
}
```

**Important:** If `MouseHandler` holds `geomHelper`, and `geomHelper` stores `m_native = native`, they are both in the same object graph and `geomHelper` must not outlive `native`. Usually safe if `MouseHandler` owns both and `native` pointer is valid for the lifetime.

---

# Why forward declaration in header / full include in cpp?

* Header: avoids pulling `NativeViewerHandle.h` into every file that includes `GeometryHelper.h` and prevents circular includes between `MouseHandler.h` and `NativeViewerHandle.h`.
* CPP: you must include `NativeViewerHandle.h` because the implementation accesses members (e.g. `native->dragStartX`). If you forget this, the compiler complains "pointer to incomplete type".

---

# Ownership & lifetime checklist (don’t skip)

* `NativeViewerHandle` is **owned** by your viewer (or wherever you created it). You must not `delete` it in the helper.
* Helper must treat `NativeViewerHandle*` as **non-owning**: no `new`/`delete`.
* Always check `if (native == nullptr)` before dereferencing.
* If you keep an instance of `GeometryHelper` that stores `NativeViewerHandle* m_native`, ensure the `NativeViewerHandle` outlives the helper. Usually both created in the same owner (viewer) is safe.

---

# Example full minimal integration (static approach)

**MouseHandler::OnMouseUp** (snippet)

```cpp
if (native->isDragging && native->dragEndX != 0) {
    bool handled = GeometryHelper::PerformRectangleSelection(native, context, view, h, w, y);
    if (handled) {
        ResetDragState();
        ClearRubberBand();
    }
}
```

**GeometryHelper.h** — already above.

**GeometryHelper.cpp** — ensure `#include "NativeViewerHandle.h"` present and implement function using `native->...`.

---

# Extra tips and optional improvements

* Add an overloaded `BuildWireFromSelection(picked, const TopoDS_Edge* axisToExclude = nullptr)` so revolve automatically excludes the axis, avoiding profile contamination.
* Add unit tests or temporary console prints verifying `native` pointer address is the same before/after helper calls: `std::cout << native << std::endl;` — helpful during integration.
* If you later want to run helper logic from other threads, you must ensure thread-safety (OCC viewer/context are not thread-safe by default).

---

# Final concise checklist for you to follow when implementing

1. Add `GeometryHelper.h` (with forward decl) to project.
2. Add `GeometryHelper.cpp` and **include** `NativeViewerHandle.h` there.
3. Replace the large `PerformRectangleSelection` implementation in `MouseHandler` with:

   ```cpp
   bool handled = GeometryHelper::PerformRectangleSelection(native, context, view, h, w, y);
   if (handled) { ResetDragState(); ClearRubberBand(); }
   ```
4. Build. If compiler complains about incomplete type, confirm `NativeViewerHandle.h` is included in `GeometryHelper.cpp` and that `NativeViewerHandle` is in the `OCCBridge` namespace.
5. Test revolve/extrude flows; double-check `native` pointer is the same address (print it) to confirm you are using the same instance.

---

# Actual working example `PerformRectangleSelection(...)`
## GeometryHelper.h
```cpp
#pragma once
#include <gp_Pnt.hxx>
#include <gp_Vec.hxx>
#include <gp_Trsf.hxx>
#include <TopoDS_Face.hxx>
#include <TopoDS_Shape.hxx>
#include <AIS_InteractiveContext.hxx>
#include <V3d_View.hxx>
#include <AIS_ListOfInteractive.hxx>
#include <TopoDS_Wire.hxx>

namespace OCCBridge {
    struct NativeViewerHandle;
    class GeometryHelper
    {
    public:
        // ✅ Compute normal vector of a face in world coordinates
        static gp_Vec ComputeNormal(const TopoDS_Face& face);

        // ✅ Compute transformation to align two faces (p1+n1 -> p2+n2)
        static gp_Trsf ComputeFaceToFaceMate(const gp_Pnt& p1, const gp_Vec& n1,
            const gp_Pnt& p2, const gp_Vec& n2);

        // ✅ Apply a transformation to a shape
        static void ApplyTransformationToShape(TopoDS_Shape& shape, const gp_Trsf& transform);
        static bool PerformRectangleSelection(
            NativeViewerHandle* native,
            const Handle(AIS_InteractiveContext)& context,
            const Handle(V3d_View)& view,
            int h,
            int w,
            int mouseY);
    };
}
```

## GeometryHelper.cpp
```cpp
#include "pch.h"
#include "GeometryHelper.h"
#include "NativeViewerHandle.h"
#include <BRepAdaptor_Surface.hxx>
#include <BRepBuilderAPI_Transform.hxx>
#include <GeomLProp_SLProps.hxx>
#include <iostream>
#include <cmath>
#include "ShapeDrawer.h"
#include "ShapeExtruder.h"
#include "ShapeRevolver.h"
#include <BRepBuilderAPI_MakeWire.hxx>
#include <BRepBuilderAPI_MakeFace.hxx>
#include <BRepBndLib.hxx>
#include <Bnd_Box.hxx>
#include <AIS_Shape.hxx>
#include <AIS_InteractiveObject.hxx>

using namespace OCCBridge;

// 🔹 Helper to clamp values safely
inline double ClampValue(double val, double minVal, double maxVal)
{
    return (val < minVal) ? minVal : (val > maxVal) ? maxVal : val;
}

// ✅ Compute normal vector of a face (world coordinates)
gp_Vec GeometryHelper::ComputeNormal(const TopoDS_Face& face)
{
    BRepAdaptor_Surface surface(face, Standard_True);

    Standard_Real uMid = (surface.FirstUParameter() + surface.LastUParameter()) / 2.0;
    Standard_Real vMid = (surface.FirstVParameter() + surface.LastVParameter()) / 2.0;

    GeomLProp_SLProps props(surface.Surface().Surface(), uMid, vMid, 1, 1e-6);
    if (!props.IsNormalDefined())
    {
        std::cerr << "⚠️ Normal not defined for this face!" << std::endl;
        return gp_Vec(0, 0, 1);
    }

    gp_Dir normal = props.Normal();
    if (face.Orientation() == TopAbs_REVERSED)
        normal.Reverse();

    return gp_Vec(normal);
}

// ✅ Compute transformation to align two faces
gp_Trsf GeometryHelper::ComputeFaceToFaceMate(const gp_Pnt& p1, const gp_Vec& n1,
    const gp_Pnt& p2, const gp_Vec& n2)
{
    gp_Vec normal1 = n1.Normalized();
    gp_Vec normal2 = n2.Normalized();
    gp_Vec target = -normal2;

    gp_Vec axis = normal1.Crossed(target);
    double dot = normal1.Dot(target);

    gp_Trsf rotation;

    if (axis.Magnitude() < 1e-9)
    {
        // Parallel or anti-parallel
        if (dot < 0.9999)
        {
            gp_Vec ref(1, 0, 0);
            if (Abs(normal1.X()) > 0.9)
                ref = gp_Vec(0, 1, 0);

            axis = normal1.Crossed(ref);
            axis.Normalize();

            gp_Ax1 ax(p1, gp_Dir(axis));
            rotation.SetRotation(ax, M_PI);
        }
        else
        {
            rotation.SetRotation(gp_Ax1(p1, gp::DZ()), 0.0);
        }
    }
    else
    {
        axis.Normalize();
        double angle = acos(ClampValue(dot, -1.0, 1.0));
        gp_Ax1 ax(p1, gp_Dir(axis));
        rotation.SetRotation(ax, angle);
    }

    gp_Pnt p1_rotated = p1.Transformed(rotation);
    gp_Vec translationVec(p1_rotated, p2);

    gp_Trsf translation;
    translation.SetTranslation(translationVec);

    return translation.Multiplied(rotation);
}

// ✅ Apply transformation to shape
void GeometryHelper::ApplyTransformationToShape(TopoDS_Shape& shape, const gp_Trsf& transform)
{
    BRepBuilderAPI_Transform transformer(shape, transform, Standard_True);
    if (!transformer.IsDone())
    {
        std::cerr << "❌ Transformation failed!" << std::endl;
        return;
    }
    shape = transformer.Shape();
}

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

    // compute rectangle coords
    int xMin = std::min(native->dragStartX, native->dragEndX);
    int yMin = std::min(native->dragStartY, native->dragEndY);
    int xMax = std::max(native->dragStartX, native->dragEndX);
    int yMax = std::max(native->dragStartY, native->dragEndY);

    // Perform selection with AIS
    context->Select(xMin, yMin, xMax, yMax, view, Standard_False);

    // Collect selected AIS objects
    bool isAnyObjectSelected = false;
    AIS_ListOfInteractive picked;
    for (context->InitSelected(); context->MoreSelected(); context->NextSelected())
    {
        Handle(AIS_InteractiveObject) obj = context->SelectedInteractive();
        if (!obj.IsNull())
        {
            picked.Append(obj);
            isAnyObjectSelected = true;
        }
    }

    // Highlight selected objects (existing helper)
    ShapeDrawer::HighlightSelectedObjects(context, picked);

    // --- Extrude handling (same logic as original) ---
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
                if (detectedEdge.IsNull())
                {
                    std::cout << "Edge is invalid!" << std::endl;
                    return true; // processed selection (caller will reset)
                }

                TopoDS_Wire wire = ShapeDrawer::BuildWireFromSelection(picked);
                if (wire.IsNull())
                {
                    wire = BRepBuilderAPI_MakeWire(detectedEdge);
                }

                native->activeWire = wire;
                native->isExtrudingActive = true;
                native->currentExtrudeHeight = 0.0;
                native->lastMouseY = mouseY;

                // Compute centroid as base
                Bnd_Box bbox;
                BRepBndLib::Add(native->activeWire, bbox);
                Standard_Real xmin, ymin, zmin, xmax, ymax, zmax;
                bbox.Get(xmin, ymin, zmin, xmax, ymax, zmax);

                gp_Pnt centroid((xmin + xmax) / 2.0,
                    (ymin + ymax) / 2.0,
                    (zmin + zmax) / 2.0);

                native->extrudeBasePoint = centroid;

                // only handle first edge-case like original (others ignored)
                break;
            }
            else if (shape.ShapeType() == TopAbs_WIRE)
            {
                TopoDS_Wire detectedWire = TopoDS::Wire(shape);
                ShapeExtruder::ExtrudeWireAndDisplay(context, detectedWire);
                break;
            }
            else
            {
                std::cout << "Detected shape is not a closed wire!" << std::endl;
            }
        }

        return true; // selection handled -> caller should ResetDragState() and ClearRubberBand()
    }

    // --- Revolve handling (use native->isRevolveMode & axis) ---
    if (isAnyObjectSelected && native->isRevolveMode && native->isRevolveAxisSet)
    {
        // Build profile wire from selection (same intent as original code)
        TopoDS_Wire revolveWire = ShapeDrawer::BuildWireFromSelection(picked);

        // fallback: single edge -> make wire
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

        if (revolveWire.IsNull())
        {
            std::cout << "⚠️ No valid wire found for revolve." << std::endl;
            return true;
        }

        // Ensure face can be made from the wire before revolve
        BRepBuilderAPI_MakeFace mkFace(revolveWire);
        if (!mkFace.IsDone())
        {
            std::cout << "⚠️ Unable to make face from wire for revolve." << std::endl;
            return true;
        }

        // Perform revolve using the axis stored in native (first selected line)
        ShapeRevolver revolver(native);
        revolver.RevolveWireAndDisplayFinal(context, revolveWire, native->revolveAxis, 360.0);

        // Store and reset revolve state as original code did
        native->revolveWire = revolveWire;
        native->isRevolveMode = false;
        native->isRevolveAxisSet = false;

        std::cout << "🌀 Revolve complete around first mouse-selected line." << std::endl;

        return true; // processed selection
    }

    // nothing to do
    return false;
}


```

## Usage
```cpp
if (native->isDragging && native->dragEndX != 0) {
    GeometryHelper::PerformRectangleSelection(native, context, view, h, w, y);
}
```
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
        GeometryHelper::PerformRectangleSelection(native, context, view, h, w, y);
    }
    else {
        HandleObjectDetection(context, view, x, y);
    }

    ResetDragState();
    ClearRubberBand();
    view->Redraw();
}
```