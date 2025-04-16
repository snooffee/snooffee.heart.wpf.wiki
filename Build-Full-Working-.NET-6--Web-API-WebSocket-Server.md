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

