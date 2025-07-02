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

