### 🔍 What's going on?

- `VisualOffset` is a protected property defined in the **`Visual`** class, but it's not publicly accessible from a `UIElement` or `FrameworkElement` like `Rectangle`.

- So when you do this:
  ```csharp
  Console.WriteLine(Beam.VisualOffset.Y); // ❌ Compile-time error
  ```
  You're accessing a property that doesn't exist publicly on `Rectangle`.

---

### ✅ What should you use instead?

To get the **position of a `Rectangle` inside a Canvas**, you can use `Canvas.GetLeft()` and `Canvas.GetTop()`:

```csharp
foreach (var beam in BeamHelper._beamCanvas.Children.OfType<Rectangle>())
{
    double left = Canvas.GetLeft(beam);
    double top = Canvas.GetTop(beam);

    Console.WriteLine($"Left: {left}, Top: {top}");
}
```

This gives you the offset position of the rectangle relative to the canvas it's placed on.

---

### ⚠️ Extra tip: Handling NaN

Sometimes, `Canvas.GetLeft()` or `GetTop()` can return `double.NaN` if the position hasn’t been explicitly set. So you might want to default to `0` like this:

```csharp
double left = double.IsNaN(Canvas.GetLeft(beam)) ? 0 : Canvas.GetLeft(beam);
double top = double.IsNaN(Canvas.GetTop(beam)) ? 0 : Canvas.GetTop(beam);
```

---