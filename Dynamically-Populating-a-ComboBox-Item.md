## 🎯 **Dynamically Populating a ComboBox with Conditional First Item and Filtering Criteria in WPF**

How to dynamically populate a **ComboBox** in a **WPF application**, using data loaded asynchronously from a database, with an additional condition to add the first item based on a specific model property (`Dim3`). We will also ensure that only items that meet certain criteria (i.e., `Dim3` being less than a maximum value) are displayed in the ComboBox. This will be explained **line by line** with **thorough details**, and each part of the process will be accompanied by **icons** for a more visual experience.


### 📝 **1. Initial Setup: Clean Up Previous ComboBox**

First, we need to ensure that any previous ComboBox is removed from the canvas before creating a new one. This is important because it prevents UI clutter and ensures we’re only working with one ComboBox at a time.

```csharp
// Clean up previous ComboBox instance if it exists
if (lengthComboBox != null)
{
    BeamHelper._beamCanvas.Children.Remove(lengthComboBox);  // Remove it from the canvas
    lengthComboBox = null;  // Clear the reference
}
```

Here, we:
- Check if `lengthComboBox` already exists.
- If it does, we remove it from the `BeamHelper._beamCanvas` and clear the reference by setting `lengthComboBox = null`.

---

### 📦 **2. Create a New ComboBox**

Next, we create a new `ComboBox` instance, set its width and height, and position it based on the `mousePosition`.

```csharp
// Create a new ComboBox and position it
lengthComboBox = new ComboBox
{
    Width = 60,
    Height = 30
};
Canvas.SetLeft(lengthComboBox, mousePosition.X + 5);  // Position horizontally
Canvas.SetTop(lengthComboBox, mousePosition.Y - 50);  // Position vertically
```

Here:
- We define the dimensions of the `ComboBox` (60px width, 30px height).
- The position of the ComboBox is set based on the current `mousePosition`, adjusting its position a bit for better visual alignment.

---

### 🔄 **3. Load Data Asynchronously**

Now, we load the necessary data asynchronously from the database and handle the nullable `SangiSaicho` property.

```csharp
// Load data for the ComboBox from the database
var a = await viewModelKihonbuzai.LoadDataFromDatabase<EnvKihonbuzaiModel>(x => x.Id == 1); // 桟木 Id = 1
```

Here:
- We use the `viewModelKihonbuzai` to load data asynchronously. We're querying data from a database where `Id = 1` (representing "桟木").

```csharp
double? sangiSaichouNullable = a[0].SangiSaicho;  // Get the nullable value from the database
```

We retrieve `SangiSaicho`, which is a nullable `double?`.

```csharp
double sangiSaichou = sangiSaichouNullable.HasValue
    ? sangiSaichouNullable.Value  // If it has a value, use it
    : 0.0;  // If it's null, assign a default value (0.0)
```

Here:
- We check if `SangiSaicho` has a value. If it does, we use the value; if not, we default to `0.0`.

---

### 🛠️ **4. Load JSON Data**

We then load additional data asynchronously from a JSON file.

```csharp
await _viewModel.LoadDataFromJsonToDataListAsync();  // Load data from JSON
```

Here:
- We load data into `_viewModel.DataList` from a JSON file asynchronously.

---

### 📚 **5. Create the First Item (Conditional) for ComboBox**

Now, we create the first item for the ComboBox, represented by `EnvKoukanModel`, which contains properties `Title` and `Dim3`.

```csharp
// Create a new object to represent the first item
EnvKoukanModel sangiItem = new EnvKoukanModel
{
    Title = "桟木",  // Set the Title to "桟木"
    Dim3 = sangiSaichou  // Assign the Dim3 property based on the database value
};
```

Here:
- We instantiate `EnvKoukanModel` and set its properties. `Title` is set to "桟木", and `Dim3` is set to `sangiSaichou` (which was fetched from the database).

---

### 🔍 **6. Add Condition to Insert the First Item Based on Dim3**

We apply a condition to ensure that we only add `sangiItem` to the ComboBox if `Dim3` (the `sangiSaichou` value) is less than a maximum value (`BeamHelper.LengthMax`).

```csharp
// Check the condition for sangiItem
var dataListWithSangiFirst = new List<EnvKoukanModel>();

// Only add sangiItem if it meets the condition
if (sangiSaichou < BeamHelper.LengthMax)
{
    dataListWithSangiFirst.Add(sangiItem);  // Add it to the list if condition is met
}
```

Here:
- We check if `sangiSaichou` is less than `BeamHelper.LengthMax`. If true, `sangiItem` is added as the first item in the list.

---

### 🔄 **7. Add Remaining Data to the ComboBox**

Next, we add the rest of the filtered data from the `DataList` to the ComboBox.

```csharp
// Add the rest of the filtered DataList items
dataListWithSangiFirst.AddRange(_viewModel.DataList
    .Where(d => d.Dim3 < BeamHelper.LengthMax)  // Filter items based on Dim3
    .ToList());
```

Here:
- We filter the `DataList` based on the condition `Dim3 < BeamHelper.LengthMax`, and append these items to `dataListWithSangiFirst`.

---

### 🎯 **8. Set the ComboBox Source and Display Properties**

We bind the `ItemsSource` of the `ComboBox` to `dataListWithSangiFirst` and set the `DisplayMemberPath` to `"Title"`, so that the ComboBox displays the `Title` property of each item.

```csharp
lengthComboBox.ItemsSource = dataListWithSangiFirst;  // Bind the filtered data
lengthComboBox.DisplayMemberPath = "Title";  // Display the Title in the drop-down
```

Here:
- `ItemsSource` is set to our list `dataListWithSangiFirst`.
- `DisplayMemberPath` is set to `"Title"`, so the ComboBox will display the `Title` property of each `EnvKoukanModel` item.

---

### 🖱️ **9. Handle ComboBox Selection Changes**

We set up an event handler for when the user selects an item in the ComboBox.

```csharp
// Set event handler and add to canvas
lengthComboBox.SelectionChanged += LengthComboBox_SelectionChanged;
BeamHelper._beamCanvas.Children.Add(lengthComboBox);  // Add the ComboBox to the canvas
```

Here:
- We attach the `SelectionChanged` event handler (`LengthComboBox_SelectionChanged`) to handle user selections.
- Finally, the ComboBox is added to the canvas for display.

---

### ⚡ **10. Error Handling**

We use a `try-catch` block to handle potential errors during the execution of the method.

```csharp
catch (ArgumentException ex)
{
    Debug.WriteLine($"Canvas error: {ex.Message}");
}
catch (Exception ex)
{
    Debug.WriteLine($"Error creating LengthComboBox: {ex.Message}");
}
```

Here:
- We handle specific exceptions (e.g., `ArgumentException`) and log them for debugging.

---

### 🚀 **Final Code**

Here is the final, complete code for creating the ComboBox with the specified model property and condition:

```csharp
private async void CreateLengthComboBox(Point mousePosition)
{
    try
    {
        // Clean up previous ComboBox instance if it exists
        if (lengthComboBox != null)
        {
            BeamHelper._beamCanvas.Children.Remove(lengthComboBox);
            lengthComboBox = null;
        }

        // Create a new ComboBox and position it
        lengthComboBox = new ComboBox
        {
            Width = 60,
            Height = 30
        };
        Canvas.SetLeft(lengthComboBox, mousePosition.X + 5);
        Canvas.SetTop(lengthComboBox, mousePosition.Y - 50);

        // Load and filter data for the ComboBox
        var a = await viewModelKihonbuzai.LoadDataFromDatabase<EnvKihonbuzaiModel>(x => x.Id == 1); //桟木 Id = 1

        double? sangiSaichouNullable = a[0].SangiSaicho;

        double sangiSaichou = sangiSaichouNullable.HasValue
            ? sangiSaichouNullable.Value // If it has a value, use it
            : 0.0; // Provide a default value (0.0 or whatever makes sense in your case)

        await _viewModel.LoadDataFromJsonToDataListAsync();

        // Create a new object to represent the first item
        EnvKoukanModel sangiItem = new EnvKoukanModel
        {
            Title = "桟木",  
            Dim3 = sangiSaichou 
        };

        // Check the condition for sangiItem
        var dataListWithSangiFirst = new List<EnvKoukanModel>();

        // Only add sangiItem if it meets the condition
        if (sangiSaichou < BeamHelper.LengthMax)
        {
            dataListWithSangiFirst.Add(sangiItem);
        }

        // Add the rest of the filtered DataList items
        dataListWithSangiFirst.AddRange(_viewModel.DataList
            .Where(d => d.Dim3 < BeamHelper.LengthMax)
            .ToList());

        lengthComboBox.ItemsSource = dataListWithSangiFirst;

        // Show the Title in the drop-down
        lengthComboBox.DisplayMemberPath = "Title";

        // Set event handler and add to canvas
        lengthComboBox.SelectionChanged += LengthComboBox_SelectionChanged;
        BeamHelper._beamCanvas.Children.Add(lengthComboBox);
    }
    catch (ArgumentException ex)
    {


        Debug.WriteLine($"Canvas error: {ex.Message}");
    }
    catch (Exception ex)
    {
        Debug.WriteLine($"Error creating LengthComboBox: {ex.Message}");
    }
}
```

### Concise Code
```csharp
private async void CreateLengthComboBox(Point mousePosition)
{
    try
    {
        CleanupPreviousComboBox();
        InitializeComboBox(mousePosition);

        double sangiLength = await GetSangiLengthAsync();
        await _viewModel.LoadDataFromJsonToDataListAsync();

        SetComboBoxItems(sangiLength);
        BeamHelper._beamCanvas.Children.Add(lengthComboBox);
    }
    catch (Exception ex)
    {
        HandleComboBoxError(ex);
    }
}
private void CleanupPreviousComboBox()
{
    if (lengthComboBox == null) return;

    BeamHelper._beamCanvas.Children.Remove(lengthComboBox);
    lengthComboBox = null;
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
    lengthComboBox.SelectionChanged += LengthComboBox_SelectionChanged;
}

private async Task<double> GetSangiLengthAsync()
{
    var result = await viewModelKihonbuzai.LoadDataFromDatabase<EnvKihonbuzaiModel>(x => x.Id == 1);
    return result.FirstOrDefault()?.SangiSaicho ?? 0.0;
}

private void SetComboBoxItems(double sangiLength)
{
    var items = new List<EnvKoukanModel>();

    if (IsValidLength(sangiLength))
        items.Add(CreateSangiItem(sangiLength));

    items.AddRange(GetFilteredDataList());
    lengthComboBox.ItemsSource = items;
}

private bool IsValidLength(double length) => length < BeamHelper.LengthMax;

private EnvKoukanModel CreateSangiItem(double length) => new()
{
    Title = "桟木",
    Dim3 = length
};

private IEnumerable<EnvKoukanModel> GetFilteredDataList() =>
    _viewModel.DataList.Where(d => IsValidLength(d.Dim3.Value));

private void HandleComboBoxError(Exception ex)
{
    Debug.WriteLine(ex is ArgumentException
        ? $"Canvas error: {ex.Message}"
        : $"Error creating LengthComboBox: {ex.Message}");
}
```

## ✅ Code Explanation

```csharp
private async void CreateLengthComboBox(Point mousePosition)
{
    try
    {
        CleanupPreviousComboBox();
        InitializeComboBox(mousePosition);

        double sangiLength = await GetSangiLengthAsync();
        await _viewModel.LoadDataFromJsonToDataListAsync();

        SetComboBoxItems(sangiLength);
        BeamHelper._beamCanvas.Children.Add(lengthComboBox);
    }
    catch (Exception ex)
    {
        HandleComboBoxError(ex);
    }
}
```

---

## 🧩 Breakdown (Helper Methods)

### 🧹 Remove Previous ComboBox
```csharp
private void CleanupPreviousComboBox()
{
    if (lengthComboBox != null)
    {
        BeamHelper._beamCanvas.Children.Remove(lengthComboBox);
        lengthComboBox = null;
    }
}
```

### 📦 Create and Position ComboBox
```csharp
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
    lengthComboBox.SelectionChanged += LengthComboBox_SelectionChanged;
}
```

### 🔍 Load and Extract First Item (e.g., "桟木")
```csharp
private async Task<double> GetSangiLengthAsync()
{
    var result = await viewModelKihonbuzai
        .LoadDataFromDatabase<EnvKihonbuzaiModel>(x => x.Id == 1);

    return result.FirstOrDefault()?.SangiSaicho ?? 0.0;
}
```

### 🧮 Prepare Data List for ComboBox
```csharp
private void SetComboBoxItems(double sangiLength)
{
    var items = new List<EnvKoukanModel>();

    if (IsValidLength(sangiLength))
        items.Add(CreateSangiItem(sangiLength));

    items.AddRange(GetFilteredDataList());
    lengthComboBox.ItemsSource = items;
}
```

### ✅ Length Validation
```csharp
private bool IsValidLength(double length) => length < BeamHelper.LengthMax;
```

### 📄 Create Default First Item ("桟木")
```csharp
private EnvKoukanModel CreateSangiItem(double length) => new()
{
    Title = "桟木",
    Dim3 = length
};
```

### 📑 Filter JSON Data
```csharp
private IEnumerable<EnvKoukanModel> GetFilteredDataList() =>
    _viewModel.DataList
        .Where(d => d.Dim3.HasValue && IsValidLength(d.Dim3.Value));
```

### ⚠️ Handle Exceptions
```csharp
private void HandleComboBoxError(Exception ex)
{
    Debug.WriteLine(ex is ArgumentException
        ? $"Canvas error: {ex.Message}"
        : $"Error creating LengthComboBox: {ex.Message}");
}
```

---

## 📚 Conclusion

By refactoring the logic into smaller, clearly-named methods, this implementation improves readability, maintainability, and scalability. It shows best practices for working with:

- WPF `Canvas` elements
- Asynchronous data loading (`async/await`)
- Data validation and filtering
- UI composition with conditional content

This pattern can be reused for building more dynamic and responsive WPF interfaces.

---

