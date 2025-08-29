## 🎯 Goal

Change this:

```csharp
var dxfWindow = new DxfView();
dxfWindow.Show();
dxfWindow.Dispatcher.InvokeAsync(() => new ImportDxfData(dxf, dxfWindow.TargetCanvas));
```

into this:

```csharp
new DxfView().Also(w => { w.Show(); w.Dispatcher.InvokeAsync(() => new ImportDxfData(dxf, w.TargetCanvas)); });
```

---

## 🪜 Step 1: What is an Extension Method?

* An **extension method** in C# is like giving a **new superpower** to an existing class without editing that class.
* Example: imagine you bought a toy car. Normally, it can only roll forward.
  If you tape a balloon to it, now it can fly 🚀.
  The balloon is like an **extension** → extra ability, same toy car.

So here, we are giving **all objects** (like `DxfView`, `Button`, `TextBox`, etc.) a new “superpower” called `Also`.

---

## 🪜 Step 2: Create a new static class

In your project, create a new file called `ObjectExtensions.cs`.

Inside, write:

```csharp
using System;

namespace YourNamespaceHere
{
    // A "toolbox" for extra powers
    public static class ObjectExtensions
    {
        // Our new superpower: "Also"
        public static T Also<T>(this T obj, Action<T> action)
        {
            // action = what you want to do with the object
            action(obj);

            // return the same object so you can keep using it
            return obj;
        }
    }
}
```

---

## 🪜 Step 3: Understand the `Also` code

Let’s break it down:

```csharp
public static T Also<T>(this T obj, Action<T> action)
```

* `public static` → can be used anywhere.
* `<T>` → means it works for **any type** (generic).
  Example: `DxfView`, `Button`, `TextBox` … anything.
* `(this T obj, Action<T> action)` → special syntax:

  * `this T obj` = the object we are giving a superpower to.
  * `Action<T>` = a piece of code that *does something* with that object.

Inside the method:

```csharp
action(obj);   // do something with the object
return obj;    // give the object back
```

So `Also` means:
👉 “Take an object, do something with it, then give it back unchanged.”

---

## 🪜 Step 4: Use the new superpower

Now we can rewrite your code.

### Original:

```csharp
var dxfWindow = new DxfView();
dxfWindow.Show();
dxfWindow.Dispatcher.InvokeAsync(() => new ImportDxfData(dxf, dxfWindow.TargetCanvas));
```

### With `Also`:

```csharp
new DxfView().Also(w =>
{
    w.Show(); 
    w.Dispatcher.InvokeAsync(() => new ImportDxfData(dxf, w.TargetCanvas));
});
```

---

## 🪜 Step 5: Understand the one-liner

* `new DxfView()` → make a new window.
* `.Also(w => { ... })` → call our new extension method.
* Inside `{ ... }`:

  * `w.Show();` → show the window.
  * `w.Dispatcher.InvokeAsync(() => new ImportDxfData(dxf, w.TargetCanvas));` → tell WPF to import and draw your DXF file on that window’s canvas.

So `Also` acts like a helper that lets you create an object and immediately do setup work on it **without writing extra variables**.

---

## 🎉 Final Result

✅ Clean, one-liner code:

```csharp
new DxfView().Also(w => { w.Show(); w.Dispatcher.InvokeAsync(() => new ImportDxfData(dxf, w.TargetCanvas)); });
```

---

## 📌 Super Simple Analogy for Kids

* Think of `new DxfView()` as **buying a new toy robot**.
* `Also(...)` is like saying:
  “Hey, before I play with it, I want to **turn it on** and **put batteries in**.”
* After setup, the robot is still the same robot, just ready to use.

---

# **method chaining** (like `.Select().Where().ToList()` in LINQ).


## 🪜 Step 1: Our current `Also`

```csharp
public static class ObjectExtensions
{
    public static T Also<T>(this T obj, Action<T> action)
    {
        action(obj);
        return obj;
    }
}
```

Notice the key part:
👉 It **returns the same object** (`return obj;`).

That’s why you can keep calling more methods on the same object.

---

## 🪜 Step 2: Example without chaining

Right now you can do this:

```csharp
new DxfView().Also(w =>
{
    w.Show();
    w.Dispatcher.InvokeAsync(() => new ImportDxfData(dxf, w.TargetCanvas));
});
```

Works fine. But what if you want **another setup** after that?
You’d need another `Also`.

---

## 🪜 Step 3: Method chaining with `Also`

Because `Also` returns the same object, you can chain calls:

```csharp
new DxfView()
    .Also(w => w.Show())
    .Also(w => w.Title = "DXF Viewer")
    .Also(w => w.Dispatcher.InvokeAsync(() => new ImportDxfData(dxf, w.TargetCanvas)));
```

---

## 🪜 Step 4: How it runs

The compiler expands this into:

```csharp
var temp1 = new DxfView();
ObjectExtensions.Also(temp1, w => w.Show());
ObjectExtensions.Also(temp1, w => w.Title = "DXF Viewer");
ObjectExtensions.Also(temp1, w => w.Dispatcher.InvokeAsync(() => new ImportDxfData(dxf, w.TargetCanvas)));
```

So it’s always the same object being passed through the chain.

---

## 🪜 Step 5: Analogy for kids 🧒

* Think of your robot again 🤖.
* First, you buy it: `new DxfView()`.
* Then you give it a hat: `.Also(r => r.PutOnHat())`.
* Then shoes: `.Also(r => r.PutOnShoes())`.
* Then a backpack: `.Also(r => r.PutOnBackpack())`.

You’re always working on **the same robot**, just giving it more and more stuff.

---

## ✅ Final Example in Your Case

Here’s a nice chained version:

```csharp
new DxfView()
    .Also(w => w.Show())
    .Also(w => w.Title = "My DXF Window")
    .Also(w => w.Dispatcher.InvokeAsync(() => new ImportDxfData(dxf, w.TargetCanvas)));
```

Looks clean, reads top-to-bottom like a to-do list ✅.



Do you want me to also show you how to make a **Let** extension (like Kotlin’s `let`) so you can transform the object mid-chain (e.g. `.Let(w => w.TargetCanvas)`)? That would make your DXF import even neater.


---

## 🔹 About the Class Name `ObjectExtensions`

* The class name \*\*`ObjectExtensions` is **not fixed by Microsoft**.
* You can call the class **anything you like** (e.g. `MyHelpers`, `FluentExtensions`, `MagicTools`, etc.).

But in C# projects, it’s a common convention to name the class **`SomethingExtensions`** because:

1. It makes it clear that this class contains **extension methods**.
2. Visual Studio will show them grouped that way in IntelliSense (auto-complete).

So:

```csharp
public static class ObjectExtensions
{
    public static T Also<T>(this T obj, Action<T> action)
    {
        action(obj);
        return obj;
    }
}
```

is just a **convention** → you could rename it:

```csharp
public static class MyFluentHelpers { ... }
```

and it would still work perfectly.

---

## 🔹 Why `static`?

* Extension methods **must** be inside a **static class** (this is required by C#).
* So `ObjectExtensions` (or whatever name you pick) **must be `static`**.
* That’s the only thing Microsoft “fixes” → the rule that extension methods live in `static` classes.

---

✅ So in short:

* **Title**: “How to Simplify Object Initialization in C# Using an `Also` Extension Method”
* **Class name**: You can name it whatever you want, `ObjectExtensions` is just a friendly convention.

---

Excellent question 👍 — and this is the part that usually feels like **“magic”** when you first see it. Let’s break it down carefully.

---

## 🪄 Why you don’t see `ObjectExtensions` in your code

When you write:

```csharp
new DxfView().Also(w => { w.Show(); w.Dispatcher.InvokeAsync(() => new ImportDxfData(dxf, w.TargetCanvas)); });
```

You never mention `ObjectExtensions`.
But **C# automatically looks for extension methods** in any `static` class inside namespaces you `using`.

---

## 🪜 Step 1: How extension methods are discovered

Let’s say you have:

```csharp
namespace MyHelpers
{
    public static class ObjectExtensions
    {
        public static T Also<T>(this T obj, Action<T> action)
        {
            action(obj);
            return obj;
        }
    }
}
```

Now, if your file has:

```csharp
using MyHelpers;
```

Then when the compiler sees:

```csharp
new DxfView().Also(...)
```

it thinks:

1. Does `DxfView` itself have a method named `Also`? ❌ No.
2. Do any **extension methods** apply to `DxfView`? ✅ Yes, `Also<T>(...)` matches because it works on `this T`.
3. Then it treats it as if you had written:

   ```csharp
   ObjectExtensions.Also(new DxfView(), w => { ... });
   ```

So even though you don’t see `ObjectExtensions`, the compiler “rewrites” your call to use it.

---

## 🪜 Step 2: Proof with IntelliSense

If you hover over `.Also` in Visual Studio, it will say:

```
T ObjectExtensions.Also<T>(this T obj, Action<T> action)
```

That shows you that it really comes from your `ObjectExtensions` class.

---

## 🪜 Step 3: Analogy

Think of it like this:

* Normally, your toy robot only has buttons A, B, C.
* You add a **remote control** (extension).
* Now when you press the new button D, the robot acts like it always had it.
* You don’t have to touch the robot → the extension is “outside”, but the robot listens to it if the remote control is nearby.

In C#, the “remote control being nearby” = `using MyHelpers;`

---

## ✅ Summary

* `ObjectExtensions` is never called directly by you.
* The compiler finds it automatically if:

  1. It’s a `static` class.
  2. It has an extension method (`this T ...`).
  3. The namespace is included with `using ...`.
* Behind the scenes, your one-liner:

  ```csharp
  new DxfView().Also(...)
  ```

  is rewritten by the compiler into:

  ```csharp
  ObjectExtensions.Also(new DxfView(), w => { ... });
  ```

---

# Samples Usage
```csharp
public static async Task CopyTableAsync(Type type, string tempDbPath) 
{ 
   string tableName = GetTableNameByTypeFromDbSet(type); 
   await CreateTempTableAsync(type, tempDbPath, tableName); 
   var dataList = await FetchDataFromMainDbAsync(type); 
   await InsertDataIntoTempDbAsync(type, dataList); 
}


public static async Task CopyTableAsync(Type type, string tempDbPath)
{
    // Step 1: Get table name (sync)
    string tableName = GetTableNameByTypeFromDbSet(type);

    // Step 2: Create temp table (async) → use AlsoAsync for chaining next step
    await CreateTempTableAsync(type, tempDbPath, tableName)
        .Run(_ => FetchDataFromMainDbAsync(type)
            .RunAsync(dataList => InsertDataIntoTempDbAsync(type, dataList))
        );
}

```
```csharp
public static async Task InsertDataIntoTempDbAsync(Type type, IEnumerable<object> data)
{
    var method = typeof(DbHelper)
        .GetMethod(nameof(InsertAsync))
        ?.MakeGenericMethod(type);

    foreach (var item in data)
    {
        await (Task)method.Invoke(null, new object[] { item, "potato" });
    }
}


public static async Task InsertDataIntoTempDbAsync(Type type, IEnumerable<object> data)
{
    var method = typeof(DbHelper)
        .GetMethod(nameof(InsertAsync))
        ?.MakeGenericMethod(type);

    await Task.WhenAll(data.Select(item =>
        ((Task)method.Invoke(null, new object[] { item, "potato" }))
            .RunAsync(() => Task.CompletedTask) // Just to use Also; not really needed for plain Task
    ));
}


```
```csharp
public static async Task UpdateDatabaseEFAsync<potato>(IEnumerable<potato> items, string? dbKey = null)
where potato : class, IHasId, new()
{
    if (items == null || !items.Any())
        return;

    await DbContextHelper.UseTempDbContextAsync(async context =>
    {
        var set = context.Set<potato>();
        var itemList = items.ToList();

        var existingMap = await GetExistingEntityMapAsync(set, itemList);
        var newItems = GetNewItems(itemList, existingMap);
        await InsertNewItemsAsync(set, newItems);

        UpdateExistingItems(context, itemList, existingMap);
    });
}

```

