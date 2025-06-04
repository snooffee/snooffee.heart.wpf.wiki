# 🚀 How to Run `DbAsync` to Sync the Database When WPF App Starts & Closes

* How to **run async code safely** in WPF when the app **starts** and when it **closes**.
* How to **avoid freezing** your app by handling asynchronous database sync properly.
* Step-by-step explanation of the code with helpful icons and comments.

---

## 🏁 Part 1: Run `DbAsync` When Your App Closes (MainWindow Close Event)

### Why is this important?

When your app closes, you want to **save your data to the database**. But if you do it the wrong way, your app may freeze or crash because it’s waiting for a long operation to finish on the UI thread.

### ✅ The correct way: Use async-await with event cancellation

---

### Step 1: Add a flag to prevent the close event from running twice 🚦

```csharp
public static bool _isClosing = false;
```

This flag makes sure your close logic runs only once.

---

### Step 2: Subscribe to the Closing event in your `MainWindow` constructor

```csharp
public MainWindow()
{
    InitializeComponent();
    
    // Your existing initialization...

    this.Closing += MainWindow_Closing;  // Attach event handler
}
```

---

### Step 3: Write the `MainWindow_Closing` async method that handles the close safely

```csharp
public async void MainWindow_Closing(object sender, System.ComponentModel.CancelEventArgs e)
{
    if (_isClosing)
        return;  // 🔁 Prevent the method from running multiple times
    
    e.Cancel = true;  // 🛑 Cancel the immediate close to finish our async work first
    
    _isClosing = true;  // ⏳ Mark closing in progress
    
    try
    {
        await PotatoHelper.DbAsync();  // 🥔 Your async database sync method
    }
    catch (Exception ex)
    {
        Console.WriteLine(ex);  // 📢 Log any errors
    }
    
    _isClosing = false;  // 🔓 Reset the flag
    
    this.Closing -= MainWindow_Closing;  // ❌ Unsubscribe to avoid infinite loops
    this.Close();  // 🚪 Now close the window for real
}
```

---

### 🧠 Explanation:

| Line or Concept                      | What it does                                     | Why it's important                         |
| ------------------------------------ | ------------------------------------------------ | ------------------------------------------ |
| `_isClosing` flag                    | Ensures the close event handler runs only once   | Prevents the app from freezing or crashing |
| `e.Cancel = true;`                   | Stops the window from closing immediately        | Allows async operations to complete first  |
| `await PotatoHelper.DbAsync()`       | Runs your database save operation asynchronously | Keeps UI responsive and avoids freezing    |
| `this.Closing -= MainWindow_Closing` | Unsubscribes event handler to prevent recursion  | Prevents endless closing calls             |
| `this.Close();`                      | Closes the window after async operations finish  | Completes the close process                |

---

## 🏁 Part 2: Run `DbAsync` When Your App Starts (MainWindowViewModel Constructor)

### Why?

You might want to sync your local SQLite database with your remote PostgreSQL cloud database every time the app starts.

---

### Step 1: Fire-and-forget async call in your ViewModel constructor

```csharp
public MainWindowViewModel()
{
    _ = RunApplyAsync();  // Fire and forget safely
}

private async Task RunApplyAsync()
{
    try
    {
        await PotatoHelper.DbAsync().ConfigureAwait(false);  // Sync DB async, don't block UI thread
    }
    catch (Exception ex)
    {
        Console.WriteLine(ex);  // Log errors
    }
}
```

---

### 🧠 Explanation:

* `ConfigureAwait(false)` tells the program **not to resume on the UI thread** after the await, improving performance.
* The `_ =` syntax means you **don’t wait for the async method to finish** in the constructor but you still handle exceptions.
* This way, your app stays **fast and responsive** on startup.

---

## 🥔 Part 3: Your Helper Class `PotatoHelper` for Database Sync

Here is your async method that does all the heavy lifting for syncing databases:

```csharp
public static class PotatoHelper
{
    // ✅ Asynchronous database reload
    public static async Task DbAsync()
    {
        try
        {
            // 1️⃣ Prepare connection strings and helpers
            var sqlitePath = Postgres.GetSqlitePath();
            var pgConnStr = Postgres.GetPostgresConnectionString();

            var sqliteReader = new SqliteReaderHelper(sqlitePath);
            var pgUploader = new PostgresUploader(pgConnStr);
            var pgDownloader = new PostgresDownloader(pgConnStr);

            // 2️⃣ Get tables to sync
            var allLocalTables = sqliteReader.GetAllTableNames();
            var localTables = Postgres.FilterTables(allLocalTables);

            var createdTables = new HashSet<string>();

            await using var pgConnection = new NpgsqlConnection(pgUploader._connectionString);
            await pgConnection.OpenAsync().ConfigureAwait(false);

            // 3️⃣ Create missing tables & upload data to PostgreSQL
            foreach (var table in localTables)
            {
                if (await pgDownloader.DoesTableExistAsync(table).ConfigureAwait(false))
                    continue;

                Console.WriteLine($"[INFO] Creating new table '{table}' in PostgreSQL...");

                var sqliteColumns = sqliteReader.GetTableColumns(table);
                var typedColumns = sqliteColumns.ToDictionary(
                    col => col.Name,
                    col => SqliteReaderHelper.MapSqliteTypeToDotNetType(col.DataType, col.Name)
                );

                await pgUploader.CreateTableAsync(pgConnection, table, typedColumns).ConfigureAwait(false);

                var allSqliteRows = sqliteReader.ReadAllRows(table);

                int batchSize = AppDbConfig.BatchSize;
                List<Dictionary<string, object>> batchRows = new();

                foreach (var row in allSqliteRows)
                {
                    batchRows.Add(row);

                    if (batchRows.Count >= batchSize)
                    {
                        await pgUploader.InsertRowsAsync(table, sqliteColumns, batchRows);
                        batchRows.Clear();
                    }
                }

                if (batchRows.Count > 0)
                {
                    await pgUploader.InsertRowsAsync(table, sqliteColumns, batchRows);
                }

                createdTables.Add(table);
            }

            // 4️⃣ Pull changes from PostgreSQL & sync local edits
            var allRemoteTables = await pgDownloader.GetAllTableNamesAsync().ConfigureAwait(false);
            var remoteTables = Postgres.FilterTables(allRemoteTables);

            foreach (var table in remoteTables)
            {
                try
                {
                    Console.WriteLine($"[INFO] Syncing table '{table}'...");

                    var columns = await Postgres.GetTableColumnsAsync(pgDownloader, table).ConfigureAwait(false);

                    var lastSyncTime = sqliteReader.GetLastSyncTimeFromMetadata(table);

                    var pgRows = await pgDownloader.ReadModifiedRowsAsync(table, lastSyncTime).ConfigureAwait(false);

                    Postgres.PullUpdatesFromPostgres(table, columns, pgRows, sqliteReader);

                    var editedRows = Postgres.GetEditedRows(sqliteReader, table);

                    if (editedRows.Count == 0)
                    {
                        Console.WriteLine($"[INFO] No local edits to sync for '{table}'.");
                        continue;
                    }

                    var pgRowsDict = Postgres.CreateRowDictionary(pgRows);

                    await Postgres.SyncLocalEditsToPostgresAsync(
                        table, columns, editedRows, pgRowsDict, pgUploader, sqliteReader
                    ).ConfigureAwait(false);

                    var editedRowIds = Postgres.ExtractRowIds(editedRows);

                    await Postgres.ResetEditedFlagsAsync(
                        table, editedRowIds, pgUploader, sqliteReader
                    ).ConfigureAwait(false);

                    sqliteReader.UpdateLastSyncTimeInMetadata(table, DateTime.UtcNow);

                    Console.WriteLine($"[INFO] Sync complete for '{table}'.");
                }
                catch (Exception exTable)
                {
                    Console.WriteLine($"[ERROR] Failed to sync table '{table}': {exTable.Message}");
                    Console.WriteLine(exTable);
                }
            }

            Console.WriteLine("[SUCCESS] All tables synced successfully.");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"[FATAL] Sync operation failed: {ex.Message}");
            Console.WriteLine(ex);
        }
    }
}
```

---

### 🧠 Explanation of the Helper

* **Step 1:** Prepare your database connections and helpers to work with SQLite and PostgreSQL.
* **Step 2:** Read local tables, filter which ones need syncing.
* **Step 3:** Check if tables exist in PostgreSQL, create them if missing, and upload SQLite data in batches.
* **Step 4:** Sync changes back and forth between SQLite and PostgreSQL to keep data consistent.

---

## 🎯 Summary

| Feature                     | Why use it?                                    | What it fixes                             |
| --------------------------- | ---------------------------------------------- | ----------------------------------------- |
| Async Closing Event Handler | Save data without freezing app                 | Prevent app freeze/crash on exit          |
| Async Startup Sync          | Sync databases in the background at app launch | Faster UI startup, better user experience |
| PotatoHelper.DbAsync        | Handles all database sync logic                | Keeps local and remote databases in sync  |

---

## 🎨 Tips for Learning

* Think of `async` like a **superpower that lets your app do many things at once** without waiting.
* The `await` keyword means "Wait here, but don’t stop everything else."
* Always use flags like `_isClosing` to **prevent your code from running the same thing twice.**
* Write small methods like `RunApplyAsync()` to keep your code **organized and easy to debug.**

---

## To run DbAsync On MainWindow close set as below

```csharp
public partial class MainWindow : Window
{
    public static bool _isClosing = false;
    public MainWindow()
    {
        InitializeComponent();

        var viewModel = (MainWindowViewModel)DataContext;
        staticMenuItemView.DataContext = new StaticMenuItemViewModel(viewModel.data);

        viewModel.DockingManager = _dockingManager;
        ObjectsHelper.RegisterByteToImage();

        this.Closing += MainWindow_Closing;
        
    }

    public async void MainWindow_Closing(object sender, System.ComponentModel.CancelEventArgs e)
    {
        if (_isClosing)
            return; // Prevent reentrance

        e.Cancel = true; // Cancel closing now

        _isClosing = true;

        try
        {
            await PotatoHelper.DbAsync(); // safely await async code
        }
        catch (Exception ex)
        {
            Console.WriteLine(ex);
        }

        _isClosing = false;
        // Unsubscribe to avoid infinite recursion
        this.Closing -= MainWindow_Closing;
        this.Close();  // now close window for real
    }
}
```

## To run DbAsync on window start set as below

```csharp
public MainWindowViewModel()
{
    _ = RunApplyAsync(); // fire-and-forget with proper context
}
private async Task RunApplyAsync()
{
    try
    {
        await PotatoHelper.DbAsync().ConfigureAwait(false);
    }
    catch (Exception ex)
    {
        Console.WriteLine(ex);
    }
}
```

## The Helper

```csharp
public static class PotatoHelper
{
    // ✅ Asynchronous database reload
    public static async Task DbAsync()
    {
        try
        {
            var sqlitePath = Postgres.GetSqlitePath();
            var pgConnStr = Postgres.GetPostgresConnectionString();

            var sqliteReader = new SqliteReaderHelper(sqlitePath);
            var pgUploader = new PostgresUploader(pgConnStr);
            var pgDownloader = new PostgresDownloader(pgConnStr);

            var allLocalTables = sqliteReader.GetAllTableNames();
            var localTables = Postgres.FilterTables(allLocalTables);

            var createdTables = new HashSet<string>();

            await using var pgConnection = new NpgsqlConnection(pgUploader._connectionString);
            await pgConnection.OpenAsync().ConfigureAwait(false);

            // === Step 1: Create missing tables in PostgreSQL and upload data ===
            foreach (var table in localTables)
            {
                if (await pgDownloader.DoesTableExistAsync(table).ConfigureAwait(false))
                    continue;

                Console.WriteLine($"[INFO] Creating new table '{table}' in PostgreSQL...");

                var sqliteColumns = sqliteReader.GetTableColumns(table);
                var typedColumns = sqliteColumns.ToDictionary(
                    col => col.Name,
                    col => SqliteReaderHelper.MapSqliteTypeToDotNetType(col.DataType, col.Name)
                );

                await pgUploader.CreateTableAsync(pgConnection, table, typedColumns).ConfigureAwait(false);

                var allSqliteRows = sqliteReader.ReadAllRows(table);

                int batchSize = AppDbConfig.BatchSize;
                List<Dictionary<string, object>> batchRows = new();

                foreach (var row in allSqliteRows)
                {
                    batchRows.Add(row);

                    if (batchRows.Count >= batchSize)
                    {
                        await pgUploader.InsertRowsAsync(table, sqliteColumns, batchRows);
                        batchRows.Clear();
                    }
                }

                // Insert remaining rows
                if (batchRows.Count > 0)
                {
                    await pgUploader.InsertRowsAsync(table, sqliteColumns, batchRows);
                }


                createdTables.Add(table);
            }

            // === Step 2: Pull PostgreSQL changes and Sync local edits  ===
            var allRemoteTables = await pgDownloader.GetAllTableNamesAsync().ConfigureAwait(false);
            var remoteTables = Postgres.FilterTables(allRemoteTables);

            foreach (var table in remoteTables)
            {
                try
                {
                    Console.WriteLine($"[INFO] Syncing table '{table}'...");

                    var columns = await Postgres.GetTableColumnsAsync(pgDownloader, table).ConfigureAwait(false);

                    // ✅ Get last sync time for this table
                    var lastSyncTime = sqliteReader.GetLastSyncTimeFromMetadata(table);

                    // ✅ Get only the rows modified since last sync time
                    //var modifiedRows = sqliteReader.ReadModifiedRows(table, lastSyncTime);

                    //var pgRows = await pgDownloader.ReadAllRowsAsync(table).ConfigureAwait(false);
                    var pgRows = await pgDownloader.ReadModifiedRowsAsync(table, lastSyncTime).ConfigureAwait(false);


                    // Pull updates from PostgreSQL into SQLite
                    Postgres.PullUpdatesFromPostgres(table, columns, pgRows, sqliteReader);


                    var editedRows = Postgres.GetEditedRows(sqliteReader, table);

                    if (editedRows.Count == 0)
                    {
                        Console.WriteLine($"[INFO] No local edits to sync for '{table}'.");
                        continue;
                    }

                    var pgRowsDict = Postgres.CreateRowDictionary(pgRows);

                    await Postgres.SyncLocalEditsToPostgresAsync(
                        table, columns, editedRows, pgRowsDict, pgUploader, sqliteReader
                    ).ConfigureAwait(false);

                    var editedRowIds = Postgres.ExtractRowIds(editedRows);

                    await Postgres.ResetEditedFlagsAsync(
                        table, editedRowIds, pgUploader, sqliteReader
                    ).ConfigureAwait(false);

                    sqliteReader.UpdateLastSyncTimeInMetadata(table, DateTime.UtcNow);

                    Console.WriteLine($"[INFO] Sync complete for '{table}'.");
                }
                catch (Exception exTable)
                {
                    Console.WriteLine($"[ERROR] Failed to sync table '{table}': {exTable.Message}");
                    Console.WriteLine(exTable);
                }
            }

            Console.WriteLine("[SUCCESS] All tables synced successfully.");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"[FATAL] Sync operation failed: {ex.Message}");
            Console.WriteLine(ex);
        }
    }
}
```