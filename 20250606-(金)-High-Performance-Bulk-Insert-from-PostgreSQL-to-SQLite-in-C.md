## 📝 Problem : Slow INSERT with Huge data

The existing synchronization logic between PostgreSQL and SQLite databases uses row-by-row `INSERT` and `UPDATE` operations. This approach leads to significant performance bottlenecks when handling large datasets (e.g., millions of rows). Each row requires a separate command execution, which is slow and inefficient.

**Current Code:**

```csharp
public void InsertRow(string table, List<ColumnInfo> columns, Dictionary<string, object> rowData, int isEdited)
{
    using var conn = GetConnection();
    var sql = BuildInsertSql(table, columns);
    using var cmd = CreateInsertCommand(conn, sql, columns, rowData);

    if (table != "CadTable")
    {
        LogParameters(cmd); // remove in production
    }
    cmd.ExecuteNonQuery();
}

public static void PullUpdatesFromPostgres(
    string table,
    List<ColumnInfo> columns,
    IEnumerable<Dictionary<string, object>> pgRows,
    SqliteReaderHelper sqliteReader)
{
    foreach (var pgRow in pgRows)
    {
        var id = Convert.ToInt64(pgRow["Id"]);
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
```

---

## ✅ SOLUTION:

Replace `InsertRow(...)` calls inside `PullUpdatesFromPostgres(...)` with a **batch copy uploader** method using `COPY BINARY`.

---

## 🔁 Step 1: Modify `PullUpdatesFromPostgres` to Collect Rows

Instead of inserting row-by-row, collect them first:

```csharp
public static void PullUpdatesFromPostgres(
    string table,
    List<ColumnInfo> columns,
    IEnumerable<Dictionary<string, object>> pgRows,
    SqliteReaderHelper sqliteReader)
{
    var insertBatch = new List<Dictionary<string, object>>();

    foreach (var pgRow in pgRows)
    {
        var id = Convert.ToInt64(pgRow["Id"]);
        var localRow = sqliteReader.GetRowById(table, id);

        if (localRow == null)
        {
            insertBatch.Add(pgRow);
        }
        else if (IsPostgresNewer(pgRow, localRow))
        {
            sqliteReader.UpdateRow(table, columns, pgRow);
        }
    }

    if (insertBatch.Any())
    {
        var pgConnStr = Postgres.GetPostgresConnectionString();
        var uploader = new PostgresUploader(pgConnStr);
        uploader.InsertDicRowsAsync(table, columns, insertBatch).Wait(); // or `await` if async
    }
}
```

---

## 🆕 Step 2: Create `InsertDicRowsAsync` Method with Binary COPY

```csharp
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
                object value = row.ContainsKey(col.Name) ? row[col.Name] ?? DBNull.Value : DBNull.Value;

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
```

---

### ✅ Summary

This upgrade replaces slow per-row `INSERT` operations with **PostgreSQL's high-speed Binary COPY protocol** using the `Npgsql` driver. By batching and streaming data in binary format directly to PostgreSQL, this approach drastically reduces I/O overhead and accelerates the data synchronization process between PostgreSQL and SQLite — especially for datasets with **millions of rows**.

---

### 🔧 Key Improvements

| Feature                   | Before                      | After                            |
| ------------------------- | --------------------------- | -------------------------------- |
| Insert method             | `ExecuteNonQuery()` per row | `COPY BINARY` bulk stream        |
| Data flow                 | Row-by-row                  | Batched insert in binary mode    |
| Performance with 10M rows | ❌ Extremely slow            | ✅ High-speed, seconds to minutes |
| Code modularity           | Mixed logic                 | Dedicated uploader class         |

---

### 🧠 Why Binary COPY?

* `COPY` avoids parsing SQL per row.
* Binary format reduces CPU + memory cost.
* Npgsql streams data directly into PostgreSQL’s internal buffers.


---

## ✅ Bonus: Optional Batching Logic

If needed, wrap batches for massive data:

```csharp
const int batchSize = 100_000;
for (int i = 0; i < insertBatch.Count; i += batchSize)
{
    var batch = insertBatch.Skip(i).Take(batchSize).ToList();
    await uploader.InsertDicRowsAsync(table, columns, batch);
}
```

---
