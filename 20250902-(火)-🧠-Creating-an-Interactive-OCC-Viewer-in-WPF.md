# **Tutorial: Creating an Interactive OCC Viewer in WPF**

## **Objective**

We will create a WPF application that:

1. Embeds an Open CASCADE 3D viewer inside a WinForms panel.
2. Allows **mouse-controlled rotation, pan, and zoom**.
3. Toggles between **wireframe and shaded rendering modes** via buttons.
4. Draws a **3D box** as a test shape.

We’ll use a **C++/CLI wrapper (`OCCWrapper`)** to interact with Open CASCADE from C#.

---

## **Step 1: Create the C++/CLI Wrapper (`OCCWrapper`)**

This wrapper exposes Open CASCADE functionality to C#.

### **OCCWrapper.h**

```cpp
#pragma once
using namespace System;

namespace OCCTProxy
{
    public ref class ViewerHandle
    {
    public:
        IntPtr ViewPtr;
        IntPtr ContextPtr;
    };

    public ref class OCCWrapper
    {
    public:
        static ViewerHandle^ CreateViewer(IntPtr hwnd, int width, int height);
        static void DrawBox(IntPtr contextPtr, double dx, double dy, double dz);
        static void FitAll(IntPtr viewPtr);
        static void UpdateView(IntPtr contextPtr);
        static void ResizeViewer(IntPtr contextPtr, int width, int height);
        static void SetBackgroundColor(IntPtr viewPtr, int r, int g, int b);

        static void StartRotation(IntPtr viewPtr, int x, int y);
        static void Rotate(IntPtr viewPtr, int x, int y);
        static void Pan(IntPtr viewPtr, int dx, int dy);
        static void Zoom(IntPtr viewPtr, double factor); // sets zoom factor
        static void ZoomAt(IntPtr viewPtr, int x, int y, double factor); // zoom around a screen point

        // 🔹 toggle methods
        static void SetWireframe(IntPtr contextPtr);
        static void SetShaded(IntPtr contextPtr);

        static void ShowAxisTriad(IntPtr contextPtr);
        static void HideAxisTriad(IntPtr contextPtr, IntPtr viewPtr);
    };
}

```
#include "OCCWrapper.h"
#include <WNT_Window.hxx>
#include <OpenGl_GraphicDriver.hxx>
#include <V3d_Viewer.hxx>
#include <V3d_View.hxx>
#include <AIS_InteractiveContext.hxx>
#include <AIS_Shape.hxx>
#include <BRepPrimAPI_MakeBox.hxx>

#include <Graphic3d_TransformPers.hxx>

#include <BRepBuilderAPI_MakeEdge.hxx>
#include <gp_Pnt.hxx>
#include <gp_Trsf.hxx>
#include <gp_Vec.hxx>

#include <TopoDS_Edge.hxx>
#include <Quantity_Color.hxx>


using namespace OCCTProxy;

static Handle(V3d_View) gView;
static Handle(AIS_InteractiveContext) gContext;
static Handle(AIS_Shape) gBox;

static Handle(AIS_Shape) gAxisX;
static Handle(AIS_Shape) gAxisY;
static Handle(AIS_Shape) gAxisZ;


ViewerHandle^ OCCWrapper::CreateViewer(IntPtr hwnd, int width, int height)
{
    Handle(Aspect_DisplayConnection) displayConnection = new Aspect_DisplayConnection();
    Handle(OpenGl_GraphicDriver) driver = new OpenGl_GraphicDriver(displayConnection);
    Handle(V3d_Viewer) viewer = new V3d_Viewer(driver);
    viewer->SetDefaultLights();
    viewer->SetLightOn();

    gView = viewer->CreateView();
    Handle(WNT_Window) window = new WNT_Window((HWND)hwnd.ToPointer());
    gView->SetWindow(window);
    if (!window->IsMapped()) window->Map();

    gContext = new AIS_InteractiveContext(viewer);

    // 🔹 Set background to black
    gView->SetBackgroundColor(Quantity_NOC_BLACK);

    // 🔹 Force resize and redraw
    gView->MustBeResized();
    gView->Redraw();

    ViewerHandle^ handle = gcnew ViewerHandle();
    handle->ViewPtr = IntPtr(gView.get());
    handle->ContextPtr = IntPtr(gContext.get());
    return handle;
}


//void OCCWrapper::DrawBox(IntPtr contextPtr, double dx, double dy, double dz)
//{
//    Handle(AIS_InteractiveContext) context = static_cast<AIS_InteractiveContext*>(contextPtr.ToPointer());
//    TopoDS_Shape box = BRepPrimAPI_MakeBox(dx, dy, dz).Shape();
//    Handle(AIS_Shape) aisShape = new AIS_Shape(box);
//    
//    // 🔹 Switch to shaded mode
//    context->SetDisplayMode(aisShape, AIS_Shaded, Standard_True);
//
//    // Optional: enable edges on shaded object
//    aisShape->Attributes()->SetFaceBoundaryDraw(Standard_True);
//    
//    aisShape->SetMaterial(Graphic3d_NOM_PLASTIC);
//    aisShape->SetColor(Quantity_NOC_RED); // solid red
//    aisShape->SetTransparency(0.2);       // 20% transparent
//
//
//    context->Display(aisShape, Standard_True);
//
//    // Update the viewer immediately
//    context->UpdateCurrentViewer();
//    gView->Redraw();
//}
void OCCWrapper::DrawBox(IntPtr contextPtr, double dx, double dy, double dz)
{
    Handle(AIS_InteractiveContext) context = static_cast<AIS_InteractiveContext*>(contextPtr.ToPointer());
    TopoDS_Shape box = BRepPrimAPI_MakeBox(dx, dy, dz).Shape();

    gBox = new AIS_Shape(box);  // store globally

    // Optional: enable edges on shaded object
    gBox->Attributes()->SetFaceBoundaryDraw(Standard_True);
    gBox->SetMaterial(Graphic3d_NOM_PLASTIC);
    gBox->SetColor(Quantity_NOC_RED);
    gBox->SetTransparency(0.2);

    // Display shape
    context->Display(gBox, Standard_True);

    // Default to shaded
    context->SetDisplayMode(gBox, AIS_Shaded, Standard_True);

    // Update view
    context->UpdateCurrentViewer();
    gView->Redraw();
}


void OCCWrapper::SetBackgroundColor(IntPtr viewPtr, int r, int g, int b)
{
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer());
    view->SetBackgroundColor(Quantity_Color(r / 255.0, g / 255.0, b / 255.0, Quantity_TOC_RGB));
    view->Redraw();
}

void OCCWrapper::FitAll(IntPtr viewPtr)
{
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer());
    view->FitAll();
    view->Redraw();
}

void OCCWrapper::UpdateView(IntPtr contextPtr)
{
    Handle(AIS_InteractiveContext) context = static_cast<AIS_InteractiveContext*>(contextPtr.ToPointer());
    context->UpdateCurrentViewer();
    gView->Redraw();
}

void OCCWrapper::ResizeViewer(IntPtr contextPtr, int width, int height)
{
    Handle(V3d_View) view = gView;
    if (view->Window()->IsMapped())
    {
        view->Window()->DoResize();
        view->Redraw();
    }
}

void OCCWrapper::StartRotation(IntPtr viewPtr, int x, int y)
{
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer());
    view->StartRotation(x, y);
}

void OCCWrapper::Rotate(IntPtr viewPtr, int x, int y)
{
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer());
    view->Rotation(x, y);
    view->Redraw();
}

void OCCWrapper::Pan(IntPtr viewPtr, int dx, int dy)
{
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer());
    view->Pan(dx, dy);
    view->Redraw();
}

// set zoom factor (note: SetZoom sets the zoom factor)
void OCCWrapper::Zoom(IntPtr viewPtr, double factor)
{
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer());
    view->SetZoom(factor);     // use SetZoom instead of Zoom(...)
    view->Redraw();
}

// Zoom around a screen point (mouse position) and set zoom factor
void OCCWrapper::ZoomAt(IntPtr viewPtr, int x, int y, double factor)
{
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer());
    // Place centers the view at pixel (x,y) and applies <factor> zoom
    view->Place(x, y, factor);
    view->Redraw();
}

void OCCWrapper::SetWireframe(IntPtr contextPtr)
{
    Handle(AIS_InteractiveContext) context = static_cast<AIS_InteractiveContext*>(contextPtr.ToPointer());
    if (!context.IsNull() && !gBox.IsNull())
    {
        context->SetDisplayMode(gBox, AIS_WireFrame, Standard_True);
        context->Update(gBox, Standard_True);
        gView->Redraw();
    }
}

void OCCWrapper::SetShaded(IntPtr contextPtr)
{
    Handle(AIS_InteractiveContext) context = static_cast<AIS_InteractiveContext*>(contextPtr.ToPointer());
    if (!context.IsNull() && !gBox.IsNull())
    {
        context->SetDisplayMode(gBox, AIS_Shaded, Standard_True);
        context->Update(gBox, Standard_True);
        gView->Redraw();
    }
}


void OCCWrapper::ShowAxisTriad(IntPtr contextPtr)
{
    Handle(AIS_InteractiveContext) context = static_cast<AIS_InteractiveContext*>(contextPtr.ToPointer());
    if (context.IsNull() || gView.IsNull()) return;

    static Handle(AIS_Shape) gAxisX, gAxisY, gAxisZ;

    if (gAxisX.IsNull())
    {
        double len = 20.0;

        // Create edges for X, Y, Z axes
        TopoDS_Edge edgeX = BRepBuilderAPI_MakeEdge(gp_Pnt(0, 0, 0), gp_Pnt(len, 0, 0));
        TopoDS_Edge edgeY = BRepBuilderAPI_MakeEdge(gp_Pnt(0, 0, 0), gp_Pnt(0, len, 0));
        TopoDS_Edge edgeZ = BRepBuilderAPI_MakeEdge(gp_Pnt(0, 0, 0), gp_Pnt(0, 0, len));

        gAxisX = new AIS_Shape(edgeX);
        gAxisY = new AIS_Shape(edgeY);
        gAxisZ = new AIS_Shape(edgeZ);

        gAxisX->SetColor(Quantity_NOC_RED);
        gAxisY->SetColor(Quantity_NOC_GREEN);
        gAxisZ->SetColor(Quantity_NOC_BLUE);

        // Display the axes
        context->Display(gAxisX, Standard_True);
        context->Display(gAxisY, Standard_True);
        context->Display(gAxisZ, Standard_True);
    }

    // Get view size
    Standard_Real width = 0.0, height = 0.0; // Standard_Real = double
    gView->Size(width, height);

    // Move triad to bottom-right
    gp_Trsf trsf;
    trsf.SetTranslation(gp_Vec(width - 50, 50, 0));
    gAxisX->SetLocalTransformation(trsf);
    gAxisY->SetLocalTransformation(trsf);
    gAxisZ->SetLocalTransformation(trsf);

    // Update viewer
    context->UpdateCurrentViewer();
    gView->Redraw();
}


void OCCWrapper::HideAxisTriad(IntPtr contextPtr, IntPtr viewPtr)
{
    Handle(AIS_InteractiveContext) context = static_cast<AIS_InteractiveContext*>(contextPtr.ToPointer());
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer());
    if (context.IsNull() || view.IsNull()) return;

    if (!gAxisX.IsNull()) context->Erase(gAxisX, Standard_False);
    if (!gAxisY.IsNull()) context->Erase(gAxisY, Standard_False);
    if (!gAxisZ.IsNull()) context->Erase(gAxisZ, Standard_True);

    context->UpdateCurrentViewer();
    view->Redraw();
}

---

### **OCCWrapper.cpp**

```cpp

```

---

## **Step 2: WPF Window XAML**

```xml
<Window x:Class="Fw.DxfOCCView"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="OCC Viewer" Height="600" Width="800">
    <DockPanel>
        <!-- Buttons on top -->
        <StackPanel Orientation="Horizontal" DockPanel.Dock="Top" Margin="5">
            <Button x:Name="BtnWireframe" Content="Wireframe" Width="100" Margin="5"/>
            <Button x:Name="BtnShaded" Content="Shaded" Width="100" Margin="5"/>
        </StackPanel>

        <!-- OCC Panel -->
        <WindowsFormsHost x:Name="OcHost" HorizontalAlignment="Stretch" VerticalAlignment="Stretch"/>
    </DockPanel>
</Window>
```

---

## **Step 3: WPF Window Code-Behind (C#)**

```csharp
using System;
using System.Windows;
using System.Windows.Forms.Integration;
using System.Windows.Forms;
using System.Threading;
using OCCTProxy;

namespace Fw
{
    public partial class DxfOCCView : Window
    {
        private ViewerHandle viewer;

        public DxfOCCView()
        {
            InitializeComponent();
            InitializeViewer();
        }

        public void InitializeViewer()
        {
            Title = "Test OCC";

            // Create WinForms panel inside WPF
            var panel = new System.Windows.Forms.Panel
            {
                Dock = System.Windows.Forms.DockStyle.Fill,
                BackColor = System.Drawing.Color.Black // optional, make sure the WinForms panel is black
            };
            OcHost.Child = panel;

            Loaded += (s, e2) =>
            {
                // Now the panel is already in the visual tree
                viewer = OCCWrapper.CreateViewer((IntPtr)panel.Handle, panel.Width, panel.Height);

                // Set black background
                OCCWrapper.SetBackgroundColor(viewer.ViewPtr, 0, 0, 0);

                // Draw the box
                OCCWrapper.DrawBox(viewer.ContextPtr, 10, 20, 30);

                // Fit all shapes
                OCCWrapper.FitAll(viewer.ViewPtr);

                // setup buttons (after viewer exists)
                BtnWireframe.Click += (s3, e3) =>
                {
                    if (viewer != null && viewer.ContextPtr != IntPtr.Zero)
                    {
                        OCCWrapper.SetWireframe(viewer.ContextPtr);
                    }

                };

                BtnShaded.Click += (s4, e4) =>
                {
                    if (viewer != null && viewer.ContextPtr != IntPtr.Zero)
                        OCCWrapper.SetShaded(viewer.ContextPtr);
                };

                OCCWrapper.ShowAxisTriad(viewer.ContextPtr);

                // Force redraw
                var timer = new System.Windows.Forms.Timer();
                timer.Interval = 30; // ~30 FPS
                timer.Tick += (s, e) =>
                {
                    if (viewer != null)
                    {
                        OCCWrapper.UpdateView(viewer.ContextPtr);

                    }

                };
                timer.Start();


                bool rotating = false;
                System.Drawing.Point lastPos = System.Drawing.Point.Empty;

                panel.MouseDown += (s, e) =>
                {
                    if (viewer == null) return;

                    if (e.Button == MouseButtons.Left) // Rotate
                    {
                        rotating = true;
                        lastPos = e.Location;
                        OCCWrapper.StartRotation(viewer.ViewPtr, e.X, e.Y);
                    }
                    else if (e.Button == MouseButtons.Middle) // Pan
                    {
                        lastPos = e.Location;  // 🔹 set the start position
                    }
                };

                panel.MouseMove += (s, e) =>
                {
                    if (viewer == null) return;

                    if (rotating && e.Button == MouseButtons.Left)
                    {
                        OCCWrapper.Rotate(viewer.ViewPtr, e.X, e.Y);
                    }
                    else if (e.Button == MouseButtons.Middle) // Pan
                    {
                        int dx = e.X - lastPos.X;
                        int dy = e.Y - lastPos.Y;
                        if (dx != 0 || dy != 0)  // 🔹 only pan when movement exists
                        {
                            OCCWrapper.Pan(viewer.ViewPtr, dx, -dy); // invert Y
                            lastPos = e.Location; // update after applying
                        }
                    }
                };

                panel.MouseUp += (s, e) =>
                {
                    rotating = false;
                };

                panel.MouseWheel += (s, e) =>
                {
                    if (viewer == null) return;
                    double factor = e.Delta > 0 ? 1.2 : 0.8; // zoom in/out
                    OCCWrapper.Zoom(viewer.ViewPtr, factor);
                };


            };

            // Handle resizing
            panel.Resize += (s, e3) =>
            {
                if (viewer != null)
                {
                    OCCWrapper.ResizeViewer(viewer.ContextPtr, panel.Width, panel.Height);
                }
            };



        }
    }
}


```

---

## **Step 4: Explanation**

1. **Embedding OCC in WPF**:  
   We use a `WindowsFormsHost` and a WinForms `Panel` to host the OCCT OpenGL viewer.

2. **Rotation, Pan, Zoom**:  
   - `MouseDown`: Start rotation or pan depending on left/middle button.  
   - `MouseMove`: Call `Rotate` or `Pan` based on mouse movement.  
   - `MouseWheel`: Call `Zoom` with scaling factor.

3. **Wireframe & Shaded Toggle**:  
   The C++ wrapper exposes `SetWireframe` and `SetShaded`, applied on the global box `gBox`.

4. **Timer Refresh**:  
   A 30 FPS timer keeps the viewer updated for smooth interaction.

5. **C++/CLI Wrapper**:  
   Manages all OCCT handles (`V3d_View`, `AIS_InteractiveContext`) and provides a safe interface to C#.

---

This setup gives a **fully interactive 3D viewer in WPF**, similar to SolidWorks, with **rotation, pan, zoom, and mode toggle**.

---

## Usage
```csharp
var dxfView = new DxfOCCView();

dxfView.Show();
```
