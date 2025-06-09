## ✅  `CreateTableAsync` with Composite Primary Key

```csharp
public async Task CreateTableAsync(
    NpgsqlConnection connection,
    string tableName,
    Dictionary<string, Type> columns,
    List<string> primaryKeys) // 👈 Pass list of primary key columns here
{
    // 🧱 1. Generate column definitions like: "Id" INTEGER, "Spec" TEXT
    var columnDefs = columns.Select(kv =>
        $"\"{kv.Key}\" {MapType(kv.Value)}"); // ✨ Escapes column names

    // 🔑 2. Generate PRIMARY KEY ("Id", "Spec")
    var pkClause = $"PRIMARY KEY ({string.Join(", ", primaryKeys.Select(k => $"\"{k}\""))})";

    // 🧾 3. Final SQL to create the table with composite PK
    var sql = $"""
        CREATE TABLE "{AppDbConfig.SchemaAzure}"."{tableName}" (
            {string.Join(", ", columnDefs)},
            {pkClause}
        );
        """;

    // 🚀 4. Execute SQL
    await using var cmd = new NpgsqlCommand(sql, connection);
    await cmd.ExecuteNonQueryAsync().ConfigureAwait(false);
}
```

---

## 📘 Explanation

| Line                               | Explanation                                                                            |
| ---------------------------------- | -------------------------------------------------------------------------------------- |
| `Dictionary<string, Type> columns` | This holds your column name and its .NET type (e.g. `"Id"` → `typeof(long)`).          |
| `List<string> primaryKeys`         | This allows flexible specification of composite primary keys (e.g., `["Id", "Spec"]`). |
| `MapType(kv.Value)`                | This converts C# type to a PostgreSQL-compatible type (see below).                     |
| `string.Join(", ", columnDefs)`    | Joins all column definitions separated by commas.                                      |
| `PRIMARY KEY (...)`                | Defined at the **table level**, required for composite keys.                           |

---

## 🧠 Sample `MapType()` Function

If you don’t have `MapType()` yet, here’s a simple version:

```csharp
private string MapType(Type type)
{
    if (type == typeof(int) || type == typeof(int?)) return "INTEGER";
    if (type == typeof(long) || type == typeof(long?)) return "BIGINT";
    if (type == typeof(string)) return "TEXT";
    if (type == typeof(double) || type == typeof(double?)) return "DOUBLE PRECISION";
    if (type == typeof(DateTime) || type == typeof(DateTime?)) return "TIMESTAMP";
    if (type == typeof(bool) || type == typeof(bool?)) return "BOOLEAN";
    throw new NotSupportedException($"Unsupported type: {type.FullName}");
}
```

---

## ✅ Example Usage

```csharp
var columns = new Dictionary<string, Type>
{
    ["Id"] = typeof(long),
    ["Spec"] = typeof(string),
    ["Title"] = typeof(string),
    ["Thickness"] = typeof(double),
    ["Qty"] = typeof(double),
    ["LastModified"] = typeof(DateTime)
};

var primaryKeys = new List<string> { "Id", "Spec" };

await CreateTableAsync(connection, "EnvAxbimuCommon", columns, primaryKeys);
```

---

## ✅ **With Index Creation**

```csharp
public async Task CreateTableAsync(
    NpgsqlConnection connection,
    string tableName,
    Dictionary<string, Type> columns
) 
{
    List<string> primaryKeys = new List<string> { "Id", "Spec" };

    // 🧹 Drop table if it already exists
    var dropSql = $"""
        DROP TABLE IF EXISTS "{AppDbConfig.SchemaAzure}"."{tableName}";
    """;
    await using (var dropCmd = new NpgsqlCommand(dropSql, connection))
    {
        await dropCmd.ExecuteNonQueryAsync().ConfigureAwait(false);
    }

    // 🧱 1. Generate column definitions like: "Id" INTEGER, "Spec" TEXT
    var columnDefs = columns.Select(kv =>
        $"\"{kv.Key}\" {MapType(kv.Value)}"); // ✨ Escapes column names

    // 🔑 2. Generate PRIMARY KEY ("Id", "Spec")
    var pkClause = $"PRIMARY KEY ({string.Join(", ", primaryKeys.Select(k => $"\"{k}\""))})";

    // 🧾 3. Final SQL to create the table with composite PK
    var sql = $"""
        CREATE TABLE "{AppDbConfig.SchemaAzure}"."{tableName}" (
            {string.Join(", ", columnDefs)},
            {pkClause}
        );
        """;

    // 🚀 4. Execute SQL
    await using var cmd = new NpgsqlCommand(sql, connection);
    await cmd.ExecuteNonQueryAsync().ConfigureAwait(false);

    // 🔍 5. Create indexes on individual columns to improve query performance
    foreach (var col in primaryKeys)
    {
        var indexName = $"idx_{tableName.ToLower()}_{col.ToLower()}";
        var indexSql = $"""
            CREATE INDEX IF NOT EXISTS "{indexName}"
            ON "{AppDbConfig.SchemaAzure}"."{tableName}"("{col}");
            """;

        await using var indexCmd = new NpgsqlCommand(indexSql, connection);
        await indexCmd.ExecuteNonQueryAsync().ConfigureAwait(false);
    }
}
```

---

### 📌 What This Code Does

| Step      | Explanation                                                                                                                                  |
| --------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| 🧱 Step 1 | Builds each column definition from `columns` dictionary.                                                                                     |
| 🔑 Step 2 | Builds a composite primary key clause: `PRIMARY KEY ("Id", "Spec")`.                                                                         |
| 🧾 Step 3 | Forms the full `CREATE TABLE` SQL string.                                                                                                    |
| 🚀 Step 4 | Executes the `CREATE TABLE` SQL using `NpgsqlCommand`.                                                                                       |
| 🔍 Step 5 | Creates separate indexes on `"Id"` and `"Spec"` **individually**, which helps with performance when filtering or joining by just one column. |

---

### 📊 Why Add Indexes on Primary Key Columns?

Even though PostgreSQL automatically creates a **composite index** for primary keys (`(Id, Spec)`), it only helps when queries filter by **both** columns in that order. If you often filter using **only `Id`** or **only `Spec`**, these additional **individual indexes** help significantly.

