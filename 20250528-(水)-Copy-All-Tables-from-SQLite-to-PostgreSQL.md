## ✅ Step 1: Install Required NuGet Packages

Install these via NuGet Package Manager:

```bash
Install-Package Microsoft.Data.Sqlite
Install-Package Npgsql
```

---

## ✅ Step 2: Configuration Helper (AppDbConfig.cs)

```csharp
public static class AppDbConfig
{
    public static string DbDirectory => @"C:\Your\Path"; // Example path
    public static string DbName => "yourdatabase.sqlite";

    public static string PostgresConnectionString =>
        "Host=localhost;Port=5432;Database=yourdb;Username=youruser;Password=yourpassword";
}
```

---

## ✅ Step 3: SqliteReaderHelper.cs

```csharp
using Microsoft.Data.Sqlite;
using System.Data;

public class SqliteReaderHelper
{
    private readonly string _dbPath;

    public SqliteReaderHelper(string dbPath)
    {
        _dbPath = dbPath;
    }

    public List<string> GetAllTableNames()
    {
        using var conn = new SqliteConnection($"Data Source={_dbPath}");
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

    public Dictionary<string, Type> GetColumnTypes(string tableName)
    {
        using var conn = new SqliteConnection($"Data Source={_dbPath}");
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

    public List<Dictionary<string, object>> ReadTable(string tableName)
    {
        using var conn = new SqliteConnection($"Data Source={_dbPath}");
        conn.Open();

        var cmd = conn.CreateCommand();
        cmd.CommandText = $"SELECT * FROM [{tableName}];";

        using var reader = cmd.ExecuteReader();
        var rows = new List<Dictionary<string, object>>();

        while (reader.Read())
        {
            var row = new Dictionary<string, object>();
            for (int i = 0; i < reader.FieldCount; i++)
            {
                row[reader.GetName(i)] = reader.IsDBNull(i) ? null : reader.GetValue(i);
            }
            rows.Add(row);
        }

        return rows;
    }
}
```

---

## ✅ Step 4: PostgresUploader.cs

```csharp
using Npgsql;

public class PostgresUploader
{
    private readonly string _connectionString;

    public PostgresUploader(string connectionString)
    {
        _connectionString = connectionString;
    }
    // Overwrite the row with same id
    public async Task UploadTableAsync(string tableName, Dictionary<string, Type> columns, List<Dictionary<string, object>> rows)
    {
        string schemaName = "fw_cad";

        using var conn = new NpgsqlConnection(_connectionString);
        await conn.OpenAsync();

        // Create schema if it doesn't exist
        string createSchemaSql = $"CREATE SCHEMA IF NOT EXISTS \"{schemaName}\";";
        using (var schemaCmd = new NpgsqlCommand(createSchemaSql, conn))
        {
            await schemaCmd.ExecuteNonQueryAsync();
        }

        // Always DROP TABLE FIRST to ensure schema is recreated cleanly
        string dropTableSql = $"DROP TABLE IF EXISTS \"{schemaName}\".\"{tableName}\" CASCADE;";
        using (var dropCmd = new NpgsqlCommand(dropTableSql, conn))
        {
            await dropCmd.ExecuteNonQueryAsync();
        }

        // Create table with PRIMARY KEY on "id" if "id" exists
        var columnDefs = string.Join(", ", columns.Select(kv =>
            kv.Key == "Id"
                ? $"\"{kv.Key}\" {MapType(kv.Value)} PRIMARY KEY"
                : $"\"{kv.Key}\" {MapType(kv.Value)}"));

        var createSql = $"CREATE TABLE \"{schemaName}\".\"{tableName}\" ({columnDefs});";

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
                INSERT INTO ""{schemaName}"".""{tableName}"" ({colNames})
                VALUES ({paramNames})
                ON CONFLICT (""{conflictColumn}"")
                DO UPDATE SET {updateSet};";
                                }
                                else
                                {
                                     insertSql = $@"
                INSERT INTO ""{schemaName}"".""{tableName}"" ({colNames})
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

    // No Overwrite just add to new rows
    public async Task UploadTableAsync(string tableName, Dictionary<string, Type> columns, List<Dictionary<string, object>> rows)
    {
        using var conn = new NpgsqlConnection(_connectionString);
        await conn.OpenAsync();

        var columnDefs = string.Join(", ", columns.Select(kv => $"\"{kv.Key}\" {MapType(kv.Value)}"));
        var createSql = $"CREATE TABLE IF NOT EXISTS \"{tableName}\" ({columnDefs});";

        using (var cmd = new NpgsqlCommand(createSql, conn))
        {
            await cmd.ExecuteNonQueryAsync();
        }

        foreach (var row in rows)
        {
            var colNames = string.Join(", ", row.Keys.Select(k => $"\"{k}\""));
            var paramNames = string.Join(", ", row.Keys.Select(k => $"@{k}"));
            var insertSql = $"INSERT INTO \"{tableName}\" ({colNames}) VALUES ({paramNames});";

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
```

---

## ✅ Step 5: Your Upload Button Method (MainWindow\.xaml.cs or similar)

```csharp
private async Task OnApplyAsync()
{
    try
    {
        string sqlitePath = Path.Combine(AppDbConfig.DbDirectory, AppDbConfig.DbName);
        string postgresConnStr = AppDbConfig.PostgresConnectionString;

        var sqliteReader = new SqliteReaderHelper(sqlitePath);
        var pgUploader = new PostgresUploader(postgresConnStr);

        var tables = sqliteReader.GetAllTableNames();

        foreach (var table in tables)
        {
            var rows = sqliteReader.ReadTable(table);
            var columns = sqliteReader.GetColumnTypes(table);
            await pgUploader.UploadTableAsync(table, columns, rows);
        }

        MessageBox.Show("Data uploaded to PostgreSQL successfully.");
    }
    catch (Exception ex)
    {
        MessageBox.Show($"Error uploading data: {ex.Message}");
    }
}
```

---

## ✅ Connect to Azure PostgreSQL

If you're testing locally, use `localhost` or `127.0.0.1`. When you move to **Azure**, just update:

```csharp
"Host=your-postgres-db.postgres.database.azure.com;Port=5432;Database=yourdb;Username=youruser@your-postgres-db;Password=yourpassword;Ssl Mode=Require"
```

---

