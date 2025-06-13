# ⭐ Topic: **Create a WPF Application with a Helper Class to Perform Background and Manual Sync with Database**

## **Background**

### ✅ **Adding a "Sync Now" Button** is *definitely* a better approach, but here’s a breakdown of options:

---

## 🏆 **Recommended Approach: "Sync on Demand + Smart Auto-Sync"**

### 1️⃣ **Sync Button (Manual Sync)**

* **UI**: Add a **“Sync Now”** button.
* **Behavior**: User explicitly triggers syncing when needed.
* **Good for**: Giving the user control, reducing server load, preventing unnecessary syncing.

---

### 2️⃣ **Optional: Auto-Sync Only When Data Changes**

**Best combination** is **“Sync Button + Change Tracking”**.

* Locally **track changes** made by the user (dirty flag or list of changed records).
* **On app close**, **prompt**:

  > “You have unsynced changes. Sync now?”
* **If no changes → skip sync.**
* **If changes → offer sync now or later.**

---

### 3️⃣ **Background Sync (Optional, Advanced)**

* Use a **BackgroundWorker** or **async Task** to sync *periodically* (e.g., every 5 minutes **if changes** exist).
* Show small status somewhere: 🟢 Synced / 🟠 Syncing / 🔴 Unsynced.

---

### ⚙ **Basic Example Idea (Pseudocode for Manual Sync Button):**

```csharp
private bool _hasUnsyncedChanges = false;

private async void SyncButton_Click(object sender, RoutedEventArgs e)
{
    if (!_hasUnsyncedChanges)
    {
        MessageBox.Show("No changes to sync.");
        return;
    }

    try
    {
        await SyncChangesWithDatabaseAsync();
        _hasUnsyncedChanges = false;
        MessageBox.Show("Sync completed successfully.");
    }
    catch (Exception ex)
    {
        MessageBox.Show($"Sync failed: {ex.Message}");
    }
}

private async Task SyncChangesWithDatabaseAsync()
{
    // Example: Upload local changes to PostgreSQL
}
```

---

## 📌 **Summary Recommendation**

| Option                  | Memory Usage | Network Usage | UX              | Complexity |
| ----------------------- | ------------ | ------------- | --------------- | ---------- |
| ❌ Sync on start/close   | High         | High          | Annoying        | Easy       |
| ✅ Manual Sync Button    | Low          | Low           | User control    | Easy       |
| ✅ Manual + Change-Track | Low          | Minimal       | Best Experience | Medium     |
| ✅ + Background Sync     | Low          | Minimal       | Seamless        | Advanced   |

For most WPF apps — **Manual Sync with Change Tracking** is usually the **best** solution unless real-time sync is required.





---

## 🎯 **Goal**

We want to:

✅ **Create a helper class** to handle syncing tasks with a database
✅ **Call it** from **MainWindow\.xaml.cs**
✅ Show **sync progress** in the Menu (with emoji ⚡✅❌🔄)
✅ Have a **timer** that syncs automatically every 5 minutes 🕔
✅ Write **very clean, professional code** 🧼
✅ Make it so **easy** that even primary school students can follow it 👧🧒

---

## 📦 **1️⃣ Step 1: Create a New WPF Project**

1️⃣ Open **Visual Studio** 🖥️
2️⃣ Select **Create a new project** ➕
3️⃣ Choose **WPF App (.NET Core)** OR **WPF App (.NET Framework)**
4️⃣ Click **Next** → Give your project a name (example: `SyncApp`) → Click **Create**

---

## 📂 **2️⃣ Step 2: Project Folder Structure**

```
SyncApp/                 ✅ Project root
├── Helpers/             📂 New folder → contains SyncHelper.cs
├── MainWindow.xaml      🏠 Your main window UI
├── MainWindow.xaml.cs   💻 Code behind
├── App.xaml             ⚙️ Application start-up
```

Create a new folder:

👉 **Right-click your project → Add → New Folder → Name it `Helpers`**

---

## 📌 **3️⃣ Step 3: Add the XAML (User Interface)**

Open **MainWindow\.xaml** and paste this:

```xml
<MenuItem x:Name="AzureSyncMenuItem"
  Header="Azure 同期"
  Margin="2"
  Click="SyncNowButton_Click"
  Style="{StaticResource PotatoMenuItemStyle}">
    <MenuItem.Icon>
        <TextBlock x:Name="AzureSyncMenuIcon"
       Text="⚡"
       FontSize="13"
       VerticalAlignment="Center" />
    </MenuItem.Icon>
</MenuItem>
```

**🖥️ What this shows:**

* A **Menu** 🏷️ with an **emoji icon ⚡**
* Below it, a **Sync Status** text 📄 that will show syncing results

---

## 🛠️ **4️⃣ Step 4: Create the Helper Class**

👉 Right-click the **Helpers** folder → **Add** → **Class…** → Call it:
✅ `SyncHelper.cs`

Paste this code:

```csharp
using System.Windows.Controls;
using System.Windows.Threading;

namespace Fw.Data.Helpers
{
    public class SyncHelper
    {
        private readonly DispatcherTimer _backgroundSyncTimer = new();
        private readonly Action<string> _updateSyncStatus;
        private readonly Func<Task> _syncChangesFunc;
        private readonly Func<bool> _hasUnsyncedChangesFunc;
        private readonly TextBlock _menuIcon;

        public SyncHelper(Action<string> updateSyncStatus, Func<Task> syncChangesFunc, Func<bool> hasUnsyncedChangesFunc, TextBlock menuIcon)
        {
            _updateSyncStatus = updateSyncStatus;
            _syncChangesFunc = syncChangesFunc;
            _hasUnsyncedChangesFunc = hasUnsyncedChangesFunc;
            _menuIcon = menuIcon;
        }

        public void StartBackgroundSync()
        {
            _backgroundSyncTimer.Interval = TimeSpan.FromMinutes(5);
            _backgroundSyncTimer.Tick += async (s, e) => await BackgroundSyncAsync();
            _backgroundSyncTimer.Start();
        }

        private async Task BackgroundSyncAsync()
        {
            if (!_hasUnsyncedChangesFunc())
            {
                _updateSyncStatus($"Idle - No changes to sync ({DateTime.Now:T})");
                return;
            }

            _updateSyncStatus($"Background Syncing... ({DateTime.Now:T})");

            try
            {
                await _syncChangesFunc();
                _updateSyncStatus($"Last sync successful at {DateTime.Now:T}");
            }
            catch (Exception ex)
            {
                _updateSyncStatus($"Background sync failed: {ex.Message}");
            }
        }

        public async Task ManualSyncAsync(MenuItem menuItem)
        {
            string defaultHeader = "Azure 同期";
            string emoji;
            System.Windows.Media.Brush defaultBackground = System.Windows.Media.Brushes.LightGreen; // Default Menu background

            if (!_hasUnsyncedChangesFunc())
            {
                emoji = "✅";
                _menuIcon.Text = emoji;
                menuItem.Background = System.Windows.Media.Brushes.Gray;
                menuItem.Header = $"同期不要";
                _updateSyncStatus("Idle - No changes to sync");
                await Task.Delay(1500);
                ResetMenuItem(menuItem, defaultHeader, "⚡", defaultBackground);
                return;
            }

            emoji = "🔄";
            _menuIcon.Text = emoji;
            menuItem.Background = System.Windows.Media.Brushes.Gold;
            menuItem.Header = $"同期中...";
            _updateSyncStatus("Manual sync started...");

            try
            {
                await _syncChangesFunc();

                _updateSyncStatus($"Manual sync successful at {DateTime.Now:T}");
                emoji = "✅";
                _menuIcon.Text = emoji;
                menuItem.Background = System.Windows.Media.Brushes.LightBlue;
                menuItem.Header = $"同期成功";
                await Task.Delay(1500);

                ResetMenuItem(menuItem, defaultHeader, "⚡", defaultBackground);
            }
            catch (Exception ex)
            {
                _updateSyncStatus($"Manual sync failed: {ex.Message}");
                emoji = "❌";
                _menuIcon.Text = emoji;
                menuItem.Background = System.Windows.Media.Brushes.Red;
                menuItem.Header = $"同期エラー";
                await Task.Delay(2500);
                ResetMenuItem(menuItem, defaultHeader, "⚡", defaultBackground);
            }
        }

        private void ResetMenuItem(MenuItem menuItem, string defaultHeader, string emoji, System.Windows.Media.Brush background)
        {
            _menuIcon.Text = emoji;                        // Reset emoji ⚡
            menuItem.Header = $"{defaultHeader}";          // Reset header ⚡ Azure 同期
            menuItem.Background = background;                      // Reset background to default
        }
    }
}

```

✅ `ButtonStyles.xaml`
```xml
<ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">

    <Style x:Key="PotatoMenuItemStyle" TargetType="MenuItem">
        <Setter Property="FontFamily" Value="Segoe UI Semibold"/>
        <Setter Property="FontSize" Value="13"/>
        <Setter Property="Foreground" Value="DeepPink"/>
        <Setter Property="FontWeight" Value="SemiBold"/>
        <Setter Property="Padding" Value="5,3"/>
        <Setter Property="MinWidth" Value="110"/>
        <Setter Property="Cursor" Value="Hand"/>
        <Setter Property="Template">
            <Setter.Value>
                <ControlTemplate TargetType="MenuItem">
                    <Border x:Name="Border"
                        Background="{TemplateBinding Background}"
                        BorderBrush="{TemplateBinding BorderBrush}"
                        BorderThickness="0"
                        CornerRadius="6"
                        Padding="{TemplateBinding Padding}"
                        RenderTransformOrigin="0.5,0.5">
                        <Border.RenderTransform>
                            <ScaleTransform ScaleX="1" ScaleY="1" />
                        </Border.RenderTransform>

                        <Grid>
                            <Grid.ColumnDefinitions>
                                <ColumnDefinition Width="Auto"/>
                                <ColumnDefinition Width="*" />
                            </Grid.ColumnDefinitions>

                            <!-- 👈 Emoji/Icon -->
                            <ContentPresenter Grid.Column="0"
                                          Content="{TemplateBinding Icon}"
                                          VerticalAlignment="Center"
                                          Margin="0,0,5,0"/>

                            <!-- 👉 Text -->
                            <ContentPresenter Grid.Column="1"
                                          ContentSource="Header"
                                          VerticalAlignment="Center"
                                          HorizontalAlignment="Left"
                                          RecognizesAccessKey="True"/>
                        </Grid>
                    </Border>

                    <!-- Animations -->
                    <ControlTemplate.Triggers>
                        <Trigger Property="IsMouseOver" Value="True">
                            <Trigger.EnterActions>
                                <BeginStoryboard>
                                    <Storyboard>
                                        <DoubleAnimation Storyboard.TargetName="Border"
                                                     Storyboard.TargetProperty="(RenderTransform).(ScaleTransform.ScaleX)"
                                                     To="1.05" Duration="0:0:0.15" />
                                        <DoubleAnimation Storyboard.TargetName="Border"
                                                     Storyboard.TargetProperty="(RenderTransform).(ScaleTransform.ScaleY)"
                                                     To="1.05" Duration="0:0:0.15" />
                                    </Storyboard>
                                </BeginStoryboard>
                            </Trigger.EnterActions>
                            <Trigger.ExitActions>
                                <BeginStoryboard>
                                    <Storyboard>
                                        <DoubleAnimation Storyboard.TargetName="Border"
                                                     Storyboard.TargetProperty="(RenderTransform).(ScaleTransform.ScaleX)"
                                                     To="1" Duration="0:0:0.15" />
                                        <DoubleAnimation Storyboard.TargetName="Border"
                                                     Storyboard.TargetProperty="(RenderTransform).(ScaleTransform.ScaleY)"
                                                     To="1" Duration="0:0:0.15" />
                                    </Storyboard>
                                </BeginStoryboard>
                            </Trigger.ExitActions>
                        </Trigger>

                        <!-- Disabled -->
                        <Trigger Property="IsEnabled" Value="False">
                            <Setter Property="Opacity" Value="0.5"/>
                        </Trigger>
                    </ControlTemplate.Triggers>
                </ControlTemplate>
            </Setter.Value>
        </Setter>

        <!-- Default Flat Background Gradient -->
        <Setter Property="Background">
            <Setter.Value>
                <LinearGradientBrush StartPoint="0,0" EndPoint="0,1">
                    <GradientStop Color="#4ADE80" Offset="0.0"/>
                    <!-- green-400 -->
                    <GradientStop Color="#22C55E" Offset="1.0"/>
                    <!-- green-500 -->
                </LinearGradientBrush>
            </Setter.Value>
        </Setter>
    </Style>

</ResourceDictionary>
```

---

## 👨‍💻 **5️⃣ Step 5: Write Code in MainWindow\.xaml.cs**

Open **MainWindow\.xaml.cs** → Paste this code:

```csharp
using Fw.Data;
using Fw.Data.Helpers;
using Fw.StaticMenu;
using System.ComponentModel;
using System.Runtime.CompilerServices;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Threading;
using MessageBox = System.Windows.Forms.MessageBox;

namespace Fw
{
    /// <summary>
    /// Interaction logic for MainWindow.xaml
    /// </summary>
    public partial class MainWindow : Window, INotifyPropertyChanged
    {
        private bool _hasUnsyncedChanges;
        public bool HasUnsyncedChanges
        {
            get => _hasUnsyncedChanges;
            set
            {
                if (_hasUnsyncedChanges != value)
                {
                    _hasUnsyncedChanges = value;
                    OnPropertyChanged();
                }
            }
        }

        private string _syncStatus;
        public string SyncStatus
        {
            get => _syncStatus;
            set
            {
                if (_syncStatus != value)
                {
                    _syncStatus = value;
                    OnPropertyChanged();
                }
            }
        }
        private SyncHelper _syncHelper;
        public static bool _isClosing = false;

        public MainWindow()
        {
            InitializeComponent();

            var viewModel = (MainWindowViewModel)DataContext;


            staticMenuItemView.DataContext = new StaticMenuItemViewModel(viewModel.data);

            viewModel.DockingManager = _dockingManager;
            ObjectsHelper.RegisterByteToImage();

            //this.Closing += MainWindow_Closing;

            _syncHelper = new SyncHelper(
                updateSyncStatus: status => SyncStatus = status,
                syncChangesFunc: SyncChangesWithDatabaseAsync,
                hasUnsyncedChangesFunc: () => HasUnsyncedChanges,
                menuIcon: AzureSyncMenuIcon
            );

            _syncHelper.StartBackgroundSync();

        }

        public void MarkAsUnsynced()
        {
            HasUnsyncedChanges = true;
            SyncStatus = $"未同期の変更あり ({DateTime.Now:T})";
        }
        private async Task SyncChangesWithDatabaseAsync()
        {
            await PotatoHelper.DbAsync();
            HasUnsyncedChanges = false;
        }

        private async void SyncNowButton_Click(object sender, RoutedEventArgs e)
        {
            if (sender is MenuItem menuItem)
                await _syncHelper.ManualSyncAsync(menuItem);
        }

        public event PropertyChangedEventHandler PropertyChanged;
        private void OnPropertyChanged([System.Runtime.CompilerServices.CallerMemberName] string propertyName = null)
            => PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));

        private async void MainWindow_Closing(object sender, CancelEventArgs e)
        {
            if (_isClosing)
                return;

            e.Cancel = true;   // Cancel current close

            _isClosing = true;

            try
            {
                await PotatoHelper.DbAsync();
            }
            catch (Exception ex)
            {
                Console.WriteLine(ex);
            }

            // Now safely close the window AFTER the async work is done
            // Use Dispatcher to ensure this runs *after* this event completes
            Dispatcher.Invoke(() =>
            {
                this.Closing -= MainWindow_Closing; // Unsubscribe to avoid recursion
                this.Close();
            });
        }


    }
}
```

---

## 📌 **5️⃣ Step 6: **Apply Button** for applying local changes (Example from Child Window)**

```csharp
private void Apply_Button_Click(object sender, RoutedEventArgs e)
{
    DbHelper.SyncExistingModelsOnly();

    // Inform MainWindow about unsynced changes
    if (Application.Current.MainWindow is MainWindow mainWindow)
    {
        mainWindow.MarkAsUnsynced();
    }

    // Close the window after applying the changes
    if (Window.GetWindow(this) is Window parentWindow)
    {
        parentWindow.Close();
    }
}
```

## ✅ What happens here?

* Applies pending local model changes via `DbHelper.SyncExistingModelsOnly()`
* Tells MainWindow to **mark** itself as having **unsynced changes**
* Closes the child window (dialog)
* Sync is **NOT** triggered yet. You sync manually later or wait for auto background sync.

---

## ⚡ **6️⃣ Run It**

🟢 Press **F5** to start your app!
Click the **Azure 同期** button — it syncs manually ⚡
Wait **5 minutes** — auto sync runs 🔄

---

## 🏅 **7️⃣ Explanation Like for Primary School Students** 🏫

| 🖼️ **Thing**        | 📚 **What it does**                             |
| -------------------- | ----------------------------------------------- |
| **⚡ Azure 同期**       | 👆 The **button** we click to **sync now**      |
| **SyncHelper.cs**    | 🧰 **The worker** doing the syncing jobs        |
| **Emoji ⚡✅❌🔄**      | 😃 Show us **how it’s going**                   |
| **Background Timer** | ⏰ Every **5 minutes**, it tries to sync itself  |
| **SyncStatus**       | 📝 Shows the **status** underneath the menu     |
| **ResetMenuItem()**  | 🧹 **Cleans** the menu look after sync finishes |

---

## 🏆 **8️⃣ Final Result**

✨ **You now have:**

* A **Helper Class (SyncHelper)** 🎒
* **Clean MainWindow\.xaml.cs** 🏠
* **WPF App with beautiful emoji feedback** 😄
* 💼 **Professional and clean project**

---

## ✅ Add Updating the Menu Button Header to「同期要」

setting the button header to 同期要 when MarkAsUnsynced() gets triggered is a useful UX improvement. 

```csharp
public void MarkAsUnsynced()
{
    HasUnsyncedChanges = true;
    SyncStatus = $"未同期の変更あり ({DateTime.Now:T})";
    Console.ForegroundColor = ConsoleColor.Gray;
    Logger.Log($"[お知らせ] {SyncStatus}");
    Console.ResetColor();

    // NEW! Set the AzureSyncMenuItem header to indicate that sync is needed
    if (AzureSyncMenuItem != null)
    {
        AzureSyncMenuItem.Header = "同期要"; // ← Sets the header to 同期要
        AzureSyncMenuItem.Background = System.Windows.Media.Brushes.LightPink; // Optional for color emphasis
        AzureSyncMenuIcon.Text = "⚠️";                // Optional emoji
    }
}
```



## ✅ **What is `AzureSyncMenuItem`?**

`AzureSyncMenuItem` is **likely a reference to a `MenuItem` control** defined in your WPF **XAML**.
It represents **the button in your menu** that handles Azure synchronization in your app.

---

### 📌 **Example of where it might be defined (XAML)**

```xml
<MenuItem x:Name="AzureSyncMenuItem" Header="Azure 同期">
    <MenuItem.Icon>
        <TextBlock x:Name="AzureSyncMenuIcon" Text="⚡" />
    </MenuItem.Icon>
</MenuItem>
```

---

### ⚙️ **What it represents in the code-behind (C#):**

* **Type:** `MenuItem`
* **Purpose:**
  It’s a **UI button inside a Menu** that the user clicks to perform *Azure synchronization*.

---

## 🖥️ **How it connects:**

| Name                | Type        | Purpose                            |
| ------------------- | ----------- | ---------------------------------- |
| `AzureSyncMenuItem` | `MenuItem`  | The whole **menu button**          |
| `Header`            | `string`    | The **label text** of the button   |
| `Background`        | `Brush`     | Sets the **color** behind the text |
| `AzureSyncMenuIcon` | `TextBlock` | Shows the **icon (emoji or text)** |

---

### 📂 **Where `AzureSyncMenuItem` gets connected to the code:**

* In XAML → defined with `x:Name="AzureSyncMenuItem"`, making it accessible in code.
* In C# → used like this:

```csharp
AzureSyncMenuItem.Header = "同期要";
AzureSyncMenuItem.Background = Brushes.Orange;
```

---

### 🔑 **Why do we use `AzureSyncMenuItem`?**

* To give **visual feedback** to the user about the sync status:

  * ⚡ Ready to sync
  * ✅ Synced
  * ❌ Sync failed
  * ⚠️ Sync required (**同期要**)

---

### 🧩 **Quick Reference Example (full XAML with C# connection):**

```xml
<MenuItem x:Name="AzureSyncMenuItem" Header="Azure 同期">
    <MenuItem.Icon>
        <TextBlock x:Name="AzureSyncMenuIcon" Text="⚡" />
    </MenuItem.Icon>
</MenuItem>
```

```csharp
private void MarkAsUnsynced()
{
    if (AzureSyncMenuItem != null)
    {
        AzureSyncMenuItem.Header = "同期要";
        AzureSyncMenuItem.Background = Brushes.Orange;
        AzureSyncMenuIcon.Text = "⚠️";
    }
}
```

---

## 🚀 **Summary**

| Element             | Description                                  |
| ------------------- | -------------------------------------------- |
| `AzureSyncMenuItem` | The **menu button** for Azure Sync in WPF UI |
| Type                | `MenuItem` (from `System.Windows.Controls`)  |
| Purpose             | Visual + Clickable → Starts sync process     |


