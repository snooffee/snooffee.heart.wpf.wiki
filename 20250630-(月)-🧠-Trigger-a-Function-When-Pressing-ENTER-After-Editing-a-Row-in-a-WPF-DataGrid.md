## 🎯 Goal

When a user finishes editing a row and presses the `Enter` key, the app should:

* Commit the changes in the row.
* Trigger a custom method like `UpdateBeamDataAsync()`.

---

## ✅ Prerequisites

Make sure you have:

* A WPF `UserControl` or `Window` with a `DataGrid`.
* A view model or code-behind method like `UpdateBeamDataAsync()` you want to invoke.

---

## 🧱 Step-by-Step Implementation

---

### 🔹 Step 1: Declare a Custom Event for "Enter Key After Edit"

In your `TableControl` (or the control hosting the `DataGrid`):

```csharp
public event EventHandler<DataGridCellEditEndingEventArgs> UpdateDataAfterEnter;
```

> This allows external subscribers (e.g., your main view) to hook into the behavior when Enter is pressed.

---

### 🔹 Step 2: Attach `PreviewKeyDown` Event to the DataGrid

In your `TableControl_Loaded` method or constructor:

```csharp
private void TableTemplate_Loaded(object sender, RoutedEventArgs e)
{
    DataGrid.RowHeight = RowHeight;
    DataGrid.PreviewKeyDown += DataGrid_PreviewKeyDown;

    SetDataGridMaxHeight(); // Your existing method
}
```

---

### 🔹 Step 3: Implement the `DataGrid_PreviewKeyDown` Method

This method checks for the `Enter` key, commits the row, and raises the custom event.

```csharp
private void DataGrid_PreviewKeyDown(object sender, KeyEventArgs e)
{
    if (e.Key == Key.Delete)
    {
        // Prevent row deletion with Delete key
        e.Handled = true;
        return;
    }

    if (e.Key == Key.Enter)
    {
        var grid = sender as DataGrid;
        if (grid != null)
        {
            // Commit current cell and row edits
            grid.CommitEdit(DataGridEditingUnit.Cell, true);
            grid.CommitEdit(DataGridEditingUnit.Row, true);
        }

        // Fire the custom event
        UpdateDataAfterEnter?.Invoke(this, null);

        // Prevent default Enter behavior (e.g., moving focus)
        e.Handled = true;
    }
}
```

---

### 🔹 Step 4: Subscribe to the Event in Your Main View

In `EnvPanelView.xaml.cs` or wherever you use `TableControl`:

```csharp
public void SubscribeToEvents()
{
    TableControl.UpdateDataAfterEnter += async (s, e) => await UpdateBeamDataAsync();
}
```

> This ensures your function is called **only after** a user presses Enter and commits a row edit.

---

### 🔹 Step 5: Implement the Update Function

This can be your existing async function that updates the beam or another action:

```csharp
private async Task UpdateBeamDataAsync()
{
    if (TableControl.DataGrid.SelectedItem is EnvPanelModel selectedItem)
    {
        // Example: check if any required fields are empty
        bool hasEmptyValue = selectedItem.GetType()
            .GetProperties()
            .Where(p => p.PropertyType == typeof(double))
            .Any(p => (double)p.GetValue(selectedItem) == AppDbConfig.EmptyValue);

        if (hasEmptyValue)
        {
            Beam.Visibility = Visibility.Collapsed;
            return;
        }

        Beam.Visibility = Visibility.Visible;

        var beamCanvas = Beam.FindName("beamCanvas") as Canvas;
        beamCanvas?.Children.Clear();
        Beam.CreateBeam(selectedItem);
    }

    await Task.CompletedTask;
}
```

---

## 🧠 Key Concept: What is `DataGridCellEditEndingEventArgs`?

`DataGridCellEditEndingEventArgs` is a class that provides **event data** for the `CellEditEnding` event of a `DataGrid`.
It tells you:

| Property         | Description                                            |
| ---------------- | ------------------------------------------------------ |
| `Column`         | The column that is being edited.                       |
| `Row`            | The row that is being edited.                          |
| `EditingElement` | The actual UI element being edited (like a `TextBox`). |
| `EditAction`     | Tells whether the edit is being committed or canceled. |

Even though we aren't using it directly in this tutorial, we're setting up the event as `UpdateDataAfterEnter(EventHandler<DataGridCellEditEndingEventArgs>)` so that **if needed in the future**, we can pass info about the row or cell being edited.

---