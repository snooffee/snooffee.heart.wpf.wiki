```csharp
private void ConfigureCanvas()
{
    try
    {
        Canvas canvas = new Canvas();

        var comboBoxSettings = new (string Name, string Binding, double Left, double Top)[]
        {
            ("Dim 1", "Dim1", 50, 300),
            ("Dim 2", "Dim2", 350, 130),
            ("Dim 3", "Dim3", 640, 300),
            ("Dim 4", "Dim4", 350, 450)
        };

        foreach (var (name, bind, left, top) in comboBoxSettings)
        {
            ComboBox comboBox = new ComboBox
            {
                Width = 70,
                ItemsSource = new List<string> { "前", "後", "左", "右" },
                DisplayMemberPath = ".",
                SelectedValuePath = ".",
                SelectedValue = "",
                Margin = new Thickness(0)
            };

            // Bind ComboBox.SelectedValue to the ViewModel property
            Binding binding = new Binding(bind)
            {
                Mode = BindingMode.TwoWay,
                UpdateSourceTrigger = UpdateSourceTrigger.PropertyChanged
            };
            comboBox.SetBinding(ComboBox.SelectedValueProperty, binding);

            // Position it on canvas
            Canvas.SetLeft(comboBox, left);
            Canvas.SetTop(comboBox, top);

            AssignComboBoxByName(name, comboBox); 

            // Add event handler
            comboBox.SelectionChanged += async (s, e) => await ComboBox_SelectionChanged(s, e);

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

To convert the four `TextBox` controls (Dim1–Dim4) to `ComboBox`es with selectable values `前`, `後`, `左`, `右`, we will follow these **4 main steps**:

---

### ✅ Step-by-Step Guide

---

### 🔧 Step 1: Replace `TextBox` with `ComboBox` in `ConfigureCanvas()`

We will change this part:

```csharp
TextBox textBox = TableControl.CreateTextBox(bind, left, top);
textBox.Width = 70;
textBox.TextChanged += async (s, e) => await TextBox_TextChanged(s, e);
```

To a `ComboBox` with binding and predefined items (`前`, `後`, `左`, `右`).

---

### ✅ Full Modified `ConfigureCanvas()`:

Replace your entire `ConfigureCanvas()` with:

```csharp
private void ConfigureCanvas()
{
    try
    {
        Canvas canvas = new Canvas();

        var comboBoxSettings = new (string Name, string Binding, double Left, double Top)[]
        {
            ("Dim 1", "Dim1", 50, 350),
            ("Dim 2", "Dim2", 350, 100),
            ("Dim 3", "Dim3", 600, 350),
            ("Dim 4", "Dim4", 350, 500)
        };

        foreach (var (name, bind, left, top) in comboBoxSettings)
        {
            ComboBox comboBox = new ComboBox
            {
                Width = 70,
                ItemsSource = new List<string> { "前", "後", "左", "右" },
                DisplayMemberPath = ".",
                SelectedValuePath = ".",
                SelectedValue = "",
                Margin = new Thickness(0)
            };

            // Bind ComboBox.SelectedValue to the ViewModel property
            Binding binding = new Binding(bind)
            {
                Mode = BindingMode.TwoWay,
                UpdateSourceTrigger = UpdateSourceTrigger.PropertyChanged
            };
            comboBox.SetBinding(ComboBox.SelectedValueProperty, binding);

            // Position it on canvas
            Canvas.SetLeft(comboBox, left);
            Canvas.SetTop(comboBox, top);

            AssignComboBoxByName(name, comboBox); // ✅ new method (see below)

            // Add event handler
            comboBox.SelectionChanged += async (s, e) => await ComboBox_SelectionChanged(s, e);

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

### 🔧 Step 2: Add `AssignComboBoxByName()` method

Replace your old `AssignTextBoxByName()` with:

```csharp
ComboBox Dim1ComboBox;
ComboBox Dim2ComboBox;
ComboBox Dim3ComboBox;
ComboBox Dim4ComboBox;

private void AssignComboBoxByName(string name, ComboBox comboBox)
{
    switch (name)
    {
        case "Dim 1": Dim1ComboBox = comboBox; break;
        case "Dim 2": Dim2ComboBox = comboBox; break;
        case "Dim 3": Dim3ComboBox = comboBox; break;
        case "Dim 4": Dim4ComboBox = comboBox; break;
    }
}
```

Also replace all `TextBox DimXTextBox` fields at the top with `ComboBox DimXComboBox`.

---

### 🔧 Step 3: Update `DataContext` in Constructor

Replace:

```csharp
Dim1TextBox.DataContext = firstItem;
Dim2TextBox.DataContext = firstItem;
Dim3TextBox.DataContext = firstItem;
Dim4TextBox.DataContext = firstItem;
```

With:

```csharp
Dim1ComboBox.DataContext = firstItem;
Dim2ComboBox.DataContext = firstItem;
Dim3ComboBox.DataContext = firstItem;
Dim4ComboBox.DataContext = firstItem;
```

---

### 🔧 Step 4: Add ComboBox Changed Handler

Replace `TextBox_TextChanged()` and `HandleTextChanged()` with a `ComboBox_SelectionChanged()` like this:

```csharp
private async Task ComboBox_SelectionChanged(object sender, SelectionChangedEventArgs e)
{
    try
    {
        if (sender is ComboBox comboBox)
        {
            var items = TableControl.DataGrid.ItemsSource as List<EnvHogakuKoshoModel>;
            if (items != null)
            {
                await viewModel.UpdateDatabaseEFAsync(items, null);
            }
        }
    }
    catch (Exception ex)
    {
        MessageBox.Show($"Error updating data: {ex.Message}", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
    }
}
```

---

### ✅ Summary of Changes

| Old                    | New                      |
| ---------------------- | ------------------------ |
| `TextBox` for DimX     | `ComboBox` for DimX      |
| Hard input text        | Select from 前, 後, 左, 右   |
| `TextChanged` event    | `SelectionChanged` event |
| `TextBox.Text` binding | `ComboBox.SelectedValue` |

---

