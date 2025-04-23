## 1. Refactor the following code to make it more concise
```csharp
private void TryAddSangiItem(List<EnvKoukanModel> items, double sangiLength, double availableWidth, double factor, double gap)
{
    // Ensure the availableWidth is valid (i.e., non-negative) to avoid adding items in invalid scenarios
    if (availableWidth >= 0)
    {
        // Case 1: The new Sangi item can fit fully within the available width
        // Add the full item based on its specified length.
        items.Add(CreateSangiItem(sangiLength));
    }
    else if (gap > 0 && gap < sangiLength)
    {
        // Case 2: Partial reuse of existing beam space + available room (gap < sangiLength)
        // In this case, we add a Sangi item that fits the gap combined with part of the beam width.
        double newWidth = gap + (BeamHelper.selectedBeam.Width / factor);
        items.Add(CreateSangiItem(newWidth));
    }
    else if (gap > 0 && gap >= sangiLength)
    {
        // Case 3: Partial reuse of existing beam space + available room (gap >= sangiLength)
        // Here, we add a Sangi item of the full Sangi length since the gap can accommodate it.
        double newWidth = sangiLength;
        items.Add(CreateSangiItem(newWidth));
    }
    else
    {
        // Case 4: No space available 
        items.Add(CreateSangiItem(BeamHelper.selectedBeam.Width / factor));
    }
}
```

### Eliminate redundant checks and simplify the logic using conditions. Here's an improved version of your code:

```csharp
private void TryAddSangiItem(List<EnvKoukanModel> items, double sangiLength, double availableWidth, double factor, double gap)
{
    double newWidth;

    if (availableWidth >= 0)
    {
        // Case 1: Full item can fit within the available width
        newWidth = sangiLength;
    }
    else
    {
        // Case 2, 3, and 4: Reuse space with gap or fallback item width
        newWidth = gap > 0
            ? (gap < sangiLength
                ? gap + (BeamHelper.selectedBeam.Width / factor)  // Case 2: Partial reuse of beam space
                : sangiLength)                                    // Case 3: Full item can fit in gap
            : BeamHelper.selectedBeam.Width / factor;             // Case 4: No space available, fallback to factor width
    }

    items.Add(CreateSangiItem(newWidth));
}
```

### Breakdown:
- **Ternary Logic**:
  - **If `gap > 0`**:
    - If the gap is smaller than the `sangiLength`, it combines the gap with part of the beam width.
    - Otherwise, it uses the full `sangiLength` because the gap can accommodate the entire item.
  - **If `gap <= 0`**: No gap exists, so it defaults to using the beam width divided by `factor` (Case 4).
- **Simplified structure**: The ternary operator replaces the multiple `else if` and `else` blocks, making the logic more concise while preserving the behavior of all the cases.

---

# 2. EnvKoukannokumiawaseView.xaml.cs

```csharp
private async void TableControl_DataGridMouseLeftButtonUp(object sender, MouseButtonEventArgs e)
{
    if (TableControl.DataGrid.SelectedItem is EnvKoukannokumiawaseModel selectedItem)
    {
        Beam.Visibility = Visibility.Visible;
        // Update the DataContext to reflect the selected item
        this.DataContext = selectedItem;

        foreach (var beam in BeamHelper.newBeams.ToList()) // Use ToList() to safely iterate while modifying the list
        {
            // Remove the associated label
            if (BeamHelper.beamLabels.TryGetValue(beam, out TextBlock label))
            {
                Beam.beamCanvas.Children.Remove(label);
                BeamHelper.beamLabels.Remove(beam);
            }

            // Remove the beam from the canvas
            Beam.beamCanvas.Children.Remove(beam);
        }

        BeamHelper.GroupID = selectedItem.Id;
        BeamHelper.LengthMax = selectedItem.LengthMax;
        BeamHelper.LengthMin = selectedItem.LengthMin;

        BeamHelper.Factor = 600 / selectedItem.LengthMax;
        selectedItem.Factor = BeamHelper.Factor;

        var Fields = new Dictionary<string, object>
        {
            { "GroupId", selectedItem.Id }
        };

        // Read data from the Json Data
        await LoadBeamItemAsync();
        var data = viewModelBeam.JsonItems.Where(item => item.GroupId == Convert.ToInt32(Fields["GroupId"])).ToList();
        // Process each row and call AddDataBeam
        foreach (var row in data)
        {
            // Extract values for each parameter from the dictionary
            var ld = row.Id;
            var leftPosition = row.LeftPosition;
            var topPosition = row.TopPosition;
            var width = row.Width;
            width = BeamHelper.Factor * width / row.Factor;

            var factor = BeamHelper.Factor;
            var label = row.Label;

            var Deleteable = row.Deleteable;

            // Call the AddDataBeam method with extracted parameters
            Beam.CreateBeam(
                ld,
                leftPosition,
                topPosition,
                width,
                factor,
                label,
                Deleteable
            );

            Beam.DrawPartitionScale(BeamHelper.LengthMax, BeamHelper.Factor);

        }

    }
}
```

### Refactored Code with Detailed Comments:

```csharp
/// <summary>
/// Handles the event when the user releases the mouse button on a DataGrid row.
/// It updates the beam's visibility, removes any existing beams and labels, and processes the selected item to load and create new beams.
/// </summary>
private async void TableControl_DataGridMouseLeftButtonUp(object sender, MouseButtonEventArgs e)
{
    // Check if the selected item is of the correct type (EnvKoukannokumiawaseModel)
    if (TableControl.DataGrid.SelectedItem is EnvKoukannokumiawaseModel selectedItem)
    {
        // Show the beam and update the data context to reflect the selected item
        ShowBeamAndUpdateDataContext(selectedItem);

        // Remove any previously created beams and their labels from the canvas
        RemoveExistingBeamsAndLabels();

        // Update the BeamHelper properties with data from the selected item
        UpdateBeamHelperProperties(selectedItem);

        // Load the beam data asynchronously and process each beam row
        await LoadAndProcessBeamData(selectedItem);
    }
}

/// <summary>
/// Makes the beam visible on the canvas and updates the data context to reflect the selected item.
/// </summary>
/// <param name="selectedItem">The selected item from the DataGrid.</param>
private void ShowBeamAndUpdateDataContext(EnvKoukannokumiawaseModel selectedItem)
{
    // Make the beam visible on the canvas
    Beam.Visibility = Visibility.Visible;

    // Update the DataContext to bind the selected item to the UI
    this.DataContext = selectedItem;
}

/// <summary>
/// Removes all existing beams and their labels from the canvas.
/// This is done by iterating through the list of beams and removing them from both the canvas and the labels dictionary.
/// </summary>
private void RemoveExistingBeamsAndLabels()
{
    // Iterate through all the beams in the BeamHelper.newBeams list
    foreach (var beam in BeamHelper.newBeams.ToList()) // Use ToList() to safely iterate while modifying the list
    {
        // Remove the associated label if it exists
        RemoveBeamLabel(beam);

        // Remove the beam itself from the canvas
        RemoveBeamFromCanvas(beam);
    }
}

/// <summary>
/// Removes the label associated with the given beam from the canvas and the BeamHelper.beamLabels dictionary.
/// </summary>
/// <param name="beam">The beam to remove the label for.</param>
private void RemoveBeamLabel(BeamType beam)
{
    // Check if there is a label associated with the beam in the dictionary
    if (BeamHelper.beamLabels.TryGetValue(beam, out TextBlock label))
    {
        // Remove the label from the canvas
        Beam.beamCanvas.Children.Remove(label);

        // Remove the label from the dictionary
        BeamHelper.beamLabels.Remove(beam);
    }
}

/// <summary>
/// Removes the beam itself from the canvas, ensuring the visual representation is cleared.
/// </summary>
/// <param name="beam">The beam to remove from the canvas.</param>
private void RemoveBeamFromCanvas(BeamType beam)
{
    // Remove the beam from the canvas
    Beam.beamCanvas.Children.Remove(beam);
}

/// <summary>
/// Updates the properties of BeamHelper based on the selected item's properties.
/// This method updates the GroupID, LengthMax, LengthMin, and Factor properties of the BeamHelper.
/// </summary>
/// <param name="selectedItem">The selected item containing the new properties.</param>
private void UpdateBeamHelperProperties(EnvKoukannokumiawaseModel selectedItem)
{
    // Update the GroupID to the selected item's ID
    BeamHelper.GroupID = selectedItem.Id;

    // Set the maximum and minimum lengths based on the selected item
    BeamHelper.LengthMax = selectedItem.LengthMax;
    BeamHelper.LengthMin = selectedItem.LengthMin;

    // Calculate the factor used to scale beam widths based on the max length of the beam
    BeamHelper.Factor = 600 / selectedItem.LengthMax;

    // Assign the calculated factor to the selected item for consistency
    selectedItem.Factor = BeamHelper.Factor;
}

/// <summary>
/// Loads the beam data asynchronously, filters it based on the selected GroupId, and processes each row to create new beams.
/// </summary>
/// <param name="selectedItem">The selected item, used to get the GroupId for filtering the data.</param>
/// <returns>Task that represents the asynchronous operation.</returns>
private async Task LoadAndProcessBeamData(EnvKoukannokumiawaseModel selectedItem)
{
    // Prepare a dictionary to hold the filter condition (GroupId)
    var Fields = new Dictionary<string, object>
    {
        { "GroupId", selectedItem.Id }
    };

    // Load the beam items asynchronously
    await LoadBeamItemAsync();

    // Filter the data by GroupId
    var data = viewModelBeam.JsonItems.Where(item => item.GroupId == Convert.ToInt32(Fields["GroupId"])).ToList();

    // Process each row of filtered data
    foreach (var row in data)
    {
        // Extract data for each beam from the row and pass it to the method that creates the beam
        ProcessRowData(row);
    }
}

/// <summary>
/// Processes each row of data, extracts the relevant values, and calls the method to create the beam on the canvas.
/// It also draws the partition scale after adding the beams.
/// </summary>
/// <param name="row">The data row containing the beam properties.</param>
private void ProcessRowData(JsonItem row)
{
    // Extract beam properties from the row
    var ld = row.Id;
    var leftPosition = row.LeftPosition;
    var topPosition = row.TopPosition;
    var width = row.Width;
    width = BeamHelper.Factor * width / row.Factor; // Adjust width based on the scaling factor

    var factor = BeamHelper.Factor;
    var label = row.Label;
    var Deleteable = row.Deleteable;

    // Call the method to create a beam with the extracted data
    AddDataBeam(ld, leftPosition, topPosition, width, factor, label, Deleteable);

    // After creating the beams, draw the partition scale on the canvas
    Beam.DrawPartitionScale(BeamHelper.LengthMax, BeamHelper.Factor);
}

/// <summary>
/// Adds a new beam to the canvas based on the provided parameters.
/// This method creates a beam and places it on the canvas at the specified position with the correct width.
/// </summary>
/// <param name="ld">The ID of the beam.</param>
/// <param name="leftPosition">The left position of the beam on the canvas.</param>
/// <param name="topPosition">The top position of the beam on the canvas.</param>
/// <param name="width">The width of the beam.</param>
/// <param name="factor">The scaling factor for the beam's width.</param>
/// <param name="label">The label to assign to the beam.</param>
/// <param name="deleteable">Whether the beam is deletable (can be removed).</param>
private void AddDataBeam(long ld, double leftPosition, double topPosition, double width, double factor, string label, int deleteable)
{
    // Call the method to create a new beam with the specified parameters
    Beam.CreateBeam(ld, leftPosition, topPosition, width, factor, label, deleteable);
}
```

### Detailed Comments and Summary for Each Method:

1. **TableControl_DataGridMouseLeftButtonUp**
   - **Summary**: Handles the `MouseLeftButtonUp` event for the DataGrid. When a row is selected, it updates the beam's visibility, removes existing beams, and processes the new selected item to create beams.
   - **Logic**: Checks if a valid item is selected, then shows the beam, removes old beams, updates beam properties, and processes the data to add new beams.

2. **ShowBeamAndUpdateDataContext**
   - **Summary**: Makes the beam visible and sets the `DataContext` to the selected item.
   - **Logic**: Sets the visibility of the beam and binds the selected item to the UI.

3. **RemoveExistingBeamsAndLabels**
   - **Summary**: Removes all the existing beams and their labels from the canvas.
   - **Logic**: Iterates through `newBeams` list, removes the beams and associated labels from the canvas.

4. **RemoveBeamLabel**
   - **Summary**: Removes the label associated with a beam from the canvas.
   - **Logic**: Checks if a label exists in `beamLabels` and removes it from both the canvas and the dictionary.

5. **RemoveBeamFromCanvas**
   - **Summary**: Removes the beam itself from the canvas.
   - **Logic**: Removes the beam from the `beamCanvas` children collection.

6. **UpdateBeamHelperProperties**
   - **Summary**: Updates `BeamHelper` properties with values from the selected item, including `GroupID`, `LengthMax`, `LengthMin`, and `Factor`.
   - **Logic**: Sets the `GroupID`, `LengthMax`, `LengthMin`, and calculates the `Factor` for the beam scaling.

7. **LoadAndProcessBeamData**
   - **Summary**: Loads the beam data asynchronously, filters it by `GroupId`, and processes each data row to create beams.
   - **Logic**: Asynchronously loads data, filters it based on `GroupId`, and processes each row of data.

8. **ProcessRowData**
   - **Summary**: Processes each row of data to extract necessary beam properties and calls the method




