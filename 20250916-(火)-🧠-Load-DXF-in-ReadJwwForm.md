### 1. The display space Display2DView.xaml
```xaml
<UserControl x:Class="Fw.Workspace.ShapeDisplay.Views.Display2DView"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006" 
             xmlns:d="http://schemas.microsoft.com/expression/blend/2008" 
             xmlns:local="clr-namespace:Fw.Workspace.ShapeDisplay.Views"
             xmlns:vm="clr-namespace:Fw.Workspace.ShapeDisplay.ViewModels"
             mc:Ignorable="d" 
             d:DesignHeight="450" d:DesignWidth="800">
       
    <Grid>
        <WindowsFormsHost Grid.Row="1" x:Name="aHost" HorizontalAlignment="Stretch" VerticalAlignment="Stretch"/>
    </Grid>
</UserControl>
```
### 2. Code behind Display2DView.xaml.cs
```csharp
private void OnDataContextChanged(object sender, DependencyPropertyChangedEventArgs e)
{
    if (this.DataContext is Display2DDocument viewModel)
    {
        try
        {
            // Attach the WinForms Form to the WPF host
            aHost.Child = viewModel.Display2DViewModel.ReadJwwForm;

            // Ensure the OCCT viewer is created for that form
            if (viewModel.Display2DViewModel.ReadJwwForm.viewer == null)
            {
                // Use the handle of the ReadJwwForm (not the panel in ViewModel)
                var handle = viewModel.Display2DViewModel.ReadJwwForm.Handle;
                var width = viewModel.Display2DViewModel.ReadJwwForm.Width;
                var height = viewModel.Display2DViewModel.ReadJwwForm.Height;

                var v = OCCBridge.ViewerManager.CreateViewer((IntPtr)handle, width, height);
                viewModel.Display2DViewModel.ReadJwwForm.SetViewer(v);
            }
        }
        catch (Exception ex)
        {
            MessageBox.Show(ex.ToString());
        }
    }
}
```

### 3. Setting at Display2DViewModel.cs to load the file
```csharp
private async Task ReadFile()
{
    var filePath = data.CadData.FilePath;

    if (string.IsNullOrEmpty(filePath))
    {
        MessageBox.Show("ファイルパスが指定されていません。", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
        return;
    }

    var ext = System.IO.Path.GetExtension(filePath).ToLower();
    var fileName = System.IO.Path.GetFileName(filePath);
    var fileNameWithoutExt = System.IO.Path.GetFileNameWithoutExtension(filePath);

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

            var reader = new JwwControl.JwwReader();
            try
            {
                // Ensure viewer is created only once
                //if (_readJwwForm.viewer == null)
                //{
                //    var v = CreateViewer((IntPtr)panel.Handle, panel.Width, panel.Height);
                //    _readJwwForm.SetViewer(v);
                //}

                // Use the viewer inside _readJwwForm for DXF drawing
                await _readJwwForm.Load_DXF(filePath);

            }
            finally
            {
                reader.Dispose();
            }
            


        }
        catch (Exception ex)
        {
            Console.WriteLine($"DXF 読込に失敗しました: {ex.Message}", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
        }
    }
    else
    {
        MessageBox.Show("対応していないファイル形式です。", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
    }
}
```
### 4. Setting at ReadJwwForm.Designer.cs
```csharp
#region DXF Helper
EnvViewModel<EnvSousahouhouModel> viewModelSousahouhou;
public ViewerHandle viewer { get; private set; }

public void SetViewer(ViewerHandle viewerHandle)
{
    viewer = viewerHandle;
}

// ----- Parser that returns line & circle lists -----
private (List<(double x1, double y1, double x2, double y2, int color)> lines,
 List<(double cx, double cy, double r, int color)> circles,
 List<(double x, double y, string value, double height, double rotation, int color)> texts)
ParseDxfEntities(string filePath)
{
    var linesList = new List<(double, double, double, double, int)>();
    var circlesList = new List<(double, double, double, int)>();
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

            if (isLine) linesList.Add((x1, y1, x2, y2, color));
            if (isCircle) circlesList.Add((cx, cy, r, color));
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
public async Task Load_DXF(string filePath)
{
    if (string.IsNullOrEmpty(filePath) || !File.Exists(filePath)) return;

    // parse on background thread
    var (linesList, circlesList, textsListRaw) = await Task.Run(() => ParseDxfEntities(filePath));

    // make sure viewer is present
    if (viewer == null || viewer.NativeHandle == IntPtr.Zero) return;

    // Clear existing shapes
    if (viewer?.NativeHandle != IntPtr.Zero)
        ClearAllShapes(viewer.NativeHandle);

    const int batchSize = 5000;

    // Draw lines in batches
    var lineBatch = new List<(double x1, double y1, double x2, double y2, int color)>(batchSize);
    foreach (var line in linesList)
    {
        lineBatch.Add(line);
        if (lineBatch.Count >= batchSize)
        {
            DrawLineBatch(lineBatch);
            lineBatch.Clear();
            await Task.Yield();
        }
    }
    if (lineBatch.Count > 0) DrawLineBatch(lineBatch);

    // 5️⃣ Draw circles in batches
    var circleBatch = new List<(double cx, double cy, double r, int color)>(batchSize);
    foreach (var circle in circlesList)
    {
        circleBatch.Add(circle);
        if (circleBatch.Count >= batchSize)
        {
            DrawCircleBatch(circleBatch);
            circleBatch.Clear();
            await Task.Yield();
        }
    }
    if (circleBatch.Count > 0) DrawCircleBatch(circleBatch);

    // --- Prepare Texts for DrawTextBatch ---
    if (textsListRaw != null && textsListRaw.Count > 0 && viewer?.NativeHandle != IntPtr.Zero)
    {
        int n = textsListRaw.Count;

        double[] x = textsListRaw.Select(t => t.x).ToArray();
        double[] y = textsListRaw.Select(t => t.y).ToArray();
        double[] z = new double[n]; // 2D DXF, Z = 0
        /*************** make sure the source file of DXF was save as UTF-8-BOM **************/
        string[] textVals = textsListRaw.Select(t => t.value ?? "").ToArray();

        // Clamp text height to safe range (OCCT friendly)
        double[] heights = textsListRaw.Select(t => Math.Min(Math.Max(t.height, 4.0), 20.0)).ToArray();
        double[] rotations = textsListRaw.Select(t => t.rotation).ToArray();

        // DXF color index -> RGB (simple mapping)
        var rgbList = textsListRaw.Select(t => AcadColorToRgb(t.color)).ToArray();
        int[] r = rgbList.Select(c => (int)c.r).ToArray();
        int[] g = rgbList.Select(c => (int)c.g).ToArray();
        int[] b = rgbList.Select(c => (int)c.b).ToArray();

        double[] transparency = new double[n]; // opaque

        ShapeDrawer.DrawTextBatch(
            viewer.NativeHandle,
            x, y, z,
            textVals,
            heights,
            rotations,
            r, g, b,
            transparency
        );
    }


    //if (viewer?.ViewPtr != IntPtr.Zero)
    //    FitAll(viewer.ViewPtr);
    // Fit all shapes in view (after drawing everything)
    if (viewer?.ViewPtr != IntPtr.Zero)
    {
        // Make sure FitAll runs on UI thread and after host layout
        await System.Windows.Application.Current.Dispatcher.InvokeAsync(async () =>
        {
            // Resize first (in case host changed)
            ResizeViewer(viewer.NativeHandle, this.Width, this.Height);

            // Fit shapes
            FitAll(viewer.ViewPtr);
            SetShaded(viewer.NativeHandle);

            var title = (string)Application.Current.Resources["str_sousahouhou"];
            viewModelSousahouhou = new EnvViewModel<EnvSousahouhouModel>(title);

            var data = await viewModelSousahouhou.LoadModelAsync((Expression<Func<EnvSousahouhouModel, bool>>)(x => x.Title == title));
            if (data is null) return;

            Attach(this, viewer, data.First());

        });
        
    }

    // 8️⃣ Final info
    MessageBox.Show($"Parsed: {linesList.Count} LINE(s), {circlesList.Count} CIRCLE(s), {textsListRaw.Count} TEXT(s).");
}

private void DrawLineBatch(List<(double x1, double y1, double x2, double y2, int color)> batch)
{
    if (batch == null || batch.Count == 0 || viewer?.ContextPtr == IntPtr.Zero)
        return;

    int n = batch.Count;
    double[] x1Arr = new double[n];
    double[] y1Arr = new double[n];
    double[] z1Arr = new double[n]; // all zero
    double[] x2Arr = new double[n];
    double[] y2Arr = new double[n];
    double[] z2Arr = new double[n]; // all zero
    int[] rArr = new int[n];
    int[] gArr = new int[n];
    int[] bArr = new int[n];
    double[] tArr = new double[n];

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

    ShapeDrawer.DrawLineBatch(viewer.ContextPtr, x1Arr, y1Arr, z1Arr, x2Arr, y2Arr, z2Arr, rArr, gArr, bArr, tArr);
}

private void DrawCircleBatch(List<(double cx, double cy, double r, int color)> batch)
{
    if (batch == null || batch.Count == 0 || viewer?.ContextPtr == IntPtr.Zero)
        return;

    int n = batch.Count;
    double[] xArr = new double[n];
    double[] yArr = new double[n];
    double[] zArr = new double[n]; // all zero
    double[] rArr = new double[n];
    int[] cR = new int[n];
    int[] cG = new int[n];
    int[] cB = new int[n];
    double[] tArr = new double[n];

    for (int i = 0; i < n; i++)
    {
        var item = batch[i];
        xArr[i] = item.cx;
        yArr[i] = item.cy;
        zArr[i] = 0.0; // flatten
        rArr[i] = item.r;

        var rgb = AcadColorToRgb(item.color);
        cR[i] = rgb.r;
        cG[i] = rgb.g;
        cB[i] = rgb.b;
        tArr[i] = 0.0;
    }

    ShapeDrawer.DrawCircleBatch(viewer.ContextPtr, xArr, yArr, zArr, rArr, cR, cG, cB, tArr);
}
#endregion
        
```

### 5. Create another Attach for ShapeDisplay.Forms.ReadJwwForm at MouseInteractionHelper.cs
```csharp
public static void Attach(Fw.Workspace.ShapeDisplay.Forms.ReadJwwForm panel, ViewerHandle viewer, EnvSousahouhouModel model)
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

```
