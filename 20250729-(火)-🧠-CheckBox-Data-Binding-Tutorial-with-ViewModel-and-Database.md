✅ **Goal**: Load `IsChecked` from SQLite and bind it to a CheckBox in XAML — **no direct `IsChecked = true` in code**.

## 🧩 Step 1: Define the Model Class (`EnvObikiModel.cs`)

This model represents your database table and supports change notifications.

```csharp
using System.ComponentModel;

public class EnvObikiModel : INotifyPropertyChanged
{
    private bool _isChecked;

    public int Id { get; set; }

    public bool IsChecked
    {
        get => _isChecked;
        set
        {
            if (_isChecked != value)
            {
                _isChecked = value;
                OnPropertyChanged(nameof(IsChecked));
            }
        }
    }

    public event PropertyChangedEventHandler? PropertyChanged;

    protected void OnPropertyChanged(string name)
    {
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(name));
    }
}
```

---

## 🧩 Step 2: Create ViewModel (`ObikiViewModel.cs`)

This loads the data from a database.

```csharp
using Microsoft.EntityFrameworkCore;
using System;
using System.Collections.Generic;
using System.Linq.Expressions;
using System.Threading.Tasks;

public class ObikiViewModel
{
    public async Task<List<T>> LoadDataFromDatabaseAsync<T>(
        Expression<Func<T, bool>> predicate,
        string title,
        string tableName,
        string dbPath) where T : class
    {
        var options = new DbContextOptionsBuilder<AppDbContext>()
            .UseSqlite($"Data Source={dbPath}")
            .Options;

        using var context = new AppDbContext(options);

        return await context.Set<T>().Where(predicate).ToListAsync();
    }
}
```

### 🧩 Your DbContext (`AppDbContext.cs`)

```csharp
using Microsoft.EntityFrameworkCore;

public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options)
        : base(options) { }

    public DbSet<EnvObikiModel> EnvObiki { get; set; }
}
```

---

## 🧩 Step 3: Design Your XAML View (`MainWindow.xaml`)

```xml
<Window x:Class="YourNamespace.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="CheckBox Binding Sample" Height="200" Width="300">

    <Grid>
        <CheckBox Grid.Row="1"
                  Content="交換の値として使う"
                  FontSize="14"
                  Margin="10,20"
                  VerticalAlignment="Top"
                  HorizontalAlignment="Left"
                  IsChecked="{Binding IsChecked, Mode=TwoWay}"
                  x:Name="UseSteelPipeCheckBox"/>
    </Grid>
</Window>
```

---

## 🧩 Step 4: Code-Behind (`MainWindow.xaml.cs`)

```csharp
using System;
using System.Linq;
using System.Linq.Expressions;
using System.Windows;

namespace YourNamespace
{
    public partial class MainWindow : Window
    {
        private ObikiViewModel viewModel = new ObikiViewModel();

        public MainWindow()
        {
            InitializeComponent();

            Loaded += MainWindow_Loaded;
        }

        private async void MainWindow_Loaded(object sender, RoutedEventArgs e)
        {
            // Load EnvObikiModel from DB where Id == 1
            var data = await viewModel.LoadDataFromDatabaseAsync<EnvObikiModel>(
                (Expression<Func<EnvObikiModel, bool>>)(x => x.Id == 1),
                "title",
                "Spec",
                "temp_cad.db");

            if (data.Any())
            {
                UseSteelPipeCheckBox.DataContext = data.First(); // Bind directly
            }
        }
    }
}
```

---

## ✅ Summary of Key Points

| 🧩 Area       | ✅ Correct Approach                                        |
| ------------- | --------------------------------------------------------- |
| Model         | Implements `INotifyPropertyChanged` for `IsChecked`       |
| ViewModel     | Uses EF Core `DbContext` to load data from SQLite         |
| View (XAML)   | `IsChecked="{Binding IsChecked, Mode=TwoWay}"`            |
| Code-Behind   | Set `UseSteelPipeCheckBox.DataContext = item;`            |
| ❌ Not Allowed | Directly setting `UseSteelPipeCheckBox.IsChecked = true;` |

---

## 🧪 Optional: Mock Data without DB (for testing)

You can replace DB loading with:

```csharp
var item = new EnvObikiModel { Id = 1, IsChecked = true };
UseSteelPipeCheckBox.DataContext = item;
```

This helps you test without needing SQLite right away.

---

