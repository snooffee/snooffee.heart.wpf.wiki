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