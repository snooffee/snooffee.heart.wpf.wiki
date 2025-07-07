## ✅ Generic Add Helper

### `GenericAddHelper.cs`

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text.RegularExpressions;
using System.Threading.Tasks;

public static class GenericAddHelper
{
    /// <summary>
    /// Adds a new item of type T to the list and optionally executes post-process logic.
    /// </summary>
    public static async Task AddNewItemAsync<T>(
        IList<T> itemList,
        Func<int, string, T> createItemFunc,                        // Required: how to create new item given the next number
        Func<T, string> getTitleFunc,                        // Required: how to get the title from T
        Func<string>? getBaseTitleFunc = null,              // Optional: how to get the base title (default is "")
        Func<string, string>? titleOverrideFunc = null,     // Optional: how to modify base title before creating item
        Func<T, Task>? postAddAction = null                 // Optional: save to DB or reload UI, etc
    )
    {
        if (itemList == null) throw new ArgumentNullException(nameof(itemList));
        if (createItemFunc == null) throw new ArgumentNullException(nameof(createItemFunc));
        if (getTitleFunc == null) throw new ArgumentNullException(nameof(getTitleFunc));

        string baseTitle = getBaseTitleFunc?.Invoke() ?? "";

        int nextNumber = 1;

        if (itemList.Any())
        {
            string lastTitle = getTitleFunc(itemList.Last());
            var match = Regex.Match(lastTitle, @"^(.*?)(\d+)?$");
            if (match.Success && int.TryParse(match.Groups[2].Value, out int prevNumber))
            {
                nextNumber = prevNumber + 1;
            }
        }

        if (titleOverrideFunc != null)
        {
            baseTitle = titleOverrideFunc(baseTitle);
        }

        T newItem = createItemFunc(nextNumber, baseTitle);

        itemList.Add(newItem);

        if (postAddAction != null)
        {
            await postAddAction(newItem);
        }
    }
}
```

---

## ✅ How to Use

### 🧪 Example 1: `EnvKoukanModel` Use

```csharp
public async void TableControl_AddNewClicked(object sender, RoutedEventArgs e)
{
    try
    {
        TableControl.AddButton.Visibility = Visibility.Collapsed;
        if (TableControl.DataGrid.ItemsSource is List<EnvKoukanModel> targetItems)
        {
            await ItemAddHelper.AddNewItemAsync(
                itemList: targetItems,
                createItemFunc: (nextNumber, newTitle) => new EnvKoukanModel
                {
                    Title = newTitle + nextNumber,
                    Spec = TableControl.TitleLabel.Content.ToString(),
                    ComboValue = (string)Application.Current.Resources["str_kukei"],
                    Dim1 = AppDbConfig.EmptyValue,
                    Dim2 = AppDbConfig.EmptyValue,
                    Dim3 = AppDbConfig.EmptyValue,
                    Deleteable = 1
                },
                getTitleFunc: (item) => item.Title,
                getBaseTitleFunc: () => TableControl.TitleLabel.Content.ToString(),
                postAddAction: async (newItem) =>
                {
                    await viewModel.AddtoTempDatabase(new List<EnvKoukanModel> { newItem });
                    TableControl.LoadDataToTable();
                    TableControl.AddButton.Visibility = Visibility.Visible;
                }
            );
        }
    }
    catch (Exception ex)
    {
        MessageBox.Show($"Error adding new item: {ex.Message}", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
    }
}
```

---

### 🧪 Example 2: `EnvKutaiModel` Use with `spec2` logic

```csharp
await GenericAddHelper.AddNewItemAsync(
    itemList: targetItems,
    createItemFunc: (nextNumber, newTitle) =>
    {
        string id = DateTime.Now.ToString(AppDbConfig.ID);
        return new EnvKutaiModel
        {
            Id = long.Parse(id),
            IdTemp = id,
            Title = newTitle + nextNumber,
            Spec = baseTitle,
            Spec2 = spec2,
            ComboValue = (string)Application.Current.Resources["str_hitsuyou"],
            Deleteable = 1
        };
    },
    getTitleFunc: (item) => item.Title,
    getBaseTitleFunc: () => TableControl.TitleLabel.Content.ToString(),
    titleOverrideFunc: (baseTitle) =>
    {
        if (
            !(spec2.Contains("2") ||
              spec2.Contains((string)Application.Current.Resources["str_kaidan"]) ||
              spec2.Contains((string)Application.Current.Resources["str_kiso"]) ||
              spec2.Contains((string)Application.Current.Resources["str_katawakujogaibutsu"])))
        {
            return (string)Application.Current.Resources["str_kiso"] + baseTitle;
        }
        return baseTitle;
    },
    postAddAction: async (newItem) =>
    {
        await viewModel.AddtoTempDatabase(new List<EnvKutaiModel> { newItem });
        await LoadDataToTableAsync();
    }
);
```

---

## ✅ Summary

| Feature                                | ✅ Supported  |
| -------------------------------------- | ------------ |
| Works with any model type              | ✔️ (via `T`) |
| Custom title generation logic          | ✔️           |
| Optional title override (like `spec2`) | ✔️           |
| Optional post-insert actions           | ✔️           |

---

# ✅ Generic Add New Item Helper in C\#

## 🎯 Goal

You want a reusable method that:

* Adds a **new row (item)** to a list or DataGrid.
* Can be used with **any data model (generic)** like `EnvKoukanModel`, `EnvKutaiModel`, etc.
* Automatically finds the **next title number** based on the last row.
* Allows **custom title override logic** (e.g., `spec2`-based prefix).
* Allows **custom post-processing** (e.g., saving to DB, reloading UI).

---

## ✅ Final Code: `GenericAddHelper.cs`

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text.RegularExpressions;
using System.Threading.Tasks;

public static class GenericAddHelper
{
    /// <summary>
    /// Generic helper to add a new item with auto-incremented title suffix.
    /// </summary>
    /// <typeparam name="T">The model type (e.g., EnvKoukanModel)</typeparam>
    /// <param name="itemList">The target list to add new item to</param>
    /// <param name="createItemFunc">How to create a new item using the next number</param>
    /// <param name="getTitleFunc">How to extract the Title from an item</param>
    /// <param name="getBaseTitleFunc">Optional: how to get the base title (e.g., from a label)</param>
    /// <param name="titleOverrideFunc">Optional: custom logic to modify base title (e.g., add prefix)</param>
    /// <param name="postAddAction">Optional: custom async logic after adding item (e.g., DB save, UI reload)</param>
    public static async Task AddNewItemAsync<T>(
        IList<T> itemList,
        Func<int, T> createItemFunc,
        Func<T, string> getTitleFunc,
        Func<string>? getBaseTitleFunc = null,
        Func<string, string>? titleOverrideFunc = null,
        Func<T, Task>? postAddAction = null
    )
    {
        if (itemList == null) throw new ArgumentNullException(nameof(itemList));
        if (createItemFunc == null) throw new ArgumentNullException(nameof(createItemFunc));
        if (getTitleFunc == null) throw new ArgumentNullException(nameof(getTitleFunc));

        // Get base title (e.g., "躯体") from control or hardcoded fallback
        string baseTitle = getBaseTitleFunc?.Invoke() ?? "";

        int nextNumber = 1;

        // If list has existing items, determine the next number from the last title
        if (itemList.Any())
        {
            string lastTitle = getTitleFunc(itemList.Last());

            // Match something like "躯体3", "部品12"
            var match = Regex.Match(lastTitle, @"^(.*?)(\d+)?$");

            if (match.Success && int.TryParse(match.Groups[2].Value, out int prevNumber))
            {
                nextNumber = prevNumber + 1;
            }
        }

        // If custom title logic (e.g., based on spec2), apply it
        if (titleOverrideFunc != null)
        {
            baseTitle = titleOverrideFunc(baseTitle);
        }

        // Create a new item using the given factory method
        T newItem = createItemFunc(nextNumber);

        // Add it to the list
        itemList.Add(newItem);

        // Optionally perform additional action (e.g., DB insert, UI reload)
        if (postAddAction != null)
        {
            await postAddAction(newItem);
        }
    }
}
```

---

## 🔍 Explanation of Parameters

| Parameter           | Type                   | Required? | Description                                                                     |
| ------------------- | ---------------------- | --------- | ------------------------------------------------------------------------------- |
| `T`                 | `generic`              | ✔️        | The model type (e.g., `EnvKoukanModel`)                                         |
| `itemList`          | `IList<T>`             | ✔️        | The collection to which new item is added                                       |
| `createItemFunc`    | `Func<int, T>`         | ✔️        | Function that creates a new model given a number (e.g., for title suffix)       |
| `getTitleFunc`      | `Func<T, string>`      | ✔️        | Function to extract the title from an item (used to find last number)           |
| `getBaseTitleFunc`  | `Func<string>`         | ❌         | Function to get the base of the title (e.g., `TableControl.TitleLabel.Content`) |
| `titleOverrideFunc` | `Func<string, string>` | ❌         | Function that modifies the base title (e.g., prefix `基礎`)                       |
| `postAddAction`     | `Func<T, Task>`        | ❌         | Async action to do after item is added (e.g., DB save, reload)                  |

---

## ✅ Usage Example 1: `EnvKoukanModel`

```csharp
await GenericAddHelper.AddNewItemAsync(
    itemList: targetItems,
    createItemFunc: (nextNumber) => new EnvKoukanModel
    {
        Title = TableControl.TitleLabel.Content + nextNumber,
        Spec = TableControl.TitleLabel.Content.ToString(),
        ComboValue = (string)Application.Current.Resources["str_kukei"],
        Dim1 = AppDbConfig.EmptyValue,
        Dim2 = AppDbConfig.EmptyValue,
        Dim3 = AppDbConfig.EmptyValue,
        Deleteable = 1
    },
    getTitleFunc: item => item.Title,
    getBaseTitleFunc: () => TableControl.TitleLabel.Content.ToString(),
    postAddAction: async (newItem) =>
    {
        await viewModel.AddtoTempDatabase(new List<EnvKoukanModel> { newItem });
        TableControl.LoadDataToTable();
    }
);
```

---

## ✅ Usage Example 2: `EnvKutaiModel` with `spec2` logic

```csharp
await GenericAddHelper.AddNewItemAsync(
    itemList: targetItems,
    createItemFunc: (nextNumber) =>
    {
        string id = DateTime.Now.ToString(AppDbConfig.ID);
        return new EnvKutaiModel
        {
            Id = long.Parse(id),
            IdTemp = id,
            Title = baseTitle + nextNumber,
            Spec = baseTitle,
            Spec2 = spec2,
            ComboValue = (string)Application.Current.Resources["str_hitsuyou"],
            Deleteable = 1
        };
    },
    getTitleFunc: item => item.Title,
    getBaseTitleFunc: () => TableControl.TitleLabel.Content.ToString(),
    titleOverrideFunc: (baseTitle) =>
    {
        if (
            !(spec2.Contains("2") ||
              spec2.Contains((string)Application.Current.Resources["str_kaidan"]) ||
              spec2.Contains((string)Application.Current.Resources["str_kiso"]) ||
              spec2.Contains((string)Application.Current.Resources["str_katawakujogaibutsu"])))
        {
            return (string)Application.Current.Resources["str_kiso"] + baseTitle;
        }
        return baseTitle;
    },
    postAddAction: async (newItem) =>
    {
        await viewModel.AddtoTempDatabase(new List<EnvKutaiModel> { newItem });
        await LoadDataToTableAsync();
    }
);
```

---

## 📚 Why Use `Func<>`?

| `Func<>` Signature     | What it Means                                                         |
| ---------------------- | --------------------------------------------------------------------- |
| `Func<int, T>`         | A function that receives an `int` (next number) and returns a new `T` |
| `Func<T, string>`      | A function that takes an item and returns its title                   |
| `Func<string>`         | A function that returns a `string`, no parameters                     |
| `Func<string, string>` | A function that takes a string and returns a modified string          |
| `Func<T, Task>`        | An async function that performs side-effects (e.g., save DB)          |

This gives you **full control** outside of the helper and keeps the helper **decoupled** from specific models.

---

## 🧠 Summary

✅ Generic
✅ Reusable across all models
✅ Decoupled from UI components
✅ Custom title logic supported
✅ Optional DB/UI post-processing
✅ Fully async-safe

---
