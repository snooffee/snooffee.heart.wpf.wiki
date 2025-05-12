## 🚦 STEP 1: Setup SignalR Server (Backend)

### 📁 Create a new ASP.NET Core Web App (or use your existing one)

Install SignalR:

```bash
dotnet add package Microsoft.AspNetCore.SignalR
```

### ✏️ Modify `Program.cs` to increase message size

```csharp
builder.Services.AddSignalR(options =>
{
    options.MaximumReceiveMessageSize = 1024 * 1024 * 10; // 🧠 10 MB (default is 32KB)
});

builder.WebHost.ConfigureKestrel(serverOptions =>
{
    serverOptions.Limits.MaxRequestBodySize = 104857600; // 💡 100 MB max request size
});
```

📝 This is very important. Without this, any file (like image bytes) larger than **32KB** will silently **fail**.

---

## 🧱 STEP 2: Create Your Model with a BLOB Field

```csharp
public class EnvKoukanSingle
{
    public int Id { get; set; }
    public string? Label { get; set; }

    public byte[]? ImageData { get; set; } // 🖼️ Byte array for image
}
```

### 🧱 Create Your DbContext:

```csharp
public class AppDbContext : DbContext
{
    public DbSet<EnvKoukanSingle> EnvKoukanSingles { get; set; }

    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<EnvKoukanSingle>()
            .Property(p => p.ImageData)
            .HasColumnType("BLOB"); // 🗂️ SQLite BLOB type
    }
}
```

---

## 🧪 STEP 3: Build the SignalR Hub

```csharp
public class DataHub : Hub
{
    private readonly AppDbContext _dbContext;

    public DataHub(AppDbContext dbContext)
    {
        _dbContext = dbContext;
    }

    public async Task SaveEnvKoukanData(string modelTypeName, JsonElement envListRaw)
    {
        var envList = JsonSerializer.Deserialize<List<EnvKoukanSingle>>(envListRaw.ToString()!)!;
        _dbContext.EnvKoukanSingles.AddRange(envList);
        await _dbContext.SaveChangesAsync();
        await Clients.All.SendAsync("DataSaved", "Image data saved successfully!");
    }
}
```

---

## 🌐 STEP 4: Setup the Client (SignalRClient.cs)

Install the client SignalR package:

```bash
dotnet add package Microsoft.AspNetCore.SignalR.Client
```

### 💻 Modify `SignalRClient.cs`

```csharp
_connection = new HubConnectionBuilder()
    .WithUrl("http://localhost:5105/dataHub") // 🔗 Your hub URL
    .WithAutomaticReconnect()
    .Build();
```

### 📤 Send the data:

```csharp
public async Task SendImageDataToServer(List<EnvKoukanSingle> data)
{
    string modelTypeName = nameof(EnvKoukanSingle);
    var json = JsonSerializer.Serialize(data);
    var element = JsonSerializer.Deserialize<JsonElement>(json);
    await _connection.SendAsync("SaveEnvKoukanData", modelTypeName, element);
}
```

---

## 🖼️ STEP 5: Convert an Image to Byte Array

You can read an image file and convert it like this:

```csharp
byte[] imageBytes = File.ReadAllBytes("C:\\Images\\example.jpg");

var koukan = new EnvKoukanSingle
{
    Label = "Test",
    ImageData = imageBytes
};
```

Then send it to server:

```csharp
var list = new List<EnvKoukanSingle> { koukan };
await client.SendImageDataToServer(list);
```

---

## 🔍 STEP 6: Query and Show Image from SQLite

To read back the image:

```csharp
var record = _dbContext.EnvKoukanSingles.First();
File.WriteAllBytes("output.jpg", record.ImageData); // 🖨️ Save to file
```

---

## 🚫 Common Problems and Fixes

| Problem               | Fix                                                         |
| --------------------- | ----------------------------------------------------------- |
| Message not printing  | Ensure SignalR limit is increased on **both sides**         |
| Only small files work | You hit the **default 32KB limit** — increase it            |
| Serialization error   | Check that `ImageData` is properly Base64 encoded if needed |
| Empty envList         | Confirm that `JsonElement` contains valid JSON              |

---

## ✅ Summary

🎉 You now know how to:

* Convert images to bytes
* Send those via SignalR
* Store in SQLite BLOB using EF Core
* Handle large message sizes safely

---

## 📎 Bonus Tip

Use `Console.WriteLine(data.Count)` **before sending** and **after deserializing** to confirm nothing is silently failing.

---

# ✅ Best Practice: Use `byte[]` in your C# model

Even though your **database column is `BLOB`**, your **C# property must be `byte[]`**, **not** a custom `Blob` class.

### ✔ Why?

EF Core maps database `BLOB` types to `byte[]`, not to a `Blob` class. The `Blob` name is confusing — it's a **SQL type**, not a .NET type.

---

### ✅ Fix: Change your model

```csharp
// ❌ WRONG
// public Blob KoukanSingle { get; set; }

// ✅ CORRECT
public byte[] KoukanSingle { get; set; }
```

---

## ✅ Bonus: Deserialize from JSON (if needed)

If you're receiving base64 in JSON (which is default for `byte[]`), you're good to go.

```json
{
  "KoukanSingle": "AAECAwQFBgcICQoLDA=="
}
```

In SignalR or API, .NET will deserialize/serialize it automatically.

---

## ✅ EF Core Mapping (No extra config needed)

EF Core will automatically map `byte[]` to `BLOB`:

```csharp
modelBuilder.Entity<EnvKoukannokumiawaseModel>()
    .Property(e => e.KoukanSingle)
    .HasColumnType("BLOB");
```

If you want to be explicit.

---

## 🔁 What if you really want to keep using `Blob` class?

Then you must write:

* A **custom `ValueConverter`** for EF Core, and
* A **custom `JsonConverter`** for serialization

Let me know if you want that route, but the best practice is:

> 🔥 Use `byte[]` for all BLOB columns in your C# model. It’s the officially supported type.

---

