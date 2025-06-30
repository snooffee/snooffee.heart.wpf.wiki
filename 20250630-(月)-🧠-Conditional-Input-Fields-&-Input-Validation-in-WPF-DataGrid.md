## 🎯 Goal

We want to achieve two things:

### ✅ A. Conditional Editability Based on Qty Value

| Qty Value | Gap1 Editable | Gap2 Editable |
| --------- | ------------- | ------------- |
| 0         | ❌ No          | ❌ No          |
| 1–2       | ✅ Yes         | ❌ No          |
| ≥3        | ✅ Yes         | ✅ Yes         |

### ✅ B. Prevent Invalid User Input

* Prevent typing negative numbers
* Prevent letters/symbols
* Reset empty fields to `0`

---

## ✅ Benefits of Using `DataGridTemplateColumn`

### ❌ Not Good: `DataGridTextColumn`

```csharp
new DataGridTextColumn
{
    Header = "Thickness2",
    Binding = new Binding("Thickness2"),
    EditingElementStyle = centeredEditingTextStyle
}
```

**Limitations:**

* Cannot apply conditional logic to enable/disable editing
* No way to inject validation logic (like filtering text input)

### ✅ Good: `DataGridTemplateColumn`

```csharp
new DataGridTemplateColumn
{
    Header = "Thickness2",
    CellTemplate = TemplateHelper.CreateTextBlockTemplate("Thickness2", null),
    CellEditingTemplate = TemplateHelper.CreateValidatedTextBoxTemplate("Thickness2", "IsQtyReadOnly")
}
```

**Benefits:**

* Allows full control via template
* Easy to apply `IsReadOnly`, validation, and styling
* Scalable and maintainable

---

# 1. 📄 TemplateHelper.cs - Code Walkthrough

## ✏️ TextBlock Template (Read-only view)

```csharp
public static DataTemplate CreateTextBlockTemplate(string bindingPath, IValueConverter converter)
{
    var textBlockFactory = new FrameworkElementFactory(typeof(TextBlock));
    textBlockFactory.SetValue(TextBlock.HorizontalAlignmentProperty, HorizontalAlignment.Center);
    textBlockFactory.SetValue(TextBlock.VerticalAlignmentProperty, VerticalAlignment.Center);
    textBlockFactory.SetValue(TextBlock.TextAlignmentProperty, TextAlignment.Center);

    var binding = new Binding(bindingPath) { Converter = converter };
    textBlockFactory.SetBinding(TextBlock.TextProperty, binding);

    return new DataTemplate { VisualTree = textBlockFactory };
}
```

**🔎 Purpose:**

* Renders text (e.g. Gap1) centered with optional conversion (e.g. zero-to-empty)

---

## ✏️ TextBox Template (With ReadOnly Binding)

```csharp
public static DataTemplate CreateTextBoxTemplate(string bindingPath, IValueConverter converter, string isReadOnlyBindingPath)
{
    var textBoxFactory = new FrameworkElementFactory(typeof(TextBox));
    textBoxFactory.SetValue(TextBox.HorizontalContentAlignmentProperty, HorizontalAlignment.Center);
    textBoxFactory.SetValue(TextBox.VerticalContentAlignmentProperty, VerticalAlignment.Center);
    textBoxFactory.AddHandler(TextBox.TextChangedEvent, new TextChangedEventHandler(HandleEmptyTextBoxToZero));

    var textBinding = new Binding(bindingPath)
    {
        Mode = BindingMode.TwoWay,
        UpdateSourceTrigger = UpdateSourceTrigger.PropertyChanged,
        Converter = converter
    };
    textBoxFactory.SetBinding(TextBox.TextProperty, textBinding);

    var readOnlyBinding = new Binding(isReadOnlyBindingPath);
    textBoxFactory.SetBinding(TextBox.IsReadOnlyProperty, readOnlyBinding);

    return new DataTemplate { VisualTree = textBoxFactory };
}
```

**🔎 Purpose:**

* Renders editable TextBox
* Dynamically disables editing if bound property (e.g. `IsGap1ReadOnly`) is true

---

## ✏️ Validated TextBox (With Input Rules)

```csharp
public static DataTemplate CreateValidatedTextBoxTemplate(string bindingPath, string isReadOnlyBindingPath)
{
    var textBoxFactory = new FrameworkElementFactory(typeof(TextBox));
    textBoxFactory.SetValue(TextBox.HorizontalContentAlignmentProperty, HorizontalAlignment.Center);
    textBoxFactory.SetValue(TextBox.VerticalContentAlignmentProperty, VerticalAlignment.Center);

    var textBinding = new Binding(bindingPath)
    {
        Mode = BindingMode.TwoWay,
        UpdateSourceTrigger = UpdateSourceTrigger.PropertyChanged
    };
    textBoxFactory.SetBinding(TextBox.TextProperty, textBinding);

    var readOnlyBinding = new Binding(isReadOnlyBindingPath);
    textBoxFactory.SetBinding(TextBox.IsReadOnlyProperty, readOnlyBinding);

    textBoxFactory.AddHandler(TextBox.PreviewTextInputEvent, new TextCompositionEventHandler(ValidatePositiveNumberInput));
    textBoxFactory.AddHandler(DataObject.PastingEvent, new DataObjectPastingEventHandler(ValidatePasteInput));
    textBoxFactory.AddHandler(TextBox.TextChangedEvent, new TextChangedEventHandler(HandleEmptyTextBoxToZero));

    return new DataTemplate { VisualTree = textBoxFactory };
}
```

**🔎 Purpose:**

* Ensures only positive numbers can be typed
* If the field is cleared, reverts to `0`

### Validation Helpers:

```csharp
public static void HandleEmptyTextBoxToZero(object sender, TextChangedEventArgs e)
{
    if (sender is TextBox textBox && string.IsNullOrWhiteSpace(textBox.Text))
    {
        textBox.Text = "0";
        textBox.CaretIndex = textBox.Text.Length;
    }
}

public static void ValidatePositiveNumberInput(object sender, TextCompositionEventArgs e)
{
    e.Handled = !Regex.IsMatch(e.Text, @"^[0-9]*\.?[0-9]*$");
}

public static void ValidatePasteInput(object sender, DataObjectPastingEventArgs e)
{
    if (e.DataObject.GetDataPresent(typeof(string)))
    {
        string text = (string)e.DataObject.GetData(typeof(string));
        if (!Regex.IsMatch(text, @"^[0-9]*\.?[0-9]*$"))
        {
            e.CancelCommand();
        }
    }
    else
    {
        e.CancelCommand();
    }
}
```

---

# 2. 📅 EnvPanelModel.cs - The Brains

```csharp
public int Qty
{
    get => _qty;
    set
    {
        if (value < 0) value = 0;

        if (_qty != value)
        {
            _qty = value;
            OnPropertyChanged();
            OnPropertyChanged(nameof(IsGap1ReadOnly));
            OnPropertyChanged(nameof(IsGap2ReadOnly));

            if (_qty == 0 && Gap1 != AppDbConfig.EmptyValue) Gap1 = AppDbConfig.EmptyValue;
            if (_qty < 3 && Gap2 != 0) Gap2 = 0;
        }
    }
}

public bool IsGap1ReadOnly => Qty == 0;
public bool IsGap2ReadOnly => Qty < 3;
```

**🔎 What This Does:**

* Enforces that `Qty` is non-negative
* Auto-updates `Gap1` and `Gap2` depending on the `Qty`
* Triggers re-binding of read-only status in DataGrid

---

# 3. 📝 EnvPanelView\.xaml.cs - Column Definitions

```csharp
new DataGridTemplateColumn
{
    Header = "Gap1",
    Width = 90,
    CellTemplate = TemplateHelper.CreateTextBlockTemplate("Gap1", zeroConverter),
    CellEditingTemplate = TemplateHelper.CreateTextBoxTemplate("Gap1", zeroConverter, "IsGap1ReadOnly")
},
new DataGridTemplateColumn
{
    Header = "Gap2",
    Width = 90,
    CellTemplate = TemplateHelper.CreateTextBlockTemplate("Gap2", zeroConverter),
    CellEditingTemplate = TemplateHelper.CreateTextBoxTemplate("Gap2", zeroConverter, "IsGap2ReadOnly")
}
```

**🔎 Purpose:**

* Uses different templates for view vs edit mode
* Binds read-only logic to `IsGap1ReadOnly` and `IsGap2ReadOnly`

---

# 🎉 Final Result

| Qty | Gap1 | Gap2 | Validation           |
| --- | ---- | ---- | -------------------- |
| 0   | ❌    | ❌    | ✅ Prevent all edit   |
| 1–2 | ✅    | ❌    | ✅ Only Gap1 editable |
| ≥3  | ✅    | ✅    | ✅ All editable       |

---

# 🚀 Summary

This solution uses a clean, flexible design pattern with WPF `DataTemplate`s, `FrameworkElementFactory`, and model-driven logic. It makes your UI:

* Dynamic → responds to Qty
* Safe → blocks bad input
* Maintainable → clearly separated concerns

---

# CODE

## EnvPanelModel.cs
```csharp
using Fw.Data;
using Fw.StaticMenu.DynamicMenuItem.ViewModels;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;
namespace Fw.Models
{
    public class EnvPanelModel : BaseViewModel, IHasId
    {
        private long _id;
        private string? _title;
        private string _spec;
        private int _qty, _deleteable;

        private double _length, _width, _height, _thickness, _thickness2, _cheight, _cheightline;
        private double _gap1, _gap2;

        [Key]
        public long Id { get => _id; set => SetProperty(ref _id, value); }

        public string Title { get => _title; set => SetProperty(ref _title, value); }
        [Required]
        public string Spec { get => _spec; set => SetProperty(ref _spec, value); }

        public int Deleteable { get => _deleteable; set => SetProperty(ref _deleteable, value); }
        public int IsEdited { get; set; }
        public DateTime LastModified { get; set; } = DateTime.Now.AddYears(-1);
        public double Length { get => _length; set => SetProperty(ref _length, value); }

        public double Height { get => _height; set => SetProperty(ref _height, value); }

        public double Thickness { get => _thickness; set => SetProperty(ref _thickness, value); }

        public double Width { get => _width; set => SetProperty(ref _width, value); }

        public double Thickness2 { get => _thickness2; set => SetProperty(ref _thickness2, value); }

        public int Qty
        {
            get => _qty;
            set
            {
                if (value < 0)
                {
                    value = 0; 
                }
                if (_qty != value)
                {
                    _qty = value;
                    OnPropertyChanged();
                    OnPropertyChanged(nameof(IsGap1ReadOnly));
                    OnPropertyChanged(nameof(IsGap2ReadOnly));
                    if (_qty == 0 && (Gap1 != 0 || Gap1 != AppDbConfig.EmptyValue))
                    {
                        Gap1 = AppDbConfig.EmptyValue;
                    }
                    if (_qty < 3 && (Gap2 != 0 ))
                    {
                        Gap2 = 0;
                    }
                }
            }
        }

        public double Gap1 { get => _gap1; set => SetProperty(ref _gap1, value); }

        public double Gap2 { get => _gap2; set => SetProperty(ref _gap2, value); }

        [NotMapped]
        public double Canva_Height { get => _cheight; set => SetProperty(ref _cheight, value); }
        [NotMapped]
        public double Canva_Height_Line { get => _cheightline; set => SetProperty(ref _cheightline, value); }

        // Override ToString to provide meaningful output
        public override string ToString()
        {
            return $"EnvPanelModel [呼称={Title}, 合板幅={Length}, 合板高さ={Height}]";
        }

        public bool IsGap1ReadOnly => Qty == 0;
        public bool IsGap2ReadOnly => Qty < 3;


    }
}

```

## EnvPanelView.xaml.cs
```csharp
public void SetColumns()
{
    Style centeredTextStyle = TemplateHelper.CreateCenteredStyle(typeof(TextBlock));
    Style centeredEditingTextStyle = TemplateHelper.CreateCenteredStyle(typeof(TextBox));
    var zeroConverter = new ZeroToEmptyStringConverter();
    var columns = new List<DataGridColumn>
    {
        new DataGridTextColumn
        {
            Header = "Id",
            Binding = new Binding("Id"),
            Visibility = Visibility.Collapsed
        },
        new DataGridTextColumn
        {
            Header = (string)Application.Current.Resources["str_koshou"],
            Binding = new Binding("Title"),
            Width = 130,
            ElementStyle = centeredTextStyle,
            EditingElementStyle = centeredEditingTextStyle
        },
        new DataGridTemplateColumn
        {
            Header = (string)Application.Current.Resources["str_gouhanhaba"],
            Width = 50,
            CellTemplate = TemplateHelper.CreateTextBlockTemplate("Length", zeroConverter),
            CellEditingTemplate = TemplateHelper.CreateTextBoxTemplate("Length", zeroConverter, null)
        },
        new DataGridTemplateColumn
        {
            Header = (string)Application.Current.Resources["str_gouhantakasa"],
            Width = 50,
            CellTemplate = TemplateHelper.CreateTextBlockTemplate("Height", zeroConverter),
            CellEditingTemplate = TemplateHelper.CreateTextBoxTemplate("Height", zeroConverter, null)
        },
        new DataGridTemplateColumn
        {
            Header = (string)Application.Current.Resources["str_gouhanatsusa"],
            Width = 50,
            CellTemplate = TemplateHelper.CreateTextBlockTemplate("Thickness", zeroConverter),
            CellEditingTemplate = TemplateHelper.CreateTextBoxTemplate("Thickness", zeroConverter, null)
        },
        new DataGridTemplateColumn
        {
            Header = (string)Application.Current.Resources["str_sangihaba"],
            Width = 50,
            CellTemplate = TemplateHelper.CreateTextBlockTemplate("Width", null),
            CellEditingTemplate = TemplateHelper.CreateValidatedTextBoxTemplate("Width", null)
        },
        new DataGridTemplateColumn
        {
            Header = (string)Application.Current.Resources["str_sangitakasa"],
            Width = 60,
            CellTemplate = TemplateHelper.CreateTextBlockTemplate("Thickness2", null),
            CellEditingTemplate = TemplateHelper.CreateValidatedTextBoxTemplate("Thickness2", null)
        },
        new DataGridTemplateColumn
        {
            Header = (string)Application.Current.Resources["str_chukansangihonsu"],
            Width = 90,
            CellTemplate = TemplateHelper.CreateTextBlockTemplate("Qty", null),
            CellEditingTemplate = TemplateHelper.CreateValidatedTextBoxTemplate("Qty", "IsQtyReadOnly")
        },
        new DataGridTemplateColumn
        {
            Header = (string)Application.Current.Resources["str_chukansangisukima1"],
            Width = 90,
            CellTemplate = TemplateHelper.CreateTextBlockTemplate("Gap1", zeroConverter),
            CellEditingTemplate = TemplateHelper.CreateTextBoxTemplate("Gap1", zeroConverter, "IsGap1ReadOnly")
        },
        new DataGridTemplateColumn
        {
            Header = (string)Application.Current.Resources["str_chukansangisukima2"],
            Width = 90,
            CellTemplate = TemplateHelper.CreateTextBlockTemplate("Gap2", zeroConverter),
            CellEditingTemplate = TemplateHelper.CreateTextBoxTemplate("Gap2", zeroConverter, "IsGap2ReadOnly")
        }
    };
    TableControl.SetColumns(columns);
}
```

## TemplateHelper.cs
```csharp
public static DataTemplate CreateTextBlockTemplate(string bindingPath, IValueConverter converter)
{
    var textBlockFactory = new FrameworkElementFactory(typeof(TextBlock));
    textBlockFactory.SetValue(TextBlock.HorizontalAlignmentProperty, HorizontalAlignment.Center);
    textBlockFactory.SetValue(TextBlock.VerticalAlignmentProperty, VerticalAlignment.Center);
    textBlockFactory.SetValue(TextBlock.TextAlignmentProperty, TextAlignment.Center);

    var binding = new Binding(bindingPath)
    {
        Converter = converter
    };

    textBlockFactory.SetBinding(TextBlock.TextProperty, binding);

    return new DataTemplate
    {
        VisualTree = textBlockFactory
    };
}

public static DataTemplate CreateTextBoxTemplate(string bindingPath, IValueConverter converter, string isReadOnlyBindingPath)
{
    var textBoxFactory = new FrameworkElementFactory(typeof(TextBox));
    textBoxFactory.SetValue(TextBox.HorizontalContentAlignmentProperty, HorizontalAlignment.Center);
    textBoxFactory.SetValue(TextBox.VerticalContentAlignmentProperty, VerticalAlignment.Center);
    textBoxFactory.AddHandler(TextBox.TextChangedEvent, new TextChangedEventHandler(HandleEmptyTextBoxToZero));
    var textBinding = new Binding(bindingPath)
    {
        Mode = BindingMode.TwoWay,
        UpdateSourceTrigger = UpdateSourceTrigger.PropertyChanged,
        Converter = converter
    };
    textBoxFactory.SetBinding(TextBox.TextProperty, textBinding);

    var readOnlyBinding = new Binding(isReadOnlyBindingPath);
    textBoxFactory.SetBinding(TextBox.IsReadOnlyProperty, readOnlyBinding);

    return new DataTemplate
    {
        VisualTree = textBoxFactory
    };
}


public static DataTemplate CreateValidatedTextBoxTemplate(string bindingPath, string isReadOnlyBindingPath)
{
    var textBoxFactory = new FrameworkElementFactory(typeof(TextBox));
    textBoxFactory.SetValue(TextBox.HorizontalContentAlignmentProperty, HorizontalAlignment.Center);
    textBoxFactory.SetValue(TextBox.VerticalContentAlignmentProperty, VerticalAlignment.Center);

    // Bind Text
    var textBinding = new Binding(bindingPath)
    {
        Mode = BindingMode.TwoWay,
        UpdateSourceTrigger = UpdateSourceTrigger.PropertyChanged
    };
    textBoxFactory.SetBinding(TextBox.TextProperty, textBinding);

    // Bind IsReadOnly
    var readOnlyBinding = new Binding(isReadOnlyBindingPath);
    textBoxFactory.SetBinding(TextBox.IsReadOnlyProperty, readOnlyBinding);

    // Attach PreviewTextInput and Pasting validation
    textBoxFactory.AddHandler(TextBox.PreviewTextInputEvent, new TextCompositionEventHandler(ValidatePositiveNumberInput));
    textBoxFactory.AddHandler(DataObject.PastingEvent, new DataObjectPastingEventHandler(ValidatePasteInput));
    textBoxFactory.AddHandler(TextBox.TextChangedEvent, new TextChangedEventHandler(HandleEmptyTextBoxToZero));

    return new DataTemplate { VisualTree = textBoxFactory };
}

public static void HandleEmptyTextBoxToZero(object sender, TextChangedEventArgs e)
{
    if (sender is TextBox textBox && string.IsNullOrWhiteSpace(textBox.Text))
    {
        textBox.Text = "0";
        textBox.CaretIndex = textBox.Text.Length;
    }
}

public static void ValidatePositiveNumberInput(object sender, TextCompositionEventArgs e)
{
    e.Handled = !Regex.IsMatch(e.Text, @"^[0-9]*\.?[0-9]*$");
}

public static void ValidatePasteInput(object sender, DataObjectPastingEventArgs e)
{
    if (e.DataObject.GetDataPresent(typeof(string)))
    {
        string text = (string)e.DataObject.GetData(typeof(string));
        if (!Regex.IsMatch(text, @"^[0-9]*\.?[0-9]*$"))
        {
            e.CancelCommand();
        }
    }
    else
    {
        e.CancelCommand();
    }
}
```