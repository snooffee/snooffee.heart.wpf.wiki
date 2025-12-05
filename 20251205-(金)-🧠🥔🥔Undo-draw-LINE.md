The Undo/Redo system will:

1. Track every line added to the CAD scene.
2. Store a **unique `ShapeId`** for each line.
3. Allow **undoing additions** and **redoing undone actions**.
4. Interact with both **C# mouse handling** and **C++ OCCT backend**.

We will implement this in **4 parts**:

* **C# MouseInteractionHelper** (Mouse events + ShapeId assignment)
* **UndoRedoHelper.cs** (Stacks and Undo/Redo logic)
* **C++ LineDrawer / ShapeEraser** (Draw line and erase line using ShapeId)
* **Integration in Mouse Events**

---

## **1️⃣ C# - MouseInteractionHelper Setup**

We need to:

* Assign **ShapeId** to each line when it is created.
* Push new line info to **UndoRedoHelper**.
* Handle Ctrl+Z / Ctrl+Y for undo/redo.

---

### **Step 1: Assign ShapeId on MouseDown**

```csharp
private static int currentShapeId = -1;
public static Dictionary<int, object> _shapeDict = new();

panel.MouseDown += (_, e) =>
{
    mouseState.LastPos = e.Location;
    if (IsLeftButtonClick(e.Button))
    {
        currentShapeId = _shapeDict.Count == 0
            ? 1
            : _shapeDict.Keys.Max() + 1;

        OnMouseDown(viewer.NativeHandle, e.X, e.Y, false, false, currentShapeId);
    }
};
```

**Explanation:**

* Every time the left mouse button is pressed, we generate a new `ShapeId`.
* This ensures **unique tracking** for undo/redo.

---

### **Step 2: Finalize Line on MouseUp**

```csharp
panel.MouseUp += async (_, e) =>
{
    if (IsLeftButtonClick(e.Button))
    {
        OnMouseUp(viewer.NativeHandle, e.X, e.Y, panel.Height, panel.Width, false, currentShapeId);

        int dragStartX = GetDragStartX(viewer.NativeHandle);
        int dragStartY = GetDragStartY(viewer.NativeHandle);

        var lineData = new LineShapeData
        {
            ShapeId = currentShapeId,
            X1 = dragStartX,
            Y1 = dragStartY,
            X2 = e.X,
            Y2 = e.Y
        };

        _shapeDict[currentShapeId] = lineData;

        // ✅ Push new line to UndoRedo stack
        UndoRedoHelper.PushAdd(currentShapeId, lineData);
    }

    currentShapeId = -1;
};
```

**Explanation:**

* When mouse is released, we finalize the line coordinates.
* Store line in `_shapeDict`.
* Push to **Undo stack** with `PushAdd`.

---

### **Step 3: Hook Ctrl+Z / Ctrl+Y for Undo/Redo**

```csharp
panel.KeyDown += async (_, e) =>
{
    if (e.Control && e.KeyCode == Keys.Z)
        await UndoRedoHelper.Undo(viewer);

    if (e.Control && e.KeyCode == Keys.Y)
        await UndoRedoHelper.Redo(viewer);
};
```

**Explanation:**

* Ctrl+Z triggers `Undo`.
* Ctrl+Y triggers `Redo`.
* Works **immediately with the C++ backend**.

---

## **2️⃣ C# - UndoRedoHelper.cs Setup**

This class manages **stacks of actions**.

* `UndoStack` stores actions to undo.
* `RedoStack` stores actions that were undone and can be redone.

```csharp
public static class UndoRedoHelper
{
    private static readonly Stack<CadAction> UndoStack = new();
    private static readonly Stack<CadAction> RedoStack = new();

    private static Dictionary<int, object> _shapeDictRef;
    private static Func<IntPtr, int, bool> _eraseNative;
    private static Func<ViewerHandle, object, Task<int>> _recreate;

    public static void Init(
        Dictionary<int, object> shapeDict,
        Func<IntPtr, int, bool> eraseNativeFunc,
        Func<ViewerHandle, object, Task<int>> recreateFunc)
    {
        _shapeDictRef = shapeDict;
        _eraseNative = eraseNativeFunc;
        _recreate = recreateFunc;
    }

    public static void PushAdd(int shapeId, object shapeData)
    {
        UndoStack.Push(new CadAction
        {
            ActionType = CadActionType.Add,
            ShapeId = shapeId,
            ShapeData = shapeData
        });
        RedoStack.Clear(); // break redo chain
    }

    public static async Task Undo(ViewerHandle viewer)
    {
        if (UndoStack.Count == 0) return;

        var action = UndoStack.Pop();

        switch (action.ActionType)
        {
            case CadActionType.Add:
                _eraseNative(viewer.NativeHandle, action.ShapeId);
                _shapeDictRef.Remove(action.ShapeId);
                RedoStack.Push(new CadAction
                {
                    ActionType = CadActionType.Delete,
                    ShapeId = action.ShapeId,
                    ShapeData = action.ShapeData
                });
                break;

            case CadActionType.Delete:
                int newId = await _recreate(viewer, action.ShapeData);
                _shapeDictRef[newId] = action.ShapeData;
                RedoStack.Push(new CadAction
                {
                    ActionType = CadActionType.Add,
                    ShapeId = newId,
                    ShapeData = action.ShapeData
                });
                break;
        }
    }

    public static async Task Redo(ViewerHandle viewer)
    {
        if (RedoStack.Count == 0) return;

        var action = RedoStack.Pop();

        switch (action.ActionType)
        {
            case CadActionType.Delete:
                int newId = await _recreate(viewer, action.ShapeData);
                _shapeDictRef[newId] = action.ShapeData;
                UndoStack.Push(new CadAction
                {
                    ActionType = CadActionType.Add,
                    ShapeId = newId,
                    ShapeData = action.ShapeData
                });
                break;

            case CadActionType.Add:
                _eraseNative(viewer.NativeHandle, action.ShapeId);
                _shapeDictRef.Remove(action.ShapeId);
                UndoStack.Push(new CadAction
                {
                    ActionType = CadActionType.Delete,
                    ShapeId = action.ShapeId,
                    ShapeData = action.ShapeData
                });
                break;
        }
    }
}
```

**Key Notes:**

* Add → Undo → Deletes line.
* Delete → Undo → Recreates line.
* PushAdd automatically **clears redo stack**.

---

## **3️⃣ C++ Backend Setup**

Your C++ backend handles the actual **drawing and erasing of lines**.

### **Step 1: Draw line with C# ShapeId**

```cpp
Handle(AIS_Shape) LineDrawer::DrawLine(
    Handle(V3d_View) view, System::IntPtr viewerHandlePtr,
    double x1, double y1, double x2, double y2,
    int h, int w, int shapeIdFromCSharp)
{
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull()) return nullptr;

    gp_Pnt p1(x1, y1, 0);
    gp_Pnt p2(x2, y2, 0);

    TopoDS_Edge edge = BRepBuilderAPI_MakeEdge(p1, p2);
    Handle(AIS_Shape) ais = new AIS_Shape(edge);
    native->context->Display(ais, Standard_True);

    // register for undo/redo
    DxfOCC::ShapeEraser::RegisterShapeWithId(ais, shapeIdFromCSharp, viewerHandlePtr);

    native->context->UpdateCurrentViewer();
    return ais;
}
```

---

### **Step 2: Erase line by ShapeId**

```cpp
bool ShapeEraser::Erase(IntPtr viewerHandlePtr, int shapeId)
{
    std::lock_guard<std::mutex> lock(g_shapeMutex);
    auto it = g_shapeMap.find(shapeId);
    if (it == g_shapeMap.end()) return false;

    ShapeEntry& entry = it->second;
    entry.ownerCtx->Remove(entry.ais, Standard_False);
    entry.ownerCtx->UpdateCurrentViewer();
    g_shapeMap.erase(it);
    return true;
}
```

**Explanation:**

* `RegisterShapeWithId` keeps a mapping of **ShapeId → AIS object + context pointer**.
* `Erase` uses this mapping to remove the line.

---

## **4️⃣ Integration Flow**

### **Step-by-step Flow with Icons**

| Event            | Action                                                   | Icon |
| ---------------- | -------------------------------------------------------- | ---- |
| MouseDown (Left) | Generate `ShapeId`                                       | 🎯   |
| MouseMove        | Draw overlay                                             | 🖌️  |
| MouseUp          | Draw final line, save `LineShapeData`, push to UndoStack | ✏️   |
| Ctrl+Z           | Undo last action → call C++ `Erase`                      | ⬅️   |
| Ctrl+Y           | Redo last undone action → call C++ `DrawLine`            | ➡️   |

**Notes:**

* `_shapeDict` ensures lines can be recreated or erased.
* Undo/Redo works **for both C# and C++ layers**.
* `ShapeId` is **key** for tracking shapes.

---

## ✅ **Tips for Debugging**

1. Use `ShapeEraser::DumpRegistry()` to see all registered shapes.
2. Ensure `viewerHandlePtr` is **never null**.
3. Always call `RegisterShapeWithId` **after displaying the AIS object**.

---

```csharp
panel.KeyUp += (_, e) => {
    char keyChar = e.KeyCode switch { Keys.A => 'A', Keys.B => 'B', Keys.C => 'C', Keys.D => 'D', Keys.E => 'E', Keys.F => 'F', Keys.H => 'H', Keys.I => 'I', Keys.K => 'K', Keys.L => 'L', Keys.M => 'M', Keys.O => 'O', Keys.P => 'P', Keys.R => 'R', Keys.S => 'S', Keys.T => 'T', Keys.U => 'U', Keys.Q => 'Q', Keys.W => 'W', Keys.Z => 'Z', Keys.Escape => (char)27, _ => '\0' };
    if (e.KeyCode == Keys.A) 
        ResetView(viewer.NativeHandle, 0, 0); 
    else OnKeyUp(viewer.NativeHandle, (sbyte)keyChar);

    if (e.KeyCode == Keys.J)
    {
        ReadDxfForm readDxfForm = new ReadDxfForm();
        var dxfHelper = new DxfHelper(viewer, readDxfForm.HostPanel, readDxfForm.loadingOverlay);
        dxfHelper.LoadDxfFromDatabaseAndPlotAsync("CAD");
    }
    if (e.Control && e.KeyCode == Keys.Z)
        UndoRedoHelper.Undo(viewer);

    if (e.Control && e.KeyCode == Keys.Y)
        UndoRedoHelper.Redo(viewer);

};
```

- MouseInteractionHelper.cs
```csharp
using DxfOCC;
using Fw.Data;
using Fw.Models;
using Fw.StaticMenu.DynamicMenuItem.ViewModels;
using Fw.Workspace.ShapeDisplay.Forms;
using Livet;
using static DxfOCC.LineDrawer;
using static DxfOCC.MHandler;
using Application = System.Windows.Application;
using Control = System.Windows.Forms.Control;
using MouseEventArgs = System.Windows.Forms.MouseEventArgs;
namespace Fw.Helpers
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
        public static void SetMouseAction(ViewerHandle viewer, MouseButtons button, bool ctrl, bool shift, EnvSousahouhouModel potato, MouseState state)
        {
            var dragSetting = GetDragSetting(button, ctrl, shift, potato);
            zoomdirection = potato.IsChecked;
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
            else if ((state.LeftPanning && isLeftDown) ||
                (state.RightPanning && isRightDown) ||
                (state.WheelPanning && isMiddleDown)) 
                Pan(viewer.ViewPtr, dx, -dy);

            // Zoom
            else if ((state.LeftZoom && isLeftDown) ||
                (state.RightZoom && isRightDown) ||
                (state.WheelZoom && isMiddleDown)) 
                Zoom(viewer.ViewPtr, 1.0 + ((zoomdirection ? 1 : -1) * dy * 0.01));

            // ✅ Update last position only if a button is pressed
            if (isLeftDown || isRightDown || isMiddleDown)
                state.LastPos = e.Location;
        }
        #endregion
        #region 🔹 Handle Mouse Wheel
        public static void HandleMouseWheel(ViewerHandle viewer, MouseEventArgs e, MouseState state, EnvSousahouhouModel potato)
        {
            if (viewer?.NativeHandle == IntPtr.Zero) return;

            bool ctrl = (Control.ModifierKeys & Keys.Control) == Keys.Control;
            bool shift = (Control.ModifierKeys & Keys.Shift) == Keys.Shift;

            zoomdirection = potato.IsChecked;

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
        private static int currentShapeId = -1;
        public static Dictionary<int, object> _shapeDict = new();

        private static async Task<int> RecreateLineAsync(ViewerHandle viewer, object shapeObj)
        {
            // safety
            if (viewer == null || viewer.NativeHandle == IntPtr.Zero)
                return -1;

            if (shapeObj is not CadDataModel data)
                return -1;

            // ======================
            // 1) Generate new ShapeId
            // ======================
            int newShapeId = MouseInteraction._shapeDict.Count == 0
                ? 1
                : MouseInteraction._shapeDict.Keys.Max() + 1;

            // ======================
            // 2) Call native OCCT draw
            // ======================
            // NOTE:
            //     Change this to your REAL native call signature.
            //     I will assume the managed DrawLineAsync exists.

            int h = (int)data.Width;   // thickness
            int w = 1;                 // line type dummy (you can map Type later)

            // ⚠️ IMPORTANT:
            // OCCT DrawLine MUST be executed on UI thread normally.
            // But you can Task.Run if thread-safe.
            await Task.Run(() =>
            {
                LineDrawer.DrawLine(
                    viewer.ViewPtr,               // ⚠ MUST BE FIRST
                    viewer.NativeHandle,       // ⚠ MUST BE SECOND
                    data.Start_x,
                    data.Start_y,
                    data.End_x,
                    data.End_y,
                    h,
                    w,
                    newShapeId
                );
            });


            // ======================
            // 3) Store shape to dictionary
            // ======================
            MouseInteraction._shapeDict[newShapeId] = data;

            // ======================
            // 4) Return ShapeId to UndoRedoHelper
            // ======================
            return newShapeId;
        }

        public static async Task Attach(Panel panel, ViewerHandle viewer, EnvSousahouhouModel model)
        {

            UndoRedoHelper.Init(
                MouseInteraction._shapeDict,
                DxfOCC.ShapeEraser.Erase,
                RecreateLineAsync
            );

            // ✅ Initialize Undo/Redo only ONCE

            ShapeDrawer.ActivateFaceSelection(viewer.NativeHandle);
            Rectangle rubberBand = Rectangle.Empty;
            bool isDragging = false;
            var mouseState = new MouseState();
            bool IsSelecting(MouseButtons btn) =>
                (btn == MouseButtons.Left && mouseState.LeftSelecting) ||
                (btn == MouseButtons.Right && mouseState.RightSelecting) ||
                (btn == MouseButtons.Middle && mouseState.WheelSelecting);
            bool IsLeftButtonClick(MouseButtons btn) => btn == MouseButtons.Left;
            bool IsRightButtonClick(MouseButtons btn) => btn == MouseButtons.Right;
            LineCreated += OnLineCreated;
            panel.BackColor = Color.Transparent;
            panel.MouseDown += (_, e) =>
            {
                mouseState.LastPos = e.Location;
                bool ctrl = (Control.ModifierKeys & Keys.Control) != 0;
                bool shift = (Control.ModifierKeys & Keys.Shift) != 0;
                SetMouseAction(viewer, e.Button, ctrl, shift, model, mouseState);
                if (mouseState.WheelRotating || mouseState.LeftRotating || mouseState.RightRotating)
                    StartRotation(viewer.ViewPtr, e.X, e.Y);
                if (IsLeftButtonClick(e.Button))
                {
                    //int shapeId = EntityDrawerHelper._dxfShapeDict.Keys.Count > 0 ? EntityDrawerHelper._dxfShapeDict.Keys.Max() + 1 : 1;
                    currentShapeId = _shapeDict.Count == 0
                        ? 1
                        : _shapeDict.Keys.Max() + 1;
                    OnMouseDown(viewer.NativeHandle, e.X, e.Y, IsSelecting(e.Button), false, currentShapeId);
                }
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
                    // finalize line
                    OnMouseUp(viewer.NativeHandle, e.X, e.Y, panel.Height, panel.Width, false, currentShapeId);

                    if (IsLineMode(viewer.NativeHandle))
                    {
                        int dragStartX = GetDragStartX(viewer.NativeHandle);
                        int dragStartY = GetDragStartY(viewer.NativeHandle);
                        var lineData = new LineShapeData
                        {
                            ShapeId = currentShapeId,
                            X1 = dragStartX,
                            Y1 = dragStartY,
                            X2 = e.X,
                            Y2 = e.Y
                        };
                        _shapeDict[currentShapeId] = lineData;
                        UndoRedoHelper.PushAdd(currentShapeId, lineData);
                    }
                }
                else if (IsRightButtonClick(e.Button))
                {
                    // right-click selection only, no undo action
                    OnMouseUp(viewer.NativeHandle, e.X, e.Y, panel.Height, panel.Width, true, currentShapeId);
                    SaveAllLinesToDatabase();
                }

                currentShapeId = -1;
                ResetMouseFlags(mouseState);
            };

            panel.MouseWheel += (_, e) =>
            {
                HandleMouseWheel(viewer, e, mouseState, model);
            };
            panel.MouseEnter += (s, e) => panel.Focus();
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
                char keyChar = e.KeyCode switch { Keys.K => 'K', _ => '\0' };
                OnKeyDown(viewer.NativeHandle, (sbyte)keyChar);

            };
            panel.KeyUp += (_, e) => {
                char keyChar = e.KeyCode switch { Keys.A => 'A', Keys.B => 'B', Keys.C => 'C', Keys.D => 'D', Keys.E => 'E', Keys.F => 'F', Keys.H => 'H', Keys.I => 'I', Keys.K => 'K', Keys.L => 'L', Keys.M => 'M', Keys.O => 'O', Keys.P => 'P', Keys.R => 'R', Keys.S => 'S', Keys.T => 'T', Keys.U => 'U', Keys.Q => 'Q', Keys.W => 'W', Keys.Z => 'Z', Keys.Escape => (char)27, _ => '\0' };
                if (e.KeyCode == Keys.A) 
                    ResetView(viewer.NativeHandle, 0, 0); 
                else OnKeyUp(viewer.NativeHandle, (sbyte)keyChar);

                if (e.KeyCode == Keys.J)
                {
                    ReadDxfForm readDxfForm = new ReadDxfForm();
                    var dxfHelper = new DxfHelper(viewer, readDxfForm.HostPanel, readDxfForm.loadingOverlay);
                    dxfHelper.LoadDxfFromDatabaseAndPlotAsync("CAD");
                }
                if (e.Control && e.KeyCode == Keys.Z)
                    UndoRedoHelper.Undo(viewer);

                if (e.Control && e.KeyCode == Keys.Y)
                    UndoRedoHelper.Redo(viewer);

            };
        }

        public static List<CadDataModel> newItems = new List<CadDataModel>();
        public static Stack<CadDataModel> undoStack = new Stack<CadDataModel>();
        public static Stack<CadDataModel> redoStack = new Stack<CadDataModel>();
        private static void OnLineCreated(
            double x1, double y1, double z1,
            double x2, double y2, double z2,
            int r, int g, int b,
            double thickness,
            string lineType)
        {
            Color color = Color.FromArgb(r, g, b);

            var newItem = new CadDataModel
            {
                Title = "CAD",
                Spec = "CAD",
                Start_x = x1,
                Start_y = y1,
                Start_z = z1,
                End_x = x2,
                End_y = y2,
                End_z = z2,
                Width = thickness,
                Type = lineType,
                Deleteable = 0
            };
            // add to list
            newItems.Add(newItem);

            // push to undo stack
            undoStack.Push(newItem);

            // clear redo stack (standard undo logic)
            redoStack.Clear();
        }
        private static async Task SaveAllLinesToDatabase()
        {
            if (newItems.Count == 0) return;
            await new EnvViewModel<CadDataModel>("").AddtoTempDatabase(newItems);
            newItems.Clear();
        }

        public static void HandleMouseHover(ViewerHandle viewer, MouseEventArgs e, MouseState state)
        {
            if (viewer?.NativeHandle == IntPtr.Zero || viewer.ViewPtr == IntPtr.Zero) return;

            // Get 2D screen coordinates
            int x = e.X;
            int y = e.Y;

            // Check for intersection (ray pick) and highlight the circle
            //HighlightCircleUnderMouse(viewer, x, y);
        }
        #endregion
    }
}
```

- UndoRedoHelper.cs
```csharp
using DxfOCC;
using System;
using System.Collections.Generic;
using System.Threading.Tasks;

namespace Fw.Helpers
{
    public enum CadActionType
    {
        Add,    // user added an object
        Delete  // user deleted an existing object
    }

    public class CadAction
    {
        public CadActionType ActionType { get; set; }
        public int ShapeId { get; set; }
        public object ShapeData { get; set; }   // store LineShapeData or CadDataModel
    }

    public class LineShapeData
    {
        public int ShapeId { get; set; }
        public double X1 { get; set; }
        public double Y1 { get; set; }
        public double X2 { get; set; }
        public double Y2 { get; set; }
    }

    public static class UndoRedoHelper
    {
        private static readonly Stack<CadAction> UndoStack = new();
        private static readonly Stack<CadAction> RedoStack = new();

        private static Dictionary<int, object> _shapeDictRef;
        private static Func<IntPtr, int, bool> _eraseNative;
        private static Func<ViewerHandle, object, Task<int>> _recreate;

        /// <summary>
        /// MUST call once at application startup.
        /// Inject dictionary, erase function, and recreate delegate.
        /// </summary>
        public static void Init(
            Dictionary<int, object> shapeDict,
            Func<IntPtr, int, bool> eraseNativeFunc,
            Func<ViewerHandle, object, Task<int>> recreateFunc)
        {
            _shapeDictRef = shapeDict;
            _eraseNative = eraseNativeFunc;
            _recreate = recreateFunc;
        }

        /// <summary>
        /// After a new CAD element is added to the scene.
        /// </summary>
        public static void PushAdd(int shapeId, object shapeData)
        {
            UndoStack.Push(new CadAction
            {
                ActionType = CadActionType.Add,
                ShapeId = shapeId,
                ShapeData = shapeData
            });

            // break redo chain
            RedoStack.Clear();
        }

        /// <summary>
        /// UNDO last action.
        /// </summary>
        public static async Task Undo(ViewerHandle viewer)
        {
            if (UndoStack.Count == 0)
                return;

            var action = UndoStack.Pop();

            switch (action.ActionType)
            {
                case CadActionType.Add:
                    {
                        // 1) Erase shape
                        _eraseNative(viewer.NativeHandle, action.ShapeId);

                        // 2) Remove from dictionary (ONE dictionary only)
                        _shapeDictRef.Remove(action.ShapeId);

                        // 3) Push to redo stack
                        RedoStack.Push(new CadAction
                        {
                            ActionType = CadActionType.Delete,
                            ShapeId = action.ShapeId,
                            ShapeData = action.ShapeData
                        });

                        break;
                    }

                case CadActionType.Delete:
                    {
                        // Recreate shape (NEVER reuse ShapeId!)
                        int newId = await _recreate(viewer, action.ShapeData);

                        // Update dictionary
                        _shapeDictRef[newId] = action.ShapeData;

                        // Push inverse action
                        RedoStack.Push(new CadAction
                        {
                            ActionType = CadActionType.Add,
                            ShapeId = newId,           // IMPORTANT: USE newId
                            ShapeData = action.ShapeData
                        });

                        break;
                    }
            }
        }

        /// <summary>
        /// REDO last undone action.
        /// </summary>
        public static async Task Redo(ViewerHandle viewer)
        {
            if (RedoStack.Count == 0)
                return;

            var action = RedoStack.Pop();

            switch (action.ActionType)
            {
                case CadActionType.Delete:
                    {
                        int newId = await _recreate(viewer, action.ShapeData);

                        _shapeDictRef[newId] = action.ShapeData;

                        UndoStack.Push(new CadAction
                        {
                            ActionType = CadActionType.Add,
                            ShapeId = newId,          // IMPORTANT!
                            ShapeData = action.ShapeData
                        });

                        break;
                    }

                case CadActionType.Add:
                    {
                        _eraseNative(viewer.NativeHandle, action.ShapeId);
                        _shapeDictRef.Remove(action.ShapeId);

                        UndoStack.Push(new CadAction
                        {
                            ActionType = CadActionType.Delete,
                            ShapeId = action.ShapeId,
                            ShapeData = action.ShapeData
                        });

                        break;
                    }
            }
        }
    }
}

```

- ShapeEraser.h
```cpp
#pragma once

#include <AIS_InteractiveObject.hxx>
#include <V3d_View.hxx>
#include <Windows.h>  // IntPtr type in C++/CLI

namespace DxfOCC
{
    public ref class ShapeEraser
    {
    public:
        static int  RegisterShapeWithId(Handle(AIS_InteractiveObject) ais, int shapeId, System::IntPtr ctxPtr);
        static bool Erase(System::IntPtr ctxPtr, int shapeId);
        static bool UnregisterShape(int shapeId);

        static Handle(AIS_InteractiveObject) GetShape(int shapeId);
        static void DumpRegistry();
    };
}

```

- ShapeEraser.cpp
```cpp
// ShapeEraser.cpp
#include "pch.h"
#include "ShapeEraser.h"

#include <AIS_InteractiveObject.hxx>
#include <AIS_InteractiveContext.hxx>
#include <V3d_Viewer.hxx>

#include <unordered_map>
#include <mutex>
#include <iostream>
#include <map>
#include "NativeViewerHandle.h"

using namespace System;

namespace DxfOCC
{
    // entry that stores AIS handle + owner context pointer
    struct ShapeEntry
    {
        Handle(AIS_InteractiveObject) ais;
        AIS_InteractiveContext* ownerCtx = nullptr;
    };

    // single global registry (one definition only)
    static std::map<int, ShapeEntry> g_shapeMap;
    static std::mutex g_shapeMutex;



    // -------------------------
    // RegisterShapeWithId
    // -------------------------
    int ShapeEraser::RegisterShapeWithId(
        Handle(AIS_InteractiveObject) ais,
        int shapeId,
        IntPtr nativePtr     // <-- changed name, same IntPtr type
    )
    {
        if (ais.IsNull() || shapeId <= 0) return 0;

        // =======================================
        // Convert from IntPtr to our actual native handle
        // =======================================
        NativeViewerHandle* nh = nullptr;
        if (nativePtr != IntPtr::Zero)
            nh = static_cast<NativeViewerHandle*>(nativePtr.ToPointer());

        if (!nh || !nh->context)
        {
#ifdef _DEBUG
            std::cout << "[RegisterShape] FAILED missing viewer context" << std::endl;
#endif
            return 0;
        }

        AIS_InteractiveContext* ctx = nh->context.get();


        // =======================================
        // Store in our map
        // =======================================
        std::lock_guard<std::mutex> lock(g_shapeMutex);

        ShapeEntry entry;
        entry.ais = ais;
        entry.ownerCtx = ctx;

        g_shapeMap[shapeId] = entry;

#ifdef _DEBUG
        std::cout << "[RegisterShape] id=" << shapeId
            << " ais=" << (void*)ais.get()
            << " ctx=" << ctx
            << std::endl;
#endif

        return shapeId;
    }
    // -------------------------
    // GetShape
    // -------------------------
    Handle(AIS_InteractiveObject) ShapeEraser::GetShape(int shapeId)
    {
        std::lock_guard<std::mutex> lock(g_shapeMutex);

        auto it = g_shapeMap.find(shapeId);
        if (it == g_shapeMap.end()) return nullptr;

        return it->second.ais;
    }

    // -------------------------
    // Erase
    // -------------------------
    bool ShapeEraser::Erase(IntPtr viewerHandlePtr, int shapeId)
    {
        std::lock_guard<std::mutex> lock(g_shapeMutex);

        auto it = g_shapeMap.find(shapeId);
        if (it == g_shapeMap.end())
        {
#ifdef _DEBUG
            std::cout << "[Erase] id not found: " << shapeId << std::endl;
#endif
            return false;
        }

        ShapeEntry& entry = it->second;

        AIS_InteractiveObject* ais = entry.ais.get();
        AIS_InteractiveContext* ctx = entry.ownerCtx;    /// <<< IMPORTANT FIX

        if (!ctx || !ais)
        {
#ifdef _DEBUG
            std::cout << "[Erase] missing ctx or ais" << std::endl;
#endif
            return false;
        }

#ifdef _DEBUG
        std::cout << "[Erase] id=" << shapeId
            << " ctx=" << ctx
            << " ais=" << (void*)ais
            << std::endl;
#endif

        // 🔥 This now works 100%
        ctx->Remove(entry.ais, Standard_False);
        ctx->UpdateCurrentViewer();

        g_shapeMap.erase(it);
        return true;
    }


    // -------------------------
    // UnregisterShape
    // -------------------------
    bool ShapeEraser::UnregisterShape(int shapeId)
    {
        std::lock_guard<std::mutex> lock(g_shapeMutex);
        return (g_shapeMap.erase(shapeId) > 0);
    }

    // -------------------------
    // DumpRegistry
    // -------------------------
    void ShapeEraser::DumpRegistry()
    {
#ifdef _DEBUG
        std::lock_guard<std::mutex> lock(g_shapeMutex);
        std::cout << "===== SHAPE REGISTRY =====\n";
        for (auto& p : g_shapeMap)
        {
            std::cout << "id=" << p.first
                << " ais=" << (void*)p.second.ais.get()
                << " ctx=" << p.second.ownerCtx
                << "\n";
        }
        std::cout << "==========================\n";
#endif
    }
}

```

- LineDrawer.cpp
```cpp
#include "pch.h"
#include "NativeViewerHandle.h"
#include "LineDrawer.h"
#include "ShapeDrawer.h"
#include "ViewHelper.h"
#include "ShapeEraser.h"
#include <AIS_InteractiveContext.hxx>
#include <GC_MakeSegment.hxx>
#include <BRepBuilderAPI_MakeEdge.hxx>
#include <V3d_Viewer.hxx>
#include <V3d_View.hxx>
#include <AIS_Shape.hxx>
#include <TopoDS_Edge.hxx>
#include <BRepAlgoAPI_Section.hxx>
#include <Font_BRepTextBuilder.hxx>
#include <BRepBuilderAPI_MakeWire.hxx>
#include <BRep_Tool.hxx>
#include <TopExp.hxx>
#include <TopoDS.hxx>
#include <Prs3d_Drawer.hxx>
#include <Prs3d_LineAspect.hxx>
#include <Quantity_Color.hxx>
#include <iostream>
#include "MHelper.h"
#include <BRepBuilderAPI_MakeFace.hxx>
using namespace DxfOCC::MHelper;
using namespace DxfOCC;
using namespace ViewHelper;
array<int>^ LineDrawer::DrawLineBatch(System::IntPtr viewerHandlePtr,array<double>^ x1, array<double>^ y1, array<double>^ z1,array<double>^ x2, array<double>^ y2, array<double>^ z2,array<System::String^>^ lineTypes,array<int>^ r, array<int>^ g, array<int>^ b,array<double>^ transparency)
{
    if (viewerHandlePtr == System::IntPtr::Zero)return gcnew array<int>(0);
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull())return gcnew array<int>(0);
    Handle(AIS_InteractiveContext) ctx = native->context;
    int n = x1->Length;
    auto ids = gcnew array<int>(n);
    for (int i = 0; i < n; ++i)
    {
        gp_Pnt p1(x1[i], y1[i], 0);
        gp_Pnt p2(x2[i], y2[i], 0);
        if (p1.IsEqual(p2, 1e-9)) { ids[i] = 0; continue; }
        GC_MakeSegment seg(p1, p2);
        if (!seg.IsDone()) { ids[i] = 0; continue; }
        Handle(Geom_TrimmedCurve) geomLine = seg.Value();
        Handle(AIS_Shape) aisLine = new AIS_Shape(BRepBuilderAPI_MakeEdge(geomLine));
        aisLine->SetDisplayMode(AIS_WireFrame);
        Aspect_TypeOfLine occType = Aspect_TOL_SOLID;
        if (lineTypes != nullptr && i < lineTypes->Length && lineTypes[i] != nullptr)
        {
            System::String^ s = lineTypes[i]->Trim()->ToUpperInvariant();
            if (s->IndexOf("DASH") >= 0)         occType = Aspect_TOL_DASH;
            else if (s->IndexOf("DASHED1") >= 0)     occType = Aspect_TOL_DASH;
            else if (s->IndexOf("DASHED2") >= 0)     occType = Aspect_TOL_DASH;
            else if (s->IndexOf("DOT") >= 0)     occType = Aspect_TOL_DOT;
            else if (s->IndexOf("CENTER") >= 0)  occType = Aspect_TOL_DOTDASH;
            else if (s->IndexOf("CENTER1") >= 0)  occType = Aspect_TOL_DOTDASH;
            else if (s->IndexOf("CENTER2") >= 0)  occType = Aspect_TOL_DOTDASH;
            else                                occType = Aspect_TOL_SOLID;
        }
        double dr = (r != nullptr && i < r->Length) ? (double)r[i] / 255.0 : 0.5;
        double dg = (g != nullptr && i < g->Length) ? (double)g[i] / 255.0 : 0.5;
        double db = (b != nullptr && i < b->Length) ? (double)b[i] / 255.0 : 0.5;
        Quantity_Color qcol(dr, dg, db, Quantity_TOC_RGB);
        Handle(Prs3d_Drawer) drawer = aisLine->Attributes();
        Handle(Prs3d_LineAspect) lineAsp =new Prs3d_LineAspect(qcol, occType, 1.0);
        drawer->SetWireAspect(lineAsp);
        aisLine->SetAttributes(drawer);
        ctx->Display(aisLine, Standard_False);
        ctx->SetColor(aisLine, qcol, Standard_False);
        aisLine->Attributes()->SetLineAspect(lineAsp);
        ctx->Redisplay(aisLine, Standard_False);
        ids[i] = (int)aisLine.get();
        native->persistedLines.push_back(aisLine);
    }
    ctx->UpdateCurrentViewer();
    return ids;
}
System::IntPtr LineDrawer::MakeLine(double x1, double y1, double z1, double x2, double y2, double z2)
{
    gp_Pnt p1(x1, y1, z1), p2(x2, y2, z2);
    Handle(AIS_Shape) shape = new AIS_Shape(BRepBuilderAPI_MakeEdge(p1, p2));
    return System::IntPtr(shape.get());
}
gp_Pnt GetPointOnPlaneSafe(NativeViewerHandle* native, Handle(V3d_View) view, int mouseX, int mouseY)
    {
        if (!native->isPlaneMode)
            return ShapeDrawer::ScreenToWorld(view, mouseX, mouseY);

        return Get3DPntOnPlane(view, native->planeOrigin, native->planeNormal, mouseX, mouseY);
    }
void ResolveLineEndpoints(
    NativeViewerHandle* native,
    Handle(V3d_View) view,
    int dragStartX, int dragStartY,
    int dragEndX, int dragEndY,
    gp_Pnt& outStart, gp_Pnt& outEnd)
{
    // -------------------------
    // 1. BEGIN: Get original points
    // -------------------------
    if (native->isPlaneMode) {
        outStart = native->dragStartPoint;
    }
    else
    {
        // Non-plane mode → use last endpoint of previous line
        if (!native->currentLoopTopoEdges.empty())
        {
            TopoDS_Edge lastEdge = native->currentLoopTopoEdges.back();
            outStart = BRep_Tool::Pnt(TopExp::LastVertex(lastEdge));
        }
        else
        {
            // fallback if no previous line exists
            outStart = ShapeDrawer::ScreenToWorld(view, dragStartX, dragStartY);
        }
    }

    if (native->isSnapMode && native->hasFirstLoopPoint)
        outEnd = native->firstLoopPoint;
    else
        outEnd = GetPointOnPlaneSafe(native, view, dragEndX, dragEndY);

    // -------------------------
    // 2. STRAIGHT LINE MODE 
    // -------------------------
    if (native->isStraightLineMode)
    {
        gp_Pnt s = outStart;
        gp_Pnt e = outEnd;

        double dx = e.X() - s.X();
        double dy = e.Y() - s.Y();
        double dz = e.Z() - s.Z();  // keep plane direction

        // Determine horizontal OR vertical
        if (std::abs(dx) >= std::abs(dy))
        {
            // Horizontal line → lock Y,Z
            outEnd.SetY(s.Y());
            outEnd.SetZ(s.Z());
        }
        else
        {
            // Vertical line → lock X,Z
            outEnd.SetX(s.X());
            outEnd.SetZ(s.Z());
        }
    }
}

bool ShouldCloseLoop(NativeViewerHandle* native)
{
    return native->isSnapMode && native->hasFirstLoopPoint;
}
LineResult MakeEdgeVisual(Handle(AIS_InteractiveContext) ctx, const gp_Pnt& a, const gp_Pnt& b)
{
    LineResult lr;
    TopoDS_Edge edge;
    try {
        edge = ShapeDrawer::CreateEdgeSafe(a, b);
    }
    catch (...) {
        BRepBuilderAPI_MakeEdge me(a, b);
        edge = me.Edge();
    }
    Handle(AIS_Shape) aisLine = new AIS_Shape(edge);
    aisLine->SetDisplayMode(AIS_WireFrame);
    Quantity_Color white(Quantity_NOC_RED);
    Handle(Prs3d_LineAspect) aspect = new Prs3d_LineAspect(white, Aspect_TOL_SOLID, 1.0);
    Handle(Prs3d_Drawer) drawer = aisLine->Attributes();
    drawer->SetWireAspect(aspect);
    aisLine->SetAttributes(drawer);
    ctx->Display(aisLine, Standard_False);
    ctx->Redisplay(aisLine, Standard_False);
    lr.ais = aisLine;
    lr.edge = edge;
    return lr;
}
// =============================
// EXTRACT LINE ENDPOINTS
// =============================
bool ExtractLinePoints(const TopoDS_Edge& edge,
    double& x1, double& y1, double& z1,
    double& x2, double& y2, double& z2)
{
    if (edge.IsNull()) return false;

    Standard_Real f, l;
    Handle(Geom_Curve) curve = BRep_Tool::Curve(edge, f, l);
    if (curve.IsNull()) return false;

    gp_Pnt p1 = curve->Value(f);
    gp_Pnt p2 = curve->Value(l);

    x1 = p1.X();  y1 = p1.Y();  z1 = p1.Z();
    x2 = p2.X();  y2 = p2.Y();  z2 = p2.Z();
    return true;
}
void SendLineToCSharp(Handle(AIS_Shape) ais,
    double x1, double y1, double z1,
    double x2, double y2, double z2)
{
    if (ais.IsNull()) return;

    Handle(Prs3d_Drawer) drawer = ais->Attributes();
    Handle(Prs3d_LineAspect) wireAspect = drawer->WireAspect();

    int r = 255, g = 0, b = 0;        // default red
    double thickness = 1.0;
    System::String^ lineType = "Solid";

    if (!wireAspect.IsNull())
    {
        Handle(Graphic3d_AspectLine3d) aspLine = wireAspect->Aspect();
        if (!aspLine.IsNull())
        {
            Quantity_Color col = aspLine->Color();
            r = (int)(col.Red() * 255);
            g = (int)(col.Green() * 255);
            b = (int)(col.Blue() * 255);

            thickness = aspLine->Width();

            switch (aspLine->Type())
            {
            case Aspect_TOL_SOLID:       lineType = "Solid"; break;
            case Aspect_TOL_DASH:        lineType = "Dash"; break;
            case Aspect_TOL_DOT:         lineType = "Dot"; break;
            default:                     lineType = "Solid"; break;
            }
        }
    }

    DxfOCC::LineDrawer::RaiseLineCreated(
        x1, y1, z1,
        x2, y2, z2,
        r, g, b,
        thickness,
        lineType
    );
}

void PersistSegment(NativeViewerHandle* native, const LineResult& lr)
{
    if (lr.ais.IsNull()) return;
    native->currentLoopAISLines.push_back(lr.ais);
    native->persistedLines.push_back(lr.ais);
    native->currentLoopTopoEdges.push_back(lr.edge);
    if (native->isPlaneMode)
    {
        gp_Pnt last = BRep_Tool::Pnt(TopExp::LastVertex(lr.edge));
        native->dragStartPoint = last;
    }
}
TopoDS_Face BuildFaceFromEdges(const std::vector<TopoDS_Edge>& edges)
{
    if (edges.empty()) return TopoDS_Face();
    BRepBuilderAPI_MakeWire wireBuilder;
    for (const auto& e : edges) wireBuilder.Add(e);
    if (!wireBuilder.IsDone()) return TopoDS_Face();
    TopoDS_Wire wire = wireBuilder.Wire();
    BRepBuilderAPI_MakeFace faceBuilder(wire);
    if (!faceBuilder.IsDone()) return TopoDS_Face();
    return faceBuilder.Face();
}
std::vector<TopoDS_Edge> OrderEdgesFromStart(const std::vector<TopoDS_Edge>& edges, const gp_Pnt& startPnt)
{
    std::vector<TopoDS_Edge> ordered;
    if (edges.empty()) return ordered;

    double tol = 1e-6;
    ordered.reserve(edges.size());
    std::vector<bool> used(edges.size(), false);
    gp_Pnt last = startPnt;

    for (size_t pass = 0; pass < edges.size(); ++pass)
    {
        bool found = false;
        for (size_t i = 0; i < edges.size(); ++i)
        {
            if (used[i]) continue;
            TopoDS_Edge e = edges[i];
            gp_Pnt s = BRep_Tool::Pnt(TopExp::FirstVertex(e));
            gp_Pnt t = BRep_Tool::Pnt(TopExp::LastVertex(e));

            if (s.IsEqual(last, tol))
            {
                ordered.push_back(e);
                last = t;
                used[i] = true;
                found = true;
                break;
            }
            if (t.IsEqual(last, tol))
            {
                TopoDS_Edge rev = TopoDS::Edge(e.Reversed());
                ordered.push_back(rev);
                last = BRep_Tool::Pnt(TopExp::LastVertex(rev));
                used[i] = true;
                found = true;
                break;
            }
        }
        if (!found) break;
    }
    for (size_t i = 0; i < edges.size(); ++i) if (!used[i]) ordered.push_back(edges[i]);
    if (!ordered.empty())
    {
        gp_Pnt lastEndpoint = BRep_Tool::Pnt(TopExp::LastVertex(ordered.back()));
        if (!lastEndpoint.IsEqual(startPnt, 1e-6))
        {
            TopoDS_Edge closing = ShapeDrawer::CreateEdgeSafe(lastEndpoint, startPnt);
            ordered.push_back(closing);
        }
    }
    return ordered;
}
Handle(AIS_Shape) FinalizeLoop(NativeViewerHandle* native)
{
    if (native->currentLoopTopoEdges.empty())
        return nullptr;

    Handle(AIS_Shape) resultShape = nullptr;

    if (native->isPlaneMode)
    {
        // ------- Build face -------
        TopoDS_Face face = BuildFaceFromEdges(native->currentLoopTopoEdges);
        if (face.IsNull()) return nullptr;

        Handle(AIS_Shape) aisFace = new AIS_Shape(face);
        aisFace->SetColor(Quantity_NOC_RED);
        aisFace->SetTransparency(0.2);
        native->context->Display(aisFace, Standard_True);

        resultShape = aisFace;
    }
    else
    {
        // ------- Build wire -------
        std::vector<TopoDS_Edge> ordered =
            OrderEdgesFromStart(native->currentLoopTopoEdges, native->firstLoopPoint);

        if (ordered.empty()) return nullptr;

        BRepBuilderAPI_MakeWire wb;
        for (const TopoDS_Edge& e : ordered)
            wb.Add(e);

        if (!wb.IsDone()) return nullptr;

        TopoDS_Wire wire = wb.Wire();

        Handle(AIS_Shape) aisWire = new AIS_Shape(wire);
        aisWire->SetDisplayMode(AIS_WireFrame);

        Quantity_Color white(Quantity_NOC_RED);
        Handle(Prs3d_LineAspect) asp = new Prs3d_LineAspect(white, Aspect_TOL_SOLID, 1.0);

        Handle(Prs3d_Drawer) dr = aisWire->Attributes();
        dr->SetWireAspect(asp);
        aisWire->SetAttributes(dr);

        native->context->Display(aisWire, Standard_True);

        resultShape = aisWire;
    }

    // ------- COMMON CLEANUP SECTION -------
    for (auto& seg : native->currentLoopAISLines)
        if (!seg.IsNull()) native->context->Remove(seg, Standard_False);

    native->currentLoopAISLines.clear();
    native->currentLoopTopoEdges.clear();

    native->persistedLines.clear();
    native->persistedLines.push_back(resultShape);

    native->isSnapMode = false;
    native->hasFirstLoopPoint = false;

    ClearCreateEntity(native);

    return resultShape;
}
Handle(AIS_Shape) LineDrawer::DrawLine(
    Handle(V3d_View) view,System::IntPtr viewerHandlePtr,
    double dragStartX,
    double dragStartY,
    double dragEndX,
    double dragEndY,
    int h,
    int w,
    int shapeIdFromCSharp
)
{
    if (viewerHandlePtr == System::IntPtr::Zero) return nullptr;
    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull()) return nullptr;
    gp_Pnt start, end;
    ResolveLineEndpoints(native, view, (int)dragStartX, (int)dragStartY, (int)dragEndX, (int)dragEndY, start, end);
    if (start.IsEqual(end, 1e-9)) return nullptr;
    Handle(AIS_InteractiveContext) ctx = native->context;
    LineResult lr = MakeEdgeVisual(ctx, start, end);
    PersistSegment(native, lr);

    // ======= SEND LINE DATA TO C# ========
    double x1, y1, z1, x2, y2, z2;
    if (ExtractLinePoints(lr.edge, x1, y1, z1, x2, y2, z2))
    {
        SendLineToCSharp(lr.ais, x1, y1, z1, x2, y2, z2);
    }

    if (ShouldCloseLoop(native))return FinalizeLoop(native);
    return lr.ais;
}
int LineDrawer::DrawLine(
    IntPtr viewPtr,
    IntPtr viewerHandlePtr,
    double x1, double y1, double x2, double y2,
    int h, int w, int shapeId)
{
    Handle(V3d_View) view = reinterpret_cast<V3d_View*>(viewPtr.ToPointer());
    AIS_InteractiveContext* ctx = reinterpret_cast<AIS_InteractiveContext*>(viewerHandlePtr.ToPointer());

    // build GEOM curve
    gp_Pnt p1(x1, y1, 0);
    gp_Pnt p2(x2, y2, 0);

    Handle(Geom_TrimmedCurve) curve = GC_MakeSegment(p1, p2);
    TopoDS_Edge edge = BRepBuilderAPI_MakeEdge(curve);

    Handle(AIS_Shape) ais = new AIS_Shape(edge);
    ctx->Display(ais, Standard_True);

    // register for undo/redo
    DxfOCC::ShapeEraser::RegisterShapeWithId(ais, shapeId, viewerHandlePtr);

    ctx->UpdateCurrentViewer();
    return shapeId;
}

```

- LineDrawer.h
```cpp
#pragma once
#include <vcclr.h>
using namespace System;
#include <AIS_Shape.hxx>
#include <TopoDS_Edge.hxx>
#include <TopoDS.hxx>
#include <BRepBuilderAPI_MakeEdge.hxx>


namespace DxfOCC
{
    struct LineResult
    {
        Handle(AIS_Shape) ais;
        TopoDS_Edge edge;
    };
    class NativeViewerHandle;

    public ref class LineDrawer
    {
    public:
        delegate void LineCreatedDelegate(
            double x1, double y1, double z1,
            double x2, double y2, double z2,
            int r, int g, int b,
            double thickness,
            System::String^ lineType
        );

        static event LineCreatedDelegate^ LineCreated;

        static void RaiseLineCreated(
            double x1, double y1, double z1,
            double x2, double y2, double z2,
            int r, int g, int b,
            double thickness,
            System::String^ lineType)
        {
            LineCreated(x1, y1, z1, x2, y2, z2, r, g, b, thickness, lineType);
        }
        static Handle(AIS_Shape) DrawLine(Handle(V3d_View) view, IntPtr viewerHandlePtr, double dragStartX, double dragStartY, double dragEndX, double dragEndY, int h, int w, int shapeIdFromCSharp);
        static int DrawLine(
            IntPtr viewPtr,
            IntPtr viewerHandlePtr,
            double x1,
            double y1,
            double x2,
            double y2,
            int h,
            int w,
            int shapeId
        );
        static array<int>^ DrawLineBatch(IntPtr ctxPtr,array<double>^ x1, array<double>^ y1, array<double>^ z1,array<double>^ x2, array<double>^ y2, array<double>^ z2,array<System::String^>^ lineTypes,array<int>^ r, array<int>^ g, array<int>^ b,array<double>^ transparency);
        static System::IntPtr MakeLine(double x1, double y1, double z1, double x2, double y2, double z2);
    private:
    };
}

```

- MHelper.cpp
```cpp
#include "pch.h"
#include "MHelper.h"
#include "GeometryHelper.h"
#include "LineDrawer.h"
#include "CircleDrawer.h"
#include "EllipseDrawer.h"
#include "ViewHelper.h"
#include "ShapeDrawer.h"
#include "ShapeExtruder.h"
#include "SBOperator.h"
#include "MateHelper.h"
#include "NativeViewerHandle.h"
#include "TextDrawer.h"
#include "DimensionHelper.h"
#include <TopoDS.hxx>
#include "MCursor.h"
#include "Print.h"
#include <BRepBuilderAPI_Transform.hxx>
#include <BRepBndLib.hxx>
#include <BRepAdaptor_Curve.hxx>
#include <BRepBuilderAPI_MakeEdge.hxx>
#include <BRepBuilderAPI_MakeWire.hxx>
#include "RectangleDrawer.h"
#include <Geom_Plane.hxx>
#include <Geom_Surface.hxx>
#include <BRep_Tool.hxx>
#include <gp_Ax1.hxx>
#include <StdSelect_FaceFilter.hxx>
#include <GC_MakeArcOfCircle.hxx>
#include <BRepFilletAPI_MakeFillet2d.hxx>
#include <BRepFilletAPI_MakeFillet.hxx>
#include "ShapeEraser.h"

using namespace DxfOCC;

using namespace GeometryHelper;

using namespace ViewHelper;

using namespace MateHelper;

namespace DxfOCC 
{
   namespace MHelper 
   {
       gp_Pnt SnapStraight(const gp_Pnt& s, const gp_Pnt& e)
       {
           gp_Pnt r = e;
           double dx = e.X() - s.X();
           double dy = e.Y() - s.Y();

           if (std::abs(dx) >= std::abs(dy))
           {
               // Horizontal → lock Y and Z
               r.SetY(s.Y());
               r.SetZ(s.Z());
           }
           else
           {
               // Vertical → lock X and Z
               r.SetX(s.X());
               r.SetZ(s.Z());
           }
           return r;
       }
       gp_Pnt Get3DPntOnPlane(const Handle(V3d_View)& view,const gp_Pnt& planeOrigin,const gp_Dir& planeNormal,int xPixel, int yPixel)
       {
           // Screen → eye ray
           Standard_Real xEye, yEye, zEye;
           Standard_Real xDir, yDir, zDir;

           view->Convert(xPixel, yPixel, xEye, yEye, zEye);
           view->Proj(xDir, yDir, zDir);

           gp_Pnt eye(xEye, yEye, zEye);
           gp_Dir dir(gp_Vec(xDir, yDir, zDir));
           gp_Vec l(eye, eye.Translated(dir));

           // Line-plane intersection
           gp_Vec n(planeNormal.X(), planeNormal.Y(), planeNormal.Z());
           gp_Vec eyeToPlane(planeOrigin, eye);

           double denom = n.Dot(l);
           if (fabs(denom) < Precision::Confusion()) return gp_Pnt(); // parallel

           double t = -n.Dot(eyeToPlane) / denom;
           return eye.Translated(l * t);
       }
       gp_Pnt Get3DPntFromScreen(Handle(V3d_View) view, int x, int y)
       {
           Standard_Real X, Y, Z;
           view->Convert(x, y, X, Y, Z);
           return gp_Pnt(X, Y, 0);
       }
       Handle(AIS_Shape) DrawLine(NativeViewerHandle* native, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w, int shapeIdFromCSharp)
       {
           return LineDrawer::DrawLine(view, viewerHandlePtr, native->dragStartX, native->dragStartY, native->dragEndX, native->dragEndY, h, w, shapeIdFromCSharp);
       }
       Handle(AIS_Shape) DrawCircle(NativeViewerHandle* native, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w, int x, int y)
       {
           return new AIS_Shape(CircleDrawer::DrawCircle(native, view, viewerHandlePtr, native->dragStartX, native->dragStartY, native->dragEndX, native->dragEndY, h, w, x, y));
       }
       Handle(AIS_Shape) DrawRectangle(NativeViewerHandle* native,Handle(AIS_InteractiveContext) context,Handle(V3d_View) view)
       {
           return RectangleDrawer::DrawRectangle(context, native, view);
       }
       Handle(AIS_Shape) DrawEllipse(NativeViewerHandle* native, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w, int x, int y)
       {
           return new AIS_Shape(EllipseDrawer::DrawEllipse(native, view, viewerHandlePtr, native->dragStartX, native->dragStartY, native->dragEndX, native->dragEndY, h, w, x, y));
       }
       void ResetDragState(NativeViewerHandle* native)
       {
           if (!native) return; // 🛡️ Safety check

           native->isDragging = false;
           native->dragEndX = 0;
       }
       void ClearRubberBand(NativeViewerHandle* native)
       {
           if (!native) return; // 🛡️ Safety check

           if (!native->rubberBandOverlay.IsNull()) {
               native->rubberBandOverlay->Erase();
               native->rubberBandOverlay.Nullify();
               native->rubberBandGroup.Nullify();
           }
       }
       void HandleMoveModeMouseDown(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y)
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
       void HandleRotateModeMouseDown(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y)
       {
           context->MoveTo(x, y, view, Standard_True);
           if (!context->HasDetected()) return;

           native->rotatingObject = context->DetectedInteractive();
           if (native->rotatingObject.IsNull()) return;

           native->lastMouseX = x;
           native->lastMouseY = y;
           native->isRotating = true;
       }
       void HandleDefaultMouseDown(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y, bool multipleselect, std::vector<Handle(AIS_InteractiveObject)>& lastHilightedObjects)
       {
           context->Activate(TopAbs_SHAPE);
           context->MoveTo(x, y, view, Standard_True);


           if (native->isLineMode && !native->hasFirstLoopPoint) {
               native->firstLoopPoint = ShapeDrawer::ScreenToWorld(view, x, y);
               native->hasFirstLoopPoint = true;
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
       void HandleMateModeMouseDown(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y)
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

               // Remove old highlight if exists
               if (!native->highlightedFace.IsNull())
               {
                   context->Remove(native->highlightedFace, Standard_False);
                   native->highlightedFace.Nullify();
               }

               // Create & show highlight
               native->highlightedFace = CreateHighlightedFace(clickedFace);
               context->Display(native->highlightedFace, Standard_False);

               view->Redraw();
               //std::cout << "✅ First mate face selected & highlighted." << std::endl;
               return;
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

               HandleFaceAlignment(context, view, native->firstMateShape, face1, detected, face2);

               delete native->firstMateFace;
               native->firstMateFace = nullptr;
               native->hasFirstMateSelected = false;

               // Remove highlight
               if (!native->highlightedFace.IsNull())
               {
                   context->Remove(native->highlightedFace, Standard_False);
                   native->highlightedFace.Nullify();
               }
           }

           view->Redraw();
       }
       void HandleLineMode(
           NativeViewerHandle* native,
           Handle(AIS_InteractiveContext) context,
           Handle(V3d_View) view,
           System::IntPtr viewerHandlePtr,
           int h, int w,
           int mouseX, int mouseY,
           bool isRight,
           int shapeIdFromCSharp) 
       {
           if (!native || context.IsNull()) return;

           // -------------------------
           // 1. Compute the 3D end point
           // -------------------------
           gp_Pnt endPoint;
           if (native->isPlaneMode)
           {
               endPoint = Get3DPntOnPlane(view, native->planeOrigin, native->planeNormal, mouseX, mouseY);
           }
           else
           {
               endPoint = ShapeDrawer::ScreenToWorld(view, mouseX, mouseY);
           }

           // -------------------------
           // 2. Snap to straight line if needed
           // -------------------------
           endPoint = SnapStraight(native->dragStartPoint, endPoint);

           // -------------------------
           // 3. Draw line with C# shape ID
           // -------------------------
           Handle(AIS_Shape) aisLine = LineDrawer::DrawLine(
               view,
               viewerHandlePtr,
               native->dragStartX,
               native->dragStartY,
               mouseX,
               mouseY,
               h,
               w,
               shapeIdFromCSharp); // pass C# ID

           if (!aisLine.IsNull())
           {
               context->Display(aisLine, Standard_True);
               native->persistedLines.push_back(aisLine);

               // Register now — AFTER display and using the viewer/context pointer
               DxfOCC::ShapeEraser::RegisterShapeWithId(aisLine, shapeIdFromCSharp, viewerHandlePtr);
           }

           // -------------------------
           // 4. Update drag start for next line
           // -------------------------
           if (!isRight)
           {
               if (!native->isPlaneMode)
               {
                   // Non-plane mode → use last endpoint
                   native->dragStartX = mouseX;
                   native->dragStartY = mouseY;
               }
               else
               {
                   // Plane mode → update 3D drag start point
                   native->dragStartPoint = endPoint;
               }
           }
       }
       void HandleCircleMode(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w, int x, int y)
       {
           Handle(AIS_Shape) aisCircle = DrawCircle(native, view, viewerHandlePtr, h, w, x, y);
           context->Display(aisCircle, Standard_True);
           native->persistedCircles.push_back(aisCircle);
           ClearCreateEntity(native);
       }
       void HandleEllipseMode(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w, int x, int y)
       {
           Handle(AIS_Shape) aisEllipse = DrawEllipse(native, view, viewerHandlePtr, h, w, x, y);
           context->Display(aisEllipse, Standard_True); // Show the ellipse
           native->persistedEllipses.push_back(aisEllipse); // Save the ellipse for later use
           ClearCreateEntity(native); // Reset state if needed (based on your existing methods)
       }
       void HandleRectangleMode(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w, int x, int y)
       {
           Handle(AIS_Shape) aisRect = DrawRectangle(native, context, view);
           if (aisRect.IsNull())
               return;

           context->Display(aisRect, Standard_True);
           native->persistedRectangles.push_back(aisRect);

           ClearCreateEntity(native);
       }
       void HandleTrimMode(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context)
       {
       }
       static bool GetEdgePoints(const TopoDS_Edge& edge, gp_Pnt& p1, gp_Pnt& p2)
       {
           if (edge.IsNull()) return false;

           Standard_Real f, l;
           BRepAdaptor_Curve curve(edge);
           f = curve.FirstParameter();
           l = curve.LastParameter();

           p1 = curve.Value(f);
           p2 = curve.Value(l);
           return true;
       }
       void HandleRadiusMode(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context)
       {
           if (native->lastAis1.IsNull() || native->lastAis2.IsNull())
           {
               std::cout << "Need two edges selected!" << std::endl;
               return;
           }

           TopoDS_Edge e1 = native->lastEdge1;
           TopoDS_Edge e2 = native->lastEdge2;

           // radius value
           Standard_Real radius = 5.0;

           // Build a wire containing both edges
           BRepBuilderAPI_MakeWire wireMaker;
           wireMaker.Add(e1);
           wireMaker.Add(e2);

           TopoDS_Wire wire = wireMaker.Wire();

           // REAL FILLET OPERATOR (3D) 
           BRepFilletAPI_MakeFillet fillet(wire);

           // Add both edges with radius
           fillet.Add(radius, e1);
           fillet.Add(radius, e2);

           TopoDS_Shape result = fillet.Shape();
           Handle(AIS_Shape) aisFillet = new AIS_Shape(result);

           aisFillet->SetColor(Quantity_NOC_BLUE1);

           // remove original
           context->Remove(native->lastAis1, Standard_False);
           context->Remove(native->lastAis2, Standard_False);

           // display new
           context->Display(aisFillet, Standard_True);

           std::cout << "Fillet created!" << std::endl;
       }

       void HandleExtrudingMode(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view)
       {
           if (!native->extrudePreviewShape.IsNull())
               context->Remove(native->extrudePreviewShape, Standard_False);

           double finalHeight = native->currentExtrudeHeight;
           ShapeExtruder extruder(native);
           extruder.ExtrudeWireAndDisplayFinal(context, finalHeight);

           view->Redraw();
           ClearCreateEntity(native);
       }
       void HandleBooleanMode(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y)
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

           // 🧩 1️⃣ Bake any existing local transforms into geometry
           ApplyLocalTransformationToAISShape(aisShape1, context);
           ApplyLocalTransformationToAISShape(aisShape2, context);

           TopoDS_Shape shape1 = aisShape1->Shape();
           TopoDS_Shape shape2 = aisShape2->Shape();
           if (shape1.IsNull() || shape2.IsNull()) return;

           bool success;
           TopoDS_Shape resultShape = SBOperator::PerformBooleanOperation(shape1, shape2, native, context, view, success);

           if (native->isBooleanCutMode)
               SBOperator::FinalizeBooleanResult(native, context, view, resultShape,"BCut operation succeeded.","BCut operation failed.", success);
           else if (native->isBooleanUnionMode)
               SBOperator::FinalizeBooleanResult(native, context, view, resultShape,"BUnion operation succeeded.","BUnion operation failed.", success);
           else if (native->isBooleanIntersectMode)
               SBOperator::FinalizeBooleanResult(native, context, view, resultShape,"BIntersect operation succeeded.","BIntersect operation failed.", success);
       }
       void HandleObjectDetection(NativeViewerHandle* native,
           Handle(AIS_InteractiveContext) context,
           Handle(V3d_View) view,
           int x, int y)
       {
           if (!context->HasDetected())
               return;

           Handle(AIS_InteractiveObject) detected = context->DetectedInteractive();
           if (detected.IsNull())
               return;

           Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(detected);
           if (aisShape.IsNull())
               return;

           TopoDS_Shape shape = aisShape->Shape();
           if (shape.ShapeType() != TopAbs_EDGE)
           {
               std::cout << "Detected object is NOT an edge!" << std::endl;
               return;
           }

           TopoDS_Edge edge = TopoDS::Edge(shape);

           if (!native->hasFirstEdge)
           {
               native->lastAis1 = aisShape;
               native->lastEdge1 = edge;
               native->hasFirstEdge = true;
               std::cout << "First edge stored" << std::endl;
           }
           else
           {
               native->lastAis2 = aisShape;
               native->lastEdge2 = edge;
               native->hasFirstEdge = false;
               std::cout << "Second edge stored" << std::endl;
           }
       }
       void DrawLineOverlay(NativeViewerHandle* native, Handle(V3d_View) view, int height, int mouseX, int mouseY)
       {
           if (native->lineOverlay.IsNull())
               native->lineOverlay = new AIS_OverlayLine();

           // ============= PLANE MODE OVERLAY (3D) =============
           if (native->isPlaneMode)
           {
               // Start point MUST be the latest updated one
               gp_Pnt startPnt = native->dragStartPoint;

               gp_Pnt endPnt = Get3DPntOnPlane(view,
                   native->planeOrigin,
                   native->planeNormal,
                   mouseX, mouseY);

               // Straight snap
               if (native->isStraightLineMode)
                   endPnt = SnapStraight(startPnt, endPnt);

               // UPDATE the real final point
               native->dragEndPoint = endPnt;

               native->lineOverlay->SetEndpoints(startPnt, endPnt);
               native->context->Display(native->lineOverlay, Standard_True);
               return;
           }

           // ============= SCREEN MODE OVERLAY (2D) =============
           int startX = native->dragStartX;      // UPDATED every MouseUp
           int startY = height - native->dragStartY;
           int endX = mouseX;
           int endY = height - mouseY;

           // Straight snap (screen space)
           if (native->isStraightLineMode)
           {
               int dx = endX - startX;
               int dy = endY - startY;

               if (std::abs(dx) >= std::abs(dy))
                   endY = startY;  // horizontal
               else
                   endX = startX;  // vertical
           }

           // UPDATE THE REAL ENDPOINT
           native->dragEndX = endX;
           native->dragEndY = height - endY;   // convert back to V3d coordinates

           native->lineOverlay->SetEndpoints(startX, startY, endX, endY);
           native->context->Display(native->lineOverlay, Standard_True);
       }
       void DrawCircleOverlay(NativeViewerHandle* native, Handle(V3d_View) view, int height, int mouseX, int mouseY)
       {
           if (native->circleOverlay.IsNull())
               native->circleOverlay = new AIS_OverlayCircle();

           if (native->isPlaneMode) {
               native->circleOverlay->SetTransformPersistence(nullptr);

               // Step 1: Get 3D point on the plane under current mouse
               gp_Pnt cursor3D = MHelper::Get3DPntOnPlane(
                   view,
                   native->planeOrigin,
                   native->planeNormal,
                   mouseX,
                   mouseY
               );

               // Step 2: Compute radius from drag start point
               gp_Vec radiusVec(native->dragStartPoint, cursor3D);
               double radius = radiusVec.Magnitude();

               // Step 3: Set the circle overlay on the correct plane
               gp_Ax2 circleAxis(native->dragStartPoint, native->planeNormal);
               native->circleOverlay->SetCircle(circleAxis, radius);
           }
           else {
               if (!native->circleOverlay->TransformPersistence())
               {
                   Handle(Graphic3d_TransformPers) trpers = new Graphic3d_TransformPers(Graphic3d_TMF_2d);
                   native->circleOverlay->SetTransformPersistence(trpers);
               }
               double dx = native->dragEndX - native->dragStartX;
               double dy = native->dragEndY - native->dragStartY;
               double radius = std::sqrt(dx * dx + dy * dy);

               int centerYFlipped = height - native->dragStartY;

               native->circleOverlay->SetCircle(
                   gp_Pnt(native->dragStartX, centerYFlipped, 0.0),
                   radius);
           }
           native->context->Display(native->circleOverlay, Standard_True);
       }
       void DrawEllipseOverlay(NativeViewerHandle* native, Handle(V3d_View) view, int height, int mouseX, int mouseY)
       {
           if (native->ellipseOverlay.IsNull())
               native->ellipseOverlay = new AIS_OverlayEllipse();

           if (native->isPlaneMode)
           {
               // --- Plane-based ellipse drawing ---
               gp_Pnt cursor3D = MHelper::Get3DPntOnPlane(
                   view,
                   native->planeOrigin,
                   native->planeNormal,
                   mouseX,
                   mouseY
               );

               gp_Pnt startPnt = native->dragStartPoint;

               gp_Ax2 planeAxis(native->planeOrigin, native->planeNormal);
               gp_Dir uDir = planeAxis.XDirection();
               gp_Dir vDir = planeAxis.YDirection();

               gp_Vec dragVec(startPnt, cursor3D);
               double u = dragVec.Dot(gp_Vec(uDir));
               double v = dragVec.Dot(gp_Vec(vDir));

               double radiusX = std::abs(u) * 0.5;
               double radiusY = std::abs(v) * 0.5;

               gp_Pnt center = startPnt.Translated(
                   gp_Vec(uDir) * (u * 0.5) + gp_Vec(vDir) * (v * 0.5)
               );

               native->ellipseOverlay->SetEllipseOnPlane(center, uDir, vDir, radiusX, radiusY);
           }
           else
           {
               // --- 2D screen fallback ---
               double dx = mouseX - native->dragStartX;
               double dy = mouseY - native->dragStartY;
               double radiusX = std::abs(dx) * 0.5;
               double radiusY = std::abs(dy) * 0.5;

               int centerX = native->dragStartX + dx * 0.5;
               int centerYFlipped = height - (native->dragStartY + dy * 0.5);

               native->ellipseOverlay->SetEllipse(
                   gp_Pnt(centerX, centerYFlipped, 0.0),
                   radiusX,
                   radiusY
               );
           }

           native->context->Display(native->ellipseOverlay, Standard_True);
       }
       void DrawRectangleOverlay(NativeViewerHandle* native, Handle(V3d_View) view, int height, int mouseX, int mouseY)
       {
           if (native->rectangleOverlay.IsNull())
               native->rectangleOverlay = new AIS_OverlayRectangle();

           if (native->isPlaneMode)
           {
               native->rectangleOverlay->SetTransformPersistence(nullptr);

               // 3D point on plane
               gp_Pnt cursor3D = MHelper::Get3DPntOnPlane(
                   view,
                   native->planeOrigin,
                   native->planeNormal,
                   mouseX,
                   mouseY
               );

               gp_Pnt endPnt = cursor3D; // <-- use local variable

               gp_Pnt startPnt = native->dragStartPoint;
               gp_Ax2 planeAxis(native->planeOrigin, native->planeNormal);
               gp_Dir uDir = planeAxis.XDirection();
               gp_Dir vDir = planeAxis.YDirection();

               gp_Vec dragVec(startPnt, cursor3D);
               double u = dragVec.Dot(gp_Vec(uDir));
               double v = dragVec.Dot(gp_Vec(vDir));

               gp_Pnt p1 = startPnt;
               gp_Pnt p2 = startPnt.Translated(gp_Vec(uDir) * u);
               gp_Pnt p3 = startPnt.Translated(gp_Vec(uDir) * u + gp_Vec(vDir) * v);
               gp_Pnt p4 = startPnt.Translated(gp_Vec(vDir) * v);

               native->rectangleOverlay->SetRectangle(p1, p2, p3, p4);
           }
           else
           {
               // 2D screen-space fallback
               int startYFlipped = height - native->dragStartY;
               int endYFlipped = height - native->dragEndY;

               gp_Pnt p1(native->dragStartX, startYFlipped, 0.0);
               gp_Pnt p2(native->dragEndX, endYFlipped, 0.0);

               native->rectangleOverlay->SetRectangle(p1, p2);
           }

           native->context->Display(native->rectangleOverlay, Standard_True);
       }
       void DrawDimensionOverlay(NativeViewerHandle* native, Handle(V3d_View) view, const gp_Pnt& p1, const gp_Pnt& p2, const gp_Pnt& cursor, bool isFinal)
       {
           if (!native || native->context.IsNull() || view.IsNull()) return;
           Handle(AIS_InteractiveContext) context = native->context;

           DimensionHelper::ClearPreviousOverlays(native, context, isFinal);

           gp_Vec edgeVec(p1, p2);
           if (edgeVec.Magnitude() < 1e-6) return; // avoid zero-length edge
           edgeVec.Normalize();

           gp_Vec perpVec(-edgeVec.Y(), edgeVec.X(), 0.0);
           perpVec.Normalize();

           gp_Vec cursorVec(p1, cursor);
           double offset = cursorVec.Dot(perpVec);

           gp_Pnt dimLineP1 = p1.Translated(perpVec * offset);
           gp_Pnt dimLineP2 = p2.Translated(perpVec * offset);

           DimensionHelper::DrawExtensionLine(native, context, p1, dimLineP1, isFinal);
           DimensionHelper::DrawExtensionLine(native, context, p2, dimLineP2, isFinal);
           DimensionHelper::DrawDimensionLine(native, context, dimLineP1, dimLineP2, isFinal);
           DimensionHelper::DrawArrowheads(native, context, dimLineP1, dimLineP2, edgeVec, isFinal);
           DimensionHelper::DrawLabel(native, context, dimLineP1, dimLineP2, p1, p2, edgeVec, isFinal);

           view->Redraw();
       }
       void DrawSelectionRectangle(NativeViewerHandle* native)
       {
           int xMin = std::min(native->dragStartX, native->dragEndX);
           int yMin = std::min(native->dragStartY, native->dragEndY);
           int xMax = std::max(native->dragStartX, native->dragEndX);
           int yMax = std::max(native->dragStartY, native->dragEndY);

           Quantity_Color red(1.0, 0.0, 0.0, Quantity_TOC_RGB);
           MCursor::DrawRubberBandRectangle(native, xMin, yMin, xMax, yMax);
       }
       void HighlightHoveredShape(NativeViewerHandle* native, int x, int y, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view)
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
                   MCursor::SetCustomCursor(native, DxfOCC::CursorType::Crosshair);
               }
           }
           else
           {
               context->Deactivate();
               context->Activate(TopAbs_SHAPE);
               MCursor::SetCustomCursor(native, DxfOCC::CursorType::Default);
           }
       }
       void HandleMove(NativeViewerHandle* native, int x, int y, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view)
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

           // ✅ Use LocalTransformation instead of replacing the shape
           /*gp_Trsf currentTrsf = aisShape->LocalTransformation();
           gp_Trsf moveTrsf;
           moveTrsf.SetTranslation(moveVec);
           gp_Trsf newTrsf = currentTrsf.Multiplied(moveTrsf);
           aisShape->SetLocalTransformation(newTrsf);*/

           context->MoveTo(x, y, view, Standard_True);
           context->Redisplay(aisShape, Standard_False);
           view->Redraw();

           native->lastMousePoint = currentPoint;
       }
       void HandleRotate(NativeViewerHandle* native, int x, int y, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view)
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
           gp_Trsf currentTrsf = aisShape->LocalTransformation();
           gp_Trsf newTrsf = currentTrsf.Multiplied(combinedTrsf);

           TopoDS_Shape oldShape = aisShape->Shape();
           BRepBuilderAPI_Transform trsfBuilder(oldShape, newTrsf, true);
           TopoDS_Shape newShape = trsfBuilder.Shape();
           aisShape->Set(newShape);
           aisShape->SetLocalTransformation(gp_Trsf());

           context->MoveTo(x, y, view, Standard_True);
           context->Redisplay(aisShape, Standard_False);
           view->Redraw();

           native->lastMouseX = x;
           native->lastMouseY = y;
       }
       void HandleExtrude(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int y)
       {
           int dy = y - native->lastMouseY;

           // Determine extrusion height based on plane type
           // World-aligned planes (XY, XZ, YZ)
           auto isWorldAlignedPlane = [](const gp_Dir& n)
               {
                   double dx = Abs(n.Dot(gp::DX()));
                   double dy = Abs(n.Dot(gp::DY()));
                   double dz = Abs(n.Dot(gp::DZ()));
                   return (dx > 0.99 || dy > 0.99 || dz > 0.99);
               };

           //if (isWorldAlignedPlane(native->planeNormal))
           //{
           //    // Simple up/down extrude for world planes
           //    native->currentExtrudeHeight = -dy * 1.0;
           //}
           //else
           //{
           //    // Arbitrary face: extrusion follows mouse Y direction
           //    native->currentExtrudeHeight = dy * 1.0;
           //}
           native->currentExtrudeHeight = -dy * 1.0;

           // Stop if no movement
           if (native->currentExtrudeHeight == 0)
           {
               view->Redraw();
               return;
           }

           // Remove previous preview
           if (!native->extrudePreviewShape.IsNull())
               context->Remove(native->extrudePreviewShape, Standard_False);

           // Rebuild preview
           ShapeExtruder extruder(native);
           extruder.ExtrudeWireAndDisplayPreview(context);

           view->Redraw();
       }
       void HandleZoomWindow(NativeViewerHandle* native, Handle(V3d_View) view)
       {
           if (!native || view.IsNull()) return;

           int x1 = native->dragStartX;
           int y1 = native->dragStartY;
           int x2 = native->dragEndX;
           int y2 = native->dragEndY;
           if (std::abs(x2 - x1) > 5 && std::abs(y2 - y1) > 5)
           {
               int xMin = std::min(x1, x2);
               int yMin = std::min(y1, y2);
               int xMax = std::max(x1, x2);
               int yMax = std::max(y1, y2);

               // Auto-center or add zoom margin
               const int margin = 10;
               xMin = std::max(0, xMin - margin);
               yMin = std::max(0, yMin - margin);
               xMax += margin;
               yMax += margin;

               // Perform zoom window
               //view->WindowFitAll(xMin, yMin, xMax, yMax);
               AnimateZoomWindow(native, view, xMin, yMin, xMax, yMax, 30);

               // First clear overlays before redrawing
               MHelper::ClearRubberBand(native);

               // Redraw view after clearing overlays
               view->Redraw();

               // Finally reset drag state
               MHelper::ResetDragState(native);
           }
       }
       void UpdateHoverDetection(NativeViewerHandle* native,int x, int y,Handle(AIS_InteractiveContext) context,Handle(V3d_View) view)
       {
           if (native == nullptr || context.IsNull() || view.IsNull())
               return;

           if (native->isMateAlignmentMode)
           {
               HandleFaceHover(native, x, y, context, view);
           }
           else
           {
               HandleEdgeHover(native, x, y, context, view);
           }
       }
       void PrepareFaceDetection(Handle(AIS_InteractiveContext) context,Handle(V3d_View) view,int x, int y)
       {
           context->Deactivate();
           context->Activate(TopAbs_FACE); // Only detect faces
           context->MoveTo(x, y, view, Standard_True);
       }
       TopoDS_Shape GetDetectedShapeOrOwner(Handle(AIS_InteractiveContext) context)
       {
           TopoDS_Shape subShape = context->DetectedShape();
           if (subShape.IsNull())
           {
               Handle(SelectMgr_EntityOwner) owner = context->DetectedOwner();
               if (!owner.IsNull() && owner->HasSelectable())
               {
                   subShape = Handle(AIS_Shape)::DownCast(owner->Selectable())->Shape();
               }
           }
           return subShape;
       }
       void SetupPlaneForFace(NativeViewerHandle* native,Handle(V3d_View) view,const TopoDS_Face& face,int x, int y)
       {
           Handle(Geom_Surface) surf = BRep_Tool::Surface(face);
           Handle(Geom_Plane) plane = Handle(Geom_Plane)::DownCast(surf);

           if (plane.IsNull())
           {
               std::cout << "⚠️ Selected face is not planar!" << std::endl;
               return;
           }
           native->planeOrigin = plane->Location();
           native->planeNormal = plane->Axis().Direction();
           native->dragStartPoint = Get3DPntOnPlane(view, native->planeOrigin, native->planeNormal, x, y);
       }
       void HandleDetectedShape(NativeViewerHandle* native,Handle(AIS_InteractiveContext) context,Handle(V3d_View) view,int x, int y)
       {
           Handle(AIS_Shape) detected = Handle(AIS_Shape)::DownCast(context->DetectedInteractive());
           if (detected.IsNull())
           {
               std::cout << "⚠️ No valid shape detected!" << std::endl;
               return;
           }

           TopoDS_Shape subShape = GetDetectedShapeOrOwner(context);
           if (subShape.IsNull() || subShape.ShapeType() != TopAbs_FACE)
           {
               std::cout << "⚠️ No face detected (maybe edge or vertex selected)!" << std::endl;
               return;
           }

           TopoDS_Face clickedFace = TopoDS::Face(subShape);
           SetupPlaneForFace(native, view, clickedFace, x, y);
       }
       void HandleShapeSelection(NativeViewerHandle* native,Handle(AIS_InteractiveContext) context,Handle(V3d_View) view,int mouseX,int mouseY)
       {
           PrepareFaceDetection(context, view, mouseX, mouseY);
           native->isPlaneMode = false;
           if (context->HasDetected())
           {
               Handle(AIS_InteractiveObject) detected = context->DetectedInteractive();
               if (!detected.IsNull())
               {
                   Handle(AIS_Shape) ais = Handle(AIS_Shape)::DownCast(detected);
                   if (!ais.IsNull())
                   {
                       TopoDS_Shape subShape = context->DetectedShape();
                       if (!subShape.IsNull())
                       {
                           Handle(SelectMgr_EntityOwner) owner = context->DetectedOwner();
                           if (!owner.IsNull() && owner->HasSelectable())
                           {
                               subShape = Handle(AIS_Shape)::DownCast(owner->Selectable())->Shape();
                               native->isPlaneMode = true;
                               HandleDetectedShape(native, context, view, mouseX, mouseY);
                               native->dragStartPoint = Get3DPntOnPlane(view, native->planeOrigin, native->planeNormal, mouseX, mouseY);
                           }
                       }
                   }
               }
           }
           if (!native->isLineMode) {
               native->dragStartX = mouseX;
               native->dragStartY = mouseY;
           }
           native->isDragging = true;
       }
   }
}

```
