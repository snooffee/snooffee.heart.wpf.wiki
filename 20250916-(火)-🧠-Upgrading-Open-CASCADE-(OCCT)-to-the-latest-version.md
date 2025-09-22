Upgrading Open CASCADE (OCCT) to the latest version depends on whether you are using **prebuilt binaries**, **Conda**, or building from **source**. Here's a step-by-step guide:

---

## **1️⃣ Check current version**

You can check your OCCT version in C++:

```cpp
#include <Standard_Version.hxx>
std::cout << "OCCT version: " 
          << Standard_VersionMajor() << "." 
          << Standard_VersionMinor() << "." 
          << Standard_VersionPatch() << std::endl;
```

---

## **2️⃣ Choose installation method**

### **A. Using prebuilt binaries (Windows)**

1. Go to [OCCT download page](https://www.opencascade.com/content/latest-release) → select **Windows binaries**.
2. Download the ZIP for the latest stable release.
3. Replace your old OCCT folders:

   * `inc` → include headers
   * `win64\vc16\lib` → libraries for your compiler (adjust for VS version)
4. Update your project **include paths** and **lib paths** to point to the new version.
5. Rebuild your project.

> Make sure to **backup old version** in case you need to revert.

---

### **B. Build from source (recommended for latest features)**

1. Download the source `.tar.gz` or `.zip` from [OCCT GitHub](https://github.com/Open-Cascade-SAS/OCCT).
2. Install **CMake** (≥3.15 recommended).
3. Open **CMake GUI**:

   * `Where is the source code`: point to OCCT source folder
   * `Where to build the binaries`: new folder `build`
   * Configure → select generator (Visual Studio, etc.)
   * Enable options like `BUILD_MODULE_Draw` or `BUILD_MODULE_Visualization` if needed
   * Click **Generate**
4. Open generated solution in Visual Studio → Build ALL
5. Set your project to use new **include** and **lib** paths.

---

### **C. Using Conda (Python/CLI projects)**

```bash
conda install -c conda-forge opencascade=7.8.0
```

* Replace `7.8.0` with the latest available version.
* Ensure your C++/CLI project links to the Conda-provided `include` and `lib`.

---

## **3️⃣ Update your project**

* Update `#include` paths to new headers.
* Update `.lib`/`.dll` paths for the linker.
* Check for **deprecated APIs**, e.g., `AddRedrawCallback()` exists only in OCCT ≥7.5.
* Rebuild your project completely.

---

## **4️⃣ Test**

* Run your OCCT code.
* Verify version:

```cpp
std::cout << "OCCT version: "
          << Standard_VersionMajor() << "."
          << Standard_VersionMinor() << "."
          << Standard_VersionPatch() << std::endl;
```

---

# **Configure & build OCCT from source using just the command line**


## **1️⃣ Open Command Prompt**

Press `Win + R`, type `cmd`, and hit Enter.

---

## **2️⃣ Go to your OCCT source folder**

```cmd
cd C:\Users\manag\Downloads\OCCT-7_9_1\OCCT-7_9_1
```

---

## **3️⃣ Create a build folder**

It’s a good idea to keep build files separate from source:

```cmd
mkdir build
cd build
```

---

## **4️⃣ Run CMake to configure the project**

Assuming you want to use **Visual Studio 2022 64-bit**:

```cmd
cmake -G "Visual Studio 17 2022" -A x64 ..
```

Explanation:

* `-G "Visual Studio 17 2022"` → selects the VS 2022 generator
* `-A x64` → 64-bit build
* `..` → points to the source folder (parent folder of `build`)

Optional flags (if you want to build only specific OCCT modules, e.g., Visualization):

```cmd
cmake -G "Visual Studio 17 2022" -A x64 -DBUILD_MODULE_Draw=ON -DBUILD_MODULE_Visualization=ON ..
```

---

## **5️⃣ Build the project**

Once configuration succeeds, build with:

```cmd
cmake --build . --config Release
```

* `--config Release` → builds the release version
* `--config Debug` → builds the debug version

This will generate **.lib and .dll files** in the `build` folder, usually under:

```text
build\src\Win64\vc16\lib
build\src\Win64\vc16\bin
```

---

## **6️⃣ Optional: Install**

You can install the built files to a folder for easier project setup:

```cmd
cmake --install . --prefix "C:\OCCT-7_9_1_install"
```

This copies headers and libraries into a single folder.

---

✅ **Now your OCCT 7.9.1 is fully built and ready for your WPF/C++ project.**

---

Perfect! You want to **build OCCT 7.9.1 from the source in `C:\Users\manag\Downloads\OCCT-7_9_1\OCCT-7_9_1`**. Here’s the **exact, working CMD command sequence** for Windows with Visual Studio.

---

### **Step 1: Open CMD**

Press `Win + R`, type `cmd`, hit Enter.

---

### **Step 2: Navigate to OCCT source folder**

```cmd
cd C:\Users\manag\Downloads\OCCT-7_9_1\OCCT-7_9_1
```

---

### **Step 3: Create a build folder**

```cmd
mkdir build
cd build
```

This keeps your build files separate from source.

---

### **Step 4: Configure with CMake**

For **Visual Studio 2022, 64-bit**, run:

```cmd
cmake -G "Visual Studio 17 2022" -A x64 ..
```

**Optional flags** (if you want only certain modules, e.g., Visualization and Draw):

```cmd
cmake -G "Visual Studio 17 2022" -A x64 -DBUILD_MODULE_Draw=ON -DBUILD_MODULE_Visualization=ON ..
```

* `..` → points to the source folder
* `-G` → generator (Visual Studio version)
* `-A x64` → 64-bit build

---

### **Step 5: Build the project**

```cmd
cmake --build . --config Release
```

* Builds the release version
* Debug version: `--config Debug`

After building, the libraries (`.lib`) and DLLs (`.dll`) will be in something like:

```text
build\src\Win64\vc16\lib
build\src\Win64\vc16\bin
```

---

### **Step 6: Optional Install**

If you want to copy headers and libs to a single folder:

```cmd
cmake --install . --prefix "C:\OCCT-7_9_1_install"
```

After this, your project can include headers from `C:\OCCT-7_9_1_install\include` and link libs from `C:\OCCT-7_9_1_install\lib`.

---

This will fully **compile OCCT 7.9.1** and give you clean include/lib folders for your WPF/C++ project.

---

Ah — I see exactly what’s happening. Even with Draw and Visualization disabled, **OCCT 7.9.1 still insists that `3RDPARTY_FREETYPE_LIBRARY_DIR` exists**. It does **not accept an empty folder** as a workaround because CMake checks for the directory *and the library file inside*.

To fix this **without installing FreeType**, you can do one of the following:

---

### **Option 1: Create a “dummy” FreeType library**

1. Make folder structure:

```
C:\dummy_freetype\include
C:\dummy_freetype\lib
```

2. Put **any dummy freetype.lib** inside `lib`. It can be a 0-byte file named `freetype.lib`:

```cmd
echo. > C:\dummy_freetype\lib\freetype.lib
```

3. Then run CMake:

```cmd
cmake -G "Visual Studio 17 2022" -A x64 ^
  -DBUILD_MODULE_Draw=OFF ^
  -DBUILD_MODULE_Visualization=ON ^
  -D3RDPARTY_FREETYPE_INCLUDE_DIR_ft2build="C:/dummy_freetype/include" ^
  -D3RDPARTY_FREETYPE_INCLUDE_DIR_freetype2="C:/dummy_freetype/include" ^
  -D3RDPARTY_FREETYPE_LIBRARY="C:/dummy_freetype/lib/freetype.lib" ^
  -D3RDPARTY_FREETYPE_LIBRARY_DIR="C:/dummy_freetype/lib" ^
  -DBUILD_MODULE_TKernel=ON ^
  -DBUILD_MODULE_OpencascadeFoundation=ON ^
  -DBUILD_MODULE_OpencascadeModelingData=ON ..
```
## **Important: If you skip -DBUILD_MODULE_Visualization=ON, the OpenGl headers won’t exist.**

This satisfies all required CMake variables. Since Draw/Visualization are OFF, **the dummy library will never actually be linked or used**.

---

### **Option 2: Build with real FreeType**

1. Download prebuilt FreeType for Windows (e.g., vcpkg: `vcpkg install freetype:x64-windows`).
2. Set CMake variables to point to the real include/lib paths:

```cmd
-D3RDPARTY_FREETYPE_INCLUDE_DIR_ft2build="C:/path_to_freetype/include" ^
-D3RDPARTY_FREETYPE_INCLUDE_DIR_freetype2="C:/path_to_freetype/include/freetype2" ^
-D3RDPARTY_FREETYPE_LIBRARY_DIR="C:/path_to_freetype/lib" ^
-D3RDPARTY_FREETYPE_LIBRARY="C:/path_to_freetype/lib/freetype.lib"
```

Then configure and build normally.

---

💡 **Tip:** If you only need `TKernel` + `OpencascadeFoundation` + `ModelingData` (no Draw/Visualization), **Option 1 is fastest** — just create the dummy `freetype.lib` as described.

---

Ah — that makes sense. What you’ve built so far is **only the “source code” and CMake project**, not the compiled libraries. In OCCT 7.9.1 (and most CMake-based builds), **the `lib` folder is created only after you actually build the solution**. Right now you only have the Visual Studio solution (`OCCT.sln`) and the `inc` headers.

Here’s how to get the `lib` folder:

---

### **Step 1: Open the OCCT solution**

1. Go to your build folder:

```
C:\Users\manag\Downloads\OCCT-7_9_1\OCCT-7_9_1\build
```

2. Open `OCCT.sln` in **Visual Studio 2022**.

---

### **Step 2: Select configuration**

* In Visual Studio, select **x64** platform.
* Choose **Release** (or Debug) build.

---

### **Step 3: Build the libraries**

* Right-click on **ALL\_BUILD** in Solution Explorer → **Build**.
* This will compile all modules you enabled (`TKernel`, `Foundation`, `ModelingData`).
* The compiled `.lib` files will be generated inside:

```
C:\Users\manag\Downloads\OCCT-7_9_1\OCCT-7_9_1\build\src\Debug   (if Debug)
C:\Users\manag\Downloads\OCCT-7_9_1\OCCT-7_9_1\build\src\Release (if Release)
```

**Example libraries you should see:**

* `TKMath.lib`
* `TKTopAlgo.lib`
* `TKernel.lib`
* `TKG2d.lib`
* `TKOpenGl.lib` (if you built Visualization)

---

### **Step 4: (Optional) Create a clean `lib` folder**

* You can copy all `.lib` files from `src\Release` into a single `lib` folder for easier linking in your projects.

---

💡 **Important:** The `inc` folder is ready for headers, but the `lib` folder only exists **after a full build** of the solution. Running `ALL_BUILD` is required.

---

