# **Extruding a Circle and Creating Solid 3D Shapes with OpenCascade (OCC)**

In this tutorial, we'll explore how to extrude shapes like a **circle** and other **enclosed shapes** (wires) using **OpenCascade** (OCC). OpenCascade is a powerful CAD library, and one of its primary strengths is handling geometric shapes and creating 3D models. We will walk through the process step by step with clear explanations and code snippets.

---

### **1. Introduction to the Problem**

We want to be able to:

1. **Detect a circle or any closed shape** (such as a polygon).
2. **Extrude** that shape in 3D to create a solid.
3. **Display** the resulting shape in an interactive viewer.

For simplicity, we’ll start by detecting a circle and extruding it, but the same logic will apply to other closed shapes like polygons.

### **2. Required Tools and Setup**

To follow along with this tutorial, make sure you have the following installed and configured:

* **OpenCascade (OCC) library**: Used for geometry handling.
* **A C++ development environment** (e.g., Visual Studio or GCC with CMake).
* **Qt or another GUI framework** for visualizing and interacting with 3D objects.
* **AIS (Application Interactive Services)**: For displaying the shapes in an interactive context.

---

### **3. Core Concepts**

Before diving into the code, here are a few core concepts:

* **TopoDS_Shape**: This is a generic representation of shapes in OCC. It can be an edge, wire, face, etc.
* **TopoDS_Edge**: A single curve (like a line or circle).
* **TopoDS_Wire**: A closed loop made up of edges (a wire could be a circle, polygon, etc.).
* **BRepBuilderAPI_MakeWire**: Used to create a wire from edges.
* **BRepBuilderAPI_MakeFace**: Converts a wire into a 2D face.
* **BRepPrimAPI_MakePrism**: Used to extrude a 2D face into a 3D shape.

---

### **4. Step-by-Step Breakdown of the Code**

#### **Step 1: Detecting the Shape (Circle or Wire)**

When the user selects a shape, we need to detect whether the shape is an edge (like a circle) or a wire (which can be any closed shape).

```cpp
if (native->isExtrudeMode) {
    if (context->HasDetected()) {
        Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
        TopoDS_Shape shape = context->DetectedShape();

        if (!shape.IsNull()) {
            if (shape.ShapeType() == TopAbs_EDGE) {
                // Handle a single edge, like a circle
                TopoDS_Edge detectedEdge = TopoDS::Edge(shape);
                TopoDS_Wire wire = BRepBuilderAPI_MakeWire(detectedEdge);
                
                // Continue with extrusion
            } else if (shape.ShapeType() == TopAbs_WIRE) {
                // Handle already closed wire (polygon, etc.)
            }
        }
    }
}
```

**Explanation**:

* `context->DetectedShape()` gives the selected shape.
* We check whether the shape is an `Edge` (like a circle) or a `Wire` (a closed shape).
* If it’s an `Edge`, we wrap it into a `Wire`, because extrusion requires a closed shape (wire).
* If it’s already a `Wire`, we proceed with the extrusion directly.

---

#### **Step 2: Creating a Face from the Wire**

Once we have a `Wire`, we need to create a **face** from it. This is necessary because extrusion requires a 2D surface (face) to extrude.

```cpp
BRepBuilderAPI_MakeFace makeFace(wire);
if (!makeFace.IsDone()) {
    std::cout << "Failed to create face from the wire!" << std::endl;
    return;
}
TopoDS_Face face = makeFace.Face();
```

**Explanation**:

* We use `BRepBuilderAPI_MakeFace` to convert the wire into a face. This step is critical because extrusion can only work with a 2D face, not just a wire.
* If the face creation fails (`!makeFace.IsDone()`), we print an error and return.

---

#### **Step 3: Extruding the Face**

Once the face is created, we can extrude it to form a 3D shape. The extrusion is performed along a vector (usually in the Z-direction to create height).

```cpp
Standard_Real extrusionHeight = 1000.0;  // Define extrusion height
BRepPrimAPI_MakePrism prismMaker(face, gp_Vec(0, 0, extrusionHeight));
TopoDS_Shape extrudedShape = prismMaker.Shape();
```

**Explanation**:

* `BRepPrimAPI_MakePrism` is used to create a prism by extruding the face along a vector. The `gp_Vec(0, 0, extrusionHeight)` defines the direction and height of the extrusion (in this case, along the Z-axis).
* The resulting shape is stored in `extrudedShape`, which is now a 3D solid.

---

#### **Step 4: Displaying the Extruded Shape**

Once the extrusion is completed, we display the resulting solid shape in the viewer.

```cpp
Handle(AIS_Shape) extrudedAIS = new AIS_Shape(extrudedShape);
extrudedAIS->SetDisplayMode(AIS_Shaded);  // Display the shape as a solid
context->Display(extrudedAIS, Standard_True);
```

**Explanation**:

* `AIS_Shape` is used to display shapes interactively in the OCC viewer.
* `SetDisplayMode(AIS_Shaded)` ensures the extruded shape is shown as a shaded solid.
* `context->Display()` displays the shape in the viewer.

---

### **5. Closing the Loop: Is the Wire Closed?**

We need to check if the wire is closed (i.e., if the first and last vertices of the wire are the same). This is necessary for extrusion, as OCC requires closed wires for face creation.

```cpp
bool IsClosedWire(const TopoDS_Wire& wire) {
    TopExp_Explorer exp(wire, TopAbs_VERTEX);
    
    if (exp.More()) {
        // Get the first vertex
        TopoDS_Vertex firstVertex = TopoDS::Vertex(exp.Current());
        gp_Pnt firstPoint = BRep_Tool::Pnt(firstVertex);
        
        exp.Next();
        
        // Get the last vertex
        TopoDS_Vertex lastVertex = TopoDS::Vertex(exp.Current());
        gp_Pnt lastPoint = BRep_Tool::Pnt(lastVertex);
        
        // Compare first and last vertices
        return firstPoint.IsEqual(lastPoint, 1e-6);  // Use a tolerance to compare the points
    }
    
    return false;
}
```

**Explanation**:

* We explore the wire and compare the first and last vertices to see if they are the same (within a small tolerance).
* If the wire is closed, the extrusion can proceed; otherwise, we cannot create a valid face and extrusion.

---

### **6. Complete Code**

Here's the complete code to extrude a circle or any enclosed shape (like a polygon):

```cpp
if (native->isExtrudeMode) {
    if (context->HasDetected()) {
        Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
        TopoDS_Shape shape = context->DetectedShape();

        if (!shape.IsNull()) {
            if (shape.ShapeType() == TopAbs_EDGE) {
                TopoDS_Edge detectedEdge = TopoDS::Edge(shape);
                TopoDS_Wire wire = BRepBuilderAPI_MakeWire(detectedEdge);

                if (IsClosedWire(wire)) {
                    BRepBuilderAPI_MakeFace makeFace(wire);
                    if (!makeFace.IsDone()) {
                        std::cout << "Failed to create face from the wire!" << std::endl;
                        return;
                    }
                    TopoDS_Face face = makeFace.Face();

                    Standard_Real extrusionHeight = 1000.0;
                    BRepPrimAPI_MakePrism prismMaker(face, gp_Vec(0, 0, extrusionHeight));
                    TopoDS_Shape extrudedShape = prismMaker.Shape();

                    Handle(AIS_Shape) extrudedAIS = new AIS_Shape(extrudedShape);
                    extrudedAIS->SetDisplayMode(AIS_Shaded);
                    context->Display(extrudedAIS, Standard_True);

                    std::cout << "Extruded the closed shape to create a solid!" << std::endl;
                } else {
                    std::cout << "The wire is not closed, cannot extrude!" << std::endl;
                }
            } else if (shape.ShapeType() == TopAbs_WIRE) {
                TopoDS_Wire detectedWire = TopoDS::Wire(shape);

                if (IsClosedWire(detectedWire)) {
                    BRepBuilderAPI_MakeFace makeFace(detectedWire);
                    if (!makeFace.IsDone()) {
                        std::cout << "Failed to create face from the wire!" << std::endl;
                        return;
                    }
                    TopoDS_Face face = makeFace.Face();

                    Standard_Real extrusionHeight = 1000.0;
                    BRepPrimAPI_MakePrism prismMaker(face, gp_Vec(0, 0, extrusionHeight));
                    TopoDS_Shape extrudedShape = prismMaker
```


.Shape();

```
                Handle(AIS_Shape) extrudedAIS = new AIS_Shape(extrudedShape);
                extrudedAIS->SetDisplayMode(AIS_Shaded);
                context->Display(extrudedAIS, Standard_True);

                std::cout << "Extruded the closed shape to create a solid!" << std::endl;
            } else {
                std::cout << "The wire is not closed, cannot extrude!" << std::endl;
            }
        } else {
            std::cout << "Detected shape is neither a wire nor an edge!" << std::endl;
        }
    }
}
```

}

bool IsClosedWire(const TopoDS_Wire& wire) {
TopExp_Explorer exp(wire, TopAbs_VERTEX);

```
if (exp.More()) {
    TopoDS_Vertex firstVertex = TopoDS::Vertex(exp.Current());
    gp_Pnt firstPoint = BRep_Tool::Pnt(firstVertex);
    
    exp.Next();
    
    TopoDS_Vertex lastVertex = TopoDS::Vertex(exp.Current());
    gp_Pnt lastPoint = BRep_Tool::Pnt(lastVertex);
    
    return firstPoint.IsEqual(lastPoint, 1e-6);
}

return false;
```

}

```

---

### **7. Conclusion**

This tutorial covered the entire process of detecting a closed shape (like a circle or polygon), converting it into a wire, creating a face, and then extruding it to create a 3D solid using **OpenCascade**. We've also discussed handling cases like checking if the wire is closed before extrusion.

Now you can experiment with different shapes, extrusion heights, and even add more interactivity to your viewer!

---

### **8. Suggested Next Steps**

- **Add GUI elements** to allow dynamic control over extrusion height.
- **Handle different wire types** (e.g., non-circular polygons).
- **Integrate with a real-time interactive viewer** for user input and visual feedback.

```

---
# Extrude CIRCLE

## Wire TopoDS_Wire

```cpp
if (native->isExtrudeMode) {
    if (context->HasDetected()) {
        Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
        TopoDS_Shape shape = context->DetectedShape();

        if (!shape.IsNull()) {
            // Check if the shape is a circle (TopoDS_Edge)
            if (shape.ShapeType() == TopAbs_EDGE) {
                TopoDS_Edge detectedEdge = TopoDS::Edge(shape);

                // Wrap the edge into a wire (necessary for creating a face)
                TopoDS_Wire wire = BRepBuilderAPI_MakeWire(detectedEdge);

                // Create a face from the wire
                BRepBuilderAPI_MakeFace makeFace(wire);
                if (!makeFace.IsDone()) {
                    std::cout << "Failed to create face from the edge!" << std::endl;
                    return;
                }
                TopoDS_Face face = makeFace.Face();

                // Extrude the face (circle)
                Standard_Real extrusionHeight = 1000.0; // Example extrusion height, can be dynamic
                BRepPrimAPI_MakePrism prismMaker(face, gp_Vec(0, 0, extrusionHeight));
                TopoDS_Shape extrudedShape = prismMaker.Shape();

                // Display the extruded shape
                Handle(AIS_Shape) extrudedAIS = new AIS_Shape(extrudedShape);
                context->Display(extrudedAIS, Standard_True);

                std::cout << "Extruded the circle (edge) to create a prism!" << std::endl;
            }
            else {
                std::cout << "Detected shape is not an edge!" << std::endl;
            }
        }
        else {
            std::cout << "The selected shape is null!" << std::endl;
        }
    }
}
```

## With TopoDS_Shape to create the solid 3D

```cpp
if (native->isExtrudeMode) {
    if (context->HasDetected()) {
        Handle(AIS_InteractiveObject) detectedIO = context->DetectedInteractive();
        TopoDS_Shape shape = context->DetectedShape();

        if (!shape.IsNull()) {
            // Check if the shape is a wire (could be any enclosed shape, not just a circle)
            if (shape.ShapeType() == TopAbs_EDGE) {
                // If it's an edge (like a circle), we need to create a wire from it
                TopoDS_Edge detectedEdge = TopoDS::Edge(shape);

                // Wrap the edge into a wire
                TopoDS_Wire wire = BRepBuilderAPI_MakeWire(detectedEdge);

                // Proceed with checking if the wire is closed and extruding
                if (IsClosedWire(wire)) {
                    // Create a face from the wire
                    BRepBuilderAPI_MakeFace makeFace(wire);
                    if (!makeFace.IsDone()) {
                        std::cout << "Failed to create face from the wire!" << std::endl;
                        return;
                    }
                    TopoDS_Face face = makeFace.Face();

                    // Extrude the face to create a 3D shape
                    Standard_Real extrusionHeight = 1000.0;  // Example extrusion height, can be dynamic
                    BRepPrimAPI_MakePrism prismMaker(face, gp_Vec(0, 0, extrusionHeight));
                    TopoDS_Shape extrudedShape = prismMaker.Shape();

                    // Ensure the shape is a solid (should be by default if the face is valid)
                    if (extrudedShape.ShapeType() != TopAbs_SOLID) {
                        std::cout << "The extrusion did not result in a solid shape!" << std::endl;
                        return;
                    }

                    // Display the extruded shape with shading
                    Handle(AIS_Shape) extrudedAIS = new AIS_Shape(extrudedShape);
                    extrudedAIS->SetDisplayMode(AIS_Shaded);  // Display the shape as a solid
                    context->Display(extrudedAIS, Standard_True);

                    std::cout << "Extruded the closed shape to create a solid!" << std::endl;
                } else {
                    std::cout << "The wire is not closed, cannot extrude!" << std::endl;
                }
            }
            else if (shape.ShapeType() == TopAbs_WIRE) {
                // If the shape is already a wire (e.g., a polygon or other closed shape)
                TopoDS_Wire detectedWire = TopoDS::Wire(shape);

                // Check if the wire is closed
                if (IsClosedWire(detectedWire)) {
                    // Create a face from the wire
                    BRepBuilderAPI_MakeFace makeFace(detectedWire);
                    if (!makeFace.IsDone()) {
                        std::cout << "Failed to create face from the wire!" << std::endl;
                        return;
                    }
                    TopoDS_Face face = makeFace.Face();

                    // Extrude the face to create a 3D shape
                    Standard_Real extrusionHeight = 1000.0;  // Example extrusion height, can be dynamic
                    BRepPrimAPI_MakePrism prismMaker(face, gp_Vec(0, 0, extrusionHeight));
                    TopoDS_Shape extrudedShape = prismMaker.Shape();

                    // Ensure the shape is a solid (should be by default if the face is valid)
                    if (extrudedShape.ShapeType() != TopAbs_SOLID) {
                        std::cout << "The extrusion did not result in a solid shape!" << std::endl;
                        return;
                    }

                    // Display the extruded shape with shading
                    Handle(AIS_Shape) extrudedAIS = new AIS_Shape(extrudedShape);
                    extrudedAIS->SetDisplayMode(AIS_Shaded);  // Display the shape as a solid
                    context->Display(extrudedAIS, Standard_True);

                    std::cout << "Extruded the closed shape to create a solid!" << std::endl;
                } else {
                    std::cout << "The wire is not closed, cannot extrude!" << std::endl;
                }
            }
            else {
                std::cout << "Detected shape is neither a wire nor an edge!" << std::endl;
            }
        }
        else {
            std::cout << "The selected shape is null!" << std::endl;
        }
    }
}

// Function to check if the wire is closed
bool IsClosedWire(const TopoDS_Wire& wire) {
    TopExp_Explorer exp(wire, TopAbs_VERTEX);
    
    if (exp.More()) {
        // Get the first vertex
        TopoDS_Vertex firstVertex = TopoDS::Vertex(exp.Current());
        gp_Pnt firstPoint = BRep_Tool::Pnt(firstVertex);
        
        exp.Next();
        
        // Get the last vertex
        TopoDS_Vertex lastVertex = TopoDS::Vertex(exp.Current());
        gp_Pnt lastPoint = BRep_Tool::Pnt(lastVertex);
        
        // Compare first and last vertices
        return firstPoint.IsEqual(lastPoint, 1e-6);  // Use a tolerance to compare the points
    }
    
    return false;
}

```