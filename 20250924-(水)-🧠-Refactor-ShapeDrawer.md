# 🥔Before
## 🍄ShapeDrawer.h
```cpp
#pragma once
#include <vcclr.h>

using namespace System;

namespace OCCBridge {

    public ref class ShapeDrawer
    {
    public:
        // ---------------- 3D Box ----------------
        static void DrawBox(
            IntPtr viewerHandlePtr,
            double dx, double dy, double dz,
            int r, int g, int b,
            double transparency,
            double edgeWidth,
            int er, int eg, int eb, System::String^ edgeType);

        static void RotateBoxAroundCenter(IntPtr viewerHandlePtr, double angleX, double angleY);
        static void SetWireframe(IntPtr viewerHandlePtr);
        static void SetShaded(IntPtr viewerHandlePtr);
        // ------------------ Clear ------------------
        static void ClearAllShapes(IntPtr viewerHandlePtr);

        // ------------------ 2D Box & Label ------------------
        static void Draw2DBoxWithLabel(
            IntPtr viewerHandlePtr,
            double x, double y, double width, double height,
            int fr, int fg, int fb, double fillAlpha,   // <-- fixed here
            double edgeWidth, int er, int eg, int eb, double edgeAlpha,
            System::String^ labelText, int lr, int lg, int lb, double textAlpha,
            double fontHeight, System::String^ fontFamily, System::String^ edgeType);

        static void ActivateFaceSelection(System::IntPtr viewerHandlePtr);
        static void AlignViewToSelectedFace(System::IntPtr viewerHandlePtr);

        static void UpdateSelection(IntPtr viewerHandlePtr, int x, int y);
        static void UpdateSelection(IntPtr viewerHandlePtr, int x, int y, bool isClick);
        
        static void ResetView(IntPtr viewerHandlePtr);

        static void DrawLine(IntPtr ctxPtr,
            double x1, double y1, double z1,
            double x2, double y2, double z2,
            int r, int g, int b, double transparency);

        static void DrawCircle(IntPtr ctxPtr,
            double x, double y, double z,
            double radius,
            int r, int g, int b, double transparency);

        // Batch draw (safe)
        static array<int>^ DrawLineBatch(
            IntPtr ctxPtr,
            array<double>^ x1, array<double>^ y1, array<double>^ z1,
            array<double>^ x2, array<double>^ y2, array<double>^ z2,
            array<System::String^>^ lineTypes,
            array<int>^ r, array<int>^ g, array<int>^ b,
            array<double>^ transparency);

        static array<int>^ DrawCircleBatch(
            IntPtr ctxPtr,
            array<double>^ x, array<double>^ y, array<double>^ z,
            array<double>^ radius,
            array<System::String^>^ lineTypes,
            array<int>^ r, array<int>^ g, array<int>^ b,
            array<double>^ transparency);

        static void DrawTextBatch(
            System::IntPtr viewerHandlePtr,
            array<double>^ x,
            array<double>^ y,
            array<double>^ z,
            array<System::String^>^ texts,
            array<double>^ heights,
            array<double>^ rotations,
            array<double>^ widthFactors,
            array<int>^ r,
            array<int>^ g,
            array<int>^ b,
            array<double>^ transparency,
            double sceneScale
        );

        static System::IntPtr MakeLine(double x1, double y1, double z1, double x2, double y2, double z2);
        static System::IntPtr MakeCircle(double cx, double cy, double cz, double radius);

        static void RefreshTextHeights(OCCBridge::NativeViewerHandle* native, double zoomRatio);

        static void RescaleTextHeight(System::IntPtr viewerHandlePtr, double zoomRatio);

        static double GetViewZoomRatio(System::IntPtr viewPtr);

        static double GetViewZoom(Handle(V3d_View) view);
        static Handle(AIS_TextLabel) AddLabelWithPixelHeight(
            System::IntPtr viewerHandlePtr,
            const TCollection_ExtendedString& text,
            double screenHeight);

    private:
        // C++/CLI helper to convert full-width Latin letters to ASCII
        static System::String^ NormalizeText(System::String^ input);
    };
}

```
## 🍓ShapeDrawer.cpp
```cpp
#pragma once

#pragma managed(push, off)
#undef _WIN32_LEAN_AND_MEAN
#include <Windows.h>
#include <winnls.h>
#pragma managed(pop)


#include "NativeViewerHandle.h"
#include "ViewerManager.h"
#include "Utils.h"
#include "ShapeDrawer.h"

#include <WNT_Window.hxx>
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

#include <BRepAdaptor_Surface.hxx>
#include <TopExp.hxx>
#include <TopoDS.hxx>

#include <Geom_TrimmedCurve.hxx>      // for trimmed curve
#include <Geom_Circle.hxx>            // for circle
#include <GC_MakeSegment.hxx>         // for GC_MakeSegment
#include <GC_MakeCircle.hxx>          // (if you want GC to build circle too)
#include <gp_Ax2.hxx>
#include <gp.hxx>                    // for gp::DZ()

#include <Prs3d_TextAspect.hxx>
#include <gp_Ax1.hxx>
#include <cmath>

#include <Aspect_TypeOfLine.hxx>

#include <iostream> // for debug prints (Output to console)


#include <BRepBuilderAPI_MakeWire.hxx>
#include <Font_BRepTextBuilder.hxx> // Use OCCT text-to-shape utility
#include <Font_BRepFont.hxx>
#include <NCollection_String.hxx>
#include <Graphic3d_Text.hxx>     
#include <BRepPrimAPI_MakePrism.hxx> 

#include <msclr/marshal.h>
#include <msclr/marshal_cppstd.h>

using namespace msclr::interop;

using namespace OCCBridge;

// Thread-safe map for 3D boxes per viewer
static std::map<NativeViewerHandle*, Handle(AIS_Shape)> boxMap;
static std::mutex boxMapMutex;

// --------------------- 3D Box ---------------------
void ShapeDrawer::DrawBox(
    IntPtr viewerHandlePtr,
    double dx, double dy, double dz,
    int fr, int fg, int fb,              // face color
    double transparency,
    double edgeWidth,
    int er, int eg, int eb,             // edge color
    System::String^ edgeType)
{
    if (viewerHandlePtr == IntPtr::Zero) return;

    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull() || native->view.IsNull()) return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    // -----------------------------
    // 1️⃣ Remove previous box if exists
    // -----------------------------
    if (!native->box3D.IsNull())
    {
        context->Remove(native->box3D, Standard_True);
        native->box3D.Nullify();
    }

    // -----------------------------
    // 2️⃣ Create new box shape
    // -----------------------------
    TopoDS_Shape boxShape = BRepPrimAPI_MakeBox(dx, dy, dz).Shape();
    native->box3D = new AIS_Shape(boxShape);

    // -----------------------------
    // 3️⃣ Set face color and transparency
    // -----------------------------
    native->box3D->SetColor(Quantity_Color(fr / 255.0, fg / 255.0, fb / 255.0, Quantity_TOC_RGB));
    native->box3D->SetTransparency(transparency);

    // -----------------------------
    // 4️⃣ Set edge color and width and Style
    // -----------------------------
    // --- Convert System::String^ to std::string ---
    using namespace Runtime::InteropServices;
    IntPtr ansiStr = Marshal::StringToHGlobalAnsi(edgeType);
    std::string edgeTypeStr = static_cast<const char*>(ansiStr.ToPointer());
    Marshal::FreeHGlobal(ansiStr);

    Aspect_TypeOfLine lineStyle = GetLineStyle(edgeTypeStr);


    Handle(Prs3d_LineAspect) edgeAspect = new Prs3d_LineAspect(
        Quantity_Color(er / 255.0, eg / 255.0, eb / 255.0, Quantity_TOC_RGB),
        lineStyle,
        edgeWidth
    );

    native->box3D->Attributes()->SetFaceBoundaryDraw(Standard_True);
    native->box3D->Attributes()->SetFaceBoundaryAspect(edgeAspect);


    // -----------------------------
    // 6️⃣ Display the box
    // -----------------------------
    context->Display(native->box3D, Standard_True);
    context->UpdateCurrentViewer();
    view->Redraw();

    // -----------------------------
    // 7️⃣ Keep track in map for thread safety
    // -----------------------------
    std::lock_guard<std::mutex> lock(boxMapMutex);
    boxMap[native] = native->box3D;
}

// ----------------------- Wireframe/Shaded -----------------------
void ShapeDrawer::SetWireframe(IntPtr viewerHandlePtr)
{
    if (viewerHandlePtr == IntPtr::Zero) return;
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull()) return;

    Handle(AIS_Shape) box;
    { std::lock_guard<std::mutex> lock(boxMapMutex); auto it = boxMap.find(native); if (it == boxMap.end()) return; box = it->second; }

    native->context->SetDisplayMode(box, AIS_WireFrame, Standard_True);
    native->context->Update(box, Standard_True);
    native->view->Redraw();
}

void ShapeDrawer::SetShaded(IntPtr viewerHandlePtr)
{
    if (viewerHandlePtr == IntPtr::Zero) return;
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull()) return;

    Handle(AIS_Shape) box;
    { std::lock_guard<std::mutex> lock(boxMapMutex); auto it = boxMap.find(native); if (it == boxMap.end()) return; box = it->second; }

    native->context->SetMaterial(box, Graphic3d_NOM_PLASTIC, Standard_True);
    native->context->SetDisplayMode(box, AIS_Shaded, Standard_True);
    native->context->Update(box, Standard_True);
    native->view->Redraw();
}

void ShapeDrawer::RotateBoxAroundCenter(IntPtr viewerHandlePtr, double angleX, double angleY)
{
    if (viewerHandlePtr == IntPtr::Zero) return;
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->box3D.IsNull() || native->view.IsNull() || native->context.IsNull()) return;

    gp_Pnt center = GetShapeCenter(native->box3D->Shape());
    gp_Trsf trX; trX.SetRotation(gp_Ax1(center, gp_Dir(0, 1, 0)), angleX); native->box3D->SetLocalTransformation(trX);
    gp_Trsf trY; trY.SetRotation(gp_Ax1(center, gp_Dir(1, 0, 0)), angleY); native->box3D->SetLocalTransformation(trY);

    native->context->Update(native->box3D, Standard_True); native->view->Redraw();
}

void ShapeDrawer::ActivateFaceSelection(System::IntPtr viewerHandlePtr)
{
    if (viewerHandlePtr == IntPtr::Zero) return;
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull()) return;

    // Activate face selection mode
    native->context->Deactivate(); // clear any previous modes
    native->context->Activate(native->box3D, AIS_Shape::SelectionMode(TopAbs_FACE));

    // Make sure shape is displayed
    if (!native->context->IsDisplayed(native->box3D))
    {
        native->context->Display(native->box3D, Standard_True);
    }

    // Redraw so the selection is visually enabled
    if (!native->view.IsNull())
        native->view->Redraw();
}
void ShapeDrawer::UpdateSelection(IntPtr viewerHandlePtr, int x, int y)
{
    UpdateSelection(viewerHandlePtr, x, y, false); // delegate to full method
}
void ShapeDrawer::UpdateSelection(System::IntPtr viewerHandlePtr, int x, int y, bool isClick)
{
    if (viewerHandlePtr == IntPtr::Zero) return;
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull() || native->view.IsNull()) return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    // -----------------------------
    // 1️⃣ Move cursor for detection/highlight
    // -----------------------------
    context->MoveTo(x, y, view, Standard_True);

    // -----------------------------
    // 2️⃣ Debug: check detected object
    // -----------------------------
    if (context->HasDetected())
    {
        Handle(AIS_InteractiveObject) detIo = context->DetectedInteractive();
        TopoDS_Shape detShape = context->DetectedShape();

        std::cout << "[OCCBridge] UpdateSelection: HasDetected = true" << std::endl;
        std::cout << "[OCCBridge]   DetectedInteractive is null? " << (detIo.IsNull() ? 1 : 0) << std::endl;
        if (!detShape.IsNull())
        {
            std::cout << "[OCCBridge]   DetectedShape type = " << (int)detShape.ShapeType() << std::endl;
        }
        else
        {
            std::cout << "[OCCBridge]   DetectedShape is null" << std::endl;
        }
    }
    else
    {
        std::cout << "[OCCBridge] UpdateSelection: HasDetected = false" << std::endl;
    }

    // -----------------------------
    // 3️⃣ Commit selection if mouse click
    // -----------------------------
    if (isClick)
    {
        context->Select(Standard_True);

        int selCount = 0;
        for (context->InitSelected(); context->MoreSelected(); context->NextSelected())
        {
            ++selCount;
        }
        std::cout << "[OCCBridge] UpdateSelection: selected count = " << selCount << std::endl;
    }

    // -----------------------------
    // 4️⃣ Redraw the view
    // -----------------------------
    view->Redraw();
}

void ShapeDrawer::AlignViewToSelectedFace(System::IntPtr viewerHandlePtr)
{
    if (viewerHandlePtr == IntPtr::Zero) return;
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull() || native->view.IsNull()) return;

    // First try selected list
    native->context->InitSelected();
    if (native->context->MoreSelected())
    {
        std::cout << "[OCCBridge] AlignViewToSelectedFace: using SelectedShape()" << std::endl;

        TopoDS_Shape selShape = native->context->SelectedShape();
        if (!selShape.IsNull() && selShape.ShapeType() == TopAbs_FACE)
        {
            TopoDS_Face face = TopoDS::Face(selShape);

            // compute normal
            double u1, u2, v1, v2;
            BRepTools::UVBounds(face, u1, u2, v1, v2);
            double um = 0.5 * (u1 + u2);
            double vm = 0.5 * (v1 + v2);

            BRepAdaptor_Surface surf(face);
            gp_Pnt c;
            gp_Vec dU, dV;
            surf.D1(um, vm, c, dU, dV);
            gp_Vec nvec = dU.Crossed(dV);
            if (nvec.Magnitude() > Precision::Confusion())
            {
                gp_Dir normal(nvec);
                native->view->SetProj(normal.X(), normal.Y(), normal.Z());
                native->view->FitAll();
                native->view->Redraw();
                std::cout << "[OCCBridge] AlignViewToSelectedFace: aligned to selected face." << std::endl;
                return;
            }
        }
        std::cout << "[OCCBridge] AlignViewToSelectedFace: selected item not a face or normal compute failed." << std::endl;
    }
    else
    {
        std::cout << "[OCCBridge] AlignViewToSelectedFace: no selected items." << std::endl;
    }

    // Fallback: use the currently detected shape under cursor (if any)
    if (native->context->HasDetected())
    {
        std::cout << "[OCCBridge] AlignViewToSelectedFace: falling back to DetectedShape()" << std::endl;
        TopoDS_Shape detShape = native->context->DetectedShape();
        if (!detShape.IsNull() && detShape.ShapeType() == TopAbs_FACE)
        {
            TopoDS_Face face = TopoDS::Face(detShape);

            double u1, u2, v1, v2;
            BRepTools::UVBounds(face, u1, u2, v1, v2);
            double um = 0.5 * (u1 + u2);
            double vm = 0.5 * (v1 + v2);

            BRepAdaptor_Surface surf(face);
            gp_Pnt c;
            gp_Vec dU, dV;
            surf.D1(um, vm, c, dU, dV);
            gp_Vec nvec = dU.Crossed(dV);
            if (nvec.Magnitude() > Precision::Confusion())
            {
                gp_Dir normal(nvec);
                native->view->SetProj(normal.X(), normal.Y(), normal.Z());
                native->view->FitAll();
                native->view->Redraw();
                std::cout << "[OCCBridge] AlignViewToSelectedFace: aligned to detected face." << std::endl;
                return;
            }
        }
        std::cout << "[OCCBridge] AlignViewToSelectedFace: detected item not a face or normal compute failed." << std::endl;
    }
    else
    {
        std::cout << "[OCCBridge] AlignViewToSelectedFace: no detected shape to fallback on." << std::endl;
    }
}

// ----------------------- Clear -----------------------
void ShapeDrawer::ClearAllShapes(IntPtr viewerHandlePtr)
{
    if (viewerHandlePtr == IntPtr::Zero) return;
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull() || native->view.IsNull()) return;

    for (auto& shape : native->ais2DShapes) if (!shape.IsNull()) native->context->Remove(shape, Standard_False);
    native->ais2DShapes.clear();

    for (auto& label : native->aisLabels) if (!label.IsNull()) native->context->Remove(label, Standard_False);
    native->aisLabels.clear();

    if (!native->box3D.IsNull()) native->context->Remove(native->box3D, Standard_False);

    native->context->EraseAll(Standard_True);
    native->context->UpdateCurrentViewer(); native->view->Redraw();

    std::lock_guard<std::mutex> lock(boxMapMutex);
    boxMap.erase(native);
}

// ----------------------- 2D Box with Label -----------------------
void ShapeDrawer::Draw2DBoxWithLabel(
    System::IntPtr viewerHandlePtr,
    double x, double y, double width, double height,
    int fr, int fg, int fb, double fillAlpha,
    double edgeWidth,
    int er, int eg, int eb, double edgeAlpha,
    System::String^ labelText,
    int lr, int lg, int lb, double textAlpha,
    double fontHeight,
    System::String^ fontFamily,
    System::String^ edgeType)
{
    if (viewerHandlePtr == IntPtr::Zero) return;

    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull() || native->view.IsNull()) return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    if (width <= 0 || height <= 0) return;

    // Clamp alpha manually
    fillAlpha = (fillAlpha < 0.0) ? 0.0 : (fillAlpha > 1.0) ? 1.0 : fillAlpha;
    edgeAlpha = (edgeAlpha < 0.0) ? 0.0 : (edgeAlpha > 1.0) ? 1.0 : edgeAlpha;
    textAlpha = (textAlpha < 0.0) ? 0.0 : (textAlpha > 1.0) ? 1.0 : textAlpha;

    // 1️⃣ Rectangle geometry
    gp_Pnt p1(x, y, 0), p2(x + width, y, 0),
        p3(x + width, y + height, 0), p4(x, y + height, 0);

    BRepBuilderAPI_MakePolygon poly;
    poly.Add(p1); poly.Add(p2); poly.Add(p3); poly.Add(p4);
    poly.Close();
    TopoDS_Wire wire = poly.Wire();
    TopoDS_Face face = BRepBuilderAPI_MakeFace(wire);

    // 2️⃣ Filled face
    Handle(AIS_Shape) aisFace = new AIS_Shape(face);
    aisFace->SetColor(Quantity_Color(fr / 255.0, fg / 255.0, fb / 255.0, Quantity_TOC_RGB));
    aisFace->SetTransparency(fillAlpha);
    aisFace->SetDisplayMode(AIS_Shaded);
    aisFace->Attributes()->SetFaceBoundaryDraw(Standard_False);



    // Convert System::String^ to std::string
    using namespace Runtime::InteropServices;
    IntPtr ansiStr = Marshal::StringToHGlobalAnsi(edgeType);
    std::string edgeTypeStr = static_cast<const char*>(ansiStr.ToPointer());
    Marshal::FreeHGlobal(ansiStr);

    // Apply line style
    Aspect_TypeOfLine lineStyle = GetLineStyle(edgeTypeStr);


    // 3️⃣ Edge wire
    Handle(AIS_Shape) aisWire = new AIS_Shape(wire);
    aisWire->SetColor(Quantity_Color(er / 255.0, eg / 255.0, eb / 255.0, Quantity_TOC_RGB));
    aisWire->SetTransparency(edgeAlpha);
    aisWire->SetWidth(edgeWidth);
    aisWire->SetDisplayMode(AIS_WireFrame);

    // Apply edge type properly
    Handle(Prs3d_Drawer) drawer = aisWire->Attributes();
    Handle(Prs3d_LineAspect) lineAspect = new Prs3d_LineAspect(
        Quantity_Color(er / 255.0, eg / 255.0, eb / 255.0, Quantity_TOC_RGB),
        lineStyle,
        edgeWidth
    );
    drawer->SetWireAspect(lineAspect);

    // 4️⃣ Label
    double charFactor = 0.15;
    double textWidth = fontHeight * labelText->Length * charFactor;
    double textHeight = fontHeight;
    double verticalOffset = fontHeight * 0.3;

    gp_Pnt labelPos(
        x + width * 0.5 - textWidth * 0.5,
        y + height * 0.5 - textHeight * 0.5 + verticalOffset,
        0.01
    );

    Handle(AIS_TextLabel) textLabel = new AIS_TextLabel();
    textLabel->SetPosition(labelPos);

    pin_ptr<const wchar_t> wch = PtrToStringChars(labelText);
    textLabel->SetText(TCollection_ExtendedString(wch));
    textLabel->SetColor(Quantity_Color(lr / 255.0, lg / 255.0, lb / 255.0, Quantity_TOC_RGB));
    textLabel->SetTransparency(textAlpha);
    if (fontHeight > 0) textLabel->SetHeight(fontHeight);
    if (fontFamily != nullptr && fontFamily->Length > 0)
    {
        using namespace Runtime::InteropServices;
        IntPtr ansiStr = Marshal::StringToHGlobalAnsi(fontFamily);
        const char* fontCStr = static_cast<const char*>(ansiStr.ToPointer());
        textLabel->SetFont(fontCStr);
        Marshal::FreeHGlobal(ansiStr);
    }


    // 5️⃣ Display
    context->Display(aisFace, Standard_False);
    context->Display(aisWire, Standard_False);
    context->Display(textLabel, Standard_False);

    // Keep handles alive
    native->ais2DShapes.push_back(aisFace);
    native->ais2DShapes.push_back(aisWire);
    native->aisLabels.push_back(textLabel);

    context->UpdateCurrentViewer();
    view->Redraw();
}

void ShapeDrawer::DrawLine(IntPtr ctxPtr,
    double x1, double y1, double z1,
    double x2, double y2, double z2,
    int r, int g, int b, double transparency)
{
    AIS_InteractiveContext* rawCtx = static_cast<AIS_InteractiveContext*>(ctxPtr.ToPointer());
    if (!rawCtx) return;

    Handle(AIS_InteractiveContext) ctx(rawCtx);

    if (x1 == x2 && y1 == y2 && z1 == z2) return;

    gp_Pnt p1(x1, y1, z1);
    gp_Pnt p2(x2, y2, z2);

    GC_MakeSegment seg(p1, p2);
    if (!seg.IsDone()) return;

    Handle(Geom_TrimmedCurve) line = seg.Value();
    Handle(AIS_Shape) aisLine = new AIS_Shape(BRepBuilderAPI_MakeEdge(line));

    ctx->Display(aisLine, Standard_False); // no immediate redraw
    ctx->SetColor(aisLine, Quantity_Color(r / 255.0, g / 255.0, b / 255.0, Quantity_TOC_RGB), Standard_False);
    ctx->SetTransparency(aisLine, transparency, Standard_False);
}

void ShapeDrawer::DrawCircle(IntPtr ctxPtr,
    double x, double y, double z,
    double radius,
    int r, int g, int b, double transparency)
{
    AIS_InteractiveContext* rawCtx = static_cast<AIS_InteractiveContext*>(ctxPtr.ToPointer());
    if (!rawCtx) return;

    Handle(AIS_InteractiveContext) ctx(rawCtx);

    gp_Ax2 ax2(gp_Pnt(x, y, z), gp::DZ());
    Handle(Geom_Circle) circle = new Geom_Circle(ax2, radius);
    Handle(AIS_Shape) aisCircle = new AIS_Shape(BRepBuilderAPI_MakeEdge(circle));

    ctx->Display(aisCircle, Standard_False);
    ctx->SetColor(aisCircle, Quantity_Color(r / 255.0, g / 255.0, b / 255.0, Quantity_TOC_RGB), Standard_False);
    ctx->SetTransparency(aisCircle, transparency, Standard_False);
}

void ShapeDrawer::ResetView(IntPtr viewerHandlePtr)
{
    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;
    native->context->UpdateCurrentViewer();
    native->view->Redraw();
}

// C++/CLI method in ShapeDrawer
array<int>^ ShapeDrawer::DrawLineBatch(
    System::IntPtr ctxPtr,
    array<double>^ x1, array<double>^ y1, array<double>^ z1,
    array<double>^ x2, array<double>^ y2, array<double>^ z2,
    array<System::String^>^ lineTypes,
    array<int>^ r, array<int>^ g, array<int>^ b,
    array<double>^ transparency)
{
    if (ctxPtr == System::IntPtr::Zero)
        return gcnew array<int>(0);

    AIS_InteractiveContext* rawCtx =
        static_cast<AIS_InteractiveContext*>(ctxPtr.ToPointer());
    if (!rawCtx)
        return gcnew array<int>(0);

    Handle(AIS_InteractiveContext) ctx(rawCtx);

    int n = x1->Length;
    auto ids = gcnew array<int>(n);

    for (int i = 0; i < n; ++i)
    {
        gp_Pnt p1(x1[i], y1[i], z1[i]);
        gp_Pnt p2(x2[i], y2[i], z2[i]);
        if (p1.IsEqual(p2, 1e-9)) { ids[i] = 0; continue; }

        GC_MakeSegment seg(p1, p2);
        if (!seg.IsDone()) { ids[i] = 0; continue; }

        Handle(Geom_TrimmedCurve) geomLine = seg.Value();
        Handle(AIS_Shape) aisLine = new AIS_Shape(BRepBuilderAPI_MakeEdge(geomLine));
        aisLine->SetDisplayMode(AIS_WireFrame);

        // Map DXF linetype string to Aspect_TypeOfLine
        Aspect_TypeOfLine occType = Aspect_TOL_SOLID; // default
        if (lineTypes != nullptr && i < lineTypes->Length && lineTypes[i] != nullptr)
        {
            System::String^ s = lineTypes[i]->Trim()->ToUpperInvariant();
            if (s->IndexOf("DASH") >= 0)         occType = Aspect_TOL_DASH;
            else if (s->IndexOf("DASHED1") >= 0)     occType = Aspect_TOL_DASH;
            else if (s->IndexOf("DASHED2") >= 0)     occType = Aspect_TOL_DASH;
            else if (s->IndexOf("DOT") >= 0)     occType = Aspect_TOL_DOT;
            else if (s->IndexOf("CENTER") >= 0)  occType = Aspect_TOL_DOTDASH;
            else if (s->IndexOf("CENTER1") >= 0)  occType = Aspect_TOL_DOTDASH;
            else if (s->IndexOf("CENTER2") >= 0)  occType = Aspect_TOL_DOTDASH;
            else                                occType = Aspect_TOL_SOLID;
        }

        // Build per-line colour
        double dr = (r != nullptr && i < r->Length) ? (double)r[i] / 255.0 : 0.5;
        double dg = (g != nullptr && i < g->Length) ? (double)g[i] / 255.0 : 0.5;
        double db = (b != nullptr && i < b->Length) ? (double)b[i] / 255.0 : 0.5;
        Quantity_Color qcol(dr, dg, db, Quantity_TOC_RGB);

        // *** get current drawer or create new ***
        Handle(Prs3d_Drawer) drawer = aisLine->Attributes();
        

        // *** create new LineAspect with our colour + linetype ***
        Handle(Prs3d_LineAspect) lineAsp = 
            new Prs3d_LineAspect(qcol, occType, 1.0);
        
        drawer->SetWireAspect(lineAsp);
        aisLine->SetAttributes(drawer);

        // Display, then still apply colour & transparency via context
        ctx->Display(aisLine, Standard_False);
        ctx->SetColor(aisLine, qcol, Standard_False);

        // restore aspect
        aisLine->Attributes()->SetLineAspect(lineAsp);
        ctx->Redisplay(aisLine, Standard_False);


        if (transparency != nullptr && i < transparency->Length)
            ctx->SetTransparency(aisLine, transparency[i], Standard_False);

        ids[i] = (int)aisLine.get(); // track pointer as ID
    }

    ctx->UpdateCurrentViewer();
    return ids;
}


// C++/CLI method in ShapeDrawer
array<int>^ ShapeDrawer::DrawCircleBatch(
    System::IntPtr ctxPtr,
    array<double>^ x, array<double>^ y, array<double>^ z,
    array<double>^ radius,
    array<System::String^>^ lineTypes,      // DXF linetype names
    array<int>^ r, array<int>^ g, array<int>^ b,
    array<double>^ transparency)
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
        // Create circle
        gp_Ax2 ax2(gp_Pnt(x[i], y[i], z[i]), gp::DZ());
        Handle(Geom_Circle) geomCircle = new Geom_Circle(ax2, radius[i]);
        Handle(AIS_Shape) aisCircle = new AIS_Shape(BRepBuilderAPI_MakeEdge(geomCircle));
        aisCircle->SetDisplayMode(AIS_WireFrame);

        // Map DXF linetype string to Aspect_TypeOfLine
        Aspect_TypeOfLine occType = Aspect_TOL_SOLID; // default
        if (lineTypes != nullptr && i < lineTypes->Length && lineTypes[i] != nullptr)
        {
            System::String^ s = lineTypes[i]->Trim()->ToUpperInvariant();
            if (s->IndexOf("DASH") >= 0)        occType = Aspect_TOL_DASH;
            else if (s->IndexOf("DASHED1") >= 0) occType = Aspect_TOL_DASH;
            else if (s->IndexOf("DASHED2") >= 0) occType = Aspect_TOL_DASH;
            else if (s->IndexOf("DOT") >= 0)    occType = Aspect_TOL_DOT;
            else if (s->IndexOf("CENTER") >= 0) occType = Aspect_TOL_DOTDASH;
            else if (s->IndexOf("CENTER1") >= 0) occType = Aspect_TOL_DOTDASH;
            else if (s->IndexOf("CENTER2") >= 0) occType = Aspect_TOL_DOTDASH;
            else                                occType = Aspect_TOL_SOLID;
        }

        // Build per-circle color
        double dr = (r != nullptr && i < r->Length) ? (double)r[i] / 255.0 : 0.5;
        double dg = (g != nullptr && i < g->Length) ? (double)g[i] / 255.0 : 0.5;
        double db = (b != nullptr && i < b->Length) ? (double)b[i] / 255.0 : 0.5;
        Quantity_Color qcol(dr, dg, db, Quantity_TOC_RGB);

        // Get current drawer or create new
        Handle(Prs3d_Drawer) drawer = aisCircle->Attributes();
        if (drawer.IsNull()) drawer = new Prs3d_Drawer();

        // Create new LineAspect with color + linetype
        Handle(Prs3d_LineAspect) lineAsp = new Prs3d_LineAspect(qcol, occType, 1.0);
        drawer->SetWireAspect(lineAsp);
        aisCircle->SetAttributes(drawer);

        // Display and apply color & transparency
        ctx->Display(aisCircle, Standard_False);
        ctx->SetColor(aisCircle, qcol, Standard_False);
        if (transparency != nullptr && i < transparency->Length)
            ctx->SetTransparency(aisCircle, transparency[i], Standard_False);

        // Restore aspect and redisplay
        aisCircle->Attributes()->SetLineAspect(lineAsp);
        ctx->Redisplay(aisCircle, Standard_False);

        // Store ID
        ids[i] = (int)aisCircle.get();
    }

    ctx->UpdateCurrentViewer();
    return ids;
}

static double ComputeModelTextHeight(const Handle(V3d_View)& view,
    double pixelHeight)
{
    if (view.IsNull() || pixelHeight <= 0.0) return 1.0;

    // Get view scale (1.0 default; >1 zoom out)
    double scale = view->Scale();

    // We want the text height in model units so that it appears constant
    // in model space, like a line does. That means inversely scale by view->Scale().
    return pixelHeight / scale;
}




void ShapeDrawer::DrawTextBatch(
    System::IntPtr viewerHandlePtr,
    array<double>^ x,
    array<double>^ y,
    array<double>^ z,
    array<System::String^>^ texts,
    array<double>^ modelHeights,        // approximate model units
    array<double>^ rotations,
    array<double>^ widthFactors,
    array<int>^ r,
    array<int>^ g,
    array<int>^ b,
    array<double>^ transparency,
    double sceneScale)
{
    if (viewerHandlePtr == System::IntPtr::Zero) return;

    OCCBridge::NativeViewerHandle* native =
        reinterpret_cast<OCCBridge::NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull() || native->view.IsNull()) return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    marshal_context ctx;

    int n = texts->Length;

    for (int i = 0; i < n; ++i)
    {
        // base point in OCCT units
        gp_Pnt basePnt(
            x[i] * sceneScale,
            y[i] * sceneScale,
            z[i] * sceneScale
        );

        // normalize / get managed text
        System::String^ managed = texts[i] == nullptr ? System::String::Empty : texts[i];
        System::String^ normalized = NormalizeText(managed);

        // convert managed wide string -> UTF-8 std::string
        std::wstring wstr = ctx.marshal_as<std::wstring>(normalized);
        int utf8len = ::WideCharToMultiByte(CP_UTF8, 0, wstr.c_str(), -1, nullptr, 0, nullptr, nullptr);
        if (utf8len <= 0) continue;
        std::string utf8;
        utf8.resize(utf8len);
        ::WideCharToMultiByte(CP_UTF8, 0, wstr.c_str(), -1, &utf8[0], utf8len, nullptr, nullptr);
        if (!utf8.empty() && utf8.back() == '\0') utf8.pop_back();

        // choose font size in MODEL UNITS (this will be the size of text in 3D)
        double fontSize = 1.0;
        if (modelHeights != nullptr && i < modelHeights->Length && modelHeights[i] > 0.0)
            fontSize = modelHeights[i] * sceneScale;

        // create Font_BRepFont (use a font name and aspect)
        // Note: Font_FontAspect enumerators like Font_FA_Regular exist
        NCollection_String occtFontName("Yu Gothic UI");
        Font_BRepFont font(occtFontName, Font_FA_Regular, fontSize);

        // builder
        Font_BRepTextBuilder builder;

        // placement: baseline origin at basePnt, Z-up
        gp_Ax3 placement(basePnt, gp_Dir(0, 0, 1));

        // text in OCCT type
        NCollection_String occtText(utf8.c_str());

        // H/V alignment: center both so the text is centered on basePnt
        /*Graphic3d_HorizontalTextAlignment hAlign = Graphic3d_HTA_CENTER;
        Graphic3d_VerticalTextAlignment   vAlign = Graphic3d_VTA_CENTER;*/
        Graphic3d_HorizontalTextAlignment hAlign = Graphic3d_HTA_LEFT;   // left-aligned
        Graphic3d_VerticalTextAlignment   vAlign = Graphic3d_VTA_BOTTOM; // baseline at insertion point

        TopoDS_Shape textShape;
        try {
            // call the correct overload: (Font_BRepFont&, const NCollection_String&, const gp_Ax3&, HAlign, VAlign)
            textShape = builder.Perform(font, occtText, placement, hAlign, vAlign);
        }
        catch (Standard_Failure& e) {
            std::cerr << "[ShapeDrawer] Font_BRepTextBuilder::Perform failed: "
                << e.GetMessageString() << std::endl;
            continue;
        }

        if (textShape.IsNull()) continue;

        // wrap into AIS_Shape
        Handle(AIS_Shape) aisText = new AIS_Shape(textShape);

        // color
        Quantity_Color qcol(
            (r != nullptr && i < r->Length ? r[i] / 255.0 : 0.5),
            (g != nullptr && i < g->Length ? g[i] / 255.0 : 0.5),
            (b != nullptr && i < b->Length ? b[i] / 255.0 : 0.5),
            Quantity_TOC_RGB
        );
        aisText->SetColor(qcol);

        // transparency
        if (transparency != nullptr && i < transparency->Length)
            aisText->SetTransparency(transparency[i]);

        // Rotation (degrees)
        if (rotations != nullptr && i < rotations->Length && std::abs(rotations[i]) > 1e-6)
        {
            gp_Trsf tr;
            tr.SetRotation(gp_Ax1(basePnt, gp_Dir(0, 0, 1)), rotations[i] * M_PI / 180.0);
            aisText->SetLocalTransformation(tr);
        }

        // Width factor (DXF 41)
        if (widthFactors != nullptr && i < widthFactors->Length && std::abs(widthFactors[i] - 1.0) > 1e-6)
        {
            gp_Trsf trScale;
            trScale.SetScale(basePnt, widthFactors[i]);
            aisText->SetLocalTransformation(trScale);
        }


        // display and keep handle
        context->Display(aisText, Standard_False);
        native->ais2DShapes.push_back(aisText);
    }

    // after the loop
    context->UpdateCurrentViewer();
    view->Redraw();
}


#pragma region Keep For Review for AIS_TextLabel
double ShapeDrawer::GetViewZoomRatio(System::IntPtr viewerHandlePtr)
{
    if (viewerHandlePtr == System::IntPtr::Zero) return 1.0;

    auto native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->view.IsNull()) return 1.0;

    Handle(V3d_View) view = native->view;

    // OCCT built-in scale: >1 zoom in, <1 zoom out
    Standard_Real scale = view->Scale();
    return static_cast<double>(scale);
}

// ------------------ Add label with proper base pixel height ------------------
Handle(AIS_TextLabel) ShapeDrawer::AddLabelWithPixelHeight(
    System::IntPtr viewerHandlePtr,
    const TCollection_ExtendedString& text,
    double screenHeight) // desired pixel height
{
    auto native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->view.IsNull() || native->context.IsNull()) return Handle(AIS_TextLabel)();

    Handle(AIS_TextLabel) label = new AIS_TextLabel();
    label->SetText(text);

    // Create a text aspect with base pixel height
    Handle(Prs3d_TextAspect) asp = new Prs3d_TextAspect();
    asp->SetHeight(screenHeight);
    label->Attributes()->SetTextAspect(asp);

    // Display label
    native->context->Display(label, Standard_True);

    // Store base height
    native->pixelHeights.push_back(screenHeight);

    return label;
}

void ShapeDrawer::RescaleTextHeight(System::IntPtr viewerHandlePtr, double zoomRatio)
{
    if (viewerHandlePtr == System::IntPtr::Zero) return;

    auto native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull() || native->view.IsNull()) return;

    if (native->pixelHeights.size() != native->aisLabels.size())
        return; // or handle gracefully

    for (size_t i = 0; i < native->aisLabels.size(); ++i)
    {
        if (native->aisLabels[i].IsNull()) continue;

        Handle(Prs3d_TextAspect) asp = native->aisLabels[i]->Attributes()->TextAspect();
        if (asp.IsNull()) continue;



        // Use the original base pixel height * current zoom
        double newHeight = native->pixelHeights[i] * zoomRatio;

        // Clamp to prevent text too small or too large
        if (newHeight < 4.0) newHeight = 4.0;
        if (newHeight > 48.0) newHeight = 48.0;

        asp->SetHeight(newHeight);
    }

    // Redisplay all labels
    for (size_t i = 0; i < native->aisLabels.size(); ++i)
        if (!native->aisLabels[i].IsNull())
            native->context->Redisplay(native->aisLabels[i], Standard_False);

    native->context->UpdateCurrentViewer();
    native->view->Redraw();
}

double ShapeDrawer::GetViewZoom(Handle(V3d_View) view)
{
    if (view.IsNull()) return 1.0;

    // V3d_View provides the current view scale factor
    // For orthographic views, use the Scale() method
    double scale = view->Scale();

    // Some views may return extremely small/large values, clamp if needed
    if (scale < 0.01) scale = 0.01;
    if (scale > 100.0) scale = 100.0;

    return scale;
}

void ShapeDrawer::RefreshTextHeights(OCCBridge::NativeViewerHandle* native, double zoomRatio)
{
    if (!native || native->view.IsNull()) return;

    Handle(V3d_View) view = native->view;
    Handle(AIS_InteractiveContext) context = native->context;

    for (size_t i = 0; i < native->aisLabels.size(); ++i)
    {
        Handle(AIS_TextLabel) label = native->aisLabels[i];
        Handle(Prs3d_TextAspect) asp = label->Attributes()->TextAspect();
        double modelHeight = ComputeModelTextHeight(view, native->pixelHeights[i] * zoomRatio);
        asp->SetHeight(modelHeight);
    }

    context->UpdateCurrentViewer();
    view->Redraw();
}

#pragma endregion


System::String^ ShapeDrawer::NormalizeText(System::String^ input)
{
    System::Text::StringBuilder^ sb = gcnew System::Text::StringBuilder(input->Length);

    for each (wchar_t ch in input)
    {
        // Full-width A-Z → ASCII
        if (ch >= 0xFF21 && ch <= 0xFF3A) sb->Append((wchar_t)(ch - 0xFF21 + 0x41));
        // Full-width a-z → ASCII
        else if (ch >= 0xFF41 && ch <= 0xFF5A) sb->Append((wchar_t)(ch - 0xFF41 + 0x61));
        // Full-width 0-9 → ASCII
        else if (ch >= 0xFF10 && ch <= 0xFF19) sb->Append((wchar_t)(ch - 0xFF10 + 0x30));
        // Full-width space → normal space
        else if (ch == 0x3000) sb->Append(L' ');

        // Half-width Katakana symbols
        else if (ch >= 0xFF61 && ch <= 0xFF65)
        {
            switch (ch)
            {
            case 0xFF61: sb->Append(L'。'); break; // ｡
            case 0xFF62: sb->Append(L'「'); break; // ｢
            case 0xFF63: sb->Append(L'」'); break; // ｣
            case 0xFF64: sb->Append(L'、'); break; // ､
            case 0xFF65: sb->Append(L'・'); break; // ･  ✅ Middle dot
            case 0x30FB: sb->Append(L'・'); break; // ･  ✅ Middle dot
            }
        }
        // Half-width Katakana characters U+FF66–U+FF9D → full-width Katakana
        else if (ch >= 0xFF66 && ch <= 0xFF9D)
        {
            wchar_t full = ch - 0xFF66 + 0x30A6; // adjust start if needed
            sb->Append(full);
        }
        else sb->Append(ch); // Kanji, ASCII, punctuation remain
    }

    return sb->ToString();
}






System::IntPtr ShapeDrawer::MakeLine(double x1, double y1, double z1, double x2, double y2, double z2)
{
    gp_Pnt p1(x1, y1, z1), p2(x2, y2, z2);
    Handle(AIS_Shape) shape = new AIS_Shape(BRepBuilderAPI_MakeEdge(p1, p2));
    return System::IntPtr(shape.get());
}

System::IntPtr ShapeDrawer::MakeCircle(double cx, double cy, double cz, double radius)
{
    gp_Ax2 ax2(gp_Pnt(cx, cy, cz), gp::DZ());
    Handle(Geom_Circle) circle = new Geom_Circle(ax2, radius);
    Handle(AIS_Shape) shape = new AIS_Shape(BRepBuilderAPI_MakeEdge(circle));
    return System::IntPtr(shape.get());
}

```

---
# 🥔After Refactor
## 🍄TextDrawer.h
```cpp
#pragma once
#include <vcclr.h>
using namespace System;

namespace OCCBridge
{
    public ref class TextDrawer
    {
    public:
        static void DrawTextBatch(
            IntPtr viewerHandlePtr,
            array<double>^ x,
            array<double>^ y,
            array<double>^ z,
            array<String^>^ texts,
            array<double>^ modelHeights,
            array<double>^ rotations,
            array<double>^ widthFactors,
            array<int>^ r,
            array<int>^ g,
            array<int>^ b,
            array<double>^ transparency,
            double sceneScale);

    private:
        // C++/CLI helper to convert full-width Latin letters to ASCII
        static System::String^ NormalizeText(System::String^ input);
    };
}

```
## 🍓TextDrawer.cpp
```cpp
#pragma managed(push, off)
#undef _WIN32_LEAN_AND_MEAN
#include <Windows.h>
#include <winnls.h>
#pragma managed(pop)

#include "TextDrawer.h"
#include "NativeViewerHandle.h"
#include <gp_Dir.hxx>
#include <TopoDS_Shape.hxx>
#include <AIS_Shape.hxx>
#include <V3d_Viewer.hxx>
#include <V3d_View.hxx>
#include <msclr/marshal.h>
#include <msclr/marshal_cppstd.h>
#include <NCollection_String.hxx>
#include <Font_BRepTextBuilder.hxx>

using namespace msclr::interop;
using namespace OCCBridge;

void TextDrawer::DrawTextBatch(
    System::IntPtr viewerHandlePtr,
    array<double>^ x,
    array<double>^ y,
    array<double>^ z,
    array<System::String^>^ texts,
    array<double>^ modelHeights,        // approximate model units
    array<double>^ rotations,
    array<double>^ widthFactors,
    array<int>^ r,
    array<int>^ g,
    array<int>^ b,
    array<double>^ transparency,
    double sceneScale)
{
    if (viewerHandlePtr == System::IntPtr::Zero) return;

    OCCBridge::NativeViewerHandle* native =
        reinterpret_cast<OCCBridge::NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull() || native->view.IsNull()) return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    marshal_context ctx;

    int n = texts->Length;

    for (int i = 0; i < n; ++i)
    {
        // base point in OCCT units
        gp_Pnt basePnt(
            x[i] * sceneScale,
            y[i] * sceneScale,
            z[i] * sceneScale
        );

        // normalize / get managed text
        System::String^ managed = texts[i] == nullptr ? System::String::Empty : texts[i];
        System::String^ normalized = NormalizeText(managed);

        // convert managed wide string -> UTF-8 std::string
        std::wstring wstr = ctx.marshal_as<std::wstring>(normalized);
        int utf8len = ::WideCharToMultiByte(CP_UTF8, 0, wstr.c_str(), -1, nullptr, 0, nullptr, nullptr);
        if (utf8len <= 0) continue;
        std::string utf8;
        utf8.resize(utf8len);
        ::WideCharToMultiByte(CP_UTF8, 0, wstr.c_str(), -1, &utf8[0], utf8len, nullptr, nullptr);
        if (!utf8.empty() && utf8.back() == '\0') utf8.pop_back();

        // choose font size in MODEL UNITS (this will be the size of text in 3D)
        double fontSize = 1.0;
        if (modelHeights != nullptr && i < modelHeights->Length && modelHeights[i] > 0.0)
            fontSize = modelHeights[i] * sceneScale;

        // create Font_BRepFont (use a font name and aspect)
        // Note: Font_FontAspect enumerators like Font_FA_Regular exist
        NCollection_String occtFontName("Yu Gothic UI");
        Font_BRepFont font(occtFontName, Font_FA_Regular, fontSize);

        // builder
        Font_BRepTextBuilder builder;

        // placement: baseline origin at basePnt, Z-up
        gp_Ax3 placement(basePnt, gp_Dir(0, 0, 1));

        // text in OCCT type
        NCollection_String occtText(utf8.c_str());

        // H/V alignment: center both so the text is centered on basePnt
        /*Graphic3d_HorizontalTextAlignment hAlign = Graphic3d_HTA_CENTER;
        Graphic3d_VerticalTextAlignment   vAlign = Graphic3d_VTA_CENTER;*/
        Graphic3d_HorizontalTextAlignment hAlign = Graphic3d_HTA_LEFT;   // left-aligned
        Graphic3d_VerticalTextAlignment   vAlign = Graphic3d_VTA_BOTTOM; // baseline at insertion point

        TopoDS_Shape textShape;
        try {
            // call the correct overload: (Font_BRepFont&, const NCollection_String&, const gp_Ax3&, HAlign, VAlign)
            textShape = builder.Perform(font, occtText, placement, hAlign, vAlign);
        }
        catch (Standard_Failure& e) {
            std::cerr << "[ShapeDrawer] Font_BRepTextBuilder::Perform failed: "
                << e.GetMessageString() << std::endl;
            continue;
        }

        if (textShape.IsNull()) continue;

        // wrap into AIS_Shape
        Handle(AIS_Shape) aisText = new AIS_Shape(textShape);

        // color
        Quantity_Color qcol(
            (r != nullptr && i < r->Length ? r[i] / 255.0 : 0.5),
            (g != nullptr && i < g->Length ? g[i] / 255.0 : 0.5),
            (b != nullptr && i < b->Length ? b[i] / 255.0 : 0.5),
            Quantity_TOC_RGB
        );
        aisText->SetColor(qcol);

        // transparency
        if (transparency != nullptr && i < transparency->Length)
            aisText->SetTransparency(transparency[i]);

        // Rotation (degrees)
        if (rotations != nullptr && i < rotations->Length && std::abs(rotations[i]) > 1e-6)
        {
            gp_Trsf tr;
            tr.SetRotation(gp_Ax1(basePnt, gp_Dir(0, 0, 1)), rotations[i] * M_PI / 180.0);
            aisText->SetLocalTransformation(tr);
        }

        // Width factor (DXF 41)
        if (widthFactors != nullptr && i < widthFactors->Length && std::abs(widthFactors[i] - 1.0) > 1e-6)
        {
            gp_Trsf trScale;
            trScale.SetScale(basePnt, widthFactors[i]);
            aisText->SetLocalTransformation(trScale);
        }


        // display and keep handle
        context->Display(aisText, Standard_False);
        native->ais2DShapes.push_back(aisText);
    }

    // after the loop
    context->UpdateCurrentViewer();
    view->Redraw();
}
System::String^ TextDrawer::NormalizeText(System::String^ input)
{
    System::Text::StringBuilder^ sb = gcnew System::Text::StringBuilder(input->Length);

    for each (wchar_t ch in input)
    {
        // Full-width A-Z → ASCII
        if (ch >= 0xFF21 && ch <= 0xFF3A) sb->Append((wchar_t)(ch - 0xFF21 + 0x41));
        // Full-width a-z → ASCII
        else if (ch >= 0xFF41 && ch <= 0xFF5A) sb->Append((wchar_t)(ch - 0xFF41 + 0x61));
        // Full-width 0-9 → ASCII
        else if (ch >= 0xFF10 && ch <= 0xFF19) sb->Append((wchar_t)(ch - 0xFF10 + 0x30));
        // Full-width space → normal space
        else if (ch == 0x3000) sb->Append(L' ');

        // Half-width Katakana symbols
        else if (ch >= 0xFF61 && ch <= 0xFF65)
        {
            switch (ch)
            {
            case 0xFF61: sb->Append(L'。'); break; // ｡
            case 0xFF62: sb->Append(L'「'); break; // ｢
            case 0xFF63: sb->Append(L'」'); break; // ｣
            case 0xFF64: sb->Append(L'、'); break; // ､
            case 0xFF65: sb->Append(L'・'); break; // ･  ✅ Middle dot
            case 0x30FB: sb->Append(L'・'); break; // ･  ✅ Middle dot
            }
        }
        // Half-width Katakana characters U+FF66–U+FF9D → full-width Katakana
        else if (ch >= 0xFF66 && ch <= 0xFF9D)
        {
            wchar_t full = ch - 0xFF66 + 0x30A6; // adjust start if needed
            sb->Append(full);
        }
        else sb->Append(ch); // Kanji, ASCII, punctuation remain
    }

    return sb->ToString();
}

```
---
## 🍄LineDrawer.h
```cpp
#pragma once
#include <vcclr.h>
using namespace System;

namespace OCCBridge
{
    public ref class LineDrawer
    {
    public:
        static void DrawLine(IntPtr ctxPtr,
            double x1, double y1, double z1,
            double x2, double y2, double z2,
            int r, int g, int b, double transparency);

        static array<int>^ DrawLineBatch(
            IntPtr ctxPtr,
            array<double>^ x1, array<double>^ y1, array<double>^ z1,
            array<double>^ x2, array<double>^ y2, array<double>^ z2,
            array<System::String^>^ lineTypes,
            array<int>^ r, array<int>^ g, array<int>^ b,
            array<double>^ transparency);

        static System::IntPtr MakeLine(double x1, double y1, double z1, double x2, double y2, double z2);
    };
}

```
## 🍄LineDrawer.cpp
```cpp
#include "pch.h"
#include "NativeViewerHandle.h"

#include "LineDrawer.h"
#include <AIS_InteractiveContext.hxx>
#include <GC_MakeSegment.hxx>
#include <BRepBuilderAPI_MakeEdge.hxx>
#include <V3d_Viewer.hxx>
#include <V3d_View.hxx>

using namespace OCCBridge;

void LineDrawer::DrawLine(IntPtr ctxPtr,
    double x1, double y1, double z1,
    double x2, double y2, double z2,
    int r, int g, int b, double transparency)
{
    AIS_InteractiveContext* rawCtx = static_cast<AIS_InteractiveContext*>(ctxPtr.ToPointer());
    if (!rawCtx) return;

    Handle(AIS_InteractiveContext) ctx(rawCtx);

    if (x1 == x2 && y1 == y2 && z1 == z2) return;

    gp_Pnt p1(x1, y1, z1);
    gp_Pnt p2(x2, y2, z2);

    GC_MakeSegment seg(p1, p2);
    if (!seg.IsDone()) return;

    Handle(Geom_TrimmedCurve) line = seg.Value();
    Handle(AIS_Shape) aisLine = new AIS_Shape(BRepBuilderAPI_MakeEdge(line));

    ctx->Display(aisLine, Standard_False); // no immediate redraw
    ctx->SetColor(aisLine, Quantity_Color(r / 255.0, g / 255.0, b / 255.0, Quantity_TOC_RGB), Standard_False);
    ctx->SetTransparency(aisLine, transparency, Standard_False);
}

array<int>^ LineDrawer::DrawLineBatch(
    System::IntPtr ctxPtr,
    array<double>^ x1, array<double>^ y1, array<double>^ z1,
    array<double>^ x2, array<double>^ y2, array<double>^ z2,
    array<System::String^>^ lineTypes,
    array<int>^ r, array<int>^ g, array<int>^ b,
    array<double>^ transparency)
{
    if (ctxPtr == System::IntPtr::Zero)
        return gcnew array<int>(0);

    AIS_InteractiveContext* rawCtx =
        static_cast<AIS_InteractiveContext*>(ctxPtr.ToPointer());
    if (!rawCtx)
        return gcnew array<int>(0);

    Handle(AIS_InteractiveContext) ctx(rawCtx);

    int n = x1->Length;
    auto ids = gcnew array<int>(n);

    for (int i = 0; i < n; ++i)
    {
        gp_Pnt p1(x1[i], y1[i], z1[i]);
        gp_Pnt p2(x2[i], y2[i], z2[i]);
        if (p1.IsEqual(p2, 1e-9)) { ids[i] = 0; continue; }

        GC_MakeSegment seg(p1, p2);
        if (!seg.IsDone()) { ids[i] = 0; continue; }

        Handle(Geom_TrimmedCurve) geomLine = seg.Value();
        Handle(AIS_Shape) aisLine = new AIS_Shape(BRepBuilderAPI_MakeEdge(geomLine));
        aisLine->SetDisplayMode(AIS_WireFrame);

        // Map DXF linetype string to Aspect_TypeOfLine
        Aspect_TypeOfLine occType = Aspect_TOL_SOLID; // default
        if (lineTypes != nullptr && i < lineTypes->Length && lineTypes[i] != nullptr)
        {
            System::String^ s = lineTypes[i]->Trim()->ToUpperInvariant();
            if (s->IndexOf("DASH") >= 0)         occType = Aspect_TOL_DASH;
            else if (s->IndexOf("DASHED1") >= 0)     occType = Aspect_TOL_DASH;
            else if (s->IndexOf("DASHED2") >= 0)     occType = Aspect_TOL_DASH;
            else if (s->IndexOf("DOT") >= 0)     occType = Aspect_TOL_DOT;
            else if (s->IndexOf("CENTER") >= 0)  occType = Aspect_TOL_DOTDASH;
            else if (s->IndexOf("CENTER1") >= 0)  occType = Aspect_TOL_DOTDASH;
            else if (s->IndexOf("CENTER2") >= 0)  occType = Aspect_TOL_DOTDASH;
            else                                occType = Aspect_TOL_SOLID;
        }

        // Build per-line colour
        double dr = (r != nullptr && i < r->Length) ? (double)r[i] / 255.0 : 0.5;
        double dg = (g != nullptr && i < g->Length) ? (double)g[i] / 255.0 : 0.5;
        double db = (b != nullptr && i < b->Length) ? (double)b[i] / 255.0 : 0.5;
        Quantity_Color qcol(dr, dg, db, Quantity_TOC_RGB);

        // *** get current drawer or create new ***
        Handle(Prs3d_Drawer) drawer = aisLine->Attributes();


        // *** create new LineAspect with our colour + linetype ***
        Handle(Prs3d_LineAspect) lineAsp =
            new Prs3d_LineAspect(qcol, occType, 1.0);

        drawer->SetWireAspect(lineAsp);
        aisLine->SetAttributes(drawer);

        // Display, then still apply colour & transparency via context
        ctx->Display(aisLine, Standard_False);
        ctx->SetColor(aisLine, qcol, Standard_False);

        // restore aspect
        aisLine->Attributes()->SetLineAspect(lineAsp);
        ctx->Redisplay(aisLine, Standard_False);


        if (transparency != nullptr && i < transparency->Length)
            ctx->SetTransparency(aisLine, transparency[i], Standard_False);

        ids[i] = (int)aisLine.get(); // track pointer as ID
    }

    ctx->UpdateCurrentViewer();
    return ids;
}

System::IntPtr LineDrawer::MakeLine(double x1, double y1, double z1, double x2, double y2, double z2)
{
    gp_Pnt p1(x1, y1, z1), p2(x2, y2, z2);
    Handle(AIS_Shape) shape = new AIS_Shape(BRepBuilderAPI_MakeEdge(p1, p2));
    return System::IntPtr(shape.get());
}
```

---
## 🍄CircleDrawer.h
```cpp
#pragma once
#include <vcclr.h>
using namespace System;

namespace OCCBridge
{
    public ref class CircleDrawer
    {
    public:
        static void DrawCircle(IntPtr ctxPtr,
            double x, double y, double z,
            double radius,
            int r, int g, int b, double transparency);

        static array<int>^ DrawCircleBatch(
            IntPtr ctxPtr,
            array<double>^ x, array<double>^ y, array<double>^ z,
            array<double>^ radius,
            array<System::String^>^ lineTypes,
            array<int>^ r, array<int>^ g, array<int>^ b,
            array<double>^ transparency);

        static System::IntPtr MakeCircle(double cx, double cy, double cz, double radius);
    };
}

```
## 🍄CircleDrawer.cpp
```cpp
#include "pch.h"
#include "NativeViewerHandle.h"

#include "CircleDrawer.h"
#include <AIS_InteractiveContext.hxx>
#include <GC_MakeSegment.hxx>
#include <BRepBuilderAPI_MakeEdge.hxx>
#include <Geom_TrimmedCurve.hxx> // for trimmed curve
#include <Geom_Circle.hxx>
#include <V3d_Viewer.hxx>
#include <V3d_View.hxx>

using namespace OCCBridge;

void CircleDrawer::DrawCircle(IntPtr ctxPtr,
    double x, double y, double z,
    double radius,
    int r, int g, int b, double transparency)
{
    AIS_InteractiveContext* rawCtx = static_cast<AIS_InteractiveContext*>(ctxPtr.ToPointer());
    if (!rawCtx) return;

    Handle(AIS_InteractiveContext) ctx(rawCtx);

    gp_Ax2 ax2(gp_Pnt(x, y, z), gp::DZ());
    Handle(Geom_Circle) circle = new Geom_Circle(ax2, radius);
    Handle(AIS_Shape) aisCircle = new AIS_Shape(BRepBuilderAPI_MakeEdge(circle));

    ctx->Display(aisCircle, Standard_False);
    ctx->SetColor(aisCircle, Quantity_Color(r / 255.0, g / 255.0, b / 255.0, Quantity_TOC_RGB), Standard_False);
    ctx->SetTransparency(aisCircle, transparency, Standard_False);
}

array<int>^ CircleDrawer::DrawCircleBatch(
    System::IntPtr ctxPtr,
    array<double>^ x, array<double>^ y, array<double>^ z,
    array<double>^ radius,
    array<System::String^>^ lineTypes,      // DXF linetype names
    array<int>^ r, array<int>^ g, array<int>^ b,
    array<double>^ transparency)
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
        // Create circle
        gp_Ax2 ax2(gp_Pnt(x[i], y[i], z[i]), gp::DZ());
        Handle(Geom_Circle) geomCircle = new Geom_Circle(ax2, radius[i]);
        Handle(AIS_Shape) aisCircle = new AIS_Shape(BRepBuilderAPI_MakeEdge(geomCircle));
        aisCircle->SetDisplayMode(AIS_WireFrame);

        // Map DXF linetype string to Aspect_TypeOfLine
        Aspect_TypeOfLine occType = Aspect_TOL_SOLID; // default
        if (lineTypes != nullptr && i < lineTypes->Length && lineTypes[i] != nullptr)
        {
            System::String^ s = lineTypes[i]->Trim()->ToUpperInvariant();
            if (s->IndexOf("DASH") >= 0)        occType = Aspect_TOL_DASH;
            else if (s->IndexOf("DASHED1") >= 0) occType = Aspect_TOL_DASH;
            else if (s->IndexOf("DASHED2") >= 0) occType = Aspect_TOL_DASH;
            else if (s->IndexOf("DOT") >= 0)    occType = Aspect_TOL_DOT;
            else if (s->IndexOf("CENTER") >= 0) occType = Aspect_TOL_DOTDASH;
            else if (s->IndexOf("CENTER1") >= 0) occType = Aspect_TOL_DOTDASH;
            else if (s->IndexOf("CENTER2") >= 0) occType = Aspect_TOL_DOTDASH;
            else                                occType = Aspect_TOL_SOLID;
        }

        // Build per-circle color
        double dr = (r != nullptr && i < r->Length) ? (double)r[i] / 255.0 : 0.5;
        double dg = (g != nullptr && i < g->Length) ? (double)g[i] / 255.0 : 0.5;
        double db = (b != nullptr && i < b->Length) ? (double)b[i] / 255.0 : 0.5;
        Quantity_Color qcol(dr, dg, db, Quantity_TOC_RGB);

        // Get current drawer or create new
        Handle(Prs3d_Drawer) drawer = aisCircle->Attributes();
        if (drawer.IsNull()) drawer = new Prs3d_Drawer();

        // Create new LineAspect with color + linetype
        Handle(Prs3d_LineAspect) lineAsp = new Prs3d_LineAspect(qcol, occType, 1.0);
        drawer->SetWireAspect(lineAsp);
        aisCircle->SetAttributes(drawer);

        // Display and apply color & transparency
        ctx->Display(aisCircle, Standard_False);
        ctx->SetColor(aisCircle, qcol, Standard_False);
        if (transparency != nullptr && i < transparency->Length)
            ctx->SetTransparency(aisCircle, transparency[i], Standard_False);

        // Restore aspect and redisplay
        aisCircle->Attributes()->SetLineAspect(lineAsp);
        ctx->Redisplay(aisCircle, Standard_False);

        // Store ID
        ids[i] = (int)aisCircle.get();
    }

    ctx->UpdateCurrentViewer();
    return ids;
}

System::IntPtr CircleDrawer::MakeCircle(double cx, double cy, double cz, double radius)
{
    gp_Ax2 ax2(gp_Pnt(cx, cy, cz), gp::DZ());
    Handle(Geom_Circle) circle = new Geom_Circle(ax2, radius);
    Handle(AIS_Shape) shape = new AIS_Shape(BRepBuilderAPI_MakeEdge(circle));
    return System::IntPtr(shape.get());
}
```
---

## 🥔ShapeDrawer.cpp
```cpp
#include "pch.h"
#include "NativeViewerHandle.h"
#include "Utils.h"
#include "ShapeDrawer.h"
#include <WNT_Window.hxx>
#include <V3d_Viewer.hxx>
#include <V3d_View.hxx>
#include <BRepPrimAPI_MakeBox.hxx>
#include <BRepBuilderAPI_MakeEdge.hxx>
#include <BRepBuilderAPI_MakePolygon.hxx>
#include <BRepBuilderAPI_MakeFace.hxx>
#include <map>
#include <mutex>
#include <TopoDS_Shape.hxx>
#include <BRepTools.hxx>
#include <BRepAdaptor_Surface.hxx>
#include <TopExp.hxx>
#include <TopoDS.hxx>
#include <iostream>

using namespace OCCBridge;

// Thread-safe map for 3D boxes per viewer
static std::map<NativeViewerHandle*, Handle(AIS_Shape)> boxMap;
static std::mutex boxMapMutex;

// --------------------- 3D Box ---------------------
void ShapeDrawer::DrawBox(
    IntPtr viewerHandlePtr,
    double dx, double dy, double dz,
    int fr, int fg, int fb,              // face color
    double transparency,
    double edgeWidth,
    int er, int eg, int eb,             // edge color
    System::String^ edgeType)
{
    if (viewerHandlePtr == IntPtr::Zero) return;

    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull() || native->view.IsNull()) return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    // -----------------------------
    // 1️⃣ Remove previous box if exists
    // -----------------------------
    if (!native->box3D.IsNull())
    {
        context->Remove(native->box3D, Standard_True);
        native->box3D.Nullify();
    }

    // -----------------------------
    // 2️⃣ Create new box shape
    // -----------------------------
    TopoDS_Shape boxShape = BRepPrimAPI_MakeBox(dx, dy, dz).Shape();
    native->box3D = new AIS_Shape(boxShape);

    // -----------------------------
    // 3️⃣ Set face color and transparency
    // -----------------------------
    native->box3D->SetColor(Quantity_Color(fr / 255.0, fg / 255.0, fb / 255.0, Quantity_TOC_RGB));
    native->box3D->SetTransparency(transparency);

    // -----------------------------
    // 4️⃣ Set edge color and width and Style
    // -----------------------------
    // --- Convert System::String^ to std::string ---
    using namespace Runtime::InteropServices;
    IntPtr ansiStr = Marshal::StringToHGlobalAnsi(edgeType);
    std::string edgeTypeStr = static_cast<const char*>(ansiStr.ToPointer());
    Marshal::FreeHGlobal(ansiStr);

    Aspect_TypeOfLine lineStyle = GetLineStyle(edgeTypeStr);


    Handle(Prs3d_LineAspect) edgeAspect = new Prs3d_LineAspect(
        Quantity_Color(er / 255.0, eg / 255.0, eb / 255.0, Quantity_TOC_RGB),
        lineStyle,
        edgeWidth
    );

    native->box3D->Attributes()->SetFaceBoundaryDraw(Standard_True);
    native->box3D->Attributes()->SetFaceBoundaryAspect(edgeAspect);


    // -----------------------------
    // 6️⃣ Display the box
    // -----------------------------
    context->Display(native->box3D, Standard_True);
    context->UpdateCurrentViewer();
    view->Redraw();

    // -----------------------------
    // 7️⃣ Keep track in map for thread safety
    // -----------------------------
    std::lock_guard<std::mutex> lock(boxMapMutex);
    boxMap[native] = native->box3D;
}

// ----------------------- Wireframe/Shaded -----------------------
void ShapeDrawer::SetWireframe(IntPtr viewerHandlePtr)
{
    if (viewerHandlePtr == IntPtr::Zero) return;
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull()) return;

    Handle(AIS_Shape) box;
    { std::lock_guard<std::mutex> lock(boxMapMutex); auto it = boxMap.find(native); if (it == boxMap.end()) return; box = it->second; }

    native->context->SetDisplayMode(box, AIS_WireFrame, Standard_True);
    native->context->Update(box, Standard_True);
    native->view->Redraw();
}

void ShapeDrawer::SetShaded(IntPtr viewerHandlePtr)
{
    if (viewerHandlePtr == IntPtr::Zero) return;
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull()) return;

    Handle(AIS_Shape) box;
    { std::lock_guard<std::mutex> lock(boxMapMutex); auto it = boxMap.find(native); if (it == boxMap.end()) return; box = it->second; }

    native->context->SetMaterial(box, Graphic3d_NOM_PLASTIC, Standard_True);
    native->context->SetDisplayMode(box, AIS_Shaded, Standard_True);
    native->context->Update(box, Standard_True);
    native->view->Redraw();
}

void ShapeDrawer::RotateBoxAroundCenter(IntPtr viewerHandlePtr, double angleX, double angleY)
{
    if (viewerHandlePtr == IntPtr::Zero) return;
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->box3D.IsNull() || native->view.IsNull() || native->context.IsNull()) return;

    gp_Pnt center = GetShapeCenter(native->box3D->Shape());
    gp_Trsf trX; trX.SetRotation(gp_Ax1(center, gp_Dir(0, 1, 0)), angleX); native->box3D->SetLocalTransformation(trX);
    gp_Trsf trY; trY.SetRotation(gp_Ax1(center, gp_Dir(1, 0, 0)), angleY); native->box3D->SetLocalTransformation(trY);

    native->context->Update(native->box3D, Standard_True); native->view->Redraw();
}

void ShapeDrawer::ActivateFaceSelection(System::IntPtr viewerHandlePtr)
{
    if (viewerHandlePtr == IntPtr::Zero) return;
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull()) return;

    // Activate face selection mode
    native->context->Deactivate(); // clear any previous modes
    native->context->Activate(native->box3D, AIS_Shape::SelectionMode(TopAbs_FACE));

    // Make sure shape is displayed
    if (!native->context->IsDisplayed(native->box3D))
    {
        native->context->Display(native->box3D, Standard_True);
    }

    // Redraw so the selection is visually enabled
    if (!native->view.IsNull())
        native->view->Redraw();
}
void ShapeDrawer::UpdateSelection(IntPtr viewerHandlePtr, int x, int y)
{
    UpdateSelection(viewerHandlePtr, x, y, false); // delegate to full method
}
void ShapeDrawer::UpdateSelection(System::IntPtr viewerHandlePtr, int x, int y, bool isClick)
{
    if (viewerHandlePtr == IntPtr::Zero) return;
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull() || native->view.IsNull()) return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    // -----------------------------
    // 1️⃣ Move cursor for detection/highlight
    // -----------------------------
    context->MoveTo(x, y, view, Standard_True);

    // -----------------------------
    // 2️⃣ Debug: check detected object
    // -----------------------------
    if (context->HasDetected())
    {
        Handle(AIS_InteractiveObject) detIo = context->DetectedInteractive();
        TopoDS_Shape detShape = context->DetectedShape();

        std::cout << "[OCCBridge] UpdateSelection: HasDetected = true" << std::endl;
        std::cout << "[OCCBridge]   DetectedInteractive is null? " << (detIo.IsNull() ? 1 : 0) << std::endl;
        if (!detShape.IsNull())
        {
            std::cout << "[OCCBridge]   DetectedShape type = " << (int)detShape.ShapeType() << std::endl;
        }
        else
        {
            std::cout << "[OCCBridge]   DetectedShape is null" << std::endl;
        }
    }
    else
    {
        std::cout << "[OCCBridge] UpdateSelection: HasDetected = false" << std::endl;
    }

    // -----------------------------
    // 3️⃣ Commit selection if mouse click
    // -----------------------------
    if (isClick)
    {
        context->Select(Standard_True);

        int selCount = 0;
        for (context->InitSelected(); context->MoreSelected(); context->NextSelected())
        {
            ++selCount;
        }
        std::cout << "[OCCBridge] UpdateSelection: selected count = " << selCount << std::endl;
    }

    // -----------------------------
    // 4️⃣ Redraw the view
    // -----------------------------
    view->Redraw();
}

void ShapeDrawer::AlignViewToSelectedFace(System::IntPtr viewerHandlePtr)
{
    if (viewerHandlePtr == IntPtr::Zero) return;
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull() || native->view.IsNull()) return;

    // First try selected list
    native->context->InitSelected();
    if (native->context->MoreSelected())
    {
        std::cout << "[OCCBridge] AlignViewToSelectedFace: using SelectedShape()" << std::endl;

        TopoDS_Shape selShape = native->context->SelectedShape();
        if (!selShape.IsNull() && selShape.ShapeType() == TopAbs_FACE)
        {
            TopoDS_Face face = TopoDS::Face(selShape);

            // compute normal
            double u1, u2, v1, v2;
            BRepTools::UVBounds(face, u1, u2, v1, v2);
            double um = 0.5 * (u1 + u2);
            double vm = 0.5 * (v1 + v2);

            BRepAdaptor_Surface surf(face);
            gp_Pnt c;
            gp_Vec dU, dV;
            surf.D1(um, vm, c, dU, dV);
            gp_Vec nvec = dU.Crossed(dV);
            if (nvec.Magnitude() > Precision::Confusion())
            {
                gp_Dir normal(nvec);
                native->view->SetProj(normal.X(), normal.Y(), normal.Z());
                native->view->FitAll();
                native->view->Redraw();
                std::cout << "[OCCBridge] AlignViewToSelectedFace: aligned to selected face." << std::endl;
                return;
            }
        }
        std::cout << "[OCCBridge] AlignViewToSelectedFace: selected item not a face or normal compute failed." << std::endl;
    }
    else
    {
        std::cout << "[OCCBridge] AlignViewToSelectedFace: no selected items." << std::endl;
    }

    // Fallback: use the currently detected shape under cursor (if any)
    if (native->context->HasDetected())
    {
        std::cout << "[OCCBridge] AlignViewToSelectedFace: falling back to DetectedShape()" << std::endl;
        TopoDS_Shape detShape = native->context->DetectedShape();
        if (!detShape.IsNull() && detShape.ShapeType() == TopAbs_FACE)
        {
            TopoDS_Face face = TopoDS::Face(detShape);

            double u1, u2, v1, v2;
            BRepTools::UVBounds(face, u1, u2, v1, v2);
            double um = 0.5 * (u1 + u2);
            double vm = 0.5 * (v1 + v2);

            BRepAdaptor_Surface surf(face);
            gp_Pnt c;
            gp_Vec dU, dV;
            surf.D1(um, vm, c, dU, dV);
            gp_Vec nvec = dU.Crossed(dV);
            if (nvec.Magnitude() > Precision::Confusion())
            {
                gp_Dir normal(nvec);
                native->view->SetProj(normal.X(), normal.Y(), normal.Z());
                native->view->FitAll();
                native->view->Redraw();
                std::cout << "[OCCBridge] AlignViewToSelectedFace: aligned to detected face." << std::endl;
                return;
            }
        }
        std::cout << "[OCCBridge] AlignViewToSelectedFace: detected item not a face or normal compute failed." << std::endl;
    }
    else
    {
        std::cout << "[OCCBridge] AlignViewToSelectedFace: no detected shape to fallback on." << std::endl;
    }
}

// ----------------------- Clear -----------------------
void ShapeDrawer::ClearAllShapes(IntPtr viewerHandlePtr)
{
    if (viewerHandlePtr == IntPtr::Zero) return;
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull() || native->view.IsNull()) return;

    for (auto& shape : native->ais2DShapes) if (!shape.IsNull()) native->context->Remove(shape, Standard_False);
    native->ais2DShapes.clear();

    for (auto& label : native->aisLabels) if (!label.IsNull()) native->context->Remove(label, Standard_False);
    native->aisLabels.clear();

    if (!native->box3D.IsNull()) native->context->Remove(native->box3D, Standard_False);

    native->context->EraseAll(Standard_True);
    native->context->UpdateCurrentViewer(); native->view->Redraw();

    std::lock_guard<std::mutex> lock(boxMapMutex);
    boxMap.erase(native);
}

// ----------------------- 2D Box with Label -----------------------
void ShapeDrawer::Draw2DBoxWithLabel(
    System::IntPtr viewerHandlePtr,
    double x, double y, double width, double height,
    int fr, int fg, int fb, double fillAlpha,
    double edgeWidth,
    int er, int eg, int eb, double edgeAlpha,
    System::String^ labelText,
    int lr, int lg, int lb, double textAlpha,
    double fontHeight,
    System::String^ fontFamily,
    System::String^ edgeType)
{
    if (viewerHandlePtr == IntPtr::Zero) return;

    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull() || native->view.IsNull()) return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    if (width <= 0 || height <= 0) return;

    // Clamp alpha manually
    fillAlpha = (fillAlpha < 0.0) ? 0.0 : (fillAlpha > 1.0) ? 1.0 : fillAlpha;
    edgeAlpha = (edgeAlpha < 0.0) ? 0.0 : (edgeAlpha > 1.0) ? 1.0 : edgeAlpha;
    textAlpha = (textAlpha < 0.0) ? 0.0 : (textAlpha > 1.0) ? 1.0 : textAlpha;

    // 1️⃣ Rectangle geometry
    gp_Pnt p1(x, y, 0), p2(x + width, y, 0),
        p3(x + width, y + height, 0), p4(x, y + height, 0);

    BRepBuilderAPI_MakePolygon poly;
    poly.Add(p1); poly.Add(p2); poly.Add(p3); poly.Add(p4);
    poly.Close();
    TopoDS_Wire wire = poly.Wire();
    TopoDS_Face face = BRepBuilderAPI_MakeFace(wire);

    // 2️⃣ Filled face
    Handle(AIS_Shape) aisFace = new AIS_Shape(face);
    aisFace->SetColor(Quantity_Color(fr / 255.0, fg / 255.0, fb / 255.0, Quantity_TOC_RGB));
    aisFace->SetTransparency(fillAlpha);
    aisFace->SetDisplayMode(AIS_Shaded);
    aisFace->Attributes()->SetFaceBoundaryDraw(Standard_False);



    // Convert System::String^ to std::string
    using namespace Runtime::InteropServices;
    IntPtr ansiStr = Marshal::StringToHGlobalAnsi(edgeType);
    std::string edgeTypeStr = static_cast<const char*>(ansiStr.ToPointer());
    Marshal::FreeHGlobal(ansiStr);

    // Apply line style
    Aspect_TypeOfLine lineStyle = GetLineStyle(edgeTypeStr);


    // 3️⃣ Edge wire
    Handle(AIS_Shape) aisWire = new AIS_Shape(wire);
    aisWire->SetColor(Quantity_Color(er / 255.0, eg / 255.0, eb / 255.0, Quantity_TOC_RGB));
    aisWire->SetTransparency(edgeAlpha);
    aisWire->SetWidth(edgeWidth);
    aisWire->SetDisplayMode(AIS_WireFrame);

    // Apply edge type properly
    Handle(Prs3d_Drawer) drawer = aisWire->Attributes();
    Handle(Prs3d_LineAspect) lineAspect = new Prs3d_LineAspect(
        Quantity_Color(er / 255.0, eg / 255.0, eb / 255.0, Quantity_TOC_RGB),
        lineStyle,
        edgeWidth
    );
    drawer->SetWireAspect(lineAspect);

    // 4️⃣ Label
    double charFactor = 0.15;
    double textWidth = fontHeight * labelText->Length * charFactor;
    double textHeight = fontHeight;
    double verticalOffset = fontHeight * 0.3;

    gp_Pnt labelPos(
        x + width * 0.5 - textWidth * 0.5,
        y + height * 0.5 - textHeight * 0.5 + verticalOffset,
        0.01
    );

    Handle(AIS_TextLabel) textLabel = new AIS_TextLabel();
    textLabel->SetPosition(labelPos);

    pin_ptr<const wchar_t> wch = PtrToStringChars(labelText);
    textLabel->SetText(TCollection_ExtendedString(wch));
    textLabel->SetColor(Quantity_Color(lr / 255.0, lg / 255.0, lb / 255.0, Quantity_TOC_RGB));
    textLabel->SetTransparency(textAlpha);
    if (fontHeight > 0) textLabel->SetHeight(fontHeight);
    if (fontFamily != nullptr && fontFamily->Length > 0)
    {
        using namespace Runtime::InteropServices;
        IntPtr ansiStr = Marshal::StringToHGlobalAnsi(fontFamily);
        const char* fontCStr = static_cast<const char*>(ansiStr.ToPointer());
        textLabel->SetFont(fontCStr);
        Marshal::FreeHGlobal(ansiStr);
    }


    // 5️⃣ Display
    context->Display(aisFace, Standard_False);
    context->Display(aisWire, Standard_False);
    context->Display(textLabel, Standard_False);

    // Keep handles alive
    native->ais2DShapes.push_back(aisFace);
    native->ais2DShapes.push_back(aisWire);
    native->aisLabels.push_back(textLabel);

    context->UpdateCurrentViewer();
    view->Redraw();
}

void ShapeDrawer::ResetView(IntPtr viewerHandlePtr)
{
    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;
    native->context->UpdateCurrentViewer();
    native->view->Redraw();
}

static double ComputeModelTextHeight(const Handle(V3d_View)& view, double pixelHeight)
{
    if (view.IsNull() || pixelHeight <= 0.0) return 1.0;

    // Get view scale (1.0 default; >1 zoom out)
    double scale = view->Scale();

    // We want the text height in model units so that it appears constant
    // in model space, like a line does. That means inversely scale by view->Scale().
    return pixelHeight / scale;
}
```
## 🥔ShapeDrawer.h
```cpp
#pragma once
#include <vcclr.h>

using namespace System;

namespace OCCBridge {

    public ref class ShapeDrawer
    {
    public:
        // ---------------- 3D Box ----------------
        static void DrawBox(
            IntPtr viewerHandlePtr,
            double dx, double dy, double dz,
            int r, int g, int b,
            double transparency,
            double edgeWidth,
            int er, int eg, int eb, System::String^ edgeType);

        static void RotateBoxAroundCenter(IntPtr viewerHandlePtr, double angleX, double angleY);
        static void SetWireframe(IntPtr viewerHandlePtr);
        static void SetShaded(IntPtr viewerHandlePtr);
        // ------------------ Clear ------------------
        static void ClearAllShapes(IntPtr viewerHandlePtr);

        // ------------------ 2D Box & Label ------------------
        static void Draw2DBoxWithLabel(
            IntPtr viewerHandlePtr,
            double x, double y, double width, double height,
            int fr, int fg, int fb, double fillAlpha,   // <-- fixed here
            double edgeWidth, int er, int eg, int eb, double edgeAlpha,
            System::String^ labelText, int lr, int lg, int lb, double textAlpha,
            double fontHeight, System::String^ fontFamily, System::String^ edgeType);

        static void ActivateFaceSelection(System::IntPtr viewerHandlePtr);
        static void AlignViewToSelectedFace(System::IntPtr viewerHandlePtr);

        static void UpdateSelection(IntPtr viewerHandlePtr, int x, int y);
        static void UpdateSelection(IntPtr viewerHandlePtr, int x, int y, bool isClick);
        
        static void ResetView(IntPtr viewerHandlePtr);

    };
}

```

---
## 🍄PointDrawer.h
```cpp
#pragma once
#include <vcclr.h>
using namespace System;

namespace OCCBridge
{
    public ref class PointDrawer
    {
    public:
        // Draw a single point
        static void DrawPoint(
            IntPtr ctxPtr,
            double x, double y, double z,
            int r, int g, int b, double transparency);

        // Draw multiple points in batch
        static array<int>^ DrawPointBatch(
            IntPtr ctxPtr,
            array<double>^ x,
            array<double>^ y,
            array<double>^ z,
            array<int>^ r,
            array<int>^ g,
            array<int>^ b,
            array<double>^ transparency);

        // Create a point and return pointer (IntPtr)
        static System::IntPtr MakePoint(double x, double y, double z);
    };
}

```
## 🍄PointDrawer.cpp
```cpp
#include "pch.h"
#include "NativeViewerHandle.h"
#include "PointDrawer.h"

#include <AIS_InteractiveContext.hxx>
#include <AIS_Point.hxx>
#include <Geom_CartesianPoint.hxx> // Use Geom_CartesianPoint instead of Geom_Point
#include <V3d_Viewer.hxx>
#include <V3d_View.hxx>

using namespace OCCBridge;

void PointDrawer::DrawPoint(
    IntPtr ctxPtr,
    double x, double y, double z,
    int r, int g, int b, double transparency)
{
    if (ctxPtr == IntPtr::Zero) return;

    AIS_InteractiveContext* rawCtx = static_cast<AIS_InteractiveContext*>(ctxPtr.ToPointer());
    if (!rawCtx) return;

    Handle(AIS_InteractiveContext) ctx(rawCtx);

    gp_Pnt p(x, y, z);
    Handle(Geom_CartesianPoint) geomPoint = new Geom_CartesianPoint(p);
    Handle(AIS_Point) aisPoint = new AIS_Point(geomPoint);

    aisPoint->SetWidth(4.0); // optional: make point visible

    Quantity_Color qcol(r / 255.0, g / 255.0, b / 255.0, Quantity_TOC_RGB);
    ctx->SetColor(aisPoint, qcol, Standard_False);
    ctx->SetTransparency(aisPoint, transparency, Standard_False);
    ctx->Display(aisPoint, Standard_False);

    ctx->UpdateCurrentViewer();
}

array<int>^ PointDrawer::DrawPointBatch(
    IntPtr ctxPtr,
    array<double>^ x,
    array<double>^ y,
    array<double>^ z,
    array<int>^ r,
    array<int>^ g,
    array<int>^ b,
    array<double>^ transparency)
{
    if (ctxPtr == IntPtr::Zero) return gcnew array<int>(0);

    AIS_InteractiveContext* rawCtx = static_cast<AIS_InteractiveContext*>(ctxPtr.ToPointer());
    if (!rawCtx) return gcnew array<int>(0);

    Handle(AIS_InteractiveContext) ctx(rawCtx);

    int n = x->Length;
    auto ids = gcnew array<int>(n);

    for (int i = 0; i < n; ++i)
    {
        gp_Pnt p(x[i], y[i], z[i]);
        Handle(Geom_CartesianPoint) geomPoint = new Geom_CartesianPoint(p);
        Handle(AIS_Point) aisPoint = new AIS_Point(geomPoint);

        aisPoint->SetWidth(4.0);

        double dr = (r != nullptr && i < r->Length) ? r[i] / 255.0 : 0.5;
        double dg = (g != nullptr && i < g->Length) ? g[i] / 255.0 : 0.5;
        double db = (b != nullptr && i < b->Length) ? b[i] / 255.0 : 0.5;
        Quantity_Color qcol(dr, dg, db, Quantity_TOC_RGB);

        ctx->SetColor(aisPoint, qcol, Standard_False);

        if (transparency != nullptr && i < transparency->Length)
            ctx->SetTransparency(aisPoint, transparency[i], Standard_False);

        ctx->Display(aisPoint, Standard_False);
        ids[i] = (int)aisPoint.get();
    }

    ctx->UpdateCurrentViewer();
    return ids;
}

System::IntPtr PointDrawer::MakePoint(double x, double y, double z)
{
    gp_Pnt p(x, y, z);
    Handle(Geom_CartesianPoint) geomPoint = new Geom_CartesianPoint(p);
    Handle(AIS_Point) aisPoint = new AIS_Point(geomPoint);
    aisPoint->SetWidth(4.0);
    return System::IntPtr(aisPoint.get());
}

```

---

# 🥔ReadDxfForm.cs
```csharp
using DXFReader.Core.Header;
using Fw.CADDrawing;
using Fw.Data;
using Fw.Data.Shape;
using Fw.Models;
using Fw.StaticMenu.DynamicMenuItem.ViewModels;
using Fw.Workspace.ShapeDisplay.Document;
using OCCBridge;
using System.Globalization;
using System.IO;
using System.Linq.Expressions;
using System.Timers;
using System.Windows.Shapes;
using static Fw.Helpers.MouseInteraction;
using static OCCBridge.MouseHandler;
using static OCCBridge.ShapeDrawer;
using static OCCBridge.TextDrawer;
using static OCCBridge.LineDrawer;
using static OCCBridge.ViewerManager;
using Application = System.Windows.Application;

namespace Fw.Workspace.ShapeDisplay.Forms
{
    partial class ReadDxfForm
    {
        public Panel HostPanel { get; }

        public ReadDxfForm(FwData fwData, MainWindowViewModel vm)
        {
            HostPanel = new Panel
            {
                Dock = DockStyle.Fill,
                BorderStyle = BorderStyle.None
            };

            // wait for handle before creating viewer
            HostPanel.HandleCreated += (s, e) => InitializeViewer();
        }

        #region Countdown Overlay
        private Panel loadingOverlay;
        private Label countdownLabel;
        private System.Windows.Forms.Timer countdownTimer;
        private int countdownValue;

        private void InitializeCountdownOverlay()
        {
            if (HostPanel == null) return;

            // Overlay panel
            loadingOverlay = new Panel
            {
                BackColor = Color.Black,
                Dock = DockStyle.Fill,
                Visible = false
            };

            // Label to show countdown number
            countdownLabel = new Label
            {
                AutoSize = false,
                TextAlign = ContentAlignment.MiddleCenter,
                Font = new Font("Arial", 36, FontStyle.Bold),
                ForeColor = Color.White,
                Dock = DockStyle.Fill,
                Text = "読み込み中．．．"
            };

            loadingOverlay.Controls.Add(countdownLabel);
            HostPanel.Controls.Add(loadingOverlay);
            loadingOverlay.BringToFront();

            // Timer
            //countdownTimer = new System.Windows.Forms.Timer
            //{
            //    Interval = 1000 // 1 second
            //};
            //countdownTimer.Tick += CountdownTimer_Tick;
        }

        private void CountdownTimer_Tick(object? sender, EventArgs e)
        {
            if (countdownValue > 0)
            {
                countdownValue--;
                countdownLabel.Text = countdownValue.ToString();
            }
            else
            {
                countdownTimer.Stop();
                loadingOverlay.Visible = false;
            }
        }

        // Call this to start countdown
        private void StartCountdown(int seconds)
        {
            if (loadingOverlay == null) InitializeCountdownOverlay();

            countdownValue = seconds;
            //countdownLabel.Text = countdownValue.ToString();
            loadingOverlay.Visible = true;
            //countdownTimer.Start();
        }
        #endregion

        public void InitializeViewer()
        {
            if (viewer != null) return; 

            var handle = HostPanel.Handle;
            var width = Math.Max(HostPanel.Width, 1);
            var height = Math.Max(HostPanel.Height, 1);

            viewer = ViewerManager.CreateViewer(handle, width, height);
        }

        #region DXF Helper
        EnvViewModel<EnvSousahouhouModel> viewModelSousahouhou;
        public ViewerHandle viewer { get; private set; }

        public void SetViewer(ViewerHandle viewerHandle)
        {
            viewer = viewerHandle;
        }

        // ----- Parser that returns line & circle lists -----
        private (
         List<(double x, double y, int color)> points, 
         List<(double x1, double y1, double x2, double y2, int color, string linetype)> lines,
         List<(double cx, double cy, double r, int color, string linetype)> circles,
         List<(double x, double y, string value, double height, double rotation, int color)> texts)
        ParseDxfEntities(string filePath)
        {
            var pointsList = new List<(double, double, int)>();
            var linesList = new List<(double, double, double, double, int, string)>();
            var circlesList = new List<(double, double, double, int, string)>();
            var textsList = new List<(double, double, string, double, double, int)>();

            using var sr = new StreamReader(filePath);
            bool inEntities = false;
            string? pushCode = null;
            string? pushValue = null;

            while (true)
            {
                string? code, value;
                if (pushCode != null)
                {
                    code = pushCode; value = pushValue;
                    pushCode = pushValue = null;
                }
                else
                {
                    code = sr.ReadLine();
                    value = sr.ReadLine();
                    if (code == null || value == null) break;
                    code = code.Trim();
                    value = value.Trim();
                }

                if (!inEntities)
                {
                    if (code == "0" && value.Equals("SECTION", StringComparison.OrdinalIgnoreCase))
                    {
                        string? code2 = sr.ReadLine();
                        string? value2 = sr.ReadLine();
                        if (code2 == null || value2 == null) break;
                        code2 = code2.Trim(); value2 = value2.Trim();
                        if (code2 == "2" && value2.Equals("ENTITIES", StringComparison.OrdinalIgnoreCase))
                            inEntities = true;
                    }
                    continue;
                }

                if (code == "0")
                {
                    var entity = value.ToUpperInvariant();
                    if (entity == "ENDSEC") break;

                    double x1 = 0, y1 = 0, x2 = 0, y2 = 0;
                    double cx = 0, cy = 0, r = 0;
                    double tx = 0, ty = 0, height = 0, rotation = 0;
                    string textValue = "";
                    double px = 0, py = 0;
                    int color = 7;
                    string linetype = "CONTINUOUS"; // DXFデフォルト線種

                    bool isPoint = entity == "POINT";
                    bool isLine = entity == "LINE";
                    bool isCircle = entity == "CIRCLE";
                    bool isText = entity == "TEXT";

                    while (true)
                    {
                        string? c = sr.ReadLine();
                        string? v = sr.ReadLine();
                        if (c == null || v == null) break;
                        c = c.Trim(); v = v.Trim();
                        if (c == "0") { pushCode = c; pushValue = v; break; }

                        if (isPoint)
                        {
                            switch (c)
                            {
                                case "10": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out px); break;
                                case "20": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out py); break;
                                case "62": int.TryParse(v, out color); break;
                            }
                        }
                        else if (isLine)
                        {
                            switch (c)
                            {
                                case "10": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out x1); break;
                                case "20": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out y1); break;
                                case "11": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out x2); break;
                                case "21": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out y2); break;
                                case "62": int.TryParse(v, out color); break;
                                case "6": linetype = v; break; // DXFの線種コード
                            }
                        }
                        else if (isCircle)
                        {
                            switch (c)
                            {
                                case "10": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out cx); break;
                                case "20": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out cy); break;
                                case "40": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out r); break;
                                case "62": int.TryParse(v, out color); break;
                            }
                        }
                        else if (isText)
                        {
                            switch (c)
                            {
                                case "10": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out tx); break;
                                case "20": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out ty); break;
                                case "1": textValue = v; break;
                                case "40": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out height); break;
                                case "50": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out rotation); break;
                                case "62": int.TryParse(v, out color); break;
                            }
                        }
                    }

                    if (isPoint) pointsList.Add((px, py, color));
                    if (isLine) linesList.Add((x1, y1, x2, y2, color, linetype));
                    if (isCircle) circlesList.Add((cx, cy, r, color, linetype));
                    if (isText) textsList.Add((tx, ty, textValue, height, rotation, color));
                }
            }

            return (pointsList, linesList, circlesList, textsList);
        }

        // ----- Color mapper -----
        private static (byte r, byte g, byte b) AcadColorToRgb(int index)
        {
            return index switch
            {
                1 => (255, 0, 0),
                2 => (255, 255, 0),
                3 => (0, 255, 0),
                4 => (0, 255, 255),
                5 => (0, 0, 255),
                6 => (255, 0, 255),
                7 => (128, 128, 128),
                _ => (128, 128, 128)
            };
        }

        // ----- Read file off UI thread & batch draw -----
        public async Task Load_DXF(string filePath)
        {
            if (viewer == null) return; // viewer not ready yet

            if (string.IsNullOrEmpty(filePath) || !File.Exists(filePath)) return;

            try
            {
                StartCountdown(60);

                // parse on background thread
                var (pointsList, linesList, circlesList, textsListRaw) = await Task.Run(() => ParseDxfEntities(filePath));

                // make sure viewer is present
                if (viewer == null || viewer.NativeHandle == IntPtr.Zero) return;

                // Clear existing shapes
                if (viewer?.NativeHandle != IntPtr.Zero)
                    ClearAllShapes(viewer.NativeHandle);

                _dxfShapeDict.Clear(); // <— clear previous IDs

                const int batchSize = 5000;

                var pointBatch = new List<(double x, double y, int color)>(batchSize);
                foreach (var pt in pointsList)
                {
                    pointBatch.Add(pt);
                    if (pointBatch.Count >= batchSize)
                    {
                        await DrawPointBatch(pointBatch);
                        pointBatch.Clear();
                        await Task.Yield();
                    }
                }
                if (pointBatch.Count > 0) await DrawPointBatch(pointBatch);

                // Draw lines in batches
                var lineBatch = new List<(double x1, double y1, double x2, double y2, int color, string lineType)>(batchSize);
                foreach (var line in linesList)
                {
                    lineBatch.Add(line);
                    if (lineBatch.Count >= batchSize)
                    {
                        await DrawLineBatch(lineBatch);
                        lineBatch.Clear();
                        await Task.Yield();
                    }
                }
                if (lineBatch.Count > 0) await DrawLineBatch(lineBatch);

                // 5️⃣ Draw circles in batches
                var circleBatch = new List<(double cx, double cy, double r, int color, string lineType)>(batchSize);
                foreach (var circle in circlesList)
                {
                    circleBatch.Add(circle);
                    if (circleBatch.Count >= batchSize)
                    {
                        await DrawCircleBatch(circleBatch);
                        circleBatch.Clear();
                        await Task.Yield();
                    }
                }
                if (circleBatch.Count > 0) await DrawCircleBatch(circleBatch);

                // --- Prepare Texts for DrawTextBatch ---
                if (textsListRaw != null && textsListRaw.Count > 0 && viewer?.NativeHandle != IntPtr.Zero)
                {
                    int n = textsListRaw.Count;

                    double[] x = textsListRaw.Select(t => t.x).ToArray();
                    double[] y = textsListRaw.Select(t => t.y).ToArray();
                    double[] z = new double[n]; // 2D DXF, Z = 0
                    /********** make sure the source file of DXF was save as UTF-8 *****/
                    string[] textVals = textsListRaw.Select(t => t.value ?? "").ToArray();

                    // Clamp text height to safe range (OCCT friendly)
                    //double[] heights = textsListRaw.Select(t => Math.Min(Math.Max(t.height, 4.0), 20.0)).ToArray();
                    double[] heights = textsListRaw.Select(t => t.height).ToArray();
                    double[] rotations = textsListRaw.Select(t => t.rotation).ToArray();

                    // Default width factor = 1.0
                    double[] widthFactors = Enumerable.Repeat(1.0, n).ToArray();

                    // DXF color index -> RGB (simple mapping)
                    var rgbList = textsListRaw.Select(t => AcadColorToRgb(t.color)).ToArray();
                    int[] r = rgbList.Select(c => (int)c.r).ToArray();
                    int[] g = rgbList.Select(c => (int)c.g).ToArray();
                    int[] b = rgbList.Select(c => (int)c.b).ToArray();

                    double[] transparency = new double[n]; // opaque

                    DrawTextBatch(
                        viewer.NativeHandle,
                        x, y, z,
                        textVals,
                        heights,
                        rotations,
                        widthFactors,
                        r, g, b,
                        transparency,
                        1.0 // scene scale
                    );
                }

                if (viewer?.ViewPtr != IntPtr.Zero)
                {
                    // Make sure FitAll runs on UI thread and after host layout
                    await Application.Current.Dispatcher.InvokeAsync(async () =>
                    {
                        ResizeViewer(viewer.NativeHandle, this.Width, this.Height);

                        // ✅ reset camera to +Z, no twist, fit all
                        OCCBridge.ViewHelper.ResetView(viewer.ViewPtr);

                        SetShaded(viewer.NativeHandle);

                        var title = (string)Application.Current.Resources["str_sousahouhou"];
                        viewModelSousahouhou = new EnvViewModel<EnvSousahouhouModel>(title);
                        var data = await viewModelSousahouhou.LoadModelAsync((Expression<Func<EnvSousahouhouModel, bool>>)(x => x.Title == title));
                        if (data is null) return;
                        Attach(HostPanel, viewer, data.First());
                    });

                }
            }
            finally
            {
                loadingOverlay.Visible = false;
                ShapeDrawer.ResetView(viewer.NativeHandle);
            }
        }

        private async Task DrawPointBatch(List<(double x, double y, int color)> batch)
        {
            if (batch == null || batch.Count == 0 || viewer?.ContextPtr == IntPtr.Zero)
                return;

            int n = batch.Count;
            double[] xArr = batch.Select(p => p.x).ToArray();
            double[] yArr = batch.Select(p => p.y).ToArray();
            double[] zArr = new double[n]; // 2D, so Z=0

            var rgb = batch.Select(p => AcadColorToRgb(p.color)).ToArray();
            int[] rArr = rgb.Select(c => (int)c.r).ToArray();
            int[] gArr = rgb.Select(c => (int)c.g).ToArray();
            int[] bArr = rgb.Select(c => (int)c.b).ToArray();
            double[] tArr = new double[n]; // no transparency

            var ids = PointDrawer.DrawPointBatch(
                viewer.ContextPtr,
                xArr, yArr, zArr,
                rArr, gArr, bArr,
                tArr);

            for (int i = 0; i < ids.Length; i++)
                _dxfShapeDict[ids[i]] = new { Type = "Point", Data = batch[i] };
        }


        private async Task DrawLineBatch(List<(double x1, double y1, double x2, double y2, int color, string lineType)> batch)
        {
            if (batch == null || batch.Count == 0 || viewer?.ContextPtr == IntPtr.Zero)
                return;

            int n = batch.Count;
            double[] x1Arr = batch.Select(b => b.x1).ToArray();
            double[] y1Arr = batch.Select(b => b.y1).ToArray();
            double[] z1Arr = new double[n];
            double[] x2Arr = batch.Select(b => b.x2).ToArray();
            double[] y2Arr = batch.Select(b => b.y2).ToArray();
            double[] z2Arr = new double[n];
            int[] rArr = batch.Select(b => (int)AcadColorToRgb(b.color).r).ToArray();
            int[] gArr = batch.Select(b => (int)AcadColorToRgb(b.color).g).ToArray();
            int[] bArr = batch.Select(b => (int)AcadColorToRgb(b.color).b).ToArray();
            double[] tArr = new double[n];

            string[] lineTypeArr = batch.Select(b => b.lineType ?? "CONTINUOUS").ToArray();

            var ids = LineDrawer.DrawLineBatch(
                viewer.ContextPtr,
                x1Arr, y1Arr, z1Arr,
                x2Arr, y2Arr, z2Arr,
                lineTypeArr,
                rArr, gArr, bArr, tArr);
            for (int i = 0; i < ids.Length; i++)
                _dxfShapeDict[ids[i]] = new { Type = "Line", Data = batch[i] };

        }

        private async Task DrawCircleBatch(List<(double cx, double cy, double r, int color, string lineType)> batch)
        {
            if (batch == null || batch.Count == 0 || viewer?.ContextPtr == IntPtr.Zero)
                return;

            int n = batch.Count;
            double[] xArr = batch.Select(c => c.cx).ToArray();
            double[] yArr = batch.Select(c => c.cy).ToArray();
            double[] zArr = new double[n];
            double[] rArr = batch.Select(c => c.r).ToArray();
            int[] cR = batch.Select(c => (int)AcadColorToRgb(c.color).r).ToArray();
            int[] cG = batch.Select(c => (int)AcadColorToRgb(c.color).g).ToArray();
            int[] cB = batch.Select(c => (int)AcadColorToRgb(c.color).b).ToArray();
            double[] tArr = new double[n];

            string[] lineTypeArr = batch.Select(b => b.lineType ?? "CONTINUOUS").ToArray();

            var ids = CircleDrawer.DrawCircleBatch(
                viewer.ContextPtr,
                xArr, yArr, zArr,
                rArr,
                lineTypeArr,
                cR, cG, cB, tArr);
            for (int i = 0; i < ids.Length; i++)
                _dxfShapeDict[ids[i]] = new { Type = "Circle", Data = batch[i] };

        }
        #endregion

        #region Give DXF entity an ID
        private readonly Dictionary<int, object> _dxfShapeDict = new();
        private int _nextShapeId = 1; // incremental unique ID for each shape


        #endregion

    }
}
```