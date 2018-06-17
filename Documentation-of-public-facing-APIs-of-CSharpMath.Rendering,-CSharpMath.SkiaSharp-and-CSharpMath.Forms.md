### Version: 0.1.0

# CSharpMath.Rendering
Full name: `CSharpMath.Rendering.MathPainter`

Definition:
```cs
public class MathPainter
```

Color: `CSharpMath.Structures.Color`

# CSharpMath.SkiaSharp
Full name: `CSharpMath.SkiaSharp.SkiaMathPainter`

Definition: 
```cs
public class SkiaMathPainter : MathPainter
```

Color: `SkiaSharp.SKColor`

# CSharpMath.Forms
Full name: `CSharpMath.Forms.FormsMathView`

Definition: 
```cs
[XamlCompilation(XamlCompilationOptions.Compile), ContentProperty(nameof(LaTeX))]
public partial class FormsMathView : SKCanvasView
```

Color: `Xamarin.Forms.Color`

# Common APIs

Content
-------
### Source
Type: `CSharpMath.Rendering.MathSource`

Settable? :heavy_check_mark:

Default: `new MathSource()`

The source of content to display. If it remains as the default, then nothing will be displayed. `MathSource` is a `readonly struct` and should not be mutated even though you can do so with its `MathList` property as that list will not be regenerated after the creation of the `MathSource`. You can cache `MathSource`s for reuse so LaTeX parsing need not be done every time.

Since version: 0.1.0
### LaTeX
Type: `System.String`

Settable? :heavy_check_mark:

Default: `null`

The LaTeX to be displayed. Do not set this to `null`. Basically a convenience property to `Source.LaTeX`.

Since version: 0.1.0
### MathList
Type: `CSharpMath.Interfaces.IMathList`

Settable? :heavy_check_mark:

Default: `null`

The list of math atoms to be displayed. Do not set this to `null`. Bascially a convenience property to `Source.MathList`. Please do not mutate this property with the same rationale behind the one in `Source`.

Since version: 0.1.0

Error handling
--------------
### ErrorMessage
Type: `System.String`

Settable? :x:

Default: `null`

The error message if the previously set LaTeX contains an error, and `null` if not. Basically a convenience property to `Source.Error`.

Since version: 0.1.0
### DisplayErrorInline
Type: `System.Boolean`

Settable: :heavy_check_mark:

Default: `true`

Whether to display `ErrorMessage` in place of ordinary content if the previously set LaTeX contains an error. If not, then the content will not change from the previously correctly parsed content.

Since version: 0.1.0
### ErrorColor
Type: Color (see above)

Settable: :heavy_check_mark:

Default: Red (#FF0000)

The color to display `ErrorMessage` in when it is displayed. Only relevant if `DisplayErrorInline` is `true`.

Since version: 0.1.0