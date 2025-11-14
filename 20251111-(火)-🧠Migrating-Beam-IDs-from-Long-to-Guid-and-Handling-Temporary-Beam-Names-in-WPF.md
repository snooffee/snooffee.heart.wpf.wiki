## **Overview**

In this tutorial, we will cover:

1. Why switching from `long` to `Guid` is important.
2. Generating sortable and unique Guids using UUIDv7.
3. Handling WPF restrictions on `Name` properties and storing Guids in strings.
4. Extracting the Guid from a temporary beam `Name`.
5. Updating database operations to work with Guid IDs.
6. Ensuring full integration in your system.

---

## **Step 1: Generate Sortable UUIDv7 Guids**

Previously, IDs were generated using MD5 hashing of strings:

```csharp
public static Guid GuidFromString(string input)
{
    using (var md5 = MD5.Create())
    {
        var hash = md5.ComputeHash(Encoding.UTF8.GetBytes(input));
        return new Guid(hash); // first 16 bytes
    }
}
```

**Problem:** These Guids are **not sortable**, which breaks ordering by ID.

**Solution:** Use **UUIDv7** (time-ordered) generation.

```csharp
public static class Postgres
{
    private static readonly object _lock = new();
    private static long _lastTimestamp;
    private static ushort _counter;

    public static Guid NewUuid7()
    {
        byte[] bytes = new byte[16];
        long timestamp;

        lock (_lock)
        {
            timestamp = DateTimeOffset.UtcNow.ToUnixTimeMilliseconds();

            if (timestamp == _lastTimestamp)
            {
                _counter++;
                if (_counter == 0)
                {
                    do
                    {
                        Thread.Sleep(0);
                        timestamp = DateTimeOffset.UtcNow.ToUnixTimeMilliseconds();
                    } while (timestamp == _lastTimestamp);
                    _counter = 0;
                    _lastTimestamp = timestamp;
                }
            }
            else
            {
                _counter = 0;
                _lastTimestamp = timestamp;
            }
        }

        // Timestamp: 48 bits
        bytes[0] = (byte)((timestamp >> 40) & 0xFF);
        bytes[1] = (byte)((timestamp >> 32) & 0xFF);
        bytes[2] = (byte)((timestamp >> 24) & 0xFF);
        bytes[3] = (byte)((timestamp >> 16) & 0xFF);
        bytes[4] = (byte)((timestamp >> 8) & 0xFF);
        bytes[5] = (byte)(timestamp & 0xFF);

        // Counter: 16 bits
        bytes[6] = (byte)((_counter >> 8) & 0xFF);
        bytes[7] = (byte)(_counter & 0xFF);

        // Random 64 bits
        using var rng = RandomNumberGenerator.Create();
        rng.GetBytes(bytes, 8, 8);

        // Set UUIDv7 version
        bytes[6] = (byte)((bytes[6] & 0x0F) | 0x70);
        // Set RFC 4122 variant
        bytes[8] = (byte)((bytes[8] & 0x3F) | 0x80);

        return new Guid(bytes);
    }
}
```

**Usage:**

```csharp
var guid1 = Postgres.NewUuid7();
var guid2 = Postgres.NewUuid7();
AppDbConfig.MaxBeamId = guid2;
```

✅ This ensures IDs are **unique, sortable, and compatible with PostgreSQL and SQLite**.

---

## **Step 2: Handling Temporary WPF Beam Names**

In WPF, `Rectangle.Name` must be a **valid XAML identifier**, so Guids with `-` are not allowed.

**Solution:** Replace `-` with `_` in the Name, store it temporarily, and extract the Guid later.

```csharp
// Assign temporary Name
BeamHelper.newBeam.Name = $"PotatoBeam_{BeamHelper.TargetBeamID.ToString().Replace("-", "_")}";
```

* `BeamHelper.TargetBeamID` is a `Guid`.
* Name is safe for WPF XAML constraints.

---

## **Step 3: Extract Guid from Name**

We need a helper method to **convert the temporary Name back to Guid**:

```csharp
public static Guid ExtractGuidFromName(string name)
{
    if (string.IsNullOrWhiteSpace(name))
        return DbHelper.GuidFromString("-1");

    var parts = name.Split('_'); 
    if (parts.Length < 2) 
        return DbHelper.GuidFromString("-1");

    // Rebuild Guid by joining parts after the first
    var guidString = string.Join("-", parts.Skip(1));
    return Guid.TryParse(guidString, out Guid id) ? id : DbHelper.GuidFromString("-1");
}
```

**Usage:**

```csharp
BeamHelper.TargetBeamID = ExtractGuidFromName(BeamHelper.newBeam.Name);
```

---

## **Step 4: Update Database Operations to Use Guid**

Previously, the database expected `long` IDs. Now all IDs are `Guid`.

Example of updating a row:

```csharp
public static async Task UpdateDatabaseWhereAsync<potato>(
    Dictionary<string, object> updatedValues,
    Dictionary<string, object> conditions,
    string? dbKey = null
) where potato : class
{
    using var dbContext = CreateDbContext(dbKey);
    var matchedEntities = GetMatchedEntities<potato>(dbContext, conditions);
    
    if (!matchedEntities.Any()) return;

    ApplyUpdatedValues(matchedEntities, updatedValues);
    await dbContext.SaveChangesAsync();
}
```

**Get entities by Guid condition:**

```csharp
private static List<potato> GetMatchedEntities<potato>(
    TempDbContext dbContext,
    Dictionary<string, object> conditions
) where potato : class
{
    var query = dbContext.Set<potato>().AsQueryable();

    foreach (var condition in conditions)
    {
        var parameter = Expression.Parameter(typeof(potato), "x");
        var property = Expression.Property(parameter, condition.Key);
        var targetType = Nullable.GetUnderlyingType(property.Type) ?? property.Type;

        // Convert value to correct type
        var convertedValue = Convert.ChangeType(condition.Value, targetType);
        var constant = Expression.Constant(convertedValue, property.Type);

        var equality = Expression.Equal(property, constant);
        var lambda = Expression.Lambda<Func<potato, bool>>(equality, parameter);

        query = query.Where(lambda);
    }

    return query.ToList();
}
```

**Important:** For Guid, ensure the `condition.Value` is a `Guid`, not a string.

---

## **Step 5: Sort Beam Table by Guid**

After loading table data, sort by Guid using your helper:

```csharp
var ordered = ((IEnumerable<object>)taskResultProperty)
    .OrderBy(x => (Guid)x.GetType().GetProperty("Id").GetValue(x));

DataGrid.ItemsSource = ordered;
```

* This works if all IDs are **UUIDv7**, so sorting is chronological.
* No need to convert to integers — just cast to `Guid`.

---

## **Step 6: Optional — Use Beam Class Instead of Rectangle**

To avoid WPF `Name` restrictions, create a **Beam class**:

```csharp
public class Beam
{
    public Guid Id { get; set; } // permanent database ID
    public string Label { get; set; } = string.Empty; // display/temporary name
    public double X { get; set; }
    public double Y { get; set; }
    public double Width { get; set; }
    public double Height { get; set; }
    public Rectangle? Shape { get; set; } // optional UI
}
```

Usage:

```csharp
BeamHelper.newBeam = new Beam
{
    Id = Postgres.NewUuid7(),
    Label = $"PotatoBeam_{BeamHelper.TargetBeamID.ToString().Replace("-", "_")}",
    Width = 100,
    Height = 20,
    Shape = new Rectangle()
};
```

✅ Keeps **data separate from UI**, solves WPF `Name` issues, and stores Guid properly.

---

## **Step 7: Summary of Fixes**

| Issue                      | Fix                                                                  |
| -------------------------- | -------------------------------------------------------------------- |
| Old ID type `long`         | Convert all IDs to `Guid`                                            |
| MD5 Guid not sortable      | Use UUIDv7 (`Postgres.NewUuid7()`)                                   |
| WPF Name cannot have `-`   | Replace `-` with `_` temporarily                                     |
| Extracting Guid from Name  | Use `ExtractGuidFromName` helper                                     |
| Database updates with Guid | Update `GetMatchedEntities` to handle Guid                           |
| Sorting table by ID        | Use `.OrderBy(x => (Guid)x.GetType().GetProperty("Id").GetValue(x))` |

---

### ✅ **Conclusion**

Following this tutorial, your system now:

* Uses **Guid IDs** instead of `long`.
* Can store temporary **beam Names** safely in WPF.
* Can **extract Guids** from Name for database operations.
* Supports **UUIDv7** for sortable IDs.
* Updates database records correctly using Guid as a primary key.

---

# Code 
## BeamHelper.cs
```csharp
# region 🥔 MIT License
//
// Copyright (c) 2025 🥔
//
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software"), to deal
// in the Software without restriction, including without limitation the rights
// to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
// copies of the Software, and to permit persons to whom the Software is
// furnished to do so, subject to the following conditions:
//
// 1. The above copyright notice, along with this permission notice, must be 
// included in all copies or substantial portions of the Software, as well as
// any derivative works. This is done to ensure that anyone who uses or modifies
// the software is aware of the licensing terms under which it is distributed.
// The inclusion of this license allows future users to easily reference the 
// original terms of use, protecting both the software's authors and the recipients 
// from any legal disputes or misunderstandings. The copyright notice should remain 
// intact and be part of the software package, even when the software is modified
// or redistributed in altered forms.
//
// 2. The Software may be modified, but the license text and copyright notice
// must be retained in the modified version, including in documentation or
// other materials provided with the modified software. This clause allows others
// to modify the software for their purposes, ensuring that the original authors
// are acknowledged in the modified version. It also ensures that any modifications
// made by future contributors do not mislead users into thinking the software
// is from a different source. By keeping the license intact, it creates a 
// clear line of responsibility for the software, including both original and
// modified versions.
//
// 3. The software is provided "as is," without warranty of any kind, either
// express or implied, including but not limited to the warranties of
// merchantability, fitness for a particular purpose, and non-infringement. In
// no event shall the authors or copyright holders be liable for any claim,
// damages, or other liability, whether in an action of contract, tort, or otherwise,
// arising from, out of, or in connection with the software or the use or other
// dealings in the software. This is the most crucial part of the license, as it
// ensures that the software is provided without any guarantees. If a user
// encounters a problem or is harmed by using the software, the authors are
// not responsible for any loss, damage, or injury caused. It limits legal
// liability for the original authors, shielding them from lawsuits that could
// arise from unforeseen circumstances or errors in the software. This clause 
// ensures that users take full responsibility for how they use the software.
//
// 4. By using, copying, modifying, merging, publishing, distributing, sublicensing,
// or selling copies of the Software, you are agreeing to abide by the terms and
// conditions set forth in this license. This section reinforces that anyone 
// who engages with the software in any form must comply with the conditions 
// outlined in this license. It serves as a reminder that legal obligations 
// exist when distributing or using the software. This helps avoid misuse 
// of the software by setting clear terms about its intended use and redistribution.
//
// 5. The License also allows you to sublicense the Software. In doing so, you are
// allowed to transfer the rights and obligations of this license to others who
// use the Software, provided that they also adhere to the terms of the MIT License.
// This section acknowledges that the software can be sublicensed to third parties,
// with the condition that they must also agree to the terms of the MIT License. 
// The sublicensing provision allows for the distribution and commercial 
// redistribution of the software while ensuring that the original license 
// and terms continue to be applied to those who receive the software or 
// derivative works, making it a flexible and business-friendly open-source license.
//
// 6. The authors and copyright holders shall not be responsible for any legal action,
// including but not limited to claims related to intellectual property rights,
// contractual obligations, product liability, or other matters arising from
// the use, modification, or distribution of this Software. This clause provides
// additional legal protection to the authors of the software. It specifies that,
// despite contributing to the software, the authors cannot be held responsible
// for any legal actions related to the use of the software. This is particularly
// important for open-source projects, as it ensures that developers are not
// financially liable or legally accountable for issues that might arise in
// the use or distribution of the software, especially if the software is 
// modified or integrated into commercial products.
//
// IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM,
// DAMAGES, OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT, OR OTHERWISE,
// ARISING FROM, OUT OF, OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS
// IN THE SOFTWARE. By using this software, you accept all responsibility for its
// use in your own application, and you waive any claims or actions against the authors
// related to its use, modification, or distribution. This restates and reinforces
// that the authors are not liable for anything that happens with the software, 
// putting full responsibility on the end user and making it clear that they are
// responsible for the software’s implementation in their specific environment.
//
// This software is open-source and made freely available for use in both personal
// and commercial projects under the conditions specified in the MIT License.
// By utilizing this software, you are granted the rights and freedoms described
// herein to utilize, share, and adapt the Software for any purpose, subject to the
// compliance with the terms outlined in this license agreement. This means that 
// users can freely use the software, both for personal and commercial projects, 
// as string as they follow the terms of the MIT License, which permits flexibility 
// while safeguarding the interests of the original authors.
//
// This license grants wide-reaching permissions while protecting the original
// authors from liabilities and providing a clear understanding of the terms
// under which the Software may be used, modified, and shared. It is designed to
// be simple and permissive, ensuring that others can benefit from the Software
// in a flexible manner while acknowledging the original work and protecting the
// authors from legal exposure.
//
// The MIT License is one of the most permissive and commonly used open-source
// licenses, designed to maximize code usage while limiting the authors' liability.
//
// If you have any questions about the terms or usage of this license, you should
// consult a legal professional to fully understand your rights and obligations
// under the terms of the MIT License.
//
// Copyright © 2025 🥔
//
// The license statement above is placed at the top of the code to ensure
// that all users and developers who access or use the code understand their
// rights and responsibilities under the terms of the MIT License. By including
// this comprehensive license text at the beginning of your source code file,
// you make it clear that the code is open-source and grant others the necessary
// permissions to use, modify, and distribute the code. This also ensures that 
// the legal aspects of the software’s use are well-documented and transparent,
// offering legal protection to both the software authors and end users.
//
// All legal rights for the software, such as the ability to distribute and modify
// it, are provided under the MIT License, ensuring that the software remains 
// free and open-source while protecting the interests of the developers who contribute
// to it. The license ensures that all subsequent versions of the software adhere
// to the same conditions, promoting consistency in terms of usage and distribution.
//
// This license is designed to encourage the development of high-quality, widely
// used, open-source software by providing clear guidelines on the use of the code,
// promoting wide adoption while limiting legal exposure for developers. By choosing
// the MIT License, the authors express their intention for the software to be used
// freely, with minimal restrictions, while also protecting their own interests and
// clarifying the legal framework under which the software operates.
//
// This file contains multiple classes and converters used in the application
// to handle specific data manipulations and interactions with a SQLite database.
//
// Key Features:
// - This file allows the conversion and formatting of values in a way that is essential for the 
//   application’s data-binding scenarios, such as applying multiplication/division calculations 
//   based on user-defined parameters.
// - The MessageBoxHelper class simplifies the process of displaying consistent messages in the 
//   UI, ensuring that message boxes are localized and tailored to the application's needs.
// - The DBHelper class offers an abstraction layer over SQLite interactions, allowing the 
//   application to easily update and manage data stored in a local SQLite database.
// - The TypeCastingHelper class adds versatility in handling data collections and DbSets of varying types,
//   making it easier to work with dynamic lists and database contexts in a type-safe manner.
//
// The code is designed to be modular, supporting extendability in terms of both database 
// interactions and UI message management. The various converters and helpers can be reused 
// across different parts of the application where similar functionality is needed, promoting 
// clean and maintainable code.
#endregion


using Fw.Models;
using Newtonsoft.Json;
using System.Collections.ObjectModel;
using System.Data;
using System.IO;
using System.Text;
using System.Text.RegularExpressions;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Data;
using System.Windows.Input;
using System.Windows.Media;
using System.Windows.Media.Animation;
using System.Windows.Media.Media3D;
using System.Windows.Shapes;
using System.Windows.Threading;
using Binding = System.Windows.Data.Binding;
using Brushes = System.Windows.Media.Brushes;
using Button = System.Windows.Controls.Button;
using ComboBox = System.Windows.Controls.ComboBox;
using HorizontalAlignment = System.Windows.HorizontalAlignment;
using Point = System.Windows.Point;
using Polygon = System.Windows.Shapes.Polygon;
using Rectangle = System.Windows.Shapes.Rectangle;
using TextBox = System.Windows.Controls.TextBox;
using Fw.Helpers;
namespace Fw.Helpers
{
    /// <summary>
    /// The <c>BeamHelper</c> class is a static utility class designed to manage and manipulate beam elements within the application. 
    /// This class is responsible for handling various operations related to beams (represented by <c>Rectangle</c> objects) 
    /// such as creating, updating, and displaying beams on a <c>Canvas</c> in a WPF-based UI. It also facilitates the manipulation 
    /// of beam properties like size, position, and label, while keeping track of the selected and newly created beams. 
    /// Additionally, it supports user interactions such as drag-and-drop functionality and storing the beam data in JSON format. 
    /// The class is designed to be used globally across the application since all methods and fields are static and can be accessed
    /// without the need for creating an instance of the class.
    ///
    /// Key Responsibilities:
    /// 1. **Beam Creation and Management**: 
    ///    - It manages a collection of beams as <c>Rectangle</c> objects, with the ability to create new beams and add them to the UI.
    ///    - It handles setting properties like width, height, and position of beams, including updating these properties dynamically.
    ///    - The class also facilitates beam-specific label and textbox management using dictionaries that link beams to <c>TextBlock</c> 
    ///      and <c>TextBox</c> controls for display and editing.
    ///
    /// 2. **User Interaction (Dragging and Selection)**: 
    ///    - The class tracks user interactions such as clicking and dragging beams, enabling drag-and-drop functionality within the canvas.
    ///    - It maintains the state of the currently selected beam, which can be manipulated by the user.
    ///    - The class also keeps track of mouse offsets and initial positions to allow smooth movement of the beams during drag operations.
    ///
    /// 3. **Beam Data Persistence**: 
    ///    - It provides functionality to generate unique IDs for beams, allowing each beam to be individually identified.
    ///    - Beam data is serialized to and deserialized from a JSON file, ensuring that beam information persists across application runs.
    ///    - A method to add new beams into the JSON file is included, along with functionality to update the stored beam data with new 
    ///      information about beams.
    ///
    /// 4. **Properties and Variables**: 
    ///    - The class contains various fields that store information related to the beams and the canvas, such as the beam's position,
    ///      scaling factor, label position, and maximum allowable length.
    ///    - It also includes flags for tracking whether a beam is currently being dragged, and it has event handlers for tracking changes
    ///      to text inputs related to beam properties (such as width and height).
    ///
    /// 5. **Event Handling**: 
    ///    - The <c>TextBoxChanged</c> event is used to monitor and react to changes in the text fields associated with beam properties.
    ///    - This event handler allows for dynamic updating of beam attributes when the user modifies them through the UI.
    ///
    /// Static Fields and Their Purpose:
    /// - **viewModel**: Holds the ViewModel for managing the application's data and logic. It allows the <c>BeamHelper</c> class to 
    ///   interact with and update the data displayed on the UI.
    /// - **_beamCanvas**: The Canvas element on which beams are drawn and manipulated.
    /// - **newBeams**: A collection of newly created beams, represented as <c>Rectangle</c> objects.
    /// - **newLines**: Stores lines that may represent connections or other visual elements between beams.
    /// - **beamLabels** and **beamTextBoxs**: Dictionaries that map beams (Rectangles) to their associated labels (TextBlock) 
    ///   and textboxes (TextBox) for user interaction.
    /// - **isDragging**: A flag indicating whether a beam is currently being dragged.
    /// - **selectedBeam**: Stores the reference to the beam that is currently selected for manipulation.
    /// - **topPosition**, **leftPosition**: Represent the top and left positions of the selected beam on the canvas.
    /// - **mouseOffset**: Tracks the mouse offset relative to the beam when dragging, ensuring proper positioning of the beam during the drag.
    /// - **Factor**: A scaling factor used for resizing or transforming beams.
    /// - **LengthMax**: The maximum allowed length for beams.
    /// - **GroupID**: Represents a unique identifier for grouping beams together.
    /// - **labelXPosition**: Defines the horizontal position for placing labels relative to the beams.
    /// - **TextBoxChanged**: An event handler that reacts to changes in the text input fields associated with beams.
    ///
    /// Overall, the <c>BeamHelper</c> class provides the core functionality for managing, interacting with, and storing beam-related data 
    /// in a WPF application. It encapsulates the logic for creating, modifying, and persisting beam objects and provides methods for 
    /// tracking user interactions with the UI. By maintaining static fields and methods, this class serves as a central utility that can
    /// be used globally across the application, without the need for instantiation.
    /// </summary>
    public static class BeamHelper
    {
        public static readonly SemaphoreSlim _clickLock = new SemaphoreSlim(1, 1);
        public static List<EnvKoukanBeamModel> BeamData { get; set; } = new();
        // ViewModel: Stores the ViewModel instance for the application. 
        // The ViewModel is typically used to manage the application's data and logic.
        // By using 'dynamic', it can hold any type of data, allowing for flexibility in what it stores. 
        public static dynamic viewModel;

        // _beamCanvas: Holds the reference to the Canvas UI element in which the beams (Rectangles) and lines are drawn.
        // The Canvas is a container in WPF that allows for absolute positioning of child elements (like Rectangles and Lines).
        public static Canvas _beamCanvas;

        // TargetBeamID: Stores the ID of the target beam that is currently being manipulated or selected.
        // This helps in identifying and applying actions like move, delete, or rotate to the specific beam.
        public static Guid TargetBeamID;

        // Spec: Holds the specification (spec) of the beam. This could represent the material, type, or other properties of the beam.
        // This field might be used for categorizing or filtering beams based on their spec.
        public static string Spec;

        // newBeam: Represents a single beam as a Rectangle object. This is used as a placeholder for a beam that is being created.
        // The Rectangle object can be drawn on the canvas and manipulated (e.g., moved, resized).
        public static Rectangle newBeam;

        // newBeams: A list of all the beams (represented as Rectangle objects) created in the application.
        // This list helps in managing multiple beams, performing batch operations, or iterating through them.
        public static List<Rectangle> newBeams;

        // newLines: A list of all the lines (represented as Line objects) in the application.
        // These lines might be used as connectors between beams or for other graphical purposes.
        public static List<Line> newLines;

        // beamLabels: A dictionary that maps each Rectangle (beam) to its associated TextBlock (label).
        // The TextBlock could be used to display information like the beam's ID or label text.
        public static Dictionary<Rectangle, TextBlock> beamLabels;

        // beamTextBoxs: A dictionary that maps each Rectangle (beam) to its associated TextBox for editing beam properties.
        // This allows for the dynamic editing of beam properties such as width, height, and other attributes.
        public static Dictionary<Rectangle, TextBox> beamTextBoxs;

        // isDragging: A flag that indicates whether a beam is currently being dragged.
        // This is used to determine if drag events should be handled for the beams.
        public static bool isDragging = false;

        // clickPosition: Stores the initial position of the mouse when the drag begins.
        // This is used to calculate the displacement of the beam when dragging.
        public static Point clickPosition;

        // selectedBeam: Stores the reference to the currently selected beam (Rectangle) being manipulated.
        // This is useful for identifying which beam is currently selected and being interacted with.
        public static Rectangle selectedBeam;

        // topPosition: Stores the current top position (Y-coordinate) of the selected beam.
        // This is used for positioning the beam when rendering or moving it.
        public static double topPosition;

        // leftPosition: Stores the current left position (X-coordinate) of the selected beam.
        // This is used for positioning the beam when rendering or moving it.
        public static double leftPosition;

        // mouseOffset: Stores the initial mouse offset from the beam when dragging starts.
        // This helps calculate the new position of the beam as the mouse moves.
        public static Point mouseOffset;

        // initialTop: Stores the initial top position of the beam when dragging starts.
        // This is used to maintain the correct position of the beam relative to the mouse movements during drag.
        public static double initialTop;

        // Factor: A scaling factor used for resizing the beam or performing other transformations on the beam's properties.
        public static double Factor;
        public static string Label;

        // LengthMax: Stores the maximum allowed length for beams. This could be used to limit the beam's size.
        public static double LengthMax;
        public static double LengthMin;

        // GroupID: Stores the group ID for the beam. This could be used for grouping beams together for batch operations or categorization.
        public static Guid GroupID;

        // labelXPosition: Stores the X-position for placing the beam's label relative to the beam.
        // This helps ensure that labels are positioned correctly in relation to their respective beams.
        public static double labelXPosition = 0;

        // TextBoxChanged: Event handler for text changes in the TextBox associated with the beam.
        // This event is triggered whenever the text inside a TextBox (associated with a beam) is modified.
        public static event TextChangedEventHandler TextBoxChanged;

        /// <summary>
        /// Static constructor for the BeamHelper class.
        /// The static constructor is called once, when the class is first referenced or instantiated,
        /// to initialize static fields that are shared across all instances of the class.
        /// </summary>
        static BeamHelper()
        {
            // Step 1: Initialize beamLabels as a new Dictionary object that maps a Rectangle (beam) to a TextBlock (label).
            // This dictionary will store the mapping of each beam (represented as a Rectangle) to its corresponding label (TextBlock).
            // The dictionary will be useful for quickly retrieving the label of any given beam when needed.
            beamLabels = new Dictionary<Rectangle, TextBlock>();

            // Step 2: Initialize beamTextBoxs as a new Dictionary object that maps a Rectangle (beam) to a TextBox.
            // This dictionary will store mappings of each beam (represented as a Rectangle) to a TextBox,
            // allowing you to dynamically interact with each beam (e.g., to input text or retrieve data).
            beamTextBoxs = new Dictionary<Rectangle, TextBox>();

            // Step 3: Initialize newBeams as a new List of Rectangle objects.
            // This list will store all the beams (Rectangles) that are created and need to be tracked.
            // The list helps in managing and updating beams by maintaining a collection of all beam elements.
            newBeams = new List<Rectangle>();

            // Step 4: Initialize newLines as a new List of Line objects.
            // This list is used to store lines (which may represent beam connectors, boundaries, or other elements).
            // Just like newBeams, it will help in managing and interacting with the lines drawn on the canvas.
            newLines = new List<Line>();
        }

        /// <summary>
        /// Clears all existing beams and their associated labels from the canvas and helper lists.
        /// </summary>
        public static async Task ClearExistingBeams(Canvas beamCanvas)
        {
            foreach (var beam in newBeams.ToList())
            {
                if (beamLabels.TryGetValue(beam, out TextBlock label))
                {
                    beamCanvas.Children.Remove(label);
                    beamLabels.Remove(beam);
                }

                beamCanvas.Children.Remove(beam);
            }
            await Dispatcher.Yield(DispatcherPriority.Background);
            // Clear the stored lists to reset the state
            newBeams.Clear();
            newLines.Clear();
            beamLabels.Clear();
            beamTextBoxs.Clear();
        }

        /// <summary>
        /// Initializes the beam canvas by assigning it to the static _beamCanvas field.
        /// This method is used to set up the reference to the canvas where beams and related objects will be drawn.
        /// </summary>
        /// <param name="beamCanvas">
        /// The Canvas object that will be used for drawing beams.
        /// This parameter is passed into the method and assigned to the static _beamCanvas field.
        /// </param>
        public static void Initialize(Canvas beamCanvas)
        {
            // Step 1: Set the static _beamCanvas field to the passed Canvas object.
            // This ensures that the Canvas is accessible globally within the class, allowing other methods
            // to interact with the Canvas without needing to pass it around as a parameter.
            _beamCanvas = beamCanvas;

            // The canvas can now be used to add and position elements such as beams, labels, and other UI components.
        }
        public static async Task ClearAllBeams()
        {
            if (_beamCanvas == null) return;

            var elementsToRemove = _beamCanvas.Children
                .OfType<UIElement>()
                .Where(el => el is Rectangle || el is TextBlock || el is Line)
                .ToList();

            foreach (var el in elementsToRemove)
            {
                _beamCanvas.Children.Remove(el);
            }
        }

        public static string ExtractBeamLabel(string input)
        {
            if (string.IsNullOrWhiteSpace(input))
                return string.Empty;

            string result;

            if (char.IsDigit(input[0]))
            {
                // Case: starts with number, match number + Kanji
                result = Regex.Match(input, @"(\d*\.?\d+[\u4e00-\u9fff]+)").Value.Trim();
            }
            else
            {
                // Case: starts with Kanji, match Kanji before number
                result = Regex.Match(input, @"([^\d]+(?:\d*[\u4e00-\u9fff]+)*)").Value.Trim();
            }

            return string.IsNullOrEmpty(result) ? input : result;
        }

        public static string FormatLabel(string labelText, double gap, double selectedItemWidth)
        {
            double gapInMeters = gap > selectedItemWidth
                ? selectedItemWidth / 1000.0
                : gap / 1000.0;

            string format = gapInMeters % 1 == 0 ? "F1" : "F2";
            return $"{labelText} {gapInMeters.ToString(format)} m";
        }



        /// <summary>
        /// Generates a unique integer ID based on the current UTC timestamp.
        /// This ID is derived from the number of milliseconds that have passed since Unix epoch (January 1, 1970).
        /// The method ensures that the ID is always a positive number by taking the absolute value.
        /// </summary>
        /// <returns>
        /// A unique integer ID based on the current timestamp, in milliseconds.
        /// The value is guaranteed to be positive by taking the absolute value of the timestamp.
        /// </returns>
        private static Guid GenerateUniqueId()
        {
            return Postgres.NewUuid7();
        }

        /// <summary>
        /// Asynchronously loads beam items from a JSON source and stores them in the view model's observable collection.
        /// This method uses a generic type parameter to handle different types of beam data (or other data structures).
        /// </summary>
        /// <typeparam name="T">
        /// The generic type parameter 'T' represents the type of items being loaded from the JSON source.
        /// The method expects a class type (denoted by the constraint 'new()'), which allows creating instances of 'T'.
        /// </typeparam>
        public static async Task LoadBeamItemAsync<T>() where T : new()
        {
            // Step 1: Fetch the data asynchronously from the view model.
            // The method 'GetDataFromDatabaseToTempDbAsync<T>()' is called to retrieve the data from a JSON source (likely a file or API).
            // This method is expected to return a list of items of type 'T'.
            var items = await viewModel.GetJsonDataAsync<T>();

            // Step 2: Convert the fetched data to an ObservableCollection.
            // An ObservableCollection is used to ensure that the data is bindable and will notify the UI when the collection changes.
            // This is particularly useful in WPF applications, where UI elements (such as a DataGrid or ListView) are bound to collections.
            viewModel.potatoItems = new ObservableCollection<T>(items);
        }

        public static async Task InsertBeamDataIntoDatabase<T>(
            double newTopPosition,
            double leftPosition,
            string labelText
        ) where T : class, IBeamData, new()
        {
            // Step 1: Generate a unique ID for the new beam.
            // A unique ID is required to identify each new beam entry. 
            // This is essential for distinguishing individual beams when storing and retrieving data.
            // Here, GenerateUniqueId is assumed to create a unique identifier, 
            // possibly based on the current timestamp or an incremented counter.
            Guid newId = GenerateUniqueId();

            // Step 2: Create the new beam data entry.
            // A new anonymous object is created to represent the beam data.
            // This object contains all the necessary information about the beam: its ID, title, group ID, specification, factor,
            // label, dimensions, positions, and deletion status. The 'Label' is passed from the method's argument 'labelText'.
            // The 'Deleteable' field is hardcoded as '1', indicating that the beam can be deleted.
            var newBeamData = new T
            {
                Id = newId,                   // The unique ID generated for the beam.
                Title = "Beam",               // Title or type of the object being inserted (a Beam).
                GroupId = GroupID,            // The group ID this beam belongs to (this might be predefined elsewhere).
                Spec = Spec,                  // Specification details about the beam (presumably defined elsewhere in the code).
                Factor = Factor,              // The factor associated with the beam (likely a scaling factor for width/height).
                Label = labelText,            // The label for the beam, passed as an argument.
                Width = newBeam.Width,        // The width of the new beam, taken from the 'newBeam' rectangle.
                Height = newBeam.Height,      // The height of the new beam, taken from the 'newBeam' rectangle.
                LeftPosition = leftPosition,  // The left position of the beam, passed as an argument.
                TopPosition = newTopPosition, // The top position of the beam, passed as an argument.
                Deleteable = 1,                // A flag indicating if the beam can be deleted (1 means it can).
                IsEdited = 1,
                IsInitData = 1,
                LastModified = DateTime.Now
            };
            await DbHelper.InsertAsync(newBeamData);


            // Update the target beam ID.
            // The unique ID generated for the new beam is stored in 'TargetBeamID'.
            // This could be used later for operations that reference this specific beam by its ID.
            TargetBeamID = newId;
        }
        /// <summary>
        /// Inserts new beam data into a JSON file. The method generates a unique ID for the new beam, creates an entry for the beam
        /// containing its properties (such as position, label, dimensions, and delete status), and appends this entry to the 
        /// existing data in the JSON file. If the file doesn't exist or contains no data, it initializes a new list to hold the 
        /// data. The method also handles various exceptions related to file access and JSON parsing to ensure smooth operation.
        /// </summary>
        /// <param name="newTopPosition">
        /// The 'newTopPosition' parameter represents the vertical position of the beam (in the Canvas or coordinate system).
        /// It is used when creating the new beam data to record its position relative to the container (e.g., Canvas).
        /// </param>
        /// <param name="leftPosition">
        /// The 'leftPosition' parameter represents the horizontal position of the beam in the Canvas or coordinate system.
        /// This value helps position the new beam correctly within the user interface.
        /// </param>
        /// <param name="labelText">
        /// The 'labelText' parameter represents the label or text associated with the beam. This label is stored in the data entry 
        /// so that it can be displayed or referenced later.
        /// </param>
        /// <remarks>
        /// The method generates a unique ID for each beam (for instance, by using the current timestamp or an incrementing value). 
        /// It then reads the current data from the JSON file (if it exists), appends the new beam data to this list, and updates 
        /// the file with the new data. The method includes several error-handling blocks for reading the file, deserializing the 
        /// data, and writing back to the file, ensuring that the process completes smoothly even if exceptions are encountered.
        /// </remarks>
        public static void InsertBeamDataIntoJsonFile(
            double newTopPosition,
            double leftPosition,
            string labelText
        )
        {
            // Step 1: Generate a unique ID for the new beam.
            // A unique ID is required to identify each new beam entry. 
            // This is essential for distinguishing individual beams when storing and retrieving data.
            // Here, GenerateUniqueId is assumed to create a unique identifier, 
            // possibly based on the current timestamp or an incremented counter.
            Guid newId = GenerateUniqueId();

            // Step 2: Create the new beam data entry.
            // A new anonymous object is created to represent the beam data.
            // This object contains all the necessary information about the beam: its ID, title, group ID, specification, factor,
            // label, dimensions, positions, and deletion status. The 'Label' is passed from the method's argument 'labelText'.
            // The 'Deleteable' field is hardcoded as '1', indicating that the beam can be deleted.
            var newBeamData = new
            {
                Id = newId,                   // The unique ID generated for the beam.
                Title = "Beam",               // Title or type of the object being inserted (a Beam).
                GroupId = GroupID,            // The group ID this beam belongs to (this might be predefined elsewhere).
                Spec,                  // Specification details about the beam (presumably defined elsewhere in the code).
                Factor,              // The factor associated with the beam (likely a scaling factor for width/height).
                Label = labelText,            // The label for the beam, passed as an argument.
                newBeam.Width,        // The width of the new beam, taken from the 'newBeam' rectangle.
                newBeam.Height,      // The height of the new beam, taken from the 'newBeam' rectangle.
                LeftPosition = leftPosition,  // The left position of the beam, passed as an argument.
                TopPosition = newTopPosition, // The top position of the beam, passed as an argument.
                Deleteable = 1                // A flag indicating if the beam can be deleted (1 means it can).
            };

            // Step 3: Read the current data from the JSON file.
            // If the JSON file exists, its data will be read and stored into 'currentData'.
            // If the file does not exist, a new empty list will be created.
            List<dynamic> currentData = new List<dynamic>();

            try
            {
                // Step 3.1: Check if the file exists.
                if (File.Exists(viewModel.tempJsonFile))
                {
                    // Step 3.2: If the file exists, read its content using StreamReader.
                    string jsonData;
                    using (var reader = new StreamReader(viewModel.tempJsonFile, Encoding.UTF8))
                    {
                        // Read the entire content of the JSON file.
                        jsonData = reader.ReadToEnd();
                    }

                    // Step 3.3: Deserialize the JSON content into a list of dynamic objects.
                    // If the content cannot be deserialized, the 'currentData' list will default to a new empty list.
                    currentData = JsonConvert.DeserializeObject<List<dynamic>>(jsonData) ?? new List<dynamic>();
                }
                else
                {
                    // If the file doesn't exist, initialize 'currentData' as an empty list.
                    currentData = new List<dynamic>();
                }
            }
            catch (IOException ex)
            {
                // Handle file access issues such as the file being in use or inaccessible.
                Console.WriteLine($"Error reading file: {ex.Message}");
            }
            catch (JsonException ex)
            {
                // Handle any errors related to deserializing the JSON data (invalid format, missing fields, etc.).
                Console.WriteLine($"Error deserializing JSON: {ex.Message}");
            }
            catch (Exception ex)
            {
                // A general exception handler for any other issues that might arise.
                // This will catch unexpected errors that don't fall into the above categories.
                Console.WriteLine($"Unexpected error: {ex.Message}");
            }

            // Step 4: Add the new beam data to the current data list.
            // After reading the current data, the new beam data is appended to this list.
            currentData.Add(newBeamData);

            // Step 5: Update the JSON file with the new list of beam data.
            // The method 'UpdateJsonFile' is called to save the modified list (including the new beam entry) back to the JSON file.
            viewModel.UpdateJsonFile(currentData);

            // Step 6: Update the target beam ID.
            // The unique ID generated for the new beam is stored in 'TargetBeamID'.
            // This could be used later for operations that reference this specific beam by its ID.
            TargetBeamID = newId;
        }

        /// <summary>
        /// This method is responsible for setting the width of the beam (represented by a Rectangle) using a multi-binding approach. 
        /// The width of the beam is dynamically determined by binding to multiple sources of data: the beam's length and a factor 
        /// that can modify the width. This binding allows the width to be automatically updated when any of the bound properties change, 
        /// enabling flexible and responsive behavior in the user interface.
        /// </summary>
        /// <param name="beam">
        /// The 'beam' parameter is the rectangle (beam) whose width is being dynamically set using a multi-binding approach. 
        /// This parameter is required so the method can apply the binding to the 'Width' property of the 'beam' rectangle. 
        /// The beam's width will be updated based on the values from the data sources (e.g., BeamLength and Factor).
        /// </param>
        /// <param name="width">
        /// The 'width' parameter is the fallback value for the beam's width, used in case the binding fails to provide a value. 
        /// This value is applied to the width of the beam when the binding data source is unavailable or if the data is null.
        /// The 'width' is passed to the 'BeamLengthBinding' as the fallback value, ensuring the beam always has a valid width.
        /// </param>
        /// <param name="factor">
        /// The 'factor' parameter is used to represent a scaling factor that will influence the width of the beam. 
        /// The 'factor' is bound to the beam's width property, allowing it to dynamically modify the beam's width based on its value.
        /// The factor value can be used to scale the width of the beam, providing flexibility for different beam sizes.
        /// </param>
        /// <remarks>
        /// The method utilizes a 'MultiBinding' to bind both the beam's length ('PotatoBeam') and the scaling factor ('Factor') 
        /// to the beam's width property. A custom converter, 'DivisionMultiConverterHelper', is used to combine these values and 
        /// compute the resulting width for the beam. The multi-binding ensures that the beam’s width is updated whenever either 
        /// of the bound properties (BeamLength or Factor) change, keeping the beam's width in sync with the underlying data.
        /// </remarks>
        public static void SetBeamWidthBinding(Rectangle beam, double width, double factor)
        {
            // Step 1: Initialize the MultiBinding.
            // MultiBinding allows binding multiple data sources to a single property. In this case, the property being 
            // bound is the width of the 'beam'. The MultiBinding instance 'widthBinding' will hold the bindings 
            // to the beam's length ('PotatoBeam') and the factor ('Factor'). 
            // A converter (DivisionMultiConverterHelper) is used to process the values and calculate the final width.
            MultiBinding widthBinding = new MultiBinding
            {
                // A custom converter that processes multiple binding values and combines them into one result.
                // In this case, the 'DivisionMultiConverterHelper' is likely performing a division or 
                // calculation to compute the width based on the 'PotatoBeam' and 'Factor' values.
                Converter = new DivisionMultiConverterHelper()
            };

            // Step 2: Define the first binding (Beam Length).
            // The first binding binds to the 'PotatoBeam' property. The 'PotatoBeam' property likely represents the 
            // length of the beam, or some other data source that defines how string the beam is. The 'FallbackValue' 
            // ensures that a valid width is used if the 'PotatoBeam' property is unavailable or null.
            Binding BeamLengthBinding = new Binding("PotatoBeam")
            {
                // Set the fallback value in case the 'PotatoBeam' property is null or missing.
                FallbackValue = width, // Use the method's 'width' parameter as a fallback.
                Mode = BindingMode.OneWay // Set the binding mode to OneWay, meaning it will only update the target property.
            };

            // Step 3: Define the second binding (Factor).
            // The second binding binds to the 'Factor' property, which is used as a scaling factor to adjust the width of the beam.
            // Like the first binding, it also uses a fallback value (provided by the 'factor' parameter).
            Binding factorBinding = new Binding("Factor")
            {
                // Set the fallback value in case the 'Factor' property is null or unavailable.
                FallbackValue = factor, // Use the method's 'factor' parameter as the fallback value.
                Mode = BindingMode.OneWay // OneWay binding, meaning only the target will be updated.
            };

            // Step 4: Add bindings to the MultiBinding.
            // Both the 'BeamLengthBinding' and 'factorBinding' are added to the 'MultiBinding' object. This means that 
            // both properties (Beam Length and Factor) will influence the width of the beam, with the custom converter 
            // combining the values and calculating the final width.
            widthBinding.Bindings.Add(BeamLengthBinding); // Add the beam length binding.
            widthBinding.Bindings.Add(factorBinding);     // Add the factor binding.

            // Step 5: Apply the binding to the beam's width.
            // The final step is to apply the MultiBinding to the 'Width' property of the 'beam'. 
            // This ensures that the beam’s width is updated automatically whenever any of the bound properties change, 
            // keeping the UI in sync with the underlying data.
            BindingOperations.SetBinding(beam, FrameworkElement.WidthProperty, widthBinding); // Apply the MultiBinding to the beam's width.
        }

        /// <summary>
        /// This method is designed to create a beam (represented as a rectangle) and associate a label with it, 
        /// positioning the beam on the canvas with the provided parameters. It allows for optional insertion 
        /// of beam data into a JSON file. The method sets various properties of the beam such as size, position, 
        /// and additional visual elements like labels. Additionally, it attaches mouse event handlers for interaction 
        /// and ensures the beam is added to the canvas for rendering. This method is asynchronous, meaning it can handle 
        /// operations in the background without blocking the main thread.
        /// </summary>
        /// <param name="id">
        /// The 'id' parameter represents a unique identifier for the beam. This value is used when creating the beam's label 
        /// and can also be used for further processing, such as storing in a database or associating with other beam-related data.
        /// </param>
        /// <param name="leftPosition">
        /// The 'leftPosition' parameter defines the horizontal placement of the beam on the canvas. The position is measured 
        /// from the left edge of the canvas, and this value controls where the top-left corner of the beam will be positioned 
        /// on the X-axis of the canvas.
        /// </param>
        /// <param name="topPosition">
        /// The 'topPosition' parameter specifies the vertical position of the beam on the canvas. This is the Y-coordinate 
        /// for the top-left corner of the beam, and it controls how far the beam is placed from the top edge of the canvas.
        /// </param>
        /// <param name="width">
        /// This parameter defines the width (horizontal size) of the beam. The width determines how far the beam extends 
        /// from the left to the right side along the X-axis, and it is a key property in shaping the beam’s visual size on the canvas.
        /// </param>
        /// <param name="height">
        /// The 'height' parameter defines the vertical size of the beam. The height determines the beam's span along the Y-axis,
        /// controlling how tall the beam appears on the canvas. It adjusts the beam’s visual appearance in terms of height.
        /// </param>
        /// <param name="factor">
        /// The 'factor' parameter is used to influence the width of the beam dynamically, potentially applying scaling or 
        /// other transformations based on the provided factor. This value could be used to adjust the beam’s width in 
        /// conjunction with other properties or data sources.
        /// </param>
        /// <param name="label">
        /// The 'label' parameter represents the text that will be displayed as the label for the beam. It is used to create 
        /// a visual label attached to the beam, providing information or identification associated with the beam on the canvas.
        /// </param>
        /// <param name="deleteable">
        /// The 'deleteable' parameter is an integer value that determines whether the beam is deletable. If the value is 
        /// '1', it means the beam can be deleted; otherwise, it remains static. This allows for dynamic management of beams.
        /// </param>
        /// <param name="insertToJson">
        /// The 'insertToJson' parameter is a boolean that indicates whether the beam data should be inserted into a JSON file. 
        /// If set to 'true', the method will perform an asynchronous operation to save the beam's position and label into the JSON file.
        /// </param>
        /// <returns>
        /// This method is asynchronous (returns a Task) and does not return any data. The task allows for non-blocking behavior 
        /// while performing operations like inserting beam data into a JSON file in the background.
        /// </returns>
        public static async Task CreateBeamAsync<T>(
            Guid id,
            double leftPosition,
            double topPosition,
            double width,
            double height,
            double factor,
            string label,
            int deleteable,
            bool insertToDatabase = false) where T : class, IBeamData, new()
        {
            // Step 1: Create a new beam (rectangle).
            // The 'CreateBeam' function is responsible for creating a new beam (represented as a rectangle) 
            // with the provided 'deleteable' status and a default gray color. The color can be customized, 
            // and the beam's deleteability is controlled by the 'deleteable' parameter, which is converted to a boolean.
            // The 'newBeam' object is initialized using the 'CreateBeam' helper function.
            newBeam = CreateBeam(Convert.ToBoolean(deleteable), Brushes.Gray);

            // Step 2: Set the scaling factor for the beam.
            // This step calls a helper function 'RectangleHelpers.SetFactor' to apply the scaling factor to the beam. 
            // The factor influences the visual appearance of the beam, such as its width or other properties.
            // The factor is set to '1' in this case, which likely means that no scaling is applied by default.
            RectangleHelpers.SetFactor(newBeam, 1); // Set the scaling factor to 1 (no scaling applied by default).

            // Step 3: Add the newly created beam to the list of beams.
            // The new beam is added to the global list (or collection) of beams called 'newBeams'. 
            // This ensures that the beam is tracked and can be referenced for further operations, such as deletion or updating.
            newBeams.Add(newBeam);

            // Step 4: Set the width of the new beam using a multi-binding approach.
            // The 'SetBeamWidthBinding' function is responsible for setting the width of the beam. 
            // The function uses multi-binding, possibly binding the width to different sources of data. 
            // The 'width' is the user-defined size for the beam, and 'factor' may influence the width adjustment.
            SetBeamWidthBinding(newBeam, width, factor);

            // Step 5: Set the position of the new beam on the canvas.
            // The beam's position on the X-axis (leftPosition) and Y-axis (topPosition) are set using the 'Canvas.SetLeft' 
            // and 'Canvas.SetTop' functions. These functions place the beam in the appropriate location on the canvas.
            Canvas.SetLeft(newBeam, leftPosition); // Set the horizontal (X) position of the beam on the canvas.
            Canvas.SetTop(newBeam, topPosition);   // Set the vertical (Y) position of the beam on the canvas.

            ///<summary>
            /// Beam Label Settings
            ///</summary>
            // Step 6: Create and position the label for the beam.
            // A label is created for the beam using the 'CreateBeamLabel' helper function. The label is associated with the 
            // beam and displays the 'id' as part of its text. This label is used for identifying the beam on the canvas.
            TextBlock beamLabel = CreateBeamLabel(id); // Create a label for the beam using the beam's unique 'id'.

            // Step 7: Set label properties.
            // The 'SetBeamLabelProperties' function is used to configure the properties of the beam's label, such as text alignment, 
            // font size, positioning, and any other visual properties. This function ensures that the label is positioned and formatted 
            // correctly relative to the beam's position.
            SetBeamLabelProperties(label, beamLabel, newBeam, leftPosition, topPosition, width, factor);

            // Step 8: Set the width and height of the beam.
            // The 'newBeam.Width' and 'newBeam.Height' properties are set to the provided 'width' and 'height' parameters, 
            // defining the size of the beam. These properties are used to visually size the beam on the canvas.
            newBeam.Width = width;   // Set the width of the beam.
            newBeam.Height = height; // Set the height of the beam.

            // Step 9: Attach event handlers to the beam.
            // The 'AttachBeamEventHandlers' function is used to attach mouse event handlers or other interactive behaviors 
            // to the beam. This allows the beam to respond to user input, such as clicks or dragging, if applicable.
            AttachBeamEventHandlers(); // Attach mouse event handlers to the beam for user interaction.

            // Step 10: Add the beam and label to the Canvas.
            // The 'AddBeamToCanvas' function adds both the beam and its corresponding label to the canvas. 
            // This ensures that both the visual beam and its label are rendered and displayed on the user interface.
            AddBeamToCanvas(newBeam, beamLabel); // Add both the beam and its label to the canvas for rendering.

            // Step 11: Add beam-label mapping.
            // A mapping between the beam and its label is stored in the 'beamLabels' dictionary. This mapping allows for easy 
            // retrieval of the label associated with a specific beam if further operations need to be performed.
            beamLabels[newBeam] = beamLabel; // Store the mapping of the beam to its label.

            // Step 12: Insert beam data into a JSON file (optional).
            // If the 'insertToJson' flag is set to true, the method performs an asynchronous operation to save the beam's data 
            // (such as position and label text) into a JSON file. This can be useful for persistence or future retrieval of beam data.
            if (insertToDatabase)
            {
                InsertBeamDataIntoDatabase<T>(topPosition, leftPosition, beamLabel.Text); // Insert beam data into JSON asynchronously.

            }
        }

        /// <summary>
        /// This method is responsible for creating a rectangular beam, positioning it within a Canvas, 
        /// applying transformations such as width and height adjustments, and setting various visual properties. 
        /// It also adds the created beam to the Canvas for rendering in the user interface.
        /// The beam is represented as a rectangle and customized based on the provided parameters such as color, 
        /// position, width, and height. Additionally, the method ensures that the beam's visual attributes, 
        /// including its size and positioning, are configured appropriately before rendering it on the canvas.
        /// </summary>
        /// <param name="leftPosition">
        /// This parameter defines the horizontal positioning (X-coordinate) of the rectangular beam on the Canvas. 
        /// The 'leftPosition' determines where the top-left corner of the beam will be placed on the X-axis of the canvas. 
        /// It is a key factor in determining the beam's placement relative to other elements or the Canvas itself.
        /// </param>
        /// <param name="topPosition">
        /// This parameter specifies the vertical positioning (Y-coordinate) of the top-left corner of the rectangular beam on the Canvas. 
        /// It determines the vertical starting point of the beam relative to the top of the canvas. This positioning controls the beam's 
        /// location along the Y-axis.
        /// </param>
        /// <param name="width">
        /// The 'width' parameter sets the horizontal size (i.e., span) of the beam. It defines the extent of the beam along the X-axis.
        /// The width of the beam will be directly applied to the rectangle representing the beam, controlling its overall size horizontally.
        /// </param>
        /// <param name="height">
        /// This parameter sets the vertical size (i.e., span) of the beam. The 'height' defines how tall the beam is vertically along the Y-axis.
        /// The height value is used to adjust the size of the beam on the canvas, making it taller or shorter depending on the given input.
        /// </param>
        /// <param name="beamColor">
        /// The 'beamColor' parameter represents the brush (color) used to fill the beam (rectangle). It allows customization of the visual 
        /// appearance of the beam, enabling the selection of different colors. The 'beamColor' parameter is a 'Brush' type, which can be 
        /// used to apply various color styles or gradients to the beam.
        /// </param>
        /// <returns>
        /// A Task representing the asynchronous operation of creating and positioning the beam. Since the method is asynchronous, 
        /// it may perform operations such as setting up bindings or waiting for rendering processes to complete in the background.
        /// </returns>
        public static async Task CreateBeam(
           double leftPosition,
           double topPosition,
           double width,
           double height,
           System.Windows.Media.Brush beamColor)
        {
            // Step 1: Create a new beam (rectangle) by calling the helper method 'CreateBeam'.
            // The 'CreateBeam' function initializes a new beam (represented as a rectangle) with the specified beam color and 
            // a default value of 'false' for the deleteable status (indicating that the beam is not immediately deletable).
            // The color of the beam is set by the 'beamColor' parameter passed to this method.
            // 'Convert.ToBoolean(0)' is used to ensure that the beam is initialized as not deletable.
            newBeam = CreateBeam(Convert.ToBoolean(0), beamColor); // Initialize the beam (rectangle) with the specified color.

            // Step 2: Set the factor for the beam. This could be a scaling factor or another visual adjustment 
            // to influence the appearance or size of the beam in the canvas. The factor is set to 1, which likely means 
            // no scaling is applied by default. The 'RectangleHelpers.SetFactor' method is a helper function that adjusts the 
            // beam's appearance or behavior.
            RectangleHelpers.SetFactor(newBeam, 1); // Set the factor (e.g., scale) of the beam to 1 (no scaling applied).

            // Step 3: Add the newly created beam to the 'newBeams' collection.
            // This collection (likely a list) is used to keep track of all the beams that have been created. 
            // Adding the new beam to this list ensures that it is managed and can be referenced or manipulated later if needed.
            newBeams.Add(newBeam); // Add the new beam to the global collection for management.

            // Step 4: Set the width of the beam using the 'SetBeamWidthBinding' method.
            // The 'SetBeamWidthBinding' method applies a multi-binding for setting the width of the beam, ensuring that the width is 
            // dynamically adjusted. The method might allow the beam's width to be bound to different data sources or allow further updates.
            SetBeamWidthBinding(newBeam, width, 1); // Set the width of the beam using the specified width and a factor of 1 (likely for no scaling).

            // Step 5: Set the horizontal position of the beam on the canvas.
            // This step uses 'Canvas.SetLeft' to set the 'leftPosition' of the beam, which places it on the X-axis of the canvas.
            // The position defines where the left side of the beam will appear within the canvas.
            Canvas.SetLeft(newBeam, leftPosition); // Position the beam horizontally on the canvas at the specified 'leftPosition'.

            // Step 6: Set the vertical position of the beam on the canvas.
            // The 'Canvas.SetTop' method is used to position the beam on the Y-axis of the canvas. The top-left corner of the beam 
            // will be placed at the specified 'topPosition' value.
            Canvas.SetTop(newBeam, topPosition); // Position the beam vertically on the canvas at the specified 'topPosition'.

            // Step 7: Set the width and height of the beam.
            // The width and height properties of the beam are directly set to the provided values. These determine the beam's overall 
            // size and visual representation on the canvas.
            newBeam.Width = width;   // Set the beam's width to the specified value.
            newBeam.Height = height; // Set the beam's height to the specified value.

            // Step 8: Add the beam to the Canvas for rendering.
            // After all properties (position, size, etc.) have been set, the beam is added to the canvas. 
            // This ensures that the beam is rendered visually on the screen, and any transformations or positioning 
            // are applied in the context of the canvas layout.
            _beamCanvas.Children.Add(newBeam); // Add the newly created beam to the canvas for rendering and display.
        }

        /// <summary>
        /// This method is used to create a rectangular beam and position it on a canvas at the specified coordinates, 
        /// apply transformations such as resizing, rotation, and set visual properties like color. The beam represents 
        /// a fundamental graphical element on the canvas, and this method allows for both the creation of the beam and 
        /// the application of transformations such as width, height, and rotation. The beam is rendered based on the provided 
        /// color, and transformations are applied relative to its center.
        /// </summary>
        /// <param name="leftPosition">
        /// The horizontal position (X-coordinate) of the top-left corner of the rectangular beam on the canvas. 
        /// This value determines where the beam will be positioned along the X-axis within the canvas container.
        /// </param>
        /// <param name="topPosition">
        /// The vertical position (Y-coordinate) of the top-left corner of the rectangular beam on the canvas.
        /// This value determines where the beam will be placed along the Y-axis, i.e., its vertical positioning 
        /// within the canvas container. It is the starting point of the beam on the Y-axis.
        /// </param>
        /// <param name="width">
        /// The width of the beam (i.e., its horizontal span) that defines the extent of the beam along the X-axis.
        /// The width controls how far the beam extends horizontally on the canvas. This value determines the 
        /// visual size of the beam in the horizontal direction.
        /// </param>
        /// <param name="height">
        /// The height of the beam (i.e., its vertical span) that defines the extent of the beam along the Y-axis.
        /// This value controls the visual size of the beam in the vertical direction, determining how tall the 
        /// beam appears on the canvas.
        /// </param>
        /// <param name="beamColor">
        /// The brush that defines the color of the beam. The color is applied to the fill of the rectangle 
        /// representing the beam. This allows for visual customization of the beam, which can be useful in 
        /// distinguishing different types of beams or visual elements in a design.
        /// </param>
        /// <param name="angle">
        /// The rotation angle applied to the beam. This parameter defines the angle in degrees by which the 
        /// beam will be rotated around its center. The rotation is relative to the beam's center and allows 
        /// for creating angled beams that are visually rotated on the canvas.
        /// </param>
        /// <returns>
        /// A Task representing the asynchronous operation of creating and transforming the beam. This allows 
        /// for asynchronous processing of the beam creation and rendering process.
        /// </returns>
        public static async Task CreateBeam(
            double leftPosition,
            double topPosition,
            double width,
            double height,
            System.Windows.Media.Brush beamColor,
            double angle)
        {
            // Step 1: Create a new beam (Rectangle) using a helper function to generate the beam object.
            // The 'CreateBeam' function is assumed to initialize a new Rectangle object based on the provided color 
            // and other attributes. The beam is initially created with a default deleteable status (represented here as 'false' 
            // via 'Convert.ToBoolean(0)'). The 'beamColor' parameter is passed to set the color of the rectangle.
            newBeam = CreateBeam(Convert.ToBoolean(0), beamColor); // Create the beam using the provided beam color and deleteable status.

            // Step 2: Set the factor for the new beam, initializing it to a value of 1. The 'RectangleHelpers.SetFactor' method 
            // may adjust specific properties of the beam, such as scaling or visual styling.
            // The factor is applied to modify how the beam is rendered or behaves in the context of the layout.
            RectangleHelpers.SetFactor(newBeam, 1); // Set the scale factor of the beam to 1 (no scaling).

            // Step 3: Add the newly created beam to a collection of beams, ensuring that it is tracked for future reference or manipulation.
            // 'newBeams' is a collection (likely a List or similar structure) that holds all beams in the scene.
            newBeams.Add(newBeam); // Add the beam to the global list of beams for management.

            // Step 4: Set the width of the beam using a method called 'SetBeamWidthBinding'.
            // The width is defined by the 'width' parameter, and the method allows for multi-binding, ensuring that the width 
            // dynamically updates when required. This could be beneficial in scenarios where the beam width needs to be adjusted 
            // based on certain conditions or inputs.
            SetBeamWidthBinding(newBeam, width, 1); // Set the width of the new beam using the specified width parameter.

            // Step 5: Position the beam on the canvas by setting its 'left' and 'top' position using Canvas.SetLeft and Canvas.SetTop.
            // This positions the beam at the specified 'leftPosition' and 'topPosition' coordinates, placing it within the canvas 
            // layout at the designated location.
            Canvas.SetLeft(newBeam, leftPosition);   // Position the beam on the canvas horizontally at 'leftPosition'.
            Canvas.SetTop(newBeam, topPosition);     // Position the beam on the canvas vertically at 'topPosition'.

            // Step 6: Set the width and height of the beam (rectangle).
            // The width and height values are directly applied to the 'newBeam' rectangle, defining the physical size of the beam 
            // on the canvas based on the provided 'width' and 'height' parameters.
            newBeam.Width = width;   // Set the width of the beam to the provided value.
            newBeam.Height = height; // Set the height of the beam to the provided value.

            // Step 7: Apply a rotation transformation to the beam.
            // This section creates a new 'RotateTransform' that applies the specified 'angle' to the beam. The rotation is centered 
            // around the beam's center (as specified by the render transform origin in the next step). The angle is expressed in 
            // degrees and determines how much the beam will be rotated.
            RotateTransform rotateTransform = new RotateTransform(angle); // Create a RotateTransform to rotate the beam by the specified angle.

            // Step 8: Set the render transformation to apply the rotation.
            // The rotation transformation is applied to the beam's render transform, ensuring that the rotation is applied 
            // visually to the rendered beam object in the UI.
            newBeam.RenderTransform = rotateTransform; // Apply the rotation transformation to the beam.

            // Step 9: Set the rotation origin to the center of the beam.
            // By setting the 'RenderTransformOrigin' property to (0.5, 0.5), the beam is rotated around its center 
            // rather than one of its corners. This ensures that the beam remains in place while being rotated, 
            // rather than rotating around a corner or edge.
            newBeam.RenderTransformOrigin = new Point(0.5, 0.5); // Set the rotation origin to the center of the beam.

            // Step 10: Add the beam to the Canvas for rendering.
            // After all transformations (positioning, scaling, and rotation) have been applied, the beam is added to the canvas 
            // for it to be rendered visually. The '_beamCanvas' is a reference to the container (Canvas) in which all the beams 
            // are placed for display.
            _beamCanvas.Children.Add(newBeam); // Add the newly created and transformed beam to the canvas for rendering.
        }

        /// <summary>
        /// This method creates a slanted polygon to represent a beam with a 45-degree angle, positions it on the canvas, and adds it to 
        /// the visual layout for the user to interact with. The polygon's geometry is calculated based on the provided width and height values, 
        /// while its position on the canvas is determined by the given left and top coordinates. The color of the polygon is customizable 
        /// through the 'beamColor' parameter, allowing different beam color schemes for different visual representations.
        /// </summary>
        /// <param name="leftPosition">
        /// The horizontal position (X-coordinate) of the top-left corner of the polygon (beam) on the canvas. This value determines where 
        /// the beam will be placed along the X-axis within the canvas container. It defines the starting point of the beam on the horizontal axis.
        /// </param>
        /// <param name="topPosition">
        /// The vertical position (Y-coordinate) of the top-left corner of the polygon (beam) on the canvas. This value determines where 
        /// the beam will be placed along the Y-axis, i.e., its height on the screen. It defines the starting point of the beam on the vertical axis.
        /// </param>
        /// <param name="width">
        /// The width (horizontal span) of the slanted polygon (beam). This value defines the distance from the top-left corner to the 
        /// top-right corner of the polygon along the X-axis. The width impacts how far the beam extends horizontally on the canvas.
        /// </param>
        /// <param name="height">
        /// The height (vertical span) of the slanted polygon (beam). This value defines the distance from the top edge to the bottom edge 
        /// of the polygon. It controls how "tall" the beam will be rendered on the canvas.
        /// </param>
        /// <param name="beamColor">
        /// The brush that will fill the interior of the polygon (beam). This color defines the visual appearance of the beam. It allows the 
        /// beam to be styled with different colors for different visual representations (such as red for certain types of beams, or green 
        /// for others).
        /// </param>
        public static async Task CreatePolygon45(
            double leftPosition,
            double topPosition,
            double width,
            double height,
            System.Windows.Media.Brush beamColor)
        {
            // Create a new Polygon object that represents the slanted beam. The Polygon class allows us to define a multi-sided shape.
            // In this case, it's being used to create a four-sided polygon representing a slanted beam.
            Polygon newBeam = new Polygon
            {
                Fill = beamColor, // This sets the fill color of the polygon to the color defined by the 'beamColor' parameter.
                                  // The 'beamColor' is a brush, which can represent a solid color, gradient, or pattern.
                                  // This will visually style the interior of the polygon.

                // Define the points that make up the polygon. These points will create a quadrilateral shape that looks like a slanted beam.
                Points = new PointCollection
        {
            // The first point represents the top-left corner of the beam.
            // The beam starts from the top-left corner at (0, 0), which is the origin of the polygon.
            new Point(0, 0),           // Top-left corner of the beam.

            // The second point represents the top-right corner of the beam.
            // The X-coordinate is set to 'width', and the Y-coordinate is calculated as '32 * 0.5',
            // which gives the vertical displacement to create a slanted appearance.
            new Point(width, 32 * 0.5), // Top-right corner, with an angle created by adjusting the Y-coordinate.

            // The third point represents the bottom-right corner of the beam.
            // It is positioned at the far-right of the polygon (X-coordinate = 'width') and the full vertical span (Y-coordinate = 'height').
            new Point(width, height),  // Bottom-right corner, extending the beam vertically.

            // The fourth point represents the bottom-left corner of the polygon.
            // This point is aligned vertically with the top-left corner but extends to the full height of the beam, creating the base of the slanted shape.
            new Point(0, height)       // Bottom-left corner, with the same horizontal X-coordinate as the top-left.
        }
            };

            // Set the position of the polygon on the canvas.
            // Canvas.SetLeft positions the top-left corner of the polygon horizontally at the given 'leftPosition'.
            // Canvas.SetTop positions the top-left corner of the polygon vertically at the given 'topPosition'.
            Canvas.SetLeft(newBeam, leftPosition);   // Positions the polygon horizontally at the 'leftPosition' value.
            Canvas.SetTop(newBeam, topPosition);     // Positions the polygon vertically at the 'topPosition' value.

            // After positioning, we add the polygon to the canvas for it to be displayed visually.
            // The '_beamCanvas' refers to the canvas object in which all beam elements are placed and rendered.
            _beamCanvas.Children.Add(newBeam);      // Adds the newly created polygon (beam) to the canvas, making it part of the UI.
        }

        /// <summary>
        /// This method is responsible for creating a slanted polygon that represents a beam, positioning it on the canvas, and adding it to the 
        /// visual layout for the user to interact with. The polygon's geometry is calculated based on the provided width and height values, 
        /// while its position on the canvas is determined by the given left and top coordinates. The color of the polygon is set using 
        /// a brush, allowing the visual appearance of the beam to be customized. 
        /// </summary>
        /// <param name="leftPosition">
        /// The horizontal position (X-coordinate) of the top-left corner of the polygon (beam) on the canvas. This value determines where 
        /// the beam will appear along the X-axis within the container (typically a <see cref="Canvas"/> element).
        /// </param>
        /// <param name="topPosition">
        /// The vertical position (Y-coordinate) of the top-left corner of the polygon (beam) on the canvas. This value determines where 
        /// the beam will appear along the Y-axis within the container.
        /// </param>
        /// <param name="width">
        /// The horizontal span (width) of the slanted polygon (beam). This value defines the distance between the top-left corner and the 
        /// top-right corner of the beam, which impacts the overall appearance of the slanted beam. The larger the width, the more extended 
        /// the beam will be horizontally.
        /// </param>
        /// <param name="height">
        /// The vertical span (height) of the slanted polygon (beam). This value defines the distance between the top edge and bottom edge 
        /// of the beam. It determines how "tall" the beam will appear when rendered on the canvas.
        /// </param>
        /// <param name="beamColor">
        /// The color brush that fills the interior of the polygon (beam). This value determines the color of the beam, allowing it to be 
        /// customized based on the specific design needs. It could be any color or pattern defined in the <see cref="Brushes"/> class.
        /// </param>
        public static async Task CreatePolygon125(
            double leftPosition,
            double topPosition,
            double width,
            double height,
            System.Windows.Media.Brush beamColor)
        {
            // Create a new Polygon object that represents the slanted beam. A Polygon is a shape that can have any number of sides and can 
            // be filled with a color or a gradient. In this case, it’s being used to visually represent a beam in the form of a slanted quadrilateral.
            Polygon newBeam = new Polygon
            {
                Fill = beamColor, // This sets the fill color of the polygon to the color defined by the 'beamColor' parameter.
                                  // The color is applied to the interior of the polygon, visually defining the beam's color in the UI.
                Points = new PointCollection
        {
            // Define the points that make up the polygon. The points are defined in clockwise order starting from the top-left corner.

            // The first point is the top-left corner of the beam, placed at the coordinates (0, 0).
            // This is where the beam starts from, representing the top left of the slanted polygon.
            new Point(0, 0),           // Top-left corner of the beam (origin of the polygon).
            
            // The second point is the top-right corner of the beam, placed at the specified 'width' on the X-axis,
            // and at 0 on the Y-axis, indicating it's still at the top edge but horizontally shifted by 'width'.
            new Point(width, 0),      // Top-right corner, aligned horizontally with the 'width' parameter.
            
            // The third point represents the bottom-right corner of the beam. It’s placed at the 'width' on the X-axis and 
            // the 'height' on the Y-axis, essentially extending the beam vertically to create a slanted shape.
            new Point(width, height), // Bottom-right corner, at 'width' horizontally and 'height' vertically.
            
            // The fourth point defines the bottom-left corner of the polygon, positioned at a certain offset from the left.
            // The '38 * 0.5' value moves the point slightly inward from the left edge, and it's aligned at the same vertical position 
            // as the bottom-right corner. This creates the slanted shape of the beam.
            new Point(38 * 0.5, height) // Bottom-left corner of the beam, slightly offset horizontally by 38 * 0.5.
        }
            };

            // Set the position of the polygon on the canvas. The Canvas.SetLeft and Canvas.SetTop methods position the top-left corner
            // of the polygon (the "origin" of the polygon) based on the given 'leftPosition' and 'topPosition' values.
            // This places the beam at the desired location on the canvas where it will be rendered.
            Canvas.SetLeft(newBeam, leftPosition);   // Positions the polygon horizontally at the specified 'leftPosition'.
            Canvas.SetTop(newBeam, topPosition);     // Positions the polygon vertically at the specified 'topPosition'.

            // After setting the position, we now add the newly created polygon (beam) to the canvas so it can be displayed visually.
            // The _beamCanvas is a reference to the canvas element where all the beams are placed. Adding the polygon to this collection
            // makes it part of the visual hierarchy, allowing it to be seen on the UI.
            _beamCanvas.Children.Add(newBeam);      // Adds the polygon to the canvas, rendering it on the screen at the specified position.

            // The method is defined as 'async', though no asynchronous operations are used here. In the future, this could be expanded
            // to handle longer-running tasks (such as loading or processing data asynchronously) while allowing the UI to remain responsive.
        }

        /// <summary>
        /// Creates a new beam asynchronously and sets up its properties, such as position, size, and binding.
        /// The beam is represented by a <see cref="Rectangle"/> and is assigned various event handlers.
        /// If a centerline is specified, a <see cref="Line"/> is also created and added to the beam.
        /// Additionally, a label is created for the beam and added to the canvas.
        /// </summary>
        /// <typeparam name="T">
        /// The type of the selected item that will be bound to the beam. This allows flexibility in the data associated with the beam.
        /// </typeparam>
        /// <param name="id">
        /// The ID of the new beam, which may be used for identification or storage purposes.
        /// </param>
        /// <param name="leftPosition">
        /// The X-coordinate (horizontal position) where the new beam will be placed on the canvas.
        /// </param>
        /// <param name="topPosition">
        /// The Y-coordinate (vertical position) where the new beam will be placed on the canvas.
        /// </param>
        /// <param name="width">
        /// The width of the new beam (rectangle) that is created. This determines how wide the beam will be.
        /// </param>
        /// <param name="height">
        /// The height of the new beam, indicating its vertical size.
        /// </param>
        /// <param name="factor">
        /// A scaling factor used to adjust certain beam properties, such as its width or other dependent values.
        /// </param>
        /// <param name="label">
        /// The label text to be displayed on the beam. If an empty string is passed, the label won't be shown.
        /// </param>
        /// <param name="deleteable">
        /// A flag indicating whether the beam is deleteable (represented as an integer, where 1 is deleteable and 0 is not).
        /// </param>
        /// <param name="beamColor">
        /// The color to be used for the fill of the beam, making the beam visually distinct.
        /// </param>
        /// <param name="selectedItem">
        /// The selected item that will be bound to the beam, providing dynamic data for the beam.
        /// </param>
        /// <param name="bindingItem">
        /// The property or item that the beam will be bound to in the context of the selected item.
        /// </param>
        /// <param name="centerline">
        /// A boolean flag that determines whether a centerline should be drawn for the beam.
        /// </param>
        /// <returns>
        /// An asynchronous task that represents the creation and configuration of the new beam.
        /// </returns>
        public static async Task CreateBeamAsync<T>(
            Guid id,
            double leftPosition,
            double topPosition,
            double width,
            double height,
            double factor,
            string label,
            int deleteable,
            System.Windows.Media.Brush beamColor,
            T selectedItem,
            string bindingItem,
            bool centerline = false) where T : new()
        {
            // Create a new beam (Rectangle) and set its properties
            newBeam = CreateBeam(Convert.ToBoolean(deleteable), beamColor);
            RectangleHelpers.SetFactor(newBeam, 1); // Set scaling factor for the beam
            newBeams.Add(newBeam); // Add the newly created beam to the list of beams

            // Set the width of the new beam using MultiBinding
            SetBeamWidthBinding(newBeam, width, factor);

            // Set the position of the new beam on the canvas
            Canvas.SetLeft(newBeam, leftPosition);
            Canvas.SetTop(newBeam, topPosition);

            // Set the size (width and height) of the new beam
            newBeam.Width = width;
            newBeam.Height = height;

            ///<summary>
            /// Beam Label Settings
            ///</summary>
            // Create and position the label for the new beam
            var labelYPosition = topPosition + 20; // Position the label below the beam by default
            labelYPosition = topPosition - 30; // Position the label slightly above the beam if not empty

            // If no label is provided, hide the label by positioning it off-screen
            if (label == "")
            {
                labelYPosition = -1000; // Move the label off the visible canvas area
            }

            // Create a TextBox to represent the label and bind it to the selected item
            TextBox beamTextBox = ObjectsHelper.CreateTextBox(selectedItem, bindingItem, labelXPosition, labelYPosition);

            // Attach a handler for the TextChanged event to the TextBox
            beamTextBox.TextChanged += (sender, e) =>
            {
                TextBoxChanged?.Invoke(sender, e); // Trigger event when the text changes
            };

            // Attach mouse event handlers to the new beam (Rectangle)
            AttachBeamEventHandlers();

            // Add the new beam and its label to the canvas
            AddBeamTextBoxToCanvas(newBeam, beamTextBox);

            // Add the beam-label mapping to track the label associated with this beam
            beamTextBoxs[newBeam] = beamTextBox;

            // Create the centerline for the beam if requested
            double X1 = leftPosition + width / 2; // Position the line at the center of the beam
            double Y1 = topPosition - 15; // Start the line slightly above the beam
            double X2 = leftPosition + width / 2; // The line's X2 is the same as X1, as it's a vertical line
            double Y2 = topPosition + height + 1; // End the line slightly below the beam

            // Create a Line object to represent the centerline of the beam
            Line centerLine = CreateLine(X1, Y1, X2, Y2, Convert.ToBoolean(deleteable));

            if (centerline) // If the centerline flag is set to true
            {
                // Add the centerline to the beam's visual representation (or canvas)
                AddCenterLineToBeam(centerLine);
            }
        }

        /// <summary>
        /// This is a helper function that is responsible for adding a <see cref="Line"/> element to the beam's visual representation on the canvas.
        /// The line in question is typically used to represent a central reference line that runs vertically through the beam.
        /// The primary purpose of this function is to visually indicate the middle or center of the beam for alignment or structural purposes.
        /// This can be especially useful when creating designs where the centerline helps in positioning, resizing, or visually inspecting the beam's symmetry.
        /// </summary>
        /// <param name="centerLine">
        /// The <see cref="Line"/> object that represents the centerline of the beam. This line is typically positioned vertically through the middle of the beam 
        /// and extends from the top to the bottom of the beam's dimensions. The <see cref="Line"/> is used here to help represent the structural or visual center 
        /// of the beam, which is helpful for both visual clarity and as a reference during editing or other CAD operations. This line will be added to the canvas 
        /// so that it becomes part of the display, allowing users to see and interact with it in the context of the rest of the beam's properties.
        /// </param>
        private static void AddCenterLineToBeam(Line centerLine)
        {
            // This method is called when a centerline is created for the beam, typically after the beam has been created and its size and position have been set.
            // The purpose of adding the centerline is to provide a clear visual reference of the beam's middle point, which is a common practice in structural design
            // and CAD applications to aid in alignment and measurements. By adding this line to the canvas, it ensures that the line is visually placed in the correct
            // location and rendered along with the beam itself.

            // The centerline is essentially a vertical line, often positioned based on the beam's horizontal width, and runs from the top of the beam to the bottom,
            // extending vertically across the beam. The line's placement is done dynamically, so it aligns with the beam's center, which is calculated when the beam
            // is created, and its width and position are set relative to the canvas or parent container. This process ensures that the centerline moves along with the beam
            // when the beam's position or size is modified.

            // Adding the centerline to the canvas is an important operation because the canvas is the visual container where all graphical elements (such as the beam
            // itself, labels, and other annotations) are displayed. By calling _beamCanvas.Children.Add(centerLine), the centerline becomes part of the visual hierarchy
            // of the canvas. This means that the line will be drawn, and it will be visible to users interacting with the canvas, making it easier to understand the
            // relative position and alignment of the beam and its associated elements.

            // The centerline's addition to the canvas also implies that any transformations, scaling, or movements of the beam will automatically affect the centerline as
            // well. The centerline will remain aligned with the beam’s center, even as the beam's position changes, making this a dynamic and responsive visual element
            // that provides real-time feedback about the beam's geometry. The line will be rendered according to the same coordinate system and scaling factors that apply
            // to the beam, ensuring consistency in how the beam and its centerline appear on the canvas.

            _beamCanvas.Children.Add(centerLine); // Add the centerline to the canvas to display it visually.
        }

        /// <summary>
        /// Sets properties and binding for the label associated with the beam.
        /// This method dynamically adjusts the label based on the beam's type and properties, such as its position and width.
        /// It also applies data binding to the label's text, so it updates automatically based on the beam's properties.
        /// The label's position is adjusted to appear above or below the beam, and its value is formatted according to the specified format.
        /// </summary>
        /// <param name="label">
        /// The label text to be used as a fallback value for the label if no binding value is available.
        /// This can be a description or identifier for the beam, and will be shown if binding fails.
        /// </param>
        /// <param name="beamLabel">
        /// The <see cref="TextBlock"/> representing the label that will be positioned and have its content set.
        /// The label's content will be dynamically bound to the beam's properties or fallback to the provided label string.
        /// </param>
        /// <param name="newBeam">
        /// The <see cref="Rectangle"/> representing the beam to which the label is associated.
        /// This beam's properties are used for setting the DataContext and determining the beam's position.
        /// </param>
        /// <param name="leftPosition">
        /// The X-coordinate (horizontal) position where the label will be placed relative to the beam.
        /// </param>
        /// <param name="topPosition">
        /// The Y-coordinate (vertical) position where the label will be placed relative to the beam.
        /// </param>
        /// <param name="width">
        /// The width of the beam, which might be used to calculate the label's value (e.g., if the label represents a length).
        /// </param>
        /// <param name="factor">
        /// A scaling factor used for calculating the fallback value when the label contains specific text, like "Potato".
        /// </param>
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

        /// <summary>
        /// Creates and returns a new <see cref="Rectangle"/> object representing a beam.
        /// The beam is assigned specific visual properties such as color, stroke, and cursor style.
        /// It also includes a custom flag (deleteable) that can be used to determine if the beam is eligible for deletion.
        /// </summary>
        /// <param name="deleteable">
        /// A boolean flag indicating whether the beam is deleteable. This flag is stored in the Tag property of the rectangle.
        /// </param>
        /// <param name="color">
        /// The fill color of the beam, which is used to determine the visual appearance of the beam.
        /// </param>
        /// <returns>
        /// A new <see cref="Rectangle"/> object that represents the beam, with specified properties.
        /// </returns>
        private static Rectangle CreateBeam(bool deleteable, System.Windows.Media.Brush color)
        {
            // Creates and returns a new Rectangle object representing the beam.
            return new Rectangle
            {
                // The Tag property is assigned the value of the deleteable flag.
                // The Tag property can store additional information about the rectangle (in this case, whether it is deleteable).
                // This could be useful later for deletion logic or identifying the beam for some other purpose.
                Tag = deleteable,

                // The Height property sets the vertical size of the rectangle (beam).
                // In this case, the beam's height is fixed at 20 pixels, which determines how tall the beam will be on the canvas.
                // This property controls the beam's visual height.
                Height = 20,

                // The Fill property sets the interior color of the rectangle (beam).
                // This color is determined by the 'color' parameter passed to the method.
                // The color can be customized for different beams to visually distinguish them.
                Fill = color,

                // The Stroke property sets the color of the outline (border) of the rectangle.
                // In this case, the border color is set to 'Pink', which visually outlines the beam.
                Stroke = Brushes.Pink,

                // The Cursor property sets the cursor that appears when the user hovers over the rectangle.
                // In this case, the cursor is set to a 'Hand', which is typically used to indicate interactivity (like clicking).
                Cursor = System.Windows.Input.Cursors.Hand
            };
        }

        /// <summary>
        /// Creates and returns a new instance of a <see cref="Line"/> object with the specified starting and 
        /// ending coordinates, as well as other properties such as stroke style, thickness, and cursor type. 
        /// The method also accepts a parameter to determine whether the line is "deleteable," meaning it has a 
        /// specific tag attached to it that could be used for deletion or interaction in the future.
        ///
        /// This method is designed to create lines that can be added to a user interface, typically on a canvas 
        /// or similar container, where graphical elements such as lines need to be drawn dynamically. The parameters 
        /// provided allow the caller to specify where the line should be drawn (via the X1, Y1, X2, Y2 coordinates) 
        /// and whether it should be flagged as deleteable (via the deleteable boolean flag). The deleteable flag 
        /// could potentially be used later for managing the removal of the line or tracking lines that can be deleted 
        /// by the user through interactions.
        ///
        /// The specific properties of the line include:
        /// - **X1, Y1**: The starting coordinates (X1, Y1) of the line. These determine the position of the first 
        ///   endpoint of the line on the canvas.
        /// - **X2, Y2**: The ending coordinates (X2, Y2) of the line. These determine the position of the second 
        ///   endpoint of the line on the canvas.
        /// - **Tag**: The `Tag` property is set to the value of the `deleteable` parameter, which is a custom property 
        ///   that could be used later to determine if the line is deletable or should be flagged for removal. This could 
        ///   be useful in scenarios where lines are dynamically added and removed, such as in a drawing tool or 
        ///   graphic editor.
        /// - **StrokeDashArray**: The `StrokeDashArray` property is set to `{ 2, 2 }`, which makes the line appear 
        ///   dashed with a pattern of alternating 2-pixel segments and 2-pixel gaps. This gives the line a dashed style 
        ///   which can be helpful for visual distinction (e.g., to represent non-solid lines or paths).
        /// - **StrokeThickness**: The `StrokeThickness` property is set to `1`, determining the thickness of the 
        ///   line’s stroke. This controls how thick the line appears on the canvas. A value of 1 makes the line 
        ///   relatively thin, but it can be adjusted for thicker or thinner lines depending on the desired visual style.
        /// - **Stroke**: The `Stroke` property is set to `System.Windows.Media.Brushes.White`, which defines the color 
        ///   of the line. In this case, the line is white, making it visible on dark backgrounds or in contrast with 
        ///   other elements.
        /// - **Cursor**: The `Cursor` property is set to `System.Windows.Input.Cursors.Arrow`, meaning the default 
        ///   mouse cursor will be displayed when the user hovers over the line. This makes the interaction with the 
        ///   line feel standard, as it uses the typical arrow cursor for user interaction.
        /// 
        /// Overall, this method is a utility function that simplifies the process of creating and customizing lines 
        /// in the graphical user interface. By encapsulating these properties in a single function, the method helps 
        /// improve maintainability and readability of the code when lines are added to the canvas. The line created 
        /// by this method could be used in a variety of scenarios such as connecting objects, creating grid lines, 
        /// or drawing paths in an interactive graphical environment.
        ///
        /// <para>
        /// Example usage of this method:
        /// </para>
        /// <code>
        /// var line = CreateLine(50, 50, 150, 150, true);
        /// myCanvas.Children.Add(line); // Adds the line to a canvas
        /// </code>
        /// </summary>
        /// <param name="X1">The X-coordinate of the starting point of the line.</param>
        /// <param name="Y1">The Y-coordinate of the starting point of the line.</param>
        /// <param name="X2">The X-coordinate of the ending point of the line.</param>
        /// <param name="Y2">The Y-coordinate of the ending point of the line.</param>
        /// <param name="deleteable">A boolean indicating whether the line should be marked as deleteable.</param>
        /// <returns>A <see cref="Line"/> object with the specified properties.</returns>
        private static Line CreateLine(double X1, double Y1, double X2, double Y2, bool deleteable)
        {
            return new Line
            {
                // The Tag property is assigned the value of the deleteable flag.
                // This flag will allow you to later identify whether the line can be deleted.
                // It could be used for logic such as removing the line from the canvas or applying other delete-related behavior.
                Tag = deleteable,

                // The X1 property specifies the X-coordinate of the starting point of the line.
                // This determines where the line begins horizontally in the canvas or drawing area.
                // The value of X1 will be the starting horizontal position of the line.
                X1 = X1,

                // The Y1 property specifies the Y-coordinate of the starting point of the line.
                // This determines where the line begins vertically in the canvas or drawing area.
                // The value of Y1 will be the starting vertical position of the line.
                Y1 = Y1,

                // The X2 property specifies the X-coordinate of the ending point of the line.
                // This determines where the line will end horizontally, creating the line’s length and direction.
                // The value of X2 determines the horizontal distance from the starting point to the end of the line.
                X2 = X2,

                // The Y2 property specifies the Y-coordinate of the ending point of the line.
                // This determines where the line will end vertically, creating the line’s direction.
                // The value of Y2 determines the vertical distance from the starting point to the end of the line.
                Y2 = Y2,

                // The StrokeDashArray property defines the pattern of dashes and gaps used for the line.
                // In this case, the pattern is defined by the array { 2, 2 }, which means the line will have 2-pixel dashes followed by 2-pixel gaps.
                // This results in a dashed line that alternates between solid and empty segments, making the line look dotted or dashed.
                StrokeDashArray = new DoubleCollection { 2, 2 },

                // The StrokeThickness property defines the thickness of the line.
                // A value of 1 sets the line to a thin thickness, making the line appear slender.
                // This value can be adjusted to make the line thicker or thinner based on visual design preferences.
                StrokeThickness = 1,

                // The Stroke property sets the color of the line.
                // In this case, the color is set to white, which means the line will be displayed as a white color.
                // You can change this to any color you desire, such as red, green, blue, or even custom colors using RGB values.
                Stroke = Brushes.White,

                // The Cursor property specifies what cursor icon will appear when the user hovers over the line.
                // In this case, the cursor is set to an arrow, which is the standard mouse pointer.
                // This can be changed to other cursor types, such as a hand or crosshair, to provide different visual feedback.
                Cursor = System.Windows.Input.Cursors.Arrow
            };
        }

        /// <summary>
        /// Calculates and returns the left position (horizontal position) of the beam on the canvas or within 
        /// its parent container. This method is designed to determine the appropriate left coordinate where a beam 
        /// should be positioned, but in its current implementation, it simply returns a constant value (0), which 
        /// indicates the beam is positioned at the far-left edge of the canvas or container.
        ///
        /// This method serves as a placeholder for future implementation where dynamic calculations will be 
        /// made to determine the beam's left position. As it stands, it doesn't yet take into account any factors 
        /// such as beam size, spacing, or other UI elements that might affect the positioning of the beam.
        ///
        /// In more complex versions of this method, you could expect to see calculations that consider:
        /// - The beam's width and the available space on the canvas or container to prevent overlap with other beams.
        /// - The current mouse position, to allow for dynamic positioning based on user interaction (e.g., drag and drop).
        /// - The presence of other UI elements or constraints that may affect the beam's placement, such as 
        ///   horizontal alignment within a grid or container.
        /// - Any layout properties or constraints (e.g., margins, padding, or predefined spacing rules) that the beam 
        ///   must adhere to in order to align with the overall UI layout and design system.
        ///
        /// At present, the method always returns 0, which effectively places the beam at the far left of the 
        /// container, regardless of any other factors. This is suitable for a simple initial layout or a starting 
        /// point where more sophisticated layout management can be added later.
        ///
        /// Potential enhancements or next steps for this method could include:
        /// - Dynamic calculations to determine the beam's exact left position based on its size and the size of 
        ///   other elements in the layout.
        /// - Incorporation of constraints or rules for positioning multiple beams without overlap, ensuring a 
        ///   logical and clear arrangement on the UI.
        /// - Integration with user interaction events (such as mouse movement or click events) to allow users to 
        ///   reposition beams interactively on the canvas.
        ///
        /// Overall, this method is designed as part of the system that controls beam placement, and while its 
        /// current implementation is simple, it will likely evolve to accommodate more complex scenarios as the 
        /// application grows and the requirements for beam positioning become more sophisticated.
        /// </summary>
        public static double CalculateBeamLeftPosition()
        {
            // Currently, the method returns a fixed value of 0, which places the beam at the far-left edge of the canvas.
            // In a more complete implementation, this value would be calculated based on various factors, such as beam size, 
            // available space, user input, or layout constraints.
            return 0;
        }

        /// <summary>
        /// Creates a new instance of a TextBlock to serve as a label for a beam, identified by its unique 'id'. 
        /// This method generates and returns a TextBlock with specific visual properties tailored for consistent 
        /// representation of beam labels within the graphical user interface (UI). The label's text is dynamically 
        /// generated based on the provided ID, formatted as "Beam {id}", where '{id}' is the unique identifier of 
        /// the beam. The label is designed to ensure it is clearly visible and properly aligned on the UI, using 
        /// a set of styling and alignment properties that are predefined to meet the design requirements of the UI.
        ///
        /// The method's flow involves creating a new TextBlock element, setting its `Text` property to a string 
        /// containing the beam's ID (formatted as "Beam {id}"), which ensures each beam in the UI has a distinct 
        /// and readable label. The label's appearance is customized by adjusting the following properties:
        /// 
        /// - `Foreground`: This is set to `Brushes.White` to ensure that the label's text stands out against 
        ///   the background, providing a high level of contrast and enhancing visibility. White text is commonly 
        ///   used for labels when the background is dark or colored, making it easier for users to read the label.
        /// - `FontSize`: The font size is set to 13, providing a good balance between readability and not occupying 
        ///   too much screen space. This size is optimal for typical UI designs where labels should be legible but 
        ///   not overwhelming.
        /// - `HorizontalAlignment`: The alignment is set to `HorizontalAlignment.Center`, meaning the label's text 
        ///   will be centered horizontally within the area available to it, ensuring a balanced, visually appealing 
        ///   presentation. This prevents the label from being too close to the left or right edge of the container.
        /// - `VerticalAlignment`: Similar to `HorizontalAlignment`, the vertical alignment is set to 
        ///   `VerticalAlignment.Center`, ensuring the text is placed in the center vertically within the container, 
        ///   making the label appear balanced relative to other UI elements.
        /// 
        /// This method is particularly useful for adding consistent labels to graphical representations of beams, 
        /// ensuring that each label follows the same styling conventions, providing a unified look across the UI. 
        /// The use of `TextBlock` ensures that the label is light in terms of resource usage, and the alignment 
        /// properties ensure that the label will be displayed in a way that doesn't interfere with other elements 
        /// on the UI. Once created, the returned TextBlock can be added to the canvas or other UI container that 
        /// represents the beam on the screen.
        ///
        /// In conclusion, this method simplifies the process of generating and displaying beam labels by providing 
        /// a single, reusable function that can be called whenever a new beam is added to the interface. By using 
        /// this method, you ensure that all beam labels are consistent, both in terms of appearance and alignment, 
        /// making it easier to maintain the UI and create an intuitive user experience.
        /// </summary>
        private static TextBlock CreateBeamLabel(Guid id)
        {
            return new TextBlock
            {
                // Set the label's text property to display the beam's unique identifier.
                // The text will be in the format "Beam {id}", where {id} is the unique identifier of the beam.
                // This ensures that each beam has a label that reflects its identity in the system.
                Text = $"Beam {id}",

                // Set the text color to white to ensure it stands out against most background colors.
                // White is a common choice for text on dark backgrounds because it offers high contrast and 
                // good visibility.
                Foreground = Brushes.White,

                // Set the font size to 13 for readability. This size ensures that the text is legible without being 
                // too large, taking up excessive screen space. It's a balanced size suitable for most UI components.
                FontSize = 13,

                // Ensure that the label is centered horizontally within the available space in its container. 
                // This prevents the label from being aligned to the left or right edge of the container, making 
                // the UI appear more balanced and organized.
                HorizontalAlignment = HorizontalAlignment.Center,

                // Ensure that the label is centered vertically within its container. 
                // This keeps the label aligned properly within the context of other UI elements, 
                // enhancing the overall layout consistency.
                VerticalAlignment = VerticalAlignment.Center
            };
        }

        /// <summary>
        /// This method attaches several mouse event handlers to the 'newBeam' UI element (likely a graphical object 
        /// such as a Rectangle or Shape) to handle various user interactions. By connecting each event to a specific 
        /// method, it enables dynamic responses to mouse input, such as movement, clicks, and right-click actions. 
        /// The following events are attached:
        /// 
        /// - MouseMove: Triggered when the mouse moves over the 'newBeam' element. The corresponding handler 
        ///   (OnBeamMouseMove) is invoked to update the element's position or provide real-time visual feedback.
        /// 
        /// - MouseUp: Triggered when the mouse button is released over the 'newBeam'. The OnBeamMouseUp handler 
        ///   is called to finalize the action that was started with a mouse button press.
        /// 
        /// - MouseLeftButtonDown: Triggered when the left mouse button is pressed over the 'newBeam'. This event 
        ///   initiates actions like selecting the element or starting a drag operation, with the OnBeamMouseLeftButtonDown 
        ///   handler being invoked to handle the logic.
        /// 
        /// - MouseRightButtonDown: Triggered when the right mouse button is pressed over the 'newBeam'. The 
        ///   OnBeamMouseRightButtonDown handler opens a context menu or performs other actions specific to a right-click. 
        ///   A lambda expression is used to attach the handler for this event, enabling in-line method invocation.
        /// 
        /// This method facilitates the interactive functionality of the 'newBeam' element by binding mouse events 
        /// to their respective handlers. It is a crucial part of enabling an intuitive and responsive user interface 
        /// for interacting with graphical objects, allowing actions such as drag-and-drop, selection, and context menu 
        /// interactions to be executed smoothly. The method ensures that the application can respond dynamically to various 
        /// mouse gestures, providing a seamless user experience.
        /// </summary>
        public static void AttachBeamEventHandlers()
        {
            // Attaches event handlers to the 'newBeam' object (likely a UI element such as a Rectangle) 
            // to handle mouse-related events, enabling interactive behavior. 
            // Each line binds an event (such as mouse move, mouse up, etc.) to a specific handler 
            // (method) that responds when that event is triggered.

            // Attaches the MouseMove event to the OnBeamMouseMove event handler.
            newBeam.MouseMove += OnBeamMouseMove;

            // Attaches the MouseUp event to the OnBeamMouseUp event handler.
            newBeam.MouseUp += OnBeamMouseUp;

            // Attaches the MouseLeftButtonDown event to the OnBeamMouseLeftButtonDown event handler.
            newBeam.MouseLeftButtonDown += OnBeamMouseLeftButtonDown;

            // Attaches the MouseRightButtonDown event to the OnBeamMouseRightButtonDown event handler.
            // Here, a lambda expression is used to directly call the event handler.
            newBeam.MouseRightButtonDown += (sender, e) => OnBeamMouseRightButtonDown(sender, e);
        }

        // This is a public static event that allows subscribers to be notified when the mouse moves over the beam (a Rectangle).
        // The event handler is of type MouseEventHandler, which is a delegate type used for handling mouse-related events
        // that provide information about the mouse's position and related state.
        public static event System.Windows.Input.MouseEventHandler Beam_MouseMove;

        // This is a public static event triggered when the mouse button is released (MouseUp) over the beam (Rectangle).
        // The event handler is of type MouseButtonEventHandler, which is a delegate type specifically for handling mouse button events,
        // such as the release of the mouse button (MouseUp), which provides information on the button released and the event's timestamp.
        public static event MouseButtonEventHandler Beam_MouseUp;

        // This is a public static event that triggers when the left mouse button is pressed down on the beam (Rectangle).
        // The event handler is of type MouseButtonEventHandler, which handles the mouse button event for the left button (typically the primary button).
        // It is useful for detecting when the user interacts with the beam, typically used for initiating drag operations or selecting the beam.
        public static event MouseButtonEventHandler Beam_MouseLeftButtonDown;

        // This is a public static event triggered when the right mouse button is pressed down on the beam (Rectangle).
        // The event handler is of type EventHandler<BeamMouseButtonEventArgs>.
        // The use of a custom EventArgs type (BeamMouseButtonEventArgs) allows additional data, such as the mouse position, 
        // to be included with the event. This event is typically used to handle right-click interactions with the beam, 
        // such as showing a context menu or performing custom actions specific to right-clicking on the beam.
        public static event EventHandler<BeamMouseButtonEventArgs> Beam_MouseRightButtonDown;

        // This method is responsible for handling the MouseMove event for the beam (a Rectangle object) and invoking any registered handlers for the Beam_MouseMove event.
        // The method takes two parameters: 'sender' and 'e'.
        // - 'sender' is the object that triggered the event. In this case, it will be the beam (a Rectangle).
        // - 'e' is an instance of MouseEventArgs, which contains information about the mouse movement event, such as the position of the mouse on the screen, the mouse device, and any associated state.

        // The method first checks if there are any subscribers (event handlers) registered to the Beam_MouseMove event using the null conditional operator (?.).
        // If there are handlers registered, it will invoke the event by passing the 'sender' and 'e' parameters to the registered handlers.

        // The 'sender' is passed along so that the event handlers can identify which object triggered the event. 
        // The 'e' parameter contains the actual event data, such as the position of the mouse, which is crucial for any operation that tracks mouse movement,
        // such as updating the position of the beam, drawing lines, or showing visual effects on the beam based on mouse movement.

        // Here's a breakdown of the components:
        // - 'Beam_MouseMove' is the event that gets raised when the mouse moves over the beam (a Rectangle object).
        // - The '?.Invoke' operator ensures that the event is only triggered if there are subscribers to the event. 
        //    If there are no subscribers, the code does nothing, preventing a possible NullReferenceException.

        // This method is typically called from within the event handler that listens for the MouseMove event on the beam (Rectangle), 
        // forwarding the mouse event data to any other parts of the application that are interested in responding to the mouse movement.
        private static void OnBeamMouseMove(object sender, System.Windows.Input.MouseEventArgs e)
        {
            // This line is responsible for invoking the 'Beam_MouseMove' event, which is a custom event that 
            // has been designed to capture and respond to mouse movement specifically over a beam (typically represented 
            // by a Rectangle element) on the canvas. The mouse movement could signify various interactions with the beam, 
            // such as moving, dragging, resizing, or interacting with the beam in a CAD-style application. By raising this 
            // event, we enable the application to react dynamically to user actions. The event is raised when the user moves 
            // the mouse over the beam, allowing custom actions to be performed based on the movement of the cursor relative 
            // to the beam's position within the application interface.
            Beam_MouseMove?.Invoke(sender, e);
        }

        // This method handles the MouseUp event for the beam (a Rectangle).
        // It is called when the user releases the mouse button after dragging or interacting with the beam (Rectangle).
        // The method is designed to handle dragging behavior and visual feedback on the beam when the mouse button is released.
        private static void OnBeamMouseUp(object sender, MouseButtonEventArgs e)
        {
            // Check if dragging is in progress.
            // The `isDragging` flag is used to track whether the user is currently dragging the beam.
            // When the user releases the mouse button, we check this flag to handle the state of the dragging process.
            if (isDragging)
            {
                // If dragging is ongoing, set the flag to false to indicate that the drag operation has ended.
                // The flag is used to prevent any further dragging logic from being executed once the mouse button is released.
                isDragging = false;

                // Release the mouse capture that was previously set during the dragging operation.
                // When the mouse capture is active, the mouse input is directed to the element that has captured the mouse.
                // Calling `ReleaseMouseCapture` ensures that the mouse is no longer captured by the selected beam,
                // which allows the mouse events to be handled normally by other UI elements.
                selectedBeam.ReleaseMouseCapture();
            }

            // The sender represents the element that triggered this event. In this case, it's expected to be a Rectangle.
            // We cast the sender object to a Rectangle to allow access to its properties, specifically the Fill property.
            // The purpose of this block is to reset the visual feedback when the mouse button is released after dragging.
            Rectangle beam = sender as Rectangle;

            // Check if the sender object is a valid Rectangle.
            // If the sender is not a Rectangle (which should not happen in this context), the method simply returns.
            // This check helps ensure type safety and prevents errors related to invalid cast operations.
            if (beam != null)
            {
                // When the mouse button is released, change the fill color of the beam to a neutral color (gray).
                // This serves as a visual feedback mechanism, indicating that the beam is no longer being interacted with.
                // The color change provides a clear user experience signal that the drag operation has ended.
                beam.Fill = Brushes.Gray; // Reset color feedback (Beam no longer being dragged)
            }

            // After handling the mouse release and updating the visual state of the beam,
            // we trigger the Beam_MouseUp event to notify any subscribers that the mouse button has been released.
            // This custom event allows other parts of the application to respond to the release of the mouse button,
            // such as updating data, UI elements, or initiating other actions based on the release of the beam.
            Beam_MouseUp?.Invoke(sender, e);
        }

        // This is the event handler method that is triggered when the user clicks the left mouse button down
        // on a beam (represented by a Rectangle element) within the canvas. The method is used to capture
        // the user's interaction with a specific beam, allowing for custom handling of left mouse button
        // press actions. 
        private static void OnBeamMouseLeftButtonDown(object sender, MouseButtonEventArgs e)
        {
            // This line invokes the 'Beam_MouseLeftButtonDown' event. It triggers any methods or 
            // event handlers that are subscribed to the event. The event is designed to allow 
            // other parts of the application to react whenever a user interacts with a beam
            // using the left mouse button.

            // 'sender' represents the object that triggered the event. In this case, it is the beam 
            // (likely a Rectangle), which is the element that was clicked.
            // 'e' is the event argument that contains additional information about the mouse event, such as
            // the position of the mouse at the time of the click, which can be useful for handling
            // specific logic based on the mouse's location.

            Beam_MouseLeftButtonDown?.Invoke(sender, e);
        }

        // This method is called when the right mouse button is pressed down on a beam (Rectangle).
        // It handles the mouse right-click event, checks the validity of the selected beam, 
        // and gathers relevant information such as the mouse position and beam position to
        // trigger a custom event with this data. 
        private static void OnBeamMouseRightButtonDown(object sender, MouseButtonEventArgs e)
        {
            // Check if the sender is a Rectangle (a beam).
            // If the sender is not a Rectangle, exit early to avoid errors.
            // The "sender" is the object that triggered the event, which in this case is expected to be a Rectangle.
            if (sender is not Rectangle beam) return;  // If the sender is not a beam (Rectangle), stop the method.

            // Set the selected beam to the current beam (the one that was right-clicked).
            selectedBeam = beam;

            // Ensure the selected beam is valid. 
            // If the selected beam is null (which theoretically shouldn't happen as it's set above),
            // exit early to prevent further processing.
            if (selectedBeam == null) return;  // If there's no selected beam, stop the method.

            // Get the mouse position relative to the _beamCanvas (the canvas the beams are drawn on).
            // This helps to know where the user right-clicked within the canvas.
            Point mousePosition = e.GetPosition(_beamCanvas);

            // Gather the necessary information about the selected beam.
            // Get the top position of the selected beam relative to the _beamCanvas.
            topPosition = Canvas.GetTop(selectedBeam);  // Retrieves the top position of the beam on the canvas.

            // Calculate the left position of the selected beam. 
            // This might involve specific calculations based on the beam's layout or other parameters.
            leftPosition = CalculateBeamLeftPosition();  // This method calculates the left position of the beam.

            // Create custom event arguments for the MouseRightButtonDown event.
            // We create custom event args (BeamMouseButtonEventArgs) to include the mouse position
            // and any additional data we want to pass along with the event.
            var customEventArgs = new BeamMouseButtonEventArgs(e, mousePosition);

            // Trigger the Beam_MouseRightButtonDown event.
            // This custom event is invoked to notify any listeners (subscribers) that the right mouse button
            // was clicked on a beam, passing along the custom event args with mouse position information.
            Beam_MouseRightButtonDown?.Invoke(sender, customEventArgs);  // If there are subscribers, call the event.
        }

        // The BeamMouseButtonEventArgs class is an extension of MouseButtonEventArgs, a class in WPF used to represent
        // mouse button events like MouseDown, MouseUp, and others. By extending MouseButtonEventArgs, we can preserve all the
        // original event data while adding custom information—in this case, the MousePosition property. 
        // This allows us to track the exact location of the mouse when a mouse button event occurs, which might be important
        // for certain custom event handling scenarios such as drawing, drag-and-drop operations, or other UI interactions where
        // knowing the precise mouse position during an event is critical.
        public class BeamMouseButtonEventArgs : MouseButtonEventArgs
        {
            // The MousePosition property is a new piece of data that we're adding to the MouseButtonEventArgs class. 
            // This property allows us to store the position of the mouse on the screen at the moment when the mouse button event occurred.
            // MousePosition is of type Point, which is a structure representing a 2D point with X and Y coordinates.
            // This data will provide more detailed context for the mouse event than what is originally provided by MouseButtonEventArgs alone.
            public Point MousePosition { get; }

            // Constructor for BeamMouseButtonEventArgs takes two parameters:
            // 1. originalArgs (MouseButtonEventArgs): This represents the original event data that triggered the event. 
            // 2. mousePosition (Point): This is the custom data that we're adding to the event to track where the mouse was located during the event.
            // In the constructor, we pass the originalArgs to the base class constructor to initialize the inherited members, 
            // and then we store the mousePosition value in the MousePosition property.
            public BeamMouseButtonEventArgs(MouseButtonEventArgs originalArgs, Point mousePosition)
                // The base class constructor is called with the original mouse event data, specifically:
                // originalArgs.MouseDevice: The device (mouse) that triggered the event.
                // originalArgs.Timestamp: The timestamp of when the event occurred.
                // originalArgs.ChangedButton: The mouse button that was pressed or released during the event (e.g., Left, Right).
                // This ensures that the custom class inherits all of the original data from the base class, so the event is not missing any critical information.
                : base(originalArgs.MouseDevice, originalArgs.Timestamp, originalArgs.ChangedButton)
            {
                // Now, in addition to the data inherited from the base class, we assign the mousePosition 
                // that was passed to the constructor to the MousePosition property.
                // This will allow us to track the mouse's exact position when the event occurs.
                // In graphical applications or custom UI components, knowing the mouse position can be useful for tasks such as 
                // drawing shapes, detecting hover regions, dragging objects, etc.
                MousePosition = mousePosition;

                // The RoutedEvent is a property that represents the type of event that was raised. In WPF, events are routed
                // through the visual tree in a "bubbling" or "tunneling" manner. 
                // This is important because when an event is raised, it needs to be routed to the appropriate listeners or handlers
                // in the visual tree. By copying the RoutedEvent from the originalArgs, we are ensuring that the custom event
                // will be correctly routed according to the event's type, as if it were the original event.
                // This preserves the original behavior and routing mechanism of the event.
                RoutedEvent = originalArgs.RoutedEvent;

                // The Source property refers to the object that originally triggered the event. 
                // In the case of a mouse button event, this is typically the control or UI element
                // that the user clicked on (for example, a Button, a Canvas, a TextBox, etc.).
                // By copying the Source from the originalArgs, we preserve the context of the event—meaning the custom event
                // will behave exactly the same way as the original event in terms of its source.
                // This is crucial when working with event handlers, as they typically need to know which UI element generated the event.
                Source = originalArgs.Source;
            }
        }

        // Method to add a beam (Rectangle) and its corresponding label (TextBlock) to the _beamCanvas.
        // This method is responsible for adding both the visual representation of the beam (a Rectangle object)
        // and its associated label (a TextBlock that displays text, like the name or title of the beam) 
        // to the canvas so that they can be displayed in the user interface.
        private static void AddBeamToCanvas(Rectangle beam, TextBlock beamLabel)
        {
            // Adding the beam (a Rectangle) to the _beamCanvas
            // The beam is the visual representation of the object that the user can interact with.
            // By adding it to the _beamCanvas, it becomes part of the visual elements that are displayed to the user.
            // The beam will be rendered based on its properties (e.g., width, height, fill color, etc.).
            _beamCanvas.Children.Add(beam);

            // Adding the TextBlock (beamLabel) to the _beamCanvas.
            // The beamLabel is a TextBlock that serves as a label or description for the beam.
            // This can include identifying text, like the name of the beam, which helps the user understand what the beam represents.
            // By adding the TextBlock to the canvas, it will be displayed in the UI relative to the beam.
            _beamCanvas.Children.Add(beamLabel);
        }

        // Method to add a beam (Rectangle) and its corresponding TextBox (beamLabel) to the _beamCanvas.
        // This method works similarly to AddBeamToCanvas, except it adds a TextBox instead of a TextBlock.
        private static void AddBeamTextBoxToCanvas(Rectangle beam, TextBox beamLabel)
        {
            // Adding the beam (Rectangle) to the _beamCanvas.
            // Just like in AddBeamToCanvas, we first add the beam (a Rectangle) to the canvas so that it becomes part of the visual UI.
            // This step allows the user to see and interact with the beam within the canvas area.
            _beamCanvas.Children.Add(beam);

            // Adding the TextBox (beamLabel) to the _beamCanvas.
            // Unlike the TextBlock used in AddBeamToCanvas, this method adds a TextBox, which is an editable text field.
            // The TextBox allows the user to input or modify the text associated with the beam.
            // By adding the TextBox to the canvas, the user can interact with the text and change the label of the beam dynamically.
            _beamCanvas.Children.Add(beamLabel);
        }

        // The RemoveBeamFromCanvas method is a static method designed to remove a beam and its associated label 
        // from a canvas. In this case, the "beam" refers to a graphical element (likely a rectangle) that is displayed 
        // on a canvas, and the method will also remove a text label (represented by a TextBlock) that is associated with 
        // that beam, if it exists. This method is useful in scenarios where dynamic removal of graphical objects (such as beams) 
        // and their associated metadata (like labels) from a canvas is required. 
        public static void RemoveBeamFromCanvas(Rectangle beam)
        {
            // Try to find an associated label for the beam in the beamLabels dictionary.
            // The beamLabels dictionary maps a Rectangle (beam) to a TextBlock (label) that represents
            // the beam's text or description. The TryGetValue method attempts to retrieve the label 
            // associated with the given beam. If the beam has an associated label, it returns true and 
            // assigns the TextBlock to the "label" variable; otherwise, it returns false and does nothing.
            if (beamLabels.TryGetValue(beam, out TextBlock label))
            {
                // If a label exists for the beam, we remove the label from the canvas. 
                // _beamCanvas.Children is a collection of all child elements on the canvas, and 
                // the Remove method removes the label (a TextBlock) from this collection, thus removing it 
                // from the visual display of the canvas. 
                // Removing the label ensures that the beam's associated text is no longer visible when the beam is removed.
                _beamCanvas.Children.Remove(label);

                // After the label is removed from the canvas, we also remove it from the beamLabels dictionary.
                // The beamLabels dictionary maintains a mapping between beams and their corresponding labels. 
                // By removing the label from the dictionary, we ensure that no references to the label 
                // remain in memory, which helps avoid potential memory leaks or stale references.
                beamLabels.Remove(beam);
            }

            // After dealing with the label (if it exists), we now proceed to remove the beam itself from the canvas. 
            // The beam itself is represented by a Rectangle, and _beamCanvas.Children is again the collection 
            // of all child elements on the canvas. The Remove method removes the Rectangle (the beam) from this collection.
            // This will remove the visual representation of the beam from the canvas, effectively deleting it from the user interface.
            _beamCanvas.Children.Remove(beam);
        }

        // This method applies horizontal constraints to a beam's new position, ensuring it does not 
        // overlap with other beams and remains within the boundaries of the canvas. The method takes 
        // three parameters:
        // - newLeft: The intended new horizontal position (X-coordinate) of the beam.
        // - beamWidth: The width of the beam (Rectangle), which is used to determine boundaries.
        // - newTop: The vertical position (Y-coordinate) of the beam (used only for overlap checks).
        public static double ApplyHorizontalConstraints(double newLeft, double beamWidth, double newTop)
        {
            // Step 1: Check if the new beam position causes any horizontal overlap with existing beams.
            // The IsOverlappingHorizontally function checks whether the new horizontal position
            // causes the beam to overlap with other beams that are already placed on the canvas
            // at the same vertical position (same Y value). 
            if (IsOverlappingHorizontally(newLeft, beamWidth, newTop))
            {
                // If an overlap is detected, the method returns the current horizontal position 
                // of the selected beam (using Canvas.GetLeft(selectedBeam)), thus preventing the beam 
                // from being moved to the new position. This prevents collisions with other beams.
                return Canvas.GetLeft(selectedBeam); // Prevent movement if there's a collision.
            }

            // Step 2: Ensure that the beam stays within the left and right boundaries of the canvas.
            // This step prevents the beam from moving beyond the edges of the canvas. The boundaries 
            // are calculated to ensure the beam does not get pushed out of the visible area.

            // **Optional**: The following lines were commented out in the original code, but they provide
            // an alternative approach to determining the beam's boundaries.
            // Uncommenting the lines would enforce the beam not to go beyond the left or right edge 
            // of the canvas. The `newLeft` position is constrained to be at least 0 (left edge) and 
            // at most `beamCanvas.ActualWidth - beamWidth` (right edge).

            // newLeft = Math.Max(0, newLeft); // Prevent the beam from moving past the left edge.
            // double maxLeft = beamCanvas.ActualWidth - beamWidth; // Calculate the right boundary.

            // Step 3: Get the maximum possible left position for the beam. This can be determined based
            // on either the view model or a default value. The `GetMaxLeftBoundary` function is used
            // here to calculate the maximum allowed position of the beam, ensuring that it doesn't go 
            // beyond the right edge of the canvas (taking the width of the beam into account).
            double maxLeft = GetMaxLeftBoundary(beamWidth);

            // Step 4: Prevent the beam from moving past the leftmost edge of the canvas. The `Math.Max` 
            // function is used to ensure that the new horizontal position (newLeft) is not less than 0.
            // This ensures that the beam stays inside the left boundary of the canvas.
            newLeft = Math.Max(0, newLeft); // Prevent the beam from moving past the left edge.

            // Step 5: Apply the right boundary to prevent the beam from moving past the right edge of 
            // the canvas. The `Math.Min` function is used to ensure that the final value of newLeft 
            // is within the range [0, maxLeft], where `maxLeft` is the calculated right boundary. 
            return Math.Min(newLeft, maxLeft); // Apply the max boundary to prevent moving past the right edge.
        }

        // This method checks if the selected beam overlaps horizontally with any other beams 
        // on the canvas at the same vertical (Y) position. The overlap check only happens 
        // for beams that share the same Y coordinate (newTop). If any beam horizontally overlaps 
        // with the selected beam based on the new position, the method returns true, otherwise false.
        private static bool IsOverlappingHorizontally(double newLeft, double beamWidth, double newTop)
        {
            // Step 1: Iterate through all the beams currently placed on the canvas.
            // We use _beamCanvas.Children.OfType<Rectangle>() to get all the Rectangle objects (representing beams) 
            // from the canvas and iterate through each of them to check for potential overlap.
            foreach (var otherBeam in _beamCanvas.Children.OfType<Rectangle>())
            {
                // Step 2: Skip the comparison of the selected beam with itself.
                // Since we're checking for overlaps with other beams, we need to ensure that the 
                // selected beam is not being compared against itself. Therefore, we simply skip 
                // this iteration if the current `otherBeam` is the same as the `selectedBeam`.
                if (otherBeam != selectedBeam) // Don't check against itself
                {
                    // Step 3: Get the current position and size of the other beam.
                    // Here, we extract the left position, width, and top position of the `otherBeam` 
                    // (which is the beam we are checking for overlap against) to evaluate if there is 
                    // an overlap in the horizontal direction.

                    double otherLeft = Canvas.GetLeft(otherBeam);  // X position of the other beam
                    double otherWidth = otherBeam.Width;           // Width of the other beam
                    double otherTop = Canvas.GetTop(otherBeam);    // Y position of the other beam

                    // Step 4: Check if the selected beam overlaps horizontally with the other beam.
                    // The overlap logic focuses on comparing the X-axis positions of the two beams.
                    // We only check for overlap if both beams are at the same vertical position (newTop).
                    // The condition checks:
                    // - Whether the left edge of the selected beam (newLeft) is within the width of the other beam.
                    // - Whether the right edge of the selected beam (newLeft + beamWidth) crosses into the left side of the other beam.
                    // If either condition is true, it indicates that there is an overlap in the horizontal (X) direction.

                    // The condition is explained as:
                    // - `newTop == otherTop`: Ensure both beams are at the same vertical position (Y-coordinate).
                    // - `newLeft < otherLeft + otherWidth`: Ensure the left edge of the selected beam is to the left of the right edge of the other beam.
                    // - `newLeft + beamWidth > otherLeft`: Ensure the right edge of the selected beam is to the right of the left edge of the other beam.

                    if (newTop == otherTop && newLeft < otherLeft + otherWidth && newLeft + beamWidth > otherLeft)
                    {
                        // If the overlap condition is met, we immediately return true, indicating that 
                        // the selected beam overlaps with another beam horizontally.
                        return true; // There's an overlap in the X direction
                    }
                }
            }

            // Step 5: If no overlap was found after checking all beams, return false.
            // If none of the beams overlap with the selected beam, the method returns false 
            // to indicate that the selected beam does not cause any overlap horizontally.
            return false; // No overlap
        }

        // This method calculates the maximum possible horizontal position (left boundary) 
        // where a beam can be placed on the canvas. It takes into account the width of 
        // the beam and ensures that the beam will not move beyond a certain right edge of the canvas.
        // This function assumes a fixed right canvas boundary of 600 pixels (this can be adjusted if needed).
        private static double GetMaxLeftBoundary(double beamWidth)
        {
            // Step 1: Calculate the maximum left position based on the beam's width.
            // The maximum position on the left is the canvas width (600 pixels) minus the width of the beam.
            // This calculation ensures that the beam will not be placed so far to the right that it extends
            // beyond the right edge of the canvas.
            var maxLeft = 600 - beamWidth; // The rightmost position where the beam's left edge can be positioned

            // Step 2: Return the calculated maximum left boundary.
            // The result of this calculation is returned, which is the maximum horizontal position where
            // the beam can be placed. This ensures that the beam stays within the bounds of the canvas.
            return maxLeft;
        }

        // This method is responsible for cleaning up and removing specific UI elements 
        // from the canvas. It is used to remove buttons, combo boxes, or any other 
        // UI elements that are no longer required in the user interface.
        public static async Task RemoveItems(Button deleteButton, Button addButton, ComboBox lengthComboBox)
        {
            // Step 1: Remove the Delete Button from the canvas.
            // The RemoveUIElement method is called to handle the removal of the Delete Button.
            // This ensures that the Delete Button is removed from the canvas without any issues.
            await RemoveUIElement(deleteButton);
            //await Dispatcher.Yield(DispatcherPriority.Background);
            // Step 2: Remove the Add Button from the canvas.
            // Similarly, the Add Button is also removed from the canvas using the RemoveUIElement method.
            await RemoveUIElement(addButton);
            //await Dispatcher.Yield(DispatcherPriority.Background);
            // Step 3: Remove the Length ComboBox from the canvas.
            // The Length ComboBox is removed from the canvas just like the buttons above.
            await RemoveUIElement(lengthComboBox);

            //await Dispatcher.Yield(DispatcherPriority.Background);
        }

        /// <summary>
        /// Removes the previous UI elements (such as buttons and combo boxes) from the canvas.
        /// - This method uses the `BeamHelper.RemoveItems` method to remove the specified UI elements (deleteButton, addButton, and lengthComboBox) from the canvas.
        /// </summary>
        /// <returns>A task representing the asynchronous operation to remove the UI elements.</returns>
        public static async Task RemovePreviousUIElements(Canvas beamCanvas)
        {
            var elementsToRemove = beamCanvas.Children
                .Cast<UIElement>()
                .Where(child =>
                    (child is Button btn && (btn.Content?.ToString() != " 追加 ")) ||
                    child is ComboBox || child is TextBox)
                .ToList();

            foreach (var element in elementsToRemove)
            {
                beamCanvas.Children.Remove(element);
            }

            await Task.CompletedTask;
        }
        public static async Task RemoveAllUIElements(Canvas beamCanvas)
        {
            var elementsToRemove = beamCanvas.Children
                .Cast<UIElement>()
                .Where(child =>
                    child is Button btn ||
                    child is ComboBox)
                .ToList();

            foreach (var element in elementsToRemove)
            {
                beamCanvas.Children.Remove(element);
            }

            await Task.CompletedTask;
        }
        // This method handles the removal of a UI element (such as a button, combo box, etc.) 
        // from the canvas. It ensures that only valid elements that are already present in the canvas
        // will be removed to avoid any errors or exceptions.
        private static async Task RemoveUIElement(UIElement element)
        {
            // Step 1: Check if the element is not null and if it exists on the canvas.
            // This condition ensures that we are not attempting to remove a null or non-existing element,
            // which would lead to an exception.
            if (element != null && _beamCanvas.Children.Contains(element))
            {
                // Step 2: Remove the UI element from the canvas.
                // If the element is valid (not null) and is present on the canvas, we remove it from the _beamCanvas' Children collection.
                _beamCanvas.Children.Remove(element);
            }
        }

        // Helper method to extract the ID from the beam name.
        // This method assumes that the beam name follows a specific format where the ID is located
        // after the last underscore ('_') in the name. It attempts to parse the part after the 
        // last underscore as an integer, returning it as the ID if successful, or a default/error 
        // value if parsing fails.
        public static Guid GetBeamIdFromName(string name)
        {
            // Step 1: Check if the name contains an underscore ('_')
            // This is important because the method expects the name to have a specific format.
            // If there is no underscore, we assume that the name doesn't follow the expected structure.
            //if (name.Contains('_'))
            //{
            //    // Step 2: Split the name by the underscore character and get the last part
            //    // The Split method divides the name into an array based on the underscore separator.
            //    // We use Last() to get the part that comes after the last underscore.
            //    string numericPart = name.Split('_').Last(); // Get the part after the last underscore

            //    // Step 3: Try to parse the numeric part as an integer
            //    // The numeric part is expected to represent an integer, which will be the ID.
            //    // The TryParse method is used to safely attempt parsing without throwing exceptions.
            //    if (int.TryParse(numericPart, out int id))
            //    {
            //        // Step 4: Return the parsed ID if the parsing was successful
            //        return id; // Successfully parsed the numeric part as an integer
            //    }
            //    else
            //    {
            //        // Step 5: Handle the case where the numeric part is not a valid integer
            //        // If parsing fails, we can handle it by returning a default error value (-1 in this case).
            //        // Alternatively, an exception could be thrown if it's necessary to enforce strict validation.
            //        return -1; // Default or error value indicating parsing failure
            //    }
            //}
            //else
            //{
            //    // Step 6: Handle the case where the name doesn't contain an underscore
            //    // If the name doesn't follow the expected format (no underscore), return a default value.
            //    // This allows us to gracefully handle names that don't conform to the expected structure.
            //    return -1; // Default or error value indicating the absence of the underscore
            //}
            if (string.IsNullOrEmpty(name) || !name.Contains('_'))
                return DbHelper.GuidFromString("-1");

            var parts = name.Split('_');
            return Guid.TryParse(parts[^1], out Guid id) ? id : DbHelper.GuidFromString("-1");
        }
        public static Guid ExtractGuidFromName(string name)
        {
            if (string.IsNullOrWhiteSpace(name))
                return DbHelper.GuidFromString("-1");

            var parts = name.Split('_');
            var lastPart = string.Join("-", parts.Skip(1)); // join all Guid segments with '-'

            return Guid.TryParse(lastPart, out Guid id)
                ? id
                : DbHelper.GuidFromString("-1");
        }


        // Updates the position of a beam's label to ensure it stays centered relative to the beam.
        // This method assumes that there is a collection of beam labels, and it moves the associated
        // label based on the left position of the beam and its width.
        public static async Task UpdateBeamLabelPosition(Rectangle beam, double beamLeft)
        {
            // Step 1: Try to retrieve the label associated with the beam from the beamLabels dictionary
            // The beamLabels dictionary stores the relationship between beams (Rectangle objects) and their
            // corresponding labels (TextBlock objects). We use TryGetValue to safely attempt to retrieve the label
            // without throwing an exception if the beam doesn't have a corresponding label.
            if (beamLabels.TryGetValue(beam, out TextBlock label))
            {
                // Step 2: Calculate the new position for the label to center it relative to the beam
                // The label's position needs to be adjusted so that it is horizontally centered above or below the beam.
                // The beam's left position (`beamLeft`) is the starting point.
                // To center the label, we calculate the horizontal offset as the difference between the beam's width
                // and the label's width, divided by 2. This gives us the necessary horizontal offset to center the label.
                // We then add this offset to the beam's left position to get the new position for the label.
                Canvas.SetLeft(label, beamLeft + (beam.Width - label.ActualWidth) / 2); // Center the label
            }
        }

        // Helper method to calculate the new left position based on mouse movement
        public static double CalculateNewLeftPosition(Point currentPosition)
        {
            // Calculate the new left position of the beam based on the current mouse position
            // and the previously recorded mouse offset. This ensures smooth and accurate movement
            // of the beam when the user drags it across the canvas.
            return currentPosition.X - mouseOffset.X;
        }

        // Helper method to update the beam's position on the canvas
        public static async Task UpdateBeamPositionOnCanvas(double newLeft, double newTop)
        {
            // Set the new position of the beam on the canvas using the provided left and top values.
            // This updates the beam's location based on the new calculated position from the mouse movement.
            Canvas.SetLeft(selectedBeam, newLeft);
            Canvas.SetTop(selectedBeam, newTop);
        }

        public static double GetSafeLeft(UIElement element)
        {
            double left = Canvas.GetLeft(element);
            return double.IsNaN(left) ? 0 : left;
        }

        public static double GetSafeRight(UIElement element)
        {
            double right = Canvas.GetRight(element);
            return double.IsNaN(right) ? 0 : right;
        }

        public static Task AnimateCanvasLeftAsync(UIElement target, double to, double durationSeconds)
        {
            var tcs = new TaskCompletionSource<bool>();

            var animation = new DoubleAnimation
            {
                To = to,
                Duration = TimeSpan.FromSeconds(durationSeconds),
                EasingFunction = new CubicEase { EasingMode = EasingMode.EaseInOut }
            };

            animation.Completed += (s, e) => tcs.SetResult(true);

            Storyboard.SetTarget(animation, target);
            Storyboard.SetTargetProperty(animation, new PropertyPath("(Canvas.Left)"));

            var storyboard = new Storyboard();
            storyboard.Children.Add(animation);
            storyboard.Begin();

            return tcs.Task;
        }
    }

    public static class Beam
    {
        public static string Label { get; set; } = string.Empty; // for database/UI
        public static double X { get; set; }
        public static double Y { get; set; }
        public static double Width { get; set; }
        public static double Height { get; set; }
        public static Rectangle? Shape { get; set; } // optional: actual Rectangle object
    }
}
```