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


To **automatically sync changes from `MouseActionSetting` back to `Model` when changes happen in XAML (e.g., ComboBox selection)**, you'll need to set up a system that:

---

### ✅ 1. Uses `INotifyPropertyChanged` in `MouseActionSetting`

### ✅ 2. Adds a reference to the `Model` in each `MouseActionSetting`

### ✅ 3. Updates the `Model` inside the property setter of `SelectedAction`, `ShiftChecked`, and `CtrlChecked`

---

## ✅ Step-by-Step Setup

---

### 🔧 Step 1: Modify `MouseActionSetting` class to hold a reference to `Model`

```csharp
public class MouseActionSetting : INotifyPropertyChanged
{
    // 🔗 Reference to the model (set when constructing)
    public EnvSousahouhouModel ModelRef { get; set; }

    public string ButtonLabel { get; set; }
    public bool ShowModifierKeys { get; set; }

    private bool _shiftChecked;
    public bool ShiftChecked
    {
        get => _shiftChecked;
        set
        {
            if (_shiftChecked != value)
            {
                _shiftChecked = value;
                OnPropertyChanged();
                UpdateModel();
            }
        }
    }

    private bool _ctrlChecked;
    public bool CtrlChecked
    {
        get => _ctrlChecked;
        set
        {
            if (_ctrlChecked != value)
            {
                _ctrlChecked = value;
                OnPropertyChanged();
                UpdateModel();
            }
        }
    }

    private string _selectedAction;
    public string SelectedAction
    {
        get => _selectedAction;
        set
        {
            if (_selectedAction != value)
            {
                _selectedAction = value;
                OnPropertyChanged();
                UpdateModel();
            }
        }
    }

    // 👇 Define how to update the model based on conditions
    private void UpdateModel()
    {
        if (ModelRef == null || string.IsNullOrEmpty(ButtonLabel)) return;

        bool shift = ShiftChecked;
        bool ctrl = CtrlChecked;

        if (ButtonLabel == "左ドラッグ")
        {
            if (!ShowModifierKeys)
                ModelRef.LeftDrag1 = SelectedAction;
            else if (shift && !ctrl)
                ModelRef.LeftDrag2 = SelectedAction;
            else if (!shift && ctrl)
                ModelRef.LeftDrag3 = SelectedAction;
        }
        else if (ButtonLabel == "右ドラッグ")
        {
            if (!ShowModifierKeys)
                ModelRef.RightDrag1 = SelectedAction;
            else if (shift && !ctrl)
                ModelRef.RightDrag2 = SelectedAction;
            else if (!shift && ctrl)
                ModelRef.RightDrag3 = SelectedAction;
        }
        else if (ButtonLabel == "ホイールドラッグ")
        {
            if (!ShowModifierKeys)
                ModelRef.WheelDrag1 = SelectedAction;
            else if (shift && !ctrl)
                ModelRef.WheelDrag2 = SelectedAction;
            else if (!shift && ctrl)
                ModelRef.WheelDrag3 = SelectedAction;
        }
        else if (ButtonLabel == "ホイール回転")
        {
            if (!ShowModifierKeys)
                ModelRef.WheelRotation1 = SelectedAction;
            else if (shift && !ctrl)
                ModelRef.WheelRotation2 = SelectedAction;
            else if (!shift && ctrl)
                ModelRef.WheelRotation3 = SelectedAction;
        }
    }

    public event PropertyChangedEventHandler PropertyChanged;
    protected void OnPropertyChanged([CallerMemberName] string name = null)
        => PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(name));
}
```

---

### 🧠 Step 2: Assign `ModelRef` when creating `MouseSettings`

In your `Loaded` event (or ViewModel constructor):

```csharp
MouseSettings = new ObservableCollection<MouseActionSetting>
{
    new MouseActionSetting
    {
        ButtonLabel = "左ドラッグ",
        ShowModifierKeys = false,
        SelectedAction = Model.LeftDrag1,
        ModelRef = Model
    },
    new MouseActionSetting
    {
        ButtonLabel = "左ドラッグ",
        ShowModifierKeys = true,
        ShiftChecked = Model.LeftDrag2Shift,
        CtrlChecked = Model.LeftDrag2Ctrl,
        SelectedAction = Model.LeftDrag2,
        ModelRef = Model
    },
    new MouseActionSetting
    {
        ButtonLabel = "左ドラッグ",
        ShowModifierKeys = true,
        ShiftChecked = Model.LeftDrag3Shift,
        CtrlChecked = Model.LeftDrag3Ctrl,
        SelectedAction = Model.LeftDrag3,
        ModelRef = Model
    },
    // ... do the same for all other entries
};
```

---

## ✅ Result

* When the user **changes the `ComboBox`** in XAML, `SelectedAction` will be updated.
* The `set` method will call `UpdateModel()`.
* The `Model` property will be **automatically updated** without needing to press Apply.

---

## 🧪 Optional: Debug Output

Add debug lines in `UpdateModel()` to confirm it's syncing:

```csharp
System.Diagnostics.Debug.WriteLine($"Model updated: {ButtonLabel}, Shift={ShiftChecked}, Ctrl={CtrlChecked}, Action={SelectedAction}");
```

---

## 📝 Summary

| ✅ Feature                                   | Implementation                                                                      |
| ------------------------------------------- | ----------------------------------------------------------------------------------- |
| Automatically sync ComboBox/Radios to Model | `MouseActionSetting` holds `ModelRef` and calls `UpdateModel()` in property setters |
| Avoids manual copy on Apply button          | ✅ Yes                                                                               |
| Keeps UI and model in sync                  | ✅ Two-way                                                                           |

---

# 🥔Final Code
```xaml
<ItemsControl Grid.Row="1" ItemsSource="{Binding MouseSettings}">
    <ItemsControl.ItemsPanel>
        <ItemsPanelTemplate>
            <StackPanel Orientation="Vertical"/>
        </ItemsPanelTemplate>
    </ItemsControl.ItemsPanel>

    <ItemsControl.ItemTemplate>
        <DataTemplate>
            <Grid Margin="0,5,0,0">
                <Grid.ColumnDefinitions>
                    <ColumnDefinition Width="150"/>
                    <ColumnDefinition Width="120"/>
                    <ColumnDefinition Width="200"/>
                </Grid.ColumnDefinitions>

                <!-- Column 0: Button Label -->
                <TextBlock Text="{Binding ButtonLabel}" Grid.Column="0" VerticalAlignment="Center" Foreground="LightGray"/>

                <!-- Column 1: Shift / Ctrl -->
                <StackPanel Grid.Column="1"
                            Orientation="Horizontal"
                            Visibility="{Binding ShowModifierKeys, Converter={StaticResource BoolToVisibilityConverter}}">
                                        <RadioButton IsChecked="{Binding ShiftChecked}" Margin="0,0,20,0"
                                 FocusVisualStyle="{x:Null}" BorderThickness="0" BorderBrush="White"/>
                                        <RadioButton IsChecked="{Binding CtrlChecked}"
                                 FocusVisualStyle="{x:Null}" BorderThickness="0" BorderBrush="White"/>
                </StackPanel>

                <!-- Column 2: ComboBox for Actions -->
                <ComboBox Grid.Column="2" Width="150" SelectedValue="{Binding SelectedAction, Mode=TwoWay}" SelectedValuePath="Content">
                    <ComboBoxItem Content="範囲選択"/>
                    <ComboBoxItem Content="範囲選択（追加）"/>
                    <ComboBoxItem Content="なし"/>
                    <ComboBoxItem Content="回転"/>
                    <ComboBoxItem Content="平行移動"/>
                    <ComboBoxItem Content="拡大縮小"/>
                </ComboBox>
            </Grid>
        </DataTemplate>
    </ItemsControl.ItemTemplate>
</ItemsControl>
```
```csharp
using Fw.Helpers;
using Fw.Models;
using Fw.StaticMenu.DynamicMenuItem.ViewModels;
using System.Collections.ObjectModel;
using System.ComponentModel;
using System.Linq.Expressions;
using System.Runtime.CompilerServices;
using System.Windows;
using Application = System.Windows.Application;

namespace Fw.StaticMenu.DynamicMenuItem.Views
{
    public partial class EnvSousahouhouView : System.Windows.Controls.UserControl
    {
        public ObservableCollection<MouseActionSetting> MouseSettings { get; set; }
        public EnvSousahouhouModel Model { get; set; }


        private MessageBoxHelper _messageBoxHelper;
        private EnvViewModel<EnvSousahouhouModel> viewModel;
        public EnvSousahouhouView(string title)
        {
            InitializeComponent();
            Loaded += async (_, __) =>
            {

                DataContext = this;

                viewModel = new EnvViewModel<EnvSousahouhouModel>(title);

                TitleLabel.Content = title;

                _messageBoxHelper = new MessageBoxHelper();
                Apply_Button.Click += Apply_Button_Click;
                Cancel_Button.Click += Cancel_Button_Click;

                List<EnvSousahouhouModel> data = await viewModel.LoadDataFromDatabaseAsync(
                        (Expression<Func<EnvSousahouhouModel, bool>>)(x => x.Title == title),
                        TitleLabel.Content.ToString(),
                        "Spec",
                        "temp_cad.db"
                    );
                if (data != null && data.Any())
                {
                    Model = data.First();

                    MouseSettings = new ObservableCollection<MouseActionSetting>
                    {
                        new MouseActionSetting
                        {
                            ButtonLabel = (string)Application.Current.Resources["str_hidaridoraggu"]+"1",
                            ShowModifierKeys = false,
                            SelectedAction = Model.LeftDrag1,
                            ModelRef = Model
                        },
                        new MouseActionSetting
                        {
                            ButtonLabel = (string)Application.Current.Resources["str_hidaridoraggu"]+"2",
                            ShowModifierKeys = true,
                            ShiftChecked = Model.LeftDrag2Shift,
                            CtrlChecked = Model.LeftDrag2Ctrl,
                            SelectedAction = Model.LeftDrag2,
                            ModelRef = Model
                        },
                        new MouseActionSetting
                        {
                            ButtonLabel = (string)Application.Current.Resources["str_hidaridoraggu"]+"3",
                            ShowModifierKeys = true,
                            ShiftChecked = Model.LeftDrag3Shift,
                            CtrlChecked = Model.LeftDrag3Ctrl,
                            SelectedAction = Model.LeftDrag3,
                            ModelRef = Model
                        },
                        new MouseActionSetting
                        {
                            ButtonLabel = (string)Application.Current.Resources["str_migidoraggu"]+"1",
                            ShowModifierKeys = false,
                            SelectedAction = Model.RightDrag1,
                            ModelRef = Model
                        },
                        new MouseActionSetting
                        {
                            ButtonLabel = (string)Application.Current.Resources["str_migidoraggu"]+"2",
                            ShowModifierKeys = true,
                            ShiftChecked = Model.RightDrag2Shift,
                            CtrlChecked = Model.RightDrag2Ctrl,
                            SelectedAction = Model.RightDrag2,
                            ModelRef = Model
                        },
                        new MouseActionSetting
                        {
                            ButtonLabel = (string)Application.Current.Resources["str_migidoraggu"]+"3",
                            ShowModifierKeys = true,
                            ShiftChecked = Model.RightDrag3Shift,
                            CtrlChecked = Model.RightDrag3Ctrl,
                            SelectedAction = Model.RightDrag3,
                            ModelRef = Model
                        },
                        new MouseActionSetting
                        {
                            ButtonLabel = (string)Application.Current.Resources["str_hoirudoraggu"]+"1",
                            ShowModifierKeys = false,
                            SelectedAction = Model.WheelDrag1,
                            ModelRef = Model
                        },
                        new MouseActionSetting
                        {
                            ButtonLabel = (string)Application.Current.Resources["str_hoirudoraggu"]+"2",
                            ShowModifierKeys = true,
                            ShiftChecked = Model.WheelDrag2Shift,
                            CtrlChecked = Model.WheelDrag2Ctrl,
                            SelectedAction = Model.WheelDrag2,
                            ModelRef = Model
                        },
                        new MouseActionSetting
                        {
                            ButtonLabel = (string)Application.Current.Resources["str_hoirudoraggu"]+"3",
                            ShowModifierKeys = true,
                            ShiftChecked = Model.WheelDrag3Shift,
                            CtrlChecked = Model.WheelDrag3Ctrl,
                            SelectedAction = Model.WheelDrag3,
                            ModelRef = Model
                        },
                        new MouseActionSetting
                        {
                            ButtonLabel = (string)Application.Current.Resources["str_hoirukaiten"]+"1",
                            ShowModifierKeys = false,
                            SelectedAction = Model.WheelRotation1,
                            ModelRef = Model
                        },
                        new MouseActionSetting
                        {
                            ButtonLabel = (string)Application.Current.Resources["str_hoirukaiten"]+"2",
                            ShowModifierKeys = true,
                            ShiftChecked = Model.WheelRotation2Shift,
                            CtrlChecked = Model.WheelRotation2Ctrl,
                            SelectedAction = Model.WheelRotation2,
                            ModelRef = Model
                        },
                        new MouseActionSetting
                        {
                            ButtonLabel = (string)Application.Current.Resources["str_hoirukaiten"]+"3",
                            ShowModifierKeys = true,
                            ShiftChecked = Model.WheelRotation3Shift,
                            CtrlChecked = Model.WheelRotation3Ctrl,
                            SelectedAction = Model.WheelRotation3,
                            ModelRef = Model
                        },
                    };
                }

            };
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
    }

    public class MouseActionSetting : INotifyPropertyChanged
    {
        // 🔗 Reference to the model (set when constructing)
        public EnvSousahouhouModel ModelRef { get; set; }

        public string ButtonLabel { get; set; }
        public bool ShowModifierKeys { get; set; }

        private bool _shiftChecked;
        public bool ShiftChecked
        {
            get => _shiftChecked;
            set
            {
                if (_shiftChecked != value)
                {
                    _shiftChecked = value;
                    OnPropertyChanged();
                    UpdateModel();
                }
            }
        }

        private bool _ctrlChecked;
        public bool CtrlChecked
        {
            get => _ctrlChecked;
            set
            {
                if (_ctrlChecked != value)
                {
                    _ctrlChecked = value;
                    OnPropertyChanged();
                    UpdateModel();
                }
            }
        }

        private string _selectedAction;
        public string SelectedAction
        {
            get => _selectedAction;
            set
            {
                if (_selectedAction != value)
                {
                    _selectedAction = value;
                    OnPropertyChanged();
                    UpdateModel();
                }
            }
        }

        // 👇 Define how to update the model based on conditions
        private void UpdateModel()
        {
            if (ModelRef == null || string.IsNullOrEmpty(ButtonLabel)) return;

            var updateFields = new Dictionary<string, object>
            {
                { "IsEdited", 1 },
                { "LastModified", DateTime.Now }
            };

            // Get base labels from resources once
            string hidari = (string)Application.Current.Resources["str_hidaridoraggu"];
            string migi = (string)Application.Current.Resources["str_migidoraggu"];
            string wheeldrag = (string)Application.Current.Resources["str_hoirudoraggu"];
            string wheelrotation = (string)Application.Current.Resources["str_hoirukaiten"];

            // Use a switch-like pattern
            switch (ButtonLabel)
            {
                case var s when s == $"{hidari}1":
                    updateFields["LeftDrag1"] = SelectedAction;
                    break;
                case var s when s == $"{hidari}2":
                    updateFields["LeftDrag2"] = SelectedAction;
                    updateFields["LeftDrag2Shift"] = ShiftChecked;
                    updateFields["LeftDrag2Ctrl"] = CtrlChecked;
                    break;
                case var s when s == $"{hidari}3":
                    updateFields["LeftDrag3"] = SelectedAction;
                    updateFields["LeftDrag3Shift"] = ShiftChecked;
                    updateFields["LeftDrag3Ctrl"] = CtrlChecked;
                    break;
                case var s when s == $"{migi}1":
                    updateFields["RightDrag1"] = SelectedAction;
                    break;
                case var s when s == $"{migi}2":
                    updateFields["RightDrag2"] = SelectedAction;
                    updateFields["RightDrag2Shift"] = ShiftChecked;
                    updateFields["RightDrag2Ctrl"] = CtrlChecked;
                    break;
                case var s when s == $"{migi}3":
                    updateFields["RightDrag3"] = SelectedAction;
                    updateFields["RightDrag3Shift"] = ShiftChecked;
                    updateFields["RightDrag3Ctrl"] = CtrlChecked;
                    break;
                case var s when s == $"{wheeldrag}1":
                    updateFields["WheelDrag1"] = SelectedAction;
                    break;
                case var s when s == $"{wheeldrag}2":
                    updateFields["WheelDrag2"] = SelectedAction;
                    updateFields["WheelDrag2Shift"] = ShiftChecked;
                    updateFields["WheelDrag2Ctrl"] = CtrlChecked;
                    break;
                case var s when s == $"{wheeldrag}3":
                    updateFields["WheelDrag3"] = SelectedAction;
                    updateFields["WheelDrag3Shift"] = ShiftChecked;
                    updateFields["WheelDrag3Ctrl"] = CtrlChecked;
                    break;
                case var s when s == $"{wheelrotation}1":
                    updateFields["WheelRotation1"] = SelectedAction;
                    break;
                case var s when s == $"{wheelrotation}2":
                    updateFields["WheelRotation2"] = SelectedAction;
                    updateFields["WheelRotation2Shift"] = ShiftChecked;
                    updateFields["WheelRotation2Ctrl"] = CtrlChecked;
                    break;
                case var s when s == $"{wheelrotation}3":
                    updateFields["WheelRotation3"] = SelectedAction;
                    updateFields["WheelRotation3Shift"] = ShiftChecked;
                    updateFields["WheelRotation3Ctrl"] = CtrlChecked;
                    break;
            }
            DbHelper.UpdateDatabaseWhereAsync<EnvSousahouhouModel>(
                updateFields,
                new Dictionary<string, object> { ["Id"] = 1 }
            );
        }

        public event PropertyChangedEventHandler PropertyChanged;
        protected void OnPropertyChanged([CallerMemberName] string name = null)
            => PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(name));
    }
}

```

```csharp
using Fw.StaticMenu.DynamicMenuItem.ViewModels;
using System.ComponentModel.DataAnnotations;

namespace Fw.Models
{
    public class EnvSousahouhouModel : BaseViewModel, IHasId
    {
        private long _id;
        private string _title;
        private string _leftdrag1, _leftdrag2, _leftdrag3;
        private string _rightdrag1, _rightdrag2, _rightdrag3;
        private string _wheeldrag1, _wheeldrag2, _wheeldrag3;
        private string _wheelrotation1, _wheelrotation2, _wheelrotation3;
        private bool _leftdrag2shift, _leftdrag2ctrl, _leftdrag3shift, _leftdrag3ctrl;
        private bool _rightdrag2shift, _rightdrag2ctrl, _rightdrag3shift, _rightdrag3ctrl;
        private bool _wheeldrag2shift, _wheeldrag2ctrl, _wheeldrag3shift, _wheeldrag3ctrl;
        private bool _wheelrotation2shift, _wheelrotation2ctrl, _wheelrotation3shift, _wheelrotation3ctrl;
        private string _spec;
        private int _deleteable;
        public long Id { get => _id; set => SetProperty(ref _id, value); }
        public string Title { get => _title; set => SetProperty(ref _title, value); }
        [Required]
        public string Spec { get => _spec; set => SetProperty(ref _spec, value); }
        public string LeftDrag1 { get => _leftdrag1; set => SetProperty(ref _leftdrag1, value); }
        public string LeftDrag2 { get => _leftdrag2; set => SetProperty(ref _leftdrag2, value); }
        public string LeftDrag3 { get => _leftdrag3; set => SetProperty(ref _leftdrag3, value); }
        public string RightDrag1 { get => _rightdrag1; set => SetProperty(ref _rightdrag1, value); }
        public string RightDrag2 { get => _rightdrag2; set => SetProperty(ref _rightdrag2, value); }
        public string RightDrag3 { get => _rightdrag3; set => SetProperty(ref _rightdrag3, value); }
        public string WheelDrag1 { get => _wheeldrag1; set => SetProperty(ref _wheeldrag1, value); }
        public string WheelDrag2 { get => _wheeldrag2; set => SetProperty(ref _wheeldrag2, value); }
        public string WheelDrag3 { get => _wheeldrag3; set => SetProperty(ref _wheeldrag3, value); }
        public string WheelRotation1 { get => _wheelrotation1; set => SetProperty(ref _wheelrotation1, value); }
        public string WheelRotation2 { get => _wheelrotation2; set => SetProperty(ref _wheelrotation2, value); }
        public string WheelRotation3 { get => _wheelrotation3; set => SetProperty(ref _wheelrotation3, value); }

        public bool LeftDrag2Shift { get => _leftdrag2shift; set => SetProperty(ref _leftdrag2shift, value); }
        public bool LeftDrag2Ctrl { get => _leftdrag2ctrl; set => SetProperty(ref _leftdrag2ctrl, value); }
        public bool LeftDrag3Shift { get => _leftdrag3shift; set => SetProperty(ref _leftdrag3shift, value); }
        public bool LeftDrag3Ctrl { get => _leftdrag3ctrl; set => SetProperty(ref _leftdrag3ctrl, value); }
        public bool RightDrag2Shift { get => _rightdrag2shift; set => SetProperty(ref _rightdrag2shift, value); }
        public bool RightDrag2Ctrl { get => _rightdrag2ctrl; set => SetProperty(ref _rightdrag2ctrl, value); }
        public bool RightDrag3Shift { get => _rightdrag3shift; set => SetProperty(ref _rightdrag3shift, value); }
        public bool RightDrag3Ctrl { get => _rightdrag3ctrl; set => SetProperty(ref _rightdrag3ctrl, value); }
        public bool WheelDrag2Shift { get => _wheeldrag2shift; set => SetProperty(ref _wheeldrag2shift, value); }
        public bool WheelDrag2Ctrl { get => _wheeldrag2ctrl; set => SetProperty(ref _wheeldrag2ctrl, value); }
        public bool WheelDrag3Shift { get => _wheeldrag3shift; set => SetProperty(ref _wheeldrag3shift, value); }
        public bool WheelDrag3Ctrl { get => _wheeldrag3ctrl; set => SetProperty(ref _wheeldrag3ctrl, value); }
        public bool WheelRotation2Shift { get => _wheelrotation2shift; set => SetProperty(ref _wheelrotation2shift, value); }
        public bool WheelRotation2Ctrl { get => _wheelrotation2ctrl; set => SetProperty(ref _wheelrotation2ctrl, value); }
        public bool WheelRotation3Shift { get => _wheelrotation3shift; set => SetProperty(ref _wheelrotation3shift, value); }
        public bool WheelRotation3Ctrl { get => _wheelrotation3ctrl; set => SetProperty(ref _wheelrotation3ctrl, value); }
        public int Deleteable { get => _deleteable; set => SetProperty(ref _deleteable, value); }
        public int IsEdited { get; set; }
        public DateTime LastModified { get; set; } = DateTime.Now.AddYears(-1);
    }
}

```