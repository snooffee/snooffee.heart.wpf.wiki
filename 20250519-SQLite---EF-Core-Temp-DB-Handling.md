Safely manage and delete a temporary SQLite database when using **Entity Framework Core** with `Pooling=True` and `Cache=Shared`.

## 🔧 **SQLite + EF Core Temp DB Handling Tutorial**

### 🧱 1. **Connection String Setup**

For a temporary SQLite database that **might be deleted after use**, be careful with pooling and caching:

#### ✅ Recommended (deletable after use):

```csharp
var connectionString = $"Data Source={Path.Combine(AppDbConfig.TempFolderPath, AppDbConfig.TempDbName)};Mode=ReadWriteCreate;Pooling=False;";
```

#### ⚠️ Risky (needs extra cleanup):

```csharp
var connectionString = $"Data Source={Path.Combine(AppDbConfig.TempFolderPath, AppDbConfig.TempDbName)};Pooling=True;Cache=Shared;Mode=ReadWriteCreate;";
```

* **`Pooling=True`**: Reuses connections → can keep the file locked.
* **`Cache=Shared`**: Shares cache between connections → can hold locks unexpectedly.

---

### 🧼 2. **Ensure Cleanup Before Deletion**

If using `Pooling=True` or `Cache=Shared`, you **must clean up all resources**:

#### 👇 Add custom disposal logic:

```csharp
public override void Dispose()
{
    base.Dispose();
    GC.SuppressFinalize(this);
}

public override async ValueTask DisposeAsync()
{
    await base.DisposeAsync();
    GC.SuppressFinalize(this);
}
```

#### ✅ Safely delete temp folder:

```csharp
public void DeleteTempFolder()
{
    try
    {
        // Release all connection pool handles
        SqliteConnection.ClearAllPools();

        // Force garbage collection to clean up unmanaged resources
        GC.Collect();
        GC.WaitForPendingFinalizers();

        string tempFolderPath = AppDbConfig.TempFolderPath;

        if (Directory.Exists(tempFolderPath))
        {
            Directory.Delete(tempFolderPath, true);
        }
    }
    catch (Exception ex)
    {
        MessageBox.Show($"Failed to delete temporary folder: {ex.Message}", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
    }
}
```

---

### ✅ **Summary Table**

| Scenario                          | Safe for Deletion? | What to Do Before Deletion                          |
| --------------------------------- | ------------------ | --------------------------------------------------- |
| `Pooling=False` + `Cache=Private` | ✅ Yes              | Nothing special needed                              |
| `Pooling=True` or `Cache=Shared`  | ⚠️ No (by default) | Call `ClearAllPools()`, run GC, wait for finalizers |

---

### 💡 Best Practice

Use `Pooling=False` and omit `Cache=Shared` **for temporary SQLite DBs** unless you need high performance across multiple threads.

