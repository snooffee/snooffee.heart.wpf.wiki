## 🧱 Goal 1:

Bind the properties of your `EnvInsatsuyousetteiModel` instance to a dynamically created `Button`.

### 🪄 1. Create your model instance

```csharp
var model = new EnvInsatsuyousetteiModel
{
    Title = "My Button",
    Background = "LightBlue",
    FontSize = "14",
    Foreground = "White",
    BorderBrush = "Black",
    BorderThickness = "2"
};
```

---

### 🧷 2. Create and bind the button

```csharp
var button = new Button
{
    Padding = new Thickness(6),
    Margin = new Thickness(2),
    Width = 100,
    Tag = model.Id // optional
};

// Set DataContext to model
button.DataContext = model;

// Bind Content to Title
button.SetBinding(Button.ContentProperty, new Binding("Title"));

// Bind Background to Background
button.SetBinding(Button.BackgroundProperty, new Binding("Background"));

// Bind Foreground to Foreground
button.SetBinding(Button.ForegroundProperty, new Binding("Foreground"));

// Bind FontSize to FontSize (convert string to double)
button.SetBinding(Button.FontSizeProperty, new Binding("FontSize")
{
    Converter = new StringToDoubleConverter()
});

// Bind BorderBrush
button.SetBinding(Button.BorderBrushProperty, new Binding("BorderBrush"));

// Bind BorderThickness (convert string like "2" to Thickness)
button.SetBinding(Button.BorderThicknessProperty, new Binding("BorderThickness")
{
    Converter = new StringToThicknessConverter()
});
```

---

### 🧪 3. Define Converters

You need to define converters for properties like `FontSize` and `BorderThickness`, since they are stored as `string` in your model.

#### 👉 StringToDoubleConverter

```csharp
public class StringToDoubleConverter : IValueConverter
{
    public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
    {
        return double.TryParse(value?.ToString(), out var result) ? result : 12.0;
    }

    public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
    {
        return value?.ToString() ?? "12";
    }
}
```

#### 👉 StringToThicknessConverter

```csharp
public class StringToThicknessConverter : IValueConverter
{
    public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
    {
        if (double.TryParse(value?.ToString(), out var thickness))
            return new Thickness(thickness);
        return new Thickness(1);
    }

    public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
    {
        if (value is Thickness t)
            return t.Left.ToString(); // assume uniform thickness
        return "1";
    }
}
```

---

### 🧷 4. Register Converters (if needed globally)

If you're not using them globally, you can instantiate them inline. But if needed across your project:

```csharp
<Application.Resources>
    <local:StringToDoubleConverter x:Key="StringToDoubleConverter" />
    <local:StringToThicknessConverter x:Key="StringToThicknessConverter" />
</Application.Resources>
```

And use in code:

```csharp
button.SetBinding(Button.FontSizeProperty, new Binding("FontSize")
{
    Converter = (IValueConverter)Application.Current.Resources["StringToDoubleConverter"]
});
```

---

### ✅ Result

You now have a `Button` bound to your `EnvInsatsuyousetteiModel`. When you update properties on the model, the button's appearance updates automatically (thanks to `INotifyPropertyChanged` from `BaseViewModel`).

---

## ✅ Goal 2:

Update your `Draw2DSquare()` to use values from an instance of `EnvInsatsuyousetteiModel`.


### 🧱 Step 1: Pass your model to the `Draw2DSquare()` method

Update the method to accept the model:

```csharp
private void Draw2DSquare(EnvInsatsuyousetteiModel model)
```

---

### 🎨 Step 2: Parse strings to appropriate types

Since your model stores properties like `"FontSize"` and `"Background"` as strings, you'll need to **convert them** using helper functions.

---

### ✅ Step 3: Final code

```csharp
private void Draw2DSquare(EnvInsatsuyousetteiModel model)
{
    Canvas2DPreview.Children.Clear();

    var square = new Rectangle
    {
        Width = 100,
        Height = 100,
        Stroke = TryGetBrush(model.BorderBrush, Brushes.Blue),
        StrokeThickness = TryGetDouble(model.BorderThickness, 2),
        Fill = TryGetBrush(model.Background, Brushes.LightBlue)
    };

    Canvas.SetLeft(square, 50);
    Canvas.SetTop(square, 50);
    Canvas2DPreview.Children.Add(square);

    var text = new TextBlock
    {
        Text = model.Title ?? "2D Square",
        Foreground = TryGetBrush(model.Foreground, Brushes.Black),
        FontSize = TryGetDouble(model.FontSize, 14),
        FontWeight = TryGetFontWeight(model.FontWeight, FontWeights.Bold),
        FontStyle = TryGetFontStyle(model.FontStyle, FontStyles.Normal),
        FontFamily = TryGetFontFamily(model.FontFamily, new FontFamily("Segoe UI"))
    };

    Canvas.SetLeft(text, 65);
    Canvas.SetTop(text, 90);
    Canvas2DPreview.Children.Add(text);
}
```

---

### 🧰 Helper methods

```csharp
private Brush TryGetBrush(string value, Brush fallback)
{
    try { return (Brush)new BrushConverter().ConvertFromString(value); }
    catch { return fallback; }
}

private double TryGetDouble(string value, double fallback)
{
    return double.TryParse(value, out var result) ? result : fallback;
}

private FontWeight TryGetFontWeight(string value, FontWeight fallback)
{
    try { return (FontWeight)new FontWeightConverter().ConvertFromString(value); }
    catch { return fallback; }
}

private FontStyle TryGetFontStyle(string value, FontStyle fallback)
{
    try { return (FontStyle)new FontStyleConverter().ConvertFromString(value); }
    catch { return fallback; }
}

private FontFamily TryGetFontFamily(string value, FontFamily fallback)
{
    try { return new FontFamily(value); }
    catch { return fallback; }
}
```

---

## ✅ Usage

Just call it like:

```csharp
Draw2DSquare(myModelInstance);
```

---

## 📝 Summary

* `Canvas` children like `Rectangle` don’t support WPF bindings in code-behind—so you set values manually.
* Your model stores visual settings as `string`, so you need to **convert them to `Brush`, `FontFamily`, etc.**.
* The use of `TryGetBrush`, `TryGetDouble`, etc. ensures robustness even with invalid strings.


