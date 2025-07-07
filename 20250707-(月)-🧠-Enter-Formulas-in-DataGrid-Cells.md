✅ Let users enter numeric values or **simple formulas** (e.g., `600/3`)
✅ Automatically **calculate Gap1 and Gap2** based on `Qty` and `Length`
✅ Build this in a **WPF DataGrid** using `TextBox`, converters, and binding
✅ Use the calculated values to draw a visual beam structure in a `Canvas`

---

## 🏗️ Step 1: 💡 Understand the Model `EnvPanelModel`

This class stores all the information we need for **each row** in our `DataGrid`.

### 📦 Fields

```csharp
private string _length, _width, _height, _thickness, _thickness2;
private string _gap1, _gap2;
private int _qty;
```

> ❗ All numeric data like `Length` and `Gap1` are actually stored as `string`, so users can input things like `"600/3"` instead of `200`.

### 🎯 Properties for Display

```csharp
public double? Length { get => GetDoubleProperty(...); set => SetDoubleProperty(...); }
public string LengthText { get => GetTextProperty(...); set => SetTextProperty(...); }
```

This pattern is repeated for all properties like `Gap1`, `Gap2`, `Height`, `Width`.

> 🔧 `GetDoubleProperty` internally **parses the string value** and returns a double, using something like `Convert.ToDouble(EvaluateFormulaString(...))`.

---

## 🎨 Step 2: 🖊️ Let the User Input a Formula in the DataGrid

### 🔢 Editable Cell Example – Length Column

```csharp
new DataGridTemplateColumn
{
    Header = "Length",
    CellTemplate = TemplateHelper.CreateTextBlockTemplate("Length", zeroConverter),
    CellEditingTemplate = TemplateHelper.CreateValidatedTextBoxTemplate("LengthText", null, zeroConverter)
}
```

### 📘 Explanation:

| 🔍 What                               | 💡 Meaning                                             |
| ------------------------------------- | ------------------------------------------------------ |
| `Length`                              | Bound to display `double?` value (from parsed formula) |
| `LengthText`                          | Bound to the user input (formula or number as text)    |
| `zeroConverter`                       | Shows `""` instead of `0` to keep UI clean             |
| `CreateValidatedTextBoxTemplate(...)` | Builds a `TextBox` that centers the input and binds it |

So, when a user types `600/3`, your model **keeps it as `"600/3"`**, but `Length` will return `200`.

---

## 🧠 Step 3: ✨ Auto-Calculate `Gap1` and `Gap2` Based on `Qty`

In the model:

```csharp
public int Qty
{
    get => _qty;
    set
    {
        var newValue = value < 0 ? 0 : value;
        if (_qty != newValue)
        {
            _qty = newValue;
            OnPropertyChanged();

            if (_qty == 0)
            {
                Gap1 = AppDbConfig.EmptyValue;
                Gap2 = 0;
            }
            else if (_qty == 1)
            {
                Gap1 = Math.Round(double.Parse(_length) / 2, 2);
                Gap2 = 0;
            }
            else if (_qty == 2)
            {
                Gap1 = Math.Round(double.Parse(_length) / 3, 2);
                Gap2 = 0;
            }
            else // Qty >= 3
            {
                var gap = Math.Round(double.Parse(_length) / (_qty + 1), 2);
                Gap1 = gap;
                Gap2 = gap;
            }
        }
    }
}
```

> ✅ This triggers automatically when `Qty` is changed in the UI.

⚠️ **Important:** Make sure `_length` is updated **before** you type `Qty`, or the result will use old value.

---

## 🧮 Step 4: 🧠 Understand the Formula Evaluation with `.GetValueOrDefault()`

In drawing logic:

```csharp
var gap1 = selectedItem.Gap1.GetValueOrDefault() * factor / baseFactor;
```

🧠 This means:

* If `Gap1` is `null`, fallback to `0.0`
* If `Gap1 = 150`, and factor = 0.5, and baseFactor = 0.3
  → then `gap1 = 150 * 0.5 / 0.3 = 250`

So `GetValueOrDefault()` makes sure we don’t crash on null.

---

## 🎨 Step 5: 🛠️ Drawing the Beam

### Sample Line:

```csharp
List<double> offsets = GenerateBeamOffsets(selectedItem.Qty, gap1, gap2, width, leftBoundary, rightBoundary);
```

> This uses the calculated `gap1`, `gap2`, `width` to place beams evenly in the canvas.

If `Qty = 3`, and:

* `Length = 600`
* → then `Gap1 = Gap2 = 600 / (3 + 1) = 150`

→ This gives nice, evenly spaced beams.

---

## ✅ Summary Checklist

| ✅ Feature                        | Implemented in Code?        |
| -------------------------------- | --------------------------- |
| Formula input like `600/3`       | ✔️ using `TextBox + string` |
| Live calculation on `Qty` change | ✔️ `Gap1` and `Gap2` logic  |
| Rendering beams with correct gap | ✔️ `CreateBeam()`           |
| Use of `.GetValueOrDefault()`    | ✔️ Prevents crash on null   |

---

## 🏁 Final Thoughts

This setup gives your users full control:

* They can type `600 / 3` or `450 + 150`
* It auto calculates Gap1 and Gap2
* The visuals reflect beam spacing perfectly
* Errors are prevented using `.GetValueOrDefault()` and converter patterns

---

## 📝 Bonus Tip: Add `EvaluateFormula` to Support Complex Formulas

In `BaseViewModel`, you could implement:

```csharp
protected double? EvaluateFormula(string? input)
{
    if (string.IsNullOrWhiteSpace(input)) return null;
    try
    {
        var result = new DataTable().Compute(input, "");
        return Convert.ToDouble(result);
    }
    catch
    {
        return null;
    }
}
```

Then in `GetDoubleProperty(...)`, do:

```csharp
protected double? GetDoubleProperty(ref string field, string propName)
{
    return EvaluateFormula(field);
}
```

🧠 That way, users can type any valid expression like:

```
=600/3 + 20
=800 - 100
```

And it just works.

---



## 🔍 What is `.GetValueOrDefault()`?

`.GetValueOrDefault()` is a method that belongs to **nullable value types** in C# (like `int?`, `double?`, etc.).
Its job is very simple:

> ✅ **Return the value if it exists**, or
> ❗ **Return the default value (like 0)** if it's null.

---

### 🧪 Real-World Example

```csharp
double? beamGap = null;

double value = beamGap.GetValueOrDefault(); // returns 0.0 (default for double)
```

It's the same as doing:

```csharp
double value = beamGap.HasValue ? beamGap.Value : 0.0;
```

But cleaner and shorter! ✨

---

## ✅ Why Use It in Beam Calculations?

In your beam drawing logic:

```csharp
var gap1 = selectedItem.Gap1.GetValueOrDefault() * factor / baseFactor;
```

### 🔍 Problem it Solves:

If `Gap1` is **null**, multiplying it would **crash** the program:

```csharp
double gap1 = selectedItem.Gap1 * factor; // ❌ runtime error if null
```

Instead, this is safe:

```csharp
double gap1 = selectedItem.Gap1.GetValueOrDefault() * factor; // ✅ gap1 = 0 * factor
```

---

### 🎯 When to Use `.GetValueOrDefault()`

| Situation                                | Should You Use It? | Why?                                                    |
| ---------------------------------------- | ------------------ | ------------------------------------------------------- |
| Need to calculate from nullable value    | ✅ Yes              | Prevent crash on null                                   |
| Showing value in UI (e.g. "N/A" if null) | ❌ No               | Use `?.ToString() ?? "N/A"` instead                     |
| Setting default value during assignment  | ✅ Yes              | e.g., `double width = model.Width.GetValueOrDefault();` |
| Writing to database where null is valid  | ❌ No               | You might want to preserve null instead of 0            |

---

## 📐 Applied to Your Beam Drawing Logic

From your code:

```csharp
var gap1 = selectedItem.Gap1.GetValueOrDefault() * factor / baseFactor;
var width = selectedItem.Width.GetValueOrDefault() * factor / baseFactor;
var height = selectedItem.Height.GetValueOrDefault() * factor / (baseFactor * 3.5);
```

### 💡 Breakdown of What's Happening:

Let's say:

* `selectedItem.Gap1 = null`
* `factor = 0.5`, `baseFactor = 0.25`

```csharp
var gap1 = selectedItem.Gap1.GetValueOrDefault(); // becomes 0.0
gap1 = 0.0 * 0.5 / 0.25 = 0.0
```

✔️ No crash
✔️ Logic proceeds
✔️ Canvas still draws (but beam might be invisible due to 0 gap)

---

## 🧠 Advanced Tip: Use `.GetValueOrDefault(customDefault)`

Did you know you can pass a **custom default**?

```csharp
double safeValue = someNullableValue.GetValueOrDefault(100); // use 100 if null
```

✅ Useful if your application expects **default beam width of 100mm** instead of 0.

---

## 🧠 Combine `.GetValueOrDefault()` with `Math.Round`

```csharp
Gap1 = Math.Round((Length.GetValueOrDefault() / (_qty + 1)), 2);
```

Always round after applying `.GetValueOrDefault()` to make sure you're not doing math on null.

---

## ✅ Summary

| Feature                                 | .GetValueOrDefault() Helps You |
| --------------------------------------- | ------------------------------ |
| Preventing NullReferenceException       | ✅                              |
| Providing consistent default values     | ✅                              |
| Keeping code clean                      | ✅                              |
| Supporting dynamic user input (formula) | ✅                              |
| Protecting canvas drawing logic         | ✅                              |

---

## 📝 Final Tutorial Summary

> **“.GetValueOrDefault() is your best friend when working with user-driven data, especially numeric fields that might be left empty. It ensures safe, crash-free math operations and helps your app behave predictably.”**

---
