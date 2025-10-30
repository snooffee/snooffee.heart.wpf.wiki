# Project file setting `<UseWindowsForms>true</UseWindowsForms>`
```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net8.0-windows</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <UseWPF>true</UseWPF>
    <UseWindowsForms>true</UseWindowsForms>
  </PropertyGroup>

</Project>
```

# MainWindow.xaml
```xaml
<Window x:Class="WpfApp1_Test.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:local="clr-namespace:WpfApp1_Test"
        mc:Ignorable="d"
        Title="MainWindow" Height="450" Width="800">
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
            <TextBox x:Name="TxtWidth" Text="30"/>
            <TextBlock Text="Height (Y)" />
            <TextBox x:Name="TxtHeight" Text="30"/>
            <TextBlock Text="Depth (Z)" />
            <TextBox x:Name="TxtDepth" Text="30"/>
            <TextBlock Text="Box Color (hex format)" />
            <TextBox x:Name="TxtBoxColor" Text="#FF0000"/>
            <TextBlock Text="Transparency (0-1)" />
            <TextBox x:Name="TxtTransparency" Text="0"/>
            <TextBlock Text="Edge Thickness" />
            <TextBox x:Name="TxtEdgeThickness" Text="1"/>
            <TextBlock Text="Edge Color (hex format)" />
            <TextBox x:Name="TxtEdgeColor" Text="#AAA999"/>
            <!-- Wireframe & Shaded Buttons -->
            <StackPanel Orientation="Horizontal" Background="Transparent" HorizontalAlignment="Center" VerticalAlignment="Top" Margin="5,5,5,5">
                <Button x:Name="BtnWireframe" Content="Wireframe" Width="90" Margin="5"/>
                <Button x:Name="BtnShaded" Content="Shaded" Width="90" Margin="5"/>
            </StackPanel>
            <StackPanel Orientation="Horizontal" Background="Transparent" HorizontalAlignment="Center" VerticalAlignment="Top" Margin="5,5,5,5">
                <Button x:Name="AutoRotate" Content="Rotate" Click="StartAutoRotate" Width="90" Margin="5"/>
                <Button x:Name="StopRotate" Content="Stop" Click="StopAutoRotate" Width="90" Margin="5"/>
            </StackPanel>
            <StackPanel Orientation="Horizontal" Background="Transparent"
    HorizontalAlignment="Center" VerticalAlignment="Top" Margin="5,5,5,5">
                <Button x:Name="DrawBox" Content="Box" Click="Draw_Box" Width="60" Margin="3"/>
            </StackPanel>
            <StackPanel Orientation="Horizontal" Background="Transparent" HorizontalAlignment="Center" VerticalAlignment="Top" Margin="5,5,5,5">
                <Button x:Name="ReadFile" Content="ReadFile" Click="Read_File" Width="90" Margin="5"/>
            </StackPanel>
        </StackPanel>

        <!-- WinForms OCC viewer -->
        <WindowsFormsHost Grid.Column="1" x:Name="OcHost" HorizontalAlignment="Stretch" VerticalAlignment="Stretch"/>
    </Grid>
</Window>

```

---

# MainWindow.xaml.cs
```csharp
using System.Globalization;
using System.IO;
using System.Windows;
using MessageBox = System.Windows.MessageBox;

namespace WpfApp1_Test
{
    /// <summary>
    /// Interaction logic for MainWindow.xaml
    /// </summary>
    public partial class MainWindow : Window
    {
        public MainWindow()
        {
            InitializeComponent();
        }

        private void UpdateBoxFromUI()
        {
            //if (viewer == null || viewer.ContextPtr == IntPtr.Zero) return;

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

                //FitAll(viewer.ViewPtr);
                //SetShaded(viewer.ContextPtr);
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
        //private ViewerHandle viewer3D;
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
            //if (viewer == null || viewer.ContextPtr == IntPtr.Zero) return;

            //DisposeViewer(ref viewer3D, ref isDisposing3D, OcHost.Child as Panel);

            var panel = CreateWinFormsPanel();
            OcHost.Child = panel;

            // Initialize viewer
            //viewer3D = CreateViewer((IntPtr)panel.Handle, panel.Width, panel.Height, panel);
            //SetBackgroundColor(viewer3D.ViewPtr, 0, 0, 0);

           // if (viewer3D == null || viewer3D.NativeHandle == IntPtr.Zero)
            //    return;

            // Draw initial box safely
            //UpdateBoxFromUI(viewer3D);

            // Mouse interaction
            //SetupMouseInteractions(panel, viewer3D);

            // Safe redraw timer
            //StartRedrawTimer3D(viewer3D);

            // Resize handling
            //SetupResizeHandler(panel, viewer3D);

            //ShapeDrawer.ActivateFaceSelection(viewer3D.NativeHandle);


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

            //ShapeDrawer.ActivateFaceSelection(viewer3D.NativeHandle);

        }
        

        private (List<(double x1, double y1, double x2, double y2, int color, string linetype)> lines,
         List<(double cx, double cy, double r, int color, string linetype)> circles,
         List<(double x, double y, string value, double height, double rotation, int color)> texts)
        ParseDxfEntities(string filePath)
        {
            var linesList = new List<(double, double, double, double, int, string)>();
            var circlesList = new List<(double, double, double, int, string)>();
            var textsList = new List<(double, double, string, double, double, int)>();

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
                    double tx = 0, ty = 0, height = 0, rotation = 0;
                    string textValue = "";
                    int color = 7;
                    string linetype = "CONTINUOUS"; // DXFデフォルト線種

                    bool isLine = entity == "LINE";
                    bool isCircle = entity == "CIRCLE";
                    bool isText = entity == "TEXT";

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
                                case "6": linetype = v; break; // DXFの線種コード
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
                        else if (isText)
                        {
                            switch (c)
                            {
                                case "10": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out tx); break;
                                case "20": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out ty); break;
                                case "1": textValue = v; break;
                                case "40": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out height); break;
                                case "50": double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out rotation); break;
                                case "62": int.TryParse(v, out color); break;
                            }
                        }
                    }

                    if (isLine) linesList.Add((x1, y1, x2, y2, color, linetype));
                    if (isCircle) circlesList.Add((cx, cy, r, color, linetype));
                    if (isText) textsList.Add((tx, ty, textValue, height, rotation, color));
                }
            }

            return (linesList, circlesList, textsList);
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

            // 2️⃣ Parse DXF entities in background
            var (linesList, circlesList, textsListRaw) = await Task.Run(() => ParseDxfEntities(filePath));

            // 3️⃣ Clear existing shapes
            //if (viewer?.NativeHandle != IntPtr.Zero)
            //    ClearAllShapes(viewer.NativeHandle);

            const int batchSize = 5000;

            // 4️⃣ Draw lines in batches
            var lineBatch = new List<(double x1, double y1, double x2, double y2, int color, string lineType)>(batchSize);
            foreach (var line in linesList)
            {
                lineBatch.Add(line);
                if (lineBatch.Count >= batchSize)
                {
                    //DrawLineBatch(lineBatch);
                    lineBatch.Clear();
                    await Task.Yield();
                }
            }
            //if (lineBatch.Count > 0) DrawLineBatch(lineBatch);

            // 5️⃣ Draw circles in batches
            var circleBatch = new List<(double cx, double cy, double r, int color, string lineType)>(batchSize);
            foreach (var circle in circlesList)
            {
                circleBatch.Add(circle);
                if (circleBatch.Count >= batchSize)
                {
                    //DrawCircleBatch(circleBatch);
                    circleBatch.Clear();
                    await Task.Yield();
                }
            }
            //if (circleBatch.Count > 0) DrawCircleBatch(circleBatch);

            /* --- Prepare Texts for DrawTextBatch ---
            if (textsListRaw != null && textsListRaw.Count > 0 && viewer?.NativeHandle != IntPtr.Zero)
            {
                int n = textsListRaw.Count;

                double[] x = textsListRaw.Select(t => t.x).ToArray();
                double[] y = textsListRaw.Select(t => t.y).ToArray();
                double[] z = new double[n]; // 2D DXF, Z = 0

                //string[] textVals = textsListRaw.Select(t =>
                //{
                //    if (string.IsNullOrEmpty(t.value)) return "";
                //    byte[] bytes = Encoding.Default.GetBytes(t.value);
                //    return Encoding.GetEncoding("shift_jis").GetString(bytes);
                //}).ToArray();

                string[] textVals = textsListRaw.Select(t => t.value ?? "").ToArray();

                // Clamp text height to safe range (OCCT friendly)
                double[] heights = textsListRaw.Select(t => t.height).ToArray();
                double[] rotations = textsListRaw.Select(t => t.rotation).ToArray();

                // Default width factor = 1.0
                double[] widthFactors = Enumerable.Repeat(1.0, n).ToArray();

                // DXF color index -> RGB (simple mapping)
                var rgbList = textsListRaw.Select(t => AcadColorToRgb(t.color)).ToArray();
                int[] r = rgbList.Select(c => (int)c.r).ToArray();
                int[] g = rgbList.Select(c => (int)c.g).ToArray();
                int[] b = rgbList.Select(c => (int)c.b).ToArray();

                double[] transparency = new double[n]; // opaque

                //DrawTextBatch(
                //    viewer.NativeHandle,
                //    x, y, z,
                //    textVals,
                //    heights,
                //    rotations,
                //    widthFactors,
                //    r, g, b,
                //    transparency,
                //    1.0 // scene scale
                //);
            }
            */

            // 7️⃣ Fit all shapes in view
            //if (viewer?.ViewPtr != IntPtr.Zero)
            //    FitAll(viewer.ViewPtr);

            // 8️⃣ Final info
            MessageBox.Show($"Parsed: {linesList.Count} LINE(s), {circlesList.Count} CIRCLE(s), {textsListRaw.Count} TEXT(s).");
        }
    }
}
``` 