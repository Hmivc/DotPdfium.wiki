# DotPdfium.Windows 公共 API 声明清单

- **程序集**：`DotPdfium.Windows`
- **目标框架**：`net40; net45; net5.0-windows; net8.0-windows`
- **平台标识**：`windows`

---

# DotPdfium.PdfPrinter

- **程序集**：DotPdfium.Windows
- **命名空间**：DotPdfium
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Windows/PdfPrinter.cs:L13](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/PdfPrinter.cs#L13)
- **继承/实现**：无
- **平台**：windows (条件编译: WINDOWS)
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public  class PdfPrinter
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfPrinter(string printerName = null)` | Initializes a new instance of the <seealso cref="PdfPrinter"/>, which can be used to print pdf files to the specified printer. | [`L19`](src/DotPdfium.Windows/PdfPrinter.cs#L19) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PageSettings PageSettings` | 缺少 XML 文档 | [`L104`](src/DotPdfium.Windows/PdfPrinter.cs#L104) |
| `public PrinterSettings Settings` | 缺少 XML 文档 | [`L105`](src/DotPdfium.Windows/PdfPrinter.cs#L105) |

### 方法

#### `Print`
```csharp
public void Print(
            IPdfDocument pdfDocument,
            short copies = 1,
            PdfPrintMode printMode = PdfPrintMode.CutMargin
        )
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `IPdfDocument pdfDocument`
  - `short copies = 1`
  - `PdfPrintMode printMode = PdfPrintMode.CutMargin`
- **源码**：[src/DotPdfium.Windows/PdfPrinter.cs:L31](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/PdfPrinter.cs#L31)

#### `Print`
```csharp
public void Print(
            Stream fileStream,
            short copies = 1,
            string documentName = null,
            PdfPrintMode printMode = PdfPrintMode.CutMargin
        )
```
- **返回值**：`void`
- **XML 摘要**：Will print a file read from the stream using the specified printer previously defined.
- **是否扩展方法**：否
- **参数说明**：
  - `Stream fileStream`
  - `short copies = 1`
  - `string documentName = null`
  - `PdfPrintMode printMode = PdfPrintMode.CutMargin`
- **源码**：[src/DotPdfium.Windows/PdfPrinter.cs:L54](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/PdfPrinter.cs#L54)

#### `Print`
```csharp
public void Print(
            string fileName,
            short copies = 1,
            string documentName = null,
            PdfPrintMode printMode = PdfPrintMode.CutMargin
        )
```
- **返回值**：`void`
- **XML 摘要**：Will print the file specified by a path using the printer priviously defined.
- **是否扩展方法**：否
- **参数说明**：
  - `string fileName`
  - `short copies = 1`
  - `string documentName = null`
  - `PdfPrintMode printMode = PdfPrintMode.CutMargin`
- **源码**：[src/DotPdfium.Windows/PdfPrinter.cs:L76](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/PdfPrinter.cs#L76)

#### `PrintRawFile`
```csharp
public void PrintRawFile(string path, bool paused)
```
- **返回值**：`void`
- **XML 摘要**：Print file stream
- **是否扩展方法**：否
- **参数说明**：
  - `string path`
  - `bool paused`
- **源码**：[src/DotPdfium.Windows/PdfPrinter.cs:L113](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/PdfPrinter.cs#L113)

#### `PrintRawFile`
```csharp
public void PrintRawFile(string path, string documentName, bool paused)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `string path`
  - `string documentName`
  - `bool paused`
- **源码**：[src/DotPdfium.Windows/PdfPrinter.cs:L124](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/PdfPrinter.cs#L124)

#### `PrintRawStream`
```csharp
public void PrintRawStream(Stream stream, string documentName, bool paused)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `Stream stream`
  - `string documentName`
  - `bool paused`
- **源码**：[src/DotPdfium.Windows/PdfPrinter.cs:L138](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/PdfPrinter.cs#L138)

#### `PrintRawStream`
```csharp
public void PrintRawStream(Stream stream, string documentName, bool paused, int pagecount)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `Stream stream`
  - `string documentName`
  - `bool paused`
  - `int pagecount`
- **源码**：[src/DotPdfium.Windows/PdfPrinter.cs:L150](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/PdfPrinter.cs#L150)

---

# DotPdfium.PdfPrintMultiplePages

- **程序集**：DotPdfium.Windows
- **命名空间**：DotPdfium
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Windows/PdfPrintMultiplePages.cs:L9](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/PdfPrintMultiplePages.cs#L9)
- **继承/实现**：无
- **平台**：windows (条件编译: WINDOWS)
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：Configuration for printing multiple PDF pages on a single page.

## 声明

```csharp
public  class PdfPrintMultiplePages
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfPrintMultiplePages(             int horizontal,             int vertical,             PdfPrintSettings.Orientation orientation,             float margin         )` | Creates a new instance of the PdfPrintMultiplePages class.
the physical page.</param> | [`L40`](src/DotPdfium.Windows/PdfPrintMultiplePages.cs#L40) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public int Horizontal` | Gets the number of pages to print horizontally. | [`L14`](src/DotPdfium.Windows/PdfPrintMultiplePages.cs#L14) |
| `public int Vertical` | Gets the number of pages to print vertically. | [`L19`](src/DotPdfium.Windows/PdfPrintMultiplePages.cs#L19) |
| `public PdfPrintSettings.Orientation Orientation` | Gets the orientation in which PDF pages are layed out on the
physical page. | [`L25`](src/DotPdfium.Windows/PdfPrintMultiplePages.cs#L25) |
| `public float Margin` | Gets the margin between PDF pages in device units. | [`L30`](src/DotPdfium.Windows/PdfPrintMultiplePages.cs#L30) |

---

# DotPdfium.PdfPrintSettings

- **程序集**：DotPdfium.Windows
- **命名空间**：DotPdfium
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Windows/PdfPrintSettings.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/PdfPrintSettings.cs#L8)
- **继承/实现**：无
- **平台**：windows (条件编译: WINDOWS)
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：Configures the print document.

## 声明

```csharp
public  class PdfPrintSettings
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfPrintSettings(PdfPrintMode mode, PdfPrintMultiplePages multiplePages)` | Creates a new instance of the PdfPrintSettings class.
pages on a single page.</param> | [`L32`](src/DotPdfium.Windows/PdfPrintSettings.cs#L32) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfPrintMode Mode` | Gets the mode used to print margins. | [`L19`](src/DotPdfium.Windows/PdfPrintSettings.cs#L19) |
| `public PdfPrintMultiplePages MultiplePages` | Gets configuration for printing multiple PDF pages on a single page. | [`L24`](src/DotPdfium.Windows/PdfPrintSettings.cs#L24) |

---

# DotPdfium.WindowsRenderExtensions

- **程序集**：DotPdfium.Windows
- **命名空间**：DotPdfium
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L23](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L23)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public static class WindowsRenderExtensions
```

### 方法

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
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfPage`)
- **参数说明**：
  - `this IPdfPage page`
  - `Graphics graphics`
  - `float dpiX`
  - `float dpiY`
  - `Rectangle bounds`
  - `PdfRotation rotation`
  - `bool forPrinting`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L27](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L27)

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
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfPage`)
- **参数说明**：
  - `this IPdfPage page`
  - `Graphics graphics`
  - `float dpiX`
  - `float dpiY`
  - `Rectangle bounds`
  - `PdfRotation rotation`
  - `PdfRenderFlags flags`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L47](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L47)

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
- **返回值**：`Image`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfPage`)
- **参数说明**：
  - `this IPdfPage page`
  - `int width`
  - `int height`
  - `float dpiX`
  - `float dpiY`
  - `bool forPrinting`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L95](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L95)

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
- **返回值**：`Image`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfPage`)
- **参数说明**：
  - `this IPdfPage page`
  - `int width`
  - `int height`
  - `float dpiX`
  - `float dpiY`
  - `PdfRotation rotate`
  - `PdfRenderFlags flags`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L114](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L114)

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
- **返回值**：`Bitmap`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfPage`)
- **参数说明**：
  - `this IPdfPage page`
  - `int width`
  - `int height`
  - `float dpiX`
  - `float dpiY`
  - `PdfRotation rotate`
  - `PdfRenderFlags flags`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L127](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L127)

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
- **返回值**：`Image`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfPage`)
- **参数说明**：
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
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L194](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L194)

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
- **返回值**：`Image`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfPage`)
- **参数说明**：
  - `this IPdfPage page`
  - `int width`
  - `int height`
  - `RectangleF bounds`
  - `float dpiX`
  - `float dpiY`
  - `PdfRotation rotate`
  - `PdfRenderFlags flags`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L219](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L219)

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
- **返回值**：`Image`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfPage`)
- **参数说明**：
  - `this IPdfPage page`
  - `int width`
  - `int height`
  - `PdfRectangle bounds`
  - `float dpiX`
  - `float dpiY`
  - `PdfRotation rotate`
  - `PdfRenderFlags flags`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L241](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L241)

#### `RenderThumbnail`
```csharp
public static Image RenderThumbnail(this IPdfPage page)
```
- **返回值**：`Image`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfPage`)
- **参数说明**：
  - `this IPdfPage page`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L332](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L332)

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
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfPage`)
- **参数说明**：
  - `this IPdfPage page`
  - `Image image`
  - `float x`
  - `float y`
  - `float width = 0`
  - `float height = 0`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L355](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L355)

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
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument doc`
  - `int page`
  - `Graphics graphics`
  - `float dpiX`
  - `float dpiY`
  - `Rectangle bounds`
  - `bool forPrinting`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L384](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L384)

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
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument doc`
  - `int page`
  - `Graphics graphics`
  - `float dpiX`
  - `float dpiY`
  - `Rectangle bounds`
  - `PdfRenderFlags flags`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L397](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L397)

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
- **返回值**：`Image`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument doc`
  - `int page`
  - `float dpiX`
  - `float dpiY`
  - `bool forPrinting`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L410](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L410)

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
- **返回值**：`Image`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument doc`
  - `int page`
  - `float dpiX`
  - `float dpiY`
  - `PdfRenderFlags flags`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L423](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L423)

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
- **返回值**：`Image`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument doc`
  - `int page`
  - `int width`
  - `int height`
  - `float dpiX`
  - `float dpiY`
  - `bool forPrinting`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L436](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L436)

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
- **返回值**：`Image`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument doc`
  - `int page`
  - `int width`
  - `int height`
  - `float dpiX`
  - `float dpiY`
  - `PdfRenderFlags flags`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L449](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L449)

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
- **返回值**：`Image`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument doc`
  - `int page`
  - `int width`
  - `int height`
  - `float dpiX`
  - `float dpiY`
  - `PdfRotation rotate`
  - `PdfRenderFlags flags`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L462](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L462)

#### `Render`
```csharp
public static Image Render(
            this IPdfDocument doc,
            int page,
            int width,
            int height
        )
```
- **返回值**：`Image`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument doc`
  - `int page`
  - `int width`
  - `int height`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L476](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L476)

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
- **返回值**：`Image`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument doc`
  - `int page`
  - `int width`
  - `int height`
  - `PdfRotation rotate`
  - `PdfRenderFlags flags`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L486](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L486)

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
- **返回值**：`Image`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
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
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L498](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L498)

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
- **返回值**：`Image`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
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
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L514](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L514)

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
- **返回值**：`Image`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument doc`
  - `int page`
  - `int width`
  - `int height`
  - `RectangleF bounds`
  - `float dpiX`
  - `float dpiY`
  - `PdfRotation rotate`
  - `PdfRenderFlags flags`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L532](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L532)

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
- **返回值**：`Image`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument doc`
  - `int page`
  - `int width`
  - `int height`
  - `PdfRectangle bounds`
  - `float dpiX`
  - `float dpiY`
  - `PdfRotation rotate`
  - `PdfRenderFlags flags`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L547](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L547)

#### `GetPrinter`
```csharp
public static DotPdfium.Printing.IPdfPrintService GetPrinter(this IPdfDocument document)
```
- **返回值**：`DotPdfium.Printing.IPdfPrintService`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument document`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L562](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L562)

#### `GetPrintService`
```csharp
public static DotPdfium.Printing.IPdfPrintService GetPrintService(this IPdfDocument document)
```
- **返回值**：`DotPdfium.Printing.IPdfPrintService`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument document`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L567](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L567)

#### `CreatePrintDocument`
```csharp
public static PrintDocument CreatePrintDocument(this IPdfDocument document)
```
- **返回值**：`PrintDocument`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument document`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L572](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L572)

#### `CreatePrintDocument`
```csharp
public static PrintDocument CreatePrintDocument(this IPdfDocument document, PdfPrintMode printMode)
```
- **返回值**：`PrintDocument`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument document`
  - `PdfPrintMode printMode`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L577](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L577)

#### `CreatePrintDocument`
```csharp
public static PrintDocument CreatePrintDocument(this IPdfDocument document, PdfPrintSettings settings)
```
- **返回值**：`PrintDocument`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument document`
  - `PdfPrintSettings settings`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L582](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L582)

#### `ToDrawingSize`
```csharp
public static SizeF ToDrawingSize(this PdfSize size)
```
- **返回值**：`SizeF`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `PdfSize`)
- **参数说明**：
  - `this PdfSize size`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L591](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L591)

#### `ToPdfSize`
```csharp
public static PdfSize ToPdfSize(this SizeF size)
```
- **返回值**：`PdfSize`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `SizeF`)
- **参数说明**：
  - `this SizeF size`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L592](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L592)

#### `ToDrawingRectangle`
```csharp
public static RectangleF ToDrawingRectangle(this PdfRectangle rect)
```
- **返回值**：`RectangleF`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `PdfRectangle`)
- **参数说明**：
  - `this PdfRectangle rect`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L593](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L593)

#### `ToRectangle`
```csharp
public static RectangleF ToRectangle(this PdfRectangle rect)
```
- **返回值**：`RectangleF`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `PdfRectangle`)
- **参数说明**：
  - `this PdfRectangle rect`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L594](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L594)

#### `ToPdfRectangle`
```csharp
public static PdfRectangle ToPdfRectangle(this RectangleF rect)
```
- **返回值**：`PdfRectangle`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `RectangleF`)
- **参数说明**：
  - `this RectangleF rect`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L597](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L597)

#### `ToDrawingPoint`
```csharp
public static PointF ToDrawingPoint(this PdfPoint pt)
```
- **返回值**：`PointF`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `PdfPoint`)
- **参数说明**：
  - `this PdfPoint pt`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L598](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L598)

#### `ToPointF`
```csharp
public static PointF ToPointF(this PdfPoint pt)
```
- **返回值**：`PointF`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `PdfPoint`)
- **参数说明**：
  - `this PdfPoint pt`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L599](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L599)

#### `ToPoint`
```csharp
public static Point ToPoint(this PdfPoint pt)
```
- **返回值**：`Point`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `PdfPoint`)
- **参数说明**：
  - `this PdfPoint pt`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L600](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L600)

#### `ToPdfPoint`
```csharp
public static PdfPoint ToPdfPoint(this PointF pt)
```
- **返回值**：`PdfPoint`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `PointF`)
- **参数说明**：
  - `this PointF pt`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L601](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L601)

#### `ToDrawingColor`
```csharp
public static Color ToDrawingColor(this PdfColor color)
```
- **返回值**：`Color`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `PdfColor`)
- **参数说明**：
  - `this PdfColor color`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L602](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L602)

#### `ToPdfColor`
```csharp
public static PdfColor ToPdfColor(this Color color)
```
- **返回值**：`PdfColor`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `Color`)
- **参数说明**：
  - `this Color color`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L603](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L603)

#### `GetCharacterIndexAtPosition`
```csharp
public static int GetCharacterIndexAtPosition(this IPdfDocument document, int pageIndex, PointF location, float xTolerance = 4f, float yTolerance = 4f)
```
- **返回值**：`int`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument document`
  - `int pageIndex`
  - `PointF location`
  - `float xTolerance = 4f`
  - `float yTolerance = 4f`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L605](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L605)

#### `GetWordAtPosition`
```csharp
public static bool GetWordAtPosition(this IPdfDocument document, int pageIndex, PointF location, float xTolerance, float yTolerance, out PdfTextSpan span)
```
- **返回值**：`bool`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument document`
  - `int pageIndex`
  - `PointF location`
  - `float xTolerance`
  - `float yTolerance`
  - `out PdfTextSpan span`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L611](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L611)

---

# DotPdfium.Printing.IPdfPrintService

- **程序集**：DotPdfium.Windows
- **命名空间**：DotPdfium.Printing
- **类型**：`interface`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Windows/Printing/IPdfPrintService.cs:L10](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Windows/Printing/IPdfPrintService.cs#L10)
- **继承/实现**：无
- **平台**：windows (条件编译: WINDOWS)
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：Provides printing services for a PDF document on Windows platforms.

## 声明

```csharp
public  interface IPdfPrintService
```

