# C++ POTATOProxy
```cpp
#pragma once
using namespace System;

namespace POTATOProxy
{
    public ref class ViewerHandle
    {
    public:
        IntPtr ViewPtr;
        IntPtr ContextPtr;
    };

    public ref class Potato
    {
    public:
        static ViewerHandle^ CreateViewer(IntPtr hwnd, int width, int height);
        static void DrawBox(IntPtr contextPtr,
            double dx, double dy, double dz,  // box dimensions
            int r, int g, int b,               // box face color RGB
            double transparency,               // box face transparency (0-1)
            double edgeWidth,                  // edge thickness
            int er, int eg, int eb);           // edge color RGB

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
        static void ClearAllShapes(IntPtr contextPtr);
        
        static void RotateBoxAroundCenter(double angleX, double angleY);

    };
}

```
```cpp
#include "Potato.h"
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
#include <BRepBndLib.hxx>
#include <Bnd_Box.hxx>

using namespace POTATOProxy;

static Handle(V3d_View) gView;
static Handle(AIS_InteractiveContext) gContext;
static Handle(AIS_Shape) gBox;

static Handle(AIS_Shape) gAxisX;
static Handle(AIS_Shape) gAxisY;
static Handle(AIS_Shape) gAxisZ;


ViewerHandle^ Potato::CreateViewer(IntPtr hwnd, int width, int height)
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


void Potato::DrawBox(IntPtr contextPtr, double dx, double dy, double dz,
    int r, int g, int b, double transparency,
    double edgeWidth, int er, int eg, int eb)
{
    Handle(AIS_InteractiveContext) context = static_cast<AIS_InteractiveContext*>(contextPtr.ToPointer());
    if (context.IsNull()) return;

    // Create the box shape
    TopoDS_Shape box = BRepPrimAPI_MakeBox(dx, dy, dz).Shape();

    gBox = new AIS_Shape(box);

    // Face settings
    gBox->SetMaterial(Graphic3d_NOM_PLASTIC);
    gBox->SetColor(Quantity_Color(r / 255.0, g / 255.0, b / 255.0, Quantity_TOC_RGB));
    gBox->SetTransparency(transparency);

    // Edge settings using AIS_InteractiveObject attributes
    Handle(Prs3d_Drawer) drawer = gBox->Attributes();
    drawer->LineAspect()->SetColor(Quantity_Color(er / 255.0, eg / 255.0, eb / 255.0, Quantity_TOC_RGB));
    drawer->LineAspect()->SetWidth(edgeWidth);
    drawer->SetFaceBoundaryDraw(Standard_True);  // show edges

    // Display shape
    context->Display(gBox, Standard_True);
    context->SetDisplayMode(gBox, AIS_Shaded, Standard_True);

    context->UpdateCurrentViewer();
    gView->Redraw();
}

void Potato::SetBackgroundColor(IntPtr viewPtr, int r, int g, int b)
{
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer());
    view->SetBackgroundColor(Quantity_Color(r / 255.0, g / 255.0, b / 255.0, Quantity_TOC_RGB));
    view->Redraw();
}

void Potato::FitAll(IntPtr viewPtr)
{
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer());
    view->FitAll();
    view->Redraw();
}

void Potato::UpdateView(IntPtr contextPtr)
{
    Handle(AIS_InteractiveContext) context = static_cast<AIS_InteractiveContext*>(contextPtr.ToPointer());
    context->UpdateCurrentViewer();
    gView->Redraw();
}

void Potato::ResizeViewer(IntPtr contextPtr, int width, int height)
{
    Handle(V3d_View) view = gView;
    if (!view.IsNull() && view->Window()->IsMapped())
    {
        view->Window()->DoResize();   // update OpenGl window size
        view->MustBeResized();        // tell OCCT view to recompute projection
        view->Redraw();
    }
}

void Potato::StartRotation(IntPtr viewPtr, int x, int y)
{
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer());
    view->StartRotation(x, y);
}

void Potato::Rotate(IntPtr viewPtr, int x, int y)
{
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer());
    view->Rotation(x, y);
    view->Redraw();
}

void Potato::Pan(IntPtr viewPtr, int dx, int dy)
{
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer());
    view->Pan(dx, dy);
    view->Redraw();
}

// set zoom factor (note: SetZoom sets the zoom factor)
void Potato::Zoom(IntPtr viewPtr, double factor)
{
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer());
    view->SetZoom(factor);     // use SetZoom instead of Zoom(...)
    view->Redraw();
}

// Zoom around a screen point (mouse position) and set zoom factor
void Potato::ZoomAt(IntPtr viewPtr, int x, int y, double factor)
{
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer());
    // Place centers the view at pixel (x,y) and applies <factor> zoom
    view->Place(x, y, factor);
    view->Redraw();
}

void Potato::SetWireframe(IntPtr contextPtr)
{
    Handle(AIS_InteractiveContext) context = static_cast<AIS_InteractiveContext*>(contextPtr.ToPointer());
    if (!context.IsNull() && !gBox.IsNull())
    {
        context->SetDisplayMode(gBox, AIS_WireFrame, Standard_True);
        context->Update(gBox, Standard_True);
        gView->Redraw();
    }
}

void Potato::SetShaded(IntPtr contextPtr)
{
    Handle(AIS_InteractiveContext) context = static_cast<AIS_InteractiveContext*>(contextPtr.ToPointer());
    if (!context.IsNull() && !gBox.IsNull())
    {
        context->SetDisplayMode(gBox, AIS_Shaded, Standard_True);
        context->Update(gBox, Standard_True);
        gView->Redraw();
    }
}


void Potato::ShowAxisTriad(IntPtr contextPtr)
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


void Potato::HideAxisTriad(IntPtr contextPtr, IntPtr viewPtr)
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

void Potato::ClearAllShapes(IntPtr contextPtr)
{
    Handle(AIS_InteractiveContext) context = static_cast<AIS_InteractiveContext*>(contextPtr.ToPointer());
    if (context.IsNull()) return;

    context->EraseAll(Standard_True);
    context->UpdateCurrentViewer();
    gView->Redraw();
}

gp_Pnt GetShapeCenter(const TopoDS_Shape& shape)
{
    Bnd_Box bnd;
    BRepBndLib::Add(shape, bnd);

    Standard_Real xmin, ymin, zmin, xmax, ymax, zmax;
    bnd.Get(xmin, ymin, zmin, xmax, ymax, zmax);

    gp_Pnt center((xmin + xmax) / 2.0,
        (ymin + ymax) / 2.0,
        (zmin + zmax) / 2.0);
    return center;
}

void Potato::RotateBoxAroundCenter(double angleX, double angleY)
{
    if (gBox.IsNull()) return;

    gp_Pnt center = GetShapeCenter(gBox->Shape());

    gp_Trsf trsf;
    trsf.SetRotation(gp_Ax1(center, gp_Dir(0, 1, 0)), angleX); // rotate around Y
    gBox->SetLocalTransformation(trsf);

    gp_Trsf trsf2;
    trsf2.SetRotation(gp_Ax1(center, gp_Dir(1, 0, 0)), angleY); // rotate around X
    gBox->SetLocalTransformation(trsf2);

    gContext->Update(gBox, Standard_True);
    gView->Redraw();
}
```

# c# xaml
```xaml
<Window x:Class="Fw.DxfOCCView"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="OCC Viewer" Height="600" Width="800">
    <Grid>
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="200"/>
            <!-- Control panel -->
            <ColumnDefinition Width="*"/>
            <!-- OCC viewer -->
        </Grid.ColumnDefinitions>

        <!-- Control Panel -->
        <StackPanel Grid.Column="0" Orientation="Vertical" Background="#DDDDDD">
            <TextBlock Text="Width (X)" />
            <TextBox x:Name="TxtWidth" Text="10"/>
            <TextBlock Text="Height (Y)" />
            <TextBox x:Name="TxtHeight" Text="20"/>
            <TextBlock Text="Depth (Z)" />
            <TextBox x:Name="TxtDepth" Text="30"/>
            <TextBlock Text="Box Color (R,G,B)" />
            <TextBox x:Name="TxtBoxColor" Text="255,0,0"/>
            <TextBlock Text="Transparency (0-1)" />
            <TextBox x:Name="TxtTransparency" Text="0"/>
            <TextBlock Text="Edge Thickness" />
            <TextBox x:Name="TxtEdgeThickness" Text="1"/>
            <TextBlock Text="Edge Color (R,G,B)" />
            <TextBox x:Name="TxtEdgeColor" Text="0,0,0"/>
            <!-- Wireframe & Shaded Buttons -->
            <StackPanel Orientation="Horizontal" Background="Transparent" HorizontalAlignment="Center" VerticalAlignment="Top" Margin="5,5,5,5">
                <Button x:Name="BtnWireframe" Content="Wireframe" Width="90" Margin="5"/>
                <Button x:Name="BtnShaded" Content="Shaded" Width="90" Margin="5"/>
            </StackPanel>
            <StackPanel Orientation="Horizontal" Background="Transparent" HorizontalAlignment="Center" VerticalAlignment="Top" Margin="5,5,5,5">
                <Button x:Name="AutoRotate" Content="Rotate" Click="StartAutoRotate" Width="90" Margin="5"/>
                <Button x:Name="StopRotate" Content="Stop" Click="StopAutoRotate" Width="90" Margin="5"/>
            </StackPanel>
        </StackPanel>

        <!-- WinForms OCC viewer -->
        <WindowsFormsHost Grid.Column="1" x:Name="OcHost" HorizontalAlignment="Stretch" VerticalAlignment="Stretch"/>

        
    </Grid>
</Window>

```

# c# code behind
```csharp
using System;
using System.Windows;
using System.Windows.Forms.Integration;
using System.Windows.Forms;
using System.Threading;
using POTATOProxy;
using MessageBox = System.Windows.MessageBox;

namespace Fw
{
    public partial class DxfOCCView : Window
    {
        private ViewerHandle viewer;
        

        public DxfOCCView()
        {
            InitializeComponent();
            InitializeViewer();

            TxtWidth.TextChanged += (s, e) => UpdateBoxFromUI();
            TxtHeight.TextChanged += (s, e) => UpdateBoxFromUI();
            TxtDepth.TextChanged += (s, e) => UpdateBoxFromUI();
            TxtBoxColor.TextChanged += (s, e) => UpdateBoxFromUI();
            TxtTransparency.TextChanged += (s, e) => UpdateBoxFromUI();
            TxtEdgeThickness.TextChanged += (s, e) => UpdateBoxFromUI();
            TxtEdgeColor.TextChanged += (s, e) => UpdateBoxFromUI();

        }

        public void InitializeViewer()
        {
            Title = "POTATO";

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
                viewer = Potato.CreateViewer((IntPtr)panel.Handle, panel.Width, panel.Height);

                // Set black background
                Potato.SetBackgroundColor(viewer.ViewPtr, 0, 0, 0);

                // Draw initial box
                UpdateBoxFromUI();

                // Fit all shapes
                Potato.FitAll(viewer.ViewPtr);

                // setup buttons (after viewer exists)
                BtnWireframe.Click += (s3, e3) =>
                {
                    if (viewer != null && viewer.ContextPtr != IntPtr.Zero)
                    {
                        Potato.SetWireframe(viewer.ContextPtr);
                    }

                };

                BtnShaded.Click += (s4, e4) =>
                {
                    if (viewer != null && viewer.ContextPtr != IntPtr.Zero)
                        Potato.SetShaded(viewer.ContextPtr);
                };

                Potato.ShowAxisTriad(viewer.ContextPtr);

                // Force redraw
                var timer = new System.Windows.Forms.Timer();
                timer.Interval = 30; // ~30 FPS
                timer.Tick += (s, e) =>
                {
                    if (viewer != null)
                    {
                        Potato.UpdateView(viewer.ContextPtr);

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
                        Potato.StartRotation(viewer.ViewPtr, e.X, e.Y);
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
                        Potato.Rotate(viewer.ViewPtr, e.X, e.Y);
                    }
                    else if (e.Button == MouseButtons.Middle) // Pan
                    {
                        int dx = e.X - lastPos.X;
                        int dy = e.Y - lastPos.Y;
                        if (dx != 0 || dy != 0)  // 🔹 only pan when movement exists
                        {
                            Potato.Pan(viewer.ViewPtr, dx, -dy); // invert Y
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
                    Potato.Zoom(viewer.ViewPtr, factor);
                };


            };

            // Handle resizing
            panel.Resize += (s, e3) =>
            {
                if (viewer != null)
                {
                    Potato.ResizeViewer(viewer.ContextPtr, panel.Width, panel.Height);
                }
            };



        }

        private void UpdateBoxFromUI()
        {
            if (viewer == null || viewer.ContextPtr == IntPtr.Zero) return;

            try
            {

                Potato.ClearAllShapes(viewer.ContextPtr);

                double dx = double.Parse(TxtWidth.Text);
                double dy = double.Parse(TxtHeight.Text);
                double dz = double.Parse(TxtDepth.Text);

                // Box color
                var boxColorParts = TxtBoxColor.Text.Split(',').Select(s => int.Parse(s.Trim())).ToArray();
                int r = boxColorParts[0];
                int g = boxColorParts[1];
                int b = boxColorParts[2];

                // Transparency
                double transparency = double.Parse(TxtTransparency.Text);

                // Edge thickness
                double edgeWidth = double.Parse(TxtEdgeThickness.Text);

                // Edge color
                var edgeColorParts = TxtEdgeColor.Text.Split(',').Select(s => int.Parse(s.Trim())).ToArray();
                int er = edgeColorParts[0];
                int eg = edgeColorParts[1];
                int eb = edgeColorParts[2];

                Potato.DrawBox(
                    viewer.ContextPtr,
                    dx, dy, dz,
                    r, g, b,
                    transparency,
                    edgeWidth,
                    er, eg, eb
                );

                Potato.FitAll(viewer.ViewPtr);
            }
            catch (Exception ex)
            {
                MessageBox.Show($"Invalid input: {ex.Message}");
            }
        }

        private System.Windows.Forms.Timer autoRotateTimer; // class-level
        private bool autoRotate = false;

        private void StartAutoRotate(object sender, RoutedEventArgs e)
        {
            if (viewer == null || autoRotate) return;

            autoRotate = true;

            double angleX = 0;
            double angleY = 0;

            // Use class-level timer
            autoRotateTimer = new System.Windows.Forms.Timer();
            autoRotateTimer.Interval = 30; // ~30 FPS
            autoRotateTimer.Tick += (s, e2) =>
            {
                angleX += 0.02; // radians per tick
                angleY += 0.01;

                Potato.RotateBoxAroundCenter(angleX, angleY);
            };
            autoRotateTimer.Start();
        }

        private void StopAutoRotate(object sender, RoutedEventArgs e)
        {
            if (autoRotateTimer != null)
            {
                autoRotateTimer.Stop();
                autoRotateTimer.Dispose();
                autoRotateTimer = null;
            }
            autoRotate = false;
        }




    }
}

```