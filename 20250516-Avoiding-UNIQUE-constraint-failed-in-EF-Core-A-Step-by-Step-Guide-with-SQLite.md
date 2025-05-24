✅ How to create a data model with auto-increment `Id`
✅ How to configure EF Core so it doesn't try to insert the `Id` manually
✅ How to use `DbContext` to insert data
✅ How to avoid "duplicate Id" errors
✅ How to test this safely in a clean SQLite temp database


### 🧱 Step 1: Create Your Data Model (`EnvKutaiModel.cs`)

This is like the blueprint of your data. You’re telling EF Core:
📌 "This table has an `Id`, which is auto-generated. You don’t need to touch it."

```csharp
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

public class EnvKutaiModel
{
    [Key] // ✅ This means it's the Primary Key
    [DatabaseGenerated(DatabaseGeneratedOption.Identity)] // ✅ This means auto-increment
    public int Id { get; set; }

    // ✏️ Your other properties (columns)
    public string Name { get; set; }
    public string Type { get; set; }
}
```

🔒 `EF Core` and `SQLite` will now handle `Id` auto-increment **automatically**.

---

### 📚 Step 2: Setup Your `AppDbContext` (EF Core’s Brain)

This class manages the connection and tells EF Core how your table should be made.

```csharp
using Microsoft.EntityFrameworkCore;

public class AppDbContext : DbContext
{
    private readonly string _dbPath;

    public DbSet<EnvKutaiModel> EnvKutaiTable { get; set; } // ✅ This tells EF this is your table

    public AppDbContext(string? dbKey = null)
    {
        // 🔗 Use a fallback or custom path
        _dbPath = dbKey ?? "main.db";
    }

    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        optionsBuilder.UseSqlite($"Data Source={_dbPath}");
    }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<EnvKutaiModel>(entity =>
        {
            entity.HasKey(e => e.Id); // ✅ Primary Key
            entity.Property(e => e.Id).ValueGeneratedOnAdd(); // ✅ Auto increment
        });
    }
}
```

---

### 🧪 Step 3: Clone Object Without `Id` (Optional But Safe)

This method copies your object and **sets Id to 0**, so EF Core doesn’t try to insert it.

```csharp
public static class DbHelper
{
    public static T CloneWithoutId<T>(T item) where T : class, new()
    {
        var clone = new T();
        var properties = typeof(T).GetProperties();

        foreach (var prop in properties)
        {
            if (prop.Name == "Id") continue; // 🚫 Skip Id

            if (prop.CanRead && prop.CanWrite)
            {
                var value = prop.GetValue(item);
                prop.SetValue(clone, value);
            }
        }

        return clone;
    }
}
```

---

### 💾 Step 4: Insert the Data Safely

Here’s the full and clean `InsertAsync` method that uses EF Core the right way:

```csharp
public static class DbHelper
{
    public static async Task InsertAsync<T>(T item, string? dbKey = null) where T : class, new()
    {
        try
        {
            using var dbContext = new AppDbContext(dbKey);
            await dbContext.Database.EnsureCreatedAsync(); // 🏗️ Create DB if not exist

            var cloned = CloneWithoutId(item); // 🧼 Strip off Id

            dbContext.Set<T>().Add(cloned); // ➕ Add item
            await dbContext.SaveChangesAsync(); // 💾 Save to database
        }
        catch (Exception ex)
        {
            Console.WriteLine($"❌ [InsertAsync] Error inserting item of type {typeof(T).Name}: {ex.Message}");
            if (ex.InnerException != null)
                Console.WriteLine($"💣 Inner Exception: {ex.InnerException.Message}");
            throw;
        }
    }
}
```

---

### 📂 Step 5: Example Usage — Add to Temp DB

Let’s use the method in real life:

```csharp
public async Task AddItemsToTempDb(List<EnvKutaiModel> items)
{
    foreach (var item in items)
    {
        await DbHelper.InsertAsync(item, "temp_cad.db");
    }
}
```

This will:

* Create `temp_cad.db` if it doesn’t exist
* Create `EnvKutaiTable` inside it
* Insert rows without inserting the `Id`
* Let SQLite handle `Id` automatically 💡

---

### 🧹 Step 6: (Important!) Clean Old Temp DB Schema

If you had a broken schema before (e.g., `Id` without auto-increment), DELETE the file:

```csharp
if (File.Exists("temp_cad.db"))
{
    File.Delete("temp_cad.db");
}
```

Let EF Core recreate it. Don’t reuse old databases with wrong schema!

---

## ✅ Summary (Easy Words + Icons)

| ✅ Task                             | 💬 Description                                          |
| ---------------------------------- | ------------------------------------------------------- |
| 📦 Model with `[Key]` & `Identity` | EF Core auto-generates `Id`                             |
| 🧠 `DbContext` with config         | Tells EF Core to treat `Id` as auto-increment           |
| 🧼 `CloneWithoutId`                | Makes sure EF Core never inserts duplicate `Id`s        |
| 💾 `InsertAsync<T>()`              | Adds your item into the DB safely                       |
| 🧹 Delete old DB                   | Broken schema causes duplicate `Id` error — start clean |


* Don’t put your own number in the ID box. 🎒
* Let the teacher (SQLite) write it for you automatically. ✍️
* Just copy your homework (data) and give it to the teacher. 📄
* Don’t copy the student number (ID), or you’ll get in trouble. 🚫👩‍🏫

---
