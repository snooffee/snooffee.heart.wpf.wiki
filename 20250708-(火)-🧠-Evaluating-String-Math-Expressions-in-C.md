## 🔷 **“How to Evaluate Math Expressions from Strings in C# with `DataTable.Compute`”**


### 🧠 What Is `DataTable.Compute`?

`DataTable.Compute` is a built-in method in the .NET Framework that allows you to evaluate a **string expression** as if it were part of a **SQL-like calculation**. It's a convenient way to **evaluate simple mathematical formulas stored as strings**, like `"200+100"` or `"300-50"`.

This method is part of the `System.Data` namespace and was originally intended for use in evaluating expressions in `DataTable` columns—but we can also use it for **evaluating string-based math**.

---

### ✅ Why Do We Need It?

In many applications (like CAD systems, form inputs, or user-generated settings), users might enter formulas instead of raw numbers:

| Input        | Meaning        |
| ------------ | -------------- |
| `"300"`      | Just a number  |
| `"200+100"`  | A formula      |
| `"600/3"`    | Division       |
| `"2*50+100"` | Multiply + Add |

If we try to convert these strings directly using `double.Parse`, we'll get an error:

```csharp
double.Parse("200+100"); // ❌ FormatException
```

Instead, we can **evaluate the expression first**, then parse the result.

---

### 🔧 How to Use `DataTable.Compute`

#### 🪛 Step 1: Import the Namespace

```csharp
using System.Data;
```

---

#### 🪛 Step 2: Create a Utility Method

```csharp
public static class MathHelper
{
    public static double EvaluateFormula(string formula)
    {
        try
        {
            var result = new DataTable().Compute(formula, null);
            return Convert.ToDouble(result);
        }
        catch
        {
            // You can log or throw a detailed error here
            return 0;
        }
    }
}
```

This method:

* Takes a string like `"200+100"`
* Uses `DataTable.Compute` to evaluate it
* Converts the result to `double`

---

#### 🧪 Step 3: Example Usage

```csharp
string _length = "200+100";
double evaluatedLength = MathHelper.EvaluateFormula(_length);
double gap1 = Math.Round(evaluatedLength / 3, 2);

Console.WriteLine(gap1); // Output: 100.00
```

---

### 🧮 What Kind of Expressions Are Supported?

`DataTable.Compute` supports basic math operators:

| Operator | Description    | Example      | Result |
| -------- | -------------- | ------------ | ------ |
| `+`      | Addition       | `200+100`    | 300    |
| `-`      | Subtraction    | `500-150`    | 350    |
| `*`      | Multiplication | `20*5`       | 100    |
| `/`      | Division       | `600/3`      | 200    |
| `()`     | Parentheses    | `(100+50)*2` | 300    |

#### ❌ Unsupported:

* Functions like `Math.Sin()`, `Math.Pow()`
* Variables like `A + 100`
* Custom operators or logic

For advanced needs, use [NCalc](https://github.com/sklose/NCalc2), Flee, or Roslyn scripting.

---

### ⚠️ Notes & Security

* **Never evaluate untrusted input** with this in a server or public web environment without validation. It’s limited, but still executes expressions.
* Only use this for **trusted or local desktop app scenarios**, like WPF CAD or tools.

---

### ✅ Summary

| ✅ What You Learned          | 💡                                               |
| --------------------------- | ------------------------------------------------ |
| What `DataTable.Compute` is | A built-in evaluator for expressions             |
| Why you need it             | To evaluate string formulas like `"200+100"`     |
| How to use it               | Use `new DataTable().Compute(formula, null)`     |
| When to use it              | When users can input math expressions as strings |
| Limitations                 | Only basic arithmetic, no functions or variables |

---

