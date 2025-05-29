# ✅ Asynchronous database reload

```csharp
private async Task OnApplyAsync()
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
        foreach (var table in localTables)
        {
            bool tableExists = await pgDownloader.DoesTableExistAsync(table);
            if (!tableExists)
            {
                var sqliteColumns = sqliteReader.GetTableColumns(table);

                var typedColumns = sqliteColumns.ToDictionary(
                    col => col.Name,
                    col => SqliteReaderHelper.MapSqliteTypeToDotNetType(col.DataType)
                );

                // Open PostgreSQL connection
                await using var connection = new NpgsqlConnection(pgUploader._connectionString);
                await connection.OpenAsync().ConfigureAwait(false);

                // Create table in PostgreSQL
                await pgUploader.CreateTableAsync(connection, table, typedColumns);

                // Read all SQLite data
                var allSqliteRows = sqliteReader.ReadAllRows(table);

                // Insert each row
                foreach (var row in allSqliteRows)
                {
                    await pgUploader.InsertRowAsync(table, sqliteColumns, row);
                }
            }
        }


        var allTables = await pgDownloader.GetAllTableNamesAsync();
        var tables = Postgres.FilterTables(allTables);

        foreach (var table in tables)
        {
            try
            {
                var columns = await Postgres.GetTableColumnsAsync(pgDownloader, table);
                var editedRows = Postgres.GetEditedRows(sqliteReader, table);

                var pgRows = await pgDownloader.ReadAllRowsAsync(table);

                Postgres.PullUpdatesFromPostgres(table, columns, pgRows, sqliteReader);

                // Only sync if there are local edits
                if (editedRows.Count == 0) continue;

                var pgRowsDict = Postgres.CreateRowDictionary(pgRows);

                await Postgres.SyncLocalEditsToPostgresAsync(
                    table, columns, editedRows, pgRowsDict, pgUploader, sqliteReader);

                var editedRowIds = Postgres.ExtractRowIds(editedRows);
                await Postgres.ResetEditedFlagsAsync(
                    table, editedRowIds, pgUploader, sqliteReader);

                Postgres.PullUpdatesFromPostgres(table, columns, pgRows, sqliteReader);
            }
            catch (Exception exTable)
            {
                Console.WriteLine($"Error while syncing table '{table}': {exTable.Message}");
                Console.WriteLine(exTable.StackTrace);
            }
        }
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Fatal error during OnApplyAsync: {ex.Message}");
        Console.WriteLine(ex.StackTrace);
    }
}
```

# ✅ Helpers

```csharp
public class SqliteReaderHelper
{
    private string _sqlitePath;

    public SqliteReaderHelper(string sqliteDbPath)
    {
        _sqlitePath = sqliteDbPath;
    }

    public List<ColumnInfo> GetTableColumns(string tableName)
    {
        var columns = new List<ColumnInfo>();
        using (var conn = GetConnection())
        {
            using var cmd = conn.CreateCommand();
            cmd.CommandText = $"PRAGMA table_info({tableName});";

            using var reader = cmd.ExecuteReader();
            while (reader.Read())
            {
                var col = new ColumnInfo
                {
                    Name = reader.GetString(reader.GetOrdinal("name")),
                    DataType = reader.GetString(reader.GetOrdinal("type"))
                };
                columns.Add(col);
            }
        }
        return columns;
    }


    public static Type MapSqliteTypeToDotNetType(string sqliteType)
    {
        return sqliteType.ToUpperInvariant() switch
        {
            "INTEGER" => typeof(int),
            "BIGINT" => typeof(long),
            "REAL" => typeof(float),
            "DOUBLE" => typeof(double),
            "DOUBLE PRECISION" => typeof(double),
            "TEXT" => typeof(string),
            "BOOLEAN" => typeof(bool),
            "NUMERIC" => typeof(decimal),
            "TIMESTAMP" => typeof(DateTime),
            "BLOB" => typeof(byte[]),
            "BYTEA" => typeof(byte[]),
            _ => typeof(string) // fallback
        };
    }

    private SqliteConnection GetConnection()
    {
        var conn = new SqliteConnection($"Data Source={_sqlitePath}");
        conn.Open();

        try
        {
            using (var command = conn.CreateCommand())
            {
                command.CommandText = "PRAGMA journal_mode=DELETE;";
                var result = command.ExecuteScalar()?.ToString();
                //Console.WriteLine($"[DEBUG] Journal Mode = {result}");
            }
        }
        catch (SqliteException ex)
        {
            Console.WriteLine($"[ERROR] Failed to set journal_mode: {ex.Message}");
            // Optional: fallback to WAL or log as needed
        }

        return conn;
    }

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

    public List<Dictionary<string, object>> ReadTable(string tableName)
    {
        if (!IsValidTableName(tableName))
            throw new ArgumentException($"Invalid or unsafe table name: {tableName}", nameof(tableName));

        try
        {
            using var connection = CreateSqliteConnection();
            connection.Open();

            using var command = BuildSelectAllCommand(connection, tableName);
            using var reader = command.ExecuteReader();

            return ReadRowsFromReader(reader);
        }
        catch (Exception ex)
        {
            throw new ApplicationException($"Failed to read data from table '{tableName}'.", ex);
        }
    }
    private SqliteConnection CreateSqliteConnection()
    {
        return new SqliteConnection($"Data Source={_sqlitePath}");
    }

    private SqliteCommand BuildSelectAllCommand(SqliteConnection connection, string tableName)
    {
        // Use quoted table name to prevent reserved word issues
        string query = $"SELECT * FROM \"{tableName}\";";
        return new SqliteCommand(query, connection);
    }

    private List<Dictionary<string, object>> ReadRowsFromReader(SqliteDataReader reader)
    {
        var result = new List<Dictionary<string, object>>();

        while (reader.Read())
        {
            var row = new Dictionary<string, object>(StringComparer.OrdinalIgnoreCase);
            for (int i = 0; i < reader.FieldCount; i++)
            {
                row[reader.GetName(i)] = reader.IsDBNull(i) ? null! : reader.GetValue(i);
            }
            result.Add(row);
        }

        return result;
    }

    private bool IsValidTableName(string tableName)
    {
        // Only allow letters, numbers, and underscores
        return Regex.IsMatch(tableName, @"^[a-zA-Z0-9_]+$");
    }

    public Dictionary<string, Type> GetColumnTypes(string tableName)
    {
        if (!IsValidTableName(tableName))
            throw new ArgumentException($"Invalid table name: {tableName}", nameof(tableName));

        try
        {
            using var connection = CreateSqliteConnection();
            return QueryColumnTypes(connection, tableName);
        }
        catch (Exception ex)
        {
            throw new ApplicationException($"Failed to get column types for table '{tableName}'.", ex);
        }
    }

    private Dictionary<string, Type> QueryColumnTypes(SqliteConnection connection, string tableName)
    {
        var columnTypes = new Dictionary<string, Type>();

        using var command = connection.CreateCommand();
        command.CommandText = $"PRAGMA table_info([{tableName}]);";

        using var reader = command.ExecuteReader();
        while (reader.Read())
        {
            string columnName = reader.GetString(1);
            string declaredType = reader.GetString(2).ToUpperInvariant();
            columnTypes[columnName] = MapSqliteType(declaredType);
        }

        return columnTypes;
    }

    private Type MapSqliteType(string declaredType)
    {
        return declaredType switch
        {
            var s when s.Contains("INT") => typeof(int),
            var s when s.Contains("CHAR") || s.Contains("TEXT") => typeof(string),
            var s when s.Contains("REAL") || s.Contains("FLOA") || s.Contains("DOUB") => typeof(double),
            var s when s.Contains("BLOB") => typeof(byte[]),
            _ => typeof(string)
        };
    }

    public static List<ColumnInfo> GetColumnTypesFromItems(List<Dictionary<string, object>> items)
    {
        if (items == null || items.Count == 0)
            return new List<ColumnInfo>();

        var firstRow = items[0];
        return firstRow.Select(kvp => CreateColumnInfo(kvp.Key, kvp.Value)).ToList();
    }

    private static ColumnInfo CreateColumnInfo(string columnName, object value)
    {
        return new ColumnInfo
        {
            Name = columnName,
            DataType = MapToSqliteType(value)
        };
    }

    private static string MapToSqliteType(object value)
    {
        return value switch
        {
            int => "INTEGER",
            long => "BIGINT",
            float => "REAL",
            double => "REAL",
            bool => "BOOLEAN",
            DateTime => "TEXT",
            null => "TEXT", // Default fallback
            _ => "TEXT"
        };
    }

    public Dictionary<string, object> GetRowById(string table, object id)
    {
        using var conn = GetConnection();
        using var cmd = CreateSelectByIdCommand(conn, table, id);
        using var reader = cmd.ExecuteReader();

        return reader.Read() ? ReadRow(reader) : null;
    }
    private SqliteCommand CreateSelectByIdCommand(SqliteConnection conn, string table, object id)
    {
        var cmd = conn.CreateCommand();
        cmd.CommandText = $"SELECT * FROM \"{table}\" WHERE Id = @Id;";
        cmd.Parameters.AddWithValue("@Id", id);
        return cmd;
    }

    public List<Dictionary<string, object>> ReadAllRows(string tableName)
    {
        var rows = new List<Dictionary<string, object>>();
        using var conn = new SqliteConnection($"Data Source={_sqlitePath}");
        conn.Open();

        using var cmd = conn.CreateCommand();
        cmd.CommandText = $"SELECT * FROM {tableName};";

        using var reader = cmd.ExecuteReader();
        while (reader.Read())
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

    private Dictionary<string, object> ReadRow(SqliteDataReader reader)
    {
        var row = new Dictionary<string, object>();
        for (int i = 0; i < reader.FieldCount; i++)
        {
            row[reader.GetName(i)] = reader.GetValue(i);
        }
        return row;
    }

    public Dictionary<string, string> GetTableColumnTypes(string tableName)
    {
        using var connection = CreateSqliteConnection();
        connection.Open();

        using var command = CreatePragmaCommand(connection, tableName);
        using var reader = command.ExecuteReader();

        return ExtractColumnTypes(reader);
    }

    private SqliteCommand CreatePragmaCommand(SqliteConnection connection, string tableName)
    {
        var command = connection.CreateCommand();
        command.CommandText = $"PRAGMA table_info([{tableName}]);";
        return command;
    }

    private Dictionary<string, string> ExtractColumnTypes(SqliteDataReader reader)
    {
        var columnTypes = new Dictionary<string, string>();

        while (reader.Read())
        {
            string columnName = reader.GetString(1); // "name"
            string columnType = reader.GetString(2); // "type"

            if (string.IsNullOrWhiteSpace(columnType))
                columnType = "TEXT";

            columnTypes[columnName] = columnType.ToUpperInvariant();
        }

        return columnTypes;
    }



    public void CreateTableIfNotExists(string tableName, List<Dictionary<string, object>> rows)
    {
        if (rows == null || rows.Count == 0)
            return;

        using var connection = CreateSqliteConnection();
        connection.Open();

        var columnTypes = InferColumnTypes(rows[0]);
        var createTableSql = BuildCreateTableSql(tableName, columnTypes);

        ExecuteCreateTable(connection, createTableSql);
    }

    private string BuildCreateTableSql(string tableName, Dictionary<string, string> columnTypes)
    {
        var columnsDef = string.Join(", ", columnTypes.Select(kvp => $"[{kvp.Key}] {kvp.Value}"));
        return $"CREATE TABLE IF NOT EXISTS [{tableName}] ({columnsDef})";
    }

    private void ExecuteCreateTable(SqliteConnection connection, string sql)
    {
        using var command = connection.CreateCommand();
        command.CommandText = sql;
        command.ExecuteNonQuery();
    }

    public void InsertRow(string table, List<ColumnInfo> columns, Dictionary<string, object> rowData, int isEdited)
    {
        using var conn = GetConnection();
        var sql = BuildInsertSql(table, columns);
        using var cmd = CreateInsertCommand(conn, sql, columns, rowData);

        LogParameters(cmd); // Optional: remove in production
        cmd.ExecuteNonQuery();
    }
    private string BuildInsertSql(string table, List<ColumnInfo> columns)
    {
        var columnNames = columns.Select(c => $"\"{c.Name}\"");
        var paramNames = columns.Select(c => $"@{c.Name}");
        return $"INSERT INTO \"{table}\" ({string.Join(", ", columnNames)}) VALUES ({string.Join(", ", paramNames)});";
    }

    private SqliteCommand CreateInsertCommand(SqliteConnection conn, string sql, List<ColumnInfo> columns, Dictionary<string, object> rowData)
    {
        var cmd = new SqliteCommand(sql, conn);
        foreach (var col in columns)
        {
            var value = rowData.ContainsKey(col.Name) ? rowData[col.Name] : DBNull.Value;
            cmd.Parameters.AddWithValue($"@{col.Name}", value ?? DBNull.Value);
        }
        return cmd;
    }

    private void LogParameters(SqliteCommand cmd)
    {
        foreach (SqliteParameter param in cmd.Parameters)
        {
            Console.WriteLine($"{param.ParameterName} = {param.Value}");
        }
    }



    public void UpdateRow(string table, List<ColumnInfo> columns, Dictionary<string, object> rowData)
    {
        try
        {
            using var conn = GetConnection();
            var sql = BuildUpdateSql(table, columns);
            using var cmd = CreateUpdateCommand(conn, sql, columns, rowData);
            cmd.ExecuteNonQuery();
        }
        catch (Exception ex)
        {
            Console.WriteLine($"[SQLite UpdateRow Error] Table: {table}, Message: {ex.Message}");
            throw;
        }
    }
    private string BuildUpdateSql(string table, List<ColumnInfo> columns)
    {
        var setClauses = columns
            .Where(c => !string.Equals(c.Name, "Id", StringComparison.OrdinalIgnoreCase))
            .Select(c => $"\"{c.Name}\" = @{c.Name}");

        return $"UPDATE \"{table}\" SET {string.Join(", ", setClauses)} WHERE \"Id\" = @Id;";
    }

    private SqliteCommand CreateUpdateCommand(SqliteConnection conn, string sql, List<ColumnInfo> columns, Dictionary<string, object> rowData)
    {
        var cmd = new SqliteCommand(sql, conn);

        foreach (var col in columns)
        {
            if (!string.Equals(col.Name, "Id", StringComparison.OrdinalIgnoreCase))
            {
                var value = rowData.ContainsKey(col.Name) ? rowData[col.Name] ?? DBNull.Value : DBNull.Value;
                cmd.Parameters.AddWithValue($"@{col.Name}", value);
            }
        }

        // Add Id parameter last
        if (!rowData.ContainsKey("Id"))
            throw new ArgumentException("Missing Id in rowData for UpdateRow");

        cmd.Parameters.AddWithValue("@Id", rowData["Id"]);
        return cmd;
    }

    public List<Dictionary<string, object>> ReadEditedRows(string table)
    {
        string sql = $"SELECT * FROM \"{table}\" WHERE IsEdited = 1;";
        return ExecuteQuery(sql);
    }
    private List<Dictionary<string, object>> ExecuteQuery(string sql)
    {
        var rows = new List<Dictionary<string, object>>();

        using var conn = GetConnection();
        using var cmd = new SqliteCommand(sql, conn);
        using var reader = cmd.ExecuteReader();

        while (reader.Read())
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
    public void MarkRowAsClean(string table, object id)
    {
        string sql = $"UPDATE \"{table}\" SET IsEdited = 0 WHERE Id = @Id;";
        var parameters = new Dictionary<string, object> { ["@Id"] = id };

        ExecuteNonQuery(sql, parameters);
    }
    private void ExecuteNonQuery(string sql, Dictionary<string, object> parameters)
    {
        using var conn = GetConnection();
        using var cmd = new SqliteCommand(sql, conn);

        foreach (var param in parameters)
        {
            cmd.Parameters.AddWithValue(param.Key, param.Value ?? DBNull.Value);
        }

        cmd.ExecuteNonQuery();
    }

    /// <summary>
    /// Resets the IsEdited flag to 0 for the specified rows in the given table.
    /// </summary>
    /// <param name="tableName">The name of the table to update.</param>
    /// <param name="rowIds">A collection of row IDs whose IsEdited flag will be reset.</param>
    /// <exception cref="ArgumentNullException">Thrown when tableName or rowIds is null.</exception>
    /// <exception cref="InvalidOperationException">Thrown when database operation fails.</exception>
    public void ResetIsEditedFlag(string tableName, IEnumerable<int> rowIds)
    {
        if (string.IsNullOrWhiteSpace(tableName))
            throw new ArgumentNullException(nameof(tableName), "Table name cannot be null or empty.");

        if (rowIds == null)
            throw new ArgumentNullException(nameof(rowIds), "Row IDs collection cannot be null.");

        try
        {
            using var conn = new SqliteConnection($"Data Source={_sqlitePath}");
            conn.Open();

            using var transaction = conn.BeginTransaction();
            using var cmd = conn.CreateCommand();
            cmd.Transaction = transaction;

            // Use bracket escaping to avoid SQL injection on table name (note: best to validate this beforehand too)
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
        catch (SqliteException ex)
        {
            // Log the detailed exception here - replace with your logging framework if you have one
            Console.Error.WriteLine($"[SQLite Error] Failed to reset IsEdited flag for table '{tableName}': {ex.Message}");
            throw new InvalidOperationException($"Database update failed for table '{tableName}'. See inner exception for details.", ex);
        }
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
    public readonly string _connectionString;

    public PostgresUploader(string connectionString)
    {
        _connectionString = connectionString;
    }

    private NpgsqlConnection CreateConnection()
    {
        return new NpgsqlConnection(_connectionString);
    }

    public async Task<Dictionary<string, object>?> GetRowByIdAsync(string table, object id)
    {
        if (string.IsNullOrWhiteSpace(table))
            throw new ArgumentException("Table name must be provided.", nameof(table));
        if (id == null)
            throw new ArgumentNullException(nameof(id));

        try
        {
            await using var connection = CreateConnection();
            await connection.OpenAsync().ConfigureAwait(false);

            await using var command = BuildGetRowByIdCommand(connection, table, id);
            var result = await ExecuteGetRowByIdQueryAsync(command).ConfigureAwait(false);

            return result;
        }
        catch (Exception ex)
        {
            var message = $"Failed to get row by Id from table '{table}'.";
            throw new ApplicationException(message, ex);
        }
    }


    private NpgsqlCommand BuildGetRowByIdCommand(NpgsqlConnection connection, string table, object id)
    {
        if (string.IsNullOrWhiteSpace(table))
            throw new ArgumentException("Table name must be provided.", nameof(table));
        if (connection is null)
            throw new ArgumentNullException(nameof(connection));

        const string queryTemplate = "SELECT * FROM {0}.\"{1}\" WHERE \"Id\" = @Id;";
        var query = string.Format(queryTemplate, AppDbConfig.SchemaAzure, table);

        var command = new NpgsqlCommand(query, connection);
        command.Parameters.AddWithValue("@Id", id ?? throw new ArgumentNullException(nameof(id)));

        return command;
    }


    private async Task<Dictionary<string, object>?> ExecuteGetRowByIdQueryAsync(NpgsqlCommand command)
    {
        await using var reader = await command.ExecuteReaderAsync();
        if (!await reader.ReadAsync())
            return null;

        var row = Enumerable.Range(0, reader.FieldCount)
                            .ToDictionary(
                                i => reader.GetName(i),
                                i => reader.IsDBNull(i) ? null : reader.GetValue(i)
                            );

        return row;
    }

    public async Task InsertRowAsync(string table, List<ColumnInfo> columns, Dictionary<string, object> rowData)
    {
        ValidateTableName(table);
        ValidateColumns(columns);
        ValidateRowData(rowData);

        try
        {
            await using var connection = new NpgsqlConnection(_connectionString);
            await connection.OpenAsync().ConfigureAwait(false);

            using var command = BuildInsertCommand(connection, table, columns, rowData);

            await command.ExecuteNonQueryAsync().ConfigureAwait(false);
        }
        catch (Exception ex)
        {
            var message = $"Failed to insert row into table '{table}'.";
            throw new ApplicationException(message, ex);
        }
    }

    private static void ValidateTableName(string table)
    {
        if (string.IsNullOrWhiteSpace(table))
            throw new ArgumentException("Table name must be provided.", nameof(table));
    }

    private static void ValidateColumns(List<ColumnInfo> columns)
    {
        if (columns == null || columns.Count == 0)
            throw new ArgumentException("Columns must be provided.", nameof(columns));
    }

    private static void ValidateRowData(Dictionary<string, object> rowData)
    {
        if (rowData == null)
            throw new ArgumentNullException(nameof(rowData));
    }

    private NpgsqlCommand BuildInsertCommand(NpgsqlConnection connection, string table, List<ColumnInfo> columns, Dictionary<string, object> rowData)
    {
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

        var command = new NpgsqlCommand(sql, connection);

        foreach (var col in columns)
        {
            var value = rowData.ContainsKey(col.Name) ? rowData[col.Name] ?? DBNull.Value : DBNull.Value;
            command.Parameters.AddWithValue($"@{col.Name}", value);
        }

        command.Parameters.AddWithValue("@IsEdited", 0);
        command.Parameters.AddWithValue("@LastModified", DateTime.UtcNow);

        return command;
    }


    public async Task UpdateRowAsync(string table, List<ColumnInfo> columns, Dictionary<string, object> rowData)
    {
        ValidateTableName(table);
        ValidateColumns(columns);
        ValidateRowData(rowData);

        try
        {
            await using var connection = new NpgsqlConnection(_connectionString);
            await connection.OpenAsync().ConfigureAwait(false);

            using var command = BuildUpdateCommand(connection, table, columns, rowData);

            await command.ExecuteNonQueryAsync().ConfigureAwait(false);
        }
        catch (Exception ex)
        {
            var message = $"Failed to update row in table '{table}' with Id '{rowData.GetValueOrDefault("Id")}'.";
            throw new ApplicationException(message, ex);
        }
    }

    private NpgsqlCommand BuildUpdateCommand(NpgsqlConnection connection, string table, List<ColumnInfo> columns, Dictionary<string, object> rowData)
    {
        var setClauses = columns
            .Where(c => c.Name != "Id")
            .Select(c => $"\"{c.Name}\" = @{c.Name}")
            .ToList();

        var sql = $"UPDATE \"{AppDbConfig.SchemaAzure}\".\"{table}\" SET {string.Join(", ", setClauses)} WHERE \"Id\" = @Id;";

        var command = new NpgsqlCommand(sql, connection);

        foreach (var col in columns)
        {
            if (col.Name == "Id") continue;

            object value;
            if (col.Name == "IsEdited")
            {
                value = 0;
            }
            else if (col.Name == "LastModified")
            {
                value = DateTime.UtcNow;
            }
            else
            {
                value = rowData.ContainsKey(col.Name) ? rowData[col.Name] ?? DBNull.Value : DBNull.Value;
            }

            command.Parameters.AddWithValue($"@{col.Name}", value);
        }

        // Add the Id parameter at the end to ensure it’s included
        if (!rowData.TryGetValue("Id", out var idValue))
            throw new ArgumentException("rowData must contain 'Id' key.", nameof(rowData));

        command.Parameters.AddWithValue("@Id", idValue);

        return command;
    }


    public async Task ResetIsEditedFlagAsync(string tableName, List<int> rowIds)
    {
        ValidateTableName(tableName);

        if (rowIds == null || rowIds.Count == 0)
            return;

        try
        {
            await using var connection = new NpgsqlConnection(_connectionString);
            await connection.OpenAsync().ConfigureAwait(false);

            await using var transaction = await connection.BeginTransactionAsync().ConfigureAwait(false);

            using var command = BuildResetIsEditedCommand(connection, transaction, tableName, rowIds);

            int affectedRows = await command.ExecuteNonQueryAsync().ConfigureAwait(false);

            await transaction.CommitAsync().ConfigureAwait(false);

            LogInfo($"[PostgreSQL] Reset IsEdited flag for {affectedRows} rows in table '{tableName}'.");
        }
        catch (Exception ex)
        {
            throw new ApplicationException($"Failed to reset IsEdited flag in table '{tableName}'.", ex);
        }
    }

    private static NpgsqlCommand BuildResetIsEditedCommand(NpgsqlConnection connection, NpgsqlTransaction transaction, string tableName, List<int> rowIds)
    {
        var sql = $"UPDATE \"{AppDbConfig.SchemaAzure}\".\"{tableName}\" SET \"IsEdited\" = 0 WHERE \"Id\" = ANY (@ids);";

        var command = new NpgsqlCommand(sql, connection, transaction);
        command.Parameters.AddWithValue("@ids", rowIds);

        return command;
    }

    private static void LogInfo(string message)
    {
        // Replace with your logging framework or mechanism
        Console.WriteLine(message);
    }


    public async Task UploadTableAsync(string tableName, Dictionary<string, Type> columns, List<Dictionary<string, object>> rows)
    {
        ValidateTableName(tableName);
        ValidateColumns(columns);

        if (rows == null) throw new ArgumentNullException(nameof(rows));

        try
        {
            await using var connection = new NpgsqlConnection(_connectionString);
            await connection.OpenAsync().ConfigureAwait(false);

            await EnsureSchemaExistsAsync(connection).ConfigureAwait(false);

            await DropTableIfExistsAsync(connection, tableName).ConfigureAwait(false);

            await CreateTableAsync(connection, tableName, columns).ConfigureAwait(false);

            foreach (var row in rows)
            {
                await UpsertRowAsync(connection, tableName, columns, row).ConfigureAwait(false);
            }
        }
        catch (Exception ex)
        {
            throw new ApplicationException($"Failed to upload data to table '{tableName}'.", ex);
        }
    }

    private static void ValidateColumns(Dictionary<string, Type> columns)
    {
        if (columns == null || columns.Count == 0)
            throw new ArgumentException("Columns must be provided.", nameof(columns));
    }

    private async Task EnsureSchemaExistsAsync(NpgsqlConnection connection)
    {
        var sql = $"CREATE SCHEMA IF NOT EXISTS \"{AppDbConfig.SchemaAzure}\";";
        await using var cmd = new NpgsqlCommand(sql, connection);
        await cmd.ExecuteNonQueryAsync().ConfigureAwait(false);
    }

    private async Task DropTableIfExistsAsync(NpgsqlConnection connection, string tableName)
    {
        var sql = $"DROP TABLE IF EXISTS \"{AppDbConfig.SchemaAzure}\".\"{tableName}\" CASCADE;";
        await using var cmd = new NpgsqlCommand(sql, connection);
        await cmd.ExecuteNonQueryAsync().ConfigureAwait(false);
    }

    public async Task CreateTableAsync(NpgsqlConnection connection, string tableName, Dictionary<string, Type> columns)
    {
        var columnDefs = columns.Select(kv =>
            kv.Key.Equals("Id", StringComparison.OrdinalIgnoreCase)
                ? $"\"{kv.Key}\" {MapType(kv.Value)} PRIMARY KEY"
                : $"\"{kv.Key}\" {MapType(kv.Value)}");

        var sql = $"CREATE TABLE \"{AppDbConfig.SchemaAzure}\".\"{tableName}\" ({string.Join(", ", columnDefs)});";

        await using var cmd = new NpgsqlCommand(sql, connection);
        await cmd.ExecuteNonQueryAsync().ConfigureAwait(false);
    }

    private async Task UpsertRowAsync(NpgsqlConnection connection, string tableName, Dictionary<string, Type> columns, Dictionary<string, object> row)
    {
        var colNames = string.Join(", ", row.Keys.Select(k => $"\"{k}\""));
        var paramNames = string.Join(", ", row.Keys.Select(k => $"@{k}"));

        const string conflictColumn = "Id";
        var hasConflictColumn = columns.ContainsKey(conflictColumn);

        string sql;

        if (hasConflictColumn)
        {
            var updateSet = string.Join(", ", row.Keys.Where(k => !k.Equals(conflictColumn, StringComparison.OrdinalIgnoreCase))
                .Select(k => $"\"{k}\" = EXCLUDED.\"{k}\""));

            sql = $@"
        INSERT INTO ""{AppDbConfig.SchemaAzure}"".""{tableName}"" ({colNames})
        VALUES ({paramNames})
        ON CONFLICT (""{conflictColumn}"")
        DO UPDATE SET {updateSet};";
        }
        else
        {
            sql = $@"
        INSERT INTO ""{AppDbConfig.SchemaAzure}"".""{tableName}"" ({colNames})
        VALUES ({paramNames});";
        }

        await using var cmd = new NpgsqlCommand(sql, connection);

        foreach (var kv in row)
        {
            cmd.Parameters.AddWithValue($"@{kv.Key}", kv.Value ?? DBNull.Value);
        }

        await cmd.ExecuteNonQueryAsync().ConfigureAwait(false);
    }

    private static string MapType(Type type)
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

public static class Postgres
{
    #region Helpers

    public static string GetSqlitePath()
        => Path.Combine(AppDbConfig.DbDirectory, AppDbConfig.DbName);

    public static string GetPostgresConnectionString()
        => AppDbConfig.PostgresConnectionString;

    public static IEnumerable<string> FilterTables(IEnumerable<string> allTables)
        => allTables.Where(t => t != "__EFMigrationsHistory" && t != "__EFMigrationsLock");

    // Here we expect List<ColumnInfo>, so keep it consistent with your existing method signature.
    public static async Task<List<ColumnInfo>> GetTableColumnsAsync(PostgresDownloader pgDownloader, string table)
        => await pgDownloader.GetColumnTypesAsync(table);

    public static List<Dictionary<string, object>> GetEditedRows(SqliteReaderHelper sqliteReader, string table)
        => sqliteReader.ReadEditedRows(table);

    public static Dictionary<object, Dictionary<string, object>> CreateRowDictionary(IEnumerable<Dictionary<string, object>> rows)
    {
        var dict = new Dictionary<object, Dictionary<string, object>>();
        foreach (var row in rows)
        {
            //dict[row["Id"]] = row;
            var key = Convert.ToString(row["Id"]);
            dict[key] = row;
        }
        return dict;
    }

    public static List<int> ExtractRowIds(List<Dictionary<string, object>> rows)
        => rows.Select(r => Convert.ToInt32(r["Id"])).ToList();

    #endregion

    #region Synchronization Logic

    public static async Task SyncLocalEditsToPostgresAsync(
        string table,
        List<ColumnInfo> columns,
        List<Dictionary<string, object>> editedRows,
        Dictionary<object, Dictionary<string, object>> pgRowsDict,
        PostgresUploader pgUploader,
        SqliteReaderHelper sqliteReader)
    {
        foreach (var localRow in editedRows)
        {
            //var id = localRow["Id"];
            var id = Convert.ToString(localRow["Id"]);
            if (pgRowsDict.TryGetValue(id, out var pgRow))
            {
                if (IsPostgresNewer(pgRow, localRow))
                {
                    // Conflict: PG has newer, mark local as clean without pushing
                    sqliteReader.MarkRowAsClean(table, id);
                }
                else
                {
                    await pgUploader.UpdateRowAsync(table, columns, localRow);
                    sqliteReader.MarkRowAsClean(table, id);
                }
            }
            else
            {
                await pgUploader.InsertRowAsync(table, columns, localRow);
                sqliteReader.MarkRowAsClean(table, id);
            }
        }
    }

    public static bool IsPostgresNewer(Dictionary<string, object> pgRow, Dictionary<string, object> localRow)
    {
        var localTimestamp = DateTime.Parse(localRow["LastModified"].ToString());
        var pgTimestamp = DateTime.Parse(pgRow["LastModified"].ToString());
        return pgTimestamp > localTimestamp;
    }

    #endregion

    #region Reset Edited Flags

    public static async Task ResetEditedFlagsAsync(
        string table,
        List<int> editedRowIds,
        PostgresUploader pgUploader,
        SqliteReaderHelper sqliteReader)
    {
        sqliteReader.ResetIsEditedFlag(table, editedRowIds);
        await pgUploader.ResetIsEditedFlagAsync(table, editedRowIds);
    }

    #endregion

    #region Pull Updates from Postgres

    public static void PullUpdatesFromPostgres(
        string table,
        List<ColumnInfo> columns,
        IEnumerable<Dictionary<string, object>> pgRows,
        SqliteReaderHelper sqliteReader)
    {
        foreach (var pgRow in pgRows)
        {
            var id = pgRow["Id"];
            var localRow = sqliteReader.GetRowById(table, id);

            if (localRow == null)
            {
                sqliteReader.InsertRow(table, columns, pgRow, isEdited: 0);
            }
            else if (IsPostgresNewer(pgRow, localRow))
            {
                sqliteReader.UpdateRow(table, columns, pgRow);
            }
        }
    }

    #endregion
}

public class PostgresDownloader
{
    private readonly string _connectionString;

    public PostgresDownloader(string connectionString)
    {
        _connectionString = connectionString;
    }

    private NpgsqlConnection CreateConnection()
    {
        return new NpgsqlConnection(_connectionString);
    }
    public async Task<bool> DoesTableExistAsync(string tableName)
    {
        const string query = @"
        SELECT EXISTS (
            SELECT FROM information_schema.tables
            WHERE table_schema = @schema AND table_name = @table
        );";

        using var connection = CreateConnection();
        await connection.OpenAsync();

        using var cmd = new NpgsqlCommand(query, connection);
        cmd.Parameters.AddWithValue("table", tableName);
        cmd.Parameters.AddWithValue("schema", AppDbConfig.SchemaAzure);
        var exists = (bool)await cmd.ExecuteScalarAsync();
        return exists;
    }

    public async Task<List<string>> GetAllTableNamesAsync()
    {
        try
        {
            using var connection = CreateConnection();
            await connection.OpenAsync();

            var command = BuildGetTablesCommand(connection);
            return await ExecuteTableNamesQueryAsync(command);
        }
        catch (Exception ex)
        {
            // TODO: Add logging here (e.g., logger.LogError(ex, "Failed to fetch table names"))
            throw new ApplicationException("An error occurred while retrieving table names.", ex);
        }
    }

    /// <summary>
    /// Creates a prepared <see cref="NpgsqlCommand"/> to retrieve all table names
    /// from the specified schema in the connected PostgreSQL database.
    /// </summary>
    /// <param name="connection">An open <see cref="NpgsqlConnection"/> to the database.</param>
    /// <returns>A configured <see cref="NpgsqlCommand"/> ready to execute.</returns>
    /// <exception cref="ArgumentNullException">Thrown if <paramref name="connection"/> is null.</exception>
    private NpgsqlCommand BuildGetTablesCommand(NpgsqlConnection connection)
    {
        if (connection is null)
            throw new ArgumentNullException(nameof(connection), "Database connection cannot be null.");

        const string query = @"
            SELECT table_name
            FROM information_schema.tables
            WHERE table_schema = @schema;
        ";

        var command = new NpgsqlCommand(query, connection);
        command.Parameters.AddWithValue("@schema", AppDbConfig.SchemaAzure);

        return command;
    }


    private async Task<List<string>> ExecuteTableNamesQueryAsync(NpgsqlCommand command)
    {
        var tables = new List<string>();

        using var reader = await command.ExecuteReaderAsync();
        while (await reader.ReadAsync())
        {
            if (!reader.IsDBNull(0))
            {
                tables.Add(reader.GetString(0));
            }
        }

        return tables;
    }


    public async Task<List<ColumnInfo>> GetColumnTypesAsync(string table)
    {
        try
        {
            using var connection = CreateConnection();
            await connection.OpenAsync();

            using var command = BuildGetColumnTypesCommand(connection, table);
            return await ExecuteColumnTypesQueryAsync(command);
        }
        catch (Exception ex)
        {
            throw new ApplicationException($"Failed to retrieve column types for table '{table}'.", ex);
        }
    }

    /// <summary>
    /// Builds a prepared <see cref="NpgsqlCommand"/> to retrieve column names and data types
    /// for the specified table within the configured schema.
    /// </summary>
    /// <param name="connection">An open <see cref="NpgsqlConnection"/> to the database.</param>
    /// <param name="table">The name of the table whose columns to retrieve.</param>
    /// <returns>A configured <see cref="NpgsqlCommand"/> ready for execution.</returns>
    /// <exception cref="ArgumentNullException">
    /// Thrown if <paramref name="connection"/> or <paramref name="table"/> is null or empty.
    /// </exception>
    private NpgsqlCommand BuildGetColumnTypesCommand(NpgsqlConnection connection, string table)
    {
        if (connection is null)
            throw new ArgumentNullException(nameof(connection), "Database connection cannot be null.");

        if (string.IsNullOrWhiteSpace(table))
            throw new ArgumentNullException(nameof(table), "Table name cannot be null or empty.");

        const string query = @"
            SELECT column_name, data_type
            FROM information_schema.columns
            WHERE table_schema = @schema AND table_name = @table;
        ";

        var command = new NpgsqlCommand(query, connection);
        command.Parameters.AddWithValue("@schema", AppDbConfig.SchemaAzure);
        command.Parameters.AddWithValue("@table", table);

        return command;
    }


    private async Task<List<ColumnInfo>> ExecuteColumnTypesQueryAsync(NpgsqlCommand command)
    {
        var columns = new List<ColumnInfo>();

        using var reader = await command.ExecuteReaderAsync();
        while (await reader.ReadAsync())
        {
            if (!reader.IsDBNull(0) && !reader.IsDBNull(1))
            {
                columns.Add(new ColumnInfo
                {
                    Name = reader.GetString(0),
                    DataType = reader.GetString(1)
                });
            }
        }

        return columns;
    }


    public async Task<List<Dictionary<string, object>>> ReadAllRowsAsync(string table)
    {
        try
        {
            using var connection = CreateConnection();
            await connection.OpenAsync();

            using var command = BuildReadAllRowsCommand(connection, table);
            return await ExecuteReadAllRowsQueryAsync(command);
        }
        catch (Exception ex)
        {
            // TODO: Replace with actual logging if needed
            throw new ApplicationException($"Failed to read all rows from table '{table}'.", ex);
        }
    }

    private NpgsqlCommand BuildReadAllRowsCommand(NpgsqlConnection connection, string table)
    {
        var query = $"SELECT * FROM {AppDbConfig.SchemaAzure}.\"{table}\";";
        return new NpgsqlCommand(query, connection);
    }

    private async Task<List<Dictionary<string, object>>> ExecuteReadAllRowsQueryAsync(NpgsqlCommand command)
    {
        var rows = new List<Dictionary<string, object>>();

        using var reader = await command.ExecuteReaderAsync();
        while (await reader.ReadAsync())
        {
            var row = new Dictionary<string, object>();
            for (int i = 0; i < reader.FieldCount; i++)
            {
                var columnName = reader.GetName(i);
                var value = await SafeGetValueAsync(reader, i);
                row[columnName] = value;
            }
            rows.Add(row);
        }

        return rows;
    }

    private async Task<object> SafeGetValueAsync(DbDataReader reader, int index)
    {
        return await Task.FromResult(reader.IsDBNull(index) ? null : reader.GetValue(index));
    }

}



```