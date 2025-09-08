# Example 1
```csharp
if (data.Any())
{
    var model = data.First();
    model.EndInit();
    DataContext = model;
}
```
```csharp
if (data.FirstOrDefault() is { } model)
{
    model.EndInit();
    DataContext = model;
}

```