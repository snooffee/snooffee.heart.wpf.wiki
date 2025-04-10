## ✅ Updating JSON Data into SQLite Database

### 1. Understanding the Process

1. **Read Data from a CAD File**: Imagine you have a digital drawing (like a blueprint) stored in a CAD file. We want to read the information from this file.

2. **Convert the Data to JSON**: Once we have the data, we'll convert it into a format called JSON (JavaScript Object Notation). Think of JSON as a way to organize data so that it's easy to read and write.

3. **Store the Data into SQLite Database**: After converting the data to JSON, we'll store it into a database called SQLite. A database is like a digital filing cabinet where we can keep our data organized and safe.

4. **Set Default Values**: While storing the data, we'll ensure that if some information is missing (like a blank space), we set default values. For example, if a text is missing, we'll set it to an empty string `""`, and if a number is missing, we'll set it to `0`.

---

<details>
<summary>2. Setting Up the Environment</summary>

Before we start coding, make sure you have the following set up:

- **Visual Studio**: This is a tool where we write our C# code. You can download it from [here](https://visualstudio.microsoft.com/).

- **SQLite**: This is our database. Don't worry; we'll guide you on how to set it up.

</details>

---

<details>
<summary>3. Writing the Code</summary>

Now, let's go through the code step by step:

```csharp
private void ReadFileView(JwwControl.JwwReader reader)
{
    if (data != null)
    {
        // Step 1: Import data from the CAD file
        ImportJwwData import = new ImportJwwData(reader, data, _readJwwForm);
        _readJwwForm.SetBounds();
        _readJwwForm.CreateShapeDictionary();

        // Step 2: Convert the imported data to JSON format
        var options = new JsonSerializerOptions
        {
            WriteIndented = true,
            Converters = { new ShapeDataJsonConverter<List<ShapeData>>(), new ShapeDataJsonConverter<List<List<ShapeData>>>() }
        };

        var json = JsonSerializer.Serialize(data, options);
        var jObject = JObject.Parse(json);
        var shapesToken = jObject["CadData"]?["ReadShapeData"]?["Shapes"];
        if (shapesToken == null) return;

        // Step 3: Convert the JSON data to a list of CadDataModel objects
        var shapes = shapesToken.ToObject<List<CadDataModel>>();

        // Step 4: Store the data into the SQLite database
        using (var dbContext = new AppDbContext())
        {
            var tableName = "CadTable";
            if (!AppDbConfig.TableMappings.TryGetValue(tableName, out Type entityType))
                throw new InvalidOperationException($"Unknown table name: {tableName}");

            var dbSetProperty = dbContext.GetType().GetProperty(tableName);
            var tableDbSet = dbSetProperty?.GetValue(dbContext)
                                ?? throw new InvalidOperationException($"Table '{tableName}' not found or DbSet is null.");

            var tableDbSetGeneric = TypeCastingHelper.CastDbSet(entityType, tableDbSet);

            // Step 5: Normalize the properties of the models
            DbHelper.NormalizeModelProperties(shapes);

            var updateMethod = typeof(DbHelper)
                .GetMethod(nameof(DbHelper.DbSet))
                .MakeGenericMethod(entityType);

            using (var dbContext = new AppDbContext())
            {
               shapes.ForEach(item =>
               {
                  dbContext.Set<T>().Attach(item);
 
                 dbContext.Entry(item).State = tableDbSetGeneric.Any(e => e.Id == item.Id) ? EntityState.Modified : EntityState.Added;
               });

               dbContext.SaveChanges();
            }
        }
    }
}
```

</details>

---

<details>
<summary>4. Detailed Explanation</summary>

Let's break down the code:

1. **Reading the CAD File**:
   - `ImportJwwData import = new ImportJwwData(reader, data, _readJwwForm);`: This line reads the data from the CAD file.
   - `_readJwwForm.SetBounds();` and `_readJwwForm.CreateShapeDictionary();`: These lines set up the necessary configurations for the data.

2. **Converting Data to JSON**:
   - We create `JsonSerializerOptions` to define how we want to convert our data to JSON.
   - `JsonSerializer.Serialize(data, options);`: This line converts our data to a JSON string.
   - `JObject.Parse(json);`: Parses the JSON string into a JObject for easier manipulation.

3. **Extracting Shapes from JSON**:
   - We navigate through the JSON object to find the "Shapes" data.
   - `shapesToken.ToObject<List<CadDataModel>>();`: Converts the JSON token to a list of `CadDataModel` objects.

4. **Storing Data into SQLite Database**:
   - We create a database context using `AppDbContext()`.
   - We determine the table name and ensure it exists in our database configuration.
   - We retrieve the corresponding DbSet for the table.
   - `DbHelper.NormalizeModelProperties(shapes);`: This method ensures that all properties have default values if they are null.
   - We dynamically invoke the `DbSet` method to update our database with the new data.

</details>

---

<details>
<summary>5. Normalizing Model Properties</summary>

The `NormalizeModelProperties` method ensures that all properties in our models have default values if they are null:

```csharp
public static void NormalizeModelProperties<T>(IEnumerable<T> models)
{
    foreach (var model in models)
    {
        var props = model.GetType()
                         .GetProperties(BindingFlags.Public | BindingFlags.Instance)
                         .Where(p => p.CanRead && p.CanWrite);

        foreach (var prop in props)
        {
            var propType = prop.PropertyType;

            if (propType == typeof(string))
            {
                var value = prop.GetValue(model) as string;
                if (value == null)
                    prop.SetValue(model, "");
            }
            else if (propType == typeof(double) || propType == typeof(float))
            {
                var value = prop.GetValue(model);
                if (value == null)
                    prop.SetValue(model, 0.0);
            }
            else if (propType == typeof(int) || propType == typeof(long) || propType == typeof(uint))
            {
                var value = prop.GetValue(model);
                if (value == null)
                    prop.SetValue(model, 0);
            }
        }
    }
}
```

This method goes through each property of the model and checks if it's null. If it is, it assigns a default value (`""` for strings and `0` for numbers).

</details>

---


## ✅ Example Json file data
<details>
<summary>Json Data</summary>

```json
{
  "Operation": {
    "Items": [],
    "Documents": [
      {
        "Guid": "43820562-3e24-47cb-9962-fa9097faef9b",
        "ContentId": "43820562-3e24-47cb-9962-fa9097faef9b",
        "Title": "\uFF21\u30DE\u30F3\u30B7\u30E7\u30F325d.jww"
      }
    ],
    "ScaleDenominator": "200",
    "IsSyuruiSiteizumiSenHihyouji": false,
    "IsKutaiSenHyouji": false,
    "IsHokaSenHyouji": false,
    "CompositeDisposable": [],
    "Messenger": {}
  },
  "MenuItemState": {
    "SelectedActiveFloor": {
      "FloorPosition": 2,
      "double_Height": 0,
      "Base": "R FL",
      "BaseHeight": 12500,
      "Symbol": 1,
      "Name": "R",
      "str_Height": "0"
    },
    "IndexSelectedActiveFloor": 0,
    "SelectedBase": {
      "FloorPosition": 2,
      "double_Height": 0,
      "Base": "R FL",
      "BaseHeight": 12500,
      "Symbol": 1,
      "Name": "R",
      "str_Height": "0"
    },
    "CompositeDisposable": [],
    "Messenger": {}
  },
  "CadData": {
    "GroupNo": 1,
    "FilePath": "C:\\jww\\\uFF21\u30DE\u30F3\u30B7\u30E7\u30F325d.jww",
    "CadModels": {
      "Models": [],
      "Vertices": []
    },
    "ReadShapeData": {
      "HeaderData": {}
	  "Shapes": [
        {
          "Start_x": 0,
          "Start_y": 0,
          "Start_z": 0,
          "End_x": 0,
          "End_y": 0,
          "End_z": 0,
          "Angle": 0,
          "Width": 0,
          "Pattern": 0,
          "Pitch": 0,
          "RandWide": 0,
          "ID": 2233,
          "GroupNo": 0,
          "IsDeleted": false,
          "IsSelected": false,
          "Color": 0,
          "Group": 0,
          "PenStyle": 1,
          "PenColor": 2,
          "PenWidth": 0,
          "Layer": 7,
          "GLayer": 0,
          "Flg": 0,
          "Type": 1
        },
		{
          "Start_x": 0,
          "Start_y": 0,
          "Start_z": 0,
          "End_x": 0,
          "End_y": 0,
          "End_z": 0,
          "MojiShu": 0,
          "SizeX": 0,
          "SizeY": 0,
          "Kankaku": 0,
          "DegKakudo": 0,
          "FontName": "",
          "String": "",
          "Width": 0,
          "IsBold": false,
          "IsItalic": false,
          "ID": 4455,
          "GroupNo": 0,
          "IsDeleted": false,
          "IsSelected": false,
          "Color": 0,
          "Group": 0,
          "PenStyle": 1,
          "PenColor": 5,
          "PenWidth": 0,
          "Layer": 3,
          "GLayer": 0,
          "Flg": -32768,
          "Type": 6
        },
      ],
      "ShapesList": [],
      "Images": []
    },
    "ReadModelData": {
      "Models": [],
      "Vertices": []
    },
    "StructureTree": {
      "BuildingInfo": {
        "Name": "\u540D\u79F0\u672A\u5B9A",
        "Symbol": 1,
        "Standard": 0,
        "UserDefined": [
          {
            "Name": "\u4F4F\u6240",
            "Content": "\u5343\u8449\u770C\u5343\u8449\u5E02\u82B1\u898B\u5DDD\u533A\u3053\u3066\u306F\u3057\u53F023-4"
          }
        ],
        "Floors": [
          {
            "double_Height": 0,
            "Base": "R FL",
            "BaseHeight": 12500,
            "Symbol": 1,
            "FloorPosition": 2,
            "Name": "R",
            "str_Height": "0"
          },
          {
            "double_Height": 3500,
            "Base": "3F FL",
            "BaseHeight": 9000,
            "Symbol": 1,
            "FloorPosition": 0,
            "Name": "3F",
            "str_Height": "3500"
          },
          {
            "double_Height": 4000,
            "Base": "2F FL",
            "BaseHeight": 5000,
            "Symbol": 1,
            "FloorPosition": 0,
            "Name": "2F",
            "str_Height": "4000"
          },
          {
            "double_Height": 4850,
            "Base": "1F FL",
            "BaseHeight": 150,
            "Symbol": 1,
            "FloorPosition": 3,
            "Name": "1F",
            "str_Height": "4850"
          },
          {
            "double_Height": 3000,
            "Base": "B1F FL",
            "BaseHeight": -2850,
            "Symbol": 1,
            "FloorPosition": 1,
            "Name": "B1F",
            "str_Height": "3000"
          }
        ]
      },
      "BuildingFrame": {
        "Name": null
      },
      "Component": {
        "Name": null
      }
    },
    "CreatingComponent": null
  },
  "Area4UserInputData": {
    "NowDisplayType": 0,
    "CreateComponentList": []
  }
}
```
</details>

---

## ✅ Step-by-Step Tutorial

<details>
<summary>Tutorial</summary>

### 🔢 Step 1: Understand the Entry Point
```csharp
private void ReadFileView(JwwControl.JwwReader reader)
```
- 🌐 This is where our journey starts.
- ✍️ This method reads a CAD file (like from JWW format) using a `reader`.

### 🔍 Step 2: Create Importer and Load CAD Data
```csharp
ImportJwwData import = new ImportJwwData(reader, data, _readJwwForm);
```
- ✨ We create an importer object to process the CAD file.
- ☑️ It fills our app data with shapes and info.

```csharp
_readJwwForm.SetBounds();
_readJwwForm.CreateShapeDictionary();
```
- ⚖️ Sets bounds and prepares dictionary of shapes.
- ⚙️ This sets up things for shape categorization.

### 🔖 Step 3: Convert to JSON
```csharp
var options = new JsonSerializerOptions { WriteIndented = true };
options.Converters.Add(new ShapeDataJsonConverter<List<ShapeData>>());
options.Converters.Add(new ShapeDataJsonConverter<List<List<ShapeData>>>());
```
- 🔄 We're telling the app how to convert data into JSON (text format).
- ⚖️ Indented JSON means it looks nice and readable.

### 🏑 Step 4: Extract Shape Data
```csharp
var json = JsonSerializer.Serialize(data, options);
var jObject = JObject.Parse(json);
```
- 🤖 Serialize = turn object → string
- ✏️ Parse it back so we can extract the shapes inside.

```csharp
var shapesToken = jObject["CadData"]?["ReadShapeData"]?["Shapes"];
if (shapesToken == null) return;
```
- ❓ Grab the shapes from nested JSON paths.
- ⚠️ Exit if no shapes are found.

### 🕊️ Step 5: Convert to Strongly Typed List
```csharp
var shapes = shapesToken.ToObject<List<CadDataModel>>();
```
- 🔖 Now we convert those JSON shapes into a real list of objects (typed model).

---

## 🕊️ Step 6: Set Up Database Context
```csharp
using (var dbContext = new AppDbContext())
```
- ⚙️ We open a connection to our database.
- ⌛ Using `using` ensures the database connection will close properly after we're done.

```csharp
var tableName = "CadTable";
```
- 🔎 We define which table we're going to work with.

```csharp
if (!AppDbConfig.TableMappings.TryGetValue(tableName, out Type entityType))
    throw new InvalidOperationException($"Unknown table name: {tableName}");
```
- ⛔ If the table isn't defined in our mapping, we throw an error.

### 🏛️ Step 7: Access the Table Dynamically
```csharp
var dbSetProperty = dbContext.GetType().GetProperty(tableName);
var tableDbSet = dbSetProperty?.GetValue(dbContext) ?? throw new InvalidOperationException(...);
```
- 💡 Reflection used to access a property by name (dynamically).

```csharp
var tableDbSetGeneric = TypeCastingHelper.CastDbSet(entityType, tableDbSet);
```
- 🦄 Converts to usable format for our generic method.

---

## ✨ Step 8: Normalize Model Default Values
```csharp
DbHelper.NormalizeModelProperties(shapes);
```
- ❌ Any `null` value is replaced with "" (for string) or `0` (for numbers).
- ✅ Ensures data is safe before inserting into DB.

---

## ⚙ Step 9: Call Generic Update Method
```csharp
var updateMethod = typeof(DbHelper).GetMethod(nameof(DbHelper.DbSet))
    .MakeGenericMethod(entityType);

updateMethod.Invoke(null, new[] { shapes, null, tableDbSetGeneric });
```
- 🚀 Dynamically calls:
```csharp
DbHelper.DbSet<T>(List<T>, List<T>, DbSet<T>)
```
- 📈 This is the function that will add/update/delete data in the database.

---

## 📚 `DbHelper.DbSet<T>` Detailed Explanation
```csharp
public static void DbSet<T>(List<T> envSetupList, List<T> deletedList, DbSet<T> dbSet)
```
- 🔎 If you give it a list, it'll figure out what to do with them:
  - Add new
  - Update old
  - Remove deleted

```csharp
if (envSetupList != null) AddOrUpdateRecords(envSetupList, dbSet);
if (deletedList != null) DeleteRecords(deletedList, dbSet);
```
- ✔️ We only run actions if we got data to work with.

---

## ✏️ `AddOrUpdateRecords<T>`
```csharp
using (var dbContext = new AppDbContext())
```
- 🏛️ Open DB connection again

```csharp
envSetupList.ForEach(item => { dbContext.Set<T>().Attach(item);
```
- 🚀 We attach each object to the DB context

```csharp
dbContext.Entry(item).State = dbSet.Any(e => e.Id == item.Id) ? EntityState.Modified : EntityState.Added;
```
- ➕ If exists: Modify
- ➖ If not: Add new

```csharp
dbContext.SaveChanges();
```
- 📋 Save all updates to the DB

---

## 🔗 `NormalizeModelProperties`
```csharp
foreach (var model in models) { ... }
```
- 🏠 Go through each model

```csharp
if (propType == typeof(string)) if (value == null) prop.SetValue(model, "");
```
- 📄 Empty string for missing text

```csharp
else if (propType == typeof(double?) || propType == typeof(int?) ... )
```
- 📅 Set 0.0 or 0 for missing numbers

</details>

---