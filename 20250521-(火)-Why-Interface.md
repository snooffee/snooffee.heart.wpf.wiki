# Why Interface required

`Using an interface in your generic method is a clean and type-safe way to guarantee that T has the properties you need, like Id, Label, Width, etc.`

---

## Code with Generic Issues
```csharp
public static async Task InsertBeamDataIntoJsonFile<T>(
    double newTopPosition,
    double leftPosition,
    string labelText
) where T : class, new()
{
    // Step 1: Generate a unique ID for the new beam.
    // A unique ID is required to identify each new beam entry. 
    // This is essential for distinguishing individual beams when storing and retrieving data.
    // Here, GenerateUniqueId is assumed to create a unique identifier, 
    // possibly based on the current timestamp or an incremented counter.
    int newId = GenerateUniqueId();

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
        Deleteable = 1                // A flag indicating if the beam can be deleted (1 means it can).
    };
    await DbHelper.InsertAsync(newBeamData, "temp_cad.db");


    // Update the target beam ID.
    // The unique ID generated for the new beam is stored in 'TargetBeamID'.
    // This could be used later for operations that reference this specific beam by its ID.
    TargetBeamID = newId;
}
```


---

### 🔧 Issues Corrected:

1. The code above uses properties like `Id`, `Label`, `Spec`, etc. on the generic type `T` — but generic types do not have those properties unless constrained.
2. Trying to use a `newBeam` object (like `newBeam.Width`) that wasn’t defined.
3. Fields like `GroupID`, `Spec`, `Factor`, and `TargetBeamID` are assumed to be in scope — I left them as-is, but you should inject or clarify them.
4. `new T { ... }` cannot work unless you use reflection or a shared interface/base class.

---

### ✅ Assumption: You have a common interface or base class

To make this clean, let's assume your entities (like Beam) implement an interface like this:

```csharp
public interface IBeamData
{
    int Id { get; set; }
    string Title { get; set; }
    int GroupId { get; set; }
    string Spec { get; set; }
    double Factor { get; set; }
    string Label { get; set; }
    double Width { get; set; }
    double Height { get; set; }
    double LeftPosition { get; set; }
    double TopPosition { get; set; }
    int Deleteable { get; set; }
}
```

---

### ✨ Improved Method

```csharp
public static async Task InsertBeamDataIntoJsonFile<T>(
    double newTopPosition,
    double leftPosition,
    string labelText,
    double width,
    double height
) where T : class, IBeamData, new()
{
    try
    {
        int newId = GenerateUniqueId();

        var newBeamData = new T
        {
            Id = newId,
            Title = "Beam",
            GroupId = GroupID,
            Spec = Spec,
            Factor = Factor,
            Label = labelText,
            Width = width,
            Height = height,
            LeftPosition = leftPosition,
            TopPosition = newTopPosition,
            Deleteable = 1
        };

        await DbHelper.InsertAsync(newBeamData, "temp_cad.db");
        TargetBeamID = newId;
    }
    catch (Exception ex)
    {
        Console.Error.WriteLine($"Failed to insert beam data: {ex.Message}");
    }
}
```

---

### 📝 Usage Example

```csharp
public static async Task CreateBeamAsync<T>() where T : class, IBeamData, new()
{
    await InsertBeamDataIntoJsonFile<MyBeam>(
        newTopPosition: 100,
        leftPosition: 200,
        labelText: "B-1",
        width: 300,
        height: 50
    );
}
```

The CreateBeamAsync must implement the IBeamData interface

```csharp
public class MyBeam : IBeamData
{
    public int Id { get; set; }
    public string Title { get; set; }
    public int GroupId { get; set; }
    public string Spec { get; set; }
    public double Factor { get; set; }
    public string Label { get; set; }
    public double Width { get; set; }
    public double Height { get; set; }
    public double LeftPosition { get; set; }
    public double TopPosition { get; set; }
    public int Deleteable { get; set; }
}
```

---

### ✅ Why This Is Great

* ✔️ **Compile-time safety**: You can’t accidentally pass in a class missing required properties.
* ✔️ **No need for reflection**: Your method stays fast and clean.
* ✔️ **Reusable**: You can create other beam-like classes that also implement `IBeamData`.



### 🔁 If You Don't Have an Interface

If you can’t or don’t want to use an interface like `IBeamData`, you'll need to use reflection or dynamic objects — but that sacrifices type safety and performance.
