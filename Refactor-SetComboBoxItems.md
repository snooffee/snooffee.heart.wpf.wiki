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
