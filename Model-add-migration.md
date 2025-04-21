### ❌ **No, the `Data` static property will *not* be added to your database table.**

Static properties are **not tracked by Entity Framework**, and they **won’t appear in your database schema** when you run:

```bash
Add-Migration
Update-Database
```

EF Core only looks at **instance properties with getters and setters** for mapping to the database.

---

### ✅ So You're Safe

Your current implementation:

```csharp
public static List<EnvKoukanBeamModel> Data { get; private set; } = new List<EnvKoukanBeamModel>();
```

is completely **ignored by EF Core** migrations and won’t create any unwanted columns or tables.

---
