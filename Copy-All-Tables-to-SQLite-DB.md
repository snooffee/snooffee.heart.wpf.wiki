
```csharp
public async Task CopyAllTablesToTempDb()
{
    string tempFolderPath = AppDbConfig.TempFolderPath;
    string tempDbPath = Path.Combine(tempFolderPath, AppDbConfig.TempDbName);

    if (!Directory.Exists(tempFolderPath))
    {
        Directory.CreateDirectory(tempFolderPath);
    }

    var entityTypes = DbHelper.GetAllEntityTypes();
    Console.WriteLine($"Found {entityTypes.Count} entity types");

    foreach (var type in entityTypes)
    {
        Console.WriteLine($"\nProcessing type: {type.Name}");

        try
        {
            // Get table name
            var tableName = DbHelper.GetTableNameByTypeFromDbSet(type);
            Console.WriteLine($"Table name resolved: {tableName}");

            // Create table in temp DB
            var createMethod = typeof(DbHelper).GetMethod(nameof(DbHelper.CreateTableIfNotExistsAsync))
                                               .MakeGenericMethod(type);
            await (Task)createMethod.Invoke(null, new object[] { tempDbPath, tableName });
            Console.WriteLine("Table created.");

            // Fetch data from main DB
            var fetchMethod = typeof(DbHelper).GetMethod(nameof(DbHelper.FetchAllDataAsync))
                                              .MakeGenericMethod(type);

            using var mainDb = new AppDbContext();
            var fetchTask = (Task)fetchMethod.Invoke(null, new object[] { mainDb });
            await fetchTask.ConfigureAwait(false);

            var fetchResult = fetchTask.GetType().GetProperty("Result")?.GetValue(fetchTask);
            var dataList = (IEnumerable<object>)fetchResult;

            Console.WriteLine($"Fetched {dataList.Cast<object>().Count()} items");

            // Insert into temp DB
            var insertMethod = typeof(DbHelper).GetMethod(nameof(DbHelper.InsertAsync))
                                               .MakeGenericMethod(type);

            foreach (var item in dataList)
            {
                await (Task)insertMethod.Invoke(null, new object[] { item, "potato" });
            }

            Console.WriteLine("Data inserted.\n");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"❌ Error processing type {type.Name}: {ex.Message}");
        }
    }

    Console.WriteLine("✅ Finished processing all tables.");
}
```


## DbHelper
```csharp
public static async Task<List<T>> FetchAllDataAsync<T>(AppDbContext dbContext) where T : class
{
    return await dbContext.Set<T>().ToListAsync();
}


public static List<Type> GetAllEntityTypes()
{
    using var dbContext = new AppDbContext();
    return dbContext.Model.GetEntityTypes()
                  .Select(t => t.ClrType)
                  .Distinct()
                  .ToList();
}

public static string GetTableNameByTypeFromDbSet(Type entityType)
{
    using (var dbContext = new AppDbContext())
    {
        // Get all public instance properties of the context
        var dbSetProperty = dbContext.GetType()
                                     .GetProperties(BindingFlags.Public | BindingFlags.Instance)
                                     .FirstOrDefault(p =>
                                         p.PropertyType.IsGenericType &&
                                         p.PropertyType.GetGenericTypeDefinition() == typeof(DbSet<>) &&
                                         p.PropertyType.GetGenericArguments()[0] == entityType);

        if (dbSetProperty == null)
        {
            throw new InvalidOperationException($"DbSet for type '{entityType.Name}' not found in the context.");
        }

        // Check for [Table("CustomName")] attribute on the entity type
        var tableAttribute = entityType.GetCustomAttributes(typeof(TableAttribute), false)
                                       .FirstOrDefault() as TableAttribute;

        return tableAttribute?.Name ?? dbSetProperty.Name;
    }
}

public static async Task CreateTableIfNotExistsAsync<potato>(string dbPath, string tableName) where potato : class
{
    using var connection = new SQLiteConnection($"Data Source={dbPath}");
    await connection.OpenAsync();

    var columnDefs = BuildColumnDefinitions<potato>();
    var sql = $"CREATE TABLE IF NOT EXISTS {tableName} ({columnDefs});";

    await ExecuteNonQueryAsync(connection, sql);
}

```