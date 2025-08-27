This tutorial will explain how to automatically save changes to your database whenever a property of a model changes, **without having to manually hook events in each derived model**.

We'll break it down carefully.

---

## **Step 1: Understanding the Goal**

We want to:

1. Derive all models from `BaseModel`.
2. Whenever a property in the model changes (and it’s a “data” property, not metadata like `IsEdited` or `LastModified`):

   * Trigger the database update automatically.
   * Keep UI bindings working two-way.
3. Avoid writing repetitive code in every model constructor.

---

## **Step 2: BaseModel Setup**

Here’s the professional setup for `BaseModel`:

```csharp
public abstract class BaseModel : BaseViewModel, IHasId
{
    protected bool _isInitializing = true;
    protected long _id;
    private string _title;
    private string _spec;
    private int _deleteable;

    [Key]
    public long Id { get => _id; set => SetProperty(ref _id, value); }
    public string Title { get => _title; set => SetProperty(ref _title, value); }
    [Required]
    public string Spec { get => _spec; set => SetProperty(ref _spec, value); }
    public int Deleteable { get => _deleteable; set => SetProperty(ref _deleteable, value); }

    public int IsEdited { get; set; }
    public DateTime LastModified { get; set; } = DateTime.Now.AddYears(-1);

    public void EndInit() => _isInitializing = false;

    protected BaseModel()
    {
        // Step 2a: Automatically subscribe to PropertyChanged
        PropertyChanged += BaseModel_PropertyChanged;
    }

    private async void BaseModel_PropertyChanged(object sender, System.ComponentModel.PropertyChangedEventArgs e)
    {
        if (_isInitializing) return; // skip during initialization
        if (new[] { nameof(IsEdited), nameof(LastModified), nameof(Deleteable) }.Contains(e.PropertyName))
            return;

        var prop = GetType().GetProperty(e.PropertyName);
        if (prop == null) return;

        // Call Async<T> method to update database
        var method = typeof(BaseModel)
            .GetMethod(nameof(Async), System.Reflection.BindingFlags.Instance | System.Reflection.BindingFlags.NonPublic);

        if (method != null)
        {
            var generic = method.MakeGenericMethod(GetType());
            await (Task)generic.Invoke(this, new object[] { this, e.PropertyName, prop.GetValue(this), _id });
        }
    }

    // Step 2b: Async method to update database
    protected async Task Async<T>(T model, string propertyName, object value, long id) where T : BaseModel
    {
        try
        {
            await SetPotato<T>(propertyName, value, id);
        }
        catch (Exception ex)
        {
            Console.WriteLine($"DB update failed for {propertyName}: {ex.Message}");
        }
    }

    // Step 2c: Generic method to update the database
    public async Task SetPotato<T>(string f, object v, long id) where T : class
    {
        await DbHelper.UpdateDatabaseWhereAsync<T>(
            new Dictionary<string, object> { { "IsEdited", 1 }, { "LastModified", DateTime.Now }, { f, v } },
            new Dictionary<string, object> { ["Id"] = id }
        );
    }
}
```

---

## **Step 3: Derived Model**

With `BaseModel` set up, your derived models require **zero extra code** to enable auto-save.

Example for `EnvPaipusapotoModel`:

```csharp
public class EnvPaipusapotoModel : BaseModel
{
    private string _dim1, _dim2;
    public string Space { get; set; }

    public double? Dim1
    {
        get => GetDoubleProperty(ref _dim1, nameof(Dim1));
        set => SetDoubleProperty(ref _dim1, value, nameof(Dim1));
    }

    public string Dim1Text
    {
        get => GetTextProperty(ref _dim1, nameof(Dim1Text));
        set => SetTextProperty(ref _dim1, value, nameof(Dim1Text));
    }

    public double? Dim2
    {
        get => GetDoubleProperty(ref _dim2, nameof(Dim2));
        set => SetDoubleProperty(ref _dim2, value, nameof(Dim2));
    }

    public string Dim2Text
    {
        get => GetTextProperty(ref _dim2, nameof(Dim2Text));
        set => SetTextProperty(ref _dim2, value, nameof(Dim2Text));
    }

    // ✅ Nothing extra needed
    public EnvPaipusapotoModel() { }
}
```

Notice we **don’t write `PropertyChanged` subscription here**. BaseModel handles it.

---

## **Step 4: Setting up Two-Way Binding in WPF**

Suppose you have a `TextBox` in your `Canvas`:

```csharp
TextBox Dim1TextBox = new TextBox();
var binding = new Binding("Dim1Text")
{
    Mode = BindingMode.TwoWay,
    UpdateSourceTrigger = UpdateSourceTrigger.PropertyChanged
};
Dim1TextBox.SetBinding(TextBox.TextProperty, binding);
Dim1TextBox.DataContext = selectedItem; // bind to currently selected row
```

* **`Mode = TwoWay`** ensures changes in TextBox go to model.
* **`UpdateSourceTrigger = PropertyChanged`** ensures changes update immediately, not only on LostFocus.
* Once the property changes, `BaseModel` automatically triggers database update.

---

## **Step 5: Loading Data and Initializing**

```csharp
var data = await TableControl.LoadDataToTable();
foreach (EnvPaipusapotoModel item in data)
{
    item.EndInit(); // mark initialization complete so PropertyChanged triggers database update
}
```

* `_isInitializing = true` during load prevents auto-save from firing.
* After `EndInit()`, any change will trigger database update automatically.

---

## **Step 6: Summary**

1. **BaseModel** handles PropertyChanged subscription and auto-save.
2. **Derived models** only define properties.
3. **Two-way binding** in XAML or dynamically ensures UI and model stay in sync.
4. Database is automatically updated via `Async<T>` and `SetPotato<T>`.
5. No repeated code or hidden calls in derived models.

---

✅ **Result**: Any change in a bound property (like `Dim1Text` in `EnvPaipusapotoModel`) updates the database immediately **without extra code** in the derived model.

---

# Let’s walk through **step by step how data actually gets updated** 

## **Step 1: User changes a value in the UI**

Example: User edits the `Dim1TextBox` in your WPF `Canvas`.

```csharp
Dim1TextBox.Text = "123"; // User types a new value
```

* The TextBox is **bound to `Dim1Text` property** of the selected model:

```csharp
Dim1TextBox.SetBinding(TextBox.TextProperty, new Binding("Dim1Text") 
{
    Mode = BindingMode.TwoWay,
    UpdateSourceTrigger = UpdateSourceTrigger.PropertyChanged
});
```

* `TwoWay` binding ensures that when `Text` changes, the property `Dim1Text` is updated immediately.

---

## **Step 2: Property setter triggers `SetTextProperty`**

In `EnvPaipusapotoModel`:

```csharp
public string Dim1Text
{
    get => GetTextProperty(ref _dim1, nameof(Dim1Text));
    set => SetTextProperty(ref _dim1, value, nameof(Dim1Text));
}
```

`SetTextProperty`:

```csharp
public void SetTextProperty(ref string field, string value, string propertyName)
{
    if (field != value)
    {
        field = value;
        OnPropertyChanged(propertyName); 
        OnPropertyChanged(propertyName.Replace("Text", "")); // Optional: triggers Dim1 update
    }
}
```

* `field` is updated with the new value.
* `OnPropertyChanged` is called, which **triggers PropertyChanged events**.

---

## **Step 3: `BaseModel.PropertyChanged` is triggered**

`BaseModel` constructor automatically subscribes:

```csharp
protected BaseModel()
{
    PropertyChanged += BaseModel_PropertyChanged;
}
```

`BaseModel_PropertyChanged`:

```csharp
private async void BaseModel_PropertyChanged(object sender, PropertyChangedEventArgs e)
{
    if (_isInitializing) return;
    if (new[] { nameof(IsEdited), nameof(LastModified), nameof(Deleteable) }.Contains(e.PropertyName))
        return;

    var prop = GetType().GetProperty(e.PropertyName);
    if (prop == null) return;

    // Call Async<T> dynamically
    var method = typeof(BaseModel).GetMethod(nameof(Async),
        BindingFlags.Instance | BindingFlags.NonPublic);

    if (method != null)
    {
        var generic = method.MakeGenericMethod(GetType());
        await (Task)generic.Invoke(this, new object[] { this, e.PropertyName, prop.GetValue(this), _id });
    }
}
```

* `_isInitializing` prevents firing during load.
* Metadata properties like `IsEdited` are ignored.
* Retrieves property info of the changed property.
* Dynamically calls `Async<T>`.

---

## **Step 4: `Async<T>` calls `SetPotato<T>`**

```csharp
protected async Task Async<T>(T model, string propertyName, object value, long id) where T : BaseModel
{
    try
    {
        await SetPotato<T>(propertyName, value, id);
    }
    catch (Exception ex)
    {
        Console.WriteLine($"DB update failed for {propertyName}: {ex.Message}");
    }
}
```

* `T` is the **concrete model type**, e.g., `EnvPaipusapotoModel`.
* Passes property name, value, and model ID to `SetPotato<T>`.

---

## **Step 5: `SetPotato<T>` updates the database**

```csharp
public async Task SetPotato<T>(string f, object v, long id) where T : class
{
    await DbHelper.UpdateDatabaseWhereAsync<T>(
        new Dictionary<string, object> 
        { 
            { "IsEdited", 1 }, 
            { "LastModified", DateTime.Now }, 
            { f, v } 
        },
        new Dictionary<string, object> { ["Id"] = id }
    );
}
```

* Creates a dictionary of **updated values**, including `IsEdited` and `LastModified`.
* Uses `DbHelper.UpdateDatabaseWhereAsync<T>` to persist changes.

---

## **Step 6: `DbHelper.UpdateDatabaseWhereAsync<T>` saves changes**

```csharp
public static async Task UpdateDatabaseWhereAsync<T>(
    Dictionary<string, object> updatedValues,
    Dictionary<string, object> conditions
) where T : class
{
    using var dbContext = CreateDbContext();
    var matchedEntities = GetMatchedEntities<T>(dbContext, conditions);
    ApplyUpdatedValues(matchedEntities, updatedValues);
    await dbContext.SaveChangesAsync();
}
```

* `GetMatchedEntities<T>`: finds the record(s) in the DB matching `Id`.
* `ApplyUpdatedValues`: writes new values to the matched entities.
* `SaveChangesAsync()`: commits changes to the database.

---

## **Step 7: Data flow summary**

```
[User types in TextBox] 
        ↓
[TextBox updates Dim1Text via TwoWay Binding]
        ↓
[SetTextProperty updates backing field and calls OnPropertyChanged]
        ↓
[BaseModel_PropertyChanged triggers Async<T>]
        ↓
[SetPotato<T> prepares update dictionary]
        ↓
[DbHelper.UpdateDatabaseWhereAsync<T> updates the DB]
        ↓
[Database record is now updated immediately]
```

---

## ✅ **Key Points**

1. **No extra code in derived models**. Only define properties.
2. **Automatic DB updates** triggered via `PropertyChanged`.
3. **TwoWay binding ensures UI → Model → DB**.
4. **\_isInitializing** prevents updates during initial loading.
5. Async call ensures UI thread isn’t blocked.

---
