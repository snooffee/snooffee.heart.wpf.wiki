## ✨ Objective

Build a user control that:

* Dynamically binds to different view models (e.g., `EnvViewModel<T>`)
* Uses dependency properties and reflection to set types at runtime
* Creates reusable button-based interfaces for multiple settings

---

## 📖 Step-by-Step Implementation

### 1. Define the `ISetting` Interface

```csharp
public interface ISetting
{
    void Initialize(
        string title,
        Dictionary<string, Func<System.Windows.Controls.UserControl>> allViews,
        Dictionary<string, string> viewLabels,
        Dictionary<string, string> viewSections,
        Type modelType);
}
```

---

### 2. Create the `ISettingView.xaml` UserControl

This file is assumed to include elements like `TitleLabel`, `BorderTypeComboBox`, `comboFontFamily`, and `comboFontWeight`, with proper XAML names.

---

### 3. Implement `ISettingView.xaml.cs`

```csharp
public partial class ISettingView : UserControl, ILoadFonts, ISetting
{
    public static readonly DependencyProperty ModelTypeProperty =
        DependencyProperty.Register(
            "ModelType",
            typeof(Type),
            typeof(ISettingView),
            new PropertyMetadata(null, OnModelTypeChanged));

    public Type ModelType
    {
        get => (Type)GetValue(ModelTypeProperty);
        set => SetValue(ModelTypeProperty, value);
    }

    private static void OnModelTypeChanged(DependencyObject d, DependencyPropertyChangedEventArgs e)
    {
        var control = (ISettingView)d;
        control.OnModelTypeChanged(e.NewValue as Type);
    }

    private Type modelType;
    private dynamic viewModel;

    private void OnModelTypeChanged(Type newType)
    {
        modelType = newType;
    }

    public ISettingView()
    {
        InitializeComponent();
    }

    public void Initialize(
        string title,
        Dictionary<string, Func<UserControl>> allViews,
        Dictionary<string, string> viewLabels,
        Dictionary<string, string> viewSections,
        Type modelType)
    {
        try
        {
            Mouse.OverrideCursor = Cursors.Wait;

            InitializeLineStyles();

            var viewModelType = typeof(EnvViewModel<>).MakeGenericType(modelType);
            viewModel = (dynamic)Activator.CreateInstance(viewModelType, title);

            TitleLabel.Content = title;

            BorderTypeComboBox.ItemsSource = LineStyleItem.GetDefaultLineStyles();
            BorderTypeComboBox.SelectedIndex = 0;

            LoadLocalFonts(comboFontFamily);
            CreateFontStyleComboBox(comboFontWeight);

            CreateButtons?.Invoke(allViews, viewLabels, viewSections);
            SubscribeToEvents();
        }
        catch (Exception ex)
        {
            MessageBox.Show($"Error during initialization: {ex.Message}", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
        }
        finally
        {
            Mouse.OverrideCursor = null;
        }
    }

    public event Func<Color, Task>? ColorSelected;

    public event Func<
        Dictionary<string, Func<UserControl>>,
        Dictionary<string, string>,
        Dictionary<string, string>,
        Task>? CreateButtons;

    private void InitializeLineStyles()
    {
        LineStyles = new ObservableCollection<LineStyleItem>(LineStyleItem.GetDefaultLineStyles());
    }

    // You may implement LoadLocalFonts, CreateFontStyleComboBox, and SubscribeToEvents as needed.
}
```

---

### 4. Model and ViewModel Setup

#### Example Model

```csharp
public class EnvInsatsuyousetteiModel : ISettingModel
{
    public string Section { get; set; } = "";
    public string Background { get; set; } = "#aarrggbb";
    public string Transparency { get; set; } = "100";
    public string FontTransparency { get; set; } = "100";
    public string FontFamily { get; set; } = "Arial";
    public string FontSize { get; set; } = "11";
    public string FontStyle { get; set; } = "太字"; // Bold
    public string Foreground { get; set; } = "#000000";
    public string BorderBrush { get; set; } = "#aarrggbb";
    public string BorderThickness { get; set; } = "2";
    public string BorderTransparency { get; set; } = "100";
    public string BorderType { get; set; } = "実線"; // Solid
}
```

#### ViewModel

```csharp
public class EnvViewModel<T> where T : ISettingModel, new()
{
    public string Title { get; set; }
    public ObservableCollection<T> Items { get; set; } = new();

    public EnvViewModel(string title)
    {
        Title = title;
        Items.Add(new T()); // Default model instance
    }
}
```

---

## 🚀 How to Use

### Example Usage:

```csharp
var settingView = new ISettingView();
settingView.Initialize(
    title: "PrintSettings",
    allViews: views,
    viewLabels: labels,
    viewSections: sections,
    modelType: typeof(EnvInsatsuyousetteiModel)
);
```

Make sure `views`, `labels`, and `sections` are populated accordingly.

---

## 🎓 Summary

| Feature                | Benefit                                        |
| ---------------------- | ---------------------------------------------- |
| ⚡ Dynamic Type Loading | Uses reflection to create ViewModel<T>         |
| ✨ Flexible Binding     | Works for any model implementing ISettingModel |
| 📚 Interface Driven    | Clean abstraction using ISetting               |
| ⚖ Reusability          | Write once, use anywhere in the app            |

---



## ❗️ Problem: `model` is **local** inside the method

In this block:

```csharp
T model = CreateDefaultModel<T>();
```

You are **declaring a new local variable** named `model` that **shadows** your field-level variable:

```csharp
ISettingModel model; // declared at class level
```

This means the **class-level** `model` (used in `SetFontSelection`) is **never assigned**, so it remains `null`. The local `model` variable inside the event handler is not visible to other methods.

---

## ✅ Fix: **Remove `T model = ...` and assign to the class-level `model`**

Replace:

```csharp
T model = CreateDefaultModel<T>();
```

With:

```csharp
model = CreateDefaultModel<T>();
```

And also replace this:

```csharp
model = data.First();
```

---

### ✅ Corrected Code Snippet:

```csharp
// class-level field
ISettingModel model;

private void RegisterButtonClickEvent<T>(Button button, string label, string section) where T : class, ISettingModel, new()
{
    button.Click += async (s, e) =>
    {
        isinit = true;

        var clickedButton = (Button)s;

        PropertySettingSection.Visibility = Visibility.Visible;

        if (selectedButton != null && selectedButton != clickedButton)
        {
            selectedButton.Background = defaultButtonBackground;
        }

        selectedButton = clickedButton;
        selectedButton.Background = selectedButtonBackground;

        PropertySettingTitle.Content = $"{label} の線種・色の選択";

        List<T> data = await viewModel.LoadDataFromDatabaseAsync<T>(
            (Expression<Func<T, bool>>)(x => x.Title == label && x.Section == section),
            TitleLabel.Content.ToString(),
            "Spec",
            "temp_cad.db"
        );

        // ⚠ Assign to class-level `model`, not local
        model = CreateDefaultModel<T>();
        if (data != null && data.Any())
        {
            model = data.First(); // assign to field
        }

        this.DataContext = model;

        await Task.Run(() =>
        {
            Application.Current.Dispatcher.Invoke(() =>
            {
                var fontStyle = PotatoHelper.TryGetFontStyle(model.FontStyle, FontStyles.Normal);
                var fontWeight = PotatoHelper.TryGetFontWeight(model.FontWeight, FontWeights.Bold);
                SetFontSelection(fontStyle, fontWeight);

                Draw2DSquare();
                Draw3DCube();
            });
        });

        isinit = false;
    };
}
```

---

## ✅ Summary

| Problem                               | Solution                                                 |
| ------------------------------------- | -------------------------------------------------------- |
| `model` is null in `SetFontSelection` | Remove `T model =` and use the class-level `model` field |
| Local variable shadows field          | Fix variable scope                                       |


---
---

1. Create the ISettingModel.cs
```csharp
namespace Fw.Models
{
    public interface ISettingModel
    {
        string Spec { get; set; }
        string Title { get; set; }
        string Section { get; set; }
        string Background { get; set; }
        string Transparency { get; set; }
        string FontTransparency { get; set; }
        string FontFamily { get; set; }
        string FontSize { get; set; }
        string FontStyle { get; set; }
        string FontWeight { get; set; }
        string Foreground { get; set; }
        string BorderBrush { get; set; }
        string BorderThickness { get; set; }
        string BorderTransparency { get; set; }
        string BorderType { get; set; }
    }
}

```

2. ISettingView.xaml
```xaml
<UserControl x:Class="Fw.StaticMenu.DynamicMenuItem.Views.ISettingView"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
             xmlns:helper="clr-namespace:Fw.Helpers"
             xmlns:ht="http://helix-toolkit.org/wpf"
             xmlns:local="clr-namespace:Fw.StaticMenu.DynamicMenuItem.Views"
             xmlns:localcustumpropaty="clr-namespace:Fw.StaticMenu.DynamicMenuItem.CustomAttachmentProperty"
             mc:Ignorable="d" 
             d:DesignHeight="450" d:DesignWidth="800">

    <UserControl.Resources>
        <helper:BorderTypeToDashArrayConverter x:Key="DashArrayConverter" />
    </UserControl.Resources>
    <Grid>
        <Grid.RowDefinitions>
            <RowDefinition Height="0.2*" />
            <RowDefinition Height="4*" />
        </Grid.RowDefinitions>
        <Label Grid.Row="0" Grid.ColumnSpan="2" x:Name="TitleLabel" 
        FontSize="18" 
        FontWeight="Bold" 
        HorizontalAlignment="Left" 
        Margin="3,0"/>
        <Grid Grid.Row="1" Margin="1">
            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="2.9*" />
                <ColumnDefinition Width="2.2*" />
            </Grid.ColumnDefinitions>

            <!-- Left Section -->
            <StackPanel Name="ButtonPanel" Grid.Column="0" VerticalAlignment="Top" Margin="20,5" xmlns:sys="clr-namespace:System;assembly=mscorlib"/>

            <!-- Right Section -->
            <StackPanel x:Name="PropertySettingSection" Grid.Column="1" VerticalAlignment="Top" Margin="0,-15" Visibility="Collapsed" >

                <Grid x:Name="Item_border" Height="240">
                    <Border BorderBrush="#4A4A4A" BorderThickness="1" Margin="5, 10, 5, 0"/>
                    <Label Name="PropertySettingTitle" Content="線種・色の選択" FontSize="12" FontWeight="Bold" Foreground="LightGray" Margin="100,-5,0,0" />
                    <Grid Margin="20,25,10,5">
                        <Grid.RowDefinitions>
                            <RowDefinition Height="80" />
                            <RowDefinition Height="30" />
                            <RowDefinition Height="*" />
                        </Grid.RowDefinitions>

                        <StackPanel Grid.Row="0">
                            <TextBlock Text="外形 (輪郭)" FontSize="12" FontWeight="Bold" Foreground="LightGray" />
                            <!-- Color Box, Percentage -->
                            <StackPanel Orientation="Horizontal" VerticalAlignment="Top" Margin="0,2,0,0">
                                <Border 
                                    x:Name="LineColorBorder"
                                    MouseLeftButtonDown="ColorTextBox_PreviewMouseDown"
                                    Background="#2D2D2D" BorderBrush="#444" BorderThickness="1" Width="160" Height="25">
                                    <Grid>
                                        <Rectangle x:Name="txtBorderColor" Width="15" Height="15" 
                                                   Fill="{Binding BorderBrush, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}" 
                                                   VerticalAlignment="Center" HorizontalAlignment="Left" Margin="5,0,0,0"/>
                                        <TextBlock x:Name="txtBorderColorName" 
                                                   Text="{Binding BorderBrush, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}" 
                                                   Background="#2D2D2D" 
                                                   Foreground="#FFFFFF"
                                                   TextAlignment="left" 
                                                   VerticalAlignment="Center" 
                                                   Margin="30,0,10,0" />
                                    </Grid>
                                </Border>
                                <Slider x:Name="BorderTransparencySlider" Width="100" Minimum="0" Maximum="1" TickFrequency="0.1" 
                                        IsSnapToTickEnabled="True"  Value="{Binding BorderTransparencySliderValue}"
                                        VerticalAlignment="Center" Margin="10,0,0,0" Visibility="Collapsed"/>
                                <TextBox x:Name="BorderTransparency"  
                                            Text="{Binding BorderTransparency, UpdateSourceTrigger=PropertyChanged}"
                                            Background="#2D2D2D" 
                                            Foreground="LightGray" 
                                            BorderBrush="Transparent" 
                                            TextAlignment="Right"  
                                            Width="30" 
                                            Height="25"
                                            Padding="5,0"
                                            VerticalContentAlignment="Center"/>
                                <TextBlock Text="%" Foreground="LightGray" VerticalAlignment="Center" TextAlignment="right" Margin="5,0"/>

                            </StackPanel>

                            <!-- Line Style, Width -->
                            <StackPanel Orientation="Horizontal" VerticalAlignment="Top" Margin="0,2,0,0">
                                <!-- Line Style ComboBox -->
                                <ComboBox x:Name="BorderTypeComboBox"
                                            SelectedValue="{Binding BorderType, Mode=TwoWay}" 
                                            SelectedValuePath="Label"
                                            ItemTemplate="{StaticResource LineStyleTemplate}"
                                            Template="{StaticResource ComboBoxTemplate}"
                                            Width="163"
                                            Height="30"/>
                                <TextBox x:Name="txtBorderThickness"  
                                        Text="{Binding BorderThickness, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}" 
                                        Background="#2D2D2D" 
                                        Foreground="LightGray" 
                                        BorderBrush="Transparent" 
                                        TextAlignment="Right"  
                                        Width="30" 
                                        Height="25"
                                        Padding="5,0" 
                                        VerticalContentAlignment="Center"/>
                                <TextBlock Text="pt" Foreground="LightGray" VerticalAlignment="Center" TextAlignment="right" Margin="5,0"/>
                            </StackPanel>
                        </StackPanel>

                        <StackPanel Grid.Row="1"  Orientation="Horizontal">
                            <TextBlock Text="塗りつぶし:" Foreground="LightGray" FontSize="12" VerticalAlignment="Center" Margin="0,0,10,0" />
                            <Border x:Name="ColorBorder"
                                    MouseLeftButtonDown="ColorTextBox_PreviewMouseDown"
                                    Background="#2D2D2D" BorderBrush="#444" BorderThickness="1" Width="100" Height="25">
                                <Grid>
                                    <Rectangle x:Name="txtBackgroundColor" Width="20" Height="20" Fill="{Binding Background, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged }" VerticalAlignment="Center" HorizontalAlignment="Left" Margin="5,0,0,0"/>
                                    <TextBlock x:Name="txtBackgroundColorName" Text="{Binding Background, Mode=TwoWay}" 
                                               Background="#2D2D2D" 
                                               Foreground="#FFFFFFFF" 
                                               TextAlignment="left" VerticalAlignment="Center" Margin="30,0,10,0"/>
                                </Grid>
                            </Border>

                            <!-- Transparency Slider -->
                            <Slider x:Name="TransparencySlider" Width="100" Minimum="0" Maximum="1" TickFrequency="0.1" 
                                    IsSnapToTickEnabled="True"  Value="{Binding TransparencySliderValue}"
                                    VerticalAlignment="Center" Margin="10,0,0,0" Visibility="Collapsed" />

                            <!-- Transparency Percentage TextBlock -->
                            <TextBox x:Name="TransparencyPercentage"  
                                    Text="{Binding Transparency, UpdateSourceTrigger=PropertyChanged}"
                                    Background="#2D2D2D" 
                                    Foreground="LightGray" 
                                    BorderBrush="Transparent" 
                                    TextAlignment="Right"  
                                    Width="30" 
                                    Height="25"
                                    Padding="5,0"
                                    VerticalContentAlignment="Center"/>
                            <TextBlock Text="%" Foreground="LightGray" VerticalAlignment="Center" TextAlignment="right" Margin="5,0"/>
                        </StackPanel>

                        <StackPanel Grid.Row="2"  Orientation="Vertical">
                            <StackPanel Orientation="Horizontal">

                                <!-- FontName Select ComboBox -->
                                <StackPanel Orientation="Vertical" Margin="0,2,0,0">
                                    <TextBlock Text="フォント" Foreground="LightGray" FontSize="12" Margin="0,0,0,2"/>
                                    <Border Background="#2D2D2D" BorderBrush="#444" BorderThickness="1" Width="150" Height="30">
                                        <Grid>
                                            <ComboBox x:Name="comboFontFamily" 
                                                      Width="150" 
                                                      Height="30" 
                                                      SelectedValuePath="FontFamily"
                                                      SelectedValue="{Binding SelectedFontFamily, Mode=TwoWay}"
                                                      >
                                            </ComboBox>
                                        </Grid>
                                    </Border>
                                </StackPanel>

                                <!-- FontDesine Select ComboBox-->
                                <StackPanel Orientation="Vertical"  Margin="10,2,0,0">
                                    <TextBlock Text="装飾" Foreground="LightGray" FontSize="12" Margin="0,0,0,2"/>
                                    <ComboBox x:Name="comboFontWeight" 
                                            Width="100" 
                                            Height="30" 
                                            >
                                    </ComboBox>
                                </StackPanel>

                            </StackPanel>
                            <StackPanel Orientation="Horizontal" Margin="0,2,0,0">

                                <!-- Font Size Select ComboBox -->
                                <StackPanel Orientation="Vertical"  Margin="0,3,0,0">
                                    <TextBlock Text="サイズ" Foreground="LightGray" FontSize="12" Margin="0,0,0,2"/>

                                    <TextBox x:Name="txtFontSize" Text="{Binding FontSize, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}" 
                                                 Background="#2D2D2D" 
                                                 Foreground="LightGray" 
                                                 TextAlignment="Center"  
                                                    Width="70" 
                                                    Height="25"
                                                 />
                                    <TextBlock Text="pt" Foreground="LightGray" VerticalAlignment="Center" TextAlignment="right" Margin="5,0"/>
                                </StackPanel>

                                <!-- Font Color Select -->
                                <StackPanel Orientation="Vertical"  Margin="5,3,0,0">
                                    <TextBlock Text="文字色" Foreground="LightGray" FontSize="12" Margin="0,0,0,2"/>
                                    <StackPanel Orientation="Horizontal">
                                        <Border x:Name="FontColorBorder"
                                                MouseLeftButtonDown="ColorTextBox_PreviewMouseDown"
                                                Background="#3232" BorderBrush="#444" BorderThickness="1" Width="100" Height="25">
                                            <Grid>
                                                <Rectangle x:Name="txtFontColor" Width="20" Height="20" 
                                                           Fill="{Binding Foreground, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged }"
                                                           VerticalAlignment="Center" HorizontalAlignment="Left" Margin="5,0,0,0"/>
                                                <TextBlock x:Name="txtFontColorName" 
                                                           Text="{Binding Foreground, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged }" 
                                                           Background="Transparent" 
                                                           Foreground="#FFFFFF" 
                                                           TextAlignment="left" 
                                                           VerticalAlignment="Center" Margin="30,0,10,0"/>
                                            </Grid>
                                        </Border>
                                        <Slider x:Name="FontTransparencySlider" Width="100" Height="25" Minimum="0" Maximum="1" TickFrequency="0.1" 
                                                IsSnapToTickEnabled="True"  Value="{Binding FontTransparencySliderValue}"
                                                VerticalAlignment="Center" Visibility="Collapsed" />
                                        <TextBox x:Name="FontTransparencyPercentage"  
                                                Text="{Binding FontTransparency, Mode=TwoWay}"
                                                Background="#2D2D2D" 
                                                Foreground="LightGray"
                                                BorderBrush="Transparent" 
                                                TextAlignment="Right"  
                                                Width="30" 
                                                Height="25"
                                                Padding="5,0"
                                                />
                                        <TextBlock Text="%" Foreground="LightGray" VerticalAlignment="Center" TextAlignment="right" Margin="5,0"/>

                                    </StackPanel>
                                </StackPanel>
                            </StackPanel>
                        </StackPanel>
                    </Grid>
                </Grid>

                <Grid x:Name="PrevCanvas2D_border" Height="200" Margin="0,2,0,2">
                    <Border BorderBrush="#4A4A4A" BorderThickness="1" Margin="5, 10, 5, 0"/>
                    <Label Name="Prev2dNameTextBlock" Content="2Dプレビュー" FontSize="12" FontWeight="Bold" Foreground="LightGray" Margin="120,-5,0,0" />
                    <Canvas x:Name="Canvas2DPreview" />
                </Grid>

                <Grid x:Name="PrevCanvas3D_border" Height="200" Margin="0,1,0,0">
                    <Border BorderBrush="#4A4A4A" BorderThickness="1" Margin="5, 10, 5, 0"/>
                    <Label Name="Prev3dNameTextBlock" Content="3Dプレビュー" FontSize="12" FontWeight="Bold" Foreground="LightGray" Margin="120,-5,0,0" />
                    <ht:HelixViewport3D x:Name="helixViewport">
                        <!-- Camera -->
                        <ht:HelixViewport3D.Camera>
                            <PerspectiveCamera Position="5,5,5" LookDirection="-5,-5,-5" UpDirection="0,1,0" />
                        </ht:HelixViewport3D.Camera>

                        <!-- Lights -->
                        <ht:SunLight />

                        <!-- 3D Cube -->
                        <ht:BoxVisual3D Width="2" Height="2" Length="2" Fill="LightBlue" />
                    </ht:HelixViewport3D>
                </Grid>

                <StackPanel Orientation="Horizontal" HorizontalAlignment="Right" Margin="0,5,0,5">
                    <Button  x:Name="Apply_Button" Content="{StaticResource str_tekiyou}" Tag="{StaticResource str_tekiyou}" HorizontalAlignment="Right" Width="100" Height="35" Margin="0,0,30,20" />
                    <Button  x:Name="Cancel_Button" Content="{StaticResource str_kyanseru}" Tag="{StaticResource str_kyanseru}" HorizontalAlignment="Right" Width="100" Height="35" Margin="0,0,30,20" />
                </StackPanel>
            </StackPanel>
        </Grid>

        <!-- Popup for the ColorPicker -->
        <Popup Name="ColorPickerPopup" StaysOpen="True" Placement="MousePoint" PlacementTarget="{Binding ElementName=txtBackgroundColorName}">
            <Border Background="#333333" Padding="1" CornerRadius="15">
                <Grid Name="ColorGrid" HorizontalAlignment="Center" VerticalAlignment="Center">
                    <!-- The ColorPicker control is placed here -->
                    <local:ColorPickerView x:Name="colorPickerView"  Width="220" BorderBrush="LightGray" />
                </Grid>
            </Border>
        </Popup>

    </Grid>
</UserControl>

```


3. ISettingView.xaml.cs
```csharp
using Fw.Data;
using Fw.Data.InterFaces;
using Fw.Helpers;
using Fw.Models;
using Fw.StaticMenu.DynamicMenuItem.Forms;
using Fw.StaticMenu.DynamicMenuItem.ViewModels;
using HelixToolkit.Wpf;
using System.Collections.ObjectModel;
using System.ComponentModel;
using System.Linq.Expressions;
using System.Runtime.CompilerServices;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Input;
using System.Windows.Media;
using System.Windows.Media.Media3D;
using Application = System.Windows.Application;
using Brush = System.Windows.Media.Brush;
using Brushes = System.Windows.Media.Brushes;
using Button = System.Windows.Controls.Button;
using Color = System.Windows.Media.Color;
using ComboBox = System.Windows.Controls.ComboBox;
using Cursors = System.Windows.Input.Cursors;
using FontFamily = System.Windows.Media.FontFamily;
using FontStyle = System.Windows.FontStyle;
using MessageBox = System.Windows.MessageBox;
using Rectangle = System.Windows.Shapes.Rectangle;
using Size = System.Windows.Size;
using TextBox = System.Windows.Controls.TextBox;

namespace Fw.StaticMenu.DynamicMenuItem.Views
{
    public interface ISetting
    {
        void Initialize(
            string title,
            Dictionary<string, Func<System.Windows.Controls.UserControl>> allViews,
            Dictionary<string, string> viewLabels,
            Dictionary<string, string> viewSections,
            Type modelType
        );
    }

    /// <summary>
    /// Interaction logic for ISettingView.xaml
    /// </summary>
    public partial class ISettingView : System.Windows.Controls.UserControl, ILoadFonts, ISetting
    {
        public static readonly DependencyProperty ModelTypeProperty =
            DependencyProperty.Register(
                "ModelType",
                typeof(Type),
                typeof(ISettingView),
                new PropertyMetadata(null, OnModelTypeChanged));
        public Type ModelType
        {
            get => (Type)GetValue(ModelTypeProperty);
            set => SetValue(ModelTypeProperty, value);
        }
        private static void OnModelTypeChanged(DependencyObject d, DependencyPropertyChangedEventArgs e)
        {
            var control = (ISettingView)d;
            control.OnModelTypeChanged(e.NewValue as Type);
        }
        private Type modelType;
        private void OnModelTypeChanged(Type newType)
        {
            modelType = newType;
        }
        public dynamic viewModel;


        private string textboxcolorjson = AppDbConfig.TextBoxColorJsonPathFile;

        private List<LineTypeModel> LineTypeList;

        private DrawingEnvPreview2d drawingViewBase2d;
        private DrawingEnvPreview3d drawingViewBase3d;
        private EnvHoujiyouViewPreviewWindow Preview2DWindow;
        private EnvHoujiyouViewPreviewWindow Preview3DWindow;


        private string clickedColorPicerControlName;
        private readonly EnvViewModel<EnvKutaiModel> viewModelKutai;
        private System.Windows.Forms.Panel scrollablePanel;

        private Button selectedButton = null;
        private Brush defaultButtonBackground = (Brush)new BrushConverter().ConvertFromString("#2F2F31");
        private Brush selectedButtonBackground = Brushes.SteelBlue;

        public ObservableCollection<LineStyleItem> LineStyles { get; set; }

        public FontStyle SelectedFontStyle { get; set; }
        public FontWeight SelectedFontWeight { get; set; }

        private bool isinit = true;

        public T CreateDefaultModel<T>() where T : class, ISettingModel, new()
        {
            return new T
            {
                Section = "",
                Background = "#aarrggbb",
                Transparency = "100",
                FontTransparency = "100",
                FontFamily = "Arial",
                FontSize = "11",
                FontStyle = "太字",
                Foreground = "#000000",
                BorderBrush = "#aarrggbb",
                BorderThickness = "2",
                BorderTransparency = "100",
                BorderType = "実線"
            };
        }


        private Canvas PrevCanvas;

        public string title;
        public Dictionary<string, Func<System.Windows.Controls.UserControl>> allViews;
        public Dictionary<string, string> viewLabels;
        public Dictionary<string, string> viewSections;

        public event PropertyChangedEventHandler PropertyChanged;
        protected void OnPropertyChanged([CallerMemberName] string name = "") =>
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(name));
        /// <summary>
        /// constructor
        /// </summary>
        /// <param name="title"></param>
        public ISettingView()
        {
            InitializeComponent();
        }


        public void Initialize(string title,
            Dictionary<string, Func<System.Windows.Controls.UserControl>> allViews,
            Dictionary<string, string> viewLabels,
            Dictionary<string, string> viewSections,
            Type modelType)
        {
            try
            {

                Mouse.OverrideCursor = Cursors.Wait;

                InitializeLineStyles();

                var viewModelType = typeof(EnvViewModel<>).MakeGenericType(modelType);
                viewModel = (dynamic)Activator.CreateInstance(viewModelType, title);


                TitleLabel.Content = title;


                LineStyles = new ObservableCollection<LineStyleItem>(LineStyleItem.GetDefaultLineStyles());
                BorderTypeComboBox.ItemsSource = LineStyles;
                BorderTypeComboBox.SelectedItem = LineStyles.FirstOrDefault();

                LoadLocalFonts(comboFontFamily);
                CreateFontStyleComboBox(comboFontWeight);

                CreateButtons.Invoke(allViews, viewLabels, viewSections);

                SubscribeToEvents();

            }
            catch (Exception ex)
            {
                MessageBox.Show($"初期化中にエラーが発生しました: {ex.Message}", "エラー", MessageBoxButton.OK, MessageBoxImage.Error);
            }
            finally
            {
                Mouse.OverrideCursor = null;
            }
        }
        public event Func<Color, Task>? ColorSelected;
        public event Func<
            Dictionary<string, Func<System.Windows.Controls.UserControl>>,
            Dictionary<string, string>,
            Dictionary<string, string>,
            Task>? CreateButtons;

        private void InitializeLineStyles()
        {
            LineStyles = new ObservableCollection<LineStyleItem>(LineStyleItem.GetDefaultLineStyles());
        }

        public void CreateSectionedButtons<T>(
        Dictionary<string, Func<System.Windows.Controls.UserControl>> allViews,
        Dictionary<string, string> viewLabels,
        Dictionary<string, string> viewSections) where T : class, ISettingModel, new()
        {
            var groupedViews = GroupViewsBySection(allViews, viewSections);

            foreach (var group in groupedViews)
            {
                ButtonPanel.Children.Add(CreateSectionHeader(group.Key));

                var sectionPanel = CreateSectionPanel();

                foreach (var view in group)
                {
                    string label = viewLabels.GetValueOrDefault(view.Key, view.Key);
                    var button = CreateButton(label, group.Key);

                    RegisterButtonClickEvent<T>(button, label, group.Key);

                    sectionPanel.Children.Add(button);
                }

                ButtonPanel.Children.Add(sectionPanel);
            }
        }
        private IEnumerable<IGrouping<string, KeyValuePair<string, Func<System.Windows.Controls.UserControl>>>> GroupViewsBySection(
        Dictionary<string, Func<System.Windows.Controls.UserControl>> allViews,
        Dictionary<string, string> viewSections)
        {
            var sectionOrder = new Dictionary<string, int>(StringComparer.OrdinalIgnoreCase)
            {
                ["躯体を1色で表示"] = 0,
                ["躯体種類ごとに色分け表示"] = 1,
                ["躯体の呼称で色分け表示"] = 2,
                ["部材"] = 3,
                ["スラブ工法"] = 4,
                ["その他"] = 99
            };

            return allViews
                .Where(kvp => kvp.Key.StartsWith("Env") &&
                              kvp.Key != "EnvInsatsuyousettei" &&
                              viewSections.ContainsKey(kvp.Key))
                .GroupBy(kvp => viewSections.GetValueOrDefault(kvp.Key, "その他"))
                .OrderBy(g => sectionOrder.GetValueOrDefault(g.Key, 100));
        }
        private WrapPanel CreateSectionPanel()
        {
            return new WrapPanel
            {
                Margin = new Thickness(0, 0, 0, 4)
            };
        }
        private Button CreateButton(string label, string section)
        {
            return new Button
            {
                Content = label,
                Tag = section,
                FontSize = 11,
                Width = 100,
                Margin = new Thickness(2),
                Padding = new Thickness(6),
                DataContext = model
            };
        }

        ISettingModel model;

        private void RegisterButtonClickEvent<T>(Button button, string label, string section) where T : class, ISettingModel, new()
        {
            button.Click += async (s, e) =>
            {
                isinit = true;

                

                var clickedButton = (Button)s;

                PropertySettingSection.Visibility = Visibility.Visible;

                if (selectedButton != null && selectedButton != clickedButton)
                {
                    selectedButton.Background = defaultButtonBackground;
                }

                selectedButton = clickedButton;
                selectedButton.Background = selectedButtonBackground;

                PropertySettingTitle.Content = $"{label} の線種・色の選択";

                List<T> data = await viewModel.LoadDataFromDatabaseAsync<T>(
                    (Expression<Func<T, bool>>)(
                        x => x.Title == label && x.Section == section),
                    TitleLabel.Content.ToString(),
                    "Spec",
                    "temp_cad.db"
                );


                // Use fallback if no data is returned
                model = CreateDefaultModel<T>();
                if (data != null && data.Any())
                {
                    model = data.First(); // Valid: both are T
                }
                else
                {
                    model = new T(); // fallback default model
                }
                this.DataContext = model;

                    await Task.Run(() =>
                    {
                        Application.Current.Dispatcher.Invoke(() =>
                        {
                            var Fontstyle = PotatoHelper.TryGetFontStyle(model.FontStyle, FontStyles.Normal);
                            var Fontweight = PotatoHelper.TryGetFontWeight(model.FontWeight, FontWeights.Bold);
                            SetFontSelection(Fontstyle, Fontweight);

                            Draw2DSquare();
                            Draw3DCube();
                        });
                    });

                isinit = false;
            };
        }
        public async Task BorderTypeComboBox_SelectItemChange<T>(object sender, SelectionChangedEventArgs e) where T : class, ISettingModel, new()
        {
            if (!isinit)
            {
                if (selectedButton != null)
                {
                    if (BorderTypeComboBox.SelectedItem is LineStyleItem selectedBorderType)
                    {
                        var updateFields = new Dictionary<string, object>
                        {
                            { "BorderType", selectedBorderType.Label }
                        };
                        _ = UpdateTempDB<T>(updateFields);
                        Draw2DSquare();
                        Draw3DCube();
                    }
                }
            }
        }
        public async Task comboFontFamily_SelectItemChange<T>(object sender, SelectionChangedEventArgs e) where T : class, ISettingModel, new()
        {
            if (!isinit)
            {
                if (comboFontFamily.SelectedItem is ComboBoxItem selectedItem)
                {
                    FontFamily fontFamily = selectedItem.FontFamily;

                    var updateFields = new Dictionary<string, object>
                    {
                        { "FontFamily", fontFamily.ToString() }
                    };
                    _ = UpdateTempDB<T>(updateFields);
                    model.FontFamily = fontFamily.ToString();
                    Draw2DSquare();
                    Draw3DCube();
                }
            }
        }
        public async Task comboFontWeight_SelectItemChange<T>(object sender, SelectionChangedEventArgs e) where T : class, ISettingModel, new()
        {
            if (!isinit)
            {
                if (comboFontWeight.SelectedItem is ComboBoxItem selectedItem)
                {
                    FontWeight fontWeight = selectedItem.FontWeight;
                    FontStyle fontStyle = selectedItem.FontStyle;

                    var updateFields = new Dictionary<string, object>
                    {
                        { "FontStyle", fontStyle.ToString() },
                        { "FontWeight", fontWeight.ToString() }
                    };
                    _ = UpdateTempDB<T>(updateFields);

                    SelectedFontStyle = selectedItem.FontStyle;
                    SelectedFontWeight = selectedItem.FontWeight;

                    model.FontStyle = selectedItem.FontStyle.ToString();
                    model.FontWeight = selectedItem.FontWeight.ToString();

                    Draw2DSquare();
                    Draw3DCube();
                }
            }
        }
        public async Task txtFontSize_TextChanged<T>(object sender, TextChangedEventArgs e) where T : class, ISettingModel, new()
        {
            if (!isinit)
            {
                var updateFields = new Dictionary<string, object>
                {
                    { "FontSize", txtFontSize.Text }
                };
                _ = UpdateTempDB<T>(updateFields);
                Draw2DSquare();
                Draw3DCube();
            }
        }
        // Handle ColorPickerView color selection 
        public void ColorPicker_ColorSelected<T>(Color selectedColor) where T : class, ISettingModel, new()
        {
            if (clickedColorPicerControlName == "LineColorBorder")
            {
                BorderTransparency.Text = "1";
                BorderTransparencySlider.Value = 1;
                txtBorderColor.Fill = new SolidColorBrush(selectedColor);
                txtBorderColorName.Text = selectedColor.ToString();
                var updateFields = new Dictionary<string, object>
                    {
                        { "BorderBrush", txtBorderColor.Fill.ToString() }
                    };
                _ = UpdateTempDB<T>(updateFields);
            }
            else if (clickedColorPicerControlName == "FontColorBorder")
            {
                FontTransparencyPercentage.Text = "1";
                FontTransparencySlider.Value = 1;
                txtFontColor.Fill = new SolidColorBrush(selectedColor);
                txtFontColorName.Text = selectedColor.ToString();
                var updateFields = new Dictionary<string, object>
                    {
                        { "Foreground", txtFontColor.Fill.ToString() }
                    };
                _ = UpdateTempDB<T>(updateFields);
            }
            else if (clickedColorPicerControlName == "ColorBorder")
            {
                TransparencyPercentage.Text = "1";
                TransparencySlider.Value = 1;
                txtBackgroundColor.Fill = new SolidColorBrush(selectedColor);
                txtBackgroundColorName.Text = selectedColor.ToString();
                var updateFields = new Dictionary<string, object>
                    {
                        { "Foreground", txtBackgroundColor.Fill.ToString() }
                    };
                _ = UpdateTempDB<T>(updateFields);
            }

            // Close the popup
            ColorPickerPopup.IsOpen = false;

            Draw2DSquare();
            Draw3DCube();
        }
        public async Task FontTransparencyPercentageTextChanged<T>(object sender, TextChangedEventArgs e) where T : class, ISettingModel, new()
        {
            if (!isinit)
            {
                double transparency;
                if (double.TryParse(FontTransparencyPercentage.Text, out double value))
                {
                    value = Math.Clamp(value, 0, 100);

                    // Invert percentage to get alpha
                    transparency = 1 - (value / 100.0);
                }
                else
                {
                    transparency = 1;
                }

                // Get the current background color of the TextBox (assumed to be set by the color picker)
                Color currentColor = ((SolidColorBrush)txtFontColor.Fill).Color;

                // Adjust the alpha (transparency) component of the current color
                byte alpha = (byte)(transparency * 255);

                // Create a new color with the adjusted alpha value
                Color newColor = Color.FromArgb(alpha, currentColor.R, currentColor.G, currentColor.B);

                // Update the TextBox background with the new color
                txtFontColor.Fill = new SolidColorBrush(newColor);

                // Optionally, update the color name in the TextBox (based on selected color)
                txtFontColorName.Text = newColor.ToString();
                model.Foreground = newColor.ToString();


                var updateFields = new Dictionary<string, object>
                {
                    { "FontTransparency", FontTransparencyPercentage.Text }
                };
                _ = UpdateTempDB<T>(updateFields);
                Draw2DSquare();
                Draw3DCube();
            }
        }
        public async Task TransparencyPercentage_TextChanged<T>(object sender, TextChangedEventArgs e) where T : class, ISettingModel, new()
        {
            if (!isinit)
            {
                double transparency;
                if (double.TryParse(TransparencyPercentage.Text, out double value))
                {
                    value = Math.Clamp(value, 0, 100);

                    // Invert percentage to get alpha
                    transparency = 1 - (value / 100.0);
                }
                else
                {
                    transparency = 1;
                }

                // Get the current background color of the TextBox (assumed to be set by the color picker)
                Color currentColor = ((SolidColorBrush)txtBackgroundColor.Fill).Color;

                // Adjust the alpha (transparency) component of the current color
                byte alpha = (byte)(transparency * 255);

                // Create a new color with the adjusted alpha value
                Color newColor = Color.FromArgb(alpha, currentColor.R, currentColor.G, currentColor.B);

                // Update the TextBox background with the new color
                txtBackgroundColor.Fill = new SolidColorBrush(newColor);

                // Optionally, update the color name in the TextBox (based on selected color)
                txtBackgroundColorName.Text = newColor.ToString();
                model.Background = newColor.ToString();


                var updateFields = new Dictionary<string, object>
            {
                { "Transparency", TransparencyPercentage.Text }
            };
                _ = UpdateTempDB<T>(updateFields);
                Draw2DSquare();
                Draw3DCube();
            }
        }
        public async Task BorderTransparencyPercentage_TextChanged<T>(object sender, TextChangedEventArgs e) where T : class, ISettingModel, new()
        {
            if (!isinit)
            {
                double transparency;
                if (double.TryParse(BorderTransparency.Text, out double value))
                {
                    value = Math.Clamp(value, 0, 100);

                    // Invert percentage to get alpha
                    transparency = 1 - (value / 100.0);
                }
                else
                {
                    transparency = 1;
                }
                // Get the current background color of the TextBox (assumed to be set by the color picker)
                Color currentColor = ((SolidColorBrush)txtBorderColor.Fill).Color;

                // Adjust the alpha (transparency) component of the current color
                byte alpha = (byte)(transparency * 255);

                // Create a new color with the adjusted alpha value
                Color newColor = Color.FromArgb(alpha, currentColor.R, currentColor.G, currentColor.B);

                // Update the TextBox background with the new color
                txtBorderColor.Fill = new SolidColorBrush(newColor);

                // Optionally, update the color name in the TextBox (based on selected color)
                txtBorderColorName.Text = newColor.ToString();
                model.BorderBrush = newColor.ToString();

                var updateFields = new Dictionary<string, object>
            {
                { "BorderTransparency", BorderTransparency.Text }
            };
                _ = UpdateTempDB<T>(updateFields);
                Draw2DSquare();
                Draw3DCube();
            }
        }
        // Handle the TextBox's TextChanged event to update the Preview Line thickness
        public async Task txtBorderThickness_TextChanged<T>(object sender, TextChangedEventArgs e) where T : class, ISettingModel, new()
        {
            if (!isinit)
            {
                var updateFields = new Dictionary<string, object>
                {
                    { "BorderThickness", txtBorderThickness.Text }
                };
                _ = UpdateTempDB<T>(updateFields);
                Draw2DSquare();
                Draw3DCube();
            }
        }
        private async Task UpdateTempDB<T>(Dictionary<string, object> updateFields) where T : class, ISettingModel, new()
        {
            updateFields["IsEdited"] = 1;
            updateFields["LastModified"] = DateTime.Now;
            var whereConditions = new Dictionary<string, object>
            {
                { "Section", model.Section },
                { "Title", model.Title }
            };
            await DbHelper.UpdateDatabaseWhereAsync<EnvInsatsuyousetteiModel>(updateFields, whereConditions);
        }
        private void SubscribeToEvents()
        {
            Apply_Button.Click += Apply_Button_Click;
            var colorPicker = new ColorPickerView();
            colorPicker.ColorSelected += (Color selectedColor) =>
            {
                if (ColorSelected != null)
                    ColorSelected.Invoke(selectedColor);
            };
            ColorPickerPopup.Child = colorPicker;  // Add the ColorPickerView to the Popup

            FontTransparencyPercentage.TextChanged += async (s, e) =>
            {
                if (FontTransparencyPercentageChanged != null)
                    await FontTransparencyPercentageChanged.Invoke(s, e);
            };
            txtFontSize.TextChanged += async (s, e) =>
            {
                if (txtFontSizeChanged != null)
                    await txtFontSizeChanged.Invoke(s, e);
            };
            txtBorderThickness.TextChanged += async (s, e) =>
            {
                if (txtBorderThicknessChanged != null)
                    await txtBorderThicknessChanged.Invoke(s, e);
            };
            comboFontWeight.SelectionChanged += async (s, e) =>
            {
                if (comboFontWeightChanged != null)
                    await comboFontWeightChanged.Invoke(s, e);
            };
            comboFontFamily.SelectionChanged += async (s, e) =>
            {
                if (comboFontFamilyChanged != null)
                    await comboFontFamilyChanged.Invoke(s, e);
            };
            BorderTypeComboBox.SelectionChanged += async (s, e) =>
            {
                if (borderTypeComboBoxChanged != null)
                    await borderTypeComboBoxChanged.Invoke(s, e);
            };
            TransparencyPercentage.TextChanged += async (s, e) =>
            {
                if (TransparencyPercentageChanged != null)
                    await TransparencyPercentageChanged.Invoke(s, e);
            };
            BorderTransparency.TextChanged += async (s, e) =>
            {
                if (BorderTransparencyPercentage != null)
                    await BorderTransparencyPercentage.Invoke(s, e);
            };

        }
        public event Func<object, TextChangedEventArgs, Task>? FontTransparencyPercentageChanged;
        public event Func<object, TextChangedEventArgs, Task>? txtFontSizeChanged;
        public event Func<object, SelectionChangedEventArgs, Task>? comboFontWeightChanged;
        public event Func<object, SelectionChangedEventArgs, Task>? comboFontFamilyChanged;
        public event Func<object, SelectionChangedEventArgs, Task>? borderTypeComboBoxChanged;
        public event Func<object, TextChangedEventArgs, Task>? txtBorderThicknessChanged;
        public event Func<object, TextChangedEventArgs, Task>? TransparencyPercentageChanged;
        public event Func<object, TextChangedEventArgs, Task>? BorderTransparencyPercentage;


        private TextBlock CreateSectionHeader(string title) => new()
        {
            Text = title,
            FontWeight = FontWeights.Bold,
            FontSize = 13,
            Foreground = Brushes.LightGray,
            Margin = new Thickness(0, 4, 0, 2)
        };
        private void LoadLocalFonts(ComboBox combobox)
        {
            var FontList = ((ILoadFonts)this).LoadFonts();
            foreach (var item in FontList)
            {
                var fontCollection = new ComboBoxItem
                {
                    Content = item.FontName,
                    FontFamily = item.FontFamily
                };
                combobox.Items.Add(fontCollection);
            }
        }
        private void CreateFontStyleComboBox(ComboBox FontStylecombobox)
        {
            ComboBoxItem fontStyleItem;

            fontStyleItem = new ComboBoxItem
            {
                Content = (string)System.Windows.Application.Current.Resources["str_FontNormal"],
                FontStyle = FontStyles.Normal,
                FontWeight = FontWeights.Normal,
                Tag = FontWeights.Normal
            };
            FontStylecombobox.Items.Add(fontStyleItem);

            fontStyleItem = new ComboBoxItem
            {
                Content = (string)System.Windows.Application.Current.Resources["str_FontBold"],
                FontStyle = FontStyles.Normal,
                FontWeight = FontWeights.Bold,
                Tag = FontWeights.Bold
            };
            FontStylecombobox.Items.Add(fontStyleItem);


            fontStyleItem = new ComboBoxItem
            {
                Content = (string)System.Windows.Application.Current.Resources["str_FontOblique"],
                FontStyle = FontStyles.Oblique,
                FontWeight = FontWeights.Normal,
                Tag = FontWeights.Normal
            };
            FontStylecombobox.Items.Add(fontStyleItem);


            fontStyleItem = new ComboBoxItem
            {
                Content = (string)System.Windows.Application.Current.Resources["str_FontObliqueBold"],
                FontStyle = FontStyles.Oblique,
                FontWeight = FontWeights.Bold,
                Tag = FontWeights.Bold
            };
            FontStylecombobox.Items.Add(fontStyleItem);
        }
        
        private void Apply_Button_Click(object sender, RoutedEventArgs e)
        {
            DbHelper.SyncExistingModelsOnly();

            if (Window.GetWindow(this) is Window parentWindow)
            {
                parentWindow.Close();
            }
        }
        
        
        private void SetFontSelection(FontStyle styleFromDb, FontWeight weightFromDb)
        {
            foreach (ComboBoxItem item in comboFontWeight.Items)
            {
                if (item.FontStyle == styleFromDb && item.FontWeight == weightFromDb)
                {
                    comboFontWeight.SelectedItem = item;

                    model.FontStyle = item.FontStyle.ToString();
                    model.FontWeight = item.FontWeight.ToString();

                    break;
                }
            }
        }
        // Open the Popup when the TextBox is clicked
        private void ColorTextBox_PreviewMouseDown(object sender, MouseButtonEventArgs e)
        {
            // Prevent default TextBox behavior to avoid focus or text editing
            e.Handled = true;
            Color targetColor = Colors.White;
            if (sender is TextBox colorTextBox)
            {
                if (colorTextBox.Name == "BorderColorTextBox" && colorTextBox.BorderBrush is SolidColorBrush brush)
                {
                    // Update LineTransparencyPercentage if LineColorTextBox was clicked
                    BorderTransparency.Text = "1";
                    BorderTransparencySlider.Value = 1;
                    // Get the color from the TextBox's background
                    targetColor = brush.Color;
                }
                else if (colorTextBox.Name == "txtBackgroundColorName" && colorTextBox.Background is SolidColorBrush colorbrush)
                {
                    // Update TransparencyPercentage if txtBackgroundColorName was clicked
                    TransparencyPercentage.Text = "1";
                    TransparencySlider.Value = 1;
                    // Get the color from the TextBox's background
                    targetColor = colorbrush.Color;
                }

                // Use the named instance to call the method
                colorPickerView.MarkMatchingColor(targetColor); // Access via x:Name
            }

            // Open the color picker popup and pass the clicked TextBox as a parameter
            ColorPickerPopup.IsOpen = true;
            ColorPickerPopup.Tag = sender;  // Store the clicked TextBox in the Tag

            if (sender is FrameworkElement element)
            {
                clickedColorPicerControlName = element.Name;
            }
        }
        private LineStyleItem GetSelectedLineStyle()
        {
            return LineStyles.FirstOrDefault(ls => ls.Label == model.BorderType);
        }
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
                Stroke = PotatoHelper.TryGetBrush(model.BorderBrush, Brushes.Blue),
                StrokeThickness = PotatoHelper.TryGetDouble(model.BorderThickness, 2),
                Fill = PotatoHelper.TryGetBrush(model.Background, Brushes.LightBlue),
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
                Foreground = PotatoHelper.TryGetBrush(model.Foreground, Brushes.Black),
                FontSize = PotatoHelper.TryGetDouble(model.FontSize, 14),
                FontWeight = PotatoHelper.TryGetFontWeight(model.FontWeight, FontWeights.Bold),
                FontStyle = PotatoHelper.TryGetFontStyle(model.FontStyle, FontStyles.Normal),
                FontFamily = PotatoHelper.TryGetFontFamily(model.FontFamily, new FontFamily("Segoe UI"))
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
        private void Draw3DCube()
        {
            // 1. Remove existing cubes and wireframes
            var visualsToRemove = helixViewport.Children
                .OfType<Visual3D>()
                .Where(child => child is BoxVisual3D || child is LinesVisual3D)
                .ToList();

            foreach (var visual in visualsToRemove)
            {
                helixViewport.Children.Remove(visual);
            }

            // 2. Create cube
            var width = PotatoHelper.TryGetDouble(null, 2);
            var height = PotatoHelper.TryGetDouble(null, 2);
            var length = PotatoHelper.TryGetDouble(null, 2);

            var selectedStyle = GetSelectedLineStyle();

            var cube = new BoxVisual3D
            {
                Width = width,
                Height = height,
                Length = length,
                Fill = PotatoHelper.TryGetBrush(model.Background, Brushes.LightBlue)
            };

            helixViewport.Children.Add(cube);

            // 3. Define 8 corner points of the cube
            var x = width / 2;
            var y = height / 2;
            var z = length / 2;

            var p = new[]
            {
                new Point3D(-x, -y, -z), // 0
                new Point3D(x, -y, -z),  // 1
                new Point3D(x, y, -z),   // 2
                new Point3D(-x, y, -z),  // 3
                new Point3D(-x, -y, z),  // 4
                new Point3D(x, -y, z),   // 5
                new Point3D(x, y, z),    // 6
                new Point3D(-x, y, z)    // 7
            };

            // 4. List of edges (pairs of point indices)
            var edges = new (int, int)[]
            {
            (0,1), (1,2), (2,3), (3,0),
            (4,5), (5,6), (6,7), (7,4),
            (0,4), (1,5), (2,6), (3,7)
            };

            // 5. Create LinesVisual3D for borders
            var lines = new LinesVisual3D
            {
                Thickness = PotatoHelper.TryGetDouble(model.BorderThickness, 2),
                Color = PotatoHelper.BrushToColor(PotatoHelper.TryGetBrush(model.BorderBrush, Brushes.Blue), Colors.Blue)
            };

            // 6. Simulate dashed lines if dash array is available
            if (selectedStyle?.DashArray != null && selectedStyle.DashArray.Count > 0)
            {
                foreach (var (startIndex, endIndex) in edges)
                {
                    BeamHelper.DrawDashedLine(lines, p[startIndex], p[endIndex], selectedStyle.DashArray);
                }
            }
            else
            {
                // Regular solid lines
                foreach (var (startIndex, endIndex) in edges)
                {
                    lines.Points.Add(p[startIndex]);
                    lines.Points.Add(p[endIndex]);
                }
            }

            // 7. Add lines to viewport
            helixViewport.Children.Add(lines);
        }
    }
}
```

4. Usage
- xaml
```xaml
<UserControl x:Class="Fw.StaticMenu.DynamicMenuItem.Views.EnvInsatsuyousetteiView"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
             xmlns:helper="clr-namespace:Fw.Helpers"
             xmlns:ht="http://helix-toolkit.org/wpf"
             xmlns:local="clr-namespace:Fw.StaticMenu.DynamicMenuItem.Views"
             xmlns:localcustumpropaty="clr-namespace:Fw.StaticMenu.DynamicMenuItem.CustomAttachmentProperty"
             mc:Ignorable="d" 
             d:DesignHeight="450" d:DesignWidth="800">

    <Grid x:Name="MainGrid" >
        <local:ISettingView x:Name="SettingControl" />
    </Grid>

</UserControl>
```

- code behind
```csharp
using Fw.Data.InterFaces;
using Fw.Models;

namespace Fw.StaticMenu.DynamicMenuItem.Views
{
    public partial class EnvInsatsuyousetteiView : System.Windows.Controls.UserControl,ILoadFonts
    {
        public EnvInsatsuyousetteiView(string title,
            Dictionary<string, Func<System.Windows.Controls.UserControl>> allViews,
            Dictionary<string, string> viewLabels,
            Dictionary<string, string> viewSections)
        {
            InitializeComponent();

            SettingControl.ColorSelected += async (color) => SettingControl.ColorPicker_ColorSelected<EnvInsatsuyousetteiModel>(color);
            SettingControl.CreateButtons += async (allViews, viewLabels, viewSections) => SettingControl.CreateSectionedButtons<EnvInsatsuyousetteiModel>(allViews, viewLabels, viewSections);
            SettingControl.FontTransparencyPercentageChanged += async(s, e) => await SettingControl.FontTransparencyPercentageTextChanged<EnvInsatsuyousetteiModel>(s, e);
            SettingControl.txtFontSizeChanged += async(s, e) => await SettingControl.txtFontSize_TextChanged<EnvInsatsuyousetteiModel>(s, e);
            SettingControl.txtBorderThicknessChanged += async(s, e) => await SettingControl.txtBorderThickness_TextChanged<EnvInsatsuyousetteiModel>(s, e);
            SettingControl.comboFontWeightChanged += async(s, e) => await SettingControl.comboFontWeight_SelectItemChange<EnvInsatsuyousetteiModel>(s, e);
            SettingControl.comboFontFamilyChanged += async(s, e) => await SettingControl.comboFontFamily_SelectItemChange<EnvInsatsuyousetteiModel>(s, e);
            SettingControl.borderTypeComboBoxChanged += async(s, e) => await SettingControl.BorderTypeComboBox_SelectItemChange<EnvInsatsuyousetteiModel>(s, e);
            SettingControl.TransparencyPercentageChanged += async(s, e) => await SettingControl.TransparencyPercentage_TextChanged<EnvInsatsuyousetteiModel>(s, e);
            SettingControl.BorderTransparencyPercentage += async(s, e) => await SettingControl.BorderTransparencyPercentage_TextChanged<EnvInsatsuyousetteiModel>(s, e);

        ((ISettingView)SettingControl).Initialize(
                title,
                allViews,
                viewLabels,
                viewSections,
                typeof(EnvInsatsuyousetteiModel)
            );

        }
    }
}

```