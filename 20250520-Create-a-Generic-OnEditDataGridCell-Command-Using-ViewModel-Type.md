To **generalize `DataGrid_CellEditEnding` handling** so it dynamically uses the model type from the `ViewModel` (rather than hardcoding `EnvAxbimuModel`)
with incorporates `dynamic`, `reflection`, and a **refactored event handler pattern**.


## ✅ Goal

Replace:

```csharp
TableControl.TableControl_EditDataGridCell<EnvAxbimuModel>(e);
```

with a **generic and runtime type-safe approach** using:

```csharp
protected virtual async void OnEditDataGridCell(DataGridCellEditEndingEventArgs e)
```

---

## 🔧 Step-by-Step Tutorial

---

### ✅ Step 1: Update the event hook

In your constructor or `Loaded` event handler:

```csharp
TableControl.DataGrid.CellEditEnding += (s, e) => OnEditDataGridCell(e);
```

No need for hardcoded generic method anymore.

---

### ✅ Step 2: Refactor the method using `dynamic` and `reflection`

```csharp
protected virtual async void OnEditDataGridCell(DataGridCellEditEndingEventArgs e)
{
    if (viewModel == null)
    {
        EditDataGridCell?.Invoke(this, e);
        return;
    }

    try
    {
        Type modelType = viewModel.ModelType;
        object item = e.Row.Item;

        // Check the actual type at runtime
        if (item != null && modelType.IsInstanceOfType(item))
        {
            dynamic dynItem = item;
            string id = dynItem.Id.ToString();

            if (IsEditRecently(id, DateTime.Now))
            {
                UpdateLastEditTime(id, DateTime.Now);
                CommitEdit();

                // Get DataGrid.ItemsSource as IEnumerable
                var items = DataGrid.ItemsSource as System.Collections.IEnumerable;

                // Dynamically extract first item Title
                if (items != null)
                {
                    var enumerator = items.GetEnumerator();
                    if (enumerator.MoveNext())
                    {
                        dynamic first = enumerator.Current;
                        ImageTitle.Content = first?.Title?.ToString();
                    }
                }

                // 🔁 Reflect the correct UpdateDatabase<T> method
                var method = typeof(DbHelper).GetMethods()
                    .Where(m => m.Name == "UpdateDatabase" && m.IsGenericMethodDefinition)
                    .Where(m =>
                    {
                        var p = m.GetParameters();
                        return p.Length == 2 &&
                               p[0].ParameterType.IsGenericType &&
                               p[0].ParameterType.GetGenericTypeDefinition() == typeof(IEnumerable<>) &&
                               p[1].ParameterType == typeof(string);
                    })
                    .FirstOrDefault();

                if (method == null)
                    throw new InvalidOperationException("UpdateDatabase<T> method not found.");

                var genericMethod = method.MakeGenericMethod(modelType);
                var task = (Task)genericMethod.Invoke(null, new object[] { items, "temp_cad.db" });

                await task.ConfigureAwait(false);
            }
        }
    }
    catch (Exception ex)
    {
        Debug.WriteLine($"Error occurred: {ex.Message}");
        MessageBox.Show("An error occurred while editing the data. Please try again.", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
    }
}
```

---

### 🧠 What This Does

| Feature                 | Explanation                                                    |
| ----------------------- | -------------------------------------------------------------- |
| `viewModel.ModelType`   | Gets the actual model type like `EnvAxbimuModel` at runtime.   |
| `dynamic dynItem`       | Allows accessing `.Id` without knowing the type.               |
| `IEnumerable items`     | Avoids needing `List<T>` at compile time.                      |
| `reflection`            | Locates and calls `UpdateDatabase<T>` based on the model type. |
| `ConfigureAwait(false)` | Keeps it async-friendly for library code.                      |

---

## 🧪 Optional Helper (Re-usable Reflection Method)

You can extract method resolution like this:

```csharp
private static MethodInfo GetUpdateDatabaseMethod(Type modelType)
{
    return typeof(DbHelper).GetMethods()
        .Where(m => m.Name == "UpdateDatabase" && m.IsGenericMethodDefinition)
        .Where(m =>
        {
            var p = m.GetParameters();
            return p.Length == 2 &&
                   p[0].ParameterType.IsGenericType &&
                   p[0].ParameterType.GetGenericTypeDefinition() == typeof(IEnumerable<>) &&
                   p[1].ParameterType == typeof(string);
        })
        .First()
        .MakeGenericMethod(modelType);
}
```

Then call it in your `OnEditDataGridCell` like:

```csharp
var method = GetUpdateDatabaseMethod(modelType);
var task = (Task)method.Invoke(null, new object[] { items, "temp_cad.db" });
await task.ConfigureAwait(false);
```

---

## ✅ Summary

* Replaces hardcoded generics with dynamic typing and runtime type resolution.
* Makes your `DataGrid_CellEditEnding` fully generic and reusable for any `ViewModel`.
* Safely invokes your `DbHelper.UpdateDatabase<T>()` with the correct type.


---

## 🔍 Full Code Explanation

```csharp
protected virtual async void OnEditDataGridCell(DataGridCellEditEndingEventArgs e)
```

### 🔹 `protected virtual async void`

* **`protected`**: This method can be accessed in this class and any subclasses (inheritance).
* **`virtual`**: This means derived classes can override this method to change its behavior.
* **`async void`**:

  * The method is asynchronous (can use `await` inside).
  * Normally, async methods return `Task`, but `void` is used here because it is an **event handler**. Event handlers must return `void`, not `Task`.

### 🔹 `OnEditDataGridCell(DataGridCellEditEndingEventArgs e)`

* This is the method signature for handling the `DataGrid.CellEditEnding` event.
* `e` gives information about the cell being edited, such as the row, column, and the data object (`e.Row.Item`).

---

```csharp
if (viewModel == null)
{
    EditDataGridCell?.Invoke(this, e);
    return;
}
```

### 🧠 Explanation:

* **`viewModel`**: Holds metadata about the current model type (such as `ModelType = typeof(EnvAxbimuModel)`).
* If `viewModel` is null, it means the current screen or component is not initialized with a model.
* It will **delegate** the cell edit processing to an **event handler `EditDataGridCell`**, if one is subscribed (null-check with `?.`), and **exit** with `return`.

---

```csharp
Type modelType = viewModel.ModelType;
```

### 🧠 Explanation:

* This dynamically fetches the type of model being used on the screen.

  * For example, `typeof(EnvAxbimuModel)` or `typeof(KisoModel)`.
* Later, this will allow reflection to **call generic methods** dynamically with this type.

---

```csharp
object item = e.Row.Item;
```

### 🧠 Explanation:

* Gets the **data item (row data)** from the DataGrid’s row where the cell edit just ended.
* The type is stored as `object` here, because we don't yet know its exact type at compile time.

---

```csharp
if (item != null && modelType.IsInstanceOfType(item))
```

### 🧠 Explanation:

* Confirms that the item is **not null** and is indeed of the `modelType`.
* `IsInstanceOfType` is the **reflection equivalent** of `item is modelType`.

---

```csharp
dynamic dynItem = item;
string id = dynItem.Id.ToString();
```

### 🧠 Explanation:

* `dynamic`: The compiler allows calling `.Id` without knowing if the item actually has `Id` property at compile time.

  * Runtime will throw exception if `Id` does not exist.
* Assumes that every model has an `Id` property. This is **required**.
* Converts `Id` to a string to uniquely identify the row.

---

```csharp
if (IsEditRecently(id, DateTime.Now))
```

### 🧠 Explanation:

* Checks if the current item was **recently edited** using a custom method `IsEditRecently(string id, DateTime now)`.
* Purpose: avoid redundant updates, or debounce unnecessary processing.

---

```csharp
UpdateLastEditTime(id, DateTime.Now);
CommitEdit();
```

### 🧠 Explanation:

* `UpdateLastEditTime`: Stores the current edit timestamp for the item, to track recent changes.
* `CommitEdit()`: Finalizes the DataGrid edit and writes the changes to the bound data source (List, ObservableCollection, etc.).

---

```csharp
var items = DataGrid.ItemsSource as System.Collections.IEnumerable;
```

### 🧠 Explanation:

* Gets all items in the DataGrid as a general `IEnumerable`.
* Cannot use `List<T>` because `T` is unknown at compile time.
* `IEnumerable` allows basic enumeration (looping), which is sufficient for reflection-based methods.

---

```csharp
if (items != null)
{
    var enumerator = items.GetEnumerator();
    if (enumerator.MoveNext())
    {
        dynamic first = enumerator.Current;
        ImageTitle.Content = first?.Title?.ToString();
    }
}
```

### 🧠 Explanation:

* Gets the **first item** from the DataGrid to update UI (like a label or title field).
* Again uses `dynamic` to access `.Title` without knowing the type.
* Updates `ImageTitle.Content` with the title of the first row.

---

```csharp
var method = typeof(DbHelper).GetMethods()
    .Where(m => m.Name == "UpdateDatabase" && m.IsGenericMethodDefinition)
    .Where(m =>
    {
        var p = m.GetParameters();
        return p.Length == 2 &&
               p[0].ParameterType.IsGenericType &&
               p[0].ParameterType.GetGenericTypeDefinition() == typeof(IEnumerable<>) &&
               p[1].ParameterType == typeof(string);
    })
    .FirstOrDefault();
```

### 🧠 Explanation:

* This uses **reflection** to find a specific generic method `UpdateDatabase<T>` inside the static `DbHelper` class.
* Because you may have **overloads** of `UpdateDatabase`, it filters:

  * Method name: must be `UpdateDatabase`.
  * Must be a **generic method**.
  * Must have **two parameters**:

    * The first is a generic `IEnumerable<T>`.
    * The second is a `string` (the database path).

---

```csharp
if (method == null)
    throw new InvalidOperationException("UpdateDatabase<T> method not found.");
```

### 🧠 Explanation:

* Fails early if no matching method is found, with a clear exception message.

---

```csharp
var genericMethod = method.MakeGenericMethod(modelType);
```

### 🧠 Explanation:

* Converts the **generic method definition** into a **concrete method** using the model type.

  * For example, `UpdateDatabase<EnvAxbimuModel>()` if modelType is `typeof(EnvAxbimuModel)`.

---

```csharp
var task = (Task)genericMethod.Invoke(null, new object[] { items, "temp_cad.db" });
```

### 🧠 Explanation:

* **Invokes** the method dynamically.
* `null`: method is static, so no instance is needed.
* Parameters:

  * `items`: all rows in the DataGrid (cast to `IEnumerable<T>` by runtime).
  * `"temp_cad.db"`: path to the database.
* Casts result to `Task`, since `UpdateDatabase` is an async method returning `Task`.

---

```csharp
await task.ConfigureAwait(false);
```

### 🧠 Explanation:

* Waits for the `UpdateDatabase` task to finish.
* `ConfigureAwait(false)` is good practice in library/UI code to avoid deadlocks by not resuming on the original context (but can be removed if not needed).

---

```csharp
catch (Exception ex)
{
    Debug.WriteLine($"Error occurred: {ex.Message}");
    MessageBox.Show("An error occurred while editing the data. Please try again.", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
}
```

### 🧠 Explanation:

* Catch-all error handler.
* Logs to `Debug` output.
* Shows a message to the user via `MessageBox`.

---

## 🧩 Summary Diagram

```
[ Cell Edited in DataGrid ]
        ↓
[ OnEditDataGridCell(e) Called ]
        ↓
[ Get runtime model type from viewModel ]
        ↓
[ Check if edited row is of that type ]
        ↓
[ If recently edited → commit edit, get all rows ]
        ↓
[ Update UI with first item's title ]
        ↓
[ Find correct DbHelper.UpdateDatabase<T>() method ]
        ↓
[ Call UpdateDatabase<T>(items, "temp_cad.db") using reflection ]
        ↓
[ Await task and show error if failed ]
```

---

## 📦 Requirements

1. All model classes **must have an `Id` property** (can be enforced by interface `IHasId`).
2. `DbHelper` must contain a method like:

```csharp
public static async Task UpdateDatabase<T>(IEnumerable<T> items, string dbPath)
```

3. `viewModel.ModelType` must correctly point to the current data model type.

---
