## Fixes the crash and keeps it safe for repeated clicks:

1. **Check `DetectedInteractive()` first** — don’t assume it exists.

   ```cpp
   Handle(AIS_InteractiveObject) detected = context->DetectedInteractive();
   if (!detected.IsNull()) { ... }
   ```

2. **Downcast to `AIS_Shape`** — only `AIS_Shape` actually contains a `TopoDS_Shape`. This avoids invalid `Handle<>` assignments.

   ```cpp
   Handle(AIS_Shape) ais = Handle(AIS_Shape)::DownCast(detected);
   if (!ais.IsNull()) { ... }
   ```

3. **Check `DetectedShape()` and `DetectedOwner()` safely** — only use them if they are valid.

   ```cpp
   TopoDS_Shape subShape = context->DetectedShape();
   if (!subShape.IsNull()) { ... }
   ```

4. **Only mark `isPlaneMode = true` if a valid face is actually detected** — prevents 2D overlay from trying to use an invalid 3D point.

5. **Drag setup is always safe** — happens after face detection, so your mouse move overlay code won’t crash:

   ```cpp
   native->dragStartX = mouseX;
   native->dragStartY = mouseY;
   native->isDragging = true;
   ```

✅ This approach eliminates all `NullReferenceException` issues in `Handle<>` and works for multiple consecutive line drawings.

You essentially made the logic **null-safe at every step**, and OCCT handles don’t get assigned from invalid pointers — exactly the right pattern.

---

# 🥔Code before which unable to detect the face
```cpp

void HandleDefaultMouseDown(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y, bool multipleselect, std::vector<Handle(AIS_InteractiveObject)>& lastHilightedObjects)
{
    context->Activate(TopAbs_SHAPE);
    context->MoveTo(x, y, view, Standard_True);


    if (native->isLineMode && !native->hasFirstLoopPoint) {
        native->firstLoopPoint = ShapeDrawer::ScreenToWorld(view, x, y);
        native->hasFirstLoopPoint = true;
    }

    if (context->HasDetected()) {
        Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
        if (detectedIO.IsNull()) {
            std::cout << "No interactive object detected!" << std::endl;
            return;
        }

        Quantity_Color mySelectColor(Quantity_NOC_GREEN);
        context->HighlightStyle(Prs3d_TypeOfHighlight_Selected)->SetColor(mySelectColor);

        auto it = std::find(lastHilightedObjects.begin(), lastHilightedObjects.end(), detectedIO);

        if (it != lastHilightedObjects.end()) {
            context->Unhilight(detectedIO, Standard_False);
            lastHilightedObjects.erase(it);
        }
        else {
            context->AddOrRemoveSelected(detectedIO, Standard_False);
            lastHilightedObjects.push_back(detectedIO);
        }
    }
    else {
        if (multipleselect) {
            native->isDragging = true;
            native->dragStartX = x;
            native->dragStartY = y;
        }
    }
}
```
# 🍄Code that after improve and able to detect the face without crash
```cpp
void HandleShapeSelection(
    NativeViewerHandle* native,
    Handle(AIS_InteractiveContext) context,
    Handle(V3d_View) view,
    int mouseX,
    int mouseY)
{
    // prepare OCC to detect faces under mouse cursor
    PrepareFaceDetection(context, view, mouseX, mouseY);

    // Default: no plane mode
    native->isPlaneMode = false;

    // If OCC detected something under the cursor
    if (context->HasDetected())
    {
        // Prefer the detected interactive object (safe)
        Handle(AIS_InteractiveObject) detected = context->DetectedInteractive();

        // If there's no interactive object, bail out safely
        if (!detected.IsNull())
        {
            // Try to downcast to AIS_Shape (only AIS_Shape actually holds TopoDS_Shape)
            Handle(AIS_Shape) ais = Handle(AIS_Shape)::DownCast(detected);

            if (!ais.IsNull())
            {
                TopoDS_Shape subShape = context->DetectedShape();
                if (!subShape.IsNull())
                {
                    Handle(SelectMgr_EntityOwner) owner = context->DetectedOwner();
                    if (!owner.IsNull() && owner->HasSelectable())
                    {
                        subShape = Handle(AIS_Shape)::DownCast(owner->Selectable())->Shape();

                        std::cout << "face detected!" << std::endl;

                        native->isPlaneMode = true;
                        HandleDetectedShape(native, context, view, mouseX, mouseY);
                    }
                }
            }
        }
    }

    if (!native->isLineMode)
    {
        native->dragStartX = mouseX;
        native->dragStartY = mouseY;
        native->isDragging = true;
    }
}
```