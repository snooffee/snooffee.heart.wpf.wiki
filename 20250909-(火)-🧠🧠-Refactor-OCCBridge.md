# 🥔Before Refactor
```cpp
#pragma once

#include <vcclr.h>

using namespace System;

namespace OCCBridge {

    public enum class MouseAction
    {
        None = 0,
        Rotate = 1,
        Pan = 2,
        Zoom = 3
    };

    public ref class MouseControlSettings
    {
    public:
        MouseAction LeftButtonAction;
        MouseAction MiddleButtonAction;
        MouseAction RightButtonAction;
        MouseAction WheelScrollAction;

        MouseControlSettings()
        {
            LeftButtonAction = MouseAction::Rotate;
            MiddleButtonAction = MouseAction::Pan;
            RightButtonAction = MouseAction::None;
            WheelScrollAction = MouseAction::Zoom;
        }
    };


    // Managed handle to store pointers to native OCCT objects
    public ref class ViewerHandle
    {
    public:
        IntPtr ViewPtr;     // V3d_View*
        IntPtr ContextPtr;  // AIS_InteractiveContext*
        IntPtr NativeHandle; // NativeViewerHandle*
    };

    public ref class Potato
    {
    public:
        // ------------------ Viewer ------------------
        static ViewerHandle^ CreateViewer(IntPtr hwnd, int width, int height);
        static void ResizeViewer(IntPtr viewerHandlePtr, int width, int height);
        static void FitAll(IntPtr viewPtr);
        static void UpdateView(IntPtr viewerHandlePtr, bool isDisposing);
        static void SetBackgroundColor(IntPtr viewPtr, int r, int g, int b);

        // ------------------ 3D Box ------------------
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

        // ------------------ Axis Triad ------------------
        static void ShowAxisTriad(IntPtr viewerHandlePtr);
        static void HideAxisTriad(IntPtr viewerHandlePtr);

        // ------------------ Camera / Mouse ------------------
        static void StartRotation(IntPtr viewPtr, int x, int y);
        static void Rotate(IntPtr viewPtr, int x, int y);
        static void Pan(IntPtr viewPtr, int dx, int dy);
        static void Zoom(IntPtr viewPtr, double factor);
        static void ZoomAt(IntPtr viewPtr, int x, int y, double factor);

        // ------------------ 2D Box & Label ------------------
        static void Draw2DBoxWithLabel(
            IntPtr viewerHandlePtr,
            double x, double y, double width, double height,
            int fr, int fg, int fb, double fillAlpha,   // <-- fixed here
            double edgeWidth, int er, int eg, int eb, double edgeAlpha,
            System::String^ labelText, int lr, int lg, int lb, double textAlpha,
            double fontHeight, System::String^ fontFamily, System::String^ edgeType);


        // ------------------ Clear ------------------
        static void ClearAllShapes(IntPtr viewerHandlePtr);
        static void DisposeViewer(IntPtr viewerHandlePtr);

        static void SetMouseControlSettings(IntPtr viewerHandlePtr, MouseControlSettings^ settings);
        
        static void OnMouseDown(IntPtr viewerHandlePtr, int x, int y);
        static void OnMouseMove(IntPtr viewerHandlePtr, int x, int y);
        static void OnMouseUp(IntPtr viewerHandlePtr, int x, int y);

    };
}

```
```cpp
#include "pch.h"
#include "OCCBridge.h"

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

using namespace OCCBridge;

// ----------------------- NativeViewerHandle -----------------------
struct NativeViewerHandle {
    Handle(V3d_View) view;
    Handle(AIS_InteractiveContext) context;

    Handle(AIS_Shape) box3D;
    Handle(AIS_Shape) axisX, axisY, axisZ;

    std::vector<Handle(AIS_Shape)> ais2DShapes;
    std::vector<Handle(AIS_TextLabel)> aisLabels;

    // just store plain enums instead of managed class
    int leftButtonAction;
    int middleButtonAction;
    int rightButtonAction;
    int wheelScrollAction;

    bool isSelecting = false;
    gp_Pnt2d selectStart;  // screen start
    gp_Pnt2d selectEnd;    // screen end

};

Aspect_TypeOfLine GetLineStyle(const std::string& edgeTypeStr)
{
    static const std::unordered_map<std::string, Aspect_TypeOfLine> styleMap = {
        { "実線",    Aspect_TOL_SOLID },
        { "点線1",   Aspect_TOL_DOT },
        { "点線2",   Aspect_TOL_DASH },
        { "点線3",   Aspect_TOL_DASH },
        { "一点鎖1", Aspect_TOL_DOTDASH },
        { "一点鎖2", Aspect_TOL_DOTDASH },
        { "二点鎖1", Aspect_TOL_DOTDASH },
        { "二点鎖2", Aspect_TOL_DOTDASH },
        { "補助線",  Aspect_TOL_DOT }
    };

    // ランダム線 → 固定で SOLID
    if (edgeTypeStr.rfind("ランダム線", 0) == 0)
        return Aspect_TOL_SOLID;

    auto it = styleMap.find(edgeTypeStr);
    if (it != styleMap.end())
        return it->second;

    return Aspect_TOL_SOLID; // default fallback
}



// Thread-safe map for 3D boxes per viewer
static std::map<NativeViewerHandle*, Handle(AIS_Shape)> boxMap;
static std::mutex boxMapMutex;

// ----------------------- Viewer Creation -----------------------
ViewerHandle^ Potato::CreateViewer(IntPtr hwnd, int width, int height)
{
    Handle(Aspect_DisplayConnection) displayConnection = new Aspect_DisplayConnection();
    Handle(OpenGl_GraphicDriver) driver = new OpenGl_GraphicDriver(displayConnection);
    Handle(V3d_Viewer) viewer = new V3d_Viewer(driver);
    viewer->SetDefaultLights();
    viewer->SetLightOn();

    Handle(V3d_View) view = viewer->CreateView();
    Handle(WNT_Window) window = new WNT_Window((HWND)hwnd.ToPointer());
    view->SetWindow(window);
    if (!window->IsMapped()) window->Map();

    Handle(AIS_InteractiveContext) context = new AIS_InteractiveContext(viewer);
    view->SetBackgroundColor(Quantity_NOC_BLACK);
    view->MustBeResized();
    view->Redraw();

    NativeViewerHandle* native = new NativeViewerHandle();
    native->view = view;
    native->context = context;

    ViewerHandle^ handle = gcnew ViewerHandle();
    handle->ViewPtr = IntPtr(view.get());
    handle->ContextPtr = IntPtr(context.get());
    handle->NativeHandle = IntPtr(native);
    return handle;
}

// ----------------------- 3D Box -----------------------
void Potato::DrawBox(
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


// ----------------------- Background Color -----------------------
void Potato::SetBackgroundColor(IntPtr viewPtr, int r, int g, int b)
{
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer());
    view->SetBackgroundColor(Quantity_Color(r / 255.0, g / 255.0, b / 255.0, Quantity_TOC_RGB));
    view->Redraw();
}

// ----------------------- Fit, Update, Resize -----------------------
void Potato::FitAll(IntPtr viewPtr) { Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); view->FitAll(); view->Redraw(); }
//void Potato::UpdateView(IntPtr viewerHandlePtr) {
//    if (viewerHandlePtr == IntPtr::Zero) return;
//    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
//    if (!native || native->context.IsNull() || native->view.IsNull()) return;
//    native->context->UpdateCurrentViewer(); native->view->Redraw();
//}

void Potato::UpdateView(IntPtr viewerHandlePtr, bool isDisposing)
{
    if (isDisposing) return;
    if (viewerHandlePtr == IntPtr::Zero) return;

    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;
    if (native->context.IsNull() || native->view.IsNull()) return;

    native->context->UpdateCurrentViewer();
    native->view->Redraw();
}


void Potato::ResizeViewer(IntPtr viewerHandlePtr, int width, int height) {
    if (viewerHandlePtr == IntPtr::Zero) return;
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->view.IsNull()) return;
    Handle(V3d_View) view = native->view;
    if (view->Window()->IsMapped()) { view->Window()->DoResize(); view->MustBeResized(); view->Redraw(); }
}

// ----------------------- Mouse/Camera -----------------------
void Potato::StartRotation(IntPtr viewPtr, int x, int y) { Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); view->StartRotation(x, y); }
void Potato::Rotate(IntPtr viewPtr, int x, int y) { Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); view->Rotation(x, y); view->Redraw(); }
void Potato::Pan(IntPtr viewPtr, int dx, int dy) { Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); view->Pan(dx, dy); view->Redraw(); }
void Potato::Zoom(IntPtr viewPtr, double factor) { Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); view->SetZoom(factor); view->Redraw(); }
void Potato::ZoomAt(IntPtr viewPtr, int x, int y, double factor) { Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); view->Place(x, y, factor); view->Redraw(); }

// ----------------------- Wireframe/Shaded -----------------------
void Potato::SetWireframe(IntPtr viewerHandlePtr)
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

void Potato::SetShaded(IntPtr viewerHandlePtr)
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

// ----------------------- Axis Triad -----------------------
void Potato::ShowAxisTriad(IntPtr viewerHandlePtr)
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

void Potato::HideAxisTriad(IntPtr viewerHandlePtr)
{
    if (viewerHandlePtr == IntPtr::Zero) return;
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull() || native->view.IsNull()) return;

    if (!native->axisX.IsNull()) native->context->Erase(native->axisX, Standard_False);
    if (!native->axisY.IsNull()) native->context->Erase(native->axisY, Standard_False);
    if (!native->axisZ.IsNull()) native->context->Erase(native->axisZ, Standard_True);

    native->context->UpdateCurrentViewer(); native->view->Redraw();
}

// ----------------------- Clear -----------------------
void Potato::ClearAllShapes(IntPtr viewerHandlePtr)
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

// ----------------------- 3D Box Rotation -----------------------
gp_Pnt GetShapeCenter(const TopoDS_Shape& shape)
{
    Bnd_Box bnd; BRepBndLib::Add(shape, bnd);
    Standard_Real xmin, ymin, zmin, xmax, ymax, zmax; bnd.Get(xmin, ymin, zmin, xmax, ymax, zmax);
    return gp_Pnt((xmin + xmax) / 2.0, (ymin + ymax) / 2.0, (zmin + zmax) / 2.0);
}

void Potato::RotateBoxAroundCenter(IntPtr viewerHandlePtr, double angleX, double angleY)
{
    if (viewerHandlePtr == IntPtr::Zero) return;
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->box3D.IsNull() || native->view.IsNull() || native->context.IsNull()) return;

    gp_Pnt center = GetShapeCenter(native->box3D->Shape());
    gp_Trsf trX; trX.SetRotation(gp_Ax1(center, gp_Dir(0, 1, 0)), angleX); native->box3D->SetLocalTransformation(trX);
    gp_Trsf trY; trY.SetRotation(gp_Ax1(center, gp_Dir(1, 0, 0)), angleY); native->box3D->SetLocalTransformation(trY);

    native->context->Update(native->box3D, Standard_True); native->view->Redraw();
}


// ----------------------- 2D Box with Label -----------------------
void Potato::Draw2DBoxWithLabel(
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

void Potato::DisposeViewer(System::IntPtr viewerHandlePtr)
{
    if (viewerHandlePtr == IntPtr::Zero) return;

    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;

    if (!native->context.IsNull())
    {
        native->context->EraseAll(Standard_True);
        native->context.Nullify();
    }

    if (!native->view.IsNull())
    {
        native->view.Nullify();
    }

    delete native;  // free memory
}

void Potato::SetMouseControlSettings(IntPtr viewerHandlePtr, MouseControlSettings^ settings)
{
    if (viewerHandlePtr == IntPtr::Zero || settings == nullptr) return;
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    native->leftButtonAction = static_cast<int>(settings->LeftButtonAction);
    native->middleButtonAction = static_cast<int>(settings->MiddleButtonAction);
    native->rightButtonAction = static_cast<int>(settings->RightButtonAction);
    native->wheelScrollAction = static_cast<int>(settings->WheelScrollAction);
}



// Mouse down
void Potato::OnMouseDown(IntPtr viewerHandlePtr, int x, int y)
{
    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;
    native->isSelecting = true;
    native->selectStart = gp_Pnt2d(x, y);
    native->selectEnd = gp_Pnt2d(x, y);
}

// Mouse move
void Potato::OnMouseMove(IntPtr viewerHandlePtr, int x, int y)
{
    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || !native->isSelecting) return;
    native->selectEnd = gp_Pnt2d(x, y);

    // Optional: draw temporary rubber-band rectangle (not implemented, but OCCT supports XOR)
}

// Mouse up
void Potato::OnMouseUp(IntPtr viewerHandlePtr, int x, int y)
{
    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || !native->isSelecting) return;

    native->isSelecting = false;
    native->selectEnd = gp_Pnt2d(x, y);

    Graphic3d_Vec2i p1(
        static_cast<Standard_Integer>(native->selectStart.X()),
        static_cast<Standard_Integer>(native->selectStart.Y())
    );
    Graphic3d_Vec2i p2(
        static_cast<Standard_Integer>(native->selectEnd.X()),
        static_cast<Standard_Integer>(native->selectEnd.Y())
    );

    native->context->SelectRectangle(p1, p2, native->view);
    native->context->UpdateCurrentViewer();
    native->view->Redraw();
}
```

# 🍄 After Refactor

### Right now you have **one giant class (`Potato`)** with **all logic inside one file**:

* viewer creation
* 3D box drawing
* 2D box drawing
* background color
* mouse handling
* axis triad
* fit/zoom/rotate/pan
* clear/dispose

This works (and is actually pretty common for a first working prototype), but it **becomes difficult to maintain** as your project grows.

---

## 🔥 Should you separate into different classes?

👉 **Yes**, it’s better in the long run.
Here’s why:

1. **Readability** 📖

   * Right now the file is very long, so finding one function (e.g., `Draw2DBoxWithLabel`) requires scrolling a lot.
   * With separation, each class has a clear “meaning”.

2. **Reusability** 🔄

   * If you want to reuse just your *2D box drawing* in another project, you can simply grab that class.
   * Right now, you’d need to pull the entire `Potato` monster class.

3. **Maintainability** 🛠️

   * When adding new features (say, “draw circles”), you’ll know exactly where to put them.
   * Without separation, you risk breaking unrelated parts.

4. **Team collaboration** 👥

   * If you (or your team) edit different areas at the same time, splitting into smaller classes avoids merge conflicts in Git.

---

## ✨ Suggested Class Separation

**Clean, professional structure** (but still easy for beginners to understand):

```
OCCBridge/
 ├── ViewerManager.h / .cpp      🎥 Create viewer, manage resize, fit, background
 ├── ShapeDrawer.h / .cpp        📦 Draw 3D box, draw 2D box, set colors/edges
 ├── AxisHelper.h / .cpp         🧭 Axis triad show/hide
 ├── MouseHandler.h / .cpp       🖱️ Mouse events (down, move, up, rotate, pan, zoom)
 ├── Utils.h / .cpp              🛠️ Shared helpers (GetLineStyle, GetShapeCenter, etc.)
 └── Potato.h / .cpp             🍟 Main bridge class (calls the above)
```
### 🥔NativeViewerHandle.h
```cpp
#pragma once
#include <AIS_InteractiveContext.hxx>
#include <AIS_Shape.hxx>
#include <AIS_TextLabel.hxx>

namespace OCCBridge {
    
    // ----------------------- NativeViewerHandle -----------------------
    struct NativeViewerHandle {
        Handle(V3d_View) view;
        Handle(AIS_InteractiveContext) context;

        Handle(AIS_Shape) box3D;
        Handle(AIS_Shape) axisX, axisY, axisZ;

        std::vector<Handle(AIS_Shape)> ais2DShapes;
        std::vector<Handle(AIS_TextLabel)> aisLabels;

        // just store plain enums instead of managed class
        int leftButtonAction;
        int middleButtonAction;
        int rightButtonAction;
        int wheelScrollAction;

        bool isSelecting = false;
        gp_Pnt2d selectStart;  // screen start
        gp_Pnt2d selectEnd;    // screen end

    };
}
```
### 🥔Utils.h
```cpp
#pragma once

// Precompiled header (if your project uses it)
#include "pch.h"

// Standard headers
#include <string>
#include <unordered_map>

// OCCT headers
#include <gp_Pnt.hxx>
#include <TopoDS_Shape.hxx>
#include <BRepBndLib.hxx>
#include <Bnd_Box.hxx>
#include <Aspect_TypeOfLine.hxx>

// Utils namespace
namespace OCCBridge {

    inline Aspect_TypeOfLine GetLineStyle(const std::string& edgeTypeStr)
    {
        static const std::unordered_map<std::string, Aspect_TypeOfLine> styleMap = {
            { "実線",    Aspect_TOL_SOLID },
            { "点線1",   Aspect_TOL_DOT },
            { "点線2",   Aspect_TOL_DASH },
            { "点線3",   Aspect_TOL_DASH },
            { "一点鎖1", Aspect_TOL_DOTDASH },
            { "一点鎖2", Aspect_TOL_DOTDASH },
            { "二点鎖1", Aspect_TOL_DOTDASH },
            { "二点鎖2", Aspect_TOL_DOTDASH },
            { "補助線",  Aspect_TOL_DOT }
        };

        if (edgeTypeStr.rfind("ランダム線", 0) == 0)
            return Aspect_TOL_SOLID;

        auto it = styleMap.find(edgeTypeStr);
        if (it != styleMap.end())
            return it->second;

        return Aspect_TOL_SOLID;
    }

    inline gp_Pnt GetShapeCenter(const TopoDS_Shape& shape)
    {
        Bnd_Box bnd;
        BRepBndLib::Add(shape, bnd);
        Standard_Real xmin, ymin, zmin, xmax, ymax, zmax;
        bnd.Get(xmin, ymin, zmin, xmax, ymax, zmax);
        return gp_Pnt((xmin + xmax) / 2.0,
            (ymin + ymax) / 2.0,
            (zmin + zmax) / 2.0);
    }

} // namespace OCCBridge

```
### 🥔ViewerManager.h
```cpp
#pragma once
#include <vcclr.h>

using namespace System;

namespace OCCBridge {

    // Managed handle to store pointers to native OCCT objects
    public ref class ViewerHandle
    {
    public:
        IntPtr ViewPtr;     // V3d_View*
        IntPtr ContextPtr;  // AIS_InteractiveContext*
        IntPtr NativeHandle; // NativeViewerHandle*
    };

    public ref class ViewerManager
    {
    public:
        // Create a new viewer for a given HWND
        static ViewerHandle^ CreateViewer(IntPtr hwnd, int width, int height);

        // Resize the viewer window
        static void ResizeViewer(IntPtr viewerHandlePtr, int width, int height);

        // Fit all displayed objects in view
        static void FitAll(IntPtr viewPtr);

        // Update/redraw the viewer
        static void UpdateView(IntPtr viewerHandlePtr, bool isDisposing);

        // Set background color
        static void SetBackgroundColor(IntPtr viewPtr, int r, int g, int b);

        // Dispose the viewer and free memory
        static void DisposeViewer(IntPtr viewerHandlePtr);
    };
}

```
### 🥔Viewermanager.cpp
```cpp
#include "pch.h"
#include "NativeViewerHandle.h"
#include "ViewerManager.h"

#include <WNT_Window.hxx>
#include <OpenGl_GraphicDriver.hxx>
#include <V3d_Viewer.hxx>
#include <V3d_View.hxx>
#include <AIS_InteractiveContext.hxx>
#include <Quantity_Color.hxx>
#include <mutex>
#include <map>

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
#include <vcclr.h>
#include <vector>
#include <TCollection_ExtendedString.hxx>

#include <TopoDS_Shape.hxx>
#include <BRepTools.hxx>
#include <Standard_Type.hxx>
#include <gcroot.h>

#include <unordered_map>
#include <string>

using namespace OCCBridge;

// Thread-safe map to keep track of NativeViewerHandle per viewer (optional, for future use)
static std::map<NativeViewerHandle*, Handle(V3d_View)> g_viewMap;
static std::mutex g_viewMapMutex;

ViewerHandle^ ViewerManager::CreateViewer(IntPtr hwnd, int width, int height)
{
    Handle(Aspect_DisplayConnection) displayConnection = new Aspect_DisplayConnection();
    Handle(OpenGl_GraphicDriver) driver = new OpenGl_GraphicDriver(displayConnection);
    Handle(V3d_Viewer) viewer = new V3d_Viewer(driver);
    viewer->SetDefaultLights();
    viewer->SetLightOn();

    Handle(V3d_View) view = viewer->CreateView();
    Handle(WNT_Window) window = new WNT_Window((HWND)hwnd.ToPointer());
    view->SetWindow(window);
    if (!window->IsMapped()) window->Map();

    Handle(AIS_InteractiveContext) context = new AIS_InteractiveContext(viewer);
    view->SetBackgroundColor(Quantity_NOC_BLACK);
    view->MustBeResized();
    view->Redraw();

    NativeViewerHandle* native = new NativeViewerHandle();
    native->view = view;
    native->context = context;

    ViewerHandle^ handle = gcnew ViewerHandle();
    handle->ViewPtr = IntPtr(view.get());
    handle->ContextPtr = IntPtr(context.get());
    handle->NativeHandle = IntPtr(native);

    return handle;
}

void ViewerManager::ResizeViewer(IntPtr viewerHandlePtr, int width, int height)
{
    if (viewerHandlePtr == IntPtr::Zero) return;
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->view.IsNull()) return;

    Handle(V3d_View) view = native->view;
    if (view->Window()->IsMapped())
    {
        view->Window()->DoResize();
        view->MustBeResized();
        view->Redraw();
    }
}

void ViewerManager::FitAll(IntPtr viewPtr)
{
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer());
    if (!view.IsNull()) { view->FitAll(); view->Redraw(); }
}

void ViewerManager::UpdateView(IntPtr viewerHandlePtr, bool isDisposing)
{
    if (isDisposing) return;
    if (viewerHandlePtr == IntPtr::Zero) return;

    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;
    if (native->context.IsNull() || native->view.IsNull()) return;

    native->context->UpdateCurrentViewer();
    native->view->Redraw();
}

void ViewerManager::SetBackgroundColor(IntPtr viewPtr, int r, int g, int b)
{
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer());
    if (!view.IsNull())
    {
        view->SetBackgroundColor(Quantity_Color(r / 255.0, g / 255.0, b / 255.0, Quantity_TOC_RGB));
        view->Redraw();
    }
}

void ViewerManager::DisposeViewer(System::IntPtr viewerHandlePtr)
{
    if (viewerHandlePtr == IntPtr::Zero) return;

    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;

    if (!native->context.IsNull())
    {
        native->context->EraseAll(Standard_True);
        native->context.Nullify();
    }

    if (!native->view.IsNull())
    {
        native->view.Nullify();
    }

    delete native;  // free memory
}

```
### 🥔ShapeDrawer.h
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
    };
}

```
### 🥔ShapeDrawer.cpp
```cpp
#include "pch.h"
#include "NativeViewerHandle.h"
#include "ViewerManager.h"
#include "Utils.h"
#include "ShapeDrawer.h"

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

```
### 🥔MouseHandler.h
```cpp
#pragma once
#include <vcclr.h>

using namespace System;

namespace OCCBridge {

    public enum class MouseAction
    {
        None = 0,
        Rotate = 1,
        Pan = 2,
        Zoom = 3
    };

    public ref class MouseControlSettings
    {
    public:
        MouseAction LeftButtonAction;
        MouseAction MiddleButtonAction;
        MouseAction RightButtonAction;
        MouseAction WheelScrollAction;

        MouseControlSettings()
        {
            LeftButtonAction = MouseAction::Rotate;
            MiddleButtonAction = MouseAction::Pan;
            RightButtonAction = MouseAction::None;
            WheelScrollAction = MouseAction::Zoom;
        }
    };

    public ref class MouseHandler
    {
    public:

        // ------------------ Camera / Mouse ------------------
        static void StartRotation(IntPtr viewPtr, int x, int y);
        static void Rotate(IntPtr viewPtr, int x, int y);
        static void Pan(IntPtr viewPtr, int dx, int dy);
        static void Zoom(IntPtr viewPtr, double factor);
        static void ZoomAt(IntPtr viewPtr, int x, int y, double factor);

        static void SetMouseControlSettings(IntPtr viewerHandlePtr, MouseControlSettings^ settings);

        static void OnMouseDown(IntPtr viewerHandlePtr, int x, int y);
        static void OnMouseMove(IntPtr viewerHandlePtr, int x, int y);
        static void OnMouseUp(IntPtr viewerHandlePtr, int x, int y);

        // ------------------ Axis Triad ------------------
        static void ShowAxisTriad(IntPtr viewerHandlePtr);
        static void HideAxisTriad(IntPtr viewerHandlePtr);
    };
}

```
### 🥔MouseHandler.cpp
```cpp
#include "pch.h"
#include "NativeViewerHandle.h"
#include "ViewerManager.h"
#include "Utils.h"
#include "MouseHandler.h"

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
// Mouse down
void MouseHandler::OnMouseDown(IntPtr viewerHandlePtr, int x, int y)
{
    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;
    native->isSelecting = true;
    native->selectStart = gp_Pnt2d(x, y);
    native->selectEnd = gp_Pnt2d(x, y);
}
// Mouse move
void MouseHandler::OnMouseMove(IntPtr viewerHandlePtr, int x, int y)
{
    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || !native->isSelecting) return;
    native->selectEnd = gp_Pnt2d(x, y);

    // Optional: draw temporary rubber-band rectangle (not implemented, but OCCT supports XOR)
}
// Mouse up
void MouseHandler::OnMouseUp(IntPtr viewerHandlePtr, int x, int y)
{
    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || !native->isSelecting) return;

    native->isSelecting = false;
    native->selectEnd = gp_Pnt2d(x, y);

    Graphic3d_Vec2i p1(
        static_cast<Standard_Integer>(native->selectStart.X()),
        static_cast<Standard_Integer>(native->selectStart.Y())
    );
    Graphic3d_Vec2i p2(
        static_cast<Standard_Integer>(native->selectEnd.X()),
        static_cast<Standard_Integer>(native->selectEnd.Y())
    );

    native->context->SelectRectangle(p1, p2, native->view);
    native->context->UpdateCurrentViewer();
    native->view->Redraw();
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

---

# 🍓pch.h

The `pch.h` file, or **Precompiled Header (PCH)** file, is a mechanism used by compilers to speed up the build process in C++ projects. It allows the compiler to **pre-compile** certain header files so that they don’t need to be reprocessed every time a source file (`.cpp`) is compiled. This can significantly reduce the overall compilation time, especially in large projects with many dependencies.

### Explanation of Each Part:

1. **Purpose of Precompiled Headers:**

   * When you include a header file in a C++ project, the compiler has to process all the content of that header. This can include parsing complex libraries or system headers, which can be time-consuming.
   * Precompiled headers allow the compiler to **cache** this parsed information and reuse it in future compilations without needing to parse the header files again.

   **For Example**:
   If you include a large library like OpenCASCADE or the standard C++ library, the compiler has to process those headers every time you compile. If you use precompiled headers, this parsing is done **once** and stored for reuse.

2. **Why Do We Need `pch.h`?**

   * The file listed in `pch.h` is typically **stable** and **rarely updated**. These headers are **shared** across multiple source files, meaning that once they're compiled, there's no need to process them multiple times.
   * **For example**:

     * Headers like `iostream`, `vector`, `string`, or external libraries like OpenCASCADE can be precompiled.
     * However, you shouldn't include headers that change frequently, such as your own source files or project-specific headers, as this would negate the benefits of precompiling.

3. **How `pch.h` Works**:

   * The `pch.h` file typically contains **common includes** that are used across multiple `.cpp` files, such as system libraries or frequently used third-party libraries.
   * The precompiled header is **generated once** (usually when building for the first time) and is then **stored** (as a `.pch` file or equivalent).
   * During subsequent builds, the compiler uses the precompiled version of these headers, reducing the need to reprocess them.

4. **Why You Should Use It?**

   * **Faster Builds**: Since the heavy-lifting work (like parsing system headers) is done once, each build can be faster.
   * **Improved IntelliSense**: Your IDE can also benefit from precompiled headers, providing faster autocompletion, tooltips, and more accurate code navigation.

### `pch.h` Structure:

```cpp
// pch.h: This is a precompiled header file.
// Files listed below are compiled only once, improving build performance for future builds.
// This also affects IntelliSense performance, including code completion and many code browsing features.
// However, files listed here are ALL re-compiled if any one of them is updated between builds.
// Do not add files here that you will be updating frequently as this negates the performance advantage.

#ifndef PCH_H
#define PCH_H

// add headers that you want to pre-compile here
#include <iostream>      // Common C++ library
#include <vector>        // Standard template library
#include <string>        // Standard C++ string handling

// Any third-party libraries that don't change often
#include <OpenGl_GraphicDriver.hxx>
#include <V3d_Viewer.hxx>

// Add any other headers you frequently use

#endif //PCH_H
```

### Details about the Code:

* **`#ifndef PCH_H` / `#define PCH_H` / `#endif`**:
  This is an **include guard**. It ensures that the contents of `pch.h` are only included once during a single compilation, preventing issues like redefinition.

* **What to include in `pch.h`:**
  You should place the headers that are:

  * **Not frequently updated**.
  * **Used by multiple files**.
  * **Heavy dependencies** (e.g., system libraries, third-party libraries).

### Key Points:

* **Do not add** project-specific headers or files that change frequently in `pch.h` because it can slow down your build instead of speeding it up.
* **Example of heavy libraries** you might want to add to `pch.h`:

  * Libraries such as `iostream`, `vector`, `string`, or `OpenCASCADE` headers.
* **Avoid adding** project-specific headers that change frequently, like your own `.cpp` files.

### How It Affects Your Build:

When you compile a C++ project, the compiler first processes the precompiled header and stores the results. In future builds, it doesn't have to reprocess these headers, leading to faster builds.

* **First build**: The compiler processes and creates the `.pch` file.
* **Subsequent builds**: The compiler reuses the `.pch` file, so it doesn’t need to process the same headers again, reducing compilation time.

### Example Without `pch.h`:

Without using a precompiled header, the compiler would need to **parse the same set of headers** for every `.cpp` file that includes them, even though the contents of those headers don't change frequently.

### Final Thoughts:

* If you're working on a **large project** that includes many dependencies, using `pch.h` can significantly **improve build times**.
* However, use it carefully — if you put **frequently changing headers** in `pch.h`, you lose the benefits of faster builds.

If you want more help on how to integrate `pch.h` or optimize your builds, feel free to ask!
