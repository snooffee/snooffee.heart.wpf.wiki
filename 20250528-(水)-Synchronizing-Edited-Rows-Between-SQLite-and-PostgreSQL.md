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


# 🧠 Comprehensive Tutorial: Synchronizing Edited Rows Between SQLite and PostgreSQL in C\#

This tutorial provides a detailed walkthrough for implementing a robust synchronization mechanism between a local SQLite database and a remote PostgreSQL database using C#. The focus is on:

* Identifying and syncing rows marked as edited (`IsEdited = 1`) in SQLite.
* Resolving conflicts based on timestamps.
* Updating or inserting records in PostgreSQL accordingly.
* Resetting the `IsEdited` flag in both databases post-synchronization.
* Pulling newer or missing records from PostgreSQL to update SQLite.

---

## ✅ Prerequisites

* Familiarity with C# and asynchronous programming.
* Understanding of SQLite and PostgreSQL databases.
* Access to both SQLite and PostgreSQL instances.
* Necessary NuGet packages installed:

  * `Microsoft.Data.Sqlite`
  * `Npgsql`

---

## ✅ Summary Checklist

| Check           | Description                                                                  |
| --------------- | ---------------------------------------------------------------------------- |
| ✅ Column name   | Ensure the column is named exactly `"IsEdited"` (quoted in SQL if necessary) |
| ✅ Row ID exists | `rowIds` list must contain valid, existing `Id` values                       |
| ✅ Matching type | `Id` must be of INTEGER type in both databases                               |
| ✅ Casing        | Table and column names are case-sensitive when quoted in PostgreSQL          |
| ✅ Logging       | Implement logging to confirm query execution and parameter values            |
| ✅ Manual test   | Test your `UPDATE` queries manually in both databases to ensure correctness  |

---

## ✅ Code Walkthrough: `OnApplyAsync()`

The `OnApplyAsync` method orchestrates the synchronization process. Here's a step-by-step explanation:

### 1. Initialize Paths and Connections

```csharp
string sqlitePath = Path.Combine(AppDbConfig.DbDirectory, AppDbConfig.DbName);
string postgresConnStr = AppDbConfig.PostgresConnectionString;
```

* **Purpose**: Define the file path for the SQLite database and the connection string for PostgreSQL.

### 2. Instantiate Helper Classes

```csharp
var sqliteReader = new SqliteReaderHelper(sqlitePath);
var pgUploader = new PostgresUploader(postgresConnStr);
var pgDownloader = new PostgresDownloader(postgresConnStr);
```

* **Purpose**: Create instances of helper classes to interact with SQLite and PostgreSQL databases.

### 3. Retrieve Table Names from PostgreSQL

```csharp
var tables = await pgDownloader.GetAllTableNamesAsync();
```

* **Purpose**: Fetch all table names from PostgreSQL to determine which tables need synchronization.

### 4. Iterate Through Tables

```csharp
foreach (var table in tables)
{
    // Skip EF Core internal tables
    if (table == "__EFMigrationsHistory" || table == "__EFMigrationsLock")
        continue;
```

* **Purpose**: Loop through each table, skipping internal Entity Framework tables that don't require synchronization.

### 5. Get Column Metadata

```csharp
    var columns = await pgDownloader.GetColumnTypesAsync(table);
```

* **Purpose**: Retrieve column information for the current table to facilitate dynamic query generation.

### 6. Read Locally Edited Rows

```csharp
    var editedRows = sqliteReader.ReadEditedRows(table);
    if (editedRows.Count == 0) continue;
```

* **Purpose**: Fetch rows from SQLite where `IsEdited = 1`. If no such rows exist, skip to the next table.

### 7. Extract Edited Row IDs

```csharp
    var editedRowIds = editedRows
        .Select(r => Convert.ToInt32(r["Id"]))
        .ToList();
```

* **Purpose**: Create a list of IDs for the edited rows to use in update operations.

### 8. Read All Rows from PostgreSQL

```csharp
    var pgRows = await pgDownloader.ReadAllRowsAsync(table);
```

* **Purpose**: Fetch all rows from the corresponding PostgreSQL table for comparison.

### 9. Create a Dictionary for Quick Lookup

```csharp
    var pgRowsDict = new Dictionary<object, Dictionary<string, object>>();
    foreach (var pgRow in pgRows)
    {
        pgRowsDict[pgRow["Id"]] = pgRow;
    }
```

* **Purpose**: Build a dictionary of PostgreSQL rows keyed by `Id` for efficient access during comparison.

### 10. Synchronize Rows

```csharp
    foreach (var localRow in editedRows)
    {
        var id = localRow["Id"];
        if (pgRowsDict.TryGetValue(id, out var pgRow))
        {
            // Conflict check by comparing timestamps
            var localTimestamp = DateTime.Parse(localRow["LastModified"].ToString());
            var pgTimestamp = DateTime.Parse(pgRow["LastModified"].ToString());

            if (pgTimestamp > localTimestamp)
            {
                // Conflict detected: PG has newer data, skip updating and mark IsEdited = 0 locally
                sqliteReader.MarkRowAsClean(table, id);
                continue;
            }
            else
            {
                // Local is newer or same, update Postgres
                await pgUploader.UpdateRowAsync(table, columns, localRow);
                sqliteReader.MarkRowAsClean(table, id);
            }
        }
        else
        {
            // Row does not exist in Postgres, insert it
            await pgUploader.InsertRowAsync(table, columns, localRow);
            sqliteReader.MarkRowAsClean(table, id);
        }
    }
```

* **Purpose**: For each edited row in SQLite:

  * If the row exists in PostgreSQL:

    * Compare `LastModified` timestamps.
    * If PostgreSQL has newer data, skip updating and mark the local row as clean.
    * If local data is newer or the same, update PostgreSQL and mark the local row as clean.
  * If the row does not exist in PostgreSQL, insert it and mark the local row as clean.

### 11. Reset `IsEdited` Flags

```csharp
    // Reset IsEdited = 0 in SQLite for those rows
    sqliteReader.ResetIsEditedFlag(table, editedRowIds);

    // Reset IsEdited = 0 in PostgreSQL for those rows
    await pgUploader.ResetIsEditedFlagAsync(table, editedRowIds);
```

* **Purpose**: After successful synchronization, reset the `IsEdited` flag to `0` in both databases for the affected rows.

### 12. Pull Newer or Missing Rows from PostgreSQL

```csharp
    foreach (var pgRow in pgRows)
    {
        var id = pgRow["Id"];
        var localRow = sqliteReader.GetRowById(table, id);
        if (localRow == null)
        {
            // Insert new row into local SQLite
            sqliteReader.InsertRow(table, columns, pgRow, isEdited: 0);
        }
        else
        {
            var localTimestamp = DateTime.Parse(localRow["LastModified"].ToString());
            var pgTimestamp = DateTime.Parse(pgRow["LastModified"].ToString());

            if (pgTimestamp > localTimestamp)
            {
                // Postgres row is newer, update local row
                sqliteReader.UpdateRow(table, columns, pgRow);
            }
        }
    }
}
```

* **Purpose**: Ensure that any new or updated rows in PostgreSQL are reflected in SQLite:

  * If a row exists in PostgreSQL but not in SQLite, insert it into SQLite.
  * If a row exists in both but PostgreSQL has newer data, update the SQLite row.

---

## ✅ Resetting `IsEdited` Flag in PostgreSQL

Efficiently resetting the `IsEdited` flag for multiple rows in PostgreSQL can be achieved using a parameterized `IN` clause. Here's how you can implement it:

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

**Key Points:**

* **Parameterized Query**: Prevents SQL injection and handles dynamic lists safely.
* **Quoted Identifiers**: Ensures case sensitivity is preserved in PostgreSQL.
* **Transaction Handling**: Ensures that the update operation is atomic.

---

## ✅ Conclusion

By following this tutorial, you can implement a reliable synchronization mechanism between SQLite and PostgreSQL databases. The process ensures data consistency, handles conflicts gracefully, and maintains the integrity of the `IsEdited` flag across both databases.

If you require further assistance or enhancements, such as integrating JSON-based synchronization, implementing error handling layers, or setting up logging infrastructure, feel free to ask!
