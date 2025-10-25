# 🥔Draw Circle
## 1. AIS_OverlayCircle.h
```cpp
#include <AIS_InteractiveObject.hxx>
#include <Prs3d_Presentation.hxx>
#include <PrsMgr_PresentationManager3d.hxx>
#include <Graphic3d_ArrayOfTriangles.hxx>
#include <Graphic3d_Group.hxx>
#include <Graphic3d_AspectFillArea3d.hxx>
#include <Quantity_Color.hxx>
#include <Graphic3d_ZLayerId.hxx>
#include <Prs3d_Root.hxx>
#include <SelectMgr_Selection.hxx>
#include <SelectMgr_EntityOwner.hxx>
#include <Select3D_SensitiveCircle.hxx>
#include <gp_Circ.hxx>
#include <gp_Ax2.hxx>
#include <gp_Pnt.hxx>
#include <gp_Dir.hxx>
#include <cmath>

class AIS_OverlayCircle : public AIS_InteractiveObject
{
public:
    AIS_OverlayCircle()
        : myCenter(0, 0, 0), myRadius(0.0)
    {
        this->SetZLayer(Graphic3d_ZLayerId_TopOSD);
        Handle(Graphic3d_TransformPers) trpers = new Graphic3d_TransformPers(Graphic3d_TMF_2d);
        this->SetTransformPersistence(trpers);
    }

    void SetCircle(const gp_Pnt& center, double radius)
    {
        myCenter = center;
        myRadius = radius;
        this->Redisplay(Standard_True);
    }

    virtual void Compute(const Handle(PrsMgr_PresentationManager3d)& thePM,
        const Handle(Prs3d_Presentation)& thePresentation,
        const Standard_Integer theMode) override
    {
        Handle(Graphic3d_Group) aGroup = Prs3d_Root::CurrentGroup(thePresentation);

        const int numSegments = 64;  // fewer segments for simplicity
        /******
        // Approximate the circle with a triangular fan to create filled circle
        Handle(Graphic3d_ArrayOfTriangles) arr =
            new Graphic3d_ArrayOfTriangles(numSegments * 3);

        for (int i = 0; i < numSegments; ++i)
        {
            double ang1 = (2.0 * M_PI * i) / numSegments;
            double ang2 = (2.0 * M_PI * (i + 1)) / numSegments;

            double x1 = myCenter.X() + myRadius * cos(ang1);
            double y1 = myCenter.Y() + myRadius * sin(ang1);
            double x2 = myCenter.X() + myRadius * cos(ang2);
            double y2 = myCenter.Y() + myRadius * sin(ang2);

            // Add the vertices for the triangle fan
            arr->AddVertex(x1, y1, myCenter.Z());
            arr->AddVertex(x2, y2, myCenter.Z());
            arr->AddVertex(myCenter.X(), myCenter.Y(), myCenter.Z());
        }
        ***********/

        // Create an array of line segments for the wireframe circle
        Handle(Graphic3d_ArrayOfSegments) segs = new Graphic3d_ArrayOfSegments(2 * numSegments);  // 2 vertices per segment

        // Loop through each segment and calculate its start and end points
        for (int i = 0; i < numSegments; ++i)
        {
            double ang1 = (2.0 * M_PI * i) / numSegments;
            double ang2 = (2.0 * M_PI * (i + 1)) / numSegments;

            double x1 = myCenter.X() + myRadius * cos(ang1);
            double y1 = myCenter.Y() + myRadius * sin(ang1);
            double x2 = myCenter.X() + myRadius * cos(ang2);
            double y2 = myCenter.Y() + myRadius * sin(ang2);

            // Add the segment between the two calculated points, cast the coordinates to Standard_ShortReal
            segs->AddVertex(Standard_ShortReal(x1), Standard_ShortReal(y1), Standard_ShortReal(myCenter.Z()));
            segs->AddVertex(Standard_ShortReal(x2), Standard_ShortReal(y2), Standard_ShortReal(myCenter.Z()));
        }

        Quantity_Color colLine(Quantity_NOC_RED);
        Handle(Graphic3d_AspectLine3d) asp = new Graphic3d_AspectLine3d(colLine, Aspect_TOL_SOLID, 1.0f);

        aGroup->SetPrimitivesAspect(asp);
        aGroup->AddPrimitiveArray(segs);
    }

    virtual void ComputeSelection(const Handle(SelectMgr_Selection)& theSelection,
        const Standard_Integer theMode) override
    {
        gp_Circ circ(gp_Ax2(myCenter, gp_Dir(0, 0, 1)), myRadius);
        Handle(SelectMgr_EntityOwner) owner = new SelectMgr_EntityOwner(this);
        Handle(Select3D_SensitiveCircle) sc = new Select3D_SensitiveCircle(owner, circ, Standard_False);
        theSelection->Add(sc);
    }

private:
    gp_Pnt myCenter;
    double myRadius;
};

```

## 2. CircleDrawer.h
```cpp
#pragma once
#include <vcclr.h>
#include <TopoDS_Edge.hxx>

using namespace System;

namespace OCCBridge
{
    public ref class CircleDrawer
    {
    public:
        static TopoDS_Edge CircleDrawer::DrawCircle(Handle(V3d_View) view, IntPtr viewerHandlePtr, double dragStartX, double dragStartY, double dragEndX, double dragEndY, int h, int w);

        static array<int>^ DrawCircleBatch(
            IntPtr ctxPtr,
            array<double>^ x, array<double>^ y, array<double>^ z,
            array<double>^ radius,
            array<System::String^>^ lineTypes,
            array<int>^ r, array<int>^ g, array<int>^ b,
            array<double>^ transparency);

        static System::IntPtr MakeCircle(double cx, double cy, double cz, double radius);
    };
}

```

## 3. CircleDrawer.cpp
```cpp
#include "pch.h"
#include "NativeViewerHandle.h"
#include "CircleDrawer.h"
#include <AIS_InteractiveContext.hxx>
#include <GC_MakeSegment.hxx>
#include <BRepBuilderAPI_MakeEdge.hxx>
#include <Geom_TrimmedCurve.hxx> // for trimmed curve
#include <Geom_Circle.hxx>
#include <V3d_Viewer.hxx>
#include <V3d_View.hxx>
#include <AIS_Shape.hxx>
#include <Prs3d_Drawer.hxx>
#include <Prs3d_LineAspect.hxx>
#include <Quantity_Color.hxx>
#include <Aspect_TypeOfLine.hxx>
#include <TopoDS_Shape.hxx>
#include <TopoDS_Edge.hxx>

using namespace OCCBridge;

TopoDS_Edge CircleDrawer::DrawCircle(Handle(V3d_View) view, IntPtr viewerHandlePtr, double dragStartX, double dragStartY, double dragEndX, double dragEndY, int h, int w)
{
    // Create the persistent circle after mouse up
    Handle(AIS_OverlayCircle) persistentCircle = new AIS_OverlayCircle();
    persistentCircle->SetColor(Quantity_NOC_RED); // Set color for the persistent circle
    persistentCircle->SetWidth(2.0); // Set width for the persistent circle

    // Step 1: Convert from Screen to World Coordinates
    Standard_Real Xv1, Yv1, Zv1, Xv2, Yv2, Zv2;
    view->Convert(dragStartX, dragStartY, Xv1, Yv1, Zv1); // Convert start point (center) to world
    view->Convert(dragEndX, dragEndY, Xv2, Yv2, Zv2);     // Convert end point to world (on circle edge)

    // Step 2: Calculate center and radius for the circle
    gp_Pnt center(Xv1, Yv1, Zv1);  // Center of the circle in world space
    double radius = sqrt((Xv2 - Xv1) * (Xv2 - Xv1) + (Yv2 - Yv1) * (Yv2 - Yv1));  // Calculate radius from start and end points

    // Create the circle using world space coordinates and radius
    gp_Circ circle(gp_Ax2(center, gp_Dir(0, 0, 1)), radius);  // Circle in world space with Z-axis as normal

    // Create the edge (circle)
    BRepBuilderAPI_MakeEdge edgeMaker(circle);
    if (!edgeMaker.IsDone())
    {
        std::cerr << "Failed to create circle edge." << std::endl;
        return TopoDS_Edge();
    }

    return edgeMaker.Edge();
}


array<int>^ CircleDrawer::DrawCircleBatch(
    System::IntPtr ctxPtr,
    array<double>^ x, array<double>^ y, array<double>^ z,
    array<double>^ radius,
    array<System::String^>^ lineTypes,
    array<int>^ r, array<int>^ g, array<int>^ b,
    array<double>^ transparency)
{
    if (ctxPtr == System::IntPtr::Zero)
        return gcnew array<int>(0);

    AIS_InteractiveContext* rawCtx = static_cast<AIS_InteractiveContext*>(ctxPtr.ToPointer());
    if (!rawCtx)
        return gcnew array<int>(0);

    Handle(AIS_InteractiveContext) ctx(rawCtx);
    int n = x->Length;
    auto ids = gcnew array<int>(n);

    for (int i = 0; i < n; ++i)
    {
        // Create circle geometry
        gp_Ax2 ax2(gp_Pnt(x[i], y[i], z[i]), gp::DZ());
        Handle(Geom_Circle) geomCircle = new Geom_Circle(ax2, radius[i]);
        Handle(AIS_Shape) aisCircle = new AIS_Shape(BRepBuilderAPI_MakeEdge(geomCircle));

        // Set display mode (Wireframe or Shaded)
        aisCircle->SetDisplayMode(AIS_WireFrame);

        // Map line type
        Aspect_TypeOfLine occType = Aspect_TOL_SOLID; // default
        if (lineTypes != nullptr && i < lineTypes->Length && lineTypes[i] != nullptr)
        {
            System::String^ s = lineTypes[i]->Trim()->ToUpperInvariant();
            if (s->IndexOf("DASH") >= 0) occType = Aspect_TOL_DASH;
            else if (s->IndexOf("DASHED1") >= 0) occType = Aspect_TOL_DASH;
            else if (s->IndexOf("DASHED2") >= 0) occType = Aspect_TOL_DASH;
            else if (s->IndexOf("DOT") >= 0) occType = Aspect_TOL_DOT;
            else if (s->IndexOf("CENTER") >= 0) occType = Aspect_TOL_DOTDASH;
        }

        // Set color (RGB)
        double dr = (r != nullptr && i < r->Length) ? (double)r[i] / 255.0 : 0.5;
        double dg = (g != nullptr && i < g->Length) ? (double)g[i] / 255.0 : 0.5;
        double db = (b != nullptr && i < b->Length) ? (double)b[i] / 255.0 : 0.5;
        Quantity_Color qcol(dr, dg, db, Quantity_TOC_RGB);

        Handle(Prs3d_Drawer) drawer = aisCircle->Attributes();
        if (drawer.IsNull()) drawer = new Prs3d_Drawer();

        // Apply color and line type to the circle
        Handle(Prs3d_LineAspect) lineAsp = new Prs3d_LineAspect(qcol, occType, 1.0);
        drawer->SetWireAspect(lineAsp);
        aisCircle->SetAttributes(drawer);

        // Display the circle
        ctx->Display(aisCircle, Standard_False);
        ctx->SetColor(aisCircle, qcol, Standard_False);

        // Store ID
        ids[i] = (int)aisCircle.get();
    }

    // Update viewer to reflect changes
    ctx->UpdateCurrentViewer();

    return ids;
}



System::IntPtr CircleDrawer::MakeCircle(double cx, double cy, double cz, double radius)
{
    gp_Ax2 ax2(gp_Pnt(cx, cy, cz), gp::DZ());
    Handle(Geom_Circle) circle = new Geom_Circle(ax2, radius);
    Handle(AIS_Shape) shape = new AIS_Shape(BRepBuilderAPI_MakeEdge(circle));
    return System::IntPtr(shape.get());
}
```

## 4. MouseHandler.h
```cpp
#pragma once
#include <vcclr.h>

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
        
    };
}


```

## 5. MouseHandler.cpp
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
#include "LineDrawer.h"
#include "CircleDrawer.h"

#using <System.Windows.Forms.dll>
using namespace System;
using namespace System::Windows::Forms;

using namespace OCCBridge;

NativeViewerHandle* native;

void ClearCreateEntity()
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

    // Optionally, you can clear the persisted lines as well, if needed
    native->persistedLines.clear();  // Clears the persisted lines, if you want that behavior
    native->persistedCircles.clear();  // Clears the persisted lines, if you want that behavior

    // Reset any other relevant flags or data if necessary
    native->isDragging = false;  // Stop dragging
    native->dragEndX = native->dragStartX = 0;  // Reset drag points
    native->dragEndY = native->dragStartY = 0;  // Reset drag points

    native->isLineMode = false;
    native->isCircleMode = false;

    //std::cout << "Line creation dismissed." << std::endl;
}

// ----------------------- Mouse/Camera -----------------------
void MouseHandler::StartRotation(IntPtr viewPtr, int x, int y) { Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); view->StartRotation(x, y); }
void MouseHandler::Rotate(IntPtr viewPtr, int x, int y) { Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); view->Rotation(x, y); view->Redraw(); }
void MouseHandler::Pan(IntPtr viewPtr, int dx, int dy) { Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); view->Pan(dx, dy); view->Redraw(); }
void MouseHandler::Zoom(IntPtr viewPtr, double factor) 
{
    ClearCreateEntity();

    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); 
    view->SetZoom(factor); 
    view->Redraw(); 
}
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

    //context->Deactivate();
    context->Activate(TopAbs_SHAPE);
    context->MoveTo(x, y, view, Standard_True);

    if (native->isCircleMode) 
    {
        native->dragStartX = x;
        native->dragStartY = y;
    }

    if (context->HasDetected())
    {
        Quantity_Color mySelectColor(Quantity_NOC_GREEN);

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

        if (multipleselect)
        {
            native->isDragging = true;
            native->dragStartX = x;
            native->dragStartY = y;
        }
    }
}

// Mouse move
void MouseHandler::OnMouseMove(IntPtr viewerHandlePtr, int x, int y, int h)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    //if (!native || !native->isSelecting) return;
    if (!native || !native->view)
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
    else 
    {
        // Update detection
        //context->Deactivate();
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

void MouseHandler::OnMouseUp(IntPtr viewerHandlePtr, int x, int y, int h, int w)
{
    // Get the native viewer handle from the pointer
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;

    // Retrieve the context and view from the native viewer handle
    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;
    
    native->dragEndX = x;
    native->dragEndY = y;

    if (native->isLineMode)
    {
        // Create the AIS shape for the edge and display it
        Handle(AIS_Shape) aisLine = new AIS_Shape(LineDrawer::DrawLine(view, viewerHandlePtr, native->dragStartX, native->dragStartY, native->dragEndX, native->dragEndY, h, w));

        context->Display(aisLine, Standard_True);

        // add to a list of persisted lines (for further interaction)
        native->persistedLines.push_back(aisLine);

        // Reset the drag start position for the next line
        native->dragStartX = x;
        native->dragStartY = y;
    }
    else if (native->isCircleMode)
    {
        // Calculate the center and radius of the circle based on the drag start and end points
        double dx = native->dragEndX - native->dragStartX;
        double dy = native->dragEndY - native->dragStartY;
        double radius = std::sqrt(dx * dx + dy * dy);  // Pythagorean theorem for the radius

        int centerYFlipped = h - native->dragStartY;
        int radiusYFlipped = h - native->dragEndY;

        // Create a new circle using the start point as the center
        Handle(AIS_Shape) aisCircle = new AIS_Shape(CircleDrawer::DrawCircle(view, viewerHandlePtr, native->dragStartX, native->dragStartY, native->dragEndX, native->dragEndY, h, w));

        // Display the created circle
        context->Display(aisCircle, Standard_True);

        // Add to the list of persisted circles (for further interaction)
        native->persistedCircles.push_back(aisCircle);

        ClearCreateEntity();
    }
    else 
    {
        if (native->isDragging && native->dragEndX != 0)
        {
            int xMin = std::min(native->dragStartX, native->dragEndX);
            int yMin = std::min(native->dragStartY, native->dragEndY);
            int xMax = std::max(native->dragStartX, native->dragEndX);
            int yMax = std::max(native->dragStartY, native->dragEndY);

            // Perform selection inside the rectangle
            context->Select(xMin, yMin, xMax, yMax, view, Standard_False); // set to True will clear the previous selection

            // Collect objects picked by that call
            AIS_ListOfInteractive picked;
            for (context->InitSelected(); context->MoreSelected(); context->NextSelected()) {
                Handle(AIS_InteractiveObject) obj = context->SelectedInteractive();
                if (!obj.IsNull()) {
                    picked.Append(obj);
                }
            }

            // ✅ Custom highlight color for selected objects
            Quantity_Color mySelectColor(Quantity_NOC_GREEN);  // Or any RGB: Quantity_Color(0.0, 1.0, 0.0, Quantity_TOC_RGB)
            Handle(Prs3d_Drawer) selStyle = context->HighlightStyle(Prs3d_TypeOfHighlight_Selected);
            selStyle->SetColor(mySelectColor);

            // For each picked object, explicitly add it to the selection
            for (AIS_ListIteratorOfListOfInteractive it(picked); it.More(); it.Next()) {
                Handle(AIS_InteractiveObject) obj = it.Value();
                context->AddSelect(obj);  // add this object
            }

            // Reset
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

        view->Redraw();
    }
}

void MouseHandler::OnKeyDown(IntPtr viewerHandlePtr, char key)
{
}


void MouseHandler::OnKeyUp(IntPtr viewerHandlePtr, char key)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;

    ClearCreateEntity();

    if (key == 'L' || key == 'l') {
        native->isLineMode = true;
    }
    else if (key == 'C' || key == 'c') {
        native->isCircleMode = true;
    }
    else if (key == 27) // 27 is the ASCII code for Esc key
    {
        ClearCreateEntity();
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

# 🍓ReadDxfForm.Designer.cs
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
        public Panel HostPanel { get; private set; }

        public ReadDxfForm(FwData fwData, MainWindowViewModel vm)
        {
            HostPanel = new Panel   // DoubleBufferedPanel will cause screen turn to blank white issue 
            {
                Dock = DockStyle.Fill,
                BorderStyle = BorderStyle.None,
            };
            // wait for handle before creating viewer
            HostPanel.HandleCreated += (s, e) =>
            {
                // Use Task.Run to execute InitializeViewer asynchronously without blocking the UI thread
                Task.Run(async () => await InitializeViewer());
            };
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

        public async Task InitializeViewer()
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

                var title = (string)Application.Current.Resources["str_sousahouhou"];
                viewModelSousahouhou = new EnvViewModel<EnvSousahouhouModel>(title);
                var data = await viewModelSousahouhou.LoadModelAsync((Expression<Func<EnvSousahouhouModel, bool>>)(x => x.Title == title));
                if (data is null) return;
                await Attach(HostPanel, viewer, data.First());

                if (viewer?.ViewPtr != IntPtr.Zero)
                {
                    // Make sure FitAll runs on UI thread and after host layout
                    await Application.Current.Dispatcher.InvokeAsync(async () =>
                    {
                        ResizeViewer(viewer.NativeHandle, this.Width, this.Height);

                        // ✅ reset camera to +Z, no twist, fit all
                        OCCBridge.ViewHelper.ResetView(viewer.ViewPtr);

                        SetShaded(viewer.NativeHandle);
                    });
                }
            }
            finally
            {
                await Application.Current.Dispatcher.InvokeAsync(() =>
                {
                    loadingOverlay.Visible = false;
                    ShapeDrawer.ResetView(viewer.NativeHandle);
                });

            }
        }
        #endregion

    }
}
```

# 🍄MouseInteractionHelper.cs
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
        public static async Task Attach(Panel panel, ViewerHandle viewer, EnvSousahouhouModel model)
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
                OnMouseMove(viewer.NativeHandle, e.X, e.Y, panel.Height);
                
            };
            panel.MouseUp += (_, e) =>
            {
                if (IsLeftButtonClick(e.Button))
                {
                    OnMouseUp(viewer.NativeHandle, e.X, e.Y, panel.Height, panel.Width);
                }
                    
                ResetMouseFlags(mouseState);
                
            };

            panel.MouseWheel += (_, e) =>
            {
                HandleMouseWheel(viewer, e, mouseState, model);
            };
            panel.MouseEnter += (s, e) => panel.Focus();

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

            panel.KeyDown += (_, e) =>
            {
                if (e.KeyCode == Keys.A)
                {
                    ResetView(viewer.NativeHandle, mouseState.LastPos.X, mouseState.LastPos.Y);
                }
                if (e.KeyCode == Keys.L)
                {
                    char keyChar = 'L';
                    OnKeyDown(viewer.NativeHandle, (sbyte)keyChar);
                }
                if (e.KeyCode == Keys.Escape)  // or e.Key == Key.Escape in WPF
                {
                    char keyChar = (char)27;  // Escape key's ASCII value is 27
                    OnKeyDown(viewer.NativeHandle, (sbyte)keyChar);
                }
            };

            panel.KeyUp += (_, e) =>
            {
                if (e.KeyCode == Keys.L)
                {
                    char keyChar = 'L';
                    OnKeyUp(viewer.NativeHandle, (sbyte)keyChar);
                }
                else if (e.KeyCode == Keys.C)
                {
                    char keyChar = 'C';
                    OnKeyUp(viewer.NativeHandle, (sbyte)keyChar);
                }
                else if (e.KeyCode == Keys.Escape)  // or e.Key == Key.Escape in WPF
                {
                    char keyChar = (char)27;  // Escape key's ASCII value is 27
                    OnKeyUp(viewer.NativeHandle, (sbyte)keyChar);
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

# 🥔MouseCursor.cpp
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