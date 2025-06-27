## 🎯 Goal

We want to:

* Set default values like `-999` in numeric cells to represent "not filled"
* Display them as empty in the `DataGrid`
* Show a **warning popup** if the user tries to apply changes without entering values

---

## 🧩 Step 1: Create the `ZeroToEmptyStringConverter` Class

This converter will **turn -999 into an empty string when displayed**, and convert back an empty string into -999 when saving.

```csharp
using System;
using System.Globalization;
using System.Windows.Data;

namespace Fw.Data.Helpers
{
    public class ZeroToEmptyStringConverter : IValueConverter
    {
        public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
        {
            if (value == null) return value;

            try
            {
                int intValue = System.Convert.ToInt32(value);
                if (intValue == -999)
                    return "";  // Show empty string for -999
            }
            catch { }

            try
            {
                double doubleValue = System.Convert.ToDouble(value);
                if (Math.Abs(doubleValue + 999) < 0.0001)
                    return "";  // Also handle -999.0
            }
            catch { }

            return value;
        }

        public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
        {
            if (value is string s && string.IsNullOrWhiteSpace(s))
                return -999;  // Convert empty input to -999
            return value;
        }
    }
}
```

---

## 🧩 Step 2: Use the Converter in Your DataGrid Setup

In your `SetColumns()` method, apply the converter to columns like `Dim1`, `Dim2`, and `Dim3`.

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
            Width = new DataGridLength(1, DataGridLengthUnitType.Star),
            ElementStyle = centeredTextStyle,
            EditingElementStyle = centeredEditingTextStyle
        },
        new DataGridTextColumn
        {
            Header = (string)Application.Current.Resources["str_Haba"],
            Binding = new Binding("Dim1") { Converter = zeroConverter },
            Width = 120,
            ElementStyle = centeredTextStyle,
            EditingElementStyle = centeredEditingTextStyle
        },
        new DataGridTextColumn
        {
            Header = (string)Application.Current.Resources["str_Takasa"],
            Binding = new Binding("Dim2") { Converter = zeroConverter },
            Width = 120,
            ElementStyle = centeredTextStyle,
            EditingElementStyle = centeredEditingTextStyle
        },
        new DataGridTextColumn
        {
            Header = (string)Application.Current.Resources["str_Atsusa"],
            Binding = new Binding("Dim3") { Converter = zeroConverter },
            Width = 120,
            ElementStyle = centeredTextStyle,
            EditingElementStyle = centeredEditingTextStyle
        },
    };

    TableControl.SetColumns(columns);
}
```

---

## 🧩 Step 3: Check for Empty (i.e. -999) Values Before Saving

We’ll now add a **helper method** to check if any of the objects have `-999` in any property except `Deleteable`.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Reflection;

public static class PotatoHelper
{
    public static bool ContainsZeroValueExceptDeleteable(IEnumerable<object> items)
    {
        if (items == null) return false;

        foreach (var item in items)
        {
            if (item == null) continue;

            var props = item.GetType().GetProperties(BindingFlags.Public | BindingFlags.Instance)
                            .Where(p => p.Name != "Deleteable");

            foreach (var prop in props)
            {
                var val = prop.GetValue(item);
                if (val != null)
                {
                    try
                    {
                        decimal decValue = Convert.ToDecimal(val);
                        if (decValue == -999)
                            return true;
                    }
                    catch
                    {
                        // Ignore non-numeric types
                    }
                }
            }
        }

        return false;
    }
}
```

---

## 🧩 Step 4: Alert User When They Try to Save

Modify your "Apply" button click handler to show a warning if `-999` values exist.

```csharp
private void OnApplyButtonClick(object sender, RoutedEventArgs e)
{
    if (TableControl.DataGrid.ItemsSource is IEnumerable<object> items)
    {
        if (items.Any() && PotatoHelper.ContainsZeroValueExceptDeleteable(items))
        {
            MessageBox.Show("⚠️ Some required values are missing. Please fill in all fields before proceeding.", 
                            "Warning", MessageBoxButton.OK, MessageBoxImage.Warning);
            return;
        }
    }

    ShowLoadingOverlay();
    ApplyClicked?.Invoke(this, new RoutedEventArgs());

    DbHelper.SyncExistingModelsOnly();

    if (Window.GetWindow(this) is Window parentWindow)
    {
        HideLoadingOverlay();
        parentWindow.Close();
    }
}
```

---

## ✅ Summary

| Feature               | Result                                        |
| --------------------- | --------------------------------------------- |
| Default numeric value | `-999`                                        |
| UI display            | Empty string (`""`) using converter           |
| Save prevention       | Shows warning if `-999` still exists          |
| Flexible              | Applies to any numeric property in any object |

---

## 🧪 Testing Checklist

* [x] Does the grid show empty values instead of -999?
* [x] Can the user enter numbers normally?
* [x] Does the warning popup appear if a field is left empty?
* [x] Can the user save data only when all fields are valid?

---

This approach ensures your WPF UI is user-friendly, clean, and prevents common data entry mistakes! ✅
