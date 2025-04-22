## **File Explorer won’t open** folders 
If you can browse your files in **Command Prompt**, but **File Explorer won’t open** folders (or gives the error _"This file does not have an app associated..."_), it means your **File Explorer registry or file associations are broken**.

Let’s try a **confirmed fix** using command line and registry to fully restore File Explorer behavior **without reinstalling Windows yet**.

---

## 🛠 Step-by-Step Fix via CMD

### ✅ Step 1: Re-register Explorer.exe

Open Command Prompt as Administrator and run:

```cmd
taskkill /f /im explorer.exe
cd %windir%
start explorer.exe
```

Does Explorer open now?

---

### ✅ Step 2: Fix Folder File Association via CMD

In the same Command Prompt window, run:

```cmd
assoc .folder=Folder
ftype Folder=explorer.exe "%1"
```

This resets the default behavior for opening folders using `explorer.exe`.

---

### ✅ Step 3: Reset the Registry for Folder Open

1. Open Notepad  
2. Copy and paste the following:

```reg
Windows Registry Editor Version 5.00

[HKEY_CLASSES_ROOT\Folder\shell]
@="open"

[HKEY_CLASSES_ROOT\Folder\shell\open\command]
@="explorer.exe \"%1\""

[HKEY_CLASSES_ROOT\Directory\shell]
@="open"

[HKEY_CLASSES_ROOT\Directory\shell\open\command]
@="explorer.exe \"%1\""
```

3. Save the file as:
```
fix_explorer.reg
```
Make sure it ends in `.reg`, not `.txt`.

4. Right-click the file → **Merge**  
5. Restart your PC

---

### ✅ Step 4: (Optional) Reset App Associations

In case something else broke folder open behavior:

```cmd
start ms-settings:defaultapps
```

Scroll down → Click **Reset** under _Reset to the Microsoft recommended defaults_.

---

## 💡 **Restore Explorer via PowerShell** (if Step 1 doesn’t work)

If re-registering it doesn't work, you can use **PowerShell** to reinstall or reset Explorer:

1. Open **PowerShell as Administrator**.
2. Run the following command to reset Windows components, including Explorer:
   ```powershell
   Get-AppXPackage -AllUsers | Where-Object {$_.Name -like "Microsoft.Windows.FileExplorer*"} | Foreach {Add-AppxPackage -DisableDevelopmentMode -Register "$($_.InstallLocation)\AppXManifest.xml"}
   ```

3. Restart your PC.

This will re-register **File Explorer** without affecting other system settings or files.

---

## 💡 **Try a System Repair**

If the above steps don’t work, **System File Checker (SFC)** can find and repair any corrupted system files, including those for Explorer:

1. Open **Command Prompt as Administrator**.
2. Run:
   ```cmd
   sfc /scannow
   ```

3. Wait for it to finish (this can take a while), and then restart your PC.

If `SFC` finds any issues, it should repair them automatically.

---

## 💡 **Reset File Explorer Settings**

You can try resetting File Explorer’s settings to default:

1. Open **File Explorer Options** by typing **“File Explorer Options”** in the Start menu search.
2. Go to the **View** tab.
3. Click **Restore Defaults**.
4. Then **Apply** and **OK**.

---

**DISM** 


### 🕒 Is DISM Really Stuck?

Not necessarily. It just **looks frozen**, but:

- DISM often **hangs for 10–30+ minutes** at certain stages, especially:
  - `Checking component store...`
  - `Restoring the health...`

You can check progress in **Task Manager**:
- Look for **DISM.exe** or **TrustedInstaller.exe**
- See if there’s CPU or disk activity

If there is, **just leave it running**.

---

### ✅ What To Do:

| Status             | Action                                |
|--------------------|----------------------------------------|
| Still at 62% but CPU/Disk is active | ✅ Wait patiently. It's still processing.     |
| No CPU/Disk activity for 1+ hour    | 🔁 Cancel and rerun or try safe mode.        |

---

### 💡 Optional: Run DISM in Safe Mode (if it keeps failing)

If you’ve waited a long time and nothing is moving:

1. Press `Win + R`, type `msconfig`
2. Go to **Boot** tab → Check **Safe boot** → Apply + Restart
3. Log in, open **Command Prompt as Admin**
4. Run:
   ```cmd
   DISM /Online /Cleanup-Image /RestoreHealth
   ```
5. After it's done, go back to `msconfig` and uncheck Safe Boot → Reboot

---

You can open `C:\Windows\Logs\DISM\dism.log` using either **Command Prompt** or **PowerShell** like this:


### ✅ In **Command Prompt (CMD)**:
```cmd
notepad C:\Windows\Logs\DISM\dism.log
```

This will open the DISM log in **Notepad**.

---

### ✅ In **PowerShell**:
```powershell
notepad "C:\Windows\Logs\DISM\dism.log"
```

Or, if you want to **watch it update live** in the console:
```powershell
Get-Content "C:\Windows\Logs\DISM\dism.log" -Wait
```

This shows new log lines as they’re written, like a live feed.

---

### 💡 Tip:
If the log is very large and you just want the **latest activity**, open the **bottom** of the file:

```powershell
Get-Content "C:\Windows\Logs\DISM\dism.log" -Tail 50
```

That shows the last 50 lines.


---

There's a **third option** called **"Repair Install" (also known as In-Place Upgrade)** using the **Windows 10/11 installer**. This is **one of the best solutions** if:

- Your system is broken (like File Explorer won’t open),
- But you **don’t want to erase your apps or files**, and
- You **don’t have a USB stick**.

---

## ✅ What is "Repair Install"?

A **repair install** reinstalls Windows **over your existing system** while:

- **Keeping your files**
- **Keeping installed apps**
- **Repairing broken system components** (like File Explorer, Settings, Start menu)

It’s safe, powerful, and easy.

---

## 🛠️ How to Do a Repair Install Without USB

### 🔽 Step 1: Download the Media Creation Tool

Go to Microsoft’s official page:

👉 [https://www.microsoft.com/software-download/windows10](https://www.microsoft.com/software-download/windows10)  
(or replace `windows10` with `windows11` if you're on 11)

Click:

> **Download tool now**

Save the `.exe` and run it.

---

### 🛠 Step 2: Use the Tool to Upgrade

1. Run the Media Creation Tool.
2. Choose:
   ```
   Upgrade this PC now
   ```
3. Let it download Windows (about 4–5GB).
4. After download, it will check your PC and ask what to keep.
5. Choose:
   > ✅ Keep personal files and apps

Then click **Install**.

---

### 💡 This Process Will:

- Take 30–60 mins
- Reinstall Windows core files
- Fix **explorer.exe**, broken associations, etc.
- Keep your files and programs!

---

## 🔐 Notes:

- You **must be connected to the internet**.
- Have at least **20 GB free space** on C: drive.
- You do **not** need a USB or DVD.

---

## ✅ Summary: Your Options

| Method         | Keeps Files | Keeps Apps | Fixes System | Needs USB |
|----------------|-------------|------------|--------------|-----------|
| Reset (Cloud)  | ❌ Optional  | ❌ No       | ✅ Yes        | ❌ No      |
| Repair Install | ✅ Yes       | ✅ Yes      | ✅ Yes        | ❌ No      |
| Clean Format   | ❌ No        | ❌ No       | ✅ Yes        | ⚠️ Usually |

---

