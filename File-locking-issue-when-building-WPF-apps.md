### 💥 Problem Summary:
The build system **can’t overwrite `Fw.exe`** because it's **still running or locked** (often by itself). Common causes:
- The app crashed or was force-closed.
- Visual Studio didn’t fully release it.
- Antivirus tools are scanning/locking the executable.

---

### ✅ Quick Fixes (Manual Stop)

#### 1. **Kill the Process**
Find and kill the running instance:

##### 🧠 Method A: Task Manager
- Open **Task Manager** (`Ctrl+Shift+Esc`)
- Find **`Fw.exe`**
- Right-click → **End Task**

##### 🧠 Method B: Command Line
Open **Developer Command Prompt** or regular **cmd** and run:

```cmd
taskkill /f /im Fw.exe
```

Or get process by ID:

```cmd
taskkill /PID 20520 /F
```

---

### 💡 Prevent It in the Future

#### 2. **Auto-Close App on Debug Stop**
In `App.xaml.cs`, hook to `DispatcherUnhandledException` to kill the process on unhandled crash:

```csharp
AppDomain.CurrentDomain.ProcessExit += (s, e) =>
{
    System.Diagnostics.Process.GetCurrentProcess().Kill();
};
```

Or:

```csharp
Application.Current.DispatcherUnhandledException += (s, e) =>
{
    Environment.Exit(1);
};
```

#### 3. **Use Post-Build Script (if it's persistent)**

Add a line in your `.csproj` (last `<Project>` block):

```xml
<Target Name="KillLockedApp" BeforeTargets="BeforeBuild">
  <Exec Command="taskkill /f /im Fw.exe" ContinueOnError="true" />
</Target>
```

---

### 🔧 Bonus: Add Shortcut to Kill the Lock

Create a `.bat` file like `kill_fw.bat`:

```bat
taskkill /f /im Fw.exe
```

Run this whenever you're stuck.

---

### ✅ Updated `App.xaml.cs` (with hooks added):

```csharp
using System;
using System.Windows;

namespace Fw
{
    /// <summary>
    /// Interaction logic for App.xaml
    /// </summary>
    public partial class App : Application
    {
        public App()
        {
            // Force kill on process exit (e.g., debug stop)
            AppDomain.CurrentDomain.ProcessExit += (s, e) =>
            {
                System.Diagnostics.Process.GetCurrentProcess().Kill();
            };

            // Gracefully exit on unhandled exceptions
            this.DispatcherUnhandledException += (s, e) =>
            {
                // Optional: log error
                MessageBox.Show("アプリケーションで予期しないエラーが発生しました。\n\n" + e.Exception.Message, "エラー", MessageBoxButton.OK, MessageBoxImage.Error);
                Environment.Exit(1);
            };
        }
    }
}
```

---

### 🔍 Explanation:
- `ProcessExit`: Gets called when the app is exiting (even forcibly from debugger). It ensures the exe isn’t locked.
- `DispatcherUnhandledException`: Catches crashes and gracefully exits so the exe isn't left hanging.

---

### ✅ Bonus Tip:
If you’re still getting locks *while debugging*, make sure:
- You are **not double-clicking the `.exe` manually** during testing.
- You check **Visual Studio's Debug > Stop Debugging** fully kills the process.


