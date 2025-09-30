The issue you're facing — where selected entities change **from green to red** after zooming, panning, or clicking outside — is happening because of a **conflict between the highlight styles** used for:

1. **Manual highlighting (`Hilight`)**
2. **Selection (`Select`)**
3. **Dynamic detection (`MoveTo` hover highlighting)**

---

## 🔍 Root Cause

You’re calling this line in `OnMouseDown()`:

```cpp
context->HighlightStyle(Prs3d_TypeOfHighlight_Dynamic)->SetColor(mySelectColor);  // <-- This sets GREEN
```

But you probably **meant to change the color for `Prs3d_TypeOfHighlight_Selection`** instead, since you're trying to color **selected objects**, not **hovered ones**.

Later, in `OnMouseMove()` you're doing:

```cpp
context->HighlightStyle(Prs3d_TypeOfHighlight_Dynamic)->SetColor(myHoverColor);  // <-- This sets RED
```

Since OCCT uses the **dynamic highlight style** (`Prs3d_TypeOfHighlight_Dynamic`) for both:

* Hover effects (`MoveTo`)
* **And also possibly fallback** when selection highlight style is not explicitly defined

This means:

* If you set only the **dynamic highlight color** to green, and OCCT later calls `HilightSelected()` internally (e.g., after zoom or pan), it may revert to **default selection color**, or fallback to dynamic style.
* Your **"selected object" was not actually selected**, just dynamically highlighted (using `Hilight()`), which is cleared by any `MoveTo`, `Select`, or `Update` calls.

---

## ✅ Solution

You need to:

1. ✅ Explicitly set the **selection highlight style**, not just the dynamic one.
2. ✅ Use `context->AddOrRemoveSelected(...)` to **actually select** the object.
3. ✅ Avoid using `Hilight()` for selection — use `Select()` and styles associated with selection.
4. ✅ Don't override the `Prs3d_TypeOfHighlight_Dynamic` unless you're customizing hover color.

---

## ✅ Fixing Your Code

### 1. Set selection highlight color once (green)

Do this **once during setup**, or early in `OnMouseDown()`:

```cpp
Quantity_Color mySelectColor(Quantity_NOC_GREEN);
context->HighlightStyle(Prs3d_TypeOfHighlight_Selection)->SetColor(mySelectColor);
```

> Note: Use `Prs3d_TypeOfHighlight_Selection`, not `Dynamic`.

---

### 2. Use actual selection instead of Hilight

Replace this block in `OnMouseDown()`:

```cpp
context->Hilight(detectedIO, Standard_False);
lastHilightedObjects.push_back(detectedIO);
```

with:

```cpp
context->AddOrRemoveSelected(detectedIO, Standard_False);
lastHilightedObjects.push_back(detectedIO);
```

Now you're really selecting the object — and OCCT will maintain its highlight across zoom/pan.

---

### 3. Don't set selection color to dynamic

Remove this:

```cpp
context->HighlightStyle(Prs3d_TypeOfHighlight_Dynamic)->SetColor(mySelectColor);
```

Or keep it only if you want hover color to be green — but that’s likely not what you intend.

---

### ✅ Summary

| What You Want               | What to Use                               |
| --------------------------- | ----------------------------------------- |
| Hover highlight (red)       | `Prs3d_TypeOfHighlight_Dynamic`           |
| Selection highlight (green) | `Prs3d_TypeOfHighlight_Selection`         |
| Highlight on mouse over     | `MoveTo(x, y, view)` + dynamic style      |
| Permanent selection         | `AddOrRemoveSelected()` + selection style |

---

### Optional: Ensure selections persist

If you're doing this:

```cpp
context->Select(Standard_True);  // <-- This clears previous selection
```

Then remove it unless you want to **deselect everything**.

---

### Bonus Tip: Clean toggle logic

If you want to toggle selection on repeated clicks, check:

```cpp
if (context->IsSelected(detectedIO)) {
    context->Remove(detectedIO, Standard_True);
} else {
    context->AddOrRemoveSelected(detectedIO, Standard_True);
}
```

---

Let me know if you want to also support **multi-selection** (Ctrl+click style) or **highlighting on hover without conflict**.

In the file **Prs3d_TypeOfHighlight.hxx**, the enum is:

````cpp
enum Prs3d_TypeOfHighlight {
    Prs3d_TypeOfHighlight_None = 0,
    Prs3d_TypeOfHighlight_Selected,
    Prs3d_TypeOfHighlight_Dynamic,
    Prs3d_TypeOfHighlight_LocalSelected,
    Prs3d_TypeOfHighlight_LocalDynamic,
    Prs3d_TypeOfHighlight_SubIntensity,
    Prs3d_TypeOfHighlight_NB
};
``` :contentReference[oaicite:1]{index=1}

So in your code replace:

```cpp
Prs3d_TypeOfHighlight_Selection
````

with:

```cpp
Prs3d_TypeOfHighlight_Selected
```

Then your calls such as:

```cpp
context->HighlightStyle(Prs3d_TypeOfHighlight_Selected)->SetColor(mySelectColor);
```

should compile and refer to the correct style.

If you like, I can help you correct all your highlight-style usages in your code to use the correct enum.

[1]: https://dev.opencascade.org/doc/refman/html/_prs3d___type_of_highlight_8hxx.html?utm_source=chatgpt.com "Open CASCADE Technology: Prs3d_TypeOfHighlight.hxx File Reference"


---

# 🥔 MouseHandler.cpp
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

#include <Geom_Circle.hxx>
#include <BRep_Tool.hxx>
#include <iostream>

#include <Prs3d_TypeOfHighlight.hxx>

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
    //if (!native || native->context.IsNull() || native->view.IsNull()) return;

    Handle(V3d_View) view = native->view;

    // 3D world coordinates of the tridents
    //gp_Pnt Xtrident(1, 0, 0); // X axis trident at (1, 0, 0)
    //gp_Pnt Ytrident(0, 1, 0); // Y axis trident at (0, 1, 0)
    //gp_Pnt Ztrident(0, 0, 1); // Z axis trident at (0, 0, 1)

    //// Convert the 3D tridents to 2D screen coordinates
    //Standard_Real xScreenX, yScreenX, zScreenX;
    ////view->Project(Xtrident, xScreenX, yScreenX, zScreenX);  // Project X axis trident
    //Standard_Real xScreenY, yScreenY, zScreenY;
    ////view->Project(Ytrident, xScreenY, yScreenY, zScreenY);  // Project Y axis trident
    //Standard_Real xScreenZ, yScreenZ, zScreenZ;
    ////view->Project(Ztrident, xScreenZ, yScreenZ, zScreenZ);  // Project Z axis trident


    //// Define the regions based on the projected screen coordinates of the tridents
    //Rectangle xAxisRegion(xScreenX - 5, yScreenX - 5, 10, 10); // Small area around the X axis trident
    //Rectangle yAxisRegion(xScreenY - 5, yScreenY - 5, 10, 10); // Small area around the Y axis trident
    //Rectangle zAxisRegion(xScreenZ - 5, yScreenZ - 5, 10, 10); // Small area around the Z axis trident

    // Reset view to align with Z axis
    //ResetViewToAxis(view, "Z");

    // Update the context with the mouse position
    //native->context->MoveTo(x, y, view, Standard_True);

    //// Select the shape if detected
    //if (native->context->HasDetectedShape())
    //{
    //    native->context->Select(Standard_True);
    //}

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

                // Optionally handle circle info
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

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    // Update detection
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



    //// Update the current mouse position (this will form the selection rectangle)
    //native->selectEnd = gp_Pnt2d(x, y);

    //// Optionally, draw a rubber-band rectangle for visual feedback
    //Graphic3d_Vec2i p1(
    //    static_cast<Standard_Integer>(native->selectStart.X()),
    //    static_cast<Standard_Integer>(native->selectStart.Y())
    //);
    //Graphic3d_Vec2i p2(
    //    static_cast<Standard_Integer>(native->selectEnd.X()),
    //    static_cast<Standard_Integer>(native->selectEnd.Y())
    //);

    //// Update the selection state without immediate redrawing
    //if (!native->context.IsNull() && !native->view.IsNull()) {
    //    native->context->MoveTo(x, y, native->view, Standard_True);
    //    native->context->Select(Standard_True);
    //}
}

void MouseHandler::OnMouseUp(IntPtr viewerHandlePtr, int x, int y)
{
    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    // Move to and select the object under the cursor
    context->MoveTo(x, y, view, Standard_True);   // Hover detection
    context->Select(Standard_True);               // Click selection

    // Check if a shape was detected and retrieve information
    if (context->HasDetected())
    {
        Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
        if (!detectedIO.IsNull())
        {
            // Highlight the detected object
            context->Hilight(detectedIO, Standard_True);

            // Cast to AIS_Shape to get the shape
            Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(detectedIO);
            if (!aisShape.IsNull())
            {
                TopoDS_Shape detectedShape = aisShape->Shape();

                // Check if it's an edge (since circles are edges in OCCT)
                if (detectedShape.ShapeType() == TopAbs_EDGE)
                {
                    // Extract the curve from the edge (not directly from the shape)
                    TopoDS_Edge edge = TopoDS::Edge(detectedShape);

                    // Define variables to store the curve's start and end parameters
                    Standard_Real first, last;
                    Handle(Geom_Curve) curve = BRep_Tool::Curve(edge, first, last); // Pass first and last as arguments

                    // Downcast the curve to Geom_Circle if it's a circle
                    Handle(Geom_Circle) circle = Handle(Geom_Circle)::DownCast(curve);
                    if (!circle.IsNull())
                    {
                        // Get circle properties (e.g., radius and center)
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
                else if (detectedShape.ShapeType() == TopAbs_VERTEX)
                {
                    // Handle vertex selection if needed
                    TopoDS_Vertex v = TopoDS::Vertex(detectedShape);
                    gp_Pnt p = BRep_Tool::Pnt(v);
                    std::cout << "Selected Vertex: (" << p.X() << ", " << p.Y() << ", " << p.Z() << ")" << std::endl;
                }
                else
                {
                    std::cout << "Selected object is not a circle or vertex." << std::endl;
                }
            }
        }
    }
    else
    {
        std::cout << "No object detected at the cursor." << std::endl;
        std::cout << "Mouse coordinates: (" << x << ", " << y << ")" << std::endl;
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