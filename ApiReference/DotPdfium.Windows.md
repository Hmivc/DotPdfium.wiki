English | [简体中文](./DotPdfium.Windows.zh-CN)

# DotPdfium.Windows Public API Declaration Reference

- **Assembly**: `DotPdfium.Windows`
- **Target Frameworks**: `net40; net45; net5.0-windows; net8.0-windows`
- **Platform Identifier**: `windows`

---

# DotPdfium.PdfPrinter

- **Assembly**: DotPdfium.Windows
- **Namespace**: DotPdfium
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Windows/PdfPrinter.cs:L16](/src/DotPdfium.Windows/PdfPrinter.cs#L16)
- **Inheritance / Implements**: None
- **Platform**: windows (conditional compilation: WINDOWS)
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: PDF print service helper class.

## Declaration

```csharp
public  class PdfPrinter
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfPrinter(string printerName = null)` | Initializes a new instance of the <seealso cref="PdfPrinter"/>, which can be used to print pdf files to the specified printer. | [`L22`](src/DotPdfium.Windows/PdfPrinter.cs#L22) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PageSettings PageSettings` | Gets the print page settings. | [`L110`](src/DotPdfium.Windows/PdfPrinter.cs#L110) |
| `public PrinterSettings Settings` | Gets the printer settings. | [`L115`](src/DotPdfium.Windows/PdfPrinter.cs#L115) |

### Methods

#### `Print`
```csharp
public void Print(
            IPdfDocument pdfDocument,
            short copies = 1,
            PdfPrintMode printMode = PdfPrintMode.CutMargin
        )
```
- **Returns**: `void`
- **XML Summary**: Prints the specified PDF document.
- **Is Extension Method**: No
- **Parameters**:
  - `IPdfDocument pdfDocument`
  - `short copies = 1`
  - `PdfPrintMode printMode = PdfPrintMode.CutMargin`
- **Source**: [src/DotPdfium.Windows/PdfPrinter.cs:L34](/src/DotPdfium.Windows/PdfPrinter.cs#L34)

#### `Print`
```csharp
public void Print(
            Stream fileStream,
            short copies = 1,
            string documentName = null,
            PdfPrintMode printMode = PdfPrintMode.CutMargin
        )
```
- **Returns**: `void`
- **XML Summary**: Will print a file read from the stream using the specified printer previously defined.
- **Is Extension Method**: No
- **Parameters**:
  - `Stream fileStream`
  - `short copies = 1`
  - `string documentName = null`
  - `PdfPrintMode printMode = PdfPrintMode.CutMargin`
- **Source**: [src/DotPdfium.Windows/PdfPrinter.cs:L57](/src/DotPdfium.Windows/PdfPrinter.cs#L57)

#### `Print`
```csharp
public void Print(
            string fileName,
            short copies = 1,
            string documentName = null,
            PdfPrintMode printMode = PdfPrintMode.CutMargin
        )
```
- **Returns**: `void`
- **XML Summary**: Will print the file specified by a path using the printer priviously defined.
- **Is Extension Method**: No
- **Parameters**:
  - `string fileName`
  - `short copies = 1`
  - `string documentName = null`
  - `PdfPrintMode printMode = PdfPrintMode.CutMargin`
- **Source**: [src/DotPdfium.Windows/PdfPrinter.cs:L79](/src/DotPdfium.Windows/PdfPrinter.cs#L79)

#### `PrintRawFile`
```csharp
public void PrintRawFile(string path, bool paused)
```
- **Returns**: `void`
- **XML Summary**: Print file stream
- **Is Extension Method**: No
- **Parameters**:
  - `string path`
  - `bool paused`
- **Source**: [src/DotPdfium.Windows/PdfPrinter.cs:L123](/src/DotPdfium.Windows/PdfPrinter.cs#L123)

#### `PrintRawFile`
```csharp
public void PrintRawFile(string path, string documentName, bool paused)
```
- **Returns**: `void`
- **XML Summary**: Prints the file at the specified path in raw format directly.
- **Is Extension Method**: No
- **Parameters**:
  - `string path`
  - `string documentName`
  - `bool paused`
- **Source**: [src/DotPdfium.Windows/PdfPrinter.cs:L134](/src/DotPdfium.Windows/PdfPrinter.cs#L134)

#### `PrintRawStream`
```csharp
public void PrintRawStream(Stream stream, string documentName, bool paused)
```
- **Returns**: `void`
- **XML Summary**: Prints the specified stream in raw format directly.
- **Is Extension Method**: No
- **Parameters**:
  - `Stream stream`
  - `string documentName`
  - `bool paused`
- **Source**: [src/DotPdfium.Windows/PdfPrinter.cs:L148](/src/DotPdfium.Windows/PdfPrinter.cs#L148)

#### `PrintRawStream`
```csharp
public void PrintRawStream(Stream stream, string documentName, bool paused, int pagecount)
```
- **Returns**: `void`
- **XML Summary**: Prints the specified stream and page count in raw format directly.
- **Is Extension Method**: No
- **Parameters**:
  - `Stream stream`
  - `string documentName`
  - `bool paused`
  - `int pagecount`
- **Source**: [src/DotPdfium.Windows/PdfPrinter.cs:L160](/src/DotPdfium.Windows/PdfPrinter.cs#L160)

---

# DotPdfium.PdfPrintMultiplePages

- **Assembly**: DotPdfium.Windows
- **Namespace**: DotPdfium
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Windows/PdfPrintMultiplePages.cs:L9](/src/DotPdfium.Windows/PdfPrintMultiplePages.cs#L9)
- **Inheritance / Implements**: None
- **Platform**: windows (conditional compilation: WINDOWS)
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: Configuration for printing multiple PDF pages on a single page.

## Declaration

```csharp
public  class PdfPrintMultiplePages
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfPrintMultiplePages(             int horizontal,             int vertical,             PdfPrintSettings.Orientation orientation,             float margin         )` | Creates a new instance of the PdfPrintMultiplePages class.
the physical page.</param> | [`L40`](src/DotPdfium.Windows/PdfPrintMultiplePages.cs#L40) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public int Horizontal` | Gets the number of pages to print horizontally. | [`L14`](src/DotPdfium.Windows/PdfPrintMultiplePages.cs#L14) |
| `public int Vertical` | Gets the number of pages to print vertically. | [`L19`](src/DotPdfium.Windows/PdfPrintMultiplePages.cs#L19) |
| `public PdfPrintSettings.Orientation Orientation` | Gets the orientation in which PDF pages are layed out on the
physical page. | [`L25`](src/DotPdfium.Windows/PdfPrintMultiplePages.cs#L25) |
| `public float Margin` | Gets the margin between PDF pages in device units. | [`L30`](src/DotPdfium.Windows/PdfPrintMultiplePages.cs#L30) |

---

# DotPdfium.PdfPrintSettings

- **Assembly**: DotPdfium.Windows
- **Namespace**: DotPdfium
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Windows/PdfPrintSettings.cs:L8](/src/DotPdfium.Windows/PdfPrintSettings.cs#L8)
- **Inheritance / Implements**: None
- **Platform**: windows (conditional compilation: WINDOWS)
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: Configures the print document.

## Declaration

```csharp
public  class PdfPrintSettings
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfPrintSettings(PdfPrintMode mode, PdfPrintMultiplePages multiplePages)` | Creates a new instance of the PdfPrintSettings class.
pages on a single page.</param> | [`L42`](src/DotPdfium.Windows/PdfPrintSettings.cs#L42) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfPrintMode Mode` | Gets the mode used to print margins. | [`L29`](src/DotPdfium.Windows/PdfPrintSettings.cs#L29) |
| `public PdfPrintMultiplePages MultiplePages` | Gets configuration for printing multiple PDF pages on a single page. | [`L34`](src/DotPdfium.Windows/PdfPrintSettings.cs#L34) |

---

# DotPdfium.WindowsRenderExtensions

- **Assembly**: DotPdfium.Windows
- **Namespace**: DotPdfium
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L26](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L26)
- **Inheritance / Implements**: None
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: Windows GDI/GDI+ PDF rendering and HDC drawing extension methods.

## Declaration

```csharp
public static class WindowsRenderExtensions
```

### Methods

#### `Render`
```csharp
public static void Render(
            this IPdfPage page,
            Graphics graphics,
            float dpiX,
            float dpiY,
            Rectangle bounds,
            PdfRotation rotation,
            bool forPrinting
        )
```
- **Returns**: `void`
- **XML Summary**: Renders  .
- **Is Extension Method**: Yes (Extension Target: `IPdfPage`)
- **Parameters**:
  - `this IPdfPage page`
  - `Graphics graphics`
  - `float dpiX`
  - `float dpiY`
  - `Rectangle bounds`
  - `PdfRotation rotation`
  - `bool forPrinting`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L40](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L40)

#### `Render`
```csharp
public static void Render(
            this IPdfPage page,
            Graphics graphics,
            float dpiX,
            float dpiY,
            Rectangle bounds,
            PdfRotation rotation,
            PdfRenderFlags flags
        )
```
- **Returns**: `void`
- **XML Summary**: Renders  .
- **Is Extension Method**: Yes (Extension Target: `IPdfPage`)
- **Parameters**:
  - `this IPdfPage page`
  - `Graphics graphics`
  - `float dpiX`
  - `float dpiY`
  - `Rectangle bounds`
  - `PdfRotation rotation`
  - `PdfRenderFlags flags`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L70](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L70)

#### `Render`
```csharp
public static Image Render(
            this IPdfPage page,
            int width,
            int height,
            float dpiX,
            float dpiY,
            bool forPrinting
        )
```
- **Returns**: `Image`
- **XML Summary**: Renders  .
- **Is Extension Method**: Yes (Extension Target: `IPdfPage`)
- **Parameters**:
  - `this IPdfPage page`
  - `int width`
  - `int height`
  - `float dpiX`
  - `float dpiY`
  - `bool forPrinting`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L128](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L128)

#### `Render`
```csharp
public static Image Render(
            this IPdfPage page,
            int width,
            int height,
            float dpiX,
            float dpiY,
            PdfRotation rotate,
            PdfRenderFlags flags
        )
```
- **Returns**: `Image`
- **XML Summary**: Renders  .
- **Is Extension Method**: Yes (Extension Target: `IPdfPage`)
- **Parameters**:
  - `this IPdfPage page`
  - `int width`
  - `int height`
  - `float dpiX`
  - `float dpiY`
  - `PdfRotation rotate`
  - `PdfRenderFlags flags`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L158](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L158)

#### `RenderToBitmap`
```csharp
public static Bitmap RenderToBitmap(
            this IPdfPage page,
            int width,
            int height,
            float dpiX,
            float dpiY,
            PdfRotation rotate,
            PdfRenderFlags flags
        )
```
- **Returns**: `Bitmap`
- **XML Summary**: Renders ToBitmap.
- **Is Extension Method**: Yes (Extension Target: `IPdfPage`)
- **Parameters**:
  - `this IPdfPage page`
  - `int width`
  - `int height`
  - `float dpiX`
  - `float dpiY`
  - `PdfRotation rotate`
  - `PdfRenderFlags flags`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L182](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L182)

#### `Render`
```csharp
public static Image Render(
            this IPdfPage page,
            int width,
            int height,
            int clipX,
            int clipY,
            int clipWidth,
            int clipHeight,
            float dpiX,
            float dpiY,
            PdfRotation rotate,
            PdfRenderFlags flags
        )
```
- **Returns**: `Image`
- **XML Summary**: Renders  .
- **Is Extension Method**: Yes (Extension Target: `IPdfPage`)
- **Parameters**:
  - `this IPdfPage page`
  - `int width`
  - `int height`
  - `int clipX`
  - `int clipY`
  - `int clipWidth`
  - `int clipHeight`
  - `float dpiX`
  - `float dpiY`
  - `PdfRotation rotate`
  - `PdfRenderFlags flags`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L264](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L264)

#### `Render`
```csharp
public static Image Render(
            this IPdfPage page,
            int width,
            int height,
            RectangleF bounds,
            float dpiX,
            float dpiY,
            PdfRotation rotate,
            PdfRenderFlags flags
        )
```
- **Returns**: `Image`
- **XML Summary**: Renders  .
- **Is Extension Method**: Yes (Extension Target: `IPdfPage`)
- **Parameters**:
  - `this IPdfPage page`
  - `int width`
  - `int height`
  - `RectangleF bounds`
  - `float dpiX`
  - `float dpiY`
  - `PdfRotation rotate`
  - `PdfRenderFlags flags`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L301](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L301)

#### `Render`
```csharp
public static Image Render(
            this IPdfPage page,
            int width,
            int height,
            PdfRectangle bounds,
            float dpiX,
            float dpiY,
            PdfRotation rotate,
            PdfRenderFlags flags
        )
```
- **Returns**: `Image`
- **XML Summary**: Renders  .
- **Is Extension Method**: Yes (Extension Target: `IPdfPage`)
- **Parameters**:
  - `this IPdfPage page`
  - `int width`
  - `int height`
  - `PdfRectangle bounds`
  - `float dpiX`
  - `float dpiY`
  - `PdfRotation rotate`
  - `PdfRenderFlags flags`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L335](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L335)

#### `RenderThumbnail`
```csharp
public static Image RenderThumbnail(this IPdfPage page)
```
- **Returns**: `Image`
- **XML Summary**: Renders Thumbnail.
- **Is Extension Method**: Yes (Extension Target: `IPdfPage`)
- **Parameters**:
  - `this IPdfPage page`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L431](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L431)

#### `AddImage`
```csharp
public static void AddImage(
            this IPdfPage page,
            Image image,
            float x,
            float y,
            float width = 0,
            float height = 0
        )
```
- **Returns**: `void`
- **XML Summary**: Adds Image.
- **Is Extension Method**: Yes (Extension Target: `IPdfPage`)
- **Parameters**:
  - `this IPdfPage page`
  - `Image image`
  - `float x`
  - `float y`
  - `float width = 0`
  - `float height = 0`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L463](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L463)

#### `Render`
```csharp
public static void Render(
            this IPdfDocument doc,
            int page,
            Graphics graphics,
            float dpiX,
            float dpiY,
            Rectangle bounds,
            bool forPrinting
        )
```
- **Returns**: `void`
- **XML Summary**: Renders  .
- **Is Extension Method**: Yes (Extension Target: `IPdfDocument`)
- **Parameters**:
  - `this IPdfDocument doc`
  - `int page`
  - `Graphics graphics`
  - `float dpiX`
  - `float dpiY`
  - `Rectangle bounds`
  - `bool forPrinting`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L502](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L502)

#### `Render`
```csharp
public static void Render(
            this IPdfDocument doc,
            int page,
            Graphics graphics,
            float dpiX,
            float dpiY,
            Rectangle bounds,
            PdfRenderFlags flags
        )
```
- **Returns**: `void`
- **XML Summary**: Renders  .
- **Is Extension Method**: Yes (Extension Target: `IPdfDocument`)
- **Parameters**:
  - `this IPdfDocument doc`
  - `int page`
  - `Graphics graphics`
  - `float dpiX`
  - `float dpiY`
  - `Rectangle bounds`
  - `PdfRenderFlags flags`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L525](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L525)

#### `Render`
```csharp
public static Image Render(
            this IPdfDocument doc,
            int page,
            float dpiX,
            float dpiY,
            bool forPrinting
        )
```
- **Returns**: `Image`
- **XML Summary**: Renders  .
- **Is Extension Method**: Yes (Extension Target: `IPdfDocument`)
- **Parameters**:
  - `this IPdfDocument doc`
  - `int page`
  - `float dpiX`
  - `float dpiY`
  - `bool forPrinting`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L547](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L547)

#### `Render`
```csharp
public static Image Render(
            this IPdfDocument doc,
            int page,
            float dpiX,
            float dpiY,
            PdfRenderFlags flags
        )
```
- **Returns**: `Image`
- **XML Summary**: Renders  .
- **Is Extension Method**: Yes (Extension Target: `IPdfDocument`)
- **Parameters**:
  - `this IPdfDocument doc`
  - `int page`
  - `float dpiX`
  - `float dpiY`
  - `PdfRenderFlags flags`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L569](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L569)

#### `Render`
```csharp
public static Image Render(
            this IPdfDocument doc,
            int page,
            int width,
            int height,
            float dpiX,
            float dpiY,
            bool forPrinting
        )
```
- **Returns**: `Image`
- **XML Summary**: Renders  .
- **Is Extension Method**: Yes (Extension Target: `IPdfDocument`)
- **Parameters**:
  - `this IPdfDocument doc`
  - `int page`
  - `int width`
  - `int height`
  - `float dpiX`
  - `float dpiY`
  - `bool forPrinting`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L593](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L593)

#### `Render`
```csharp
public static Image Render(
            this IPdfDocument doc,
            int page,
            int width,
            int height,
            float dpiX,
            float dpiY,
            PdfRenderFlags flags
        )
```
- **Returns**: `Image`
- **XML Summary**: Renders  .
- **Is Extension Method**: Yes (Extension Target: `IPdfDocument`)
- **Parameters**:
  - `this IPdfDocument doc`
  - `int page`
  - `int width`
  - `int height`
  - `float dpiX`
  - `float dpiY`
  - `PdfRenderFlags flags`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L617](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L617)

#### `Render`
```csharp
public static Image Render(
            this IPdfDocument doc,
            int page,
            int width,
            int height,
            float dpiX,
            float dpiY,
            PdfRotation rotate,
            PdfRenderFlags flags
        )
```
- **Returns**: `Image`
- **XML Summary**: Renders  .
- **Is Extension Method**: Yes (Extension Target: `IPdfDocument`)
- **Parameters**:
  - `this IPdfDocument doc`
  - `int page`
  - `int width`
  - `int height`
  - `float dpiX`
  - `float dpiY`
  - `PdfRotation rotate`
  - `PdfRenderFlags flags`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L642](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L642)

#### `Render`
```csharp
public static Image Render(
            this IPdfDocument doc,
            int page,
            int width,
            int height
        )
```
- **Returns**: `Image`
- **XML Summary**: Renders  .
- **Is Extension Method**: Yes (Extension Target: `IPdfDocument`)
- **Parameters**:
  - `this IPdfDocument doc`
  - `int page`
  - `int width`
  - `int height`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L664](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L664)

#### `Render`
```csharp
public static Image Render(
            this IPdfDocument doc,
            int page,
            int width,
            int height,
            PdfRotation rotate,
            PdfRenderFlags flags
        )
```
- **Returns**: `Image`
- **XML Summary**: Renders  .
- **Is Extension Method**: Yes (Extension Target: `IPdfDocument`)
- **Parameters**:
  - `this IPdfDocument doc`
  - `int page`
  - `int width`
  - `int height`
  - `PdfRotation rotate`
  - `PdfRenderFlags flags`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L684](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L684)

#### `Render`
```csharp
public static Image Render(
            this IPdfDocument doc,
            int page,
            int width,
            int height,
            int clipX,
            int clipY,
            int clipWidth,
            int clipHeight,
            PdfRotation rotate,
            PdfRenderFlags flags
        )
```
- **Returns**: `Image`
- **XML Summary**: Renders  .
- **Is Extension Method**: Yes (Extension Target: `IPdfDocument`)
- **Parameters**:
  - `this IPdfDocument doc`
  - `int page`
  - `int width`
  - `int height`
  - `int clipX`
  - `int clipY`
  - `int clipWidth`
  - `int clipHeight`
  - `PdfRotation rotate`
  - `PdfRenderFlags flags`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L710](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L710)

#### `Render`
```csharp
public static Image Render(
            this IPdfDocument doc,
            int page,
            int width,
            int height,
            int clipX,
            int clipY,
            int clipWidth,
            int clipHeight,
            float dpiX,
            float dpiY,
            PdfRotation rotate,
            PdfRenderFlags flags
        )
```
- **Returns**: `Image`
- **XML Summary**: Renders  .
- **Is Extension Method**: Yes (Extension Target: `IPdfDocument`)
- **Parameters**:
  - `this IPdfDocument doc`
  - `int page`
  - `int width`
  - `int height`
  - `int clipX`
  - `int clipY`
  - `int clipWidth`
  - `int clipHeight`
  - `float dpiX`
  - `float dpiY`
  - `PdfRotation rotate`
  - `PdfRenderFlags flags`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L742](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L742)

#### `Render`
```csharp
public static Image Render(
            this IPdfDocument doc,
            int page,
            int width,
            int height,
            RectangleF bounds,
            float dpiX,
            float dpiY,
            PdfRotation rotate,
            PdfRenderFlags flags
        )
```
- **Returns**: `Image`
- **XML Summary**: Renders  .
- **Is Extension Method**: Yes (Extension Target: `IPdfDocument`)
- **Parameters**:
  - `this IPdfDocument doc`
  - `int page`
  - `int width`
  - `int height`
  - `RectangleF bounds`
  - `float dpiX`
  - `float dpiY`
  - `PdfRotation rotate`
  - `PdfRenderFlags flags`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L773](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L773)

#### `Render`
```csharp
public static Image Render(
            this IPdfDocument doc,
            int page,
            int width,
            int height,
            PdfRectangle bounds,
            float dpiX,
            float dpiY,
            PdfRotation rotate,
            PdfRenderFlags flags
        )
```
- **Returns**: `Image`
- **XML Summary**: Renders  .
- **Is Extension Method**: Yes (Extension Target: `IPdfDocument`)
- **Parameters**:
  - `this IPdfDocument doc`
  - `int page`
  - `int width`
  - `int height`
  - `PdfRectangle bounds`
  - `float dpiX`
  - `float dpiY`
  - `PdfRotation rotate`
  - `PdfRenderFlags flags`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L801](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L801)

#### `GetPrinter`
```csharp
public static DotPdfium.Printing.IPdfPrintService GetPrinter(this IPdfDocument document)
```
- **Returns**: `DotPdfium.Printing.IPdfPrintService`
- **XML Summary**: Gets Printer.
- **Is Extension Method**: Yes (Extension Target: `IPdfDocument`)
- **Parameters**:
  - `this IPdfDocument document`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L821](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L821)

#### `GetPrintService`
```csharp
public static DotPdfium.Printing.IPdfPrintService GetPrintService(this IPdfDocument document)
```
- **Returns**: `DotPdfium.Printing.IPdfPrintService`
- **XML Summary**: Gets PrintService.
- **Is Extension Method**: Yes (Extension Target: `IPdfDocument`)
- **Parameters**:
  - `this IPdfDocument document`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L831](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L831)

#### `CreatePrintDocument`
```csharp
public static PrintDocument CreatePrintDocument(this IPdfDocument document)
```
- **Returns**: `PrintDocument`
- **XML Summary**: Creates a PrintDocument.
- **Is Extension Method**: Yes (Extension Target: `IPdfDocument`)
- **Parameters**:
  - `this IPdfDocument document`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L841](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L841)

#### `CreatePrintDocument`
```csharp
public static PrintDocument CreatePrintDocument(this IPdfDocument document, PdfPrintMode printMode)
```
- **Returns**: `PrintDocument`
- **XML Summary**: Creates a PrintDocument.
- **Is Extension Method**: Yes (Extension Target: `IPdfDocument`)
- **Parameters**:
  - `this IPdfDocument document`
  - `PdfPrintMode printMode`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L852](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L852)

#### `CreatePrintDocument`
```csharp
public static PrintDocument CreatePrintDocument(this IPdfDocument document, PdfPrintSettings settings)
```
- **Returns**: `PrintDocument`
- **XML Summary**: Creates a PrintDocument.
- **Is Extension Method**: Yes (Extension Target: `IPdfDocument`)
- **Parameters**:
  - `this IPdfDocument document`
  - `PdfPrintSettings settings`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L863](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L863)

#### `ToDrawingSize`
```csharp
public static SizeF ToDrawingSize(this PdfSize size)
```
- **Returns**: `SizeF`
- **XML Summary**: Performs the ToDrawingSize operation.
- **Is Extension Method**: Yes (Extension Target: `PdfSize`)
- **Parameters**:
  - `this PdfSize size`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L877](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L877)

#### `ToPdfSize`
```csharp
public static PdfSize ToPdfSize(this SizeF size)
```
- **Returns**: `PdfSize`
- **XML Summary**: Performs the ToPdfSize operation.
- **Is Extension Method**: Yes (Extension Target: `SizeF`)
- **Parameters**:
  - `this SizeF size`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L883](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L883)

#### `ToDrawingRectangle`
```csharp
public static RectangleF ToDrawingRectangle(this PdfRectangle rect)
```
- **Returns**: `RectangleF`
- **XML Summary**: Performs the ToDrawingRectangle operation.
- **Is Extension Method**: Yes (Extension Target: `PdfRectangle`)
- **Parameters**:
  - `this PdfRectangle rect`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L889](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L889)

#### `ToRectangle`
```csharp
public static RectangleF ToRectangle(this PdfRectangle rect)
```
- **Returns**: `RectangleF`
- **XML Summary**: Performs the ToRectangle operation.
- **Is Extension Method**: Yes (Extension Target: `PdfRectangle`)
- **Parameters**:
  - `this PdfRectangle rect`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L895](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L895)

#### `ToPdfRectangle`
```csharp
public static PdfRectangle ToPdfRectangle(this RectangleF rect)
```
- **Returns**: `PdfRectangle`
- **XML Summary**: Performs the ToPdfRectangle operation.
- **Is Extension Method**: Yes (Extension Target: `RectangleF`)
- **Parameters**:
  - `this RectangleF rect`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L903](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L903)

#### `ToDrawingPoint`
```csharp
public static PointF ToDrawingPoint(this PdfPoint pt)
```
- **Returns**: `PointF`
- **XML Summary**: Performs the ToDrawingPoint operation.
- **Is Extension Method**: Yes (Extension Target: `PdfPoint`)
- **Parameters**:
  - `this PdfPoint pt`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L909](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L909)

#### `ToPointF`
```csharp
public static PointF ToPointF(this PdfPoint pt)
```
- **Returns**: `PointF`
- **XML Summary**: Performs the ToPointF operation.
- **Is Extension Method**: Yes (Extension Target: `PdfPoint`)
- **Parameters**:
  - `this PdfPoint pt`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L915](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L915)

#### `ToPoint`
```csharp
public static Point ToPoint(this PdfPoint pt)
```
- **Returns**: `Point`
- **XML Summary**: Performs the ToPoint operation.
- **Is Extension Method**: Yes (Extension Target: `PdfPoint`)
- **Parameters**:
  - `this PdfPoint pt`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L921](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L921)

#### `ToPdfPoint`
```csharp
public static PdfPoint ToPdfPoint(this PointF pt)
```
- **Returns**: `PdfPoint`
- **XML Summary**: Performs the ToPdfPoint operation.
- **Is Extension Method**: Yes (Extension Target: `PointF`)
- **Parameters**:
  - `this PointF pt`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L927](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L927)

#### `ToDrawingColor`
```csharp
public static Color ToDrawingColor(this PdfColor color)
```
- **Returns**: `Color`
- **XML Summary**: Performs the ToDrawingColor operation.
- **Is Extension Method**: Yes (Extension Target: `PdfColor`)
- **Parameters**:
  - `this PdfColor color`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L933](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L933)

#### `ToPdfColor`
```csharp
public static PdfColor ToPdfColor(this Color color)
```
- **Returns**: `PdfColor`
- **XML Summary**: Performs the ToPdfColor operation.
- **Is Extension Method**: Yes (Extension Target: `Color`)
- **Parameters**:
  - `this Color color`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L939](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L939)

#### `GetCharacterIndexAtPosition`
```csharp
public static int GetCharacterIndexAtPosition(this IPdfDocument document, int pageIndex, PointF location, float xTolerance = 4f, float yTolerance = 4f)
```
- **Returns**: `int`
- **XML Summary**: Gets CharacterIndexAtPosition.
- **Is Extension Method**: Yes (Extension Target: `IPdfDocument`)
- **Parameters**:
  - `this IPdfDocument document`
  - `int pageIndex`
  - `PointF location`
  - `float xTolerance = 4f`
  - `float yTolerance = 4f`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L950](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L950)

#### `GetWordAtPosition`
```csharp
public static bool GetWordAtPosition(this IPdfDocument document, int pageIndex, PointF location, float xTolerance, float yTolerance, out PdfTextSpan span)
```
- **Returns**: `bool`
- **XML Summary**: Gets WordAtPosition.
- **Is Extension Method**: Yes (Extension Target: `IPdfDocument`)
- **Parameters**:
  - `this IPdfDocument document`
  - `int pageIndex`
  - `PointF location`
  - `float xTolerance`
  - `float yTolerance`
  - `out PdfTextSpan span`
- **Source**: [src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L966](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L966)

---

# DotPdfium.Printing.IPdfPrintService

- **Assembly**: DotPdfium.Windows
- **Namespace**: DotPdfium.Printing
- **Type**: `interface`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Windows/Printing/IPdfPrintService.cs:L10](/src/DotPdfium.Windows/Printing/IPdfPrintService.cs#L10)
- **Inheritance / Implements**: None
- **Platform**: windows (conditional compilation: WINDOWS)
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: Provides printing services for a PDF document on Windows platforms.

## Declaration

```csharp
public  interface IPdfPrintService
```

