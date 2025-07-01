## ✅ Use `Loaded += async (_, __)` in constructor

Here is the **clean and improved version** of your constructor using `async` logic properly:

```csharp
private readonly EnvViewModel<EnvKutaiModel> viewModel;
private UserSettingViewModel settingViewModel;
private readonly string textboxcolorjson = AppDbConfig.TextBoxColorJsonPathFile;
private readonly string title;

/// <summary>
/// constructor
/// </summary>
/// <param name="title">Title to use for initializing</param>
public EnvKutaiView(string title)
{
    InitializeComponent();
    this.title = title;

    Loaded += async (_, __) =>
    {
        try
        {
            #region 1. Initialize ViewModel and Set DataContext
            viewModel = new EnvViewModel<EnvKutaiModel>(title);
            DataContext = viewModel;
            SetGridRowsBasedOnTitle();
            #endregion

            #region 2. Initialize TableControl
            TableControl.InitializeTableControl(title, null); // viewModel is null due to two grids
            #endregion

            #region 3. Set the columns for the DataGrid
            SetColumns();
            #endregion

            #region 4. Subscribe to events
            SubscribeToEvents();
            #endregion

            #region 5. Load special data to the table asynchronously
            await LoadDataToTableAsync();
            #endregion
        }
        catch (Exception ex)
        {
            MessageBox.Show($"初期化中にエラーが発生しました: {ex.Message}", "エラー", MessageBoxButton.OK, MessageBoxImage.Error);
        }
    };
}
```

---

### 🧠 Why this is necessary

* You cannot `await` inside a constructor.
* `Loaded` is the correct place to defer UI-bound async logic (e.g., loading data into a DataGrid).
* This ensures the UI is ready (`InitializeComponent()` has completed), and avoids issues like accessing controls too early.

---
