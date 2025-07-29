# ✅ **【WPF C# Tutorial】Loading and Updating Table Data from SQLite with MVVM Structure**

🔧 *Database: SQLite (`temp_cad.db`)*
📦 *Pattern: MVVM (Model-View-ViewModel)*
📁 *Model: `EnvWakushuModel`, `EnvSepaatamaModel`*
🧠 *Goal: Load data, fill missing values, and update the database*

---

## 📊 Scenario Overview

You're managing a `DataGrid` in WPF that shows a list of `EnvWakushuModel`.
You want to check the value of the `Sepaatama` column for the first row. If it's empty (`""`), you:

1. Load a fallback value from `EnvSepaatamaModel` (ID = 1).
2. Update the first row’s `Sepaatama` with that value.
3. Save the update back to the SQLite database.

---

## 🧩 Full Architecture Flow

```mermaid
graph TD
A[WPF View (DataGrid)] -->|binds| B[EnvWakushuModel]
B --> C[ViewModel (TableControl)]
C --> D[Database Access via LoadDataFromDatabaseAsync]
C --> E[Database Update via UpdateDatabaseWhereAsync]
```

---

## 📦 Step-by-Step Breakdown

### 🥇 Step 1: Load Data to Table

```csharp
await TableControl.LoadDataToTable();
```

* This populates `DataGrid.ItemsSource` from the database.
* It internally calls `LoadDataFromDatabaseAsync<EnvWakushuModel>()`.

🧠 `TableControl` is expected to have a `DataGrid` and logic to fetch data from SQLite.

---

### 🔍 Step 2: Access the `Sepaatama` Column

```csharp
var list = TableControl.DataGrid.ItemsSource as List<EnvWakushuModel>;
```

* We cast the `ItemsSource` to a concrete list of models.
* Check that the list is not null and has at least one item.

---

### 🚨 Step 3: Check and Fill Missing Data

```csharp
if (list[0].Sepaatama == "")
{
    // Load from Sepaatama table
    viewModelSepa = new EnvViewModel<EnvSepaatamaModel>(title);
    var data = await viewModelSepa.LoadDataFromDatabaseAsync<EnvSepaatamaModel>(
        (Expression<Func<EnvSepaatamaModel, bool>>)(x => x.Id == 1),
        title,
        "Spec",
        "temp_cad.db"
    );
```

* If the first row’s `Sepaatama` is empty, we query another table (`EnvSepaatamaModel`) to get a default value.
* The query is done by ID = 1.

📦 `title`, `Spec`, and `temp_cad.db` are parameters passed into the query (likely for internal filtering).

---

### ✍️ Step 4: Update `DataGrid` Value and Database

```csharp
list[0].Sepaatama = data[0].Title;
await viewModel.UpdateDatabaseWhereAsync<EnvWakushuModel>(
    new Dictionary<string, object>
    {
        { "Sepaatama", sepa },
        { "IsEdited", 1 },
        { "LastModified", DateTime.Now }
    },
    new Dictionary<string, object>
    {
        { "Id", 1 }
    });
```

💾 `UpdateDatabaseWhereAsync<T>()` receives:

* 🔧 A *set dictionary* = column name + new value.
* 🔍 A *where condition* = which row(s) to update.

This will execute SQL like:

```sql
UPDATE EnvWakushu
SET Sepaatama = '○○○', IsEdited = 1, LastModified = '2025-07-29 11:00:00'
WHERE Id = 1;
```

---

## 📉 Final Full Code With Icons

```csharp
private async Task LoadDataToTable()
{
    try
    {
        // 🚀 Load Wakushu table into DataGrid
        await TableControl.LoadDataToTable();

        // 🧾 Convert DataGrid data to List
        var list = TableControl.DataGrid.ItemsSource as List<EnvWakushuModel>;

        if (list != null && list.Count > 0)
        {
            string title = (string)Application.Current.Resources["str_sepaatama"];

            // 📦 Initialize ViewModel for Sepaatama
            viewModelSepa = new EnvViewModel<EnvSepaatamaModel>(title);

            // 🔍 Fetch Sepaatama fallback value (where Id == 1)
            var data = await viewModelSepa.LoadDataFromDatabaseAsync<EnvSepaatamaModel>(
                    (Expression<Func<EnvSepaatamaModel, bool>>)(x => x.Id == 1),
                    title,
                    "Spec",
                    "temp_cad.db");

            if (data.Any())
            {
                string sepa = data[0].Title;
                string sepa0 = list[0].Sepaatama;

                // ⚠️ If empty, inject fallback and update DB
                if (string.IsNullOrWhiteSpace(sepa0))
                {
                    list[0].Sepaatama = sepa;

                    await viewModel.UpdateDatabaseWhereAsync<EnvWakushuModel>(
                        new Dictionary<string, object>
                        {
                            { "Sepaatama", sepa },
                            { "IsEdited", 1 },
                            { "LastModified", DateTime.Now }
                        },
                        new Dictionary<string, object>
                        {
                            { "Id", 1 }
                        });
                }
            }
        }
    }
    catch (Exception ex)
    {
        // 🚨 Show friendly error message
        MessageBox.Show($"Error loading data to table: {ex.Message}", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
    }
}
```

---

## 🧪 Best Practices Summary

| ✅ Best Practice     | Description                                             |
| ------------------- | ------------------------------------------------------- |
| 🧱 MVVM Structure   | Separate `View`, `Model`, and `ViewModel` properly      |
| 🔐 Error Handling   | Use `try-catch` with meaningful UI messages             |
| 🧼 Null Checks      | Always validate lists and query results                 |
| 🔁 TwoWay Binding   | Make sure your `DataGrid` is bound with `Mode=TwoWay`   |
| 🧩 Clean SQL Update | Use parameterized update logic to prevent SQL injection |

---

## 🎓 Final Tip: How to Make This Even Better

* ✅ Add Logging for success/failure.
* ✅ Add a loading spinner during async operations.
* ✅ Add validation before update (ex: check if Sepaatama is a valid format).

---



## 🧠 **Goal**

* ✅ Load data from the DB into `TableControl`
* ✅ Get first item from `EnvWakushuModel`
* ✅ If `Sepaatama` is empty:

  * 🔍 Load `Sepaatama` title from DB
  * 💾 Set `Sepaatama` and update DB

---

## ✅ **Improved Version:**

```csharp
private async Task LoadDataToTable()
{
    try
    {
        await TableControl.LoadDataToTable();

        var wakushuList = TableControl.DataGrid.ItemsSource as List<EnvWakushuModel>;
        if (wakushuList?.Count > 0)
        {
            await UpdateSepaatamaIfEmptyAsync(wakushuList[0]);
        }
    }
    catch (Exception ex)
    {
        MessageBox.Show($"Error loading data to table: {ex.Message}", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
    }
}

private async Task UpdateSepaatamaIfEmptyAsync(EnvWakushuModel wakushu)
{
    if (!string.IsNullOrWhiteSpace(wakushu.Sepaatama)) return;

    string titleKey = "str_sepaatama";
    string title = Application.Current.Resources[titleKey]?.ToString() ?? "";

    viewModelSepa = new EnvViewModel<EnvSepaatamaModel>(title);
    
    var sepaatamaList = await LoadSepaatamaAsync(title);
    if (!sepaatamaList.Any()) return;

    string sepa = sepaatamaList[0].Title;
    wakushu.Sepaatama = sepa;

    await viewModel.UpdateDatabaseWhereAsync<EnvWakushuModel>(
        new Dictionary<string, object>
        {
            { "Sepaatama", sepa },
            { "IsEdited", 1 },
            { "LastModified", DateTime.Now }
        },
        new Dictionary<string, object>
        {
            { "Id", wakushu.Id }
        });
}

private async Task<List<EnvSepaatamaModel>> LoadSepaatamaAsync(string title)
{
    return await viewModelSepa.LoadDataFromDatabaseAsync<EnvSepaatamaModel>(
        x => x.Id == 1,
        title,
        "Spec",
        "temp_cad.db");
}
```

---

## 🧩 **Breakdown with Icons**

| 🔧 Step                          | 📝 Description                                                      |
| -------------------------------- | ------------------------------------------------------------------- |
| 🧼 `LoadDataToTable`             | Entry point: load main table and decide if `Sepaatama` needs update |
| 🔄 `UpdateSepaatamaIfEmptyAsync` | Checks if the `Sepaatama` field is empty, and triggers update       |
| 📦 `LoadSepaatamaAsync`          | Loads `Sepaatama` title from DB using ID = 1                        |
| 💾 `UpdateDatabaseWhereAsync`    | Updates DB with new value, marks as edited with timestamp           |

---

## ✅ Advantages of this Refactor

* 📚 **Readable**: Each method has a single responsibility
* 🔁 **Reusable**: You can reuse `UpdateSepaatamaIfEmptyAsync` in batch updates
* 🔐 **Safe**: Checks nulls and whitespace before acting
* 💡 **Clear**: Less nesting, easier to debug and maintain

---

