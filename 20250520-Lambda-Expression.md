
# 🎓 Teach WPF Control to Obey Every Parent with 🥔 Lambda Power!



## 🧩 What Are We Building?

> You have a **UserControl (child)** called `TableControl` that shows a list of data in a table.
> You also have **many windows or screens (parents)** that use this control — but **each parent has different data**!

We want to:

✅ Let the **parent** say *what kind of data to load* and *how to filter it*
✅ Let the **child** receive the instruction and load only that data
✅ Use 🥔 **lambda expressions** to pass this filtering logic from parent to child

---

## 🏗️ The Big Picture (Diagram) 🖼️

```
+-----------------------------+          👇 sends filter (like "Show only active")
|     Parent Window 1        | --------> TableControl.LoadDataToTable(lambda)
| Model: EnvAxbimuModel      |
+-----------------------------+

+-----------------------------+          👇 sends different filter
|     Parent Window 2        | --------> TableControl.LoadDataToTable(lambda)
| Model: UserModel           |
+-----------------------------+

     👇 both use...

+--------------------------------+
|         Shared TableControl    |
| Shows a table (DataGrid)       |
| Loads data based on filter     |
+--------------------------------+
```

---

## 🧠 Step-by-Step: What You Need to Know

### 🥔 Step 1: What is a Lambda Expression?

> It's like giving a little robot a job to do.

👦 You say:

```csharp
item => item.Deleteable != -1
```

👷 The robot does:

> "Look at each item. If `Deleteable` is NOT -1, keep it."

🧠 This is called a **lambda expression**.

---

### 🛠️ Step 2: What is `Expression<Func<T, bool>>`?

This is a **special box** 📦 that stores your robot's job (the lambda function) **so it can be used by a database**.

```csharp
Expression<Func<EnvAxbimuModel, bool>> filter = item => item.Deleteable != -1;
```

This says:
🗣️ “I'm giving you a rule to filter my data. Please keep this logic safely in a box.”

EF Core (your database helper) can **translate** this into SQL like:

```sql
WHERE Deleteable != -1
```

---

## 👶 Let's Build It!

---

### 🎯 1. The Model (like a recipe) 📘

```csharp
public class EnvAxbimuModel
{
    public string Name { get; set; }
    public int Deleteable { get; set; }
}
```

---

### 🧠 2. The ViewModel (your data helper) 🧙‍♂️

```csharp
public class MyViewModel
{
    public async Task<IEnumerable<T>> LoadTableDataAsync<T>(Expression<Func<T, bool>> filter) where T : class
    {
        try
        {
            using (var context = new YourDbContext())
            {
                return await context.Set<T>().Where(filter).ToListAsync();
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Error: {ex.Message}");
            return Enumerable.Empty<T>();
        }
    }
}
```

---

### 🪄 3. The Shared Child Control (`TableControl.xaml.cs`) 🧸

```csharp
public partial class TableControl : UserControl
{
    public dynamic viewModel;

    public void InitializeTableControl(string title, dynamic vModel)
    {
        viewModel = vModel;
        TitleLabel.Content = title;
    }

    public async Task LoadDataToTable<T>(Expression<Func<T, bool>> filter) where T : class
    {
        try
        {
            LoadDataToUI?.Invoke(); // Optional action before loading
            var data = await viewModel.LoadTableDataAsync(filter);
            DataGrid.ItemsSource = data;
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Error loading data: {ex.Message}");
        }
    }

    public event Action LoadDataToUI; // Optional: to refresh UI
}
```

---

### 🧑‍🎓 4. The Parent Calling the Child 🧑‍🏫

```csharp
public async Task LoadDataToTable()
{
    Expression<Func<EnvAxbimuModel, bool>> filter = item => item.Deleteable != -1;

    await TableControl.LoadDataToTable(filter);
}
```

💬 This is like saying:

> "Hey TableControl, go load only those items where `Deleteable` is not -1!"

---

## 🧃 Bonus Explanation: What Happens When You Run It?

1. You call `LoadDataToTable(filter)` from the parent 🚪
2. The child uses that filter to ask the database:

   > "Give me only the items where `Deleteable != -1`" 🗃️
3. The result is shown in the `DataGrid` 🧮

---

## 🧑‍🔧 Advanced: What If the Parent Has a Different Model?

Just pass a new model and filter:

```csharp
Expression<Func<UserModel, bool>> filter = user => user.IsActive;
await TableControl.LoadDataToTable(filter);
```

✅ The same child code works!

---

## 📚 Summary

| 💡 What                                      | ✅ Why                                             |
| -------------------------------------------- | ------------------------------------------------- |
| Lambda Expression                            | Short way to write filtering rules                |
| `Expression<Func<T, bool>>`                  | Allows EF Core to convert it to SQL               |
| Generic `<T>`                                | Makes `TableControl` reusable for all model types |
| `dynamic viewModel`                          | So the control can accept any view model          |
| `await viewModel.LoadTableDataAsync(filter)` | Executes database query                           |

---

## 🎉 Final Words

You now know how to:

* 🧠 Use lambda expressions
* 📦 Pass them safely with `Expression<Func<T, bool>>`
* 🧸 Share a smart control (`TableControl`) across different screens
* ⚡ Power your table with parent-defined logic

---
