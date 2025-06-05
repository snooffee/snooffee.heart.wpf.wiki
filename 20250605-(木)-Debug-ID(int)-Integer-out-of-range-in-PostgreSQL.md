## **Why `SQLite` can store `25060513575137` in an `INTEGER`, but PostgreSQL's `int` cannot**.

---

### ✅ TL;DR

| Database       | Type      | Max Value                                  | Can store `25060513575137`? |
| -------------- | --------- | ------------------------------------------ | --------------------------- |
| **SQLite**     | `INTEGER` | Up to `9,223,372,036,854,775,807` (64-bit) | ✅ Yes                       |
| **PostgreSQL** | `int`     | Max `2,147,483,647` (32-bit)               | ❌ No                        |
| **PostgreSQL** | `bigint`  | Max `9,223,372,036,854,775,807` (64-bit)   | ✅ Yes                       |

---

### 🔸 SQLite `INTEGER`

* SQLite uses **dynamic typing**, and `INTEGER` is always **64-bit signed** (`long` in C#).

* So even if you write:

  ```sql
  CREATE TABLE MyTable (Id INTEGER PRIMARY KEY);
  ```

  It can store values up to:

  ```
  9,223,372,036,854,775,807
  ```

* Your value `25060513575137` fits easily.

---

### 🔸 PostgreSQL `int`

* PostgreSQL `int` = **32-bit signed integer**

* Max value:

  ```
  2,147,483,647
  ```

* Your value `25060513575137` is **way too large** → ❌ causes `integer out of range` error.

---

### ✅ How to fix it in PostgreSQL

If you're getting this error:

```
22003: integer out of range
```

👉 You must change the column type to `bigint` (64-bit).

---

### 🔧 In EF Core or manual migration:

```csharp
entity.Property(e => e.Id)
      .HasColumnType("BIGINT")
      .ValueGeneratedOnAdd();
```

Or in SQL migration:

```sql
ALTER TABLE MyTable
ALTER COLUMN Id TYPE BIGINT;
```

---

### ✅ Summary

* **SQLite `INTEGER`** = 64-bit (`long`)
* **PostgreSQL `int`** = 32-bit → Too small
* Use **`bigint`** in PostgreSQL to match behavior and store large numbers like timestamps

---

## Fix the PostgreSQL Table ID Property Type

-  `_ when type == typeof(int) => "INTEGER",` to `BIGINT`

```csharp
private static string MapType(Type type)
{
    return type switch
    {
        _ when type == typeof(int) => "BIGINT",
        _ when type == typeof(long) => "BIGINT",
        _ when type == typeof(double) => "DOUBLE PRECISION",
        _ when type == typeof(float) => "REAL",
        _ when type == typeof(string) => "TEXT",
        _ when type == typeof(bool) => "BOOLEAN",
        _ when type == typeof(DateTime) => "TIMESTAMP",
        _ when type == typeof(byte[]) => "BYTEA",
        _ => "TEXT"
    };
}


public async Task CreateTableAsync(NpgsqlConnection connection, string tableName, Dictionary<string, Type> columns)
{
    var columnDefs = columns.Select(kv =>
        kv.Key.Equals("Id", StringComparison.OrdinalIgnoreCase)
            ? $"\"{kv.Key}\" {MapType(kv.Value)} PRIMARY KEY"
            : $"\"{kv.Key}\" {MapType(kv.Value)}");

    var sql = $"CREATE TABLE \"{AppDbConfig.SchemaAzure}\".\"{tableName}\" ({string.Join(", ", columnDefs)});";

    await using var cmd = new NpgsqlCommand(sql, connection);
    await cmd.ExecuteNonQueryAsync().ConfigureAwait(false);
}

```
