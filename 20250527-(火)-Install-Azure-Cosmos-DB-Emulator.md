## 🧩 Option 1: Install Azure Cosmos DB Emulator (Windows)

### 1. **Download and Install**

Download the emulator from the official link:
📥 [https://learn.microsoft.com/en-us/azure/cosmos-db/local-emulator](https://learn.microsoft.com/en-us/azure/cosmos-db/local-emulator)

Click the installer and follow the instructions.

### 2. **Run the Emulator**

Once installed, search for:

> `Azure Cosmos DB Emulator`

and run it. It will launch a **web-based UI** at:

```
https://localhost:8081/_explorer/index.html
```

or start the emulator from the command-line
```powershell
Microsoft.Azure.Cosmos.Emulator.exe /Port=65000
```

This is the **Cosmos DB Data Explorer**, where you can test your databases.

### 3. **Connection String**

Use the following connection string in your app:

```json
AccountEndpoint=https://localhost:8081/;AccountKey=C2y6yDjf5/R+ob0N8A7Cgv30VRDjEWEHg==;
```

This is the **default emulator key**, safe to use in development.

---

## 🔌 Option 2: Using Docker (MacOS/Linux)

If you're not using Windows, you can run the Cosmos DB Emulator using **Docker** with an experimental image.

### Docker Command:

```bash
docker pull mcr.microsoft.com/cosmosdb/linux/azure-cosmos-emulator
```

Then run:

```bash
docker run -p 8081:8081 -p 10250-10255:10250-10255 --name azure-cosmos-emulator -it mcr.microsoft.com/cosmosdb/linux/azure-cosmos-emulator
```

> 📌 **Note**: Emulator in Docker is still in **preview** and not officially recommended for production or full-feature testing yet.

---

## 🚀 Sample C# Code to Connect (Using SQL API)

Install NuGet package:

```bash
dotnet add package Microsoft.Azure.Cosmos
```

Install `Newtonsoft.Json` :

```bash
dotnet add package Newtonsoft.Json --version 13.0.3
```

Sample code:

```csharp
using Microsoft.Azure.Cosmos;

var connectionString = "AccountEndpoint=https://localhost:8081/;AccountKey=C2y6yDjf5/R+ob0N8A7Cgv30VRDjEWEHg==;";
var client = new CosmosClient(connectionString);

Database database = await client.CreateDatabaseIfNotExistsAsync("MyLocalDB");
Container container = await database.CreateContainerIfNotExistsAsync("MyContainer", "/id");

// Add item
await container.CreateItemAsync(new { id = "1", name = "Test Item" });
```

---

## 📁 Emulator Features

| Feature       | Supported                |
| ------------- | ------------------------ |
| SQL API       | ✅ Yes                    |
| MongoDB API   | ❌ No                     |
| Table API     | ❌ No                     |
| Gremlin API   | ❌ No                     |
| Azure AD Auth | ❌ No (Only emulator key) |

---

## 🧼 How to Reset Emulator Data

To clear all local data, stop the emulator and delete the local data:

```powershell
Stop-Service CosmosDB.Emulator
Remove-Item "C:\Program Files\Azure Cosmos DB Emulator\_data" -Recurse
Start-Service CosmosDB.Emulator
```

---

# Create Example code to connect with local SQLite database into local Cosmos DB Emulator

### ✅ Step 1: Install Required NuGet Packages

In your `.csproj` file or via terminal:

```bash
dotnet add package Microsoft.Data.Sqlite
dotnet add package Microsoft.Azure.Cosmos
```

### ✅ Step 2: Create a new database and container using Helper class below

```csharp
using Microsoft.Azure.Cosmos;

public class CosmosDbHelper
{
    private CosmosClient client;
    private Database database;

    public CosmosDbHelper()
    {
        client = new CosmosClient(
            "https://localhost:8081/",
            "C2y6yDjf5/R+ob0N8A7Cgv30VRDJIWEHLM+4QDU5DE2nQ9nDuVTqobD4b8mGGyPMbIZnqyMsEcaGQy67XIw/Jw=="
        );
    }

    public async Task UploadTableAsync(string tableName, List<Dictionary<string, object>> rows)
    {
        database = await client.CreateDatabaseIfNotExistsAsync("LocalToCosmos");

        Container container = await database.CreateContainerIfNotExistsAsync(
            id: tableName,
            partitionKeyPath: "/id"
        );

        foreach (var row in rows)
        {
            if (!row.ContainsKey("id"))
            {
                row["id"] = Guid.NewGuid().ToString(); // Cosmos needs "id"
            }

            await container.UpsertItemAsync(row, new PartitionKey(row["id"].ToString()));
        }
    }
}

```

#### 🧠 `UpsertItemAsync` behavior:
```csharp
await container.UpsertItemAsync(row, new PartitionKey(row["id"].ToString()));
```

* If an **item with the same `id` and partition key** already exists → **it will be overwritten**.
* If the item **doesn’t exist** → a **new one is created**.


```csharp
public class SqliteReaderHelper
{
    private string dbPath;

    public SqliteReaderHelper(string sqliteDbPath)
    {
        dbPath = sqliteDbPath;
    }

    public List<string> GetAllTableNames()
    {
        var tables = new List<string>();
        using var connection = new SqliteConnection($"Data Source={dbPath}");
        connection.Open();

        var cmd = connection.CreateCommand();
        cmd.CommandText = "SELECT name FROM sqlite_master WHERE type='table' AND name NOT LIKE 'sqlite_%'";
        using var reader = cmd.ExecuteReader();

        while (reader.Read())
        {
            tables.Add(reader.GetString(0));
        }

        return tables;
    }

    public List<Dictionary<string, object>> ReadTable(string tableName)
    {
        var result = new List<Dictionary<string, object>>();
        using var connection = new SqliteConnection($"Data Source={dbPath}");
        connection.Open();

        var cmd = connection.CreateCommand();
        cmd.CommandText = $"SELECT * FROM {tableName}";
        using var reader = cmd.ExecuteReader();

        while (reader.Read())
        {
            var row = new Dictionary<string, object>();
            for (int i = 0; i < reader.FieldCount; i++)
            {
                row[reader.GetName(i)] = reader.GetValue(i);
            }
            result.Add(row);
        }

        return result;
    }
}
```

 ### ✅ Step 3: Create the UI
```xaml
<MenuItem Header="適用" Command="{Binding ApplyCommand}" />
```
#### Set the `ApplyCommand` at ViewModel
```csharp

public ICommand ApplyCommand { get; }

public MainWindowViewModel()
{
    ApplyCommand = new RelayCommand(() => OnApplyAsync().ConfigureAwait(false));
}

private async Task OnApplyAsync()
{
    try
    {
        string sqlitePath = Path.Combine(AppDbConfig.DbDirectory, AppDbConfig.DbName);

        var sqliteReader = new SqliteReaderHelper(sqlitePath);
        var cosmosUploader = new CosmosDbHelper();

        var tables = sqliteReader.GetAllTableNames();

        foreach (var table in tables)
        {
            var rows = sqliteReader.ReadTable(table);
            await cosmosUploader.UploadTableAsync(table, rows);
        }

        MessageBox.Show("Data uploaded to Cosmos DB successfully.");
    }
    catch (Exception ex)
    {
        MessageBox.Show($"Error uploading data: {ex.Message}");
    }
}

``` 

```csharp
public static class AppDbConfig
{
   private static string _dbDirectory;

   public static string DbDirectory
   {
       get
       {
           if (string.IsNullOrEmpty(_dbDirectory))
           {
               _dbDirectory = Path.GetTempPath();
           }
           return _dbDirectory;
       }
   }
   
   public static string DbName { get; set; }
   
   static AppDbConfig()
    {
        if (string.IsNullOrEmpty(_dbDirectory))
        {
            _dbDirectory = Path.GetTempPath();

            Directory.CreateDirectory(_dbDirectory);
        }
        
        DbName = "mydb.db";
        TempDbName = "temp.db";
        
        User = Environment.MachineName;
    }
}
```

