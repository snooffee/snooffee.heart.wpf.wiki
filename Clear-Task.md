### ✅ **Option 1: Manually close the app**

1. Press `Ctrl + Shift + Esc` to open **Task Manager**.
2. Find **Fw.exe** under the **Details** tab.
3. Right-click it and choose **End Task**.

---

### ✅ **Option 2: Automatically kill it before build**

You can force-close it automatically **before each build** using a pre-build event in Visual Studio.

#### 🔧 Steps:
1. Right-click your project → **Properties**.
2. Go to the **Build Events** tab.
3. In the **Pre-build event command line**, add:

```bash
taskkill /F /IM Fw.exe > NUL 2>&1 || exit /b 0
```

This silently kills any running instance of `Fw.exe` before building.

### 💡 What this does:
- `taskkill /F /IM Fw.exe > NUL 2>&1`: Tries to kill `Fw.exe`, hides all output.
- `|| exit /b 0`: If `taskkill` fails (like when the process isn’t running), exit with code `0` (success), so the build doesn't fail.


---