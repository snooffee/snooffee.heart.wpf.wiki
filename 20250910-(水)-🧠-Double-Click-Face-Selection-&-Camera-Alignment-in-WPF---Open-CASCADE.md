## 🔹 1️⃣ Overview

In this tutorial, we will implement a **mouse double-click event** that:

1. Detects the face under the mouse cursor.
2. Selects the face in the OCC interactive context.
3. Aligns the camera to **look directly at the selected face**.

We assume you already have:

* A **`Panel` or `Control`** in WPF acting as the 3D viewer.
* An **OCCBridge/ShapeDrawer** handling the interaction between WPF and OCCT.

---

## 🔹 2️⃣ Full Code Example

Here’s the **complete WPF setup**:

```csharp
using System;
using System.Windows.Forms;
using System.Drawing;

namespace FwCAD
{
    public static class MouseFaceSelector
    {
        /// <summary>
        /// Attach mouse events to the panel for face selection and camera alignment
        /// </summary>
        public static void Attach(Panel panel, ViewerHandle viewer)
        {
            // 🖱️ Mouse double-click event
            panel.MouseDoubleClick += (s, e) =>
            {
                // 1️⃣ Update the selection under the cursor
                ShapeDrawer.UpdateSelection(viewer.NativeHandle, e.X, e.Y, true);
                Console.WriteLine("[OCCBridge] UpdateSelection: double click detected");

                // 2️⃣ Align the camera to the selected face
                ShapeDrawer.AlignViewToSelectedFace(viewer.NativeHandle);
                Console.WriteLine("[OCCBridge] AlignViewToSelectedFace: camera aligned to selected face");
            };

            // Optional: Left-click selection for highlighting
            panel.MouseDown += (s, e) =>
            {
                if (e.Button == MouseButtons.Left)
                {
                    ShapeDrawer.UpdateSelection(viewer.NativeHandle, e.X, e.Y, false);
                    Console.WriteLine("[OCCBridge] UpdateSelection: left click detected");
                }
            };
        }
    }
}
```

---

### 🔹 3️⃣ Step-by-Step Explanation

#### **Step 1: MouseDoubleClick event**

```csharp
panel.MouseDoubleClick += (s, e) => { ... };
```

* Triggered **when the user double-clicks** the panel.
* `e.X` and `e.Y` are the mouse coordinates **relative to the panel**.

💡 Note: Always use **panel coordinates**, not screen coordinates.

---

#### **Step 2: Detect & select the face**

```csharp
ShapeDrawer.UpdateSelection(viewer.NativeHandle, e.X, e.Y, true);
```

* `viewer.NativeHandle` → the OCC 3D viewer handle.
* `e.X, e.Y` → position of the click.
* `true` → updates the **selection immediately** and highlights it.

**Console Output Example:**

```
[OCCBridge] UpdateSelection: HasDetected = true
[OCCBridge] DetectedShape type = 4
[OCCBridge] UpdateSelection: selected count = 1
```

✅ This means the face was successfully detected and selected.

---

#### **Step 3: Align the camera**

```csharp
ShapeDrawer.AlignViewToSelectedFace(viewer.NativeHandle);
```

* The camera is reoriented to **look directly at the selected face**.
* Works by computing the **normal vector** of the face and positioning the camera in front of it.

**Console Output Example:**

```
[OCCBridge] AlignViewToSelectedFace: aligned to selected face
```

---

### 🔹 4️⃣ Optional: Left-Click Highlighting

```csharp
panel.MouseDown += (s, e) =>
{
    if (e.Button == MouseButtons.Left)
    {
        ShapeDrawer.UpdateSelection(viewer.NativeHandle, e.X, e.Y, false);
    }
};
```

* Updates selection **without aligning the camera**.
* Useful if you want users to **highlight a face** before deciding to align the view.

---

## 🔹 5️⃣ Tips & Notes

1. ✅ **Selection works only on faces** (OCC type 4).
2. ✅ Ensure `ShapeDrawer` supports `UpdateSelection` & `AlignViewToSelectedFace`.
3. 🎨 You can **add visual feedback** by highlighting selected faces with a transparent color.
4. 💡 Future Enhancement: Smooth camera transition instead of instant snap using interpolation.

---

# 🥔Full Code
### 1. ShapeDrawer.h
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

    };
}

```
### 2. ShapeDrawer.cpp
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

#include <BRepAdaptor_Surface.hxx>
#include <TopExp.hxx>
#include <TopoDS.hxx>

#include <iostream> // for debug prints (Output to console)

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

```
### 3. MouseInteractionHelper.cs
```csharp
using Fw.Models;
using Fw.Workspace.FunctionInput.FunctionTemplate.ViewModels.References;
using OCCBridge;
using static OCCBridge.MouseHandler;
using static System.Windows.Forms.AxHost;
using Application = System.Windows.Application;
using Control = System.Windows.Forms.Control;
using MouseEventArgs = System.Windows.Forms.MouseEventArgs;
namespace Fw.Helpers
{
    public static class MouseInteraction
    {
        #region 🖱 Mouse State Class
        public class MouseState
        {
            public bool LeftRotating, LeftPanning, LeftZoom, LeftSelecting;
            public bool RightRotating, RightPanning, RightZoom, RightSelecting;
            public bool WheelRotating, WheelPanning, WheelZoom, WheelSelecting;

            public Point LastPos;
            public bool IsDragging;

            public void Reset()
            {
                LeftRotating = LeftPanning = LeftZoom =
                RightRotating = RightPanning = RightZoom =
                WheelRotating = WheelPanning = WheelZoom =
                LeftSelecting = WheelSelecting = RightSelecting = false;
            }
        }
        #endregion

        #region 🔹 Reset Flags
        public static void ResetMouseFlags(MouseState state) => state.Reset();
        #endregion

        #region 🔹 Set Mouse Action
        public static void SetMouseAction(ViewerHandle viewer, MouseButtons button, bool ctrl, bool shift, EnvSousahouhouModel potato, MouseState state)
        {
            var dragSetting = GetDragSetting(button, ctrl, shift, potato);

            switch (button)
            {
                case MouseButtons.Left:
                    SetActionFlags(dragSetting, ref state.LeftRotating, ref state.LeftPanning, ref state.LeftZoom, viewer, ref state.LeftSelecting);
                    break;

                case MouseButtons.Right:
                    SetActionFlags(dragSetting, ref state.RightRotating, ref state.RightPanning, ref state.RightZoom, viewer, ref state.RightSelecting);
                    break;

                case MouseButtons.Middle:
                    SetActionFlags(dragSetting, ref state.WheelRotating, ref state.WheelPanning, ref state.WheelZoom, viewer, ref state.WheelSelecting);
                    break;
            }
        }
        #endregion

        #region 🔹 Get Drag Setting
        private static string GetDragSetting(MouseButtons button, bool ctrl, bool shift, EnvSousahouhouModel potato)
        {
            if (button == MouseButtons.Left)
            {
                if (ctrl && potato.LeftDrag2Ctrl) return potato.LeftDrag2;
                if (shift && potato.LeftDrag2Shift) return potato.LeftDrag2;
                if (ctrl && potato.LeftDrag3Ctrl) return potato.LeftDrag3;
                if (shift && potato.LeftDrag3Shift) return potato.LeftDrag3;
                return potato.LeftDrag1;
            }
            else if (button == MouseButtons.Right)
            {
                if (ctrl && potato.RightDrag2Ctrl) return potato.RightDrag2;
                if (shift && potato.RightDrag2Shift) return potato.RightDrag2;
                if (ctrl && potato.RightDrag3Ctrl) return potato.RightDrag3;
                if (shift && potato.RightDrag3Shift) return potato.RightDrag3;
                return potato.RightDrag1;
            }
            else // Middle
            {
                if (ctrl && potato.WheelDrag2Ctrl) return potato.WheelDrag2;
                if (shift && potato.WheelDrag2Shift) return potato.WheelDrag2;
                if (ctrl && potato.WheelDrag3Ctrl) return potato.WheelDrag3;
                if (shift && potato.WheelDrag3Shift) return potato.WheelDrag3;
                return potato.WheelDrag1;
            }
        }
        #endregion

        #region 🔹 Set Flags
        private static void SetActionFlags(string dragSetting, ref bool rotating, ref bool panning, ref bool zooming, ViewerHandle viewer, ref bool selecting)
        {
            rotating = panning = zooming = selecting = false;

            switch (dragSetting)
            {
                case "回転":
                case var s when s == (string)Application.Current.Resources["str_kaiten"]:
                    rotating = true;
                    break;

                case "平行移動":
                case var s when s == (string)Application.Current.Resources["str_heikouidou"]:
                    panning = true;
                    break;

                case "拡大縮小":
                case var s when s == (string)Application.Current.Resources["str_kakudaishukushou"]:
                    zooming = true;
                    break;

                case "範囲選択":   
                case var s when s == (string)Application.Current.Resources["str_hanisentaku"]:
                    selecting = true;
                    break;
            }
        }
        #endregion

        #region 🔹 Handle Mouse Move
        public static void HandleMouseMove(ViewerHandle viewer, MouseEventArgs e, MouseState state)
        {
            int dx = e.X - state.LastPos.X;
            int dy = e.Y - state.LastPos.Y;
            double factor = 1.0 + dx * 0.001;

            if ((state.LeftRotating && e.Button == MouseButtons.Left) ||
                (state.RightRotating && e.Button == MouseButtons.Right) ||
                (state.WheelRotating && e.Button == MouseButtons.Middle))
                Rotate(viewer.ViewPtr, e.X, e.Y);

            if ((state.LeftPanning && e.Button == MouseButtons.Left) ||
                (state.RightPanning && e.Button == MouseButtons.Right) ||
                (state.WheelPanning && e.Button == MouseButtons.Middle))
            {
                Pan(viewer.ViewPtr, dx, -dy);
            }

            if ((state.LeftZoom && e.Button == MouseButtons.Left) ||
                (state.RightZoom && e.Button == MouseButtons.Right) ||
                (state.WheelZoom && e.Button == MouseButtons.Middle))
                Zoom(viewer.ViewPtr, factor);

            state.LastPos = e.Location;
        }
        #endregion

        #region 🔹 Handle Mouse Wheel
        public static void HandleMouseWheel(ViewerHandle viewer, MouseEventArgs e, MouseState state, EnvSousahouhouModel potato)
        {
            if (viewer?.NativeHandle == IntPtr.Zero) return;

            bool ctrl = (Control.ModifierKeys & Keys.Control) == Keys.Control;
            bool shift = (Control.ModifierKeys & Keys.Shift) == Keys.Shift;

            double factor = e.Delta > 0 ? 1.2 : 0.8;
            int dx = e.X - state.LastPos.X;
            int dy = e.Y - state.LastPos.Y;

            string action;
            if (ctrl && potato.WheelRotation2Ctrl)
                action = potato.WheelRotation2;
            else if (shift && potato.WheelRotation2Shift)
                action = potato.WheelRotation2;
            else if (ctrl && potato.WheelRotation3Ctrl)
                action = potato.WheelRotation3;
            else if (shift && potato.WheelRotation3Shift)
                action = potato.WheelRotation3;
            else
                action = potato.WheelRotation1;

            if (action == (string)Application.Current.Resources["str_kaiten"])
            {
                Rotate(viewer.ViewPtr, e.X, e.Y);
            }
            else if (action == (string)Application.Current.Resources["str_heikouidou"])
            {
                if (dx != 0 || dy != 0)
                {
                    Pan(viewer.ViewPtr, dx, -dy);
                    state.LastPos = e.Location;
                }
            }
            else if (action == (string)Application.Current.Resources["str_kakudaishukushou"])
            {
                Zoom(viewer.ViewPtr, factor);
            }
        }
        #endregion

        #region 🔹 Attach Mouse Events
        public static void Attach(Panel panel, ViewerHandle viewer, EnvSousahouhouModel model)
        {
            // enable face selection once at attach time
            ShapeDrawer.ActivateFaceSelection(viewer.NativeHandle);

            Rectangle rubberBand = Rectangle.Empty;
            bool isDragging = false;

            var mouseState = new MouseState();

            // Helper: Check if selection is active for a given button
            bool IsSelecting(MouseButtons btn) =>
                (btn == MouseButtons.Left && mouseState.LeftSelecting) ||
                (btn == MouseButtons.Right && mouseState.RightSelecting) ||
                (btn == MouseButtons.Middle && mouseState.WheelSelecting);

            panel.MouseDown += (_, e) =>
            {
                mouseState.LastPos = e.Location;
                bool ctrl = (Control.ModifierKeys & Keys.Control) != 0;
                bool shift = (Control.ModifierKeys & Keys.Shift) != 0;

                SetMouseAction(viewer, e.Button, ctrl, shift, model, mouseState);

                if (IsSelecting(e.Button))
                {
                    isDragging = true;
                    rubberBand = new Rectangle(e.Location, Size.Empty);
                    OnMouseDown(viewer.NativeHandle, e.X, e.Y);
                }
            };

            panel.MouseMove += (_, e) =>
            {
                HandleMouseMove(viewer, e, mouseState);

                if (IsSelecting(e.Button) && isDragging)
                {
                    rubberBand.Width = e.X - rubberBand.X;
                    rubberBand.Height = e.Y - rubberBand.Y;

                    OnMouseMove(viewer.NativeHandle, e.X, e.Y);
                    panel.Invalidate(); // redraw rubber band
                }
            };

            panel.MouseUp += (_, e) =>
            {
                if (IsSelecting(e.Button) && isDragging)
                {
                    isDragging = false;
                    OnMouseUp(viewer.NativeHandle, e.X, e.Y);
                    ShapeDrawer.UpdateSelection(viewer.NativeHandle, e.X, e.Y);

                    rubberBand = Rectangle.Empty;
                    panel.Invalidate(); // remove rectangle
                }

                ResetMouseFlags(mouseState);
            };

            panel.MouseWheel += (_, e) =>
            {
                HandleMouseWheel(viewer, e, mouseState, model);
            };

            panel.Paint += (_, e) =>
            {
                if (isDragging && rubberBand != Rectangle.Empty &&
                    (mouseState.LeftSelecting || mouseState.RightSelecting || mouseState.WheelSelecting))
                {
                    using (var pen = new Pen(Color.Red, 1) { DashStyle = System.Drawing.Drawing2D.DashStyle.Dash })
                    {
                        e.Graphics.DrawRectangle(pen, rubberBand);
                    }
                }
            };

            panel.MouseDoubleClick += (s, e) =>
            {
                ShapeDrawer.UpdateSelection(viewer.NativeHandle, e.X, e.Y, true); // update selection under cursor
                ShapeDrawer.AlignViewToSelectedFace(viewer.NativeHandle);
            };
        }


        #endregion
    }
}
```

