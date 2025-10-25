# 🛠️ Step-by-Step Tutorial for Boolean Operations with OpenCascade


## 1️⃣ Setup `NativeViewerHandle.h`

This structure holds your interactive context state and flags to track Boolean operation modes.

```cpp
// NativeViewerHandle.h
#pragma once

#include <AIS_InteractiveObject.hxx>
#include <vector>

struct NativeViewerHandle
{
    std::vector<Handle(AIS_InteractiveObject)> selectedShapes;  // Selected shapes for Boolean ops

    // Flags to specify which Boolean operation is active
    bool isBooleanUnionMode = false;      // 🟢 Union
    bool isBooleanCutMode = false;        // ✂️ Cut / Subtraction
    bool isBooleanIntersectMode = false;  // ⚙️ Intersection

    // Other members like context, view, overlays, etc.
    Handle(AIS_InteractiveContext) context;
    Handle(V3d_View) view;

    Handle(AIS_InteractiveObject) lineOverlay;
    Handle(AIS_InteractiveObject) circleOverlay;

    // Example extra container for persistent shapes (result)
    std::vector<Handle(AIS_Shape)> persistedExtrusions;

    // Dragging state for mouse interaction
    bool isDragging = false;
    int dragEndX = 0;
    int dragEndY = 0;

    // ... add more fields as needed
};
```

---

## 2️⃣ Create `ShapeBooleanOperator` to encapsulate Boolean logic

This class performs the core Boolean operations: **Union**, **Cut**, and **Intersect**.

### `ShapeBooleanOperator.h`

```cpp
#pragma once

// --- OpenCascade Includes ---
#include <TopoDS_Shape.hxx>
#include <AIS_Shape.hxx>
#include <AIS_InteractiveContext.hxx>
#include <BRepAlgoAPI_Fuse.hxx>       // Union
#include <BRepAlgoAPI_Cut.hxx>        // Subtraction
#include <BRepAlgoAPI_Common.hxx>     // Intersection
#include <iostream>
#include "NativeViewerHandle.h"

// ---------------------------------------------------------------------------
// 🧠 CLASS: ShapeBooleanOperator
// ---------------------------------------------------------------------------
// Encapsulates Boolean operations (Union, Cut, Intersect)
// ---------------------------------------------------------------------------
class ShapeBooleanOperator
{
public:
    explicit ShapeBooleanOperator(NativeViewerHandle* nativeHandle);

    bool Fuse(const Handle(AIS_InteractiveContext)& context,
              const TopoDS_Shape& shapeA,
              const TopoDS_Shape& shapeB);

    bool Cut(const Handle(AIS_InteractiveContext)& context,
             const TopoDS_Shape& shapeA,
             const TopoDS_Shape& shapeB);

    bool Common(const Handle(AIS_InteractiveContext)& context,
                const TopoDS_Shape& shapeA,
                const TopoDS_Shape& shapeB);

private:
    NativeViewerHandle* native;
};
```

### `ShapeBooleanOperator.cpp`

```cpp
#include "ShapeBooleanOperator.h"

using namespace OCCBridge;  // or your namespace

// Constructor
ShapeBooleanOperator::ShapeBooleanOperator(NativeViewerHandle* nativeHandle)
    : native(nativeHandle)
{
}

// ---------------------------------------------------------------------------
// 🧱 Union (A + B)
// ---------------------------------------------------------------------------
bool ShapeBooleanOperator::Fuse(const Handle(AIS_InteractiveContext)& context,
                               const TopoDS_Shape& shapeA,
                               const TopoDS_Shape& shapeB)
{
    std::cout << "Performing Boolean Fuse (Union)..." << std::endl;

    BRepAlgoAPI_Fuse fuseOp(shapeA, shapeB);
    fuseOp.Build();
    if (!fuseOp.IsDone())
    {
        std::cout << "❌ Boolean Fuse failed!" << std::endl;
        return false;
    }

    TopoDS_Shape result = fuseOp.Shape();

    Handle(AIS_Shape) aisResult = new AIS_Shape(result);
    aisResult->SetColor(Quantity_NOC_GREEN);  // 🎨 Green for Union
    aisResult->SetDisplayMode(AIS_Shaded);

    context->Display(aisResult, Standard_True);
    native->persistedExtrusions.push_back(aisResult);

    std::cout << "✅ Fuse completed successfully.\n";
    return true;
}

// ---------------------------------------------------------------------------
// ✂️ Subtraction (A - B)
// ---------------------------------------------------------------------------
bool ShapeBooleanOperator::Cut(const Handle(AIS_InteractiveContext)& context,
                               const TopoDS_Shape& shapeA,
                               const TopoDS_Shape& shapeB)
{
    std::cout << "Performing Boolean Cut (Subtraction)..." << std::endl;

    BRepAlgoAPI_Cut cutOp(shapeA, shapeB);
    cutOp.Build();
    if (!cutOp.IsDone())
    {
        std::cout << "❌ Boolean Cut failed!" << std::endl;
        return false;
    }

    TopoDS_Shape result = cutOp.Shape();

    Handle(AIS_Shape) aisResult = new AIS_Shape(result);
    aisResult->SetColor(Quantity_NOC_RED);  // 🎨 Red for Subtraction
    aisResult->SetDisplayMode(AIS_Shaded);

    context->Display(aisResult, Standard_True);
    native->persistedExtrusions.push_back(aisResult);

    std::cout << "✅ Cut completed successfully.\n";
    return true;
}

// ---------------------------------------------------------------------------
// ⚙️ Intersection (A ∩ B)
// ---------------------------------------------------------------------------
bool ShapeBooleanOperator::Common(const Handle(AIS_InteractiveContext)& context,
                                 const TopoDS_Shape& shapeA,
                                 const TopoDS_Shape& shapeB)
{
    std::cout << "Performing Boolean Common (Intersection)..." << std::endl;

    BRepAlgoAPI_Common commonOp(shapeA, shapeB);
    commonOp.Build();
    if (!commonOp.IsDone())
    {
        std::cout << "❌ Boolean Common failed!" << std::endl;
        return false;
    }

    TopoDS_Shape result = commonOp.Shape();

    Handle(AIS_Shape) aisResult = new AIS_Shape(result);
    aisResult->SetColor(Quantity_NOC_YELLOW);  // 🎨 Yellow for intersection
    aisResult->SetDisplayMode(AIS_Shaded);

    context->Display(aisResult, Standard_True);
    native->persistedExtrusions.push_back(aisResult);

    std::cout << "✅ Common completed successfully.\n";
    return true;
}
```

---

## 3️⃣ Handling Mouse Input and Triggering Operations (`MouseHandler`)

Your mouse handlers are responsible for selecting shapes, toggling modes, and executing Boolean operations based on user input.

### `MouseHandler.h`

```cpp
#pragma once
#include <string>

class MouseHandler
{
public:
    static void OnBooleanOperation(void* viewerHandlePtr, const std::string& operationType);
    static void OnMouseMove(void* viewerHandlePtr, int x, int y, int h);
    static void OnMouseUp(void* viewerHandlePtr, int x, int y, int h, int w);
};
```

### `MouseHandler.cpp`

```cpp
#include "MouseHandler.h"
#include "ShapeBooleanOperator.h"
#include "NativeViewerHandle.h"
#include <AIS_InteractiveContext.hxx>
#include <AIS_Shape.hxx>
#include <iostream>
#include <algorithm>

// Helper to finalize and display the boolean result (optional, from your previous code)
void FinalizeBooleanResult(
    NativeViewerHandle* native,
    const Handle(AIS_InteractiveContext)& context,
    const Handle(V3d_View)& view,
    const TopoDS_Shape& resultShape,
    const char* successMsg,
    const char* failMsg,
    bool success)
{
    if (success) {
        Handle(AIS_Shape) aisResult = new AIS_Shape(resultShape);

        for (auto& selectedObj : native->selectedShapes) {
            context->Remove(selectedObj, Standard_False);
        }
        native->selectedShapes.clear();

        if (!native->lineOverlay.IsNull()) {
            context->Remove(native->lineOverlay, Standard_False);
            native->lineOverlay.Nullify();
        }
        if (!native->circleOverlay.IsNull()) {
            context->Remove(native->circleOverlay, Standard_False);
            native->circleOverlay.Nullify();
        }

        // Your method to clear markers/overlays
        ViewHelper::ClearCenterMarker(native);

        aisResult->SetColor(Quantity_NOC_ORANGE);
        aisResult->SetDisplayMode(AIS_Shaded);
        context->Display(aisResult, Standard_True);

        view->Redraw();

        std::cout << successMsg << std::endl;
    }
    else {
        std::cout << failMsg << std::endl;
    }
}

// Boolean operation handler
void MouseHandler::OnBooleanOperation(void* viewerHandlePtr, const std::string& operationType)
{
    auto* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr);
    if (!native || native->context.IsNull())
        return;

    Handle(AIS_InteractiveContext) context = native->context;

    // Collect exactly two selected solids
    std::vector<TopoDS_Shape> selectedShapes;

    for (context->InitSelected(); context->MoreSelected(); context->NextSelected())
    {
        Handle(AIS_InteractiveObject) obj = context->SelectedInteractive();
        Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(obj);
        if (!aisShape.IsNull())
        {
            TopoDS_Shape shape = aisShape->Shape();
            if (!shape.IsNull() && (shape.ShapeType() == TopAbs_SOLID || shape.ShapeType() == TopAbs_COMPOUND))
                selectedShapes.push_back(shape);
        }
    }

    if (selectedShapes.size() != 2)
    {
        std::cout << "⚠️ Please select exactly TWO solids." << std::endl;
        return;
    }

    // Perform Boolean operation
    ShapeBooleanOperator booleaner(native);

    bool success = false;
    if (operationType == "union")
        success = booleaner.Fuse(context, selectedShapes[0], selectedShapes[1]);
    else if (operationType == "cut")
        success = booleaner.Cut(context, selectedShapes[0], selectedShapes[1]);
    else if (operationType == "intersect")
        success = booleaner.Common(context, selectedShapes[0], selectedShapes[1]);
    else
        std::cout << "⚠️ Unknown Boolean operation type!" << std::endl;

    if(success)
        context->ClearSelected(Standard_True);
}

// Example OnMouseUp: toggles shape selection and triggers Boolean when 2 selected
void MouseHandler::OnMouseUp(void* viewerHandlePtr, int x, int y, int h, int w)
{
    auto* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr);
    if (!native || native->context.IsNull() || native->view.IsNull())
        return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    if (!(native->isBooleanUnionMode || native->isBooleanCutMode || native->isBooleanIntersectMode))
        return;

    native->isDragging = false;

    context
```


->Activate(TopAbs_SHAPE);
context->MoveTo(x, y, view, Standard_True);

```
if (!context->HasDetected())
    return;

Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
if (detectedIO.IsNull())
    return;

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

if (native->selectedShapes.size() != 2)
    return;

Handle(AIS_Shape) aisShape1 = Handle(AIS_Shape)::DownCast(native->selectedShapes[0]);
Handle(AIS_Shape) aisShape2 = Handle(AIS_Shape)::DownCast(native->selectedShapes[1]);

if (aisShape1.IsNull() || aisShape2.IsNull())
    return;

TopoDS_Shape shape1 = aisShape1->Shape();
TopoDS_Shape shape2 = aisShape2->Shape();

if (shape1.IsNull() || shape2.IsNull())
    return;

bool success = false;
TopoDS_Shape resultShape;

if (native->isBooleanCutMode)
{
    BRepAlgoAPI_Cut cutOp(shape1, shape2);
    cutOp.Build();
    success = cutOp.IsDone();
    if (success)
        resultShape = cutOp.Shape();
}
else if (native->isBooleanUnionMode)
{
    BRepAlgoAPI_Fuse fuseOp(shape1, shape2);
    fuseOp.Build();
    success = fuseOp.IsDone();
    if (success)
        resultShape = fuseOp.Shape();
}
else if (native->isBooleanIntersectMode)
{
    BRepAlgoAPI_Common commonOp(shape1, shape2);
    commonOp.Build();
    success = commonOp.IsDone();
    if (success)
        resultShape = commonOp.Shape();
}

if (native->isBooleanCutMode)
    FinalizeBooleanResult(native, context, view, resultShape,
                          "Boolean Cut operation succeeded.",
                          "Boolean Cut operation failed.", success);
else if (native->isBooleanUnionMode)
    FinalizeBooleanResult(native, context, view, resultShape,
                          "Boolean Union operation succeeded.",
                          "Boolean Union operation failed.", success);
else if (native->isBooleanIntersectMode)
    FinalizeBooleanResult(native, context, view, resultShape,
                          "Boolean Intersect operation succeeded.",
                          "Boolean Intersect operation failed.", success);


}

```

---

## 4️⃣ Setup UI / Input to Toggle Boolean Modes

- Add UI buttons or hotkeys in your application to toggle **`isBooleanUnionMode`**, **`isBooleanCutMode`**, **`isBooleanIntersectMode`** flags inside `NativeViewerHandle`.
- When a Boolean mode is active, mouse selection is enabled to pick exactly two solids for the operation.
- After selecting two solids, your mouse handlers will trigger the Boolean operation automatically.

---

## 5️⃣ Summary of Visual Feedback & Interaction Flow

| Step                        | Description                                                         | Icon          |
|-----------------------------|---------------------------------------------------------------------|---------------|
| Select 2 solids             | User clicks to select exactly two solids in the viewer              | ✋🖱️           |
| Activate Boolean Mode       | User activates union/cut/intersect mode                             | 🎛️            |
| Perform Operation           | Code runs Boolean operation (`Fuse` / `Cut` / `Common`)             | ⚙️            |
| Display Result              | Result shape is shown with color: green (union), red (cut), yellow (intersect) | 🎨            |
| Clear Old Selection         | Old selected shapes removed from view                               | 🧹            |

---

# ✅ Full Integration Checklist:

- [x] Define `NativeViewerHandle` with selection and mode flags.
- [x] Implement `ShapeBooleanOperator` class with methods: `Fuse`, `Cut`, `Common`.
- [x] Implement mouse event handlers for selecting shapes and triggering operations.
- [x] Integrate mode toggling UI or hotkeys to set `isBooleanUnionMode`, etc.
- [x] Provide visual feedback with color and shading on result shapes.
- [x] Manage overlays and clear selections after operation.
- [x] Properly handle error states and user warnings (e.g., if selection count ≠ 2).

---

#🥔Code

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

        // ------------------ Camera / Mouse ------------------
        static void StartRotation(IntPtr viewPtr, int x, int y);
        static void Rotate(IntPtr viewPtr, int x, int y);
        static void Pan(IntPtr viewPtr, int dx, int dy);
        static void Zoom(IntPtr viewPtr, double factor);
        static void ZoomAt(IntPtr viewPtr, int x, int y, double factor);

        static void SetMouseControlSettings(IntPtr viewerHandlePtr, MouseControlSettings^ settings);

        static void OnMouseDown(IntPtr viewerHandlePtr, int x, int y, bool multipleselect);
        static void OnMouseMove(IntPtr viewerHandlePtr, int x, int y, int h);
        static void OnMouseUp(IntPtr viewerHandlePtr, int x, int y, int h, int w);

        // ------------------ Axis Triad ------------------
        static void ShowAxisTriad(IntPtr viewerHandlePtr);
        static void HideAxisTriad(IntPtr viewerHandlePtr);
        
        static void ResetViewToAxis(Handle(V3d_View) view, const std::string& axis);
        static bool CheckRayIntersectionWithAxis(const gp_Pnt& origin, const gp_Dir& direction, const std::string& axis);

        static void ResetView(IntPtr viewerHandlePtr, int x, int y);
        static void OnKeyDown(IntPtr viewerHandlePtr, char key);
        static void OnKeyUp(IntPtr viewerHandlePtr, char key);

        static void PerformRectangleSelection(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int h, int w, int y);
        
        static void OnBooleanOperation(IntPtr viewerHandlePtr, std::string operationType);
        
        static void HandleObjectDetection(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y);
        static void ResetDragState();
        static void ClearRubberBand();
        
        static Handle(AIS_Shape) DrawLine(Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w);
        static Handle(AIS_Shape) DrawCircle(Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w);
        
        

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
#using <System.Windows.Forms.dll>

using namespace System;
using namespace System::Windows::Forms;
using namespace OCCBridge;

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

// Helper method: clean up context and display the boolean result
void FinalizeBooleanResult(
    NativeViewerHandle* native,
    const Handle(AIS_InteractiveContext)& context,
    const Handle(V3d_View)& view,
    const TopoDS_Shape& resultShape,
    const char* successMsg,
    const char* failMsg,
    bool success)
{
    if (success) {
        Handle(AIS_Shape) aisResult = new AIS_Shape(resultShape);

        // Remove original selected shapes from context
        for (auto& selectedObj : native->selectedShapes) {
            context->Remove(selectedObj, Standard_False);
        }
        native->selectedShapes.clear();

        // Remove overlays/helper objects
        if (!native->lineOverlay.IsNull()) {
            context->Remove(native->lineOverlay, Standard_False);
            native->lineOverlay.Nullify();
        }
        if (!native->circleOverlay.IsNull()) {
            context->Remove(native->circleOverlay, Standard_False);
            native->circleOverlay.Nullify();
        }

        ViewHelper::ClearCenterMarker(native);

        aisResult->SetColor(Quantity_NOC_ORANGE);
        aisResult->SetDisplayMode(AIS_Shaded);
        context->Display(aisResult, Standard_True);

        view->Redraw();

        std::cout << successMsg << std::endl;
    }
    else {
        std::cout << failMsg << std::endl;
    }
}

// Helper method: perform boolean operation based on mode
TopoDS_Shape PerformBooleanOperation(
    const TopoDS_Shape& shape1,
    const TopoDS_Shape& shape2,
    NativeViewerHandle* native,
    const Handle(AIS_InteractiveContext)& context,
    const Handle(V3d_View)& view,
    bool& success)
{
    success = false;
    TopoDS_Shape result;

    if (native->isBooleanCutMode) {
        BRepAlgoAPI_Cut booleanCut(shape1, shape2);
        booleanCut.Build();
        success = booleanCut.IsDone();
        if (success)
            result = booleanCut.Shape();
    }
    else if (native->isBooleanUnionMode) {
        BRepAlgoAPI_Fuse booleanFuse(shape1, shape2);
        booleanFuse.Build();
        success = booleanFuse.IsDone();
        if (success)
            result = booleanFuse.Shape();
    }
    else if (native->isBooleanIntersectMode) {
        BRepAlgoAPI_Common booleanCommon(shape1, shape2);
        booleanCommon.Build();
        success = booleanCommon.IsDone();
        if (success)
            result = booleanCommon.Shape();
    }

    return result;
}




// ----------------------- Mouse/Camera -----------------------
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
    // Check if the native viewer handle is valid
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || !native->view) {
        std::cout << "Invalid NativeViewerHandle or view!" << std::endl;
        return;
    }

    // Extract the context and view from the native handle
    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    // Ensure context and view are not null
    if (context.IsNull() || view.IsNull()) {
        std::cout << "AIS_InteractiveContext or V3d_View is null!" << std::endl;
        return;
    }

    // Activate the context
    context->Activate(TopAbs_SHAPE);
    context->MoveTo(x, y, view, Standard_True);

    // Initialize drag coordinates for Circle Mode or first drag event
    if (native->isCircleMode || native->dragStartX == 0) {
        native->dragStartX = x;
        native->dragStartY = y;
    }

    // Check if an object is detected at the cursor position
    if (context->HasDetected()) {
        Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
        if (detectedIO.IsNull()) {
            std::cout << "No interactive object detected!" << std::endl;
            return;
        }

        // Highlighting logic
        Quantity_Color mySelectColor(Quantity_NOC_GREEN);
        context->HighlightStyle(Prs3d_TypeOfHighlight_Selected)->SetColor(mySelectColor);

        auto it = std::find(lastHilightedObjects.begin(), lastHilightedObjects.end(), detectedIO);

        if (it != lastHilightedObjects.end()) {
            // Object already highlighted, unhighlight it
            context->Unhilight(detectedIO, Standard_False);
            lastHilightedObjects.erase(it);
            //std::cout << "Object unhighlighted (toggle off)." << std::endl;
        }
        else {
            // Object not highlighted, highlight it and add to list
            context->AddOrRemoveSelected(detectedIO, Standard_False);
            lastHilightedObjects.push_back(detectedIO);
            //std::cout << "Object highlighted." << std::endl;
        }

    }
    else {
        //std::cout << "No object detected at the cursor." << std::endl;

        // Handle dragging if no object was detected and multipleselect is enabled
        if (multipleselect) {
            native->isDragging = true;
            native->dragStartX = x;
            native->dragStartY = y;
        }
    }
}

void MouseHandler::OnMouseMove(IntPtr viewerHandlePtr, int x, int y, int h)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    //if (!native || !native->isSelecting) return;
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
            // Draw a line between drag start and end
            if (native->lineOverlay.IsNull()) {
                // If not yet created, create it
                native->lineOverlay = new AIS_OverlayLine();
            }

            int startYFlipped = h - native->dragStartY;
            int endYFlipped = h - native->dragEndY;

            native->lineOverlay->SetEndpoints(
                native->dragStartX,
                startYFlipped,
                native->dragEndX,
                endYFlipped);

            // Display (overlay) it
            context->Display(native->lineOverlay, Standard_True);
        }
        else if (native->isCircleMode)
        {
            // Draw a circle based on the drag start and end points
            if (native->circleOverlay.IsNull()) {
                // If not yet created, create it
                native->circleOverlay = new AIS_OverlayCircle();
            }

            // Calculate the center and radius of the circle
            double dx = native->dragEndX - native->dragStartX;
            double dy = native->dragEndY - native->dragStartY;
            double radius = std::sqrt(dx * dx + dy * dy);  // Pythagorean theorem

            int centerYFlipped = h - native->dragStartY;
            int radiusYFlipped = h - native->dragEndY;

            // Set the center and radius of the circle
            native->circleOverlay->SetCircle(
                gp_Pnt(native->dragStartX, centerYFlipped, 0.0),
                radius
            );

            //// Display (overlay) it
            context->Display(native->circleOverlay, Standard_True);
        }
        else if (native->isTrimMode){}
        else if (
            native->isBooleanUnionMode ||
            native->isBooleanCutMode ||
            native->isBooleanIntersectMode
            ) {
            // Show hovered shape highlight & update cursor
            context->Deactivate();
            context->Activate(TopAbs_SHAPE);
            context->MoveTo(x, y, view, Standard_True);

            if (context->HasDetected()) {
                Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
                if (!detectedIO.IsNull()) {
                    Quantity_Color hoverColor(Quantity_NOC_YELLOW);
                    context->HighlightStyle(Prs3d_TypeOfHighlight_Dynamic)->SetColor(hoverColor);
                    MouseCursor::SetCustomCursor(native, OCCBridge::CursorType::Crosshair);
                }
            }
            else {
                context->Deactivate();
                context->Activate(TopAbs_SHAPE);

                MouseCursor::SetCustomCursor(native, OCCBridge::CursorType::Default);
            }

            //if (native->isDragging) {
            //    // Optionally draw selection rectangle for multi-select
            //    int xMin = std::min(native->dragStartX, native->dragEndX);
            //    int yMin = std::min(native->dragStartY, native->dragEndY);
            //    int xMax = std::max(native->dragStartX, native->dragEndX);
            //    int yMax = std::max(native->dragStartY, native->dragEndY);
            //    Quantity_Color selectRectColor(1.0, 0.0, 0.0, Quantity_TOC_RGB);
            //    MouseCursor::DrawRubberBandRectangle(native, xMin, yMin, xMax, yMax);
            //    native->view->Redraw();
            //}
        }

        else 
        {
            int xMin = std::min(native->dragStartX, native->dragEndX);
            int yMin = std::min(native->dragStartY, native->dragEndY);
            int xMax = std::max(native->dragStartX, native->dragEndX);
            int yMax = std::max(native->dragStartY, native->dragEndY);

            // Set color and draw rectangle
            Quantity_Color red(1.0, 0.0, 0.0, Quantity_TOC_RGB);  // Red color
            MouseCursor::DrawRubberBandRectangle(native, xMin, yMin, xMax, yMax);

            native->view->Redraw(); // Important: update the view to draw overlay
        }
    }
    else if (native->isExtrudingActive)
    {
        //int dy = native->lastMouseY - y;  // mouse moved up/down
        int dy = y - native->lastMouseY;
        native->currentExtrudeHeight = -dy * 1.0;  // scale factor (tweak as needed)
        if (native->currentExtrudeHeight == 0) // to prevent app get freezed by the fxxking OCC
        {
            return view->Redraw();
        }

        if (!native->extrudePreviewShape.IsNull())
            context->Remove(native->extrudePreviewShape, Standard_False);

        ShapeExtruder extruder(native);
        extruder.ExtrudeWireAndDisplayPreview(context);

        view->Redraw();
    }
    else 
    {
        // Update detection
        context->Deactivate();
        context->Activate(TopAbs_SHAPE);
        context->MoveTo(x, y, view, Standard_True);

        // Check for detected objects
        if (context->HasDetected())
        {
            Quantity_Color hoverColor(Quantity_NOC_RED);
            context->HighlightStyle(Prs3d_TypeOfHighlight_Dynamic)->SetColor(hoverColor);

            // Set to crosshair cursor
            MouseCursor::SetCustomCursor(native, OCCBridge::CursorType::Crosshair);

            if (!native->isLineMode)return;

            Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
            if (!detectedIO.IsNull()) {
                TopoDS_Shape shape = context->DetectedShape();

                if (!shape.IsNull()) {
                    // Check if the shape is an edge (line)
                    if (shape.ShapeType() == TopAbs_EDGE) {
                        TopoDS_Edge edge = TopoDS::Edge(shape);

                        // Create a BRepAdaptor_Curve to access the geometry of the edge
                        BRepAdaptor_Curve curveAdaptor(edge);

                        if (curveAdaptor.GetType() == GeomAbs_Line) {
                            gp_Lin line = curveAdaptor.Line(); // Extract the underlying line (gp_Lin)

                            // Get the first and last parameters of the edge (defining the line segment)
                            Standard_Real u1 = curveAdaptor.FirstParameter();
                            Standard_Real u2 = curveAdaptor.LastParameter();

                            gp_Pnt p1 = curveAdaptor.Value(u1);
                            gp_Pnt p2 = curveAdaptor.Value(u2);

                            gp_Pnt lineCenter(
                                (p1.X() + p2.X()) / 2.0,
                                (p1.Y() + p2.Y()) / 2.0,
                                (p1.Z() + p2.Z()) / 2.0
                            );

                            // -------------- Draw marker overlay -------------------
                            ViewHelper::DrawCenterMarker(native, lineCenter.X(), lineCenter.Y(), lineCenter.Z());
                        }
                    }
                }

            }
            
        }
        else
        {
            // Revert to default cursor
            MouseCursor::SetCustomCursor(native, OCCBridge::CursorType::Default);
            ViewHelper::ClearCenterMarker(native);
        }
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
    if (native->isLineMode)
    {
        Handle(AIS_Shape) aisLine = DrawLine(view, viewerHandlePtr, h, w);
        context->Display(aisLine, Standard_True);
        native->persistedLines.push_back(aisLine);
        native->dragStartX = x;
        native->dragStartY = y;
    }
    else if (native->isCircleMode)
    {
        Handle(AIS_Shape) aisCircle = DrawCircle(view, viewerHandlePtr, h, w);
        context->Display(aisCircle, Standard_True);
        native->persistedCircles.push_back(aisCircle);
        ViewHelper::ClearCreateEntity(native);
    }
    else if (native->isTrimMode) {
        if (context->HasDetected()) {
            Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
            if (!detectedIO.IsNull()) {
                TopoDS_Shape shape = context->DetectedShape();

                if (!shape.IsNull() && shape.ShapeType() == TopAbs_EDGE) {
                    TopoDS_Edge selectedEdge = TopoDS::Edge(shape);

                    Standard_Real f, l;
                    Handle(Geom_Curve) curve = BRep_Tool::Curve(selectedEdge, f, l);

                    bool trimmed = false;

                    for (auto& otherLineAIS : native->persistedLines) {
                        if (otherLineAIS == detectedIO)
                            continue;

                        TopoDS_Shape otherShape = otherLineAIS->Shape();
                        if (otherShape.ShapeType() != TopAbs_EDGE)
                            continue;

                        TopoDS_Edge otherEdge = TopoDS::Edge(otherShape);

                        BRepAlgoAPI_Section section(selectedEdge, otherEdge, Standard_False);
                        section.ComputePCurveOn1(Standard_True);
                        section.Build();

                        if (!section.IsDone() || section.Shape().IsNull())
                            continue;

                        TopoDS_Shape resultShape = section.Shape();
                        TopExp_Explorer exp(resultShape, TopAbs_VERTEX);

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

                                // Check if parameters f and param are too close to avoid zero-length trimmed curve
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
            }
        }
    }
    else if (native->isRadiusMode)
    {
        if (context->HasDetected())
        {
            Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
            if (!detectedIO.IsNull()) {
                TopoDS_Shape shape = context->DetectedShape();

                if (!shape.IsNull() && shape.ShapeType() == TopAbs_EDGE)
                {
                    TopoDS_Edge selectedEdge = TopoDS::Edge(shape);

                    // Store the selected edge
                    if (native->selectedEdges.size() < 2)
                        native->selectedEdges.push_back(selectedEdge);

                    // Check if two edges are selected
                    if (native->selectedEdges.size() == 2)
                    {
                        TopoDS_Edge edge1 = native->selectedEdges[0];
                        TopoDS_Edge edge2 = native->selectedEdges[1];

                        // Get endpoints
                        gp_Pnt e1v1 = BRep_Tool::Pnt(TopExp::FirstVertex(edge1));
                        gp_Pnt e1v2 = BRep_Tool::Pnt(TopExp::LastVertex(edge1));
                        gp_Pnt e2v1 = BRep_Tool::Pnt(TopExp::FirstVertex(edge2));
                        gp_Pnt e2v2 = BRep_Tool::Pnt(TopExp::LastVertex(edge2));

                        const double tol = 1e-4;
                        gp_Pnt jointPoint;
                        bool foundShared = false;

                        // --- Detect shared vertex ---
                        if (e1v1.IsEqual(e2v1, tol)) { jointPoint = e1v1; foundShared = true; }
                        else if (e1v1.IsEqual(e2v2, tol)) { jointPoint = e1v1; foundShared = true; }
                        else if (e1v2.IsEqual(e2v1, tol)) { jointPoint = e1v2; foundShared = true; }
                        else if (e1v2.IsEqual(e2v2, tol)) { jointPoint = e1v2; foundShared = true; }

                        // --- If not shared, compute 2D intersection manually (C++/CLI safe) ---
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

                        // --- Build direction vectors ---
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

                        // --- Compute interior angle ---
                        double angle = v1.Angle(v2);
                        if (angle < 1e-6 || angle > M_PI - 1e-6)
                        {
                            std::cout << "Angle invalid / collinear: angle = " << angle << "\n";
                            native->selectedEdges.clear();
                            return;
                        }

                        // --- Fillet geometry ---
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

                        // Flip bisector if needed to get arc inside
                        gp_Vec cross = v1.Crossed(v2);
                        if (cross.Z() < 0) bisector.Reverse();

                        // --- Compute tangent points and center ---
                        gp_Pnt tangent1 = jointPoint.Translated(v1 * offset);
                        gp_Pnt tangent2 = jointPoint.Translated(v2 * offset);
                        gp_Pnt center = jointPoint.Translated(bisector * distToCenter);

                        std::cout << std::fixed << std::setprecision(6)
                            << "joint: " << jointPoint.X() << "," << jointPoint.Y() << "\n"
                            << "angle: " << angle << "  offset: " << offset
                            << "  distToCenter: " << distToCenter << "\n";

                        // --- Create fillet arc ---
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

                        // --- Build trimmed edges ---
                        TopoDS_Edge edgeTrim1 = BRepBuilderAPI_MakeEdge(other1, tangent1);
                        TopoDS_Edge edgeTrim2 = BRepBuilderAPI_MakeEdge(other2, tangent2);

                        // --- Combine into wire ---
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

                        Handle(AIS_Shape) aisWire = new AIS_Shape(wireBuilder.Wire());
                        aisWire->SetDisplayMode(AIS_WireFrame);
                        native->context->Display(aisWire, Standard_True);

                        native->persistedLines.clear();
                        native->persistedLines.push_back(aisWire);
                        native->selectedEdges.clear();
                    }
                }
            }
            
        }
    }
    else if (native->isExtrudingActive)
    {
        native->isExtrudingActive = false;

        // Remove preview
        if (!native->extrudePreviewShape.IsNull())
            context->Remove(native->extrudePreviewShape, Standard_False);

        // Finalize solid
        double finalHeight = native->currentExtrudeHeight;
        ShapeExtruder extruder(native);
        extruder.ExtrudeWireAndDisplayFinal(context, finalHeight);
        view->Redraw();
        return;
    }
    else if (
        native->isBooleanUnionMode ||
        native->isBooleanCutMode ||
        native->isBooleanIntersectMode
        ) {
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
            TopoDS_Shape resultShape = PerformBooleanOperation(shape1, shape2, native, context, view, success);

            if (native->isBooleanCutMode)
                FinalizeBooleanResult(native, context, view, resultShape, "Boolean Cut operation succeeded.", "Boolean Cut operation failed.", success);
            else if (native->isBooleanUnionMode)
                FinalizeBooleanResult(native, context, view, resultShape, "Boolean Union operation succeeded.", "Boolean Union operation failed.", success);
            else if (native->isBooleanIntersectMode)
                FinalizeBooleanResult(native, context, view, resultShape, "Boolean Intersect operation succeeded.", "Boolean Intersect operation failed.", success);
    }
    else
    {
        if (native->isDragging && native->dragEndX != 0)
        {
            PerformRectangleSelection(context, view, h, w, y);
        }
        else
        {
            HandleObjectDetection(context, view, x, y);
        }
    }
    view->Redraw();

    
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
    else if (key == 'I' || key == 'i') {
        native->isBooleanIntersectMode = true;
    }
    else if (key == 'R' || key == 'r') {
        native->isRadiusMode = true;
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

// ----------------------- Axis Triad -----------------------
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

void MouseHandler::OnBooleanOperation(IntPtr viewerHandlePtr, std::string operationType)
{
    auto* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull())
        return;

    Handle(AIS_InteractiveContext) context = native->context;

    // Get selected solids
    std::vector<TopoDS_Shape> selectedShapes;

    for (context->InitSelected(); context->MoreSelected(); context->NextSelected())
    {
        Handle(AIS_InteractiveObject) obj = context->SelectedInteractive();
        Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(obj);
        if (!aisShape.IsNull())
        {
            TopoDS_Shape shape = aisShape->Shape();
            if (!shape.IsNull() && (shape.ShapeType() == TopAbs_SOLID || shape.ShapeType() == TopAbs_COMPOUND))
                selectedShapes.push_back(shape);
        }
    }

    if (selectedShapes.size() != 2)
    {
        std::cout << "⚠️ Please select exactly TWO solids." << std::endl;
        return;
    }

    // Perform Boolean operation
    ShapeBooleanOperator booleaner(native);

    if (operationType == "union")
        booleaner.Fuse(context, selectedShapes[0], selectedShapes[1]);
    else if (operationType == "cut")
        booleaner.Cut(context, selectedShapes[0], selectedShapes[1]);
    else if (operationType == "intersect")
        booleaner.Common(context, selectedShapes[0], selectedShapes[1]);
    else
        std::cout << "⚠️ Unknown Boolean operation type!" << std::endl;

    context->ClearSelected(Standard_True);
}

```

## ShapeBooleanOperator.h
```cpp
#pragma once

// --- OpenCascade Includes ---
#include <TopoDS_Shape.hxx>
#include <AIS_Shape.hxx>
#include <AIS_InteractiveContext.hxx>
#include <BRepAlgoAPI_Fuse.hxx>       // Union
#include <BRepAlgoAPI_Cut.hxx>        // Subtraction
#include <BRepAlgoAPI_Common.hxx>     // Intersection
#include <iostream>
#include "NativeViewerHandle.h"

// ---------------------------------------------------------------------------
// 🧠 CLASS: ShapeBooleanOperator
// ---------------------------------------------------------------------------
// Encapsulates Boolean operations (Union, Cut, Intersect)
// ---------------------------------------------------------------------------
class ShapeBooleanOperator
{
public:
    // Constructor
    explicit ShapeBooleanOperator(OCCBridge::NativeViewerHandle* nativeHandle);

    // Perform Union (A + B)
    bool Fuse(const Handle(AIS_InteractiveContext)& context,
        const TopoDS_Shape& shapeA,
        const TopoDS_Shape& shapeB);

    // Perform Subtraction (A - B)
    bool Cut(const Handle(AIS_InteractiveContext)& context,
        const TopoDS_Shape& shapeA,
        const TopoDS_Shape& shapeB);

    // Perform Intersection (A ∩ B)
    bool Common(const Handle(AIS_InteractiveContext)& context,
        const TopoDS_Shape& shapeA,
        const TopoDS_Shape& shapeB);

private:
    OCCBridge::NativeViewerHandle* native;
};

```

## ShapeBooleanOperator.cpp
```cpp
#include "pch.h"
#include "ShapeBooleanOperator.h"

using namespace OCCBridge;

// Constructor
ShapeBooleanOperator::ShapeBooleanOperator(NativeViewerHandle* nativeHandle)
    : native(nativeHandle)
{
}

// ---------------------------------------------------------------------------
// 🧱 Union (A + B)
// ---------------------------------------------------------------------------
bool ShapeBooleanOperator::Fuse(const Handle(AIS_InteractiveContext)& context,
    const TopoDS_Shape& shapeA,
    const TopoDS_Shape& shapeB)
{
    std::cout << "Performing Boolean Fuse (Union)..." << std::endl;

    BRepAlgoAPI_Fuse fuseOp(shapeA, shapeB);
    fuseOp.Build();
    if (!fuseOp.IsDone())
    {
        std::cout << "❌ Boolean Fuse failed!" << std::endl;
        return false;
    }

    TopoDS_Shape result = fuseOp.Shape();

    Handle(AIS_Shape) aisResult = new AIS_Shape(result);
    aisResult->SetColor(Quantity_NOC_GREEN);  // 🎨 Green for Union
    aisResult->SetDisplayMode(AIS_Shaded);

    context->Display(aisResult, Standard_True);
    native->persistedExtrusions.push_back(aisResult);

    std::cout << "✅ Fuse completed successfully.\n";
    return true;
}

// ---------------------------------------------------------------------------
// ✂️ Subtraction (A - B)
// ---------------------------------------------------------------------------
bool ShapeBooleanOperator::Cut(const Handle(AIS_InteractiveContext)& context,
    const TopoDS_Shape& shapeA,
    const TopoDS_Shape& shapeB)
{
    std::cout << "Performing Boolean Cut (Subtraction)..." << std::endl;

    BRepAlgoAPI_Cut cutOp(shapeA, shapeB);
    cutOp.Build();
    if (!cutOp.IsDone())
    {
        std::cout << "❌ Boolean Cut failed!" << std::endl;
        return false;
    }

    TopoDS_Shape result = cutOp.Shape();

    Handle(AIS_Shape) aisResult = new AIS_Shape(result);
    aisResult->SetColor(Quantity_NOC_RED);  // 🎨 Red for Subtraction
    aisResult->SetDisplayMode(AIS_Shaded);

    context->Display(aisResult, Standard_True);
    native->persistedExtrusions.push_back(aisResult);

    std::cout << "✅ Cut completed successfully.\n";
    return true;
}

// ---------------------------------------------------------------------------
// ⚙️ Intersection (A ∩ B)
// ---------------------------------------------------------------------------
bool ShapeBooleanOperator::Common(const Handle(AIS_InteractiveContext)& context,
    const TopoDS_Shape& shapeA,
    const TopoDS_Shape& shapeB)
{
    std::cout << "Performing Boolean Common (Intersection)..." << std::endl;

    BRepAlgoAPI_Common commonOp(shapeA, shapeB);
    commonOp.Build();
    if (!commonOp.IsDone())
    {
        std::cout << "❌ Boolean Common failed!" << std::endl;
        return false;
    }

    TopoDS_Shape result = commonOp.Shape();

    Handle(AIS_Shape) aisResult = new AIS_Shape(result);
    aisResult->SetColor(Quantity_NOC_YELLOW);  // 🎨 Yellow for intersection
    aisResult->SetDisplayMode(AIS_Shaded);

    context->Display(aisResult, Standard_True);
    native->persistedExtrusions.push_back(aisResult);

    std::cout << "✅ Common completed successfully.\n";
    return true;
}

```

## ViewHelper.cpp
```cpp
#include "pch.h"
#include "ViewHelper.h"
#include <V3d_View.hxx>
#include "NativeViewerHandle.h"
#include <AIS_InteractiveContext.hxx>
#include <Graphic3d_ArrayOfSegments.hxx>
#include <Prs3d_LineAspect.hxx>
#include <Quantity_Color.hxx>
#include <gp_Pnt.hxx>

using namespace OCCBridge;

// Define the Marker class outside of the function to avoid the "local class definition" error
class Marker : public AIS_InteractiveObject
{
public:
    double mx, my, mz;
    Marker(double x, double y, double z) : mx(x), my(y), mz(z) {}

    virtual void Compute(const Handle(PrsMgr_PresentationManager3d)& pm,
        const Handle(Prs3d_Presentation)& pres,
        const Standard_Integer mode) override
    {
        pres->Clear();

        const Standard_Real half = 3.0; // Length of the marker lines

        // Each pair of vertices defines a line segment (so 4 vertices = 2 segments)
        Handle(Graphic3d_ArrayOfSegments) segs = new Graphic3d_ArrayOfSegments(4);

        // Horizontal line (along X axis)
        segs->AddVertex(gp_Pnt(mx - half, my, mz));
        segs->AddVertex(gp_Pnt(mx + half, my, mz));

        // Vertical line (along Y axis)
        segs->AddVertex(gp_Pnt(mx, my - half, mz));
        segs->AddVertex(gp_Pnt(mx, my + half, mz));

        Handle(Graphic3d_Group) group = pres->CurrentGroup();
        Handle(Prs3d_LineAspect) aspect = new Prs3d_LineAspect(Quantity_NOC_RED, Aspect_TOL_SOLID, 1.0);
        group->SetPrimitivesAspect(aspect->Aspect());  // Set line style for the marker
        group->AddPrimitiveArray(segs);  // Add the lines to the group
    }

    virtual void ComputeSelection(const Handle(SelectMgr_Selection)&,
        const Standard_Integer) override
    {
        // No selection needed
    }
};

void ViewHelper::ResetView(System::IntPtr viewPtr)
{
    if (viewPtr == System::IntPtr::Zero) return;
    Handle(V3d_View) view =
        reinterpret_cast<V3d_View*>(viewPtr.ToPointer());

    if (view.IsNull()) return;

    view->SetProj(V3d_Zpos);
    view->SetTwist(0.0);
    view->FitAll();
    view->Redraw();
}


// Clears any entities like lines, circles, and resets flags
void ViewHelper::ClearCreateEntity(NativeViewerHandle* native)
{
    // Dismiss the overlay line (if it exists)
    if (!native->lineOverlay.IsNull())
    {
        native->context->Erase(native->lineOverlay, Standard_False);  // Remove the overlay
        native->lineOverlay.Nullify();  // Nullify the handle to clear it
    }

    // Dismiss the overlay circle (if it exists)
    if (!native->circleOverlay.IsNull())
    {
        native->context->Erase(native->circleOverlay, Standard_False);  // Remove the overlay
        native->circleOverlay.Nullify();  // Nullify the handle to clear it
    }

    // Reset any other relevant flags or data if necessary
    native->isDragging = false;  // Stop dragging
    native->dragEndX = native->dragStartX = 0;  // Reset drag points
    native->dragEndY = native->dragStartY = 0;  // Reset drag points

    native->isLineMode = false;
    native->isCircleMode = false;
    native->isTrimMode = false;
    native->isExtrudeMode = false;
    native->isRadiusMode = false;
    native->isEnCloseMode = false;
    native->isSelecting = false;
    native->isBooleanMode = false;
    native->isBooleanUnionMode = false;
    native->isBooleanCutMode = false;
    native->isBooleanIntersectMode = false;

    native->isExtrudingActive = false;
    native->extrudePreviewShape.Nullify();
    native->activeWire.Nullify();
}

// Draw a center marker at a given point (x, y, z) in the 3D view
void ViewHelper::DrawCenterMarker(NativeViewerHandle* native, double x, double y, double z)
{
    auto context = native->context;
    if (context.IsNull()) return;

    // Remove existing marker if any
    if (!native->centerOverlay.IsNull())
    {
        context->Remove(native->centerOverlay, Standard_False);
        native->centerOverlay.Nullify();
    }

    // Instantiate the marker with 3D coordinates and display it
    Handle(AIS_InteractiveObject) marker = new Marker(x, y, z);
    native->centerOverlay = marker;
    context->Display(marker, Standard_False);  // Display without refreshing
    context->Redisplay(marker, Standard_True); // Redisplay to show the marker immediately
}

// Clears the center marker
void ViewHelper::ClearCenterMarker(NativeViewerHandle* native)
{
    if (native && !native->centerOverlay.IsNull())
    {
        // Remove the existing marker from the context
        native->context->Remove(native->centerOverlay, Standard_False);

        // Nullify the centerOverlay to avoid further references to the removed object
        native->centerOverlay.Nullify();

        // Redisplay the context to update the view
        native->view->Redraw();
    }
}

```

---

# 🍄For reference for keyup action for future use

else if (key == 'U' || key == 'u' || key == 'D' || key == 'd' || key == 'I' || key == 'i')
{
    // Get context and view
    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    // Detect which mode
    bool doUnion = (key == 'U' || key == 'u');
    bool doCut = (key == 'D' || key == 'd');
    bool doIntersect = (key == 'I' || key == 'i');

    std::string opName = doUnion ? "UNION" : (doCut ? "CUT" : "INTERSECT");

    std::cout << "\n==============================" << std::endl;
    std::cout << "🧱 Boolean " << opName << " Triggered" << std::endl;
    std::cout << "==============================" << std::endl;

    // Collect selected shapes
    std::vector<Handle(AIS_Shape)> selectedAISShapes;
    std::vector<TopoDS_Shape> selectedShapes;

    for (context->InitSelected(); context->MoreSelected(); context->NextSelected())
    {
        Handle(AIS_InteractiveObject) obj = context->SelectedInteractive();
        Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(obj);
        if (!aisShape.IsNull())
        {
            TopoDS_Shape shape = aisShape->Shape();
            if (!shape.IsNull())
            {
                selectedAISShapes.push_back(aisShape);
                selectedShapes.push_back(shape);
            }
        }
    }

    if (selectedShapes.size() != 2)
    {
        std::cout << "⚠️  Please select exactly TWO 3D shapes before pressing " << opName << "!" << std::endl;
        return;
    }

    TopoDS_Shape shapeA = selectedShapes[0];
    TopoDS_Shape shapeB = selectedShapes[1];
    TopoDS_Shape resultShape;

    try
    {
        if (doUnion)
        {
            BRepAlgoAPI_Fuse fuse(shapeA, shapeB);
            fuse.Build();
            if (!fuse.IsDone())
            {
                std::cout << "❌ Boolean Union failed!" << std::endl;
                return;
            }
            resultShape = fuse.Shape();
        }
        else if (doCut)
        {
            BRepAlgoAPI_Cut cut(shapeA, shapeB);
            cut.Build();
            if (!cut.IsDone())
            {
                std::cout << "❌ Boolean Cut failed!" << std::endl;
                return;
            }
            resultShape = cut.Shape();
        }
        else if (doIntersect)
        {
            BRepAlgoAPI_Common common(shapeA, shapeB);
            common.Build();
            if (!common.IsDone())
            {
                std::cout << "❌ Boolean Intersect failed!" << std::endl;
                return;
            }
            resultShape = common.Shape();
        }

        // Display result
        if (!resultShape.IsNull())
        {
            Handle(AIS_Shape) aisResult = new AIS_Shape(resultShape);
            aisResult->SetDisplayMode(AIS_Shaded);
            aisResult->SetColor(Quantity_NOC_LIGHTSTEELBLUE);
            context->Display(aisResult, Standard_True);

            // Optionally remove old shapes
            for (auto& oldShape : selectedAISShapes)
            {
                context->Remove(oldShape, Standard_False);
            }

            std::cout << "✅ Boolean " << opName << " succeeded and displayed!" << std::endl;
        }

        // Clear selection
        context->ClearSelected(Standard_False);
        view->Redraw();
    }
    catch (Standard_Failure& e)
    {
        std::cout << "💥 Exception during Boolean " << opName << ": " << e.GetMessageString() << std::endl;
    }

    std::cout << "==============================\n" << std::endl;
    }
