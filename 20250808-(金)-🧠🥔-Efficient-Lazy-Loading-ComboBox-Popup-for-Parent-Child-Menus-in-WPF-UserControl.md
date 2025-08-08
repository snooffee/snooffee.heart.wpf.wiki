## Overview

You want to implement a WPF UserControl with these features:

* A scrollable list of rows labeled A to L.
* Each row has two editable TextBoxes:

  * **Parent TextBox**: displays and edits the selected parent menu.
  * **Child TextBox**: displays and edits the selected child action related to the chosen parent.
* A **shared ComboBox inside a Popup** appears below the clicked TextBox to select from the respective items.
* **Lazy loading** of child actions only when user clicks the child TextBox.
* The popup position aligns correctly beneath the clicked TextBox.
* Optimize **ChildTextBox\_PreviewMouseLeftButtonDown** event to avoid slow dropdown population.

---

## Step-by-step Setup

### 1. Define Your Data Models

Define models representing your menu hierarchy:

```csharp
public class MenuItem
{
    public string Name { get; set; }
    public ObservableCollection<string> Actions { get; set; }
}

public class MenuBinding : INotifyPropertyChanged
{
    public string TargetLabel { get; set; }

    private string _selectedParent;
    public string SelectedParent
    {
        get => _selectedParent;
        set
        {
            if (_selectedParent != value)
            {
                _selectedParent = value;
                OnPropertyChanged();
            }
        }
    }

    private string _selectedChild;
    public string SelectedChild
    {
        get => _selectedChild;
        set
        {
            if (_selectedChild != value)
            {
                _selectedChild = value;
                OnPropertyChanged();
            }
        }
    }

    public ObservableCollection<MenuItem> ParentMenus { get; set; }
    public ObservableCollection<string> ChildItems { get; set; } = new ObservableCollection<string>();

    public event PropertyChangedEventHandler PropertyChanged;
    protected void OnPropertyChanged([CallerMemberName] string name = null) =>
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(name));
}
```

---

### 2. Define Your ViewModel with Menu Data

In your `EnvYokutsukaukinoViewmodel` constructor, populate your menus:

```csharp
public class EnvYokutsukaukinoViewmodel
{
    public ObservableCollection<MenuItem> MenuItems { get; set; }
    public Dictionary<string, ObservableCollection<string>> ParentActionsLookup { get; set; }

    public EnvYokutsukaukinoViewmodel()
    {
        MenuItems = new ObservableCollection<MenuItem>
        {
            new MenuItem { Name = "ファイル", Actions = new ObservableCollection<string>{ "新規作成", "開く", "保存" } },
            new MenuItem { Name = "編集", Actions = new ObservableCollection<string>{ "戻る", "進む", "切取り", "コピー" } },
            // Add more parent menus...
        };

        // Pre-build lookup dictionary for fast child actions access
        ParentActionsLookup = MenuItems.ToDictionary(mi => mi.Name, mi => mi.Actions);
    }
}
```

---

### 3. UserControl XAML

Here’s the core snippet with two TextBoxes and a shared ComboBox inside a Popup:

```xml
<UserControl x:Class="Fw.StaticMenu.DynamicMenuItem.Views.EnvYokutsukaukinoView"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             ...>

    <Grid Margin="5,3">
        <Grid.RowDefinitions>
            <RowDefinition Height="35"/>
            <RowDefinition Height="*"/>
            <RowDefinition Height="180"/>
            <RowDefinition Height="100"/>
        </Grid.RowDefinitions>

        <Label x:Name="TitleLabel" Grid.Row="0" FontSize="18" FontWeight="Bold" HorizontalAlignment="Left" Margin="3,0"/>

        <ScrollViewer Grid.Row="1" VerticalScrollBarVisibility="Auto">
            <ItemsControl ItemsSource="{Binding MouseSettings}">
                <ItemsControl.ItemTemplate>
                    <DataTemplate>
                        <Grid Margin="2">
                            <Grid.ColumnDefinitions>
                                <ColumnDefinition Width="100"/>
                                <ColumnDefinition Width="200"/>
                                <ColumnDefinition Width="250"/>
                            </Grid.ColumnDefinitions>

                            <Label Content="{Binding TargetLabel}" VerticalAlignment="Center" HorizontalAlignment="Center" />

                            <!-- Parent TextBox -->
                            <TextBox Grid.Column="1" Text="{Binding SelectedParent, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}"
                                     PreviewMouseLeftButtonDown="ParentTextBox_PreviewMouseLeftButtonDown"
                                     Padding="4"/>

                            <!-- Child TextBox -->
                            <TextBox Grid.Column="2" Text="{Binding SelectedChild, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}"
                                     PreviewMouseLeftButtonDown="ChildTextBox_PreviewMouseLeftButtonDown"
                                     Padding="4"/>
                        </Grid>
                    </DataTemplate>
                </ItemsControl.ItemTemplate>
            </ItemsControl>
        </ScrollViewer>

        <!-- Shared Popup for ComboBox -->
        <Popup x:Name="SharedPopup" Placement="Bottom" StaysOpen="False" AllowsTransparency="True" PopupAnimation="Fade" Focusable="False">
            <Border Background="White" BorderBrush="Gray" BorderThickness="1" SnapsToDevicePixels="True" CornerRadius="2">
                <ComboBox x:Name="SharedComboBox" Width="250" MinHeight="28" SelectionChanged="SharedComboBox_SelectionChanged" KeyboardNavigation.TabNavigation="Once"/>
            </Border>
        </Popup>

        <!-- Other UI Elements -->
    </Grid>
</UserControl>
```

---

### 4. Code-Behind Logic for Showing Popup and Handling Selection

* **Show Parent Menus when Parent TextBox clicked:**

```csharp
private void ParentTextBox_PreviewMouseLeftButtonDown(object sender, MouseButtonEventArgs e)
{
    var tb = sender as TextBox;
    if (tb == null) return;

    e.Handled = true;

    _activeTextBox = tb;
    _activeRow = tb.DataContext as MenuBinding;
    _activeIsParentColumn = true;

    // Show parent menus in the shared ComboBox
    SharedComboBox.DisplayMemberPath = "Name";
    SharedComboBox.ItemsSource = _activeRow?.ParentMenus;

    OpenPopupUnderTextBox(tb);
}
```

* **Show child actions based on selected parent on Child TextBox clicked:**

```csharp
private void ChildTextBox_PreviewMouseLeftButtonDown(object sender, MouseButtonEventArgs e)
{
    var tb = sender as TextBox;
    if (tb == null) return;

    e.Handled = true;

    _activeTextBox = tb;
    _activeRow = tb.DataContext as MenuBinding;
    _activeIsParentColumn = false;

    // Get child actions fast from pre-built dictionary
    ObservableCollection<string> actions = null;

    if (!string.IsNullOrEmpty(_activeRow?.SelectedParent) && _parentActionsLookup != null)
    {
        _parentActionsLookup.TryGetValue(_activeRow.SelectedParent, out actions);
    }

    if (actions == null)
        return; // no child actions to show

    SharedComboBox.ClearValue(ComboBox.DisplayMemberPathProperty); // since items are strings
    SharedComboBox.ItemsSource = actions;

    OpenPopupUnderTextBox(tb);
}
```

* **Open Popup correctly below clicked TextBox:**

```csharp
private void OpenPopupUnderTextBox(TextBox textBox)
{
    if (textBox == null) return;

    SharedPopup.PlacementTarget = textBox;
    SharedPopup.Placement = PlacementMode.Bottom;
    SharedPopup.HorizontalOffset = 0;
    SharedPopup.VerticalOffset = 0;
    SharedPopup.IsOpen = true;

    Dispatcher.BeginInvoke(new Action(() =>
    {
        SharedComboBox.Width = Math.Max(textBox.ActualWidth, 120);
        SharedPopup.Child.Measure(new Size(SharedComboBox.Width, double.PositiveInfinity));
        SharedComboBox.Focus();
        SharedComboBox.IsDropDownOpen = true;
    }));
}
```

* **Handle user selection from ComboBox:**

```csharp
private void SharedComboBox_SelectionChanged(object sender, SelectionChangedEventArgs e)
{
    if (_activeTextBox == null || _activeRow == null) return;

    var selected = SharedComboBox.SelectedItem;
    if (selected != null)
    {
        string chosenText = _activeIsParentColumn
            ? ((MenuItem)selected).Name
            : selected.ToString();

        _activeTextBox.Text = chosenText;

        if (_activeIsParentColumn)
        {
            _activeRow.SelectedParent = chosenText;
            _activeRow.SelectedChild = null; // clear child when parent changes
        }
        else
        {
            _activeRow.SelectedChild = chosenText;
        }
    }

    SharedComboBox.IsDropDownOpen = false;
    SharedPopup.IsOpen = false;
    SharedComboBox.SelectedItem = null;

    _activeTextBox = null;
    _activeRow = null;
}
```

---

### 5. Improve Child Dropdown Speed

**Common reasons child dropdown is slow:**

* Accessing the child actions collection inefficiently.
* Rebuilding the child list repeatedly.
* UI thread blocked by heavy logic.

**Optimization tips:**

* Use the **pre-built dictionary `_parentActionsLookup`** to retrieve child actions instantly by parent name (as shown above).
* Avoid recreating collections inside the click handler; just fetch from dictionary.
* Ensure child actions collections are **ObservableCollections or simple Lists** already populated.
* Keep UI thread free by not performing heavy work in UI event handlers.
* If your child action lists are extremely large, consider **virtualization** or **async loading** (advanced).

---

### 6. Initialize `_parentActionsLookup` Once

Add this as a field in your code-behind or UserControl class:

```csharp
private Dictionary<string, ObservableCollection<string>> _parentActionsLookup;
```

Initialize it after creating the ViewModel and loading `MenuItems`:

```csharp
var viewModelInstance = new EnvYokutsukaukinoViewmodel();
_parentActionsLookup = viewModelInstance.MenuItems.ToDictionary(mi => mi.Name, mi => mi.Actions);
```

This ensures child action lookup is **O(1)** by parent name.

---

### 7. Final Notes

* Bind your `MouseSettings` ObservableCollection properly to rows with each `MenuBinding` referencing shared `ParentMenus`.
* Popup placement works by setting `PlacementTarget` to the clicked TextBox.
* Shared ComboBox and Popup is reused for all rows for efficient resource usage.
* Always clear/reset ComboBox selection after closing popup to prepare for next usage.

---

## Summary

| Step | Key Action                                                          |
| ---- | ------------------------------------------------------------------- |
| 1    | Define data models (`MenuItem`, `MenuBinding`)                      |
| 2    | Populate menu data and build dictionary for child actions lookup    |
| 3    | Setup XAML with TextBoxes and shared Popup ComboBox                 |
| 4    | Implement click event handlers to open popup with correct item list |
| 5    | Use dictionary to fetch child actions for fast retrieval            |
| 6    | Initialize dictionary once on load for performance                  |
| 7    | Test UI popup placement and ComboBox selection logic                |

---

This approach delivers:

* **Lazy loading** of child items only when needed.
* **Fast lookup** via dictionary to avoid delays.
* **User-friendly** popup positioning below clicked TextBoxes.
* **Clean MVVM-friendly bindings** with minimal code-behind.

---

# 🍄The code
```xaml
<UserControl x:Class="Fw.StaticMenu.DynamicMenuItem.Views.EnvYokutsukaukinoView"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006" 
             xmlns:d="http://schemas.microsoft.com/expression/blend/2008" 
             xmlns:local="clr-namespace:Fw.StaticMenu.DynamicMenuItem.Views"
             mc:Ignorable="d" 
             d:DesignHeight="450" d:DesignWidth="800">
    <Grid Margin="5,3">
        <Grid.RowDefinitions>
            <RowDefinition Height="35" />
            <RowDefinition Height="450" />
            <RowDefinition Height="180" />
            <RowDefinition Height="100" />
        </Grid.RowDefinitions>
        <Label Grid.Row="0" x:Name="TitleLabel" 
            FontSize="18" 
            FontWeight="Bold" 
            HorizontalAlignment="Left" 
            Margin="3,0"/>
        <StackPanel Grid.Row="1">
            <Grid x:Name="Item_border" Height="480" >
                    <Grid Margin="50,30">
                    <Grid.RowDefinitions>
                        <RowDefinition Height="18" />
                        <RowDefinition Height="*" />
                    </Grid.RowDefinitions>
                    <StackPanel  Orientation="Horizontal" Grid.Row="0">
                        <!-- Headers -->
                        <TextBlock Text="" FontWeight="Bold" Foreground="LightGray" Margin="0,0,0,0"/>
                        <TextBlock Text="{StaticResource str_Kino}" FontWeight="Bold" Foreground="LightGray" Margin="320,0"/>
                    </StackPanel>
                    <ScrollViewer VerticalScrollBarVisibility="Auto" Grid.Row="1">
                        <ItemsControl ItemsSource="{Binding MouseSettings}">
                            <ItemsControl.ItemTemplate>
                                <DataTemplate>
                                    <Grid Margin="2">
                                        <Grid.ColumnDefinitions>
                                            <ColumnDefinition Width="100"/>
                                            <ColumnDefinition Width="200"/>
                                            <ColumnDefinition Width="250"/>
                                        </Grid.ColumnDefinitions>

                                        <!-- Column 1: A–L -->
                                        <Label Content="{Binding TargetLabel}"
                                   VerticalAlignment="Center"
                                   HorizontalAlignment="Center"/>

                                        <!-- Column 2: Parent menu as TextBox -->
                                        <TextBox Grid.Column="1"
                                     Text="{Binding SelectedParent, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}"
                                     PreviewMouseLeftButtonDown="ParentTextBox_PreviewMouseLeftButtonDown"
                                     Padding="4" />

                                        <!-- Column 3: Child menu as TextBox -->
                                        <TextBox Grid.Column="2"
                                     Text="{Binding SelectedChild, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}"
                                     PreviewMouseLeftButtonDown="ChildTextBox_PreviewMouseLeftButtonDown"
                                     Padding="4" />
                                    </Grid>
                                </DataTemplate>
                            </ItemsControl.ItemTemplate>
                        </ItemsControl>
                    </ScrollViewer>
                    <!-- Shared Popup (contains the ComboBox). PlacementTarget set in code-behind -->
                    <Popup x:Name="SharedPopup"
               Placement="Bottom"
               StaysOpen="False"
               AllowsTransparency="True"
               PopupAnimation="Fade"
               Focusable="False">
                        <Border Background="White" BorderBrush="Gray" BorderThickness="1"
                    SnapsToDevicePixels="True" CornerRadius="2">
                            <ComboBox x:Name="SharedComboBox"
                          Width="250"
                          MinHeight="28"
                          SelectionChanged="SharedComboBox_SelectionChanged"
                          KeyboardNavigation.TabNavigation="Once" />
                        </Border>
                    </Popup>
                </Grid>
             </Grid>
        </StackPanel>
        <StackPanel Grid.Row="2" Margin="50,0">
            <CheckBox 
                Name="Yokutsukaukinoohyojisuru"
                Content="{StaticResource str_Yokutsukaukinoohyojisuru}" 
                IsChecked="{Binding Model.IsChecked, Mode=TwoWay}" 
                Margin="5,5,0,10" 
                Click="CheckBox_Click"
                BorderThickness="0"/>
        </StackPanel>
        <StackPanel Grid.Row="3" Orientation="Horizontal" HorizontalAlignment="Right" >
            <Button  x:Name="Apply_Button" Content="{StaticResource str_tekiyou}" Tag="{StaticResource str_tekiyou}" HorizontalAlignment="Right" Width="100" Height="35" Margin="0,0,30,65" />
            <Button  x:Name="Cancel_Button" Content="{StaticResource str_kyanseru}" Tag="{StaticResource str_kyanseru}" HorizontalAlignment="Right" Width="100" Height="35" Margin="0,0,30,65" />
        </StackPanel>
    </Grid>
</UserControl>

```

## EnvYokutsukaukinoView.xaml.cs
```csharp
using Fw.Helpers;
using Fw.Models;
using Fw.StaticMenu.DynamicMenuItem.ViewModels;
using System.Collections.ObjectModel;
using System.ComponentModel;
using System.Linq.Expressions;
using System.Runtime.CompilerServices;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Controls.Primitives;
using System.Windows.Input;
using Application = System.Windows.Application;
using Point = System.Windows.Point;
using TextBox = System.Windows.Controls.TextBox;

namespace Fw.StaticMenu.DynamicMenuItem.Views
{
    public partial class EnvYokutsukaukinoView : System.Windows.Controls.UserControl
    {

        private Dictionary<string, ObservableCollection<string>> _parentActionsLookup;


        public EnvYokutsukaukinoModel Model { get; set; }

        private MessageBoxHelper _messageBoxHelper;
        private EnvViewModel<EnvYokutsukaukinoModel> viewModel;

        // collections used by the demo
        public ObservableCollection<MenuBinding> MouseSettings { get; set; }

        // runtime helpers
        private TextBox _activeTextBox;
        private MenuBinding _activeRow;
        private bool _activeIsParentColumn;

        public EnvYokutsukaukinoView(string title)
        {
            InitializeComponent();
            Loaded += async (_, __) =>
            {
                var viewModelInstance = new EnvYokutsukaukinoViewmodel();
                DataContext = this;

                _parentActionsLookup = viewModelInstance.MenuItems.ToDictionary(mi => mi.Name, mi => mi.Actions);


                viewModel = new EnvViewModel<EnvYokutsukaukinoModel>(title);

                TitleLabel.Content = title;

                _messageBoxHelper = new MessageBoxHelper();
                Apply_Button.Click += Apply_Button_Click;
                Cancel_Button.Click += Cancel_Button_Click;

                List<EnvYokutsukaukinoModel> data = await viewModel.LoadDataFromDatabaseAsync(
                        (Expression<Func<EnvYokutsukaukinoModel, bool>>)(x => x.Title == title),
                        TitleLabel.Content.ToString(),
                        "Spec",
                        "temp_cad.db"
                    );
                if (data != null && data.Any())
                {
                    Model = data.First();

                    Yokutsukaukinoohyojisuru.IsChecked = Model.IsChecked;


                    MouseSettings = new ObservableCollection<MenuBinding>
                    {
                        new MenuBinding
                        {
                            TargetLabel = "A",
                            SelectedParent = Model.Akino1,
                            SelectedChild = Model.Akino2,
                            ParentMenus = viewModelInstance.MenuItems
                        },
                        new MenuBinding
                        {
                            TargetLabel = "B",
                            SelectedParent = Model.Bkino1,
                            SelectedChild = Model.Bkino2,
                            ParentMenus = viewModelInstance.MenuItems
                        },
                        new MenuBinding
                        {
                            TargetLabel = "C",
                            SelectedParent = Model.Ckino1,
                            SelectedChild = Model.Ckino2,
                            ParentMenus = viewModelInstance.MenuItems
                        },
                        new MenuBinding
                        {
                            TargetLabel = "D",
                            SelectedParent = Model.Dkino1,
                            SelectedChild = Model.Dkino2,
                            ParentMenus = viewModelInstance.MenuItems
                        },
                        new MenuBinding
                        {
                            TargetLabel = "E",
                            SelectedParent = Model.Ekino1,
                            SelectedChild = Model.Ekino2,
                            ParentMenus = viewModelInstance.MenuItems
                        },
                        new MenuBinding
                        {
                            TargetLabel = "F",
                            SelectedParent = Model.Fkino1,
                            SelectedChild = Model.Fkino2,
                            ParentMenus = viewModelInstance.MenuItems
                        },
                        new MenuBinding
                        {
                            TargetLabel = "G",
                            SelectedParent = Model.Gkino1,
                            SelectedChild = Model.Gkino2,
                            ParentMenus = viewModelInstance.MenuItems
                        },
                        new MenuBinding
                        {
                            TargetLabel = "H",
                            SelectedParent = Model.Hkino1,
                            SelectedChild = Model.Hkino2,
                            ParentMenus = viewModelInstance.MenuItems
                        },
                        new MenuBinding
                        {
                            TargetLabel = "I",
                            SelectedParent = Model.Ikino1,
                            SelectedChild = Model.Ikino2,
                            ParentMenus = viewModelInstance.MenuItems
                        },
                        new MenuBinding
                        {
                            TargetLabel = "J",
                            SelectedParent = Model.Jkino1,
                            SelectedChild = Model.Jkino2,
                            ParentMenus = viewModelInstance.MenuItems
                        },
                        new MenuBinding
                        {
                            TargetLabel = "K",
                            SelectedParent = Model.Kkino1,
                            SelectedChild = Model.Kkino2,
                            ParentMenus = viewModelInstance.MenuItems
                        },
                        new MenuBinding
                        {
                            TargetLabel = "L",
                            SelectedParent = Model.Lkino1,
                            SelectedChild = Model.Lkino2,
                            ParentMenus = viewModelInstance.MenuItems
                        },
                    };
                }

            };
        }

        private void CheckBox_Click(object sender, RoutedEventArgs e)
        {
            if (sender is System.Windows.Controls.CheckBox checkBox)
            {
                var updateFields = new Dictionary<string, object>
                {
                    { "IsEdited", 1 },
                    { "LastModified", DateTime.Now },
                    { "IsChecked", checkBox.IsChecked ?? false } // ✅ safely get true/false
                };

                DbHelper.UpdateDatabaseWhereAsync<EnvYokutsukaukinoModel>(
                    updateFields,
                    new Dictionary<string, object> { ["Id"] = 1 }
                );
            }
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





        // Parent TextBox clicked: show shared popup with ParentMenus (MenuItemData objects)
        private void ParentTextBox_PreviewMouseLeftButtonDown(object sender, MouseButtonEventArgs e)
        {
            var tb = sender as TextBox;
            if (tb == null) return;

            e.Handled = true; // we handle the click to show popup
            _activeTextBox = tb;
            _activeRow = tb.DataContext as MenuBinding;
            _activeIsParentColumn = true;

            // lazy-load or set the items for the combo
            SharedComboBox.DisplayMemberPath = "Name"; // show MenuItemData.Name
            SharedComboBox.ItemsSource = _activeRow?.ParentMenus ?? null;

            OpenPopupUnderTextBox(tb);
        }

        /// Child TextBox clicked: show Actions of the selected parent
        private void ChildTextBox_PreviewMouseLeftButtonDown(object sender, MouseButtonEventArgs e)
        {
            var tb = sender as TextBox;
            if (tb == null) return;

            e.Handled = true;
            _activeTextBox = tb;
            _activeRow = tb.DataContext as MenuBinding;
            _activeIsParentColumn = false;

            ObservableCollection<string> itemsForChild = null;
            var parentName = _activeRow?.SelectedParent;

            if (!string.IsNullOrEmpty(parentName) && _parentActionsLookup != null)
            {
                if (_parentActionsLookup.TryGetValue(parentName, out var actions))
                {
                    itemsForChild = actions;
                }
            }

            if (itemsForChild == null)
            {
                return; // nothing to show
            }

            SharedComboBox.ClearValue(System.Windows.Controls.ComboBox.DisplayMemberPathProperty);
            SharedComboBox.ItemsSource = itemsForChild;

            OpenPopupUnderTextBox(tb);
        }



        // Open the Popup placed under the provided TextBox
        private void OpenPopupUnderTextBox(TextBox textBox)
        {
            if (textBox == null) return;

            // ensure popup anchors to the clicked TextBox and opens below it
            SharedPopup.PlacementTarget = textBox;
            SharedPopup.Placement = PlacementMode.Bottom;
            SharedPopup.HorizontalOffset = 0;
            SharedPopup.VerticalOffset = 0;
            SharedPopup.IsOpen = true;

            // focus the combo and open its dropdown so user sees the list immediately
            // use Dispatcher to let Popup show first
            Dispatcher.BeginInvoke(new Action(() =>
            {
                SharedComboBox.Width = Math.Max(textBox.ActualWidth, 120);
                SharedPopup.Child.Measure(new System.Windows.Size(SharedComboBox.Width, Double.PositiveInfinity));
                SharedComboBox.Focus();
                // open the ComboBox's dropdown for keyboard navigation & visual feedback
                SharedComboBox.IsDropDownOpen = true;
            }));
        }

        // When user picks an item in the shared ComboBox
        private void SharedComboBox_SelectionChanged(object sender, SelectionChangedEventArgs e)
        {
            if (_activeTextBox == null || _activeRow == null) return;

            var sel = SharedComboBox.SelectedItem;
            if (sel != null)
            {
                string chosenText = sel switch
                {
                    ViewModels.MenuItem m => m.Name, // when parent list is shown
                    string s => s,            // when child list (actions) is shown
                    _ => sel.ToString()
                };

                // set the active TextBox text (updates binding)
                _activeTextBox.Text = chosenText;

                // update backing viewmodel property explicitly
                if (_activeIsParentColumn)
                {
                    _activeRow.SelectedParent = chosenText;
                    
                }
                else
                {
                    _activeRow.SelectedChild = chosenText;
                }
            }

            // close/hide popup
            SharedComboBox.IsDropDownOpen = false;
            SharedPopup.IsOpen = false;

            // clear selection so next open starts fresh
            SharedComboBox.SelectedItem = null;

            _activeTextBox = null;
            _activeRow = null;
        }
    }
}
```

## EnvYokutsukaukinoModel.cs
```csharp
using Fw.StaticMenu.DynamicMenuItem.ViewModels;
using System.ComponentModel.DataAnnotations;

namespace Fw.Models
{
    public class EnvYokutsukaukinoModel : BaseViewModel, IHasId
    {
        private long _id;
        private string _title;
        private string _spec;
        private string _akino1, _akino2;
        private string _bkino1, _bkino2;
        private string _ckino1, _ckino2;
        private string _dkino1, _dkino2;
        private string _ekino1, _ekino2;
        private string _fkino1, _fkino2;
        private string _gkino1, _gkino2;
        private string _hkino1, _hkino2;
        private string _ikino1, _ikino2;
        private string _jkino1, _jkino2;
        private string _kkino1, _kkino2;
        private string _lkino1, _lkino2;

        
        private int _deleteable;
        private bool _isChecked;
        public long Id { get => _id; set => SetProperty(ref _id, value); }
        public string Title { get => _title; set => SetProperty(ref _title, value); }
        [Required]
        public string Spec { get => _spec; set => SetProperty(ref _spec, value); }
        public string Akino1 { get => _akino1; set => SetProperty(ref _akino1, value); }
        public string Akino2 { get => _akino2; set => SetProperty(ref _akino2, value); }
        public string Bkino1 { get => _bkino1; set => SetProperty(ref _bkino1, value); }
        public string Bkino2 { get => _bkino2; set => SetProperty(ref _bkino2, value); }
        public string Ckino1 { get => _ckino1; set => SetProperty(ref _ckino1, value); }
        public string Ckino2 { get => _ckino2; set => SetProperty(ref _ckino2, value); }
        public string Dkino1 { get => _dkino1; set => SetProperty(ref _dkino1, value); }
        public string Dkino2 { get => _dkino2; set => SetProperty(ref _dkino2, value); }
        public string Ekino1 { get => _ekino1; set => SetProperty(ref _ekino1, value); }
        public string Ekino2 { get => _ekino2; set => SetProperty(ref _ekino2, value); }
        public string Fkino1 { get => _fkino1; set => SetProperty(ref _fkino1, value); }
        public string Fkino2 { get => _fkino2; set => SetProperty(ref _fkino2, value); }
        public string Gkino1 { get => _gkino1; set => SetProperty(ref _gkino1, value); }
        public string Gkino2 { get => _gkino2; set => SetProperty(ref _gkino2, value); }
        public string Hkino1 { get => _hkino1; set => SetProperty(ref _hkino1, value); }
        public string Hkino2 { get => _hkino2; set => SetProperty(ref _hkino2, value); }
        public string Ikino1 { get => _ikino1; set => SetProperty(ref _ikino1, value); }
        public string Ikino2 { get => _ikino2; set => SetProperty(ref _ikino2, value); }
        public string Jkino1 { get => _jkino1; set => SetProperty(ref _jkino1, value); }
        public string Jkino2 { get => _jkino2; set => SetProperty(ref _jkino2, value); }
        public string Kkino1 { get => _kkino1; set => SetProperty(ref _kkino1, value); }
        public string Kkino2 { get => _kkino2; set => SetProperty(ref _kkino2, value); }
        public string Lkino1 { get => _lkino1; set => SetProperty(ref _lkino1, value); }
        public string Lkino2 { get => _lkino2; set => SetProperty(ref _lkino2, value); }

        public bool IsChecked { get => _isChecked; set => SetProperty(ref _isChecked, value); }
        public int Deleteable { get => _deleteable; set => SetProperty(ref _deleteable, value); }
        public int IsEdited { get; set; }
        public DateTime LastModified { get; set; } = DateTime.Now.AddYears(-1);
    }
}

```

## EnvYokutsukaukinoViewmodel.cs
```csharp
using Fw.Helpers;
using Fw.Models;
using System.Collections.ObjectModel;
using System.ComponentModel;
using System.Diagnostics;
using System.Runtime.CompilerServices;
using System.Windows.Controls;

namespace Fw.StaticMenu.DynamicMenuItem.ViewModels
{
    public class MenuItem
    {
        public string Name { get; set; }
        public ObservableCollection<string> Actions { get; set; }
    }
    // MenuBinding used as DataContext for each row
    public class MenuBinding : System.ComponentModel.INotifyPropertyChanged
    {
        public string TargetLabel { get; set; }

        private string _selectedParent;
        public string SelectedParent
        {
            get => _selectedParent;
            set
            {
                if (_selectedParent != value)
                {
                    _selectedParent = value;
                    OnPropertyChanged(nameof(SelectedParent));
                    UpdateModel();
                }
            }
        }

        private string _selectedChild;
        public string SelectedChild
        {
            get => _selectedChild;
            set
            {
                if (_selectedChild != value)
                {
                    _selectedChild = value;
                    OnPropertyChanged(nameof(SelectedChild));
                    UpdateModel();
                }
            }
        }

        private void UpdateModel()
        {
            var updateFields = new Dictionary<string, object>
    {
        { "IsEdited", 1 },
        { "LastModified", DateTime.Now }
    };

            if (!string.IsNullOrEmpty(TargetLabel))
            {
                // Use a switch-like pattern
                switch (TargetLabel)
                {
                    case var s when s == "A":
                        updateFields["Akino1"] = SelectedParent;
                        updateFields["Akino2"] = SelectedChild;
                        break;
                    case var s when s == "B":
                        updateFields["Bkino1"] = SelectedParent;
                        updateFields["Bkino2"] = SelectedChild;
                        break;
                    case var s when s == "C":
                        updateFields["Ckino1"] = SelectedParent;
                        updateFields["Ckino2"] = SelectedChild;
                        break;
                    case var s when s == "D":
                        updateFields["Dkino1"] = SelectedParent;
                        updateFields["Dkino2"] = SelectedChild;
                        break;
                    case var s when s == "E":
                        updateFields["Ekino1"] = SelectedParent;
                        updateFields["Ekino2"] = SelectedChild;
                        break;
                    case var s when s == "F":
                        updateFields["Fkino1"] = SelectedParent;
                        updateFields["Fkino2"] = SelectedChild;
                        break;
                    case var s when s == "G":
                        updateFields["Gkino1"] = SelectedParent;
                        updateFields["Gkino2"] = SelectedChild;
                        break;
                    case var s when s == "H":
                        updateFields["Hkino1"] = SelectedParent;
                        updateFields["Hkino2"] = SelectedChild;
                        break;
                    case var s when s == "I":
                        updateFields["Ikino1"] = SelectedParent;
                        updateFields["Ikino2"] = SelectedChild;
                        break;
                    case var s when s == "J":
                        updateFields["Jkino1"] = SelectedParent;
                        updateFields["Jkino2"] = SelectedChild;
                        break;
                    case var s when s == "K":
                        updateFields["Kkino1"] = SelectedParent;
                        updateFields["Kkino2"] = SelectedChild;
                        break;
                    case var s when s == "L":
                        updateFields["Lkino1"] = SelectedParent;
                        updateFields["Lkino2"] = SelectedChild;
                        break;

                }
            }
            DbHelper.UpdateDatabaseWhereAsync<EnvYokutsukaukinoModel>(
                updateFields,
                new Dictionary<string, object> { ["Id"] = 1 }
            );
        }

        // Parent menus (collection of MenuItemData objects)
        public ObservableCollection<MenuItem> ParentMenus { get; set; }

        // Child items for this row (strings)
        public ObservableCollection<string> ChildItems { get; set; } = new ObservableCollection<string>();

        public event System.ComponentModel.PropertyChangedEventHandler PropertyChanged;
        private void OnPropertyChanged(string name) =>
            PropertyChanged?.Invoke(this, new System.ComponentModel.PropertyChangedEventArgs(name));
    }


    public class EnvYokutsukaukinoViewmodel
    {
        public ObservableCollection<MenuItem> MenuItems { get; set; }
        public ObservableCollection<MenuBinding> MouseSettings { get; set; }

        public EnvYokutsukaukinoViewmodel()
        {
            MenuItems = new ObservableCollection<MenuItem>
            {
                new MenuItem { Name = "ファイル", Actions = new ObservableCollection<string>{ "新規作成", "開く", "読込", "書出", "印刷", "終了" } },
                new MenuItem { Name = "編集", Actions = new ObservableCollection<string>{ "戻る", "進む", "切取り", "コピー", "貼り付け" } },
                new MenuItem { Name = "表示", Actions = new ObservableCollection<string>{ "全体を表示", "前の倍率", "選択面に垂直", "前", "上", "右", "後", "下", "左", "斜め上", "躯体の中から", "躯体の外から", "2D表示方向反転", "2Dガイド表示切替", "正射投影", "透視投影", "ウォークスルー", "キープラン", "構成ツリー", "プロパティ", "データ入力", "ステータスバー", "作業面一覧", "印刷用図一覧" } },
                new MenuItem { Name = "設定", Actions = new ObservableCollection<string>{ "環境設定", "読込", "書出（全社共通）", "書出（工事毎）", "書出（個人毎）" } },
                new MenuItem { Name = "ウィンドウ", Actions = new ObservableCollection<string>{ "3Dｳｨﾝﾄﾞｳ追加", "左右に並べる", "上下に並べる" } },
                new MenuItem { Name = "ヘルプ", Actions = new ObservableCollection<string>{ "ヘルプ" } },
                new MenuItem { Name = "基準用形状", Actions = new ObservableCollection<string>{ "点", "直線", "平面" } },
                new MenuItem { Name = "2D形状作成", Actions = new ObservableCollection<string>{ "直線", "複線", "矩形", "円・円弧", "文字", "寸法", "2線", "点", "ハッチ", "塗りつぶし", "連続編集" } },
                new MenuItem { Name = "2D形状編集", Actions = new ObservableCollection<string>{ "コーナー", "伸縮", "削除", "複写", "移動", "拡大縮小", "回転・反転", "頂点編集" } },
                new MenuItem { Name = "3D形状編集", Actions = new ObservableCollection<string>{ "コーナー", "上端調整", "伸縮", "くり抜き", "削除", "複写", "階複写", "移動", "拡大縮小", "回転・反転", "頂点編集" } },
                new MenuItem { Name = "基礎作成", Actions = new ObservableCollection<string>{ "基礎", "基礎柱", "基礎大梁", "基礎小梁", "基礎壁", "ピットスラブ", "土間スラブ", "スラブ段差", "スイープ", "回転", "ロフト", "型枠除外物" } },
                new MenuItem { Name = "躯体作成", Actions = new ObservableCollection<string>{ "柱", "大梁", "小梁", "壁", "スラブ", "スラブ段差", "開口", "スイープ", "回転", "ロフト", "型枠除外物" } },
                new MenuItem { Name = "打設・工区", Actions = new ObservableCollection<string>{ "打設", "工区" } },
                new MenuItem { Name = "スラブ工法", Actions = new ObservableCollection<string>{ "スラブ工法指定" } },
                new MenuItem { Name = "面木・目地棒", Actions = new ObservableCollection<string>{ "面木・目地棒" } },
                new MenuItem { Name = "枠種・断熱材", Actions = new ObservableCollection<string>{ "枠種", "断熱材", "杉板" } },
                new MenuItem { Name = "取合編集", Actions = new ObservableCollection<string>{ "表示", "追加", "変更", "削除" } },
                new MenuItem { Name = "作業面選択", Actions = new ObservableCollection<string>{ "面選択" } },
                new MenuItem { Name = "型枠・セパレータ", Actions = new ObservableCollection<string>{ "型枠配置", "セパレータ", "命名・変更" } },
                new MenuItem { Name = "鋼管・金物", Actions = new ObservableCollection<string>{ "鋼管", "金物" } },
                new MenuItem { Name = "支保工", Actions = new ObservableCollection<string>{ "AXビーム", "大引・根太・ﾊﾟｲﾌﾟｻﾎﾟｰﾄ" } },
                new MenuItem { Name = "躯体積算", Actions = new ObservableCollection<string>{ "躯体面積" } },
                new MenuItem { Name = "部材積算", Actions = new ObservableCollection<string>{ "部材数量" } },
                new MenuItem { Name = "印刷用図", Actions = new ObservableCollection<string>{ "型枠加工図", "鋼管図", "スラブ図", "根巻図", "部材配布図", "平面図・断面図" } }
            };

            // Create A–L bindings
            //MouseSettings = new ObservableCollection<MenuBinding>();
            //for (char c = 'A'; c <= 'L'; c++)
            //{
            //    MouseSettings.Add(new MenuBinding
            //    {
            //        TargetLabel = c.ToString(),
            //        ParentMenus = MenuItems
            //    });
            //}
        }
    }

}

```