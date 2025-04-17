## 📘 **DrawPartitionScale – Dynamically Draw Ellipses on a WPF Canvas**


This tutorial explains how to **dynamically draw partition scale markers** as pairs of `Ellipse` elements on a WPF `Canvas`. These markers appear at regular intervals along a beam, based on the maximum length of the beam and a scaling factor. This is particularly useful in CAD systems or structural layout visualizations.

---

### ✅ Method Signature

```csharp
public void DrawPartitionScale(double lengthMax, double factor)
```

#### Parameters:
- `lengthMax`: The maximum length of the beam (in mm or any logical unit).
- `factor`: The display scaling factor (e.g., `1.0` if 1mm = 1px, or a custom zoom level).

---

### 📌 Functional Overview

The method works by:
- Clearing existing `Ellipse` markers from the `Canvas`.
- Calculating the first dot's position (`startOffset`).
- Drawing top and bottom dots (`Ellipse`) at each partition point.
- Repeating this until the scaled `lengthMax` is reached.

---

### 🔁 Internal Logic

#### 1. **Start Position**
```csharp
double startOffset = (300 * factor) - 5;
```
This places the first marker at 300mm from origin (adjusted by `-5` for visual centering).

#### 2. **Spacing**
```csharp
double spacing = 600 * factor;
```
Each pair of Ellipses (partition markers) are drawn every 600mm.

#### 3. **Clear Existing Ellipses**
```csharp
var ellipses = beamCanvas.Children.OfType<Ellipse>().ToList();
foreach (var ellipse in ellipses)
{
    beamCanvas.Children.Remove(ellipse);
}
```
Only `Ellipse` elements are removed, preserving other UI content.

#### 4. **Drawing Loop**
```csharp
while (currentPos <= (lengthMax * factor))
{
    // top + bottom dot logic
    currentPos += spacing;
}
```
Loops until the scaled beam length is reached, placing markers along the X-axis.

---

### 🧩 Required XAML Style

Add the following style into your App.xaml or ResourceDictionary:

```xml
<Style x:Key="EllipseStyle" TargetType="Ellipse">
    <Setter Property="Width" Value="10" />
    <Setter Property="Height" Value="10" />
    <Setter Property="Fill" Value="Red" />
    <Setter Property="Stroke" Value="Black" />
    <Setter Property="StrokeThickness" Value="1" />
</Style>
```

---

### 🛠 Example Usage

```csharp
DrawPartitionScale(lengthMax: 5000, factor: 1.0);
```

This will draw markers from `300mm` to `5000mm`, spaced every `600mm`.

---

### 📦 Full Code (Copy-Paste Ready)

```csharp
public void DrawPartitionScale(double lengthMax, double factor)
{
    // Step 1: Define offset and spacing based on factor
    double startOffset = (300 * factor) - 5;  // in mm (converted by factor)
    double spacing = 600 * factor;           // in mm (converted by factor)

    double currentPos = startOffset;

    // Step 2: Remove previously added ellipses
    var ellipses = beamCanvas.Children.OfType<Ellipse>().ToList();
    foreach (var ellipse in ellipses)
    {
        beamCanvas.Children.Remove(ellipse);
    }

    // Step 3: Draw ellipses along the beam
    while (currentPos <= (lengthMax * factor))
    {
        // Top ellipse
        var topDot = new Ellipse
        {
            Style = (Style)FindResource("EllipseStyle")
        };
        Canvas.SetLeft(topDot, currentPos);
        Canvas.SetTop(topDot, 65); // Adjust this value to move vertically
        beamCanvas.Children.Add(topDot);

        // Bottom ellipse
        var bottomDot = new Ellipse
        {
            Style = (Style)FindResource("EllipseStyle")
        };
        Canvas.SetLeft(bottomDot, currentPos);
        Canvas.SetTop(bottomDot, 215); // Adjust this value to move vertically
        beamCanvas.Children.Add(bottomDot);

        // Step 4: Move to next position
        currentPos += spacing;
    }
}
```

### 📦 Full Code (More Concised Version)

```csharp
public void DrawPartitionScale(double lengthMax, double factor)
{
    ClearEllipses();

    for (double pos = (300 * factor) - 5; pos <= lengthMax * factor; pos += 600 * factor)
        AddDotsAt(pos);
}

private void ClearEllipses() =>
    beamCanvas.Children
        .OfType<Ellipse>()
        .ToList()
        .ForEach(e => beamCanvas.Children.Remove(e));

private void AddDotsAt(double x)
{
    AddDot(x, 65);   // Top
    AddDot(x, 215);  // Bottom
}

private void AddDot(double x, double y)
{
    var dot = new Ellipse { Style = (Style)FindResource("EllipseStyle") };
    Canvas.SetLeft(dot, x);
    Canvas.SetTop(dot, y);
    beamCanvas.Children.Add(dot);
}
```


### 🔚 Summary

| Feature            | Description                             |
|--------------------|------------------------------------------|
| 🔄 Dynamic Drawing | Automatically adjusts to `lengthMax`     |
| 🎨 Styled Output   | Uses WPF `Style` for clean visuals        |
| 🧹 Clean UI        | Old markers are removed before redrawing |
| 📐 Scalable        | Supports scaling via `factor`            |


