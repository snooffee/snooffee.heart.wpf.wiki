### 🚀 **Goal:** 

Replace `AIS_TextLabel` with `AIS_Shape`-based text so labels behave like model geometry and scale naturally with zoom. 

## ✅ Short answer: Do you need OCCT 7.8?

* **Recommended:** **OCCT 7.8 or newer**. The tutorial works best with 7.8+ because the `Font_BRep*` API and Visualization modules are stable there. Older versions may have different method names/overloads.
* **Must-have OCCT modules:** `Visualization`, `TKService` (Font/TK support), and **FreeType** enabled at OCCT build time if you want proper font shaping and wide unicode support.

---

# Table of contents

1. Overview & motivation
2. What changes when you use AIS\_Shape for text
3. Full working `DrawTextBatch` (copy/paste) — final version
4. Line-by-line explanation of the code
5. Step-by-step setup (build OCCT, CMake command lines, Visual Studio settings)
6. Troubleshooting checklist (ft2build.h, OpenGl header, missing libs)
7. Performance & caching recommendations
8. Optional: extrude text to a solid (3D text)
9. FAQ

---

# 1. Overview & motivation

* `AIS_TextLabel` is a screen/text overlay. It is light-weight but drawn in pixel/screen space; matching zoom to model geometry can be painful.
* `AIS_Shape` displays a real `TopoDS_Shape`. If you convert glyphs into BRep geometry, text becomes a first-class CAD object that scales, selects, and exports normally.

**Trade-offs**

* ✅ Pro: Automatic zoom scaling, selection, exportable geometry
* ❌ Con: More expensive (BRep geometry per label). Cache shapes for repeated text.

---

# 2. What changes when you use AIS\_Shape for text

* You create a `TopoDS_Shape` for each string using `Font_BRepTextBuilder` + `Font_BRepFont`.
* Wrap the `TopoDS_Shape` with `Handle(AIS_Shape)` and display via `AIS_InteractiveContext`.
* Colors, transparency, transformations are applied to the AIS\_Shape and behave like other shapes.

---

# 3. Full working `DrawTextBatch` (copy/paste)

> This is the working code you provided and confirmed compiles when OCCT is built with Font/TKService/FreeType enabled. It includes necessary includes and the `msclr` marshaler for .NET -> UTF-8.

```cpp
#include <BRepBuilderAPI_MakeWire.hxx>
#include <Font_BRepTextBuilder.hxx>
#include <Font_BRepFont.hxx>
#include <NCollection_String.hxx>
#include <Graphic3d_Text.hxx>
#include <BRepPrimAPI_MakePrism.hxx>

#include <msclr/marshal.h>
#include <msclr/marshal_cppstd.h>

using namespace msclr::interop;

void ShapeDrawer::DrawTextBatch(
    System::IntPtr viewerHandlePtr,
    array<double>^ x,
    array<double>^ y,
    array<double>^ z,
    array<System::String^>^ texts,
    array<double>^ modelHeights,
    array<double>^ rotations,
    array<int>^ r,
    array<int>^ g,
    array<int>^ b,
    array<double>^ transparency)
{
    if (viewerHandlePtr == System::IntPtr::Zero) return;

    OCCBridge::NativeViewerHandle* native =
        reinterpret_cast<OCCBridge::NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull() || native->view.IsNull()) return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    marshal_context ctx; // for PtrToStringChars etc.

    int n = texts->Length;

    for (int i = 0; i < n; ++i)
    {
        // base point where the text is anchored
        gp_Pnt basePnt(x[i], y[i], z[i]);

        // normalize / get managed text
        System::String^ managed = texts[i] == nullptr ? System::String::Empty : texts[i];
        System::String^ normalized = NormalizeText(managed);

        // convert managed wide string -> UTF-8 std::string
        std::wstring wstr = ctx.marshal_as<std::wstring>(normalized);
        int utf8len = ::WideCharToMultiByte(CP_UTF8, 0, wstr.c_str(), -1, nullptr, 0, nullptr, nullptr);
        if (utf8len <= 0) continue;
        std::string utf8;
        utf8.resize(utf8len);
        ::WideCharToMultiByte(CP_UTF8, 0, wstr.c_str(), -1, &utf8[0], utf8len, nullptr, nullptr);
        if (!utf8.empty() && utf8.back() == '\0') utf8.pop_back();

        // choose font size in MODEL UNITS (this will be the size of text in 3D)
        double fontSizeModel = 1.0;
        if (modelHeights != nullptr && i < modelHeights->Length && modelHeights[i] > 0.0)
            fontSizeModel = modelHeights[i];

        // create Font_BRepFont (use a font name and aspect)
        NCollection_String occtFontName("Arial");
        Font_BRepFont font(occtFontName, Font_FA_Regular, (Standard_Real)fontSizeModel);

        // builder
        Font_BRepTextBuilder builder;

        // placement: baseline origin at basePnt, Z-up
        gp_Ax3 placement(basePnt, gp_Dir(0, 0, 1));

        // text in OCCT type
        NCollection_String occtText(utf8.c_str());

        // H/V alignment: center both so the text is centered on basePnt
        Graphic3d_HorizontalTextAlignment hAlign = Graphic3d_HTA_CENTER;
        Graphic3d_VerticalTextAlignment   vAlign = Graphic3d_VTA_CENTER;

        TopoDS_Shape textShape;
        try {
            textShape = builder.Perform(font, occtText, placement, hAlign, vAlign);
        }
        catch (Standard_Failure& e) {
            std::cerr << "[ShapeDrawer] Font_BRepTextBuilder::Perform failed: "
                << e.GetMessageString() << std::endl;
            continue;
        }

        if (textShape.IsNull()) continue;

        // wrap into AIS_Shape
        Handle(AIS_Shape) aisText = new AIS_Shape(textShape);

        // color
        Quantity_Color qcol(
            (r != nullptr && i < r->Length ? r[i] / 255.0 : 0.5),
            (g != nullptr && i < g->Length ? g[i] / 255.0 : 0.5),
            (b != nullptr && i < b->Length ? b[i] / 255.0 : 0.5),
            Quantity_TOC_RGB
        );
        aisText->SetColor(qcol);

        // transparency
        if (transparency != nullptr && i < transparency->Length)
            aisText->SetTransparency(transparency[i]);

        // optional extra rotation (about base point Z axis)
        if (rotations != nullptr && i < rotations->Length && std::abs(rotations[i]) > 1e-6)
        {
            gp_Trsf tr;
            tr.SetRotation(gp_Ax1(basePnt, gp_Dir(0, 0, 1)), rotations[i] * M_PI / 180.0);
            aisText->SetLocalTransformation(tr);
        }

        // display and keep handle
        context->Display(aisText, Standard_False);
        native->ais2DShapes.push_back(aisText);
    }

    // after the loop
    context->UpdateCurrentViewer();
    view->Redraw();
}
```

---

# 4. Line-by-line explanation (full detail)

> I explain the key parts and why they are needed.

* `#include <msclr/marshal_cppstd.h>` and `marshal_context ctx;` — used to convert .NET `System::String^` to `std::wstring`. We then call `WideCharToMultiByte` to convert to UTF‑8 required by OCCT `NCollection_String`.

* `gp_Pnt basePnt(x[i], y[i], z[i]);` — anchor point of the text in model coordinates.

* `NCollection_String occtText(utf8.c_str());` — OCCT expects the string for fonts as `NCollection_String` (UTF‑8). Passing UTF‑8 ensures Unicode glyphs (if FreeType is enabled).

* `Font_BRepFont font(occtFontName, Font_FA_Regular, (Standard_Real)fontSizeModel);` — creates a font object describing family/aspect/height in *model units*.

* `Font_BRepTextBuilder builder; builder.Perform(font, occtText, placement, hAlign, vAlign);` — builds planar BRep outlines for the glyphs positioned by `placement` and aligned as requested. This returns `TopoDS_Shape` (wires/faces) representing the text outlines.

* `Handle(AIS_Shape) aisText = new AIS_Shape(textShape);` — wrap the BRep into an AIS object so it can be displayed by OCC's `AIS_InteractiveContext`.

* `SetColor` / `SetTransparency` — apply visual styling like any other shape. These are in model space and will follow zooms automatically.

* `SetLocalTransformation` (optional) — rotates the AIS\_Shape about a chosen axis. Note: `placement` already located the text; this step is for extra rotation.

* `context->Display(aisText, Standard_False);` — display without forcing a full redraw until the end.

* Save the handle into `native->ais2DShapes` so you can erase/modify it later.

---

# 5. Step-by-step setup: build OCCT 7.8 with fonts & visualization

### Prerequisites (Windows)

* Visual Studio 2019 or 2022 (x64 toolset)
* CMake (≥ 3.14 recommended)
* FreeType development headers & lib (for font support)
* (Optional) Tcl/Tk if you want TK-based font discovery

### CMake configure (command-line)

Open the **x64 Native Tools Command Prompt** and run (adjust paths):

```bat
mkdir C:\occt\build-7.8
cd C:\occt\build-7.8
cmake -G "Visual Studio 17 2022" -A x64 ^
  -DBUILD_MODULE_Visualization=ON ^
  -DBUILD_MODULE_TKService=ON ^
  -DUSE_FREETYPE=ON ^
  -DCMAKE_INSTALL_PREFIX=C:\occt\install-7.8 ^
  -D3RDPARTY_FREETYPE_INCLUDE_DIR_ft2build=C:/path/to/freetype/include ^
  -D3RDPARTY_FREETYPE_INCLUDE_DIR_freetype2=C:/path/to/freetype/include/freetype2 ^
  ..\occt-7.8.0
```

Then build & install:

```bat
cmake --build . --config Release --target INSTALL
```

After install you should have `C:\occt\install-7.8\inc` and `...\lib`, and `inc\OpenGl\OpenGl_GraphicDriver.hxx` should exist.

### Project settings (your app)

* **Add include**: `C:/occt/install-7.8/inc`
* **Add library dir**: `C:/occt/install-7.8/lib`
* **Link libraries**: use `find_package(OpenCASCADE)` in CMake or add libs like `TKV3d.lib`, `TKService.lib`, `TKFont.lib`, etc. If you use CMake's package config, it will set includes/libs automatically.
* **Copy DLLs**: copy required OCCT `.dll` files from `install/bin` to your app folder or add the bin path to `PATH`.

### Important: headers relocated

* Use `#include <OpenGl/OpenGl_GraphicDriver.hxx>` not the old `<OpenGl_GraphicDriver.hxx>`.

### C++/CLI notes

* Add `#include <msclr/marshal_cppstd.h>` to convert `System::String^`.
* Use `marshal_context` or `msclr::interop::marshal_as<std::wstring>`.

---

# 6. Troubleshooting checklist

**`ft2build.h` missing**

* Make sure FreeType dev headers are installed and provided to CMake with `-D3RDPARTY_FREETYPE_INCLUDE_DIR_ft2build` / `-D3RDPARTY_FREETYPE_INCLUDE_DIR_freetype2`.
* Or set `-DUSE_FREETYPE=OFF` if you don't need FreeType (then text shaping may be limited).

**`OpenGl/OpenGl_GraphicDriver.hxx` missing**

* Ensure `BUILD_MODULE_Visualization=ON` and you installed OCCT. Check `install/inc/OpenGl` exists.

**Linker errors for TK*.lib*\*

* Those libs come from modules like XCAF/TKService. Either build the modules or disable them (`-DBUILD_MODULE_XCAF=OFF`) if you don't need them. Make sure your app links against the installed `lib` directory.

**`Perform` overload not found**

* Ensure you included `<Font_BRepTextBuilder.hxx>` and `<Font_BRepFont.hxx>` and are compiling against the same OCCT header set you built.

**Unicode glyphs not showing**

* Verify OCCT was built with FreeType, and the font you pass (e.g., "Arial") is discoverable by OCCT's font system. You may need to initialize the font manager or provide font files.

---

# 7. Performance & caching

* Building text BReps can be expensive. Cache `TopoDS_Shape` or `Handle(AIS_Shape)` for identical `(string,font,size)` keys. Use `unordered_map<string, Handle(AIS_Shape)>`.
* If labels change often, consider `AIS_TextLabel` for dynamic text (but you'll need manual scaling if you want model-like zoom).

**Caching pseudocode**

```cpp
std::string key = utf8 + "|" + std::to_string(fontSizeModel);
if (cache.contains(key)) {
  aisText = cache[key];
} else {
  textShape = builder.Perform(...);
  aisText = new AIS_Shape(textShape);
  cache[key] = aisText;
}
```

---

# 8. Optional — extrude planar text into solid (3D depth)

To give thickness to text (for manufacturing / boolean ops):

1. Build `textShape` (planar wires/faces).
2. Use `BRepPrimAPI_MakePrism(textShape, gp_Vec(0,0, depth))` to create a 3D body.
3. Wrap the prism in `AIS_Shape` and display.

Note: extruding makes the geometry heavier but allows boolean operations.

---

Here’s the practical difference between the two:

### `AIS_TextLabel`

* **Purpose**: Draws *screen-rendered text* (annotations, dimensions, names).
* **Geometry**: No 3-D geometry in the model. It’s drawn by OCCT’s text engine on top of the scene.
* **Scaling**: You can have it fixed in pixels or scale with zoom (from 7.4+ with `SetZoomable()`).
* **Performance**: Very light. Each label is just a small overlay.
* **Export**: Nothing to export to STEP/IGES etc. because it’s not a real shape.

---

### `AIS_Shape`

* **Purpose**: Displays a `TopoDS_Shape` (faces, edges, wires).
* **Geometry**: Real 3-D B-rep geometry in model space.
* **Scaling**: Always in model units. Zooming in/out just makes it bigger/smaller on screen automatically because it’s real geometry.
* **Performance**: Heavier — each letter must be meshed and stored as edges/faces.
* **Export**: You can export it to STEP/IGES/OCCT shapes, do booleans, measure, etc. It’s part of the model.

---

### What you’ll actually see if you just “switch”

* If you simply replace `AIS_TextLabel` with `AIS_Shape` **without generating geometry for the letters**, nothing will be drawn — `AIS_Shape` can only display a `TopoDS_Shape`.
* To get text, you must first **convert your string into 3-D shapes** (outlines or solids for each glyph) and then wrap them in an `AIS_Shape`. OCCT does not do this automatically.
* Once you have that, your “text” behaves like any other solid or face: zoom, pan, rotate all in model units automatically. It also exports with your model.

---

### When to choose which

| Goal                                                                              | Best choice                                            |
| --------------------------------------------------------------------------------- | ------------------------------------------------------ |
| You want labels, dimensions, annotations only visible in viewer                   | `AIS_TextLabel`                                        |
| You want engraved/extruded text as part of the CAD model (for export or booleans) | `AIS_Shape` (but you must generate the shape yourself) |

---

### Typical pipeline for 3-D text as `AIS_Shape`

```cpp
TopoDS_Shape textShape = Make3DTextShape("HELLO", 10.0 /*height*/, gp_Pnt(0,0,0));
Handle(AIS_Shape) aisText = new AIS_Shape(textShape);
context->Display(aisText, Standard_True);
```

`Make3DTextShape` would use a font library (FreeType or OCCT’s Font\_BRep) to create wires/faces for each glyph.

---

### Bottom line

Changing to `AIS_Shape` will not magically solve your zooming problem unless you actually generate real 3-D geometry of each letter. Then the text behaves like a solid and scales naturally with zoom. Otherwise, for annotations the easier and intended way is to stay with `AIS_TextLabel` and use `SetZoomable(Standard_True)` (OCCT ≥ 7.4) to make it scale with zoom.

---
# Final Debugged CODE by correct Text location

## ShapeDrawer.cpp
```cpp
void ShapeDrawer::DrawTextBatch(
    System::IntPtr viewerHandlePtr,
    array<double>^ x,
    array<double>^ y,
    array<double>^ z,
    array<System::String^>^ texts,
    array<double>^ modelHeights,        // approximate model units
    array<double>^ rotations,
    array<double>^ widthFactors,
    array<int>^ r,
    array<int>^ g,
    array<int>^ b,
    array<double>^ transparency,
    double sceneScale)
{
    if (viewerHandlePtr == System::IntPtr::Zero) return;

    OCCBridge::NativeViewerHandle* native =
        reinterpret_cast<OCCBridge::NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull() || native->view.IsNull()) return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    marshal_context ctx;

    int n = texts->Length;

    for (int i = 0; i < n; ++i)
    {
        // base point in OCCT units
        gp_Pnt basePnt(
            x[i] * sceneScale,
            y[i] * sceneScale,
            z[i] * sceneScale
        );

        // normalize / get managed text
        System::String^ managed = texts[i] == nullptr ? System::String::Empty : texts[i];
        System::String^ normalized = NormalizeText(managed);

        // convert managed wide string -> UTF-8 std::string
        std::wstring wstr = ctx.marshal_as<std::wstring>(normalized);
        int utf8len = ::WideCharToMultiByte(CP_UTF8, 0, wstr.c_str(), -1, nullptr, 0, nullptr, nullptr);
        if (utf8len <= 0) continue;
        std::string utf8;
        utf8.resize(utf8len);
        ::WideCharToMultiByte(CP_UTF8, 0, wstr.c_str(), -1, &utf8[0], utf8len, nullptr, nullptr);
        if (!utf8.empty() && utf8.back() == '\0') utf8.pop_back();

        // choose font size in MODEL UNITS (this will be the size of text in 3D)
        double fontSize = 1.0;
        if (modelHeights != nullptr && i < modelHeights->Length && modelHeights[i] > 0.0)
            fontSize = modelHeights[i] * sceneScale;

        // create Font_BRepFont (use a font name and aspect)
        // Note: Font_FontAspect enumerators like Font_FA_Regular exist
        NCollection_String occtFontName("Yu Gothic UI");
        Font_BRepFont font(occtFontName, Font_FA_Regular, fontSize);

        // builder
        Font_BRepTextBuilder builder;

        // placement: baseline origin at basePnt, Z-up
        gp_Ax3 placement(basePnt, gp_Dir(0, 0, 1));

        // text in OCCT type
        NCollection_String occtText(utf8.c_str());

        // H/V alignment: center both so the text is centered on basePnt
        /*Graphic3d_HorizontalTextAlignment hAlign = Graphic3d_HTA_CENTER;
        Graphic3d_VerticalTextAlignment   vAlign = Graphic3d_VTA_CENTER;*/
        Graphic3d_HorizontalTextAlignment hAlign = Graphic3d_HTA_LEFT;   // left-aligned
        Graphic3d_VerticalTextAlignment   vAlign = Graphic3d_VTA_BOTTOM; // baseline at insertion point

        TopoDS_Shape textShape;
        try {
            // call the correct overload: (Font_BRepFont&, const NCollection_String&, const gp_Ax3&, HAlign, VAlign)
            textShape = builder.Perform(font, occtText, placement, hAlign, vAlign);
        }
        catch (Standard_Failure& e) {
            std::cerr << "[ShapeDrawer] Font_BRepTextBuilder::Perform failed: "
                << e.GetMessageString() << std::endl;
            continue;
        }

        if (textShape.IsNull()) continue;

        // wrap into AIS_Shape
        Handle(AIS_Shape) aisText = new AIS_Shape(textShape);

        // color
        Quantity_Color qcol(
            (r != nullptr && i < r->Length ? r[i] / 255.0 : 0.5),
            (g != nullptr && i < g->Length ? g[i] / 255.0 : 0.5),
            (b != nullptr && i < b->Length ? b[i] / 255.0 : 0.5),
            Quantity_TOC_RGB
        );
        aisText->SetColor(qcol);

        // transparency
        if (transparency != nullptr && i < transparency->Length)
            aisText->SetTransparency(transparency[i]);

        // Rotation (degrees)
        if (rotations != nullptr && i < rotations->Length && std::abs(rotations[i]) > 1e-6)
        {
            gp_Trsf tr;
            tr.SetRotation(gp_Ax1(basePnt, gp_Dir(0, 0, 1)), rotations[i] * M_PI / 180.0);
            aisText->SetLocalTransformation(tr);
        }

        // Width factor (DXF 41)
        if (widthFactors != nullptr && i < widthFactors->Length && std::abs(widthFactors[i] - 1.0) > 1e-6)
        {
            gp_Trsf trScale;
            trScale.SetScale(basePnt, widthFactors[i]);
            aisText->SetLocalTransformation(trScale);
        }


        // display and keep handle
        context->Display(aisText, Standard_False);
        native->ais2DShapes.push_back(aisText);
    }

    // after the loop
    context->UpdateCurrentViewer();
    view->Redraw();
}

```
### ReadDxfForm.Designer.cs
```csharp
public async Task Load_DXF(string filePath)
{
    if (viewer == null) return; // viewer not ready yet

    if (string.IsNullOrEmpty(filePath) || !File.Exists(filePath)) return;

    // parse on background thread
    var (linesList, circlesList, textsListRaw) = await Task.Run(() => ParseDxfEntities(filePath));

    // make sure viewer is present
    if (viewer == null || viewer.NativeHandle == IntPtr.Zero) return;

    // Clear existing shapes
    if (viewer?.NativeHandle != IntPtr.Zero)
        ClearAllShapes(viewer.NativeHandle);

    _dxfShapeDict.Clear(); // <— clear previous IDs

    const int batchSize = 5000;

    // Draw lines in batches
    var lineBatch = new List<(double x1, double y1, double x2, double y2, int color, string lineType)>(batchSize);
    foreach (var line in linesList)
    {
        lineBatch.Add(line);
        if (lineBatch.Count >= batchSize)
        {
            DrawLineBatch(lineBatch);
            lineBatch.Clear();
            await Task.Yield();
        }
    }
    if (lineBatch.Count > 0) DrawLineBatch(lineBatch);

    // 5️⃣ Draw circles in batches
    var circleBatch = new List<(double cx, double cy, double r, int color, string lineType)>(batchSize);
    foreach (var circle in circlesList)
    {
        circleBatch.Add(circle);
        if (circleBatch.Count >= batchSize)
        {
            DrawCircleBatch(circleBatch);
            circleBatch.Clear();
            await Task.Yield();
        }
    }
    if (circleBatch.Count > 0) DrawCircleBatch(circleBatch);

    // --- Prepare Texts for DrawTextBatch ---
    if (textsListRaw != null && textsListRaw.Count > 0 && viewer?.NativeHandle != IntPtr.Zero)
    {
        int n = textsListRaw.Count;

        double[] x = textsListRaw.Select(t => t.x).ToArray();
        double[] y = textsListRaw.Select(t => t.y).ToArray();
        double[] z = new double[n]; // 2D DXF, Z = 0
        /********** make sure the source file of DXF was save as UTF-8 *****/
        string[] textVals = textsListRaw.Select(t => t.value ?? "").ToArray();

        // Clamp text height to safe range (OCCT friendly)
        //double[] heights = textsListRaw.Select(t => Math.Min(Math.Max(t.height, 4.0), 20.0)).ToArray();
        double[] heights = textsListRaw.Select(t => t.height).ToArray();
        double[] rotations = textsListRaw.Select(t => t.rotation).ToArray();

        // Default width factor = 1.0
        double[] widthFactors = Enumerable.Repeat(1.0, n).ToArray();

        // DXF color index -> RGB (simple mapping)
        var rgbList = textsListRaw.Select(t => AcadColorToRgb(t.color)).ToArray();
        int[] r = rgbList.Select(c => (int)c.r).ToArray();
        int[] g = rgbList.Select(c => (int)c.g).ToArray();
        int[] b = rgbList.Select(c => (int)c.b).ToArray();

        double[] transparency = new double[n]; // opaque

        ShapeDrawer.DrawTextBatch(
            viewer.NativeHandle,
            x, y, z,
            textVals,
            heights,
            rotations,
            widthFactors,
            r, g, b,
            transparency,
            1.0 // scene scale
        );
    }

    if (viewer?.ViewPtr != IntPtr.Zero)
    {
        // Make sure FitAll runs on UI thread and after host layout
        await Application.Current.Dispatcher.InvokeAsync(async () =>
        {
            ResizeViewer(viewer.NativeHandle, this.Width, this.Height);

            // ✅ reset camera to +Z, no twist, fit all
            OCCBridge.ViewHelper.ResetView(viewer.ViewPtr);

            SetShaded(viewer.NativeHandle);

            var title = (string)Application.Current.Resources["str_sousahouhou"];
            viewModelSousahouhou = new EnvViewModel<EnvSousahouhouModel>(title);
            var data = await viewModelSousahouhou.LoadModelAsync((Expression<Func<EnvSousahouhouModel, bool>>)(x => x.Title == title));
            if (data is null) return;
            Attach(HostPanel, viewer, data.First());
        });

    }

    // 8️⃣ Final info
    //MessageBox.Show($"Parsed: {linesList.Count} LINE(s), {circlesList.Count} CIRCLE(s), {textsListRaw.Count} TEXT(s).");
}
```