## 🧾 Goal

You want to extract the **label portion** (either a Kanji or mixed non-numeric prefix) from a string like:

* `"鋼管0.1m"` → `"鋼管"`
* `"0.5角0.2m"` → `"0.5角"`

The string (`BeamHelper.Label`) may start with **either**:

* A kanji string (e.g., `"鋼管"`), or
* A number (e.g., `"0.5角"`)

---

## 🧪 Step-by-Step Explanation

### ✅ Step 1: Get the source label

```csharp
string _label = BeamHelper.Label;
```

* You’re fetching the full label string that might look like:

  * `"鋼管0.1m"`
  * `"0.5角0.2m"`
  * `"0.5角 0.2"`
* This is the raw string you want to analyze and split.

---

### ✅ Step 2: Declare a variable for the result

```csharp
string labelText;
```

* You prepare a variable to hold the final extracted prefix.

---

### ✅ Step 3: Branch based on the **first character**

```csharp
if (char.IsDigit(_label[0]))
```

* This checks if the label starts with a digit like `'0'`, `'1'`, `'9'`, etc.
* You need this because the parsing logic is different depending on whether the string starts with a number or with Kanji.

---

## 🔍 Step 4a: Case A — When the label starts with a **number**

```csharp
labelText = Regex.Match(_label, @"(\d*\.?\d+[\u4e00-\u9fff]+)").Value.Trim();
```

### 🔧 What this regex means:

* `\d*\.?\d+` → Matches a floating point or integer number (e.g., `0.5`, `2`, `0.1`)
* `[\u4e00-\u9fff]+` → Matches **at least one Kanji character**
* Together: it looks for a number **followed immediately by Kanji**

#### 🧪 Example matches:

| Label      | Match  |
| ---------- | ------ |
| `0.5角0.2m` | `0.5角` |
| `2.1柱1.2`  | `2.1柱` |

---

## 🔍 Step 4b: Case B — When the label starts with **Kanji or non-number**

```csharp
labelText = Regex.Match(_label, @"([^\d]+(?:\d*[\u4e00-\u9fff]+)*)").Value.Trim();
```

### 🔧 What this regex means:

* `[^\d]+` → Matches one or more **non-digit characters**, e.g., Kanji or symbols like `"鋼管"`
* `(?:\d*[\u4e00-\u9fff]+)*` → Optionally match a digit followed by Kanji multiple times

#### 🧪 Example matches:

| Label    | Match |
| -------- | ----- |
| `鋼管0.1m` | `鋼管`  |
| `鉄柱1.5m` | `鉄柱`  |

---

## ✅ Step 5: Fallback if nothing matched

```csharp
if (string.IsNullOrEmpty(labelText))
{
    labelText = _label;
}
```

* If for some reason **none of the regex patterns matched**, this ensures you don’t return an empty string.
* It simply falls back to returning the full input.

---

## 📦 Summary (How it behaves)

| Input         | Output    | Why                                       |
| ------------- | --------- | ----------------------------------------- |
| `"鋼管0.1m"`    | `"鋼管"`    | Starts with kanji → match until number    |
| `"0.5角0.2m"`  | `"0.5角"`  | Starts with number → match number + kanji |
| `"1.2桟木3.5m"` | `"1.2桟木"` | Starts with number + kanji                |
| `"鉄筋1.0"`     | `"鉄筋"`    | Starts with kanji → stop before number    |

---

## ✅ Final Full Code (With comments)

```csharp
string _label = BeamHelper.Label;
string labelText;

// Check if first character is a number or not
if (char.IsDigit(_label[0]))
{
    // Pattern: number followed by Kanji (e.g., "0.5角")
    labelText = Regex.Match(_label, @"(\d*\.?\d+[\u4e00-\u9fff]+)").Value.Trim();
}
else
{
    // Pattern: Kanji or non-numeric characters before any number (e.g., "鋼管")
    labelText = Regex.Match(_label, @"([^\d]+(?:\d*[\u4e00-\u9fff]+)*)").Value.Trim();
}

// Fallback if nothing matched
if (string.IsNullOrEmpty(labelText))
{
    labelText = _label;
}
```

---

## Final code
```csharp
private async Task CreateAndConfigureBeamAsync()
{
    var (availableWidth, gap, factor, selectedItemWidth, myTop) = CalculateBeamLayoutParameters(0);
    var newWidth = gap * factor;
    if (BeamHelper.selectedBeam.Width < newWidth) newWidth = BeamHelper.selectedBeam.Width;

    var leftPosition = BeamHelper.LengthMax * factor - newWidth;

    // Match all characters until the first digit (including spaces)
    string _label = BeamHelper.Label;
    // Match kanji (or non-numeric characters) and capture everything up to the first number or 'm'
    string labelText;
    if (char.IsDigit(_label[0])) // Check if the first character is a number
    {
        // Regex for when the first character is a number (captures number followed by kanji)
        labelText = Regex.Match(_label, @"(\d*\.?\d+[\u4e00-\u9fff]+)").Value.Trim();
    }
    else
    {
        // Regex for when the first character is kanji (captures kanji followed by number)
        labelText = Regex.Match(_label, @"([^\d]+(?:\d*[\u4e00-\u9fff]+)*)").Value.Trim();
    }

    // Check if the result is not empty, otherwise, handle as needed
    if (string.IsNullOrEmpty(labelText))
    {
        labelText = _label; // If nothing is found, just return the full label
    }

    double gapInMeters = gap / 1000.0;
    if (gap > selectedItemWidth)
    {
        gapInMeters = selectedItemWidth / 1000.0;
    }
    string format = gapInMeters % 1 == 0 ? "F0" : "F2";
    string label = string.Format("{0} {1} m", labelText, gapInMeters.ToString(format));

    await BeamHelper.CreateBeamAsync(
        id: BeamHelper.TargetBeamID,
        leftPosition: leftPosition,
        topPosition: BeamHelper.topPosition,
        width: newWidth,
        height: 20,
        factor: BeamHelper.Factor,
        label: label,
        deleteable: 1,
        insertToJson: true
    );

    BeamHelper.newBeam.Name = $"PotatoBeam_{BeamHelper.TargetBeamID}";
}
```