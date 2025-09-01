# **Tutorial: Build and Run Open CASCADE Lesson\_04 with CMake**

## **Goal**

Compile and run a simple Open CASCADE project (`Lesson_04`) using CMake, displaying a 3D box in a window.

---

## **Step 0️⃣: Prerequisites**

1. **Windows 10/11**
2. **Visual Studio 2022 (or 2019) with Desktop C++ workload**
3. **CMake 3.15+**
4. **Open CASCADE installed** (via Conda or official installer)
5. Basic familiarity with command line

---

## **Step 1️⃣: Project Structure**

Create folders and files like this:

```
Lesson04_HelloOpenCascade/
├─ CMakeLists.txt
├─ main.cpp
├─ Viewer.h
├─ Viewer.cpp
├─ ViewerInteractor.h
├─ ViewerInteractor.cpp
```

---

### **Step 1a: CMakeLists.txt**

```cmake
cmake_minimum_required(VERSION 3.15 FATAL_ERROR)

# Project name
project(Lesson_04 CXX)

# -------------------------------
# OpenCASCADE (installed via conda or system)
# -------------------------------
find_package(OpenCASCADE REQUIRED)

# Include OCCT headers
include_directories(${OpenCASCADE_INCLUDE_DIR})

# -------------------------------
# Add executable
# -------------------------------
add_executable(Lesson_04
    main.cpp
    Viewer.cpp
    Viewer.h
    ViewerInteractor.cpp
    ViewerInteractor.h
)

# -------------------------------
# Link OpenCASCADE libraries
# -------------------------------
foreach(LIB ${OpenCASCADE_LIBRARIES})
    message(STATUS "Linking OCCT library: ${LIB}")
    target_link_libraries(Lesson_04 ${OpenCASCADE_LIBRARY_DIR}/${LIB}.lib)
endforeach()
```

> ✅ This tells CMake where to find Open CASCADE headers and libraries and builds `Lesson_04.exe`.

---

### **Step 1b: main.cpp (Sample)**

```cpp
#include "Viewer.h"

int main() {
    Viewer viewer(100, 100, 800, 600); // x, y, width, height
    viewer.AddShape(BRepPrimAPI_MakeBox(50, 50, 50).Shape()); // Draw box
    viewer.StartMessageLoop(); // Start interactive loop
    return 0;
}
```

---

### **Step 1c: Viewer.h / Viewer.cpp / ViewerInteractor.cpp**

Use the **full working Viewer and ViewerInteractor code** you already have from your previous Lesson\_04 project. This handles Open CASCADE window, AIS context, mouse rotation, zoom, etc.

---

## **Step 2️⃣: Create Build Folder**

Open **Developer Command Prompt for VS** or **VS Code terminal**.

Navigate to your project:

```cmd
cd C:\Projects\GitHub\lessons\Lesson04_HelloOpenCascade
```

Create a build folder:

```cmd
mkdir build
cd build
```

---

## **Step 3️⃣: Generate Visual Studio Project**

```cmd
cmake -G "Visual Studio 17 2022" -A x64 -DCMAKE_BUILD_TYPE=Release ..
```

**Explanation:**

* `-G "Visual Studio 17 2022"` → generate VS 2022 solution
* `-A x64` → 64-bit architecture
* `-DCMAKE_BUILD_TYPE=Release` → release build
* `..` → look for `CMakeLists.txt` in parent folder

> ⚠️ If you use VS 2019, replace with `"Visual Studio 16 2019"`.

---

## **Step 4️⃣: Build the Project**

```cmd
cmake --build . --config Release
```

* This compiles `main.cpp`, `Viewer.cpp`, `ViewerInteractor.cpp`.
* Links against Open CASCADE libraries
* Produces: `Release\Lesson_04.exe`

---

## **Step 5️⃣: Run the Executable**

```cmd
Release\Lesson_04.exe
```

✅ A window appears with a **yellow 3D box** you can **rotate and zoom**.

---

## **Step 6️⃣: Notes / Tips**

1. If you get **cannot open TKernel.lib**, make sure:

   * `OpenCASCADE_LIBRARY_DIR` points to the correct lib folder.
   * Use conda `Library\lib` or official OCCT lib folder.

2. If **WinMain linker error** occurs:

   * Ensure `main()` is defined, not `WinMain`.
   * Make project type **Console Application** in CMake:

     ```cmake
     set_target_properties(Lesson_04 PROPERTIES WIN32_EXECUTABLE FALSE)
     ```

3. You can **modify Viewer.cpp** to change background, add more shapes:

   ```cpp
   m_view->SetBackgroundColor(Quantity_NOC_BLACK);
   ```

4. Mouse controls:

   * Left drag → rotate
   * Right drag → pan
   * Mouse wheel → zoom

---

## ✅ **Step 7️⃣: Optional Enhancements**

* Add **keyboard shortcuts** to change view
* Draw multiple shapes (boxes, cylinders, spheres)
* Use **OpenGL anti-aliasing** in Viewer.cpp

---

## **Summary of Commands**

```cmd
cd C:\Projects\GitHub\lessons\Lesson04_HelloOpenCascade
mkdir build
cd build
cmake -G "Visual Studio 17 2022" -A x64 -DCMAKE_BUILD_TYPE=Release ..
cmake --build . --config Release
Release\Lesson_04.exe
```

---
