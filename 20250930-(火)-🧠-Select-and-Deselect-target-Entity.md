# 🥔Deselect only Previous selected Entity
```cpp
Handle(AIS_InteractiveObject) lastHilighted;
// Mouse down
void MouseHandler::OnMouseDown(IntPtr viewerHandlePtr, int x, int y)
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

    context->Deactivate();
    context->Activate(TopAbs_SHAPE);
    context->MoveTo(x, y, view, Standard_True);

    // Check if an object is detected under the mouse
    if (context->HasDetected())
    {
        Handle(AIS_InteractiveObject) detectedIO = native->context->DetectedInteractive();
        if (!detectedIO.IsNull())
        {
            // Highlight the detected object
            native->context->Hilight(detectedIO, Standard_True);
            lastHilighted = detectedIO;

            // Cast to AIS_Shape to get the shape
            Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(detectedIO);
            if (!aisShape.IsNull())
            {
                TopoDS_Shape detectedShape = aisShape->Shape();

                // Check if the shape is an edge (circles are edges in OCCT)
                if (detectedShape.ShapeType() == TopAbs_EDGE)
                {
                    // Extract the curve from the edge (not directly from the shape)
                    TopoDS_Edge edge = TopoDS::Edge(detectedShape);

                    // Define variables to store the curve's start and end parameters
                    Standard_Real first, last;
                    Handle(Geom_Curve) curve = BRep_Tool::Curve(edge, first, last);

                    // Downcast the curve to Geom_Circle if it's a circle
                    Handle(Geom_Circle) circle = Handle(Geom_Circle)::DownCast(curve);
                    if (!circle.IsNull())
                    {
                        // Get circle properties (center and radius)
                        double radius = circle->Radius();
                        gp_Pnt center = circle->Location();

                        // Output circle information
                        std::cout << "Circle Selected:" << std::endl;
                        std::cout << "Center: (" << center.X() << ", " << center.Y() << ", " << center.Z() << ")" << std::endl;
                        std::cout << "Radius: " << radius << std::endl;

                        // Optionally: Return this information to the C# side, or process further.
                    }
                    else
                    {
                        std::cout << "Selected edge is not a circle." << std::endl;
                    }
                }
                else
                {
                    std::cout << "Selected object is not a circle." << std::endl;
                }
            }
        }
    }
    else
    {
        std::cout << "No object detected at the cursor." << std::endl;
        // This will deselect any previously selected object
        context->Select(Standard_True);

        // Move the cursor (for hover updates, even though nothing is under)
        context->MoveTo(x, y, view, Standard_True);

        // Clear selection (this also updates viewer if Standard_True)
        context->ClearSelected(Standard_True);

        // Clear hover highlight
        context->ClearDetected();
        if (!lastHilighted.IsNull())
        {
            context->Unhilight(lastHilighted, Standard_True);
            lastHilighted.Nullify();
        }
    }

    // Redraw the view
    native->context->UpdateCurrentViewer();
    native->view->Redraw();
}
```

---

# 🥔 Deselect ALL the selected Entities
To support **multiple highlighted objects**, you should:

* Replace `Handle(AIS_InteractiveObject) lastHilighted;`
  with
  `std::vector<Handle(AIS_InteractiveObject)> lastHilightedObjects;`

* Then, update your logic to:

  1. **Unhighlight all previously highlighted objects** before applying a new highlight.
  2. **Store all newly highlighted objects** in the `lastHilightedObjects` vector.

---

### ✅ Refactored Code

Here's your updated `OnMouseDown` with multi-object highlight tracking:

```cpp
// Store all previously highlighted objects
std::vector<Handle(AIS_InteractiveObject)> lastHilightedObjects;

// Mouse down
void MouseHandler::OnMouseDown(IntPtr viewerHandlePtr, int x, int y)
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

    // Clear all previous highlights
    for (const auto& obj : lastHilightedObjects)
    {
        if (!obj.IsNull())
            context->Unhilight(obj, Standard_False); // Don't update viewer yet
    }
    lastHilightedObjects.clear();

    context->Deactivate();
    context->Activate(TopAbs_SHAPE);
    context->MoveTo(x, y, view, Standard_True);

    if (context->HasDetected())
    {
        Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
        if (!detectedIO.IsNull())
        {
            // Highlight new object and store
            context->Hilight(detectedIO, Standard_False); // Delay redraw
            lastHilightedObjects.push_back(detectedIO);

            Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(detectedIO);
            if (!aisShape.IsNull())
            {
                TopoDS_Shape detectedShape = aisShape->Shape();

                if (detectedShape.ShapeType() == TopAbs_EDGE)
                {
                    TopoDS_Edge edge = TopoDS::Edge(detectedShape);
                    Standard_Real first, last;
                    Handle(Geom_Curve) curve = BRep_Tool::Curve(edge, first, last);
                    Handle(Geom_Circle) circle = Handle(Geom_Circle)::DownCast(curve);

                    if (!circle.IsNull())
                    {
                        double radius = circle->Radius();
                        gp_Pnt center = circle->Location();

                        std::cout << "Circle Selected:" << std::endl;
                        std::cout << "Center: (" << center.X() << ", " << center.Y() << ", " << center.Z() << ")" << std::endl;
                        std::cout << "Radius: " << radius << std::endl;
                    }
                    else
                    {
                        std::cout << "Selected edge is not a circle." << std::endl;
                    }
                }
                else
                {
                    std::cout << "Selected object is not a circle." << std::endl;
                }
            }
        }
    }
    else
    {
        std::cout << "No object detected at the cursor." << std::endl;

        context->Select(Standard_True);
        context->MoveTo(x, y, view, Standard_True);
        context->ClearSelected(Standard_True);
        context->ClearDetected();

        // Clear highlights again in case not cleared above
        for (const auto& obj : lastHilightedObjects)
        {
            if (!obj.IsNull())
                context->Unhilight(obj, Standard_False);
        }
        lastHilightedObjects.clear();
    }

    context->UpdateCurrentViewer();
    view->Redraw();
}
```

---

### 🧠 Notes:

* We **delay the viewer redraw** by using `Standard_False` in both `Unhilight(...)` and `Hilight(...)`, then call a single `UpdateCurrentViewer()` at the end. This is more efficient and avoids flickering.
* `lastHilightedObjects` is cleared after unhighlighting to avoid re-unhighlighting the same items next time.
* You can later extend this to handle **multi-selection** or **highlight groups** if needed.

---
