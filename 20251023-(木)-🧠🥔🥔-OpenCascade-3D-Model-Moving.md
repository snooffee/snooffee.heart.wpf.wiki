### 🎓 Step-by-Step Guide to Implementing Mouse-Based Shape Translation (with Full Wireframe Sync)

## 🧩 1️⃣  Setup `NativeViewerHandle.h`

This structure keeps the application state — we add new members for moving logic.

```cpp
// ================================================================
// 🧲 Moving State Variables
// ================================================================
// These variables track when and what object the user is moving.
bool isMoveMode = false;                         // Whether Move Mode is active
bool isMoving = false;                           // Whether the user is dragging
gp_Pnt lastMousePoint;                           // Last 3D mouse position
Handle(AIS_InteractiveObject) movingObject;      // The shape currently being moved
```

---

## 🖱️ 2️⃣  OnMouseDown — Selecting the Shape to Move

When the user clicks, we check what’s under the mouse and prepare for movement.

```cpp
void MouseHandler::OnMouseDown(IntPtr viewerHandlePtr, int x, int y, int h)
{
    auto* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull() || native->view.IsNull()) return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    // ================================================================
    // 🎯 If user is in Move Mode
    // ================================================================
    if (native->isMoveMode)
    {
        // 🔍 Detect the object under the mouse
        context->MoveTo(x, y, view, Standard_True);
        if (!context->HasDetected())
            return;

        // 🧱 Store the detected object
        native->movingObject = context->DetectedInteractive();
        if (native->movingObject.IsNull())
            return;

        // 🧭 Convert the mouse click to a 3D point in world coordinates
        Standard_Real X, Y, Z;
        view->Convert(x, y, X, Y, Z);
        native->lastMousePoint = gp_Pnt(X, Y, Z);

        native->isMoving = true;

        std::cout << "🎯 Selected object to move.\n";
    }
}
```

---

## 🧰 3️⃣  OnMouseMove — Moving the Shape in Real-Time

Now we actually **translate** the object following the mouse drag.

This is where the **magic** happens — and the crucial line
`context->MoveTo(x, y, view, Standard_True);`
makes sure the 2D wireframe / highlight layer moves *together* with the solid.

```cpp
void MouseHandler::OnMouseMove(IntPtr viewerHandlePtr, int x, int y, int h)
{
    auto* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull() || native->view.IsNull())
        return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    // ================================================================
    // 🧲 Move Mode Logic
    // ================================================================
    if (native->isMoveMode && native->isMoving)
    {
        // 🧭 Convert screen (x, y) to 3D space coordinates
        Standard_Real X, Y, Z;
        view->Convert(x, y, X, Y, Z);
        gp_Pnt currentPoint(X, Y, Z);

        // 📐 Compute movement vector (from last point to new one)
        gp_Vec moveVec(native->lastMousePoint, currentPoint);
        if (moveVec.Magnitude() < 1e-6)
            return; // ignore very small motions

        // 🧱 Access the shape currently being moved
        Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(native->movingObject);
        if (!aisShape.IsNull())
        {
            TopoDS_Shape originalShape = aisShape->Shape();

            // ⚙️ Create translation transformation
            gp_Trsf trsf;
            trsf.SetTranslation(moveVec);

            // 🏗️ Apply transformation to produce a new shape
            TopoDS_Shape movedShape = BRepBuilderAPI_Transform(originalShape, trsf).Shape();

            // 💾 Update the AIS_Shape with new geometry
            aisShape->Set(movedShape);

            // ✨ KEY FIX:
            //     This updates dynamic highlighting and 2D wireframe overlays
            context->MoveTo(x, y, view, Standard_True);

            // 🔄 Redisplay ensures OCC redraws all display modes (shaded + wireframe)
            context->Redisplay(aisShape, Standard_False);

            // 🖼️ Finally, redraw the view
            view->Redraw();

            // 🧭 Remember this point for the next move
            native->lastMousePoint = currentPoint;
        }
    }
}
```

### 🧩 Why `MoveTo()` is Essential

Without it:

* The 3D shape geometry moves,
* But the **selection wireframe** (OCC’s dynamic presentation) stays in the old location.
  With it:
* OCC refreshes the “detected owner” data,
* Recomputes wireframes, highlights, and selection structures.
  ✅ Result: The 2D and 3D layers stay in perfect sync.

---

## 🏁 4️⃣  OnMouseUp — Finalizing the Move

When you release the mouse, movement ends.

```cpp
void MouseHandler::OnMouseUp(IntPtr viewerHandlePtr, int x, int y, int h, int w)
{
    auto* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;

    // ================================================================
    // 🧲 End Move Mode
    // ================================================================
    if (native->isMoveMode && native->isMoving)
    {
        native->isMoving = false;
        native->movingObject.Nullify();
        std::cout << "✅ Movement finished.\n";
    }
}
```

---

# 🧾 Summary

| Step | Action       | Function             | Notes                               |
| ---- | ------------ | -------------------- | ----------------------------------- |
| 1️⃣  | Setup State  | `NativeViewerHandle` | Add moving flags + handle           |
| 2️⃣  | Pick Shape   | `OnMouseDown`        | Detect under cursor, store 3D point |
| 3️⃣  | Drag to Move | `OnMouseMove`        | Apply translation + redisplay       |
| 4️⃣  | Release      | `OnMouseUp`          | Stop movement and cleanup           |

---

## 🎨 Bonus Tips

* You can **color** the moving shape while dragging:

  ```cpp
  aisShape->SetColor(Quantity_NOC_CYAN);
  ```
* To **restrict movement** to one axis, set your translation vector manually:

  ```cpp
  moveVec.SetY(0.0); // Move only along XZ plane
  ```
* Combine this with keyboard modifiers (Shift/Ctrl) for constrained moves.

---

## ✨ Final Thoughts

By following these steps, you now have a **fully functional drag-to-move system** that:

* Moves 3D solids smoothly,
* Keeps wireframes + highlights perfectly aligned,
* Works directly in OpenCascade viewer contexts.

---

# 🥔Code
```cpp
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
    if (native->isMoveMode) {
        // Detect clicked object
        context->MoveTo(x, y, view, Standard_True);
        if (!context->HasDetected())
            return;

        native->movingObject = context->DetectedInteractive();
        if (native->movingObject.IsNull())
            return;

        // Get 3D point under cursor
        Standard_Real X, Y, Z;
        view->Convert(x, y, X, Y, Z);
        native->lastMousePoint = gp_Pnt(X, Y, Z);
        native->isMoving = true;

        std::cout << "🎯 Selected object to move.\n";
    }
    else {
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
    else if (native->isMoveMode) {
        // Convert screen coords to 3D space
        Standard_Real X, Y, Z;
        view->Convert(x, y, X, Y, Z);
        gp_Pnt currentPoint(X, Y, Z);

        // Calculate movement vector
        gp_Vec moveVec(native->lastMousePoint, currentPoint);
        if (moveVec.Magnitude() < 1e-6)
            return; // too small, ignore

        // Apply translation to the shape
        Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(native->movingObject);
        if (!aisShape.IsNull())
        {
            TopoDS_Shape originalShape = aisShape->Shape();

            // 🧭 Compute translation transform based on mouse drag
            gp_Trsf trsf;
            trsf.SetTranslation(moveVec);

            // ⚙️ Apply transform
            TopoDS_Shape movedShape = BRepBuilderAPI_Transform(originalShape, trsf).Shape();

            // 🧱 Update AIS_Shape geometry
            aisShape->Set(movedShape);
            
            context->MoveTo(x, y, view, Standard_True);

            // 🧹 Force redisplay to rebuild ALL display modes
            context->Redisplay(aisShape, Standard_False);

            // 🖼️ Redraw the view
            view->Redraw();

            // 🧭 Remember last mouse position for next move
            native->lastMousePoint = currentPoint;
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
    else if (native->isBooleanUnionMode || native->isBooleanCutMode || native->isBooleanIntersectMode) {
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
                ShapeBooleanOperator::FinalizeBooleanResult(native, context, view, resultShape, "Boolean Cut operation succeeded.", "Boolean Cut operation failed.", success);
            else if (native->isBooleanUnionMode)
                ShapeBooleanOperator::FinalizeBooleanResult(native, context, view, resultShape, "Boolean Union operation succeeded.", "Boolean Union operation failed.", success);
            else if (native->isBooleanIntersectMode)
                ShapeBooleanOperator::FinalizeBooleanResult(native, context, view, resultShape, "Boolean Intersect operation succeeded.", "Boolean Intersect operation failed.", success);
    }
    else if (native->isMoveMode && native->isMoving)
    {
        native->isMoving = false;
        native->movingObject.Nullify();
        std::cout << "✅ Movement finished.\n";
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
```