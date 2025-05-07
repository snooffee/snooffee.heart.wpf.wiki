### Method **does fire**, but **some logic inside it doesn't fully run as expected after you added `e.Handled = true`**

This typically happens in WPF when:

* The focus or editing state inside the `DataGrid` has not committed yet.
* The current cell is still in edit mode, and its value hasn’t been updated in the bound object (i.e., the `Binding` hasn’t pushed the new value to your ViewModel/data object).

---

### ✅ Fix: Force cell edit to commit before calling your method

When you press `Enter`, WPF doesn’t automatically commit the current cell's value **if you suppress the default behavior with `e.Handled = true`**.

You can manually **commit the edit** just before firing your update logic:

```csharp
if (e.Key == Key.Enter)
{
    var grid = sender as DataGrid;
    if (grid != null)
    {
        grid.CommitEdit(DataGridEditingUnit.Cell, true);
        grid.CommitEdit(DataGridEditingUnit.Row, true);
    }

    UpdateBeamDataAfterEnter?.Invoke(this, null);
    e.Handled = true;
}
```

This ensures that:

* The edited value is committed to the data source.
* Your `UpdateBeamDataAfterEnter` method sees the **latest data**.
* The focus stays on the current cell or wherever you explicitly move it.

---

### 🔍 Optional Debug Tip:

Inside your event method, try logging or breakpointing the bound object’s values — you’ll likely notice that without `CommitEdit()`, you’re getting the **old** value before the edit.

---
