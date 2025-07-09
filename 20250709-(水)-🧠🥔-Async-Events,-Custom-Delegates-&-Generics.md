Absolutely! Here's a **beautifully structured and professionally styled tutorial** — using clear **titles, icons**, and **simple language** that even a primary school student could follow — while maintaining clean code and explanations suitable for professional developers.

---

# 🏗️ **Building Smarter WPF UserControls with Async Events, Custom Delegates & Generics**

> 🚀 Today, we’re going to learn how to:
>
> * ✅ Refresh the WPF UI instantly
> * ✅ Use non-static events for modular user controls
> * ✅ Create custom event delegates with multiple parameters
> * ✅ Use generic models in shared UserControls like `BeamView.xaml.cs`

Let’s dive in! 🏊‍♂️

---

## 📌 1. 🔄 Force the WPF UI to Refresh Instantly

### 🧠 Why?

Sometimes after changing the size or position of a visual element (like a `beam`), WPF delays the actual **visual update**. If you try to save that beam too soon — it’ll still be in the **old state**! 😱

### ✅ Solution:

```csharp
beamCanvas.UpdateLayout();
Dispatcher.Invoke(() => { }, DispatcherPriority.Render);
```

### 🧪 Example Usage:

```csharp
UpdateBeamWidth(beam, selectedLength, newWidth);
UpdateBeamLabel(selectedLength, label);

// Force the UI to visually refresh *immediately*
beamCanvas.UpdateLayout();
Dispatcher.Invoke(() => { }, DispatcherPriority.Render);

await UpdateBeamToDBAsync?.Invoke(this, null, beam, newWidth, selectedLength, label, newX);
```

🧩 **Explanation:**

* `UpdateLayout()` asks WPF to recalculate layout.
* `Dispatcher.Invoke(..., DispatcherPriority.Render)` forces WPF to finish rendering right now.

---

## 📌 2. ❌ Avoid Using Static Events for UserControls

### ⚠️ Problem:

Using `static` for event declarations causes them to be **shared across all instances**. This leads to bugs like:

* One user control triggering another unexpectedly 😱

### ✅ Solution:

Use **instance events** instead:

```csharp
public event AsyncBeamUpdateEventHandler UpdateBeamToDBAsync; // ✅ not static!
```

---

## 📌 3. 🧠 Create Custom Delegate for Events with Parameters

### 🧩 Problem:

Default event handlers only pass `(object sender, EventArgs e)` — but what if you need to pass extra data like:

* The updated beam 🎯
* New width 📏
* Label 🏷️
* Beam position 📍

### ✅ Solution: Create your own delegate!

```csharp
public delegate Task AsyncBeamUpdateEventHandler(
    object sender, 
    BeamUpdateEventArgs args,
    FrameworkElement beam,
    double? newWidth, 
    double? selectedLength, 
    string? label,
    double newLeft);
```

Then declare your event using it:

```csharp
public event AsyncBeamUpdateEventHandler UpdateBeamToDBAsync;
```

### ✅ Usage:

```csharp
await UpdateBeamToDBAsync?.Invoke(this, null, beam, newWidth, selectedLength, label, newX);
```

> 🏁 Now your event passes **everything needed** to update the database properly!

---

## 📌 4. 🧪 Use Generic Models in Shared UserControls (Like `BeamView.xaml.cs`)

### 👩‍🔧 Scenario:

You have a shared `UserControl` named `BeamView`, and you want it to work with **different data models** like:

* `EnvObikinedaBeamModel`
* `EnvKoukanBeamModel`

### ✅ Solution:

Use a generic method like this:

```csharp
public event RoutedEventHandler AddBeamButtonClickAsync;

private async Task AddBeamButton_Click(object sender, RoutedEventArgs e)
{
    AddBeamButtonClickAsync?.Invoke(sender, e);
}
```

### Then declare this generic method:

```csharp
public async Task AddBeamInternalAsync<T>(object sender, RoutedEventArgs e)
    where T : class, IHasId, IBeamData, new()
{
    try
    {
        if (!IsBeamSelected()) return;

        DisableCanvasInteraction();

        await MoveBeamsToLeftCompact(myTop);
        await CreateAndConfigureBeamAsync<T>();
        await BeamHelper.RemovePreviousUIElements(beamCanvas);
        await UpdateBeamData(sender, e);

        ReCreateBeams?.Invoke(sender, e);
    }
    catch (Exception ex)
    {
        Debug.WriteLine($"Error adding beam: {ex.Message}");
    }
    finally
    {
        EnableCanvasInteraction();
    }
}
```

### 🎯 Usage in Specific UserControls (Like `EnvObikinedanokumiawaseView`):

```csharp
Beam.AddBeamButtonClickAsync += async (s, e) => await AddBeamButtonClick(s, e);

private async Task AddBeamButtonClick(object sender, RoutedEventArgs e)
{
    await Beam.AddBeamInternalAsync<EnvObikinedaBeamModel>(sender, e);
    await UpdateCanvas(); // refresh canvas after adding
}
```

---

## 🧠 Wrap-up: What You’ve Mastered Today

| ✅ Skill                 | 🔍 What It Does                           |
| ----------------------- | ----------------------------------------- |
| Force UI Refresh        | Ensures visuals are updated before saving |
| Instance Events         | Prevents cross-control event confusion    |
| Custom Delegates        | Allows rich parameter passing in events   |
| Generics in UserControl | Share a UI with multiple model types      |

---

# BeamView.xaml.cs
```csharp
using Fw.Models;
using Fw.StaticMenu.DynamicMenuItem.ViewModels;
using System.Diagnostics;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Input;
using Button = System.Windows.Controls.Button;
using Binding = System.Windows.Data.Binding;
using Rectangle = System.Windows.Shapes.Rectangle;
using ComboBox = System.Windows.Controls.ComboBox;
using Point = System.Windows.Point;
using System.Windows.Shapes;
using MouseEventArgs = System.Windows.Input.MouseEventArgs;
using Application = System.Windows.Application;
using System.Threading.Tasks;
using System.Windows.Threading;
using System.Text.RegularExpressions;
using System.Windows.Media;
using Brushes = System.Windows.Media.Brushes;
using Brush = System.Windows.Media.Brush;
using Fw.Helpers;
using Livet;


namespace Fw.StaticMenu.DynamicMenuItem.Views
{
    public partial class BeamView : System.Windows.Controls.UserControl
    {
        private dynamic viewModel;
        private EnvViewModel<EnvKoukanModel> viewModelKoukan;
        private EnvViewModel<EnvKihonbuzaiModel> viewModelKihonbuzai;

        private static Button deleteButton, addButton;
        private static ComboBox lengthComboBox;

        private double newLeft, newTop, myTop;
        private double remainGap = 0.0;

        

        //public delegate Task AsyncBeamUpdateEventHandler(object sender, BeamUpdateEventArgs e);
        
        
        public delegate Task AsyncBeamUpdateEventHandler(
            object sender, 
            BeamUpdateEventArgs args,
            FrameworkElement beam,
            double? newWidth, 
            double? selectedLength, 
            string? label,
            double newLeft);
        public event AsyncBeamUpdateEventHandler UpdateBeamToDBAsync;
        public event RoutedEventHandler ReCreateBeams;
        public event RoutedEventHandler AddBeamButtonClickAsync;

        public event RoutedEventHandler DeleteBeamButtonClickAsync;

        public delegate Task AsyncBeamSelectionHandler(object sender, MouseButtonEventArgs e);
        public event AsyncBeamSelectionHandler? HandleBeamSelectionAsync;


        private string TopSectionTitle;
        private string BottomSectionTitle;
        private Type Model;

        /// <summary>
        /// Initializes the EnvKoukanBeamView.
        /// - Sets up the ViewModels, BeamHelper, and event handlers.
        /// </summary>
        public BeamView()
        {
            InitializeComponent();

        }
        public void InitBeamView(dynamic viewModel, string TopSectionTitle, string BottomSectionTitle)
        {
            try
            {
                InitializeViewModels(viewModel, TopSectionTitle, BottomSectionTitle);
                ConfigureBeamHelper();
                AttachEventHandlers();
            }
            catch (Exception ex)
            {
                Debug.WriteLine($"Error initializing EnvKoukanBeamView: {ex.Message}");
            }
        }
        /// <summary>
        /// Initializes the ViewModels for different data models used in the application.
        /// - This includes initializing the ViewModel for EnvKoukan, EnvKoukanBeam, and EnvKihonbuzai.
        /// </summary>
        private async Task InitializeViewModels(dynamic viewModel, string TopSectionTitle, string BottomSectionTitle)
        {
            await BeamHelper.RemovePreviousUIElements(beamCanvas);
            this.viewModel = viewModel;
            this.TopSectionTitle = TopSectionTitle;
            this.BottomSectionTitle = BottomSectionTitle;
            viewModelKoukan = new EnvViewModel<EnvKoukanModel>((string)Application.Current.Resources["str_koukan"]);
            viewModelKihonbuzai = new EnvViewModel<EnvKihonbuzaiModel>();
        }
        /// <summary>
        /// Configures the BeamHelper for use in the application.
        /// - Sets the specification to "KoukanBeam", associates the appropriate ViewModel, and initializes the BeamHelper.
        /// </summary>
        private void ConfigureBeamHelper()
        {
            BeamHelper.Spec = (string)Application.Current.Resources["str_potatoBeam"];
            BeamHelper.viewModel = viewModel;
            BeamHelper.Initialize(beamCanvas);
        }
        /// <summary>
        /// Attaches event handlers to the BeamHelper for handling beam interaction events.
        /// </summary>
        private void AttachEventHandlers()
        {
            BeamHelper.Beam_MouseMove += async (s, e) => await Beam_MouseMove(s, e);
            BeamHelper.Beam_MouseUp += async (s, e) => await Beam_MouseUp(s, e);
            BeamHelper.Beam_MouseLeftButtonDown += Beam_MouseLeftButtonDown;
            BeamHelper.Beam_MouseRightButtonDown += async (s, e) => await Beam_MouseRightButtonDown(s, e);
        }
        /// <summary>
        /// Handles the right mouse button down event for beams.
        /// - Removes any existing UI elements and creates new UI elements at the mouse position.
        /// </summary>
        private async Task Beam_MouseRightButtonDown(object sender, MouseButtonEventArgs e)
        {
            beamCanvas.IsEnabled = false;
            try
            {
                await BeamHelper._clickLock.WaitAsync();
                await BeamHelper.RemovePreviousUIElements(beamCanvas);
                Point mousePosition = e.GetPosition(beamCanvas);

                if (sender is Rectangle beam)
                {
                    var a = BeamHelper.beamLabels[beam];
                    BeamHelper.Label = a.Text;
                }
                CreateUIElements(mousePosition);
            }
            finally
            {
                BeamHelper._clickLock.Release();
                beamCanvas.IsEnabled = true;
            }
        }

        /// <summary>
        /// Creates UI elements like the length ComboBox, add button, and delete button at the specified mouse position.
        /// </summary>
        /// <param name="mousePosition">The position at which the UI elements should be placed.</param>
        /// <returns>A task that completes the creation of the UI elements asynchronously.</returns>
        private async Task CreateUIElements(Point mousePosition)
        {
            await CreateLengthComboBox(mousePosition);
            addButton = new Button
            {
                Content = (string)Application.Current.Resources["str_tsuika"],
                Width = 60,
                Height = 30,
                Visibility = Visibility
            };
            addButton.Height = 0;
            if (remainGap > 0)
            {
                CreateAddButton(mousePosition);
                addButton.Height = 30;
            }
            CreateDeleteButton(mousePosition);
        }
        /// <summary>
        /// Draws partition scale markers on the beam canvas.
        /// - Clears existing ellipses and adds new dots at intervals based on the given length and factor.
        /// </summary>
        /// <param name="lengthMax">The maximum length of the beam.</param>
        /// <param name="factor">The scaling factor for the beam.</param>
        public void DrawPartitionScale(double lengthMax, double factor)
        {
            ClearEllipses();

            for (double pos = (300 * factor) - 5; pos <= lengthMax * factor; pos += 600 * factor)
                AddDotsAt(pos);
        }
        /// <summary>
        /// Clears all ellipse elements (dots) from the beam canvas.
        /// </summary>
        private void ClearEllipses() =>
            beamCanvas.Children
                .OfType<Ellipse>()
                .ToList()
                .ForEach(e => beamCanvas.Children.Remove(e));
        /// <summary>
        /// Adds dots at the specified position on the beam canvas.
        /// - Adds dots at two vertical positions (top and bottom) based on the provided X-coordinate.
        /// </summary>
        /// <param name="x">The X-coordinate where the dots should be placed.</param>
        private void AddDotsAt(double x)
        {
            AddDot(x, 65);   // Top
            AddDot(x, 215);  // Bottom
        }
        /// <summary>
        /// Adds a single dot (ellipse) at the specified position on the beam canvas.
        /// </summary>
        /// <param name="x">The X-coordinate of the dot.</param>
        /// <param name="y">The Y-coordinate of the dot.</param>
        private void AddDot(double x, double y)
        {
            var dot = new Ellipse { Style = (Style)FindResource("EllipseStyle") };
            Canvas.SetLeft(dot, x);
            Canvas.SetTop(dot, y);
            beamCanvas.Children.Add(dot);
        }
        /// <summary>
        /// Creates a beam with the specified parameters and assigns a unique name.
        /// </summary>
        /// <param name="id">Unique ID for the beam.</param>
        /// <param name="leftPosition">The X position on the canvas.</param>
        /// <param name="topPosition">The Y position on the canvas.</param>
        /// <param name="width">The visual width of the beam.</param>
        /// <param name="factor">Scaling factor to apply.</param>
        /// <param name="label">Text label associated with the beam.</param>
        /// <param name="deleteable">Flag indicating whether the beam can be deleted (0 = false, 1 = true).</param>
        public async Task CreateBeam<T>(long id, double leftPosition, double topPosition, double width, double factor, string label, int deleteable) where T : class, IHasId, IBeamData, new()
        {
            try
            {

                // Create the beam asynchronously, but block here to wait for completion
                await BeamHelper.CreateBeamAsync<T>(
                    id: id,
                    leftPosition: leftPosition,
                    topPosition: topPosition,
                    width: width,
                    height: 20,
                    factor: factor,
                    label: label,
                    deleteable: deleteable,
                    insertToDatabase: false
                );

                // Assign a unique name for identification (Important if you removed it you will not able to update the json data)
                BeamHelper.newBeam.Name = $"PotatoBeam_{id}";
            }
            catch (Exception ex)
            {
                Debug.WriteLine($"Error creating beam: {ex.Message}");

            }
        }
        /// <summary>
        /// Creates a ComboBox near the mouse to select beam length. 
        /// Filters values from JSON data and binds to the ComboBox.
        /// </summary>
        private async Task CreateLengthComboBox(Point mousePosition)
        {
            try
            {
                CleanupPreviousComboBox();
                InitializeComboBox(mousePosition);

                double sangiLength = await GetSangiLengthAsync();
                await viewModelKoukan.LoadDataFromDataBaseToDataListAsync();

                SetComboBoxItems(sangiLength);
                BeamHelper._beamCanvas.Children.Add(lengthComboBox);
            }
            catch (Exception ex)
            {
                HandleComboBoxError(ex);
            }
        }
        /// <summary>
        /// This method cleans up the previously created ComboBox (`lengthComboBox`) by removing it from the canvas 
        /// and resetting the reference to null. It ensures that any existing ComboBox is removed before a new one 
        /// is created, preventing multiple ComboBoxes from overlapping on the canvas.
        /// </summary>
        private void CleanupPreviousComboBox()
        {
            if (lengthComboBox == null) return;

            BeamHelper._beamCanvas.Children.Remove(lengthComboBox);
            lengthComboBox = null;
        }
        /// <summary>
        /// Initializes a new ComboBox (`lengthComboBox`) with specified width, height, and display settings. 
        /// It positions the ComboBox on the canvas at a specific location determined by the provided `position` parameter. 
        /// The ComboBox is configured to handle selection changes via the `LengthComboBox_SelectionChanged` event handler.
        /// </summary>
        /// <param name="position">The position on the canvas where the ComboBox should be placed.</param>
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
        /// <summary>
        /// Asynchronously retrieves the `SangiSaicho` value from the database. This value represents a predefined beam length
        /// (sangi length) that can be used in further calculations or as a default option when populating the ComboBox.
        /// It fetches the data from a model (`EnvKihonbuzaiModel`) that contains this value and returns the result.
        /// </summary>
        /// <returns>A task that returns the `SangiSaicho` value (beam length) retrieved from the database, or 0 if no value is found.</returns>
        private async Task<double> GetSangiLengthAsync()
        {
            var result = await viewModelKihonbuzai.LoadDataFromDatabaseToTempDb<EnvKihonbuzaiModel>(x => x.Id == 1);
            return result.FirstOrDefault()?.SangiSaicho ?? 0.0;
        }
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
            sangiLength = sangiLength / 1000;
            try
            {
                // Ensure that selectedBeam exists
                if (BeamHelper.selectedBeam == null)
                {
                    Console.WriteLine("[Warning] No selected beam found. ComboBox will not be populated.");
                    return;
                }

                // Get key parameters for calculation
                var (availableWidth, gap, factor, selectedItemWidth, myTop) = CalculateBeamLayoutParameters(sangiLength);

                //Console.WriteLine($"[Info] Available beam width: {availableWidth}");

                var items = new List<EnvKoukanModel>();

                // Try to add user-defined sangiLength if it fits
                if (sangiLength > 0)
                {
                    TryAddSangiItem(items, sangiLength, availableWidth, factor, gap);
                }

                var availablespace = selectedItemWidth + gap;
                double roundedUp = Math.Ceiling(availablespace);
                // Get the filtered list and apply additional condition
                var filteredItems = GetFilteredDataList()
                    .Where(item => item.Dim3 <= roundedUp)
                    .ToList();


                // Convert Dim3 to millimeters (divide by 1000)
                foreach (var item in filteredItems)
                {
                    item.Dim3 = item.Dim3 / 1000;
                }


                // Append the filtered items
                items.AddRange(filteredItems);

                // Set the ComboBox source
                lengthComboBox.ItemsSource = items;
            }
            catch (Exception ex)
            {
                // Log error to console (or replace with real logger if available)
                Console.WriteLine($"[Error] Failed to populate ComboBox items: {ex.Message}");
            }
        }
        /// <summary>
        /// Calculates key layout parameters for determining whether a beam of a specified length (`sangiLength`) 
        /// can fit into the available space on the canvas. It calculates the total width of all beams at the same 
        /// horizontal level, the width of the selected beam, and the remaining space available on the canvas. 
        /// The method also factors in scaling and available space for the new beam.
        /// </summary>
        /// <param name="sangiLength">The requested beam length to evaluate for fitting within the available space.</param>
        /// <returns>A tuple containing the available width, gap, scaling factor, selected beam width, and the Y-axis position of the selected beam.</returns>
        private (double availableWidth, double gap, double factor, double selectedItemWidth, double myTop) CalculateBeamLayoutParameters(double sangiLength)
        {
            double factor = BeamHelper.Factor;
            myTop = Canvas.GetTop(BeamHelper.selectedBeam);
            double totalBeamWidth = CalculateTotalBeamWidth(myTop);
            double selectedItemWidth = BeamHelper.selectedBeam.Width / factor;
            double gap = (BeamHelper.LengthMax * 1000) - (totalBeamWidth / factor);
            double availableWidth = BeamHelper.LengthMax - (totalBeamWidth / factor) - sangiLength + selectedItemWidth;

            if (gap >= 0)
                remainGap = gap;

            return (availableWidth, gap, factor, selectedItemWidth, myTop);
        }
        /// <summary>
        /// Calculates the total beam width of all beams located at the same Y-coordinate (myTop) 
        /// on the canvas, including the selected beam.
        /// </summary>
        /// <param name="myTop">The Y position of the selected beam.</param>
        /// <returns>The total beam width in pixels (not yet divided by factor).</returns>
        private double CalculateTotalBeamWidth(double myTop)
        {
            return BeamHelper._beamCanvas.Children.OfType<Rectangle>()
                .Where(beam => beam != BeamHelper.selectedBeam && Math.Abs(Canvas.GetTop(beam) - myTop) < 0.1)
                .Sum(beam => beam.Width) + BeamHelper.selectedBeam.Width;
        }
        /// <summary>
        /// Attempts to add a new Sangi item based on the available space, taking into account the existing beam width and gap.
        /// </summary>
        /// <param name="items">The list of existing items to which the new item will be added.</param>
        /// <param name="sangiLength">The length of the new Sangi item to be added.</param>
        /// <param name="availableWidth">The remaining available width where the Sangi item could fit.</param>
        /// <param name="factor">The factor used to adjust the beam width for certain conditions.</param>
        /// <param name="gap">The gap available for reusing the existing beam's space.</param>
        private void TryAddSangiItem(List<EnvKoukanModel> items, double sangiLength, double availableWidth, double factor, double gap)
        {
            double newWidth;
            gap = gap / 1000;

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
                        ? gap + (BeamHelper.selectedBeam.Width / 1000 / factor)  // Case 2: Partial reuse of beam space
                        : sangiLength)                                    // Case 3: Full item can fit in gap
                    : BeamHelper.selectedBeam.Width / factor / 1000;             // Case 4: No space available, fallback to factor width
            }

            items.Add(CreateSangiItem(newWidth));
        }
        /// <summary>
        /// Checks if the provided beam length (`length`) is valid based on the maximum allowable length defined in `BeamHelper.LengthMax`.
        /// The method returns `true` if the length is less than `BeamHelper.LengthMax` and `false` otherwise.
        /// </summary>
        /// <param name="length">The beam length to check for validity.</param>
        /// <returns>A boolean indicating whether the beam length is valid.</returns>
        private bool IsValidLength(double length) => length < BeamHelper.LengthMax;
        /// <summary>
        /// Creates a new `EnvKoukanModel` instance representing a beam of length `length` with the title "桟木" (which means 'beam'). 
        /// The `Dim3` property is set to the provided length.
        /// </summary>
        /// <param name="length">The length of the beam represented by the new `EnvKoukanModel` instance.</param>
        /// <returns>A new `EnvKoukanModel` object with the provided length and the title "桟木".</returns>
        private EnvKoukanModel CreateSangiItem(double length) => new()
        {
            Title = (string)Application.Current.Resources["str_sangi"],
            Dim3 = length
        };
        /// <summary>
        /// Retrieves a filtered list of `EnvKoukanModel` items from the `viewModelKoukan.DataList` where each item's `Dim3` value 
        /// is valid (i.e., less than `BeamHelper.LengthMax`), based on the `IsValidLength` method.
        /// </summary>
        /// <returns>A filtered list of `EnvKoukanModel` items that have a valid `Dim3` value (i.e., `Dim3` < `BeamHelper.LengthMax`).</returns>
        private IEnumerable<EnvKoukanModel> GetFilteredDataList() =>
            viewModelKoukan.DataList.Where(d => IsValidLength(d.Dim3.Value/1000));
        /// <summary>
        /// Handles errors that may occur during the creation or interaction with the ComboBox. 
        /// If the exception is an `ArgumentException`, it logs a specific error message related to canvas issues.
        /// Otherwise, it logs a generic error message indicating that an error occurred while creating the `LengthComboBox`.
        /// </summary>
        /// <param name="ex">The exception that occurred during the ComboBox operation.</param>
        private void HandleComboBoxError(Exception ex)
        {
            Debug.WriteLine(ex is ArgumentException
                ? $"Canvas error: {ex.Message}"
                : $"Error creating LengthComboBox: {ex.Message}");
        }
        /// <summary>
        /// Creates and positions an "Add Beam" button (`addButton`) on the canvas at the specified `mousePosition`. 
        /// The button is positioned relative to the current mouse position and the height of the `lengthComboBox`.
        /// It also attaches a click event handler to the button (`AddBeamButton_Click`) and adds the button to the canvas.
        /// </summary>
        /// <param name="mousePosition">The mouse position on the canvas where the button will be placed.</param>
        private void CreateAddButton(Point mousePosition)
        {
            try
            {
                Canvas.SetLeft(addButton, mousePosition.X + 5);
                Canvas.SetTop(addButton, mousePosition.Y - 50 + lengthComboBox.Height + 5);

                addButton.Click -= async (s, e) => await AddBeamButton_Click(s, e);
                addButton.Click += async (s, e) => await AddBeamButton_Click(s, e);
                BeamHelper._beamCanvas.Children.Add(addButton);
            }
            catch (Exception ex)
            {
                Debug.WriteLine($"Error adding beam: {ex.Message}");
                //MessageBox.Show("Failed to add a beam. Please try again.", "Error", MessageBoxButton.OK, MessageBoxImage.Error);
            }
        }
        /// <summary>
        /// Creates and displays a delete button near the selected beam if it's marked as deletable.
        /// </summary>
        private void CreateDeleteButton(Point mousePosition)
        {
            try
            {
                if (!IsDeletable()) return;

                InitializeDeleteButton();
                PositionDeleteButton(mousePosition);
                RegisterDeleteEvent();
                AddDeleteButtonToCanvas();
            }
            catch (Exception ex)
            {
                Debug.WriteLine($"Error creating delete button: {ex.Message}");
            }
        }
        /// <summary>
        /// Checks whether the currently selected beam can be deleted. 
        /// The method returns `true` if the selected beam's `Tag` property is not a boolean or if it is `true`.
        /// It returns `false` if the `Tag` property is set to `false`.
        /// </summary>
        /// <returns>A boolean indicating whether the selected beam is deletable (based on the `Tag` value).</returns>
        private bool IsDeletable()
        {
            return BeamHelper.selectedBeam.Tag is not bool tag || tag;
        }
        /// <summary>
        /// Initializes the delete button (`deleteButton`) with predefined properties:
        /// - The content of the button is set to "削除" (which means 'Delete' in Japanese).
        /// - The button width is set to 60, and the height is set to 30.
        /// </summary>
        private void InitializeDeleteButton()
        {
            deleteButton = new Button
            {
                Content = (string)Application.Current.Resources["str_sakujyo"],
                Width = 60,
                Height = 30,
                Visibility = Visibility
            };
        }
        /// <summary>
        /// Positions the delete button (`deleteButton`) on the canvas at the specified `mousePosition`.
        /// - Ensures the mouse position is valid (not NaN).
        /// - Dynamically calculates the top offset based on the current mouse position, the height of the `lengthComboBox`, 
        ///   and the `addButton` to ensure the delete button appears in the correct location without overlapping other UI elements.
        /// - Sets the position of the delete button on the canvas.
        /// </summary>
        /// <param name="mousePosition">The position where the delete button will be placed, based on the mouse cursor.</param>
        private void PositionDeleteButton(Point mousePosition)
        {
            try
            {
                // Ensure mouse position is valid (in case there is any unexpected behavior)
                if (double.IsNaN(mousePosition.X) || double.IsNaN(mousePosition.Y))
                {
                    throw new ArgumentException("Invalid mouse position.");
                }

                // Calculate the top offset dynamically, ensuring it doesn’t go off-screen
                double topOffset = mousePosition.Y - 50 + lengthComboBox.Height + addButton.Height + 10;

                // Set the delete button position on the canvas
                Canvas.SetLeft(deleteButton, mousePosition.X + 5);
                Canvas.SetTop(deleteButton, topOffset);
            }
            catch (ArgumentException ex)
            {
                // Handle specific argument issues, such as invalid mouse position
                Debug.WriteLine($"Error in PositionDeleteButton: {ex.Message}");
            }
            catch (Exception ex)
            {
                // Catch any other unforeseen errors
                Debug.WriteLine($"Unexpected error in PositionDeleteButton: {ex.Message}");
            }
        }
        /// <summary>
        /// Registers the `Click` event handler for the `deleteButton`. 
        /// When the delete button is clicked, the `DeleteButton_Click` method will be executed to handle the deletion of the selected beam.
        /// </summary>
        private void RegisterDeleteEvent()
        {
            deleteButton.Click -= async (s, e) => DeleteButton_Click(s, e);
            deleteButton.Click += async (s, e) => DeleteButton_Click(s, e);
        }
        /// <summary>
        /// Adds the `deleteButton` to the canvas (`BeamHelper._beamCanvas`). 
        /// This makes the delete button visible and interactive on the user interface.
        /// </summary>
        private void AddDeleteButtonToCanvas()
        {
            BeamHelper._beamCanvas.Children.Add(deleteButton);
        }
        /// <summary>
        /// Handles the Add Beam button click.
        /// Creates a new beam with given parameters, updates its name, resets state,
        /// and triggers JSON export logic.
        /// </summary>
        private async Task AddBeamButton_Click(object sender, RoutedEventArgs e)
        {
            AddBeamButtonClickAsync?.Invoke(sender, e);
        }

        public async Task AddBeamInternalAsync<T>(object sender, RoutedEventArgs e)where T : class, IHasId, IBeamData, new()
        {
            try
            {
                if (!IsBeamSelected()) return;

                DisableCanvasInteraction();

                await MoveBeamsToLeftCompact(myTop);
                await CreateAndConfigureBeamAsync<T>();
                await BeamHelper.RemovePreviousUIElements(beamCanvas);
                await UpdateBeamData(sender, e);

                ReCreateBeams?.Invoke(sender, e);
            }
            catch (Exception ex)
            {
                Debug.WriteLine($"Error adding beam: {ex.Message}");
            }
            finally
            {
                EnableCanvasInteraction();
            }
        }



        public async Task ClearAllBeams()
        {
            await BeamHelper.ClearExistingBeams(beamCanvas);

            if (BeamHelper._beamCanvas == null) return;

            for (int i = BeamHelper._beamCanvas.Children.Count - 1; i >= 0; i--)
            {
                var child = BeamHelper._beamCanvas.Children[i];
                if (child is Rectangle)
                {
                    BeamHelper._beamCanvas.Children.RemoveAt(i);
                }
            }

            await BeamHelper.ClearExistingBeams(BeamHelper._beamCanvas);
        }

        /// <summary>
        /// Checks if there is a selected beam in the canvas. 
        /// This method simply verifies whether `BeamHelper.selectedBeam` is not `null`.
        /// </summary>
        /// <returns>A boolean value indicating whether a beam is selected (`true` if selected, `false` otherwise).</returns>
        private bool IsBeamSelected() => BeamHelper.selectedBeam != null;
        /// <summary>
        /// Asynchronously creates a new beam on the canvas and configures its properties.
        /// - It first calculates the available space and width for the new beam based on the existing beams and layout.
        /// - Then, it calculates the left position and uses the `BeamHelper.CreateBeamAsync` method to create a new beam with specified dimensions and properties.
        /// - The beam is labeled "Potato" and marked as deletable.
        /// </summary>
        /// <returns>A task that represents the asynchronous creation and configuration of a new beam.</returns>
        private async Task CreateAndConfigureBeamAsync<T>() where T : class, IHasId, IBeamData, new()
        {
            var (availableWidth, gap, factor, selectedItemWidth, myTop) = CalculateBeamLayoutParameters(0);

            double newWidth = Math.Min(gap * factor, BeamHelper.selectedBeam.Width);
            double leftPosition = BeamHelper.LengthMax * 1000 * factor - newWidth;

            //string labelText = BeamHelper.ExtractBeamLabel(BeamHelper.Label);
            string label = BeamHelper.Label; //BeamHelper.FormatLabel(labelText, gap, selectedItemWidth);
            if (gap < selectedItemWidth)
            {
                string labelText = (string)Application.Current.Resources["str_sangi"];
                label = BeamHelper.FormatLabel(labelText, gap, selectedItemWidth);
            }
            await BeamHelper.CreateBeamAsync<T>(
                id: BeamHelper.TargetBeamID,
                leftPosition: leftPosition,
                topPosition: BeamHelper.topPosition,
                width: newWidth,
                height: 20,
                factor: BeamHelper.Factor,
                label: label,
                deleteable: 1,
                insertToDatabase: true
            );

            BeamHelper.newBeam.Name = $"PotatoBeam_{BeamHelper.TargetBeamID}";
        }

        /// <summary>
        /// Moves all beams located at the specified `myTop` (Y position) to the left in a compact manner.
        /// - Similar to `MoveBeamsToRightCompact`, but this method moves the beams to the left sequentially.
        /// - Each beam’s position is updated in the UI and JSON, and its animation is controlled by the specified duration.
        /// </summary>
        /// <param name="myTop">The Y position of the beams to be moved.</param>
        /// <param name="durationSeconds">The duration (in seconds) for each beam's animation.</param>
        /// <returns>A task representing the asynchronous operation to move the beams.</returns>
        private async Task MoveBeamsToLeftCompact(double myTop, double durationSeconds = 0.3)
        {
            var beams = GetBeamsAtTop(myTop);
            if (beams.Count == 0) return;

            // Initialize the position for the farthest left position (could be 0 or other initial value)
            double nextLeft = 0; // Or BeamHelper.LengthMax * BeamHelper.Factor, depending on your layout
            for (int i = 0; i < beams.Count; i++) // Loop through beams from the left side to the right side
            {
                var beam = beams[i];
                newLeft = CalculateNewLeft(beam, nextLeft); // Calculate new position based on the left
                await UpdateBeamLabelPositionOnUIThread(beam);
                await BeamHelper.AnimateCanvasLeftAsync(beam, newLeft, durationSeconds);
                await UpdateBeamPositionToDB(beam);
                nextLeft = newLeft + beam.Width; // Update the nextLeft for the next beam's position
            }
            await Dispatcher.Yield(DispatcherPriority.Background);
        }
        /// <summary>
        /// Retrieves all beams at a specific `myTop` (Y position) from the canvas. 
        /// - The method filters the beams by checking if their top position is approximately equal to `myTop`.
        /// - It sorts the beams based on their safe right position to determine the order of processing.
        /// </summary>
        /// <param name="myTop">The Y position to search for beams.</param>
        /// <returns>A list of `Rectangle` objects representing the beams at the specified Y position, ordered by their safe right position.</returns>
        private List<Rectangle> GetBeamsAtTop(double myTop)
        {
            return BeamHelper._beamCanvas.Children.OfType<Rectangle>()
                .Where(beam => Math.Abs(Canvas.GetTop(beam) - myTop) < 0.1)
                .OrderBy(beam => BeamHelper.GetSafeRight(beam))
                .ToList();
        }
        /// <summary>
        /// Calculates the new left position for a beam, moving it towards the left side.
        /// - The method returns the `nextLeft` value as the new left position for the beam.
        /// </summary>
        /// <param name="beam">The beam whose position is being calculated.</param>
        /// <param name="nextLeft">The current left position, from which the beam will be moved.</param>
        /// <returns>The calculated new left position for the beam.</returns>
        private double CalculateNewLeft(Rectangle beam, double nextLeft)
        {
            return nextLeft;  // Calculate new position moving leftward
        }
        /// <summary>
        /// Ensures that the beam label's position is updated on the UI thread.
        /// - This method invokes `BeamHelper.UpdateBeamLabelPosition` on the UI thread to update the label position of a beam.
        /// </summary>
        /// <param name="beam">The beam whose label position is being updated.</param>
        /// <returns>A task representing the asynchronous operation to update the beam label.</returns>
        private async Task UpdateBeamLabelPositionOnUIThread(Rectangle beam)
        {
            // Ensure this runs on the UI thread
            Application.Current.Dispatcher.Invoke(() =>
            {
                BeamHelper.UpdateBeamLabelPosition(beam, newLeft);
            });
        }
        /// <summary>
        /// Updates the beam's position and synchronizes the change with the backend JSON.
        /// - This method updates the visual position of the beam, handles any UI feedback, 
        ///   and then triggers the event to update the beam's data in JSON.
        /// </summary>
        /// <param name="beam">The beam whose position is being updated.</param>
        /// <returns>A task representing the asynchronous operation to update the beam's position and JSON data.</returns>
        private async Task UpdateBeamPositionToDB(Rectangle beam)
        {
            ResetBeamVisualFeedback(beam);
            await BeamHelper.RemovePreviousUIElements(beamCanvas);
            var args = new BeamUpdateEventArgs(UIElement.MouseLeftButtonDownEvent, beam);
            await UpdateBeamToDBAsync?.Invoke(this, args, beam, null, null, null, newLeft);

            //await UpdateBeamDatabaseAsync(beam, null, null, null, newLeft); // update beam
        }
        /// <summary>
        /// Updates the selected beam's position on the canvas based on a new mouse position.
        /// - The method calculates the new left and top positions, ensuring the new position is constrained within the layout bounds.
        /// - It updates both the beam's visual position and its label position on the UI.
        /// </summary>
        /// <param name="position">The new position where the beam should be moved.</param>
        /// <returns>A task representing the asynchronous operation to update the beam's position and label on the canvas.</returns>
        private async Task UpdateBeamPosition(Point position)
        {
            newLeft = BeamHelper.CalculateNewLeftPosition(position);
            newTop = BeamHelper.initialTop;

            newLeft = BeamHelper.ApplyHorizontalConstraints(newLeft, BeamHelper.selectedBeam.Width, newTop);
            await BeamHelper.UpdateBeamPositionOnCanvas(newLeft, newTop);
            await BeamHelper.UpdateBeamLabelPosition(BeamHelper.selectedBeam, newLeft);
        }
        /// <summary>
        /// Handles the mouse move event to drag the selected beam, updating its position on the canvas and adjusting its label position.
        /// </summary>
        private async Task Beam_MouseMove(object sender, MouseEventArgs e)
        {
            try
            {
                if (!IsDraggingBeam(e)) return;

                Point position = GetMousePosition(e);
                UpdateBeamPosition(position);
            }
            catch (Exception ex)
            {
                Debug.WriteLine($"Error moving beam: {ex.Message}");
            }
        }
        /// <summary>
        /// Checks if the beam is being dragged by verifying if the left mouse button is pressed 
        /// and a beam is currently selected.
        /// </summary>
        /// <param name="e">The mouse event argument.</param>
        /// <returns>True if the left mouse button is pressed and a beam is selected, otherwise false.</returns>
        private bool IsDraggingBeam(MouseEventArgs e) =>
            e.LeftButton == MouseButtonState.Pressed && BeamHelper.selectedBeam != null;
        /// <summary>
        /// Gets the mouse position relative to the beam canvas.
        /// </summary>
        /// <param name="e">The mouse event argument.</param>
        /// <returns>The position of the mouse relative to the beam canvas.</returns>
        private Point GetMousePosition(MouseEventArgs e) =>
            e.GetPosition(BeamHelper._beamCanvas);
        /// <summary>
        /// Handles the selection change of the length combo box, updates the selected beam's width, and updates the JSON file.
        /// </summary>
        private async Task LengthComboBox_SelectionChanged(object sender, SelectionChangedEventArgs e)
        {
            try
            {

                if (!TryExtractSelection(sender, out var comboBox, out var selectedItem, out var beam)) return;

                // Disable interaction temporarily
                DisableCanvasInteraction();

                double selectedLength = selectedItem.Dim3 ?? 0;
                if (selectedLength > 0)
                {
                    double newWidth = selectedLength * BeamHelper.Factor * 1000;
                    string label = selectedItem.Title;

                    var beams = GetBeamsAtTop(myTop);

                    var newX = await ReserveSpaceForBeamResize(beams, BeamHelper.selectedBeam, newWidth);

                    UpdateBeamWidth(beam, selectedLength, newWidth);
                    UpdateBeamLabel(selectedLength, label);

                    // Force the UI to refresh immediately
                    beamCanvas.UpdateLayout();
                    Dispatcher.Invoke(() => { }, DispatcherPriority.Render);

                    await BeamHelper.RemovePreviousUIElements(beamCanvas);

                    await UpdateBeamToDBAsync?.Invoke(this, null, beam, newWidth, selectedLength, label, newX);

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
        /// <summary>
        /// Disables interactions with the beam canvas, showing a loading overlay and spinner 
        /// to indicate that the operation is in progress.
        /// </summary>
        public void DisableCanvasInteraction()
        {

            LoadingOverlay.Visibility = Visibility.Visible;
            LoadingSpinner.IsActive = true;

            if (beamCanvas != null)
            {
                beamCanvas.IsEnabled = false;
            }
        }
        /// <summary>
        /// Re-enables interactions with the beam canvas and hides the loading overlay and spinner.
        /// </summary>
        public void EnableCanvasInteraction()
        {
            LoadingOverlay.Visibility = Visibility.Collapsed;
            LoadingSpinner.IsActive = false;

            if (beamCanvas != null)
            {
                beamCanvas.IsEnabled = true;
            }

        }
        /// <summary>
        /// Reserves space for the resizing of a beam by aligning other beams sequentially 
        /// and ensuring there is enough space for the target beam.
        /// </summary>
        /// <param name="beams">The list of beams to consider for alignment.</param>
        /// <param name="targetBeam">The target beam to resize.</param>
        /// <param name="newWidth">The new width of the target beam.</param>
        /// <returns>A task representing the asynchronous operation.</returns>
        private async Task<double> ReserveSpaceForBeamResize(List<Rectangle> beams, Rectangle targetBeam, double newWidth)
        {
            if (targetBeam == null) return 0;

            double canvasRight = BeamHelper.LengthMax * BeamHelper.Factor * 1000;
            double targetLeft = BeamHelper.GetSafeLeft(targetBeam);

            var leftBeams = beams.Where(b => BeamHelper.GetSafeLeft(b) < targetLeft).ToList();
            var rightBeams = beams.Where(b => BeamHelper.GetSafeLeft(b) > targetLeft).ToList();

            // Project functions
            Func<double, double, double> leftProject = (start, width) => start;
            Func<double, double, double> rightProject = (start, width) => start - width;

            double leftBoundary = await AlignBeamsSequentially(leftBeams, 0, leftProject, isLeftAligned: true);
            double rightBoundary = await AlignBeamsSequentially(rightBeams.OrderByDescending(BeamHelper.GetSafeLeft).ToList(), canvasRight, rightProject, isLeftAligned: false);

            double centeredLeft = leftBoundary + (rightBoundary - leftBoundary - newWidth) / 2;
            await MoveBeamTo(targetBeam, centeredLeft);

            return centeredLeft;
        }
        /// <summary>
        /// Aligns a list of beams sequentially by updating their positions based on the given start point 
        /// and projection function. The alignment can be left or right based on the parameter.
        /// </summary>
        /// <param name="beams">The list of beams to align.</param>
        /// <param name="startLeft">The starting position for alignment.</param>
        /// <param name="project">The projection function used to calculate new positions.</param>
        /// <param name="isLeftAligned">Indicates if the alignment should be left or right.</param>
        /// <returns>The final position after aligning all beams.</returns>
        private async Task<double> AlignBeamsSequentially(
            List<Rectangle> beams,
            double startLeft,
            Func<double, double, double> project,
            bool isLeftAligned)
        {
            foreach (var beam in beams)
            {
                double newLeft = project(startLeft, beam.Width);
                await MoveBeamTo(beam, newLeft);
                startLeft = isLeftAligned
                    ? newLeft + beam.Width
                    : newLeft;
            }

            return startLeft;
        }
        /// <summary>
        /// Moves a beam to the specified left position and updates its visual feedback.
        /// </summary>
        /// <param name="beam">The beam to move.</param>
        /// <param name="newLeft">The new left position for the beam.</param>
        /// <returns>A task representing the asynchronous operation.</returns>
        private async Task MoveBeamTo(Rectangle beam, double newLeft)
        {
            await BeamHelper.UpdateBeamLabelPosition(beam, newLeft);
            await BeamHelper.AnimateCanvasLeftAsync(beam, newLeft, 0.3);
            ResetBeamVisualFeedback(beam);
            //var updatedValues = new Dictionary<string, object> { { "LeftPosition", newLeft } };
            //var conditions = new Dictionary<string, object> { { "Id", BeamHelper.GetBeamIdFromName(beam?.Name) } };
            //await UpdateJsonFile(beam, updatedValues, conditions);
        }
        /// <summary>
        /// Tries to extract the selected item from the combo box and the currently selected beam.
        /// </summary>
        /// <param name="sender">The sender object (ComboBox).</param>
        /// <param name="comboBox">The extracted ComboBox object.</param>
        /// <param name="selectedItem">The extracted selected item from the ComboBox.</param>
        /// <param name="beam">The selected beam.</param>
        /// <returns>True if the extraction is successful, otherwise false.</returns>
        private bool TryExtractSelection(object sender, out ComboBox comboBox, out EnvKoukanModel selectedItem, out FrameworkElement beam)
        {
            comboBox = sender as ComboBox;
            selectedItem = comboBox?.SelectedItem as EnvKoukanModel;
            beam = BeamHelper.selectedBeam;

            return comboBox != null && selectedItem != null && beam != null;
        }
        /// <summary>
        /// Updates the width of the specified beam.
        /// </summary>
        /// <param name="beam">The beam to update.</param>
        /// <param name="length">The length used to calculate the new width.</param>
        /// <param name="width">The new width to set on the beam.</param>
        private void UpdateBeamWidth(FrameworkElement beam, double length, double width)
        {
            beam.Width = width;
        }
        /// <summary>
        /// Updates the beam data in the JSON file, including its width, label, and position.
        /// </summary>
        /// <param name="beam">The beam to update.</param>
        /// <param name="width">The new width to save.</param>
        /// <param name="selectedWidth">The selected width to save.</param>
        /// <param name="label">The label to save.</param>
        /// <param name="leftPosition">The new left position of the beam.</param>
        /// <returns>A task representing the asynchronous operation.</returns>
        public async Task UpdateBeamDatabaseAsync<T>(
            FrameworkElement beam,
            double? width = null,
            double? selectedWidth = null,
            string label = null,
            double? leftPosition = null) where T : class, IHasId, IBeamData, new()
        {
            if (beam == null) return;

            await DbHelper.UpdateDatabaseWhereAsync<T>(
                BuildUpdatedValues(width, selectedWidth, label, leftPosition),
                BuildConditions(beam));
            //await UpdateJsonFile(beam, updatedValues, conditions);
        }
        /// <summary>
        /// Builds the updated values dictionary for the JSON file based on the given parameters.
        /// </summary>
        /// <param name="width">The width of the beam.</param>
        /// <param name="selectedWidth">The selected width of the beam.</param>
        /// <param name="label">The label of the beam.</param>
        /// <param name="leftPosition">The left position of the beam.</param>
        /// <returns>A dictionary of updated values to save in the JSON file.</returns>
        private Dictionary<string, object> BuildUpdatedValues(
            double? width, double? selectedWidth, string label, double? leftPosition)
        {
            var values = new Dictionary<string, object>();

            if (width.HasValue && label != null && selectedWidth.HasValue)
            {
                values["Factor"] = BeamHelper.Factor;
                values["Width"] = width.Value;
                values["Label"] = label == (string)Application.Current.Resources["str_sangi"]
                    ? $"{label} {(selectedWidth.Value).ToString("F2")} m"
                    : $"{label}";
            }

            if (leftPosition.HasValue)
            {
                values["LeftPosition"] = leftPosition.Value;
            }

            values["IsEdited"] = 1;
            values["LastModified"] = DateTime.Now;

            return values;
        }
        /// <summary>
        /// Builds the conditions dictionary to identify the beam by its ID for the JSON file.
        /// </summary>
        /// <param name="beam">The beam for which the conditions are built.</param>
        /// <returns>A dictionary of conditions used to identify the beam in the JSON file.</returns>
        private Dictionary<string, object> BuildConditions(FrameworkElement beam)
        {
            int beamId = BeamHelper.GetBeamIdFromName(beam.Name);
            return new Dictionary<string, object> { { "Id", beamId } };
        }
        /// <summary>
        /// Removes the ComboBox UI elements from the beam canvas.
        /// </summary>
        /// <param name="comboBox">The ComboBox to remove from the canvas.</param>
        private async Task RemoveComboBoxUI(ComboBox comboBox)
        {
            if (BeamHelper._beamCanvas.Children.Contains(comboBox))
            {
                await BeamHelper.RemoveItems(deleteButton, addButton, lengthComboBox);
            }
        }
        /// <summary>
        /// Updates the label of the selected beam with the new length.
        /// </summary>
        private void UpdateBeamLabel(double selectedLength, string txtlabel)
        {
            if (BeamHelper.beamLabels.TryGetValue(BeamHelper.selectedBeam, out TextBlock label))
            {
                var binding = new Binding
                {
                    Source = selectedLength,
                    StringFormat = txtlabel + " ({0:F2})m",
                    FallbackValue = txtlabel + " ({0:F2})m"
                };
                label.SetBinding(TextBlock.TextProperty, binding);
            }
        }

        /// <summary>
        /// Handles the left mouse button release on a beam.
        /// Resets dragging state, restores beam color, updates JSON with new position,
        /// and triggers PNG export logic.
        /// </summary>
        /// <param name="sender">The beam (Rectangle) that was clicked.</param>
        /// <param name="e">Mouse button event arguments.</param>
        private async Task Beam_MouseUp(object sender, MouseButtonEventArgs e)
        {
            if (e.ChangedButton != MouseButton.Left) return;

            try
            {
                if (BeamHelper.isDragging)
                    StopDragging();

                if (sender is Rectangle beam)
                {
                    await HandleBeamReleaseAsync(beam);
                }
            }
            catch (Exception ex)
            {
                Debug.WriteLine($"Error loading beam items: {ex.Message}");
            }
        }
        /// <summary>
        /// Stops the dragging process for the currently selected beam.
        /// - This method sets `BeamHelper.isDragging` to `false` and releases the mouse capture for the selected beam to stop tracking mouse movement.
        /// </summary>
        private void StopDragging()
        {
            BeamHelper.isDragging = false;
            BeamHelper.selectedBeam?.ReleaseMouseCapture();
        }
        /// <summary>
        /// Handles the actions to take when the user releases the mouse after dragging a beam.
        /// - This method resets the visual feedback for the beam, delays the reset process, and updates the beam's data in the JSON.
        /// - It also triggers the `UpdateBeamToJson` event to save the beam's updated state.
        /// </summary>
        /// <param name="beam">The `Rectangle` representing the beam that was being dragged.</param>
        /// <returns>A task representing the asynchronous operation to handle the beam release and update the beam data.</returns>
        private async Task HandleBeamReleaseAsync(Rectangle beam)
        {
            ResetBeamVisualFeedback(beam);
            await BeamHelper.RemovePreviousUIElements(beamCanvas);
            var args = new BeamUpdateEventArgs(UIElement.MouseLeftButtonDownEvent, beam);
            await UpdateBeamToDBAsync?.Invoke(this, args, BeamHelper.selectedBeam,null,null,null, newLeft);

            int beamId = BeamHelper.GetBeamIdFromName(BeamHelper.selectedBeam?.Name);
        }
        /// <summary>
        /// Resets the visual feedback for the beam after a drag operation.
        /// - This method changes the fill color of the beam back to `Brushes.Gray` to indicate that the drag operation has ended.
        /// </summary>
        /// <param name="beam">The `Rectangle` representing the beam whose visual feedback is being reset.</param>
        private void ResetBeamVisualFeedback(Rectangle beam)
        {
            beam.Fill = Brushes.Gray;
        }
        /// <summary>
        /// Handles the Delete Beam button click.
        /// Deletes the selected beam from the JSON and canvas, resets state, and updates the JSON output.
        /// </summary>
        private async Task DeleteButton_Click(object sender, RoutedEventArgs e)
        {
            DeleteBeamButtonClickAsync?.Invoke(sender, e);
        }
        public async Task DeleteBeamInternalAsync<T>(object sender, RoutedEventArgs e) where T : class, IHasId, IBeamData, new()
        {
            try
            {
                if (BeamHelper.selectedBeam == null) return;

                // Disable interaction temporarily
                DisableCanvasInteraction();

                //viewModel.RemoveDataFromJsonAsync(beamToDelete);
                await DbHelper.UpdateDatabaseWhereAsync<T>(
                    new Dictionary<string, object>
                    {
                        { "Deleteable", -1 },
                        { "IsEdited", 1 },
                        { "LastModified", DateTime.Now }
                    },
                    new Dictionary<string, object>
                    {
                        { "Id", BeamHelper.GetBeamIdFromName(BeamHelper.selectedBeam.Name) }
                    });

                BeamHelper.RemoveBeamFromCanvas(BeamHelper.selectedBeam);
                BeamHelper.selectedBeam = null;

                await BeamHelper.RemovePreviousUIElements(beamCanvas);
                await UpdateBeamData(sender, e);
                await BeamHelper.RemovePreviousUIElements(beamCanvas);

                //ReCreateBeams?.Invoke(sender, e);

            }
            catch (Exception ex)
            {
                Debug.WriteLine($"Error deleting beam: {ex.Message}");
            }
            finally
            {
                // Re-enable interaction after operation is complete
                EnableCanvasInteraction();
            }
        }
        /// <summary>
        /// Handles the mouse left button down event for selecting and starting the dragging of a beam.
        /// Sets initial conditions for beam movement, captures the mouse, and updates relevant data.
        /// </summary>
        private void Beam_MouseLeftButtonDown(object sender, MouseButtonEventArgs e)
        {
            try
            {
                BeamHelper.RemovePreviousUIElements(beamCanvas);
                //HandleBeamSelection(sender, e);
                HandleBeamSelectionAsync.Invoke(sender, e);

                if (e.ButtonState == MouseButtonState.Pressed)
                    StoreInitialPositionData(sender, e);
            }
            catch (Exception ex)
            {
                Debug.WriteLine($"Error loading beam items: {ex.Message}");
            }
        }
        /// <summary>
        /// Asynchronously updates the beam's data in the backend JSON when an event is triggered.
        /// - This method creates a `BeamUpdateEventArgs` object with the event details and invokes the `UpdateBeamToJson` event.
        /// </summary>
        /// <param name="sender">The object that triggered the event.</param>
        /// <param name="e">The event arguments containing information about the event.</param>
        /// <returns>A task representing the asynchronous update of the beam's data in the JSON.</returns>
        private async Task UpdateBeamData(object sender, RoutedEventArgs e)
        {
            var args = new BeamUpdateEventArgs(e.RoutedEvent, sender);
            await UpdateBeamToDBAsync?.Invoke(this, args, BeamHelper.selectedBeam,null,null,null, newLeft);
            await Dispatcher.Yield(DispatcherPriority.Background);
        }
        /// <summary>
        /// Handles the selection of a beam when the user clicks on it.
        /// - This method sets the selected beam and updates the view model's width.
        /// - It also starts the dragging process for the selected beam.
        /// </summary>
        /// <param name="sender">The object that triggered the selection event (should be a `Rectangle` representing a beam).</param>
        /// <param name="e">The mouse button event containing the details of the click action.</param>
        public void HandleBeamSelection<T>(object sender, MouseButtonEventArgs e) where T : class, IHasId, IBeamData, new()
        {
            if (sender is Rectangle beam)
            {
                BeamHelper.selectedBeam = beam;

                UpdateViewModelWidth<T>(beam);
                StartDragging(beam, e);
            }
        }
        /// <summary>
        /// Updates the width of the view model to reflect the width of the selected beam.
        /// - This method retrieves the width of the selected beam and updates the `Width` property of the `EnvObikinedaBeamModel` view model, if it exists.
        /// </summary>
        /// <param name="beam">The selected beam whose width is being updated in the view model.</param>
        private void UpdateViewModelWidth<T>(Rectangle beam) where T : class, IHasId, IBeamData, new()
        {
            if (DataContext is T viewModelKoukan)
                viewModelKoukan.Width = beam.ActualWidth;
        }
        /// <summary>
        /// Initiates the dragging process for the selected beam when it is clicked.
        /// - This method sets `BeamHelper.isDragging` to true, stores the initial mouse click position, and changes the beam's fill color to indicate it is being dragged.
        /// </summary>
        /// <param name="beam">The selected beam to be dragged.</param>
        /// <param name="e">The mouse button event that triggered the drag start.</param>
        private void StartDragging(Rectangle beam, MouseButtonEventArgs e)
        {
            BeamHelper.isDragging = true;
            BeamHelper.clickPosition = e.GetPosition(BeamHelper._beamCanvas);
            beam.CaptureMouse();
            beam.Fill = Brushes.LightBlue;
        }
        /// <summary>
        /// Stores the initial position data of the selected beam when the user starts dragging it.
        /// - This method calculates the offset between the mouse position and the beam's position on the canvas, and stores it in `BeamHelper.mouseOffset`.
        /// - It also stores the initial vertical position (`top`) of the beam for future reference during dragging.
        /// </summary>
        /// <param name="sender">The object that triggered the event (should be a `Rectangle` representing a beam).</param>
        /// <param name="e">The mouse button event that provides the initial mouse position for the drag operation.</param>
        private void StoreInitialPositionData(object sender, MouseButtonEventArgs e)
        {
            if (sender is Rectangle selectedBeam)
            {
                Point mousePosition = e.GetPosition(BeamHelper._beamCanvas);
                BeamHelper.mouseOffset = new Point(mousePosition.X - Canvas.GetLeft(selectedBeam), mousePosition.Y - Canvas.GetTop(selectedBeam));
                BeamHelper.initialTop = Canvas.GetTop(selectedBeam);  // Store initial vertical position
            }
        }
        public async Task AddBeamCanvasStaticElements(double? lengthMin, double? lengthMax, double factor)
        {
            if (BeamHelper._beamCanvas == null) return;

            double maxLabel = lengthMax.GetValueOrDefault();
            double meanLabel = maxLabel / 2;
            double minLabel = lengthMin.GetValueOrDefault();
            double minLabelLeft = lengthMin.GetValueOrDefault() * factor * 1000;

            AddSection(TopSectionTitle, 0, 40, 120, 120, minLabel, meanLabel, maxLabel, minLabelLeft);
            AddSection(BottomSectionTitle, 140, 170, 270, 270, minLabel, meanLabel, maxLabel, minLabelLeft);
        }

        private void AddSection(string label, double labelTop, double lineStartY, double lineEndY, double textTop,
                                double minLabel, double meanLabel, double maxLabel, double minLabelLeft)
        {
            var canvas = BeamHelper._beamCanvas;

            AddText(label, 16, Brushes.White, 5, labelTop, 1);

            AddDashedLine(0, lineStartY, 0, lineEndY, Brushes.White);
            AddDashedLine(300, lineStartY, 300, lineEndY, Brushes.White);
            AddDashedLine(600, lineStartY, 600, lineEndY, Brushes.White);
            AddDashedLine(minLabelLeft, lineStartY, minLabelLeft, lineEndY, Brushes.Yellow);

            AddDashedLine(0, lineEndY, 640, lineEndY, Brushes.White, new DoubleCollection { 4, 4 });

            AddText("0m", 13, Brushes.White, 0, textTop, 1);
            AddText($"{meanLabel:F2}m", 13, Brushes.White, 300, textTop, 1);
            AddText($"{maxLabel:F2}m", 13, Brushes.White, 600, textTop, 1);
            AddText($"{minLabel:F2}m", 13, Brushes.Yellow, minLabelLeft, textTop, minLabel);
        }

        private void AddText(string text, double fontSize, Brush color, double left, double top, double minLabel)
        {
            if (minLabel > 0)
            {
                var textBlock = new TextBlock
                {
                    Text = text,
                    FontSize = fontSize,
                    Foreground = color
                };
                BeamHelper._beamCanvas.Children.Add(textBlock);
                Canvas.SetLeft(textBlock, left);
                Canvas.SetTop(textBlock, top);
            }
        }

        private void AddDashedLine(double x1, double y1, double x2, double y2, Brush stroke,
                                   DoubleCollection? dashArray = null)
        {
            var line = new Line
            {
                X1 = x1,
                Y1 = y1,
                X2 = x2,
                Y2 = y2,
                Stroke = stroke,
                StrokeThickness = 1,
                StrokeDashArray = dashArray ?? new DoubleCollection { 2, 2 }
            };
            BeamHelper._beamCanvas.Children.Add(line);
        }


    }
}

```