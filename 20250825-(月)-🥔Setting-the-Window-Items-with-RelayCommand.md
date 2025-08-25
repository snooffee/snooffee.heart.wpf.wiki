# 📝 Tutorial: Managing Opened Drawings and Activating Them in AvalonDock

## 1️⃣ Overview

In modern CAD-like WPF applications using AvalonDock:

* Users can **open multiple drawings (DWG, etc.)**.
* Each drawing is represented as a `DocumentContent` instance.
* A **MenuItem list** dynamically displays all opened documents.
* Selecting a menu item should **activate the document** (title and content).

Due to **AvalonDock quirks**, sometimes activating a document updates the **title** but **does not refresh the content**. We solve this by **simulating a mouse click** programmatically.

---

## 2️⃣ Displaying Opened Drawings in the Window Menu

### XAML Menu Binding

```xml
<MenuItem Header="ウィンドウ選択" ItemsSource="{Binding Documents}">
    <MenuItem.ItemTemplate>
        <DataTemplate>
            <MenuItem
                Header="{Binding Title}"
                Command="{Binding DataContext.ActivateDocumentCommand, ElementName=MainMenu}"
                CommandParameter="{Binding}" />
        </DataTemplate>
    </MenuItem.ItemTemplate>
</MenuItem>
```

### Explanation

* `ItemsSource="{Binding Documents}"`

  * `Documents` is an `ObservableCollection<DocumentContent>` in the ViewModel.
  * Automatically updates when new documents are added.

* `Header="{Binding Title}"`

  * Shows the document title (e.g., file name).

* `CommandParameter="{Binding}"`

  * Passes the **DocumentContent instance** to the `ActivateDocumentCommand`.

* `ElementName=MainMenu`

  * Ensures the command is fetched from the MainWindow’s DataContext.

---

## 3️⃣ ViewModel: DocumentContent Class

```csharp
public class DocumentContent : INotifyPropertyChanged, IDisposable
{
    public UIElement DisplayUI { get; set; }
    public string Title { get; set; }
    public bool IsActive { get; set; }

    // GUID to uniquely identify documents
    public Guid Guid { get; set; }

    // PropertyChanged implementation for binding
    public event PropertyChangedEventHandler PropertyChanged;
    void RaisePropertyChanged(string prop)
    {
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(prop));
    }
}
```

### Key Points

* Each document has a **unique Guid** (`Guid`) for identification.
* `Title` is displayed in the window menu.
* `IsActive` indicates which document is active.
* Implements `INotifyPropertyChanged` so UI updates automatically.

---

## 4️⃣ Activating a Document

```csharp
private RelayCommand<object> _activateDocumentCommand;
public ICommand ActivateDocumentCommand =>
    _activateDocumentCommand ??= new RelayCommand<object>(
        param =>
        {
            if (param is DocumentContent doc)
            {
                // 1️⃣ Activate document title
                DockingManager.ActiveContent = doc;

                // 2️⃣ Force content refresh via simulated mouse click
                GetCursorPos(out POINT originalPos);  // Save mouse position

                var screenWidth = SystemParameters.PrimaryScreenWidth;
                var screenHeight = SystemParameters.PrimaryScreenHeight;
                var centerX = (int)(screenWidth / 2);
                var centerY = (int)(screenHeight / 2);

                SetCursorPos(centerX, centerY);       // Move cursor to center
                mouse_event(MOUSEEVENTF_LEFTDOWN, 0, 0, 0, UIntPtr.Zero); // Click down
                mouse_event(MOUSEEVENTF_LEFTUP, 0, 0, 0, UIntPtr.Zero);   // Click up

                SetCursorPos(originalPos.X, originalPos.Y); // Restore cursor
            }
        },
        param => param is DocumentContent
    );
```

---

## 5️⃣ Understanding the WinAPI Section

```csharp
#region WinAPI
[DllImport("user32.dll")]
[return: MarshalAs(UnmanagedType.Bool)]
static extern bool SetCursorPos(int X, int Y);

[DllImport("user32.dll")]
static extern void mouse_event(uint dwFlags, uint dx, uint dy, uint dwData, UIntPtr dwExtraInfo);

[DllImport("user32.dll")]
[return: MarshalAs(UnmanagedType.Bool)]
static extern bool GetCursorPos(out POINT lpPoint);

[StructLayout(LayoutKind.Sequential)]
struct POINT
{
    public int X;
    public int Y;
}

private const uint MOUSEEVENTF_LEFTDOWN = 0x0002;
private const uint MOUSEEVENTF_LEFTUP = 0x0004;
#endregion
```

### Explanation

* **WinAPI**: Windows API (Application Programming Interface) is a set of functions in `user32.dll`, `kernel32.dll`, etc., for interacting with Windows OS features.

* **`SetCursorPos(int X, int Y)`**

  * Moves the **physical mouse pointer** to the specified screen coordinates.

* **`GetCursorPos(out POINT lpPoint)`**

  * Returns the current **mouse position**. Used to restore cursor after the simulated click.

* **`mouse_event`**

  * Simulates mouse actions: `LEFTDOWN` (press) and `LEFTUP` (release).

* **`POINT` struct**

  * Simple struct for storing X and Y coordinates of the mouse.

* **Constants**:

  * `MOUSEEVENTF_LEFTDOWN = 0x0002` → simulate mouse button press.
  * `MOUSEEVENTF_LEFTUP = 0x0004` → simulate mouse button release.

> 💡 This allows AvalonDock to **register a real click**, which forces the content to refresh, without user interaction.

---

## 6️⃣ Step-by-Step Flow

1. **Open a drawing**

   * `ReadCommand` is executed.
   * File dialog opens; user selects a file.
   * `DocumentContent` is created and added to `Documents`.
   * `DockingManager.ActiveContent` sets the title active.

2. **Window Menu List**

   * `<MenuItem Header="ウィンドウ選択">` binds to `Documents`.
   * Each item displays `Title`.
   * Selecting an item executes `ActivateDocumentCommand`.

3. **ActivateDocumentCommand**

   * Activates the document title.
   * Saves current mouse position.
   * Moves cursor to screen center.
   * Simulates left mouse click.
   * Restores mouse position.

4. **Result**

   * Document title is active.
   * Content is refreshed and visible immediately.
   * Mouse position is unchanged for the user.

---

## 7️⃣ Visual Diagram (Conceptual)

```
┌─────────────────────┐
│ Window Menu         │
│ ┌───────────────┐   │
│ │ Document1      │ ←┐│ ActivateCommand
│ │ Document2      │  ││  ┌──────────────┐
│ │ Document3      │  │└─▶| DockingManager│
│ └───────────────┘   │   └──────────────┘
│                     │
│ User selects item ──┘
│  → Command triggers
│  → Simulated mouse click
│  → Content refresh
└─────────────────────┘
```

---

## ✅ Tips

* Always use `ObservableCollection<DocumentContent>` for `Documents` to automatically update the menu.
* WinAPI click works **even if the document is not physically clicked by the user**.
* You can customize the click position or delay if needed for multi-monitor setups.

---




# Working Code by setting the mouse event to trigger the content
```xaml
<MenuItem Header="ウィンドウ選択" ItemsSource="{Binding Documents}">
    <MenuItem.ItemTemplate>
        <DataTemplate>
            <MenuItem
                Header="{Binding Title}"
                Command="{Binding DataContext.ActivateDocumentCommand, ElementName=MainMenu}"
                CommandParameter="{Binding}" />
        </DataTemplate>
    </MenuItem.ItemTemplate>
</MenuItem>
```
```csharp
private RelayCommand<object> _activateDocumentCommand;
public ICommand ActivateDocumentCommand =>
    _activateDocumentCommand ??= new RelayCommand<object>(
        param =>
        {
            if (param is DocumentContent doc)
            {
                // Activate the document title
                DockingManager.ActiveContent = doc;

                // Save current mouse position
                GetCursorPos(out POINT originalPos);

                // Calculate center of the primary screen
                var screenWidth = SystemParameters.PrimaryScreenWidth;
                var screenHeight = SystemParameters.PrimaryScreenHeight;
                var centerX = (int)(screenWidth / 2);
                var centerY = (int)(screenHeight / 2);

                // Move cursor to center
                SetCursorPos(centerX, centerY);

                // Mouse down
                mouse_event(MOUSEEVENTF_LEFTDOWN, 0, 0, 0, UIntPtr.Zero);

                // Mouse up
                mouse_event(MOUSEEVENTF_LEFTUP, 0, 0, 0, UIntPtr.Zero);

                // Restore original cursor position
                SetCursorPos(originalPos.X, originalPos.Y);
            }
        },
        param => param is DocumentContent
    );

#region WinAPI
[DllImport("user32.dll")]
[return: MarshalAs(UnmanagedType.Bool)]
static extern bool SetCursorPos(int X, int Y);

[DllImport("user32.dll")]
static extern void mouse_event(uint dwFlags, uint dx, uint dy, uint dwData, UIntPtr dwExtraInfo);

[DllImport("user32.dll")]
[return: MarshalAs(UnmanagedType.Bool)]
static extern bool GetCursorPos(out POINT lpPoint);

[StructLayout(LayoutKind.Sequential)]
struct POINT
{
    public int X;
    public int Y;
}

private const uint MOUSEEVENTF_LEFTDOWN = 0x0002;
private const uint MOUSEEVENTF_LEFTUP = 0x0004;
#endregion
```


---

```xaml
<Menu x:Name="MainMenu" Grid.Row="0">
    <!-- ... -->
    <MenuItem Header="ウィンドウ">
        <!-- ... -->
        <MenuItem Header="ウィンドウ選択" ItemsSource="{Binding Documents}">
            <MenuItem.ItemTemplate>
                <DataTemplate>
                    <MenuItem
                        Header="{Binding Title}"
                        Command="{Binding DataContext.ActivateDocumentCommand, ElementName=MainMenu}"
                        CommandParameter="{Binding}" />
                </DataTemplate>
            </MenuItem.ItemTemplate>
        </MenuItem>
    </MenuItem>
</Menu>

```

```csharp
// ViewModel
private RelayCommand<object> _activateDocumentCommand;
public ICommand ActivateDocumentCommand =>
    _activateDocumentCommand ??= new RelayCommand<object>(
        param =>
        {
            var doc = param as Display2DDocument;
            if (doc == null) return;
            DockingManager.ActiveContent = doc;
        },
        param => param is Display2DDocument
    );
```

# Revised Code 
```xaml
<MenuItem Header="ウィンドウ選択" ItemsSource="{Binding Documents}">
    <MenuItem.ItemTemplate>
        <DataTemplate>
            <MenuItem
                Header="{Binding Title}"
                Command="{Binding DataContext.ActivateDocumentCommand, ElementName=MainMenu}"
                CommandParameter="{Binding}" />
        </DataTemplate>
    </MenuItem.ItemTemplate>
</MenuItem>
```
```csharp
private RelayCommand<object> _activateDocumentCommand;
public ICommand ActivateDocumentCommand =>
    _activateDocumentCommand ??= new RelayCommand<object>(
        param =>
        {
            if (param is DocumentContent doc)
            {
                // Find the LayoutDocument in AvalonDock that wraps this DocumentContent
                var layoutDoc = DockingManager.Layout.Descendents()
                    .OfType<AvalonDock.Layout.LayoutDocument>()
                    .FirstOrDefault(d => d.Content == doc);

                if (layoutDoc != null)
                {
                    layoutDoc.IsActive = true;

                    // --- Send an automatic mouse click to force content refresh ---
                    var window = Application.Current.MainWindow;
                    if (window != null)
                    {
                        // Simulate a left mouse click at (1,1) relative to the window
                        var pt = new Point(1, 1);
                        var inputElement = window.InputHitTest(pt) as UIElement;
                        if (inputElement != null)
                        {
                            var mouseEventArgs = new MouseButtonEventArgs(Mouse.PrimaryDevice, Environment.TickCount, MouseButton.Left)
                            {
                                RoutedEvent = UIElement.MouseLeftButtonDownEvent,
                                Source = inputElement
                            };
                            inputElement.RaiseEvent(mouseEventArgs);

                            var mouseUpEventArgs = new MouseButtonEventArgs(Mouse.PrimaryDevice, Environment.TickCount, MouseButton.Left)
                            {
                                RoutedEvent = UIElement.MouseLeftButtonUpEvent,
                                Source = inputElement
                            };
                            inputElement.RaiseEvent(mouseUpEventArgs);
                        }
                    }
                }
            }
        },
        param => param is DocumentContent
    );
```
```csharp
using Fw.AvalonDockUtil;
using System;
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.ComponentModel;
using System.Linq;
using System.Windows;
using System.Windows.Input;
using System.Windows.Markup;

namespace Fw.AvalonDockUtil
{
    public class DocumentContent : INotifyPropertyChanged, IDisposable
    {
        public UIElement DisplayUI { get; set; }

        public event PropertyChangedEventHandler PropertyChanged;
        void RaisePropertyChanged(String prop)
        {
            var tmp = PropertyChanged;
            if (tmp != null)
            {
                tmp(this, new PropertyChangedEventArgs(prop));
            }
        }

        private bool disposed = false;

        public void Dispose()
        {
            Dispose(true);
            GC.SuppressFinalize(this);
        }

        protected virtual void Dispose(bool disposing)
        {
            if (!disposed)
            {
                if (disposing)
                {
                    // マネージドリソースの解放

                }
                // アンマネージドリソースの解放

                disposed = true;
            }
        }
        Guid m_guid;
        public Guid Guid
        {
            get { return m_guid; }
            set
            {
                if (m_guid == value) return;
                m_guid = value;
                RaisePropertyChanged("Guid");
                RaisePropertyChanged("ContentId");
            }
        }

        [ContentProperty]
        public string ContentId
        {
            get { return m_guid.ToString(); }
            set
            {
                var guid = Guid.Parse(value);
                Guid = guid;
            }
        }

        string m_title;
        [ContentProperty]
        public string Title
        {
            get { return m_title; }
            set
            {
                if (m_title == value) return;
                m_title = value;
                RaisePropertyChanged("Title");
            }
        }

        public DocumentContent()
            : this(Guid.NewGuid().ToString())
        {
            Title = "Untitled";
        }

        public DocumentContent(String contentId)
        {
            m_guid = Guid.Parse(contentId);
        }

        private bool _isActive;
        public bool IsActive
        {
            get => _isActive;
            set
            {
                if (_isActive == value) return;
                _isActive = value;
                RaisePropertyChanged(nameof(IsActive));
            }
        }
    }
}

```