To **reuse the template defined in one UserControl across other UserControls**, the cleanest and most maintainable way is to **extract your templates and converters into a centralized ResourceDictionary file** (e.g., `LineStyleTemplates.xaml`) and then **merge it into any UserControl or Window** where you want to reuse them.

---

### ✅ Step-by-Step Guide to Reuse Templates Across UserControls

---

### 🔧 Step 1: Create a ResourceDictionary file

1. In your WPF project, right-click on the folder (e.g., `Resources` or `Styles`), then:

   * 📌 `Add` → `New Item` → Select **Resource Dictionary (WPF)**.
   * Name it `LineStyleTemplates.xaml`.

---

### 📄 LineStyleTemplates.xaml (copy your templates here)

```xml
<ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
                    xmlns:helper="clr-namespace:YourNamespace.Helpers"> <!-- ✅ Replace with your actual namespace -->

    <helper:BoolToVisibilityConverter x:Key="BoolToVisibilityConverter"/>

    <!-- ✅ LineStyleTemplate -->
    <DataTemplate x:Key="LineStyleTemplate">
        <StackPanel Orientation="Horizontal" Margin="4">
            <TextBlock Text="{Binding Label}" Width="60" VerticalAlignment="Center"/>
            <Canvas Width="100" Height="20">
                <!-- Straight line -->
                <Path Stroke="{Binding LineColor}" StrokeThickness="1" 
                      Visibility="{Binding IsWavy, Converter={StaticResource BoolToVisibilityConverter}, ConverterParameter=False}">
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

    <!-- ✅ ComboBox Templates -->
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

</ResourceDictionary>
```

---

### 🔧 Step 2: Add it to App.xaml (optional but useful for global usage)

If you want the styles available globally across the application, add it to `App.xaml`:

```xml
<Application.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <ResourceDictionary Source="Resources/LineStyleTemplates.xaml"/>
        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
</Application.Resources>
```

---

### 🔁 Step 3: Or add it locally in your UserControl

If you prefer to load it only in specific UserControls:

```xml
<UserControl.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <ResourceDictionary Source="/YourAssemblyName;component/Resources/LineStyleTemplates.xaml"/>
        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
</UserControl.Resources>
```

✅ Replace `/YourAssemblyName;component/...` with the actual path and assembly name. If it’s in the same project, this format usually works:

```xml
<ResourceDictionary Source="Resources/LineStyleTemplates.xaml"/>
```

---

### 🧪 Step 4: Use it in any ComboBox

```xml
<ComboBox Width="200" 
          ItemsSource="{StaticResource ComboBoxTemplate}"
          Template="{StaticResource ComboBoxTemplate}"/>
```

---

### ✅ Summary

| Step | Action                                                           |
| ---- | ---------------------------------------------------------------- |
| 1️⃣  | Move templates to `LineStyleTemplates.xaml`                      |
| 2️⃣  | Add as merged dictionary in `App.xaml` or specific `UserControl` |
| 3️⃣  | Reference the templates by key (e.g., `ComboBoxTemplate`)        |
| 4️⃣  | Enjoy consistent, reusable styles and templates across your app  |

