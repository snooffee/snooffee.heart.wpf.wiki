# 🟦 Tutorial: Drawing Rectangles in OpenCASCADE Step-by-Step

This tutorial teaches you how to **draw 3D rectangles interactively** using OpenCASCADE (`AIS_Shape`) and overlay visualization (`AIS_OverlayRectangle`). We’ll go step by step with **full code examples**.


## 🟢 Step 1: Setup `NativeViewerHandle.h`

We need a struct to keep track of the viewer state, dragging state, and rectangle overlays.

```cpp
#pragma once
#include <AIS_Shape.hxx>
#include <AIS_OverlayRectangle.hxx>
#include <vector>

struct NativeViewerHandle
{
    bool isRectangleMode = false;              // rectangle mode flag
    bool isLineMode = false;
    bool isCircleMode = false;
    bool isDragging = false;
    int dragStartX = 0;
    int dragStartY = 0;
    int dragEndX = 0;
    int dragEndY = 0;

    std::vector<Handle(AIS_Shape)> persistedRectangles;  // store rectangles
    Handle(AIS_OverlayRectangle) rectangleOverlay;      // current overlay

    Handle(AIS_InteractiveContext) context;
    Handle(V3d_View) view;

    // Other mode flags if needed...
};
```

✅ This struct stores **dragging coordinates**, **persistent rectangles**, and the **current overlay**.

---

## 🟢 Step 2: Handle Mouse Move (`OnMouseMove`)

We need to update the rectangle while the user is dragging the mouse.

```cpp
void MouseHandler::OnMouseMove(IntPtr viewerHandlePtr, int x, int y, int h)
{
    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->view.IsNull() || native->context.IsNull())
        return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    if (native->isDragging)
    {
        native->dragEndX = x;
        native->dragEndY = y;

        if (native->isRectangleMode)
        {
            MouseHelper::DrawRectangleOverlay(native, h);
        }
        else if (native->isLineMode)
        {
            MouseHelper::DrawLineOverlay(native, h);
        }
        else if (native->isCircleMode)
        {
            MouseHelper::DrawCircleOverlay(native, h);
        }

        view->Redraw();
    }
}
```

💡 **Explanation:**

* When dragging, update `dragEndX/Y`.
* Call the **overlay drawing function** to display a temporary rectangle.
* Redraw the view to show the overlay immediately.

---

## 🟢 Step 3: Draw Rectangle Overlay (`DrawRectangleOverlay`)

The overlay shows a **rubber-band rectangle** during dragging.

```cpp
void MouseHelper::DrawRectangleOverlay(NativeViewerHandle* native, int height)
{
    if (native->rectangleOverlay.IsNull())
        native->rectangleOverlay = new AIS_OverlayRectangle();

    int startYFlipped = height - native->dragStartY;
    int endYFlipped = height - native->dragEndY;

    gp_Pnt p1(native->dragStartX, startYFlipped, 0.0);
    gp_Pnt p2(native->dragEndX, endYFlipped, 0.0);

    native->rectangleOverlay->SetRectangle(p1, p2);
    native->context->Display(native->rectangleOverlay, Standard_True);
}
```

💡 **Tip:** Y-coordinate flipping is required because screen coordinates start from the top, while OpenCASCADE coordinates start from the bottom.

---

## 🟢 Step 4: Handle Mouse Up (`OnMouseUp`)

When the user releases the mouse, we finalize the rectangle:

```cpp
void MouseHandler::OnMouseUp(IntPtr viewerHandlePtr, int x, int y, int h, int w)
{
    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    native->dragEndX = x;
    native->dragEndY = y;

    if (native->isRectangleMode)
    {
        MouseHelper::HandleRectangleMode(native, context, view, viewerHandlePtr, h, w);
        view->Redraw();
        return;
    }
}
```

✅ **Explanation:** Finalizes the rectangle when dragging ends.

---

## 🟢 Step 5: Handle Rectangle Mode (`HandleRectangleMode`)

Create an **AIS_Shape** rectangle and store it in the persisted list.

```cpp
void MouseHelper::HandleRectangleMode(NativeViewerHandle* native,
                                      Handle(AIS_InteractiveContext) context,
                                      Handle(V3d_View) view,
                                      IntPtr viewerHandlePtr,
                                      int h,
                                      int w)
{
    Handle(AIS_Shape) aisRect = DrawRectangle(native, context, view, viewerHandlePtr, h, w);
    if (aisRect.IsNull())
        return;

    context->Display(aisRect, Standard_True);
    native->persistedRectangles.push_back(aisRect);
}
```

💡 **Explanation:**

* Calls `DrawRectangle` from the helper class.
* Stores the rectangle for **persistent display**.

---

## 🟢 Step 6: Draw Rectangle (`DrawRectangle`)

Delegates the actual rectangle creation to the helper class.

```cpp
Handle(AIS_Shape) MouseHelper::DrawRectangle(NativeViewerHandle* native,
                                             Handle(AIS_InteractiveContext) context,
                                             Handle(V3d_View) view,
                                             IntPtr viewerHandlePtr,
                                             int h,
                                             int w)
{
    return RectangleDrawer::DrawRectangle(context, native, view);
}
```

---

## 🟢 Step 7: Rectangle Drawer (`RectangleDrawer`)

This class creates the **3D face from 2D drag coordinates**.

### RectangleDrawer.h

```cpp
#pragma once
#include <AIS_Shape.hxx>
#include <AIS_InteractiveContext.hxx>
#include <V3d_View.hxx>
#include <gp_Pnt.hxx>
#include <TopoDS_Face.hxx>
#include <TopoDS_Wire.hxx>
#include <TopoDS_Edge.hxx>
#include <BRepBuilderAPI_MakeEdge.hxx>
#include <BRepBuilderAPI_MakeWire.hxx>
#include <BRepBuilderAPI_MakeFace.hxx>
#include <Quantity_Color.hxx>
#include <vector>

namespace OCCBridge { struct NativeViewerHandle; }

class RectangleDrawer
{
public:
    static Handle(AIS_Shape) DrawRectangle(
        Handle(AIS_InteractiveContext) context,
        OCCBridge::NativeViewerHandle* native,
        Handle(V3d_View) view,
        const Quantity_Color& color = Quantity_NOC_RED,
        double transparency = 0.2);
};
```

### RectangleDrawer.cpp

```cpp
#include "RectangleDrawer.h"
#include "ShapeDrawer.h" // for ScreenToWorld
#include "NativeViewerHandle.h"
#include <iostream>

using namespace OCCBridge;

Handle(AIS_Shape) RectangleDrawer::DrawRectangle(
    Handle(AIS_InteractiveContext) context,
    NativeViewerHandle* native,
    Handle(V3d_View) view,
    const Quantity_Color& color,
    double transparency)
{
    if (!native)
        return nullptr;

    // Convert screen coordinates to 3D points
    gp_Pnt p1 = ShapeDrawer::ScreenToWorld(view, native->dragStartX, native->dragStartY);
    gp_Pnt p2 = ShapeDrawer::ScreenToWorld(view, native->dragEndX, native->dragEndY);

    gp_Pnt p3(p2.X(), p1.Y(), 0.0);
    gp_Pnt p4(p1.X(), p2.Y(), 0.0);

    // Build rectangle edges
    TopoDS_Edge e1 = BRepBuilderAPI_MakeEdge(p1, p3);
    TopoDS_Edge e2 = BRepBuilderAPI_MakeEdge(p3, p2);
    TopoDS_Edge e3 = BRepBuilderAPI_MakeEdge(p2, p4);
    TopoDS_Edge e4 = BRepBuilderAPI_MakeEdge(p4, p1);

    // Build wire and face
    TopoDS_Wire wire = BRepBuilderAPI_MakeWire(e1, e2, e3, e4);
    TopoDS_Face face = BRepBuilderAPI_MakeFace(wire);

    // Create AIS shape for visualization
    Handle(AIS_Shape) aisRect = new AIS_Shape(face);
    aisRect->SetColor(color);
    aisRect->SetTransparency(transparency);

    // Remove previous overlay if exists
    if (!native->rectangleOverlay.IsNull())
    {
        context->Remove(native->rectangleOverlay, Standard_False);
        native->rectangleOverlay.Nullify();
    }

    std::cout << "✅ Rectangle created at drag region." << std::endl;
    return aisRect;
}
```

💡 **Explanation:**

* Converts **2D screen coordinates to 3D points** using `ShapeDrawer::ScreenToWorld`.
* Creates **edges, wire, and face**.
* Wraps the face in an **AIS_Shape** for visualization.
* Removes the overlay rectangle to replace it with the final shape.

---

## 🟢 Step 8: Summary

* `NativeViewerHandle` → stores rectangle and overlay state
* `OnMouseMove` → updates overlay rectangle while dragging
* `DrawRectangleOverlay` → displays temporary rectangle
* `OnMouseUp` → finalizes rectangle and stores in `persistedRectangles`
* `RectangleDrawer` → creates **AIS_Shape rectangle**

🎯 Now you can **draw rectangles interactively**, see them as overlays while dragging, and create **persistent 3D shapes** in your scene.

---

