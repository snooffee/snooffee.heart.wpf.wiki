### Save changes directly to the SQLite DB:

```csharp
using Microsoft.EntityFrameworkCore;

public void HandleCellEditEnding<T>(
    DataGridCellEditEndingEventArgs e, 
    DataGrid editedDataGrid, 
    DataGrid otherDataGrid, 
    DataGrid other2DataGrid) 
    where T : class, IHasId, new()
{
    if (e.Row.Item is T editedItem)
    {
        string itemId = editedItem.Id.ToString();
        DateTime currentTime = DateTime.Now;

        // Avoid redundant updates if the item was recently edited
        if (lastEditTimes.TryGetValue(itemId, out DateTime lastEditTime) &&
            (currentTime - lastEditTime).TotalMilliseconds <= 100)
        {
            return; // Skip update if edited too soon
        }

        lastEditTimes[itemId] = currentTime;

        // Commit the cell edit to apply changes in the DataGrid
        editedDataGrid.CommitEdit(DataGridEditingUnit.Row, true);

        // Combine items from all DataGrids safely
        var combinedItems = new List<T>();
        combinedItems.AddRange((editedDataGrid.ItemsSource as List<T>) ?? new List<T>());
        combinedItems.AddRange((otherDataGrid?.ItemsSource as List<T>) ?? new List<T>());
        combinedItems.AddRange((other2DataGrid?.ItemsSource as List<T>) ?? new List<T>());

        if (combinedItems.Any())
        {
            // Update the database instead of JSON file
            UpdateDatabase(combinedItems).ConfigureAwait(false);
        }
    }
}

private async Task UpdateDatabase<T>(IEnumerable<T> items) where T : class, IHasId, new()
{
    try
    {
        using var dbContext = new AppDbContext(); // Use your actual DB context constructor here

        foreach (var item in items)
        {
            var existingEntity = await dbContext.Set<T>().FindAsync(item.Id);
            if (existingEntity != null)
            {
                // Update each property except Id
                dbContext.Entry(existingEntity).CurrentValues.SetValues(item);
            }
            else
            {
                // New entity, add it
                await dbContext.Set<T>().AddAsync(item);
            }
        }

        await dbContext.SaveChangesAsync();
    }
    catch (Exception ex)
    {
        // Handle or log exception properly
        MessageBox.Show($"Error updating database: {ex.Message}", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
    }
}
```

---

### Explanation (Simple):

* When a cell edit ends, we collect all items from the three DataGrids.
* We then check each item in the database:

  * If it exists, update the record.
  * If not, add it as a new record.
* Finally, save all changes to the database asynchronously.

---

### Notes:

* Replace `new AppDbContext()` with your actual constructor that takes `dbKey` or config.
* The `UpdateDatabase` method is `async`, but your event handler is not. You can call it with `.ConfigureAwait(false)` or change the event handler to async if possible.
* The `IHasId` interface should look like:

```csharp
public interface IHasId
{
    int Id { get; set; }
}
```

