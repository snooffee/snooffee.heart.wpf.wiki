### ✅ Concept Overview

You’ve already saved data like:

* `Start_x`, `Start_y`, `End_x`, `End_y`
* `ShapeType`: `"Line"`, `"Rectangle"`, `"Circle"`
* Possibly dimensions: `Width`, `Height`, `Radius`

Now you want to **interpret these 2D definitions as base profiles and extrude them into 3D** in a `HelixViewport3D`.

---

### 🧱 Example Mapping from 2D → 3D

| 2D Shape  | Interpretation (3D)                       |
| --------- | ----------------------------------------- |
| Line      | Thin 3D pipe or bar (e.g. `TubeVisual3D`) |
| Rectangle | Extruded box (`BoxVisual3D`)              |
| Circle    | Extruded cylinder (`CylinderVisual3D`)    |

---

### ✅ Step-by-Step Guide

#### 1. Query the 2D Shapes from Database

```csharp
var shapes = new List<CadDataModel>();

using var connection = new SqliteConnection(connectionString);
connection.Open();

using var cmd = connection.CreateCommand();
cmd.CommandText = "SELECT * FROM CadTable WHERE ShapeType IS NOT NULL";

using var reader = cmd.ExecuteReader();
while (reader.Read())
{
    shapes.Add(new CadDataModel
    {
        ShapeType = reader["ShapeType"].ToString(),
        Start_x = Convert.ToDouble(reader["Start_x"]),
        Start_y = Convert.ToDouble(reader["Start_y"]),
        End_x = Convert.ToDouble(reader["End_x"]),
        End_y = Convert.ToDouble(reader["End_y"]),
        Width = reader["Width"] != DBNull.Value ? Convert.ToDouble(reader["Width"]) : 0,
        Height = reader["Height"] != DBNull.Value ? Convert.ToDouble(reader["Height"]) : 0,
        Radius = reader["Radius"] != DBNull.Value ? Convert.ToDouble(reader["Radius"]) : 0,
    });
}
```

---

#### 2. Convert Shapes to 3D using Helix Toolkit

```csharp
var group = new Model3DGroup();

foreach (var shape in shapes)
{
    var start = new Point3D(shape.Start_x, shape.Start_y, 0);
    var end = new Point3D(shape.End_x, shape.End_y, 0);

    switch (shape.ShapeType.ToLower())
    {
        case "line":
            var line = new TubeVisual3D
            {
                Path = new Point3DCollection { start, new Point3D(end.X, end.Y, 10) }, // Extrude in Z
                Diameter = 1,
                Fill = Brushes.Black
            };
            MyViewport.Children.Add(line);
            break;

        case "rectangle":
            var box = new BoxVisual3D
            {
                Center = new Point3D(start.X + shape.Width / 2, start.Y + shape.Height / 2, shape.Height / 2),
                Width = shape.Width,
                Length = shape.Height,
                Height = 10, // Extrude depth
                Fill = Brushes.Gray
            };
            MyViewport.Children.Add(box);
            break;

        case "circle":
            var cylinder = new CylinderVisual3D
            {
                Center = new Point3D(start.X, start.Y, 5),
                Radius = shape.Radius,
                Height = 10,
                Fill = Brushes.SteelBlue
            };
            MyViewport.Children.Add(cylinder);
            break;
    }
}
```

---

### ✅ Result

Your 2D shapes will be visualized in 3D, each shape mapped to a proper 3D counterpart in `HelixViewport3D`.

---

### 🧩 Notes

* You must install the **HelixToolkit.Wpf NuGet package**.
* Make sure you place `HelixViewport3D` in your XAML with a proper camera setup.
* Handle unit scaling and Z-depth carefully — WPF canvas uses pixels, 3D space uses real world-like units.

---

### ✅ Next Ideas

* Animate extrusion height
* Allow user to select 2D shapes and convert one-by-one
* Save 3D data back to database
