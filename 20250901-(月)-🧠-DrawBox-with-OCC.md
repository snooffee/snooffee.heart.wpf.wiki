# 1. C# WPF

https://www.youtube.com/watch?v=PXkv7fmURnI

```xaml
<Window x:Class="Fw.DxfOCCView"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="DXF Viewer" Height="850" Width="1200">
    <Grid>
        <WindowsFormsHost x:Name="OcHost"/>
    </Grid>
</Window>
```
```csharp
using OCCTProxy;
using System.Windows;

namespace Fw
{
    public partial class DxfOCCView : Window
    {
        private ViewerHandle viewer;

        public DxfOCCView()
        {
            InitializeComponent();
        }

        public void InitializeViewer()
        {
            // Create a WinForms panel
            var panel = new System.Windows.Forms.Panel();
            panel.Dock = System.Windows.Forms.DockStyle.Fill;
            OcHost.Child = panel;

            // Wait until panel handle is ready
            panel.HandleCreated += (s, e) =>
            {
                panel.BeginInvoke((Action)(() =>
                {
                    // Create OCC viewer
                    viewer = OCCWrapper.CreateViewer((IntPtr)panel.Handle, panel.Width, panel.Height);

                    // Set black background
                    OCCWrapper.SetBackgroundColor(viewer.ViewPtr, 0, 0, 0);

                    // Draw a box
                    OCCWrapper.DrawBox(viewer.ContextPtr, 50, 50, 50);

                    // Fit the camera
                    OCCWrapper.FitAll(viewer.ViewPtr);

                    // Redraw
                    OCCWrapper.UpdateView(viewer.ContextPtr);
                }));
            };

            // Handle resize
            panel.Resize += (s, e) =>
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
```csharp
private ViewerHandle viewer;
//private Viewer* myViewer;

private void TestOCC_Click(object sender, RoutedEventArgs e)
{
    var dxfView = new DxfOCCView();
    dxfView.Title = "Test OCC";

    // Create WinForms panel inside WPF
    var panel = new System.Windows.Forms.Panel
    {
        Dock = System.Windows.Forms.DockStyle.Fill,
        BackColor = System.Drawing.Color.Black // optional, make sure the WinForms panel is black
    };
    dxfView.OcHost.Child = panel;

    dxfView.Loaded += (s, e2) =>
    {
        // Now the panel is already in the visual tree
        viewer = OCCWrapper.CreateViewer((IntPtr)panel.Handle, panel.Width, panel.Height);

        // Set black background
        OCCWrapper.SetBackgroundColor(viewer.ViewPtr, 0, 0, 0);

        // Draw the box
        OCCWrapper.DrawBox(viewer.ContextPtr, 10, 20, 30);

        // Fit all shapes
        OCCWrapper.FitAll(viewer.ViewPtr);

        // Force redraw
        var timer = new System.Windows.Forms.Timer();
        timer.Interval = 30; // ~30 FPS
        timer.Tick += (s, e) =>
        {
            if (viewer != null)
                OCCWrapper.UpdateView(viewer.ContextPtr);
        };
        timer.Start();
    };

    // Handle resizing
    panel.Resize += (s, e3) =>
    {
        if (viewer != null)
        {
            OCCWrapper.ResizeViewer(viewer.ContextPtr, panel.Width, panel.Height);
        }
    };

    dxfView.Show();
}
```


# 2. C++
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
    };
}

```
```cpp
#include "OCCWrapper.h"
#include <WNT_Window.hxx>
#include <OpenGl_GraphicDriver.hxx>
#include <V3d_Viewer.hxx>
#include <V3d_View.hxx>
#include <AIS_InteractiveContext.hxx>
#include <AIS_Shape.hxx>
#include <BRepPrimAPI_MakeBox.hxx>

using namespace OCCTProxy;

static Handle(V3d_View) gView;
static Handle(AIS_InteractiveContext) gContext;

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


void OCCWrapper::DrawBox(IntPtr contextPtr, double dx, double dy, double dz)
{
    Handle(AIS_InteractiveContext) context = static_cast<AIS_InteractiveContext*>(contextPtr.ToPointer());
    TopoDS_Shape box = BRepPrimAPI_MakeBox(dx, dy, dz).Shape();
    Handle(AIS_Shape) aisShape = new AIS_Shape(box);
    context->Display(aisShape, Standard_True);

    // Update the viewer immediately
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


```

