# Convert Coordinate from Screen to World
- Make sure to include the Z coordinate in the conversion for the V3d_View
```cpp
// Step 1: Convert from Screen to World Coordinates
Standard_Real Xv1, Yv1, Zv1, Xv2, Yv2, Zv2;
native->view->Convert(native->dragStartX, native->dragStartY, Xv1, Yv1, Zv1); // Convert start point to world
native->view->Convert(native->dragEndX, native->dragEndY, Xv2, Yv2, Zv2);     // Convert end point to world


std::cout << "Xu & Yv: (" << Xv1 << ", " << Yv1 << " || " << Xv2 << ", " << Yv2 << ")\n";


// Set the start and end points for the persistent line (world coordinates)
gp_Pnt p1(Xv1, Yv1, Zv1);  // Use world space coordinates
gp_Pnt p2(Xv2, Yv2, Zv2);  // Use world space coordinates
```

- No need to worry about the zoom factor of the window the Convert of V3d_View will take care of it

```cpp
void MouseHandler::OnMouseUp(IntPtr viewerHandlePtr, int x, int y, int h, int w)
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


        Standard_Real worldX1, worldY1, worldX2, worldY2;

        // Convert top-left corner (0, 0)
        native->view->Convert(0, 0, worldX1, worldY1);

        // Convert bottom-right corner (w, h)
        native->view->Convert(w, h, worldX2, worldY2);

        // Calculate world dimensions (width and height)
        Standard_Real worldWidth = worldX2 - worldX1;
        Standard_Real worldHeight = worldY1 - worldY2; // Consider Y-axis inversion

        // Print calculated world dimensions for debugging
        std::cout << "------------------------------------------------------\n";
        std::cout << "Screen Width: " << w << ", Screen Height: " << h << "\n";
        std::cout << "World Width: " << worldWidth << ", World Height: " << worldHeight << "\n";

        // Calculate scale factors
        double ZoomFactor = w/worldWidth;  // Screen width over world width

        // Additional debug output
        std::cout << "ZoomFactor: (" << ZoomFactor << ")\n";

        std::cout << "dragXY: (" << native->dragStartX << ", " << native->dragStartY << " || " << native->dragEndX << ", " << native->dragEndY << ")\n";

        // Step 1: Convert from Screen to World Coordinates
        Standard_Real Xv1, Yv1, Zv1, Xv2, Yv2, Zv2;
        native->view->Convert(native->dragStartX, native->dragStartY, Xv1, Yv1, Zv1); // Convert start point to world
        native->view->Convert(native->dragEndX, native->dragEndY, Xv2, Yv2, Zv2);     // Convert end point to world


        std::cout << "Xu & Yv: (" << Xv1 << ", " << Yv1 << " || " << Xv2 << ", " << Yv2 << ")\n";


        // Set the start and end points for the persistent line (world coordinates)
        gp_Pnt p1(Xv1, Yv1, Zv1);  // Use world space coordinates
        gp_Pnt p2(Xv2, Yv2, Zv2);  // Use world space coordinates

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

```