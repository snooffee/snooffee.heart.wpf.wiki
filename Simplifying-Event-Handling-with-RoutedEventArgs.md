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

#### **Subscribing to the Event** (`ParentClass.cs`)
```csharp
EnvKoukanBeamView.UpdateBeamToJson += SaveCanvaToJson;
```
```csharp
private async void SaveCanvaToJson(object sender, BeamUpdateEventArgs e)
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


### 🧠 **Deep Dive into the `BeamUpdateEventArgs` Class**

The `BeamUpdateEventArgs` class is a **custom event argument class** that allows us to encapsulate additional data alongside a `RoutedEventArgs` (the default event argument for routed events). In the context of handling UI events, this class helps us unify the way we handle various controls like buttons or rectangles triggering the same event. Let’s break down the class and its components to fully understand how and why it’s structured this way.

---

### 🛠 **Class Breakdown: `BeamUpdateEventArgs`**

Here’s the full definition again for reference:

```csharp
public class BeamUpdateEventArgs : RoutedEventArgs
{
    // Property that holds the control that triggered the event (either a Button, Rectangle, etc.)
    public object SourceControl { get; }
    
    // Constructor that takes a RoutedEvent and the source control
    public BeamUpdateEventArgs(RoutedEvent routedEvent, object sourceControl)
        : base(routedEvent)  // Pass the routed event to the base class constructor
    {
        SourceControl = sourceControl;  // Store the source control (Button, Rectangle, etc.)
    }
}
```

### 🔍 **Key Concepts Explained:**

#### 1. **Inheriting from `RoutedEventArgs`**

```csharp
public class BeamUpdateEventArgs : RoutedEventArgs
```

- **`RoutedEventArgs`** is the base class for event arguments that are passed with routed events. Routed events are a type of event in WPF that can travel (or "route") up or down the visual tree. This class contains information like:
  - **RoutedEvent**: The event that was triggered.
  - **Handled**: Whether the event has been handled.
  
- **Why inherit from `RoutedEventArgs`?**
  - Inheriting from `RoutedEventArgs` allows your custom event arguments to remain compatible with WPF's routing system.
  - This ensures you can still work within the WPF event mechanism while adding additional custom properties (like `SourceControl`).

#### 2. **The `SourceControl` Property**

```csharp
public object SourceControl { get; }
```

- **Purpose**: The `SourceControl` property stores the control that triggered the event.
- **Why use `object` as the type?**
  - The `SourceControl` could be any type of UI element (like `Button`, `Rectangle`, `TextBox`, etc.). Using `object` allows the property to store any type of control.
  - This gives you flexibility in handling different control types triggering the same event.
  
#### 3. **Constructor**

```csharp
public BeamUpdateEventArgs(RoutedEvent routedEvent, object sourceControl)
    : base(routedEvent)
{
    SourceControl = sourceControl;
}
```

- **`RoutedEvent routedEvent`**:
  - This parameter is passed to the base constructor (`base(routedEvent)`) of `RoutedEventArgs`. This is required to initialize the event argument with the routed event that was triggered (like `UIElement.MouseLeftButtonDownEvent`).
  
- **`object sourceControl`**:
  - This parameter stores the control that triggered the event (e.g., the `Rectangle` that was clicked, or the `Button` that was pressed). This makes it easy to know **which control** triggered the event when you handle it later.

---

### 🔄 **How `BeamUpdateEventArgs` Works in Practice**

Let’s look at how we use `BeamUpdateEventArgs` in real-world scenarios with events.

#### **Raising the Event with `BeamUpdateEventArgs`**

When an event is triggered, we create an instance of `BeamUpdateEventArgs` to pass additional data about the event (specifically, the control that triggered it):

```csharp
// Create custom event args for the button click
var args = new BeamUpdateEventArgs(e.RoutedEvent, sender);

// Raise the unified event
UpdateBeamToJson?.Invoke(this, args);
```

- **`e.RoutedEvent`**: This is the routed event that triggered the action. For example, when a mouse button is clicked or when a button is pressed.
- **`sender`**: This is the control that triggered the event. In the case of a button click, `sender` will be a `Button`. In the case of a mouse click on a rectangle, `sender` will be a `Rectangle`.

By wrapping this data into a custom `BeamUpdateEventArgs`, we can pass both the event itself and the control that triggered it in a single object.

#### **Handling the Event in the Listener**

In the event handler, we can now check what kind of control triggered the event by accessing the `SourceControl` property:

```csharp
private void SaveCanvaToJson(object sender, BeamUpdateEventArgs e)
{
    // Access the control that triggered the event
    var source = e.SourceControl;

    if (source is Rectangle beam)
    {
        // Handle beam logic, save to JSON
        Console.WriteLine("Beam updated: Saving beam to JSON...");
    }
    else if (source is Button button)
    {
        // Handle button click, save to JSON
        Console.WriteLine("Button clicked: Saving canvas to JSON...");
    }
}
```

- The `SourceControl` property allows you to easily **determine which control** triggered the event.
- This way, both the button and the rectangle can trigger the same event (`UpdateBeamToJson`), and you can distinguish between them using the `SourceControl`.

---

### 🔄 **Why is This Useful?**

#### **1. Code Reusability**

By creating a unified event and using `BeamUpdateEventArgs`, we can handle multiple types of controls in one place:

- Instead of having separate handlers for a button click and mouse button event, we have **one unified handler**.
- This reduces duplication and makes your code cleaner.

#### **2. Flexibility**

With the `SourceControl` property being of type `object`, we can pass any control to the event handler. This allows you to easily extend the system to handle other controls (like `TextBox`, `ListView`, etc.) in the future without changing the event logic.

#### **3. Maintaining RoutedEvent Compatibility**

By inheriting from `RoutedEventArgs`, your custom event argument class is still compatible with WPF’s routing mechanism. This means you can continue using **routed events** (up/down event routing) and still pass additional custom information (like `SourceControl`) without breaking the event system.

---

### 🎨 **When to Use This Approach?**

This approach is great when you have:

- **Multiple controls** triggering similar actions that need to be handled in the same way (e.g., updating a canvas when either a rectangle is clicked or a button is pressed).
- A need to **extend event handling** to future controls without needing to refactor the entire event-handling mechanism.
- Complex event data that needs to be passed along with the event, like the source control, event arguments, or other contextual information.

---

### 🧩 **Conclusion**

The `BeamUpdateEventArgs` class is a powerful tool for **unifying event handling** in a clean and maintainable way. By encapsulating both the event and the source control in a single event argument, we create flexibility for adding new control types while keeping the code simple and consistent. 

In summary:

- **Custom EventArgs** allow you to encapsulate data and keep your event-handling code flexible.
- **Inheriting from `RoutedEventArgs`** ensures compatibility with WPF's routed event system.
- **Using `object` for the control source** gives you flexibility in handling multiple types of controls (buttons, rectangles, etc.) in the same event handler.

This pattern is an excellent way to simplify and scale your event-driven logic! 🎉

---

