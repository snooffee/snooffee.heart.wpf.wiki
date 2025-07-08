### 🧱 1. ✅ Add Required Assembly References

In **Visual Studio**, go to:

**Project > Add Reference > Assemblies > Framework**

✔️ Check these:

* `WindowsFormsIntegration`
* `System.Windows.Forms`

⚠️ If you're targeting .NET Core or .NET 5/6/7+, you must also install the NuGet package:

```bash
Install-Package Microsoft.Windows.Compatibility
```

---

### 🧱 2. ✅ Add Required `xmlns` in XAML

Make sure these are in your `<UserControl>` tag:

```xml
xmlns:wf="clr-namespace:System.Windows.Forms;assembly=System.Windows.Forms"
xmlns:wfi="clr-namespace:System.Windows.Forms.Integration;assembly=WindowsFormsIntegration"
```

---

## `OCC2DView.xaml`
```xaml
<UserControl x:Class="Fw.StaticMenu.DynamicMenuItem.Views.OCC2DView"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006" 
             xmlns:d="http://schemas.microsoft.com/expression/blend/2008" 
             xmlns:local="clr-namespace:Fw.StaticMenu.DynamicMenuItem.Views"
             xmlns:wf="clr-namespace:System.Windows.Forms;assembly=System.Windows.Forms"
xmlns:wfi="clr-namespace:System.Windows.Forms.Integration;assembly=WindowsFormsIntegration"

             mc:Ignorable="d" 
             d:DesignHeight="450" d:DesignWidth="800">

    <UserControl.Resources>
        <Style TargetType="Button">
            <Setter Property="Foreground" Value="White"/>
            <Setter Property="Background" Value="#444"/>
            <Setter Property="Margin" Value="5"/>
            <Setter Property="Padding" Value="10,5"/>
            <Setter Property="Cursor" Value="Hand"/>
            <Setter Property="Template">
                <Setter.Value>
                    <ControlTemplate TargetType="Button">
                        <Border Background="{TemplateBinding Background}" CornerRadius="4">
                            <ContentPresenter HorizontalAlignment="Center" VerticalAlignment="Center"/>
                        </Border>
                    </ControlTemplate>
                </Setter.Value>
            </Setter>
            <Style.Triggers>
                <Trigger Property="IsMouseOver" Value="True">
                    <Setter Property="Background" Value="#666"/>
                </Trigger>
            </Style.Triggers>
        </Style>
    </UserControl.Resources>

    <DockPanel Background="#222">
        <!-- Toolbar Panel -->
        <Border Background="#333" DockPanel.Dock="Top" Padding="10">
            <StackPanel Orientation="Horizontal" HorizontalAlignment="Left">
                <Button Content="Draw Line ✏️" Click="EnableLineMode_Click"
                        Margin="5" Padding="10,5" Foreground="White" Background="#444"/>
                
            </StackPanel>
        </Border>

        <!-- Main Drawing Area -->
        <Grid>
            <!-- Open CASCADE viewer -->
            <wfi:WindowsFormsHost Name="host" />

            <!-- Transparent canvas on top for WPF drawing/mouse -->
            <Canvas Name="InputCanvas"
                    Background="Transparent"
                    MouseLeftButtonDown="Canvas_MouseLeftButtonDown"
                    MouseMove="Canvas_MouseMove"
                    MouseRightButtonDown="Canvas_MouseRightButtonDown"/>
        </Grid>
    </DockPanel>

</UserControl>

```

## `OCC2DView.xaml.cs`
```cs
using System;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Input;
using System.Windows.Interop;
using System.Windows.Shapes;
using System.Windows.Media;
using OCCTProxy;
using Brushes = System.Windows.Media.Brushes;
using Point = System.Windows.Point;
using MouseEventArgs = System.Windows.Input.MouseEventArgs;

namespace Fw.StaticMenu.DynamicMenuItem.Views
{
    public partial class OCC2DView : System.Windows.Controls.UserControl
    {
        private IntPtr myView;
        private IntPtr myContext;

        private bool isLineMode = false;
        private Point? startPt = null;
        private Line previewLine;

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

        private void EnableLineMode_Click(object sender, RoutedEventArgs e)
        {
            isLineMode = true;
            startPt = null;

            if (previewLine != null)
                InputCanvas.Children.Remove(previewLine);
        }

        private void Canvas_MouseLeftButtonDown(object sender, MouseButtonEventArgs e)
        {
            if (!isLineMode) return;

            Point clickPt = e.GetPosition(InputCanvas);

            if (startPt == null)
            {
                // First click: store start point and draw a preview line
                startPt = clickPt;

                previewLine = new Line
                {
                    Stroke = Brushes.Red,
                    StrokeThickness = 2,
                    X1 = clickPt.X,
                    Y1 = clickPt.Y,
                    X2 = clickPt.X,
                    Y2 = clickPt.Y
                };
                InputCanvas.Children.Add(previewLine);
            }
            else
            {
                // Second click: draw to end point in OCCT
                Point endPt = clickPt;

                InputCanvas.Children.Remove(previewLine);
                previewLine = null;

                // Convert both canvas points to OCCT world coordinates
                Point p1 = ConvertCanvasToOCCT(startPt.Value);
                Point p2 = ConvertCanvasToOCCT(endPt);

                OCCWrapper.DrawLine(myContext, p1.X, p1.Y, p2.X, p2.Y);

                startPt = null;
                isLineMode = false;
            }
        }

        private void Canvas_MouseMove(object sender, MouseEventArgs e)
        {
            if (previewLine == null || startPt == null) return;

            Point current = e.GetPosition(InputCanvas);
            previewLine.X2 = current.X;
            previewLine.Y2 = current.Y;
        }

        private void Canvas_MouseRightButtonDown(object sender, MouseButtonEventArgs e)
        {
            // Cancel drawing
            if (previewLine != null)
                InputCanvas.Children.Remove(previewLine);

            previewLine = null;
            startPt = null;
            isLineMode = false;
        }

        /// <summary>
        /// Convert canvas (WPF) coordinates to OCCT coordinates
        /// </summary>
        private Point ConvertCanvasToOCCT(Point canvasPoint)
        {
            // Get position of Canvas relative to host
            GeneralTransform transform = InputCanvas.TransformToVisual(host);
            Point offset = transform.Transform(new Point(0, 0));

            // Adjust canvas coordinates by removing offset from host
            double adjustedX = canvasPoint.X - offset.X;
            double adjustedY = canvasPoint.Y - offset.Y;

            // Flip Y to match OCCT coordinate system (top-down in WPF vs bottom-up in OCCT)
            double flippedY = InputCanvas.ActualHeight - adjustedY;

            return new Point(adjustedX, flippedY);
        }
    }
}

```