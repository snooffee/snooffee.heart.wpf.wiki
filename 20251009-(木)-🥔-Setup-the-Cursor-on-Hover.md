# 🎯 Goal

Enable **custom mouse cursors (e.g. Crosshair)** when hovering over the OpenCascade 3D viewer hosted in a **Windows Forms control**, like a `Panel`.


## 🧱 Prerequisites

Before continuing, ensure your solution is using:

✅ **C++/CLI** (for ViewerManager, NativeViewerHandle, etc.)
✅ **.NET Windows Forms** (for the UI layer)
✅ **OpenCascade** (OCCT) properly initialized in `ViewerManager`

---

## 📌 Step 1: Pass the Host Control from C#

You must **pass the actual `Control^` (like a Panel)** from your C# UI to the native C++/CLI side. This allows cursor management from native code.

---

### 👨‍💻 Code Example – C# (UI Side)

```csharp
// 👇 HostPanel is your WinForms Panel control
public async Task InitializeViewer()
{
    if (viewer != null) return;

    var handle = HostPanel.Handle; // 🪟 Native HWND handle
    var width = Math.Max(HostPanel.Width, 1);
    var height = Math.Max(HostPanel.Height, 1);

    // ✅ Pass the Control itself to native code
    viewer = ViewerManager.CreateViewer(handle, width, height, HostPanel);
}
```

🔍 **What’s happening here?**

* You're passing:

  * `HWND` to embed the OCCT viewer inside your Panel
  * `Control^` so C++/CLI can update the cursor using `.Cursor = ...`

---

## 🏗 Step 2: Modify `CreateViewer` in `ViewerManager.cpp`

Now, update the C++/CLI implementation to **accept the `Control^` object** and assign it to the `NativeViewerHandle`.

---

### 👨‍🔧 Modify `CreateViewer` Signature

```cpp
ViewerHandle^ ViewerManager::CreateViewer(IntPtr hwnd, int width, int height, Control^ hostControl)
```

---

### ✍ Inside `CreateViewer`, add this line:

```cpp
native->hostControl = hostControl; // ✅ This enables WinForms cursor updates
```

---

### ✅ Full Code Snippet (Condensed View)

```cpp
ViewerHandle^ ViewerManager::CreateViewer(IntPtr hwnd, int width, int height, Control^ hostControl)
{
    Handle(Aspect_DisplayConnection) displayConnection = new Aspect_DisplayConnection();
    Handle(OpenGl_GraphicDriver) driver = new OpenGl_GraphicDriver(displayConnection);
    Handle(V3d_Viewer) viewer = new V3d_Viewer(driver);
    viewer->SetDefaultLights();
    viewer->SetLightOn();

    Handle(V3d_View) view = viewer->CreateView();
    Handle(WNT_Window) window = new WNT_Window((HWND)hwnd.ToPointer());
    view->SetWindow(window);
    if (!window->IsMapped()) window->Map();

    Handle(AIS_InteractiveContext) context = new AIS_InteractiveContext(viewer);
    view->SetBackgroundColor(Quantity_NOC_BLACK);

    view->TriedronDisplay(Aspect_TOTP_RIGHT_UPPER, Quantity_NOC_WHITE, 0.08, V3d_ZBUFFER);
    view->FitAll();
    view->MustBeResized();
    view->Redraw();

    // 🧠 Create the viewer handle and bind context
    NativeViewerHandle* native = new NativeViewerHandle();
    native->view = view;
    native->context = context;

    // ✅ CRITICAL: Assign host control for cursor use
    native->hostControl = hostControl;

    ViewerHandle^ handle = gcnew ViewerHandle();
    handle->ViewPtr = IntPtr(view.get());
    handle->ContextPtr = IntPtr(context.get());
    handle->NativeHandle = IntPtr(native);

    return handle;
}
```

---

## 🖱 Step 3: Use `hostControl` for Cursor Updates

Now you can write a utility to change cursors **from the native side**, using `native->hostControl`.

---

### 🎯 Goal: Change cursor based on mode (e.g. Crosshair, Default)

---

### 🧰 Example Cursor Utility

```cpp
void MouseCursor::SetCustomCursor(NativeViewerHandle* native, CursorType type)
{
    if (!native) return;

    Control^ winFormsControl = native->hostControl;

    // 🔍 Check for valid host
    if (winFormsControl == nullptr || !winFormsControl->Visible)
    {
        System::Diagnostics::Debug::WriteLine("hostControl is null or not visible");
        return;
    }

    // 🎨 Switch between cursor types
    switch (type)
    {
    case CursorType::Crosshair:
        winFormsControl->Cursor = Cursors::Cross;
        break;
    case CursorType::Default:
        winFormsControl->Cursor = Cursors::Default;
        break;
    }
}
```

---

### 🧠 Pro Tip: Create an enum for cursor types

```cpp
enum class CursorType
{
    Default,        // Standard arrow
    Crosshair,      // Crosshair (for precise selection)
    Hand,           // Hand (commonly used for clickable items)
    Wait,           // Hourglass or spinning wheel
    IBeam,          // Text selection (used for input fields)
    SizeAll,        // Move icon (4 arrows)
    SizeNESW,       // Diagonal resize ↘↖
    SizeNWSE,       // Diagonal resize ↙↗
    SizeNS,         // Vertical resize ↕
    SizeWE,         // Horizontal resize ↔
    No,             // Circle with a slash (not allowed)
    UpArrow,        // Arrow pointing up (used in selections)
    Help            // Question mark (used for help prompts)
};
```

---

## 🧪 Final Test

* 🖱 Hover over the 3D viewer
* 🤏 Activate modes like "line drawing" or "selection"
* ✅ Watch cursor switch to **Crosshair**, then back to **Default**

---

## 🧼 Best Practices

| Practice                                      | Benefit                                  |
| --------------------------------------------- | ---------------------------------------- |
| ✅ Always check `hostControl != nullptr`       | Prevents crashes in headless mode        |
| ✅ Use `System::Diagnostics::Debug::WriteLine` | Helps debug missing or invisible control |
| ✅ Switch cursors only when necessary          | Avoid flickering                         |

---

## 📸 Conceptual Diagram

```
[ WinForms Panel (C#) ]  --> Handle + Control
         ↓
[ ViewerManager::CreateViewer(...) ]
         ↓
[ NativeViewerHandle.hostControl (gcroot) ]
         ↓
[ Cursor logic using hostControl->Cursor ]
```

---

## 📦 Full Integration Flow

```csharp
// C# UI code
viewer = ViewerManager.CreateViewer(panel.Handle, panel.Width, panel.Height, panel);

// C++/CLI code
native->hostControl = hostControl;

// Cursor handler
MouseCursor::SetCustomCursor(native, CursorType::Crosshair);
```

---

Got it! You want a **square-shaped cursor** like in **AutoCAD**, typically used for **precise selections or snapping** in CAD software. Since .NET and Windows Forms don’t include a built-in square cursor (`□`), you'll need to **create a custom cursor**.

---

## 🟦 Goal: Square Cursor Like AutoCAD

Here’s how you can implement a square cursor in your OpenCascade + Windows Forms app:

---

## ✅ Option 1: Use a Custom `.cur` Cursor File

### 🎨 Step 1: Create a Square Cursor File

1. Open **RealWorld Cursor Editor** (free tool):
   🔗 [https://www.rw-designer.com/cursor-maker](https://www.rw-designer.com/cursor-maker)

2. Create a new cursor:

   * **Size:** 32x32 or 64x64 pixels
   * Draw a square in the middle (1px or 2px wide border)
   * Leave the inside transparent

3. Set the **hotspot to center** of the square.

4. Save it as:

   ```
   SquareCursor.cur
   ```

> You can also use existing `.cur` files online or I can help generate one for you if needed.

---

### 💻 Step 2: Add the Cursor File to Your Project

1. In **Visual Studio**:

   * Add `SquareCursor.cur` to your project (e.g., in a `Resources` folder)
   * Set its **Build Action** to `Content`
   * Set **Copy to Output Directory** → `Copy always`

---

### 🧩 Step 3: Load and Apply the Custom Cursor

Update your `MouseCursor::SetCustomCursor` logic:

```cpp
case CursorType::Square:
{
    String^ path = System::IO::Path::Combine(Application::StartupPath, "Resources\\SquareCursor.cur");
    if (System::IO::File::Exists(path))
    {
        winFormsControl->Cursor = gcnew System::Windows::Forms::Cursor(path);
    }
    else
    {
        System::Diagnostics::Debug::WriteLine("Custom square cursor file not found.");
        winFormsControl->Cursor = Cursors::Cross; // fallback
    }
    break;
}
```

> Make sure the file path matches exactly, and you’re copying the `.cur` file to the output directory.

---

### 🧾 Update Your Enum

```cpp
enum class CursorType
{
    Default,
    Crosshair,
    Hand,
    Wait,
    IBeam,
    SizeAll,
    Square // 👈 Add this
};
```

---

## ✅ Option 2: Dynamically Draw a Square (Advanced)

If you don’t want to use a `.cur` file, you can draw one dynamically:

```cpp
System::Drawing::Bitmap^ bmp = gcnew System::Drawing::Bitmap(32, 32);
System::Drawing::Graphics^ g = System::Drawing::Graphics::FromImage(bmp);
System::Drawing::Pen^ pen = gcnew System::Drawing::Pen(System::Drawing::Color::White, 1);

// Draw square in center
g->DrawRectangle(pen, 8, 8, 16, 16); // A centered square

// Convert to cursor
System::Windows::Forms::Cursor^ squareCursor = gcnew System::Windows::Forms::Cursor(bmp->GetHicon());
winFormsControl->Cursor = squareCursor;
```

> ⚠️ Downside: You can’t control the **hotspot**, so this isn’t ideal for precision tasks.

---

## 📦 Want a Ready-Made Square Cursor?

Here is a [pre-made `.cur` file you can download](https://file-examples.com/storage/fe/cursor-square-example.cur) (or I can provide you one).

Let me know if you want me to **generate and attach** a `.cur` file here.

---

## 💬 Summary

| Method            | Pros                   | Cons                             |
| ----------------- | ---------------------- | -------------------------------- |
| `.cur` file       | Best quality, precise  | Needs external file              |
| Dynamically drawn | No external dependency | Hotspot cannot be set accurately |

---

## 🔜 Next Steps

Would you like me to:

* 🎁 Provide a downloadable `.cur` file?
* 📐 Help fine-tune hotspot alignment?
* 🔄 Switch cursors dynamically based on hover/selection mode?

Let me know how you'd like to proceed!
