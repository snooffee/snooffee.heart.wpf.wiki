## 📚 Goal of this Lesson

You will learn how to:

✅ Detect when a user selects a special ComboBox value (`四角` = "sikaku")
✅ Temporarily **save** current `Dim1`, `Dim2`, `Dim3`
✅ Replace `Dim2`, `Dim3` with a default (empty) value
✅ When user picks a different ComboBox value, **restore** the saved values
✅ Do it **without** changing the model

---

## 🧱 Scenario

You have a DataGrid filled with rows of a class `EnvMengiModel`, which contains:

* `Dim1` (double)
* `Dim2` (double)
* `Dim3` (double)
* `ComboValue` (string from ComboBox)

When the ComboBox is changed to "四角", you want to:

* 💾 Save the current values of `Dim1`, `Dim2`, `Dim3`
* ❌ Replace `Dim3` with `AppDbConfig.EmptyValue`
* 🔄 Set `Dim2 = Dim1`

And when the user switches to anything **other than 四角**:

* 🔁 Restore `Dim2`, `Dim3` back to their saved values

---

## 📦 1. Setup the Model

No changes needed in your model!

```csharp
public class EnvMengiModel
{
    public string Title { get; set; }
    public string Spec { get; set; }
    public string ComboValue { get; set; }

    public double Dim1 { get; set; }
    public double Dim2 { get; set; }
    public double Dim3 { get; set; }

    public int Deleteable { get; set; }
    public string Id { get; set; }
}
```

---

## 🧠 2. Create Private Backup Fields

In your code-behind file (example: `DialogEnvSetup_Kutai.xaml.cs`), add:

```csharp
// Backup variables for Dim values
private double? _dim1, _dim2, _dim3;
```

---

## 🎛️ 3. ComboBox SelectionChanged Logic

```csharp
private async void ComboBox_SelectionChanged(object sender, SelectionChangedEventArgs e)
{
    var comboBox = sender as ComboBox;

    if (comboBox?.SelectedItem is string selectedValue)
    {
        if (comboBox.DataContext is EnvMengiModel dataContext)
        {
            dataContext.ComboValue = selectedValue;
        }

        TemplateHelper.comboBoxValue = selectedValue;
        await UpdateDataAsync();
    }
}
```

---

## 🔄 4. Smart Update Logic with Backup/Restore

Here is the core logic that **stores and restores the `Dim` values**:

```csharp
private async Task UpdateDataAsync()
{
    if (TableControl.DataGrid.SelectedItem is EnvMengiModel selectedItem)
    {
        var str_sikaku = (string)Application.Current.Resources["str_sikaku"];

        if (selectedItem.ComboValue == str_sikaku)
        {
            // Save only once if not saved yet
            if (!_dim1.HasValue) _dim1 = selectedItem.Dim1;
            if (!_dim2.HasValue) _dim2 = selectedItem.Dim2;
            if (!_dim3.HasValue) _dim3 = selectedItem.Dim3;

            // Set default values
            selectedItem.Dim3 = AppDbConfig.EmptyValue;
            selectedItem.Dim2 = selectedItem.Dim1;
        }
        else
        {
            // Restore saved values only if they were backed up
            if (_dim1.HasValue) selectedItem.Dim1 = _dim1.Value;
            if (_dim2.HasValue) selectedItem.Dim2 = _dim2.Value;
            if (_dim3.HasValue) selectedItem.Dim3 = _dim3.Value;
        }

        // Logic to check for any empty value
        bool hasEmptyValue = selectedItem.GetType()
            .GetProperties()
            .Where(p =>
            {
                bool isDoubleType = p.PropertyType == typeof(double) || p.PropertyType == typeof(double?);

                if ((p.Name == "Dim2" || p.Name == "Dim1") &&
                    (selectedItem.ComboValue == (string)Application.Current.Resources["str_sankaku"] ||
                     selectedItem.ComboValue == (string)Application.Current.Resources["str_rmengi"]))
                    return false;

                if ((p.Name == "Dim3") && selectedItem.ComboValue == str_sikaku)
                    return false;

                return isDoubleType;
            })
            .Any(p =>
            {
                var value = p.GetValue(selectedItem) as double?;
                return value.HasValue && value.Value == AppDbConfig.EmptyValue;
            });

        if (hasEmptyValue)
        {
            TableControl.JsonItems.Visibility = Visibility.Collapsed;
            return;
        }

        // Continue normal UI updates
        TemplateHelper.comboBoxValue = selectedItem.ComboValue;
        TableControl.JsonItems.Visibility = Visibility.Visible;
        TableControl.ImageTitle.Content = selectedItem.Title?.ToString();
        Dim1TextBox.DataContext = selectedItem;
        Dim2TextBox.DataContext = selectedItem;
        Dim3TextBox.DataContext = selectedItem;
        TableControl.editedRowIds.Add(selectedItem.Id.ToString());
        HandleSelectionChange(selectedItem.ComboValue);
    }
}
```

---

## 🆕 5. Reset Backup When Adding a New Row

When you add a new item, reset the backups:

```csharp
public async void TableControl_AddNewClicked(object sender, RoutedEventArgs e)
{
    TableControl.AddButton.Visibility = Visibility.Collapsed;

    if (TableControl.DataGrid.ItemsSource is List<EnvMengiModel> targetItems)
    {
        // Clear backups
        _dim1 = _dim2 = _dim3 = null;

        await ItemAddHelper.AddNewItemAsync(
            itemList: targetItems,
            createItemFunc: (nextNumber) => new EnvMengiModel
            {
                Title = TableControl.TitleLabel.Content.ToString() + nextNumber,
                Spec = TableControl.TitleLabel.Content.ToString(),
                ComboValue = (string)Application.Current.Resources["str_katatepa"],
                Dim1 = AppDbConfig.EmptyValue,
                Dim2 = AppDbConfig.EmptyValue,
                Dim3 = AppDbConfig.EmptyValue,
                Deleteable = 1
            },
            getTitleFunc: (item) => item.Title,
            getBaseTitleFunc: () => TableControl.TitleLabel.Content.ToString(),
            postAddAction: async (newItem) =>
            {
                await viewModel.AddtoTempDatabase(new List<EnvMengiModel> { newItem });
                TableControl.LoadDataToTable();
                TableControl.AddButton.Visibility = Visibility.Visible;
            }
        );
    }
}
```

---

## 📦 6. AppDbConfig

Example configuration of the empty value:

```csharp
public static class AppDbConfig
{
    public static double EmptyValue = -999.0;
}
```

---

## 🧑‍🎓 Summary

| 🔧 Action          | 📦 What Happens                                             |
| ------------------ | ----------------------------------------------------------- |
| Select "四角"        | Save current `Dim1`, `Dim2`, `Dim3` and apply special logic |
| Select other value | Restore saved `Dim1`, `Dim2`, `Dim3`                        |
| Add new row        | Clear backup values                                         |

---

## 🖼️ Visual Concept

```plaintext
╔══════════════════╗
║ ComboBox Change  ║
╠══════════════════╣
║ ▶ 四角 selected  ║
║   └ Save + Replace values     ║
║ ▶ Not 四角        ║
║   └ Restore saved values      ║
╚══════════════════╝
```

---

## ✅ Tips

* Keep backups per session only — don't save them to disk.
* Use nullable types to avoid overwriting unintentionally.
* Use `Application.Current.Resources[...]` for clean language/localization support.

---


## 🔍 What `.HasValue` Means

`.HasValue` is a property that belongs to **nullable value types** in C#, like:

```csharp
double? myNumber;
```

This means `myNumber` can hold either:

* ✅ a number (e.g., `3.14`)
* ❌ or no value at all (i.e., `null`)

---

### 📘 Syntax

```csharp
if (myNumber.HasValue)
{
    // ✅ myNumber is NOT null
    Console.WriteLine(myNumber.Value);  // You can safely access .Value
}
else
{
    // ❌ myNumber is null
    Console.WriteLine("No value");
}
```

---

## 📦 Why It's Useful

Nullable types like `double?`, `int?`, `bool?` are often used when:

* You don’t want to set a default value like 0
* You need to know if a variable is truly **unset**

---

### 👇 Example with `double?`

```csharp
double? _dim1 = null;

if (!_dim1.HasValue)
{
    // First time assigning a value
    _dim1 = 100.5;
}

Console.WriteLine(_dim1.Value);  // Now safe to use .Value because HasValue is true
```

---

### 🧠 Without `.HasValue`?

You could also write:

```csharp
if (_dim1 != null)
{
    // Do something
}
```

But `.HasValue` is **more readable and standard** when working with nullable value types.

---

## ✅ Summary

| Concept     | Explanation                        |
| ----------- | ---------------------------------- |
| `double?`   | Nullable double (can be null)      |
| `.HasValue` | Returns `true` if not null         |
| `.Value`    | Gets the actual number if not null |

---

