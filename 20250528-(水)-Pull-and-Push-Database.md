## 1. Add an **Edit Flag** column to all your tables (both SQLite and PostgreSQL)

* Name it something like `IsEdited` (type: integer or boolean).
* Default value is `0` (not edited).
* When a user edits a row locally, set `IsEdited = 1` for that row.

---

## 2. Pulling data **from PostgreSQL to SQLite**

* For each table, **only update rows in local SQLite where `IsEdited = 0`**, i.e., rows not changed by the user.
* Rows with `IsEdited = 1` (user modified locally) are left untouched so user changes won’t be overwritten.
* For rows in PostgreSQL that don’t exist locally, **insert them** into SQLite with `IsEdited = 0`.

---

## 3. Uploading data **from SQLite to PostgreSQL**

* When uploading, **only push rows where `IsEdited = 1`** (rows modified locally).
* Use UPSERT on PostgreSQL to insert new or update existing rows.
* After successful upload, reset `IsEdited = 0` on those rows locally (mark as clean).

---

## 4. Optional: Use timestamps for better conflict detection

* You can add a `LastModified` timestamp column.
* This can help you detect if the row in PostgreSQL changed since last sync, to avoid overwriting newer data unintentionally.

---

# Summary Table:

| Action                   | Rows affected                   | Behavior                                            |
| ------------------------ | ------------------------------- | --------------------------------------------------- |
| Pull (Postgres → SQLite) | Rows with `IsEdited = 0`        | Update local data to latest server data             |
|                          | New rows (not existing locally) | Insert into local DB with `IsEdited = 0`            |
|                          | Rows with `IsEdited = 1`        | Do **NOT** update, keep local changes               |
| Push (SQLite → Postgres) | Rows with `IsEdited = 1`        | UPSERT to server, then reset `IsEdited = 0` locally |
|                          | Rows with `IsEdited = 0`        | Do nothing                                          |

---

# How to implement the **pull** logic (pseudo-C# example):

```csharp
// For each row from PostgreSQL:
foreach(var pgRow in pgRows)
{
    var localRow = GetLocalRowById(pgRow.Id);
    
    if (localRow == null)
    {
        // Insert new row with IsEdited = 0
        InsertLocalRow(pgRow, isEdited: false);
    }
    else if (localRow.IsEdited == 0)
    {
        // Update local row since it's not edited
        UpdateLocalRow(pgRow);
    }
    // else: skip updating localRow because it is edited locally (IsEdited=1)
}
```

---

# How to implement the **push** logic (pseudo-C# example):

```csharp
// Get all rows locally where IsEdited == 1
var rowsToUpload = GetLocalRowsWhereIsEditedEquals(1);

foreach(var row in rowsToUpload)
{
    UpsertRowToPostgres(row);

    // After successful upload, reset edit flag locally
    SetIsEditedFlag(row.Id, 0);
}
```

---

# Notes:

* Make sure your UI or data-editing logic sets `IsEdited = 1` whenever the user modifies a row.
* Initialize new rows inserted locally with `IsEdited = 1` (since they don’t exist in server yet).
* You can extend this with timestamps and conflict resolution as needed.

---

If you want, I can help you write the full code for these parts — just ask! Would you like me to provide example methods for:

* Marking rows as edited on user change
* Pulling with `IsEdited` logic
* Pushing only edited rows
* Managing SQLite/PostgreSQL schemas with the `IsEdited` column?

---

# **Design with `IsEdited` + `LastModified`**

Combining **`IsEdited`** and **`LastModified` timestamp** columns is a robust way to handle multi-user sync with conflict detection. Here's a detailed step-by-step guide on how to design and implement this:


## 1. Schema Design (PostgreSQL & SQLite)

Add these two columns to **all your tables**:

* `IsEdited` — integer/boolean (`0` or `1`)
  *Tracks if the row was edited locally (1 = edited, 0 = clean)*

* `LastModified` — timestamp/datetime
  *Tracks the last modification time of the row*

Example (PostgreSQL):

```sql
ALTER TABLE your_table
ADD COLUMN IsEdited INTEGER DEFAULT 0,
ADD COLUMN LastModified TIMESTAMP WITHOUT TIME ZONE DEFAULT now();
```

For SQLite:

```sql
ALTER TABLE your_table
ADD COLUMN IsEdited INTEGER DEFAULT 0;
ALTER TABLE your_table
ADD COLUMN LastModified TEXT DEFAULT CURRENT_TIMESTAMP;  -- SQLite stores datetime as text
```

---

## 2. Local Editing Behavior

* When user **modifies a row locally**, set `IsEdited = 1` and update `LastModified = current time`.
* When user **creates a new row locally**, set `IsEdited = 1` and `LastModified = current time`.

---

## 3. Download/Pull data from PostgreSQL → SQLite

**Goal:** Update only unedited rows (`IsEdited = 0`) in SQLite to keep them up to date, and insert new rows.

**Algorithm:**

For each row from PostgreSQL:

* If the row does **not exist** locally, insert it with `IsEdited = 0`.
* Else if local `IsEdited = 0`, update local row with PostgreSQL data (including `LastModified`).
* Else if local `IsEdited = 1`, **skip updating** local row (user has local changes).

---

## 4. Upload/Push data from SQLite → PostgreSQL

**Goal:** Upload only locally edited rows (`IsEdited = 1`), but before overwriting server data:

* Check if local `LastModified` is **newer or equal** than server `LastModified`.
* If yes → UPSERT (update server).
* If no → **Conflict detected** → prompt user to resolve (skip or overwrite).

After successful upload of a row, reset `IsEdited = 0` locally.

---

## 5. Conflict Resolution

* Prompt user with info:
  *"The row with ID=123 was modified on the server after your last edit. Do you want to overwrite the server data or discard your changes?"*

* Based on user choice:

  * Overwrite server data (force UPSERT).
  * Discard local changes (reload row from server).

---

# **Example Pseudocode for Upload (C#):**

```csharp
var editedRows = GetLocalRowsWhereIsEditedEquals(1);

foreach (var localRow in editedRows)
{
    var serverRow = await GetRowFromPostgresAsync(localRow.Id);

    if (serverRow == null || localRow.LastModified >= serverRow.LastModified)
    {
        // Safe to UPSERT
        await UpsertRowToPostgresAsync(localRow);
        SetIsEditedFlag(localRow.Id, 0);  // reset local flag
    }
    else
    {
        // Conflict!
        var userChoice = PromptUserForConflictResolution(localRow, serverRow);

        if (userChoice == OverwriteServer)
        {
            await UpsertRowToPostgresAsync(localRow);
            SetIsEditedFlag(localRow.Id, 0);
        }
        else if (userChoice == DiscardLocal)
        {
            // Reload server data locally
            UpdateLocalRow(serverRow);
            SetIsEditedFlag(localRow.Id, 0);
        }
    }
}
```

---

# **Example Pseudocode for Pull (C#):**

```csharp
var pgRows = await GetAllRowsFromPostgresAsync();

foreach (var pgRow in pgRows)
{
    var localRow = GetLocalRowById(pgRow.Id);

    if (localRow == null)
    {
        InsertLocalRow(pgRow, isEdited: false);
    }
    else if (localRow.IsEdited == 0)
    {
        UpdateLocalRow(pgRow);
    }
    // else: skip update because local row is edited
}
```

---

# **Summary**

| Step                 | What to do                                                             |
| -------------------- | ---------------------------------------------------------------------- |
| **Edit local row**   | Set `IsEdited=1`, update `LastModified` to current time                |
| **Pull from server** | Update only local rows with `IsEdited=0`, insert new rows              |
| **Push to server**   | Upload only rows with `IsEdited=1` <br> Check timestamps for conflicts |
| **Conflict**         | Prompt user <br> Choose overwrite or discard local changes             |

---

# Final Working code 

## Helper.cs

```csharp
public class SqliteReaderHelper
{
    private string _sqlitePath;

    public SqliteReaderHelper(string sqliteDbPath)
    {
        _sqlitePath = sqliteDbPath;
    }
    private SqliteConnection GetConnection()
    {
        var conn = new SqliteConnection($"Data Source={_sqlitePath}");
        conn.Open(); // open here to catch any exceptions early
        return conn;
    }
    public List<string> GetAllTableNames()
    {
        var tables = new List<string>();
        using (var conn = GetConnection())
        {
            conn.Open();
            var dt = conn.GetSchema("Tables");
            foreach (DataRow row in dt.Rows)
            {
                tables.Add(row["TABLE_NAME"].ToString());
            }
        }
        return tables;
    }

    public List<Dictionary<string, object>> ReadTable(string tableName)
    {
        var result = new List<Dictionary<string, object>>();
        using var connection = new SqliteConnection($"Data Source={_sqlitePath}");
        connection.Open();

        var cmd = connection.CreateCommand();
        cmd.CommandText = $"SELECT * FROM {tableName}";
        using var reader = cmd.ExecuteReader();

        while (reader.Read())
        {
            var row = new Dictionary<string, object>();
            for (int i = 0; i < reader.FieldCount; i++)
            {
                row[reader.GetName(i)] = reader.GetValue(i);
            }
            result.Add(row);
        }

        return result;
    }

    public Dictionary<string, Type> GetColumnTypes(string tableName)
    {
        using var conn = GetConnection();
        conn.Open();

        var types = new Dictionary<string, Type>();
        var cmd = conn.CreateCommand();
        cmd.CommandText = $"PRAGMA table_info([{tableName}]);";

        using var reader = cmd.ExecuteReader();
        while (reader.Read())
        {
            string columnName = reader.GetString(1);
            string declaredType = reader.GetString(2).ToUpper();

            types[columnName] = declaredType switch
            {
                var s when s.Contains("INT") => typeof(int),
                var s when s.Contains("CHAR") || s.Contains("TEXT") => typeof(string),
                var s when s.Contains("REAL") || s.Contains("FLOA") || s.Contains("DOUB") => typeof(double),
                var s when s.Contains("BLOB") => typeof(byte[]),
                _ => typeof(string)
            };
        }

        return types;
    }

    public static List<ColumnInfo> GetColumnTypesFromItems(List<Dictionary<string, object>> items)
    {
        var columns = new List<ColumnInfo>();
        if (items.Count == 0) return columns;

        foreach (var kvp in items[0])
        {
            string type = kvp.Value switch
            {
                int => "INTEGER",
                long => "BIGINT",
                float => "REAL",
                double => "REAL",
                bool => "BOOLEAN",
                DateTime => "TEXT",
                null => "TEXT", // Default if null
                _ => "TEXT"
            };

            columns.Add(new ColumnInfo
            {
                Name = kvp.Key,
                DataType = type
            });
        }

        return columns;
    }

    public Dictionary<string, object> GetRowById(string table, object id)
    {
        using (var conn = GetConnection())
        {
            conn.Open();
            using (var cmd = new SqliteCommand($"SELECT * FROM \"{table}\" WHERE Id = @Id;", conn))
            {
                cmd.Parameters.AddWithValue("@Id", id);
                using (var reader = cmd.ExecuteReader())
                {
                    if (reader.Read())
                    {
                        var row = new Dictionary<string, object>();
                        for (int i = 0; i < reader.FieldCount; i++)
                        {
                            row[reader.GetName(i)] = reader.GetValue(i);
                        }
                        return row;
                    }
                }
            }
        }
        return null;
    }

    public Dictionary<string, string> GetTableColumnTypes(string tableName)
    {
        var columnTypes = new Dictionary<string, string>();

        using var connection = new SqliteConnection($"Data Source={_sqlitePath}");
        connection.Open();

        using var cmd = connection.CreateCommand();
        cmd.CommandText = $"PRAGMA table_info([{tableName}]);";

        using var reader = cmd.ExecuteReader();
        while (reader.Read())
        {
            string columnName = reader.GetString(1); // name
            string columnType = reader.GetString(2); // type

            // If columnType is empty (very rare), default to TEXT
            if (string.IsNullOrWhiteSpace(columnType))
                columnType = "TEXT";

            columnTypes[columnName] = columnType.ToUpperInvariant();
        }

        return columnTypes;
    }

    public void CreateTableIfNotExists(string tableName, List<Dictionary<string, object>> rows)
    {
        if (rows.Count == 0) return;

        using var connection = new SqliteConnection($"Data Source={_sqlitePath}");
        connection.Open();

        // Infer actual column types from first row
        var inferredColumnTypes = InferColumnTypes(rows[0]);

        var columnsDef = string.Join(", ", inferredColumnTypes.Select(kvp => $"[{kvp.Key}] {kvp.Value}"));
        var createTableSql = $"CREATE TABLE IF NOT EXISTS [{tableName}] ({columnsDef})";

        using var cmd = connection.CreateCommand();
        cmd.CommandText = createTableSql;
        cmd.ExecuteNonQuery();
    }

    public void InsertRow(string table, List<ColumnInfo> columns, Dictionary<string, object> rowData, int isEdited)
    {
        using (var conn = GetConnection())
        {
            conn.Open();
            var columnNames = columns.Select(c => $"\"{c.Name}\"").ToList();
            var paramNames = columns.Select(c => $"@{c.Name}").ToList();

            if (!columnNames.Contains("\"IsEdited\""))
            {
                columnNames.Add("\"IsEdited\"");
                paramNames.Add("@IsEdited");
            }

            if (!columnNames.Contains("\"LastModified\""))
            {
                columnNames.Add("\"LastModified\"");
                paramNames.Add("@LastModified");
            }

            var sql = $"INSERT INTO \"{table}\" ({string.Join(", ", columnNames)}) VALUES ({string.Join(", ", paramNames)});";
            using (var cmd = new SqliteCommand(sql, conn))
            {
                foreach (var col in columns)
                {
                    cmd.Parameters.AddWithValue($"@{col.Name}", rowData.ContainsKey(col.Name) ? rowData[col.Name] : DBNull.Value);
                }
                cmd.Parameters.AddWithValue("@IsEdited", isEdited);
                cmd.Parameters.AddWithValue("@LastModified", DateTime.UtcNow.ToString("o"));
                cmd.ExecuteNonQuery();
            }
        }
    }

    public void UpdateRow(string table, List<ColumnInfo> columns, Dictionary<string, object> rowData)
    {
        using (var conn = GetConnection())
        {
            conn.Open();
            var setClauses = columns.Where(c => c.Name != "Id").Select(c => $"\"{c.Name}\" = @{c.Name}").ToList();
            setClauses.Add("\"IsEdited\" = @IsEdited");
            setClauses.Add("\"LastModified\" = @LastModified");

            var sql = $"UPDATE \"{table}\" SET {string.Join(", ", setClauses)} WHERE \"Id\" = @Id;";
            using (var cmd = new SqliteCommand(sql, conn))
            {
                foreach (var col in columns)
                {
                    if (col.Name != "Id")
                    {
                        cmd.Parameters.AddWithValue($"@{col.Name}", rowData.ContainsKey(col.Name) ? rowData[col.Name] : DBNull.Value);
                    }
                }
                cmd.Parameters.AddWithValue("@IsEdited", 0);
                cmd.Parameters.AddWithValue("@LastModified", DateTime.UtcNow.ToString("o"));
                cmd.Parameters.AddWithValue("@Id", rowData["Id"]);
                cmd.ExecuteNonQuery();
            }
        }
    }

    public List<Dictionary<string, object>> ReadEditedRows(string table)
    {
        var rows = new List<Dictionary<string, object>>();
        using (var conn = GetConnection())
        {
            conn.Open();
            using (var cmd = new SqliteCommand($"SELECT * FROM \"{table}\" WHERE IsEdited = 1;", conn))
            using (var reader = cmd.ExecuteReader())
            {
                while (reader.Read())
                {
                    var row = new Dictionary<string, object>();
                    for (int i = 0; i < reader.FieldCount; i++)
                    {
                        row[reader.GetName(i)] = reader.GetValue(i);
                    }
                    rows.Add(row);
                }
            }
        }
        return rows;
    }

    public void MarkRowAsClean(string table, object id)
    {
        using (var conn = GetConnection())
        {
            conn.Open();
            using (var cmd = new SqliteCommand($"UPDATE \"{table}\" SET IsEdited = 0 WHERE Id = @Id;", conn))
            {
                cmd.Parameters.AddWithValue("@Id", id);
                cmd.ExecuteNonQuery();
            }
        }
    }

    public void ResetIsEditedFlag(string tableName, List<int> rowIds)
    {
        using var conn = new SqliteConnection($"Data Source={_sqlitePath}");
        conn.Open();

        using var transaction = conn.BeginTransaction();
        using var cmd = conn.CreateCommand();
        cmd.Transaction = transaction;

        cmd.CommandText = $"UPDATE [{tableName}] SET IsEdited = 0 WHERE Id = @id";

        var param = cmd.CreateParameter();
        param.ParameterName = "@id";
        cmd.Parameters.Add(param);

        foreach (var id in rowIds)
        {
            param.Value = id;
            cmd.ExecuteNonQuery();
        }

        transaction.Commit();
    }



    public Dictionary<string, string> InferColumnTypes(Dictionary<string, object> row)
    {
        var columnTypes = new Dictionary<string, string>();

        foreach (var kvp in row)
        {
            if (kvp.Value == null)
            {
                columnTypes[kvp.Key] = "TEXT"; // Default fallback
            }
            else if (kvp.Value is long || kvp.Value is int || kvp.Value is short || kvp.Value is byte)
            {
                columnTypes[kvp.Key] = "INTEGER";
            }
            else if (kvp.Value is float || kvp.Value is double || kvp.Value is decimal)
            {
                columnTypes[kvp.Key] = "REAL";
            }
            else if (kvp.Value is bool)
            {
                columnTypes[kvp.Key] = "INTEGER"; // SQLite uses INTEGER for booleans
            }
            else if (kvp.Value is DateTime)
            {
                columnTypes[kvp.Key] = "TEXT"; // ISO8601 string
            }
            else if (kvp.Value is byte[])
            {
                columnTypes[kvp.Key] = "BLOB";
            }
            else if (kvp.Value is string s && s.Length <= 300)
            {
                columnTypes[kvp.Key] = "TEXT";
            }
            else if (kvp.Value is string s1 && IsBase64String(s1))
            {
                columnTypes[kvp.Key] = "BLOB";
            }
            else if (kvp.Value is string s2 && s2.Length > 300)
            {
                columnTypes[kvp.Key] = "BLOB";
            }
            else
            {
                columnTypes[kvp.Key] = "BLOB";
            }
        }

        return columnTypes;
    }

    private bool IsBase64String(string value)
    {
        if (string.IsNullOrWhiteSpace(value)) return false;

        Span<byte> buffer = new Span<byte>(new byte[value.Length]);
        return Convert.TryFromBase64String(value, buffer, out _);
    }

}

public class ColumnInfo
{
    public string Name { get; set; }
    public string DataType { get; set; }
}



public class PostgresUploader
{
    private readonly string _connectionString;

    public PostgresUploader(string connectionString)
    {
        _connectionString = connectionString;
    }

    public async Task<Dictionary<string, object>> GetRowByIdAsync(string table, object id)
    {
        using var conn = new NpgsqlConnection(_connectionString);
        await conn.OpenAsync();
        using var cmd = new NpgsqlCommand($"SELECT * FROM \"{AppDbConfig.SchemaAzure}\".\"{table}\" WHERE \"Id\" = @Id;", conn);
        cmd.Parameters.AddWithValue("@Id", id);
        using var reader = await cmd.ExecuteReaderAsync();
        if (await reader.ReadAsync())
        {
            var row = new Dictionary<string, object>();
            for (int i = 0; i < reader.FieldCount; i++)
            {
                row[reader.GetName(i)] = reader.GetValue(i);
            }
            return row;
        }
        return null;
    }

    public async Task InsertRowAsync(string table, List<ColumnInfo> columns, Dictionary<string, object> rowData)
    {
        using var conn = new NpgsqlConnection(_connectionString);
        await conn.OpenAsync();
        var columnNames = columns.Select(c => $"\"{c.Name}\"").ToList();
        var paramNames = columns.Select(c => $"@{c.Name}").ToList();

        if (!columnNames.Contains("\"IsEdited\""))
        {
            columnNames.Add("\"IsEdited\"");
            paramNames.Add("@IsEdited");
        }

        if (!columnNames.Contains("\"LastModified\""))
        {
            columnNames.Add("\"LastModified\"");
            paramNames.Add("@LastModified");
        }

        var sql = $"INSERT INTO \"{AppDbConfig.SchemaAzure}\".\"{table}\" ({string.Join(", ", columnNames)}) VALUES ({string.Join(", ", paramNames)});";
        using var cmd = new NpgsqlCommand(sql, conn);
        foreach (var col in columns)
        {
            cmd.Parameters.AddWithValue($"@{col.Name}", rowData.ContainsKey(col.Name) ? rowData[col.Name] : DBNull.Value);
        }
        cmd.Parameters.AddWithValue("@IsEdited", 0);
        cmd.Parameters.AddWithValue("@LastModified", DateTime.UtcNow);
        await cmd.ExecuteNonQueryAsync();
    }

    public async Task UpdateRowAsync(string table, List<ColumnInfo> columns, Dictionary<string, object> rowData)
    {
        using var conn = new NpgsqlConnection(_connectionString);
        await conn.OpenAsync();
        var setClauses = columns.Where(c => c.Name != "Id").Select(c => $"\"{c.Name}\" = @{c.Name}").ToList();
        setClauses.Add("\"IsEdited\" = @IsEdited");
        setClauses.Add("\"LastModified\" = @LastModified");

        var sql = $"UPDATE \"{AppDbConfig.SchemaAzure}\".\"{table}\" SET {string.Join(", ", setClauses)} WHERE \"Id\" = @Id;";
        using var cmd = new NpgsqlCommand(sql, conn);
        foreach (var col in columns)
        {
            if (col.Name != "Id")
            {
                cmd.Parameters.AddWithValue($"@{col.Name}", rowData.ContainsKey(col.Name) ? rowData[col.Name] : DBNull.Value);
            }
        }
        cmd.Parameters.AddWithValue("@IsEdited", 0);
        cmd.Parameters.AddWithValue("@LastModified", DateTime.UtcNow);
        cmd.Parameters.AddWithValue("@Id", rowData["Id"]);
        await cmd.ExecuteNonQueryAsync();
    }

    public async Task ResetIsEditedFlagAsync(string tableName, List<int> rowIds)
    {
        if (rowIds == null || rowIds.Count == 0)
            return;

        using var conn = new NpgsqlConnection(_connectionString);
        await conn.OpenAsync();
        using var transaction = await conn.BeginTransactionAsync();

        // Use parameterized ANY(@ids) for batch update
        var cmd = new NpgsqlCommand
        {
            Connection = conn,
            Transaction = transaction,
            CommandText = $"UPDATE \"{AppDbConfig.SchemaAzure}\".\"{tableName}\" SET \"IsEdited\" = 0 WHERE \"Id\" = ANY (@ids)"
        };

        cmd.Parameters.AddWithValue("@ids", rowIds);

        int affected = await cmd.ExecuteNonQueryAsync();
        await transaction.CommitAsync();

        Console.WriteLine($"[PostgreSQL] Updated {affected} rows in table: {tableName}");
    }




    public async Task UploadTableAsync(string tableName, Dictionary<string, Type> columns, List<Dictionary<string, object>> rows)
    {
        using var conn = new NpgsqlConnection(_connectionString);
        await conn.OpenAsync();

        // Create schema if it doesn't exist
        string createSchemaSql = $"CREATE SCHEMA IF NOT EXISTS \"{AppDbConfig.SchemaAzure}\";";
        using (var schemaCmd = new NpgsqlCommand(createSchemaSql, conn))
        {
            await schemaCmd.ExecuteNonQueryAsync();
        }

        // Always DROP TABLE FIRST to ensure schema is recreated cleanly
        string dropTableSql = $"DROP TABLE IF EXISTS \"{AppDbConfig.SchemaAzure}\".\"{tableName}\" CASCADE;";
        using (var dropCmd = new NpgsqlCommand(dropTableSql, conn))
        {
            await dropCmd.ExecuteNonQueryAsync();
        }

        // Create table with PRIMARY KEY on "id" if "id" exists
        var columnDefs = string.Join(", ", columns.Select(kv =>
            kv.Key == "Id"
                ? $"\"{kv.Key}\" {MapType(kv.Value)} PRIMARY KEY"
                : $"\"{kv.Key}\" {MapType(kv.Value)}"));

        var createSql = $"CREATE TABLE \"{AppDbConfig.SchemaAzure}\".\"{tableName}\" ({columnDefs});";

        //Console.WriteLine("CREATE SQL:\n" + createSql); // 🔍 Useful for debugging

        using (var cmd = new NpgsqlCommand(createSql, conn))
        {
            await cmd.ExecuteNonQueryAsync();
        }

        foreach (var row in rows)
        {
            var colNames = string.Join(", ", row.Keys.Select(k => $"\"{k}\""));
            var paramNames = string.Join(", ", row.Keys.Select(k => $"@{k}"));

            string conflictColumn = "Id";
            string updateSet = string.Join(", ", row.Keys
                .Where(k => k != conflictColumn)
                .Select(k => $"\"{k}\" = EXCLUDED.\"{k}\""));

            string insertSql;

            if (columns.ContainsKey(conflictColumn)) // Use schema-defined column
            {
                insertSql = $@"
                INSERT INTO ""{AppDbConfig.SchemaAzure}"".""{tableName}"" ({colNames})
                VALUES ({paramNames})
                ON CONFLICT (""{conflictColumn}"")
                DO UPDATE SET {updateSet};";
            }
            else
            {
                insertSql = $@"
                INSERT INTO ""{AppDbConfig.SchemaAzure}"".""{tableName}"" ({colNames})
                VALUES ({paramNames});";
            }


            using var cmd = new NpgsqlCommand(insertSql, conn);
            foreach (var kv in row)
            {
                cmd.Parameters.AddWithValue($"@{kv.Key}", kv.Value ?? DBNull.Value);
            }

            await cmd.ExecuteNonQueryAsync();
        }
    }

    private string MapType(Type type)
    {
        return type switch
        {
            _ when type == typeof(int) => "INTEGER",
            _ when type == typeof(long) => "BIGINT",
            _ when type == typeof(double) => "DOUBLE PRECISION",
            _ when type == typeof(float) => "REAL",
            _ when type == typeof(string) => "TEXT",
            _ when type == typeof(bool) => "BOOLEAN",
            _ when type == typeof(DateTime) => "TIMESTAMP",
            _ when type == typeof(byte[]) => "BYTEA",
            _ => "TEXT"
        };
    }
}


public class PostgresDownloader
{
    private readonly string _connectionString;

    public PostgresDownloader(string connectionString)
    {
        _connectionString = connectionString;
    }

    public async Task<List<string>> GetAllTableNamesAsync()
    {
        var tables = new List<string>();
        using var conn = new NpgsqlConnection(_connectionString);
        await conn.OpenAsync();
        var sql = $"SELECT table_name FROM information_schema.tables WHERE table_schema = '{AppDbConfig.SchemaAzure}';";
        using var cmd = new NpgsqlCommand(sql, conn);
        using var reader = await cmd.ExecuteReaderAsync();
        while (await reader.ReadAsync())
        {
            tables.Add(reader.GetString(0));
        }
        return tables;
    }

    public async Task<List<ColumnInfo>> GetColumnTypesAsync(string table)
    {
        var columns = new List<ColumnInfo>();
        using var conn = new NpgsqlConnection(_connectionString);
        await conn.OpenAsync();
        var sql = @"
        SELECT column_name, data_type
        FROM information_schema.columns
        WHERE table_schema = @schema AND table_name = @table;
    ";
        using var cmd = new NpgsqlCommand(sql, conn);
        cmd.Parameters.AddWithValue("@schema", AppDbConfig.SchemaAzure);
        cmd.Parameters.AddWithValue("@table", table);
        using var reader = await cmd.ExecuteReaderAsync();
        while (await reader.ReadAsync())
        {
            columns.Add(new ColumnInfo
            {
                Name = reader.GetString(0),
                DataType = reader.GetString(1)
            });
        }
        return columns;
    }

    public async Task<List<Dictionary<string, object>>> ReadAllRowsAsync(string table)
    {
        var rows = new List<Dictionary<string, object>>();
        using var conn = new NpgsqlConnection(_connectionString);
        await conn.OpenAsync();
        var sql = $"SELECT * FROM {AppDbConfig.SchemaAzure}.\"{table}\";";
        using var cmd = new NpgsqlCommand(sql, conn);
        using var reader = await cmd.ExecuteReaderAsync();
        while (await reader.ReadAsync())
        {
            var row = new Dictionary<string, object>();
            for (int i = 0; i < reader.FieldCount; i++)
            {
                row[reader.GetName(i)] = reader.GetValue(i);
            }
            rows.Add(row);
        }
        return rows;
    }
}
```

```csharp
public static string PostgresConnectionString =>
$"Host=localhost;Port=5432;Database={DbNameAzure};Username=fwcad;Password=fwcad";
```

### Usage

```csharp
private async Task OnApplyAsync()
{
    string sqlitePath = Path.Combine(AppDbConfig.DbDirectory, AppDbConfig.DbName);
    string postgresConnStr = AppDbConfig.PostgresConnectionString;

    var sqliteReader = new SqliteReaderHelper(sqlitePath);
    var pgUploader = new PostgresUploader(postgresConnStr);
    var pgDownloader = new PostgresDownloader(postgresConnStr);

    var tables = await pgDownloader.GetAllTableNamesAsync();

    foreach (var table in tables)
    {
        // Skip EF Core internal tables
        if (table == "__EFMigrationsHistory" || table == "__EFMigrationsLock")
            continue;

        var columns = await pgDownloader.GetColumnTypesAsync(table);

        // Read rows edited locally (IsEdited=1)
        var editedRows = sqliteReader.ReadEditedRows(table);

        if (editedRows.Count == 0) continue;

        var editedRowIds = editedRows
            .Select(r => Convert.ToInt32(r["Id"]))
            .ToList();

        // Read all rows from Postgres
        var pgRows = await pgDownloader.ReadAllRowsAsync(table);

        // Create a dictionary of Postgres rows by Id for quick lookup
        var pgRowsDict = new Dictionary<object, Dictionary<string, object>>();
        foreach (var pgRow in pgRows)
        {
            pgRowsDict[pgRow["Id"]] = pgRow;
        }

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
                    // Conflict detected: PG has newer data, skip updating and mark IsEdited = 0 locally (or handle differently)
                    // Here we just mark locally as clean without pushing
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

        // Reset IsEdited = 0 in SQLite for those rows
        sqliteReader.ResetIsEditedFlag(table, editedRowIds);

        // Reset IsEdited = 0 in PostgreSQL for those rows
        await pgUploader.ResetIsEditedFlagAsync(table, editedRowIds);

        // Now pull from Postgres any rows that don't exist locally or newer than local and update local DB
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
}
```




