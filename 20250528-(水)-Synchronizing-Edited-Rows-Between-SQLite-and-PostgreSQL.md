# 🧠 Synchronizing Edited Rows Between SQLite and PostgreSQL in C\#

This tutorial walks through how to **synchronize edited data rows from SQLite to PostgreSQL**, handle **conflict resolution**, and ensure both databases are in sync. It uses a working `OnApplyAsync()` method that performs all the needed operations step by step.

---

## ✅ Overview of Goals

1. Sync only rows marked `IsEdited = 1` in SQLite.
2. Compare timestamps to resolve data conflicts.
3. Push inserts/updates to PostgreSQL.
4. Mark synced rows clean (`IsEdited = 0`) in both databases.
5. Pull missing or newer data from PostgreSQL to update SQLite.

---

## ✅ Summary Checklist

| Check           | Description                                                              |
| --------------- | ------------------------------------------------------------------------ |
| ✅ Column name   | Must be exactly `"IsEdited"` (quoted if mixed-case or uppercase in PG)   |
| ✅ Row ID exists | `rowIds` list must contain valid, existing `Id` values                   |
| ✅ Matching type | `Id` must be INTEGER in both databases                                   |
| ✅ Casing        | Table/column names are case-sensitive when quoted in PostgreSQL          |
| ✅ Logging       | Use logging or `Console.WriteLine` to confirm query and parameter values |
| ✅ Manual test   | Test your `UPDATE` query manually in pgAdmin or psql before automating   |

---

## ✅ Code Walkthrough: `OnApplyAsync()`

```csharp
private async Task OnApplyAsync()
```

* This is the main method to call when syncing data.

```csharp
string sqlitePath = Path.Combine(AppDbConfig.DbDirectory, AppDbConfig.DbName);
string postgresConnStr = AppDbConfig.PostgresConnectionString;
```

* Load DB paths and connection strings.

```csharp
var sqliteReader = new SqliteReaderHelper(sqlitePath);
var pgUploader = new PostgresUploader(postgresConnStr);
var pgDownloader = new PostgresDownloader(postgresConnStr);
```

* Initialize your database helpers.

```csharp
var tables = await pgDownloader.GetAllTableNamesAsync();
```

* Fetch all PostgreSQL table names.

```csharp
if (table == "__EFMigrationsHistory" || table == "__EFMigrationsLock")
    continue;
```

* Skip Entity Framework internal tables.

```csharp
var columns = await pgDownloader.GetColumnTypesAsync(table);
```

* Retrieve column metadata for dynamic queries.

```csharp
var editedRows = sqliteReader.ReadEditedRows(table);
if (editedRows.Count == 0) continue;
```

* Read only rows where `IsEdited = 1` in SQLite.

```csharp
var editedRowIds = editedRows.Select(r => Convert.ToInt32(r["Id"])).ToList();
```

* Extract the list of IDs to update.

```csharp
var pgRows = await pgDownloader.ReadAllRowsAsync(table);
```

* Get all rows from PostgreSQL.

```csharp
var pgRowsDict = new Dictionary<object, Dictionary<string, object>>();
foreach (var pgRow in pgRows)
{
    pgRowsDict[pgRow["Id"]] = pgRow;
}
```

* Create fast lookup dictionary for PostgreSQL rows.

```csharp
foreach (var localRow in editedRows)
```

* Iterate through locally edited rows.

```csharp
var id = localRow["Id"];
if (pgRowsDict.TryGetValue(id, out var pgRow))
```

* If the row exists in PostgreSQL, compare timestamps.

```csharp
if (pgTimestamp > localTimestamp)
```

* PostgreSQL has newer data, skip updating and mark local as clean.

```csharp
await pgUploader.UpdateRowAsync(table, columns, localRow);
```

* Local data is newer: update PostgreSQL.

```csharp
await pgUploader.InsertRowAsync(table, columns, localRow);
```

* Row not found in PostgreSQL: insert it.

```csharp
sqliteReader.ResetIsEditedFlag(table, editedRowIds);
await pgUploader.ResetIsEditedFlagAsync(table, editedRowIds);
```

* Mark synced rows as clean (IsEdited = 0) in both databases.

```csharp
foreach (var pgRow in pgRows)
```

* Pull any missing or newer rows from PostgreSQL.

```csharp
var localRow = sqliteReader.GetRowById(table, id);
if (localRow == null)
    sqliteReader.InsertRow(table, columns, pgRow, isEdited: 0);
```

* Insert missing PostgreSQL row into SQLite.

```csharp
if (pgTimestamp > localTimestamp)
    sqliteReader.UpdateRow(table, columns, pgRow);
```

* PostgreSQL row is newer: update local SQLite.

---

## ✅ `ResetIsEditedFlagAsync` Method Explanation

```csharp
public async Task ResetIsEditedFlagAsync(string tableName, List<int> rowIds)
{
    if (rowIds == null || rowIds.Count == 0)
        return;

    using var conn = new NpgsqlConnection(_connectionString);
    await conn.OpenAsync();
    using var transaction = await conn.BeginTransactionAsync();

    var paramNames = new List<string>();
    var cmd = new NpgsqlCommand
    {
        Connection = conn,
        Transaction = transaction
    };

    for (int i = 0; i < rowIds.Count; i++)
    {
        var paramName = "@id" + i;
        paramNames.Add(paramName);
        cmd.Parameters.AddWithValue(paramName, rowIds[i]);
    }

    cmd.CommandText = $"UPDATE \"{tableName}\" SET \"IsEdited\" = 0 WHERE \"Id\" IN ({string.Join(", ", paramNames)})";

    int affected = await cmd.ExecuteNonQueryAsync();
    await transaction.CommitAsync();

    Console.WriteLine($"[PostgreSQL] Updated {affected} rows in table: {tableName}");
}
```

### 🔍 Key Points:

* Uses **parameterized `IN` clause** to safely reset multiple rows.
* Double quotes `"Table"` and `"Column"` are used to preserve **case sensitivity**.
* Uses a **single `UPDATE` query** to avoid repetitive round-trips.

---

## ✅ Conclusion

This `OnApplyAsync()` method represents a complete, **conflict-aware**, two-way synchronization routine between SQLite and PostgreSQL. It handles:

* Edited row uploads
* Conflict resolution by timestamp
* Insert/update handling
* Cleanup (`IsEdited = 0`) in both DBs
* Backfill from PostgreSQL to SQLite

This system is ready for production workflows with minimal tuning.

---
