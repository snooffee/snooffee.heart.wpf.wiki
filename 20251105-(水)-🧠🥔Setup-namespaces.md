# Tutorial — Convert your helpers into namespaces, why it helps, and how to *use* them (deep, practical, with lots of icons)

Nice request — you’re doing the right thing by organizing code with namespaces. Below I’ll walk you through **how to convert your classes/helpers into `namespace` form**, explain **benefits**, show **exact header + cpp patterns**, show **how to expose things to C#** (C++/CLI wrapper), explain **common pitfalls & linker problems**, and show **usage examples** in C++ and C#. I’ll include lots of small icons to make the concepts easy to skim.

---

## 🔎 Big picture: why use namespaces here (short)

* 🧭 **Logical grouping**: namespace groups related free functions (GeometryHelper, MouseHelper, etc.) without forcing a class.
* ⚖️ **Separation of concerns**: native OCCT code remains native; managed wrappers (C++/CLI `ref class`) sit on top for C# interop.
* 🧼 **Cleaner API**: `OCCBridge::GeometryHelper::Apply...()` rather than multiple global functions.
* ⚡ **Fewer runtime indirections**: free functions in namespace are plain native functions (no VTable overhead).
* 🔒 **Control visibility**: keep heavy template/native code out of CLR-visible types.

---

# 1) Quick rules & decisions — when to use what 🛠️

* Use a **namespace of free functions** when the functions are purely native and don’t need object state.
  Example: `namespace OCCBridge::GeometryHelper { gp_Vec ComputeNormal(...); }`
* Use a **class (public ref class)** only when you need C# access to methods or state, or you want to call `using static` from C#.
  Example: `public ref class ViewHelperPublic { static void ResetView(System::IntPtr viewPtr); }`
* Keep **native-only helpers** (templates, heavy OCCT types) inside native namespaces. Wrap only the minimal entry points for C#.

---

# 2) Compatible header + cpp patterns (safe for older compilers) ✅

> Note: use nested `namespace` blocks instead of `namespace A::B` if your project might be set to pre-C++17.

### Recommended header pattern (example: `GeometryHelper.h`)

```cpp
#pragma once
#include <gp_Pnt.hxx>
#include <gp_Vec.hxx>
#include <gp_Trsf.hxx>
#include <TopoDS_Face.hxx>
#include <TopoDS_Shape.hxx>
#include <AIS_InteractiveContext.hxx>
#include <V3d_View.hxx>

namespace OCCBridge {
    struct NativeViewerHandle;

    namespace GeometryHelper {
        gp_Vec ComputeNormal(const TopoDS_Face& face);
        gp_Trsf ComputeFaceToFaceMate(const gp_Pnt& p1, const gp_Vec& n1,
                                      const gp_Pnt& p2, const gp_Vec& n2);
        void ApplyTransformationToShape(TopoDS_Shape& shape, const gp_Trsf& transform);
        void ApplyLocalTransformationToShape(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context);
        // ... other declarations ...
    } // namespace GeometryHelper
} // namespace OCCBridge
```

### Recommended implementation pattern (example: `GeometryHelper.cpp`)

```cpp
#include "GeometryHelper.h"
#include <BRepAdaptor_Surface.hxx>
#include <GeomLProp_SLProps.hxx>

namespace OCCBridge {
namespace GeometryHelper {

gp_Vec ComputeNormal(const TopoDS_Face& face)
{
    // ... implementation ...
}

gp_Trsf ComputeFaceToFaceMate(const gp_Pnt& p1, const gp_Vec& n1,
                              const gp_Pnt& p2, const gp_Vec& n2)
{
    // ... implementation ...
}

// ... rest of functions ...

} // namespace GeometryHelper
} // namespace OCCBridge
```

**Why this pattern?**

* The header and cpp use the *same* fully-qualified namespace: `OCCBridge::GeometryHelper`.
* This prevents symbol mismatch (unresolved tokens) and keeps code compatible with older compilers.

---

# 3) Converting an existing `class` to `namespace` — step-by-step ⚙️

Suppose you had `class GeometryHelper { static ... }` in header.

1. Replace the `class` declaration with `namespace OCCBridge { namespace GeometryHelper { /* functions declarations */ } }`.
2. Move each `static` function signature to be plain functions in that namespace.
3. In the `.cpp` put implementations inside `namespace OCCBridge { namespace GeometryHelper { ... } }`.
4. Rebuild (Clean → Rebuild) — to avoid stale object files referencing the old class symbol.

**Important**: make sure every call site references the same namespace:

* Either `using namespace OCCBridge::GeometryHelper;` at top of a .cpp (careful about collisions),
* Or call `OCCBridge::GeometryHelper::ApplyTransformationToShape(...)`.

---

# 4) Exposing native functions to C# — the correct approach (C++/CLI wrapper) 🧩

C# cannot call free native functions in a native namespace directly. You must expose them via a **managed wrapper type (public ref class)**.

### Pattern — keep native implementation and add a tiny managed wrapper

**Native namespace (unchanged):**

```cpp
namespace OCCBridge {
namespace GeometryHelper {
    void ApplyLocalTransformationToShape(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context);
} // GeometryHelper
} // OCCBridge
```

**Managed wrapper header (`GeometryHelperPublic.h`):**

```cpp
#pragma once
#include "GeometryHelper.h" // includes NativeViewerHandle declaration
using namespace System;

namespace OCCBridge {
    public ref class GeometryHelperPublic abstract sealed
    {
    public:
        // C# friendly wrapper - takes native pointer as IntPtr
        static void ApplyLocalTransformationToShape(System::IntPtr nativePtr, System::IntPtr contextPtr);
    };
}
```

**Managed wrapper impl (`GeometryHelperPublic.cpp`):**

```cpp
#include "GeometryHelperPublic.h"
#include "NativeViewerHandle.h"

namespace OCCBridge {
    void GeometryHelperPublic::ApplyLocalTransformationToShape(IntPtr nativePtr, IntPtr contextPtr)
    {
        NativeViewerHandle* native = static_cast<NativeViewerHandle*>(nativePtr.ToPointer());
        Handle(AIS_InteractiveContext)* hContext = reinterpret_cast<Handle(AIS_InteractiveContext)*>(contextPtr.ToPointer());
        if (!native || !hContext || hContext->IsNull()) return;

        // Call native implementation
        OCCBridge::GeometryHelper::ApplyLocalTransformationToShape(native, *hContext);
    }
}
```

**Call from C#**

```csharp
using OCCBridge;

// Assume viewer.NativePtr is IntPtr to NativeViewerHandle, ctxPtr is IntPtr to Handle(AIS_InteractiveContext)
GeometryHelperPublic.ApplyLocalTransformationToShape(viewer.NativePtr, ctxPtr);
```

---

# 5) Example: ShapeBooleanOperator → namespace + wrapper 🔩

You asked to convert ShapeBooleanOperator. Two options:

* Keep a **native namespace** that implements static helper: `OCCBridge::ShapeBooleanOperator::PerformBooleanOperation(...)` (native-only).
* Provide a **managed class** to call the operations from C# (e.g. `OCCBridge::ShapeBooleanPublic` or `OCCBridge::ShapeBooleanOperator::BooleanOperator` as `ref class`).

**Native header (simpler):**

```cpp
namespace OCCBridge {
namespace ShapeBooleanOperator {
    TopoDS_Shape PerformBooleanOperation(const TopoDS_Shape& shape1, const TopoDS_Shape& shape2,
                                        NativeViewerHandle* native, const Handle(AIS_InteractiveContext)& context,
                                        const Handle(V3d_View)& view, bool& success);
    void FinalizeBooleanResult(NativeViewerHandle* native, const Handle(AIS_InteractiveContext)& context,
                               const Handle(V3d_View)& view, const TopoDS_Shape& resultShape,
                               const char* successMsg, const char* failMsg, bool success);
}
}
```

**Managed wrapper (for C#):**

```cpp
namespace OCCBridge {
    public ref class ShapeBooleanPublic abstract sealed
    {
    public:
        static IntPtr PerformBooleanOperation(IntPtr shape1Ptr, IntPtr shape2Ptr, IntPtr nativePtr, IntPtr contextPtr, IntPtr viewPtr, [Out] bool% success);
        static void FinalizeBooleanResult(IntPtr nativePtr, IntPtr contextPtr, IntPtr viewPtr, IntPtr resultShapePtr, System::String^ successMsg, System::String^ failMsg, bool success);
    };
}
```

Implementations convert `IntPtr` back to native pointers, call `OCCBridge::ShapeBooleanOperator::PerformBooleanOperation`, and convert outputs.

---

# 6) Common pitfalls & linker errors — how to debug them 🐛

### ❗ Unresolved token / undefined symbol

Symptoms: linker error similar to:

```
unresolved token "void __cdecl MouseHelper::DrawLineOverlay(...)" referenced in function ...
```

Fix checklist:

1. **Declaration / definition mismatch** — ensure both header and cpp use `namespace OCCBridge { namespace MouseHelper { ... } }` (same qualification).
2. **Rebuild fully** — Clean + Rebuild. CLR projects often need full rebuild.
3. **Mixed naming** — check you didn’t accidentally declare `namespace MouseHelper { ... }` (missing OCCBridge) in header but implemented under `namespace OCCBridge::MouseHelper` in cpp. They must match.
4. **Multiple definitions** — avoid duplicate symbols with different signatures or `extern "C"` mismatches.
5. **C++ language standard** — nested namespace syntax `namespace A::B` requires C++17; if compiler doesn’t support it, use nested blocks `namespace A { namespace B { ... } }`.
6. **Linker order / project references** — ensure the project that contains the compiled symbols is referenced and built before the consumer assembly.

---

# 7) How to call from C++ vs C# (examples) 🧾

### C++ caller (native) — call directly

```cpp
#include "GeometryHelper.h"

using namespace OCCBridge;

void foo(NativeViewerHandle* native, Handle(AIS_InteractiveContext) ctx) {
    GeometryHelper::ApplyLocalTransformationToShape(native, ctx);
}
```

or fully qualified:

```cpp
OCCBridge::GeometryHelper::ApplyLocalTransformationToShape(native, ctx);
```

### C# caller (managed) — call wrapper

Assume we created `GeometryHelperPublic` wrapper as above:

```csharp
using OCCBridge;

IntPtr nativePtr = viewer.NativePtr;      // IntPtr to NativeViewerHandle
IntPtr ctxPtr = viewer.ContextPtr;        // IntPtr to Handle(AIS_InteractiveContext)
GeometryHelperPublic.ApplyLocalTransformationToShape(nativePtr, ctxPtr);
```

To use `using static` in C#:

* The target must be a **type**, not a namespace. So you can:

```csharp
using static OCCBridge.GeometryHelperPublic; // VALID if GeometryHelperPublic is a type
```

Then call:

```csharp
ApplyLocalTransformationToShape(nativePtr, ctxPtr);
```

---

# 8) Practical tips & best practices ✅

* ✅ **Wrap only what C# needs**. Don’t expose templates or heavy native types directly to CLR.
* ✅ **Keep native code native** (namespaces) and write small, stable managed wrappers (`ref class`) with `IntPtr` for native pointers.
* ✅ **Matching signatures**: header declarations must match cpp definitions exactly (namespaces matter).
* ✅ **Namespace aliases**: in .cpp you can do `using namespace OCCBridge::GeometryHelper;` to avoid typing, but prefer the namespace block for definitions.
* ✅ **Rebuild everything** after changing namespace or symbol names.
* ✅ **Document the wrapper** so C# devs don’t need to know OCCT internals.
* ✅ **Threading**: OCCT and GUI threads — ensure you call viewer/context functions on the correct UI thread.

---

# 9) Full small example: convert `MouseHelper` functions and expose `ResetView` to C# (concise) 🔁

**MouseHelper.h (native):**

```cpp
namespace OCCBridge {
    struct NativeViewerHandle;
    namespace MouseHelper {
        void DrawLineOverlay(NativeViewerHandle* native, int height);
        // ... other native functions ...
    }
}
```

**MouseHelper.cpp (definition):**

```cpp
#include "MouseHelper.h"
namespace OCCBridge {
namespace MouseHelper {

void DrawLineOverlay(NativeViewerHandle* native, int height) {
    // implementation
}

} // Geometry
} // OCCBridge
```

**ViewHelperPublic.h (managed wrapper):**

```cpp
namespace OCCBridge {
    public ref class ViewHelperPublic abstract sealed
    {
    public:
        static void ResetView(System::IntPtr viewPtr) {
            // forward to native
            Handle(V3d_View)* view = reinterpret_cast<Handle(V3d_View)*>(viewPtr.ToPointer());
            if (!view || view->IsNull()) return;
            (*view)->FitAll();
            (*view)->Redraw();
        }
    };
}
```

**C# usage:**

```csharp
using OCCBridge;
ViewHelperPublic.ResetView(myViewPtr);
```

---

# 10) Short checklist before you build 🔧

* [ ] Header declarations use `namespace OCCBridge { namespace Foo { ... } }`.
* [ ] CPP definitions are inside the same nested namespace block.
* [ ] If you want C# access, create `public ref class FooPublic` wrapper and expose static methods that take/return `IntPtr` or managed-friendly types.
* [ ] Clean solution → rebuild.
* [ ] If linking errors remain, inspect mangled symbol in linker error and confirm exact qualified name in declaration + definition.

---

# 11) Final suggestions & next steps (I can do these for you) 🎯

I can:

* 🔁 Convert **each of your headers** (MouseHelper, MouseHandler, GeometryHelper, ShapeBooleanOperator, MateHelper, ViewHelperPublic) to the recommended namespace + wrapper pattern and produce `.h` + `.cpp` pairs.
* 🛠 Provide a **minimal sample project** layout showing the native lib + C++/CLI wrapper + C# WPF consumer.
* 🐞 Help debug a specific unresolved token error by inspecting the exact linker message and your header/cpp to find mismatches.

Say which of these you want next (e.g., “Convert my MouseHelper.h/.cpp to namespace + wrapper” or “Show full ShapeBooleanOperator wrapper example”), and I’ll produce the exact files you can paste into your project.
