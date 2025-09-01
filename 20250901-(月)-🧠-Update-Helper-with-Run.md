# Before Change
```csharp
public static async Task<List<potato>> LoadDataFromDatabaseAllTimeAsync<potato>(
     Expression<Func<potato, bool>> whereCondition, 
     string titleText, 
     string spec) where potato : class, new() 
{ 
   try { 
           if (string.IsNullOrWhiteSpace(titleText)) throw new ArgumentException("TitleText must not be empty."); 
           if (string.IsNullOrWhiteSpace(spec)) throw new ArgumentException("Spec must not be empty."); 

           using var dbContext = new AppDbContext(); 
           EnsureAppDatabaseCreated(dbContext); 
           var query = GetQuery(whereCondition, titleText, spec); 
           var result = await FetchAppDataAsync(dbContext, query); 
           return result ?? new List<potato>(); 
           }
    catch (UnauthorizedAccessException uaEx)
    {
        LogError("Access denied to file or directory: " + uaEx.Message);
        return new List<potato>();
    }
    catch (DbUpdateException dbEx)
    {
        LogError("Database access error: " + dbEx.Message);
        return new List<potato>();
    }
    catch (IOException ioEx)
    {
        LogError("File I/O error: " + ioEx.Message);
        return new List<potato>();
    }
    catch (Exception ex)
    {
        LogError("Unexpected error in LoadDataFromDatabaseAllTimeAsync: " + ex.Message);
        return new List<potato>();
    }
}
```
# After change
```csharp
public static async Task<List<potato>> LoadDataFromDatabaseAllTimeAsync<potato>(Expression<Func<potato, bool>> whereCondition, string titleText, string spec) where potato : class, new()
{
    try
    {
        titleText.Run(t =>
        {
            if (string.IsNullOrWhiteSpace(t))
                throw new ArgumentException("TitleText must not be empty.", nameof(titleText));
        });

        spec.Run(s =>
        {
            if (string.IsNullOrWhiteSpace(s))
                throw new ArgumentException("Spec must not be empty.", nameof(spec));
        });

        using var dbContext = new AppDbContext();

        dbContext.Run(db => EnsureAppDatabaseCreated(db));

       return await Task.FromResult(dbContext)
            .RunAsync(async db =>
            {
                var query = GetQuery(whereCondition, titleText, spec);
                var data = await FetchAppDataAsync(db, query).ConfigureAwait(false);
                return data ?? new List<potato>();
            })
            .ConfigureAwait(false);
    }
    catch (UnauthorizedAccessException uaEx)
    {
        LogError("Access denied to file or directory: " + uaEx.Message);
        return new List<potato>();
    }
    catch (DbUpdateException dbEx)
    {
        LogError("Database access error: " + dbEx.Message);
        return new List<potato>();
    }
    catch (IOException ioEx)
    {
        LogError("File I/O error: " + ioEx.Message);
        return new List<potato>();
    }
    catch (Exception ex)
    {
        LogError("Unexpected error in LoadDataFromDatabaseAllTimeAsync: " + ex.Message);
        return new List<potato>();
    }
}
```
```csharp
public static async Task<TResult> RunAsync<T, TResult>(this Task<T> task, Func<T, Task<TResult>> func)
{
    var result = await task.ConfigureAwait(false);
    return await func(result).ConfigureAwait(false);
}
```