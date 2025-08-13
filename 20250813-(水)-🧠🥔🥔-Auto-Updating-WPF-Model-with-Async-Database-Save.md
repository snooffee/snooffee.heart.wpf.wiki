# 📌 Tutorial: Auto-Updating WPF Model with Async Database Save

**Goal:**
Make a WPF model automatically update the database whenever a property changes **after initialization**, without freezing the UI.

---

## **Step 1: Create the Model Class**

### 🔹 File: `EnvEnvSonohokaModel.cs`

```csharp
using Fw.Helpers;
using Fw.Models;
using Fw.StaticMenu.DynamicMenuItem.ViewModels;
using System;
using System.ComponentModel;
using System.ComponentModel.DataAnnotations;
using System.Threading.Tasks;

namespace Fw.StaticMenu.DynamicMenuItem.Models
{
    /// <summary>
    /// Model that represents the "Sonohoka" entity.
    /// Automatically updates the DB after initialization.
    /// </summary>
    public class EnvEnvSonohokaModel : BaseViewModel, IHasId
    {
        #region Private Fields
        private long _id;
        private string _title;
        private string _spec;
        private double _zumennoyomikomi, _tate, _yoko, _shosuketa;
        private string _kakozutonosaizu, _surabuzutonosaizu;
        private double _kakozutonoshukushaku1, _kakozutonoshukushaku2;
        private double _sepazutonoshukushaku1, _sepazutonoshukushaku2;
        private bool _nemakizai;
        private bool _menkyushu1;
        private bool _menkyushu2;
        private bool _menkyushu3;
        private bool _menkyushu4;
        private bool _menkyushu5;
        private string _marumekata, _marumerukurai;

        // 🔹 Flag to skip DB updates during initialization
        private bool _isInitializing = true;
        #endregion

        #region Constructor
        public EnvEnvSonohokaModel()
        {
            // 🔹 Subscribe to property changed events
            PropertyChanged += EnvEnvSonohokaModel_PropertyChanged;
        }
        #endregion

        #region PropertyChanged Handler
        private async void EnvEnvSonohokaModel_PropertyChanged(object sender, PropertyChangedEventArgs e)
        {
            // 🔹 Skip updates during initialization
            if (_isInitializing)
                return;

            // 🔹 Skip system properties if necessary
            if (e.PropertyName == nameof(IsEdited) ||
                e.PropertyName == nameof(LastModified) ||
                e.PropertyName == nameof(Deleteable))
                return;

            try
            {
                var propertyInfo = GetType().GetProperty(e.PropertyName);
                if (propertyInfo != null)
                {
                    var value = propertyInfo.GetValue(this);

                    // 🔹 Call async DB update safely
                    await SetValue<EnvEnvSonohokaModel>(e.PropertyName, value);
                }
            }
            catch (Exception ex)
            {
                // 🔹 Handle any DB errors
                Console.WriteLine($"DB update failed for {e.PropertyName}: {ex.Message}");
            }
        }
        #endregion

        #region Initialization Control
        /// <summary>
        /// Call this after loading all properties to enable DB updates.
        /// </summary>
        public void EndInit()
        {
            _isInitializing = false;
        }
        #endregion

        #region Properties
        [Key]
        public long Id { get => _id; set => SetProperty(ref _id, value); }
        public string Title { get => _title; set => SetProperty(ref _title, value); }
        [Required]
        public string Spec { get => _spec; set => SetProperty(ref _spec, value); }

        public int Deleteable { get; set; }
        public int IsEdited { get; set; }
        public DateTime LastModified { get; set; } = DateTime.Now.AddYears(-1);

        public double Zumennoyomikomi { get => _zumennoyomikomi; set => SetProperty(ref _zumennoyomikomi, value); }
        public bool Nemakizai { get => _nemakizai; set => SetProperty(ref _nemakizai, value); }
        public bool Menkyushu1 { get => _menkyushu1; set => SetProperty(ref _menkyushu1, value); }
        public bool Menkyushu2 { get => _menkyushu2; set => SetProperty(ref _menkyushu2, value); }
        public bool Menkyushu3 { get => _menkyushu3; set => SetProperty(ref _menkyushu3, value); }
        public bool Menkyushu4 { get => _menkyushu4; set => SetProperty(ref _menkyushu4, value); }
        public bool Menkyushu5 { get => _menkyushu5; set => SetProperty(ref _menkyushu5, value); }
        public double Tate { get => _tate; set => SetProperty(ref _tate, value); }
        public double Yoko { get => _yoko; set => SetProperty(ref _yoko, value); }
        public string Kakozutonosaizu { get => _kakozutonosaizu; set => SetProperty(ref _kakozutonosaizu, value); }
        public double Kakozutonoshukushaku1 { get => _kakozutonoshukushaku1; set => SetProperty(ref _kakozutonoshukushaku1, value); }
        public double Kakozutonoshukushaku2 { get => _kakozutonoshukushaku2; set => SetProperty(ref _kakozutonoshukushaku2, value); }
        public string Surabuzutonosaizu { get => _surabuzutonosaizu; set => SetProperty(ref _surabuzutonosaizu, value); }
        public double Sepazutonoshukushaku1 { get => _sepazutonoshukushaku1; set => SetProperty(ref _sepazutonoshukushaku1, value); }
        public double Sepazutonoshukushaku2 { get => _sepazutonoshukushaku2; set => SetProperty(ref _sepazutonoshukushaku2, value); }
        public double Shosuketa { get => _shosuketa; set => SetProperty(ref _shosuketa, value); }
        public string Marumekata { get => _marumekata; set => SetProperty(ref _marumekata, value); }
        public string Marumerukurai { get => _marumerukurai; set => SetProperty(ref _marumerukurai, value); }
        #endregion

        #region DB Update Method
        /// <summary>
        /// Updates a specific property value in the database asynchronously.
        /// </summary>
        public async Task SetValue<potato>(string field, object value) where potato : class
        {
            var updateFields = new Dictionary<string, object>
            {
                { "IsEdited", 1 },
                { "LastModified", DateTime.Now },
                { field, value }
            };

            await DbHelper.UpdateDatabaseWhereAsync<potato>(
                updateFields,
                new Dictionary<string, object> { ["Id"] = Id } // Use current instance Id
            );
        }
        #endregion
    }
}
```

---

## **Step 2: Load Data and Initialize the Model**

```csharp
public EnvEnvSonohokaView(string title)
{
    InitializeComponent();

    Loaded += async (_, __) =>
    {
        TitleLabel.Content = title;

        var viewModel = new EnvViewModel<EnvEnvSonohokaModel>(title);

        // 🔹 Load data from DB
        var data = await viewModel.LoadDataFromDatabaseAsync<EnvEnvSonohokaModel>(
            x => x.Id == 1,
            title,
            "Spec",
            "temp_cad.db");

        if (data.Any())
        {
            var model = data.First();

            // 🔹 End initialization to enable auto DB updates
            model.EndInit();

            DataContext = model;
        }

        SubscribeToEvents();
    };
}
```

---

## **Step 3: How It Works**

| Step | Icon | Description                                                                                                                                       |
| ---- | ---- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | 🏗   | **Model created** – Properties are initially set while `_isInitializing = true`.                                                                  |
| 2    | ⏳    | **Load data from DB** – Properties set from database. No DB updates are triggered yet.                                                            |
| 3    | ✅    | **Call `EndInit()`** – `_isInitializing = false`, now property changes trigger DB updates.                                                        |
| 4    | ✏️   | **User edits a property via UI** – Property setter fires `SetProperty`, `PropertyChanged` is triggered, and `SetValue` asynchronously updates DB. |
| 5    | 💾   | **Database updated safely** – Exceptions are caught, and UI remains responsive.                                                                   |

---

## **Step 4: Benefits**

* UI is **fast and responsive** during app load.
* All subsequent changes **auto-update the DB** without explicit calls.
* No async calls in setters → prevents race conditions or freeze.
* Centralized DB update logic → maintainable and clean.

---

## ✅ **Next Improvements (Optional)**

* Batch updates to DB if multiple properties change at once.
* Add logging for DB updates.
* Make `EndInit()` optional via a constructor parameter for simple models.

---

# 🥔Yes — you can avoid repeating `EnvSonohokaModel` multiple times, but you can’t “pass” the class name dynamically without reflection unless you restructure your `Async` method.

Right now, `Async<EnvSonohokaModel>` explicitly requires the generic type at the call site.
If you want to only write `EnvSonohokaModel` **once** and have the handler automatically know its type, you can:

### **Option 1 – Make `Async` generic, but let the compiler infer `T`**

If your method signature looks like this:

```csharp
private async Task Async<T>(string propertyName, object value) { /* ... */ }
```

Then you can **call it with `this`** and let the compiler infer `T`:

```csharp
public EnvSonohokaModel()
{
    PropertyChanged += async (sender, e) =>
    {
        if (_isInitializing
            || new[] { nameof(IsEdited), nameof(LastModified), nameof(Deleteable) }.Contains(e.PropertyName)
            || GetType().GetProperty(e.PropertyName) is not { } prop)
            return;

        await Async(this, e.PropertyName, prop.GetValue(this)); // T inferred from `this`
    };
}
```

And change your method to:

```csharp
private async Task Async<T>(T model, string propertyName, object value)
{
    await TryPotatoAsync<T>(propertyName, value);
}
```

---

### **Option 2 – Make `Async` an instance (non-generic) method**

If you make `Async` a method **inside `EnvSonohokaModel`**, it already knows the type:

```csharp
private async Task Async(string propertyName, object value)
{
    await TryPotatoAsync<EnvSonohokaModel>(propertyName, value);
}
```

Then:

```csharp
public EnvSonohokaModel()
{
    PropertyChanged += async (sender, e) =>
    {
        if (_isInitializing
            || new[] { nameof(IsEdited), nameof(LastModified), nameof(Deleteable) }.Contains(e.PropertyName)
            || GetType().GetProperty(e.PropertyName) is not { } prop)
            return;

        await Async(e.PropertyName, prop.GetValue(this));
    };
}
```

✅ In both cases, you write `EnvSonohokaModel` **only once** in the method definition, not every time you call it.

---

If you want, I can **merge this with your original `TryPotatoAsync` so it becomes a one-liner** in the event handler with no generic typing at all.
That would make the constructor look super clean.


---
# 🥔Make that more concise by:

1. Extracting the **skip list** into a static `HashSet<string>` (faster and cleaner than `new[]...Contains`).
2. Using pattern matching to keep the property check inline.
3. Keeping it as a single-expression lambda.

Here’s the concise version:

```csharp
private static readonly HashSet<string> SkipProps = 
    new(nameof(IsEdited), nameof(LastModified), nameof(Deleteable));

public EnvSonohokaModel() => PropertyChanged += async (_, e) =>
{
    if (_isInitializing || SkipProps.Contains(e.PropertyName) 
        || GetType().GetProperty(e.PropertyName) is not { } prop) return;

    await Async(this, e.PropertyName, prop.GetValue(this));
};
```

### Why this is shorter & better:

* **`HashSet<string>`** instead of creating a new array every event.
* Replaces `(sender, e)` with `(_, e)` since `sender` is unused.
* Keeps everything in a compact inline event registration.

---

If you want it **even shorter**, you can inline everything into a single `if` with no `return`:

```csharp
public EnvSonohokaModel() => PropertyChanged += async (_, e) =>
    await (!( _isInitializing || SkipProps.Contains(e.PropertyName) 
              || GetType().GetProperty(e.PropertyName) is not { } prop )
           ? Async(this, e.PropertyName, prop.GetValue(this))
           : Task.CompletedTask);
```

That’s minimal, but readability suffers.

---

I’d recommend the **HashSet version** — it’s short, clear, and efficient.

Do you want me to also make `Async` **type-inferred** so you never need to write `this` or the type explicitly? That would make this one line even cleaner.

```csharp
using Fw.Helpers;
using Fw.StaticMenu.DynamicMenuItem.Models;
using System.ComponentModel;
using System.ComponentModel.DataAnnotations.Schema;
using System.Data;
using System.Globalization;
using System.Runtime.CompilerServices;
using System.Windows;
using System.Windows.Data;
using System.Windows.Input;

namespace Fw.StaticMenu.DynamicMenuItem.ViewModels
{
    // Converter class to adjust the height of a DataGrid based on the window's height
    public class HeightToMaxDataGridHeightConverter : IValueConverter
    {
        // Convert method to compute the height for the DataGrid
        public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
        {
            // Check if the input value is a valid double (window height)
            if (value is double windowHeight && parameter is double offset)
            {
                // Calculate the desired height by subtracting an offset from the window height
                double desiredHeight = windowHeight - offset;
                return Math.Max(desiredHeight, 0); // Ensure the height does not go below 0
            }
            return 500; // Default fallback value in case of invalid conversion
        }

        // ConvertBack is not implemented because this converter is one-way (does not support reverse conversion)
        public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
        {
            throw new NotImplementedException();
        }
    }

    // Base ViewModel class to implement the INotifyPropertyChanged interface for data binding
    public class BaseViewModel : INotifyPropertyChanged
    {
        // Event for notifying property changes
        public event PropertyChangedEventHandler PropertyChanged;

        // Notify the UI when a property has changed
        protected void OnPropertyChanged([CallerMemberName] string propertyName = null)
        {
            PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
        }

        // Set property and notify UI only if the value has changed
        protected bool SetProperty<T>(ref T field, T value, [CallerMemberName] string propertyName = null)
        {
            // Only update the property if the value is different from the current one
            if (!EqualityComparer<T>.Default.Equals(field, value))
            {
                field = value;
                OnPropertyChanged(propertyName); // Notify UI
                return true;
            }
return false; // Return false if value is the same
        }
        public async Task SetPotato<potato>(string f, object v) where potato : class => await DbHelper.UpdateDatabaseWhereAsync<potato>(new Dictionary<string, object> { { "IsEdited", 1 }, { "LastModified", DateTime.Now }, { f, v } }, new Dictionary<string, object> { ["Id"] = 1 });
        // Error message property with change notification
        private string _errorMessage = string.Empty;
        [NotMapped] // This property should not be mapped to the database
        public string ErrorMessage
        {
            get => _errorMessage;
            set
            {
                // Update error message and notify UI
                if (_errorMessage != value)
                {
                    _errorMessage = value;
                    OnPropertyChanged(nameof(ErrorMessage));
                }
            }
        }
        // Convert a nullable double to a string
        private string GetStringValue(double? value) => value?.ToString() ?? string.Empty;
        // Parse a string value into a nullable double
        private double? ParseStringValue(string value)
        {
            // Try to parse the string as a normal double
            if (double.TryParse(value, out var result))
            {
                return result;
            }
            // If parsing fails, try to evaluate it as a mathematical formula
            return EvaluateFormula(value);
        }
        public async Task Async<potato>(potato model, string propertyName, object value) where potato : class{try{await SetPotato<potato>(propertyName, value);}catch (Exception ex){Console.WriteLine($"DB update failed for {propertyName}: {ex.Message}");}}
        // Evaluate a string as a formula using DataTable.Compute
        private double? EvaluateFormula(string value)
        {
            try
            {
                // Use DataTable.Compute to evaluate basic math expressions (like "2+2")
                var result = new DataTable().Compute(value, null);

                // Check if the result is numeric
                if (result is double || result is int)
                {
                    return Convert.ToDouble(result);
                }
                else
                {
                    return null; // Return null if the result is not a valid number
                }
            }
            catch
            {
                return null; // Return null if the formula is invalid or an exception occurs
            }
        }


        // Helper method to set a string property for a nullable double and invoke property change notification
        private void SetPropertyDoubleString(ref string backingField, double? value, Action<string> onPropertyChanged)
        {
            backingField = GetStringValue(value); // Convert nullable double to string
            onPropertyChanged?.Invoke(string.Empty); // Clear error message on value change
        }

        // Helper method to get a nullable double from a string property
        private double? GetPropertyDoubleString(string backingField, Action<string> onPropertyChanged)
        {
            //onPropertyChanged?.Invoke(string.Empty); // Clear error message
            return ParseStringValue(backingField); // Parse string to nullable double
        }

        // Generalized getter for text-based properties
        public string GetTextProperty(ref string field, string propertyName)
        {
            return field ?? string.Empty; // Return field value, or empty if null
        }

        // Generalized setter for text-based properties with validation
        public void SetTextProperty(ref string field, string value, string propertyName)
        {
            if (field != value)
            {
                field = value;
                OnPropertyChanged(propertyName); // Notify UI of property change
                // Validate the input and set the error message if invalid
                //ErrorMessage = ParseStringValue(value) == null ? "ERROR" : string.Empty;
                OnPropertyChanged(propertyName.Replace("Text", "")); // Notify change without "Text" suffix
            }
        }

        // Getter for double-based properties
        public double? GetDoubleProperty(ref string field, string propertyName)
        {
            return GetPropertyDoubleString(field, (s) => OnPropertyChanged(propertyName)); // Return nullable double
        }

        // Setter for double-based properties with validation
        public void SetDoubleProperty(ref string field, double? value, string propertyName)
        {
            SetPropertyDoubleString(ref field, value, (s) => OnPropertyChanged(propertyName)); // Set value and notify
        }
    }

    // RelayCommand class for implementing ICommand interface in MVVM pattern
    public class RelayCommand : ICommand
    {
        private readonly Action<object> _execute;
        private readonly Func<object, bool> _canExecute;

        // Constructor to initialize command behavior
        public RelayCommand(Action<object> execute, Func<object, bool> canExecute = null)
        {
            _execute = execute ?? throw new ArgumentNullException(nameof(execute)); // Ensure execute is not null
            _canExecute = canExecute;
        }

        // Determines whether the command can execute based on the provided parameter
        public bool CanExecute(object parameter) => _canExecute?.Invoke(parameter) ?? true;

        // Executes the command
        public void Execute(object parameter) => _execute(parameter);

        // Event to notify when CanExecuteChanged occurs
        public event EventHandler CanExecuteChanged
        {
            add => CommandManager.RequerySuggested += value;
            remove => CommandManager.RequerySuggested -= value;
        }

        // Method to manually trigger CanExecuteChanged if necessary
        public void RaiseCanExecuteChanged() => CommandManager.InvalidateRequerySuggested();
    }

    /// <summary>
    /// Converts a boolean value to a Visibility value for UI elements
    /// </summary>
    public class BooleanToVisibilityConverter : IValueConverter
    {
        // Converts boolean to Visibility (true -> Visible, false -> Collapsed)
        public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
        {
            return value is bool boolValue && boolValue ? Visibility.Visible : Visibility.Collapsed;
        }

        // Converts Visibility back to boolean (Visible -> true, Collapsed -> false)
        public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
        {
            return value is Visibility visibility && visibility == Visibility.Visible;
        }
    }

    public class ResourceComparisonConverter : IValueConverter
    {
        public object Convert(object value, Type targetType, object parameter, System.Globalization.CultureInfo culture)
        {
            if (parameter is FrameworkElement element)
            {
                // Access the local resource from the provided FrameworkElement
                var resourceValues = element.TryFindResource("specialBindingProperty") as IEnumerable<string>;
                var comboValue = value as string;

                if (resourceValues != null && !string.IsNullOrEmpty(comboValue))
                {
                    // Check if any value in the resource matches the comboValue
                    return resourceValues.Contains(comboValue);
                }
            }

            return false; // Fallback to false if parameter or resource is unavailable
        }

        public object ConvertBack(object value, Type targetType, object parameter, System.Globalization.CultureInfo culture)
        {
            throw new NotImplementedException();
        }
    }

    public class ComboBoxItemModel
    {
        public string DisplayText { get; set; }
        public string ActualValue { get; set; }
    }
}

```
```csharp
using Fw.Helpers;
using Fw.Models;
using Fw.StaticMenu.DynamicMenuItem.ViewModels;
using System.ComponentModel;
using System.ComponentModel.DataAnnotations;
using System.Windows;

namespace Fw.StaticMenu.DynamicMenuItem.Models
{
    public class EnvSonohokaModel : BaseViewModel, IHasId
    {
        private long _id;
        private string _title;
        private string _spec;
        private double _zumennoyomikomi, _tate, _yoko, _shosuketa;
        private string _kakozutonosaizu, _surabuzutonosaizu;
        private double _kakozutonoshukushaku1, _kakozutonoshukushaku2;
        private double _sepazutonoshukushaku1, _sepazutonoshukushaku2;
        private bool _nemakizai;
        private bool _menkyushu1;
        private bool _menkyushu2;
        private bool _menkyushu3;
        private bool _menkyushu4;
        private bool _menkyushu5;
        private string _marumekata, _marumerukurai;
        private bool _isInitializing = true;

        [Key]
        public long Id { get => _id; set => SetProperty(ref _id, value); }
        public string Title { get => _title; set => SetProperty(ref _title, value); }
        [Required]
        public string Spec { get => _spec; set => SetProperty(ref _spec, value); }

        public int Deleteable { get; set; }
        public int IsEdited { get; set; }
        public DateTime LastModified { get; set; } = DateTime.Now.AddYears(-1);

        public double Zumennoyomikomi { get => _zumennoyomikomi; set => SetProperty(ref _zumennoyomikomi, value); }
        public bool Nemakizai { get => _nemakizai; set => SetProperty(ref _nemakizai, value); }
        public bool Menkyushu1 { get => _menkyushu1; set => SetProperty(ref _menkyushu1, value); }
        public bool Menkyushu2 { get => _menkyushu2; set => SetProperty(ref _menkyushu2, value); }
        public bool Menkyushu3 { get => _menkyushu3; set => SetProperty(ref _menkyushu3, value); }
        public bool Menkyushu4 { get => _menkyushu4; set => SetProperty(ref _menkyushu4, value); }
        public bool Menkyushu5 { get => _menkyushu5; set => SetProperty(ref _menkyushu5, value); }
        public double Tate { get => _tate; set => SetProperty(ref _tate, value); }
        public double Yoko { get => _yoko; set => SetProperty(ref _yoko, value); }
        public string Kakozutonosaizu { get => _kakozutonosaizu; set => SetProperty(ref _kakozutonosaizu, value); }
        public double Kakozutonoshukushaku1 { get => _kakozutonoshukushaku1; set => SetProperty(ref _kakozutonoshukushaku1, value); }
        public double Kakozutonoshukushaku2 { get => _kakozutonoshukushaku2; set => SetProperty(ref _kakozutonoshukushaku2, value); }
        public string Surabuzutonosaizu { get => _surabuzutonosaizu; set => SetProperty(ref _surabuzutonosaizu, value); }
        public double Sepazutonoshukushaku1 { get => _sepazutonoshukushaku1; set => SetProperty(ref _sepazutonoshukushaku1, value); }
        public double Sepazutonoshukushaku2 { get => _sepazutonoshukushaku2; set => SetProperty(ref _sepazutonoshukushaku2, value); }
        public double Shosuketa { get => _shosuketa; set => SetProperty(ref _shosuketa, value); }
        public string Marumekata { get => _marumekata; set => SetProperty(ref _marumekata, value); }
        public string Marumerukurai { get => _marumerukurai; set => SetProperty(ref _marumerukurai, value); }
        public void EndInit() => _isInitializing = false;
        public EnvSonohokaModel() => PropertyChanged += async (_, e) => await (!(_isInitializing || new[] { nameof(IsEdited), nameof(LastModified), nameof(Deleteable) }.Contains(e.PropertyName) || GetType().GetProperty(e.PropertyName) is not { } prop)? Async(this, e.PropertyName, prop.GetValue(this)): Task.CompletedTask);
    }
}

```

---

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/be230b71-392c-409f-af89-cc61db06214f" />
