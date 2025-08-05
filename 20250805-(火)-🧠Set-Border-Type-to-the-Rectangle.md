To apply a `DashArray` from your `BorderType` (which is of type `string`) to the `Rectangle`, you need to first resolve the selected `LineStyleItem` from the `LineStyles` collection and then assign its `DashArray` to the `Rectangle.StrokeDashArray`.

Here’s a complete solution assuming:

* You have a `LineStyles` collection (`ObservableCollection<LineStyleItem>`)
* You have a `BorderType` property bound to the selected label (`string`)
* You want to draw a `Rectangle` using the selected style's `DashArray`

---

### ✅ Full Code Solution

#### Step 1: Your `LineStyleItem` class is already correct — no changes needed.

#### Step 2: Make sure these two properties exist in your view model or code-behind:

```csharp
public ObservableCollection<LineStyleItem> LineStyles { get; set; } =
    new ObservableCollection<LineStyleItem>(LineStyleItem.GetDefaultLineStyles());

public string BorderType { get; set; } // Bound to ComboBox.SelectedItem or SelectedValue
```

#### Step 3: Add the helper method to get the selected `LineStyleItem`:

```csharp
private LineStyleItem GetSelectedLineStyle()
{
    return LineStyles.FirstOrDefault(ls => ls.Label == BorderType);
}
```

#### Step 4: Use this in your `Draw2DSquare` method:

```csharp
private void Draw2DSquare()
{
    Canvas2DPreview.Children.Clear();

    double rectWidth = 100;
    double rectHeight = 100;
    double rectLeft = 130;
    double rectTop = 50;

    var selectedStyle = GetSelectedLineStyle();


    var square = new Rectangle
    {
        Width = rectWidth,
        Height = rectHeight,
        Stroke = TryGetBrush(model.BorderBrush, Brushes.Blue),
        StrokeThickness = TryGetDouble(model.BorderThickness, 2),
        Fill = TryGetBrush(model.Background, Brushes.LightBlue),
    };

    if (selectedStyle?.DashArray != null)
    {
        square.StrokeDashArray = selectedStyle.DashArray;
    }


    Canvas.SetLeft(square, rectLeft);
    Canvas.SetTop(square, rectTop);
    Canvas2DPreview.Children.Add(square);

    var text = new TextBlock
    {
        Text = model.Title,
        Foreground = TryGetBrush(model.Foreground, Brushes.Black),
        FontSize = TryGetDouble(model.FontSize, 14),
        FontWeight = TryGetFontWeight(model.FontWeight, FontWeights.Bold),
        FontStyle = TryGetFontStyle(model.FontStyle, FontStyles.Normal),
        FontFamily = TryGetFontFamily(model.FontFamily, new FontFamily("Segoe UI"))
    };

    // Measure the actual size of the text
    text.Measure(new Size(double.PositiveInfinity, double.PositiveInfinity));
    Size textSize = text.DesiredSize;

    // Calculate centered position
    double textLeft = rectLeft + (rectWidth - textSize.Width) / 2;
    double textTop = rectTop + (rectHeight - textSize.Height) / 2;

    Canvas.SetLeft(text, textLeft);
    Canvas.SetTop(text, textTop);
    Canvas2DPreview.Children.Add(text);
}

private LineStyleItem GetSelectedLineStyle()
{
    return LineStyles.FirstOrDefault(ls => ls.Label == model.BorderType);
}

```

---

### ❗ Optional: Debug Logging (to help during development)

Add this inside `Draw2DSquare()` if needed:

```csharp
Console.WriteLine($"Selected BorderType: {BorderType}");
if (selectedStyle != null)
{
    Console.WriteLine($"DashArray: {(selectedStyle.DashArray != null ? string.Join(",", selectedStyle.DashArray) : "None")}");
}
```

---

### ✅ Summary

| Part                     | Description                                               |
| ------------------------ | --------------------------------------------------------- |
| `LineStyles`             | Collection of line styles, each with color + dash pattern |
| `BorderType`             | Selected label (e.g., `"点線1"`)                            |
| `GetSelectedLineStyle()` | Resolves full style info from `BorderType`                |
| `Draw2DSquare()`         | Applies style to `Rectangle` and renders it to canvas     |

---

To set the `Stroke` color of the `Rectangle` to your `model.BorderBrush` in WPF, you should **convert `model.BorderBrush` (string or custom object) to a Brush** using a utility method like `TryGetBrush`.

Here’s the **correct and complete** version of the rectangle creation code that safely uses `model.BorderBrush`:

---

### ✅ **Updated Code:**

```csharp
var square = new Rectangle
{
    Width = rectWidth,
    Height = rectHeight,
    Stroke = TryGetBrush(model.BorderBrush, Brushes.Blue), // ← use your model here
    StrokeThickness = TryGetDouble(model.BorderThickness, 2),
    Fill = TryGetBrush(model.Background, Brushes.LightBlue),
};
```

---

### 🔧 `TryGetBrush` Method Example:

Make sure you have a method like this to convert from string or object to `Brush`:

```csharp
private Brush TryGetBrush(object input, Brush fallback)
{
    if (input is Brush brush)
        return brush;

    if (input is string colorStr)
    {
        try
        {
            var converter = new BrushConverter();
            return (Brush)converter.ConvertFromString(colorStr) ?? fallback;
        }
        catch
        {
            return fallback;
        }
    }

    return fallback;
}
```

---

### ✅ Example Usage:

Assuming `model.BorderBrush = "#FF336699"` or `model.BorderBrush = Brushes.Red`, then:

* This will convert it to the actual `Brush` and apply it to `Stroke`.
* If `model.BorderBrush` is null or invalid, it falls back to `Brushes.Blue`.

---

### 🧪 Optional Debug Check:

```csharp
Debug.WriteLine($"Border Brush: {model.BorderBrush}");
```

This will help confirm what’s in `model.BorderBrush` at runtime.

---


