## 🎓 Tutorial: Building a WPF ComboBox with Multiple Bindable Font Properties (FontWeight & FontStyle)

This tutorial shows how to build a `ComboBox` in WPF that allows the user to choose both **FontWeight** (like *Bold*, *Normal*) and **FontStyle** (like *Italic*, *Oblique*), bind these to a model, and persist them to a database.

---

### ✅ Step 1: Create a ViewModel (Model with View binding support) 🧠

📄 `EnvInsatsuyousetteiModel.cs` — this model uses `INotifyPropertyChanged` from `BaseViewModel` for two-way data binding.

```csharp
public string FontWeight
{
    get => _fontweight;
    set
    {
        if (_fontweight != value)
        {
            _fontweight = value;
            OnPropertyChanged(nameof(FontWeight));

            try
            {
                var converter = new FontWeightConverter();
                SelectedFontWeight = (FontWeight)converter.ConvertFromString(value);
            }
            catch
            {
                SelectedFontWeight = FontWeights.Normal;
            }
        }
    }
}
```

👆 This keeps both the `string` version (used in the DB) and the `FontWeight` object (used in UI) in sync.

🎯 **Why two properties?**

* `FontWeight`: stored in DB as a string (e.g., `"Bold"`)
* `SelectedFontWeight`: bound to UI (`ComboBox`), using the actual `FontWeight` object (e.g., `FontWeights.Bold`)

The same applies to `FontFamily` and `FontStyle`.

---

### ✅ Step 2: Create the ComboBox UI 🧱

```xml
<ComboBox x:Name="comboFontWeight"
          Width="150"
          Height="30"
          SelectionChanged="comboFontWeight_SelectItemChange"
          SelectedValuePath="Tag"
          SelectedValue="{Binding SelectedFontWeight, Mode=TwoWay}" />
```

📌 **Explanation:**

| Property                                       | Purpose                                                                     |
| ---------------------------------------------- | --------------------------------------------------------------------------- |
| `SelectedValuePath="Tag"`                      | Tells WPF: when item is selected, use its `Tag` value as the selected value |
| `SelectedValue="{Binding SelectedFontWeight}"` | Binds the selected `Tag` to the ViewModel's `SelectedFontWeight`            |

🔎 Why use `Tag`?

* `ComboBoxItem` has multiple properties like `FontWeight`, `FontStyle`, `Content`, etc.
* `Tag` is a general-purpose property used to store custom data.
* Here, we set `Tag = FontWeights.Bold` (or whatever value), so binding works directly.

---

### ✅ Step 3: Add ComboBox Items Programmatically ⚙️

```csharp
private void CreateFontStyleComboBox(ComboBox comboBox)
{
    ComboBoxItem item;

    item = new ComboBoxItem
    {
        Content = (string)Application.Current.Resources["str_FontNormal"],
        FontStyle = FontStyles.Normal,
        FontWeight = FontWeights.Normal,
        Tag = FontWeights.Normal
    };
    comboBox.Items.Add(item);

    item = new ComboBoxItem
    {
        Content = (string)Application.Current.Resources["str_FontBold"],
        FontStyle = FontStyles.Normal,
        FontWeight = FontWeights.Bold,
        Tag = FontWeights.Bold
    };
    comboBox.Items.Add(item);

    item = new ComboBoxItem
    {
        Content = (string)Application.Current.Resources["str_FontOblique"],
        FontStyle = FontStyles.Oblique,
        FontWeight = FontWeights.Normal,
        Tag = FontWeights.Normal
    };
    comboBox.Items.Add(item);

    item = new ComboBoxItem
    {
        Content = (string)Application.Current.Resources["str_FontObliqueBold"],
        FontStyle = FontStyles.Oblique,
        FontWeight = FontWeights.Bold,
        Tag = FontWeights.Bold
    };
    comboBox.Items.Add(item);
}
```

💡 You can **style each ComboBoxItem** visually with its own `FontStyle` and `FontWeight`.

---

### ✅ Step 4: Handle Selection Changed 🖱️

```csharp
private void comboFontWeight_SelectItemChange(object sender, SelectionChangedEventArgs e)
{
    if (!isinit && comboFontWeight.SelectedItem is ComboBoxItem selectedItem)
    {
        FontWeight fontWeight = selectedItem.FontWeight;
        FontStyle fontStyle = selectedItem.FontStyle;

        var updateFields = new Dictionary<string, object>
        {
            { "FontWeight", fontWeight.ToString() },
            { "FontStyle", fontStyle.ToString() }
        };

        _ = UpdateTempDB(updateFields); // Persist to database
        Draw2DSquare();
        Draw3DCube();
    }
}
```

🔍 **Purpose:**

* Save the selected font style/weight to the database
* Redraw the visual elements with the new style

---

### ✅ Bonus: Binding FontFamily ComboBox 🎨

If you want a **FontFamily dropdown**, use this:

```xaml
<ComboBox x:Name="comboFontFamily"
          Width="150"
          Height="30"
          SelectedValuePath="FontFamily"
          SelectedValue="{Binding SelectedFontFamily, Mode=TwoWay}" />
```

```csharp
private void LoadLocalFonts(ComboBox comboBox)
{
    var fontList = ((ILoadFonts)this).LoadFonts();

    foreach (var item in fontList)
    {
        var fontItem = new ComboBoxItem
        {
            Content = item.FontName,
            FontFamily = item.FontFamily
        };
        comboBox.Items.Add(fontItem);
    }
}
```

---

## 🎯 Final Thoughts & Best Practices

| 🔹 What                                   | 🔍 Why                                                        |
| ----------------------------------------- | ------------------------------------------------------------- |
| Use `Tag` to store data                   | Keeps binding clean and flexible when using `ComboBoxItem`    |
| Use `SelectedValuePath` + `SelectedValue` | Simplifies two-way binding to a property                      |
| Separate `string` and WPF object types    | For converting between DB and UI (`FontWeight`, `FontFamily`) |
| Use converters in setter                  | Ensures valid fallback values, handles malformed input        |

---



---
---

1. create the model
```csharp
using Fw.StaticMenu.DynamicMenuItem.ViewModels;
using System.Collections.ObjectModel;
using System.ComponentModel.DataAnnotations.Schema;
using System.Windows;
using System.Windows.Forms.VisualStyles;
using System.Windows.Media;
using FontFamily = System.Windows.Media.FontFamily;
namespace Fw.Models
{
    public class EnvInsatsuyousetteiModel : BaseViewModel, IHasId
    {
        private long _id;
        private string _title, _spec, _section;
        private string _background, _transparency, _fonttransparency, _fontfamily = "Arial", _fontsize, _foreground;
        private string _borderbrush, _borderthickness, _bordertransparency,_bordertype , _fontstyle, _fontweight;

        public long Id { get => _id; set => SetProperty(ref _id, value); }
        public string Title { get => _title; set => SetProperty(ref _title, value); }
        public string Spec { get => _spec; set => SetProperty(ref _spec, value); }

        public int Deleteable { get; set; }
        public int IsEdited { get; set; }

        public DateTime LastModified { get; set; } = DateTime.Now.AddYears(-1);

        public string Section { get => _section; set => SetProperty(ref _section, value); }

        public string Background
        {
            get => GetTextProperty(ref _background, nameof(Background));
            set => SetTextProperty(ref _background, value, nameof(Background));
        }
        public string Transparency
        {
            get => GetTextProperty(ref _transparency, nameof(Transparency));
            set => SetTextProperty(ref _transparency, value, nameof(Transparency));
        }
        public string FontTransparency
        {
            get => GetTextProperty(ref _fonttransparency, nameof(FontTransparency));
            set => SetTextProperty(ref _fonttransparency, value, nameof(FontTransparency));
        }

        private FontFamily _selectedFontFamily = new FontFamily("Arial");
        public string FontFamily
        {
            get => _fontfamily;
            set
            {
                if (_fontfamily != value)
                {
                    _fontfamily = value;
                    OnPropertyChanged(nameof(FontFamily));

                    // Convert string to FontFamily object
                    try
                    {
                        var converter = new FontFamilyConverter();
                        SelectedFontFamily = (FontFamily)converter.ConvertFromString(value);
                    }
                    catch
                    {
                        SelectedFontFamily = new FontFamily("Arial"); // fallback
                    }
                }
            }
        }
        public string FontSize
        {
            get => GetTextProperty(ref _fontsize, nameof(FontSize));
            set => SetTextProperty(ref _fontsize, value, nameof(FontSize));
        }
        public string FontWeight
        {
            get => _fontweight;
            set
            {
                if (_fontweight != value)
                {
                    _fontweight = value;
                    OnPropertyChanged(nameof(FontWeight));

                    try
                    {
                        var converter = new FontWeightConverter();
                        SelectedFontWeight = (FontWeight)converter.ConvertFromString(value);
                    }
                    catch
                    {
                        SelectedFontWeight = FontWeights.Normal;
                    }
                }
            }
        }


        public string FontStyle
        {
            get => GetTextProperty(ref _fontstyle, nameof(FontStyle));
            set => SetTextProperty(ref _fontstyle, value, nameof(FontStyle));
        }
        public string Foreground
        {
            get => GetTextProperty(ref _foreground, nameof(Foreground));
            set => SetTextProperty(ref _foreground, value, nameof(Foreground));
        }
        public string BorderBrush
        {
            get => GetTextProperty(ref _borderbrush, nameof(BorderBrush));
            set => SetTextProperty(ref _borderbrush, value, nameof(BorderBrush));
        }
        public string BorderThickness
        {
            get => GetTextProperty(ref _borderthickness, nameof(BorderThickness));
            set => SetTextProperty(ref _borderthickness, value, nameof(BorderThickness));
        }
        public string BorderTransparency
        {
            get => GetTextProperty(ref _bordertransparency, nameof(BorderTransparency));
            set => SetTextProperty(ref _bordertransparency, value, nameof(BorderTransparency));
        }
        [NotMapped]

        public string BorderType
        {
            get => _bordertype;
            set
            {
                if (_bordertype != value)
                {
                    _bordertype = value;
                    OnPropertyChanged(nameof(BorderType));
                }
            }
        }
        [NotMapped]
        public ObservableCollection<LineStyleItem> LineStyles { get; }

        [NotMapped]
        public FontWeight _selectedFontWeight;
        [NotMapped]
        public FontWeight SelectedFontWeight
        {
            get => _selectedFontWeight;
            set
            {
                if (_selectedFontWeight != value)
                {
                    _selectedFontWeight = value;
                    OnPropertyChanged(nameof(SelectedFontWeight));

                    // Sync FontWeight -> string
                    FontWeight = value.ToString();
                }
            }
        }

        [NotMapped]
        public FontFamily SelectedFontFamily
        {
            get => _selectedFontFamily;
            set
            {
                if (_selectedFontFamily != value)
                {
                    _selectedFontFamily = value;
                    OnPropertyChanged(nameof(SelectedFontFamily));
                }
            }
        }



    }
}

```

2. Create the combobox object
```xaml
<ComboBox x:Name="comboFontWeight" 
          Width="150" 
          Height="30" 
          SelectionChanged="comboFontWeight_SelectItemChange"
          SelectedValuePath="Tag"
          SelectedValue="{Binding SelectedFontWeight, Mode=TwoWay}">
</ComboBox>
```

3. create the itemsource
```csharp
private void CreateFontStyleComboBox(ComboBox FontStylecombobox)
{
    ComboBoxItem fontStyleItem;

    fontStyleItem = new ComboBoxItem
    {
        Content = (string)System.Windows.Application.Current.Resources["str_FontNormal"],
        FontStyle = FontStyles.Normal,
        FontWeight = FontWeights.Normal,
        Tag = FontWeights.Normal
    };
    FontStylecombobox.Items.Add(fontStyleItem);

    fontStyleItem = new ComboBoxItem
    {
        Content = (string)System.Windows.Application.Current.Resources["str_FontBold"],
        FontStyle = FontStyles.Normal,
        FontWeight = FontWeights.Bold,
        Tag = FontWeights.Bold
    };
    FontStylecombobox.Items.Add(fontStyleItem);


    fontStyleItem = new ComboBoxItem
    {
        Content = (string)System.Windows.Application.Current.Resources["str_FontOblique"],
        FontStyle = FontStyles.Oblique,
        FontWeight = FontWeights.Normal,
        Tag = FontWeights.Normal
    };
    FontStylecombobox.Items.Add(fontStyleItem);


    fontStyleItem = new ComboBoxItem
    {
        Content = (string)System.Windows.Application.Current.Resources["str_FontObliqueBold"],
        FontStyle = FontStyles.Oblique,
        FontWeight = FontWeights.Bold,
        Tag = FontWeights.Bold
    };
    FontStylecombobox.Items.Add(fontStyleItem);
}
```

4. create the selectItemchange handler
```csharp
private void comboFontWeight_SelectItemChange(object sender, SelectionChangedEventArgs e)
{
    if (!isinit)
    {
        if (comboFontWeight.SelectedItem is ComboBoxItem selectedItem)
        {
            FontWeight fontWeight = selectedItem.FontWeight;
            FontStyle fontStyle = selectedItem.FontStyle;

            var updateFields = new Dictionary<string, object>
            {
                { "FontStyle", fontStyle.ToString() },
                { "FontWeight", fontWeight.ToString() }
            };
            _ = UpdateTempDB(updateFields);
            Draw2DSquare();
            Draw3DCube();
        }
    }
}
```