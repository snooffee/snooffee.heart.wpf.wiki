### ✅ Step-by-Step: Move ComboBox Logic into a Helper Method

#### 🧩 1. **Create a Helper Method**

You can place this method in `TableControl` or in a new static helper class like `ComboBoxHelper`.

#### ✅ If using a static helper:

Create a new class:
**`Fw/Helpers/ControlHelper.cs`** (or similar)

```csharp
using System;
using System.Collections.Generic;
using System.Threading.Tasks;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Data;

namespace Fw.Helpers
{
    public static class ControlHelper
    {
        public static ComboBox CreateBoundComboBox(
    string bindingPath,
    double left,
    double top,
    IEnumerable<string> items,
    Func<object, SelectionChangedEventArgs, Task> selectionChangedHandler)
{
    var comboBox = new ComboBox
    {
        Width = 70,
        ItemsSource = items,
        DisplayMemberPath = ".",
        SelectedValuePath = ".",
        SelectedValue = "",
        Margin = new Thickness(0)
    };

    // Bind SelectedValue
    var binding = new Binding(bindingPath)
    {
        Mode = BindingMode.TwoWay,
        UpdateSourceTrigger = UpdateSourceTrigger.PropertyChanged
    };
    comboBox.SetBinding(ComboBox.SelectedValueProperty, binding);

    // Position
    Canvas.SetLeft(comboBox, left);
    Canvas.SetTop(comboBox, top);

    // Event
    comboBox.SelectionChanged += async (s, e) => await selectionChangedHandler(s, e);

    return comboBox;
}
    }
}
```


📄 **File:** `Fw/Helpers/ControlHelper.cs`
✅ This is now reusable for any list of combo values.

---

### 🧩 Step 2: Pass the List When Calling in Your View

Modify your `ConfigureCanvas()` like this:

```csharp
private void ConfigureCanvas()
{
    try
    {
        Canvas canvas = new Canvas();

        var directions = new List<string> { "前", "後", "左", "右" };

        var comboBoxSettings = new (string Name, string Binding, double Left, double Top)[]
        {
            ("Dim 1", "Dim1", 50, 350),
            ("Dim 2", "Dim2", 350, 100),
            ("Dim 3", "Dim3", 600, 350),
            ("Dim 4", "Dim4", 350, 500)
        };

        foreach (var (name, bind, left, top) in comboBoxSettings)
        {
            var comboBox = ControlHelper.CreateBoundComboBox(
                bindingPath: bind,
                left: left,
                top: top,
                items: directions,
                selectionChangedHandler: ComboBox_SelectionChanged
            );

            AssignComboBoxByName(name, comboBox);
            canvas.Children.Add(comboBox);
        }

        TableControl.CanvasContents = canvas;
    }
    catch (Exception ex)
    {
        MessageBox.Show($"Error configuring the canvas: {ex.Message}", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
    }
}
```

---

### ✅ Result

| Feature     | Description                                             |
| ----------- | ------------------------------------------------------- |
| 🔄 Reusable | You can reuse the helper for other combo lists          |
| 📦 Clean    | Combo values are passed cleanly from the calling method |
| 🔧 Flexible | You can localize or change values dynamically           |

---
