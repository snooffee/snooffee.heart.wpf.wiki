# Timestamp Handling Strategy (JST, UTC, PostgreSQL)

## Overview

This project requires that **all timestamps stored in PostgreSQL are in UTC**, **but adjusted manually by +9 hours to align with Japan Standard Time (JST)**.

This document describes the policy and rationale for handling timestamp values during **INSERT** and **UPDATE** operations, and how to handle **READ** operations correspondingly.

---

## Why +9 Hours?

- PostgreSQL `timestamp with time zone` **stores all data in UTC internally**.
- **We add +9 hours when writing**, because the *source times* are in **JST**, and we want to store them **as if they were UTC** for consistency.
- ⚠️ **This means** that when *reading* data later, **we must subtract 9 hours** to recover the actual **JST** local time.

---

## INSERT Handling ✅

- New timestamps inserted into the database **add 9 hours to match JST** before writing to the `timestamp with time zone` column.
- Example:
  ```csharp
  var utcTime = localJstTime.ToUniversalTime().AddHours(9);


* Result: Time written to PostgreSQL **appears** as UTC but represents **JST** time.

---

## UPDATE Handling ✅

* For UPDATE operations (e.g., `UpdateDicRowsInternalAsync`), **we also manually add +9 hours** before writing to PostgreSQL.
* Example implementation (in COPY BINARY write):

  ```csharp
  case var s when s.StartsWith("timestamp"):
      DateTime dt;

      if (value is DateTime dtVal)
          dt = dtVal.Kind == DateTimeKind.Utc
              ? dtVal
              : dtVal.ToUniversalTime();
      else if (value is DateTimeOffset dto)
          dt = dto.UtcDateTime;
      else if (value is string strVal && DateTime.TryParse(strVal, out var dtParsed))
          dt = dtParsed.Kind == DateTimeKind.Utc
              ? dtParsed
              : dtParsed.ToUniversalTime();
      else
          throw new InvalidCastException($"Cannot parse '{column.Name}' as DateTime.'");

      dt = dt.AddHours(9); // JST Adjustment
      writer.Write(dt, NpgsqlDbType.TimestampTz);
      break;
  ```

---

## READ Handling ❗

* **IMPORTANT**: Any timestamps **read from PostgreSQL** must **subtract 9 hours** to get the actual **JST** local time.
* Example:

  ```csharp
  var utcFromDb = reader.GetDateTime(ordinal);
  var jstTime = utcFromDb.AddHours(-9);
  ```

---

## Why not use automatic time zone handling?

* PostgreSQL `timestamp with time zone` does *not* store timezone labels—just UTC with conversion at the driver/client layer.
* Using explicit **+9** offsets ensures consistency between `INSERT` and `UPDATE`, avoiding ambiguity.
* ✅ **This is a controlled manual adjustment by design.**

---

## Example Flow Summary

| Operation | Input Time               | Processing                | Stored Value (UTC) | Meaning (JST)      |
| --------- | ------------------------ | ------------------------- | ------------------ | ------------------ |
| INSERT    | `2025-06-16 10:00` (JST) | `.ToUniversalTime() + 9h` | `2025-06-16 19:00` | `2025-06-16 10:00` |
| UPDATE    | `2025-06-16 10:00` (JST) | `.ToUniversalTime() + 9h` | `2025-06-16 19:00` | `2025-06-16 10:00` |
| READ      | `2025-06-16 19:00`       | `.AddHours(-9)`           | `2025-06-16 19:00` | `2025-06-16 10:00` |

---

## ⚠️ Future Recommendation

* Ideally: Normalize to **pure UTC** at insertion, and only adjust on the display layer.
* Current design is deliberate **to maintain consistency** with legacy behavior or specific application logic.

```

---

# Timestamp Handling & Insert Mechanism in PostgreSQL Tables

## Overview

This document explains the setup for handling `TIMESTAMP` and `TIMESTAMPTZ` types in PostgreSQL and details why **the insert works without issues** when using the provided `InsertDicRowsAsync()` implementation. Additionally, it clarifies how the `LastModified` column is treated in the context of data import.

---

## ✅ Why Does Insert Work Without Issues?

### 1. **Table Creation Enforces Consistency**

* The `CreateTableAsync()` method ensures **`LastModified TIMESTAMPTZ NOT NULL`** without any **DEFAULT**.
* This guarantees that every inserted row **must** provide a valid `LastModified` value **explicitly**.

```sql
"LastModified" TIMESTAMPTZ NOT NULL
```

→ **PostgreSQL always expects a `TIMESTAMPTZ` in UTC or with an explicit timezone or offset**.

---

### 2. **Data Normalization Before Insert**

* In `InsertDicRowsAsync()`, before inserting:

  * If the value of `"LastModified"` **is a string**, it tries to parse it into a `DateTime` object:

```csharp
if (col.Name.Equals("LastModified", StringComparison.OrdinalIgnoreCase)
    && value is string strVal
    && DateTime.TryParse(strVal, out var parsedDate))
{
    value = parsedDate;
}
```

* `Npgsql` **automatically converts C# `DateTime` objects to PostgreSQL `TIMESTAMPTZ`** during binary import.

✅ **Result**: Even if the input is a string, it is safely converted to a valid timestamp before insertion.

---

### 3. **Binary Import Improves Safety**

* Using **`BeginBinaryImport()`** with explicit type mapping guarantees that values are cast properly to PostgreSQL column types, especially for complex types like timestamps:

```csharp
writer.Write(value, MapClrTypeToNpgsqlDbType(value.GetType()));
```

* The `MapClrTypeToNpgsqlDbType()` method ensures proper type alignment with PostgreSQL expectations:

  * `DateTime → TIMESTAMP`
  * `float → REAL`
  * `long → BIGINT`
  * `string → TEXT`
  * etc.

---

### 4. **Column Type Mapping is Controlled**

* The table schema generated from `CreateTableAsync()` **matches perfectly** with what `InsertDicRowsAsync()` writes:

  * `"Id"` → `BIGINT`
  * `"IsEdited"` → `INTEGER` (default to `0`)
  * `"LastModified"` → `TIMESTAMPTZ`
  * All others → `TEXT`, `REAL`, etc., based on provided CLR type mappings.

---

### 5. **No DEFAULT Prevents Ambiguities**

* Since **`LastModified` has NO DEFAULT**, it **forces clients (code)** to explicitly set a value.
* ✅ No silent `now()` or ambiguous timezone conversions by PostgreSQL → **consistent, reliable data**.

---

## Example Insert Flow for `LastModified`

| Input Example              | Parsed By Code → Result (in PostgreSQL) |
| -------------------------- | --------------------------------------- |
| `"2025-06-16 15:00:00"`    | `2025-06-16 15:00:00` **local time**    |
| `"2025-06-16T06:00:00Z"`   | `2025-06-16 06:00:00+00` UTC            |
| `"2025-06-16 15:00:00+09"` | `2025-06-16 15:00:00+09` JST            |

---

## ⚙️ Why Is This Design Used?

| Feature                        | Why                                                                                   |
| ------------------------------ | ------------------------------------------------------------------------------------- |
| **No DEFAULT for TIMESTAMPTZ** | Avoids PostgreSQL adding `now()` which could lead to mismatches in timezone handling. |
| **Explicit Parsing**           | Prevents bad inserts from `string` types, reducing runtime errors.                    |
| **Binary Import**              | Provides **faster and safer** imports than text-based inserts.                        |
| **IsEdited=0 by Force**        | Guarantees freshly inserted rows start as **unedited** consistently.                  |

---

## ⚠️ What If Insert Value Is Invalid?

* If `LastModified` **cannot be parsed** into a valid `DateTime`, the code will insert **`NULL`**, but since the column is `NOT NULL`, PostgreSQL **will throw an error**.
  → **This is intentional** to catch bad data early.

Example failure:

```
Npgsql.PostgresException: 23502: null value in column "LastModified" of relation "tablename" violates not-null constraint
```

---

## ✅ Conclusion

* Insert works reliably **because the code enforces conversion of input to valid PostgreSQL data types** before sending them.
* By avoiding **DEFAULT now()**, **forcing explicit timestamps**, and using **binary COPY**, the system ensures:

  * **Consistency**
  * **Transparency**
  * **Control over timezone handling**

---

## References

* PostgreSQL Docs: [https://www.postgresql.org/docs/current/datatype-datetime.html](https://www.postgresql.org/docs/current/datatype-datetime.html)
* Npgsql Docs: [https://www.npgsql.org/doc/types/datetime.html](https://www.npgsql.org/doc/types/datetime.html)

---

