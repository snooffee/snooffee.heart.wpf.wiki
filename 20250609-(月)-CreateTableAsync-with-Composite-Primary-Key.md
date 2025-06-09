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

