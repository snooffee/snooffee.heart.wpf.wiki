# 🚀 **High-Performance Bulk Insert from SQLite to PostgreSQL in C# using Npgsql's Binary COPY**

When migrating data from SQLite to PostgreSQL, inserting **100,000+ rows** using individual SQL statements can be **painfully slow**. In this tutorial, you'll learn how to leverage PostgreSQL’s **`COPY`** command in **binary mode** to perform **massive data imports efficiently**.

---

## 🆘 Problem with the Original Code (Slow Insert)

The previous method used this approach:

```csharp
await cmd.ExecuteNonQueryAsync();
```

🔻 Drawbacks:

* ❌ Very slow for large datasets due to:

  * Thousands of parameterized INSERTs
  * Text-based SQL command construction
* ❌ Increases overhead per-row (network, parsing, planning)
* ❌ Not scalable

---

## ✅ Final Optimized Code Using COPY BINARY

Here’s your working and optimized code that uses `COPY` with **binary format**:

```csharp
public async Task InsertDicRowsAsync(string table, List<ColumnInfo> columns, List<Dictionary<string, object>> rows)
{
    if (rows.Count == 0) return;

    ValidateTableName(table);
    ValidateColumns(columns);

    await using var connection = new NpgsqlConnection(_connectionString);
    await connection.OpenAsync().ConfigureAwait(false);

    using var writer = connection.BeginBinaryImport(
        $"COPY \"{AppDbConfig.SchemaAzure}\".\"{table}\" ({string.Join(", ", columns.Select(c => $"\"{c.Name}\""))}) FROM STDIN (FORMAT BINARY)");

    foreach (var row in rows)
    {
        try
        {
            writer.StartRow();

            foreach (var col in columns)
            {
                object value = row.ContainsKey(col.Name) ? row[col.Name] ?? DBNull.Value : DBNull.Value;

                // 🕓 Convert "LastModified" string to DateTime
                if (col.Name.Equals("LastModified", StringComparison.OrdinalIgnoreCase)
                    && value is string strVal
                    && DateTime.TryParse(strVal, out var parsedDate))
                {
                    value = parsedDate;
                }

                // ❔ Handle nulls
                if (value == null || value == DBNull.Value)
                {
                    var clrType = GetClrTypeFromDataType(col.DataType);
                    writer.Write(DBNull.Value, MapClrTypeToNpgsqlDbType(clrType));
                }
                else
                {
                    // 🔁 Convert to float if column is 'real'
                    if (col.DataType.Equals("real", StringComparison.OrdinalIgnoreCase))
                    {
                        if (value is double d) value = (float)d;
                        else if (value is decimal dec) value = (float)dec;
                        else if (value is int i) value = (float)i;
                        else if (value is long l) value = (float)l;
                        else if (value is string s && float.TryParse(s, out var fParsed)) value = fParsed;
                        else if (!(value is float)) value = Convert.ToSingle(value);
                    }

                    writer.Write(value, MapClrTypeToNpgsqlDbType(value.GetType()));
                }
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine($"ROW: {row}");
            Console.WriteLine($"Error while printing data: {ex.Message}");
        }
    }

    await writer.CompleteAsync();
}
```

---

### 🧠 Helper: CLR Type Mapper

```csharp
private Type GetClrTypeFromDataType(string dataType)
{
    if (string.IsNullOrEmpty(dataType)) return typeof(string);

    switch (dataType.ToLower())
    {
        case "int":
        case "int32":
            return typeof(int);
        case "int64":
        case "long":
            return typeof(long);
        case "float":
        case "single":
            return typeof(float);
        case "double":
            return typeof(double);
        case "decimal":
            return typeof(decimal);
        case "bool":
        case "boolean":
            return typeof(bool);
        case "datetime":
        case "timestamp":
            return typeof(DateTime);
        case "string":
        default:
            return typeof(string);
    }
}
```

---

## 🔍 Explanation of Key Concepts

### 📌 `COPY ... FROM STDIN (FORMAT BINARY)`

✅ **Why it's used:**

* Directly streams binary data into PostgreSQL
* Bypasses SQL parsing and planning
* **Fastest** way to insert rows in bulk

🛡️ **Protection**:

* Table and column names are wrapped in quotes (`"`) to handle case-sensitivity and avoid SQL injection.

---

### 💡 `writer.StartRow()`

Marks the beginning of a new row. Failing to call this before writing values will throw:

> ❗ **Error**: `Npgsql.NpgsqlException: StartRow() must be called before writing column values.`

---

### 🕓 Date Parsing for `LastModified`

```csharp
if (col.Name.Equals("LastModified", ...) && value is string strVal && DateTime.TryParse(...))
```

✅ Ensures that timestamp values from SQLite strings are safely parsed into `DateTime` before being written to PostgreSQL’s `timestamp` field.

⚠️ If not parsed:

> **Error**: Invalid binary format for column `LastModified`.

---

### 🔁 Float/Real Conversions

```csharp
if (col.DataType.Equals("real", ...) { ... }
```

✅ Ensures conversion to `float` (`real` in PostgreSQL) from various types (`double`, `decimal`, `string`, etc.)

⚠️ Otherwise:

> **Error**: Cannot write value of type System.Decimal with handler for System.Single.

---

### ⚠️ Writing Nulls Safely

```csharp
writer.Write(DBNull.Value, MapClrTypeToNpgsqlDbType(clrType));
```

✅ Ensures type-safe nulls. If omitted, PostgreSQL may throw an error about:

> **Error**: `Cannot infer PostgreSQL type for CLR type null.`

---

## 🏁 Summary: Why This Version is Better

| Feature                  | Old Code                         | Final Code ✅                     |
| ------------------------ | -------------------------------- | -------------------------------- |
| Insert Speed             | ❌ Very slow (text insert)        | ✅ Ultra-fast (binary COPY)       |
| Error-prone string dates | ❌ May fail on timestamp mismatch | ✅ Converts `LastModified` safely |
| Type conversions         | ❌ No safety for `real`, etc.     | ✅ Handles float/decimal properly |
| Null handling            | ❌ Risky or untyped               | ✅ Type-safe NULLs                |
| Scalability              | ❌ Bad for >10k rows              | ✅ Designed for 1M+ rows          |

---

## 🧪 Test Suggestion

Try the following:

* Prepare a test table in PostgreSQL with columns:

  * `Id` (int), `Name` (text), `Value` (real), `LastModified` (timestamp)
* Use SQLite to extract and load 100,000+ rows
* Measure time difference between both methods
* Compare CPU/Memory in pgAdmin or `EXPLAIN`

---

## 🧩 Bonus Tip: Batched SQLite Reading

If SQLite is a bottleneck, consider reading and sending **rows in batches** of 5,000 or 10,000 instead of one huge list.



# 📘 What is **Npgsql’s Binary COPY**?

`COPY` is a **PostgreSQL-specific** command that imports/exports large volumes of data **very quickly**.

* ✅ Text COPY: Handles plain text (CSV-like) format
* ✅ **Binary COPY**: Transmits rows in a **compact, efficient binary format** (faster + smaller)
* 📦 Npgsql is the **.NET ADO.NET provider** for PostgreSQL, and it **supports Binary COPY** natively.

### ✅ Why Use `COPY BINARY` via Npgsql?

| Criteria          | Standard INSERT   | COPY (Text)       | COPY (Binary) ✅ |
| ----------------- | ----------------- | ----------------- | --------------- |
| Speed             | ❌ Slow            | ⚠️ Faster         | ✅ Fastest       |
| Network overhead  | ❌ High            | ⚠️ Medium         | ✅ Low           |
| Suitable for 1M+? | ❌ No              | ⚠️ With tuning    | ✅ Yes           |
| Format complexity | ✅ Easy            | ⚠️ Quoted strings | ❌ Complex       |
| Error resilience  | ✅ Easier to debug | ⚠️ Format errors  | ❌ Requires care |

> 🔥 **Ideal for migrating or syncing large datasets** like logs, records, analytics, etc.

---

## 🎯 Architecture Overview: SQLite ➜ Npgsql ➜ PostgreSQL

Here’s a **visual architecture diagram** of the process:

### 🧠 **Data Flow Diagram**

```
┌──────────────┐         ┌──────────────────────┐         ┌────────────────────┐
│              │         │                      │         │                    │
│  SQLite DB   ├────────►│  C# App (Your Code)  ├────────►│  PostgreSQL Server │
│ (.db file)   │         │ with Npgsql + COPY   │         │ using COPY BINARY  │
│              │         │                      │         │                    │
└─────▲────────┘         └──────────┬───────────┘         └────────┬───────────┘
      │                             │                                │
      │     Read rows as            │   StartBinaryImport()          │
      └────────────────────────────►│   StartRow() + Write(...)      │
                                    │   CompleteAsync()              │
                                    └────────────────────────────────►
```

### 🧩 Component Roles:

| Component              | Role                                                 |
| ---------------------- | ---------------------------------------------------- |
| **SQLite DB**          | Original data source (local, file-based)             |
| **C# App (Your Code)** | Reads rows, prepares data, and calls `COPY BINARY`   |
| **Npgsql**             | The PostgreSQL .NET driver with support for `COPY`   |
| **PostgreSQL Server**  | Receives and inserts rows using efficient binary I/O |

---

## 💡 How Npgsql COPY BINARY Works Under the Hood

1. **Connection**: You open an NpgsqlConnection to PostgreSQL.
2. **StartBinaryImport**: You initiate the `COPY ... FROM STDIN (FORMAT BINARY)` command.
3. **StartRow()**: You begin a new row using the binary protocol.
4. **Write(value, NpgsqlDbType)**: You write each column value **in binary form** (not text).
5. **CompleteAsync()**: You finalize the copy and flush the stream to PostgreSQL.

📦 Internally, this uses **Npgsql’s custom low-level binary protocol**, giving you performance that’s almost identical to PostgreSQL’s `COPY` from a local file.

---

## 🧪 When Should You Use Binary COPY?

✅ Recommended when:

* Inserting **>10,000 rows** (ideal for 100k+ rows)
* Migrating from SQLite, MySQL, CSVs, etc.
* Replacing slow ETL or ORM-based inserts
* Need to sync production systems efficiently

❌ Avoid if:

* You have only a few rows (< 1000)
* You don’t know the column types
* You need detailed error messages per row (COPY fails the whole batch)

---

## 🔐 Binary Format and Type Safety

Each column’s binary value must match PostgreSQL’s internal binary format.

✔️ Examples:

| PostgreSQL Type | Expected CLR Type |
| --------------- | ----------------- |
| `integer`       | `int`             |
| `real`          | `float`           |
| `text`          | `string`          |
| `timestamp`     | `DateTime`        |
| `boolean`       | `bool`            |

⚠️ Type mismatch will result in runtime errors like:

> `Cannot write value with handler for Single but got Decimal.`

---

## 🧭 Summary

| Feature                | COPY BINARY                          |
| ---------------------- | ------------------------------------ |
| Best for               | Bulk inserts (>10k rows)             |
| Speed                  | ⚡ Fastest option in PostgreSQL       |
| Supported in           | Npgsql (.NET driver)                 |
| Requires manual types? | ✅ Yes (must match column data types) |
| Learning curve         | ⚠️ Medium (binary format is strict)  |

---

