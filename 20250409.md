# 🛠️ **Reading a JWW CAD File and Saving it as JSON in a WPF Application**



## 🔹 Step 1: File Open Dialog and File Path Assignment

### Code:

```csharp
if (openFileDialog.ShowDialog() == true)
{
    data.CadData.FilePath = openFileDialog.FileName;

    var document = CreateDisplay2D();
    document.Title = Path.GetFileName(openFileDialog.FileName);
    Documents.Add(document);
    DockingManager.ActiveContent = document;

    // UI updates (change function panel)
}
```

### 🔍 Explanation:

- `openFileDialog.ShowDialog()` shows the file open dialog.
  - Returns `true` if a file is selected by the user.
- `data.CadData.FilePath = openFileDialog.FileName;`
  - `data` is your global/shared instance of `FwData`.
  - `CadData` is a property of `FwData` that stores information about the CAD file.
  - `FilePath` is where you store the path of the `.jww` file the user selected.

---

## 🔹 Step 2: Reading the JWW File with `JwwReader`

### Code:

```csharp
private void ReadJwwFile()
{
    var reader = new JwwControl.JwwReader();
    try
    {
        reader.Read(data.CadData.FilePath, (r) => ReadFileView(r));
    }
    finally
    {
        reader.Dispose();
    }
}
```

### 🔍 Explanation:

- `JwwReader` is a custom class for reading `.jww` CAD files.
- `Read()` method accepts:
  - The file path to read.
  - A lambda function that’s called after reading: `(r) => ReadFileView(r)`
    - `r` is the reader that now contains parsed file data.
- `Dispose()` releases any native memory used by `JwwReader`.

---

## 🔹 Step 3: Handling the Parsed File (`ReadFileView`)

### Code:

```csharp
private void ReadFileView(JwwControl.JwwReader reader)
{
    if (data != null)
    {
        ImportJwwData import = new ImportJwwData(reader, data, _readJwwForm);
        _readJwwForm.SetBounds();
        _readJwwForm.CreateShapeDictionary();
        
        // ✅ Save to JSON
        data.SerializeFileGen();
    }
}
```

### 🔍 Explanation:

- `reader` now contains all CAD data after parsing the `.jww` file.
- `ImportJwwData` is a class that takes the `reader` and uses it to fill in the internal data structure:
  - Fills in `CadData`, like shapes, layers, lines, etc.
- `_readJwwForm.SetBounds()` might calculate bounding boxes.
- `_readJwwForm.CreateShapeDictionary()` sets up shape references.
- Finally, `data.SerializeFileGen();` writes everything to a `.json` file.

---

## 🔹 Step 4: Structure of `FwData`

```csharp
public class FwData
{
    public Operation Operation { get; set; }
    public MenuItemState MenuItemState { get; set; }
    public CadData CadData { get; set; }
    public Area4UserInputData Area4UserInputData { get; set; }

    // Singleton pattern
    static FwData? instance = null;
    public static FwData GetInstatnce()
    {
        if (instance == null)
            instance = new FwData();
        return instance;
    }

    public FwData()
    {
        Operation = new Operation();
        CadData = new CadData();
        Area4UserInputData = new Area4UserInputData();
        MenuItemState = new MenuItemState();
    }
}
```

### 🔍 Explanation:

- `FwData` is a **master container** for all shared data across your app.
- Uses Singleton (`GetInstatnce()`) to avoid multiple instances.
- `CadData` is where the CAD info (from JWW file) is stored.

---

## 🔹 Step 5: Saving to JSON

### Code:

```csharp
public void SerializeFileGen()
{
    if(!Directory.Exists(AppDbConfig.FwDataJsonSerializeDirectoryPath))
    {
        Directory.CreateDirectory(AppDbConfig.FwDataJsonSerializeDirectoryPath);
    }

    var options = new JsonSerializerOptions
    {
        WriteIndented = true,
        Converters = { 
            new ShapeDataJsonConverter<List<ShapeData>>(), 
            new ShapeDataJsonConverter<List<List<ShapeData>>>() 
        }
    };

    var json = JsonSerializer.Serialize(this, options);
    var path = AppDbConfig.FwDataJsonSerializeFilePath;
    File.WriteAllText(path, json);
}
```

### 🔍 Explanation:

- Checks if the folder exists. If not, it creates it.
- Configures `JsonSerializerOptions`:
  - `WriteIndented = true` makes it human-readable.
  - Adds custom converters for shapes (so your `ShapeData` lists can be serialized correctly).
- Serializes `this` — the current `FwData` instance.
- Writes the resulting JSON to a file.

---

## 🔹 Related Code: JSON Deserialization

### Code:

```csharp
public void JsonFileDeserialize()
{
    var path = AppDbConfig.FwDataJsonSerializeFilePath;
    if (File.Exists(path))
    {
        string json = File.ReadAllText(path);
        var options = new JsonSerializerOptions
        {
            Converters = { 
                new ShapeDataJsonConverter<List<ShapeData>>(), 
                new ShapeDataJsonConverter<List<List<ShapeData>>>() 
            }
        };

        var deserialized = JsonSerializer.Deserialize<FwData>(json, options);
        if (deserialized != null)
        {
            this.Operation = deserialized.Operation;
            this.CadData = deserialized.CadData;
        }
    }
}
```

### 🔍 Explanation:

- Reads saved JSON file from disk.
- Uses same converters to deserialize into `FwData`.
- Updates the current instance (`this`) with the loaded data.

---


# 📁 JWW CAD File Reader and JSON Export in WPF

## ✨ Overview
This guide walks through the complete process of:
- Opening a `.jww` CAD file in a WPF application
- Parsing the file using `JwwReader`
- Populating application state (`FwData`)
- Serializing that data to a `.json` file

---

## 🗂 Step-by-Step Explanation

### ✉️ 1. Open File Dialog and Store Path
```csharp
if (openFileDialog.ShowDialog() == true)
{
    data.CadData.FilePath = openFileDialog.FileName;
    var document = CreateDisplay2D();
    document.Title = Path.GetFileName(openFileDialog.FileName);
    Documents.Add(document);
    DockingManager.ActiveContent = document;
}
```
- Opens the file selector
- Stores the selected file path in `data.CadData.FilePath`
- Creates and displays a 2D viewer tab for the file

---

### ✍️ 2. Reading the JWW File
```csharp
var reader = new JwwControl.JwwReader();
reader.Read(data.CadData.FilePath, (r) => ReadFileView(r));
reader.Dispose();
```
- Instantiates `JwwReader`
- Calls `Read()` to parse the file
- Passes the reader object to `ReadFileView()`
- Frees native resources using `Dispose()`

---

### 📚 3. Process the Reader Object
```csharp
private void ReadFileView(JwwControl.JwwReader reader)
{
    if (data != null)
    {
        ImportJwwData import = new ImportJwwData(reader, data, _readJwwForm);
        _readJwwForm.SetBounds();
        _readJwwForm.CreateShapeDictionary();
        data.SerializeFileGen();
    }
}
```
- Converts reader content into usable application data
- `ImportJwwData` maps layers, shapes, etc. into `data.CadData`
- Calls `SerializeFileGen()` to save the current state to JSON

---

### ⚡ Singleton Data Class: `FwData`
```csharp
public class FwData
{
    public Operation Operation { get; set; }
    public CadData CadData { get; set; }
    public Area4UserInputData Area4UserInputData { get; set; }
    public MenuItemState MenuItemState { get; set; }

    static FwData? instance = null;
    public static FwData GetInstatnce()
    {
        if (instance == null) instance = new FwData();
        return instance;
    }

    public FwData()
    {
        Operation = new Operation();
        CadData = new CadData();
        Area4UserInputData = new Area4UserInputData();
        MenuItemState = new MenuItemState();
    }
}
```
- Global state container for CAD, operation state, and user input
- Implements Singleton pattern to ensure only one instance exists

---

### 🔐 Save to JSON: `SerializeFileGen()`
```csharp
public void SerializeFileGen()
{
    if (!Directory.Exists(AppDbConfig.FwDataJsonSerializeDirectoryPath))
        Directory.CreateDirectory(AppDbConfig.FwDataJsonSerializeDirectoryPath);

    var options = new JsonSerializerOptions
    {
        WriteIndented = true,
        Converters = {
            new ShapeDataJsonConverter<List<ShapeData>>(),
            new ShapeDataJsonConverter<List<List<ShapeData>>>()
        }
    };

    var json = JsonSerializer.Serialize(this, options);
    File.WriteAllText(AppDbConfig.FwDataJsonSerializeFilePath, json);
}
```
- Writes `FwData` instance as pretty JSON
- Uses custom converters for complex shape objects

---

### ♻️ Load JSON: `JsonFileDeserialize()`
```csharp
public void JsonFileDeserialize()
{
    var path = AppDbConfig.FwDataJsonSerializeFilePath;
    if (File.Exists(path))
    {
        string json = File.ReadAllText(path);
        var options = new JsonSerializerOptions
        {
            Converters = {
                new ShapeDataJsonConverter<List<ShapeData>>(),
                new ShapeDataJsonConverter<List<List<ShapeData>>>()
            }
        };
        var deserialized = JsonSerializer.Deserialize<FwData>(json, options);
        if (deserialized != null)
        {
            this.Operation = deserialized.Operation;
            this.CadData = deserialized.CadData;
        }
    }
}
```
- Loads previously saved file to restore CAD state
- Used when reopening saved CAD work or importing a project

---

## 🔗 Optional: Save As JSON Button
```csharp
<Button Content="Save As JSON" Click="OnSaveJsonClick"/>

private void OnSaveJsonClick(object sender, RoutedEventArgs e)
{
    data.SerializeFileGen();
    MessageBox.Show("Saved successfully to JSON.");
}
```

---

## 📄 Summary
| Component        | Purpose                                       |
|------------------|-----------------------------------------------|
| `JwwReader`      | Loads .jww CAD file contents                  |
| `ImportJwwData`  | Populates internal structures from reader     |
| `FwData`         | Singleton holding all working data            |
| `SerializeFileGen()` | Converts all data into JSON and saves it     |
| `JsonFileDeserialize()` | Loads JSON file and restores CAD state       |

---



