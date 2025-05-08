### ✅ Step 1: Create the `FwCadServer` Project

Open a terminal or PowerShell:

```bash
dotnet new webapi -n FwCadServer
cd FwCadServer
```

---

### ✅ Step 2: Add Required Packages

```bash
dotnet add package Microsoft.EntityFrameworkCore
dotnet add package Microsoft.EntityFrameworkCore.Sqlite
dotnet add package Microsoft.AspNetCore.SignalR
dotnet add package Microsoft.EntityFrameworkCore.Design
```

---

### ✅ Step 3: Create Folder Structure

```bash
mkdir Hubs Interfaces Models Data
```

---

### ✅ Step 4: Create `IHasId.cs` (for generic operations)

📄 `Interfaces/IHasId.cs`

```csharp
namespace FwCadServer.Interfaces
{
    public interface IHasId
    {
        public int Id { get; set; }
    }
}
```

---

### ✅ Step 5: Create `SampleEntity.cs`

📄 `Models/SampleEntity.cs`

```csharp
using FwCadServer.Interfaces;

namespace FwCadServer.Models
{
    public class SampleEntity : IHasId
    {
        public int Id { get; set; }
        public string Name { get; set; } = string.Empty;
    }
}
```

---

### ✅ Step 6: Create `AppDbContext.cs` in `Data` folder

📄 `Data/AppDbContext.cs`

```csharp
using Microsoft.EntityFrameworkCore;
using FwCadServer.Models;

namespace FwCadServer.Data
{
    public class AppDbContext : DbContext
    {
        public DbSet<SampleEntity> SampleEntities { get; set; }

        public AppDbContext(DbContextOptions<AppDbContext> options) : base(options)
        {
        }

        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            base.OnModelCreating(modelBuilder);
        }
    }
}
```

---

### ✅ Step 7: Create `DataHub.cs` (SignalR Hub)

📄 `Hubs/DataHub.cs`

```csharp
using Microsoft.AspNetCore.SignalR;
using FwCadServer.Models;
using FwCadServer.Data;
using Microsoft.EntityFrameworkCore;

namespace FwCadServer.Hubs
{
    public class DataHub : Hub
    {
        private readonly AppDbContext _context;

        public DataHub(AppDbContext context)
        {
            _context = context;
        }

        public async Task SendSampleEntity(string name)
        {
            var entity = new SampleEntity { Name = name };
            _context.SampleEntities.Add(entity);
            await _context.SaveChangesAsync();

            await Clients.All.SendAsync("ReceiveSampleEntity", entity);
        }

        public async Task DeleteSampleEntity(int id)
        {
            var entity = await _context.SampleEntities.FindAsync(id);
            if (entity != null)
            {
                _context.SampleEntities.Remove(entity);
                await _context.SaveChangesAsync();

                await Clients.All.SendAsync("EntityDeleted", id);
            }
        }
    }
}
```

---

### ✅ Step 8: Configure EF Core and SignalR

📄 `Program.cs`

```csharp
using FwCadServer.Data;
using Microsoft.EntityFrameworkCore;
using FwCadServer.Hubs;

var builder = WebApplication.CreateBuilder(args);

// Add services
builder.Services.AddControllers();
builder.Services.AddSignalR();

// Configure SQLite EF Core
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlite("Data Source=fw_cad.db"));

var app = builder.Build();

// Middleware
app.UseHttpsRedirection();
app.UseAuthorization();

app.MapControllers();
app.MapHub<DataHub>("/dataHub");

app.Run();
```

---

### ✅ Step 9: (Optional) Create a REST API Controller

📄 `Controllers/SampleController.cs`

```csharp
using Microsoft.AspNetCore.Mvc;
using FwCadServer.Data;
using FwCadServer.Models;

namespace FwCadServer.Controllers
{
    [ApiController]
    [Route("api/[controller]")]
    public class SampleController : ControllerBase
    {
        private readonly AppDbContext _context;

        public SampleController(AppDbContext context)
        {
            _context = context;
        }

        [HttpGet]
        public IActionResult GetAll() => Ok(_context.SampleEntities.ToList());

        [HttpPost]
        public IActionResult Create([FromBody] SampleEntity entity)
        {
            _context.SampleEntities.Add(entity);
            _context.SaveChanges();
            return Ok(entity);
        }
    }
}
```

---

### ✅ Step 10: Run EF Core Migration

```bash
dotnet tool install --global dotnet-ef
dotnet ef migrations add InitialCreate
dotnet ef database update
```

---

### ✅ Folder Structure After Setup

```
FwCadServer/
├── Controllers/
│   └── SampleController.cs
├── Data/
│   └── AppDbContext.cs
├── Hubs/
│   └── DataHub.cs
├── Interfaces/
│   └── IHasId.cs
├── Models/
│   └── SampleEntity.cs
├── Program.cs
├── FwCadServer.csproj
```

---

### ✅ Test

1. Run the project:

```bash
dotnet run
```

2. Open browser:

   * SignalR: `ws://localhost:{port}/dataHub`
   * API: `https://localhost:{port}/api/sample`

---
