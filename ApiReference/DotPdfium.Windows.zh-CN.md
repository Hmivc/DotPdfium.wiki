[English](./DotPdfium.Windows) | 简体中文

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
- **源码**：[src/DotPdfium.Windows/PdfPrinter.cs:L16](/src/DotPdfium.Windows/PdfPrinter.cs#L16)
- **继承/实现**：无
- **平台**：windows (条件编译: WINDOWS)
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：PDF 打印服务辅助类。

## 声明

```csharp
public  class PdfPrinter
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfPrinter(string printerName = null)` | Initializes a new instance of the <seealso cref="PdfPrinter"/>, which can be used to print pdf files to the specified printer. | [`L22`](src/DotPdfium.Windows/PdfPrinter.cs#L22) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PageSettings PageSettings` | 获取打印页面设置。 | [`L110`](src/DotPdfium.Windows/PdfPrinter.cs#L110) |
| `public PrinterSettings Settings` | 获取打印机设置。 | [`L115`](src/DotPdfium.Windows/PdfPrinter.cs#L115) |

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
- **XML 摘要**：打印指定的 PDF 文档。
- **是否扩展方法**：否
- **参数说明**：
  - `IPdfDocument pdfDocument`
  - `short copies = 1`
  - `PdfPrintMode printMode = PdfPrintMode.CutMargin`
- **源码**：[src/DotPdfium.Windows/PdfPrinter.cs:L34](/src/DotPdfium.Windows/PdfPrinter.cs#L34)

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
- **源码**：[src/DotPdfium.Windows/PdfPrinter.cs:L57](/src/DotPdfium.Windows/PdfPrinter.cs#L57)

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
- **源码**：[src/DotPdfium.Windows/PdfPrinter.cs:L79](/src/DotPdfium.Windows/PdfPrinter.cs#L79)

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
- **源码**：[src/DotPdfium.Windows/PdfPrinter.cs:L123](/src/DotPdfium.Windows/PdfPrinter.cs#L123)

#### `PrintRawFile`
```csharp
public void PrintRawFile(string path, string documentName, bool paused)
```
- **返回值**：`void`
- **XML 摘要**：直接以原始格式打印指定路径的文件。
- **是否扩展方法**：否
- **参数说明**：
  - `string path`
  - `string documentName`
  - `bool paused`
- **源码**：[src/DotPdfium.Windows/PdfPrinter.cs:L134](/src/DotPdfium.Windows/PdfPrinter.cs#L134)

#### `PrintRawStream`
```csharp
public void PrintRawStream(Stream stream, string documentName, bool paused)
```
- **返回值**：`void`
- **XML 摘要**：直接以原始格式打印指定数据流。
- **是否扩展方法**：否
- **参数说明**：
  - `Stream stream`
  - `string documentName`
  - `bool paused`
- **源码**：[src/DotPdfium.Windows/PdfPrinter.cs:L148](/src/DotPdfium.Windows/PdfPrinter.cs#L148)

#### `PrintRawStream`
```csharp
public void PrintRawStream(Stream stream, string documentName, bool paused, int pagecount)
```
- **返回值**：`void`
- **XML 摘要**：直接以原始格式打印指定数据流与页数。
- **是否扩展方法**：否
- **参数说明**：
  - `Stream stream`
  - `string documentName`
  - `bool paused`
  - `int pagecount`
- **源码**：[src/DotPdfium.Windows/PdfPrinter.cs:L160](/src/DotPdfium.Windows/PdfPrinter.cs#L160)

---

# DotPdfium.PdfPrintMultiplePages

- **程序集**：DotPdfium.Windows
- **命名空间**：DotPdfium
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Windows/PdfPrintMultiplePages.cs:L9](/src/DotPdfium.Windows/PdfPrintMultiplePages.cs#L9)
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
- **源码**：[src/DotPdfium.Windows/PdfPrintSettings.cs:L8](/src/DotPdfium.Windows/PdfPrintSettings.cs#L8)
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
pages on a single page.</param> | [`L42`](src/DotPdfium.Windows/PdfPrintSettings.cs#L42) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfPrintMode Mode` | Gets the mode used to print margins. | [`L29`](src/DotPdfium.Windows/PdfPrintSettings.cs#L29) |
| `public PdfPrintMultiplePages MultiplePages` | Gets configuration for printing multiple PDF pages on a single page. | [`L34`](src/DotPdfium.Windows/PdfPrintSettings.cs#L34) |

---

# DotPdfium.WindowsRenderExtensions

- **程序集**：DotPdfium.Windows
- **命名空间**：DotPdfium
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L26](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L26)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：Windows 平台 GDI/GDI+ PDF 渲染与 HDC 绘制扩展方法。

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
- **XML 摘要**：渲染 。
- **是否扩展方法**：是 (扩展目标: `IPdfPage`)
- **参数说明**：
  - `this IPdfPage page`
  - `Graphics graphics`
  - `float dpiX`
  - `float dpiY`
  - `Rectangle bounds`
  - `PdfRotation rotation`
  - `bool forPrinting`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L40](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L40)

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
- **XML 摘要**：渲染 。
- **是否扩展方法**：是 (扩展目标: `IPdfPage`)
- **参数说明**：
  - `this IPdfPage page`
  - `Graphics graphics`
  - `float dpiX`
  - `float dpiY`
  - `Rectangle bounds`
  - `PdfRotation rotation`
  - `PdfRenderFlags flags`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L70](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L70)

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
- **XML 摘要**：渲染 。
- **是否扩展方法**：是 (扩展目标: `IPdfPage`)
- **参数说明**：
  - `this IPdfPage page`
  - `int width`
  - `int height`
  - `float dpiX`
  - `float dpiY`
  - `bool forPrinting`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L128](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L128)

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
- **XML 摘要**：渲染 。
- **是否扩展方法**：是 (扩展目标: `IPdfPage`)
- **参数说明**：
  - `this IPdfPage page`
  - `int width`
  - `int height`
  - `float dpiX`
  - `float dpiY`
  - `PdfRotation rotate`
  - `PdfRenderFlags flags`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L158](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L158)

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
- **XML 摘要**：渲染 ToBitmap。
- **是否扩展方法**：是 (扩展目标: `IPdfPage`)
- **参数说明**：
  - `this IPdfPage page`
  - `int width`
  - `int height`
  - `float dpiX`
  - `float dpiY`
  - `PdfRotation rotate`
  - `PdfRenderFlags flags`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L182](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L182)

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
- **XML 摘要**：渲染 。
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
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L264](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L264)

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
- **XML 摘要**：渲染 。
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
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L301](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L301)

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
- **XML 摘要**：渲染 。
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
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L335](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L335)

#### `RenderThumbnail`
```csharp
public static Image RenderThumbnail(this IPdfPage page)
```
- **返回值**：`Image`
- **XML 摘要**：渲染 Thumbnail。
- **是否扩展方法**：是 (扩展目标: `IPdfPage`)
- **参数说明**：
  - `this IPdfPage page`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L431](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L431)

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
- **XML 摘要**：添加 Image。
- **是否扩展方法**：是 (扩展目标: `IPdfPage`)
- **参数说明**：
  - `this IPdfPage page`
  - `Image image`
  - `float x`
  - `float y`
  - `float width = 0`
  - `float height = 0`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L463](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L463)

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
- **XML 摘要**：渲染 。
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument doc`
  - `int page`
  - `Graphics graphics`
  - `float dpiX`
  - `float dpiY`
  - `Rectangle bounds`
  - `bool forPrinting`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L502](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L502)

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
- **XML 摘要**：渲染 。
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument doc`
  - `int page`
  - `Graphics graphics`
  - `float dpiX`
  - `float dpiY`
  - `Rectangle bounds`
  - `PdfRenderFlags flags`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L525](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L525)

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
- **XML 摘要**：渲染 。
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument doc`
  - `int page`
  - `float dpiX`
  - `float dpiY`
  - `bool forPrinting`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L547](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L547)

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
- **XML 摘要**：渲染 。
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument doc`
  - `int page`
  - `float dpiX`
  - `float dpiY`
  - `PdfRenderFlags flags`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L569](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L569)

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
- **XML 摘要**：渲染 。
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument doc`
  - `int page`
  - `int width`
  - `int height`
  - `float dpiX`
  - `float dpiY`
  - `bool forPrinting`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L593](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L593)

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
- **XML 摘要**：渲染 。
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument doc`
  - `int page`
  - `int width`
  - `int height`
  - `float dpiX`
  - `float dpiY`
  - `PdfRenderFlags flags`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L617](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L617)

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
- **XML 摘要**：渲染 。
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
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L642](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L642)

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
- **XML 摘要**：渲染 。
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument doc`
  - `int page`
  - `int width`
  - `int height`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L664](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L664)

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
- **XML 摘要**：渲染 。
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument doc`
  - `int page`
  - `int width`
  - `int height`
  - `PdfRotation rotate`
  - `PdfRenderFlags flags`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L684](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L684)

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
- **XML 摘要**：渲染 。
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
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L710](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L710)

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
- **XML 摘要**：渲染 。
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
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L742](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L742)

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
- **XML 摘要**：渲染 。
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
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L773](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L773)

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
- **XML 摘要**：渲染 。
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
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L801](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L801)

#### `GetPrinter`
```csharp
public static DotPdfium.Printing.IPdfPrintService GetPrinter(this IPdfDocument document)
```
- **返回值**：`DotPdfium.Printing.IPdfPrintService`
- **XML 摘要**：获取 Printer。
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument document`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L821](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L821)

#### `GetPrintService`
```csharp
public static DotPdfium.Printing.IPdfPrintService GetPrintService(this IPdfDocument document)
```
- **返回值**：`DotPdfium.Printing.IPdfPrintService`
- **XML 摘要**：获取 PrintService。
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument document`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L831](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L831)

#### `CreatePrintDocument`
```csharp
public static PrintDocument CreatePrintDocument(this IPdfDocument document)
```
- **返回值**：`PrintDocument`
- **XML 摘要**：创建 PrintDocument。
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument document`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L841](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L841)

#### `CreatePrintDocument`
```csharp
public static PrintDocument CreatePrintDocument(this IPdfDocument document, PdfPrintMode printMode)
```
- **返回值**：`PrintDocument`
- **XML 摘要**：创建 PrintDocument。
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument document`
  - `PdfPrintMode printMode`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L852](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L852)

#### `CreatePrintDocument`
```csharp
public static PrintDocument CreatePrintDocument(this IPdfDocument document, PdfPrintSettings settings)
```
- **返回值**：`PrintDocument`
- **XML 摘要**：创建 PrintDocument。
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument document`
  - `PdfPrintSettings settings`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L863](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L863)

#### `ToDrawingSize`
```csharp
public static SizeF ToDrawingSize(this PdfSize size)
```
- **返回值**：`SizeF`
- **XML 摘要**：执行 ToDrawingSize 操作。
- **是否扩展方法**：是 (扩展目标: `PdfSize`)
- **参数说明**：
  - `this PdfSize size`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L877](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L877)

#### `ToPdfSize`
```csharp
public static PdfSize ToPdfSize(this SizeF size)
```
- **返回值**：`PdfSize`
- **XML 摘要**：执行 ToPdfSize 操作。
- **是否扩展方法**：是 (扩展目标: `SizeF`)
- **参数说明**：
  - `this SizeF size`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L883](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L883)

#### `ToDrawingRectangle`
```csharp
public static RectangleF ToDrawingRectangle(this PdfRectangle rect)
```
- **返回值**：`RectangleF`
- **XML 摘要**：执行 ToDrawingRectangle 操作。
- **是否扩展方法**：是 (扩展目标: `PdfRectangle`)
- **参数说明**：
  - `this PdfRectangle rect`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L889](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L889)

#### `ToRectangle`
```csharp
public static RectangleF ToRectangle(this PdfRectangle rect)
```
- **返回值**：`RectangleF`
- **XML 摘要**：执行 ToRectangle 操作。
- **是否扩展方法**：是 (扩展目标: `PdfRectangle`)
- **参数说明**：
  - `this PdfRectangle rect`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L895](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L895)

#### `ToPdfRectangle`
```csharp
public static PdfRectangle ToPdfRectangle(this RectangleF rect)
```
- **返回值**：`PdfRectangle`
- **XML 摘要**：执行 ToPdfRectangle 操作。
- **是否扩展方法**：是 (扩展目标: `RectangleF`)
- **参数说明**：
  - `this RectangleF rect`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L903](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L903)

#### `ToDrawingPoint`
```csharp
public static PointF ToDrawingPoint(this PdfPoint pt)
```
- **返回值**：`PointF`
- **XML 摘要**：执行 ToDrawingPoint 操作。
- **是否扩展方法**：是 (扩展目标: `PdfPoint`)
- **参数说明**：
  - `this PdfPoint pt`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L909](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L909)

#### `ToPointF`
```csharp
public static PointF ToPointF(this PdfPoint pt)
```
- **返回值**：`PointF`
- **XML 摘要**：执行 ToPointF 操作。
- **是否扩展方法**：是 (扩展目标: `PdfPoint`)
- **参数说明**：
  - `this PdfPoint pt`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L915](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L915)

#### `ToPoint`
```csharp
public static Point ToPoint(this PdfPoint pt)
```
- **返回值**：`Point`
- **XML 摘要**：执行 ToPoint 操作。
- **是否扩展方法**：是 (扩展目标: `PdfPoint`)
- **参数说明**：
  - `this PdfPoint pt`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L921](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L921)

#### `ToPdfPoint`
```csharp
public static PdfPoint ToPdfPoint(this PointF pt)
```
- **返回值**：`PdfPoint`
- **XML 摘要**：执行 ToPdfPoint 操作。
- **是否扩展方法**：是 (扩展目标: `PointF`)
- **参数说明**：
  - `this PointF pt`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L927](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L927)

#### `ToDrawingColor`
```csharp
public static Color ToDrawingColor(this PdfColor color)
```
- **返回值**：`Color`
- **XML 摘要**：执行 ToDrawingColor 操作。
- **是否扩展方法**：是 (扩展目标: `PdfColor`)
- **参数说明**：
  - `this PdfColor color`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L933](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L933)

#### `ToPdfColor`
```csharp
public static PdfColor ToPdfColor(this Color color)
```
- **返回值**：`PdfColor`
- **XML 摘要**：执行 ToPdfColor 操作。
- **是否扩展方法**：是 (扩展目标: `Color`)
- **参数说明**：
  - `this Color color`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L939](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L939)

#### `GetCharacterIndexAtPosition`
```csharp
public static int GetCharacterIndexAtPosition(this IPdfDocument document, int pageIndex, PointF location, float xTolerance = 4f, float yTolerance = 4f)
```
- **返回值**：`int`
- **XML 摘要**：获取 CharacterIndexAtPosition。
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument document`
  - `int pageIndex`
  - `PointF location`
  - `float xTolerance = 4f`
  - `float yTolerance = 4f`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L950](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L950)

#### `GetWordAtPosition`
```csharp
public static bool GetWordAtPosition(this IPdfDocument document, int pageIndex, PointF location, float xTolerance, float yTolerance, out PdfTextSpan span)
```
- **返回值**：`bool`
- **XML 摘要**：获取 WordAtPosition。
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument document`
  - `int pageIndex`
  - `PointF location`
  - `float xTolerance`
  - `float yTolerance`
  - `out PdfTextSpan span`
- **源码**：[src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L966](/src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L966)

---

# DotPdfium.Printing.IPdfPrintService

- **程序集**：DotPdfium.Windows
- **命名空间**：DotPdfium.Printing
- **类型**：`interface`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Windows/Printing/IPdfPrintService.cs:L10](/src/DotPdfium.Windows/Printing/IPdfPrintService.cs#L10)
- **继承/实现**：无
- **平台**：windows (条件编译: WINDOWS)
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：Provides printing services for a PDF document on Windows platforms.

## 声明

```csharp
public  interface IPdfPrintService
```

