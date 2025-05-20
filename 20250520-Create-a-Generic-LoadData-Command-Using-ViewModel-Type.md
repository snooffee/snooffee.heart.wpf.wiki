## 🧩 Overview

How to go from a type-specific method like:

```csharp
public async Task LoadDataToTable<potato>(Expression<Func<potato, bool>> filter)
```

to a **very generic version**:

```csharp
public async Task LoadDataToTable()
```

that works **dynamically for any model** set in your `viewModel`.


### Goal:

Make your method generic enough to:

* Dynamically load data of any model (e.g., `EnvDannetsuzaiModel`, `EnvAxbimuModel`, etc.)
* Without hardcoding types (`<potato>`)
* Still support expression filtering like `item => item.Deleteable != -1`

## ✅ 1. ViewModel Setup

This is **required** for the method to work correctly with reflection.

```csharp
public class EnvViewModel<T> where T : class
{
    public Type ModelType => typeof(T);

    public async Task<IEnumerable<T>> LoadTableDataAsync(Expression<Func<T, bool>> filter)
    {
	    try
	    {
		    // Retrieve the data asynchronously using the provided filter
		    var data = await GetJsonDataAsync(filter);

		    // Return the data after filtering
		    return data;
	    }
	    catch (Exception ex)
	    {
		    // Handle any exceptions and log them as necessary
		    Console.WriteLine($"Error loading table data: {ex.Message}");
		    return Enumerable.Empty<T>();  // Return an empty collection on error
	    }
    }
}
```

✅ The key is that `ModelType` and the method `LoadTableDataAsync(Expression<Func<T, bool>>)` must be defined.

---

## ✅ 2. Data Model Example

The model **must contain `Deleteable`** as a property.

```csharp
public class EnvDannetsuzaiModel
{
    public int ID { get; set; }
    public int Deleteable { get; set; }  // Required!
    public string Name { get; set; }
}
```

---

## ✅ 3. JSON Loader Example (optional for testing)

```csharp
public static class JsonLoader
{
    public static IEnumerable<T> LoadJson<T>()
    {
        return new List<T>
        {
            (T)Activator.CreateInstance(typeof(T))  // Example: dummy object
        };
    }
}
```

---

## ✅ 4. The Final Required Version of `LoadDataToTable`

This is **exactly what you requested**, no deviations:

```csharp
public async Task LoadDataToTable()
{
    try
    {
        LoadDataToUI?.Invoke();

        // Get the model type (like EnvDannetsuzaiModel)
        Type modelType = viewModel.ModelType;

        // Build the lambda: item => item.Deleteable != -1
        var parameter = Expression.Parameter(modelType, "item");
        var property = Expression.Property(parameter, "Deleteable");
        var constant = Expression.Constant(-1);
        var notEqual = Expression.NotEqual(property, constant);
        var lambda = Expression.Lambda(notEqual, parameter);

        // Call LoadTableDataAsync using reflection
        var method = viewModel
            .GetType()
            .GetMethod("LoadTableDataAsync");

        // Call it and get Task
        var task = (Task)method.Invoke(viewModel, new object[] { lambda });

        // Await the task
        await task.ConfigureAwait(false);

        // Extract result using dynamic
        dynamic taskResultProperty = task.GetType().GetProperty("Result").GetValue(task);

        // Bind result to DataGrid
        DataGrid.ItemsSource = taskResultProperty;
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Error loading data to table: {ex.Message}");
    }
}
```

---

## ✅ 5. UI Setup Example

```csharp
var dannetsuzaiVM = new EnvViewModel<EnvDannetsuzaiModel>();
tableView.InitializeTableControl("断熱材", dannetsuzaiVM);
await tableView.LoadDataToTable();
```

`viewModel` must be set to the correct instance and contain a valid `ModelType`.

---

## ✅ Summary

| ✅ Feature                               | ✅ Done |
| --------------------------------------- | ------ |
| No generics in `LoadDataToTable()`      | ✅      |
| Lambda: `item => item.Deleteable != -1` | ✅      |
| Use of `dynamic` for result             | ✅      |
| Full support for `ModelType`            | ✅      |
| Reflection-based invocation             | ✅      |


## Working Code
```csharp
public async Task LoadDataToTable()
{
    try
    {
        LoadDataToUI?.Invoke();

        // Get the model type (like EnvDannetsuzaiModel) from the viewModel
        Type modelType = viewModel.ModelType;

        // Create the lambda expression: item => item.Deleteable != -1
        var parameter = Expression.Parameter(modelType, "item");
        var property = Expression.Property(parameter, "Deleteable");
        var constant = Expression.Constant(-1);
        var notEqual = Expression.NotEqual(property, constant);
        var lambda = Expression.Lambda(notEqual, parameter);

        // Call LoadTableDataAsync using dynamic
        var task = (Task)viewModel
            .GetType()
            .GetMethod("LoadTableDataAsync")
            .Invoke(viewModel, new object[] { lambda });

        // Await the result
        await task.ConfigureAwait(false);

        // Get result from task
        dynamic taskResultProperty = task.GetType().GetProperty("Result").GetValue(task);
        DataGrid.ItemsSource = taskResultProperty;
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Error loading data to table: {ex.Message}");
    }
}
```