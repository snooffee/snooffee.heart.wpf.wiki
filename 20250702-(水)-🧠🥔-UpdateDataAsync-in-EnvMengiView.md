The method `UpdateDataAsync` is used to:

1. Validate selected row values (skip if incomplete).
2. Dynamically update the side panel (`JsonItems`) and bind selected item data to canvas TextBoxes.
3. Show/hide `Dim2`, `Dim3` fields depending on `ComboBox` value.

---

## 🔍 Step-by-step breakdown of `UpdateDataAsync`

```csharp
private async Task UpdateDataAsync()
{
    // Get the currently selected row from the DataGrid
    if (TableControl.DataGrid.SelectedItem is EnvMengiModel selectedItem)
    {
        // ---------------------------------------------
        // Step 1: Check if any required Dim values are still empty
        // ---------------------------------------------
        bool hasEmptyValue = selectedItem.GetType()
            .GetProperties()
            .Where(p =>
            {
                // Only look at double/double? type properties
                bool isDoubleType = p.PropertyType == typeof(double) || p.PropertyType == typeof(double?);

                // If this is Dim2 or Dim3 AND current ComboValue says they are not needed
                if ((p.Name == "Dim2" || p.Name == "Dim3") &&
                    (
                        selectedItem.ComboValue == (string)Application.Current.Resources["str_sikaku"] ||
                        selectedItem.ComboValue == (string)Application.Current.Resources["str_sankaku"] ||
                        selectedItem.ComboValue == (string)Application.Current.Resources["str_rmengi"]
                    ))
                {
                    return false; // Don't validate these columns
                }

                return isDoubleType;
            })
            .Any(p =>
            {
                // Get property value and compare to EmptyValue
                var value = p.GetValue(selectedItem) as double?;
                return value.HasValue && value.Value == AppDbConfig.EmptyValue;
            });

        // If any required value is still empty → hide JSON items and return early
        if (hasEmptyValue)
        {
            TableControl.JsonItems.Visibility = Visibility.Collapsed;
            return;
        }

        // ---------------------------------------------
        // Step 2: Store selected ComboBox value globally (if needed elsewhere)
        // ---------------------------------------------
        TemplateHelper.comboBoxValue = selectedItem.ComboValue;

        // ---------------------------------------------
        // Step 3: Show the right panel and set title
        // ---------------------------------------------
        TableControl.JsonItems.Visibility = Visibility.Visible;
        TableControl.ImageTitle.Content = selectedItem.Title?.ToString();

        // ---------------------------------------------
        // Step 4: Bind the selected row to the Dim textboxes in the canvas
        // This lets the canvas auto-update when row is edited
        // ---------------------------------------------
        Dim1TextBox.DataContext = selectedItem;
        Dim2TextBox.DataContext = selectedItem;
        Dim3TextBox.DataContext = selectedItem;

        // ---------------------------------------------
        // Step 5: Track this row’s ID for batch update tracking
        // ---------------------------------------------
        TableControl.editedRowIds.Add(selectedItem.Id.ToString());

        // ---------------------------------------------
        // Step 6: Show the correct image and hide/show textboxes
        // based on the ComboBox (i.e. 型枠断面形状種類)
        // ---------------------------------------------
        HandleSelectionChange(selectedItem.ComboValue);
    }
}
```

---

## 📋 `HandleSelectionChange(string selectedValue)` Summary

This method is called by `UpdateDataAsync` to:

* Show a different preview image for each `ComboValue`.
* Change the position of `Dim1TextBox`.
* Hide `Dim2TextBox` and `Dim3TextBox` if not relevant.

```csharp
private void HandleSelectionChange(string selectedValue)
{
    // Load the correct image file for the selected shape
    var imageMapping = GetImageMapping();
    if (imageMapping.TryGetValue(selectedValue, out string imageFilename))
    {
        TableControl.Image.Source = new BitmapImage(new Uri(ObjectsHelper.baseUri, imageFilename));
    }

    // Default visibility: all boxes are visible
    Dim2TextBox.Visibility = Visibility.Visible;
    Dim3TextBox.Visibility = Visibility.Visible;
    SetDim1TextBoxPosition(390, 261); // Default position

    // Override visibility/position if selected shape matches
    switch (selectedValue)
    {
        case var value when value == (string)Application.Current.Resources["str_sikaku"]:
            Dim2TextBox.Visibility = Visibility.Collapsed;
            Dim3TextBox.Visibility = Visibility.Collapsed;
            break;

        case var value when value == (string)Application.Current.Resources["str_sankaku"]:
            Dim2TextBox.Visibility = Visibility.Collapsed;
            Dim3TextBox.Visibility = Visibility.Collapsed;
            SetDim1TextBoxPosition(430.0, 130.0);
            break;

        case var value when value == (string)Application.Current.Resources["str_rmengi"]:
            Dim2TextBox.Visibility = Visibility.Collapsed;
            Dim3TextBox.Visibility = Visibility.Collapsed;
            SetDim1TextBoxPosition(400.0, 150.0);
            break;
    }
}
```

---

## 🧱 How `SetColumns()` Helps

The `SetColumns()` method defines your DataGrid structure:

* It includes ComboBox columns that allow selection of different shape types (e.g., 四角, 三角, R面木).
* When ComboBox is changed, it triggers the `ComboBox_SelectionChanged`, which calls `UpdateDataAsync()` again — a full refresh loop.

```csharp
EditingElementStyle = TemplateHelper.CreateComboBoxEditingElementStyle(ComboBox_SelectionChanged)
```

So when the user changes the shape in the grid:

* `ComboBox_SelectionChanged` → updates ComboValue and triggers `UpdateDataAsync`
* `UpdateDataAsync` updates preview + canvas textboxes accordingly

---

## 📦 Canvas TextBox Setup: `ConfigureCanvas()`

These TextBoxes (Dim1, Dim2, Dim3) are created dynamically and reused:

* Bound to the selected row's properties
* Updated when `UpdateDataAsync` changes the `DataContext`

```csharp
Dim1TextBox.DataContext = selectedItem;
```

You don’t need to re-bind manually after each text change — WPF binding takes care of that!

---

## 🧠 Summary of the Flow

```plaintext
1. User selects or edits a row in the DataGrid
2. → triggers UpdateDataAsync()

3. UpdateDataAsync:
    ✔ Validates data (Empty check)
    ✔ Sets up JSON display
    ✔ Binds TextBoxes to selected row
    ✔ Tracks the row for saving
    ✔ Calls HandleSelectionChange

4. HandleSelectionChange:
    ✔ Shows appropriate preview image
    ✔ Adjusts TextBox visibility and position
```

---

## ✅ Best Practices Followed

* ✅ Uses WPF `Binding` for dynamic UI updates
* ✅ Follows MVVM: viewModel updates handled separately
* ✅ Canvas-based `TextBox` UI is reused, not recreated
* ✅ ComboBox → triggers UI reaction via `UpdateDataAsync`
* ✅ Uses `AppDbConfig.EmptyValue` as clear marker for validation

---

# FULL CODE
```csharp
using Fw.Data;
using Fw.Helpers;
using Fw.Models;
using Fw.StaticMenu.DynamicMenuItem.ViewModels;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Data;
using System.Windows.Input;
using System.Windows.Media.Imaging;
using Application = System.Windows.Application;
using Binding = System.Windows.Data.Binding;
using ComboBox = System.Windows.Controls.ComboBox;
using HorizontalAlignment = System.Windows.HorizontalAlignment;
using MessageBox = System.Windows.MessageBox;
using TextBox = System.Windows.Controls.TextBox;
namespace Fw.StaticMenu.DynamicMenuItem.Views
{
    public partial class EnvMengiView : System.Windows.Controls.UserControl, ITableView
    {
        private EnvViewModel<EnvMengiModel> viewModel;
        TextBox Dim1TextBox,Dim2TextBox,Dim3TextBox;
        public EnvMengiView(string title)
        {
            InitializeComponent();
            Loaded += async (_, __) =>
            {
                try
                {
                    #region 1. Initialize ViewModel and Set DataContext
                    viewModel = new EnvViewModel<EnvMengiModel>(title);
                    DataContext = viewModel;
                    #endregion

                    #region 2. Initialize TableControl
                    TableControl.InitializeTableControl(title, viewModel);
                    #endregion

                    #region 3. Set the columns for the DataGrid
                    SetColumns();
                    #endregion

                    #region 4. Subscribe to events
                    SubscribeToEvents();
                    #endregion

                    #region 5. Configure the canvas
                    ConfigureCanvas();
                    #endregion

                    #region 6. Load data to table 
                    await TableControl.LoadDataToTable();
                    #endregion
                }
                catch (Exception ex)
                {
                    MessageBox.Show($"初期化中にエラーが発生しました: {ex.Message}", "エラー", MessageBoxButton.OK, MessageBoxImage.Error);
                }
            };
        }
        #region 3. Set the columns for the DataGrid
        public void SetColumns()
        {
            try
            {
                // Define shared styles for centered alignment
                var centeredTextStyle = new Style(typeof(TextBlock))
                {
                    Setters =
                {
                    new Setter(TextBlock.VerticalAlignmentProperty, VerticalAlignment.Center),
                    new Setter(TextBlock.HorizontalAlignmentProperty, HorizontalAlignment.Center)
                }
                };

                var centeredEditingTextStyle = new Style(typeof(TextBox))
                {
                    Setters =
                    {
                        new Setter(TextBox.VerticalContentAlignmentProperty, VerticalAlignment.Center),
                        new Setter(TextBox.HorizontalContentAlignmentProperty, HorizontalAlignment.Center)
                    }
                };
                var zeroConverter = new ZeroToEmptyStringConverter();
                var columns = new List<DataGridColumn>
                {
                    new DataGridTextColumn
                    {
                        Header = "Id",
                        Binding = new Binding("Id") { Mode = BindingMode.OneWay },
                        Visibility = Visibility.Collapsed
                    },
                    new DataGridTextColumn
                    {
                        Header = (string)Application.Current.Resources["str_koshou"],
                        Binding = new Binding("Title") { Mode = BindingMode.TwoWay },
                        Width = new DataGridLength(1, DataGridLengthUnitType.Star),
                        ElementStyle = centeredTextStyle,
                        EditingElementStyle = centeredEditingTextStyle
                    },
                    new DataGridComboBoxColumn
                    {
                        Header = (string)Application.Current.Resources["str_danmenkeijyousyurui"],
                        ItemsSource = new List<string> {
                            (string)Application.Current.Resources["str_katatepa"],
                            (string)Application.Current.Resources["str_ryotepa"],
                            (string)Application.Current.Resources["str_sikaku"],
                            (string)Application.Current.Resources["str_sankaku"],
                            (string)Application.Current.Resources["str_rmengi"],
                        },
                        SelectedItemBinding = new Binding("ComboValue") { Mode = BindingMode.TwoWay },
                        Width = new DataGridLength(1, DataGridLengthUnitType.Star),
                        ElementStyle = Application.Current.FindResource("ComboBoxStyle") as Style,
                        //EditingElementStyle = Application.Current.FindResource("ComboBoxEditableStyle") as Style
                        EditingElementStyle = TemplateHelper.CreateComboBoxEditingElementStyle(ComboBox_SelectionChanged) // Add a custom style with the event
                    },
                    new DataGridTemplateColumn
                    {
                        Header = (string)Application.Current.Resources["str_sunpou1"],
                        Width = new DataGridLength(1, DataGridLengthUnitType.Star),
                        CellTemplate = TemplateHelper.CreateTextBlockTemplate("Dim1", zeroConverter),
                        CellEditingTemplate = TemplateHelper.CreateValidatedTextBoxTemplate("Dim1", null, zeroConverter)
                    },
                    new DataGridTemplateColumn
                    {
                        Header = (string)Application.Current.Resources["str_sunpou2"],
                        Width = new DataGridLength(1, DataGridLengthUnitType.Star),
                        CellTemplate = TemplateHelper.CreateCellTemplate("Dim2", specialBindingProperty: true, resources: TableControl.Resources, zeroConverter),
                        CellEditingTemplate = TemplateHelper.CreateValidatedTextBoxTemplate("Dim2", null, zeroConverter)
                    },
                    new DataGridTemplateColumn
                    {
                        Header = (string)Application.Current.Resources["str_sunpou3"],
                        Width = new DataGridLength(1, DataGridLengthUnitType.Star),
                        CellTemplate = TemplateHelper.CreateCellTemplate("Dim3", specialBindingProperty: true, resources: TableControl.Resources, zeroConverter),
                        CellEditingTemplate = TemplateHelper.CreateValidatedTextBoxTemplate("Dim3", null, zeroConverter)
                    }
                };
                //TableControl.Resources["specialBindingProperty"] = (string)Application.Current.Resources["str_sikaku"];
                TableControl.Resources["specialBindingProperty"] = new List<string>
                {
                    (string)Application.Current.Resources["str_sikaku"],
                    (string)Application.Current.Resources["str_sankaku"],
                    (string)Application.Current.Resources["str_rmengi"]
                };

                TableControl.SetColumns(columns);

            }
            catch (Exception ex)
            {
                MessageBox.Show($"Error setting columns: {ex.Message}", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
            }
        }
        private async void ComboBox_SelectionChanged(object sender, SelectionChangedEventArgs e)
        {
            var comboBox = sender as ComboBox;

            if (comboBox?.SelectedItem is string selectedValue)
            {
                // Update ComboValue in the data context
                if (comboBox.DataContext is EnvMengiModel dataContext)
                {
                    dataContext.ComboValue = selectedValue;
                }

                TemplateHelper.comboBoxValue = selectedValue;

                
                await UpdateDataAsync();
            }
        }
        private Dictionary<string, string> GetImageMapping()
        {
            return new Dictionary<string, string>
            {
                { (string)Application.Current.Resources["str_katatepa"], "katatepa.png" },
                { (string)Application.Current.Resources["str_ryotepa"], "ryotepa.png" },
                { (string)Application.Current.Resources["str_sankaku"], "sankaku.png" },
                { (string)Application.Current.Resources["str_rmengi"], "rmengi.png" },
                { (string)Application.Current.Resources["str_sikaku"], "sikaku.png" },
            };
        }
        private void HandleSelectionChange(string selectedValue)
        {
            var imageMapping = GetImageMapping();

            // Check if the selected value has an associated image
            if (imageMapping.TryGetValue(selectedValue, out string imageFilename))
            {
                TableControl.Image.Source = new BitmapImage(new Uri(ObjectsHelper.baseUri, imageFilename));
            }

            // Handle Dim2TextBox and Dim3TextBox visibility and position
            Dim2TextBox.Visibility = Visibility.Visible;
            Dim3TextBox.Visibility = Visibility.Visible;
            SetDim1TextBoxPosition(390, 261); // Default position

            // Adjust Dim3TextBox settings based on specific values
            switch (selectedValue)
            {
                case var value when value == (string)Application.Current.Resources["str_sikaku"]:
                    Dim2TextBox.Visibility = Visibility.Collapsed;
                    Dim3TextBox.Visibility = Visibility.Collapsed;
                    break;

                case var value when value == (string)Application.Current.Resources["str_sankaku"]:
                    Dim2TextBox.Visibility = Visibility.Collapsed;
                    Dim3TextBox.Visibility = Visibility.Collapsed;
                    SetDim1TextBoxPosition(430.0, 130.0);
                    break;

                case var value when value == (string)Application.Current.Resources["str_rmengi"]:
                    Dim2TextBox.Visibility = Visibility.Collapsed;
                    Dim3TextBox.Visibility = Visibility.Collapsed;
                    SetDim1TextBoxPosition(400.0, 150.0);
                    break;
            }
        }
        #endregion
        #region 4. Subscribe to events
        public void SubscribeToEvents()
        {
            TableControl.AddNewClicked += TableControl_AddNewClicked;
            TableControl.DataGridMouseLeftButtonUp += async (s, e) => await TableControl_DataGridMouseLeftButtonUp(s, e);
            TableControl.UpdateDataAfterEnter += async (s, e) => await UpdateDataAsync();
        }

        private async Task UpdateDataAsync()
        {
            if (TableControl.DataGrid.SelectedItem is EnvMengiModel selectedItem)
            {
                bool hasEmptyValue = selectedItem.GetType()
                    .GetProperties()
                    .Where(p =>
                    {
                        // Only check double or nullable double properties
                        bool isDoubleType = p.PropertyType == typeof(double) || p.PropertyType == typeof(double?);

                        // Exclude Dim2 and Dim3 if ComboValue is one of the excluded types
                        if ((p.Name == "Dim2" || p.Name == "Dim3") &&
                            (
                                selectedItem.ComboValue == (string)Application.Current.Resources["str_sikaku"] ||
                                selectedItem.ComboValue == (string)Application.Current.Resources["str_sankaku"] ||
                                selectedItem.ComboValue == (string)Application.Current.Resources["str_rmengi"]
                            ))
                        {
                            return false; // Skip checking this property
                        }

                        return isDoubleType;
                    })
                    .Any(p =>
                    {
                        var value = p.GetValue(selectedItem) as double?;
                        return value.HasValue && value.Value == AppDbConfig.EmptyValue;
                    });

                if (hasEmptyValue)
                {
                    TableControl.JsonItems.Visibility = Visibility.Collapsed;
                    return;
                }

                // Store selected ComboValue
                TemplateHelper.comboBoxValue = selectedItem.ComboValue;

                // Show the data area and set title
                TableControl.JsonItems.Visibility = Visibility.Visible;
                TableControl.ImageTitle.Content = selectedItem.Title?.ToString();

                // Set DataContext for binding
                Dim1TextBox.DataContext = selectedItem;
                Dim2TextBox.DataContext = selectedItem;
                Dim3TextBox.DataContext = selectedItem;

                // Track edited row
                TableControl.editedRowIds.Add(selectedItem.Id.ToString());

                // Trigger image/logic update
                HandleSelectionChange(selectedItem.ComboValue);
            }
        }

        public async Task TableControl_DataGridMouseLeftButtonUp(object sender, MouseButtonEventArgs e)
        {
            await UpdateDataAsync();
        }
        public async void TableControl_AddNewClicked(object sender, RoutedEventArgs e)
        {
            TableControl.AddButton.Visibility = Visibility.Collapsed;
            if (TableControl.DataGrid.ItemsSource is List<EnvMengiModel> targetItems)
            {
                await ItemAddHelper.AddNewItemAsync(
                    itemList: targetItems,
                    createItemFunc: (nextNumber) => new EnvMengiModel
                    {
                        Title = TableControl.TitleLabel.Content.ToString() + nextNumber,
                        Spec = TableControl.TitleLabel.Content.ToString(),
                        ComboValue = (string)Application.Current.Resources["str_katatepa"],
                        Dim1 = AppDbConfig.EmptyValue,
                        Dim2 = AppDbConfig.EmptyValue,
                        Dim3 = AppDbConfig.EmptyValue,
                        Deleteable = 1
                    },
                    getTitleFunc: (item) => item.Title,
                    getBaseTitleFunc: () => TableControl.TitleLabel.Content.ToString(),
                    postAddAction: async (newItem) =>
                    {
                        await viewModel.AddtoTempDatabase(new List<EnvMengiModel> { newItem });
                        TableControl.LoadDataToTable();
                        TableControl.AddButton.Visibility = Visibility.Visible;
                    }
                );
            }
        }
        
        private void SetDim1TextBoxPosition(double left, double top)
        {
            Dim1TextBox.SetValue(Canvas.LeftProperty, left);
            Dim1TextBox.SetValue(Canvas.TopProperty, top);
        }

        #endregion
        #region 5. Configure the canvas
        private void ConfigureCanvas()
        {
            try
            {
                Canvas canvas = new Canvas();

                var textBoxSettings = new (string Name, string Binding, double Left, double Top)[]
                {
                    ("Dim1","Dim1", 390, 261),
                    ("Dim2","Dim2", 200, 153),
                    ("Dim3","Dim3", 360, 40) // the position was set at SetDim3TextBoxPosition(360.0, 40.0);
                };

                foreach (var (name, bind, left, top) in textBoxSettings)
                {
                    TextBox textBox = TableControl.CreateTextBox(bind, left, top);
                    textBox.TextChanged += async (s, e) => await TextBox_TextChanged(s, e);

                    AssignTextBoxByName(name, textBox);
                    canvas.Children.Add(textBox);
                }

                TableControl.CanvasContents = canvas;
            }
            catch (Exception ex)
            {
                MessageBox.Show($"Error configuring the canvas: {ex.Message}", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
            }
        }
        private void AssignTextBoxByName(string name, TextBox textBox)
        {
            switch (name)
            {
                case "Dim1": Dim1TextBox = textBox; break;
                case "Dim2": Dim2TextBox = textBox; break;
                case "Dim3": Dim3TextBox = textBox; break;
            }
        }
        private async Task TextBox_TextChanged(object sender, TextChangedEventArgs e)
        {
            if (sender is TextBox textBox)
            {
                var items = TableControl.DataGrid.ItemsSource as List<EnvMengiModel>;
                await TextBoxHelper.HandleTextChanged(textBox, items, viewModel.UpdateDatabaseEFAsync, null);
            }
        }
        #endregion

    }
}
```
