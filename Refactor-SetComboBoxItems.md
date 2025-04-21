```csharp
private void SetComboBoxItems(double sangiLength)
{
    var items = new List<EnvKoukanModel>();

    var totalBeamWidth = 0.0;
    var myTop = 0.0;
    var factor = BeamHelper.Factor;

    myTop = Canvas.GetTop(BeamHelper.selectedBeam);
    totalBeamWidth += BeamHelper.selectedBeam.Width;

    foreach (var Beam in BeamHelper._beamCanvas.Children.OfType<Rectangle>())
    {
        var otherTop = 0.0;
        var otherWidth = 0.0;
        if (Beam != BeamHelper.selectedBeam) // Don't check against itself
        {
            double otherLeft = Canvas.GetLeft(Beam);  // X position of the other beam
            otherWidth = Beam.Width;           // Width of the other beam
            otherTop = Canvas.GetTop(Beam);    // Y position of the other beam
        }
        if (otherTop == myTop)
        {
            totalBeamWidth += otherWidth;
        }
    }

    var availableWidth = BeamHelper.LengthMax - (totalBeamWidth / factor);

    Console.WriteLine(availableWidth);

    if (sangiLength <= availableWidth)
    {
        items.Add(CreateSangiItem(sangiLength));
    }
    else if (availableWidth > 0 && (BeamHelper.selectedBeam.Width / factor) < sangiLength)
    {
        var newWidth = (BeamHelper.selectedBeam.Width / factor) + availableWidth; 
        items.Add(CreateSangiItem(newWidth));
    }

    items.AddRange(GetFilteredDataList());
    lengthComboBox.ItemsSource = items;
}
```

## Refactored Code
```csharp
/// <summary>
/// This method is responsible for populating a ComboBox with valid beam length options (`sangiLength`) 
/// based on the currently selected beam and other beams placed on the canvas.
/// 
/// The core logic calculates the total beam width that exists on the same horizontal (Y-axis) level 
/// as the selected beam. It excludes the selected beam itself from being re-evaluated but includes its width. 
/// Once total beam width is calculated, it checks how much remaining width is available on the canvas
/// (based on BeamHelper.LengthMax and BeamHelper.Factor) to determine whether the new sangiLength can fit.
/// 
/// If the sangiLength can fit into the available width, it will be added to the list. 
/// Additionally, if part of the selected beam’s width can be reused, a new length option will be generated and added.
/// Finally, the method adds existing predefined options (`GetFilteredDataList()`) and sets everything 
/// as the `ItemsSource` of `lengthComboBox`.
/// 
/// The method uses exception handling to prevent runtime failures due to UI inconsistencies, such as null or 
/// missing beam elements, and logs error details for debugging or user display.
/// </summary>
/// <param name="sangiLength">The requested beam length to evaluate and possibly add as an option.</param>
private void SetComboBoxItems(double sangiLength)
{
    try
    {
        // Ensure that selectedBeam exists
        if (BeamHelper.selectedBeam == null)
        {
            Console.WriteLine("[Warning] No selected beam found. ComboBox will not be populated.");
            return;
        }

        // Get key parameters for calculation
        double factor = BeamHelper.Factor;
        double myTop = Canvas.GetTop(BeamHelper.selectedBeam);
        double totalBeamWidth = CalculateTotalBeamWidth(myTop);
        double availableWidth = BeamHelper.LengthMax - (totalBeamWidth / factor);

        Console.WriteLine($"[Info] Available beam width: {availableWidth}");

        var items = new List<EnvKoukanModel>();

        // Try to add user-defined sangiLength if it fits
        TryAddSangiItem(items, sangiLength, availableWidth, factor);

        // Append existing prefiltered options
        items.AddRange(GetFilteredDataList());

        // Set the ComboBox source
        lengthComboBox.ItemsSource = items;
    }
    catch (Exception ex)
    {
        // Log error to console (or replace with real logger if available)
        Console.WriteLine($"[Error] Failed to populate ComboBox items: {ex.Message}");

        // Optionally alert the user if appropriate
        MessageBox.Show(
            "長さの候補を計算中にエラーが発生しました。\n\n詳細: " + ex.Message,
            "エラー",
            MessageBoxButton.OK,
            MessageBoxImage.Error
        );
    }
}

/// <summary>
/// Calculates the total beam width of all beams located at the same Y-coordinate (myTop) 
/// on the canvas, including the selected beam.
/// </summary>
/// <param name="myTop">The Y position of the selected beam.</param>
/// <returns>The total beam width in pixels (not yet divided by factor).</returns>
private double CalculateTotalBeamWidth(double myTop)
{
    double totalWidth = BeamHelper.selectedBeam.Width;

    // Loop through all beam rectangles on the canvas
    foreach (var beam in BeamHelper._beamCanvas.Children.OfType<Rectangle>())
    {
        if (beam != BeamHelper.selectedBeam)
        {
            double otherTop = Canvas.GetTop(beam);
            if (Math.Abs(otherTop - myTop) < 0.1) // Consider precision
            {
                totalWidth += beam.Width;
            }
        }
    }

    return totalWidth;
}

/// <summary>
/// Determines whether the new sangi length can fit within the available width,
/// and adds an appropriate `EnvKoukanModel` entry if possible.
/// </summary>
/// <param name="items">The list to append valid EnvKoukanModel items to.</param>
/// <param name="sangiLength">The proposed sangi length to consider.</param>
/// <param name="availableWidth">The remaining space available on the canvas.</param>
/// <param name="factor">The beam factor (e.g., scale factor).</param>
private void TryAddSangiItem(List<EnvKoukanModel> items, double sangiLength, double availableWidth, double factor)
{
    // Case 1: New sangi fits fully in available space
    if (sangiLength <= availableWidth)
    {
        items.Add(CreateSangiItem(sangiLength));
    }
    // Case 2: Partial reuse of existing beam's space plus available room
    else if (availableWidth > 0 && (BeamHelper.selectedBeam.Width / factor) < sangiLength)
    {
        double newWidth = (BeamHelper.selectedBeam.Width / factor) + availableWidth;
        items.Add(CreateSangiItem(newWidth));
    }
}
```

---

## Refactor the following code to make it more secure and concise as well
```csharp
public async void UpdateJsonFileWithConditions<T>(T selectedBeam, Dictionary<string, object> updatedValues, Dictionary<string, object> conditions) where T : class
{
    string jsonData = null;

    using (var fileStream = new FileStream(tempJsonFile, FileMode.Open, FileAccess.Read, FileShare.ReadWrite))
    using (var reader = new StreamReader(fileStream))
    {
        jsonData = await reader.ReadToEndAsync();
    }

    if (string.IsNullOrWhiteSpace(jsonData))
    {
        Console.WriteLine("Warning: JSON file could not be read. No updates were made.");
        return;
    }

    // Extract table name and get corresponding entity type
    string tableName = ExtractTableNameFromFileName(tempJsonFile);
    if (!AppDbConfig.TableMappings.TryGetValue(tableName, out Type entityType))
    {
        Console.WriteLine("Warning: Entity type not found for table name.");
        return;
    }

    // Deserialize JSON data into a list of the correct entity type
    var genericListType = typeof(List<>).MakeGenericType(entityType);
    var eitemList = JsonConvert.DeserializeObject(jsonData, genericListType);

    if (eitemList == null)
    {
        Console.WriteLine("Warning: JSON deserialization failed.");
        return;
    }

    // Convert to IEnumerable
    if (eitemList is IEnumerable itemList)
    {
        var conditionKey = conditions.Keys.First();
        var conditionValue = conditions[conditionKey];

        // Find the item matching the condition
        var itemToUpdate = itemList.Cast<object>()
            .FirstOrDefault(item => GetItemId(item)?.ToString() == conditionValue?.ToString());

        if (itemToUpdate != null)
        {
            // Update item properties
            foreach (var kvp in updatedValues)
            {
                SetPropertyValue(itemToUpdate, kvp.Key, kvp.Value);
            }

            // Save updated list back to the JSON file
            AddtoJsonFile(itemList.Cast<object>().ToList());
            Console.WriteLine("Update successful.");
        }
        else
        {
            Console.WriteLine("Warning: No matching item found for update.");
        }
    }
}
```
## Improved code
```csharp
/// <summary>
/// Updates a JSON file with specified conditions and updated values for the selected beam.
/// The method first reads the JSON data, then searches for an item matching the provided condition, 
/// and updates it with the specified values. Finally, the updated data is written back to the JSON file.
/// </summary>
/// <typeparam name="T">The type of the selected beam.</typeparam>
/// <param name="selectedBeam">The selected beam object to update.</param>
/// <param name="updatedValues">The dictionary of values to update.</param>
/// <param name="conditions">The dictionary containing conditions for identifying the item to update.</param>
public async void UpdateJsonFileWithConditions<T>(T selectedBeam, Dictionary<string, object> updatedValues, Dictionary<string, object> conditions) where T : class
{
    try
    {
        // Step 1: Read the JSON file data
        string jsonData = await ReadJsonFileAsync();
        if (string.IsNullOrWhiteSpace(jsonData))
        {
            Console.WriteLine("Warning: JSON file could not be read. No updates were made.");
            return;
        }

        // Step 2: Extract table name and find corresponding entity type
        if (!TryGetEntityTypeFromTableName(out Type entityType))
        {
            Console.WriteLine("Warning: Entity type not found for table name.");
            return;
        }

        // Step 3: Deserialize JSON data to a list of the correct entity type
        var eitemList = DeserializeJsonDataToList(jsonData, entityType);
        if (eitemList == null)
        {
            Console.WriteLine("Warning: JSON deserialization failed.");
            return;
        }

        // Step 4: Apply conditions to find the item to update
        var itemToUpdate = FindItemToUpdate(eitemList as IEnumerable<object>, conditions); // Explicit cast to IEnumerable<object>
        if (itemToUpdate == null)
        {
            Console.WriteLine("Warning: No matching item found for update.");
            return;
        }

        // Step 5: Update item properties
        UpdateItemProperties(itemToUpdate, updatedValues);

        // Step 6: Save the updated list back to the JSON file
        await SaveUpdatedDataToFile(eitemList as IEnumerable<object>); // Explicit cast to IEnumerable<object>
        Console.WriteLine("Update successful.");
    }
    catch (Exception ex)
    {
        // Log the exception
        Console.WriteLine($"Error: {ex.Message}");
        // Optionally, show a user-friendly message
        MessageBox.Show("An error occurred while updating the JSON file. Please try again later.", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
    }
}

/// <summary>
/// Reads the JSON file asynchronously.
/// </summary>
/// <returns>The content of the JSON file as a string.</returns>
private async Task<string> ReadJsonFileAsync()
{
    try
    {
        using (var fileStream = new FileStream(tempJsonFile, FileMode.Open, FileAccess.Read, FileShare.ReadWrite))
        using (var reader = new StreamReader(fileStream))
        {
            return await reader.ReadToEndAsync();
        }
    }
    catch (IOException ex)
    {
        // Handle file access errors
        Console.WriteLine($"Error reading file: {ex.Message}");
        return null;
    }
}

/// <summary>
/// Attempts to extract the entity type from the table name derived from the file name.
/// </summary>
/// <param name="entityType">The entity type corresponding to the table name.</param>
/// <returns>True if entity type is found, otherwise false.</returns>
private bool TryGetEntityTypeFromTableName(out Type entityType)
{
    string tableName = ExtractTableNameFromFileName(tempJsonFile);
    return AppDbConfig.TableMappings.TryGetValue(tableName, out entityType);
}

/// <summary>
/// Deserializes JSON data into a list of entities of the specified type.
/// </summary>
/// <param name="jsonData">The raw JSON data to deserialize.</param>
/// <param name="entityType">The type of the entities to deserialize into.</param>
/// <returns>A list of entities, or null if deserialization fails.</returns>
private object DeserializeJsonDataToList(string jsonData, Type entityType)
{
    try
    {
        var genericListType = typeof(List<>).MakeGenericType(entityType);
        return JsonConvert.DeserializeObject(jsonData, genericListType);
    }
    catch (JsonException ex)
    {
        Console.WriteLine($"Error deserializing JSON: {ex.Message}");
        return null;
    }
}

/// <summary>
/// Finds the item to update based on the provided conditions.
/// </summary>
/// <param name="itemList">The list of items to search through.</param>
/// <param name="conditions">The conditions for finding the item to update.</param>
/// <returns>The item to update, or null if no matching item is found.</returns>
private object FindItemToUpdate(IEnumerable<object> itemList, Dictionary<string, object> conditions)
{
    try
    {
        var conditionKey = conditions.Keys.First();
        var conditionValue = conditions[conditionKey];

        return itemList?.FirstOrDefault(item => GetItemId(item)?.ToString() == conditionValue?.ToString());
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Error finding item to update: {ex.Message}");
        return null;
    }
}

/// <summary>
/// Updates the properties of the specified item using the provided values.
/// </summary>
/// <param name="itemToUpdate">The item to update.</param>
/// <param name="updatedValues">The dictionary of values to update.</param>
private void UpdateItemProperties(object itemToUpdate, Dictionary<string, object> updatedValues)
{
    foreach (var kvp in updatedValues)
    {
        SetPropertyValue(itemToUpdate, kvp.Key, kvp.Value);
    }
}

/// <summary>
/// Saves the updated item list back to the JSON file asynchronously.
/// </summary>
/// <param name="itemList">The updated list of items.</param>
private async Task SaveUpdatedDataToFile(IEnumerable<object> itemList)
{
    try
    {
        AddtoJsonFile(itemList.ToList());
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Error saving to JSON file: {ex.Message}");
    }
}

```


