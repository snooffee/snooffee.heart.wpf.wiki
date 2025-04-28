# How to Invoke Parent Method to Reload Data from Child Control

This guide explains **how a child UserControl can call a parent method** to refresh/reload data after an operation (such as adding or modifying beams).

We achieve this by **raising a static event** from the child and handling it in the parent.

---

## 1. Define a Static Event in the Child Control

In your child control (`EnvKoukanBeamView.cs` or similar), define a `public static event`:

```csharp
// In Child Control
public static event RoutedEventHandler ReCreateBeams;
```

---

## 2. Raise (Invoke) the Event When Needed

For example, after a beam is added or changed, invoke the event:

```csharp
private async void AddBeamButton_Click(object sender, RoutedEventArgs e)
{
    try
    {
        if (!IsBeamSelected()) return;

        DisableCanvasInteraction();

        await MoveBeamsToRightCompact(myTop);
        await CreateAndConfigureBeamAsync();
        await BeamItem_Reset_Delay();
        await UpdateBeamJson(sender, e);

        // ✅ Invoke the event to notify the parent
        ReCreateBeams?.Invoke(sender, e);

        BeamHelper.selectedBeam = null;
    }
    catch (Exception ex)
    {
        Debug.WriteLine($"Error adding beam: {ex.Message}");
    }
    finally
    {
        EnableCanvasInteraction();
    }
}
```

- `ReCreateBeams?.Invoke(sender, e);` safely calls the event if there are any subscribers.
- This tells the parent "Hey, please reload the data now!"

---

## 3. Subscribe to the Event in the Parent Window/UserControl

In your **parent**, subscribe to the child's event when you initialize:

```csharp
// In Parent Control
EnvKoukanBeamView.ReCreateBeams += ReCreateBeams;
```

Make sure you unsubscribe when the parent is destroyed (optional but good practice).

---

## 4. Implement the Reloading Method in the Parent

When the child raises the event, this method in the parent will be called:

```csharp
private async void ReCreateBeams(object sender, RoutedEventArgs e)
{
    try
    {
        Beam.Visibility = Visibility.Visible;
        DataContext = selectedItem;

        ClearExistingBeams();
        await InitializeBeamHelper(onSelectedItem);

        await LoadBeamItemAsync();

        var data = GetBeamDataByGroupId(onSelectedItem.Id);
        DrawAllBeams(data);
    }
    catch (Exception ex)
    {
        System.Diagnostics.Debug.WriteLine($"[Beam Load Error] {ex.Message}\n{ex.StackTrace}");
        MessageBox.Show("ビームデータの読み込み中にエラーが発生しました。", "エラー", MessageBoxButton.OK, MessageBoxImage.Error);
    }
}
```

✅ This will reload the beams completely whenever the child asks for it!

---

## 5. Summary Diagram

```plaintext
[Child Control]
    ↓ (Invoke static event)
[Parent Control]
    ↓ (Catch event)
[Parent reloads data]
```

---

# ✅ Key Points
- Use `public static event` so that the parent can subscribe easily.
- Use `?.Invoke()` to safely trigger the event.
- Always `subscribe` in the parent and provide a reload function.
- Disable and re-enable the canvas if needed during heavy operations.

---

# Example: Full Flow

1. User clicks "Add Beam" → child method `AddBeamButton_Click`.
2. Child updates data → triggers `ReCreateBeams?.Invoke()`.
3. Parent method `ReCreateBeams` runs → reloads the beam display.

---

# 📌 Extra Tip

If you want to avoid memory leaks, **unsubscribe** when the parent is closed:

```csharp
// Example
EnvKoukanBeamView.ReCreateBeams -= ReCreateBeams;
```

Usually you do this in `Unloaded` event or `Dispose()` if available.

---

# Finished!

Now your child controls can **cleanly notify** the parent to reload any time! 🚀

---
