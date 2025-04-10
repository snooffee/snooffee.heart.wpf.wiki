# Dynamically Add or Update Entity Records Using Reflection with Custom `idPropertyName` in Entity Framework Core

---

### ✅ Goal

Create a reusable method that can:
- Dynamically accept any entity type (`T`).
- Dynamically use the property name for primary key (`idPropertyName`, e.g., `"Id"`, `"ItemId"`, `"Key"`).
- Determine if a record already exists in the database using that key.
- If it exists → **update** it.
- If it doesn't → **insert** it.
- Save all changes in one go.

---

## 💡 Prerequisites

You should already have:
- A working EF Core setup with `DbContext` (like `AppDbContext`)
- Entities with a unique identifier (primary key)
- Access to a `DbSet<T>` of the entity type
- A generic interface like `IHasId` is optional but often useful for strongly typed ID access (not used here due to reflection)

---

## 🧠 Key Concept: Reflection

Reflection allows you to **dynamically inspect types and access properties** at runtime — perfect for when you don't know the exact type or property name at compile time.

---

## 🧱 Method Definition

Here’s the full reusable method with embedded comments:

```csharp
private static void AddOrUpdateRecords<T>(List<T> envSetupList, DbSet<T> dbSet, string idPropertyName = "Id") where T : class
{
    // Create a new database context (for a fresh tracking state)
    using (var dbContext = new AppDbContext())
    {
        // Get the type of the entity (e.g., KutaiData, EnvSettingData, etc.)
        var entityType = typeof(T);

        // Use reflection to get the property info of the primary key (e.g., Id)
        var idProperty = entityType.GetProperty(idPropertyName);

        // If the entity does not contain the property, throw a descriptive error
        if (idProperty == null)
            throw new InvalidOperationException($"Type '{entityType.Name}' does not contain a property named '{idPropertyName}'.");

        // Loop through each item that needs to be inserted or updated
        envSetupList.ForEach(item =>
        {
            // Get the ID value of the current item
            var itemId = idProperty.GetValue(item);

            // Try to find an entity with the same ID in the currently tracked local cache
            // If not found in local memory, try to find it in the actual database (uses Find with primary key)
            var dbItem = dbContext.Set<T>().Local.FirstOrDefault(e =>
            {
                var entityId = idProperty.GetValue(e);
                return Equals(entityId, itemId);
            }) ?? dbContext.Set<T>().Find(itemId);

            if (dbItem != null)
            {
                // If the item exists in the database, update it
                // Set all current property values from the new item
                dbContext.Entry(dbItem).CurrentValues.SetValues(item);
            }
            else
            {
                // If it doesn't exist, add it as a new entry
                dbContext.Set<T>().Add(item);
            }
        });

        // Save all changes (added and updated records)
        dbContext.SaveChanges();
    }
}
```

---

## 🔎 Line-by-Line Explanation

| Line | Description |
|------|-------------|
| `typeof(T)` | Gets the runtime type of the generic entity `T`. |
| `GetProperty(idPropertyName)` | Looks for a public property named `"Id"` or another string passed. |
| `idProperty.GetValue(item)` | Reads the value of the `Id` property for the current item. |
| `Find(itemId)` | Looks in the database using the ID. |
| `SetValues(item)` | Updates the database-tracked object with all values from the passed-in object. |
| `Add(item)` | Marks the item as new to be inserted in the database. |
| `SaveChanges()` | Commits all updates and inserts in a single database call. |

---

## ✅ Usage Example

Let’s say you have a class like:

```csharp
public class KutaiData
{
    public string ID { get; set; }
    public string Name { get; set; }
}
```

And a list of updated values:

```csharp
List<KutaiData> newData = GetUpdatedKutaiData();

// Call the method, dynamically using ID property
AddOrUpdateRecords(newData, dbContext.KutaiData, "ID");
```

---

## 🧪 How It Works Behind the Scenes

| Step | What Happens |
|------|---------------|
| 1 | The method checks what the primary key is (`"ID"` or any string). |
| 2 | Each item is looped over. |
| 3 | Reflection reads the `ID` value. |
| 4 | Tries to find if that ID already exists in the database (tracked or not). |
| 5 | If found → updates it. |
| 6 | If not found → adds it. |
| 7 | Finally, `SaveChanges()` commits everything in one go. |

---

## 🧰 Bonus: Why Use `Local.FirstOrDefault` Before `Find()`?

- `Local` checks if EF Core is already tracking the entity (in memory).
- Avoids attaching a duplicate object and causing a conflict.
- If not found locally, `Find()` safely hits the database.

---

## 📦 Optional: Delete Method in Similar Style

```csharp
private static void DeleteRecords<T>(List<T> deletedList, DbSet<T> dbSet, string idPropertyName = "Id") where T : class
{
    using (var dbContext = new AppDbContext())
    {
        var entityType = typeof(T);
        var idProperty = entityType.GetProperty(idPropertyName);

        if (idProperty == null)
            throw new InvalidOperationException($"Type '{entityType.Name}' does not contain a property named '{idPropertyName}'.");

        foreach (var item in deletedList)
        {
            var itemId = idProperty.GetValue(item);
            var dbItem = dbContext.Set<T>().Find(itemId);

            if (dbItem != null)
                dbContext.Set<T>().Remove(dbItem);
        }

        dbContext.SaveChanges();
    }
}
```

---

## 📘 Summary

| Feature | Benefit |
|--------|---------|
| ✅ Generic method | Works for any entity |
| ✅ Dynamic ID field | No hardcoded "Id" needed |
| ✅ EF Core safe | Uses `Find`, `Local`, and `SetValues` correctly |
| ✅ Reflection powered | Inspects types at runtime for flexibility |

---
