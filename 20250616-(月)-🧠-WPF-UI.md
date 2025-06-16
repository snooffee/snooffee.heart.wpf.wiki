## ✅ **1. WPF UI/UX Refinement – CAD App Foundation**

### A. **Command Structure (MVVM Recommended)**

* Use **MVVM pattern** with **RelayCommand** or **DelegateCommand**
* Commands can be bound to:

  * **Toolbars**
  * **Ribbon** (via [Fluent.Ribbon](https://github.com/fluentribbon/Fluent.Ribbon))
  * **Context Menus**

#### ✅ Example:

```xaml
<Button Command="{Binding DrawLineCommand}" Content="Line" />
<Button Command="{Binding MoveCommand}" Content="Move" />
```

```csharp
public ICommand DrawLineCommand => new RelayCommand(DrawLine);
private void DrawLine() { /* Start line drawing logic */ }
```

---

### B. **Toolbar or Ribbon Example**

```xml
<!-- Fluent.Ribbon Example -->
<fluent:Ribbon>
  <fluent:RibbonTabItem Header="Home">
    <fluent:RibbonGroupBox Header="Draw">
      <fluent:Button Text="Line" Command="{Binding DrawLineCommand}" />
      <fluent:Button Text="Rectangle" Command="{Binding DrawRectangleCommand}" />
    </fluent:RibbonGroupBox>
  </fluent:RibbonTabItem>
</fluent:Ribbon>
```

---

## ✅ **2. Feature Parity: Basic CAD Operations**

| Feature    | Implementation                                                     |
| ---------- | ------------------------------------------------------------------ |
| **Draw**   | Mouse click → Capture start, drag → draw preview, click → finalize |
| **Select** | Hit testing / object picking with mouse                            |
| **Move**   | Select + drag → update geometry                                    |
| **Copy**   | Select → Ctrl+C → Ctrl+V or right-click menu                       |
| **Rotate** | UI with input or interactive handles                               |

**Example: Basic Drawing Line Preview**

```csharp
private Point? _startPoint = null;

private void OnMouseDown(object sender, MouseButtonEventArgs e)
{
    _startPoint = e.GetPosition(CanvasElement);
}

private void OnMouseMove(object sender, MouseEventArgs e)
{
    if (_startPoint != null)
    {
        var current = e.GetPosition(CanvasElement);
        // Draw preview line from _startPoint to current
    }
}
```

---

## ✅ **3. Constraints Example**

Constraints can be modeled as **rules** on drawn objects:

```csharp
public enum ConstraintType { Fixed, Horizontal, Vertical, Parallel, Perpendicular }

public class Constraint
{
    public ConstraintType Type { get; set; }
    public Shape TargetShape { get; set; }
}
```

You’ll need **solvers** later for applying these constraints (e.g., constraint graphs, libraries like KiCad’s SolveSpace concept).

---

## ✅ **4. Layers & Object Properties**

**Layers:**

* ObservableCollection of Layer objects

```csharp
public class Layer { public string Name { get; set; } public bool IsVisible { get; set; } }
```

Bind layer visibility to shape rendering.

**Object Properties UI:**

```xaml
<TextBox Text="{Binding SelectedShape.Color}" />
```

Or advanced → use **PropertyGrid** control via NuGet (Extended.Wpf.Toolkit)

---

## ✅ **5. View Manipulation: Zoom, Pan, Rotate**

* Use a **Canvas** wrapped in a **ScrollViewer** or **Viewport3D**
* Apply **ScaleTransform** for zoom, **TranslateTransform** for pan

#### Example:

```xml
<Canvas x:Name="DrawingCanvas">
  <Canvas.RenderTransform>
    <TransformGroup>
      <ScaleTransform x:Name="CanvasScale" />
      <TranslateTransform x:Name="CanvasTranslate" />
    </TransformGroup>
  </Canvas.RenderTransform>
</Canvas>
```

Zoom with MouseWheel, Pan with MouseDrag

---

## ✅ **6. Keyboard Shortcuts**

```xaml
<Window.InputBindings>
  <KeyBinding Key="Z" Modifiers="Control" Command="{Binding UndoCommand}" />
</Window.InputBindings>
```

---

## ✅ **7. Undo/Redo Manager**

* **Command pattern** or use libraries like **UndoFramework**
* Create `IUndoableCommand` for each operation (Draw, Move, Delete)

```csharp
interface IUndoableCommand
{
    void Execute();
    void Undo();
}
```

Push commands to a **Stack<IUndoableCommand> UndoStack**

---

## ✅ **8. Drawing Workspace**

### 2D: Use **Canvas**

```xml
<Canvas Background="White" MouseDown="Canvas_MouseDown" />
```

### 3D: Use **Viewport3D** (built-in) or Helix Toolkit for easier WPF 3D.

---

## ✅ **9. Snap/Grid Systems**

* Render grid lines → fixed interval based on zoom scale
* **Snap to grid** by adjusting point clicks:

```csharp
double SnapTo(double value, double gridSize) => Math.Round(value / gridSize) * gridSize;
```

---

## ✅ **10. Drawing Aids (Orthogonal Lock, Midpoint Snap)**

* **Orthogonal Lock**: hold `Shift` → snap to horizontal/vertical directions

```csharp
if (isShiftHeld)
{
    if (Math.Abs(delta.X) > Math.Abs(delta.Y))
        delta.Y = 0;
    else
        delta.X = 0;
}
```

* **Midpoint Snap**: Calculate midpoint between two vertices, snap cursor to that position when near.

---

## ✅ **Example Directory Structure**

```
/Views
  MainWindow.xaml
/Models
  ShapeModel.cs
  Constraint.cs
/ViewModels
  MainViewModel.cs
/Commands
  DrawCommand.cs
  MoveCommand.cs
```

---

## ✅ **Tooling Suggestions**

* **Fluent.Ribbon** for Ribbon UI
* **Extended.Wpf.Toolkit** for PropertyGrid
* **HelixToolkit.Wpf** for 3D later (optional, for smoother experience)

---

