

* ✅ **Front-end generic method** to send & get data
* ✅ **Back-end generic SignalR hub**
* ✅ **Generic deserialization / type handling**
* ✅ **Generic delete and update logic**
* ✅ **AppDbConfig model resolver**

---

### ✅ 1. 📤 **Frontend – SignalRClient.cs**

```csharp
// 💡 This method sends a list of data (for save and delete) to the server using SignalR
// 🔧 It works for ANY class that implements IHasId
public async Task SendJsonDataToServer<T>(List<T> envList, List<T> delList) where T : class, IHasId
{
    try
    {
        string modelTypeName = typeof(T).Name; // 🧱 Send the model name like "EnvKoukanModel"

        // 🔧 Send data + type name to server's "SaveEnvKoukanData"
        await _connection.SendAsync("SaveEnvKoukanData", modelTypeName, envList, delList);
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Error sending data: {ex.Message}");
    }
    finally
    {
        await StopAsync(); // 💡 Always clean up the connection!
    }
}
```

---

```csharp
// 📥 This method asks the server for filtered data
// 🔧 It tells the server which type you want, and then converts the JSON result back into your class
public async Task<List<T>> GetFilteredDataAsync<T>(string? titleText, Expression<Func<T, bool>> whereCondition, string? spec) where T : class, new()
{
    string modelTypeName = typeof(T).Name; // 🧱 Send type name to identify the model

    try
    {
        var result = await _connection.InvokeAsync<List<object>>("GetFilteredData", modelTypeName, titleText, spec);

        // 🧱 Convert object result → JSON → actual T list
        var json = JsonSerializer.Serialize(result);
        var data = JsonSerializer.Deserialize<List<T>>(json)!;
        return data;
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Error fetching data: {ex.Message}");
        return new List<T>();  // 💡 Empty list fallback
    }
    finally
    {
        await StopAsync(); // Clean up connection
    }
}
```

---

### ✅ 2. 🔌 **Backend – DataHub.cs**

```csharp
// 💡 This is called from frontend with:
// SignalRClient.SendJsonDataToServer<Model>(list, delList)
public async Task SaveEnvKoukanData(string modelTypeName, JsonElement envListRaw, JsonElement delListRaw)
{
    await _saveLock.WaitAsync(); // ⏳ Lock to avoid overlapping saves
    try
    {
        using var scope = _scopeFactory.CreateScope();
        var dbContext = scope.ServiceProvider.GetRequiredService<AppDbContext>();

        // 🧱 STEP 1: Convert name like "EnvKoukanModel" to Type
        var modelType = AppDbConfig.GetModelTypeFromName(modelTypeName);
        if (modelType == null)
            throw new ArgumentException("Invalid model type name");

        // 🔧 Create List<modelType> dynamically
        var listType = typeof(List<>).MakeGenericType(modelType);

        // 📦 Deserialize the raw JSON into List<modelType>
        var envList = (IList)JsonConvert.DeserializeObject(envListRaw.GetRawText(), listType)!;
        var delList = (IList)JsonConvert.DeserializeObject(delListRaw.GetRawText(), listType)!;

        // 🧱 STEP 2: Get DbSet<modelType>
        var dbSet = dbContext.GetType()
            .GetMethod("Set", Type.EmptyTypes)!
            .MakeGenericMethod(modelType)
            .Invoke(dbContext, null);

        var idProp = modelType.GetProperty("Id");
        if (idProp == null)
            throw new InvalidOperationException("Id property not found");

        // 🔥 DELETE RECORDS GENERICALLY
        if (delListRaw.ValueKind == JsonValueKind.Array && delListRaw.GetArrayLength() > 0)
        {
            var deleteMethod = typeof(DataHub)
                .GetMethod("DeleteRecords", BindingFlags.NonPublic | BindingFlags.Static)
                .MakeGenericMethod(modelType);

            deleteMethod?.Invoke(null, new object[] { delList, dbContext }); // 🔧 deleteList: List<T>
        }

        if (envList.Count == 0)
            return;

        // 🔎 FIND EXISTING RECORDS BY Id
        var idsToCheck = envList.Cast<object>()
                                .Select(item => (int)idProp.GetValue(item)!)
                                .Where(id => id != 0)
                                .ToHashSet();

        var dbQueryable = ((IQueryable)dbSet).Cast<object>();
        var existingEntities = dbQueryable
            .AsEnumerable() // 🔄 Switch to in-memory to use LINQ
            .Where(e => idsToCheck.Contains((int)idProp.GetValue(e)!))
            .ToDictionary(e => (int)idProp.GetValue(e)!);

        // 🔧 LOOP to insert or update
        foreach (var item in envList)
        {
            var id = (int)idProp.GetValue(item)!;
            if (id != 0 && existingEntities.TryGetValue(id, out var existingItem))
            {
                dbContext.Entry(existingItem).CurrentValues.SetValues(item); // ✏️ update
            }
            else
            {
                dbContext.Entry(item).State = EntityState.Added; // ➕ add
            }
        }

        await dbContext.SaveChangesAsync();

        await Clients.All.SendAsync("DataSaved", "Data has been saved or updated.");
    }
    finally
    {
        _saveLock.Release();
    }
}
```

---

### 🧹 3. Generic Delete Method

```csharp
// 💡 STATIC helper to delete a List<T> from DB
private static void DeleteRecords<T>(List<T> deletedList, DbContext dbContext) where T : class, IHasId
{
    try
    {
        var idsToDelete = deletedList.Where(item => item.Id != 0).Select(item => item.Id).ToList();

        if (idsToDelete.Any())
        {
            var dbSet = dbContext.Set<T>();
            dbContext.Set<T>().RemoveRange(dbSet.Where(item => idsToDelete.Contains(item.Id)));
            dbContext.SaveChanges(); // 💾 Save after delete
        }
    }
    catch (Exception ex)
    {
        Console.Error.WriteLine($"[ERROR] {ex.Message}");
    }
}
```

---

### 🔍 4. GetFilteredData (backend)

```csharp
public async Task<List<Dictionary<string, object>>> GetFilteredData(string modelTypeName, string? titleText, string? spec)
{
    using var scope = _scopeFactory.CreateScope();
    var dbContext = scope.ServiceProvider.GetRequiredService<AppDbContext>();

    var modelType = AppDbConfig.GetModelTypeFromName(modelTypeName); // 📦 Convert name to Type
    if (modelType == null)
        throw new ArgumentException("Invalid model type name");

    // 🔧 Get DbSet<T> dynamically
    var dbSet = dbContext.GetType()
        .GetMethod("Set", Type.EmptyTypes)!
        .MakeGenericMethod(modelType)
        .Invoke(dbContext, null);

    var queryable = dbSet as IQueryable;
    if (queryable == null)
        throw new InvalidOperationException("Could not get queryable DbSet");

    // 🔍 Add WHERE filter using expression tree
    if (!string.IsNullOrEmpty(titleText))
    {
        var param = Expression.Parameter(modelType, "x");
        var specProp = modelType.GetProperty("Spec");
        if (specProp != null && specProp.PropertyType == typeof(string))
        {
            var propAccess = Expression.Property(param, specProp);
            var containsMethod = typeof(string).GetMethod("Contains", new[] { typeof(string) })!;
            var searchValue = Expression.Constant(titleText);
            var containsCall = Expression.Call(propAccess, containsMethod, searchValue);
            var lambda = Expression.Lambda(containsCall, param);

            var whereMethod = typeof(Queryable)
                .GetMethods()
                .First(m => m.Name == "Where" && m.GetParameters().Length == 2)
                .MakeGenericMethod(modelType);

            queryable = (IQueryable)whereMethod.Invoke(null, new object[] { queryable, lambda })!;
        }
    }

    // 🔄 ToListAsync dynamically
    var toListAsyncMethod = typeof(EntityFrameworkQueryableExtensions)
        .GetMethods()
        .First(m => m.Name == "ToListAsync" && m.GetParameters().Length == 2)
        .MakeGenericMethod(modelType);

    var task = (Task)toListAsyncMethod.Invoke(null, new object[] { queryable, CancellationToken.None })!;
    await task.ConfigureAwait(false);
    var result = task.GetType().GetProperty("Result")!.GetValue(task)!;

    // 🔄 Convert result → Dictionary<string, object> to return to client
    var list = new List<Dictionary<string, object>>();
    foreach (var item in (IEnumerable)result)
    {
        var dict = new Dictionary<string, object>();
        foreach (var prop in modelType.GetProperties(BindingFlags.Public | BindingFlags.Instance))
        {
            dict[prop.Name] = prop.GetValue(item) ?? "";
        }
        list.Add(dict);
    }

    return list;
}
```

---

### 🧭 5. AppDbConfig.cs – Model Type Resolver

```csharp
// 💡 This maps string names to real C# Types
// 🔧 Used so SignalR can tell the backend which model you're working with
public static class AppDbConfig
{
    public static Type? GetModelTypeFromName(string name)
    {
        return name switch
        {
            "EnvKoukanModel" => typeof(EnvKoukanModel), // ✅ Add more as needed
            _ => null
        };
    }
}
```

---

### ✅ Final Tips

| ✅ What to Do                                                 | 🧱 Why                                  |
| ------------------------------------------------------------ | --------------------------------------- |
| Add more `modelTypeName => typeof(MyModel)` in `AppDbConfig` | Allow more model types generically      |
| Make sure all models implement `IHasId`                      | Required for delete/update logic        |
| Use `typeof(T).Name` consistently                            | Syncs model type between front and back |
| Deserialize to `List<T>` using `MakeGenericType`             | Enables generic processing              |
| Use reflection + expressions to call EF Core methods         | Makes filtering/updating universal      |

---


# 🔧 Important CODE

```csharp
// 📦 Deserialize the raw JSON into List<modelType>
var envList = (IList)JsonConvert.DeserializeObject(envListRaw.GetRawText(), listType)!;
var delList = (IList)JsonConvert.DeserializeObject(delListRaw.GetRawText(), listType)!;
```

---

## 🧠 Understanding Each Component

### ✅ `envListRaw` and `delListRaw`

These are assumed to be of type `JsonElement` (part of `System.Text.Json`) and represent raw JSON data for each list — like:

```json
[
  {
    "ID": "20240508120000",
    "呼称": "基礎A1",
    "積算要否": "必要",
    ...
  },
  {
    "ID": "20240508120100",
    "呼称": "基礎A2",
    "積算要否": "不要",
    ...
  }
]
```

They are read earlier from a `JsonDocument`, maybe like this:

```csharp
var jsonDoc = JsonDocument.Parse(File.ReadAllText(filePath));
var root = jsonDoc.RootElement;
var envListRaw = root.GetProperty("envList");
```

At this point, `envListRaw` is a `JsonElement` holding the raw array structure.

---

### 🔍 `GetRawText()`

```csharp
envListRaw.GetRawText()
```

* This method **converts the `JsonElement` back into a raw JSON string**.
* It’s like saying: *“Give me the exact JSON string version of this JsonElement.”*
* Example output:

```csharp
string jsonText = envListRaw.GetRawText();
// Outputs: "[{\"ID\":\"20240508120000\",\"呼称\":\"基礎A1\",...}, {...}]"
```

Why is this needed?

> Because `JsonConvert.DeserializeObject<T>(string)` from **Newtonsoft.Json** expects a **string**, not a `JsonElement`.

---

### 🧰 `listType`

Earlier in the method, we dynamically construct a `List<T>` type using reflection:

```csharp
var listType = typeof(List<>).MakeGenericType(modelType);
```

Suppose `modelType = typeof(KutaiData)`.

Then `listType` becomes:

```csharp
typeof(List<KutaiData>)
```

So now we are ready to deserialize a string into a **List of any type** at runtime — this is what makes the method generic!

---

### 🧙‍♂️ `JsonConvert.DeserializeObject(...)`

```csharp
(IList)JsonConvert.DeserializeObject(envListRaw.GetRawText(), listType)!
```

Let’s break this down:

#### ✔ Step 1: Deserialization

```csharp
JsonConvert.DeserializeObject(envListRaw.GetRawText(), listType)
```

This means:

* “Take the JSON string and convert it into a `List<modelType>`.”
* For example: `List<KutaiData>`

#### ✔ Step 2: Cast to `IList`

```csharp
(IList) ...
```

Why `IList`?

* Because `List<T>` implements `IList`, and we don’t know the concrete `T` at compile time.
* Using `IList` lets us treat the list generically — we can loop over it, access `Count`, and use `Add`, etc.

#### ✔ Step 3: Null-forgiving `!`

```csharp
... )!
```

* The `!` tells the compiler: *“I know this won't be null — trust me.”*
* If the JSON is valid, this cast won't be null. But if you're unsure, better use a null check instead.

---

## ✅ Summary

| Component                                              | What It Does                                      |
| ------------------------------------------------------ | ------------------------------------------------- |
| `envListRaw.GetRawText()`                              | Converts `JsonElement` to raw JSON string         |
| `listType = typeof(List<>).MakeGenericType(modelType)` | Dynamically builds `List<modelType>`              |
| `JsonConvert.DeserializeObject(...)`                   | Parses the JSON into a strongly typed list        |
| Cast to `(IList)`                                      | Allows you to work generically with any `List<T>` |

---

### 🔄 Example Scenario

Assume:

* `modelType = typeof(KutaiData)`
* JSON looks like: `[{"ID":"123", "呼称":"基礎", "積算要否":"必要"}]`

Then:

```csharp
listType = typeof(List<KutaiData>);
string json = envListRaw.GetRawText(); // JSON string of the array
IList envList = JsonConvert.DeserializeObject(json, listType); // envList is List<KutaiData>
```

Now, you can loop:

```csharp
foreach (var item in envList)
{
    var data = (KutaiData)item;
    Console.WriteLine(data.呼称);
}
```

---

