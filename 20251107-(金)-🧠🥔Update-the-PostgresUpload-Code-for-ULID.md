# PostgresUploader.cs

*The following part is important to prevent the binary not matching issue in between SQLite and Postgresql Table*

```charp
private static NpgsqlDbType MapClrTypeToNpgsqlDbType(Type type)
{
    if (type == typeof(int) || type == typeof(long))
        return NpgsqlDbType.Bigint;
    if (type == typeof(double))
        return NpgsqlDbType.Double;
    if (type == typeof(float))
        return NpgsqlDbType.Real;
    if (type == typeof(string))
        return NpgsqlDbType.Text;
    if (type == typeof(bool))
        return NpgsqlDbType.Boolean;
    if (type == typeof(DateTime))
        return NpgsqlDbType.Timestamp;
    if (type == typeof(byte[]))
        return NpgsqlDbType.Bytea;

    if (type == typeof(string)) return NpgsqlDbType.Text;
    if (type == typeof(int)) return NpgsqlDbType.Integer;
    if (type == typeof(long)) return NpgsqlDbType.Bigint;
    if (type == typeof(float)) return NpgsqlDbType.Real;
    if (type == typeof(double)) return NpgsqlDbType.Double;
    if (type == typeof(decimal)) return NpgsqlDbType.Numeric;
    if (type == typeof(bool)) return NpgsqlDbType.Boolean;
    if (type == typeof(DateTime)) return NpgsqlDbType.Timestamp;
    if (type == typeof(Guid)) return NpgsqlDbType.Uuid;

    // default fallback
    return NpgsqlDbType.Text;
}
```
```csharp
using Fw.Data;
using Npgsql;
using NpgsqlTypes;
using System.Data;
using System.Diagnostics;

namespace Fw.Helpers
{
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

        public async Task UpdateDicRowsAsync(string table, List<ColumnInfo> columns, List<Dictionary<string, object>> rows)
        {
            if (rows == null || rows.Count == 0)
                return;

            ValidateTableName(table);
            ValidateColumns(columns);

            // Ensure columns contain "Spec"
            if (!columns.Any(c => c.Name == "Spec"))
                throw new ArgumentException("Columns must contain 'Spec' for composite key.");

            // Deduplicate rows by composite key (Id + Spec)
            var dedupedRows = rows
                .GroupBy(r => (Id: r["Id"].ToString(), Spec: r.ContainsKey("Spec") ? r["Spec"]?.ToString() ?? "" : ""))
                .Select(g => g.Last())
                .ToList();

            const int maxRetries = 5;

            for (int attempt = 1; attempt <= maxRetries; attempt++)
            {
                try
                {
                    await UpdateDicRowsInternalAsync(table, columns, dedupedRows); // move your existing logic here into a private method
                    break; // success
                }
                catch (PostgresException ex) when ((ex.SqlState == "40001" || ex.SqlState == "40P01") && attempt < maxRetries)
                {
                    Console.WriteLine($"Serialization failure on attempt {attempt}, retrying...");
                    await Task.Delay(100 * attempt); // exponential backoff: 100ms, 200ms, 300ms
                    continue;
                }
                catch (Exception ex) when (attempt < maxRetries)
                {
                    /*
                     * Reduces repeated conflicts
                     * Gives database breathing room
                     * Saves CPU and database resources
                     */

                    int delay = 100 * (int)Math.Pow(2, attempt); // 100ms → 200ms → 400ms → 800ms → 1600ms
                    Console.WriteLine($"Attempt {attempt} failed. Retrying in {delay} ms...");
                    await Task.Delay(delay);
                    continue;
                }
            }


        }

        public async Task UpdateDicRowsInternalAsync(string table, List<ColumnInfo> columns, List<Dictionary<string, object>> dedupedRows)
        {
            await using var connection = new NpgsqlConnection(_connectionString);
            await connection.OpenAsync();

            Console.WriteLine($"{new string(' ', 12)}1. Connection opened in {PotatoHelper.DurationText(DateTime.Now, PotatoHelper.startTime)}");

            //await using var transaction = await connection.BeginTransactionAsync();
            await using var transaction = await connection.BeginTransactionAsync(IsolationLevel.Serializable);
            
            Console.WriteLine($"{new string(' ', 12)}2. Transaction started in {PotatoHelper.DurationText(DateTime.Now, PotatoHelper.startTime)}");


            var tempTableName = $"temp_update_{Guid.NewGuid():N}";
            var quotedTempTableName = $"pg_temp.\"{tempTableName}\"";  // Use pg_temp schema

            try
            {
                // Create temp table with composite primary key (Id, Spec)
                var createTempTableSql = $@"
                CREATE TEMP TABLE {quotedTempTableName} (
                    ""Id"" TEXT NOT NULL,
                    ""Spec"" TEXT NOT NULL,
                    {string.Join(", ", columns.Where(c => c.Name != "Id" && c.Name != "Spec").Select(c => $"\"{c.Name}\" {c.DataType}"))},
                    PRIMARY KEY (""Id"", ""Spec"")
                ) ON COMMIT DROP;
                ";

                await using (var createCmd = new NpgsqlCommand(createTempTableSql, connection, transaction))
                    await createCmd.ExecuteNonQueryAsync();

                Console.WriteLine($"{new string(' ', 12)}3. Temp table '{tempTableName}' created in {PotatoHelper.DurationText(DateTime.Now, PotatoHelper.startTime)}");


                // COPY INTO TEMP TABLE (Id, Spec, then other columns)
                var copyColumns = new List<string> { "\"Id\"", "\"Spec\"" };
                copyColumns.AddRange(columns.Where(c => c.Name != "Id" && c.Name != "Spec").Select(c => $"\"{c.Name}\""));

                var copySql = $@"COPY {quotedTempTableName} ({string.Join(", ", copyColumns)}) FROM STDIN (FORMAT BINARY)";
                using (var writer = connection.BeginBinaryImport(copySql))
                {
                    foreach (var row in dedupedRows)
                    {
                        writer.StartRow();

                        // Write Id
                        writer.Write(row["Id"].ToString(), NpgsqlDbType.Text);

                        // Write Spec
                        if (!row.TryGetValue("Spec", out var specValue) || specValue == null)
                            writer.Write("");  // or handle null spec as empty string
                        else
                            writer.Write(specValue.ToString());

                        foreach (var column in columns.Where(c => c.Name != "Id" && c.Name != "Spec"))
                        {
                            if (!row.TryGetValue(column.Name, out var value) || value == null)
                            {
                                writer.WriteNull();
                                continue;
                            }

                            var colType = column.DataType.ToLowerInvariant();

                            try
                            {
                                switch (colType)
                                {
                                    case "real":
                                        writer.Write(Convert.ToSingle(value), NpgsqlDbType.Real);
                                        break;

                                    case "double precision":
                                        writer.Write(Convert.ToDouble(value), NpgsqlDbType.Double);
                                        break;

                                    case "bigint":
                                        writer.Write(Convert.ToInt64(value), NpgsqlDbType.Bigint);
                                        break;

                                    case "integer":
                                    case "int":
                                        writer.Write(Convert.ToInt32(value), NpgsqlDbType.Integer);
                                        break;

                                    case "boolean":
                                    case "bool":
                                        writer.Write(Convert.ToBoolean(value), NpgsqlDbType.Boolean);
                                        break;

                                    case "text":
                                    case "char":
                                    case var s when s.StartsWith("varchar"):
                                        writer.Write(value.ToString());
                                        break;

                                    case var s when s.StartsWith("timestamp"):
                                        DateTime dt;

                                        if (value is DateTime dtVal)
                                            dt = dtVal.Kind == DateTimeKind.Utc
                                                ? dtVal
                                                : dtVal.ToUniversalTime();  // convert to UTC if not already
                                        else if (value is DateTimeOffset dto)
                                            dt = dto.UtcDateTime;  // always UTC
                                        else if (value is string strVal && DateTime.TryParse(strVal, out var dtParsed))
                                            dt = dtParsed.Kind == DateTimeKind.Utc
                                                ? dtParsed
                                                : dtParsed.ToUniversalTime();
                                        else
                                            throw new InvalidCastException($"Cannot parse '{column.Name}' as DateTime.");

                                        // ✅ Add 9 hours manually (e.g., JST adjustment)
                                        dt = dt.AddHours(9);
                                        writer.Write(dt, NpgsqlDbType.TimestampTz);
                                        break;


                                    default:
                                        writer.Write(value);
                                        break;
                                }
                            }
                            catch (Exception ex)
                            {
                                throw new Exception($"Error writing column '{column.Name}' with value '{value}': {ex.Message}", ex);
                            }
                        }
                    }

                    await writer.CompleteAsync();
                }

                Console.WriteLine($"{new string(' ', 12)}4. Data copied into temp table in {PotatoHelper.DurationText(DateTime.Now, PotatoHelper.startTime)}");


                // Update SQL SET clause
                var setClauses = string.Join(", ", columns
                    .Where(c => c.Name != "Id" && c.Name != "Spec")
                    .Select(c => $"\"{c.Name}\" = temp.\"{c.Name}\""));

                var schema = AppDbConfig.SchemaAzure;
                var updateSql = $@"
                UPDATE ""{schema}"".""{table}"" AS main
                SET {setClauses}
                FROM {quotedTempTableName} AS temp
                WHERE main.""Id"" = temp.""Id""
                  AND main.""Spec"" = temp.""Spec"";
                ";

                await using (var updateCmd = new NpgsqlCommand(updateSql, connection, transaction))
                    await updateCmd.ExecuteNonQueryAsync();

                Console.WriteLine($"{new string(' ', 12)}5. Table '{table}' updated in {PotatoHelper.DurationText(DateTime.Now, PotatoHelper.startTime)}");


                await transaction.CommitAsync();

                Console.WriteLine($"{new string(' ', 12)}6. Transaction committed in {PotatoHelper.DurationText(DateTime.Now, PotatoHelper.startTime)}");


            }
            catch (Exception ex)
            {
                await transaction.RollbackAsync();
                Console.ForegroundColor = ConsoleColor.Red;
                Console.WriteLine($"{new string(' ', 12)}Error occurred: {ex.Message}");
                Console.ResetColor();
                throw;
            }
        }

        public async Task InsertDicRowsAsync(string table, List<ColumnInfo> columns, List<Dictionary<string, object>> rows)
        {
            if (rows.Count == 0) return;

            ValidateTableName(table);
            ValidateColumns(columns);

            await using var connection = new NpgsqlConnection(_connectionString);
            await connection.OpenAsync().ConfigureAwait(false);

            using var writer = connection.BeginBinaryImport(
                $"COPY \"{AppDbConfig.SchemaAzure}\".\"{table}\" ({string.Join(", ", columns.Select(c => $"\"{c.Name}\""))}) FROM STDIN (FORMAT BINARY)");


            foreach (var row in rows)
            {
                try
                {
                    writer.StartRow();

                    foreach (var col in columns)
                    {

                        object value;

                        if (col.Name.Equals("IsEdited", StringComparison.OrdinalIgnoreCase))
                        {
                            value = 0; // ✅ Force IsEdited = 0 for all rows
                        }
                        else
                        {
                            value = row.ContainsKey(col.Name) ? row[col.Name] ?? DBNull.Value : DBNull.Value;
                        }

                        if (col.Name.Equals("LastModified", StringComparison.OrdinalIgnoreCase)
                            && value is string strVal
                            && DateTime.TryParse(strVal, out var parsedDate))
                        {
                            value = parsedDate;
                        }

                        if (value == null || value == DBNull.Value)
                        {
                            var clrType = GetClrTypeFromDataType(col.DataType);
                            writer.Write(DBNull.Value, MapClrTypeToNpgsqlDbType(clrType));
                        }
                        else
                        {
                            if (col.DataType.Equals("real", StringComparison.OrdinalIgnoreCase))
                            {
                                if (value is double d)
                                    value = (float)d;
                                else if (value is decimal dec)
                                    value = (float)dec;
                                else if (value is int i)
                                    value = (float)i;
                                else if (value is long l)
                                    value = (float)l;
                                else if (value is string s && float.TryParse(s, out var fParsed))
                                    value = fParsed;
                                else if (!(value is float)) // if some other type, try convert
                                    value = Convert.ToSingle(value);
                            }
                            //if (col.Name.Equals("Id", StringComparison.OrdinalIgnoreCase))
                            //{
                            //    // Force BIGINT for "Id"
                            //    writer.Write(Convert.ToInt64(value), NpgsqlDbType.Bigint);
                            //}
                            //else
                            //{
                            //    writer.Write(value, MapClrTypeToNpgsqlDbType(value.GetType()));
                            //}
                            writer.Write(value, MapClrTypeToNpgsqlDbType(value.GetType()));
                        }
                    }
                }
                catch (Exception ex)
                {
                    Console.WriteLine($"ROW: {row}");
                    Console.WriteLine($"Error while printing data: {ex.Message}");
                }
            }


            await writer.CompleteAsync();
        }
        private Type GetClrTypeFromDataType(string dataType)
        {
            if (string.IsNullOrEmpty(dataType)) return typeof(string);

            switch (dataType.ToLower())
            {
                case "int":
                case "int32":
                    return typeof(int);
                case "int64":
                case "long":
                    return typeof(long);
                case "float":
                case "single":
                    return typeof(float);
                case "double":
                    return typeof(double);
                case "decimal":
                    return typeof(decimal);
                case "bool":
                case "boolean":
                    return typeof(bool);
                case "datetime":
                case "timestamp":
                    return typeof(DateTime);
                case "string":
                default:
                    return typeof(string);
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

        public async Task ResetIsEditedFlagAsync(string tableName, List<string> rowIds, DateTime startTime)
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

                Console.WriteLine($"{new string(' ', 12)}→ Reset IsEdited flag for {affectedRows} rows （{PotatoHelper.DurationText(DateTime.Now, startTime)})");

            }
            catch (Exception ex)
            {
                throw new ApplicationException($"Failed to reset IsEdited flag in table '{tableName}'.", ex);
            }
        }

        private static NpgsqlCommand BuildResetIsEditedCommand(NpgsqlConnection connection, NpgsqlTransaction transaction, string tableName, List<string> rowIds)
        {
            var sql = $"UPDATE \"{AppDbConfig.SchemaAzure}\".\"{tableName}\" SET \"IsEdited\" = 0 WHERE \"Id\" = ANY (@ids);";

            var command = new NpgsqlCommand(sql, connection, transaction);
            command.Parameters.AddWithValue("@ids", rowIds);

            return command;
        }

        public async Task CreateTableAsync(
            NpgsqlConnection connection,
            string tableName,
            Dictionary<string, Type> columns
        )
        {
            List<string> primaryKeys = new List<string> { "Id", "Spec" };
            var dropSql = $"""
                DROP TABLE IF EXISTS "{AppDbConfig.SchemaAzure}"."{tableName}";
            """;
            await using (var dropCmd = new NpgsqlCommand(dropSql, connection))
            {
                await dropCmd.ExecuteNonQueryAsync().ConfigureAwait(false);
            }
            var columnDefs = columns.Select(kv =>
            {
                if (kv.Key == "LastModified")
                    return $"\"{kv.Key}\" TIMESTAMPTZ NOT NULL";  // No DEFAULT, store local time explicitly

                //if (kv.Key == "Id")
                //    return $"\"{kv.Key}\" bigint";  // force bigint for Id column

                return $"\"{kv.Key}\" {MapType(kv.Value)}";
            }).ToList();

            var pkClause = $"PRIMARY KEY ({string.Join(", ", primaryKeys.Select(k => $"\"{k}\""))})";
            var sql = $"""
                CREATE TABLE "{AppDbConfig.SchemaAzure}"."{tableName}" (
                    {string.Join(", ", columnDefs)},
                    {pkClause}
                );
                """;
            await using var cmd = new NpgsqlCommand(sql, connection);
            await cmd.ExecuteNonQueryAsync().ConfigureAwait(false);
            foreach (var col in primaryKeys)
            {
                var indexName = $"idx_{tableName.ToLower()}_{col.ToLower()}";
                var indexSql = $"""
                    CREATE INDEX IF NOT EXISTS "{indexName}"
                    ON "{AppDbConfig.SchemaAzure}"."{tableName}"("{col}");
                    """;

                await using var indexCmd = new NpgsqlCommand(indexSql, connection);
                await indexCmd.ExecuteNonQueryAsync().ConfigureAwait(false);
            }
        }

        private static string MapType(Type type)
        {
            return type switch
            {
                _ when type == typeof(int) => "BIGINT",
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
        private static NpgsqlDbType MapClrTypeToNpgsqlDbType(Type type)
        {
            if (type == typeof(int) || type == typeof(long))
                return NpgsqlDbType.Bigint;
            if (type == typeof(double))
                return NpgsqlDbType.Double;
            if (type == typeof(float))
                return NpgsqlDbType.Real;
            if (type == typeof(string))
                return NpgsqlDbType.Text;
            if (type == typeof(bool))
                return NpgsqlDbType.Boolean;
            if (type == typeof(DateTime))
                return NpgsqlDbType.Timestamp;
            if (type == typeof(byte[]))
                return NpgsqlDbType.Bytea;

            if (type == typeof(string)) return NpgsqlDbType.Text;
            if (type == typeof(int)) return NpgsqlDbType.Integer;
            if (type == typeof(long)) return NpgsqlDbType.Bigint;
            if (type == typeof(float)) return NpgsqlDbType.Real;
            if (type == typeof(double)) return NpgsqlDbType.Double;
            if (type == typeof(decimal)) return NpgsqlDbType.Numeric;
            if (type == typeof(bool)) return NpgsqlDbType.Boolean;
            if (type == typeof(DateTime)) return NpgsqlDbType.Timestamp;
            if (type == typeof(Guid)) return NpgsqlDbType.Uuid;

            // default fallback
            return NpgsqlDbType.Text;
        }

        public async Task<Dictionary<(string, string), Dictionary<string, object>>> GetRowsByKeysAsync(
        string table,
        List<(string Id, string Spec)> keys)
        {
            var result = new Dictionary<(string, string), Dictionary<string, object>>();

            if (keys == null || keys.Count == 0)
                return result;

            const int batchSize = 1000;

            await using var conn = new NpgsqlConnection(_connectionString);
            await conn.OpenAsync();

            int totalRowsRead = 0;
            int totalBatches = (keys.Count + batchSize - 1) / batchSize;

            for (int batchStart = 0, batchNumber = 1; batchStart < keys.Count; batchStart += batchSize, batchNumber++)
            {
                var batchKeys = keys.Skip(batchStart).Take(batchSize).ToList();

                var inClauses = new List<string>();
                var cmd = conn.CreateCommand();

                for (int i = 0; i < batchKeys.Count; i++)
                {
                    var idParam = $"@p{i}_id";
                    var specParam = $"@p{i}_spec";
                    inClauses.Add($"({idParam}, {specParam})");

                    cmd.Parameters.AddWithValue(idParam, batchKeys[i].Id);
                    cmd.Parameters.AddWithValue(specParam, batchKeys[i].Spec ?? string.Empty);
                }

                var whereClause = string.Join(", ", inClauses);

                cmd.CommandText = $"SELECT * FROM \"{AppDbConfig.SchemaAzure}\".\"{table}\" WHERE (\"Id\", \"Spec\") IN ({whereClause})";

                await using var reader = await cmd.ExecuteReaderAsync(CommandBehavior.SequentialAccess);

                int batchRowsRead = 0;
                while (await reader.ReadAsync())
                {
                    var row = new Dictionary<string, object>(reader.FieldCount);
                    for (int i = 0; i < reader.FieldCount; i++)
                    {
                        row[reader.GetName(i)] = await reader.IsDBNullAsync(i) ? null : reader.GetValue(i);
                    }

                    var id = row["Id"].ToString();
                    var spec = row["Spec"]?.ToString() ?? string.Empty;

                    var key = (id, spec);
                    result[key] = row;

                    batchRowsRead++;
                    totalRowsRead++;
                }

                //Console.WriteLine($"{new string(' ', 10)}→ Batch {batchNumber}/{totalBatches} processed, read {batchRowsRead} rows, total {totalRowsRead} rows so far.");
            }

            //Console.WriteLine($"{new string(' ', 10)}◎ Completed fetching {totalRowsRead} rows from PostgreSQL for {keys.Count} keys.");

            return result;
        }
    }
}
```

---

# Refactor Code to separated methods

**PostgresUploader.cs**
```csharp
using Fw.Data;
using Npgsql;
using NpgsqlTypes;
using System.Data;
using System.Diagnostics;

namespace Fw.Helpers
{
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

        public async Task UpdateDicRowsAsync(string table, List<ColumnInfo> columns, List<Dictionary<string, object>> rows)
        {
            if (rows == null || rows.Count == 0)
                return;

            ValidateTableName(table);
            ValidateColumns(columns);

            // Ensure columns contain "Spec"
            if (!columns.Any(c => c.Name == "Spec"))
                throw new ArgumentException("Columns must contain 'Spec' for composite key.");

            // Deduplicate rows by composite key (Id + Spec)
            var dedupedRows = rows
                .GroupBy(r => (Id: r["Id"].ToString(), Spec: r.ContainsKey("Spec") ? r["Spec"]?.ToString() ?? "" : ""))
                .Select(g => g.Last())
                .ToList();

            const int maxRetries = 5;

            for (int attempt = 1; attempt <= maxRetries; attempt++)
            {
                try
                {
                    await UpdateDicRowsInternalAsync(table, columns, dedupedRows); // move your existing logic here into a private method
                    break; // success
                }
                catch (PostgresException ex) when ((ex.SqlState == "40001" || ex.SqlState == "40P01") && attempt < maxRetries)
                {
                    Console.WriteLine($"Serialization failure on attempt {attempt}, retrying...");
                    await Task.Delay(100 * attempt); // exponential backoff: 100ms, 200ms, 300ms
                    continue;
                }
                catch (Exception ex) when (attempt < maxRetries)
                {
                    /*
                     * Reduces repeated conflicts
                     * Gives database breathing room
                     * Saves CPU and database resources
                     */

                    int delay = 100 * (int)Math.Pow(2, attempt); // 100ms → 200ms → 400ms → 800ms → 1600ms
                    Console.WriteLine($"Attempt {attempt} failed. Retrying in {delay} ms...");
                    await Task.Delay(delay);
                    continue;
                }
            }


        }

        public async Task UpdateDicRowsInternalAsync(string table, List<ColumnInfo> columns, List<Dictionary<string, object>> dedupedRows)
        {
            await using var connection = new NpgsqlConnection(_connectionString);
            await connection.OpenAsync();

            await using var transaction = await connection.BeginTransactionAsync(IsolationLevel.Serializable);

            var tempTableName = $"temp_update_{Guid.NewGuid():N}";
            var quotedTempTableName = $"pg_temp.\"{tempTableName}\""; // Use pg_temp schema

            try
            {
                await DbHelper.CreateTempUpdateTableAsync(connection, transaction, quotedTempTableName, columns);

                await DbHelper.CopyRowsIntoTempTableAsync(connection, transaction, quotedTempTableName, columns, dedupedRows);

                await DbHelper.ExecuteUpdateFromTempAsync(connection, transaction, table, quotedTempTableName, columns);

                await transaction.CommitAsync();
            }
            catch
            {
                await transaction.RollbackAsync();
                throw;
            }
        }
        public async Task InsertDicRowsAsync(string table, List<ColumnInfo> columns, List<Dictionary<string, object>> rows)
        {
            if (rows.Count == 0) return;

            ValidateTableName(table);
            ValidateColumns(columns);

            await using var connection = new NpgsqlConnection(_connectionString);
            await connection.OpenAsync().ConfigureAwait(false);

            using var writer = DbHelper.BeginBinaryImport(connection, table, columns);

            foreach (var row in rows)
            {
                await DbHelper.WriteRowAsync(writer, row, columns);
            }

            await writer.CompleteAsync();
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

        public async Task ResetIsEditedFlagAsync(string tableName, List<string> rowIds, DateTime startTime)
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

                Console.WriteLine($"{new string(' ', 12)}→ Reset IsEdited flag for {affectedRows} rows （{PotatoHelper.DurationText(DateTime.Now, startTime)})");

            }
            catch (Exception ex)
            {
                throw new ApplicationException($"Failed to reset IsEdited flag in table '{tableName}'.", ex);
            }
        }

        private static NpgsqlCommand BuildResetIsEditedCommand(NpgsqlConnection connection, NpgsqlTransaction transaction, string tableName, List<string> rowIds)
        {
            var sql = $"UPDATE \"{AppDbConfig.SchemaAzure}\".\"{tableName}\" SET \"IsEdited\" = 0 WHERE \"Id\" = ANY (@ids);";

            var command = new NpgsqlCommand(sql, connection, transaction);
            command.Parameters.AddWithValue("@ids", rowIds);

            return command;
        }

        public async Task CreateTableAsync(NpgsqlConnection connection,string tableName,Dictionary<string, Type> columns)
        {
            await DbHelper.DropExistingTableAsync(connection, tableName);
            var columnDefinitions = DbHelper.BuildColumnDefinitions(columns);
            var primaryKeys = DbHelper.GetPrimaryKeys();

            await DbHelper.CreateTableInternalAsync(connection, tableName, columnDefinitions, primaryKeys);
            await DbHelper.CreatePrimaryKeyIndexesAsync(connection, tableName, primaryKeys);
        }
        public async Task<Dictionary<(string, string), Dictionary<string, object>>> GetRowsByKeysAsync(string table,List<(string Id, string Spec)> keys)
        {
            var result = new Dictionary<(string, string), Dictionary<string, object>>();

            if (keys == null || keys.Count == 0)
                return result;

            await using var conn = new NpgsqlConnection(_connectionString);
            await conn.OpenAsync();

            int batchSize = 1000;
            int totalBatches = (keys.Count + batchSize - 1) / batchSize;

            for (int batchStart = 0, batchNumber = 1; batchStart < keys.Count; batchStart += batchSize, batchNumber++)
            {
                var batchKeys = DbHelper.ExtractBatch(keys, batchStart, batchSize);
                using var cmd = DbHelper.BuildQueryCommand(conn, table, batchKeys);

                await using var reader = await cmd.ExecuteReaderAsync(CommandBehavior.SequentialAccess);
                await DbHelper.ReadBatchResultAsync(reader, result);
            }
            return result;
        }

    }
}
```

**DbHelper.cs**
```csharp
# region 🥔 MIT License
//
// Copyright (c) 2025 🥔
//
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software"), to deal
// in the Software without restriction, including without limitation the rights
// to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
// copies of the Software, and to permit persons to whom the Software is
// furnished to do so, subject to the following conditions:
//
// 1. The above copyright notice, along with this permission notice, must be 
// included in all copies or substantial portions of the Software, as well as
// any derivative works. This is done to ensure that anyone who uses or modifies
// the software is aware of the licensing terms under which it is distributed.
// The inclusion of this license allows future users to easily reference the 
// original terms of use, protecting both the software's authors and the recipients 
// from any legal disputes or misunderstandings. The copyright notice should remain 
// intact and be part of the software package, even when the software is modified
// or redistributed in altered forms.
//
// 2. The Software may be modified, but the license text and copyright notice
// must be retained in the modified version, including in documentation or
// other materials provided with the modified software. This clause allows others
// to modify the software for their purposes, ensuring that the original authors
// are acknowledged in the modified version. It also ensures that any modifications
// made by future contributors do not mislead users into thinking the software
// is from a different source. By keeping the license intact, it creates a 
// clear line of responsibility for the software, including both original and
// modified versions.
//
// 3. The software is provided "as is," without warranty of any kind, either
// express or implied, including but not limited to the warranties of
// merchantability, fitness for a particular purpose, and non-infringement. In
// no event shall the authors or copyright holders be liable for any claim,
// damages, or other liability, whether in an action of contract, tort, or otherwise,
// arising from, out of, or in connection with the software or the use or other
// dealings in the software. This is the most crucial part of the license, as it
// ensures that the software is provided without any guarantees. If a user
// encounters a problem or is harmed by using the software, the authors are
// not responsible for any loss, damage, or injury caused. It limits legal
// liability for the original authors, shielding them from lawsuits that could
// arise from unforeseen circumstances or errors in the software. This clause 
// ensures that users take full responsibility for how they use the software.
//
// 4. By using, copying, modifying, merging, publishing, distributing, sublicensing,
// or selling copies of the Software, you are agreeing to abide by the terms and
// conditions set forth in this license. This section reinforces that anyone 
// who engages with the software in any form must comply with the conditions 
// outlined in this license. It serves as a reminder that legal obligations 
// exist when distributing or using the software. This helps avoid misuse 
// of the software by setting clear terms about its intended use and redistribution.
//
// 5. The License also allows you to sublicense the Software. In doing so, you are
// allowed to transfer the rights and obligations of this license to others who
// use the Software, provided that they also adhere to the terms of the MIT License.
// This section acknowledges that the software can be sublicensed to third parties,
// with the condition that they must also agree to the terms of the MIT License. 
// The sublicensing provision allows for the distribution and commercial 
// redistribution of the software while ensuring that the original license 
// and terms continue to be applied to those who receive the software or 
// derivative works, making it a flexible and business-friendly open-source license.
//
// 6. The authors and copyright holders shall not be responsible for any legal action,
// including but not limited to claims related to intellectual property rights,
// contractual obligations, product liability, or other matters arising from
// the use, modification, or distribution of this Software. This clause provides
// additional legal protection to the authors of the software. It specifies that,
// despite contributing to the software, the authors cannot be held responsible
// for any legal actions related to the use of the software. This is particularly
// important for open-source projects, as it ensures that developers are not
// financially liable or legally accountable for issues that might arise in
// the use or distribution of the software, especially if the software is 
// modified or integrated into commercial products.
//
// IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM,
// DAMAGES, OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT, OR OTHERWISE,
// ARISING FROM, OUT OF, OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS
// IN THE SOFTWARE. By using this software, you accept all responsibility for its
// use in your own application, and you waive any claims or actions against the authors
// related to its use, modification, or distribution. This restates and reinforces
// that the authors are not liable for anything that happens with the software, 
// putting full responsibility on the end user and making it clear that they are
// responsible for the software’s implementation in their specific environment.
//
// This software is open-source and made freely available for use in both personal
// and commercial projects under the conditions specified in the MIT License.
// By utilizing this software, you are granted the rights and freedoms described
// herein to utilize, share, and adapt the Software for any purpose, subject to the
// compliance with the terms outlined in this license agreement. This means that 
// users can freely use the software, both for personal and commercial projects, 
// as string as they follow the terms of the MIT License, which permits flexibility 
// while safeguarding the interests of the original authors.
//
// This license grants wide-reaching permissions while protecting the original
// authors from liabilities and providing a clear understanding of the terms
// under which the Software may be used, modified, and shared. It is designed to
// be simple and permissive, ensuring that others can benefit from the Software
// in a flexible manner while acknowledging the original work and protecting the
// authors from legal exposure.
//
// The MIT License is one of the most permissive and commonly used open-source
// licenses, designed to maximize code usage while limiting the authors' liability.
//
// If you have any questions about the terms or usage of this license, you should
// consult a legal professional to fully understand your rights and obligations
// under the terms of the MIT License.
//
// Copyright © 2025 🥔
//
// The license statement above is placed at the top of the code to ensure
// that all users and developers who access or use the code understand their
// rights and responsibilities under the terms of the MIT License. By including
// this comprehensive license text at the beginning of your source code file,
// you make it clear that the code is open-source and grant others the necessary
// permissions to use, modify, and distribute the code. This also ensures that 
// the legal aspects of the software’s use are well-documented and transparent,
// offering legal protection to both the software authors and end users.
//
// All legal rights for the software, such as the ability to distribute and modify
// it, are provided under the MIT License, ensuring that the software remains 
// free and open-source while protecting the interests of the developers who contribute
// to it. The license ensures that all subsequent versions of the software adhere
// to the same conditions, promoting consistency in terms of usage and distribution.
//
// This license is designed to encourage the development of high-quality, widely
// used, open-source software by providing clear guidelines on the use of the code,
// promoting wide adoption while limiting legal exposure for developers. By choosing
// the MIT License, the authors express their intention for the software to be used
// freely, with minimal restrictions, while also protecting their own interests and
// clarifying the legal framework under which the software operates.
//
// This file contains multiple classes and converters used in the application
// to handle specific data manipulations and interactions with a SQLite database.
//
// Key Features:
// - This file allows the conversion and formatting of values in a way that is essential for the 
//   application’s data-binding scenarios, such as applying multiplication/division calculations 
//   based on user-defined parameters.
// - The MessageBoxHelper class simplifies the process of displaying consistent messages in the 
//   UI, ensuring that message boxes are localized and tailored to the application's needs.
// - The DBHelper class offers an abstraction layer over SQLite interactions, allowing the 
//   application to easily update and manage data stored in a local SQLite database.
// - The TypeCastingHelper class adds versatility in handling data collections and DbSets of varying types,
//   making it easier to work with dynamic lists and database contexts in a type-safe manner.
//
// The code is designed to be modular, supporting extendability in terms of both database 
// interactions and UI message management. The various converters and helpers can be reused 
// across different parts of the application where similar functionality is needed, promoting 
// clean and maintainable code.
#endregion

using Fw.Data;
using Fw.Models;
using Microsoft.Data.Sqlite;
using Microsoft.EntityFrameworkCore;
using Npgsql;
using NpgsqlTypes;
using System.ComponentModel.DataAnnotations.Schema;
using System.Data.Common;
using System.IO;
using System.Linq.Expressions;
using System.Reflection;

namespace Fw.Helpers
{
    // This static class contains helper methods for interacting with the Entity Framework DbContext and DbSets.
    // It provides functionalities for operations such as retrieving the table name associated with a DbSet,
    // and performing add, update, or delete operations on entities in the database.
    /// <summary>
    /// This class contains helper methods to interact with Entity Framework's DbContext and DbSet for CRUD operations.
    /// It includes functionalities such as retrieving the table name from the DbSet of a given entity type,
    /// and performing add, update, and delete operations on records in the database.
    /// </summary>

    public static class DbHelper
    {
        public static string EnsureTempDbPath()
        {
            string tempFolderPath = AppDbConfig.TempFolderPath;
            string tempDbPath = Path.Combine(tempFolderPath, AppDbConfig.TempDbName);

            if (!Directory.Exists(tempFolderPath))
                Directory.CreateDirectory(tempFolderPath);

            return tempDbPath;
        }
        public static async Task CopyTableAsync(Type type, string tempDbPath)
        {
            string tableName = GetTableNameByTypeFromDbSet(type);
            await CreateTempTableAsync(type, tempDbPath, tableName)
                .Run(_ => FetchDataFromMainDbAsync(type)
                    .RunAsync(dataList => InsertDataIntoTempDbAsync(type, dataList))
                );
        }
        private static async Task CreateTempTableAsync(Type type, string tempDbPath, string tableName)
        {
            var method = typeof(DbHelper)
                .GetMethod(nameof(CreateTableIfNotExistsAsync))
                ?.MakeGenericMethod(type);

            if (method != null)
                await (Task)method.Invoke(null, new object[] { tempDbPath, tableName });
        }

        private static async Task<IEnumerable<object>> FetchDataFromMainDbAsync(Type type)
        {
            var method = typeof(DbHelper)
                .GetMethod(nameof(FetchAllDataAsync))
                ?.MakeGenericMethod(type);

            using var db = new AppDbContext();
            var fetchTask = (Task)method?.Invoke(null, new object[] { db });
            await fetchTask.ConfigureAwait(false);

            var result = fetchTask.GetType().GetProperty("Result")?.GetValue(fetchTask);
            return (IEnumerable<object>)result;
        }

        public static async Task InsertDataIntoTempDbAsync(Type type, IEnumerable<object> data)
        {
            var method = typeof(DbHelper).GetMethod(nameof(InsertAsync))?.MakeGenericMethod(type);
            await Task.WhenAll(data.Select(item => ((Task)method.Invoke(null, new object[] { item, "potato" })).RunAsync(() => Task.CompletedTask)));
        }
        public static async Task<List<T>> FetchAllDataAsync<T>(AppDbContext dbContext) where T : class
        {
            return await dbContext.Set<T>().ToListAsync();
        }


        public static List<Type> GetAllEntityTypes()
        {
            using var dbContext = new AppDbContext();
            return dbContext.Model.GetEntityTypes()
                          .Select(t => t.ClrType)
                          .Distinct()
                          .ToList();
        }

        public static void SyncExistingModelsOnly()
        {
            using var mainDb = new AppDbContext();
            using var tempDb = new TempDbContext();
            var method = typeof(DbHelper).GetMethod(nameof(OptimizedSync));

            if (method == null)
                throw new InvalidOperationException("Could not find OptimizedSync method.");


            var typesToSkip = new HashSet<Type>
            {
                typeof(CadDataModel) 
            };

            var modelTypes = typeof(AppDbContext)
                .GetProperties()
                .Where(p => p.PropertyType.IsGenericType &&
                            p.PropertyType.GetGenericTypeDefinition() == typeof(DbSet<>))
                .Select(p => p.PropertyType.GetGenericArguments()[0])
                .ToList();

            var tableNames = GetExistingTableNames(tempDb);

            foreach (var modelType in modelTypes)
            {
                // ✅ Skip if in the skip list
                if (typesToSkip.Contains(modelType))
                    continue;

                var tableName = GetTableName(modelType);

                if (!tableNames.Contains(tableName, StringComparer.OrdinalIgnoreCase))
                    continue; // Skip if table doesn't exist in Temp DB

                var genericMethod = method.MakeGenericMethod(modelType);
                genericMethod.Invoke(null, new object[] { mainDb, tempDb });
            }


            // Inform MainWindow about unsynced changes
            if (System.Windows.Application.Current.MainWindow is MainWindow mainWindow)
            {
                mainWindow.MarkAsUnsynced();
            }

            // Notify FwData about the SQLite change
            FwData.GetInstatnce().RaiseSQLiteChangeRequested();

        }
        private static string GetTableName(Type entityType)
        {
            var entity = new AppDbContext().Model.FindEntityType(entityType);
            return entity?.GetTableName() ?? entityType.Name;
        }

        private static HashSet<string> GetExistingTableNames(DbContext db)
        {
            var connection = db.Database.GetDbConnection();
            connection.Open();

            var command = connection.CreateCommand();
            command.CommandText = "SELECT name FROM sqlite_master WHERE type = 'table';";

            var tableNames = new HashSet<string>();
            using var reader = command.ExecuteReader();
            while (reader.Read())
            {
                tableNames.Add(reader.GetString(0));
            }

            return tableNames;
        }

        public static void OptimizedSync<potato>(AppDbContext mainDb, TempDbContext tempDb) where potato : class
        {
            //var keyProp = GetProperty(typeof(potato), "Id");
            var keyProp = new[] { GetProperty(typeof(potato), "Id"), GetProperty(typeof(potato), "Spec") };
            var delProp = GetProperty(typeof(potato), "Deleteable");

            var tempData = LoadTempData<potato>(tempDb, keyProp, delProp);
            var mainDataDict = LoadMainData<potato>(mainDb, keyProp);

            var (toInsert, toUpdate, toDelete) = CategorizeChanges(tempData, mainDataDict, keyProp, delProp);

            ApplyChanges(mainDb, toInsert, toUpdate, toDelete);
        }
        private static PropertyInfo GetProperty(Type type, string propName)
        {
            var prop = type.GetProperty(propName);
            if (prop == null)
                throw new InvalidOperationException($"{type.Name} must have '{propName}' property.");
            return prop;
        }

        private static List<potato> LoadTempData<potato>(TempDbContext tempDb, PropertyInfo[] keyProp, PropertyInfo delProp) where potato : class
        {
            // Loads temp data into memory
            return tempDb.Set<potato>().AsNoTracking().ToList();
        }

        private static Dictionary<string, potato> LoadMainData<potato>(AppDbContext mainDb, PropertyInfo[] keyProps) where potato : class
        {
            // Loads main data into dictionary keyed by Id
            //return mainDb.Set<potato>().ToDictionary(x => Convert.ToInt64(keyProp.GetValue(x)), x => x);
            return mainDb.Set<potato>()
                 .ToDictionary(x => GetCompositeKey(x, keyProps), x => x);
        }

        private static string GetCompositeKey(object obj, PropertyInfo[] keyProps)
        {
            return string.Join("_", keyProps.Select(p => p.GetValue(obj)?.ToString() ?? ""));
        }

        private static (List<potato> toInsert, List<(potato existing, potato updated)> toUpdate, List<potato> toDelete)
            CategorizeChanges<potato>(
                List<potato> tempData,
                Dictionary<string, potato> mainDataDict,
                PropertyInfo[] keyProps,
                PropertyInfo delProp) where potato : class
        {
            var toInsert = new List<potato>();
            var toUpdate = new List<(potato, potato)>();
            var toDelete = new List<potato>();

            foreach (var temp in tempData)
            {
                var key = GetCompositeKey(temp, keyProps);
                var deleteable = Convert.ToInt32(delProp.GetValue(temp));

                if (mainDataDict.TryGetValue(key, out var main))
                {
                    //if (deleteable == -1)
                    //    toDelete.Add(main);
                    //else
                    toUpdate.Add((main, temp));
                }
                else
                {
                    if (deleteable != -1)
                        toInsert.Add(temp);
                }
            }

            return (toInsert, toUpdate, toDelete);
        }

        private static void ApplyChanges<potato>(
            AppDbContext mainDb,
            List<potato> toInsert,
            List<(potato existing, potato updated)> toUpdate,
            List<potato> toDelete) where potato : class
        {
            var set = mainDb.Set<potato>();

            if (toDelete.Count > 0)
                set.RemoveRange(toDelete);

            foreach (var (existing, updated) in toUpdate)
                mainDb.Entry(existing).CurrentValues.SetValues(updated);

            if (toInsert.Count > 0)
                set.AddRange(toInsert);

            mainDb.SaveChanges();
        }

        public static async Task CreateTableIfNotExistsAsync<T>(string dbPath, string tableName) where T : class
        {
            using var connection = new SqliteConnection($"Data Source={dbPath}");
            await connection.OpenAsync();

            var columnDefs = BuildColumnDefinitions<T>();
            // Wrap tableName in quotes to prevent SQL injection or reserved word issues
            var sql = $"CREATE TABLE IF NOT EXISTS \"{tableName}\" ({columnDefs});";

            await ExecuteNonQueryAsync(connection, sql);
        }

        private static async Task ExecuteNonQueryAsync(SqliteConnection connection, string sql)
        {
            using var command = new SqliteCommand(sql, connection);
            await command.ExecuteNonQueryAsync();
        }

        private static string BuildColumnDefinitions<potato>()
        {
            var properties = typeof(potato).GetProperties()
                .Where(p => p.CanRead)
                .ToList();

            return string.Join(", ", properties.Select(BuildColumnDefinition));
        }

        private static string BuildColumnDefinition(PropertyInfo prop)
        {
            string columnType = GetSQLiteType(prop.PropertyType);

            if (prop.Name.Equals("Id", StringComparison.OrdinalIgnoreCase) &&
                (prop.PropertyType == typeof(int) || prop.PropertyType == typeof(string)))
            {
                return $"{prop.Name} INTEGER PRIMARY KEY AUTOINCREMENT";
            }

            return $"{prop.Name} {columnType}";
        }

        public static async Task DeleteAsync<potato>(string columnName, object columnValue, string? dbKey = null) where potato : class
        {
            await DbContextHelper.UseTempDbContextAsync(async dbContext =>
            {
                var parameter = Expression.Parameter(typeof(potato), "x");
                var property = Expression.Property(parameter, columnName);
                var constant = Expression.Constant(columnValue);

                // Handle nullable or mismatched types
                Expression equal;
                if (property.Type != constant.Type)
                {
                    var convertedConstant = Expression.Convert(constant, property.Type);
                    equal = Expression.Equal(property, convertedConstant);
                }
                else
                {
                    equal = Expression.Equal(property, constant);
                }

                var predicate = Expression.Lambda<Func<potato, bool>>(equal, parameter);

                var entities = await dbContext.Set<potato>().Where(predicate).ToListAsync();
                if (entities.Any())
                {
                    dbContext.Set<potato>().RemoveRange(entities);
                }
            });
        }

        private static T Cloned<T>(T a) where T : class, new()
        {
            T b = new T();
            var c = typeof(T).GetProperties();
            foreach (var d in c)
            {
                if (!d.CanRead || !d.CanWrite)
                    continue;
                if (d.Name == "\x49\x64" && (d.PropertyType == typeof(int) || d.PropertyType == typeof(string)))
                    continue;
                try
                {
                    var e = d.GetValue(a, null);
                    d.SetValue(b, e, null);
                }
                catch { }
            }
            return b;
        }
        public static async Task InsertAsync<potato>(potato item, string? dbKey = null) where potato : class, new()
        {
            await DbContextHelper.UseTempDbContextAsync(async dbContext =>
            {
                await dbContext.Set<potato>().AddAsync(item);
            });
        }

        public static async Task InsertTempAsync<potato>(potato item, string? dbKey = null) where potato : class, IHasId, new()
        {
            await DbContextHelper.UseTempDbContextAsync(async dbContext =>
            {
                DateTime now = DateTime.Now;
                //string id = now.ToString(AppDbConfig.ID).ToString() + Random.Shared.Next(10, 99);
                item.Id = Ulid.NewUlid().ToString();
                await dbContext.Set<potato>().AddAsync(item);
            });
        }



        /// <summary>
        /// Upserts a collection of entities using Entity Framework in a performant batch operation.
        /// </summary>
        /// <typeparam name="potato">Entity type implementing IHasId.</typeparam>
        /// <param name="items">Entities to insert or update.</param>
        /// <param name="dbKey">Optional database key for context resolution.</param>
        /// <returns>A task representing the asynchronous operation.</returns>
        public static async Task UpdateDatabaseEFAsync<potato>(IEnumerable<potato> items, string? dbKey = null)
        where potato : class, IHasId, new()
        {
            if (items == null || !items.Any())
                return;

            await DbContextHelper.UseTempDbContextAsync(async context =>
            {
                var set = context.Set<potato>();
                var itemList = items.ToList();

                var existingMap = await GetExistingEntityMapAsync(set, itemList);
                var newItems = GetNewItems(itemList, existingMap);
                await InsertNewItemsAsync(set, newItems);

                UpdateExistingItems(context, itemList, existingMap);
            });
        }
        private static async Task<Dictionary<string, potato>> GetExistingEntityMapAsync<potato>(
        DbSet<potato> set,
        List<potato> itemList)
        where potato : class, IHasId, new()
        {
            var itemIds = itemList.Select(i => i.Id).ToHashSet();
            var existingEntities = await set
                .Where(e => itemIds.Contains(e.Id))
                .ToListAsync();

            return existingEntities.ToDictionary(e => e.Id);
        }

        private static List<potato> GetNewItems<potato>(
            List<potato> itemList,
            Dictionary<string, potato> existingMap)
            where potato : class, IHasId, new()
        {
            return itemList.Where(i => !existingMap.ContainsKey(i.Id)).ToList();
        }

        private static async Task InsertNewItemsAsync<potato>(
            DbSet<potato> set,
            List<potato> newItems)
            where potato : class, IHasId, new()
        {
            await set.AddRangeAsync(newItems);
        }

        private static void UpdateExistingItems<potato>(
            DbContext context,
            List<potato> itemList,
            Dictionary<string, potato> existingMap)
            where potato : class, IHasId, new()
        {
            var itemMap = itemList.ToDictionary(i => i.Id);

            foreach (var existing in existingMap.Values)
            {
                if (itemMap.TryGetValue(existing.Id, out var updatedItem))
                {
                    context.Entry(existing).CurrentValues.SetValues(updatedItem);
                }
            }
        }

        public static async Task UpdateEFTempDatabase<T>(T item, string? dbKey = null) where T : class, IHasId
        {
            await DbContextHelper.UseTempDbContextAsync(async dbContext =>
            {
                var existingEntity = await dbContext.Set<T>().FindAsync(item.Id, item.Spec);
                if (existingEntity != null)
                {
                    dbContext.Entry(existingEntity).CurrentValues.SetValues(item);
                }
            });
        }

        public static async Task<bool> TableExistsAsync(string dbPath, string tableName)
        {
            using var connection = new SqliteConnection($"Data Source={dbPath}");
            await connection.OpenAsync();

            string sql = "SELECT name FROM sqlite_master WHERE type='table' AND name = @tableName;";
            using var command = new SqliteCommand(sql, connection);
            command.Parameters.AddWithValue("@tableName", tableName);

            var result = await command.ExecuteScalarAsync();
            return result != null && result != DBNull.Value;
        }

        public static bool HasColumn(this DbDataReader reader, string columnName)
        {
            for (int i = 0; i < reader.FieldCount; i++)
            {
                if (reader.GetName(i).Equals(columnName, StringComparison.OrdinalIgnoreCase))
                    return true;
            }
            return false;
        }

        // For textbox change one of the usage area
        public static async Task UpdateDatabaseWhereAsync<potato>(
            Dictionary<string, object> updatedValues,
            Dictionary<string, object> conditions,
            string? dbKey = null) where potato : class
        {
            try
            {
                using var dbContext = CreateDbContext(dbKey);
                var matchedEntities = GetMatchedEntities<potato>(dbContext, conditions);

                if (!matchedEntities.Any())
                {
                    Console.WriteLine("No records found matching the given conditions.");
                    return;
                }

                ApplyUpdatedValues(matchedEntities, updatedValues);
                await dbContext.SaveChangesAsync();
            }
            catch (Exception ex)
            {
                Console.Error.WriteLine($"Error updating database: {ex.Message}");
            }
        }
        private static TempDbContext CreateDbContext(string? dbKey)
        {
            // Future use of dbKey for choosing different databases.
            return new TempDbContext();
        }
        private static void ApplyUpdatedValues<T>(IEnumerable<T> entities, Dictionary<string, object> updatedValues) where T : class
        {
            foreach (var (propertyName, value) in updatedValues)
            {
                if (!GetWritableProperties<T>(updatedValues).TryGetValue(propertyName, out var propInfo))
                    continue;
                UpdateEntities(entities, propInfo, value);
            }
        }
        private static Dictionary<string, PropertyInfo> GetWritableProperties<T>(Dictionary<string, object> updatedValues) where T : class => typeof(T).GetProperties().Where(p => p.CanWrite && updatedValues.ContainsKey(p.Name)).ToDictionary(p => p.Name, p => p);
        private static void UpdateEntities<T>(IEnumerable<T> entities, PropertyInfo propInfo, object value) where T : class => SetPropertyForAll(entities, propInfo, ConvertValue(value, propInfo.PropertyType));
        private static object ConvertValue(object value, Type propertyType) => Convert.ChangeType(value, Nullable.GetUnderlyingType(propertyType) ?? propertyType);
        private static void SetPropertyForAll<T>(IEnumerable<T> entities, PropertyInfo propInfo, object convertedValue) where T : class
        {
            foreach (var entity in entities) propInfo.SetValue(entity, convertedValue);
        }
        private static List<potato> GetMatchedEntities<potato>(TempDbContext dbContext, Dictionary<string, object> conditions) where potato : class
        {
            var query = dbContext.Set<potato>().AsQueryable();

            foreach (var condition in conditions)
            {
                var parameter = Expression.Parameter(typeof(potato), "x");
                var property = Expression.Property(parameter, condition.Key);
                var constant = Expression.Constant(condition.Value);
                var equality = Expression.Equal(property, Expression.Convert(constant, property.Type));
                var lambda = Expression.Lambda<Func<potato, bool>>(equality, parameter);
                query = query.Where(lambda);
            }
            return query.ToList();
        }
        private static void ApplyUpdatedValues<potato>(object entity, Dictionary<string, object> updatedValues)
        {
            foreach (var update in updatedValues)
            {
                var property = typeof(potato).GetProperty(update.Key);

                if (property != null && property.CanWrite)
                {
                    try
                    {
                        object? convertedValue = ConvertToPropertyType(update.Value, property.PropertyType);
                        property.SetValue(entity, convertedValue);
                    }
                    catch (Exception ex)
                    {
                        Console.WriteLine($"Error setting property '{update.Key}': {ex.Message}");
                    }
                }
            }
        }
        private static object? ConvertToPropertyType(object value, Type targetType)
        {
            if (targetType.IsGenericType && targetType.GetGenericTypeDefinition() == typeof(Nullable<>))
            {
                if (value == null || string.IsNullOrWhiteSpace(value.ToString()))
                    return null;

                var innerType = Nullable.GetUnderlyingType(targetType)!;
                return Convert.ChangeType(value, innerType);
            }

            return Convert.ChangeType(value, targetType);
        }
        private static string GetSQLiteType(Type type)
        {
            if (type == typeof(int) || type == typeof(string)) return "INTEGER";
            if (type == typeof(double) || type == typeof(float) || type == typeof(decimal)) return "REAL";
            if (type == typeof(bool)) return "BOOLEAN";
            if (type == typeof(DateTime)) return "TEXT"; // stored as ISO 8601 string
            return "TEXT"; // default to TEXT for string and others
        }
        public static void NormalizeModelProperties<T>(IEnumerable<T> models)
        {
            foreach (var model in models)
            {
                var props = model.GetType()
                                 .GetProperties(BindingFlags.Public | BindingFlags.Instance)
                                 .Where(p => p.CanRead && p.CanWrite);

                foreach (var prop in props)
                {
                    var propType = prop.PropertyType;

                    if (propType == typeof(string))
                    {
                        var value = prop.GetValue(model) as string;
                        if (value == null)
                            prop.SetValue(model, "");
                    }
                    else if (propType == typeof(double) || propType == typeof(float))
                    {
                        var value = prop.GetValue(model);
                        if (value == null)
                            prop.SetValue(model, 0.0);
                    }
                    else if (propType == typeof(double?) || propType == typeof(float?))
                    {
                        var value = prop.GetValue(model);
                        if (value == null)
                            prop.SetValue(model, 0.0);
                    }
                    else if (propType == typeof(int) || propType == typeof(int?) ||
                             propType == typeof(string) ||
                             propType == typeof(uint) || propType == typeof(uint?))
                    {
                        var value = prop.GetValue(model);
                        if (value == null)
                            prop.SetValue(model, 0);
                    }
                }
            }
        }
        private static void LogError(string message)
        {
            // Implement logging here: log to file, event viewer, or monitoring system
            Console.WriteLine($"[ERROR] {DateTime.Now}: {message}");
        }
        private static void LogError(string message, Exception ex)
        {
            // Replace with your logging framework or file output
            Console.WriteLine($"[ERROR] {DateTime.Now:yyyy-MM-dd HH:mm:ss} {message}");
            Console.WriteLine(ex.ToString());
        }
        public static async Task<List<potato>> LoadDataFromDatabaseAllTimeAsync<potato>(Expression<Func<potato, bool>> whereCondition, string titleText, string spec) where potato : class, new()
        {
            try
            {
                titleText.Run(t =>
                {
                    if (string.IsNullOrWhiteSpace(t))
                        throw new ArgumentException("TitleText must not be empty.", nameof(titleText));
                });

                spec.Run(s =>
                {
                    if (string.IsNullOrWhiteSpace(s))
                        throw new ArgumentException("Spec must not be empty.", nameof(spec));
                });

                using var dbContext = new AppDbContext();

                dbContext.Run(db => EnsureAppDatabaseCreated(db));

               return await Task.FromResult(dbContext)
                    .RunAsync(async db =>
                    {
                        var query = GetQuery(whereCondition, titleText, spec);
                        var data = await FetchAppDataAsync(db, query).ConfigureAwait(false);
                        return data ?? new List<potato>();
                    })
                    .ConfigureAwait(false);
            }
            catch (UnauthorizedAccessException uaEx)
            {
                LogError("Access denied to file or directory: " + uaEx.Message);
                return new List<potato>();
            }
            catch (DbUpdateException dbEx)
            {
                LogError("Database access error: " + dbEx.Message);
                return new List<potato>();
            }
            catch (IOException ioEx)
            {
                LogError("File I/O error: " + ioEx.Message);
                return new List<potato>();
            }
            catch (Exception ex)
            {
                LogError("Unexpected error in LoadDataFromDatabaseAllTimeAsync: " + ex.Message);
                return new List<potato>();
            }
        }
        public static async Task<List<T>> LoadDataFromDatabaseAsync<T>(Expression<Func<T, bool>> whereCondition) where T : class, new()
        {
            try
            {
                if (whereCondition == null)
                    throw new ArgumentNullException(nameof(whereCondition), "Query condition cannot be null.");

                // Use a new instance of the AppDbContext to interact with the database.
                // The `using` statement ensures that the dbContext is disposed of properly after usage, 
                // which is critical for releasing database connections and resources.
                using var dbContext = new AppDbContext();

                // Ensure that the database is created if it doesn't already exist.
                // This is important for ensuring that the application is connected to a valid database.
                EnsureAppDatabaseCreated(dbContext);

                // Fetch the data from the database asynchronously, passing the generated query expression.
                // The await keyword ensures that the method doesn't block the thread while fetching data.
                // The result is returned as a list of entities that match the query.
                var result = await FetchAppDataAsync(dbContext, whereCondition);

                return result ?? new List<T>();

                /*
                // SignalR Call
                var signalR = new SignalRClient();
                await signalR.StartAsync();
                var result = await signalR.GetFilteredDataAsync(null, whereCondition, "Spec");

                return result ?? new List<T>();
                */
            }
            catch (DbUpdateException dbEx)
            {
                LogError("Database update error: " + dbEx.Message);
                return new List<T>();
            }
            catch (InvalidOperationException invEx)
            {
                LogError("Invalid database operation: " + invEx.Message);
                return new List<T>();
            }
            catch (Exception ex)
            {
                LogError("Unexpected error in LoadDataFromDatabaseAsync: " + ex.Message);
                return new List<T>();
            }
        }
        /// <summary>
        /// Generates an expression that represents the query condition to filter data from the database.
        /// This method returns a filter condition, either based on the provided `whereCondition`
        /// or, if it's null, a default condition that matches the `Spec` property with the provided `TitleText`.
        /// </summary>
        /// <typeparam name="T">The entity type to generate the query for. This must be a class.</typeparam>
        /// <param name="whereCondition">The expression to filter data, which can be null if no condition is provided.</param>
        /// <param name="TitleText">The default title text used for filtering if no condition is provided.</param>
        /// <returns>An expression representing the query condition to filter data from the database.</returns>
        public static Expression<Func<T, bool>> GetQuery<T>(Expression<Func<T, bool>> whereCondition, string TitleText, string spec) where T : class
        {
            // If the whereCondition is provided, use it, otherwise use the default query filtering by 'Spec' property and TitleText.
            // The 'EF.Property<string>(item, "Spec")' accesses the 'Spec' property dynamically using Entity Framework's reflection-based method.
            // This method allows the application to create an expression that matches the 'Spec' property against the 'TitleText' value.
            return whereCondition ?? (item => EF.Property<string>(item, spec) == TitleText && EF.Property<int>(item, "Deleteable") != -1);
        }
        public static Expression<Func<T, bool>> GetQuery<T>(Expression<Func<T, bool>> whereCondition) where T : class
        {
            // If the whereCondition is provided, use it, otherwise use the default query filtering by 'Spec' property and TitleText.
            // The 'EF.Property<string>(item, "Spec")' accesses the 'Spec' property dynamically using Entity Framework's reflection-based method.
            // This method allows the application to create an expression that matches the 'Spec' property against the 'TitleText' value.
            return whereCondition ?? (item => EF.Property<int>(item, "Deleteable") != -1);
        }
        /// <summary>
        /// Checks whether the specified temporary JSON file already exists.
        /// This method is useful for determining whether the data is already cached in the JSON file.
        /// </summary>
        /// <param name="tempJsonFile">The path to the temporary JSON file.</param>
        /// <returns>True if the file exists; otherwise, false.</returns>
        private static bool IsJsonFilePresent(string tempJsonFile)
        {
            // The File.Exists method checks if the file exists at the provided path.
            // It returns true if the file is present, indicating that the application can use the file instead of querying the database.
            return File.Exists(tempJsonFile);
        }
        /// <summary>
        /// Ensures that the directory for the temporary JSON file exists.
        /// If the directory does not exist, it creates the directory structure.
        /// </summary>
        /// <param name="tempJsonFile">The path to the temporary JSON file.</param>
        private static void EnsureDirectoryExists(string tempJsonFile)
        {
            // Get the directory part of the given file path by using Path.GetDirectoryName().
            // This method extracts the folder part of the file path, without the actual file name.
            // If the directory doesn’t exist, the next line will create it.
            if (!Directory.Exists(Path.GetDirectoryName(tempJsonFile)))
                // Directory.CreateDirectory() creates the directory structure at the given path.
                // If the directory already exists, this method does nothing, making it safe to call even if the directory is already present.
                Directory.CreateDirectory(Path.GetDirectoryName(tempJsonFile));
        }
        /// <summary>
        /// Ensures that the database is created if it doesn't already exist.
        /// This method is typically used during application startup to guarantee that the necessary database schema is present.
        /// </summary>
        /// <param name="dbContext">The database context to use for interacting with the database.</param>
        public static void EnsureTempDatabaseCreated(TempDbContext dbContext)
        {
            // The EnsureCreated method attempts to create the database if it doesn’t exist.
            // This method does not apply any migrations and is generally used for development purposes
            // to quickly set up the database with an empty schema if needed.
            dbContext.Database.EnsureCreated(); // Ensure the database is created if it doesn't exist.
        }
        public static void EnsureDatabaseCreated(AppDbContext dbContext)
        {
            // The EnsureCreated method attempts to create the database if it doesn’t exist.
            // This method does not apply any migrations and is generally used for development purposes
            // to quickly set up the database with an empty schema if needed.
            dbContext.Database.EnsureCreated(); // Ensure the database is created if it doesn't exist.
        }
        public static void EnsureAppDatabaseCreated(AppDbContext dbContext)
        {
            // The EnsureCreated method attempts to create the database if it doesn’t exist.
            // This method does not apply any migrations and is generally used for development purposes
            // to quickly set up the database with an empty schema if needed.
            dbContext.Database.EnsureCreated(); // Ensure the database is created if it doesn't exist.
        }
        /// <summary>
        /// Asynchronously fetches data from the database based on the provided query expression.
        /// This method uses the `query` expression to filter data from the DbSet of the entity type.
        /// </summary>
        /// <typeparam name="T">The entity type to fetch from the database.</typeparam>
        /// <param name="dbContext">The database context used to interact with the database.</param>
        /// <param name="query">The query expression to filter the data.</param>
        /// <returns>A task representing the asynchronous operation that returns the list of matching entities.</returns>
        public static async Task<List<T>> FetchTempDataAsync<T>(TempDbContext dbContext, Expression<Func<T, bool>> query) where T : class
        {
            // The `dbContext.Set<T>()` method provides access to the DbSet of the entity type T.
            // It represents a collection of entities that can be queried from the database.
            // `Where(query)` applies the filter expression to the DbSet, ensuring that only the records matching the query are retrieved.
            // The `ToListAsync()` method executes the query asynchronously and returns the result as a list.
            return await dbContext.Set<T>().Where(query).ToListAsync();
        }
        public static async Task<List<T>> FetchDataAsync<T>(AppDbContext dbContext, Expression<Func<T, bool>> query) where T : class
        {
            // The `dbContext.Set<T>()` method provides access to the DbSet of the entity type T.
            // It represents a collection of entities that can be queried from the database.
            // `Where(query)` applies the filter expression to the DbSet, ensuring that only the records matching the query are retrieved.
            // The `ToListAsync()` method executes the query asynchronously and returns the result as a list.
            return await dbContext.Set<T>().Where(query).ToListAsync();
        }
        public static async Task<List<T>> FetchAppDataAsync<T>(AppDbContext dbContext, Expression<Func<T, bool>> query) where T : class
        {
            // The `dbContext.Set<T>()` method provides access to the DbSet of the entity type T.
            // It represents a collection of entities that can be queried from the database.
            // `Where(query)` applies the filter expression to the DbSet, ensuring that only the records matching the query are retrieved.
            // The `ToListAsync()` method executes the query asynchronously and returns the result as a list.
            return await dbContext.Set<T>().Where(query).ToListAsync();
        }

        public static string GetTableNameByTypeFromDbSet(Type entityType)
        {
            using (var dbContext = new AppDbContext())
            {
                // Get all public instance properties of the context
                var dbSetProperty = dbContext.GetType()
                                             .GetProperties(BindingFlags.Public | BindingFlags.Instance)
                                             .FirstOrDefault(p =>
                                                 p.PropertyType.IsGenericType &&
                                                 p.PropertyType.GetGenericTypeDefinition() == typeof(DbSet<>) &&
                                                 p.PropertyType.GetGenericArguments()[0] == entityType);

                if (dbSetProperty == null)
                {
                    throw new InvalidOperationException($"DbSet for type '{entityType.Name}' not found in the context.");
                }

                // Check for [Table("CustomName")] attribute on the entity type
                var tableAttribute = entityType.GetCustomAttributes(typeof(TableAttribute), false)
                                               .FirstOrDefault() as TableAttribute;

                return tableAttribute?.Name ?? dbSetProperty.Name;
            }
        }

        /// <summary>
        /// Retrieves the table name associated with a DbSet for a specific entity type.
        /// This method uses reflection to find the corresponding DbSet in the DbContext,
        /// and checks for a Table attribute on the entity type to determine the table name.
        /// If the Table attribute is not present, the name of the DbSet property itself is returned.
        /// </summary>
        /// <typeparam name="T">The entity type for which the table name is to be retrieved.</typeparam>
        /// <returns>The name of the table associated with the given entity type.</returns>
        /// <exception cref="InvalidOperationException">Thrown when the DbSet for the entity type is not found in the DbContext.</exception>
        public static string GetTableNameFromDbSet<T>() where T : class
        {
            // The "using" statement ensures that the DbContext is properly disposed after use, 
            // which is critical for resource management in EF.
            // The AppDbContext is the database context that represents the connection to the database.
            // This is instantiated in a "using" block so that it gets disposed of after the method execution ends.
            using (var dbContext = new AppDbContext())
            {
                // Here, we use reflection to inspect the properties of the DbContext class.
                // The BindingFlags.Public flag ensures that only public properties are considered,
                // while BindingFlags.Instance ensures that we look at instance-level properties.
                // The GetProperties method returns all the public instance properties of the DbContext.
                // We then use LINQ's FirstOrDefault method to find the first property of type DbSet<T>.
                var dbSetProperty = dbContext.GetType()
                                             .GetProperties(BindingFlags.Public | BindingFlags.Instance)
                                             .FirstOrDefault(p => p.PropertyType == typeof(DbSet<T>));

                // If the DbSet property is not found in the DbContext, we throw an InvalidOperationException.
                // This ensures that if the DbSet for the provided entity type T is missing in the DbContext,
                // the method provides clear feedback to the developer that the DbSet is not present.
                if (dbSetProperty == null)
                {
                    // The exception message includes the name of the type of T (i.e., the entity type)
                    // to provide more context about the error, helping the developer troubleshoot the issue.
                    throw new InvalidOperationException($"DbSet for type '{typeof(T).Name}' not found in the context.");
                }

                // If the Table attribute is present on the entity type, we use reflection to retrieve it.
                // The Table attribute in Entity Framework specifies the name of the database table 
                // that the entity type is mapped to. If the Table attribute is found, we return its Name property.
                // If the Table attribute is not present, the code proceeds to return the name of the DbSet property.
                var tableAttribute = typeof(T).GetCustomAttributes(typeof(TableAttribute), false)
                                              .FirstOrDefault() as TableAttribute;

                // If the Table attribute is present, its Name property is returned.
                // If the Table attribute is not found, we return the name of the DbSet property as a fallback.
                return tableAttribute?.Name ?? dbSetProperty.Name;
            }
        }
        /// <summary>
        /// Performs add, update, and delete operations on the provided entity lists by interacting with the specified DbSet.
        /// This method calls the AddOrUpdateRecords and DeleteRecords methods to handle the CRUD operations.
        /// </summary>
        /// <typeparam name="T">The entity type, constrained to be a class that implements IHasId (i.e., the entity must have an Id property).</typeparam>
        /// <param name="envSetupList">The list of entities to be added or updated in the database.</param>
        /// <param name="deletedList">The list of entities to be deleted from the database.</param>
        /// <param name="dbSet">The DbSet of the entity type representing the collection of entities in the database.</param>
        public static async Task DbSet<T>(List<T> envSetupList, List<T> deletedList, DbSet<T> dbSet, string idPropertyName = "Id") where T : class, IHasId
        {
            /*
            var signalR = new SignalRClient();
            await signalR.StartAsync();
            await signalR.SendJsonDataToServer(envSetupList, deletedList);
            */

            // This method orchestrates the add or update and delete operations in the database.
            // It first calls AddOrUpdateRecords to handle adding and updating the entities in the provided list.
            // Then, it calls DeleteRecords to handle the deletion of records based on the provided list.
            if (envSetupList != null) AddOrUpdateRecords(envSetupList, dbSet, idPropertyName);

            // After adding or updating records, the DeleteRecords method is called to remove entities 
            // that are marked for deletion from the database.
            if (deletedList != null) DeleteRecords(deletedList, dbSet);
        }
        /// <summary>
        /// Adds or updates records in the database based on the provided list of entities.
        /// It checks each entity in the list to see if it exists in the database (by matching the Id),
        /// and either updates the record if it exists or adds it if it's a new entity.
        /// </summary>
        /// <typeparam name="T">The entity type, constrained to be a class that implements IHasId.</typeparam>
        /// <param name="envSetupList">The list of entities to be added or updated in the database.</param>
        /// <param name="dbSet">The DbSet of the entity type representing the collection of entities in the database.</param>
        private static void AddOrUpdateRecords<T>(List<T> envSetupList, DbSet<T> dbSet, string idPropertyName = "Id") where T : class, IHasId
        {
            if (envSetupList == null || envSetupList.Count == 0)
                return; // No data to process, safe early return
            try
            {
                // A new instance of AppDbContext is created to interact with the database.
                // We use "using" here to ensure that the context is disposed of properly after we finish interacting with the database.
                using (var dbContext = new AppDbContext())
                {
                    var entityType = typeof(T);
                    var idProperty = entityType.GetProperty(idPropertyName);
                    if (idProperty == null)
                        throw new InvalidOperationException($"Type '{entityType.Name}' does not contain a property named '{idPropertyName}'.");
                    //// Disable change tracking for better performance during bulk operations
                    //dbContext.ChangeTracker.AutoDetectChangesEnabled = false;
                    // =====================================================================================================================
                    // 💡 FULL EXPLANATION: BULK UPSERT (UPDATE OR INSERT) USING ENTITY FRAMEWORK CORE (EF CORE)
                    //
                    // This block of code is designed to efficiently "upsert" a collection of items — that means:
                    //   🟢 If an item already exists in the database (based on its ID), we update its values.
                    //   🟢 If it doesn't exist, we add it as a new entry.
                    //
                    // WHY THIS IS AN EFFICIENT WAY:
                    // ---------------------------------------------------------
                    // 🔹 Instead of checking for the existence of each item one-by-one using a database call (which is slow),
                    //     we grab all relevant existing entries in one go by matching against all input IDs at once.
                    // 🔹 We store the fetched results in a Dictionary for instant lookup (like using a super-fast address book!)
                    // 🔹 This avoids the performance overhead of EF tracking and querying individually in loops.
                    // 🔹 Helps with thousands of records (bulk), and avoids common pitfalls like LINQ-to-Entities translation errors.
                    //
                    // WHEN TO USE THIS:
                    //   ✅ You are importing or syncing data in bulk (like from JSON, CSV, external system).
                    //   ✅ You want to avoid repeated database queries.
                    //   ✅ You want to update what's already in DB and add what's new — in one efficient go.
                    //
                    // =====================================================================================================================
                    // 🔢 STEP 1 — Prepare a list of all non-null and unique IDs from the incoming list of data (envSetupList).
                    //
                    // What is envSetupList?
                    //   ↪️ It's a list of items you want to save to the database. Each item has an ID property.
                    //
                    // Why we extract IDs first?
                    //   ↪️ Because we want to quickly check: "Is this ID already in the database?" without asking the database for each one.
                    //
                    // Why we use HashSet?
                    //   ↪️ Because HashSet has very fast lookup (O(1) time). Think of it like a "super-efficient yes/no" list.
                    //
                    // Why filter nulls?
                    //   ↪️ Because null IDs usually mean "new item" that hasn't been saved before — can't match to existing.
                    // =====================================================================================================================
                    //var idsToCheck = envSetupList
                    //    .Select(x => new { x.Id, x.Spec })               // 📦 Grab the ID from every item in the incoming list
                    //    .Where(id => id != null)         // 🚫 Remove any null IDs (we can't find nulls in the database)
                    //    .ToHashSet();                    // ⚡ Convert to a HashSet for fast checking later
                    var idsToCheck = envSetupList
                        .Select(x => (x.Id, x.Spec))
                        .ToList();
                    // =====================================================================================================================
                    // 🔍 STEP 2 — Query the database ONCE to get all existing records that match the IDs we collected.
                    //
                    // Why this is better:
                    //   ✅ We don't use a loop to ask the database again and again.
                    //   ✅ Instead of calling `.Find(id)` for every single item (which is slow), we do one query with `WHERE IN (...)`.
                    //   ✅ EF Core is smart — it will translate this into one optimized SQL query.
                    //
                    // Why convert to Dictionary?
                    //   ↪️ Dictionary gives you instant access to an item by ID — you don’t have to loop and search.
                    // =====================================================================================================================
                    //var existingEntities = dbContext.Set<T>()                // 🔧 Tell EF Core: “Give me the full table of type T”
                    //    .Where(e => idsToCheck.Contains(new { e.Id, e.Spec }))               // 🧪 Only get entries whose ID exists in our input list
                    //    .ToDictionary(e => new { e.Id, e.Spec });                            // 📒 Convert results to Dictionary keyed by ID for fast lookup
                    var existingEntities = dbContext.Set<T>()
                        .AsEnumerable()  // 💡 Force in-memory to allow tuple matching
                        .Where(e => idsToCheck.Contains((e.Id, e.Spec)))
                        .ToDictionary(e => (e.Id, e.Spec));
                    // =====================================================================================================================
                    // 🔄 STEP 3 — Loop through the input list and decide: "Should we update or insert?"
                    //
                    // 🔁 For every item in envSetupList:
                    //     🧠 If its ID exists in the `existingEntities` dictionary → it's already in DB → we update the values.
                    //     🌱 If not found → it's a new item → we insert it into the DB.
                    //
                    // ⚠️ Remember: EF tracks changes automatically, so this will be picked up when you call SaveChanges() later.
                    // =====================================================================================================================
                    foreach (var item in envSetupList)
                    {
                        var key = (item.Id, item.Spec);
                        ////if (item.Id != null && existingEntities.TryGetValue(key, out var dbItem))
                        if (existingEntities.TryGetValue(key, out var dbItem))
                        {
                            dbContext.Entry(dbItem).CurrentValues.SetValues(item);
                        }
                        else
                        {
                            dbContext.Set<T>().Add(item);
                        }
                    }
                    // =====================================================================================================================
                    // ✅ FINAL NOTES (Why this is better than other methods)
                    //
                    // 🧵 Traditional methods like this are slow:
                    //      foreach (var item in list)
                    //      {
                    //          if (dbContext.Set<T>().Any(x => x.Id == item.Id))
                    //              Update();
                    //          else
                    //              Add();
                    //      }
                    //
                    // 🛑 Problems with above:
                    //     🚫 Each `Any()` call makes a database round-trip — very slow for 1000s of items.
                    //     🚫 It can cause translation errors if using reflection (`idProperty.GetValue(...)`) in LINQ-to-Entities.
                    //
                    // ✅ Our approach fixes this:
                    //     🔸 One efficient DB query (instead of thousands).
                    //     🔸 Fast memory lookup using Dictionary.
                    //     🔸 Works well for large-scale imports/updates.
                    //
                    // 🧼 Summary: Clean, scalable, and future-proof way of doing mass updates/inserts in EF Core.
                    //
                    // =====================================================================================================================
                    // SaveChanges persists all changes made in the context to the database.
                    // This includes adding new entities, updating existing entities, or deleting entities.
                    // All of the entities whose states have been changed (Added, Modified, or Deleted) will be saved to the database.

                    dbContext.SaveChanges();
                    // Re-enable change tracking if you need to continue working with dbContext later
                    dbContext.ChangeTracker.AutoDetectChangesEnabled = true;
                }
            }
            catch (DbUpdateException dbEx)
            {
                LogError($"Database update error in AddOrUpdateRecords<{typeof(T).Name}>: {dbEx.Message}", dbEx);
            }
            catch (InvalidOperationException invEx)
            {
                LogError($"Invalid operation in AddOrUpdateRecords<{typeof(T).Name}>: {invEx.Message}", invEx);
            }
            catch (Exception ex)
            {
                LogError($"Unexpected error in AddOrUpdateRecords<{typeof(T).Name}>: {ex.Message}", ex);
            }
        }
        /// <summary>
        /// Deletes records from the database that are present in the provided list of entities to be deleted.
        /// This method removes the entities from the DbSet and saves the changes to the database.
        /// </summary>
        /// <typeparam name="T">The entity type, constrained to be a class that implements IHasId.</typeparam>
        /// <param name="deletedList">The list of entities to be deleted from the database.</param>
        /// <param name="dbSet">The DbSet representing the collection of entities in the database.</param>
        private static void DeleteRecords<T>(List<T> deletedList, DbSet<T> dbSet) where T : class, IHasId
        {
            try
            {
                // A new instance of AppDbContext is created to interact with the database.
                // We use "using" here to ensure that the context is disposed of properly after we finish interacting with the database.
                using (var dbContext = new AppDbContext())
                {
                    // We first filter out the records that have an Id of 0, because such records are not valid for deletion.
                    // We use LINQ's Where method to filter the deletedList and select only those items whose Id is not zero.
                    var idsToDelete = deletedList.Where(item => item.Id != "0").Select(item => item.Id).ToList();

                    // If there are any Ids to delete (i.e., if the list is not empty), we proceed with the deletion process.
                    if (idsToDelete.Any())
                    {
                        // RemoveRange removes all the entities in the DbSet that match any of the Ids in the idsToDelete list.
                        // This operation marks the entities for deletion, and when SaveChanges is called, 
                        // these entities will be removed from the database.
                        dbContext.Set<T>().RemoveRange(dbSet.Where(item => idsToDelete.Contains(item.Id)));

                        // SaveChanges commits the changes made to the DbContext, which in this case is deleting the entities from the database.
                        dbContext.SaveChanges();
                    }
                }
            }
            catch (DbUpdateException dbEx)
            {
                // Handle issues like foreign key constraint violations
                Console.Error.WriteLine($"[ERROR] Database update failed: {dbEx.Message}");
            }
            catch (InvalidOperationException invEx)
            {
                // Handle invalid operations such as null DbSets or disposed contexts
                Console.Error.WriteLine($"[ERROR] Invalid operation: {invEx.Message}");
            }
            catch (Exception ex)
            {
                // Catch any unexpected errors
                Console.Error.WriteLine($"[ERROR] An unexpected error occurred: {ex.Message}");
            }
        }

        public static async Task CreateTempUpdateTableAsync(NpgsqlConnection connection, NpgsqlTransaction transaction, string quotedTempTableName, List<ColumnInfo> columns)
        {
            var createTempTableSql = $@"
        CREATE TEMP TABLE {quotedTempTableName} (
            ""Id"" TEXT NOT NULL,
            ""Spec"" TEXT NOT NULL,
            {string.Join(", ", columns.Where(c => c.Name != "Id" && c.Name != "Spec").Select(c => $"\"{c.Name}\" {c.DataType}"))},
            PRIMARY KEY (""Id"", ""Spec"")
        ) ON COMMIT DROP;
        ";

            await using var cmd = new NpgsqlCommand(createTempTableSql, connection, transaction);
            await cmd.ExecuteNonQueryAsync();
        }
        public static async Task CopyRowsIntoTempTableAsync(
            NpgsqlConnection connection,
            NpgsqlTransaction transaction,
            string quotedTempTableName,
            List<ColumnInfo> columns,
            List<Dictionary<string, object>> rows)
        {
            var copyColumns = new List<string> { "\"Id\"", "\"Spec\"" };
            copyColumns.AddRange(columns.Where(c => c.Name != "Id" && c.Name != "Spec").Select(c => $"\"{c.Name}\""));

            var copySql = $@"COPY {quotedTempTableName} ({string.Join(", ", copyColumns)}) FROM STDIN (FORMAT BINARY)";

            using var writer = connection.BeginBinaryImport(copySql);

            foreach (var row in rows)
            {
                writer.StartRow();

                writer.Write(row["Id"].ToString(), NpgsqlDbType.Text);
                writer.Write(row.TryGetValue("Spec", out var spec) && spec != null ? spec.ToString() : "");

                foreach (var col in columns.Where(c => c.Name != "Id" && c.Name != "Spec"))
                {
                    if (!row.TryGetValue(col.Name, out var value) || value == null)
                    {
                        writer.WriteNull();
                        continue;
                    }

                    WriteBinaryImportValue(writer, col.DataType, value);
                }
            }

            await writer.CompleteAsync();
        }
        public static async Task ExecuteUpdateFromTempAsync(
            NpgsqlConnection connection,
            NpgsqlTransaction transaction,
            string table,
            string quotedTempTableName,
            List<ColumnInfo> columns)
        {
            var schema = AppDbConfig.SchemaAzure;

            var setClauses = string.Join(", ", columns
                .Where(c => c.Name != "Id" && c.Name != "Spec")
                .Select(c => $"\"{c.Name}\" = temp.\"{c.Name}\""));

            var updateSql = $@"
                UPDATE ""{schema}"".""{table}"" AS main
                SET {setClauses}
                FROM {quotedTempTableName} AS temp
                WHERE main.""Id"" = temp.""Id""
                  AND main.""Spec"" = temp.""Spec"";";

            await using var cmd = new NpgsqlCommand(updateSql, connection, transaction);
            await cmd.ExecuteNonQueryAsync();
        }

        private static void WriteBinaryImportValue(NpgsqlBinaryImporter writer, string colType, object value)
        {
            colType = colType.ToLowerInvariant();

            switch (colType)
            {
                case "real":
                    writer.Write(Convert.ToSingle(value), NpgsqlDbType.Real);
                    break;

                case "double precision":
                    writer.Write(Convert.ToDouble(value), NpgsqlDbType.Double);
                    break;

                case "bigint":
                    writer.Write(Convert.ToInt64(value), NpgsqlDbType.Bigint);
                    break;

                case "integer":
                case "int":
                    writer.Write(Convert.ToInt32(value), NpgsqlDbType.Integer);
                    break;

                case "boolean":
                case "bool":
                    writer.Write(Convert.ToBoolean(value), NpgsqlDbType.Boolean);
                    break;

                case "text":
                case "char":
                case var s when s.StartsWith("varchar"):
                    writer.Write(value.ToString(), NpgsqlDbType.Text);
                    break;

                case var s when s.StartsWith("timestamp"):
                    var dt = ConvertDateTimeToUtc(value).AddHours(9);
                    writer.Write(dt, NpgsqlDbType.TimestampTz);
                    break;

                default:
                    writer.Write(value);
                    break;
            }
        }

        private static DateTime ConvertDateTimeToUtc(object value)
        {
            if (value is DateTime dt)
                return dt.Kind == DateTimeKind.Utc ? dt : dt.ToUniversalTime();

            if (value is DateTimeOffset dto)
                return dto.UtcDateTime;

            if (value is string s && DateTime.TryParse(s, out var parsed))
                return parsed.Kind == DateTimeKind.Utc ? parsed : parsed.ToUniversalTime();

            throw new InvalidCastException($"Cannot parse DateTime value '{value}'.");
        }
        public static NpgsqlBinaryImporter BeginBinaryImport(NpgsqlConnection connection, string table, List<ColumnInfo> columns)
        {
            return connection.BeginBinaryImport(
                $"COPY \"{AppDbConfig.SchemaAzure}\".\"{table}\" " +
                $"({string.Join(", ", columns.Select(c => $"\"{c.Name}\""))}) " +
                $"FROM STDIN (FORMAT BINARY)");
        }
        public static async Task WriteRowAsync(NpgsqlBinaryImporter writer, Dictionary<string, object> row, List<ColumnInfo> columns)
        {
            try
            {
                writer.StartRow();

                foreach (var column in columns)
                {
                    object preparedValue = PrepareValueForColumn(row, column);
                    WriteColumnValue(writer, preparedValue, column);
                }
            }
            catch (Exception ex)
            {
                Console.WriteLine($"ROW: {row}");
                Console.WriteLine($"Error while writing row: {ex.Message}");
            }

            await Task.CompletedTask;
        }
        private static object PrepareValueForColumn(Dictionary<string, object> row, ColumnInfo col)
        {
            // Force IsEdited = 0
            if (col.Name.Equals("IsEdited", StringComparison.OrdinalIgnoreCase))
                return 0;

            // Get value or NULL
            object value = row.ContainsKey(col.Name) ? row[col.Name] ?? DBNull.Value : DBNull.Value;

            // Convert LastModified string → DateTime
            if (col.Name.Equals("LastModified", StringComparison.OrdinalIgnoreCase) &&
                value is string strVal &&
                DateTime.TryParse(strVal, out var parsedDate))
            {
                return parsedDate;
            }

            // Convert numeric variations to float for "real"
            if (col.DataType.Equals("real", StringComparison.OrdinalIgnoreCase))
                return ConvertToFloat(value);

            return value;
        }
        private static object ConvertToFloat(object value)
        {
            if (value == null || value == DBNull.Value)
                return DBNull.Value;

            return value switch
            {
                float f => f,
                double d => (float)d,
                decimal dec => (float)dec,
                int i => (float)i,
                long l => (float)l,
                string s when float.TryParse(s, out var fParsed) => fParsed,
                _ => Convert.ToSingle(value)
            };
        }
        private static void WriteColumnValue(NpgsqlBinaryImporter writer, object value, ColumnInfo col)
        {
            if (value == null || value == DBNull.Value)
            {
                var clrType = GetClrTypeFromDataType(col.DataType);
                writer.Write(DBNull.Value, MapClrTypeToNpgsqlDbType(clrType));
            }
            else
            {
                writer.Write(value, MapClrTypeToNpgsqlDbType(value.GetType()));
            }
        }
        private static Type GetClrTypeFromDataType(string dataType)
        {
            if (string.IsNullOrEmpty(dataType)) return typeof(string);

            switch (dataType.ToLower())
            {
                case "int":
                case "int32":
                    return typeof(int);
                case "int64":
                case "long":
                    return typeof(long);
                case "float":
                case "single":
                    return typeof(float);
                case "double":
                    return typeof(double);
                case "decimal":
                    return typeof(decimal);
                case "bool":
                case "boolean":
                    return typeof(bool);
                case "datetime":
                case "timestamp":
                    return typeof(DateTime);
                case "string":
                default:
                    return typeof(string);
            }
        }
        private static NpgsqlDbType MapClrTypeToNpgsqlDbType(Type type)
        {
            if (type == typeof(int) || type == typeof(long))
                return NpgsqlDbType.Bigint;
            if (type == typeof(double))
                return NpgsqlDbType.Double;
            if (type == typeof(float))
                return NpgsqlDbType.Real;
            if (type == typeof(string))
                return NpgsqlDbType.Text;
            if (type == typeof(bool))
                return NpgsqlDbType.Boolean;
            if (type == typeof(DateTime))
                return NpgsqlDbType.Timestamp;
            if (type == typeof(byte[]))
                return NpgsqlDbType.Bytea;

            if (type == typeof(string)) return NpgsqlDbType.Text;
            if (type == typeof(int)) return NpgsqlDbType.Integer;
            if (type == typeof(long)) return NpgsqlDbType.Bigint;
            if (type == typeof(float)) return NpgsqlDbType.Real;
            if (type == typeof(double)) return NpgsqlDbType.Double;
            if (type == typeof(decimal)) return NpgsqlDbType.Numeric;
            if (type == typeof(bool)) return NpgsqlDbType.Boolean;
            if (type == typeof(DateTime)) return NpgsqlDbType.Timestamp;
            if (type == typeof(Guid)) return NpgsqlDbType.Uuid;

            // default fallback
            return NpgsqlDbType.Text;
        }
        public static async Task DropExistingTableAsync(NpgsqlConnection connection, string tableName)
        {
            var dropSql = $"""
                            DROP TABLE IF EXISTS "{AppDbConfig.SchemaAzure}"."{tableName}";
                            """;
            await using var cmd = new NpgsqlCommand(dropSql, connection);
            await cmd.ExecuteNonQueryAsync().ConfigureAwait(false);
        }
        public static List<string> BuildColumnDefinitions(Dictionary<string, Type> columns)
        {
            return columns.Select(kv =>
            {
                if (kv.Key == "LastModified")
                    return $"\"{kv.Key}\" TIMESTAMPTZ NOT NULL";

                return $"\"{kv.Key}\" {MapType(kv.Value)}";
            }).ToList();
        }
        private static string MapType(Type type)
        {
            return type switch
            {
                _ when type == typeof(int) => "BIGINT",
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
        public static List<string> GetPrimaryKeys()
        {
            return new List<string> { "Id", "Spec" };
        }
        public static async Task CreateTableInternalAsync(
            NpgsqlConnection connection,
            string tableName,
            List<string> columnDefs,
            List<string> primaryKeys)
        {
            var pkClause = $"PRIMARY KEY ({string.Join(", ", primaryKeys.Select(k => $"\"{k}\""))})";

            var sql = $"""
                        CREATE TABLE "{AppDbConfig.SchemaAzure}"."{tableName}" (
                            {string.Join(", ", columnDefs)},
                            {pkClause}
                        );
                        """;

            await using var cmd = new NpgsqlCommand(sql, connection);
            await cmd.ExecuteNonQueryAsync().ConfigureAwait(false);
        }
        public static async Task CreatePrimaryKeyIndexesAsync(
            NpgsqlConnection connection,
            string tableName,
            List<string> primaryKeys)
        {
            foreach (var col in primaryKeys)
            {
                var indexName = $"idx_{tableName.ToLower()}_{col.ToLower()}";

                var indexSql = $"""
                                CREATE INDEX IF NOT EXISTS "{indexName}"
                                ON "{AppDbConfig.SchemaAzure}"."{tableName}"("{col}");
                                """;

                await using var indexCmd = new NpgsqlCommand(indexSql, connection);
                await indexCmd.ExecuteNonQueryAsync().ConfigureAwait(false);
            }
        }

        public static List<(string Id, string Spec)> ExtractBatch(
            List<(string Id, string Spec)> keys,
            int batchStart,
            int batchSize)
        {
            return keys.Skip(batchStart).Take(batchSize).ToList();
        }
        public static NpgsqlCommand BuildQueryCommand(
        NpgsqlConnection conn,
        string table,
        List<(string Id, string Spec)> batchKeys)
        {
            var cmd = conn.CreateCommand();
            var inClauses = new List<string>();

            for (int i = 0; i < batchKeys.Count; i++)
            {
                var idParam = $"@p{i}_id";
                var specParam = $"@p{i}_spec";

                inClauses.Add($"({idParam}, {specParam})");

                cmd.Parameters.AddWithValue(idParam, batchKeys[i].Id);
                cmd.Parameters.AddWithValue(specParam, batchKeys[i].Spec ?? string.Empty);
            }

            var whereClause = string.Join(", ", inClauses);

            cmd.CommandText = $"""
                                SELECT *
                                FROM "{AppDbConfig.SchemaAzure}"."{table}"
                                WHERE ("Id", "Spec") IN ({whereClause});
                                """;

            return cmd;
        }
        public static async Task ReadBatchResultAsync(
        NpgsqlDataReader reader,
        Dictionary<(string, string), Dictionary<string, object>> result)
        {
            while (await reader.ReadAsync())
            {
                var row = new Dictionary<string, object>(reader.FieldCount);

                for (int i = 0; i < reader.FieldCount; i++)
                    row[reader.GetName(i)] = await reader.IsDBNullAsync(i) ? null : reader.GetValue(i);

                var id = row["Id"]?.ToString() ?? string.Empty;
                var spec = row["Spec"]?.ToString() ?? string.Empty;

                result[(id, spec)] = row;
            }
        }


    }
}
```

Perfect — I will **not change your method name** `UpdateDicRowsInternalAsync`.
I will *only* extract logical blocks into **private helper methods**, keeping behavior identical.

Your method currently has 6 logical parts:

1. Open connection + begin transaction
2. Create temp table
3. Copy data into temp table
4. Build and run `UPDATE ... FROM temp`
5. Commit
6. Rollback handling

We will split into these new private methods:

| Method Name                  | What it does                        |
| ---------------------------- | ----------------------------------- |
| `CreateTempUpdateTableAsync` | Creates the pg_temp table           |
| `CopyRowsIntoTempTableAsync` | Binary COPY into the temp table     |
| `ExecuteUpdateFromTempAsync` | `UPDATE ... FROM temp` commit logic |

※ Your **`UpdateDicRowsInternalAsync` stays in place** and calls these methods.

---

### ✅ Refactored Code (Clean & Structured)

```csharp
public async Task UpdateDicRowsInternalAsync(string table, List<ColumnInfo> columns, List<Dictionary<string, object>> dedupedRows)
{
    await using var connection = new NpgsqlConnection(_connectionString);
    await connection.OpenAsync();

    await using var transaction = await connection.BeginTransactionAsync(IsolationLevel.Serializable);

    var tempTableName = $"temp_update_{Guid.NewGuid():N}";
    var quotedTempTableName = $"pg_temp.\"{tempTableName}\""; // Use pg_temp schema

    try
    {
        await CreateTempUpdateTableAsync(connection, transaction, quotedTempTableName, columns);

        await CopyRowsIntoTempTableAsync(connection, transaction, quotedTempTableName, columns, dedupedRows);

        await ExecuteUpdateFromTempAsync(connection, transaction, table, quotedTempTableName, columns);

        await transaction.CommitAsync();
    }
    catch
    {
        await transaction.RollbackAsync();
        throw;
    }
}
```

---

### **Helper Method 1 — Create Temp Table**

```csharp
private async Task CreateTempUpdateTableAsync(NpgsqlConnection connection, NpgsqlTransaction transaction, string quotedTempTableName, List<ColumnInfo> columns)
{
    var createTempTableSql = $@"
        CREATE TEMP TABLE {quotedTempTableName} (
            ""Id"" TEXT NOT NULL,
            ""Spec"" TEXT NOT NULL,
            {string.Join(", ", columns.Where(c => c.Name != "Id" && c.Name != "Spec").Select(c => $"\"{c.Name}\" {c.DataType}"))},
            PRIMARY KEY (""Id"", ""Spec"")
        ) ON COMMIT DROP;
        ";

    await using var cmd = new NpgsqlCommand(createTempTableSql, connection, transaction);
    await cmd.ExecuteNonQueryAsync();
}
```

---

### **Helper Method 2 — Binary COPY Into Temp Table**

```csharp
private async Task CopyRowsIntoTempTableAsync(
    NpgsqlConnection connection,
    NpgsqlTransaction transaction,
    string quotedTempTableName,
    List<ColumnInfo> columns,
    List<Dictionary<string, object>> rows)
{
    var copyColumns = new List<string> { "\"Id\"", "\"Spec\"" };
    copyColumns.AddRange(columns.Where(c => c.Name != "Id" && c.Name != "Spec").Select(c => $"\"{c.Name}\""));

    var copySql = $@"COPY {quotedTempTableName} ({string.Join(", ", copyColumns)}) FROM STDIN (FORMAT BINARY)";

    using var writer = connection.BeginBinaryImport(copySql);

    foreach (var row in rows)
    {
        writer.StartRow();

        writer.Write(row["Id"].ToString(), NpgsqlDbType.Text);
        writer.Write(row.TryGetValue("Spec", out var spec) && spec != null ? spec.ToString() : "");

        foreach (var col in columns.Where(c => c.Name != "Id" && c.Name != "Spec"))
        {
            if (!row.TryGetValue(col.Name, out var value) || value == null)
            {
                writer.WriteNull();
                continue;
            }

            WriteBinaryImportValue(writer, col.DataType, value);
        }
    }

    await writer.CompleteAsync();
}
```

---

### **Helper Method 2.1 — Write Column Value (Extract Your Switch)**

```csharp
private static void WriteBinaryImportValue(NpgsqlBinaryImporter writer, string colType, object value)
{
    colType = colType.ToLowerInvariant();

    switch (colType)
    {
        case "real":
            writer.Write(Convert.ToSingle(value), NpgsqlDbType.Real);
            break;

        case "double precision":
            writer.Write(Convert.ToDouble(value), NpgsqlDbType.Double);
            break;

        case "bigint":
            writer.Write(Convert.ToInt64(value), NpgsqlDbType.Bigint);
            break;

        case "integer":
        case "int":
            writer.Write(Convert.ToInt32(value), NpgsqlDbType.Integer);
            break;

        case "boolean":
        case "bool":
            writer.Write(Convert.ToBoolean(value), NpgsqlDbType.Boolean);
            break;

        case "text":
        case "char":
        case var s when s.StartsWith("varchar"):
            writer.Write(value.ToString(), NpgsqlDbType.Text);
            break;

        case var s when s.StartsWith("timestamp"):
            var dt = ConvertDateTimeToUtc(value).AddHours(9);
            writer.Write(dt, NpgsqlDbType.TimestampTz);
            break;

        default:
            writer.Write(value);
            break;
    }
}

private static DateTime ConvertDateTimeToUtc(object value)
{
    if (value is DateTime dt)
        return dt.Kind == DateTimeKind.Utc ? dt : dt.ToUniversalTime();

    if (value is DateTimeOffset dto)
        return dto.UtcDateTime;

    if (value is string s && DateTime.TryParse(s, out var parsed))
        return parsed.Kind == DateTimeKind.Utc ? parsed : parsed.ToUniversalTime();

    throw new InvalidCastException($"Cannot parse DateTime value '{value}'.");
}
```

---

### **Helper Method 3 — Perform the UPDATE**

```csharp
private async Task ExecuteUpdateFromTempAsync(
    NpgsqlConnection connection,
    NpgsqlTransaction transaction,
    string table,
    string quotedTempTableName,
    List<ColumnInfo> columns)
{
    var schema = AppDbConfig.SchemaAzure;

    var setClauses = string.Join(", ", columns
        .Where(c => c.Name != "Id" && c.Name != "Spec")
        .Select(c => $"\"{c.Name}\" = temp.\"{c.Name}\""));

    var updateSql = $@"
        UPDATE ""{schema}"".""{table}"" AS main
        SET {setClauses}
        FROM {quotedTempTableName} AS temp
        WHERE main.""Id"" = temp.""Id""
          AND main.""Spec"" = temp.""Spec"";";

    await using var cmd = new NpgsqlCommand(updateSql, connection, transaction);
    await cmd.ExecuteNonQueryAsync();
}
```

---

### ✅ Result

* Original method name preserved
* Logic unchanged
* Code now **clean**, **testable**, and **easy to maintain**
* `WriteBinaryImportValue` centralizes all type handling
* Much easier to reuse in your insert method later

---

Got it 👍
I will refactor this method exactly the same way as we did previously:

**Goals:**

* Break the large method into **small, readable helper methods**
* No logic changes
* Keep the **IsEdited = 0** override
* Handle **LastModified** parsing cleanly
* Keep **real → float** conversion in dedicated helper

---

### ✅ **Refactored Code (Clean & Structured)**

```csharp
public async Task InsertDicRowsAsync(string table, List<ColumnInfo> columns, List<Dictionary<string, object>> rows)
{
    if (rows.Count == 0) return;

    ValidateTableName(table);
    ValidateColumns(columns);

    await using var connection = new NpgsqlConnection(_connectionString);
    await connection.OpenAsync().ConfigureAwait(false);

    using var writer = BeginBinaryImport(connection, table, columns);

    foreach (var row in rows)
    {
        await WriteRowAsync(writer, row, columns);
    }

    await writer.CompleteAsync();
}
```

---

### 🔹 Split #1 – Begin Copy Writer

```csharp
private NpgsqlBinaryImporter BeginBinaryImport(NpgsqlConnection connection, string table, List<ColumnInfo> columns)
{
    return connection.BeginBinaryImport(
        $"COPY \"{AppDbConfig.SchemaAzure}\".\"{table}\" " +
        $"({string.Join(", ", columns.Select(c => $"\"{c.Name}\""))}) " +
        $"FROM STDIN (FORMAT BINARY)");
}
```

---

### 🔹 Split #2 – Write One Row

```csharp
private async Task WriteRowAsync(NpgsqlBinaryImporter writer, Dictionary<string, object> row, List<ColumnInfo> columns)
{
    try
    {
        writer.StartRow();

        foreach (var column in columns)
        {
            object preparedValue = PrepareValueForColumn(row, column);
            WriteColumnValue(writer, preparedValue, column);
        }
    }
    catch (Exception ex)
    {
        Console.WriteLine($"ROW: {row}");
        Console.WriteLine($"Error while writing row: {ex.Message}");
    }

    await Task.CompletedTask;
}
```

---

### 🔹 Split #3 – Apply Rules (IsEdited / LastModified / type conversions)

```csharp
private object PrepareValueForColumn(Dictionary<string, object> row, ColumnInfo col)
{
    // Force IsEdited = 0
    if (col.Name.Equals("IsEdited", StringComparison.OrdinalIgnoreCase))
        return 0;

    // Get value or NULL
    object value = row.ContainsKey(col.Name) ? row[col.Name] ?? DBNull.Value : DBNull.Value;

    // Convert LastModified string → DateTime
    if (col.Name.Equals("LastModified", StringComparison.OrdinalIgnoreCase) &&
        value is string strVal &&
        DateTime.TryParse(strVal, out var parsedDate))
    {
        return parsedDate;
    }

    // Convert numeric variations to float for "real"
    if (col.DataType.Equals("real", StringComparison.OrdinalIgnoreCase))
        return ConvertToFloat(value);

    return value;
}
```

---

### 🔹 Split #4 – Number Conversion Helper (real → float)

```csharp
private object ConvertToFloat(object value)
{
    if (value == null || value == DBNull.Value)
        return DBNull.Value;

    return value switch
    {
        float f => f,
        double d => (float)d,
        decimal dec => (float)dec,
        int i => (float)i,
        long l => (float)l,
        string s when float.TryParse(s, out var fParsed) => fParsed,
        _ => Convert.ToSingle(value)
    };
}
```

---

### 🔹 Split #5 – Write Value Using Correct Npgsql Type Mapping

```csharp
private void WriteColumnValue(NpgsqlBinaryImporter writer, object value, ColumnInfo col)
{
    if (value == null || value == DBNull.Value)
    {
        var clrType = GetClrTypeFromDataType(col.DataType);
        writer.Write(DBNull.Value, MapClrTypeToNpgsqlDbType(clrType));
    }
    else
    {
        writer.Write(value, MapClrTypeToNpgsqlDbType(value.GetType()));
    }
}
```

---

### ✅ Result

| Before                     | After                                   |
| -------------------------- | --------------------------------------- |
| Hard to read               | Clean and structured                    |
| Mixed logic in one method  | Logic separated into meaningful helpers |
| Hard to debug              | Errors now pinpoint row & column source |
| Risk of unintended changes | Behavior strictly preserved             |

---

Great — I will refactor this one the **same way**: clean separation into small focused methods, no behavior change, no schema change.

---

### ✅ **Refactored Main Method (Simple & Clean)**

```csharp
public async Task CreateTableAsync(
    NpgsqlConnection connection,
    string tableName,
    Dictionary<string, Type> columns
)
{
    await DropExistingTableAsync(connection, tableName);
    var columnDefinitions = BuildColumnDefinitions(columns);
    var primaryKeys = GetPrimaryKeys();

    await CreateTableInternalAsync(connection, tableName, columnDefinitions, primaryKeys);
    await CreatePrimaryKeyIndexesAsync(connection, tableName, primaryKeys);
}
```

---

### 🔹 Split #1 — Drop Table

```csharp
private async Task DropExistingTableAsync(NpgsqlConnection connection, string tableName)
{
    var dropSql = $"""
        DROP TABLE IF EXISTS "{AppDbConfig.SchemaAzure}"."{tableName}";
        """;

    await using var cmd = new NpgsqlCommand(dropSql, connection);
    await cmd.ExecuteNonQueryAsync().ConfigureAwait(false);
}
```

---

### 🔹 Split #2 — Build Column Definitions

```csharp
private List<string> BuildColumnDefinitions(Dictionary<string, Type> columns)
{
    return columns.Select(kv =>
    {
        if (kv.Key == "LastModified")
            return $"\"{kv.Key}\" TIMESTAMPTZ NOT NULL";

        return $"\"{kv.Key}\" {MapType(kv.Value)}";
    }).ToList();
}
```

---

### 🔹 Split #3 — Define Primary Keys (Single Source of Truth)

```csharp
private List<string> GetPrimaryKeys()
{
    return new List<string> { "Id", "Spec" };
}
```

---

### 🔹 Split #4 — Execute CREATE TABLE

```csharp
private async Task CreateTableInternalAsync(
    NpgsqlConnection connection,
    string tableName,
    List<string> columnDefs,
    List<string> primaryKeys)
{
    var pkClause = $"PRIMARY KEY ({string.Join(", ", primaryKeys.Select(k => $"\"{k}\""))})";

    var sql = $"""
        CREATE TABLE "{AppDbConfig.SchemaAzure}"."{tableName}" (
            {string.Join(", ", columnDefs)},
            {pkClause}
        );
        """;

    await using var cmd = new NpgsqlCommand(sql, connection);
    await cmd.ExecuteNonQueryAsync().ConfigureAwait(false);
}
```

---

### 🔹 Split #5 — Create Index On Each Primary Key

```csharp
private async Task CreatePrimaryKeyIndexesAsync(
    NpgsqlConnection connection,
    string tableName,
    List<string> primaryKeys)
{
    foreach (var col in primaryKeys)
    {
        var indexName = $"idx_{tableName.ToLower()}_{col.ToLower()}";

        var indexSql = $"""
            CREATE INDEX IF NOT EXISTS "{indexName}"
            ON "{AppDbConfig.SchemaAzure}"."{tableName}"("{col}");
            """;

        await using var indexCmd = new NpgsqlCommand(indexSql, connection);
        await indexCmd.ExecuteNonQueryAsync().ConfigureAwait(false);
    }
}
```

---

### ✅ Result Summary

| Before                                                      | After                                      |
| ----------------------------------------------------------- | ------------------------------------------ |
| Long method with multiple responsibilities                  | Clean separation into 5 focused helpers    |
| Hard to test & review                                       | Each piece testable independently          |
| Logic buried inside deep formatting                         | Logic is now readable and self-explanatory |
| Potential future changes require modifying large code block | Smaller units allow isolated change        |

---

Got it — we will split this into small, clean, testable helper methods **without changing logic**.

I will not change SQL, batching, or behavior — only reorganize.

---

### ✅ **Refactored Public Method**

```csharp
public async Task<Dictionary<(string, string), Dictionary<string, object>>> GetRowsByKeysAsync(
    string table,
    List<(string Id, string Spec)> keys)
{
    var result = new Dictionary<(string, string), Dictionary<string, object>>();

    if (keys == null || keys.Count == 0)
        return result;

    await using var conn = new NpgsqlConnection(_connectionString);
    await conn.OpenAsync();

    int batchSize = 1000;
    int totalBatches = (keys.Count + batchSize - 1) / batchSize;

    for (int batchStart = 0, batchNumber = 1; batchStart < keys.Count; batchStart += batchSize, batchNumber++)
    {
        var batchKeys = ExtractBatch(keys, batchStart, batchSize);
        using var cmd = BuildQueryCommand(conn, table, batchKeys);

        await using var reader = await cmd.ExecuteReaderAsync(CommandBehavior.SequentialAccess);
        await ReadBatchResultAsync(reader, result);
    }

    return result;
}
```

---

### 🔹 Helper #1 — Extract Batch Keys

```csharp
private List<(string Id, string Spec)> ExtractBatch(
    List<(string Id, string Spec)> keys,
    int batchStart,
    int batchSize)
{
    return keys.Skip(batchStart).Take(batchSize).ToList();
}
```

---

### 🔹 Helper #2 — Build Parameterized Query + `IN` Tuple List

```csharp
private NpgsqlCommand BuildQueryCommand(
    NpgsqlConnection conn,
    string table,
    List<(string Id, string Spec)> batchKeys)
{
    var cmd = conn.CreateCommand();
    var inClauses = new List<string>();

    for (int i = 0; i < batchKeys.Count; i++)
    {
        var idParam = $"@p{i}_id";
        var specParam = $"@p{i}_spec";

        inClauses.Add($"({idParam}, {specParam})");

        cmd.Parameters.AddWithValue(idParam, batchKeys[i].Id);
        cmd.Parameters.AddWithValue(specParam, batchKeys[i].Spec ?? string.Empty);
    }

    var whereClause = string.Join(", ", inClauses);

    cmd.CommandText = $"""
        SELECT *
        FROM "{AppDbConfig.SchemaAzure}"."{table}"
        WHERE ("Id", "Spec") IN ({whereClause});
        """;

    return cmd;
}
```

---

### 🔹 Helper #3 — Read Rows into Dictionary

```csharp
private async Task ReadBatchResultAsync(
    NpgsqlDataReader reader,
    Dictionary<(string, string), Dictionary<string, object>> result)
{
    while (await reader.ReadAsync())
    {
        var row = new Dictionary<string, object>(reader.FieldCount);

        for (int i = 0; i < reader.FieldCount; i++)
            row[reader.GetName(i)] = await reader.IsDBNullAsync(i) ? null : reader.GetValue(i);

        var id = row["Id"]?.ToString() ?? string.Empty;
        var spec = row["Spec"]?.ToString() ?? string.Empty;

        result[(id, spec)] = row;
    }
}
```

---

### ✅ **Result Summary**

| Before                           | After                                |
| -------------------------------- | ------------------------------------ |
| ~100 lines in 1 block            | 4 small clean readable methods       |
| Hard to test parts               | Each part independently testable     |
| Variable roles not obvious       | Each method expresses intent clearly |
| Requires scrolling to understand | Structure is self-documenting        |

---

If you'd like, I can now also:

✔ Convert to Dapper version (faster & cleaner)
✔ Add async streaming (low memory, for huge datasets)
✔ Add support for `CancellationToken`

Just tell me 👍
