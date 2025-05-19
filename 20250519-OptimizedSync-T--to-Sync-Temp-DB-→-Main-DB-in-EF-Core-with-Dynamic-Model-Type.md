## 🎯 Goal:

* Sync data from a **temporary SQLite database** (`TempDbContext`) into a **main SQLite database** (`AppDbContext`).
* Sync logic:

  * If `Id` matches & `Deleteable == -1` → **Delete** in main DB.
  * If `Id` matches & `Deleteable != -1` → **Update** main DB.
  * If `Id` not found & `Deleteable != -1` → **Insert** into main DB.
* **Avoid** hardcoding model types in calling code.
* Fix update issues caused by `AsNoTracking()`.

---

## 1️⃣ Step 1: Understand the EF Core Tracking Behavior (Important!)

EF Core has two loading modes:

| Mode              | Explanation                                | Consequence                                                          |
| ----------------- | ------------------------------------------ | -------------------------------------------------------------------- |
| `.AsTracking()`   | Entities are tracked (default behavior).   | EF detects changes; updates work.                                    |
| `.AsNoTracking()` | Entities are NOT tracked (read-only mode). | EF does NOT detect changes; updates fail unless explicitly attached. |

---

### 🚩 Your problem:

You used

```csharp
var mainDataDict = mainDb.Set<T>().AsNoTracking()...
```

`mainDataDict` contains **detached** entities, so

```csharp
mainDb.Entry(existing).CurrentValues.SetValues(updated);
```

does **not trigger an update** because EF isn't tracking `existing`.

---

### ✅ Solution:

Remove `.AsNoTracking()` when loading the **main DB entities** so EF Core tracks them:

```csharp
var mainDataDict = mainDb.Set<T>().ToDictionary(...);
```

---

## 2️⃣ Step 2: Implement the OptimizedSync<T> Method

Here is the **full implementation with comments** and the fix applied:

```csharp
public static class DbHelper
{
    public static void OptimizedSync<T>(AppDbContext mainDb, TempDbContext tempDb) where T : class
    {
        // Get the Id and Deleteable properties via Reflection
        var keyProp = typeof(T).GetProperty("Id");
        var delProp = typeof(T).GetProperty("Deleteable");

        if (keyProp == null || delProp == null)
            throw new InvalidOperationException($"{typeof(T).Name} must have 'Id' and 'Deleteable' properties");

        // Load temp data - no tracking is fine since we only read from temp
        var tempData = tempDb.Set<T>().AsNoTracking().ToList();

        // Load main data with tracking (REMOVE AsNoTracking)
        var mainDataDict = mainDb.Set<T>()
            .ToDictionary(x => (long)keyProp.GetValue(x), x => x);

        var toInsert = new List<T>();
        var toUpdate = new List<(T existing, T updated)>();
        var toDelete = new List<T>();

        foreach (var temp in tempData)
        {
            var id = (long)keyProp.GetValue(temp);
            var deleteable = (int)delProp.GetValue(temp);

            if (mainDataDict.TryGetValue(id, out var main))
            {
                if (deleteable == -1)
                {
                    // Mark for deletion
                    toDelete.Add(main);
                }
                else
                {
                    // Mark for update
                    toUpdate.Add((main, temp));
                }
            }
            else
            {
                if (deleteable != -1)
                {
                    // New record to insert
                    toInsert.Add(temp);
                }
            }
        }

        var set = mainDb.Set<T>();

        // Delete records
        if (toDelete.Count > 0)
            set.RemoveRange(toDelete);

        // Update records
        foreach (var (existing, updated) in toUpdate)
            mainDb.Entry(existing).CurrentValues.SetValues(updated);

        // Insert records
        if (toInsert.Count > 0)
            set.AddRange(toInsert);

        // Save all changes
        mainDb.SaveChanges();
    }
}
```

---

## 3️⃣ Step 3: How to Call `OptimizedSync<T>` Dynamically with Any Model (No Hardcoding!)

If you want the **caller (parent)** to decide which model to sync without hardcoding it in your method call, you can use **reflection** to call the generic method with any model type.

---

### Example:

```csharp
// The modelType is decided at runtime, e.g. EnvKutaiModel, EnvPanelModel, etc.
Type modelType = typeof(EnvKutaiModel); // example - this can come dynamically

// Create DbContext instances
using var mainDb = new AppDbContext();
using var tempDb = new TempDbContext();

// Get the generic method info from DbHelper class
var method = typeof(DbHelper).GetMethod("OptimizedSync");

// Make the generic method with your dynamic type
var genericMethod = method.MakeGenericMethod(modelType);

// Invoke the method, passing mainDb and tempDb as parameters
genericMethod.Invoke(null, new object[] { mainDb, tempDb });
```

---

## 4️⃣ Step 4: How to Pass the Model Type from Parent (Example)

Suppose you want to invoke the sync when a button is clicked, and the parent knows which model to sync:

```csharp
private void OnApplyButtonClick(object sender, RoutedEventArgs e)
{
    // Let's say parent decides model type dynamically
    Type modelType = GetSelectedModelTypeFromUI();

    using var mainDb = new AppDbContext();
    using var tempDb = new TempDbContext();

    var method = typeof(DbHelper).GetMethod("OptimizedSync");
    var genericMethod = method.MakeGenericMethod(modelType);
    genericMethod.Invoke(null, new object[] { mainDb, tempDb });
}

private Type GetSelectedModelTypeFromUI()
{
    // Return the Type based on user selection or config, e.g.:
    // return typeof(EnvKutaiModel);
    // Or dynamically resolve from string, e.g.:
    var modelName = "EnvKutaiModel";
    return Type.GetType($"YourNamespace.Models.{modelName}");
}
```

---

## 5️⃣ Step 5: Important Tips & Caveats

| Icon | Tip                                                                                                                                         |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| ⚠️   | Make sure all your model classes have **public `Id` and `Deleteable` properties** of types `long` and `int` respectively (or adjust casts). |
| 🐘   | You might want to consider batching large inserts/updates/deletes to avoid memory or transaction overload for very big datasets.            |
| 🧹   | Always dispose your DbContext properly (use `using` or dependency injection) to avoid connection leaks.                                     |
| 🔄   | If you want to sync multiple tables, call `OptimizedSync<T>` for each type in sequence.                                                     |
| 🔍   | Use logging (`EnableSensitiveDataLogging()`) during debugging to understand EF Core operations.                                             |
| ⏱️   | For very large datasets (10,000+ rows), consider more advanced bulk methods or native SQLite commands.                                      |

---

## 🚀 Final Notes

* The key fix to your update problem is **removing `.AsNoTracking()` on the main database query** so EF Core can track entities and detect changes.
* Using reflection to dynamically call generic methods allows your UI or parent logic to be flexible and reusable without hardcoding.
* This approach works well for moderate datasets and simple sync logic.
* For larger or performance-critical syncs, investigate bulk operations or raw SQL approaches.

---

If you'd like, I can help you write a **full sample project** or **demo app** using this approach! Just ask! 😊

---

# Summary:

| Step | What You Do                                      | Why                                   |
| ---- | ------------------------------------------------ | ------------------------------------- |
| 1    | Remove `.AsNoTracking()` on mainDb               | EF Core must track entities to update |
| 2    | Implement OptimizedSync<T> with correct tracking | Insert, update, delete handled        |
| 3    | Call generic method dynamically with reflection  | No hardcoding of model types          |
| 4    | Pass model type from parent (UI, config, etc.)   | Flexible sync for any model           |
| 5    | Dispose DbContext & watch large data performance | Avoid leaks & delays                  |

---

# Usage of OptimizedSync with several conditions

| 🔧 Purpose                           | 📝 Description                                          |
| ------------------------------------ | ------------------------------------------------------- |
| 🔁 Sync tables between two databases | `AppDbContext` (main) and `TempDbContext` (temp SQLite) |
| 🧠 Smart syncing                     | Sync only tables that actually exist in temp            |
| ♻️ Reusable and DRY                  | Dynamic use of `GenericMethod.Invoke`                   |

---

## 1️⃣ `SyncExistingModelsOnly()`

### 🔍 Purpose: Sync only models that exist in **both** main and temp DB.

### 📦 Full Method Breakdown:

```csharp
public static void SyncExistingModelsOnly()
{
    using var mainDb = new AppDbContext();
    using var tempDb = new TempDbContext();

    var method = typeof(DbHelper).GetMethod(nameof(DbHelper.OptimizedSync));
```

🛠️ Dynamically get the `OptimizedSync<T>()` method from the class.

---

```csharp
    var modelTypes = typeof(AppDbContext)
        .GetProperties()
        .Where(p => p.PropertyType.IsGenericType &&
                    p.PropertyType.GetGenericTypeDefinition() == typeof(DbSet<>))
        .Select(p => p.PropertyType.GetGenericArguments()[0])
        .ToList();
```

🔍 This gets **all `DbSet<T>` types** from your `AppDbContext`.
✅ It extracts just the `T` part from `DbSet<T>`.

---

```csharp
    var tableNames = GetExistingTableNames(tempDb);
```

🗂️ This gives you the **real table names** currently available in the temp SQLite database.

---

```csharp
    foreach (var modelType in modelTypes)
    {
        var tableName = GetTableName(modelType);
        if (!tableNames.Contains(tableName, StringComparer.OrdinalIgnoreCase))
            continue; // Skip if not in temp DB

        var genericMethod = method.MakeGenericMethod(modelType);
        genericMethod.Invoke(null, new object[] { mainDb, tempDb });
    }
}
```

🧠 For each model:

* ✅ Check if its table exists in `tempDb`.
* ✅ If yes: sync using generic `OptimizedSync<T>()`.

---

## 2️⃣ `GetTableName(Type entityType)`

```csharp
private static string GetTableName(Type entityType)
{
    var entity = new AppDbContext().Model.FindEntityType(entityType);
    return entity?.GetTableName() ?? entityType.Name;
}
```

🔍 Uses EF Core metadata to find the actual table name (handles `[Table("Name")]` attributes too).

---

## 3️⃣ `GetExistingTableNames(DbContext db)`

```csharp
private static HashSet<string> GetExistingTableNames(DbContext db)
{
    var connection = db.Database.GetDbConnection();
    connection.Open();

    var command = connection.CreateCommand();
    command.CommandText = "SELECT name FROM sqlite_master WHERE type = 'table';";

    var tableNames = new HashSet<string>();
    using var reader = command.ExecuteReader();
    while (reader.Read())
    {
        tableNames.Add(reader.GetString(0));
    }

    return tableNames;
}
```

📦 Returns all existing table names in a SQLite DB as a `HashSet<string>`.
🔍 Used to check if syncing should occur.


```csharp
public static void SyncExistingModelsOnly()
{
    using var mainDb = new AppDbContext();
    using var tempDb = new TempDbContext();
    var method = typeof(DbHelper).GetMethod(nameof(DbHelper.OptimizedSync));

    if (method == null)
        throw new InvalidOperationException("Could not find OptimizedSync method.");

    var modelTypes = typeof(AppDbContext)
        .GetProperties()
        .Where(p => p.PropertyType.IsGenericType &&
                    p.PropertyType.GetGenericTypeDefinition() == typeof(DbSet<>))
        .Select(p => p.PropertyType.GetGenericArguments()[0])
        .ToList();

    var tableNames = GetExistingTableNames(tempDb);

    foreach (var modelType in modelTypes)
    {
        var tableName = GetTableName(modelType);
        if (!tableNames.Contains(tableName, StringComparer.OrdinalIgnoreCase))
            continue; // Skip if table doesn't exist in Temp DB

        var genericMethod = method.MakeGenericMethod(modelType);
        genericMethod.Invoke(null, new object[] { mainDb, tempDb });
    }
}
private static string GetTableName(Type entityType)
{
    var entity = new AppDbContext().Model.FindEntityType(entityType);
    return entity?.GetTableName() ?? entityType.Name;
}

private static HashSet<string> GetExistingTableNames(DbContext db)
{
    var connection = db.Database.GetDbConnection();
    connection.Open();

    var command = connection.CreateCommand();
    command.CommandText = "SELECT name FROM sqlite_master WHERE type = 'table';";

    var tableNames = new HashSet<string>();
    using var reader = command.ExecuteReader();
    while (reader.Read())
    {
        tableNames.Add(reader.GetString(0));
    }

    return tableNames;
}
```


---

## 4️⃣ `SyncAllModels()`

```csharp
public static void SyncAllModels()
{
    using var mainDb = new AppDbContext();
    using var tempDb = new TempDbContext();

    var method = typeof(DbHelper).GetMethod(nameof(DbHelper.OptimizedSync));
```

📍 This variation **syncs everything in `TempDbContext`**, assuming all tables exist in both DBs.

---

```csharp
    var modelTypes = typeof(TempDbContext)
        .GetProperties()
        .Where(p => p.PropertyType.IsGenericType &&
                    p.PropertyType.GetGenericTypeDefinition() == typeof(DbSet<>))
        .Select(p => p.PropertyType.GetGenericArguments()[0]) // Get the T in DbSet<T>
        .ToList();
```

🧠 Gets all `DbSet<T>` types **from TempDbContext** instead of `AppDbContext`.

---

## 5️⃣ `SyncModels(params Type[] modelTypes)`

```csharp
public static void SyncModels(params Type[] modelTypes)
{
    using var mainDb = new AppDbContext();
    using var tempDb = new TempDbContext();

    var method = typeof(DbHelper).GetMethod(nameof(DbHelper.OptimizedSync));

    foreach (var modelType in modelTypes)
    {
        var genericMethod = method.MakeGenericMethod(modelType);
        genericMethod.Invoke(null, new object[] { mainDb, tempDb });
    }
}
```

🧠 Accepts a manual list of model types:

```csharp
SyncModels(typeof(User), typeof(Project), typeof(Task));
```

---

## 📊 Comparison Table

| Method                     | Syncs...                                 | Checks if Table Exists? | Uses Reflection? | Usage                           |
| -------------------------- | ---------------------------------------- | ----------------------- | ---------------- | ------------------------------- |
| `SyncExistingModelsOnly()` | All `DbSet<T>` from `AppDbContext`       | ✅ Yes                   | ✅ Yes            | Best for runtime-safe syncing   |
| `SyncAllModels()`          | All `DbSet<T>` from `TempDbContext`      | ❌ No                    | ✅ Yes            | Best for full temp-to-main sync |
| `SyncModels(params)`       | Only the explicitly provided model types | ❌ No                    | ✅ Yes            | Best for custom/manual sync     |

---

## ✅ Best Practices & Tips

💡 **Put all sync helpers in a single static class**: `DbHelper.cs`.

💡 Use `SyncExistingModelsOnly()` in most production scenarios — it's safe against missing tables.

💡 Consider wrapping `Invoke()` in a `try-catch` to log sync failures per model.

💡 You can even **extend with attributes**, e.g., `[Syncable]`, and filter models accordingly.

---
