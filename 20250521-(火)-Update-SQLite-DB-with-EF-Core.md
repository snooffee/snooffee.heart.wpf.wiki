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