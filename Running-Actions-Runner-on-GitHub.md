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

If your build or tests still rely on VS Developer tools in a **very specific path**, we can adjust, but for most cases this works perfectly.



