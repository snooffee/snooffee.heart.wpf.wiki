👨‍🏫 **Purpose**:
This method updates one or more rows (records) in a database **based on some search conditions** and **new values** you want to change.

## 🧠 Signature Breakdown

```csharp
public async Task UpdateDatabase<T>(Dictionary<string, object> updatedValues, Dictionary<string, object> conditions, string? dbKey = null) where T : class
```

* 🧩 `T` means **any class** (like `Person`, `Product`, `Student`) — a **generic type**.
* 🧾 `updatedValues`: What you want to change (e.g. `{ "Name": "John", "Age": 10 }`)
* 🕵️ `conditions`: What to search for (e.g. `{ "ID": 1 }`)
* 🗄️ `dbKey`: The database key (if needed to choose the right database)
* 🔁 `async`: This method runs **asynchronously**, so it won’t freeze your app’s screen.

---

## 🔍 Full Code With Detailed Explanations & Comments

```csharp
public async Task UpdateDatabase<T>(
    Dictionary<string, object> updatedValues,
    Dictionary<string, object> conditions,
    string? dbKey = null
) where T : class
{
    try
    {
        // 💾 Step 1: Create a connection to the database using your DbContext
        using var dbContext = new AppDbContext(dbKey);

        // 🔍 Step 2: Get the table that matches the model class T
        var query = dbContext.Set<T>().AsQueryable();

        // 🔎 Step 3: Apply filters dynamically (like WHERE ID = 1 AND Name = "John")
        foreach (var condition in conditions)
        {
            var parameter = Expression.Parameter(typeof(T), "x"); // 👈 create variable "x"
            var property = Expression.Property(parameter, condition.Key); // 👈 get property like x.ID
            var constant = Expression.Constant(condition.Value); // 👈 value to compare like 1
            var equality = Expression.Equal(property, Expression.Convert(constant, property.Type)); // x.ID == 1
            var lambda = Expression.Lambda<Func<T, bool>>(equality, parameter); // x => x.ID == 1

            query = query.Where(lambda); // apply filter to query
        }

        // 📦 Step 4: Fetch all records that match the conditions
        var matchedEntities = await query.ToListAsync();

        // 🚫 Step 5: If nothing was found, show a message and stop
        if (matchedEntities.Count == 0)
        {
            MessageBox.Show("No records found matching the given conditions.", "Notice", MessageBoxButton.OK, MessageBoxImage.Information);
            return;
        }

        // 🛠️ Step 6: For each matching item in the database, update the values
        foreach (var entity in matchedEntities)
        {
            foreach (var update in updatedValues)
            {
                // 🧩 Get the property info of the class
                var property = typeof(T).GetProperty(update.Key);
                if (property != null && property.CanWrite) // Check if it exists and can be written
                {
                    object? convertedValue = null;
                    var targetType = property.PropertyType;

                    try
                    {
                        // ✅ Step 6a: Convert the new value to the correct type
                        if (targetType.IsGenericType && targetType.GetGenericTypeDefinition() == typeof(Nullable<>))
                        {
                            // Handle Nullable<T> types like int?, double?, etc.
                            if (update.Value == null || string.IsNullOrWhiteSpace(update.Value.ToString()))
                            {
                                convertedValue = null;
                            }
                            else
                            {
                                var innerType = Nullable.GetUnderlyingType(targetType)!;
                                convertedValue = Convert.ChangeType(update.Value, innerType);
                            }
                        }
                        else
                        {
                            // Convert for regular types like int, string, etc.
                            convertedValue = Convert.ChangeType(update.Value, targetType);
                        }

                        // 📝 Step 6b: Set the new value to the object
                        property.SetValue(entity, convertedValue);
                    }
                    catch (Exception ex)
                    {
                        // 🧯 If something went wrong while converting
                        MessageBox.Show($"Error setting property '{update.Key}': {ex.Message}", "Conversion Error", MessageBoxButton.OK, MessageBoxImage.Error);
                    }
                }
            }
        }

        // 💾 Step 7: Save the changes to the database asynchronously
        await dbContext.SaveChangesAsync();
    }
    catch (Exception ex)
    {
        // 🧯 Step 8: If anything crashes, show error
        MessageBox.Show($"Error updating DATA: {ex.Message}", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
    }
}
```

---

## 🎯 Real-Life Example

Let’s say you have this data:

```json
{ "ID": 5, "Name": "Anna", "Age": 7 }
```

And you run:

```csharp
await UpdateDatabase<Student>(
    updatedValues: new Dictionary<string, object>
    {
        { "Name", "Elsa" },
        { "Age", 8 }
    },
    conditions: new Dictionary<string, object>
    {
        { "ID", 5 }
    }
);
```

The method will:

1. Look for the row where ID = 5
2. Change Name to "Elsa" and Age to 8
3. Save it to the database 💾

---


## 📚 Easy Words Summary for Kids

Imagine you're the class monitor 👩‍🏫 and you need to:

* **Find students (records)** with ID = 5 (📋).
* **Change their name to Elsa and age to 8 (✏️).**
* **Tell the teacher (database)** you made those changes (📩).

That’s what this method is doing — **finding, changing, and saving data in a safe way!** 💡

---

