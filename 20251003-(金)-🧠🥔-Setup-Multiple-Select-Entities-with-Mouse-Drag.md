To **enable rubber band selection** (also known as rectangular or box selection) using the mouse in your OpenCascade-based viewer, you need to implement:

1. **Track mouse drag (from mouse down to mouse up)**
2. **Visualize the rubber band (rectangle on screen)**
3. **Select all entities intersecting or inside the rubber band**

---

## ✅ Steps to Modify Your Code

We'll walk through **modifications needed** and show **code snippets** to integrate into your existing `MouseHandler`:

---

### ### 1. Add Fields for Rubber Band Tracking

In your `NativeViewerHandle`, add fields to store:

```cpp
// Add to NativeViewerHandle.h
bool isDragging = false;
int dragStartX = 0;
int dragStartY = 0;
int dragEndX = 0;
int dragEndY = 0;
```

---

### ### 2. Update `OnMouseDown` to Start Drag

Modify your `OnMouseDown` function to store drag start coordinates and set the dragging flag:

```cpp
void MouseHandler::OnMouseDown(IntPtr viewerHandlePtr, int x, int y)
{
    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || !native->view) return;

    // Start drag
    native->isDragging = true;
    native->dragStartX = x;
    native->dragStartY = y;
    native->dragEndX = x;
    native->dragEndY = y;

    // Optional: Clear current selection
    native->context->ClearSelected(false);
}
```

---

### ### 3. Update `OnMouseMove` to Track Drag and Visual Feedback

Update coordinates during drag. To show a rubber band, you may need to draw a temporary rectangle on screen using GUI overlay (handled in UI layer like WinForms or WPF). For now, just update coordinates:

```cpp
void MouseHandler::OnMouseMove(IntPtr viewerHandlePtr, int x, int y)
{
    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || !native->view) return;

    if (native->isDragging)
    {
        native->dragEndX = x;
        native->dragEndY = y;

        // For visual feedback: consider invalidating the WinForms control to draw rubber band on Paint()
        // Or use native->view->Redraw() if you implement drawing inside OpenGL overlay
    }
    else
    {
        // Existing hover detection
        Handle(AIS_InteractiveContext) context = native->context;
        Handle(V3d_View) view = native->view;

        context->Deactivate();
        context->Activate(TopAbs_SHAPE);
        context->MoveTo(x, y, view, Standard_True);
    }
}
```

---

### ### 4. Update `OnMouseUp` to Perform Selection

On mouse up, if dragging was in progress, perform rectangular selection:

```cpp
void MouseHandler::OnMouseUp(IntPtr viewerHandlePtr, int x, int y)
{
    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || !native->view) return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    if (native->isDragging)
    {
        native->dragEndX = x;
        native->dragEndY = y;

        int xMin = std::min(native->dragStartX, native->dragEndX);
        int yMin = std::min(native->dragStartY, native->dragEndY);
        int xMax = std::max(native->dragStartX, native->dragEndX);
        int yMax = std::max(native->dragStartY, native->dragEndY);

        // Perform selection inside the rectangle
        context->Select(xMin, yMin, xMax, yMax, view, Standard_True);

        native->isDragging = false;
        view->Redraw();
    }
    else
    {
        // Clicked without dragging – fallback to picking logic
        if (context->HasDetected())
        {
            Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
            if (!detectedIO.IsNull())
            {
                context->AddOrRemoveSelected(detectedIO);
            }
        }
    }

    context->UpdateCurrentViewer();
}
```

---

### ✅ Optional (UI Drawing for Rubber Band)

To show a visual rubber band:

* In **WinForms**, override the `Paint` event of your viewer control.
* Track `dragStartX/Y` and `dragEndX/Y` and draw `Rectangle(x, y, width, height)` using GDI+.

---

## 🧪 Testing Rubber Band Selection

After applying these changes, test as follows:

1. **Click and drag** in the viewer area.
2. **Release mouse** – shapes inside or intersecting the box should be selected.
3. **Single click** still works for individual shape selection.

---

## ✅ Summary of Changes

| Change               | Description                                                   |
| -------------------- | ------------------------------------------------------------- |
| `NativeViewerHandle` | Add drag tracking fields                                      |
| `OnMouseDown`        | Start drag                                                    |
| `OnMouseMove`        | Update drag end point                                         |
| `OnMouseUp`          | Call `AIS_InteractiveContext::Select(xMin, yMin, xMax, yMax)` |
| Optional             | Draw rubber band with overlay rectangle (WinForms/WPF)        |

---

To ensure that **entities selected via rubber band selection** are highlighted in a **custom color (like green)**, you need to:

---

### ✅ Step-by-Step Plan

1. **Set the custom selection highlight color** (e.g. green).
2. After box selection, **loop through the selected objects** and **apply the highlight style**.

---

### ✅ Modify `OnMouseUp` for Custom Selection Color

Here’s how you can **update your existing `OnMouseUp`** method:

> **🟩 Place this code inside the `if (native->isDragging)` block**, after `context->Select(...)` is called.

#### ✅ Updated `OnMouseUp` Rubber Band Code:

```cpp
if (native->isDragging)
{
    native->dragEndX = x;
    native->dragEndY = y;

    int xMin = std::min(native->dragStartX, native->dragEndX);
    int yMin = std::min(native->dragStartY, native->dragEndY);
    int xMax = std::max(native->dragStartX, native->dragEndX);
    int yMax = std::max(native->dragStartY, native->dragEndY);

    // Perform rubber band selection
    context->Select(xMin, yMin, xMax, yMax, view, Standard_True);

    // ✅ Custom highlight color for selected objects
    Quantity_Color mySelectColor(Quantity_NOC_GREEN);  // Or any RGB: Quantity_Color(0.0, 1.0, 0.0, Quantity_TOC_RGB)
    Handle(Prs3d_Drawer) selStyle = context->HighlightStyle(Prs3d_TypeOfHighlight_Selected);
    selStyle->SetColor(mySelectColor);

    // Optional: iterate selected objects to confirm or apply other actions
    AIS_ListOfInteractive selectedObjects;
    context->DisplayedObjects(selectedObjects);  // Or use context->SelectedObjects() if you only want selected ones

    for (AIS_ListIteratorOfListOfInteractive it(selectedObjects); it.More(); it.Next())
    {
        Handle(AIS_InteractiveObject) obj = it.Value();
        if (!obj.IsNull() && context->IsSelected(obj))
        {
            context->SetSelected(obj, Standard_True); // Mark as selected
        }
    }

    native->isDragging = false;
    view->Redraw();
}
```

---

### 📝 Notes

* `HighlightStyle(Prs3d_TypeOfHighlight_Selected)->SetColor(...)` defines the **color** used for all future selected entities.
* If you want to customize styles per-object, that requires **custom AIS presentation or override**, but this global method is simpler and sufficient in most apps.

---

### ✅ Result

After dragging the rubber band, all selected shapes will appear **highlighted in green**, using your defined:

```cpp
Quantity_Color mySelectColor(Quantity_NOC_GREEN);
```

Or you can use custom RGB:

```cpp
Quantity_Color mySelectColor(0.0, 1.0, 0.0, Quantity_TOC_RGB);  // Bright green
```

---

# 🥔MouseHandler.cpp
```cpp
#include "pch.h"
#include "NativeViewerHandle.h"
#include "ViewerManager.h"
#include "Utils.h"
#include "MouseHandler.h"
#include "MouseCursor.h"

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

#using <System.Windows.Forms.dll>
using namespace System;
using namespace System::Windows::Forms;

using namespace OCCBridge;

// ----------------------- Mouse/Camera -----------------------
void MouseHandler::StartRotation(IntPtr viewPtr, int x, int y) { Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); view->StartRotation(x, y); }
void MouseHandler::Rotate(IntPtr viewPtr, int x, int y) { Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); view->Rotation(x, y); view->Redraw(); }
void MouseHandler::Pan(IntPtr viewPtr, int dx, int dy) { Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); view->Pan(dx, dy); view->Redraw(); }
void MouseHandler::Zoom(IntPtr viewPtr, double factor) { Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); view->SetZoom(factor); view->Redraw(); }
void MouseHandler::ZoomAt(IntPtr viewPtr, int x, int y, double factor) { Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); view->Place(x, y, factor); view->Redraw(); }
void MouseHandler::SetMouseControlSettings(IntPtr viewerHandlePtr, MouseControlSettings^ settings)
{
    if (viewerHandlePtr == IntPtr::Zero || settings == nullptr) return;
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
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

void MouseHandler::ResetView(IntPtr viewerHandlePtr, int x, int y)
{
    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    Handle(V3d_View) view = native->view;

    // Redraw the view after the interaction
    native->view->SetProj(V3d_Zpos);
    native->context->UpdateCurrentViewer();
    native->view->FitAll();
    native->view->Redraw();
}

std::vector<Handle(AIS_InteractiveObject)> lastHilightedObjects;
// Mouse down
void MouseHandler::OnMouseDown(IntPtr viewerHandlePtr, int x, int y)
{
    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || !native->view) {
        std::cout << "Invalid NativeViewerHandle or view!" << std::endl;
        return;
    }

    native->isDragging = true;
    native->dragStartX = x;
    native->dragStartY = y;
    native->dragEndX = x;
    native->dragEndY = y;


    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    if (context.IsNull() || view.IsNull()) {
        std::cout << "AIS_InteractiveContext or V3d_View is null!" << std::endl;
        return;
    }

    context->Deactivate();
    context->Activate(TopAbs_SHAPE);
    context->MoveTo(x, y, view, Standard_True);

    if (context->HasDetected())
    {
        Quantity_Color mySelectColor(Quantity_NOC_GREEN); // or any RGB

        context->HighlightStyle(Prs3d_TypeOfHighlight_Selected)->SetColor(mySelectColor);

        Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
        if (!detectedIO.IsNull())
        {
            // Check if already highlighted
            auto it = std::find(lastHilightedObjects.begin(), lastHilightedObjects.end(), detectedIO);
            if (it != lastHilightedObjects.end())
            {
                // Already highlighted: toggle off
                context->Unhilight(detectedIO, Standard_False);
                lastHilightedObjects.erase(it);
                std::cout << "Object unhighlighted (toggle off)." << std::endl;
            }
            else
            {
                // Not highlighted yet: highlight and add to list
                context->AddOrRemoveSelected(detectedIO, Standard_False);
                lastHilightedObjects.push_back(detectedIO);
                std::cout << "Object highlighted." << std::endl;
            }
        }
    }
    else
    {
        std::cout << "No object detected at the cursor." << std::endl;

        /*context->Select(Standard_True);
        context->MoveTo(x, y, view, Standard_True);
        context->ClearSelected(Standard_True);
        context->ClearDetected();

        for (const auto& obj : lastHilightedObjects)
        {
            if (!obj.IsNull())
                context->Unhilight(obj, Standard_False);
        }
        lastHilightedObjects.clear();*/
    }

    context->UpdateCurrentViewer();
    view->Redraw();
}

// Mouse move
void MouseHandler::OnMouseMove(IntPtr viewerHandlePtr, int x, int y)
{
    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    //if (!native || !native->isSelecting) return;
    if (!native || !native->view)
        return;

    if (native->isDragging)
    {
        native->dragEndX = x;
        native->dragEndY = y;

        // For visual feedback: consider invalidating the WinForms control to draw rubber band on Paint()
        // Or use native->view->Redraw() if you implement drawing inside OpenGL overlay
    }
    else 
    {
        Handle(AIS_InteractiveContext) context = native->context;
        Handle(V3d_View) view = native->view;

        // Update detection
        context->Deactivate();
        context->Activate(TopAbs_SHAPE);
        context->MoveTo(x, y, view, Standard_True);

        // Check for detected objects
        if (context->HasDetected())
        {
            Quantity_Color myHoverColor(Quantity_NOC_RED); // Use any predefined or custom RGB
            context->HighlightStyle(Prs3d_TypeOfHighlight_Dynamic)->SetColor(myHoverColor);

            // Set to crosshair cursor
            MouseCursor::SetCustomCursor(native, OCCBridge::CursorType::Crosshair);
        }
        else
        {
            // Revert to default cursor
            MouseCursor::SetCustomCursor(native, OCCBridge::CursorType::Default);
        }
    }
}


void MouseHandler::OnMouseUp(IntPtr viewerHandlePtr, int x, int y)
{
    // Get the native viewer handle from the pointer
    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;

    // Retrieve the context and view from the native viewer handle
    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    if (native->isDragging)
    {
        native->dragEndX = x;
        native->dragEndY = y;

        int xMin = std::min(native->dragStartX, native->dragEndX);
        int yMin = std::min(native->dragStartY, native->dragEndY);
        int xMax = std::max(native->dragStartX, native->dragEndX);
        int yMax = std::max(native->dragStartY, native->dragEndY);

        // Perform selection inside the rectangle
        context->Select(xMin, yMin, xMax, yMax, view, Standard_True);

        // ✅ Custom highlight color for selected objects
        Quantity_Color mySelectColor(Quantity_NOC_GREEN);  // Or any RGB: Quantity_Color(0.0, 1.0, 0.0, Quantity_TOC_RGB)
        Handle(Prs3d_Drawer) selStyle = context->HighlightStyle(Prs3d_TypeOfHighlight_Selected);
        selStyle->SetColor(mySelectColor);

        // Optional: iterate selected objects to confirm or apply other actions
        AIS_ListOfInteractive selectedObjects;
        context->DisplayedObjects(selectedObjects);  // Or use context->SelectedObjects() if you only want selected ones

        for (AIS_ListIteratorOfListOfInteractive it(selectedObjects); it.More(); it.Next())
        {
            Handle(AIS_InteractiveObject) obj = it.Value();
            if (!obj.IsNull() && context->IsSelected(obj))
            {
                context->SetSelected(obj, Standard_True); // Mark as selected
            }
        }

        native->isDragging = false;
        view->Redraw();
    }
    else 
    {
        // Check if an object has been detected under the cursor
        if (context->HasDetected())
        {
            // Retrieve the detected interactive object
            Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
            if (!detectedIO.IsNull())
            {
                // Detect Text Label (if the detected object is a text label)
                Handle(AIS_TextLabel) textLabel = Handle(AIS_TextLabel)::DownCast(detectedIO);
                if (!textLabel.IsNull())
                {
                    TCollection_ExtendedString text = textLabel->Text();
                    std::wcout << L"Text Selected: " << text.ToExtString() << std::endl;
                    return;
                }

                // Detect Shape (if the detected object is a shape)
                Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(detectedIO);
                if (!aisShape.IsNull())
                {
                    TopoDS_Shape detectedShape = aisShape->Shape();
                    TopAbs_ShapeEnum shapeType = detectedShape.ShapeType();

                    switch (shapeType)
                    {
                    case TopAbs_EDGE:
                    {
                        TopoDS_Edge edge = TopoDS::Edge(detectedShape);
                        Standard_Real first, last;
                        Handle(Geom_Curve) curve = BRep_Tool::Curve(edge, first, last);

                        if (curve.IsNull())
                        {
                            std::cout << "Edge detected but no underlying curve found." << std::endl;
                            break;
                        }

                        Handle(Geom_Line) geomLine = Handle(Geom_Line)::DownCast(curve);
                        if (!geomLine.IsNull())
                        {
                            gp_Pnt origin = geomLine->Position().Location();    // Origin point of the line
                            gp_Dir direction = geomLine->Position().Direction(); // Direction of the line (normalized vector)

                            std::cout << "Line Selected:" << std::endl;
                            std::cout << "Origin: (" << origin.X() << ", " << origin.Y() << ", " << origin.Z() << ")" << std::endl;
                            std::cout << "Direction: (" << direction.X() << ", " << direction.Y() << ", " << direction.Z() << ")" << std::endl;
                            std::cout << "------------------------------------------------------------" << std::endl;
                        }
                        else if (Handle(Geom_Circle)::DownCast(curve))
                        {
                            Handle(Geom_Circle) circle = Handle(Geom_Circle)::DownCast(curve);
                            double radius = circle->Radius();
                            gp_Pnt center = circle->Location();
                            std::cout << "Circle Selected:" << std::endl;
                            std::cout << "Center: (" << center.X() << ", " << center.Y() << ", " << center.Z() << ")" << std::endl;
                            std::cout << "Radius: " << radius << std::endl;
                            std::cout << "------------------------------------------------------------" << std::endl;
                        }
                        else if (Handle(Geom_Ellipse)::DownCast(curve))
                        {
                            Handle(Geom_Ellipse) ellipse = Handle(Geom_Ellipse)::DownCast(curve);

                            if (!ellipse.IsNull())
                            {
                                // Access the ellipse properties using gp_Ax2 (position of the ellipse)
                                gp_Ax2 position = ellipse->Position();  // Get the position (axis and location) of the ellipse
                                gp_Pnt center = position.Location();    // The center of the ellipse

                                gp_Vec majorAxis = position.XDirection();  // Major axis (X direction)
                                gp_Vec minorAxis = position.YDirection();  // Minor axis (Y direction)
                                double majorRadius = ellipse->MajorRadius();  // Major radius
                                double minorRadius = ellipse->MinorRadius();  // Minor radius

                                // Calculate rotation angle of the major axis relative to X-axis in degrees
                                // atan2 returns radians, convert to degrees
                                double rotationRadians = atan2(majorAxis.Y(), majorAxis.X());
                                double rotationDegrees = rotationRadians * 180.0 / M_PI;

                                // Output ellipse properties
                                std::cout << "Ellipse Selected:" << std::endl;
                                std::cout << "Center 20,30: (" << center.X() << ", " << center.Y() << ", " << center.Z() << ")" << std::endl;
                                std::cout << "Major Axis: (" << majorAxis.X() << ", " << majorAxis.Y() << ", " << majorAxis.Z() << ")" << std::endl;
                                std::cout << "Minor Axis: (" << minorAxis.X() << ", " << minorAxis.Y() << ", " << minorAxis.Z() << ")" << std::endl;
                                std::cout << "Ratio of minor axis to major axis 40: " << majorRadius << std::endl;
                                std::cout << "Start parameter 41: " << minorRadius << std::endl;
                                std::cout << "Rotation Angle (degrees): " << rotationDegrees << std::endl;
                                std::cout << "------------------------------------------------------------" << std::endl;
                            }
                        }
                        else if (Handle(Geom_TrimmedCurve)::DownCast(curve))
                        {
                            // This could be an Arc or a Polyline segment, check the basis curve
                            Handle(Geom_TrimmedCurve) trimmed = Handle(Geom_TrimmedCurve)::DownCast(curve);
                            Handle(Geom_Curve) basis = trimmed->BasisCurve();

                            if (Handle(Geom_Circle)::DownCast(basis))
                            {
                                Handle(Geom_Circle) arcCircle = Handle(Geom_Circle)::DownCast(basis);
                                double radius = arcCircle->Radius();
                                gp_Pnt center = arcCircle->Location();
                                std::cout << "Arc Selected:" << std::endl;
                                std::cout << "Center: (" << center.X() << ", " << center.Y() << ", " << center.Z() << ")" << std::endl;
                                std::cout << "Radius: " << radius << std::endl;
                                std::cout << "Param Range: " << trimmed->FirstParameter() << " to " << trimmed->LastParameter() << std::endl;
                                std::cout << "------------------------------------------------------------" << std::endl;
                            }
                            else
                            {
                                std::cout << "Trimmed Curve detected but not an arc." << std::endl;
                            }
                        }
                        else
                        {
                            std::cout << "Edge with unsupported curve type selected." << std::endl;
                        }
                        break;
                    }
                    case TopAbs_VERTEX:
                    {
                        TopoDS_Vertex vertex = TopoDS::Vertex(detectedShape);
                        gp_Pnt pnt = BRep_Tool::Pnt(vertex);
                        std::cout << "Vertex (Point) Selected: (" << pnt.X() << ", " << pnt.Y() << ", " << pnt.Z() << ")" << std::endl;
                        break;
                    }
                    case TopAbs_WIRE:
                    {
                        std::cout << "Wire (Polyline) Selected." << std::endl;
                        // Optional: iterate edges of wire to output points or edges
                        TopoDS_Wire wire = TopoDS::Wire(detectedShape);
                        for (TopExp_Explorer exp(wire, TopAbs_EDGE); exp.More(); exp.Next())
                        {
                            TopoDS_Edge edge = TopoDS::Edge(exp.Current());
                            Standard_Real first, last;
                            Handle(Geom_Curve) curve = BRep_Tool::Curve(edge, first, last);
                            if (Handle(Geom_Line)::DownCast(curve))
                            {
                                std::cout << "  Line segment in polyline detected." << std::endl;
                            }
                            else if (Handle(Geom_Circle)::DownCast(curve))
                            {
                                std::cout << "  Circle segment in polyline detected." << std::endl;
                            }
                            else
                            {
                                std::cout << "  Other curve segment in polyline." << std::endl;
                            }
                        }
                        std::cout << "------------------------------------------------------------" << std::endl;
                        break;
                    }
                    case TopAbs_COMPOUND:
                    {
                        std::cout << "Compound shape selected (might be ByBlock or grouped shapes)." << std::endl;
                        break;
                    }
                    default:
                        std::cout << "Shape of type " << shapeType << " selected but no handler implemented." << std::endl;
                    }
                }
                else
                {
                    std::cout << "Detected object is not AIS_Shape or AIS_TextLabel." << std::endl;
                }
            }
        }
        else
        {
            std::cout << "No object detected at the cursor." << std::endl;
            std::cout << "Mouse coordinates: (" << x << ", " << y << ")" << std::endl;
        }
    }

    
}


// ----------------------- Axis Triad -----------------------
void MouseHandler::ShowAxisTriad(IntPtr viewerHandlePtr)
{
    if (viewerHandlePtr == IntPtr::Zero) return;
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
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
    if (!native || native->context.IsNull() || native->view.IsNull()) return;

    if (!native->axisX.IsNull()) native->context->Erase(native->axisX, Standard_False);
    if (!native->axisY.IsNull()) native->context->Erase(native->axisY, Standard_False);
    if (!native->axisZ.IsNull()) native->context->Erase(native->axisZ, Standard_True);

    native->context->UpdateCurrentViewer(); native->view->Redraw();
}
```

# 🥔NativeViewerhandle.h
```cpp
#pragma once

#include <AIS_InteractiveContext.hxx>
#include <AIS_Shape.hxx>
#include <AIS_TextLabel.hxx>
#include <gp_Pnt2d.hxx>
#include <vector>
#include <vcclr.h> // for gcroot
#using <System.Windows.Forms.dll>
using namespace System::Windows::Forms;

namespace OCCBridge {

    struct NativeViewerHandle {
        Handle(V3d_View) view;
        Handle(AIS_InteractiveContext) context;

        Handle(AIS_Shape) box3D;

        Handle(AIS_Shape) axisX;
        Handle(AIS_Shape) axisY;
        Handle(AIS_Shape) axisZ;

        std::vector<double> pixelHeights;
        std::vector<Handle(AIS_Shape)> ais2DShapes;
        std::vector<Handle(AIS_TextLabel)> aisLabels;

        bool isSelecting = false;
        gp_Pnt2d selectStart;
        gp_Pnt2d selectEnd;

        bool textHeightCallbackSet = false;

        // Host control for cursor updates
        gcroot<System::Windows::Forms::Control^> hostControl;

        // Mouse button actions
        int leftButtonAction = 0;
        int middleButtonAction = 0;
        int rightButtonAction = 0;
        int wheelScrollAction = 0;

        bool isDragging = false;
        int dragStartX = 0;
        int dragStartY = 0;
        int dragEndX = 0;
        int dragEndY = 0;

    };
}

```
🥔 MouseInteractionHelper.cs
```csharp
using Fw.Models;
using Fw.Workspace.FunctionInput.FunctionTemplate.ViewModels.References;
using OCCBridge;
using static Fw.Data.Shape.ShapeData;
using static OCCBridge.MouseHandler;
using static System.Windows.Forms.AxHost;
using Application = System.Windows.Application;
using Control = System.Windows.Forms.Control;
using MouseEventArgs = System.Windows.Forms.MouseEventArgs;

namespace Fw.Helpers
{
    public static class MouseInteraction
    {
        private static bool zoomdirection = false;
        #region 🖱 Mouse State Class
        public class MouseState
        {
            public bool LeftRotating, LeftPanning, LeftZoom, LeftSelecting;
            public bool RightRotating, RightPanning, RightZoom, RightSelecting;
            public bool WheelRotating, WheelPanning, WheelZoom, WheelSelecting;

            public Point LastPos;
            public bool IsDragging;

            public void Reset()
            {
                LeftRotating = LeftPanning = LeftZoom =
                RightRotating = RightPanning = RightZoom =
                WheelRotating = WheelPanning = WheelZoom =
                LeftSelecting = WheelSelecting = RightSelecting = false;
            }
        }
        #endregion

        #region 🔹 Reset Flags
        public static void ResetMouseFlags(MouseState state) => state.Reset();
        #endregion

        #region 🔹 Set Mouse Action
        public static void SetMouseAction(ViewerHandle viewer, MouseButtons button, bool ctrl, bool shift, EnvSousahouhouModel potato, MouseState state)
        {
            var dragSetting = GetDragSetting(button, ctrl, shift, potato);
            zoomdirection = potato.IsChecked;
            switch (button)
            {
                case MouseButtons.Left:
                    SetActionFlags(dragSetting, ref state.LeftRotating, ref state.LeftPanning, ref state.LeftZoom, viewer, ref state.LeftSelecting);
                    break;

                case MouseButtons.Right:
                    SetActionFlags(dragSetting, ref state.RightRotating, ref state.RightPanning, ref state.RightZoom, viewer, ref state.RightSelecting);
                    break;

                case MouseButtons.Middle:
                    SetActionFlags(dragSetting, ref state.WheelRotating, ref state.WheelPanning, ref state.WheelZoom, viewer, ref state.WheelSelecting);
                    break;
            }
        }
        #endregion

        #region 🔹 Get Drag Setting
        private static string GetDragSetting(MouseButtons button, bool ctrl, bool shift, EnvSousahouhouModel potato)
        {
            if (button == MouseButtons.Left)
            {
                if (ctrl && potato.LeftDrag2Ctrl) return potato.LeftDrag2;
                if (shift && potato.LeftDrag2Shift) return potato.LeftDrag2;
                if (ctrl && potato.LeftDrag3Ctrl) return potato.LeftDrag3;
                if (shift && potato.LeftDrag3Shift) return potato.LeftDrag3;
                return potato.LeftDrag1;
            }
            else if (button == MouseButtons.Right)
            {
                if (ctrl && potato.RightDrag2Ctrl) return potato.RightDrag2;
                if (shift && potato.RightDrag2Shift) return potato.RightDrag2;
                if (ctrl && potato.RightDrag3Ctrl) return potato.RightDrag3;
                if (shift && potato.RightDrag3Shift) return potato.RightDrag3;
                return potato.RightDrag1;
            }
            else // Middle
            {
                if (ctrl && potato.WheelDrag2Ctrl) return potato.WheelDrag2;
                if (shift && potato.WheelDrag2Shift) return potato.WheelDrag2;
                if (ctrl && potato.WheelDrag3Ctrl) return potato.WheelDrag3;
                if (shift && potato.WheelDrag3Shift) return potato.WheelDrag3;
                return potato.WheelDrag1;
            }
        }
        #endregion

        #region 🔹 Set Flags
        private static void SetActionFlags(string dragSetting, ref bool rotating, ref bool panning, ref bool zooming, ViewerHandle viewer, ref bool selecting)
        {
            rotating = panning = zooming = selecting = false;

            switch (dragSetting)
            {
                case "回転":
                case var s when s == (string)Application.Current.Resources["str_kaiten"]:
                    rotating = true;
                    break;

                case "平行移動":
                case var s when s == (string)Application.Current.Resources["str_heikouidou"]:
                    panning = true;
                    break;

                case "拡大縮小":
                case var s when s == (string)Application.Current.Resources["str_kakudaishukushou"]:
                    zooming = true;
                    break;

                case "範囲選択":   
                case var s when s == (string)Application.Current.Resources["str_hanisentaku"]:
                    selecting = true;
                    break;
            }
        }
        #endregion

        #region 🔹 Handle Mouse Move
        public static void HandleMouseMove(ViewerHandle viewer, MouseEventArgs e, MouseState state)
        {
            int dx = e.X - state.LastPos.X;
            int dy = e.Y - state.LastPos.Y;

            bool isLeftDown = (Control.MouseButtons & MouseButtons.Left) == MouseButtons.Left;
            bool isRightDown = (Control.MouseButtons & MouseButtons.Right) == MouseButtons.Right;
            bool isMiddleDown = (Control.MouseButtons & MouseButtons.Middle) == MouseButtons.Middle;

            // Rotate
            if ((state.LeftRotating && isLeftDown) ||
                (state.RightRotating && isRightDown) ||
                (state.WheelRotating && isMiddleDown))
                Rotate(viewer.ViewPtr, e.X, e.Y);

            // Pan
            if ((state.LeftPanning && isLeftDown) ||
                (state.RightPanning && isRightDown) ||
                (state.WheelPanning && isMiddleDown)) 
                Pan(viewer.ViewPtr, dx, -dy);

            // Zoom
            if ((state.LeftZoom && isLeftDown) ||
                (state.RightZoom && isRightDown) ||
                (state.WheelZoom && isMiddleDown)) 
                Zoom(viewer.ViewPtr, 1.0 + ((zoomdirection ? 1 : -1) * dy * 0.01));

            // ✅ Update last position only if a button is pressed
            if (isLeftDown || isRightDown || isMiddleDown)
                state.LastPos = e.Location;
        }

        #endregion

        #region 🔹 Handle Mouse Wheel
        public static void HandleMouseWheel(ViewerHandle viewer, MouseEventArgs e, MouseState state, EnvSousahouhouModel potato)
        {
            if (viewer?.NativeHandle == IntPtr.Zero) return;

            bool ctrl = (Control.ModifierKeys & Keys.Control) == Keys.Control;
            bool shift = (Control.ModifierKeys & Keys.Shift) == Keys.Shift;

            zoomdirection = potato.IsChecked;

            int dx = e.X - state.LastPos.X;
            int dy = e.Y - state.LastPos.Y;

            string action;
            if (ctrl && potato.WheelRotation2Ctrl)
                action = potato.WheelRotation2;
            else if (shift && potato.WheelRotation2Shift)
                action = potato.WheelRotation2;
            else if (ctrl && potato.WheelRotation3Ctrl)
                action = potato.WheelRotation3;
            else if (shift && potato.WheelRotation3Shift)
                action = potato.WheelRotation3;
            else
                action = potato.WheelRotation1;

            if (action == (string)Application.Current.Resources["str_kaiten"])
            {
                Rotate(viewer.ViewPtr, e.X, e.Y);
            }
            else if (action == (string)Application.Current.Resources["str_heikouidou"])
            {
                if (dx != 0 || dy != 0)
                {
                    Pan(viewer.ViewPtr, dx, -dy);
                    state.LastPos = e.Location;
                }
            }
            else if (action == (string)Application.Current.Resources["str_kakudaishukushou"])
            {
                if (viewer == null || viewer.NativeHandle == IntPtr.Zero || viewer.ViewPtr == IntPtr.Zero)
                    return;

                double factor = e.Delta > 0
                        ? (zoomdirection ? 0.8 : 1.2)
                        : (zoomdirection ? 1.2 : 0.8);
                Zoom(viewer.ViewPtr, factor);


                #region Keep for Review for AIS_TextLabel
                //// Get current OCCT view scale
                //double currentPixelsPerUnit = ShapeDrawer.GetViewZoomRatio(viewer.NativeHandle);


                //// Compute zoom percentage relative to 1.0 scale
                //double zoomPercent = currentPixelsPerUnit * 100.0;

                //// Print it to console
                //Console.WriteLine($"Zoom Factor: {currentPixelsPerUnit:F4}, Zoom Percentage: {zoomPercent:F5}%");


                //// Compute zoom ratio relative to previous
                //double zoomRatio = currentPixelsPerUnit / viewer.PreviousPixelsPerUnit;

                //// Update previous for next wheel event
                //viewer.PreviousPixelsPerUnit = currentPixelsPerUnit;

                //// Rescale all labels using proper zoom ratio
                //ShapeDrawer.RescaleTextHeight(viewer.NativeHandle, zoomRatio* zoomPercent);
                #endregion

            }
        }
        #endregion


        #region 🔹 Attach Mouse Events
        public static void Attach(Panel panel, ViewerHandle viewer, EnvSousahouhouModel model)
        {
            // enable face selection once at attach time
            ShapeDrawer.ActivateFaceSelection(viewer.NativeHandle);

            Rectangle rubberBand = Rectangle.Empty;
            bool isDragging = false;

            var mouseState = new MouseState();

            // Helper: Check if selection is active for a given button
            bool IsSelecting(MouseButtons btn) =>
                (btn == MouseButtons.Left && mouseState.LeftSelecting) ||
                (btn == MouseButtons.Right && mouseState.RightSelecting) ||
                (btn == MouseButtons.Middle && mouseState.WheelSelecting);

            bool IsLeftButtonClick(MouseButtons btn) => btn == MouseButtons.Left;
            bool IsRightButtonClick(MouseButtons btn) => btn == MouseButtons.Right;

            panel.BackColor = Color.Transparent;

            panel.MouseDown += (_, e) =>
            {
                mouseState.LastPos = e.Location;
                bool ctrl = (Control.ModifierKeys & Keys.Control) != 0;
                bool shift = (Control.ModifierKeys & Keys.Shift) != 0;

                SetMouseAction(viewer, e.Button, ctrl, shift, model, mouseState);

                if (IsSelecting(e.Button))
                {
                    isDragging = true;
                    rubberBand = new Rectangle(e.Location, Size.Empty);
                }
                isDragging = true;
                rubberBand = new Rectangle(e.Location, Size.Empty);
                if (IsLeftButtonClick(e.Button))
                {
                    OnMouseDown(viewer.NativeHandle, e.X, e.Y);
                }

            };

            panel.MouseMove += (_, e) =>
            {
                HandleMouseMove(viewer, e, mouseState);

                //if (IsSelecting(e.Button) && isDragging)
                if (isDragging)
                {
                    // Calculate new rectangle
                    Rectangle newRubberBand = Rectangle.FromLTRB(
                        Math.Min(mouseState.LastPos.X, e.X),
                        Math.Min(mouseState.LastPos.Y, e.Y),
                        Math.Max(mouseState.LastPos.X, e.X),
                        Math.Max(mouseState.LastPos.Y, e.Y)
                    );

                    // Invalidate only the union of old and new rectangles
                    panel.Invalidate(Rectangle.Union(rubberBand, newRubberBand));

                    // Store the new rubber band
                    rubberBand = newRubberBand;

                }
                ShapeDrawer.UpdateSelection(viewer.NativeHandle, e.X, e.Y);
                OnMouseMove(viewer.NativeHandle, e.X, e.Y);
                
            };
            panel.MouseUp += (_, e) =>
            {
                //if (IsSelecting(e.Button) && isDragging)
                if (isDragging)
                {
                    isDragging = false;
                    // Invalidate the last rubber band area
                    panel.Invalidate(rubberBand);
                    rubberBand = Rectangle.Empty;
                }
                if (IsLeftButtonClick(e.Button))
                {
                    ShapeDrawer.UpdateSelection(viewer.NativeHandle, e.X, e.Y);
                    OnMouseUp(viewer.NativeHandle, e.X, e.Y);
                }
                    
                ResetMouseFlags(mouseState);
                
            };

            panel.MouseWheel += (_, e) =>
            {
                HandleMouseWheel(viewer, e, mouseState, model);
            };
            panel.MouseEnter += (s, e) => panel.Focus();
            panel.KeyDown += (_, e) =>
            {
                if (e.KeyCode == Keys.A) 
                {
                    ResetView(viewer.NativeHandle, mouseState.LastPos.X, mouseState.LastPos.Y);
                }
            };

            // Panel Paint event to handle custom background and rubber band drawing
            panel.Paint += (_, e) =>
            {
                if (isDragging && !rubberBand.IsEmpty)
                {
                    using (var pen = new Pen(Color.Red, 2)
                    {
                        DashStyle = System.Drawing.Drawing2D.DashStyle.Dash
                    })
                    {
                        e.Graphics.SmoothingMode = System.Drawing.Drawing2D.SmoothingMode.AntiAlias;
                        e.Graphics.DrawRectangle(pen, rubberBand);
                    }
                }
            };

            panel.MouseClick += (s, e) =>
            {
    
            };
            panel.MouseDoubleClick += (s, e) =>
            {
                if (IsRightButtonClick(e.Button))
                {
                    ShapeDrawer.UpdateSelection(viewer.NativeHandle, e.X, e.Y, true); // update selection under cursor
                    ShapeDrawer.AlignViewToSelectedFace(viewer.NativeHandle);
                }
            };
            panel.Resize += (_, e) =>
            {
                if (viewer?.NativeHandle != IntPtr.Zero)
                {
                    ViewerManager.ResizeViewer(viewer.NativeHandle, panel.Width, panel.Height);
                }
            };

        }

        #endregion


        public static void HandleMouseHover(ViewerHandle viewer, MouseEventArgs e, MouseState state)
        {
            if (viewer?.NativeHandle == IntPtr.Zero || viewer.ViewPtr == IntPtr.Zero) return;

            // Get 2D screen coordinates
            int x = e.X;
            int y = e.Y;

            // Check for intersection (ray pick) and highlight the circle
            //HighlightCircleUnderMouse(viewer, x, y);
        }
        


    }
}
```
# 🥔DoubleBufferedPanel.cs
```csharp
public class DoubleBufferedPanel : Panel
{
    public DoubleBufferedPanel()
    {
        this.DoubleBuffered = true;
        this.SetStyle(ControlStyles.ResizeRedraw, true);
        this.UpdateStyles();
    }
}
```
# 🥔ReadDxfForm.cs
```csharp
using DXFReader.Core.Header;
using Fw.CADDrawing;
using Fw.Data;
using Fw.Data.Shape;
using Fw.Helpers;
using Fw.Models;
using Fw.StaticMenu.DynamicMenuItem.ViewModels;
using Fw.Workspace.ShapeDisplay.Document;
using OCCBridge;
using System.Globalization;
using System.IO;
using System.Linq.Expressions;
using System.Timers;
using System.Windows.Forms;
using System.Windows.Shapes;
using static Fw.Helpers.EntityDrawerHelper;
using static Fw.Helpers.MouseInteraction;
using static OCCBridge.ByblockDrawer;
using static OCCBridge.LineDrawer;
using static OCCBridge.MouseHandler;
using static OCCBridge.ShapeDrawer;
using static OCCBridge.TextDrawer;
using static OCCBridge.ViewerManager;
using Application = System.Windows.Application;

namespace Fw.Workspace.ShapeDisplay.Forms
{
    partial class ReadDxfForm
    {
        public ViewerHandle viewer { get; private set; }
        public Panel HostPanel { get; }

        public TransparentOverlayPanel OverlayPanel { get; private set; }

        public ReadDxfForm(FwData fwData, MainWindowViewModel vm)
        {
            HostPanel = new DoubleBufferedPanel
            {
                Dock = DockStyle.Fill,
                BorderStyle = BorderStyle.None,
                BackColor = Color.Transparent
            };
            HostPanel.BackColor = Color.Transparent;
            // wait for handle before creating viewer
            HostPanel.HandleCreated += (s, e) => InitializeViewer();
        }

        #region Countdown Overlay
        private Panel loadingOverlay;
        private Label countdownLabel;

        private async Task InitializeCountdownOverlay()
        {
            if (HostPanel == null) return;

            // Get WPF Color from resource
            var wpfColor = (System.Windows.Media.Color)Application.Current.FindResource("cor_ThemeDisabledForeground");

            // Convert to WinForms color
            var winFormsColor = System.Drawing.Color.FromArgb(wpfColor.A, wpfColor.R, wpfColor.G, wpfColor.B);

            // Use in WinForms Panel
            loadingOverlay = new System.Windows.Forms.Panel
            {
                BackColor = winFormsColor,
                Dock = DockStyle.Fill,
                Visible = false
            };

            // Label to show countdown number
            countdownLabel = new Label
            {
                AutoSize = false,
                TextAlign = ContentAlignment.MiddleCenter,
                Font = new Font("Arial", 36, FontStyle.Bold),
                ForeColor = Color.White,
                Dock = DockStyle.Fill,
                Text = "読み込み中．．．"
            };

            loadingOverlay.Controls.Add(countdownLabel);
            HostPanel.Controls.Add(loadingOverlay);
            loadingOverlay.BringToFront();
            await Application.Current.Dispatcher.InvokeAsync(() =>
            {
                loadingOverlay.Visible = true;  // Show overlay on UI thread
            });
        }
        #endregion

        public void InitializeViewer()
        {
            if (viewer != null) return; 

            var handle = HostPanel.Handle;
            var width = Math.Max(HostPanel.Width, 1);
            var height = Math.Max(HostPanel.Height, 1);

            viewer = ViewerManager.CreateViewer(handle, width, height);
        }

        #region DXF Helper
        EnvViewModel<EnvSousahouhouModel> viewModelSousahouhou;
        EnvViewModel<EnvHoujiyouModel> viewModelHoujiyou;

        // ----- Parser that returns line & circle lists -----
        private (
        List<(double cx, double cy, double semiMajor, double semiMinor, double rotationAngle, int color, string linetype)> ellipsesList,
        List<(List<(double x, double y, double z)> controlPoints, int color, int degree)> splinesList,
        List<(List<(double x, double y, double z, int color)> vertices, bool closed)> polylinesList,
        List<(double x, double y, double z, int color)> verticesList,
        List<(double x1, double y1, double x2, double y2, int color)> byBlocksList,
        List<(double x1, double y1, double x2, double y2, double x3, double y3, double x4, double y4, int color)> solidsList,
        List<(double cx, double cy, double r, double startAngle, double endAngle, int color, string linetype)> arcsList,
        List<(double x, double y, int color)> pointsList,
        List<(double x1, double y1, double x2, double y2, int color, string linetype)> linesList,
        List<(double cx, double cy, double r, int color, string linetype)> circlesList,
        List<(double x, double y, string value, double height, double rotation, int color)> textsList)
        ParseDxfEntities(string filePath)
        {
            var pairs = ReadDxfPairs(filePath);

            var ellipsesList = new List<(double cx, double cy, double semiMajor, double semiMinor, double rotationAngle, int color, string linetype)>(1024);
            var splinesList = new List<(List<(double x, double y, double z)> controlPoints, int color, int degree)>(1024);
            var polylinesList = new List<(List<(double x, double y, double z, int color)> vertices, bool closed)>(1024);
            var verticesList = new List<(double, double, double, int)>(4096);
            var byBlocksList = new List<(double, double, double, double, int)>(4096);
            var solidsList = new List<(double, double, double, double, double, double, double, double, int)>(1024);
            var arcsList = new List<(double, double, double, double, double, int, string)>(2048);
            var pointsList = new List<(double, double, int)>(2048);
            var linesList = new List<(double, double, double, double, int, string)>(4096);
            var circlesList = new List<(double, double, double, int, string)>(2048);
            var textsList = new List<(double, double, string, double, double, int)>(2048);

            bool inEntities = false;

            for (int i = 0; i < pairs.Count; i++)
            {
                var (code, value) = pairs[i];

                // wait until ENTITIES
                if (!inEntities)
                {
                    if (code == "0" && value.Equals("SECTION", StringComparison.OrdinalIgnoreCase)
                        && i + 1 < pairs.Count)
                    {
                        var (c2, v2) = pairs[++i];
                        if (c2 == "2" && v2.Equals("ENTITIES", StringComparison.OrdinalIgnoreCase))
                            inEntities = true;
                    }
                    continue;
                }

                if (code != "0") continue;

                string entity = value.ToUpperInvariant();
                if (entity == "ENDSEC") break;

                // working variables
                double x1 = 0, y1 = 0, x2 = 0, y2 = 0, x3 = 0, y3 = 0, x4 = 0, y4 = 0;
                double cx = 0, cy = 0, r = 0, startAngle = 0, endAngle = 0, semiMajor = 0, semiMinor = 0, rotationAngle = 0;
                double tx = 0, ty = 0, height = 0, rotation = 0;
                double px = 0, py = 0, pz = 0;
                string textValue = string.Empty;
                int color = 7;
                
                string linetype = "CONTINUOUS";

                // --- POLYLINE special handling ---
                if (entity == "POLYLINE")
                {
                    var currentVertices = new List<(double x, double y, double z, int color)>(32);
                    bool isClosed = false;
                    int localColor = 7;

                    i++; // move to next pair after POLYLINE
                    while (i < pairs.Count)
                    {
                        var (c, v) = pairs[i];

                        if (c == "0" && v.Equals("SEQEND", StringComparison.OrdinalIgnoreCase))
                        {
                            i++; // consume SEQEND
                            break;
                        }

                        if (c == "0" && v.Equals("VERTEX", StringComparison.OrdinalIgnoreCase))
                        {
                            double vx = 0, vy = 0, vz = 0; int vcolor = localColor;

                            // read attributes of this vertex
                            i++; // move to first attribute after VERTEX
                            while (i < pairs.Count)
                            {
                                var (vc, vv) = pairs[i];
                                if (vc == "0") break; // next entity starts here

                                if (vc == "10") double.TryParse(vv, NumberStyles.Float, CultureInfo.InvariantCulture, out vx);
                                else if (vc == "20") double.TryParse(vv, NumberStyles.Float, CultureInfo.InvariantCulture, out vy);
                                else if (vc == "30") double.TryParse(vv, NumberStyles.Float, CultureInfo.InvariantCulture, out vz);
                                else if (vc == "62") int.TryParse(vv, out vcolor);

                                i++;
                            }

                            currentVertices.Add((vx, vy, vz, vcolor));
                            continue; // don’t increment i again here; loop handles it
                        }

                        // flags or color for the polyline itself
                        if (c == "70" && int.TryParse(v, out int flag)) isClosed = (flag & 1) != 0;
                        else if (c == "62") int.TryParse(v, out localColor);

                        i++;
                    }

                    if (currentVertices.Count > 0)
                        polylinesList.Add((currentVertices, isClosed));

                    i--; // so the outer for sees the right next record
                    continue;
                }

                #region --- SPLINE special handling --- 
                /**** Got error (OpenCASCADE error: BSpline curve: Knots interval values too close) so comment up for future study *****
                if (entity == "SPLINE")
                {
                    int localColor = 7;
                    List<(double x, double y, double z)> controlPoints = new List<(double, double, double)>();
                    int splineDegree = 0; // Degree variable to hold the spline degree

                    i++; // move to next pair after SPLINE
                    while (i < pairs.Count)
                    {
                        var (c, v) = pairs[i];

                        // Check for end of the sequence (SEQEND)
                        if (c == "0" && v.Equals("SEQEND", StringComparison.OrdinalIgnoreCase))
                        {
                            i++; // consume SEQEND
                            break;
                        }

                        // Check for SPLINE degree (if present in the data)
                        if (c == "70") // DXF code for SPLINE degree
                        {
                            int.TryParse(v, out splineDegree); // Parse the degree of the spline
                            Console.WriteLine($"Spline Degree: {splineDegree}");
                            i++; // move to the next pair
                            continue;
                        }

                        // Check for CONTROL_POINT entities
                        if (c == "0" && v.Equals("SPLINE", StringComparison.OrdinalIgnoreCase))
                        {
                            double vx = 0, vy = 0, vz = 0;

                            i++; // move to first attribute after CONTROL_POINT
                            while (i < pairs.Count)
                            {
                                var (vc, vv) = pairs[i];

                                // Check for the next entity
                                if (vc == "0") break; // next entity starts here

                                // Read the control point attributes
                                if (vc == "10") double.TryParse(vv, NumberStyles.Float, CultureInfo.InvariantCulture, out vx);
                                else if (vc == "20") double.TryParse(vv, NumberStyles.Float, CultureInfo.InvariantCulture, out vy);
                                else if (vc == "30") double.TryParse(vv, NumberStyles.Float, CultureInfo.InvariantCulture, out vz);

                                i++; // increment i to process the next pair
                            }

                            //Console.WriteLine($"Parsed Control Point: X={vx}, Y={vy}, Z={vz}");

                            // Add the control point to the list if it was successfully parsed
                            if (vx != 0 || vy != 0 || vz != 0)
                            {
                                controlPoints.Add((vx, vy, vz));
                            }
                            continue; // don’t increment i again here; loop handles it
                        }

                        // Handle the spline color (if applicable)
                        if (c == "62") int.TryParse(v, out localColor);

                        i++; // move to the next pair
                    }

                    // Add the spline data to the list if we have any control points
                    if (controlPoints.Count > 0)
                    {
                        splinesList.Add((controlPoints, localColor, splineDegree)); // Include the degree in the spline data
                    }

                    i--; // so the outer loop sees the right next record
                    continue;
                }
                ****/
                #endregion

                // --- ELLIPSE special handling --- 
                if (entity == "ELLIPSE")
                {
                    i++; // move to next pair after ELLIPSE
                    while (i < pairs.Count)
                    {
                        var (c, v) = pairs[i];

                        // End of entity
                        if (c == "0") break;

                        if (c == "10") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out cx); // X center
                        else if (c == "20") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out cy); // Y center
                        else if (c == "40") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out semiMajor); // Semi-major axis
                        else if (c == "41") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out semiMinor); // Semi-minor axis
                        else if (c == "50") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out rotationAngle); // Rotation angle
                        else if (c == "62") int.TryParse(v, out color); // Color
                        else if (c == "6") linetype = v; // Line type

                        i++;
                    }

                    // Add the parsed ellipse data to the ellipsesList
                    ellipsesList.Add((cx, cy, semiMajor, semiMinor, rotationAngle, color, linetype));
                    i--; // so the outer loop sees the right next record
                    continue;
                }

                // --- normal entity loop ---
                for (++i; i < pairs.Count; i++)
                {
                    var (c, v) = pairs[i];
                    if (c == "0") { i--; break; }

                    double dval = 0; int ival = 0;
                    double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out dval);
                    int.TryParse(v, out ival);

                    switch (entity)
                    {
                        case "SOLID":
                            if (c == "10") x1 = dval;
                            else if (c == "20") y1 = dval;
                            else if (c == "11") x2 = dval;
                            else if (c == "21") y2 = dval;
                            else if (c == "12") x3 = dval;
                            else if (c == "22") y3 = dval;
                            else if (c == "13") x4 = dval;
                            else if (c == "23") y4 = dval;
                            else if (c == "62") color = ival;
                            break;

                        case "ARC":
                            if (c == "10") cx = dval;
                            else if (c == "20") cy = dval;
                            else if (c == "40") r = dval;
                            else if (c == "50") startAngle = dval;
                            else if (c == "51") endAngle = dval;
                            else if (c == "62") color = ival;
                            else if (c == "6") linetype = v;
                            break;

                        case "POINT":
                            if (c == "10") px = dval;
                            else if (c == "20") py = dval;
                            else if (c == "62") color = ival;
                            break;

                        case "LINE":
                            if (c == "10") x1 = dval;
                            else if (c == "20") y1 = dval;
                            else if (c == "11") x2 = dval;
                            else if (c == "21") y2 = dval;
                            else if (c == "62") color = ival;
                            else if (c == "6") linetype = v;
                            break;

                        case "CIRCLE":
                            if (c == "10") cx = dval;
                            else if (c == "20") cy = dval;
                            else if (c == "40") r = dval;
                            else if (c == "62") color = ival;
                            else if (c == "6") linetype = v;
                            break;

                        case "TEXT":
                            if (c == "10") tx = dval;
                            else if (c == "20") ty = dval;
                            else if (c == "1") textValue = v;
                            else if (c == "40") height = dval;
                            else if (c == "50") rotation = dval;
                            else if (c == "62") color = ival;
                            break;

                        case "BYBLOCK":
                            if (c == "10") x1 = dval;
                            else if (c == "20") y1 = dval;
                            else if (c == "11") x2 = dval;
                            else if (c == "21") y2 = dval;
                            else if (c == "62") color = ival;
                            break;

                        case "VERTEX":
                            if (c == "10") x1 = dval;
                            else if (c == "20") y1 = dval;
                            else if (c == "30") pz = dval;
                            else if (c == "62") color = ival;
                            break;
                    }
                }

                // finalize
                switch (entity)
                {
                    case "SOLID":
                        solidsList.Add((x1, y1, x2, y2, x3, y3, x4, y4, color));
                        break;
                    case "ARC":
                        arcsList.Add((cx, cy, r, startAngle, endAngle, color, linetype));
                        break;
                    case "POINT":
                        pointsList.Add((px, py, color));
                        break;
                    case "LINE":
                        linesList.Add((x1, y1, x2, y2, color, linetype));
                        break;
                    case "CIRCLE":
                        circlesList.Add((cx, cy, r, color, linetype));
                        break;
                    case "TEXT":
                        textsList.Add((tx, ty, textValue, height, rotation, color));
                        break;
                    case "BYBLOCK":
                        byBlocksList.Add((x1, y1, x2, y2, color));
                        break;
                    case "VERTEX":
                        verticesList.Add((x1, y1, pz, color));
                        break;
                }
            }

            return (ellipsesList, splinesList, polylinesList, verticesList, byBlocksList,
                    solidsList, arcsList, pointsList,
                    linesList, circlesList, textsList);
        }




        // ----- Read file off UI thread & batch draw -----
        public async Task Load_DXF(string filePath)
        {
            if (viewer == null) return; // viewer not ready yet

            if (string.IsNullOrEmpty(filePath) || !File.Exists(filePath)) return;

            try
            {
                await Application.Current.Dispatcher.InvokeAsync(() =>
                {
                    InitializeCountdownOverlay();
                });

                // parse on background thread
                var (ellipsesList, splinesList, polylinesList, verticesList, byBlocksList, solidsList, arcsList, pointsList, linesList, circlesList, textsListRaw) = await Task.Run(() => ParseDxfEntities(filePath));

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
                        await ByBlock(viewer, byBlockBatch);
                    });
                }

                // Batch and draw polylines
                if (verticesList?.Count > 0)
                {
                    await DrawEntitiesBatch(verticesList, async (batch) =>
                    {
                        var vertexBatch = batch.Select(v => (v.x, v.y, 0.0, 0.0, 0.0, 0.0, v.color)).ToList();
                        await Vertex(viewer,vertexBatch);  // Replace with actual method for drawing vertices
                    });
                    
                }

                foreach (var (vertices, closed) in polylinesList)
                {
                    await Polyline(viewer, vertices, closed);
                }

                // Batch and draw solids
                if (solidsList?.Count > 0)
                {
                    await DrawEntitiesBatch(solidsList, async (batch) =>
                    {
                        await Solid(viewer, batch); 
                    });
                }

                // Batch and draw arcs
                if (arcsList?.Count > 0)
                {
                    await DrawEntitiesBatch(arcsList, async (batch) =>
                    {
                        await Arc(viewer, batch); 
                    });
                }

                // Batch and draw points
                if (pointsList?.Count > 0)
                {
                    await DrawEntitiesBatch(pointsList, async (batch) =>
                    {
                        await Point(viewer, batch);
                    });
                }

                // Batch and draw lines
                if (linesList?.Count > 0)
                {
                    await DrawEntitiesBatch(linesList, async (batch) =>
                    {
                        await Line(viewer, batch); 
                    });
                }

                // Batch and draw circles
                if (circlesList?.Count > 0)
                {
                    await DrawEntitiesBatch(circlesList, async (batch) =>
                    {
                        await Circle(viewer, batch); 
                    });
                }

                // --- Batch and Draw Ellipses ---
                if (ellipsesList?.Count > 0)
                {
                    await DrawEntitiesBatch(ellipsesList, async (batch) =>
                    {
                        await Ellipse(viewer, batch);
                    });
                }

                // --- Draw SPLINES ---
                if (splinesList?.Count > 0)
                {
                    await DrawEntitiesBatch(splinesList, async (batch) =>
                    {
                        // Handle drawing of splines here
                        foreach (var (controlPoints, color, degree) in batch)
                        {
                            // Assuming `DrawSpline` is a method to draw splines that takes control points, color, and degree
                            await Spline(viewer, controlPoints, color, degree);
                        }
                    });
                }


                // --- Prepare Texts for DrawTextBatch ---
                if (textsListRaw?.Count > 0 && viewer?.NativeHandle != IntPtr.Zero)
                {
                    await DrawEntitiesBatch(textsListRaw, async (batch) =>
                    {
                        await Text(viewer, batch);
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
                await Application.Current.Dispatcher.InvokeAsync(() =>
                {
                    loadingOverlay.Visible = false;
                });
                ShapeDrawer.ResetView(viewer.NativeHandle);
            }
        }
        #endregion

    }
}
```

# 🥔EntityDrawerHelper.cs
```csharp
using OCCBridge;
using System.IO;

namespace Fw.Helpers
{
    public static class EntityDrawerHelper
    {
        public static readonly Dictionary<int, object> _dxfShapeDict = new();
        public static int _nextShapeId = 1; // incremental unique ID for each shape

        private const int BatchSize = 5000;

        public static IEnumerable<(string code, string value)> EnumerateDxfPairs(TextReader sr)
        {
            string? code;
            while ((code = sr.ReadLine()) != null)
            {
                string? value = sr.ReadLine();
                if (value == null)
                    yield break;

                yield return (code.Trim(), value.Trim());
            }
        }

        public static List<(string code, string value)> ReadDxfPairs(string path)
        {
            var pairs = new List<(string code, string value)>(8192);
            using var sr = new StreamReader(path);
            string? code;
            while ((code = sr.ReadLine()) != null)
            {
                string? value = sr.ReadLine();
                if (value == null) break;
                pairs.Add((code.Trim(), value.Trim()));
            }
            return pairs;
        }


        public static IEnumerator<(string Code, string Value)> PushBack(
        IEnumerator<(string Code, string Value)> enumerator,
        (string Code, string Value) current)
        {
            // Create a new enumerator with the "pushed back" item
            IEnumerable<(string, string)> Inner()
            {
                yield return current;
                while (enumerator.MoveNext())
                    yield return enumerator.Current;
            }
            return Inner().GetEnumerator();
        }

        // A method to handle batching and drawing
        public static async Task DrawEntitiesBatch<T>(List<T> entitiesList, Func<List<T>, Task> drawBatchFunc)
        {
            var batch = new List<T>(BatchSize);

            foreach (var entity in entitiesList)
            {
                batch.Add(entity);
                if (batch.Count >= BatchSize)
                {
                    await drawBatchFunc(batch);  // Call drawing method
                    batch.Clear();  // Clear the batch
                    await Task.Yield();  // Yield for UI update
                }
            }

            // Handle any remaining items
            if (batch.Count > 0)
            {
                await drawBatchFunc(batch);
            }
        }
        // ----- Color mapper -----
        public static (byte r, byte g, byte b) AcadColorToRgb(int index)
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

        public static async Task Spline(ViewerHandle viewer, List<(double x, double y, double z)> controlPoints, int color, int degree)
        {
            if (controlPoints == null || controlPoints.Count < 2 || viewer?.ContextPtr == IntPtr.Zero) return;

            int n = controlPoints.Count;

            // Prepare the arrays for coordinates (assuming z-coordinates are provided)
            double[] xArr = controlPoints.Select(p => p.x).ToArray();
            double[] yArr = controlPoints.Select(p => p.y).ToArray();
            double[] zArr = controlPoints.Select(p => p.z).ToArray();

            // Prepare the color array (RGB values from AcadColor)
            int[] rArr = controlPoints.Select(p => (int)AcadColorToRgb(color).r).ToArray();
            int[] gArr = controlPoints.Select(p => (int)AcadColorToRgb(color).g).ToArray();
            int[] bArr = controlPoints.Select(p => (int)AcadColorToRgb(color).b).ToArray();

            // Transparency array (assuming fully opaque for splines)
            double[] transparencyArr = new double[n]; // All 0 (fully opaque)
            for (int i = 0; i < n; i++) transparencyArr[i] = 0.0; // 0 = opaque, 1 = transparent

            // Draw the spline using an external API (assumed to be available in your viewer)
            var ids = SplineDrawer.DrawSplineBatch(
                viewer.ContextPtr,
                xArr, yArr, zArr,
                rArr, gArr, bArr,
                transparencyArr, degree); // Pass the degree here

            // Store the IDs of the drawn spline entities (optional, for reference)
            for (int i = 0; i < ids.Length; i++)
                _dxfShapeDict[ids[i]] = new { Type = "Spline", Data = controlPoints[i] };
        }



        public static async Task Polyline(ViewerHandle viewer, List<(double x, double y, double z, int color)> polylineVertices, bool isClosed)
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


        public static async Task Vertex(ViewerHandle viewer, List<(double x, double y, double z1, double z2, double z3, double z4, int color)> batch)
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

        public static async Task Text(ViewerHandle viewer, List<(double x, double y, string value, double height, double rotation, int color)> textsListRaw)
        {
            int n = textsListRaw.Count;

            // Prepare arrays
            double[] x = textsListRaw.Select(t => t.x).ToArray();
            double[] y = textsListRaw.Select(t => t.y).ToArray();
            double[] z = new double[n]; // 2D DXF, Z = 0
            string[] textVals = textsListRaw.Select(t => t.value ?? "").ToArray();
            double[] heights = textsListRaw.Select(t => t.height).ToArray();
            double[] rotations = textsListRaw.Select(t => t.rotation).ToArray();
            double[] widthFactors = Enumerable.Repeat(1.0, n).ToArray();  // Default width factor = 1.0

            // Prepare RGB colors
            var rgbList = textsListRaw.Select(t => AcadColorToRgb(t.color)).ToArray();
            int[] r = rgbList.Select(c => (int)c.r).ToArray();
            int[] g = rgbList.Select(c => (int)c.g).ToArray();
            int[] b = rgbList.Select(c => (int)c.b).ToArray();

            // Transparency (opaque)
            double[] transparency = new double[n];

            // Call the method to draw texts
            TextDrawer.DrawTextBatch(
                viewer.NativeHandle,
                x, y, z,
                textVals,
                heights,
                rotations,
                widthFactors,
                r, g, b,
                transparency,
                1.0 // scene scale
            );
        }

        public static async Task ByBlock(ViewerHandle viewer, List<(double x1, double y1, double z1, double x2, double y2, double z2, int color)> batch)
        {
            if (batch == null || batch.Count == 0 || viewer?.ContextPtr == IntPtr.Zero) return;

            int n = batch.Count;

            // Prepare the arrays for coordinates
            double[] x1Arr = batch.Select(b => b.x1).ToArray();
            double[] y1Arr = batch.Select(b => b.y1).ToArray();
            double[] z1Arr = new double[n];  // Z is assumed to be 0 by default

            double[] x2Arr = batch.Select(b => b.x2).ToArray();
            double[] y2Arr = batch.Select(b => b.y2).ToArray();
            double[] z2Arr = new double[n];

            // Colors
            int[] rArr = batch.Select(b => (int)AcadColorToRgb(b.color).r).ToArray();
            int[] gArr = batch.Select(b => (int)AcadColorToRgb(b.color).g).ToArray();
            int[] bArr = batch.Select(b => (int)AcadColorToRgb(b.color).b).ToArray();

            // Transparency
            double[] tArr = new double[n]; // Default transparency (0 = fully opaque)

            // Call the method that interfaces with OpenCASCADE
            var ids = ByblockDrawer.DrawByblockBatch(
                viewer.ContextPtr,
                x1Arr, y1Arr, z1Arr,
                x2Arr, y2Arr, z2Arr,
                rArr, gArr, bArr,
                tArr);

            // Store the IDs of the drawn entities in the dictionary
            for (int i = 0; i < ids.Length; i++)
                _dxfShapeDict[ids[i]] = new { Type = "ByBlock", Data = batch[i] };
        }

        public static async Task Solid(ViewerHandle viewer, List<(double x1, double y1, double x2, double y2, double x3, double y3, double x4, double y4, int color)> batch)
        {
            if (batch == null || batch.Count == 0 || viewer?.ContextPtr == IntPtr.Zero) return;

            int n = batch.Count;
            double[] x1Arr = batch.Select(s => s.x1).ToArray();
            double[] y1Arr = batch.Select(s => s.y1).ToArray();
            double[] z1Arr = new double[n];

            double[] x2Arr = batch.Select(s => s.x2).ToArray();
            double[] y2Arr = batch.Select(s => s.y2).ToArray();
            double[] z2Arr = new double[n];

            double[] x3Arr = batch.Select(s => s.x3).ToArray();
            double[] y3Arr = batch.Select(s => s.y3).ToArray();
            double[] z3Arr = new double[n];

            double[] x4Arr = batch.Select(s => s.x4).ToArray();
            double[] y4Arr = batch.Select(s => s.y4).ToArray();
            double[] z4Arr = new double[n];

            int[] rArr = batch.Select(s => (int)AcadColorToRgb(s.color).r).ToArray();
            int[] gArr = batch.Select(s => (int)AcadColorToRgb(s.color).g).ToArray();
            int[] bArr = batch.Select(s => (int)AcadColorToRgb(s.color).b).ToArray();
            double[] tArr = new double[n];

            var ids = SolidDrawer.DrawSolidBatch(
                viewer.ContextPtr,
                x1Arr, y1Arr, z1Arr,
                x2Arr, y2Arr, z2Arr,
                x3Arr, y3Arr, z3Arr,
                x4Arr, y4Arr, z4Arr,
                rArr, gArr, bArr,
                tArr);

            for (int i = 0; i < ids.Length; i++)
                _dxfShapeDict[ids[i]] = new { Type = "Solid", Data = batch[i] };
        }

        public static async Task Arc(ViewerHandle viewer, List<(double cx, double cy, double r, double startAngle, double endAngle, int color, string lineType)> batch)
        {
            if (batch == null || batch.Count == 0 || viewer?.ContextPtr == IntPtr.Zero)
                return;

            int n = batch.Count;
            double[] xArr = batch.Select(a => a.cx).ToArray();
            double[] yArr = batch.Select(a => a.cy).ToArray();
            double[] zArr = new double[n];
            double[] rArr = batch.Select(a => a.r).ToArray();
            double[] startArr = batch.Select(a => a.startAngle).ToArray();
            double[] endArr = batch.Select(a => a.endAngle).ToArray();
            int[] cR = batch.Select(a => (int)AcadColorToRgb(a.color).r).ToArray();
            int[] cG = batch.Select(a => (int)AcadColorToRgb(a.color).g).ToArray();
            int[] cB = batch.Select(a => (int)AcadColorToRgb(a.color).b).ToArray();
            double[] tArr = new double[n];
            string[] lineTypeArr = batch.Select(a => a.lineType ?? "CONTINUOUS").ToArray();

            var ids = ArcDrawer.DrawArcBatch(
                viewer.ContextPtr,
                xArr, yArr, zArr,
                rArr,
                startArr, endArr,
                lineTypeArr,
                cR, cG, cB,
                tArr);

            for (int i = 0; i < ids.Length; i++)
                _dxfShapeDict[ids[i]] = new { Type = "Arc", Data = batch[i] };
        }

        public static async Task Point(ViewerHandle viewer, List<(double x, double y, int color)> batch)
        {
            if (batch == null || batch.Count == 0 || viewer?.ContextPtr == IntPtr.Zero)
                return;

            int n = batch.Count;
            double[] xArr = batch.Select(p => p.x).ToArray();
            double[] yArr = batch.Select(p => p.y).ToArray();
            double[] zArr = new double[n]; // 2D, so Z=0

            var rgb = batch.Select(p => AcadColorToRgb(p.color)).ToArray();
            int[] rArr = rgb.Select(c => (int)c.r).ToArray();
            int[] gArr = rgb.Select(c => (int)c.g).ToArray();
            int[] bArr = rgb.Select(c => (int)c.b).ToArray();
            double[] tArr = new double[n]; // no transparency

            var ids = PointDrawer.DrawPointBatch(
                viewer.ContextPtr,
                xArr, yArr, zArr,
                rArr, gArr, bArr,
                tArr);

            for (int i = 0; i < ids.Length; i++)
                _dxfShapeDict[ids[i]] = new { Type = "Point", Data = batch[i] };
        }

        public static async Task Line(ViewerHandle viewer, List<(double x1, double y1, double x2, double y2, int color, string lineType)> batch)
        {
            if (batch == null || batch.Count == 0 || viewer?.ContextPtr == IntPtr.Zero)
                return;

            int n = batch.Count;
            double[] x1Arr = batch.Select(b => b.x1).ToArray();
            double[] y1Arr = batch.Select(b => b.y1).ToArray();
            double[] z1Arr = new double[n];
            double[] x2Arr = batch.Select(b => b.x2).ToArray();
            double[] y2Arr = batch.Select(b => b.y2).ToArray();
            double[] z2Arr = new double[n];
            int[] rArr = batch.Select(b => (int)AcadColorToRgb(b.color).r).ToArray();
            int[] gArr = batch.Select(b => (int)AcadColorToRgb(b.color).g).ToArray();
            int[] bArr = batch.Select(b => (int)AcadColorToRgb(b.color).b).ToArray();
            double[] tArr = new double[n];

            string[] lineTypeArr = batch.Select(b => b.lineType ?? "CONTINUOUS").ToArray();

            var ids = LineDrawer.DrawLineBatch(
                viewer.ContextPtr,
                x1Arr, y1Arr, z1Arr,
                x2Arr, y2Arr, z2Arr,
                lineTypeArr,
                rArr, gArr, bArr, tArr);
            for (int i = 0; i < ids.Length; i++)
                _dxfShapeDict[ids[i]] = new { Type = "Line", Data = batch[i] };

        }

        public static async Task Circle(ViewerHandle viewer, List<(double cx, double cy, double r, int color, string lineType)> batch)
        {
            if (batch == null || batch.Count == 0 || viewer?.ContextPtr == IntPtr.Zero)
                return;

            int n = batch.Count;
            double[] xArr = batch.Select(c => c.cx).ToArray();
            double[] yArr = batch.Select(c => c.cy).ToArray();
            double[] zArr = new double[n];
            double[] rArr = batch.Select(c => c.r).ToArray();
            int[] cR = batch.Select(c => (int)AcadColorToRgb(c.color).r).ToArray();
            int[] cG = batch.Select(c => (int)AcadColorToRgb(c.color).g).ToArray();
            int[] cB = batch.Select(c => (int)AcadColorToRgb(c.color).b).ToArray();
            double[] tArr = new double[n];

            string[] lineTypeArr = batch.Select(b => b.lineType ?? "CONTINUOUS").ToArray();

            var ids = CircleDrawer.DrawCircleBatch(
                viewer.ContextPtr,
                xArr, yArr, zArr,
                rArr,
                lineTypeArr,
                cR, cG, cB, tArr);
            for (int i = 0; i < ids.Length; i++)
                _dxfShapeDict[ids[i]] = new { Type = "Circle", Data = batch[i] };

        }

        public static async Task Ellipse(ViewerHandle viewer, List<(double cx, double cy, double semiMajor, double semiMinor, double rotationAngle, int color, string lineType)> batch)
        {
            if (batch == null || batch.Count == 0 || viewer?.ContextPtr == IntPtr.Zero)
                return;

            int n = batch.Count;
            double[] xArr = batch.Select(c => c.cx).ToArray();
            double[] yArr = batch.Select(c => c.cy).ToArray();
            double[] zArr = new double[n];  // Assuming 0 for z coordinate (planar ellipses)
            double[] semiMajorArr = batch.Select(c => c.semiMajor).ToArray();
            double[] semiMinorArr = batch.Select(c => c.semiMinor).ToArray();
            double[] rotationAngleArr = batch.Select(c => c.rotationAngle).ToArray();
            int[] cR = batch.Select(c => (int)AcadColorToRgb(c.color).r).ToArray();
            int[] cG = batch.Select(c => (int)AcadColorToRgb(c.color).g).ToArray();
            int[] cB = batch.Select(c => (int)AcadColorToRgb(c.color).b).ToArray();
            double[] tArr = new double[n];  // Assuming no transparency (can be adjusted if needed)

            string[] lineTypeArr = batch.Select(b => b.lineType ?? "CONTINUOUS").ToArray();

            var ids = EllipseDrawer.DrawEllipseBatch(
                viewer.ContextPtr,
                xArr, yArr, zArr,
                semiMajorArr, semiMinorArr, rotationAngleArr,
                lineTypeArr,
                cR, cG, cB, tArr);

            for (int i = 0; i < ids.Length; i++)
                _dxfShapeDict[ids[i]] = new { Type = "Ellipse", Data = batch[i] };
        }

    }

}

```