```csharp
private async Task Beam_MouseRightButtonDown(object sender, MouseButtonEventArgs e)
{
    try
    {
        await BeamHelper._clickLock.WaitAsync();
        await DisableCanvasInteraction();
        await RemovePreviousUIElements();

        Point mousePosition = e.GetPosition(beamCanvas);

        if (sender is Rectangle beam)
        {
            var a = BeamHelper.beamLabels[beam];

            BeamHelper.selectedBeam = beam;
            BeamHelper.Label = a.Text;

        }
        CreateUIElements(mousePosition);
    }
    finally
    {
        EnableCanvasInteraction();
        BeamHelper._clickLock.Release();
    }
}
```

The method `Beam_MouseRightButtonDown` is triggered when the user right-clicks on a beam (a `Rectangle`) in the canvas. It:

1. Waits for any ongoing operation to complete.
2. Temporarily disables user interaction.
3. Gets the label (`TextBlock`) associated with the clicked beam.
4. Stores the label text in `BeamHelper.Label` for later use.
5. Creates context UI at the mouse location.
6. Re-enables interaction.

---

## 🧱 Code Breakdown

```csharp
private async Task Beam_MouseRightButtonDown(object sender, MouseButtonEventArgs e)
```

### 🔹 Description

This method handles right-clicks on beam objects (`Rectangle`) in the canvas. It's asynchronous to ensure it works smoothly with other UI operations.

---

```csharp
await BeamHelper._clickLock.WaitAsync();
```

### 🔹 Description

Prevents overlapping click events by using a semaphore lock (`SemaphoreSlim`). Ensures only one click is processed at a time.

---

```csharp
await DisableCanvasInteraction();
await RemovePreviousUIElements();
```

### 🔹 Description

Prepares the UI:

* Disables canvas input so user actions don’t interfere.
* Removes previously added UI like temporary textboxes or buttons.

---

```csharp
Point mousePosition = e.GetPosition(beamCanvas);
```

### 🔹 Description

Gets the mouse click location relative to the canvas, used to place UI elements (like a context menu or label editor).

---

```csharp
if (sender is Rectangle beam)
{
    var a = BeamHelper.beamLabels[beam]; // Retrieve the TextBlock
    BeamHelper.selectedBeam = beam;      // Store the clicked beam
    BeamHelper.Label = a.Text;           // Store the beam label text
}
```

### 🔹 Description

* Casts the `sender` to a `Rectangle` (the clicked beam).
* Looks up its label (`TextBlock`) from a dictionary (`beamLabels`).
* Saves:

  * the clicked beam into `BeamHelper.selectedBeam`
  * the label's text (e.g., `"50角 1.5 m"`) into `BeamHelper.Label` for reuse (e.g., editing or showing elsewhere).

---

```csharp
CreateUIElements(mousePosition);
```

### 🔹 Description

Creates new UI elements (e.g., a textbox or popup menu) at the click position for user interaction.

---

```csharp
finally
{
    EnableCanvasInteraction();
    BeamHelper._clickLock.Release();
}
```

### 🔹 Description

Ensures the canvas becomes interactive again and releases the lock so other clicks can be processed.

---

## 🗃 How `BeamHelper.Label` Is Useful

Now that you’ve set:

```csharp
BeamHelper.Label = a.Text;
```

You can use it later, for example:

### ✅ Editing

```csharp
labelTextBox.Text = BeamHelper.Label;
```

### ✅ Updating UI

```csharp
BeamHelper.beamLabels[BeamHelper.selectedBeam].Text = BeamHelper.Label;
```

### ✅ Saving to File

```csharp
fileWriter.WriteLine($"Beam Label: {BeamHelper.Label}");
```

---

## ✅ Summary

### 🧠 Key Concepts Used:

* **Asynchronous Programming** (`async/await`)
* **UI thread safety** with `SemaphoreSlim`
* **Event handling** for `MouseRightButtonDown`
* **Dictionaries** to map beams to labels
* **State management** via `BeamHelper` for reuse

