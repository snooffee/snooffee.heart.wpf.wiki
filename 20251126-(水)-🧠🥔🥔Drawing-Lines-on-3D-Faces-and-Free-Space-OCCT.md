## **Step 1: Set up `NativeViewerHandle.h`**

This struct stores all the **state and temporary data** needed for line drawing.

```cpp
#pragma once
#include <AIS_Shape.hxx>
#include <AIS_Plane.hxx>
#include <gp_Pnt.hxx>
#include <gp_Dir.hxx>
#include <gp_Ax3.hxx>
#include <vector>
#include <TopoDS_Edge.hxx>

struct NativeViewerHandle
{
    // 🔹 Plane and sketching flags
    bool isWorkingPlaneActive = false;           // Is a face selected for sketching
    gp_Ax3 workingPlane;                         // Coordinate system of the face
    Handle(AIS_Plane) workingPlaneVisual;        // Optional visual plane
    Handle(AIS_Shape) workingPlaneAxis;         // Optional UCS indicator

    gp_Pnt dragStartPoint;                       // Start 3D point of current line
    gp_Pnt dragEndPoint;                         // End 3D point of current line
    gp_Pnt planeOrigin;                           // Origin of the detected face
    gp_Dir planeNormal;                           // Normal of the detected face

    bool isPlaneMode = false;                     // True if drawing on a face
    bool isSnapMode = false;                      // Right-click snap to start
    gp_Pnt firstLoopPoint;                        // First point of closed loop
    bool hasFirstLoopPoint = false;               // True if first point is set

    std::vector<TopoDS_Edge> currentLoopTopoEdges;  // Current edges for wire
    std::vector<Handle(AIS_Shape)> currentLoopAISLines; // Visuals for loop
    std::vector<Handle(AIS_Shape)> persistedLines;     // All persisted lines
};
```

✅ **Explanation**:

* `isPlaneMode` decides if we project the mouse on a face.
* `firstLoopPoint` helps **close a loop**.
* `currentLoopTopoEdges` and `currentLoopAISLines` store the topology and visuals **before finalizing a wire**.

---

## **Step 2: Face Detection and Plane Setup**

We need a **plane to project 2D mouse coordinates into 3D**.

```cpp
void PrepareFaceDetection(Handle(AIS_InteractiveContext) context,
                          Handle(V3d_View) view,
                          int x, int y)
{
    context->Deactivate();
    context->Activate(TopAbs_FACE);  // Only detect faces
    context->MoveTo(x, y, view, Standard_True);
}

TopoDS_Shape GetDetectedShapeOrOwner(Handle(AIS_InteractiveContext) context)
{
    TopoDS_Shape subShape = context->DetectedShape();
    if (subShape.IsNull())
    {
        Handle(SelectMgr_EntityOwner) owner = context->DetectedOwner();
        if (!owner.IsNull() && owner->HasSelectable())
            subShape = Handle(AIS_Shape)::DownCast(owner->Selectable())->Shape();
    }
    return subShape;
}

void SetupPlaneForFace(NativeViewerHandle* native,
                       Handle(V3d_View) view,
                       const TopoDS_Face& face,
                       int x, int y)
{
    Handle(Geom_Surface) surf = BRep_Tool::Surface(face);
    Handle(Geom_Plane) plane = Handle(Geom_Plane)::DownCast(surf);
    if (plane.IsNull())
    {
        std::cout << "⚠️ Selected face is not planar!" << std::endl;
        return;
    }
    native->planeOrigin = plane->Location();
    native->planeNormal = plane->Axis().Direction();
    native->dragStartPoint = Get3DPntOnPlane(view, native->planeOrigin, native->planeNormal, x, y);
    native->isPlaneMode = true;
}
```

**Icons/Concepts**:

* 🖱️ Mouse click on face → Detect face → Extract plane
* 🛠️ Plane origin & normal = coordinate system for sketching

---

## **Step 3: Mouse Event Handling**

### **OnMouseDown**

```cpp
void MHandler::OnMouseDown(IntPtr viewerHandlePtr, int x, int y, bool multipleselect)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || !native->view) return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    if (native->isLineMode)
    {
        if (!native->isDragging)
        {
            HandleShapeSelection(native, context, view, x, y);

            if (!native->hasFirstLoopPoint)
            {
                if (native->isPlaneMode)
                    native->firstLoopPoint = Get3DPntOnPlane(view, native->planeOrigin, native->planeNormal, x, y);
                else
                    native->firstLoopPoint = ShapeDrawer::ScreenToWorld(view, x, y);

                native->hasFirstLoopPoint = true;
            }

            native->isDragging = true;
            native->dragStartX = x;
            native->dragStartY = y;
        }
        else
        {
            native->dragEndX = x;
            native->dragEndY = y;

            HandleLineMode(native, context, view, viewerHandlePtr, 0, 0, x, y);
            native->dragStartPoint = Get3DPntOnPlane(view, native->planeOrigin, native->planeNormal, x, y);
        }
        view->Redraw();
    }
}
```

✅ **Explanation**:

* First click → set start point (`dragStartPoint`)
* Right-click → snap and close loop
* `HandleShapeSelection` detects face and sets up plane

---

### **OnMouseMove**

```cpp
void MHandler::OnMouseMove(IntPtr viewerHandlePtr, int x, int y, int h)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->view.IsNull() || native->context.IsNull()) return;

    if (native->isDragging && native->isLineMode)
        DrawLineOverlay(native, native->view, h, x, y);
}
```

---

### **OnMouseUp**

```cpp
void MHandler::OnMouseUp(IntPtr viewerHandlePtr, int x, int y, int h, int w, bool isRight)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;

    if (native->isLineMode)
    {
        if (isRight) native->isSnapMode = true;
        HandleLineMode(native, native->context, native->view, viewerHandlePtr, h, w, x, y);
        native->view->Redraw();
    }
}
```

---

## **Step 4: Line Drawing Logic (`LineDrawer`)**

```cpp
Handle(AIS_Shape) LineDrawer::DrawLine(Handle(V3d_View) view,
                                       System::IntPtr viewerHandlePtr,
                                       double dragStartX, double dragStartY,
                                       double dragEndX, double dragEndY,
                                       int h, int w)
{
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull()) return nullptr;

    gp_Pnt p1 = native->isPlaneMode ? native->dragStartPoint
                                    : ShapeDrawer::ScreenToWorld(view, dragStartX, dragStartY);

    gp_Pnt p2;
    if (native->isPlaneMode)
    {
        p2 = native->isSnapMode && native->hasFirstLoopPoint ? native->firstLoopPoint
                                                             : Get3DPntOnPlane(view, native->planeOrigin, native->planeNormal, dragEndX, dragEndY);
    }
    else
        p2 = ShapeDrawer::ScreenToWorld(view, dragEndX, dragEndY);

    if (p1.IsEqual(p2, 1e-9)) return nullptr;

    LineResult lr = CreateLineWithVisual(native->context, p1, p2);
    PersistLinePair(native, lr);

    if (ShouldCloseLoop(native)) BuildClosedWire(native, native->firstLoopPoint);

    return lr.ais;
}
```

**Icons/Concepts**:

* ✏️ Project mouse to 3D face (or free 3D)
* 🔗 Add edges → store visuals → close wire

---

### **Supporting Functions**

```cpp
LineResult LineDrawer::CreateLineWithVisual(Handle(AIS_InteractiveContext) ctx, const gp_Pnt& p1, const gp_Pnt& p2)
{
    LineResult lr;
    TopoDS_Edge edge = ShapeDrawer::CreateEdgeSafe(p1, p2);
    Handle(AIS_Shape) aisLine = new AIS_Shape(edge);
    aisLine->SetDisplayMode(AIS_WireFrame);

    Quantity_Color white(Quantity_NOC_WHITE);
    Handle(Prs3d_LineAspect) aspect = new Prs3d_LineAspect(white, Aspect_TOL_SOLID, 2.0);
    Handle(Prs3d_Drawer) drawer = aisLine->Attributes();
    drawer->SetWireAspect(aspect);
    aisLine->SetAttributes(drawer);

    ctx->Display(aisLine, Standard_False);
    ctx->Redisplay(aisLine, Standard_False);

    lr.ais = aisLine;
    lr.edge = edge;
    return lr;
}

void LineDrawer::PersistLinePair(NativeViewerHandle* native, const LineResult& lr)
{
    native->currentLoopAISLines.push_back(lr.ais);
    native->persistedLines.push_back(lr.ais);
    native->currentLoopTopoEdges.push_back(lr.edge);
}
```

---

## **Step 5: Closing Wire for Loops**

```cpp
void LineDrawer::BuildClosedWire(NativeViewerHandle* native, const gp_Pnt& firstStartPnt)
{
    if (native->currentLoopTopoEdges.empty()) return;

    BRepBuilderAPI_MakeWire wireBuilder;
    for (auto& e : native->currentLoopTopoEdges) wireBuilder.Add(e);

    if (!wireBuilder.IsDone()) return;

    TopoDS_Wire wire = wireBuilder.Wire();
    Handle(AIS_Shape) aisWire = new AIS_Shape(wire);
    aisWire->SetDisplayMode(AIS_WireFrame);

    Quantity_Color white(Quantity_NOC_WHITE);
    Handle(Prs3d_LineAspect) wireAspect = new Prs3d_LineAspect(white, Aspect_TOL_SOLID, 2.0);
    aisWire->Attributes()->SetWireAspect(wireAspect);

    native->context->Display(aisWire, Standard_True);

    native->persistedLines.clear();
    native->persistedLines.push_back(aisWire);
    native->currentLoopTopoEdges.clear();
    native->currentLoopAISLines.clear();

    native->isSnapMode = false;
    native->hasFirstLoopPoint = false;
}
```

✅ **Explanation**:

* Combines **all line segments** into one **TopoDS_Wire**.
* Removes individual segment visuals → adds final wire visual.
* Resets loop state for next drawing.

---

## **Step 6: Key Notes**

* **Face vs Free Mode**: `isPlaneMode` flag controls whether projection occurs.
* **Snapping**: Right-click triggers `isSnapMode` to close loops.
* **Persistent storage**: Always keep `persistedLines` updated for undo or further operations.
* **Wire creation**: Always use `BRepBuilderAPI_MakeWire` for multi-segment loops.
* **Overlay**: Optional temporary overlays can be drawn during mouse move.

---

### **✅ Summary Diagram**

```
Mouse Click/Drag
       |
       v
+-------------------+
| Detect Face       | <- PrepareFaceDetection
+-------------------+
       |
       v
+-------------------+
| Project to Plane  | <- Get3DPntOnPlane
+-------------------+
       |
       v
+-------------------+
| Draw Edge Visual  | <- CreateLineWithVisual
+-------------------+
       |
       v
+-------------------+
| Persist Edge      | <- PersistLinePair
+-------------------+
       |
       v
+-------------------+
| Close Loop Wire   | <- BuildClosedWire
+-------------------+
```

---

#🍄The code
## MHandler.cpp
```cpp
#include "pch.h"
#include "NativeViewerHandle.h"
#include "MHandler.h"
#include "MHelper.h"
#include "MCursor.h"
#include "ViewHelper.h"
#include "ShapeDrawer.h"
#include "ShapeExtruder.h"
#include "SBOperator.h"
#include "MateHelper.h"
#include <V3d_View.hxx>
#include <AIS_InteractiveContext.hxx>
#include <AIS_Shape.hxx>
#include <AIS_TextLabel.hxx>
#include <BRepBuilderAPI_MakeEdge.hxx>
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
#include <Quantity_Color.hxx>
#include <vector>
#include <TCollection_ExtendedString.hxx>
#include <TopoDS_Shape.hxx>
#include <string>
#include <TopoDS.hxx>
#include <BRep_Tool.hxx>
#include <iostream>
#include <Prs3d_TypeOfHighlight.hxx>
#include <Geom_TrimmedCurve.hxx>
#include <TopExp_Explorer.hxx>
#include <TopAbs_ShapeEnum.hxx>
#include <TopoDS_Vertex.hxx>
#include <cmath> 
#include "LineDrawer.h"
#include "CircleDrawer.h"
#include "Print.h"
#include <BRepAlgoAPI_Section.hxx>
#include <GeomAPI_ProjectPointOnCurve.hxx>
#include <BRepAdaptor_Curve.hxx>
#include <BRepBuilderAPI_MakeWire.hxx>
#include <TopExp.hxx>
#include <TopTools_HSequenceOfShape.hxx>
#include <NCollection_TListIterator.hxx>
#include <BRepBuilderAPI_Transform.hxx>
#include <GC_MakeArcOfCircle.hxx>
#include <AIS_InteractiveObject.hxx>
#include <SelectMgr_EntityOwner.hxx>
#include "ShapeRevolver.h"
#include "GeometryHelper.h"
#include "RevolveHelper.h"
#include <BRepBuilderAPI_MakeVertex.hxx>
#include <BRepBuilderAPI_MakePolygon.hxx>
#include <Geom_Plane.hxx>
#include <Geom_CartesianPoint.hxx>
#include <gp_Pln.hxx>

#using <System.Windows.Forms.dll>
using namespace System;
using namespace System::Windows::Forms;
using namespace DxfOCC;
using namespace MHelper;
using namespace GeometryHelper;
using namespace ViewHelper;
NativeViewerHandle* native;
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
MHandler::MouseMode MHandler::GetCurrentMode()
{
    if (native->isMateAlignmentMode) return MouseMode::MateAlignment;
    if (native->isMoveMode) return MouseMode::Move;
    if (native->isRotateMode) return MouseMode::Rotate;
    return MouseMode::Default;
}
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
void MHandler::StartRotation(IntPtr viewPtr, int x, int y) { 
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); 
    if (view.IsNull()) return;
    view->StartRotation(x, y); 
}
void MHandler::Rotate(IntPtr viewPtr, int x, int y) { 
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); 
    if (view.IsNull()) return;
    view->Rotation(x, y); 
    view->Redraw(); 
}
void MHandler::Pan(IntPtr viewPtr, int dx, int dy) { Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); view->Pan(dx, dy); view->Redraw(); }
void MHandler::Zoom(IntPtr viewPtr, double factor) 
{
    if (!native) return;

    ClearCreateEntity(native);

    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); 
    view->SetZoom(factor); 
    view->Redraw(); 
}
void MHandler::ZoomAt(IntPtr viewPtr, int x, int y, double factor) { Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); view->Place(x, y, factor); view->Redraw(); }
void MHandler::SetMouseControlSettings(IntPtr viewerHandlePtr, MouseControlSettings^ settings)
{
    if (viewerHandlePtr == IntPtr::Zero || settings == nullptr) return;
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;
    native->leftButtonAction = static_cast<int>(settings->LeftButtonAction);
    native->middleButtonAction = static_cast<int>(settings->MiddleButtonAction);
    native->rightButtonAction = static_cast<int>(settings->RightButtonAction);
    native->wheelScrollAction = static_cast<int>(settings->WheelScrollAction);
}
bool MHandler::CheckRayIntersectionWithAxis(const gp_Pnt& origin, const gp_Dir& direction, const std::string& axis)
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
void MHandler::ResetViewToAxis(Handle(V3d_View) view, const std::string& axis)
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
void MHandler::ResetView(IntPtr viewerHandlePtr, int x, int y)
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

void MHandler::OnMouseDown(IntPtr viewerHandlePtr, int x, int y, bool multipleselect)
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
    if (native->isRevolveMode)
    {
        if (!native->isRevolveAxisSet)
        {
            if (RevolveHelper::TrySelectRevolveAxis(native, context))
                return;
            else
                return; // Failed to set axis — abort action
        }
    }
    if (native->isZoomWindowMode)
    {
        native->dragStartX = x;
        native->dragStartY = y;
        native->isDragging = true;
        return;
    }
    if (native->isDrawDimensionMode)
    {
        gp_Pnt clickedPnt = Get3DPntFromScreen(view, x, y);

        if (native->isPickingDimensionFirstPoint)
        {
            native->dimPoint1 = clickedPnt;
            native->isPickingDimensionFirstPoint = false;
        }
        else if (!native->isPlacingDimension)
        {
            native->dimPoint2 = clickedPnt;
            native->isPlacingDimension = true;
        }
        else
        {
            native->dimPosition = clickedPnt;

            // Final placement
            DrawDimensionOverlay(native, view, native->dimPoint1, native->dimPoint2, native->dimPosition, true);

            // Clean up temporary overlay
            if (!native->dimLineTemp.IsNull()) context->Remove(native->dimLineTemp, Standard_False);
            if (!native->dimLabelTemp.IsNull()) context->Remove(native->dimLabelTemp, Standard_False);
            native->dimLineTemp.Nullify();
            native->dimLabelTemp.Nullify();

            native->isDrawDimensionMode = false;
            native->isPickingDimensionFirstPoint = true;
            native->isPlacingDimension = false;
        }

        view->Redraw();
        return;
    }
    // --- shape detection for circle/rect/ellipse (unchanged) ---
    if (native->isCircleMode || native->isRectangleMode || native->isEllipseMode)
    {
        HandleShapeSelection(native, context, view, x, y);
        view->Redraw();
        return;
    }

    // --- special handling for line mode: handle start vs finish ---
    // If we are in line mode we must treat mouse-down as either:
    //  - start (if not already dragging) : run face detection and set dragStartPoint
    //  - finish (if already dragging)    : finalize the segment (do NOT re-run HandleShapeSelection)
    if (native->isLineMode)
    {
        if (!native->isDragging)
        {
            // Start new line segment: detect face and prepare start point
            HandleShapeSelection(native, context, view, x, y);
            

            // ✅ Only set firstLoopPoint if starting a new loop
            if (!native->hasFirstLoopPoint)
            {
                if (native->isPlaneMode) {
                    native->firstLoopPoint = Get3DPntOnPlane(view, native->planeOrigin, native->planeNormal, x, y);
                }
                else {
                    native->firstLoopPoint = ShapeDrawer::ScreenToWorld(view, x, y);
                }
                native->hasFirstLoopPoint = true;
            }

            // Ensure we are in dragging state (HandleShapeSelection sets isDragging for non-line-mode
            // so set it here explicitly for line mode start)
            native->isDragging = true;
            native->dragStartX = x;
            native->dragStartY = y;
            // don't call HandleMouseDownAction — starting only
            return;
        }
        else
        {
            // This click is intended to finalize current segment.
            // Do NOT call HandleShapeSelection (it would overwrite dragStartPoint).
            native->dragEndX = x;
            native->dragEndY = y;
            // Let the existing mouse-up/finalize logic run: call the same finalization you use at MouseUp
            HandleLineMode(native, context, view, viewerHandlePtr, /*h*/ 0, /*w*/ 0, x, y);
            
            native->dragStartPoint = Get3DPntOnPlane(view, native->planeOrigin, native->planeNormal, x, y);
            
            view->Redraw();
            return;
        }
    }

    HandleMouseDownAction(context, view, x, y, multipleselect);
}
void MHandler::OnMouseMove(IntPtr viewerHandlePtr, int x, int y, int h)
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
            DrawLineOverlay(native, view, h, x, y);
        }
        else if (native->isCircleMode)
        {
            DrawCircleOverlay(native, view, h, x, y);
            view->Redraw();
        }
        else if (native->isRectangleMode)
        {
            DrawRectangleOverlay(native, view, h, x, y);
            view->Redraw();
        }
        else if (native->isTrimMode)
        {
            // TODO: Implement trim mode if needed
        }
        else if (native->isBooleanUnionMode || native->isBooleanCutMode || native->isBooleanIntersectMode)
        {
            HighlightHoveredShape(native, x, y, context, view);
        }
        else if (native->isEllipseMode)
        {
            DrawEllipseOverlay(native, view, h, x, y);
            view->Redraw();
        }
        else
        {
            DrawSelectionRectangle(native);
            view->Redraw();
        }
    }
    else if (native->isDrawDimensionMode && native->isPlacingDimension)
    {
        gp_Pnt cursorPnt = Get3DPntFromScreen(view, x, y);

        DrawDimensionOverlay(
            native,
            view,
            native->dimPoint1,
            native->dimPoint2,
            cursorPnt, // cursor determines offset of temporary line & label
            false
        );
        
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
    else if (native->isZoomWindowMode && native->isDragging)
    {
        native->dragEndX = x;
        native->dragEndY = y;
        DrawSelectionRectangle(native);
        view->Redraw();
    }
    else
    {
        UpdateHoverDetection(native, x, y, context, view);
    }
}
void MHandler::OnMouseUp(IntPtr viewerHandlePtr, int x, int y, int h, int w, bool isRight)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    native->dragEndX = x;
    native->dragEndY = y;

    if (native->isLineMode) {

        if (isRight) {
            native->isSnapMode = true;
        }

        HandleLineMode(native,context, view, viewerHandlePtr, h, w, x, y);
        view->Redraw();
        return;
    }
    else if (native->isCircleMode) {
        HandleCircleMode(native, context, view, viewerHandlePtr, h, w, x, y);
        view->Redraw();
        return;
    }
    else if (native->isEllipseMode) {
        HandleEllipseMode(native, context, view, viewerHandlePtr, h, w, x, y);
        view->Redraw();
        return;
    }
    else if (native->isRectangleMode) {
        HandleRectangleMode(native, context, view, viewerHandlePtr, h, w, x, y);
        view->Redraw();
        return;
    }
    else if (native->isTrimMode) {
        HandleTrimMode(native, context);
        view->Redraw();
        return;
    }
    else if (native->isRadiusMode) {
        HandleRadiusMode(native, context);
    }
    else if (native->isExtrudingActive) {
        HandleExtrudingMode(native, context, view);
    }
    else if (native->isBooleanUnionMode || native->isBooleanCutMode || native->isBooleanIntersectMode) {
        HandleBooleanMode(native, context, view, x, y);
        view->Redraw();
        return;
    }
    else if (native->isMoveMode && native->isMoving) {
        native->isMoving = false;
        native->movingObject.Nullify();
    }
    else if (native->isRotateMode && native->isRotating) {
        native->isRotating = false;
        native->rotatingObject.Nullify();
    }
    else if (native->isZoomWindowMode && native->isDragging)
    {
        HandleZoomWindow(native, view);
        return;
    }
    else if (native->isDragging && native->dragEndX != 0) {
        Boolean handle = PerformRectangleSelection(native, context, view, h, w, y);
    }

    if (native->isExtrudeMode)
    {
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
                    }

                    TopoDS_Wire wire = ShapeDrawer::BuildWireFromSelection(picked);
                    if (wire.IsNull())
                    {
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

                    gp_Pnt centroid((xmin + xmax) / 2.0,
                        (ymin + ymax) / 2.0,
                        (zmin + zmax) / 2.0);

                    native->extrudeBasePoint = centroid;

                    // only handle first edge-case like original (others ignored)
                    break;
                }
                else if (shape.ShapeType() == TopAbs_FACE)
                {
                    TopoDS_Face detectedFace = TopoDS::Face(shape);

                    // Extract the wire from the face
                    TopoDS_Wire wire;
                    for (TopExp_Explorer exp(detectedFace, TopAbs_WIRE); exp.More(); exp.Next())
                    {
                        wire = TopoDS::Wire(exp.Current());
                        break; // only handle first wire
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

                    gp_Pnt centroid((xmin + xmax) / 2.0,
                        (ymin + ymax) / 2.0,
                        (zmin + zmax) / 2.0);

                    native->extrudeBasePoint = centroid;

                    //ShapeExtruder::ExtrudeWireAndDisplay(context, wire);
                }
                else if (shape.ShapeType() == TopAbs_WIRE)
                {
                    TopoDS_Wire detectedWire = TopoDS::Wire(shape);
                    //ShapeExtruder::ExtrudeWireAndDisplay(context, detectedWire);

                    native->activeWire = detectedWire;
                    native->isExtrudingActive = true;
                    native->currentExtrudeHeight = 0.0;
                    native->lastMouseY = y;

                    // Compute centroid as base
                    Bnd_Box bbox;
                    BRepBndLib::Add(native->activeWire, bbox);
                    Standard_Real xmin, ymin, zmin, xmax, ymax, zmax;
                    bbox.Get(xmin, ymin, zmin, xmax, ymax, zmax);

                    gp_Pnt centroid((xmin + xmax) / 2.0,
                        (ymin + ymax) / 2.0,
                        (zmin + zmax) / 2.0);

                    native->extrudeBasePoint = centroid;

                    break;
                }
                else
                {
                    std::cout << "Detected shape is not a closed wire!" << std::endl;
                }
            }
        }

    }

    else {
        HandleObjectDetection(context, view, x, y);
    }
    ApplyLocalTransformationToShape(native, context);
    ResetDragState(native);
    ClearRubberBand(native);

    view->Redraw();
}
void MHandler::OnKeyDown(IntPtr viewerHandlePtr, char key){}
void MHandler::OnKeyUp(IntPtr viewerHandlePtr, char key){native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());if (!native) return;HandleKeyMode(native, key);}
void MHandler::HandleMouseDownAction(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y, bool multipleselect)
{
    switch (MHandler::GetCurrentMode())
    {
    case MouseMode::MateAlignment:
        HandleMateModeMouseDown(native,context, view, x, y);
        break;
    case MouseMode::Move:
        HandleMoveModeMouseDown(native,context, view, x, y);
        break;
    case MouseMode::Rotate:
        HandleRotateModeMouseDown(native,context, view, x, y);
        break;
    case MouseMode::Default:
    default:
        HandleDefaultMouseDown(native,context, view, x, y, multipleselect, lastHilightedObjects);
        break;
    }
}
void MHandler::ShowAxisTriad(IntPtr viewerHandlePtr)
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
void MHandler::HideAxisTriad(IntPtr viewerHandlePtr)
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
void MHandler::HandleRevolveMode(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view)
{
    native->isRevolveMode = false;

    if (!native->revolvePreviewShape.IsNull())
        context->Remove(native->revolvePreviewShape, Standard_False);

    double angleDeg = native->currentRevolveAngle;  // User-defined revolve angle
    ShapeRevolver revolver(native);
    revolver.RevolveWireAndDisplayFinal(context, angleDeg);

    view->Redraw();
}
TopoDS_Shape MHandler::PickShapeAtCursor(const Handle(AIS_InteractiveContext)& context,const Handle(V3d_View)& view,int x, int y)
{
    if (context.IsNull())
        return TopoDS_Shape();

    // Step 1: Check if user has already selected shapes in the context
    if (context->HasSelectedShape())
    {
        // Return the first selected shape
        return context->SelectedShape();
    }

    // Step 2: Nothing is selected
    return TopoDS_Shape();
}
TopoDS_Edge MHandler::PickEdgeAtCursor(const Handle(AIS_InteractiveContext)& context,const Handle(V3d_View)& view,int x, int y)
{
    TopoDS_Shape shape = PickShapeAtCursor(context, view, x, y);
    if (shape.IsNull()) return TopoDS_Edge();

    for (TopExp_Explorer exp(shape, TopAbs_EDGE); exp.More(); exp.Next())
    {
        TopoDS_Edge edge = TopoDS::Edge(exp.Current());
        if (!edge.IsNull()) return edge;
    }

    return TopoDS_Edge();
}
TopoDS_Wire MHandler::PickWireAtCursor(const Handle(AIS_InteractiveContext)& context,const Handle(V3d_View)& view,int x, int y)
{
    TopoDS_Shape shape = PickShapeAtCursor(context, view, x, y);
    if (shape.IsNull()) return TopoDS_Wire();

    if (shape.ShapeType() == TopAbs_WIRE) return TopoDS::Wire(shape);

    if (shape.ShapeType() == TopAbs_FACE)
    {
        TopoDS_Face face = TopoDS::Face(shape);
        TopExp_Explorer exp(face, TopAbs_WIRE);
        if (exp.More()) return TopoDS::Wire(exp.Current());
    }

    BRepBuilderAPI_MakeWire mkWire;
    for (TopExp_Explorer exp(shape, TopAbs_EDGE); exp.More(); exp.Next())
        mkWire.Add(TopoDS::Edge(exp.Current()));

    if (mkWire.IsDone()) return mkWire.Wire();

    return TopoDS_Wire();
}

```
## MHelper.cpp
```cpp
#include "pch.h"
#include "MHelper.h"
#include "GeometryHelper.h"
#include "LineDrawer.h"
#include "CircleDrawer.h"
#include "EllipseDrawer.h"
#include "ViewHelper.h"
#include "ShapeDrawer.h"
#include "ShapeExtruder.h"
#include "SBOperator.h"
#include "MateHelper.h"
#include "NativeViewerHandle.h"
#include "TextDrawer.h"
#include "DimensionHelper.h"
#include <TopoDS.hxx>
#include "MCursor.h"
#include "Print.h"
#include <BRepBuilderAPI_Transform.hxx>
#include <BRepBndLib.hxx>
#include <BRepAdaptor_Curve.hxx>
#include <BRepBuilderAPI_MakeEdge.hxx>
#include <BRepBuilderAPI_MakeWire.hxx>
#include "RectangleDrawer.h"
#include <Geom_Plane.hxx>
#include <Geom_Surface.hxx>
#include <BRep_Tool.hxx>
#include <gp_Ax1.hxx>
#include <StdSelect_FaceFilter.hxx>

using namespace DxfOCC;

using namespace GeometryHelper;

using namespace ViewHelper;

using namespace MateHelper;

namespace DxfOCC 
{
   namespace MHelper 
   {
       gp_Pnt Get3DPntOnPlane(const Handle(V3d_View)& view,const gp_Pnt& planeOrigin,const gp_Dir& planeNormal,int xPixel, int yPixel)
       {
           // Screen → eye ray
           Standard_Real xEye, yEye, zEye;
           Standard_Real xDir, yDir, zDir;

           view->Convert(xPixel, yPixel, xEye, yEye, zEye);
           view->Proj(xDir, yDir, zDir);

           gp_Pnt eye(xEye, yEye, zEye);
           gp_Dir dir(gp_Vec(xDir, yDir, zDir));
           gp_Vec l(eye, eye.Translated(dir));

           // Line-plane intersection
           gp_Vec n(planeNormal.X(), planeNormal.Y(), planeNormal.Z());
           gp_Vec eyeToPlane(planeOrigin, eye);

           double denom = n.Dot(l);
           if (fabs(denom) < Precision::Confusion()) return gp_Pnt(); // parallel

           double t = -n.Dot(eyeToPlane) / denom;
           return eye.Translated(l * t);
       }
       gp_Pnt Get3DPntFromScreen(Handle(V3d_View) view, int x, int y)
       {
           Standard_Real X, Y, Z;
           view->Convert(x, y, X, Y, Z);
           return gp_Pnt(X, Y, 0);
       }
       Handle(AIS_Shape) DrawLine(NativeViewerHandle* native, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w)
       {
           return LineDrawer::DrawLine(view, viewerHandlePtr, native->dragStartX, native->dragStartY, native->dragEndX, native->dragEndY, h, w);
       }
       Handle(AIS_Shape) DrawCircle(NativeViewerHandle* native, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w, int x, int y)
       {
           return new AIS_Shape(CircleDrawer::DrawCircle(native, view, viewerHandlePtr, native->dragStartX, native->dragStartY, native->dragEndX, native->dragEndY, h, w, x, y));
       }
       Handle(AIS_Shape) DrawRectangle(NativeViewerHandle* native,Handle(AIS_InteractiveContext) context,Handle(V3d_View) view)
       {
           return RectangleDrawer::DrawRectangle(context, native, view);
       }
       Handle(AIS_Shape) DrawEllipse(NativeViewerHandle* native, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w, int x, int y)
       {
           return new AIS_Shape(EllipseDrawer::DrawEllipse(native, view, viewerHandlePtr, native->dragStartX, native->dragStartY, native->dragEndX, native->dragEndY, h, w, x, y));
       }
       void ResetDragState(NativeViewerHandle* native)
       {
           if (!native) return; // 🛡️ Safety check

           native->isDragging = false;
           native->dragEndX = 0;
       }
       void ClearRubberBand(NativeViewerHandle* native)
       {
           if (!native) return; // 🛡️ Safety check

           if (!native->rubberBandOverlay.IsNull()) {
               native->rubberBandOverlay->Erase();
               native->rubberBandOverlay.Nullify();
               native->rubberBandGroup.Nullify();
           }
       }
       void HandleMoveModeMouseDown(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y)
       {
           context->MoveTo(x, y, view, Standard_True);
           if (!context->HasDetected()) return;

           native->movingObject = context->DetectedInteractive();
           if (native->movingObject.IsNull()) return;

           Standard_Real X, Y, Z;
           view->Convert(x, y, X, Y, Z);
           native->lastMousePoint = gp_Pnt(X, Y, Z);
           native->isMoving = true;
       }
       void HandleRotateModeMouseDown(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y)
       {
           context->MoveTo(x, y, view, Standard_True);
           if (!context->HasDetected()) return;

           native->rotatingObject = context->DetectedInteractive();
           if (native->rotatingObject.IsNull()) return;

           native->lastMouseX = x;
           native->lastMouseY = y;
           native->isRotating = true;
       }
       void HandleDefaultMouseDown(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y, bool multipleselect, std::vector<Handle(AIS_InteractiveObject)>& lastHilightedObjects)
       {
           context->Activate(TopAbs_SHAPE);
           context->MoveTo(x, y, view, Standard_True);


           if (native->isLineMode && !native->hasFirstLoopPoint) {
               native->firstLoopPoint = ShapeDrawer::ScreenToWorld(view, x, y);
               native->hasFirstLoopPoint = true;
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
       void HandleMateModeMouseDown(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y)
       {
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

           TopoDS_Shape subShape = context->DetectedShape();
           if (subShape.IsNull())
           {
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

           if (!native->hasFirstMateSelected)
           {
               native->firstMateShape = detected;
               native->firstMateFace = new TopoDS_Face(clickedFace);
               native->hasFirstMateSelected = true;

               // Remove old highlight if exists
               if (!native->highlightedFace.IsNull())
               {
                   context->Remove(native->highlightedFace, Standard_False);
                   native->highlightedFace.Nullify();
               }

               // Create & show highlight
               native->highlightedFace = CreateHighlightedFace(clickedFace);
               context->Display(native->highlightedFace, Standard_False);

               view->Redraw();
               //std::cout << "✅ First mate face selected & highlighted." << std::endl;
               return;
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

               HandleFaceAlignment(context, view, native->firstMateShape, face1, detected, face2);

               delete native->firstMateFace;
               native->firstMateFace = nullptr;
               native->hasFirstMateSelected = false;

               // Remove highlight
               if (!native->highlightedFace.IsNull())
               {
                   context->Remove(native->highlightedFace, Standard_False);
                   native->highlightedFace.Nullify();
               }
           }

           view->Redraw();
       }
       void HandleLineMode(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w, int x, int y)
       {
           Handle(AIS_Shape) aisLine = DrawLine(native, view, viewerHandlePtr, h, w);
           context->Display(aisLine, Standard_True);
           native->persistedLines.push_back(aisLine);
           native->dragStartX = x;
           native->dragStartY = y;
       }
       void HandleCircleMode(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w, int x, int y)
       {
           Handle(AIS_Shape) aisCircle = DrawCircle(native, view, viewerHandlePtr, h, w, x, y);
           context->Display(aisCircle, Standard_True);
           native->persistedCircles.push_back(aisCircle);
           ClearCreateEntity(native);
       }
       void HandleEllipseMode(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w, int x, int y)
       {
           Handle(AIS_Shape) aisEllipse = DrawEllipse(native, view, viewerHandlePtr, h, w, x, y);
           context->Display(aisEllipse, Standard_True); // Show the ellipse
           native->persistedEllipses.push_back(aisEllipse); // Save the ellipse for later use
           ClearCreateEntity(native); // Reset state if needed (based on your existing methods)
       }
       void HandleRectangleMode(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w, int x, int y)
       {
           Handle(AIS_Shape) aisRect = DrawRectangle(native, context, view);
           if (aisRect.IsNull())
               return;

           context->Display(aisRect, Standard_True);
           native->persistedRectangles.push_back(aisRect);

           ClearCreateEntity(native);
       }
       void HandleTrimMode(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context)
       {
       }
       void HandleRadiusMode(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context)
       {
       }
       void HandleExtrudingMode(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view)
       {
           if (!native->extrudePreviewShape.IsNull())
               context->Remove(native->extrudePreviewShape, Standard_False);

           double finalHeight = native->currentExtrudeHeight;
           ShapeExtruder extruder(native);
           extruder.ExtrudeWireAndDisplayFinal(context, finalHeight);

           view->Redraw();
           ClearCreateEntity(native);
       }
       void HandleBooleanMode(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y)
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

           // 🧩 1️⃣ Bake any existing local transforms into geometry
           ApplyLocalTransformationToAISShape(aisShape1, context);
           ApplyLocalTransformationToAISShape(aisShape2, context);

           TopoDS_Shape shape1 = aisShape1->Shape();
           TopoDS_Shape shape2 = aisShape2->Shape();
           if (shape1.IsNull() || shape2.IsNull()) return;

           bool success;
           TopoDS_Shape resultShape = SBOperator::PerformBooleanOperation(shape1, shape2, native, context, view, success);

           if (native->isBooleanCutMode)
               SBOperator::FinalizeBooleanResult(native, context, view, resultShape,"BCut operation succeeded.","BCut operation failed.", success);
           else if (native->isBooleanUnionMode)
               SBOperator::FinalizeBooleanResult(native, context, view, resultShape,"BUnion operation succeeded.","BUnion operation failed.", success);
           else if (native->isBooleanIntersectMode)
               SBOperator::FinalizeBooleanResult(native, context, view, resultShape,"BIntersect operation succeeded.","BIntersect operation failed.", success);
       }
       void HandleObjectDetection(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y)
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
       void DrawLineOverlay(NativeViewerHandle* native, Handle(V3d_View) view, int height, int mouseX, int mouseY)
       {
           if (native->lineOverlay.IsNull())
               native->lineOverlay = new AIS_OverlayLine();

           if (native->isPlaneMode)
           {
               gp_Pnt endPnt = Get3DPntOnPlane(view, native->planeOrigin, native->planeNormal, mouseX, mouseY);

               native->lineOverlay->SetEndpoints(
                   native->dragStartPoint,
                   endPnt
               );

               native->context->Display(native->lineOverlay, Standard_True);
               return;  
           }


           int startYFlipped = height - native->dragStartY;
           int endYFlipped = height - native->dragEndY;

           native->lineOverlay->SetEndpoints(
               native->dragStartX,
               startYFlipped,
               native->dragEndX,
               endYFlipped);

           native->context->Display(native->lineOverlay, Standard_True);
       }
       void DrawCircleOverlay(NativeViewerHandle* native, Handle(V3d_View) view, int height, int mouseX, int mouseY)
       {
           if (native->circleOverlay.IsNull())
               native->circleOverlay = new AIS_OverlayCircle();

           if (native->isPlaneMode) {
               native->circleOverlay->SetTransformPersistence(nullptr);

               // Step 1: Get 3D point on the plane under current mouse
               gp_Pnt cursor3D = MHelper::Get3DPntOnPlane(
                   view,
                   native->planeOrigin,
                   native->planeNormal,
                   mouseX,
                   mouseY
               );

               // Step 2: Compute radius from drag start point
               gp_Vec radiusVec(native->dragStartPoint, cursor3D);
               double radius = radiusVec.Magnitude();

               // Step 3: Set the circle overlay on the correct plane
               gp_Ax2 circleAxis(native->dragStartPoint, native->planeNormal);
               native->circleOverlay->SetCircle(circleAxis, radius);
           }
           else {
               if (!native->circleOverlay->TransformPersistence())
               {
                   Handle(Graphic3d_TransformPers) trpers = new Graphic3d_TransformPers(Graphic3d_TMF_2d);
                   native->circleOverlay->SetTransformPersistence(trpers);
               }
               double dx = native->dragEndX - native->dragStartX;
               double dy = native->dragEndY - native->dragStartY;
               double radius = std::sqrt(dx * dx + dy * dy);

               int centerYFlipped = height - native->dragStartY;

               native->circleOverlay->SetCircle(
                   gp_Pnt(native->dragStartX, centerYFlipped, 0.0),
                   radius);
           }
           native->context->Display(native->circleOverlay, Standard_True);
       }
       void DrawEllipseOverlay(NativeViewerHandle* native, Handle(V3d_View) view, int height, int mouseX, int mouseY)
       {
           if (native->ellipseOverlay.IsNull())
               native->ellipseOverlay = new AIS_OverlayEllipse();

           if (native->isPlaneMode)
           {
               // --- Plane-based ellipse drawing ---
               gp_Pnt cursor3D = MHelper::Get3DPntOnPlane(
                   view,
                   native->planeOrigin,
                   native->planeNormal,
                   mouseX,
                   mouseY
               );

               gp_Pnt startPnt = native->dragStartPoint;

               gp_Ax2 planeAxis(native->planeOrigin, native->planeNormal);
               gp_Dir uDir = planeAxis.XDirection();
               gp_Dir vDir = planeAxis.YDirection();

               gp_Vec dragVec(startPnt, cursor3D);
               double u = dragVec.Dot(gp_Vec(uDir));
               double v = dragVec.Dot(gp_Vec(vDir));

               double radiusX = std::abs(u) * 0.5;
               double radiusY = std::abs(v) * 0.5;

               gp_Pnt center = startPnt.Translated(
                   gp_Vec(uDir) * (u * 0.5) + gp_Vec(vDir) * (v * 0.5)
               );

               native->ellipseOverlay->SetEllipseOnPlane(center, uDir, vDir, radiusX, radiusY);
           }
           else
           {
               // --- 2D screen fallback ---
               double dx = mouseX - native->dragStartX;
               double dy = mouseY - native->dragStartY;
               double radiusX = std::abs(dx) * 0.5;
               double radiusY = std::abs(dy) * 0.5;

               int centerX = native->dragStartX + dx * 0.5;
               int centerYFlipped = height - (native->dragStartY + dy * 0.5);

               native->ellipseOverlay->SetEllipse(
                   gp_Pnt(centerX, centerYFlipped, 0.0),
                   radiusX,
                   radiusY
               );
           }

           native->context->Display(native->ellipseOverlay, Standard_True);
       }
       void DrawRectangleOverlay(NativeViewerHandle* native, Handle(V3d_View) view, int height, int mouseX, int mouseY)
       {
           if (native->rectangleOverlay.IsNull())
               native->rectangleOverlay = new AIS_OverlayRectangle();

           if (native->isPlaneMode)
           {
               native->rectangleOverlay->SetTransformPersistence(nullptr);

               // 3D point on plane
               gp_Pnt cursor3D = MHelper::Get3DPntOnPlane(
                   view,
                   native->planeOrigin,
                   native->planeNormal,
                   mouseX,
                   mouseY
               );

               gp_Pnt endPnt = cursor3D; // <-- use local variable

               gp_Pnt startPnt = native->dragStartPoint;
               gp_Ax2 planeAxis(native->planeOrigin, native->planeNormal);
               gp_Dir uDir = planeAxis.XDirection();
               gp_Dir vDir = planeAxis.YDirection();

               gp_Vec dragVec(startPnt, cursor3D);
               double u = dragVec.Dot(gp_Vec(uDir));
               double v = dragVec.Dot(gp_Vec(vDir));

               gp_Pnt p1 = startPnt;
               gp_Pnt p2 = startPnt.Translated(gp_Vec(uDir) * u);
               gp_Pnt p3 = startPnt.Translated(gp_Vec(uDir) * u + gp_Vec(vDir) * v);
               gp_Pnt p4 = startPnt.Translated(gp_Vec(vDir) * v);

               native->rectangleOverlay->SetRectangle(p1, p2, p3, p4);
           }
           else
           {
               // 2D screen-space fallback
               int startYFlipped = height - native->dragStartY;
               int endYFlipped = height - native->dragEndY;

               gp_Pnt p1(native->dragStartX, startYFlipped, 0.0);
               gp_Pnt p2(native->dragEndX, endYFlipped, 0.0);

               native->rectangleOverlay->SetRectangle(p1, p2);
           }

           native->context->Display(native->rectangleOverlay, Standard_True);
       }
       void DrawDimensionOverlay(NativeViewerHandle* native, Handle(V3d_View) view, const gp_Pnt& p1, const gp_Pnt& p2, const gp_Pnt& cursor, bool isFinal)
       {
           if (!native || native->context.IsNull() || view.IsNull()) return;
           Handle(AIS_InteractiveContext) context = native->context;

           DimensionHelper::ClearPreviousOverlays(native, context, isFinal);

           gp_Vec edgeVec(p1, p2);
           if (edgeVec.Magnitude() < 1e-6) return; // avoid zero-length edge
           edgeVec.Normalize();

           gp_Vec perpVec(-edgeVec.Y(), edgeVec.X(), 0.0);
           perpVec.Normalize();

           gp_Vec cursorVec(p1, cursor);
           double offset = cursorVec.Dot(perpVec);

           gp_Pnt dimLineP1 = p1.Translated(perpVec * offset);
           gp_Pnt dimLineP2 = p2.Translated(perpVec * offset);

           DimensionHelper::DrawExtensionLine(native, context, p1, dimLineP1, isFinal);
           DimensionHelper::DrawExtensionLine(native, context, p2, dimLineP2, isFinal);
           DimensionHelper::DrawDimensionLine(native, context, dimLineP1, dimLineP2, isFinal);
           DimensionHelper::DrawArrowheads(native, context, dimLineP1, dimLineP2, edgeVec, isFinal);
           DimensionHelper::DrawLabel(native, context, dimLineP1, dimLineP2, p1, p2, edgeVec, isFinal);

           view->Redraw();
       }
       void DrawSelectionRectangle(NativeViewerHandle* native)
       {
           int xMin = std::min(native->dragStartX, native->dragEndX);
           int yMin = std::min(native->dragStartY, native->dragEndY);
           int xMax = std::max(native->dragStartX, native->dragEndX);
           int yMax = std::max(native->dragStartY, native->dragEndY);

           Quantity_Color red(1.0, 0.0, 0.0, Quantity_TOC_RGB);
           MCursor::DrawRubberBandRectangle(native, xMin, yMin, xMax, yMax);
       }
       void HighlightHoveredShape(NativeViewerHandle* native, int x, int y, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view)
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
                   MCursor::SetCustomCursor(native, DxfOCC::CursorType::Crosshair);
               }
           }
           else
           {
               context->Deactivate();
               context->Activate(TopAbs_SHAPE);
               MCursor::SetCustomCursor(native, DxfOCC::CursorType::Default);
           }
       }
       void HandleMove(NativeViewerHandle* native, int x, int y, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view)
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

           // ✅ Use LocalTransformation instead of replacing the shape
           /*gp_Trsf currentTrsf = aisShape->LocalTransformation();
           gp_Trsf moveTrsf;
           moveTrsf.SetTranslation(moveVec);
           gp_Trsf newTrsf = currentTrsf.Multiplied(moveTrsf);
           aisShape->SetLocalTransformation(newTrsf);*/

           context->MoveTo(x, y, view, Standard_True);
           context->Redisplay(aisShape, Standard_False);
           view->Redraw();

           native->lastMousePoint = currentPoint;
       }
       void HandleRotate(NativeViewerHandle* native, int x, int y, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view)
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
           gp_Trsf currentTrsf = aisShape->LocalTransformation();
           gp_Trsf newTrsf = currentTrsf.Multiplied(combinedTrsf);

           TopoDS_Shape oldShape = aisShape->Shape();
           BRepBuilderAPI_Transform trsfBuilder(oldShape, newTrsf, true);
           TopoDS_Shape newShape = trsfBuilder.Shape();
           aisShape->Set(newShape);
           aisShape->SetLocalTransformation(gp_Trsf());

           context->MoveTo(x, y, view, Standard_True);
           context->Redisplay(aisShape, Standard_False);
           view->Redraw();

           native->lastMouseX = x;
           native->lastMouseY = y;
       }
       void HandleExtrude(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int y)
       {
           int dy = y - native->lastMouseY;

           // Determine extrusion height based on plane type
           // World-aligned planes (XY, XZ, YZ)
           auto isWorldAlignedPlane = [](const gp_Dir& n)
               {
                   double dx = Abs(n.Dot(gp::DX()));
                   double dy = Abs(n.Dot(gp::DY()));
                   double dz = Abs(n.Dot(gp::DZ()));
                   return (dx > 0.99 || dy > 0.99 || dz > 0.99);
               };

           //if (isWorldAlignedPlane(native->planeNormal))
           //{
           //    // Simple up/down extrude for world planes
           //    native->currentExtrudeHeight = -dy * 1.0;
           //}
           //else
           //{
           //    // Arbitrary face: extrusion follows mouse Y direction
           //    native->currentExtrudeHeight = dy * 1.0;
           //}
           native->currentExtrudeHeight = -dy * 1.0;

           // Stop if no movement
           if (native->currentExtrudeHeight == 0)
           {
               view->Redraw();
               return;
           }

           // Remove previous preview
           if (!native->extrudePreviewShape.IsNull())
               context->Remove(native->extrudePreviewShape, Standard_False);

           // Rebuild preview
           ShapeExtruder extruder(native);
           extruder.ExtrudeWireAndDisplayPreview(context);

           view->Redraw();
       }
       void HandleZoomWindow(NativeViewerHandle* native, Handle(V3d_View) view)
       {
           if (!native || view.IsNull()) return;

           int x1 = native->dragStartX;
           int y1 = native->dragStartY;
           int x2 = native->dragEndX;
           int y2 = native->dragEndY;
           if (std::abs(x2 - x1) > 5 && std::abs(y2 - y1) > 5)
           {
               int xMin = std::min(x1, x2);
               int yMin = std::min(y1, y2);
               int xMax = std::max(x1, x2);
               int yMax = std::max(y1, y2);

               // Auto-center or add zoom margin
               const int margin = 10;
               xMin = std::max(0, xMin - margin);
               yMin = std::max(0, yMin - margin);
               xMax += margin;
               yMax += margin;

               // Perform zoom window
               //view->WindowFitAll(xMin, yMin, xMax, yMax);
               AnimateZoomWindow(native, view, xMin, yMin, xMax, yMax, 30);

               // First clear overlays before redrawing
               MHelper::ClearRubberBand(native);

               // Redraw view after clearing overlays
               view->Redraw();

               // Finally reset drag state
               MHelper::ResetDragState(native);
           }
       }
       void UpdateHoverDetection(NativeViewerHandle* native,int x, int y,Handle(AIS_InteractiveContext) context,Handle(V3d_View) view)
       {
           if (native == nullptr || context.IsNull() || view.IsNull())
               return;

           if (native->isMateAlignmentMode)
           {
               HandleFaceHover(native, x, y, context, view);
           }
           else
           {
               HandleEdgeHover(native, x, y, context, view);
           }
       }
       void PrepareFaceDetection(Handle(AIS_InteractiveContext) context,Handle(V3d_View) view,int x, int y)
       {
           context->Deactivate();
           context->Activate(TopAbs_FACE); // Only detect faces
           context->MoveTo(x, y, view, Standard_True);
       }
       TopoDS_Shape GetDetectedShapeOrOwner(Handle(AIS_InteractiveContext) context)
       {
           TopoDS_Shape subShape = context->DetectedShape();
           if (subShape.IsNull())
           {
               Handle(SelectMgr_EntityOwner) owner = context->DetectedOwner();
               if (!owner.IsNull() && owner->HasSelectable())
               {
                   subShape = Handle(AIS_Shape)::DownCast(owner->Selectable())->Shape();
               }
           }
           return subShape;
       }
       void SetupPlaneForFace(NativeViewerHandle* native,Handle(V3d_View) view,const TopoDS_Face& face,int x, int y)
       {
           Handle(Geom_Surface) surf = BRep_Tool::Surface(face);
           Handle(Geom_Plane) plane = Handle(Geom_Plane)::DownCast(surf);

           if (plane.IsNull())
           {
               std::cout << "⚠️ Selected face is not planar!" << std::endl;
               return;
           }
           native->planeOrigin = plane->Location();
           native->planeNormal = plane->Axis().Direction();
           native->dragStartPoint = Get3DPntOnPlane(view, native->planeOrigin, native->planeNormal, x, y);
       }
       void HandleDetectedShape(NativeViewerHandle* native,Handle(AIS_InteractiveContext) context,Handle(V3d_View) view,int x, int y)
       {
           Handle(AIS_Shape) detected = Handle(AIS_Shape)::DownCast(context->DetectedInteractive());
           if (detected.IsNull())
           {
               std::cout << "⚠️ No valid shape detected!" << std::endl;
               return;
           }

           TopoDS_Shape subShape = GetDetectedShapeOrOwner(context);
           if (subShape.IsNull() || subShape.ShapeType() != TopAbs_FACE)
           {
               std::cout << "⚠️ No face detected (maybe edge or vertex selected)!" << std::endl;
               return;
           }

           TopoDS_Face clickedFace = TopoDS::Face(subShape);
           SetupPlaneForFace(native, view, clickedFace, x, y);
       }
       void HandleShapeSelection(NativeViewerHandle* native,Handle(AIS_InteractiveContext) context,Handle(V3d_View) view,int mouseX,int mouseY)
       {
           PrepareFaceDetection(context, view, mouseX, mouseY);
           native->isPlaneMode = false;
           if (context->HasDetected())
           {
               Handle(AIS_InteractiveObject) detected = context->DetectedInteractive();
               if (!detected.IsNull())
               {
                   Handle(AIS_Shape) ais = Handle(AIS_Shape)::DownCast(detected);
                   if (!ais.IsNull())
                   {
                       TopoDS_Shape subShape = context->DetectedShape();
                       if (!subShape.IsNull())
                       {
                           Handle(SelectMgr_EntityOwner) owner = context->DetectedOwner();
                           if (!owner.IsNull() && owner->HasSelectable())
                           {
                               subShape = Handle(AIS_Shape)::DownCast(owner->Selectable())->Shape();
                               native->isPlaneMode = true;
                               HandleDetectedShape(native, context, view, mouseX, mouseY);
                               native->dragStartPoint = Get3DPntOnPlane(view, native->planeOrigin, native->planeNormal, mouseX, mouseY);
                           }
                       }
                   }
               }
           }
           if (!native->isLineMode) {
               native->dragStartX = mouseX;
               native->dragStartY = mouseY;
           }
           native->isDragging = true;
       }
   }
}

```
## AIS_OverlayLine.h
```cpp
#pragma once
#include <AIS_InteractiveObject.hxx>
#include <Prs3d_Drawer.hxx>
#include <Graphic3d_ArrayOfSegments.hxx>
#include <Graphic3d_AspectLine3d.hxx>
#include <Select3D_SensitiveSegment.hxx>
#include <SelectMgr_EntityOwner.hxx>
#include <Quantity_Color.hxx>
#include <gp_Pnt.hxx>
#include <Graphic3d_TransformPers.hxx>
#include <Graphic3d_ZLayerId.hxx>
#include <Prs3d_Presentation.hxx>
#include <Standard_Type.hxx>
#include <Prs3d_Root.hxx>
class AIS_OverlayLine : public AIS_InteractiveObject
{
public:

    DEFINE_STANDARD_RTTI_INLINE(AIS_OverlayLine, AIS_InteractiveObject)

        AIS_OverlayLine()
        : myX1(0), myY1(0), myX2(0), myY2(0),
        myP1(gp_Pnt(0, 0, 0)), myP2(gp_Pnt(0, 0, 0)),
        isPlaneMode(false)
    {
        // Draw over all other geometry
        this->SetZLayer(Graphic3d_ZLayerId_TopOSD);

        // Default: 2D overlay mode
        Handle(Graphic3d_TransformPers) trpers =
            new Graphic3d_TransformPers(Graphic3d_TMF_2d);
        this->SetTransformPersistence(trpers);
    }

    // -------------------------------------------------------------------------
    // Set 2D screen endpoints
    // -------------------------------------------------------------------------
    void SetEndpoints(int x1, int y1, int x2, int y2)
    {
        myX1 = x1;
        myY1 = y1;
        myX2 = x2;
        myY2 = y2;
        this->Redisplay(Standard_True);
    }

    // -------------------------------------------------------------------------
    // Set 3D world endpoints (plane mode)
    // -------------------------------------------------------------------------
    void SetEndpoints(const gp_Pnt& p1, const gp_Pnt& p2)
    {
        myP1 = p1;
        myP2 = p2;

        isPlaneMode = true;

        // disable 2D transform persistence for world-space rendering
        this->SetTransformPersistence(nullptr);

        // IMPORTANT: restore 3D world space ZLayer
        this->SetZLayer(Graphic3d_ZLayerId_Default);

        this->Redisplay(Standard_True);
    }

    virtual void Compute(
        const Handle(PrsMgr_PresentationManager3d)& thePM,
        const Handle(Prs3d_Presentation)& thePresentation,
        const Standard_Integer theMode) override
    {
        Handle(Graphic3d_Group) aGroup = Prs3d_Root::CurrentGroup(thePresentation);
        if (aGroup.IsNull())
            return;

        Handle(Graphic3d_ArrayOfSegments) segs = new Graphic3d_ArrayOfSegments(2);

        // 3D mode
        if (isPlaneMode)
        {
            segs->AddVertex(Standard_ShortReal(myP1.X()), Standard_ShortReal(myP1.Y()), Standard_ShortReal(myP1.Z()));
            segs->AddVertex(Standard_ShortReal(myP2.X()), Standard_ShortReal(myP2.Y()), Standard_ShortReal(myP2.Z()));
        }
        // 2D screen overlay mode
        else
        {
            segs->AddVertex(Standard_ShortReal(myX1), Standard_ShortReal(myY1), 0.0f);
            segs->AddVertex(Standard_ShortReal(myX2), Standard_ShortReal(myY2), 0.0f);
        }

        Quantity_Color colLine(Quantity_NOC_RED);
        Handle(Graphic3d_AspectLine3d) asp = new Graphic3d_AspectLine3d(colLine, Aspect_TOL_SOLID, 1.0f);

        aGroup->SetPrimitivesAspect(asp);
        aGroup->AddPrimitiveArray(segs);
    }

    virtual void ComputeSelection(const Handle(SelectMgr_Selection)& theSelection,
        const Standard_Integer theMode) override
    {

        gp_Pnt p1 = isPlaneMode
            ? gp_Pnt((Standard_Real)myP1.X(), (Standard_Real)myP1.Y(), (Standard_Real)myP1.Z())
            : gp_Pnt((Standard_Real)myX1, (Standard_Real)myY1, 0.0);

        gp_Pnt p2 = isPlaneMode
            ? gp_Pnt((Standard_Real)myP2.X(), (Standard_Real)myP2.Y(), (Standard_Real)myP2.Z())
            : gp_Pnt((Standard_Real)myX2, (Standard_Real)myY2, 0.0);

        Handle(SelectMgr_EntityOwner) owner = new SelectMgr_EntityOwner(this);
        Handle(Select3D_SensitiveSegment) sensitiveSegment =
            new Select3D_SensitiveSegment(owner, p1, p2);

        theSelection->Add(sensitiveSegment);
    }

private:
    int myX1, myY1, myX2, myY2; // screen coords
    gp_Pnt myP1, myP2;          // world coords
    bool isPlaneMode;
};

```
## LineDrawer.cpp
```cpp
#include "pch.h"
#include "NativeViewerHandle.h"
#include "LineDrawer.h"
#include "ShapeDrawer.h"
#include "ViewHelper.h"
#include <AIS_InteractiveContext.hxx>
#include <GC_MakeSegment.hxx>
#include <BRepBuilderAPI_MakeEdge.hxx>
#include <V3d_Viewer.hxx>
#include <V3d_View.hxx>
#include <AIS_Shape.hxx>
#include <TopoDS_Edge.hxx>
#include <BRepAlgoAPI_Section.hxx>
#include <Font_BRepTextBuilder.hxx>
#include <BRepBuilderAPI_MakeWire.hxx>
#include <BRep_Tool.hxx>
#include <TopExp.hxx>
#include <TopoDS.hxx>
#include <Prs3d_Drawer.hxx>
#include <Prs3d_LineAspect.hxx>
#include <Quantity_Color.hxx>
#include <iostream>
#include "MHelper.h"
#include <BRepBuilderAPI_MakeFace.hxx>
using namespace DxfOCC::MHelper;
using namespace DxfOCC;
using namespace ViewHelper;
array<int>^ LineDrawer::DrawLineBatch(System::IntPtr viewerHandlePtr,array<double>^ x1, array<double>^ y1, array<double>^ z1,array<double>^ x2, array<double>^ y2, array<double>^ z2,array<System::String^>^ lineTypes,array<int>^ r, array<int>^ g, array<int>^ b,array<double>^ transparency)
{
    if (viewerHandlePtr == System::IntPtr::Zero)
        return gcnew array<int>(0);

    /*AIS_InteractiveContext* rawCtx =
        static_cast<AIS_InteractiveContext*>(ctxPtr.ToPointer());
    if (!rawCtx)
        return gcnew array<int>(0);

    Handle(AIS_InteractiveContext) ctx(rawCtx);*/

    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());

    if (!native || native->context.IsNull())
        return gcnew array<int>(0);

    Handle(AIS_InteractiveContext) ctx = native->context;


    int n = x1->Length;
    auto ids = gcnew array<int>(n);

    for (int i = 0; i < n; ++i)
    {
        /*gp_Pnt p1(x1[i], y1[i], z1[i]);
        gp_Pnt p2(x2[i], y2[i], z2[i]);*/
        gp_Pnt p1(x1[i], y1[i], 0);
        gp_Pnt p2(x2[i], y2[i], 0);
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


        /*if (transparency != nullptr && i < transparency->Length)
            ctx->SetTransparency(aisLine, transparency[i], Standard_False);*/

        //ctx->Activate(aisLine);

        ids[i] = (int)aisLine.get(); // track pointer as ID

        native->persistedLines.push_back(aisLine);
    }

    ctx->UpdateCurrentViewer();
    return ids;
}
System::IntPtr LineDrawer::MakeLine(double x1, double y1, double z1, double x2, double y2, double z2)
{
    gp_Pnt p1(x1, y1, z1), p2(x2, y2, z2);
    Handle(AIS_Shape) shape = new AIS_Shape(BRepBuilderAPI_MakeEdge(p1, p2));
    return System::IntPtr(shape.get());
}

    // returns a 3D point either from plane projection or screen->world
    gp_Pnt GetPointOnPlaneSafe(NativeViewerHandle* native, Handle(V3d_View) view, int mouseX, int mouseY)
    {
        if (!native->isPlaneMode)
            return ShapeDrawer::ScreenToWorld(view, mouseX, mouseY);

        return Get3DPntOnPlane(view, native->planeOrigin, native->planeNormal, mouseX, mouseY);
    }

    void ResolveLineEndpoints(
        NativeViewerHandle* native,
        Handle(V3d_View) view,
        int dragStartX, int dragStartY,
        int dragEndX, int dragEndY,
        gp_Pnt& outStart, gp_Pnt& outEnd)
    {
        if (native->isPlaneMode)
        {
            outStart = native->dragStartPoint;
            if (native->isSnapMode && native->hasFirstLoopPoint)
                outEnd = native->firstLoopPoint;
            else
                outEnd = GetPointOnPlaneSafe(native, view, dragEndX, dragEndY);
        }
        else
        {
            outStart = ShapeDrawer::ScreenToWorld(view, dragStartX, dragStartY);
            outEnd = ShapeDrawer::ScreenToWorld(view, dragEndX, dragEndY);
        }
    }

    bool ShouldCloseLoop(NativeViewerHandle* native)
    {
        return native->isSnapMode && native->hasFirstLoopPoint;
    }

    LineResult MakeEdgeVisual(Handle(AIS_InteractiveContext) ctx, const gp_Pnt& a, const gp_Pnt& b)
    {
        LineResult lr;
        TopoDS_Edge edge;
        try {
            edge = ShapeDrawer::CreateEdgeSafe(a, b);
        }
        catch (...) {
            BRepBuilderAPI_MakeEdge me(a, b);
            edge = me.Edge();
        }

        Handle(AIS_Shape) aisLine = new AIS_Shape(edge);
        aisLine->SetDisplayMode(AIS_WireFrame);

        Quantity_Color white(Quantity_NOC_WHITE);
        Handle(Prs3d_LineAspect) aspect = new Prs3d_LineAspect(white, Aspect_TOL_SOLID, 2.0);
        Handle(Prs3d_Drawer) drawer = aisLine->Attributes();
        drawer->SetWireAspect(aspect);
        aisLine->SetAttributes(drawer);

        ctx->Display(aisLine, Standard_False);
        ctx->Redisplay(aisLine, Standard_False);

        lr.ais = aisLine;
        lr.edge = edge;
        return lr;
    }

    void PersistSegment(NativeViewerHandle* native, const LineResult& lr)
    {
        if (lr.ais.IsNull()) return;

        native->currentLoopAISLines.push_back(lr.ais);
        native->persistedLines.push_back(lr.ais);
        native->currentLoopTopoEdges.push_back(lr.edge);

        if (native->isPlaneMode)
        {
            gp_Pnt last = BRep_Tool::Pnt(TopExp::LastVertex(lr.edge));
            native->dragStartPoint = last;
        }
    }

    TopoDS_Face BuildFaceFromEdges(const std::vector<TopoDS_Edge>& edges)
    {
        if (edges.empty()) return TopoDS_Face();

        BRepBuilderAPI_MakeWire wireBuilder;
        for (const auto& e : edges) wireBuilder.Add(e);
        if (!wireBuilder.IsDone()) return TopoDS_Face();

        TopoDS_Wire wire = wireBuilder.Wire();
        BRepBuilderAPI_MakeFace faceBuilder(wire);
        if (!faceBuilder.IsDone()) return TopoDS_Face();

        return faceBuilder.Face();
    }

    Handle(AIS_Shape) CreateAndShowFace(NativeViewerHandle* native, const TopoDS_Face& face)
    {
        if (face.IsNull()) return nullptr;

        Handle(AIS_Shape) aisFace = new AIS_Shape(face);
        aisFace->SetColor(Quantity_NOC_RED);
        aisFace->SetTransparency(0.2);
        native->context->Display(aisFace, Standard_True);

        for (auto& seg : native->currentLoopAISLines)
            if (!seg.IsNull()) native->context->Remove(seg, Standard_False);

        native->currentLoopAISLines.clear();
        native->currentLoopTopoEdges.clear();

        native->persistedLines.clear();
        native->persistedLines.push_back(aisFace);

        native->isSnapMode = false;
        native->hasFirstLoopPoint = false;
        return aisFace;
    }

    void BuildClosedWireAndReplaceVisuals(NativeViewerHandle* native, const std::vector<TopoDS_Edge>& orderedEdges)
    {
        if (orderedEdges.empty()) return;

        BRepBuilderAPI_MakeWire wireBuilder;
        for (const auto& e : orderedEdges) wireBuilder.Add(e);
        if (!wireBuilder.IsDone()) return;

        TopoDS_Wire wire = wireBuilder.Wire();
        for (auto& aisSeg : native->currentLoopAISLines)
            if (!aisSeg.IsNull()) native->context->Remove(aisSeg, Standard_False);

        Handle(AIS_Shape) aisWire = new AIS_Shape(wire);
        aisWire->SetDisplayMode(AIS_WireFrame);

        Quantity_Color white(Quantity_NOC_WHITE);
        Handle(Prs3d_LineAspect) wireAspect = new Prs3d_LineAspect(white, Aspect_TOL_SOLID, 2.0);
        Handle(Prs3d_Drawer) wireDrawer = aisWire->Attributes();
        wireDrawer->SetWireAspect(wireAspect);
        aisWire->SetAttributes(wireDrawer);

        native->context->Display(aisWire, Standard_True);

        native->persistedLines.clear();
        native->persistedLines.push_back(aisWire);

        native->currentLoopTopoEdges.clear();

        native->isSnapMode = false;
        native->hasFirstLoopPoint = false;
        ClearCreateEntity(native);
    }

    // simple greedy ordering (best-effort)
    std::vector<TopoDS_Edge> OrderEdgesFromStart(const std::vector<TopoDS_Edge>& edges, const gp_Pnt& startPnt)
    {
        std::vector<TopoDS_Edge> ordered;
        if (edges.empty()) return ordered;

        double tol = 1e-6;
        ordered.reserve(edges.size());
        std::vector<bool> used(edges.size(), false);
        gp_Pnt last = startPnt;

        for (size_t pass = 0; pass < edges.size(); ++pass)
        {
            bool found = false;
            for (size_t i = 0; i < edges.size(); ++i)
            {
                if (used[i]) continue;
                TopoDS_Edge e = edges[i];
                gp_Pnt s = BRep_Tool::Pnt(TopExp::FirstVertex(e));
                gp_Pnt t = BRep_Tool::Pnt(TopExp::LastVertex(e));

                if (s.IsEqual(last, tol))
                {
                    ordered.push_back(e);
                    last = t;
                    used[i] = true;
                    found = true;
                    break;
                }
                if (t.IsEqual(last, tol))
                {
                    TopoDS_Edge rev = TopoDS::Edge(e.Reversed());
                    ordered.push_back(rev);
                    last = BRep_Tool::Pnt(TopExp::LastVertex(rev));
                    used[i] = true;
                    found = true;
                    break;
                }
            }
            if (!found) break;
        }

        for (size_t i = 0; i < edges.size(); ++i) if (!used[i]) ordered.push_back(edges[i]);

        if (!ordered.empty())
        {
            gp_Pnt lastEndpoint = BRep_Tool::Pnt(TopExp::LastVertex(ordered.back()));
            if (!lastEndpoint.IsEqual(startPnt, 1e-6))
            {
                TopoDS_Edge closing = ShapeDrawer::CreateEdgeSafe(lastEndpoint, startPnt);
                ordered.push_back(closing);
            }
        }

        return ordered;
    }

Handle(AIS_Shape) LineDrawer::DrawLine(
    Handle(V3d_View) view,
    System::IntPtr viewerHandlePtr,
    double dragStartX,
    double dragStartY,
    double dragEndX,
    double dragEndY,
    int h,
    int w)
{
    if (viewerHandlePtr == System::IntPtr::Zero) return nullptr;

    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull()) return nullptr;

    gp_Pnt start, end;
    ResolveLineEndpoints(native, view, (int)dragStartX, (int)dragStartY, (int)dragEndX, (int)dragEndY, start, end);
    if (start.IsEqual(end, 1e-9)) return nullptr;

    Handle(AIS_InteractiveContext) ctx = native->context;
    LineResult lr = MakeEdgeVisual(ctx, start, end);
    PersistSegment(native, lr);

    if (ShouldCloseLoop(native))
    {
        if (native->isPlaneMode)
        {
            TopoDS_Face face = BuildFaceFromEdges(native->currentLoopTopoEdges);
            native->currentLoopTopoEdges.clear();
            native->isSnapMode = false;
            native->hasFirstLoopPoint = false;
            ClearCreateEntity(native);
            return CreateAndShowFace(native, face);
        }
        else
        {
            auto ordered = OrderEdgesFromStart(native->currentLoopTopoEdges, native->firstLoopPoint);
            BuildClosedWireAndReplaceVisuals(native, ordered);
            return lr.ais;
        }
    }

    return lr.ais;
}


```