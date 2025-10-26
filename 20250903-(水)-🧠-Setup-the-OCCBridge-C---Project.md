# 🥔 PotatoProject: Step-by-Step Setup with OCCT & C++/CLI

## 1️⃣ Create a blank solution

1. Open **Visual Studio** → **File → New → Project** → search **“Blank Solution”**.
2. Name it `PotatoProject` and choose a location (e.g., `C:\Projects\PotatoProject`).
3. Click **Create**.

**Why:** A blank solution is just a container for multiple projects. We’ll have:

```
PotatoProject/
├─ Potato/         <- WPF C# project
├─ OCCBridge/      <- C++/CLI project (builds DLL)
├─ OpenCascade/    <- OCCT headers & libraries
```

---

## 2️⃣ Install required C++ workloads

1. Open **Visual Studio Installer** → click **Modify**.
2. Under **Workloads**, ensure these are installed:

   * ✅ Desktop development with C++
   * ✅ .NET desktop development
3. Under **Individual components**, ensure:

   * ✅ C++/CLI support for your build toolset (e.g., v143)
   * ✅ .NET Framework 4.8 targeting pack (or 4.7.2)

**Why:** C++/CLI allows you to bridge native C++ (OCCT) with C# (WPF). Without it, `/clr` projects won’t build.

---

## 3️⃣ Download OpenCascade and add to solution

1. Go to [OpenCascade download page](https://www.opencascade.com/content/latest-release) → download **Windows binaries**.
2. Extract the folder to your solution:

```
PotatoProject/
└─ OpenCascade/
   ├─ inc/        <- header files (e.g., WNT_Window.hxx)
   └─ win64/vc14/lib/ <- .lib files
```

**Why:** OCCT headers and libs are needed to compile native OCCT code. Keeping them inside the solution makes paths relative and portable.

---

## 4️⃣ Create the C++/CLI project

1. Right-click **Solution → Add → New Project**
2. Choose **C++ → CLR → Class Library (.NET Framework)** → name it `OCCBridge`.
3. Click **Create**.

**Why:** This project will build a DLL that exposes OCCT functionality to your C# WPF project.

---

## 4️⃣ Configure C++/CLI project properties

### 4.1 C/C++ → General → Additional Include Directories

* Path:

```
$(SolutionDir)OpenCascade\inc;%(AdditionalIncludeDirectories)
```

* Explanation:

  * `$(SolutionDir)` → root folder of your solution
  * `OpenCascade\inc` → contains OCCT headers
  * `%(AdditionalIncludeDirectories)` → keeps default include paths
* This allows code like:

```cpp
#include <WNT_Window.hxx>
```

---

### 4.2 C/C++ → General → Precompiled Headers

* If you use **pch.h**:

  * Precompiled Header → **Use (/Yu)**
  * Precompiled Header File → **pch.h**
* Make sure your source file includes:

```cpp
#include "pch.h"
```

**Why:** Precompiled headers speed up compilation. Visual Studio expects `pch.h` at the top if `/Yu` is set.

---

### 4.3 C/C++ → Language → Common Language Runtime Support

* Set to: **/clr**

**Why:** Enables **C++/CLI**, allowing you to expose native OCCT handles to C#.

---

### 4.4 Linker → General → Additional Library Directories

* Path:

```
$(SolutionDir)OpenCascade\win64\vc14\lib;%(AdditionalLibraryDirectories)
```

* Explanation:

  * Tells linker where to find OCCT `.lib` files.

---

### 4.5 Linker → Input → Additional Dependencies

* Add all required libraries:

```
TKernel.lib
TKMath.lib
TKG2d.lib
TKG3d.lib
TKBRep.lib
TKGeomBase.lib
TKGeomAlgo.lib
TKTopAlgo.lib
TKPrim.lib
TKV3d.lib
TKOpenGl.lib
TKService.lib
TKMesh.lib
opengl32.lib
glu32.lib
TKBool.lib
TKBO.lib
TKShHealing.lib
```

**Why:** These are **OCCT static libraries** your DLL depends on. `opengl32.lib` and `glu32.lib` are for OpenGL rendering.

---

## 5️⃣ Optional: Enable C++/CLI for WPF interop

* Make sure your **OCCBridge** project exposes managed classes:

```cpp
public ref class OCCWrapper
{
public:
    void Initialize();
};
```

* Build → you’ll get `OCCBridge.dll`
* Reference it in your **Potato WPF** project → call native OCCT functions safely.

---

### 1️⃣ Add the required assembly reference

1. In **Solution Explorer**, right-click your WPF project → **Add** → **Reference…**
2. In the **Reference Manager** window:

   * Go to **Assemblies → Framework**
   * Check these two:

     * `WindowsFormsIntegration`
     * `System.Windows.Forms`
3. Click **OK**.

> `System.Windows.Forms` is needed for WinForms controls.
> `WindowsFormsIntegration` is needed for `WindowsFormsHost`.

---

### 2️⃣ Clean and rebuild

After adding references:

1. Right-click solution → **Clean Solution**
2. Right-click solution → **Rebuild Solution**

---

### 3️⃣ Correct the XAML namespace

Your XAML namespace should match the assemblies you referenced:

```xml
xmlns:wf="clr-namespace:System.Windows.Forms;assembly=System.Windows.Forms"
xmlns:wfi="clr-namespace:System.Windows.Forms.Integration;assembly=WindowsFormsIntegration"
```

✅ This is correct if you added the references above.

---

### 4️⃣ Use `WindowsFormsHost` in XAML

Now your `WindowsFormsHost` should be recognized:

```xml
<wfi:WindowsFormsHost x:Name="OcHost" HorizontalAlignment="Stretch" VerticalAlignment="Stretch"/>
```

---

✅ **Tips:**

1. Keep **all paths relative** (`$(SolutionDir)`), not absolute, for portability.
2. Make sure **C++/CLI** is enabled before building.
3. If you get errors like `/clr and /EHs incompatible`, check **Project Properties → C/C++ → Code Generation → Exception Handling**.
4. Always include `pch.h` if `/Yu` is used.

---



# OLD Version

## **1️⃣ Folder structure**

We are assuming your solution looks like this:

```
PotatoProject/
├─ Potato/                <- WPF project
├─ OCCBridge/             <- C++/CLI project (builds DLL)
├─ OpenCascade/           <- OCCT headers & libs
│  ├─ inc/                <- header files like WNT_Window.hxx
│  └─ win64/vc14/lib/     <- OCCT .lib files
```

**Why this structure matters:**

* We will use **relative paths** from the solution folder so your CI builds on GitHub Actions can find headers/libs. Absolute paths like `C:\Projects\GitHub\OCCBridge.inc` will break in CI.

---

## **2️⃣ Create the OCCBridge C++/CLI project**

1. In Visual Studio, **right-click solution → Add → New Project → Visual C++ → CLR → Class Library (.NET Framework)**.
2. Name it `OCCBridge`.
3. Select `.NET Framework 4.8` (matches your WPF project).
4. Visual Studio will generate `OCCBridge.h` and `OCCBridge.cpp`.

---

## **3️⃣ Copy your code**

* Replace the generated `OCCBridge.h` and `OCCBridge.cpp` with the code you provided (`Potato` class + `ViewerHandle` class).
* Make sure `pch.h` is used if you’re using precompiled headers.

---

## **4️⃣ Configure C++/CLI project properties**

Open **OCCBridge properties → Configuration Properties**:

---

### **4.1 C/C++ → General → Additional Include Directories**

Set the relative path to OCCT headers:

```
$(SolutionDir)OpenCascade\inc;%(AdditionalIncludeDirectories)
```

**Explanation:**

* `$(SolutionDir)` = root of your solution.
* `OpenCascade\inc` = folder containing `WNT_Window.hxx` and other OCCT headers.
* `%(AdditionalIncludeDirectories)` preserves default includes.

> This ensures that `#include <WNT_Window.hxx>` works both locally and in CI.

---

### **4.2 C/C++ → General → Precompiled Headers**

If you use `pch.h`, ensure:

* `Precompiled Header → Use (/Yu)`
* `Precompiled Header File → pch.h`

This matches your code.

---

### **4.3 C/C++ → Language → Common Language Runtime Support**

* Set to: **/clr**
* This enables **C++/CLI** so you can expose native OCCT handles to C#.

---

### **4.4 Linker → General → Additional Library Directories**

Set the relative path to OCCT `.lib` files:

```
$(SolutionDir)OpenCascade\win64\vc14\lib;%(AdditionalLibraryDirectories)
```

---

### **4.5 Linker → Input → Additional Dependencies**

Add all required OCCT libraries (for your code):

```
TKV3d.lib;TKOpenGl.lib;TKernel.lib;TKG3d.lib;TKG2d.lib;TKMath.lib;
TKBRep.lib;TKGeomBase.lib;TKGeomAlgo.lib;TKTopAlgo.lib;TKPrim.lib;%(AdditionalDependencies)
```

**Explanation:** These are the static libraries for OCCT that your DLL needs to link.

---

### **4.6 General → Target Extension**

* Keep it `.dll` (since you want a DLL for WPF).

---

### **4.7 General → Output Directory**

* Recommended: `$(SolutionDir)x64\$(Configuration)\`
* This keeps all builds organized under solution folder, compatible with WPF reference paths.

---

## **5️⃣ Build the DLL**

1. Right-click `OCCBridge` → **Build**.
2. If all paths are correct, it should produce:

```
x64\Debug\OCCBridge.dll
x64\Debug\OCCBridge.pdb
```

**Check:** If `OCCBridge.dll` is missing, your includes or library paths are incorrect.

---

## **6️⃣ Reference OCCBridge.dll in WPF project**

1. Copy `x64\Debug\OCCBridge.dll` to a folder relative to your WPF project, e.g., `PotatoProject\Libs\OCCBridge.dll`.
2. In WPF project (`Potato.csproj`):

```xml
<ItemGroup>
    <Reference Include="JwwControl">
      <HintPath>..\x64\Debug\JwwControl.dll</HintPath>
    </Reference>
    <Reference Include="OCCBridge">
      <HintPath>Libs\OCCBridge.dll</HintPath>
    </Reference>
    <Reference Include="OCControl">
      <HintPath>..\x64\Debug\OCControl.dll</HintPath>
    </Reference>
  </ItemGroup>
```

**Explanation:**

* `HintPath` is **relative to WPF project**.
* GitHub Actions will be able to resolve the reference because it uses relative paths.

---

## **7️⃣ CI (GitHub Actions) Notes**

* Include `OpenCascade/` in repo or download OCCT in CI before build.
* The project uses relative paths like `$(SolutionDir)OpenCascade\inc`. CI runners will find them correctly.
* Ensure you **push the DLL reference folder** (`Libs\OCCBridge.dll`) if you want prebuilt DLL usage, or rebuild OCCBridge in CI.

---

## ✅ **Summary of Why Each Step Matters**

| Step                       | Why                                              |
| -------------------------- | ------------------------------------------------ |
| Relative Include/Lib paths | Absolute paths break on other machines or CI.    |
| /clr (C++/CLI)             | Needed to expose native OCCT types to C# in WPF. |
| Output Directory           | Keep DLLs organized for easy WPF references.     |
| Additional Dependencies    | Links OCCT native code to your DLL.              |
| HintPath in WPF            | Ensures WPF project knows where DLL is.          |

---

If you want, I can make a **ready-to-use `.vcxproj` template** for OCCBridge that already has:

* Relative OCCT include/lib paths
* /clr settings
* Precompiled header
* Outputs directly into `x64\Debug\`

So you can just drop it into your solution and build.

---

# Create a **ready-to-use `OCCBridge.vcxproj` template** that you can drop into your solution. 

It will include:

* **C++/CLI `/clr` support**
* **Precompiled header `pch.h`**
* **Relative include/lib paths for OpenCASCADE**
* **Outputs to `x64\Debug` or `x64\Release`**
* **Produces `OCCBridge.dll`** that can be referenced in your WPF project

---

### **OCCBridge.vcxproj Template**

```xml
<?xml version="1.0" encoding="utf-8"?>
<Project DefaultTargets="Build" xmlns="http://schemas.microsoft.com/developer/msbuild/2003">

  <!-- Project general properties -->
  <ItemGroup Label="ProjectConfigurations">
    <ProjectConfiguration Include="Debug|x64">
      <Configuration>Debug</Configuration>
      <Platform>x64</Platform>
    </ProjectConfiguration>
    <ProjectConfiguration Include="Release|x64">
      <Configuration>Release</Configuration>
      <Platform>x64</Platform>
    </ProjectConfiguration>
  </ItemGroup>

  <PropertyGroup Label="Globals">
    <ProjectGuid>{YOUR-GUID-HERE}</ProjectGuid>
    <Keyword>ManagedCProj</Keyword>
    <RootNamespace>OCCBridge</RootNamespace>
    <WindowsTargetPlatformVersion>10.0</WindowsTargetPlatformVersion>
  </PropertyGroup>

  <Import Project="$(VCTargetsPath)\Microsoft.Cpp.Default.props" />

  <PropertyGroup Condition="'$(Configuration)|$(Platform)'=='Debug|x64'" Label="Configuration">
    <ConfigurationType>DynamicLibrary</ConfigurationType>
    <UseDebugLibraries>true</UseDebugLibraries>
    <PlatformToolset>v142</PlatformToolset>
    <CharacterSet>Unicode</CharacterSet>
    <CLRSupport>true</CLRSupport>
    <OutDir>$(SolutionDir)x64\Debug\</OutDir>
    <IntDir>$(SolutionDir)x64\Debug\Intermediate\</IntDir>
  </PropertyGroup>

  <PropertyGroup Condition="'$(Configuration)|$(Platform)'=='Release|x64'" Label="Configuration">
    <ConfigurationType>DynamicLibrary</ConfigurationType>
    <UseDebugLibraries>false</UseDebugLibraries>
    <PlatformToolset>v142</PlatformToolset>
    <CharacterSet>Unicode</CharacterSet>
    <CLRSupport>true</CLRSupport>
    <OutDir>$(SolutionDir)x64\Release\</OutDir>
    <IntDir>$(SolutionDir)x64\Release\Intermediate\</IntDir>
  </PropertyGroup>

  <!-- Import default props -->
  <Import Project="$(VCTargetsPath)\Microsoft.Cpp.props" />

  <!-- Include directories -->
  <ItemDefinitionGroup Condition="'$(Configuration)|$(Platform)'=='Debug|x64'">
    <ClCompile>
      <AdditionalIncludeDirectories>
        $(SolutionDir)OpenCascade\inc;%(AdditionalIncludeDirectories)
      </AdditionalIncludeDirectories>
      <PrecompiledHeader>Use</PrecompiledHeader>
      <PrecompiledHeaderFile>pch.h</PrecompiledHeaderFile>
      <RuntimeLibrary>MultiThreadedDebugDLL</RuntimeLibrary>
      <AdditionalOptions>/clr %(AdditionalOptions)</AdditionalOptions>
    </ClCompile>
    <Link>
      <AdditionalLibraryDirectories>
        $(SolutionDir)OpenCascade\win64\vc14\lib;%(AdditionalLibraryDirectories)
      </AdditionalLibraryDirectories>
      <AdditionalDependencies>
        TKV3d.lib;TKOpenGl.lib;TKernel.lib;TKG3d.lib;TKG2d.lib;TKMath.lib;
        TKBRep.lib;TKGeomBase.lib;TKGeomAlgo.lib;TKTopAlgo.lib;TKPrim.lib;%(AdditionalDependencies)
      </AdditionalDependencies>
    </Link>
  </ItemDefinitionGroup>

  <ItemDefinitionGroup Condition="'$(Configuration)|$(Platform)'=='Release|x64'">
    <ClCompile>
      <AdditionalIncludeDirectories>
        $(SolutionDir)OpenCascade\inc;%(AdditionalIncludeDirectories)
      </AdditionalIncludeDirectories>
      <PrecompiledHeader>Use</PrecompiledHeader>
      <PrecompiledHeaderFile>pch.h</PrecompiledHeaderFile>
      <RuntimeLibrary>MultiThreadedDLL</RuntimeLibrary>
      <AdditionalOptions>/clr %(AdditionalOptions)</AdditionalOptions>
    </ClCompile>
    <Link>
      <AdditionalLibraryDirectories>
        $(SolutionDir)OpenCascade\win64\vc14\lib;%(AdditionalLibraryDirectories)
      </AdditionalLibraryDirectories>
      <AdditionalDependencies>
        TKV3d.lib;TKOpenGl.lib;TKernel.lib;TKG3d.lib;TKG2d.lib;TKMath.lib;
        TKBRep.lib;TKGeomBase.lib;TKGeomAlgo.lib;TKTopAlgo.lib;TKPrim.lib;%(AdditionalDependencies)
      </AdditionalDependencies>
    </Link>
  </ItemDefinitionGroup>

  <!-- Files -->
  <ItemGroup>
    <ClInclude Include="OCCBridge.h" />
    <ClInclude Include="pch.h" />
  </ItemGroup>

  <ItemGroup>
    <ClCompile Include="OCCBridge.cpp" />
    <ClCompile Include="pch.cpp" />
  </ItemGroup>

  <Import Project="$(VCTargetsPath)\Microsoft.Cpp.targets" />
</Project>
```

---

### **8️⃣ How to use this template**

1. Replace `{YOUR-GUID-HERE}` with a new GUID (can use Visual Studio → Tools → Create GUID).
2. Place `OCCBridge.h`, `OCCBridge.cpp`, `pch.h`, `pch.cpp` in the `OCCBridge` folder.
3. Make sure your **OpenCascade folder** is inside the solution folder:

```
PotatoProject/
├─ OpenCascade/inc/
├─ OpenCascade/win64/vc14/lib/
```

4. Open this project in Visual Studio and **Build**.
5. The DLL will appear in:

```
PotatoProject/x64/Debug/OCCBridge.dll
```

6. Add reference in WPF project:

```xml
<Reference Include="OCCBridge">
  <HintPath>..\x64\Debug\OCCBridge.dll</HintPath>
</Reference>
```

✅ Done. Your WPF can now use `OCCBridge.ViewerHandle` and `OCCBridge.Potato`.

---

# Updated OCCBridge code
```cpp
#pragma once

using namespace System;

namespace OCCBridge {
    public ref class ViewerHandle
    {
    public:
        IntPtr ViewPtr;
        IntPtr ContextPtr;
    };

    public ref class Potato
    {
    public:
        static ViewerHandle^ CreateViewer(IntPtr hwnd, int width, int height);
        static void DrawBox(IntPtr contextPtr,
            double dx, double dy, double dz,  // box dimensions
            int r, int g, int b,               // box face color RGB
            double transparency,               // box face transparency (0-1)
            double edgeWidth,                  // edge thickness
            int er, int eg, int eb);           // edge color RGB

        static void FitAll(IntPtr viewPtr);
        static void UpdateView(IntPtr contextPtr);
        static void ResizeViewer(IntPtr contextPtr, int width, int height);
        static void SetBackgroundColor(IntPtr viewPtr, int r, int g, int b);

        static void StartRotation(IntPtr viewPtr, int x, int y);
        static void Rotate(IntPtr viewPtr, int x, int y);
        static void Pan(IntPtr viewPtr, int dx, int dy);
        static void Zoom(IntPtr viewPtr, double factor); // sets zoom factor
        static void ZoomAt(IntPtr viewPtr, int x, int y, double factor); // zoom around a screen point

        // 🔹 toggle methods
        static void SetWireframe(IntPtr contextPtr);
        static void SetShaded(IntPtr contextPtr);

        static void ShowAxisTriad(IntPtr contextPtr);
        static void HideAxisTriad(IntPtr contextPtr, IntPtr viewPtr);
        static void ClearAllShapes(IntPtr contextPtr);

        static void RotateBoxAroundCenter(double angleX, double angleY);

    };
}

```
```cpp
#include "pch.h"

#include "OCCBridge.h"

#include <WNT_Window.hxx>
#include <OpenGl_GraphicDriver.hxx>
#include <V3d_Viewer.hxx>
#include <V3d_View.hxx>
#include <AIS_InteractiveContext.hxx>
#include <AIS_Shape.hxx>
#include <BRepPrimAPI_MakeBox.hxx>

#include <Graphic3d_TransformPers.hxx>

#include <BRepBuilderAPI_MakeEdge.hxx>
#include <gp_Pnt.hxx>
#include <gp_Trsf.hxx>
#include <gp_Vec.hxx>

#include <TopoDS_Edge.hxx>
#include <Quantity_Color.hxx>
#include <BRepBndLib.hxx>
#include <Bnd_Box.hxx>

#include <AIS_InteractiveObject.hxx>
#include <Graphic3d_NameOfMaterial.hxx>

#include <TopExp_Explorer.hxx>
#include <BRep_Builder.hxx>
#include <TopoDS_Compound.hxx>
#include <TopAbs_ShapeEnum.hxx>

#include <TopoDS.hxx>
#include <Prs3d_Drawer.hxx>
#include <Prs3d_LineAspect.hxx>

#include <AIS_TextLabel.hxx>
#include <Graphic3d_Text.hxx>
#include <TCollection_AsciiString.hxx>
#include <vcclr.h>


using namespace OCCBridge;

static Handle(V3d_View) gView;
static Handle(AIS_InteractiveContext) gContext;
static Handle(AIS_Shape) gBox;

static Handle(AIS_Shape) gAxisX;
static Handle(AIS_Shape) gAxisY;
static Handle(AIS_Shape) gAxisZ;

static Handle(AIS_TextLabel) gLabel;


ViewerHandle^ Potato::CreateViewer(IntPtr hwnd, int width, int height)
{
    Handle(Aspect_DisplayConnection) displayConnection = new Aspect_DisplayConnection();
    Handle(OpenGl_GraphicDriver) driver = new OpenGl_GraphicDriver(displayConnection);
    Handle(V3d_Viewer) viewer = new V3d_Viewer(driver);
    viewer->SetDefaultLights();
    viewer->SetLightOn();

    gView = viewer->CreateView();
    Handle(WNT_Window) window = new WNT_Window((HWND)hwnd.ToPointer());
    gView->SetWindow(window);
    if (!window->IsMapped()) window->Map();

    gContext = new AIS_InteractiveContext(viewer);

    // 🔹 Set background to black
    gView->SetBackgroundColor(Quantity_NOC_BLACK);

    // 🔹 Force resize and redraw
    gView->MustBeResized();
    gView->Redraw();

    ViewerHandle^ handle = gcnew ViewerHandle();
    handle->ViewPtr = IntPtr(gView.get());
    handle->ContextPtr = IntPtr(gContext.get());
    return handle;
}



void Potato::DrawBox(
    System::IntPtr contextPtr,
    double dx, double dy, double dz,
    int r, int g, int b,
    double transparency,
    double edgeWidth,
    int er, int eg, int eb)
{
    Handle(AIS_InteractiveContext) context =
        static_cast<AIS_InteractiveContext*>(contextPtr.ToPointer());
    if (context.IsNull()) return;

    // Clear previous box
    if (!gBox.IsNull())
        context->Remove(gBox, Standard_True);

    // Create box
    TopoDS_Shape box = BRepPrimAPI_MakeBox(dx, dy, dz).Shape();
    gBox = new AIS_Shape(box);

    // Face color + transparency
    gBox->SetColor(Quantity_Color(r / 255.0, g / 255.0, b / 255.0, Quantity_TOC_RGB));
    gBox->SetTransparency(transparency);

    // Edge drawing
    gBox->Attributes()->SetFaceBoundaryDraw(Standard_True);
    Handle(Prs3d_LineAspect) edgeAspect = new Prs3d_LineAspect(
        Quantity_Color(er / 255.0, eg / 255.0, eb / 255.0, Quantity_TOC_RGB),
        Aspect_TOL_SOLID,
        edgeWidth
    );
    gBox->Attributes()->SetFaceBoundaryAspect(edgeAspect);

    // Display box
    context->Display(gBox, Standard_True);
    context->Redisplay(gBox, Standard_True);
    context->UpdateCurrentViewer();
    gView->Redraw();
}



void Potato::SetBackgroundColor(IntPtr viewPtr, int r, int g, int b)
{
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer());
    view->SetBackgroundColor(Quantity_Color(r / 255.0, g / 255.0, b / 255.0, Quantity_TOC_RGB));
    view->Redraw();
}

void Potato::FitAll(IntPtr viewPtr)
{
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer());
    view->FitAll();
    view->Redraw();
}

void Potato::UpdateView(IntPtr contextPtr)
{
    Handle(AIS_InteractiveContext) context = static_cast<AIS_InteractiveContext*>(contextPtr.ToPointer());
    context->UpdateCurrentViewer();
    gView->Redraw();
}

void Potato::ResizeViewer(IntPtr contextPtr, int width, int height)
{
    Handle(V3d_View) view = gView;
    if (!view.IsNull() && view->Window()->IsMapped())
    {
        view->Window()->DoResize();   // update OpenGl window size
        view->MustBeResized();        // tell OCCT view to recompute projection
        view->Redraw();
    }
}

void Potato::StartRotation(IntPtr viewPtr, int x, int y)
{
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer());
    view->StartRotation(x, y);
}

void Potato::Rotate(IntPtr viewPtr, int x, int y)
{
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer());
    view->Rotation(x, y);
    view->Redraw();
}

void Potato::Pan(IntPtr viewPtr, int dx, int dy)
{
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer());
    view->Pan(dx, dy);
    view->Redraw();
}

// set zoom factor (note: SetZoom sets the zoom factor)
void Potato::Zoom(IntPtr viewPtr, double factor)
{
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer());
    view->SetZoom(factor);     // use SetZoom instead of Zoom(...)
    view->Redraw();
}

// Zoom around a screen point (mouse position) and set zoom factor
void Potato::ZoomAt(IntPtr viewPtr, int x, int y, double factor)
{
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer());
    // Place centers the view at pixel (x,y) and applies <factor> zoom
    view->Place(x, y, factor);
    view->Redraw();
}

void Potato::SetWireframe(IntPtr contextPtr)
{
    Handle(AIS_InteractiveContext) context = static_cast<AIS_InteractiveContext*>(contextPtr.ToPointer());
    if (!context.IsNull() && !gBox.IsNull())
    {
        context->SetDisplayMode(gBox, AIS_WireFrame, Standard_True);
        context->Update(gBox, Standard_True);
        gView->Redraw();
    }
}

void Potato::SetShaded(IntPtr contextPtr)
{
    Handle(AIS_InteractiveContext) context = static_cast<AIS_InteractiveContext*>(contextPtr.ToPointer());
    if (!context.IsNull() && !gBox.IsNull())
    {
        context->SetDisplayMode(gBox, AIS_Shaded, Standard_True);
        context->Update(gBox, Standard_True);
        gView->Redraw();
    }
}


void Potato::ShowAxisTriad(IntPtr contextPtr)
{
    Handle(AIS_InteractiveContext) context = static_cast<AIS_InteractiveContext*>(contextPtr.ToPointer());
    if (context.IsNull() || gView.IsNull()) return;

    static Handle(AIS_Shape) gAxisX, gAxisY, gAxisZ;

    if (gAxisX.IsNull())
    {
        double len = 20.0;

        // Create edges for X, Y, Z axes
        TopoDS_Edge edgeX = BRepBuilderAPI_MakeEdge(gp_Pnt(0, 0, 0), gp_Pnt(len, 0, 0));
        TopoDS_Edge edgeY = BRepBuilderAPI_MakeEdge(gp_Pnt(0, 0, 0), gp_Pnt(0, len, 0));
        TopoDS_Edge edgeZ = BRepBuilderAPI_MakeEdge(gp_Pnt(0, 0, 0), gp_Pnt(0, 0, len));

        gAxisX = new AIS_Shape(edgeX);
        gAxisY = new AIS_Shape(edgeY);
        gAxisZ = new AIS_Shape(edgeZ);

        gAxisX->SetColor(Quantity_NOC_RED);
        gAxisY->SetColor(Quantity_NOC_GREEN);
        gAxisZ->SetColor(Quantity_NOC_BLUE);

        // Display the axes
        context->Display(gAxisX, Standard_True);
        context->Display(gAxisY, Standard_True);
        context->Display(gAxisZ, Standard_True);
    }

    // Get view size
    Standard_Real width = 0.0, height = 0.0; // Standard_Real = double
    gView->Size(width, height);

    // Move triad to bottom-right
    gp_Trsf trsf;
    trsf.SetTranslation(gp_Vec(width - 50, 50, 0));
    gAxisX->SetLocalTransformation(trsf);
    gAxisY->SetLocalTransformation(trsf);
    gAxisZ->SetLocalTransformation(trsf);

    // Update viewer
    context->UpdateCurrentViewer();
    gView->Redraw();
}


void Potato::HideAxisTriad(IntPtr contextPtr, IntPtr viewPtr)
{
    Handle(AIS_InteractiveContext) context = static_cast<AIS_InteractiveContext*>(contextPtr.ToPointer());
    Handle(V3d_View) view = static_cast<V3d_View*>(viewPtr.ToPointer());
    if (context.IsNull() || view.IsNull()) return;

    if (!gAxisX.IsNull()) context->Erase(gAxisX, Standard_False);
    if (!gAxisY.IsNull()) context->Erase(gAxisY, Standard_False);
    if (!gAxisZ.IsNull()) context->Erase(gAxisZ, Standard_True);

    context->UpdateCurrentViewer();
    view->Redraw();
}

void Potato::ClearAllShapes(IntPtr contextPtr)
{
    Handle(AIS_InteractiveContext) context = static_cast<AIS_InteractiveContext*>(contextPtr.ToPointer());
    if (context.IsNull()) return;

    context->EraseAll(Standard_True);
    context->UpdateCurrentViewer();
    gView->Redraw();
}

gp_Pnt GetShapeCenter(const TopoDS_Shape& shape)
{
    Bnd_Box bnd;
    BRepBndLib::Add(shape, bnd);

    Standard_Real xmin, ymin, zmin, xmax, ymax, zmax;
    bnd.Get(xmin, ymin, zmin, xmax, ymax, zmax);

    gp_Pnt center((xmin + xmax) / 2.0,
        (ymin + ymax) / 2.0,
        (zmin + zmax) / 2.0);
    return center;
}

void Potato::RotateBoxAroundCenter(double angleX, double angleY)
{
    if (gBox.IsNull()) return;

    gp_Pnt center = GetShapeCenter(gBox->Shape());

    gp_Trsf trsf;
    trsf.SetRotation(gp_Ax1(center, gp_Dir(0, 1, 0)), angleX); // rotate around Y
    gBox->SetLocalTransformation(trsf);

    gp_Trsf trsf2;
    trsf2.SetRotation(gp_Ax1(center, gp_Dir(1, 0, 0)), angleY); // rotate around X
    gBox->SetLocalTransformation(trsf2);

    gContext->Update(gBox, Standard_True);
    gView->Redraw();
}




```
