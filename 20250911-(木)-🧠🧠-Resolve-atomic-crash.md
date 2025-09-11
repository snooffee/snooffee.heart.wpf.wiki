The crash on window resize is **not related to the DXF content** at all. It’s caused by how your **OCCT viewer handles resizing in a WinForms host** inside WPF. That `_InterlockedIncrement` atomic crash usually appears when you call OCCT native methods on a **deleted or invalid viewer pointer**—most likely when `ResizeViewer` is called **after the WinForms panel or OCCT viewer has been disposed**.

Here’s a breakdown of the main issues in your code:

---

### 1️⃣ Multiple viewers and disposal conflicts

In `Drawbox()` and some other methods you do:

```csharp
DisposeViewer(ref viewer3D, ref isDisposing3D, OcHost.Child as Panel);

var panel = CreateWinFormsPanel();
OcHost.Child = panel;

viewer3D = CreateViewer((IntPtr)panel.Handle, panel.Width, panel.Height);
```

But **the previous panel may still be in the resize event** or OCCT is still drawing in another timer. So you end up calling `_InterlockedIncrement` on an **invalid native pointer**.

---

### 2️⃣ Timers still running on disposed viewer

You have several timers: `redrawTimer2D`, `redrawTimer3D`, `autoRotateTimer`. These **tick even after the viewer is disposed**, causing OCCT calls on destroyed objects.

---

### 3️⃣ WPF <-> WinForms resizing race

You attach:

```csharp
panel.Resize += (s, e) =>
{
    if (viewer != null)
    {
        ResizeViewer(viewer.ContextPtr, panel.Width, panel.Height);
    }
};
```

If the panel is **disposed while resizing**, `ResizeViewer` is called on a **dangling pointer**, leading to access violations inside OCCT’s atomic operations.

---

## ✅ How to fix

1. **Ensure all timers stop before disposing the viewer**:

```csharp
private void DisposeViewer(ref ViewerHandle viewer, ref bool isDisposingFlag, System.Windows.Forms.Panel panel)
{
    if (viewer == null) return;

    isDisposingFlag = true;

    // Stop timers first
    redrawTimer2D?.Stop();
    redrawTimer3D?.Stop();
    autoRotateTimer?.Stop();

    // Clear OCCT shapes safely
    if (viewer.NativeHandle != IntPtr.Zero)
    {
        ClearAllShapes(viewer.NativeHandle);
        UpdateView(viewer.NativeHandle, isDisposingFlag);
    }

    viewer = null;

    // Dispose panel safely
    if (panel != null)
    {
        panel.Resize -= ResizeHandler; // detach resize event
        panel.Dispose();
    }

    isDisposingFlag = false;
}
```

> Important: detach the `Resize` handler before disposing the panel.

---

2. **Check viewer validity before any OCCT call**:

```csharp
if (viewer == null || viewer.NativeHandle == IntPtr.Zero) return;
```

Do this in **all mouse events, resize events, and redraw timers**.

---

3. **Use a single Resize handler** instead of re-creating it for every panel:

```csharp
private void ResizeHandler(object sender, EventArgs e)
{
    if (viewer?.NativeHandle != IntPtr.Zero)
    {
        ResizeViewer(viewer.NativeHandle, (sender as Panel)?.Width ?? 0, (sender as Panel)?.Height ?? 0);
    }
}
```

Attach once per panel:

```csharp
panel.Resize += ResizeHandler;
```

Detach before disposing.

---

4. **Do not dispose & create new viewers on every draw**
   Your `Drawbox()` currently disposes and creates a new viewer every time. Instead:

* Keep a **single viewer** instance per `WindowsFormsHost`.
* Clear & redraw shapes instead of disposing the whole viewer.

---

5. **Optional: delay resize** to avoid races:

```csharp
private System.Threading.Timer resizeDebounce;
panel.Resize += (s, e) =>
{
    resizeDebounce?.Dispose();
    resizeDebounce = new System.Threading.Timer(_ =>
    {
        Dispatcher.Invoke(() =>
        {
            if (viewer?.NativeHandle != IntPtr.Zero)
                ResizeViewer(viewer.NativeHandle, panel.Width, panel.Height);
        });
    }, null, 50, Timeout.Infinite);
};
```

This prevents multiple resize events from hitting OCCT simultaneously.

---

### ✅ TL;DR

* Your crash on resize is **use-after-free / invalid native pointer**, not the DXF or batch drawing.
* Fix by **stopping timers, detaching events, and not recreating viewers unnecessarily**.
* Always check `viewer.NativeHandle != IntPtr.Zero` before calling OCCT methods.
* Use **debounce** or **synchronized access** for resize/redraw events.

---
# 🥔Improved Code
```csharp
private void DisposeViewer(ref ViewerHandle viewer, ref bool isDisposingFlag, System.Windows.Forms.Panel panel)
{
    if (viewer == null) return;

    isDisposingFlag = true;

    // Stop timers first
    redrawTimer2D?.Stop();
    redrawTimer3D?.Stop();
    autoRotateTimer?.Stop();

    // Clear OCCT shapes safely
    if (viewer.NativeHandle != IntPtr.Zero)
    {
        ClearAllShapes(viewer.NativeHandle);
        UpdateView(viewer.NativeHandle, isDisposingFlag);
    }

    viewer = null;

    // Dispose panel safely
    if (panel != null)
    {
        panel.Resize -= ResizeHandler; // detach resize event
        panel.Dispose();
    }

    isDisposingFlag = false;
}
// 1️⃣ Define the handler in your class
private void ResizeHandler(object sender, EventArgs e)
{
    var panel = sender as System.Windows.Forms.Panel;
    if (viewer != null && viewer.NativeHandle != IntPtr.Zero && panel != null)
    {
        ResizeViewer(viewer.NativeHandle, panel.Width, panel.Height);
    }
}


// Handle resizing
panel.Resize += (s, e) =>
{
    resizeDebounce?.Dispose();
    resizeDebounce = new System.Threading.Timer(_ =>
    {
        Dispatcher.Invoke(() =>
        {
            if (viewer?.NativeHandle != IntPtr.Zero)
                ResizeViewer(viewer.NativeHandle, panel.Width, panel.Height);
        });
    }, null, 50, Timeout.Infinite);
};
```