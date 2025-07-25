## 🧭 **WPF Tutorial: 4 Smart Ways to Access Another UserControl’s Method Without Direct Reference**

### 🚀 *Call `TableControl.BindDataGrid<T>()` from a Separate UserControl*

---

### 🎯 **Goal**

You want to call the method:

```csharp
TableControl.BindDataGrid<EnvKoukannokumiawaseModel>();
```

...from **another UserControl** that does **not directly reference** the `TableControl`.

---

## 🏆 Tutorial Overview

We'll walk through **4 techniques**, step-by-step, each with easy-to-understand code and emoji icons:

| Option | Method                         | Best Use Case                         |
| ------ | ------------------------------ | ------------------------------------- |
| 🌐 1   | Public static instance         | Global/shared control                 |
| 🧭 2   | Visual Tree search             | Controls in the same visual hierarchy |
| 💌 3   | Delegate (Action)              | Loose coupling with direct link       |
| 🧱 4   | Constructor/property injection | Strong link, direct dependency        |

---

## 🌐 Option 1: **Static Instance - Global Access Anywhere**

### 🧠 Concept:

Make `TableControl` globally accessible using a static property.

### 🛠 Step-by-step:

#### 1. Create a static provider:

```csharp
public static class TableControlProvider
{
    public static TableControl? Instance { get; set; }
}
```

#### 2. In the parent (e.g., `MainWindow.xaml.cs`):

```csharp
public MainWindow()
{
    InitializeComponent();
    TableControlProvider.Instance = this.TableControl; // assuming x:Name="TableControl"
}
```

#### 3. In your `OtherUserControl`:

```csharp
TableControlProvider.Instance?.BindDataGrid<EnvKoukannokumiawaseModel>();
```

---

### ⚠ Pros & Cons

✅ Easy to access from anywhere
❌ Breaks encapsulation, not suitable for multi-window/multi-tab

---

## 🧭 Option 2: **Find `TableControl` via Visual Tree**

### 🧠 Concept:

Search the WPF visual tree to locate the control.

### 🔧 Add helper method:

```csharp
public static T? FindChild<T>(DependencyObject parent, string? childName = null)
    where T : DependencyObject
{
    if (parent == null) return null;

    for (int i = 0; i < VisualTreeHelper.GetChildrenCount(parent); i++)
    {
        var child = VisualTreeHelper.GetChild(parent, i);

        if (child is T t && (string.IsNullOrEmpty(childName) || 
            (child is FrameworkElement fe && fe.Name == childName)))
        {
            return t;
        }

        var result = FindChild<T>(child, childName);
        if (result != null)
            return result;
    }

    return null;
}
```

### 🚀 Usage from `OtherUserControl`:

```csharp
var parentWindow = Window.GetWindow(this);
var tableControl = FindChild<TableControl>(parentWindow, "TableControl");
tableControl?.BindDataGrid<EnvKoukannokumiawaseModel>();
```

---

### ⚠ Pros & Cons

✅ No static/global state
❌ Can be performance-heavy for large trees

---

## 💌 Option 3: **Use a Delegate for Loose Coupling**

### 🧠 Concept:

Let the `OtherUserControl` raise a signal (delegate), and the parent wires it to a method.

### 🧩 In `OtherUserControl.xaml.cs`:

```csharp
public Action? RefreshGridAction { get; set; }

private void SomeButton_Click(object sender, RoutedEventArgs e)
{
    RefreshGridAction?.Invoke();
}
```

### 🏗 In the parent control (e.g., `MainWindow.xaml.cs`):

```csharp
public MainWindow()
{
    InitializeComponent();

    OtherUserControl.RefreshGridAction = () =>
    {
        TableControl.BindDataGrid<EnvKoukannokumiawaseModel>();
    };
}
```

---

### ⚠ Pros & Cons

✅ Clean, decoupled
✅ Easy to test
❌ Requires parent to wire manually

---

## 🧱 Option 4: **Constructor Injection or Property Injection**

### 🧠 Concept:

Explicitly pass the `TableControl` to the `OtherUserControl`.

---

### ✏️ Define a constructor:

```csharp
public partial class OtherUserControl : UserControl
{
    private TableControl _tableControl;

    public OtherUserControl(TableControl tableControl)
    {
        InitializeComponent();
        _tableControl = tableControl;
    }

    private void SomeButton_Click(object sender, RoutedEventArgs e)
    {
        _tableControl.BindDataGrid<EnvKoukannokumiawaseModel>();
    }
}
```

---

### 🏗 In parent (e.g., `MainWindow.xaml.cs`):

```csharp
var otherControl = new OtherUserControl(this.TableControl);
```

---

### ⚠ Pros & Cons

✅ Best for tight logical coupling
✅ No global state
❌ You must control the creation of `OtherUserControl`

---

## 📌 Summary Table

| Option         | Code Style                      | Decoupling | Use When                    |
| -------------- | ------------------------------- | ---------- | --------------------------- |
| 🌐 Static      | `TableControlProvider.Instance` | ❌ Low      | Quick & dirty access        |
| 🧭 Visual Tree | `FindChild<T>(...)`             | ✅ Medium   | In same UI tree             |
| 💌 Delegate    | `Action? RefreshGridAction`     | ✅✅ High    | Modular, reusable controls  |
| 🧱 Injection   | Constructor or Property         | ✅✅ High    | Strongly related components |

---

## 🧪 Bonus Tip: Combine for Power

Use both **delegate + injection**:

```csharp
public class OtherUserControl : UserControl
{
    public Action? OnRequestRefresh { get; set; }
    public TableControl? Table { get; set; }
}
```

This gives you flexibility to either:

* Wire a callback (`OnRequestRefresh`)
* Or access the table directly (`Table?.BindDataGrid<T>()`)

---

