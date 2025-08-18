## ✅ Where to call `EndInit()`

You need to call it **right after you load or create each model**, before assigning to `ItemsSource`.

In your code, you have two main points:

---

### 1. **When loading existing data**

Inside `LoadDataToTable`:

```csharp
public async Task LoadDataToTable()
{
    try
    {
        var TableData = await viewModel.LoadTableDataAsync(item => item.Spec == title && item.Deleteable != -1);

        // ✅ mark all models as initialized
        foreach (var model in TableData)
            model.EndInit();

        TableControl.DataGrid.ItemsSource = TableData;

        var TableData3 = await viewModel3.LoadTableDataAsync(item => item.Spec == title3 && item.Deleteable != -1);

        foreach (var model in TableData3)
            model.EndInit();

        TableControl3.DataGrid.ItemsSource = TableData3;
    }
    catch (Exception ex)
    {
        MessageBox.Show($"Error loading data to table: {ex.Message}", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
    }
}
```

---

## 2. **When adding a new item**

Inside `TableControl_AddNewClicked`:

```csharp
postAddAction: async (newItem) =>
{
    newItem.EndInit();   // ✅ allow property changed events for new items

    await viewModel.AddtoTempDatabase(new List<EnvTakasameyasuModel> { newItem });
    TableControl.LoadDataToTable();
    TableControl.AddButton.Visibility = Visibility.Visible;
}
```

---

## ⚡ Why this works

* When models are first created/loaded → `_isInitializing = true`.
* You populate properties like `Title`, `Spec`, `Dansu` → no PropertyChanged spam during load.
* You call `EndInit()` → now `_isInitializing = false`.
* From this point on, **any change via binding** (`TextBox` editing) will trigger `PropertyChanged` and your `UpdateTableData`.

---

✅ So the fix is:

* **Add `EndInit()` in `LoadDataToTable()`** after data is loaded.
* **Add `EndInit()` in `postAddAction`** for new items.

---
