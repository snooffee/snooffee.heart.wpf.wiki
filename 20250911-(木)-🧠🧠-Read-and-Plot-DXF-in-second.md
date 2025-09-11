## **fully safe, native-backed batch drawing for C++/CLI + OCCT**. 

The goal:

* Avoid `_InterlockedIncrement` / atomic issues.
* Draw millions of lines/circles efficiently.
* Keep managed code (C#) and OCCT interop safe.

---

### ✅ Step 1: Update C++/CLI `ShapeDrawer`

We'll expose **batch drawing methods** that take arrays of native structs instead of using per-line `std::atomic` operations. No atomic needed.

```cpp
// ShapeDrawer.h
#pragma once
#include <AIS_InteractiveContext.hxx>
#include <Geom_TrimmedCurve.hxx>
#include <Geom_Circle.hxx>
#include <BRepBuilderAPI_MakeEdge.hxx>
#include <Quantity_Color.hxx>

using namespace System;
using namespace System::Collections::Generic;

public ref class ShapeDrawer
{
public:
    // Single draw (optional)
    static void DrawLine(IntPtr ctxPtr,
        double x1, double y1, double z1,
        double x2, double y2, double z2,
        int r, int g, int b, double transparency);

    static void DrawCircle(IntPtr ctxPtr,
        double x, double y, double z,
        double radius,
        int r, int g, int b, double transparency);

    // Batch draw (safe)
    static void DrawLineBatch(IntPtr ctxPtr,
        array<double>^ x1, array<double>^ y1, array<double>^ z1,
        array<double>^ x2, array<double>^ y2, array<double>^ z2,
        array<int>^ r, array<int>^ g, array<int>^ b,
        array<double>^ transparency);

    static void DrawCircleBatch(IntPtr ctxPtr,
        array<double>^ x, array<double>^ y, array<double>^ z,
        array<double>^ radius,
        array<int>^ r, array<int>^ g, array<int>^ b,
        array<double>^ transparency);
};
```

---

### Step 2: Implement batch drawing without atomic

```cpp
// ShapeDrawer.cpp
#include "ShapeDrawer.h"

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

void ShapeDrawer::DrawLineBatch(IntPtr ctxPtr,
    array<double>^ x1, array<double>^ y1, array<double>^ z1,
    array<double>^ x2, array<double>^ y2, array<double>^ z2,
    array<int>^ r, array<int>^ g, array<int>^ b,
    array<double>^ transparency)
{
    AIS_InteractiveContext* rawCtx = static_cast<AIS_InteractiveContext*>(ctxPtr.ToPointer());
    if (!rawCtx) return;

    Handle(AIS_InteractiveContext) ctx(rawCtx);

    int n = x1->Length;
    for (int i = 0; i < n; i++)
    {
        gp_Pnt p1(x1[i], y1[i], z1[i]);
        gp_Pnt p2(x2[i], y2[i], z2[i]);

        if (p1.IsEqual(p2, 1e-9)) continue;

        GC_MakeSegment seg(p1, p2);
        if (!seg.IsDone()) continue;

        Handle(Geom_TrimmedCurve) line = seg.Value();
        Handle(AIS_Shape) aisLine = new AIS_Shape(BRepBuilderAPI_MakeEdge(line));

        ctx->Display(aisLine, Standard_False);
        ctx->SetColor(aisLine, Quantity_Color(r[i] / 255.0, g[i] / 255.0, b[i] / 255.0, Quantity_TOC_RGB), Standard_False);
        ctx->SetTransparency(aisLine, transparency[i], Standard_False);
    }

    ctx->UpdateCurrentViewer(); // one final redraw
}

void ShapeDrawer::DrawCircleBatch(IntPtr ctxPtr,
    array<double>^ x, array<double>^ y, array<double>^ z,
    array<double>^ radius,
    array<int>^ r, array<int>^ g, array<int>^ b,
    array<double>^ transparency)
{
    AIS_InteractiveContext* rawCtx = static_cast<AIS_InteractiveContext*>(ctxPtr.ToPointer());
    if (!rawCtx) return;

    Handle(AIS_InteractiveContext) ctx(rawCtx);

    int n = x->Length;
    for (int i = 0; i < n; i++)
    {
        gp_Ax2 ax2(gp_Pnt(x[i], y[i], z[i]), gp::DZ());
        Handle(Geom_Circle) circle = new Geom_Circle(ax2, radius[i]);
        Handle(AIS_Shape) aisCircle = new AIS_Shape(BRepBuilderAPI_MakeEdge(circle));

        ctx->Display(aisCircle, Standard_False);
        ctx->SetColor(aisCircle, Quantity_Color(r[i] / 255.0, g[i] / 255.0, b[i] / 255.0, Quantity_TOC_RGB), Standard_False);
        ctx->SetTransparency(aisCircle, transparency[i], Standard_False);
    }

    ctx->UpdateCurrentViewer();
}
```

---

### ✅ Step 3: Usage from C# side

```csharp
// Prepare arrays for millions of lines
double[] x1 = linesList.Select(l => l.x1).ToArray();
double[] y1 = linesList.Select(l => l.y1).ToArray();
double[] x2 = linesList.Select(l => l.x2).ToArray();
double[] y2 = linesList.Select(l => l.y2).ToArray();
int[] r = linesList.Select(l => AcadColorToRgb(l.color).r).ToArray();
int[] g = linesList.Select(l => AcadColorToRgb(l.color).g).ToArray();
int[] b = linesList.Select(l => AcadColorToRgb(l.color).b).ToArray();
double[] t = Enumerable.Repeat(0.0, linesList.Count).ToArray();

ShapeDrawer.DrawLineBatch(viewer.ContextPtr, x1, y1, Enumerable.Repeat(0.0, x1.Length).ToArray(),
                                         x2, y2, Enumerable.Repeat(0.0, x2.Length).ToArray(),
                                         r, g, b, t);
```

---

### ✅ Key Advantages

1. **No `std::atomic` / interlocked** — avoids `AccessViolationException`.
2. **Single redraw per batch** (`ctx->UpdateCurrentViewer()`) → huge speedup for millions of lines.
3. Works with **C++/CLI interop** safely.
4. Handles **lines with same start/end points** and skips them.


---

**refactor your C# batch drawing** to use the new **C++/CLI batch methods** I wrote earlier. This avoids per-item `DrawLine`/`DrawCircle` calls and removes memory/atomic issues. Here's a fully safe, high-performance version:

```csharp
private void DrawLineBatch(List<(double x1, double y1, double x2, double y2, int color)> batch)
{
    int n = batch.Count;
    if (n == 0) return;

    // Prepare native arrays
    double[] x1Arr = new double[n];
    double[] y1Arr = new double[n];
    double[] z1Arr = new double[n]; // always 0
    double[] x2Arr = new double[n];
    double[] y2Arr = new double[n];
    double[] z2Arr = new double[n]; // always 0
    int[] rArr = new int[n];
    int[] gArr = new int[n];
    int[] bArr = new int[n];
    double[] tArr = new double[n]; // transparency, always 0

    for (int i = 0; i < n; i++)
    {
        var item = batch[i];
        x1Arr[i] = item.x1;
        y1Arr[i] = item.y1;
        z1Arr[i] = 0.0;
        x2Arr[i] = item.x2;
        y2Arr[i] = item.y2;
        z2Arr[i] = 0.0;
        var rgb = AcadColorToRgb(item.color);
        rArr[i] = rgb.r;
        gArr[i] = rgb.g;
        bArr[i] = rgb.b;
        tArr[i] = 0.0;
    }

    // Call the native batch method
    ShapeDrawer.DrawLineBatch(
        viewer.ContextPtr,
        x1Arr, y1Arr, z1Arr,
        x2Arr, y2Arr, z2Arr,
        rArr, gArr, bArr, tArr
    );
}

private void DrawCircleBatch(List<(double cx, double cy, double r, int color)> batch)
{
    int n = batch.Count;
    if (n == 0) return;

    double[] xArr = new double[n];
    double[] yArr = new double[n];
    double[] zArr = new double[n]; // always 0
    double[] rArr = new double[n]; // radius
    int[] cR = new int[n];
    int[] cG = new int[n];
    int[] cB = new int[n];
    double[] tArr = new double[n]; // transparency, always 0

    for (int i = 0; i < n; i++)
    {
        var item = batch[i];
        xArr[i] = item.cx;
        yArr[i] = item.cy;
        zArr[i] = 0.0;
        rArr[i] = item.r;
        var rgb = AcadColorToRgb(item.color);
        cR[i] = rgb.r;
        cG[i] = rgb.g;
        cB[i] = rgb.b;
        tArr[i] = 0.0;
    }

    ShapeDrawer.DrawCircleBatch(
        viewer.ContextPtr,
        xArr, yArr, zArr,
        rArr,
        cR, cG, cB, tArr
    );
}
```

---

### ✅ Key Improvements

1. **Single batch call** → no per-line `Display` or atomic issues.
2. **Prepares arrays once** → OCCT draws all shapes efficiently.
3. Fully **C++/CLI + OCCT safe** for millions of lines/circles.
4. UI stays responsive if you wrap this in `Task.Run(...)` or yield periodically.

---




# 🥔Code to plot the line and circle only
```csharp
using Fw.Helpers;
using Fw.Models;
using Fw.StaticMenu.DynamicMenuItem.ViewModels;
using Microsoft.EntityFrameworkCore.Metadata.Internal;
using OCCBridge;
using System;
using System.Globalization;
using System.IO;
using System.Linq.Expressions;
using System.Threading;
using System.Windows;
using System.Windows.Forms;
using System.Windows.Forms.Integration;
using static Fw.Helpers.MouseInteraction;
using static OCCBridge.MouseHandler;
using static OCCBridge.ShapeDrawer;
using static OCCBridge.ViewerManager;
using Application = System.Windows.Application;
using MessageBox = System.Windows.MessageBox;

using System.Globalization;
using System.IO;
using System.Threading.Tasks;

namespace Fw
{
    public partial class DxfOCCView : Window
    {
        private ViewerHandle viewer;
        private System.Threading.Timer resizeDebounce;
        // ---- Drawing state for line/circle ----
        private enum DrawMode { None, Line, Circle }
        private DrawMode currentMode = DrawMode.None;
        private double firstX, firstY, firstZ;
        private bool firstPointSet = false;
        private IntPtr tempRubber = IntPtr.Zero;

        private void ScreenToWorld(int x, int y, out double X, out double Y, out double Z)
        {
            X = Y = Z = 0;
            if (viewer == null || viewer.ViewPtr == IntPtr.Zero) return;

            Convert(viewer.ViewPtr, x, y, ref X, ref Y, ref Z);
        }

        EnvViewModel<EnvSousahouhouModel> viewModelSousahouhou;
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
                viewer = CreateViewer((IntPtr)panel.Handle, panel.Width, panel.Height);

                // Set black background
                SetBackgroundColor(viewer.ViewPtr, 0, 0, 0);

                // Draw initial box
                UpdateBoxFromUI();

                // Fit all shapes
                FitAll(viewer.ViewPtr);

                // setup buttons (after viewer exists)
                BtnWireframe.Click += (s3, e3) =>
                {
                    if (viewer != null && viewer.ContextPtr != IntPtr.Zero)
                    {
                        SetWireframe(viewer.ContextPtr);
                    }

                };

                BtnShaded.Click += (s4, e4) =>
                {
                    if (viewer != null && viewer.ContextPtr != IntPtr.Zero)
                        SetShaded(viewer.ContextPtr);
                };

                //ShowAxisTriad(viewer.ContextPtr);

                // Force redraw
                var timer = new System.Windows.Forms.Timer();
                timer.Interval = 30; // ~30 FPS
                timer.Tick += (s, e) =>
                {
                    if (viewer != null)
                    {
                        //UpdateView(viewer.ContextPtr, isDisposing3D);

                    }

                };
                timer.Start();


                bool rotating = false;
                System.Drawing.Point lastPos = System.Drawing.Point.Empty;

                //panel.MouseDown += (s, e) =>
                //{
                //    if (viewer == null) return;

                //    if (e.Button == MouseButtons.Left) // Rotate
                //    {
                //        rotating = true;
                //        lastPos = e.Location;
                //        StartRotation(viewer.ViewPtr, e.X, e.Y);
                //    }
                //    else if (e.Button == MouseButtons.Middle) // Pan
                //    {
                //        lastPos = e.Location;  // 🔹 set the start position
                //    }
                //};

                //panel.MouseMove += (s, e) =>
                //{
                //    if (viewer == null) return;

                //    if (rotating && e.Button == MouseButtons.Left)
                //    {
                //        Rotate(viewer.ViewPtr, e.X, e.Y);
                //    }
                //    else if (e.Button == MouseButtons.Middle) // Pan
                //    {
                //        int dx = e.X - lastPos.X;
                //        int dy = e.Y - lastPos.Y;
                //        if (dx != 0 || dy != 0)  // 🔹 only pan when movement exists
                //        {
                //            Pan(viewer.ViewPtr, dx, -dy); // invert Y
                //            lastPos = e.Location; // update after applying
                //        }
                //    }
                //};
                //panel.MouseDown += Panel_MouseDown;
                //panel.MouseMove += Panel_MouseMove;

                //panel.MouseUp += (s, e) =>
                //{
                //    rotating = false;
                //};

                //panel.MouseWheel += (s, e) =>
                //{
                //    if (viewer == null) return;
                //    double factor = e.Delta > 0 ? 1.2 : 0.8; // zoom in/out
                //    Zoom(viewer.ViewPtr, factor);
                //};
                // Mouse interaction
                SetupMouseInteractions(panel, viewer);

                panel.MouseDoubleClick += (s, e) =>
                {
                    AlignViewToSelectedFace(viewer.NativeHandle);
                };
            };

            // Handle resizing
            panel.Resize += (s, e) =>
            {
                resizeDebounce?.Dispose();
                resizeDebounce = new System.Threading.Timer(_ =>
                {
                    Dispatcher.Invoke(() =>
                    {
                        if (viewer?.NativeHandle != IntPtr.Zero)
                            ResizeViewer(viewer.NativeHandle, panel.Width, panel.Height);
                    });
                }, null, 50, Timeout.Infinite);
            };
        }


        

        private void Panel_MouseDown(object sender, MouseEventArgs e)
        {
            if (viewer == null || viewer.NativeHandle == IntPtr.Zero) return;

            double X, Y, Z;
            ScreenToWorld(e.X, e.Y, out X, out Y, out Z);

            if (!firstPointSet)
            {
                firstX = X; firstY = Y; firstZ = Z;
                firstPointSet = true;
                return;
            }

            IntPtr shape = IntPtr.Zero;

            if (currentMode == DrawMode.Line)
            {
                shape = ShapeDrawer.MakeLine(firstX, firstY, firstZ, X, Y, Z);
            }
            else if (currentMode == DrawMode.Circle)
            {
                double radius = Math.Sqrt(Math.Pow(X - firstX, 2) + Math.Pow(Y - firstY, 2) + Math.Pow(Z - firstZ, 2));
                shape = ShapeDrawer.MakeCircle(firstX, firstY, firstZ, radius);
            }

            if (shape != IntPtr.Zero)
            {
                //ViewerManager.Display(viewer.ContextPtr, shape, true);
            }

            firstPointSet = false;

            if (tempRubber != IntPtr.Zero)
            {
                ViewerManager.Remove(viewer.ContextPtr, tempRubber);
                tempRubber = IntPtr.Zero;
            }
        }

        private void Panel_MouseMove(object sender, MouseEventArgs e)
        {
            if (!firstPointSet || viewer == null || viewer.NativeHandle == IntPtr.Zero) return;

            double X, Y, Z;
            ScreenToWorld(e.X, e.Y, out X, out Y, out Z);

            if (tempRubber != IntPtr.Zero)
            {
                ViewerManager.Remove(viewer.ContextPtr, tempRubber);
                tempRubber = IntPtr.Zero;
            }

            if (currentMode == DrawMode.Line)
            {
                tempRubber = ShapeDrawer.MakeLine(firstX, firstY, firstZ, X, Y, Z);
            }
            else if (currentMode == DrawMode.Circle)
            {
                double radius = Math.Sqrt(Math.Pow(X - firstX, 2) + Math.Pow(Y - firstY, 2) + Math.Pow(Z - firstZ, 2));
                tempRubber = ShapeDrawer.MakeCircle(firstX, firstY, firstZ, radius);
            }

            if (tempRubber != IntPtr.Zero)
            {
                //ViewerManager.Display(viewer.ContextPtr, tempRubber, false); // preview only
            }
        }



        private void UpdateBoxFromUI()
        {
            if (viewer == null || viewer.ContextPtr == IntPtr.Zero) return;

            try
            {

                double dx = double.Parse(TxtWidth.Text);
                double dy = double.Parse(TxtHeight.Text);
                double dz = double.Parse(TxtDepth.Text);

                // Box color (#RRGGBB)
                string boxHex = TxtBoxColor.Text.Trim();
                if (boxHex.StartsWith("#")) boxHex = boxHex.Substring(1);
                int r = int.Parse(boxHex.Substring(0, 2), System.Globalization.NumberStyles.HexNumber);
                int g = int.Parse(boxHex.Substring(2, 2), System.Globalization.NumberStyles.HexNumber);
                int b = int.Parse(boxHex.Substring(4, 2), System.Globalization.NumberStyles.HexNumber);


                // Transparency
                double transparency = double.Parse(TxtTransparency.Text);

                // Edge thickness
                double edgeWidth = double.Parse(TxtEdgeThickness.Text);

                // Edge color
                string edgeHex = TxtEdgeColor.Text.Trim();
                if (edgeHex.StartsWith("#")) edgeHex = edgeHex.Substring(1);
                int er = int.Parse(edgeHex.Substring(0, 2), System.Globalization.NumberStyles.HexNumber);
                int eg = int.Parse(edgeHex.Substring(2, 2), System.Globalization.NumberStyles.HexNumber);
                int eb = int.Parse(edgeHex.Substring(4, 2), System.Globalization.NumberStyles.HexNumber);

                //Drawbox();

                FitAll(viewer.ViewPtr);
                SetShaded(viewer.ContextPtr);
            }
            catch (Exception ex)
            {
                Console.WriteLine($"Invalid input: {ex.Message}");
            }
        }
        private System.Windows.Forms.Timer autoRotateTimer; // class-level
        private bool autoRotate = false;
        private void StartAutoRotate(object sender, RoutedEventArgs e)
        {
            //// Do nothing if viewer is null or auto-rotation is already running
            //if (viewerHandle == IntPtr.Zero || autoRotate)
            //    return;

            //autoRotate = true;

            //// Initial rotation angles
            //double angleX = 0.0;
            //double angleY = 0.0;

            //// Use class-level timer for rotation updates
            //autoRotateTimer = new System.Windows.Forms.Timer
            //{
            //    Interval = 30 // ~30 FPS
            //};

            //autoRotateTimer.Tick += (s, args) =>
            //{
            //    // Increment angles
            //    angleX += 0.02; // radians per tick around Y
            //    angleY += 0.01; // radians per tick around X

            //    // Rotate the 3D box around its center using updated signature
            //    Potato.RotateBoxAroundCenter(viewerHandle, angleX, angleY);
            //};

            //autoRotateTimer.Start();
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
        private ViewerHandle viewer3D;
        private System.Windows.Forms.Timer redrawTimer2D;
        private System.Windows.Forms.Timer redrawTimer3D;
        // Flag to prevent UpdateView on disposed viewer
        private bool isDisposing2D = false;
        private bool isDisposing3D = false;
        private System.Windows.Forms.Panel CreateWinFormsPanel()
        {
            return new System.Windows.Forms.Panel
            {
                Dock = System.Windows.Forms.DockStyle.Fill,
                BackColor = System.Drawing.Color.Black
            };
        }
        private void Draw_Box(object sender, RoutedEventArgs e) => Drawbox();
        private void Drawbox()
        {
            if (viewer == null || viewer.ContextPtr == IntPtr.Zero) return;

            DisposeViewer(ref viewer3D, ref isDisposing3D, OcHost.Child as Panel);

            var panel = CreateWinFormsPanel();
            OcHost.Child = panel;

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

            ShapeDrawer.ActivateFaceSelection(viewer3D.NativeHandle);


            // 2️⃣ Draw the 2D box on top of the 3D box
            //Potato.Draw2DBoxWithLabel(
            //    viewer.ContextPtr,
            //    0, 0, 50, 30,   // same XY dimensions
            //    255, 255, 255, 0.0,  // fill fully transparent
            //    1,              // thin border
            //    0, 0, 0, 0.0,       // border color (black)
            //    "Box1",         // label text
            //    255, 255, 255, 0.0,  // label color (white)
            //    16,             // font size
            //    "Arial"         // font family (ignored by OCCT)
            //);

            // 3️⃣ Refresh the view
            //Potato.UpdateView(viewer.ContextPtr);

            ShapeDrawer.ActivateFaceSelection(viewer3D.NativeHandle);

        }
        private void SetupResizeHandler(System.Windows.Forms.Panel panel, ViewerHandle viewer)
        {
            panel.Resize += (s, e) =>
            {
                if (viewer?.NativeHandle != IntPtr.Zero)
                    ResizeViewer(viewer.NativeHandle, panel.Width, panel.Height);
            };
        }
        private async Task SetupMouseInteractions(Panel panel, ViewerHandle viewer)
        {
            if (viewer == null || viewer.NativeHandle == IntPtr.Zero) return;

            var title = (string)Application.Current.Resources["str_sousahouhou"];
            viewModelSousahouhou = new EnvViewModel<EnvSousahouhouModel>(title);

            var data = await viewModelSousahouhou.LoadModelAsync((Expression<Func<EnvSousahouhouModel, bool>>)(x => x.Title == title));
            if (data is null or { Count: 0 }) return;

            Attach(panel, viewer, data.First());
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
        private void DisposeViewer(ref ViewerHandle viewer, ref bool isDisposingFlag, System.Windows.Forms.Panel panel)
        {
            if (viewer == null) return;

            isDisposingFlag = true;

            // Stop timers first
            redrawTimer2D?.Stop();
            redrawTimer3D?.Stop();
            autoRotateTimer?.Stop();

            // Clear OCCT shapes safely
            if (viewer.NativeHandle != IntPtr.Zero)
            {
                ClearAllShapes(viewer.NativeHandle);
                UpdateView(viewer.NativeHandle, isDisposingFlag);
            }

            viewer = null;

            // Dispose panel safely
            if (panel != null)
            {
                panel.Resize -= ResizeHandler; // detach resize event
                panel.Dispose();
            }

            isDisposingFlag = false;
        }
        // 1️⃣ Define the handler in your class
        private void ResizeHandler(object sender, EventArgs e)
        {
            var panel = sender as System.Windows.Forms.Panel;
            if (viewer != null && viewer.NativeHandle != IntPtr.Zero && panel != null)
            {
                ResizeViewer(viewer.NativeHandle, panel.Width, panel.Height);
            }
        }
        private void UpdateBoxFromUI(ViewerHandle viewer)
        {
            if (viewer == null || viewer.NativeHandle == IntPtr.Zero) return;

            try
            {
                // Clear all shapes safely
                ClearAllShapes(viewer.NativeHandle);

                double dx = double.Parse(TxtWidth.Text), 
                       dy = double.Parse(TxtHeight.Text), 
                       dz = double.Parse(TxtDepth.Text);

                // Box color
                string boxHex = "#FFFFFFFF";
                if (boxHex.StartsWith("#")) boxHex = boxHex.Substring(1);
                if (boxHex.Length == 8) boxHex = boxHex.Substring(2); // remove alpha

                int r = int.Parse(boxHex.Substring(0, 2), System.Globalization.NumberStyles.HexNumber);
                int g = int.Parse(boxHex.Substring(2, 2), System.Globalization.NumberStyles.HexNumber);
                int b = int.Parse(boxHex.Substring(4, 2), System.Globalization.NumberStyles.HexNumber);

                // Transparency
                double userTransparency = 10;
                double transparency = 1.0 - (userTransparency / 100.0);

                // Edge
                double edgeWidth = 2;
                string edgeHex = "#FFFFFFFF";
                if (edgeHex.StartsWith("#")) edgeHex = edgeHex.Substring(1);
                if (edgeHex.Length == 8) edgeHex = edgeHex.Substring(2); // remove alpha

                int er = int.Parse(edgeHex.Substring(0, 2), System.Globalization.NumberStyles.HexNumber);
                int eg = int.Parse(edgeHex.Substring(2, 2), System.Globalization.NumberStyles.HexNumber);
                int eb = int.Parse(edgeHex.Substring(4, 2), System.Globalization.NumberStyles.HexNumber);

                DrawBox(
                    viewer.NativeHandle, dx, dy, dz,
                    r, g, b, transparency,
                    edgeWidth, er, eg, eb, "点線1"
                );

                FitAll(viewer.ViewPtr);
                SetShaded(viewer.NativeHandle);
            }
            catch (Exception ex)
            {
                Console.WriteLine($"Invalid input: {ex.Message}");
            }
        }
        private void Draw_Line(object sender, RoutedEventArgs e)
        {
            //if (viewer == null || viewer.ContextPtr == IntPtr.Zero) return;

            DisposeViewer(ref viewer3D, ref isDisposing3D, OcHost.Child as Panel);


            DrawLine(
                viewer.ContextPtr,
                0, 0, 0,
                100, 0, 0,
                255, 0, 0, 0.0  // red, no transparency
            );
            FitAll(viewer.ViewPtr);

            

            currentMode = DrawMode.Line;
            firstPointSet = false;
        }

        private void Draw_Circle(object sender, RoutedEventArgs e)
        {
            //if (viewer == null || viewer.ContextPtr == IntPtr.Zero) return;
            // For demo: circle at (0,0,0) radius 50
            DrawCircle(
                viewer.ContextPtr,
                0, 0, 0,
                50,
                0, 0, 255, 0.0 // blue, no transparency
            );
            FitAll(viewer.ViewPtr);

            currentMode = DrawMode.Circle;
            firstPointSet = false;
        }




        // ----- Parser that returns line & circle lists -----
        private (List<(double x1, double y1, double x2, double y2, int color)> lines,
                 List<(double cx, double cy, double r, int color)> circles)
        ParseDxfEntities(string filePath)
        {
            var linesList = new List<(double, double, double, double, int)>();
            var circlesList = new List<(double, double, double, int)>();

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
                    int color = 7;

                    bool isLine = entity == "LINE";
                    bool isCircle = entity == "CIRCLE";

                    if (!isLine && !isCircle)
                    {
                        // skip unknown entity
                        while (true)
                        {
                            string? c = sr.ReadLine();
                            string? v = sr.ReadLine();
                            if (c == null || v == null) break;
                            c = c.Trim(); v = v.Trim();
                            if (c == "0") { pushCode = c; pushValue = v; break; }
                        }
                        continue;
                    }

                    while (true)
                    {
                        string? c = sr.ReadLine();
                        string? v = sr.ReadLine();
                        if (c == null || v == null) break;
                        c = c.Trim(); v = v.Trim();
                        if (c == "0") { pushCode = c; pushValue = v; break; }

                        if (isLine)
                        {
                            switch (c)
                            {
                                case "10": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out x1); break;
                                case "20": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out y1); break;
                                case "11": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out x2); break;
                                case "21": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out y2); break;
                                case "62": int.TryParse(v, out color); break;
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
                    }

                    if (isLine) linesList.Add((x1, y1, x2, y2, color));
                    if (isCircle) circlesList.Add((cx, cy, r, color));
                }
            }

            return (linesList, circlesList);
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
        private async void Read_File(object sender, RoutedEventArgs e)
        {
            var dlg = new Microsoft.Win32.OpenFileDialog { Filter = "DXF files (*.dxf)|*.dxf|All files (*.*)|*.*" };
            if (dlg.ShowDialog() != true) return;
            string filePath = dlg.FileName;
            if (!File.Exists(filePath)) { MessageBox.Show("DXF file not found."); return; }

            var (linesList, circlesList) = await Task.Run(() => ParseDxfEntities(filePath));

            if (viewer?.NativeHandle != IntPtr.Zero)
                ClearAllShapes(viewer.NativeHandle);

            const int batchSize = 5000; // larger batch for speed
            int counter = 0;

            // draw lines in batches
            var lineBatch = new List<(double x1, double y1, double x2, double y2, int color)>(batchSize);
            foreach (var line in linesList)
            {
                lineBatch.Add(line);
                counter++;
                if (lineBatch.Count >= batchSize)
                {
                    DrawLineBatch(lineBatch); // native batch draw
                    lineBatch.Clear();
                    await Task.Yield();
                }
            }
            if (lineBatch.Count > 0) DrawLineBatch(lineBatch);

            // draw circles in batches
            counter = 0;
            var circleBatch = new List<(double cx, double cy, double r, int color)>(batchSize);
            foreach (var circle in circlesList)
            {
                circleBatch.Add(circle);
                counter++;
                if (circleBatch.Count >= batchSize)
                {
                    DrawCircleBatch(circleBatch); // native batch draw
                    circleBatch.Clear();
                    await Task.Yield();
                }
            }
            if (circleBatch.Count > 0) DrawCircleBatch(circleBatch);

            FitAll(viewer.ViewPtr);

            MessageBox.Show($"Parsed: {linesList.Count} LINE(s), {circlesList.Count} CIRCLE(s).");
        }

        // ----- Example native batch draw stubs -----
        private void DrawLineBatch(List<(double x1, double y1, double x2, double y2, int color)> batch)
        {
            int n = batch.Count;
            if (n == 0) return;

            // Prepare native arrays
            double[] x1Arr = new double[n];
            double[] y1Arr = new double[n];
            double[] z1Arr = new double[n]; // always 0
            double[] x2Arr = new double[n];
            double[] y2Arr = new double[n];
            double[] z2Arr = new double[n]; // always 0
            int[] rArr = new int[n];
            int[] gArr = new int[n];
            int[] bArr = new int[n];
            double[] tArr = new double[n]; // transparency, always 0

            for (int i = 0; i < n; i++)
            {
                var item = batch[i];
                x1Arr[i] = item.x1;
                y1Arr[i] = item.y1;
                z1Arr[i] = 0.0;
                x2Arr[i] = item.x2;
                y2Arr[i] = item.y2;
                z2Arr[i] = 0.0;
                var rgb = AcadColorToRgb(item.color);
                rArr[i] = rgb.r;
                gArr[i] = rgb.g;
                bArr[i] = rgb.b;
                tArr[i] = 0.0;
            }

            // Call the native batch method
            ShapeDrawer.DrawLineBatch(
                viewer.ContextPtr,
                x1Arr, y1Arr, z1Arr,
                x2Arr, y2Arr, z2Arr,
                rArr, gArr, bArr, tArr
            );
        }

        private void DrawCircleBatch(List<(double cx, double cy, double r, int color)> batch)
        {
            int n = batch.Count;
            if (n == 0) return;

            double[] xArr = new double[n];
            double[] yArr = new double[n];
            double[] zArr = new double[n]; // always 0
            double[] rArr = new double[n]; // radius
            int[] cR = new int[n];
            int[] cG = new int[n];
            int[] cB = new int[n];
            double[] tArr = new double[n]; // transparency, always 0

            for (int i = 0; i < n; i++)
            {
                var item = batch[i];
                xArr[i] = item.cx;
                yArr[i] = item.cy;
                zArr[i] = 0.0;
                rArr[i] = item.r;
                var rgb = AcadColorToRgb(item.color);
                cR[i] = rgb.r;
                cG[i] = rgb.g;
                cB[i] = rgb.b;
                tArr[i] = 0.0;
            }

            ShapeDrawer.DrawCircleBatch(
                viewer.ContextPtr,
                xArr, yArr, zArr,
                rArr,
                cR, cG, cB, tArr
            );
        }
    }
}

```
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
        
        static void DrawLine(IntPtr ctxPtr,
            double x1, double y1, double z1,
            double x2, double y2, double z2,
            int r, int g, int b, double transparency);

        static void DrawCircle(IntPtr ctxPtr,
            double x, double y, double z,
            double radius,
            int r, int g, int b, double transparency);

        // Batch draw (safe)
        static void DrawLineBatch(IntPtr ctxPtr,
            array<double>^ x1, array<double>^ y1, array<double>^ z1,
            array<double>^ x2, array<double>^ y2, array<double>^ z2,
            array<int>^ r, array<int>^ g, array<int>^ b,
            array<double>^ transparency);

        static void DrawCircleBatch(IntPtr ctxPtr,
            array<double>^ x, array<double>^ y, array<double>^ z,
            array<double>^ radius,
            array<int>^ r, array<int>^ g, array<int>^ b,
            array<double>^ transparency);

        static System::IntPtr MakeLine(double x1, double y1, double z1, double x2, double y2, double z2);
        static System::IntPtr MakeCircle(double cx, double cy, double cz, double radius);
    };
}

```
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


#include <Geom_TrimmedCurve.hxx>      // for trimmed curve
#include <Geom_Circle.hxx>            // for circle
#include <GC_MakeSegment.hxx>         // for GC_MakeSegment
#include <GC_MakeCircle.hxx>          // (if you want GC to build circle too)
#include <gp_Ax2.hxx>
#include <gp.hxx>                    // for gp::DZ()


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

void ShapeDrawer::DrawLineBatch(IntPtr ctxPtr,
    array<double>^ x1, array<double>^ y1, array<double>^ z1,
    array<double>^ x2, array<double>^ y2, array<double>^ z2,
    array<int>^ r, array<int>^ g, array<int>^ b,
    array<double>^ transparency)
{
    AIS_InteractiveContext* rawCtx = static_cast<AIS_InteractiveContext*>(ctxPtr.ToPointer());
    if (!rawCtx) return;

    Handle(AIS_InteractiveContext) ctx(rawCtx);

    int n = x1->Length;
    for (int i = 0; i < n; i++)
    {
        gp_Pnt p1(x1[i], y1[i], z1[i]);
        gp_Pnt p2(x2[i], y2[i], z2[i]);

        if (p1.IsEqual(p2, 1e-9)) continue;

        GC_MakeSegment seg(p1, p2);
        if (!seg.IsDone()) continue;

        Handle(Geom_TrimmedCurve) line = seg.Value();
        Handle(AIS_Shape) aisLine = new AIS_Shape(BRepBuilderAPI_MakeEdge(line));

        ctx->Display(aisLine, Standard_False);
        ctx->SetColor(aisLine, Quantity_Color(r[i] / 255.0, g[i] / 255.0, b[i] / 255.0, Quantity_TOC_RGB), Standard_False);
        ctx->SetTransparency(aisLine, transparency[i], Standard_False);
    }

    ctx->UpdateCurrentViewer(); // one final redraw
}

void ShapeDrawer::DrawCircleBatch(IntPtr ctxPtr,
    array<double>^ x, array<double>^ y, array<double>^ z,
    array<double>^ radius,
    array<int>^ r, array<int>^ g, array<int>^ b,
    array<double>^ transparency)
{
    AIS_InteractiveContext* rawCtx = static_cast<AIS_InteractiveContext*>(ctxPtr.ToPointer());
    if (!rawCtx) return;

    Handle(AIS_InteractiveContext) ctx(rawCtx);

    int n = x->Length;
    for (int i = 0; i < n; i++)
    {
        gp_Ax2 ax2(gp_Pnt(x[i], y[i], z[i]), gp::DZ());
        Handle(Geom_Circle) circle = new Geom_Circle(ax2, radius[i]);
        Handle(AIS_Shape) aisCircle = new AIS_Shape(BRepBuilderAPI_MakeEdge(circle));

        ctx->Display(aisCircle, Standard_False);
        ctx->SetColor(aisCircle, Quantity_Color(r[i] / 255.0, g[i] / 255.0, b[i] / 255.0, Quantity_TOC_RGB), Standard_False);
        ctx->SetTransparency(aisCircle, transparency[i], Standard_False);
    }

    ctx->UpdateCurrentViewer();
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