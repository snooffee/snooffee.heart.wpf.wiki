## 🎯 **Objective**

In this tutorial, you will learn how to:

1. Select a **2D shape** (collection of edges) in your Open CASCADE 3D viewer using a **rubber-band rectangle selection**.
2. Convert the selected edges into a **closed TopoDS_Wire**.
3. Press the **S key** to **extrude (prism)** that wire into a **3D solid**.

---

## ⚙️ **Core Functional Components**

We’ll implement two major stages:

| Step | Feature                                   | Function                              |
| ---- | ----------------------------------------- | ------------------------------------- |
| 1️⃣  | Build a closed wire from user selection   | `BuildWireFromSelection()`            |
| 2️⃣  | Extrude the selected wire into a 3D solid | `OnKeyUp()` (with `'S'` key handling) |

---

## 🧠 **Background Concepts**

Before diving into the code, let’s understand the key OCCT classes used:

| Class                        | Purpose                                                                   |
| ---------------------------- | ------------------------------------------------------------------------- |
| `AIS_InteractiveContext`     | Manages selection, highlighting, and display of shapes in the 3D viewer.  |
| `TopoDS_Shape`               | Generic OCCT shape container (can be edge, wire, face, solid, etc.).      |
| `TopoDS_Edge`, `TopoDS_Wire` | Edge = single line/curve, Wire = ordered set of connected edges.          |
| `BRepBuilderAPI_MakeWire`    | Builds a `TopoDS_Wire` from one or more edges.                            |
| `ShapeFix_Wire`              | Repairs and closes open or unconnected wires.                             |
| `BRepPrimAPI_MakePrism`      | Extrudes (sweeps) a shape along a vector, producing a solid.              |
| `AIS_Shape`                  | Visualization wrapper for any `TopoDS_Shape` to display it in the viewer. |

---

## 🧩 **STEP 1: Selecting Edges and Building a Wire**

### Function: `BuildWireFromSelection(const AIS_ListOfInteractive& picked)`

---

### 🧱 **Overview**

When a user **drags a rectangle** in the 3D viewer, Open CASCADE selects all the shapes within that region.
We extract those edges and combine them into a **wire**.

---

### 🔍 **Code Breakdown**

```cpp
TopoDS_Wire MouseHandler::BuildWireFromSelection(const AIS_ListOfInteractive& picked)
{
    std::vector<TopoDS_Edge> edges;

    // Step 1: Extract valid edges from the selected AIS_InteractiveObjects
    for (AIS_ListOfInteractive::Iterator it(picked); it.More(); it.Next()) {
        Handle(AIS_InteractiveObject) obj = it.Value();
        if (obj.IsNull()) continue;

        // 🔽 Downcast from AIS_InteractiveObject → AIS_Shape
        Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(obj);
        if (aisShape.IsNull()) continue;

        TopoDS_Shape shape = aisShape->Shape();
        if (shape.IsNull()) continue;

        if (shape.ShapeType() == TopAbs_EDGE) {
            edges.push_back(TopoDS::Edge(shape));
        }
        else if (shape.ShapeType() == TopAbs_WIRE || shape.ShapeType() == TopAbs_COMPOUND) {
            for (TopExp_Explorer exp(shape, TopAbs_EDGE); exp.More(); exp.Next()) {
                edges.push_back(TopoDS::Edge(exp.Current()));
            }
        }
    }
```

#### 💬 Explanation:

* **AIS_ListOfInteractive** contains all selected objects.
* We **iterate** through them using `AIS_ListOfInteractive::Iterator`.
* Each object is **downcasted** to `AIS_Shape` to access its geometric data.
* Depending on the shape type, we extract all **edges** into a vector.

---

```cpp
    if (edges.size() < 3) {
        std::cout << "❌ Not enough edges selected to form a closed wire." << std::endl;
        return TopoDS_Wire();
    }
```

* A wire typically needs **at least 3 edges** to form a closed loop.

---

```cpp
    // Step 2: Build wire from edges
    BRepBuilderAPI_MakeWire wireBuilder;
    for (const auto& edge : edges) {
        wireBuilder.Add(edge);
    }

    if (!wireBuilder.IsDone()) {
        std::cout << "❌ Wire construction failed. Edges may not be connected." << std::endl;
        return TopoDS_Wire();
    }
```

🧩 `BRepBuilderAPI_MakeWire` constructs a continuous wire.
If edges are not topologically connected (i.e., endpoints don’t meet), it fails.

---

```cpp
    TopoDS_Wire rawWire = wireBuilder.Wire();

    // Step 3: Auto-fix wire to improve connectivity and closure
    ShapeFix_Wire fixWire;
    fixWire.Load(rawWire);
    fixWire.FixClosed();
    fixWire.FixConnected();
    TopoDS_Wire fixedWire = fixWire.Wire();

    std::cout << "✅ Wire successfully built and closed." << std::endl;
    return fixedWire;
}
```

* `ShapeFix_Wire` automatically **repairs** small gaps and enforces **closed** connectivity.
* Returns a **TopoDS_Wire** that’s ready to be extruded.

---

### 🧮 **Visualization Trigger: OnMouseUp**

```cpp
void MouseHandler::OnMouseUp(IntPtr viewerHandlePtr, int x, int y, int h, int w)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    native->dragEndX = x;
    native->dragEndY = y;

    if (native->isDragging && native->dragEndX != 0)
        PerformRectangleSelection(context, view, h, w);  // Rubber-band selection
    else
        HandleObjectDetection(context, view, x, y);      // Single-click selection

    view->Redraw();
}
```

* **Rectangle selection** happens on mouse drag release.
* The selected objects are stored and later used by `BuildWireFromSelection()`.

---

## 🧩 **STEP 2: Extruding the Wire into a 3D Solid**

### Function: `OnKeyUp(IntPtr viewerHandlePtr, char key)`

---

### 🧱 **Overview**

When the user presses the **S key**, the selected 2D shape is extruded along the **Z-axis** to create a 3D model.

---

### 🔍 **Key Code Section**

```cpp
else if (key == 'S' || key == 's') {
    native->isExtrudeMode = true;  // Enable Extrusion Mode

    if (native->isExtrudeMode) {
        AIS_ListOfInteractive picked;

        // 🧲 Collect all selected shapes
        for (context->InitSelected(); context->MoreSelected(); context->NextSelected()) {
            Handle(AIS_InteractiveObject) obj = context->SelectedInteractive();
            if (!obj.IsNull()) {
                picked.Append(obj);
            }
        }

        // Process each picked object
        for (auto& obj : picked) {
            Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(obj);
            if (!aisShape.IsNull()) {
                TopoDS_Shape shape = aisShape->Shape();
                if (!shape.IsNull()) {
```

---

### 🧩 **Case 1: Extruding an Edge**

```cpp
if (shape.ShapeType() == TopAbs_EDGE) {
    TopoDS_Edge detectedEdge = TopoDS::Edge(shape);
    Standard_Real extrusionHeight = 300.0;  // Default height

    // 🧱 Build wire from a single edge
    TopoDS_Wire wire = BRepBuilderAPI_MakeWire(detectedEdge);

    // Try to create a face from that wire
    BRepBuilderAPI_MakeFace makeFace(wire);

    TopoDS_Shape extrudedShape;
    if (makeFace.IsDone()) {
        TopoDS_Face face = makeFace.Face();
        extrudedShape = BRepPrimAPI_MakePrism(face, gp_Vec(0, 0, extrusionHeight));
    }
    else {
        // Fallback: directly extrude the edge as open shape
        extrudedShape = BRepPrimAPI_MakePrism(wire, gp_Vec(0, 0, extrusionHeight));
    }

    Handle(AIS_Shape) extrudedAIS = new AIS_Shape(extrudedShape);
    extrudedAIS->SetDisplayMode(AIS_Shaded);
    context->Display(extrudedAIS, Standard_True);
}
```

🧠 **Conceptual Flow:**

1. **Convert Edge → Wire**
2. **Wire → Face** (if closed)
3. **Extrude (Prism)** the face by 300 units along Z-axis.
4. **Display** the resulting solid with shading.

---

### 🧩 **Case 2: Extruding a Wire**

```cpp
else if (shape.ShapeType() == TopAbs_WIRE) {
    TopoDS_Wire detectedWire = TopoDS::Wire(shape);
    BRepBuilderAPI_MakeFace makeFace(detectedWire);

    if (makeFace.IsDone()) {
        TopoDS_Face face = makeFace.Face();
        Standard_Real extrusionHeight = 300.0;
        BRepPrimAPI_MakePrism prismMaker(face, gp_Vec(0, 0, extrusionHeight));
        TopoDS_Shape extrudedShape = prismMaker.Shape();

        Handle(AIS_Shape) extrudedAIS = new AIS_Shape(extrudedShape);
        extrudedAIS->SetDisplayMode(AIS_Shaded);
        context->Display(extrudedAIS, Standard_True);

        std::cout << "✅ Extruded the wire to create a solid!" << std::endl;
    }
    else {
        std::cout << "❌ Failed to create a face from the wire!" << std::endl;
    }
}
```

💡 The **`BRepPrimAPI_MakePrism`** class extrudes the face along a vector:

```cpp
gp_Vec(0, 0, extrusionHeight)
```

→ extrudes upward along **Z-axis**.

---

### 🧱 **Result**

After pressing **S**:

* The selected wire (rectangle, circle, polygon, etc.) is **converted into a 3D solid**.
* The result is displayed shaded in the viewer.

---

## 🧭 **Visualization Summary**

| Action               | Key/Mouse                  | Function                                      | Result                             |
| -------------------- | -------------------------- | --------------------------------------------- | ---------------------------------- |
| 🖱️ Rectangle select | Drag & Release             | `OnMouseUp()` → `PerformRectangleSelection()` | Select edges                       |
| 🔧 Build Wire        | (auto when edges selected) | `BuildWireFromSelection()`                    | Creates closed wire                |
| ⌨️ Press `S`         | Keyboard                   | `OnKeyUp()`                                   | Extrudes selected wire to 3D solid |

---

## 🧰 **Final Notes**

* The extrusion height (`300.0`) can be **parameterized** for user control.
* Add shading/display modes using `AIS_Shaded`, `AIS_WireFrame`, etc.
* Always check wire closure (`ShapeFix_Wire`) before extrusion.
* For performance, clear selection after extrusion to avoid repeated extrusions.

---

## 🧠 **Professional Tip**

When developing a CAD-like environment:

* Combine this logic with a **property panel** to adjust extrusion distance dynamically.
* Implement **Undo/Redo** using OCCT’s `TopTools_HSequenceOfShape`.
* Add **boolean operations** later for solid editing (`BRepAlgoAPI_Fuse`, etc.).

---

# Code 
```cpp
TopoDS_Wire MouseHandler::BuildWireFromSelection(const AIS_ListOfInteractive& picked)
{
    std::vector<TopoDS_Edge> edges;

    // Step 1: Extract valid edges from the selected AIS_InteractiveObjects
    for (AIS_ListOfInteractive::Iterator it(picked); it.More(); it.Next()) {
        Handle(AIS_InteractiveObject) obj = it.Value();
        if (obj.IsNull()) continue;

        // 🔽 Downcast
        Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(obj);
        if (aisShape.IsNull()) continue;

        TopoDS_Shape shape = aisShape->Shape();
        if (shape.IsNull()) continue;

        if (shape.ShapeType() == TopAbs_EDGE) {
            edges.push_back(TopoDS::Edge(shape));
        }
        else if (shape.ShapeType() == TopAbs_WIRE) {
            for (TopExp_Explorer exp(shape, TopAbs_EDGE); exp.More(); exp.Next()) {
                edges.push_back(TopoDS::Edge(exp.Current()));
            }
        }
        else if (shape.ShapeType() == TopAbs_COMPOUND) {
            for (TopExp_Explorer exp(shape, TopAbs_EDGE); exp.More(); exp.Next()) {
                edges.push_back(TopoDS::Edge(exp.Current()));
            }
        }
    }

    if (edges.size() < 3) {
        std::cout << "❌ Not enough edges selected to form a closed wire." << std::endl;
        return TopoDS_Wire();  // Null wire
    }

    // Step 2: Build wire from edges
    BRepBuilderAPI_MakeWire wireBuilder;
    for (const auto& edge : edges) {
        wireBuilder.Add(edge);
    }

    if (!wireBuilder.IsDone()) {
        std::cout << "❌ Wire construction failed. Edges may not be connected." << std::endl;
        return TopoDS_Wire();
    }

    TopoDS_Wire rawWire = wireBuilder.Wire();

    // Step 3: Auto-fix wire to improve connectivity and closure
    ShapeFix_Wire fixWire;
    fixWire.Load(rawWire);
    fixWire.FixClosed();
    fixWire.FixConnected();
    TopoDS_Wire fixedWire = fixWire.Wire();


    std::cout << "✅ Wire successfully built and closed." << std::endl;
    return fixedWire;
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

    // 🟨 Highlight selected objects visually
    HighlightSelectedObjects(context, picked);

    // 🟩 🧱 Try to build a closed wire from selection
    TopoDS_Wire wire = BuildWireFromSelection(picked);  // <- use helper function

    if (!wire.IsNull()) {
        BRepBuilderAPI_MakeFace makeFace(wire);
        if (makeFace.IsDone()) {
            TopoDS_Face face = makeFace.Face();

            // 🔼 Extrude face
            TopoDS_Shape solid = BRepPrimAPI_MakePrism(face, gp_Vec(0, 0, 300.0));
            Handle(AIS_Shape) aisSolid = new AIS_Shape(solid);
            aisSolid->SetDisplayMode(AIS_Shaded);
            context->Display(aisSolid, Standard_True);
            std::cout << "🎉 Extrusion successful." << std::endl;
        }
        else {
            std::cout << "❌ Failed to create face from wire." << std::endl;
        }
    }
    else {
        std::cout << "❌ Failed to build closed wire from selection." << std::endl;
    }

    ResetDragState();
    ClearRubberBand();
}

```

```cpp
void MouseHandler::OnKeyUp(IntPtr viewerHandlePtr, char key)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;

    // Assuming context is passed or available globally in the class
    Handle(AIS_InteractiveContext) context = native->context;


    ViewHelper::ClearCreateEntity(native);

    if (key == 'L' || key == 'l') {
        native->isLineMode = true;
    }
    else if (key == 'C' || key == 'c') {
        native->isCircleMode = true;
    }
    else if (key == 'R' || key == 'r') {
        native->isRadiusMode = true;
    }
    else if (key == 'S' || key == 's') {
        native->isExtrudeMode = true;  // Enable Extrusion Mode

        // Check if there's a shape detected
        if (native->isExtrudeMode) {
            AIS_ListOfInteractive picked;

            // Iterate through the selected shapes in the context (those selected with rectangle box)
            for (context->InitSelected(); context->MoreSelected(); context->NextSelected()) {
                Handle(AIS_InteractiveObject) obj = context->SelectedInteractive();
                if (!obj.IsNull()) {
                    picked.Append(obj);
                }
            }

            // Process each picked object and try to extrude
            for (auto& obj : picked) {
                // Check if the object is of type AIS_Shape
                Handle(AIS_Shape) aisShape = Handle(AIS_Shape)::DownCast(obj);
                if (!aisShape.IsNull()) {
                    TopoDS_Shape shape = aisShape->Shape();
                    if (!shape.IsNull()) {
                        if (shape.ShapeType() == TopAbs_EDGE) {
                            // Process the edge and extrude it
                            TopoDS_Edge detectedEdge = TopoDS::Edge(shape);
                            // Check if the edge is valid
                            if (detectedEdge.IsNull()) {
                                std::cout << "Edge is invalid!" << std::endl;
                                return;
                            }
                            Standard_Real extrusionHeight = 300.0;  // Example extrusion height

                            // Create the prism (extrude the wire along a vector)
                            TopoDS_Wire wire = BRepBuilderAPI_MakeWire(detectedEdge);

                            BRepBuilderAPI_MakeFace makeFace(wire);

                            TopoDS_Shape extrudedShape;
                            if (makeFace.IsDone()) 
                            {
                                TopoDS_Face face = makeFace.Face();
                                extrudedShape = BRepPrimAPI_MakePrism(face, gp_Vec(0, 0, extrusionHeight));
                            }
                            else 
                            {
                                std::cout << "Failed to create face from the wire, Extruded the edge to create a solid!" << std::endl;
                                extrudedShape = BRepPrimAPI_MakePrism(wire, gp_Vec(0, 0, extrusionHeight)); // Extrude along Z axis
                            }
                            
                            if (extrudedShape.IsNull()) {
                                std::cout << "Extrusion failed!" << std::endl;
                                return;
                            }

                            // Display the extruded shape with shading
                            Handle(AIS_Shape) extrudedAIS = new AIS_Shape(extrudedShape);
                            extrudedAIS->SetDisplayMode(AIS_Shaded);
                            context->Display(extrudedAIS, Standard_True);
                        }
                        else if (shape.ShapeType() == TopAbs_WIRE) {
                            // Process wire and extrude
                            TopoDS_Wire detectedWire = TopoDS::Wire(shape);
                            BRepBuilderAPI_MakeFace makeFace(detectedWire);
                            if (makeFace.IsDone()) {
                                TopoDS_Face face = makeFace.Face();
                                Standard_Real extrusionHeight = 300.0;  // Example extrusion height
                                BRepPrimAPI_MakePrism prismMaker(face, gp_Vec(0, 0, extrusionHeight));
                                TopoDS_Shape extrudedShape = prismMaker.Shape();
                                Handle(AIS_Shape) extrudedAIS = new AIS_Shape(extrudedShape);
                                extrudedAIS->SetDisplayMode(AIS_Shaded);
                                context->Display(extrudedAIS, Standard_True);
                                std::cout << "Extruded the wire to create a solid!" << std::endl;
                            }
                            else {
                                std::cout << "Failed to create a face from the wire!" << std::endl;
                            }
                        }
                        else {
                            std::cout << "Detected shape is neither a wire nor an edge!" << std::endl;
                        }
                    }
                }
            }
        }
    }
    else if (key == 'T' || key == 't') {
        native->isTrimMode = true;
    }
    else if (key == 'E' || key == 'e') {
        if (native->persistedLines.size() >= 2) {

            Handle(TopTools_HSequenceOfShape) edgesSeq = new TopTools_HSequenceOfShape();

            for (auto& aisLine : native->persistedLines) {
                TopoDS_Shape shape = aisLine->Shape();
                if (!shape.IsNull() && shape.ShapeType() == TopAbs_EDGE) {
                    edgesSeq->Append(shape);
                }
            }

            if (edgesSeq->Length() < 3) {
                std::cout << "Not enough valid edges to create wire." << std::endl;
                return;
            }

            // Convert sequence to list
            NCollection_List<TopoDS_Shape> edgesList;
            for (int i = 1; i <= edgesSeq->Length(); ++i) {
                edgesList.Append(edgesSeq->Value(i));
            }

            // === DEBUG OUTPUT for selected edges ===
            std::cout << "======== Selected Lines Debug ========" << std::endl;
            for (NCollection_List<TopoDS_Shape>::Iterator it(edgesList); it.More(); it.Next()) {
                TopoDS_Edge edge = TopoDS::Edge(it.Value());
                gp_Pnt p1 = BRep_Tool::Pnt(TopExp::FirstVertex(edge));
                gp_Pnt p2 = BRep_Tool::Pnt(TopExp::LastVertex(edge));
                std::cout << "Edge start: (" << p1.X() << ", " << p1.Y() << ", " << p1.Z() << ")"
                    << "  end: (" << p2.X() << ", " << p2.Y() << ", " << p2.Z() << ")" << std::endl;
            }
            std::cout << "=====================================" << std::endl;
            // === END DEBUG OUTPUT ===

            // Remove duplicates by building a new list skipping duplicates
            NCollection_List<TopoDS_Shape> uniqueEdges;
            for (NCollection_List<TopoDS_Shape>::Iterator it(edgesList); it.More(); it.Next()) {
                TopoDS_Edge currentEdge = TopoDS::Edge(it.Value());
                bool foundDuplicate = false;
                for (NCollection_List<TopoDS_Shape>::Iterator uniqueIt(uniqueEdges); uniqueIt.More(); uniqueIt.Next()) {
                    TopoDS_Edge uniqueEdge = TopoDS::Edge(uniqueIt.Value());
                    if (AreEdgesSame(currentEdge, uniqueEdge)) {
                        foundDuplicate = true;
                        break;
                    }
                }
                if (!foundDuplicate) {
                    uniqueEdges.Append(currentEdge);
                }
            }

            if (uniqueEdges.Size() < 3) {
                std::cout << "Not enough unique edges to create wire." << std::endl;
                return;
            }

            // Convert uniqueEdges list to vector for sorting
            std::vector<TopoDS_Edge> edgeVec;
            for (NCollection_List<TopoDS_Shape>::Iterator it(uniqueEdges); it.More(); it.Next()) {
                edgeVec.push_back(TopoDS::Edge(it.Value()));
            }

            // Sort them by connectivity
            auto sortedEdges = SortEdgesByConnectivityRobust(edgeVec, 5.0);  

            std::cout << "Sorted edges count: " << sortedEdges.size() << std::endl;

            // Build wire
            BRepBuilderAPI_MakeWire wireMaker;
            for (auto& e : sortedEdges) {
                wireMaker.Add(e);
            }


            if (!wireMaker.IsDone()) {
                std::cout << "Failed to create wire from lines!" << std::endl;
                return;
            }

            TopoDS_Wire wire = wireMaker.Wire();

            if (!ShapeDrawer::IsClosedWire(wire)) {
                std::cout << "The wire is not closed, cannot extrude!" << std::endl;
                return;
            }

            native->persistedLines.clear();

            Handle(AIS_Shape) aisWire = new AIS_Shape(wire);
            native->context->Display(aisWire, Standard_True);
            native->persistedLines.push_back(aisWire);

            std::cout << "Successfully created closed wire from selected lines!" << std::endl;
        }
    }
    else if (key == 27) 
    {
        ViewHelper::ClearCreateEntity(native);
    }
}

```

```cpp
void MouseHandler::OnMouseUp(IntPtr viewerHandlePtr, int x, int y, int h, int w)
{
    native = reinterpret_cast<NativeViewerHandle*>(viewerHandlePtr.ToPointer());
    if (!native) return;

    Handle(AIS_InteractiveContext) context = native->context;
    Handle(V3d_View) view = native->view;

    native->dragEndX = x;
    native->dragEndY = y;

	if (native->isDragging && native->dragEndX != 0)
	{
		PerformRectangleSelection(context, view, h, w);
	}
	else
	{
		HandleObjectDetection(context, view, x, y);
	}

    view->Redraw();
}
```
