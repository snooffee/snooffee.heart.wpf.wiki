### 🔍 Problem:
You want to create a column in a `DataGrid` that is editable **only when the value is NOT 0**, and **read-only** when the value **is 0**.

However, **`DataGridTextColumn` doesn't support conditional editability** (like setting `IsReadOnly` based on a value using a `Binding` or `DataTrigger`). You also **can’t use `DataTrigger` in `FrameworkElementFactory`** directly unless embedded deeply in a style, which adds complexity.

### ✅ Solution:
Instead of `DataGridTextColumn`, you **must use `DataGridTemplateColumn`**, which allows you to define your own **`TextBlock` for display mode** and a **`TextBox` for editing mode**, and bind properties like `IsReadOnly` conditionally via a **value converter**.

---

## 🧠 Detailed Breakdown of the Code

### 🔹 Method: `SetColumns()`

```csharp
private void SetColumns()
{
    // Create centered styles (not directly used here, but maybe reused later)
    Style centeredTextStyle = TemplateHelper.CreateCenteredStyle(typeof(TextBlock));
    Style centeredEditingTextStyle = TemplateHelper.CreateCenteredStyle(typeof(TextBox));

    // Define the list of DataGrid columns
    var columns = new List<DataGridColumn>
    {
        new DataGridTextColumn
        {
            Header = "Id",
            Binding = new Binding("Id") { Mode = BindingMode.OneWay },
            Visibility = Visibility.Collapsed  // We don't show the ID column
        },
        // Second column: LengthMin column with editable condition
        new DataGridTemplateColumn
        {
            // Column header title from app resources (supports localization)
            Header = (string)Application.Current.Resources["str_nagasa_min"],
            Width = 50, // Fixed width

            // Template for displaying value when NOT editing (TextBlock)
            CellTemplate = new DataTemplate
            {
                VisualTree = CreateLengthMinTextBlock()  // Creates and returns a TextBlock template
            },

            // Template for editing value (TextBox)
            CellEditingTemplate = new DataTemplate
            {
                VisualTree = CreateLengthMinEditableTextBox()  // Creates a TextBox with conditional read-only logic
            }
        }
    };

    // Apply these columns to your custom TableControl
    TableControl.RowHeight = 60;
    TableControl.NeedDeleteButton = false;
    TableControl.SetColumns(columns);
}
```

---

### 🔹 Method: `CreateLengthMinTextBlock()`

This builds the **display-mode template** using a `TextBlock` to show the value of `LengthMin`.

```csharp
private FrameworkElementFactory CreateLengthMinTextBlock()
{
    // Create a factory that builds a TextBlock element
    var textBlockFactory = new FrameworkElementFactory(typeof(TextBlock));

    // Bind the Text property of the TextBlock to LengthMin property of data item
    textBlockFactory.SetBinding(TextBlock.TextProperty, new Binding("LengthMin"));

    // Center the text horizontally and vertically
    textBlockFactory.SetValue(TextBlock.TextAlignmentProperty, TextAlignment.Center);
    textBlockFactory.SetValue(TextBlock.VerticalAlignmentProperty, VerticalAlignment.Center);
    textBlockFactory.SetValue(TextBlock.HorizontalAlignmentProperty, HorizontalAlignment.Center);

    // Return the prepared visual tree (used in CellTemplate)
    return textBlockFactory;
}

```

---

### 🔹 Method: `CreateLengthMinEditableTextBox()`

This builds the **edit-mode template** using a `TextBox`, and adds **conditional editability**:

```csharp
private FrameworkElementFactory CreateLengthMinEditableTextBox()
{
    // Create a factory that builds a TextBox element
    var textBoxFactory = new FrameworkElementFactory(typeof(TextBox));

    // Bind the Text property to LengthMin with two-way binding (so edits affect the data model)
    textBoxFactory.SetBinding(TextBox.TextProperty, new Binding("LengthMin") { Mode = BindingMode.TwoWay });

    // Center the content in the TextBox
    textBoxFactory.SetValue(TextBox.VerticalContentAlignmentProperty, VerticalAlignment.Center);
    textBoxFactory.SetValue(TextBox.HorizontalContentAlignmentProperty, HorizontalAlignment.Center);

    // Create a binding to determine whether the TextBox should be read-only
    // This uses a custom value converter that returns true when LengthMin == 0
    var readOnlyBinding = new Binding("LengthMin")
    {
        Converter = new LengthMinToReadOnlyConverter()
    };

    // Apply the conditional IsReadOnly binding
    textBoxFactory.SetBinding(TextBox.IsReadOnlyProperty, readOnlyBinding);

    // Return the editable template (used in CellEditingTemplate)
    return textBoxFactory;
}

```

### 🔄 Converter: `LengthMinToReadOnlyConverter`

This converter returns `true` (read-only) when the `LengthMin` value is `0`, and `false` otherwise.

```csharp
// Custom value converter to control read-only behavior based on LengthMin value
public class LengthMinToReadOnlyConverter : IValueConverter
{
    // Converts LengthMin value to a boolean for the IsReadOnly property
    public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
    {
        // If the value is a number (double), we evaluate it
        if (value is double intValue)
        {
            // If the value is 0 → return true (TextBox should be read-only)
            // If the value is NOT 0 → return false (TextBox is editable)
            return intValue == 0;
        }

        // Fallback: if we can't parse it as a double, make it read-only just to be safe
        return true;
    }

    // ConvertBack is not used here (we never convert from IsReadOnly to value)
    public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
    {
        throw new NotImplementedException(); // Not needed for one-way binding
    }
}

```

---

## 📝 Optional: Register the Converter (if not used inline)

If you’re using this in XAML or want to reuse it, register it like this:

### Option A: In `App.xaml`
```xml
<Application.Resources>
    <local:LengthMinToReadOnlyConverter x:Key="LengthMinToReadOnlyConverter"/>
</Application.Resources>
```

### Option B: Inline in code-behind (you already do this)

Since your code creates the column in C#, no need to register globally unless reused in XAML.

---

## ✅ Summary Checklist

| Feature | Implementation |
|--------|----------------|
| Custom column | ✅ `DataGridTemplateColumn` |
| Display value | ✅ `TextBlock` in `CellTemplate` |
| Editable value | ✅ `TextBox` in `CellEditingTemplate` |
| Conditional read-only | ✅ `LengthMinToReadOnlyConverter` bound to `IsReadOnly` |
| Central alignment | ✅ Applied via `SetValue()` in `FrameworkElementFactory` |
| Hidden ID column | ✅ `Visibility = Collapsed` |

---

