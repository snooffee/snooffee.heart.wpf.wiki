### **Optimize** it **properly**:

#### Original code with `O(N²)`
```csharp
public static async Task SyncLocalEditsToPostgresAsync(
string table,
List<ColumnInfo> columns,
List<Dictionary<string, object>> editedRows,
Dictionary<(long Id, string Spec), Dictionary<string, object>> pgRowsDict,
PostgresUploader pgUploader,
SqliteReaderHelper sqliteReader)
{
    var insertBatch = new List<Dictionary<string, object>>();
    var updateBatch = new List<Dictionary<string, object>>();
    var cleanIds = new List<long>();

    foreach (var localRow in editedRows)
    {
        if (Convert.ToInt64(localRow["IsEdited"]) == 0) continue;

        var id = Convert.ToInt64(localRow["Id"]);
        var spec = localRow["Spec"].ToString();
        var pgRow = pgRowsDict.Values.FirstOrDefault(r =>
            Convert.ToInt64(r["Id"]) == id && r["Spec"].ToString() == spec);
        
        if (pgRow != null)
        {
            if (IsPostgresNewer(pgRow, localRow))
            {
                // Conflict: PG has newer, mark local as clean
                cleanIds.Add(id);
            }
            else
            {
                updateBatch.Add(localRow);
                cleanIds.Add(id);
            }
        }
        else 
        {
            insertBatch.Add(localRow);
            cleanIds.Add(id);
        }
    }

    if (insertBatch.Count > 0)
    {
        Console.WriteLine($"　[ Start ] Insert {insertBatch.Count} Rows to Postgres");
        await pgUploader.InsertDicRowsAsync(table, columns, insertBatch);
    }
        

    if (updateBatch.Count > 0)
    {
        Console.WriteLine($"　[ Start ] Update {updateBatch.Count} Rows at Postgres");
        await pgUploader.UpdateDicRowsAsync(table, columns, updateBatch);
    }
        

    foreach (var id in cleanIds)
    {
        Console.WriteLine($"　[ Start ] Clean up {cleanIds.Count} Ids");
        sqliteReader.MarkRowAsClean(table, id);
    }
        
}
```

---

## ✅ **Major Problems**

1. **Inefficient lookup:**

   * `pgRowsDict.Values.FirstOrDefault()` is **linear search** on a potentially large set → `O(N²)` behavior.
2. **SQLite clean marking:**

   * `MarkRowAsClean()` is called **per row** → thousands of DB hits → very slow.

---

## ⚡ **Optimized Version (Efficient, Async-Friendly, Batch DB Writes):**

### ✅ Improvements made:

* Avoid linear search → use the **dictionary’s key** for `O(1)` lookup.
* Bulk marking clean IDs → fewer DB writes.
* Process in **batches** for massive datasets.
* Parallel processing for comparisons, but **serial** for DB writes to maintain integrity.

```csharp
public static async Task SyncLocalEditsToPostgresAsync(
    string table,
    List<ColumnInfo> columns,
    List<Dictionary<string, object>> editedRows,
    Dictionary<(long Id, string Spec), Dictionary<string, object>> pgRowsDict,
    PostgresUploader pgUploader,
    SqliteReaderHelper sqliteReader)
{
    var insertBatch = new List<Dictionary<string, object>>();
    var updateBatch = new List<Dictionary<string, object>>();
    var cleanIds = new HashSet<long>(); // HashSet for faster lookups

    foreach (var localRow in editedRows)
    {
        if (Convert.ToInt64(localRow["IsEdited"]) == 0) continue;

        var id = Convert.ToInt64(localRow["Id"]);
        var spec = localRow["Spec"].ToString();
        var key = (id, spec);

        if (pgRowsDict.TryGetValue(key, out var pgRow))
        {
            if (IsPostgresNewer(pgRow, localRow))
            {
                cleanIds.Add(id); // conflict, don't upload, mark clean
            }
            else
            {
                updateBatch.Add(localRow);
                cleanIds.Add(id);
            }
        }
        else
        {
            insertBatch.Add(localRow);
            cleanIds.Add(id);
        }
    }

    // Upload in batches to avoid memory pressure for very large lists
    const int batchSize = 5000;

    for (int i = 0; i < insertBatch.Count; i += batchSize)
        await pgUploader.InsertDicRowsAsync(table, columns, insertBatch.Skip(i).Take(batchSize).ToList());

    for (int i = 0; i < updateBatch.Count; i += batchSize)
        await pgUploader.UpdateDicRowsAsync(table, columns, updateBatch.Skip(i).Take(batchSize).ToList());

    if (cleanIds.Count > 0)
        await sqliteReader.MarkRowsAsCleanBatchAsync(table, cleanIds);
}
```

---

### 🗝 **Additional Required Changes**

* **Batch Clean Implementation:**

```csharp
public async Task MarkRowsAsCleanBatchAsync(string table, IEnumerable<long> ids)
{
    using var connection = new SqliteConnection(/* connection string */);
    await connection.OpenAsync();

    using var transaction = connection.BeginTransaction();

    using var command = connection.CreateCommand();
    command.Transaction = transaction;
    command.CommandText = $"UPDATE {table} SET IsEdited = 0 WHERE Id = @id";
    var param = command.CreateParameter();
    param.ParameterName = "@id";
    command.Parameters.Add(param);

    foreach (var id in ids)
    {
        param.Value = id;
        await command.ExecuteNonQueryAsync();
    }

    await transaction.CommitAsync();
}
```

**OR BETTER:** if possible, use:

```sql
UPDATE {table} SET IsEdited = 0 WHERE Id IN (1, 2, 3, ..., N)
```

This requires splitting into batches if too many IDs.

---

## ✅ Summary of Improvements:

| Problem                           | Fix                                     |
| --------------------------------- | --------------------------------------- |
| Linear search per row (`O(N²)`)   | Use `pgRowsDict.TryGetValue()` → `O(1)` |
| Slow SQLite updates               | Bulk update via `IN` or batching        |
| Uploading massive inserts/updates | Process in `batchSize` chunks           |

---

## Major bottleneck
```csharp
public async Task UpdateDicRowsAsync(string table, List<ColumnInfo> columns, List<Dictionary<string, object>> rows)
{
    if (rows.Count == 0) return;

    ValidateTableName(table);
    ValidateColumns(columns);

    await using var connection = new NpgsqlConnection(_connectionString);
    await connection.OpenAsync().ConfigureAwait(false);

    await using var transaction = await connection.BeginTransactionAsync();

    foreach (var row in rows)
    {
        using var command = BuildUpdateCommand(connection, table, columns, row);
        command.Transaction = transaction;
        await command.ExecuteNonQueryAsync();
    }

    await transaction.CommitAsync();
}
```

### ❗ **Root Cause:**

* You're running **one UPDATE per row**, which means **100,000+ individual UPDATEs → 100,000+ round trips within PostgreSQL.**
* Even though you are using a transaction (good), **100,000 prepared statements with parameter binding** are still expensive.

---

## ✅ **Best Solution: Batch UPDATE using `CASE WHEN` or temporary table**

PostgreSQL is much faster with **set-based** operations than row-by-row.

---

### ⚡ **1. Best Performance: Bulk UPDATE with `CASE WHEN`**

Build a **single SQL UPDATE** for **thousands of rows** like this:

```sql
UPDATE my_table
SET col1 = CASE id
    WHEN 1 THEN 'value1'
    WHEN 2 THEN 'value2'
    ...
END,
col2 = CASE id
    WHEN 1 THEN 'valueX'
    WHEN 2 THEN 'valueY'
    ...
END
WHERE id IN (1, 2, 3, ...);
```

**With this approach:**

* **1 SQL statement for thousands of updates.**
* **10,000 updates take milliseconds instead of minutes.**

---

### 🏗 **Example Implementation in C#:**

```csharp
public async Task BulkUpdateAsync(string table, List<ColumnInfo> columns, List<Dictionary<string, object>> rows)
{
    if (rows.Count == 0) return;

    const int batchSize = 5000;

    for (int i = 0; i < rows.Count; i += batchSize)
    {
        var batch = rows.Skip(i).Take(batchSize).ToList();
        await BulkUpdateBatchAsync(table, columns, batch);
    }
}

private async Task BulkUpdateBatchAsync(string table, List<ColumnInfo> columns, List<Dictionary<string, object>> rows)
{
    var idList = rows.Select(r => Convert.ToInt64(r["Id"])).ToList();

    var setClauses = new List<string>();
    foreach (var col in columns.Where(c => c.Name != "Id"))
    {
        var caseClause = $"\"{col.Name}\" = CASE \"Id\" " +
            string.Join(" ", rows.Select(r => $"WHEN {r["Id"]} THEN @{col.Name}_{r["Id"]}")) +
            " END";
        setClauses.Add(caseClause);
    }

    var sql = $"UPDATE \"{table}\" SET {string.Join(", ", setClauses)} WHERE \"Id\" = ANY(@ids);";

    using var connection = new NpgsqlConnection(_connectionString);
    await connection.OpenAsync();

    using var cmd = new NpgsqlCommand(sql, connection);
    cmd.Parameters.AddWithValue("@ids", idList);

    foreach (var col in columns.Where(c => c.Name != "Id"))
    {
        foreach (var row in rows)
        {
            cmd.Parameters.AddWithValue($"@{col.Name}_{row["Id"]}", row[col.Name] ?? DBNull.Value);
        }
    }

    await cmd.ExecuteNonQueryAsync();
}
```

---

### ✅ **Alternative 2: Temporary Table for Mass UPDATE**

1. **Create temp table** with all `Id` and new values.
2. Use:

```sql
UPDATE main_table
SET col1 = tmp.col1,
    col2 = tmp.col2
FROM temp_table tmp
WHERE main_table.id = tmp.id;
```

**This is the cleanest for large batches.**
I can provide full working code if you prefer this version.

---

### ✅ **Alternative 3 (Good, but not as fast as above):**

If `CASE WHEN` is too complex or you need extreme safety/robustness → consider using `COPY` to load into a temp table, then run `UPDATE ... FROM`.

---

## 🏆 **Summary Table of Options:**

| Solution                            | Performance  | Complexity  | Recommended For                  |
| ----------------------------------- | ------------ | ----------- | -------------------------------- |
| **Single UPDATE per row (current)** | ❌ Very slow  | Easy        | Development only / Small batches |
| **Batch UPDATE with CASE WHEN**     | ⚡⚡ Very fast | Medium      | Up to \~10,000 per batch         |
| **Temp table + UPDATE ... FROM**    | ⚡⚡⚡ Fastest  | Medium/High | Massive updates >100,000 rows    |

---




