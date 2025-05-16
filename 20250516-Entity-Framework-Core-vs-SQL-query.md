# 📦 EF Core Setup (Object-Oriented Way)

> 💬 “EF Core helps us talk to the database using C# classes instead of raw SQL commands. It’s like asking nicely with C# instead of yelling with SQL.” 😄

---

### 🛠 Step 1: Get Database Path & Table Name

```csharp
string tempDbPath = Path.Combine(tempFolderPath, AppDbConfig.TempDbName);  // 🗂 Create full path to database file
string tableName = DbHelper.GetTableNameFromDbSet<T>();  // 📋 Get table name based on the generic type
```

---

### 📥 Step 2: Load Data From Database

```csharp
await LoadDataFromDatabaseAsync(whereCondition, TitleText, "Spec", "temp");
```

🧠 `LoadDataFromDatabaseAsync` is our **magic method** to pull data from the database!

---

### 🧙‍♂️ Step 3: The Magic Method — LoadDataFromDatabaseAsync

```csharp
private async Task<List<T>> LoadDataFromDatabaseAsync<T>(
    Expression<Func<T, bool>> whereCondition,
    string titleText,
    string spec,
    string temp = null
) where T : class, new()
{
    using var dbContext = new AppDbContext(temp);  // 🎒 Think of this as opening your database notebook

    dbContext.Database.EnsureCreated();  // ✏️ Make sure the database is ready to use (created if it doesn’t exist)

    var query = DbHelper.GetQuery(whereCondition, titleText, spec);  // 🕵️ Build a query (like a search filter)
    var result = await DbHelper.FetchDataAsync(dbContext, query);  // 🔍 Use the query to fetch the data

    return result ?? new List<T>();  // 📦 Return the data, or an empty box if nothing is found
}
```

---

### 🧩 Build a Search Filter — `GetQuery`

```csharp
public static Expression<Func<T, bool>> GetQuery<T>(
    Expression<Func<T, bool>> whereCondition,
    string TitleText,
    string spec
) where T : class
{
    return whereCondition ?? (item => EF.Property<string>(item, spec) == TitleText);
}
```

📚 **Explanation**:

* ✅ If `whereCondition` is already provided: use it.
* 🧠 If not, use: `"Get all rows where the column [spec] equals the value [TitleText]"`.
* 🧬 `EF.Property<string>(item, spec)` allows you to **dynamically access a property by name** (like opening a specific tab in a notebook 📒).

---

### 🔍 Fetch the Data — `FetchDataAsync`

```csharp
public static async Task<List<T>> FetchDataAsync<T>(
    AppDbContext dbContext,
    Expression<Func<T, bool>> query
) where T : class
{
    return await dbContext.Set<T>().Where(query).ToListAsync();
}
```

🧠 Think of this like:

> “Hey database, give me all the students that match this filter — and bring it back as a list.”

---

# 🛠 Setup Raw SQLite (SQL Command Way)

> 💬 “This way uses **SQL directly** like writing instructions to a robot. It's fast and simple, but more manual.”

---

### 🧾 Step 1: Setup & Filter

```csharp
string tempDbPath = Path.Combine(tempFolderPath, AppDbConfig.TempDbName);
string tableName = DbHelper.GetTableNameFromDbSet<T>();

var filters = new Dictionary<string, object>
{
    { "Spec", TitleText }
};

await DbHelper.LoadDataAsync<T>(tempDbPath, tableName, filters);
```

---

### 🔄 Load Data Using SQL — `LoadDataAsync`

```csharp
public static async Task<List<T>> LoadDataAsync<T>(
    string dbPath,
    string tableName,
    Dictionary<string, object>? filters = null
) where T : class, new()
{
    var list = new List<T>();
    using var connection = new SQLiteConnection($"Data Source={dbPath}");
    await connection.OpenAsync();  // 🔓 Open the database

    string query = $"SELECT * FROM {tableName}";  // 🧾 Start building SQL query

    // 🔍 Add WHERE clause if filters exist
    if (filters != null && filters.Count > 0)
    {
        string whereClause = string.Join(" AND ", filters.Keys.Select(key => $"{key} = @{key}"));
        query += $" WHERE {whereClause}";
    }

    using var command = new SQLiteCommand(query, connection);

    // 🧱 Add filter parameters to SQL command
    if (filters != null)
    {
        foreach (var kvp in filters)
        {
            command.Parameters.AddWithValue($"@{kvp.Key}", kvp.Value);
        }
    }

    using var reader = await command.ExecuteReaderAsync();

    // 🔄 Read each row and fill it into objects
    while (await reader.ReadAsync())
    {
        var obj = new T();
        foreach (var prop in typeof(T).GetProperties())
        {
            if (!reader.HasColumn(prop.Name) || reader[prop.Name] is DBNull) continue;
            prop.SetValue(obj, Convert.ChangeType(reader[prop.Name], prop.PropertyType));
        }
        list.Add(obj);
    }

    return list;
}
```

---

### 🧰 Helper — Check If Column Exists

```csharp
public static bool HasColumn(this DbDataReader reader, string columnName)
{
    for (int i = 0; i < reader.FieldCount; i++)
    {
        if (reader.GetName(i).Equals(columnName, StringComparison.OrdinalIgnoreCase))
            return true;
    }
    return false;
}
```

---

# 🆚 EF Core vs Raw SQLite — What's the Difference?

| Feature           | EF Core (Method A) 🧙‍♂️ | Raw SQLite (Method B) 🤖 |
| ----------------- | ------------------------ | ------------------------ |
| Query Style       | Object-oriented (LINQ)   | SQL text-based           |
| Safety            | Type-safe                | Risk of typo errors      |
| Flexibility       | Easy with relationships  | Good for flat tables     |
| Performance       | Good for complex logic   | Faster for simple access |
| Beginner Friendly | Easier to read           | Requires SQL knowledge   |

---



## 🅰 Method A – **Entity Framework Core (EF Core)**

### 🔧 Characteristics:

* **Uses LINQ** and **expression trees**.
* **Abstracts SQL** — developers write in C#, and EF translates it to SQL.
* **Relies on a DbContext** (`AppDbContext`) connected to a database.
* **Returns strongly-typed results** with tracked entities (if tracking is enabled).

### ✅ Pros:

* **Type-safe**: Refactoring support, compile-time checking.
* **Cleaner and more readable** with LINQ.
* **Easier to extend and maintain** complex conditions with lambda expressions.
* **Supports relationships (navigation properties)** easily.

### ❌ Cons:

* Slight **performance overhead** compared to raw SQL, especially for simple queries.
* Requires setup of `DbContext`, entity mappings, and sometimes migrations.

---

## 🅱 Method B – **Raw SQLite + Reflection**

### 🔧 Characteristics:

* **Direct SQL query** execution using `System.Data.SQLite`.
* Builds a raw `SELECT * FROM ... WHERE` query dynamically.
* **Uses reflection** to manually populate object properties.

### ✅ Pros:

* **Lightweight**: No EF overhead, useful for embedded or temp databases.
* **Simple deployment**: No EF migrations or tracking setup needed.
* **Great for ad-hoc, quick data access** (e.g., temp SQLite files).

### ❌ Cons:

* **Not type-safe**: No compile-time query validation (prone to SQL or mapping errors).
* **Manual property mapping**: Uses reflection which is slower and error-prone.
* **No automatic support for relationships, validation, or complex query logic**.

---

## 🔍 Side-by-Side Comparison:

| Feature                 | Method A (EF Core)                     | Method B (Raw SQLite)                |
| ----------------------- | -------------------------------------- | ------------------------------------ |
| Query style             | LINQ Expression                        | Raw SQL string                       |
| Compile-time validation | ✅ Yes                                  | ❌ No                                 |
| Performance             | ⚠️ Slight overhead                     | ✅ Faster for simple queries          |
| Complexity support      | ✅ Complex queries/nested relationships | ❌ Basic queries only                 |
| Setup required          | `DbContext`, entity mapping            | Minimal setup                        |
| Use case                | Production-grade relational access     | Lightweight/temporary/local data ops |
| Data mapping            | Auto with tracked entities             | Manual via reflection                |

---

## ✅ When to Use Each?

* **Use Method A (EF Core)** if:

  * You want a robust, maintainable, type-safe ORM layer.
  * You are working with a complex relational schema.
  * You need features like lazy loading, change tracking, or migrations.

* **Use Method B (Raw SQLite)** if:

  * You’re working with a **temporary database** (e.g., runtime SQLite file).
  * You need **maximum control and performance** for quick operations.
  * You want a **lightweight solution** without EF setup.

---

# Setup EF Core
```csharp
string tempDbPath = Path.Combine(tempFolderPath, AppDbConfig.TempDbName);
string tableName = DbHelper.GetTableNameFromDbSet<T>();

await LoadDataFromDatabaseAsync(whereCondition, TitleText, "Spec", "temp");

```
```csharp
private async Task<List<T>> LoadDataFromDatabaseAsync<T>(Expression<Func<T, bool>> whereCondition, string titleText, string spec, string temp=null) where T : class, new()
{
    using var dbContext = new AppDbContext(temp);

    // Ensure that the database is created if it doesn't already exist.
    // This is important for ensuring that the application is connected to a valid database.
    dbContext.Database.EnsureCreated();

    // Generate the query expression, which can be used to filter data based on the given condition or a default one.
    var query = DbHelper.GetQuery(whereCondition, titleText, spec);
    var result = await DbHelper.FetchDataAsync(dbContext, query);

    return result ?? new List<T>();

}
```
```csharp
public static Expression<Func<T, bool>> GetQuery<T>(Expression<Func<T, bool>> whereCondition, string TitleText, string spec) where T : class
{
    // If the whereCondition is provided, use it, otherwise use the default query filtering by 'Spec' property and TitleText.
    // The 'EF.Property<string>(item, "Spec")' accesses the 'Spec' property dynamically using Entity Framework's reflection-based method.
    // This method allows the application to create an expression that matches the 'Spec' property against the 'TitleText' value.
    return whereCondition ?? (item => EF.Property<string>(item, spec) == TitleText);
}
public static async Task<List<T>> FetchDataAsync<T>(AppDbContext dbContext, Expression<Func<T, bool>> query) where T : class
{
    // The `dbContext.Set<T>()` method provides access to the DbSet of the entity type T.
    // It represents a collection of entities that can be queried from the database.
    // `Where(query)` applies the filter expression to the DbSet, ensuring that only the records matching the query are retrieved.
    // The `ToListAsync()` method executes the query asynchronously and returns the result as a list.
    return await dbContext.Set<T>().Where(query).ToListAsync();
}
```


---

# Setup Raw SQLite 
```csharp
string tempDbPath = Path.Combine(tempFolderPath, AppDbConfig.TempDbName);
string tableName = DbHelper.GetTableNameFromDbSet<T>();

var filters = new Dictionary<string, object>
{
    { "Spec", TitleText }
};
await DbHelper.LoadDataAsync<T>(tempDbPath, tableName, filters);
```
```csharp
public static async Task<List<T>> LoadDataAsync<T>(string dbPath, string tableName, Dictionary<string, object>? filters = null) where T : class, new()
{
    var list = new List<T>();

    using var connection = new SQLiteConnection($"Data Source={dbPath}");
    await connection.OpenAsync();

    // Build query with optional WHERE clause
    string query = $"SELECT * FROM {tableName}";

    if (filters != null && filters.Count > 0)
    {
        string whereClause = string.Join(" AND ", filters.Keys.Select(key => $"{key} = @{key}"));
        query += $" WHERE {whereClause}";
    }

    using var command = new SQLiteCommand(query, connection);

    // Add parameters if filters are provided
    if (filters != null)
    {
        foreach (var kvp in filters)
        {
            command.Parameters.AddWithValue($"@{kvp.Key}", kvp.Value);
        }
    }

    using var reader = await command.ExecuteReaderAsync();

    while (await reader.ReadAsync())
    {
        var obj = new T();
        foreach (var prop in typeof(T).GetProperties())
        {
            if (!reader.HasColumn(prop.Name) || reader[prop.Name] is DBNull) continue;
            prop.SetValue(obj, Convert.ChangeType(reader[prop.Name], prop.PropertyType));
        }
        list.Add(obj);
    }

    return list;
}


public static bool HasColumn(this DbDataReader reader, string columnName)
{
    for (int i = 0; i < reader.FieldCount; i++)
    {
        if (reader.GetName(i).Equals(columnName, StringComparison.OrdinalIgnoreCase))
            return true;
    }
    return false;
}
```