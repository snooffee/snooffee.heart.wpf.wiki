# 🥔 TRIM LINE with OCC

## 🥔 The OCC Library required 
- Linker->Input->Additional Dependencies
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
  
## 🥔 Should **pass `NativeViewerHandle*` as a `System::IntPtr` into `LineDrawer::DrawLineBatch()`**, 
- The same way you already use it in `MouseHandler`.

- Use ` IntPtr NativeHandle;` in the ViewerManager.h
```cpp
#pragma once
#include <vcclr.h>

using namespace System;

namespace OCCBridge {

    // Managed handle to store pointers to native OCCT objects
    public ref class ViewerHandle
    {
    public:
        IntPtr ViewPtr;     // V3d_View*
        IntPtr ContextPtr;  // AIS_InteractiveContext*
        IntPtr NativeHandle; // NativeViewerHandle*

        double PreviousPixelsPerUnit;

        // Store base heights for each label
        System::Collections::Generic::List<double>^ PixelHeights;

        ViewerHandle()
        {
            PreviousPixelsPerUnit = 1.0;
            PixelHeights = gcnew System::Collections::Generic::List<double>();
        }
    };

    public ref class ViewerManager
    {
    public:
        // Create a new viewer for a given HWND
        static ViewerHandle^ CreateViewer(IntPtr hwnd, int width, int height);

        // Resize the viewer window
        static void ResizeViewer(IntPtr viewerHandlePtr, int width, int height);

        // Fit all displayed objects in view
        static void FitAll(IntPtr viewPtr);

        // Update/redraw the viewer
        static void UpdateView(IntPtr viewerHandlePtr, bool isDisposing);

        // Set background color
        static void SetBackgroundColor(IntPtr viewPtr, int r, int g, int b);

        // Dispose the viewer and free memory
        static void DisposeViewer(IntPtr viewerHandlePtr);

        static void Display(IntPtr nativeHandlePtr, Handle(AIS_InteractiveObject) shape, bool redraw);
        static void Remove(System::IntPtr contextPtr, System::IntPtr shapePtr);
        static void Redraw(System::IntPtr viewPtr);

        static void Convert(IntPtr viewPtr, int x, int y, double% X, double% Y, double% Z);

        static void WorldToScreen(System::IntPtr viewPtr, double wx, double wy, double wz, double* sx, double* sy);

    };
}

```  

- In the C# EntityDrawerHelper.cs set `viewer.NativeHandle` at below instead of `viewer.ContextPtr`
```csharp
var ids = LineDrawer.DrawLineBatch(
    viewer.NativeHandle,
    x1Arr, y1Arr, z1Arr,
    x2Arr, y2Arr, z2Arr,
    lineTypeArr,
    rArr, gArr, bArr, tArr);
```

## 🥔 Set `native->persistedLines.push_back(aisLine);` at DrawLineBatch
```cpp
array<int>^ LineDrawer::DrawLineBatch(
    System::IntPtr viewerHandlePtr,
    array<double>^ x1, array<double>^ y1, array<double>^ z1,
    array<double>^ x2, array<double>^ y2, array<double>^ z2,
    array<System::String^>^ lineTypes,
    array<int>^ r, array<int>^ g, array<int>^ b,
    array<double>^ transparency)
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
        gp_Pnt p1(x1[i], y1[i], z1[i]);
        gp_Pnt p2(x2[i], y2[i], z2[i]);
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
```
- Important to set `NativeViewerHandle* native = static_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());`

## 🥔 Set Mouse Handler to handle the Trimming

- Set the Trimming function at the OnMouseUp below
```cpp
else if (native->isTrimMode) {
    if (context->HasDetected()) {
        Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
        TopoDS_Shape shape = context->DetectedShape();

        if (!shape.IsNull() && shape.ShapeType() == TopAbs_EDGE) {
            TopoDS_Edge selectedEdge = TopoDS::Edge(shape);

            Standard_Real f, l;
            Handle(Geom_Curve) curve = BRep_Tool::Curve(selectedEdge, f, l);

            bool trimmed = false;

            std::cout << "persistedLines Before Remove : " << native->persistedLines.size() << std::endl;

            for (auto& otherLineAIS : native->persistedLines) {
                if (otherLineAIS == detectedIO)
                    continue;

                TopoDS_Shape otherShape = otherLineAIS->Shape();
                if (otherShape.ShapeType() != TopAbs_EDGE)
                    continue;

                TopoDS_Edge otherEdge = TopoDS::Edge(otherShape);

                BRepAlgoAPI_Section section(selectedEdge, otherEdge, Standard_False);
                section.ComputePCurveOn1(Standard_True);
                section.Build();

                if (!section.IsDone() || section.Shape().IsNull())
                    continue;

                std::cout << "Section shape type: " << section.Shape().ShapeType() << std::endl;

                TopoDS_Shape resultShape = section.Shape();
                TopExp_Explorer exp(resultShape, TopAbs_VERTEX);

                while (exp.More()) {
                    TopoDS_Vertex vertex = TopoDS::Vertex(exp.Current());
                    gp_Pnt intersectionPoint = BRep_Tool::Pnt(vertex);

                    GeomAPI_ProjectPointOnCurve projector(intersectionPoint, curve);
                    if (projector.NbPoints() == 0) {
                        exp.Next();
                        continue;
                    }

                    try {
                        double param = projector.LowerDistanceParameter();

                        // Check if parameters f and param are too close to avoid zero-length trimmed curve
                        const double tol = 1e-12;
                        if (fabs(f - param) < tol) {
                            // Parameters are equal or nearly equal, cannot create trimmed curve
                            // Option 1: Skip trimming, use original curve
                            // Option 2: Just continue or break to next intersection point
                            // Here, just continue to next vertex
                            exp.Next();
                            continue;
                        }

                        Handle(Geom_TrimmedCurve) trimmedCurve = new Geom_TrimmedCurve(curve, f, param);
                        TopoDS_Edge trimmedEdge = BRepBuilderAPI_MakeEdge(trimmedCurve);

                        Handle(AIS_Shape) trimmedAIS = new AIS_Shape(trimmedEdge);
                        trimmedAIS->SetDisplayMode(AIS_WireFrame);
                        
                        auto& lines = native->persistedLines;
                        int indexToRemove = -1;

                        for (int i = 0; i < (int)lines.size(); i++) {
                            std::cout << "Comparing persistedLines[" << i << "] = " << lines[i].get()
                                << " with detectedIO = " << detectedIO.get() << std::endl;

                            if (lines[i].get() == detectedIO.get()) {
                                indexToRemove = i;
                                break;
                            }
                        }

                        if (indexToRemove != -1) {
                            std::cout << "Erasing line at index " << indexToRemove << ", value: "
                                << lines[indexToRemove].get() << std::endl;

                            lines.erase(lines.begin() + indexToRemove);

                            // Print the size and the contents after the erase operation
                            std::cout << "New size after erase: " << lines.size() << std::endl;
                            for (int i = 0; i < (int)lines.size(); i++) {
                                std::cout << "PersistedLine[" << i << "] = " << lines[i].get() << std::endl;
                            }
                        }
                        else {
                            std::cout << "No matching line found to remove" << std::endl;
                        }


                        context->Remove(detectedIO, Standard_True);
                        context->UpdateCurrentViewer();


                        //native->persistedLines.push_back(trimmedAIS);

                        

                        //context->Display(trimmedAIS, Standard_True);

                        trimmed = true;
                        break;
                    }
                    catch (Standard_Failure& e) {
                        throw gcnew System::Exception(gcnew System::String(e.GetMessageString()));
                    }
                }

                if (trimmed) break;
            }

            std::cout << "persistedLines After Remove : " << native->persistedLines.size() << std::endl;
        }
    }
}

```

## 🍄The Full Code

```cpp
std::vector<Handle(AIS_InteractiveObject)> lastHilightedObjects;
// Mouse down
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

    //context->Deactivate();
    context->Activate(TopAbs_SHAPE);
    context->MoveTo(x, y, view, Standard_True);

    if (native->isCircleMode) 
    {
        native->dragStartX = x;
        native->dragStartY = y;
    }
    if (context->HasDetected())
    {
        Quantity_Color mySelectColor(Quantity_NOC_GREEN);

        context->HighlightStyle(Prs3d_TypeOfHighlight_Selected)->SetColor(mySelectColor);

        Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
        if (!detectedIO.IsNull())
        {
            // Check if already highlighted
            auto it = std::find(lastHilightedObjects.begin(), lastHilightedObjects.end(), detectedIO);
            if (it != lastHilightedObjects.end())
            {
                // Already highlighted: toggle off
                context->Unhilight(detectedIO, Standard_False);
                lastHilightedObjects.erase(it);
                std::cout << "Object unhighlighted (toggle off)." << std::endl;
            }
            else
            {
                // Not highlighted yet: highlight and add to list
                context->AddOrRemoveSelected(detectedIO, Standard_False);
                lastHilightedObjects.push_back(detectedIO);
                std::cout << "Object highlighted." << std::endl;
            }

        }
        
    }
    else
    {
        std::cout << "No object detected at the cursor." << std::endl;

        if (multipleselect) // Circle need itt
        {
            native->isDragging = true;
            native->dragStartX = x;
            native->dragStartY = y;
        }
    }
}

// Mouse move
void MouseHandler::OnMouseMove(IntPtr viewerHandlePtr, int x, int y, int h)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    //if (!native || !native->isSelecting) return;
    if (!native || !native->view)
        return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    if (native->isDragging)
    {
        native->dragEndX = x;
        native->dragEndY = y;

        if (native->isLineMode)
        {
            // Draw a line between drag start and end
            if (native->lineOverlay.IsNull()) {
                // If not yet created, create it
                native->lineOverlay = new AIS_OverlayLine();
            }

            int startYFlipped = h - native->dragStartY;
            int endYFlipped = h - native->dragEndY;

            native->lineOverlay->SetEndpoints(
                native->dragStartX,
                startYFlipped,
                native->dragEndX,
                endYFlipped);

            // Display (overlay) it
            context->Display(native->lineOverlay, Standard_True);
        }
        else if (native->isCircleMode)
        {
            // Draw a circle based on the drag start and end points
            if (native->circleOverlay.IsNull()) {
                // If not yet created, create it
                native->circleOverlay = new AIS_OverlayCircle();
            }

            // Calculate the center and radius of the circle
            double dx = native->dragEndX - native->dragStartX;
            double dy = native->dragEndY - native->dragStartY;
            double radius = std::sqrt(dx * dx + dy * dy);  // Pythagorean theorem

            int centerYFlipped = h - native->dragStartY;
            int radiusYFlipped = h - native->dragEndY;

            // Set the center and radius of the circle
            native->circleOverlay->SetCircle(
                gp_Pnt(native->dragStartX, centerYFlipped, 0.0),
                radius
            );

            //// Display (overlay) it
            context->Display(native->circleOverlay, Standard_True);
        }
        else if (native->isTrimMode){}
        else 
        {
            int xMin = std::min(native->dragStartX, native->dragEndX);
            int yMin = std::min(native->dragStartY, native->dragEndY);
            int xMax = std::max(native->dragStartX, native->dragEndX);
            int yMax = std::max(native->dragStartY, native->dragEndY);

            // Set color and draw rectangle
            Quantity_Color red(1.0, 0.0, 0.0, Quantity_TOC_RGB);  // Red color
            MouseCursor::DrawRubberBandRectangle(native, xMin, yMin, xMax, yMax);

            native->view->Redraw(); // Important: update the view to draw overlay
        }
    }
    else 
    {
        // Update detection
        //context->Deactivate();
        context->Activate(TopAbs_SHAPE);
        context->MoveTo(x, y, view, Standard_True);

        // Check for detected objects
        if (context->HasDetected())
        {
            Quantity_Color myHoverColor(Quantity_NOC_RED); // Use any predefined or custom RGB
            context->HighlightStyle(Prs3d_TypeOfHighlight_Dynamic)->SetColor(myHoverColor);

            // Set to crosshair cursor
            MouseCursor::SetCustomCursor(native, OCCBridge::CursorType::Crosshair);
        }
        else
        {
            // Revert to default cursor
            MouseCursor::SetCustomCursor(native, OCCBridge::CursorType::Default);
        }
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

    if (native->isLineMode)
    {
        Handle(AIS_Shape) aisLine = DrawLine(view, viewerHandlePtr, h, w);
        context->Display(aisLine, Standard_True);
        native->persistedLines.push_back(aisLine);
        native->dragStartX = x;
        native->dragStartY = y;
    }
    else if (native->isCircleMode)
    {
        Handle(AIS_Shape) aisCircle = DrawCircle(view, viewerHandlePtr, h, w);
        context->Display(aisCircle, Standard_True);
        native->persistedCircles.push_back(aisCircle);
        ClearCreateEntity();
    }
    else if (native->isTrimMode) {
        if (context->HasDetected()) {
            Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
            TopoDS_Shape shape = context->DetectedShape();

            if (!shape.IsNull() && shape.ShapeType() == TopAbs_EDGE) {
                TopoDS_Edge selectedEdge = TopoDS::Edge(shape);

                Standard_Real f, l;
                Handle(Geom_Curve) curve = BRep_Tool::Curve(selectedEdge, f, l);

                bool trimmed = false;

                std::cout << "persistedLines Before Remove : " << native->persistedLines.size() << std::endl;

                for (auto& otherLineAIS : native->persistedLines) {
                    if (otherLineAIS == detectedIO)
                        continue;

                    TopoDS_Shape otherShape = otherLineAIS->Shape();
                    if (otherShape.ShapeType() != TopAbs_EDGE)
                        continue;

                    TopoDS_Edge otherEdge = TopoDS::Edge(otherShape);

                    BRepAlgoAPI_Section section(selectedEdge, otherEdge, Standard_False);
                    section.ComputePCurveOn1(Standard_True);
                    section.Build();

                    if (!section.IsDone() || section.Shape().IsNull())
                        continue;

                    std::cout << "Section shape type: " << section.Shape().ShapeType() << std::endl;

                    TopoDS_Shape resultShape = section.Shape();
                    TopExp_Explorer exp(resultShape, TopAbs_VERTEX);

                    while (exp.More()) {
                        TopoDS_Vertex vertex = TopoDS::Vertex(exp.Current());
                        gp_Pnt intersectionPoint = BRep_Tool::Pnt(vertex);

                        GeomAPI_ProjectPointOnCurve projector(intersectionPoint, curve);
                        if (projector.NbPoints() == 0) {
                            exp.Next();
                            continue;
                        }

                        try {
                            double param = projector.LowerDistanceParameter();

                            // Check if parameters f and param are too close to avoid zero-length trimmed curve
                            const double tol = 1e-12;
                            if (fabs(f - param) < tol) {
                                // Parameters are equal or nearly equal, cannot create trimmed curve
                                // Option 1: Skip trimming, use original curve
                                // Option 2: Just continue or break to next intersection point
                                // Here, just continue to next vertex
                                exp.Next();
                                continue;
                            }

                            Handle(Geom_TrimmedCurve) trimmedCurve = new Geom_TrimmedCurve(curve, f, param);
                            TopoDS_Edge trimmedEdge = BRepBuilderAPI_MakeEdge(trimmedCurve);

                            Handle(AIS_Shape) trimmedAIS = new AIS_Shape(trimmedEdge);
                            trimmedAIS->SetDisplayMode(AIS_WireFrame);
                            
                            auto& lines = native->persistedLines;
                            int indexToRemove = -1;

                            for (int i = 0; i < (int)lines.size(); i++) {
                                std::cout << "Comparing persistedLines[" << i << "] = " << lines[i].get()
                                    << " with detectedIO = " << detectedIO.get() << std::endl;

                                if (lines[i].get() == detectedIO.get()) {
                                    indexToRemove = i;
                                    break;
                                }
                            }

                            if (indexToRemove != -1) {
                                std::cout << "Erasing line at index " << indexToRemove << ", value: "
                                    << lines[indexToRemove].get() << std::endl;

                                lines.erase(lines.begin() + indexToRemove);

                                // Print the size and the contents after the erase operation
                                std::cout << "New size after erase: " << lines.size() << std::endl;
                                for (int i = 0; i < (int)lines.size(); i++) {
                                    std::cout << "PersistedLine[" << i << "] = " << lines[i].get() << std::endl;
                                }
                            }
                            else {
                                std::cout << "No matching line found to remove" << std::endl;
                            }


                            context->Remove(detectedIO, Standard_True);
                            context->UpdateCurrentViewer();


                            //native->persistedLines.push_back(trimmedAIS);

                            

                            //context->Display(trimmedAIS, Standard_True);

                            trimmed = true;
                            break;
                        }
                        catch (Standard_Failure& e) {
                            throw gcnew System::Exception(gcnew System::String(e.GetMessageString()));
                        }
                    }

                    if (trimmed) break;
                }

                std::cout << "persistedLines After Remove : " << native->persistedLines.size() << std::endl;
            }
        }
    }

    else
    {
        if (native->isDragging && native->dragEndX != 0)
        {
            PerformRectangleSelection(context, view, h, w);
        }
        else
        {
            HandleObjectDetection(context, view, x, y);
        }
    }

    view->Redraw();
}

Handle(AIS_Shape) MouseHandler::DrawLine(Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w)
{
    return new AIS_Shape(LineDrawer::DrawLine(view, viewerHandlePtr, native->dragStartX, native->dragStartY, native->dragEndX, native->dragEndY, h, w));
}

Handle(AIS_Shape) MouseHandler::DrawCircle(Handle(V3d_View) view, IntPtr viewerHandlePtr, int h, int w)
{
    return new AIS_Shape(CircleDrawer::DrawCircle(view, viewerHandlePtr, native->dragStartX, native->dragStartY, native->dragEndX, native->dragEndY, h, w));
}

void MouseHandler::PerformRectangleSelection(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int h, int w)
{
    int xMin = std::min(native->dragStartX, native->dragEndX);
    int yMin = std::min(native->dragStartY, native->dragEndY);
    int xMax = std::max(native->dragStartX, native->dragEndX);
    int yMax = std::max(native->dragStartY, native->dragEndY);

    context->Select(xMin, yMin, xMax, yMax, view, Standard_False);

    AIS_ListOfInteractive picked;
    for (context->InitSelected(); context->MoreSelected(); context->NextSelected()) {
        Handle(AIS_InteractiveObject) obj = context->SelectedInteractive();
        if (!obj.IsNull()) {
            picked.Append(obj);
        }
    }

    HighlightSelectedObjects(context, picked);
    ResetDragState();
    ClearRubberBand();
}

void MouseHandler::HighlightSelectedObjects(Handle(AIS_InteractiveContext) context, AIS_ListOfInteractive& picked)
{
    Quantity_Color mySelectColor(Quantity_NOC_GREEN);
    Handle(Prs3d_Drawer) selStyle = context->HighlightStyle(Prs3d_TypeOfHighlight_Selected);
    selStyle->SetColor(mySelectColor);

    for (AIS_ListIteratorOfListOfInteractive it(picked); it.More(); it.Next()) {
        context->AddSelect(it.Value());
    }
}

void MouseHandler::ResetDragState()
{
    native->isDragging = false;
    native->dragEndX = 0;
}

void MouseHandler::ClearRubberBand()
{
    if (!native->rubberBandOverlay.IsNull()) {
        native->rubberBandOverlay->Erase();
        native->rubberBandOverlay.Nullify();
        native->rubberBandGroup.Nullify();
    }
}

void MouseHandler::HandleObjectDetection(Handle(AIS_InteractiveContext) context, Handle(V3d_View) view, int x, int y)
{
    if (context->HasDetected())
    {
        Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
        if (!detectedIO.IsNull()) {
            Handle(AIS_TextLabel) textLabel = Handle(AIS_TextLabel)::DownCast(detectedIO);
            if (!textLabel.IsNull()) {
                TCollection_ExtendedString text = textLabel->Text();
                std::wcout << L"Text Selected: " << text.ToExtString() << std::endl;
                return;
            }

            Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(detectedIO);
            if (!aisShape.IsNull()) {
                Print::ShapeDetails(aisShape);
            }
            else {
                std::cout << "Detected object is not AIS_Shape or AIS_TextLabel." << std::endl;
            }
        }
    }
    else {
        std::cout << "No object detected at the cursor." << std::endl;
        std::cout << "Mouse coordinates: (" << x << ", " << y << ")" << std::endl;
    }
}



void MouseHandler::OnKeyDown(IntPtr viewerHandlePtr, char key)
{
}

void MouseHandler::OnKeyUp(IntPtr viewerHandlePtr, char key)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;

    ClearCreateEntity();

    if (key == 'L' || key == 'l') {
        native->isLineMode = true;
    }
    else if (key == 'C' || key == 'c') {
        native->isCircleMode = true;
    }
    else if (key == 'T' || key == 't') {
        native->isTrimMode = true;
    }
    else if (key == 27) // 27 is the ASCII code for Esc key
    {
        ClearCreateEntity();
    }
}
```

---

## ✅ Final Answer

You should:

1. **Pass `NativeViewerHandle*` to `LineDrawer` using `System::IntPtr`**, just like you already do with `MouseHandler`.

2. In `DrawLineBatch()`:

   ```cpp
   NativeViewerHandle* native = static_cast<NativeViewerHandle*>(ctxPtr.ToPointer());
   native->persistedLines.push_back(aisLine); // Now it works
   ```

3. Always pass that same `ctxPtr` to both handlers to keep things clean.

---