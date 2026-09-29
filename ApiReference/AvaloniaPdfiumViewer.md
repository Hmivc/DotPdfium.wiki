# AvaloniaPdfiumViewer 公共 API 声明清单

- **程序集**：`AvaloniaPdfiumViewer`
- **目标框架**：`net8.0; net8.0-windows`
- **平台标识**：`cross-platform / windows (conditional)`

---

# AvaloniaPdfiumViewer.AvaloniaPdfViewerCursorMode

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewerCursorMode.cs:L4](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewerCursorMode.cs#L4)
- **继承/实现**：无
- **平台**：cross-platform / windows (conditional)
- **目标框架**：net8.0, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public  enum AvaloniaPdfViewerCursorMode
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `Pan = 0` | `0` | 缺少 XML 文档 | [`L7`](Avalonia/AvaloniaPdfiumViewer/PdfViewerCursorMode.cs#L7) |
| `TextSelection = 1` | `1` | 缺少 XML 文档 | [`L10`](Avalonia/AvaloniaPdfiumViewer/PdfViewerCursorMode.cs#L10) |
| `RegionSelect = 2` | `2` | 缺少 XML 文档 | [`L13`](Avalonia/AvaloniaPdfiumViewer/PdfViewerCursorMode.cs#L13) |

---

# AvaloniaPdfiumViewer.AvaloniaPdfViewerZoomMode

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewerZoomMode.cs:L3](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewerZoomMode.cs#L3)
- **继承/实现**：无
- **平台**：cross-platform / windows (conditional)
- **目标框架**：net8.0, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public  enum AvaloniaPdfViewerZoomMode
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `Custom = 0` | `0` | 缺少 XML 文档 | [`L5`](Avalonia/AvaloniaPdfiumViewer/PdfViewerZoomMode.cs#L5) |
| `ActualSize = 1` | `1` | 缺少 XML 文档 | [`L6`](Avalonia/AvaloniaPdfiumViewer/PdfViewerZoomMode.cs#L6) |
| `FitWidth = 2` | `2` | 缺少 XML 文档 | [`L7`](Avalonia/AvaloniaPdfiumViewer/PdfViewerZoomMode.cs#L7) |
| `FitHeight = 3` | `3` | 缺少 XML 文档 | [`L8`](Avalonia/AvaloniaPdfiumViewer/PdfViewerZoomMode.cs#L8) |
| `FitPage = 4` | `4` | 缺少 XML 文档 | [`L9`](Avalonia/AvaloniaPdfiumViewer/PdfViewerZoomMode.cs#L9) |

---

# AvaloniaPdfiumViewer.IPdfOverlay

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`interface`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/IPdfOverlay.cs:L10](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/IPdfOverlay.cs#L10)
- **继承/实现**：无
- **平台**：cross-platform / windows (conditional)
- **目标框架**：net8.0, net8.0-windows
- **XML 摘要**：Represents an overlay drawn on a PDF page. Implement this interface to add custom marks of
any shape, e.g. text highlights, annotations, crop regions, OCR boxes, object boundaries,
selection screenshots, and similar.

## 声明

```csharp
public  interface IPdfOverlay
```

---

# AvaloniaPdfiumViewer.IPdfPrintService

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`interface`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/IPdfPrintService.cs:L12](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/IPdfPrintService.cs#L12)
- **继承/实现**：无
- **平台**：cross-platform / windows (conditional)
- **目标框架**：net8.0, net8.0-windows
- **XML 摘要**：Cross-platform print service abstraction. The Windows implementation may be based on
<c>System.Drawing.Printing</c>, while Linux/macOS implementations are provided by the host.
The control itself does not depend on any platform-specific printing API.

## 声明

```csharp
public  interface IPdfPrintService
```

---

# AvaloniaPdfiumViewer.PdfBookmarkNode

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfBookmarkNode.cs:L15](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfBookmarkNode.cs#L15)
- **继承/实现**：INotifyPropertyChanged
- **平台**：cross-platform / windows (conditional)
- **目标框架**：net8.0, net8.0-windows
- **XML 摘要**：A lazily-loaded node of the bookmark tree. Only records the title and page index of the
current level; child nodes are loaded on demand when the node is expanded.

## 声明

```csharp
public sealed class PdfBookmarkNode
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfBookmarkNode(IPdfBookmark bookmark)` | 缺少 XML 文档 | [`L22`](Avalonia/AvaloniaPdfiumViewer/PdfBookmarkNode.cs#L22) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public string Title` | 缺少 XML 文档 | [`L33`](Avalonia/AvaloniaPdfiumViewer/PdfBookmarkNode.cs#L33) |
| `public int PageIndex` | 缺少 XML 文档 | [`L36`](Avalonia/AvaloniaPdfiumViewer/PdfBookmarkNode.cs#L36) |
| `public bool HasChildren` | 缺少 XML 文档 | [`L39`](Avalonia/AvaloniaPdfiumViewer/PdfBookmarkNode.cs#L39) |
| `public bool IsExpanded` | Gets or sets the expansion state of the node. Setting it to <see langword="true"/> triggers
on-demand loading of child bookmarks. Driven by <see cref="TreeView"/> through two-way binding. | [`L45`](Avalonia/AvaloniaPdfiumViewer/PdfBookmarkNode.cs#L45) |
| `public IReadOnlyList<PdfBookmarkNode> Children` | 缺少 XML 文档 | [`L60`](Avalonia/AvaloniaPdfiumViewer/PdfBookmarkNode.cs#L60) |

### 事件

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public event PropertyChangedEventHandler? PropertyChanged` | 缺少 XML 文档 | [`L30`](Avalonia/AvaloniaPdfiumViewer/PdfBookmarkNode.cs#L30) |

---

# AvaloniaPdfiumViewer.PdfLinkClickedEventArgs

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfLinkClickedEventArgs.cs:L9](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfLinkClickedEventArgs.cs#L9)
- **继承/实现**：EventArgs
- **平台**：cross-platform / windows (conditional)
- **目标框架**：net8.0, net8.0-windows
- **XML 摘要**：Provides data for the <see cref="PdfViewer.LinkClicked"/> event.

## 声明

```csharp
public sealed class PdfLinkClickedEventArgs
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfLinkClickedEventArgs(IPdfPageLink link)` | 缺少 XML 文档 | [`L11`](Avalonia/AvaloniaPdfiumViewer/PdfLinkClickedEventArgs.cs#L11) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public IPdfPageLink Link` | 缺少 XML 文档 | [`L17`](Avalonia/AvaloniaPdfiumViewer/PdfLinkClickedEventArgs.cs#L17) |
| `public bool Handled` | Gets or sets a value indicating whether the link click has been handled by a subscriber.
When <see langword="true"/>, the control will not perform the default behavior
(internal page navigation or opening an external link). | [`L24`](Avalonia/AvaloniaPdfiumViewer/PdfLinkClickedEventArgs.cs#L24) |

---

# AvaloniaPdfiumViewer.PdfMouseWheelMode

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfMouseWheelMode.cs:L4](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfMouseWheelMode.cs#L4)
- **继承/实现**：无
- **平台**：cross-platform / windows (conditional)
- **目标框架**：net8.0, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public  enum PdfMouseWheelMode
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `PanAndZoom = 0` | `0` | 缺少 XML 文档 | [`L7`](Avalonia/AvaloniaPdfiumViewer/PdfMouseWheelMode.cs#L7) |
| `Pan = 1` | `1` | 缺少 XML 文档 | [`L10`](Avalonia/AvaloniaPdfiumViewer/PdfMouseWheelMode.cs#L10) |
| `Zoom = 2` | `2` | 缺少 XML 文档 | [`L13`](Avalonia/AvaloniaPdfiumViewer/PdfMouseWheelMode.cs#L13) |

---

# AvaloniaPdfiumViewer.PdfOverlayRenderContext

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs:L11](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs#L11)
- **继承/实现**：无
- **平台**：cross-platform / windows (conditional)
- **目标框架**：net8.0, net8.0-windows
- **XML 摘要**：The render context supplied to <see cref="IPdfOverlay.Render"/>, containing the current page
index and the ability to convert PDF coordinates to screen coordinates, so custom overlays
can draw correctly without directly depending on the page control.

## 声明

```csharp
public sealed class PdfOverlayRenderContext
```

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public int PageIndex` | 缺少 XML 文档 | [`L22`](Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs#L22) |
| `public double Scale` | 缺少 XML 文档 | [`L25`](Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs#L25) |

### 方法

#### `PointFromPdf`
```csharp
public Point PointFromPdf(PdfPagePoint point)
```
- **返回值**：`Point`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `PdfPagePoint point`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs:L28](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs#L28)

#### `PointFromPdf`
```csharp
public Point PointFromPdf(PdfPoint point)
```
- **返回值**：`Point`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `PdfPoint point`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs:L31](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs#L31)

#### `BoundsFromPdf`
```csharp
public Rect BoundsFromPdf(PdfPageRectangle bounds)
```
- **返回值**：`Rect`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `PdfPageRectangle bounds`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs:L34](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs#L34)

#### `BoundsFromPdf`
```csharp
public Rect BoundsFromPdf(PdfRectangle bounds)
```
- **返回值**：`Rect`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `PdfRectangle bounds`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs:L37](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs#L37)

---

# AvaloniaPdfiumViewer.PdfPageView

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs:L10](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L10)
- **继承/实现**：Control
- **平台**：cross-platform / windows (conditional)
- **目标框架**：net8.0, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public sealed class PdfPageView
```

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfPageViewModel? PageModel` | 缺少 XML 文档 | [`L37`](Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L37) |
| `public double Zoom` | 缺少 XML 文档 | [`L43`](Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L43) |

### 方法

#### `Render`
```csharp
public override void Render(DrawingContext context)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `DrawingContext context`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs:L90](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L90)

#### `MeasureOverride`
```csharp
protected override Size MeasureOverride(Size availableSize)
```
- **返回值**：`Size`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `Size availableSize`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs:L257](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L257)

#### `OnPointerPressed`
```csharp
protected override void OnPointerPressed(PointerPressedEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `PointerPressedEventArgs e`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs:L268](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L268)

#### `OnPointerMoved`
```csharp
protected override void OnPointerMoved(PointerEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `PointerEventArgs e`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs:L318](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L318)

#### `OnPointerReleased`
```csharp
protected override void OnPointerReleased(PointerReleasedEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `PointerReleasedEventArgs e`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs:L422](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L422)

#### `OnPointerCaptureLost`
```csharp
protected override void OnPointerCaptureLost(PointerCaptureLostEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `PointerCaptureLostEventArgs e`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs:L460](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L460)

#### `OnDoubleTapped`
```csharp
protected override void OnDoubleTapped(TappedEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `TappedEventArgs e`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs:L472](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L472)

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `public static readonly StyledProperty<PdfPageViewModel?> PageModelProperty` | `AvaloniaProperty.Register<PdfPageView, PdfPageViewModel?>(nameof(PageModel))` | 缺少 XML 文档 | [`L29`](Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L29) |
| `public static readonly StyledProperty<double> ZoomProperty` | `AvaloniaProperty.Register<
        PdfPageView,
        double
    >(nameof(Zoom), 1d)` | 缺少 XML 文档 | [`L32`](Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L32) |

---

# AvaloniaPdfiumViewer.PdfPageViewModel

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs:L12](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs#L12)
- **继承/实现**：INotifyPropertyChanged, IDisposable
- **平台**：cross-platform / windows (conditional)
- **目标框架**：net8.0, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public sealed class PdfPageViewModel
```

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public IPdfPage PdfPage` | 缺少 XML 文档 | [`L36`](Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs#L36) |
| `public int PageIndex` | 缺少 XML 文档 | [`L38`](Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs#L38) |
| `public double PageWidth` | 缺少 XML 文档 | [`L43`](Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs#L43) |
| `public double PageHeight` | 缺少 XML 文档 | [`L45`](Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs#L45) |
| `public Bitmap? Image` | 缺少 XML 文档 | [`L47`](Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs#L47) |
| `public bool IsRendering` | 缺少 XML 文档 | [`L62`](Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs#L62) |
| `public int SelectionVersion` | 缺少 XML 文档 | [`L77`](Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs#L77) |

### 方法

#### `Dispose`
```csharp
public void Dispose()
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs:L259](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs#L259)

### 事件

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public event PropertyChangedEventHandler? PropertyChanged` | 缺少 XML 文档 | [`L265`](Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs#L265) |

---

# AvaloniaPdfiumViewer.PdfPasswordRequiredEventArgs

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfPasswordRequiredEventArgs.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfPasswordRequiredEventArgs.cs#L8)
- **继承/实现**：EventArgs
- **平台**：cross-platform / windows (conditional)
- **目标框架**：net8.0, net8.0-windows
- **XML 摘要**：Provides data for the <see cref="PdfViewer.PasswordRequired"/> event.
A subscriber can call <see cref="SetPassword"/> to submit a password and continue loading,
or call <see cref="Cancel"/> to cancel loading.

## 声明

```csharp
public sealed class PdfPasswordRequiredEventArgs
```

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public string? AttemptedPassword` | 缺少 XML 文档 | [`L19`](Avalonia/AvaloniaPdfiumViewer/PdfPasswordRequiredEventArgs.cs#L19) |

### 方法

#### `SetPassword`
```csharp
public void SetPassword(string password)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `string password`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfPasswordRequiredEventArgs.cs:L25](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfPasswordRequiredEventArgs.cs#L25)

#### `Cancel`
```csharp
public void Cancel()
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfPasswordRequiredEventArgs.cs:L28](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfPasswordRequiredEventArgs.cs#L28)

---

# AvaloniaPdfiumViewer.PdfPointerEventArgs

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfPointerEventArgs.cs:L10](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfPointerEventArgs.cs#L10)
- **继承/实现**：EventArgs
- **平台**：cross-platform / windows (conditional)
- **目标框架**：net8.0, net8.0-windows
- **XML 摘要**：Provides data for the <see cref="PdfViewer.PdfPointerMoved"/> event,
continuously reporting the current PDF coordinates while the mouse moves over a page.

## 声明

```csharp
public sealed class PdfPointerEventArgs
```

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfPagePoint Point` | 缺少 XML 文档 | [`L19`](Avalonia/AvaloniaPdfiumViewer/PdfPointerEventArgs.cs#L19) |
| `public Point ViewportPoint` | 缺少 XML 文档 | [`L22`](Avalonia/AvaloniaPdfiumViewer/PdfPointerEventArgs.cs#L22) |

---

# AvaloniaPdfiumViewer.PdfPrintOptions

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfPrintOptions.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfPrintOptions.cs#L8)
- **继承/实现**：无
- **平台**：cross-platform / windows (conditional)
- **目标框架**：net8.0, net8.0-windows
- **XML 摘要**：Options for a print request: page range, print mode, and target printer.

## 声明

```csharp
public sealed class PdfPrintOptions
```

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public int FromPage` | 缺少 XML 文档 | [`L11`](Avalonia/AvaloniaPdfiumViewer/PdfPrintOptions.cs#L11) |
| `public int ToPage` | 缺少 XML 文档 | [`L14`](Avalonia/AvaloniaPdfiumViewer/PdfPrintOptions.cs#L14) |
| `public PdfPrintMode Mode` | 缺少 XML 文档 | [`L17`](Avalonia/AvaloniaPdfiumViewer/PdfPrintOptions.cs#L17) |
| `public string? PrinterName` | 缺少 XML 文档 | [`L20`](Avalonia/AvaloniaPdfiumViewer/PdfPrintOptions.cs#L20) |

---

# AvaloniaPdfiumViewer.PdfPrintServices

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/Printing/PdfPrintServices.cs:L7](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/Printing/PdfPrintServices.cs#L7)
- **继承/实现**：无
- **平台**：cross-platform / windows (conditional) (条件编译: WINDOWS)
- **目标框架**：net8.0, net8.0-windows
- **XML 摘要**：Factory for platform-specific print services.

## 声明

```csharp
public static class PdfPrintServices
```

### 方法

#### `CreateWindows`
```csharp
public static IPdfPrintService CreateWindows()
```
- **返回值**：`IPdfPrintService`
- **XML 摘要**：Creates a Windows print service backed by <c>System.Drawing.Printing</c>.
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/Printing/PdfPrintServices.cs:L12](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/Printing/PdfPrintServices.cs#L12)

---

# AvaloniaPdfiumViewer.PdfRectangleOverlay

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs:L11](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L11)
- **继承/实现**：IPdfOverlay
- **平台**：cross-platform / windows (conditional)
- **目标框架**：net8.0, net8.0-windows
- **XML 摘要**：Rectangle overlay usable for text highlighting, annotation marks, crop regions, OCR text
boxes, selection screenshots, and similar scenarios. Supports fill and border;
<see cref="Bounds"/> is in PDF user space coordinates (Y-axis up).

## 声明

```csharp
public sealed class PdfRectangleOverlay
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfRectangleOverlay(int page, PdfRectangle bounds)         : this(page, bounds, null, null, 1d)` | 缺少 XML 文档 | [`L13`](Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L13) |
| `public PdfRectangleOverlay(int page, PdfRectangle bounds, Color? fill, Color? border, double borderThickness = 1d)` | 缺少 XML 文档 | [`L18`](Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L18) |
| `public PdfRectangleOverlay(PdfPageRectangle pageBounds, Color? fill = null, Color? border = null, double borderThickness = 1d)         : this(pageBounds.Page, pageBounds.Bounds, fill, border, borderThickness)` | 缺少 XML 文档 | [`L27`](Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L27) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public int Page` | 缺少 XML 文档 | [`L32`](Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L32) |
| `public PdfRectangle Bounds` | 缺少 XML 文档 | [`L35`](Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L35) |
| `public Color? Fill` | 缺少 XML 文档 | [`L38`](Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L38) |
| `public Color? Border` | 缺少 XML 文档 | [`L41`](Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L41) |
| `public double BorderThickness` | 缺少 XML 文档 | [`L44`](Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L44) |
| `public object? Tag` | 缺少 XML 文档 | [`L47`](Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L47) |

### 方法

#### `Render`
```csharp
public void Render(DrawingContext context, PdfOverlayRenderContext renderContext)
```
- **返回值**：`void`
- **XML 摘要**：<inheritdoc />
- **是否扩展方法**：否
- **参数说明**：
  - `DrawingContext context`
  - `PdfOverlayRenderContext renderContext`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs:L50](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L50)

---

# AvaloniaPdfiumViewer.PdfRegionSelectedEventArgs

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfRegionSelectedEventArgs.cs:L9](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfRegionSelectedEventArgs.cs#L9)
- **继承/实现**：EventArgs
- **平台**：cross-platform / windows (conditional)
- **目标框架**：net8.0, net8.0-windows
- **XML 摘要**：Provides data for the <see cref="PdfViewer.RegionSelected"/> event.
Raised after the user finishes a region selection in region-select mode.

## 声明

```csharp
public sealed class PdfRegionSelectedEventArgs
```

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfPageRectangle Bounds` | 缺少 XML 文档 | [`L17`](Avalonia/AvaloniaPdfiumViewer/PdfRegionSelectedEventArgs.cs#L17) |

---

# AvaloniaPdfiumViewer.PdfSelectionOverlay

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs:L14](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs#L14)
- **继承/实现**：IPdfOverlay
- **平台**：cross-platform / windows (conditional)
- **目标框架**：net8.0, net8.0-windows
- **XML 摘要**：Object selection-box overlay: in addition to a rectangle, draws control handles at the
four corners and four edge midpoints, useful for page-object selection and move/scale/rotate
visual feedback. The host implements handle drag interaction itself using the coordinate
conversion APIs such as <see cref="PdfViewer.PointToPdf(Point)"/> and
<see cref="PdfViewer.BoundsFromPdf(PdfPageRectangle)"/>.

## 声明

```csharp
public sealed class PdfSelectionOverlay
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfSelectionOverlay(int page, PdfRectangle bounds)         : this(page, bounds, Colors.DodgerBlue, 1d)` | 缺少 XML 文档 | [`L16`](Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs#L16) |
| `public PdfSelectionOverlay(int page, PdfRectangle bounds, Color color, double borderThickness = 1d)` | 缺少 XML 文档 | [`L21`](Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs#L21) |
| `public PdfSelectionOverlay(PdfPageRectangle pageBounds, Color? color = null, double borderThickness = 1d)         : this(pageBounds.Page, pageBounds.Bounds, color ?? Colors.DodgerBlue, borderThickness)` | 缺少 XML 文档 | [`L29`](Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs#L29) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public int Page` | 缺少 XML 文档 | [`L34`](Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs#L34) |
| `public PdfRectangle Bounds` | 缺少 XML 文档 | [`L37`](Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs#L37) |
| `public Color Color` | 缺少 XML 文档 | [`L40`](Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs#L40) |
| `public double BorderThickness` | 缺少 XML 文档 | [`L43`](Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs#L43) |
| `public object? Tag` | 缺少 XML 文档 | [`L46`](Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs#L46) |

### 方法

#### `Render`
```csharp
public void Render(DrawingContext context, PdfOverlayRenderContext renderContext)
```
- **返回值**：`void`
- **XML 摘要**：<inheritdoc />
- **是否扩展方法**：否
- **参数说明**：
  - `DrawingContext context`
  - `PdfOverlayRenderContext renderContext`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs:L49](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs#L49)

---

# AvaloniaPdfiumViewer.PdfViewer

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L25](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L25)
- **继承/实现**：TemplatedControl, IDisposable, INotifyPropertyChanged
- **平台**：cross-platform / windows (conditional)
- **目标框架**：net8.0, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public sealed class PdfViewer
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfViewer()` | 缺少 XML 文档 | [`L404`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L404) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public IPdfDocument? Document` | 缺少 XML 文档 | [`L205`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L205) |
| `public int Page` | 缺少 XML 文档 | [`L211`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L211) |
| `public int PageCount` | 缺少 XML 文档 | [`L217`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L217) |
| `public double Zoom` | 缺少 XML 文档 | [`L219`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L219) |
| `public double ZoomMin` | 缺少 XML 文档 | [`L226`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L226) |
| `public double ZoomMax` | 缺少 XML 文档 | [`L233`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L233) |
| `public double ZoomFactor` | 缺少 XML 文档 | [`L240`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L240) |
| `public PdfMouseWheelMode MouseWheelMode` | 缺少 XML 文档 | [`L247`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L247) |
| `public string? DefaultPrinter` | 缺少 XML 文档 | [`L254`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L254) |
| `public PdfPrintMode DefaultPrintMode` | 缺少 XML 文档 | [`L261`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L261) |
| `public IPdfPrintService? PrintService` | Gets or sets the cross-platform print service. Once set, <see cref="Print()"/> delegates
to this service; when <see langword="null"/> it falls back to raising the
<see cref="PrintRequested"/> event (handled by the host). | [`L272`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L272) |
| `public AvaloniaPdfViewerZoomMode ZoomMode` | 缺少 XML 文档 | [`L274`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L274) |
| `public PdfRenderFlags RenderFlags` | 缺少 XML 文档 | [`L280`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L280) |
| `public bool ShowToolbar` | 缺少 XML 文档 | [`L286`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L286) |
| `public double PageSpacing` | 缺少 XML 文档 | [`L292`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L292) |
| `public bool ShowBookmarks` | 缺少 XML 文档 | [`L299`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L299) |
| `public AvaloniaPdfViewerCursorMode CursorMode` | 缺少 XML 文档 | [`L306`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L306) |
| `public bool PanningEnabled` | 缺少 XML 文档 | [`L313`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L313) |
| `public IReadOnlyList<PdfBookmarkNode> Bookmarks` | 缺少 XML 文档 | [`L320`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L320) |
| `public ObservableCollection<IPdfOverlay> Overlays` | Gets the overlay collection. You can add <see cref="PdfRectangleOverlay"/>, <see cref="PdfSelectionOverlay"/>
and similar types to highlight search results, custom annotations, review regions, OCR text boxes,
page-object boundaries, region screenshots, and so on. Changes to the collection automatically trigger a redraw. | [`L327`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L327) |
| `public bool HasBookmarks` | 缺少 XML 文档 | [`L330`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L330) |
| `public bool OpenExternalLinks` | Gets or sets a value indicating whether the control automatically launches the browser when an
external (URI/Web) link is clicked. The default is <see langword="false"/>, meaning external links
are only delivered to the host via the <see cref="LinkClicked"/> event and the control itself
does not launch any external program. | [`L338`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L338) |
| `public bool IsLoading` | 缺少 XML 文档 | [`L340`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L340) |
| `public Exception? LoadError` | 缺少 XML 文档 | [`L342`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L342) |
| `public ICommand SaveCommand` | 缺少 XML 文档 | [`L349`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L349) |
| `public ICommand PrintCommand` | 缺少 XML 文档 | [`L350`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L350) |
| `public ICommand ZoomInCommand` | 缺少 XML 文档 | [`L351`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L351) |
| `public ICommand ZoomOutCommand` | 缺少 XML 文档 | [`L352`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L352) |
| `public ICommand CopyCommand` | 缺少 XML 文档 | [`L353`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L353) |
| `public bool IsTextSelected` | 缺少 XML 文档 | [`L616`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L616) |
| `public string? SelectedText` | 缺少 XML 文档 | [`L619`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L619) |
| `public int SearchMatchCount` | 缺少 XML 文档 | [`L774`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L774) |
| `public int SearchCurrentIndex` | 缺少 XML 文档 | [`L777`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L777) |

### 方法

#### `ZoomIn`
```csharp
public void ZoomIn()
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L456](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L456)

#### `ZoomOut`
```csharp
public void ZoomOut()
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L463](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L463)

#### `GoToPreviousPage`
```csharp
public void GoToPreviousPage()
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L492](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L492)

#### `GoToNextPage`
```csharp
public void GoToNextPage()
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L495](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L495)

#### `ActualSize`
```csharp
public void ActualSize()
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L498](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L498)

#### `FitWidth`
```csharp
public void FitWidth()
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L505](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L505)

#### `FitHeight`
```csharp
public void FitHeight()
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L508](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L508)

#### `FitPage`
```csharp
public void FitPage()
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L511](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L511)

#### `RotateClockwise`
```csharp
public void RotateClockwise()
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L514](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L514)

#### `Save`
```csharp
public void Save(string path)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `string path`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L529](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L529)

#### `Save`
```csharp
public void Save()
```
- **返回值**：`void`
- **XML 摘要**：Raises the save request. The subscriber saves if it provides a save path.
Used by the toolbar "Save" button: the host handles the file picker dialog.
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L538](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L538)

#### `Print`
```csharp
public void Print()
```
- **返回值**：`void`
- **XML 摘要**：Prints the current document. If <see cref="PrintService"/> is set, delegates to the print
service; otherwise raises the <see cref="PrintRequested"/> event for the host to provide
the printing implementation.
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L550](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L550)

#### `PrintRange`
```csharp
public void PrintRange(int fromPage, int toPage)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `int fromPage`
  - `int toPage`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L565](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L565)

#### `CopySelectionAsync`
```csharp
public async Task CopySelectionAsync()
```
- **返回值**：`Task`
- **XML 摘要**：Writes the currently selected text to the system clipboard.
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L651](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L651)

#### `CopySelection`
```csharp
public void CopySelection()
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L663](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L663)

#### `SelectAll`
```csharp
public void SelectAll()
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L666](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L666)

#### `DeSelectAll`
```csharp
public void DeSelectAll()
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L684](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L684)

#### `SearchAsync`
```csharp
public async Task<bool> SearchAsync(string text, bool matchCase, bool wholeWord)
```
- **返回值**：`Task<bool>`
- **XML 摘要**：Searches the whole document for the specified text. Searching and page rendering run serially
through the PDFium serial queue (<see cref="RenderGate"/>) to avoid accessing the same document
concurrently. Returns whether any match was found.
- **是否扩展方法**：否
- **参数说明**：
  - `string text`
  - `bool matchCase`
  - `bool wholeWord`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L784](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L784)

#### `FindNext`
```csharp
public bool FindNext()
```
- **返回值**：`bool`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L839](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L839)

#### `FindPrevious`
```csharp
public bool FindPrevious()
```
- **返回值**：`bool`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L842](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L842)

#### `ClearSearch`
```csharp
public void ClearSearch()
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L845](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L845)

#### `OnApplyTemplate`
```csharp
protected override void OnApplyTemplate(TemplateAppliedEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `TemplateAppliedEventArgs e`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L985](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L985)

#### `LoadAsync`
```csharp
public Task LoadAsync(string path, string? password = null)
```
- **返回值**：`Task`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `string path`
  - `string? password = null`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1022](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1022)

#### `LoadAsync`
```csharp
public Task LoadAsync(Stream stream, string? password = null)
```
- **返回值**：`Task`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `Stream stream`
  - `string? password = null`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1025](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1025)

#### `CloseDocument`
```csharp
public void CloseDocument()
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1028](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1028)

#### `NavigateToPage`
```csharp
public void NavigateToPage(int index)
```
- **返回值**：`void`
- **XML 摘要**：Programmatic navigation to the specified page: updates <see cref="Page"/> and scrolls to that page.
Suitable for page-turn commands, bookmark jumps, internal link navigation, and similar active navigation scenarios.
- **是否扩展方法**：否
- **参数说明**：
  - `int index`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1235](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1235)

#### `GetPageBounds`
```csharp
public Rect GetPageBounds(int page)
```
- **返回值**：`Rect`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `int page`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1315](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1315)

#### `GetPageViewportBounds`
```csharp
public Rect GetPageViewportBounds(int page)
```
- **返回值**：`Rect`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `int page`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1325](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1325)

#### `BoundsToPdf`
```csharp
public PdfPageRectangle BoundsToPdf(Rect bounds)
```
- **返回值**：`PdfPageRectangle`
- **XML 摘要**：Converts a viewport-coordinate rectangle to a PDF page rectangle (PDF user space, Y-axis up).
Returns <see cref="PdfPageRectangle.Empty"/> when the rectangle is not on any page.
- **是否扩展方法**：否
- **参数说明**：
  - `Rect bounds`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1340](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1340)

#### `TryGetRenderedPage`
```csharp
public bool TryGetRenderedPage(int page, out Bitmap? bitmap)
```
- **返回值**：`bool`
- **XML 摘要**：Attempts to get the currently cached rendered bitmap for the specified page; returns
<see langword="false"/> when the page has not been rendered or has been released.
- **是否扩展方法**：否
- **参数说明**：
  - `int page`
  - `out Bitmap? bitmap`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1360](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1360)

#### `PointToPdf`
```csharp
public PdfPagePoint PointToPdf(Point point)
```
- **返回值**：`PdfPagePoint`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `Point point`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1373](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1373)

#### `PointFromPdf`
```csharp
public Point PointFromPdf(PdfPagePoint point)
```
- **返回值**：`Point`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `PdfPagePoint point`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1418](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1418)

#### `BoundsFromPdf`
```csharp
public Rect BoundsFromPdf(PdfPageRectangle bounds)
```
- **返回值**：`Rect`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `PdfPageRectangle bounds`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1439](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1439)

#### `ScrollIntoView`
```csharp
public void ScrollIntoView(PdfPageRectangle bounds)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `PdfPageRectangle bounds`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1511](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1511)

#### `GetBoundedTextAsync`
```csharp
public async Task<string> GetBoundedTextAsync(PdfPageRectangle bounds)
```
- **返回值**：`Task<string>`
- **XML 摘要**：OCR text extraction: extracts the text within the specified PDF user space region.
The region uses point coordinates with a bottom-left origin and Y axis up, consistent with what
<see cref="RegionSelected"/> reports.
- **是否扩展方法**：否
- **参数说明**：
  - `PdfPageRectangle bounds`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1596](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1596)

#### `RenderRegionAsync`
```csharp
public async Task<Stream?> RenderRegionAsync(PdfPageRectangle bounds, float dpiX, float dpiY)
```
- **返回值**：`Task<Stream?>`
- **XML 摘要**：Region screenshot: renders the specified region into a PNG image stream (cross-platform).
The region uses PDF user space coordinates (bottom-left origin, Y axis up).
- **是否扩展方法**：否
- **参数说明**：
  - `PdfPageRectangle bounds`
  - `float dpiX`
  - `float dpiY`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1616](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1616)

#### `OnPointerPressed`
```csharp
protected override void OnPointerPressed(PointerPressedEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `PointerPressedEventArgs e`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1805](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1805)

#### `OnPointerMoved`
```csharp
protected override void OnPointerMoved(PointerEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `PointerEventArgs e`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1820](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1820)

#### `OnPointerReleased`
```csharp
protected override void OnPointerReleased(PointerReleasedEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `PointerReleasedEventArgs e`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1835](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1835)

#### `OnPointerCaptureLost`
```csharp
protected override void OnPointerCaptureLost(PointerCaptureLostEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `PointerCaptureLostEventArgs e`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1848](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1848)

#### `OnKeyDown`
```csharp
protected override void OnKeyDown(KeyEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `KeyEventArgs e`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1858](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1858)

#### `OnDetachedFromLogicalTree`
```csharp
protected override void OnDetachedFromLogicalTree(LogicalTreeAttachmentEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `LogicalTreeAttachmentEventArgs e`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1982](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1982)

#### `Dispose`
```csharp
public void Dispose()
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L2011](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L2011)

### 事件

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public event EventHandler? DocumentLoaded` | 缺少 XML 文档 | [`L355`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L355) |
| `public event EventHandler<Exception>? DocumentLoadFailed` | 缺少 XML 文档 | [`L356`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L356) |
| `public event EventHandler? PageChanged` | 缺少 XML 文档 | [`L357`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L357) |
| `public event EventHandler? ZoomChanged` | 缺少 XML 文档 | [`L358`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L358) |
| `public event EventHandler<PdfLinkClickedEventArgs>? LinkClicked` | 缺少 XML 文档 | [`L361`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L361) |
| `public event EventHandler<PdfPasswordRequiredEventArgs>? PasswordRequired` | Raised when loading a password-protected document that is missing or has the wrong password.
A subscriber should show a password prompt and call <see cref="PdfPasswordRequiredEventArgs.SetPassword"/>
or <see cref="PdfPasswordRequiredEventArgs.Cancel"/>. The control library itself does not force any dialog to appear. | [`L368`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L368) |
| `public event EventHandler? SearchRequested` | 缺少 XML 文档 | [`L371`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L371) |
| `public event EventHandler<PdfRegionSelectedEventArgs>? RegionSelected` | Raised after the user finishes a region selection in region-select mode (<see cref="PdfViewerCursorMode.RegionSelect"/>).
The host can combine it with <see cref="GetBoundedTextAsync(PdfRectangle)"/> or
<see cref="RenderRegionAsync(PdfRectangle, float, float)"/> to perform OCR text extraction or region screenshots. | [`L378`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L378) |
| `public event EventHandler<PdfPointerEventArgs>? PdfPointerMoved` | Raised continuously while the mouse moves over a page, reporting the current PDF coordinates.
Useful for coordinate display, measurement, annotation positioning and status bars. | [`L384`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L384) |
| `public event EventHandler? SaveRequested` | 缺少 XML 文档 | [`L607`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L607) |
| `public event EventHandler? PrintRequested` | 缺少 XML 文档 | [`L610`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L610) |
| `public event EventHandler<PrintFailedEventArgs>? PrintFailed` | 缺少 XML 文档 | [`L613`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L613) |
| `public event PropertyChangedEventHandler? PropertyChanged` | 缺少 XML 文档 | [`L2025`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L2025) |

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `public static readonly StyledProperty<IPdfDocument?> DocumentProperty` | `AvaloniaProperty.Register<PdfViewer, IPdfDocument?>(nameof(Document))` | 缺少 XML 文档 | [`L95`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L95) |
| `public static readonly StyledProperty<int> PageProperty` | `AvaloniaProperty.Register<
        PdfViewer,
        int
    >(
        nameof(Page),
        0,
        coerce: (viewer, value) =>
            Math.Clamp(value, 0, Math.Max(0, ((PdfViewer)viewer).PageCount - 1))
    )` | 缺少 XML 文档 | [`L98`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L98) |
| `public static readonly DirectProperty<PdfViewer, int> PageCountProperty` | `AvaloniaProperty.RegisterDirect<PdfViewer, int>(nameof(PageCount), o => o.PageCount)` | 缺少 XML 文档 | [`L108`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L108) |
| `public static readonly StyledProperty<double> ZoomProperty` | `AvaloniaProperty.Register<
        PdfViewer,
        double
    >(
        nameof(Zoom),
        1d,
        coerce: (o, value) => Math.Clamp(value, ((PdfViewer)o).ZoomMin, ((PdfViewer)o).ZoomMax)
    )` | 缺少 XML 文档 | [`L111`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L111) |
| `public static readonly StyledProperty<double> ZoomMinProperty` | `AvaloniaProperty.Register<
        PdfViewer,
        double
    >(nameof(ZoomMin), 0.1d)` | 缺少 XML 文档 | [`L120`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L120) |
| `public static readonly StyledProperty<double> ZoomMaxProperty` | `AvaloniaProperty.Register<
        PdfViewer,
        double
    >(nameof(ZoomMax), 8d)` | 缺少 XML 文档 | [`L125`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L125) |
| `public static readonly StyledProperty<double> ZoomFactorProperty` | `AvaloniaProperty.Register<
        PdfViewer,
        double
    >(nameof(ZoomFactor), 1.25d)` | 缺少 XML 文档 | [`L130`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L130) |
| `public static readonly StyledProperty<PdfMouseWheelMode> MouseWheelModeProperty` | `AvaloniaProperty.Register<PdfViewer, PdfMouseWheelMode>(
            nameof(MouseWheelMode),
            PdfMouseWheelMode.PanAndZoom
        )` | 缺少 XML 文档 | [`L135`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L135) |
| `public static readonly StyledProperty<string?> DefaultPrinterProperty` | `AvaloniaProperty.Register<PdfViewer, string?>(nameof(DefaultPrinter))` | 缺少 XML 文档 | [`L141`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L141) |
| `public static readonly StyledProperty<PdfPrintMode> DefaultPrintModeProperty` | `AvaloniaProperty.Register<PdfViewer, PdfPrintMode>(
            nameof(DefaultPrintMode),
            PdfPrintMode.CutMargin
        )` | 缺少 XML 文档 | [`L144`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L144) |
| `public static readonly StyledProperty<AvaloniaPdfViewerZoomMode> ZoomModeProperty` | `AvaloniaProperty.Register<PdfViewer, AvaloniaPdfViewerZoomMode>(
            nameof(ZoomMode),
            AvaloniaPdfViewerZoomMode.FitPage
        )` | 缺少 XML 文档 | [`L150`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L150) |
| `public static readonly StyledProperty<PdfRenderFlags> RenderFlagsProperty` | `AvaloniaProperty.Register<PdfViewer, PdfRenderFlags>(
            nameof(RenderFlags),
            PdfRenderFlags.Annotations | PdfRenderFlags.LcdText
        )` | 缺少 XML 文档 | [`L156`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L156) |
| `public static readonly StyledProperty<bool> ShowToolbarProperty` | `AvaloniaProperty.Register<
        PdfViewer,
        bool
    >(nameof(ShowToolbar), true)` | 缺少 XML 文档 | [`L162`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L162) |
| `public static readonly StyledProperty<double> PageSpacingProperty` | `AvaloniaProperty.Register<
        PdfViewer,
        double
    >(nameof(PageSpacing), 12d)` | 缺少 XML 文档 | [`L167`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L167) |
| `public static readonly StyledProperty<bool> ShowBookmarksProperty` | `AvaloniaProperty.Register<
        PdfViewer,
        bool
    >(nameof(ShowBookmarks), false)` | 缺少 XML 文档 | [`L172`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L172) |
| `public static readonly StyledProperty<AvaloniaPdfViewerCursorMode> CursorModeProperty` | `AvaloniaProperty.Register<PdfViewer, AvaloniaPdfViewerCursorMode>(
            nameof(CursorMode),
            AvaloniaPdfViewerCursorMode.Pan
        )` | 缺少 XML 文档 | [`L177`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L177) |
| `public static readonly StyledProperty<bool> PanningEnabledProperty` | `AvaloniaProperty.Register<
        PdfViewer,
        bool
    >(nameof(PanningEnabled), true)` | 缺少 XML 文档 | [`L183`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L183) |
| `public static readonly DirectProperty<         PdfViewer,         IReadOnlyList<PdfBookmarkNode>?     > BookmarksProperty` | `AvaloniaProperty.RegisterDirect<
        PdfViewer,
        IReadOnlyList<PdfBookmarkNode>?
    >(nameof(Bookmarks), o => o.Bookmarks)` | 缺少 XML 文档 | [`L191`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L191) |
| `public static readonly DirectProperty<PdfViewer, bool> HasBookmarksProperty` | `AvaloniaProperty.RegisterDirect<PdfViewer, bool>(nameof(HasBookmarks), o => o.HasBookmarks)` | 缺少 XML 文档 | [`L196`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L196) |
| `public static readonly DirectProperty<PdfViewer, bool> IsLoadingProperty` | `AvaloniaProperty.RegisterDirect<PdfViewer, bool>(nameof(IsLoading), o => o.IsLoading)` | 缺少 XML 文档 | [`L199`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L199) |
| `public static readonly DirectProperty<PdfViewer, Exception?> LoadErrorProperty` | `AvaloniaProperty.RegisterDirect<PdfViewer, Exception?>(nameof(LoadError), o => o.LoadError)` | 缺少 XML 文档 | [`L202`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L202) |

---

# AvaloniaPdfiumViewer.PrintFailedEventArgs

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PrintFailedEventArgs.cs:L6](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/PrintFailedEventArgs.cs#L6)
- **继承/实现**：EventArgs
- **平台**：cross-platform / windows (conditional)
- **目标框架**：net8.0, net8.0-windows
- **XML 摘要**：Provides data for the <see cref="PdfViewer.PrintFailed"/> event.

## 声明

```csharp
public sealed class PrintFailedEventArgs
```

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public Exception Exception` | 缺少 XML 文档 | [`L14`](Avalonia/AvaloniaPdfiumViewer/PrintFailedEventArgs.cs#L14) |

---

# AvaloniaPdfiumViewer.WindowsPdfPrintService

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/Printing/WindowsPdfPrintService.cs:L15](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/Printing/WindowsPdfPrintService.cs#L15)
- **继承/实现**：IPdfPrintService
- **平台**：cross-platform / windows (conditional) (条件编译: WINDOWS)
- **目标框架**：net8.0, net8.0-windows
- **XML 摘要**：Windows-specific implementation of <see cref="IPdfPrintService"/> based on <see cref="PrintDocument"/>.

## 声明

```csharp
public sealed class WindowsPdfPrintService
```

### 方法

#### `PrintAsync`
```csharp
public Task PrintAsync(IPdfDocument document, PdfPrintOptions options, CancellationToken cancellationToken = default)
```
- **返回值**：`Task`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `IPdfDocument document`
  - `PdfPrintOptions options`
  - `CancellationToken cancellationToken = default`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/Printing/WindowsPdfPrintService.cs:L17](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/Avalonia/AvaloniaPdfiumViewer/Printing/WindowsPdfPrintService.cs#L17)

