# Draw Line with OCC with Mouse Interaction

### 1. Create the AIS_OverlayLine.h
```cpp
#include <AIS_InteractiveObject.hxx>
#include <Prs3d_Presentation.hxx>
#include <PrsMgr_PresentationManager3d.hxx>
#include <Graphic3d_ArrayOfSegments.hxx>
#include <Graphic3d_Group.hxx>
#include <Graphic3d_AspectLine3d.hxx>
#include <Quantity_Color.hxx>
#include <Graphic3d_TransformPers.hxx>
#include <Graphic3d_ZLayerId.hxx>
#include <Prs3d_Root.hxx>
#include <SelectMgr_Selection.hxx>
#include <SelectMgr_EntityOwner.hxx>
#include <Select3D_SensitiveSegment.hxx>
#include <gp_Pnt2d.hxx>
#include <gp_Pnt.hxx>



class AIS_OverlayLine : public AIS_InteractiveObject
{
public:
    AIS_OverlayLine()
        : myX1(0), myY1(0), myX2(0), myY2(0)
    {
        this->SetZLayer(Graphic3d_ZLayerId_TopOSD);
        Handle(Graphic3d_TransformPers) trpers = new Graphic3d_TransformPers(Graphic3d_TMF_2d);
        this->SetTransformPersistence(trpers);
    }

    void SetEndpoints(int x1, int y1, int x2, int y2)
    {
        myX1 = x1;
        myY1 = y1;
        myX2 = x2;
        myY2 = y2;
        this->Redisplay(Standard_True);
    }

    virtual void Compute(
        const Handle(PrsMgr_PresentationManager3d)& thePM,
        const Handle(Prs3d_Presentation)& thePresentation,
        const Standard_Integer theMode) override
    {
        Handle(Graphic3d_Group) aGroup = Prs3d_Root::CurrentGroup(thePresentation);

        Handle(Graphic3d_ArrayOfSegments) segs = new Graphic3d_ArrayOfSegments(2);
        segs->AddVertex(Standard_ShortReal(myX1), Standard_ShortReal(myY1), 0.0f);
        segs->AddVertex(Standard_ShortReal(myX2), Standard_ShortReal(myY2), 0.0f);

        Quantity_Color colLine(Quantity_NOC_RED);
        Handle(Graphic3d_AspectLine3d) asp = new Graphic3d_AspectLine3d(colLine, Aspect_TOL_SOLID, 1.0f);
        aGroup->SetPrimitivesAspect(asp);

        aGroup->AddPrimitiveArray(segs);
    }


    virtual void ComputeSelection(const Handle(SelectMgr_Selection)& theSelection,
        const Standard_Integer theMode) override
    {
        gp_Pnt p1(Standard_Real(myX1), Standard_Real(myY1), 0.0);
        gp_Pnt p2(Standard_Real(myX2), Standard_Real(myY2), 0.0);

        Handle(SelectMgr_EntityOwner) owner = new SelectMgr_EntityOwner(this);
        Handle(Select3D_SensitiveSegment) sensitiveSegment =
            new Select3D_SensitiveSegment(owner, p1, p2);

        theSelection->Add(sensitiveSegment);
    }


private:
    int myX1, myY1, myX2, myY2;
};

```

### 2. Add the following into `NativeViewerHandle.h`
```cpp
bool isLineMode = false;
std::vector<Handle(AIS_Shape)> persistedLines;
```

### 3. and set the MouseHandling as below at MouseHandler.cpp
```cpp
std::vector<Handle(AIS_InteractiveObject)> lastHilightedObjects;
// Mouse down
void MouseHandler::OnMouseDown(IntPtr viewerHandlePtr, int x, int y, bool multipleselect)
{
    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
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

void MouseHandler::OnMouseUp(IntPtr viewerHandlePtr, int x, int y, int h)
{
    // Get the native viewer handle from the pointer
    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;

    // Retrieve the context and view from the native viewer handle
    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;
    
    native->dragEndX = x;
    native->dragEndY = y;

    if (native->isLineMode)
    {
        // Create the persistent line after mouse up
        Handle(AIS_OverlayLine) persistentLine = new AIS_OverlayLine();
        persistentLine->SetColor(Quantity_NOC_GREEN); // Set color for the persistent line
        persistentLine->SetWidth(2.0); // Set width for the persistent line

        std::cout << "Start Screen Coord: (" << native->dragStartX << ", " << native->dragStartY << ")\n";
        std::cout << "End Screen Coord: (" << native->dragEndX << ", " << native->dragEndY << ")\n";

        // Convert screen coordinates to world coordinates
        Standard_Real Xv1, Yv1, Xv2, Yv2;
        native->view->Convert(native->dragStartX, native->dragStartY, Xv1, Yv1); // Convert start point
        native->view->Convert(native->dragEndX, native->dragEndY, Xv2, Yv2);     // Convert end point


        std::cout << "Start World Coord: (" << Xv1 << ", " << Yv1 << ")\n";
        std::cout << "End World Coord: (" << Xv2 << ", " << Yv2 << ")\n";

        // Set the start and end points for the persistent line (world coordinates)
        gp_Pnt p1(Xv1, Yv1, 0);  // Use world space coordinates
        gp_Pnt p2(Xv2, Yv2, 0);  // Use world space coordinates

        // Create the edge (line) using world space coordinates
        BRepBuilderAPI_MakeEdge edgeMaker(p1, p2);
        if (!edgeMaker.IsDone())
        {
            std::cerr << "Failed to create edge." << std::endl;
            return;
        }

        TopoDS_Edge edge = edgeMaker.Edge();

        // Create the AIS shape for the edge and display it
        Handle(AIS_Shape) aisLine = new AIS_Shape(edge);
        aisLine->SetColor(Quantity_NOC_GREEN);
        aisLine->SetWidth(2.0);

        // Display the persistent line in the correct world space position
        context->Display(aisLine, Standard_True);

        // Optionally, add to a list of persisted lines (for further interaction)
        native->persistedLines.push_back(aisLine);

        // Reset the drag start position for the next line
        native->dragStartX = x;
        native->dragStartY = y;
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
    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;

}


void MouseHandler::OnKeyUp(IntPtr viewerHandlePtr, char key)
{
    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;

    if (key == 'L' || key == 'l') {
        native->isLineMode = true;
    }
    // Dismiss the line (both overlay and persistent) on 'Esc'
    if (key == 27) // 27 is the ASCII code for Esc key
    {
        // Dismiss the overlay line (if it exists)
        if (!native->lineOverlay.IsNull())
        {
            native->context->Erase(native->lineOverlay, Standard_False);  // Remove the overlay
            native->lineOverlay.Nullify();  // Nullify the handle to clear it
        }

        // Optionally, you can clear the persisted lines as well, if needed
        native->persistedLines.clear();  // Clears the persisted lines, if you want that behavior

        // Reset any other relevant flags or data if necessary
        native->isDragging = false;  // Stop dragging
        native->dragEndX = native->dragStartX = 0;  // Reset drag points
        native->dragEndY = native->dragStartY = 0;  // Reset drag points

        std::cout << "Line creation dismissed." << std::endl;
    }
}

```
### 4. And use it in the MouseInteractionHelper.cs 
```csharp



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
    if (e.KeyCode == Keys.Escape)  // or e.Key == Key.Escape in WPF
    {
        char keyChar = (char)27;  // Escape key's ASCII value is 27
        OnKeyUp(viewer.NativeHandle, (sbyte)keyChar);
    }
};
```