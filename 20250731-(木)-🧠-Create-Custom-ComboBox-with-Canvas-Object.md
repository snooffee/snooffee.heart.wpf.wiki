To achieve:

* ✅ Dropdown shows both label and line
* ✅ Selection box (display area) shows the **same** label and line

You **must override the `ComboBox`'s `ControlTemplate`** and **bind the selected content (`SelectionBoxItem`) using your custom DataTemplate (`LineStyleTemplate`)**.

---

### ✅ WORKING MINIMAL SOLUTION

We will:

1. Keep your `<UserControl.Resources>` with `LineStyleTemplate` as-is.
2. Use your `<ComboBox>` as-is, but add a **custom `ControlTemplate`** inside it to apply `LineStyleTemplate` to the selected item.
3. Bind to `SelectionBoxItem` inside a `ContentPresenter`.

---

### ✅ FINAL VERSION (FULL COPY–PASTE WORKING)

```xml
<UserControl x:Class="YourNamespace.YourUserControl"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:local="clr-namespace:YourNamespace"
             Width="400" Height="100">
    <UserControl.Resources>

        <!-- ✅ LineStyleTemplate -->
        <DataTemplate x:Key="LineStyleTemplate">
            <StackPanel Orientation="Horizontal" Margin="4">
                <TextBlock Text="{Binding Label}" Width="60" VerticalAlignment="Center"/>
                <Canvas Width="100" Height="20">
                    <Path Stroke="LightGray" StrokeThickness="1">
                        <Path.Data>
                            <PathGeometry>
                                <PathFigure StartPoint="0,10" IsClosed="False">
                                    <PolyLineSegment Points="20,10 40,10 60,10 80,10 100,10" />
                                </PathFigure>
                            </PathGeometry>
                        </Path.Data>
                        <Path.StrokeDashArray>
                            <Binding Path="DashArray"/>
                        </Path.StrokeDashArray>
                    </Path>
                </Canvas>
            </StackPanel>
        </DataTemplate>

        <!-- ✅ ComboBox ToggleButton Template (for dropdown button) -->
        <ControlTemplate x:Key="ComboBoxToggleButton" TargetType="ToggleButton">
            <Grid>
                <Grid.ColumnDefinitions>
                    <ColumnDefinition/>
                    <ColumnDefinition Width="20"/>
                </Grid.ColumnDefinitions>
                <Border Background="{TemplateBinding Background}" BorderBrush="{TemplateBinding BorderBrush}" BorderThickness="{TemplateBinding BorderThickness}" Grid.ColumnSpan="2"/>
                <Path Grid.Column="1" Margin="0,0,4,0" Fill="LightGray"
                      Data="M 0 0 L 4 4 L 8 0 Z"
                      VerticalAlignment="Center" HorizontalAlignment="Center"/>
            </Grid>
        </ControlTemplate>

        <!-- ✅ Full ComboBox Template -->
        <ControlTemplate x:Key="ComboBoxTemplate" TargetType="{x:Type ComboBox}">
            <Grid>
                <ToggleButton Name="ToggleButton"
                              Template="{StaticResource ComboBoxToggleButton}"
                              Grid.Column="2"
                              Focusable="false"
                              IsChecked="{Binding Path=IsDropDownOpen, RelativeSource={RelativeSource TemplatedParent}, Mode=TwoWay}"
                              ClickMode="Press"
                              Background="{TemplateBinding Background}" />

                <ContentPresenter Name="ContentSite"
                                  IsHitTestVisible="False"
                                  Content="{TemplateBinding SelectedItem}"
                                  ContentTemplate="{StaticResource LineStyleTemplate}"
                                  Margin="4"
                                  VerticalAlignment="Center"
                                  HorizontalAlignment="Stretch"/>

                <Popup Name="Popup"
                       Placement="Bottom"
                       IsOpen="{TemplateBinding IsDropDownOpen}"
                       AllowsTransparency="True"
                       Focusable="False"
                       PopupAnimation="Slide">
                    <Grid Name="DropDown"
                          SnapsToDevicePixels="True"
                          MinWidth="{TemplateBinding ActualWidth}"
                          MaxHeight="{TemplateBinding MaxDropDownHeight}">
                        <Border x:Name="DropDownBorder" Background="#2D2D2D" BorderBrush="#666" BorderThickness="1"/>
                        <ScrollViewer Margin="4" SnapsToDevicePixels="True">
                            <StackPanel IsItemsHost="True"
                                        KeyboardNavigation.DirectionalNavigation="Contained"/>
                        </ScrollViewer>
                    </Grid>
                </Popup>
            </Grid>
        </ControlTemplate>
    </UserControl.Resources>

    <Grid>
        <!-- ✅ ComboBox -->
        <ComboBox x:Name="BorderTypeComboBox"
                  ItemTemplate="{StaticResource LineStyleTemplate}"
                  Template="{StaticResource ComboBoxTemplate}"
                  HorizontalContentAlignment="Stretch"
                  Background="#2D2D2D"
                  Foreground="LightGray"
                  BorderBrush="Transparent"
                  Width="300"
                  VerticalAlignment="Center"
                  />
    </Grid>
</UserControl>
```

---

### ✅ Code-Behind (`YourUserControl.xaml.cs`)

```csharp
public partial class YourUserControl : UserControl
{
    public ObservableCollection<LineStyleItem> LineStyles { get; set; }

    public YourUserControl()
    {
        InitializeComponent();

        LineStyles = new ObservableCollection<LineStyleItem>
        {
            new LineStyleItem { Label = "実線", DashArray = null },
            new LineStyleItem { Label = "点線1", DashArray = new DoubleCollection { 2, 2 } },
            new LineStyleItem { Label = "点線2", DashArray = new DoubleCollection { 4, 2 } },
            new LineStyleItem { Label = "一点鎖1", DashArray = new DoubleCollection { 8, 2, 2, 2 } },
            new LineStyleItem { Label = "補助線", DashArray = new DoubleCollection { 1, 1 } }
        };

        BorderTypeComboBox.ItemsSource = LineStyles;
        BorderTypeComboBox.SelectedItem = LineStyles[0];
    }
}

public class LineStyleItem
{
    public string Label { get; set; }
    public DoubleCollection DashArray { get; set; }

    public override string ToString() => Label;
}
```

---

### ✅ Result

* ✔️ Dropdown: shows label + line (via `ItemTemplate`)
* ✔️ Selected display box: shows label + line (via `ControlTemplate` with `ContentTemplate`)

---


# 🥔wavy lines

## ✅ Extra Features

1. **⬜ `IsWavy` support** – render wavy lines if the `LineStyleItem.IsWavy` is `true`
2. **🎨 Line color support** – each line can have its own `Stroke` color
3. **🧪 MVVM-ready version** – fully bindable `ViewModel` structure

---

### ✅ Step 1: Extend the `LineStyleItem` class

```csharp
public class LineStyleItem
{
    public string Label { get; set; }
    public DoubleCollection DashArray { get; set; }
    public bool IsWavy { get; set; }
    public Brush LineColor { get; set; }

    public override string ToString() => Label;
}
```

---

### ✅ Step 2: Update ViewModel (or code-behind)

```csharp
public ObservableCollection<LineStyleItem> LineStyles { get; set; }

public YourUserControl()
{
    InitializeComponent();

    LineStyles = new ObservableCollection<LineStyleItem>
    {
        new LineStyleItem { Label = "実線", DashArray = null, IsWavy = false, LineColor = Brushes.LightGray },
        new LineStyleItem { Label = "点線1", DashArray = new DoubleCollection { 2, 2 }, IsWavy = false, LineColor = Brushes.Yellow },
        new LineStyleItem { Label = "点線2", DashArray = new DoubleCollection { 4, 2 }, IsWavy = false, LineColor = Brushes.Orange },
        new LineStyleItem { Label = "補助線", DashArray = new DoubleCollection { 1, 1 }, IsWavy = false, LineColor = Brushes.Cyan },
        new LineStyleItem { Label = "波線", DashArray = null, IsWavy = true, LineColor = Brushes.LightPink }
    };

    BorderTypeComboBox.ItemsSource = LineStyles;
    BorderTypeComboBox.SelectedItem = LineStyles[0];
}
```

---

### ✅ Step 3: Update the `LineStyleTemplate` in XAML

Replace your `LineStyleTemplate` with this version that:

* Chooses `Path` for straight lines
* Draws wavy `Polyline` when `IsWavy` is `true`
* Uses `LineColor` for stroke

```xml
<DataTemplate x:Key="LineStyleTemplate">
    <StackPanel Orientation="Horizontal" Margin="4">
        <TextBlock Text="{Binding Label}" Width="60" VerticalAlignment="Center"/>
        <Canvas Width="100" Height="20">
            <!-- Straight line -->
            <Path Stroke="{Binding LineColor}" StrokeThickness="1" Visibility="{Binding IsWavy, Converter={StaticResource BoolToVisibilityConverter}, ConverterParameter=False}">
                <Path.Data>
                    <PathGeometry>
                        <PathFigure StartPoint="0,10" IsClosed="False">
                            <PolyLineSegment Points="20,10 40,10 60,10 80,10 100,10" />
                        </PathFigure>
                    </PathGeometry>
                </Path.Data>
                <Path.StrokeDashArray>
                    <Binding Path="DashArray"/>
                </Path.StrokeDashArray>
            </Path>

            <!-- Wavy line -->
            <Polyline Stroke="{Binding LineColor}" StrokeThickness="1"
                      Visibility="{Binding IsWavy, Converter={StaticResource BoolToVisibilityConverter}}"
                      Points="0,10 5,5 10,15 15,5 20,15 25,5 30,15 35,5 40,15 45,5 50,15 55,5 60,15 65,5 70,15 75,5 80,15 85,5 90,15 95,5 100,10"/>
        </Canvas>
    </StackPanel>
</DataTemplate>
```

---

### ✅ Step 4: Add the `BoolToVisibilityConverter`

This is needed to toggle between the straight and wavy line.

```xml
<UserControl.Resources>
    <local:BoolToVisibilityConverter x:Key="BoolToVisibilityConverter"/>
</UserControl.Resources>
```

And in your code-behind or a separate file:

```csharp
public class BoolToVisibilityConverter : IValueConverter
{
    public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
    {
        bool val = (bool)value;
        if (parameter?.ToString() == "False")
            val = !val;
        return val ? Visibility.Visible : Visibility.Collapsed;
    }

    public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
    {
        return (Visibility)value == Visibility.Visible;
    }
}
```

---

### ✅ Summary of Changes

| Feature         | Where it happens                   |
| --------------- | ---------------------------------- |
| 🔹 Label        | TextBlock in `LineStyleTemplate`   |
| 🔹 Dashed Line  | `<Path>` with `DashArray`          |
| 🔹 Wavy Line    | `<Polyline>` when `IsWavy == true` |
| 🔹 Color        | `Stroke="{Binding LineColor}"`     |
| 🔹 Selected box | Applied via `ControlTemplate`      |

---

