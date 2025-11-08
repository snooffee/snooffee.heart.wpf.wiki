## 🎯 Problem 

*after I rotate to some angle and try to rotate again, the model jumps back to the origin view before rotating again*

## Reason - Before, your code called only:

```cpp
view->Rotation(x, y);
```

every time the mouse moved.
That made Open CASCADE **reinitialize rotation from the original orientation** each time.

So when you finished one rotation and tried again,
the camera *snapped back* to its base orientation before rotating — which caused the jump.

---

## ✅ Correct Fix (Your Code)

You solved it by:

### 1️⃣ Calling `StartRotation()` once — on **MouseDown**

```csharp
panel.MouseDown += (_, e) =>
{
    ...
    if (IsLeftButtonClick(e.Button))
        OnMouseDown(viewer.NativeHandle, e.X, e.Y, IsSelecting(e.Button));

    // ✅ Initialize rotation anchor
    if (mouseState.WheelRotating || mouseState.LeftRotating || mouseState.RightRotating)
        StartRotation(viewer.ViewPtr, e.X, e.Y);
};
```

This tells OCCT:

> “Remember the current camera orientation and mouse position as the rotation start point.”

---

### 2️⃣ Calling `Rotation()` continuously — on **MouseMove**

```cpp
void MouseHandler::Rotate(IntPtr viewPtr, int x, int y)
{
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer());
    if (view.IsNull()) return;
    view->Rotation(x, y);   // Continue rotating relative to StartRotation
    view->Redraw();
}
```

---

### 3️⃣ Correctly implementing `StartRotation()`

```cpp
void MouseHandler::StartRotation(IntPtr viewPtr, int x, int y)
{
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer());
    if (view.IsNull()) return;
    view->StartRotation(x, y);  // Initialize anchor for continuous rotation
}
```

---

## 🧭 Resulting Behavior

| Action                    | What Happens                                         |
| ------------------------- | ---------------------------------------------------- |
| 🖱️ First click and drag  | Model rotates smoothly                               |
| 🖱️ Second click and drag | Continues rotation from *last orientation* (no jump) |
| 🎯 Camera position        | Always preserved between rotations                   |
| 🧭 Feels like             | AutoCAD / FreeCAD / SolidWorks rotation behavior     |

---

## 💡 Optional Tip

To make rotation work on **middle mouse button** or **right mouse button** as well,
you already included:

```csharp
if (mouseState.WheelRotating || mouseState.LeftRotating || mouseState.RightRotating)
    StartRotation(viewer.ViewPtr, e.X, e.Y);
```

That’s perfect — it covers all rotation modes.

---

Excellent — this is a **very common issue** when implementing Open CASCADE (OCCT) mouse-based rotation.
The behavior you’re describing:

> after I rotate to some angle and try to rotate again, the model *jumps back to the origin view* before rotating again

happens because every new rotation starts **from the default orientation**, not from the *current camera orientation*.

Let’s fix it properly. 👇

---

## 🧭 Why it Happens

OCCT’s `V3d_View::Rotation(x, y)` starts rotation relative to a *stored anchor position* — typically initialized when the first mouse down event occurs.
If you call `Rotation()` directly in every `MouseMove`, OCCT doesn’t know the “previous” reference — it restarts rotation each time you move the mouse.

---

## ✅ Correct Approach — Use `StartRotation()` + `Rotation()`

Instead of calling only `view->Rotation(x, y);` on every `MouseMove`,
you must:

1. Call **`StartRotation(x, y)`** on **MouseDown** (when user presses the mouse).
2. Call **`Rotation(x, y)`** on **MouseMove** (while dragging).

That way, OCCT stores the initial camera orientation and the rotation pivot.
Every subsequent move will rotate *continuously* relative to the last camera state.

---

## 🧩 Step-by-Step Fix

### 1️⃣ Modify your MouseDown handler

Add:

```csharp
panel.MouseDown += (_, e) =>
{
    mouseState.LastPos = e.Location;
    bool ctrl = (Control.ModifierKeys & Keys.Control) != 0;
    bool shift = (Control.ModifierKeys & Keys.Shift) != 0;
    SetMouseAction(viewer, e.Button, ctrl, shift, model, mouseState);

    if (IsLeftButtonClick(e.Button))
    {
        OnMouseDown(viewer.NativeHandle, e.X, e.Y, IsSelecting(e.Button));

        // ✅ Start rotation anchor
        if (mouseState.LeftRotating)
            StartRotation(viewer.ViewPtr, e.X, e.Y);
    }
};
```

---

### 2️⃣ Update your `HandleMouseMove` to use `Rotation()`

Keep your logic as is, but ensure rotation happens only when `StartRotation()` was called before:

```csharp
public static void HandleMouseMove(ViewerHandle viewer, MouseEventArgs e, MouseState state)
{
    int dx = e.X - state.LastPos.X;
    int dy = e.Y - state.LastPos.Y;

    bool isLeftDown = (Control.MouseButtons & MouseButtons.Left) == MouseButtons.Left;
    bool isRightDown = (Control.MouseButtons & MouseButtons.Right) == MouseButtons.Right;
    bool isMiddleDown = (Control.MouseButtons & MouseButtons.Middle) == MouseButtons.Middle;

    // ✅ Rotate
    if ((state.LeftRotating && isLeftDown) ||
        (state.RightRotating && isRightDown) ||
        (state.WheelRotating && isMiddleDown))
    {
        Rotate(viewer.ViewPtr, e.X, e.Y);
    }
    ...
}
```

---

### 3️⃣ Implement both native functions

#### 🟢 StartRotation

```cpp
void MouseHandler::StartRotation(IntPtr viewPtr, int x, int y)
{
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer());
    if (view.IsNull()) return;
    view->StartRotation(x, y); // ✅ initializes anchor for rotation
}
```

#### 🔵 Rotation

```cpp
void MouseHandler::Rotate(IntPtr viewPtr, int x, int y)
{
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer());
    if (view.IsNull()) return;
    view->Rotation(x, y); // ✅ continues rotation relative to StartRotation
    view->Redraw();
}
```

---

### 4️⃣ (Optional) Add a Reset or Align function

If you need to return to the original view later:

```cpp
void MouseHandler::ResetView(IntPtr viewPtr)
{
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer());
    if (view.IsNull()) return;
    view->SetProj(V3d_Zpos); // or another standard direction
    view->FitAll();
    view->Redraw();
}
```

---

## 🧠 How It Works (Diagram)

| Event            | Function              | What Happens                                         |
| ---------------- | --------------------- | ---------------------------------------------------- |
| 🖱️ MouseDown    | `StartRotation(x, y)` | Store initial rotation anchor and camera orientation |
| 🖱️ MouseMove    | `Rotation(x, y)`      | Rotate relative to the stored state                  |
| 🖱️ MouseUp      | Stop calling Rotation | Rotation stops, camera stays at final orientation    |
| 🧭 Next Rotation | Continues smoothly    | Starts from last rotated view, no reset              |

---

## 💡 Summary

Your issue was caused by calling `Rotation()` **without initializing** the rotation reference via `StartRotation()`.
By splitting it correctly:

* `StartRotation(x, y)` → in `MouseDown`
* `Rotation(x, y)` → in `MouseMove`

your model will **keep its rotated orientation**, and each new rotation will **continue from the current position**, not reset to the original.

---

If you want, I can show you a **complete working version** of the full C# + C++ rotation system (with `MouseState`, `StartRotation`, `Rotation`, and `Pan/Zoom`) in a single file pair — just say
👉 “show me full working rotation code”.
