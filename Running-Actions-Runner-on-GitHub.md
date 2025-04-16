### ✅ Cleaned-Up and Correct Version of Your Workflow

```yaml
name: FwCAD Workflow

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

jobs:
  build:
    runs-on: windows-latest
    timeout-minutes: 10

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Setup MSBuild
        uses: microsoft/setup-msbuild@v1.1

      - name: Clean Solution
        run: msbuild Fw.sln /t:Clean /p:Configuration=Release

      - name: Restore .NET dependencies
        run: dotnet restore

      - name: Build Solution with No Warnings
        run: |
          $warnings = "CS0169,CS0618,CS8604,CS8625,CS8618,CS8601,CS8600,CS0693,CS8767,CS0414,CS0067,CS8603,CS1998,CS8622,C4244,C4267,C4101,CS8619,CS4014,CS8602,CS0108,CS0219,CS0649,CS0168,CS0659,CS0109,CS8765,CS8766,CS8612,MSB3243"
          msbuild Fw.sln /p:Configuration=Release /nowarn:$warnings /verbosity:minimal
        shell: pwsh

      - name: Run Tests
        run: dotnet test .\Fw.Test\Fw.Test.csproj --configuration Release --no-build --logger:"console;verbosity=detailed"

      - name: Set up Git credentials
        run: |
          git config --global user.name "GitHub Actions"
          git config --global user.email "actions@github.com"

      - name: Fetch and checkout production branch
        run: git fetch origin

      - name: Merge main into production
        run: |
          git checkout production
          git merge origin/main --strategy=recursive -X theirs --no-edit --allow-unrelated-histories

      - name: Push changes to production branch
        run: |
          git remote set-url origin https://x-access-token:${{ secrets.GITHUB_TOKEN }}@github.com/HeartLanguage/FwCAD.git
          git push origin production
```

---

### ✅ What Was Changed?

| ❌ Old Code | ✅ Fixed |
|------------|---------|
| `& "VsDevCmd.bat"` | **Removed** — not needed on GitHub-hosted runners |
| `CALL` and complex manual MSBuild setup | Handled via `setup-msbuild` |
| `shell: cmd` (many times) | Replaced with cleaner `pwsh` where needed |
| Duplicate `Initialize Visual Studio Environment Variables` | **Removed** |
| Clean + Restore + Build order corrected | ✅ Done properly |

---


# `error C2018: unknown character '0x60'`

If your app **builds and runs fine locally** but **fails during GitHub Actions with `error C2018: unknown character '0x60'`**, here's what's likely going on:

---

### 🧠 Root Cause (Why It Only Happens in GitHub Actions)

When GitHub Actions runs your workflow, it:
- Uses a different **default encoding** (often not UTF-8).
- May treat some source files differently if they contain **non-ASCII characters** (like backticks, special punctuation, or multibyte symbols).
- Uses a **stricter compiler version or settings** that might flag things your local compiler ignores.

So the **backtick `\`` character** is being interpreted incorrectly — probably due to **file encoding mismatch**.

---

### ✅ Solutions

#### ✅ 1. Make sure source files are saved in UTF-8
GitHub runners expect UTF-8 encoding. To convert your files:

- In **Visual Studio**:
  - Open `OCControl.cpp`.
  - Go to `File` → `Save As` → Click the dropdown on the Save button → `Save with Encoding...`
  - Choose `UTF-8 (without BOM)` and save.

- Or if you use **VS Code**:
  - Open the file, then look at the bottom-right corner for the encoding (e.g., `UTF-8`).
  - Click it, then choose `Reopen with Encoding → UTF-8`.
  - Save the file again.

---

#### ✅ 2. Avoid using backticks in C++ source
Even if your local environment allows it for some reason, it's not valid C++ syntax.
- Double-check that line (2140) and **remove or replace any backticks**.

---

#### ✅ 3. Add a `.editorconfig` (optional but helpful)

You can enforce UTF-8 encoding project-wide:

```ini
# .editorconfig
root = true

[*]
charset = utf-8
```

This helps make sure all source files are encoded correctly in any environment.

---

### 🧪 Final Tip: Add a GitHub Action step to check encoding

Add this step to print encoding info and help debug:

```yaml
- name: Check file encoding
  run: |
    file OCControl/OCControl.cpp
    hexdump -C OCControl/OCControl.cpp | head -n 20
  shell: bash
```

This can help you see if weird characters are sneaking in.

---
