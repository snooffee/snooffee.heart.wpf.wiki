### ✅ Goal:

Detect only **actual user interaction**, not automatic UI updates during initialization.

---

### ✅ Solution: Use `e.OriginalSource` and check `IsKeyboardFocusWithin` or `IsMouseOver`

Update your `RadioButton_StatusChanged` method to check if the change was triggered by the **user**, not the framework.

---

### ✅ Fixed Code:

```csharp
private static void RadioButton_StatusChanged(object sender, RoutedEventArgs e, EnvViewModel<EnvWakushuModel> viewModel, DataGrid dataGrid)
{
    var radioButton = sender as RadioButton;

    // This check ensures the event was caused by user interaction
    if (radioButton != null 
        && radioButton.DataContext is EnvWakushuModel dataContext
        && (radioButton.IsKeyboardFocusWithin || radioButton.IsMouseOver))
    {
        if (radioButton.IsChecked == true)
        {
            dataContext.RadioValue = true;
            dataContext.IsEdited = 1;
            dataContext.LastModified = DateTime.UtcNow;
        }
        else
        {
            dataContext.RadioValue = false;
        }

        dataGrid.CommitEdit(DataGridEditingUnit.Row, true);

        if (dataGrid.ItemsSource is List<EnvWakushuModel> items)
        {
            viewModel.UpdateDatabaseEFAsync(items);
        }
    }
}
```

---

### 🧠 Explanation:

* `IsKeyboardFocusWithin`: True if the element (or its child) has keyboard focus.
* `IsMouseOver`: True if the mouse is currently over the element.
* These conditions are only true when **user actively interacts** with the `RadioButton`, not during initial binding.

---

### ✅ Optional: Use a flag on the model

You can also add a `bool IsInitialized` flag to `EnvWakushuModel` and set it manually after loading. Then, in the event handler, skip the logic unless `IsInitialized == true`.

