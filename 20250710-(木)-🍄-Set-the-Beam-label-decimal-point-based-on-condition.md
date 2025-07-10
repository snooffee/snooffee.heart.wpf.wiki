# `BeamHelper.cs`

- Remedy `fallbackValue = value >= 1  ? value.ToString("F1") : value.ToString("F2");` in the following method

```csharp
private static void SetBeamLabelProperties(string label, TextBlock beamLabel, Rectangle newBeam, double leftPosition, double topPosition, double width, double factor)
{
    // Dynamically determine which property to bind to based on beam type
    // The binding path is set to "Length" which could be a property of the beam (e.g., a length or size of the beam).
    string bindingPath = "Length";

    // Set the fallback value dynamically based on the binding path.
    // If the property value is unavailable, the fallback value will be used, which is the label string.
    string fallbackValue = label;

    // Create the binding object which binds the label's text property to the beam's length property.
    var binding = new Binding
    {
        // The Path specifies the property to bind to, here it's "Length".
        Path = new PropertyPath(bindingPath),

        // StringFormat is used to format the bound value. Here, it's formatted as a number with no decimal places.
        StringFormat = label + " {0:F0}",

        // FallbackValue is used when the binding value is not available, in which case it falls back to the label string.
        FallbackValue = fallbackValue
    };

    // Set Default Beam that having labels containing the word "Potato".
    // If the label contains "Potato", we calculate a new fallback value based on the width and factor.
    if (label.Contains("Potato"))
    {
        // For labels with "Potato", calculate the fallback value as the width of the beam divided by the factor.
        double value = Math.Floor(width / factor) / 1000;
        //fallbackValue = value % 1 == 0 ? value.ToString("F1") : value.ToString("F2");
        fallbackValue = value >= 1  ? value.ToString("F1") : value.ToString("F2");


        // Update the binding for the label to include the new fallback value, which will display a formatted string.
        binding = new Binding
        {
            Path = new PropertyPath(bindingPath), // Using the same dynamic property path.
            StringFormat = "桟木 {0:F0} m", // Same string format for consistent display.
            FallbackValue = string.Format("桟木 {0:F0} m", fallbackValue) // Using the calculated fallback value.
        };

        label = string.Format("桟木 {0:F0} m", fallbackValue);
    }



    // Set the beam as the DataContext for the label. This allows the label to inherit properties from the beam.
    // This could allow the label to dynamically reflect any changes made to the beam.
    beamLabel.DataContext = newBeam;

    // Apply the binding to the label's text property, making it update automatically when the beam's properties change.
    beamLabel.SetBinding(TextBlock.TextProperty, binding);

    // Set the X-coordinate (left) of the label, positioning it horizontally based on the leftPosition.
    // If labelXPosition is not defined elsewhere, this will set it to leftPosition.
    labelXPosition = leftPosition;
    Canvas.SetLeft(beamLabel, labelXPosition);

    // Set the Y-coordinate (top) of the label.
    // The label is positioned slightly below the beam (topPosition + 20) or above the beam (topPosition - 20).
    // The label's Y position could be adjusted based on the desired visual offset.
    //var labelYPosition = topPosition + 20; // Position the label below the beam.
    var labelYPosition = topPosition - 20; // Alternatively, position the label slightly above the beam.

    if (topPosition == 80 || topPosition == 230)
    {
        labelYPosition = topPosition + 20;
    }

    Canvas.SetTop(beamLabel, labelYPosition); // Set the label's position on the canvas.



}

```