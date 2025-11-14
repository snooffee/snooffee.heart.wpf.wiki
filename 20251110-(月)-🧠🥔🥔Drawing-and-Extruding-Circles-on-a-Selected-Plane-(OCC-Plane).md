## **1️⃣ Setup: NativeViewerHandle**

We need to store the 3D context for drawing and extruding shapes. Extend your `NativeViewerHandle` with the following members:

```cpp
// Mouse drag & circle creation
gp_Pnt dragStartPoint;   // Store first click 3D point
gp_Pnt planeOrigin;      // Origin of selected face plane
gp_Dir planeNormal;      // Normal of selected face plane

// Overlay & extrusion
Handle(AIS_OverlayCircle) circleOverlay;
Handle(AIS_Shape) activeWire;       // Active circle wire
Handle(AIS_Shape) extrudePreviewShape;
double currentExtrudeHeight;
int dragStartX, dragStartY;
int dragEndX, dragEndY;
bool isDragging = false;
```

### **Helper: Get a 3D point on a plane from mouse screen coordinates**

```cpp
gp_Pnt Get3DPntOnPlane(
    const Handle(V3d_View)& view,
    const gp_Pnt& planeOrigin,
    const gp_Dir& planeNormal,
    int xPixel, int yPixel)
{
    // Convert screen pixel to eye ray
    Standard_Real xEye, yEye, zEye;
    Standard_Real xDir, yDir, zDir;
    view->Convert(xPixel, yPixel, xEye, yEye, zEye);
    view->Proj(xDir, yDir, zDir);

    gp_Pnt eye(xEye, yEye, zEye);
    gp_Dir dir(gp_Vec(xDir, yDir, zDir));
    gp_Vec l(eye, eye.Translated(dir));

    // Plane intersection
    gp_Vec n(planeNormal.X(), planeNormal.Y(), planeNormal.Z());
    gp_Vec eyeToPlane(planeOrigin, eye);
    double denom = n.Dot(l);
    if (fabs(denom) < Precision::Confusion()) return gp_Pnt(); // parallel
    double t = -n.Dot(eyeToPlane) / denom;
    return eye.Translated(l * t);
}
```

✅ This ensures we can map 2D mouse coordinates onto any arbitrary 3D plane.

---

## **2️⃣ Mouse Handling**

We need three handlers for **circle drawing**: `MouseDown`, `MouseMove`, `MouseUp`.

---

### **2.1 OnMouseDown: Detect the clicked plane**

```cpp
if (native->isCircleMode)
{
    // Prepare context for face detection
    context->Deactivate();
    context->Activate(TopAbs_FACE);  // Only detect faces
    context->MoveTo(x, y, view, Standard_True);

    if (!context->HasDetected())
        return;

    // Get detected AIS_Shape
    Handle(AIS_Shape) detected = Handle(AIS_Shape)::DownCast(context->DetectedInteractive());
    if (detected.IsNull())
        return;

    // Get TopoDS_Shape from detection
    TopoDS_Shape subShape = context->DetectedShape();
    if (subShape.IsNull())
    {
        Handle(SelectMgr_EntityOwner) owner = context->DetectedOwner();
        if (!owner.IsNull() && owner->HasSelectable())
            subShape = Handle(AIS_Shape)::DownCast(owner->Selectable())->Shape();
    }

    // Ensure it is a face
    if (subShape.IsNull() || subShape.ShapeType() != TopAbs_FACE)
        return;

    TopoDS_Face clickedFace = TopoDS::Face(subShape);

    // Get the plane
    Handle(Geom_Surface) surf = BRep_Tool::Surface(clickedFace);
    Handle(Geom_Plane) plane = Handle(Geom_Plane)::DownCast(surf);
    if (plane.IsNull()) return;

    // Store plane info & starting point
    native->planeOrigin = plane->Location();
    native->planeNormal = plane->Axis().Direction();
    native->dragStartPoint = MouseHelper::Get3DPntOnPlane(view, native->planeOrigin, native->planeNormal, x, y);

    native->dragStartX = x;
    native->dragStartY = y;
    native->isDragging = true;

    view->Redraw();
    return;
}
```

✅ This stores the **plane origin and normal** for subsequent circle drawing.

---

### **2.2 OnMouseMove: Update circle overlay**

```cpp
else if (native->isCircleMode)
{
    // Detect the face under the mouse
    Handle(AIS_InteractiveObject) detectedObj;
    if (context->MoveTo(x, y, view, Standard_True) && context->HasDetected())
        detectedObj = context->DetectedInteractive();

    if (!detectedObj.IsNull())
    {
        Handle(AIS_Shape) detectedShapeHandle = Handle(AIS_Shape)::DownCast(detectedObj);
        if (!detectedShapeHandle.IsNull())
        {
            TopoDS_Shape topoShape = detectedShapeHandle->Shape();
            if (topoShape.ShapeType() == TopAbs_FACE)
            {
                TopoDS_Face face = TopoDS::Face(topoShape);
                Handle(Geom_Surface) surf = BRep_Tool::Surface(face);
                Handle(Geom_Plane) plane = Handle(Geom_Plane)::DownCast(surf);
                if (!plane.IsNull())
                {
                    gp_Pnt planeOrigin = plane->Location();
                    gp_Dir planeNormal = plane->Axis().Direction();

                    gp_Pnt cursor3D = MouseHelper::Get3DPntOnPlane(view, planeOrigin, planeNormal, x, y);

                    gp_Vec radiusVec(native->dragStartPoint, cursor3D);
                    double radius = radiusVec.Magnitude();

                    if (native->circleOverlay.IsNull())
                        native->circleOverlay = new AIS_OverlayCircle();

                    native->circleOverlay->SetCircle(native->dragStartPoint, radius);
                    context->Display(native->circleOverlay, Standard_True);
                    view->Redraw();
                }
            }
        }
    }
}
```

✅ This **updates a temporary overlay circle** while dragging.

---

### **2.3 OnMouseUp: Finalize circle**

```cpp
else if (native->isCircleMode)
{
    native->dragEndX = x;
    native->dragEndY = y;

    gp_Pnt endPnt = MouseHelper::Get3DPntOnPlane(view, native->planeOrigin, native->planeNormal, x, y);
    double radius = native->dragStartPoint.Distance(endPnt);

    gp_Ax2 circleAxis(native->dragStartPoint, native->planeNormal);
    gp_Circ circle(circleAxis, radius);

    TopoDS_Edge circleEdge = ShapeDrawer::CreateCircleSafe(circle);
    Handle(AIS_Shape) aisCircle = new AIS_Shape(circleEdge);
    context->Display(aisCircle, Standard_True);

    if (!native->circleOverlay.IsNull())
        context->Remove(native->circleOverlay, Standard_True);

    native->isDragging = false;
    view->Redraw();
}
```

✅ Now the **final circle edge** is created on the exact plane.

---

## **3️⃣ Extrusion**

Extrusion should **follow the circle’s plane normal** and match mouse drag direction.

---

### **3.1 Mouse drag: compute extrusion height**

```cpp
void HandleExtrude(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int y)
{
    int dy = y - native->lastMouseY;

    auto isWorldAlignedPlane = [](const gp_Dir& n)
    {
        double dx = Abs(n.Dot(gp::DX()));
        double dy = Abs(n.Dot(gp::DY()));
        double dz = Abs(n.Dot(gp::DZ()));
        return (dx > 0.99 || dy > 0.99 || dz > 0.99);
    };

    if (isWorldAlignedPlane(native->planeNormal))
        native->currentExtrudeHeight = -dy * 1.0;
    else
        native->currentExtrudeHeight = dy * 1.0;

    if (native->currentExtrudeHeight == 0)
    {
        view->Redraw();
        return;
    }

    if (!native->extrudePreviewShape.IsNull())
        context->Remove(native->extrudePreviewShape, Standard_False);

    ShapeExtruder extruder(native);
    extruder.ExtrudeWireAndDisplayPreview(context);
    view->Redraw();
}
```

✅ This **handles world-aligned planes and arbitrary planes**, ensuring the extrusion follows mouse movement.

---

### **3.2 ShapeExtruder: Preview and Final Extrude**

#### **Preview:**

```cpp
bool ShapeExtruder::ExtrudeWireAndDisplayPreview(const Handle(AIS_InteractiveContext)& context)
{
    BRepBuilderAPI_MakeFace makeFace(native->activeWire);
    if (!makeFace.IsDone()) return false;

    TopoDS_Face face = makeFace.Face();
    Handle(Geom_Surface) surf = BRep_Tool::Surface(face);
    Handle(Geom_Plane) geomPlane = Handle(Geom_Plane)::DownCast(surf);
    if (geomPlane.IsNull()) return false;

    gp_Pln plane = geomPlane->Pln();
    gp_Vec extrudeDir(plane.Axis().Direction());
    extrudeDir *= native->currentExtrudeHeight;

    TopoDS_Shape previewSolid = BRepPrimAPI_MakePrism(face, extrudeDir);
    if (previewSolid.IsNull()) return false;

    if (!native->extrudePreviewShape.IsNull())
        context->Remove(native->extrudePreviewShape, Standard_False);

    native->extrudePreviewShape = new AIS_Shape(previewSolid);
    native->extrudePreviewShape->SetColor(Quantity_NOC_PINK);
    native->extrudePreviewShape->SetTransparency(0.0);
    native->extrudePreviewShape->SetDisplayMode(AIS_Shaded);
    context->Display(native->extrudePreviewShape, Standard_False);

    return true;
}
```

#### **Final Extrude:**

```cpp
bool ShapeExtruder::ExtrudeWireAndDisplayFinal(const Handle(AIS_InteractiveContext)& context, int finalHeight)
{
    BRepBuilderAPI_MakeFace makeFace(native->activeWire);
    if (!makeFace.IsDone()) return false;

    TopoDS_Face face = makeFace.Face();
    Handle(Geom_Surface) surf = BRep_Tool::Surface(face);
    Handle(Geom_Plane) geomPlane = Handle(Geom_Plane)::DownCast(surf);
    if (geomPlane.IsNull()) return false;

    gp_Pln plane = geomPlane->Pln();
    gp_Vec extrudeDir(plane.Axis().Direction());
    extrudeDir *= native->currentExtrudeHeight;

    TopoDS_Shape solid = BRepPrimAPI_MakePrism(face, extrudeDir);
    if (solid.IsNull()) return false;

    Handle(AIS_Shape) aisSolid = new AIS_Shape(solid);
    aisSolid->SetColor(Quantity_NOC_ORANGE);
    aisSolid->SetDisplayMode(AIS_Shaded);
    context->Display(aisSolid, Standard_True);

    native->extrudePreviewShape.Nullify();
    native->activeWire.Nullify();

    return true;
}
```

✅ This **ensures the extrusion always follows the plane normal**, works for all plane orientations, and matches the mouse drag direction.

---

## **✅ Summary / Key Points**

1. **Detect the face plane** when the user clicks, store `planeOrigin` and `planeNormal`.
2. **Map mouse movement to 3D points on the plane** using `Get3DPntOnPlane`.
3. **Draw temporary circle overlay** while dragging the mouse.
4. **Finalize the circle** on mouse up with `TopoDS_Edge` on the correct plane.
5. **Extrude along the plane normal** using `BRepPrimAPI_MakePrism`, matching mouse drag direction for natural interaction.
6. **Handles arbitrary plane orientation** and world-aligned planes consistently.

---

This setup fully solves the problems we discussed today:

* Circles drawn on any plane follow that plane.
* Mouse drag direction matches extrusion.
* Preview and final extrusion are consistent.
* Works for tilted planes, normals facing any direction, and world-aligned planes.

---

# 🍄ShapeExtruder.cpp
```cpp
#include "pch.h"                     // Required for Visual Studio precompiled headers
#include "ShapeExtruder.h"
#include "NativeViewerHandle.h"
#include <Quantity_Color.hxx>
#include <AIS_Shape.hxx>
#include <BRepBuilderAPI_MakeFace.hxx>
#include <BRepPrimAPI_MakePrism.hxx>
#include <iostream>


#include <Geom_Surface.hxx>
#include <Geom_Plane.hxx>
#include <BRep_Tool.hxx>
#include <gp_Pln.hxx>
#include <gp_Vec.hxx>

using namespace OCCBridge;

ShapeExtruder::ShapeExtruder(NativeViewerHandle* nativeHandle)
    : native(nativeHandle)
{
}

bool ShapeExtruder::ExtrudeWireAndDisplayPreview(const Handle(AIS_InteractiveContext)& context)
{
    // Build planar face from wire
    BRepBuilderAPI_MakeFace makeFace(native->activeWire);
    if (!makeFace.IsDone()) {
        std::cout << "❌ Failed to build face from wire." << std::endl;
        return false;
    }

    TopoDS_Face face = makeFace.Face();

    // Extract real plane from the face
    Handle(Geom_Surface) surf = BRep_Tool::Surface(face);
    Handle(Geom_Plane) geomPlane = Handle(Geom_Plane)::DownCast(surf);
    if (geomPlane.IsNull()) {
        std::cout << "❌ The selected wire is not planar!" << std::endl;
        return false;
    }

    // Correct world-space normal
    gp_Pln plane = geomPlane->Pln();
    gp_Vec extrudeDir(plane.Axis().Direction());
    extrudeDir *= native->currentExtrudeHeight; // Apply height (positive or negative)

    // Extrude
    TopoDS_Shape previewSolid = BRepPrimAPI_MakePrism(face, extrudeDir);
    if (previewSolid.IsNull()) {
        std::cout << "❌ Extrusion failed." << std::endl;
        return false;
    }

    // Display preview shape
    if (!native->extrudePreviewShape.IsNull())
        context->Remove(native->extrudePreviewShape, Standard_False);

    native->extrudePreviewShape = new AIS_Shape(previewSolid);
    native->extrudePreviewShape->SetColor(Quantity_NOC_PINK);
    native->extrudePreviewShape->SetTransparency(0.0);
    native->extrudePreviewShape->SetDisplayMode(AIS_Shaded);
    context->Display(native->extrudePreviewShape, Standard_False);

    return true;
}


bool ShapeExtruder::ExtrudeWireAndDisplayFinal(const Handle(AIS_InteractiveContext)& context, int finalHeight)
{
    // Build planar face from wire
    BRepBuilderAPI_MakeFace makeFace(native->activeWire);
    if (!makeFace.IsDone()) {
        std::cout << "❌ Failed to build face from wire." << std::endl;
        return false;
    }

    TopoDS_Face face = makeFace.Face();

    // Extract real plane from the face
    Handle(Geom_Surface) surf = BRep_Tool::Surface(face);
    Handle(Geom_Plane) geomPlane = Handle(Geom_Plane)::DownCast(surf);
    if (geomPlane.IsNull()) {
        std::cout << "❌ The selected wire is not planar!" << std::endl;
        return false;
    }

    // Correct world-space normal
    gp_Pln plane = geomPlane->Pln();
    gp_Vec extrudeDir(plane.Axis().Direction());
    extrudeDir *= native->currentExtrudeHeight; // Apply height (positive or negative)

    // Extrude
    TopoDS_Shape solid = BRepPrimAPI_MakePrism(face, extrudeDir);
    if (solid.IsNull()) {
        std::cout << "❌ Extrusion failed." << std::endl;
        return false;
    }

    Handle(AIS_Shape) aisSolid = new AIS_Shape(solid);
    aisSolid->SetColor(Quantity_NOC_ORANGE);
    aisSolid->SetDisplayMode(AIS_Shaded);
    context->Display(aisSolid, Standard_True);

    //std::cout << "✅ Extrusion finalized. Height: " << finalHeight << std::endl;

    native->extrudePreviewShape.Nullify();
    native->activeWire.Nullify();

    return true;
}

```

# 🍄MouseHelper.cpp
```cpp
#include "pch.h"
#include "MouseHelper.h"
#include "GeometryHelper.h"
#include "LineDrawer.h"
#include "CircleDrawer.h"
#include "EllipseDrawer.h"
#include "ViewHelper.h"
#include "ShapeDrawer.h"
#include "ShapeExtruder.h"
#include "ShapeBooleanOperator.h"
#include "MateHelper.h"
#include "NativeViewerHandle.h"
#include "TextDrawer.h"
#include "DimensionHelper.h"
#include <TopoDS.hxx>
#include "MouseCursor.h"
#include "Print.h"
#include <BRepBuilderAPI_Transform.hxx>
#include <BRepBndLib.hxx>
#include <BRepAdaptor_Curve.hxx>
#include <BRepBuilderAPI_MakeEdge.hxx>
#include <BRepBuilderAPI_MakeWire.hxx>
#include "RectangleDrawer.h"
using namespace OCCBridge;
using namespace GeometryHelper;
using namespace ViewHelper;
using namespace MateHelper;
namespace OCCBridge 
{
   namespace MouseHelper 
   {
       gp_Pnt Get3DPntOnPlane(
           const Handle(V3d_View)& view,
           const gp_Pnt& planeOrigin,
           const gp_Dir& planeNormal,
           int xPixel, int yPixel)
       {
           // Screen → eye ray
           Standard_Real xEye, yEye, zEye;
           Standard_Real xDir, yDir, zDir;

           view->Convert(xPixel, yPixel, xEye, yEye, zEye);
           view->Proj(xDir, yDir, zDir);

           gp_Pnt eye(xEye, yEye, zEye);
           gp_Dir dir(gp_Vec(xDir, yDir, zDir));
           gp_Vec l(eye, eye.Translated(dir));

           // Line-plane intersection
           gp_Vec n(planeNormal.X(), planeNormal.Y(), planeNormal.Z());
           gp_Vec eyeToPlane(planeOrigin, eye);

           double denom = n.Dot(l);
           if (fabs(denom) < Precision::Confusion()) return gp_Pnt(); // parallel

           double t = -n.Dot(eyeToPlane) / denom;
           return eye.Translated(l * t);
       }

       gp_Pnt Get3DPntFromScreen(Handle(V3d_View) view, int x, int y)
       {
           Standard_Real X, Y, Z;
           view->Convert(x, y, X, Y, Z);
           return gp_Pnt(X, Y, 0);
       }
       Handle(AIS_Shape) DrawLine(NativeViewerHandle* native, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w)
       {
           return LineDrawer::DrawLine(view, viewerHandlePtr, native->dragStartX, native->dragStartY, native->dragEndX, native->dragEndY, h, w);
       }
       Handle(AIS_Shape) DrawCircle(NativeViewerHandle* native, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w, int x, int y)
       {
           return new AIS_Shape(CircleDrawer::DrawCircle(view, viewerHandlePtr, native->dragStartX, native->dragStartY, native->dragEndX, native->dragEndY, h, w, x, y));
       }
       Handle(AIS_Shape) DrawRectangle(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w)
       {
           return RectangleDrawer::DrawRectangle(context, native, view);
       }
       Handle(AIS_Shape) DrawEllipse(NativeViewerHandle* native, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w)
       {
           return new AIS_Shape(EllipseDrawer::DrawEllipse(view, viewerHandlePtr, native->dragStartX, native->dragStartY, native->dragEndX, native->dragEndY, h, w));
       }
       void ResetDragState(NativeViewerHandle* native)
       {
           if (!native) return; // 🛡️ Safety check

           native->isDragging = false;
           native->dragEndX = 0;
       }
       void ClearRubberBand(NativeViewerHandle* native)
       {
           if (!native) return; // 🛡️ Safety check

           if (!native->rubberBandOverlay.IsNull()) {
               native->rubberBandOverlay->Erase();
               native->rubberBandOverlay.Nullify();
               native->rubberBandGroup.Nullify();
           }
       }
       void HandleMoveModeMouseDown(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y)
       {
           context->MoveTo(x, y, view, Standard_True);
           if (!context->HasDetected()) return;

           native->movingObject = context->DetectedInteractive();
           if (native->movingObject.IsNull()) return;

           Standard_Real X, Y, Z;
           view->Convert(x, y, X, Y, Z);
           native->lastMousePoint = gp_Pnt(X, Y, Z);
           native->isMoving = true;
       }
       void HandleRotateModeMouseDown(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y)
       {
           context->MoveTo(x, y, view, Standard_True);
           if (!context->HasDetected()) return;

           native->rotatingObject = context->DetectedInteractive();
           if (native->rotatingObject.IsNull()) return;

           native->lastMouseX = x;
           native->lastMouseY = y;
           native->isRotating = true;
       }
       void HandleDefaultMouseDown(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y, bool multipleselect, std::vector<Handle(AIS_InteractiveObject)>& lastHilightedObjects)
       {
           context->Activate(TopAbs_SHAPE);
           context->MoveTo(x, y, view, Standard_True);


           if (native->isCircleMode || native->dragStartX == 0) {
               native->dragStartX = x;
               native->dragStartY = y;
           }

           if (context->HasDetected()) {
               Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
               if (detectedIO.IsNull()) {
                   std::cout << "No interactive object detected!" << std::endl;
                   return;
               }

               Quantity_Color mySelectColor(Quantity_NOC_GREEN);
               context->HighlightStyle(Prs3d_TypeOfHighlight_Selected)->SetColor(mySelectColor);

               auto it = std::find(lastHilightedObjects.begin(), lastHilightedObjects.end(), detectedIO);

               if (it != lastHilightedObjects.end()) {
                   context->Unhilight(detectedIO, Standard_False);
                   lastHilightedObjects.erase(it);
               }
               else {
                   context->AddOrRemoveSelected(detectedIO, Standard_False);
                   lastHilightedObjects.push_back(detectedIO);
               }
           }
           else {
               if (multipleselect) {
                   native->isDragging = true;
                   native->dragStartX = x;
                   native->dragStartY = y;
               }
           }
       }
       void HandleMateModeMouseDown(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y)
       {
           context->Deactivate();
           context->Activate(TopAbs_FACE);

           context->MoveTo(x, y, view, Standard_True);
           if (!context->HasDetected())
           {
               std::cout << "⚠️ No object detected under cursor!" << std::endl;
               return;
           }

           Handle(AIS_Shape) detected = Handle(AIS_Shape)::DownCast(context->DetectedInteractive());
           if (detected.IsNull())
           {
               std::cout << "⚠️ No valid shape detected!" << std::endl;
               return;
           }

           TopoDS_Shape subShape = context->DetectedShape();
           if (subShape.IsNull())
           {
               Handle(SelectMgr_EntityOwner) owner = context->DetectedOwner();
               if (!owner.IsNull() && owner->HasSelectable())
               {
                   subShape = Handle(AIS_Shape)::DownCast(owner->Selectable())->Shape();
               }
           }

           if (subShape.IsNull() || subShape.ShapeType() != TopAbs_FACE)
           {
               std::cout << "⚠️ No face detected (maybe edge or vertex selected)!" << std::endl;
               return;
           }

           TopoDS_Face clickedFace = TopoDS::Face(subShape);

           if (!native->hasFirstMateSelected)
           {
               native->firstMateShape = detected;
               native->firstMateFace = new TopoDS_Face(clickedFace);
               native->hasFirstMateSelected = true;

               // Remove old highlight if exists
               if (!native->highlightedFace.IsNull())
               {
                   context->Remove(native->highlightedFace, Standard_False);
                   native->highlightedFace.Nullify();
               }

               // Create & show highlight
               native->highlightedFace = CreateHighlightedFace(clickedFace);
               context->Display(native->highlightedFace, Standard_False);

               view->Redraw();
               //std::cout << "✅ First mate face selected & highlighted." << std::endl;
               return;
           }
           else
           {
               if (native->firstMateShape.IsNull() || native->firstMateFace == nullptr)
               {
                   std::cout << "❌ Invalid first selection!" << std::endl;
                   native->hasFirstMateSelected = false;
                   return;
               }

               TopoDS_Face face1 = *(native->firstMateFace);
               TopoDS_Face face2 = clickedFace;

               HandleFaceAlignment(context, view, native->firstMateShape, face1, detected, face2);

               delete native->firstMateFace;
               native->firstMateFace = nullptr;
               native->hasFirstMateSelected = false;

               // Remove highlight
               if (!native->highlightedFace.IsNull())
               {
                   context->Remove(native->highlightedFace, Standard_False);
                   native->highlightedFace.Nullify();
               }
           }

           view->Redraw();
       }
       void HandleLineMode(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w, int x, int y)
       {
           Handle(AIS_Shape) aisLine = DrawLine(native, view, viewerHandlePtr, h, w);
           context->Display(aisLine, Standard_True);
           native->persistedLines.push_back(aisLine);
           native->dragStartX = x;
           native->dragStartY = y;
       }
       void HandleCircleMode(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w, int x, int y)
       {
           Handle(AIS_Shape) aisCircle = DrawCircle(native, view, viewerHandlePtr, h, w, x, y);
           context->Display(aisCircle, Standard_True);
           native->persistedCircles.push_back(aisCircle);
           ClearCreateEntity(native);
       }
       void HandleEllipseMode(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w)
       {
           Handle(AIS_Shape) aisEllipse = DrawEllipse(native, view, viewerHandlePtr, h, w);
           context->Display(aisEllipse, Standard_True); // Show the ellipse
           native->persistedEllipses.push_back(aisEllipse); // Save the ellipse for later use
           ClearCreateEntity(native); // Reset state if needed (based on your existing methods)
       }
       void HandleRectangleMode(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w)
       {
           Handle(AIS_Shape) aisRect = DrawRectangle(native, context, view, viewerHandlePtr, h, w);
           if (aisRect.IsNull())
               return;

           context->Display(aisRect, Standard_True);
           native->persistedRectangles.push_back(aisRect);

           ClearCreateEntity(native);
       }
       void HandleTrimMode(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context)
       {
       }
       void HandleRadiusMode(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context)
       {
       }
       void HandleExtrudingMode(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view)
       {
           native->isExtrudingActive = false;
           if (!native->extrudePreviewShape.IsNull())
               context->Remove(native->extrudePreviewShape, Standard_False);

           double finalHeight = native->currentExtrudeHeight;
           ShapeExtruder extruder(native);
           extruder.ExtrudeWireAndDisplayFinal(context, finalHeight);

           view->Redraw();
       }
       void HandleBooleanMode(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y)
       {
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

           // 🧩 1️⃣ Bake any existing local transforms into geometry
           ApplyLocalTransformationToAISShape(aisShape1, context);
           ApplyLocalTransformationToAISShape(aisShape2, context);

           TopoDS_Shape shape1 = aisShape1->Shape();
           TopoDS_Shape shape2 = aisShape2->Shape();
           if (shape1.IsNull() || shape2.IsNull()) return;

           bool success;
           TopoDS_Shape resultShape = ShapeBooleanOperator::PerformBooleanOperation(shape1, shape2, native, context, view, success);

           if (native->isBooleanCutMode)
               ShapeBooleanOperator::FinalizeBooleanResult(native, context, view, resultShape,
                   "Boolean Cut operation succeeded.",
                   "Boolean Cut operation failed.", success);
           else if (native->isBooleanUnionMode)
               ShapeBooleanOperator::FinalizeBooleanResult(native, context, view, resultShape,
                   "Boolean Union operation succeeded.",
                   "Boolean Union operation failed.", success);
           else if (native->isBooleanIntersectMode)
               ShapeBooleanOperator::FinalizeBooleanResult(native, context, view, resultShape,
                   "Boolean Intersect operation succeeded.",
                   "Boolean Intersect operation failed.", success);
       }
       void HandleObjectDetection(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y)
       {
           if (context->HasDetected())
           {
               Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
               if (!detectedIO.IsNull()) {
                   Handle(AIS_TextLabel) textLabel = Handle(AIS_TextLabel)::DownCast(detectedIO);
                   if (!textLabel.IsNull()) {
                       TCollection_ExtendedString text = textLabel->Text();
                       std::wcout << L"Text Selected: " << text.ToExtString() << std::endl;
                       return;
                   }

                   Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(detectedIO);
                   if (!aisShape.IsNull()) {
                       Print::ShapeDetails(aisShape);
                   }
                   else {
                       std::cout << "Detected object is not AIS_Shape or AIS_TextLabel." << std::endl;
                   }
               }
           }
           else {
               //std::cout << "No object detected at the cursor." << std::endl;
               //std::cout << "Mouse coordinates: (" << x << ", " << y << ")" << std::endl;
           }
       }
       void DrawLineOverlay(NativeViewerHandle* native, int height)
       {
           if (native->lineOverlay.IsNull())
               native->lineOverlay = new AIS_OverlayLine();

           int startYFlipped = height - native->dragStartY;
           int endYFlipped = height - native->dragEndY;

           native->lineOverlay->SetEndpoints(
               native->dragStartX,
               startYFlipped,
               native->dragEndX,
               endYFlipped);

           native->context->Display(native->lineOverlay, Standard_True);
       }
       void DrawCircleOverlay(NativeViewerHandle* native, int height)
       {
           if (native->circleOverlay.IsNull())
               native->circleOverlay = new AIS_OverlayCircle();

           double dx = native->dragEndX - native->dragStartX;
           double dy = native->dragEndY - native->dragStartY;
           double radius = std::sqrt(dx * dx + dy * dy);

           int centerYFlipped = height - native->dragStartY;

           native->circleOverlay->SetCircle(
               gp_Pnt(native->dragStartX, centerYFlipped, 0.0),
               radius);

           native->context->Display(native->circleOverlay, Standard_True);
       }
       void DrawEllipseOverlay(NativeViewerHandle* native, int height)
       {
           if (native->ellipseOverlay.IsNull())
               native->ellipseOverlay = new AIS_OverlayEllipse();

           double dx = native->dragEndX - native->dragStartX;
           double dy = native->dragEndY - native->dragStartY;
           double radiusX = std::abs(dx);  // Horizontal radius (X-axis)
           double radiusY = std::abs(dy);  // Vertical radius (Y-axis)

           if (radiusX < radiusY)
           {
               std::swap(radiusX, radiusY);  // Swap if needed
           }

           if (radiusX <= 0 || radiusY <= 0)
           {
               //std::cerr << "Invalid radii: Cannot create ellipse." << std::endl;
               return;
           }

           // Adjust the Y coordinate (Flip to match OpenCASCADE's coordinate system)
           int centerYFlipped = height - native->dragStartY;
           try {
               native->ellipseOverlay->SetEllipse(
                   gp_Pnt(native->dragStartX, centerYFlipped, 0.0),  // Center of ellipse
                   radiusX,  // Major radius (horizontal)
                   radiusY   // Minor radius (vertical)
               );
           }
           catch (const Standard_ConstructionError& e) {
               std::cerr << "Error while constructing the ellipse: " << e.GetMessageString() << std::endl;
               return;
           }

           // Display the ellipse
           native->context->Display(native->ellipseOverlay, Standard_True);
       }
       void DrawRectangleOverlay(NativeViewerHandle* native, int height)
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
       void DrawDimensionOverlay(NativeViewerHandle* native, Handle(V3d_View) view, const gp_Pnt& p1, const gp_Pnt& p2, const gp_Pnt& cursor, bool isFinal)
       {
           if (!native || native->context.IsNull() || view.IsNull()) return;
           Handle(AIS_InteractiveContext) context = native->context;

           DimensionHelper::ClearPreviousOverlays(native, context, isFinal);

           gp_Vec edgeVec(p1, p2);
           if (edgeVec.Magnitude() < 1e-6) return; // avoid zero-length edge
           edgeVec.Normalize();

           gp_Vec perpVec(-edgeVec.Y(), edgeVec.X(), 0.0);
           perpVec.Normalize();

           gp_Vec cursorVec(p1, cursor);
           double offset = cursorVec.Dot(perpVec);

           gp_Pnt dimLineP1 = p1.Translated(perpVec * offset);
           gp_Pnt dimLineP2 = p2.Translated(perpVec * offset);

           DimensionHelper::DrawExtensionLine(native, context, p1, dimLineP1, isFinal);
           DimensionHelper::DrawExtensionLine(native, context, p2, dimLineP2, isFinal);
           DimensionHelper::DrawDimensionLine(native, context, dimLineP1, dimLineP2, isFinal);
           DimensionHelper::DrawArrowheads(native, context, dimLineP1, dimLineP2, edgeVec, isFinal);
           DimensionHelper::DrawLabel(native, context, dimLineP1, dimLineP2, p1, p2, edgeVec, isFinal);

           view->Redraw();
       }
       void DrawSelectionRectangle(NativeViewerHandle* native)
       {
           int xMin = std::min(native->dragStartX, native->dragEndX);
           int yMin = std::min(native->dragStartY, native->dragEndY);
           int xMax = std::max(native->dragStartX, native->dragEndX);
           int yMax = std::max(native->dragStartY, native->dragEndY);

           Quantity_Color red(1.0, 0.0, 0.0, Quantity_TOC_RGB);
           MouseCursor::DrawRubberBandRectangle(native, xMin, yMin, xMax, yMax);
       }
       void HighlightHoveredShape(NativeViewerHandle* native, int x, int y, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view)
       {
           context->Deactivate();
           context->Activate(TopAbs_SHAPE);
           context->MoveTo(x, y, view, Standard_True);

           if (context->HasDetected())
           {
               Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
               if (!detectedIO.IsNull())
               {
                   Quantity_Color hoverColor(Quantity_NOC_YELLOW);
                   context->HighlightStyle(Prs3d_TypeOfHighlight_Dynamic)->SetColor(hoverColor);
                   MouseCursor::SetCustomCursor(native, OCCBridge::CursorType::Crosshair);
               }
           }
           else
           {
               context->Deactivate();
               context->Activate(TopAbs_SHAPE);
               MouseCursor::SetCustomCursor(native, OCCBridge::CursorType::Default);
           }
       }
       void HandleMove(NativeViewerHandle* native, int x, int y, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view)
       {
           Standard_Real X, Y, Z;
           view->Convert(x, y, X, Y, Z);
           gp_Pnt currentPoint(X, Y, Z);

           gp_Vec moveVec(native->lastMousePoint, currentPoint);
           if (moveVec.Magnitude() < 1e-6)
               return;

           Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(native->movingObject);
           if (aisShape.IsNull())
               return;

           TopoDS_Shape originalShape = aisShape->Shape();
           gp_Trsf trsf;
           trsf.SetTranslation(moveVec);
           TopoDS_Shape movedShape = BRepBuilderAPI_Transform(originalShape, trsf).Shape();
           aisShape->Set(movedShape);

           // ✅ Use LocalTransformation instead of replacing the shape
           /*gp_Trsf currentTrsf = aisShape->LocalTransformation();
           gp_Trsf moveTrsf;
           moveTrsf.SetTranslation(moveVec);
           gp_Trsf newTrsf = currentTrsf.Multiplied(moveTrsf);
           aisShape->SetLocalTransformation(newTrsf);*/

           context->MoveTo(x, y, view, Standard_True);
           context->Redisplay(aisShape, Standard_False);
           view->Redraw();

           native->lastMousePoint = currentPoint;
       }
       void HandleRotate(NativeViewerHandle* native, int x, int y, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view)
       {
           int deltaX = x - native->lastMouseX;
           int deltaY = y - native->lastMouseY;
           double sensitivity = 0.5; // degrees per pixel

           double angleX = deltaY * sensitivity * (M_PI / 180.0);  // rotate around X-axis
           double angleZ = deltaX * sensitivity * (M_PI / 180.0);  // rotate around Z-axis

           Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(native->rotatingObject);
           if (aisShape.IsNull())
               return;

           TopoDS_Shape originalShape = aisShape->Shape();

           // Compute bounding box center for rotation pivot
           Bnd_Box bbox;
           BRepBndLib::Add(originalShape, bbox);
           Standard_Real xmin, ymin, zmin, xmax, ymax, zmax;
           bbox.Get(xmin, ymin, zmin, xmax, ymax, zmax);
           gp_Pnt center((xmin + xmax) / 2.0, (ymin + ymax) / 2.0, (zmin + zmax) / 2.0);

           gp_Ax1 axisX(center, gp::DX());
           gp_Ax1 axisZ(center, gp::DZ());

           gp_Trsf trsfX, trsfZ;
           trsfX.SetRotation(axisX, angleX);
           trsfZ.SetRotation(axisZ, angleZ);

           gp_Trsf combinedTrsf = trsfX.Multiplied(trsfZ);
           gp_Trsf currentTrsf = aisShape->LocalTransformation();
           gp_Trsf newTrsf = currentTrsf.Multiplied(combinedTrsf);

           TopoDS_Shape oldShape = aisShape->Shape();
           BRepBuilderAPI_Transform trsfBuilder(oldShape, newTrsf, true);
           TopoDS_Shape newShape = trsfBuilder.Shape();
           aisShape->Set(newShape);
           aisShape->SetLocalTransformation(gp_Trsf());

           context->MoveTo(x, y, view, Standard_True);
           context->Redisplay(aisShape, Standard_False);
           view->Redraw();

           native->lastMouseX = x;
           native->lastMouseY = y;
       }
       void HandleExtrude(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int y)
       {
           int dy = y - native->lastMouseY;

           // Determine extrusion height based on plane type
           // World-aligned planes (XY, XZ, YZ)
           auto isWorldAlignedPlane = [](const gp_Dir& n)
               {
                   double dx = Abs(n.Dot(gp::DX()));
                   double dy = Abs(n.Dot(gp::DY()));
                   double dz = Abs(n.Dot(gp::DZ()));
                   return (dx > 0.99 || dy > 0.99 || dz > 0.99);
               };

           if (isWorldAlignedPlane(native->planeNormal))
           {
               // Simple up/down extrude for world planes
               native->currentExtrudeHeight = -dy * 1.0;
           }
           else
           {
               // Arbitrary face: extrusion follows mouse Y direction
               native->currentExtrudeHeight = dy * 1.0;
           }

           // Stop if no movement
           if (native->currentExtrudeHeight == 0)
           {
               view->Redraw();
               return;
           }

           // Remove previous preview
           if (!native->extrudePreviewShape.IsNull())
               context->Remove(native->extrudePreviewShape, Standard_False);

           // Rebuild preview
           ShapeExtruder extruder(native);
           extruder.ExtrudeWireAndDisplayPreview(context);

           view->Redraw();
       }


       void HandleZoomWindow(NativeViewerHandle* native, Handle(V3d_View) view)
       {
           if (!native || view.IsNull()) return;

           int x1 = native->dragStartX;
           int y1 = native->dragStartY;
           int x2 = native->dragEndX;
           int y2 = native->dragEndY;
           if (std::abs(x2 - x1) > 5 && std::abs(y2 - y1) > 5)
           {
               int xMin = std::min(x1, x2);
               int yMin = std::min(y1, y2);
               int xMax = std::max(x1, x2);
               int yMax = std::max(y1, y2);

               // Auto-center or add zoom margin
               const int margin = 10;
               xMin = std::max(0, xMin - margin);
               yMin = std::max(0, yMin - margin);
               xMax += margin;
               yMax += margin;

               // Perform zoom window
               //view->WindowFitAll(xMin, yMin, xMax, yMax);
               AnimateZoomWindow(native, view, xMin, yMin, xMax, yMax, 30);

               // First clear overlays before redrawing
               MouseHelper::ClearRubberBand(native);

               // Redraw view after clearing overlays
               view->Redraw();

               // Finally reset drag state
               MouseHelper::ResetDragState(native);
           }
       }
       void UpdateHoverDetection(NativeViewerHandle* native,int x, int y,Handle(AIS_InteractiveContext) context,Handle(V3d_View) view)
       {
           if (native == nullptr || context.IsNull() || view.IsNull())
               return;

           if (native->isMateAlignmentMode)
           {
               HandleFaceHover(native, x, y, context, view);
           }
           else
           {
               HandleEdgeHover(native, x, y, context, view);
           }
       }
   }
}

```

# 🍄MouseHandler.cpp
```cpp
#include "pch.h"
#include "NativeViewerHandle.h"
#include "MouseHandler.h"
#include "MouseHelper.h"
#include "MouseCursor.h"
#include "ViewHelper.h"
#include "ShapeDrawer.h"
#include "ShapeExtruder.h"
#include "ShapeBooleanOperator.h"
#include "MateHelper.h"
#include <V3d_View.hxx>
#include <AIS_InteractiveContext.hxx>
#include <AIS_Shape.hxx>
#include <AIS_TextLabel.hxx>
#include <BRepBuilderAPI_MakeEdge.hxx>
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
#include <Quantity_Color.hxx>
#include <vector>
#include <TCollection_ExtendedString.hxx>
#include <TopoDS_Shape.hxx>
#include <string>
#include <TopoDS.hxx>
#include <BRep_Tool.hxx>
#include <iostream>
#include <Prs3d_TypeOfHighlight.hxx>
#include <Geom_TrimmedCurve.hxx>
#include <TopExp_Explorer.hxx>
#include <TopAbs_ShapeEnum.hxx>
#include <TopoDS_Vertex.hxx>
#include <cmath> 
#include "LineDrawer.h"
#include "CircleDrawer.h"
#include "Print.h"
#include <BRepAlgoAPI_Section.hxx>
#include <GeomAPI_ProjectPointOnCurve.hxx>
#include <BRepAdaptor_Curve.hxx>
#include <BRepBuilderAPI_MakeWire.hxx>
#include <TopExp.hxx>
#include <TopTools_HSequenceOfShape.hxx>
#include <NCollection_TListIterator.hxx>
#include <BRepBuilderAPI_Transform.hxx>
#include <GC_MakeArcOfCircle.hxx>
#include <AIS_InteractiveObject.hxx>
#include <SelectMgr_EntityOwner.hxx>
#include "ShapeRevolver.h"
#include "GeometryHelper.h"
#include "RevolveHelper.h"
#include <BRepBuilderAPI_MakeVertex.hxx>
#include <BRepBuilderAPI_MakePolygon.hxx>

#using <System.Windows.Forms.dll>
using namespace System;
using namespace System::Windows::Forms;
using namespace OCCBridge;
using namespace MouseHelper;
using namespace GeometryHelper;
using namespace ViewHelper;
NativeViewerHandle* native;
std::vector<Handle(AIS_InteractiveObject)> lastHilightedObjects;
std::vector<TopoDS_Edge> SortEdgesByConnectivityRobust(const std::vector<TopoDS_Edge>& inputEdges,double tolerance)
{
    if (inputEdges.empty()) return {};

    for (size_t startIndex = 0; startIndex < inputEdges.size(); ++startIndex)
    {
        std::vector<TopoDS_Edge> remaining = inputEdges;
        std::vector<TopoDS_Edge> sorted;

        // Take starting edge
        TopoDS_Edge startEdge = remaining[startIndex];
        remaining.erase(remaining.begin() + startIndex);
        sorted.push_back(startEdge);

        for (size_t step = 0; step < inputEdges.size(); ++step)
        {
            gp_Pnt endP = BRep_Tool::Pnt(TopExp::LastVertex(sorted.back()));
            bool found = false;

            for (auto it = remaining.begin(); it != remaining.end(); ++it)
            {
                gp_Pnt startP = BRep_Tool::Pnt(TopExp::FirstVertex(*it));
                gp_Pnt endP2 = BRep_Tool::Pnt(TopExp::LastVertex(*it));

                if (endP.Distance(startP) < tolerance) {
                    sorted.push_back(*it);
                    remaining.erase(it);
                    found = true;
                    break;
                }
                else if (endP.Distance(endP2) < tolerance) {
                    TopoDS_Edge reversed = TopoDS::Edge((*it).Reversed());
                    sorted.push_back(reversed);
                    remaining.erase(it);
                    found = true;
                    break;
                }
            }

            if (!found) {
                break;
            }
        }

        if (remaining.empty()) {
            // Check closure
            gp_Pnt firstStart = BRep_Tool::Pnt(TopExp::FirstVertex(sorted.front()));
            gp_Pnt lastEnd = BRep_Tool::Pnt(TopExp::LastVertex(sorted.back()));
            if (firstStart.Distance(lastEnd) < tolerance) {
                std::cout << "✅ Connectivity sorted successfully starting at edge " << startIndex << std::endl;
                return sorted;
            }
        }
    }

    std::cout << "❌ Could not find a valid ordering of edges." << std::endl;
    return {};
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
MouseHandler::MouseMode MouseHandler::GetCurrentMode()
{
    if (native->isMateAlignmentMode) return MouseMode::MateAlignment;
    if (native->isMoveMode) return MouseMode::Move;
    if (native->isRotateMode) return MouseMode::Rotate;
    return MouseMode::Default;
}
TopoDS_Face createForcedFace(const TopoDS_Wire& wire) {
    // Fallback method to create a face when wire is incomplete or invalid
    // You can force the face creation by making some assumptions about the wire, 
    // such as converting it into a surface or patch.

    // For simplicity, let's use a default method to create a face from a wire
    TopoDS_Face face;

    // Check if it's a valid wire, otherwise, assume you can create a simple face manually
    if (wire.IsNull()) {
        return face; // Return empty face if wire is not valid
    }

    // Otherwise, attempt to create a face from the wire (even if open)
    try {
        BRepBuilderAPI_MakeFace makeFace(wire);
        if (makeFace.IsDone()) {
            face = makeFace.Face();
        }
    }
    catch (...) {
        // Handle any exceptions or issues during face creation
        std::cout << "Exception occurred while forcing face creation." << std::endl;
    }

    return face;
}
void MouseHandler::StartRotation(IntPtr viewPtr, int x, int y) { 
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); 
    if (view.IsNull()) return;
    view->StartRotation(x, y); 
}
void MouseHandler::Rotate(IntPtr viewPtr, int x, int y) { 
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); 
    if (view.IsNull()) return;
    view->Rotation(x, y); 
    view->Redraw(); 
}
void MouseHandler::Pan(IntPtr viewPtr, int dx, int dy) { Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); view->Pan(dx, dy); view->Redraw(); }
void MouseHandler::Zoom(IntPtr viewPtr, double factor) 
{
    if (!native) return;

    ClearCreateEntity(native);

    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); 
    view->SetZoom(factor); 
    view->Redraw(); 
}
void MouseHandler::ZoomAt(IntPtr viewPtr, int x, int y, double factor) { Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); view->Place(x, y, factor); view->Redraw(); }
void MouseHandler::SetMouseControlSettings(IntPtr viewerHandlePtr, MouseControlSettings^ settings)
{
    if (viewerHandlePtr == IntPtr::Zero || settings == nullptr) return;
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;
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
void MouseHandler::ResetView(IntPtr viewerHandlePtr, int x, int y)
{
    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;
    Handle(V3d_View) view = native->view;

    // Redraw the view after the interaction
    native->view->SetProj(V3d_Zpos);
    native->context->UpdateCurrentViewer();
    native->view->FitAll();
    native->view->Redraw();
}



#include <Geom_Plane.hxx>
#include <Geom_CartesianPoint.hxx>
#include <gp_Pln.hxx>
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

    if (native->isRevolveMode)
    {
        if (!native->isRevolveAxisSet)
        {
            if (RevolveHelper::TrySelectRevolveAxis(native, context))
                return;
            else
                return; // Failed to set axis — abort action
        }
    }
    if (native->isEllipseMode)
    {
        // Record the start point of the ellipse
        native->dragStartX = x;
        native->dragStartY = y;
        native->isDragging = true;  // Enable dragging mode
        return;
    }

    if (native->isZoomWindowMode)
    {
        native->dragStartX = x;
        native->dragStartY = y;
        native->isDragging = true;
        return;
    }

    if (native->isDrawDimensionMode)
    {
        gp_Pnt clickedPnt = Get3DPntFromScreen(view, x, y);

        if (native->isPickingDimensionFirstPoint)
        {
            native->dimPoint1 = clickedPnt;
            native->isPickingDimensionFirstPoint = false;
        }
        else if (!native->isPlacingDimension)
        {
            native->dimPoint2 = clickedPnt;
            native->isPlacingDimension = true;
        }
        else
        {
            native->dimPosition = clickedPnt;

            // Final placement
            DrawDimensionOverlay(native, view, native->dimPoint1, native->dimPoint2, native->dimPosition, true);

            // Clean up temporary overlay
            if (!native->dimLineTemp.IsNull()) context->Remove(native->dimLineTemp, Standard_False);
            if (!native->dimLabelTemp.IsNull()) context->Remove(native->dimLabelTemp, Standard_False);
            native->dimLineTemp.Nullify();
            native->dimLabelTemp.Nullify();

            native->isDrawDimensionMode = false;
            native->isPickingDimensionFirstPoint = true;
            native->isPlacingDimension = false;
        }

        view->Redraw();
        return;
    }


    
    if (native->isCircleMode)
    {
        // Step 0: Prepare context for face detection
        context->Deactivate();
        context->Activate(TopAbs_FACE);  // Only detect faces

        context->MoveTo(x, y, view, Standard_True);

        if (!context->HasDetected())
        {
            std::cout << "⚠️ No object detected under cursor!" << std::endl;
            return;
        }

        // Step 1: Try to get the detected AIS_Shape
        Handle(AIS_Shape) detected = Handle(AIS_Shape)::DownCast(context->DetectedInteractive());
        if (detected.IsNull())
        {
            std::cout << "⚠️ No valid shape detected!" << std::endl;
            return;
        }

        // Step 2: Get the detected TopoDS_Shape
        TopoDS_Shape subShape = context->DetectedShape();
        if (subShape.IsNull())
        {
            Handle(SelectMgr_EntityOwner) owner = context->DetectedOwner();
            if (!owner.IsNull() && owner->HasSelectable())
            {
                subShape = Handle(AIS_Shape)::DownCast(owner->Selectable())->Shape();
            }
        }

        // Step 3: Ensure we have a face
        if (subShape.IsNull() || subShape.ShapeType() != TopAbs_FACE)
        {
            std::cout << "⚠️ No face detected (maybe edge or vertex selected)!" << std::endl;
            return;
        }

        TopoDS_Face clickedFace = TopoDS::Face(subShape);

        // Step 4: Get plane from face
        Handle(Geom_Surface) surf = BRep_Tool::Surface(clickedFace);
        Handle(Geom_Plane) plane = Handle(Geom_Plane)::DownCast(surf);
        if (plane.IsNull())
        {
            std::cout << "⚠️ Selected face is not planar!" << std::endl;
            return;
        }

        // Step 5: Store plane info and starting point
        native->planeOrigin = plane->Location();
        native->planeNormal = plane->Axis().Direction();

        native->dragStartPoint = MouseHelper::Get3DPntOnPlane(
            view, native->planeOrigin, native->planeNormal, x, y
        );

        native->dragStartX = x;
        native->dragStartY = y;
        native->isDragging = true;

        view->Redraw();
        return;
    }

    HandleMouseDownAction(context, view, x, y, multipleselect);
}
void MouseHandler::OnMouseMove(IntPtr viewerHandlePtr, int x, int y, int h)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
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
            DrawLineOverlay(native, h);
        }
        else if (native->isCircleMode)
        {
            DrawCircleOverlay(native, h);
        }
        else if (native->isCircleMode)
        {
            // Step 1: Detect the face under the current mouse position
            Handle(AIS_InteractiveObject) detectedObj;
            if (context->MoveTo(x, y, view, Standard_True) && context->HasDetected())
            {
                detectedObj = context->DetectedInteractive();
            }

            if (!detectedObj.IsNull())
            {
                // Step 2: Downcast to AIS_Shape
                Handle(AIS_Shape) detectedShapeHandle = Handle(AIS_Shape)::DownCast(detectedObj);
                if (!detectedShapeHandle.IsNull())
                {
                    TopoDS_Shape topoShape = detectedShapeHandle->Shape();
                    if (topoShape.ShapeType() == TopAbs_FACE)
                    {
                        TopoDS_Face face = TopoDS::Face(topoShape);

                        // Step 3: Get plane from the face
                        Handle(Geom_Surface) surf = BRep_Tool::Surface(face);
                        Handle(Geom_Plane) plane = Handle(Geom_Plane)::DownCast(surf);
                        if (!plane.IsNull())
                        {
                            gp_Pnt planeOrigin = plane->Location();
                            gp_Dir planeNormal = plane->Axis().Direction();

                            // Step 4: Compute 3D point on that plane under mouse
                            gp_Pnt cursor3D = MouseHelper::Get3DPntOnPlane(view, planeOrigin, planeNormal, x, y);

                            // Step 5: Compute radius from drag start point
                            gp_Vec radiusVec(native->dragStartPoint, cursor3D);
                            double radius = radiusVec.Magnitude();

                            // Step 6: Update or create overlay circle
                            if (native->circleOverlay.IsNull())
                                native->circleOverlay = new AIS_OverlayCircle();

                            native->circleOverlay->SetCircle(
                                native->dragStartPoint,  // center = drag start
                                radius
                            );

                            context->Display(native->circleOverlay, Standard_True);
                            view->Redraw();
                        }
                    }
                }
            }
        }


        else if (native->isTrimMode)
        {
            // TODO: Implement trim mode if needed
        }
        else if (native->isBooleanUnionMode || native->isBooleanCutMode || native->isBooleanIntersectMode)
        {
            HighlightHoveredShape(native, x, y, context, view);
        }
        else if (native->isEllipseMode)  // If the user is in ellipse mode
        {
            DrawEllipseOverlay(native, h);
        }
        else
        {
            DrawSelectionRectangle(native);
            view->Redraw();
        }
    }
    else if (native->isDrawDimensionMode && native->isPlacingDimension)
    {
        gp_Pnt cursorPnt = Get3DPntFromScreen(view, x, y);

        DrawDimensionOverlay(
            native,
            view,
            native->dimPoint1,
            native->dimPoint2,
            cursorPnt, // cursor determines offset of temporary line & label
            false
        );
        
    }
    else if (native->isMoveMode)
    {
        HandleMove(native, x, y, context, view);
    }
    else if (native->isRotateMode && native->isRotating)
    {
        HandleRotate(native, x, y, context, view);
    }
    else if (native->isExtrudingActive)
    {
        HandleExtrude(native, context, view, y);
    }
    else if (native->isZoomWindowMode && native->isDragging)
    {
        native->dragEndX = x;
        native->dragEndY = y;
        DrawSelectionRectangle(native);
        view->Redraw();
    }
    else
    {
        UpdateHoverDetection(native, x, y, context, view);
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

    if (native->isLineMode) {
        HandleLineMode(native,context, view, viewerHandlePtr, h, w, x, y);
        view->Redraw();
        return;
    }
    /*else if (native->isCircleMode) {
        HandleCircleMode(native, context, view, viewerHandlePtr, h, w, x, y);
        view->Redraw();
        return;
    }*/
    else if (native->isCircleMode)
    {
        native->dragEndX = x;
        native->dragEndY = y;

        // Get final point on the same plane we stored in MouseDown
        gp_Pnt endPnt = MouseHelper::Get3DPntOnPlane(
            view,
            native->planeOrigin,
            native->planeNormal,
            x, y
        );

        // Compute radius
        double radius = native->dragStartPoint.Distance(endPnt);

        // Build final circle on the correct plane
        gp_Ax2 circleAxis(native->dragStartPoint, native->planeNormal);
        gp_Circ circle(circleAxis, radius);

        // Create real CAD edge & display
        TopoDS_Edge circleEdge = ShapeDrawer::CreateCircleSafe(circle);
        Handle(AIS_Shape) aisCircle = new AIS_Shape(circleEdge);

        native->context->Display(aisCircle, Standard_True);

        // Remove overlay
        if (!native->circleOverlay.IsNull())
            native->context->Remove(native->circleOverlay, Standard_True);

        native->isDragging = false;
        view->Redraw();
        return;
    }

    else if (native->isEllipseMode) {
        HandleEllipseMode(native, context, view, viewerHandlePtr, h, w);
        view->Redraw();
        return;
    }
    else if (native->isRectangleMode) {
        HandleRectangleMode(native, context, view, viewerHandlePtr, h, w);
        view->Redraw();
        return;
    }
    else if (native->isTrimMode) {
        HandleTrimMode(native, context);
        view->Redraw();
        return;
    }
    else if (native->isRadiusMode) {
        HandleRadiusMode(native, context);
    }
    else if (native->isExtrudingActive) {
        HandleExtrudingMode(native, context, view);
    }
    else if (native->isBooleanUnionMode || native->isBooleanCutMode || native->isBooleanIntersectMode) {
        HandleBooleanMode(native, context, view, x, y);
        view->Redraw();
        return;
    }
    else if (native->isMoveMode && native->isMoving) {
        native->isMoving = false;
        native->movingObject.Nullify();
    }
    else if (native->isRotateMode && native->isRotating) {
        native->isRotating = false;
        native->rotatingObject.Nullify();
    }
    else if (native->isZoomWindowMode && native->isDragging)
    {
        HandleZoomWindow(native, view);
        return;
    }
    else if (native->isDragging && native->dragEndX != 0) {
        Boolean handle = PerformRectangleSelection(native, context, view, h, w, y);
    }
    else {
        HandleObjectDetection(context, view, x, y);
    }
    ApplyLocalTransformationToShape(native, context);
    ResetDragState(native);
    ClearRubberBand(native);

    view->Redraw();
}
void MouseHandler::OnKeyDown(IntPtr viewerHandlePtr, char key)
{
}
void MouseHandler::OnKeyUp(IntPtr viewerHandlePtr, char key)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;
    HandleKeyMode(native, key);
}
void MouseHandler::HandleMouseDownAction(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y, bool multipleselect)
{
    switch (MouseHandler::GetCurrentMode())
    {
    case MouseMode::MateAlignment:
        HandleMateModeMouseDown(native,context, view, x, y);
        break;
    case MouseMode::Move:
        HandleMoveModeMouseDown(native,context, view, x, y);
        break;
    case MouseMode::Rotate:
        HandleRotateModeMouseDown(native,context, view, x, y);
        break;
    case MouseMode::Default:
    default:
        HandleDefaultMouseDown(native,context, view, x, y, multipleselect, lastHilightedObjects);
        break;
    }
}
void MouseHandler::ShowAxisTriad(IntPtr viewerHandlePtr)
{
    if (viewerHandlePtr == IntPtr::Zero) return;
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;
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
    if (!native) return;
    if (!native || native->context.IsNull() || native->view.IsNull()) return;

    if (!native->axisX.IsNull()) native->context->Erase(native->axisX, Standard_False);
    if (!native->axisY.IsNull()) native->context->Erase(native->axisY, Standard_False);
    if (!native->axisZ.IsNull()) native->context->Erase(native->axisZ, Standard_True);

    native->context->UpdateCurrentViewer(); native->view->Redraw();
}
void MouseHandler::HandleRevolveMode(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view)
{
    native->isRevolveMode = false;

    if (!native->revolvePreviewShape.IsNull())
        context->Remove(native->revolvePreviewShape, Standard_False);

    double angleDeg = native->currentRevolveAngle;  // User-defined revolve angle
    ShapeRevolver revolver(native);
    revolver.RevolveWireAndDisplayFinal(context, angleDeg);

    view->Redraw();
}
TopoDS_Shape MouseHandler::PickShapeAtCursor(const Handle(AIS_InteractiveContext)& context,const Handle(V3d_View)& view,int x, int y)
{
    if (context.IsNull())
        return TopoDS_Shape();

    // Step 1: Check if user has already selected shapes in the context
    if (context->HasSelectedShape())
    {
        // Return the first selected shape
        return context->SelectedShape();
    }

    // Step 2: Nothing is selected
    return TopoDS_Shape();
}
TopoDS_Edge MouseHandler::PickEdgeAtCursor(const Handle(AIS_InteractiveContext)& context,const Handle(V3d_View)& view,int x, int y)
{
    TopoDS_Shape shape = PickShapeAtCursor(context, view, x, y);
    if (shape.IsNull()) return TopoDS_Edge();

    for (TopExp_Explorer exp(shape, TopAbs_EDGE); exp.More(); exp.Next())
    {
        TopoDS_Edge edge = TopoDS::Edge(exp.Current());
        if (!edge.IsNull()) return edge;
    }

    return TopoDS_Edge();
}
TopoDS_Wire MouseHandler::PickWireAtCursor(const Handle(AIS_InteractiveContext)& context,const Handle(V3d_View)& view,int x, int y)
{
    TopoDS_Shape shape = PickShapeAtCursor(context, view, x, y);
    if (shape.IsNull()) return TopoDS_Wire();

    if (shape.ShapeType() == TopAbs_WIRE) return TopoDS::Wire(shape);

    if (shape.ShapeType() == TopAbs_FACE)
    {
        TopoDS_Face face = TopoDS::Face(shape);
        TopExp_Explorer exp(face, TopAbs_WIRE);
        if (exp.More()) return TopoDS::Wire(exp.Current());
    }

    BRepBuilderAPI_MakeWire mkWire;
    for (TopExp_Explorer exp(shape, TopAbs_EDGE); exp.More(); exp.Next())
        mkWire.Add(TopoDS::Edge(exp.Current()));

    if (mkWire.IsDone()) return mkWire.Wire();

    return TopoDS_Wire();
}

```

---


Perfect! Let’s turn everything we discussed today into a **step-by-step professional tutorial** on how to set up a plane, draw a circle, and extrude it from a selected plane in Open CASCADE. I’ll organize it in a structured way with detailed explanations and working code.

---

# **Tutorial: Drawing and Extruding Circles on Arbitrary Planes in Open CASCADE**

## **Overview**

In this tutorial, we will:

1. Set up a 3D viewer with `NativeViewerHandle` for managing mouse interaction.
2. Select a plane on an existing shape.
3. Draw a circle overlay dynamically as the mouse moves.
4. Finalize the circle on the plane.
5. Extrude the circle into a 3D solid.

We will handle **arbitrary planes** (any orientation) and **world-aligned planes** (XY, XZ, YZ) seamlessly.

---

## **Step 1: NativeViewerHandle Setup**

This class stores all the necessary information for plane selection, dragging, and extrusion.

```cpp
#include <gp_Pnt.hxx>
#include <gp_Dir.hxx>

class NativeViewerHandle
{
public:
    // Plane and dragging information
    gp_Pnt dragStartPoint;   // First click in 3D
    gp_Pnt planeOrigin;      // Origin of selected face plane
    gp_Dir planeNormal;      // Normal of selected face plane

    int dragStartX, dragStartY;
    int dragEndX, dragEndY;
    bool isDragging = false;

    bool isCircleMode = false;
    bool isPlaneMode = false;

    Handle(AIS_InteractiveContext) context;

    // Overlay circle preview
    Handle<AIS_OverlayCircle> circleOverlay;

    // Extrusion
    Handle(AIS_Shape) extrudePreviewShape;
    TopoDS_Wire activeWire;
    double currentExtrudeHeight;
};
```

### **3D Mouse Projection Function**

We need a utility to map **screen coordinates to a 3D point on the plane**:

```cpp
gp_Pnt Get3DPntOnPlane(
    const Handle(V3d_View)& view,
    const gp_Pnt& planeOrigin,
    const gp_Dir& planeNormal,
    int xPixel, int yPixel)
{
    Standard_Real xEye, yEye, zEye;
    Standard_Real xDir, yDir, zDir;

    view->Convert(xPixel, yPixel, xEye, yEye, zEye); // Mouse → 3D eye
    view->Proj(xDir, yDir, zDir);                    // Direction of view

    gp_Pnt eye(xEye, yEye, zEye);
    gp_Vec rayDir(xDir, yDir, zDir);

    gp_Vec n(planeNormal.X(), planeNormal.Y(), planeNormal.Z());
    gp_Vec eyeToPlane(planeOrigin, eye);

    double denom = n.Dot(rayDir);
    if (fabs(denom) < Precision::Confusion()) 
        return gp_Pnt(); // Parallel, return default

    double t = -n.Dot(eyeToPlane) / denom;
    return eye.Translated(rayDir * t);
}
```

---

## **Step 2: Mouse Handling for Circle Drawing**

### **2.1 OnMouseDown**

* Detect face under cursor.
* Ensure the face is planar.
* Store **plane origin**, **plane normal**, and starting 3D point.

```cpp
if (native->isCircleMode)
{
    context->Deactivate();
    context->Activate(TopAbs_FACE);
    context->MoveTo(x, y, view, Standard_True);

    if (!context->HasDetected()) return;

    TopoDS_Face face = TopoDS::Face(context->DetectedShape());
    Handle(Geom_Surface) surf = BRep_Tool::Surface(face);
    Handle(Geom_Plane) plane = Handle(Geom_Plane)::DownCast(surf);
    if (plane.IsNull()) return;

    native->planeOrigin = plane->Location();
    native->planeNormal = plane->Axis().Direction();
    native->dragStartPoint = Get3DPntOnPlane(view, native->planeOrigin, native->planeNormal, x, y);

    native->dragStartX = x;
    native->dragStartY = y;
    native->isDragging = true;

    view->Redraw();
}
```

---

### **2.2 OnMouseMove: Draw Circle Overlay**

* Calculate the current 3D point on the plane under the mouse.
* Compute the radius from the start point.
* Display the overlay circle **in 3D for plane mode**, **in 2D for screen mode**.

```cpp
void DrawCircleOverlay(NativeViewerHandle* native, Handle(V3d_View) view, int height, int mouseX, int mouseY)
{
    if (native->circleOverlay.IsNull())
        native->circleOverlay = new AIS_OverlayCircle();

    if (native->isPlaneMode) {
        // 3D overlay: remove 2D transform
        native->circleOverlay->SetTransformPersistence(nullptr);

        gp_Pnt cursor3D = Get3DPntOnPlane(view, native->planeOrigin, native->planeNormal, mouseX, mouseY);
        double radius = native->dragStartPoint.Distance(cursor3D);

        gp_Ax2 circleAxis(native->dragStartPoint, native->planeNormal);
        native->circleOverlay->SetCircle(circleAxis, radius);
    }
    else {
        // 2D overlay for screen-aligned
        if (!native->circleOverlay->TransformPersistence()) {
            Handle(Graphic3d_TransformPers) trpers = new Graphic3d_TransformPers(Graphic3d_TMF_2d);
            native->circleOverlay->SetTransformPersistence(trpers);
        }

        double dx = native->dragEndX - native->dragStartX;
        double dy = native->dragEndY - native->dragStartY;
        double radius = std::sqrt(dx*dx + dy*dy);

        int centerYFlipped = height - native->dragStartY;
        native->circleOverlay->SetCircle(gp_Pnt(native->dragStartX, centerYFlipped, 0.0), radius);
    }

    native->context->Display(native->circleOverlay, Standard_True);
}
```

---

### **2.3 OnMouseUp: Final Circle**

* Compute final 3D point.
* Create **TopoDS_Edge** from `gp_Circ` on the plane.
* Remove overlay and display final circle.

```cpp
gp_Pnt endPnt = Get3DPntOnPlane(view, native->planeOrigin, native->planeNormal, x, y);
double radius = native->dragStartPoint.Distance(endPnt);

gp_Ax2 circleAxis(native->dragStartPoint, native->planeNormal);
gp_Circ circle(circleAxis, radius);

TopoDS_Edge circleEdge = ShapeDrawer::CreateCircleSafe(circle);
Handle(AIS_Shape) aisCircle = new AIS_Shape(circleEdge);
native->context->Display(aisCircle, Standard_True);

if (!native->circleOverlay.IsNull())
    native->context->Remove(native->circleOverlay, Standard_True);
```

---

## **Step 3: Extrusion**

### **3.1 HandleExtrude: Mouse Drag → Height**

```cpp
void HandleExtrude(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int y)
{
    int dy = y - native->lastMouseY;

    auto isWorldAlignedPlane = [](const gp_Dir& n){
        double dx = Abs(n.Dot(gp::DX()));
        double dy = Abs(n.Dot(gp::DY()));
        double dz = Abs(n.Dot(gp::DZ()));
        return (dx>0.99 || dy>0.99 || dz>0.99);
    };

    if (isWorldAlignedPlane(native->planeNormal))
        native->currentExtrudeHeight = -dy * 1.0;
    else
        native->currentExtrudeHeight = dy * 1.0;

    if (native->currentExtrudeHeight == 0) { view->Redraw(); return; }

    if (!native->extrudePreviewShape.IsNull())
        context->Remove(native->extrudePreviewShape, Standard_False);

    ShapeExtruder extruder(native);
    extruder.ExtrudeWireAndDisplayPreview(context);
    view->Redraw();
}
```

---

### **3.2 ShapeExtruder: Preview & Final Extrude**

```cpp
bool ShapeExtruder::ExtrudeWireAndDisplayPreview(const Handle(AIS_InteractiveContext)& context)
{
    BRepBuilderAPI_MakeFace makeFace(native->activeWire);
    if (!makeFace.IsDone()) return false;

    TopoDS_Face face = makeFace.Face();
    Handle(Geom_Surface) surf = BRep_Tool::Surface(face);
    Handle(Geom_Plane) plane = Handle(Geom_Plane)::DownCast(surf);
    if (plane.IsNull()) return false;

    gp_Pln pln = plane->Pln();
    gp_Vec extrudeDir(pln.Axis().Direction());
    extrudeDir *= native->currentExtrudeHeight;

    TopoDS_Shape previewSolid = BRepPrimAPI_MakePrism(face, extrudeDir);
    if (previewSolid.IsNull()) return false;

    if (!native->extrudePreviewShape.IsNull())
        context->Remove(native->extrudePreviewShape, Standard_False);

    native->extrudePreviewShape = new AIS_Shape(previewSolid);
    native->extrudePreviewShape->SetColor(Quantity_NOC_PINK);
    native->extrudePreviewShape->SetDisplayMode(AIS_Shaded);
    context->Display(native->extrudePreviewShape, Standard_False);

    return true;
}

bool ShapeExtruder::ExtrudeWireAndDisplayFinal(const Handle(AIS_InteractiveContext)& context, int finalHeight)
{
    BRepBuilderAPI_MakeFace makeFace(native->activeWire);
    if (!makeFace.IsDone()) return false;

    TopoDS_Face face = makeFace.Face();
    Handle(Geom_Surface) surf = BRep_Tool::Surface(face);
    Handle(Geom_Plane) plane = Handle(Geom_Plane)::DownCast(surf);
    if (plane.IsNull()) return false;

    gp_Pln pln = plane->Pln();
    gp_Vec extrudeDir(pln.Axis().Direction());
    extrudeDir *= native->currentExtrudeHeight;

    TopoDS_Shape solid = BRepPrimAPI_MakePrism(face, extrudeDir);
    if (solid.IsNull()) return false;

    Handle(AIS_Shape) aisSolid = new AIS_Shape(solid);
    aisSolid->SetColor(Quantity_NOC_ORANGE);
    aisSolid->SetDisplayMode(AIS_Shaded);
    context->Display(aisSolid, Standard_True);

    native->extrudePreviewShape.Nullify();
    native->activeWire.Nullify();

    return true;
}
```

---

## **Step 4: Key Points / Tips**

1. Use `Get3DPntOnPlane()` to map **2D mouse → 3D plane**.
2. For **overlay**, distinguish between:

   * `isPlaneMode = true` → 3D world circle with `gp_Ax2`.
   * `isPlaneMode = false` → 2D screen overlay.
3. Extrusion must follow the plane normal to **keep proper direction**.
4. Mouse movement determines height; invert for world-aligned planes for natural dragging.
5. Always remove the previous preview shape to avoid clutter.

---

✅ With this setup, you can:

* Click any planar face.
* Drag to preview a circle on that plane.
* Extrude the circle dynamically with live feedback.
* Support arbitrary planes and world-aligned planes.

---

# 🍄CODE
```cpp
void DrawCircleOverlay(NativeViewerHandle* native, Handle(V3d_View) view, int height, int mouseX, int mouseY)
{
    if (native->circleOverlay.IsNull())
        native->circleOverlay = new AIS_OverlayCircle();

    if (native->isPlaneMode) {
        // Use 3D world coordinates (remove 2D OSD transform)
        native->circleOverlay->SetTransformPersistence(nullptr);

        // Step 1: Get 3D point on the plane under current mouse
        gp_Pnt cursor3D = MouseHelper::Get3DPntOnPlane(
            view,
            native->planeOrigin,
            native->planeNormal,
            mouseX,
            mouseY
        );

        // Step 2: Compute radius from drag start point
        gp_Vec radiusVec(native->dragStartPoint, cursor3D);
        double radius = radiusVec.Magnitude();

        // Step 3: Set the circle overlay on the correct plane
        gp_Ax2 circleAxis(native->dragStartPoint, native->planeNormal); // center + normal
        native->circleOverlay->SetCircle(circleAxis, radius);
    }
    else {
        // 2D overlay for screen-aligned plane
        if (!native->circleOverlay->TransformPersistence())
        {
            Handle(Graphic3d_TransformPers) trpers = new Graphic3d_TransformPers(Graphic3d_TMF_2d);
            native->circleOverlay->SetTransformPersistence(trpers);
        }
        double dx = native->dragEndX - native->dragStartX;
        double dy = native->dragEndY - native->dragStartY;
        double radius = std::sqrt(dx * dx + dy * dy);

        int centerYFlipped = height - native->dragStartY;

        native->circleOverlay->SetCircle(
            gp_Pnt(native->dragStartX, centerYFlipped, 0.0),
            radius);
    }
    

    // Step 4: Display overlay
    native->context->Display(native->circleOverlay, Standard_True);
}
```

AIS_OverlayCircle.h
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
        : myRadius(0.0), myIsPlane(false)
    {
        this->SetZLayer(Graphic3d_ZLayerId_TopOSD);
        Handle(Graphic3d_TransformPers) trpers = new Graphic3d_TransformPers(Graphic3d_TMF_2d);
        this->SetTransformPersistence(trpers);
    }

    // For arbitrary plane
    void SetCircle(const gp_Ax2& axis, double radius)
    {
        myAxis = axis;
        myRadius = radius;
        myIsPlane = true;
        this->Redisplay(Standard_True);
    }

    // For XY/screen plane
    void SetCircle(const gp_Pnt& center, double radius)
    {
        myCenter = center;
        myRadius = radius;
        myIsPlane = false;
        this->Redisplay(Standard_True);
    }

    virtual void Compute(const Handle(PrsMgr_PresentationManager3d)& thePM,
        const Handle(Prs3d_Presentation)& thePresentation,
        const Standard_Integer theMode) override
    {
        Handle(Graphic3d_Group) aGroup = Prs3d_Root::CurrentGroup(thePresentation);

        const int numSegments = 64;
        Handle(Graphic3d_ArrayOfSegments) segs = new Graphic3d_ArrayOfSegments(2 * numSegments);

        if (myIsPlane)
        {
            gp_Pnt center = myAxis.Location();
            gp_Dir normal = myAxis.Direction();
            gp_Dir xDir = myAxis.XDirection();
            gp_Dir yDir = normal.Crossed(xDir);

            for (int i = 0; i < numSegments; ++i)
            {
                double ang1 = 2.0 * M_PI * i / numSegments;
                double ang2 = 2.0 * M_PI * (i + 1) / numSegments;

                gp_Pnt p1 = center.Translated(xDir.XYZ() * myRadius * cos(ang1) + yDir.XYZ() * myRadius * sin(ang1));
                gp_Pnt p2 = center.Translated(xDir.XYZ() * myRadius * cos(ang2) + yDir.XYZ() * myRadius * sin(ang2));

                segs->AddVertex(Standard_ShortReal(p1.X()), Standard_ShortReal(p1.Y()), Standard_ShortReal(p1.Z()));
                segs->AddVertex(Standard_ShortReal(p2.X()), Standard_ShortReal(p2.Y()), Standard_ShortReal(p2.Z()));
            }
        }
        else
        {
            gp_Pnt center = myCenter;
            for (int i = 0; i < numSegments; ++i)
            {
                double ang1 = 2.0 * M_PI * i / numSegments;
                double ang2 = 2.0 * M_PI * (i + 1) / numSegments;

                gp_Pnt p1(center.X() + myRadius * cos(ang1),
                    center.Y() + myRadius * sin(ang1),
                    center.Z());
                gp_Pnt p2(center.X() + myRadius * cos(ang2),
                    center.Y() + myRadius * sin(ang2),
                    center.Z());

                segs->AddVertex(Standard_ShortReal(p1.X()), Standard_ShortReal(p1.Y()), Standard_ShortReal(p1.Z()));
                segs->AddVertex(Standard_ShortReal(p2.X()), Standard_ShortReal(p2.Y()), Standard_ShortReal(p2.Z()));
            }
        }

        Quantity_Color colLine(Quantity_NOC_RED);
        Handle(Graphic3d_AspectLine3d) asp = new Graphic3d_AspectLine3d(colLine, Aspect_TOL_SOLID, 1.0f);
        aGroup->SetPrimitivesAspect(asp);
        aGroup->AddPrimitiveArray(segs);
    }

    virtual void ComputeSelection(const Handle(SelectMgr_Selection)& theSelection,
        const Standard_Integer theMode) override
    {
        gp_Circ circ = myIsPlane ? gp_Circ(myAxis, myRadius)
            : gp_Circ(gp_Ax2(myCenter, gp_Dir(0, 0, 1)), myRadius);

        Handle(SelectMgr_EntityOwner) owner = new SelectMgr_EntityOwner(this);
        Handle(Select3D_SensitiveCircle) sc = new Select3D_SensitiveCircle(owner, circ, Standard_False);
        theSelection->Add(sc);
    }

private:
    gp_Ax2 myAxis;
    gp_Pnt myCenter;
    double myRadius;
    bool myIsPlane;  // true if using gp_Ax2, false if screen plane
};


```