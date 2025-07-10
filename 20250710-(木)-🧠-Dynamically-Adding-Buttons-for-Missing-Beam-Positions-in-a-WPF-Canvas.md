When working with dynamic layout in WPF, especially in scenarios like drawing structural beams on a `Canvas`, it's important to handle cases where expected layout positions are **missing data**. In this tutorial, we’ll cover how to dynamically **add “ADD” buttons at expected vertical positions** if no beam exists there — allowing the user to add missing beams.

---

## 🧱 Goal

We want to:

* Draw beams at given `TopPosition` values.
* For each expected `TopPosition` (like `40`, `80`, `190`, `230`), if no beam exists at that position, show an `ADD` button.
* Let the user later interact with that button to trigger beam creation.

---

## ✅ Step-by-Step Implementation

### 1. Define All Expected Beam Positions

```csharp
var expectedTopPositions = new List<double> { 40, 80, 190, 230 };
```

These are the vertical positions where you *expect* beams or placeholders to exist.

---

### 2. Render All Beams That Exist

Loop through your list of beam data and draw each beam at its designated position:

```csharp
foreach (var row in data)
{
    if (row.Factor == 0) continue;

    var width = row.Width;
    if (row.Factor != BeamHelper.Factor)
    {
        width = row.Width / row.Factor * BeamHelper.Factor;
    }

    await Beam.CreateBeam<EnvKoukanBeamModel>(
        row.Id,
        row.LeftPosition,
        row.TopPosition,
        width,
        BeamHelper.Factor,
        row.Label,
        row.Deleteable
    );
}
```

---

### 3. Check for Missing Positions and Add “ADD” Buttons

```csharp
foreach (var top in expectedTopPositions)
{
    // Check if this position already has a beam
    bool hasBeamAtPosition = data.Any(d => Math.Abs(d.TopPosition - top) < 0.1);

    if (!hasBeamAtPosition)
    {
        var button = new Button
        {
            Content = "ADD",
            Width = 30,
            Height = 30,
            Tag = top,
            BorderBrush = Brushes.Black,
            BorderThickness = new Thickness(2),
            Background = Brushes.Transparent,
            ToolTip = $"位置 {top} に梁を追加"
        };

        // Position the button to the right of the beam area
        double buttonLeft = 600 + 10; // Example static X position
        double buttonTop = top + (BeamHelper.Factor * 0.5) - 15; // Center vertically

        Canvas.SetLeft(button, buttonLeft);
        Canvas.SetTop(button, buttonTop);

        Beam.beamCanvas.Children.Add(button);

        // Optional: Hook up click event
        button.Click += (s, e) =>
        {
            var btn = (Button)s;
            double topPos = (double)btn.Tag;
            // TODO: Trigger beam creation for this position
        };
    }
}
```

---

### 🧾 Full Method for Reference

```csharp
private async Task DrawAllBeams(List<EnvKoukanBeamModel> data)
{
    if (data == null) return;

    var expectedTopPositions = new List<double> { 40, 80, 190, 230 };

    // 1. Draw existing beams
    foreach (var row in data)
    {
        if (row.Factor == 0) continue;

        var width = row.Width;
        if (row.Factor != BeamHelper.Factor)
        {
            width = row.Width / row.Factor * BeamHelper.Factor;
        }

        await Beam.CreateBeam<EnvKoukanBeamModel>(
            row.Id,
            row.LeftPosition,
            row.TopPosition,
            width,
            BeamHelper.Factor,
            row.Label,
            row.Deleteable
        );
    }

    // 2. Add ADD buttons at missing TopPosition values
    foreach (var top in expectedTopPositions)
    {
        bool hasBeamAtPosition = data.Any(d => Math.Abs(d.TopPosition - top) < 0.1);

        if (!hasBeamAtPosition)
        {
            var button = new Button
            {
                Content = "ADD",
                Width = 30,
                Height = 30,
                Tag = top,
                BorderBrush = Brushes.Black,
                BorderThickness = new Thickness(2),
                Background = Brushes.Transparent,
                ToolTip = $"位置 {top} に梁を追加"
            };

            double buttonLeft = 600 + 10;
            double buttonTop = top + (BeamHelper.Factor * 0.5) - 15;

            Canvas.SetLeft(button, buttonLeft);
            Canvas.SetTop(button, buttonTop);

            Beam.beamCanvas.Children.Add(button);

            button.Click += (s, e) =>
            {
                var btn = (Button)s;
                double topPos = (double)btn.Tag;
                // TODO: trigger adding new beam at topPos
            };
        }
    }

    Beam.DrawPartitionScale(BeamHelper.LengthMax, BeamHelper.Factor);
}
```

---

## 🎯 Summary

* ✅ Beam elements are drawn only if they exist in data.
* ✅ Buttons are only added where beam positions are missing.
* ✅ You get a clean, interactive layout for beam management in WPF.

---

## 💡 Bonus: Ideas for Expansion

| Feature                   | Description                                               |
| ------------------------- | --------------------------------------------------------- |
| 🔍 Highlight nearest beam | When hovering over `ADD`, show ghost beam outline         |
| 🎨 Custom button style    | Use icons or template buttons for visual feedback         |
| 🖱️ Right-click support   | Add context menu to `ADD` button for different beam types |
| 📦 Persist                | Save added beams and redraw on next load                  |

---

# Full Code
```csharp
private async Task DrawAllBeams(List<EnvKoukanBeamModel> data)
{
    if (data == null) return;

    var expectedTopPositions = new List<double> { 40, 80, 190, 230 };

    // 1. First, draw all existing beams
    foreach (var row in data)
    {
        if (row.Factor == 0) continue;

        var width = row.Width;
        if (row.Factor != BeamHelper.Factor)
        {
            width = row.Width / row.Factor * BeamHelper.Factor;
        }

        await Beam.CreateBeam<EnvKoukanBeamModel>(
            row.Id,
            row.LeftPosition,
            row.TopPosition,
            width,
            BeamHelper.Factor,
            row.Label,
            row.Deleteable
        );
    }

    // 2. Then, create buttons for any TopPosition with no existing beam
    foreach (var top in expectedTopPositions)
    {
        // Check if a beam with this TopPosition exists
        bool hasBeamAtPosition = data.Any(d => Math.Abs(d.TopPosition - top) < 0.1);

        if (!hasBeamAtPosition)
        {
            var button = new Button
            {
                Content = "追加",
                Width = 60,
                Height = 30,
                Tag = top, 
                BorderBrush = Brushes.Black,
                BorderThickness = new Thickness(2),
                Background = Brushes.Transparent,
                ToolTip = $"位置 {top} に梁を追加"
            };

            // Position button
            double buttonLeft = 600 + 100; // beam start position + gap
            double buttonTop = top + (BeamHelper.Factor * 0.5) - 15; // center vertically

            Canvas.SetLeft(button, buttonLeft);
            Canvas.SetTop(button, buttonTop);

            Beam.beamCanvas.Children.Add(button);

            // Optional: Add Click event
            button.Click += (s, e) =>
            {
                var btn = (Button)s;
                double topPos = (double)btn.Tag;
                // TODO: trigger adding new beam at `topPos`
            };
        }
    }

    Beam.DrawPartitionScale(BeamHelper.LengthMax, BeamHelper.Factor);
}
```
