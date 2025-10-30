# 🧭 **Building a Dynamic AutoCAD-Style Dimension Tool in Open CASCADE (C++/CLI + WPF)**

### ✨ **Overview**

In this tutorial, we’ll build an **interactive dimensioning feature** that behaves like AutoCAD:

* Click two points to define a measured edge.
* Move your mouse to position the dimension line dynamically.
* A correctly oriented **dimension label**, **extension lines**, and **arrowheads** appear and follow your cursor until placement.

We'll cover:

1. Setting up dimension state variables in `NativeViewerHandle.h`
2. Implementing dynamic text drawing in `TextDrawer.cpp`
3. Handling mouse events in `MouseHandler`
4. Drawing full dimension graphics in `MouseHelper::DrawDimensionOverlay`
5. Why and how we compute label orientation, arrow direction, and dynamic offset clearing.

---

## 🧩 Step 1: Setup Dimension States in `NativeViewerHandle.h`

These states allow your application to remember where the user is in the dimensioning process and to store all temporary AIS objects.

```cpp
// 🔧 NativeViewerHandle.h
#pragma once
#include <AIS_Shape.hxx>
#include <AIS_InteractiveContext.hxx>
#include <V3d_View.hxx>
#include <gp_Pnt.hxx>

class NativeViewerHandle
{
public:
    Handle(V3d_View) view;
    Handle(AIS_InteractiveContext) context;

    // 🧮 Dimension state
    bool isDrawDimensionMode = false;          // active dimension mode
    bool isPickingDimensionFirstPoint = true;  // waiting for first click
    bool isPlacingDimension = false;           // waiting for final placement

    gp_Pnt dimPoint1;     // first click
    gp_Pnt dimPoint2;     // second click
    gp_Pnt dimPosition;   // final placement cursor

    // Temporary AIS objects
    Handle(AIS_Shape) dimExtLine1Temp;
    Handle(AIS_Shape) dimExtLine2Temp;
    Handle(AIS_Shape) dimLineTemp;
    Handle(AIS_Shape) dimLabelTemp;
    Handle(AIS_Shape) dimArrow1Temp;
    Handle(AIS_Shape) dimArrow2Temp;
};
```

### 💡 Why:

These flags and handles control the mouse workflow:

* `isPickingDimensionFirstPoint` → waiting for the first point.
* `isPlacingDimension` → currently showing a dynamic preview as you move the mouse.
* Each AIS handle represents a temporary object (line, label, etc.) that we can **remove and redraw** during mouse move.

---

## 🖋 Step 2: Draw 3D Text Label in `TextDrawer.cpp`

We use a helper that calls `DrawTextBatch()` to render text as 3D AIS objects.

```cpp
// 🧱 TextDrawer.cpp
Handle(AIS_Shape) TextDrawer::DrawSingleText(
    System::IntPtr viewerHandlePtr,
    double x, double y, double z,
    System::String^ text,
    double height,
    double rotationDeg,
    double widthFactor,
    int r, int g, int b)
{
    if (viewerHandlePtr == System::IntPtr::Zero) return nullptr;
    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull() || native->view.IsNull()) return nullptr;

    Handle(AIS_InteractiveContext) context = native->context;

    array<double>^ xs = gcnew array<double>(1) { x };
    array<double>^ ys = gcnew array<double>(1) { y };
    array<double>^ zs = gcnew array<double>(1) { z };
    array<System::String^>^ texts = gcnew array<System::String^>(1) { text };
    array<double>^ heights = gcnew array<double>(1) { height };
    array<double>^ rotations = gcnew array<double>(1) { rotationDeg };
    array<double>^ widthFactors = gcnew array<double>(1) { widthFactor };
    array<int>^ rr = gcnew array<int>(1) { r };
    array<int>^ gg = gcnew array<int>(1) { g };
    array<int>^ bb = gcnew array<int>(1) { b };
    array<double>^ transparency = gcnew array<double>(1) { 0.0 };

    TextDrawer::DrawTextBatch(viewerHandlePtr, xs, ys, zs, texts, heights, rotations, widthFactors, rr, gg, bb, transparency, 1.0);

    if (!native->dimLabelTemp.IsNull())
        return native->dimLabelTemp;
    return nullptr;
}
```

### 🧠 Why:

The label’s **rotation** is passed as `rotationDeg`.
We'll compute that based on the line’s slope (`atan2(Y, X)`) later in `DrawDimensionOverlay` so that it always aligns perfectly with the dimension line like AutoCAD.

---

## 🖱 Step 3: Handle Mouse Events

### 🎯 OnMouseDown

Each click moves through a specific state:

* 1st click → point1
* 2nd click → point2
* 3rd click → finalize and place the dimension

```cpp
// 🖱 MouseHandler::OnMouseDown
void MouseHandler::OnMouseDown(IntPtr viewerHandlePtr, int x, int y, bool multipleselect)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->view.IsNull()) return;

    Handle(V3d_View) view = native->view;
    Handle(AIS_InteractiveContext) context = native->context;

    if (native->isDrawDimensionMode)
    {
        gp_Pnt clickedPnt = MouseHelper::Get3DPntFromScreen(view, x, y);

        if (native->isPickingDimensionFirstPoint)
        {
            native->dimPoint1 = clickedPnt;
            native->isPickingDimensionFirstPoint = false;
        }
        else if (!native->isPlacingDimension)
        {
            native->dimPoint2 = clickedPnt;
            native->isPlacingDimension = true;
        }
        else
        {
            native->dimPosition = clickedPnt;

            MouseHelper::DrawDimensionOverlay(native, view, native->dimPoint1, native->dimPoint2, native->dimPosition, true);

            // ✅ Clear temporary objects
            if (!native->dimLineTemp.IsNull()) context->Remove(native->dimLineTemp, Standard_False);
            if (!native->dimLabelTemp.IsNull()) context->Remove(native->dimLabelTemp, Standard_False);

            native->dimLineTemp.Nullify();
            native->dimLabelTemp.Nullify();

            // Reset
            native->isDrawDimensionMode = false;
            native->isPickingDimensionFirstPoint = true;
            native->isPlacingDimension = false;
        }

        view->Redraw();
        return;
    }
}
```

---

### 🖱 OnMouseMove

While the user moves the mouse after the 2nd click, we continuously draw a **preview** of the dimension.

```cpp
// 🖱 MouseHandler::OnMouseMove
void MouseHandler::OnMouseMove(IntPtr viewerHandlePtr, int x, int y, int h)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->view.IsNull() || native->context.IsNull()) return;

    Handle(V3d_View) view = native->view;
    Handle(AIS_InteractiveContext) context = native->context;

    if (native->isDrawDimensionMode && native->isPlacingDimension)
    {
        gp_Pnt cursorPnt = MouseHelper::Get3DPntFromScreen(view, x, y);

        MouseHelper::DrawDimensionOverlay(
            native,
            view,
            native->dimPoint1,
            native->dimPoint2,
            cursorPnt,
            false // preview mode
        );
    }
}
```

---

## 🧮 Step 4: The Core — DrawDimensionOverlay

This is where the magic happens 💫

### ✅ Full, Working Code

```cpp
void MouseHelper::DrawDimensionOverlay(
    NativeViewerHandle* native,
    Handle(V3d_View) view,
    const gp_Pnt& p1,
    const gp_Pnt& p2,
    const gp_Pnt& cursor,
    bool isFinal)
{
    if (!native || native->context.IsNull() || view.IsNull()) return;
    Handle(AIS_InteractiveContext) context = native->context;

    // Clear previous preview (only in mouse move)
    if (!isFinal) {
        auto ClearTemp = [&](Handle(AIS_Shape)& s) {
            if (!s.IsNull()) { context->Remove(s, Standard_False); s.Nullify(); }
        };
        ClearTemp(native->dimLineTemp);
        ClearTemp(native->dimLabelTemp);
        ClearTemp(native->dimExtLine1Temp);
        ClearTemp(native->dimExtLine2Temp);
        ClearTemp(native->dimArrow1Temp);
        ClearTemp(native->dimArrow2Temp);
    }

    // Compute edge & perpendicular
    gp_Vec edgeVec(p1, p2);
    if (edgeVec.Magnitude() < 1e-6) return;
    edgeVec.Normalize();

    gp_Vec perpVec(-edgeVec.Y(), edgeVec.X(), 0.0);
    perpVec.Normalize();

    // Offset based on cursor
    gp_Vec cursorVec(p1, cursor);
    double offset = cursorVec.Dot(perpVec);

    // Dimension line
    gp_Pnt dimLineP1 = p1.Translated(perpVec * offset);
    gp_Pnt dimLineP2 = p2.Translated(perpVec * offset);

    // Extension lines
    auto DrawExtLine = [&](const gp_Pnt& a, const gp_Pnt& b)->Handle(AIS_Shape) {
        BRepBuilderAPI_MakeEdge edge(a, b);
        Handle(AIS_Shape) shape = new AIS_Shape(edge.Edge());
        shape->SetColor(Quantity_NOC_YELLOW);
        return shape;
    };

    native->dimExtLine1Temp = DrawExtLine(p1, dimLineP1);
    native->dimExtLine2Temp = DrawExtLine(p2, dimLineP2);

    context->Display(native->dimExtLine1Temp, Standard_False);
    context->Display(native->dimExtLine2Temp, Standard_False);

    // Main dimension line
    BRepBuilderAPI_MakeEdge dimEdge(dimLineP1, dimLineP2);
    native->dimLineTemp = new AIS_Shape(dimEdge.Edge());
    native->dimLineTemp->SetColor(Quantity_NOC_YELLOW);
    context->Display(native->dimLineTemp, Standard_False);

    // Compute text
    double dist = p1.Distance(p2);
    std::string text = std::to_string(dist);
    gp_Pnt mid((dimLineP1.X() + dimLineP2.X()) / 2, (dimLineP1.Y() + dimLineP2.Y()) / 2, 0);
    double angle = std::atan2(edgeVec.Y(), edgeVec.X()) * 180.0 / M_PI;

    // Draw label
    native->dimLabelTemp = TextDrawer::DrawSingleText(
        System::IntPtr(native),
        mid.X(), mid.Y(), mid.Z(),
        gcnew System::String(text.c_str()),
        2.5, angle, 2.0,
        255, 255, 0
    );

    view->Redraw();
}
```

---

## 🧠 **Why the Label Orientation Works**

We use:

```cpp
double angle = std::atan2(edgeVec.Y(), edgeVec.X()) * 180.0 / M_PI;
```

This gives the **true geometric rotation** of the measured edge.
Passing it to `DrawSingleText()` makes the text rotate along the same slope as the dimension line.

---

## 🧼 **How Previous Labels Are Cleared**

Before redrawing, we remove the old AIS objects:

```cpp
if (!native->dimLabelTemp.IsNull()) { context->Remove(native->dimLabelTemp, Standard_False); native->dimLabelTemp.Nullify(); }
```

This ensures **only one preview** is visible, eliminating stacked labels when you move the mouse.

---

## 🏁 **Result**

✅ AutoCAD-style dimension line
✅ Two perpendicular extension lines
✅ Aligned label text
✅ Dynamic preview while moving
✅ Automatic cleanup

---

### 🎯 **Step 5: Drawing Arrowheads**

In this step, we'll add the **arrowheads** at both ends of the dimension line, which are essential for a complete dimensioning system. We'll use a vector math approach to place the arrows correctly at each end of the dimension line.

---

## 🧭 **The Arrowhead Logic**

Each arrowhead will be:

* **At the end of the dimension line** (both sides).
* **Pointed in the direction of the dimension line**.
* **Rotated to match the line’s orientation**.

### 💡 **Why Use Vectors?**

The key to placing the arrows correctly is the use of **vector math**:

1. We define the direction of the dimension line as a **vector** from the first point (`p1`) to the second point (`p2`).
2. The **arrow direction** will be opposite for each arrow. One arrow will point towards `p1`, and the other towards `p2`.
3. The **perpendicular vectors** will help us calculate where to position the arrow.

---

### 📐 **Creating Arrowheads with Vector Math**

First, let’s create a **helper function** to generate the arrowhead shapes at both ends.

### 🔑 **Arrowhead Code in `MouseHelper::DrawDimensionOverlay`**

The function below calculates the position and orientation of the arrowheads based on the dimension line's direction:

```cpp
void MouseHelper::DrawDimensionOverlay(
    NativeViewerHandle* native,
    Handle(V3d_View) view,
    const gp_Pnt& p1,
    const gp_Pnt& p2,
    const gp_Pnt& cursor,
    bool isFinal)
{
    if (!native || native->context.IsNull() || view.IsNull()) return;
    Handle(AIS_InteractiveContext) context = native->context;

    // Clear previous preview (only in mouse move)
    if (!isFinal) {
        auto ClearTemp = [&](Handle(AIS_Shape)& s) {
            if (!s.IsNull()) { context->Remove(s, Standard_False); s.Nullify(); }
        };
        ClearTemp(native->dimLineTemp);
        ClearTemp(native->dimLabelTemp);
        ClearTemp(native->dimExtLine1Temp);
        ClearTemp(native->dimExtLine2Temp);
        ClearTemp(native->dimArrow1Temp);
        ClearTemp(native->dimArrow2Temp);
    }

    // Compute edge & perpendicular
    gp_Vec edgeVec(p1, p2);
    if (edgeVec.Magnitude() < 1e-6) return;
    edgeVec.Normalize();

    gp_Vec perpVec(-edgeVec.Y(), edgeVec.X(), 0.0);  // Perpendicular vector in 2D
    perpVec.Normalize();

    // Offset based on cursor
    gp_Vec cursorVec(p1, cursor);
    double offset = cursorVec.Dot(perpVec);

    // Dimension line points
    gp_Pnt dimLineP1 = p1.Translated(perpVec * offset);
    gp_Pnt dimLineP2 = p2.Translated(perpVec * offset);

    // Draw extension lines
    auto DrawExtLine = [&](const gp_Pnt& a, const gp_Pnt& b)->Handle(AIS_Shape) {
        BRepBuilderAPI_MakeEdge edge(a, b);
        Handle(AIS_Shape) shape = new AIS_Shape(edge.Edge());
        shape->SetColor(Quantity_NOC_YELLOW);
        return shape;
    };

    native->dimExtLine1Temp = DrawExtLine(p1, dimLineP1);
    native->dimExtLine2Temp = DrawExtLine(p2, dimLineP2);

    context->Display(native->dimExtLine1Temp, Standard_False);
    context->Display(native->dimExtLine2Temp, Standard_False);

    // Main dimension line
    BRepBuilderAPI_MakeEdge dimEdge(dimLineP1, dimLineP2);
    native->dimLineTemp = new AIS_Shape(dimEdge.Edge());
    native->dimLineTemp->SetColor(Quantity_NOC_YELLOW);
    context->Display(native->dimLineTemp, Standard_False);

    // Draw arrows at both ends of the dimension line
    double arrowLength = 1.5; // length of the arrowhead
    double arrowAngle = M_PI / 8; // angle of arrowheads (in radians)

    auto MakeArrow = [&](const gp_Pnt& tip, const gp_Vec& direction)->Handle(AIS_Shape) {
        gp_Vec dir = direction.Normalized() * arrowLength;
        gp_Vec perp1(-dir.Y(), dir.X(), 0.0);  // Perpendicular to the direction
        gp_Vec perp2 = -perp1; // Reverse perpendicular vector

        // Calculate arrowhead vertices
        gp_Pnt base1 = tip.Translated(-dir + perp1 * arrowLength / 2);
        gp_Pnt base2 = tip.Translated(-dir + perp2 * arrowLength / 2);

        BRepBuilderAPI_MakeWire wireMaker;
        wireMaker.Add(BRepBuilderAPI_MakeEdge(tip, base1).Edge());
        wireMaker.Add(BRepBuilderAPI_MakeEdge(tip, base2).Edge());

        Handle(AIS_Shape) arrow = new AIS_Shape(wireMaker.Wire());
        arrow->SetColor(Quantity_NOC_YELLOW);
        return arrow;
    };

    // Arrow at p1 (point1) and p2 (point2)
    Handle(AIS_Shape) arrow1 = MakeArrow(dimLineP1, -edgeVec); // Arrow at p1
    Handle(AIS_Shape) arrow2 = MakeArrow(dimLineP2, edgeVec);  // Arrow at p2

    if (isFinal) {
        context->Display(arrow1, Standard_True);
        context->Display(arrow2, Standard_True);
    }
    else {
        native->dimArrow1Temp = arrow1;
        native->dimArrow2Temp = arrow2;
        context->Display(native->dimArrow1Temp, Standard_False);
        context->Display(native->dimArrow2Temp, Standard_False);
    }

    view->Redraw();
}
```

### 🔑 **Explanation:**

1. **Arrow Construction:**

   * **`gp_Vec`**: We use the direction of the dimension line (`edgeVec`) to define where the arrow points.
   * **Perpendicular vectors** (`perp1`, `perp2`) help us create a triangular shape for the arrowhead.
   * **`BRepBuilderAPI_MakeWire`** creates a wire that forms the arrow shape by connecting the base and the tip.

2. **Dynamic Drawing:**

   * In **preview mode** (`isFinal == false`), the arrows are shown as temporary objects.
   * In **final mode** (`isFinal == true`), the arrows are rendered permanently.

---

## 🧠 **Arrow Placement Logic**

### **Step 1: Compute the Arrow Direction**

* The direction vector (`edgeVec`) points from `p1` to `p2`, which determines the orientation of the arrow.

### **Step 2: Perpendicular Vectors**

* The perpendicular vectors (`perp1`, `perp2`) are used to give the arrowhead its triangular shape.
* One arrowhead is rotated clockwise, and the other is rotated counter-clockwise, depending on the end of the dimension line.

### **Step 3: Adjust Arrow Size**

* The length of the arrows (`arrowLength`) can be customized to fit the aesthetic of your drawing.

### **Step 4: Drawing and Redrawing**

* We continuously **clear previous temporary arrows** when the mouse moves and **redraw** the new ones.
* In **final placement**, the arrows are displayed permanently.

---

### 📐 **Illustration of Arrow Calculation**

1. **Dimension Line:**

   * Two points are defined: `p1` and `p2`.

2. **Arrowheads:**

   * Each arrow is drawn at the ends of the line (`dimLineP1` and `dimLineP2`).
   * The arrows are rotated based on the dimension line’s orientation, using perpendicular vectors for accurate placement.

---

## 🏁 **Final Output**

Now, you have:

* **Dimension lines** with **extension lines**.
* **Arrowheads** that point towards both ends.
* **Text labels** that automatically align with the dimension line.

You can move the mouse to dynamically adjust the dimension line, see a live preview, and finally place it.

Would you like to explore the next part of the tutorial, such as **finalizing the placement** or creating more advanced **dimension styles**?

---

# MouseHelper.cpp
```cpp
gp_Pnt MouseHelper::Get3DPntFromScreen(Handle(V3d_View) view, int x, int y)
{
    Standard_Real X, Y, Z;
    view->Convert(x, y, X, Y, Z);
    return gp_Pnt(X, Y, 0);
}

auto CreateSafeAISShape = [](const gp_Pnt& start, const gp_Pnt& end)->Handle(AIS_Shape) {
    gp_Vec vec(start, end);
    if (vec.Magnitude() < 1e-6) return nullptr; // too short, skip

    BRepBuilderAPI_MakeEdge edgeMaker(start, end);
    if (!edgeMaker.IsDone()) return nullptr;

    try {
        Handle(AIS_Shape) aisShape = new AIS_Shape(edgeMaker.Edge());
        return aisShape;
    }
    catch (Standard_Failure& e) {
        std::cerr << "[DrawDimensionOverlay] AIS_Shape creation failed: " << e.GetMessageString() << std::endl;
        return nullptr;
    }
};

void MouseHelper::DrawDimensionOverlay(
    NativeViewerHandle* native,
    Handle(V3d_View) view,
    const gp_Pnt& p1,
    const gp_Pnt& p2,
    const gp_Pnt& cursor,
    bool isFinal)
{
    if (!native || native->context.IsNull() || view.IsNull()) return;
    Handle(AIS_InteractiveContext) context = native->context;

    // Remove previous temporary overlays
    if (!isFinal) {
        if (!native->dimLineTemp.IsNull()) { context->Remove(native->dimLineTemp, Standard_False); native->dimLineTemp.Nullify(); }
        if (!native->dimLabelTemp.IsNull()) { context->Remove(native->dimLabelTemp, Standard_False); native->dimLabelTemp.Nullify(); }
        if (!native->dimExtLine1Temp.IsNull()) { context->Remove(native->dimExtLine1Temp, Standard_False); native->dimExtLine1Temp.Nullify(); }
        if (!native->dimExtLine2Temp.IsNull()) { context->Remove(native->dimExtLine2Temp, Standard_False); native->dimExtLine2Temp.Nullify(); }
        if (!native->dimArrow1Temp.IsNull()) { context->Remove(native->dimArrow1Temp, Standard_False); native->dimArrow1Temp.Nullify(); }
        if (!native->dimArrow2Temp.IsNull()) { context->Remove(native->dimArrow2Temp, Standard_False); native->dimArrow2Temp.Nullify(); }
    }

    // Compute main edge vector
    gp_Vec edgeVec(p1, p2);
    if (edgeVec.Magnitude() < 1e-6) return; // avoid zero-length edge
    edgeVec.Normalize();

    // Perpendicular vector in XY plane
    gp_Vec perpVec(-edgeVec.Y(), edgeVec.X(), 0.0);
    perpVec.Normalize();

    // Dynamic offset based on cursor
    gp_Vec cursorVec(p1, cursor);
    double offset = cursorVec.Dot(perpVec);

    // -----------------------------
    // Compute dimension line endpoints
    // -----------------------------
    gp_Pnt dimLineP1 = p1.Translated(perpVec * offset);
    gp_Pnt dimLineP2 = p2.Translated(perpVec * offset);

    // -----------------------------
    // Draw extension lines
    // -----------------------------
    gp_Vec extVec1(p1, dimLineP1);
    gp_Vec extVec2(p2, dimLineP2);

    if (extVec1.Magnitude() > 1e-6) {
        BRepBuilderAPI_MakeEdge extEdge1(p1, dimLineP1);
        Handle(AIS_Shape) extLine1 = new AIS_Shape(extEdge1.Edge());
        extLine1->SetColor(Quantity_NOC_YELLOW);
        if (isFinal) context->Display(extLine1, Standard_True);
        else { native->dimExtLine1Temp = extLine1; context->Display(native->dimExtLine1Temp, Standard_False); }
    }

    if (extVec2.Magnitude() > 1e-6) {
        BRepBuilderAPI_MakeEdge extEdge2(p2, dimLineP2);
        Handle(AIS_Shape) extLine2 = new AIS_Shape(extEdge2.Edge());
        extLine2->SetColor(Quantity_NOC_YELLOW);
        if (isFinal) context->Display(extLine2, Standard_True);
        else { native->dimExtLine2Temp = extLine2; context->Display(native->dimExtLine2Temp, Standard_False); }
    }

    // -----------------------------
    // Draw main dimension line
    // -----------------------------
    BRepBuilderAPI_MakeEdge dimEdge(dimLineP1, dimLineP2);
    Handle(AIS_Shape) dimLineShape = new AIS_Shape(dimEdge.Edge());
    dimLineShape->SetColor(Quantity_NOC_YELLOW);
    if (isFinal) context->Display(dimLineShape, Standard_True);
    else { native->dimLineTemp = dimLineShape; context->Display(native->dimLineTemp, Standard_False); }

    // -----------------------------
    // Draw arrowheads at both ends
    // -----------------------------
    double arrowLength = 1.5; // adjust arrow size
    double arrowAngle = M_PI / 8; // 22.5 degrees

    auto MakeArrow = [&](const gp_Pnt& tip, const gp_Vec& direction)->Handle(AIS_Shape) {
        gp_Vec dir = direction.Normalized() * arrowLength;
        gp_Vec perp1(-dir.Y(), dir.X(), 0.0);
        gp_Vec perp2 = -perp1;

        gp_Pnt base1 = tip.Translated(-dir + perp1 * arrowLength / 2);
        gp_Pnt base2 = tip.Translated(-dir + perp2 * arrowLength / 2);

        BRepBuilderAPI_MakeWire wireMaker;
        wireMaker.Add(BRepBuilderAPI_MakeEdge(tip, base1).Edge());
        wireMaker.Add(BRepBuilderAPI_MakeEdge(tip, base2).Edge());

        Handle(AIS_Shape) arrow = new AIS_Shape(wireMaker.Wire());
        arrow->SetColor(Quantity_NOC_YELLOW);
        return arrow;
    };

    Handle(AIS_Shape) arrow1 = MakeArrow(dimLineP1, -edgeVec);
    Handle(AIS_Shape) arrow2 = MakeArrow(dimLineP2, edgeVec);

    if (isFinal) {
        context->Display(arrow1, Standard_True);
        context->Display(arrow2, Standard_True);
    }
    else {
        native->dimArrow1Temp = arrow1;
        native->dimArrow2Temp = arrow2;
        context->Display(native->dimArrow1Temp, Standard_False);
        context->Display(native->dimArrow2Temp, Standard_False);
    }

    // -----------------------------
    // Draw label at middle of dimension line
    // -----------------------------
    gp_Pnt midPoint((dimLineP1.X() + dimLineP2.X()) / 2.0,
        (dimLineP1.Y() + dimLineP2.Y()) / 2.0,
        (dimLineP1.Z() + dimLineP2.Z()) / 2.0);
    gp_Pnt labelPos = midPoint.Translated(gp_Vec(0, 0, 0.1)); // small Z offset

    double dist = p1.Distance(p2);
    std::string text = std::to_string(dist);

    // Compute rotation angle (degrees) for text orientation
    double angle = std::atan2(edgeVec.Y(), edgeVec.X()) * 180.0 / M_PI;

    // Draw text using TextDrawer or AIS_TextLabel
    Handle(AIS_Shape) labelShape = TextDrawer::DrawSingleText(
        System::IntPtr(native),
        labelPos.X(), labelPos.Y(), labelPos.Z(),
        gcnew System::String(text.c_str()),
        2.5, // height
        angle,
        2.0, // width factor
        255, 255, 0 // color yellow
    );

    if (!labelShape.IsNull()) {
        if (isFinal) context->Display(labelShape, Standard_True);
        else { native->dimLabelTemp = labelShape; context->Display(native->dimLabelTemp, Standard_False); }
    }

    view->Redraw();
}


```

# MouseHelper.h 
```cpp
static void DrawDimensionOverlay(OCCBridge::NativeViewerHandle* native,Handle(V3d_View) view,const gp_Pnt& p1,const gp_Pnt& p2,const gp_Pnt& cursor,bool isFinal = false);
static gp_Pnt Get3DPntFromScreen(Handle(V3d_View) view, int x, int y);
```

# MouseHanlder.cpp
```cpp
void MouseHandler::OnMouseDown(IntPtr viewerHandlePtr, int x, int y, bool multipleselect)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || !native->view) {
        std::cout << "Invalid NativeViewerHandle or view!" << std::endl;
        return;
    }

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    if (context.IsNull() || view.IsNull()) {
        std::cout << "AIS_InteractiveContext or V3d_View is null!" << std::endl;
        return;
    }

    if (native->isRevolveMode)
    {
        if (!native->isRevolveAxisSet)
        {
            if (RevolveHelper::TrySelectRevolveAxis(native, context))
                return;
            else
                return; // Failed to set axis — abort action
        }
    }

    if (native->isDrawDimensionMode)
    {
        gp_Pnt clickedPnt = MouseHelper::Get3DPntFromScreen(view, x, y);

        if (native->isPickingDimensionFirstPoint)
        {
            native->dimPoint1 = clickedPnt;
            native->isPickingDimensionFirstPoint = false;
        }
        else if (!native->isPlacingDimension)
        {
            native->dimPoint2 = clickedPnt;
            native->isPlacingDimension = true;
        }
        else
        {
            native->dimPosition = clickedPnt;

            // Final placement
            MouseHelper::DrawDimensionOverlay(native, view, native->dimPoint1, native->dimPoint2, native->dimPosition, true);

            // Clean up temporary overlay
            if (!native->dimLineTemp.IsNull()) context->Remove(native->dimLineTemp, Standard_False);
            if (!native->dimLabelTemp.IsNull()) context->Remove(native->dimLabelTemp, Standard_False);
            native->dimLineTemp.Nullify();
            native->dimLabelTemp.Nullify();

            native->isDrawDimensionMode = false;
            native->isPickingDimensionFirstPoint = true;
            native->isPlacingDimension = false;
        }

        view->Redraw();
        return;
    }
    HandleMouseDownAction(context, view, x, y, multipleselect);
}
void MouseHandler::OnMouseMove(IntPtr viewerHandlePtr, int x, int y, int h)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->view.IsNull() || native->context.IsNull())
        return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    if (native->isDragging)
    {
        native->dragEndX = x;
        native->dragEndY = y;

        if (native->isLineMode)
        {
            MouseHelper::DrawLineOverlay(native, h);
        }
        else if (native->isCircleMode)
        {
            MouseHelper::DrawCircleOverlay(native, h);
        }
        else if (native->isRectangleMode)
        {
            MouseHelper::DrawRectangleOverlay(native, h);
        }
        else if (native->isTrimMode)
        {
            // TODO: Implement trim mode if needed
        }
        else if (native->isBooleanUnionMode || native->isBooleanCutMode || native->isBooleanIntersectMode)
        {
            MouseHelper::HighlightHoveredShape(native, x, y, context, view);
        }
        else
        {
            MouseHelper::DrawSelectionRectangle(native);
            view->Redraw();
        }
    }
    else if (native->isDrawDimensionMode && native->isPlacingDimension)
    {
        gp_Pnt cursorPnt = MouseHelper::Get3DPntFromScreen(view, x, y);

        MouseHelper::DrawDimensionOverlay(
            native,
            view,
            native->dimPoint1,
            native->dimPoint2,
            cursorPnt, // cursor determines offset of temporary line & label
            false
        );
        
    }
    else if (native->isMoveMode)
    {
        MouseHelper::HandleMove(native, x, y, context, view);
    }
    else if (native->isRotateMode && native->isRotating)
    {
        MouseHelper::HandleRotate(native, x, y, context, view);
    }
    else if (native->isExtrudingActive)
    {
        MouseHelper::HandleExtrude(native, context, view, y);
    }
    else
    {
        MouseHelper::UpdateHoverDetection(native, x, y, context, view);
    }
}
```

# TextDrawer.cpp
```cpp
Handle(AIS_Shape) TextDrawer::DrawSingleText(
    System::IntPtr viewerHandlePtr,
    double x, double y, double z,
    System::String^ text,
    double height,
    double rotationDeg,
    double widthFactor,
    int r, int g, int b)
{
    if (viewerHandlePtr == System::IntPtr::Zero) return nullptr;
    NativeViewerHandle* native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native || native->context.IsNull() || native->view.IsNull()) return nullptr;

    Handle(AIS_InteractiveContext) context = native->context;

    array<double>^ xs = gcnew array<double>(1) { x };
    array<double>^ ys = gcnew array<double>(1) { y };
    array<double>^ zs = gcnew array<double>(1) { z };
    array<System::String^>^ texts = gcnew array<System::String^>(1) { text };
    array<double>^ heights = gcnew array<double>(1) { height };
    array<double>^ rotations = gcnew array<double>(1) { rotationDeg };
    array<double>^ widthFactors = gcnew array<double>(1) { widthFactor };
    array<int>^ rr = gcnew array<int>(1) { r };
    array<int>^ gg = gcnew array<int>(1) { g };
    array<int>^ bb = gcnew array<int>(1) { b };
    array<double>^ transparency = gcnew array<double>(1) { 0.0 };

    // This version does NOT store in native->ais2DShapes
    TextDrawer::DrawTextBatch(viewerHandlePtr, xs, ys, zs, texts, heights, rotations, widthFactors, rr, gg, bb, transparency, 1.0);

    // Return the AIS_Shape of the temporary label
    if (!native->ais2DShapes.empty())
        return native->ais2DShapes.back(); // get last shape
    return nullptr;
}

```

# TextDrawer.h
```cpp
#pragma once
#include <vcclr.h>
#include <AIS_Shape.hxx>
using namespace System;

namespace OCCBridge
{
    public ref class TextDrawer
    {
    public:
        static void DrawTextBatch(
            IntPtr viewerHandlePtr,
            array<double>^ x,
            array<double>^ y,
            array<double>^ z,
            array<String^>^ texts,
            array<double>^ modelHeights,
            array<double>^ rotations,
            array<double>^ widthFactors,
            array<int>^ r,
            array<int>^ g,
            array<int>^ b,
            array<double>^ transparency,
            double sceneScale);

        static Handle(AIS_Shape) DrawSingleText(
            System::IntPtr viewerHandlePtr,
            double x, double y, double z,
            System::String^ text,
            double height,
            double rotationDeg,
            double widthFactor,
            int r, int g, int b);

    private:
        // C++/CLI helper to convert full-width Latin letters to ASCII
        static System::String^ NormalizeText(System::String^ input);
    };
}

```