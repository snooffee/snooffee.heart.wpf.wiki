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
