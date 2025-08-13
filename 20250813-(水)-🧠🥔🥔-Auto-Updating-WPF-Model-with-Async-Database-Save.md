# 📌 Tutorial: Auto-Updating WPF Model with Async Database Save

**Goal:**
Make a WPF model automatically update the database whenever a property changes **after initialization**, without freezing the UI.

---

## **Step 1: Create the Model Class**

### 🔹 File: `EnvEnvSonohokaModel.cs`

```csharp
using Fw.Helpers;
using Fw.Models;
using Fw.StaticMenu.DynamicMenuItem.ViewModels;
using System;
using System.ComponentModel;
using System.ComponentModel.DataAnnotations;
using System.Threading.Tasks;

namespace Fw.StaticMenu.DynamicMenuItem.Models
{
    /// <summary>
    /// Model that represents the "Sonohoka" entity.
    /// Automatically updates the DB after initialization.
    /// </summary>
    public class EnvEnvSonohokaModel : BaseViewModel, IHasId
    {
        #region Private Fields
        private long _id;
        private string _title;
        private string _spec;
        private double _zumennoyomikomi, _tate, _yoko, _shosuketa;
        private string _kakozutonosaizu, _surabuzutonosaizu;
        private double _kakozutonoshukushaku1, _kakozutonoshukushaku2;
        private double _sepazutonoshukushaku1, _sepazutonoshukushaku2;
        private bool _nemakizai;
        private bool _menkyushu1;
        private bool _menkyushu2;
        private bool _menkyushu3;
        private bool _menkyushu4;
        private bool _menkyushu5;
        private string _marumekata, _marumerukurai;

        // 🔹 Flag to skip DB updates during initialization
        private bool _isInitializing = true;
        #endregion

        #region Constructor
        public EnvEnvSonohokaModel()
        {
            // 🔹 Subscribe to property changed events
            PropertyChanged += EnvEnvSonohokaModel_PropertyChanged;
        }
        #endregion

        #region PropertyChanged Handler
        private async void EnvEnvSonohokaModel_PropertyChanged(object sender, PropertyChangedEventArgs e)
        {
            // 🔹 Skip updates during initialization
            if (_isInitializing)
                return;

            // 🔹 Skip system properties if necessary
            if (e.PropertyName == nameof(IsEdited) ||
                e.PropertyName == nameof(LastModified) ||
                e.PropertyName == nameof(Deleteable))
                return;

            try
            {
                var propertyInfo = GetType().GetProperty(e.PropertyName);
                if (propertyInfo != null)
                {
                    var value = propertyInfo.GetValue(this);

                    // 🔹 Call async DB update safely
                    await SetValue<EnvEnvSonohokaModel>(e.PropertyName, value);
                }
            }
            catch (Exception ex)
            {
                // 🔹 Handle any DB errors
                Console.WriteLine($"DB update failed for {e.PropertyName}: {ex.Message}");
            }
        }
        #endregion

        #region Initialization Control
        /// <summary>
        /// Call this after loading all properties to enable DB updates.
        /// </summary>
        public void EndInit()
        {
            _isInitializing = false;
        }
        #endregion

        #region Properties
        [Key]
        public long Id { get => _id; set => SetProperty(ref _id, value); }
        public string Title { get => _title; set => SetProperty(ref _title, value); }
        [Required]
        public string Spec { get => _spec; set => SetProperty(ref _spec, value); }

        public int Deleteable { get; set; }
        public int IsEdited { get; set; }
        public DateTime LastModified { get; set; } = DateTime.Now.AddYears(-1);

        public double Zumennoyomikomi { get => _zumennoyomikomi; set => SetProperty(ref _zumennoyomikomi, value); }
        public bool Nemakizai { get => _nemakizai; set => SetProperty(ref _nemakizai, value); }
        public bool Menkyushu1 { get => _menkyushu1; set => SetProperty(ref _menkyushu1, value); }
        public bool Menkyushu2 { get => _menkyushu2; set => SetProperty(ref _menkyushu2, value); }
        public bool Menkyushu3 { get => _menkyushu3; set => SetProperty(ref _menkyushu3, value); }
        public bool Menkyushu4 { get => _menkyushu4; set => SetProperty(ref _menkyushu4, value); }
        public bool Menkyushu5 { get => _menkyushu5; set => SetProperty(ref _menkyushu5, value); }
        public double Tate { get => _tate; set => SetProperty(ref _tate, value); }
        public double Yoko { get => _yoko; set => SetProperty(ref _yoko, value); }
        public string Kakozutonosaizu { get => _kakozutonosaizu; set => SetProperty(ref _kakozutonosaizu, value); }
        public double Kakozutonoshukushaku1 { get => _kakozutonoshukushaku1; set => SetProperty(ref _kakozutonoshukushaku1, value); }
        public double Kakozutonoshukushaku2 { get => _kakozutonoshukushaku2; set => SetProperty(ref _kakozutonoshukushaku2, value); }
        public string Surabuzutonosaizu { get => _surabuzutonosaizu; set => SetProperty(ref _surabuzutonosaizu, value); }
        public double Sepazutonoshukushaku1 { get => _sepazutonoshukushaku1; set => SetProperty(ref _sepazutonoshukushaku1, value); }
        public double Sepazutonoshukushaku2 { get => _sepazutonoshukushaku2; set => SetProperty(ref _sepazutonoshukushaku2, value); }
        public double Shosuketa { get => _shosuketa; set => SetProperty(ref _shosuketa, value); }
        public string Marumekata { get => _marumekata; set => SetProperty(ref _marumekata, value); }
        public string Marumerukurai { get => _marumerukurai; set => SetProperty(ref _marumerukurai, value); }
        #endregion

        #region DB Update Method
        /// <summary>
        /// Updates a specific property value in the database asynchronously.
        /// </summary>
        public async Task SetValue<potato>(string field, object value) where potato : class
        {
            var updateFields = new Dictionary<string, object>
            {
                { "IsEdited", 1 },
                { "LastModified", DateTime.Now },
                { field, value }
            };

            await DbHelper.UpdateDatabaseWhereAsync<potato>(
                updateFields,
                new Dictionary<string, object> { ["Id"] = Id } // Use current instance Id
            );
        }
        #endregion
    }
}
```

---

## **Step 2: Load Data and Initialize the Model**

```csharp
public EnvEnvSonohokaView(string title)
{
    InitializeComponent();

    Loaded += async (_, __) =>
    {
        TitleLabel.Content = title;

        var viewModel = new EnvViewModel<EnvEnvSonohokaModel>(title);

        // 🔹 Load data from DB
        var data = await viewModel.LoadDataFromDatabaseAsync<EnvEnvSonohokaModel>(
            x => x.Id == 1,
            title,
            "Spec",
            "temp_cad.db");

        if (data.Any())
        {
            var model = data.First();

            // 🔹 End initialization to enable auto DB updates
            model.EndInit();

            DataContext = model;
        }

        SubscribeToEvents();
    };
}
```

---

## **Step 3: How It Works**

| Step | Icon | Description                                                                                                                                       |
| ---- | ---- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | 🏗   | **Model created** – Properties are initially set while `_isInitializing = true`.                                                                  |
| 2    | ⏳    | **Load data from DB** – Properties set from database. No DB updates are triggered yet.                                                            |
| 3    | ✅    | **Call `EndInit()`** – `_isInitializing = false`, now property changes trigger DB updates.                                                        |
| 4    | ✏️   | **User edits a property via UI** – Property setter fires `SetProperty`, `PropertyChanged` is triggered, and `SetValue` asynchronously updates DB. |
| 5    | 💾   | **Database updated safely** – Exceptions are caught, and UI remains responsive.                                                                   |

---

## **Step 4: Benefits**

* UI is **fast and responsive** during app load.
* All subsequent changes **auto-update the DB** without explicit calls.
* No async calls in setters → prevents race conditions or freeze.
* Centralized DB update logic → maintainable and clean.

---

## ✅ **Next Improvements (Optional)**

* Batch updates to DB if multiple properties change at once.
* Add logging for DB updates.
* Make `EndInit()` optional via a constructor parameter for simple models.

---

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/be230b71-392c-409f-af89-cc61db06214f" />
