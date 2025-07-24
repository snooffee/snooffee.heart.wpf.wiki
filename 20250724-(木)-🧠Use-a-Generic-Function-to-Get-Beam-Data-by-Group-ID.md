* ✅ Avoid hardcoding your model name (like `EnvKoukanBeamModel`)
* ✅ Use a **generic interface** (`IBeamData`) to get the data
* ✅ Call the function and convert the result to your real model


## 🧱 STEP 1: Define a Common Interface for All Beam Models

### 🧠 Why?

All your models (like `EnvKoukanBeamModel`, `EnvObikineBeamModel`, etc.) must follow a **common rule**, so we define a shared interface.

---

### ✅ Create this Interface (if not already exists):

```csharp
public interface IBeamData
{
    long GroupId { get; set; }  // 🧩 This is the key property we use for filtering
}
```

---

### ✅ Make your model implement it:

```csharp
public class EnvKoukanBeamModel : IBeamData
{
    public long GroupId { get; set; }
    public string Label { get; set; }
    // ... other properties ...
}
```

---

> 🎓 Tip: Every beam model that you want to support must `: IBeamData`

---

## 🏗️ STEP 2: Create a Static Holder for the Function

This is where we keep the **GetBeamDataByGroupId** method for anyone to assign.

---

### ✅ Code it like this:

```csharp
public static class Beam
{
    // 💡 A function that takes a group ID and returns list of beam data
    public static Func<long, Task<List<IBeamData>>>? GetBeamDataByGroupId;
}
```

> 📦 This allows you to **store any logic** to get beam data, and use it globally.

---

## 🪄 STEP 3: Assign the Function — Without Hardcoding the Model 🎉

Let’s say you have a ViewModel like this:

```csharp
private EnvKoukanBeamViewModel? viewModelBeam;
```

Inside that ViewModel, there is:

```csharp
public List<EnvKoukanBeamModel> potatoItems { get; set; }
```

Now let’s **assign the function** using a lambda (`=>`) with `Cast<IBeamData>()`

---

### ✅ Do this in your setup (e.g., on window loaded or init):

```csharp
Beam.GetBeamDataByGroupId = async (long groupId) =>
{
    return viewModelBeam?.potatoItems?
        .Where(item => item.GroupId == groupId)         // 🍳 Filter
        .Cast<IBeamData>()                               // 🔄 Cast to interface
        .ToList() ?? new List<IBeamData>();              // 🛑 Return empty if null
};
```

> ❌ No hardcoding `EnvKoukanBeamModel` in return type!

---

## 📦 STEP 4: Call the Function Anywhere in the App 🚀

You can call it like this:

```csharp
var data = await Beam.GetBeamDataByGroupId?.Invoke(groupId);
```

It will give you:

```csharp
List<IBeamData> data
```

---

## 🎭 STEP 5: Convert Back to the Real Model When Needed 🎯

Because `data` is now a list of `IBeamData`, you can convert it back:

### 🧠 Example:

```csharp
var realModels = data?.OfType<EnvKoukanBeamModel>().ToList();
```

Or for other types:

```csharp
var obikineModels = data?.OfType<EnvObikineBeamModel>().ToList();
```

---

## ✅ Bonus: Inside a Generic Method (for experts) 🧪

If you’re using generic methods:

```csharp
public async Task<List<T>> LoadBeamsAsync<T>() where T : IBeamData
{
    var data = await Beam.GetBeamDataByGroupId?.Invoke(groupId);
    return data?.OfType<T>().ToList() ?? new List<T>();
}
```

---

## 🏁 Final Notes

| 🧩 Component                        | ✅ Purpose                                  |
| ----------------------------------- | ------------------------------------------ |
| `IBeamData`                         | Interface that all beam models follow      |
| `Func<long, Task<List<IBeamData>>>` | Stores the async filter logic              |
| `.Cast<IBeamData>()`                | Makes all models behave like the same type |
| `.OfType<T>()`                      | Gets back your original model when needed  |

---

## 🧃 Summary

🌟 This pattern helps you:

* Avoid hardcoding class names everywhere
* Keep logic reusable for all beam models
* Pass model-specific ViewModels without violating separation of concerns

---