##### menu
| Feature / Design Choice | [Azure Functions Tutorial](#azure-functions-tutorial) | [ASP.NET Core Tutorial](#asp-net-core-tutorial)  |
| ----------------------- | ----------------------------------- | ---------------------------------- |
| **Style**               | Serverless / Event-driven           | Traditional Server-hosted          |
| **Startup Command**     | `func start`                        | `dotnet run`                       |
| **Platform**            | Azure Functions Core Tools          | ASP.NET Core Web                   |
| **PubSub Tech**         | Azure Functions + SignalR binding   | ASP.NET Core SignalR               |
| **WPF Integration**     | HTTP + SignalR                      | SignalR                            |
| **File Storage**        | Manual disk write in Azure Function | Manual disk write in Hub           |
| **Database**            | SQLite via Function                 | SQLite via SignalR Hub             |
| **Cloud Readiness**     | Closer to Azure deployment          | Needs more adaptation for Azure    |
| **Use Case**            | Emulate Azure architecture          | Emulate custom server with SignalR |

# 🍓Tutorial 1: Azure Functions func start

##### azure-functions-tutorial
[menu](#menu) 

## ✅ Overview of Local Architecture Simulation

| Component       | Technology                                          | Local Equivalent               |
| --------------- | --------------------------------------------------- | ------------------------------ |
| Azure Functions | Azure Functions Core Tools                          | Run Azure Functions locally    |
| Web PubSub      | Use Azure Web PubSub (Free Tier) or SignalR locally | SignalR used for local testing |
| SQLite + Blob   | SQLite local + file storage                         | Simulate blob with local files |

---

## 🧰 Step 1: Prerequisites

Ensure you have the following installed:

* [.NET SDK (latest LTS)](https://dotnet.microsoft.com/download)
* [Azure Functions Core Tools v4](https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local#install-the-azure-functions-core-tools)
* [Node.js (required for PubSub local testing or Azure CLI)](https://nodejs.org/)
* [SQLite CLI](https://www.sqlite.org/download.html) or SQLite browser
* Visual Studio with WPF support
* Azure CLI: `az login`

---

## 🏗 Step 2: Create Azure Function Project (Local REST API)

1. **Create folder & init project**

   ```bash
   mkdir MyAzureFunction
   cd MyAzureFunction
   func init --worker-runtime dotnet
   ```

2. **Add an HTTP Trigger function**

   ```bash
   func new --template "HTTP trigger" --name UploadData
   ```

3. **Edit `UploadData.cs`**
   Here’s a simple example that saves received data to a local SQLite DB and stores file content to disk simulating Azure Blob.

   ```csharp
   [FunctionName("UploadData")]
   public static async Task<IActionResult> Run(
       [HttpTrigger(AuthorizationLevel.Anonymous, "post", Route = null)] HttpRequest req,
       ILogger log)
   {
       var form = await req.ReadFormAsync();
       var name = form["name"];
       var file = req.Form.Files["file"];

       var filePath = Path.Combine("blobstorage", file.FileName);
       Directory.CreateDirectory("blobstorage");

       using (var stream = File.Create(filePath))
       {
           await file.CopyToAsync(stream);
       }

       using (var conn = new SQLiteConnection("Data Source=data.db"))
       {
           conn.Open();
           var cmd = conn.CreateCommand();
           cmd.CommandText = "CREATE TABLE IF NOT EXISTS uploads (id INTEGER PRIMARY KEY, name TEXT, filepath TEXT)";
           cmd.ExecuteNonQuery();

           var insertCmd = conn.CreateCommand();
           insertCmd.CommandText = "INSERT INTO uploads (name, filepath) VALUES (@name, @filepath)";
           insertCmd.Parameters.AddWithValue("@name", name);
           insertCmd.Parameters.AddWithValue("@filepath", filePath);
           insertCmd.ExecuteNonQuery();
       }

       return new OkObjectResult("File uploaded successfully.");
   }
   ```

4. **Run locally**

   ```bash
   func start
   ```

   You’ll see an endpoint like `http://localhost:7071/api/UploadData`

---

## 🧪 Step 3: WPF App Calls the REST API

In your WPF project, install `HttpClient` support:

```bash
Install-Package Microsoft.Extensions.Http
```

Then call the function like this:

```csharp
private async Task UploadFileAsync(string filePath, string name)
{
    using var client = new HttpClient();
    using var content = new MultipartFormDataContent();
    content.Add(new StringContent(name), "name");
    content.Add(new StreamContent(File.OpenRead(filePath)), "file", Path.GetFileName(filePath));

    var response = await client.PostAsync("http://localhost:7071/api/UploadData", content);
    var result = await response.Content.ReadAsStringAsync();
    MessageBox.Show(result);
}
```

---

## 🔄 Step 4: Local WebSocket PubSub (Use SignalR for Local Testing)

Azure Web PubSub **does not support full local emulation**. Instead, simulate this with SignalR.

1. **Create another Azure Function: `BroadcastMessage`**

   ```bash
   func new --template "SignalR negotiate" --name Negotiate
   func new --template "SignalR output binding" --name BroadcastMessage
   ```

2. **Add SignalR NuGet and update `local.settings.json`**

   Install package:

   ```bash
   dotnet add package Microsoft.Azure.WebJobs.Extensions.SignalRService
   ```

   `local.settings.json`:

   ```json
   {
     "IsEncrypted": false,
     "Values": {
       "AzureWebJobsStorage": "UseDevelopmentStorage=true",
       "FUNCTIONS_WORKER_RUNTIME": "dotnet",
       "AzureSignalRConnectionString": "<your_signalr_connection_string>"
     }
   }
   ```

3. **Configure SignalR Hub**

   ```csharp
   [FunctionName("Negotiate")]
   public static SignalRConnectionInfo Negotiate(
       [HttpTrigger(AuthorizationLevel.Anonymous)] HttpRequest req,
       [SignalRConnectionInfo(HubName = "chat")] SignalRConnectionInfo connectionInfo)
   {
       return connectionInfo;
   }

   [FunctionName("BroadcastMessage")]
   public static async Task<IActionResult> BroadcastMessage(
       [HttpTrigger(AuthorizationLevel.Anonymous, "post")] HttpRequest req,
       [SignalR(HubName = "chat")] IAsyncCollector<SignalRMessage> signalRMessages)
   {
       string message = await new StreamReader(req.Body).ReadToEndAsync();
       await signalRMessages.AddAsync(new SignalRMessage
       {
           Target = "newMessage",
           Arguments = new[] { message }
       });
       return new OkResult();
   }
   ```

---

## 🧩 Step 5: WPF Connect to WebSocket

1. **Install `Microsoft.AspNet.SignalR.Client` NuGet in WPF**

2. **Client Code Example**

   ```csharp
   var hubConnection = new HubConnection("http://localhost:7071");
   var hubProxy = hubConnection.CreateHubProxy("chat");

   hubProxy.On<string>("newMessage", message =>
   {
       Application.Current.Dispatcher.Invoke(() =>
       {
           MessageBox.Show("Received message: " + message);
       });
   });

   await hubConnection.Start();
   ```

---

## 📁 Step 6: Blob Simulation (Local)

* Create a local folder called `blobstorage` in your function project.
* This mimics uploading files to Azure Blob Storage.
* Later, you’ll replace this with `Azure.Storage.Blobs` SDK to upload to Azure Blob.

---

## ✅ Final Local Structure

```
MyAzureFunction/
│
├── UploadData.cs          // REST API upload
├── BroadcastMessage.cs    // SignalR WebSocket trigger
├── Negotiate.cs           // SignalR negotiate endpoint
├── blobstorage/           // Simulated Blob
└── data.db                // Local SQLite file
```

## 🔜 Next Steps (when moving to cloud)

* Swap local SQLite with **Azure SQL** or **Cosmos DB** if scaling is needed.
* Replace local file storage with **Azure Blob Storage** via SDK.
* Switch SignalR local with **Azure Web PubSub** via connection string.

---

# 🍓Tutorial 2: ASP.NET Core dotnet run

##### asp-net-core-tutorial
[menu](#menu) 

- Detailed step-by-step tutorial that helps you build the following architecture locally, without Azure

### ✅ Architecture Overview

| Component                  | Purpose                             | Local Alternative (Free)      |
| -------------------------- | ----------------------------------- | ----------------------------- |
| Azure Functions            | Backend event processing            | ASP.NET Core Web API          |
| Azure Web PubSub (SignalR) | Real-time communication (WebSocket) | ASP.NET Core SignalR          |
| Azure Blob Storage         | Store files                         | Local disk (simulate Blob)    |
| SQLite                     | Lightweight database                | Local SQLite file (`data.db`) |
| WPF                        | Your frontend app                   | Connects via SignalR          |

---

## 🧱 STEP 1: Create SignalR Server in ASP.NET Core

---

### 🔧 1.1. Create Project

Open **PowerShell or Terminal**:

```bash
dotnet new web -n SignalRServer
cd SignalRServer
```

This creates a minimal web server.

---

### 📦 1.2. Add SignalR NuGet Package

```bash
dotnet add package Microsoft.AspNetCore.SignalR
```

---

### 🧑‍💻 1.3. Replace the `Program.cs` File

Replace **`Program.cs`** with this:

```csharp
using Microsoft.AspNetCore.SignalR;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSignalR();
var app = builder.Build();

app.MapGet("/", () => "SignalR Server Running...");
app.MapHub<MyHub>("/hub");

app.Run();

public class MyHub : Hub
{
    public async Task SendMessage(string user, string message)
    {
        Console.WriteLine($"{user}: {message}");
        await Clients.All.SendAsync("ReceiveMessage", user, message);
    }
}
```

✅ This sets up:

* A SignalR Hub at `/hub`
* An endpoint for sending/receiving messages

---

### ▶️ 1.4. Run It

```bash
dotnet run
```

* It will start a server at `http://localhost:5000`
* Your hub is available at `http://localhost:5000/hub`

---

## 🧱 STEP 2: Create WPF App That Connects via SignalR

---

### 🔧 2.1. Create WPF Project

In **Visual Studio**, create a new project:

* Template: **WPF App (.NET Core / .NET 6 or later)**
* Name: `WpfClientApp`

---

### 📦 2.2. Add NuGet Package

In NuGet Package Manager Console:

```bash
Install-Package Microsoft.AspNetCore.SignalR.Client
```

---

### ✏️ 2.3. Add Connection Logic in `MainWindow.xaml.cs`

Replace `MainWindow.xaml.cs` with:

```csharp
using Microsoft.AspNetCore.SignalR.Client;
using System;
using System.Windows;

namespace WpfClientApp
{
    public partial class MainWindow : Window
    {
        private HubConnection _connection;

        public MainWindow()
        {
            InitializeComponent();
            StartSignalR();
        }

        private async void StartSignalR()
        {
            _connection = new HubConnectionBuilder()
                .WithUrl("http://localhost:5000/hub")
                .WithAutomaticReconnect()
                .Build();

            _connection.On<string, string>("ReceiveMessage", (user, message) =>
            {
                Dispatcher.Invoke(() =>
                {
                    MessageBox.Show($"{user}: {message}", "Message Received");
                });
            });

            try
            {
                await _connection.StartAsync();
                await _connection.InvokeAsync("SendMessage", "WPF_Client", "Hello from WPF!");
            }
            catch (Exception ex)
            {
                MessageBox.Show("SignalR connection failed: " + ex.Message);
            }
        }
    }
}
```

---

## 🧱 STEP 3: Add SQLite Support (Local DB)

---

### 📦 3.1. Install SQLite Package

In SignalRServer:

```bash
dotnet add package Microsoft.Data.Sqlite
```

---

### 🧑‍💻 3.2. Add Simple SQLite Code in `Program.cs`

Add this before `app.Run();` in `Program.cs`:

```csharp
using Microsoft.Data.Sqlite;

// Create SQLite DB and table if not exists
var dbPath = "Data Source=localdata.db";
using var connection = new SqliteConnection(dbPath);
connection.Open();

var tableCmd = connection.CreateCommand();
tableCmd.CommandText = @"
CREATE TABLE IF NOT EXISTS Messages (
    Id INTEGER PRIMARY KEY AUTOINCREMENT,
    User TEXT,
    Content TEXT
)";
tableCmd.ExecuteNonQuery();
```

---

### 🧑‍💻 3.3. Modify `SendMessage()` to Save to SQLite

Update your `SendMessage()` in `MyHub`:

```csharp
public async Task SendMessage(string user, string message)
{
    Console.WriteLine($"{user}: {message}");

    // Save to SQLite
    using var connection = new SqliteConnection("Data Source=localdata.db");
    connection.Open();

    var insert = connection.CreateCommand();
    insert.CommandText = @"INSERT INTO Messages (User, Content) VALUES ($user, $msg)";
    insert.Parameters.AddWithValue("$user", user);
    insert.Parameters.AddWithValue("$msg", message);
    insert.ExecuteNonQuery();

    await Clients.All.SendAsync("ReceiveMessage", user, message);
}
```

---

## 🧱 STEP 4: Simulate Azure Blob with Local File Storage

---

### 🧑‍💻 4.1. Add File Save Logic to Hub

Add to your `MyHub` class:

```csharp
public async Task UploadFile(string fileName, byte[] fileContent)
{
    var folder = Path.Combine(Directory.GetCurrentDirectory(), "LocalBlob");
    Directory.CreateDirectory(folder);
    var path = Path.Combine(folder, fileName);
    await File.WriteAllBytesAsync(path, fileContent);

    Console.WriteLine($"Saved file: {fileName}");
    await Clients.All.SendAsync("ReceiveMessage", "System", $"File saved: {fileName}");
}
```

---

### 👨‍💻 4.2. Call UploadFile from WPF

Add a button to your `MainWindow.xaml`:

```xml
<Button Content="Upload File" Click="UploadFile_Click" Width="100" Height="30"/>
```

Then add this to `MainWindow.xaml.cs`:

```csharp
private async void UploadFile_Click(object sender, RoutedEventArgs e)
{
    string path = @"C:\Path\To\Test.txt"; // change to your file
    if (File.Exists(path))
    {
        var bytes = File.ReadAllBytes(path);
        await _connection.InvokeAsync("UploadFile", Path.GetFileName(path), bytes);
    }
}
```

---

## ✅ Summary

You’ve now built **a complete local simulation** of:

| Azure Service        | Your Local Setup                     |
| -------------------- | ------------------------------------ |
| Azure SignalR        | ASP.NET Core + SignalR Hub           |
| Azure Functions      | ASP.NET Core methods in a Hub        |
| Azure Blob Storage   | Save to `LocalBlob/` folder          |
| Azure SQLite         | Local `localdata.db` with `Messages` |
| WebSocket WPF Client | Connects via SignalR client          |

---

### ✅ Example Usage : 

Make sure this field is declared **inside the `MainWindow` class but outside any methods**, like so:

```csharp
// MainWindow.xaml.cs
using Microsoft.AspNetCore.SignalR.Client;
using System;
using System.IO;
using System.Windows;

namespace WpfClientApp
{
    public partial class MainWindow : Window
    {
        // 👇 This is the field declaration that fixes your issue
        private HubConnection _connection;

        public MainWindow()
        {
            InitializeComponent();
            StartSignalR();
        }

        private async void StartSignalR()
        {
            _connection = new HubConnectionBuilder()
                .WithUrl("http://localhost:5000/hub")
                .WithAutomaticReconnect()
                .Build();

            _connection.On<string, string>("ReceiveMessage", (user, message) =>
            {
                Dispatcher.Invoke(() =>
                {
                    MessageBox.Show($"{user}: {message}", "Message Received");
                });
            });

            try
            {
                await _connection.StartAsync();
                await _connection.InvokeAsync("SendMessage", "WPF_Client", "Hello from WPF!");
            }
            catch (Exception ex)
            {
                MessageBox.Show("SignalR connection failed: " + ex.Message);
            }
        }

        private async void UploadFile_Click(object sender, RoutedEventArgs e)
        {
            string path = @"C:\Path\To\Test.txt"; // Change this path
            if (File.Exists(path))
            {
                var bytes = File.ReadAllBytes(path);
                await _connection.InvokeAsync("UploadFile", Path.GetFileName(path), bytes);
            }
        }
    }
}
```

---

### 🧪 Bonus: XAML for Upload Button

Your `MainWindow.xaml` should include:

```xml
<Window x:Class="WpfClientApp.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="WPF SignalR Client" Height="200" Width="300">
    <Grid>
        <Button Content="Upload File" Click="UploadFile_Click" Width="100" Height="30" HorizontalAlignment="Center" VerticalAlignment="Center"/>
    </Grid>
</Window>
```

---

