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
/// Event handler triggered when the mouse button is released on the DataGrid in the TableControl.
/// This method processes the selected item, clears old beams, initializes new beam data, loads beam information, 
/// and draws new beams on the canvas.
/// </summary>
private async void TableControl_DataGridMouseLeftButtonUp(object sender, MouseButtonEventArgs e)
{
    // Check if the selected item in the DataGrid is of type EnvKoukannokumiawaseModel
    if (TableControl.DataGrid.SelectedItem is EnvKoukannokumiawaseModel selectedItem)
    {
        // Make the beam canvas visible
        Beam.Visibility = Visibility.Visible;

        // Set the DataContext of the window to the selected item for binding
        this.DataContext = selectedItem;

        // Clear all existing beams and associated labels from the canvas
        ClearExistingBeams();

        // Initialize the BeamHelper values based on the selected item
        InitializeBeamHelper(selectedItem);

        // Asynchronously load the beam items from a data source (e.g., JSON file or database)
        await LoadBeamItemAsync();

        // Get the beam data corresponding to the selected item's GroupId
        var data = GetBeamDataByGroupId(selectedItem.Id);

        // Draw all beams on the canvas based on the retrieved data
        DrawAllBeams(data);
    }
}

/// <summary>
/// Clears all existing beams and their associated labels from the canvas and helper lists.
/// This method iterates through each beam, removes the beam and its label from the canvas, 
/// and clears the beam list in BeamHelper.
/// </summary>
private void ClearExistingBeams()
{
    // Iterate through the list of new beams in BeamHelper (ToList() ensures safe iteration while modifying the collection)
    foreach (var beam in BeamHelper.newBeams.ToList())
    {
        // Try to find the associated label for the current beam in BeamHelper
        if (BeamHelper.beamLabels.TryGetValue(beam, out TextBlock label))
        {
            // Remove the label from the beam canvas
            Beam.beamCanvas.Children.Remove(label);

            // Remove the label entry from BeamHelper's beamLabels dictionary
            BeamHelper.beamLabels.Remove(beam);
        }

        // Remove the beam itself from the beam canvas
        Beam.beamCanvas.Children.Remove(beam);
    }

    // Clear the list of new beams in BeamHelper to prepare for the next batch of beams
    BeamHelper.newBeams.Clear();
}

/// <summary>
/// Initializes the BeamHelper values based on the selected item.
/// This method sets important parameters such as GroupId, LengthMax, LengthMin, and a scaling factor for beam size.
/// </summary>
/// <param name="selectedItem">The selected item from the DataGrid</param>
private void InitializeBeamHelper(EnvKoukannokumiawaseModel selectedItem)
{
    // Set the GroupID in BeamHelper to the selected item's ID
    BeamHelper.GroupID = selectedItem.Id;

    // Set the maximum and minimum beam length from the selected item
    BeamHelper.LengthMax = selectedItem.LengthMax;
    BeamHelper.LengthMin = selectedItem.LengthMin;

    // Calculate the scaling factor based on the selected item's LengthMax (600 is a fixed reference for scaling)
    BeamHelper.Factor = 600.0 / selectedItem.LengthMax;

    // Set the scaling factor in the selected item for later use (binds with DataContext)
    selectedItem.Factor = BeamHelper.Factor;
}

/// <summary>
/// Retrieves all beam items from viewModelBeam that match the provided GroupId.
/// This method filters the JsonItems list based on the GroupId to get the relevant beam data.
/// </summary>
/// <param name="groupId">The Group ID to filter the beam data</param>
/// <returns>A list of matching beam items for the specified GroupId</returns>
private List<EnvKoukanBeamModel> GetBeamDataByGroupId(long groupId)
{
    // Filter and return the list of JsonItems from viewModelBeam that match the specified GroupId
    return viewModelBeam.JsonItems
        .Where(item => item.GroupId == groupId)
        .ToList();
}

/// <summary>
/// Draws all beam items using the data passed in and updates the partition scale.
/// This method creates beams on the canvas and ensures the partition scale is drawn at the end.
/// </summary>
/// <param name="data">The list of beam data to be drawn</param>
private void DrawAllBeams(List<EnvKoukanBeamModel> data)
{
    // Iterate through each beam data item to create and draw each beam
    foreach (var row in data)
    {
        // Adjust the width of the beam based on the scaling factor
        double adjustedWidth = BeamHelper.Factor * row.Width / row.Factor;

        // Call the CreateBeam method to draw the beam on the canvas with the specified parameters
        Beam.CreateBeam(
            row.Id,                // Beam ID
            row.LeftPosition,      // X Position of the beam
            row.TopPosition,       // Y Position of the beam
            adjustedWidth,         // Width of the beam (adjusted for scaling)
            BeamHelper.Factor,     // Scaling factor for the beam
            row.Label,             // Label for the beam (optional)
            row.Deleteable         // Flag indicating if the beam is deletable
        );
    }

    // After all beams are drawn, draw the partition scale on the canvas
    Beam.DrawPartitionScale(BeamHelper.LengthMax, BeamHelper.Factor);
}

```