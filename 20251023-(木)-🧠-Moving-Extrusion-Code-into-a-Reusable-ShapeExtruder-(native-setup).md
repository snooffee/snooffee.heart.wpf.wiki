# 🧭 TUTORIAL: Moving Extrusion Code into a Reusable `ShapeExtruder` Class in C++ (OpenCascade)

## 🎯 GOAL

We’ll take this code (currently inside `MouseHandler.cpp`):

```cpp
bool ExtrudeWireAndDisplayPreview(const Handle(AIS_InteractiveContext)& context) { ... }
bool ExtrudeWireAndDisplayFinal(const Handle(AIS_InteractiveContext)& context, int finalHeight) { ... }
```

and move it into a **new class** called `ShapeExtruder`.

This new class will:

* Hold a pointer to your existing `NativeViewerHandle`
* Contain those two functions as **member methods**
* Allow reuse anywhere — for example, from `MouseHandler`, `KeyboardHandler`, or other tools

---

## 🧩 Step 1 — Why Move This Code?

Right now, your functions:

* Depend on `native` (a global variable)
* Are duplicated or hard to reuse
* Mix geometry logic (extrusion) with event handling (mouse)

By moving them into `ShapeExtruder`, you:
✅ Make your code **modular**
✅ Avoid global variables
✅ Make it easy to reuse extrusion logic later

---

## ⚙️ Step 2 — Create the New Files

Create two new files in your project:

```
ShapeExtruder.h
ShapeExtruder.cpp
```

Make sure they are in the same folder as your other C++ source files (e.g., `MouseHandler.cpp`).

---

## 🧱 Step 3 — Define the Class (ShapeExtruder.h)

Here’s the complete and **well-commented** header file:

```cpp
#pragma once

// --- OpenCascade Includes ---
#include <TopoDS_Wire.hxx>
#include <TopoDS_Shape.hxx>
#include <TopoDS_Face.hxx>
#include <BRepPrimAPI_MakePrism.hxx>
#include <BRepBuilderAPI_MakeFace.hxx>
#include <AIS_Shape.hxx>
#include <AIS_InteractiveContext.hxx>
#include <Quantity_Color.hxx>
#include <gp_Vec.hxx>

// --- STL Includes ---
#include <iostream>

// --- Include your existing NativeViewerHandle ---
#include "NativeViewerHandle.h"

// ---------------------------------------------------------------------------
// 🧱 CLASS: ShapeExtruder
// ---------------------------------------------------------------------------
// Purpose:
//    Encapsulates wire extrusion logic — preview + finalization.
//    Can be reused by MouseHandler, Menu commands, etc.
// ---------------------------------------------------------------------------

class ShapeExtruder
{
public:
    // 👷 Constructor: takes a pointer to your native viewer handle
    explicit ShapeExtruder(OCCBridge::NativeViewerHandle* nativeHandle);

    // 🧩 Displays a *temporary preview* of the extrusion
    bool ExtrudeWireAndDisplayPreview(const Handle(AIS_InteractiveContext)& context);

    // 🧱 Creates the *final* extrusion and displays it
    bool ExtrudeWireAndDisplayFinal(const Handle(AIS_InteractiveContext)& context, int finalHeight);

private:
    // Reference to your OCCBridge native data
    OCCBridge::NativeViewerHandle* native;
};
```

---

## ⚙️ Step 4 — Implement the Class (ShapeExtruder.cpp)

```cpp
#include "pch.h"  // ✅ required if your project uses precompiled headers
#include "ShapeExtruder.h"

using namespace OCCBridge;

// ---------------------------------------------------------------------------
// Constructor
// ---------------------------------------------------------------------------
ShapeExtruder::ShapeExtruder(NativeViewerHandle* nativeHandle)
    : native(nativeHandle)
{
    // Save a pointer to your viewer handle so you can access context, wire, etc.
}

// ---------------------------------------------------------------------------
// PREVIEW EXTRUSION — called while dragging the mouse
// ---------------------------------------------------------------------------
bool ShapeExtruder::ExtrudeWireAndDisplayPreview(const Handle(AIS_InteractiveContext)& context)
{
    // 1️⃣ Attempt to create a face from the active wire
    BRepBuilderAPI_MakeFace makeFace(native->activeWire);
    TopoDS_Shape previewSolid;

    if (makeFace.IsDone()) {
        // ✅ Successful: build from a face
        TopoDS_Face face = makeFace.Face();
        previewSolid = BRepPrimAPI_MakePrism(face, gp_Vec(0, 0, native->currentExtrudeHeight));
    }
    else {
        // ⚠️ Fallback: extrude the wire directly
        previewSolid = BRepPrimAPI_MakePrism(native->activeWire, gp_Vec(0, 0, native->currentExtrudeHeight));
    }

    // 2️⃣ Validate the result
    if (previewSolid.IsNull()) {
        std::cout << "❌ Extrusion preview failed!" << std::endl;
        return false;
    }

    // 3️⃣ Create an AIS_Shape for visual preview
    native->extrudePreviewShape = new AIS_Shape(previewSolid);
    native->extrudePreviewShape->SetColor(Quantity_NOC_PINK);   // 🎨 Pink = preview
    native->extrudePreviewShape->SetTransparency(0.0);
    native->extrudePreviewShape->SetDisplayMode(AIS_Shaded);

    // 4️⃣ Display in the viewer
    context->Display(native->extrudePreviewShape, Standard_False);

    return true;
}

// ---------------------------------------------------------------------------
// FINAL EXTRUSION — called on mouse release
// ---------------------------------------------------------------------------
bool ShapeExtruder::ExtrudeWireAndDisplayFinal(const Handle(AIS_InteractiveContext)& context, int finalHeight)
{
    BRepBuilderAPI_MakeFace makeFace(native->activeWire);
    TopoDS_Shape solid;

    if (makeFace.IsDone())
        solid = BRepPrimAPI_MakePrism(makeFace.Face(), gp_Vec(0, 0, finalHeight));
    else
        solid = BRepPrimAPI_MakePrism(native->activeWire, gp_Vec(0, 0, finalHeight));

    // 🧱 Wrap it in an AIS_Shape
    Handle(AIS_Shape) aisSolid = new AIS_Shape(solid);
    aisSolid->SetColor(Quantity_NOC_ORANGE);  // Orange = finalized
    aisSolid->SetDisplayMode(AIS_Shaded);
    context->Display(aisSolid, Standard_True);

    std::cout << "✅ Extrusion finalized. Height: " << finalHeight << std::endl;

    // 🧹 Clear preview and wire references
    native->extrudePreviewShape.Nullify();
    native->activeWire.Nullify();

    return true;
}
```

---

## 🖱️ Step 5 — Use It in Your MouseHandler

Now that the logic has been moved, your mouse events become **cleaner and shorter**.

Here’s how to use `ShapeExtruder` from `MouseHandler`:

```cpp
#include "ShapeExtruder.h"
using namespace OCCBridge;

void MouseHandler::OnMouseMove(IntPtr viewerHandlePtr, int x, int y, int h)
{
    auto* native = reinterpret_cast<OCCBridge::NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->view.IsNull() || native->context.IsNull())
        return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    // 🧱 If extrusion is active, show preview
    if (native->isExtrudingActive)
    {
        int dy = y - native->lastMouseY;
        native->currentExtrudeHeight = -dy * 1.0;

        if (native->currentExtrudeHeight == 0)
            return view->Redraw();

        if (!native->extrudePreviewShape.IsNull())
            context->Remove(native->extrudePreviewShape, Standard_False);

        // ✅ Reuse our ShapeExtruder class
        ShapeExtruder extruder(native);
        extruder.ExtrudeWireAndDisplayPreview(context);

        view->Redraw();
    }
}

void MouseHandler::OnMouseUp(IntPtr viewerHandlePtr, int x, int y, int h, int w)
{
    auto* native = reinterpret_cast<OCCBridge::NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native)
        return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    if (native->isExtrudingActive)
    {
        native->isExtrudingActive = false;

        if (!native->extrudePreviewShape.IsNull())
            context->Remove(native->extrudePreviewShape, Standard_False);

        // ✅ Reuse again for final extrusion
        ShapeExtruder extruder(native);
        extruder.ExtrudeWireAndDisplayFinal(context, native->currentExtrudeHeight);

        view->Redraw();
    }
}
```

---

## 🧠 Step 6 — Why This Is Better

| Before (Old Code)                             | After (New Class)                               |
| --------------------------------------------- | ----------------------------------------------- |
| Two large functions inside `MouseHandler.cpp` | Clean reusable class `ShapeExtruder`            |
| Global `native` variable                      | Proper class dependency injection               |
| Hard to maintain                              | Easy to extend (undo, redo, color change, etc.) |
| Code duplication                              | Single source of truth for extrusion logic      |

---

## 🧩 Step 7 — Reuse Example

You can now use extrusion **anywhere**, e.g. from a toolbar command:

```cpp
void OnExtrudeCommand(NativeViewerHandle* native)
{
    ShapeExtruder extruder(native);
    extruder.ExtrudeWireAndDisplayFinal(native->context, 200);
}
```

---

## 🏁 Summary

✅ You successfully **moved**:

* `ExtrudeWireAndDisplayPreview()`
* `ExtrudeWireAndDisplayFinal()`

from your main file into a **new reusable class** `ShapeExtruder`.

Your architecture now looks like this:

```
NativeViewerHandle.h  →  Viewer data & handles
ShapeExtruder.h/.cpp  →  Handles extrusion logic
MouseHandler.cpp      →  Handles user input, uses ShapeExtruder
```

This separation makes your OpenCascade project **cleaner, modular, and maintainable**.

---

# 🥔Code
## ShapeExtruder.h
```cpp
#pragma once
#include <TopoDS_Wire.hxx>
#include <TopoDS_Shape.hxx>
#include <TopoDS_Face.hxx>
#include <BRepPrimAPI_MakePrism.hxx>
#include <BRepBuilderAPI_MakeFace.hxx>
#include <AIS_Shape.hxx>
#include <AIS_InteractiveContext.hxx>
#include <iostream>
#include <gp_Vec.hxx>

// Forward declare the handle inside OCCBridge namespace to match its real definition
namespace OCCBridge {
    struct NativeViewerHandle;
}

class ShapeExtruder
{
public:
    explicit ShapeExtruder(OCCBridge::NativeViewerHandle* nativeHandle);

    bool ExtrudeWireAndDisplayPreview(const Handle(AIS_InteractiveContext)& context);
    bool ExtrudeWireAndDisplayFinal(const Handle(AIS_InteractiveContext)& context, int finalHeight);

    /// <summary>
    /// Extrudes a wire or edge to a solid and displays it in the 3D viewer.
    /// </summary>
    /// <param name="context">AIS interactive context</param>
    /// <param name="wire">Wire or wire-built shape to extrude</param>
    /// <param name="height">Extrusion height (default 300.0)</param>
    /// <returns>true if successful</returns>
    static bool ExtrudeWireAndDisplay(const Handle(AIS_InteractiveContext)& context,
        const TopoDS_Wire& wire,
        Standard_Real height = 50.0)
    {
        if (wire.IsNull()) {
            std::cout << "? Wire is null. Cannot extrude." << std::endl;
            return false;
        }

        // Try to make a face from the wire
        BRepBuilderAPI_MakeFace makeFace(wire);
        TopoDS_Shape solid;

        if (makeFace.IsDone()) {
            TopoDS_Face face = makeFace.Face();
            solid = BRepPrimAPI_MakePrism(face, gp_Vec(0, 0, height));
        }
        else {
            std::cout << "?? Failed to create face from wire. Extruding the wire directly." << std::endl;
            solid = BRepPrimAPI_MakePrism(wire, gp_Vec(0, 0, height));
        }

        if (solid.IsNull()) {
            std::cout << "? Extrusion failed!" << std::endl;
            return false;
        }

        // Display in shaded mode
        Handle(AIS_Shape) aisSolid = new AIS_Shape(solid);
        aisSolid->SetDisplayMode(AIS_Shaded);
        context->Display(aisSolid, Standard_True);

        std::cout << "?? Extrusion successful." << std::endl;
        return true;
    }


private:
    OCCBridge::NativeViewerHandle* native;
};

```

## ShapeExtruder.cpp
```cpp
#include "pch.h"                     // Required for Visual Studio precompiled headers
#include "ShapeExtruder.h"
#include "NativeViewerHandle.h"

#include <Quantity_Color.hxx>
#include <AIS_Shape.hxx>
#include <BRepBuilderAPI_MakeFace.hxx>
#include <BRepPrimAPI_MakePrism.hxx>
#include <iostream>

using namespace OCCBridge;

ShapeExtruder::ShapeExtruder(NativeViewerHandle* nativeHandle)
    : native(nativeHandle)
{
}

bool ShapeExtruder::ExtrudeWireAndDisplayPreview(const Handle(AIS_InteractiveContext)& context)
{
    BRepBuilderAPI_MakeFace makeFace(native->activeWire);
    TopoDS_Shape previewSolid;

    if (makeFace.IsDone())
    {
        TopoDS_Face face = makeFace.Face();
        previewSolid = BRepPrimAPI_MakePrism(face, gp_Vec(0, 0, native->currentExtrudeHeight));
    }
    else
    {
        previewSolid = BRepPrimAPI_MakePrism(native->activeWire, gp_Vec(0, 0, native->currentExtrudeHeight));
    }

    if (previewSolid.IsNull())
    {
        std::cout << "Extrusion failed!" << std::endl;
        return false;
    }

    native->extrudePreviewShape = new AIS_Shape(previewSolid);
    native->extrudePreviewShape->SetColor(Quantity_NOC_PINK);
    native->extrudePreviewShape->SetTransparency(0.0);
    native->extrudePreviewShape->SetDisplayMode(AIS_Shaded);
    context->Display(native->extrudePreviewShape, Standard_False);

    return true;
}

bool ShapeExtruder::ExtrudeWireAndDisplayFinal(const Handle(AIS_InteractiveContext)& context, int finalHeight)
{
    BRepBuilderAPI_MakeFace makeFace(native->activeWire);
    TopoDS_Shape solid;

    if (makeFace.IsDone())
        solid = BRepPrimAPI_MakePrism(makeFace.Face(), gp_Vec(0, 0, finalHeight));
    else
        solid = BRepPrimAPI_MakePrism(native->activeWire, gp_Vec(0, 0, finalHeight));

    Handle(AIS_Shape) aisSolid = new AIS_Shape(solid);
    aisSolid->SetColor(Quantity_NOC_ORANGE);
    aisSolid->SetDisplayMode(AIS_Shaded);
    context->Display(aisSolid, Standard_True);

    std::cout << "✅ Extrusion finalized. Height: " << finalHeight << std::endl;

    native->extrudePreviewShape.Nullify();
    native->activeWire.Nullify();

    return true;
}

```

## Usage at MouseHandler.cpp
```cpp
ShapeExtruder extruder(native);
extruder.ExtrudeWireAndDisplayPreview(context);
```
```cpp
// Finalize solid
double finalHeight = native->currentExtrudeHeight;
ShapeExtruder extruder(native);
extruder.ExtrudeWireAndDisplayFinal(context, finalHeight);
```