# **Face-to-Face Mate in Open CASCADE — Step-by-Step (Complete Code + Detailed Explanation)**


## 📚 Prerequisites

* Familiarity with C++ and basic 3D geometry.
* An OCC build (tested with OCC 7.x series; API-compatible versions should work).
* A working interactive viewer using `AIS_InteractiveContext`, `V3d_View`, and `AIS_Shape` (your existing viewer code).
* Project configured with include paths and link libraries for Open CASCADE.

> 💡 If you are using an older compiler (C++14 or earlier), this tutorial contains a small `ClampValue` helper so you don't need `std::clamp`.

---

## 🛠 Project Setup (Visual Studio / GCC tips)

1. **Include directories**: point to the OCC include folder. Example (Visual Studio): `Project -> Properties -> C/C++ -> Additional Include Directories` → add path to `opencascade/include`.
2. **Linker**: add OCC libraries (e.g. TKMath, TKGeomBase, TKGeomAlgo, TKernel, TKTopAlgo, TKBRep, TKTopAlgo, TKShHealing, TKIGES, TKSTEP, TKV3d, TKOpenGl). Exact libs depend on your build.
3. **C++ Standard**: Use C++11 or C++14. The code is compatible with C++11/14. If you want `std::clamp`, set `/std:c++17`.
4. **Runtime**: Ensure OCC DLLs are in PATH (Windows) or LD_LIBRARY_PATH (Linux) when running.

---

## 🧭 What we will implement (overview)

1. Pick a face on the moving object (first click).
2. Pick a face on the target object (second click).
3. Compute each face's center point and normal vector.
4. Compute a transformation (rotation + translation) to rotate the moving face so its normal becomes the *opposite* of the target face's normal (face-to-face), then translate so the faces coincide center-to-center.
5. Apply the transform to the moving shape and update the viewer.

---

## 💾 Files / Additions

You will add/update two files (as in your project setup):

1. `NativeViewerHandle.h` — viewer handle fields to hold mate state ✅
2. `MouseHandler.cpp` — all mate logic, helpers, and callback handlers ✅

---

## 1) `NativeViewerHandle.h` (setup)

```cpp
// NativeViewerHandle.h

// Add these members to your native viewer handle class
bool isMateAlignmentMode = false;   // true when user toggles Mate mode
bool hasFirstMateSelected = false;  // true after first face picked

Handle(AIS_Shape) firstMateShape;   // AIS handle for the first selected shape
TopoDS_Face* firstMateFace;         // native pointer to a copy of selected face

NativeViewerHandle()
{
    hasFirstMateSelected = false;
    firstMateFace = nullptr;
}

// Remember to delete firstMateFace when clearing selections to avoid leaks.
```

> 🛡️ Explanation (quick):
>
> * `isMateAlignmentMode` toggles the face-mate mode in your UI.
> * We store the first AIS shape and a heap-allocated `TopoDS_Face` copy because AIS shapes and detected faces are often temporary. Copy ensures persistence across clicks.

---

## 2) `MouseHandler.cpp` — Full code with detailed inline comments

> ⚠️ Note: This file contains everything you asked for — helpers, normal computation, transform computation (robust face-to-face), and the mouse-down handling logic.

```cpp
// MouseHandler.cpp

#include <BRepAdaptor_Surface.hxx>
#include <Geom_Surface.hxx>
#include <GeomLProp_SLProps.hxx>
#include <gp_Ax1.hxx>
#include <BRepBuilderAPI_Transform.hxx>
#include <AIS_Shape.hxx>
#include <SelectMgr_EntityOwner.hxx>
#include <TopExp_Explorer.hxx>
#include <Precision.hxx>
#include <iostream>
#include <cmath>

// Simple clamp for pre-C++17 compilers
template <typename T>
T ClampValue(T v, T lo, T hi)
{
    return (v < lo) ? lo : (v > hi) ? hi : v;
}

// --------------------------- Helper: ComputeNormal ---------------------------
// Computes the surface normal at the face's parametric center. Uses GeomLProp_SLProps
// which is robust for trimmed and parametric surfaces. Returns a gp_Vec.
gp_Vec ComputeNormal(const TopoDS_Face& face)
{
    BRepAdaptor_Surface surface(face, Standard_True);

    // Get U/V bounds for the face's underlying surface
    Standard_Real uMin = surface.FirstUParameter();
    Standard_Real uMax = surface.LastUParameter();
    Standard_Real vMin = surface.FirstVParameter();
    Standard_Real vMax = surface.LastVParameter();

    Standard_Real uMid = (uMin + uMax) / 2.0;
    Standard_Real vMid = (vMin + vMax) / 2.0;

    // Evaluate normal at center with tolerance
    GeomLProp_SLProps props(surface.Surface().Surface(), uMid, vMid, 1, 1e-6);
    if (!props.IsNormalDefined())
    {
        std::cerr << "⚠️ Normal not defined for this face! Using default (0,0,1)." << std::endl;
        return gp_Vec(0, 0, 1);
    }

    gp_Dir normal = props.Normal();
    if (face.Orientation() == TopAbs_REVERSED)
        normal.Reverse();

    return gp_Vec(normal);
}

// --------------------------- Helper: ComputeFaceToFaceMate ---------------------------
// Compute robust rotation + translation which rotates the moving face so that its
// normal is opposite to the target face's normal (face-to-face), then moves the
// moving face center to the target face center.
// Returns a gp_Trsf to apply to the whole shape.
gp_Trsf ComputeFaceToFaceMate(const gp_Pnt& p1, const gp_Vec& n1,
                              const gp_Pnt& p2, const gp_Vec& n2)
{
    // STEP 1: Normalize normals
    gp_Vec normal1 = n1; normal1.Normalize();
    gp_Vec normal2 = n2; normal2.Normalize();

    // STEP 2: target = -normal2 (we want normal1 -> -normal2)
    gp_Vec target = -normal2;

    // STEP 3: Compute rotation axis and angle
    gp_Vec axis = normal1.Crossed(target);
    double dot = normal1.Dot(target);

    gp_Trsf rotation;
    if (axis.Magnitude() < 1e-9)
    {
        // Parallel or anti-parallel cases
        if (dot < 0.9999)
        {
            // 180-degree rotation around an arbitrary perpendicular axis
            gp_Vec ref(1,0,0);
            if (Abs(normal1.X()) > 0.9) ref = gp_Vec(0,1,0);
            axis = normal1.Crossed(ref);
            axis.Normalize();
            gp_Ax1 ax(p1, gp_Dir(axis));
            rotation.SetRotation(ax, M_PI); // rotate 180°
        }
        else
        {
            // already aligned -> no rotation
            rotation.SetRotation(gp_Ax1(p1, gp::DZ()), 0.0);
        }
    }
    else
    {
        axis.Normalize();
        double clampedDot = ClampValue(dot, -1.0, 1.0);
        double angle = acos(clampedDot);
        gp_Ax1 ax(p1, gp_Dir(axis));
        rotation.SetRotation(ax, angle);
    }

    // STEP 4: Rotate the face center (so we know where to move)
    gp_Pnt p1_rotated = p1.Transformed(rotation);

    // STEP 5: Compute translation: move rotated center to p2
    gp_Vec translationVec(p1_rotated, p2);
    gp_Trsf translation;
    translation.SetTranslation(translationVec);

    // STEP 6: Combine translation * rotation (apply rotation first, then translation)
    gp_Trsf total = translation.Multiplied(rotation);
    return total;
}

// --------------------------- Helper: ApplyTransformationToShape ---------------------------
void ApplyTransformationToShape(TopoDS_Shape& shape, const gp_Trsf& transform)
{
    BRepBuilderAPI_Transform transformer(shape, transform, Standard_True);
    if (!transformer.IsDone())
    {
        std::cerr << "❌ Transformation failed!" << std::endl;
        return;
    }
    shape = transformer.Shape();
}

// --------------------------- Core: HandleFaceAlignment (mouse-driven) ---------------------------
// This is the method you call when both faces are selected and you want to perform mate.
void MouseHandler::HandleFaceAlignment(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y)
{
    if (native->isMoveMode || native->isRotateMode)
        return; // don't interfere with other modes

    // Move cursor to perform selection/detection
    context->MoveTo(x, y, view, Standard_True);
    if (!context->HasDetected())
    {
        std::cout << "No face detected!" << std::endl;
        return;
    }

    // Get AIS shape that we are moving (your app must set native->movingObject when appropriate)
    Handle(AIS_Shape) aisShape1 = Handle(AIS_Shape)::DownCast(native->movingObject);
    if (aisShape1.IsNull())
        return;
    TopoDS_Shape shape1 = aisShape1->Shape();

    // Detected object under cursor -> candidate target
    Handle(AIS_Shape) aisShape2 = Handle(AIS_Shape)::DownCast(context->DetectedInteractive());
    if (aisShape2.IsNull())
        return;
    TopoDS_Shape shape2 = aisShape2->Shape();

    // For simplicity we take the first face found on each shape. You may want to refine
    // this: examine the exact detected subshape (context->DetectedShape()) to get the clicked face.
    TopExp_Explorer exp1(shape1, TopAbs_FACE);
    TopExp_Explorer exp2(shape2, TopAbs_FACE);
    if (!exp1.More() || !exp2.More())
        return;

    TopoDS_Face face1 = TopoDS::Face(exp1.Current());
    TopoDS_Face face2 = TopoDS::Face(exp2.Current());

    // Compute normals and centers
    gp_Vec normal1 = ComputeNormal(face1);
    gp_Vec normal2 = ComputeNormal(face2);

    BRepAdaptor_Surface surf1(face1), surf2(face2);
    Standard_Real uMid1 = (surf1.FirstUParameter() + surf1.LastUParameter()) / 2.0;
    Standard_Real vMid1 = (surf1.FirstVParameter() + surf1.LastVParameter()) / 2.0;
    gp_Pnt p1 = surf1.Value(uMid1, vMid1);

    Standard_Real uMid2 = (surf2.FirstUParameter() + surf2.LastUParameter()) / 2.0;
    Standard_Real vMid2 = (surf2.FirstVParameter() + surf2.LastVParameter()) / 2.0;
    gp_Pnt p2 = surf2.Value(uMid2, vMid2);

    // Compute transformation and apply
    gp_Trsf transformation = ComputeFaceToFaceMate(p1, normal1, p2, normal2);
    ApplyTransformationToShape(shape1, transformation);

    // Update AIS and viewer
    aisShape1->Set(shape1);
    context->Redisplay(aisShape1, Standard_False);
    view->Redraw();

    std::cout << "✅ Face alignment complete." << std::endl;
}

// --------------------------- Overload: HandleFaceAlignment (pre-selected faces) ---------------------------
// Use this if you store faces (first click) and want to align to the second click.
void MouseHandler::HandleFaceAlignment(Handle(AIS_InteractiveContext) context,
                                      Handle(V3d_View) view,
                                      Handle(AIS_Shape) aisShape1,
                                      const TopoDS_Face& face1,
                                      Handle(AIS_Shape) aisShape2,
                                      const TopoDS_Face& face2)
{
    gp_Vec normal1 = ComputeNormal(face1);
    gp_Vec normal2 = ComputeNormal(face2);

    BRepAdaptor_Surface surf1(face1), surf2(face2);
    Standard_Real uMid1 = (surf1.FirstUParameter() + surf1.LastUParameter()) / 2.0;
    Standard_Real vMid1 = (surf1.FirstVParameter() + surf1.LastVParameter()) / 2.0;
    gp_Pnt p1 = surf1.Value(uMid1, vMid1);

    Standard_Real uMid2 = (surf2.FirstUParameter() + surf2.LastUParameter()) / 2.0;
    Standard_Real vMid2 = (surf2.FirstVParameter() + surf2.LastVParameter()) / 2.0;
    gp_Pnt p2 = surf2.Value(uMid2, vMid2);

    gp_Trsf transformation = ComputeFaceToFaceMate(p1, normal1, p2, normal2);

    TopoDS_Shape shape1 = aisShape1->Shape();
    ApplyTransformationToShape(shape1, transformation);

    aisShape1->Set(shape1);
    context->Redisplay(aisShape1, Standard_False);
    view->Redraw();
}

// --------------------------- Mouse down handler (integrate in your existing handler) ---------------------------
void MouseHandler::HandleMouseDownAction(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y, bool multipleselect)
{
    if (native->isMateAlignmentMode)
    {
        // Ensure selection mode looks for faces
        context->Deactivate();
        context->Activate(TopAbs_FACE);

        context->MoveTo(x, y, view, Standard_True);
        if (!context->HasDetected())
        {
            std::cout << "⚠️ No object detected under cursor!" << std::endl;
            return;
        }

        Handle(AIS_Shape) detected = Handle(AIS_Shape)::DownCast(context->DetectedInteractive());
        if (detected.IsNull())
        {
            std::cout << "⚠️ No valid shape detected!" << std::endl;
            return;
        }

        // Try to get the precise face clicked
        TopoDS_Shape subShape = context->DetectedShape();
        if (subShape.IsNull())
        {
            // Fallback using owner selectable
            Handle(SelectMgr_EntityOwner) owner = context->DetectedOwner();
            if (!owner.IsNull() && owner->HasSelectable())
            {
                subShape = Handle(AIS_Shape)::DownCast(owner->Selectable())->Shape();
            }
        }

        if (subShape.IsNull() || subShape.ShapeType() != TopAbs_FACE)
        {
            std::cout << "⚠️ No face detected (maybe edge or vertex selected)!" << std::endl;
            return;
        }

        TopoDS_Face clickedFace = TopoDS::Face(subShape);

        // First click: store face
        if (!native->hasFirstMateSelected)
        {
            native->firstMateShape = detected; // AIS handle
            native->firstMateFace = new TopoDS_Face(clickedFace); // persistent copy
            native->hasFirstMateSelected = true;
            std::cout << "✅ First face selected for mate alignment." << std::endl;
        }
        else
        {
            // Second click: perform mate
            if (native->firstMateShape.IsNull() || native->firstMateFace == nullptr)
            {
                std::cout << "❌ Invalid first selection!" << std::endl;
                native->hasFirstMateSelected = false;
                return;
            }

            TopoDS_Face face1 = *(native->firstMateFace);
            TopoDS_Face face2 = clickedFace;

            std::cout << "🔄 Aligning selected faces..." << std::endl;

            // Call the overload that takes preselected faces
            HandleFaceAlignment(context, view,
                native->firstMateShape,
                face1,
                detected,
                face2);

            // cleanup
            delete native->firstMateFace;
            native->firstMateFace = nullptr;
            native->hasFirstMateSelected = false;

            std::cout << "✅ Mate alignment completed." << std::endl;
        }

        view->Redraw();
    }
    else if (native->isMoveMode) {
        HandleMoveModeMouseDown(context, view, x, y);
    }
    else if (native->isRotateMode) {
        HandleRotateModeMouseDown(context, view, x, y);
    }
    else {
        HandleDefaultMouseDown(context, view, x, y, multipleselect);
    }
}
```

---

## 🔎 Deep Explanation & Comments (walk-through)

1. **Why compute the normal at the parametric center?**

   * For trimmed or complex parametric faces, the geometric center of the parametric domain is a robust choice to compute a representative normal; `GeomLProp_SLProps` gives high-quality normal information even on NURBS surfaces.

2. **Why rotate `normal1` to `-normal2` instead of `normal2`?**

   * A face-to-face mate means the two surface normals must be anti-parallel (facing each other). Aligning `normal1` to `-normal2` ensures your moving part "looks" at the target.

3. **Why rotate about `p1`?**

   * Rotating around the face center keeps the face local position correct so translations after rotation map the face center directly to the target face center.

4. **What about numeric edge cases?**

   * If normals are nearly parallel/opposite, cross product yields near-zero axis. We handle this: if axis magnitude < `1e-9`, we perform a 180-degree rotation around a perpendicular axis (safe fallback), or do no rotation when already aligned.

5. **Order of transforms matters**

   * We compute `total = translation * rotation` (apply `rotation` first then `translation`). This ensures rotation is done in local coordinates about `p1`, then the rotated shape moves to the final location.

6. **Applicability to arbitrary faces**

   * The algorithm works for planar faces (typical mating) and also for curved faces (will align normals and centers — but curved-to-curved coincident mating is trickier in CAD systems; additional geometric checks may be needed).

7. **Memory management**

   * We allocate a `TopoDS_Face` copy for the first click because `context->DetectedShape()` and AIS selections may be transient. Remember to `delete` it after use.

---

## 🧪 Testing & Debugging Tips

* Print debug values:

  * `std::cout << "dot = " << normal1.Dot(normal2) << std::endl;` should be ≈ -1 after mate.
  * Print `p1`, `p2` coordinates before/after transform.
* Visual debug: display normal vectors as `AIS_Axis` or small `AIS_Line` to confirm orientation.
* If faces don't appear to touch, check face centers: maybe your mid-parameter point is outside trimmed region for very irregular faces — consider sampling multiple points and averaging.

---

## 🔁 Optional Enhancements (ideas)

* **Flip alignment toggle**: allow user to choose `normal1 -> normal2` (same direction) vs `normal1 -> -normal2` (opposed).
* **Offset/Distance mate**: add `offset` to translation along normal for a fixed gap.
* **Snapping to edges**: restrict transformation so boundaries align for rectangular faces.
* **Preview while hovering**: apply transformation to a temporary AIS presentation (copy) and show ghost preview until user confirms.

---

## ✅ Final Notes

* This tutorial gives *complete code* that plugs into your viewer (replace functions in `MouseHandler.cpp` and add members to your `NativeViewerHandle.h`).
* The algorithm focuses on robust vector math and OCC primitives. It is designed to be friendly to older OCC versions and pre-C++17 compilers (includes `ClampValue`).

---

# 🥔Code
## NativeViewerHandle.h
```cpp
#pragma once

#include <AIS_InteractiveObject.hxx>
#include <AIS_InteractiveContext.hxx>
#include <AIS_Shape.hxx>
#include <TopoDS_Edge.hxx>
#include <TopoDS_Wire.hxx>
#include <AIS_TextLabel.hxx>
#include <gp_Pnt2d.hxx>
#include <vector>
#include <vcclr.h> // for gcroot to hold managed pointers
#include "AIS_OverlayLine.h"
#include "AIS_OverlayCircle.h"
#include <BRepLib_MakeFace.hxx>
#using <System.Windows.Forms.dll>
using namespace System::Windows::Forms;

namespace OCCBridge {

    // 🔧 NativeViewerHandle holds all state and OpenCascade handles for the 3D viewer
    struct NativeViewerHandle {
        // 👁️ View and context handles for 3D visualization and interaction
        Handle(V3d_View) view;                           // 3D View (camera)
        Handle(AIS_InteractiveContext) context;         // AIS context for managing displayed interactive objects

        // 📦 Common 3D objects used in the viewer
        Handle(AIS_Shape) box3D;                         // 3D bounding box shape

        Handle(AIS_Shape) axisX;                         // X-axis visual indicator
        Handle(AIS_Shape) axisY;                         // Y-axis visual indicator
        Handle(AIS_Shape) axisZ;                         // Z-axis visual indicator

        // 🎨 Overlays for drawing 2D/3D auxiliary graphics (lines, circles, markers)
        Handle(AIS_OverlayLine) lineOverlay;             // Overlay to draw temporary lines
        Handle(AIS_OverlayCircle) circleOverlay;         // Overlay to draw temporary circles
        Handle(AIS_InteractiveObject) centerMarker;      // Marker at center point
        Handle(AIS_InteractiveObject) centerOverlay;     // Additional center overlay (e.g., highlight)

        // 📏 Collections for 2D shapes and labels
        std::vector<double> pixelHeights;                // Stores pixel heights for text or annotations
        std::vector<Handle(AIS_Shape)> ais2DShapes;      // List of AIS shapes representing 2D entities
        std::vector<Handle(AIS_TextLabel)> aisLabels;    // Text labels displayed in the viewer

        // 🔲 Selection state tracking
        bool isSelecting = false;                         // True if user is currently selecting an area
        gp_Pnt2d selectStart;                             // Start coordinate of selection rectangle
        gp_Pnt2d selectEnd;                               // End coordinate of selection rectangle

        bool textHeightCallbackSet = false;               // Flag to indicate if text height update callback is set

        // 🖱️ Host control for mouse cursor updates (Windows Forms)
        gcroot<System::Windows::Forms::Control^> hostControl;

        // 🖱️ Mouse button action mappings (customizable)
        int leftButtonAction = 0;
        int middleButtonAction = 0;
        int rightButtonAction = 0;
        int wheelScrollAction = 0;

        // 🖱️ Dragging state variables for mouse operations like rubber banding
        bool isDragging = false;
        int dragStartX = 0;
        int dragStartY = 0;
        int dragEndX = 0;
        int dragEndY = 0;

        // 🖍️ Rubber band overlay used for drawing selection rectangle or shapes dynamically
        Handle(Graphic3d_Structure) rubberBandOverlay;
        Handle(Graphic3d_Group) rubberBandGroup;

        // ✏️ Modes for drawing geometric primitives
        bool isLineMode = false;                          // Line drawing mode
        std::vector<Handle(AIS_Shape)> persistedLines;   // Stored line shapes that persist in the scene

        bool isCircleMode = false;                        // Circle drawing mode
        std::vector<Handle(AIS_Shape)> persistedCircles; // Stored circle shapes that persist in the scene

        // ✂️ Boolean operation modes & flags
        bool isTrimMode = false;                          // Trim operation active
        bool isRadiusMode = false;                        // Radius modification mode active
        bool isEnCloseMode = false;                        // Enclosure mode active
        bool isExtrudeMode = false;                        // Extrude mode active

        std::vector<Handle(AIS_Shape)> persistedExtrusions;  // Stored extruded shapes

        // 🔄 Loop and edge selections for advanced modeling workflows
        std::vector<Handle(AIS_Shape)> currentLoopEdges;     // Current loop edges selected
        std::vector<TopoDS_Edge> selectedEdges;              // Selected TopoDS edges from model

        // ⬆️ Extrusion operation state
        bool isExtrudingActive = false;                       // True if extruding operation is ongoing
        gp_Pnt extrudeBasePoint;                              // Base point for extrusion start
        Handle(AIS_Shape) extrudePreviewShape;                // Preview shape shown during extrusion
        TopoDS_Wire activeWire;                                // Wire actively being extruded
        double currentExtrudeHeight = 0.0;                     // Current extrusion height

        // ✅ Selection state for interactive objects
        std::vector<Handle(AIS_InteractiveObject)> selectedShapes;  // List of currently selected shapes

        // 🧮 Boolean operations mode flags
        bool isBooleanUnionMode = false;
        bool isBooleanCutMode = false;
        bool isBooleanIntersectMode = false;
        bool isBooleanMode = false;                         // General boolean mode flag

        // 🧲 Moving state - related to moving a selected shape by mouse drag
        bool isMoveMode = false;                            // Move mode activated
        bool isMoving = false;                              // Currently dragging/moving a shape
        gp_Pnt lastMousePoint;                              // Last 3D point under mouse cursor during move
        Handle(AIS_InteractiveObject) movingObject;         // The AIS object currently being moved

        // 🌀 Rotation state - related to rotating a selected shape by mouse drag
        bool isRotateMode = false;                          // Rotation mode activated
        bool isRotating = false;                            // Currently performing rotation drag
        int lastMouseX = 0;                                 // Last X pixel coordinate of mouse
        int lastMouseY = 0;                                 // Last Y pixel coordinate of mouse
        Handle(AIS_InteractiveObject) rotatingObject;       // The AIS object currently being rotated

        bool isMateAlignmentMode = false;
        bool hasFirstMateSelected;

        Handle(AIS_Shape) firstMateShape;
        TopoDS_Face* firstMateFace; // ✅ native pointer

        NativeViewerHandle()
        {
            hasFirstMateSelected = false;
            firstMateFace = nullptr;
        }
    };

} // namespace OCCBridge

```

## MouseHandler.h
```cpp
#pragma once
#include <vcclr.h>
#include <TopTools_HSequenceOfShape.hxx>
#include <NCollection_List.hxx>
#include <NCollection_TListIterator.hxx>
#include <BRepBuilderAPI_MakeWire.hxx>
#include <BRep_Tool.hxx>
#include <TopExp.hxx>
#include <TopoDS.hxx>
#include <TopoDS_Edge.hxx>
#include <TopoDS_Wire.hxx>
#include <AIS_Shape.hxx>

using namespace System;

namespace OCCBridge {

    public enum class MouseAction
    {
        None = 0,
        Rotate = 1,
        Pan = 2,
        Zoom = 3,
        Select = 4
    };

    public ref class MouseControlSettings
    {
    public:
        MouseAction LeftButtonAction;
        MouseAction MiddleButtonAction;
        MouseAction RightButtonAction;
        MouseAction WheelScrollAction;

        MouseControlSettings()
        {
            LeftButtonAction = MouseAction::Select;
            MiddleButtonAction = MouseAction::Pan;
            RightButtonAction = MouseAction::Rotate;
            WheelScrollAction = MouseAction::Zoom;
        }
    };

    public ref class MouseHandler
    {
    public:
        static void StartRotation(IntPtr viewPtr, int x, int y);
        static void Rotate(IntPtr viewPtr, int x, int y);
        static void Pan(IntPtr viewPtr, int dx, int dy);
        static void Zoom(IntPtr viewPtr, double factor);
        static void ZoomAt(IntPtr viewPtr, int x, int y, double factor);
        static void SetMouseControlSettings(IntPtr viewerHandlePtr, MouseControlSettings^ settings);
        static void OnMouseDown(IntPtr viewerHandlePtr, int x, int y, bool multipleselect);
        static void OnMouseMove(IntPtr viewerHandlePtr, int x, int y, int h);
        static void OnMouseUp(IntPtr viewerHandlePtr, int x, int y, int h, int w);
        static void ShowAxisTriad(IntPtr viewerHandlePtr);
        static void HideAxisTriad(IntPtr viewerHandlePtr);
        static void ResetViewToAxis(Handle(V3d_View) view, const std::string& axis);
        static bool CheckRayIntersectionWithAxis(const gp_Pnt& origin, const gp_Dir& direction, const std::string& axis);
        static void ResetView(IntPtr viewerHandlePtr, int x, int y);
        static void OnKeyDown(IntPtr viewerHandlePtr, char key);
        static void OnKeyUp(IntPtr viewerHandlePtr, char key);
        static void PerformRectangleSelection(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int h, int w, int y);
        static void HandleObjectDetection(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y);
        static void ResetDragState();
        static void ClearRubberBand();
        static void DrawLineOverlay(NativeViewerHandle* native, int height);
        static void DrawCircleOverlay(NativeViewerHandle* native, int height);
        static void DrawSelectionRectangle(NativeViewerHandle* native);
        static void HighlightHoveredShape(NativeViewerHandle* native, int x, int y, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view);
        static void HandleMove(NativeViewerHandle* native, int x, int y, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view);
        static void HandleRotate(NativeViewerHandle* native, int x, int y, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view);
        static void HandleExtrude(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int y);
        static void UpdateHoverDetection(NativeViewerHandle* native, int x, int y, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view);
        static void HandleLineMode(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w, int x, int y);
        static void HandleCircleMode(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w);
        static void HandleTrimMode(Handle(AIS_InteractiveContext) context);
        static void HandleRadiusMode(Handle(AIS_InteractiveContext) context);
        static void HandleExtrudingMode(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view);
        static void HandleBooleanMode(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y);
        static void HandleMouseDownAction(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y, bool multipleselect);
        static void HandleMoveModeMouseDown(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y);
        static void HandleRotateModeMouseDown(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y);
        static void HandleDefaultMouseDown(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y, bool multipleselect);
        static Handle(AIS_Shape) DrawLine(Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w);
        static Handle(AIS_Shape) DrawCircle(Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w);
        static void HandleFaceAlignment(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y);
        static void HandleFaceAlignment(Handle(AIS_InteractiveContext) context,Handle(V3d_View) view,Handle(AIS_Shape) aisShape1,const TopoDS_Face& face1,Handle(AIS_Shape) aisShape2,const TopoDS_Face& face2);
    private:
        static bool AreEdgesSame(const TopoDS_Edge& e1, const TopoDS_Edge& e2)
        {
            gp_Pnt p1s = BRep_Tool::Pnt(TopExp::FirstVertex(e1));
            gp_Pnt p1e = BRep_Tool::Pnt(TopExp::LastVertex(e1));
            gp_Pnt p2s = BRep_Tool::Pnt(TopExp::FirstVertex(e2));
            gp_Pnt p2e = BRep_Tool::Pnt(TopExp::LastVertex(e2));
            return (p1s.Distance(p2s) < 1e-6 && p1e.Distance(p2e) < 1e-6) ||
                (p1s.Distance(p2e) < 1e-6 && p1e.Distance(p2s) < 1e-6);
        }
    };
}

```

## MouseHandler.cpp
```cpp
#include "pch.h"
#include "NativeViewerHandle.h"
#include "ViewerManager.h"
#include "Utils.h"
#include "MouseHandler.h"
#include "MouseCursor.h"
#include "ViewHelper.h"
#include "ShapeDrawer.h"
#include "ShapeExtruder.h"
#include "ShapeBooleanOperator.h"
#include <WNT_Window.hxx>
#include <OpenGl_GraphicDriver.hxx>
#include <V3d_Viewer.hxx>
#include <V3d_View.hxx>
#include <AIS_InteractiveContext.hxx>
#include <AIS_Shape.hxx>
#include <AIS_TextLabel.hxx>
#include <BRepPrimAPI_MakeBox.hxx>
#include <BRepBuilderAPI_MakeEdge.hxx>
#include <BRepBuilderAPI_MakePolygon.hxx>
#include <BRepBuilderAPI_MakeFace.hxx>
#include <BRepBndLib.hxx>
#include <Bnd_Box.hxx>
#include <TopoDS_Edge.hxx>
#include <TopoDS_Wire.hxx>
#include <TopoDS_Face.hxx>
#include <gp_Pnt.hxx>
#include <gp_Trsf.hxx>
#include <gp_Vec.hxx>
#include <gp_Dir.hxx>
#include <Prs3d_Drawer.hxx>
#include <Prs3d_LineAspect.hxx>
#include <Quantity_Color.hxx>
#include <vcclr.h>
#include <map>
#include <mutex>
#include <vector>
#include <TCollection_ExtendedString.hxx>
#include <TopoDS_Shape.hxx>
#include <BRepTools.hxx>
#include <Standard_Type.hxx>
#include <gcroot.h>
#include <unordered_map>
#include <string>
#include <thread>
#include <chrono>
#include <TopoDS.hxx>
#include <Geom_Ellipse.hxx>
#include <Geom_Circle.hxx>
#include <BRep_Tool.hxx>
#include <iostream>
#include <Prs3d_TypeOfHighlight.hxx>
#include <Geom_Line.hxx>
#include <Geom_TrimmedCurve.hxx>
#include <TopExp_Explorer.hxx>
#include <TopAbs.hxx>
#include <TopAbs_ShapeEnum.hxx>
#include <gp_Ax2.hxx>
#include <TopoDS_Vertex.hxx>
#include <cmath> 
#include "LineDrawer.h"
#include "CircleDrawer.h"
#include "Print.h"
#include <BRepAlgoAPI_Section.hxx>
#include <GC_MakeSegment.hxx>
#include <GeomAPI_ProjectPointOnCurve.hxx>
#include <Graphic3d_ArrayOfSegments.hxx>
#include <Graphic3d_Group.hxx>
#include <BRepAdaptor_Curve.hxx>
#include <BRepPrimAPI_MakePrism.hxx>
#include <WinSock2.h>
#include <BRepBuilderAPI_MakeWire.hxx>
#include <TopExp.hxx>
#include <TopTools_HSequenceOfShape.hxx>
#include <NCollection_TListIterator.hxx>
#include <gp_Circ.hxx>
#include <BRepBuilderAPI_Transform.hxx>
#include <GC_MakeArcOfCircle.hxx>
#include <ShapeFix_Wire.hxx>
#include <BRepAdaptor_Surface.hxx>
#include <Geom_Surface.hxx>
#include <GeomLProp_SLProps.hxx>
#include <gp_Ax1.hxx>

#using <System.Windows.Forms.dll>
using namespace System;
using namespace System::Windows::Forms;
using namespace OCCBridge;

NativeViewerHandle* native;

template <typename T>T ClampValue(T v, T lo, T hi) { return (v < lo) ? lo : (v > hi) ? hi : v; }

std::vector<Handle(AIS_InteractiveObject)> lastHilightedObjects;

std::vector<TopoDS_Edge> SortEdgesByConnectivityRobust(const std::vector<TopoDS_Edge>& inputEdges,double tolerance)
{
    if (inputEdges.empty()) return {};

    for (size_t startIndex = 0; startIndex < inputEdges.size(); ++startIndex)
    {
        std::vector<TopoDS_Edge> remaining = inputEdges;
        std::vector<TopoDS_Edge> sorted;

        // Take starting edge
        TopoDS_Edge startEdge = remaining[startIndex];
        remaining.erase(remaining.begin() + startIndex);
        sorted.push_back(startEdge);

        for (size_t step = 0; step < inputEdges.size(); ++step)
        {
            gp_Pnt endP = BRep_Tool::Pnt(TopExp::LastVertex(sorted.back()));
            bool found = false;

            for (auto it = remaining.begin(); it != remaining.end(); ++it)
            {
                gp_Pnt startP = BRep_Tool::Pnt(TopExp::FirstVertex(*it));
                gp_Pnt endP2 = BRep_Tool::Pnt(TopExp::LastVertex(*it));

                if (endP.Distance(startP) < tolerance) {
                    sorted.push_back(*it);
                    remaining.erase(it);
                    found = true;
                    break;
                }
                else if (endP.Distance(endP2) < tolerance) {
                    TopoDS_Edge reversed = TopoDS::Edge((*it).Reversed());
                    sorted.push_back(reversed);
                    remaining.erase(it);
                    found = true;
                    break;
                }
            }

            if (!found) {
                break;
            }
        }

        if (remaining.empty()) {
            // Check closure
            gp_Pnt firstStart = BRep_Tool::Pnt(TopExp::FirstVertex(sorted.front()));
            gp_Pnt lastEnd = BRep_Tool::Pnt(TopExp::LastVertex(sorted.back()));
            if (firstStart.Distance(lastEnd) < tolerance) {
                std::cout << "✅ Connectivity sorted successfully starting at edge " << startIndex << std::endl;
                return sorted;
            }
        }
    }

    std::cout << "❌ Could not find a valid ordering of edges." << std::endl;
    return {};
}

gp_Pnt CalculateFilletCenter(const gp_Pnt& jointPoint, const gp_Dir& dir1, const gp_Dir& dir2, double filletRadius)
{
    // Compute bisector direction (normalize the sum of two vectors)
    gp_Vec vec1 = dir1.XYZ();  // Convert direction to vector
    gp_Vec vec2 = dir2.XYZ();  // Convert direction to vector

    // Normalize the vectors first
    vec1.Normalize();
    vec2.Normalize();

    // The bisector vector points inward between the two direction vectors
    gp_Vec bisectorVec = vec1 + vec2;

    // Normalize the bisector to ensure consistent magnitude
    bisectorVec.Normalize();

    // Compute the center of the fillet along the bisector at a distance equal to the radius
    gp_Pnt center = jointPoint.Translated(bisectorVec * filletRadius);

    // Ensure the center lies in the XY-plane (Z = 0)
    center.SetZ(0);  // Explicitly set Z to 0

    std::cout << "Center Point: X=" << center.X() << ", Y=" << center.Y() << ", Z=" << center.Z() << std::endl;

    return center;
}

TopoDS_Edge CreateFilletArc(const gp_Pnt& p1, const gp_Pnt& p2, const gp_Pnt& center)
{
    // Create an arc of a circle (fillet)
    Handle(Geom_TrimmedCurve) arc = GC_MakeArcOfCircle(p1, center, p2);
    return BRepBuilderAPI_MakeEdge(arc);
}

Handle(AIS_Shape) MouseHandler::DrawLine(Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w)
{
    return LineDrawer::DrawLine(view, viewerHandlePtr, native->dragStartX, native->dragStartY, native->dragEndX, native->dragEndY, h, w);
}

Handle(AIS_Shape) MouseHandler::DrawCircle(Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w)
{
    return new AIS_Shape(CircleDrawer::DrawCircle(view, viewerHandlePtr, native->dragStartX, native->dragStartY, native->dragEndX, native->dragEndY, h, w));
}

struct Rectangle {
    int x, y, width, height;

    // Constructor
    Rectangle(int x, int y, int width, int height)
        : x(x), y(y), width(width), height(height) {
    }

    // Function to check if a point (x, y) is inside the rectangle
    bool Contains(int px, int py) const {
        return (px >= x && px <= (x + width) && py >= y && py <= (y + height));
    }
};

TopoDS_Face createForcedFace(const TopoDS_Wire& wire) {
    // Fallback method to create a face when wire is incomplete or invalid
    // You can force the face creation by making some assumptions about the wire, 
    // such as converting it into a surface or patch.

    // For simplicity, let's use a default method to create a face from a wire
    TopoDS_Face face;

    // Check if it's a valid wire, otherwise, assume you can create a simple face manually
    if (wire.IsNull()) {
        return face; // Return empty face if wire is not valid
    }

    // Otherwise, attempt to create a face from the wire (even if open)
    try {
        BRepBuilderAPI_MakeFace makeFace(wire);
        if (makeFace.IsDone()) {
            face = makeFace.Face();
        }
    }
    catch (...) {
        // Handle any exceptions or issues during face creation
        std::cout << "Exception occurred while forcing face creation." << std::endl;
    }

    return face;
}

// ----------------------- Camera -----------------------
void MouseHandler::StartRotation(IntPtr viewPtr, int x, int y) { 
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); 
    if (view.IsNull()) return;
    view->StartRotation(x, y); 
}
void MouseHandler::Rotate(IntPtr viewPtr, int x, int y) { 
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); 
    if (view.IsNull()) return;
    view->Rotation(x, y); 
    view->Redraw(); 
}
void MouseHandler::Pan(IntPtr viewPtr, int dx, int dy) { Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); view->Pan(dx, dy); view->Redraw(); }
void MouseHandler::Zoom(IntPtr viewPtr, double factor) 
{
    if (!native) return;

    ViewHelper::ClearCreateEntity(native);

    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); 
    view->SetZoom(factor); 
    view->Redraw(); 
}
void MouseHandler::ZoomAt(IntPtr viewPtr, int x, int y, double factor) { Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); view->Place(x, y, factor); view->Redraw(); }

void MouseHandler::SetMouseControlSettings(IntPtr viewerHandlePtr, MouseControlSettings^ settings)
{
    if (viewerHandlePtr == IntPtr::Zero || settings == nullptr) return;
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;
    native->leftButtonAction = static_cast<int>(settings->LeftButtonAction);
    native->middleButtonAction = static_cast<int>(settings->MiddleButtonAction);
    native->rightButtonAction = static_cast<int>(settings->RightButtonAction);
    native->wheelScrollAction = static_cast<int>(settings->WheelScrollAction);
}
bool MouseHandler::CheckRayIntersectionWithAxis(const gp_Pnt& origin, const gp_Dir& direction, const std::string& axis)
{
    // Depending on the axis, we check if the ray intersects that axis.
    // This is a simplified version: you could improve this by using actual ray-geometry intersection tests.

    // Example logic: check if the ray direction aligns with the axis.
    if (axis == "X")
    {
        // Check for intersection with X axis (red axis in TriedronDisplay)
        // You would check the direction of the ray to see if it intersects the X axis region
        return true;  // Dummy check: assuming the ray always intersects X for simplicity
    }
    else if (axis == "Y")
    {
        // Check for intersection with Y axis (green axis in TriedronDisplay)
        return true;  // Dummy check: assuming the ray always intersects Y for simplicity
    }
    else if (axis == "Z")
    {
        // Check for intersection with Z axis (blue axis in TriedronDisplay)
        return true;  // Dummy check: assuming the ray always intersects Z for simplicity
    }

    return false;
}
void MouseHandler::ResetViewToAxis(Handle(V3d_View) view, const std::string& axis)
{
    //if (axis == "X")
    //{
    //    // Reset the view to show the X axis (looking down the X axis)
    //    view->SetProj(V3d_Xpos);  // Change this to whatever projection corresponds to the X axis
    //}
    //else if (axis == "Y")
    //{
    //    // Reset the view to show the Y axis (looking down the Y axis)
    //    view->SetProj(V3d_Ypos);  // Change this to whatever projection corresponds to the Y axis
    //}
    //else if (axis == "Z")
    //{
    //    // Reset the view to show the Z axis (looking down the Z axis)
    //    view->SetProj(V3d_Zpos);  // Change this to whatever projection corresponds to the Z axis
    //}

    view->SetProj(V3d_Zpos);

    // Redraw the view
    view->Redraw();
}
void MouseHandler::ResetView(IntPtr viewerHandlePtr, int x, int y)
{
    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;
    Handle(V3d_View) view = native->view;

    // Redraw the view after the interaction
    native->view->SetProj(V3d_Zpos);
    native->context->UpdateCurrentViewer();
    native->view->FitAll();
    native->view->Redraw();
}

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

    HandleMouseDownAction(context, view, x, y, multipleselect);
}
void MouseHandler::OnMouseMove(IntPtr viewerHandlePtr, int x, int y, int h)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->view.IsNull() || native->context.IsNull())
        return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    if (native->isDragging)
    {
        native->dragEndX = x;
        native->dragEndY = y;

        if (native->isLineMode)
        {
            DrawLineOverlay(native, h);
        }
        else if (native->isCircleMode)
        {
            DrawCircleOverlay(native, h);
        }
        else if (native->isTrimMode)
        {
            // TODO: Implement trim mode if needed
        }
        else if (native->isBooleanUnionMode || native->isBooleanCutMode || native->isBooleanIntersectMode)
        {
            HighlightHoveredShape(native, x, y, context, view);
        }
        else
        {
            DrawSelectionRectangle(native);
            view->Redraw();
        }
    }
    else if (native->isMoveMode)
    {
        HandleMove(native, x, y, context, view);
    }
    else if (native->isRotateMode && native->isRotating)
    {
        HandleRotate(native, x, y, context, view);
    }
    else if (native->isExtrudingActive)
    {
        HandleExtrude(native, context, view, y);
    }
    else
    {
        UpdateHoverDetection(native, x, y, context, view);
    }
}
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
void MouseHandler::OnKeyDown(IntPtr viewerHandlePtr, char key)
{
}
void MouseHandler::OnKeyUp(IntPtr viewerHandlePtr, char key)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;

    // Assuming context is passed or available globally in the class
    Handle(AIS_InteractiveContext) context = native->context;
    ViewHelper::ClearCreateEntity(native);
    if (key == 'L' || key == 'l') {
        native->isLineMode = true;
    }
    else if (key == 'B' || key == 'b') {
        native->isBooleanMode = true;
    }
    else if (key == 'C' || key == 'c') {
        native->isCircleMode = true;
    }
    else if (key == 'D' || key == 'd') {
        native->isBooleanCutMode = true;
    }
    else if (key == 'E' || key == 'e') { //extrude
        if (native->persistedLines.size() >= 2) {

            Handle(TopTools_HSequenceOfShape) edgesSeq = new TopTools_HSequenceOfShape();

            for (auto& aisLine : native->persistedLines) {
                TopoDS_Shape shape = aisLine->Shape();
                if (!shape.IsNull() && shape.ShapeType() == TopAbs_EDGE) {
                    edgesSeq->Append(shape);
                }
            }

            if (edgesSeq->Length() < 3) {
                std::cout << "Not enough valid edges to create wire." << std::endl;
                return;
            }

            // Convert sequence to list
            NCollection_List<TopoDS_Shape> edgesList;
            for (int i = 1; i <= edgesSeq->Length(); ++i) {
                edgesList.Append(edgesSeq->Value(i));
            }

            // === DEBUG OUTPUT for selected edges ===
            std::cout << "======== Selected Lines Debug ========" << std::endl;
            for (NCollection_List<TopoDS_Shape>::Iterator it(edgesList); it.More(); it.Next()) {
                TopoDS_Edge edge = TopoDS::Edge(it.Value());
                gp_Pnt p1 = BRep_Tool::Pnt(TopExp::FirstVertex(edge));
                gp_Pnt p2 = BRep_Tool::Pnt(TopExp::LastVertex(edge));
                std::cout << "Edge start: (" << p1.X() << ", " << p1.Y() << ", " << p1.Z() << ")"
                    << "  end: (" << p2.X() << ", " << p2.Y() << ", " << p2.Z() << ")" << std::endl;
            }
            std::cout << "=====================================" << std::endl;
            // === END DEBUG OUTPUT ===

            // Remove duplicates by building a new list skipping duplicates
            NCollection_List<TopoDS_Shape> uniqueEdges;
            for (NCollection_List<TopoDS_Shape>::Iterator it(edgesList); it.More(); it.Next()) {
                TopoDS_Edge currentEdge = TopoDS::Edge(it.Value());
                bool foundDuplicate = false;
                for (NCollection_List<TopoDS_Shape>::Iterator uniqueIt(uniqueEdges); uniqueIt.More(); uniqueIt.Next()) {
                    TopoDS_Edge uniqueEdge = TopoDS::Edge(uniqueIt.Value());
                    if (AreEdgesSame(currentEdge, uniqueEdge)) {
                        foundDuplicate = true;
                        break;
                    }
                }
                if (!foundDuplicate) {
                    uniqueEdges.Append(currentEdge);
                }
            }

            if (uniqueEdges.Size() < 3) {
                std::cout << "Not enough unique edges to create wire." << std::endl;
                return;
            }

            // Convert uniqueEdges list to vector for sorting
            std::vector<TopoDS_Edge> edgeVec;
            for (NCollection_List<TopoDS_Shape>::Iterator it(uniqueEdges); it.More(); it.Next()) {
                edgeVec.push_back(TopoDS::Edge(it.Value()));
            }

            // Sort them by connectivity
            auto sortedEdges = SortEdgesByConnectivityRobust(edgeVec, 5.0);

            std::cout << "Sorted edges count: " << sortedEdges.size() << std::endl;

            // Build wire
            BRepBuilderAPI_MakeWire wireMaker;
            for (auto& e : sortedEdges) {
                wireMaker.Add(e);
            }


            if (!wireMaker.IsDone()) {
                std::cout << "Failed to create wire from lines!" << std::endl;
                return;
            }

            TopoDS_Wire wire = wireMaker.Wire();

            if (!ShapeDrawer::IsClosedWire(wire)) {
                std::cout << "The wire is not closed, cannot extrude!" << std::endl;
                return;
            }

            native->persistedLines.clear();

            Handle(AIS_Shape) aisWire = new AIS_Shape(wire);
            native->context->Display(aisWire, Standard_True);
            native->persistedLines.push_back(aisWire);

            std::cout << "Successfully created closed wire from selected lines!" << std::endl;
        }
    }
    else if (key == 'F' || key == 'f') {
        native->isRadiusMode = true;
    }
    else if (key == 'I' || key == 'i') {
        native->isBooleanIntersectMode = true;
    }
    else if (key == 'M' || key == 'm') {
        native->isMoveMode = true;
    }
    else if (key == 'P' || key == 'p') {
        native->isMateAlignmentMode = true;
    }
    else if (key == 'R' || key == 'r') {
        native->isRotateMode = true;
    }
    else if (key == 'S' || key == 's') {
        native->isExtrudeMode = true;
    }
    else if (key == 'T' || key == 't') {
        native->isTrimMode = true;
    }
    else if (key == 'U' || key == 'u') {
        native->isBooleanUnionMode = true;
    }
    else if (key == 27) 
    {
        ViewHelper::ClearCreateEntity(native);
    }
}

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

    // Reset drag state and clear rubber band after selection
    ResetDragState();
    ClearRubberBand();
}
void MouseHandler::ResetDragState()
{
    native->isDragging = false;
    native->dragEndX = 0;
}
void MouseHandler::ClearRubberBand()
{
    if (!native->rubberBandOverlay.IsNull()) {
        native->rubberBandOverlay->Erase();
        native->rubberBandOverlay.Nullify();
        native->rubberBandGroup.Nullify();
    }
}
void MouseHandler::HandleObjectDetection(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y)
{
    if (context->HasDetected())
    {
        Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
        if (!detectedIO.IsNull()) {
            Handle(AIS_TextLabel) textLabel = Handle(AIS_TextLabel)::DownCast(detectedIO);
            if (!textLabel.IsNull()) {
                TCollection_ExtendedString text = textLabel->Text();
                std::wcout << L"Text Selected: " << text.ToExtString() << std::endl;
                return;
            }

            Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(detectedIO);
            if (!aisShape.IsNull()) {
                Print::ShapeDetails(aisShape);
            }
            else {
                std::cout << "Detected object is not AIS_Shape or AIS_TextLabel." << std::endl;
            }
        }
    }
    else {
        //std::cout << "No object detected at the cursor." << std::endl;
        //std::cout << "Mouse coordinates: (" << x << ", " << y << ")" << std::endl;
    }
}

void MouseHandler::DrawLineOverlay(NativeViewerHandle* native, int height)
{
    if (native->lineOverlay.IsNull())
        native->lineOverlay = new AIS_OverlayLine();

    int startYFlipped = height - native->dragStartY;
    int endYFlipped = height - native->dragEndY;

    native->lineOverlay->SetEndpoints(
        native->dragStartX,
        startYFlipped,
        native->dragEndX,
        endYFlipped);

    native->context->Display(native->lineOverlay, Standard_True);
}
void MouseHandler::DrawCircleOverlay(NativeViewerHandle* native, int height)
{
    if (native->circleOverlay.IsNull())
        native->circleOverlay = new AIS_OverlayCircle();

    double dx = native->dragEndX - native->dragStartX;
    double dy = native->dragEndY - native->dragStartY;
    double radius = std::sqrt(dx * dx + dy * dy);

    int centerYFlipped = height - native->dragStartY;

    native->circleOverlay->SetCircle(
        gp_Pnt(native->dragStartX, centerYFlipped, 0.0),
        radius);

    native->context->Display(native->circleOverlay, Standard_True);
}
void MouseHandler::DrawSelectionRectangle(NativeViewerHandle* native)
{
    int xMin = std::min(native->dragStartX, native->dragEndX);
    int yMin = std::min(native->dragStartY, native->dragEndY);
    int xMax = std::max(native->dragStartX, native->dragEndX);
    int yMax = std::max(native->dragStartY, native->dragEndY);

    Quantity_Color red(1.0, 0.0, 0.0, Quantity_TOC_RGB);
    MouseCursor::DrawRubberBandRectangle(native, xMin, yMin, xMax, yMax);
}
void MouseHandler::HighlightHoveredShape(NativeViewerHandle* native, int x, int y, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view)
{
    context->Deactivate();
    context->Activate(TopAbs_SHAPE);
    context->MoveTo(x, y, view, Standard_True);

    if (context->HasDetected())
    {
        Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
        if (!detectedIO.IsNull())
        {
            Quantity_Color hoverColor(Quantity_NOC_YELLOW);
            context->HighlightStyle(Prs3d_TypeOfHighlight_Dynamic)->SetColor(hoverColor);
            MouseCursor::SetCustomCursor(native, OCCBridge::CursorType::Crosshair);
        }
    }
    else
    {
        context->Deactivate();
        context->Activate(TopAbs_SHAPE);
        MouseCursor::SetCustomCursor(native, OCCBridge::CursorType::Default);
    }
}
void MouseHandler::HandleMove(NativeViewerHandle* native, int x, int y, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view)
{
    Standard_Real X, Y, Z;
    view->Convert(x, y, X, Y, Z);
    gp_Pnt currentPoint(X, Y, Z);

    gp_Vec moveVec(native->lastMousePoint, currentPoint);
    if (moveVec.Magnitude() < 1e-6)
        return;

    Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(native->movingObject);
    if (aisShape.IsNull())
        return;

    TopoDS_Shape originalShape = aisShape->Shape();

    gp_Trsf trsf;
    trsf.SetTranslation(moveVec);

    TopoDS_Shape movedShape = BRepBuilderAPI_Transform(originalShape, trsf).Shape();

    aisShape->Set(movedShape);

    context->MoveTo(x, y, view, Standard_True);
    context->Redisplay(aisShape, Standard_False);
    view->Redraw();

    native->lastMousePoint = currentPoint;
}
void MouseHandler::HandleRotate(NativeViewerHandle* native, int x, int y, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view)
{
    int deltaX = x - native->lastMouseX;
    int deltaY = y - native->lastMouseY;
    double sensitivity = 0.5; // degrees per pixel

    double angleX = deltaY * sensitivity * (M_PI / 180.0);  // rotate around X-axis
    double angleZ = deltaX * sensitivity * (M_PI / 180.0);  // rotate around Z-axis

    Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(native->rotatingObject);
    if (aisShape.IsNull())
        return;

    TopoDS_Shape originalShape = aisShape->Shape();

    // Compute bounding box center for rotation pivot
    Bnd_Box bbox;
    BRepBndLib::Add(originalShape, bbox);
    Standard_Real xmin, ymin, zmin, xmax, ymax, zmax;
    bbox.Get(xmin, ymin, zmin, xmax, ymax, zmax);
    gp_Pnt center((xmin + xmax) / 2.0, (ymin + ymax) / 2.0, (zmin + zmax) / 2.0);

    gp_Ax1 axisX(center, gp::DX());
    gp_Ax1 axisZ(center, gp::DZ());

    gp_Trsf trsfX, trsfZ;
    trsfX.SetRotation(axisX, angleX);
    trsfZ.SetRotation(axisZ, angleZ);

    gp_Trsf combinedTrsf = trsfX.Multiplied(trsfZ);

    TopoDS_Shape rotatedShape = BRepBuilderAPI_Transform(originalShape, combinedTrsf).Shape();
    aisShape->Set(rotatedShape);

    context->MoveTo(x, y, view, Standard_True);
    context->Redisplay(aisShape, Standard_False);
    view->Redraw();

    native->lastMouseX = x;
    native->lastMouseY = y;
}
void MouseHandler::HandleExtrude(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int y)
{
    int dy = y - native->lastMouseY;
    native->currentExtrudeHeight = -dy * 1.0;  // scale factor

    if (native->currentExtrudeHeight == 0)
    {
        view->Redraw();
        return;
    }

    if (!native->extrudePreviewShape.IsNull())
        context->Remove(native->extrudePreviewShape, Standard_False);

    ShapeExtruder extruder(native);
    extruder.ExtrudeWireAndDisplayPreview(context);

    view->Redraw();
}
void MouseHandler::UpdateHoverDetection(NativeViewerHandle* native, int x, int y, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view)
{
    context->Deactivate();
    context->Activate(TopAbs_SHAPE);
    context->MoveTo(x, y, view, Standard_True);

    if (context->HasDetected())
    {
        Quantity_Color hoverColor(Quantity_NOC_RED);
        context->HighlightStyle(Prs3d_TypeOfHighlight_Dynamic)->SetColor(hoverColor);

        MouseCursor::SetCustomCursor(native, OCCBridge::CursorType::Crosshair);

        if (!native->isLineMode) return;

        Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
        if (detectedIO.IsNull()) return;

        TopoDS_Shape shape = context->DetectedShape();
        if (shape.IsNull() || shape.ShapeType() != TopAbs_EDGE) return;

        TopoDS_Edge edge = TopoDS::Edge(shape);
        BRepAdaptor_Curve curveAdaptor(edge);
        if (curveAdaptor.GetType() != GeomAbs_Line) return;

        gp_Lin line = curveAdaptor.Line();

        Standard_Real u1 = curveAdaptor.FirstParameter();
        Standard_Real u2 = curveAdaptor.LastParameter();

        gp_Pnt p1 = curveAdaptor.Value(u1);
        gp_Pnt p2 = curveAdaptor.Value(u2);

        gp_Pnt lineCenter(
            (p1.X() + p2.X()) / 2.0,
            (p1.Y() + p2.Y()) / 2.0,
            (p1.Z() + p2.Z()) / 2.0
        );

        ViewHelper::DrawCenterMarker(native, lineCenter.X(), lineCenter.Y(), lineCenter.Z());
    }
    else
    {
        MouseCursor::SetCustomCursor(native, OCCBridge::CursorType::Default);
        ViewHelper::ClearCenterMarker(native);
    }
}
void MouseHandler::HandleLineMode(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w, int x, int y)
{
    Handle(AIS_Shape) aisLine = DrawLine(view, viewerHandlePtr, h, w);
    context->Display(aisLine, Standard_True);
    native->persistedLines.push_back(aisLine);
    native->dragStartX = x;
    native->dragStartY = y;
}
void MouseHandler::HandleCircleMode(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w)
{
    Handle(AIS_Shape) aisCircle = DrawCircle(view, viewerHandlePtr, h, w);
    context->Display(aisCircle, Standard_True);
    native->persistedCircles.push_back(aisCircle);
    ViewHelper::ClearCreateEntity(native);
}
void MouseHandler::HandleTrimMode(Handle(AIS_InteractiveContext) context)
{
    if (!context->HasDetected()) return;

    Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
    if (detectedIO.IsNull()) return;

    TopoDS_Shape shape = context->DetectedShape();
    if (shape.IsNull() || shape.ShapeType() != TopAbs_EDGE) return;

    TopoDS_Edge selectedEdge = TopoDS::Edge(shape);

    Standard_Real f, l;
    Handle(Geom_Curve) curve = BRep_Tool::Curve(selectedEdge, f, l);

    bool trimmed = false;

    for (auto& otherLineAIS : native->persistedLines) {
        if (otherLineAIS == detectedIO) continue;

        TopoDS_Shape otherShape = otherLineAIS->Shape();
        if (otherShape.ShapeType() != TopAbs_EDGE) continue;

        TopoDS_Edge otherEdge = TopoDS::Edge(otherShape);

        BRepAlgoAPI_Section section(selectedEdge, otherEdge, Standard_False);
        section.ComputePCurveOn1(Standard_True);
        section.Build();

        if (!section.IsDone() || section.Shape().IsNull()) continue;

        TopExp_Explorer exp(section.Shape(), TopAbs_VERTEX);
        while (exp.More()) {
            TopoDS_Vertex vertex = TopoDS::Vertex(exp.Current());
            gp_Pnt intersectionPoint = BRep_Tool::Pnt(vertex);

            GeomAPI_ProjectPointOnCurve projector(intersectionPoint, curve);
            if (projector.NbPoints() == 0) {
                exp.Next();
                continue;
            }

            try {
                double param = projector.LowerDistanceParameter();
                const double tol = 1e-12;
                if (fabs(f - param) < tol) {
                    exp.Next();
                    continue;
                }

                Handle(Geom_TrimmedCurve) trimmedCurve = new Geom_TrimmedCurve(curve, f, param);
                TopoDS_Edge trimmedEdge = BRepBuilderAPI_MakeEdge(trimmedCurve);
                Handle(AIS_Shape) trimmedAIS = new AIS_Shape(trimmedEdge);
                trimmedAIS->SetDisplayMode(AIS_WireFrame);

                auto& lines = native->persistedLines;
                int indexToRemove = -1;
                for (int i = 0; i < (int)lines.size(); i++) {
                    if (lines[i].get() == detectedIO.get()) {
                        indexToRemove = i;
                        break;
                    }
                }

                if (indexToRemove != -1)
                    lines.erase(lines.begin() + indexToRemove);

                context->Remove(detectedIO, Standard_True);

                trimmed = true;
                break;
            }
            catch (Standard_Failure& e) {
                throw gcnew System::Exception(gcnew System::String(e.GetMessageString()));
            }
        }
        if (trimmed) break;
    }

    std::cout << "persistedLines After Remove : " << native->persistedLines.size() << std::endl;
}
void MouseHandler::HandleRadiusMode(Handle(AIS_InteractiveContext) context)
{
    if (!context->HasDetected()) return;

    Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
    if (detectedIO.IsNull()) return;

    TopoDS_Shape shape = context->DetectedShape();
    if (shape.IsNull() || shape.ShapeType() != TopAbs_EDGE) return;

    TopoDS_Edge selectedEdge = TopoDS::Edge(shape);

    // Store selected edges (max 2)
    if (native->selectedEdges.size() < 2)
        native->selectedEdges.push_back(selectedEdge);

    if (native->selectedEdges.size() != 2) return;

    // Extract edges
    TopoDS_Edge edge1 = native->selectedEdges[0];
    TopoDS_Edge edge2 = native->selectedEdges[1];

    // Get endpoints of edges
    gp_Pnt e1v1 = BRep_Tool::Pnt(TopExp::FirstVertex(edge1));
    gp_Pnt e1v2 = BRep_Tool::Pnt(TopExp::LastVertex(edge1));
    gp_Pnt e2v1 = BRep_Tool::Pnt(TopExp::FirstVertex(edge2));
    gp_Pnt e2v2 = BRep_Tool::Pnt(TopExp::LastVertex(edge2));

    const double tol = 1e-4;
    gp_Pnt jointPoint;
    bool foundShared = false;

    // Detect shared vertex
    if (e1v1.IsEqual(e2v1, tol)) { jointPoint = e1v1; foundShared = true; }
    else if (e1v1.IsEqual(e2v2, tol)) { jointPoint = e1v1; foundShared = true; }
    else if (e1v2.IsEqual(e2v1, tol)) { jointPoint = e1v2; foundShared = true; }
    else if (e1v2.IsEqual(e2v2, tol)) { jointPoint = e1v2; foundShared = true; }

    // If no shared vertex, compute 2D intersection manually (safe for C++/CLI)
    if (!foundShared)
    {
        double x1 = e1v1.X(), y1 = e1v1.Y();
        double x2 = e1v2.X(), y2 = e1v2.Y();
        double x3 = e2v1.X(), y3 = e2v1.Y();
        double x4 = e2v2.X(), y4 = e2v2.Y();

        double denom = (x1 - x2) * (y3 - y4) - (y1 - y2) * (x3 - x4);
        if (fabs(denom) < 1e-9)
        {
            std::cout << "Edges are parallel, cannot fillet.\n";
            native->selectedEdges.clear();
            return;
        }

        double det1 = x1 * y2 - y1 * x2;
        double det2 = x3 * y4 - y3 * x4;
        double px = (det1 * (x3 - x4) - (x1 - x2) * det2) / denom;
        double py = (det1 * (y3 - y4) - (y1 - y2) * det2) / denom;

        jointPoint.SetX(px);
        jointPoint.SetY(py);
        jointPoint.SetZ(0.0);
        foundShared = true;
    }

    // Build direction vectors from joint point to other vertices
    gp_Pnt other1 = (jointPoint.IsEqual(e1v1, tol) ? e1v2 : e1v1);
    gp_Pnt other2 = (jointPoint.IsEqual(e2v1, tol) ? e2v2 : e2v1);

    gp_Vec v1(jointPoint, other1);
    gp_Vec v2(jointPoint, other2);

    if (v1.Magnitude() < 1e-9 || v2.Magnitude() < 1e-9)
    {
        std::cout << "Zero-length vector detected.\n";
        native->selectedEdges.clear();
        return;
    }

    v1.Normalize();
    v2.Normalize();

    // Compute interior angle between edges
    double angle = v1.Angle(v2);
    if (angle < 1e-6 || angle > M_PI - 1e-6)
    {
        std::cout << "Angle invalid / collinear: angle = " << angle << "\n";
        native->selectedEdges.clear();
        return;
    }

    // Fillet geometry parameters
    double radius = 20.0;
    double halfAngle = angle / 2.0;
    double offset = radius / tan(halfAngle);
    double distToCenter = radius / sin(halfAngle);

    gp_Vec bisector = v1 + v2;
    if (bisector.Magnitude() < 1e-9)
    {
        std::cout << "Bisector degenerate.\n";
        native->selectedEdges.clear();
        return;
    }
    bisector.Normalize();

    // Flip bisector if needed to ensure arc lies inside the angle
    gp_Vec cross = v1.Crossed(v2);
    if (cross.Z() < 0) bisector.Reverse();

    // Compute tangent points and center of fillet arc
    gp_Pnt tangent1 = jointPoint.Translated(v1 * offset);
    gp_Pnt tangent2 = jointPoint.Translated(v2 * offset);
    gp_Pnt center = jointPoint.Translated(bisector * distToCenter);

    std::cout << std::fixed << std::setprecision(6)
        << "joint: " << jointPoint.X() << "," << jointPoint.Y() << "\n"
        << "angle: " << angle << "  offset: " << offset
        << "  distToCenter: " << distToCenter << "\n";

    // Create fillet arc
    Handle(Geom_TrimmedCurve) arc;
    try {
        arc = GC_MakeArcOfCircle(tangent1, center, tangent2);
    }
    catch (...) {
        try { arc = GC_MakeArcOfCircle(tangent2, center, tangent1); }
        catch (...) {
            std::cout << "GC_MakeArcOfCircle failed\n";
            native->selectedEdges.clear();
            return;
        }
    }

    TopoDS_Edge filletArc = BRepBuilderAPI_MakeEdge(arc);

    // Create trimmed edges from original edges to tangent points
    TopoDS_Edge edgeTrim1 = BRepBuilderAPI_MakeEdge(other1, tangent1);
    TopoDS_Edge edgeTrim2 = BRepBuilderAPI_MakeEdge(other2, tangent2);

    // Combine trimmed edges and fillet arc into a wire
    BRepBuilderAPI_MakeWire wireBuilder;
    wireBuilder.Add(edgeTrim1);
    wireBuilder.Add(filletArc);
    wireBuilder.Add(edgeTrim2);

    if (!wireBuilder.IsDone())
    {
        std::cout << "Wire builder failed.\n";
        native->selectedEdges.clear();
        return;
    }

    // Display the new wire as AIS shape
    Handle(AIS_Shape) aisWire = new AIS_Shape(wireBuilder.Wire());
    aisWire->SetDisplayMode(AIS_WireFrame);
    native->context->Display(aisWire, Standard_True);

    // Clear previous lines and selected edges
    native->persistedLines.clear();
    native->persistedLines.push_back(aisWire);
    native->selectedEdges.clear();
}
void MouseHandler::HandleExtrudingMode(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view)
{
    native->isExtrudingActive = false;

    if (!native->extrudePreviewShape.IsNull())
        context->Remove(native->extrudePreviewShape, Standard_False);

    double finalHeight = native->currentExtrudeHeight;
    ShapeExtruder extruder(native);
    extruder.ExtrudeWireAndDisplayFinal(context, finalHeight);

    view->Redraw();
}
void MouseHandler::HandleBooleanMode(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y)
{
    native->isDragging = false;

    context->Activate(TopAbs_SHAPE);
    context->MoveTo(x, y, view, Standard_True);

    if (!context->HasDetected()) return;

    Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
    if (detectedIO.IsNull()) return;

    auto it = std::find(native->selectedShapes.begin(), native->selectedShapes.end(), detectedIO);
    if (it != native->selectedShapes.end()) {
        context->AddOrRemoveSelected(detectedIO, Standard_True);
        native->selectedShapes.erase(it);
    }
    else {
        context->AddOrRemoveSelected(detectedIO, Standard_True);
        native->selectedShapes.push_back(detectedIO);
    }

    view->Redraw();

    if (native->selectedShapes.size() != 2) return;

    Handle(AIS_Shape) aisShape1 = Handle(AIS_Shape)::DownCast(native->selectedShapes[0]);
    Handle(AIS_Shape) aisShape2 = Handle(AIS_Shape)::DownCast(native->selectedShapes[1]);

    if (aisShape1.IsNull() || aisShape2.IsNull()) return;

    TopoDS_Shape shape1 = aisShape1->Shape();
    TopoDS_Shape shape2 = aisShape2->Shape();

    if (shape1.IsNull() || shape2.IsNull()) return;

    bool success;
    TopoDS_Shape resultShape = ShapeBooleanOperator::PerformBooleanOperation(shape1, shape2, native, context, view, success);

    if (native->isBooleanCutMode)
        ShapeBooleanOperator::FinalizeBooleanResult(native, context, view, resultShape,
            "Boolean Cut operation succeeded.",
            "Boolean Cut operation failed.", success);
    else if (native->isBooleanUnionMode)
        ShapeBooleanOperator::FinalizeBooleanResult(native, context, view, resultShape,
            "Boolean Union operation succeeded.",
            "Boolean Union operation failed.", success);
    else if (native->isBooleanIntersectMode)
        ShapeBooleanOperator::FinalizeBooleanResult(native, context, view, resultShape,
            "Boolean Intersect operation succeeded.",
            "Boolean Intersect operation failed.", success);
}
void MouseHandler::ShowAxisTriad(IntPtr viewerHandlePtr)
{
    if (viewerHandlePtr == IntPtr::Zero) return;
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;
    if (!native || native->context.IsNull() || native->view.IsNull()) return;

    if (native->axisX.IsNull())
    {
        double len = 20.0;
        native->axisX = new AIS_Shape(BRepBuilderAPI_MakeEdge(gp_Pnt(0, 0, 0), gp_Pnt(len, 0, 0)));
        native->axisY = new AIS_Shape(BRepBuilderAPI_MakeEdge(gp_Pnt(0, 0, 0), gp_Pnt(0, len, 0)));
        native->axisZ = new AIS_Shape(BRepBuilderAPI_MakeEdge(gp_Pnt(0, 0, 0), gp_Pnt(0, 0, len)));
        native->axisX->SetColor(Quantity_NOC_RED); native->axisY->SetColor(Quantity_NOC_GREEN); native->axisZ->SetColor(Quantity_NOC_BLUE);
        native->context->Display(native->axisX, Standard_False);
        native->context->Display(native->axisY, Standard_False);
        native->context->Display(native->axisZ, Standard_True);
    }

    Standard_Real width = 0, height = 0; native->view->Size(width, height);
    gp_Trsf trsf; trsf.SetTranslation(gp_Vec(width - 50, 50, 0));
    native->axisX->SetLocalTransformation(trsf); native->axisY->SetLocalTransformation(trsf); native->axisZ->SetLocalTransformation(trsf);

    native->context->UpdateCurrentViewer(); native->view->Redraw();
}
void MouseHandler::HideAxisTriad(IntPtr viewerHandlePtr)
{
    if (viewerHandlePtr == IntPtr::Zero) return;
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;
    if (!native || native->context.IsNull() || native->view.IsNull()) return;

    if (!native->axisX.IsNull()) native->context->Erase(native->axisX, Standard_False);
    if (!native->axisY.IsNull()) native->context->Erase(native->axisY, Standard_False);
    if (!native->axisZ.IsNull()) native->context->Erase(native->axisZ, Standard_True);

    native->context->UpdateCurrentViewer(); native->view->Redraw();
}
void MouseHandler::HandleMouseDownAction(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y, bool multipleselect)
{
    if (native->isMateAlignmentMode)
    {
        // ✅ Ensure we are detecting faces
        context->Deactivate();
        context->Activate(TopAbs_FACE);

        context->MoveTo(x, y, view, Standard_True);
        if (!context->HasDetected())
        {
            std::cout << "⚠️ No object detected under cursor!" << std::endl;
            return;
        }

        Handle(AIS_Shape) detected = Handle(AIS_Shape)::DownCast(context->DetectedInteractive());
        if (detected.IsNull())
        {
            std::cout << "⚠️ No valid shape detected!" << std::endl;
            return;
        }

        // ✅ Try to get the actual face that was clicked
        TopoDS_Shape subShape = context->DetectedShape();
        if (subShape.IsNull())
        {
            std::cout << "⚠️ DetectedShape() returned null, trying fallback method..." << std::endl;

            Handle(SelectMgr_EntityOwner) owner = context->DetectedOwner();
            if (!owner.IsNull() && owner->HasSelectable())
            {
                subShape = Handle(AIS_Shape)::DownCast(owner->Selectable())->Shape();
            }
        }

        if (subShape.IsNull() || subShape.ShapeType() != TopAbs_FACE)
        {
            std::cout << "⚠️ No face detected (maybe edge or vertex selected)!" << std::endl;
            return;
        }

        TopoDS_Face clickedFace = TopoDS::Face(subShape);

        // 🟢 First click
        if (!native->hasFirstMateSelected)
        {
            native->firstMateShape = detected;
            native->firstMateFace = new TopoDS_Face(clickedFace);
            native->hasFirstMateSelected = true;
            std::cout << "✅ First face selected for mate alignment." << std::endl;
        }
        else
        {
            if (native->firstMateShape.IsNull() || native->firstMateFace == nullptr)
            {
                std::cout << "❌ Invalid first selection!" << std::endl;
                native->hasFirstMateSelected = false;
                return;
            }

            TopoDS_Face face1 = *(native->firstMateFace);
            TopoDS_Face face2 = clickedFace;

            std::cout << "🔄 Aligning selected faces..." << std::endl;

            HandleFaceAlignment(context, view,
                native->firstMateShape,
                face1,
                detected,
                face2);

            delete native->firstMateFace;
            native->firstMateFace = nullptr;
            native->hasFirstMateSelected = false;

            std::cout << "✅ Mate alignment completed." << std::endl;
        }

        view->Redraw();
    }
    else if (native->isMoveMode) {
        HandleMoveModeMouseDown(context, view, x, y);
    }
    else if (native->isRotateMode) {
        HandleRotateModeMouseDown(context, view, x, y);
    }
    else {
        HandleDefaultMouseDown(context, view, x, y, multipleselect);
    }
}
void MouseHandler::HandleMoveModeMouseDown(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y)
{
    context->MoveTo(x, y, view, Standard_True);
    if (!context->HasDetected()) return;

    native->movingObject = context->DetectedInteractive();
    if (native->movingObject.IsNull()) return;

    Standard_Real X, Y, Z;
    view->Convert(x, y, X, Y, Z);
    native->lastMousePoint = gp_Pnt(X, Y, Z);
    native->isMoving = true;

    //std::cout << "🎯 Selected object to move.\n";
}
void MouseHandler::HandleRotateModeMouseDown(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y)
{
    context->MoveTo(x, y, view, Standard_True);
    if (!context->HasDetected()) return;

    native->rotatingObject = context->DetectedInteractive();
    if (native->rotatingObject.IsNull()) return;

    native->lastMouseX = x;
    native->lastMouseY = y;
    native->isRotating = true;

    //std::cout << "🎯 Selected object to rotate.\n";
}
void MouseHandler::HandleDefaultMouseDown(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y, bool multipleselect)
{
    context->Activate(TopAbs_SHAPE);
    context->MoveTo(x, y, view, Standard_True);

    if (native->isCircleMode || native->dragStartX == 0) {
        native->dragStartX = x;
        native->dragStartY = y;
    }

    if (context->HasDetected()) {
        Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
        if (detectedIO.IsNull()) {
            std::cout << "No interactive object detected!" << std::endl;
            return;
        }

        Quantity_Color mySelectColor(Quantity_NOC_GREEN);
        context->HighlightStyle(Prs3d_TypeOfHighlight_Selected)->SetColor(mySelectColor);

        auto it = std::find(lastHilightedObjects.begin(), lastHilightedObjects.end(), detectedIO);

        if (it != lastHilightedObjects.end()) {
            context->Unhilight(detectedIO, Standard_False);
            lastHilightedObjects.erase(it);
        }
        else {
            context->AddOrRemoveSelected(detectedIO, Standard_False);
            lastHilightedObjects.push_back(detectedIO);
        }
    }
    else {
        if (multipleselect) {
            native->isDragging = true;
            native->dragStartX = x;
            native->dragStartY = y;
        }
    }
}


gp_Vec ComputeNormal(const TopoDS_Face& face)
{
    BRepAdaptor_Surface surface(face, Standard_True);

    // ✅ Correct way to get bounds for your OCC version
    Standard_Real uMin = surface.FirstUParameter();
    Standard_Real uMax = surface.LastUParameter();
    Standard_Real vMin = surface.FirstVParameter();
    Standard_Real vMax = surface.LastVParameter();

    Standard_Real uMid = (uMin + uMax) / 2.0;
    Standard_Real vMid = (vMin + vMax) / 2.0;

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
/****Parallelly Mate
gp_Trsf ComputeTransformation(const gp_Pnt& p1, const gp_Vec& normal1, const gp_Pnt& p2, const gp_Vec& normal2)
{
    // --- Compute rotation to align normals ---
    gp_Vec v1 = normal1.Normalized();
    gp_Vec v2 = normal2.Normalized();

    gp_Vec rotationAxis = v1.Crossed(v2);
    double sinTheta = rotationAxis.Magnitude();
    double cosTheta = v1.Dot(v2);

    gp_Trsf rotation; // identity by default

    if (sinTheta > 1e-9)
    {
        rotationAxis.Normalize();
        double angle = atan2(sinTheta, cosTheta);
        gp_Ax1 axis(p1, gp_Dir(rotationAxis));
        rotation.SetRotation(axis, angle);
    }

    // --- Compute translation after rotation ---
    gp_Pnt p1Rotated = p1.Transformed(rotation);
    gp_Vec translation(p1Rotated, p2);

    gp_Trsf move;
    move.SetTranslation(translation);

    // Combine rotation + translation
    return move.Multiplied(rotation);
}
*****/
/****Mate the face to same level
gp_Trsf ComputeTransformation(const gp_Pnt& p1, const gp_Vec& normal1,
    const gp_Pnt& p2, const gp_Vec& normal2)
{
    // --- Step 1: Compute rotation to align normals ---
    gp_Vec v1 = normal1.Normalized();
    gp_Vec v2 = normal2.Normalized();

    // Flip normal1 if necessary to make faces mate
    if (v1.Dot(v2) > 0)  // same direction, flip to opposite
        v1.Reverse();

    gp_Trsf rotation; // identity by default
    gp_Vec rotationAxis = v1.Crossed(v2);
    double sinTheta = rotationAxis.Magnitude();
    double cosTheta = v1.Dot(v2);

    if (sinTheta > 1e-9)
    {
        rotationAxis.Normalize();
        double angle = atan2(sinTheta, cosTheta);
        gp_Ax1 axis(p1, gp_Dir(rotationAxis));
        rotation.SetRotation(axis, angle);
    }

    // --- Step 2: Translate face center to target face center ---
    gp_Pnt p1Rotated = p1.Transformed(rotation); // rotate first
    gp_Vec vecToTarget(p1Rotated, p2);

    // Project along target normal to get exact distance
    double distance = vecToTarget.Dot(v2);
    gp_Vec translation = v2 * distance;

    gp_Trsf move;
    move.SetTranslation(translation);

    // Combine rotation + translation
    return move.Multiplied(rotation);
}
*****/
gp_Trsf ComputeFaceToFaceMate(const gp_Pnt& p1, const gp_Vec& n1,
    const gp_Pnt& p2, const gp_Vec& n2)
{
    // STEP 1: Normalize normals
    gp_Vec normal1 = n1;
    gp_Vec normal2 = n2;
    normal1.Normalize();
    normal2.Normalize();

    // STEP 2: Make sure we’ll rotate normal1 to face the *opposite* of normal2
    gp_Vec target = -normal2;

    // STEP 3: Compute rotation axis and angle
    gp_Vec axis = normal1.Crossed(target);
    double dot = normal1.Dot(target);

    gp_Trsf rotation;
    if (axis.Magnitude() < 1e-9)
    {
        // If they are parallel or opposite
        if (dot < 0.9999)  // opposite direction → 180° rotation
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
            // already aligned → identity rotation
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

    // STEP 4: Compute translation after rotation
    gp_Pnt p1_rotated = p1.Transformed(rotation);
    gp_Vec translationVec(p1_rotated, p2);

    gp_Trsf translation;
    translation.SetTranslation(translationVec);

    // STEP 5: Combine rotation then translation
    gp_Trsf total;
    total = translation.Multiplied(rotation);
    return total;
}


void ApplyTransformationToShape(TopoDS_Shape& shape, const gp_Trsf& transform)
{
    BRepBuilderAPI_Transform transformer(shape, transform, Standard_True);
    if (!transformer.IsDone())
    {
        std::cerr << "❌ Transformation failed!" << std::endl;
        return;
    }
    shape = transformer.Shape();
}
void MouseHandler::HandleFaceAlignment(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y)
{
    if (native->isMoveMode || native->isRotateMode)
        return;

    context->MoveTo(x, y, view, Standard_True);
    if (!context->HasDetected())
    {
        std::cout << "No face detected!" << std::endl;
        return;
    }

    Handle(AIS_Shape) aisShape1 = Handle(AIS_Shape)::DownCast(native->movingObject);
    if (aisShape1.IsNull())
        return;
    TopoDS_Shape shape1 = aisShape1->Shape();

    Handle(AIS_Shape) aisShape2 = Handle(AIS_Shape)::DownCast(context->DetectedInteractive());
    if (aisShape2.IsNull())
        return;
    TopoDS_Shape shape2 = aisShape2->Shape();

    TopExp_Explorer exp1(shape1, TopAbs_FACE);
    TopExp_Explorer exp2(shape2, TopAbs_FACE);
    if (!exp1.More() || !exp2.More())
        return;

    TopoDS_Face face1 = TopoDS::Face(exp1.Current());
    TopoDS_Face face2 = TopoDS::Face(exp2.Current());

    // Compute normals
    gp_Vec normal1 = ComputeNormal(face1);
    gp_Vec normal2 = ComputeNormal(face2);

    // Compute centers
    BRepAdaptor_Surface surf1(face1), surf2(face2);

    Standard_Real uMid1 = (surf1.FirstUParameter() + surf1.LastUParameter()) / 2.0;
    Standard_Real vMid1 = (surf1.FirstVParameter() + surf1.LastVParameter()) / 2.0;
    gp_Pnt p1 = surf1.Value(uMid1, vMid1);

    Standard_Real uMid2 = (surf2.FirstUParameter() + surf2.LastUParameter()) / 2.0;
    Standard_Real vMid2 = (surf2.FirstVParameter() + surf2.LastVParameter()) / 2.0;
    gp_Pnt p2 = surf2.Value(uMid2, vMid2);

    // Compute transformation and apply
    gp_Trsf transformation = ComputeFaceToFaceMate(p1, normal1, p2, normal2);
    ApplyTransformationToShape(shape1, transformation);

    aisShape1->Set(shape1);
    context->Redisplay(aisShape1, Standard_False);
    view->Redraw();

    std::cout << "✅ Face alignment complete.\n";
}
void MouseHandler::HandleFaceAlignment(Handle(AIS_InteractiveContext) context,
    Handle(V3d_View) view,
    Handle(AIS_Shape) aisShape1,
    const TopoDS_Face& face1,
    Handle(AIS_Shape) aisShape2,
    const TopoDS_Face& face2)
{
    gp_Vec normal1 = ComputeNormal(face1);
    gp_Vec normal2 = ComputeNormal(face2);

    BRepAdaptor_Surface surf1(face1), surf2(face2);
    Standard_Real uMid1 = (surf1.FirstUParameter() + surf1.LastUParameter()) / 2.0;
    Standard_Real vMid1 = (surf1.FirstVParameter() + surf1.LastVParameter()) / 2.0;
    gp_Pnt p1 = surf1.Value(uMid1, vMid1);

    Standard_Real uMid2 = (surf2.FirstUParameter() + surf2.LastUParameter()) / 2.0;
    Standard_Real vMid2 = (surf2.FirstVParameter() + surf2.LastVParameter()) / 2.0;
    gp_Pnt p2 = surf2.Value(uMid2, vMid2);

    gp_Trsf transformation = ComputeFaceToFaceMate(p1, normal1, p2, normal2);

    TopoDS_Shape shape1 = aisShape1->Shape();
    ApplyTransformationToShape(shape1, transformation);

    aisShape1->Set(shape1);
    context->Redisplay(aisShape1, Standard_False);
    view->Redraw();
}


```

---

# 🍄BONUS CODE to make the face parallel
```cpp

/****Parallelly Mate*****/
gp_Trsf ComputeTransformation(const gp_Pnt& p1, const gp_Vec& normal1, const gp_Pnt& p2, const gp_Vec& normal2)
{
    // --- Compute rotation to align normals ---
    gp_Vec v1 = normal1.Normalized();
    gp_Vec v2 = normal2.Normalized();

    gp_Vec rotationAxis = v1.Crossed(v2);
    double sinTheta = rotationAxis.Magnitude();
    double cosTheta = v1.Dot(v2);

    gp_Trsf rotation; // identity by default

    if (sinTheta > 1e-9)
    {
        rotationAxis.Normalize();
        double angle = atan2(sinTheta, cosTheta);
        gp_Ax1 axis(p1, gp_Dir(rotationAxis));
        rotation.SetRotation(axis, angle);
    }

    // --- Compute translation after rotation ---
    gp_Pnt p1Rotated = p1.Transformed(rotation);
    gp_Vec translation(p1Rotated, p2);

    gp_Trsf move;
    move.SetTranslation(translation);

    // Combine rotation + translation
    return move.Multiplied(rotation);
}


/****Mate the face to same level*****/
gp_Trsf ComputeTransformation(const gp_Pnt& p1, const gp_Vec& normal1,
    const gp_Pnt& p2, const gp_Vec& normal2)
{
    // --- Step 1: Compute rotation to align normals ---
    gp_Vec v1 = normal1.Normalized();
    gp_Vec v2 = normal2.Normalized();

    // Flip normal1 if necessary to make faces mate
    if (v1.Dot(v2) > 0)  // same direction, flip to opposite
        v1.Reverse();

    gp_Trsf rotation; // identity by default
    gp_Vec rotationAxis = v1.Crossed(v2);
    double sinTheta = rotationAxis.Magnitude();
    double cosTheta = v1.Dot(v2);

    if (sinTheta > 1e-9)
    {
        rotationAxis.Normalize();
        double angle = atan2(sinTheta, cosTheta);
        gp_Ax1 axis(p1, gp_Dir(rotationAxis));
        rotation.SetRotation(axis, angle);
    }

    // --- Step 2: Translate face center to target face center ---
    gp_Pnt p1Rotated = p1.Transformed(rotation); // rotate first
    gp_Vec vecToTarget(p1Rotated, p2);

    // Project along target normal to get exact distance
    double distance = vecToTarget.Dot(v2);
    gp_Vec translation = v2 * distance;

    gp_Trsf move;
    move.SetTranslation(translation);

    // Combine rotation + translation
    return move.Multiplied(rotation);
}

```