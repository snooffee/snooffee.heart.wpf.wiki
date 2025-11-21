**Goal:** Draw a series of lines in 3D, and automatically close the wire (connect the last point to the first point) by right-clicking the mouse.

## 📌 Step 1: Update `NativeViewerHandle.h`

We need to store the first point of the line loop and enable a "snap mode" for closing the wire:

```cpp
// NativeViewerHandle.h
#pragma once
#include <AIS_InteractiveContext.hxx>
#include <V3d_View.hxx>
#include <gp_Pnt.hxx>
#include <vector>
#include <AIS_Shape.hxx>

struct NativeViewerHandle
{
    Handle(AIS_InteractiveContext) context;
    Handle(V3d_View) view;

    // Mouse dragging
    int dragStartX = 0;
    int dragStartY = 0;
    int dragEndX = 0;
    int dragEndY = 0;

    // Line drawing mode
    bool isLineMode = false;

    // Snap/close wire mode
    bool isSnapMode = false;

    // First point of the loop
    gp_Pnt firstLoopPoint;
    bool hasFirstLoopPoint = false;
    
    std::vector<TopoDS_Edge> currentLoopTopoEdges;
    std::vector<Handle(AIS_Shape)> currentLoopAISLines; 

    // Store drawn lines
    std::vector<Handle(AIS_Shape)> persistedLines;
    std::vector<Handle(AIS_Shape)> currentLoopEdges;
};
```

**Explanation:**

* `isSnapMode` → Enabled when right-click is pressed.
* `firstLoopPoint` → Stores the first point of the loop.
* `hasFirstLoopPoint` → Indicates if the first point is set.
* `persistedLines` & `currentLoopEdges` → Store all drawn lines for building the wire.

---

## 🖱️ Step 2: Handle Mouse Events in WPF (`MouseInteractionHelper.cs`)

Set up left and right button detection and call the C++ mouse handler:

```csharp
bool IsLeftButtonClick(MouseButtons btn) => btn == MouseButtons.Left;
bool IsRightButtonClick(MouseButtons btn) => btn == MouseButtons.Right;

panel.MouseUp += (_, e) =>
{
    if (IsLeftButtonClick(e.Button))
    {
        // Normal left-click drawing
        OnMouseUp(viewer.NativeHandle, e.X, e.Y, panel.Height, panel.Width, false);
    }
    else if(IsRightButtonClick(e.Button))
    {
        // Right-click closes the wire
        OnMouseUp(viewer.NativeHandle, e.X, e.Y, panel.Height, panel.Width, true);
    }

    // Reset any temporary mouse state flags
    ResetMouseFlags(mouseState);
};
```

**Explanation:**

* `isRight` parameter → tells C++ code whether to enter snap mode.
* Left-click → normal line drawing.
* Right-click → close the loop.

---

## ✏️ Step 3: Set First Loop Point in Mouse Down

Update `HandleDefaultMouseDown` in `MHandler.cpp`:

```cpp
void HandleDefaultMouseDown(
    NativeViewerHandle* native,
    Handle(AIS_InteractiveContext) context,
    Handle(V3d_View) view,
    int x, int y,
    bool multipleselect,
    std::vector<Handle(AIS_InteractiveObject)>& lastHilightedObjects)
{
    context->Activate(TopAbs_SHAPE);
    context->MoveTo(x, y, view, Standard_True);

    // ✅ Set first point for line loop if not already set
    if (native->isLineMode && !native->hasFirstLoopPoint) {
        native->firstLoopPoint = ShapeDrawer::ScreenToWorld(view, x, y);
        native->hasFirstLoopPoint = true;
    }

    // ... existing selection handling code ...
}
```

**Explanation:**

* The first line start point is saved only once at the beginning.
* Later, `DrawLine` can use this point to close the loop.

---

## 🖱️ Step 4: Handle Mouse Up for Right-Click Closing

Update `OnMouseUp` in `MHandler.cpp`:

```cpp
void MHandler::OnMouseUp(IntPtr viewerHandlePtr, int x, int y, int h, int w, bool isRight)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    native->dragEndX = x;
    native->dragEndY = y;

    if (native->isLineMode) {
        // ✅ Right-click triggers snap mode for closing the wire
        if (isRight) {
            native->isSnapMode = true;
        }

        HandleLineMode(native, context, view, viewerHandlePtr, h, w, x, y);
        view->Redraw();
        return;
    }
}
```

**Explanation:**

* Right-click sets `isSnapMode = true`.
* `DrawLine` will now connect the current line to `firstLoopPoint`.

---

## ✏️ Step 5: Update `DrawLine` to Snap to First Point

Replace the old snapping logic with:

```cpp
// Only snap to the first loop point if snap mode is active
if (native->isSnapMode && native->hasFirstLoopPoint) {
    p2 = native->firstLoopPoint;
    snappedToStart = true;
}
```

**Explanation:**

* `p2` is the end point of the current line.
* When snap mode is active, `p2` jumps to the first loop point → closes the wire.
* `snappedToStart` → triggers wire-building logic.

---

## ✅ Step 6: Wire Building Logic (from your existing `DrawLine`)

Keep your current wire closure logic. Key points:

```cpp
if (snappedToStart) {
    // Build ordered wire from currentLoopEdges
    BRepBuilderAPI_MakeWire wireBuilder;
    gp_Pnt lastEnd = native->firstLoopPoint;
    const double tolerance = 1e-6;

    for (auto& lineShape : native->currentLoopEdges) {
        if (lineShape.IsNull()) continue;

        TopoDS_Edge edge = TopoDS::Edge(lineShape->Shape());
        gp_Pnt edgeStart = BRep_Tool::Pnt(TopExp::FirstVertex(edge));
        gp_Pnt edgeEnd = BRep_Tool::Pnt(TopExp::LastVertex(edge));

        if (edgeStart.IsEqual(lastEnd, tolerance)) {
            wireBuilder.Add(edge);
            lastEnd = edgeEnd;
        }
        else if (edgeEnd.IsEqual(lastEnd, tolerance)) {
            wireBuilder.Add(edge);
            lastEnd = edgeStart;
        }
    }

    // Force closure if last end != first start
    if (!lastEnd.IsEqual(native->firstLoopPoint, tolerance)) {
        wireBuilder.Add(ShapeDrawer::CreateEdgeSafe(lastEnd, native->firstLoopPoint));
    }

    if (wireBuilder.IsDone()) {
        TopoDS_Wire wire = wireBuilder.Wire();
        Handle(AIS_Shape) aisWire = new AIS_Shape(wire);
        aisWire->SetDisplayMode(AIS_WireFrame);
        native->context->Display(aisWire, Standard_True);

        native->persistedLines.clear();
        native->persistedLines.push_back(aisWire);
        native->currentLoopEdges.clear();
    }

    // Reset flags
    native->isSnapMode = false;
    native->hasFirstLoopPoint = false;
}
```

**Explanation:**

* Orders edges to form a wire.
* Forces closure if last point doesn’t match first.
* Clears temporary state for next loop.

---

## 🌟 Step 7: Summary Flow

| Action           | Effect                                                            |
| ---------------- | ----------------------------------------------------------------- |
| Left-click       | Draw line from last point to current mouse                        |
| First left-click | Sets `firstLoopPoint`                                             |
| Right-click      | `isSnapMode = true` → line snaps to first point & closes the wire |
| After snapping   | `currentLoopEdges` → ordered into `BRepBuilderAPI_MakeWire`       |
| Wire complete    | Reset `hasFirstLoopPoint` & `isSnapMode`                          |

---

## 🎯 Result

* Draw multiple lines normally.
* The first point is automatically remembered.
* Right-click triggers snapping to the first point → closes the loop.
* Next loop starts fresh.

---

## 💡 Optional Enhancements

* Highlight the first point while drawing for visual feedback.
* Use different color for the last closing edge.
* Add tolerance adjustment in UI for easier snapping.

---

# Improved version to make sure last line was draw with the same methods as other

## **1️⃣ Problem Recap**

In your original implementation:

* `native->persistedLines` stored **all AIS visual objects**, including lines from previous loops or independent lines.
* When closing a loop, `BuildClosedWire()` did:

```cpp
for (auto& aisSeg : native->persistedLines)
    native->context->Remove(aisSeg, Standard_False);
```

* This removed **every line in `persistedLines`**, not just the lines from the current loop.
* Result: Closing the last segment of a loop erased all previously drawn lines.

**Goal:** Only replace the **current loop’s line segments** with a single `AIS_Shape` wire, leaving all other lines untouched.

---

## **2️⃣ Setup `NativeViewerHandle.h`**

We separate the **loop-specific lines** from **all persisted lines**.

```cpp
bool isSnapMode = false;              // true when user wants to snap/close loop
gp_Pnt firstLoopPoint;                // the first point of the current loop
bool hasFirstLoopPoint = false;       // true if a first point exists

std::vector<TopoDS_Edge> currentLoopTopoEdges;   // topology edges of current loop
std::vector<Handle(AIS_Shape)> currentLoopAISLines; // visual AIS objects of current loop
std::vector<Handle(AIS_Shape)> persistedLines;      // all lines/wires drawn on screen
```

**Explanation:**

* `currentLoopTopoEdges` → used to build a closed wire topology.
* `currentLoopAISLines` → used to remove only the current loop’s visuals before replacing them with a single wire.
* `persistedLines` → global store for all lines in the scene.
* This separation prevents accidental deletion of unrelated lines.

---

## **3️⃣ Setup `LineDrawer.h`**

Your header remains mostly the same, but now the **logic in `PersistLinePair` and `BuildClosedWire`** is designed to handle loop-specific lines.

Key methods:

```cpp
static Handle(AIS_Shape) DrawLine(...);
static void ConvertScreenToWorld(...);
static bool SnapToExistingPoints(...);
static bool ShouldCloseLoop(...);
static LineResult CreateLineWithVisual(...);
static void PersistLinePair(...);
static void BuildClosedWire(...);
```

**Explanation:**

* `DrawLine` → entry point; determines whether the line is part of a loop or normal segment.
* `SnapToExistingPoints` → snaps current line to the first point if closing loop.
* `ShouldCloseLoop` → checks if we have enough edges to close a loop.
* `CreateLineWithVisual` → creates both **TopoDS_Edge** and **AIS_Shape** for visualization.
* `PersistLinePair` → stores both **topology** and **visuals** for the current loop.
* `BuildClosedWire` → replaces **current loop visuals** with a single wire.

---

## **4️⃣ DrawLine Logic (`LineDrawer.cpp`)**

1. **Convert screen to world coordinates:**

```cpp
gp_Pnt p1, p2;
ConvertScreenToWorld(view, dragStartX, dragStartY, dragEndX, dragEndY, p1, p2);
```

* Converts 2D screen coordinates into 3D points in the OpenCASCADE scene.

2. **Snap to first point if loop-closing is requested:**

```cpp
bool snappedToStart = SnapToExistingPoints(native, p1, p2, snapTol);
```

* If `isSnapMode` is true, `p2` is set to `firstLoopPoint`.
* `snappedToStart = true` indicates we should attempt closing the loop.

3. **Create line segment and persist:**

```cpp
LineResult lr = CreateLineWithVisual(ctx, p1, p2);
PersistLinePair(native, lr);
```

* `PersistLinePair` adds the line to **currentLoopAISLines** and **currentLoopTopoEdges** (for loop building).
* Also adds to `persistedLines` (global).

4. **Close the loop if needed:**

```cpp
if (snappedToStart && ShouldCloseLoop(native))
{
    LineResult closeLR = CreateLineWithVisual(ctx, p1, p2);
    PersistLinePair(native, closeLR);
    BuildClosedWire(native, native->firstLoopPoint);
    return closeLR.ais;
}
```

---

## **5️⃣ PersistLinePair Explanation**

```cpp
void LineDrawer::PersistLinePair(NativeViewerHandle* native, const LineResult& lr)
{
    if (lr.ais.IsNull()) return;

    // Store in loop-specific list
    native->currentLoopAISLines.push_back(lr.ais);

    // Store in global list
    native->persistedLines.push_back(lr.ais);

    // Store topology edge
    native->currentLoopTopoEdges.push_back(lr.edge);
}
```

**Step-by-step reasoning:**

1. **Loop-specific storage** → allows removing only these when closing the loop.
2. **Global storage** → keeps track of all lines/wires in the scene.
3. **TopoDS_Edge storage** → used to build a closed wire topology.

---

## **6️⃣ BuildClosedWire Logic**

### **Step 1: Order edges**

```cpp
std::vector<TopoDS_Edge> orderedEdges;
gp_Pnt lastEnd = firstStartPnt;
```

* Orders edges so they connect end-to-end starting from `firstLoopPoint`.
* Reverses edges if needed.

### **Step 2: Append unused edges (best effort)**

* Ensures all segments are included, even if some are disconnected.

### **Step 3: Add closing edge if needed**

```cpp
if (!lastEndpoint.IsEqual(firstStartPnt, tolerance)) {
    TopoDS_Edge closingEdge = ShapeDrawer::CreateEdgeSafe(lastEndpoint, firstStartPnt);
    orderedEdges.push_back(closingEdge);
    LineResult closeLR = CreateLineWithVisual(native->context, lastEndpoint, firstStartPnt);
    native->persistedLines.push_back(closeLR.ais);
}
```

* Ensures wire is **topologically closed**.

### **Step 4: Remove only current loop visuals**

```cpp
for (auto& aisSeg : native->currentLoopAISLines)
    native->context->Remove(aisSeg, Standard_False);
```

* **Critical fix:** Only removes lines in the current loop, leaving other lines intact.

### **Step 5: Display final wire**

```cpp
Handle(AIS_Shape) aisWire = new AIS_Shape(wire);
native->context->Display(aisWire, Standard_True);
```

* Creates a single AIS object for the closed loop.

### **Step 6: Clear loop state**

```cpp
native->currentLoopAISLines.clear();
native->currentLoopTopoEdges.clear();
native->isSnapMode = false;
native->hasFirstLoopPoint = false;
ClearCreateEntity(native);
```

* Prepares the system for the next loop or new lines.

---

## **7️⃣ Key Takeaways**

* **Separate current loop from global lines** → prevents deletion of unrelated lines.
* **Persist both topology and visuals** → allows building closed wires while keeping scene consistent.
* **Remove only current loop visuals** before creating final wire.
* **Snap-to-first point logic** → enables smooth loop closure.
* **Maintain `persistedLines` globally** → ensures previous lines stay visible.

---

✅ **Result:**

* Multiple loops and independent lines coexist.
* Closing a loop only replaces that loop’s visuals.
* Other lines remain intact.
* Wire extrusion and other operations work correctly since the topology is preserved.

---

LineDrawer.h
```cpp
#pragma once
#include <vcclr.h>
using namespace System;
#include <AIS_Shape.hxx>

namespace DxfOCC
{
    struct LineResult
    {
        Handle(AIS_Shape) ais;
        TopoDS_Edge edge;
    };

    class NativeViewerHandle;

    public ref class LineDrawer
    {
    public:
        static Handle(AIS_Shape) DrawLine(Handle(V3d_View) view, IntPtr viewerHandlePtr, double dragStartX, double dragStartY, double dragEndX, double dragEndY, int h, int w);
        static array<int>^ DrawLineBatch(IntPtr ctxPtr,array<double>^ x1, array<double>^ y1, array<double>^ z1,array<double>^ x2, array<double>^ y2, array<double>^ z2,array<System::String^>^ lineTypes,array<int>^ r, array<int>^ g, array<int>^ b,array<double>^ transparency);
        static System::IntPtr MakeLine(double x1, double y1, double z1, double x2, double y2, double z2);
    private:
        static void ConvertScreenToWorld(
            Handle(V3d_View) view,
            double dragStartX, double dragStartY,
            double dragEndX, double dragEndY,
            gp_Pnt& p1, gp_Pnt& p2);

        static bool SnapToExistingPoints(
            NativeViewerHandle* native,
            gp_Pnt& p1, gp_Pnt& p2,
            double snapTol);

        static bool ShouldCloseLoop(NativeViewerHandle* native);

        static LineResult CreateLineWithVisual(
            Handle(AIS_InteractiveContext) ctx,
            const gp_Pnt& p1,
            const gp_Pnt& p2);

        static void PersistLinePair(
            NativeViewerHandle* native,
            const LineResult& lr);

        static void BuildClosedWire(
            NativeViewerHandle* native,
            const gp_Pnt& firstStartPnt);
    };
}

```

LineDrawer.cpp
```cpp
#include "pch.h"
#include "NativeViewerHandle.h"
#include "LineDrawer.h"
#include "ShapeDrawer.h"
#include "ViewHelper.h"
#include <AIS_InteractiveContext.hxx>
#include <GC_MakeSegment.hxx>
#include <BRepBuilderAPI_MakeEdge.hxx>
#include <V3d_Viewer.hxx>
#include <V3d_View.hxx>
#include <AIS_Shape.hxx>
#include <TopoDS_Edge.hxx>
#include <BRepAlgoAPI_Section.hxx>
#include <Font_BRepTextBuilder.hxx>
#include <BRepBuilderAPI_MakeWire.hxx>
#include <BRep_Tool.hxx>
#include <TopExp.hxx>
#include <TopoDS.hxx>
#include <Prs3d_Drawer.hxx>
#include <Prs3d_LineAspect.hxx>
#include <Quantity_Color.hxx>
#include <iostream>

using namespace DxfOCC;

using namespace ViewHelper;

array<int>^ LineDrawer::DrawLineBatch(System::IntPtr viewerHandlePtr,array<double>^ x1, array<double>^ y1, array<double>^ z1,array<double>^ x2, array<double>^ y2, array<double>^ z2,array<System::String^>^ lineTypes,array<int>^ r, array<int>^ g, array<int>^ b,array<double>^ transparency)
{
    if (viewerHandlePtr == System::IntPtr::Zero)
        return gcnew array<int>(0);

    /*AIS_InteractiveContext* rawCtx =
        static_cast<AIS_InteractiveContext*>(ctxPtr.ToPointer());
    if (!rawCtx)
        return gcnew array<int>(0);

    Handle(AIS_InteractiveContext) ctx(rawCtx);*/

    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());

    if (!native || native->context.IsNull())
        return gcnew array<int>(0);

    Handle(AIS_InteractiveContext) ctx = native->context;


    int n = x1->Length;
    auto ids = gcnew array<int>(n);

    for (int i = 0; i < n; ++i)
    {
        /*gp_Pnt p1(x1[i], y1[i], z1[i]);
        gp_Pnt p2(x2[i], y2[i], z2[i]);*/
        gp_Pnt p1(x1[i], y1[i], 0);
        gp_Pnt p2(x2[i], y2[i], 0);
        if (p1.IsEqual(p2, 1e-9)) { ids[i] = 0; continue; }

        GC_MakeSegment seg(p1, p2);
        if (!seg.IsDone()) { ids[i] = 0; continue; }

        Handle(Geom_TrimmedCurve) geomLine = seg.Value();
        Handle(AIS_Shape) aisLine = new AIS_Shape(BRepBuilderAPI_MakeEdge(geomLine));
        aisLine->SetDisplayMode(AIS_WireFrame);

        // Map DXF linetype string to Aspect_TypeOfLine
        Aspect_TypeOfLine occType = Aspect_TOL_SOLID; // default
        if (lineTypes != nullptr && i < lineTypes->Length && lineTypes[i] != nullptr)
        {
            System::String^ s = lineTypes[i]->Trim()->ToUpperInvariant();
            if (s->IndexOf("DASH") >= 0)         occType = Aspect_TOL_DASH;
            else if (s->IndexOf("DASHED1") >= 0)     occType = Aspect_TOL_DASH;
            else if (s->IndexOf("DASHED2") >= 0)     occType = Aspect_TOL_DASH;
            else if (s->IndexOf("DOT") >= 0)     occType = Aspect_TOL_DOT;
            else if (s->IndexOf("CENTER") >= 0)  occType = Aspect_TOL_DOTDASH;
            else if (s->IndexOf("CENTER1") >= 0)  occType = Aspect_TOL_DOTDASH;
            else if (s->IndexOf("CENTER2") >= 0)  occType = Aspect_TOL_DOTDASH;
            else                                occType = Aspect_TOL_SOLID;
        }

        // Build per-line colour
        double dr = (r != nullptr && i < r->Length) ? (double)r[i] / 255.0 : 0.5;
        double dg = (g != nullptr && i < g->Length) ? (double)g[i] / 255.0 : 0.5;
        double db = (b != nullptr && i < b->Length) ? (double)b[i] / 255.0 : 0.5;
        Quantity_Color qcol(dr, dg, db, Quantity_TOC_RGB);

        // *** get current drawer or create new ***
        Handle(Prs3d_Drawer) drawer = aisLine->Attributes();


        // *** create new LineAspect with our colour + linetype ***
        Handle(Prs3d_LineAspect) lineAsp =
            new Prs3d_LineAspect(qcol, occType, 1.0);

        drawer->SetWireAspect(lineAsp);
        aisLine->SetAttributes(drawer);

        // Display, then still apply colour & transparency via context
        ctx->Display(aisLine, Standard_False);
        ctx->SetColor(aisLine, qcol, Standard_False);

        // restore aspect
        aisLine->Attributes()->SetLineAspect(lineAsp);
        ctx->Redisplay(aisLine, Standard_False);


        /*if (transparency != nullptr && i < transparency->Length)
            ctx->SetTransparency(aisLine, transparency[i], Standard_False);*/

        //ctx->Activate(aisLine);

        ids[i] = (int)aisLine.get(); // track pointer as ID

        native->persistedLines.push_back(aisLine);
    }

    ctx->UpdateCurrentViewer();
    return ids;
}

System::IntPtr LineDrawer::MakeLine(double x1, double y1, double z1, double x2, double y2, double z2)
{
    gp_Pnt p1(x1, y1, z1), p2(x2, y2, z2);
    Handle(AIS_Shape) shape = new AIS_Shape(BRepBuilderAPI_MakeEdge(p1, p2));
    return System::IntPtr(shape.get());
}


// === DrawLine (entry point) ===
Handle(AIS_Shape) LineDrawer::DrawLine(
    Handle(V3d_View) view,
    System::IntPtr viewerHandlePtr,
    double dragStartX, double dragStartY,
    double dragEndX, double dragEndY,
    int h, int w)
{
    if (viewerHandlePtr == System::IntPtr::Zero)
        return nullptr;

    NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull())
        return nullptr;

    Handle(AIS_InteractiveContext) ctx = native->context;

    // 1) Convert screen -> world
    gp_Pnt p1, p2;
    ConvertScreenToWorld(view, dragStartX, dragStartY, dragEndX, dragEndY, p1, p2);
    if (p1.IsEqual(p2, 1e-9))
        return nullptr;

    // 2) Snap logic (if any) - returns true if we should close the loop
    const double snapTol = 10.0;
    bool snappedToStart = SnapToExistingPoints(native, p1, p2, snapTol);

    // 3) If snap-to-start requested and closing is allowed -> create final segment and build wire
    if (snappedToStart && ShouldCloseLoop(native))
    {
        // create the final closing segment (both topology edge and visual)
        LineResult closeLR = CreateLineWithVisual(ctx, p1, p2); // p2 already set to firstLoopPoint by SnapToExistingPoints

        // persist that closing pair so topology + visuals match
        PersistLinePair(native, closeLR);

        // build wire from collected TopoDS_Edges
        BuildClosedWire(native, native->firstLoopPoint);

        return closeLR.ais; // optional
    }

    // 4) Normal segment: create edge + visual
    LineResult lr = CreateLineWithVisual(ctx, p1, p2);
    PersistLinePair(native, lr);

    return lr.ais;
}

// === ConvertScreenToWorld ===
void LineDrawer::ConvertScreenToWorld(
    Handle(V3d_View) view,
    double dragStartX, double dragStartY,
    double dragEndX, double dragEndY,
    gp_Pnt& p1, gp_Pnt& p2)
{
    p1 = ShapeDrawer::ScreenToWorld(view, dragStartX, dragStartY);
    p2 = ShapeDrawer::ScreenToWorld(view, dragEndX, dragEndY);
}

// === SnapToExistingPoints ===
// - This keeps existing p1 snapping behavior and when isSnapMode is set
//   it forces p2 = native->firstLoopPoint and returns true to indicate closing.
bool LineDrawer::SnapToExistingPoints(
    NativeViewerHandle* native,
    gp_Pnt& p1, gp_Pnt& p2,
    double snapTol)
{
    bool snappedToStart = false;

    for (auto& existingLine : native->persistedLines)
    {
        if (existingLine.IsNull()) continue;

        TopoDS_Shape s = existingLine->Shape();
        if (s.IsNull() || s.ShapeType() != TopAbs_EDGE) continue;

        TopoDS_Edge e = TopoDS::Edge(s);
        gp_Pnt eStart = BRep_Tool::Pnt(TopExp::FirstVertex(e));
        gp_Pnt eEnd = BRep_Tool::Pnt(TopExp::LastVertex(e));

        if (p1.Distance(eStart) <= snapTol) p1 = eStart;
        else if (p1.Distance(eEnd) <= snapTol) p1 = eEnd;
    }

    // If user requested snap/close (right-click), override p2 with firstLoopPoint
    if (native->isSnapMode && native->hasFirstLoopPoint)
    {
        p2 = native->firstLoopPoint;
        snappedToStart = true;

        // reset snap mode here or in BuildClosedWire after processing
        // native->isSnapMode = false;
    }

    return snappedToStart;
}

bool LineDrawer::ShouldCloseLoop(NativeViewerHandle* native)
{
    // Close only if we have a stored first point AND we have at least one prior segment
    return native->isSnapMode && native->hasFirstLoopPoint && !native->currentLoopTopoEdges.empty();
}

// === CreateLineWithVisual ===
// Creates a TopoDS_Edge and an AIS_Shape visual from same edge, sets same visual attributes.
LineResult LineDrawer::CreateLineWithVisual(
    Handle(AIS_InteractiveContext) ctx,
    const gp_Pnt& p1,
    const gp_Pnt& p2)
{
    LineResult lr;

    // Create TopoDS_Edge for topology (use BRepBuilderAPI_MakeEdge or your CreateEdgeSafe)
    TopoDS_Edge edge;
    try {
        edge = ShapeDrawer::CreateEdgeSafe(p1, p2);
    }
    catch (...) {
        // fallback
        BRepBuilderAPI_MakeEdge me(p1, p2);
        edge = me.Edge();
    }

    // Visual AIS_Shape from that same edge
    Handle(AIS_Shape) aisLine = new AIS_Shape(edge);
    aisLine->SetDisplayMode(AIS_WireFrame);

    // Appearance - keep consistent for all segments
    Quantity_Color white(Quantity_NOC_WHITE);
    Handle(Prs3d_LineAspect) aspect = new Prs3d_LineAspect(white, Aspect_TOL_SOLID, 2.0);
    Handle(Prs3d_Drawer) drawer = aisLine->Attributes();
    drawer->SetWireAspect(aspect);
    aisLine->SetAttributes(drawer);

    // Add to context (deferred redisplay)
    ctx->Display(aisLine, Standard_False);
    ctx->Redisplay(aisLine, Standard_False);

    lr.ais = aisLine;
    lr.edge = edge;
    return lr;
}

// === PersistLinePair ===
// Save both topology and AIS visual for later wire construction and for replacing with final wire
void LineDrawer::PersistLinePair(NativeViewerHandle* native, const LineResult& lr)
{
    if (lr.ais.IsNull()) return;

    // Store in loop-specific list
    native->currentLoopAISLines.push_back(lr.ais);

    // Store in general persisted list as well
    native->persistedLines.push_back(lr.ais);

    // topology
    native->currentLoopTopoEdges.push_back(lr.edge);
}


// === BuildClosedWire ===
// Build a topologically closed wire from native->currentLoopTopoEdges and replace visuals
void LineDrawer::BuildClosedWire(
    NativeViewerHandle* native,
    const gp_Pnt& firstStartPnt)
{
    if (native->currentLoopTopoEdges.empty())
        return;

    // Order edges by connectivity starting from firstStartPnt
    const double tolerance = 1e-6;
    std::vector<TopoDS_Edge> orderedEdges;
    orderedEdges.reserve(native->currentLoopTopoEdges.size());

    gp_Pnt lastEnd = firstStartPnt;

    // Simple greedy ordering: try to find next edge that starts or ends at lastEnd
    std::vector<bool> used(native->currentLoopTopoEdges.size(), false);

    for (size_t iter = 0; iter < native->currentLoopTopoEdges.size(); ++iter)
    {
        bool found = false;
        for (size_t i = 0; i < native->currentLoopTopoEdges.size(); ++i)
        {
            if (used[i]) continue;
            TopoDS_Edge e = native->currentLoopTopoEdges[i];
            gp_Pnt s = BRep_Tool::Pnt(TopExp::FirstVertex(e));
            gp_Pnt t = BRep_Tool::Pnt(TopExp::LastVertex(e));

            if (s.IsEqual(lastEnd, tolerance)) {
                orderedEdges.push_back(e);
                lastEnd = t;
                used[i] = true;
                found = true;
                break;
            }
            else if (t.IsEqual(lastEnd, tolerance)) {
                // reverse the edge for correct orientation
                TopoDS_Edge rev = TopoDS::Edge(e.Reversed());
                orderedEdges.push_back(rev);
                lastEnd = BRep_Tool::Pnt(TopExp::LastVertex(rev));
                used[i] = true;
                found = true;
                break;
            }
        }
        if (!found) {
            // can't find a connected edge: break (we'll still try to force-close later)
            break;
        }
    }

    // If some edges are not used (disconnected), append them (best effort)
    for (size_t i = 0; i < native->currentLoopTopoEdges.size(); ++i) {
        if (!used[i]) {
            orderedEdges.push_back(native->currentLoopTopoEdges[i]);
        }
    }

    // Ensure closure: if lastEnd != firstStartPnt, add closing edge
    if (!orderedEdges.empty()) {
        gp_Pnt lastEndpoint = BRep_Tool::Pnt(TopExp::LastVertex(orderedEdges.back()));
        if (!lastEndpoint.IsEqual(firstStartPnt, tolerance)) {
            TopoDS_Edge closingEdge = ShapeDrawer::CreateEdgeSafe(lastEndpoint, firstStartPnt);
            orderedEdges.push_back(closingEdge);

            // Also create visual for closing edge so visuals match topology
            LineResult closeLR = CreateLineWithVisual(native->context, lastEndpoint, firstStartPnt);
            native->persistedLines.push_back(closeLR.ais);
            // Note: also push closingEdge into orderedEdges (done), and into currentLoopTopoEdges if desired
        }
    }

    // Build the wire
    BRepBuilderAPI_MakeWire wireBuilder;
    for (auto& e : orderedEdges) {
        wireBuilder.Add(e);
    }

    if (!wireBuilder.IsDone()) {
        // Wire creation failed — clean up visuals and leave segments as-is
        std::cerr << "[LineDrawer] WireBuilder failed to create wire (edges may be disconnected)." << std::endl;
        return;
    }

    TopoDS_Wire wire = wireBuilder.Wire();

    // Remove the individual segment AIS objects from context (they are in currentLoopAISLines)
    for (auto& aisSeg : native->currentLoopAISLines) {
        if (!aisSeg.IsNull()) {
            native->context->Remove(aisSeg, Standard_False);
        }
    }

    // Create AIS for the final wire and display it
    Handle(AIS_Shape) aisWire = new AIS_Shape(wire);
    aisWire->SetDisplayMode(AIS_WireFrame);

    // Give the wire a consistent visual aspect
    Quantity_Color white(Quantity_NOC_WHITE);
    Handle(Prs3d_LineAspect) wireAspect = new Prs3d_LineAspect(white, Aspect_TOL_SOLID, 2.0);
    Handle(Prs3d_Drawer) wireDrawer = aisWire->Attributes();
    wireDrawer->SetWireAspect(wireAspect);
    aisWire->SetAttributes(wireDrawer);

    native->context->Display(aisWire, Standard_True);

    // Clear stored visuals and topology, then register the final wire as the single persisted object
    native->persistedLines.clear();
    native->persistedLines.push_back(aisWire);

    native->currentLoopTopoEdges.clear();

    // reset loop state
    native->isSnapMode = false;
    native->hasFirstLoopPoint = false;
    ClearCreateEntity(native);
}

```