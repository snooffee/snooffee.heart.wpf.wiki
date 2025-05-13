Create and manage a dynamic beam canvas in a WPF (Windows Presentation Foundation) application using C#. We'll start with a static XAML-defined canvas, explore the challenges of modifying it at runtime, and then move on to creating and managing canvas elements dynamically through code. This approach is especially useful when you need to update the UI based on user interactions or data changes.

---

## 📐 Part 1: Static Canvas Defined in XAML

Initially, the canvas is defined statically in XAML with various elements like `TextBlock` and `Line` to represent beam sections.

### 📄 XAML Code

```xml

<Canvas Name="beamCanvas" Background="Transparent" Margin="20" Height="300">

    <!-- Single Beam Section Label -->
    <TextBlock Text="シングル" FontSize="16" Foreground="White" Canvas.Top="0" Canvas.Left="10"/>


    <!-- Measurement Lines for Single Beam Section -->
    <Line X1="0" Y1="40" X2="0" Y2="120" Stroke="White" StrokeThickness="1" StrokeDashArray="2,2"/>
    <TextBlock Text="0m" Foreground="White" FontSize="13" Canvas.Left="5" Canvas.Top="120"/>

    <Line X1="300" Y1="40" X2="300" Y2="120" Stroke="White" StrokeThickness="1" StrokeDashArray="2,2"/>
    <TextBlock Canvas.Left="300" Canvas.Top="120" Style="{StaticResource LengthTextBlockStyle}">
        <TextBlock.Text>
            <MultiBinding Converter="{StaticResource GroupIdLengthSelectorConverter}" ConverterParameter="2000" StringFormat="{}{0} m">
                <Binding Path="Id" />
                <Binding Path="LengthMin" />
                <Binding Path="LengthMax" />
            </MultiBinding>
        </TextBlock.Text>
    </TextBlock>


    <Line Y1="40" Y2="120" Stroke="yellow" StrokeThickness="1" StrokeDashArray="2,2">
        <Line.X1>
            <MultiBinding Converter="{StaticResource DivisionMultiConverter}" ConverterParameter="1">
                <Binding Path="LengthMin" FallbackValue="0"/>
                <Binding Path="Factor" FallbackValue="1"/>
                <Binding Mode="TwoWay"/>
            </MultiBinding>
        </Line.X1>
        <Line.X2>
            <MultiBinding Converter="{StaticResource DivisionMultiConverter}" ConverterParameter="1">
                <Binding Path="LengthMin" FallbackValue="0"/>
                <Binding Path="Factor" FallbackValue="1"/>
                <Binding Mode="TwoWay"/>
            </MultiBinding>
        </Line.X2>
    </Line>
    <TextBlock Text="{Binding LengthMin, Converter={StaticResource DivisionConverter}, ConverterParameter=1000,StringFormat=' {0} m', FallbackValue=''}" 
           Style="{StaticResource LengthTextBlockStyle}" 
           Canvas.Top="120">
        <Canvas.Left>
            <MultiBinding Converter="{StaticResource DivisionMultiConverter}" ConverterParameter="1.02">
                <Binding Path="LengthMin" FallbackValue="0"/>
                <Binding Path="Factor" FallbackValue="1"/>
                <Binding Mode="TwoWay"/>
            </MultiBinding>
        </Canvas.Left>
    </TextBlock>

    <Line X1="600" Y1="40" X2="600" Y2="120" Stroke="White" StrokeThickness="1" StrokeDashArray="2,2"/>
    <TextBlock Canvas.Left="600" Canvas.Top="120" Style="{StaticResource LengthTextBlockStyle}">
        <TextBlock.Text>
            <MultiBinding Converter="{StaticResource GroupIdLengthSelectorConverterVisibility}" ConverterParameter="1000" StringFormat="{}{0}">
                <Binding Path="Id" />
                <Binding Path="LengthMin" />
                <Binding Path="LengthMax" />
            </MultiBinding>
        </TextBlock.Text>
    </TextBlock>

    <!-- Horizontal Dashed Line for Single Beam Section -->
    <Line X1="0" Y1="120" X2="640" Y2="120" Stroke="White" StrokeThickness="1" StrokeDashArray="4,4"/>


    <!-- Double Beam Section Label -->
    <TextBlock Text="ダブル" FontSize="16" Foreground="White" Canvas.Top="150" Canvas.Left="10"/>


    <!-- Measurement Lines for Double Beam Section -->
    <Line X1="0" Y1="170" X2="0" Y2="270" Stroke="White" StrokeThickness="1" StrokeDashArray="2,2"/>
    <TextBlock Text="0m" Foreground="White" FontSize="13" Canvas.Left="5" Canvas.Top="270"/>

    <Line X1="300" Y1="170" X2="300" Y2="270" Stroke="White" StrokeThickness="1" StrokeDashArray="2,2"/>
    <TextBlock Canvas.Left="300" Canvas.Top="270" Style="{StaticResource LengthTextBlockStyle}">
        <TextBlock.Text>
            <MultiBinding Converter="{StaticResource GroupIdLengthSelectorConverter}" ConverterParameter="2000" StringFormat="{}{0} m">
                <Binding Path="Id" />
                <Binding Path="LengthMin" />
                <Binding Path="LengthMax" />
            </MultiBinding>
        </TextBlock.Text>
    </TextBlock>


    <Line Y1="170" Y2="270" Stroke="yellow" StrokeThickness="1" StrokeDashArray="2,2">
        <Line.X1>
            <MultiBinding Converter="{StaticResource DivisionMultiConverter}" ConverterParameter="1">
                <Binding Path="LengthMin" FallbackValue="0"/>
                <Binding Path="Factor" FallbackValue="1"/>
                <Binding Mode="OneWay"/>
            </MultiBinding>
        </Line.X1>
        <Line.X2>
            <MultiBinding Converter="{StaticResource DivisionMultiConverter}" ConverterParameter="1">
                <Binding Path="LengthMin" FallbackValue="0"/>
                <Binding Path="Factor" FallbackValue="1"/>
                <Binding Mode="OneWay"/>
            </MultiBinding>
        </Line.X2>
    </Line>
    <TextBlock Text="{Binding LengthMin, Converter={StaticResource DivisionConverter}, ConverterParameter=1000,StringFormat=' {0} m', FallbackValue=''}" 
       Style="{StaticResource LengthTextBlockStyle}" 
       Canvas.Top="270">
        <Canvas.Left>
            <MultiBinding Converter="{StaticResource DivisionMultiConverter}" ConverterParameter="1.02">
                <Binding Path="LengthMin" FallbackValue=""/>
                <Binding Path="Factor" FallbackValue="1"/>
                <Binding Mode="TwoWay"/>
            </MultiBinding>
        </Canvas.Left>
    </TextBlock>
    <Line X1="600" Y1="170" X2="600" Y2="270" Stroke="White" StrokeThickness="1" StrokeDashArray="2,2"/>

    <TextBlock Canvas.Left="600" Canvas.Top="270" Style="{StaticResource LengthTextBlockStyle}">
        <TextBlock.Text>
            <MultiBinding Converter="{StaticResource GroupIdLengthSelectorConverterVisibility}" ConverterParameter="1000" StringFormat="{}{0}">
                <Binding Path="Id" />
                <Binding Path="LengthMin" />
                <Binding Path="LengthMax" />
            </MultiBinding>
        </TextBlock.Text>
    </TextBlock>

    <!-- Horizontal Dashed Line for Double Beam Section -->
    <Line X1="0" Y1="270" X2="640" Y2="270" Stroke="White" StrokeThickness="1" StrokeDashArray="4,4"/>

</Canvas>
```



### 🧩 Explanation

* **Canvas**: A layout panel that allows absolute positioning of child elements.
* **TextBlock**: Displays text; used here for labels like "シングル" (Single) and measurements.
* **Line**: Draws lines to represent beam measurements.
* **Bindings**: Used to dynamically display data from the underlying data context.([Microsoft Learn][1], [Experts Exchange][2])

### ⚠️ Challenge

When attempting to clear or update these elements at runtime, it becomes cumbersome because they are statically defined in XAML. Removing or modifying them requires additional logic to identify and manage each element.

---

## 🔄 Part 2: Clearing Canvas Elements Dynamically

To manage canvas elements dynamically, we need a method to clear existing elements.

### 🧹 ClearAllBeams Method

```csharp
public static async Task ClearAllBeams()
{
    if (_beamCanvas == null) return;

    var elementsToRemove = _beamCanvas.Children
        .OfType<UIElement>()
        .Where(el => el is Rectangle || el is TextBlock || el is Line)
        .ToList();

    foreach (var el in elementsToRemove)
    {
        _beamCanvas.Children.Remove(el);
    }
}
```



### 🧩 Explanation

* **\_beamCanvas**: The canvas instance where beam elements are drawn.
* **Children**: Collection of all child elements within the canvas.
* **OfType<UIElement>()**: Filters the children to UI elements.
* **Where(...)**: Further filters elements to those that are `Rectangle`, `TextBlock`, or `Line`.
* **ToList()**: Creates a list to avoid modification during iteration.
* **Remove(...)**: Removes each identified element from the canvas.

### ⚠️ Note

Directly modifying the `Children` collection while iterating over it can cause runtime errors. Hence, we create a separate list (`elementsToRemove`) to safely remove elements.([Stack Overflow][3])

---

## 🛠️ Part 3: Dynamically Adding Beam Elements

To overcome the limitations of static XAML-defined elements, we can dynamically create and add elements to the canvas using C#.

### 🧱 AddBeamCanvasStaticElements Method

```csharp
public async Task AddBeamCanvasStaticElements(double? LengthMin, double? LengthMax, double factor)
{
    if (BeamHelper._beamCanvas == null) return;

    var maxLabel = LengthMax / 1000;
    var meanLabel = maxLabel / 2;
    var minLabel = LengthMin / 1000;
    var minLabelLeft = LengthMin * factor;
    // === シングル Section ===
    BeamHelper._beamCanvas.Children.Add(new TextBlock
    {
        Text = "シングル",
        FontSize = 16,
        Foreground = Brushes.White
    });
    Canvas.SetTop(BeamHelper._beamCanvas.Children[^1], -10);
    Canvas.SetLeft(BeamHelper._beamCanvas.Children[^1], 5);

    BeamHelper._beamCanvas.Children.Add(new Line
    {
        X1 = 0,
        Y1 = 40,
        X2 = 0,
        Y2 = 120,
        Stroke = Brushes.White,
        StrokeThickness = 1,
        StrokeDashArray = new DoubleCollection { 2, 2 }
    });

    BeamHelper._beamCanvas.Children.Add(new TextBlock
    {
        Text = "0m",
        FontSize = 13,
        Foreground = Brushes.White
    });
    Canvas.SetTop(BeamHelper._beamCanvas.Children[^1], 120);
    Canvas.SetLeft(BeamHelper._beamCanvas.Children[^1], 0);

    BeamHelper._beamCanvas.Children.Add(new Line
    {
        X1 = 300,
        Y1 = 40,
        X2 = 300,
        Y2 = 120,
        Stroke = Brushes.White,
        StrokeThickness = 1,
        StrokeDashArray = new DoubleCollection { 2, 2 }
    });

    BeamHelper._beamCanvas.Children.Add(new TextBlock
    {
        Text = ((double)meanLabel).ToString("F2") + "m",
        FontSize = 13,
        Foreground = Brushes.White
    });
    Canvas.SetTop(BeamHelper._beamCanvas.Children[^1], 120);
    Canvas.SetLeft(BeamHelper._beamCanvas.Children[^1], 300);

    BeamHelper._beamCanvas.Children.Add(new TextBlock
    {
        Text = ((double)maxLabel).ToString("F2") + "m",
        FontSize = 13,
        Foreground = Brushes.White
    });
    Canvas.SetTop(BeamHelper._beamCanvas.Children[^1], 120);
    Canvas.SetLeft(BeamHelper._beamCanvas.Children[^1], 600);

    BeamHelper._beamCanvas.Children.Add(new TextBlock
    {
        Text = ((double)minLabel).ToString("F2") + "m",
        FontSize = 13,
        Foreground = Brushes.Yellow
    });
    Canvas.SetTop(BeamHelper._beamCanvas.Children[^1], 120);
    Canvas.SetLeft(BeamHelper._beamCanvas.Children[^1], (double)minLabelLeft);

    BeamHelper._beamCanvas.Children.Add(new Line
    {
        X1 = (double)minLabelLeft,
        Y1 = 40,
        X2 = (double)minLabelLeft,
        Y2 = 120,
        Stroke = Brushes.Yellow,
        StrokeThickness = 1,
        StrokeDashArray = new DoubleCollection { 2, 2 }
    });
    BeamHelper._beamCanvas.Children.Add(new Line
    {
        X1 = 600,
        Y1 = 40,
        X2 = 600,
        Y2 = 120,
        Stroke = Brushes.White,
        StrokeThickness = 1,
        StrokeDashArray = new DoubleCollection { 2, 2 }
    });
    BeamHelper._beamCanvas.Children.Add(new Line
    {
        X1 = 0,
        Y1 = 120,
        X2 = 640,
        Y2 = 120,
        Stroke = Brushes.White,
        StrokeThickness = 1,
        StrokeDashArray = new DoubleCollection { 4, 4 }
    });

    // === ダブル Section ===
    BeamHelper._beamCanvas.Children.Add(new TextBlock
    {
        Text = "ダブル",
        FontSize = 16,
        Foreground = Brushes.White
    });
    Canvas.SetTop(BeamHelper._beamCanvas.Children[^1], 140);
    Canvas.SetLeft(BeamHelper._beamCanvas.Children[^1], 5);

    BeamHelper._beamCanvas.Children.Add(new Line
    {
        X1 = 0,
        Y1 = 170,
        X2 = 0,
        Y2 = 270,
        Stroke = Brushes.White,
        StrokeThickness = 1,
        StrokeDashArray = new DoubleCollection { 2, 2 }
    });

    BeamHelper._beamCanvas.Children.Add(new TextBlock
    {
        Text = "0m",
        FontSize = 13,
        Foreground = Brushes.White
    });
    Canvas.SetTop(BeamHelper._beamCanvas.Children[^1], 270);
    Canvas.SetLeft(BeamHelper._beamCanvas.Children[^1], 0);

    BeamHelper._beamCanvas.Children.Add(new Line
    {
        X1 = 300,
        Y1 = 170,
        X2 = 300,
        Y2 = 270,
        Stroke = Brushes.White,
        StrokeThickness = 1,
        StrokeDashArray = new DoubleCollection { 2, 2 }
    });

    BeamHelper._beamCanvas.Children.Add(new TextBlock
    {
        Text = ((double)meanLabel).ToString("F2") + "m",
        FontSize = 13,
        Foreground = Brushes.White
    });
    Canvas.SetTop(BeamHelper._beamCanvas.Children[^1], 270);
    Canvas.SetLeft(BeamHelper._beamCanvas.Children[^1], 300);

    BeamHelper._beamCanvas.Children.Add(new TextBlock
    {
        Text = ((double)maxLabel).ToString("F2") + "m",
        FontSize = 13,
        Foreground = Brushes.White
    });
    Canvas.SetTop(BeamHelper._beamCanvas.Children[^1], 270);
    Canvas.SetLeft(BeamHelper._beamCanvas.Children[^1], 600);

    BeamHelper._beamCanvas.Children.Add(new TextBlock
    {
        Text = ((double)minLabel).ToString("F2") + "m",
        FontSize = 13,
        Foreground = Brushes.Yellow
    });
    Canvas.SetTop(BeamHelper._beamCanvas.Children[^1], 270);
    Canvas.SetLeft(BeamHelper._beamCanvas.Children[^1], (double)minLabelLeft);

    BeamHelper._beamCanvas.Children.Add(new Line
    {
        X1 = (double)minLabelLeft,
        Y1 = 170,
        X2 = (double)minLabelLeft,
        Y2 = 270,
        Stroke = Brushes.Yellow,
        StrokeThickness = 1,
        StrokeDashArray = new DoubleCollection { 2, 2 }
    });
    BeamHelper._beamCanvas.Children.Add(new Line
    {
        X1 = 600,
        Y1 = 170,
        X2 = 600,
        Y2 = 270,
        Stroke = Brushes.White,
        StrokeThickness = 1,
        StrokeDashArray = new DoubleCollection { 2, 2 }
    });
    BeamHelper._beamCanvas.Children.Add(new Line
    {
        X1 = 0,
        Y1 = 270,
        X2 = 640,
        Y2 = 270,
        Stroke = Brushes.White,
        StrokeThickness = 1,
        StrokeDashArray = new DoubleCollection { 4, 4 }
    });
}
```



### 🧩 Explanation

* **TextBlock and Line**: Created dynamically with specified properties.
* **Canvas.SetTop/SetLeft**: Positions the elements within the canvas.
* **\[^1]**: Accesses the last added element in the `Children` collection.

### ⚠️ Note

This approach allows for dynamic creation and positioning of elements, making it easier to update the UI based on runtime data.

---

## 🧹 Part 4: Refactoring for Reusability and Clean Code

To improve code readability and reusability, we can refactor the element creation into helper methods.

### 🔧 Refactored Methods

```csharp
public async Task AddBeamCanvasStaticElements(double? lengthMin, double? lengthMax, double factor)
{
    if (BeamHelper._beamCanvas == null) return;

    double maxLabel = lengthMax.GetValueOrDefault() / 1000;
    double meanLabel = maxLabel / 2;
    double minLabel = lengthMin.GetValueOrDefault() / 1000;
    double minLabelLeft = lengthMin.GetValueOrDefault() * factor;

    AddSection("シングル", 0, 40, 120, 120, minLabel, meanLabel, maxLabel, minLabelLeft);
    AddSection("ダブル", 140, 170, 270, 270, minLabel, meanLabel, maxLabel, minLabelLeft);
}

private void AddSection(string label, double labelTop, double lineStartY, double lineEndY, double textTop,
                        double minLabel, double meanLabel, double maxLabel, double minLabelLeft)
{
    var canvas = BeamHelper._beamCanvas;

    AddText(label, 16, Brushes.White, 5, labelTop);

    AddDashedLine(0, lineStartY, 0, lineEndY, Brushes.White);
    AddDashedLine(300, lineStartY, 300, lineEndY, Brushes.White);
    AddDashedLine(600, lineStartY, 600, lineEndY, Brushes.White);
    AddDashedLine(minLabelLeft, lineStartY, minLabelLeft, lineEndY, Brushes.Yellow);

    AddDashedLine(0, lineEndY, 640, lineEndY, Brushes.White, new DoubleCollection { 4, 4 });

    AddText("0m", 13, Brushes.White, 0, textTop);
    AddText($"{meanLabel:F2}m", 13, Brushes.White, 300, textTop);
    AddText($"{maxLabel:F2}m", 13, Brushes.White, 600, textTop);
    AddText($"{minLabel:F2}m", 13, Brushes.Yellow, minLabelLeft, textTop);
}

private void AddText(string text, double fontSize, Brush color, double left, double top)
{
    var textBlock = new TextBlock
    {
        Text = text,
        FontSize = fontSize,
        Foreground = color
    };
    BeamHelper._beamCanvas.Children.Add(textBlock);
    Canvas.SetLeft(textBlock, left);
    Canvas.SetTop(textBlock, top);
}

private void AddDashedLine(double x1, double y1, double x2, double y2, Brush stroke,
                           DoubleCollection? dashArray = null)
{
    var line = new Line
    {
        X1 = x1,
        Y1 = y1,
        X2 = x2,
        Y2 = y2,
        Stroke = stroke,
        StrokeThickness = 1,
        StrokeDashArray = dashArray ?? new DoubleCollection { 2, 2 }
    };
    BeamHelper._beamCanvas.Children.Add(line);
}
```

### 🧩 Explanation

* **AddSection**: Handles the creation of a beam section with labels and lines.
* **AddText**: Creates and positions a `TextBlock`.
* **AddDashedLine**: Creates and positions a `Line` with optional dash pattern.

### ✅ Benefits

* **Reusability**: Helper methods can be reused for multiple sections.
* **Readability**: Cleaner and more organized code.

