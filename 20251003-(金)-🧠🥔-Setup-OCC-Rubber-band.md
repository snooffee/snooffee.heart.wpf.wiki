# MouseCursor.h
```cpp
#pragma once
#include <vcclr.h>
#using <System.Windows.Forms.dll>
using namespace System::Windows::Forms;

namespace OCCBridge
{
    enum class CursorType {
        Default,
        Crosshair
    };

    class MouseCursor
    {
    public:
        static void SetCustomCursor(NativeViewerHandle* native, CursorType type);
        static void DrawRubberBandRectangle(NativeViewerHandle* native, int xMin, int yMin, int xMax, int yMax);
    };
}
```

# MouseCursor.cpp
```cpp
#include "pch.h"
#include "NativeViewerHandle.h"
#include "MouseCursor.h"
#include <Graphic3d_ArrayOfSegments.hxx>
#include <Graphic3d_Structure.hxx>
#include <Graphic3d_StructureManager.hxx>
#include <Graphic3d_Group.hxx>

#include <V3d_Viewer.hxx>
#include <V3d_View.hxx>

#using <System.Windows.Forms.dll>
using namespace System::Windows::Forms;

using namespace OCCBridge;

void MouseCursor::SetCustomCursor(NativeViewerHandle* native, CursorType type)
{
    if (!native) return;

    Control^ winFormsControl = native->hostControl;

    if (winFormsControl == nullptr || !winFormsControl->Visible)
    {
        System::Diagnostics::Debug::WriteLine("hostControl is null or not visible");
        return;
    }

    switch (type)
    {
    case CursorType::Crosshair:
        winFormsControl->Cursor = Cursors::Cross;
        break;
    case CursorType::Default:
        winFormsControl->Cursor = Cursors::Default;
        break;
    }
}

void MouseCursor::DrawRubberBandRectangle(NativeViewerHandle* native, int xMin, int yMin, int xMax, int yMax)
{
    if (!native || native->view.IsNull()) return;

    Handle(V3d_View) view = native->view;

    // Convert screen points to view coordinates
    Standard_Real x1, y1, z1;
    view->Convert(xMin, yMin, x1, y1, z1);

    Standard_Real x2, y2, z2;
    view->Convert(xMax, yMin, x2, y2, z2);

    Standard_Real x3, y3, z3;
    view->Convert(xMax, yMax, x3, y3, z3);

    Standard_Real x4, y4, z4;
    view->Convert(xMin, yMax, x4, y4, z4);

    gp_Pnt p1(x1, y1, z1);
    gp_Pnt p2(x2, y2, z2);
    gp_Pnt p3(x3, y3, z3);
    gp_Pnt p4(x4, y4, z4);

    // Clear previous overlay
    if (!native->rubberBandOverlay.IsNull()) {
        native->rubberBandOverlay->Erase();
        native->rubberBandOverlay.Nullify();
    }

    // Create new structure on top overlay
    Handle(Graphic3d_StructureManager) structMgr = view->Viewer()->StructureManager();
    native->rubberBandOverlay = new Graphic3d_Structure(structMgr);
    native->rubberBandOverlay->SetZLayer(Graphic3d_ZLayerId_Top);
    native->rubberBandOverlay->SetDisplayPriority(10); // optional

    native->rubberBandGroup = native->rubberBandOverlay->NewGroup();

    // Build rectangle using segments
    Handle(Graphic3d_ArrayOfSegments) segments = new Graphic3d_ArrayOfSegments(8);

    segments->AddVertex(p1);
    segments->AddVertex(p2);

    segments->AddVertex(p2);
    segments->AddVertex(p3);

    segments->AddVertex(p3);
    segments->AddVertex(p4);

    segments->AddVertex(p4);
    segments->AddVertex(p1); // Close the loop

    Handle(Prs3d_LineAspect) lineAspect = new Prs3d_LineAspect(
        Quantity_Color(1.0, 0.0, 0.0, Quantity_TOC_RGB), Aspect_TOL_SOLID, 1.0);

    native->rubberBandGroup->SetPrimitivesAspect(lineAspect->Aspect());
    native->rubberBandGroup->AddPrimitiveArray(segments);

    native->rubberBandOverlay->Display();
}

```

# MouseHandler.cpp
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
void MouseHandler::OnMouseDown(IntPtr viewerHandlePtr, int x, int y, bool multipleselect)
{
    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || !native->view) {
        std::cout << "Invalid NativeViewerHandle or view!" << std::endl;
        return;
    }

    if (multipleselect) 
    {
        native->isDragging = true;
        native->dragStartX = x;
        native->dragStartY = y;
    }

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

    //context->UpdateCurrentViewer();
    //view->Redraw();
}

// Mouse move
void MouseHandler::OnMouseMove(IntPtr viewerHandlePtr, int x, int y)
{
    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    //if (!native || !native->isSelecting) return;
    if (!native || !native->view)
        return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    if (native->isDragging)
    {
        native->dragEndX = x;
        native->dragEndY = y;

        // Redraw the scene and draw rectangle in overlay
        view->Redraw();

        int xMin = std::min(native->dragStartX, native->dragEndX);
        int yMin = std::min(native->dragStartY, native->dragEndY);
        int xMax = std::max(native->dragStartX, native->dragEndX);
        int yMax = std::max(native->dragStartY, native->dragEndY);

        // Set color and draw rectangle
        Quantity_Color red(1.0, 0.0, 0.0, Quantity_TOC_RGB);  // Red color
        MouseCursor::DrawRubberBandRectangle(native, xMin, yMin, xMax, yMax);

        native->view->Redraw(); // Important: update the view to draw overlay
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

    if (native->isDragging && native->dragEndX != 0)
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
        native->dragEndX = 0;

        // Clear rubber band overlay
        if (!native->rubberBandOverlay.IsNull()) {
            native->rubberBandOverlay->Erase();
            native->rubberBandOverlay.Nullify();
            native->rubberBandGroup.Nullify();
        }
        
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

    context->UpdateCurrentViewer();
    view->Redraw();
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

# MouseInteractionHelper.cs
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

                if (IsLeftButtonClick(e.Button)) OnMouseDown(viewer.NativeHandle, e.X, e.Y, IsSelecting(e.Button));
            };

            panel.MouseMove += (_, e) =>
            {
                HandleMouseMove(viewer, e, mouseState);
                OnMouseMove(viewer.NativeHandle, e.X, e.Y);
                
            };
            panel.MouseUp += (_, e) =>
            {
                if (IsLeftButtonClick(e.Button))
                {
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