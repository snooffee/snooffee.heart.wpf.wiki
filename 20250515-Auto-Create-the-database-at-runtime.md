# 🎯 **Goal**

Automatically create and migrate your database when the WPF app runs **without manually executing `Update-Database`** on the client machine.

---

## 🧩 Step 1: Create Migration (ONE-TIME)

> **📦 Tool:** Package Manager Console or .NET CLI

🛠️ **Command (choose one):**

* **PMC**:

  ```powershell
  Add-Migration InitialCreate
  ```

* **.NET CLI**:

  ```bash
  dotnet ef migrations add InitialCreate
  ```

📁 This generates a `Migrations/` folder with:

* `InitialCreate.cs` — migration logic
* `Snapshot.cs` — EF model snapshot

📌 **Important:**
✔️ **Commit** `Migrations/` to Git
❌ **Do NOT** add it to `.gitignore` (needed for future migrations)

---

## 🧩 Step 2: Auto-Migrate DB at Runtime

🔧 In your `App.xaml.cs`, initialize the database like this:

### ✅ `App.xaml.cs`

```csharp
public partial class App : Application
{
    public App()
    {
        // ① Try auto-migrate if DB is missing
        try
        {
            if (!File.Exists(Path.Combine(AppDbConfig.DbDirectory, AppDbConfig.DbName)))
            {
                using (var context = new AppDbContext())
                {
                    context.Database.Migrate(); // 🔧 Automatically apply migration
                }
            }
        }
        catch (Exception ex)
        {
            MessageBox.Show(
                "データベース初期化中にエラーが発生しました。\n\n" + ex.Message,
                "エラー",
                MessageBoxButton.OK,
                MessageBoxImage.Error
            );
            Environment.Exit(1);
        }

        // ② Kill background threads when app closes (debug convenience)
        AppDomain.CurrentDomain.ProcessExit += (s, e) =>
        {
            System.Diagnostics.Process.GetCurrentProcess().Kill();
        };

        // ③ Graceful global exception handler
        this.DispatcherUnhandledException += (s, e) =>
        {
            MessageBox.Show(
                "アプリケーションで予期しないエラーが発生しました。\n\n" + e.Exception.Message,
                "エラー",
                MessageBoxButton.OK,
                MessageBoxImage.Error
            );
            Environment.Exit(1);
        };
    }
}
```

🔍 **Explanation:**

* `context.Database.Migrate()` will create the DB and apply all migrations from compiled assemblies
* Only runs if DB is missing (safe in production)

---

## 🧩 Step 3: Suppress EF Warning (`PendingModelChangesWarning`)

If you're **sure** your model and migration are in sync, you can **safely suppress the warning** that may crash your app at runtime.

### ✅ `AppDbContext.cs`

```csharp
protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
{
    if (string.IsNullOrWhiteSpace(_connectionString))
        throw new InvalidOperationException("Database connection string is not configured!");

    optionsBuilder
        .UseSqlite(_connectionString)
        .EnableSensitiveDataLogging() // For development/debugging
        .AddInterceptors(new SqlitePragmaInterceptor()) // Optional
        .ConfigureWarnings(warnings =>
            warnings.Ignore(Microsoft.EntityFrameworkCore.Diagnostics.RelationalEventId.PendingModelChangesWarning)
        );
}
```

✅ This eliminates the error:

```
System.InvalidOperationException: An error was generated for warning 'PendingModelChangesWarning'
```

---

## 🧩 Bonus: Use Static AppDbConfig for DB Path

### ✅ `AppDbConfig.cs`

```csharp
public static class AppDbConfig
{
    private static string _dbDirectory;

    public static string DbDirectory
    {
        get
        {
            if (string.IsNullOrEmpty(_dbDirectory))
            {
                _dbDirectory = Path.GetTempPath(); // Default to temp path
            }
            return _dbDirectory;
        }
    }

    public static string DbName => "FwApp.db";

    static AppDbConfig()
    {
        if (string.IsNullOrEmpty(_dbDirectory))
        {
            _dbDirectory = Path.GetTempPath(); // or customize this line

            // Optional: specify shared path for debug/test
            // _dbDirectory = @"G:\SharedFolder\YourApp";
            // _dbDirectory = @"\\MyServer\SharedDrive\";

            Directory.CreateDirectory(_dbDirectory);
        }

        // Additional JSON config files (optional)
        TextBoxColorJsonPathFile = Path.Combine(_dbDirectory, "HoujiyouButtonSpec.json");
        SettingColorJsonPathFile = Path.Combine(_dbDirectory, "Setting_Color.json");
        Preview2dOCCTDataPathFile = Path.Combine(_dbDirectory, "Prev2DOCCTDatasList.json");
        Preview3dOCCTDataPathFile = Path.Combine(_dbDirectory, "Prev3DOCCTDatasList.json");
        KutaiModelBaseSpec2UIDisplayNameTablePath = Path.Combine(_dbDirectory, "BaseSpec2NameSwapTable.json");
        KutaiModelFrameSpec2UIDisplayNameTablePath = Path.Combine(_dbDirectory, "FrameSpec2NameSwapTable.json");
    }

    // Optional JSON path fields
    public static string TextBoxColorJsonPathFile { get; private set; }
    public static string SettingColorJsonPathFile { get; private set; }
    public static string Preview2dOCCTDataPathFile { get; private set; }
    public static string Preview3dOCCTDataPathFile { get; private set; }
    public static string KutaiModelBaseSpec2UIDisplayNameTablePath { get; private set; }
    public static string KutaiModelFrameSpec2UIDisplayNameTablePath { get; private set; }
}
```

---

### 💡 Benefits of Using `AppDbConfig`

| 🔧 Feature                        | ✅ Why It's Useful                            |
| --------------------------------- | -------------------------------------------- |
| Centralized DB location config    | All paths in one place (easy to change/test) |
| Custom file paths per environment | Use local/temp/shared paths easily           |
| No hardcoded paths in your logic  | Cleaner, reusable code                       |
| Easier testing/debugging          | Swap DB locations with minimal effort        |

---

## 🧠 Final Thoughts

✅ **Do this once**: `Add-Migration InitialCreate` and commit to Git
✅ **At runtime**: `context.Database.Migrate()` auto-creates DB
✅ **Suppress EF Core warnings** safely
✅ **Use `AppDbConfig`** to manage paths consistently

---
