[English](./AvaloniaPdfiumViewer) | 简体中文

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
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewerCursorMode.cs:L4](/Avalonia/AvaloniaPdfiumViewer/PdfViewerCursorMode.cs#L4)
- **继承/实现**：无
- **平台**：cross-platform / windows (conditional)
- **目标框架**：net8.0, net8.0-windows
- **XML 摘要**：Specifies the mouse interaction mode of <see cref="PdfViewer"/>.

## 声明

```csharp
public  enum AvaloniaPdfViewerCursorMode
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `Pan = 0` | `0` | Pan mode: hold and drag the mouse to pan the canvas (default). | [`L7`](Avalonia/AvaloniaPdfiumViewer/PdfViewerCursorMode.cs#L7) |
| `TextSelection = 1` | `1` | Text selection mode: drag to select text and click links. | [`L10`](Avalonia/AvaloniaPdfiumViewer/PdfViewerCursorMode.cs#L10) |
| `RegionSelect = 2` | `2` | Region select mode: drag to draw a region for OCR text extraction or region screenshots. | [`L13`](Avalonia/AvaloniaPdfiumViewer/PdfViewerCursorMode.cs#L13) |

---

# AvaloniaPdfiumViewer.AvaloniaPdfViewerZoomMode

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewerZoomMode.cs:L6](/Avalonia/AvaloniaPdfiumViewer/PdfViewerZoomMode.cs#L6)
- **继承/实现**：无
- **平台**：cross-platform / windows (conditional)
- **目标框架**：net8.0, net8.0-windows
- **XML 摘要**：Avalonia PDF 查看器页面缩放模式。

## 声明

```csharp
public  enum AvaloniaPdfViewerZoomMode
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `Custom = 0` | `0` | Custom 选项。 | [`L11`](Avalonia/AvaloniaPdfiumViewer/PdfViewerZoomMode.cs#L11) |
| `ActualSize = 1` | `1` | ActualSize 选项。 | [`L15`](Avalonia/AvaloniaPdfiumViewer/PdfViewerZoomMode.cs#L15) |
| `FitWidth = 2` | `2` | 适合宽度。 | [`L19`](Avalonia/AvaloniaPdfiumViewer/PdfViewerZoomMode.cs#L19) |
| `FitHeight = 3` | `3` | 适合高度。 | [`L23`](Avalonia/AvaloniaPdfiumViewer/PdfViewerZoomMode.cs#L23) |
| `FitPage = 4` | `4` | 适合整页。 | [`L27`](Avalonia/AvaloniaPdfiumViewer/PdfViewerZoomMode.cs#L27) |

---

# AvaloniaPdfiumViewer.IPdfOverlay

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`interface`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/IPdfOverlay.cs:L10](/Avalonia/AvaloniaPdfiumViewer/IPdfOverlay.cs#L10)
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
- **源码**：[Avalonia/AvaloniaPdfiumViewer/IPdfPrintService.cs:L12](/Avalonia/AvaloniaPdfiumViewer/IPdfPrintService.cs#L12)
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
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfBookmarkNode.cs:L15](/Avalonia/AvaloniaPdfiumViewer/PdfBookmarkNode.cs#L15)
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
| `public PdfBookmarkNode(IPdfBookmark bookmark)` | 初始化 <see cref="PdfBookmarkNode"/> 类的新实例。 | [`L26`](Avalonia/AvaloniaPdfiumViewer/PdfBookmarkNode.cs#L26) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public string Title` | The bookmark title. | [`L40`](Avalonia/AvaloniaPdfiumViewer/PdfBookmarkNode.cs#L40) |
| `public int PageIndex` | The zero-based page index the bookmark points to. | [`L43`](Avalonia/AvaloniaPdfiumViewer/PdfBookmarkNode.cs#L43) |
| `public bool HasChildren` | Indicates whether the bookmark has child bookmarks. | [`L46`](Avalonia/AvaloniaPdfiumViewer/PdfBookmarkNode.cs#L46) |
| `public bool IsExpanded` | Gets or sets the expansion state of the node. Setting it to <see langword="true"/> triggers
on-demand loading of child bookmarks. Driven by <see cref="TreeView"/> through two-way binding. | [`L52`](Avalonia/AvaloniaPdfiumViewer/PdfBookmarkNode.cs#L52) |
| `public IReadOnlyList<PdfBookmarkNode> Children` | The child bookmark collection. Initially empty and populated on demand when expanded. | [`L67`](Avalonia/AvaloniaPdfiumViewer/PdfBookmarkNode.cs#L67) |

### 事件

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public event PropertyChangedEventHandler? PropertyChanged` | 当 PropertyChanged 发生时触发。 | [`L37`](Avalonia/AvaloniaPdfiumViewer/PdfBookmarkNode.cs#L37) |

---

# AvaloniaPdfiumViewer.PdfLinkClickedEventArgs

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfLinkClickedEventArgs.cs:L9](/Avalonia/AvaloniaPdfiumViewer/PdfLinkClickedEventArgs.cs#L9)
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
| `public PdfLinkClickedEventArgs(IPdfPageLink link)` | 初始化 <see cref="PdfLinkClickedEventArgs"/> 类的新实例。 | [`L15`](Avalonia/AvaloniaPdfiumViewer/PdfLinkClickedEventArgs.cs#L15) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public IPdfPageLink Link` | The link that was clicked. | [`L21`](Avalonia/AvaloniaPdfiumViewer/PdfLinkClickedEventArgs.cs#L21) |
| `public bool Handled` | Gets or sets a value indicating whether the link click has been handled by a subscriber.
When <see langword="true"/>, the control will not perform the default behavior
(internal page navigation or opening an external link). | [`L28`](Avalonia/AvaloniaPdfiumViewer/PdfLinkClickedEventArgs.cs#L28) |

---

# AvaloniaPdfiumViewer.PdfMouseWheelMode

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfMouseWheelMode.cs:L4](/Avalonia/AvaloniaPdfiumViewer/PdfMouseWheelMode.cs#L4)
- **继承/实现**：无
- **平台**：cross-platform / windows (conditional)
- **目标框架**：net8.0, net8.0-windows
- **XML 摘要**：Specifies the mouse wheel behavior of <see cref="PdfViewer"/>.

## 声明

```csharp
public  enum PdfMouseWheelMode
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `PanAndZoom = 0` | `0` | Ctrl + wheel zooms; otherwise scrolls (default). | [`L7`](Avalonia/AvaloniaPdfiumViewer/PdfMouseWheelMode.cs#L7) |
| `Pan = 1` | `1` | Wheel only scrolls, no zoom. | [`L10`](Avalonia/AvaloniaPdfiumViewer/PdfMouseWheelMode.cs#L10) |
| `Zoom = 2` | `2` | Wheel zooms directly (centered on the mouse pointer). | [`L13`](Avalonia/AvaloniaPdfiumViewer/PdfMouseWheelMode.cs#L13) |

---

# AvaloniaPdfiumViewer.PdfOverlayRenderContext

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs:L11](/Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs#L11)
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
| `public int PageIndex` | The index of the page currently being rendered (0-based). | [`L22`](Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs#L22) |
| `public double Scale` | The scale factor from PDF points to screen DIP (includes the current zoom). | [`L25`](Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs#L25) |

### 方法

#### `PointFromPdf`
```csharp
public Point PointFromPdf(PdfPagePoint point)
```
- **返回值**：`Point`
- **XML 摘要**：Converts a PDF page coordinate to a viewport coordinate.
- **是否扩展方法**：否
- **参数说明**：
  - `PdfPagePoint point`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs:L28](/Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs#L28)

#### `PointFromPdf`
```csharp
public Point PointFromPdf(PdfPoint point)
```
- **返回值**：`Point`
- **XML 摘要**：Converts a PDF page coordinate on the current page to a viewport coordinate.
- **是否扩展方法**：否
- **参数说明**：
  - `PdfPoint point`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs:L31](/Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs#L31)

#### `BoundsFromPdf`
```csharp
public Rect BoundsFromPdf(PdfPageRectangle bounds)
```
- **返回值**：`Rect`
- **XML 摘要**：Converts a PDF page rectangle to a viewport-coordinate rectangle.
- **是否扩展方法**：否
- **参数说明**：
  - `PdfPageRectangle bounds`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs:L34](/Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs#L34)

#### `BoundsFromPdf`
```csharp
public Rect BoundsFromPdf(PdfRectangle bounds)
```
- **返回值**：`Rect`
- **XML 摘要**：Converts a PDF page rectangle on the current page to a viewport-coordinate rectangle.
- **是否扩展方法**：否
- **参数说明**：
  - `PdfRectangle bounds`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs:L37](/Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs#L37)

---

# AvaloniaPdfiumViewer.PdfPageView

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs:L13](/Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L13)
- **继承/实现**：Control
- **平台**：cross-platform / windows (conditional)
- **目标框架**：net8.0, net8.0-windows
- **XML 摘要**：Avalonia 单页 PDF 视图呈现控件。

## 声明

```csharp
public sealed class PdfPageView
```

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfPageViewModel? PageModel` | 获取或设置 PageModel 的值。 | [`L49`](Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L49) |
| `public double Zoom` | 获取或设置当前的页面缩放比例。 | [`L58`](Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L58) |

### 方法

#### `Render`
```csharp
public override void Render(DrawingContext context)
```
- **返回值**：`void`
- **XML 摘要**：渲染 。
- **是否扩展方法**：否
- **参数说明**：
  - `DrawingContext context`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs:L109](/Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L109)

#### `MeasureOverride`
```csharp
protected override Size MeasureOverride(Size availableSize)
```
- **返回值**：`Size`
- **XML 摘要**：执行 MeasureOverride 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `Size availableSize`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs:L281](/Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L281)

#### `OnPointerPressed`
```csharp
protected override void OnPointerPressed(PointerPressedEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：引发 OnPointerPressed 事件。
- **是否扩展方法**：否
- **参数说明**：
  - `PointerPressedEventArgs e`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs:L296](/Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L296)

#### `OnPointerMoved`
```csharp
protected override void OnPointerMoved(PointerEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：引发 OnPointerMoved 事件。
- **是否扩展方法**：否
- **参数说明**：
  - `PointerEventArgs e`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs:L350](/Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L350)

#### `OnPointerReleased`
```csharp
protected override void OnPointerReleased(PointerReleasedEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：引发 OnPointerReleased 事件。
- **是否扩展方法**：否
- **参数说明**：
  - `PointerReleasedEventArgs e`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs:L458](/Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L458)

#### `OnPointerCaptureLost`
```csharp
protected override void OnPointerCaptureLost(PointerCaptureLostEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：引发 OnPointerCaptureLost 事件。
- **是否扩展方法**：否
- **参数说明**：
  - `PointerCaptureLostEventArgs e`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs:L500](/Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L500)

#### `OnDoubleTapped`
```csharp
protected override void OnDoubleTapped(TappedEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：引发 OnDoubleTapped 事件。
- **是否扩展方法**：否
- **参数说明**：
  - `TappedEventArgs e`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs:L516](/Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L516)

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `public static readonly StyledProperty<PdfPageViewModel?> PageModelProperty` | `AvaloniaProperty.Register<PdfPageView, PdfPageViewModel?>(nameof(PageModel))` | 获取或设置 PageModelProperty 的值。 | [`L35`](Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L35) |
| `public static readonly StyledProperty<double> ZoomProperty` | `AvaloniaProperty.Register<
        PdfPageView,
        double
    >(nameof(Zoom), 1d)` | 获取或设置 ZoomProperty 的值。 | [`L41`](Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L41) |

---

# AvaloniaPdfiumViewer.PdfPageViewModel

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs:L15](/Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs#L15)
- **继承/实现**：INotifyPropertyChanged, IDisposable
- **平台**：cross-platform / windows (conditional)
- **目标框架**：net8.0, net8.0-windows
- **XML 摘要**：Avalonia 单页 PDF 视图模型。

## 声明

```csharp
public sealed class PdfPageViewModel
```

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public IPdfPage PdfPage` | 获取或设置 PdfPage 的值。 | [`L42`](Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs#L42) |
| `public int PageIndex` | 获取或设置 PageIndex 的值。 | [`L47`](Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs#L47) |
| `public double PageWidth` | 获取或设置 PageWidth 的值。 | [`L55`](Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs#L55) |
| `public double PageHeight` | 获取或设置 PageHeight 的值。 | [`L60`](Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs#L60) |
| `public Bitmap? Image` | 获取或设置 Image 的值。 | [`L65`](Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs#L65) |
| `public bool IsRendering` | 获取或设置 IsRendering 的值。 | [`L83`](Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs#L83) |
| `public int SelectionVersion` | Text selection state version. Incremented on every selection change to trigger a page redraw for the highlight. | [`L98`](Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs#L98) |

### 方法

#### `Dispose`
```csharp
public void Dispose()
```
- **返回值**：`void`
- **XML 摘要**：释放由当前实例占用的托管与非托管资源。
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs:L283](/Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs#L283)

### 事件

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public event PropertyChangedEventHandler? PropertyChanged` | 当 PropertyChanged 发生时触发。 | [`L292`](Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs#L292) |

---

# AvaloniaPdfiumViewer.PdfPasswordRequiredEventArgs

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfPasswordRequiredEventArgs.cs:L8](/Avalonia/AvaloniaPdfiumViewer/PdfPasswordRequiredEventArgs.cs#L8)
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
| `public string? AttemptedPassword` | The password used in the last (failed) attempt; null when no password was specified on first load. | [`L19`](Avalonia/AvaloniaPdfiumViewer/PdfPasswordRequiredEventArgs.cs#L19) |

### 方法

#### `SetPassword`
```csharp
public void SetPassword(string password)
```
- **返回值**：`void`
- **XML 摘要**：Submits a password and then continues loading the document.
- **是否扩展方法**：否
- **参数说明**：
  - `string password`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfPasswordRequiredEventArgs.cs:L25](/Avalonia/AvaloniaPdfiumViewer/PdfPasswordRequiredEventArgs.cs#L25)

#### `Cancel`
```csharp
public void Cancel()
```
- **返回值**：`void`
- **XML 摘要**：Cancels loading (no password provided).
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfPasswordRequiredEventArgs.cs:L28](/Avalonia/AvaloniaPdfiumViewer/PdfPasswordRequiredEventArgs.cs#L28)

---

# AvaloniaPdfiumViewer.PdfPointerEventArgs

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfPointerEventArgs.cs:L10](/Avalonia/AvaloniaPdfiumViewer/PdfPointerEventArgs.cs#L10)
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
| `public PdfPagePoint Point` | The PDF page coordinate of the mouse (PDF user space, point units, Y-axis up). | [`L19`](Avalonia/AvaloniaPdfiumViewer/PdfPointerEventArgs.cs#L19) |
| `public Point ViewportPoint` | The mouse coordinate within the viewport (DIP). | [`L22`](Avalonia/AvaloniaPdfiumViewer/PdfPointerEventArgs.cs#L22) |

---

# AvaloniaPdfiumViewer.PdfPrintOptions

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfPrintOptions.cs:L8](/Avalonia/AvaloniaPdfiumViewer/PdfPrintOptions.cs#L8)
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
| `public int FromPage` | The starting page (1-based, inclusive). | [`L11`](Avalonia/AvaloniaPdfiumViewer/PdfPrintOptions.cs#L11) |
| `public int ToPage` | The ending page (1-based, inclusive). | [`L14`](Avalonia/AvaloniaPdfiumViewer/PdfPrintOptions.cs#L14) |
| `public PdfPrintMode Mode` | The print mode (how printer hard margins are handled). | [`L17`](Avalonia/AvaloniaPdfiumViewer/PdfPrintOptions.cs#L17) |
| `public string? PrinterName` | The target printer name; uses the default printer when <see langword="null"/>. | [`L20`](Avalonia/AvaloniaPdfiumViewer/PdfPrintOptions.cs#L20) |

---

# AvaloniaPdfiumViewer.PdfPrintServices

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/Printing/PdfPrintServices.cs:L7](/Avalonia/AvaloniaPdfiumViewer/Printing/PdfPrintServices.cs#L7)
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
- **源码**：[Avalonia/AvaloniaPdfiumViewer/Printing/PdfPrintServices.cs:L12](/Avalonia/AvaloniaPdfiumViewer/Printing/PdfPrintServices.cs#L12)

---

# AvaloniaPdfiumViewer.PdfRectangleOverlay

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs:L11](/Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L11)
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
| `public PdfRectangleOverlay(int page, PdfRectangle bounds)         : this(page, bounds, null, null, 1d)` | 初始化 <see cref="PdfRectangleOverlay"/> 类的新实例。 | [`L18`](Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L18) |
| `public PdfRectangleOverlay(int page, PdfRectangle bounds, Color? fill, Color? border, double borderThickness = 1d)` | 初始化 <see cref="PdfRectangleOverlay"/> 类的新实例。 | [`L31`](Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L31) |
| `public PdfRectangleOverlay(PdfPageRectangle pageBounds, Color? fill = null, Color? border = null, double borderThickness = 1d)         : this(pageBounds.Page, pageBounds.Bounds, fill, border, borderThickness)` | 初始化 <see cref="PdfRectangleOverlay"/> 类的新实例。 | [`L47`](Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L47) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public int Page` | 获取或设置当前显示的页面索引（基于 0）。 | [`L55`](Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L55) |
| `public PdfRectangle Bounds` | The overlay rectangle in PDF user space. | [`L58`](Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L58) |
| `public Color? Fill` | The fill color; no fill is drawn when <see langword="null"/>. | [`L61`](Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L61) |
| `public Color? Border` | The border color; no border is drawn when <see langword="null"/>. | [`L64`](Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L64) |
| `public double BorderThickness` | The border width (in point units). | [`L67`](Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L67) |
| `public object? Tag` | Optional associated data (e.g. search results, page-object references). | [`L70`](Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L70) |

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
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs:L73](/Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L73)

---

# AvaloniaPdfiumViewer.PdfRegionSelectedEventArgs

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfRegionSelectedEventArgs.cs:L9](/Avalonia/AvaloniaPdfiumViewer/PdfRegionSelectedEventArgs.cs#L9)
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
| `public PdfPageRectangle Bounds` | The region selected by the user (PDF user space, in points, origin at bottom-left, Y axis up). | [`L17`](Avalonia/AvaloniaPdfiumViewer/PdfRegionSelectedEventArgs.cs#L17) |

---

# AvaloniaPdfiumViewer.PdfSelectionOverlay

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs:L14](/Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs#L14)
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
| `public PdfSelectionOverlay(int page, PdfRectangle bounds)         : this(page, bounds, Colors.DodgerBlue, 1d)` | 初始化 <see cref="PdfSelectionOverlay"/> 类的新实例。 | [`L21`](Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs#L21) |
| `public PdfSelectionOverlay(int page, PdfRectangle bounds, Color color, double borderThickness = 1d)` | 初始化 <see cref="PdfSelectionOverlay"/> 类的新实例。 | [`L33`](Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs#L33) |
| `public PdfSelectionOverlay(PdfPageRectangle pageBounds, Color? color = null, double borderThickness = 1d)         : this(pageBounds.Page, pageBounds.Bounds, color ?? Colors.DodgerBlue, borderThickness)` | 初始化 <see cref="PdfSelectionOverlay"/> 类的新实例。 | [`L47`](Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs#L47) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public int Page` | 获取或设置当前显示的页面索引（基于 0）。 | [`L55`](Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs#L55) |
| `public PdfRectangle Bounds` | The selection rectangle in PDF user space. | [`L58`](Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs#L58) |
| `public Color Color` | The selection-box color. | [`L61`](Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs#L61) |
| `public double BorderThickness` | The border width (in point units). | [`L64`](Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs#L64) |
| `public object? Tag` | Optional associated data. | [`L67`](Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs#L67) |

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
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs:L70](/Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs#L70)

---

# AvaloniaPdfiumViewer.PdfViewer

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L28](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L28)
- **继承/实现**：TemplatedControl, IDisposable, INotifyPropertyChanged
- **平台**：cross-platform / windows (conditional)
- **目标框架**：net8.0, net8.0-windows
- **XML 摘要**：Avalonia 多页 PDF 查看器控件。

## 声明

```csharp
public sealed class PdfViewer
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfViewer()` | 初始化 <see cref="PdfViewer"/> 类的新实例。 | [`L530`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L530) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public IPdfDocument? Document` | 获取或设置当前加载的 PDF 文档对象。 | [`L274`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L274) |
| `public int Page` | 获取或设置当前显示的页面索引（基于 0）。 | [`L283`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L283) |
| `public int PageCount` | 获取当前文档的页面总数。 | [`L292`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L292) |
| `public double Zoom` | 获取或设置当前的页面缩放比例。 | [`L297`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L297) |
| `public double ZoomMin` | Gets or sets the minimum allowed zoom factor. | [`L304`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L304) |
| `public double ZoomMax` | Gets or sets the maximum allowed zoom factor. | [`L311`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L311) |
| `public double ZoomFactor` | Gets or sets the zoom step factor for each zoom in/out (including the wheel). | [`L318`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L318) |
| `public PdfMouseWheelMode MouseWheelMode` | Gets or sets the behavior mode of the mouse wheel. | [`L325`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L325) |
| `public string? DefaultPrinter` | Gets or sets the default printer name; uses the system default printer when <see langword="null"/>. | [`L332`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L332) |
| `public PdfPrintMode DefaultPrintMode` | Gets or sets the default print mode (how printer hard margins are handled). | [`L339`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L339) |
| `public IPdfPrintService? PrintService` | Gets or sets the cross-platform print service. Once set, <see cref="Print()"/> delegates
to this service; when <see langword="null"/> it falls back to raising the
<see cref="PrintRequested"/> event (handled by the host). | [`L350`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L350) |
| `public AvaloniaPdfViewerZoomMode ZoomMode` | 获取或设置 ZoomMode 的值。 | [`L355`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L355) |
| `public PdfRenderFlags RenderFlags` | 获取或设置 RenderFlags 的值。 | [`L364`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L364) |
| `public bool ShowToolbar` | 获取或设置是否显示顶部工具栏。 | [`L373`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L373) |
| `public double PageSpacing` | 获取或设置 PageSpacing 的值。 | [`L382`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L382) |
| `public bool ShowBookmarks` | Gets or sets a value indicating whether the bookmark navigation sidebar is shown. | [`L389`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L389) |
| `public AvaloniaPdfViewerCursorMode CursorMode` | Gets or sets the mouse interaction mode. Defaults to <see cref="AvaloniaPdfViewerCursorMode.Pan"/> (drag to pan). | [`L396`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L396) |
| `public bool PanningEnabled` | Gets or sets a value indicating whether dragging with the mouse to pan the canvas is allowed (especially useful when zoomed in). | [`L403`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L403) |
| `public IReadOnlyList<PdfBookmarkNode> Bookmarks` | Gets the top-level bookmark collection of the current document (read-only, lazy-loaded). | [`L410`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L410) |
| `public ObservableCollection<IPdfOverlay> Overlays` | Gets the overlay collection. You can add <see cref="PdfRectangleOverlay"/>, <see cref="PdfSelectionOverlay"/>
and similar types to highlight search results, custom annotations, review regions, OCR text boxes,
page-object boundaries, region screenshots, and so on. Changes to the collection automatically trigger a redraw. | [`L417`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L417) |
| `public bool HasBookmarks` | Gets a value indicating whether the current document has bookmarks. | [`L420`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L420) |
| `public bool OpenExternalLinks` | Gets or sets a value indicating whether the control automatically launches the browser when an
external (URI/Web) link is clicked. The default is <see langword="false"/>, meaning external links
are only delivered to the host via the <see cref="LinkClicked"/> event and the control itself
does not launch any external program. | [`L428`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L428) |
| `public bool IsLoading` | 获取或设置 IsLoading 的值。 | [`L433`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L433) |
| `public Exception? LoadError` | 获取或设置 LoadError 的值。 | [`L438`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L438) |
| `public ICommand SaveCommand` | 获取或设置 SaveCommand 的值。 | [`L448`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L448) |
| `public ICommand PrintCommand` | 获取或设置 PrintCommand 的值。 | [`L452`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L452) |
| `public ICommand ZoomInCommand` | 获取或设置 ZoomInCommand 的值。 | [`L456`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L456) |
| `public ICommand ZoomOutCommand` | 获取或设置 ZoomOutCommand 的值。 | [`L460`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L460) |
| `public ICommand CopyCommand` | 获取或设置 CopyCommand 的值。 | [`L464`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L464) |
| `public bool IsTextSelected` | Whether there is currently a valid text selection. | [`L742`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L742) |
| `public string? SelectedText` | Gets the currently selected text; returns <see langword="null"/> when nothing is selected. | [`L745`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L745) |
| `public int SearchMatchCount` | The total number of matches in the current search; 0 when there is no search or the search is empty. | [`L900`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L900) |
| `public int SearchCurrentIndex` | The current match index (zero-based); -1 when no match has been located yet. | [`L903`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L903) |

### 方法

#### `ZoomIn`
```csharp
public void ZoomIn()
```
- **返回值**：`void`
- **XML 摘要**：Zooms in one step (step determined by <see cref="ZoomFactor"/>).
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L582](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L582)

#### `ZoomOut`
```csharp
public void ZoomOut()
```
- **返回值**：`void`
- **XML 摘要**：Zooms out one step (step determined by <see cref="ZoomFactor"/>).
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L589](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L589)

#### `GoToPreviousPage`
```csharp
public void GoToPreviousPage()
```
- **返回值**：`void`
- **XML 摘要**：Goes to the previous page.
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L618](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L618)

#### `GoToNextPage`
```csharp
public void GoToNextPage()
```
- **返回值**：`void`
- **XML 摘要**：Goes to the next page.
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L621](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L621)

#### `ActualSize`
```csharp
public void ActualSize()
```
- **返回值**：`void`
- **XML 摘要**：Switches to actual size (100%).
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L624](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L624)

#### `FitWidth`
```csharp
public void FitWidth()
```
- **返回值**：`void`
- **XML 摘要**：Fits to width.
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L631](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L631)

#### `FitHeight`
```csharp
public void FitHeight()
```
- **返回值**：`void`
- **XML 摘要**：Fits to height.
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L634](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L634)

#### `FitPage`
```csharp
public void FitPage()
```
- **返回值**：`void`
- **XML 摘要**：Fits to page (both width and height, ensuring the whole page is shown).
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L637](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L637)

#### `RotateClockwise`
```csharp
public void RotateClockwise()
```
- **返回值**：`void`
- **XML 摘要**：Rotates the current page 90 degrees clockwise.
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L640](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L640)

#### `Save`
```csharp
public void Save(string path)
```
- **返回值**：`void`
- **XML 摘要**：Saves the current document to the specified path.
- **是否扩展方法**：否
- **参数说明**：
  - `string path`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L655](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L655)

#### `Save`
```csharp
public void Save()
```
- **返回值**：`void`
- **XML 摘要**：Raises the save request. The subscriber saves if it provides a save path.
Used by the toolbar "Save" button: the host handles the file picker dialog.
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L664](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L664)

#### `Print`
```csharp
public void Print()
```
- **返回值**：`void`
- **XML 摘要**：Prints the current document. If <see cref="PrintService"/> is set, delegates to the print
service; otherwise raises the <see cref="PrintRequested"/> event for the host to provide
the printing implementation.
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L676](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L676)

#### `PrintRange`
```csharp
public void PrintRange(int fromPage, int toPage)
```
- **返回值**：`void`
- **XML 摘要**：Prints the specified page range (1-based).
- **是否扩展方法**：否
- **参数说明**：
  - `int fromPage`
  - `int toPage`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L691](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L691)

#### `CopySelectionAsync`
```csharp
public async Task CopySelectionAsync()
```
- **返回值**：`Task`
- **XML 摘要**：Writes the currently selected text to the system clipboard.
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L777](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L777)

#### `CopySelection`
```csharp
public void CopySelection()
```
- **返回值**：`void`
- **XML 摘要**：Copies the currently selected text to the clipboard (synchronous call, ignores the async result).
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L789](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L789)

#### `SelectAll`
```csharp
public void SelectAll()
```
- **返回值**：`void`
- **XML 摘要**：Selects all text in the current document.
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L792](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L792)

#### `DeSelectAll`
```csharp
public void DeSelectAll()
```
- **返回值**：`void`
- **XML 摘要**：Cancels the current text selection.
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L810](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L810)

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
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L910](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L910)

#### `FindNext`
```csharp
public bool FindNext()
```
- **返回值**：`bool`
- **XML 摘要**：Jumps to the next match. Returns false when there is no match or it has looped back to the first match (cyclic).
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L965](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L965)

#### `FindPrevious`
```csharp
public bool FindPrevious()
```
- **返回值**：`bool`
- **XML 摘要**：Jumps to the previous match. Returns false when there is no match or it has looped back to the last match (cyclic).
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L968](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L968)

#### `ClearSearch`
```csharp
public void ClearSearch()
```
- **返回值**：`void`
- **XML 摘要**：Clears the search and removes all match highlights.
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L971](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L971)

#### `OnApplyTemplate`
```csharp
protected override void OnApplyTemplate(TemplateAppliedEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：引发 OnApplyTemplate 事件。
- **是否扩展方法**：否
- **参数说明**：
  - `TemplateAppliedEventArgs e`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1115](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1115)

#### `LoadAsync`
```csharp
public Task LoadAsync(string path, string? password = null)
```
- **返回值**：`Task`
- **XML 摘要**：加载 Async。
- **是否扩展方法**：否
- **参数说明**：
  - `string path`
  - `string? password = null`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1158](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1158)

#### `LoadAsync`
```csharp
public Task LoadAsync(Stream stream, string? password = null)
```
- **返回值**：`Task`
- **XML 摘要**：加载 Async。
- **是否扩展方法**：否
- **参数说明**：
  - `Stream stream`
  - `string? password = null`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1167](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1167)

#### `CloseDocument`
```csharp
public void CloseDocument()
```
- **返回值**：`void`
- **XML 摘要**：执行 CloseDocument 操作。
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1173](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1173)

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
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1380](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1380)

#### `GetPageBounds`
```csharp
public Rect GetPageBounds(int page)
```
- **返回值**：`Rect`
- **XML 摘要**：Gets the bounds of the specified page in the scroll-content coordinate system (DIP); the page is horizontally centered and spacing is excluded.
- **是否扩展方法**：否
- **参数说明**：
  - `int page`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1460](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1460)

#### `GetPageViewportBounds`
```csharp
public Rect GetPageViewportBounds(int page)
```
- **返回值**：`Rect`
- **XML 摘要**：Gets the bounds of the specified page in the viewport coordinate system (DIP), i.e. the content bounds minus the scroll offset.
- **是否扩展方法**：否
- **参数说明**：
  - `int page`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1470](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1470)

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
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1485](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1485)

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
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1505](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1505)

#### `PointToPdf`
```csharp
public PdfPagePoint PointToPdf(Point point)
```
- **返回值**：`PdfPagePoint`
- **XML 摘要**：Converts viewport coordinates to PDF page coordinates; returns <see cref="PdfPagePoint.Empty"/> when the coordinate is not on any page.
- **是否扩展方法**：否
- **参数说明**：
  - `Point point`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1518](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1518)

#### `PointFromPdf`
```csharp
public Point PointFromPdf(PdfPagePoint point)
```
- **返回值**：`Point`
- **XML 摘要**：Converts PDF page coordinates to viewport coordinates.
- **是否扩展方法**：否
- **参数说明**：
  - `PdfPagePoint point`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1563](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1563)

#### `BoundsFromPdf`
```csharp
public Rect BoundsFromPdf(PdfPageRectangle bounds)
```
- **返回值**：`Rect`
- **XML 摘要**：Converts a PDF page rectangle to a viewport-coordinate rectangle.
- **是否扩展方法**：否
- **参数说明**：
  - `PdfPageRectangle bounds`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1584](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1584)

#### `ScrollIntoView`
```csharp
public void ScrollIntoView(PdfPageRectangle bounds)
```
- **返回值**：`void`
- **XML 摘要**：Scrolls so the specified PDF region becomes visible (trying to center the region in the viewport).
- **是否扩展方法**：否
- **参数说明**：
  - `PdfPageRectangle bounds`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1656](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1656)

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
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1741](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1741)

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
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1761](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1761)

#### `OnPointerPressed`
```csharp
protected override void OnPointerPressed(PointerPressedEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：引发 OnPointerPressed 事件。
- **是否扩展方法**：否
- **参数说明**：
  - `PointerPressedEventArgs e`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1954](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1954)

#### `OnPointerMoved`
```csharp
protected override void OnPointerMoved(PointerEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：引发 OnPointerMoved 事件。
- **是否扩展方法**：否
- **参数说明**：
  - `PointerEventArgs e`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1973](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1973)

#### `OnPointerReleased`
```csharp
protected override void OnPointerReleased(PointerReleasedEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：引发 OnPointerReleased 事件。
- **是否扩展方法**：否
- **参数说明**：
  - `PointerReleasedEventArgs e`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1992](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1992)

#### `OnPointerCaptureLost`
```csharp
protected override void OnPointerCaptureLost(PointerCaptureLostEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：引发 OnPointerCaptureLost 事件。
- **是否扩展方法**：否
- **参数说明**：
  - `PointerCaptureLostEventArgs e`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L2009](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L2009)

#### `OnKeyDown`
```csharp
protected override void OnKeyDown(KeyEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：引发 OnKeyDown 事件。
- **是否扩展方法**：否
- **参数说明**：
  - `KeyEventArgs e`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L2023](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L2023)

#### `OnDetachedFromLogicalTree`
```csharp
protected override void OnDetachedFromLogicalTree(LogicalTreeAttachmentEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：引发 OnDetachedFromLogicalTree 事件。
- **是否扩展方法**：否
- **参数说明**：
  - `LogicalTreeAttachmentEventArgs e`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L2151](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L2151)

#### `Dispose`
```csharp
public void Dispose()
```
- **返回值**：`void`
- **XML 摘要**：释放由当前实例占用的托管与非托管资源。
- **是否扩展方法**：否
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L2183](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L2183)

### 事件

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public event EventHandler? DocumentLoaded` | 当 DocumentLoaded 发生时触发。 | [`L469`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L469) |
| `public event EventHandler<Exception>? DocumentLoadFailed` | 当 DocumentLoadFailed 发生时触发。 | [`L473`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L473) |
| `public event EventHandler? PageChanged` | 当 PageChanged 发生时触发。 | [`L477`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L477) |
| `public event EventHandler? ZoomChanged` | 当 ZoomChanged 发生时触发。 | [`L481`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L481) |
| `public event EventHandler<PdfLinkClickedEventArgs>? LinkClicked` | Raised when the user clicks a link inside the PDF. A subscriber can set <see cref="PdfLinkClickedEventArgs.Handled"/> to suppress the default behavior. | [`L484`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L484) |
| `public event EventHandler<PdfPasswordRequiredEventArgs>? PasswordRequired` | Raised when loading a password-protected document that is missing or has the wrong password.
A subscriber should show a password prompt and call <see cref="PdfPasswordRequiredEventArgs.SetPassword"/>
or <see cref="PdfPasswordRequiredEventArgs.Cancel"/>. The control library itself does not force any dialog to appear. | [`L491`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L491) |
| `public event EventHandler? SearchRequested` | Raised when the user presses Ctrl+F. The host can show a search input UI here. | [`L494`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L494) |
| `public event EventHandler<PdfRegionSelectedEventArgs>? RegionSelected` | Raised after the user finishes a region selection in region-select mode (<see cref="PdfViewerCursorMode.RegionSelect"/>).
The host can combine it with <see cref="GetBoundedTextAsync(PdfRectangle)"/> or
<see cref="RenderRegionAsync(PdfRectangle, float, float)"/> to perform OCR text extraction or region screenshots. | [`L501`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L501) |
| `public event EventHandler<PdfPointerEventArgs>? PdfPointerMoved` | Raised continuously while the mouse moves over a page, reporting the current PDF coordinates.
Useful for coordinate display, measurement, annotation positioning and status bars. | [`L507`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L507) |
| `public event EventHandler? SaveRequested` | Raised when the Save button is clicked. The host can show a save dialog here and call <see cref="Save(string)"/>. | [`L733`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L733) |
| `public event EventHandler? PrintRequested` | Raised when the Print button is clicked. The host can perform printing here. | [`L736`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L736) |
| `public event EventHandler<PrintFailedEventArgs>? PrintFailed` | Raised when the print service (<see cref="PrintService"/>) fails to print, carrying exception information. | [`L739`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L739) |
| `public event PropertyChangedEventHandler? PropertyChanged` | 当 PropertyChanged 发生时触发。 | [`L2200`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L2200) |

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `public static readonly StyledProperty<IPdfDocument?> DocumentProperty` | `AvaloniaProperty.Register<PdfViewer, IPdfDocument?>(nameof(Document))` | 获取或设置 DocumentProperty 的值。 | [`L101`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L101) |
| `public static readonly StyledProperty<int> PageProperty` | `AvaloniaProperty.Register<
        PdfViewer,
        int
    >(
        nameof(Page),
        0,
        coerce: (viewer, value) =>
            Math.Clamp(value, 0, Math.Max(0, ((PdfViewer)viewer).PageCount - 1))
    )` | 获取或设置 PageProperty 的值。 | [`L107`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L107) |
| `public static readonly DirectProperty<PdfViewer, int> PageCountProperty` | `AvaloniaProperty.RegisterDirect<PdfViewer, int>(nameof(PageCount), o => o.PageCount)` | 获取或设置 PageCountProperty 的值。 | [`L120`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L120) |
| `public static readonly StyledProperty<double> ZoomProperty` | `AvaloniaProperty.Register<
        PdfViewer,
        double
    >(
        nameof(Zoom),
        1d,
        coerce: (o, value) => Math.Clamp(value, ((PdfViewer)o).ZoomMin, ((PdfViewer)o).ZoomMax)
    )` | 获取或设置 ZoomProperty 的值。 | [`L126`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L126) |
| `public static readonly StyledProperty<double> ZoomMinProperty` | `AvaloniaProperty.Register<
        PdfViewer,
        double
    >(nameof(ZoomMin), 0.1d)` | 获取或设置 ZoomMinProperty 的值。 | [`L138`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L138) |
| `public static readonly StyledProperty<double> ZoomMaxProperty` | `AvaloniaProperty.Register<
        PdfViewer,
        double
    >(nameof(ZoomMax), 8d)` | 获取或设置 ZoomMaxProperty 的值。 | [`L146`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L146) |
| `public static readonly StyledProperty<double> ZoomFactorProperty` | `AvaloniaProperty.Register<
        PdfViewer,
        double
    >(nameof(ZoomFactor), 1.25d)` | 获取或设置 ZoomFactorProperty 的值。 | [`L154`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L154) |
| `public static readonly StyledProperty<PdfMouseWheelMode> MouseWheelModeProperty` | `AvaloniaProperty.Register<PdfViewer, PdfMouseWheelMode>(
            nameof(MouseWheelMode),
            PdfMouseWheelMode.PanAndZoom
        )` | 获取或设置 MouseWheelModeProperty 的值。 | [`L162`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L162) |
| `public static readonly StyledProperty<string?> DefaultPrinterProperty` | `AvaloniaProperty.Register<PdfViewer, string?>(nameof(DefaultPrinter))` | 获取或设置 DefaultPrinterProperty 的值。 | [`L171`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L171) |
| `public static readonly StyledProperty<PdfPrintMode> DefaultPrintModeProperty` | `AvaloniaProperty.Register<PdfViewer, PdfPrintMode>(
            nameof(DefaultPrintMode),
            PdfPrintMode.CutMargin
        )` | 获取或设置 DefaultPrintModeProperty 的值。 | [`L177`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L177) |
| `public static readonly StyledProperty<AvaloniaPdfViewerZoomMode> ZoomModeProperty` | `AvaloniaProperty.Register<PdfViewer, AvaloniaPdfViewerZoomMode>(
            nameof(ZoomMode),
            AvaloniaPdfViewerZoomMode.FitPage
        )` | 获取或设置 ZoomModeProperty 的值。 | [`L186`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L186) |
| `public static readonly StyledProperty<PdfRenderFlags> RenderFlagsProperty` | `AvaloniaProperty.Register<PdfViewer, PdfRenderFlags>(
            nameof(RenderFlags),
            PdfRenderFlags.Annotations | PdfRenderFlags.LcdText
        )` | 获取或设置 RenderFlagsProperty 的值。 | [`L195`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L195) |
| `public static readonly StyledProperty<bool> ShowToolbarProperty` | `AvaloniaProperty.Register<
        PdfViewer,
        bool
    >(nameof(ShowToolbar), true)` | 获取或设置 ShowToolbarProperty 的值。 | [`L204`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L204) |
| `public static readonly StyledProperty<double> PageSpacingProperty` | `AvaloniaProperty.Register<
        PdfViewer,
        double
    >(nameof(PageSpacing), 12d)` | 获取或设置 PageSpacingProperty 的值。 | [`L212`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L212) |
| `public static readonly StyledProperty<bool> ShowBookmarksProperty` | `AvaloniaProperty.Register<
        PdfViewer,
        bool
    >(nameof(ShowBookmarks), false)` | 获取或设置 ShowBookmarksProperty 的值。 | [`L220`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L220) |
| `public static readonly StyledProperty<AvaloniaPdfViewerCursorMode> CursorModeProperty` | `AvaloniaProperty.Register<PdfViewer, AvaloniaPdfViewerCursorMode>(
            nameof(CursorMode),
            AvaloniaPdfViewerCursorMode.Pan
        )` | 获取或设置 CursorModeProperty 的值。 | [`L228`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L228) |
| `public static readonly StyledProperty<bool> PanningEnabledProperty` | `AvaloniaProperty.Register<
        PdfViewer,
        bool
    >(nameof(PanningEnabled), true)` | 获取或设置 PanningEnabledProperty 的值。 | [`L237`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L237) |
| `public static readonly DirectProperty<         PdfViewer,         IReadOnlyList<PdfBookmarkNode>?     > BookmarksProperty` | `AvaloniaProperty.RegisterDirect<
        PdfViewer,
        IReadOnlyList<PdfBookmarkNode>?
    >(nameof(Bookmarks), o => o.Bookmarks)` | 获取或设置 BookmarksProperty 的值。 | [`L248`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L248) |
| `public static readonly DirectProperty<PdfViewer, bool> HasBookmarksProperty` | `AvaloniaProperty.RegisterDirect<PdfViewer, bool>(nameof(HasBookmarks), o => o.HasBookmarks)` | 获取或设置 HasBookmarksProperty 的值。 | [`L256`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L256) |
| `public static readonly DirectProperty<PdfViewer, bool> IsLoadingProperty` | `AvaloniaProperty.RegisterDirect<PdfViewer, bool>(nameof(IsLoading), o => o.IsLoading)` | 获取或设置 IsLoadingProperty 的值。 | [`L262`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L262) |
| `public static readonly DirectProperty<PdfViewer, Exception?> LoadErrorProperty` | `AvaloniaProperty.RegisterDirect<PdfViewer, Exception?>(nameof(LoadError), o => o.LoadError)` | 获取或设置 LoadErrorProperty 的值。 | [`L268`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L268) |

---

# AvaloniaPdfiumViewer.PrintFailedEventArgs

- **程序集**：AvaloniaPdfiumViewer
- **命名空间**：AvaloniaPdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[Avalonia/AvaloniaPdfiumViewer/PrintFailedEventArgs.cs:L6](/Avalonia/AvaloniaPdfiumViewer/PrintFailedEventArgs.cs#L6)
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
| `public Exception Exception` | The exception that caused the print failure. | [`L14`](Avalonia/AvaloniaPdfiumViewer/PrintFailedEventArgs.cs#L14) |

