# 🍄 Plotting the Marker at the Origin or Center of a Line in 3D with OpenCASCADE

In this tutorial, we will walk through how to plot a marker at specific points along a 3D line using **OpenCASCADE** — a powerful open-source software development platform for 3D CAD, CAM, and CAE applications. This will be done using **C++** and involves plotting a marker at either the **origin** or **center** of the line.

---

## 📌 Prerequisites

Before you begin, ensure that you have the following setup:

1. **OpenCASCADE library**: Make sure you have OpenCASCADE installed on your system. If not, follow the [OpenCASCADE installation guide](https://www.opencascade.com/content/latest-release).
2. **C++ Development Environment**: You should have a C++ development environment (e.g., Visual Studio, Xcode, or GCC).
3. **3D Viewer**: This tutorial assumes that you have a 3D viewer set up for rendering your OpenCASCADE-based objects (like a custom viewer using `NativeViewerHandle`).

---

## 🍄 Plot the Marker at the Origin of the Line

In OpenCASCADE, lines are represented by the `gp_Lin` class, which has properties like the origin (start point) and direction. To plot a marker at the origin of the line, we need to extract these properties and plot the marker at the starting point.

### Code:

```cpp
if (curveAdaptor.GetType() == GeomAbs_Line) {
    // The curve is a line, so access the line's geometry
    gp_Lin line = curveAdaptor.Line(); // Extract the underlying line (gp_Lin)

    // Get the starting point and direction of the line
    gp_Pnt p0 = line.Location();  // The origin of the line
    gp_Vec direction = line.Direction();  // The direction vector of the line

    // Define two parameters u1 and u2 to get points on the line
    gp_Pnt p1 = p0.Translated(direction);  // Point at u=1 (moving one unit along the direction)
    gp_Pnt p2 = p0.Translated(direction.Reversed());  // Point at u=-1 (moving one unit in the opposite direction)

    std::cout << "p1.X : " << p1.X() << ", p2.X " << p2.X() << std::endl;

    // Now calculate the midpoint of the line segment defined by p1 and p2
    gp_Pnt lineCenter(
        (p1.X() + p2.X()) / 2.0,
        (p1.Y() + p2.Y()) / 2.0,
        (p1.Z() + p2.Z()) / 2.0
    );

    // -------------- Draw marker overlay -------------------
    DrawCenterMarker(native, lineCenter.X(), lineCenter.Y(), lineCenter.Z());
}
```

### Explanation:

1. **`curveAdaptor.Line()`**: This extracts the underlying `gp_Lin` object, which represents a 3D line.
2. **`line.Location()`**: Retrieves the origin (starting point) of the line.
3. **`line.Direction()`**: Gets the direction vector of the line.
4. **`p1` and `p2`**: These points are calculated by translating the origin in both the positive and negative direction along the line.
5. **`lineCenter`**: We then calculate the midpoint between `p1` and `p2` to find the center of the line.

---

## 🍄 Plot the Marker at the Center of the Line

This method calculates the exact **center** of a line segment, which is determined by the start and end points of the segment.

### Code:

```cpp
if (!shape.IsNull()) {
    // Check if the shape is an edge (line)
    if (shape.ShapeType() == TopAbs_EDGE) {
        TopoDS_Edge edge = TopoDS::Edge(shape);

        // Create a BRepAdaptor_Curve to access the geometry of the edge
        BRepAdaptor_Curve curveAdaptor(edge);

        if (curveAdaptor.GetType() == GeomAbs_Line) {
            // The curve is a line, so access the line's geometry
            gp_Lin line = curveAdaptor.Line(); // Extract the underlying line (gp_Lin)

            // Get the first and last parameters of the edge (defining the line segment)
            Standard_Real u1 = curveAdaptor.FirstParameter(); // First parameter (start of the segment)
            Standard_Real u2 = curveAdaptor.LastParameter();  // Last parameter (end of the segment)

            // Get the start and end points of the segment using these parameters
            gp_Pnt p1 = curveAdaptor.Value(u1);  // Get the start point (using the first parameter)
            gp_Pnt p2 = curveAdaptor.Value(u2);  // Get the end point (using the last parameter)

            // Calculate the center of the line segment defined by p1 and p2
            gp_Pnt lineCenter(
                (p1.X() + p2.X()) / 2.0,
                (p1.Y() + p2.Y()) / 2.0,
                (p1.Z() + p2.Z()) / 2.0
            );

            // -------------- Draw marker overlay -------------------
            DrawCenterMarker(native, lineCenter.X(), lineCenter.Y(), lineCenter.Z());
        }
    }
}
```

### Explanation:

1. **`BRepAdaptor_Curve`**: This class is used to work with `TopoDS_Edge`, which represents an edge in OpenCASCADE.
2. **`curveAdaptor.Value(u1)`**: This retrieves the start point of the edge.
3. **`curveAdaptor.Value(u2)`**: This retrieves the end point of the edge.
4. **`lineCenter`**: The center of the line is calculated by averaging the coordinates of the start and end points (`p1` and `p2`).

---

## 🥔 DrawCenterMarker

This function draws a marker (cross or other shapes) at the specified coordinates in 3D space. The marker is drawn on the viewer context and is redrawn on the screen.

### Code:

```cpp
void DrawCenterMarker(NativeViewerHandle* native, double x, double y, double z)
{
    auto context = native->context;
    if (context.IsNull()) return;

    // Remove existing marker if any
    if (!native->centerOverlay.IsNull())
    {
        context->Remove(native->centerOverlay, Standard_False);
        native->centerOverlay.Nullify();
    }

    // Define a subclass for marker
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

        virtual void ComputeSelection(
            const Handle(SelectMgr_Selection)&,
            const Standard_Integer) override
        {
            // No selection needed
        }
    };

    // Instantiate the marker with 3D coordinates and display it
    Handle(AIS_InteractiveObject) marker = new Marker(x, y, z);
    native->centerOverlay = marker;
    context->Display(marker, Standard_False);  // Display without refreshing
    context->Redisplay(marker, Standard_True); // Redisplay to show the marker immediately
}
```

### Explanation:

1. **`Compute` method**: This method defines how the marker is drawn. In this case, it draws two intersecting lines (like a cross) centered at the given coordinates (`mx`, `my`, `mz`).
2. **`native->centerOverlay`**: The marker is stored here to allow removal later.

---

## 🍽 ClearCenterMarker

This function is used to remove the marker from the context when it is no longer needed.

### Code:

```cpp
void ClearCenterMarker(NativeViewerHandle* native)
{
    if (native && !native->centerOverlay.IsNull())
    {
        // Remove the existing marker from the context
        native->context->Remove(native->centerOverlay, Standard_False);

        // Nullify the centerOverlay to avoid further references to the removed object
        native->centerOverlay
```


.Nullify();

```
    // Redisplay the context to update the view
    native->view->Redraw();
}
```

}

```

### Explanation:
- **`native->context->Remove`**: This removes the marker from the viewer context.
- **`native->centerOverlay.Nullify()`**: After removal, we clear the reference to the marker.
- **`native->view->Redraw()`**: Refreshes the view to reflect the changes.

---

## 🎯 Conclusion

This tutorial explained how to plot a marker at either the origin or center of a line in a 3D scene using OpenCASCADE. We walked through extracting line properties, calculating the center, and then using the `DrawCenterMarker` function to visually represent that marker.
```
