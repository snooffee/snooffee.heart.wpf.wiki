
### Context

Improving PostgreSQL table creation and data handling for a table migrated from SQLite. The key goals were:

* Properly handling the `LastModified` timestamp column to reflect **local PC time**.
* Avoiding errors from duplicate columns during table creation.
* Using a **composite primary key** `(Id, Spec)` instead of a single-column key.

---

### 1. Composite Primary Key `(Id, Spec)`

* Changed the primary key from a single `"Id"` to a composite key consisting of `"Id"` and `"Spec"`.
* This was necessary to uniquely identify records where `"Id"` alone was insufficient.
* Also created indexes on both `"Id"` and `"Spec"` for performance optimization.

**Code snippet:**

```csharp
List<string> primaryKeys = new List<string> { "Id", "Spec" };

var pkClause = $"PRIMARY KEY ({string.Join(", ", primaryKeys.Select(k => $"\"{k}\""))})";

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
```

This composite key definition ensures uniqueness on the combination of `"Id"` and `"Spec"` columns, important for data integrity in your domain.

---

### 2. Avoiding Duplicate `LastModified` Column Error

* The SQLite source table already included a `LastModified` column without timestamp semantics.
* During table creation, adding `"LastModified" TIMESTAMPTZ NOT NULL DEFAULT now()` caused a duplicate column error because it was already in the column list from SQLite.
* Solution: **Do not add `LastModified` twice.** Either:

  * Remove the `LastModified` entry from the columns dictionary before table creation, or
  * Modify the column definition in the existing dictionary to use the correct PostgreSQL type (`TIMESTAMPTZ`).

---

### 3. Proper Handling of `LastModified` Timestamp

* PostgreSQL's `TIMESTAMPTZ` stores timestamps in UTC internally, converting input/output based on client timezone.
* The default clause `DEFAULT now()` inserts UTC server time, not local PC time.
* To store the **local PC time**, it is best to:

  * Remove `DEFAULT now()` from the column definition.
  * Pass the local time explicitly during insert/update, using `DateTime.Now` in C#.

**Example column definition:**

```csharp
var columnDefs = columns.Select(kv =>
{
    if (kv.Key == "LastModified")
        return $"\"{kv.Key}\" TIMESTAMPTZ NOT NULL";  // no default clause

    return $"\"{kv.Key}\" {MapType(kv.Value)}";
}).ToList();
```

**Insert/Update example:**

```csharp
command.Parameters.AddWithValue("LastModified", DateTime.Now);
```

---

### 4. Timezone Considerations

* PostgreSQL stores all `TIMESTAMPTZ` timestamps in UTC but presents them according to the connection/session timezone.
* When local time is passed from C#, PostgreSQL converts it to UTC internally.
* To avoid confusion, ensure the PostgreSQL session timezone matches your expected timezone, or always handle timezone conversion explicitly in your application.

---

### Summary Table

| Topic                        | Action Taken                                      | Benefit/Reason                               |
| ---------------------------- | ------------------------------------------------- | -------------------------------------------- |
| Composite Key                | Primary key set to `(Id, Spec)`                   | Enforce uniqueness on combined columns       |
| Duplicate Column Error       | Avoid adding `LastModified` column twice          | Prevent table creation errors                |
| `LastModified` Timestamp     | Defined as `TIMESTAMPTZ NOT NULL` without default | Prevent automatic UTC time insertion         |
| Insert/Update Timestamp      | Pass `DateTime.Now` explicitly from C#            | Store local PC time accurately               |
| PostgreSQL Timezone Handling | Understand `TIMESTAMPTZ` behavior and session TZ  | Ensure consistent time storage and retrieval |

---

