## 📘 WPF DataGrid Validation Tutorial: `LengthMin` Must Be ≤ `LengthMax`

### 🎯 Goal

Implement **real-time validation** on a `DataGrid` with two numeric fields:
- `LengthMin`
- `LengthMax`

> If `LengthMin > LengthMax`, or `LengthMax < LengthMin`, show an error and **revert to the previous value**.

---

## 🔧 Step-by-Step Implementation

### ✅ 1. Define Backup Dictionaries

Use two dictionaries to remember the previous valid values before editing starts:

```csharp
private Dictionary<EnvKoukannokumiawaseModel, double> originalMinValues = new();
private Dictionary<EnvKoukannokumiawaseModel, double> originalMaxValues = new();
private bool _isValidatingCell = false; // Prevent recursive validation
```

---

### ✅ 2. Create and Set Custom Columns

Use a mix of `DataGridTemplateColumn` and `DataGridTextColumn`:
- `LengthMin` uses a template for more flexible control.
- `LengthMax` uses a standard text column.

Attach `CellEditEnding` and `PreparingCellForEdit`:

```csharp
TableControl.DataGrid.CellEditEnding += DataGrid_CellEditEnding;
TableControl.DataGrid.PreparingCellForEdit += DataGrid_PreparingCellForEdit;
```

---

### ✅ 3. Backup Values Before Editing

Store original values *before* the user edits:

```csharp
private void DataGrid_PreparingCellForEdit(object sender, DataGridPreparingCellForEditEventArgs e)
{
    if (e.Row.Item is EnvKoukannokumiawaseModel row)
    {
        if (e.Column.Header.ToString() == (string)Application.Current.Resources["str_nagasa_min"])
        {
            if (!originalMinValues.ContainsKey(row))
                originalMinValues[row] = row.LengthMin;
        }
        else if (e.Column.Header.ToString() == (string)Application.Current.Resources["str_nagasa_max"])
        {
            if (!originalMaxValues.ContainsKey(row))
                originalMaxValues[row] = row.LengthMax;
        }
    }
}
```

---

### ✅ 4. Validate and Revert in `CellEditEnding`

- Find the `TextBox` being edited.
- Try parsing the new value.
- If invalid, show a warning and revert using `Dispatcher`.

```csharp
if (header == "最小長さ" && newValue > row.LengthMax)
{
    isInvalid = true;
    errorMsg = "最小長さが最大長さを超えています。";
    _isValidatingCell = true;
    Dispatcher.BeginInvoke(new Action(() =>
    {
        row.LengthMin = originalMinValues[row];
        TableControl.DataGrid.CancelEdit(DataGridEditingUnit.Cell);
        _isValidatingCell = false;
    }), DispatcherPriority.Background);
}
```

(Repeat logic for `LengthMax < LengthMin`.)

---

### ✅ 5. Show Error Message

```csharp
if (isInvalid)
{
    MessageBox.Show(errorMsg, "入力エラー", MessageBoxButton.OK, MessageBoxImage.Warning);
    e.Cancel = true;
}
```

---

### ✅ 6. Cleanup

After each edit, remove the entry from the backup dictionaries to prevent stale data:

```csharp
originalMinValues.Remove(row);
originalMaxValues.Remove(row);
```

---

### ✅ 7. Utility: `FindVisualChild<T>`

Used to get `TextBox` from the visual tree if needed (especially with `DataGridTemplateColumn`):

```csharp
public static T FindVisualChild<T>(DependencyObject parent) where T : DependencyObject
{
    for (int i = 0; i < VisualTreeHelper.GetChildrenCount(parent); i++)
    {
        var child = VisualTreeHelper.GetChild(parent, i);
        if (child is T)
            return (T)child;

        var result = FindVisualChild<T>(child);
        if (result != null)
            return result;
    }
    return null;
}
```

---

## ✅ Final Benefits

✔ Prevents user from entering logically incorrect values  
✔ Reverts instantly to previous valid input  
✔ Displays clear error messages in Japanese  
✔ Works for both `TextColumn` and `TemplateColumn`  
✔ Preserves UX with async updates and visual feedback

---

## ✅ Full Code with **Extremely Detailed Comments**

```csharp
// Dictionary to store the original LengthMin values before any changes
private Dictionary<EnvKoukannokumiawaseModel, double> originalMinValues = new();

// Dictionary to store the original LengthMax values before any changes
private Dictionary<EnvKoukannokumiawaseModel, double> originalMaxValues = new();

// Flag to prevent recursion when validating cell edits
private bool _isValidatingCell = false;

// Method to set up the DataGrid columns
private void SetColumns()
{
    // Create a style that centers the text inside a TextBlock for cell content display
    Style centeredTextStyle = TemplateHelper.CreateCenteredStyle(typeof(TextBlock));

    // Create a style that centers the text inside a TextBox for editing mode in the cell
    Style centeredEditingTextStyle = TemplateHelper.CreateCenteredStyle(typeof(TextBox));

    // Define the columns for the DataGrid
    var columns = new List<DataGridColumn>
    {
        // First column - Id (hidden as it's just an identifier)
        new DataGridTextColumn
        {
            Header = "Id", // The header for the column is "Id"
            Binding = new Binding("Id") { Mode = BindingMode.OneWay }, // Binding to the Id property, OneWay since Id is not editable
            Visibility = Visibility.Collapsed // Make this column invisible as it's used for internal purposes only
        },
        
        // Second column - LengthMin (min length)
        new DataGridTemplateColumn
        {
            Header = (string)Application.Current.Resources["str_nagasa_min"], // Use a string resource for the header
            Width = 50, // Set a fixed width for this column
            CellTemplate = new DataTemplate
            {
                // Define the cell content template - just a TextBlock displaying LengthMin value
                VisualTree = CreateLengthMinTextBlock() 
            },
            CellEditingTemplate = new DataTemplate
            {
                // Define the editing template - a TextBox for user input
                VisualTree = CreateLengthMinEditableTextBox() 
            }
        },

        // Third column - LengthMax (max length)
        new DataGridTextColumn
        {
            Header = (string)Application.Current.Resources["str_nagasa_max"], // Use a string resource for the header
            Binding = new Binding("LengthMax") { Mode = BindingMode.TwoWay }, // Binding to the LengthMax property, TwoWay as it's editable
            Width = 50, // Set a fixed width for this column
            ElementStyle = centeredTextStyle, // Apply the centered text style for non-editing mode
            EditingElementStyle = centeredEditingTextStyle // Apply the centered text style for editing mode
        }
    };

    // Set the row height for the DataGrid
    TableControl.RowHeight = 60;

    // Disable the delete button (as per the current requirement)
    TableControl.NeedDeleteButton = false;

    // Apply the columns to the DataGrid
    TableControl.SetColumns(columns);
}

// Event handler to prepare for cell editing
// This is triggered before the user starts editing a cell
private void DataGrid_PreparingCellForEdit(object sender, DataGridPreparingCellForEditEventArgs e)
{
    // Check if the row being edited is of the type EnvKoukannokumiawaseModel
    if (e.Row.Item is EnvKoukannokumiawaseModel row)
    {
        // Check if the editing cell is in the LengthMin column
        if (e.Column.Header.ToString() == (string)Application.Current.Resources["str_nagasa_min"])
        {
            // If the original value for LengthMin has not been saved yet, save it
            if (!originalMinValues.ContainsKey(row))
                originalMinValues[row] = row.LengthMin; // Save the current value of LengthMin before editing starts
        }
        // Check if the editing cell is in the LengthMax column
        else if (e.Column.Header.ToString() == (string)Application.Current.Resources["str_nagasa_max"])
        {
            // If the original value for LengthMax has not been saved yet, save it
            if (!originalMaxValues.ContainsKey(row))
                originalMaxValues[row] = row.LengthMax; // Save the current value of LengthMax before editing starts
        }
    }
}

// Event handler triggered after a cell edit ends
// This validates the value entered by the user and ensures it meets certain conditions
public async void DataGrid_CellEditEnding(object sender, DataGridCellEditEndingEventArgs e)
{
    try
    {
        // Check if the selected item in the DataGrid is of type EnvKoukannokumiawaseModel
        if (TableControl.DataGrid.SelectedItem is not EnvKoukannokumiawaseModel selectedItem)
            return; // If not, return early as no valid item is selected

        // Prevent re-triggering validation logic while editing
        if (_isValidatingCell) return;

        // Ensure the row being edited is of type EnvKoukannokumiawaseModel
        if (e.Row.Item is EnvKoukannokumiawaseModel row)
        {
            // Get the header of the column being edited
            string header = e.Column.Header.ToString();

            // Attempt to get the TextBox element from the editing control
            TextBox tb = null;
            if (e.EditingElement is TextBox directTb)
            {
                tb = directTb; // If the direct editing element is a TextBox, use it
            }
            else
            {
                // Otherwise, find the TextBox inside the visual tree
                var parent = e.EditingElement ?? e.Column.GetCellContent(e.Row);
                tb = FindVisualChild<TextBox>(parent); // Find the TextBox inside the visual tree
            }

            // If no TextBox is found or the entered text is not a valid double, return
            if (tb == null || !double.TryParse(tb.Text, out double newValue))
                return;

            // Initialize flag for invalid input
            bool isInvalid = false;
            string errorMsg = string.Empty;

            // Handle validation for the LengthMin column
            if (header == (string)Application.Current.Resources["str_nagasa_min"])
            {
                // Check if the new value is greater than the max length (invalid scenario)
                if (newValue > row.LengthMax)
                {
                    isInvalid = true; // Mark as invalid
                    errorMsg = "Minimum length cannot be greater than maximum length."; // Set the error message
                    _isValidatingCell = true; // Set the flag to prevent recursion in validation logic

                    // Schedule a UI update to roll back the invalid value and show a message box
                    Dispatcher.BeginInvoke(new Action(() =>
                    {
                        row.LengthMin = originalMinValues[row]; // Roll back to the original value
                        TableControl.DataGrid.CancelEdit(DataGridEditingUnit.Cell); // Cancel the editing of this cell
                        _isValidatingCell = false; // Reset the validation flag
                    }), DispatcherPriority.Background);
                }
            }
            // Handle validation for the LengthMax column
            else if (header == (string)Application.Current.Resources["str_nagasa_max"])
            {
                // Check if the new value is less than the min length (invalid scenario)
                if (newValue < row.LengthMin)
                {
                    isInvalid = true; // Mark as invalid
                    errorMsg = "Maximum length cannot be less than minimum length."; // Set the error message
                    _isValidatingCell = true; // Set the flag to prevent recursion in validation logic

                    // Schedule a UI update to roll back the invalid value and show a message box
                    Dispatcher.BeginInvoke(new Action(() =>
                    {
                        row.LengthMax = originalMaxValues[row]; // Roll back to the original value
                        TableControl.DataGrid.CancelEdit(DataGridEditingUnit.Cell); // Cancel the editing of this cell
                        _isValidatingCell = false; // Reset the validation flag
                    }), DispatcherPriority.Background);
                }
            }

            // If invalid input was detected, show an error message and cancel the edit
            if (isInvalid)
            {
                MessageBox.Show(errorMsg, "Input Error", MessageBoxButton.OK, MessageBoxImage.Warning); // Show a warning message
                e.Cancel = true; // Cancel the cell edit to revert the changes
            }

            // After editing, remove the original values from the dictionary to clean up
            originalMinValues.Remove(row);
            originalMaxValues.Remove(row);
        }

        // Await any necessary UI updates or additional operations after the cell edit is completed
        await TableControl.TableControl_EditDataGridCell<EnvKoukannokumiawaseModel>(e);

        // Wait briefly before triggering UI updates (allows for smooth transition)
        await Task.Delay(500);

        // Update the canvas or any other part of the UI after validation
        UpdateCanvas();
    }
    catch (Exception ex)
    {
        // Handle any exceptions that occur during validation or cell edit
        MessageBox.Show($"An error occurred: {ex.Message}", "Error", MessageBoxButton.OK, MessageBoxImage.Error); // Show an error message
    }
}

// Helper method to find a specific visual child (like a TextBox) within the visual tree
public static T FindVisualChild<T>(DependencyObject parent) where T : DependencyObject
{
    // Iterate over all children of the parent element
    for (int i = 0; i < VisualTreeHelper.GetChildrenCount(parent); i++)
    {
        // Get the child element at the current index
        var child = VisualTreeHelper.GetChild(parent, i);

        // If the child is of the desired type, return it
        if (child is T)
        {
            return (T)child;
        }
        else
        {
            // Recursively check the child elements
            var foundChild = FindVisualChild<T>(child);
            if (foundChild != null)
                return foundChild;
        }
    }
    // If no matching child is found, return null
    return null;
}
```

---

### 💡 Key Sections Explained:

1. **Original Value Caching:**
   - We store the original values of `LengthMin` and `LengthMax` for each row in the dictionaries (`originalMinValues` and `originalMaxValues`). These values are used to restore the original values if an invalid edit is detected.

2. **Event Handlers:**
   - `DataGrid_PreparingCellForEdit`: This event is triggered before editing a cell, where we store the original value of the cell being edited (either `LengthMin` or `LengthMax`).
   - `DataGrid_CellEditEnding`: After the edit ends, we validate the entered value to ensure that the `LengthMin` is not greater than `LengthMax` and vice versa. If the condition fails, the edit is canceled, and the original value is restored.

3. **Validation Logic:**
   - For each edited cell, we validate the new value against the other value (e.g., `LengthMin <= LengthMax`). If the validation fails, we revert the cell's value and display an error message.

4. **TextBox Retrieval:**
   - We use a helper method `FindVisualChild` to find the `TextBox` inside the cell, since it's not directly accessible in some cases (e.g., when the cell is a template column).

5. **UI Update & Delay:**
   - After validation and possible cancellation, we delay the UI update briefly to allow for a smoother transition.

---

## More Concise version

```csharp
public async void DataGrid_CellEditEnding(object sender, DataGridCellEditEndingEventArgs e)
{
    try
    {
        // Check if the selected item is of the expected type
        if (TableControl.DataGrid.SelectedItem is not EnvKoukannokumiawaseModel selectedItem)
            return;

        if (_isValidatingCell) return; // 🔁 Prevent recursive validation loop

        if (e.Row.Item is EnvKoukannokumiawaseModel row)
        {
            string header = e.Column.Header.ToString();

            // Use visual tree to find the TextBox inside the editing element
            //TextBox tb = ObjectsHelper.FindVisualChild<TextBox>(e.EditingElement ?? e.Column.GetCellContent(e.Row));

            TextBox tb = null;

            // Try direct cast first (for TextColumn)
            if (e.EditingElement is TextBox directTb)
            {
                tb = directTb;
            }
            else
            {
                // Fallback: Search visually inside the editing element
                var parent = e.EditingElement ?? e.Column.GetCellContent(e.Row);
                tb = ObjectsHelper.FindVisualChild<TextBox>(parent);
            }

            if (tb == null || !double.TryParse(tb.Text, out double newValue))
                return;

            bool isInvalid = false;
           // string errorMsg = string.Empty;

            if (ValidateNagasaValue(header, row, newValue, out string errorMsg, out Action restoreAction))
            {
                _isValidatingCell = true;
                e.Cancel = true;

                Dispatcher.BeginInvoke(new Action(() =>
                {
                    restoreAction?.Invoke();
                    TableControl.DataGrid.CancelEdit(DataGridEditingUnit.Cell);
                    _isValidatingCell = false;
                }), DispatcherPriority.Background);

                MessageBox.Show(errorMsg, "入力エラー", MessageBoxButton.OK, MessageBoxImage.Warning);
                return;
            }

            // Clear the original value cache
            ClearCachedOriginalValues(row);
        }

        // Await the asynchronous update to the edited cell
        await TableControl.TableControl_EditDataGridCell<EnvKoukannokumiawaseModel>(e);

        // Add a 0.5 second delay to ensure changes are visually reflected before updating the canvas
        await Task.Delay(500);

        // Update the canvas after edit completion and delay
        UpdateCanvas();
    }
    catch (Exception ex)
    {
        ObjectsHelper.ShowErrorMessage(ex);
    }
}

private bool ValidateNagasaValue(
string header,
EnvKoukannokumiawaseModel row,
double newValue,
out string errorMsg,
out Action restoreAction)
{
    errorMsg = string.Empty;
    restoreAction = null;

    if (header == (string)Application.Current.Resources["str_nagasa_min"])
    {
        if (newValue > row.LengthMax)
        {
            errorMsg = "最小長さが最大長さを超えています。";
            restoreAction = () => row.LengthMin = originalMinValues[row];
            return true;
        }
    }
    else if (header == (string)Application.Current.Resources["str_nagasa_max"])
    {
        if (newValue < row.LengthMin)
        {
            errorMsg = "最大長さが最小長さより小さいです。";
            restoreAction = () => row.LengthMax = originalMaxValues[row];
            return true;
        }
    }

    return false;
}

private void ClearCachedOriginalValues(EnvKoukannokumiawaseModel row)
{
    originalMinValues.Remove(row);
    originalMaxValues.Remove(row);
}
```

---

# Final Version including the non integer checking

```csharp
public async void DataGrid_CellEditEnding(object sender, DataGridCellEditEndingEventArgs e)
{
    try
    {
        // Check if the selected item is of the expected type
        if (TableControl.DataGrid.SelectedItem is not EnvKoukannokumiawaseModel selectedItem)
            return;

        if (_isValidatingCell) return; // 🔁 Prevent recursive validation loop

        if (e.Row.Item is EnvKoukannokumiawaseModel row)
        {
            string header = e.Column.Header.ToString();

            // Use visual tree to find the TextBox inside the editing element
            //TextBox tb = ObjectsHelper.FindVisualChild<TextBox>(e.EditingElement ?? e.Column.GetCellContent(e.Row));

            TextBox tb = null;

            // Try direct cast first (for TextColumn)
            if (e.EditingElement is TextBox directTb)
            {
                tb = directTb;
            }
            else
            {
                // Fallback: Search visually inside the editing element
                var parent = e.EditingElement ?? e.Column.GetCellContent(e.Row);
                tb = ObjectsHelper.FindVisualChild<TextBox>(parent);
            }

            if (tb == null || !double.TryParse(tb.Text, out double newValue))
            {
                _isValidatingCell = true;
                e.Cancel = true;

                RestoreInvalidParseValue(header, row);

                MessageBox.Show("値は正の数である必要があります。", "入力エラー", MessageBoxButton.OK, MessageBoxImage.Warning);
                return;
            }

            if (ValidateNagasaValue(header, row, newValue, out string errorMsg, out Action restoreAction))
            {
                _isValidatingCell = true;
                e.Cancel = true;

                RestoreInvalidValidation(restoreAction);

                MessageBox.Show(errorMsg, "入力エラー", MessageBoxButton.OK, MessageBoxImage.Warning);
                return;
            }

            // Clear the original value cache
            ClearCachedOriginalValues(row);
        }

        // Await the asynchronous update to the edited cell
        await TableControl.TableControl_EditDataGridCell<EnvKoukannokumiawaseModel>(e);

        // Add a 0.5 second delay to ensure changes are visually reflected before updating the canvas
        await Task.Delay(500);

        // Update the canvas after edit completion and delay
        UpdateCanvas();
    }
    catch (Exception ex)
    {
        ObjectsHelper.ShowErrorMessage(ex);
    }
}
private void RestoreInvalidParseValue(string header, EnvKoukannokumiawaseModel row)
{
    string minHeader = (string)Application.Current.Resources["str_nagasa_min"];
    string maxHeader = (string)Application.Current.Resources["str_nagasa_max"];

    Dispatcher.BeginInvoke(new Action(() =>
    {
        if (header == minHeader) row.LengthMin = originalMinValues[row];
        if (header == maxHeader) row.LengthMax = originalMaxValues[row];
        TableControl.DataGrid.CancelEdit(DataGridEditingUnit.Cell);
        _isValidatingCell = false;
    }), DispatcherPriority.Background);
}
private void RestoreInvalidValidation(Action restoreAction)
{
    Dispatcher.BeginInvoke(new Action(() =>
    {
        restoreAction?.Invoke();
        TableControl.DataGrid.CancelEdit(DataGridEditingUnit.Cell);
        _isValidatingCell = false;
    }), DispatcherPriority.Background);
}
private bool ValidateNagasaValue(string header, EnvKoukannokumiawaseModel row, double newValue,
                         out string errorMsg, out Action restoreAction)
{
    string minHeader = (string)Application.Current.Resources["str_nagasa_min"];
    string maxHeader = (string)Application.Current.Resources["str_nagasa_max"];

    errorMsg = null;
    restoreAction = null;

    // Check for invalid values (NaN, Infinity, <= 0, or non-integer)
    bool IsInvalid(double val) => double.IsNaN(val) || double.IsInfinity(val) || val <= 0 || val % 1 != 0;

    if (IsInvalid(newValue) || IsInvalid((double)row.LengthMin) || IsInvalid((double)row.LengthMax))
    {
        errorMsg = "値は正の数である必要があります。";
        restoreAction = () => { }; // No restore needed here, just prevent the update
        return true;
    }

    if (header == minHeader && newValue > row.LengthMax)
    {
        errorMsg = "最小長さが最大長さを超えています。";
        restoreAction = () => row.LengthMin = originalMinValues[row];
        return true;
    }

    if (header == maxHeader && newValue < row.LengthMin)
    {
        errorMsg = "最大長さが最小長さより小さいです。";
        restoreAction = () => row.LengthMax = originalMaxValues[row];
        return true;
    }

    return false;
}
private void ClearCachedOriginalValues(EnvKoukannokumiawaseModel row)
{
    originalMinValues.Remove(row);
    originalMaxValues.Remove(row);
}
```

```csharp
public class LengthMinToReadOnlyConverter : IValueConverter
{
    public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
    {
        // ❌ Not editable when value is 0
        // ✅ Editable when value is NOT 0
        if (value is string stringValue && double.TryParse(stringValue, out double doubleValue))
        {
            // If value is "0", return true (read-only), otherwise return false (editable)
            return doubleValue == 0;
        }
        return true;
    }

    public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
    {
        throw new NotImplementedException();
    }
}
```

```csharp
using Fw.StaticMenu.DynamicMenuItem.ViewModels;
using System.ComponentModel.DataAnnotations;
using Fw.Data;
namespace Fw.Models
{
    public class EnvKoukannokumiawaseModel : BaseViewModel, IHasId
    {
        private long _id;
        private string? _title;
        private string _spec;
        private Blob _koukansingle, _koukandouble;
        private string _lengthmin, _lengthmax;
        private double _factor;

        [Key]
        public long Id { get => _id; set => SetProperty(ref _id, value); }
        public string? Title { get => _title; set => SetProperty(ref _title, value); }
        [Required]
        public string Spec { get => _spec; set => SetProperty(ref _spec, value); }
        public Blob KoukanSingle { get => _koukansingle; set => SetProperty(ref _koukansingle, value); }
        public Blob KoukanDouble { get => _koukandouble; set => SetProperty(ref _koukandouble, value); }

        public double? LengthMax
        {
            get => GetDoubleProperty(ref _lengthmax, nameof(LengthMax));
            set => SetDoubleProperty(ref _lengthmax, value, nameof(LengthMax));
        }
        public string LengthMaxText
        {
            get => GetTextProperty(ref _lengthmax, nameof(LengthMaxText));
            set => SetTextProperty(ref _lengthmax, value, nameof(LengthMaxText));
        }
        public double? LengthMin
        {
            get => GetDoubleProperty(ref _lengthmin, nameof(LengthMin));
            set => SetDoubleProperty(ref _lengthmin, value, nameof(LengthMin));
        }
        public string LengthMinText
        {
            get => GetTextProperty(ref _lengthmin, nameof(LengthMinText));
            set => SetTextProperty(ref _lengthmin, value, nameof(LengthMinText));
        }


        [Required]
        public double Factor { get => _factor; set => SetProperty(ref _factor, value); }

    }
}

```