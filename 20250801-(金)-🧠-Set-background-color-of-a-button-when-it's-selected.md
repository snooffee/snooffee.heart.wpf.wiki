To **change the background color of a button** when it's clicked or selected — and **reset others to default** — you can manage this manually inside the `Click` handler by:

1. Keeping a reference to the **previously selected button**.
2. Resetting all buttons or only the previously selected one.
3. Setting a new background on the clicked button.

---

### ✅ Full Code Snippet (Enhanced)

Add these at the top of your class:

```csharp
private Button selectedButton = null;
private Brush defaultButtonBackground = Brushes.LightGray; // or whatever default you want
private Brush selectedButtonBackground = Brushes.SteelBlue;
```

---

Then in your `foreach`, update the button properties like this:

```csharp
var button = new Button
{
    Content = label,
    Tag = group.Key,
    FontSize = 11,
    Width = 100,
    Margin = new Thickness(2),
    Padding = new Thickness(6),
    Background = defaultButtonBackground
};
```

---

Now update the `Click` handler inside the `foreach` loop like this:

```csharp
button.Click += async (s, e) =>
{
    // Reset the previous button background
    if (selectedButton != null)
    {
        selectedButton.Background = defaultButtonBackground;
    }

    // Highlight the newly clicked button
    selectedButton = (Button)s;
    selectedButton.Background = selectedButtonBackground;

    PropertySettingTitle.Content = $"{label} の線種・色の選択";

    var data = await viewModel.LoadDataFromDatabaseAsync<EnvInsatsuyousetteiModel>(
        (Expression<Func<EnvInsatsuyousetteiModel, bool>>)(
            x => x.Title == label &&
                 x.Section == button.Tag.ToString()),
        TitleLabel.Content.ToString(),
        "Spec",
        "temp_cad.db"
    );

    if (data != null)
    {
        foreach (var item in data)
        {
            model = item;
            this.DataContext = item;
        }

        Draw2DSquare();
        Draw3DCube();
    }

    PropertySettingSection.Visibility = Visibility.Visible;
};
```

---

### ✅ Result:

* When a button is clicked, it will turn `SteelBlue`.
* The previously selected button will go back to `LightGray`.

---

