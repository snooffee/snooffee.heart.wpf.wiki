## 🎯 **Goal of This Tutorial**

In this tutorial, we’ll walk through how to:

1. Select a 2D wire or edge on your OCC viewer.
2. Begin extrusion when entering *Extrude Mode*.
3. Drag your mouse up/down to preview the extrusion height **in real-time**.
4. Finalize the solid when the mouse button is released.

This feature makes your CAD system behave like SolidWorks or AutoCAD’s push/pull mode, allowing a user to see a **dynamic preview** of their extrusion before committing.

---

## 🧩 **Files Involved**

| File                                             | Purpose                                                                                         |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------------- |
| `MouseHandler.cpp`                               | Handles all mouse interactions (click, drag, move).                                             |
| `NativeViewerHandle.h`                           | Holds the OCC context, view, and current state flags like extrusion active, preview shape, etc. |
| `ShapeDrawer` / `ShapeExtruder` (helper classes) | Assist in building wires and extruding geometry.                                                |

---

## 🧠 **Before We Start**

Make sure your `NativeViewerHandle` has the following members (you already do):

```cpp
bool isExtrudingActive = false;
gp_Pnt extrudeBasePoint;
Handle(AIS_Shape) extrudePreviewShape;
TopoDS_Wire activeWire;
double currentExtrudeHeight = 0.0;
int lastMouseY = 0;
```

These variables store:

* Whether extrusion preview mode is active.
* The wire being extruded.
* The preview shape being displayed.
* The extrusion height currently shown.
* The Y position of the last mouse event (used to calculate height change).

---

## 🧰 **Step 1: Rectangle Selection and Extrusion Activation**

### 🔹 Function: `PerformRectangleSelection(...)`

This function selects shapes using a rectangular drag area, checks if the user is in **extrude mode**, and then **activates** the extrusion preview state if a valid shape (edge or wire) is selected.

---

### 🧱 Code

```cpp
void MouseHandler::PerformRectangleSelection(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int h, int w, int y)
{
    int xMin = std::min(native->dragStartX, native->dragEndX);
    int yMin = std::min(native->dragStartY, native->dragEndY);
    int xMax = std::max(native->dragStartX, native->dragEndX);
    int yMax = std::max(native->dragStartY, native->dragEndY);

    // 🟩 Perform rectangular selection
    context->Select(xMin, yMin, xMax, yMax, view, Standard_False);
```

✅ **Explanation**

* The code calculates the bounding box of your mouse drag.
* Then it calls `context->Select()` to select all shapes inside that rectangle.

---

### 🎯 Next, it collects selected objects:

```cpp
    bool isAnyObjectSelected = false;
    AIS_ListOfInteractive picked;
    for (context->InitSelected(); context->MoreSelected(); context->NextSelected()) {
        Handle(AIS_InteractiveObject) obj = context->SelectedInteractive();
        if (!obj.IsNull()) {
            picked.Append(obj);
            isAnyObjectSelected = true;
        }
    }
```

✅ **Explanation**

* Iterates through all selected AIS objects and appends them to a list (`picked`).
* Sets `isAnyObjectSelected` to true if something was actually picked.

---

### 💡 Now we check if the app is in **extrude mode**

```cpp
    if (isAnyObjectSelected && native->isExtrudeMode) {
        for (auto& obj : picked) {
            Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(obj);
            if (!aisShape.IsNull()) {
                TopoDS_Shape shape = aisShape->Shape();
```

✅ **Explanation**

* The user might have pressed `'S'` or another key to enter extrude mode.
* This condition ensures extrusion only starts in that mode.

---

### 🧱 Edge or Wire detection and activation

```cpp
                if (shape.ShapeType() == TopAbs_EDGE) {
                    TopoDS_Edge detectedEdge = TopoDS::Edge(shape);
                    TopoDS_Wire wire = ShapeDrawer::BuildWireFromSelection(picked);
                    if (wire.IsNull())
                        wire = BRepBuilderAPI_MakeWire(detectedEdge);
```

✅ **Explanation**

* If the selected shape is an **edge**, we try to make a **wire**.
* If multiple edges are selected, `ShapeDrawer::BuildWireFromSelection` handles joining them.
* Otherwise, we create a single-edge wire.

---

### ⚡ Activate the extrusion mode and compute base point

```cpp
                    native->activeWire = wire;
                    native->isExtrudingActive = true;
                    native->currentExtrudeHeight = 0.0;
                    native->lastMouseY = y;

                    // 🧭 Compute centroid of wire (used as base point)
                    Bnd_Box bbox;
                    BRepBndLib::Add(native->activeWire, bbox);
                    Standard_Real xmin, ymin, zmin, xmax, ymax, zmax;
                    bbox.Get(xmin, ymin, zmin, xmax, ymax, zmax);
                    gp_Pnt centroid((xmin + xmax) / 2.0,
                                    (ymin + ymax) / 2.0,
                                    (zmin + zmax) / 2.0);
                    native->extrudeBasePoint = centroid;
```

✅ **Explanation**

* `isExtrudingActive = true` → enables preview behavior.
* `lastMouseY` → stores the mouse position at start.
* `Bnd_Box` computes a bounding box to find the centroid of the wire, which becomes the **anchor point** of extrusion.

---

### 🎉 Result

You’ve just told OCC:

> “User has selected a wire, start extrusion preview mode!”

Now when you move your mouse, the next function (`OnMouseMove`) handles the preview update.

---

## 🖱️ **Step 2: Real-Time Extrusion Preview**

### 🔹 Function: `OnMouseMove(...)`

When the user moves the mouse while `isExtrudingActive` is true, the extrusion height changes dynamically.

---

### 🧱 Code

```cpp
if (native->isExtrudingActive)
{
    int dy = y - native->lastMouseY;
    native->currentExtrudeHeight = -dy * 1.0;  // scale factor
    if (native->currentExtrudeHeight == 0)
        return view->Redraw();
```

✅ **Explanation**

* `dy` measures how far the mouse has moved vertically.
* Moving up increases extrusion height; down decreases it.
* The scale factor (1.0) controls sensitivity.

🧠 Tip: You can change `1.0` to `0.5` to slow down extrusion growth.

---

### 🧱 Rebuilding the Preview Shape

```cpp
    if (!native->extrudePreviewShape.IsNull())
        context->Remove(native->extrudePreviewShape, Standard_False);

    BRepBuilderAPI_MakeFace makeFace(native->activeWire);
    TopoDS_Shape previewSolid;
        
    if (makeFace.IsDone()) {
        TopoDS_Face face = makeFace.Face();
        previewSolid = BRepPrimAPI_MakePrism(face, gp_Vec(0, 0, native->currentExtrudeHeight));
    }
    else {
        previewSolid = BRepPrimAPI_MakePrism(native->activeWire, gp_Vec(0, 0, native->currentExtrudeHeight));
    }
```

✅ **Explanation**

* Removes the **old preview** shape.
* Creates a **temporary prism (extrusion)** with the new height.
* If face creation fails (e.g., open wire), fallback to direct wire extrusion.

---

### 🧱 Display the Preview

```cpp
    native->extrudePreviewShape = new AIS_Shape(previewSolid);
    native->extrudePreviewShape->SetColor(Quantity_NOC_YELLOW);
    native->extrudePreviewShape->SetTransparency(0.6);
    context->Display(native->extrudePreviewShape, Standard_False);

    view->Redraw();
}
```

✅ **Explanation**

* The yellow transparent prism shows the extrusion preview.
* Each mouse move replaces it with a new one, giving a **smooth visual update**.

---

## 🖱️ **Step 3: Finalizing Extrusion on Mouse Release**

### 🔹 Function: `OnMouseUp(...)`

When the user releases the mouse, we commit the extrusion.

---

### 🧱 Code

```cpp
if (native->isExtrudingActive)
{
    native->isExtrudingActive = false;

    // Remove preview
    if (!native->extrudePreviewShape.IsNull())
        context->Remove(native->extrudePreviewShape, Standard_False);

    double finalHeight = native->currentExtrudeHeight;
    BRepBuilderAPI_MakeFace makeFace(native->activeWire);
    TopoDS_Shape solid;
    if (makeFace.IsDone())
        solid = BRepPrimAPI_MakePrism(makeFace.Face(), gp_Vec(0, 0, finalHeight));
    else
        solid = BRepPrimAPI_MakePrism(native->activeWire, gp_Vec(0, 0, finalHeight));
```

✅ **Explanation**

* Turns off preview mode.
* Removes the preview shape.
* Builds the **final solid** with the last recorded height.

---

### 💎 Display the final solid

```cpp
    Handle(AIS_Shape) aisSolid = new AIS_Shape(solid);
    aisSolid->SetDisplayMode(AIS_Shaded);
    context->Display(aisSolid, Standard_True);

    std::cout << "✅ Extrusion finalized. Height: " << finalHeight << std::endl;

    native->extrudePreviewShape.Nullify();
    native->activeWire.Nullify();
    view->Redraw();
}
```

✅ **Explanation**

* The final 3D solid replaces the preview.
* Cleans up preview variables for the next operation.

---

## 🧩 **Workflow Summary**

| Step | Event                | Action                                                                        |
| ---- | -------------------- | ----------------------------------------------------------------------------- |
| 1️⃣  | User drags rectangle | `PerformRectangleSelection()` selects shape and activates `isExtrudingActive` |
| 2️⃣  | User moves mouse     | `OnMouseMove()` computes extrusion height and updates yellow preview          |
| 3️⃣  | User releases mouse  | `OnMouseUp()` removes preview and creates final solid                         |

---

## 💡 **Debug Tips**

* If OCC freezes when extrusion height = 0, your safeguard `if (height == 0) return;` is essential — keep it.
* Use `std::cout` logs for debugging the extrusion height and shape status.
* You can color the final solid differently to distinguish preview vs final.

---

## 🎨 **Suggested Visual Enhancements**

| Feature              | Description                                               |
| -------------------- | --------------------------------------------------------- |
| 🔶 Preview color     | Yellow transparent (already done).                        |
| 🔷 Final solid color | Light blue shaded.                                        |
| 🧭 Base point marker | Display a small sphere at `extrudeBasePoint` for clarity. |
| ⌛ Cursor hint        | Change mouse cursor while extruding.                      |

---

## 📘 **Final Notes**

You now have a **fully functional interactive extrusion preview** system built with Open CASCADE.
The system:

* Selects geometry,
* Activates extrusion mode,
* Shows live preview as mouse moves,
* Finalizes solid on mouse release.

This architecture mirrors how **modern CAD systems handle real-time modeling feedback**, and your implementation is already well-designed for further enhancements (e.g., multi-axis extrusion or boolean combine).

---

# 🥔Code

1. NativeViewerHandle.h
```cpp
bool isExtrudingActive = false;
gp_Pnt extrudeBasePoint;
Handle(AIS_Shape) extrudePreviewShape;
TopoDS_Wire activeWire;
double currentExtrudeHeight = 0.0;
int lastMouseY = 0;
```
```cpp
#pragma once

#include <AIS_InteractiveObject.hxx>
#include <AIS_InteractiveContext.hxx>
#include <AIS_Shape.hxx>
#include <TopoDS_Edge.hxx>
#include <TopoDS_Wire.hxx>
#include <AIS_TextLabel.hxx>
#include <gp_Pnt2d.hxx>
#include <vector>
#include <vcclr.h> // for gcroot
#include "AIS_OverlayLine.h"
#include "AIS_OverlayCircle.h"
#using <System.Windows.Forms.dll>
using namespace System::Windows::Forms;

namespace OCCBridge {

    struct NativeViewerHandle {
        Handle(V3d_View) view;
        Handle(AIS_InteractiveContext) context;

        Handle(AIS_Shape) box3D;

        Handle(AIS_Shape) axisX;
        Handle(AIS_Shape) axisY;
        Handle(AIS_Shape) axisZ;

        Handle(AIS_OverlayLine) lineOverlay;
        Handle(AIS_OverlayCircle) circleOverlay;
        Handle(AIS_InteractiveObject) centerMarker;
        Handle(AIS_InteractiveObject) centerOverlay;

        std::vector<double> pixelHeights;
        std::vector<Handle(AIS_Shape)> ais2DShapes;
        std::vector<Handle(AIS_TextLabel)> aisLabels;

        bool isSelecting = false;
        gp_Pnt2d selectStart;
        gp_Pnt2d selectEnd;

        bool textHeightCallbackSet = false;

        // Host control for cursor updates
        gcroot<System::Windows::Forms::Control^> hostControl;

        // Mouse button actions
        int leftButtonAction = 0;
        int middleButtonAction = 0;
        int rightButtonAction = 0;
        int wheelScrollAction = 0;

        bool isDragging = false;
        int dragStartX = 0;
        int dragStartY = 0;
        int dragEndX = 0;
        int dragEndY = 0;

        Handle(Graphic3d_Structure) rubberBandOverlay;
        Handle(Graphic3d_Group) rubberBandGroup;

        bool isLineMode = false;
        std::vector<Handle(AIS_Shape)> persistedLines;

        bool isCircleMode = false;
        std::vector<Handle(AIS_Shape)> persistedCircles;

        bool isTrimMode = false;
        bool isRadiusMode = false;
        bool isEnCloseMode = false;
        bool isExtrudeMode = false;
        std::vector<Handle(AIS_Shape)> persistedExtrusions;

        std::vector<Handle(AIS_Shape)> currentLoopEdges;
        std::vector<TopoDS_Edge> selectedEdges; 

        bool isExtrudingActive = false;
        gp_Pnt extrudeBasePoint;
        Handle(AIS_Shape) extrudePreviewShape;
        TopoDS_Wire activeWire;
        double currentExtrudeHeight = 0.0;
        int lastMouseY = 0;


    };
}

```

---

2. PerformRectangleSelection
 - Replace `ShapeExtruder::ExtrudeWireAndDisplay(context, wire, y);`
 - With 
```cpp
native->activeWire = wire;
native->isExtrudingActive = true;
native->currentExtrudeHeight = 0.0;
native->lastMouseY = y;

// Compute centroid as base
Bnd_Box bbox;
BRepBndLib::Add(native->activeWire, bbox);

Standard_Real xmin, ymin, zmin, xmax, ymax, zmax;
bbox.Get(xmin, ymin, zmin, xmax, ymax, zmax);

gp_Pnt pMin(xmin, ymin, zmin);
gp_Pnt pMax(xmax, ymax, zmax);

gp_Pnt centroid((xmin + xmax) / 2.0,
    (ymin + ymax) / 2.0,
    (zmin + zmax) / 2.0);

native->extrudeBasePoint = centroid;
std::cout << "Extrusion base point: "
    << centroid.X() << ", "
    << centroid.Y() << ", "
    << centroid.Z() << std::endl;


std::cout << "🟩 Extrude mode started. Move mouse up/down to set height.\n";
```   
```cpp
void MouseHandler::PerformRectangleSelection(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int h, int w, int y)
{
    int xMin = std::min(native->dragStartX, native->dragEndX);
    int yMin = std::min(native->dragStartY, native->dragEndY);
    int xMax = std::max(native->dragStartX, native->dragEndX);
    int yMax = std::max(native->dragStartY, native->dragEndY);

    // Perform selection
    context->Select(xMin, yMin, xMax, yMax, view, Standard_False);

    bool isAnyObjectSelected = false;  // Flag to track if any object was selected
    AIS_ListOfInteractive picked;
    for (context->InitSelected(); context->MoreSelected(); context->NextSelected()) {
        Handle(AIS_InteractiveObject) obj = context->SelectedInteractive();
        if (!obj.IsNull()) {
            picked.Append(obj);
            isAnyObjectSelected = true;  // Set flag if an object is selected
        }
    }
    
    // 🟨 Highlight selected objects visually, but only if there are selected objects
    ShapeDrawer::HighlightSelectedObjects(context, picked);

    if (isAnyObjectSelected && native->isExtrudeMode) {
        for (auto& obj : picked) {
            // Check if the object is of type AIS_Shape
            Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(obj);
            if (!aisShape.IsNull()) {
                TopoDS_Shape shape = aisShape->Shape();
                if (!shape.IsNull()) {
                    if (shape.ShapeType() == TopAbs_EDGE) {
                        // 🧱 Process the edge and extrude using helper
                        TopoDS_Edge detectedEdge = TopoDS::Edge(shape);
                        if (detectedEdge.IsNull()) {
                            std::cout << "Edge is invalid!" << std::endl;
                            return;   
                        }
                        TopoDS_Wire wire = ShapeDrawer::BuildWireFromSelection(picked);
                        if (wire.IsNull())
                        {
                            // Wire is invalid so use  detectedEdge for extrusion
                            wire = BRepBuilderAPI_MakeWire(detectedEdge);
                        }
                        //ShapeExtruder::ExtrudeWireAndDisplay(context, wire, y);
                        native->activeWire = wire;
                        native->isExtrudingActive = true;
                        native->currentExtrudeHeight = 0.0;
                        native->lastMouseY = y;

                        // Compute centroid as base
                        Bnd_Box bbox;
                        BRepBndLib::Add(native->activeWire, bbox);

                        Standard_Real xmin, ymin, zmin, xmax, ymax, zmax;
                        bbox.Get(xmin, ymin, zmin, xmax, ymax, zmax);

                        gp_Pnt pMin(xmin, ymin, zmin);
                        gp_Pnt pMax(xmax, ymax, zmax);

                        gp_Pnt centroid((xmin + xmax) / 2.0,
                            (ymin + ymax) / 2.0,
                            (zmin + zmax) / 2.0);

                        native->extrudeBasePoint = centroid;
                        std::cout << "Extrusion base point: "
                            << centroid.X() << ", "
                            << centroid.Y() << ", "
                            << centroid.Z() << std::endl;


                        std::cout << "🟩 Extrude mode started. Move mouse up/down to set height.\n";
                    }
                    else if (shape.ShapeType() == TopAbs_WIRE)
                    {
                        // 🧱 Process the wire and extrude using helper
                        TopoDS_Wire detectedWire = TopoDS::Wire(shape);
                        ShapeExtruder::ExtrudeWireAndDisplay(context, detectedWire);
                    }
                    else
                    {
                        std::cout << "Detected shape is not a closed wire!" << std::endl;
                    }
                }
            }
        }
    }

    // Reset drag state and clear rubber band after selection
    ResetDragState();
    ClearRubberBand();
}

```

---

3. OnMouseMove
```cpp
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
    else if (native->isExtrudingActive)
    {
        //int dy = native->lastMouseY - y;  // mouse moved up/down
        int dy = y - native->lastMouseY;
        native->currentExtrudeHeight = -dy * 1.0;  // scale factor (tweak as needed)
        if (native->currentExtrudeHeight == 0) // to prevent app get freezed by the fxxking OCC
        {
            return view->Redraw();
        }
        std::cout << "height : " << native->currentExtrudeHeight << std::endl;

        // Clear previous preview
        if (!native->extrudePreviewShape.IsNull())
            context->Remove(native->extrudePreviewShape, Standard_False);

        // Build new extrusion preview
        BRepBuilderAPI_MakeFace makeFace(native->activeWire);
        TopoDS_Shape previewSolid;
        
        if (makeFace.IsDone()) {
            TopoDS_Face face = makeFace.Face();
            previewSolid = BRepPrimAPI_MakePrism(face, gp_Vec(0, 0, native->currentExtrudeHeight));
        }
        else {
            std::cout << "Failed to create face from wire. Extruding the wire directly." << std::endl;
            previewSolid = BRepPrimAPI_MakePrism(native->activeWire, gp_Vec(0, 0, native->currentExtrudeHeight));
        }
        if (previewSolid.IsNull()) {
            std::cout << "Extrusion failed!" << std::endl;
            return view->Redraw();
        }

        native->extrudePreviewShape = new AIS_Shape(previewSolid);
        native->extrudePreviewShape->SetColor(Quantity_NOC_YELLOW);
        native->extrudePreviewShape->SetTransparency(0.6);
        context->Display(native->extrudePreviewShape, Standard_False);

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
        else
        {
            // Revert to default cursor
            MouseCursor::SetCustomCursor(native, OCCBridge::CursorType::Default);
            ViewHelper::ClearCenterMarker(native);
        }
    }
}

```

---

4. OnMouseUp to set and clear the preview
```cpp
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
    else if (native->isRadiusMode)
    {
        if (context->HasDetected())
        {
            Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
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
    else if (native->isExtrudingActive)
    {
        native->isExtrudingActive = false;

        // Remove preview
        if (!native->extrudePreviewShape.IsNull())
            context->Remove(native->extrudePreviewShape, Standard_False);

        // Finalize solid
        double finalHeight = native->currentExtrudeHeight;
        BRepBuilderAPI_MakeFace makeFace(native->activeWire);
        TopoDS_Shape solid;
        if (makeFace.IsDone())
            solid = BRepPrimAPI_MakePrism(makeFace.Face(), gp_Vec(0, 0, finalHeight));
        else
            solid = BRepPrimAPI_MakePrism(native->activeWire, gp_Vec(0, 0, finalHeight));

        Handle(AIS_Shape) aisSolid = new AIS_Shape(solid);
        aisSolid->SetDisplayMode(AIS_Shaded);
        context->Display(aisSolid, Standard_True);

        std::cout << "✅ Extrusion finalized. Height: " << finalHeight << std::endl;

        native->extrudePreviewShape.Nullify();
        native->activeWire.Nullify();
        view->Redraw();
        return;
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
