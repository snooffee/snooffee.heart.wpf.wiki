## 🛠️ Overview:

SQLite is a lightweight database that locks the entire database during writes. In concurrent read/write scenarios, this can cause the common error:

```
SQLite Error 5: 'database is locked'.
```

To address this, we can enable **Write-Ahead Logging (WAL)** mode using `PRAGMA journal_mode=WAL`, which allows one writer and multiple readers concurrently.

---

## ✅ Goal:

Prevent `database is locked` errors by configuring SQLite to use WAL mode in a C#/.NET application.

---

## 📦 Prerequisites:

* .NET 6 or later
* `Microsoft.Data.Sqlite` NuGet package installed:

  ```bash
  dotnet add package Microsoft.Data.Sqlite
  ```

---

## 🧩 Step-by-Step Setup:

### 🔹 Step 1: Create a helper method to get the SQLite connection

We'll create a method that:

1. Opens the SQLite connection
2. Sets the journal mode to WAL
3. Optionally sets a busy timeout

```csharp
private SqliteConnection GetConnection()
{
    var conn = new SqliteConnection($"Data Source={_sqlitePath}");
    conn.Open();

    // Step 1: Set journal_mode to WAL
    using (var journalCmd = conn.CreateCommand())
    {
        journalCmd.CommandText = "PRAGMA journal_mode=WAL;";
        journalCmd.ExecuteNonQuery();
    }

    // Step 2: Set busy_timeout to 5 seconds (optional but recommended)
    using (var timeoutCmd = conn.CreateCommand())
    {
        timeoutCmd.CommandText = "PRAGMA busy_timeout=5000;";
        timeoutCmd.ExecuteNonQuery();
    }

    return conn;
}
```

> 🔍 **Note**: WAL mode persists across connections once set, but it's good practice to enforce it every time to avoid inconsistencies.

---

### 🔹 Step 2: Use the connection everywhere in your data access code

Instead of creating a new `SqliteConnection` manually each time, always call `GetConnection()`:

```csharp
using var conn = GetConnection();
using var cmd = conn.CreateCommand();
cmd.CommandText = "SELECT * FROM my_table;";
using var reader = cmd.ExecuteReader();
while (reader.Read())
{
    // process rows
}
```

---

### 🔹 Step 3: Remove conflicting `journal_mode=DELETE` settings

If anywhere else in your code you have:

```csharp
command.CommandText = "PRAGMA journal_mode=DELETE;";
```

➡️ **Remove this**. It overrides the WAL setting and may cause locking again.

---

## 🧪 Optional: Debug log current journal mode

You can confirm the current journal mode by reading it:

```csharp
using var checkCmd = conn.CreateCommand();
checkCmd.CommandText = "PRAGMA journal_mode;";
var mode = checkCmd.ExecuteScalar()?.ToString();
Console.WriteLine($"[DEBUG] Current journal_mode: {mode}");
```

---

## ✅ Benefits of WAL Mode

| Feature                             | Traditional (DELETE) | WAL                    |
| ----------------------------------- | -------------------- | ---------------------- |
| Concurrent Read/Write               | ❌ No                 | ✅ Yes                  |
| Write Performance                   | ⚠️ Slower            | ✅ Faster               |
| Read Performance (multiple readers) | ⚠️ Limited           | ✅ Improved             |
| Use for local apps                  | ✅ Recommended        | ✅ Strongly recommended |

---

## 🧵 Thread-Safety Note

WAL does **not eliminate** the need for careful concurrency handling. Always ensure:

* Each thread uses its own connection
* Avoid keeping connections open too long

---

## 🧾 Summary

| Step | What you did                       |
| ---- | ---------------------------------- |
| 1    | Created a `GetConnection()` method |
| 2    | Set `PRAGMA journal_mode=WAL`      |
| 3    | Set `PRAGMA busy_timeout=5000`     |
| 4    | Removed `journal_mode=DELETE`      |
| 5    | Verified journal mode via logging  |

---
