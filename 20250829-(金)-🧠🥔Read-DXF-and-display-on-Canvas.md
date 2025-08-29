# **Title:** Step-by-Step Tutorial: Displaying DXF Files on WPF Canvas with Zoom, Pan, and Import


## **1️⃣ Create a Canvas View in XAML**

We need a window that has a `Canvas` inside a `ScrollViewer` to display the DXF content.

```xaml
<Window x:Class="Fw.DxfView"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="DXF Viewer" Height="800" Width="1200">
    <ScrollViewer HorizontalScrollBarVisibility="Auto" VerticalScrollBarVisibility="Auto">
        <Canvas x:Name="DxfCanvas"
                Background="White"
                Width="5000"
                Height="5000"
                Loaded="Canvas_Loaded"
                MouseWheel="Canvas_MouseWheel"
                MouseLeftButtonDown="Canvas_MouseLeftButtonDown"
                MouseLeftButtonUp="Canvas_MouseLeftButtonUp"
                MouseMove="Canvas_MouseMove"/>
    </ScrollViewer>
</Window>
```

### **Explanation:**

* `Canvas` – A blank area where we draw shapes like lines, circles, and text.
* `ScrollViewer` – Lets us scroll if the drawing is larger than the window.
* `MouseWheel`, `MouseLeftButtonDown`, etc. – Events for zooming and panning the canvas.

---

## **2️⃣ Handle Mouse Events & Canvas Transformations**

In `DxfView.xaml.cs`:

```csharp
public partial class DxfView : Window
{
    public Canvas TargetCanvas => DxfCanvas;

    private ScaleTransform _scaleTransform = new ScaleTransform(1, 1);
    private TranslateTransform _translateTransform = new TranslateTransform(0, 0);
    private TransformGroup _transformGroup = new TransformGroup();

    private Point _lastMousePosition;
    private bool _isPanning = false;

    public DxfView()
    {
        InitializeComponent();

        // Combine scale and translation for zoom + pan
        _transformGroup.Children.Add(_scaleTransform);
        _transformGroup.Children.Add(_translateTransform);
        DxfCanvas.RenderTransform = _transformGroup;
        DxfCanvas.RenderTransformOrigin = new Point(0, 0);
    }

    private void Canvas_MouseWheel(object sender, MouseWheelEventArgs e)
    {
        const double zoomFactor = 0.1;
        double scale = e.Delta > 0 ? 1 + zoomFactor : 1 - zoomFactor;
        Point mousePos = e.GetPosition(DxfCanvas);

        _scaleTransform.CenterX = mousePos.X;
        _scaleTransform.CenterY = mousePos.Y;
        _scaleTransform.ScaleX *= scale;
        _scaleTransform.ScaleY *= scale;

        e.Handled = true;
    }

    private void Canvas_MouseLeftButtonDown(object sender, MouseButtonEventArgs e)
    {
        _isPanning = true;
        _lastMousePosition = e.GetPosition(this);
        DxfCanvas.CaptureMouse();
    }

    private void Canvas_MouseLeftButtonUp(object sender, MouseButtonEventArgs e)
    {
        _isPanning = false;
        DxfCanvas.ReleaseMouseCapture();
    }

    private void Canvas_MouseMove(object sender, MouseEventArgs e)
    {
        if (_isPanning)
        {
            Point currentPos = e.GetPosition(this);
            Vector delta = currentPos - _lastMousePosition;

            _translateTransform.X += delta.X;
            _translateTransform.Y += delta.Y;

            _lastMousePosition = currentPos;
        }
    }
}
```

### **Explanation:**

* `_scaleTransform` – Zoom in/out.
* `_translateTransform` – Move the canvas (pan).
* `MouseWheel` – Zoom where the mouse pointer is.
* `MouseLeftButtonDown/Up/Move` – Drag to move the canvas.

---

## **3️⃣ Create `ImportDxfData` to Draw DXF**

`ImportDxfData.cs` converts DXF shapes into WPF shapes and draws them on `Canvas`.

```csharp
public class ImportDxfData
{
    private DxfFile ReadData;
    private Canvas TargetCanvas;

    public ImportDxfData(DxfFile dxfFile, Canvas canvas)
    {
        ReadData = dxfFile ?? throw new ArgumentNullException(nameof(dxfFile));
        TargetCanvas = canvas ?? throw new ArgumentNullException(nameof(canvas));

        DrawCanvasDxf();
    }

    private void DrawCanvasDxf()
    {
        TargetCanvas.Children.Clear();

        double minX = double.MaxValue, minY = double.MaxValue;
        double maxX = double.MinValue, maxY = double.MinValue;

        // Compute bounds
        foreach (var line in ReadData.Lines)
        {
            minX = Math.Min(minX, Math.Min(line.StartX, line.EndX));
            minY = Math.Min(minY, Math.Min(line.StartY, line.EndY));
            maxX = Math.Max(maxX, Math.Max(line.StartX, line.EndX));
            maxY = Math.Max(maxY, Math.Max(line.StartY, line.EndY));
        }

        // Scale to fit canvas
        double canvasWidth = TargetCanvas.ActualWidth;
        double canvasHeight = TargetCanvas.ActualHeight;
        double scaleX = canvasWidth / (maxX - minX);
        double scaleY = canvasHeight / (maxY - minY);
        double scale = Math.Min(scaleX, scaleY) * 0.9;

        double offsetX = -minX;
        double offsetY = -minY;

        // Draw lines
        foreach (var line in ReadData.Lines)
        {
            var wpfLine = new Line
            {
                X1 = (line.StartX + offsetX) * scale,
                Y1 = (line.StartY + offsetY) * scale,
                X2 = (line.EndX + offsetX) * scale,
                Y2 = (line.EndY + offsetY) * scale,
                Stroke = Brushes.Black,
                StrokeThickness = 1
            };
            TargetCanvas.Children.Add(wpfLine);
        }
    }
}
```

### **Explanation:**

1. Clear existing canvas (`TargetCanvas.Children.Clear()`).
2. Calculate bounding box of all shapes to fit canvas.
3. Apply scale and offset to fit shapes inside the canvas.
4. Draw WPF shapes (`Line`, `Ellipse`, `Polygon`, `TextBlock`) using DXF data.

---

## **4️⃣ Create `DxfFile` Class**

```csharp
public class DxfFile
{
    public List<LineShapeData> Lines { get; private set; } = new List<LineShapeData>();
    public List<CircleShapeData> Circles { get; private set; } = new List<CircleShapeData>();

    private ulong nextId = 1;

    public DxfFile(string filePath)
    {
        ParseDxf(filePath);
    }

    private void ParseDxf(string filePath)
    {
        using var reader = new StreamReader(filePath);
        string line;
        LineShapeData currentLine = null;
        string type = null;

        while ((line = reader.ReadLine()) != null)
        {
            line = line.Trim();
            if (line == "LINE") { type = "LINE"; currentLine = new LineShapeData(nextId++); continue; }
            if (line == "0" && type == "LINE") { Lines.Add(currentLine); currentLine = null; type = null; continue; }

            if (type == "LINE")
            {
                string value = reader.ReadLine()?.Trim();
                if (value == null) continue;

                switch (line)
                {
                    case "10": currentLine.StartX = double.Parse(value, CultureInfo.InvariantCulture); break;
                    case "20": currentLine.StartY = double.Parse(value, CultureInfo.InvariantCulture); break;
                    case "11": currentLine.EndX = double.Parse(value, CultureInfo.InvariantCulture); break;
                    case "21": currentLine.EndY = double.Parse(value, CultureInfo.InvariantCulture); break;
                }
            }
        }
    }
}
```

### **Explanation:**

* `ParseDxf` reads a DXF file line by line.
* Detects shape type (`LINE`, `CIRCLE`, etc.).
* Adds each shape to a list for later rendering.

---

## **5️⃣ Using DXF Viewer and Import**

```csharp
var dxf = new DxfImporter.DxfFile(filePath);

// 1️⃣ Show canvas and draw DXF
new DxfView().Also(w =>
{
    w.Show();
    w.Dispatcher.InvokeAsync(() => new ImportDxfData(dxf, w.TargetCanvas));
});
```

### **Explanation:**

* `Also` is an extension method:

```csharp
public static class ObjectExtensions
{
    public static T Also<T>(this T obj, Action<T> action)
    {
        action(obj);
        return obj;
    }
}
```

* It allows us to **perform an action immediately after creating an object**.
* Here, we show the window and draw the DXF in one line.

---

### ✅ **Summary**

1. Create a `Window` with a `Canvas` in a `ScrollViewer`.
2. Handle zoom and pan with `MouseWheel` and `MouseMove`.
3. `ImportDxfData` reads DXF shapes and draws them on `Canvas`.
4. `DxfFile` parses DXF files into C# objects.
5. Use `.Also` for clean object creation and immediate setup.

---



# Raw code

1. Create Canvas View
```xaml
<Window x:Class="Fw.DxfView"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="DXF Viewer" Height="800" Width="1200">
    <ScrollViewer HorizontalScrollBarVisibility="Auto" VerticalScrollBarVisibility="Auto">
        <Canvas x:Name="DxfCanvas"
                Background="White"
                Width="5000"
                Height="5000"
                Loaded="Canvas_Loaded"
                MouseWheel="Canvas_MouseWheel"
                MouseLeftButtonDown="Canvas_MouseLeftButtonDown"
                MouseLeftButtonUp="Canvas_MouseLeftButtonUp"
                MouseMove="Canvas_MouseMove"/>
    </ScrollViewer>
</Window>
```

2. Code behind for MouseEvents and DxfCanvas Render
```csharp
using Fw.Workspace.ShapeDisplay.ViewModels;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Input;
using System.Windows.Media;
using MouseEventArgs = System.Windows.Input.MouseEventArgs;
using Point = System.Windows.Point;

namespace Fw
{
    public partial class DxfView : Window
    {
        public Canvas TargetCanvas => DxfCanvas;
        private ScaleTransform _scaleTransform = new ScaleTransform(1, 1);
        private TranslateTransform _translateTransform = new TranslateTransform(0, 0);
        private TransformGroup _transformGroup = new TransformGroup();

        private Point _lastMousePosition;
        private bool _isPanning = false;

        public DxfView()
        {
            InitializeComponent();

            // Combine scale and translation transforms
            _transformGroup.Children.Add(_scaleTransform);
            _transformGroup.Children.Add(_translateTransform);

            DxfCanvas.RenderTransform = _transformGroup;
            DxfCanvas.RenderTransformOrigin = new Point(0, 0);
        }

        private void Canvas_Loaded(object sender, RoutedEventArgs e)
        {

        }

        // --- Zoom ---
        private void Canvas_MouseWheel(object sender, MouseWheelEventArgs e)
        {
            const double zoomFactor = 0.1;
            double scale = e.Delta > 0 ? 1 + zoomFactor : 1 - zoomFactor;

            Point mousePos = e.GetPosition(DxfCanvas);

            // Zoom centered at mouse position
            _scaleTransform.CenterX = mousePos.X;
            _scaleTransform.CenterY = mousePos.Y;
            _scaleTransform.ScaleX *= scale;
            _scaleTransform.ScaleY *= scale;

            e.Handled = true;
        }
        // --- Start Panning ---
        private void Canvas_MouseLeftButtonDown(object sender, MouseButtonEventArgs e)
        {
            _isPanning = true;
            _lastMousePosition = e.GetPosition(this);
            DxfCanvas.CaptureMouse();
        }

        // --- Stop Panning ---
        private void Canvas_MouseLeftButtonUp(object sender, MouseButtonEventArgs e)
        {
            _isPanning = false;
            DxfCanvas.ReleaseMouseCapture();
        }
        // --- Perform Panning ---
        private void Canvas_MouseMove(object sender, MouseEventArgs e)
        {
            if (_isPanning)
            {
                Point currentPos = e.GetPosition(this);
                Vector delta = currentPos - _lastMousePosition;

                _translateTransform.X += delta.X;
                _translateTransform.Y += delta.Y;

                _lastMousePosition = currentPos;
            }
        }
    }
}

```

3. Create `ImportDxfData.cs`
```csharp
using Fw.Data;
using Fw.Data.Shape;
using Fw.Workspace.ShapeDisplay.Forms;
using System;
using System.Linq;
using System.Text;
using System.Windows.Controls;
using System.Windows.Shapes;
using static DxfImporter;
using Brushes = System.Windows.Media.Brushes;
using Fw.CADDrawing;


namespace Fw.DxfFiles
{
    public class ImportDxfData
    {
        private DxfFile ReadData;
        private Canvas TargetCanvas;

        FwData ImportData;
        ReadJwwForm ReadForm;

        /// <summary>
        /// Creates a new ImportDxfData instance and immediately draws the DXF file on the Canvas.
        /// </summary>
        /// <param name="dxfFile">DXF file data</param>
        /// <param name="canvas">Target WPF Canvas to draw shapes on</param>
        public ImportDxfData(DxfFile dxfFile, Canvas canvas)
        {
            ReadData = dxfFile ?? throw new ArgumentNullException(nameof(dxfFile));
            
            TargetCanvas = canvas ?? throw new ArgumentNullException(nameof(canvas));

            DrawCanvasDxf();
        }

        public ImportDxfData(DxfFile dxfFile, FwData fwData, ReadJwwForm readform)
        {
            ReadData = dxfFile ?? throw new ArgumentNullException(nameof(dxfFile));

            ImportData = fwData;
            ReadForm = readform;
            ReadForm.OCControl.ClearObject();  // Clear existing drawing

            // Reset previous shape data
            ImportData.CadData.ReadShapeData = new ShapeModels();

            DrawDxf();
        }

        private void DrawCanvasDxf()
        {
            if (TargetCanvas.ActualWidth == 0 || TargetCanvas.ActualHeight == 0)
            {
                TargetCanvas.Measure(new System.Windows.Size(double.PositiveInfinity, double.PositiveInfinity));
                TargetCanvas.Arrange(new System.Windows.Rect(0, 0, TargetCanvas.Width, TargetCanvas.Height));
            }

            TargetCanvas.Children.Clear();

            // 1️⃣ Compute bounding box of all shapes
            double minX = double.MaxValue, minY = double.MaxValue;
            double maxX = double.MinValue, maxY = double.MinValue;

            // Lines
            foreach (var line in ReadData.Lines)
            {
                minX = Math.Min(minX, Math.Min(line.StartX, line.EndX));
                minY = Math.Min(minY, Math.Min(line.StartY, line.EndY));
                maxX = Math.Max(maxX, Math.Max(line.StartX, line.EndX));
                maxY = Math.Max(maxY, Math.Max(line.StartY, line.EndY));
            }

            // Circles
            foreach (var circle in ReadData.Circles)
            {
                minX = Math.Min(minX, circle.CenterX - circle.Radius);
                minY = Math.Min(minY, circle.CenterY - circle.Radius);
                maxX = Math.Max(maxX, circle.CenterX + circle.Radius);
                maxY = Math.Max(maxY, circle.CenterY + circle.Radius);
            }

            // Solids
            foreach (var solid in ReadData.Solids)
            {
                var xs = new[] { solid.X1, solid.X2, solid.X3, solid.X4 };
                var ys = new[] { solid.Y1, solid.Y2, solid.Y3, solid.Y4 };
                minX = Math.Min(minX, xs.Min());
                minY = Math.Min(minY, ys.Min());
                maxX = Math.Max(maxX, xs.Max());
                maxY = Math.Max(maxY, ys.Max());
            }

            // Points
            foreach (var pt in ReadData.Points)
            {
                minX = Math.Min(minX, pt.X);
                minY = Math.Min(minY, pt.Y);
                maxX = Math.Max(maxX, pt.X);
                maxY = Math.Max(maxY, pt.Y);
            }

            // Texts
            foreach (var text in ReadData.Texts)
            {
                minX = Math.Min(minX, text.X);
                minY = Math.Min(minY, text.Y);
                maxX = Math.Max(maxX, text.X);
                maxY = Math.Max(maxY, text.Y);
            }

            // 2️⃣ Compute scale
            double canvasWidth = TargetCanvas.ActualWidth > 0 ? TargetCanvas.ActualWidth : TargetCanvas.Width;
            double canvasHeight = TargetCanvas.ActualHeight > 0 ? TargetCanvas.ActualHeight : TargetCanvas.Height;

            double scaleX = canvasWidth / (maxX - minX);
            double scaleY = canvasHeight / (maxY - minY);
            double scale = Math.Min(scaleX, scaleY) * 0.9; // Add 10% margin

            double offsetX = -minX;
            double offsetY = -minY;

            // 3️⃣ Draw Lines
            foreach (var line in ReadData.Lines)
            {
                var wpfLine = new Line
                {
                    X1 = (line.StartX + offsetX) * scale,
                    Y1 = (line.StartY + offsetY) * scale,
                    X2 = (line.EndX + offsetX) * scale,
                    Y2 = (line.EndY + offsetY) * scale,
                    Stroke = Brushes.Black,
                    StrokeThickness = 1
                };
                TargetCanvas.Children.Add(wpfLine);
            }

            // 4️⃣ Draw Circles
            foreach (var circle in ReadData.Circles)
            {
                var wpfEllipse = new Ellipse
                {
                    Width = circle.Radius * 2 * scale,
                    Height = circle.Radius * 2 * scale,
                    Stroke = Brushes.Blue,
                    StrokeThickness = 1
                };
                Canvas.SetLeft(wpfEllipse, (circle.CenterX + offsetX - circle.Radius) * scale);
                Canvas.SetTop(wpfEllipse, (circle.CenterY + offsetY - circle.Radius) * scale);
                TargetCanvas.Children.Add(wpfEllipse);
            }

            // 5️⃣ Draw Solids
            foreach (var solid in ReadData.Solids)
            {
                var poly = new Polygon
                {
                    Stroke = Brushes.Green,
                    Fill = Brushes.LightGreen,
                    StrokeThickness = 1,
                    Points = new System.Windows.Media.PointCollection
                    {
                        new System.Windows.Point((solid.X1 + offsetX) * scale, (solid.Y1 + offsetY) * scale),
                        new System.Windows.Point((solid.X2 + offsetX) * scale, (solid.Y2 + offsetY) * scale),
                        new System.Windows.Point((solid.X3 + offsetX) * scale, (solid.Y3 + offsetY) * scale),
                        new System.Windows.Point((solid.X4 + offsetX) * scale, (solid.Y4 + offsetY) * scale)
                    }
                };
                TargetCanvas.Children.Add(poly);
            }

            // 6️⃣ Draw Points
            foreach (var pt in ReadData.Points)
            {
                var wpfEllipse = new Ellipse
                {
                    Width = 3,
                    Height = 3,
                    Fill = Brushes.Red
                };
                Canvas.SetLeft(wpfEllipse, (pt.X + offsetX) * scale - 1.5);
                Canvas.SetTop(wpfEllipse, (pt.Y + offsetY) * scale - 1.5);
                TargetCanvas.Children.Add(wpfEllipse);
            }
            Encoding.RegisterProvider(CodePagesEncodingProvider.Instance);
            // 7️⃣ Draw Texts
            foreach (var text in ReadData.Texts)
            {
                // If text.Value is already a string but garbled, you may need to convert:
                // For example, if DXF stores Shift-JIS bytes
                string correctText = Encoding.GetEncoding("shift_jis").GetString(Encoding.Default.GetBytes(text.Value));

                var wpfText = new TextBlock
                {
                    Text = correctText,
                    FontSize = text.Height * scale,   // Apply scale here too
                    Foreground = Brushes.Black,
                    RenderTransform = new System.Windows.Media.RotateTransform(text.Rotation, 0, 0)
                };

                Canvas.SetLeft(wpfText, (text.X + offsetX) * scale);
                Canvas.SetTop(wpfText, (text.Y + offsetY) * scale );

                TargetCanvas.Children.Add(wpfText);
            }
        }

        private void DrawDxf()
        {

            // 1️⃣ Compute bounding box of all shapes
            double minX = double.MaxValue, minY = double.MaxValue;
            double maxX = double.MinValue, maxY = double.MinValue;

            // Lines
            foreach (var line in ReadData.Lines)
            {
                minX = Math.Min(minX, Math.Min(line.StartX, line.EndX));
                minY = Math.Min(minY, Math.Min(line.StartY, line.EndY));
                maxX = Math.Max(maxX, Math.Max(line.StartX, line.EndX));
                maxY = Math.Max(maxY, Math.Max(line.StartY, line.EndY));
            }

            // Circles
            foreach (var circle in ReadData.Circles)
            {
                minX = Math.Min(minX, circle.CenterX - circle.Radius);
                minY = Math.Min(minY, circle.CenterY - circle.Radius);
                maxX = Math.Max(maxX, circle.CenterX + circle.Radius);
                maxY = Math.Max(maxY, circle.CenterY + circle.Radius);
            }

            // Solids
            foreach (var solid in ReadData.Solids)
            {
                var xs = new[] { solid.X1, solid.X2, solid.X3, solid.X4 };
                var ys = new[] { solid.Y1, solid.Y2, solid.Y3, solid.Y4 };
                minX = Math.Min(minX, xs.Min());
                minY = Math.Min(minY, ys.Min());
                maxX = Math.Max(maxX, xs.Max());
                maxY = Math.Max(maxY, ys.Max());
            }

            // Points
            foreach (var pt in ReadData.Points)
            {
                minX = Math.Min(minX, pt.X);
                minY = Math.Min(minY, pt.Y);
                maxX = Math.Max(maxX, pt.X);
                maxY = Math.Max(maxY, pt.Y);
            }

            // Texts
            foreach (var text in ReadData.Texts)
            {
                minX = Math.Min(minX, text.X);
                minY = Math.Min(minY, text.Y);
                maxX = Math.Max(maxX, text.X);
                maxY = Math.Max(maxY, text.Y);
            }

            // 2️⃣ Compute scale
            double scale = 0.01;

            double offsetX = -minX;
            double offsetY = -minY;


            ulong idCounter = 1;
            uint addObjects = 0;

            // 3️⃣ Draw Lines
            foreach (var line in ReadData.Lines)
            {
                var shapeLine = new ShapeLine(idCounter++)
                {
                    Start_x = (line.StartX + offsetX) * scale,
                    Start_y = (line.StartY + offsetY) * scale,
                    End_x = (line.EndX + offsetX) * scale,
                    End_y = (line.EndY + offsetY) * scale,
                };
                ImportData.CadData.ReadShapeData.JwwShapeAdd(shapeLine);
                addObjects++;

            }

            // 4️⃣ Draw Circles
            foreach (var circle in ReadData.Circles)
            {
                var shapeCircle = new ShapeCircle(idCounter++)
                {
                    Start_x = circle.CenterX,
                    Start_y = circle.CenterY,
                    Start_z = 0,
                    Hankei = circle.Radius,
                    RadKaishiKaku = 0,
                    RadEndKaku = 2 * Math.PI,
                    ZenEnFlg = 1,    // full circle
                    Width = 0,
                    Pattern = 0
                };

                ImportData.CadData.ReadShapeData.JwwShapeAdd(shapeCircle);
                addObjects++;
            }

            // 5️⃣ Draw Solids
            foreach (var solid in ReadData.Solids)
            {

            }

            // 6️⃣ Draw Points
            foreach (var pt in ReadData.Points)
            {

            }

            // 7️⃣ Draw Texts
            foreach (var text in ReadData.Texts)
            {
                
            }

            // Update bounds + dictionary
            ReadForm.SetBounds();
            ReadForm.CreateShapeDictionary();

            // Create drawing and refresh view
            Drawing drawing = new Drawing(ImportData.CadData.ReadShapeData, ReadForm.OCControl);
            ReadForm.OCControl.ObjectViewAsync(addObjects);

        }
    }
}

```

4. Create `DxfFile Class`
```csharp
using Fw.Data.Shape;
using Fw.Data.Shape.Fw.Data.Shape;
using System;
using System.Collections.Generic;
using System.Globalization;
using System.IO;

public static class DxfImporter
{
    public class DxfFile
    {
        public List<LineShapeData> Lines { get; private set; } = new List<LineShapeData>();
        public List<CircleShapeData> Circles { get; private set; } = new List<CircleShapeData>();

        public List<SolidShapeData> Solids { get; private set; } = new List<SolidShapeData>();
        public List<PointShapeData> Points { get; private set; } = new List<PointShapeData>();
        public List<TextShapeData> Texts { get; private set; } = new List<TextShapeData>();

        private ulong nextId = 1;

        public DxfFile(string filePath)
        {
            ParseDxf(filePath);
        }

        private void ParseDxf(string filePath)
        {
            using var reader = new StreamReader(filePath);
            string line;

            LineShapeData currentLine = null;
            CircleShapeData currentCircle = null;
            SolidShapeData currentSolid = null;
            PointShapeData currentPoint = null;
            TextShapeData currentText = null;
            string type = null;

            while ((line = reader.ReadLine()) != null)
            {
                line = line.Trim();  // important!

                // Detect new entity
                if (line == "LINE") { type = "LINE"; currentLine = new LineShapeData(nextId++); continue; }
                if (line == "CIRCLE") { type = "CIRCLE"; currentCircle = new CircleShapeData(nextId++); continue; }
                if (line == "SOLID") { type = "SOLID"; currentSolid = new SolidShapeData(nextId++); continue; }
                if (line == "POINT") { type = "POINT"; currentPoint = new PointShapeData(nextId++); continue; }
                if (line == "TEXT") { type = "TEXT"; currentText = new TextShapeData(nextId++); continue; }
                if (line == "ENDSEC" || line == "EOF") { type = null; continue; }

                if (type == null) continue; // skip non-entity lines

                // Read code/value pair
                string code = line;
                string value = reader.ReadLine()?.Trim();
                if (value == null) continue;

                switch (type)
                {
                    case "LINE":
                        if (code == "10") currentLine.StartX = double.Parse(value, CultureInfo.InvariantCulture);
                        else if (code == "20") currentLine.StartY = double.Parse(value, CultureInfo.InvariantCulture);
                        else if (code == "11") currentLine.EndX = double.Parse(value, CultureInfo.InvariantCulture);
                        else if (code == "21") currentLine.EndY = double.Parse(value, CultureInfo.InvariantCulture);
                        else if (code == "0") { Lines.Add(currentLine); currentLine = null; type = null; }
                        break;

                    case "POINT":
                        if (code == "10") currentPoint.X = double.Parse(value, CultureInfo.InvariantCulture);
                        else if (code == "20") currentPoint.Y = double.Parse(value, CultureInfo.InvariantCulture);
                        else if (code == "0") { Points.Add(currentPoint); currentPoint = null; type = null; }
                        break;

                    case "TEXT":
                        if (code == "10") currentText.X = double.Parse(value, CultureInfo.InvariantCulture);
                        else if (code == "20") currentText.Y = double.Parse(value, CultureInfo.InvariantCulture);
                        else if (code == "1") currentText.Value = value;
                        else if (code == "40") currentText.Height = double.Parse(value, CultureInfo.InvariantCulture);
                        else if (code == "50") currentText.Rotation = double.Parse(value, CultureInfo.InvariantCulture);
                        else if (code == "0") { Texts.Add(currentText); currentText = null; type = null; }
                        break;

                    case "CIRCLE":
                        if (code == "10") currentCircle.CenterX = double.Parse(value, CultureInfo.InvariantCulture);
                        else if (code == "20") currentCircle.CenterY = double.Parse(value, CultureInfo.InvariantCulture);
                        else if (code == "40") currentCircle.Radius = double.Parse(value, CultureInfo.InvariantCulture);
                        else if (code == "0") { Circles.Add(currentCircle); currentCircle = null; type = null; }
                        break;

                    case "SOLID":
                        if (code == "10") currentSolid.X1 = double.Parse(value, CultureInfo.InvariantCulture);
                        else if (code == "20") currentSolid.Y1 = double.Parse(value, CultureInfo.InvariantCulture);
                        else if (code == "11") currentSolid.X2 = double.Parse(value, CultureInfo.InvariantCulture);
                        else if (code == "21") currentSolid.Y2 = double.Parse(value, CultureInfo.InvariantCulture);
                        else if (code == "12") currentSolid.X3 = double.Parse(value, CultureInfo.InvariantCulture);
                        else if (code == "22") currentSolid.Y3 = double.Parse(value, CultureInfo.InvariantCulture);
                        else if (code == "13") currentSolid.X4 = double.Parse(value, CultureInfo.InvariantCulture);
                        else if (code == "23") currentSolid.Y4 = double.Parse(value, CultureInfo.InvariantCulture);
                        else if (code == "0") { Solids.Add(currentSolid); currentSolid = null; type = null; }
                        break;
                }
            }
        }


    }

    [Serializable]
    public class SolidShapeData : ShapeData
    {
        public SolidShapeData(ulong id) : base(id) { }
        public double X1, Y1, X2, Y2, X3, Y3, X4, Y4;

        public override ShapeType GetShapeType() => ShapeType.Solid;
    }

    [Serializable]
    public class PointShapeData : ShapeData
    {
        public PointShapeData(ulong id) : base(id) { }
        public double X, Y;

        public override ShapeType GetShapeType() => ShapeType.Point;
    }

    [Serializable]
    public class TextShapeData : ShapeData
    {
        public TextShapeData(ulong id) : base(id) { }
        public double X, Y;
        public string Value = string.Empty;
        public double Height;
        public double Rotation;

        public override ShapeType GetShapeType() => ShapeType.String;
    }
}

```

5. Usage

```csharp
private void ReadFile()
{
    var filePath = data.CadData.FilePath;

    if (string.IsNullOrEmpty(filePath))
    {
        MessageBox.Show("ファイルパスが指定されていません。", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
        return;
    }

    var ext = System.IO.Path.GetExtension(filePath).ToLower();

    if (ext == ".jww")
    {
        // JWW ファイルの読み込み
        var reader = new JwwControl.JwwReader();
        try
        {
            reader.Read(filePath, (r) => ReadFileView(r));
        }
        finally
        {
            reader.Dispose();
        }
    }
    else if (ext == ".dxf")
    {
        try
        {
            if (!File.Exists(filePath))
            {
                MessageBox.Show("DXF file does not exist: " + filePath);
                return;
            }

            // Read the DXF
            var dxf = new DxfImporter.DxfFile(filePath);

            /******** Draw with Canvas *********/
            new DxfView().Run(w => { w.Show(); w.Dispatcher.InvokeAsync(() => new ImportDxfData(dxf, w.TargetCanvas)); });

            /******* Draw with OCC ***********/
            new ImportDxfData(dxf, data, _readJwwForm);

        }
        catch (Exception ex)
        {
            MessageBox.Show($"DXF 読込に失敗しました: {ex.Message}", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
        }
    }
    else
    {
        MessageBox.Show("対応していないファイル形式です。", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
    }
}
```