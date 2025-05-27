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