To auto-increment the `Order` property in your `EnvSepaatamaModel`, you need to assign the value **programmatically** whenever you **create or add a new item** — because:

* `int Order` is **not an identity column** (like `Id`)
* You're working with a **view model**, not a database context that supports auto-increment natively

---

## ✅ Goal

When a new `EnvSepaatamaModel` is added:

* It should automatically get an `Order` value that is `Max(Order) + 1` from the existing items.

---

## ✅ Step-by-Step Solution

### 🧱 1. Get the max order and add one

When adding a new item to the collection (e.g., in `AddNewClicked` method), do this:

```csharp
public async void AddNewSepaatamaClicked(object sender, RoutedEventArgs e)
{
    if (TableControl.DataGrid.ItemsSource is List<EnvSepaatamaModel> items)
    {
        // ✅ Get next order (max + 1)
        int nextOrder = items.Any() ? items.Max(i => i.Order) + 1 : 1;

        var newItem = new EnvSepaatamaModel
        {
            Id = Guid.NewGuid().GetHashCode(), // or handled by DB
            Title = $"New Item {nextOrder}",
            Spec = "Default Spec",
            Order = nextOrder,
            Deleteable = 1,
            LastModified = DateTime.Now
        };

        // Add item to list
        items.Add(newItem);

        // Optional: add to database or mark as pending save
        await viewModel.AddtoTempDatabase(new List<EnvSepaatamaModel> { newItem });

        // Refresh table UI
        TableControl.LoadDataToTable();
    }
}
```

---

## 💡 Notes

### 🔢 Why not use `[DatabaseGenerated(DatabaseGeneratedOption.Identity)]`?

That attribute only works for `Id` or primary keys **in the database**. Your `Order` is a **business logic field**, so you control it manually in memory.

---

### ✅ If using SQLite or EF Core and want DB-level auto-increment:

You can mark it with:

```csharp
[DatabaseGenerated(DatabaseGeneratedOption.Identity)]
public int Order { get; set; }
```

But **only works if**:

* You're using EF Core
* `Order` column is set as `AUTOINCREMENT` in your database schema

Otherwise, handle it via C# logic as shown above.

---

### 🧼 Optional: Add helper method

You can create a static method in a helper class:

```csharp
public static int GetNextOrder<T>(List<T> list, Func<T, int> selector)
{
    return list.Any() ? list.Max(selector) + 1 : 1;
}
```

Use it like:

```csharp
int nextOrder = GetNextOrder(items, x => x.Order);
```

---

