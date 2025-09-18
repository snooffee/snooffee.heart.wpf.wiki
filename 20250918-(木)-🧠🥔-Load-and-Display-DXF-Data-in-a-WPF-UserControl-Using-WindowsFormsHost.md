
### 🗂 Project Structure

You’ll have:

* **`Display2DView.xaml`** – your WPF `UserControl` hosting the viewer
* **`Display2DView.xaml.cs`** – code-behind to set up the host and react to data changes
* **`Display2DViewModel`** – provides the file path & holds instances of the forms
* **`ReadDxfForm`** – a Windows Forms control with a `Panel` that contains the OCCT viewer

---

### 1️⃣ Create the WPF `UserControl`

```xml
<!-- Display2DView.xaml -->
<UserControl x:Class="Fw.Workspace.ShapeDisplay.Views.Display2DView"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             mc:Ignorable="d"
             d:DesignHeight="450" d:DesignWidth="800">

    <Grid>
        <!-- WindowsFormsHost hosts the WinForms Panel -->
        <WindowsFormsHost x:Name="aHost"
                          HorizontalAlignment="Stretch"
                          VerticalAlignment="Stretch"/>
    </Grid>
</UserControl>
```

This will be the container for your WinForms panel.

---

### 2️⃣ Code-behind for `Display2DView.xaml`

Hook into the DataContext and set the child of `WindowsFormsHost` based on the file type:

```csharp
// Display2DView.xaml.cs
using System;
using System.IO;
using System.Threading.Tasks;
using System.Windows;
using System.Windows.Controls;

namespace Fw.Workspace.ShapeDisplay.Views
{
    public partial class Display2DView : UserControl
    {
        public Display2DView()
        {
            InitializeComponent();
            DataContextChanged += OnDataContextChanged;
        }

        private async void OnDataContextChanged(object sender, DependencyPropertyChangedEventArgs e)
        {
            if (DataContext is Display2DDocument viewModel)
            {
                var filePath = viewModel.Display2DViewModel.data.CadData.FilePath;
                if (string.IsNullOrEmpty(filePath)) return;

                string ext = Path.GetExtension(filePath).ToLowerInvariant();

                if (ext == ".jww")
                {
                    // directly assign the JWW form
                    aHost.Child = viewModel.Display2DViewModel.ReadJwwForm;
                }
                else if (ext == ".dxf")
                {
                    var dxfForm = viewModel.Display2DViewModel.ReadDxfForm;

                    // assign the WinForms Panel as the host child
                    aHost.Child = dxfForm.HostPanel;

                    // initialize OCCT viewer
                    dxfForm.InitializeViewer();
                }

                await ReadFile(viewModel);
            }
        }

        private async Task ReadFile(Display2DDocument viewModel)
        {
            var filePath = viewModel.Display2DViewModel.data.CadData.FilePath;
            if (string.IsNullOrEmpty(filePath))
            {
                MessageBox.Show("File path is empty.", "Error");
                return;
            }

            var ext = Path.GetExtension(filePath).ToLowerInvariant();
            if (ext == ".dxf")
            {
                await viewModel.Display2DViewModel.ReadDxfForm.Load_DXF(filePath);
            }
            // JWW reading stays as before...
        }
    }
}
```

---

### 3️⃣ Create the `ReadDxfForm` class (WinForms side)

This class exposes a `Panel` you can host in the `WindowsFormsHost`:

```csharp
// ReadDxfForm.cs
using System;
using System.IO;
using System.Threading.Tasks;
using System.Windows.Forms;
using OCCBridge;

namespace Fw.Workspace.ShapeDisplay.Forms
{
    public class ReadDxfForm
    {
        public Panel HostPanel { get; }
        public ViewerHandle Viewer { get; private set; }

        public ReadDxfForm(FwData data, MainWindowViewModel vm)
        {
            HostPanel = new Panel
            {
                Dock = DockStyle.Fill,
                BorderStyle = BorderStyle.None
            };

            // Create viewer once handle is ready
            HostPanel.HandleCreated += (s, e) => InitializeViewer();
        }

        public void InitializeViewer()
        {
            if (Viewer != null) return; // already created

            var handle = HostPanel.Handle;
            var width = Math.Max(HostPanel.Width, 1);
            var height = Math.Max(HostPanel.Height, 1);

            Viewer = ViewerManager.CreateViewer(handle, width, height);
        }

        public async Task Load_DXF(string filePath)
        {
            if (Viewer == null) return;
            if (string.IsNullOrEmpty(filePath) || !File.Exists(filePath)) return;

            // parse DXF and draw shapes here
            // e.g. ClearAllShapes(Viewer.NativeHandle); then draw lines/circles/texts
        }

        // …include your DXF parsing and drawing methods here (DrawLineBatch, DrawCircleBatch, etc.)
    }
}
```

This mirrors the code you posted: the `HostPanel` is a normal WinForms panel, which is embedded into WPF. Once the panel’s handle exists, you create the OCCT viewer inside it.

---

### 4️⃣ Bind Everything in the ViewModel

In your `Display2DViewModel` constructor:

```csharp
public Display2DViewModel(FwData data, MainWindowViewModel mainWindowViewModel)
{
    this.data = data ?? new FwData();

    ReadJwwForm = new ReadJwwForm(this.data, mainWindowViewModel);
    ReadDxfForm = new ReadDxfForm(this.data, mainWindowViewModel);
}
```

Now the view model always has a `ReadDxfForm` instance ready to be hosted.

---

### 5️⃣ Run

* When you set the `DataContext` of `Display2DView` to a `Display2DDocument`, the code-behind will automatically:

  1. Look at the file path.
  2. Assign either the JWW form or the DXF host panel to `aHost.Child`.
  3. Call `Load_DXF(filePath)` to read and draw DXF contents.

You should then see your DXF shapes inside the `WindowsFormsHost`.

---


### 1️⃣ What we’re trying to achieve

You have a WPF `UserControl` with a `<WindowsFormsHost x:Name="aHost"/>`.
You want to show a DXF viewer (OCCT/OpenCascade) inside that `WindowsFormsHost`.
Your DXF viewer is implemented inside a WinForms-based class `ReadDxfForm`.

So you want:

* WPF → `WindowsFormsHost` → WinForms control → OCCT viewer

---

### 2️⃣ Why `aHost.Child = viewModel.Display2DViewModel.ReadDxfForm;` fails

`WindowsFormsHost.Child` expects a **WinForms `Control`** object (Panel, UserControl, etc.).

But your `ReadDxfForm` is a **WinForms Form** (`System.Windows.Forms.Form`).
Forms are **top-level windows**, not embeddable controls.
WPF cannot host an entire Form inside a `WindowsFormsHost` — only *child* controls.

That’s why when you try:

```csharp
aHost.Child = viewModel.Display2DViewModel.ReadDxfForm;
```

it compiles but nothing appears (or you get odd behaviour).
WPF basically creates an empty region because a Form can’t be parented that way.

---

### 3️⃣ The correct approach (Panel inside the Form)

To make this embeddable you added a **Panel** inside your `ReadDxfForm`:

```csharp
public Panel HostPanel { get; private set; }

public ReadDxfForm(...)
{
    InitializeComponent();

    HostPanel = new Panel
    {
        Dock = DockStyle.Fill,
        BorderStyle = BorderStyle.None
    };
    this.Controls.Add(HostPanel);
}
```

Now you’re exposing `HostPanel` as a property.

Then in WPF:

```csharp
var dxfForm = viewModel.Display2DViewModel.ReadDxfForm;

// embed only the Panel, not the Form itself
aHost.Child = dxfForm.HostPanel;

// initialize your OCCT viewer *after* the panel is hosted
dxfForm.InitializeViewer();
```

This works because:

* `HostPanel` is a `System.Windows.Forms.Panel`, which is embeddable.
* `WindowsFormsHost.Child` now receives a valid WinForms control.
* `InitializeViewer()` can create an OCCT viewer with the handle of that panel.

---

### 4️⃣ Why InitializeViewer must run after assigning `Child`

`InitializeViewer()` typically calls OpenCascade to create the 3D view, passing a window handle:

```csharp
var handle = HostPanel.Handle; // or whatever control you use
ViewerManager.CreateViewer(handle, width, height);
```

But the control doesn’t actually have a **valid window handle** until it’s parented and shown.
If you call `InitializeViewer()` before adding it to `WindowsFormsHost.Child`,
`Handle` may be zero, and OCCT can’t draw anything.

So the safe order is:

1. Create your `ReadDxfForm` instance.
2. Assign its `HostPanel` to `aHost.Child`.
3. Call `InitializeViewer()`.

---

### 5️⃣ Mouse/keyboard event handling

When you attach mouse handlers (your `Attach` method), do **not** attach them to the Form, attach them to the Panel you embedded (the `HostPanel`), because that’s what’s actually inside the WPF host:

```csharp
Attach(dxfForm.HostPanel, viewer, model);
```

If you attach to the Form (`ReadDxfForm`), your code runs but the mouse is over the panel, so you never get events.

---

### 6️⃣ Summary of today’s key pitfalls & fixes

| Problem                                                  | Cause                                                                          | Fix                                                              |
| -------------------------------------------------------- | ------------------------------------------------------------------------------ | ---------------------------------------------------------------- |
| Nothing displayed when using `aHost.Child = ReadDxfForm` | `ReadDxfForm` is a Form, not a Control. Forms cannot be embedded.              | Expose an internal `Panel` (`HostPanel`) and embed that instead. |
| OCCT viewer not visible even with `HostPanel`            | `InitializeViewer()` ran before `Handle` existed.                              | Call `InitializeViewer()` *after* setting `aHost.Child`.         |
| Mouse events not firing                                  | Subscribed on the Form instead of the Panel.                                   | Attach events to the embedded `Panel`.                           |
| `InitializeComponent` errors                             | Occur if you try to use a WinForms Form without its designer or partial class. | Either use the designer or manually create controls.             |

---

### 7️⃣ Correct usage pattern

```csharp
// create your form instance
var dxfForm = viewModel.Display2DViewModel.ReadDxfForm;

// embed the panel, not the form
aHost.Child = dxfForm.HostPanel;

// now init OCCT viewer with panel handle
dxfForm.InitializeViewer();

// attach your mouse handlers to the HostPanel
Attach(dxfForm.HostPanel, viewer, model);
```

With this setup:

* DXF content appears in your WPF `WindowsFormsHost`.
* OCCT viewer gets a valid handle.
* Mouse events and selection work as expected.

---


# 🥔 The Code

## Display2DViewModel.cs
```csharp

public ReadJwwForm _readJwwForm;
public ReadDxfForm _readDxfForm;

public ReadJwwForm ReadJwwForm
{
    get { return _readJwwForm; }
    set
    {
        if (_readJwwForm == value) return;

        _readJwwForm = value;

        // 新しいインスタンスのイベントハンドラを登録
        if (_readJwwForm != null)
        {
            data.Operation.ConfirmSelectionRequested += _readJwwForm.ConfirmSelection;
            data.Operation.ScaleConfirmSelectionRequested += _readJwwForm.ScaleConfirmSelection;
        }

        RaisePropertyChanged(nameof(ReadJwwForm));
    }
}

public ReadDxfForm ReadDxfForm
{
    get { return _readDxfForm; }
    set
    {
        if (_readDxfForm == value) return;

        _readDxfForm = value;

        // 新しいインスタンスのイベントハンドラを登録
        if (_readJwwForm != null)
        {
            data.Operation.ConfirmSelectionRequested += _readJwwForm.ConfirmSelection;
            data.Operation.ScaleConfirmSelectionRequested += _readJwwForm.ScaleConfirmSelection;
        }

        RaisePropertyChanged(nameof(ReadDxfForm));
    }
}


public Display2DViewModel(
    InteractionMessenger? messenger = null, 
    Data.FwData? data = null, 
    MainWindowViewModel? mainWindowViewModel = null)
{
    if (data == null)
    {
        data = new Data.FwData();
    }

    this.data = data;

    if (messenger == null)
    {
        Messenger = messenger;
    }

    //ReadJwwForm プロパティを直接設定
    ReadJwwForm = new ReadJwwForm(data, mainWindowViewModel);
    ReadDxfForm = new ReadDxfForm(data, mainWindowViewModel);
}
```

## ReadDxfForm.Designer.cs
```csharp
using DXFReader.Core.Header;
using Fw.CADDrawing;
using Fw.Data;
using Fw.Data.Shape;
using Fw.Models;
using Fw.StaticMenu.DynamicMenuItem.ViewModels;
using Fw.Workspace.ShapeDisplay.Document;
using OCCBridge;
using System.Globalization;
using System.IO;
using System.Linq.Expressions;
using System.Timers;
using System.Windows.Shapes;
using static Fw.Helpers.MouseInteraction;
using static OCCBridge.MouseHandler;
using static OCCBridge.ShapeDrawer;
using static OCCBridge.ViewerManager;
using Application = System.Windows.Application;

namespace Fw.Workspace.ShapeDisplay.Forms
{
    partial class ReadDxfForm
    {
        public Panel HostPanel { get; }

        public ReadDxfForm(FwData fwData, MainWindowViewModel vm)
        {
            HostPanel = new Panel
            {
                Dock = DockStyle.Fill,
                BorderStyle = BorderStyle.None
            };

            // wait for handle before creating viewer
            HostPanel.HandleCreated += (s, e) => InitializeViewer();
        }

        public void InitializeViewer()
        {
            if (viewer != null) return; // already created

            var handle = HostPanel.Handle;
            var width = Math.Max(HostPanel.Width, 1);
            var height = Math.Max(HostPanel.Height, 1);

            viewer = ViewerManager.CreateViewer(handle, width, height);
        }

        #region DXF Helper
        EnvViewModel<EnvSousahouhouModel> viewModelSousahouhou;
        public ViewerHandle viewer { get; private set; }

        public void SetViewer(ViewerHandle viewerHandle)
        {
            viewer = viewerHandle;
        }

        // ----- Parser that returns line & circle lists -----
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
        public async Task Load_DXF(string filePath)
        {
            if (viewer == null) return; // viewer not ready yet

            if (string.IsNullOrEmpty(filePath) || !File.Exists(filePath)) return;

            // parse on background thread
            var (linesList, circlesList, textsListRaw) = await Task.Run(() => ParseDxfEntities(filePath));

            // make sure viewer is present
            if (viewer == null || viewer.NativeHandle == IntPtr.Zero) return;

            // Clear existing shapes
            if (viewer?.NativeHandle != IntPtr.Zero)
                ClearAllShapes(viewer.NativeHandle);

            _dxfShapeDict.Clear(); // <— clear previous IDs

            const int batchSize = 5000;

            // Draw lines in batches
            var lineBatch = new List<(double x1, double y1, double x2, double y2, int color, string lineType)>(batchSize);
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
            var circleBatch = new List<(double cx, double cy, double r, int color, string lineType)>(batchSize);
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

                    Attach(HostPanel, viewer, data.First());

                });

            }

            // 8️⃣ Final info
            //MessageBox.Show($"Parsed: {linesList.Count} LINE(s), {circlesList.Count} CIRCLE(s), {textsListRaw.Count} TEXT(s).");
        }

        private void DrawLineBatch(List<(double x1, double y1, double x2, double y2, int color, string lineType)> batch)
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

            var ids = ShapeDrawer.DrawLineBatch(
                viewer.ContextPtr,
                x1Arr, y1Arr, z1Arr,
                x2Arr, y2Arr, z2Arr,
                lineTypeArr,
                rArr, gArr, bArr, tArr);
            for (int i = 0; i < ids.Length; i++)
                _dxfShapeDict[ids[i]] = new { Type = "Line", Data = batch[i] };
        }

        private void DrawCircleBatch(List<(double cx, double cy, double r, int color, string lineType)> batch)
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

            var ids = ShapeDrawer.DrawCircleBatch(
                viewer.ContextPtr,
                xArr, yArr, zArr,
                rArr,
                lineTypeArr,
                cR, cG, cB, tArr);
            for (int i = 0; i < ids.Length; i++)
                _dxfShapeDict[ids[i]] = new { Type = "Circle", Data = batch[i] };
        }
        #endregion

        #region Give DXF entity an ID
        private readonly Dictionary<int, object> _dxfShapeDict = new();
        private int _nextShapeId = 1; // incremental unique ID for each shape


        #endregion

    }
}
```