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

# View code behind
```csharp
using Fw.Data;
using Fw.Data.InterFaces;
using Fw.Helpers;
using Fw.Models;
using Fw.StaticMenu.DynamicMenuItem.Forms;
using Fw.StaticMenu.DynamicMenuItem.ViewModels;
using HelixToolkit.Wpf;
using Newtonsoft.Json;
using System.Collections.ObjectModel;
using System.ComponentModel;
using System.IO;
using System.Linq.Expressions;
using System.Runtime.CompilerServices;
using System.Text;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Forms.VisualStyles;
using System.Windows.Input;
using System.Windows.Media;
using System.Windows.Media.Media3D;
using Application = System.Windows.Application;
using Binding = System.Windows.Data.Binding;
using Brush = System.Windows.Media.Brush;
using Brushes = System.Windows.Media.Brushes;
using Button = System.Windows.Controls.Button;
using Color = System.Windows.Media.Color;
using ColorConverter = System.Windows.Media.ColorConverter;
using ComboBox = System.Windows.Controls.ComboBox;
using Cursors = System.Windows.Input.Cursors;
using FontFamily = System.Windows.Media.FontFamily;
using FontStyle = System.Windows.FontStyle;
using MessageBox = System.Windows.MessageBox;
using Point = System.Windows.Point;
using Rectangle = System.Windows.Shapes.Rectangle;
using Size = System.Windows.Size;
using TextBox = System.Windows.Controls.TextBox;


namespace Fw.StaticMenu.DynamicMenuItem.Views
{
    /// <summary>
    /// EnvHoujiyouView.xaml の相互作用ロジック
    /// </summary>
    public partial class EnvInsatsuyousetteiView : System.Windows.Controls.UserControl,ILoadFonts
    {
        private EnvViewModel<EnvInsatsuyousetteiModel>  viewModel;
        private string textboxcolorjson = AppDbConfig.TextBoxColorJsonPathFile;

        private List<LineTypeModel> LineTypeList;

        private DrawingEnvPreview2d drawingViewBase2d;
        private DrawingEnvPreview3d drawingViewBase3d;
        private EnvHoujiyouViewPreviewWindow Preview2DWindow;
        private EnvHoujiyouViewPreviewWindow Preview3DWindow;


        private string clickedColorPicerControlName;
        private readonly EnvViewModel<EnvKutaiModel> viewModelKutai;
        private System.Windows.Forms.Panel scrollablePanel;

        private Button selectedButton = null;
        private Brush defaultButtonBackground = (Brush)new BrushConverter().ConvertFromString("#2F2F31");
        private Brush selectedButtonBackground = Brushes.SteelBlue;

        public ObservableCollection<LineStyleItem> LineStyles { get; set; }

        private bool isinit = true;

        private EnvInsatsuyousetteiModel model = new EnvInsatsuyousetteiModel
        {
            Section = "",
            Background = "#aarrggbb",
            Transparency = "100",
            FontTransparency = "100",
            FontFamily = "Arial",
            FontSize = "11",
            FontStyle = "太字",
            Foreground = "#aarrggbb",
            BorderBrush = "#aarrggbb",
            BorderThickness = "2",
            BorderTransparency = "100",
            BorderType = "実線",
        };

        private Canvas PrevCanvas;

        public event PropertyChangedEventHandler PropertyChanged;
        protected void OnPropertyChanged([CallerMemberName] string name = "") =>
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(name));
        /// <summary>
        /// constructor
        /// </summary>
        /// <param name="title"></param>
        public EnvInsatsuyousetteiView(
            string title,
            Dictionary<string, Func<System.Windows.Controls.UserControl>> allViews,
            Dictionary<string, string> viewLabels,
            Dictionary<string, string> viewSections)
        {
            try
            {
                Mouse.OverrideCursor = Cursors.Wait;

                InitializeLineStyles();

                InitializeComponent();

                viewModel = new EnvViewModel<EnvInsatsuyousetteiModel>(title);

                TitleLabel.Content = title;


                LineStyles = new ObservableCollection<LineStyleItem>(LineStyleItem.GetDefaultLineStyles());
                BorderTypeComboBox.ItemsSource = LineStyles;
                BorderTypeComboBox.SelectedItem = LineStyles.FirstOrDefault();

                LoadLocalFonts(comboFontFamily);
                CreateFontStyleComboBox(comboFontWeight);

                CreateSectionedButtons(allViews, viewLabels, viewSections);

                SubscribeToEvents();
                
            }
            catch (Exception ex)
            {
                MessageBox.Show($"初期化中にエラーが発生しました: {ex.Message}", "エラー", MessageBoxButton.OK, MessageBoxImage.Error);
            }
            finally
            {
                Mouse.OverrideCursor = null;
            }
        }
        private void InitializeLineStyles()
        {
            LineStyles = new ObservableCollection<LineStyleItem>(LineStyleItem.GetDefaultLineStyles());
        }

        private void CreateSectionedButtons(
        Dictionary<string, Func<System.Windows.Controls.UserControl>> allViews,
        Dictionary<string, string> viewLabels,
        Dictionary<string, string> viewSections)
        {
            var groupedViews = GroupViewsBySection(allViews, viewSections);

            foreach (var group in groupedViews)
            {
                ButtonPanel.Children.Add(CreateSectionHeader(group.Key));

                var sectionPanel = CreateSectionPanel();

                foreach (var view in group)
                {
                    string label = viewLabels.GetValueOrDefault(view.Key, view.Key);
                    var button = CreateButton(label, group.Key);

                    RegisterButtonClickEvent(button, label, group.Key);

                    sectionPanel.Children.Add(button);
                }

                ButtonPanel.Children.Add(sectionPanel);
            }
        }
        private IEnumerable<IGrouping<string, KeyValuePair<string, Func<System.Windows.Controls.UserControl>>>> GroupViewsBySection(
        Dictionary<string, Func<System.Windows.Controls.UserControl>> allViews,
        Dictionary<string, string> viewSections)
        {
            var sectionOrder = new Dictionary<string, int>(StringComparer.OrdinalIgnoreCase)
            {
                ["躯体を1色で表示"] = 0,
                ["躯体種類ごとに色分け表示"] = 1,
                ["躯体の呼称で色分け表示"] = 2,
                ["部材"] = 3,
                ["スラブ工法"] = 4,
                ["その他"] = 99
            };

            return allViews
                .Where(kvp => kvp.Key.StartsWith("Env") &&
                              kvp.Key != "EnvInsatsuyousettei" &&
                              viewSections.ContainsKey(kvp.Key))
                .GroupBy(kvp => viewSections.GetValueOrDefault(kvp.Key, "その他"))
                .OrderBy(g => sectionOrder.GetValueOrDefault(g.Key, 100));
        }
        private WrapPanel CreateSectionPanel()
        {
            return new WrapPanel
            {
                Margin = new Thickness(0, 0, 0, 4)
            };
        }
        private Button CreateButton(string label, string section)
        {
            return new Button
            {
                Content = label,
                Tag = section,
                FontSize = 11,
                Width = 100,
                Margin = new Thickness(2),
                Padding = new Thickness(6),
                DataContext = model
            };
        }
        private void RegisterButtonClickEvent(Button button, string label, string section)
        {
            button.Click += async (s, e) =>
            {
                isinit = true;

                var clickedButton = (Button)s;

                PropertySettingSection.Visibility = Visibility.Visible;

                if (selectedButton != null && selectedButton != clickedButton)
                {
                    selectedButton.Background = defaultButtonBackground;
                }

                selectedButton = clickedButton;
                selectedButton.Background = selectedButtonBackground;

                PropertySettingTitle.Content = $"{label} の線種・色の選択";

                var data = await viewModel.LoadDataFromDatabaseAsync<EnvInsatsuyousetteiModel>(
                    (Expression<Func<EnvInsatsuyousetteiModel, bool>>)(
                        x => x.Title == label && x.Section == section),
                    TitleLabel.Content.ToString(),
                    "Spec",
                    "temp_cad.db"
                );

                if (data?.Any() == true)
                {
                    var firstItem = data.First();
                    model = firstItem;
                    this.DataContext = firstItem;

                    await Task.Run(() =>
                    {
                        Application.Current.Dispatcher.Invoke(() =>
                        {
                            var Fontstyle = TryGetFontStyle(model.FontStyle, FontStyles.Normal);
                            var Fontweight = TryGetFontWeight(model.FontWeight, FontWeights.Bold);
                            SetFontSelection(Fontstyle, Fontweight);

                            Draw2DSquare();
                            Draw3DCube();
                        });
                    });
                }

                isinit = false;
            };
        }


        private TextBlock CreateSectionHeader(string title) => new()
        {
            Text = title,
            FontWeight = FontWeights.Bold,
            FontSize = 13,
            Foreground = Brushes.LightGray,
            Margin = new Thickness(0, 4, 0, 2)
        };


        private void LoadLocalFonts(ComboBox combobox)
        {
            var FontList = ((ILoadFonts)this).LoadFonts();

            foreach (var item in FontList)
            {
                var fontCollection = new ComboBoxItem
                {
                    Content = item.FontName,
                    FontFamily = item.FontFamily
                };
                combobox.Items.Add(fontCollection);

            }
        }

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

        

        private void SubscribeToEvents()
        {
            //TransparencySlider.ValueChanged += TransparencySlider_ValueChanged;
            //FontTransparencySlider.ValueChanged += FontTransparencySlider_ValueChanged;
            //BorderTransparencySlider.ValueChanged += BorderTransparencySlider_ValueChanged;
            Apply_Button.Click += Apply_Button_Click;
            var colorPicker = new ColorPickerView();
            colorPicker.ColorSelected += ColorPicker_ColorSelected;  // Subscribe to event
            ColorPickerPopup.Child = colorPicker;  // Add the ColorPickerView to the Popup

            this.LayoutUpdated += OnLayoutUpdated;
            //this.Unloaded += EnvHoujiyouView_Unloaded;
        }
        private void Apply_Button_Click(object sender, RoutedEventArgs e)
        {
            DbHelper.SyncExistingModelsOnly();

            if (Window.GetWindow(this) is Window parentWindow)
            {
                parentWindow.Close();
            }

        }
        private void OnLayoutUpdated(object? sender, EventArgs e)
        {
            if (drawingViewBase2d != null && drawingViewBase2d.OCControl != null)
            {
                //drawingViewBase2d.OCControl.RedrawView();

            }
        }
        private void BorderTransparencyPercentage_TextChanged(object sender, TextChangedEventArgs e)
        {
            var updateFields = new Dictionary<string, object>
            {
                { "BorderTransparency", BorderTransparency.Text }
            };
            _ = UpdateTempDB(updateFields);

        }
        // Handle the TextBox's TextChanged event to update the Preview Line thickness
        private void txtBorderThickness_TextChanged(object sender, TextChangedEventArgs e)
        {
            if (!isinit)
            {
                var updateFields = new Dictionary<string, object>
                {
                    { "BorderThickness", txtBorderThickness.Text }
                };
                _ = UpdateTempDB(updateFields);
                Draw2DSquare();
                Draw3DCube();
            }
            
        }

        private void BorderTypeCombobox_SelectItemChange(object sender, SelectionChangedEventArgs e)
        {
            if (selectedButton != null && BorderTypeComboBox.SelectedItem is ComboBoxItem selectedBorderType)
            {
                if (selectedButton.Tag is long IDValue)
                {
                    LineTypeModel LineType = LineTypeModel.GetLineTypeModelByLineType(LineTypeList, selectedBorderType.Tag.ToString());
                }
            }
        }

        private void TransparencyPercentage_TextChanged(object sender, TextChangedEventArgs e)
        {
            var updateFields = new Dictionary<string, object>
            {
                { "Transparency", TransparencyPercentage.Text }
            };
            _ = UpdateTempDB(updateFields);
        }

        private void FontTransparencyPercentageTextChanged(object sender, TextChangedEventArgs e)
        {
            var updateFields = new Dictionary<string, object>
            {
                { "FontTransparency", FontTransparencyPercentage.Text }
            };
            _ = UpdateTempDB(updateFields);
        }

        private async Task UpdateTempDB(Dictionary<string, object> updateFields)
        {
            updateFields["IsEdited"] = 1;
            updateFields["LastModified"] = DateTime.Now;
            var whereConditions = new Dictionary<string, object>
            {
                { "Section", model.Section },
                { "Title", model.Title }
            };
            await DbHelper.UpdateDatabaseWhereAsync<EnvInsatsuyousetteiModel>(updateFields, whereConditions);
        }

        private void BorderTypeComboBox_SelectItemChange(object sender, SelectionChangedEventArgs e)
        {
            if (!isinit)
            {
                var updateFields = new Dictionary<string, object>
                {
                    { "BorderType", BorderTypeComboBox.SelectedItem }
                };
                _ = UpdateTempDB(updateFields);
                Draw2DSquare();
                Draw3DCube();
            }   
        }

        private void comboFontFamily_SelectItemChange(object sender, SelectionChangedEventArgs e)
        {
            if (!isinit)
            {
                if (comboFontFamily.SelectedItem is ComboBoxItem selectedItem)
                {
                    FontFamily fontFamily = selectedItem.FontFamily;

                    var updateFields = new Dictionary<string, object>
                    {
                        { "FontFamily", fontFamily.ToString() }
                    };
                    _ = UpdateTempDB(updateFields);
                    model.FontFamily = fontFamily.ToString();
                    Draw2DSquare();
                    Draw3DCube();
                }
            }
        }

        public void SetFontSelection(FontStyle styleFromDb, FontWeight weightFromDb)
        {
            foreach (ComboBoxItem item in comboFontWeight.Items)
            {
                if (item.FontStyle == styleFromDb && item.FontWeight == weightFromDb)
                {
                    comboFontWeight.SelectedItem = item;

                    model.FontStyle = item.FontStyle.ToString();
                    model.FontWeight = item.FontWeight.ToString();

                    break;
                }
            }
        }

        public FontStyle SelectedFontStyle { get; set; }
        public FontWeight SelectedFontWeight { get; set; }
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



                    SelectedFontStyle = selectedItem.FontStyle;
                    SelectedFontWeight = selectedItem.FontWeight;

                    model.FontStyle = selectedItem.FontStyle.ToString();
                    model.FontWeight = selectedItem.FontWeight.ToString();

                    Draw2DSquare();
                    Draw3DCube();
                }
            }
        }
        private void txtFontSize_TextChanged(object sender, TextChangedEventArgs e)
        {
            if (!isinit)
            {
                var updateFields = new Dictionary<string, object>
                {
                    { "FontSize", txtFontSize.Text }
                };
                _ = UpdateTempDB(updateFields);
                Draw2DSquare();
                Draw3DCube();
            }
            
        }


        // Open the Popup when the TextBox is clicked
        private void ColorTextBox_PreviewMouseDown(object sender, MouseButtonEventArgs e)
        {
            // Prevent default TextBox behavior to avoid focus or text editing
            e.Handled = true;
            Color targetColor = Colors.White;
            if (sender is TextBox colorTextBox)
            {
                if (colorTextBox.Name == "BorderColorTextBox" && colorTextBox.BorderBrush is SolidColorBrush brush)
                {
                    // Update LineTransparencyPercentage if LineColorTextBox was clicked
                    BorderTransparency.Text = "100";
                    BorderTransparencySlider.Value = 1;
                    // Get the color from the TextBox's background
                    targetColor = brush.Color;
                }
                else if (colorTextBox.Name == "ColorTextBox" && colorTextBox.Background is SolidColorBrush colorbrush)
                {
                    // Update TransparencyPercentage if ColorTextBox was clicked
                    TransparencyPercentage.Text = "100";
                    TransparencySlider.Value = 1;
                    // Get the color from the TextBox's background
                    targetColor = colorbrush.Color;
                }

                // Use the named instance to call the method
                colorPickerView.MarkMatchingColor(targetColor); // Access via x:Name
            }

            // Open the color picker popup and pass the clicked TextBox as a parameter
            ColorPickerPopup.IsOpen = true;
            ColorPickerPopup.Tag = sender;  // Store the clicked TextBox in the Tag

            if (sender is FrameworkElement element)
            {
                clickedColorPicerControlName = element.Name;
            }
        }

        // Handle ColorPickerView color selection 
        private void ColorPicker_ColorSelected(Color selectedColor)
        {
            // Ensure the popup's Tag contains a valid control
            if (ColorPickerPopup.Tag is TextBox colorTextBox)
            {
                // Update the TextBox properties with the selected color
                colorTextBox.Text = selectedColor.ToString();
                colorTextBox.Background = new SolidColorBrush(selectedColor);
                model.Background = colorTextBox.Background.ToString();

                // Handle updates for the TextBox
                if (colorTextBox.Name == "ColorTextBox")
                {
                    // Update TransparencyPercentage and TransparencySlider for ColorTextBox
                    TransparencyPercentage.Text = "100";
                    TransparencySlider.Value = 1;
                }
                var updateFields = new Dictionary<string, object>
                {
                    { "Background", colorTextBox.Background.ToString() }
                };
                _ = UpdateTempDB(updateFields);


                // Calculate brightness for font color
                double brightness = 0.2126 * selectedColor.R + 0.7152 * selectedColor.G + 0.0722 * selectedColor.B;

                // Set appropriate foreground color based on brightness
                colorTextBox.Foreground = brightness > 30
                    ? new SolidColorBrush(Colors.Black)
                    : new SolidColorBrush(Colors.White);

                // Close the popup
                ColorPickerPopup.IsOpen = false;
            }
            else if (ColorPickerPopup.Tag is Border colorBorder)
            {
                // Update BorderTransparencyPercentage for BorderColorTextBox
                BorderTransparency.Text = "100";
                BorderTransparencySlider.Value = 1;

                
                if (clickedColorPicerControlName == "LineColorBorder")
                {
                    txtBorderColor.Fill = new SolidColorBrush(selectedColor);
                    txtBorderColorName.Text = selectedColor.ToString();
                    var updateFields = new Dictionary<string, object>
                    {
                        { "BorderBrush", txtBorderColor.Fill.ToString() }
                    };
                    _ = UpdateTempDB(updateFields);
                }
                
                if (clickedColorPicerControlName == "FontColorBorder")
                {
                    txtFontColor.Fill = new SolidColorBrush(selectedColor);
                    txtFontColorName.Text = selectedColor.ToString();
                    var updateFields = new Dictionary<string, object>
                    {
                        { "Foreground", txtFontColor.Fill.ToString() }
                    };
                    _ = UpdateTempDB(updateFields);
                }
                

                // Close the popup
                ColorPickerPopup.IsOpen = false;
            }

            Draw2DSquare();
            Draw3DCube();
        }

        private void TransparencySlider_ValueChanged(object sender, RoutedPropertyChangedEventArgs<double> e)
        {
            // Get the current transparency value
            double transparency = TransparencySlider.Value;

            // Update the TextBlock with the current transparency percentage
            TransparencyPercentage.Text = (transparency * 100).ToString("0");

            // Get the current background color of the TextBox (assumed to be set by the color picker)
            Color currentColor = ((SolidColorBrush)ColorTextBox.Background).Color;

            // Adjust the alpha (transparency) component of the current color
            byte alpha = (byte)(transparency * 255);

            // Create a new color with the adjusted alpha value
            Color newColor = Color.FromArgb(alpha, currentColor.R, currentColor.G, currentColor.B);

            // Update the TextBox background with the new color
            ColorTextBox.Background = new SolidColorBrush(newColor);

            // Optionally, update the color name in the TextBox (based on selected color)
            ColorTextBox.Text = newColor.ToString(); // You can format it to display color name if needed
        }

        private void FontTransparencySlider_ValueChanged(object sender, RoutedPropertyChangedEventArgs<double> e)
        {
            // Get the current transparency value
            double transparency = FontTransparencySlider.Value;

            // Update the TextBlock with the current transparency percentage
            FontTransparencyPercentage.Text = (transparency * 100).ToString("0");

            // Get the current background color of the TextBox (assumed to be set by the color picker)
            Color currentColor = ((SolidColorBrush)txtFontColor.Fill).Color;

            // Adjust the alpha (transparency) component of the current color
            byte alpha = (byte)(transparency * 255);

            // Create a new color with the adjusted alpha value
            Color newColor = Color.FromArgb(alpha, currentColor.R, currentColor.G, currentColor.B);

            // Update the TextBox background with the new color
            txtFontColor.Fill = new SolidColorBrush(newColor);

            // Optionally, update the color name in the TextBox (based on selected color)
            txtFontColorName.Text = newColor.ToString(); // You can format it to display color name if needed
        }

        private void BorderTransparencySlider_ValueChanged(object sender, RoutedPropertyChangedEventArgs<double> e)
        {
            // Get the current transparency value
            double transparency = BorderTransparencySlider.Value;

            // Update the TextBlock with the current transparency percentage
            BorderTransparency.Text = (transparency * 100).ToString("0");

            // Get the current background color of the TextBox (assumed to be set by the color picker)
            Color currentColor = ((SolidColorBrush)txtBorderColor.Fill).Color;

            // Adjust the alpha (transparency) component of the current color
            byte alpha = (byte)(transparency * 255);

            // Create a new color with the adjusted alpha value
            Color newColor = Color.FromArgb(alpha, currentColor.R, currentColor.G, currentColor.B);

            // Update the TextBox background with the new color
            txtBorderColor.Fill = new SolidColorBrush(newColor);

            // Optionally, update the color name in the TextBox (based on selected color)
            txtBorderColorName.Text = newColor.ToString(); // You can format it to display color name if needed
        }

        private void Draw2DSquare()
        {
            Canvas2DPreview.Children.Clear();

            double rectWidth = 100;
            double rectHeight = 100;
            double rectLeft = 130;
            double rectTop = 50;

            var square = new Rectangle
            {
                Width = rectWidth,
                Height = rectHeight,
                Stroke = TryGetBrush(model.BorderBrush, Brushes.Blue),
                StrokeThickness = TryGetDouble(model.BorderThickness, 2),
                Fill = TryGetBrush(model.Background, Brushes.LightBlue)
            };
            Canvas.SetLeft(square, rectLeft);
            Canvas.SetTop(square, rectTop);
            Canvas2DPreview.Children.Add(square);

            var text = new TextBlock
            {
                Text = model.Title,
                Foreground = TryGetBrush(model.Foreground, Brushes.Black),
                FontSize = TryGetDouble(model.FontSize, 14),
                FontWeight = TryGetFontWeight(model.FontWeight, FontWeights.Bold),
                FontStyle = TryGetFontStyle(model.FontStyle, FontStyles.Normal),
                FontFamily = TryGetFontFamily(model.FontFamily, new FontFamily("Segoe UI"))
            };

            // Measure the actual size of the text
            text.Measure(new Size(double.PositiveInfinity, double.PositiveInfinity));
            Size textSize = text.DesiredSize;

            // Calculate centered position
            double textLeft = rectLeft + (rectWidth - textSize.Width) / 2;
            double textTop = rectTop + (rectHeight - textSize.Height) / 2;

            Canvas.SetLeft(text, textLeft);
            Canvas.SetTop(text, textTop);
            Canvas2DPreview.Children.Add(text);
        }

        private void Draw3DCube()
        {
            // 1. Remove existing cubes and wireframes
            var visualsToRemove = helixViewport.Children
                .OfType<Visual3D>()
                .Where(child => child is BoxVisual3D || child is LinesVisual3D)
                .ToList();

            foreach (var visual in visualsToRemove)
            {
                helixViewport.Children.Remove(visual);
            }

            // 2. Create cube
            var width = TryGetDouble(null, 2);
            var height = TryGetDouble(null, 2);
            var length = TryGetDouble(null, 2);

            var cube = new BoxVisual3D
            {
                Width = width,
                Height = height,
                Length = length,
                Fill = TryGetBrush(model.Background, Brushes.LightBlue)
            };

            helixViewport.Children.Add(cube);

            // 3. Draw edge/border using LinesVisual3D
            var lines = new LinesVisual3D
            {
                Thickness = TryGetDouble(model.BorderThickness, 2),
                Color = BrushToColor(TryGetBrush(model.BorderBrush, Brushes.LightBlue), Colors.LightBlue)
            };

            // 4. Define 8 corner points of the cube
            var x = width / 2;
            var y = height / 2;
            var z = length / 2;

            var p = new[]
            {
                new Point3D(-x, -y, -z),
                new Point3D(x, -y, -z),
                new Point3D(x, y, -z),
                new Point3D(-x, y, -z),
                new Point3D(-x, -y, z),
                new Point3D(x, -y, z),
                new Point3D(x, y, z),
                new Point3D(-x, y, z)
            };

            // 5. Add edges (12 lines)
            lines.Points.Add(p[0]); lines.Points.Add(p[1]);
            lines.Points.Add(p[1]); lines.Points.Add(p[2]);
            lines.Points.Add(p[2]); lines.Points.Add(p[3]);
            lines.Points.Add(p[3]); lines.Points.Add(p[0]);

            lines.Points.Add(p[4]); lines.Points.Add(p[5]);
            lines.Points.Add(p[5]); lines.Points.Add(p[6]);
            lines.Points.Add(p[6]); lines.Points.Add(p[7]);
            lines.Points.Add(p[7]); lines.Points.Add(p[4]);

            lines.Points.Add(p[0]); lines.Points.Add(p[4]);
            lines.Points.Add(p[1]); lines.Points.Add(p[5]);
            lines.Points.Add(p[2]); lines.Points.Add(p[6]);
            lines.Points.Add(p[3]); lines.Points.Add(p[7]);

            // 6. Add lines to viewport
            helixViewport.Children.Add(lines);
        }


        private Brush TryGetBrush(string value, Brush fallback)
        {
            try { return (Brush)new BrushConverter().ConvertFromString(value); }
            catch { return fallback; }
        }

        private double TryGetDouble(string value, double fallback)
        {
            return double.TryParse(value, out var result) ? result : fallback;
        }

        private FontWeight TryGetFontWeight(string value, FontWeight fallback)
        {
            try { return (FontWeight)new FontWeightConverter().ConvertFromString(value); }
            catch { return fallback; }
        }

        private FontStyle TryGetFontStyle(string value, FontStyle fallback)
        {
            try { return (FontStyle)new FontStyleConverter().ConvertFromString(value); }
            catch { return fallback; }
        }

        private FontFamily TryGetFontFamily(string value, FontFamily fallback)
        {
            try { return new FontFamily(value); }
            catch { return fallback; }
        }

        private Color BrushToColor(Brush brush, Color fallback)
        {
            if (brush is SolidColorBrush scb)
                return scb.Color;
            return fallback;
        }


    }
}

```