
> Learn how to create a reusable, generic UserControl in WPF that works with any model you want!


## 🔹 Step 1: Create a Generic View `IKoukanView`

### ✏️ Design the UI (XAML)

Here's your simple UserControl XAML. This is the wrapper that will host the generic TableView:

```xml
<UserControl x:Class="Fw.StaticMenu.DynamicMenuItem.Views.IKoukanView"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:local="clr-namespace:Fw.Templates">
    <Grid x:Name="MainGrid">
        <local:TableView x:Name="TableControl" />
    </Grid>
</UserControl>
```

This control contains only one child: `TableControl` — a customizable view you can feed with **any model**!

---

### 📄 Code-behind: `IKoukanView.xaml.cs`

This class has **3 missions**:

1. Accept a **title** and **model type**
2. Create a generic `ViewModel<T>` from that model type
3. Hook up event handlers and data binding

#### ✅ Dependency Properties

These allow you to **set values in XAML or code**, like `Title` and `ModelType`.

```csharp
public static readonly DependencyProperty TitleProperty =
    DependencyProperty.Register("Title", typeof(string), typeof(IKoukanView),
        new PropertyMetadata(string.Empty, OnTitleChanged));

public string Title
{
    get => (string)GetValue(TitleProperty);
    set => SetValue(TitleProperty, value);
}
```

```csharp
public static readonly DependencyProperty ModelTypeProperty =
    DependencyProperty.Register("ModelType", typeof(Type), typeof(IKoukanView),
        new PropertyMetadata(null, OnModelTypeChanged));

public Type ModelType
{
    get => (Type)GetValue(ModelTypeProperty);
    set => SetValue(ModelTypeProperty, value);
}
```

#### ✨ Magic Behind the ViewModel:

```csharp
var viewModelType = typeof(EnvViewModel<>).MakeGenericType(modelType);
viewModel = (dynamic)Activator.CreateInstance(viewModelType, title);
```

**🤔 What this does:**

* Turns `typeof(EnvKoukanModel)` into `EnvViewModel<EnvKoukanModel>`
* Dynamically creates an instance with the given `title`

This way, your control is flexible: it can work with **any model**! (as long as it follows a known interface)

---

## 🔹 Step 2: Use the Generic UserControl

### ✏️ Add IKoukanView to Your View

```xml
<UserControl x:Class="Fw.StaticMenu.DynamicMenuItem.Views.EnvKoukanView"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:local="clr-namespace:Fw.StaticMenu.DynamicMenuItem.Views">
    <Grid x:Name="MainGrid">
        <local:IKoukanView x:Name="TableControl" />
    </Grid>
</UserControl>
```

---

### 🔄 Code-Behind: Set Model and Title

```csharp
public partial class EnvKoukanView : UserControl
{
    public EnvKoukanView(string title)
    {
        InitializeComponent();

        TableControl.Title = title;
        TableControl.ModelType = typeof(EnvKoukanModel); // 🚀 Set your model here!

        // Hook up events ✨
        TableControl.SetComboBoxDataContext += async (comboBox, selectedValue) =>
            await TableControl.ComboBoxDataContext<EnvKoukanModel>(comboBox, selectedValue);

        TableControl.AddData += async () => await AddDataAsync();
        TableControl.UpdateData += async () => await UpdateDataAsync();
        TableControl.TextBoxChanged += async (textBox) =>
            await TableControl.TextBoxChangedAsync<EnvKoukanModel>(textBox);
    }

    private Task AddDataAsync() => TableControl.AddDataAsync<EnvKoukanModel>();
    private Task UpdateDataAsync() => TableControl.UpdateDataAsync<EnvKoukanModel>();
}
```

### 🤖 What Are You Setting Here?

| Property / Event         | Purpose                                                              |
| ------------------------ | -------------------------------------------------------------------- |
| `Title`                  | Sets the label for the DataGrid or View                              |
| `ModelType`              | Tells the control what type of model (e.g., `EnvKoukanModel`) to use |
| `SetComboBoxDataContext` | Binds the selected ComboBox value to the model                       |
| `AddData`                | What to do when the ➕ Add button is clicked                          |
| `UpdateData`             | What to do when something is edited or selected                      |
| `TextBoxChanged`         | Called when a TextBox value changes (for live binding)               |

---

## 🎓 Summary for Primary School Coders 🧠

* You made one UserControl (`IKoukanView`) that can be used again and again for different models!
* Just give it a **title** and a **model type**, and it will create the ViewModel and UI for you.
* You can reuse it like a LEGO block in many places.

### 🧩 Icons to Remember:

* ✨ = Magic dynamic binding
* ➕ = Add button
* 📋 = Table/Grid of data
* 📝 = Text input binding

---

# 🥔Detail of `IKoukanView`

```csharp
namespace Fw.StaticMenu.DynamicMenuItem.Views
{
    public partial class IKoukanView : System.Windows.Controls.UserControl, ITableView
    {
        public event Func<Task>? AddData;
        public event Func<Task>? UpdateData;
        public event Func<TextBox, Task>? TextBoxChanged;
        public event Func<ComboBox, string, Task>? SetComboBoxDataContext;

        private TextBox DimWidth1TextBox, DimHeight1TextBox, DimLength1TextBox;
        private TextBox DimWidth2TextBox, DimHeight2TextBox, DimLength2TextBox;

        public static readonly DependencyProperty TitleProperty =
        DependencyProperty.Register(
            "Title",
            typeof(string),
            typeof(IKoukanView),
            new PropertyMetadata(string.Empty, OnTitleChanged));

        public string Title
        {
            get => (string)GetValue(TitleProperty);
            set => SetValue(TitleProperty, value);
        }

        private static string title;
        private static void OnTitleChanged(DependencyObject d, DependencyPropertyChangedEventArgs e)
        {
            var control = (IKoukanView)d;
            string newTitle = (string)e.NewValue;

            title = newTitle;
        }
        public static readonly DependencyProperty ModelTypeProperty =
            DependencyProperty.Register(
                "ModelType",
                typeof(Type),
                typeof(IKoukanView),
                new PropertyMetadata(null, OnModelTypeChanged));
        public Type ModelType
        {
            get => (Type)GetValue(ModelTypeProperty);
            set => SetValue(ModelTypeProperty, value);
        }
        private static void OnModelTypeChanged(DependencyObject d, DependencyPropertyChangedEventArgs e)
        {
            var control = (IKoukanView)d;
            control.OnModelTypeChanged(e.NewValue as Type);
        }
        private Type modelType;
        private void OnModelTypeChanged(Type newType)
        {
            modelType = newType;
        }
        private dynamic viewModel;
        public IKoukanView()
        {
            InitializeComponent();

            Loaded += async (_, __) =>
            {
                try
                {
                    #region 1. Initialize ViewModel and Set DataContext
                    var viewModelType = typeof(EnvViewModel<>).MakeGenericType(modelType);
                    viewModel = (dynamic)Activator.CreateInstance(viewModelType, title);

                    DataContext = viewModel;
                    #endregion

                    #region 2. Initialize TableControl
                    TableControl.InitializeTableControl(title, viewModel);
                    #endregion

                    #region 3. Set the columns for the DataGrid
                    SetColumns();
                    #endregion

                    #region 4. Subscribe to events
                    SubscribeToEvents();
                    #endregion

                    #region 5. Configure the canvas
                    ConfigureCanvas();
                    #endregion

                    #region 6. Load data to table (sync or async — safe here)
                    await TableControl.LoadDataToTable();
                    #endregion
                }
                catch (Exception ex)
                {
                    MessageBox.Show($"初期化中にエラーが発生しました: {ex.Message}", "エラー", MessageBoxButton.OK, MessageBoxImage.Error);
                }
            };
        }
        #region 3. Set the columns for the DataGrid
        public void SetColumns()
        {
            try
            {
                // Define shared styles for centered alignment
                Style centeredTextStyle = TemplateHelper.CreateCenteredStyle(typeof(TextBlock));
                Style centeredEditingTextStyle = TemplateHelper.CreateCenteredStyle(typeof(TextBox));
                var zeroConverter = new ZeroToEmptyStringConverter();
                // Define DataGrid columns
                var columns = new List<DataGridColumn>
                {
                    new DataGridTextColumn
                    {
                        Header = "Id",
                        Binding = new Binding("Id") { Mode = BindingMode.OneWay },
                        Visibility = Visibility.Collapsed
                    },
                    new DataGridTextColumn
                    {
                        Header = (string)Application.Current.Resources["str_koshou"],
                        Binding = new Binding("Title") { Mode = BindingMode.TwoWay },
                        Width = new DataGridLength(1, DataGridLengthUnitType.Star),
                        ElementStyle = centeredTextStyle,
                        EditingElementStyle = centeredEditingTextStyle
                    },
                    new DataGridComboBoxColumn
                    {
                        Header = (string)Application.Current.Resources["str_danmenkeijyousyurui"],
                        ItemsSource = new List<string> { (string)Application.Current.Resources["str_kukei"], (string)Application.Current.Resources["str_enkei"] },
                        SelectedItemBinding = new Binding("ComboValue") { Mode = BindingMode.TwoWay },
                        Width = new DataGridLength(1, DataGridLengthUnitType.Star),
                        ElementStyle = Application.Current.FindResource("ComboBoxStyle") as Style,
                        EditingElementStyle = TemplateHelper.CreateComboBoxEditingElementStyle(ComboBox_SelectionChanged)
                    },
                    new DataGridTemplateColumn
                    {
                        Header = viewModel.headerStackPanel(),
                        Width = 120,
                        CellTemplate = TemplateHelper.CreateTextBlockTemplate("Dim1Text", zeroConverter),
                        CellEditingTemplate = TemplateHelper.CreateValidatedTextBoxTemplate("Dim1Text", null, zeroConverter)
                    },
                    new DataGridTemplateColumn
                    {
                        Header = (string)Application.Current.Resources["str_sunpou2"],
                        Width = 120,
                        CellTemplate = TemplateHelper.CreateCellTemplate("Dim2Text", specialBindingProperty: true, resources: TableControl.Resources, zeroConverter),
                        CellEditingTemplate = TemplateHelper.CreateValidatedTextBoxTemplate("Dim2Text", null, zeroConverter)
                    },
                    new DataGridTemplateColumn
                    {
                        Header = (string)Application.Current.Resources["str_nagasa"],
                        Width = 120,
                        CellTemplate = TemplateHelper.CreateTextBlockTemplate("Dim3Text", zeroConverter),
                        CellEditingTemplate = TemplateHelper.CreateValidatedTextBoxTemplate("Dim3Text", null, zeroConverter)
                    }
                };

                TableControl.Resources["specialBindingProperty"] = new List<string>
                {
                    (string)Application.Current.Resources["str_enkei"]
                };
                TableControl.SetColumns(columns);
            }
            catch (Exception ex)
            {
                MessageBox.Show($"Error setting columns: {ex.Message}", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
            }
        }
        private Dictionary<string, string> GetImageMapping()
        {
            return new Dictionary<string, string>
            {
                { (string)Application.Current.Resources["str_kukei"], "kukei.png" },
                { (string)Application.Current.Resources["str_enkei"], "enkei.png" }
            };
        }
        private void HandleSelectionChange(string selectedValue)
        {
            var imageMapping = GetImageMapping();

            // Check if the selected value has an associated image
            if (imageMapping.TryGetValue(selectedValue, out string imageFilename))
            {
                TableControl.Image.Source = new BitmapImage(new Uri(ObjectsHelper.baseUri, imageFilename));
            }

            // Handle Dim2TextBox and Dim3TextBox visibility and position
            DimHeight1TextBox.Visibility = Visibility.Visible;
            DimHeight2TextBox.Visibility = Visibility.Visible;

            // Adjust Dim3TextBox settings based on specific values
            switch (selectedValue)
            {
                case var value when value == (string)Application.Current.Resources["str_enkei"]:
                    DimHeight1TextBox.Visibility = Visibility.Collapsed;
                    DimHeight2TextBox.Visibility = Visibility.Collapsed;
                    break;
            }
        }
        #endregion
        #region 4. Subscribe to events
        public void SubscribeToEvents()
        {
            TableControl.AddNewClicked += async (s, e) => await TableControl_AddNewClicked();
            TableControl.DataGridMouseLeftButtonUp += async (s, e) => await TableControl_DataGridMouseLeftButtonUp();
            TableControl.UpdateDataAfterEnter += async (s, e) => await TableControl_UpdateDataAfterEnter();
        }
        private async void ComboBox_SelectionChanged(object sender, SelectionChangedEventArgs e)
        {
            var comboBox = sender as ComboBox;

            if (comboBox?.SelectedItem is string selectedValue)
            {
                // Update ComboValue in the data context
                TableControl_SetComboBoxDataContext(comboBox, selectedValue);
                
                TemplateHelper.comboBoxValue = selectedValue;

                await UpdateData?.Invoke();
            }
        }
        public async Task TableControl_SetComboBoxDataContext(ComboBox comboBox, string selectedValue)
         => SetComboBoxDataContext?.Invoke(comboBox, selectedValue);
        public async Task ComboBoxDataContext<T>(ComboBox comboBox, string selectedValue) where T : class, IKoukanModel, new()
        {
            if (comboBox.DataContext is T dataContext)
            {
                dataContext.ComboValue = selectedValue;
            }
        }
        public async Task AddDataAsync<T>() where T : class, IKoukanModel, new()
        {
            try
            {
                TableControl.AddButton.Visibility = Visibility.Collapsed;

                if (TableControl.TableControl.DataGrid.ItemsSource is List<T> targetItems)
                {
                    await ItemAddHelper.AddNewItemAsync(
                        itemList: targetItems,
                        createItemFunc: (nextNumber, newbaseTitle) => new T
                        {
                            Title = TableControl.TableControl.TitleLabel.Content.ToString() + nextNumber,
                            Spec = TableControl.TableControl.TitleLabel.Content.ToString(),
                            ComboValue = (string)Application.Current.Resources["str_kukei"],
                            Dim1 = AppDbConfig.EmptyValue,
                            Dim2 = AppDbConfig.EmptyValue,
                            Dim3 = AppDbConfig.EmptyValue,
                            Deleteable = 1
                        },
                        getTitleFunc: (item) => item.Title,
                        getBaseTitleFunc: () => TableControl.TableControl.TitleLabel.Content.ToString(),
                        postAddAction: async (newItem) =>
                        {
                            await viewModel.AddtoTempDatabase(new List<T> { newItem });
                            TableControl.TableControl.LoadDataToTable();
                            TableControl.AddButton.Visibility = Visibility.Visible;
                        }
                    );
                }

            }
            catch (Exception ex)
            {
                MessageBox.Show($"Error adding new item: {ex.Message}", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
            }
        }
        public async Task TableControl_DataGridMouseLeftButtonUp() => UpdateData?.Invoke();
        public async Task TableControl_UpdateDataAfterEnter() => UpdateData?.Invoke();
        public async Task TableControl_AddNewClicked() => AddData?.Invoke();
        public async Task UpdateDataAsync<T>() where T : class, IKoukanModel, new()
        {
            if (TableControl.DataGrid.SelectedItem is T selectedItem)
            {

                TableControl.potatoItems.Visibility = Visibility.Visible;
                TableControl.ImageTitle.Content = selectedItem.Title.ToString();
                DimWidth1TextBox.Visibility = Visibility.Visible;
                DimHeight1TextBox.Visibility = Visibility.Visible;
                DimLength1TextBox.Visibility = Visibility.Visible;
                DimWidth2TextBox.Visibility = Visibility.Visible;
                DimHeight2TextBox.Visibility = Visibility.Visible;
                DimLength2TextBox.Visibility = Visibility.Visible;

                bool hasEmptyValue = selectedItem.GetType()
                .GetProperties()
                .Where(p =>
                {
                    // Only include double or double?
                    bool isDoubleType = p.PropertyType == typeof(double) || p.PropertyType == typeof(double?);

                    // Exclude Dim2 if ComboValue == str_enkei
                    if (p.Name == "Dim2" &&
                        (selectedItem as T)?.ComboValue == (string)Application.Current.Resources["str_enkei"])
                    {
                        p.SetValue(selectedItem, 0.0); // to prevent the Error Message when click the apply button
                        return false;
                    }

                    return isDoubleType;
                })
                .Any(p =>
                {
                    var value = p.GetValue(selectedItem) as double?;
                    return value.HasValue && value.Value == AppDbConfig.EmptyValue;
                });

                TemplateHelper.comboBoxValue = selectedItem.ComboValue;

                // to let the TextBox bind to the result in selectedItem
                DimWidth1TextBox.DataContext = selectedItem;
                DimHeight1TextBox.DataContext = selectedItem;
                DimLength1TextBox.DataContext = selectedItem;
                DimWidth2TextBox.DataContext = selectedItem;
                DimHeight2TextBox.DataContext = selectedItem;
                DimLength2TextBox.DataContext = selectedItem;


                TableControl.editedRowIds.Add(selectedItem.Id.ToString());

                HandleSelectionChange(selectedItem.ComboValue);

                if (hasEmptyValue)
                {
                    if (DimWidth1TextBox.Text == AppDbConfig.EmptyValue.ToString()) DimWidth1TextBox.Visibility = Visibility.Collapsed;
                    if (DimHeight1TextBox.Text == AppDbConfig.EmptyValue.ToString()) DimHeight1TextBox.Visibility = Visibility.Collapsed;
                    if (DimLength1TextBox.Text == AppDbConfig.EmptyValue.ToString()) DimLength1TextBox.Visibility = Visibility.Collapsed;
                    if (DimWidth2TextBox.Text == AppDbConfig.EmptyValue.ToString()) DimWidth2TextBox.Visibility = Visibility.Collapsed;
                    if (DimHeight2TextBox.Text == AppDbConfig.EmptyValue.ToString()) DimHeight2TextBox.Visibility = Visibility.Collapsed;
                    if (DimLength2TextBox.Text == AppDbConfig.EmptyValue.ToString()) DimLength2TextBox.Visibility = Visibility.Collapsed;
                }

            }
        }
        #endregion
        #region 5. Configure the canvas
        private void ConfigureCanvas()
        {
            try
            {
                Canvas canvas = new Canvas();

                var textBoxSettings = new (string Name, string Binding, double Left, double Top)[]
                {
                    ("DimHeight1", "Dim2Text", 90, 130),
                    ("DimWidth1", "Dim1Text", 405, 158),
                    ("DimLength1", "Dim3Text", 250, 218),
                    ("DimWidth2", "Dim1Text", 625, 28),
                    ("DimHeight2", "Dim2Text", 480, 40),
                    ("DimLength2", "Dim3Text", 650, 148)
                };

                foreach (var (name, bind, left, top) in textBoxSettings)
                {
                    TextBox textBox = TableControl.CreateTextBox(bind, left, top);
                    textBox.TextChanged += async (s, e) => await TextBox_TextChanged(s, e);

                    AssignTextBoxByName(name, textBox);
                    canvas.Children.Add(textBox);
                }

                TableControl.CanvasContents = canvas;
            }
            catch (Exception ex)
            {
                MessageBox.Show($"Error configuring the canvas: {ex.Message}", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
            }
        }
        private void AssignTextBoxByName(string name, TextBox textBox)
        {
            switch (name)
            {
                case "DimWidth1": DimWidth1TextBox = textBox; break;
                case "DimHeight1": DimHeight1TextBox = textBox; break;
                case "DimLength1": DimLength1TextBox = textBox; break;
                case "DimWidth2": DimWidth2TextBox = textBox; break;
                case "DimHeight2": DimHeight2TextBox = textBox; break;
                case "DimLength2": DimLength2TextBox = textBox; break;
            }
        }
        private async Task TextBox_TextChanged(object sender, TextChangedEventArgs e)
        {
            if (sender is TextBox textBox)TextBoxChanged?.Invoke(textBox);
        }
        public async Task TextBoxChangedAsync<T>(TextBox textBox) where T : class, IKoukanModel, new()
        {
            var items = TableControl.DataGrid.ItemsSource as List<T>;
            await TextBoxHelper.HandleTextChanged(textBox, items, viewModel.UpdateDatabaseEFAsync, null);
        }
        #endregion

    }
}

```


## 🔷 CLASS DEFINITION

```csharp
public partial class IKoukanView : UserControl, ITableView
```

This defines a WPF UserControl that implements an interface `ITableView`. It's generic in nature and built to be flexible.

### ➤ Events:

```csharp
public event Func<Task>? AddData;
public event Func<Task>? UpdateData;
public event Func<TextBox, Task>? TextBoxChanged;
public event Func<ComboBox, string, Task>? SetComboBoxDataContext;
```

These events allow other components to hook into logic such as data updates, textbox changes, etc.

---

## 🔷 DEPENDENCY PROPERTIES

### ➤ TitleProperty

Used to bind the control's `Title` value in XAML.

```csharp
public static readonly DependencyProperty TitleProperty = ...
```

When changed, `title` is updated internally.

### ➤ ModelTypeProperty

Holds the type of the model class to instantiate the generic `EnvViewModel<T>`.

```csharp
public static readonly DependencyProperty ModelTypeProperty = ...
```

`OnModelTypeChanged()` sets `modelType`, which is later used for reflection-based ViewModel creation.

---

## 🔷 CONSTRUCTOR: `IKoukanView()`

### **What it does:**

* Dynamically creates a ViewModel: `EnvViewModel<T>` using reflection.
* Initializes the UI: sets up DataContext, DataGrid columns, canvas elements, and event subscriptions.
* Loads data into the DataGrid.

---

## 🔷 SetColumns()

Builds and assigns columns to the DataGrid, using:

* Text columns for properties like `Id`, `Title`
* ComboBox column for enum-like selection
* Template columns with custom controls (e.g., `Dim1Text`, `Dim2Text`, `Dim3Text`)

### Helpers Used:

* `TemplateHelper.CreateCenteredStyle()` - Centers the content
* `TemplateHelper.CreateValidatedTextBoxTemplate()` - Validation-aware templates
* `ZeroToEmptyStringConverter()` - Converts numeric 0 to empty string

---

## 🔷 EVENTS: `SubscribeToEvents()`

```csharp
TableControl.AddNewClicked += async (s, e) => await TableControl_AddNewClicked();
```

Subscribes TableControl events to local async handlers. The event handlers trigger `AddData`, `UpdateData`, or UI updates accordingly.

---

## 🔷 ComboBox\_SelectionChanged()

```csharp
var selectedValue = (string)comboBox.SelectedItem;
```

* Updates the underlying model’s `ComboValue` property.
* Updates the image and textbox visibility by calling `HandleSelectionChange()`.

---

## 🔷 AddDataAsync<T>()

Adds a new item of type `T` to the DataGrid.

### Steps:

1. Collapse the add button
2. Generate a new item with default values
3. Append the item to the list
4. Call `viewModel.AddtoTempDatabase()`
5. Reload the DataGrid
6. Show the add button again

---

## 🔷 UpdateDataAsync<T>()

Updates UI controls based on the selected item:

* Makes dimension textboxes visible
* Sets DataContext for them
* Checks for empty values and hides respective boxes
* Adjusts visibility based on ComboBox value (e.g., circular/rectangular)

---

## 🔷 ConfigureCanvas()

Dynamically creates and positions 6 TextBoxes using canvas coordinates.
TextBoxes are bound to the model’s properties via bindings like `Dim1Text`, `Dim2Text`, `Dim3Text`.

### TextBox TextChanged:

```csharp
textBox.TextChanged += async (s, e) => await TextBox_TextChanged(s, e);
```

This forwards to the `TextBoxChanged` event if subscribed.

---

## 🔷 Helper Methods

### ➤ AssignTextBoxByName()

Assigns the created TextBoxes to class-level fields for later manipulation (visibility, binding).

### ➤ ComboBoxDataContext<T>()

Updates model property `ComboValue` using the ComboBox's selected value.

### ➤ TextBoxChangedAsync<T>()

Handles text changes and pushes updates through EF to the DB by calling `viewModel.UpdateDatabaseEFAsync`.

---




# 🎯 Use an **`event`** of this form in C#:

```csharp
public event Func<ComboBox, string, Task>? SetComboBoxDataContext;
```

This means:
You want to **expose an event** that others (like a parent window or view model) can **subscribe to**, and when **triggered**, you can **pass a `ComboBox` and a `string`**, and then await the result.

---

## 🧠 Step 1: Understand What `Func<ComboBox, string, Task>` Means

### `Func<T1, T2, TResult>` means:

A method that takes:

* `T1`: First parameter → `ComboBox`
* `T2`: Second parameter → `string`
* Returns → `Task` (since it's async)

So this event expects subscribers like:

```csharp
async Task HandleSetComboBoxDataContext(ComboBox comboBox, string comboType)
```

---

## 🛠 Step 2: Declare the Event in Your Control

In your `UserControl` or class (e.g., `TableControl`), declare the event:

```csharp
public event Func<ComboBox, string, Task>? SetComboBoxDataContext;
```

> `?` means it's nullable – maybe nobody subscribed yet.

---

## 🏃‍♂️ Step 3: Raise (Invoke) the Event

Anywhere inside the control, you can raise (call) the event like this:

```csharp
if (SetComboBoxDataContext != null)
{
    await SetComboBoxDataContext.Invoke(myComboBox, "kukei");
}
```

Or simplified with null-conditional operator:

```csharp
await SetComboBoxDataContext?.Invoke(myComboBox, "kukei");
```

---

## 👂 Step 4: Subscribe to the Event (Outside the Control)

In your `MainWindow`, or wherever you are using `TableControl`, you must **subscribe** to the event.

Example:

```csharp
TableControl.SetComboBoxDataContext += async (comboBox, comboType) =>
{
    // Example: Set the ComboBox items
    if (comboType == "kukei")
    {
        comboBox.ItemsSource = new List<string> { "100x100", "200x100", "300x200" };
    }
    else if (comboType == "maru")
    {
        comboBox.ItemsSource = new List<string> { "φ100", "φ200" };
    }

    await Task.CompletedTask;
};
```

✅ You can also move that logic to a method:

```csharp
TableControl.SetComboBoxDataContext += LoadComboBoxData;

private async Task LoadComboBoxData(ComboBox comboBox, string comboType)
{
    comboBox.ItemsSource = GetItemsFromType(comboType);
    await Task.CompletedTask;
}
```

---

## 🔄 Full Example

### 🧩 In your `UserControl` (TableControl.cs):

```csharp
public partial class TableControl : UserControl
{
    public event Func<ComboBox, string, Task>? SetComboBoxDataContext;

    private async Task SetupComboBoxes()
    {
        await SetComboBoxDataContext?.Invoke(MyComboBox1, "kukei");
        await SetComboBoxDataContext?.Invoke(MyComboBox2, "maru");
    }
}
```

---

### 🖼 In your `MainWindow.xaml.cs` or wherever you use it:

```csharp
TableControl.SetComboBoxDataContext += async (combo, type) =>
{
    if (type == "kukei")
    {
        combo.ItemsSource = new[] { "A", "B", "C" };
    }
    else
    {
        combo.ItemsSource = new[] { "X", "Y" };
    }

    await Task.CompletedTask;
};
```

---

## 📌 Summary

| Step        | Description                                                                 |
| ----------- | --------------------------------------------------------------------------- |
| ✅ Define    | `public event Func<ComboBox, string, Task>? SetComboBoxDataContext;`        |
| ✅ Subscribe | From parent → `TableControl.SetComboBoxDataContext += (combo, type) => ...` |
| ✅ Invoke    | Inside control → `await SetComboBoxDataContext?.Invoke(combo, type);`       |

---

## ❓FAQ

### ❓ Can I pass more parameters?

Yes, just change the delegate signature:

```csharp
public event Func<ComboBox, string, int, Task>? MyEvent;
```

### ❓ What if nobody subscribed?

Then `Invoke` will return `null`, and the event won’t run. That’s why we use `?.Invoke`.

---



