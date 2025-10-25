## Overview

This tutorial shows how to implement smooth, intuitive rotation of a selected 3D model using mouse drag in an OpenCascade viewer. The model will rotate horizontally (left-right mouse movement) and vertically (up-down mouse movement), giving full 2D rotation control.

---

## 1. Setup: Update NativeViewerHandle.h

Add state variables to handle rotation:

```cpp
// 🌀 Rotation state
bool isRotateMode = false;                     // Whether rotate mode is active
bool isRotating = false;                        // Whether currently dragging for rotation
int lastMouseX = 0;                             // Last mouse X position (pixels)
int lastMouseY = 0;                             // Last mouse Y position (pixels)
Handle(AIS_InteractiveObject) rotatingObject;  // The object currently being rotated
```

---

## 2. OnMouseDown: Start Rotation

Detect clicked object and initialize rotation:

```cpp
if (native->isRotateMode) {
    // 🔍 Detect object under mouse
    context->MoveTo(x, y, view, Standard_True);
    if (!context->HasDetected())
        return;

    native->rotatingObject = context->DetectedInteractive();
    if (native->rotatingObject.IsNull())
        return;

    // 🎯 Store initial mouse position
    native->lastMouseX = x;
    native->lastMouseY = y;
    native->isRotating = true;

    std::cout << "🔄 Rotation started.\n";
}
```

---

## 3. OnMouseMove: Perform Rotation

Apply rotation based on mouse movement delta:

```cpp
else if (native->isRotateMode && native->isRotating)
{
    // 🖱 Mouse movement delta
    int deltaX = x - native->lastMouseX;
    int deltaY = y - native->lastMouseY;

    // 🧮 Rotation sensitivity: degrees per pixel
    double sensitivity = 0.5;

    // ⏩ Convert delta pixels to radians for rotation
    double angleX = deltaY * sensitivity * (M_PI / 180.0);  // vertical move → rotate X-axis
    double angleZ = deltaX * sensitivity * (M_PI / 180.0);  // horizontal move → rotate Z-axis

    Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(native->rotatingObject);
    if (!aisShape.IsNull())
    {
        TopoDS_Shape originalShape = aisShape->Shape();

        // 📦 Compute bounding box center as rotation pivot
        Bnd_Box bbox;
        BRepBndLib::Add(originalShape, bbox);
        Standard_Real xmin, ymin, zmin, xmax, ymax, zmax;
        bbox.Get(xmin, ymin, zmin, xmax, ymax, zmax);
        gp_Pnt center((xmin + xmax) / 2.0, (ymin + ymax) / 2.0, (zmin + zmax) / 2.0);

        // 🎯 Define rotation axes centered on bounding box
        gp_Ax1 axisX(center, gp::DX()); // X-axis
        gp_Ax1 axisZ(center, gp::DZ()); // Z-axis

        // 🔄 Create rotation transforms
        gp_Trsf trsfX, trsfZ;
        trsfX.SetRotation(axisX, angleX);
        trsfZ.SetRotation(axisZ, angleZ);

        // ➕ Combine rotations (apply X then Z)
        gp_Trsf combinedTrsf = trsfX.Multiplied(trsfZ);

        // 🔧 Apply combined transform
        TopoDS_Shape rotatedShape = BRepBuilderAPI_Transform(originalShape, combinedTrsf).Shape();

        // 🧱 Update AIS_Shape geometry
        aisShape->Set(rotatedShape);

        // 🎨 Update selection highlight
        context->MoveTo(x, y, view, Standard_True);

        // 🖼 Redisplay the shape
        context->Redisplay(aisShape, Standard_False);

        // 🔄 Redraw the view
        view->Redraw();

        std::cout << "🔄 Rotated object by " 
                  << (angleX * 180.0 / M_PI) << "° around X and "
                  << (angleZ * 180.0 / M_PI) << "° around Z\n";
    }

    // 📌 Update last mouse position for next move event
    native->lastMouseX = x;
    native->lastMouseY = y;
}
```

---

## 4. OnMouseUp: Finish Rotation

Stop rotation on mouse release:

```cpp
if (native->isRotateMode && native->isRotating)
{
    native->isRotating = false;
    native->rotatingObject.Nullify();
    std::cout << "✅ Rotation finished.\n";
}
```

---

## Summary of Key Points

* 🔄 **Two-axis rotation**: Horizontal mouse movement rotates around vertical axis (Z), vertical mouse movement rotates around horizontal axis (X).
* 🎯 **Pivot at bounding box center** ensures natural rotation.
* 🖼 **Redisplay and redraw** force visual update.
* 📌 **Track last mouse position** to compute deltas smoothly.
* 🎨 **MoveTo** on context updates the highlight and cursor correctly.

---

## Optional Enhancements

* Add rotation around Y axis for full 3D rotation.
* Use keyboard modifiers (Shift, Ctrl) to select rotation axis.
* Smooth rotation animation with interpolation.

---
