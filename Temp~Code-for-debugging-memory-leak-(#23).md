```cs

    class LogCanvas : CSharpMath.Rendering.ICanvas
    {
        class LogPath : IPath
        {
            public void BeginRead(int contourCount) => System.Diagnostics.Debug.WriteLine($"Path.BeginRead");
            public void CloseContour()=>System.Diagnostics.Debug.WriteLine($"Path.CloseContour");

            public void Curve3(float x1, float y1, float x2, float y2) => System.Diagnostics.Debug.WriteLine($"Path.Curve3 {x1} {y1} {x2} {y2}");
            public void Curve4(float x1, float y1, float x2, float y2, float x3, float y3) => System.Diagnostics.Debug.WriteLine($"Path.Curve4 {x1} {y1} {x2} {y2} {x3} {y3}");

            public void EndRead() => System.Diagnostics.Debug.WriteLine($"Path.EndRead");

            public void LineTo(float x1, float y1) => System.Diagnostics.Debug.WriteLine($"Path.LineTo {x1} {y1}");

            public void MoveTo(float x0, float y0) => System.Diagnostics.Debug.WriteLine($"Path.MoveTo {x0} {y0}");
        }
        public float Width => 10000;

        public float Height => 10000;

        public CSharpMath.Structures.Color DefaultColor { get => default; set => System.Diagnostics.Debug.WriteLine($"DefaultColor = {value}"); }
        public CSharpMath.Structures.Color? CurrentColor { get => default; set => System.Diagnostics.Debug.WriteLine($"CurrentColor = {value}"); }
        public PaintStyle CurrentStyle { get => default; set => System.Diagnostics.Debug.WriteLine($"CurrentStyle = {value}"); }

        public void DrawLine(float x1, float y1, float x2, float y2, float lineThickness)
        {
            System.Diagnostics.Debug.WriteLine($"DrawLine {x1} {y1} {x2} {y2} {lineThickness}");
        }

        public void FillRect(float left, float top, float width, float height)
        {
            System.Diagnostics.Debug.WriteLine($"FillRect {left} {top} {width} {height}");
        }

        public void FillText(string text, float x, float y, float pointSize)
        {
            System.Diagnostics.Debug.WriteLine($"FillText {text} {x} {y} {pointSize}");
        }

        public IPath GetPath()
        {
            System.Diagnostics.Debug.WriteLine($"GetPath");
            return new LogPath();
        }

        public void Restore()
        {
            System.Diagnostics.Debug.WriteLine($"Restore");
        }

        public void Save()
        {
            System.Diagnostics.Debug.WriteLine($"Save");
        }

        public void Scale(float sx, float sy)
        {
            System.Diagnostics.Debug.WriteLine($"Scale {sx} {sy}");
        }

        public void StrokeRect(float left, float top, float width, float height)
        {
            System.Diagnostics.Debug.WriteLine($"StrokeRect {left} {top} {width} {height}");
        }

        public void Translate(float dx, float dy)
        {
            System.Diagnostics.Debug.WriteLine($"Translate {dx} {dy}");
        }
    }

    class LogPainter : CSharpMath.Rendering.MathPainter<SkiaSharp.SKCanvas, SkiaSharp.SKColor>
    {
        protected override bool CoordinatesFromBottomLeftInsteadOfTopLeft => false;

        public override SKColor UnwrapColor(CSharpMath.Structures.Color color) => color.ToNative();

        public override ICanvas WrapCanvas(SKCanvas canvas) => new LogCanvas();
        public override CSharpMath.Structures.Color WrapColor(SKColor color) => color.FromNative();
    }


    LogPainter textPainter = new LogPainter() { LaTeX = "\\int 2x^2 + x - \\frac{a}{b}", FontSize = 20.0F };
```