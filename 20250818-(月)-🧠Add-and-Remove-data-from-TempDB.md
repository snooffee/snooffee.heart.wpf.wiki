- `await viewModel2.AddtoTempDatabase(newItems);`
- `await viewModel2.RemoveDataFromTempDatabaseAsync(item);`

```csharp
public async Task UpdateTableDataAsync(int newCount, EnvTakasameyasuModel selectedItem)
{
    if (viewModelTable2.TableData2 == null || newCount == 0) return;

    var tableDataList = viewModelTable2.TableData2.Where(x => x.Deleteable != -1).ToList();

    int oldCount = tableDataList.Count;

    if (newCount > oldCount)
    {
        int toAdd = newCount - oldCount;
        var newItems = new List<EnvDansuModel>();

        for (int i = 0; i < toAdd; i++)
        {
            var newItem = new EnvDansuModel
            {
                GroupId = selectedItem.Id,
                Title = $"{tableDataList.Count + 1}{(string)Application.Current.Resources["str_Danme"]}",
                Spec = (string)Application.Current.Resources["str_Dansu"],
                Picchi = 0,
                Ruishin = 0,
                IsEdited = 1,
                LastModified = DateTime.Now.AddYears(-1),
                Deleteable = 0
            };
            newItem.EndInit();
            tableDataList.Add(newItem);
            newItems.Add(newItem);
        }

        // Save new rows to database
        await viewModel2.AddtoTempDatabase(newItems);
        tableDataList = tableDataList.OrderByDescending(x => x.Id).ToList();
    }
    else if (newCount < oldCount)
    {
        int toRemove = oldCount - newCount;
        var itemsToDelete = tableDataList
            .Where(x => x.GroupId == selectedItem.Id && x.Deleteable != -1)
            .OrderByDescending(x => x.Id)
            .Take(toRemove);

        foreach (var item in itemsToDelete)
        {
            item.Deleteable = -1;
            await viewModel2.RemoveDataFromTempDatabaseAsync(item);
        }
    }

    // Update original count
    selectedItem.OriginalDansu = newCount;

    // Save back and refresh DataGrid
    viewModelTable2.TableData2 = tableDataList;
    TableControl2.DataGrid.ItemsSource = null;
    TableControl2.DataGrid.ItemsSource = tableDataList.Where(x => x.Deleteable != -1).ToList();
}
```