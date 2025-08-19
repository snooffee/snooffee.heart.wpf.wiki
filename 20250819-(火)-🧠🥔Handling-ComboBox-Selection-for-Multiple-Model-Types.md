## Background

You previously had a `ComboBox` bound to either `EnvObikiModel` or `EnvKoukanModel` items. Selection handling assumed only **one model type**, like this:

```csharp
if (ModelType == "EnvObikiModel")
{
    var model = comboBox.SelectedItem as EnvObikiModel;
    double length = model.Dim3 ?? 0;
}
else
{
    var model = comboBox.SelectedItem as EnvKoukanModel;
    double length = model.Dim3 ?? 0;
}
```

This worked fine when **only one type of item was in the ComboBox**.

### Limitations

1. You cannot mix `EnvObikiModel` and `EnvKoukanModel` in the same ComboBox.
2. Adding `AppDbConfig.EnvObikiModelIsChecked` logic (to include both types) breaks the old selection code.
3. Each `if` branch duplicates logic for updating beams, labels, and the UI.

---

## New Requirement

* You want to **conditionally include both model types** in the same ComboBox.
* The ComboBox could now contain a mix of `EnvObikiModel` and `EnvKoukanModel`.
* Selection logic must **dynamically handle either type**.

---

# Step 1: Populate the ComboBox with multiple types

### Old approach

```csharp
if (ModelType == "EnvObikiModel")
    PopulateComboBox<EnvObikiModel>(...);
else
    PopulateComboBox<EnvKoukanModel>(...);
```

### Problem

* Only **one type** is ever added.
* Cannot combine both model lists when `AppDbConfig.EnvObikiModelIsChecked` is true.

### New approach

1. Collect all items in a **single list** (`combinedItems`).
2. Add the user-defined length **once**.
3. Add items from both models conditionally.

```csharp
var combinedItems = new List<object>();

// Add user-defined sangiLength item once
if (sangiLength > 0)
    TryAddSangiItem(combinedItems, sangiLength, availableWidth, factor, gap);

// Add EnvObikiModel items
combinedItems.AddRange(GetComboBoxItems<EnvObikiModel>(GetFilteredDataListObiki(), selectedItemWidth, gap));

// Conditionally add EnvKoukanModel items
if (AppDbConfig.EnvObikiModelIsChecked)
    combinedItems.AddRange(GetComboBoxItems<EnvKoukanModel>(GetFilteredDataListKoukan(), selectedItemWidth, gap));

lengthComboBox.ItemsSource = combinedItems;
```

**Key Improvements**

* Single list contains **all selectable items**.
* User-defined length is added **once**.
* Logic is clean and avoids overwriting `ItemsSource`.

---

# Step 2: Handle Selection for multiple types

### Old method

```csharp
if (ModelType == "EnvObikiModel")
{
    var model = comboBox.SelectedItem as EnvObikiModel;
    double selectedLength = model.Dim3 ?? 0;
}
else
{
    var model = comboBox.SelectedItem as EnvKoukanModel;
    double selectedLength = model.Dim3 ?? 0;
}
```

### Limitations

* Only works if the ComboBox contains **one model type**.
* Adding mixed items would break this code.

### New method

```csharp
var selectedItem = comboBox.SelectedItem;

var dim3Prop = selectedItem.GetType().GetProperty("Dim3");
var titleProp = selectedItem.GetType().GetProperty("Title");

double selectedLength = (double)(dim3Prop.GetValue(selectedItem) ?? 0);
string label = (string)(titleProp.GetValue(selectedItem) ?? "");
```

**Advantages**

* Works for **any model type** that has `Dim3` and `Title`.
* No branching needed.
* Handles mixed ComboBox items dynamically.

---

# Step 3: Update the Beam

This part is identical in both old and new methods, but now it’s **shared**:

```csharp
if (selectedLength > 0)
{
    double newWidth = selectedLength * BeamHelper.Factor * 1000;

    var beams = GetBeamsAtTop(myTop);
    var newX = await ReserveSpaceForBeamResize(beams, BeamHelper.selectedBeam, newWidth);

    UpdateBeamWidth(BeamHelper.selectedBeam, selectedLength, newWidth);
    UpdateBeamLabel(selectedLength, label);

    beamCanvas.UpdateLayout();
    Dispatcher.Invoke(() => { }, DispatcherPriority.Render);

    await BeamHelper.RemovePreviousUIElements(beamCanvas);

    await UpdateBeamToDBAsync?.Invoke(this, null, BeamHelper.selectedBeam, newWidth, selectedLength, label, newX);

    ReCreateBeams?.Invoke(sender, e);
}
```

* No duplication needed for each model type.
* Works regardless of whether the item is Obiki or Koukan.

---

# Step 4: Comparison Table

| Feature             | Old Method                                 | New Method                                                          |
| ------------------- | ------------------------------------------ | ------------------------------------------------------------------- |
| ComboBox items      | Only one model type (`ModelType`)          | Both model types conditionally (`EnvObikiModel` + `EnvKoukanModel`) |
| User-defined length | Added inside each type branch → duplicates | Added **once** at top                                               |
| Selection handling  | Requires `if (ModelType == ...)` branches  | Works dynamically for any type using reflection                     |
| Code duplication    | High                                       | Low                                                                 |
| Scalability         | Hard to extend                             | Easy: add new model types by updating `GetComboBoxItems`            |

---

# Step 5: Optional Improvement

* Instead of reflection, you can define an interface:

```csharp
public interface IBeamModel
{
    double Dim3 { get; set; }
    string Title { get; set; }
}
```

* Make `EnvObikiModel` and `EnvKoukanModel` implement `IBeamModel`.
* Then you can **strongly type `selectedItem`**:

```csharp
var model = comboBox.SelectedItem as IBeamModel;
double selectedLength = model.Dim3;
string label = model.Title;
```

* No reflection → **faster and safer**.

---

# ✅ Summary

**Old Method Limitations**

* One type per ComboBox
* Duplicated `TryAddSangiItem`
* `LengthComboBox_SelectionChanged` required branching
* Hard to extend to more types

**New Method Advantages**

* Single ComboBox holds **multiple types**
* User-defined item added **once**
* Selection handled dynamically for any model type
* Simplifies code, reduces duplication, improves maintainability
* Can be extended to additional model types easily

---

### 1️⃣ `if (!(sender is ComboBox comboBox)) return;`

**Explanation:**

* `sender` is the object that raised the event. In your case, it should be the `ComboBox` where the selection changed.
* `sender` is of type `object`, so you **cannot use ComboBox members directly** without casting.
* `sender is ComboBox comboBox` does two things at once:

  1. Checks if `sender` **is actually a ComboBox**.
  2. If true, declares a **new local variable `comboBox`** of type `ComboBox` pointing to it.
* The `!` negates it, so:

  * If `sender` is **not a ComboBox**, exit the method with `return`.

**Why important:**

* Prevents runtime exceptions if the event is accidentally wired to another control.

**Equivalent long version:**

```csharp
ComboBox comboBox = sender as ComboBox;
if (comboBox == null)
    return;
```

---

### 2️⃣ `if (!(comboBox.SelectedItem is object selectedItem)) return; // can be Obiki or Koukan`

**Explanation:**

* `comboBox.SelectedItem` is the **currently selected item** in the ComboBox.

* This line checks two things:

  1. Whether `SelectedItem` is **not null**.
  2. Declares a **local variable `selectedItem` of type `object`**.

* `is object selectedItem` is a C# **pattern matching trick** that assigns the value to a variable if it is not null.

* The `!` negates it, so if `SelectedItem` is `null`, the method exits.

**Why important:**

* Your ComboBox may have **no selection** (e.g., user clears it).
* Without this check, `selectedItem` would be `null` and subsequent code like `selectedItem.GetType()` would throw a `NullReferenceException`.
* The comment “can be Obiki or Koukan” indicates this line **doesn’t care about the type yet** — it will be handled dynamically later.

**Equivalent long version:**

```csharp
var selectedItem = comboBox.SelectedItem;
if (selectedItem == null)
    return;
```

---

### 3️⃣ `if (selectedItem == null) return;`

* This may seem redundant, but it’s **extra safety**.
* Sometimes `is object selectedItem` can succeed even if `SelectedItem` is an unexpected type that ends up being null internally (rare, but defensive programming).
* Ensures that every subsequent operation on `selectedItem` is **safe**.

---

### ✅ Summary of all three

| Line                                                           | Purpose                                              | Defensive benefit                                   |
| -------------------------------------------------------------- | ---------------------------------------------------- | --------------------------------------------------- |
| `if (!(sender is ComboBox comboBox)) return;`                  | Ensure the event came from a ComboBox                | Avoid invalid cast exceptions                       |
| `if (!(comboBox.SelectedItem is object selectedItem)) return;` | Ensure there is a selected item and declare variable | Avoid null reference when reading `Dim3` or `Title` |
| `if (selectedItem == null) return;`                            | Extra null safety                                    | Redundant in most cases but very safe               |

---

### Why use pattern matching `is` instead of `as`?

* `is ComboBox comboBox` declares and initializes in **one step**.
* Safer than `as ComboBox` because `as` will assign `null` silently.
* Works great in **modern C# 7+** and reduces boilerplate code.

---

# 🥔The Code
```csharp

private async Task CreateLengthComboBox(Point mousePosition)
{
    try
    {
        CleanupPreviousComboBox();
        InitializeComboBox(mousePosition);

        double sangiData = await GetSangiLengthAsync();
        if(ModelType == "EnvObikiModel")
        {
            await viewModelObiki.LoadDataFromDataBaseToDataListAsync();
            if(AppDbConfig.EnvObikiModelIsChecked)
                await viewModelKoukan.LoadDataFromDataBaseToDataListAsync();
        }
        else
        {
            await viewModelKoukan.LoadDataFromDataBaseToDataListAsync();
        }  
        SetComboBoxItems(sangiData);
        BeamHelper._beamCanvas.Children.Add(lengthComboBox);
    }
    catch (Exception ex)
    {
        HandleComboBoxError(ex);
    }
}

private void InitializeComboBox(Point position)
{
    lengthComboBox = new ComboBox
    {
        Width = 60,
        Height = 30,
        DisplayMemberPath = "Title"
    };

    Canvas.SetLeft(lengthComboBox, position.X + 5);
    Canvas.SetTop(lengthComboBox, position.Y - 50);
    lengthComboBox.SelectionChanged -= async (s, e) => await LengthComboBox_SelectionChanged(s, e);
    lengthComboBox.SelectionChanged += async (s, e) => await LengthComboBox_SelectionChanged(s, e);
}

private async Task LengthComboBox_SelectionChanged(object sender, SelectionChangedEventArgs e)
{
    try
    {
        if (!(sender is ComboBox comboBox)) return;
        if (!(comboBox.SelectedItem is object selectedItem)) return;
        if (selectedItem == null) return;

        // Disable interaction temporarily
        DisableCanvasInteraction();

        // Use reflection to read Dim3 and Title (works for both model types)
        var dim3Prop = selectedItem.GetType().GetProperty("Dim3");
        var titleProp = selectedItem.GetType().GetProperty("Title");

        if (dim3Prop == null || titleProp == null) return;

        double selectedLength = (double)(dim3Prop.GetValue(selectedItem) ?? 0);
        string label = (string)(titleProp.GetValue(selectedItem) ?? "");

        if (selectedLength > 0)
        {
            double newWidth = selectedLength * BeamHelper.Factor * 1000;

            var beams = GetBeamsAtTop(myTop);
            var newX = await ReserveSpaceForBeamResize(beams, BeamHelper.selectedBeam, newWidth);

            UpdateBeamWidth(BeamHelper.selectedBeam, selectedLength, newWidth);
            UpdateBeamLabel(selectedLength, label);

            // Force the UI to refresh immediately
            beamCanvas.UpdateLayout();
            Dispatcher.Invoke(() => { }, DispatcherPriority.Render);

            await BeamHelper.RemovePreviousUIElements(beamCanvas);

            await UpdateBeamToDBAsync?.Invoke(this, null, BeamHelper.selectedBeam, newWidth, selectedLength, label, newX);

            ReCreateBeams?.Invoke(sender, e);
        }
    }
    catch (Exception ex)
    {
        Debug.WriteLine($"Error updating JSON file: {ex.Message}");
    }
    finally
    {
        // Re-enable interaction after operation is complete
        EnableCanvasInteraction();
    }
}


private void SetComboBoxItems(double sangiLength)
{
    sangiLength /= 1000; // convert to meters

    try
    {
        // Ensure selectedBeam exists
        if (BeamHelper.selectedBeam == null)
        {
            Console.WriteLine("[Warning] No selected beam found. ComboBox will not be populated.");
            return;
        }

        // Get key parameters
        var (availableWidth, gap, factor, selectedItemWidth, myTop) = CalculateBeamLayoutParameters(sangiLength);

        // Collect items from one or both model types
        var combinedItems = new List<object>();

        if (ModelType == "EnvObikiModel")
        {
            combinedItems.AddRange(GetComboBoxItems<EnvObikiModel>(GetFilteredDataListObiki(), sangiLength, selectedItemWidth, availableWidth, factor, gap));

            if (AppDbConfig.EnvObikiModelIsChecked)
            {
                combinedItems.AddRange(GetComboBoxItems<EnvKoukanModel>(GetFilteredDataListKoukan(), 0, selectedItemWidth, availableWidth, factor, gap));
            }
        }
        else
        {
            combinedItems.AddRange(GetComboBoxItems<EnvKoukanModel>(GetFilteredDataListKoukan(), sangiLength, selectedItemWidth, availableWidth, factor, gap));
        }

        // Set ComboBox source once
        lengthComboBox.ItemsSource = combinedItems;
    }
    catch (Exception ex)
    {
        Console.WriteLine($"[Error] Failed to populate ComboBox items: {ex.Message}");
    }
}

private List<T> GetComboBoxItems<T>(IEnumerable<T> sourceItems, double sangiLength, double selectedItemWidth, double availableWidth, double factor, double gap)
    where T : class, new()
{
    var items = new List<T>();

    if (sangiLength > 0)
        TryAddSangiItem(items, sangiLength, availableWidth, factor, gap);

    double roundedUp = Math.Ceiling(selectedItemWidth + gap);

    var filteredItems = sourceItems
        .Where(item =>
        {
            var dim3Prop = typeof(T).GetProperty("Dim3");
            if (dim3Prop == null) return false;

            double dim3Value = (double)(dim3Prop.GetValue(item) ?? 0);
            return dim3Value > 0 && dim3Value <= roundedUp;
        })
        .ToList();

    // Scale Dim3 to meters
    foreach (var item in filteredItems)
    {
        var dim3Prop = typeof(T).GetProperty("Dim3");
        if (dim3Prop != null)
        {
            double value = (double)(dim3Prop.GetValue(item) ?? 0);
            dim3Prop.SetValue(item, value / 1000);
        }
    }

    items.AddRange(filteredItems);
    return items;
}
```