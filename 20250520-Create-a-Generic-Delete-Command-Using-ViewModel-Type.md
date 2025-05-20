## 🔍 Overview

In a WPF app where you have a shared `TableView` used by multiple screens (parents), you want to delete items from a dynamic list without hardcoding the data model like this:

```csharp
DeleteItem<EnvDannetsuzaiModel>(param); // ❌ No hardcoding
```

Instead, we let the **ViewModel tell us what type it uses**, and dynamically call the generic method using **reflection**.

---

## ✅ Goal

* ✅ Use `RelayCommand<object>` for delete.
* ✅ Dynamically determine model type from `viewModel`.
* ✅ Call the correct generic method: `DeleteItem<T>()`.
* ✅ Reuse `TableView` for different types like `EnvDannetsuzaiModel`, `EnvAxbimuModel`, etc.

---

## 🧱 Step 1: Setup `EnvViewModel<T>`

This class holds your model type generically.

```csharp
public class EnvViewModel<T> : BaseViewModel where T : class, IHasId, new()
{
    public Type ModelType { get; } = typeof(T);

    // Your logic for database, loading, deleting, etc.
    
    public async Task RemoveDataFromTempDatabaseAsync<T>(T selectedItem) where T : class, IHasId, new()
    {
            try
            {
                string columnName;
                object columnValue;

                // Determine key column: prefer IdTemp if exists, otherwise Id
                var idTempProp = typeof(T).GetProperty("IdTemp");
                var DeleteableProp = typeof(T).GetProperty("Deleteable");
                DeleteableProp.SetValue(selectedItem, -1);

                await DbHelper.UpdateDatabase(selectedItem, "temp_cad.db").ConfigureAwait(false);
            }
            catch (Exception ex)
            {
                MessageBox.Show($"SQLiteデータ削除中にエラーが発生しました: {ex.Message}", "削除エラー", MessageBoxButton.OK, MessageBoxImage.Error);
            }
    }
}
```

🔹 `ModelType` stores the `T` so we can use it later for reflection.

---

## 📄 Step 2: Setup `TableView.xaml.cs`

Your UI control that supports dynamic delete behavior.

### ✨ Full Example:

```csharp
public partial class TableView : UserControl
{
    public RelayCommand<object> DeleteCommand { get; private set; }
    private dynamic viewModel;
    private object deleteParameter;

    public TableView()
    {
        InitializeComponent();
        DataContext = this;

        // 🚀 Assign DeleteCommand to trigger DeleteItemDynamic
        DeleteCommand = new RelayCommand<object>(param => DeleteItemDynamic(param));
    }

    // 🧠 Called by the parent to pass title and view model
    public void InitializeTableControl(string title, dynamic vModel)
    {
        viewModel = vModel;
        TitleLabel.Content = title;
    }

    // 🧠 This uses reflection to dynamically call DeleteItem<T>()
    private void DeleteItemDynamic(object parameter)
    {

        if (viewModel == null)
        {
            deleteParameter = parameter;
            DeleteClicked?.Invoke(this, new RoutedEventArgs());
            return;
        }

        var modelType = viewModel.ModelType;

        var method = GetType()
            .GetMethod(nameof(DeleteItem), BindingFlags.NonPublic | BindingFlags.Instance)
            .MakeGenericMethod(modelType); // 👈 Inject generic type

        method.Invoke(this, new object[] { parameter });
    }

    // 🧹 This method performs the delete using the correct model type
    private async Task DeleteItem<potato>(object parameter) where potato : class
    {
        deleteParameter = parameter;
        DeleteClicked?.Invoke(this, new RoutedEventArgs());

        JsonItems.Visibility = Visibility.Collapsed;

        if (deleteParameter is potato selectedItem)
        {
            // Delete from JSON or Temp DB
            await viewModel.RemoveDataFromTempDatabaseAsync(selectedItem);
            BindDataGrid<potato>();
        }
    }

    // Optional: Reload DataGrid after delete
    private void BindDataGrid<T>() where T : class
    {
        // Reload logic (already exists in your app)
    }

    // Optional: Routed event
    public event RoutedEventHandler DeleteClicked;
}
```

---

## 🔌 Step 3: Hook It Up in the Parent

Suppose you are using this control in your `MainWindow` or another view.

```csharp
viewModel = new EnvViewModel<EnvDannetsuzaiModel>(title);
TableControl.InitializeTableControl(title, viewModel);
```

🔹 This passes the model type (`EnvDannetsuzaiModel`) to the `TableView`.

---

## 🧪 Step 4: Using the DeleteCommand in XAML

```xml
<Button Content="削除"
        Command="{Binding DeleteCommand}"
        CommandParameter="{Binding SelectedItem}" />
```

Make sure `SelectedItem` is the item you want to delete.

---

## 🧠 Why This Works

### 📌 The Magic:

```csharp
var method = GetType()
    .GetMethod(nameof(DeleteItem), ...)
    .MakeGenericMethod(modelType);
```

* `DeleteItem<T>()` is generic.
* We don’t know `T` at compile time.
* But `viewModel.ModelType` tells us `T` at runtime.
* So we use **reflection** to call the right method.

---

## 🧠 Visual Summary

```
[ Parent ViewModel<T> ]
        │  Passes Model Type
        ▼
[ TableView ]
        │
        ├─ DeleteCommand (RelayCommand<object>)
        ▼
  DeleteItemDynamic()
        │
        └─ uses Reflection ➜ calls DeleteItem<T>()
```

---

## 🎉 Result

Now your `TableView` works for **any model type** — without hardcoding — and can safely delete items based on type provided by the parent.

