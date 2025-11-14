This tutorial teaches you how to **draw ellipses in 3D** using Open CASCADE, including:

* Screen-aligned ellipses (XY plane)
* Plane-aligned ellipses
* Rotated-plane ellipses
* Overlay preview (interactive dragging)
* Limitations of `gp_Elips`

We’ll use **`AIS_OverlayEllipse`** for the preview and a **polygonal TopoDS_Wire** for the final shape.

---

## Step 1️⃣: Setting up the Overlay Class

We need an **overlay ellipse** for interactive drawing. This allows users to see a live preview while dragging the mouse.

**File: `AIS_OverlayEllipse.h`**

```cpp
#pragma once
#include <AIS_InteractiveObject.hxx>
#include <Prs3d_Presentation.hxx>
#include <PrsMgr_PresentationManager3d.hxx>
#include <Graphic3d_ArrayOfSegments.hxx>
#include <Graphic3d_Group.hxx>
#include <Graphic3d_AspectLine3d.hxx>
#include <Quantity_Color.hxx>
#include <Graphic3d_ZLayerId.hxx>
#include <Prs3d_Root.hxx>
#include <SelectMgr_Selection.hxx>
#include <gp_Pnt.hxx>
#include <gp_Dir.hxx>
#include <gp_Vec.hxx>
#include <cmath>

class AIS_OverlayEllipse : public AIS_InteractiveObject
{
public:
    AIS_OverlayEllipse()
        : myCenter(0,0,0), myRadiusX(0), myRadiusY(0), isPlaneMode(false)
    {
        // 🔹 Always visible overlay
        this->SetZLayer(Graphic3d_ZLayerId_TopOSD);
        Handle(Graphic3d_TransformPers) trpers = new Graphic3d_TransformPers(Graphic3d_TMF_2d);
        this->SetTransformPersistence(trpers);
    }

    // 2D overlay (screen plane)
    void SetEllipse(const gp_Pnt& center, double radiusX, double radiusY)
    {
        myCenter = center;
        myRadiusX = radiusX;
        myRadiusY = radiusY;
        isPlaneMode = false;
        this->Redisplay(Standard_True);
    }

    // 3D plane overlay (like circle-plane)
    void SetEllipseOnPlane(const gp_Pnt& center, const gp_Dir& uDir, const gp_Dir& vDir,
                           double radiusX, double radiusY)
    {
        myCenter = center;
        myU = uDir;
        myV = vDir;
        myRadiusX = radiusX;
        myRadiusY = radiusY;
        isPlaneMode = true;

        // Disable screen-space transform for 3D plane
        this->SetTransformPersistence(nullptr);
        this->Redisplay(Standard_True);
    }

protected:
    void Compute(const Handle(PrsMgr_PresentationManager3d)&,
                 const Handle(Prs3d_Presentation)& thePresentation,
                 const Standard_Integer) override
    {
        Handle(Graphic3d_Group) aGroup = Prs3d_Root::CurrentGroup(thePresentation);
        const int numSegments = 64;
        Handle(Graphic3d_ArrayOfSegments) segs = new Graphic3d_ArrayOfSegments(2*numSegments);

        for(int i=0;i<numSegments;++i)
        {
            double ang1 = (2.0*M_PI*i)/numSegments;
            double ang2 = (2.0*M_PI*(i+1))/numSegments;

            gp_Pnt p1,p2;
            if(isPlaneMode)
            {
                // 🔹 3D plane: use u,v vectors
                gp_Vec v1 = gp_Vec(myU)*(myRadiusX*cos(ang1)) + gp_Vec(myV)*(myRadiusY*sin(ang1));
                gp_Vec v2 = gp_Vec(myU)*(myRadiusX*cos(ang2)) + gp_Vec(myV)*(myRadiusY*sin(ang2));
                p1 = myCenter.Translated(v1);
                p2 = myCenter.Translated(v2);
            }
            else
            {
                // 🔹 XY plane
                p1 = gp_Pnt(myCenter.X()+myRadiusX*cos(ang1),
                            myCenter.Y()+myRadiusY*sin(ang1),
                            myCenter.Z());
                p2 = gp_Pnt(myCenter.X()+myRadiusX*cos(ang2),
                            myCenter.Y()+myRadiusY*sin(ang2),
                            myCenter.Z());
            }
            segs->AddVertex(Standard_ShortReal(p1.X()), Standard_ShortReal(p1.Y()), Standard_ShortReal(p1.Z()));
            segs->AddVertex(Standard_ShortReal(p2.X()), Standard_ShortReal(p2.Y()), Standard_ShortReal(p2.Z()));
        }

        Quantity_Color colLine(Quantity_NOC_GREEN);
        Handle(Graphic3d_AspectLine3d) asp = new Graphic3d_AspectLine3d(colLine, Aspect_TOL_SOLID, 1.0f);
        aGroup->SetPrimitivesAspect(asp);
        aGroup->AddPrimitiveArray(segs);
    }

    void ComputeSelection(const Handle(SelectMgr_Selection)&,
                          const Standard_Integer) override
    {
        // No selection for overlays
    }

private:
    gp_Pnt myCenter;
    gp_Dir myU,myV;
    double myRadiusX,myRadiusY;
    bool isPlaneMode;
};
```

> 🔹 **Key Point:** The overlay can draw either **screen-space ellipses** (XY plane) or **3D ellipses on any plane** using `u` and `v` directions.

---

## Step 2️⃣: Mouse Handling Setup

### OnMouseDown

```cpp
void MHandler::OnMouseDown(IntPtr viewerHandlePtr,int x,int y,bool multipleselect)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    if(native->isEllipseMode)
    {
        context->Deactivate();
        context->Activate(TopAbs_FACE);
        context->MoveTo(x,y,view,Standard_True);

        if(!context->HasDetected())
            native->isPlaneMode = false;
        else
        {
            native->isPlaneMode = true;
            Handle(AIS_Shape) detected = Handle(AIS_Shape)::DownCast(context->DetectedInteractive());
            TopoDS_Face clickedFace = TopoDS::Face(context->DetectedShape());
            Handle(Geom_Plane) plane = Handle(Geom_Plane)::DownCast(BRep_Tool::Surface(clickedFace));

            native->planeOrigin = plane->Location();
            native->planeNormal = plane->Axis().Direction();
            native->dragStartPoint = MHelper::Get3DPntOnPlane(view, native->planeOrigin, native->planeNormal, x, y);
        }

        native->dragStartX = x;
        native->dragStartY = y;
        native->isDragging = true;
        view->Redraw();
        return;
    }
}
```

---

### OnMouseMove

```cpp
else if(native->isEllipseMode)
{
    DrawEllipseOverlay(native, view, h, x, y);
    view->Redraw();
}
```

---

### DrawEllipseOverlay

```cpp
void DrawEllipseOverlay(NativeViewerHandle* native, Handle(V3d_View) view, int height, int mouseX, int mouseY)
{
    if(native->ellipseOverlay.IsNull())
        native->ellipseOverlay = new AIS_OverlayEllipse();

    if(native->isPlaneMode)
    {
        gp_Pnt cursor3D = MHelper::Get3DPntOnPlane(view, native->planeOrigin, native->planeNormal, mouseX, mouseY);
        gp_Pnt startPnt = native->dragStartPoint;

        gp_Ax2 planeAxis(native->planeOrigin,native->planeNormal);
        gp_Dir uDir = planeAxis.XDirection();
        gp_Dir vDir = planeAxis.YDirection();

        gp_Vec dragVec(startPnt, cursor3D);
        double u = dragVec.Dot(gp_Vec(uDir));
        double v = dragVec.Dot(gp_Vec(vDir));

        double radiusX = std::abs(u)*0.5;
        double radiusY = std::abs(v)*0.5;

        gp_Pnt center = startPnt.Translated(gp_Vec(uDir)*(u*0.5)+gp_Vec(vDir)*(v*0.5));
        native->ellipseOverlay->SetEllipseOnPlane(center,uDir,vDir,radiusX,radiusY);
    }
    else
    {
        double dx = mouseX-native->dragStartX;
        double dy = mouseY-native->dragStartY;
        native->ellipseOverlay->SetEllipse(gp_Pnt(native->dragStartX+dx*0.5,height-(native->dragStartY+dy*0.5),0), std::abs(dx)*0.5, std::abs(dy)*0.5);
    }

    native->context->Display(native->ellipseOverlay,Standard_True);
}
```

---

### OnMouseUp

```cpp
else if(native->isEllipseMode)
{
    HandleEllipseMode(native,context,view,viewerHandlePtr,h,w,x,y);
    view->Redraw();
}
void HandleEllipseMode(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w, int x, int y)
{
    Handle(AIS_Shape) aisEllipse = DrawEllipse(native, view, viewerHandlePtr, h, w, x, y);
    context->Display(aisEllipse, Standard_True);
    native->persistedEllipses.push_back(aisEllipse);
    ClearCreateEntity(native);
}
```

---

## Step 3️⃣: Drawing the Final Ellipse

```cpp
TopoDS_Wire EllipseDrawer::DrawEllipse(NativeViewerHandle* native,
                                       Handle(V3d_View) view,
                                       IntPtr viewerHandlePtr,
                                       double dragStartX, double dragStartY,
                                       double dragEndX, double dragEndY,
                                       int h, int w, int x, int y)
{
    gp_Pnt center;
    double radiusX=0, radiusY=0;
    gp_Dir normalDir = gp::DZ();
    gp_Dir uDir = gp::DX();

    if(native->isPlaneMode)
    {
        gp_Pnt startPnt = native->dragStartPoint;
        gp_Pnt endPnt = Get3DPntOnPlane(view, native->planeOrigin, native->planeNormal, x, y);
        gp_Dir planeNormal = native->planeNormal;
        gp_Ax2 planeAxis(native->planeOrigin, planeNormal);

        gp_Dir xDir = planeAxis.XDirection();
        gp_Dir yDir = planeAxis.YDirection();

        gp_Vec dragVec(startPnt,endPnt);
        double u = dragVec.Dot(gp_Vec(xDir));
        double v = dragVec.Dot(gp_Vec(yDir));

        radiusX = std::abs(u)*0.5;
        radiusY = std::abs(v)*0.5;
        center = startPnt.Translated(gp_Vec(xDir)*(u*0.5)+gp_Vec(yDir)*(v*0.5));
        normalDir = planeNormal;
        uDir = xDir;
    }
    else
    {
        gp_Pnt pStart = ShapeDrawer::ScreenToWorld(view, dragStartX, dragStartY);
        gp_Pnt pEnd = ShapeDrawer::ScreenToWorld(view, dragEndX, dragEndY);
        center = gp_Pnt((pStart.X()+pEnd.X())*0.5,(pStart.Y()+pEnd.Y())*0.5,(pStart.Z()+pEnd.Z())*0.5);
        radiusX = std::abs(pEnd.X()-pStart.X())*0.5;
        radiusY = std::abs(pEnd.Y()-pStart.Y())*0.5;
        normalDir = gp_Dir(gp_Vec(pStart,pEnd));
    }

    const int numSegments = 72;
    BRepBuilderAPI_MakeWire wireBuilder;
    for(int i=0;i<numSegments;++i)
    {
        double angle1 = 2.0*M_PI*i/numSegments;
        double angle2 = 2.0*M_PI*(i+1)/numSegments;
        gp_Pnt p1,p2;

        if(native->isPlaneMode)
        {
            gp_Vec v1 = gp_Vec(uDir)*(radiusX*cos(angle1)) + gp_Vec(normalDir.Crossed(uDir))*(radiusY*sin(angle1));
            gp_Vec v2 = gp_Vec(uDir)*(radiusX*cos(angle2)) + gp_Vec(normalDir.Crossed(uDir))*(radiusY*sin(angle2));
            p1 = center.Translated(v1);
            p2 = center.Translated(v2);
        }
        else
        {
            p1 = gp_Pnt(center.X()+radiusX*cos(angle1), center.Y()+radiusY*sin(angle1), center.Z());
            p2 = gp_Pnt(center.X()+radiusX*cos(angle2), center.Y()+radiusY*sin(angle2), center.Z());
        }

        TopoDS_Edge edge = BRepBuilderAPI_MakeEdge(p1,p2);
        wireBuilder.Add(edge);
    }

    return wireBuilder.Wire();
}
```

---

## ⚠️ Notes & Limitations

1. **Why not `gp_Elips`?**

   * `gp_Elips` is limited for interactive dragging.
   * Converting rotated-plane ellipses to TopoDS_Wire using `BRepBuilderAPI_MakeEdge` is more flexible.
   * `gp_Elips` only works reliably on XY or canonical planes and can behave incorrectly if rotated.

2. **Plane rotation support**

   * Compute plane axes: `uDir = XDirection()`, `vDir = YDirection()`.
   * Build points with `center + u*cos() + v*sin()` — works on any plane rotation.

3. **Overlay vs Final Shape**

   * Overlay (`AIS_OverlayEllipse`) gives live preview.
   * Final TopoDS_Wire replicates the same plane math for persistent geometry.

4. **Segments**

   * More segments → smoother ellipse.
   * Fewer segments → faster computation.

---

## ✅ Summary

* Screen-space ellipses: XY plane.
* Plane-space ellipses: any plane orientation.
* Overlay and final wire use the **same local plane math**.
* Avoid `gp_Elips` for rotated planes.
* Fully interactive with mouse drag.

---


# CODE
EllipseDrawer.cpp
```cpp
#include "pch.h"
#include "NativeViewerHandle.h"

#include "EllipseDrawer.h"
#include "ShapeDrawer.h"
#include <gp_Ax2.hxx>              // For creating a plane in space (gp_Ax2)
#include <gp_Pnt.hxx>              // For creating points (gp_Pnt)
#include <gp_Trsf.hxx>             // For transformations (gp_Trsf)
#include <Geom_Ellipse.hxx>        // For the ellipse geometry (Geom_Ellipse)
#include <BRepBuilderAPI_MakeEdge.hxx>  // To create edges from geometric objects (BRepBuilderAPI_MakeEdge)
#include <AIS_Shape.hxx>           // For visual representation (AIS_Shape)
#include <Prs3d_Drawer.hxx>        // For drawing attributes (Prs3d_Drawer)
#include <Prs3d_LineAspect.hxx>    // For line attributes (Prs3d_LineAspect)
#include <Aspect_TypeOfLine.hxx>   // For line styles (e.g., solid, dashed)
#include <Quantity_Color.hxx>      // For color handling (Quantity_Color)
#include <AIS_InteractiveContext.hxx>  // For interactive context (AIS_InteractiveContext)
#include <Standard_Integer.hxx>    // For integer types (Standard_Integer)

#include <GC_MakeSegment.hxx>
#include <Geom_TrimmedCurve.hxx> // for trimmed curve
#include <V3d_Viewer.hxx>
#include <V3d_View.hxx>
#include <TopoDS_Shape.hxx>
#include "MHelper.h"
#include <BRepBuilderAPI_MakeWire.hxx>
#include <BRepBuilderAPI_MakeFace.hxx>
using namespace DxfOCC::MHelper;

using namespace DxfOCC;

array<int>^ EllipseDrawer::DrawEllipseBatch(System::IntPtr ctxPtr,array<double>^ x, array<double>^ y, array<double>^ z,array<double>^ semiMajor, array<double>^ semiMinor, array<double>^ rotationAngle,array<System::String^>^ lineTypes,array<int>^ r, array<int>^ g, array<int>^ b,array<double>^ transparency)
{
    if (ctxPtr == System::IntPtr::Zero)
        return gcnew array<int>(0);

    AIS_InteractiveContext* rawCtx = static_cast<AIS_InteractiveContext*>(ctxPtr.ToPointer());
    if (!rawCtx)
        return gcnew array<int>(0);

    Handle(AIS_InteractiveContext) ctx(rawCtx);
    int n = x->Length;
    auto ids = gcnew array<int>(n);

    for (int i = 0; i < n; ++i)
    {
        // Create ellipse geometry
        gp_Ax2 ax2(gp_Pnt(x[i], y[i], z[i]), gp::DZ());  // Plane (position and orientation)
        Handle(Geom_Ellipse) geomEllipse = new Geom_Ellipse(ax2, semiMajor[i], semiMinor[i]);

        // Apply rotation (if necessary)
        if (rotationAngle != nullptr && i < rotationAngle->Length)
        {
            gp_Pnt center(x[i], y[i], z[i]);
            gp_Ax1 rotationAxis(center, gp_Vec(0, 0, 1));  // Rotation axis passing through ellipse center

            gp_Trsf rotation;
            rotation.SetRotation(rotationAxis, rotationAngle[i]);

            geomEllipse->Transform(rotation);
        }

        // Create an edge for the ellipse
        Handle(AIS_Shape) aisEllipse = new AIS_Shape(BRepBuilderAPI_MakeEdge(geomEllipse));

        // Set display mode (Wireframe or Shaded)
        aisEllipse->SetDisplayMode(AIS_WireFrame);

        // Map line type
        Aspect_TypeOfLine occType = Aspect_TOL_SOLID;  // Default
        if (lineTypes != nullptr && i < lineTypes->Length && lineTypes[i] != nullptr)
        {
            System::String^ s = lineTypes[i]->Trim()->ToUpperInvariant();
            if (s->IndexOf("DASH") >= 0) occType = Aspect_TOL_DASH;
            else if (s->IndexOf("DASHED1") >= 0) occType = Aspect_TOL_DASH;
            else if (s->IndexOf("DASHED2") >= 0) occType = Aspect_TOL_DASH;
            else if (s->IndexOf("DOT") >= 0) occType = Aspect_TOL_DOT;
            else if (s->IndexOf("CENTER") >= 0) occType = Aspect_TOL_DOTDASH;
        }

        // Set color (RGB)
        double dr = (r != nullptr && i < r->Length) ? (double)r[i] / 255.0 : 0.5;
        double dg = (g != nullptr && i < g->Length) ? (double)g[i] / 255.0 : 0.5;
        double db = (b != nullptr && i < b->Length) ? (double)b[i] / 255.0 : 0.5;
        Quantity_Color qcol(dr, dg, db, Quantity_TOC_RGB);

        Handle(Prs3d_Drawer) drawer = aisEllipse->Attributes();
        if (drawer.IsNull()) drawer = new Prs3d_Drawer();

        // Apply color and line type to the ellipse
        Handle(Prs3d_LineAspect) lineAsp = new Prs3d_LineAspect(qcol, occType, 1.0);
        drawer->SetWireAspect(lineAsp);
        aisEllipse->SetAttributes(drawer);

        // Display the ellipse
        ctx->Display(aisEllipse, false);
        ctx->SetColor(aisEllipse, qcol, false);

        // Store ID
        ids[i] = (int)aisEllipse.get();
    }

    // Update viewer to reflect changes
    ctx->UpdateCurrentViewer();

    return ids;
}

TopoDS_Wire EllipseDrawer::DrawEllipse(NativeViewerHandle* native,Handle(V3d_View) view,IntPtr viewerHandlePtr,double dragStartX, double dragStartY,double dragEndX, double dragEndY,int h, int w, int x, int y)
{
    // Overlay for preview
    Handle(AIS_OverlayEllipse) persistentEllipse = new AIS_OverlayEllipse();
    ShapeDrawer::SetupOverlay(persistentEllipse, Quantity_NOC_RED, 2.0);

    gp_Pnt center;
    double radiusX = 0.0, radiusY = 0.0;
    gp_Dir normalDir = gp::DZ(); // default normal
    gp_Dir majorDir = gp::DX();  // default X direction
    gp_Dir uDir = gp::DX();
    if (native->isPlaneMode)
    {
        // --- Same coordinate base as RectangleDrawer ---
        gp_Pnt startPnt = native->dragStartPoint;
        gp_Pnt endPnt = Get3DPntOnPlane(view,
            native->planeOrigin,
            native->planeNormal,
            x, y);

        gp_Dir planeNormal = native->planeNormal;
        gp_Ax2 planeAxis(native->planeOrigin, planeNormal);

        // Use local plane coordinate system
        gp_Dir xDir = planeAxis.XDirection();
        gp_Dir yDir = planeAxis.YDirection();

        // Compute drag vector and project to plane axes
        gp_Vec dragVec(startPnt, endPnt);
        double u = dragVec.Dot(gp_Vec(xDir));
        double v = dragVec.Dot(gp_Vec(yDir));

        radiusX = std::abs(u) * 0.5;
        radiusY = std::abs(v) * 0.5;

        // Compute ellipse center same way as rectangle center
        center = startPnt.Translated(gp_Vec(xDir) * (u * 0.5) + gp_Vec(yDir) * (v * 0.5));

        normalDir = planeNormal;
        uDir = xDir;
    }
    else
    {
        // 6️⃣ Screen-space ellipse when not in plane mode
        gp_Pnt pStart = ShapeDrawer::ScreenToWorld(view, dragStartX, dragStartY);
        gp_Pnt pEnd = ShapeDrawer::ScreenToWorld(view, dragEndX, dragEndY);

        center = gp_Pnt(
            (pStart.X() + pEnd.X()) * 0.5,
            (pStart.Y() + pEnd.Y()) * 0.5,
            (pStart.Z() + pEnd.Z()) * 0.5
        );

        radiusX = std::abs(pEnd.X() - pStart.X()) * 0.5;
        radiusY = std::abs(pEnd.Y() - pStart.Y()) * 0.5;

        // 7️⃣ Camera normal
        Standard_Real eyeX, eyeY, eyeZ, atX, atY, atZ;
        view->Eye(eyeX, eyeY, eyeZ);
        view->At(atX, atY, atZ);

        gp_Vec viewVec(gp_Pnt(eyeX, eyeY, eyeZ), gp_Pnt(atX, atY, atZ));
        if (viewVec.Magnitude() < 1e-6)
            viewVec = gp_Vec(0, 0, 1);

        normalDir = gp_Dir(viewVec);
        majorDir = gp::DX();
    }

    // 8️⃣ Ensure positive radii
    if (radiusX <= 1e-6) radiusX = 1e-6;
    if (radiusY <= 1e-6) radiusY = 1e-6;

    // 9️⃣ Build smooth polygonal ellipse wire
    const int numSegments = 72;
    BRepBuilderAPI_MakeWire wireBuilder;

    /*for (int i = 0; i < numSegments; ++i)
    {
        double angle1 = 2.0 * M_PI * i / numSegments;
        double angle2 = 2.0 * M_PI * (i + 1) / numSegments;

        gp_Pnt p1(center.X() + radiusX * std::cos(angle1),
            center.Y() + radiusY * std::sin(angle1),
            center.Z());
        gp_Pnt p2(center.X() + radiusX * std::cos(angle2),
            center.Y() + radiusY * std::sin(angle2),
            center.Z());

        TopoDS_Edge edge = BRepBuilderAPI_MakeEdge(p1, p2);
        wireBuilder.Add(edge);
    }*/
    for (int i = 0; i < numSegments; ++i)
    {
        double angle1 = 2.0 * M_PI * i / numSegments;
        double angle2 = 2.0 * M_PI * (i + 1) / numSegments;

        gp_Pnt p1, p2;

        if (native->isPlaneMode)
        {
            // 🔹 Build ellipse in plane-space (same as overlay)
            gp_Vec v1 = gp_Vec(uDir) * (radiusX * std::cos(angle1)) +
                gp_Vec(normalDir.Crossed(uDir)) * (radiusY * std::sin(angle1));
            gp_Vec v2 = gp_Vec(uDir) * (radiusX * std::cos(angle2)) +
                gp_Vec(normalDir.Crossed(uDir)) * (radiusY * std::sin(angle2));

            p1 = center.Translated(v1);
            p2 = center.Translated(v2);
        }
        else
        {
            // 🔹 Standard XY-plane ellipse
            p1 = gp_Pnt(center.X() + radiusX * std::cos(angle1),
                center.Y() + radiusY * std::sin(angle1),
                center.Z());
            p2 = gp_Pnt(center.X() + radiusX * std::cos(angle2),
                center.Y() + radiusY * std::sin(angle2),
                center.Z());
        }

        TopoDS_Edge edge = BRepBuilderAPI_MakeEdge(p1, p2);
        wireBuilder.Add(edge);
    }


    TopoDS_Wire wire = wireBuilder.Wire();
    return wire;
}




```

## Refactor the following code of MHandler.cpp OnMouseDown
- Before
```cpp
if (native->isCircleMode || native->isRectangleMode || native->isEllipseMode)
{
    // Step 0: Prepare context for face detection
    context->Deactivate();
    context->Activate(TopAbs_FACE);  // Only detect faces

    context->MoveTo(x, y, view, Standard_True);

    if (!context->HasDetected())
    {
        //std::cout << "⚠️ No object detected under cursor!" << std::endl;
        
        native->isPlaneMode = false;
    }
    else {
        native->isPlaneMode = true;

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

        native->dragStartPoint = MHelper::Get3DPntOnPlane(
            view, native->planeOrigin, native->planeNormal, x, y
        );
    }

    native->dragStartX = x;
    native->dragStartY = y;
    native->isDragging = true;

    view->Redraw();
    return;
}
```

---

- After

Here’s a clean refactor:



### Step 1️⃣: High-Level Mouse Down Handler

```cpp
if (native->isCircleMode || native->isRectangleMode || native->isEllipseMode)
{
    HandleShapeSelection(native, context, view, x, y);
    view->Redraw();
    return;
}
```

---

### Step 2️⃣: Method for Handling Shape Selection

```cpp
void HandleShapeSelection(NativeViewerHandle* native,
                          Handle(AIS_InteractiveContext) context,
                          Handle(V3d_View) view,
                          int mouseX, int mouseY)
{
    PrepareFaceDetection(context, view, mouseX, mouseY);

    if (!context->HasDetected())
    {
        native->isPlaneMode = false;
    }
    else
    {
        native->isPlaneMode = true;
        HandleDetectedShape(native, context, view, mouseX, mouseY);
    }

    native->dragStartX = mouseX;
    native->dragStartY = mouseY;
    native->isDragging = true;
}
```

---

### Step 3️⃣: Method for Face Detection Setup

```cpp
void PrepareFaceDetection(Handle(AIS_InteractiveContext) context,
                          Handle(V3d_View) view,
                          int x, int y)
{
    context->Deactivate();
    context->Activate(TopAbs_FACE); // Only detect faces
    context->MoveTo(x, y, view, Standard_True);
}
```

---

### Step 4️⃣: Method for Handling Detected Shape

```cpp
void HandleDetectedShape(NativeViewerHandle* native,
                         Handle(AIS_InteractiveContext) context,
                         Handle(V3d_View) view,
                         int x, int y)
{
    Handle(AIS_Shape) detected = Handle(AIS_Shape)::DownCast(context->DetectedInteractive());
    if (detected.IsNull())
    {
        std::cout << "⚠️ No valid shape detected!" << std::endl;
        return;
    }

    TopoDS_Shape subShape = GetDetectedShapeOrOwner(context);
    if (subShape.IsNull() || subShape.ShapeType() != TopAbs_FACE)
    {
        std::cout << "⚠️ No face detected (maybe edge or vertex selected)!" << std::endl;
        return;
    }

    TopoDS_Face clickedFace = TopoDS::Face(subShape);
    SetupPlaneForFace(native, view, clickedFace, x, y);
}
```

---

### Step 5️⃣: Helper to Get the Detected Shape or Owner

```cpp
TopoDS_Shape GetDetectedShapeOrOwner(Handle(AIS_InteractiveContext) context)
{
    TopoDS_Shape subShape = context->DetectedShape();
    if (subShape.IsNull())
    {
        Handle(SelectMgr_EntityOwner) owner = context->DetectedOwner();
        if (!owner.IsNull() && owner->HasSelectable())
        {
            subShape = Handle(AIS_Shape)::DownCast(owner->Selectable())->Shape();
        }
    }
    return subShape;
}
```

---

### Step 6️⃣: Setup Plane from Face

```cpp
void SetupPlaneForFace(NativeViewerHandle* native,
                       Handle(V3d_View) view,
                       const TopoDS_Face& face,
                       int x, int y)
{
    Handle(Geom_Surface) surf = BRep_Tool::Surface(face);
    Handle(Geom_Plane) plane = Handle(Geom_Plane)::DownCast(surf);

    if (plane.IsNull())
    {
        std::cout << "⚠️ Selected face is not planar!" << std::endl;
        return;
    }

    native->planeOrigin = plane->Location();
    native->planeNormal = plane->Axis().Direction();
    native->dragStartPoint = MHelper::Get3DPntOnPlane(view, native->planeOrigin, native->planeNormal, x, y);
}
```

---
