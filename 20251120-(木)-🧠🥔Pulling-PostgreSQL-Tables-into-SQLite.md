## 🔢 Prerequisites

* .NET project with `Microsoft.Data.Sqlite` (or `Microsoft.Data.Sqlite.Core`) and `Npgsql` installed.
* `AppDbConfig` containing `DbDirectory`, `DbName`, and `PostgresConnectionString`.
* `SqliteReaderHelper`, `NpgsqlUploader`, `NpgsqlDownloader`, `NpgsqlHelper` classes available (your environment).
* Your UI has a MenuItem wired to `SyncNowButton_Click`.

---

## 0️⃣ Prepare DB setup utilities (Initialize environment)

> Returns `(sqliteReader, pgUploader, pgDownloader, localTables)` used by the sync process.

```csharp
public static (SqliteReaderHelper sqliteReader,NpgsqlUploader pgUploader,NpgsqlDownloader pgDownloader,List<string> localTables) InitializeSyncEnvironment()
{
    var sqlitePath = NpgsqlHelper.GetSqlitePath();
    var pgConnStr = NpgsqlHelper.GetPostgresConnectionString();

    var sqliteReader = new SqliteReaderHelper(sqlitePath);
    var pgUploader = new NpgsqlUploader(pgConnStr);
    var pgDownloader = new NpgsqlDownloader(pgConnStr);

    var allLocalTables = sqliteReader.GetAllTableNames() ?? Enumerable.Empty<string>();
    var localTables = NpgsqlHelper.FilterTables(allLocalTables).ToList(); // ensure List<string>

    return (sqliteReader, pgUploader, pgDownloader, localTables);
}


public static string GetSqlitePath()=> Path.Combine(AppDbConfig.DbDirectory, AppDbConfig.DbName);

public static string GetPostgresConnectionString()=> AppDbConfig.PostgresConnectionString;

public List<string> GetAllTableNames()
{
    using var conn = new SqliteConnection($"Data Source={_sqlitePath}");
    conn.Open();
    var tables = new List<string>();

    var cmd = conn.CreateCommand();
    cmd.CommandText = "SELECT name FROM sqlite_master WHERE type='table' AND name NOT LIKE 'sqlite_%';";

    using var reader = cmd.ExecuteReader();
    while (reader.Read())
    {
        tables.Add(reader.GetString(0));
    }

    return tables;
}
```

### 🔎 Explanation

* `InitializeSyncEnvironment` centralizes how the sync gets the local SQLite helper and PostgreSQL helpers.
* `GetAllTableNames` enumerates SQLite tables ignoring internal sqlite_* tables.
* `FilterTables` is assumed to remove tables you don’t want to sync (schema, migrations, etc.)

---

## 1️⃣ UI click: wire sync to a MenuItem

Place this in your window code-behind where click events are handled:

```csharp
private async void SyncNowButton_Click(object sender, RoutedEventArgs e)
{
    if (sender is MenuItem menuItem)
        await _syncHelper.ManualSyncAsync(menuItem);
}
```

### 🔎 Explanation

* `SyncNowButton_Click` calls `ManualSyncAsync` on your `SyncHelper`. UI thread gets awaited properly.
* `menuItem` is passed so `ShowSyncStatusAsync` can update UI state with icons/status.

---

## 2️⃣ SyncHelper: manual sync orchestration

This shows how you orchestrate UI status, full pull then push:

```csharp
public async Task ManualSyncAsync(MenuItem menuItem)
{
    try
    {
        await ShowSyncStatusAsync(menuItem, "🔄", System.Windows.Media.Brushes.Gold, "同期中...", "Manual sync started...");

        await SyncFromCloudToLocalAsync();

        //if (!_hasUnsyncedChangesFunc())
        //{
        //    await ShowSyncStatusAsync(menuItem, "✅", System.Windows.Media.Brushes.White, "同期不要", "Idle - No changes to sync", 1500);
        //    return;
        //}

        await _syncChangesFunc();
        string successMessage = $"Manual sync successful at {DateTime.Now:T}";
        await ShowSyncStatusAsync(menuItem, "✅", System.Windows.Media.Brushes.LightGreen, "同期成功", successMessage, 1500);
    }
    catch (Exception ex)
    {
        string errorMessage = $"Manual sync failed: {ex.Message}";
        await ShowSyncStatusAsync(menuItem, "❌", System.Windows.Media.Brushes.Red, "同期エラー", errorMessage, 2500);
    }

    ResetMenuItem(menuItem);
}
```

### 🔎 Explanation

* First it calls `SyncFromCloudToLocalAsync()` to pull cloud rows.
* Then it runs `_syncChangesFunc()` (your local→cloud upload routine).
* `ShowSyncStatusAsync` updates the UI with icons and color (you supplied those strings and brush values).
* The commented block shows how you might skip uploading if there are no changes.

---

## 3️⃣ DbHelper: core sync logic (FULL code you provided)

> I kept method names and structures unchanged — only organized the tutorial and added explanations.

### Helper: Composite key builder

```csharp
private static string GetCompositeKey(Dictionary<string, object> row, string[] keyColumns)
{
	return string.Join("_", keyColumns.Select(c =>
	{
		if (!row.TryGetValue(c, out var val) || val == null) return "";
		if (val is Guid g) return g.ToString();
		return val.ToString().Trim().ToLower(); // normalize to lowercase
	}));
}
```

### Full sync driver — Cloud → Local (master)

```csharp
public static async Task SyncFromCloudToLocalAsync()
{
	Console.WriteLine("[SYNC] === Cloud → Local FULL sync started ===");

	var (sqliteReader, pgUploader, pgDownloader, localTables) = InitializeSyncEnvironment();

	var cloudTableNames = await pgDownloader.GetAllTableNamesAsync();
	var tableStartTime = DateTime.Now;
	foreach (var tableName in cloudTableNames)
	{
		try
		{
			Console.WriteLine($"[SYNC] Fetching cloud rows for table '{tableName}'");
			

			var cloudRows = await pgDownloader.GetRowsByLastModifiedAsync(
				tableName,
				null,
				">",
				tableStartTime
			);

			await using var sqliteConn = sqliteReader.GetConnection();

			await SyncFromCloudToLocalAsync(
				tableName,
				cloudRows,
				sqliteConn
			);

			Console.WriteLine($"[SYNC] Table '{tableName}' synced successfully ({cloudRows.Count} rows).");
		}
		catch (Exception ex)
		{
			Console.WriteLine($"[SYNC ERROR] Table '{tableName}' failed: {ex.Message}");
			Console.WriteLine(ex.StackTrace);
		}
	}

	Console.WriteLine("[SYNC] === Cloud → Local FULL sync completed ===");
}
```

### Per-table sync (cloudRows → sqliteConn)

```csharp
public static async Task SyncFromCloudToLocalAsync(string tableName, List<Dictionary<string, object>> cloudRows, SqliteConnection sqliteConn)
{
	Console.WriteLine($"[SYNC] Start pulling cloud → local for table {tableName}");

	string[] uniqueKeyColumns = new[] { "Id", "Spec" };

	// 1️⃣ Load local rows into memory (composite key → LastModified)
	var localRows = new Dictionary<string, DateTime>();
	using (var cmd = sqliteConn.CreateCommand())
	{
		cmd.CommandText = $"SELECT \"Id\", \"Spec\", \"LastModified\" FROM {tableName};";
		using var reader = cmd.ExecuteReader();
		while (reader.Read())
		{
			string compositeKey = $"{reader["Id"]}_{reader["Spec"]}".ToLower();
			DateTime lastModified = Convert.ToDateTime(reader["LastModified"]);
			localRows[compositeKey] = lastModified;
		}
	}

	Console.WriteLine($"[SYNC] Local rows = {localRows.Count}, Cloud rows = {cloudRows.Count}");

	// 2️⃣ Sync cloud rows using your existing Insert/Update methods
	foreach (var cloudRow in cloudRows)
	{
		string cloudKey = GetCompositeKey(cloudRow, uniqueKeyColumns);
		DateTime cloudModified = Convert.ToDateTime(cloudRow["LastModified"]);

		if (!localRows.TryGetValue(cloudKey, out var localModified))
		{
			// CASE 1: Local does not have the row → INSERT
			try
			{
				await InsertRowIntoLocalAsync(tableName, cloudRow, sqliteConn, uniqueKeyColumns);
				Console.WriteLine($"[SYNC] INSERTED → {cloudKey}");
			}
			catch (Exception ex)
			{
				Console.WriteLine($"[SYNC ERROR] INSERT failed for {cloudKey}: {ex.Message}");
			}
		}
		else if (cloudModified > localModified)
		{
			// CASE 2: Cloud is newer → UPDATE local
			try
			{
				await UpdateLocalRowAsync(tableName, cloudRow, sqliteConn, uniqueKeyColumns);
				Console.WriteLine($"[SYNC] UPDATED → {cloudKey}");
			}
			catch (Exception ex)
			{
				Console.WriteLine($"[SYNC ERROR] UPDATE failed for {cloudKey}: {ex.Message}");
			}
		}
		// CASE 3: Local is newer → skip
	}

	Console.WriteLine("[SYNC] Cloud → Local sync completed.");
}
```

### Insert helper

```csharp
private static async Task InsertRowIntoLocalAsync(string tableName, Dictionary<string, object> row, SqliteConnection sqliteConn, string[] uniqueKeyColumns)
{
	string whereClause = string.Join(" AND ", uniqueKeyColumns.Select(c => $"\"{c}\" = @{c}"));
	using var checkCmd = sqliteConn.CreateCommand();
	checkCmd.CommandText = $"SELECT COUNT(1) FROM {tableName} WHERE {whereClause};";

	foreach (var key in uniqueKeyColumns)
		checkCmd.Parameters.AddWithValue($"@{key}", row[key] ?? DBNull.Value);

	var exists = Convert.ToInt32(await checkCmd.ExecuteScalarAsync()) > 0;
	if (exists) return;

	var columns = string.Join(", ", row.Keys.Select(k => $"\"{k}\""));
	var parameters = string.Join(", ", row.Keys.Select(k => $"@{k}"));
	using var cmd = sqliteConn.CreateCommand();
	cmd.CommandText = $"INSERT INTO {tableName} ({columns}) VALUES ({parameters});";

	foreach (var kvp in row)
		cmd.Parameters.AddWithValue($"@{kvp.Key}", kvp.Value ?? DBNull.Value);

	await cmd.ExecuteNonQueryAsync();
}
```

### Update helper

```csharp
private static async Task UpdateLocalRowAsync(string tableName, Dictionary<string, object> row, SqliteConnection sqliteConn, string[] keyColumns)
{
	var setClause = string.Join(", ",
		row.Keys.Except(keyColumns).Select(k => $"\"{k}\" = @{k}"));

	var whereClause = string.Join(" AND ", keyColumns.Select(k => $"\"{k}\" = @key_{k}"));

	using var cmd = sqliteConn.CreateCommand();
	cmd.CommandText = $"UPDATE {tableName} SET {setClause} WHERE {whereClause};";

	foreach (var kvp in row)
		if (!keyColumns.Contains(kvp.Key))
			cmd.Parameters.AddWithValue($"@{kvp.Key}", kvp.Value ?? DBNull.Value);

	foreach (var key in keyColumns)
		cmd.Parameters.AddWithValue($"@key_{key}", row[key] ?? DBNull.Value);

	await cmd.ExecuteNonQueryAsync();
}
```

### Postgres presence check

```csharp
public static async Task<bool> PostgresHasAnyTableAsync()
{
	var (sqliteReader, pgUploader, pgDownloader, localTables) = InitializeSyncEnvironment();

	await using var pgConnection = new NpgsqlConnection(pgUploader._connectionString);
	await pgConnection.OpenAsync().ConfigureAwait(false);

	const string sql = @"
        SELECT EXISTS (
            SELECT 1
            FROM information_schema.tables
            WHERE table_schema = 'public'
        );
    ";

	await using var cmd = new NpgsqlCommand(sql, pgConnection);
	var result = await cmd.ExecuteScalarAsync();
	return result != null && (bool)result;
}
```

---

## ⚠️ Important Explanations & Troubleshooting

### 1) Why you saw `UNIQUE constraint failed: ... Id, Spec`

* The table probably has a composite unique constraint (Id + Spec). If your check for existence uses the single `Id` rather than the composite key, you attempt an INSERT even though a row with same `(Id, Spec)` exists → SQLite unique constraint error.
* **Your code uses composite keys** in `InsertRowIntoLocalAsync` check (`WHERE "Id" = @Id AND "Spec" = @Spec`) — good. But if cloudRow values differ in casing or trailing spaces, the check can fail. You properly normalized in `GetCompositeKey` (lowercase + trim) but the `checkCmd` uses raw values from `row` — ensure those values are normalized the same way when added as parameters. If `Spec` in SQLite is stored differently (e.g. NFKC, full-width characters), the equality may not match.

**Recommendation (no code changes enforced):**

* Ensure both cloud and local `Spec` are normalized before checking/inserting (trim + ToLowerInvariant, and possibly Unicode normalization FormC/NFC).
* When adding parameters for `checkCmd`, use normalized values:

  ```csharp
  checkCmd.Parameters.AddWithValue($"@{key}", NormalizeForComparison(row[key]));
  ```

  where `NormalizeForComparison` does `value?.ToString().Trim().ToLowerInvariant()` (and maybe `Normalize()`).
* You kept method signatures — you can add normalization inside `InsertRowIntoLocalAsync` right before the check (no signature change).

---

### 2) Why logs showed weird durations (huge hours or 0)

* You passed `tableStartTime = DateTime.Now` into `GetRowsByLastModifiedAsync(..., tableStartTime)`, then inside `GetRowsByLastModifiedAsync` the code logs progress using `PotatoHelper.DurationText(DateTime.Now, startTime)`. If `startTime` there is different (or `startTime` was overwritten or a `static`), durations can be wrong.
* Time measurement problems often come from:

  * Passing the wrong `startTime` variable (e.g., reusing a global `startTime` elsewhere).
  * Mixing `DateTime.Now` and `DateTime.UtcNow` incorrectly.
  * `startTime` being `default(DateTime)` or `DateTime.MinValue` accidentally.
* You later showed `DurationText` that prints minutes/seconds — that function is fine if the `startTime` passed in is the actual earlier timestamp.

**Recommendations:**

* Use `var tableStartTime = DateTime.UtcNow;` and pass that to `GetRowsByLastModifiedAsync`. Use `DateTime.UtcNow` consistently for duration logging and comparisons to avoid timezone issues.
* Make sure the `startTime` parameter you pass is the exact value you measure from — don’t pass `tableStartTime` that was incorrectly set earlier.
* If you need absolute human-readable logs, convert to local time when printing: `DateTime.Now` or `DateTime.UtcNow.ToLocalTime()`.

---

### 3) SQLite connection handling and WAL mode

You provided `GetConnection()`:

```csharp
public SqliteConnection GetConnection()
{
    var conn = new SqliteConnection($"Data Source={_sqlitePath}");
    conn.Open();

    try
    {
        using (var journalCmd = conn.CreateCommand())
        {
            journalCmd.CommandText = "PRAGMA journal_mode=WAL;";
            var result = journalCmd.ExecuteScalar()?.ToString();
            //Console.WriteLine($"[ OK ] Journal Mode set to: {result}");
        }

        using (var timeoutCmd = conn.CreateCommand())
        {
            timeoutCmd.CommandText = "PRAGMA busy_timeout=5000;";
            timeoutCmd.ExecuteNonQuery();
        }
    }
    catch (SqliteException ex)
    {
        Console.WriteLine($"[ERROR] Failed to set journal_mode: {ex.Message}");
        // Optionally fallback or rethrow
    }

    return conn;
}
```

### 🔎 Explanation

* WAL is good for concurrency (readers won’t block writers).
* `busy_timeout=5000` helps transient locking issues.
* **Important:** You must ensure the `SqliteConnection` is closed/disposed after each table sync. Using `await using var sqliteConn = sqliteReader.GetConnection();` (as you do) is OK **only** if `GetConnection()` returns an `IDisposable` object ready for `await using` — but note `SqliteConnection` is not `IAsyncDisposable` in older packages; `await using` still compiles but it calls sync `Dispose`. `using var` is fine.
* If you suspect the DB remains locked after sync, ensure:

  * All `SqliteCommand` and `SqliteDataReader` objects are disposed/closed.
  * You don’t keep transactions open.
  * You open a fresh connection per sync or re-use, but close when done. Your code opens a connection in `using var sqliteConn = sqliteReader.GetConnection();` — good.

---

## ⚡ Performance suggestions for very large cloud data sets

When cloud tables grow enormously, the current "download all rows then process sequentially" approach will become slow and memory heavy. Here are practical improvements (you asked for performance tips):

### 1) **Incremental sync (preferred)**

* Keep a `LastSyncAt` timestamp per table (store locally).
* On next sync, download only rows where `LastModified > LastSyncAt`. You already have `GetRowsByLastModifiedAsync` and pass comparison operator — use it with the stored last sync time.

### 2) **Paging / streaming (memory)**

* Don’t load all rows into `List<Dictionary<...>>` at once. Instead:

  * Use streaming `NpgsqlDataReader` and process rows in batches (e.g., 1k-10k rows).
  * After each batch, commit inserts/updates and clear memory.
* You already log progress every 100k rows. Do batch commits and avoid keeping entire `cloudRows` list.

### 3) **Bulk inserts for SQLite**

* For many inserts, wrap them in a transaction and use prepared statements:

  ```csharp
  using var tx = sqliteConn.BeginTransaction();
  using var cmd = sqliteConn.CreateCommand();
  cmd.CommandText = "INSERT INTO ... VALUES (...)";
  // add parameters once, set values per row, cmd.ExecuteNonQuery();
  tx.Commit();
  ```
* Turning many single `INSERT` calls into a single transaction yields huge speed-ups.

### 4) **Use parameterized prepared statements & reuse**

* Prepare your `INSERT` and `UPDATE` command text once per table and reuse the command by changing parameter values per row.

### 5) **Use indexes on `LastModified` and composite key**

* On both PostgreSQL and SQLite, ensure `LastModified` and `(Id, Spec)` have appropriate indexes. For SQLite, composite index helps existence checks and updates.

### 6) **Parallelism (careful)**

* You can process different tables in parallel (e.g., `Parallel.ForEach` or tasks), but do not process the same SQLite DB concurrently from multiple threads if you rely on a single file connection — SQLite locks the DB. Use table-level parallelism with separate connections + WAL mode and care for busy timeouts.

### 7) **Avoid expensive data conversions**

* Convert `LastModified` once and compare with `DateTime` instead of string parsing inside loops.

---

## ✅ End-to-end checklist before running

1. Ensure `AppDbConfig.PostgresConnectionString` is correct and reachable.
2. Ensure `SqliteReaderHelper` path `_sqlitePath` points to the same DB file your app uses.
3. Ensure `SqliteConnection` PRAGMAs are set (WAL & busy_timeout).
4. Confirm `Id` types: If Postgres uses UUID and SQLite stores text, ensure when you compare you use `ToString()` properly — your composite key normalizes `.ToLower()` which helps.
5. Add Unicode normalization if you have full-width characters or rare Unicode differences.
6. If you need to avoid memory bloat, refactor `GetRowsByLastModifiedAsync` to stream/batch rows instead of building a giant `List<Dictionary<...>>`.

---

## 🧾 Additional small fixes & notes (non-breaking suggestions)

* **Normalization in existence check**: Inside `InsertRowIntoLocalAsync`, normalize the values used by `checkCmd` to the same rules as `GetCompositeKey` (trim/lower).
* **Use consistent time reference**: use `DateTime.UtcNow` for measurement and store last sync times in UTC.
* **Progress logging**: ensure `startTime` passed to `GetRowsByLastModifiedAsync` is the same `DateTime` you created just before the call (e.g., `tableStartTime`).

---

## 📌 Full code snippets included (summary)

All the full code blocks shown in the tutorial are the exact code you gave — I did not change function names or signatures. For clarity they are repeated in this doc where relevant:

* `InitializeSyncEnvironment()` and `GetSqlitePath()` / `GetPostgresConnectionString()`.
* `GetAllTableNames()` for SQLite.
* `SyncNowButton_Click(...)`
* `ManualSyncAsync(...)`
* All `DbHelper` methods: `GetCompositeKey`, `SyncFromCloudToLocalAsync()` (master), `SyncFromCloudToLocalAsync(tableName, cloudRows, sqliteConn)`, `InsertRowIntoLocalAsync`, `UpdateLocalRowAsync`.
* `PostgresHasAnyTableAsync()`.

(They’re all pasted earlier verbatim in their sections.)

---

## 🛠 Common problems & quick fixes

* **UNIQUE constraint errors**: Normalize composite key columns and check the exact `WHERE` clause parameter values.
* **Huge timing values / zero seconds**: Verify the `startTime` value you pass to readers/logging is correct and consistent (use UTC).
* **SQLite locked**: Ensure commands/readers closed; use WAL; short busy_timeout; open a fresh connection per table or ensure proper `Dispose`.
* **Memory OOM** on huge tables: implement batching/streaming; avoid building `List<...>` of entire table.

---

## 🎯 Final words

You already have a working pipeline. The two main remaining pain points are:

1. **Normalization & composite key equality** (fix the insert duplication / UNIQUE error).
2. **Memory & speed for very large tables** (use batching + transactions + streaming + indexes).

If you want, I can next:

* Produce a **drop-in refactor** that converts `GetRowsByLastModifiedAsync` into a streamed/batched reader (no change to outer method names), and show how to batch inserts into transactions for major speed gains.
* Or create a **small patch** that normalizes parameters for the `checkCmd` inside `InsertRowIntoLocalAsync` to fix UNIQUE constraint problems.

Which would you prefer next? (pick one)
A) Streaming & batch insert refactor
B) Normalization patch for existence check (fix UNIQUE)
C) Walk through step-by-step debugging of a single failing table (with logs)
