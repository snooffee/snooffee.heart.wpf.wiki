## 🎯 Objective

Define a base style for all `<Button>` elements and apply **custom templates, dimensions, and layout** automatically depending on the content (e.g., "Apply", "Delete", "Cancel").

This allows for:

* Centralized styling logic
* Clean XAML code in views
* Easy future customization (e.g., theme change)

---

## 📁 Style Definition Overview

```xml
<Style TargetType="Button">
```

This style applies to **all `Button` controls** unless explicitly overridden. It defines default properties and conditional visual changes via `Style.Triggers`.

---

## 🎨 Base Style Settings

```xml
<Setter Property="Foreground" Value="{DynamicResource cor_brush_ThemeForeground}"/>
<Setter Property="Background" Value="{DynamicResource cor_brush_ThemeBackground}"/>
<Setter Property="BorderBrush" Value="{DynamicResource cor_brush_ThemeBorder}"/>
<Setter Property="FontSize" Value="{DynamicResource FontSize_Button}"/>
<Setter Property="Width" Value="50"/>
```

### 🔍 Explanation:

| Property      | Purpose                                                           |
| ------------- | ----------------------------------------------------------------- |
| `Foreground`  | Sets the text color using theme resource.                         |
| `Background`  | Sets the background color based on the app’s current theme.       |
| `BorderBrush` | Defines the border color to visually separate the button.         |
| `FontSize`    | Retrieves button font size from centralized theme settings.       |
| `Width`       | Provides a fallback/default width if not overridden by a trigger. |

---

## ⚙️ Conditional Styling via `DataTrigger`

### 💡 Why `DataTrigger`?

Using `DataTrigger`, we can dynamically change the button's visual appearance **based on its `Content` value** (e.g., when the content is "Apply", apply primary style).

---

### 1. 🔴 Delete Button

```xml
<DataTrigger Binding="{Binding Content, RelativeSource={RelativeSource Self}}" Value="{StaticResource str_sakujyo}">
    <Setter Property="Template" Value="{DynamicResource style_template_ButtonDanger}"/>
</DataTrigger>
```

* Applies a red-themed **danger template**
* No size or margin changes; uses base styling
* Ideal for destructive actions like deletion

---

### 2. 🟢 Apply Button

```xml
<DataTrigger Binding="{Binding Content, RelativeSource={RelativeSource Self}}" Value="{StaticResource str_tekiyou}">
    <Setter Property="Width" Value="100"/>
    <Setter Property="Height" Value="40"/>
    <Setter Property="Margin" Value="10"/>
    <Setter Property="Template" Value="{DynamicResource style_template_ButtonPrimary}"/>
</DataTrigger>
```

* Enlarges the button for visibility (important action)
* Uses the primary template with branded colors
* Adds outer margin to create spacing in layout

---

### 3. 🆕 New Entry Button

```xml
<DataTrigger Binding="{Binding Content, RelativeSource={RelativeSource Self}}" Value="{StaticResource str_sinkitsuika}">
    <Setter Property="Template" Value="{DynamicResource style_template_ButtonNormal}"/>
    <Setter Property="Width" Value="100"/>
    <Setter Property="Height" Value="40"/>
    <Setter Property="Margin" Value="0,10,20,0"/>
    <Setter Property="Padding" Value="10,5"/>
</DataTrigger>
```

* Uses a neutral template (non-dangerous, non-primary)
* Adjusts margin to align visually with other elements
* Adds internal padding for better text appearance

---

### 4. ❎ Cancel Button

```xml
<DataTrigger Binding="{Binding Content, RelativeSource={RelativeSource Self}}" Value="{StaticResource str_kyanseru}">
    <Setter Property="Template" Value="{DynamicResource style_template_ButtonNormal}"/>
    <Setter Property="Width" Value="100"/>
    <Setter Property="Height" Value="40"/>
    <Setter Property="Margin" Value="10"/>
</DataTrigger>
```

* Neutral styling with standard dimensions
* Clearly distinguishes the cancel action without drawing too much attention

---

## 🔁 How It Works at Runtime

At runtime, WPF checks each `Button`'s `Content`. If it matches any of the defined `StaticResource` values (e.g., `str_tekiyou`), the corresponding `DataTrigger` applies and overrides relevant properties and the `ControlTemplate`.

This enables:

* Clean XAML: no need to write `Style` per button
* Maintainable design: templates and colors are centralized
* Consistent user experience

---

## ✅ Best Practices

* Define `str_tekiyou`, `str_sakujyo`, etc. in a `Resource.resx` or as `StaticResource` in a `.xaml` dictionary.
* Ensure `style_template_ButtonPrimary`, `style_template_ButtonDanger`, and others are correctly defined with proper `ControlTemplate`s.
* Use `DynamicResource` instead of `StaticResource` if themes may change during runtime.

---

## 📦 Summary

| Content           | Template                 | Custom Dimensions               | Purpose          |
| ----------------- | ------------------------ | ------------------------------- | ---------------- |
| `str_tekiyou`     | `ButtonPrimary` Template | Width: 100, H: 40, Margin: 10   | Important/Apply  |
| `str_sakujyo`     | `ButtonDanger` Template  | Default size                    | Delete/Dangerous |
| `str_sinkitsuika` | `ButtonNormal` Template  | Width: 100, Margin: `0,10,20,0` | Add New Entry    |
| `str_kyanseru`    | `ButtonNormal` Template  | Width: 100, Margin: 10          | Cancel/Neutral   |

---

