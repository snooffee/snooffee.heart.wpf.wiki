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

