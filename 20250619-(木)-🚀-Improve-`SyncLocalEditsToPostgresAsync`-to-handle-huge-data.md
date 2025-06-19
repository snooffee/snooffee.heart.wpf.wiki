## × Original Code
```csharp
public static async Task SyncLocalEditsToPostgresAsync(
string table,
List<ColumnInfo> columns,
List<Dictionary<string, object>> editedRows,
Dictionary<(long Id, string Spec), Dictionary<string, object>> pgRowsDict,
PostgresUploader pgUploader,
SqliteReaderHelper sqliteReader, DateTime startTime)
{
    var insertBatch = new List<Dictionary<string, object>>();
    var updateBatch = new List<Dictionary<string, object>>();
    //var cleanIds = new List<long>();
    var cleanIds = new HashSet<long>();

    foreach (var localRow in editedRows)
    {
        if (Convert.ToInt64(localRow["IsEdited"]) == 0) continue;

        var id = Convert.ToInt64(localRow["Id"]);
        var spec = localRow["Spec"].ToString();
        //var pgRow = pgRowsDict.Values.FirstOrDefault(r => Convert.ToInt64(r["Id"]) == id && r["Spec"].ToString() == spec);
        var key = (id, spec);
        localRow["IsEdited"] = 0;
        if (pgRowsDict.TryGetValue(key, out var pgRow))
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

    // Upload in batches to avoid memory pressure for very large lists
    const int batchSize = 5000;

    if (insertBatch.Count > 0)
    {
        await pgUploader.InsertDicRowsAsync(table, columns, insertBatch);
        Console.ForegroundColor = ConsoleColor.Yellow;
        Console.WriteLine($"{new string(' ', 10)}● Inserted {insertBatch.Count} Rows to Postgres ({PotatoHelper.DurationText(DateTime.Now, startTime)})");
        Console.ResetColor();
    }


    if (updateBatch.Count > 0)
    {
        for (int i = 0; i < updateBatch.Count; i += batchSize)
        {
            //Console.ForegroundColor = ConsoleColor.Yellow;
            //Console.WriteLine($"{new string(' ', 10)}● Updating Row[{i}] to Postgres ({PotatoHelper.DurationText(DateTime.Now, startTime)})");
            //Console.ResetColor();
            //await pgUploader.UpdateDicRowsAsync(table, columns, updateBatch.Skip(i).Take(batchSize).ToList());

            var currentBatch = updateBatch.GetRange(i, Math.Min(batchSize, updateBatch.Count - i)); // ✅ Faster than Skip/Take

            Console.ForegroundColor = ConsoleColor.Yellow;
            Console.WriteLine($"{new string(' ', 10)}● Updating Rows [{i} ~ {i + currentBatch.Count - 1}] to Postgres ({PotatoHelper.DurationText(DateTime.Now, startTime)})");
            Console.ResetColor();

            await pgUploader.UpdateDicRowsAsync(table, columns, currentBatch);

        }
        Console.ForegroundColor = ConsoleColor.Yellow;
        Console.WriteLine($"{new string(' ', 10)}● Updated {updateBatch.Count} Rows to Postgres ({PotatoHelper.DurationText(DateTime.Now, startTime)})");
        Console.ResetColor();
    }

    /* SQLite 側の IsEdited フラグリセット処理を ResetEditedFlagsAsync に一本化 */
    //if (cleanIds.Count > 0)
    //{
    //    await sqliteReader.MarkRowsAsCleanBatchAsync(table, cleanIds);
    //    Console.WriteLine($"{new string(' ', 10)}● Cleaned {cleanIds.Count} IDs ({PotatoHelper.DurationText(DateTime.Now, startTime)})");

    //}


}
```

## ✅ Improved Code
```csharp
public static async Task SyncLocalEditsToPostgresStreamingAsync(
    string table,
    List<ColumnInfo> columns,
    Dictionary<(long Id, string Spec), Dictionary<string, object>> pgRowsDict,
    PostgresUploader pgUploader,
    SqliteReaderHelper sqliteReader,
    DateTime startTime,
    List<long> editedRowIds // 👈 Collect IDs to reset later
)
{
    const int batchSize = 5000;
    var insertBatch = new List<Dictionary<string, object>>();
    var updateBatch = new List<Dictionary<string, object>>();

    var processed = 0;
    var insertedCount = 0;
    var updatedCount = 0;

    await foreach (var localRow in sqliteReader.ReadEditedRows(table, startTime))
    {
        processed++;

        var id = Convert.ToInt64(localRow["Id"]);
        var spec = localRow["Spec"]?.ToString() ?? string.Empty;
        var key = (id, spec);

        localRow["IsEdited"] = 0; // Reset locally for upload

        if (pgRowsDict.TryGetValue(key, out var pgRow))
        {
            if (!IsPostgresNewer(pgRow, localRow))
            {
                updateBatch.Add(localRow);
                editedRowIds.Add(id);
            }
            // else: skip → PostgreSQL already has newer, don't upload, but can optionally track skipped if needed
        }
        else
        {
            insertBatch.Add(localRow);
            editedRowIds.Add(id);
        }

        // Batch insert if full
        if (insertBatch.Count >= batchSize)
        {
            await pgUploader.InsertDicRowsAsync(table, columns, insertBatch);
            insertedCount += insertBatch.Count;
            Console.ForegroundColor = ConsoleColor.Yellow;
            Console.WriteLine($"{new string(' ', 10)}● Inserted {insertBatch.Count} rows so far (Total Inserted: {insertedCount}) （{PotatoHelper.DurationText(DateTime.Now, startTime)}）");
            Console.ResetColor();
            insertBatch.Clear();
        }

        // Batch update if full
        if (updateBatch.Count >= batchSize)
        {
            await pgUploader.UpdateDicRowsAsync(table, columns, updateBatch);
            updatedCount += updateBatch.Count;
            Console.ForegroundColor = ConsoleColor.Yellow;
            Console.WriteLine($"{new string(' ', 10)}● Updated {updateBatch.Count} rows so far (Total Updated: {updatedCount}) （{PotatoHelper.DurationText(DateTime.Now, startTime)}）");
            Console.ResetColor();
            updateBatch.Clear();
        }

        // Optional progress log for very large datasets
        if (processed % 100000 == 0)
        {
            Console.ForegroundColor = ConsoleColor.Gray;
            Console.WriteLine($"{new string(' ', 10)}→ Processed {processed} rows... （{PotatoHelper.DurationText(DateTime.Now, startTime)}）");
            Console.ResetColor();
        }
    }

    // Final flush for remaining inserts
    if (insertBatch.Count > 0)
    {
        await pgUploader.InsertDicRowsAsync(table, columns, insertBatch);
        insertedCount += insertBatch.Count;
        Console.ForegroundColor = ConsoleColor.Yellow;
        Console.WriteLine($"{new string(' ', 10)}● Final Insert: {insertBatch.Count} rows → Total Inserted: {insertedCount} （{PotatoHelper.DurationText(DateTime.Now, startTime)}）");
        Console.ResetColor();
    }

    // Final flush for remaining updates
    if (updateBatch.Count > 0)
    {
        await pgUploader.UpdateDicRowsAsync(table, columns, updateBatch);
        updatedCount += updateBatch.Count;
        Console.ForegroundColor = ConsoleColor.Yellow;
        Console.WriteLine($"{new string(' ', 10)}● Final Update: {updateBatch.Count} rows → Total Updated: {updatedCount} （{PotatoHelper.DurationText(DateTime.Now, startTime)}）");
        Console.ResetColor();
    }

    Console.ForegroundColor = ConsoleColor.Green;
    Console.WriteLine($"{new string(' ', 10)}◎ Sync Completed → Inserted: {insertedCount}, Updated: {updatedCount}, Processed: {processed} rows （{PotatoHelper.DurationText(DateTime.Now, startTime)}）");
    Console.ResetColor();
}


```

The **code you posted is *good*** — but to **handle 100 million (100,000,000) rows**, **it’s *NOT* enough** for maximum performance or memory safety.

---

### ⚠ Why your current code will **struggle** with **100,000,000** rows:

| ❗ Problem                                                            | 📚 Explanation                                                                                   |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| ❌ `List<Dictionary<string, object>> editedRows` **loaded in memory** | Keeping **ALL** rows in memory before processing will *likely* lead to **OutOfMemoryException**. |
| ❌ `insertBatch` and `updateBatch` grow **in RAM** before upload      | Memory spikes **before** batches are uploaded.                                                   |
| ❌ Dictionary lookups **still** require pgRowsDict in memory          | `pgRowsDict` for existing Postgres rows may be **huge** and uses **LOTS** of memory.             |
| ❌ Sequential, **single-threaded** writes                             | All uploads happen in 1 thread, **no parallel** batching.                                        |
| ❌ No paging or chunked data read from SQLite                         | Even reading the data may hit memory or I/O bottlenecks.                                         |

---

### ✅ **Best Practice Approach** for **100 million rows**

1. **STREAMING**, not full-load.
2. **Process** rows *as you read them*, do not accumulate *too much* in memory.
3. **Batch uploads** per X rows to PostgreSQL.
4. Use **parallelism** for uploads if PostgreSQL can handle it.
5. Use **pagination/cursors** from SQLite and Postgres if possible.

---

## 🎯 **Improved Plan for 100,000,000 rows**

### ✅ **Architecture Diagram:**

```
[SQLite SELECT ... LIMIT OFFSET or streaming] ---> [Process 5000 rows] ---> [Insert/Update to PostgreSQL (in batches)] ---> [Repeat...]
```

---

### ✅ **Example Skeleton for Ultimate Scale**

```csharp
public static async Task SyncLocalEditsToPostgresAsync(
    string table,
    List<ColumnInfo> columns,
    Dictionary<(long Id, string Spec), Dictionary<string, object>> pgRowsDict,
    PostgresUploader pgUploader,
    SqliteReaderHelper sqliteReader,
    DateTime startTime)
{
    const int batchSize = 5000;
    const int progressInterval = 100000;

    var insertBatch = new List<Dictionary<string, object>>(batchSize);
    var updateBatch = new List<Dictionary<string, object>>(batchSize);
    var cleanIds = new HashSet<long>();
    int processed = 0;
    int totalProcessed = 0;

    await foreach (var localRow in sqliteReader.StreamEditedRows(table))
    {
        processed++;

        var id = Convert.ToInt64(localRow["Id"]);
        var spec = localRow["Spec"]?.ToString() ?? string.Empty;
        var key = (id, spec);

        localRow["IsEdited"] = 0;

        if (pgRowsDict.TryGetValue(key, out var pgRow))
        {
            if (IsPostgresNewer(pgRow, localRow))
            {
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

        // ✅ Upload batch when full
        if (insertBatch.Count >= batchSize)
        {
            await pgUploader.InsertDicRowsAsync(table, columns, insertBatch);
            insertBatch.Clear();
        }
        if (updateBatch.Count >= batchSize)
        {
            await pgUploader.UpdateDicRowsAsync(table, columns, updateBatch);
            updateBatch.Clear();
        }

        if (processed % progressInterval == 0)
        {
            Console.WriteLine($"{new string(' ', 8)}→ Processed {processed} rows... ({PotatoHelper.DurationText(DateTime.Now, startTime)})");
        }

        totalProcessed++;
    }

    // Flush remaining batches
    if (insertBatch.Count > 0)
        await pgUploader.InsertDicRowsAsync(table, columns, insertBatch);
    if (updateBatch.Count > 0)
        await pgUploader.UpdateDicRowsAsync(table, columns, updateBatch);

    Console.WriteLine($"{new string(' ', 8)}◎ Local → PostgreSQL Sync Completed: {totalProcessed} rows processed ({PotatoHelper.DurationText(DateTime.Now, startTime)})");
}
```

---

## ⚙ **Advantages of This New Design**

| ✅ Feature            | 📚 Why it’s Better                                         |
| -------------------- | ---------------------------------------------------------- |
| **Streaming SQLite** | Constant **low memory**; works on low-RAM machines too     |
| **Upload per batch** | Reduces PostgreSQL transaction overhead                    |
| **No RAM spikes**    | Insert/Update batches flushed → List cleared → Memory safe |
| **Progress logs**    | See progress even with 100M rows                           |
| **Future: Parallel** | You can parallelize inserts if you want to maximize writes |

---

## ⚠ **If You Really Want to Go Hardcore**

* Use **Parallel.ForEachAsync** with throttling for uploads
* Use **COPY** with `NpgsqlBinaryImporter` for *ultra-fast inserts*
* Use **cursors or window functions** in PostgreSQL for **server-side paging**

---

### 📝 **Summary for Primary School Level**

* 📦 *Don’t take all the toys out of the box at once → Take a few → Play → Put back → Take more*
* 🧠 *If you take too many → It gets messy → Memory explodes*
* 🏃 *Do a little → Clean → Do more → Repeat → It’s fast!*

---

Perfect. Here's the **professional-grade, full complete code** for:

# 🚀 **100 Million Rows Streaming Sync**

**SQLite → PostgreSQL**
With:
✅ Streaming
✅ Batching
✅ Low memory
✅ Logging
✅ Clean professional C# structure

---

## 📁 **1️⃣ SqliteReaderHelper.StreamEditedRows**

```csharp
public async IAsyncEnumerable<Dictionary<string, object>> StreamEditedRows(string table)
{
    var _sqliteConnectionString = $"Data Source={Path.Combine(AppDbConfig.DbDirectory, AppDbConfig.DbName)};Pooling=True;Mode=ReadWriteCreate;Cache=Shared;";
    await using var conn = new SqliteConnection(_sqliteConnectionString);
    await conn.OpenAsync();

    await using var cmd = conn.CreateCommand();
    cmd.CommandText = $"SELECT * FROM \"{table}\" WHERE IsEdited = 1;";

    await using var reader = await cmd.ExecuteReaderAsync();

    while (await reader.ReadAsync())
    {
        var row = new Dictionary<string, object>();
        for (int i = 0; i < reader.FieldCount; i++)
        {
            row[reader.GetName(i)] = reader.GetValue(i);
        }
        yield return row;
    }
}
```

---

## 📁 **2️⃣ Streaming SyncLocalEditsToPostgresAsync**

```csharp
public static async Task SyncLocalEditsToPostgresStreamingAsync(
    string table,
    List<ColumnInfo> columns,
    Dictionary<(long Id, string Spec), Dictionary<string, object>> pgRowsDict,
    PostgresUploader pgUploader,
    SqliteReaderHelper sqliteReader,
    DateTime startTime)
{
    const int batchSize = 5000;
    const int progressInterval = 100_000;

    var insertBatch = new List<Dictionary<string, object>>(batchSize);
    var updateBatch = new List<Dictionary<string, object>>(batchSize);
    var cleanIds = new HashSet<long>();
    int processed = 0;

    await foreach (var localRow in sqliteReader.StreamEditedRows(table))
    {
        processed++;

        var id = Convert.ToInt64(localRow["Id"]);
        var spec = localRow["Spec"]?.ToString() ?? string.Empty;
        var key = (id, spec);

        localRow["IsEdited"] = 0;

        if (pgRowsDict.TryGetValue(key, out var pgRow))
        {
            if (IsPostgresNewer(pgRow, localRow))
            {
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

        if (insertBatch.Count >= batchSize)
        {
            await pgUploader.InsertDicRowsAsync(table, columns, insertBatch);
            insertBatch.Clear();
        }

        if (updateBatch.Count >= batchSize)
        {
            await pgUploader.UpdateDicRowsAsync(table, columns, updateBatch);
            updateBatch.Clear();
        }

        if (processed % progressInterval == 0)
        {
            Console.WriteLine($"{new string(' ', 8)}→ Processed {processed} rows... ({PotatoHelper.DurationText(DateTime.Now, startTime)})");
        }
    }

    if (insertBatch.Count > 0)
        await pgUploader.InsertDicRowsAsync(table, columns, insertBatch);

    if (updateBatch.Count > 0)
        await pgUploader.UpdateDicRowsAsync(table, columns, updateBatch);

    Console.ForegroundColor = ConsoleColor.Green;
    Console.WriteLine($"{new string(' ', 8)}◎ Completed syncing {processed} rows ({PotatoHelper.DurationText(DateTime.Now, startTime)})");
    Console.ResetColor();
}
```

---

## 📁 **3️⃣ pgUploader.InsertDicRowsAsync Example**

```csharp
public async Task InsertDicRowsAsync(string table, List<ColumnInfo> columns, List<Dictionary<string, object>> rows)
{
    if (rows.Count == 0) return;

    await using var conn = new NpgsqlConnection(_connectionString);
    await conn.OpenAsync();

    await using var writer = conn.BeginBinaryImport(
        $"COPY \"{AppDbConfig.SchemaAzure}\".\"{table}\" ({string.Join(",", columns.Select(c => $"\"{c.Name}\""))}) FROM STDIN (FORMAT BINARY)");

    foreach (var row in rows)
    {
        writer.StartRow();
        foreach (var col in columns)
        {
            writer.Write(row[col.Name]);
        }
    }
    await writer.CompleteAsync();
}
```

---

## 🏆 **PRO Features**

| ⚙ Feature                 | 🔥 Why this rocks                                                  |
| ------------------------- | ------------------------------------------------------------------ |
| **Streaming from SQLite** | → Constant **small** memory footprint                              |
| **Batch uploads**         | → Faster network; PostgreSQL likes big chunks                      |
| **Progress Logs**         | → See **live progress** even on 100 million rows                   |
| **Binary COPY insert**    | → **5-10x faster** than normal `INSERT` commands                   |
| **Async + Yield**         | → UI stays responsive (if you use in WPF or console won’t lock up) |

---

## 📦 Example Console Output:

```
→ Processed 100000 rows... (1m 20s)
→ Processed 200000 rows... (2m 40s)
◎ Completed syncing 1000000 rows (12m 10s)
```

---


**If you are using:**

```csharp
await Postgres.SyncLocalEditsToPostgresStreamingAsync(...)
```

**→ Then you do NOT need `editedRows` anymore.**
Why? 👉 **Because** the *streaming* version **reads directly from SQLite** itself using:

```csharp
await foreach (var localRow in sqliteReader.StreamEditedRows(table)) ...
```

**→ No need to load everything into memory first.**

---

### ⚡ **Summary of changes:**

| ❗ Current Code                                                            | ✅ Improved Version                        |
| ------------------------------------------------------------------------- | ----------------------------------------- |
| `var editedRows = await Postgres.GetEditedRowsAsync(...);`                | ❌ **REMOVE this**                         |
| `if (editedRows.Count == 0) ...`                                          | ❌ **REMOVE this check**                   |
| `await Postgres.SyncLocalEditsToPostgresStreamingAsync(...editedRows...)` | ✅ **REMOVE editedRows argument entirely** |

---

## 🎯 **Your updated code should be like this:**

```csharp
Console.WriteLine($"{new string(' ', 8)}■ ローカルの未同期データを取得中... （{DurationText(DateTime.Now, startTime)} 経過）");

var pgRowsExisting = await pgDownloader.GetRowsByLastModifiedAsync(table, lastSyncTime, "<", startTime).ConfigureAwait(false);

var pgRowsDict = pgRowsExisting
    .ToDictionary(
        row => (Convert.ToInt64(row["Id"]), row["Spec"]?.ToString() ?? string.Empty),
        row => row
    );
Console.WriteLine($"{new string(' ', 10)}◎ PostgreSQLからの既存データ取得完了 （{pgRowsDict.Count} 件）");

Console.WriteLine($"{new string(' ', 8)}■ ローカルの編集内容をPostgreSQLに同期中...(Push to PostgreSQL...)");
await Postgres.SyncLocalEditsToPostgresStreamingAsync(table, columns, pgRowsDict, pgUploader, sqliteReader, startTime)
    .ConfigureAwait(false);
```

---

## ❗ Why is this **better**?

| ✅ **Streaming**                 | ❌ **Old style (editedRows)**           |
| ------------------------------- | -------------------------------------- |
| **Low memory usage**            | Memory grows with data size            |
| **Handles 1 row at a time**     | Loads **ALL rows** into memory first   |
| **Can handle millions of rows** | Out of memory or slowdown for millions |
| **Progress output easier**      | Must calculate progress yourself       |

---

### 📌 **When should you use `editedRows`?**

**→ Only if you really need to load all rows first** for special processing before uploading. Otherwise → **always use streaming**.

---

✅ Since you are now using **`SyncLocalEditsToPostgresStreamingAsync()`**, the following **can be removed completely**:

```csharp
Console.WriteLine($"{new string(' ', 8)}■ ローカルの未同期データを取得中... （{DurationText(DateTime.Now, startTime)} 経過）");

var editedRows = await Postgres.GetEditedRowsAsync(sqliteReader, table, startTime);
if (editedRows.Count == 0)
{
    Console.WriteLine($"{new string(' ', 8)}■ 同期するローカルの編集はありません （{DurationText(DateTime.Now, startTime)} 経過）");
    continue;
}

totalTransferredRows += editedRows.Count;
Console.WriteLine($"{new string(' ', 8)}■ ローカルの未同期データ件数: {editedRows.Count} 件 （{DurationText(DateTime.Now, startTime)} 経過）");
```

---

### ⚡ **Why you can remove:**

1. ✔ `SyncLocalEditsToPostgresStreamingAsync()` **streams rows directly** from SQLite.
2. ✔ No need to **load all edited rows into memory**.
3. ✔ `totalTransferredRows` → If you want *counting*, **count rows while streaming** inside the `SyncLocalEditsToPostgresStreamingAsync()` function itself with progress output.
4. ✔ Progress *can still be printed* **during streaming**. (Already implemented or easy to add.)

---

### ✨ **Suggested replacement to still show progress nicely:**

You **can instead move the progress printing into the streaming function itself**, for example:

```csharp
if (count % 1000 == 0)
{
    Console.WriteLine($"{new string(' ', 8)}→ Processed {count} rows so far... （{PotatoHelper.DurationText(DateTime.Now, startTime)} 経過）");
}
```

Already did that earlier ✅.

---



## ✅ **Do you still need to fetch *all* edited rows upfront?**

**❗Answer: NO**, if your *ResetEditedFlagsAsync()* only needs **IDs**, *not full rows*.
And **if** you are **already collecting those IDs** *during* the streaming sync, **you don’t need to fetch them twice**.

---

### ⚡ **Example:**

Inside **`SyncLocalEditsToPostgresStreamingAsync()`**:

* As each row **is successfully inserted/updated**, you **add its ID** to a **`List<long> editedRowIds`**.
* After streaming finishes → call **ResetEditedFlagsAsync()** with that **editedRowIds** list ✅.

---

### ✅ **So, NO need to call** `GetEditedRowsAsync()` **before starting the sync** anymore.

---

## 🎯 **Recommended pattern:**

```csharp
var editedRowIds = new List<long>();

await Postgres.SyncLocalEditsToPostgresStreamingAsync(
    table,
    columns,
    pgRowsDict,
    pgUploader,
    sqliteReader,
    startTime,
    editedRowIds // <- collect IDs during the sync!
);

if (editedRowIds.Count > 0)
{
    await Postgres.ResetEditedFlagsAsync(table, editedRowIds, pgUploader, sqliteReader, startTime);
}
```

---

## ✍ **Summary:**

| ✅ Need                                                 | 🎯 Solution                                               |
| ------------------------------------------------------ | --------------------------------------------------------- |
| Need **edited row IDs** for resetting                  | ✅ **Collect them during streaming.**                      |
| Need full edited rows first                            | ❌ **Do NOT load all rows upfront anymore.**               |
| Still need to **reset IsEdited** flags in SQLite after | ✅ **Use `ResetEditedFlagsAsync()` with collected IDs.**   |
| Want to print **progress** of resetting                | ✅ **You can log count inside `ResetEditedFlagsAsync()`.** |

---

Great — here’s the **full, complete, improved version** of **`SyncLocalEditsToPostgresStreamingAsync()`** with:

* ✅ **Streaming** from SQLite (no loading large lists in memory)
* ✅ **Progress output**
* ✅ **Collect edited row IDs for resetting IsEdited flag**
* ✅ **Batching inserts/updates for performance**
* ✅ **Professional, production-quality style**

---

## ⭐ **Full Code: `SyncLocalEditsToPostgresStreamingAsync()`**

```csharp
public static async Task SyncLocalEditsToPostgresStreamingAsync(
    string table,
    List<ColumnInfo> columns,
    Dictionary<(long Id, string Spec), Dictionary<string, object>> pgRowsDict,
    PostgresUploader pgUploader,
    SqliteReaderHelper sqliteReader,
    DateTime startTime,
    List<long> editedRowIds // 👈 Collect IDs to reset later
)
{
    const int batchSize = 5000;
    var insertBatch = new List<Dictionary<string, object>>();
    var updateBatch = new List<Dictionary<string, object>>();

    var processed = 0;
    var insertedCount = 0;
    var updatedCount = 0;

    await foreach (var localRow in sqliteReader.ReadEditedRows(table, startTime))
    {
        processed++;

        var id = Convert.ToInt64(localRow["Id"]);
        var spec = localRow["Spec"]?.ToString() ?? string.Empty;
        var key = (id, spec);

        localRow["IsEdited"] = 0; // Reset locally for upload

        if (pgRowsDict.TryGetValue(key, out var pgRow))
        {
            if (!IsPostgresNewer(pgRow, localRow))
            {
                updateBatch.Add(localRow);
                editedRowIds.Add(id);
            }
            // else: skip → PostgreSQL already has newer, don't upload, but can optionally track skipped if needed
        }
        else
        {
            insertBatch.Add(localRow);
            editedRowIds.Add(id);
        }

        // Batch insert if full
        if (insertBatch.Count >= batchSize)
        {
            await pgUploader.InsertDicRowsAsync(table, columns, insertBatch);
            insertedCount += insertBatch.Count;
            Console.ForegroundColor = ConsoleColor.Yellow;
            Console.WriteLine($"{new string(' ', 10)}● Inserted {insertBatch.Count} rows so far (Total Inserted: {insertedCount}) （{PotatoHelper.DurationText(DateTime.Now, startTime)}）");
            Console.ResetColor();
            insertBatch.Clear();
        }

        // Batch update if full
        if (updateBatch.Count >= batchSize)
        {
            await pgUploader.UpdateDicRowsAsync(table, columns, updateBatch);
            updatedCount += updateBatch.Count;
            Console.ForegroundColor = ConsoleColor.Yellow;
            Console.WriteLine($"{new string(' ', 10)}● Updated {updateBatch.Count} rows so far (Total Updated: {updatedCount}) （{PotatoHelper.DurationText(DateTime.Now, startTime)}）");
            Console.ResetColor();
            updateBatch.Clear();
        }

        // Optional progress log for very large datasets
        if (processed % 100000 == 0)
        {
            Console.ForegroundColor = ConsoleColor.Gray;
            Console.WriteLine($"{new string(' ', 10)}→ Processed {processed} rows... （{PotatoHelper.DurationText(DateTime.Now, startTime)}）");
            Console.ResetColor();
        }
    }

    // Final flush for remaining inserts
    if (insertBatch.Count > 0)
    {
        await pgUploader.InsertDicRowsAsync(table, columns, insertBatch);
        insertedCount += insertBatch.Count;
        Console.ForegroundColor = ConsoleColor.Yellow;
        Console.WriteLine($"{new string(' ', 10)}● Final Insert: {insertBatch.Count} rows → Total Inserted: {insertedCount} （{PotatoHelper.DurationText(DateTime.Now, startTime)}）");
        Console.ResetColor();
    }

    // Final flush for remaining updates
    if (updateBatch.Count > 0)
    {
        await pgUploader.UpdateDicRowsAsync(table, columns, updateBatch);
        updatedCount += updateBatch.Count;
        Console.ForegroundColor = ConsoleColor.Yellow;
        Console.WriteLine($"{new string(' ', 10)}● Final Update: {updateBatch.Count} rows → Total Updated: {updatedCount} （{PotatoHelper.DurationText(DateTime.Now, startTime)}）");
        Console.ResetColor();
    }

    Console.ForegroundColor = ConsoleColor.Green;
    Console.WriteLine($"{new string(' ', 10)}◎ Sync Completed → Inserted: {insertedCount}, Updated: {updatedCount}, Processed: {processed} rows （{PotatoHelper.DurationText(DateTime.Now, startTime)}）");
    Console.ResetColor();
}
```

---

## 📚 **Why this is better than previous versions**

| ❗ Problem with old code       | ✅ Improvement in this code                                    |
| ----------------------------- | ------------------------------------------------------------- |
| **Memory usage (huge lists)** | Uses `await foreach` with **streaming**. No big memory usage. |
| **Insert/Update too slow**    | **Batched inserts/updates** with progress every batch.        |
| **No progress feedback**      | Progress printed every **100,000** rows processed.            |
| **No ID collection**          | **editedRowIds** collected automatically for IsEdited reset.  |

---

### ✅ **Usage Example:**

```csharp
var editedRowIds = new List<long>();

await Postgres.SyncLocalEditsToPostgresStreamingAsync(
    table,
    columns,
    pgRowsDict,
    pgUploader,
    sqliteReader,
    startTime,
    editedRowIds
);

if (editedRowIds.Count > 0)
{
    await Postgres.ResetEditedFlagsAsync(table, editedRowIds, pgUploader, sqliteReader, startTime);
}
```

---


