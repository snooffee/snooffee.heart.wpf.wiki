🔧 *Using `JsonNumberHandling` with `System.Text.Json` — Safe and Simple*

---

## 🎯 What Problem Are We Solving?

You saw this scary error:

> ❌ `System.Text.Json.JsonException: The JSON value could not be converted to System.String. Path: $[0].IdTemp`

This means:

* Your **backend is expecting a string**, like `"IdTemp": "1234"`
* But the **frontend sends a number**, like `"IdTemp": 1234`

And JSON says: “Hey! You told me this is a string, but I got a number!” 😠

---

## 🧠 Why Does This Happen?

By default, `System.Text.Json` is very strict:

> “If I see a number, it goes into an `int` or `float`. If I see quotes, it goes into a `string`. I don’t mix them!”

That’s why your `string IdTemp` in C# can’t accept a number **without help**.

---

## ✅ How We Fix This

We’ll teach JSON to be a little flexible. Like this:

> “It’s okay if you give me a number... I’ll treat it like a string.”

### We do this in 2 places:

1. ✅ On the **backend model**, using `[JsonNumberHandling]` 🏷️
2. ✅ On the **frontend**, using `JsonSerializerOptions` 📦

Let’s do it together. Step by step. 👇

---

## 🛠️ Step 1: Backend – Add `[JsonNumberHandling]` to Model

In your `.cs` class where the model is defined, update like this:

```csharp
using System.Text.Json.Serialization;

public class YourModel
{
    // 🏷️ Tell the deserializer: "If this comes as a number, it's okay. Treat it like a string."
    [JsonNumberHandling(JsonNumberHandling.AllowReadingFromString)]
    public string IdTemp { get; set; }

    // other properties...
}
```

🧑‍🏫 **Explanation**:

* This means: even if the JSON has `12345` (number), the backend will treat it like `"12345"` (string).
* You can still receive `"12345"` as a normal string too.

---

## 🛠️ Step 2: Frontend – Set JsonSerializerOptions

Now, on the frontend (where you serialize or deserialize), use this option:

```csharp
var options = new JsonSerializerOptions
{
    // 📦 This tells JSON: "Always write numbers as strings when serializing."
    NumberHandling = JsonNumberHandling.AllowReadingFromString | JsonNumberHandling.WriteAsString,
    PropertyNamingPolicy = JsonNamingPolicy.CamelCase // optional
};

// 🎯 Example: Deserialize incoming JSON string
var data = JsonSerializer.Deserialize<List<YourModel>>(jsonString, options);
```

🧑‍🏫 **Explanation**:

* ✅ `AllowReadingFromString`: Accepts numbers even if your model uses `string`
* ✅ `WriteAsString`: Ensures that when you send data, numbers inside strings will be **quoted** (`"123"`) — great for compatibility
* 💡 Optional `CamelCase` ensures property names match JavaScript-style (`idTemp` instead of `IdTemp`)

---

## 🧪 Step 3: Test JSON

✅ Now, whether your frontend sends:

```json
[
  { "idTemp": 12345 }
]
```

or

```json
[
  { "idTemp": "12345" }
]
```

It will work 🎉

---

## 🛑 Important Notes

🚫 You **cannot** solve this with just `JsonSerializerOptions` — you **must** also use `[JsonNumberHandling]` on the model. Otherwise, it still fails when binding to a `string`.

✅ Do **not** use `Newtonsoft.Json` unless your full system is based on it — it may return `null` if not set up properly with `ASP.NET Core`.

---

## 🧠 Bonus: If You Use ASP.NET Core API (Controller)

You can globally allow this for all string properties using a custom converter — but that’s for advanced usage. The current way is clean, explicit, and safe ✅

---

## 🏁 Final Code Snapshot (Recap)

### 🔙 Backend Model

```csharp
using System.Text.Json.Serialization;

public class YourModel
{
    [JsonNumberHandling(JsonNumberHandling.AllowReadingFromString)]
    public string IdTemp { get; set; }

    public string Name { get; set; }
}
```

### 🔜 Frontend Deserialization

```csharp
var options = new JsonSerializerOptions
{
    NumberHandling = JsonNumberHandling.AllowReadingFromString | JsonNumberHandling.WriteAsString,
    PropertyNamingPolicy = JsonNamingPolicy.CamelCase
};

var data = JsonSerializer.Deserialize<List<YourModel>>(jsonString, options);
```

---

## 💬 Summary (For Kids 🎒)

| ✅ What We Want                           | ✅ What We Did                          |
| ---------------------------------------- | -------------------------------------- |
| Accept `"123"` and `123` into a `string` | Add `[JsonNumberHandling]` to property |
| Avoid JSON errors                        | Use `JsonSerializerOptions`            |
| Not use Newtonsoft                       | Done! 🎉                               |

---

