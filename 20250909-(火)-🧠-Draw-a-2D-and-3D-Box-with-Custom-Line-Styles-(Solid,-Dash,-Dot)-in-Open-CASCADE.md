## 🎯 Goal

We want to draw a **rectangle (2D box)** and a **cube (3D box)** in Open CASCADE, but not with boring solid lines!
Instead, we will allow the user to pick a **line style** like:

* **実線** (Solid) ➡ `Aspect_TOL_SOLID`
* **点線1** (Dots) ➡ `Aspect_TOL_DOT`
* **点線2 / 点線3** (Dashes) ➡ `Aspect_TOL_DASH`
* **一点鎖 / 二点鎖** (Dash-Dot) ➡ `Aspect_TOL_DOTDASH`
* **補助線** (Helper line) ➡ `Aspect_TOL_DOT`
* **ランダム線** (Random) ➡ simulated by `Aspect_TOL_SOLID` (because OCCT does not support randomness)

---

## 🧰 Step 1: Understanding the Tools

In **Open CASCADE**:

* `AIS_Shape` 🎨 = Displays a shape (face, edge, wire, solid).
* `Prs3d_Drawer` 🖌️ = Holds the visual attributes (colors, widths, line styles).
* `Prs3d_LineAspect` ✏️ = Defines **line color, thickness, and style**.
* `Aspect_TypeOfLine` ➡ Enum with values like:

  * `Aspect_TOL_SOLID`
  * `Aspect_TOL_DASH`
  * `Aspect_TOL_DOT`
  * `Aspect_TOL_DOTDASH`

So, we will **attach the right LineAspect** to our 2D and 3D box.

---

## 🟦 Step 2: Draw a 2D Rectangle with Line Style

👉 This is like drawing on paper.

### Code:

```cpp
// 1️⃣ Create rectangle points
gp_Pnt p1(x, y, 0), p2(x + width, y, 0),
       p3(x + width, y + height, 0), p4(x, y + height, 0);

// 2️⃣ Build wire (frame)
BRepBuilderAPI_MakePolygon poly;
poly.Add(p1); poly.Add(p2); poly.Add(p3); poly.Add(p4);
poly.Close();
TopoDS_Wire wire = poly.Wire();
TopoDS_Face face = BRepBuilderAPI_MakeFace(wire);

// 3️⃣ Fill (optional face)
Handle(AIS_Shape) aisFace = new AIS_Shape(face);
aisFace->SetColor(Quantity_Color(0.8, 0.8, 0.8, Quantity_TOC_RGB));
aisFace->SetTransparency(0.5);

// 4️⃣ Edge wire with style
Handle(AIS_Shape) aisWire = new AIS_Shape(wire);
Handle(Prs3d_LineAspect) lineAspect = new Prs3d_LineAspect(
    Quantity_Color(0, 0, 1, Quantity_TOC_RGB),  // blue
    Aspect_TOL_DASH,                            // dashed line
    2.0                                         // thickness
);
aisWire->Attributes()->SetLineAspect(lineAspect);

// 5️⃣ Display
context->Display(aisFace, Standard_False);
context->Display(aisWire, Standard_True);
```

### 📖 Explanation (for kids):

* **p1 → p4** = 4 corners of the rectangle.
* **wire** = connect the dots = frame of rectangle.
* **face** = colored paper inside the rectangle.
* **lineAspect** = choose the "pen style" (solid, dash, dot).
* **aisFace** = the paper, **aisWire** = the pen drawing around it.

---

## 🧊 Step 3: Draw a 3D Box with Line Style

👉 This is like drawing a cube toy 🧊.

### Code:

```cpp
// 1️⃣ Make the box
TopoDS_Shape boxShape = BRepPrimAPI_MakeBox(dx, dy, dz).Shape();
Handle(AIS_Shape) aisBox = new AIS_Shape(boxShape);

// 2️⃣ Face color
aisBox->SetColor(Quantity_Color(0.6, 0.6, 0.9, Quantity_TOC_RGB));
aisBox->SetTransparency(0.2);

// 3️⃣ Edge style
Handle(Prs3d_LineAspect) edgeAspect = new Prs3d_LineAspect(
    Quantity_Color(1, 0, 0, Quantity_TOC_RGB),  // red edges
    Aspect_TOL_DOTDASH,                         // dash-dot style
    3.0                                         // thickness
);
Handle(Prs3d_Drawer) drawer = aisBox->Attributes();
drawer->SetFaceBoundaryDraw(Standard_True);     // show boundaries
drawer->SetFaceBoundaryAspect(edgeAspect);      // apply style

// 4️⃣ Display
context->Display(aisBox, Standard_True);
```

### 📖 Explanation (for kids):

* **boxShape** = a cube made of LEGO blocks 🧱.
* **aisBox** = how we show the cube.
* **SetColor** = paint the cube.
* **SetFaceBoundaryDraw** = show the edges.
* **SetFaceBoundaryAspect** = change edge style (solid, dashed, etc).

---

## 🎛️ Step 4: Connect to User Choice (C# WPF ComboBox → C++ OCCT)

In your **C# WPF model**, user picks from the drop-down (e.g., `"点線1"`).
You pass that string into C++ → convert to **Aspect\_TypeOfLine**.

### Mapping function:

```cpp
Aspect_TypeOfLine GetLineStyle(const std::string& type)
{
    if (type == "実線")     return Aspect_TOL_SOLID;
    if (type == "点線1")    return Aspect_TOL_DOT;
    if (type == "点線2")    return Aspect_TOL_DASH;
    if (type == "点線3")    return Aspect_TOL_DASH;
    if (type == "一点鎖1")  return Aspect_TOL_DOTDASH;
    if (type == "一点鎖2")  return Aspect_TOL_DOTDASH;
    if (type == "二点鎖1")  return Aspect_TOL_DOTDASH;
    if (type == "二点鎖2")  return Aspect_TOL_DOTDASH;
    if (type == "補助線")   return Aspect_TOL_DOT;
    if (type.rfind("ランダム線", 0) == 0) return Aspect_TOL_SOLID;
    return Aspect_TOL_SOLID;
}
```

---

## 🎉 Step 5: Run and See the Magic

* Pick a style from your drop-down 🖱️.
* For 2D rectangle → edges change.
* For 3D cube → boundaries change.
* Example: **点線1** = dotted edges, **一点鎖1** = dash-dot edges.

---

## 🔮 Professional Tip

* Small objects may look like solid lines even if style is dashed/dotted (because pattern is too tiny).
  👉 Solution: make lines thicker, or zoom in, or draw larger boxes.

---

# 🏆 Summary

* **2D Box**: build a wire, set `SetLineAspect`.
* **3D Box**: build a cube, set `SetFaceBoundaryAspect`.
* **Line style**: mapped from your WPF ComboBox labels.
* Works like choosing different **pens** ✏️ for drawing on paper or coloring a cube toy 🎨🧊.

---
