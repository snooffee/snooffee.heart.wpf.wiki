# 🟢 Tutorial: 3D Model Face-to-Face Mating with Open CASCADE

This tutorial teaches how to **select faces of two 3D models and mate them together**, taking into account any prior rotations or transformations, exactly like professional CAD software (Inventor/SolidWorks).

We will cover:

1. Mouse setup for mate mode
2. Face selection and detection
3. Computing normals and center points
4. Calculating transformation to align faces
5. Applying transformation while preserving existing rotation
6. Redrawing the view

---

## Step 1️⃣: Mouse Handling for Mate Mode

Your application must know when the user is in **Mate Mode**.

```cpp
void MouseHandler::HandleMouseDownAction(
    Handle(AIS_InteractiveContext) context, 
    Handle(V3d_View) view, 
    int x, int y, 
    bool multipleselect)
{
    switch (MouseHandler::GetCurrentMode())
    {
    case MouseMode::MateAlignment:      // 🔹 Mate mode
        HandleMateModeMouseDown(context, view, x, y);
        break;
    case MouseMode::Move:                // 🔹 Move mode
        HandleMoveModeMouseDown(context, view, x, y);
        break;
    case MouseMode::Rotate:              // 🔹 Rotate mode
        HandleRotateModeMouseDown(context, view, x, y);
        break;
    case MouseMode::Default:             // 🔹 Default selection
    default:
        HandleDefaultMouseDown(context, view, x, y, multipleselect);
        break;
    }
}
```

✅ **Explanation:**

* The `MouseMode` enum determines the current action.
* When `MateAlignment` is active, it delegates to `HandleMateModeMouseDown`.

---

## Step 2️⃣: Selecting Faces for Mating

We need to **detect the face under the cursor**:

```cpp
void MouseHandler::HandleMateModeMouseDown(
    Handle(AIS_InteractiveContext) context, 
    Handle(V3d_View) view, 
    int x, int y) 
{
    // 🔹 Activate face selection
    context->Deactivate();
    context->Activate(TopAbs_FACE);

    context->MoveTo(x, y, view, Standard_True);
    if (!context->HasDetected()) {
        std::cout << "⚠️ No object detected under cursor!" << std::endl;
        return;
    }

    Handle(AIS_Shape) detected = Handle(AIS_Shape)::DownCast(context->DetectedInteractive());
    if (detected.IsNull()) {
        std::cout << "⚠️ No valid shape detected!" << std::endl;
        return;
    }

    TopoDS_Shape subShape = context->DetectedShape();
    if (subShape.IsNull()) {
        // Fallback if DetectedShape failed
        Handle(SelectMgr_EntityOwner) owner = context->DetectedOwner();
        if (!owner.IsNull() && owner->HasSelectable()) {
            subShape = Handle(AIS_Shape)::DownCast(owner->Selectable())->Shape();
        }
    }

    if (subShape.IsNull() || subShape.ShapeType() != TopAbs_FACE) {
        std::cout << "⚠️ No face detected!" << std::endl;
        return;
    }

    TopoDS_Face clickedFace = TopoDS::Face(subShape);

    // 🟢 First face selection
    if (!native->hasFirstMateSelected) {
        native->firstMateShape = detected;
        native->firstMateFace = new TopoDS_Face(clickedFace);
        native->hasFirstMateSelected = true;
        return;
    }

    // 🟢 Second face selection → perform mate
    if (native->firstMateShape.IsNull() || native->firstMateFace == nullptr) {
        std::cout << "❌ Invalid first selection!" << std::endl;
        native->hasFirstMateSelected = false;
        return;
    }

    TopoDS_Face face1 = *(native->firstMateFace);
    TopoDS_Face face2 = clickedFace;

    MateHelper::HandleFaceAlignment(context, view,
        native->firstMateShape, face1,
        detected, face2);

    // Cleanup
    delete native->firstMateFace;
    native->firstMateFace = nullptr;
    native->hasFirstMateSelected = false;

    view->Redraw();
}
```

✅ **Explanation:**

* **First click:** stores the face as the first mate reference.
* **Second click:** calculates and applies the alignment to mate the first object to the second.
* Supports **multiple selections and fallback detection** if the direct shape detection fails.

---

## Step 3️⃣: Computing Face Normals and Centers

We need accurate normals and centers for **world-space mating**:

```cpp
gp_Vec MateHelper::ComputeNormal(const TopoDS_Face& face) 
{
    BRepAdaptor_Surface surface(face, Standard_True);
    Standard_Real uMid = (surface.FirstUParameter() + surface.LastUParameter()) / 2.0;
    Standard_Real vMid = (surface.FirstVParameter() + surface.LastVParameter()) / 2.0;

    GeomLProp_SLProps props(surface.Surface().Surface(), uMid, vMid, 1, 1e-6);
    if (!props.IsNormalDefined()) {
        std::cerr << "⚠️ Normal not defined for this face!" << std::endl;
        return gp_Vec(0, 0, 1);
    }

    gp_Dir normal = props.Normal();
    if (face.Orientation() == TopAbs_REVERSED)
        normal.Reverse();

    return gp_Vec(normal);
}
```

✅ **Explanation:**

* Computes a **smooth normal** at the face center.
* Accounts for reversed faces (`TopAbs_REVERSED`).
* Used for **directional alignment** in mating.

---

## Step 4️⃣: Computing Mate Transformation

```cpp
gp_Trsf MateHelper::ComputeFaceToFaceMate(
    const gp_Pnt& p1, const gp_Vec& n1,
    const gp_Pnt& p2, const gp_Vec& n2)
{
    gp_Vec normal1 = n1.Normalized();
    gp_Vec normal2 = n2.Normalized();
    gp_Vec target = -normal2;

    gp_Vec axis = normal1.Crossed(target);
    double dot = normal1.Dot(target);

    gp_Trsf rotation;

    if (axis.Magnitude() < 1e-9) {
        // Parallel or anti-parallel
        if (dot < 0.9999) {
            gp_Vec ref(1,0,0);
            if (Abs(normal1.X()) > 0.9) ref = gp_Vec(0,1,0);
            axis = normal1.Crossed(ref);
            axis.Normalize();
            rotation.SetRotation(gp_Ax1(p1, gp_Dir(axis)), M_PI);
        } else {
            rotation.SetRotation(gp_Ax1(p1, gp::DZ()), 0.0);
        }
    } else {
        axis.Normalize();
        double angle = acos(std::clamp(dot, -1.0, 1.0));
        rotation.SetRotation(gp_Ax1(p1, gp_Dir(axis)), angle);
    }

    gp_Pnt p1_rotated = p1.Transformed(rotation);
    gp_Vec translationVec(p1_rotated, p2);
    gp_Trsf translation;
    translation.SetTranslation(translationVec);

    return translation.Multiplied(rotation);
}
```

✅ **Explanation:**

* Rotates the first face normal to **opposite of second face normal**.
* Handles **parallel/anti-parallel edge cases**.
* Computes translation to align **face centers**.
* Returns a single `gp_Trsf` combining rotation + translation.

---

## Step 5️⃣: Applying Transformation Safely

```cpp
void MateHelper::HandleFaceAlignment(
    Handle(AIS_InteractiveContext) context,
    Handle(V3d_View) view,
    Handle(AIS_Shape) aisShape1,
    const TopoDS_Face& face1,
    Handle(AIS_Shape) aisShape2,
    const TopoDS_Face& face2)
{
    if (aisShape1.IsNull() || aisShape2.IsNull())
        return;

    gp_Trsf loc1 = aisShape1->LocalTransformation();
    gp_Trsf loc2 = aisShape2->LocalTransformation();

    TopoDS_Face face1_world = TopoDS::Face(BRepBuilderAPI_Transform(face1, loc1, true).Shape());
    TopoDS_Face face2_world = TopoDS::Face(BRepBuilderAPI_Transform(face2, loc2, true).Shape());

    gp_Vec normal1 = ComputeNormal(face1_world);
    gp_Vec normal2 = ComputeNormal(face2_world);

    BRepAdaptor_Surface surf1(face1_world);
    BRepAdaptor_Surface surf2(face2_world);

    gp_Pnt p1 = surf1.Value((surf1.FirstUParameter()+surf1.LastUParameter())/2.0,
                            (surf1.FirstVParameter()+surf1.LastVParameter())/2.0);
    gp_Pnt p2 = surf2.Value((surf2.FirstUParameter()+surf2.LastUParameter())/2.0,
                            (surf2
```


.FirstVParameter()+surf2.LastVParameter())/2.0);

```
gp_Trsf mateWorld = ComputeFaceToFaceMate(p1, normal1, p2, normal2);

// 🔹 Convert world transformation into local space of aisShape1
gp_Trsf mateLocal = loc1.Inverted().Multiplied(mateWorld).Multiplied(loc1);

gp_Trsf finalTrsf = aisShape1->LocalTransformation().Multiplied(mateLocal);
aisShape1->SetLocalTransformation(finalTrsf);

context->Redisplay(aisShape1, Standard_False);
view->Redraw();
```

}

````

✅ **Explanation:**  
- **Transforms faces into world space**.  
- Computes mate transformation in world space.  
- **Converts to local space of first shape** to preserve existing rotation.  
- Applies transformation and redraws.

---

## Step 6️⃣: Rotating Models

```cpp
void MouseHandler::HandleRotate(
    NativeViewerHandle* native, int x, int y,
    Handle(AIS_InteractiveContext) context, Handle(V3d_View) view) 
{
    int deltaX = x - native->lastMouseX;
    int deltaY = y - native->lastMouseY;
    double sensitivity = 0.5; // degrees per pixel

    double angleX = deltaY * sensitivity * (M_PI / 180.0);
    double angleZ = deltaX * sensitivity * (M_PI / 180.0);

    Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(native->rotatingObject);
    if (aisShape.IsNull()) return;

    TopoDS_Shape originalShape = aisShape->Shape();

    Bnd_Box bbox;
    BRepBndLib::Add(originalShape, bbox);
    Standard_Real xmin, ymin, zmin, xmax, ymax, zmax;
    bbox.Get(xmin, ymin, zmin, xmax, ymax, zmax);
    gp_Pnt center((xmin+xmax)/2.0,(ymin+ymax)/2.0,(zmin+zmax)/2.0);

    gp_Trsf trsfX, trsfZ;
    trsfX.SetRotation(gp_Ax1(center, gp::DX()), angleX);
    trsfZ.SetRotation(gp_Ax1(center, gp::DZ()), angleZ);
    gp_Trsf combinedTrsf = trsfX.Multiplied(trsfZ);

    gp_Trsf currentTrsf = aisShape->LocalTransformation();
    gp_Trsf newTrsf = currentTrsf.Multiplied(combinedTrsf);

    aisShape->SetLocalTransformation(newTrsf);

    context->MoveTo(x, y, view, Standard_True);
    context->Redisplay(aisShape, Standard_False);
    view->Redraw();

    native->lastMouseX = x;
    native->lastMouseY = y;
}
````

✅ **Explanation:**

* Rotates the object around its **bounding box center**.
* Updates **local transformation** to preserve rotations for later mating.

---

## 🔹 Summary

With this tutorial:

* Users can **click a face on one model**, then **click a face on another model** to mate them.
* The mating **works even if one or both models have been rotated** before.
* Normal vectors and centers ensure alignment is accurate.
* Transformation math preserves existing rotations and positions.
* Redrawing updates the view immediately for smooth interaction.

---

💡 **Next Steps / Enhancements:**

* Add **angle mate** (90°, 45°) by extending `ComputeFaceToFaceMate`.
* Support **edge-to-edge or vertex-to-vertex mate**.
* Add **snapping visualization** with temporary highlight.
* Integrate **undo/redo for mate operations**.

---

# 🥔 Code
## MateHelper.cpp
```cpp
#include "pch.h"
#include "MateHelper.h"
#include <AIS_Shape.hxx>
#include <BRepAdaptor_Surface.hxx>
#include <BRepBuilderAPI_Transform.hxx>
#include <cmath>
#include <GeomLProp_SLProps.hxx>
#include <gp_Pnt.hxx>
#include <gp_Trsf.hxx>
#include <gp_Vec.hxx>
#include <iostream>
#include <TopExp_Explorer.hxx>

// ✅ Compute normal vector of a face (world coordinates)
gp_Vec MateHelper::ComputeNormal(const TopoDS_Face& face)
{
    BRepAdaptor_Surface surface(face, Standard_True);

    Standard_Real uMid = (surface.FirstUParameter() + surface.LastUParameter()) / 2.0;
    Standard_Real vMid = (surface.FirstVParameter() + surface.LastVParameter()) / 2.0;

    GeomLProp_SLProps props(surface.Surface().Surface(), uMid, vMid, 1, 1e-6);
    if (!props.IsNormalDefined())
    {
        std::cerr << "⚠️ Normal not defined for this face!" << std::endl;
        return gp_Vec(0, 0, 1);
    }

    gp_Dir normal = props.Normal();
    if (face.Orientation() == TopAbs_REVERSED)
        normal.Reverse();

    return gp_Vec(normal);
}

// ✅ Compute transformation to align two faces
gp_Trsf MateHelper::ComputeFaceToFaceMate(const gp_Pnt& p1, const gp_Vec& n1,const gp_Pnt& p2, const gp_Vec& n2)
{
    gp_Vec normal1 = n1.Normalized();
    gp_Vec normal2 = n2.Normalized();
    gp_Vec target = -normal2;

    gp_Vec axis = normal1.Crossed(target);
    double dot = normal1.Dot(target);

    gp_Trsf rotation;

    if (axis.Magnitude() < 1e-9)
    {
        // Parallel or anti-parallel
        if (dot < 0.9999)
        {
            gp_Vec ref(1, 0, 0);
            if (Abs(normal1.X()) > 0.9)
                ref = gp_Vec(0, 1, 0);

            axis = normal1.Crossed(ref);
            axis.Normalize();

            gp_Ax1 ax(p1, gp_Dir(axis));
            rotation.SetRotation(ax, M_PI);
        }
        else
        {
            rotation.SetRotation(gp_Ax1(p1, gp::DZ()), 0.0);
        }
    }
    else
    {
        axis.Normalize();
        double angle = acos(ClampValue(dot, -1.0, 1.0));
        gp_Ax1 ax(p1, gp_Dir(axis));
        rotation.SetRotation(ax, angle);
    }

    gp_Pnt p1_rotated = p1.Transformed(rotation);
    gp_Vec translationVec(p1_rotated, p2);

    gp_Trsf translation;
    translation.SetTranslation(translationVec);

    return translation.Multiplied(rotation);
}

// ✅ Apply transformation to shape
void MateHelper::ApplyTransformationToShape(TopoDS_Shape& shape, const gp_Trsf& transform)
{
    BRepBuilderAPI_Transform transformer(shape, transform, Standard_True);
    if (!transformer.IsDone())
    {
        std::cerr << "❌ Transformation failed!" << std::endl;
        return;
    }
    shape = transformer.Shape();
}

// ✅ Handle face alignment (manual selection mode)
void MateHelper::HandleFaceAlignment(Handle(AIS_InteractiveContext) context,Handle(V3d_View) view,Handle(AIS_Shape) aisShape1,const TopoDS_Face& face1,Handle(AIS_Shape) aisShape2,const TopoDS_Face& face2)
{
    if (aisShape1.IsNull() || aisShape2.IsNull())
        return;

    // Transform face2 to world coordinates
    //gp_Trsf loc2 = aisShape2->LocalTransformation();
    //TopoDS_Face face2_world = TopoDS::Face(BRepBuilderAPI_Transform(face2, loc2, true).Shape());
    // ✅ Apply both shape transformations to world space
    gp_Trsf loc1 = aisShape1->LocalTransformation();
    gp_Trsf loc2 = aisShape2->LocalTransformation();

    TopoDS_Face face1_world = TopoDS::Face(BRepBuilderAPI_Transform(face1, loc1, true).Shape());
    TopoDS_Face face2_world = TopoDS::Face(BRepBuilderAPI_Transform(face2, loc2, true).Shape());


    gp_Vec normal1 = ComputeNormal(face1_world);
    gp_Vec normal2 = ComputeNormal(face2_world);

    BRepAdaptor_Surface surf1(face1_world);
    BRepAdaptor_Surface surf2(face2_world);

    gp_Pnt p1 = surf1.Value((surf1.FirstUParameter() + surf1.LastUParameter()) / 2.0,
                            (surf1.FirstVParameter() + surf1.LastVParameter()) / 2.0);

    gp_Pnt p2 = surf2.Value((surf2.FirstUParameter() + surf2.LastUParameter()) / 2.0,
                            (surf2.FirstVParameter() + surf2.LastVParameter()) / 2.0);

    gp_Trsf mateWorld = ComputeFaceToFaceMate(p1, normal1, p2, normal2);

    // --- Convert world transformation to local space of aisShape1 ---
    gp_Trsf mateLocal = loc1.Inverted().Multiplied(mateWorld).Multiplied(loc1);


    //TopoDS_Shape shape1 = aisShape1->Shape();
    //ApplyTransformationToShape(shape1, transformation);
    //aisShape1->Set(shape1);
    // ✅ Combine existing local transformation with computed transformation
    gp_Trsf finalTrsf = aisShape1->LocalTransformation().Multiplied(mateLocal);
    aisShape1->SetLocalTransformation(finalTrsf);

    context->Redisplay(aisShape1, Standard_False);
    view->Redraw();
}

```

# Tip to solve the Mate issue

**classic misalignment issue** caused by how OpenCascade handles local vs global transformations when a shape is rotated using your `HandleRotate()` method.

Let’s go step-by-step and fix it properly so **mating works even after rotation**.


## 🧩 Root Cause

When you rotate an object using:

```cpp
aisShape->Set(rotatedShape);
```

you are **baking** the rotation into the shape’s geometry itself (BRep).
However, the `AIS_Shape`’s internal transformation (`aisShape->LocalTransformation()`) is **not updated** — it remains identity.

Therefore, when you later compute face normals or centers in `MateHelper`, it still thinks the shape is unrotated.

That’s why the face-to-face alignment breaks after a rotation.

---

## ✅ Correct Fix

### 🔹 Step 1. Modify `HandleRotate()` to apply rotation as a *local transformation*, not baked geometry

Replace this section in your current `HandleRotate()`:

```cpp
TopoDS_Shape rotatedShape = BRepBuilderAPI_Transform(originalShape, combinedTrsf).Shape();
aisShape->Set(rotatedShape);
```

with this:

```cpp
// ✅ Combine with existing local transformation
gp_Trsf currentTrsf = aisShape->LocalTransformation();
gp_Trsf newTrsf = currentTrsf.Multiplied(combinedTrsf);

// Apply new transformation to AIS_Shape (keeps geometry intact)
aisShape->SetLocalTransformation(newTrsf);
```

👉 This keeps the **geometry clean**, while maintaining a separate transformation matrix
that can be retrieved later with `aisShape->LocalTransformation()` in your MateHelper code.

---

### 🔹 Step 2. In `MateHelper`, correctly apply both objects’ transformations

In both versions of your `HandleFaceAlignment`, you only applied the detected shape’s (`aisShape2`) transformation.
But if the **moving shape** (`aisShape1`) was rotated, that rotation must also be considered.

Update the section where you prepare `face1` and `face2` like this 👇

Replace:

```cpp
gp_Trsf loc2 = aisShape2->LocalTransformation();
face2 = TopoDS::Face(BRepBuilderAPI_Transform(face2, loc2, true).Shape());
```

with:

```cpp
// ✅ Apply both shape transformations to world space
gp_Trsf loc1 = aisShape1->LocalTransformation();
gp_Trsf loc2 = aisShape2->LocalTransformation();

TopoDS_Face face1_world = TopoDS::Face(BRepBuilderAPI_Transform(face1, loc1, true).Shape());
TopoDS_Face face2_world = TopoDS::Face(BRepBuilderAPI_Transform(face2, loc2, true).Shape());
```

Then compute normals and centers using these world faces:

```cpp
gp_Vec normal1 = ComputeNormal(face1_world);
gp_Vec normal2 = ComputeNormal(face2_world);

BRepAdaptor_Surface surf1(face1_world);
BRepAdaptor_Surface surf2(face2_world);
```

---

### 🔹 Step 3. Use the transformed point back in local coordinates

When applying the transformation to `shape1`,
we’re working in world coordinates, but the final placement must happen respecting the AIS local transform.

So replace this:

```cpp
ApplyTransformationToShape(shape1, transformation);
aisShape1->Set(shape1);
```

with this:

```cpp
// ✅ Combine existing local transformation with computed transformation
gp_Trsf finalTrsf = aisShape1->LocalTransformation().Multiplied(transformation);
aisShape1->SetLocalTransformation(finalTrsf);
```

No need to modify the geometry (`shape1`);
the transformation now happens purely through local matrices — consistent with how rotation is applied.

---

## 💡 Summary of the Fix

| Problem                                  | Fix                                                          |
| ---------------------------------------- | ------------------------------------------------------------ |
| Rotations were baked into shape geometry | Apply as `LocalTransformation()`                             |
| Only target face’s transformation used   | Apply both moving & target AIS transforms                    |
| Shape set again after mating             | Use `SetLocalTransformation()` instead of modifying geometry |

---

## ✅ Final Results

After these changes:

* Rotations via `HandleRotate()` are preserved via transformation matrix.
* `MateHelper` correctly uses the rotated world orientation.
* Mating two faces works regardless of prior rotations or translations.
* Shapes remain “clean” (no cumulative geometry rebuilds).


---

The fix is:

1. **Bring both faces to world coordinates** (you are already doing this correctly).
2. **Compute the mate transformation in the first object’s local coordinate system**, not world coordinates.

   * This means you must **transform the world-space transformation back into the local space of `aisShape1`** before applying it.

---

### Fixed `HandleFaceAlignment` (manual selection mode)

```cpp
void MateHelper::HandleFaceAlignment(
    Handle(AIS_InteractiveContext) context,
    Handle(V3d_View) view,
    Handle(AIS_Shape) aisShape1,
    const TopoDS_Face& face1,
    Handle(AIS_Shape) aisShape2,
    const TopoDS_Face& face2)
{
    if (aisShape1.IsNull() || aisShape2.IsNull())
        return;

    // --- Get local transformations ---
    gp_Trsf loc1 = aisShape1->LocalTransformation();
    gp_Trsf loc2 = aisShape2->LocalTransformation();

    // --- Transform both faces to world coordinates ---
    TopoDS_Face face1_world = TopoDS::Face(BRepBuilderAPI_Transform(face1, loc1, true).Shape());
    TopoDS_Face face2_world = TopoDS::Face(BRepBuilderAPI_Transform(face2, loc2, true).Shape());

    // --- Compute normals in world space ---
    gp_Vec normal1 = ComputeNormal(face1_world);
    gp_Vec normal2 = ComputeNormal(face2_world);

    // --- Compute face centers in world space ---
    BRepAdaptor_Surface surf1(face1_world);
    BRepAdaptor_Surface surf2(face2_world);

    gp_Pnt p1 = surf1.Value((surf1.FirstUParameter() + surf1.LastUParameter()) / 2.0,
                            (surf1.FirstVParameter() + surf1.LastVParameter()) / 2.0);

    gp_Pnt p2 = surf2.Value((surf2.FirstUParameter() + surf2.LastUParameter()) / 2.0,
                            (surf2.FirstVParameter() + surf2.LastVParameter()) / 2.0);

    // --- Compute mate transformation in world coordinates ---
    gp_Trsf mateWorld = ComputeFaceToFaceMate(p1, normal1, p2, normal2);

    // --- Convert world transformation to local space of aisShape1 ---
    gp_Trsf mateLocal = loc1.Inverted().Multiplied(mateWorld).Multiplied(loc1);

    // --- Apply to shape1 ---
    gp_Trsf finalTrsf = loc1.Multiplied(mateLocal);
    aisShape1->SetLocalTransformation(finalTrsf);

    // --- Redisplay ---
    context->Redisplay(aisShape1, Standard_False);
    view->Redraw();

    std::cout << "✅ Face alignment complete (fixed for rotated first object).\n";
}
```

---

### ✅ Key Changes

1. **Compute mate in world space**, as before.
2. **Convert it to the first object’s local coordinate system** before applying:

```cpp
gp_Trsf mateLocal = loc1.Inverted().Multiplied(mateWorld).Multiplied(loc1);
gp_Trsf finalTrsf = loc1.Multiplied(mateLocal);
```

This ensures that any **existing rotation/translation of the first object** is respected, and mating works correctly regardless of prior rotations.

---

If you want, I can also **fix your mouse-picking version of `HandleFaceAlignment`** and `HandleRotate` so all mating cases work 100% correctly in your app.

Do you want me to do that next?
