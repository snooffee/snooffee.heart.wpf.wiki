# 🎯 Title: Building a Dynamic WPF Grid with Conditional Layout Using MVVM and ItemsControl

This comprehensive step-by-step guide walks you through how to:

* Dynamically populate a WPF Grid using an `ItemsControl`
* Bind row content using a model and `ObservableCollection`
* Conditionally display UI elements (like `RadioButton`s) per row
* Structure everything cleanly using MVVM (Model-View-ViewModel)

---

## 🧱 Step 1: Define the Data Model

Create a class to represent each row in the grid:

```csharp
public class MouseActionSetting
{
    public string ButtonLabel { get; set; }
    public bool ShowModifierKeys { get; set; } // Determines if radio buttons appear
    public bool ShiftChecked { get; set; }
    public bool CtrlChecked { get; set; }
    public string SelectedAction { get; set; }
}
```

---

## 🧠 Step 2: Initialize Sample Data in ViewModel or Code-Behind

Use `ObservableCollection<T>` to dynamically bind your grid:

```csharp
public ObservableCollection<MouseActionSetting> MouseSettings { get; set; }

public MainWindow()
{
    InitializeComponent();

    MouseSettings = new ObservableCollection<MouseActionSetting>
    {
        new MouseActionSetting { ButtonLabel = "左ドラッグ", ShowModifierKeys = false, SelectedAction = "範囲選択" },
        new MouseActionSetting { ButtonLabel = "左ドラッグ", ShowModifierKeys = true, ShiftChecked = true, SelectedAction = "範囲選択（追加）" },
        new MouseActionSetting { ButtonLabel = "右ドラッグ", ShowModifierKeys = true, CtrlChecked = true, SelectedAction = "回転" }
    };

    DataContext = this;
}
```

---

## 🧩 Step 3: Bind to the UI Using `ItemsControl`

```xml
<ItemsControl ItemsSource="{Binding MouseSettings}">
    <ItemsControl.ItemsPanel>
        <ItemsPanelTemplate>
            <StackPanel Orientation="Vertical" />
        </ItemsPanelTemplate>
    </ItemsControl.ItemsPanel>

    <ItemsControl.ItemTemplate>
        <DataTemplate>
            <Grid Margin="0,5,0,0">
                <Grid.ColumnDefinitions>
                    <ColumnDefinition Width="150" />
                    <ColumnDefinition Width="120" />
                    <ColumnDefinition Width="200" />
                </Grid.ColumnDefinitions>

                <!-- Column 0: Label -->
                <TextBlock Text="{Binding ButtonLabel}"
                           Grid.Column="0"
                           VerticalAlignment="Center"
                           Foreground="LightGray" />

                <!-- Column 1: Shift/Ctrl -->
                <StackPanel Grid.Column="1"
                            Orientation="Horizontal"
                            Visibility="{Binding ShowModifierKeys, Converter={StaticResource BoolToVisibilityConverter}}">
                    <RadioButton IsChecked="{Binding ShiftChecked}"
                                 Margin="0,0,20,0"
                                 FocusVisualStyle="{x:Null}" BorderThickness="0" />
                    <RadioButton IsChecked="{Binding CtrlChecked}"
                                 FocusVisualStyle="{x:Null}" BorderThickness="0" />
                </StackPanel>

                <!-- Column 2: ComboBox -->
                <ComboBox Grid.Column="2"
                          Width="150"
                          SelectedValue="{Binding SelectedAction}"
                          SelectedValuePath="Content">
                    <ComboBoxItem Content="範囲選択" />
                    <ComboBoxItem Content="範囲選択（追加）" />
                    <ComboBoxItem Content="なし" />
                    <ComboBoxItem Content="回転" />
                    <ComboBoxItem Content="平行移動" />
                    <ComboBoxItem Content="拡大縮小" />
                </ComboBox>
            </Grid>
        </DataTemplate>
    </ItemsControl.ItemTemplate>
</ItemsControl>
```

---

## 🛠️ Step 4: Add `BoolToVisibilityConverter`

Ensure the visibility of modifier buttons is handled by adding this to your resources:

```xml
<Window.Resources>
    <BooleanToVisibilityConverter x:Key="BoolToVisibilityConverter" />
</Window.Resources>
```

---

## 🗂️ Bonus: Bind to Data Model and ViewModel Together

Instead of overwriting your `DataContext`, use a wrapper ViewModel:

### ViewModel:

```csharp
public class EnvSousahouhouViewModel
{
    public ObservableCollection<MouseActionSetting> MouseSettings { get; set; }
    public EnvSousahouhouModel Model { get; set; }
}
```

### Usage in Code-Behind:

```csharp
var vm = new EnvSousahouhouViewModel
{
    MouseSettings = new ObservableCollection<MouseActionSetting> { ... }
};

var data = await viewModel.LoadDataFromDatabaseAsync(...);
if (data.Any()) vm.Model = data.First();

DataContext = vm;
```

### Binding in XAML:

```xml
<TextBox Text="{Binding Model.SomeProperty}" />
<ItemsControl ItemsSource="{Binding MouseSettings}" />
```

---

## ❌ What to Avoid

```csharp
DataContext = this;
...
DataContext = data.First(); // ❌ This breaks earlier bindings
```

Use composition (ViewModel with both parts) instead.

---

## ✅ Final Result

🎉 You now have a:

* Dynamically generated UI from data
* Conditionally rendered layout per row
* Clean MVVM-friendly structure
* Scalable system ready for advanced customization
