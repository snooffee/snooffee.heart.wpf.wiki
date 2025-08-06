# 🎨 WPF Transparency Control Tutorial: Map 1 to Transparent and 100 to Opaque

In this tutorial, you'll learn how to set up transparency logic in WPF such that:

* `1` means **fully transparent**
* `100` means **fully opaque**

We will cover:

* Parsing user input from a `TextBox`
* Clamping values within range
* Converting percentage to alpha
* Applying that alpha to a `Color`

---

## ✅ Objective

To convert a percentage-based transparency input (1–100) into an `alpha` value (0–255) for use in a WPF color brush.

---

## 🧱 Prerequisites

* WPF project
* A `TextBox` for transparency input (e.g., `BorderTransparency`)
* A color target UI element (e.g., `Rectangle` with name `txtBorderColor`)

---

## 📄 Step-by-Step Implementation

### Step 1️⃣ — Parse the Percentage Input

```csharp
double transparency;
if (double.TryParse(BorderTransparency.Text, out double value))
{
    // Clamp between 1 (fully transparent) and 100 (fully opaque)
    value = Math.Clamp(value, 1, 100);

    // Convert value to a 0.0 - 1.0 alpha scale
    transparency = value / 100.0;
}
else
{
    // Default to opaque if invalid input
    transparency = 1;
}
```

### Step 2️⃣ — Read the Current Color

```csharp
Color currentColor = ((SolidColorBrush)txtBorderColor.Fill).Color;
```

### Step 3️⃣ — Calculate and Apply Alpha

```csharp
byte alpha = (byte)(transparency * 255);

// Apply the new alpha to the existing color
Color newColor = Color.FromArgb(alpha, currentColor.R, currentColor.G, currentColor.B);
txtBorderColor.Fill = new SolidColorBrush(newColor);
```

---

## 🧪 Example Mapping

| User Input (`BorderTransparency.Text`) | Transparency Level | Alpha (out of 255) |
| -------------------------------------- | ------------------ | ------------------ |
| 1                                      | Fully Transparent  | \~2                |
| 50                                     | Semi Transparent   | \~128              |
| 100                                    | Fully Opaque       | 255                |

---

## 🛡️ Notes

* `Math.Clamp(value, 1, 100)` ensures valid input.
* Alpha is calculated linearly using:
  `alpha = (value / 100.0) * 255`
* You can adjust the formula for a non-linear feel if desired.

---

## 🏁 Final Code

```csharp
double transparency;
if (double.TryParse(BorderTransparency.Text, out double value))
{
    value = Math.Clamp(value, 1, 100);
    transparency = value / 100.0;
}
else
{
    transparency = 1;
}

Color currentColor = ((SolidColorBrush)txtBorderColor.Fill).Color;
byte alpha = (byte)(transparency * 255);
Color newColor = Color.FromArgb(alpha, currentColor.R, currentColor.G, currentColor.B);
txtBorderColor.Fill = new SolidColorBrush(newColor);
```

---

## 🧠 Summary

| Feature           | Benefit                                    |
| ----------------- | ------------------------------------------ |
| `1 → transparent` | Matches intuitive UX from user perspective |
| `100 → opaque`    | Smooth opacity adjustment                  |
| Linear conversion | Easy to control and modify                 |

---
