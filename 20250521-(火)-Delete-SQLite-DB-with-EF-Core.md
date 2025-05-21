
```csharp
var beamToDelete = new EnvKoukanBeamModel
{
    Id = BeamHelper.GetBeamIdFromName(BeamHelper.selectedBeam.Name),
    Deleteable = -1
};

await DbHelper.UpdateTempDatabase(beamToDelete).ConfigureAwait(false);
```
```csharp
public static async Task UpdateTempDatabase<T>(T item) where T : class, IHasId
{
    try
    {
        using (var dbContext = new TempDbContext())
        {
            var existingEntity = await dbContext.Set<T>().FindAsync(item.Id);
            dbContext.Entry(existingEntity).CurrentValues.SetValues(item);

            await dbContext.SaveChangesAsync();
        }
           
    }
    catch (Exception ex)
    {
        // Handle or log exception properly
        MessageBox.Show($"Error updating database: {ex.Message}", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
    }
}
```