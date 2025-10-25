# 🥔 Store the line drawn using DrawLine function into `native->persistedLines`

 - The current DrawLine creates a TopoDS_Edge, but does not wrap it into an AIS_Shape, so it cannot be displayed persistently or tracked via native->persistedLines.

### Current `DrawLine`
```cpp
TopoDS_Edge LineDrawer::DrawLine(Handle(V3d_View) view, System::IntPtr viewerHandlePtr, double dragStartX, double dragStartY, double dragEndX, double dragEndY, int h, int w)
{
    Handle(AIS_OverlayLine) persistentLine = new AIS_OverlayLine();
    ShapeDrawer::SetupOverlay(persistentLine, Quantity_NOC_GREEN, 2.0);

    gp_Pnt p1 = ShapeDrawer::ScreenToWorld(view, dragStartX, dragStartY);
    gp_Pnt p2 = ShapeDrawer::ScreenToWorld(view, dragEndX, dragEndY);

    return ShapeDrawer::CreateEdgeSafe(p1, p2);
}
```
### Updated `DrawLine` Implementation with Persisting
```cpp
Handle(AIS_Shape) LineDrawer::DrawLine(
   Handle(V3d_View) view, System::IntPtr viewerHandlePtr, 
   double dragStartX, 
   double dragStartY, 
   double dragEndX, 
   double dragEndY, int h, int w)
{
    if (viewerHandlePtr == System::IntPtr::Zero)
        return nullptr;

    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull())
        return nullptr;

    Handle(AIS_InteractiveContext) ctx = native->context;

    // Convert screen to world coordinates
    gp_Pnt p1 = ShapeDrawer::ScreenToWorld(view, dragStartX, dragStartY);
    gp_Pnt p2 = ShapeDrawer::ScreenToWorld(view, dragEndX, dragEndY);

    if (p1.IsEqual(p2, 1e-9))
        return nullptr;

    // Create edge
    TopoDS_Edge edge = ShapeDrawer::CreateEdgeSafe(p1, p2);
    if (edge.IsNull())
        return nullptr;

    // Wrap in AIS_Shape
    Handle(AIS_Shape) aisLine = new AIS_Shape(edge);
    aisLine->SetDisplayMode(AIS_WireFrame);

    // Setup appearance
    Quantity_Color color(Quantity_NOC_GREEN);
    Handle(Prs3d_LineAspect) lineAspect = new Prs3d_LineAspect(color, Aspect_TOL_SOLID, 2.0);
    Handle(Prs3d_Drawer) drawer = aisLine->Attributes();
    drawer->SetWireAspect(lineAspect);
    aisLine->SetAttributes(drawer);

    // Display in viewer
    ctx->Display(aisLine, Standard_False);
    ctx->SetColor(aisLine, color, Standard_False);
    ctx->Redisplay(aisLine, Standard_False);
    ctx->UpdateCurrentViewer();

    // Persist
    if (!aisLine.IsNull())  // -> to prevent NullReferenceException during trimming.
        native->persistedLines.push_back(aisLine);

    return aisLine;
}
```

## Set the Z coordinates to 0 to match the DrawLineBatch Z coordinates
```cpp
gp_Pnt ShapeDrawer::ScreenToWorld(Handle(V3d_View) view, double screenX, double screenY)
{
    Standard_Real X, Y, Z;
    view->Convert(screenX, screenY, X, Y, Z);
    return gp_Pnt(X, Y, 0);
}
```

---

# 🧠OpenCascade Things

understanding the difference between `AIS_Shape` and `TopoDS_Edge` is **key** when working with OpenCascade.

---

## 🔹 `TopoDS_Edge` – *Geometric Shape Only*

**Namespace:** `TopoDS`
**Part of:** OpenCascade **geometry/topology kernel**

### ✅ What it is:

* A **geometric edge** — a 3D line, arc, or curve connecting two vertices.
* It exists only as a **data structure**, not visible by itself.

### ❌ What it cannot do:

* It **cannot be shown** in a 3D viewer.
* It has no color, width, or other visual properties.

### 📌 Example:

```cpp
TopoDS_Edge edge = BRepBuilderAPI_MakeEdge(p1, p2);
```

You use it to **define geometry**, not display it.

---

## 🔹 `AIS_Shape` – *Visual Wrapper for TopoDS_Shape*

**Namespace:** `AIS` (Application Interactive Services)
**Part of:** OpenCascade **visualization module**

### ✅ What it is:

* A **visual wrapper** around a `TopoDS_Shape` (like `TopoDS_Edge`, `TopoDS_Face`, etc.).
* It allows you to:

  * Display it in a viewer (`AIS_InteractiveContext`)
  * Set color, transparency, line thickness, etc.
  * Interact with it (select, highlight, etc.)

### ✅ Used for:

* Displaying geometry in a 3D viewer.
* Managing user interaction (selection, hover, etc.).

### 📌 Example:

```cpp
Handle(AIS_Shape) aisEdge = new AIS_Shape(edge);
context->Display(aisEdge, Standard_True);
```

---

## 🧠 Summary Table

| Feature                 | `TopoDS_Edge`                 | `AIS_Shape`                  |
| ----------------------- | ----------------------------- | ---------------------------- |
| Represents              | Geometric edge (e.g., a line) | Visualized 3D shape          |
| Belongs to              | Geometry kernel (`TopoDS`)    | Visualization module (`AIS`) |
| Can be shown on screen  | ❌ No                          | ✅ Yes                        |
| Has color/thickness     | ❌ No                          | ✅ Yes                        |
| Used for display        | ❌ No                          | ✅ Yes                        |
| Used for geometry/logic | ✅ Yes                         | ✅ (indirectly)               |

---

### ✅ Typical Workflow:

1. You create a `TopoDS_Edge` as your geometric data.
2. Then you wrap it into an `AIS_Shape` for visualization.
3. Finally, you display it using the interactive context.

```cpp
TopoDS_Edge edge = BRepBuilderAPI_MakeEdge(p1, p2);
Handle(AIS_Shape) ais = new AIS_Shape(edge);
context->Display(ais, Standard_True);
```

---

