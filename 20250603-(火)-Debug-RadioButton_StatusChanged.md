## Add isEdited and LastModified values on radioButton.IsChecked

- <strong>dataContext.IsEdited = 1;</strong>
- <strong>dataContext.LastModified = DateTime.UtcNow;</strong>

```csharp
rivate static void RadioButton_StatusChanged(object sender, RoutedEventArgs e, EnvViewModel<EnvKoukuModel> viewModel, DataGrid dataGrid)
        {
            var radioButton = sender as RadioButton;

            if (radioButton != null && radioButton.DataContext is EnvKoukuModel dataContext)
            {
                // Check if the radio button is checked or unchecked
                if (radioButton.IsChecked == true)
                {
                    // If the radio button is checked, set RadioValue to true
                    dataContext.RadioValue = true;
                    dataContext.IsEdited = 1;
                    dataContext.LastModified = DateTime.UtcNow;
                }
                else
                {
                    // If the radio button is unchecked, set RadioValue to false
                    dataContext.RadioValue = false;
                }

                // Commit the cell edit to ensure the updated value is applied to the DataGrid
                dataGrid.CommitEdit(DataGridEditingUnit.Row, true);

                // Get the updated list of items from the DataGrid's ItemsSource
                var items = dataGrid.ItemsSource as List<EnvKoukuModel>;

                if (items != null)
                {
                    viewModel.UpdateDatabaseEFAsync(items);
                }
            }
        }
```

### 🔍 What is `DataContext`?

In **WPF**, `DataContext` is a property that holds the **data object** that the UI element is bound to. It's a key part of WPF's **data binding system**.

---

### 🧠 In This Case:

* `radioButton.DataContext` means:

  > "What is the object that this `RadioButton` is bound to?"

* `is EnvKoukuModel dataContext` means:

  > "Try to cast that object to `EnvKoukuModel`. If successful, assign it to `dataContext`."

---

### 📦 Example in Practice:

Assume your `DataGrid` is bound to a `List<EnvKoukuModel>`:

```xaml
<DataGrid ItemsSource="{Binding KoukuList}">
    <DataGridTemplateColumn>
        <DataGridTemplateColumn.CellTemplate>
            <DataTemplate>
                <RadioButton IsChecked="{Binding RadioValue}" Checked="RadioButton_StatusChanged" />
            </DataTemplate>
        </DataGridTemplateColumn.CellTemplate>
    </DataGridTemplateColumn>
</DataGrid>
```

Each `RadioButton` inside the grid gets its `DataContext` **automatically set to the row object**, which is a single instance of `EnvKoukuModel`.

---

### ✅ So in summary:

* `dataContext` in your code is a single row of your `DataGrid`.
* It's of type `EnvKoukuModel`.
* It's accessed via `RadioButton.DataContext`.
* It allows you to directly **modify** the bound model when the radio button state changes.

