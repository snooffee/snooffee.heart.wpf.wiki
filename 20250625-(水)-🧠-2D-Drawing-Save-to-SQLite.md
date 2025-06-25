
```csharp
using Fw.Data;
using Fw.Models;
using Microsoft.Data.Sqlite;
using System.Globalization;
using System.IO;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Input;
using System.Windows.Media;
using System.Windows.Shapes;
using Brushes = System.Windows.Media.Brushes;
using KeyEventArgs = System.Windows.Input.KeyEventArgs;
using MouseEventArgs = System.Windows.Input.MouseEventArgs;
using Path = System.IO.Path;
using Point = System.Windows.Point;
using Rectangle = System.Windows.Shapes.Rectangle;
using UserControl = System.Windows.Controls.UserControl;

namespace Fw.Workspace.ShapeDisplay.Views
{
    public partial class Display2DUntitledView : UserControl
    {
        private Point _startPoint;
        private Shape _rubberBandShape = null;
        private bool _isDrawing = false;
        private bool _straightMode = false;

        private const double GridSize = 20;
        private Ellipse _snapIndicator;
        private Line _trackingLineX;
        private Line _trackingLineY;

        private readonly List<Point> _snapTargets = new();

        // Mode: "Line", "Rect", "Circle"
        private string _currentMode = "Line";

        public Display2DUntitledView()
        {
            InitializeComponent();
            Loaded += (s, e) =>
            {
                DrawingCanvas.Focusable = true;
                AddSnapIndicator();
                AddTrackingLines();
            };
            KeyDown += DrawingCanvas_KeyDown;
            KeyUp += DrawingCanvas_KeyUp;
        }

        private void AddSnapIndicator()
        {
            _snapIndicator = new Ellipse
            {
                Width = 6,
                Height = 6,
                Stroke = Brushes.Red,
                StrokeThickness = 1,
                Fill = Brushes.Transparent,
                Visibility = Visibility.Collapsed
            };
            DrawingCanvas.Children.Add(_snapIndicator);
        }

        private void AddTrackingLines()
        {
            _trackingLineX = new Line
            {
                Stroke = Brushes.Gray,
                StrokeThickness = 0.5,
                StrokeDashArray = new DoubleCollection { 4, 2 },
                Visibility = Visibility.Collapsed
            };
            _trackingLineY = new Line
            {
                Stroke = Brushes.Gray,
                StrokeThickness = 0.5,
                StrokeDashArray = new DoubleCollection { 4, 2 },
                Visibility = Visibility.Collapsed
            };
            DrawingCanvas.Children.Add(_trackingLineX);
            DrawingCanvas.Children.Add(_trackingLineY);
        }

        private Point SnapToGrid(Point point)
        {
            double x = Math.Round(point.X / GridSize) * GridSize;
            double y = Math.Round(point.Y / GridSize) * GridSize;
            return new Point(x, y);
        }

        private void UpdateSnapIndicator(Point snappedPoint)
        {
            Canvas.SetLeft(_snapIndicator, snappedPoint.X - _snapIndicator.Width / 2);
            Canvas.SetTop(_snapIndicator, snappedPoint.Y - _snapIndicator.Height / 2);
            _snapIndicator.Visibility = Visibility.Visible;
        }

        private void UpdateTrackingLines(Point snappedPoint)
        {
            _trackingLineX.X1 = 0;
            _trackingLineX.X2 = DrawingCanvas.ActualWidth;
            _trackingLineX.Y1 = snappedPoint.Y;
            _trackingLineX.Y2 = snappedPoint.Y;

            _trackingLineY.Y1 = 0;
            _trackingLineY.Y2 = DrawingCanvas.ActualHeight;
            _trackingLineY.X1 = snappedPoint.X;
            _trackingLineY.X2 = snappedPoint.X;

            _trackingLineX.Visibility = Visibility.Visible;
            _trackingLineY.Visibility = Visibility.Visible;
        }

        private void DrawingCanvas_MouseLeftButtonDown(object sender, MouseButtonEventArgs e)
        {
            Point mousePoint = e.GetPosition(DrawingCanvas);
            Point snappedPoint = SnapToGrid(mousePoint);

            if (!_isDrawing)
            {
                _startPoint = snappedPoint;
                _isDrawing = true;

                switch (_currentMode)
                {
                    case "Line":
                        _rubberBandShape = new Line
                        {
                            Stroke = Brushes.Blue,
                            StrokeThickness = 1,
                            StrokeDashArray = new DoubleCollection { 2, 2 },
                            X1 = _startPoint.X,
                            Y1 = _startPoint.Y,
                            X2 = _startPoint.X,
                            Y2 = _startPoint.Y
                        };
                        break;

                    case "Rect":
                        _rubberBandShape = new Rectangle
                        {
                            Stroke = Brushes.Blue,
                            StrokeThickness = 1,
                            StrokeDashArray = new DoubleCollection { 2, 2 }
                        };
                        break;

                    case "Circle":
                        _rubberBandShape = new Ellipse
                        {
                            Stroke = Brushes.Blue,
                            StrokeThickness = 1,
                            StrokeDashArray = new DoubleCollection { 2, 2 }
                        };
                        break;
                }

                if (_rubberBandShape != null)
                {
                    DrawingCanvas.Children.Add(_rubberBandShape);
                }

                DrawingCanvas.Focus();
            }
            else
            {
                Point endPoint = snappedPoint;

                if (_straightMode && _currentMode == "Line")
                {
                    double dx = endPoint.X - _startPoint.X;
                    double dy = endPoint.Y - _startPoint.Y;
                    if (Math.Abs(dx) > Math.Abs(dy))
                        endPoint.Y = _startPoint.Y;
                    else
                        endPoint.X = _startPoint.X;
                }

                Shape finalShape = null;

                if (_currentMode == "Line")
                {
                    finalShape = new Line
                    {
                        Stroke = Brushes.Black,
                        StrokeThickness = 2,
                        X1 = _startPoint.X,
                        Y1 = _startPoint.Y,
                        X2 = endPoint.X,
                        Y2 = endPoint.Y
                    };
                }
                else if (_currentMode == "Rect")
                {
                    finalShape = new Rectangle
                    {
                        Stroke = Brushes.Black,
                        StrokeThickness = 2,
                        Width = Math.Abs(endPoint.X - _startPoint.X),
                        Height = Math.Abs(endPoint.Y - _startPoint.Y)
                    };
                    Canvas.SetLeft(finalShape, Math.Min(endPoint.X, _startPoint.X));
                    Canvas.SetTop(finalShape, Math.Min(endPoint.Y, _startPoint.Y));
                }
                else if (_currentMode == "Circle")
                {
                    double radius = Math.Sqrt(Math.Pow(endPoint.X - _startPoint.X, 2) + Math.Pow(endPoint.Y - _startPoint.Y, 2));
                    finalShape = new Ellipse
                    {
                        Stroke = Brushes.Black,
                        StrokeThickness = 2,
                        Width = radius * 2,
                        Height = radius * 2
                    };
                    Canvas.SetLeft(finalShape, _startPoint.X - radius);
                    Canvas.SetTop(finalShape, _startPoint.Y - radius);
                }

                DrawingCanvas.Children.Add(finalShape);
                SaveShapeToDatabase(_startPoint, endPoint, _currentMode);
                _snapTargets.Add(endPoint);

                _startPoint = endPoint;

                if (_rubberBandShape is Line rubberLine)
                {
                    rubberLine.X1 = endPoint.X;
                    rubberLine.Y1 = endPoint.Y;
                    rubberLine.X2 = endPoint.X;
                    rubberLine.Y2 = endPoint.Y;
                }
                else
                {
                    DrawingCanvas.Children.Remove(_rubberBandShape);
                    _isDrawing = false;
                }
            }
        }

        private void DrawingCanvas_MouseMove(object sender, MouseEventArgs e)
        {
            if (!_isDrawing) return;

            Point mousePoint = e.GetPosition(DrawingCanvas);
            Point snappedPoint = SnapToGrid(mousePoint);

            UpdateSnapIndicator(snappedPoint);
            UpdateTrackingLines(snappedPoint);

            if (_rubberBandShape is Line line)
            {
                if (_straightMode)
                {
                    double dx = snappedPoint.X - _startPoint.X;
                    double dy = snappedPoint.Y - _startPoint.Y;
                    if (Math.Abs(dx) > Math.Abs(dy))
                        snappedPoint.Y = _startPoint.Y;
                    else
                        snappedPoint.X = _startPoint.X;
                }

                line.X2 = snappedPoint.X;
                line.Y2 = snappedPoint.Y;
            }
            else if (_rubberBandShape is Rectangle rect)
            {
                double width = Math.Abs(snappedPoint.X - _startPoint.X);
                double height = Math.Abs(snappedPoint.Y - _startPoint.Y);
                rect.Width = width;
                rect.Height = height;
                Canvas.SetLeft(rect, Math.Min(snappedPoint.X, _startPoint.X));
                Canvas.SetTop(rect, Math.Min(snappedPoint.Y, _startPoint.Y));
            }
            else if (_rubberBandShape is Ellipse ellipse)
            {
                double radius = Math.Sqrt(Math.Pow(snappedPoint.X - _startPoint.X, 2) + Math.Pow(snappedPoint.Y - _startPoint.Y, 2));
                ellipse.Width = radius * 2;
                ellipse.Height = radius * 2;
                Canvas.SetLeft(ellipse, _startPoint.X - radius);
                Canvas.SetTop(ellipse, _startPoint.Y - radius);
            }
        }

        private void DrawingCanvas_KeyDown(object sender, KeyEventArgs e)
        {
            if (e.Key == Key.S)
                _straightMode = true;
            else if (e.Key == Key.Escape)
                CancelDrawing();
            else if (e.Key == Key.L)
                _currentMode = "Line";
            else if (e.Key == Key.R)
                _currentMode = "Rect";
            else if (e.Key == Key.C)
                _currentMode = "Circle";
        }

        private void DrawingCanvas_KeyUp(object sender, KeyEventArgs e)
        {
            if (e.Key == Key.S)
                _straightMode = false;
        }

        private void CancelDrawing()
        {
            if (_isDrawing)
            {
                _isDrawing = false;
                DrawingCanvas.Children.Remove(_rubberBandShape);
                _rubberBandShape = null;
                _snapIndicator.Visibility = Visibility.Collapsed;
                _trackingLineX.Visibility = Visibility.Collapsed;
                _trackingLineY.Visibility = Visibility.Collapsed;
            }
        }

        private void SaveShapeToDatabase(Point start, Point end, string shapeType)
        {
            var data = new CadDataModel
            {
                Id = long.Parse(DateTime.Now.ToString("yyMMddHHmmssffff")),
                Title = "Untitled",
                Type = "2D",
                Spec = "2DCAD",
                Start_x = start.X,
                Start_y = start.Y,
                Start_z = 0,
                End_x = end.X,
                End_y = end.Y,
                End_z = 0,
                ShapeType = shapeType,
                LastModified = DateTime.Now,
                Deleteable = 1,
                IsEdited = 1,

                Angle = 0,
                Width = 0,
                PenStyle = 0,
                PenColor = 0,
                PenWidth = 0,
                ModelType = "",
                Angle_x = 0,
                Angle_y = 0,
                Angle_z = 0,
                Size_x = 0,
                Size_y = 0,
                Size_z = 0,
                Color = 0,
                Transparency = 0,
                Pattern = 0,
                Pitch = 0,
                WaveHeight = 0,
                WaveDirectionX = 0,
                WaveDirectionY = 0,
                WaveDirectionZ = 0,
                CenterPoint = 0,
                Radius = 0,
                StartAngle = 0,
                StartPoint = 0,
                EndAngle = 0,
                EndPoint = 0,
                IsClockwise = false,
                Ratio = 0,
                Slope = 0,
                Text = "",
                FontName = "",
                FontPath = "",
                Height = 0,
                Bold = false,
                Italic = false,
                Kariten = false,
                PointType = "",
                TopZ = 0,
                BottomZ = 0,
                TopPoint = 0,
                BottomPoint = 0,
                TopPlan = 0,
                BottomPlan = 0,
                Control = ""
            };

            string dbPath = Path.Combine(AppDbConfig.DbDirectory, AppDbConfig.DbName);
            string connectionString = $"Data Source={dbPath}";

            using var connection = new SqliteConnection(connectionString);
            connection.Open();

            using (var createCmd = connection.CreateCommand())
            {
                createCmd.CommandText = @"
        CREATE TABLE IF NOT EXISTS CadTable (
            Id INTEGER PRIMARY KEY,
            Title TEXT NOT NULL,
            Type TEXT NOT NULL,
            Spec TEXT NOT NULL,
            Start_x REAL NOT NULL,
            Start_y REAL NOT NULL,
            Start_z REAL NOT NULL,
            End_x REAL NOT NULL,
            End_y REAL NOT NULL,
            End_z REAL NOT NULL,
            ShapeType TEXT NOT NULL,
            LastModified TEXT NOT NULL,
            Deleteable INTEGER NOT NULL,
            IsEdited INTEGER NOT NULL,

            Angle REAL NOT NULL,
            Width REAL NOT NULL,
            PenStyle REAL NOT NULL,
            PenColor REAL NOT NULL,
            PenWidth REAL NOT NULL,
            ModelType TEXT NOT NULL,
            Angle_x REAL NOT NULL,
            Angle_y REAL NOT NULL,
            Angle_z REAL NOT NULL,
            Size_x REAL NOT NULL,
            Size_y REAL NOT NULL,
            Size_z REAL NOT NULL,
            Color INTEGER NOT NULL,
            Transparency REAL NOT NULL,
            Pattern INTEGER NOT NULL,
            Pitch INTEGER NOT NULL,
            WaveHeight INTEGER NOT NULL,
            WaveDirectionX REAL NOT NULL,
            WaveDirectionY REAL NOT NULL,
            WaveDirectionZ REAL NOT NULL,
            CenterPoint REAL NOT NULL,
            Radius REAL NOT NULL,
            StartAngle REAL NOT NULL,
            StartPoint REAL NOT NULL,
            EndAngle REAL NOT NULL,
            EndPoint REAL NOT NULL,
            IsClockwise INTEGER NOT NULL,
            Ratio REAL NOT NULL,
            Slope REAL NOT NULL,
            Text TEXT NOT NULL,
            FontName TEXT NOT NULL,
            FontPath TEXT NOT NULL,
            Height REAL NOT NULL,
            Bold INTEGER NOT NULL,
            Italic INTEGER NOT NULL,
            Kariten INTEGER NOT NULL,
            PointType TEXT NOT NULL,
            TopZ REAL NOT NULL,
            BottomZ REAL NOT NULL,
            TopPoint REAL NOT NULL,
            BottomPoint REAL NOT NULL,
            TopPlan REAL NOT NULL,
            BottomPlan REAL NOT NULL,
            Control TEXT NOT NULL
        );";
                createCmd.ExecuteNonQuery();
            }

            using (var insertCmd = connection.CreateCommand())
            {
                insertCmd.CommandText = @"
        INSERT INTO CadTable (
            Id, Title, Type, Spec, Start_x, Start_y, Start_z, End_x, End_y, End_z,
            ShapeType, LastModified, Deleteable, IsEdited,
            Angle, Width, PenStyle, PenColor, PenWidth,
            ModelType, Angle_x, Angle_y, Angle_z,
            Size_x, Size_y, Size_z, Color, Transparency,
            Pattern, Pitch, WaveHeight, WaveDirectionX, WaveDirectionY, WaveDirectionZ,
            CenterPoint, Radius, StartAngle, StartPoint, EndAngle, EndPoint,
            IsClockwise, Ratio, Slope,
            Text, FontName, FontPath, Height, Bold, Italic,
            Kariten, PointType, TopZ, BottomZ, TopPoint, BottomPoint, TopPlan, BottomPlan,
            Control
        ) VALUES (
            $Id, $Title, $Type, $Spec, $Start_x, $Start_y, $Start_z, $End_x, $End_y, $End_z,
            $ShapeType, $LastModified, $Deleteable, $IsEdited,
            $Angle, $Width, $PenStyle, $PenColor, $PenWidth,
            $ModelType, $Angle_x, $Angle_y, $Angle_z,
            $Size_x, $Size_y, $Size_z, $Color, $Transparency,
            $Pattern, $Pitch, $WaveHeight, $WaveDirectionX, $WaveDirectionY, $WaveDirectionZ,
            $CenterPoint, $Radius, $StartAngle, $StartPoint, $EndAngle, $EndPoint,
            $IsClockwise, $Ratio, $Slope,
            $Text, $FontName, $FontPath, $Height, $Bold, $Italic,
            $Kariten, $PointType, $TopZ, $BottomZ, $TopPoint, $BottomPoint, $TopPlan, $BottomPlan,
            $Control
        );";

                // Use AddWithValue for all parameters (you can also use strongly typed .Add for better performance)
                insertCmd.Parameters.AddWithValue("$Id", data.Id);
                insertCmd.Parameters.AddWithValue("$Title", data.Title);
                insertCmd.Parameters.AddWithValue("$Type", data.Type);
                insertCmd.Parameters.AddWithValue("$Spec", data.Spec);
                insertCmd.Parameters.AddWithValue("$Start_x", data.Start_x);
                insertCmd.Parameters.AddWithValue("$Start_y", data.Start_y);
                insertCmd.Parameters.AddWithValue("$Start_z", data.Start_z);
                insertCmd.Parameters.AddWithValue("$End_x", data.End_x);
                insertCmd.Parameters.AddWithValue("$End_y", data.End_y);
                insertCmd.Parameters.AddWithValue("$End_z", data.End_z);
                insertCmd.Parameters.AddWithValue("$ShapeType", data.ShapeType);
                insertCmd.Parameters.AddWithValue("$LastModified", data.LastModified.ToString("o"));
                insertCmd.Parameters.AddWithValue("$Deleteable", data.Deleteable);
                insertCmd.Parameters.AddWithValue("$IsEdited", data.IsEdited);

                insertCmd.Parameters.AddWithValue("$Angle", data.Angle);
                insertCmd.Parameters.AddWithValue("$Width", data.Width);
                insertCmd.Parameters.AddWithValue("$PenStyle", data.PenStyle);
                insertCmd.Parameters.AddWithValue("$PenColor", data.PenColor);
                insertCmd.Parameters.AddWithValue("$PenWidth", data.PenWidth);
                insertCmd.Parameters.AddWithValue("$ModelType", data.ModelType);
                insertCmd.Parameters.AddWithValue("$Angle_x", data.Angle_x);
                insertCmd.Parameters.AddWithValue("$Angle_y", data.Angle_y);
                insertCmd.Parameters.AddWithValue("$Angle_z", data.Angle_z);
                insertCmd.Parameters.AddWithValue("$Size_x", data.Size_x);
                insertCmd.Parameters.AddWithValue("$Size_y", data.Size_y);
                insertCmd.Parameters.AddWithValue("$Size_z", data.Size_z);
                insertCmd.Parameters.AddWithValue("$Color", data.Color);
                insertCmd.Parameters.AddWithValue("$Transparency", data.Transparency);
                insertCmd.Parameters.AddWithValue("$Pattern", data.Pattern);
                insertCmd.Parameters.AddWithValue("$Pitch", data.Pitch);
                insertCmd.Parameters.AddWithValue("$WaveHeight", data.WaveHeight);
                insertCmd.Parameters.AddWithValue("$WaveDirectionX", data.WaveDirectionX);
                insertCmd.Parameters.AddWithValue("$WaveDirectionY", data.WaveDirectionY);
                insertCmd.Parameters.AddWithValue("$WaveDirectionZ", data.WaveDirectionZ);
                insertCmd.Parameters.AddWithValue("$CenterPoint", data.CenterPoint ?? 0);
                insertCmd.Parameters.AddWithValue("$Radius", data.Radius);
                insertCmd.Parameters.AddWithValue("$StartAngle", data.StartAngle);
                insertCmd.Parameters.AddWithValue("$StartPoint", data.StartPoint ?? 0);
                insertCmd.Parameters.AddWithValue("$EndAngle", data.EndAngle);
                insertCmd.Parameters.AddWithValue("$EndPoint", data.EndPoint ?? 0);
                insertCmd.Parameters.AddWithValue("$IsClockwise", data.IsClockwise ? 1 : 0);
                insertCmd.Parameters.AddWithValue("$Ratio", data.Ratio);
                insertCmd.Parameters.AddWithValue("$Slope", data.Slope);
                insertCmd.Parameters.AddWithValue("$Text", data.Text ?? "");
                insertCmd.Parameters.AddWithValue("$FontName", data.FontName ?? "");
                insertCmd.Parameters.AddWithValue("$FontPath", data.FontPath ?? "");
                insertCmd.Parameters.AddWithValue("$Height", data.Height);
                insertCmd.Parameters.AddWithValue("$Bold", data.Bold ? 1 : 0);
                insertCmd.Parameters.AddWithValue("$Italic", data.Italic ? 1 : 0);
                insertCmd.Parameters.AddWithValue("$Kariten", data.Kariten ? 1 : 0);
                insertCmd.Parameters.AddWithValue("$PointType", data.PointType ?? "");
                insertCmd.Parameters.AddWithValue("$TopZ", data.TopZ);
                insertCmd.Parameters.AddWithValue("$BottomZ", data.BottomZ);
                insertCmd.Parameters.AddWithValue("$TopPoint", data.TopPoint);
                insertCmd.Parameters.AddWithValue("$BottomPoint", data.BottomPoint);
                insertCmd.Parameters.AddWithValue("$TopPlan", data.TopPlan);
                insertCmd.Parameters.AddWithValue("$BottomPlan", data.BottomPlan);
                insertCmd.Parameters.AddWithValue("$Control", data.Control ?? "");

                insertCmd.ExecuteNonQuery();
            }
        }

    }

}

```