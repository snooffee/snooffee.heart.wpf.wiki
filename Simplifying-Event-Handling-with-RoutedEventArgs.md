### 📚 "Refactoring Multiple Event Handlers into a Unified Event with Custom EventArgs in C#"

---

How to simplify multiple event handlers into a single event while keeping `RoutedEventArgs` for compatibility. This is helpful when you have events like `MouseButtonEventHandler` and `RoutedEventHandler` which are triggered from different controls (like buttons and rectangles), but you want to combine them into one cleaner, more maintainable event handler.


### 📋 **Step 1: The Problem — Handling Multiple Event Types**

In many cases, you might need to listen to multiple event types that are triggered by different controls, like a **button click** (`RoutedEventHandler`) and a **mouse click on a rectangle** (`MouseButtonEventHandler`). But, when both events perform similar tasks (e.g., updating a canvas to JSON), it's a bit inefficient and messy to have separate event handlers for each.

#### **Original Code**:
You might initially have code like this:

```csharp
// Define two separate events for button click and mouse button click
public static event MouseButtonEventHandler OnUpdateBeamToJsonRequested;
public static event RoutedEventHandler OnUpdateBeamToJsonButtonClicked;

// Method to handle the button click event
private async Task HandleUpdateBeamJsonAsync(object sender, RoutedEventArgs e)
{
    // Trigger event for button click (saves to JSON)
    OnUpdateBeamToJsonButtonClicked?.Invoke(sender, e);
}

// Method to handle the mouse click event on the beam (saves to JSON)
private async Task UpdateBeamPositionAndSaveJsonAsync(Rectangle beam)
{
    // Trigger event for mouse click (saves to JSON)
    OnUpdateBeamToJsonRequested?.Invoke(beam, null);
}
```

### 📍 **Problem with the above code:**
- **Two separate events** are used for different control actions, though both ultimately perform similar operations.
- The method signature for the event handlers is different (`MouseButtonEventHandler` vs `RoutedEventHandler`), which leads to duplicate code and can be difficult to maintain.

---

### 📋 **Step 2: The Refactor — Unifying the Events**

The goal here is to refactor the above code into **a single event handler** that can handle both button clicks and mouse clicks without duplicating logic.

We'll:

1. **Create a custom event argument class** to wrap the `RoutedEventArgs` and the source control (either `Rectangle` or `Button`).
2. **Define one event** with the `EventHandler<BeamUpdateEventArgs>` delegate type.
3. **Refactor the event raising and handling** logic to use this unified event.

---

### 🧩 **Refactor Code**

#### **Step 1: Create a custom `BeamUpdateEventArgs` class**  
This class will wrap the `RoutedEventArgs` and the source of the event (i.e., `Rectangle` or `Button`).

```csharp
public class BeamUpdateEventArgs : RoutedEventArgs
{
    // Property to hold the source control (Rectangle or Button)
    public object SourceControl { get; }
    
    // Constructor that takes the RoutedEvent and source control
    public BeamUpdateEventArgs(RoutedEvent routedEvent, object sourceControl)
        : base(routedEvent)
    {
        SourceControl = sourceControl;
    }
}
```

#### **Step 2: Define the unified event**

Instead of two separate events, we now have a single event that uses `BeamUpdateEventArgs`.

```csharp
public static event EventHandler<BeamUpdateEventArgs> UpdateBeamToJson;
```

#### **Step 3: Raise the unified event**

Now, we raise the event from both the button click and the mouse button click in a similar way.

```csharp
private async Task HandleUpdateBeamJsonAsync(object sender, RoutedEventArgs e)
{
    // Create custom event args for the button click
    var args = new BeamUpdateEventArgs(e.RoutedEvent, sender);
    
    // Raise the unified event
    UpdateBeamToJson?.Invoke(this, args);
}

private async Task UpdateBeamPositionAndSaveJsonAsync(Rectangle beam)
{
    // Create custom event args for the mouse click (beam)
    var args = new BeamUpdateEventArgs(UIElement.MouseLeftButtonDownEvent, beam);
    
    // Raise the unified event
    UpdateBeamToJson?.Invoke(this, args);
}
```

#### **Step 4: Modify the event handler to process both sources (Button or Rectangle)**

```csharp
private void SaveCanvaToJson(object sender, BeamUpdateEventArgs e)
{
    // Handle the source control, either a Rectangle or Button
    var source = e.SourceControl;

    // If the source is a Rectangle (beam)
    if (source is Rectangle beam)
    {
        // Process beam update (save to JSON)
        Console.WriteLine("Beam updated: Saving beam to JSON...");
    }
    // If the source is a Button (button click)
    else if (source is Button button)
    {
        // Process button click update (save to JSON)
        Console.WriteLine("Button clicked: Saving canvas to JSON...");
    }
}
```

#### **Step 5: Subscribe to the unified event**

Finally, subscribe to the event in the parent class.

```csharp
EnvKoukanBeamView.UpdateBeamToJson += SaveCanvaToJson;
```

---

### 🏆 **Final Refactored Code**

#### **Custom EventArgs Class** (`BeamUpdateEventArgs.cs`)
```csharp
public class BeamUpdateEventArgs : RoutedEventArgs
{
    public object SourceControl { get; }
    
    public BeamUpdateEventArgs(RoutedEvent routedEvent, object sourceControl)
        : base(routedEvent)
    {
        SourceControl = sourceControl;
    }
}
```

#### **Event Definition** (`YourClass.cs`)
```csharp
public static event EventHandler<BeamUpdateEventArgs> UpdateBeamToJson;
```

#### **Raising the Event** (`YourClass.cs`)
```csharp
private async Task HandleUpdateBeamJsonAsync(object sender, RoutedEventArgs e)
{
    var args = new BeamUpdateEventArgs(e.RoutedEvent, sender);
    UpdateBeamToJson?.Invoke(this, args);
}

private async Task UpdateBeamPositionAndSaveJsonAsync(Rectangle beam)
{
    var args = new BeamUpdateEventArgs(UIElement.MouseLeftButtonDownEvent, beam);
    UpdateBeamToJson?.Invoke(this, args);
}
```

#### **Handling the Event** (`YourClass.cs`)
```csharp
private void SaveCanvaToJson(object sender, BeamUpdateEventArgs e)
{
    var source = e.SourceControl;

    if (source is Rectangle beam)
    {
        // Handle beam update
        Console.WriteLine("Beam updated: Saving beam to JSON...");
    }
    else if (source is Button button)
    {
        // Handle button click
        Console.WriteLine("Button clicked: Saving canvas to JSON...");
    }
}
```

#### **Subscribing to the Event** (`ParentClass.cs`)
```csharp
EnvKoukanBeamView.UpdateBeamToJson += SaveCanvaToJson;
```
```csharp
private async void SaveCanvaToJson(object sender, RoutedEventArgs e)
{
    await UpdateCanvas();
}

private async Task UpdateCanvas()
{
    if (!IsCanvasValid())
    {
        MessageBox.Show("Canvas is not rendered yet.");
        return;
    }

    // Get Canvas dimensions
    var (canvasWidth, canvasHeight, halfHeight) = GetCanvasDimensions();

    // Render the upper and lower halves of the Canvas
    var upperHalfBitmap = RenderCanvasHalf(0, 0.5, canvasWidth, halfHeight);
    var lowerHalfBitmap = RenderCanvasHalf(0.5, 0.5, canvasWidth, halfHeight);

    try
    {
        // Convert bitmaps to byte arrays
        byte[] upperHalfImageData = ConvertBitmapToByteArray(upperHalfBitmap);
        byte[] lowerHalfImageData = ConvertBitmapToByteArray(lowerHalfBitmap);

        // Create and update database
        await UpdateDatabase(upperHalfImageData, lowerHalfImageData);

        TableControl.BindDataGrid<EnvKoukannokumiawaseModel>();
    }
    catch (IOException ex)
    {
        MessageBox.Show($"An error occurred while converting the image: {ex.Message}", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
    }
    catch (Exception ex)
    {
        MessageBox.Show($"An unexpected error occurred: {ex.Message}", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
    }
}
```

---

### 🎯 **Summary**

By combining the two events (`MouseButtonEventHandler` and `RoutedEventHandler`) into a **single custom event** using a unified `BeamUpdateEventArgs`, we:

- Simplified the code.
- Reduced redundancy.
- Made the event handling more flexible and maintainable.
- Kept compatibility with the existing event arguments (`RoutedEventArgs`).

This pattern also scales well for scenarios where other controls (like textboxes, labels, etc.) may trigger the same event without requiring separate logic for each control type.

---

### 💡 **Key Takeaways**:
- **Custom EventArgs** help you wrap event data in a more structured way.
- **Unifying events** reduces complexity and increases code maintainability.
- **Delegate and event handlers** can be flexible and powerful when used with custom arguments.

---
