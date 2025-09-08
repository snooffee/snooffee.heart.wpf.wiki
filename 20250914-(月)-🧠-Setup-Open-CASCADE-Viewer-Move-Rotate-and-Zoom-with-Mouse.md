
# 🖱️ Using Shared Settings to Control Mouse Interactions in Open CASCADE Viewer


## 1️⃣ Step 1: Make a Shared Model in `MainWindowViewModel.cs`

Add this **static property** to hold the user settings:

```csharp
public static EnvSousahouhouModel SharedEnvModel { get; set; }
```

💡 **Explanation:**

* `SharedEnvModel` is a global place to store mouse behavior settings (rotate, pan, zoom).
* “Static” means all parts of your application can access it. Think of it as a **shared notebook 📓**.

---

## 2️⃣ Step 2: Load Settings in `EnvSousahouhouView.xaml.cs`

When the view loads:

```csharp
List<EnvSousahouhouModel> data = await viewModel.LoadModelAsync(
    (Expression<Func<EnvSousahouhouModel, bool>>)(x => x.Title == title));

if (data != null && data.Any())
{
    Model = data.First(); // get the first setting 🥔
    
    MainWindowViewModel.SharedEnvModel = Model; // save to shared notebook 📓
}
```

💡 **Explanation:**

* `LoadModelAsync` loads your settings from database or JSON.
* We store it into `SharedEnvModel` so **all views** can read it.

---

## 3️⃣ Step 3: Use Shared Model in `ISettingView.xaml.cs`

When setting up mouse interactions:

```csharp
var potato = MainWindowViewModel.SharedEnvModel; // read shared settings 🥔
var _title = (string)Application.Current.Resources["str_sousahouhou"];
viewModelSousahouhou = new EnvViewModel<EnvSousahouhouModel>(_title);
```

💡 **Explanation:**

* `potato` now contains all the user preferences for left/right/middle drag + modifiers.
* `_title` is used to initialize the view model to keep context.

This makes the **mouse interaction code dynamic**, depending on what the user chose in settings.

---

## 4️⃣ Step 4: Connect Mouse to Actions (Recap)

Now that `SharedEnvModel` is available, your mouse handling can **look up the current settings**:

```csharp
// LEFT BUTTON
if (e.Button == MouseButtons.Left)
{
    if (ctrl && potato.LeftDrag2Ctrl)
        left_rotating = true; // Rotate 🔄
    else if (shift && potato.LeftDrag2Shift)
        left_panning = true;  // Pan ↔️
    else
        left_zoom = true;     // Zoom 🔍
}

// RIGHT BUTTON
if (e.Button == MouseButtons.Right)
{
    if (ctrl && potato.RightDrag2Ctrl)
        right_rotating = true;
    else if (shift && potato.RightDrag2Shift)
        right_panning = true;
    else
        right_zoom = true;
}

// MIDDLE BUTTON
if (e.Button == MouseButtons.Middle)
{
    if (ctrl && potato.WheelDrag2Ctrl)
        wheel_rotating = true;
    else if (shift && potato.WheelDrag2Shift)
        wheel_panning = true;
    else
        wheel_zoom = true;
}
```

💡 **Explanation:**

* `potato.LeftDrag2Ctrl` is a **user choice**: should Ctrl+Left drag rotate?
* We read it dynamically so **changing settings automatically changes mouse behavior**.

---

## 5️⃣ Step 5: How Everything Works Together

1. **User selects settings** in `EnvSousahouhouView.xaml.cs`.
2. Settings are **stored in `MainWindowViewModel.SharedEnvModel`**.
3. When `ISettingView` or your viewer loads, it **reads `SharedEnvModel`**.
4. **Mouse events** (Down, Move, Wheel) use the `potato` object to decide:

| Mouse + Key  | Action                  |
| ------------ | ----------------------- |
| Left         | rotate / pan / zoom     |
| Right        | rotate / pan / zoom     |
| Middle       | rotate / pan / zoom     |
| Ctrl / Shift | override default action |

✅ This setup is **dynamic** and can be changed at runtime.

---

## 🥔Code before refactor
```csharp
private async Task SetupMouseInteractions(Panel panel, ViewerHandle viewer)
{
    bool left_rotating = false;
    bool left_panning = false;
    bool left_zoom = false;
    bool right_panning = false;
    bool right_rotating = false;
    bool right_zoom = false;
    bool wheel_rotating = false;
    bool wheel_panning = false;
    bool wheel_zoom = false;
    System.Drawing.Point lastPos = System.Drawing.Point.Empty;

    var potato = MainWindowViewModel.SharedEnvModel;
    var _title = (string)Application.Current.Resources["str_sousahouhou"];
    viewModelSousahouhou = new EnvViewModel<EnvSousahouhouModel>(_title);
    
    List<EnvSousahouhouModel> data = await viewModelSousahouhou.LoadModelAsync((Expression<Func<EnvSousahouhouModel, bool>>)(x => x.Title == _title));
    if (data != null && data.Any())
    {
        potato = data.First();

        panel.MouseUp += (s, e) =>
        {
            // Reset flags on mouse release
            if (e.Button == MouseButtons.Left)
            {
                left_rotating = false;
                left_panning = false;
                left_zoom = false;
                right_rotating = false;
                right_panning = false;
                right_zoom = false;
                wheel_panning = false;
                wheel_rotating = false;
                wheel_zoom = false;
            }
        };

        panel.MouseWheel += (s, e) =>
        {
            if (viewer?.NativeHandle == IntPtr.Zero) return;
            
            double factor = e.Delta > 0 ? 1.2 : 0.8;

            int dx = e.X - lastPos.X;
            int dy = e.Y - lastPos.Y;

            if (potato.WheelRotation1 == (string)Application.Current.Resources["str_kaiten"])
            {
                Rotate(viewer.ViewPtr, e.X, e.Y);
            }
            if (potato.WheelRotation1 == (string)Application.Current.Resources["str_heikouidou"])
            {
                if (dx != 0 || dy != 0)
                {
                    Pan(viewer.ViewPtr, dx, -dy);
                    lastPos = e.Location;
                }
            }
            if (potato.WheelRotation1 == (string)Application.Current.Resources["str_kakudaishukushou"])
            {
                Zoom(viewer.ViewPtr, factor);
            }
            
        };

        panel.MouseDown += (s, e) =>
        {
            if (viewer?.NativeHandle == IntPtr.Zero) return;

            lastPos = e.Location;

            bool ctrl = (Control.ModifierKeys & Keys.Control) == Keys.Control;
            bool shift = (Control.ModifierKeys & Keys.Shift) == Keys.Shift;

            // ---------------- LEFT BUTTON ----------------
            if (e.Button == MouseButtons.Left && viewer != viewer2D)
            {
                if (ctrl && potato.LeftDrag2Ctrl)
                {
                    // Left + Ctrl pressed
                    if (potato.LeftDrag2 == (string)Application.Current.Resources["str_kaiten"])
                    {
                        left_rotating = true;
                        StartRotation(viewer.ViewPtr, e.X, e.Y);
                    }
                    else if (potato.LeftDrag2 == (string)Application.Current.Resources["str_heikouidou"])
                    {
                        left_panning = true;
                    }
                    else if (potato.LeftDrag2 == (string)Application.Current.Resources["str_kakudaishukushou"])
                    {
                        left_zoom = true;
                    }
                }
                else if (shift&& potato.LeftDrag2Shift)
                {
                    // Left + Shift pressed
                    if (potato.LeftDrag2 == (string)Application.Current.Resources["str_kaiten"])
                    {
                        left_rotating = true;
                        StartRotation(viewer.ViewPtr, e.X, e.Y);
                    }
                    else if (potato.LeftDrag2 == (string)Application.Current.Resources["str_heikouidou"])
                    {
                        left_panning = true;
                    }
                    else if (potato.LeftDrag2 == (string)Application.Current.Resources["str_kakudaishukushou"])
                    {
                        left_zoom = true;
                    }
                }
                else if (ctrl && potato.LeftDrag3Ctrl)
                {
                    // Left + Ctrl pressed
                    if (potato.LeftDrag3 == (string)Application.Current.Resources["str_kaiten"])
                    {
                        left_rotating = true;
                        StartRotation(viewer.ViewPtr, e.X, e.Y);
                    }
                    else if (potato.LeftDrag3 == (string)Application.Current.Resources["str_heikouidou"])
                    {
                        left_panning = true;
                    }
                    else if (potato.LeftDrag3 == (string)Application.Current.Resources["str_kakudaishukushou"])
                    {
                        left_zoom = true;
                    }
                }
                else if (shift && potato.LeftDrag3Shift)
                {
                    // Left + Shift pressed
                    if (potato.LeftDrag3 == (string)Application.Current.Resources["str_kaiten"])
                    {
                        left_rotating = true;
                        StartRotation(viewer.ViewPtr, e.X, e.Y);
                    }
                    else if (potato.LeftDrag3 == (string)Application.Current.Resources["str_heikouidou"])
                    {
                        left_panning = true;
                    }
                    else if (potato.LeftDrag3 == (string)Application.Current.Resources["str_kakudaishukushou"])
                    {
                        left_zoom = true;
                    }
                }
                else
                {
                    // Left button without modifiers
                    if (potato.LeftDrag1 == (string)Application.Current.Resources["str_kaiten"])
                    {
                        left_rotating = true;
                        StartRotation(viewer.ViewPtr, e.X, e.Y);
                    }
                    else if (potato.LeftDrag1 == (string)Application.Current.Resources["str_heikouidou"])
                    {
                        left_panning = true;
                    }
                    else if (potato.LeftDrag1 == (string)Application.Current.Resources["str_kakudaishukushou"])
                    {
                        left_zoom = true;
                    }
                }
            }
            // ---------------- RIGHT BUTTON ----------------
            else if (e.Button == MouseButtons.Right)
            {
                if (ctrl && potato.RightDrag2Ctrl)
                {
                    // Right + Ctrl
                    if (potato.RightDrag2 == (string)Application.Current.Resources["str_kaiten"])
                    {
                        right_rotating = true;
                        StartRotation(viewer.ViewPtr, e.X, e.Y);
                    }
                    else if (potato.RightDrag2 == (string)Application.Current.Resources["str_heikouidou"])
                    {
                        right_panning = true;
                    }
                    else if (potato.RightDrag2 == (string)Application.Current.Resources["str_kakudaishukushou"])
                    {
                        right_zoom = true;
                    }
                }
                else if (shift && potato.RightDrag2Shift)
                {
                    // Right + Shift
                    if (potato.RightDrag2 == (string)Application.Current.Resources["str_kaiten"])
                    {
                        right_rotating = true;
                        StartRotation(viewer.ViewPtr, e.X, e.Y);
                    }
                    else if (potato.RightDrag2 == (string)Application.Current.Resources["str_heikouidou"])
                    {
                        right_panning = true;
                    }
                    else if (potato.RightDrag2 == (string)Application.Current.Resources["str_kakudaishukushou"])
                    {
                        right_zoom = true;
                    }
                }
                else if (ctrl && potato.RightDrag3Ctrl)
                {
                    // Right + Ctrl
                    if (potato.RightDrag3 == (string)Application.Current.Resources["str_kaiten"])
                    {
                        right_rotating = true;
                        StartRotation(viewer.ViewPtr, e.X, e.Y);
                    }
                    else if (potato.RightDrag3 == (string)Application.Current.Resources["str_heikouidou"])
                    {
                        right_panning = true;
                    }
                    else if (potato.RightDrag3 == (string)Application.Current.Resources["str_kakudaishukushou"])
                    {
                        right_zoom = true;
                    }
                }
                else if (shift && potato.RightDrag3Shift)
                {
                    // Right + Shift
                    if (potato.RightDrag3 == (string)Application.Current.Resources["str_kaiten"])
                    {
                        right_rotating = true;
                        StartRotation(viewer.ViewPtr, e.X, e.Y);
                    }
                    else if (potato.RightDrag3 == (string)Application.Current.Resources["str_heikouidou"])
                    {
                        right_panning = true;
                    }
                    else if (potato.RightDrag3 == (string)Application.Current.Resources["str_kakudaishukushou"])
                    {
                        right_zoom = true;
                    }
                }
                else
                {
                    // Right button without modifiers
                    if (potato.RightDrag1 == (string)Application.Current.Resources["str_kaiten"])
                    {
                        right_rotating = true;
                        StartRotation(viewer.ViewPtr, e.X, e.Y);
                    }
                    else if (potato.RightDrag1 == (string)Application.Current.Resources["str_heikouidou"])
                    {
                        right_panning = true;
                    }
                    else if (potato.RightDrag1 == (string)Application.Current.Resources["str_kakudaishukushou"])
                    {
                        right_zoom = true;
                    }
                }
            }
            // ---------------- MIDDLE BUTTON ----------------
            else if (e.Button == MouseButtons.Middle)
            {
                if (ctrl && potato.WheelDrag2Ctrl)
                {
                    // Middle + Ctrl
                    if (potato.WheelDrag2 == (string)Application.Current.Resources["str_kaiten"])
                    {
                        wheel_rotating = true;
                        StartRotation(viewer.ViewPtr, e.X, e.Y);
                    }
                    else if (potato.WheelDrag2 == (string)Application.Current.Resources["str_heikouidou"])
                    {
                        wheel_panning = true;
                    }
                    else if (potato.WheelDrag2 == (string)Application.Current.Resources["str_kakudaishukushou"])
                    {
                        wheel_zoom = true;
                    }
                }
                else if (shift && potato.WheelDrag2Shift)
                {
                    // Middle + Shift
                    if (potato.WheelDrag2 == (string)Application.Current.Resources["str_kaiten"])
                    {
                        wheel_rotating = true;
                        StartRotation(viewer.ViewPtr, e.X, e.Y);
                    }
                    else if (potato.WheelDrag2 == (string)Application.Current.Resources["str_heikouidou"])
                    {
                        wheel_panning = true;
                    }
                    else if (potato.WheelDrag2 == (string)Application.Current.Resources["str_kakudaishukushou"])
                    {
                        wheel_zoom = true;
                    }
                }
                else if (ctrl && potato.WheelDrag3Ctrl)
                {
                    // Middle + Ctrl
                    if (potato.WheelDrag3 == (string)Application.Current.Resources["str_kaiten"])
                    {
                        wheel_rotating = true;
                        StartRotation(viewer.ViewPtr, e.X, e.Y);
                    }
                    else if (potato.WheelDrag3 == (string)Application.Current.Resources["str_heikouidou"])
                    {
                        wheel_panning = true;
                    }
                    else if (potato.WheelDrag3 == (string)Application.Current.Resources["str_kakudaishukushou"])
                    {
                        wheel_zoom = true;
                    }
                }
                else if (shift && potato.WheelDrag3Shift)
                {
                    // Middle + Shift
                    if (potato.WheelDrag3 == (string)Application.Current.Resources["str_kaiten"])
                    {
                        wheel_rotating = true;
                        StartRotation(viewer.ViewPtr, e.X, e.Y);
                    }
                    else if (potato.WheelDrag3 == (string)Application.Current.Resources["str_heikouidou"])
                    {
                        wheel_panning = true;
                    }
                    else if (potato.WheelDrag3 == (string)Application.Current.Resources["str_kakudaishukushou"])
                    {
                        wheel_zoom = true;
                    }
                }
                else
                {
                    // Middle button without modifiers
                    if (potato.WheelDrag1 == (string)Application.Current.Resources["str_kaiten"])
                    {
                        wheel_rotating = true;
                        StartRotation(viewer.ViewPtr, e.X, e.Y);
                    }
                    else if (potato.WheelDrag1 == (string)Application.Current.Resources["str_heikouidou"])
                    {
                        wheel_panning = true;
                    }
                    else if (potato.WheelDrag1 == (string)Application.Current.Resources["str_kakudaishukushou"])
                    {
                        wheel_zoom = true;
                    }
                }
            }
        };

        panel.MouseMove += (s, e) =>
        {
            if (viewer?.NativeHandle == IntPtr.Zero) return;

            int dx = e.X - lastPos.X;
            int dy = e.Y - lastPos.Y;

            double factor = 1.0 + dx * 0.001;

            if (left_rotating && e.Button == MouseButtons.Left)
            {
                Rotate(viewer.ViewPtr, e.X, e.Y);
            }
            else if (left_panning && e.Button == MouseButtons.Left)
            {
                if (dx != 0 || dy != 0)
                {
                    Pan(viewer.ViewPtr, dx, -dy);
                    lastPos = e.Location;
                }
            }
            else if (left_zoom && e.Button == MouseButtons.Left)
            {
                Zoom(viewer.ViewPtr, factor);
            }
            else if (right_rotating && e.Button == MouseButtons.Right)
            {
                Rotate(viewer.ViewPtr, e.X, e.Y);
            }
            else if (right_panning && e.Button == MouseButtons.Right)
            {
                if (dx != 0 || dy != 0)
                {
                    Pan(viewer.ViewPtr, dx, -dy);
                    lastPos = e.Location;
                }
            }
            else if (right_zoom && e.Button == MouseButtons.Right)
            {
                Zoom(viewer.ViewPtr, factor);
            }
            else if (wheel_rotating && e.Button == MouseButtons.Middle)
            {
                Rotate(viewer.ViewPtr, e.X, e.Y);
            }
            else if (wheel_zoom && e.Button == MouseButtons.Middle)
            {
                Zoom(viewer.ViewPtr, factor);
            }
            else if (wheel_panning && e.Button == MouseButtons.Middle)
            {
                if (dx != 0 || dy != 0)
                {
                    Pan(viewer.ViewPtr, dx, -dy);
                    lastPos = e.Location;
                }
            }
        };

    }
}

```

## 🥔🚀 Code after Refactor
```csharp
// =====================
// Mouse interactions
// =====================
private async Task SetupMouseInteractions(Panel panel, ViewerHandle viewer)
{
    // Mouse state flags
    var mouseState = new MouseState();

    // Load shared settings
    var potato = MainWindowViewModel.SharedEnvModel;
    var _title = (string)Application.Current.Resources["str_sousahouhou"];
    viewModelSousahouhou = new EnvViewModel<EnvSousahouhouModel>(_title);

    List<EnvSousahouhouModel> data = await viewModelSousahouhou.LoadModelAsync((Expression<Func<EnvSousahouhouModel, bool>>)(x => x.Title == _title));

    if (data == null || !data.Any()) return;

    potato = data.First();

    // ===== Mouse Events =====
    panel.MouseUp += (s, e) => ResetMouseFlags(mouseState);

    panel.MouseDown += (s, e) =>
    {
        if (viewer?.NativeHandle == IntPtr.Zero) return;

        mouseState.LastPos = e.Location;

        bool ctrl = (Control.ModifierKeys & Keys.Control) == Keys.Control;
        bool shift = (Control.ModifierKeys & Keys.Shift) == Keys.Shift;

        SetMouseAction(viewer, e.Button, ctrl, shift, potato, mouseState);
    };

    panel.MouseMove += (s, e) => HandleMouseMove(viewer, e, mouseState);

    panel.MouseWheel += (s, e) => HandleMouseWheel(viewer, e, mouseState, potato);
}

#region 🖱 Mouse State Class
private class MouseState
{
    public bool LeftRotating, LeftPanning, LeftZoom;
    public bool RightRotating, RightPanning, RightZoom;
    public bool WheelRotating, WheelPanning, WheelZoom;
    public System.Drawing.Point LastPos = System.Drawing.Point.Empty;

    public void Reset()
    {
        LeftRotating = LeftPanning = LeftZoom =
        RightRotating = RightPanning = RightZoom =
        WheelRotating = WheelPanning = WheelZoom = false;
    }
}
#endregion

#region 🔹 Helper: Reset Flags
private void ResetMouseFlags(MouseState state)
{
    state.Reset();
}
#endregion

#region 🔹 Helper: Set Mouse Action
private void SetMouseAction(ViewerHandle viewer, MouseButtons button, bool ctrl, bool shift, EnvSousahouhouModel potato, MouseState state)
{
    var dragSetting = GetDragSetting(button, ctrl, shift, potato);

    switch (button)
    {
        case MouseButtons.Left:
            SetActionFlags(dragSetting, ref state.LeftRotating, ref state.LeftPanning, ref state.LeftZoom, viewer);
            break;

        case MouseButtons.Right:
            SetActionFlags(dragSetting, ref state.RightRotating, ref state.RightPanning, ref state.RightZoom, viewer);
            break;

        case MouseButtons.Middle:
            SetActionFlags(dragSetting, ref state.WheelRotating, ref state.WheelPanning, ref state.WheelZoom, viewer);
            break;
    }
}
#endregion

#region 🔹 Helper: Get Drag Setting (Generic)
private string GetDragSetting(MouseButtons button, bool ctrl, bool shift, EnvSousahouhouModel potato)
{
    if (button == MouseButtons.Left)
    {
        if (ctrl && potato.LeftDrag2Ctrl) return potato.LeftDrag2;
        if (shift && potato.LeftDrag2Shift) return potato.LeftDrag2;
        if (ctrl && potato.LeftDrag3Ctrl) return potato.LeftDrag3;
        if (shift && potato.LeftDrag3Shift) return potato.LeftDrag3;
        return potato.LeftDrag1;
    }
    else if (button == MouseButtons.Right)
    {
        if (ctrl && potato.RightDrag2Ctrl) return potato.RightDrag2;
        if (shift && potato.RightDrag2Shift) return potato.RightDrag2;
        if (ctrl && potato.RightDrag3Ctrl) return potato.RightDrag3;
        if (shift && potato.RightDrag3Shift) return potato.RightDrag3;
        return potato.RightDrag1;
    }
    else // Middle
    {
        if (ctrl && potato.WheelDrag2Ctrl) return potato.WheelDrag2;
        if (shift && potato.WheelDrag2Shift) return potato.WheelDrag2;
        if (ctrl && potato.WheelDrag3Ctrl) return potato.WheelDrag3;
        if (shift && potato.WheelDrag3Shift) return potato.WheelDrag3;
        return potato.WheelDrag1;
    }
}
#endregion

#region 🔹 Helper: Set Flags & Start Rotation
private void SetActionFlags(string dragSetting, ref bool rotating, ref bool panning, ref bool zooming, ViewerHandle viewer)
{
    rotating = panning = zooming = false;

    switch (dragSetting)
    {
        case "回転": // Rotate
        case var s when s == (string)Application.Current.Resources["str_kaiten"]:
            rotating = true;
            break;

        case "平行移動": // Pan
        case var s when s == (string)Application.Current.Resources["str_heikouidou"]:
            panning = true;
            break;

        case "拡大縮小": // Zoom
        case var s when s == (string)Application.Current.Resources["str_kakudaishukushou"]:
            zooming = true;
            break;
    }

    if (rotating)
    {
        // viewer must be passed along with current mouse position later
        // Rotation start happens in MouseDown with position
    }
}
#endregion

#region 🔹 Helper: Mouse Move
private void HandleMouseMove(ViewerHandle viewer, MouseEventArgs e, MouseState state)
{
    if (viewer?.NativeHandle == IntPtr.Zero) return;

    int dx = e.X - state.LastPos.X;
    int dy = e.Y - state.LastPos.Y;
    double factor = 1.0 + dx * 0.001;

    // Rotate
    if ((state.LeftRotating && e.Button == MouseButtons.Left) ||
        (state.RightRotating && e.Button == MouseButtons.Right) ||
        (state.WheelRotating && e.Button == MouseButtons.Middle))
    {
        Rotate(viewer.ViewPtr, e.X, e.Y);
    }

    // Pan
    if ((state.LeftPanning && e.Button == MouseButtons.Left) ||
        (state.RightPanning && e.Button == MouseButtons.Right) ||
        (state.WheelPanning && e.Button == MouseButtons.Middle))
    {
        if (dx != 0 || dy != 0)
        {
            Pan(viewer.ViewPtr, dx, -dy);
            state.LastPos = e.Location;
        }
    }

    // Zoom
    if ((state.LeftZoom && e.Button == MouseButtons.Left) ||
        (state.RightZoom && e.Button == MouseButtons.Right) ||
        (state.WheelZoom && e.Button == MouseButtons.Middle))
    {
        Zoom(viewer.ViewPtr, factor);
    }
}
#endregion

#region 🔹 Helper: Mouse Wheel
private void HandleMouseWheel(ViewerHandle viewer, MouseEventArgs e, MouseState state, EnvSousahouhouModel potato)
{
    if (viewer?.NativeHandle == IntPtr.Zero) return;

    double factor = e.Delta > 0 ? 1.2 : 0.8;
    int dx = e.X - state.LastPos.X;
    int dy = e.Y - state.LastPos.Y;
    
    var action = potato.WheelRotation1;
    if (action == (string)Application.Current.Resources["str_kaiten"])
        Rotate(viewer.ViewPtr, e.X, e.Y);
    else if (action == (string)Application.Current.Resources["str_heikouidou"] && (dx != 0 || dy != 0))
    {
        Pan(viewer.ViewPtr, dx, -dy);
        state.LastPos = e.Location;
    }
    else if (action == (string)Application.Current.Resources["str_kakudaishukushou"])
        Zoom(viewer.ViewPtr, factor);
}
#endregion
```

# 🥔🚀🚀Final version
```csharp
// =====================
// Mouse interactions
// =====================
private async Task SetupMouseInteractions(Panel panel, ViewerHandle viewer)
{
    // Mouse state flags
    var mouseState = new MouseState();

    // Load shared settings
    var potato = MainWindowViewModel.SharedEnvModel;
    var _title = (string)Application.Current.Resources["str_sousahouhou"];
    viewModelSousahouhou = new EnvViewModel<EnvSousahouhouModel>(_title);

    List<EnvSousahouhouModel> data = await viewModelSousahouhou.LoadModelAsync((Expression<Func<EnvSousahouhouModel, bool>>)(x => x.Title == _title));

    if (data == null || !data.Any()) return;

    potato = data.First();

    // ===== Mouse Events =====
    panel.MouseUp += (s, e) => ResetMouseFlags(mouseState);

    panel.MouseDown += (s, e) =>
    {
        if (viewer?.NativeHandle == IntPtr.Zero) return;

        mouseState.LastPos = e.Location;

        bool ctrl = (Control.ModifierKeys & Keys.Control) == Keys.Control;
        bool shift = (Control.ModifierKeys & Keys.Shift) == Keys.Shift;

        SetMouseAction(viewer, e.Button, ctrl, shift, potato, mouseState);
    };

    panel.MouseMove += (s, e) => HandleMouseMove(viewer, e, mouseState);

    panel.MouseWheel += (s, e) => HandleMouseWheel(viewer, e, mouseState, potato);
}

#region 🖱 Mouse State Class
private class MouseState
{
    public bool LeftRotating, LeftPanning, LeftZoom;
    public bool RightRotating, RightPanning, RightZoom;
    public bool WheelRotating, WheelPanning, WheelZoom;
    public System.Drawing.Point LastPos = System.Drawing.Point.Empty;

    public void Reset()
    {
        LeftRotating = LeftPanning = LeftZoom =
        RightRotating = RightPanning = RightZoom =
        WheelRotating = WheelPanning = WheelZoom = false;
    }
}
#endregion

#region 🔹 Helper: Reset Flags
private void ResetMouseFlags(MouseState state)
{
    state.Reset();
}
#endregion

#region 🔹 Helper: Set Mouse Action
private void SetMouseAction(ViewerHandle viewer, MouseButtons button, bool ctrl, bool shift, EnvSousahouhouModel potato, MouseState state)
{
    var dragSetting = GetDragSetting(button, ctrl, shift, potato);

    switch (button)
    {
        case MouseButtons.Left:
            SetActionFlags(dragSetting, ref state.LeftRotating, ref state.LeftPanning, ref state.LeftZoom, viewer);
            break;

        case MouseButtons.Right:
            SetActionFlags(dragSetting, ref state.RightRotating, ref state.RightPanning, ref state.RightZoom, viewer);
            break;

        case MouseButtons.Middle:
            SetActionFlags(dragSetting, ref state.WheelRotating, ref state.WheelPanning, ref state.WheelZoom, viewer);
            break;
    }
}
#endregion

#region 🔹 Helper: Get Drag Setting (Generic)
private string GetDragSetting(MouseButtons button, bool ctrl, bool shift, EnvSousahouhouModel potato)
{
    if (button == MouseButtons.Left)
    {
        if (ctrl && potato.LeftDrag2Ctrl) return potato.LeftDrag2;
        if (shift && potato.LeftDrag2Shift) return potato.LeftDrag2;
        if (ctrl && potato.LeftDrag3Ctrl) return potato.LeftDrag3;
        if (shift && potato.LeftDrag3Shift) return potato.LeftDrag3;
        return potato.LeftDrag1;
    }
    else if (button == MouseButtons.Right)
    {
        if (ctrl && potato.RightDrag2Ctrl) return potato.RightDrag2;
        if (shift && potato.RightDrag2Shift) return potato.RightDrag2;
        if (ctrl && potato.RightDrag3Ctrl) return potato.RightDrag3;
        if (shift && potato.RightDrag3Shift) return potato.RightDrag3;
        return potato.RightDrag1;
    }
    else // Middle
    {
        if (ctrl && potato.WheelDrag2Ctrl) return potato.WheelDrag2;
        if (shift && potato.WheelDrag2Shift) return potato.WheelDrag2;
        if (ctrl && potato.WheelDrag3Ctrl) return potato.WheelDrag3;
        if (shift && potato.WheelDrag3Shift) return potato.WheelDrag3;
        return potato.WheelDrag1;
    }
}
#endregion

#region 🔹 Helper: Set Flags & Start Rotation
private void SetActionFlags(string dragSetting, ref bool rotating, ref bool panning, ref bool zooming, ViewerHandle viewer)
{
    rotating = panning = zooming = false;

    switch (dragSetting)
    {
        case "回転": // Rotate
        case var s when s == (string)Application.Current.Resources["str_kaiten"]:
            rotating = true;
            break;

        case "平行移動": // Pan
        case var s when s == (string)Application.Current.Resources["str_heikouidou"]:
            panning = true;
            break;

        case "拡大縮小": // Zoom
        case var s when s == (string)Application.Current.Resources["str_kakudaishukushou"]:
            zooming = true;
            break;
    }

    if (rotating)
    {
        // viewer must be passed along with current mouse position later
        // Rotation start happens in MouseDown with position
    }
}
#endregion

#region 🔹 Helper: Mouse Move
private void HandleMouseMove(ViewerHandle viewer, MouseEventArgs e, MouseState state)
{
    if (viewer?.NativeHandle == IntPtr.Zero) return;

    int dx = e.X - state.LastPos.X;
    int dy = e.Y - state.LastPos.Y;
    double factor = 1.0 + dx * 0.001;

    // Rotate
    if ((state.LeftRotating && e.Button == MouseButtons.Left) ||
        (state.RightRotating && e.Button == MouseButtons.Right) ||
        (state.WheelRotating && e.Button == MouseButtons.Middle))
    {
        Rotate(viewer.ViewPtr, e.X, e.Y);
    }

    // Pan
    if ((state.LeftPanning && e.Button == MouseButtons.Left) ||
        (state.RightPanning && e.Button == MouseButtons.Right) ||
        (state.WheelPanning && e.Button == MouseButtons.Middle))
    {
        if (dx != 0 || dy != 0)
        {
            Pan(viewer.ViewPtr, dx, -dy);
            state.LastPos = e.Location;
        }
    }

    // Zoom
    if ((state.LeftZoom && e.Button == MouseButtons.Left) ||
        (state.RightZoom && e.Button == MouseButtons.Right) ||
        (state.WheelZoom && e.Button == MouseButtons.Middle))
    {
        Zoom(viewer.ViewPtr, factor);
    }
}
#endregion

#region 🔹 Helper: Mouse Wheel
private void HandleMouseWheel(ViewerHandle viewer, MouseEventArgs e, MouseState state, EnvSousahouhouModel potato)
{
    if (viewer?.NativeHandle == IntPtr.Zero) return;

    bool ctrl = (Control.ModifierKeys & Keys.Control) == Keys.Control;
    bool shift = (Control.ModifierKeys & Keys.Shift) == Keys.Shift;

    double factor = e.Delta > 0 ? 1.2 : 0.8;
    int dx = e.X - state.LastPos.X;
    int dy = e.Y - state.LastPos.Y;

    string action = null;

    // =========================
    // Priority: Ctrl / Shift → WheelRotation2 / 3
    // =========================
    if (ctrl && potato.WheelRotation2Ctrl)
        action = potato.WheelRotation2;
    else if (shift && potato.WheelRotation2Shift)
        action = potato.WheelRotation2;
    else if (ctrl && potato.WheelRotation3Ctrl)
        action = potato.WheelRotation3;
    else if (shift && potato.WheelRotation3Shift)
        action = potato.WheelRotation3;
    else
        action = potato.WheelRotation1;

    // =========================
    // Execute Action
    // =========================
    if (action == (string)Application.Current.Resources["str_kaiten"])
    {
        Rotate(viewer.ViewPtr, e.X, e.Y);
    }
    else if (action == (string)Application.Current.Resources["str_heikouidou"])
    {
        if (dx != 0 || dy != 0)
        {
            Pan(viewer.ViewPtr, dx, -dy);
            state.LastPos = e.Location;
        }
    }
    else if (action == (string)Application.Current.Resources["str_kakudaishukushou"])
    {
        Zoom(viewer.ViewPtr, factor);
    }
}
#endregion

```

# 🥔🍄🍓Super Concise Way of coding 
1. Create the Helper Class
```csharp
using Fw.Models;
using OCCBridge;
using Application = System.Windows.Application;
using static OCCBridge.Potato;
using Control = System.Windows.Forms.Control;
using MouseEventArgs = System.Windows.Forms.MouseEventArgs;

namespace Fw.Helpers
{
    public static class MouseInteraction
    {
        #region 🖱 Mouse State Class
        public class MouseState
        {
            public bool LeftRotating, LeftPanning, LeftZoom;
            public bool RightRotating, RightPanning, RightZoom;
            public bool WheelRotating, WheelPanning, WheelZoom;
            public System.Drawing.Point LastPos = System.Drawing.Point.Empty;

            public void Reset()
            {
                LeftRotating = LeftPanning = LeftZoom =
                RightRotating = RightPanning = RightZoom =
                WheelRotating = WheelPanning = WheelZoom = false;
            }
        }
        #endregion

        #region 🔹 Reset Flags
        public static void ResetMouseFlags(MouseState state) => state.Reset();
        #endregion

        #region 🔹 Set Mouse Action
        public static void SetMouseAction(ViewerHandle viewer, MouseButtons button, bool ctrl, bool shift, EnvSousahouhouModel potato, MouseState state)
        {
            var dragSetting = GetDragSetting(button, ctrl, shift, potato);

            switch (button)
            {
                case MouseButtons.Left:
                    SetActionFlags(dragSetting, ref state.LeftRotating, ref state.LeftPanning, ref state.LeftZoom, viewer);
                    break;

                case MouseButtons.Right:
                    SetActionFlags(dragSetting, ref state.RightRotating, ref state.RightPanning, ref state.RightZoom, viewer);
                    break;

                case MouseButtons.Middle:
                    SetActionFlags(dragSetting, ref state.WheelRotating, ref state.WheelPanning, ref state.WheelZoom, viewer);
                    break;
            }
        }
        #endregion

        #region 🔹 Get Drag Setting
        private static string GetDragSetting(MouseButtons button, bool ctrl, bool shift, EnvSousahouhouModel potato)
        {
            if (button == MouseButtons.Left)
            {
                if (ctrl && potato.LeftDrag2Ctrl) return potato.LeftDrag2;
                if (shift && potato.LeftDrag2Shift) return potato.LeftDrag2;
                if (ctrl && potato.LeftDrag3Ctrl) return potato.LeftDrag3;
                if (shift && potato.LeftDrag3Shift) return potato.LeftDrag3;
                return potato.LeftDrag1;
            }
            else if (button == MouseButtons.Right)
            {
                if (ctrl && potato.RightDrag2Ctrl) return potato.RightDrag2;
                if (shift && potato.RightDrag2Shift) return potato.RightDrag2;
                if (ctrl && potato.RightDrag3Ctrl) return potato.RightDrag3;
                if (shift && potato.RightDrag3Shift) return potato.RightDrag3;
                return potato.RightDrag1;
            }
            else // Middle
            {
                if (ctrl && potato.WheelDrag2Ctrl) return potato.WheelDrag2;
                if (shift && potato.WheelDrag2Shift) return potato.WheelDrag2;
                if (ctrl && potato.WheelDrag3Ctrl) return potato.WheelDrag3;
                if (shift && potato.WheelDrag3Shift) return potato.WheelDrag3;
                return potato.WheelDrag1;
            }
        }
        #endregion

        #region 🔹 Set Flags
        private static void SetActionFlags(string dragSetting, ref bool rotating, ref bool panning, ref bool zooming, ViewerHandle viewer)
        {
            rotating = panning = zooming = false;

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
            }
        }
        #endregion

        #region 🔹 Handle Mouse Move
        public static void HandleMouseMove(ViewerHandle viewer, MouseEventArgs e, MouseState state)
        {
            if (viewer?.NativeHandle == IntPtr.Zero) return;

            int dx = e.X - state.LastPos.X;
            int dy = e.Y - state.LastPos.Y;
            double factor = 1.0 + dx * 0.001;

            if ((state.LeftRotating && e.Button == MouseButtons.Left) ||
                (state.RightRotating && e.Button == MouseButtons.Right) ||
                (state.WheelRotating && e.Button == MouseButtons.Middle))
            {
                Rotate(viewer.ViewPtr, e.X, e.Y);
            }

            if ((state.LeftPanning && e.Button == MouseButtons.Left) ||
                (state.RightPanning && e.Button == MouseButtons.Right) ||
                (state.WheelPanning && e.Button == MouseButtons.Middle))
            {
                if (dx != 0 || dy != 0)
                {
                    Pan(viewer.ViewPtr, dx, -dy);
                    state.LastPos = e.Location;
                }
            }

            if ((state.LeftZoom && e.Button == MouseButtons.Left) ||
                (state.RightZoom && e.Button == MouseButtons.Right) ||
                (state.WheelZoom && e.Button == MouseButtons.Middle))
            {
                Zoom(viewer.ViewPtr, factor);
            }
        }
        #endregion

        #region 🔹 Handle Mouse Wheel
        public static void HandleMouseWheel(ViewerHandle viewer, MouseEventArgs e, MouseState state, EnvSousahouhouModel potato)
        {
            if (viewer?.NativeHandle == IntPtr.Zero) return;

            bool ctrl = (Control.ModifierKeys & Keys.Control) == Keys.Control;
            bool shift = (Control.ModifierKeys & Keys.Shift) == Keys.Shift;

            double factor = e.Delta > 0 ? 1.2 : 0.8;
            int dx = e.X - state.LastPos.X;
            int dy = e.Y - state.LastPos.Y;

            string action;
            if (ctrl && potato.WheelRotation2Ctrl)
                action = potato.WheelRotation2;
            else if (shift && potato.WheelRotation2Shift)
                action = potato.WheelRotation2;
            else if (ctrl && potato.WheelRotation3Ctrl)
                action = potato.WheelRotation3;
            else if (shift && potato.WheelRotation3Shift)
                action = potato.WheelRotation3;
            else
                action = potato.WheelRotation1;

            if (action == (string)Application.Current.Resources["str_kaiten"])
            {
                Rotate(viewer.ViewPtr, e.X, e.Y);
            }
            else if (action == (string)Application.Current.Resources["str_heikouidou"])
            {
                if (dx != 0 || dy != 0)
                {
                    Pan(viewer.ViewPtr, dx, -dy);
                    state.LastPos = e.Location;
                }
            }
            else if (action == (string)Application.Current.Resources["str_kakudaishukushou"])
            {
                Zoom(viewer.ViewPtr, factor);
            }
        }
        #endregion
    }
}

```
2. Usage
```csharp
/ =====================
        // Mouse interactions
        // =====================
        private async Task SetupMouseInteractions(Panel panel, ViewerHandle viewer)
        {
            var mouseState = new MouseInteraction.MouseState();

            var _title = (string)Application.Current.Resources["str_sousahouhou"];
            viewModelSousahouhou = new EnvViewModel<EnvSousahouhouModel>(_title);

            var data = await viewModelSousahouhou.LoadModelAsync<EnvSousahouhouModel>(x => x.Title == _title);
            if (data == null || !data.Any()) return;

            panel.MouseUp += (s, e) => MouseInteraction.ResetMouseFlags(mouseState);
            panel.MouseDown += (s, e) =>
            {
                if (viewer?.NativeHandle == IntPtr.Zero) return;

                mouseState.LastPos = e.Location;
                bool ctrl = (Control.ModifierKeys & Keys.Control) == Keys.Control;
                bool shift = (Control.ModifierKeys & Keys.Shift) == Keys.Shift;

                MouseInteraction.SetMouseAction(viewer, e.Button, ctrl, shift, data.First(), mouseState);
            };
            panel.MouseMove += (s, e) => MouseInteraction.HandleMouseMove(viewer, e, mouseState);
            panel.MouseWheel += (s, e) => MouseInteraction.HandleMouseWheel(viewer, e, mouseState, data.First());
        }
```