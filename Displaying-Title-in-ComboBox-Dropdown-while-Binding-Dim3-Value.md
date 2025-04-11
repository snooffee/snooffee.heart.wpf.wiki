# ComboBox with Title Display and Dim3 Value Binding in WPF

## Overview

In this tutorial, you'll learn how to bind data to a ComboBox in WPF, displaying a **Title** in the dropdown while retaining the **Dim3** value as the underlying selected value. This approach will allow you to show user-friendly labels while still working with numerical data in the backend.

### Key Concepts
- **`DisplayMemberPath`**: A property that determines which property of the data object will be displayed in the ComboBox dropdown.
- **`SelectedValuePath`**: A property that specifies which property of the data object will be used as the selected value in the ComboBox.
- **Binding**: WPF's mechanism for automatically updating the UI when the data changes.

---

## Step-by-Step Guide

### 1. Set Up Data Model

You should have a data model where each item has at least two properties: **Title** (for display in the dropdown) and **Dim3** (the numerical value).

Example of the data model:

```csharp
public class BeamData
{
    public string Title { get; set; }  // Displayed in the ComboBox
    public double Dim3 { get; set; }   // Used as the actual value when selected
}
```

---

### 2. Create and Bind the ComboBox

In your method where you create and set up the ComboBox, use the `DisplayMemberPath` and `SelectedValuePath` properties to control how the ComboBox displays and binds data.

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
        await _viewModel.LoadDataFromJsonToDataListAsync();

        // Bind the ComboBox to a list of BeamData
        lengthComboBox.ItemsSource = _viewModel.DataList
            .Where(d => d.Dim3 < BeamHelper.LengthMax)   // Filter out unwanted items
            .ToList();

        // Display the Title in the ComboBox dropdown
        lengthComboBox.DisplayMemberPath = "Title";  // Show Title property in the dropdown
        lengthComboBox.SelectedValuePath = "Dim3";  // Use Dim3 as the selected value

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

- **`DisplayMemberPath = "Title"`**: This tells the ComboBox to display the **Title** property from your data model in the dropdown.
- **`SelectedValuePath = "Dim3"`**: This sets the actual selected value to the **Dim3** property when a user selects an item.

---

### 3. Handle `SelectionChanged` Event

To retrieve the **Dim3** value when an item is selected, use the `SelectedValue` property of the ComboBox. 

Modify your `SelectionChanged` event handler to handle the selection:

```csharp
private async void LengthComboBox_SelectionChanged(object sender, SelectionChangedEventArgs e)
{
    try
    {
        if (sender is ComboBox comboBox && comboBox.SelectedValue is double selectedLength)
        {
            var selectedBeam = BeamHelper.selectedBeam;
            if (selectedBeam != null)
            {
                // Update beam width and label
                selectedBeam.Width = selectedLength * BeamHelper.Factor;
                UpdateBeamLabel(selectedLength);

                // Update JSON file with the new width
                UpdateJsonFile(
                    new Dictionary<string, object> { { "Width", selectedLength * BeamHelper.Factor } },
                    new Dictionary<string, object> { { "Id", BeamHelper.GetBeamIdFromName(selectedBeam.Name) } }
                );

                // Optional delay for smoother UX (e.g., visual feedback)
                await BeamItem_Reset_Delay();

                // Trigger JSON update with beam's PNG and position
                UpdateBeamToJson?.Invoke(sender, null);
            }

            // Remove combo box if it is part of the canvas
            if (BeamHelper._beamCanvas.Children.Contains(comboBox))
            {
                BeamHelper.RemoveItems(deleteButton, addButton, lengthComboBox);
            }
        }
    }
    catch (Exception ex)
    {
        Debug.WriteLine($"Error updating JSON file: {ex.Message}");
    }
}
```

- **`SelectedValue = selectedLength`**: This will contain the value of **Dim3** once the user selects an item. You can then update other properties based on this value.

---

## Summary

- **`DisplayMemberPath`** allows you to specify which property of the data objects should be displayed in the ComboBox dropdown.
- **`SelectedValuePath`** ensures that the selected value is bound to a specific property (in this case, **Dim3**).
- You can use **`SelectedValue`** in the `SelectionChanged` event to perform actions based on the selected **Dim3** value.

---

### Final Thoughts

This approach helps to display more user-friendly data in the UI while retaining the correct underlying values for processing. Whether you're working with numerical values, text labels, or both, WPF’s `DisplayMemberPath` and `SelectedValuePath` make it easy to bind and display data effectively in ComboBoxes.