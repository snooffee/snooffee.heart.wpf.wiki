## 🔧 Step-by-Step Setup
- 🖥️ WPF apps communicate with a **central server**
- 🌐 The server handles all **SQLite operations**
- 🔒 No SQLite file is shared across machines — only the **server accesses it**

### 🔁 1. **Architecture Overview**

```
+------------------+       HTTP/REST/WebSocket       +------------------------+
|  WPF App (User1) |  <----------------------------> |     ASP.NET Core API    |
|                  |                                 |    with SQLite access   |
+------------------+                                 +------------------------+
                                                          |
                                                          |
                                                     +---------+
                                                     | SQLite  |
                                                     +---------+
```

---

### ⚙️ 2. Create the Central Server with SQLite Access

> We'll use **ASP.NET Core Web API** (you can also add WebSocket if needed)

#### a. Create the API project

```bash
dotnet new webapi -n FwCADServer
cd FwCADServer
```

#### b. Install SQLite + EF Core packages

```bash
dotnet add package Microsoft.EntityFrameworkCore.Sqlite
dotnet add package Microsoft.EntityFrameworkCore.Tools
```

#### c. Create the model + context

**Models/UserData.cs**
```csharp
public class UserData
{
    public int Id { get; set; }
    public string UserName { get; set; }
    public string Message { get; set; }
}
```

**Data/AppDbContext.cs**
```csharp
public class AppDbContext : DbContext
{
    public DbSet<UserData> UserDatas { get; set; }

    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }
}
```

#### d. Register DB in `Program.cs`

```csharp
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlite("Data Source=data.db"));
```

#### e. Create a controller

**Controllers/UserDataController.cs**
```csharp
[ApiController]
[Route("api/[controller]")]
public class UserDataController : ControllerBase
{
    private readonly AppDbContext _context;
    public UserDataController(AppDbContext context) => _context = context;

    [HttpGet]
    public async Task<IEnumerable<UserData>> Get() => await _context.UserDatas.ToListAsync();

    [HttpPost]
    public async Task<IActionResult> Post(UserData data)
    {
        _context.UserDatas.Add(data);
        await _context.SaveChangesAsync();
        return Ok(data);
    }
}
```

#### f. Create & migrate DB

```bash
dotnet ef migrations add Init
dotnet ef database update
dotnet run
```

Now your server is running at `https://localhost:5001/api/UserData`

---

### 🧑‍💻 3. Modify Your WPF App to Call the API

> You can use `HttpClient` to interact with the API.

#### Install Newtonsoft.Json if not already:

```bash
dotnet add package Newtonsoft.Json
```

#### WPF sample method:

```csharp
private async Task SendDataAsync()
{
    var client = new HttpClient();
    var userData = new
    {
        UserName = "Alice",
        Message = "This is a test from WPF"
    };

    var json = JsonConvert.SerializeObject(userData);
    var content = new StringContent(json, Encoding.UTF8, "application/json");

    var response = await client.PostAsync("https://localhost:5001/api/UserData", content);
    if (response.IsSuccessStatusCode)
    {
        Console.WriteLine("✅ Data sent successfully.");
    }
    else
    {
        Console.WriteLine($"❌ Failed: {response.StatusCode}");
    }
}
```

---

## ✅ Benefits

| Feature                   | SQLite Direct | Central API |
|---------------------------|---------------|-------------|
| Multi-user safe           | ❌             | ✅           |
| Easy rollback/validation  | ❌             | ✅           |
| Separation of concerns    | ❌             | ✅           |
| Deployment flexibility    | ❌             | ✅           |

---

## **✅ WebSocket support** to the **ASP.NET Core server** so that all WPF apps get **real-time updates** when **someone writes to the SQLite database**.


We’ll add:

- A **WebSocket endpoint** in the server
- A **WPF client** that connects to it
- Server **broadcasts messages** when new data is added via REST API

---

## 🛠️ 1. Update the ASP.NET Core API Server to Support WebSockets


### a. Modify `Program.cs`

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlite("Data Source=data.db"));

var app = builder.Build();

// Enable WebSockets
var webSocketOptions = new WebSocketOptions
{
    KeepAliveInterval = TimeSpan.FromSeconds(120)
};
app.UseWebSockets(webSocketOptions);

app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();

app.Map("/ws", async context =>
{
    if (context.WebSockets.IsWebSocketRequest)
    {
        var webSocket = await context.WebSockets.AcceptWebSocketAsync();
        WebSocketHandler.AddSocket(webSocket);
        await WebSocketHandler.ReceiveLoop(webSocket);
    }
    else
    {
        context.Response.StatusCode = 400;
    }
});

app.Run();
```

---

### b. Add WebSocketHandler

**WebSocketHandler.cs**
```csharp
public static class WebSocketHandler
{
    private static readonly List<WebSocket> _sockets = new();

    public static void AddSocket(WebSocket socket)
    {
        _sockets.Add(socket);
    }

    public static async Task ReceiveLoop(WebSocket socket)
    {
        var buffer = new byte[1024 * 4];
        while (socket.State == WebSocketState.Open)
        {
            var result = await socket.ReceiveAsync(new ArraySegment<byte>(buffer), CancellationToken.None);

            if (result.MessageType == WebSocketMessageType.Close)
            {
                _sockets.Remove(socket);
                await socket.CloseAsync(WebSocketCloseStatus.NormalClosure, "Closed", CancellationToken.None);
            }
        }
    }

    public static async Task BroadcastAsync(string message)
    {
        var buffer = Encoding.UTF8.GetBytes(message);
        var segment = new ArraySegment<byte>(buffer);

        foreach (var socket in _sockets.Where(s => s.State == WebSocketState.Open).ToList())
        {
            await socket.SendAsync(segment, WebSocketMessageType.Text, true, CancellationToken.None);
        }
    }
}
```

---

### c. Update `UserDataController` to broadcast

```csharp
[HttpPost]
public async Task<IActionResult> Post(UserData data)
{
    _context.UserDatas.Add(data);
    await _context.SaveChangesAsync();

    var msg = $"[NewData] {data.UserName} says: {data.Message}";
    await WebSocketHandler.BroadcastAsync(msg);

    return Ok(data);
}
```

---

## 💻 2. Update WPF App to Connect via WebSocket

---

### a. Add NuGet Package

Install `System.Net.WebSockets.Client`

```bash
dotnet add package System.Net.WebSockets.Client
```

---

### b. Create WebSocket Listener in WPF

```csharp
private ClientWebSocket _webSocket;

private async Task ConnectToWebSocketAsync()
{
    _webSocket = new ClientWebSocket();
    await _webSocket.ConnectAsync(new Uri("wss://localhost:5001/ws"), CancellationToken.None);
    Console.WriteLine("✅ Connected to WebSocket");

    _ = Task.Run(async () =>
    {
        var buffer = new byte[1024 * 4];

        while (_webSocket.State == WebSocketState.Open)
        {
            var result = await _webSocket.ReceiveAsync(new ArraySegment<byte>(buffer), CancellationToken.None);
            var message = Encoding.UTF8.GetString(buffer, 0, result.Count);
            Console.WriteLine($"📢 Server says: {message}");

            // (Optional) Update UI here using Dispatcher.Invoke
        }
    });
}
```

Call `ConnectToWebSocketAsync()` when your app starts (e.g. in `MainWindowViewModel` constructor).

---

## ✅ Final Result

- WPF sends data via REST API → SQLite saved
- API server broadcasts message via WebSocket
- All WPF clients receive real-time update instantly 🎉

---

# Build Full Working .NET 6+ Web API + WebSocket Server:

## ✅ Features We’ll Include

- .NET Web API
- WebSocket endpoint at `/ws`
- SQLite integration (optional — we’ll stub it)
- Ready for **Azure App Service** deployment

---

## 📁 Final Folder Structure

```
CadSetupServer/
├── Controllers/
│   └── HealthController.cs
├── Services/
│   └── WebSocketManager.cs
├── appsettings.json
├── Program.cs
└── CadSetupServer.csproj
```

---

## 🛠️ Step-by-Step: Create the Server

### 1. **Create a New Project**

```bash
dotnet new webapi -n CadSetupServer
cd CadSetupServer
```

---

### 2. **Add WebSocket Support**

#### 📄 `Services/WebSocketManager.cs`

```csharp

using System.Net.WebSockets;
using System.Text;

namespace CadSetupServer.Services;

public class WebSocketManager
{
    private static readonly List<WebSocket> _sockets = new();

    public async Task HandleWebSocket(HttpContext context)
    {
        if (context.WebSockets.IsWebSocketRequest)
        {
            using var socket = await context.WebSockets.AcceptWebSocketAsync();
            _sockets.Add(socket);
            await ReceiveMessages(socket);
        }
        else
        {
            context.Response.StatusCode = 400;
        }
    }

    private async Task ReceiveMessages(WebSocket socket)
    {
        var buffer = new byte[1024 * 4];
        while (socket.State == WebSocketState.Open)
        {
            var result = await socket.ReceiveAsync(new ArraySegment<byte>(buffer), CancellationToken.None);
            if (result.MessageType == WebSocketMessageType.Close)
            {
                _sockets.Remove(socket);
                await socket.CloseAsync(WebSocketCloseStatus.NormalClosure, "Closed", CancellationToken.None);
            }
            else
            {
                var message = Encoding.UTF8.GetString(buffer, 0, result.Count);
                Console.WriteLine($"Received: {message}");
                await BroadcastAsync($"Echo: {message}");
            }
        }
    }

    public async Task BroadcastAsync(string message)
    {
        var bytes = Encoding.UTF8.GetBytes(message);
        foreach (var socket in _sockets.ToList())
        {
            if (socket.State == WebSocketState.Open)
            {
                await socket.SendAsync(
                    new ArraySegment<byte>(bytes),
                    WebSocketMessageType.Text,
                    true,
                    CancellationToken.None);
            }
        }
    }
}

```

---

### 3. **Add Health Check API**

#### 📄 `Controllers/HealthController.cs`

```csharp
using Microsoft.AspNetCore.Mvc;

namespace CadSetupServer.Controllers;

[ApiController]
[Route("api/[controller]")]
public class HealthController : ControllerBase
{
    [HttpGet]
    public IActionResult Get() => Ok("Web API is running");
}
```

---

### 4. **Edit `Program.cs` to Add WebSocket Support**

```csharp
using CadSetupServer.Services;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSingleton<CadSetupServer.Services.WebSocketManager>();
builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

// Enable WebSockets
app.UseWebSockets();

app.MapControllers();

// WebSocket endpoint
app.Map("/ws", async context =>
{
    var wsManager = context.RequestServices.GetRequiredService<CadSetupServer.Services.WebSocketManager>();
    await wsManager.HandleWebSocket(context);
});

app.UseSwagger();
app.UseSwaggerUI();

app.Run();

```

---

### 5. **Optional: SQLite Integration Stub**

You can later add EF Core + SQLite like this:

```bash
dotnet add package Microsoft.EntityFrameworkCore.Sqlite
```

Let me know if you want full DB setup too.

---

## 🚀 Run Locally

```bash
dotnet run
```

- Web API: `http://localhost:5000/api/health`
- WebSocket: `ws://localhost:5000/ws`

You can test WebSocket using browser dev tools or tools like [[WebSocket King](https://websocketking.com/)](https://websocketking.com/).

---

## ☁️ Azure App Service Deployment (Quick Summary)

1. **Create App Service** in Azure Portal:
   - Runtime: .NET 6 or 7
   - Region: Nearby
   - SKU: B1 (Basic) for low cost

2. **Enable WebSockets** in Azure Portal:
   - Go to your App Service → *Configuration* → *General Settings*
   - Set **WebSockets = On**

3. **Publish from Visual Studio**:
   - Right-click project → Publish → Azure → App Service

Or set up **GitHub Actions** for CI/CD.

---

## ✅ Summary

You now have:
- A full working Web API in .NET
- WebSocket support with real-time broadcast
- Azure-ready configuration

---

Great! 🎉 Your Web API + WebSocket server is up and running on:

```
http://localhost:5287
```

Let’s walk through **how to test both the Web API and WebSocket** parts of your server.

---

## ✅ 1. Test the Web API
Since you have Swagger set up (`app.UseSwagger();`), do this:

### 🧪 Open Swagger UI

1. Open your browser.
2. Go to: [http://localhost:5287/swagger](http://localhost:5287/swagger)
3. You’ll see a UI to test your API endpoints. If you’ve defined any controllers, they’ll appear here.

> 📌 If you don’t have any controller yet, create one like this:

```csharp
// Controllers/TestController.cs
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("api/[controller]")]
public class TestController : ControllerBase
{
    [HttpGet("hello")]
    public IActionResult Hello()
    {
        return Ok("Hello from Web API!");
    }
}
```

Then restart and go to:

```
http://localhost:5287/api/test/hello
```

---

## ✅ 2. Test the WebSocket
You exposed WebSocket on `/ws`, so let’s connect to it.

### 🧪 Option A: Test in Browser DevTools

1. Open browser (Chrome is fine)
2. Press `F12` to open DevTools
3. Go to the **Console** tab
4. Paste and run:

```javascript
const socket = new WebSocket("ws://localhost:5287/ws");

socket.onopen = () => {
  console.log("WebSocket connection opened");
  socket.send("Hello WebSocket Server");
};

socket.onmessage = (msg) => {
  console.log("Received:", msg.data);
};

socket.onclose = () => {
  console.log("WebSocket connection closed");
};
```

You should see logs like:

```
WebSocket connection opened
Received: <your echo or message from server>
```

### 🧪 Option B: Use [Postman](https://www.postman.com/) (for WebSocket)

1. Open [Postman](https://www.postman.com/)
2. Click the **"New"** button → WebSocket Request
3. Set URL: `ws://localhost:5287/ws`
4. Click **Connect**
5. Send a message like `"Hello Server"` and check the server's reply

---

## 📦 What's next?
If you haven’t already, your `WebSocketManager` should handle incoming connections. Here's a minimal version:

```csharp
// Services/WebSocketManager.cs
using Microsoft.AspNetCore.Http;
using System.Net.WebSockets;
using System.Text;

namespace EnvSetupServer.Services
{
    public class WebSocketManager
    {
        public async Task HandleWebSocket(HttpContext context)
        {
            if (context.WebSockets.IsWebSocketRequest)
            {
                var webSocket = await context.WebSockets.AcceptWebSocketAsync();
                var buffer = new byte[1024 * 4];

                while (webSocket.State == WebSocketState.Open)
                {
                    var result = await webSocket.ReceiveAsync(new ArraySegment<byte>(buffer), CancellationToken.None);

                    if (result.MessageType == WebSocketMessageType.Text)
                    {
                        var message = Encoding.UTF8.GetString(buffer, 0, result.Count);
                        Console.WriteLine($"Received: {message}");

                        var responseMessage = Encoding.UTF8.GetBytes("Echo: " + message);
                        await webSocket.SendAsync(new ArraySegment<byte>(responseMessage), WebSocketMessageType.Text, true, CancellationToken.None);
                    }
                    else if (result.MessageType == WebSocketMessageType.Close)
                    {
                        await webSocket.CloseAsync(WebSocketCloseStatus.NormalClosure, "Bye", CancellationToken.None);
                    }
                }
            }
            else
            {
                context.Response.StatusCode = 400;
            }
        }
    }
}
```

---

