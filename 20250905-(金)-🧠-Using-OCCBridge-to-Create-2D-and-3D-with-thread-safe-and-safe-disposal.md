

1. Initialize **2D and 3D viewers** using Open CASCADE (`OCCBridge`) in WPF with embedded WinForms panels.
2. Implement **thread-safe updates** to avoid crashes during rapid redraws.
3. Safely **dispose and recreate viewers** to prevent access violations in OCCT (`0xC0000005` errors).
4. Display 2D boxes with labels and 3D cubes with transparency.
5. Handle **timers, resizing, and mouse interactions** in a safe way.


## 1️⃣ C++/CLI: OCCBridge Wrapper

### `OCCBridge.h`

```cpp
#pragma once

#include <AIS_InteractiveContext.hxx>
#include <V3d_View.hxx>
#include <AIS_Shape.hxx>
#include <TopoDS_Face.hxx>
#include <TopoDS_Wire.hxx>
#include <BRepBuilderAPI_MakePolygon.hxx>
#include <BRepBuilderAPI_MakeFace.hxx>
#include <Quantity_Color.hxx>

using namespace System;

namespace OCCBridge {

    public ref class NativeViewerHandle
    {
    public:
        Handle(AIS_InteractiveContext) context;
        Handle(V3d_View) view;
        std::vector<Handle(AIS_InteractiveObject)> ais2DShapes;
        std::vector<Handle(AIS_InteractiveObject)> aisLabels;
    };

    public ref class Potato
    {
    public:
        static void UpdateViewSafe(IntPtr viewerHandlePtr, bool isDisposing)
        {
            if (isDisposing) return;
            if (viewerHandlePtr == IntPtr::Zero) return;

            NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
            if (!native) return;
            if (native->context.IsNull() || native->view.IsNull()) return;

            native->context->UpdateCurrentViewer();
            native->view->Redraw();
        }

        static void ClearAllShapes(IntPtr viewerHandlePtr)
        {
            if (viewerHandlePtr == IntPtr::Zero) return;

            NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
            if (!native || native->context.IsNull()) return;

            for (auto& ais : native->ais2DShapes)
                native->context->Remove(ais, Standard_False);
            native->ais2DShapes.clear();

            for (auto& label : native->aisLabels)
                native->context->Remove(label, Standard_False);
            native->aisLabels.clear();

            native->context->UpdateCurrentViewer();
        }

        // Example 2D box drawing
        static void Draw2DBoxWithLabel(
            IntPtr viewerHandlePtr,
            double x, double y, double width, double height,
            int fillR, int fillG, int fillB, double fillAlpha,
            double edgeWidth,
            int edgeR, int edgeG, int edgeB, double edgeAlpha,
            String^ labelText,
            int textR, int textG, int textB, double textAlpha,
            double fontHeight,
            String^ fontFamily
        )
        {
            if (viewerHandlePtr == IntPtr::Zero) return;

            NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
            if (!native || native->context.IsNull() || native->view.IsNull()) return;

            Handle(AIS_InteractiveContext) context = native->context;

            // Rectangle
            gp_Pnt p1(x, y, 0), p2(x + width, y, 0),
                p3(x + width, y + height, 0), p4(x, y + height, 0);
            BRepBuilderAPI_MakePolygon poly;
            poly.Add(p1); poly.Add(p2); poly.Add(p3); poly.Add(p4);
            poly.Close();
            TopoDS_Wire wire = poly.Wire();
            TopoDS_Face face = BRepBuilderAPI_MakeFace(wire);

            // Face
            Handle(AIS_Shape) aisFace = new AIS_Shape(face);
            aisFace->SetColor(Quantity_Color(fillR / 255.0, fillG / 255.0, fillB / 255.0, Quantity_TOC_RGB));
            aisFace->SetTransparency(fillAlpha);
            aisFace->SetDisplayMode(AIS_Shaded);
            aisFace->Attributes()->SetFaceBoundaryDraw(Standard_False);

            // Edge
            Handle(AIS_Shape) aisWire = new AIS_Shape(wire);
            aisWire->SetColor(Quantity_Color(edgeR / 255.0, edgeG / 255.0, edgeB / 255.0, Quantity_TOC_RGB));
            aisWire->SetWidth(edgeWidth);
            aisWire->SetTransparency(edgeAlpha);
            aisWire->SetDisplayMode(AIS_WireFrame);

            // Text
            gp_Pnt labelPos(x + width * 0.5, y + height * 0.5, 1); // shift above face
            Handle(AIS_TextLabel) textLabel = new AIS_TextLabel();
            textLabel->SetPosition(labelPos);
            pin_ptr<const wchar_t> wch = PtrToStringChars(labelText);
            textLabel->SetText(TCollection_ExtendedString(wch));
            textLabel->SetColor(Quantity_Color(textR / 255.0, textG / 255.0, textB / 255.0, Quantity_TOC_RGB));
            textLabel->SetTransparency(textAlpha);
            textLabel->SetHeight(fontHeight);
            if (!String::IsNullOrEmpty(fontFamily))
            {
                IntPtr ansiStr = Marshal::StringToHGlobalAnsi(fontFamily);
                const char* fontCStr = static_cast<const char*>(ansiStr.ToPointer());
                textLabel->SetFont(fontCStr);
                Marshal::FreeHGlobal(ansiStr);
            }

            context->Display(aisFace, Standard_False);
            context->Display(aisWire, Standard_False);
            context->Display(textLabel, Standard_False);

            native->ais2DShapes.push_back(aisFace);
            native->ais2DShapes.push_back(aisWire);
            native->aisLabels.push_back(textLabel);

            context->UpdateCurrentViewer();
        }
    };
}
```

---

## 2️⃣ C# WPF Host Implementation

### Fields

```csharp
private ViewerHandle viewer2D;
private ViewerHandle viewer3D;
private System.Windows.Forms.Timer redrawTimer2D;
private System.Windows.Forms.Timer redrawTimer3D;
private System.Windows.Forms.Timer autoRotateTimer;
private bool autoRotate = true;
private bool isDisposing2D = false;
private bool isDisposing3D = false;
```

---

### 3️⃣ Safe Viewer Creation

```csharp
private System.Windows.Forms.Panel CreateWinFormsPanel()
{
    return new System.Windows.Forms.Panel { Dock = System.Windows.Forms.DockStyle.Fill, BackColor = Color.Black };
}

private void DisposeViewer(ref ViewerHandle viewer, ref bool isDisposingFlag, System.Windows.Forms.Panel panel)
{
    if (viewer == null) return;

    isDisposingFlag = true;

    redrawTimer2D?.Stop();
    redrawTimer3D?.Stop();
    autoRotateTimer?.Stop();

    if (viewer.NativeHandle != IntPtr.Zero)
        Potato.UpdateViewSafe(viewer.NativeHandle, isDisposingFlag);

    if (panel != null) { panel.Dispose(); panel = null; }

    viewer = null;
    isDisposingFlag = false;
}
```

---

### 4️⃣ Safe Redraw Timers

```csharp
private void StartRedrawTimer2D(ViewerHandle viewer)
{
    if (redrawTimer2D != null) return;
    redrawTimer2D = new System.Windows.Forms.Timer { Interval = 50 };
    redrawTimer2D.Tick += (s, e) =>
    {
        if (viewer?.NativeHandle != IntPtr.Zero && !isDisposing2D)
            Potato.UpdateViewSafe(viewer.NativeHandle, isDisposing2D);
    };
    redrawTimer2D.Start();
}

private void StartRedrawTimer3D(ViewerHandle viewer)
{
    if (redrawTimer3D != null) return;
    redrawTimer3D = new System.Windows.Forms.Timer { Interval = 30 };
    redrawTimer3D.Tick += (s, e) =>
    {
        if (viewer?.NativeHandle != IntPtr.Zero && !isDisposing3D)
            Potato.UpdateViewSafe(viewer.NativeHandle, isDisposing3D);
    };
    redrawTimer3D.Start();
}
```

---

### 5️⃣ Draw 2D Viewer

```csharp
private void Draw2DSquare()
{
    DisposeViewer(ref viewer2D, ref isDisposing2D, Host2D.Child as Panel);

    var panel = CreateWinFormsPanel();
    Host2D.Child = panel;

    viewer2D = CreateViewer((IntPtr)panel.Handle, panel.Width, panel.Height);
    if (viewer2D?.NativeHandle == IntPtr.Zero) return;

    Potato.Draw2DBoxWithLabel(
        viewer2D.NativeHandle, 0, 0, 30, 30,
        255, 0, 0, 0.5, 1.0, 0, 0, 0, 0.0,
        "Hello", 255, 255, 255, 0.0, 10, "Arial"
    );

    StartRedrawTimer2D(viewer2D);
}
```

---

### 6️⃣ Draw 3D Viewer

```csharp
private void Draw3DCube()
{
    DisposeViewer(ref viewer3D, ref isDisposing3D, Host3D.Child as Panel);

    var panel = CreateWinFormsPanel();
    Host3D.Child = panel;

    viewer3D = CreateViewer((IntPtr)panel.Handle, panel.Width, panel.Height);
    if (viewer3D?.NativeHandle == IntPtr.Zero) return;

    UpdateBoxFromUI(viewer3D); // your 3D cube drawing
    StartRedrawTimer3D(viewer3D);
}
```

---

### ✅ Key Points

1. Always **dispose old viewers** before recreating.
2. Use `isDisposing` flags to **avoid calling OCCT on destroyed objects**.
3. Start timers **after viewer initialization**.
4. **Shift 2D labels** slightly above face to prevent overlap.
5. **Thread-safe updates** with timers and disposal prevent `0xC0000005` crashes.

---

# 🥔Code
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
            int er, int eg, int eb);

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
            double fontHeight, System::String^ fontFamily);


        // ------------------ Clear ------------------
        static void ClearAllShapes(IntPtr viewerHandlePtr);
        static void DisposeViewer(IntPtr viewerHandlePtr);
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

using namespace OCCBridge;

// ----------------------- NativeViewerHandle -----------------------
struct NativeViewerHandle {
    Handle(V3d_View) view;
    Handle(AIS_InteractiveContext) context;

    Handle(AIS_Shape) box3D;
    Handle(AIS_Shape) axisX, axisY, axisZ;

    std::vector<Handle(AIS_Shape)> ais2DShapes;
    std::vector<Handle(AIS_TextLabel)> aisLabels;
};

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
    int r, int g, int b,
    double transparency,
    double edgeWidth,
    int er, int eg, int eb)
{
    if (viewerHandlePtr == IntPtr::Zero) return;
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull() || native->view.IsNull()) return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    // Remove previous box
    if (!native->box3D.IsNull())
        context->Remove(native->box3D, Standard_True);

    TopoDS_Shape boxShape = BRepPrimAPI_MakeBox(dx, dy, dz).Shape();
    native->box3D = new AIS_Shape(boxShape);

    native->box3D->SetColor(Quantity_Color(r / 255.0, g / 255.0, b / 255.0, Quantity_TOC_RGB));
    native->box3D->SetTransparency(transparency);

    Handle(Prs3d_LineAspect) edgeAspect = new Prs3d_LineAspect(
        Quantity_Color(er / 255.0, eg / 255.0, eb / 255.0, Quantity_TOC_RGB),
        Aspect_TOL_SOLID, edgeWidth);
    native->box3D->Attributes()->SetFaceBoundaryDraw(Standard_True);
    native->box3D->Attributes()->SetFaceBoundaryAspect(edgeAspect);

    context->Display(native->box3D, Standard_True);
    context->UpdateCurrentViewer();
    view->Redraw();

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
    int fillR, int fillG, int fillB, double fillAlpha,   // ✅ fill color
    double edgeWidth,
    int edgeR, int edgeG, int edgeB, double edgeAlpha,   // ✅ edge color + transparency
    System::String^ labelText,
    int textR, int textG, int textB, double textAlpha,   // ✅ text color + transparency
    double fontHeight,
    System::String^ fontFamily)
{
    if (viewerHandlePtr == IntPtr::Zero) return;

    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull() || native->view.IsNull()) return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    if (width <= 0 || height <= 0) return;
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
    aisFace->SetColor(Quantity_Color(fillR / 255.0, fillG / 255.0, fillB / 255.0, Quantity_TOC_RGB));
    aisFace->SetTransparency(fillAlpha);
    aisFace->SetDisplayMode(AIS_Shaded);
    aisFace->Attributes()->SetFaceBoundaryDraw(Standard_False); // remove red edges

    // 3️⃣ Edge wire
    Handle(AIS_Shape) aisWire = new AIS_Shape(wire);
    aisWire->SetColor(Quantity_Color(edgeR / 255.0, edgeG / 255.0, edgeB / 255.0, Quantity_TOC_RGB));
    aisWire->SetTransparency(edgeAlpha);
    aisWire->SetWidth(edgeWidth);
    aisWire->SetMaterial(Graphic3d_NOM_PLASTIC);
    aisWire->SetDisplayMode(AIS_WireFrame);

    // 4️⃣ Text label
    double labelOffsetZ = 0.01; // small lift to avoid face overlap
    gp_Pnt labelPos(x + width * 0.5, y + height * 0.5, labelOffsetZ);

    Handle(AIS_TextLabel) textLabel = new AIS_TextLabel();
    textLabel->SetPosition(labelPos);

    // Convert System::String^ to TCollection_ExtendedString
    pin_ptr<const wchar_t> wch = PtrToStringChars(labelText);
    textLabel->SetText(TCollection_ExtendedString(wch));

    // Text color + transparency
    textLabel->SetColor(Quantity_Color(textR / 255.0, textG / 255.0, textB / 255.0, Quantity_TOC_RGB));
    textLabel->SetTransparency(textAlpha);

    // Font height + family
    if (fontHeight > 0) textLabel->SetHeight(fontHeight);
    if (fontFamily != nullptr && fontFamily->Length > 0)
    {
        using namespace Runtime::InteropServices;
        IntPtr ansiStr = Marshal::StringToHGlobalAnsi(fontFamily);
        const char* fontCStr = static_cast<const char*>(ansiStr.ToPointer());
        textLabel->SetFont(fontCStr);
        Marshal::FreeHGlobal(ansiStr);
    }

    // 5️⃣ Display in correct order (face → edge → label)
    context->Display(aisFace, Standard_False);
    context->Display(aisWire, Standard_False);
    context->Display(textLabel, Standard_False);

    // 6️⃣ Keep handles alive
    native->ais2DShapes.push_back(aisFace);
    native->ais2DShapes.push_back(aisWire);
    native->aisLabels.push_back(textLabel);

    // 7️⃣ Refresh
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
```
```csharp
// ⚡ Class-level members
private ViewerHandle viewer2D;
private ViewerHandle viewer3D;

private System.Windows.Forms.Timer redrawTimer2D;
private System.Windows.Forms.Timer redrawTimer3D;
private System.Windows.Forms.Timer autoRotateTimer;
private bool autoRotate = true;

// Flag to prevent UpdateView on disposed viewer
private bool isDisposing2D = false;
private bool isDisposing3D = false;

// =====================
// Create WinForms panel
// =====================
private System.Windows.Forms.Panel CreateWinFormsPanel()
{
    return new System.Windows.Forms.Panel
    {
        Dock = System.Windows.Forms.DockStyle.Fill,
        BackColor = System.Drawing.Color.Black
    };
}

// =====================
// Draw 2D Box
// =====================
private async Task Draw2DSquare()
{
    // Dispose old viewer if exists
    DisposeViewer(ref viewer2D, ref isDisposing2D, Host2D.Child as Panel);

    // Create panel and attach to host
    var panel = CreateWinFormsPanel();
    Host2D.Child = panel;

    // Initialize viewer
    viewer2D = CreateViewer((IntPtr)panel.Handle, panel.Width, panel.Height);

    if (viewer2D == null || viewer2D.NativeHandle == IntPtr.Zero)
        return;

    // Box color
    string boxHex = model.Background;
    if (boxHex.StartsWith("#")) boxHex = boxHex.Substring(1);
    if (boxHex.Length == 8) boxHex = boxHex.Substring(2); // remove alpha

    int r = int.Parse(boxHex.Substring(0, 2), System.Globalization.NumberStyles.HexNumber);
    int g = int.Parse(boxHex.Substring(2, 2), System.Globalization.NumberStyles.HexNumber);
    int b = int.Parse(boxHex.Substring(4, 2), System.Globalization.NumberStyles.HexNumber);

    // Parse edge color
    string edgeHex = model.BorderBrush; // ARGB
    if (edgeHex.StartsWith("#")) edgeHex = edgeHex.Substring(1);
    if (edgeHex.Length == 8) edgeHex = edgeHex.Substring(2); // remove alpha

    int er = int.Parse(edgeHex.Substring(0, 2), System.Globalization.NumberStyles.HexNumber);
    int eg = int.Parse(edgeHex.Substring(2, 2), System.Globalization.NumberStyles.HexNumber);
    int eb = int.Parse(edgeHex.Substring(4, 2), System.Globalization.NumberStyles.HexNumber);

    // Font color
    string fontHex = model.Foreground; // ARGB
    if (fontHex.StartsWith("#")) fontHex = fontHex.Substring(1);
    if (fontHex.Length == 8) fontHex = fontHex.Substring(2); // remove alpha

    int fr = int.Parse(fontHex.Substring(0, 2), System.Globalization.NumberStyles.HexNumber);
    int fg = int.Parse(fontHex.Substring(2, 2), System.Globalization.NumberStyles.HexNumber);
    int fb = int.Parse(fontHex.Substring(4, 2), System.Globalization.NumberStyles.HexNumber);

    // Face Transparency
    double userTransparency = double.Parse(model.Transparency);
    double transparency = 1.0 - (userTransparency / 100.0);

    // Edge Transparency
    double edgeTransparency = double.Parse(model.BorderTransparency);
    double edgetransparency = 1.0 - (edgeTransparency / 100.0);

    // Text Transparency
    double textTransparency = double.Parse(model.FontTransparency);
    double texttransparency = 1.0 - (textTransparency / 100.0);

    // Draw 2D box with label
    Draw2DBoxWithLabel(
        viewer2D.NativeHandle,
        0, 0, 30, 30,
        r, g, b, 1, // fill
        double.Parse(model.BorderThickness), // edge width
        er, eg, eb, edgetransparency,       // edge color
        model.Title,
        fr, fg, fb, texttransparency,     // text color
        double.Parse(model.FontSize), // font height
        model.FontFamily
    );

    // Fit view
    FitAll(viewer2D.ViewPtr);

    // Safe redraw timer
    StartRedrawTimer2D(viewer2D);

    // Resize handling
    SetupResizeHandler(panel, viewer2D);
}

// =====================
// Draw 3D Cube
// =====================
private void Draw3DCube()
{
    DisposeViewer(ref viewer3D, ref isDisposing3D, Host3D.Child as Panel);

    var panel = CreateWinFormsPanel();
    Host3D.Child = panel;

    // Initialize viewer
    viewer3D = CreateViewer((IntPtr)panel.Handle, panel.Width, panel.Height);
    SetBackgroundColor(viewer3D.ViewPtr, 0, 0, 0);

    if (viewer3D == null || viewer3D.NativeHandle == IntPtr.Zero)
        return;

    // Draw initial box safely
    UpdateBoxFromUI(viewer3D);

    // Mouse interaction
    SetupMouseInteractions(panel, viewer3D);

    // Safe redraw timer
    StartRedrawTimer3D(viewer3D);

    // Resize handling
    SetupResizeHandler(panel, viewer3D);

    //StartAutoRotate(viewer3D);
}

// =====================
// Redraw Timers
// =====================
private void StartRedrawTimer2D(ViewerHandle viewer)
{
    if (redrawTimer2D != null) return;

    redrawTimer2D = new System.Windows.Forms.Timer { Interval = 50 };
    redrawTimer2D.Tick += (s, e) =>
    {
        if (viewer?.NativeHandle != IntPtr.Zero)
            UpdateView(viewer.NativeHandle, isDisposing2D); // ✅ NativeHandle
    };
    redrawTimer2D.Start();
}

private void StartRedrawTimer3D(ViewerHandle viewer)
{
    if (redrawTimer3D != null) return;

    redrawTimer3D = new System.Windows.Forms.Timer { Interval = 30 };
    redrawTimer3D.Tick += (s, e) =>
    {
        if (viewer?.NativeHandle != IntPtr.Zero)
            UpdateView(viewer.NativeHandle, isDisposing3D); // ✅ NativeHandle
    };
    redrawTimer3D.Start();
}

// =====================
// Resize handler
// =====================
private void SetupResizeHandler(System.Windows.Forms.Panel panel, ViewerHandle viewer)
{
    panel.Resize += (s, e) =>
    {
        if (viewer?.NativeHandle != IntPtr.Zero)
            ResizeViewer(viewer.NativeHandle, panel.Width, panel.Height);
    };
}

// =====================
// Mouse interactions
// =====================
private void SetupMouseInteractions(System.Windows.Forms.Panel panel, ViewerHandle viewer)
{
    bool rotating = false;
    System.Drawing.Point lastPos = System.Drawing.Point.Empty;

    panel.MouseDown += (s, e) =>
    {
        if (viewer?.NativeHandle == IntPtr.Zero) return;

        if (e.Button == MouseButtons.Left && viewer != viewer2D)
        {
            rotating = true;
            lastPos = e.Location;
            StartRotation(viewer.ViewPtr, e.X, e.Y);
        }
        else if (e.Button == MouseButtons.Middle)
        {
            lastPos = e.Location;
        }
    };

    panel.MouseMove += (s, e) =>
    {
        if (viewer?.NativeHandle == IntPtr.Zero) return;

        if (rotating && e.Button == MouseButtons.Left)
        {
            Rotate(viewer.ViewPtr, e.X, e.Y);
        }
        else if (e.Button == MouseButtons.Middle)
        {
            int dx = e.X - lastPos.X;
            int dy = e.Y - lastPos.Y;
            if (dx != 0 || dy != 0)
            {
                Pan(viewer.ViewPtr, dx, -dy);
                lastPos = e.Location;
            }
        }
    };

    panel.MouseUp += (s, e) => { rotating = false; };

    panel.MouseWheel += (s, e) =>
    {
        if (viewer?.NativeHandle == IntPtr.Zero) return;
        double factor = e.Delta > 0 ? 1.2 : 0.8;
        Zoom(viewer.ViewPtr, factor);
    };
}

// =====================
// Update box (3D)
// =====================
private void UpdateBoxFromUI(ViewerHandle viewer)
{
    if (viewer == null || viewer.NativeHandle == IntPtr.Zero) return;

    try
    {
        // Clear all shapes safely
        ClearAllShapes(viewer.NativeHandle);

        double dx = 30, dy = 30, dz = 30;

        // Box color
        string boxHex = model.Background;
        if (boxHex.StartsWith("#")) boxHex = boxHex.Substring(1);
        if (boxHex.Length == 8) boxHex = boxHex.Substring(2); // remove alpha

        int r = int.Parse(boxHex.Substring(0, 2), System.Globalization.NumberStyles.HexNumber);
        int g = int.Parse(boxHex.Substring(2, 2), System.Globalization.NumberStyles.HexNumber);
        int b = int.Parse(boxHex.Substring(4, 2), System.Globalization.NumberStyles.HexNumber);

        // Transparency
        double userTransparency = double.Parse(model.Transparency);
        double transparency = 1.0 - (userTransparency / 100.0);

        // Edge
        double edgeWidth = double.Parse(model.BorderThickness);
        string edgeHex = model.BorderBrush;
        if (edgeHex.StartsWith("#")) edgeHex = edgeHex.Substring(1);
        if (edgeHex.Length == 8) edgeHex = edgeHex.Substring(2); // remove alpha

        int er = int.Parse(edgeHex.Substring(0, 2), System.Globalization.NumberStyles.HexNumber);
        int eg = int.Parse(edgeHex.Substring(2, 2), System.Globalization.NumberStyles.HexNumber);
        int eb = int.Parse(edgeHex.Substring(4, 2), System.Globalization.NumberStyles.HexNumber);

        DrawBox(
            viewer.NativeHandle, dx, dy, dz,
            r, g, b, transparency,
            edgeWidth, er, eg, eb
        );

        FitAll(viewer.ViewPtr);
        SetShaded(viewer.NativeHandle);
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Invalid input: {ex.Message}");
    }
}

// =====================
// Auto-rotate
// =====================
private void StartAutoRotate(ViewerHandle viewer)
{
    if (viewer == null || !autoRotate || viewer.NativeHandle == IntPtr.Zero) return;

    autoRotate = true;

    double angleX = 0, angleY = 0;

    autoRotateTimer = new System.Windows.Forms.Timer { Interval = 30 };
    autoRotateTimer.Tick += (s, e) =>
    {
        angleX += 0.02;
        angleY += 0.01;
        RotateBoxAroundCenter(viewer.NativeHandle, angleX, angleY); // ✅ safely rotates 3D box
    };
    autoRotateTimer.Start();
}

private void StopAutoRotate()
{
    if (autoRotateTimer != null)
    {
        autoRotateTimer.Stop();
        autoRotateTimer.Dispose();
        autoRotateTimer = null;
    }
    autoRotate = false;
}

private void DisposeViewer(ref ViewerHandle viewer, ref bool isDisposingFlag, System.Windows.Forms.Panel panel)
{
    if (viewer == null) return;

    isDisposingFlag = true;

    // Stop timers
    redrawTimer2D?.Stop();
    redrawTimer3D?.Stop();
    autoRotateTimer?.Stop();

    // Clear shapes in OCCT
    if (viewer.NativeHandle != IntPtr.Zero)
    {
        ClearAllShapes(viewer.NativeHandle);
        UpdateView(viewer.NativeHandle, isDisposingFlag);
    }

    // Dispose panel child
    if (panel != null)
    {
        panel.Dispose();
        panel = null;
    }

    viewer = null;
    isDisposingFlag = false;
}
```