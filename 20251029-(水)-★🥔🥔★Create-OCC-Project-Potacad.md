# 🏗️ Building  WPF + Open CASCADE (OCC) Viewer Application

This tutorial will guide you step by step to create a **C# WPF application** with a **native C++ Open CASCADE backend** using a **C++/CLI bridge**, supporting DXF import, mouse interaction, and live 3D visualization.


## 1️⃣ Step 1: Setup the Solution and Projects

**Goal:** Integrate native OCC (C++) with WPF via a C++/CLI bridge.

### Recommended Structure

```
Potacad.sln
│
├── Potacad (WPF Project, C#)
│   ├── MainWindow.xaml
│   ├── MainWindow.xaml.cs
│   └── ...
│
├── PotaOCC (C++/CLI Project)
│   ├── PotaOCC.h
│   ├── PotaOCC.cpp
│   └── ...
│
├── OpenCascade
│   ├── inc
│   └── win64
│       └── vc14
│            ├── bin
│            └── lib
│
├── x64
│   └── Debug
│
└── Potacad.sln
```
**STEP by STEP Setup**

### **1️⃣ Create the WPF Project**

* Visual Studio → Create new → **WPF App (.NET Framework)** → Name: `Potacad`.

---

### **2️⃣ Create the C++/CLI Bridge**

* Visual Studio → Add → **New Project → C++/CLI Class Library (.NET Framework)** → Name: `Potacad`.

---

### **3️⃣ Set Target Framework**

* Both projects → **Project Properties → Target Framework** = `.NET Framework 4.8` (must match).

---

### **4️⃣ Add References**

* `Potacad` → **Add Reference → Projects → PotaOCC**
  (This lets WPF use the C++/CLI DLL).

---

### **5️⃣ Set Platform to x64**

* **Configuration Manager** → Set both projects → **Platform** = `x64`.

---

### **6️⃣ Set Output Directory to the Same Folder**

**For `PotaOCC` (C++/CLI)**

1. Right-click `PotaOCC` → **Properties → Configuration Properties → General → Output Directory**
2. Set to:

```
$(SolutionDir)x64\Debug\
```

3. Optional: Set **Intermediate Directory**:

```
$(SolutionDir)x64\Debug\obj\
```

**For `Potacad` (WPF)**

1. Right-click `Potacad` → **Properties → Build → Output Path**
2. Set to:

```
$(SolutionDir)x64\Debug\
```

> ✅ This ensures both DLL/EXE files are in the same folder, so WPF can load the C++/CLI DLL automatically.

---

### **7️⃣ Set Project Dependencies**

* Right-click **Solution → Project Dependencies**
* Set `Potacad` to **depend on PotaOCC**
  (ensures PotaOCC builds first).

---

### **8️⃣ Copy OpenCascade DLLs Automatically**

1. OpenCascade binaries are here:

```
$(SolutionDir)OpenCascade\win64\vc14\bin
```

2. Add **Post-Build Event** in `PotaOCC`:

```
xcopy /Y /I /S "$(SolutionDir)OpenCascade\win64\vc14\bin\*.dll" "$(SolutionDir)x64\Debug\"
```

Explanation:

* `/Y` → overwrite without prompt
* `/I` → treat destination as folder
* `/S` → copy recursively (optional)
* `*.dll` → all DLLs
* `$(SolutionDir)x64\Debug\` → unified output folder

> ✅ Alternatively, you can add this post-build step to `Potacad` if you prefer.

---

### **9️⃣ Build the Solution**

* Rebuild **Solution** → check `x64\Debug\` → you should see:

  * `Potacad.exe`
  * `PotaOCC.dll`
  * All OpenCascade DLLs from `OpenCascade\win64\vc14\bin`

---

### **10️⃣ Verify Runtime**

* Run `Potacad` → the C++/CLI DLL and OpenCascade DLLs should load automatically without manual copying.

* `PotaOCC` Linker → Input setting
```
TKernel.lib
TKMath.lib
TKG2d.lib
TKG3d.lib
TKBRep.lib
TKGeomBase.lib
TKGeomAlgo.lib
TKTopAlgo.lib
TKPrim.lib
TKV3d.lib
TKOpenGl.lib
TKService.lib
TKMesh.lib
opengl32.lib
glu32.lib
TKBool.lib
TKBO.lib
TKShHealing.lib
```


---

## 2️⃣ Step 2: C++/CLI Bridge Implementation

**OCCBridge.h**

```cpp
#pragma once
using namespace System;

namespace OCCBridge {
    public ref class OCCManager
    {
    public:
        OCCManager();

        void DrawLine(double x1, double y1, double x2, double y2);
        double AddNumbers(double a, double b);
    };
}
```

**OCCBridge.cpp**

```cpp
#include "pch.h"
#include "OCCBridge.h"
#include <iostream>

using namespace OCCBridge;

OCCManager::OCCManager() {}

void OCCManager::DrawLine(double x1, double y1, double x2, double y2)
{
    std::cout << "Drawing line from (" << x1 << "," << y1 << ") to (" << x2 << "," << y2 << ")" << std::endl;
}

double OCCManager::AddNumbers(double a, double b)
{
    return a + b;
}
```

**✅ Build Output**: `OCCBridge.dll`

> This will serve as the managed interface to your native OCC code.

---

## 3️⃣ Step 3: Setup WPF MainWindow.xaml

```xml
<Window x:Class="WpfApp1_Test.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="OCC WPF Viewer" Height="600" Width="1000">
    <Grid>
        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="250"/>
            <ColumnDefinition Width="*"/>
        </Grid.ColumnDefinitions>

        <!-- Control Panel -->
        <StackPanel Grid.Column="0" Orientation="Vertical" Background="#DDDDDD">
            <TextBlock Text="Width (X)" />
            <TextBox x:Name="TxtWidth" Text="30"/>
            <TextBlock Text="Height (Y)" />
            <TextBox x:Name="TxtHeight" Text="30"/>
            <TextBlock Text="Depth (Z)" />
            <TextBox x:Name="TxtDepth" Text="30"/>
            <Button x:Name="DrawBox" Content="Draw Box" Width="100" Margin="5"/>
            <Button x:Name="ReadFile" Content="Read DXF" Click="Read_File" Width="100" Margin="5"/>
        </StackPanel>

        <!-- WinForms OCC viewer host -->
        <WindowsFormsHost Grid.Column="1" x:Name="OcHost" HorizontalAlignment="Stretch" VerticalAlignment="Stretch"/>
    </Grid>
</Window>
```

> ✅ Note: We use `WindowsFormsHost` to embed a WinForms panel for OCC rendering.

---

## 4️⃣ Step 4: MainWindow.xaml.cs Implementation

```csharp
using OCCBridge;
using System.Windows;
using System.Windows.Forms;
using Application = System.Windows.Application;
using MessageBox = System.Windows.MessageBox;

namespace WpfApp1_Test
{
    public partial class MainWindow : Window
    {
        public ViewerHandle viewer { get; private set; }
        public Panel HostPanel { get; private set; }
        public Panel loadingOverlay;
        private Label countdownLabel;

        public MainWindow()
        {
            InitializeComponent();

            // 1️⃣ Create host panel
            HostPanel = new Panel
            {
                Dock = DockStyle.Fill,
                BorderStyle = BorderStyle.None,
            };
            HostPanel.HandleCreated += (s, e) =>
            {
                Task.Run(async () => await InitializeViewer());
            };
        }

        #region Countdown Overlay
        public async Task InitializeCountdownOverlay()
        {
            if (HostPanel == null) return;

            loadingOverlay = new Panel
            {
                BackColor = System.Drawing.Color.Black,
                Dock = DockStyle.Fill,
                Visible = false
            };

            countdownLabel = new Label
            {
                AutoSize = false,
                TextAlign = System.Drawing.ContentAlignment.MiddleCenter,
                ForeColor = System.Drawing.Color.White,
                Dock = DockStyle.Fill,
                Text = "読み込み中．．．"
            };

            loadingOverlay.Controls.Add(countdownLabel);
            HostPanel.Controls.Add(loadingOverlay);
            loadingOverlay.BringToFront();
            await Application.Current.Dispatcher.InvokeAsync(() =>
            {
                loadingOverlay.Visible = true;
            });
        }
        #endregion

        public async Task InitializeViewer()
        {
            if (viewer != null) return;
            viewer = ViewerManager.CreateViewer(HostPanel.Handle, HostPanel.Width, HostPanel.Height, HostPanel);
        }

        private async void Read_File(object sender, RoutedEventArgs e)
        {
            var dlg = new Microsoft.Win32.OpenFileDialog { Filter = "DXF files (*.dxf)|*.dxf" };
            if (dlg.ShowDialog() != true) return;

            string filePath = dlg.FileName;
            if (!System.IO.File.Exists(filePath))
            {
                MessageBox.Show("DXF file not found.");
                return;
            }

            OcHost.Child = HostPanel;
            await InitializeViewer();
            await InitializeCountdownOverlay(); // you need to make sure this was completely running before proceed to the next so set await here

            var dxfHelper = new DxfHelper(viewer, HostPanel, loadingOverlay);
            await dxfHelper.LoadDxfAsync(filePath);
        }
    }
}
```
```csharp
using OCCBridge;
using System.Globalization;
using System.IO;
using System.Linq;
using System.Linq.Expressions;
using System.Runtime.InteropServices.JavaScript;
using System.Timers;
using System.Windows;
using System.Windows.Forms;
using System.Windows.Shapes;
using Application = System.Windows.Application;
using MessageBox = System.Windows.MessageBox;

namespace WpfApp1_Test
{
    /// <summary>
    /// Interaction logic for MainWindow.xaml
    /// </summary>
    public partial class MainWindow : Window
    {
        public ViewerHandle viewer { get; private set; }
        public Panel HostPanel { get; private set; }

        public MainWindow()
        {
            InitializeComponent();

            HostPanel = new Panel   // DoubleBufferedPanel will cause screen turn to blank white issue 
            {
                Dock = DockStyle.Fill,
                BorderStyle = BorderStyle.None,
            };
            // wait for handle before creating viewer
            HostPanel.HandleCreated += (s, e) =>
            {
                // Use Task.Run to execute InitializeViewer asynchronously without blocking the UI thread
                Task.Run(async () => await InitializeViewer());
            };
        }

        #region Countdown Overlay
        public Panel loadingOverlay;
        private Label countdownLabel;

        public async Task InitializeCountdownOverlay()
        {
            if (HostPanel == null) return;

            // Use in WinForms Panel
            loadingOverlay = new System.Windows.Forms.Panel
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
                //Font = new Font("Arial", 36, FontStyle.Bold),
                ForeColor = Color.White,
                Dock = DockStyle.Fill,
                Text = "読み込み中．．．"
            };

            loadingOverlay.Controls.Add(countdownLabel);
            HostPanel.Controls.Add(loadingOverlay);
            loadingOverlay.BringToFront();
            await Application.Current.Dispatcher.InvokeAsync(() =>
            {
                loadingOverlay.Visible = true;  // Show overlay on UI thread
            });
        }
        #endregion

        public async Task InitializeViewer()
        {
            if (viewer != null) return;

            var handle = HostPanel.Handle;
            var width = Math.Max(HostPanel.Width, 1);
            var height = Math.Max(HostPanel.Height, 1);

            viewer = ViewerManager.CreateViewer(handle, width, height, HostPanel);
        }

        // ----- Read file off UI thread & batch draw -----
        private async void Read_File(object sender, RoutedEventArgs e)
        {
            // 1️⃣ Open DXF file
            var dlg = new Microsoft.Win32.OpenFileDialog
            {
                Filter = "DXF files (*.dxf)|*.dxf|All files (*.*)|*.*"
            };
            if (dlg.ShowDialog() != true) return;

            string filePath = dlg.FileName;
            if (!File.Exists(filePath))
            {
                MessageBox.Show("DXF file not found.");
                return;
            }

            // Set Panel as WPF host child
            OcHost.Child = HostPanel;

            // Initialize OCCT viewer
            await InitializeViewer();

            await InitializeCountdownOverlay();

            var dxfHelper = new DxfHelper(viewer, HostPanel, loadingOverlay);
            await dxfHelper.LoadDxfAsync(filePath);
        }
        
    }
}
```

---

## 5️⃣ Step 5: Mouse Interaction Handling

`MouseInteraction.cs` handles **rotation, pan, zoom, selection**:

* Use a `MouseState` class to track button states.
* Call **OCCBridge.MouseHandler** functions.
* Attach panel events (`MouseDown`, `MouseMove`, `MouseWheel`) to handle interaction.

```csharp
using OCCBridge;
using static OCCBridge.MouseHandler;
using static System.Windows.Forms.AxHost;
using Application = System.Windows.Application;
using Control = System.Windows.Forms.Control;
using MouseEventArgs = System.Windows.Forms.MouseEventArgs;

namespace WpfApp1_Test
{
    public static class MouseInteraction
    {
        private static bool zoomdirection = false;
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
        public static void SetMouseAction(ViewerHandle viewer, MouseButtons button, bool ctrl, bool shift, MouseState state)
        {
            var dragSetting = GetDragSetting(button, ctrl, shift);
            //zoomdirection = potato.IsChecked;
            zoomdirection = true;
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
        //private static string GetDragSetting(MouseButtons button, bool ctrl, bool shift, EnvSousahouhouModel potato)
        private static string GetDragSetting(MouseButtons button, bool ctrl, bool shift)
        {
            if (button == MouseButtons.Left)
            {
                return "範囲選択";
            }
            else if (button == MouseButtons.Right)
            {
                return "平行移動";
            }
            else // Middle
            {
                return "回転";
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

            bool isLeftDown = (Control.MouseButtons & MouseButtons.Left) == MouseButtons.Left;
            bool isRightDown = (Control.MouseButtons & MouseButtons.Right) == MouseButtons.Right;
            bool isMiddleDown = (Control.MouseButtons & MouseButtons.Middle) == MouseButtons.Middle;

            // Rotate
            if ((state.LeftRotating && isLeftDown) ||
                (state.RightRotating && isRightDown) ||
                (state.WheelRotating && isMiddleDown))
                Rotate(viewer.ViewPtr, e.X, e.Y);

            // Pan
            if ((state.LeftPanning && isLeftDown) ||
                (state.RightPanning && isRightDown) ||
                (state.WheelPanning && isMiddleDown))
                Pan(viewer.ViewPtr, dx, -dy);

            // Zoom
            if ((state.LeftZoom && isLeftDown) ||
                (state.RightZoom && isRightDown) ||
                (state.WheelZoom && isMiddleDown))
                Zoom(viewer.ViewPtr, 1.0 + ((zoomdirection ? 1 : -1) * dy * 0.01));

            // ✅ Update last position only if a button is pressed
            if (isLeftDown || isRightDown || isMiddleDown)
                state.LastPos = e.Location;
        }

        #endregion

        #region 🔹 Handle Mouse Wheel
        public static void HandleMouseWheel(ViewerHandle viewer, MouseEventArgs e, MouseState state)
        {
            if (viewer?.NativeHandle == IntPtr.Zero) return;

            bool ctrl = (Control.ModifierKeys & Keys.Control) == Keys.Control;
            bool shift = (Control.ModifierKeys & Keys.Shift) == Keys.Shift;

            zoomdirection = false;

            int dx = e.X - state.LastPos.X;
            int dy = e.Y - state.LastPos.Y;

            string action;
                action = "拡大縮小";

            if (action == "回転")
            {
                Rotate(viewer.ViewPtr, e.X, e.Y);
            }
            else if (action == "平行移動")
            {
                if (dx != 0 || dy != 0)
                {
                    Pan(viewer.ViewPtr, dx, -dy);
                    state.LastPos = e.Location;
                }
            }
            else if (action == "拡大縮小")
            {
                if (viewer == null || viewer.NativeHandle == IntPtr.Zero || viewer.ViewPtr == IntPtr.Zero)
                    return;

                double factor = e.Delta > 0
                        ? (zoomdirection ? 0.8 : 1.2)
                        : (zoomdirection ? 1.2 : 0.8);
                Zoom(viewer.ViewPtr, factor);


                #region Keep for Review for AIS_TextLabel
                //// Get current OCCT view scale
                //double currentPixelsPerUnit = ShapeDrawer.GetViewZoomRatio(viewer.NativeHandle);


                //// Compute zoom percentage relative to 1.0 scale
                //double zoomPercent = currentPixelsPerUnit * 100.0;

                //// Print it to console
                //Console.WriteLine($"Zoom Factor: {currentPixelsPerUnit:F4}, Zoom Percentage: {zoomPercent:F5}%");


                //// Compute zoom ratio relative to previous
                //double zoomRatio = currentPixelsPerUnit / viewer.PreviousPixelsPerUnit;

                //// Update previous for next wheel event
                //viewer.PreviousPixelsPerUnit = currentPixelsPerUnit;

                //// Rescale all labels using proper zoom ratio
                //ShapeDrawer.RescaleTextHeight(viewer.NativeHandle, zoomRatio* zoomPercent);
                #endregion

            }
        }
        #endregion


        #region 🔹 Attach Mouse Events
        //public static async Task Attach(Panel panel, ViewerHandle viewer, EnvSousahouhouModel model)
        public static async Task Attach(Panel panel, ViewerHandle viewer)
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

            bool IsLeftButtonClick(MouseButtons btn) => btn == MouseButtons.Left;
            bool IsRightButtonClick(MouseButtons btn) => btn == MouseButtons.Right;

            panel.BackColor = Color.Transparent;

            panel.MouseDown += (_, e) =>
            {
                mouseState.LastPos = e.Location;
                bool ctrl = (Control.ModifierKeys & Keys.Control) != 0;
                bool shift = (Control.ModifierKeys & Keys.Shift) != 0;

                SetMouseAction(viewer, e.Button, ctrl, shift, mouseState);

                if (IsLeftButtonClick(e.Button)) OnMouseDown(viewer.NativeHandle, e.X, e.Y, IsSelecting(e.Button));
            };

            panel.MouseMove += (_, e) =>
            {
                HandleMouseMove(viewer, e, mouseState);
                OnMouseMove(viewer.NativeHandle, e.X, e.Y, panel.Height);

            };
            panel.MouseUp += (_, e) =>
            {
                if (IsLeftButtonClick(e.Button))
                {
                    OnMouseUp(viewer.NativeHandle, e.X, e.Y, panel.Height, panel.Width);
                }

                ResetMouseFlags(mouseState);

            };

            panel.MouseWheel += (_, e) =>
            {
                HandleMouseWheel(viewer, e, mouseState);
            };
            panel.MouseEnter += (s, e) => panel.Focus();

            // Panel Paint event to handle custom background and rubber band drawing
            panel.Paint += (_, e) =>
            {
                if (isDragging && !rubberBand.IsEmpty)
                {
                    using (var pen = new Pen(Color.Red, 2)
                    {
                        DashStyle = System.Drawing.Drawing2D.DashStyle.Dash
                    })
                    {
                        e.Graphics.SmoothingMode = System.Drawing.Drawing2D.SmoothingMode.AntiAlias;
                        e.Graphics.DrawRectangle(pen, rubberBand);
                    }
                }
            };

            panel.MouseClick += (s, e) =>
            {

            };
            panel.MouseDoubleClick += (s, e) =>
            {
                if (IsRightButtonClick(e.Button))
                {
                    ShapeDrawer.UpdateSelection(viewer.NativeHandle, e.X, e.Y, true); // update selection under cursor
                    ShapeDrawer.AlignViewToSelectedFace(viewer.NativeHandle);
                }
            };
            panel.Resize += (_, e) =>
            {
                if (viewer?.NativeHandle != IntPtr.Zero)
                {
                    ViewerManager.ResizeViewer(viewer.NativeHandle, panel.Width, panel.Height);
                }
            };
            panel.KeyDown += (_, e) =>
            {
            };
            panel.KeyUp += (_, e) =>
            {
                char keyChar = e.KeyCode switch
                {
                    Keys.A => 'A',
                    Keys.B => 'B',
                    Keys.C => 'C',
                    Keys.D => 'D',
                    Keys.E => 'E',
                    Keys.F => 'F',
                    Keys.I => 'I',
                    Keys.L => 'L',
                    Keys.M => 'M',
                    Keys.P => 'P',
                    Keys.R => 'R',
                    Keys.S => 'S',
                    Keys.T => 'T',
                    Keys.U => 'U',
                    Keys.Q => 'Q',
                    Keys.W => 'W',
                    Keys.Escape => (char)27,  // Escape key
                    _ => '\0' // Default case if no match
                };
                if (e.KeyCode == Keys.A)
                {
                    ResetView(viewer.NativeHandle, 0, 0);
                }
                else
                {
                    OnKeyUp(viewer.NativeHandle, (sbyte)keyChar);
                }
            };
        }

        #endregion


        public static void HandleMouseHover(ViewerHandle viewer, MouseEventArgs e, MouseState state)
        {
            if (viewer?.NativeHandle == IntPtr.Zero || viewer.ViewPtr == IntPtr.Zero) return;

            // Get 2D screen coordinates
            int x = e.X;
            int y = e.Y;

            // Check for intersection (ray pick) and highlight the circle
            //HighlightCircleUnderMouse(viewer, x, y);
        }
    }
}
```

---

## 6️⃣ Step 6: DXF Loader & DxfHelper.cs

`DxfHelper.cs` handles:

* Async DXF loading
* Converting DXF entities to OCC shapes
* Updating the viewer

```csharp
using OCCBridge;
using System.Globalization;
using System.IO;
using System.Linq.Expressions;
using static WpfApp1_Test.EntityDrawerHelper;
using static WpfApp1_Test.MouseInteraction;
using static OCCBridge.ShapeDrawer;
using static OCCBridge.ViewerManager;
using Application = System.Windows.Application;

namespace WpfApp1_Test
{
    public class DxfHelper
    {
        private readonly dynamic viewer;
        private readonly dynamic HostPanel;
        private readonly dynamic loadingOverlay;

        public DxfHelper(dynamic viewer, dynamic hostPanel, dynamic loadingOverlay)
        {
            this.viewer = viewer;
            this.HostPanel = hostPanel;
            this.loadingOverlay = loadingOverlay;
        }

        // ✅ Unified record for dimensions
        public record DimensionItem
        {
            public double StartX { get; init; }
            public double StartY { get; init; }
            public double StartZ { get; init; }
            public double EndX { get; init; }
            public double EndY { get; init; }
            public double EndZ { get; init; }
            public double LeaderX { get; init; }
            public double LeaderY { get; init; }
            public string Text { get; init; }
            public int DimColor { get; init; }
            public string Type { get; init; }
        }

        // ✅ DXF Entity Parser
        private (
        List<(double startX, double startY, double startZ, double endX, double endY, double endZ, double textX, double textY, double textHeight, double rotationAngle, int dimColor, int textColor, string linetype)> linearDimensionsList,
        List<(double vertexX, double vertexY, double vertexZ, double line1X, double line1Y, double line1Z, double line2X, double line2Y, double line2Z, double textX, double textY, double textHeight, double rotationAngle, int dimColor, int textColor, string linetype)> angularDimensionsList,
        List<(double centerX, double centerY, double centerZ, double radius, double textX, double textY, double textHeight, double rotationAngle, int dimColor, int textColor, string linetype)> radialDimensionsList,
        List<(double centerX, double centerY, double centerZ, double diameter, double textX, double textY, double textHeight, double rotationAngle, int dimColor, int textColor, string linetype)> diameterDimensionsList,
        List<(double cx, double cy, double semiMajor, double semiMinor, double rotationAngle, int color, string linetype)> ellipsesList,
        List<(List<(double x, double y, double z)> controlPoints, int color, int degree)> splinesList,
        List<(List<(double x, double y, double z, int color)> vertices, bool closed)> polylinesList,
        List<(double x, double y, double z, int color)> verticesList,
        List<(double x1, double y1, double x2, double y2, int color)> byBlocksList,
        List<(double x1, double y1, double x2, double y2, double x3, double y3, double x4, double y4, int color)> solidsList,
        List<(double cx, double cy, double r, double startAngle, double endAngle, int color, string linetype)> arcsList,
        List<(double x, double y, int color)> pointsList,
        List<(double x1, double y1, double x2, double y2, int color, string linetype)> linesList,
        List<(double cx, double cy, double r, int color, string linetype)> circlesList,
        List<(double x, double y, string value, double height, double rotation, int color)> textsList)
        ParseDxfEntities(string filePath)
        {
            var pairs = ReadDxfPairs(filePath);

            var linearDimensionsList = new List<(double startX, double startY, double startZ, double endX, double endY, double endZ, double textX, double textY, double textHeight, double rotationAngle, int dimColor, int textColor, string linetype)>(1024);
            var angularDimensionsList = new List<(double vertexX, double vertexY, double vertexZ, double line1X, double line1Y, double line1Z, double line2X, double line2Y, double line2Z, double textX, double textY, double textHeight, double rotationAngle, int dimColor, int textColor, string linetype)>(1024);
            var radialDimensionsList = new List<(double centerX, double centerY, double centerZ, double radius, double textX, double textY, double textHeight, double rotationAngle, int dimColor, int textColor, string linetype)>(1024);
            var diameterDimensionsList = new List<(double centerX, double centerY, double centerZ, double diameter, double textX, double textY, double textHeight, double rotationAngle, int dimColor, int textColor, string linetype)>(1024);
            var ellipsesList = new List<(double cx, double cy, double semiMajor, double semiMinor, double rotationAngle, int color, string linetype)>(1024);
            var splinesList = new List<(List<(double x, double y, double z)> controlPoints, int color, int degree)>(1024);
            var polylinesList = new List<(List<(double x, double y, double z, int color)> vertices, bool closed)>(1024);
            var verticesList = new List<(double, double, double, int)>(4096);
            var byBlocksList = new List<(double, double, double, double, int)>(4096);
            var solidsList = new List<(double, double, double, double, double, double, double, double, int)>(1024);
            var arcsList = new List<(double, double, double, double, double, int, string)>(2048);
            var pointsList = new List<(double, double, int)>(2048);
            var linesList = new List<(double, double, double, double, int, string)>(4096);
            var circlesList = new List<(double, double, double, int, string)>(2048);
            var textsList = new List<(double, double, string, double, double, int)>(2048);

            bool inEntities = false;

            for (int i = 0; i < pairs.Count; i++)
            {
                var (code, value) = pairs[i];

                // wait until ENTITIES
                if (!inEntities)
                {
                    if (code == "0" && value.Equals("SECTION", StringComparison.OrdinalIgnoreCase)
                        && i + 1 < pairs.Count)
                    {
                        var (c2, v2) = pairs[++i];
                        if (c2 == "2" && v2.Equals("ENTITIES", StringComparison.OrdinalIgnoreCase))
                            inEntities = true;
                    }
                    continue;
                }

                if (code != "0") continue;

                string entity = value.ToUpperInvariant();
                if (entity == "ENDSEC") break;

                // working variables
                double x1 = 0, y1 = 0, x2 = 0, y2 = 0, x3 = 0, y3 = 0, x4 = 0, y4 = 0;
                double cx = 0, cy = 0, r = 0, startAngle = 0, endAngle = 0, semiMajor = 0, semiMinor = 0, rotationAngle = 0;
                double tx = 0, ty = 0, height = 0, rotation = 0;
                double px = 0, py = 0, pz = 0;
                string textValue = string.Empty;
                int color = 7;

                string linetype = "CONTINUOUS";

                // --- POLYLINE special handling ---
                if (entity == "POLYLINE")
                {
                    var currentVertices = new List<(double x, double y, double z, int color)>(32);
                    bool isClosed = false;
                    int localColor = 7;

                    i++; // move to next pair after POLYLINE
                    while (i < pairs.Count)
                    {
                        var (c, v) = pairs[i];

                        if (c == "0" && v.Equals("SEQEND", StringComparison.OrdinalIgnoreCase))
                        {
                            i++; // consume SEQEND
                            break;
                        }

                        if (c == "0" && v.Equals("VERTEX", StringComparison.OrdinalIgnoreCase))
                        {
                            double vx = 0, vy = 0, vz = 0; int vcolor = localColor;

                            // read attributes of this vertex
                            i++; // move to first attribute after VERTEX
                            while (i < pairs.Count)
                            {
                                var (vc, vv) = pairs[i];
                                if (vc == "0") break; // next entity starts here

                                if (vc == "10") double.TryParse(vv, NumberStyles.Float, CultureInfo.InvariantCulture, out vx);
                                else if (vc == "20") double.TryParse(vv, NumberStyles.Float, CultureInfo.InvariantCulture, out vy);
                                else if (vc == "30") double.TryParse(vv, NumberStyles.Float, CultureInfo.InvariantCulture, out vz);
                                else if (vc == "62") int.TryParse(vv, out vcolor);

                                i++;
                            }

                            currentVertices.Add((vx, vy, vz, vcolor));
                            continue; // don’t increment i again here; loop handles it
                        }

                        // flags or color for the polyline itself
                        if (c == "70" && int.TryParse(v, out int flag)) isClosed = (flag & 1) != 0;
                        else if (c == "62") int.TryParse(v, out localColor);

                        i++;
                    }

                    if (currentVertices.Count > 0)
                        polylinesList.Add((currentVertices, isClosed));

                    i--; // so the outer for sees the right next record
                    continue;
                }

                #region --- SPLINE special handling --- 
                // Got error (OpenCASCADE error: BSpline curve: Knots interval values too close) so comment up for future study *****
                if (entity == "SPLINE")
                {
                    int localColor = 7;
                    List<(double x, double y, double z)> controlPoints = new();
                    int splineDegree = 0;

                    i++; // Move to next pair
                    while (i < pairs.Count)
                    {
                        var (c, v) = pairs[i];

                        if (c == "0") break; // End of entity

                        if (c == "70") int.TryParse(v, out _); // spline flags (optional)
                        else if (c == "71") int.TryParse(v, out splineDegree); // spline degree
                        else if (c == "62") int.TryParse(v, out localColor);
                        else if (c == "10")
                        {
                            double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out double x);
                            double y = 0, z = 0;

                            // read next two values: 20 (Y), 30 (Z)
                            if (i + 2 < pairs.Count &&
                                pairs[i + 1].Item1 == "20" &&
                                pairs[i + 2].Item1 == "30")
                            {
                                double.TryParse(pairs[i + 1].Item2, NumberStyles.Float, CultureInfo.InvariantCulture, out y);
                                double.TryParse(pairs[i + 2].Item2, NumberStyles.Float, CultureInfo.InvariantCulture, out z);
                                controlPoints.Add((x, y, z));
                                i += 2; // move past 20, 30
                            }
                        }

                        i++;
                    }

                    if (controlPoints.Count > 0)
                    {
                        splinesList.Add((controlPoints, localColor, splineDegree));
                    }

                    i--; // backtrack to let main loop proceed correctly
                    continue;
                }

                #endregion

                // --- ELLIPSE special handling --- 
                if (entity == "ELLIPSE")
                {
                    i++; // move to next pair after ELLIPSE
                    while (i < pairs.Count)
                    {
                        var (c, v) = pairs[i];

                        // End of entity
                        if (c == "0") break;

                        if (c == "10") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out cx); // X center
                        else if (c == "20") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out cy); // Y center
                        else if (c == "40") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out semiMajor); // Semi-major axis
                        else if (c == "41") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out semiMinor); // Semi-minor axis
                        else if (c == "50") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out rotationAngle); // Rotation angle
                        else if (c == "62") int.TryParse(v, out color); // Color
                        else if (c == "6") linetype = v; // Line type

                        i++;
                    }

                    // Add the parsed ellipse data to the ellipsesList
                    ellipsesList.Add((cx, cy, semiMajor, semiMinor, rotationAngle, color, linetype));
                    i--; // so the outer loop sees the right next record
                    continue;
                }

                // ---------------- DIMENSION ----------------
                if (entity == "DIMENSION")
                {
                    double dimX1 = 0, dimY1 = 0, dimX2 = 0, dimY2 = 0;
                    double dimHeight = 0, dimRotation = 0;
                    string dimText = string.Empty;
                    int dimColor = 7, dimTextColor = 7;
                    string dimLinetype = "CONTINUOUS";

                    // Read all pairs for this DIMENSION entity
                    i++;
                    while (i < pairs.Count)
                    {
                        var (c, v) = pairs[i];
                        if (c == "0") { i--; break; }

                        if (c == "10") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out dimX1);
                        else if (c == "20") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out dimY1);
                        else if (c == "11") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out dimX2);
                        else if (c == "21") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out dimY2);
                        else if (c == "40") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out dimHeight);
                        else if (c == "1") dimText = v;
                        else if (c == "62") int.TryParse(v, out dimColor);
                        else if (c == "6") dimLinetype = v;

                        i++;
                    }

                    // Linear dimension (we treat all sample as linear for now)
                    linearDimensionsList.Add((dimX1, dimY1, 0, dimX2, dimY2, 0, dimX1 + 10, dimY1 + 10, dimHeight, dimRotation, dimColor, dimColor, dimLinetype));
                    textsList.Add((dimX1, dimY1, dimText, dimHeight, dimRotation, dimColor));
                    linesList.Add((dimX1, dimY1, dimX2, dimY2, dimColor, "DIMENSION"));
                    continue;
                }


                // --- normal entity loop ---
                for (++i; i < pairs.Count; i++)
                {
                    var (c, v) = pairs[i];
                    if (c == "0") { i--; break; }

                    double dval = 0; int ival = 0;
                    double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out dval);
                    int.TryParse(v, out ival);

                    switch (entity)
                    {
                        case "SOLID":
                            if (c == "10") x1 = dval;
                            else if (c == "20") y1 = dval;
                            else if (c == "11") x2 = dval;
                            else if (c == "21") y2 = dval;
                            else if (c == "12") x3 = dval;
                            else if (c == "22") y3 = dval;
                            else if (c == "13") x4 = dval;
                            else if (c == "23") y4 = dval;
                            else if (c == "62") color = ival;
                            break;

                        case "ARC":
                            if (c == "10") cx = dval;
                            else if (c == "20") cy = dval;
                            else if (c == "40") r = dval;
                            else if (c == "50") startAngle = dval;
                            else if (c == "51") endAngle = dval;
                            else if (c == "62") color = ival;
                            else if (c == "6") linetype = v;
                            break;

                        case "POINT":
                            if (c == "10") px = dval;
                            else if (c == "20") py = dval;
                            else if (c == "62") color = ival;
                            break;

                        case "LINE":
                            if (c == "10") x1 = dval;
                            else if (c == "20") y1 = dval;
                            else if (c == "11") x2 = dval;
                            else if (c == "21") y2 = dval;
                            else if (c == "62") color = ival;
                            else if (c == "6") linetype = v;
                            break;

                        case "CIRCLE":
                            if (c == "10") cx = dval;
                            else if (c == "20") cy = dval;
                            else if (c == "40") r = dval;
                            else if (c == "62") color = ival;
                            else if (c == "6") linetype = v;
                            break;

                        case "TEXT":
                            if (c == "10") tx = dval;
                            else if (c == "20") ty = dval;
                            else if (c == "1") textValue = v;
                            else if (c == "40") height = dval;
                            else if (c == "50") rotation = dval;
                            else if (c == "62") color = ival;
                            break;

                        case "BYBLOCK":
                            if (c == "10") x1 = dval;
                            else if (c == "20") y1 = dval;
                            else if (c == "11") x2 = dval;
                            else if (c == "21") y2 = dval;
                            else if (c == "62") color = ival;
                            break;

                        case "VERTEX":
                            if (c == "10") x1 = dval;
                            else if (c == "20") y1 = dval;
                            else if (c == "30") pz = dval;
                            else if (c == "62") color = ival;
                            break;
                    }
                }

                // finalize
                switch (entity)
                {
                    case "SOLID":
                        solidsList.Add((x1, y1, x2, y2, x3, y3, x4, y4, color));
                        break;
                    case "ARC":
                        arcsList.Add((cx, cy, r, startAngle, endAngle, color, linetype));
                        break;
                    case "POINT":
                        pointsList.Add((px, py, color));
                        break;
                    case "LINE":
                        linesList.Add((x1, y1, x2, y2, color, linetype));
                        break;
                    case "CIRCLE":
                        circlesList.Add((cx, cy, r, color, linetype));
                        break;
                    case "TEXT":
                        textsList.Add((tx, ty, textValue, height, rotation, color));
                        break;
                    case "BYBLOCK":
                        byBlocksList.Add((x1, y1, x2, y2, color));
                        break;
                    case "VERTEX":
                        verticesList.Add((x1, y1, pz, color));
                        break;
                }
            }

            return (
                linearDimensionsList,
                angularDimensionsList,
                radialDimensionsList,
                diameterDimensionsList,
                ellipsesList,
                splinesList,
                polylinesList,
                verticesList,
                byBlocksList,
                solidsList,
                arcsList,
                pointsList,
                linesList,
                circlesList,
                textsList);
        }


        // ✅ Load DXF and draw
        public async Task LoadDxfAsync(string filePath)
        {
            if (viewer == null) return; // viewer not ready yet

            if (string.IsNullOrEmpty(filePath) || !File.Exists(filePath)) return;

            try
            {
                // parse on background thread
                var (
                    linearDimensionsList,
                    angularDimensionsList,
                    radialDimensionsList,
                    diameterDimensionsList,
                    ellipsesList,
                    splinesList,
                    polylinesList,
                    verticesList,
                    byBlocksList,
                    solidsList,
                    arcsList,
                    pointsList,
                    linesList,
                    circlesList,
                    textsListRaw) = await Task.Run(() => ParseDxfEntities(filePath));

                // make sure viewer is present
                if (viewer == null || viewer.NativeHandle == IntPtr.Zero) return;

                // Clear existing shapes
                if (viewer?.NativeHandle != IntPtr.Zero)
                    ClearAllShapes(viewer.NativeHandle);

                _dxfShapeDict.Clear(); // <— clear previous IDs

                // Batch and draw ByBlock entities
                if (byBlocksList?.Count > 0)
                {
                    await DrawEntitiesBatch(byBlocksList, async (batch) =>
                    {
                        var byBlockBatch = batch.Select(b => (b.x1, b.y1, 0.0, b.x2, b.y2, 0.0, b.color)).ToList();
                        await ByBlock(viewer, byBlockBatch);
                    });
                }

                // Batch and draw polylines
                if (verticesList?.Count > 0)
                {
                    await DrawEntitiesBatch(verticesList, async (batch) =>
                    {
                        var vertexBatch = batch.Select(v => (v.x, v.y, 0.0, 0.0, 0.0, 0.0, v.color)).ToList();
                        await Vertex(viewer, vertexBatch);  // Replace with actual method for drawing vertices
                    });

                }

                foreach (var (vertices, closed) in polylinesList)
                {
                    await Polyline(viewer, vertices, closed);
                }

                // Batch and draw solids
                if (solidsList?.Count > 0)
                {
                    await DrawEntitiesBatch(solidsList, async (batch) =>
                    {
                        await Solid(viewer, batch);
                    });
                }

                // Batch and draw arcs
                if (arcsList?.Count > 0)
                {
                    await DrawEntitiesBatch(arcsList, async (batch) =>
                    {
                        await Arc(viewer, batch);
                    });
                }

                // Batch and draw points
                if (pointsList?.Count > 0)
                {
                    await DrawEntitiesBatch(pointsList, async (batch) =>
                    {
                        await Point(viewer, batch);
                    });
                }

                // Batch and draw lines
                if (linesList?.Count > 0)
                {
                    await DrawEntitiesBatch(linesList, async (batch) =>
                    {
                        await Line(viewer, batch);
                    });
                }

                // Batch and draw circles
                if (circlesList?.Count > 0)
                {
                    await DrawEntitiesBatch(circlesList, async (batch) =>
                    {
                        await Circle(viewer, batch);
                    });
                }

                // --- Batch and Draw Ellipses ---
                if (ellipsesList?.Count > 0)
                {
                    await DrawEntitiesBatch(ellipsesList, async (batch) =>
                    {
                        await Ellipse(viewer, batch);
                    });
                }

                // --- Draw SPLINES ---
                if (splinesList?.Count > 0)
                {
                    await DrawEntitiesBatch(splinesList, async (batch) =>
                    {
                        // Handle drawing of splines here
                        foreach (var (controlPoints, color, degree) in batch)
                        {
                            // Assuming `DrawSpline` is a method to draw splines that takes control points, color, and degree
                            await Spline(viewer, controlPoints, color, degree);
                        }
                    });
                }

                // --- Draw DIMENSIONS ---
                var allDimensions = new List<DimensionItem>();

                // --- Linear Dimensions ---
                if (linearDimensionsList?.Count > 0)
                {
                    allDimensions.AddRange(linearDimensionsList.Select(d =>
                        new DimensionItem
                        {
                            StartX = d.startX,
                            StartY = d.startY,
                            StartZ = d.startZ,
                            EndX = d.endX,
                            EndY = d.endY,
                            EndZ = d.endZ,
                            LeaderX = d.textX,   // from tuple
                            LeaderY = d.textY,
                            Text = d.linetype,   // or text if your tuple has it
                            DimColor = d.dimColor,
                            Type = "Linear"
                        }));
                }

                // --- Radial Dimensions ---
                if (radialDimensionsList?.Count > 0)
                {
                    allDimensions.AddRange(radialDimensionsList.Select(d =>
                        new DimensionItem
                        {
                            StartX = d.centerX,
                            StartY = d.centerY,
                            StartZ = d.centerZ,
                            EndX = d.centerX + d.radius, // approximate
                            EndY = d.centerY,
                            EndZ = d.centerZ,
                            LeaderX = d.textX,
                            LeaderY = d.textY,
                            Text = d.linetype, // use correct tuple field
                            DimColor = d.dimColor,
                            Type = "Radial"
                        }));
                }

                // --- Diameter Dimensions ---
                if (diameterDimensionsList?.Count > 0)
                {
                    allDimensions.AddRange(diameterDimensionsList.Select(d =>
                        new DimensionItem
                        {
                            StartX = d.centerX,
                            StartY = d.centerY,
                            StartZ = d.centerZ,
                            EndX = d.centerX + d.diameter / 2,
                            EndY = d.centerY,
                            EndZ = d.centerZ,
                            LeaderX = d.textX,
                            LeaderY = d.textY,
                            Text = d.linetype,
                            DimColor = d.dimColor,
                            Type = "Diameter"
                        }));
                }

                // --- Angular Dimensions ---
                if (angularDimensionsList?.Count > 0)
                {
                    allDimensions.AddRange(angularDimensionsList.Select(d =>
                        new DimensionItem
                        {
                            StartX = d.vertexX,
                            StartY = d.vertexY,
                            StartZ = d.vertexZ,
                            EndX = d.line2X,   // your tuple fields
                            EndY = d.line2Y,
                            EndZ = d.line2Z,
                            LeaderX = d.textX,
                            LeaderY = d.textY,
                            Text = d.linetype,
                            DimColor = d.dimColor,
                            Type = "Angular"
                        }));
                }

                // --- Batch Draw ---
                if (allDimensions.Count > 0)
                {
                    await DrawEntitiesBatch(allDimensions, async (batch) =>
                    {
                        foreach (var dim in batch)
                        {
                            await Dimension(viewer, new List<DimensionItem> { dim });
                        }
                    });
                }

                // --- Prepare Texts for DrawTextBatch ---
                if (textsListRaw?.Count > 0 && viewer?.NativeHandle != IntPtr.Zero)
                {
                    await DrawEntitiesBatch(textsListRaw, async (batch) =>
                    {
                        await Text(viewer, batch);
                    });
                }

                //var title = (string)Application.Current.Resources["str_sousahouhou"];
                //viewModelSousahouhou = new EnvViewModel<EnvSousahouhouModel>(title);
                //var data = await viewModelSousahouhou.LoadModelAsync((Expression<Func<EnvSousahouhouModel, bool>>)(x => x.Title == title));
                //if (data is null) return;
                //await Attach(HostPanel, viewer, data.First());
                await Attach(HostPanel, viewer);

                if (viewer?.ViewPtr != IntPtr.Zero)
                {
                    // Make sure FitAll runs on UI thread and after host layout
                    await Application.Current.Dispatcher.InvokeAsync(async () =>
                    {
                        // ✅ Use HostPanel dimensions
                        int width = Math.Max(HostPanel.Width, 1);
                        int height = Math.Max(HostPanel.Height, 1);

                        ResizeViewer(viewer.NativeHandle, width, height);

                        // ✅ reset camera to +Z, no twist, fit all
                        OCCBridge.ViewHelper.ResetView(viewer.ViewPtr);

                        SetShaded(viewer.NativeHandle);
                    });
                }
            }
            finally
            {
                if (loadingOverlay != null)
                {
                    await Application.Current.Dispatcher.InvokeAsync(() =>
                    {
                        loadingOverlay.Visible = false;
                        ShapeDrawer.ResetView(viewer.NativeHandle);
                    });
                }


            }
        }
    }
}

```

---

## 7️⃣ Step 7: Additional Helpers

* **EntityDrawerHelper.cs**: Handles drawing entities like lines, circles, arcs.
* **ShapeDrawer**: Wraps OCC drawing APIs.
* **ViewerManager**: Initializes and resizes OCC viewer.

```csharp
using OCCBridge;
using System.IO;
using static WpfApp1_Test.DxfHelper;

namespace WpfApp1_Test
{
    public static class EntityDrawerHelper
    {
        public static readonly Dictionary<int, object> _dxfShapeDict = new();
        public static int _nextShapeId = 1; // incremental unique ID for each shape

        private const int BatchSize = 5000;

        public static IEnumerable<(string code, string value)> EnumerateDxfPairs(TextReader sr)
        {
            string? code;
            while ((code = sr.ReadLine()) != null)
            {
                string? value = sr.ReadLine();
                if (value == null)
                    yield break;

                yield return (code.Trim(), value.Trim());
            }
        }

        public static List<(string code, string value)> ReadDxfPairs(string path)
        {
            var pairs = new List<(string code, string value)>(8192);
            using var sr = new StreamReader(path);
            string? code;
            while ((code = sr.ReadLine()) != null)
            {
                string? value = sr.ReadLine();
                if (value == null) break;
                pairs.Add((code.Trim(), value.Trim()));
            }
            return pairs;
        }


        public static IEnumerator<(string Code, string Value)> PushBack(
        IEnumerator<(string Code, string Value)> enumerator,
        (string Code, string Value) current)
        {
            // Create a new enumerator with the "pushed back" item
            IEnumerable<(string, string)> Inner()
            {
                yield return current;
                while (enumerator.MoveNext())
                    yield return enumerator.Current;
            }
            return Inner().GetEnumerator();
        }

        // A method to handle batching and drawing
        public static async Task DrawEntitiesBatch<T>(List<T> entitiesList, Func<List<T>, Task> drawBatchFunc)
        {
            var batch = new List<T>(BatchSize);

            foreach (var entity in entitiesList)
            {
                batch.Add(entity);
                if (batch.Count >= BatchSize)
                {
                    await drawBatchFunc(batch);  // Call drawing method
                    batch.Clear();  // Clear the batch
                    await Task.Yield();  // Yield for UI update
                }
            }

            // Handle any remaining items
            if (batch.Count > 0)
            {
                await drawBatchFunc(batch);
            }
        }
        // ----- Color mapper -----
        public static (byte r, byte g, byte b) AcadColorToRgb(int index)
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

        public static unsafe async Task Spline(
            ViewerHandle viewer,
            List<(double x, double y, double z)> controlPoints,
            int color,
            int degree,
            List<double> rawKnots = null,
            List<int> rawMultiplicities = null)
        {
            if (viewer?.ContextPtr == IntPtr.Zero || controlPoints == null || controlPoints.Count < 2)
                return;

            int numPoints = controlPoints.Count;
            //Console.WriteLine($"Number of control points: {numPoints}");

            if (degree < 1 || degree >= numPoints)
            {
                Console.WriteLine($"Invalid spline degree {degree} for {numPoints} control points.");
                return;
            }

            // Convert to arrays
            double[] xArr = controlPoints.Select(p => p.x).ToArray();
            double[] yArr = controlPoints.Select(p => p.y).ToArray();
            double[] zArr = controlPoints.Select(p => p.z).ToArray();


            // Debugging: Print out control points
            /*
            Console.WriteLine("Control Points:");
            foreach (var p in controlPoints)
            {
                Console.WriteLine($"({p.x}, {p.y}, {p.z})");
            }
            */

            var rgb = AcadColorToRgb(color);
            int[] rArr = Enumerable.Repeat((int)rgb.r, numPoints).ToArray();
            int[] gArr = Enumerable.Repeat((int)rgb.g, numPoints).ToArray();
            int[] bArr = Enumerable.Repeat((int)rgb.b, numPoints).ToArray();
            double[] transparencyArr = new double[numPoints]; // All 0.0 = opaque

            // Handle knots and multiplicities
            double[] knotArr;
            int[] multArr;

            if (rawKnots != null && rawMultiplicities != null &&
                rawKnots.Count == rawMultiplicities.Count &&
                rawKnots.Count > 0)
            {
                (knotArr, multArr) = SanitizeKnotMultiplicity(rawKnots, rawMultiplicities, degree);
            }
            else
            {
                (knotArr, multArr) = GenerateUniformClampedKnots(numPoints, degree);
            }

            int numKnots = knotArr.Length;

            //Console.WriteLine("Knots: " + string.Join(", ", knotArr));
            //Console.WriteLine("Multiplicities: " + string.Join(", ", multArr));

            // Pin arrays and get pointers
            fixed (double* xPtr = xArr)
            fixed (double* yPtr = yArr)
            fixed (double* zPtr = zArr)
            fixed (int* rPtr = rArr)
            fixed (int* gPtr = gArr)
            fixed (int* bPtr = bArr)
            fixed (double* transparencyPtr = transparencyArr)
            fixed (double* knotPtr = knotArr)
            fixed (int* multPtr = multArr)
            {
                var ids = SplineDrawer.DrawSplineWithKnotsBatch(
                    viewer.ContextPtr,
                    xPtr, yPtr, zPtr,
                    rPtr, gPtr, bPtr,
                    transparencyPtr,
                    degree,
                    knotPtr,
                    multPtr,
                    numPoints,
                    numKnots);

                for (int i = 0; i < ids.Length; i++)
                {
                    _dxfShapeDict[ids[i]] = new { Type = "Spline", Index = i };
                }
            }
        }
        /// <summary>Generate a safe uniform clamped knot vector + multiplicities.</summary>
        public static (double[] knots, int[] multiplicities) GenerateUniformClampedKnots(int numPoints, int degree)
        {
            // Total number of knots should be numPoints + degree + 1
            int numKnots = numPoints + degree + 1;
            // Number of internal knots should be numKnots - 2 * (degree + 1)
            int internalKnotsCount = numKnots - 2 * (degree + 1);

            // Log the input values and total knots
            //Console.WriteLine($"Generating knots for numPoints: {numPoints}, degree: {degree}");
            //Console.WriteLine($"Total Knots Expected: {numKnots}, Internal Knots Count: {internalKnotsCount}");

            // Lists to store knots and multiplicities
            List<double> knots = new List<double>();
            List<int> multiplicities = new List<int>();

            // Add the start knot (0.0) with multiplicity degree + 1
            knots.Add(0.0);
            multiplicities.Add(degree + 1);

            // Add internal knots (uniformly spaced between 0 and 1)
            if (internalKnotsCount > 0)
            {
                double step = 1.0 / (internalKnotsCount + 1);
                for (int i = 1; i <= internalKnotsCount; i++)
                {
                    knots.Add(i * step);  // Evenly distribute internal knots
                    multiplicities.Add(1); // Internal knots always have multiplicity 1
                }
            }

            // Add the end knot (1.0) with multiplicity degree + 1
            knots.Add(1.0);
            multiplicities.Add(degree + 1);

            // Log the generated knots and multiplicities
            //Console.WriteLine($"Generated Knots: {string.Join(", ", knots)}");
            //Console.WriteLine($"Generated Multiplicities: {string.Join(", ", multiplicities)}");

            // Verify that the number of knots matches the expected count
            //Console.WriteLine($"Final Knots Count: {knots.Count} (Expected: {numKnots})");

            // Return the final result
            return (knots.ToArray(), multiplicities.ToArray());
        }

        /// <summary>Sanitize provided knots and multiplicities: ensure spacing, enforce monotonicity, clamp mults.</summary>
        private static (double[] knots, int[] mults) SanitizeKnotMultiplicity(List<double> rawKnots, List<int> rawMults, int degree)
        {
            double epsilon = 1e-7;

            List<double> uniq = new List<double>();
            List<int> mults = new List<int>();

            // Merge duplicate knots and their multiplicities
            for (int i = 0; i < rawKnots.Count; i++)
            {
                double kv = rawKnots[i];
                int mv = rawMults[i];

                if (uniq.Count == 0)
                {
                    uniq.Add(kv);
                    mults.Add(mv);
                }
                else
                {
                    double last = uniq[^1];
                    if (kv <= last + epsilon)
                    {
                        // Merge multiplicity for duplicate or too close knots
                        mults[^1] += mv;
                    }
                    else
                    {
                        uniq.Add(kv);
                        mults.Add(mv);
                    }
                }
            }

            // Enforce multiplicity <= degree for interior knots
            for (int i = 1; i + 1 < mults.Count; i++)
            {
                if (mults[i] > degree)
                    mults[i] = degree;
            }

            // First/last multiplicity should be degree + 1 for clamped knots
            mults[0] = Math.Max(mults[0], degree + 1);
            mults[^1] = Math.Max(mults[^1], degree + 1);

            //Console.WriteLine("Sanitized Knots: " + string.Join(", ", uniq));
            //Console.WriteLine("Sanitized Multiplicities: " + string.Join(", ", mults));

            return (uniq.ToArray(), mults.ToArray());
        }

        public static async Task Polyline(ViewerHandle viewer, List<(double x, double y, double z, int color)> polylineVertices, bool isClosed)
        {
            if (polylineVertices == null || polylineVertices.Count < 2 || viewer?.ContextPtr == IntPtr.Zero) return;

            int n = polylineVertices.Count;

            double[] xArr = polylineVertices.Select(p => p.x).ToArray();
            double[] yArr = polylineVertices.Select(p => p.y).ToArray();
            double[] zArr = polylineVertices.Select(p => p.z).ToArray();

            int[] rArr = polylineVertices.Select(p => (int)AcadColorToRgb(p.color).r).ToArray();
            int[] gArr = polylineVertices.Select(p => (int)AcadColorToRgb(p.color).g).ToArray();
            int[] bArr = polylineVertices.Select(p => (int)AcadColorToRgb(p.color).b).ToArray();

            double[] transparencyArr = new double[n]; // all 0 (opaque)
            bool[] closedArr = new bool[n];           // same value for all vertices
            for (int i = 0; i < n; i++) closedArr[i] = isClosed;

            var ids = PolylineDrawer.DrawPolylineBatch(
                viewer.ContextPtr,
                xArr, yArr, zArr,
                rArr, gArr, bArr,
                transparencyArr,
                closedArr);

            for (int i = 0; i < ids.Length; i++)
                _dxfShapeDict[ids[i]] = new { Type = "Polyline", Data = polylineVertices[i] };
        }

        public static async Task Vertex(ViewerHandle viewer, List<(double x, double y, double z1, double z2, double z3, double z4, int color)> batch)
        {
            if (batch == null || batch.Count == 0 || viewer?.ContextPtr == IntPtr.Zero) return;

            int n = batch.Count;

            // Prepare the arrays for coordinates (all z-coordinates are assumed to be 0 for 2D points)
            double[] xArr = batch.Select(b => b.x).ToArray();
            double[] yArr = batch.Select(b => b.y).ToArray();
            double[] zArr = new double[n];  // Z is assumed to be 0 for 2D points

            // Colors
            int[] rArr = batch.Select(b => (int)AcadColorToRgb(b.color).r).ToArray();
            int[] gArr = batch.Select(b => (int)AcadColorToRgb(b.color).g).ToArray();
            int[] bArr = batch.Select(b => (int)AcadColorToRgb(b.color).b).ToArray();

            // Transparency
            double[] tArr = new double[n]; // Default transparency (0 = fully opaque)

            // Call the method that interfaces with OpenCASCADE to draw the points
            var ids = VertexDrawer.DrawVertexBatch(
                viewer.ContextPtr,
                xArr, yArr, zArr,  // Coordinates
                rArr, gArr, bArr,   // Colors
                tArr);              // Transparency

            // Store the IDs of the drawn entities in the dictionary (optional)
            for (int i = 0; i < ids.Length; i++)
                _dxfShapeDict[ids[i]] = new { Type = "Vertex", Data = batch[i] };
        }

        public static async Task Text(ViewerHandle viewer, List<(double x, double y, string value, double height, double rotation, int color)> textsListRaw)
        {
            int n = textsListRaw.Count;

            // Prepare arrays
            double[] x = textsListRaw.Select(t => t.x).ToArray();
            double[] y = textsListRaw.Select(t => t.y).ToArray();
            double[] z = new double[n]; // 2D DXF, Z = 0
            string[] textVals = textsListRaw.Select(t => t.value ?? "").ToArray();
            double[] heights = textsListRaw.Select(t => t.height).ToArray();
            double[] rotations = textsListRaw.Select(t => t.rotation).ToArray();
            double[] widthFactors = Enumerable.Repeat(1.0, n).ToArray();  // Default width factor = 1.0

            // Prepare RGB colors
            var rgbList = textsListRaw.Select(t => AcadColorToRgb(t.color)).ToArray();
            int[] r = rgbList.Select(c => (int)c.r).ToArray();
            int[] g = rgbList.Select(c => (int)c.g).ToArray();
            int[] b = rgbList.Select(c => (int)c.b).ToArray();

            // Transparency (opaque)
            double[] transparency = new double[n];

            // Call the method to draw texts
            TextDrawer.DrawTextBatch(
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

        public static async Task ByBlock(ViewerHandle viewer, List<(double x1, double y1, double z1, double x2, double y2, double z2, int color)> batch)
        {
            if (batch == null || batch.Count == 0 || viewer?.ContextPtr == IntPtr.Zero) return;

            int n = batch.Count;

            // Prepare the arrays for coordinates
            double[] x1Arr = batch.Select(b => b.x1).ToArray();
            double[] y1Arr = batch.Select(b => b.y1).ToArray();
            double[] z1Arr = new double[n];  // Z is assumed to be 0 by default

            double[] x2Arr = batch.Select(b => b.x2).ToArray();
            double[] y2Arr = batch.Select(b => b.y2).ToArray();
            double[] z2Arr = new double[n];

            // Colors
            int[] rArr = batch.Select(b => (int)AcadColorToRgb(b.color).r).ToArray();
            int[] gArr = batch.Select(b => (int)AcadColorToRgb(b.color).g).ToArray();
            int[] bArr = batch.Select(b => (int)AcadColorToRgb(b.color).b).ToArray();

            // Transparency
            double[] tArr = new double[n]; // Default transparency (0 = fully opaque)

            // Call the method that interfaces with OpenCASCADE
            var ids = ByblockDrawer.DrawByblockBatch(
                viewer.ContextPtr,
                x1Arr, y1Arr, z1Arr,
                x2Arr, y2Arr, z2Arr,
                rArr, gArr, bArr,
                tArr);

            // Store the IDs of the drawn entities in the dictionary
            for (int i = 0; i < ids.Length; i++)
                _dxfShapeDict[ids[i]] = new { Type = "ByBlock", Data = batch[i] };
        }

        public static async Task Solid(ViewerHandle viewer, List<(double x1, double y1, double x2, double y2, double x3, double y3, double x4, double y4, int color)> batch)
        {
            if (batch == null || batch.Count == 0 || viewer?.ContextPtr == IntPtr.Zero) return;

            int n = batch.Count;
            double[] x1Arr = batch.Select(s => s.x1).ToArray();
            double[] y1Arr = batch.Select(s => s.y1).ToArray();
            double[] z1Arr = new double[n];

            double[] x2Arr = batch.Select(s => s.x2).ToArray();
            double[] y2Arr = batch.Select(s => s.y2).ToArray();
            double[] z2Arr = new double[n];

            double[] x3Arr = batch.Select(s => s.x3).ToArray();
            double[] y3Arr = batch.Select(s => s.y3).ToArray();
            double[] z3Arr = new double[n];

            double[] x4Arr = batch.Select(s => s.x4).ToArray();
            double[] y4Arr = batch.Select(s => s.y4).ToArray();
            double[] z4Arr = new double[n];

            int[] rArr = batch.Select(s => (int)AcadColorToRgb(s.color).r).ToArray();
            int[] gArr = batch.Select(s => (int)AcadColorToRgb(s.color).g).ToArray();
            int[] bArr = batch.Select(s => (int)AcadColorToRgb(s.color).b).ToArray();
            double[] tArr = new double[n];

            var ids = SolidDrawer.DrawSolidBatch(
                viewer.ContextPtr,
                x1Arr, y1Arr, z1Arr,
                x2Arr, y2Arr, z2Arr,
                x3Arr, y3Arr, z3Arr,
                x4Arr, y4Arr, z4Arr,
                rArr, gArr, bArr,
                tArr);

            for (int i = 0; i < ids.Length; i++)
                _dxfShapeDict[ids[i]] = new { Type = "Solid", Data = batch[i] };
        }

        public static async Task Arc(ViewerHandle viewer, List<(double cx, double cy, double r, double startAngle, double endAngle, int color, string lineType)> batch)
        {
            if (batch == null || batch.Count == 0 || viewer?.ContextPtr == IntPtr.Zero)
                return;

            int n = batch.Count;
            double[] xArr = batch.Select(a => a.cx).ToArray();
            double[] yArr = batch.Select(a => a.cy).ToArray();
            double[] zArr = new double[n];
            double[] rArr = batch.Select(a => a.r).ToArray();
            double[] startArr = batch.Select(a => a.startAngle).ToArray();
            double[] endArr = batch.Select(a => a.endAngle).ToArray();
            int[] cR = batch.Select(a => (int)AcadColorToRgb(a.color).r).ToArray();
            int[] cG = batch.Select(a => (int)AcadColorToRgb(a.color).g).ToArray();
            int[] cB = batch.Select(a => (int)AcadColorToRgb(a.color).b).ToArray();
            double[] tArr = new double[n];
            string[] lineTypeArr = batch.Select(a => a.lineType ?? "CONTINUOUS").ToArray();

            var ids = ArcDrawer.DrawArcBatch(
                viewer.ContextPtr,
                xArr, yArr, zArr,
                rArr,
                startArr, endArr,
                lineTypeArr,
                cR, cG, cB,
                tArr);

            for (int i = 0; i < ids.Length; i++)
                _dxfShapeDict[ids[i]] = new { Type = "Arc", Data = batch[i] };
        }

        public static async Task Point(ViewerHandle viewer, List<(double x, double y, int color)> batch)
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

        public static async Task Line(ViewerHandle viewer, List<(double x1, double y1, double x2, double y2, int color, string lineType)> batch)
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
                viewer.NativeHandle,
                x1Arr, y1Arr, z1Arr,
                x2Arr, y2Arr, z2Arr,
                lineTypeArr,
                rArr, gArr, bArr, tArr);
            for (int i = 0; i < ids.Length; i++)
                _dxfShapeDict[ids[i]] = new { Type = "Line", Data = batch[i] };

        }

        public static async Task Circle(ViewerHandle viewer, List<(double cx, double cy, double r, int color, string lineType)> batch)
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

        public static async Task Ellipse(ViewerHandle viewer, List<(double cx, double cy, double semiMajor, double semiMinor, double rotationAngle, int color, string lineType)> batch)
        {
            if (batch == null || batch.Count == 0 || viewer?.ContextPtr == IntPtr.Zero)
                return;

            int n = batch.Count;
            double[] xArr = batch.Select(c => c.cx).ToArray();
            double[] yArr = batch.Select(c => c.cy).ToArray();
            double[] zArr = new double[n];  // Assuming 0 for z coordinate (planar ellipses)
            double[] semiMajorArr = batch.Select(c => c.semiMajor).ToArray();
            double[] semiMinorArr = batch.Select(c => c.semiMinor).ToArray();
            double[] rotationAngleArr = batch.Select(c => c.rotationAngle).ToArray();
            int[] cR = batch.Select(c => (int)AcadColorToRgb(c.color).r).ToArray();
            int[] cG = batch.Select(c => (int)AcadColorToRgb(c.color).g).ToArray();
            int[] cB = batch.Select(c => (int)AcadColorToRgb(c.color).b).ToArray();
            double[] tArr = new double[n];  // Assuming no transparency (can be adjusted if needed)

            string[] lineTypeArr = batch.Select(b => b.lineType ?? "CONTINUOUS").ToArray();

            var ids = EllipseDrawer.DrawEllipseBatch(
                viewer.ContextPtr,
                xArr, yArr, zArr,
                semiMajorArr, semiMinorArr, rotationAngleArr,
                lineTypeArr,
                cR, cG, cB, tArr);

            for (int i = 0; i < ids.Length; i++)
                _dxfShapeDict[ids[i]] = new { Type = "Ellipse", Data = batch[i] };
        }

        public static async Task Dimension(ViewerHandle viewer, List<DimensionItem> batch)
        {
            if (batch == null || batch.Count == 0 || viewer?.ContextPtr == IntPtr.Zero)
                return;

            int n = batch.Count;

            double[] startXArr = batch.Select(d => d.StartX).ToArray();
            double[] startYArr = batch.Select(d => d.StartY).ToArray();
            double[] startZArr = batch.Select(d => d.StartZ).ToArray();

            double[] endXArr = batch.Select(d => d.EndX).ToArray();
            double[] endYArr = batch.Select(d => d.EndY).ToArray();
            double[] endZArr = batch.Select(d => d.EndZ).ToArray();

            double[] leaderXArr = batch.Select(d => d.LeaderX).ToArray();
            double[] leaderYArr = batch.Select(d => d.LeaderY).ToArray();
            double[] leaderZArr = new double[n]; // Z=0 for leader

            int[] cR = batch.Select(d => (int)AcadColorToRgb(d.DimColor).r).ToArray();
            int[] cG = batch.Select(d => (int)AcadColorToRgb(d.DimColor).g).ToArray();
            int[] cB = batch.Select(d => (int)AcadColorToRgb(d.DimColor).b).ToArray();

            string[] textArr = batch.Select(d => d.Text ?? "").ToArray();
            string[] typeArr = batch.Select(d => d.Type ?? "Linear").ToArray();

            var ids = DimensionDrawer.DrawDimensionBatch(
                viewer.ContextPtr,
                startXArr, startYArr, startZArr,
                endXArr, endYArr, endZArr,
                leaderXArr, leaderYArr, leaderZArr,
                textArr,
                typeArr,
                cR, cG, cB);

            for (int i = 0; i < ids.Length; i++)
                _dxfShapeDict[ids[i]] = new { Type = "Dimension", Data = batch[i] };
        }
    }
}
```

---

## Step 8: Build the Window Form LoadDxf.cs

1. LoadDxf.cs
```csharp
namespace WpfApp1_Test
{
    public partial class LoadDxf : Form
    {
        public LoadDxf(bool test)
        {
            //InitializeComponent();
        }
    }
}
``` 

2. LoadDxf.Designer.cs
```csharp
using OCCBridge;
using System.Globalization;
using System.IO;
using System.Linq;
using System.Linq.Expressions;
using System.Timers;
using System.Windows.Forms;
using System.Windows.Shapes;
using static OCCBridge.ByblockDrawer;
using static OCCBridge.DimensionDrawer;
using static OCCBridge.LineDrawer;
using static OCCBridge.MouseHandler;
using static OCCBridge.ShapeDrawer;
using static OCCBridge.TextDrawer;
using static OCCBridge.ViewerManager;
using Application = System.Windows.Application;

namespace WpfApp1_Test
{
    partial class LoadDxf
    {
        public ViewerHandle viewer { get; private set; }
        public Panel HostPanel { get; private set; }

        public LoadDxf()
        {
            HostPanel = new Panel   // DoubleBufferedPanel will cause screen turn to blank white issue 
            {
                Dock = DockStyle.Fill,
                BorderStyle = BorderStyle.None,
            };
            // wait for handle before creating viewer
            HostPanel.HandleCreated += (s, e) =>
            {
                // Use Task.Run to execute InitializeViewer asynchronously without blocking the UI thread
                Task.Run(async () => await InitializeViewer());
            };
        }

        #region Countdown Overlay
        private Panel loadingOverlay;
        private Label countdownLabel;

        public async Task InitializeCountdownOverlay()
        {
            if (HostPanel == null) return;

            // Get WPF Color from resource
            var wpfColor = (System.Windows.Media.Color)Application.Current.FindResource("cor_ThemeDisabledForeground");

            // Convert to WinForms color
            var winFormsColor = System.Drawing.Color.FromArgb(wpfColor.A, wpfColor.R, wpfColor.G, wpfColor.B);

            // Use in WinForms Panel
            loadingOverlay = new System.Windows.Forms.Panel
            {
                BackColor = winFormsColor,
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
            await Application.Current.Dispatcher.InvokeAsync(() =>
            {
                loadingOverlay.Visible = true;  // Show overlay on UI thread
            });
        }
        #endregion

        public async Task InitializeViewer()
        {
            if (viewer != null) return;

            var handle = HostPanel.Handle;
            var width = Math.Max(HostPanel.Width, 1);
            var height = Math.Max(HostPanel.Height, 1);

            viewer = ViewerManager.CreateViewer(handle, width, height, HostPanel);
        }
        public async Task Load_DXF(string filePath)
        {
            var dxfHelper = new DxfHelper(viewer, HostPanel, loadingOverlay);
            await dxfHelper.LoadDxfAsync(filePath);
        }
    }
}
```


---

## 8️⃣ Step 9: Build & Run

1. Set solution configuration to **x64**.
2. Build **OCCBridge** first, then **FwCAD**.
3. Run the application.
4. Load a DXF file using the **Read DXF** button.
5. Interact with the 3D model (rotate, pan, zoom) using the mouse.

---

### ✅ Key Takeaways

* Always initialize **loading overlay** before passing to helpers.
* Use **C++/CLI bridge** for complex native code integration.
* Use **WindowsFormsHost** to host OCC viewer inside WPF.
* Async loading keeps UI responsive.
* Modularize helpers: `MouseInteraction`, `ShapeDrawer`, `DxfHelper`.

---

# MouseHandler.h
```cpp
#pragma once
#include <vcclr.h>
#include <TopTools_HSequenceOfShape.hxx>
#include <NCollection_List.hxx>
#include <NCollection_TListIterator.hxx>
#include <BRepBuilderAPI_MakeWire.hxx>
#include <BRep_Tool.hxx>
#include <TopExp.hxx>
#include <TopoDS.hxx>
#include <TopoDS_Edge.hxx>
#include <TopoDS_Wire.hxx>
#include <AIS_Shape.hxx>

using namespace System;
namespace OCCBridge {
    public enum class MouseAction
    {
        None = 0,
        Rotate = 1,
        Pan = 2,
        Zoom = 3,
        Select = 4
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
            LeftButtonAction = MouseAction::Select;
            MiddleButtonAction = MouseAction::Pan;
            RightButtonAction = MouseAction::Rotate;
            WheelScrollAction = MouseAction::Zoom;
        }
    };
    public ref class MouseHandler
    {
    public:
        enum class MouseMode
        {
            Default,
            Move,
            Rotate,
            MateAlignment
        };
        static MouseMode GetCurrentMode();
        static void StartRotation(IntPtr viewPtr, int x, int y);
        static void Rotate(IntPtr viewPtr, int x, int y);
        static void Pan(IntPtr viewPtr, int dx, int dy);
        static void Zoom(IntPtr viewPtr, double factor);
        static void ZoomAt(IntPtr viewPtr, int x, int y, double factor);
        static void SetMouseControlSettings(IntPtr viewerHandlePtr, MouseControlSettings^ settings);
        static void OnMouseDown(IntPtr viewerHandlePtr, int x, int y, bool multipleselect);
        static void OnMouseMove(IntPtr viewerHandlePtr, int x, int y, int h);
        static void OnMouseUp(IntPtr viewerHandlePtr, int x, int y, int h, int w);
        static void ShowAxisTriad(IntPtr viewerHandlePtr);
        static void HideAxisTriad(IntPtr viewerHandlePtr);
        static void ResetViewToAxis(Handle(V3d_View) view, const std::string& axis);
        static bool CheckRayIntersectionWithAxis(const gp_Pnt& origin, const gp_Dir& direction, const std::string& axis);
        static void ResetView(IntPtr viewerHandlePtr, int x, int y);
        static void OnKeyDown(IntPtr viewerHandlePtr, char key);
        static void OnKeyUp(IntPtr viewerHandlePtr, char key);
        static void HandleMouseDownAction(Handle(AIS_InteractiveContext) context,Handle(V3d_View) view,int x, int y,bool multipleSelect);
        static void HandleRevolveMode(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view);
        static TopoDS_Wire PickWireAtCursor(const Handle(AIS_InteractiveContext)& context, const Handle(V3d_View)& view, int x, int y);
        static TopoDS_Edge PickEdgeAtCursor(const Handle(AIS_InteractiveContext)& context,const Handle(V3d_View)& view,int x, int y);
        static TopoDS_Shape PickShapeAtCursor(const Handle(AIS_InteractiveContext)& context,const Handle(V3d_View)& view,int x, int y);
    private:
        static bool AreEdgesSame(const TopoDS_Edge& e1, const TopoDS_Edge& e2)
        {
            gp_Pnt p1s = BRep_Tool::Pnt(TopExp::FirstVertex(e1));
            gp_Pnt p1e = BRep_Tool::Pnt(TopExp::LastVertex(e1));
            gp_Pnt p2s = BRep_Tool::Pnt(TopExp::FirstVertex(e2));
            gp_Pnt p2e = BRep_Tool::Pnt(TopExp::LastVertex(e2));
            return (p1s.Distance(p2s) < 1e-6 && p1e.Distance(p2e) < 1e-6) ||
                (p1s.Distance(p2e) < 1e-6 && p1e.Distance(p2s) < 1e-6);
        }
    };
}

```

# MouseHandler.cpp
```cpp
#include "pch.h"
#include "NativeViewerHandle.h"
#include "MouseHandler.h"
#include "MouseHelper.h"
#include "MouseCursor.h"
#include "ViewHelper.h"
#include "ShapeDrawer.h"
#include "ShapeExtruder.h"
#include "ShapeBooleanOperator.h"
#include "MateHelper.h"
#include <V3d_View.hxx>
#include <AIS_InteractiveContext.hxx>
#include <AIS_Shape.hxx>
#include <AIS_TextLabel.hxx>
#include <BRepBuilderAPI_MakeEdge.hxx>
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
#include <Quantity_Color.hxx>
#include <vector>
#include <TCollection_ExtendedString.hxx>
#include <TopoDS_Shape.hxx>
#include <string>
#include <TopoDS.hxx>
#include <BRep_Tool.hxx>
#include <iostream>
#include <Prs3d_TypeOfHighlight.hxx>
#include <Geom_TrimmedCurve.hxx>
#include <TopExp_Explorer.hxx>
#include <TopAbs_ShapeEnum.hxx>
#include <TopoDS_Vertex.hxx>
#include <cmath> 
#include "LineDrawer.h"
#include "CircleDrawer.h"
#include "Print.h"
#include <BRepAlgoAPI_Section.hxx>
#include <GeomAPI_ProjectPointOnCurve.hxx>
#include <BRepAdaptor_Curve.hxx>
#include <BRepBuilderAPI_MakeWire.hxx>
#include <TopExp.hxx>
#include <TopTools_HSequenceOfShape.hxx>
#include <NCollection_TListIterator.hxx>
#include <BRepBuilderAPI_Transform.hxx>
#include <GC_MakeArcOfCircle.hxx>
#include <AIS_InteractiveObject.hxx>
#include <SelectMgr_EntityOwner.hxx>
#include "ShapeRevolver.h"
#include "GeometryHelper.h"
#include "RevolveHelper.h"
#using <System.Windows.Forms.dll>
using namespace System;
using namespace System::Windows::Forms;
using namespace OCCBridge;
NativeViewerHandle* native;
std::vector<Handle(AIS_InteractiveObject)> lastHilightedObjects;
std::vector<TopoDS_Edge> SortEdgesByConnectivityRobust(const std::vector<TopoDS_Edge>& inputEdges,double tolerance)
{
    if (inputEdges.empty()) return {};

    for (size_t startIndex = 0; startIndex < inputEdges.size(); ++startIndex)
    {
        std::vector<TopoDS_Edge> remaining = inputEdges;
        std::vector<TopoDS_Edge> sorted;

        // Take starting edge
        TopoDS_Edge startEdge = remaining[startIndex];
        remaining.erase(remaining.begin() + startIndex);
        sorted.push_back(startEdge);

        for (size_t step = 0; step < inputEdges.size(); ++step)
        {
            gp_Pnt endP = BRep_Tool::Pnt(TopExp::LastVertex(sorted.back()));
            bool found = false;

            for (auto it = remaining.begin(); it != remaining.end(); ++it)
            {
                gp_Pnt startP = BRep_Tool::Pnt(TopExp::FirstVertex(*it));
                gp_Pnt endP2 = BRep_Tool::Pnt(TopExp::LastVertex(*it));

                if (endP.Distance(startP) < tolerance) {
                    sorted.push_back(*it);
                    remaining.erase(it);
                    found = true;
                    break;
                }
                else if (endP.Distance(endP2) < tolerance) {
                    TopoDS_Edge reversed = TopoDS::Edge((*it).Reversed());
                    sorted.push_back(reversed);
                    remaining.erase(it);
                    found = true;
                    break;
                }
            }

            if (!found) {
                break;
            }
        }

        if (remaining.empty()) {
            // Check closure
            gp_Pnt firstStart = BRep_Tool::Pnt(TopExp::FirstVertex(sorted.front()));
            gp_Pnt lastEnd = BRep_Tool::Pnt(TopExp::LastVertex(sorted.back()));
            if (firstStart.Distance(lastEnd) < tolerance) {
                std::cout << "✅ Connectivity sorted successfully starting at edge " << startIndex << std::endl;
                return sorted;
            }
        }
    }

    std::cout << "❌ Could not find a valid ordering of edges." << std::endl;
    return {};
}
struct Rectangle {
    int x, y, width, height;

    // Constructor
    Rectangle(int x, int y, int width, int height)
        : x(x), y(y), width(width), height(height) {
    }

    // Function to check if a point (x, y) is inside the rectangle
    bool Contains(int px, int py) const {
        return (px >= x && px <= (x + width) && py >= y && py <= (y + height));
    }
};
MouseHandler::MouseMode MouseHandler::GetCurrentMode()
{
    if (native->isMateAlignmentMode) return MouseMode::MateAlignment;
    if (native->isMoveMode) return MouseMode::Move;
    if (native->isRotateMode) return MouseMode::Rotate;
    return MouseMode::Default;
}
TopoDS_Face createForcedFace(const TopoDS_Wire& wire) {
    // Fallback method to create a face when wire is incomplete or invalid
    // You can force the face creation by making some assumptions about the wire, 
    // such as converting it into a surface or patch.

    // For simplicity, let's use a default method to create a face from a wire
    TopoDS_Face face;

    // Check if it's a valid wire, otherwise, assume you can create a simple face manually
    if (wire.IsNull()) {
        return face; // Return empty face if wire is not valid
    }

    // Otherwise, attempt to create a face from the wire (even if open)
    try {
        BRepBuilderAPI_MakeFace makeFace(wire);
        if (makeFace.IsDone()) {
            face = makeFace.Face();
        }
    }
    catch (...) {
        // Handle any exceptions or issues during face creation
        std::cout << "Exception occurred while forcing face creation." << std::endl;
    }

    return face;
}
void MouseHandler::StartRotation(IntPtr viewPtr, int x, int y) { 
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); 
    if (view.IsNull()) return;
    view->StartRotation(x, y); 
}
void MouseHandler::Rotate(IntPtr viewPtr, int x, int y) { 
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); 
    if (view.IsNull()) return;
    view->Rotation(x, y); 
    view->Redraw(); 
}
void MouseHandler::Pan(IntPtr viewPtr, int dx, int dy) { Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); view->Pan(dx, dy); view->Redraw(); }
void MouseHandler::Zoom(IntPtr viewPtr, double factor) 
{
    if (!native) return;

    ViewHelper::ClearCreateEntity(native);

    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); 
    view->SetZoom(factor); 
    view->Redraw(); 
}
void MouseHandler::ZoomAt(IntPtr viewPtr, int x, int y, double factor) { Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer()); view->Place(x, y, factor); view->Redraw(); }
void MouseHandler::SetMouseControlSettings(IntPtr viewerHandlePtr, MouseControlSettings^ settings)
{
    if (viewerHandlePtr == IntPtr::Zero || settings == nullptr) return;
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;
    native->leftButtonAction = static_cast<int>(settings->LeftButtonAction);
    native->middleButtonAction = static_cast<int>(settings->MiddleButtonAction);
    native->rightButtonAction = static_cast<int>(settings->RightButtonAction);
    native->wheelScrollAction = static_cast<int>(settings->WheelScrollAction);
}
bool MouseHandler::CheckRayIntersectionWithAxis(const gp_Pnt& origin, const gp_Dir& direction, const std::string& axis)
{
    // Depending on the axis, we check if the ray intersects that axis.
    // This is a simplified version: you could improve this by using actual ray-geometry intersection tests.

    // Example logic: check if the ray direction aligns with the axis.
    if (axis == "X")
    {
        // Check for intersection with X axis (red axis in TriedronDisplay)
        // You would check the direction of the ray to see if it intersects the X axis region
        return true;  // Dummy check: assuming the ray always intersects X for simplicity
    }
    else if (axis == "Y")
    {
        // Check for intersection with Y axis (green axis in TriedronDisplay)
        return true;  // Dummy check: assuming the ray always intersects Y for simplicity
    }
    else if (axis == "Z")
    {
        // Check for intersection with Z axis (blue axis in TriedronDisplay)
        return true;  // Dummy check: assuming the ray always intersects Z for simplicity
    }

    return false;
}
void MouseHandler::ResetViewToAxis(Handle(V3d_View) view, const std::string& axis)
{
    //if (axis == "X")
    //{
    //    // Reset the view to show the X axis (looking down the X axis)
    //    view->SetProj(V3d_Xpos);  // Change this to whatever projection corresponds to the X axis
    //}
    //else if (axis == "Y")
    //{
    //    // Reset the view to show the Y axis (looking down the Y axis)
    //    view->SetProj(V3d_Ypos);  // Change this to whatever projection corresponds to the Y axis
    //}
    //else if (axis == "Z")
    //{
    //    // Reset the view to show the Z axis (looking down the Z axis)
    //    view->SetProj(V3d_Zpos);  // Change this to whatever projection corresponds to the Z axis
    //}

    view->SetProj(V3d_Zpos);

    // Redraw the view
    view->Redraw();
}
void MouseHandler::ResetView(IntPtr viewerHandlePtr, int x, int y)
{
    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;
    Handle(V3d_View) view = native->view;

    // Redraw the view after the interaction
    native->view->SetProj(V3d_Zpos);
    native->context->UpdateCurrentViewer();
    native->view->FitAll();
    native->view->Redraw();
}
void MouseHandler::OnMouseDown(IntPtr viewerHandlePtr, int x, int y, bool multipleselect)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || !native->view) {
        std::cout << "Invalid NativeViewerHandle or view!" << std::endl;
        return;
    }

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    if (context.IsNull() || view.IsNull()) {
        std::cout << "AIS_InteractiveContext or V3d_View is null!" << std::endl;
        return;
    }

    if (native->isRevolveMode)
    {
        if (!native->isRevolveAxisSet)
        {
            if (RevolveHelper::TrySelectRevolveAxis(native, context))
                return;
            else
                return; // Failed to set axis — abort action
        }
    }
    HandleMouseDownAction(context, view, x, y, multipleselect);
}
void MouseHandler::OnMouseMove(IntPtr viewerHandlePtr, int x, int y, int h)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->view.IsNull() || native->context.IsNull())
        return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    if (native->isDragging)
    {
        native->dragEndX = x;
        native->dragEndY = y;

        if (native->isLineMode)
        {
            MouseHelper::DrawLineOverlay(native, h);
        }
        else if (native->isCircleMode)
        {
            MouseHelper::DrawCircleOverlay(native, h);
        }
        else if (native->isRectangleMode)
        {
            MouseHelper::DrawRectangleOverlay(native, h);
        }
        else if (native->isTrimMode)
        {
            // TODO: Implement trim mode if needed
        }
        else if (native->isBooleanUnionMode || native->isBooleanCutMode || native->isBooleanIntersectMode)
        {
            MouseHelper::HighlightHoveredShape(native, x, y, context, view);
        }
        else
        {
            MouseHelper::DrawSelectionRectangle(native);
            view->Redraw();
        }
    }
    else if (native->isMoveMode)
    {
        MouseHelper::HandleMove(native, x, y, context, view);
    }
    else if (native->isRotateMode && native->isRotating)
    {
        MouseHelper::HandleRotate(native, x, y, context, view);
    }
    else if (native->isExtrudingActive)
    {
        MouseHelper::HandleExtrude(native, context, view, y);
    }
    else
    {
        MouseHelper::UpdateHoverDetection(native, x, y, context, view);
    }
}
void MouseHandler::OnMouseUp(IntPtr viewerHandlePtr, int x, int y, int h, int w)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    native->dragEndX = x;
    native->dragEndY = y;

    if (native->isLineMode) {
        MouseHelper::HandleLineMode(native,context, view, viewerHandlePtr, h, w, x, y);
        view->Redraw();
        return;
    }
    else if (native->isCircleMode) {
        MouseHelper::HandleCircleMode(native, context, view, viewerHandlePtr, h, w);
        view->Redraw();
        return;
    }
    else if (native->isRectangleMode) {
        MouseHelper::HandleRectangleMode(native, context, view, viewerHandlePtr, h, w);
        view->Redraw();
        return;
    }
    else if (native->isTrimMode) {
        MouseHelper::HandleTrimMode(native, context);
        view->Redraw();
        return;
    }
    else if (native->isRadiusMode) {
        MouseHelper::HandleRadiusMode(native, context);
    }
    else if (native->isExtrudingActive) {
        MouseHelper::HandleExtrudingMode(native, context, view);
    }
    else if (native->isBooleanUnionMode || native->isBooleanCutMode || native->isBooleanIntersectMode) {
        MouseHelper::HandleBooleanMode(native, context, view, x, y);
        view->Redraw();
        return;
    }
    else if (native->isMoveMode && native->isMoving) {
        native->isMoving = false;
        native->movingObject.Nullify();
    }
    else if (native->isRotateMode && native->isRotating) {
        native->isRotating = false;
        native->rotatingObject.Nullify();
    }
    else if (native->isDragging && native->dragEndX != 0) {
       Boolean handle = GeometryHelper::PerformRectangleSelection(native, context, view, h, w, y);
    }
    else {
        MouseHelper::HandleObjectDetection(context, view, x, y);
    }

    MouseHelper::ResetDragState(native);
    MouseHelper::ClearRubberBand(native);

    view->Redraw();
}
void MouseHandler::OnKeyDown(IntPtr viewerHandlePtr, char key)
{
}
void MouseHandler::OnKeyUp(IntPtr viewerHandlePtr, char key)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;

    // Assuming context is passed or available globally in the class
    Handle(AIS_InteractiveContext) context = native->context;
    ViewHelper::ClearCreateEntity(native);
    if (key == 'L' || key == 'l') {
        native->isLineMode = true;
    }
    else if (key == 'B' || key == 'b') {
        native->isBooleanMode = true;
    }
    else if (key == 'C' || key == 'c') {
        native->isCircleMode = true;
    }
    else if (key == 'D' || key == 'd') {
        native->isBooleanCutMode = true;
    }
    else if (key == 'E' || key == 'e') {
        if (native->persistedLines.size() >= 2) {

            Handle(TopTools_HSequenceOfShape) edgesSeq = new TopTools_HSequenceOfShape();

            for (auto& aisLine : native->persistedLines) {
                TopoDS_Shape shape = aisLine->Shape();
                if (!shape.IsNull() && shape.ShapeType() == TopAbs_EDGE) {
                    edgesSeq->Append(shape);
                }
            }

            if (edgesSeq->Length() < 3) {
                std::cout << "Not enough valid edges to create wire." << std::endl;
                return;
            }

            // Convert sequence to list
            NCollection_List<TopoDS_Shape> edgesList;
            for (int i = 1; i <= edgesSeq->Length(); ++i) {
                edgesList.Append(edgesSeq->Value(i));
            }

            // === DEBUG OUTPUT for selected edges ===
            std::cout << "======== Selected Lines Debug ========" << std::endl;
            for (NCollection_List<TopoDS_Shape>::Iterator it(edgesList); it.More(); it.Next()) {
                TopoDS_Edge edge = TopoDS::Edge(it.Value());
                gp_Pnt p1 = BRep_Tool::Pnt(TopExp::FirstVertex(edge));
                gp_Pnt p2 = BRep_Tool::Pnt(TopExp::LastVertex(edge));
                std::cout << "Edge start: (" << p1.X() << ", " << p1.Y() << ", " << p1.Z() << ")"
                    << "  end: (" << p2.X() << ", " << p2.Y() << ", " << p2.Z() << ")" << std::endl;
            }
            std::cout << "=====================================" << std::endl;
            // === END DEBUG OUTPUT ===

            // Remove duplicates by building a new list skipping duplicates
            NCollection_List<TopoDS_Shape> uniqueEdges;
            for (NCollection_List<TopoDS_Shape>::Iterator it(edgesList); it.More(); it.Next()) {
                TopoDS_Edge currentEdge = TopoDS::Edge(it.Value());
                bool foundDuplicate = false;
                for (NCollection_List<TopoDS_Shape>::Iterator uniqueIt(uniqueEdges); uniqueIt.More(); uniqueIt.Next()) {
                    TopoDS_Edge uniqueEdge = TopoDS::Edge(uniqueIt.Value());
                    if (AreEdgesSame(currentEdge, uniqueEdge)) {
                        foundDuplicate = true;
                        break;
                    }
                }
                if (!foundDuplicate) {
                    uniqueEdges.Append(currentEdge);
                }
            }

            if (uniqueEdges.Size() < 3) {
                std::cout << "Not enough unique edges to create wire." << std::endl;
                return;
            }

            // Convert uniqueEdges list to vector for sorting
            std::vector<TopoDS_Edge> edgeVec;
            for (NCollection_List<TopoDS_Shape>::Iterator it(uniqueEdges); it.More(); it.Next()) {
                edgeVec.push_back(TopoDS::Edge(it.Value()));
            }

            // Sort them by connectivity
            auto sortedEdges = SortEdgesByConnectivityRobust(edgeVec, 5.0);

            std::cout << "Sorted edges count: " << sortedEdges.size() << std::endl;

            // Build wire
            BRepBuilderAPI_MakeWire wireMaker;
            for (auto& e : sortedEdges) {
                wireMaker.Add(e);
            }


            if (!wireMaker.IsDone()) {
                std::cout << "Failed to create wire from lines!" << std::endl;
                return;
            }

            TopoDS_Wire wire = wireMaker.Wire();

            if (!ShapeDrawer::IsClosedWire(wire)) {
                std::cout << "The wire is not closed, cannot extrude!" << std::endl;
                return;
            }

            native->persistedLines.clear();

            Handle(AIS_Shape) aisWire = new AIS_Shape(wire);
            native->context->Display(aisWire, Standard_True);
            native->persistedLines.push_back(aisWire);

            std::cout << "Successfully created closed wire from selected lines!" << std::endl;
        }
    }
    else if (key == 'F' || key == 'f') {
        native->isRadiusMode = true;
    }
    else if (key == 'I' || key == 'i') {
        native->isBooleanIntersectMode = true;
    }
    else if (key == 'W' || key == 'w') {
        native->isRevolveMode = true;
    }
    else if (key == 'M' || key == 'm') {
        native->isMoveMode = true;
    }
    else if (key == 'P' || key == 'p') {
        native->isMateAlignmentMode = true;
    }
    else if (key == 'R' || key == 'r') {
        native->isRotateMode = true;
    }
    else if (key == 'S' || key == 's') {
        native->isExtrudeMode = true;
    }
    else if (key == 'T' || key == 't') {
        native->isTrimMode = true;
    }
    else if (key == 'U' || key == 'u') {
        native->isBooleanUnionMode = true;
    }
    else if (key == 'Q' || key == 'q') {
        native->isRectangleMode = true;
    }
    else if (key == 27) 
    {
        ViewHelper::ClearCreateEntity(native);
    }
}
void MouseHandler::HandleMouseDownAction(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y, bool multipleselect)
{
    switch (MouseHandler::GetCurrentMode())
    {
    case MouseMode::MateAlignment:
        MouseHelper::HandleMateModeMouseDown(native,context, view, x, y);
        break;
    case MouseMode::Move:
        MouseHelper::HandleMoveModeMouseDown(native,context, view, x, y);
        break;
    case MouseMode::Rotate:
        MouseHelper::HandleRotateModeMouseDown(native,context, view, x, y);
        break;
    case MouseMode::Default:
    default:
        MouseHelper::HandleDefaultMouseDown(native,context, view, x, y, multipleselect, lastHilightedObjects);
        break;
    }
}
void MouseHandler::ShowAxisTriad(IntPtr viewerHandlePtr)
{
    if (viewerHandlePtr == IntPtr::Zero) return;
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;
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
    if (!native) return;
    if (!native || native->context.IsNull() || native->view.IsNull()) return;

    if (!native->axisX.IsNull()) native->context->Erase(native->axisX, Standard_False);
    if (!native->axisY.IsNull()) native->context->Erase(native->axisY, Standard_False);
    if (!native->axisZ.IsNull()) native->context->Erase(native->axisZ, Standard_True);

    native->context->UpdateCurrentViewer(); native->view->Redraw();
}
void MouseHandler::HandleRevolveMode(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view)
{
    native->isRevolveMode = false;

    if (!native->revolvePreviewShape.IsNull())
        context->Remove(native->revolvePreviewShape, Standard_False);

    double angleDeg = native->currentRevolveAngle;  // User-defined revolve angle
    ShapeRevolver revolver(native);
    revolver.RevolveWireAndDisplayFinal(context, angleDeg);

    view->Redraw();
}
TopoDS_Shape MouseHandler::PickShapeAtCursor(const Handle(AIS_InteractiveContext)& context,const Handle(V3d_View)& view,int x, int y)
{
    if (context.IsNull())
        return TopoDS_Shape();

    // Step 1: Check if user has already selected shapes in the context
    if (context->HasSelectedShape())
    {
        // Return the first selected shape
        return context->SelectedShape();
    }

    // Step 2: Nothing is selected
    return TopoDS_Shape();
}
TopoDS_Edge MouseHandler::PickEdgeAtCursor(const Handle(AIS_InteractiveContext)& context,const Handle(V3d_View)& view,int x, int y)
{
    TopoDS_Shape shape = PickShapeAtCursor(context, view, x, y);
    if (shape.IsNull()) return TopoDS_Edge();

    for (TopExp_Explorer exp(shape, TopAbs_EDGE); exp.More(); exp.Next())
    {
        TopoDS_Edge edge = TopoDS::Edge(exp.Current());
        if (!edge.IsNull()) return edge;
    }

    return TopoDS_Edge();
}
TopoDS_Wire MouseHandler::PickWireAtCursor(const Handle(AIS_InteractiveContext)& context,const Handle(V3d_View)& view,int x, int y)
{
    TopoDS_Shape shape = PickShapeAtCursor(context, view, x, y);
    if (shape.IsNull()) return TopoDS_Wire();

    if (shape.ShapeType() == TopAbs_WIRE) return TopoDS::Wire(shape);

    if (shape.ShapeType() == TopAbs_FACE)
    {
        TopoDS_Face face = TopoDS::Face(shape);
        TopExp_Explorer exp(face, TopAbs_WIRE);
        if (exp.More()) return TopoDS::Wire(exp.Current());
    }

    BRepBuilderAPI_MakeWire mkWire;
    for (TopExp_Explorer exp(shape, TopAbs_EDGE); exp.More(); exp.Next())
        mkWire.Add(TopoDS::Edge(exp.Current()));

    if (mkWire.IsDone()) return mkWire.Wire();

    return TopoDS_Wire();
}

```

# MouseHelper.h
```cpp
#pragma once
#include <AIS_InteractiveObject.hxx>
#include <AIS_InteractiveContext.hxx>
#include <V3d_View.hxx>
#include "NativeViewerHandle.h"
#include <SelectMgr_EntityOwner.hxx>
#include <BRep_Tool.hxx>
#include <TopoDS_Face.hxx>
#include <TopoDS_Shape.hxx>
#include <gp_Pnt.hxx>
#include <vector>
#include <iostream>
#include <AIS_Shape.hxx>
#include <TopoDS_Edge.hxx>
#include <gcroot.h>
using namespace System;
namespace OCCBridge {
    struct NativeViewerHandle;
}
class ShapeExtruder;
class ShapeBooleanOperator;
class MateHelper;

// 🧠 Helper class for reusable mouse-related operations
class MouseHelper
{
public:
    static Handle(AIS_Shape) DrawLine(OCCBridge::NativeViewerHandle* native, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w);
    static Handle(AIS_Shape) DrawCircle(OCCBridge::NativeViewerHandle* native, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w);
    static Handle(AIS_Shape) DrawRectangle(OCCBridge::NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w);
    static void ResetDragState(OCCBridge::NativeViewerHandle* native);
    static void ClearRubberBand(OCCBridge::NativeViewerHandle* native);
    static void HandleMoveModeMouseDown(OCCBridge::NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y);
    static void HandleRotateModeMouseDown(OCCBridge::NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y);
    static void HandleDefaultMouseDown(OCCBridge::NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y, bool multipleselect, std::vector<Handle(AIS_InteractiveObject)>& lastHilightedObjects);
    static void HandleMateModeMouseDown(OCCBridge::NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y);
    static void HandleLineMode(OCCBridge::NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w, int x, int y);
    static void HandleCircleMode(OCCBridge::NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w);
    static void HandleRectangleMode(OCCBridge::NativeViewerHandle* native,Handle(AIS_InteractiveContext) context,Handle(V3d_View) view,IntPtr viewerHandlePtr,int h,int w);
    static void HandleTrimMode(OCCBridge::NativeViewerHandle* native, Handle(AIS_InteractiveContext) context);
    static void HandleRadiusMode(OCCBridge::NativeViewerHandle* native, Handle(AIS_InteractiveContext) context);
    static void HandleExtrudingMode(OCCBridge::NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view);
    static void HandleBooleanMode(OCCBridge::NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y);
    static void HandleObjectDetection(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y);
    static void DrawLineOverlay(OCCBridge::NativeViewerHandle* native, int height);
    static void DrawCircleOverlay(OCCBridge::NativeViewerHandle* native, int height);
    static void DrawRectangleOverlay(OCCBridge::NativeViewerHandle* native, int height);
    static void DrawSelectionRectangle(OCCBridge::NativeViewerHandle* native);
    static void HighlightHoveredShape(OCCBridge::NativeViewerHandle* native, int x, int y, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view);
    static void HandleMove(OCCBridge::NativeViewerHandle* native, int x, int y, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view);
    static void HandleRotate(OCCBridge::NativeViewerHandle* native, int x, int y, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view);
    static void HandleExtrude(OCCBridge::NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int y);
    static void UpdateHoverDetection(OCCBridge::NativeViewerHandle* native, int x, int y, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view);
};

```

# MouseHelper.cpp
```cpp
#include "pch.h"
#include "MouseHelper.h"
#include "LineDrawer.h"
#include "CircleDrawer.h"
#include "ViewHelper.h"
#include "ShapeDrawer.h"
#include "ShapeExtruder.h"
#include "ShapeBooleanOperator.h"
#include "MateHelper.h"
#include "NativeViewerHandle.h"
#include <TopoDS.hxx>
#include "MouseCursor.h"
#include "Print.h"
#include <BRepBuilderAPI_Transform.hxx>
#include <BRepBndLib.hxx>
#include <BRepAdaptor_Curve.hxx>
#include <BRepBuilderAPI_MakeEdge.hxx>
#include <BRepBuilderAPI_MakeWire.hxx>
#include "RectangleDrawer.h"
using namespace OCCBridge;
Handle(AIS_Shape) MouseHelper::DrawLine(NativeViewerHandle* native, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w)
{
    return LineDrawer::DrawLine(view, viewerHandlePtr, native->dragStartX, native->dragStartY, native->dragEndX, native->dragEndY, h, w);
}
Handle(AIS_Shape) MouseHelper::DrawCircle(NativeViewerHandle* native, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w)
{
    return new AIS_Shape(CircleDrawer::DrawCircle(view, viewerHandlePtr, native->dragStartX, native->dragStartY, native->dragEndX, native->dragEndY, h, w));
}
Handle(AIS_Shape) MouseHelper::DrawRectangle(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context,Handle(V3d_View) view,IntPtr viewerHandlePtr,int h,int w)
{
   return RectangleDrawer::DrawRectangle(context, native, view);
}
void MouseHelper::ResetDragState(NativeViewerHandle* native)
{
    if (!native) return; // 🛡️ Safety check

    native->isDragging = false;
    native->dragEndX = 0;
}
void MouseHelper::ClearRubberBand(NativeViewerHandle* native)
{
    if (!native) return; // 🛡️ Safety check

    if (!native->rubberBandOverlay.IsNull()) {
        native->rubberBandOverlay->Erase();
        native->rubberBandOverlay.Nullify();
        native->rubberBandGroup.Nullify();
    }
}
void MouseHelper::HandleMoveModeMouseDown(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y)
{
    context->MoveTo(x, y, view, Standard_True);
    if (!context->HasDetected()) return;

    native->movingObject = context->DetectedInteractive();
    if (native->movingObject.IsNull()) return;

    Standard_Real X, Y, Z;
    view->Convert(x, y, X, Y, Z);
    native->lastMousePoint = gp_Pnt(X, Y, Z);
    native->isMoving = true;
}
void MouseHelper::HandleRotateModeMouseDown(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y)
{
    context->MoveTo(x, y, view, Standard_True);
    if (!context->HasDetected()) return;

    native->rotatingObject = context->DetectedInteractive();
    if (native->rotatingObject.IsNull()) return;

    native->lastMouseX = x;
    native->lastMouseY = y;
    native->isRotating = true;
}
void MouseHelper::HandleDefaultMouseDown(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y, bool multipleselect, std::vector<Handle(AIS_InteractiveObject)>& lastHilightedObjects)
{
    context->Activate(TopAbs_SHAPE);
    context->MoveTo(x, y, view, Standard_True);

    if (native->isCircleMode || native->dragStartX == 0) {
        native->dragStartX = x;
        native->dragStartY = y;
    }

    if (context->HasDetected()) {
        Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
        if (detectedIO.IsNull()) {
            std::cout << "No interactive object detected!" << std::endl;
            return;
        }

        Quantity_Color mySelectColor(Quantity_NOC_GREEN);
        context->HighlightStyle(Prs3d_TypeOfHighlight_Selected)->SetColor(mySelectColor);

        auto it = std::find(lastHilightedObjects.begin(), lastHilightedObjects.end(), detectedIO);

        if (it != lastHilightedObjects.end()) {
            context->Unhilight(detectedIO, Standard_False);
            lastHilightedObjects.erase(it);
        }
        else {
            context->AddOrRemoveSelected(detectedIO, Standard_False);
            lastHilightedObjects.push_back(detectedIO);
        }
    }
    else {
        if (multipleselect) {
            native->isDragging = true;
            native->dragStartX = x;
            native->dragStartY = y;
        }
    }
}
void MouseHelper::HandleMateModeMouseDown(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y)
{
    context->Deactivate();
    context->Activate(TopAbs_FACE);

    context->MoveTo(x, y, view, Standard_True);
    if (!context->HasDetected())
    {
        std::cout << "⚠️ No object detected under cursor!" << std::endl;
        return;
    }

    Handle(AIS_Shape) detected = Handle(AIS_Shape)::DownCast(context->DetectedInteractive());
    if (detected.IsNull())
    {
        std::cout << "⚠️ No valid shape detected!" << std::endl;
        return;
    }

    TopoDS_Shape subShape = context->DetectedShape();
    if (subShape.IsNull())
    {
        Handle(SelectMgr_EntityOwner) owner = context->DetectedOwner();
        if (!owner.IsNull() && owner->HasSelectable())
        {
            subShape = Handle(AIS_Shape)::DownCast(owner->Selectable())->Shape();
        }
    }

    if (subShape.IsNull() || subShape.ShapeType() != TopAbs_FACE)
    {
        std::cout << "⚠️ No face detected (maybe edge or vertex selected)!" << std::endl;
        return;
    }

    TopoDS_Face clickedFace = TopoDS::Face(subShape);

    if (!native->hasFirstMateSelected)
    {
        native->firstMateShape = detected;
        native->firstMateFace = new TopoDS_Face(clickedFace);
        native->hasFirstMateSelected = true;
    }
    else
    {
        if (native->firstMateShape.IsNull() || native->firstMateFace == nullptr)
        {
            std::cout << "❌ Invalid first selection!" << std::endl;
            native->hasFirstMateSelected = false;
            return;
        }

        TopoDS_Face face1 = *(native->firstMateFace);
        TopoDS_Face face2 = clickedFace;

        MateHelper::HandleFaceAlignment(context, view, native->firstMateShape, face1, detected, face2);

        delete native->firstMateFace;
        native->firstMateFace = nullptr;
        native->hasFirstMateSelected = false;
    }

    view->Redraw();
}
void MouseHelper::HandleLineMode(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w, int x, int y)
{
    Handle(AIS_Shape) aisLine = DrawLine(native,view, viewerHandlePtr, h, w);
    context->Display(aisLine, Standard_True);
    native->persistedLines.push_back(aisLine);
    native->dragStartX = x;
    native->dragStartY = y;
}
void MouseHelper::HandleCircleMode(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w)
{
    Handle(AIS_Shape) aisCircle = DrawCircle(native,view, viewerHandlePtr, h, w);
    context->Display(aisCircle, Standard_True);
    native->persistedCircles.push_back(aisCircle);
    ViewHelper::ClearCreateEntity(native);
}
void MouseHelper::HandleRectangleMode(NativeViewerHandle* native,Handle(AIS_InteractiveContext) context,Handle(V3d_View) view,IntPtr viewerHandlePtr,int h,int w)
{
    Handle(AIS_Shape) aisRect = DrawRectangle(native, context, view, viewerHandlePtr, h, w);
    if (aisRect.IsNull())
        return;

    context->Display(aisRect, Standard_True);
    native->persistedRectangles.push_back(aisRect);

    ViewHelper::ClearCreateEntity(native);
}

void MouseHelper::HandleTrimMode(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context)
{
}
void MouseHelper::HandleRadiusMode(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context)
{
}
void MouseHelper::HandleExtrudingMode(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view)
{
    native->isExtrudingActive = false;
    if (!native->extrudePreviewShape.IsNull())
        context->Remove(native->extrudePreviewShape, Standard_False);

    double finalHeight = native->currentExtrudeHeight;
    ShapeExtruder extruder(native);
    extruder.ExtrudeWireAndDisplayFinal(context, finalHeight);

    view->Redraw();
}
void MouseHelper::HandleBooleanMode(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y)
{
    native->isDragging = false;
    context->Activate(TopAbs_SHAPE);
    context->MoveTo(x, y, view, Standard_True);

    if (!context->HasDetected()) return;

    Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
    if (detectedIO.IsNull()) return;

    auto it = std::find(native->selectedShapes.begin(), native->selectedShapes.end(), detectedIO);
    if (it != native->selectedShapes.end()) {
        context->AddOrRemoveSelected(detectedIO, Standard_True);
        native->selectedShapes.erase(it);
    }
    else {
        context->AddOrRemoveSelected(detectedIO, Standard_True);
        native->selectedShapes.push_back(detectedIO);
    }

    view->Redraw();

    if (native->selectedShapes.size() != 2) return;

    Handle(AIS_Shape) aisShape1 = Handle(AIS_Shape)::DownCast(native->selectedShapes[0]);
    Handle(AIS_Shape) aisShape2 = Handle(AIS_Shape)::DownCast(native->selectedShapes[1]);
    if (aisShape1.IsNull() || aisShape2.IsNull()) return;

    TopoDS_Shape shape1 = aisShape1->Shape();
    TopoDS_Shape shape2 = aisShape2->Shape();
    if (shape1.IsNull() || shape2.IsNull()) return;

    bool success;
    TopoDS_Shape resultShape = ShapeBooleanOperator::PerformBooleanOperation(shape1, shape2, native, context, view, success);

    if (native->isBooleanCutMode)
        ShapeBooleanOperator::FinalizeBooleanResult(native, context, view, resultShape,
            "Boolean Cut operation succeeded.",
            "Boolean Cut operation failed.", success);
    else if (native->isBooleanUnionMode)
        ShapeBooleanOperator::FinalizeBooleanResult(native, context, view, resultShape,
            "Boolean Union operation succeeded.",
            "Boolean Union operation failed.", success);
    else if (native->isBooleanIntersectMode)
        ShapeBooleanOperator::FinalizeBooleanResult(native, context, view, resultShape,
            "Boolean Intersect operation succeeded.",
            "Boolean Intersect operation failed.", success);
}

void MouseHelper::HandleObjectDetection(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y)
{
    if (context->HasDetected())
    {
        Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
        if (!detectedIO.IsNull()) {
            Handle(AIS_TextLabel) textLabel = Handle(AIS_TextLabel)::DownCast(detectedIO);
            if (!textLabel.IsNull()) {
                TCollection_ExtendedString text = textLabel->Text();
                std::wcout << L"Text Selected: " << text.ToExtString() << std::endl;
                return;
            }

            Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(detectedIO);
            if (!aisShape.IsNull()) {
                Print::ShapeDetails(aisShape);
            }
            else {
                std::cout << "Detected object is not AIS_Shape or AIS_TextLabel." << std::endl;
            }
        }
    }
    else {
        //std::cout << "No object detected at the cursor." << std::endl;
        //std::cout << "Mouse coordinates: (" << x << ", " << y << ")" << std::endl;
    }
}
void MouseHelper::DrawLineOverlay(NativeViewerHandle* native, int height)
{
    if (native->lineOverlay.IsNull())
        native->lineOverlay = new AIS_OverlayLine();

    int startYFlipped = height - native->dragStartY;
    int endYFlipped = height - native->dragEndY;

    native->lineOverlay->SetEndpoints(
        native->dragStartX,
        startYFlipped,
        native->dragEndX,
        endYFlipped);

    native->context->Display(native->lineOverlay, Standard_True);
}
void MouseHelper::DrawCircleOverlay(NativeViewerHandle* native, int height)
{
    if (native->circleOverlay.IsNull())
        native->circleOverlay = new AIS_OverlayCircle();

    double dx = native->dragEndX - native->dragStartX;
    double dy = native->dragEndY - native->dragStartY;
    double radius = std::sqrt(dx * dx + dy * dy);

    int centerYFlipped = height - native->dragStartY;

    native->circleOverlay->SetCircle(
        gp_Pnt(native->dragStartX, centerYFlipped, 0.0),
        radius);

    native->context->Display(native->circleOverlay, Standard_True);
}
void MouseHelper::DrawRectangleOverlay(NativeViewerHandle* native, int height)
{
    if (native->rectangleOverlay.IsNull())
        native->rectangleOverlay = new AIS_OverlayRectangle();

    int startYFlipped = height - native->dragStartY;
    int endYFlipped = height - native->dragEndY;

    gp_Pnt p1(native->dragStartX, startYFlipped, 0.0);
    gp_Pnt p2(native->dragEndX, endYFlipped, 0.0);

    native->rectangleOverlay->SetRectangle(p1, p2);
    native->context->Display(native->rectangleOverlay, Standard_True);
}

void MouseHelper::DrawSelectionRectangle(NativeViewerHandle* native)
{
    int xMin = std::min(native->dragStartX, native->dragEndX);
    int yMin = std::min(native->dragStartY, native->dragEndY);
    int xMax = std::max(native->dragStartX, native->dragEndX);
    int yMax = std::max(native->dragStartY, native->dragEndY);

    Quantity_Color red(1.0, 0.0, 0.0, Quantity_TOC_RGB);
    MouseCursor::DrawRubberBandRectangle(native, xMin, yMin, xMax, yMax);
}
void MouseHelper::HighlightHoveredShape(NativeViewerHandle* native, int x, int y, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view)
{
    context->Deactivate();
    context->Activate(TopAbs_SHAPE);
    context->MoveTo(x, y, view, Standard_True);

    if (context->HasDetected())
    {
        Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
        if (!detectedIO.IsNull())
        {
            Quantity_Color hoverColor(Quantity_NOC_YELLOW);
            context->HighlightStyle(Prs3d_TypeOfHighlight_Dynamic)->SetColor(hoverColor);
            MouseCursor::SetCustomCursor(native, OCCBridge::CursorType::Crosshair);
        }
    }
    else
    {
        context->Deactivate();
        context->Activate(TopAbs_SHAPE);
        MouseCursor::SetCustomCursor(native, OCCBridge::CursorType::Default);
    }
}
void MouseHelper::HandleMove(NativeViewerHandle* native, int x, int y, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view)
{
    Standard_Real X, Y, Z;
    view->Convert(x, y, X, Y, Z);
    gp_Pnt currentPoint(X, Y, Z);

    gp_Vec moveVec(native->lastMousePoint, currentPoint);
    if (moveVec.Magnitude() < 1e-6)
        return;

    Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(native->movingObject);
    if (aisShape.IsNull())
        return;

    TopoDS_Shape originalShape = aisShape->Shape();

    gp_Trsf trsf;
    trsf.SetTranslation(moveVec);

    TopoDS_Shape movedShape = BRepBuilderAPI_Transform(originalShape, trsf).Shape();

    aisShape->Set(movedShape);

    context->MoveTo(x, y, view, Standard_True);
    context->Redisplay(aisShape, Standard_False);
    view->Redraw();

    native->lastMousePoint = currentPoint;
}
void MouseHelper::HandleRotate(NativeViewerHandle* native, int x, int y, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view)
{
    int deltaX = x - native->lastMouseX;
    int deltaY = y - native->lastMouseY;
    double sensitivity = 0.5; // degrees per pixel

    double angleX = deltaY * sensitivity * (M_PI / 180.0);  // rotate around X-axis
    double angleZ = deltaX * sensitivity * (M_PI / 180.0);  // rotate around Z-axis

    Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(native->rotatingObject);
    if (aisShape.IsNull())
        return;

    TopoDS_Shape originalShape = aisShape->Shape();

    // Compute bounding box center for rotation pivot
    Bnd_Box bbox;
    BRepBndLib::Add(originalShape, bbox);
    Standard_Real xmin, ymin, zmin, xmax, ymax, zmax;
    bbox.Get(xmin, ymin, zmin, xmax, ymax, zmax);
    gp_Pnt center((xmin + xmax) / 2.0, (ymin + ymax) / 2.0, (zmin + zmax) / 2.0);

    gp_Ax1 axisX(center, gp::DX());
    gp_Ax1 axisZ(center, gp::DZ());

    gp_Trsf trsfX, trsfZ;
    trsfX.SetRotation(axisX, angleX);
    trsfZ.SetRotation(axisZ, angleZ);

    gp_Trsf combinedTrsf = trsfX.Multiplied(trsfZ);

    //TopoDS_Shape rotatedShape = BRepBuilderAPI_Transform(originalShape, combinedTrsf).Shape();
    //aisShape->Set(rotatedShape);
    // ✅ Combine with existing local transformation
    gp_Trsf currentTrsf = aisShape->LocalTransformation();
    gp_Trsf newTrsf = currentTrsf.Multiplied(combinedTrsf);

    // Apply new transformation to AIS_Shape (keeps geometry intact)
    aisShape->SetLocalTransformation(newTrsf);



    context->MoveTo(x, y, view, Standard_True);
    context->Redisplay(aisShape, Standard_False);
    view->Redraw();

    native->lastMouseX = x;
    native->lastMouseY = y;
}
void MouseHelper::HandleExtrude(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int y)
{
    int dy = y - native->lastMouseY;
    native->currentExtrudeHeight = -dy * 1.0;  // scale factor

    if (native->currentExtrudeHeight == 0)
    {
        view->Redraw();
        return;
    }

    if (!native->extrudePreviewShape.IsNull())
        context->Remove(native->extrudePreviewShape, Standard_False);

    ShapeExtruder extruder(native);
    extruder.ExtrudeWireAndDisplayPreview(context);

    view->Redraw();
}
void MouseHelper::UpdateHoverDetection(NativeViewerHandle* native, int x, int y, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view)
{
    context->Deactivate();
    context->Activate(TopAbs_SHAPE);
    context->MoveTo(x, y, view, Standard_True);

    if (context->HasDetected())
    {
        Quantity_Color hoverColor(Quantity_NOC_RED);
        context->HighlightStyle(Prs3d_TypeOfHighlight_Dynamic)->SetColor(hoverColor);

        MouseCursor::SetCustomCursor(native, OCCBridge::CursorType::Crosshair);

        if (!native->isLineMode) return;

        Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
        if (detectedIO.IsNull()) return;

        TopoDS_Shape shape = context->DetectedShape();
        if (shape.IsNull() || shape.ShapeType() != TopAbs_EDGE) return;

        TopoDS_Edge edge = TopoDS::Edge(shape);
        BRepAdaptor_Curve curveAdaptor(edge);
        if (curveAdaptor.GetType() != GeomAbs_Line) return;

        gp_Lin line = curveAdaptor.Line();

        Standard_Real u1 = curveAdaptor.FirstParameter();
        Standard_Real u2 = curveAdaptor.LastParameter();

        gp_Pnt p1 = curveAdaptor.Value(u1);
        gp_Pnt p2 = curveAdaptor.Value(u2);

        gp_Pnt lineCenter(
            (p1.X() + p2.X()) / 2.0,
            (p1.Y() + p2.Y()) / 2.0,
            (p1.Z() + p2.Z()) / 2.0
        );

        ViewHelper::DrawCenterMarker(native, lineCenter.X(), lineCenter.Y(), lineCenter.Z());
    }
    else
    {
        MouseCursor::SetCustomCursor(native, OCCBridge::CursorType::Default);
        ViewHelper::ClearCenterMarker(native);
    }
}

```

# MateHelper.h
```cpp
#pragma once
#include <AIS_InteractiveContext.hxx>
#include <AIS_Shape.hxx>
#include <TopoDS_Face.hxx>
#include <V3d_View.hxx>
class MateHelper{
public:
template <typename T>static T ClampValue(T v, T lo, T hi){return (v < lo) ? lo : (v > hi) ? hi : v;}
static void HandleFaceAlignment(Handle(AIS_InteractiveContext) context,Handle(V3d_View) view,Handle(AIS_Shape) aisShape1,const TopoDS_Face& face1,Handle(AIS_Shape) aisShape2,const TopoDS_Face& face2);
};

```

# MateHelper.cpp
```cpp
#include "pch.h"
#include "MateHelper.h"
#include "GeometryHelper.h"
#include <AIS_Shape.hxx>
#include <BRepAdaptor_Surface.hxx>
#include <BRepBuilderAPI_Transform.hxx>
#include <gp_Pnt.hxx>
#include <gp_Trsf.hxx>
#include <gp_Vec.hxx>
#include <TopoDS.hxx>
using namespace OCCBridge;
void MateHelper::HandleFaceAlignment(Handle(AIS_InteractiveContext) context,Handle(V3d_View) view,Handle(AIS_Shape) aisShape1,const TopoDS_Face& face1,Handle(AIS_Shape) aisShape2,const TopoDS_Face& face2)
{
    if (aisShape1.IsNull() || aisShape2.IsNull())return;
    gp_Trsf loc1 = aisShape1->LocalTransformation();
    gp_Trsf loc2 = aisShape2->LocalTransformation();
    TopoDS_Face face1_world = TopoDS::Face(BRepBuilderAPI_Transform(face1, loc1, true).Shape());
    TopoDS_Face face2_world = TopoDS::Face(BRepBuilderAPI_Transform(face2, loc2, true).Shape());
    gp_Vec normal1 = GeometryHelper::ComputeNormal(face1_world);
    gp_Vec normal2 = GeometryHelper::ComputeNormal(face2_world);
    BRepAdaptor_Surface surf1(face1_world);
    BRepAdaptor_Surface surf2(face2_world);
    gp_Pnt p1 = surf1.Value((surf1.FirstUParameter() + surf1.LastUParameter()) / 2.0,(surf1.FirstVParameter() + surf1.LastVParameter()) / 2.0);
    gp_Pnt p2 = surf2.Value((surf2.FirstUParameter() + surf2.LastUParameter()) / 2.0,(surf2.FirstVParameter() + surf2.LastVParameter()) / 2.0);
    gp_Trsf mateWorld = GeometryHelper::ComputeFaceToFaceMate(p1, normal1, p2, normal2);
    gp_Trsf mateLocal = loc1.Inverted().Multiplied(mateWorld).Multiplied(loc1);
    gp_Trsf finalTrsf = aisShape1->LocalTransformation().Multiplied(mateLocal);
    aisShape1->SetLocalTransformation(finalTrsf);
    context->Redisplay(aisShape1, Standard_False);
    view->Redraw();
}

```

# GeometryHelper.h
```cpp
#pragma once
#include <gp_Pnt.hxx>
#include <gp_Vec.hxx>
#include <gp_Trsf.hxx>
#include <TopoDS_Face.hxx>
#include <TopoDS_Shape.hxx>
#include <AIS_InteractiveContext.hxx>
#include <V3d_View.hxx>
#include <AIS_ListOfInteractive.hxx>
#include <TopoDS_Wire.hxx>

namespace OCCBridge {
    struct NativeViewerHandle;
    class GeometryHelper
    {
    public:
        // ✅ Compute normal vector of a face in world coordinates
        static gp_Vec ComputeNormal(const TopoDS_Face& face);

        // ✅ Compute transformation to align two faces (p1+n1 -> p2+n2)
        static gp_Trsf ComputeFaceToFaceMate(const gp_Pnt& p1, const gp_Vec& n1,
            const gp_Pnt& p2, const gp_Vec& n2);

        // ✅ Apply a transformation to a shape
        static void ApplyTransformationToShape(TopoDS_Shape& shape, const gp_Trsf& transform);
        static bool PerformRectangleSelection(
            NativeViewerHandle* native,
            const Handle(AIS_InteractiveContext)& context,
            const Handle(V3d_View)& view,
            int h,
            int w,
            int mouseY);
    };
}
```

# GeometryHelper.cpp
```cpp
#include "pch.h"
#include "GeometryHelper.h"
#include "NativeViewerHandle.h"
#include <BRepAdaptor_Surface.hxx>
#include <BRepBuilderAPI_Transform.hxx>
#include <GeomLProp_SLProps.hxx>
#include <iostream>
#include <cmath>
#include "ShapeDrawer.h"
#include "ShapeExtruder.h"
#include "ShapeRevolver.h"
#include <BRepBuilderAPI_MakeWire.hxx>
#include <BRepBuilderAPI_MakeFace.hxx>
#include <BRepBndLib.hxx>
#include <Bnd_Box.hxx>
#include <AIS_Shape.hxx>
#include <AIS_InteractiveObject.hxx>
#include <TopExp_Explorer.hxx>

using namespace OCCBridge;

// 🔹 Helper to clamp values safely
inline double ClampValue(double val, double minVal, double maxVal)
{
    return (val < minVal) ? minVal : (val > maxVal) ? maxVal : val;
}

// ✅ Compute normal vector of a face (world coordinates)
gp_Vec GeometryHelper::ComputeNormal(const TopoDS_Face& face)
{
    BRepAdaptor_Surface surface(face, Standard_True);

    Standard_Real uMid = (surface.FirstUParameter() + surface.LastUParameter()) / 2.0;
    Standard_Real vMid = (surface.FirstVParameter() + surface.LastVParameter()) / 2.0;

    GeomLProp_SLProps props(surface.Surface().Surface(), uMid, vMid, 1, 1e-6);
    if (!props.IsNormalDefined())
    {
        std::cerr << "⚠️ Normal not defined for this face!" << std::endl;
        return gp_Vec(0, 0, 1);
    }

    gp_Dir normal = props.Normal();
    if (face.Orientation() == TopAbs_REVERSED)
        normal.Reverse();

    return gp_Vec(normal);
}

// ✅ Compute transformation to align two faces
gp_Trsf GeometryHelper::ComputeFaceToFaceMate(const gp_Pnt& p1, const gp_Vec& n1,
    const gp_Pnt& p2, const gp_Vec& n2)
{
    gp_Vec normal1 = n1.Normalized();
    gp_Vec normal2 = n2.Normalized();
    gp_Vec target = -normal2;

    gp_Vec axis = normal1.Crossed(target);
    double dot = normal1.Dot(target);

    gp_Trsf rotation;

    if (axis.Magnitude() < 1e-9)
    {
        // Parallel or anti-parallel
        if (dot < 0.9999)
        {
            gp_Vec ref(1, 0, 0);
            if (Abs(normal1.X()) > 0.9)
                ref = gp_Vec(0, 1, 0);

            axis = normal1.Crossed(ref);
            axis.Normalize();

            gp_Ax1 ax(p1, gp_Dir(axis));
            rotation.SetRotation(ax, M_PI);
        }
        else
        {
            rotation.SetRotation(gp_Ax1(p1, gp::DZ()), 0.0);
        }
    }
    else
    {
        axis.Normalize();
        double angle = acos(ClampValue(dot, -1.0, 1.0));
        gp_Ax1 ax(p1, gp_Dir(axis));
        rotation.SetRotation(ax, angle);
    }

    gp_Pnt p1_rotated = p1.Transformed(rotation);
    gp_Vec translationVec(p1_rotated, p2);

    gp_Trsf translation;
    translation.SetTranslation(translationVec);

    return translation.Multiplied(rotation);
}

// ✅ Apply transformation to shape
void GeometryHelper::ApplyTransformationToShape(TopoDS_Shape& shape, const gp_Trsf& transform)
{
    BRepBuilderAPI_Transform transformer(shape, transform, Standard_True);
    if (!transformer.IsDone())
    {
        std::cerr << "❌ Transformation failed!" << std::endl;
        return;
    }
    shape = transformer.Shape();
}

bool GeometryHelper::PerformRectangleSelection(
    NativeViewerHandle* native,
    const Handle(AIS_InteractiveContext)& context,
    const Handle(V3d_View)& view,
    int h,
    int w,
    int mouseY)
{
    if (native == nullptr || context.IsNull() || view.IsNull())
        return false;

    // compute rectangle coords
    int xMin = std::min(native->dragStartX, native->dragEndX);
    int yMin = std::min(native->dragStartY, native->dragEndY);
    int xMax = std::max(native->dragStartX, native->dragEndX);
    int yMax = std::max(native->dragStartY, native->dragEndY);

    // Perform selection with AIS
    context->Select(xMin, yMin, xMax, yMax, view, Standard_False);

    // Collect selected AIS objects
    bool isAnyObjectSelected = false;
    AIS_ListOfInteractive picked;
    for (context->InitSelected(); context->MoreSelected(); context->NextSelected())
    {
        Handle(AIS_InteractiveObject) obj = context->SelectedInteractive();
        if (!obj.IsNull())
        {
            picked.Append(obj);
            isAnyObjectSelected = true;
        }
    }

    // Highlight selected objects (existing helper)
    ShapeDrawer::HighlightSelectedObjects(context, picked);

    // --- Extrude handling (same logic as original) ---
    if (isAnyObjectSelected && native->isExtrudeMode)
    {
        for (AIS_ListOfInteractive::Iterator it(picked); it.More(); it.Next())
        {
            Handle(AIS_InteractiveObject) obj = it.Value();
            Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(obj);
            if (aisShape.IsNull()) continue;

            TopoDS_Shape shape = aisShape->Shape();
            if (shape.IsNull()) continue;

            if (shape.ShapeType() == TopAbs_EDGE)
            {
                TopoDS_Edge detectedEdge = TopoDS::Edge(shape);
                if (detectedEdge.IsNull())
                {
                    std::cout << "Edge is invalid!" << std::endl;
                    return true; // processed selection (caller will reset)
                }

                TopoDS_Wire wire = ShapeDrawer::BuildWireFromSelection(picked);
                if (wire.IsNull())
                {
                    wire = BRepBuilderAPI_MakeWire(detectedEdge);
                }

                native->activeWire = wire;
                native->isExtrudingActive = true;
                native->currentExtrudeHeight = 0.0;
                native->lastMouseY = mouseY;

                // Compute centroid as base
                Bnd_Box bbox;
                BRepBndLib::Add(native->activeWire, bbox);
                Standard_Real xmin, ymin, zmin, xmax, ymax, zmax;
                bbox.Get(xmin, ymin, zmin, xmax, ymax, zmax);

                gp_Pnt centroid((xmin + xmax) / 2.0,
                    (ymin + ymax) / 2.0,
                    (zmin + zmax) / 2.0);

                native->extrudeBasePoint = centroid;

                // only handle first edge-case like original (others ignored)
                break;
            }
            else if (shape.ShapeType() == TopAbs_FACE)
            {
                TopoDS_Face detectedFace = TopoDS::Face(shape);

                // Extract the wire from the face
                TopoDS_Wire wire;
                for (TopExp_Explorer exp(detectedFace, TopAbs_WIRE); exp.More(); exp.Next())
                {
                    wire = TopoDS::Wire(exp.Current());
                    break; // only handle first wire
                }

                native->activeWire = wire;
                native->isExtrudingActive = true;
                native->currentExtrudeHeight = 0.0;
                native->lastMouseY = mouseY;

                // Compute centroid as base
                Bnd_Box bbox;
                BRepBndLib::Add(native->activeWire, bbox);
                Standard_Real xmin, ymin, zmin, xmax, ymax, zmax;
                bbox.Get(xmin, ymin, zmin, xmax, ymax, zmax);

                gp_Pnt centroid((xmin + xmax) / 2.0,
                    (ymin + ymax) / 2.0,
                    (zmin + zmax) / 2.0);

                native->extrudeBasePoint = centroid;

                //ShapeExtruder::ExtrudeWireAndDisplay(context, wire);
            }
            else if (shape.ShapeType() == TopAbs_WIRE)
            {
                TopoDS_Wire detectedWire = TopoDS::Wire(shape);
                ShapeExtruder::ExtrudeWireAndDisplay(context, detectedWire);
                break;
            }
            else
            {
                std::cout << "Detected shape is not a closed wire!" << std::endl;
            }
        }

        return true; // selection handled -> caller should ResetDragState() and ClearRubberBand()
    }

    // --- Revolve handling (use native->isRevolveMode & axis) ---
    if (isAnyObjectSelected && native->isRevolveMode && native->isRevolveAxisSet)
    {
        // Build profile wire from selection (same intent as original code)
        TopoDS_Wire revolveWire = ShapeDrawer::BuildWireFromSelection(picked);

        // fallback: single edge -> make wire
        if (revolveWire.IsNull())
        {
            for (AIS_ListOfInteractive::Iterator it(picked); it.More(); it.Next())
            {
                Handle(AIS_InteractiveObject) obj = it.Value();
                Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(obj);
                if (aisShape.IsNull()) continue;

                TopoDS_Shape shape = aisShape->Shape();
                if (shape.IsNull()) continue;

                if (shape.ShapeType() == TopAbs_EDGE)
                {
                    revolveWire = BRepBuilderAPI_MakeWire(TopoDS::Edge(shape));
                    break;
                }
            }
        }

        if (revolveWire.IsNull())
        {
            std::cout << "⚠️ No valid wire found for revolve." << std::endl;
            return true;
        }

        // Ensure face can be made from the wire before revolve
        BRepBuilderAPI_MakeFace mkFace(revolveWire);
        if (!mkFace.IsDone())
        {
            std::cout << "⚠️ Unable to make face from wire for revolve." << std::endl;
            return true;
        }

        // Perform revolve using the axis stored in native (first selected line)
        ShapeRevolver revolver(native);
        revolver.RevolveWireAndDisplayFinal(context, revolveWire, 360.0);

        // Store and reset revolve state as original code did
        native->revolveWire = revolveWire;
        native->isRevolveMode = false;
        native->isRevolveAxisSet = false;

        std::cout << "🌀 Revolve complete around first mouse-selected line." << std::endl;

        return true; // processed selection
    }

    // nothing to do
    return false;
}


```

# AIS_OverlayRectangle.h
```cpp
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
#include <SelectMgr_EntityOwner.hxx>
#include <Select3D_SensitiveBox.hxx>
#include <gp_Pnt.hxx>
#include <gp_Dir.hxx>
#include <Bnd_Box.hxx>
#include <algorithm> // for std::min, std::max
#include <Select3D_SensitiveSegment.hxx>

class AIS_OverlayRectangle : public AIS_InteractiveObject
{
public:
    AIS_OverlayRectangle()
        : myP1(0, 0, 0), myP2(0, 0, 0)
    {
        this->SetZLayer(Graphic3d_ZLayerId_TopOSD);
        Handle(Graphic3d_TransformPers) trpers = new Graphic3d_TransformPers(Graphic3d_TMF_2d);
        this->SetTransformPersistence(trpers);
    }

    void SetRectangle(const gp_Pnt& p1, const gp_Pnt& p2)
    {
        myP1 = p1;
        myP2 = p2;
        this->Redisplay(Standard_True);
    }

    virtual void Compute(const Handle(PrsMgr_PresentationManager3d)& thePM,
        const Handle(Prs3d_Presentation)& thePresentation,
        const Standard_Integer theMode) override
    {
        Handle(Graphic3d_Group) aGroup = Prs3d_Root::CurrentGroup(thePresentation);

        // Compute corner points
        double x1 = myP1.X();
        double y1 = myP1.Y();
        double x2 = myP2.X();
        double y2 = myP2.Y();
        double z = myP1.Z();

        gp_Pnt pA(x1, y1, z);
        gp_Pnt pB(x2, y1, z);
        gp_Pnt pC(x2, y2, z);
        gp_Pnt pD(x1, y2, z);

        // Create line segments around the rectangle
        Handle(Graphic3d_ArrayOfSegments) segs = new Graphic3d_ArrayOfSegments(8);
        segs->AddVertex(Standard_ShortReal(pA.X()), Standard_ShortReal(pA.Y()), Standard_ShortReal(z));
        segs->AddVertex(Standard_ShortReal(pB.X()), Standard_ShortReal(pB.Y()), Standard_ShortReal(z));

        segs->AddVertex(Standard_ShortReal(pB.X()), Standard_ShortReal(pB.Y()), Standard_ShortReal(z));
        segs->AddVertex(Standard_ShortReal(pC.X()), Standard_ShortReal(pC.Y()), Standard_ShortReal(z));

        segs->AddVertex(Standard_ShortReal(pC.X()), Standard_ShortReal(pC.Y()), Standard_ShortReal(z));
        segs->AddVertex(Standard_ShortReal(pD.X()), Standard_ShortReal(pD.Y()), Standard_ShortReal(z));

        segs->AddVertex(Standard_ShortReal(pD.X()), Standard_ShortReal(pD.Y()), Standard_ShortReal(z));
        segs->AddVertex(Standard_ShortReal(pA.X()), Standard_ShortReal(pA.Y()), Standard_ShortReal(z));

        // Draw with red border
        Quantity_Color colLine(Quantity_NOC_RED);
        Handle(Graphic3d_AspectLine3d) asp = new Graphic3d_AspectLine3d(colLine, Aspect_TOL_SOLID, 1.0f);
        aGroup->SetPrimitivesAspect(asp);
        aGroup->AddPrimitiveArray(segs);
    }

    virtual void ComputeSelection(const Handle(SelectMgr_Selection)& theSelection,
        const Standard_Integer theMode) override
    {
        Handle(SelectMgr_EntityOwner) owner = new SelectMgr_EntityOwner(this);

        // Define 2D rectangle corners
        gp_Pnt pA(myP1.X(), myP1.Y(), myP1.Z());
        gp_Pnt pB(myP2.X(), myP1.Y(), myP1.Z());
        gp_Pnt pC(myP2.X(), myP2.Y(), myP1.Z());
        gp_Pnt pD(myP1.X(), myP2.Y(), myP1.Z());

        // Add 4 sensitive segments representing the rectangle’s border
        theSelection->Add(new Select3D_SensitiveSegment(owner, pA, pB));
        theSelection->Add(new Select3D_SensitiveSegment(owner, pB, pC));
        theSelection->Add(new Select3D_SensitiveSegment(owner, pC, pD));
        theSelection->Add(new Select3D_SensitiveSegment(owner, pD, pA));
    }


private:
    gp_Pnt myP1;
    gp_Pnt myP2;
};


```

# NativeViewerHandle.h
```cpp
#pragma once
#include <AIS_InteractiveObject.hxx>
#include <AIS_InteractiveContext.hxx>
#include <AIS_Shape.hxx>
#include <TopoDS_Edge.hxx>
#include <TopoDS_Wire.hxx>
#include <AIS_TextLabel.hxx>
#include <gp_Pnt2d.hxx>
#include <vector>
#include <vcclr.h> // for gcroot to hold managed pointers
#include "AIS_OverlayLine.h"
#include "AIS_OverlayRectangle.h"
#include "AIS_OverlayCircle.h"
#include <BRepLib_MakeFace.hxx>
#using <System.Windows.Forms.dll>
using namespace System::Windows::Forms;
namespace OCCBridge {

    // 🔧 NativeViewerHandle holds all state and OpenCascade handles for the 3D viewer
    struct NativeViewerHandle {
        // 👁️ View and context handles for 3D visualization and interaction
        Handle(V3d_View) view;                           // 3D View (camera)
        Handle(AIS_InteractiveContext) context;         // AIS context for managing displayed interactive objects

        // 📦 Common 3D objects used in the viewer
        Handle(AIS_Shape) box3D;                         // 3D bounding box shape

        Handle(AIS_Shape) axisX;                         // X-axis visual indicator
        Handle(AIS_Shape) axisY;                         // Y-axis visual indicator
        Handle(AIS_Shape) axisZ;                         // Z-axis visual indicator

        // 🎨 Overlays for drawing 2D/3D auxiliary graphics (lines, circles, markers)
        Handle(AIS_OverlayLine) lineOverlay;             // Overlay to draw temporary lines
        Handle(AIS_OverlayCircle) circleOverlay;         // Overlay to draw temporary circles
        Handle(AIS_OverlayRectangle) rectangleOverlay;         // Overlay to draw temporary circles
        Handle(AIS_InteractiveObject) centerMarker;      // Marker at center point
        Handle(AIS_InteractiveObject) centerOverlay;     // Additional center overlay (e.g., highlight)

        // 📏 Collections for 2D shapes and labels
        std::vector<double> pixelHeights;                // Stores pixel heights for text or annotations
        std::vector<Handle(AIS_Shape)> ais2DShapes;      // List of AIS shapes representing 2D entities
        std::vector<Handle(AIS_TextLabel)> aisLabels;    // Text labels displayed in the viewer

        // 🔲 Selection state tracking
        bool isSelecting = false;                         // True if user is currently selecting an area
        gp_Pnt2d selectStart;                             // Start coordinate of selection rectangle
        gp_Pnt2d selectEnd;                               // End coordinate of selection rectangle

        bool textHeightCallbackSet = false;               // Flag to indicate if text height update callback is set

        // 🖱️ Host control for mouse cursor updates (Windows Forms)
        gcroot<System::Windows::Forms::Control^> hostControl;

        // 🖱️ Mouse button action mappings (customizable)
        int leftButtonAction = 0;
        int middleButtonAction = 0;
        int rightButtonAction = 0;
        int wheelScrollAction = 0;

        // 🖱️ Dragging state variables for mouse operations like rubber banding
        bool isDragging = false;
        int dragStartX = 0;
        int dragStartY = 0;
        int dragEndX = 0;
        int dragEndY = 0;

        // 🖍️ Rubber band overlay used for drawing selection rectangle or shapes dynamically
        Handle(Graphic3d_Structure) rubberBandOverlay;
        Handle(Graphic3d_Group) rubberBandGroup;

        // ✏️ Modes for drawing geometric primitives
        bool isLineMode = false;                          // Line drawing mode
        std::vector<Handle(AIS_Shape)> persistedLines;   // Stored line shapes that persist in the scene

        bool isCircleMode = false;                        // Circle drawing mode
        std::vector<Handle(AIS_Shape)> persistedCircles; // Stored circle shapes that persist in the scene

        bool isRectangleMode = false;                        
        std::vector<Handle(AIS_Shape)> persistedRectangles; 

        // ✂️ Boolean operation modes & flags
        bool isTrimMode = false;                          // Trim operation active
        bool isRadiusMode = false;                        // Radius modification mode active
        bool isEnCloseMode = false;                        // Enclosure mode active
        bool isExtrudeMode = false;                        // Extrude mode active

        std::vector<Handle(AIS_Shape)> persistedExtrusions;  // Stored extruded shapes

        // 🔄 Loop and edge selections for advanced modeling workflows
        std::vector<Handle(AIS_Shape)> currentLoopEdges;     // Current loop edges selected
        std::vector<TopoDS_Edge> selectedEdges;              // Selected TopoDS edges from model

        // ⬆️ Extrusion operation state
        bool isExtrudingActive = false;                       // True if extruding operation is ongoing
        gp_Pnt extrudeBasePoint;                              // Base point for extrusion start
        Handle(AIS_Shape) extrudePreviewShape;                // Preview shape shown during extrusion
        TopoDS_Wire activeWire;                                // Wire actively being extruded
        double currentExtrudeHeight = 0.0;                     // Current extrusion height

        // ✅ Selection state for interactive objects
        std::vector<Handle(AIS_InteractiveObject)> selectedShapes;  // List of currently selected shapes

        // 🧮 Boolean operations mode flags
        bool isBooleanUnionMode = false;
        bool isBooleanCutMode = false;
        bool isBooleanIntersectMode = false;
        bool isBooleanMode = false;                         // General boolean mode flag

        // 🧲 Moving state - related to moving a selected shape by mouse drag
        bool isMoveMode = false;                            // Move mode activated
        bool isMoving = false;                              // Currently dragging/moving a shape
        gp_Pnt lastMousePoint;                              // Last 3D point under mouse cursor during move
        Handle(AIS_InteractiveObject) movingObject;         // The AIS object currently being moved

        // 🌀 Rotation state - related to rotating a selected shape by mouse drag
        bool isRotateMode = false;                          // Rotation mode activated
        bool isRotating = false;                            // Currently performing rotation drag
        int lastMouseX = 0;                                 // Last X pixel coordinate of mouse
        int lastMouseY = 0;                                 // Last Y pixel coordinate of mouse
        Handle(AIS_InteractiveObject) rotatingObject;       // The AIS object currently being rotated

        bool isMateAlignmentMode = false;
        bool hasFirstMateSelected;

        Handle(AIS_Shape) firstMateShape;
        TopoDS_Face* firstMateFace; // ✅ native pointer

        // 🔁 **Revolve state**
        bool isRevolveMode = false;                         // Revolve mode active
        Handle(AIS_Shape) revolvePreviewShape;              // Preview shape shown during revolve
        gp_Ax1 revolveAxis;                                 // Axis around which the shape is revolved
        bool isRevolveAxisSet = false;                      // True if axis is selected
        TopoDS_Wire revolveWire;                            // Wire being revolved
        double currentRevolveAngle = 360.0;                 // Revolve angle in degrees
        Handle(AIS_Shape) revolveAxisObj;
        Handle(AIS_Shape) revolveAxisShape;
        bool isCenterLineSet = true;
        NativeViewerHandle()
        {
            hasFirstMateSelected = false;
            firstMateFace = nullptr;
            isRevolveMode = false;
            currentRevolveAngle = 360.0;
        }
    };
}

```

# RectangleDrawer.h
```cpp
#pragma once

#include <AIS_Shape.hxx>
#include <AIS_InteractiveContext.hxx>
#include <V3d_View.hxx>
#include <gp_Pnt.hxx>
#include <TopoDS_Face.hxx>
#include <TopoDS_Wire.hxx>
#include <TopoDS_Edge.hxx>
#include <BRepBuilderAPI_MakeEdge.hxx>
#include <BRepBuilderAPI_MakeWire.hxx>
#include <BRepBuilderAPI_MakeFace.hxx>
#include <Quantity_Color.hxx>
#include <iostream>

namespace OCCBridge {
    struct NativeViewerHandle;
}
class RectangleDrawer
{
public:
    static Handle(AIS_Shape) DrawRectangle(Handle(AIS_InteractiveContext) context,OCCBridge::NativeViewerHandle* native,Handle(V3d_View) view,const Quantity_Color& color = Quantity_NOC_RED,double transparency = 0.2);
};

```

# RectangleDrawer.cpp
```cpp
#include "pch.h"
#include "RectangleDrawer.h"
#include "ShapeDrawer.h"
#include "NativeViewerHandle.h"
using namespace OCCBridge;
Handle(AIS_Shape) RectangleDrawer::DrawRectangle(
    Handle(AIS_InteractiveContext) context,
    NativeViewerHandle* native,
    Handle(V3d_View) view,
    const Quantity_Color& color,
    double transparency)
{
    if (!native)
        return nullptr;

    gp_Pnt p1 = ShapeDrawer::ScreenToWorld(view, native->dragStartX, native->dragStartY);
    gp_Pnt p2 = ShapeDrawer::ScreenToWorld(view, native->dragEndX, native->dragEndY);

    gp_Pnt p3(p2.X(), p1.Y(), 0.0);
    gp_Pnt p4(p1.X(), p2.Y(), 0.0);

    TopoDS_Edge e1 = BRepBuilderAPI_MakeEdge(p1, p3);
    TopoDS_Edge e2 = BRepBuilderAPI_MakeEdge(p3, p2);
    TopoDS_Edge e3 = BRepBuilderAPI_MakeEdge(p2, p4);
    TopoDS_Edge e4 = BRepBuilderAPI_MakeEdge(p4, p1);

    TopoDS_Wire wire = BRepBuilderAPI_MakeWire(e1, e2, e3, e4);
    TopoDS_Face face = BRepBuilderAPI_MakeFace(wire);

    // Create AIS shape for visualization
    Handle(AIS_Shape) aisRect = new AIS_Shape(face);
    aisRect->SetColor(color);
    aisRect->SetTransparency(transparency);

    // Remove previous overlay if exists
    if (!native->rectangleOverlay.IsNull())
    {
        context->Remove(native->rectangleOverlay, Standard_False);
        native->rectangleOverlay.Nullify();
    }

    std::cout << "✅ Rectangle created at drag region." << std::endl;
    return aisRect;
}

```

# RevolveHelper.h
```cpp
#pragma once

#include <AIS_InteractiveContext.hxx>
#include <AIS_Shape.hxx>
#include <TopoDS_Shape.hxx>
#include <TopoDS_Edge.hxx>
#include <TopExp.hxx>
#include <TopExp_Explorer.hxx>
#include <BRep_Tool.hxx>
#include <gp_Pnt.hxx>
#include <gp_Dir.hxx>
#include <gp_Ax1.hxx>
#include <iostream> 
#include "NativeViewerHandle.h" 
namespace OCCBridge {
    struct NativeViewerHandle;
}
class RevolveHelper
{
public:
    static bool TrySelectRevolveAxis(OCCBridge::NativeViewerHandle* native, const Handle(AIS_InteractiveContext)& context);
};

```

# RevolveHelper.cpp
```cpp
#include "pch.h"
#include "RevolveHelper.h"
#include "ShapeDrawer.h"
#include <TopoDS.hxx>
using namespace OCCBridge;
bool RevolveHelper::TrySelectRevolveAxis(NativeViewerHandle* native, const Handle(AIS_InteractiveContext)& context)
{
    if (!native)
    {
        std::cout << "❌ Native handle is null." << std::endl;
        return false;
    }
    native->persistedLines.clear();
    if (!context->HasDetected())
    {
        std::cout << "⚠️ No shape detected under cursor." << std::endl;
        return false;
    }

    Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
    if (detectedIO.IsNull())
    {
        std::cout << "⚠️ No interactive object detected." << std::endl;
        return false;
    }

    // ✅ Make sure the detected shape is an AIS_Shape
    Handle(AIS_Shape) aisLine = Handle(AIS_Shape)::DownCast(detectedIO);
    if (aisLine.IsNull())
    {
        std::cout << "⚠️ Detected object is not an AIS_Shape." << std::endl;
        return false;
    }

    // ✅ Extract its TopoDS_Shape
    TopoDS_Shape shape = aisLine->Shape();
    TopoDS_Edge edge;

    if (shape.ShapeType() == TopAbs_EDGE)
    {
        edge = TopoDS::Edge(shape);
    }
    else if (shape.ShapeType() == TopAbs_WIRE)
    {
        TopExp_Explorer exp(shape, TopAbs_EDGE);
        if (exp.More())
            edge = TopoDS::Edge(exp.Current());
    }

    if (!edge.IsNull())
    {
        // ✅ Extract the endpoints of the edge
        TopoDS_Vertex V1, V2;
        TopExp::Vertices(edge, V1, V2);

        gp_Pnt p1 = BRep_Tool::Pnt(V1);
        gp_Pnt p2 = BRep_Tool::Pnt(V2);

        gp_Dir dir(p2.XYZ() - p1.XYZ());

        // ✅ Set revolve axis in native
        native->revolveAxis = gp_Ax1(p1, dir);
        native->isRevolveAxisSet = true;

        // ✅ Highlight the selected line as the center line
        Handle(AIS_Shape) centerLine = ShapeDrawer::DisplayCenterLine(context, edge);

        // ✅ Save to native for later erase
        native->revolveAxisObj = centerLine;

        // ✅ Store it if you still want it in persistedLines
        native->persistedLines.push_back(centerLine);

        //std::cout << "✅ Revolve axis selected (from clicked line)." << std::endl;
    }
    else
    {
        std::cout << "⚠️ Clicked shape is not a valid line." << std::endl;
    }

    return true;
}

```

# ShaperDrawre.h
```cpp
#pragma once
#include <vcclr.h>
#include <TopoDS.hxx>
#include <AIS_InteractiveObject.hxx>  // For Handle(AIS_InteractiveObject)
#include <AIS_InteractiveContext.hxx>  // For Handle(AIS_InteractiveContext)
#include <gp_Pnt.hxx>  // For gp_Pnt
#include <Geom_Curve.hxx>  // For Geom_Curve type (as parameter)
#include <TopoDS_Edge.hxx>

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

        static gp_Pnt ScreenToWorld(Handle(V3d_View) view, double screenX, double screenY);
        static TopoDS_Edge CreateEdgeSafe(const gp_Pnt& p1, const gp_Pnt& p2);
        static TopoDS_Edge CreateCircleSafe(const gp_Circ& circle);
        static void SetupOverlay(Handle(AIS_InteractiveObject)& obj, const Quantity_NameOfColor color, double width);

        static void eraseLineByDetectedIO(Handle(AIS_InteractiveObject) detectedIO, std::vector<Handle(AIS_Shape)>& persistedLines);

        static bool findIntersectionPoints(const gp_Pnt& intersectionPoint, const Handle(Geom_Curve)& curve,
            Standard_Real f, Standard_Real l, Handle(AIS_InteractiveObject) detectedIO,
            Handle(AIS_InteractiveContext) context, std::vector<Handle(AIS_Shape)>& persistedLines);

        static bool IsClosedWire(const TopoDS_Wire& wire);

        static TopoDS_Wire BuildWireFromSelection(const AIS_ListOfInteractive& picked);
        static Handle(AIS_InteractiveObject) BuildCompoundFromSelection(const AIS_ListOfInteractive& picked);
        
        static void HighlightSelectedObjects(Handle(AIS_InteractiveContext) context, AIS_ListOfInteractive& picked);

        // If you want to pass persistedLines to checkAndTrimEdge
        static bool checkAndTrimEdge(
            const TopoDS_Edge& selectedEdge,
            const TopoDS_Edge& otherEdge,
            const Handle(Geom_Curve)& curve,
            Standard_Real f, Standard_Real l,
            Handle(AIS_InteractiveObject) detectedIO,
            bool& trimmed,
            Handle(AIS_InteractiveContext) context,
            std::vector<Handle(AIS_Shape)>& persistedLines);

        static void ConvertLineToCenterLine(const Handle(AIS_InteractiveContext)& context,const TopoDS_Edge& edge);
        static Handle(AIS_Shape) DisplayCenterLine(const Handle(AIS_InteractiveContext)& context,const TopoDS_Edge& edge);
    };
}

```

# Shapedrawer.cpp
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
#include <BRepAlgoAPI_Section.hxx>
#include <TopExp_Explorer.hxx>
#include <GeomAPI_ProjectPointOnCurve.hxx>
#include <Geom_TrimmedCurve.hxx>
#include <ShapeFix_Wire.hxx>
#include <BRepBuilderAPI_MakeWire.hxx>

#include <AIS_Shape.hxx>
#include <Prs3d_LineAspect.hxx>
#include <Prs3d_Drawer.hxx>
#include <Quantity_Color.hxx>
#include <Aspect_TypeOfLine.hxx>
#include <BRep_Tool.hxx>
#include <Geom_Line.hxx>
#include <GeomAdaptor_Curve.hxx>
#include <GCPnts_AbscissaPoint.hxx>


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

    native->context->Activate(box);  // Enable interaction/selection

    native->view->Redraw();
}

void ShapeDrawer::SetShaded(IntPtr viewerHandlePtr)
{
    if (viewerHandlePtr == IntPtr::Zero) return;
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull()) return;

    Handle(AIS_Shape) box;
    { std::lock_guard<std::mutex> lock(boxMapMutex); auto it = boxMap.find(native); if (it == boxMap.end()) return; box = it->second; }

    native->context->SetMaterial(box, Graphic3d_NOM_PLASTIC, Standard_False);
    native->context->SetDisplayMode(box, AIS_Shaded, Standard_False);
    native->context->Update(box, Standard_False);

    native->context->Activate(box);  // Enable interaction/selection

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

    // Flag to track if a redraw is required
    bool redrawRequired = false;

    // -----------------------------
    // 1️⃣ Move cursor for detection/highlight
    // -----------------------------
    // Move cursor to the new position, without immediate redraw
    context->MoveTo(x, y, view, Standard_False);

    // -----------------------------
    // 2️⃣ Debug: check detected object
    // -----------------------------
    if (context->HasDetected())
    {
        Handle(AIS_InteractiveObject) detIo = context->DetectedInteractive();
        if (detIo.IsNull()) return;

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
        // Only select if it's a click, not on mouse move
        context->Select(Standard_True);
        redrawRequired = true;  // Mark that a redraw is needed
    }

    // -----------------------------
    // 4️⃣ Redraw the view (only if needed)
    // -----------------------------
    if (redrawRequired)
    {
        // Redraw the view only after selection or relevant changes
        view->Redraw();
    }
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

gp_Pnt ShapeDrawer::ScreenToWorld(Handle(V3d_View) view, double screenX, double screenY)
{
    Standard_Real X, Y, Z;
    view->Convert(screenX, screenY, X, Y, Z);
    return gp_Pnt(X, Y, 0);
}

TopoDS_Edge ShapeDrawer::CreateEdgeSafe(const gp_Pnt& p1, const gp_Pnt& p2)
{
    BRepBuilderAPI_MakeEdge edgeMaker(p1, p2);
    if (!edgeMaker.IsDone())
    {
        std::cerr << "Failed to create edge." << std::endl;
        return TopoDS_Edge();
    }
    return edgeMaker.Edge();
}

TopoDS_Edge ShapeDrawer::CreateCircleSafe(const gp_Circ& circle)
{
    BRepBuilderAPI_MakeEdge edgeMaker(circle);
    if (!edgeMaker.IsDone())
    {
        std::cerr << "Failed to create circle edge." << std::endl;
        return TopoDS_Edge();
    }
    return edgeMaker.Edge();
}

void ShapeDrawer::SetupOverlay(Handle(AIS_InteractiveObject)& obj, const Quantity_NameOfColor color, double width)
{
    obj->SetColor(color);
    obj->SetWidth(width);
}

void ShapeDrawer::eraseLineByDetectedIO(Handle(AIS_InteractiveObject) detectedIO, std::vector<Handle(AIS_Shape)>& persistedLines) {
    int indexToRemove = -1;

    // Find and erase the line with the matching detectedIO
    for (int i = 0; i < (int)persistedLines.size(); i++) {
        if (persistedLines[i].get() == detectedIO.get()) {
            indexToRemove = i;
            break;
        }
    }

    if (indexToRemove != -1) {
        persistedLines.erase(persistedLines.begin() + indexToRemove);
    }
}

bool ShapeDrawer::findIntersectionPoints(const gp_Pnt& intersectionPoint, const Handle(Geom_Curve)& curve,
    Standard_Real f, Standard_Real l, Handle(AIS_InteractiveObject) detectedIO,
    Handle(AIS_InteractiveContext) context, std::vector<Handle(AIS_Shape)>& persistedLines) {
    GeomAPI_ProjectPointOnCurve projector(intersectionPoint, curve);
    if (projector.NbPoints() == 0) {
        return false;
    }

    try {
        double param = projector.LowerDistanceParameter();
        const double tol = 1e-12;

        // Check if parameters are too close to avoid zero-length trimmed curve
        if (fabs(f - param) < tol) {
            return false;
        }

        Handle(Geom_TrimmedCurve) trimmedCurve = new Geom_TrimmedCurve(curve, f, param);
        TopoDS_Edge trimmedEdge = BRepBuilderAPI_MakeEdge(trimmedCurve);

        Handle(AIS_Shape) trimmedAIS = new AIS_Shape(trimmedEdge);
        trimmedAIS->SetDisplayMode(AIS_WireFrame);

        // Erase the original line
        ShapeDrawer::eraseLineByDetectedIO(detectedIO, persistedLines);


        // Update the context with the trimmed shape
        context->Remove(detectedIO, Standard_True);
        context->Display(trimmedAIS, Standard_True);

        return true;
    }
    catch (Standard_Failure& e) {
        std::cerr << "Error during trimming: " << e.GetMessageString() << std::endl;
        return false;
    }
}

// Function to check if the wire is closed
bool ShapeDrawer::IsClosedWire(const TopoDS_Wire& wire) {
    TopExp_Explorer exp(wire, TopAbs_VERTEX);

    if (exp.More()) {
        // Get the first vertex
        TopoDS_Vertex firstVertex = TopoDS::Vertex(exp.Current());
        gp_Pnt firstPoint = BRep_Tool::Pnt(firstVertex);

        exp.Next();

        // Get the last vertex
        TopoDS_Vertex lastVertex = TopoDS::Vertex(exp.Current());
        gp_Pnt lastPoint = BRep_Tool::Pnt(lastVertex);

        // Compare first and last vertices
        return firstPoint.IsEqual(lastPoint, 1e-6);  // Use a tolerance to compare the points
    }

    return false;
}

bool ShapeDrawer::checkAndTrimEdge(
    const TopoDS_Edge& selectedEdge,
    const TopoDS_Edge& otherEdge,
    const Handle(Geom_Curve)& curve,
    Standard_Real f, Standard_Real l,
    Handle(AIS_InteractiveObject) detectedIO,
    bool& trimmed,
    Handle(AIS_InteractiveContext) context,
    std::vector<Handle(AIS_Shape)>& persistedLines)
{
    int indexToRemove = -1;

    // Use an iterator-based approach to find and remove the detectedIO
    for (auto it = persistedLines.begin(); it != persistedLines.end(); ++it) {
        if (*it == detectedIO) {
            indexToRemove = std::distance(persistedLines.begin(), it); // Find the index of the detected IO
            break;
        }
    }

    if (indexToRemove != -1) {
        persistedLines.erase(persistedLines.begin() + indexToRemove);  // Erase using the iterator index
    }

    return true;
}

TopoDS_Wire ShapeDrawer::BuildWireFromSelection(const AIS_ListOfInteractive& picked)
{
    std::vector<TopoDS_Edge> edges;
    std::vector<gp_Pnt> startPts;
    std::vector<gp_Pnt> endPts;

    // Step 1: Extract valid edges from selected shapes
    for (AIS_ListOfInteractive::Iterator it(picked); it.More(); it.Next()) {
        Handle(AIS_InteractiveObject) obj = it.Value();
        if (obj.IsNull()) continue;

        Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(obj);
        if (aisShape.IsNull()) continue;

        TopoDS_Shape shape = aisShape->Shape();
        if (shape.IsNull()) continue;

        for (TopExp_Explorer exp(shape, TopAbs_EDGE); exp.More(); exp.Next()) {
            TopoDS_Edge edge = TopoDS::Edge(exp.Current());
            if (edge.IsNull()) continue;

            edges.push_back(edge);

            TopoDS_Vertex v1, v2;
            TopExp::Vertices(edge, v1, v2);
            gp_Pnt p1 = BRep_Tool::Pnt(v1);
            gp_Pnt p2 = BRep_Tool::Pnt(v2);
            startPts.push_back(p1);
            endPts.push_back(p2);
        }
    }

    if (edges.size() < 3) {
        std::cout << "Not enough edges to form a closed wire." << std::endl;
        return TopoDS_Wire();
    }

    // Step 2: Order edges so they connect properly
    std::vector<TopoDS_Edge> ordered;
    std::vector<bool> used(edges.size(), false);
    ordered.push_back(edges[0]);
    used[0] = true;

    gp_Pnt currentEnd = endPts[0];
    Standard_Real tol = 1.0e-4;

    for (;;) {
        bool found = false;
        for (size_t i = 1; i < edges.size(); ++i) {
            if (used[i]) continue;

            gp_Pnt s = startPts[i];
            gp_Pnt e = endPts[i];

            if (currentEnd.Distance(s) < tol) {
                ordered.push_back(edges[i]);
                currentEnd = e;
                used[i] = true;
                found = true;
                break;
            }
            else if (currentEnd.Distance(e) < tol) {
                // reverse edge if needed
                BRepBuilderAPI_MakeEdge revEdge(BRep_Tool::Pnt(TopExp::LastVertex(edges[i])),
                    BRep_Tool::Pnt(TopExp::FirstVertex(edges[i])));
                ordered.push_back(revEdge.Edge());
                currentEnd = s;
                used[i] = true;
                found = true;
                break;
            }
        }
        if (!found) break;
    }

    if (ordered.size() != edges.size()) {
        std::cout << "Warning: some edges could not be connected (tolerance issue)." << std::endl;
    }

    // Step 3: Build wire from ordered edges
    BRepBuilderAPI_MakeWire wireBuilder;
    for (auto& e : ordered) {
        wireBuilder.Add(e);
    }

    if (!wireBuilder.IsDone()) {
        std::cout << "Wire construction failed. Attempting ShapeFix..." << std::endl;
        BRepBuilderAPI_MakeWire fallback;
        for (auto& e : edges) fallback.Add(e);
        if (!fallback.IsDone()) {
            std::cout << "Even ShapeFix failed." << std::endl;
            return TopoDS_Wire();
        }
        return fallback.Wire();
    }

    TopoDS_Wire rawWire = wireBuilder.Wire();

    // Step 4: Auto-fix wire for closure and tolerance issues
    ShapeFix_Wire fixWire;
    fixWire.Load(rawWire);
    fixWire.FixClosed();
    fixWire.FixConnected();
    fixWire.SetPrecision(1.0e-4);
    fixWire.Perform();

    TopoDS_Wire fixedWire = fixWire.Wire();

    //std::cout << "✅ Wire successfully built, ordered, and closed." << std::endl;
    return fixedWire;
}

Handle(AIS_InteractiveObject) ShapeDrawer::BuildCompoundFromSelection(const AIS_ListOfInteractive& picked)
{
    std::vector<TopoDS_Edge> edges;

    // Step 1: Extract valid edges from the selected AIS_InteractiveObjects
    for (AIS_ListOfInteractive::Iterator it(picked); it.More(); it.Next()) {
        Handle(AIS_InteractiveObject) obj = it.Value();
        if (obj.IsNull()) continue;

        // 🔽 Downcast
        Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(obj);
        if (aisShape.IsNull()) continue;

        TopoDS_Shape shape = aisShape->Shape();
        if (shape.IsNull()) continue;

        if (shape.ShapeType() == TopAbs_EDGE) {
            edges.push_back(TopoDS::Edge(shape));
        }
        else if (shape.ShapeType() == TopAbs_WIRE) {
            for (TopExp_Explorer exp(shape, TopAbs_EDGE); exp.More(); exp.Next()) {
                edges.push_back(TopoDS::Edge(exp.Current()));
            }
        }
        else if (shape.ShapeType() == TopAbs_COMPOUND) {
            for (TopExp_Explorer exp(shape, TopAbs_EDGE); exp.More(); exp.Next()) {
                edges.push_back(TopoDS::Edge(exp.Current()));
            }
        }
    }

    if (edges.size() < 1) {
        std::cout << "No edges selected." << std::endl;
        return Handle(AIS_InteractiveObject)();  // Null object
    }

    // Step 2: Create a compound to hold all selected edges
    TopoDS_Compound compound;
    BRep_Builder builder;
    builder.MakeCompound(compound);

    for (const auto& edge : edges) {
        builder.Add(compound, edge);
    }

    // Step 3: Create an AIS_Shape to display the compound
    Handle(AIS_Shape) aisCompound = new AIS_Shape(compound);

    // Step 4: You can now add this AIS_InteractiveObject to your viewer or selection context
    // For example, in a document or viewer:
    // viewer->Add(aisCompound);

    std::cout << "✅ Compound created with " << edges.size() << " edges." << std::endl;

    return aisCompound;
}

void ShapeDrawer::HighlightSelectedObjects(Handle(AIS_InteractiveContext) context, AIS_ListOfInteractive& picked)
{
    Quantity_Color mySelectColor(Quantity_NOC_GREEN);
    Handle(Prs3d_Drawer) selStyle = context->HighlightStyle(Prs3d_TypeOfHighlight_Selected);
    selStyle->SetColor(mySelectColor);

    for (AIS_ListIteratorOfListOfInteractive it(picked); it.More(); it.Next()) {
        context->AddSelect(it.Value());
    }
}

void ShapeDrawer::ConvertLineToCenterLine(
    const Handle(AIS_InteractiveContext)& context,
    const TopoDS_Edge& edge)
{
    if (edge.IsNull()) {
        std::cout << "⚠️ Invalid edge for center line conversion." << std::endl;
        return;
    }

    // Get geometry info (for debugging or logging)
    Standard_Real f, l;
    Handle(Geom_Curve) curve = BRep_Tool::Curve(edge, f, l);
    if (curve.IsNull()) {
        std::cout << "⚠️ Could not retrieve curve geometry from edge." << std::endl;
        return;
    }

    // Display as dashed gray line
    Handle(AIS_Shape) aisCenterLine = new AIS_Shape(edge);
    Handle(Prs3d_Drawer) drawer = aisCenterLine->Attributes();
    Handle(Prs3d_LineAspect) lineAspect = new Prs3d_LineAspect(
        Quantity_Color(Quantity_NOC_GRAY), Aspect_TOL_DASH, 2.0);
    drawer->SetLineAspect(lineAspect);

    // Optionally mark as auxiliary/construction object
    drawer->SetShadingAspect(new Prs3d_ShadingAspect());
    drawer->SetWireAspect(lineAspect);
    aisCenterLine->SetAttributes(drawer);

    // Optional: name or color coding
    context->Erase(aisCenterLine, Standard_False);
    context->Display(aisCenterLine, Standard_True);

    std::cout << "✅ Converted selected line to center line." << std::endl;
}

Handle(AIS_Shape) ShapeDrawer::DisplayCenterLine(
    const Handle(AIS_InteractiveContext)& context,
    const TopoDS_Edge& edge)
{
    if (edge.IsNull()) {
        std::cout << "⚠️ Invalid edge for center line display." << std::endl;
        return nullptr;
    }

    Handle(AIS_Shape) aisCenterLine = new AIS_Shape(edge);

    Handle(Prs3d_Drawer) drawer = aisCenterLine->Attributes();
    Handle(Prs3d_LineAspect) dashedLineAspect =
        new Prs3d_LineAspect(Quantity_Color(Quantity_NOC_GRAY), Aspect_TOL_DASH, 2.0);
    drawer->SetLineAspect(dashedLineAspect);
    drawer->SetWireAspect(dashedLineAspect);
    drawer->SetTransparency(0.4);
    aisCenterLine->SetAttributes(drawer);

    context->Display(aisCenterLine, Standard_True);
    std::cout << "✅ Center line displayed (dashed gray)." << std::endl;

    return aisCenterLine;
}

```

# ShapeRevolver.h
```cpp
#pragma once
#include <AIS_Shape.hxx>
#include <BRepPrimAPI_MakeRevol.hxx>
#include <BRepBuilderAPI_MakeFace.hxx>
#include <TopoDS_Shape.hxx>
#include <TopoDS_Wire.hxx>
namespace OCCBridge {
    struct NativeViewerHandle;
}
class ShapeRevolver
{
public:
    explicit ShapeRevolver(OCCBridge::NativeViewerHandle* nativeHandle);
    bool RevolveWireAndDisplayFinal(const Handle(AIS_InteractiveContext)& context, double angleDeg);
    bool RevolveWireAndDisplayFinal(const Handle(AIS_InteractiveContext)& context,const TopoDS_Wire& wire,double angle);
private:
    OCCBridge::NativeViewerHandle* native;
};

```

# ShapeRevolver.cpp
```cpp
#include "pch.h"
#include "ShapeRevolver.h"
#include "NativeViewerHandle.h"
#include <BRepBuilderAPI_MakeFace.hxx>
using namespace OCCBridge;
ShapeRevolver::ShapeRevolver(NativeViewerHandle* nativeHandle): native(nativeHandle){}
bool ShapeRevolver::RevolveWireAndDisplayFinal(const Handle(AIS_InteractiveContext)& context, double angleDeg)
{
    if (native->activeWire.IsNull() || !native->isRevolveAxisSet)
    {
        std::cout << "⚠️ No wire or axis selected for revolve." << std::endl;
        return false;
    }
    double angleRad = angleDeg * M_PI / 180.0;
    BRepBuilderAPI_MakeFace makeFace(native->activeWire);
    TopoDS_Shape solid;
    if (makeFace.IsDone())
        solid = BRepPrimAPI_MakeRevol(makeFace.Face(), native->revolveAxis, angleRad);
    else
        solid = BRepPrimAPI_MakeRevol(native->activeWire, native->revolveAxis, angleRad);
    Handle(AIS_Shape) aisSolid = new AIS_Shape(solid);
    aisSolid->SetColor(Quantity_NOC_ORANGE);
    aisSolid->SetDisplayMode(AIS_Shaded);
    context->Display(aisSolid, Standard_True);
    //std::cout << "✅ Revolve finalized. Angle: " << angleDeg << "°" << std::endl;
    native->revolvePreviewShape.Nullify();
    native->activeWire.Nullify();
    native->isRevolveAxisSet = false;

    return true;
}
bool ShapeRevolver::RevolveWireAndDisplayFinal(const Handle(AIS_InteractiveContext)& context,const TopoDS_Wire& wire,double angle)
{
    if (wire.IsNull())
    {
        std::cout << "⚠️ No wire provided for revolve." << std::endl;
        return false;
    }
    if (native->revolveAxisObj.IsNull())
    {
        std::cout << "⚠️ No revolve axis selected.\n";
        return false;
    }
    BRepBuilderAPI_MakeFace mkFace(wire);
    if (!mkFace.IsDone())
    {
        std::cout << "⚠️ Unable to create face from wire for revolve." << std::endl;
        return false;
    }
    TopoDS_Face face = mkFace.Face();
    BRepPrimAPI_MakeRevol makeRevol(face, native->revolveAxis, angle * (M_PI / 180.0));
    if (!makeRevol.IsDone())
    {
        std::cout << "⚠️ Revolve operation failed." << std::endl;
        return false;
    }
    TopoDS_Shape revolved = makeRevol.Shape();
    Handle(AIS_Shape) aisRevolved = new AIS_Shape(revolved);
    aisRevolved->SetColor(Quantity_NOC_YELLOW);
    aisRevolved->SetDisplayMode(AIS_Shaded);
    context->Display(aisRevolved, Standard_True);
    //std::cout << "✅ Revolve completed successfully around the first selected line axis." << std::endl;
    return true;
}

```

# Sample DXF data
```dxf
0
SECTION
2
HEADER
0
ENDSEC
0
SECTION
2
TABLES
0
ENDSEC
0
SECTION
2
BLOCKS
0
ENDSEC
0
SECTION
2
ENTITIES
0
ELLIPSE
10
100.0
20
200.0
30
0.0
40
50.0
41
30.0
50
45.0
0
ELLIPSE
10
150.0
20
250.0
30
0.0
40
60.0
41
40.0
50
30.0
0
ELLIPSE
10
200.0
20
300.0
30
0.0
40
70.0
41
50.0
50
15.0
0
LINE
10
50.0
20
50.0
30
0.0
11
150.0
21
150.0
31
0.0
0
LINE
10
150.0
20
150.0
30
0.0
11
250.0
21
250.0
31
0.0
0
LINE
10
250.0
20
250.0
30
0.0
11
350.0
21
350.0
31
0.0
0
CIRCLE
10
400.0
20
400.0
30
0.0
40
40.0
0
CIRCLE
10
500.0
20
500.0
30
0.0
40
30.0
0
ARC
10
600.0
20
600.0
30
0.0
40
20.0
50
0.0
51
90.0
0
ARC
10
650.0
20
650.0
30
0.0
40
15.0
50
45.0
51
135.0
0
POINT
10
700.0
20
700.0
30
0.0
0
POINT
10
750.0
20
750.0
30
0.0
0
LINE
10
800.0
20
800.0
30
0.0
11
850.0
21
850.0
31
0.0
0
TEXT
10
1000.0
20
1000.0
30
0.0
1
Hello, DXF World!
40
20.0
0
TEXT
10
1100.0
20
1100.0
30
0.0
1
Ellipse Example
40
30.0
0
SOLID
10
1200.0
20
1200.0
30
0.0
11
1300.0
21
1200.0
31
0.0
12
1300.0
22
1300.0
32
0.0
13
1200.0
23
1300.0
33
0.0
0
SOLID
10
1400.0
20
1400.0
30
0.0
11
1500.0
21
1400.0
31
0.0
12
1500.0
22
1500.0
32
0.0
13
1400.0
23
1500.0
33
0.0
0
ELLIPSE
10
1500.0
20
1600.0
30
0.0
40
50.0
41
35.0
50
60.0
0
LINE
10
1600.0
20
1600.0
30
0.0
11
1700.0
21
1700.0
31
0.0
0
LINE
10
1700.0
20
1700.0
30
0.0
11
1800.0
21
1800.0
31
0.0
0
CIRCLE
10
1800.0
20
1800.0
30
0.0
40
25.0
0
LINE
10
1900.0
20
1900.0
30
0.0
11
2000.0
21
2000.0
31
0.0
0
TEXT
10
2100.0
20
2100.0
30
0.0
1
DXF Entity Drawing
40
40.0
0
SOLID
10
2200.0
20
2200.0
30
0.0
11
2300.0
21
2200.0
31
0.0
12
2300.0
22
2300.0
32
0.0
13
2200.0
23
2300.0
33
0.0
0
ARC
10
2300.0
20
2300.0
30
0.0
40
35.0
50
0.0
51
45.0
0
CIRCLE
10
2400.0
20
2400.0
30
0.0
40
30.0
0
POINT
10
2500.0
20
2500.0
30
0.0
0
LINE
10
2600.0
20
2600.0
30
0.0
11
2700.0
21
2700.0
31
0.0
0
LINE
10
2700.0
20
2700.0
30
0.0
11
2800.0
21
2800.0
31
0.0
0
ELLIPSE
10
2800.0
20
2800.0
30
0.0
40
60.0
41
50.0
50
30.0
0
SOLID
10
2900.0
20
2900.0
30
0.0
11
3000.0
21
2900.0
31
0.0
12
3000.0
22
3000.0
32
0.0
13
2900.0
23
3000.0
33
0.0
0
LINE
10
3000.0
20
3000.0
30
0.0
11
3100.0
21
3100.0
31
0.0
0
LINE
10
3100.0
20
3100.0
30
0.0
11
3200.0
21
3200.0
31
0.0
0
CIRCLE
10
3200.0
20
3200.0
30
0.0
40
20.0
0
TEXT
10
3300.0
20
3300.0
30
0.0
1
Creating DXF Files
40
25.0
0
TEXT
10
3400.0
20
3400.0
30
0.0
1
This is a test.
40
15.0
0
ARC
10
3500.0
20
3500.0
30
0.0
40
50.0
50
0.0
51
90.0
0
POINT
10
3600.0
20
3600.0
30
0.0
0
SOLID
10
3700.0
20
3700.0
30
0.0
11
3800.0
21
3700.0
31
0.0
12
3800.0
22
3800.0
32
0.0
13
3700.0
23
3800.0
33
0.0
0
LINE
10
3800.0
20
3800.0
30
0.0
11
3900.0
21
3900.0
31
0.0
0
LINE
10
3900.0
20
3900.0
30
0.0
11
4000.0
21
4000.0
31
0.0
0
TEXT
10
4100.0
20
4100.0
30
0.0
1
End of DXF Example
40
20.0
0
ENDSEC
0
SECTION
2
OBJECTS
0
ENDSEC
0
EOF

```