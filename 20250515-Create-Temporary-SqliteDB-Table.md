🥔Setting up your app to **load data from a main SQLite database and create a temp SQLite database** table automatically with the help of your `DbHelper` class. It will help you avoid rewriting queries and simply reuse your `Model` class properties.


## 🛠️ Step 1: Install SQLite Package

💡 **Goal**: Add SQLite support to your project.

### ✅ Command

Open **Package Manager Console** and run:

```bash
Install-Package System.Data.SQLite.Core
```

This installs the ADO.NET provider for SQLite.

---

## 📦 Step 2: Create `DatabaseHelper` Class

💡 **Goal**: Provide reusable methods to **create tables** and **insert records** based on your model class.

### 🔧 `DatabaseHelper.cs`

```csharp
public static class DatabaseHelper
{
    // 🧱 Create the SQLite table if it doesn't already exist
    public static async Task CreateTableIfNotExistsAsync<T>(string dbPath, string tableName) where T : class
    {
        using var connection = new SQLiteConnection($"Data Source={dbPath}");
        await connection.OpenAsync();

        var properties = typeof(T).GetProperties()
            .Where(p => p.CanRead)
            .ToList();

        var columnDefs = string.Join(", ", properties.Select(p =>
        {
            string columnType = GetSQLiteType(p.PropertyType);
            return $"{p.Name} {columnType}";
        }));

        string sql = $"CREATE TABLE IF NOT EXISTS {tableName} ({columnDefs});";

        using var command = new SQLiteCommand(sql, connection);
        await command.ExecuteNonQueryAsync();
    }

    // ➕ Insert a record into the table dynamically
    public static async Task InsertAsync<T>(T item, string tableName, string dbPath) where T : class
    {
        using var connection = new SQLiteConnection($"Data Source={dbPath}");
        await connection.OpenAsync();

        var properties = typeof(T).GetProperties()
            .Where(p => p.CanRead && p.GetValue(item) != null)
            .ToList();

        var columnNames = string.Join(", ", properties.Select(p => p.Name));
        var parameterNames = string.Join(", ", properties.Select(p => "@" + p.Name));
        var sql = $"INSERT INTO {tableName} ({columnNames}) VALUES ({parameterNames});";

        using var command = new SQLiteCommand(sql, connection);
        foreach (var prop in properties)
        {
            command.Parameters.AddWithValue("@" + prop.Name, prop.GetValue(item));
        }

        await command.ExecuteNonQueryAsync();
    }

    // 🧠 Map .NET types to SQLite types
    private static string GetSQLiteType(Type type)
    {
        if (type == typeof(int) || type == typeof(long)) return "INTEGER";
        if (type == typeof(double) || type == typeof(float) || type == typeof(decimal)) return "REAL";
        if (type == typeof(bool)) return "BOOLEAN";
        if (type == typeof(DateTime)) return "TEXT";
        return "TEXT"; // default for strings and other types
    }

    // 🧾 Optional helper: get table name from model name
    public static string GetTableNameFromDbSet<T>() where T : class
    {
        return typeof(T).Name; // simple version, or apply your naming convention
    }
}
```

---

## 📤 Step 3: Replace `LoadDataFromDatabaseToJson` with `LoadDataFromDatabaseToTempDb`

💡 **Goal**: Instead of loading and saving to JSON, load from the main DB and insert into a temp SQLite DB.

### 🔄 Change in `GetJsonDataAsync`

```csharp
public async Task<IEnumerable<T>> GetJsonDataAsync<T>(Expression<Func<T, bool>> whereCondition = null)
    where T : class, IHasId, new()
{
    // Load data from Main DB and insert into Temp DB
    await LoadDataFromDatabaseToTempDb<T>();
    
    // Still filter data from original (you may adapt this to query from temp DB instead if needed)
    return await ReadAndFilterJsonDataAsync(whereCondition);
}
```

---

## 📥 Step 4: Fetch from Main DB and Insert into Temp DB

💡 **Goal**: Load filtered data from your existing `AppDbContext`, create temp DB and insert the data.

### ✅ Method

```csharp
private async Task<List<T>> LoadDataFromDatabaseToTempDb<T>(Expression<Func<T, bool>> whereCondition = null) where T : class, new()
{
    try
    {
        // Step 1: Load from main DB
        var data = await LoadDataFromDatabaseAsync(whereCondition, TitleText, "Spec");

        // Step 2: Create temp DB file
        string tempDbPath = Path.Combine(tempFolderPath, "TempModels.db");
        string tableName = DbHelper.GetTableNameFromDbSet<T>();

        // Step 3: Create table if not exists
        await DatabaseHelper.CreateTableIfNotExistsAsync<T>(tempDbPath, tableName);

        // Step 4: Insert records
        foreach (var item in data)
        {
            await DatabaseHelper.InsertAsync(item, tableName, tempDbPath);
        }

        return data;
    }
    catch (Exception ex)
    {
        MessageBox.Show($"エラーが発生しました: {ex.Message}", "エラー", MessageBoxButton.OK, MessageBoxImage.Error);
        return null;
    }
}
```

---

## 🧩 Internal Loader from EF

💡 **Helper for Main DB Load**:

```csharp
private async Task<List<T>> LoadDataFromDatabaseAsync<T>(Expression<Func<T, bool>> whereCondition, string titleText, string spec) where T : class, new()
{
    using var dbContext = new AppDbContext();

    // Ensure DB is ready
    DbHelper.EnsureDatabaseCreated(dbContext);

    // Get filtered data
    var query = DbHelper.GetQuery(whereCondition, titleText, spec);
    var result = await DbHelper.FetchDataAsync(dbContext, query);

    return result ?? new List<T>();
}
```

---

## 📌 Summary with Icons

| ✅ Step    | 💬 Description                                                          |
| --------- | ----------------------------------------------------------------------- |
| 📦 Step 1 | Install `System.Data.SQLite.Core`                                       |
| 🧠 Step 2 | Add `DatabaseHelper.cs` to auto-generate tables and insert from `Model` |
| 🔁 Step 3 | Switch `LoadDataFromDatabaseToJson` → `LoadDataFromDatabaseToTempDb`    |
| 📤 Step 4 | Implement main DB load, temp DB table creation and insertion            |

---

## 📂 Directory Structure Example

```
/YourProject
│
├── Db/
│   └── DatabaseHelper.cs
├── Data/
│   └── AppDbContext.cs
├── Models/
│   └── YourModel.cs
├── Temp/
│   └── TempModels.db  ⬅️ Automatically created
```

---
