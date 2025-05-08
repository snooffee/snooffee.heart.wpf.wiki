```csharp
public static void PerformDatabaseUpdate(string tableName, Type entityType, object envList, object deleteListConverted, string idPropertyName = "Id")
{
    // Step 1: Open a new database context to interact with the database.
    // The 'using' block ensures that the dbContext is disposed of automatically when done,
    // preventing memory leaks and ensuring database connections are properly closed.
    using (var dbContext = new AppDbContext())
    {
        // Step 2: Retrieve the DbSet for the specified table name dynamically from the DbContext.
        // Using reflection, we obtain the property corresponding to the DbSet for the specified tableName.
        // If the DbSet property is not found or is null, an exception is thrown to indicate that the table was not found.
        var dbSetProperty = dbContext.GetType().GetProperty(tableName);
        var tableDbSet = dbSetProperty?.GetValue(dbContext)
                          ?? throw new InvalidOperationException($"Table '{tableName}' not found or DbSet is null.");

        // Step 3: Dynamically cast the DbSet to the appropriate type for the specified entity type.
        // We use a helper method (TypeCastingHelper.CastDbSet) to cast the DbSet into the correct type
        // corresponding to the entityType parameter. This step allows the method to be flexible for
        // any table or entity type, instead of hardcoding each specific table and entity.
        var tableDbSetGeneric = TypeCastingHelper.CastDbSet(entityType, tableDbSet);

        // Step 4: Retrieve the correct update method from the DbHelper class based on the entity type.
        // Using reflection, we dynamically obtain the update method from the DbHelper class.
        // The 'MakeGenericMethod' is called to create a generic method for the entityType, so that
        // the correct method for the specified entity can be invoked.
        var updateMethod = typeof(DbHelper)  // Use typeof(DbHelper) instead of this.GetType()
            .GetMethod(nameof(DbHelper.DbSet))  // Getting the method name DbSet from DbHelper class
            .MakeGenericMethod(entityType);    // Make it a generic method for the given entity type

        // Step 5: Invoke the update method, passing the environment data and deleted items as parameters.
        // The 'Invoke' method is used to dynamically call the update method on the DbHelper class.
        // The parameters are passed in as an array: the environment list (envList), the delete list (deleteListConverted),
        // and the generic DbSet for the appropriate entity type.
        updateMethod.Invoke(null, new[] { envList, deleteListConverted, tableDbSetGeneric, idPropertyName });
    }
}
```