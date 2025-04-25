## **Temporarily clear space around a beam (e.g. Beam2) before resizing it**

By moving the **left-side beams further left**, and **right-side beams further right**, creating the maximum available space around the selected beam.

Here’s what needs to happen step-by-step for editing a beam's width dynamically, while preserving layout structure:

---

### ✅ Step-by-Step Breakdown of the Target Behavior

#### 🎯 Goal:
1. Given a selected beam (e.g., Beam2), **move all beams to its left further left**, and **beams to its right further right**, creating space for width adjustment.
2. Then update the selected beam’s width and layout accordingly.

---

### ✅ Solution Design

#### 1. Identify and separate the beams:
- Left-side beams (`beamLeft`) = beams with `.Left < selectedBeam.Left`
- Right-side beams (`beamRight`) = beams with `.Left > selectedBeam.Left`
- The selected beam remains in place temporarily

#### 2. Move left-side beams to the **far left**, packed tightly.
#### 3. Move right-side beams to the **far right**, packed tightly.

#### 4. Update the selected beam width and adjust its label.
#### 5. Move the selected beam to fill the available center space.

---

### 🧠 Helper Method Outline

Let’s break this down into clean helper methods:

#### ✅ Main Handler
```csharp
private async void LengthComboBox_SelectionChanged(object sender, SelectionChangedEventArgs e)
{
    try
    {
        if (!TryExtractSelection(sender, out var comboBox, out var selectedItem, out var selectedBeam)) return;

        double selectedLength = selectedItem.Dim3 ?? 0;
        double newWidth = selectedLength * BeamHelper.Factor;
        string label = selectedItem.Title;

        var beams = BeamHelper._beamCanvas.Children.OfType<Rectangle>()
            .OrderBy(b => BeamHelper.GetSafeLeft(b)).ToList();

        await ReserveSpaceForBeamResize(beams, selectedBeam, newWidth);

        UpdateBeamWidth(selectedBeam, selectedLength, newWidth);
        UpdateBeamLabel(selectedLength, label);
        UpdateBeamJson(selectedBeam, newWidth, selectedLength, label);

        await BeamItem_Reset_Delay();
        UpdateBeamToJson?.Invoke(sender, null);
        RemoveComboBoxUI(comboBox);
    }
    catch (Exception ex)
    {
        Debug.WriteLine($"Error updating beam width: {ex.Message}");
    }
}
```

---

#### ✅ Reserve Space Logic

```csharp
private async Task ReserveSpaceForBeamResize(List<Rectangle> beams, Rectangle selectedBeam, double newWidth)
{
    if (selectedBeam == null) return;

    double canvasRight = BeamHelper.LengthMax * BeamHelper.Factor;

    var leftBeams = beams.Where(b => BeamHelper.GetSafeLeft(b) < BeamHelper.GetSafeLeft(selectedBeam)).ToList();
    var rightBeams = beams.Where(b => BeamHelper.GetSafeLeft(b) > BeamHelper.GetSafeLeft(selectedBeam)).ToList();

    // Compact left beams to the far left
    double nextLeft = 0;
    foreach (var beam in leftBeams)
    {
        await MoveBeamTo(beam, nextLeft);
        nextLeft += beam.Width;
    }

    // Compact right beams to the far right
    double nextRight = canvasRight;
    for (int i = rightBeams.Count - 1; i >= 0; i--)
    {
        var beam = rightBeams[i];
        double newLeft = nextRight - beam.Width;
        await MoveBeamTo(beam, newLeft);
        nextRight = newLeft;
    }

    // Now, center the selected beam in the remaining space
    double remainingSpace = nextRight - nextLeft;
    double beamLeft = nextLeft + (remainingSpace - newWidth) / 2;

    await MoveBeamTo(selectedBeam, beamLeft);
}
```

---

#### ✅ Beam Move Utility

```csharp
private async Task MoveBeamTo(Rectangle beam, double newLeft)
{
    BeamHelper.UpdateBeamLabelPosition(beam, newLeft);
    await BeamHelper.AnimateCanvasLeftAsync(beam, newLeft, 0.3);
    ResetBeamVisualFeedback(beam);

    int beamId = BeamHelper.GetBeamIdFromName(beam?.Name);
    UpdateBeamJson(beamId);
}
```

---

### 🔄 Example Visual Transition

#### **Before Edit (original):**
```
|<--a-->[Beam1]<--b-->[Beam2]<----c----->[Beam3]<-----d----->|
|<-------------------------T------------------------------->|
```

#### **Step 1: Reserve Space**
```
|[Beam1]<-----b+a----->[Beam2]<----------c+d----------->[Beam3]|
|<-------------------------T------------------------------->|
```

#### **Step 2: Apply new width and center Beam2**
```
|[Beam1]--->new space----[ Beam2 - wider ]----new space<---[Beam3]|
```

---

### ✅ Summary

This approach:
- Preserves layout order
- Moves beams efficiently with animation
- Creates symmetrical space for the resized beam
- Keeps the code clean and separated into small methods

---

# Final Working Code

```csharp
private async void LengthComboBox_SelectionChanged(object sender, SelectionChangedEventArgs e)
{
    try
    {
        if (!TryExtractSelection(sender, out var comboBox, out var selectedItem, out var beam)) return;

        double selectedLength = selectedItem.Dim3 ?? 0;
        double newWidth = selectedLength * BeamHelper.Factor;
        string label = selectedItem.Title;

        var beams = GetBeamsAtTop(myTop);

        await ReserveSpaceForBeamResize(beams, BeamHelper.selectedBeam, newWidth);

        UpdateBeamWidth(beam, selectedLength, newWidth);
        UpdateBeamLabel(selectedLength, label);
        await UpdateBeamJsonAsync(beam, newWidth, selectedLength, label);
        
        await BeamItem_Reset_Delay();
        UpdateBeamToJson?.Invoke(sender, null);

        RemoveComboBoxUI(comboBox);
    }
    catch (Exception ex)
    {
        Debug.WriteLine($"Error updating JSON file: {ex.Message}");
    }
}

private async Task ReserveSpaceForBeamResize(List<Rectangle> beams, Rectangle selectedBeam, double newWidth)
{
    if (selectedBeam == null) return;

    double canvasRight = BeamHelper.LengthMax * BeamHelper.Factor;

    var leftBeams = beams.Where(b => BeamHelper.GetSafeLeft(b) < BeamHelper.GetSafeLeft(selectedBeam)).ToList();
    var rightBeams = beams.Where(b => BeamHelper.GetSafeLeft(b) > BeamHelper.GetSafeLeft(selectedBeam)).ToList();

    // Compact left beams to the far left
    double nextLeft = 0;
    foreach (var beam in leftBeams)
    {
        await MoveBeamTo(beam, nextLeft);
        nextLeft += beam.Width;
    }

    // Compact right beams to the far right
    double nextRight = canvasRight;
    for (int i = rightBeams.Count - 1; i >= 0; i--)
    {
        var beam = rightBeams[i];
        double newLeft = nextRight - beam.Width;
        await MoveBeamTo(beam, newLeft);
        nextRight = newLeft;
    }

    // Now, center the selected beam in the remaining space
    double remainingSpace = nextRight - nextLeft;
    double beamLeft = nextLeft + (remainingSpace - newWidth) / 2;

    await MoveBeamTo(selectedBeam, beamLeft);
}

private async Task MoveBeamTo(Rectangle beam, double newLeft)
{
    BeamHelper.UpdateBeamLabelPosition(beam, newLeft);
    await BeamHelper.AnimateCanvasLeftAsync(beam, newLeft, 0.3);
    ResetBeamVisualFeedback(beam);
    var updatedValues = new Dictionary<string, object> { { "LeftPosition", newLeft } };
    var conditions = new Dictionary<string, object> { { "Id", BeamHelper.GetBeamIdFromName(beam?.Name) } };
    await UpdateJsonFile(beam,updatedValues, conditions);
}

```

```csharp
private async Task UpdateBeamJsonAsync(FrameworkElement beam, double? width = null, double? selectedWidth = null, string label = null, double? leftPosition = null)
{
    if (beam == null) return;

    var beamId = BeamHelper.GetBeamIdFromName(beam.Name);

    var updatedValues = new Dictionary<string, object>();
    if (width.HasValue && label != null && selectedWidth.HasValue)
    {
        updatedValues["Width"] = width.Value;
        updatedValues["Label"] = $"{label} ({selectedWidth.Value})";
    }

    if (leftPosition.HasValue)
    {
        updatedValues["LeftPosition"] = leftPosition.Value;
    }

    var conditions = new Dictionary<string, object> { { "Id", beamId } };

    await UpdateJsonFile(beam, updatedValues, conditions);
}
```

---

## Using project
```csharp
private async Task ReserveSpaceForBeamResize(List<Rectangle> beams, Rectangle targetBeam, double newWidth)
{
    if (targetBeam == null) return;

    double canvasRight = BeamHelper.LengthMax * BeamHelper.Factor;
    double targetLeft = BeamHelper.GetSafeLeft(targetBeam);

    var leftBeams = beams.Where(b => BeamHelper.GetSafeLeft(b) < targetLeft).ToList();
    var rightBeams = beams.Where(b => BeamHelper.GetSafeLeft(b) > targetLeft).ToList();

    // Project functions
    Func<double, double, double> leftProject = (start, width) => start;
    Func<double, double, double> rightProject = (start, width) => start - width;

    double leftBoundary = await AlignBeamsSequentially(leftBeams, 0, leftProject, isLeftAligned: true);
    double rightBoundary = await AlignBeamsSequentially(rightBeams.OrderByDescending(BeamHelper.GetSafeLeft).ToList(), canvasRight, rightProject, isLeftAligned: false);

    double centeredLeft = leftBoundary + (rightBoundary - leftBoundary - newWidth) / 2;
    await MoveBeamTo(targetBeam, centeredLeft);
}

private async Task<double> AlignBeamsSequentially(
    List<Rectangle> beams,
    double startLeft,
    Func<double, double, double> project,
    bool isLeftAligned)
{
    foreach (var beam in beams)
    {
        double newLeft = project(startLeft, beam.Width);
        await MoveBeamTo(beam, newLeft);
        startLeft = isLeftAligned
            ? newLeft + beam.Width
            : newLeft;
    }

    return startLeft;
}
```

### 🔍 Explanation

| Element | Description |
|--------|-------------|
| `project` | A `Func<double, double, double>` that maps `(startLeft, beamWidth) → newLeft` |
| Left-alignment | `project: (start, width) => start` — places beam exactly at `startLeft` and moves right |
| Right-alignment | `project: (start, width) => start - width` — places beam before `startLeft` and moves left |
| Logic | Still exact same layout logic as before — just abstracted projection calculation |

---


### 🔍 What is `project`?

`project` is a **`Func<double, double, double>` delegate** — that means it's a function that:

- Takes **two `double` arguments**
- Returns a **`double` result**

```csharp
Func<double, double, double> project;
```

---

### 🧠 Why is it called `project`?

In this context, it **"projects"** or **"computes"** the next X-coordinate (`Left`) of a beam based on:

- The current starting position (`startLeft`)
- The beam's width

Depending on whether we're aligning to the **left** or the **right**, the calculation changes.

---

### 📌 Example values:

#### For left alignment:

```csharp
project = (start, width) => start;
// Meaning: place beam exactly at the current `start` (sequentially from the left)
```

#### For right alignment:

```csharp
project = (start, width) => start - width;
// Meaning: place beam such that its right edge touches `start` (i.e., align from the right)
```

---

### 🔁 In use:

Inside this loop:

```csharp
foreach (var beam in beams)
{
    double newLeft = project(startLeft, beam.Width);
    await MoveBeamTo(beam, newLeft);
    startLeft = isLeftAligned
        ? newLeft + beam.Width
        : newLeft;
}
```

You're applying that `project` function to calculate each beam’s new `Left` position, depending on alignment logic.

---

