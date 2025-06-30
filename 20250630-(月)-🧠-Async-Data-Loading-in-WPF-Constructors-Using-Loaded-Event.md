Refactor the constructor to be minimal and call an `async void` `LoadedAsync()` method separately using `Dispatcher`.

#### 🔧 Step-by-Step Refactor

### 1. Update the constructor

```csharp
public EnvPanelView(string title)
{
    InitializeComponent();

    viewModel = new EnvViewModel<EnvPanelModel>(title);
    viewModelBeam = new EnvViewModel<EnvKoukanBeamModel>("KoukanBeam");
    viewModelKihonbuzai = new EnvViewModel<EnvKihonbuzaiModel>((string)Application.Current.Resources["str_kihonbuzai"]);

    DataContext = viewModel;

    Loaded += async (_, __) => await OnLoadedAsync(title);
}
```

### 2. Move logic to `OnLoadedAsync`

```csharp
private async Task OnLoadedAsync(string title)
{
    try
    {
        // Step 1: Load basic dimensions from kihonbuzai
        var kihonData = await viewModelKihonbuzai.LoadDataFromDatabaseToTempDb<EnvKihonbuzaiModel>();
        var firstItem = kihonData.FirstOrDefault();

        if (firstItem != null)
        {
            initWidth = firstItem.SangiTanpen ?? 0;
            initLength = firstItem.SangiChohen ?? 0;
        }

        // Step 2: Initialize rest of the components
        TableControl.InitializeTableControl(title, viewModel);
        SetColumns();
        SubscribeToEvents();
        TableControl.LoadDataToTable();
    }
    catch (Exception ex)
    {
        MessageBox.Show($"An error occurred during initialization: {ex.Message}", "Initialization Error", MessageBoxButton.OK, MessageBoxImage.Error);
    }
}
```

---

### ✅ Benefits of This Approach

| ✅  | Benefit                                                    |
| -- | ---------------------------------------------------------- |
| ✔️ | Avoids `.Result`, which can deadlock on UI thread          |
| ✔️ | Uses proper async/await pattern for I/O                    |
| ✔️ | Keeps constructor lightweight and responsive               |
| ✔️ | Clear separation of concerns between constructor and logic |

---
