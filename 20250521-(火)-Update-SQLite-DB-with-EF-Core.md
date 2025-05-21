## Update Database with EF Core

```csharp
public static async Task UpdateTempDatabase<potato>(Dictionary<string, object> updatedValues, Dictionary<string, object> conditions, string? dbKey = null) where potato : class
{
    try
    {
        using var dbContext = new TempDbContext();
        var matchedEntities = GetMatchedEntities<potato>(dbContext, conditions);

        if (!matchedEntities.Any())
        {
            Console.WriteLine("No records found matching the given conditions.");
            return;
        }

        foreach (var entity in matchedEntities)
        {
            ApplyUpdatedValues<potato>(entity, updatedValues);
        }

        await dbContext.SaveChangesAsync();
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Error updating DATA: {ex.Message}");
    }
}
```

## Usage
```csharp
var updatedValues = new Dictionary<string, object>
{
    { "KoukanSingle", upperHalfImageData },
    { "KoukanDouble", lowerHalfImageData }
};

var conditions = new Dictionary<string, object>
{
    { "Id", BeamHelper.GroupID }
};

await DbHelper.UpdateTempDatabase<EnvKoukannokumiawaseModel>(updatedValues, conditions, "potato");
```


---
## ✅ Improvements:
---



* Separated logic into clearly named helper methods
* More meaningful generic name (`TEntity`)
* Logging now uses `Console.Error.WriteLine` for errors
* Optional `dbKey` reserved for future use (can be hooked into context options if needed)
* Ensures type safety and clarity

---

### 🔧 Improved Code

```csharp
public static class TempDatabaseUpdater
{
    public static async Task UpdateTempDatabaseAsync<TEntity>(
        Dictionary<string, object> updatedValues,
        Dictionary<string, object> conditions,
        string? dbKey = null) where TEntity : class
    {
        try
        {
            using var dbContext = CreateDbContext(dbKey);
            var matchedEntities = GetMatchedEntities<TEntity>(dbContext, conditions);

            if (!matchedEntities.Any())
            {
                Console.WriteLine("No records found matching the given conditions.");
                return;
            }

            ApplyUpdatedValues(matchedEntities, updatedValues);
            await dbContext.SaveChangesAsync();
        }
        catch (Exception ex)
        {
            Console.Error.WriteLine($"Error updating database: {ex.Message}");
        }
    }

    private static TempDbContext CreateDbContext(string? dbKey)
    {
        // Future use of dbKey for choosing different databases.
        return new TempDbContext();
    }

    private static List<TEntity> GetMatchedEntities<TEntity>(
        TempDbContext dbContext,
        Dictionary<string, object> conditions) where TEntity : class
    {
        IQueryable<TEntity> query = dbContext.Set<TEntity>();

        foreach (var (property, value) in conditions)
        {
            query = query.WhereDynamic(property, value);
        }

        return query.ToList();
    }

    private static void ApplyUpdatedValues<potato>(
    IEnumerable<potato> entities,
    Dictionary<string, object> updatedValues) where potato : class
   {
       var propertyInfos = typeof(potato)
           .GetProperties()
           .Where(p => p.CanWrite && updatedValues.ContainsKey(p.Name))
           .ToDictionary(p => p.Name, p => p);

       foreach (var (propertyName, value) in updatedValues)
       {
           if (!propertyInfos.TryGetValue(propertyName, out var propInfo))
               continue;

           foreach (var entity in entities)
           {
               var targetType = Nullable.GetUnderlyingType(propInfo.PropertyType) ?? propInfo.PropertyType; 
               // to prevent Error updating database: Object of type 'System.String' cannot be converted to type 'System.Nullable`1[System.Double]'.
               var convertedValue = Convert.ChangeType(value, targetType);
               propInfo.SetValue(entity, convertedValue);
           }
       }
   }
}
```

---

### 📌 Bonus: Add `WhereDynamic` Extension

To support filtering dynamically:

```csharp
public static class QueryableExtensions
{
    public static IQueryable<T> WhereDynamic<T>(this IQueryable<T> source, string propertyName, object value)
    {
        var param = Expression.Parameter(typeof(T), "x");
        var prop = Expression.PropertyOrField(param, propertyName);
        var constant = Expression.Constant(value);
        var equal = Expression.Equal(prop, Expression.Convert(constant, prop.Type));
        var lambda = Expression.Lambda<Func<T, bool>>(equal, param);
        return source.Where(lambda);
    }
}
```

---

### ✅ Example Usage

```csharp
await TempDatabaseUpdater.UpdateTempDatabaseAsync<MyEntity>(
    new Dictionary<string, object>
    {
        ["Status"] = "Updated",
        ["UpdatedAt"] = DateTime.UtcNow
    },
    new Dictionary<string, object>
    {
        ["UserId"] = 42
    });
```

