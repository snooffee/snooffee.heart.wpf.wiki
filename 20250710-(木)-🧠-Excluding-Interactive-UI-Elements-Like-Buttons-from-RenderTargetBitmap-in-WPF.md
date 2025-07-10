When rendering a `Canvas` as a `Bitmap` in WPF — such as for exporting visuals, screenshots, or printing — you might run into an issue where **UI elements like Buttons are also rendered**, even if they are meant to be interactive only.

In this tutorial, we will learn how to **exclude those buttons from being rendered** using a clean and reversible approach.

---

## ⚠️ Problem: Buttons Rendered Into Bitmap

In this code:

```csharp
new VisualBrush(Beam.beamCanvas)
```

Everything in `beamCanvas` — including dynamically added `Button` elements — gets rendered into the bitmap.

This is problematic when you use `RenderTargetBitmap` to create visual exports of your canvas layout and don’t want interactive controls like “ADD” buttons included.

---

## ✅ Solution: Temporarily Hide Buttons Before Rendering

We solve this in 4 steps:

| Step | Action                                         |
| ---- | ---------------------------------------------- |
| 1    | Identify buttons that shouldn’t be rendered    |
| 2    | Temporarily set their `Visibility = Collapsed` |
| 3    | Perform the bitmap rendering                   |
| 4    | Restore the original visibility                |

---

## 🧱 Setup: Tag Buttons When You Create Them

When adding the buttons (e.g. inside your beam drawing logic), tag them like this:

```csharp
button.Tag = "AddButton";
```

This makes it easy to locate them later.

---

## 💻 Final Code: `RenderCanvasHalf(...)` Implementation

```csharp
private RenderTargetBitmap RenderCanvasHalf(double viewboxTop, double viewboxBottom, int canvasWidth, int halfHeight)
{
    // 1. Find all buttons tagged as "AddButton"
    var buttonsToHide = Beam.beamCanvas.Children
        .OfType<Button>()
        .Where(btn => btn.Tag?.ToString() == "AddButton")
        .ToList();

    // 2. Hide them temporarily
    foreach (var btn in buttonsToHide)
    {
        btn.Visibility = Visibility.Collapsed;
    }

    // 3. Render the bitmap
    var bitmap = new RenderTargetBitmap(canvasWidth, halfHeight, 96, 96, PixelFormats.Pbgra32);
    DrawingVisual visual = new DrawingVisual();
    using (DrawingContext dc = visual.RenderOpen())
    {
        dc.DrawRectangle(
            new VisualBrush(Beam.beamCanvas)
            {
                Viewbox = new Rect(0, viewboxTop, 1, viewboxBottom),
                ViewboxUnits = BrushMappingMode.RelativeToBoundingBox
            },
            null,
            new Rect(0, 0, canvasWidth, halfHeight));
    }
    bitmap.Render(visual);

    // 4. Restore the visibility
    foreach (var btn in buttonsToHide)
    {
        btn.Visibility = Visibility.Visible;
    }

    return bitmap;
}
```

---

## 🧠 Alternative Strategies

| Option                          | Description                                                                                             |
| ------------------------------- | ------------------------------------------------------------------------------------------------------- |
| 💡 **Use Layers**               | Move the buttons into a separate canvas/layer that’s not part of `beamCanvas`.                          |
| 🎯 **Render Specific Elements** | Instead of rendering the full canvas, selectively draw only `Rectangles`, `Lines`, etc., for the beams. |
| 🎨 **Use `DrawingGroup`**       | Construct your drawing as a pure `DrawingVisual` without UI controls to isolate rendering content.      |

---

## ✅ Summary

* Buttons added for interaction (like "ADD") are also visual children of `Canvas`, and get rendered unless excluded.
* You can **temporarily hide buttons**, render, and then restore visibility.
* Always tag elements you want to exclude/include during rendering.

---

