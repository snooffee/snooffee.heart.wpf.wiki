## ✅ Final Goal

Send this JSON via WebSocket:

```json
{
  "action": "insert_envsetting",
  "data": {
    "id": 1,
    "name": "Test Setting",
    "value": "Enabled"
  }
}
```

The server will:
- Parse the message
- Detect `"action": "insert_envsetting"`
- Insert into `EnvSettings` SQLite table

---

## ✅ STEP 1: Prepare Your WPF Project

### A. Create a New WPF App (if needed)

In Visual Studio:
- File → New → Project → **WPF App (.NET Core or .NET 6/7/8)** → Name: `WsClientDemo`

---

## ✅ STEP 2: Add WebSocket Client Code

Open your `MainWindow.xaml.cs` and replace it with this:

```csharp
using System;
using System.Net.WebSockets;
using System.Text;
using System.Text.Json;
using System.Threading;
using System.Threading.Tasks;
using System.Windows;

namespace WsClientDemo
{
    public partial class MainWindow : Window
    {
        private ClientWebSocket _socket;

        public MainWindow()
        {
            InitializeComponent();
            ConnectToServer();
        }

        private async void ConnectToServer()
        {
            _socket = new ClientWebSocket();
            try
            {
                await _socket.ConnectAsync(new Uri("ws://localhost:5000/ws"), CancellationToken.None);
                MessageBox.Show("Connected to WebSocket server!");
                await SendInsertMessage();
            }
            catch (Exception ex)
            {
                MessageBox.Show($"WebSocket connection error: {ex.Message}");
            }
        }

        private async Task SendInsertMessage()
        {
            var jsonPayload = new
            {
                action = "insert_envsetting",
                data = new
                {
                    id = 1,
                    name = "Test Setting",
                    value = "Enabled"
                }
            };

            string jsonString = JsonSerializer.Serialize(jsonPayload);
            var bytes = Encoding.UTF8.GetBytes(jsonString);
            var segment = new ArraySegment<byte>(bytes);

            await _socket.SendAsync(segment, WebSocketMessageType.Text, true, CancellationToken.None);
            MessageBox.Show("JSON WebSocket message sent!");
        }
    }
}
```

---

## ✅ STEP 3: Ensure Your WebSocket Server Is Running

The server code you posted (in `WebSocketManager.cs`) should be registered in your ASP.NET Core app like:

```csharp
app.UseWebSockets();
app.Map("/ws", appBuilder =>
{
    appBuilder.Use(async (context, next) =>
    {
        var webSocketManager = context.RequestServices.GetRequiredService<WebSocketManager>();
        await webSocketManager.HandleWebSocket(context);
    });
});
```

⚠️ Make sure this ASP.NET Core app is running locally on `http://localhost:5000`.

---

## ✅ STEP 4: Update Your Server to Handle JSON Insert

In your `WebSocketManager.cs`, update the `ReceiveMessages` method like this:

```csharp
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

            // Try to parse JSON and check for insert_envsetting
            try
            {
                var json = JsonDocument.Parse(message);
                var action = json.RootElement.GetProperty("action").GetString();

                if (action == "insert_envsetting")
                {
                    var data = json.RootElement.GetProperty("data");
                    int id = data.GetProperty("id").GetInt32();
                    string name = data.GetProperty("name").GetString();
                    string value = data.GetProperty("value").GetString();

                    // Call SQLite insert method
                    InsertEnvSetting(id, name, value);

                    await BroadcastAsync($"Inserted setting: {name} = {value}");
                }
            }
            catch (Exception ex)
            {
                Console.WriteLine($"Failed to parse message: {ex.Message}");
            }
        }
    }
}
```

And add this method to handle SQLite:

```csharp
private void InsertEnvSetting(int id, string name, string value)
{
    using var connection = new SQLiteConnection("Data Source=sqlite.db");
    connection.Open();
    var command = connection.CreateCommand();
    command.CommandText = @"
        INSERT INTO EnvSettings (Id, Name, Value)
        VALUES ($id, $name, $value);
    ";
    command.Parameters.AddWithValue("$id", id);
    command.Parameters.AddWithValue("$name", name);
    command.Parameters.AddWithValue("$value", value);
    command.ExecuteNonQuery();
}
```

✅ Don't forget:

```csharp
using System.Data.SQLite;
```

Add NuGet:
```
dotnet add package System.Data.SQLite
dotnet add package Newtonsoft.Json  
```

---

## ✅ STEP 5: Run and Test

1. 🖥️ Run your ASP.NET Core server (`dotnet run` or F5)
2. 🖱️ Run your WPF app
3. ✅ Confirm:
   - WebSocket connection established
   - JSON message sent
   - Server writes to `sqlite.db`
   - Table `EnvSettings` now has your record

You can verify it again using the SQLite CLI:

```sql
SELECT * FROM EnvSettings;
```

---

## ✅ Done!

You now have:
- A real WebSocket connection from WPF
- JSON data sent
- SQLite insert triggered by your WebSocket server

