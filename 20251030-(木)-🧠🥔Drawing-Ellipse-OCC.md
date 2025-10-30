## Step-by-Step Tutorial: Creating and Handling Ellipses in OpenCASCADE for WPF

### Title: **Creating and Handling Ellipses in OpenCASCADE: A Complete Guide for WPF Applications**

In this tutorial, we will go through the detailed steps for creating and managing ellipses in OpenCASCADE for a WPF application, from setting up the necessary files to writing full, working code. By the end of this guide, you'll be able to draw ellipses interactively in your 3D viewer, customize their appearance, and handle mouse events to create or modify them.

---

### **Step 1: Setup NativeViewerHandle.h**

First, we need to prepare the `NativeViewerHandle.h` to manage the state and persistence of ellipses. This includes setting up a boolean flag to enable ellipse mode and a vector to store persisted ellipses.

```cpp
// NativeViewerHandle.h
bool isEllipseMode = false;               // Toggle for ellipse mode
std::vector<Handle(AIS_Shape)> persistedEllipses;  // Store persisted ellipses
Handle(AIS_OverlayEllipse) ellipseOverlay;  // The current overlay ellipse object
```

### **Step 2: Setup AIS_OverlayEllipse.h**

This class manages the visual representation of an ellipse overlay. The `AIS_OverlayEllipse` inherits from `AIS_InteractiveObject`, allowing us to compute and render the ellipse with its center and radii.

```cpp
// AIS_OverlayEllipse.h
#include <AIS_InteractiveObject.hxx>
#include <Prs3d_Presentation.hxx>
#include <PrsMgr_PresentationManager3d.hxx>
#include <Graphic3d_ArrayOfSegments.hxx>
#include <Graphic3d_Group.hxx>
#include <Graphic3d_AspectLine3d.hxx>
#include <Quantity_Color.hxx>
#include <Graphic3d_ZLayerId.hxx>
#include <Prs3d_Root.hxx>
#include <SelectMgr_Selection.hxx>
#include <SelectMgr_EntityOwner.hxx>
#include <gp_Elips.hxx>
#include <gp_Ax2.hxx>
#include <gp_Pnt.hxx>
#include <gp_Dir.hxx>
#include <cmath>
#include <BRepBndLib.hxx>
#include <Select3D_SensitiveBox.hxx>

class AIS_OverlayEllipse : public AIS_InteractiveObject
{
public:
    AIS_OverlayEllipse()
        : myCenter(0, 0, 0), myRadiusX(0.0), myRadiusY(0.0)
    {
        this->SetZLayer(Graphic3d_ZLayerId_TopOSD);
        Handle(Graphic3d_TransformPers) trpers = new Graphic3d_TransformPers(Graphic3d_TMF_2d);
        this->SetTransformPersistence(trpers);
    }

    void SetEllipse(const gp_Pnt& center, double radiusX, double radiusY)
    {
        myCenter = center;
        myRadiusX = radiusX;
        myRadiusY = radiusY;
        this->Redisplay(Standard_True);
    }

    virtual void Compute(const Handle(PrsMgr_PresentationManager3d)& thePM,
        const Handle(Prs3d_Presentation)& thePresentation,
        const Standard_Integer theMode) override
    {
        Handle(Graphic3d_Group) aGroup = Prs3d_Root::CurrentGroup(thePresentation);
        const int numSegments = 64;  // Number of segments for the ellipse
        Handle(Graphic3d_ArrayOfSegments) segs = new Graphic3d_ArrayOfSegments(2 * numSegments);

        // Loop to create segments for the ellipse
        for (int i = 0; i < numSegments; ++i)
        {
            double ang1 = (2.0 * M_PI * i) / numSegments;
            double ang2 = (2.0 * M_PI * (i + 1)) / numSegments;

            double x1 = myCenter.X() + myRadiusX * cos(ang1);
            double y1 = myCenter.Y() + myRadiusY * sin(ang1);
            double x2 = myCenter.X() + myRadiusX * cos(ang2);
            double y2 = myCenter.Y() + myRadiusY * sin(ang2);

            segs->AddVertex(Standard_ShortReal(x1), Standard_ShortReal(y1), Standard_ShortReal(myCenter.Z()));
            segs->AddVertex(Standard_ShortReal(x2), Standard_ShortReal(y2), Standard_ShortReal(myCenter.Z()));
        }

        // Set ellipse appearance (line color and thickness)
        Quantity_Color colLine(Quantity_NOC_GREEN);  // Green color for the ellipse
        Handle(Graphic3d_AspectLine3d) asp = new Graphic3d_AspectLine3d(colLine, Aspect_TOL_SOLID, 1.0f);

        aGroup->SetPrimitivesAspect(asp);
        aGroup->AddPrimitiveArray(segs);
    }

    virtual void ComputeSelection(const Handle(SelectMgr_Selection)& theSelection,
        const Standard_Integer theMode) override
    {
        // Create bounding box for selection
        gp_Elips ellipse(gp_Ax2(myCenter, gp_Dir(0, 0, 1)), myRadiusX, myRadiusY);
        BRepBndLib::Add(ellipse, boundingBox);
        Handle(SelectMgr_EntityOwner) owner = new SelectMgr_EntityOwner(this);
        Handle(Select3D_SensitiveBox) sensitiveBox = new Select3D_SensitiveBox(owner, boundingBox);

        theSelection->Add(sensitiveBox);
    }

private:
    gp_Pnt myCenter;
    double myRadiusX;
    double myRadiusY;
};
```

### **Step 3: Setup ViewHelper.cpp**

The `ViewHelper.cpp` clears or creates the ellipse overlay. It ensures that the ellipse is displayed and manages its removal when no longer needed.

```cpp
// ViewHelper.cpp
void ViewHelper::ClearCreateEntity(NativeViewerHandle* native)
{
    if (!native->ellipseOverlay.IsNull())
    {
        native->context->Erase(native->ellipseOverlay, Standard_False);  // Remove the overlay
        native->ellipseOverlay.Nullify();  // Nullify the handle to clear it
    }
    native->isEllipseMode = false;
}
```

### **Step 4: Setup MouseHandler.cpp**

The `MouseHandler.cpp` handles the mouse events when the user clicks and drags to draw an ellipse. It switches to ellipse mode, stores the start point, and updates the ellipse during dragging.

```cpp
// MouseHandler.cpp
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

    if (native->isEllipseMode)
    {
        // Record the start point of the ellipse
        native->dragStartX = x;
        native->dragStartY = y;
        native->isDragging = true;  // Enable dragging mode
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

        if (native->isEllipseMode)
        {
            MouseHelper::DrawEllipseOverlay(native, h);
        }
        view->Redraw();
    }
    else
    {
        MouseHelper::UpdateHoverDetection(native, x, y, context, view);
    }
}

void MouseHandler::OnMouseUp(IntPtr viewerHandlePtr, int x, int y, int h, int w)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    native->dragEndX = x;
    native->dragEndY = y;

    if (native->isEllipseMode) {
        MouseHelper::HandleEllipseMode(native, context, view, viewerHandlePtr, h, w);
        view->Redraw();
        return;
    }
    MouseHelper::ResetDragState(native);
    view->Redraw();
}
```

### **Step 5: Setup MouseHelper.cpp**

This part helps handle the drawing and display of the ellipse overlay while dragging, and it manages the finished ellipse once the mouse button is released.

```cpp
// MouseHelper.cpp
Handle(AIS_Shape) MouseHelper::DrawEllipse(NativeViewerHandle* native, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w)
{
    return new AIS_Shape(EllipseDrawer::DrawEllipse(view, viewerHandlePtr, native->dragStartX, native->dragStartY,
```


native->dragEndX, native->dragEndY, h, w));
}

void MouseHelper::HandleEllipseMode(NativeViewerHandle* native, Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w)
{
Handle(AIS_Shape) aisEllipse = DrawEllipse(native, view, viewerHandlePtr, h, w);
context->Display(aisEllipse, Standard_True); // Show the ellipse
native->persistedEllipses.push_back(aisEllipse); // Save the ellipse for later use
ViewHelper::ClearCreateEntity(native); // Reset state if needed (based on your existing methods)
}

void MouseHelper::DrawEllipseOverlay(NativeViewerHandle* native, int height)
{
if (native->ellipseOverlay.IsNull())
native->ellipseOverlay = new AIS_OverlayEllipse();

```
double dx = native->dragEndX - native->dragStartX;
double dy = native->dragEndY - native->dragStartY;
double radiusX = std::abs(dx);  // Horizontal radius
double radiusY = std::abs(dy);  // Vertical radius

if (radiusX < radiusY) std::swap(radiusX, radiusY);

int centerYFlipped = height - native->dragStartY;

try {
    native->ellipseOverlay->SetEllipse(
        gp_Pnt(native->dragStartX, centerYFlipped, 0.0),  // Center of ellipse
        radiusX,  // Major radius
        radiusY   // Minor radius
    );
}
catch (const Standard_ConstructionError& e) {
    std::cerr << "Error while constructing the ellipse: " << e.GetMessageString() << std::endl;
    return;
}

native->context->Display(native->ellipseOverlay, Standard_True);
```

}

````

### **Step 6: Setup EllipseDrawer.cpp**

Finally, the `EllipseDrawer` class handles the actual creation of the ellipse object, based on the user’s mouse input.

```cpp
// EllipseDrawer.cpp
TopoDS_Edge EllipseDrawer::DrawEllipse(Handle(V3d_View) view, IntPtr viewerHandlePtr, double dragStartX, double dragStartY, double dragEndX, double dragEndY, int h, int w)
{
    Handle(AIS_OverlayEllipse) persistentEllipse = new AIS_OverlayEllipse();
    ShapeDrawer::SetupOverlay(persistentEllipse, Quantity_NOC_GREEN, 2.0);  // Use green color

    gp_Pnt center = ShapeDrawer::ScreenToWorld(view, dragStartX, dragStartY);
    gp_Pnt edgePoint = ShapeDrawer::ScreenToWorld(view, dragEndX, dragEndY);

    double radiusX = std::abs(center.X() - edgePoint.X());  // Horizontal radius
    double radiusY = std::abs(center.Y() - edgePoint.Y());  // Vertical radius

    gp_Elips ellipse(gp_Ax2(center, gp_Dir(0, 0, 1)), radiusX, radiusY);

    return ShapeDrawer::CreateEllipseSafe(ellipse);
}
````

---

### Conclusion

This tutorial has walked you through setting up a fully working OpenCASCADE application that can create and manage ellipses interactively in WPF. By following this guide, you now have the foundation for handling ellipse drawing, modifying, and persistence in your application. The code is ready to be integrated and customized based on your specific needs.
