## A **professional loading spinner** using XAML and a little animation:

### 1. **Add the Spinner XAML**

In your XAML, add a **Circular Progress Ring** that will serve as the spinner. This is an easy and sleek way to show a loading state.

```xml
<Grid>
	<Border x:Name="LoadingOverlay"
			Background="#80000000"
			Visibility="Collapsed"
			HorizontalAlignment="Stretch"
			VerticalAlignment="Stretch"
			Panel.ZIndex="9999">
		<Grid>
			<ProgressRing x:Name="LoadingSpinner" 
						  IsActive="True"
						  HorizontalAlignment="Center" 
						  VerticalAlignment="Center" 
						  Width="100" 
						  Height="100" 
						  Foreground="White" />
		</Grid>
	</Border>
</Grid>
```

#### Explanation:
- **`ProgressRing`** is a built-in WPF control that displays a circular spinner animation.
- **`IsActive="True"`** makes the spinner start spinning immediately.
- **`Width` and `Height`** control the size of the spinner.
- **`Foreground="White"`** makes the spinner color white for visibility against dark backgrounds.

---

### 2. **Control Spinner Visibility in Code**

When you are doing your heavy task, show the spinner. After the task is complete, hide it.

Here’s the updated method with spinner control:

```csharp
private async Task LoadAndDrawBeamsAsync(EnvKoukannokumiawaseModel selectedItem)
{
    try
    {
        // Show the loading spinner
        LoadingOverlay.Visibility = Visibility.Visible;
        LoadingSpinner.IsActive = true;

        Beam.Visibility = Visibility.Visible;
        DataContext = selectedItem;

        await ClearExistingBeams();
        await InitializeBeamHelper(selectedItem);

        await LoadBeamItemAsync();

        var data = await GetBeamDataByGroupIdAsync(selectedItem.Id);
        DrawAllBeams(data);
    }
    catch (Exception ex)
    {
        Debug.WriteLine($"Error: {ex.Message}");
    }
    finally
    {
        // Hide the loading spinner when the task is done
        LoadingOverlay.Visibility = Visibility.Collapsed;
        LoadingSpinner.IsActive = false;
    }
}
```

#### Explanation:
- **`LoadingOverlay.Visibility = Visibility.Visible;`** makes the spinner visible.
- **`LoadingSpinner.IsActive = true;`** starts the spinning animation.
- After the task completes (in the `finally` block), we hide the spinner by setting **`Visibility.Collapsed`** and stop the animation with **`IsActive = false`**.

---

### 3. **Optional: Customize the Spinner Appearance**

If you want to make the spinner look even cooler, you can modify the appearance of the `ProgressRing` using styles. For example, you could add a color change or adjust the size further.

```xml
<ProgressRing x:Name="LoadingSpinner" 
              IsActive="True"
              HorizontalAlignment="Center" 
              VerticalAlignment="Center" 
              Width="100" 
              Height="100" 
              Foreground="#FF61B6A2" />
```

Here, **`#FF61B6A2`** is a stylish greenish color you can use. You can experiment with colors to match your app's theme!

---

### 4. **Final Result** 🎉

Now, when the `LoadAndDrawBeamsAsync` method runs, users will see a smooth, modern **spinner animation** indicating that data is being loaded. It’s a great user experience improvement! 👏

---
