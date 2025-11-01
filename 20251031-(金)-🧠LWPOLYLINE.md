# 🖊️ Tutorial: Drawing LWPOLYLINE in WPF with Open CASCADE

---

## 🎯 Goal

We want to **read DXF LWPOLYLINE entities** and draw them in a **3D viewer** using Open CASCADE, **supporting bulges, closure, and color**.

---

## 🛠️ Step 1: Setup `LwPolylineDrawer.h`

Create a **C++/CLI wrapper** to communicate between C# and Open CASCADE. This class handles drawing LWPOLYLINE entities.

```cpp
#pragma once
#include <vcclr.h>
using namespace System;

namespace OCCBridge
{
    public ref class LwPolylineDrawer
    {
    public:
        // Draw a batch of LWPOLYLINE vertices
        static array<int>^ DrawLwPolylineBatch(
            IntPtr ctxPtr,
            array<double>^ x,
            array<double>^ y,
            array<double>^ z,
            array<double>^ bulge,
            array<int>^ r,
            array<int>^ g,
            array<int>^ b,
            array<double>^ transparency,
            array<bool>^ closed);
    };
}
```

**📝 Explanation:**

* `ctxPtr` → Pointer to `AIS_InteractiveContext`.
* `x, y, z` → Vertex coordinates.
* `bulge` → DXF bulge value (0 = straight edge, non-zero = arc).
* `r,g,b` → Vertex color.
* `transparency` → Opacity.
* `closed` → Whether polyline is closed.

---

## 🛠️ Step 2: Implement `LwPolylineDrawer.cpp`

This code converts DXF vertices and bulges into **Open CASCADE edges**, combines them in a **compound**, and displays them.

```cpp
#include "pch.h"
#include "LwPolylineDrawer.h"
#include <AIS_InteractiveContext.hxx>
#include <BRepBuilderAPI_MakeEdge.hxx>
#include <BRepBuilderAPI_MakePolygon.hxx>
#include <TopoDS_Compound.hxx>
#include <BRep_Builder.hxx>
#include <GC_MakeArcOfCircle.hxx>
#include <AIS_Shape.hxx>
#include <gp_Pnt.hxx>
#include <Quantity_Color.hxx>

using namespace OCCBridge;

array<int>^ LwPolylineDrawer::DrawLwPolylineBatch(
    IntPtr ctxPtr,
    array<double>^ x,
    array<double>^ y,
    array<double>^ z,
    array<double>^ bulge,
    array<int>^ r,
    array<int>^ g,
    array<int>^ b,
    array<double>^ transparency,
    array<bool>^ closed)
{
    if (ctxPtr == IntPtr::Zero) return gcnew array<int>(0);
    AIS_InteractiveContext* rawCtx = static_cast<AIS_InteractiveContext*>(ctxPtr.ToPointer());
    if (!rawCtx || x->Length < 2) return gcnew array<int>(0);

    Handle(AIS_InteractiveContext) ctx(rawCtx);
    BRep_Builder builder;
    TopoDS_Compound compound;
    builder.MakeCompound(compound);

    for (int i = 0; i < x->Length - 1; i++)
    {
        gp_Pnt p1(x[i], y[i], z[i]);
        gp_Pnt p2(x[i + 1], y[i + 1], z[i + 1]);

        if (bulge[i] == 0.0)
        {
            builder.Add(compound, BRepBuilderAPI_MakeEdge(p1, p2));
        }
        else
        {
            // Approximate arc from bulge
            Standard_Real chordLength = gp_Vec(p1, p2).Magnitude();
            Standard_Real sagitta = bulge[i] * chordLength / 2.0;
            gp_Pnt mid((p1.X() + p2.X())/2.0, (p1.Y() + p2.Y())/2.0, (p1.Z() + p2.Z())/2.0);
            gp_Vec perpVec(-(p2.Y()-p1.Y()), p2.X()-p1.X(), 0);
            perpVec.Normalize(); perpVec.Multiply(sagitta);
            gp_Pnt arcMid = mid.Translated(perpVec);

            Handle(Geom_TrimmedCurve) arc = GC_MakeArcOfCircle(p1, arcMid, p2);
            builder.Add(compound, BRepBuilderAPI_MakeEdge(arc));
        }
    }

    if (closed[0])
    {
        builder.Add(compound, BRepBuilderAPI_MakeEdge(
            gp_Pnt(x[x->Length-1], y[y->Length-1], z[z->Length-1]),
            gp_Pnt(x[0], y[0], z[0])
        ));
    }

    Handle(AIS_Shape) aisShape = new AIS_Shape(compound);
    ctx->SetColor(aisShape, Quantity_Color(r[0]/255.0, g[0]/255.0, b[0]/255.0, Quantity_TOC_RGB), Standard_False);
    ctx->SetTransparency(aisShape, transparency[0], Standard_False);
    ctx->Display(aisShape, Standard_False);
    ctx->UpdateCurrentViewer();

    array<int>^ ids = gcnew array<int>(1);
    ids[0] = (int)aisShape.get();
    return ids;
}
```

**📝 Key Points:**

* Bulge conversion uses **sagitta method** to approximate arcs.
* Supports **closed polylines**.
* Colors are applied in **RGB normalized format**.

---

## 🛠️ Step 3: EntityDrawerHelper.cs

C# **helper function** to call the native drawer:

```csharp
public static async Task LwPolyline(ViewerHandle viewer, List<(double x, double y, double z, double bulge, int color)> lwpolyVertices, bool isClosed)
{
    if (lwpolyVertices == null || lwpolyVertices.Count < 2 || viewer?.ContextPtr == IntPtr.Zero)
        return;

    int n = lwpolyVertices.Count;

    double[] xArr = lwpolyVertices.Select(p => p.x).ToArray();
    double[] yArr = lwpolyVertices.Select(p => p.y).ToArray();
    double[] zArr = lwpolyVertices.Select(p => p.z).ToArray();
    double[] bulgeArr = lwpolyVertices.Select(p => p.bulge).ToArray();

    int[] rArr = lwpolyVertices.Select(p => (int)AcadColorToRgb(p.color).r).ToArray();
    int[] gArr = lwpolyVertices.Select(p => (int)AcadColorToRgb(p.color).g).ToArray();
    int[] bArr = lwpolyVertices.Select(p => (int)AcadColorToRgb(p.color).b).ToArray();

    double[] transparencyArr = new double[n]; // opaque
    bool[] closedArr = new bool[n]; for (int i=0;i<n;i++) closedArr[i]=isClosed;

    var ids = LwPolylineDrawer.DrawLwPolylineBatch(viewer.ContextPtr, xArr, yArr, zArr, bulgeArr, rArr, gArr, bArr, transparencyArr, closedArr);

    for (int i=0;i<ids.Length;i++)
        _dxfShapeDict[ids[i]] = new { Type = "LwPolyline", Data = lwpolyVertices[i] };
}
```

**📝 Explanation:**

* Converts vertices & bulges to arrays.
* Calls **native C++ batch drawer**.
* Stores shape ID for later reference.

---

## 🛠️ Step 4: Integrate DXF Parsing (`DxfHelper.cs`)

* Parse **LWPOLYLINE entities** with **X, Y, bulge, closed, color**.
* Add them to a list `lwpolylinesList`.
* Later, call `EntityDrawerHelper.LwPolyline(...)` for each polyline.

```csharp
foreach (var (vertices, closed, color) in lwpolylinesList)
{
    var lwVerticesWithColor = vertices.Select(v => (v.x, v.y, 0.0, v.bulge, color)).ToList();
    await LwPolyline(viewer, lwVerticesWithColor, closed);
}
```

**📝 Notes:**

* Bulge values are preserved.
* LWPOLYLINE closure flags respected.
* Colors applied per entity.

---

## ✅ Step 5: Full Rendering Flow

1. Load DXF file.
2. Parse entities into lists.
3. Clear previous shapes.
4. Draw shapes in batches:

   * LWPOLYLINE
   * POLYLINE
   * HATCH
   * Lines, arcs, circles, etc.

This modular approach keeps **performance high** and **code maintainable**.

---

## 🎨 Summary

| Feature       | Status                     |
| ------------- | -------------------------- |
| LWPOLYLINE    | ✅ Drawn with bulge support |
| Closed/Opened | ✅ Respected                |
| Color         | ✅ From DXF color code      |
| Transparency  | ✅ Optional                 |
| Integration   | ✅ With DXF parser & viewer |

**💡 Tips:**

* Bulge approximation uses **GC_MakeArcOfCircle**.
* Keep all **native Open CASCADE handles alive** to avoid GC issues.
* Use **batch drawing** for performance on large DXFs.

---


# DxfHelper.cs
```csharp
using Fw.Models;
using Fw.StaticMenu.DynamicMenuItem.ViewModels;
using OCCBridge;
using System.Globalization;
using System.IO;
using System.Linq.Expressions;
using static Fw.Helpers.EntityDrawerHelper;
using static Fw.Helpers.MouseInteraction;
using static Fw.StaticMenu.DynamicMenuItem.Helpers.DxfHelper;
using static OCCBridge.ShapeDrawer;
using static OCCBridge.ViewerManager;
using Application = System.Windows.Application;

namespace Fw.StaticMenu.DynamicMenuItem.Helpers
{
    public class DxfHelper
    {
        private readonly dynamic viewer;
        private readonly dynamic HostPanel;
        private readonly dynamic loadingOverlay;

        public DxfHelper(dynamic viewer, dynamic hostPanel, dynamic loadingOverlay)
        {
            this.viewer = viewer;
            this.HostPanel = hostPanel;
            this.loadingOverlay = loadingOverlay;
        }
        private EnvViewModel<EnvSousahouhouModel> viewModelSousahouhou;
        private EnvViewModel<EnvHoujiyouModel> viewModelHoujiyou;

        // ============================================================
        #region --- DimensionItem Record ---
        // ============================================================
        public class DimensionItem
        {
            public double StartX { get; set; }
            public double StartY { get; set; }
            public double StartZ { get; set; }

            public double EndX { get; set; }
            public double EndY { get; set; }
            public double EndZ { get; set; }

            public double LeaderX { get; set; }
            public double LeaderY { get; set; }
            public double LeaderZ { get; set; }

            public string Text { get; set; } = string.Empty;
            public string Type { get; set; } = "Linear"; // Linear, Radial, Diameter, Angular
            public string DimColor { get; set; } = "Yellow";
        }
        #endregion

        // ============================================================
        #region --- Dimension Data Models ---
        // ============================================================
        public class LinearDimensionData
        {
            public double startX, startY, startZ;
            public double endX, endY, endZ;
            public double textX, textY, textHeight;
            public double rotationAngle;
            public int dimColor, textColor;
            public string linetype;
            public string text;
        }

        public class RadialDimensionData
        {
            public double centerX, centerY, centerZ;
            public double radius;
            public double textX, textY, textHeight;
            public double rotationAngle;
            public int dimColor, textColor;
            public string linetype;
            public string text;
        }

        public class DiameterDimensionData
        {
            public double centerX, centerY, centerZ;
            public double diameter;
            public double textX, textY, textHeight;
            public double rotationAngle;
            public int dimColor, textColor;
            public string linetype;
            public string text;
        }

        public class AngularDimensionData
        {
            public double vertexX, vertexY, vertexZ;
            public double line1X, line1Y, line1Z;
            public double line2X, line2Y, line2Z;
            public double textX, textY, textHeight;
            public double rotationAngle;
            public int dimColor, textColor;
            public string linetype;
            public string text;
        }
        #endregion


        // ✅ DXF Entity Parser
        private (
		List<(List<(double x, double y, double bulge)> vertices, bool closed, int color)> lwpolylinesList,
		List<(List<(double x, double y)> boundaryPoints, int color, string patternName, bool isSolid)> hatchList,
		List<LinearDimensionData> linearDimensionsList,
        List<AngularDimensionData> angularDimensionsList,
        List<RadialDimensionData> radialDimensionsList,
        List<DiameterDimensionData> diameterDimensionsList,
        List<(double cx, double cy, double semiMajor, double semiMinor, double rotationAngle, int color, string linetype)> ellipsesList,
        List<(List<(double x, double y, double z)> controlPoints, int color, int degree)> splinesList,
        List<(List<(double x, double y, double z, int color)> vertices, bool closed)> polylinesList,
        List<(double x, double y, double z, int color)> verticesList,
        List<(double x1, double y1, double x2, double y2, int color)> byBlocksList,
        List<(double x1, double y1, double x2, double y2, double x3, double y3, double x4, double y4, int color)> solidsList,
        List<(double cx, double cy, double r, double startAngle, double endAngle, int color, string linetype)> arcsList,
        List<(double x, double y, int color)> pointsList,
        List<(double x1, double y1, double x2, double y2, int color, string linetype)> linesList,
        List<(double cx, double cy, double r, int color, string linetype)> circlesList,
        List<(double x, double y, string value, double height, double rotation, int color)> textsList)
        ParseDxfEntities(string filePath)
        {
            var pairs = ReadDxfPairs(filePath);

			var lwpolylinesList = new List<(List<(double x, double y, double bulge)> vertices, bool closed, int color)>(512);
			var linearDimensionsList = new List<LinearDimensionData>(1024);
            var angularDimensionsList = new List<AngularDimensionData>(1024);
            var radialDimensionsList = new List<RadialDimensionData>(1024);
            var diameterDimensionsList = new List<DiameterDimensionData>(1024);
            var ellipsesList = new List<(double cx, double cy, double semiMajor, double semiMinor, double rotationAngle, int color, string linetype)>(1024);
            var splinesList = new List<(List<(double x, double y, double z)> controlPoints, int color, int degree)>(1024);
            var polylinesList = new List<(List<(double x, double y, double z, int color)> vertices, bool closed)>(1024);
            var verticesList = new List<(double, double, double, int)>(4096);
            var byBlocksList = new List<(double, double, double, double, int)>(4096);
            var solidsList = new List<(double, double, double, double, double, double, double, double, int)>(1024);
            var arcsList = new List<(double, double, double, double, double, int, string)>(2048);
            var pointsList = new List<(double, double, int)>(2048);
            var linesList = new List<(double, double, double, double, int, string)>(4096);
            var circlesList = new List<(double, double, double, int, string)>(2048);
            var textsList = new List<(double, double, string, double, double, int)>(2048);
			var hatchList = new List<(List<(double x, double y)> boundaryPoints, int color, string patternName, bool isSolid)>(512);

			bool inEntities = false;

            for (int i = 0; i < pairs.Count; i++)
            {
                var (code, value) = pairs[i];

                // wait until ENTITIES
                if (!inEntities)
                {
                    if (code == "0" && value.Equals("SECTION", StringComparison.OrdinalIgnoreCase)
                        && i + 1 < pairs.Count)
                    {
                        var (c2, v2) = pairs[++i];
                        if (c2 == "2" && v2.Equals("ENTITIES", StringComparison.OrdinalIgnoreCase))
                            inEntities = true;
                    }
                    continue;
                }

                if (code != "0") continue;

                string entity = value.ToUpperInvariant();
                if (entity == "ENDSEC") break;

                // working variables
                double x1 = 0, y1 = 0, x2 = 0, y2 = 0, x3 = 0, y3 = 0, x4 = 0, y4 = 0;
                double cx = 0, cy = 0, r = 0, startAngle = 0, endAngle = 0, semiMajor = 0, semiMinor = 0, rotationAngle = 0;
                double tx = 0, ty = 0, height = 0, rotation = 0;
                double px = 0, py = 0, pz = 0;
                string textValue = string.Empty;
                int color = 7;

                string linetype = "CONTINUOUS";

                // --- POLYLINE special handling ---
                if (entity == "POLYLINE")
                {
                    var currentVertices = new List<(double x, double y, double z, int color)>(32);
                    bool isClosed = false;
                    int localColor = 7;

                    i++; // move to next pair after POLYLINE
                    while (i < pairs.Count)
                    {
                        var (c, v) = pairs[i];

                        if (c == "0" && v.Equals("SEQEND", StringComparison.OrdinalIgnoreCase))
                        {
                            i++; // consume SEQEND
                            break;
                        }

                        if (c == "0" && v.Equals("VERTEX", StringComparison.OrdinalIgnoreCase))
                        {
                            double vx = 0, vy = 0, vz = 0; int vcolor = localColor;

                            // read attributes of this vertex
                            i++; // move to first attribute after VERTEX
                            while (i < pairs.Count)
                            {
                                var (vc, vv) = pairs[i];
                                if (vc == "0") break; // next entity starts here

                                if (vc == "10") double.TryParse(vv, NumberStyles.Float, CultureInfo.InvariantCulture, out vx);
                                else if (vc == "20") double.TryParse(vv, NumberStyles.Float, CultureInfo.InvariantCulture, out vy);
                                else if (vc == "30") double.TryParse(vv, NumberStyles.Float, CultureInfo.InvariantCulture, out vz);
                                else if (vc == "62") int.TryParse(vv, out vcolor);

                                i++;
                            }

                            currentVertices.Add((vx, vy, vz, vcolor));
                            continue; // don’t increment i again here; loop handles it
                        }

                        // flags or color for the polyline itself
                        if (c == "70" && int.TryParse(v, out int flag)) isClosed = (flag & 1) != 0;
                        else if (c == "62") int.TryParse(v, out localColor);

                        i++;
                    }

                    if (currentVertices.Count > 0)
                        polylinesList.Add((currentVertices, isClosed));

                    i--; // so the outer for sees the right next record
                    continue;
                }

				// --- LWPOLYLINE special handling ---
				if (entity == "LWPOLYLINE")
				{
					var currentVertices = new List<(double x, double y, double bulge)>(32);
					bool isClosed = false;
					int localColor = 7;

					i++; // move to next pair after LWPOLYLINE
					while (i < pairs.Count)
					{
						var (c, v) = pairs[i];

						if (c == "0") break; // next entity

						if (c == "10") // X coordinate
						{
							double x = 0, y = 0, bulge = 0;

							double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out x);

							if (i + 1 < pairs.Count && pairs[i + 1].Item1 == "20")
							{
								double.TryParse(pairs[i + 1].Item2, NumberStyles.Float, CultureInfo.InvariantCulture, out y);
								i++; // skip Y
							}

							// Optional bulge (code 42)
							if (i + 1 < pairs.Count && pairs[i + 1].Item1 == "42")
							{
								double.TryParse(pairs[i + 1].Item2, NumberStyles.Float, CultureInfo.InvariantCulture, out bulge);
								i++;
							}

							currentVertices.Add((x, y, bulge));
						}
						else if (c == "70" && int.TryParse(v, out int flag))
						{
							isClosed = (flag & 1) != 0;
						}
						else if (c == "62")
						{
							int.TryParse(v, out localColor);
						}

						i++;
					}

					if (currentVertices.Count > 0)
						lwpolylinesList.Add((currentVertices, isClosed, localColor));

					i--; // outer loop continues correctly
					continue;
				}


				#region --- SPLINE special handling --- 
				// Got error (OpenCASCADE error: BSpline curve: Knots interval values too close) so comment up for future study *****
				if (entity == "SPLINE")
                {
                    int localColor = 7;
                    List<(double x, double y, double z)> controlPoints = new();
                    int splineDegree = 0;

                    i++; // Move to next pair
                    while (i < pairs.Count)
                    {
                        var (c, v) = pairs[i];

                        if (c == "0") break; // End of entity

                        if (c == "70") int.TryParse(v, out _); // spline flags (optional)
                        else if (c == "71") int.TryParse(v, out splineDegree); // spline degree
                        else if (c == "62") int.TryParse(v, out localColor);
                        else if (c == "10")
                        {
                            double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out double x);
                            double y = 0, z = 0;

                            // read next two values: 20 (Y), 30 (Z)
                            if (i + 2 < pairs.Count &&
                                pairs[i + 1].Item1 == "20" &&
                                pairs[i + 2].Item1 == "30")
                            {
                                double.TryParse(pairs[i + 1].Item2, NumberStyles.Float, CultureInfo.InvariantCulture, out y);
                                double.TryParse(pairs[i + 2].Item2, NumberStyles.Float, CultureInfo.InvariantCulture, out z);
                                controlPoints.Add((x, y, z));
                                i += 2; // move past 20, 30
                            }
                        }

                        i++;
                    }

                    if (controlPoints.Count > 0)
                    {
                        splinesList.Add((controlPoints, localColor, splineDegree));
                    }

                    i--; // backtrack to let main loop proceed correctly
                    continue;
                }

                #endregion

                // --- ELLIPSE special handling --- 
                if (entity == "ELLIPSE")
                {
                    i++; // move to next pair after ELLIPSE
                    while (i < pairs.Count)
                    {
                        var (c, v) = pairs[i];

                        // End of entity
                        if (c == "0") break;

                        if (c == "10") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out cx); // X center
                        else if (c == "20") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out cy); // Y center
                        else if (c == "40") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out semiMajor); // Semi-major axis
                        else if (c == "41") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out semiMinor); // Semi-minor axis
                        else if (c == "50") double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out rotationAngle); // Rotation angle
                        else if (c == "62") int.TryParse(v, out color); // Color
                        else if (c == "6") linetype = v; // Line type

                        i++;
                    }

                    // Add the parsed ellipse data to the ellipsesList
                    ellipsesList.Add((cx, cy, semiMajor, semiMinor, rotationAngle, color, linetype));
                    i--; // so the outer loop sees the right next record
                    continue;
                }

                // ---------------- DIMENSION ----------------
                if (entity == "DIMENSION")
                {
                    double textX = 0, textY = 0, textZ = 0, textHeight = 2.5;
                    x1 = 0; y1 = 0; double z1 = 0;
                    x2 = 0; y2 = 0; double z2 = 0;
                    x3 = 0; y3 = 0; double z3 = 0;
                    x4 = 0; y4 = 0; double z4 = 0;
                    double x5 = 0, y5 = 0, z5 = 0;
                    double x6 = 0, y6 = 0, z6 = 0;
                    rotationAngle = 0.0;
                    string text = string.Empty;
                    linetype = string.Empty;
                    int dimColor = 7, textColor = 7;
                    string dimType = "LINEAR";

                    i++;
                    while (i < pairs.Count)
                    {
                        (code, value) = pairs[i];
                        if (code == "0") { i--; break; }

                        switch (code)
                        {
                            case "2":
                                if (!string.IsNullOrEmpty(value))
                                {
                                    string dimName = value.Trim().ToUpperInvariant();
                                    if (dimName.Contains("RADIAL")) dimType = "RADIUS";
                                    else if (dimName.Contains("DIAMETER")) dimType = "DIAMETER";
                                    else if (dimName.Contains("ANGULAR")) dimType = "ANGULAR";
                                    else dimType = "LINEAR";
                                }
                                break;

                            case "10": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out x1); break;
                            case "20": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out y1); break;
                            case "30": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out z1); break;

                            case "11": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out x2); break;
                            case "21": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out y2); break;
                            case "31": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out z2); break;

                            case "12": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out x3); break;
                            case "22": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out y3); break;
                            case "32": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out z3); break;

                            case "13": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out textX); break;
                            case "23": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out textY); break;
                            case "33": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out textZ); break;

                            case "14": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out x4); break;
                            case "24": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out y4); break;
                            case "34": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out z4); break;

                            case "15": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out x5); break;
                            case "25": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out y5); break;
                            case "35": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out z5); break;

                            case "16": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out x6); break;
                            case "26": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out y6); break;
                            case "36": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out z6); break;

                            case "1":
                            case "3":
                                text = value; break;

                            case "40": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out textHeight); break;
                            case "50": double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out rotationAngle); break;

                            case "62": int.TryParse(value, out dimColor); break;
                            case "6": linetype = value; break;

                            case "70":
                                if (int.TryParse(value, out int flag))
                                {
                                    dimType = flag switch
                                    {
                                        0 or 1 => "LINEAR",
                                        2 => "ALIGNED",
                                        3 => "ANGULAR",
                                        4 => "DIAMETER",
                                        5 => "RADIUS",
                                        _ => "LINEAR"
                                    };
                                }
                                break;
                        }
                        i++;
                    }

                    // Add to lists
                    switch (dimType)
                    {
                        case "LINEAR":
                        case "ALIGNED":
                            linearDimensionsList.Add(new LinearDimensionData
                            {
                                startX = x1,
                                startY = y1,
                                startZ = z1,
                                endX = x2,
                                endY = y2,
                                endZ = z2,
                                textX = textX,
                                textY = textY,
                                textHeight = textHeight,
                                rotationAngle = rotationAngle,
                                dimColor = dimColor,
                                textColor = textColor,
                                linetype = linetype,
                                text = string.IsNullOrEmpty(text) ? "DIM" : text
                            });
                            linesList.Add((x1, y1, x2, y2, dimColor, linetype));
                            textsList.Add((textX, textY, string.IsNullOrEmpty(text) ? "DIM" : text, textHeight, rotationAngle, dimColor));
                            break;

                        case "RADIUS":
                            radialDimensionsList.Add(new RadialDimensionData
                            {
                                centerX = x1,
                                centerY = y1,
                                centerZ = z1,
                                radius = Math.Sqrt(Math.Pow(x2 - x1, 2) + Math.Pow(y2 - y1, 2)),
                                textX = textX,
                                textY = textY,
                                textHeight = textHeight,
                                rotationAngle = rotationAngle,
                                dimColor = dimColor,
                                textColor = textColor,
                                linetype = linetype,
                                text = string.IsNullOrEmpty(text) ? "DIM" : text
                            });
                            break;

                        case "DIAMETER":
                            diameterDimensionsList.Add(new DiameterDimensionData
                            {
                                centerX = x1,
                                centerY = y1,
                                centerZ = z1,
                                diameter = Math.Sqrt(Math.Pow(x2 - x1, 2) + Math.Pow(y2 - y1, 2)) * 2,
                                textX = textX,
                                textY = textY,
                                textHeight = textHeight,
                                rotationAngle = rotationAngle,
                                dimColor = dimColor,
                                textColor = textColor,
                                linetype = linetype,
                                text = string.IsNullOrEmpty(text) ? "DIM" : text
                            });
                            break;

                        case "ANGULAR":
                            angularDimensionsList.Add(new AngularDimensionData
                            {
                                vertexX = x1,
                                vertexY = y1,
                                vertexZ = z1,
                                line1X = x2,
                                line1Y = y2,
                                line1Z = z2,
                                line2X = x3,
                                line2Y = y3,
                                line2Z = z3,
                                textX = textX,
                                textY = textY,
                                textHeight = textHeight,
                                rotationAngle = rotationAngle,
                                dimColor = dimColor,
                                textColor = textColor,
                                linetype = linetype,
                                text = string.IsNullOrEmpty(text) ? "DIM" : text
                            });
                            break;
                    }
                }

				// --- HATCH entity handling ---
				if (entity == "HATCH")
				{
					string patternName = "SOLID"; // default pattern
					int localColor = 7;           // default color
					bool isSolid = false;         // default fill
					var loops = new List<List<(double x, double y)>>(); // all loops of this hatch
					List<(double x, double y)> currentLoop = null;

					i++; // move to next pair after HATCH
					while (i < pairs.Count)
					{
						(code, value) = pairs[i];

						if (code == "0")
							break; // end of HATCH

						switch (code)
						{
							case "2": // Hatch pattern name
								patternName = value.Trim();
								break;

							case "62": // Color number
								int.TryParse(value, out localColor);
								break;

							case "70": // Hatch flags
								if (int.TryParse(value, out int flag))
									isSolid = (flag & 1) != 0; // bit 1 = solid fill
								break;

							case "91": // Number of loops
									   // Optional: can pre-allocate loop list
								loops = new List<List<(double x, double y)>>(int.Parse(value));
								break;

							case "92": // Loop type
									   // 1 = polyline, 2 = external, etc.
									   // Start a new loop
								currentLoop = new List<(double x, double y)>();
								loops.Add(currentLoop);
								break;

							case "10": // X coordinate
								double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out double x);
								if (i + 1 < pairs.Count && pairs[i + 1].Item1 == "20")
								{
									double.TryParse(pairs[i + 1].Item2, NumberStyles.Float, CultureInfo.InvariantCulture, out double y);
									if (currentLoop == null)
									{
										// If no loop started, create default loop
										currentLoop = new List<(double x, double y)>();
										loops.Add(currentLoop);
									}
									currentLoop.Add((x, y));
									i++; // skip the Y coordinate pair
								}
								break;

								// Optional: handle bulges or arcs if needed (codes 42,43)
								// case "42": // start bulge
								// case "43": // end bulge
						}

						i++;
					}

					// Flatten loops for HatchDrawer
					foreach (var loop in loops)
					{
						if (loop.Count >= 3) // need at least 3 points to make a face
						{
							hatchList.Add((loop, localColor, patternName, isSolid));
						}
					}

					i--; // Adjust index so outer loop continues correctly
					continue;
				}



				// --- normal entity loop ---
				for (++i; i < pairs.Count; i++)
                {
                    var (c, v) = pairs[i];
                    if (c == "0") { i--; break; }

                    double dval = 0; int ival = 0;
                    double.TryParse(v, NumberStyles.Float, CultureInfo.InvariantCulture, out dval);
                    int.TryParse(v, out ival);

                    switch (entity)
                    {
                        case "SOLID":
                            if (c == "10") x1 = dval;
                            else if (c == "20") y1 = dval;
                            else if (c == "11") x2 = dval;
                            else if (c == "21") y2 = dval;
                            else if (c == "12") x3 = dval;
                            else if (c == "22") y3 = dval;
                            else if (c == "13") x4 = dval;
                            else if (c == "23") y4 = dval;
                            else if (c == "62") color = ival;
                            break;

                        case "ARC":
                            if (c == "10") cx = dval;
                            else if (c == "20") cy = dval;
                            else if (c == "40") r = dval;
                            else if (c == "50") startAngle = dval;
                            else if (c == "51") endAngle = dval;
                            else if (c == "62") color = ival;
                            else if (c == "6") linetype = v;
                            break;

                        case "POINT":
                            if (c == "10") px = dval;
                            else if (c == "20") py = dval;
                            else if (c == "62") color = ival;
                            break;

                        case "LINE":
                            if (c == "10") x1 = dval;
                            else if (c == "20") y1 = dval;
                            else if (c == "11") x2 = dval;
                            else if (c == "21") y2 = dval;
                            else if (c == "62") color = ival;
                            else if (c == "6") linetype = v;
                            break;

                        case "CIRCLE":
                            if (c == "10") cx = dval;
                            else if (c == "20") cy = dval;
                            else if (c == "40") r = dval;
                            else if (c == "62") color = ival;
                            else if (c == "6") linetype = v;
                            break;

                        case "TEXT":
                            if (c == "10") tx = dval;
                            else if (c == "20") ty = dval;
                            else if (c == "1") textValue = v;
                            else if (c == "40") height = dval;
                            else if (c == "50") rotation = dval;
                            else if (c == "62") color = ival;
                            break;

                        case "BYBLOCK":
                            if (c == "10") x1 = dval;
                            else if (c == "20") y1 = dval;
                            else if (c == "11") x2 = dval;
                            else if (c == "21") y2 = dval;
                            else if (c == "62") color = ival;
                            break;

                        case "VERTEX":
                            if (c == "10") x1 = dval;
                            else if (c == "20") y1 = dval;
                            else if (c == "30") pz = dval;
                            else if (c == "62") color = ival;
                            break;
                    }
                }

                // finalize
                switch (entity)
                {
                    case "SOLID":
                        solidsList.Add((x1, y1, x2, y2, x3, y3, x4, y4, color));
                        break;
                    case "ARC":
                        arcsList.Add((cx, cy, r, startAngle, endAngle, color, linetype));
                        break;
                    case "POINT":
                        pointsList.Add((px, py, color));
                        break;
                    case "LINE":
                        linesList.Add((x1, y1, x2, y2, color, linetype));
                        break;
                    case "CIRCLE":
                        circlesList.Add((cx, cy, r, color, linetype));
                        break;
                    case "TEXT":
                        textsList.Add((tx, ty, textValue, height, rotation, color));
                        break;
                    case "BYBLOCK":
                        byBlocksList.Add((x1, y1, x2, y2, color));
                        break;
                    case "VERTEX":
                        verticesList.Add((x1, y1, pz, color));
                        break;
                }
            }

            return (
                lwpolylinesList,
				hatchList,
				linearDimensionsList,
                angularDimensionsList,
                radialDimensionsList,
                diameterDimensionsList,
                ellipsesList,
                splinesList,
                polylinesList,
                verticesList,
                byBlocksList,
                solidsList,
                arcsList,
                pointsList,
                linesList,
                circlesList,
                textsList);
        }


        // ============================================================
        #region --- Dimension Builder ---
        // ============================================================
        public static class DimensionBuilder
        {
            public static List<DimensionItem> BuildAllDimensions(
                List<LinearDimensionData> linearList,
                List<RadialDimensionData> radialList,
                List<DiameterDimensionData> diameterList,
                List<AngularDimensionData> angularList)
            {
                var result = new List<DimensionItem>(linearList.Count + radialList.Count + diameterList.Count + angularList.Count);

                // Linear
                result.AddRange(linearList.Select(l => new DimensionItem
                {
                    StartX = l.startX,
                    StartY = l.startY,
                    EndX = l.endX,
                    EndY = l.endY,
                    Text = "Linear",
                    Type = "Linear"
                }));

                // Radial
                result.AddRange(radialList.Select(r => new DimensionItem
                {
                    StartX = r.centerX,
                    StartY = r.centerY,
                    LeaderX = r.centerX + r.radius,
                    LeaderY = r.centerY,
                    Text = "R",
                    Type = "Radial"
                }));

                // Diameter
                result.AddRange(diameterList.Select(d => new DimensionItem
                {
                    StartX = d.centerX - d.diameter / 2,
                    EndX = d.centerX + d.diameter / 2,
                    StartY = d.centerY,
                    EndY = d.centerY,
                    Text = "Φ",
                    Type = "Diameter"
                }));

                // Angular
                result.AddRange(angularList.Select(a => new DimensionItem
                {
                    StartX = a.vertexX,
                    StartY = a.vertexY,
                    LeaderX = a.line1X,
                    LeaderY = a.line1Y,
                    Text = "∠",
                    Type = "Angular"
                }));

                return result;
            }
        }
        #endregion


        // ✅ Load DXF and draw
        public async Task LoadDxfAsync(string filePath)
        {
            if (viewer == null) return; // viewer not ready yet

            if (string.IsNullOrEmpty(filePath) || !File.Exists(filePath)) return;

            try
            {
                // parse on background thread
                var (
                    lwpolylinesList,
					hatchList,
					linearDimensionsList,
                    angularDimensionsList,
                    radialDimensionsList,
                    diameterDimensionsList,
                    ellipsesList,
                    splinesList,
                    polylinesList,
                    verticesList,
                    byBlocksList,
                    solidsList,
                    arcsList,
                    pointsList,
                    linesList,
                    circlesList,
                    textsListRaw) = await Task.Run(() => ParseDxfEntities(filePath));

                // make sure viewer is present
                if (viewer == null || viewer.NativeHandle == IntPtr.Zero) return;

                // Clear existing shapes
                if (viewer?.NativeHandle != IntPtr.Zero)
                    ClearAllShapes(viewer.NativeHandle);

                _dxfShapeDict.Clear(); // <— clear previous IDs

                // Batch and draw ByBlock entities
                if (byBlocksList?.Count > 0)
                {
                    await DrawEntitiesBatch(byBlocksList, async (batch) =>
                    {
                        var byBlockBatch = batch.Select(b => (b.x1, b.y1, 0.0, b.x2, b.y2, 0.0, b.color)).ToList();
                        await ByBlock(viewer, byBlockBatch);
                    });
                }

                // Batch and draw polylines
                if (verticesList?.Count > 0)
                {
                    await DrawEntitiesBatch(verticesList, async (batch) =>
                    {
                        var vertexBatch = batch.Select(v => (v.x, v.y, 0.0, 0.0, 0.0, 0.0, v.color)).ToList();
                        await Vertex(viewer, vertexBatch);  // Replace with actual method for drawing vertices
                    });

                }

                foreach (var (vertices, closed) in polylinesList)
                {
                    await Polyline(viewer, vertices, closed);
                }

				// --- Draw LWPOLYLINEs ---
				if (lwpolylinesList?.Count > 0)
				{
					foreach (var (vertices, closed, color) in lwpolylinesList)
					{
						// Merge outer color into vertices if the inner color is not already set
						var lwVerticesWithColor = vertices
							.Select(v => (v.x, v.y, 0.0, v.bulge, color))
							.ToList();

						await LwPolyline(viewer, lwVerticesWithColor, closed);
					}
				}

				// Batch and draw solids
				if (solidsList?.Count > 0)
                {
                    await DrawEntitiesBatch(solidsList, async (batch) =>
                    {
                        await Solid(viewer, batch);
                    });
                }

                // Batch and draw arcs
                if (arcsList?.Count > 0)
                {
                    await DrawEntitiesBatch(arcsList, async (batch) =>
                    {
                        await Arc(viewer, batch);
                    });
                }

                // Batch and draw points
                if (pointsList?.Count > 0)
                {
                    await DrawEntitiesBatch(pointsList, async (batch) =>
                    {
                        await Point(viewer, batch);
                    });
                }

                // Batch and draw lines
                if (linesList?.Count > 0)
                {
                    await DrawEntitiesBatch(linesList, async (batch) =>
                    {
                        await Line(viewer, batch);
                    });
                }

                // Batch and draw circles
                if (circlesList?.Count > 0)
                {
                    await DrawEntitiesBatch(circlesList, async (batch) =>
                    {
                        await Circle(viewer, batch);
                    });
                }

                // --- Batch and Draw Ellipses ---
                if (ellipsesList?.Count > 0)
                {
                    await DrawEntitiesBatch(ellipsesList, async (batch) =>
                    {
                        await Ellipse(viewer, batch);
                    });
                }

                // --- Draw SPLINES ---
                if (splinesList?.Count > 0)
                {
                    await DrawEntitiesBatch(splinesList, async (batch) =>
                    {
                        // Handle drawing of splines here
                        foreach (var (controlPoints, color, degree) in batch)
                        {
                            // Assuming `DrawSpline` is a method to draw splines that takes control points, color, and degree
                            await Spline(viewer, controlPoints, color, degree);
                        }
                    });
                }

				// --- Draw HATCH entities ---
				if (hatchList?.Count > 0)
				{
					await DrawEntitiesBatch(hatchList, async (batch) =>
					{
						foreach (var (boundaryPoints, color, patternName, isSolid) in batch)
						{
							await Hatch(viewer, new List<List<(double x, double y)>> { boundaryPoints }, color, patternName, isSolid);
						}

					});
				}


				// --- Draw Dimensions ---
				var allDimensions = DimensionBuilder.BuildAllDimensions(linearDimensionsList, radialDimensionsList, diameterDimensionsList, angularDimensionsList);
                foreach (var dim in allDimensions)
                    await Dimension(viewer, new List<DimensionItem> { dim });



                // --- Batch Draw ---
                if (allDimensions.Count > 0)
                {
                    await DrawEntitiesBatch(allDimensions, async (batch) =>
                    {
                        foreach (var dim in batch)
                        {
                            await Dimension(viewer, new List<DimensionItem> { dim });
                        }
                    });
                }

                // --- Prepare Texts for DrawTextBatch ---
                if (textsListRaw?.Count > 0 && viewer?.NativeHandle != IntPtr.Zero)
                {
                    await DrawEntitiesBatch(textsListRaw, async (batch) =>
                    {
                        await Text(viewer, batch);
                    });
                }

                var title = (string)Application.Current.Resources["str_sousahouhou"];
                viewModelSousahouhou = new EnvViewModel<EnvSousahouhouModel>(title);
                var data = await viewModelSousahouhou.LoadModelAsync((Expression<Func<EnvSousahouhouModel, bool>>)(x => x.Title == title));
                if (data is null) return;
                await Attach(HostPanel, viewer, data.First());

                if (viewer?.ViewPtr != IntPtr.Zero)
                {
                    // Make sure FitAll runs on UI thread and after host layout
                    await Application.Current.Dispatcher.InvokeAsync(async () =>
                    {
                        // ✅ Use HostPanel dimensions
                        int width = Math.Max(HostPanel.Width, 1);
                        int height = Math.Max(HostPanel.Height, 1);

                        ResizeViewer(viewer.NativeHandle, width, height);

                        // ✅ reset camera to +Z, no twist, fit all
                        OCCBridge.ViewHelper.ResetView(viewer.ViewPtr);

                        SetShaded(viewer.NativeHandle);
                    });
                }
            }
            finally
            {
                await Application.Current.Dispatcher.InvokeAsync(() =>
                {
                    loadingOverlay.Visible = false;
                    ShapeDrawer.ResetView(viewer.NativeHandle);
                });
            }
        }
    }

}

```

---

# EntityDrawerhelper.cs
```csharp
using OCCBridge;
using System.IO;
using static Fw.StaticMenu.DynamicMenuItem.Helpers.DxfHelper;
namespace Fw.Helpers
{
    public static class EntityDrawerHelper
    {
        public static readonly Dictionary<int, object> _dxfShapeDict = new();
        public static int _nextShapeId = 1; // incremental unique ID for each shape

        private const int BatchSize = 5000;

        public static IEnumerable<(string code, string value)> EnumerateDxfPairs(TextReader sr)
        {
            string? code;
            while ((code = sr.ReadLine()) != null)
            {
                string? value = sr.ReadLine();
                if (value == null)
                    yield break;

                yield return (code.Trim(), value.Trim());
            }
        }
        public static List<(string code, string value)> ReadDxfPairs(string path)
        {
            var pairs = new List<(string code, string value)>(8192);
            using var sr = new StreamReader(path);
            string? code;
            while ((code = sr.ReadLine()) != null)
            {
                string? value = sr.ReadLine();
                if (value == null) break;
                pairs.Add((code.Trim(), value.Trim()));
            }
            return pairs;
        }
        public static IEnumerator<(string Code, string Value)> PushBack(
        IEnumerator<(string Code, string Value)> enumerator,
        (string Code, string Value) current)
        {
            // Create a new enumerator with the "pushed back" item
            IEnumerable<(string, string)> Inner()
            {
                yield return current;
                while (enumerator.MoveNext())
                    yield return enumerator.Current;
            }
            return Inner().GetEnumerator();
        }

        // A method to handle batching and drawing
        public static async Task DrawEntitiesBatch<T>(List<T> entitiesList, Func<List<T>, Task> drawBatchFunc)
        {
            var batch = new List<T>(BatchSize);

            foreach (var entity in entitiesList)
            {
                batch.Add(entity);
                if (batch.Count >= BatchSize)
                {
                    await drawBatchFunc(batch);  // Call drawing method
                    batch.Clear();  // Clear the batch
                    await Task.Yield();  // Yield for UI update
                }
            }

            // Handle any remaining items
            if (batch.Count > 0)
            {
                await drawBatchFunc(batch);
            }
        }
        // ----- Color mapper -----
        public static (byte r, byte g, byte b) AcadColorToRgb(int index)
        {
            return index switch
            {
                1 => (255, 0, 0),
                2 => (255, 255, 0),
                3 => (0, 255, 0),
                4 => (0, 255, 255),
                5 => (0, 0, 255),
                6 => (255, 0, 255),
                7 => (128, 128, 128),
                _ => (128, 128, 128)
            };
        }
        public static unsafe async Task Spline(ViewerHandle viewer,List<(double x, double y, double z)> controlPoints,int color,int degree,List<double> rawKnots = null,List<int> rawMultiplicities = null)
        {
            if (viewer?.ContextPtr == IntPtr.Zero || controlPoints == null || controlPoints.Count < 2)
                return;

            int numPoints = controlPoints.Count;
            //Console.WriteLine($"Number of control points: {numPoints}");

            if (degree < 1 || degree >= numPoints)
            {
                Console.WriteLine($"Invalid spline degree {degree} for {numPoints} control points.");
                return;
            }

            // Convert to arrays
            double[] xArr = controlPoints.Select(p => p.x).ToArray();
            double[] yArr = controlPoints.Select(p => p.y).ToArray();
            double[] zArr = controlPoints.Select(p => p.z).ToArray();


            // Debugging: Print out control points
            /*
            Console.WriteLine("Control Points:");
            foreach (var p in controlPoints)
            {
                Console.WriteLine($"({p.x}, {p.y}, {p.z})");
            }
            */

            var rgb = AcadColorToRgb(color);
            int[] rArr = Enumerable.Repeat((int)rgb.r, numPoints).ToArray();
            int[] gArr = Enumerable.Repeat((int)rgb.g, numPoints).ToArray();
            int[] bArr = Enumerable.Repeat((int)rgb.b, numPoints).ToArray();
            double[] transparencyArr = new double[numPoints]; // All 0.0 = opaque

            // Handle knots and multiplicities
            double[] knotArr;
            int[] multArr;

            if (rawKnots != null && rawMultiplicities != null &&
                rawKnots.Count == rawMultiplicities.Count &&
                rawKnots.Count > 0)
            {
                (knotArr, multArr) = SanitizeKnotMultiplicity(rawKnots, rawMultiplicities, degree);
            }
            else
            {
                (knotArr, multArr) = GenerateUniformClampedKnots(numPoints, degree);
            }

            int numKnots = knotArr.Length;

            //Console.WriteLine("Knots: " + string.Join(", ", knotArr));
            //Console.WriteLine("Multiplicities: " + string.Join(", ", multArr));

            // Pin arrays and get pointers
            fixed (double* xPtr = xArr)
            fixed (double* yPtr = yArr)
            fixed (double* zPtr = zArr)
            fixed (int* rPtr = rArr)
            fixed (int* gPtr = gArr)
            fixed (int* bPtr = bArr)
            fixed (double* transparencyPtr = transparencyArr)
            fixed (double* knotPtr = knotArr)
            fixed (int* multPtr = multArr)
            {
                var ids = SplineDrawer.DrawSplineWithKnotsBatch(
                    viewer.ContextPtr,
                    xPtr, yPtr, zPtr,
                    rPtr, gPtr, bPtr,
                    transparencyPtr,
                    degree,
                    knotPtr,
                    multPtr,
                    numPoints,
                    numKnots);

                for (int i = 0; i < ids.Length; i++)
                {
                    _dxfShapeDict[ids[i]] = new { Type = "Spline", Index = i };
                }
            }
        }
        /// <summary>Generate a safe uniform clamped knot vector + multiplicities.</summary>
        public static (double[] knots, int[] multiplicities) GenerateUniformClampedKnots(int numPoints, int degree)
        {
            // Total number of knots should be numPoints + degree + 1
            int numKnots = numPoints + degree + 1;
            // Number of internal knots should be numKnots - 2 * (degree + 1)
            int internalKnotsCount = numKnots - 2 * (degree + 1);

            // Log the input values and total knots
            //Console.WriteLine($"Generating knots for numPoints: {numPoints}, degree: {degree}");
            //Console.WriteLine($"Total Knots Expected: {numKnots}, Internal Knots Count: {internalKnotsCount}");

            // Lists to store knots and multiplicities
            List<double> knots = new List<double>();
            List<int> multiplicities = new List<int>();

            // Add the start knot (0.0) with multiplicity degree + 1
            knots.Add(0.0);
            multiplicities.Add(degree + 1);

            // Add internal knots (uniformly spaced between 0 and 1)
            if (internalKnotsCount > 0)
            {
                double step = 1.0 / (internalKnotsCount + 1);
                for (int i = 1; i <= internalKnotsCount; i++)
                {
                    knots.Add(i * step);  // Evenly distribute internal knots
                    multiplicities.Add(1); // Internal knots always have multiplicity 1
                }
            }

            // Add the end knot (1.0) with multiplicity degree + 1
            knots.Add(1.0);
            multiplicities.Add(degree + 1);

            // Log the generated knots and multiplicities
            //Console.WriteLine($"Generated Knots: {string.Join(", ", knots)}");
            //Console.WriteLine($"Generated Multiplicities: {string.Join(", ", multiplicities)}");

            // Verify that the number of knots matches the expected count
            //Console.WriteLine($"Final Knots Count: {knots.Count} (Expected: {numKnots})");

            // Return the final result
            return (knots.ToArray(), multiplicities.ToArray());
        }
        /// <summary>Sanitize provided knots and multiplicities: ensure spacing, enforce monotonicity, clamp mults.</summary>
        private static (double[] knots, int[] mults) SanitizeKnotMultiplicity(List<double> rawKnots, List<int> rawMults, int degree)
        {
            double epsilon = 1e-7;

            List<double> uniq = new List<double>();
            List<int> mults = new List<int>();

            // Merge duplicate knots and their multiplicities
            for (int i = 0; i < rawKnots.Count; i++)
            {
                double kv = rawKnots[i];
                int mv = rawMults[i];

                if (uniq.Count == 0)
                {
                    uniq.Add(kv);
                    mults.Add(mv);
                }
                else
                {
                    double last = uniq[^1];
                    if (kv <= last + epsilon)
                    {
                        // Merge multiplicity for duplicate or too close knots
                        mults[^1] += mv;
                    }
                    else
                    {
                        uniq.Add(kv);
                        mults.Add(mv);
                    }
                }
            }

            // Enforce multiplicity <= degree for interior knots
            for (int i = 1; i + 1 < mults.Count; i++)
            {
                if (mults[i] > degree)
                    mults[i] = degree;
            }

            // First/last multiplicity should be degree + 1 for clamped knots
            mults[0] = Math.Max(mults[0], degree + 1);
            mults[^1] = Math.Max(mults[^1], degree + 1);

            //Console.WriteLine("Sanitized Knots: " + string.Join(", ", uniq));
            //Console.WriteLine("Sanitized Multiplicities: " + string.Join(", ", mults));

            return (uniq.ToArray(), mults.ToArray());
        }
        public static async Task Polyline(ViewerHandle viewer, List<(double x, double y, double z, int color)> polylineVertices, bool isClosed)
        {
            if (polylineVertices == null || polylineVertices.Count < 2 || viewer?.ContextPtr == IntPtr.Zero) return;

            int n = polylineVertices.Count;

            double[] xArr = polylineVertices.Select(p => p.x).ToArray();
            double[] yArr = polylineVertices.Select(p => p.y).ToArray();
            double[] zArr = polylineVertices.Select(p => p.z).ToArray();

            int[] rArr = polylineVertices.Select(p => (int)AcadColorToRgb(p.color).r).ToArray();
            int[] gArr = polylineVertices.Select(p => (int)AcadColorToRgb(p.color).g).ToArray();
            int[] bArr = polylineVertices.Select(p => (int)AcadColorToRgb(p.color).b).ToArray();

            double[] transparencyArr = new double[n]; // all 0 (opaque)
            bool[] closedArr = new bool[n];           // same value for all vertices
            for (int i = 0; i < n; i++) closedArr[i] = isClosed;

            var ids = PolylineDrawer.DrawPolylineBatch(
                viewer.ContextPtr,
                xArr, yArr, zArr,
                rArr, gArr, bArr,
                transparencyArr,
                closedArr);

            for (int i = 0; i < ids.Length; i++)
                _dxfShapeDict[ids[i]] = new { Type = "Polyline", Data = polylineVertices[i] };
        }
		public static async Task LwPolyline(ViewerHandle viewer,List<(double x, double y, double z, double bulge, int color)> lwpolyVertices,bool isClosed)
		{
			if (lwpolyVertices == null || lwpolyVertices.Count < 2 || viewer?.ContextPtr == IntPtr.Zero)
				return;

			int n = lwpolyVertices.Count;

			// Extract coordinates
			double[] xArr = lwpolyVertices.Select(p => p.x).ToArray();
			double[] yArr = lwpolyVertices.Select(p => p.y).ToArray();
			double[] zArr = lwpolyVertices.Select(p => p.z).ToArray();
			double[] bulgeArr = lwpolyVertices.Select(p => p.bulge).ToArray();

			// Convert colors
			int[] rArr = lwpolyVertices.Select(p => (int)AcadColorToRgb(p.color).r).ToArray();
			int[] gArr = lwpolyVertices.Select(p => (int)AcadColorToRgb(p.color).g).ToArray();
			int[] bArr = lwpolyVertices.Select(p => (int)AcadColorToRgb(p.color).b).ToArray();

			// Transparency (opaque) and closed flags
			double[] transparencyArr = new double[n]; // all 0
			bool[] closedArr = new bool[n];
			for (int i = 0; i < n; i++) closedArr[i] = isClosed;

			// Call the drawing batch method
			var ids = LwPolylineDrawer.DrawLwPolylineBatch(
				viewer.ContextPtr,
				xArr, yArr, zArr,
				bulgeArr,
				rArr, gArr, bArr,
				transparencyArr,
				closedArr);

			// Store in shape dictionary
			for (int i = 0; i < ids.Length; i++)
				_dxfShapeDict[ids[i]] = new { Type = "LwPolyline", Data = lwpolyVertices[i] };
		}
		public static async Task Vertex(ViewerHandle viewer, List<(double x, double y, double z1, double z2, double z3, double z4, int color)> batch)
        {
            if (batch == null || batch.Count == 0 || viewer?.ContextPtr == IntPtr.Zero) return;

            int n = batch.Count;

            // Prepare the arrays for coordinates (all z-coordinates are assumed to be 0 for 2D points)
            double[] xArr = batch.Select(b => b.x).ToArray();
            double[] yArr = batch.Select(b => b.y).ToArray();
            double[] zArr = new double[n];  // Z is assumed to be 0 for 2D points

            // Colors
            int[] rArr = batch.Select(b => (int)AcadColorToRgb(b.color).r).ToArray();
            int[] gArr = batch.Select(b => (int)AcadColorToRgb(b.color).g).ToArray();
            int[] bArr = batch.Select(b => (int)AcadColorToRgb(b.color).b).ToArray();

            // Transparency
            double[] tArr = new double[n]; // Default transparency (0 = fully opaque)

            // Call the method that interfaces with OpenCASCADE to draw the points
            var ids = VertexDrawer.DrawVertexBatch(
                viewer.ContextPtr,
                xArr, yArr, zArr,  // Coordinates
                rArr, gArr, bArr,   // Colors
                tArr);              // Transparency

            // Store the IDs of the drawn entities in the dictionary (optional)
            for (int i = 0; i < ids.Length; i++)
                _dxfShapeDict[ids[i]] = new { Type = "Vertex", Data = batch[i] };
        }
        public static async Task Text(ViewerHandle viewer, List<(double x, double y, string value, double height, double rotation, int color)> textsListRaw)
        {
            int n = textsListRaw.Count;

            // Prepare arrays
            double[] x = textsListRaw.Select(t => t.x).ToArray();
            double[] y = textsListRaw.Select(t => t.y).ToArray();
            double[] z = new double[n]; // 2D DXF, Z = 0
            string[] textVals = textsListRaw.Select(t => t.value ?? "").ToArray();
            double[] heights = textsListRaw.Select(t => t.height).ToArray();
            double[] rotations = textsListRaw.Select(t => t.rotation).ToArray();
            double[] widthFactors = Enumerable.Repeat(1.0, n).ToArray();  // Default width factor = 1.0

            // Prepare RGB colors
            var rgbList = textsListRaw.Select(t => AcadColorToRgb(t.color)).ToArray();
            int[] r = rgbList.Select(c => (int)c.r).ToArray();
            int[] g = rgbList.Select(c => (int)c.g).ToArray();
            int[] b = rgbList.Select(c => (int)c.b).ToArray();

            // Transparency (opaque)
            double[] transparency = new double[n];

            // Call the method to draw texts
            TextDrawer.DrawTextBatch(
                viewer.NativeHandle,
                x, y, z,
                textVals,
                heights,
                rotations,
                widthFactors,
                r, g, b,
                transparency,
                1.0 // scene scale
            );
        }
        public static async Task ByBlock(ViewerHandle viewer, List<(double x1, double y1, double z1, double x2, double y2, double z2, int color)> batch)
        {
            if (batch == null || batch.Count == 0 || viewer?.ContextPtr == IntPtr.Zero) return;

            int n = batch.Count;

            // Prepare the arrays for coordinates
            double[] x1Arr = batch.Select(b => b.x1).ToArray();
            double[] y1Arr = batch.Select(b => b.y1).ToArray();
            double[] z1Arr = new double[n];  // Z is assumed to be 0 by default

            double[] x2Arr = batch.Select(b => b.x2).ToArray();
            double[] y2Arr = batch.Select(b => b.y2).ToArray();
            double[] z2Arr = new double[n];

            // Colors
            int[] rArr = batch.Select(b => (int)AcadColorToRgb(b.color).r).ToArray();
            int[] gArr = batch.Select(b => (int)AcadColorToRgb(b.color).g).ToArray();
            int[] bArr = batch.Select(b => (int)AcadColorToRgb(b.color).b).ToArray();

            // Transparency
            double[] tArr = new double[n]; // Default transparency (0 = fully opaque)

            // Call the method that interfaces with OpenCASCADE
            var ids = ByblockDrawer.DrawByblockBatch(
                viewer.ContextPtr,
                x1Arr, y1Arr, z1Arr,
                x2Arr, y2Arr, z2Arr,
                rArr, gArr, bArr,
                tArr);

            // Store the IDs of the drawn entities in the dictionary
            for (int i = 0; i < ids.Length; i++)
                _dxfShapeDict[ids[i]] = new { Type = "ByBlock", Data = batch[i] };
        }
        public static async Task Solid(ViewerHandle viewer, List<(double x1, double y1, double x2, double y2, double x3, double y3, double x4, double y4, int color)> batch)
        {
            if (batch == null || batch.Count == 0 || viewer?.ContextPtr == IntPtr.Zero) return;

            int n = batch.Count;
            double[] x1Arr = batch.Select(s => s.x1).ToArray();
            double[] y1Arr = batch.Select(s => s.y1).ToArray();
            double[] z1Arr = new double[n];

            double[] x2Arr = batch.Select(s => s.x2).ToArray();
            double[] y2Arr = batch.Select(s => s.y2).ToArray();
            double[] z2Arr = new double[n];

            double[] x3Arr = batch.Select(s => s.x3).ToArray();
            double[] y3Arr = batch.Select(s => s.y3).ToArray();
            double[] z3Arr = new double[n];

            double[] x4Arr = batch.Select(s => s.x4).ToArray();
            double[] y4Arr = batch.Select(s => s.y4).ToArray();
            double[] z4Arr = new double[n];

            int[] rArr = batch.Select(s => (int)AcadColorToRgb(s.color).r).ToArray();
            int[] gArr = batch.Select(s => (int)AcadColorToRgb(s.color).g).ToArray();
            int[] bArr = batch.Select(s => (int)AcadColorToRgb(s.color).b).ToArray();
            double[] tArr = new double[n];

            var ids = SolidDrawer.DrawSolidBatch(
                viewer.ContextPtr,
                x1Arr, y1Arr, z1Arr,
                x2Arr, y2Arr, z2Arr,
                x3Arr, y3Arr, z3Arr,
                x4Arr, y4Arr, z4Arr,
                rArr, gArr, bArr,
                tArr);

            for (int i = 0; i < ids.Length; i++)
                _dxfShapeDict[ids[i]] = new { Type = "Solid", Data = batch[i] };
        }
        public static async Task Arc(ViewerHandle viewer, List<(double cx, double cy, double r, double startAngle, double endAngle, int color, string lineType)> batch)
        {
            if (batch == null || batch.Count == 0 || viewer?.ContextPtr == IntPtr.Zero)
                return;

            int n = batch.Count;
            double[] xArr = batch.Select(a => a.cx).ToArray();
            double[] yArr = batch.Select(a => a.cy).ToArray();
            double[] zArr = new double[n];
            double[] rArr = batch.Select(a => a.r).ToArray();
            double[] startArr = batch.Select(a => a.startAngle).ToArray();
            double[] endArr = batch.Select(a => a.endAngle).ToArray();
            int[] cR = batch.Select(a => (int)AcadColorToRgb(a.color).r).ToArray();
            int[] cG = batch.Select(a => (int)AcadColorToRgb(a.color).g).ToArray();
            int[] cB = batch.Select(a => (int)AcadColorToRgb(a.color).b).ToArray();
            double[] tArr = new double[n];
            string[] lineTypeArr = batch.Select(a => a.lineType ?? "CONTINUOUS").ToArray();

            var ids = ArcDrawer.DrawArcBatch(
                viewer.ContextPtr,
                xArr, yArr, zArr,
                rArr,
                startArr, endArr,
                lineTypeArr,
                cR, cG, cB,
                tArr);

            for (int i = 0; i < ids.Length; i++)
                _dxfShapeDict[ids[i]] = new { Type = "Arc", Data = batch[i] };
        }
        public static async Task Point(ViewerHandle viewer, List<(double x, double y, int color)> batch)
        {
            if (batch == null || batch.Count == 0 || viewer?.ContextPtr == IntPtr.Zero)
                return;

            int n = batch.Count;
            double[] xArr = batch.Select(p => p.x).ToArray();
            double[] yArr = batch.Select(p => p.y).ToArray();
            double[] zArr = new double[n]; // 2D, so Z=0

            var rgb = batch.Select(p => AcadColorToRgb(p.color)).ToArray();
            int[] rArr = rgb.Select(c => (int)c.r).ToArray();
            int[] gArr = rgb.Select(c => (int)c.g).ToArray();
            int[] bArr = rgb.Select(c => (int)c.b).ToArray();
            double[] tArr = new double[n]; // no transparency

            var ids = PointDrawer.DrawPointBatch(
                viewer.ContextPtr,
                xArr, yArr, zArr,
                rArr, gArr, bArr,
                tArr);

            for (int i = 0; i < ids.Length; i++)
                _dxfShapeDict[ids[i]] = new { Type = "Point", Data = batch[i] };
        }
        public static async Task Line(ViewerHandle viewer, List<(double x1, double y1, double x2, double y2, int color, string lineType)> batch)
        {
            if (batch == null || batch.Count == 0 || viewer?.ContextPtr == IntPtr.Zero)
                return;

            int n = batch.Count;
            double[] x1Arr = batch.Select(b => b.x1).ToArray();
            double[] y1Arr = batch.Select(b => b.y1).ToArray();
            double[] z1Arr = new double[n];
            double[] x2Arr = batch.Select(b => b.x2).ToArray();
            double[] y2Arr = batch.Select(b => b.y2).ToArray();
            double[] z2Arr = new double[n];
            int[] rArr = batch.Select(b => (int)AcadColorToRgb(b.color).r).ToArray();
            int[] gArr = batch.Select(b => (int)AcadColorToRgb(b.color).g).ToArray();
            int[] bArr = batch.Select(b => (int)AcadColorToRgb(b.color).b).ToArray();
            double[] tArr = new double[n];

            string[] lineTypeArr = batch.Select(b => b.lineType ?? "CONTINUOUS").ToArray();

            var ids = LineDrawer.DrawLineBatch(
                viewer.NativeHandle,
                x1Arr, y1Arr, z1Arr,
                x2Arr, y2Arr, z2Arr,
                lineTypeArr,
                rArr, gArr, bArr, tArr);
            for (int i = 0; i < ids.Length; i++)
                _dxfShapeDict[ids[i]] = new { Type = "Line", Data = batch[i] };

        }
        public static async Task Circle(ViewerHandle viewer, List<(double cx, double cy, double r, int color, string lineType)> batch)
        {
            if (batch == null || batch.Count == 0 || viewer?.ContextPtr == IntPtr.Zero)
                return;

            int n = batch.Count;
            double[] xArr = batch.Select(c => c.cx).ToArray();
            double[] yArr = batch.Select(c => c.cy).ToArray();
            double[] zArr = new double[n];
            double[] rArr = batch.Select(c => c.r).ToArray();
            int[] cR = batch.Select(c => (int)AcadColorToRgb(c.color).r).ToArray();
            int[] cG = batch.Select(c => (int)AcadColorToRgb(c.color).g).ToArray();
            int[] cB = batch.Select(c => (int)AcadColorToRgb(c.color).b).ToArray();
            double[] tArr = new double[n];

            string[] lineTypeArr = batch.Select(b => b.lineType ?? "CONTINUOUS").ToArray();

            var ids = CircleDrawer.DrawCircleBatch(
                viewer.ContextPtr,
                xArr, yArr, zArr,
                rArr,
                lineTypeArr,
                cR, cG, cB, tArr);
            for (int i = 0; i < ids.Length; i++)
                _dxfShapeDict[ids[i]] = new { Type = "Circle", Data = batch[i] };

        }
        public static async Task Ellipse(ViewerHandle viewer, List<(double cx, double cy, double semiMajor, double semiMinor, double rotationAngle, int color, string lineType)> batch)
        {
            if (batch == null || batch.Count == 0 || viewer?.ContextPtr == IntPtr.Zero)
                return;

            int n = batch.Count;
            double[] xArr = batch.Select(c => c.cx).ToArray();
            double[] yArr = batch.Select(c => c.cy).ToArray();
            double[] zArr = new double[n];  // Assuming 0 for z coordinate (planar ellipses)
            double[] semiMajorArr = batch.Select(c => c.semiMajor).ToArray();
            double[] semiMinorArr = batch.Select(c => c.semiMinor).ToArray();
            double[] rotationAngleArr = batch.Select(c => c.rotationAngle).ToArray();
            int[] cR = batch.Select(c => (int)AcadColorToRgb(c.color).r).ToArray();
            int[] cG = batch.Select(c => (int)AcadColorToRgb(c.color).g).ToArray();
            int[] cB = batch.Select(c => (int)AcadColorToRgb(c.color).b).ToArray();
            double[] tArr = new double[n];  // Assuming no transparency (can be adjusted if needed)

            string[] lineTypeArr = batch.Select(b => b.lineType ?? "CONTINUOUS").ToArray();

            var ids = EllipseDrawer.DrawEllipseBatch(
                viewer.ContextPtr,
                xArr, yArr, zArr,
                semiMajorArr, semiMinorArr, rotationAngleArr,
                lineTypeArr,
                cR, cG, cB, tArr);

            for (int i = 0; i < ids.Length; i++)
                _dxfShapeDict[ids[i]] = new { Type = "Ellipse", Data = batch[i] };
        }
		public static async Task Hatch(ViewerHandle viewer, List<List<(double x, double y)>> boundaryGroups, int color, string patternName, bool isSolid)
		{
			try
			{
				// ✅ Safety checks
				if (viewer == null || viewer.ContextPtr == IntPtr.Zero || viewer.ContextPtr == null)
				{
					Console.WriteLine("❌ Viewer or ContextPtr is null");
					return;
				}

				if (boundaryGroups == null || boundaryGroups.Count == 0)
				{
					Console.WriteLine("❌ Hatch requires at least one boundary");
					return;
				}

				// Filter valid boundaries (each boundary must have >=3 points)
				var validGroups = boundaryGroups
					.Select(g => g.Where(p => !double.IsNaN(p.x) && !double.IsNaN(p.y)).ToList())
					.Where(g => g.Count >= 3)
					.ToList();

				if (validGroups.Count == 0)
				{
					Console.WriteLine("❌ No valid boundaries for hatch");
					return;
				}

				// ✅ Prepare arrays for OCCT native call (outer + inner wires)
				var boundaryXArr = new double[1][][];
				var boundaryYArr = new double[1][][];
				var boundaryZArr = new double[1][][];

				// Single hatch entry (batch of 1)
				boundaryXArr[0] = validGroups.Select(g => g.Select(p => p.x).ToArray()).ToArray();
				boundaryYArr[0] = validGroups.Select(g => g.Select(p => p.y).ToArray()).ToArray();
				boundaryZArr[0] = validGroups.Select(g => new double[g.Count]).ToArray(); // planar Z = 0

				var rgb = AcadColorToRgb(color);
				int[] rArr = new int[1] { (int)rgb.r };
				int[] gArr = new int[1] { (int)rgb.g };
				int[] bArr = new int[1] { (int)rgb.b };

				double[] tArr = new double[1] { 0.0 }; // opaque
				string[] patternArr = new string[1] { patternName ?? "SOLID" };
				bool[] solidArr = new bool[1] { isSolid };

				// ✅ Call native OCCT batch
				var ids = HatchDrawer.DrawHatchBatch(
					viewer.NativeHandle,
					boundaryXArr,
					boundaryYArr,
					boundaryZArr,
					rArr, gArr, bArr,
					tArr,
					patternArr,
					solidArr
				);

				if (ids == null)
				{
					Console.WriteLine("❌ HatchDrawer returned null");
					return;
				}

				// ✅ Register hatch IDs
				for (int i = 0; i < ids.Length; i++)
				{
					if (!_dxfShapeDict.ContainsKey(ids[i]))
					{
						_dxfShapeDict[ids[i]] = new
						{
							Type = "Hatch",
							Data = new { boundaryGroups, color, patternName, isSolid }
						};
					}
				}

				Console.WriteLine($"✅ Hatch created successfully. Total: {ids.Length}");
			}
			catch (Exception ex)
			{
				Console.WriteLine($"❌ Exception in Hatch(): {ex}");
			}
		}
		private static (int r, int g, int b) ColorNameToRgb(string colorName)
        {
            switch (colorName?.ToLower())
            {
                case "red": return (255, 0, 0);
                case "green": return (0, 255, 0);
                case "blue": return (0, 0, 255);
                case "yellow": return (255, 255, 0);
                case "cyan": return (0, 255, 255);
                case "magenta": return (255, 0, 255);
                case "white": return (255, 255, 255);
                case "black": return (0, 0, 0);
                default: return (255, 255, 255); // default white
            }
        }
        public static async Task Dimension(ViewerHandle viewer, List<DimensionItem> batch)
        {
            if (batch == null || batch.Count == 0 || viewer?.ContextPtr == IntPtr.Zero)
                return;

            int n = batch.Count;

            double[] startXArr = batch.Select(d => d.StartX).ToArray();
            double[] startYArr = batch.Select(d => d.StartY).ToArray();
            double[] startZArr = batch.Select(d => d.StartZ).ToArray();

            double[] endXArr = batch.Select(d => d.EndX).ToArray();
            double[] endYArr = batch.Select(d => d.EndY).ToArray();
            double[] endZArr = batch.Select(d => d.EndZ).ToArray();

            double[] leaderXArr = batch.Select(d => d.LeaderX).ToArray();
            double[] leaderYArr = batch.Select(d => d.LeaderY).ToArray();
            double[] leaderZArr = new double[n]; // Z=0 for leader

            int[] cR = batch.Select(d => ColorNameToRgb(d.DimColor).r).ToArray();
            int[] cG = batch.Select(d => ColorNameToRgb(d.DimColor).g).ToArray();
            int[] cB = batch.Select(d => ColorNameToRgb(d.DimColor).b).ToArray();

            // 2️⃣ Hardcode color to blue
            //int[] cR = Enumerable.Repeat(0, n).ToArray();
            //int[] cG = Enumerable.Repeat(0, n).ToArray();
            //int[] cB = Enumerable.Repeat(255, n).ToArray();


            string[] textArr = batch.Select(d => d.Text ?? "").ToArray();
            string[] typeArr = batch.Select(d => d.Type ?? "Linear").ToArray();

            var ids = DimensionDrawer.DrawDimensionBatch(
                viewer.ContextPtr,
                startXArr, startYArr, startZArr,
                endXArr, endYArr, endZArr,
                leaderXArr, leaderYArr, leaderZArr,
                textArr,
                typeArr,
                typeArr,
                cR, cG, cB);

            for (int i = 0; i < ids.Length; i++)
                _dxfShapeDict[ids[i]] = new { Type = "Dimension", Data = batch[i] };
        }
    }
}

```

---

# LwPolylineDrawer.h
```cpp
#pragma once
#include <vcclr.h>
using namespace System;

namespace OCCBridge
{
    public ref class LwPolylineDrawer
    {
    public:
        // Function to draw a batch of POLYLINE entities (multiple polylines)
        static array<int>^ DrawLwPolylineBatch(
            IntPtr ctxPtr,
            array<double>^ x,
            array<double>^ y,
            array<double>^ z,
            array<double>^ bulge,
            array<int>^ r,
            array<int>^ g,
            array<int>^ b,
            array<double>^ transparency,
            array<bool>^ closed);
    };
}
```

# LwPolylineDrawer.cpp
```cpp
#include "pch.h"
#include "NativeViewerHandle.h"
#include "LwPolylineDrawer.h"
#include <AIS_InteractiveContext.hxx>
#include <V3d_Viewer.hxx>
#include <V3d_View.hxx>
#include <AIS_Shape.hxx>
#include <TopoDS_Edge.hxx>
#include <BRepBuilderAPI_MakeEdge.hxx>
#include <BRepBuilderAPI_MakePolygon.hxx>
#include <gp_Pnt.hxx>
#include <Quantity_Color.hxx>
#include <TopoDS_Compound.hxx>
#include <BRep_Builder.hxx>
#include <GC_MakeArcOfCircle.hxx>

using namespace OCCBridge;

array<int>^ LwPolylineDrawer::DrawLwPolylineBatch(
    IntPtr ctxPtr,
    array<double>^ x,
    array<double>^ y,
    array<double>^ z,
    array<double>^ bulge,
    array<int>^ r,
    array<int>^ g,
    array<int>^ b,
    array<double>^ transparency,
    array<bool>^ closed)
{
    if (ctxPtr == IntPtr::Zero) return gcnew array<int>(0);
    AIS_InteractiveContext* rawCtx = static_cast<AIS_InteractiveContext*>(ctxPtr.ToPointer());
    if (!rawCtx) return gcnew array<int>(0);
    if (x->Length < 2) return gcnew array<int>(0);

    Handle(AIS_InteractiveContext) ctx(rawCtx);

    try
    {
        BRep_Builder builder;
        TopoDS_Compound compound;
        builder.MakeCompound(compound);

        for (int i = 0; i < x->Length - 1; i++)
        {
            gp_Pnt p1(x[i], y[i], z[i]);
            gp_Pnt p2(x[i + 1], y[i + 1], z[i + 1]);

            // Handle bulge: if zero, straight edge; otherwise approximate arc
            if (bulge[i] == 0.0)
            {
                TopoDS_Edge edge = BRepBuilderAPI_MakeEdge(p1, p2);
                builder.Add(compound, edge);
            }
            else
            {
                // Approximate bulge as a circular arc segment
                Standard_Real bulgeValue = bulge[i];
                gp_Vec chordVec(p1, p2);
                Standard_Real chordLength = chordVec.Magnitude();

                // Compute sagitta for arc
                Standard_Real sagitta = bulgeValue * chordLength / 2.0;
                gp_Pnt mid((p1.X() + p2.X()) / 2.0, (p1.Y() + p2.Y()) / 2.0, (p1.Z() + p2.Z()) / 2.0);

                // Perpendicular vector in XY plane
                gp_Vec perpVec(-chordVec.Y(), chordVec.X(), 0);
                perpVec.Normalize();
                perpVec.Multiply(sagitta);

                gp_Pnt arcMid = mid.Translated(perpVec);

                Handle(Geom_TrimmedCurve) arc = GC_MakeArcOfCircle(p1, arcMid, p2);
                TopoDS_Edge edge = BRepBuilderAPI_MakeEdge(arc);
                builder.Add(compound, edge);
            }
        }

        // Close polyline if requested
        if (closed[0])
        {
            gp_Pnt pStart(x[0], y[0], z[0]);
            gp_Pnt pEnd(x[x->Length - 1], y[y->Length - 1], z[z->Length - 1]);
            TopoDS_Edge edge = BRepBuilderAPI_MakeEdge(pEnd, pStart);
            builder.Add(compound, edge);
        }

        Handle(AIS_Shape) aisShape = new AIS_Shape(compound);

        Quantity_Color col(r[0] / 255.0, g[0] / 255.0, b[0] / 255.0, Quantity_TOC_RGB);
        ctx->SetColor(aisShape, col, Standard_False);
        ctx->SetTransparency(aisShape, transparency[0], Standard_False);
        ctx->Display(aisShape, Standard_False);

        array<int>^ ids = gcnew array<int>(1);
        ids[0] = (int)aisShape.get();

        ctx->UpdateCurrentViewer();
        return ids;
    }
    catch (...)
    {
        return gcnew array<int>(0);
    }
}

```

# Sample_lwPolyline.dxf
```dxf

```