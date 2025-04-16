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

