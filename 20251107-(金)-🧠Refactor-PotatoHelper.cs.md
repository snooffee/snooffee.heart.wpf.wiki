# Before Refactor
```csharp
using Fw.Data;
using Npgsql;
using System.Reflection;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Media;
using Application = System.Windows.Application;
using Brush = System.Windows.Media.Brush;
using Color = System.Windows.Media.Color;
using ComboBox = System.Windows.Controls.ComboBox;
using FontFamily = System.Windows.Media.FontFamily;
using FontStyle = System.Windows.FontStyle;
namespace Fw.Helpers
{
    public static class PotatoHelper
    {
        public static DateTime startTime;
        // ✅ Asynchronous database reload
        public static async Task DbAsync()
        {
            var totalTransferredRows = 0;
            var errors = 0;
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
                startTime = DateTime.Now;
                Console.ForegroundColor = ConsoleColor.DarkGreen;
                Logger.Log($"[開始Ａ] Create missing tables in PostgreSQL and upload data ({startTime:yyyy/MM/dd HH:mm:ss})");
                Console.ResetColor();
                int table_no = 1;
                foreach (var table in localTables)
                {
                    try
                    {
                        if (await pgDownloader.DoesTableExistAsync(table).ConfigureAwait(false))
                            continue;

                        var sqliteColumns = sqliteReader.GetTableColumns(table);
                        var typedColumns = sqliteColumns.ToDictionary(
                            col => col.Name,
                            col => SqliteReaderHelper.MapSqliteTypeToDotNetType(col.DataType, col.Name)
                        );

                        await pgUploader.CreateTableAsync(pgConnection, table, typedColumns).ConfigureAwait(false);

                        var allSqliteRows = sqliteReader.ReadAllRows(table);
                        if (allSqliteRows.Count == 0)
                        {
                            Console.WriteLine($"{new string(' ', 5)}{table_no}. {table}　Created in PostgreSQL");
                            table_no++;
                            continue;
                        }
                        const int batchSize = AppDbConfig.BatchSize;
                        var batchRows = new List<Dictionary<string, object>>(batchSize);
                        foreach (var row in allSqliteRows)
                        {
                            batchRows.Add(row);

                            if (batchRows.Count >= batchSize)
                            {
                                await pgUploader.InsertDicRowsAsync(table, sqliteColumns, batchRows);
                                totalTransferredRows += batchRows.Count;
                                batchRows.Clear();
                            }
                        }
                        if (batchRows.Count > 0)
                        {
                            await pgUploader.InsertDicRowsAsync(table, sqliteColumns, batchRows);
                            totalTransferredRows += batchRows.Count;
                        }
                        createdTables.Add(table);
                        Console.ForegroundColor = ConsoleColor.Cyan;
                        Console.WriteLine($"{new string(' ', 5)}{table_no}. {table}　Created in PostgreSQL");
                        Console.ResetColor();
                        table_no++;
                    }
                    catch (Exception exCreate)
                    {
                        Console.ForegroundColor = ConsoleColor.Red;
                        Console.WriteLine($"[失敗Ｂ] Failed to create/upload table '{table}': {exCreate.Message}");
                        Console.ResetColor();
                        Console.WriteLine(exCreate);
                        errors++;
                    }
                }
                if (table_no > 1)
                {
                    var durationText = DurationText(DateTime.Now, startTime);
                    Console.ForegroundColor = ConsoleColor.DarkGreen;
                    Logger.Log($"[完成Ａ] {DateTime.Now:yyyy/MM/dd HH:mm:ss} {table_no - 1} テーブルが作成しました。（{durationText})");
                    Console.ResetColor();
                }


                startTime = DateTime.Now;
                Console.ForegroundColor = ConsoleColor.Green;
                Logger.Log($"[開始Ｂ] Pull PostgreSQL changes and Sync local edits ({startTime:yyyy/MM/dd HH:mm:ss})");
                Console.ResetColor();

                var allRemoteTables = await pgDownloader.GetAllTableNamesAsync().ConfigureAwait(false);
                var remoteTables = Postgres.FilterTables(allRemoteTables);
                table_no = 1;
                foreach (var table in remoteTables)
                {
                    try
                    {
                        Console.ForegroundColor = ConsoleColor.Cyan;
                        Console.WriteLine($"{new string(' ', 5)}{table_no}. {table}　のデータ取得を開始．．．");
                        Console.ResetColor();
                        table_no++;

                        var columns = await Postgres.GetTableColumnsAsync(pgDownloader, table).ConfigureAwait(false);

                        var lastSyncTime = sqliteReader.GetLastSyncTimeFromMetadata(table);

                        // STEP 1: Pull from PostgreSQL to SQLite
                        //var pgRowsNew = await pgDownloader.GetRowsByLastModifiedAsync(table, lastSyncTime, ">", startTime).ConfigureAwait(false);

                        //var totalNewPostgres = await Postgres.PullUpdatesFromPostgres(table, columns, pgRowsNew, sqliteReader, startTime);
                        //if (totalNewPostgres > 0)
                        //{
                        //    totalTransferredRows += totalNewPostgres;
                        //    Console.WriteLine($"{new string(' ', 8)}◎ PostgreSQLからのデータ取得完了 （{DurationText(DateTime.Now, startTime)} 経過、{totalNewPostgres} 行）");

                        //}

                        // STEP 2: Push local edits to PostgreSQL

                        /*The following were removed due to SyncLocalEditsToPostgresStreamingAsync() streams rows directly from SQLite.*/
                        //Console.WriteLine($"{new string(' ', 8)}■ ローカルの未同期データを取得中... （{DurationText(DateTime.Now, startTime)} 経過）");

                        //var editedRows = await Postgres.GetEditedRowsAsync(sqliteReader, table, startTime);
                        //if (editedRows.Count == 0)
                        //{
                        //    Console.WriteLine($"{new string(' ', 8)}■ 同期するローカルの編集はありません （{DurationText(DateTime.Now, startTime)} 経過）");
                        //    continue;
                        //}

                        //totalTransferredRows += editedRows.Count;
                        //Console.WriteLine($"{new string(' ', 8)}■ ローカルの未同期データ件数: {editedRows.Count} 件 （{DurationText(DateTime.Now, startTime)} 経過）");

                        //var pgRowsExisting = await pgDownloader.GetRowsByLastModifiedAsync(table, lastSyncTime, "<", startTime).ConfigureAwait(false);

                        //var pgRowsDict = pgRowsExisting
                        //    .ToDictionary(
                        //        row => (Convert.ToInt64(row["Id"]), row["Spec"]?.ToString() ?? string.Empty),
                        //        row => row
                        //    );
                        //Console.WriteLine($"{new string(' ', 10)}◎ PostgreSQLからの既存データ取得完了 （{pgRowsDict.Count} 件）");


                        Console.WriteLine($"{new string(' ', 8)}■ ローカルの編集内容をPostgreSQLに同期中...(Push to PostgreSQL...)");
                        var editedRowIds = new List<string>();
                        totalTransferredRows += await Postgres.SyncLocalEditsToPostgresStreamingAsync(table, columns, pgUploader, sqliteReader, startTime, editedRowIds).ConfigureAwait(false); // <- collect IDs during the sync!

                        Console.WriteLine($"{new string(' ', 8)}◎ ローカル編集の同期が完了しました （{DurationText(DateTime.Now, startTime)} 経過）");

                        //var editedRowIds = Postgres.ExtractRowIds(editedRows);
                        //await Postgres.ResetEditedFlagsAsync(table, editedRowIds, pgUploader, sqliteReader, startTime).ConfigureAwait(false);
                        if (editedRowIds.Count > 0)
                        {
                            Console.WriteLine($"{new string(' ', 8)}■ 編集フラグをリセット中... 件数: {editedRowIds.Count}");
                            await Postgres.ResetEditedFlagsAsync(table, editedRowIds, pgUploader, sqliteReader, startTime);
                            Console.WriteLine($"{new string(' ', 8)}◎ 編集フラグのリセット完了（{DurationText(DateTime.Now, startTime)} 経過）");
                        }

                        Console.WriteLine($"{new string(' ', 8)}■ 最終同期日時を更新中...");
                        await sqliteReader.UpdateLastSyncTimeInMetadata(table, DateTime.Now);
                        Console.WriteLine($"{new string(' ', 8)}◎ 最終同期日時を更新しました（{DurationText(DateTime.Now, startTime)} 経過）");

                        Console.WriteLine($"{new string(' ', 8)}■ テーブル '{table}' の同期が完了しました （{DurationText(DateTime.Now, startTime)} 経過）");
                    }
                    catch (Exception exSync)
                    {
                        Console.ForegroundColor = ConsoleColor.Red;
                        Console.WriteLine($"[ERROR] Failed to sync table '{table}': {exSync.Message}");
                        Console.ResetColor();
                        Console.WriteLine(exSync);
                        errors++;
                    }
                }

                if (errors == 0)
                {
                    var durationText = DurationText(DateTime.Now, startTime);
                    Console.ForegroundColor = ConsoleColor.Green;
                    Logger.Log($"[完成Ｂ] {DateTime.Now:yyyy/MM/dd HH:mm:ss} （時間：{durationText}、データ：{totalTransferredRows} 件）すべてのテーブルが正常に同期されました。");
                    Console.ResetColor();
                    Logger.Log(new string('ー', 45));
                }
                else
                {
                    Console.ForegroundColor = ConsoleColor.Red;
                    Console.WriteLine($"[失敗Ｂ] {errors} 件のテーブル同期に失敗しました。詳細は上記を参照してください。");
                    Console.ResetColor();
                }
            }
            catch (Exception ex)
            {
                Console.ForegroundColor = ConsoleColor.Yellow;
                Console.WriteLine($"[FATAL] Sync operation failed: {ex.Message}");
                Console.ResetColor();
                Console.WriteLine(ex);
            }
        }
        public static T? FindVisualChild<T>(DependencyObject parent) where T : DependencyObject
        {
            if (parent == null) return null;

            for (int i = 0; i < VisualTreeHelper.GetChildrenCount(parent); i++)
            {
                var c = VisualTreeHelper.GetChild(parent, i);
                if (c is T tChild)
                    return tChild;

                var result = FindVisualChild<T>(c);
                if (result != null)
                    return result;
            }
            return null;
        }
        public static T Run<T>(this T obj, Action<T> action)
        {
            action(obj);
            return obj;
        }
        public static async Task<T> RunAsync<T>(this Task<T> task, Func<T, Task> func)
        {
            var result = await task.ConfigureAwait(false);
            await func(result).ConfigureAwait(false);
            return result;
        }
        public static async Task<TResult> RunAsync<T, TResult>(this Task<T> task, Func<T, Task<TResult>> func)
        {
            var result = await task.ConfigureAwait(false);
            return await func(result).ConfigureAwait(false);
        }

        public static async Task RunAsync(this Task task, Func<Task> func)
        {
            await task.ConfigureAwait(false);
            await func().ConfigureAwait(false);
        }


        public static string GetResource(string resourceKey)
        {
            return (string)Application.Current.Resources[resourceKey];
        }
        public static string DurationText(DateTime endTime, DateTime startTime)
        {
            var span = endTime - startTime;
            return span.TotalSeconds >= 60
                ? $"{(int)span.TotalMinutes}分 {(int)(span.TotalSeconds % 60)}秒"
                : $"{(int)span.TotalSeconds}秒";
        }

        public static System.Windows.Controls.TextBox GetComboBoxEditableTextBox(ComboBox comboBox)
        {
            if (comboBox.Template != null)
            {
                comboBox.ApplyTemplate();
                return comboBox.Template.FindName("PART_EditableTextBox", comboBox) as System.Windows.Controls.TextBox;
            }
            return null;
        }

        public static void LoadWithItems(ComboBox comboBox, List<int> items, TextChangedEventHandler handler)
        {
            comboBox.ItemsSource = items;

            var textBox = GetComboBoxEditableTextBox(comboBox);
            if (textBox != null)
            {
                textBox.TextChanged -= handler;
                textBox.TextChanged += handler;
            }
        }
        public static void LoadWithTagItems(ComboBox comboBox, TextChangedEventHandler handler)
        {
            if (comboBox.Tag is string tagString)
            {
                ////var items = tagString.Split(',')
                //                     .Select(s => int.TryParse(s.Trim(), out var value) ? value : (int?)null)
                //                     .Where(i => i.HasValue)
                //                     .Select(i => i.Value)
                //                     .ToList();

                var items = tagString.Split(',')
                                     .Select(s => int.TryParse(s.Trim(), out var value) ? (int?)value : null)
                                     .OfType<int>() // removes nulls safely
                                     .ToList();

                comboBox.ItemsSource = items;
            }

            var textBox = GetComboBoxEditableTextBox(comboBox);
            if (textBox != null && handler != null)
            {
                textBox.TextChanged -= handler;
                textBox.TextChanged += handler;
            }
        }

        public static bool ContainsZeroValueExceptDeleteable(IEnumerable<object> items)
        {
            if (items == null) return false;

            foreach (var item in items)
            {
                if (item == null) continue;

                var props = item.GetType().GetProperties(BindingFlags.Public | BindingFlags.Instance)
                                .Where(p => p.Name != "Deleteable");

                foreach (var prop in props)
                {
                    var val = prop.GetValue(item);

                    if (val != null)
                    {
                        try
                        {
                            double decValue = Convert.ToDouble(val);
                            if (decValue == AppDbConfig.EmptyValue)
                            {
                                return true;
                            }
                        }
                        catch
                        {
                            // Not numeric or cannot convert, ignore
                        }
                    }
                }
            }

            return false;
        }

        ////public static Brush TryGetBrush(string value, Brush fallback)
        //{
        //    try { return (Brush)new BrushConverter().ConvertFromString(value); }
        //    catch { return fallback; }
        //}
        public static Brush TryGetBrush(string value, Brush fallback)
        {
            try
            {
                if (new BrushConverter().ConvertFromString(value) is Brush brush)
                    return brush;
            }
            catch { }
            return fallback;
        }


        public static double TryGetDouble(string value, double fallback)
        {
            return double.TryParse(value, out var result) ? result : fallback;
        }

        ////public static FontWeight TryGetFontWeight(string value, FontWeight fallback)
        //{
        //    try { return (FontWeight)new FontWeightConverter().ConvertFromString(value); }
        //    catch { return fallback; }
        //}

        //public static FontStyle TryGetFontStyle(string value, FontStyle fallback)
        //{
        //    try { return (FontStyle)new FontStyleConverter().ConvertFromString(value); }
        //    catch { return fallback; }
        //}

        public static FontWeight TryGetFontWeight(string value, FontWeight fallback)
        {
            try
            {
                return new FontWeightConverter().ConvertFromString(value) as FontWeight? ?? fallback;
            }
            catch
            {
                return fallback;
            }
        }

        public static FontStyle TryGetFontStyle(string value, FontStyle fallback)
        {
            try
            {
                return new FontStyleConverter().ConvertFromString(value) as FontStyle? ?? fallback;
            }
            catch
            {
                return fallback;
            }
        }

        public static FontFamily TryGetFontFamily(string value, FontFamily fallback)
        {
            try { return new FontFamily(value); }
            catch { return fallback; }
        }

        public static Color BrushToColor(Brush brush, Color fallback)
        {
            if (brush is SolidColorBrush scb)
                return scb.Color;
            return fallback;
        }
    }
}
```
---

# After Refactor by separate into differences Methods
```csharp
// ✅ Asynchronous database reload
public static async Task DbAsync()
{
    var totalTransferredRows = 0;
    var errors = 0;

    try
    {
        // initialize environment
        var (sqliteReader, pgUploader, pgDownloader, localTables) = Postgres.InitializeSyncEnvironment();

        // open a connection for CreateTable operations
        await using var pgConnection = new NpgsqlConnection(pgUploader._connectionString);
        await pgConnection.OpenAsync().ConfigureAwait(false);

        // Phase A: create missing tables and upload data
        var startTimeA = DateTime.Now;
        startTime = startTimeA; // if other code expects a static startTime variable; otherwise remove
        Console.ForegroundColor = ConsoleColor.DarkGreen;
        Logger.Log($"[開始Ａ] Create missing tables in PostgreSQL and upload data ({startTimeA:yyyy/MM/dd HH:mm:ss})");
        Console.ResetColor();

        // Create missing tables & upload. Returns (rowsTransferred, errorsOccurred)
        var (transferredA, errorsA) = await Postgres.CreateMissingTablesAndUploadAsync(
            sqliteReader, pgUploader, pgDownloader, pgConnection, localTables, startTimeA).ConfigureAwait(false);

        totalTransferredRows += transferredA;
        errors += errorsA;

        // Phase A summary
        var durationA = PotatoHelper.DurationText(DateTime.Now, startTimeA);
        if (transferredA > 0 || errorsA > 0)
        {
            Console.ForegroundColor = ConsoleColor.DarkGreen;
            Logger.Log($"[完成Ａ] {DateTime.Now:yyyy/MM/dd HH:mm:ss} テーブル作成/アップロード完了（{durationA}）");
            Console.ResetColor();
        }

        // Phase B: Pull/post sync
        var startTimeB = DateTime.Now;
        startTime = startTimeB; // keep compatibility if needed elsewhere
        Console.ForegroundColor = ConsoleColor.Green;
        Logger.Log($"[開始Ｂ] Pull PostgreSQL changes and Sync local edits ({startTimeB:yyyy/MM/dd HH:mm:ss})");
        Console.ResetColor();

        var (transferredB, errorsB) = await Postgres.SyncRemoteTablesAsync(sqliteReader, pgUploader, pgDownloader, startTimeB).ConfigureAwait(false);
        totalTransferredRows += transferredB;
        errors += errorsB;

        // Final summary
        Postgres.Logger.LogFinalSummary(totalTransferredRows, errors, startTimeB);
    }
    catch (Exception ex)
    {
        Console.ForegroundColor = ConsoleColor.Yellow;
        Console.WriteLine($"[FATAL] Sync operation failed: {ex.Message}");
        Console.ResetColor();
        Console.WriteLine(ex);
    }
}

```
- The Helpers
```csharp
// --- Helper: Initialize environment (returns List<string>) ---
public static (
    SqliteReaderHelper sqliteReader,
    PostgresUploader pgUploader,
    PostgresDownloader pgDownloader,
    List<string> localTables
) InitializeSyncEnvironment()
{
    var sqlitePath = Postgres.GetSqlitePath();
    var pgConnStr = Postgres.GetPostgresConnectionString();

    var sqliteReader = new SqliteReaderHelper(sqlitePath);
    var pgUploader = new PostgresUploader(pgConnStr);
    var pgDownloader = new PostgresDownloader(pgConnStr);

    var allLocalTables = sqliteReader.GetAllTableNames() ?? Enumerable.Empty<string>();
    var localTables = Postgres.FilterTables(allLocalTables).ToList(); // ensure List<string>

    return (sqliteReader, pgUploader, pgDownloader, localTables);
}
// --- Helper: Create missing tables and upload -- returns (rowsTransferred, errors) ---
public static async Task<(int transferred, int errors)> CreateMissingTablesAndUploadAsync(
    SqliteReaderHelper sqliteReader,
    PostgresUploader pgUploader,
    PostgresDownloader pgDownloader,
    NpgsqlConnection pgConnection,
    List<string> localTables,
    DateTime startTime)
{
    var totalTransferredRows = 0;
    var errors = 0;
    int table_no = 1;

    foreach (var table in localTables)
    {
        try
        {
            if (await pgDownloader.DoesTableExistAsync(table).ConfigureAwait(false))
                continue;

            var sqliteColumns = sqliteReader.GetTableColumns(table);
            var typedColumns = sqliteColumns.ToDictionary(
                col => col.Name,
                col => SqliteReaderHelper.MapSqliteTypeToDotNetType(col.DataType, col.Name)
            );

            await pgUploader.CreateTableAsync(pgConnection, table, typedColumns).ConfigureAwait(false);

            var allSqliteRows = sqliteReader.ReadAllRows(table);
            if (allSqliteRows?.Count > 0)
            {
                totalTransferredRows += await UploadLocalRowsToPostgresAsync(pgUploader, table, sqliteColumns, allSqliteRows).ConfigureAwait(false);
            }

            Console.ForegroundColor = ConsoleColor.Cyan;
            Console.WriteLine($"{new string(' ', 5)}{table_no}. {table}　Created in PostgreSQL");
            Console.ResetColor();
            table_no++;
        }
        catch (Exception exCreate)
        {
            Console.ForegroundColor = ConsoleColor.Red;
            Console.WriteLine($"[失敗Ｂ] Failed to create/upload table '{table}': {exCreate.Message}");
            Console.ResetColor();
            Console.WriteLine(exCreate);
            errors++;
        }
    }

    return (totalTransferredRows, errors);
}
// --- Helper: Upload local rows in batches ---
private static async Task<int> UploadLocalRowsToPostgresAsync(
    PostgresUploader pgUploader,
    string table,
    List<ColumnInfo> sqliteColumns,
    List<Dictionary<string, object>> rows)
{
    int total = 0;
    const int batchSize = AppDbConfig.BatchSize;
    var batch = new List<Dictionary<string, object>>(batchSize);

    foreach (var row in rows)
    {
        batch.Add(row);
        if (batch.Count >= batchSize)
        {
            await pgUploader.InsertDicRowsAsync(table, sqliteColumns, batch).ConfigureAwait(false);
            total += batch.Count;
            batch.Clear();
        }
    }

    if (batch.Count > 0)
    {
        await pgUploader.InsertDicRowsAsync(table, sqliteColumns, batch).ConfigureAwait(false);
        total += batch.Count;
    }

    return total;
}
// --- Helper: Sync remote tables (returns (rowsTransferred, errors)) ---
public static async Task<(int transferred, int errors)> SyncRemoteTablesAsync(
    SqliteReaderHelper sqliteReader,
    PostgresUploader pgUploader,
    PostgresDownloader pgDownloader,
    DateTime startTime)
{
    int totalTransferredRows = 0;
    int errors = 0;
    int table_no = 1;

    var allRemoteTables = await pgDownloader.GetAllTableNamesAsync().ConfigureAwait(false);
    var remoteTables = Postgres.FilterTables(allRemoteTables).ToList(); // ensure List<string>

    foreach (var table in remoteTables)
    {
        try
        {
            Console.ForegroundColor = ConsoleColor.Cyan;
            Console.WriteLine($"{new string(' ', 5)}{table_no}. {table}　のデータ取得を開始．．．");
            Console.ResetColor();
            table_no++;

            var columns = await Postgres.GetTableColumnsAsync(pgDownloader, table).ConfigureAwait(false);

            var lastSyncTime = sqliteReader.GetLastSyncTimeFromMetadata(table);

            Console.WriteLine($"{new string(' ', 8)}■ ローカルの編集内容をPostgreSQLに同期中...(Push to PostgreSQL...)");
            var editedRowIds = new List<string>();
            // SyncLocalEditsToPostgresStreamingAsync returns count of rows synced
            totalTransferredRows += await Postgres.SyncLocalEditsToPostgresStreamingAsync(table, columns, pgUploader, sqliteReader, startTime, editedRowIds).ConfigureAwait(false);

            Console.WriteLine($"{new string(' ', 8)}◎ ローカル編集の同期が完了しました （{PotatoHelper.DurationText(DateTime.Now, startTime)} 経過）");

            if (editedRowIds.Count > 0)
            {
                Console.WriteLine($"{new string(' ', 8)}■ 編集フラグをリセット中... 件数: {editedRowIds.Count}");
                await Postgres.ResetEditedFlagsAsync(table, editedRowIds, pgUploader, sqliteReader, startTime).ConfigureAwait(false);
                Console.WriteLine($"{new string(' ', 8)}◎ 編集フラグのリセット完了（{PotatoHelper.DurationText(DateTime.Now, startTime)} 経過）");
            }

            Console.WriteLine($"{new string(' ', 8)}■ 最終同期日時を更新中...");
            await sqliteReader.UpdateLastSyncTimeInMetadata(table, DateTime.Now).ConfigureAwait(false);
            Console.WriteLine($"{new string(' ', 8)}◎ 最終同期日時を更新しました（{PotatoHelper.DurationText(DateTime.Now, startTime)} 経過）");
            Console.WriteLine($"{new string(' ', 8)}■ テーブル '{table}' の同期が完了しました （{PotatoHelper.DurationText(DateTime.Now, startTime)} 経過）");
        }
        catch (Exception exSync)
        {
            Console.ForegroundColor = ConsoleColor.Red;
            Console.WriteLine($"[ERROR] Failed to sync table '{table}': {exSync.Message}");
            Console.ResetColor();
            Console.WriteLine(exSync);
            errors++;
        }
    }

    return (totalTransferredRows, errors);
}

// --- Logger helpers (kept local/simple) ---
public static class Logger
{
    public static void Log(string msg) => Console.WriteLine(msg);

    public static void LogFinalSummary(int transferred, int errors, DateTime start)
    {
        var duration = PotatoHelper.DurationText(DateTime.Now, start);
        if (errors == 0)
        {
            Console.ForegroundColor = ConsoleColor.Green;
            Console.WriteLine($"[完成Ｂ] {DateTime.Now:yyyy/MM/dd HH:mm:ss} （時間：{duration}、データ：{transferred} 件）すべてのテーブルが正常に同期されました。");
            Console.ResetColor();
            Console.WriteLine(new string('ー', 45));
        }
        else
        {
            Console.ForegroundColor = ConsoleColor.Red;
            Console.WriteLine($"[失敗Ｂ] {errors} 件のテーブル同期に失敗しました。詳細は上記を参照してください。");
            Console.ResetColor();
        }
    }
}
```