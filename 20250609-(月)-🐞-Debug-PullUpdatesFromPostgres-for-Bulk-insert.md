## 📋 Summary: Sync PostgreSQL to SQLite

This implementation is designed to **synchronize data from a PostgreSQL source** into a **local SQLite database**, ensuring:

* 🔄 Existing rows are updated if PostgreSQL has newer data
* 🆕 New rows are efficiently bulk inserted
* ⚡ Optimized with transaction batching for performance

This is particularly useful in **offline-first applications** where data is periodically pulled from a central server and stored locally.

---

## 🧩 PullUpdatesFromPostgres – Core Sync Logic

```csharp
/// <summary>
/// Synchronizes rows from a PostgreSQL source into a local SQLite table.
/// It inserts new rows and updates existing ones only if the PostgreSQL version is newer.
/// </summary>
/// <param name="table">The name of the table to sync.</param>
/// <param name="columns">The schema information of the table columns.</param>
/// <param name="pgRows">The full row set from PostgreSQL as dictionaries.</param>
/// <param name="sqliteReader">Helper class to interact with SQLite.</param>
public static async Task PullUpdatesFromPostgres(
    string table,
    List<ColumnInfo> columns,
    IEnumerable<Dictionary<string, object>> pgRows,
    SqliteReaderHelper sqliteReader)
{
    var allRows = pgRows.ToList();
    var pgIds = allRows.Select(r => Convert.ToInt64(r["Id"])).ToList(); // 📌 Extract all IDs from PostgreSQL rows

    var rowsToInsert = new List<Dictionary<string, object>>();
    var rowsToUpdate = new List<Dictionary<string, object>>();

    // 🚦 Step 1: Determine which rows to insert or update
    foreach (var row in allRows)
    {
        var id = Convert.ToInt64(row["Id"]);
        var localRow = sqliteReader.GetRowById(table, id);

        if (localRow == null)
        {
            // 🆕 Row does not exist locally; prepare for insertion
            rowsToInsert.Add(row);
        }
        else if (IsPostgresNewer(row, localRow))
        {
            // 🔁 PostgreSQL has a newer version; prepare for update
            rowsToUpdate.Add(row);
        }
    }

    // 📥 Step 2: Insert new rows in bulk for performance
    if (rowsToInsert.Count > 0)
    {
        await sqliteReader.InsertDicRowsAsync(table, columns, rowsToInsert);
    }

    // ✏️ Step 3: Update existing rows individually
    foreach (var updateRow in rowsToUpdate)
    {
        sqliteReader.UpdateRow(table, columns, updateRow);
    }
}
```

---

## 🚀 InsertDicRowsAsync – Bulk Insert into SQLite

```csharp
/// <summary>
/// Bulk inserts dictionary-based rows into a SQLite table using batched transactions.
/// </summary>
/// <param name="table">Target table name.</param>
/// <param name="columns">Column metadata including names and types.</param>
/// <param name="rows">List of row data dictionaries to insert.</param>
public async Task InsertDicRowsAsync(string table, List<ColumnInfo> columns, List<Dictionary<string, object>> rows)
{
    if (rows.Count == 0) return;

    const int batchSize = 500; // ⚙️ Adjust this for performance tuning

    using var connection = GetConnection();
    await connection.OpenAsync();

    for (int i = 0; i < rows.Count; i += batchSize)
    {
        var batch = rows.Skip(i).Take(batchSize).ToList();

        using var transaction = connection.BeginTransaction();

        foreach (var row in batch)
        {
            // 🧱 Build parameterized insert command
            var columnNames = string.Join(", ", columns.Select(c => $"\"{c.Name}\""));
            var paramNames = string.Join(", ", columns.Select(c => $"@{c.Name}"));

            using var command = connection.CreateCommand();
            command.CommandText = $"INSERT INTO \"{table}\" ({columnNames}) VALUES ({paramNames})";

            // 🔄 Populate parameters
            foreach (var col in columns)
            {
                object value = row.ContainsKey(col.Name) ? row[col.Name] ?? DBNull.Value : DBNull.Value;

                // 🕒 Handle datetime conversion
                if (col.Name.Equals("LastModified", StringComparison.OrdinalIgnoreCase)
                    && value is string strVal
                    && DateTime.TryParse(strVal, out var parsedDate))
                {
                    value = parsedDate;
                }

                command.Parameters.Add(new SqliteParameter($"@{col.Name}", value ?? DBNull.Value));
            }

            await command.ExecuteNonQueryAsync();
        }

        await transaction.CommitAsync(); // ✅ Commit the batch as a single transaction
    }
}
```

---

## 🛠 UpdateRow – Individual Row Update in SQLite

```csharp
/// <summary>
/// Updates a single row in the local SQLite database based on primary key.
/// </summary>
/// <param name="table">Table name.</param>
/// <param name="columns">Table schema definition.</param>
/// <param name="rowData">Row data to update.</param>
public void UpdateRow(string table, List<ColumnInfo> columns, Dictionary<string, object> rowData)
{
    try
    {
        using var conn = GetConnection();
        var sql = BuildUpdateSql(table, columns); // 🔧 Dynamically construct SQL
        using var cmd = CreateUpdateCommand(conn, sql, columns, rowData);
        cmd.ExecuteNonQuery(); // 🚨 Assumes the row exists and has a valid PK
    }
    catch (Exception ex)
    {
        Console.WriteLine($"[SQLite UpdateRow Error] Table: {table}, Message: {ex.Message}");
        throw;
    }
}
```

---

## 💡 Developer Notes

| 🔖 Feature           | Description                                                                   |
| -------------------- | ----------------------------------------------------------------------------- |
| **Parameterization** | Prevents SQL injection and handles type safety.                               |
| **Batched Inserts**  | Transactions around batches greatly improve performance over per-row inserts. |
| **Data Consistency** | Uses `LastModified` field to determine which row is more recent.              |
| **Extensibility**    | Easy to support additional types or transformation logic via `ColumnInfo`.    |
| **Error Handling**   | Basic exception logging for update failures (consider expanding).             |

---

## 📎 Optional Enhancements

* Add logging of how many rows were inserted/updated.
* Support `INSERT OR REPLACE` or `UPSERT` for update logic simplification.
* Optimize `GetRowById` calls with bulk `SELECT` if latency is an issue.

---

