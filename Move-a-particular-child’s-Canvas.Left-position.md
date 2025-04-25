## 🧠 Summary

This code adds a beam to a canvas and **compacts all beams to the right side** to ensure they fit tightly, animating them smoothly. Beams on the same horizontal line (`myTop`) are moved one by one from **right to left**, so the new beam has space and the layout looks clean.

---

## ✍️ Annotated Code (with detailed comments)

```csharp
using System.Windows.Media.Animation; // Required for animation

private double newLeft, newTop, myTop;

// 🟡 This event is triggered when the user clicks "Add Beam"
private async void AddBeamButton_Click(object sender, RoutedEventArgs e)
{
    try
    {
        if (!IsBeamSelected()) return; // ✅ Check if a beam is selected for placement

        BeamHelper.RemoveItems(deleteButton, addButton, lengthComboBox); // 🧹 Clean up old UI elements

        MoveBeamsToRightCompact(myTop); // 🧱➡️ Compact all beams to the right along this row

        await CreateAndConfigureBeamAsync(); // 🆕 Create the new beam

        BeamHelper.selectedBeam = null; // 🔄 Reset selection

        await Task.Delay(100); // ⏳ Small delay to ensure smooth update

        TriggerUpdate(sender, e); // 🔁 Refresh view or data (custom method)
    }
    catch (Exception ex)
    {
        Debug.WriteLine($"Error adding beam: {ex.Message}"); // ⚠️ Error logging
    }
}

// 🔍 Utility: Get Canvas.Left, safely defaulting to 0 if NaN
private double GetSafeLeft(UIElement element)
{
    double left = Canvas.GetLeft(element);
    return double.IsNaN(left) ? 0 : left;
}

// 🔍 Utility: Get Canvas.Right, safely defaulting to 0 if NaN
private double GetSafeRight(UIElement element)
{
    double right = Canvas.GetRight(element);
    return double.IsNaN(right) ? 0 : right;
}

// 🎞️ This method animates a UIElement's Canvas.Left from current to "to"
private Task AnimateCanvasLeftAsync(UIElement target, double to, double durationSeconds)
{
    var tcs = new TaskCompletionSource<bool>();

    var animation = new DoubleAnimation
    {
        To = to, // 🧲 Move target to this position
        Duration = TimeSpan.FromSeconds(durationSeconds),
        EasingFunction = new CubicEase { EasingMode = EasingMode.EaseInOut } // 🎚️ Smooth movement
    };

    animation.Completed += (s, e) => tcs.SetResult(true); // ✅ Mark animation as finished

    Storyboard.SetTarget(animation, target); // 🎯 Set the target beam
    Storyboard.SetTargetProperty(animation, new PropertyPath("(Canvas.Left)"));

    var storyboard = new Storyboard();
    storyboard.Children.Add(animation);
    storyboard.Begin(); // ▶️ Start animation

    return tcs.Task; // 🕒 Await this to ensure animation is completed before proceeding
}

// 🔁 This method repositions all beams on the same line to the right side compactly
private async void MoveBeamsToRightCompact(double myTop, double durationSeconds = 0.3)
{
    // 🔍 Find all rectangles (beams) at the same height
    var beams = BeamHelper._beamCanvas.Children.OfType<Rectangle>()
        .Where(beam => Math.Abs(Canvas.GetTop(beam) - myTop) < 0.1)
        .OrderBy(beam => GetSafeLeft(beam)) // ⬅️ Order left to right
        .ToList();

    if (beams.Count == 0) return;

    // 🔢 Total width of all beams
    double totalWidth = beams.Sum(b => b.Width);

    // 📏 Start from the right-most end of canvas
    double nextRight = BeamHelper.LengthMax * BeamHelper.Factor;

    // ⏪ Move each beam starting from the rightmost one to the leftmost one
    for (int i = beams.Count - 1; i >= 0; i--)
    {
        var beam = beams[i];

        double currentLeft = GetSafeLeft(beam);   // Original Left
        double currentRight = GetSafeRight(beam); // (Optional safety call)

        // 🎯 New target position: place beam just to the left of current "nextRight"
        newLeft = nextRight - beam.Width;

        // 🏷️ Update any label or tag positioning
        BeamHelper.UpdateBeamLabelPosition(beam, newLeft);

        // 🏃 Animate beam to its new position
        await AnimateCanvasLeftAsync(beam, newLeft, durationSeconds);

        // 🔄 Post-move cleanup/update
        ResetBeamVisualFeedback(beam);              // 🎨 Reset UI look (e.g. border color)
        await BeamItem_Reset_Delay();               // 🕒 Short delay
        UpdateBeamToJson?.Invoke(beam, null);       // 💾 Trigger data update
        int beamId = BeamHelper.GetBeamIdFromName(beam?.Name);
        UpdateBeamJson(beamId);                     // 💾 Save to JSON or database

        // 🧱 Update the right edge marker for next beam
        nextRight = newLeft;
    }
}
```

---

## 🔄 Step-by-Step: Beam Movement on Add

Here’s how it works when the user clicks **「Add Beam」**:

### 🧩 1. User clicks Add Beam  
📌 `AddBeamButton_Click` is triggered.

### 🧹 2. Old UI items (buttons, etc.) are removed  
```csharp
BeamHelper.RemoveItems(...)
```

### 📦 3. Move existing beams to compact layout (right-aligned)  
```csharp
MoveBeamsToRightCompact(myTop);
```

This aligns all beams like this:
```
Before:
[Beam1]    [Beam2]         [Beam3]               |

After:
                            [Beam1][Beam2][Beam3]|
```

### 🆕 4. New beam is created  
```csharp
await CreateAndConfigureBeamAsync();
```

### 🔄 5. Data/UI refreshed  
```csharp
public static event RoutedEventHandler UpdateBeamToJsonButtonClick;

private void TriggerUpdate(object sender, RoutedEventArgs e)
{
    UpdateBeamToJsonButtonClick?.Invoke(sender, e);
}
```

---

## 🎯 Icons to Represent the Flow

| Step | Icon | Description |
|------|------|-------------|
| 🟡 | 👆 | User clicks the "Add Beam" button |
| 🔍 | 🔎 | Find all beams at specific `myTop` |
| 📏 | 📐 | Calculate canvas right edge as boundary |
| ⏪ | ⬅️ | Move beams right-to-left, one-by-one |
| 🏃 | 🎞️ | Animate each move using `DoubleAnimation` |
| 🧱 | 📦 | Pack beams together tightly |
| 🆕 | ➕ | Create and add the new beam |
| 🔁 | 🔄 | Refresh and save the updates |

---

## ✅ Final Layout Result

Your final layout becomes:
```
|<---------------------------T------------------------------->|
|                [Beam1][Beam2][Beam3][NewBeam]              |
```

---


### 🔍 What this code does:


```csharp
public static event RoutedEventHandler UpdateBeamToJsonButtonClick;
```
- ✅ This declares a **public static event** named `UpdateBeamToJsonButtonClick`.
- It uses the standard `RoutedEventHandler` delegate, which means it can point to methods like:
  ```csharp
  void MyHandler(object sender, RoutedEventArgs e)
  ```
- Since it’s `static`, **you don’t need to create an instance** of the class to subscribe to this event.

---

```csharp
private void TriggerUpdate(object sender, RoutedEventArgs e)
{
    UpdateBeamToJsonButtonClick?.Invoke(sender, e);
}
```
- ✅ This method triggers (raises) the event `UpdateBeamToJsonButtonClick`.
- The `?.Invoke(sender, e)` line means:
  - ❓ "If anyone is subscribed to this event..."
  - 🧨 "...then call their method and pass `sender` and `e` (event args)."

---

### 🔄 Purpose in your context:

When you call `TriggerUpdate(sender, e)` after adding a beam, like in this line:

```csharp
TriggerUpdate(sender, e);
```

It’s essentially saying:
> “Hey, if any part of the app is listening to beam updates, let them know now — pass along the sender and event info.”

---

### ✅ Practical use case:

Somewhere else in your code (maybe in `MainWindow.xaml.cs` or a ViewModel), you might **subscribe to this event** like this:

```csharp
YourClassName.UpdateBeamToJsonButtonClick += (s, e) =>
{
    // 📥 Save beam data to JSON
    SaveAllBeamsToJson();
};
```

So anytime `TriggerUpdate()` is called, `SaveAllBeamsToJson()` is automatically triggered!

---

### 🧠 Summary

| Line | Purpose |
|------|---------|
| `public static event RoutedEventHandler...` | Declares a global event |
| `TriggerUpdate(...)` | Fires the event if any handler is attached |
| `?.Invoke(...)` | Safe call to trigger all subscribers |

---

# Final Refactored code (Concise Code)

```csharp
private async void AddBeamButton_Click(object sender, RoutedEventArgs e)
{
    try
    {
        if (!IsBeamSelected()) return;

        BeamHelper.RemoveItems(deleteButton, addButton, lengthComboBox);

        MoveBeamsToRightCompact(myTop);

        await CreateAndConfigureBeamAsync();
        BeamHelper.selectedBeam = null;
        
        await Task.Delay(100);

        TriggerUpdate(sender, e);
    }
    catch (Exception ex)
    {
        Debug.WriteLine($"Error adding beam: {ex.Message}");
    }
}

private async void MoveBeamsToRightCompact(double myTop, double durationSeconds = 0.3)
{
    var beams = GetBeamsAtTop(myTop);
    if (beams.Count == 0) return;
    double nextRight = BeamHelper.LengthMax * BeamHelper.Factor;
    for (int i = beams.Count - 1; i >= 0; i--)
    {
        var beam = beams[i];
        newLeft = CalculateNewLeft(beam, nextRight);
        UpdateBeamLabelPositionOnUIThread(beam);
        await BeamHelper.AnimateCanvasLeftAsync(beam, newLeft, durationSeconds);
        await UpdateBeamPositionAndJson(beam);
        nextRight = newLeft;
    }
}
private List<Rectangle> GetBeamsAtTop(double myTop)
{
    return BeamHelper._beamCanvas.Children.OfType<Rectangle>()
        .Where(beam => Math.Abs(Canvas.GetTop(beam) - myTop) < 0.1)
        .OrderBy(beam => BeamHelper.GetSafeLeft(beam))
        .ToList();
}
private double CalculateNewLeft(Rectangle beam, double nextRight)
{
    double currentRight = BeamHelper.GetSafeRight(beam);
    return nextRight - currentRight - beam.Width;
}
private void UpdateBeamLabelPositionOnUIThread(Rectangle beam)
{
    // Ensure this runs on the UI thread
    Application.Current.Dispatcher.Invoke(() =>
    {
        BeamHelper.UpdateBeamLabelPosition(beam, newLeft);
    });
}

private async Task UpdateBeamPositionAndJson(Rectangle beam)
{
    ResetBeamVisualFeedback(beam);
    await BeamItem_Reset_Delay();
    UpdateBeamToJson?.Invoke(beam, null);
    int beamId = BeamHelper.GetBeamIdFromName(beam?.Name);
    UpdateBeamJson(beamId);
}

```