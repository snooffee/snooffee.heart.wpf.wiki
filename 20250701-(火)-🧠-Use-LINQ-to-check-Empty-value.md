# 🔍 *Learn how to use `.Where()` and `.Any()` in LINQ *

---

## 🚀 **What is LINQ?**

LINQ stands for:

> 🧠 **L**anguage **IN**tegrated **Q**uery

It’s a **way to search, filter, and find things** in lists, arrays, objects, etc., just like magic! 🪄

Instead of writing loops and ifs forever… LINQ does it for you!

---

## 🧰 **Our Tools: `.Where()` and `.Any()`**

We'll focus on:

* 🔎 **`.Where()`** – to **filter** what you want
* ❓ **`.Any()`** – to **check if anything matches**

Think of them like:

* `.Where()`: 🎣 "Show me the fish that are red!"
* `.Any()`: ✅ "Are there *any* red fish?"

---

## 🎯 **Real World Example: Checking for Missing Values in a Class**

You have a student like this:

```csharp
public class Student
{
    public string Name { get; set; }
    public double? MathScore { get; set; }
    public double? EnglishScore { get; set; }
    public double? ArtScore { get; set; }
}
```

You want to check if this student has **any missing scores** marked as `-999`.

---

## 🔥 **LINQ in Action (The Superpower Code)**

### 🧪 Scenario:

You want to:

* Find all score properties (Math, English, Art)
* Ignore anything that is not a score
* Skip checking `"ArtScore"` if the student is in "ArtClass-Free" mode
* See if any of those scores == `-999`

---

### ✅ Step-by-step Code:

```csharp
bool hasEmptyScore = student.GetType()
    .GetProperties()
    .Where(p =>
    {
        // 🎯 Only look at double or double? types (numbers)
        bool isScore = p.PropertyType == typeof(double) || p.PropertyType == typeof(double?);

        // 🖌️ Skip ArtScore if art class is free!
        if (p.Name == "ArtScore" && student.Name == "ArtClass-Free")
            return false;

        return isScore;
    })
    .Any(p =>
    {
        // ❓ Try to get the score (may be null)
        var value = p.GetValue(student) as double?;
        return value.HasValue && value.Value == -999;
    });
```

---

## 🧠 **Deep Explanation for Young Minds**

| Code 🧩                             | What It Does 📝                                           |
| ----------------------------------- | --------------------------------------------------------- |
| `.GetType().GetProperties()`        | Gets all the "boxes" (properties) inside `Student`        |
| `.Where(...)`                       | Filters the boxes: "Only check the ones that are numbers" |
| `p.PropertyType == typeof(double?)` | Checks if the box holds a **number that can be empty**    |
| `p.Name == "ArtScore"`              | This is checking if the box is named `"ArtScore"`         |
| `p.GetValue(student)`               | Peeks inside the box to see the score                     |
| `.Any(...)`                         | "Do **any** of the boxes have `-999`?" ✅ Yes or ❌ No      |

---

## 🖼️ **Illustration of the Flow**

```
🎒 Student
   ├── 📦 Name = "Tom"
   ├── 📦 MathScore = 95
   ├── 📦 EnglishScore = -999 ❗
   └── 📦 ArtScore = null

🔍 .Where(...)  → Keeps Math, English, Art (skips others)
❌ If student in ArtClass-Free → skips Art

🤔 .Any(...) → Checks if any score == -999
✅ Yes! So hasEmptyScore = true
```

---

## 🧑‍🏫 **How Would a Teacher Use This?**

"Show me all students who forgot to do **any** of their homework!"

```csharp
var studentsWithMissing = students
    .Where(s => s.GetType()
                 .GetProperties()
                 .Where(p => p.PropertyType == typeof(double?) && p.Name.EndsWith("Score"))
                 .Any(p => (double?)p.GetValue(s) == -999))
    .ToList();
```

---

## 🧠 **Quick Summary Cards**

| LINQ Feature | Meaning                    | Example               |
| ------------ | -------------------------- | --------------------- |
| `.Where()`   | 🎣 Find items that match   | `Where(x => x > 10)`  |
| `.Any()`     | ❓ Check if any match       | `Any(x => x == 5)`    |
| `.All()`     | ✅ Check if all match       | `All(x => x > 0)`     |
| `.Select()`  | 🎨 Transform each item     | `Select(x => x * 2)`  |
| `.ToList()`  | 📦 Make a list from result | `Where(...).ToList()` |

---

## 🧸 For Kids Summary

* `.Where()` is like: “🎯 Show me which toys are red.”
* `.Any()` is like: “❓ Do I have **any** broken toys?”
* LINQ makes C# super smart 🤓 so you can focus on **what** you want, not **how** to loop.

---

## 📘 Final Thought

> LINQ is like asking C#:
>
> **“Hey, find the stuff I want, skip the stuff I don’t, and tell me if anything’s weird!”**
>
> And C# will say: **“Sure thing, buddy!”** 🤖

---

## Example CODE
```csharp
bool hasEmptyValue = selectedItem.GetType()
    .GetProperties()
    .Where(p =>
    {
        // Only include double or double?
        bool isDoubleType = p.PropertyType == typeof(double) || p.PropertyType == typeof(double?);

        // Exclude Dim2 if ComboValue == str_enkei
        if (p.Name == "Dim2" &&
            (selectedItem as EnvKoukanModel)?.ComboValue == (string)Application.Current.Resources["str_enkei"])
        {
            return false;
        }

        return isDoubleType;
    })
    .Any(p =>
    {
        var value = p.GetValue(selectedItem) as double?;
        return value.HasValue && value.Value == AppDbConfig.EmptyValue;
    });


```