## 🧠 **Introduction – Why Should You Care?**  
In XAML (used in WPF applications), sometimes you want something to **show only under certain conditions**. For example:
- ❓ If a number is **"9000"**, you want the text to disappear.
- 🧮 If a group ID is **24**, you want to use one value, otherwise use another.

Sounds cool, right? But how do you do that?  
👇 Let’s break it down into simple, **step-by-step instructions** using friendly icons and real-world comparisons.

---

## 🌟 PART 1: Hide TextBlock When the Value Is "9000"

### 🧩 Step 1: Create a Converter

Think of a **converter** like a **translator**. It looks at your data and decides what to show.

👨‍🔧 This one says:  
“If the value is `"9000"`, hide the TextBlock. Otherwise, show it.”

```csharp
public class LengthMaxToVisibilityConverter : IValueConverter
{
    public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
    {
        return (value?.ToString() == "9000") ? Visibility.Collapsed : Visibility.Visible;
    }

    public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
    {
        return Binding.DoNothing;
    }
}
```

🧪 This code means:
- `"9000"` ➡️ 🔒 Hide (`Collapsed`)
- Anything else ➡️ 👁️ Show (`Visible`)

---

### 🧩 Step 2: Use the Converter in Code

This is where we **create the TextBlock** and tell it when to be visible:

```csharp
private FrameworkElementFactory CreateLengthMaxTextBlock()
{
    var textBlockFactory = new FrameworkElementFactory(typeof(TextBlock));

    // ✏️ Set the text
    textBlockFactory.SetBinding(TextBlock.TextProperty, new Binding("LengthMaxText"));

    // 📐 Style it nicely
    textBlockFactory.SetValue(TextBlock.TextAlignmentProperty, TextAlignment.Center);
    textBlockFactory.SetValue(TextBlock.VerticalAlignmentProperty, VerticalAlignment.Center);
    textBlockFactory.SetValue(TextBlock.HorizontalAlignmentProperty, HorizontalAlignment.Center);

    // 👁️ Use our converter for visibility
    var visibilityBinding = new Binding("LengthMaxText")
    {
        Converter = new LengthMaxToVisibilityConverter()
    };
    textBlockFactory.SetBinding(TextBlock.VisibilityProperty, visibilityBinding);

    return textBlockFactory;
}
```

---

### 🧩 Step 3: Register the Converter in XAML (Optional)

If you prefer using it in XAML instead of code:

```xml
<Window.Resources>
    <local:LengthMaxToVisibilityConverter x:Key="LengthMaxToVisibilityConverter"/>
</Window.Resources>
```

Then in XAML:

```xml
<TextBlock Text="{Binding LengthMaxText}"
           Visibility="{Binding LengthMaxText, Converter={StaticResource LengthMaxToVisibilityConverter}}"/>
```

---

## 🚀 PART 2: Choose Different Values Based on a Condition

Let’s say you have **two numbers**: `LengthMin` and `LengthMax`.  
Depending on a group ID (`GroupID`), you want to show either one of them:

🟢 `GroupID == 24` ➡️ Use `LengthMin`  
🔵 `GroupID != 24` ➡️ Use `LengthMax`

---

### 🧩 Step 1: Create a MultiValue Converter

```csharp
public class GroupIdLengthSelectorConverter : IMultiValueConverter
{
    public object Convert(object[] values, Type targetType, object parameter, CultureInfo culture)
    {
        if (values.Length < 3) return Binding.DoNothing;

        int groupId = values[0] is int g ? g : 0;
        double lengthMin = values[1] as double? ?? 0;
        double lengthMax = values[2] as double? ?? 0;

        double selected = groupId == 24 ? lengthMin : lengthMax;

        if (parameter is string divisorString && double.TryParse(divisorString, out double divisor) && divisor != 0)
        {
            return (selected / divisor).ToString("F2"); // 👈 2 decimal places
        }

        return selected.ToString("F2");
    }

    public object[] ConvertBack(object value, Type[] targetTypes, object parameter, CultureInfo culture) =>
        throw new NotImplementedException();
}
```

🎯 What it does:
- Looks at the GroupID
- Chooses LengthMin if 24, otherwise LengthMax
- Divides by a number like `2000`
- Shows with 2 decimals (e.g., 2.34m)

---

### 🧩 Step 2: Register It in XAML

```xml
<local:GroupIdLengthSelectorConverter x:Key="GroupIdLengthSelectorConverter" />
```

---

### 🧩 Step 3: Use It in MultiBinding

```xml
<TextBlock Canvas.Left="300" Canvas.Top="120"
           Style="{StaticResource LengthTextBlockStyle}">
    <TextBlock.Text>
        <MultiBinding Converter="{StaticResource GroupIdLengthSelectorConverter}" ConverterParameter="2000" StringFormat="{}{0}m">
            <Binding Path="GroupID" />
            <Binding Path="LengthMin" />
            <Binding Path="LengthMax" />
        </MultiBinding>
    </TextBlock.Text>
</TextBlock>
```

🧠 This makes your app **smart**:
- It *dynamically chooses* the value
- It *formats it* with units (`m`)
- It *adjusts* the number visually

---

## 🏁 Final Words

With this tutorial, you’ve learned:
✅ How to **hide a TextBlock** when its value is a specific string  
✅ How to **dynamically choose** a value based on a condition  
✅ How to use **converters** like tiny brains in your app  
✅ How to make your app **cleaner, smarter, and more interactive**

---

📌 **Bonus Tip for Secondary School Students**:  
You can imagine converters like **“if statements” for your XAML UI**!  
They help your program make **decisions visually**, just like how traffic lights control cars 🚦.

---

# 🧠✨ **“Hide It Smartly! Conditional Text Display in WPF Using MultiBinding”**

🎯 **Goal:** Learn how to show or hide a `TextBlock.Text` based on values like `LengthMin`, `LengthMax`, and a special condition like `GroupID`.

---

## 🛠️ Step 1: Updated `GroupIdLengthSelectorConverter`

We'll enhance the converter to return an **empty string** when `GroupID == AppDbConfig.MaxBeamId`.

### 🔍 BEFORE
```csharp
double selected = groupId == AppDbConfig.MaxBeamId ? lengthMin : lengthMax;
```

### ✅ AFTER (hide `LengthMin`)
```csharp
if (groupId == AppDbConfig.MaxBeamId)
{
    // Hide the TextBlock if LengthMin is selected
    return string.Empty;
}
```

### ✅ Full Updated Code
```csharp
public class GroupIdLengthSelectorConverter : IMultiValueConverter
{
    public object Convert(object[] values, Type targetType, object parameter, CultureInfo culture)
    {
        if (values.Length < 3) return Binding.DoNothing;

        string groupId = values[0]?.ToString();
        double lengthMin = values[1] as double? ?? 0;
        double lengthMax = values[2] as double? ?? 0;

        if (groupId == AppDbConfig.MaxBeamId)
        {
            // Hide if LengthMin is selected
            return string.Empty;
        }

        double selected = lengthMax;

        if (parameter is string divisorString && double.TryParse(divisorString, out double divisor) && divisor != 0)
        {
            return (selected / divisor).ToString("F2");
        }

        return selected.ToString("F2");
    }

    public object[] ConvertBack(object value, Type[] targetTypes, object parameter, CultureInfo culture) =>
        throw new NotImplementedException();
}
```

---

## 🧩 Step 2: Use in XAML

Just reuse your current MultiBinding like this:

```xml
<TextBlock Canvas.Left="600" Canvas.Top="120" Style="{StaticResource LengthTextBlockStyle}">
    <TextBlock.Text>
        <MultiBinding Converter="{StaticResource GroupIdLengthSelectorConverter}" ConverterParameter="1000" StringFormat="{}{0}m">
            <Binding Path="Id" />
            <Binding Path="LengthMin" />
            <Binding Path="LengthMax" />
        </MultiBinding>
    </TextBlock.Text>
</TextBlock>
```

🧠 Now when the `GroupID` is the `MaxBeamId`, the TextBlock text will be **empty**, hiding the value.

---

## 🧠 Bonus Knowledge: Want to hide the whole `TextBlock`?

If you want to **collapse the whole `TextBlock`**, not just empty the text, add another converter and bind to `Visibility` too.

I can show that as well if you're interested.

Would you like to hide the whole `TextBlock` (not just the text)?