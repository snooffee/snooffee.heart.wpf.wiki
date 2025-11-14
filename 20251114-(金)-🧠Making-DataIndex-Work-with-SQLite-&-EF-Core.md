**A practical, step-by-step guide (with code, explanations, and gotchas) — so your app inserts rows reliably without SQLite `NOT NULL` or identity surprises.** 🎯✨

---

## 📚 Overview — what you learned today

* SQLite **only auto-increments** an integer column when that column is the **INTEGER PRIMARY KEY**. 🧱
* `[DatabaseGenerated(DatabaseGeneratedOption.Identity)]` on a non-PK integer **won’t** make SQLite fill the value. EF will send `NULL` → `NOT NULL` error. ❌
* Fix: **assign `DataIndex` in code** before `SaveChangesAsync()` or change schema to use integer PK. ✅
* When generating `DataIndex` in a generic method, **don’t use reflection inside EF LINQ** (it can’t translate). Use client-side evaluation (load rows then reflect), or use `EF.Property` to let EF translate, or read max safely with transaction/lock and retry for concurrency. 🔁

---

## 🏷 Suggested tutorial title

**🔢 Reliable per-row incrementing in SQLite + EF Core — Generate `DataIndex` safely for non-PK integer columns**

---

## 🧭 What this tutorial gives you

1. Full, working C# code snippets for:

   * Model changes ✅
   * TempDbContext and DbContextHelper ✅
   * `InsertTempAsync<T>` — three variants:

     * Safe reflection (simple, works) 🪞
     * Translating LINQ using `EF.Property` (efficient, SQL-only) ⚡
     * Concurrency-safe with retry (robust in multiple writers) 🔐
2. Explanations of why each step is required.
3. Migration/schema notes and concurrency tips.
4. Visual cue emojis & small checklist so you can follow easily. ✅🔍

---

## 1) ✅ Model — what to change (EnvKoukuModel)

Remove identity attribute. Keep `DataIndex` as a plain `int`.

```csharp
public class EnvKoukuModel : BaseModel, IHasId
{
    // Do NOT use Identity on non-PK integer for SQLite.
    // Either remove the attribute entirely, or set DatabaseGeneratedOption.None.
    public int DataIndex { get; set; }

    private bool? _radio_value;
    public bool? RadioValue { get => _radio_value; set => SetProperty(ref _radio_value, value); }

    public int IsEdited { get; set; }
    public DateTime LastModified { get; set; } = DateTime.Now.AddYears(-1);
}
```

**Why:** SQLite will not auto-generate `DataIndex` unless it's `INTEGER PRIMARY KEY`. So your code must set it. 🛠️

---

## 2) 🏗️ TempDbContext example (DbSets + OnModelCreating if needed)

```csharp
public class TempDbContext : DbContext
{
    public DbSet<EnvKoukuModel> EnvKoukuTable { get; set; }

    protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
    {
        // Use your connection string; example for SQLite file DB
        optionsBuilder.UseSqlite("Data Source=app.db");
    }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<EnvKoukuModel>(b =>
        {
            b.ToTable("EnvKoukuTable");
            b.HasKey(x => x.Id); // assuming BaseModel.Id is your PK (Guid)
            b.Property(x => x.DataIndex).IsRequired();
        });
    }
}
```

**Note:** Ensure `DataIndex` is `IsRequired()` if your schema expects it non-null. If you change schema, create a migration or recreate DB. 🧾

---

## 3) 🧰 DbContextHelper with improved exception logging

```csharp
public static class DbContextHelper
{
    public static async Task UseTempDbContextAsync(Func<TempDbContext, Task> action)
    {
        try
        {
            using (var dbContext = new TempDbContext())
            {
                await action(dbContext);
                await dbContext.SaveChangesAsync();
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine("Database error:");
            Console.WriteLine(ex.Message);
            if (ex.InnerException != null)
            {
                Console.WriteLine("Inner exception:");
                Console.WriteLine(ex.InnerException.Message);
            }
            // Optionally rethrow or log further
        }
    }
}
```

**Why:** print the inner exception to see the real DB error (like you did earlier). 🔎

---

## 4) 🧩 InsertTempAsync — Variant A (Simple, safe: load to memory then reflect)

Works for any `T` with `DataIndex`, but loads table rows into memory — OK if table is small/medium.

```csharp
public static async Task InsertTempAsync<T>(T item, string? dbKey = null)
    where T : class, IHasId, new()
{
    await DbContextHelper.UseTempDbContextAsync(async dbContext =>
    {
        var prop = typeof(T).GetProperty("DataIndex");
        if (prop != null)
        {
            // Bring the rows to memory first
            var list = await dbContext.Set<T>()
                                      .AsNoTracking()
                                      .ToListAsync();

            int maxIndex = list
                .Select(e => (int?)prop.GetValue(e))
                .Max() ?? 0;

            prop.SetValue(item, maxIndex + 1);
        }

        await dbContext.Set<T>().AddAsync(item);
    });
}
```

**Pros:** universal, easy.
**Cons:** may load many rows (performance). ⚠️

---

## 5) ⚡ InsertTempAsync — Variant B (Efficient: use `EF.Property` so EF translates to SQL)

EF can translate `EF.Property<TProperty>(e, "PropertyName")` into SQL — so no client-side load.

```csharp
public static async Task InsertTempAsync<T>(T item, string? dbKey = null)
    where T : class, IHasId, new()
{
    await DbContextHelper.UseTempDbContextAsync(async dbContext =>
    {
        // We'll detect if the entity has a DataIndex CLR prop,
        // and if so we'll request the database max via EF.Property translation.
        var propInfo = typeof(T).GetProperty("DataIndex");
        if (propInfo != null)
        {
            // This expression uses EF.Property so EF can translate to SQL.
            int maxIndex = await dbContext.Set<T>()
                .Select(e => (int?)EF.Property<int>(e, "DataIndex"))
                .MaxAsync() ?? 0;

            propInfo.SetValue(item, maxIndex + 1);
        }

        await dbContext.Set<T>().AddAsync(item);
    });
}
```

**Pros:** efficient, performs `MAX(DataIndex)` in SQL.
**Cons:** needs the property name to match DB column and column type convertible to `int`. ✔️

---

## 6) 🔐 InsertTempAsync — Variant C (Concurrency-safe, retry on conflict)

If multiple processes/threads insert concurrently, both can read same `max` and both insert same `DataIndex`. That's a race. Two ways to mitigate:

* Add a `UNIQUE` constraint on `DataIndex` and retry on violation. ✅
* Use a transaction and some locking mechanism (SQLite has locking but concurrency behavior is limited).
  Here is a pragmatic approach: add unique index + retry loop.

```csharp
public static async Task InsertTempAsync_WithRetry<T>(T item, string? dbKey = null, int maxRetries = 3)
    where T : class, IHasId, new()
{
    int attempt = 0;
    var propInfo = typeof(T).GetProperty("DataIndex");
    while (true)
    {
        attempt++;
        try
        {
            await DbContextHelper.UseTempDbContextAsync(async dbContext =>
            {
                if (propInfo != null)
                {
                    int maxIndex = await dbContext.Set<T>()
                        .Select(e => (int?)EF.Property<int>(e, "DataIndex"))
                        .MaxAsync() ?? 0;

                    propInfo.SetValue(item, maxIndex + 1);
                }

                await dbContext.Set<T>().AddAsync(item);
                // SaveChanges is called in DbContextHelper
            });

            // success
            break;
        }
        catch (Exception ex)
        {
            // detect unique constraint violation (SQLite throws SqliteException)
            var sqliteEx = ex.InnerException as Microsoft.Data.Sqlite.SqliteException
                           ?? ex as Microsoft.Data.Sqlite.SqliteException;
            if (sqliteEx != null && sqliteEx.SqliteErrorCode == 19 /* constraint failed */)
            {
                if (attempt >= maxRetries)
                    throw; // bubble up after retries
                // else retry: recalc and try again
                await Task.Delay(50 * attempt); // small backoff
                continue;
            }
            throw;
        }
    }
}
```

**Also:** Create DB unique index for `DataIndex` if you want to prevent duplicates:

```sql
CREATE UNIQUE INDEX IX_EnvKoukuTable_DataIndex ON EnvKoukuTable(DataIndex);
```

**Why:** unique index + retry prevents duplicate `DataIndex` even under races. 🛡️

---

## 7) ⚠️ Concurrency notes & options (summary)

* Best: if `DataIndex` is logically a row number per-app, consider using `INTEGER PRIMARY KEY` as the row id instead of GUID. That gives built-in autoincrement. 🧭
* If you must preserve GUID PK and maintain `DataIndex` as secondary number:

  * Use the `EF.Property` SQL MAX approach + UNIQUE index + retry — simplest robust approach. 🔁
  * Or maintain a separate table `Counters` with one row per counter and update it in a transaction (like `UPDATE Counters SET Next = Next + 1 RETURNING Next`) — safer but requires extra table and migrations. 🗄️

---

## 8) 🔧 Migration / Schema adjustments

If your DB table already exists with `DataIndex` NOT NULL and no values, you must update schema or existing rows:

1. If table empty: drop & recreate or apply migration to alter column default.
2. If table has rows with missing values: fill them:

```sql
-- Example: safely populate DataIndex sequentially
WITH ordered AS (
    SELECT rowid, ROW_NUMBER() OVER (ORDER BY rowid) as rn
    FROM EnvKoukuTable
)
UPDATE EnvKoukuTable
SET DataIndex = (SELECT rn FROM ordered WHERE ordered.rowid = EnvKoukuTable.rowid)
WHERE DataIndex IS NULL;
```

3. Add unique index if desired:

```sql
CREATE UNIQUE INDEX IF NOT EXISTS IX_EnvKoukuTable_DataIndex ON EnvKoukuTable(DataIndex);
```

**Note:** SQLite `ALTER TABLE` is limited; sometimes easiest is: create new table, copy, drop old, rename new. ⚒️

---

## 9) ✅ Complete working example (put it together)

**Model**

```csharp
public class EnvKoukuModel : BaseModel, IHasId
{
    public Guid Id { get; set; } // PK
    public int DataIndex { get; set; } // assigned by app
    public bool? RadioValue { get; set; }
    public int IsEdited { get; set; }
    public DateTime LastModified { get; set; } = DateTime.Now.AddYears(-1);
}
```

**TempDbContext** — as above.

**Insert function (recommended variant: EF.Property + retry)**

```csharp
public static async Task InsertTempAsync<T>(T item, string? dbKey = null, int maxRetries = 3)
    where T : class, IHasId, new()
{
    int attempt = 0;
    var prop = typeof(T).GetProperty("DataIndex");

    while (true)
    {
        attempt++;
        try
        {
            await DbContextHelper.UseTempDbContextAsync(async dbContext =>
            {
                if (prop != null)
                {
                    int maxIndex = await dbContext.Set<T>()
                        .Select(e => (int?)EF.Property<int>(e, "DataIndex"))
                        .MaxAsync() ?? 0;

                    prop.SetValue(item, maxIndex + 1);
                }

                await dbContext.Set<T>().AddAsync(item);
                // SaveChangesAsync invoked in DbContextHelper
            });

            return;
        }
        catch (Exception ex)
        {
            var sqliteEx = ex.InnerException as Microsoft.Data.Sqlite.SqliteException;
            if (sqliteEx != null && sqliteEx.SqliteErrorCode == 19 && attempt < maxRetries)
            {
                // constraint failed - probably unique index violation; retry
                await Task.Delay(50 * attempt);
                continue;
            }
            throw;
        }
    }
}
```

---

## 10) ✅ Checklist before you run (quick)

* [ ] Model `DataIndex` is plain `int` (no Identity) ✅
* [ ] TempDbContext is configured and has `DbSet<EnvKoukuModel>` ✅
* [ ] Use `InsertTempAsync<T>` recommended variant (EF.Property + retry) ✅
* [ ] Add `UNIQUE` index on `DataIndex` if duplicates must be prevented ✅
* [ ] Handle migrations or update DB schema if needed ✅

---

## 11) 🎯 Final tips & best practices

* For large tables, **avoid** the reflection + `ToListAsync()` approach — prefer `EF.Property` → `MAX()` in SQL. ⚡
* Use unique index + retry for safety with concurrent writers. 🔐
* If `DataIndex` must be sequential without gaps and concurrency is high, use a dedicated counter table and `UPDATE ... RETURNING` pattern (or an application-level lock). 🧵
* Keep exception logging (print inner exceptions) while developing — it reveals DB errors quickly. 🔎

---

## 📦 Want me to also create:

* A full runnable sample project (Program.cs, DbContext, model, migrations) ✅
* Migration SQL to recreate table and add unique index ✅
* A `Counter`-table implementation for gapless, transactional increments ✅

Say which one you want and I’ll generate the code. 👍

---

