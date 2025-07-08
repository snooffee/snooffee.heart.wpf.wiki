# 🎓 Step-by-Step Tutorial: Drawing 2D Shapes in WPF using Open CASCADE (with AvalonDock)

---

## 🧭 Overview

This tutorial teaches you how to create a basic CAD-like WPF application using **Open CASCADE** and **C++/CLI wrappers**, integrated into **C#** via a user control. We'll cover everything:

* ✅ Full folder structure
* ✅ Wrapper concept
* ✅ Integration with WPF
* ✅ Drawing a Line, Circle, and Rectangle

No prior knowledge of C++/CLI or CAD engines is needed. Primary-school-friendly, yet professional!

---

## 📁 File Structure

```
Solution 'FwCAD'
├── Fw                         # 🟦 WPF Project (C# UI)
│   └── StaticMenu
│       └── DynamicMenuItem
│           └── Views
│               └── OCC2DView.xaml
│               └── OCC2DView.xaml.cs
│
├── OCCControl                # 🟥 C++/CLI Project (Wrapper)
│   └── OCCWrapper.h
│   └── OCCWrapper.cpp
```

---

## 🚪 What is a Wrapper?

> A wrapper is a translator between **Open CASCADE (C++)** and **WPF (C#)**.

### Why?

C# and WPF can't directly use C++ classes. So we write a C++/CLI project that lets C# talk to the C++ Open CASCADE library.

---

## 🟥 Step 1: Create the Wrapper (C++/CLI Project)

### 📄 OCCWrapper.h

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
        static void DrawLine(IntPtr contextPtr, double x1, double y1, double x2, double y2);
        static void DrawCircle(IntPtr contextPtr, double cx, double cy, double radius);
        static void DrawRectangle(IntPtr contextPtr, double x, double y, double width, double height);
    };
}
```

### 📄 OCCWrapper.cpp

```cpp
#include "OCCWrapper.h"

#include <WNT_Window.hxx>
#include <OpenGl_GraphicDriver.hxx>
#include <V3d_Viewer.hxx>
#include <V3d_View.hxx>
#include <AIS_InteractiveContext.hxx>
#include <AIS_Shape.hxx>

#include <BRepBuilderAPI_MakeEdge.hxx>
#include <BRepBuilderAPI_MakePolygon.hxx>
#include <gp_Pnt.hxx>
#include <gp_Dir.hxx>
#include <gp_Ax2.hxx>
#include <gp_Circ.hxx>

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
    gView->SetBackgroundColor(Quantity_NOC_BLACK);
    gView->MustBeResized();

    ViewerHandle^ handle = gcnew ViewerHandle();
    handle->ViewPtr = IntPtr(gView.get());
    handle->ContextPtr = IntPtr(gContext.get());
    return handle;
}

void OCCWrapper::DrawLine(IntPtr contextPtr, double x1, double y1, double x2, double y2)
{
    Handle(AIS_InteractiveContext) context = static_cast<AIS_InteractiveContext*>(contextPtr.ToPointer());
    TopoDS_Edge edge = BRepBuilderAPI_MakeEdge(gp_Pnt(x1, y1, 0), gp_Pnt(x2, y2, 0));
    Handle(AIS_Shape) shape = new AIS_Shape(edge);
    context->Display(shape, Standard_True);
}

void OCCWrapper::DrawCircle(IntPtr contextPtr, double cx, double cy, double radius)
{
    Handle(AIS_InteractiveContext) context = static_cast<AIS_InteractiveContext*>(contextPtr.ToPointer());
    gp_Circ circle(gp_Ax2(gp_Pnt(cx, cy, 0), gp::DZ()), radius);
    TopoDS_Edge edge = BRepBuilderAPI_MakeEdge(circle);
    Handle(AIS_Shape) shape = new AIS_Shape(edge);
    context->Display(shape, Standard_True);
}

void OCCWrapper::DrawRectangle(IntPtr contextPtr, double x, double y, double width, double height)
{
    Handle(AIS_InteractiveContext) context = static_cast<AIS_InteractiveContext*>(contextPtr.ToPointer());
    BRepBuilderAPI_MakePolygon poly;
    poly.Add(gp_Pnt(x, y, 0));
    poly.Add(gp_Pnt(x + width, y, 0));
    poly.Add(gp_Pnt(x + width, y + height, 0));
    poly.Add(gp_Pnt(x, y + height, 0));
    poly.Close();
    Handle(AIS_Shape) shape = new AIS_Shape(poly.Shape());
    context->Display(shape, Standard_True);
}
```

---

## 🟦 Step 2: Create C# UserControl (WPF)

### 📄 OCC2DView\.xaml

```xml
<UserControl x:Class="Fw.StaticMenu.DynamicMenuItem.Views.OCC2DView"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
             xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
             mc:Ignorable="d" d:DesignHeight="450" d:DesignWidth="800">
    <Grid>
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto"/>
            <RowDefinition/>
        </Grid.RowDefinitions>

        <StackPanel Orientation="Horizontal" Margin="10">
            <Button Content="Draw Line" Click="DrawLine_Click" Margin="5"/>
            <Button Content="Draw Circle" Click="DrawCircle_Click" Margin="5"/>
            <Button Content="Draw Rectangle" Click="DrawRectangle_Click" Margin="5"/>
        </StackPanel>

        <WindowsFormsHost Grid.Row="1" Name="host" />
    </Grid>
</UserControl>
```

### 📄 OCC2DView\.xaml.cs

```csharp
using System;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Interop;
using OCCTProxy;

namespace Fw.StaticMenu.DynamicMenuItem.Views
{
    public partial class OCC2DView : UserControl
    {
        private IntPtr myView;
        private IntPtr myContext;

        public OCC2DView()
        {
            InitializeComponent();
            Loaded += UserControl_Loaded;
        }

        private void UserControl_Loaded(object sender, RoutedEventArgs e)
        {
            var hwnd = ((HwndSource)PresentationSource.FromVisual(this)).Handle;
            var viewer = OCCWrapper.CreateViewer(hwnd, (int)ActualWidth, (int)ActualHeight);
            myView = viewer.ViewPtr;
            myContext = viewer.ContextPtr;
        }

        private void DrawLine_Click(object sender, RoutedEventArgs e)
        {
            OCCWrapper.DrawLine(myContext, 0, 0, 100, 100);
        }

        private void DrawCircle_Click(object sender, RoutedEventArgs e)
        {
            OCCWrapper.DrawCircle(myContext, 50, 50, 25);
        }

        private void DrawRectangle_Click(object sender, RoutedEventArgs e)
        {
            OCCWrapper.DrawRectangle(myContext, 10, 10, 80, 40);
        }
    }
}
```

---

## 🔗 Link Your Projects

In **Visual Studio**:

1. Right-click on your WPF project (`Fw`) → `Add` → `Reference`
2. Go to `Projects` tab
3. Check ✅ `OCCControl`
4. Click OK

Now your C# code can use:

```csharp
using OCCTProxy;
```

---

## ✅ You’re Done! Run It 🎉

You can now:

* Click **Draw Line** → 🟦 draw a line from (0,0) to (100,100)
* Click **Draw Circle** → ⚪ draw a circle at (50,50) with radius 25
* Click **Draw Rectangle** → 🟥 draw a rectangle at (10,10) with size (80x40)

---

## 💡 What Next?

* Add mouse input (click to draw)
* Add dimension lines
* Export to STEP/IGES

Just ask — I’ll walk you through each step!

> "Even if you're in 3rd grade, this will work. Professional-grade WPF CAD, simplified!"



---

# The following just keep for reference

## ✅ Prerequisites Recap (from your setup)

From your screenshots:

* `OCCControl` and `JwwControl` look like integration projects.
* You’ve got `Open CASCADE` configured (e.g., `OcctConfiguration.cs`).
* AvalonDock is used (`ActiveDocumentConverter.cs` and related).

---

## ✅ Step-by-Step: Draw Line, Circle, and Rectangle in Open CASCADE + WPF + AvalonDock

---

### 🧱 Step 1: Setup Your ViewerControl (for 2D)

First, you need a `UserControl` that wraps the Open CASCADE viewer.

#### 📁 Create a new UserControl

**Location:** `Views/OCC2DViewer.xaml`
**Files:**

* `OCC2DViewer.xaml`
* `OCC2DViewer.xaml.cs`

#### 📝 `OCC2DViewer.xaml`

```xml
<UserControl x:Class="Fw.Views.OCC2DViewer"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             Loaded="UserControl_Loaded">
    <Grid x:Name="MainGrid" Background="Black"/>
</UserControl>
```

#### 🧠 `OCC2DViewer.xaml.cs`

```csharp
using System;
using System.Runtime.InteropServices;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Interop;
using OCCTProxy; // <-- Your C++/CLI wrapper

namespace Fw.Views
{
    public partial class OCC2DViewer : UserControl
    {
        private Handle_V3d_View myView;
        private Handle_AIS_InteractiveContext myContext;

        public OCC2DViewer()
        {
            InitializeComponent();
        }

        private void UserControl_Loaded(object sender, RoutedEventArgs e)
        {
            IntPtr hwnd = ((HwndSource)PresentationSource.FromVisual(this)).Handle;

            // Call to your C++/CLI wrapper to create viewer
            var viewer = OCCWrapper.CreateViewer(hwnd, (int)ActualWidth, (int)ActualHeight);
            myView = viewer.View;
            myContext = viewer.Context;
        }

        public void DrawLine()
        {
            OCCWrapper.DrawLine(myContext, gp_Pnt2d.Create(0, 0), gp_Pnt2d.Create(100, 100));
        }

        public void DrawCircle()
        {
            OCCWrapper.DrawCircle(myContext, gp_Pnt2d.Create(50, 50), 30);
        }

        public void DrawRectangle()
        {
            OCCWrapper.DrawRectangle(myContext, 20, 20, 100, 60);
        }
    }
}
```

---

### ⚙️ Step 2: Create the C++/CLI Wrapper (`OCCWrapper`)

This will call the actual Open CASCADE functions.

#### 📁 File: `OCCWrapper.h` in `OCCControl`

```cpp
#pragma once

using namespace System;
using namespace System::Runtime::InteropServices;

namespace OCCTProxy
{
    public ref class ViewerHandle
    {
    public:
        Handle(V3d_View) View;
        Handle(AIS_InteractiveContext) Context;
    };

    public ref class OCCWrapper
    {
    public:
        static ViewerHandle^ CreateViewer(IntPtr hwnd, int width, int height);
        static void DrawLine(Handle(AIS_InteractiveContext) context, gp_Pnt2d^ p1, gp_Pnt2d^ p2);
        static void DrawCircle(Handle(AIS_InteractiveContext) context, gp_Pnt2d^ center, double radius);
        static void DrawRectangle(Handle(AIS_InteractiveContext) context, double x, double y, double w, double h);
    };
}
```

#### 📄 File: `OCCWrapper.cpp`

Implement methods using `Geom2d_Line`, `Geom2d_Circle`, etc.

```cpp
#include "OCCWrapper.h"
#include <AIS_Shape.hxx>
#include <BRepBuilderAPI_MakeEdge.hxx>
#include <BRepBuilderAPI_MakePolygon.hxx>
#include <Geom2d_Circle.hxx>
#include <GC_MakeSegment.hxx>
#include <gp_Pnt2d.hxx>

using namespace OCCTProxy;

ViewerHandle^ OCCWrapper::CreateViewer(IntPtr hwnd, int width, int height)
{
    auto viewerHandle = gcnew ViewerHandle();
    Handle(Graphic3d_GraphicDriver) aDriver = ...; // Create driver

    Handle(V3d_Viewer) viewer = new V3d_Viewer(aDriver);
    Handle(V3d_View) view = viewer->CreateView();
    Handle(AIS_InteractiveContext) context = new AIS_InteractiveContext(viewer);

    view->SetWindow(...); // bind hwnd

    view->SetBackgroundColor(Quantity_NOC_BLACK);
    view->MustBeResized();

    viewerHandle->View = view;
    viewerHandle->Context = context;
    return viewerHandle;
}

void OCCWrapper::DrawLine(Handle(AIS_InteractiveContext) context, gp_Pnt2d^ p1, gp_Pnt2d^ p2)
{
    gp_Pnt pt1(p1->X(), p1->Y(), 0);
    gp_Pnt pt2(p2->X(), p2->Y(), 0);
    TopoDS_Edge edge = BRepBuilderAPI_MakeEdge(pt1, pt2);
    Handle(AIS_Shape) aisShape = new AIS_Shape(edge);
    context->Display(aisShape, Standard_True);
}

void OCCWrapper::DrawCircle(Handle(AIS_InteractiveContext) context, gp_Pnt2d^ center, double radius)
{
    gp_Circ circ(gp_Ax2(gp_Pnt(center->X(), center->Y(), 0), gp::DZ()), radius);
    TopoDS_Edge edge = BRepBuilderAPI_MakeEdge(circ);
    Handle(AIS_Shape) aisShape = new AIS_Shape(edge);
    context->Display(aisShape, Standard_True);
}

void OCCWrapper::DrawRectangle(Handle(AIS_InteractiveContext) context, double x, double y, double w, double h)
{
    BRepBuilderAPI_MakePolygon poly;
    poly.Add(gp_Pnt(x, y, 0));
    poly.Add(gp_Pnt(x + w, y, 0));
    poly.Add(gp_Pnt(x + w, y + h, 0));
    poly.Add(gp_Pnt(x, y + h, 0));
    poly.Close();
    Handle(AIS_Shape) aisShape = new AIS_Shape(poly.Shape());
    context->Display(aisShape, Standard_True);
}
```

---

### 🧩 Step 3: Use AvalonDock to Host the OCC2DViewer

Inside your `AvalonDock` layout (`MainWindow.xaml` or wherever):

```xml
<avalonDock:LayoutDocumentPane>
    <avalonDock:LayoutDocument Title="2D Drawing">
        <views:OCC2DViewer x:Name="OccViewer" />
    </avalonDock:LayoutDocument>
</avalonDock:LayoutDocumentPane>
```

---

### 🖱️ Step 4: Add Buttons to Trigger Drawing

```xml
<StackPanel Orientation="Horizontal">
    <Button Content="Line" Click="DrawLine_Click"/>
    <Button Content="Circle" Click="DrawCircle_Click"/>
    <Button Content="Rectangle" Click="DrawRectangle_Click"/>
</StackPanel>
```

```csharp
private void DrawLine_Click(object sender, RoutedEventArgs e)
{
    OccViewer.DrawLine();
}

private void DrawCircle_Click(object sender, RoutedEventArgs e)
{
    OccViewer.DrawCircle();
}

private void DrawRectangle_Click(object sender, RoutedEventArgs e)
{
    OccViewer.DrawRectangle();
}
```

---

## 🧪 Final Result

Once done:

✅ Viewer is embedded in AvalonDock.
✅ Buttons let you draw line, circle, rectangle.
✅ Open CASCADE renders via C++/CLI wrapper.

---



## ✅ Part 1: Full `C++/CLI Wrapper` Code (OCCWrapper.h & OCCWrapper.cpp)

### 📄 `OCCWrapper.h` – Add to `OCCControl` project

```cpp
#pragma once

using namespace System;
using namespace System::Runtime::InteropServices;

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
        static void DrawLine(IntPtr contextPtr, double x1, double y1, double x2, double y2);
        static void DrawCircle(IntPtr contextPtr, double cx, double cy, double radius);
        static void DrawRectangle(IntPtr contextPtr, double x, double y, double width, double height);
    };
}
```

---

### 📄 `OCCWrapper.cpp`

```cpp
#include "OCCWrapper.h"

#include <WNT_Window.hxx>
#include <OpenGl_GraphicDriver.hxx>

#include <V3d_Viewer.hxx>
#include <V3d_View.hxx>
#include <AIS_InteractiveContext.hxx>
#include <AIS_Shape.hxx>

#include <BRepBuilderAPI_MakeEdge.hxx>
#include <BRepBuilderAPI_MakePolygon.hxx>
#include <Geom_Circle.hxx>

#include <Graphic3d_GraphicDriver.hxx>

using namespace OCCTProxy;

static Handle(V3d_Viewer) gViewer;
static Handle(V3d_View) gView;
static Handle(AIS_InteractiveContext) gContext;

ViewerHandle^ OCCWrapper::CreateViewer(IntPtr hwnd, int width, int height)
{
    Handle(Aspect_DisplayConnection) aDisplayConnection = new Aspect_DisplayConnection();
    Handle(OpenGl_GraphicDriver) aGraphicDriver = new OpenGl_GraphicDriver(aDisplayConnection);

    gViewer = new V3d_Viewer(aGraphicDriver);
    gViewer->SetDefaultLights();
    gViewer->SetLightOn();

    gView = gViewer->CreateView();

    Handle(WNT_Window) wind = new WNT_Window((HWND)hwnd.ToPointer());
    gView->SetWindow(wind);
    if (!wind->IsMapped())
        wind->Map();

    gContext = new AIS_InteractiveContext(gViewer);

    gView->SetBackgroundColor(Quantity_NOC_BLACK);
    gView->MustBeResized();
    gView->TriedronDisplay(Aspect_TOTP_RIGHT_LOWER, Quantity_NOC_WHITE, 0.08, V3d_ZBUFFER);

    ViewerHandle^ handle = gcnew ViewerHandle();
    handle->ViewPtr = IntPtr(gView.get());
    handle->ContextPtr = IntPtr(gContext.get());

    return handle;
}

void OCCWrapper::DrawLine(IntPtr contextPtr, double x1, double y1, double x2, double y2)
{
    Handle(AIS_InteractiveContext) context = static_cast<AIS_InteractiveContext*>(contextPtr.ToPointer());

    TopoDS_Edge edge = BRepBuilderAPI_MakeEdge(gp_Pnt(x1, y1, 0), gp_Pnt(x2, y2, 0));
    Handle(AIS_Shape) aisShape = new AIS_Shape(edge);
    context->Display(aisShape, Standard_True);
}

void OCCWrapper::DrawCircle(IntPtr contextPtr, double cx, double cy, double radius)
{
    Handle(AIS_InteractiveContext) context = static_cast<AIS_InteractiveContext*>(contextPtr.ToPointer());

    gp_Circ circ(gp_Ax2(gp_Pnt(cx, cy, 0), gp::DZ()), radius);
    TopoDS_Edge edge = BRepBuilderAPI_MakeEdge(circ);
    Handle(AIS_Shape) aisShape = new AIS_Shape(edge);
    context->Display(aisShape, Standard_True);
}

void OCCWrapper::DrawRectangle(IntPtr contextPtr, double x, double y, double width, double height)
{
    Handle(AIS_InteractiveContext) context = static_cast<AIS_InteractiveContext*>(contextPtr.ToPointer());

    BRepBuilderAPI_MakePolygon polygon;
    polygon.Add(gp_Pnt(x, y, 0));
    polygon.Add(gp_Pnt(x + width, y, 0));
    polygon.Add(gp_Pnt(x + width, y + height, 0));
    polygon.Add(gp_Pnt(x, y + height, 0));
    polygon.Close();

    Handle(AIS_Shape) aisShape = new AIS_Shape(polygon.Shape());
    context->Display(aisShape, Standard_True);
}
```

---

## ✅ Part 2: Ready-to-Copy `MainWindow.xaml` with AvalonDock Integration

### 📄 `MainWindow.xaml`

```xml
<Window x:Class="Fw.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:avalonDock="http://avalondock.orchestra.codeplex.com"
        xmlns:views="clr-namespace:Fw.Views"
        Title="FwCAD" Height="600" Width="1000">

    <DockPanel>
        <StackPanel Orientation="Horizontal" DockPanel.Dock="Top" Margin="5">
            <Button Content="Draw Line" Click="DrawLine_Click" Margin="5"/>
            <Button Content="Draw Circle" Click="DrawCircle_Click" Margin="5"/>
            <Button Content="Draw Rectangle" Click="DrawRectangle_Click" Margin="5"/>
        </StackPanel>

        <avalonDock:DockingManager x:Name="dockManager">
            <avalonDock:LayoutRoot>
                <avalonDock:LayoutPanel Orientation="Horizontal">
                    <avalonDock:LayoutDocumentPane>
                        <avalonDock:LayoutDocument Title="2D Viewer">
                            <views:OCC2DViewer x:Name="OccViewer" />
                        </avalonDock:LayoutDocument>
                    </avalonDock:LayoutDocumentPane>
                </avalonDock:LayoutPanel>
            </avalonDock:LayoutRoot>
        </avalonDock:DockingManager>
    </DockPanel>
</Window>
```

---

### 📄 `MainWindow.xaml.cs`

```csharp
using System.Windows;
using Fw.Views;

namespace Fw
{
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
        }

        private void DrawLine_Click(object sender, RoutedEventArgs e)
        {
            OccViewer?.DrawLine();
        }

        private void DrawCircle_Click(object sender, RoutedEventArgs e)
        {
            OccViewer?.DrawCircle();
        }

        private void DrawRectangle_Click(object sender, RoutedEventArgs e)
        {
            OccViewer?.DrawRectangle();
        }
    }
}
```

---

## ✅ Bonus: `OCC2DViewer.xaml.cs`

Ensure this matches:

```csharp
using System;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Interop;
using OCCTProxy;

namespace Fw.Views
{
    public partial class OCC2DViewer : UserControl
    {
        private IntPtr contextPtr;

        public OCC2DViewer()
        {
            InitializeComponent();
            Loaded += OCC2DViewer_Loaded;
        }

        private void OCC2DViewer_Loaded(object sender, RoutedEventArgs e)
        {
            var hwnd = ((HwndSource)PresentationSource.FromVisual(this)).Handle;
            var viewerHandle = OCCWrapper.CreateViewer(hwnd, (int)ActualWidth, (int)ActualHeight);
            contextPtr = viewerHandle.ContextPtr;
        }

        public void DrawLine() =>
            OCCWrapper.DrawLine(contextPtr, 0, 0, 100, 100);

        public void DrawCircle() =>
            OCCWrapper.DrawCircle(contextPtr, 50, 50, 25);

        public void DrawRectangle() =>
            OCCWrapper.DrawRectangle(contextPtr, 10, 10, 80, 40);
    }
}
```

---

## ✅ Summary

With this setup:

| Feature                    | Done |
| -------------------------- | ---- |
| Viewer Initialization      | ✅    |
| AvalonDock Integration     | ✅    |
| C++/CLI Wrapper            | ✅    |
| Draw Line/Circle/Rectangle | ✅    |
| WPF Events                 | ✅    |

