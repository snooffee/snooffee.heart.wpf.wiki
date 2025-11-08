**🔵 show semi-transparent shaded highlight on face hover, persist highlight on first mate click, remove on second click, and avoid crashes when non-shape AIS objects are under cursor.



## Prerequisites ✅

* Open CASCADE Technology (OCCT) library (tested with OCCT 7.x; older versions may require minor adjustments).
* C++ project (native / C++/CLI OCCBridge as you have).
* Your existing viewer + AIS_InteractiveContext + V3d_View session.
* Familiarity with TopoDS, AIS, and Handles.

---

## What this tutorial covers 🎯

1. Add storage to `NativeViewerHandle` for highlights.
2. Create a safe `CreateHighlightedFace()` helper that always sets a `Prs3d_Drawer` + `ShadingAspect`.
3. Implement `UpdateHoverDetection()` (safe: checks for non-shape AIS objects, uses `Erase` for temporary overlays).
4. Implement `HandleMateModeMouseDown()` to set/remove persistent highlight when selecting faces for mate.
5. Notes & gotchas (Erase vs Remove, safety checks, activation mode, MoveTo usage).

---

## 1) `NativeViewerHandle.h` — add members 🧭

```cpp
// NativeViewerHandle.h (fragment)
#pragma once
#include <AIS_Shape.hxx>

namespace OCCBridge {
    public ref class NativeViewerHandle
    {
    public:
        // ... your existing fields ...

        // Persistent highlight when user clicks (mate selection)
        Handle(AIS_Shape) highlightedFace;

        // Temporary hover highlight (follows mouse)
        Handle(AIS_Shape) hoverHighlightedFace;

        // For mate logic
        bool hasFirstMateSelected = false;
        Handle(AIS_Shape) firstMateShape;
        TopoDS_Face* firstMateFace = nullptr;

        // Flags
        bool isMateAlignmentMode = false;
        bool isLineMode = false;
    };
}
```

> 💡 Use `hoverHighlightedFace` for the translucent preview while the mouse moves. Use `highlightedFace` for the persistent selection when the user clicks the first mate face.

---

## 2) `GeometryHelper.cpp` (safe CreateHighlightedFace) 🎨

Use a full Drawer + ShadingAspect so older OCCT builds don’t give you null handles.

```cpp
// GeometryHelper.cpp (or GeometryHalper.cpp as you used)
#include <AIS_Shape.hxx>
#include <Prs3d_Drawer.hxx>
#include <Prs3d_ShadingAspect.hxx>
#include <Quantity_Color.hxx>
#include <TopoDS_Face.hxx>

using namespace std;

Handle(AIS_Shape) CreateHighlightedFace(const TopoDS_Face& face)
{
    // Safety check
    if (face.IsNull())
        return Handle(AIS_Shape)();

    // Create AIS_Shape overlay from the face
    Handle(AIS_Shape) aisFace = new AIS_Shape(face);

    // ALWAYS create a drawer to avoid nullptr attribute handles on some OCCT versions
    Handle(Prs3d_Drawer) drawer = new Prs3d_Drawer();

    // Create and set shading aspect (this controls the visible face color in shaded mode)
    Handle(Prs3d_ShadingAspect) shading = new Prs3d_ShadingAspect();
    shading->SetColor(Quantity_Color(Quantity_NOC_RED));   // change color here
    shading->SetTransparency(0.30);                        // 0.0..1.0

    drawer->SetShadingAspect(shading);

    // Select display mode
    drawer->SetDisplayMode(AIS_Shaded);

    // Assign the drawer to AIS object
    aisFace->SetAttributes(drawer);

    return aisFace;
}
```

> ✅ Why this is safe: `drawer->SetShadingAspect(...)` ensures the shading aspect object exists and the color/transparency affect shaded rendering. Direct `aisFace->SetColor()` often does not tint shaded surfaces.

---

## 3) `MouseHelper.cpp` — click (mate) handling 🖱️

Full function for click-to-select/persist highlight and mate logic. I included the safe shape-detection fallbacks.

```cpp
// MouseHelper.cpp (fragment)
#include <AIS_InteractiveContext.hxx>
#include <V3d_View.hxx>
#include <SelectMgr_EntityOwner.hxx>
#include <AIS_Shape.hxx>
#include <BRepBuilderAPI_Transform.hxx>

using namespace OCCBridge;

void HandleMateModeMouseDown(NativeViewerHandle* native,
                             Handle(AIS_InteractiveContext) context,
                             Handle(V3d_View) view,
                             int x, int y)
{
    // Activate face detection
    context->Deactivate();
    context->Activate(TopAbs_FACE);
    context->MoveTo(x, y, view, Standard_True);

    if (!context->HasDetected())
    {
        std::cout << "⚠️ No object detected under cursor!" << std::endl;
        return;
    }

    // The detected interactive (could be AIS_Shape, AIS_Point, AIS_TextLabel, etc.)
    Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
    if (detectedIO.IsNull())
    {
        std::cout << "⚠️ Detected object handle is null!" << std::endl;
        return;
    }

    // SAFE: Only call DetectedShape if the selectable is an AIS_Shape
    TopoDS_Shape subShape;
    Handle(SelectMgr_EntityOwner) owner = context->DetectedOwner();
    if (!owner.IsNull())
    {
        Handle(AIS_Shape) shp = Handle(AIS_Shape)::DownCast(owner->Selectable());
        if (!shp.IsNull())
        {
            subShape = context->DetectedShape(); // safe
        }
    }

    if (subShape.IsNull() || subShape.ShapeType() != TopAbs_FACE)
    {
        std::cout << "⚠️ No face detected (maybe edge or vertex selected)!" << std::endl;
        return;
    }

    TopoDS_Face clickedFace = TopoDS::Face(subShape);
    Handle(AIS_Shape) detectedShapeObject = Handle(AIS_Shape)::DownCast(detectedIO);

    if (!native->hasFirstMateSelected)
    {
        // Store first mate selection
        native->firstMateShape = detectedShapeObject;
        native->firstMateFace = new TopoDS_Face(clickedFace);
        native->hasFirstMateSelected = true;

        // Remove old persistent highlight (if any) safely
        if (!native->highlightedFace.IsNull())
        {
            context->Erase(native->highlightedFace, Standard_False);
            native->highlightedFace.Nullify();
        }

        // Create & show persistent highlight
        Handle(AIS_Shape) newHighlight = CreateHighlightedFace(clickedFace);
        if (!newHighlight.IsNull())
        {
            native->highlightedFace = newHighlight;
            context->Display(native->highlightedFace, Standard_False);
        }
        view->Redraw();
        return;
    }
    else
    {
        // Second click -> perform mate (align) then clear persistent highlight
        if (native->firstMateShape.IsNull() || native->firstMateFace == nullptr)
        {
            std::cout << "❌ Invalid first selection!" << std::endl;
            native->hasFirstMateSelected = false;
            return;
        }

        TopoDS_Face face1 = *(native->firstMateFace);
        TopoDS_Face face2 = clickedFace;

        // Your alignment function (you provided earlier)
        HandleFaceAlignment(context, view, native->firstMateShape, face1, detectedShapeObject, face2);

        // clear temporary mate storage
        delete native->firstMateFace;
        native->firstMateFace = nullptr;
        native->hasFirstMateSelected = false;

        // Remove persistent highlight if exists
        if (!native->highlightedFace.IsNull())
        {
            context->Erase(native->highlightedFace, Standard_False);
            native->highlightedFace.Nullify();
        }
    }

    view->Redraw();
}
```

> 🔒 Safety notes:
>
> * We only call `context->DetectedShape()` after checking `owner->Selectable()` is an `AIS_Shape`. This prevents the NullReference that occurs when hovering AIS_Point, AIS_TextLabel, etc.
> * Use `Erase()` for temporary/persistent overlays to avoid destroying objects expected elsewhere (less risky than `Remove()` for ephemeral overlays).

---

## 4) `MouseHelper.cpp` — hover (mouse move) handling 👆

Call `UpdateHoverDetection()` from your mouse-motion handler (e.g., on WM_MOUSEMOVE or equivalent).

Complete hover implementation with face + fallback clearing:

```cpp
// MouseHelper.cpp (fragment)
#include <AIS_InteractiveContext.hxx>
#include <V3d_View.hxx>
#include <SelectMgr_EntityOwner.hxx>
#include <AIS_Shape.hxx>

using namespace OCCBridge;

void UpdateHoverDetection(NativeViewerHandle* native,
                          int x, int y,
                          Handle(AIS_InteractiveContext) context,
                          Handle(V3d_View) view)
{
    // We want face hover when in mate alignment mode
    context->Deactivate();

    if (native->isMateAlignmentMode)
    {
        // Face detection mode
        context->Activate(TopAbs_FACE);
        context->MoveTo(x, y, view, Standard_True);

        // Validate and extract shape safely
        TopoDS_Shape shape;
        if (context->HasDetected())
        {
            Handle(SelectMgr_EntityOwner) owner = context->DetectedOwner();
            if (!owner.IsNull())
            {
                Handle(AIS_Shape) shp = Handle(AIS_Shape)::DownCast(owner->Selectable());
                if (!shp.IsNull())
                    shape = context->DetectedShape(); // safe
            }
        }

        // If not a face → clear hover highlight
        if (shape.IsNull() || shape.ShapeType() != TopAbs_FACE)
        {
            if (!native->hoverHighlightedFace.IsNull())
            {
                context->Erase(native->hoverHighlightedFace, Standard_False);
                native->hoverHighlightedFace.Nullify();
                view->Redraw();
            }
            return;
        }

        // Now we have a face to highlight
        TopoDS_Face face = TopoDS::Face(shape);

        // If same face already highlighted → skip
        if (!native->hoverHighlightedFace.IsNull() &&
            native->hoverHighlightedFace->Shape().IsSame(face))
        {
            return;
        }

        // Remove previous hover highlight (if any)
        if (!native->hoverHighlightedFace.IsNull())
        {
            context->Erase(native->hoverHighlightedFace, Standard_False);
            native->hoverHighlightedFace.Nullify();
        }

        // Create and display hover highlight
        Handle(AIS_Shape) newHighlight = CreateHighlightedFace(face);
        if (!newHighlight.IsNull())
        {
            native->hoverHighlightedFace = newHighlight;
            context->Display(native->hoverHighlightedFace, Standard_False);
            view->Redraw();
        }
        return;
    }
    else
    {
        // Not in mate alignment mode — fallback to shape/edge detection if you need
        context->Activate(TopAbs_SHAPE);
        context->MoveTo(x, y, view, Standard_True);

        if (context->HasDetected())
        {
            // Example: edge center marker logic from your code (unchanged)
            Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
            if (detectedIO.IsNull()) return;

            TopoDS_Shape shape;
            Handle(SelectMgr_EntityOwner) owner = context->DetectedOwner();
            if (!owner.IsNull())
            {
                Handle(AIS_Shape) shp = Handle(AIS_Shape)::DownCast(owner->Selectable());
                if (!shp.IsNull())
                {
                    shape = context->DetectedShape();
                }
            }

            if (!shape.IsNull() && shape.ShapeType() == TopAbs_EDGE && native->isLineMode)
            {
                TopoDS_Edge edge = TopoDS::Edge(shape);
                BRepAdaptor_Curve curveAdaptor(edge);
                if (curveAdaptor.GetType() == GeomAbs_Line)
                {
                    Standard_Real u1 = curveAdaptor.FirstParameter();
                    Standard_Real u2 = curveAdaptor.LastParameter();

                    gp_Pnt p1 = curveAdaptor.Value(u1);
                    gp_Pnt p2 = curveAdaptor.Value(u2);

                    gp_Pnt mid((p1.X()+p2.X())/2.0,
                               (p1.Y()+p2.Y())/2.0,
                               (p1.Z()+p2.Z())/2.0);

                    DrawCenterMarker(native, mid.X(), mid.Y(), mid.Z());
                }
            }
            else
            {
                ClearCenterMarker(native);
            }
        }
        else
        {
            ClearCenterMarker(native);
        }
    }
}
```

> ⚠️ Important: call `UpdateHoverDetection()` frequently (e.g., every mouse move). Keep it efficient (avoid heavy computations inside).

---

## 5) Wiring: where to call these functions 🔌

* Call `UpdateHoverDetection(native, mouseX, mouseY, context, view)` on your mouse-move handler.
* Call `HandleMateModeMouseDown(native, context, view, mouseX, mouseY)` on mouse-left-button-down when in mate mode.
* Ensure `native->isMateAlignmentMode` toggles correctly when you enter/exit mate mode.

---

## 6) Extra tips & gotchas ⚙️

* **Use `Erase()` for overlays** (hover & temporary persistent highlights) — it's safer than `Remove()` because it doesn’t destroy the entity and avoids invalid handle problems. Use `Remove()` only when you truly want to delete the AIS object permanently.
* **Always test for `owner->Selectable()` being an `AIS_Shape`** before calling `DetectedShape()` — prevents crashes for AIS_Point, AIS_TextLabel, etc.
* **When changing activation mode, always call `MoveTo(...)` afterwards**. Do not reuse previous detection state after switching activation mode.
* **Do not call `SetSelectable()` on `AIS_Shape`** — it doesn’t exist in standard OCCT.
* **Coloring in shaded mode**: set `ShadingAspect()->SetColor(...)`, not `drawer->SetColor()` — the latter affects wireframe.
* **Performance**: avoid creating/destroying heavy objects continuously; re-use where sensible. The approach above creates a small temp AIS_Shape per new face under cursor — that's usually fine, but if you need extreme performance, consider a single reusable AIS_Shape whose TopoDS_Shape is updated (advanced).
* **Threading**: all OCCT viewer/context calls must happen on the UI/OpenGL thread that owns the viewer.

---

## 7) Full copy-ready checklist ✅

1. Add members to `NativeViewerHandle.h` (highlightedFace, hoverHighlightedFace, mate fields).
2. Add `CreateHighlightedFace()` to GeometryHelper.cpp exactly as provided.
3. Replace your mouse-down and mouse-move handlers with `HandleMateModeMouseDown()` and `UpdateHoverDetection()` respectively (copy-paste code).
4. Wire calls to these functions from your UI input handlers.
5. Build and test.

---

## 8) Example colors / customizations 🎨

* To change hover color: `shading->SetColor(Quantity_Color(Quantity_NOC_BLUE));`
* To change transparency: `shading->SetTransparency(0.15);`
* To outline-only highlight: use `drawer->SetColor(...)` + `SetDisplayMode(AIS_WireFrame)` OR draw an AIS_Edge overlay. (If you want outline-only code, tell me and I’ll add.)

---

## 9) Troubleshooting 🐞

* Crash on hover → check `context->DetectedOwner()` and `owner->Selectable()` before calling `DetectedShape()`.
* Highlight not colored → ensure you used `ShadingAspect()->SetColor(...)`.
* Highlight flicker → make sure you don’t call `MoveTo` with different activation modes without proper sequencing; keep `UpdateHoverDetection()` lightweight.

---
