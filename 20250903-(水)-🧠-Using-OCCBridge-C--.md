## **Step 1: Setup your WPF Project**

1. Open your WPF project in Visual Studio (e.g., `Potato` project).

2. Add a **reference to the OCCBridge DLL** you built earlier:

   * Right-click `References` → `Add Reference…` → `Browse`.
   * Navigate to your compiled `OCCBridge.dll` (e.g., `$(SolutionDir)OCCBridge\x64\Debug\OCCBridge.dll`).
   * Select it and click **OK**.

3. Verify the DLL appears in your **References**.

---

## **Step 2: Add `using` Statements**

At the top of your WPF `.cs` file where you want to use `Potato`:

```csharp
using OCCBridge;        // Namespace of your C++/CLI DLL
using static OCCBridge.Potato;  // Import all static members
```

> Explanation:
>
> * `using OCCBridge;` lets you access types like `ViewerHandle`.
> * `using static OCCBridge.Potato;` lets you call `ResizeViewer`, `DrawBox`, etc., directly **without prefixing `Potato.`**

---

## **Step 3: Initialize the Viewer**

1. Create a **ViewerHandle** from a WPF control (e.g., a `Grid` or `WindowsFormsHost` hosting your OpenGL area):

```csharp
// Suppose you have a panel named "viewerPanel" in XAML
ViewerHandle viewer = CreateViewer(
    viewerPanel.Handle,   // IntPtr to your window handle
    (int)viewerPanel.ActualWidth,
    (int)viewerPanel.ActualHeight
);
```

> Note: `viewerPanel.Handle` is needed for interop. In WPF, you may need to host it in a `WindowsFormsHost` to get a HWND handle.

---

## **Step 4: Draw a Box**

Since we imported static members, you can now directly call:

```csharp
DrawBox(
    viewer.ContextPtr,
    10, 20, 30,   // Dimensions dx, dy, dz
    255, 0, 0,    // RGB face color
    0.5,          // Transparency (0-1)
    2,            // Edge width
    0, 0, 0       // Edge color RGB
);
```

> No need to write `Potato.DrawBox(...)`.

---

## **Step 5: Update Viewer / Resize**

```csharp
// Resize viewer if panel size changes
ResizeViewer(viewer.ContextPtr, (int)viewerPanel.ActualWidth, (int)viewerPanel.ActualHeight);

// Fit all objects to view
FitAll(viewer.ViewPtr);

// Change background color
SetBackgroundColor(viewer.ViewPtr, 0, 0, 0); // Black
```

---

## **Step 6: Rotate / Zoom / Pan**

```csharp
// Rotate
StartRotation(viewer.ViewPtr, 0, 0);
Rotate(viewer.ViewPtr, 10, 20);

// Pan
Pan(viewer.ViewPtr, 5, 5);

// Zoom
Zoom(viewer.ViewPtr, 1.2);
ZoomAt(viewer.ViewPtr, 100, 100, 1.5);
```

---

## **Step 7: Toggle Display Modes**

```csharp
SetWireframe(viewer.ContextPtr);  // Wireframe
SetShaded(viewer.ContextPtr);     // Shaded
```

---

## **Step 8: Show / Hide Axis Triad**

```csharp
ShowAxisTriad(viewer.ContextPtr);
HideAxisTriad(viewer.ContextPtr, viewer.ViewPtr);
```

---

## **Step 9: Clear Shapes**

```csharp
ClearAllShapes(viewer.ContextPtr);
```

---

## **Step 10: Optional – Wrap `ViewerHandle` with Extension Methods**

If you want **even cleaner syntax**, create a C# file:

```csharp
namespace OCCBridge
{
    public static class ViewerHandleExtensions
    {
        public static void DrawBox(this ViewerHandle viewer, double dx, double dy, double dz,
            int r, int g, int b, double transparency, double edgeWidth, int er, int eg, int eb)
        {
            Potato.DrawBox(viewer.ContextPtr, dx, dy, dz, r, g, b, transparency, edgeWidth, er, eg, eb);
        }

        public static void Resize(this ViewerHandle viewer, int width, int height)
        {
            Potato.ResizeViewer(viewer.ContextPtr, width, height);
        }
    }
}
```

Then usage becomes **very clean**:

```csharp
viewer.Resize((int)viewerPanel.ActualWidth, (int)viewerPanel.ActualHeight);
viewer.DrawBox(10, 20, 30, 255, 0, 0, 0.5, 2, 0, 0, 0);
```

---

### ✅ **Key Points**

1. `using static OCCBridge.Potato` → allows direct calls to all static methods.
2. All methods in `Potato` are **static**, so they belong to the class, not an instance.
3. `ViewerHandle` holds your `V3d_View` and `AIS_InteractiveContext` pointers from OCCT.
4. Extension methods are optional but make your code more **OOP-friendly**.
5. Make sure your `OCCBridge.dll` is referenced correctly in WPF, otherwise GitHub Actions / CI will fail.

---

