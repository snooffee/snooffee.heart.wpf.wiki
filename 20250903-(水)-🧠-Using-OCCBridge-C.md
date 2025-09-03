## **Step 1: Setup your WPF Project**

1. Open your WPF project in Visual Studio (e.g., `Potato` project).

2. Add a **reference to the OCCBridge DLL** you built earlier:

   * Right-click `References` → `Add Reference…` → `Browse`.
   * Navigate to your compiled `OCCBridge.dll` (e.g., `$(SolutionDir)OCCBridge\x64\Debug\OCCBridge.dll`).
   * Select it and click **OK**.

3. Verify the DLL appears in your **References**.

---

## **Step 2: Add `using` Statements**

At the top of your WPF `.cs` file where you want to use `Potato`:

```csharp
using OCCBridge;        // Namespace of your C++/CLI DLL
using static OCCBridge.Potato;  // Import all static members
```

> Explanation:
>
> * `using OCCBridge;` lets you access types like `ViewerHandle`.
> * `using static OCCBridge.Potato;` lets you call `ResizeViewer`, `DrawBox`, etc., directly **without prefixing `Potato.`**

---

## **Step 3: Initialize the Viewer**

1. Create a **ViewerHandle** from a WPF control (e.g., a `Grid` or `WindowsFormsHost` hosting your OpenGL area):

```csharp
// Suppose you have a panel named "viewerPanel" in XAML
ViewerHandle viewer = CreateViewer(
    viewerPanel.Handle,   // IntPtr to your window handle
    (int)viewerPanel.ActualWidth,
    (int)viewerPanel.ActualHeight
);
```

> Note: `viewerPanel.Handle` is needed for interop. In WPF, you may need to host it in a `WindowsFormsHost` to get a HWND handle.

---

## **Step 4: Draw a Box**

Since we imported static members, you can now directly call:

```csharp
DrawBox(
    viewer.ContextPtr,
    10, 20, 30,   // Dimensions dx, dy, dz
    255, 0, 0,    // RGB face color
    0.5,          // Transparency (0-1)
    2,            // Edge width
    0, 0, 0       // Edge color RGB
);
```

> No need to write `Potato.DrawBox(...)`.

---

## **Step 5: Update Viewer / Resize**

```csharp
// Resize viewer if panel size changes
ResizeViewer(viewer.ContextPtr, (int)viewerPanel.ActualWidth, (int)viewerPanel.ActualHeight);

// Fit all objects to view
FitAll(viewer.ViewPtr);

// Change background color
SetBackgroundColor(viewer.ViewPtr, 0, 0, 0); // Black
```

---

## **Step 6: Rotate / Zoom / Pan**

```csharp
// Rotate
StartRotation(viewer.ViewPtr, 0, 0);
Rotate(viewer.ViewPtr, 10, 20);

// Pan
Pan(viewer.ViewPtr, 5, 5);

// Zoom
Zoom(viewer.ViewPtr, 1.2);
ZoomAt(viewer.ViewPtr, 100, 100, 1.5);
```

---

## **Step 7: Toggle Display Modes**

```csharp
SetWireframe(viewer.ContextPtr);  // Wireframe
SetShaded(viewer.ContextPtr);     // Shaded
```

---

## **Step 8: Show / Hide Axis Triad**

```csharp
ShowAxisTriad(viewer.ContextPtr);
HideAxisTriad(viewer.ContextPtr, viewer.ViewPtr);
```

---

## **Step 9: Clear Shapes**

```csharp
ClearAllShapes(viewer.ContextPtr);
```

---

## **Step 10: Optional – Wrap `ViewerHandle` with Extension Methods**

If you want **even cleaner syntax**, create a C# file:

```csharp
namespace OCCBridge
{
    public static class ViewerHandleExtensions
    {
        public static void DrawBox(this ViewerHandle viewer, double dx, double dy, double dz,
            int r, int g, int b, double transparency, double edgeWidth, int er, int eg, int eb)
        {
            Potato.DrawBox(viewer.ContextPtr, dx, dy, dz, r, g, b, transparency, edgeWidth, er, eg, eb);
        }

        public static void Resize(this ViewerHandle viewer, int width, int height)
        {
            Potato.ResizeViewer(viewer.ContextPtr, width, height);
        }
    }
}
```

Then usage becomes **very clean**:

```csharp
viewer.Resize((int)viewerPanel.ActualWidth, (int)viewerPanel.ActualHeight);
viewer.DrawBox(10, 20, 30, 255, 0, 0, 0.5, 2, 0, 0, 0);
```

---

### ✅ **Key Points**

1. `using static OCCBridge.Potato` → allows direct calls to all static methods.
2. All methods in `Potato` are **static**, so they belong to the class, not an instance.
3. `ViewerHandle` holds your `V3d_View` and `AIS_InteractiveContext` pointers from OCCT.
4. Extension methods are optional but make your code more **OOP-friendly**.
5. Make sure your `OCCBridge.dll` is referenced correctly in WPF, otherwise GitHub Actions / CI will fail.

---

## Example code of usage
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
            <ScrollViewer VerticalScrollBarVisibility="Auto" Grid.Column="0" 
              HorizontalScrollBarVisibility="Disabled">
                <StackPanel Name="ButtonPanel" VerticalAlignment="Top" Margin="20,5" xmlns:sys="clr-namespace:System;assembly=mscorlib"/>
            </ScrollViewer>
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
                                            Width="40" 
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
                                        Width="35" 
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
                                    Width="40" 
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
                                                Width="40" 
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
                    <Grid.ColumnDefinitions>
                        <ColumnDefinition Width="0"/>
                        <!-- Control panel -->
                        <ColumnDefinition Width="*"/>
                        <!-- OCC viewer -->
                    </Grid.ColumnDefinitions>

                    <!-- Border around entire Grid -->
                    <Border Grid.ColumnSpan="2" BorderBrush="#4A4A4A" BorderThickness="1" Margin="5, 10, 5, 0"/>

                    <!-- Label at top-left -->
                    <Label Grid.Column="1" Name="Prev3dNameTextBlock" Content="3Dプレビュー"
                           FontSize="12" FontWeight="Bold" Foreground="LightGray"
                           VerticalAlignment="Top" HorizontalAlignment="Left" Margin="120,-5,0,0"/>
                    <!-- Control Panel -->
                    <StackPanel Grid.Column="0" Orientation="Vertical" Background="#DDDDDD" Margin="5,20,5,5" >
                        <TextBox x:Name="TxtWidth" Text="30"/>
                        <TextBox x:Name="TxtHeight" Text="30"/>
                        <TextBox x:Name="TxtDepth" Text="30"/>
                        <TextBox x:Name="TxtBoxColor" Text="#FF0000"/>
                        <TextBox x:Name="TxtTransparency" Text="0"/>
                        <TextBox x:Name="TxtEdgeThickness" Text="1"/>
                        <TextBox x:Name="TxtEdgeColor" Text="#AAA999"/>
                        <!-- Wireframe & Shaded Buttons -->
                        <StackPanel Orientation="Horizontal" Background="Transparent" HorizontalAlignment="Center" VerticalAlignment="Top" Margin="5,5,5,5">
                            <Button x:Name="BtnWireframe" Content="Wireframe" Width="90" Margin="5"/>
                            <Button x:Name="BtnShaded" Content="Shaded" Width="90" Margin="5"/>
                        </StackPanel>
                        <StackPanel Orientation="Horizontal" Background="Transparent" HorizontalAlignment="Center" VerticalAlignment="Top" Margin="5,5,5,5">
                            <Button x:Name="AutoRotate" Content="Rotate"  Width="90" Margin="5"/>
                            <Button x:Name="StopRotate" Content="Stop" Click="StopAutoRotate" Width="90" Margin="5"/>
                        </StackPanel>
                    </StackPanel>
                    <WindowsFormsHost Grid.Column="1" x:Name="OcHost" Margin="8,20,8,5"/>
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
```csharp
using Fw.Data;
using Fw.Data.InterFaces;
using Fw.Helpers;
using Fw.Models;
using Fw.StaticMenu.DynamicMenuItem.Forms;
using Fw.StaticMenu.DynamicMenuItem.ViewModels;
using static OCCBridge.Potato;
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
using OCCBridge;

namespace Fw.StaticMenu.DynamicMenuItem.Views
{
    public interface ISetting
    {
        void Initialize(string title,Type modelType);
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

        private MessageBoxHelper _messageBoxHelper;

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
                Background = "#FFADD8E6",
                Transparency = "100",
                FontTransparency = "100",
                FontFamily = "Arial",
                FontWeight = "Normal",
                FontSize = "11",
                FontStyle = "太字",
                Foreground = "#000000",
                BorderBrush = "#FFFFFFFF",
                BorderThickness = "2",
                BorderTransparency = "100",
                BorderType = "実線"
            };
        }


        private Canvas PrevCanvas;

        public string title;
        public Dictionary<string, string> allViews;
        public Dictionary<string, string> viewLabels;
        public Dictionary<string, string> viewSections;

        public event PropertyChangedEventHandler PropertyChanged;
        protected void OnPropertyChanged([CallerMemberName] string name = "") =>
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(name));

        private Dictionary<string, (string ResourceKey, string Section)> _contentCreators;

        public ISettingView()
        {
            InitializeComponent();
        }

        private Dictionary<string, string> ExtractViewFactories(
            Dictionary<string, (string ResourceKey, string Section)> source)
        {
            return source.ToDictionary(x => x.Key, x => x.Value.ResourceKey);
        }

        private Dictionary<string, string> ExtractLabels(
            Dictionary<string, (string ResourceKey, string Section)> source)
        {
            return source.ToDictionary(x => x.Key, x => x.Value.ResourceKey);
        }

        private Dictionary<string, string> ExtractSections(
            Dictionary<string, (string ResourceKey, string Section)> source)
        {
            return source.ToDictionary(x => x.Key, x => x.Value.Section);
        }

        public async void Initialize(string title, Type modelType)
        {
            try
            {
                Mouse.OverrideCursor = Cursors.Wait;

                InitializeLineStyles();
                InitializeViewModel(title, modelType);
                InitializeUIElements(title);
                InitializeContentCreators();
                await LoadTableDataAsync();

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

        private void InitializeLineStyles()
        {
            LineStyles = new ObservableCollection<LineStyleItem>(LineStyleItem.GetDefaultLineStyles());
            BorderTypeComboBox.ItemsSource = LineStyles;
            BorderTypeComboBox.SelectedItem = LineStyles.FirstOrDefault();
        }

        private void InitializeViewModel(string title, Type modelType)
        {
            var viewModelType = typeof(EnvViewModel<>).MakeGenericType(modelType);
            viewModel = (dynamic)Activator.CreateInstance(viewModelType, title);
            TitleLabel.Content = title;
        }

        private void InitializeUIElements(string title)
        {
            LoadLocalFonts(comboFontFamily);
            CreateFontStyleComboBox(comboFontWeight);
        }

        private void InitializeContentCreators()
        {
            _contentCreators = new Dictionary<string, (string ResourceKey, string Section)>();

            void Add(string key, string resourceKey, string sectionKey) =>
                _contentCreators[key] = (PotatoHelper.GetResource(resourceKey), PotatoHelper.GetResource(sectionKey));

            AppDbConfig.RegisterSettingView(_contentCreators, PotatoHelper.GetResource, Add);
        }

        private async Task LoadTableDataAsync()
        {
            string[] titles =
            {
                PotatoHelper.GetResource("str_kiso"),
                PotatoHelper.GetResource("str_hashira"),
                PotatoHelper.GetResource("str_hari"),
                PotatoHelper.GetResource("str_kabe"),
                PotatoHelper.GetResource("str_surabu"),
                PotatoHelper.GetResource("str_kaidan"),
                PotatoHelper.GetResource("str_katawakujogaibutsu")
            };

            var viewModelData = new EnvViewModel<EnvKutaiModel>(string.Empty);
            var tasks = titles.SelectMany(title => new[] {
                viewModelData.LoadTableDataAsync(item => item.Spec2 == title && item.Deleteable != -1),
                viewModelData.LoadTableDataAsync(item => item.Spec2 == title + "2" && item.Deleteable != -1)
            }).ToArray();

            var results = await Task.WhenAll(tasks);
            var allItems = results.Where(r => r != null).SelectMany(r => r);

            int a = 1;
            foreach (var item in allItems)
            {
                _contentCreators.Add(
                    "POTATOX" + a,
                    (item.Title, "躯体の呼称で色分け表示")
                );
                a++;
            }

            allViews = ExtractViewFactories(_contentCreators);
            viewLabels = ExtractLabels(_contentCreators);
            viewSections = ExtractSections(_contentCreators);
        }

        public event Func<Color, Task>? ColorSelected;
        public event Func<
            Dictionary<string, string>,
            Dictionary<string, string>,
            Dictionary<string, string>,
            Task>? CreateButtons;

        

        public void CreateSectionedButtons<T>(
        Dictionary<string, string> allViews,
        Dictionary<string, string> viewLabels,
        Dictionary<string, string> viewSections) where T : class, ISettingModel, new()
        {
            var groupedViews = GroupViewsBySection(allViews, viewSections);

            foreach (var group in groupedViews)
            {
                if (group.Key == "") continue;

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
        private IEnumerable<IGrouping<string, KeyValuePair<string, string>>> GroupViewsBySection(
        Dictionary<string, string> allViews,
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
                .Where(kvp => kvp.Key.StartsWith("POTATO") &&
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
                    T newmodel;
                    newmodel = CreateDefaultModel<T>();
                    newmodel.Title = label;
                    newmodel.Section = section;
                    newmodel.Spec = TitleLabel.Content.ToString();
                    await viewModel.AddtoTempDatabase(new List<T> { newmodel });

                    // Reload
                    var newDataObj = await viewModel.LoadDataFromDatabaseAsync<T>(
                        (Expression<Func<T, bool>>)(
                            x => x.Title == newmodel.Title && x.Section == newmodel.Section),
                        TitleLabel.Content.ToString(),
                        "Spec",
                        "temp_cad.db"
                    );

                    var newData = newDataObj as List<T> ?? new List<T>();
                    if (newData.Any())
                        model = newData.First();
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
                BorderTransparency.Text = "100";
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
                FontTransparencyPercentage.Text = "100";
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
                TransparencyPercentage.Text = "100";
                TransparencySlider.Value = 1;
                txtBackgroundColor.Fill = new SolidColorBrush(selectedColor);
                txtBackgroundColorName.Text = selectedColor.ToString();
                var updateFields = new Dictionary<string, object>
                    {
                        { "Background", txtBackgroundColor.Fill.ToString() }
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
                    value = Math.Clamp(value, 1, 100);

                    // Invert percentage to get alpha
                    transparency = value / 100.0;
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
                    value = Math.Clamp(value, 1, 100);

                    // Invert percentage to get alpha
                    transparency = value / 100.0;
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
                    value = Math.Clamp(value, 1, 100);

                    // Invert percentage to get alpha
                    transparency = value / 100.0;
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
            await DbHelper.UpdateDatabaseWhereAsync<T>(updateFields, whereConditions);
        }
        private void SubscribeToEvents()
        {
            _messageBoxHelper = new MessageBoxHelper();
            Apply_Button.Click += Apply_Button_Click;
            Cancel_Button.Click += Cancel_Button_Click;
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
        private void Cancel_Button_Click(object sender, RoutedEventArgs e)
        {
            MessageBoxResult result = _messageBoxHelper.ShowOnCancelClicked();

            // If the user clicks 'Yes', refresh the DataGrid to restore the original data.
            if (result == MessageBoxResult.Yes)
            {
                viewModel.DeleteTempFolder();
                if (Window.GetWindow(this) is Window parentWindow) parentWindow.Close();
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


        private ViewerHandle viewer;
        private System.Windows.Forms.Timer autoRotateTimer; // class-level
        private bool autoRotate = false;
        private void Draw3DCube()
        {
            var panel = CreateWinFormsPanel();
            OcHost.Child = panel;

            // Initialize viewer
            viewer = CreateViewer((IntPtr)panel.Handle, panel.Width, panel.Height);
            SetBackgroundColor(viewer.ViewPtr, 0, 0, 0);

            // Draw initial box
            UpdateBoxFromUI();
            FitAll(viewer.ViewPtr);

            SetupMouseInteractions(panel);
            StartRedrawTimer();
            SetupResizeHandler(panel);
        }
        private System.Windows.Forms.Panel CreateWinFormsPanel()
        {
            return new System.Windows.Forms.Panel
            {
                Dock = System.Windows.Forms.DockStyle.Fill,
                BackColor = System.Drawing.Color.Black
            };
        }
        private void StartRedrawTimer()
        {
            var timer = new System.Windows.Forms.Timer { Interval = 30 };
            timer.Tick += (s, e) =>
            {
                if (viewer != null)
                    UpdateView(viewer.ContextPtr);
            };
            timer.Start();
        }

        private void SetupMouseInteractions(System.Windows.Forms.Panel panel)
        {
            bool rotating = false;
            System.Drawing.Point lastPos = System.Drawing.Point.Empty;

            panel.MouseDown += (s, e) =>
            {
                if (viewer == null) return;

                if (e.Button == MouseButtons.Left)
                {
                    rotating = true;
                    lastPos = e.Location;
                    StartRotation(viewer.ViewPtr, e.X, e.Y);
                }
                else if (e.Button == MouseButtons.Middle)
                {
                    lastPos = e.Location;
                }
            };

            panel.MouseMove += (s, e) =>
            {
                if (viewer == null) return;

                if (rotating && e.Button == MouseButtons.Left)
                {
                    Rotate(viewer.ViewPtr, e.X, e.Y);
                }
                else if (e.Button == MouseButtons.Middle)
                {
                    int dx = e.X - lastPos.X;
                    int dy = e.Y - lastPos.Y;
                    if (dx != 0 || dy != 0)
                    {
                        Pan(viewer.ViewPtr, dx, -dy);
                        lastPos = e.Location;
                    }
                }
            };

            panel.MouseUp += (s, e) => { rotating = false; };

            panel.MouseWheel += (s, e) =>
            {
                if (viewer == null) return;
                double factor = e.Delta > 0 ? 1.2 : 0.8;
                Zoom(viewer.ViewPtr, factor);
            };
        }

        private void SetupResizeHandler(System.Windows.Forms.Panel panel)
        {
            panel.Resize += (s, e) =>
            {
                if (viewer != null)
                    ResizeViewer(viewer.ContextPtr, panel.Width, panel.Height);
            };
        }

        private void UpdateBoxFromUI()
        {
            if (viewer == null || viewer.ContextPtr == IntPtr.Zero) return;

            try
            {

                ClearAllShapes(viewer.ContextPtr);

                double dx = double.Parse(TxtWidth.Text);
                double dy = double.Parse(TxtHeight.Text);
                double dz = double.Parse(TxtDepth.Text);

                // Box color (#RRGGBB)
                string boxHex = model.Background;//TxtBoxColor.Text.Trim();
                byte a = 255, r = 0, g = 0, b = 0;

                if (boxHex.StartsWith("#"))
                {
                    if (boxHex.Length == 7) // #RRGGBB
                    {
                        r = byte.Parse(boxHex.Substring(1, 2), System.Globalization.NumberStyles.HexNumber);
                        g = byte.Parse(boxHex.Substring(3, 2), System.Globalization.NumberStyles.HexNumber);
                        b = byte.Parse(boxHex.Substring(5, 2), System.Globalization.NumberStyles.HexNumber);
                    }
                    else if (boxHex.Length == 9) // #AARRGGBB
                    {
                        a = byte.Parse(boxHex.Substring(1, 2), System.Globalization.NumberStyles.HexNumber);
                        r = byte.Parse(boxHex.Substring(3, 2), System.Globalization.NumberStyles.HexNumber);
                        g = byte.Parse(boxHex.Substring(5, 2), System.Globalization.NumberStyles.HexNumber);
                        b = byte.Parse(boxHex.Substring(7, 2), System.Globalization.NumberStyles.HexNumber);
                    }
                }


                // Transparency
                // Parse user input (0-100)
                double userTransparency = double.Parse(model.Transparency);

                // Convert to OCCT transparency (0.0 = opaque, 1.0 = fully transparent)
                double transparency = 1.0 - (userTransparency / 100.0);

                // Edge thickness
                double edgeWidth = double.Parse(model.BorderThickness);

                // Edge color
                string edgeHex = TxtEdgeColor.Text.Trim();
                if (edgeHex.StartsWith("#")) edgeHex = edgeHex.Substring(1);
                int er = int.Parse(edgeHex.Substring(0, 2), System.Globalization.NumberStyles.HexNumber);
                int eg = int.Parse(edgeHex.Substring(2, 2), System.Globalization.NumberStyles.HexNumber);
                int eb = int.Parse(edgeHex.Substring(4, 2), System.Globalization.NumberStyles.HexNumber);


                DrawBox(
                    viewer.ContextPtr,
                    dx, dy, dz,
                    r, g, b,
                    transparency,
                    edgeWidth,
                    er, eg, eb
                );

                FitAll(viewer.ViewPtr);
                SetShaded(viewer.ContextPtr);
                StartAutoRotate();
            }
            catch (Exception ex)
            {
                Console.WriteLine($"Invalid input: {ex.Message}");
            }
        }
        private void StartAutoRotate()
        {
            if (viewer == null || autoRotate) return;

            autoRotate = true;

            double angleX = 0;
            double angleY = 0;

            // Use class-level timer
            autoRotateTimer = new System.Windows.Forms.Timer();
            autoRotateTimer.Interval = 30; // ~30 FPS
            autoRotateTimer.Tick += (s, e2) =>
            {
                angleX += 0.02; // radians per tick
                angleY += 0.01;

                RotateBoxAroundCenter(angleX, angleY);
            };
            autoRotateTimer.Start();
        }
        private void StopAutoRotate(object sender, RoutedEventArgs e)
        {
            if (autoRotateTimer != null)
            {
                autoRotateTimer.Stop();
                autoRotateTimer.Dispose();
                autoRotateTimer = null;
            }
            autoRotate = false;
        }
    }
}
```
