## ✅ **Transaction Usage in Your Code**

### ✔ **Begin Transaction**

```csharp
await using var transaction = await connection.BeginTransactionAsync();
```

→ ✅ You begin a transaction early in the method.

---

### ✔ **Temp Table Creation**

```csharp
await using (var createCmd = new NpgsqlCommand(createTempTableSql, connection, transaction))
```

→ ✅ Temp table creation **inside the transaction**.

---

### ✔ **Binary Import**

```csharp
using (var writer = connection.BeginBinaryImport(copySql))
```

→ ✅ COPY to temp table within the same transaction scope.

---

### ✔ **Update Execution**

```csharp
await using (var updateCmd = new NpgsqlCommand(updateSql, connection, transaction))
```

→ ✅ Your `UPDATE` uses the **transaction** as expected.

---

### ✔ **Commit & Rollback**

```csharp
await transaction.CommitAsync();
// or
await transaction.RollbackAsync();
```

→ ✅ Correct commit/rollback handling.

---

## ❗ What You *Don’t* Have Yet (Optional Improvements)

| Feature                             | Current? | Suggestion                                           |
| ----------------------------------- | -------- | ---------------------------------------------------- |
| **Isolation Level**                 | ❌        | *Add `IsolationLevel.Serializable` if needed*        |
| **Row-level Lock (`FOR UPDATE`)**   | ❌        | *Can be added if you also SELECT rows before UPDATE* |
| **Retry on Serialization Failures** | ❌        | *Recommended if using `Serializable` isolation*      |

---

### ✅ **To Add `SERIALIZABLE` Isolation (if you want it):**

```csharp
await using var transaction = await connection.BeginTransactionAsync(System.Data.IsolationLevel.Serializable);
```

---

### ✅ **To Add Retry Logic for Serialization Failures (Recommended with `Serializable`):**

```csharp
const int maxRetries = 3;
for (int attempt = 1; attempt <= maxRetries; attempt++)
{
    try
    {
        await UpdateDicRowsInternalAsync(); // move your existing logic here into a private method
        break; // success
    }
    catch (PostgresException ex) when (ex.SqlState == "40001" && attempt < maxRetries)
    {
        // Serialization failure → retry
        continue;
    }
}
```

Want help splitting your method and adding retry logic? Just say the word.

---

## ⚙ **Summary**:

| ✅ Feature              | Status            |
| ---------------------- | ----------------- |
| Transaction            | **Implemented** ✔ |
| Row-Level Lock         | ❌ Optional        |
| SERIALIZABLE Isolation | ❌ Optional        |
| Retry Logic            | ❌ Recommended     |

Your **transaction** use is **already correct and robust for standard usage**.

If you **expect multiple concurrent WPFs updating the same rows**, I **recommend adding**:

1. **Serializable Isolation Level**
2. **Retry Logic for Serialization Failures**

---


1. **`SERIALIZABLE` isolation**
2. **`maxRetries = 3`**
3. **`UpdateDicRowsInternalAsync()`** moved to private
4. **Proper retry on serialization failure (SQLSTATE 40001)**

---

### ✅ **Complete Code:**

```csharp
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
        .GroupBy(r => (Id: Convert.ToInt64(r["Id"]), Spec: r.ContainsKey("Spec") ? r["Spec"]?.ToString() ?? "" : ""))
        .Select(g => g.Last())
        .ToList();

    const int maxRetries = 3;

    for (int attempt = 1; attempt <= maxRetries; attempt++)
    {
        try
        {
            await UpdateDicRowsInternalAsync(table, columns, dedupedRows);
            break; // ✅ Success → exit retry loop
        }
        catch (PostgresException ex) when (ex.SqlState == "40001" && attempt < maxRetries)
        {
            // ❗ Serialization failure → retry
            Console.WriteLine($"Serialization failure. Retrying {attempt}/{maxRetries}...");
            continue;
        }
    }
}

private async Task UpdateDicRowsInternalAsync(string table, List<ColumnInfo> columns, List<Dictionary<string, object>> dedupedRows)
{
    await using var connection = new NpgsqlConnection(_connectionString);
    await connection.OpenAsync();

    await using var transaction = await connection.BeginTransactionAsync(System.Data.IsolationLevel.Serializable);

    var tempTableName = $"temp_update_{Guid.NewGuid():N}";
    var quotedTempTableName = $"pg_temp.\"{tempTableName}\"";  // Use pg_temp schema

    try
    {
        // Create temp table with composite primary key (Id, Spec)
        var createTempTableSql = $@"
        CREATE TEMP TABLE {quotedTempTableName} (
            ""Id"" BIGINT NOT NULL,
            ""Spec"" TEXT NOT NULL,
            {string.Join(", ", columns.Where(c => c.Name != "Id" && c.Name != "Spec").Select(c => $"\"{c.Name}\" {c.DataType}"))},
            PRIMARY KEY (""Id"", ""Spec"")
        ) ON COMMIT DROP;
        ";

        await using (var createCmd = new NpgsqlCommand(createTempTableSql, connection, transaction))
            await createCmd.ExecuteNonQueryAsync();

        // COPY INTO TEMP TABLE
        var copyColumns = new List<string> { "\"Id\"", "\"Spec\"" };
        copyColumns.AddRange(columns.Where(c => c.Name != "Id" && c.Name != "Spec").Select(c => $"\"{c.Name}\""));

        var copySql = $@"COPY {quotedTempTableName} ({string.Join(", ", copyColumns)}) FROM STDIN (FORMAT BINARY)";
        using (var writer = connection.BeginBinaryImport(copySql))
        {
            foreach (var row in dedupedRows)
            {
                writer.StartRow();

                // Write Id
                writer.Write(Convert.ToInt64(row["Id"]), NpgsqlTypes.NpgsqlDbType.Bigint);

                // Write Spec
                if (!row.TryGetValue("Spec", out var specValue) || specValue == null)
                    writer.Write("");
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
                                writer.Write(Convert.ToSingle(value), NpgsqlTypes.NpgsqlDbType.Real);
                                break;

                            case "double precision":
                                writer.Write(Convert.ToDouble(value), NpgsqlTypes.NpgsqlDbType.Double);
                                break;

                            case "bigint":
                                writer.Write(Convert.ToInt64(value), NpgsqlTypes.NpgsqlDbType.Bigint);
                                break;

                            case "integer":
                            case "int":
                                writer.Write(Convert.ToInt32(value), NpgsqlTypes.NpgsqlDbType.Integer);
                                break;

                            case "boolean":
                            case "bool":
                                writer.Write(Convert.ToBoolean(value), NpgsqlTypes.NpgsqlDbType.Boolean);
                                break;

                            case "text":
                            case "char":
                            case var s when s.StartsWith("varchar"):
                                writer.Write(value.ToString());
                                break;

                            case var s when s.StartsWith("timestamp"):
                                DateTime dt;
                                if (value is DateTime dtVal)
                                    dt = dtVal.Kind == DateTimeKind.Utc ? dtVal : dtVal.ToUniversalTime();
                                else if (value is DateTimeOffset dto)
                                    dt = dto.UtcDateTime;
                                else if (value is string strVal && DateTime.TryParse(strVal, out var dtParsed))
                                    dt = dtParsed.ToUniversalTime();
                                else
                                    throw new InvalidCastException($"Cannot parse '{column.Name}' as DateTime.");
                                writer.Write(dt, NpgsqlTypes.NpgsqlDbType.TimestampTz);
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

## 🔎 **Summary of Additions**

| Feature                    | ✅ Status                                       |
| -------------------------- | ---------------------------------------------- |
| **Retries (3 attempts)**   | ✔ Added                                        |
| **Serializable Isolation** | ✔ Added                                        |
| **Logic separation**       | ✔ Used `InternalAsync()` for clean retry logic |

