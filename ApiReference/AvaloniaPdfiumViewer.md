English | [简体中文](./AvaloniaPdfiumViewer.zh-CN)

# AvaloniaPdfiumViewer Public API Declaration Reference

- **Assembly**: `AvaloniaPdfiumViewer`
- **Target Frameworks**: `net8.0; net8.0-windows`
- **Platform Identifier**: `cross-platform / windows (conditional)`

---

# AvaloniaPdfiumViewer.AvaloniaPdfViewerCursorMode

- **Assembly**: AvaloniaPdfiumViewer
- **Namespace**: AvaloniaPdfiumViewer
- **Type**: `enum`
- **Visibility**: `public`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewerCursorMode.cs:L4](/Avalonia/AvaloniaPdfiumViewer/PdfViewerCursorMode.cs#L4)
- **Inheritance / Implements**: None
- **Platform**: cross-platform / windows (conditional)
- **Target Frameworks**: net8.0, net8.0-windows
- **XML Summary**: Specifies the mouse interaction mode of <see cref="PdfViewer"/>.

## Declaration

```csharp
public  enum AvaloniaPdfViewerCursorMode
```

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `Pan = 0` | `0` | Pan mode: hold and drag the mouse to pan the canvas (default). | [`L7`](Avalonia/AvaloniaPdfiumViewer/PdfViewerCursorMode.cs#L7) |
| `TextSelection = 1` | `1` | Text selection mode: drag to select text and click links. | [`L10`](Avalonia/AvaloniaPdfiumViewer/PdfViewerCursorMode.cs#L10) |
| `RegionSelect = 2` | `2` | Region select mode: drag to draw a region for OCR text extraction or region screenshots. | [`L13`](Avalonia/AvaloniaPdfiumViewer/PdfViewerCursorMode.cs#L13) |

---

# AvaloniaPdfiumViewer.AvaloniaPdfViewerZoomMode

- **Assembly**: AvaloniaPdfiumViewer
- **Namespace**: AvaloniaPdfiumViewer
- **Type**: `enum`
- **Visibility**: `public`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewerZoomMode.cs:L6](/Avalonia/AvaloniaPdfiumViewer/PdfViewerZoomMode.cs#L6)
- **Inheritance / Implements**: None
- **Platform**: cross-platform / windows (conditional)
- **Target Frameworks**: net8.0, net8.0-windows
- **XML Summary**: Avalonia PDF viewer page zoom mode.

## Declaration

```csharp
public  enum AvaloniaPdfViewerZoomMode
```

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `Custom = 0` | `0` | Custom option. | [`L11`](Avalonia/AvaloniaPdfiumViewer/PdfViewerZoomMode.cs#L11) |
| `ActualSize = 1` | `1` | ActualSize option. | [`L15`](Avalonia/AvaloniaPdfiumViewer/PdfViewerZoomMode.cs#L15) |
| `FitWidth = 2` | `2` | Fit width. | [`L19`](Avalonia/AvaloniaPdfiumViewer/PdfViewerZoomMode.cs#L19) |
| `FitHeight = 3` | `3` | Fit height. | [`L23`](Avalonia/AvaloniaPdfiumViewer/PdfViewerZoomMode.cs#L23) |
| `FitPage = 4` | `4` | Fit whole page. | [`L27`](Avalonia/AvaloniaPdfiumViewer/PdfViewerZoomMode.cs#L27) |

---

# AvaloniaPdfiumViewer.IPdfOverlay

- **Assembly**: AvaloniaPdfiumViewer
- **Namespace**: AvaloniaPdfiumViewer
- **Type**: `interface`
- **Visibility**: `public`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/IPdfOverlay.cs:L10](/Avalonia/AvaloniaPdfiumViewer/IPdfOverlay.cs#L10)
- **Inheritance / Implements**: None
- **Platform**: cross-platform / windows (conditional)
- **Target Frameworks**: net8.0, net8.0-windows
- **XML Summary**: Represents an overlay drawn on a PDF page. Implement this interface to add custom marks of
any shape, e.g. text highlights, annotations, crop regions, OCR boxes, object boundaries,
selection screenshots, and similar.

## Declaration

```csharp
public  interface IPdfOverlay
```

---

# AvaloniaPdfiumViewer.IPdfPrintService

- **Assembly**: AvaloniaPdfiumViewer
- **Namespace**: AvaloniaPdfiumViewer
- **Type**: `interface`
- **Visibility**: `public`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/IPdfPrintService.cs:L12](/Avalonia/AvaloniaPdfiumViewer/IPdfPrintService.cs#L12)
- **Inheritance / Implements**: None
- **Platform**: cross-platform / windows (conditional)
- **Target Frameworks**: net8.0, net8.0-windows
- **XML Summary**: Cross-platform print service abstraction. The Windows implementation may be based on
<c>System.Drawing.Printing</c>, while Linux/macOS implementations are provided by the host.
The control itself does not depend on any platform-specific printing API.

## Declaration

```csharp
public  interface IPdfPrintService
```

---

# AvaloniaPdfiumViewer.PdfBookmarkNode

- **Assembly**: AvaloniaPdfiumViewer
- **Namespace**: AvaloniaPdfiumViewer
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfBookmarkNode.cs:L15](/Avalonia/AvaloniaPdfiumViewer/PdfBookmarkNode.cs#L15)
- **Inheritance / Implements**: INotifyPropertyChanged
- **Platform**: cross-platform / windows (conditional)
- **Target Frameworks**: net8.0, net8.0-windows
- **XML Summary**: A lazily-loaded node of the bookmark tree. Only records the title and page index of the
current level; child nodes are loaded on demand when the node is expanded.

## Declaration

```csharp
public sealed class PdfBookmarkNode
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfBookmarkNode(IPdfBookmark bookmark)` | Initializes a new instance of the <see cref="PdfBookmarkNode"/> class. | [`L26`](Avalonia/AvaloniaPdfiumViewer/PdfBookmarkNode.cs#L26) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public string Title` | The bookmark title. | [`L40`](Avalonia/AvaloniaPdfiumViewer/PdfBookmarkNode.cs#L40) |
| `public int PageIndex` | The zero-based page index the bookmark points to. | [`L43`](Avalonia/AvaloniaPdfiumViewer/PdfBookmarkNode.cs#L43) |
| `public bool HasChildren` | Indicates whether the bookmark has child bookmarks. | [`L46`](Avalonia/AvaloniaPdfiumViewer/PdfBookmarkNode.cs#L46) |
| `public bool IsExpanded` | Gets or sets the expansion state of the node. Setting it to <see langword="true"/> triggers
on-demand loading of child bookmarks. Driven by <see cref="TreeView"/> through two-way binding. | [`L52`](Avalonia/AvaloniaPdfiumViewer/PdfBookmarkNode.cs#L52) |
| `public IReadOnlyList<PdfBookmarkNode> Children` | The child bookmark collection. Initially empty and populated on demand when expanded. | [`L67`](Avalonia/AvaloniaPdfiumViewer/PdfBookmarkNode.cs#L67) |

### Events

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public event PropertyChangedEventHandler? PropertyChanged` | Raised when PropertyChanged occurs. | [`L37`](Avalonia/AvaloniaPdfiumViewer/PdfBookmarkNode.cs#L37) |

---

# AvaloniaPdfiumViewer.PdfLinkClickedEventArgs

- **Assembly**: AvaloniaPdfiumViewer
- **Namespace**: AvaloniaPdfiumViewer
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfLinkClickedEventArgs.cs:L9](/Avalonia/AvaloniaPdfiumViewer/PdfLinkClickedEventArgs.cs#L9)
- **Inheritance / Implements**: EventArgs
- **Platform**: cross-platform / windows (conditional)
- **Target Frameworks**: net8.0, net8.0-windows
- **XML Summary**: Provides data for the <see cref="PdfViewer.LinkClicked"/> event.

## Declaration

```csharp
public sealed class PdfLinkClickedEventArgs
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfLinkClickedEventArgs(IPdfPageLink link)` | Initializes a new instance of the <see cref="PdfLinkClickedEventArgs"/> class. | [`L15`](Avalonia/AvaloniaPdfiumViewer/PdfLinkClickedEventArgs.cs#L15) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public IPdfPageLink Link` | The link that was clicked. | [`L21`](Avalonia/AvaloniaPdfiumViewer/PdfLinkClickedEventArgs.cs#L21) |
| `public bool Handled` | Gets or sets a value indicating whether the link click has been handled by a subscriber.
When <see langword="true"/>, the control will not perform the default behavior
(internal page navigation or opening an external link). | [`L28`](Avalonia/AvaloniaPdfiumViewer/PdfLinkClickedEventArgs.cs#L28) |

---

# AvaloniaPdfiumViewer.PdfMouseWheelMode

- **Assembly**: AvaloniaPdfiumViewer
- **Namespace**: AvaloniaPdfiumViewer
- **Type**: `enum`
- **Visibility**: `public`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfMouseWheelMode.cs:L4](/Avalonia/AvaloniaPdfiumViewer/PdfMouseWheelMode.cs#L4)
- **Inheritance / Implements**: None
- **Platform**: cross-platform / windows (conditional)
- **Target Frameworks**: net8.0, net8.0-windows
- **XML Summary**: Specifies the mouse wheel behavior of <see cref="PdfViewer"/>.

## Declaration

```csharp
public  enum PdfMouseWheelMode
```

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `PanAndZoom = 0` | `0` | Ctrl + wheel zooms; otherwise scrolls (default). | [`L7`](Avalonia/AvaloniaPdfiumViewer/PdfMouseWheelMode.cs#L7) |
| `Pan = 1` | `1` | Wheel only scrolls, no zoom. | [`L10`](Avalonia/AvaloniaPdfiumViewer/PdfMouseWheelMode.cs#L10) |
| `Zoom = 2` | `2` | Wheel zooms directly (centered on the mouse pointer). | [`L13`](Avalonia/AvaloniaPdfiumViewer/PdfMouseWheelMode.cs#L13) |

---

# AvaloniaPdfiumViewer.PdfOverlayRenderContext

- **Assembly**: AvaloniaPdfiumViewer
- **Namespace**: AvaloniaPdfiumViewer
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs:L11](/Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs#L11)
- **Inheritance / Implements**: None
- **Platform**: cross-platform / windows (conditional)
- **Target Frameworks**: net8.0, net8.0-windows
- **XML Summary**: The render context supplied to <see cref="IPdfOverlay.Render"/>, containing the current page
index and the ability to convert PDF coordinates to screen coordinates, so custom overlays
can draw correctly without directly depending on the page control.

## Declaration

```csharp
public sealed class PdfOverlayRenderContext
```

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public int PageIndex` | The index of the page currently being rendered (0-based). | [`L22`](Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs#L22) |
| `public double Scale` | The scale factor from PDF points to screen DIP (includes the current zoom). | [`L25`](Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs#L25) |

### Methods

#### `PointFromPdf`
```csharp
public Point PointFromPdf(PdfPagePoint point)
```
- **Returns**: `Point`
- **XML Summary**: Converts a PDF page coordinate to a viewport coordinate.
- **Is Extension Method**: No
- **Parameters**:
  - `PdfPagePoint point`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs:L28](/Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs#L28)

#### `PointFromPdf`
```csharp
public Point PointFromPdf(PdfPoint point)
```
- **Returns**: `Point`
- **XML Summary**: Converts a PDF page coordinate on the current page to a viewport coordinate.
- **Is Extension Method**: No
- **Parameters**:
  - `PdfPoint point`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs:L31](/Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs#L31)

#### `BoundsFromPdf`
```csharp
public Rect BoundsFromPdf(PdfPageRectangle bounds)
```
- **Returns**: `Rect`
- **XML Summary**: Converts a PDF page rectangle to a viewport-coordinate rectangle.
- **Is Extension Method**: No
- **Parameters**:
  - `PdfPageRectangle bounds`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs:L34](/Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs#L34)

#### `BoundsFromPdf`
```csharp
public Rect BoundsFromPdf(PdfRectangle bounds)
```
- **Returns**: `Rect`
- **XML Summary**: Converts a PDF page rectangle on the current page to a viewport-coordinate rectangle.
- **Is Extension Method**: No
- **Parameters**:
  - `PdfRectangle bounds`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs:L37](/Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs#L37)

---

# AvaloniaPdfiumViewer.PdfPageView

- **Assembly**: AvaloniaPdfiumViewer
- **Namespace**: AvaloniaPdfiumViewer
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs:L13](/Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L13)
- **Inheritance / Implements**: Control
- **Platform**: cross-platform / windows (conditional)
- **Target Frameworks**: net8.0, net8.0-windows
- **XML Summary**: Avalonia single-page PDF view rendering control.

## Declaration

```csharp
public sealed class PdfPageView
```

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfPageViewModel? PageModel` | Gets or sets the value of PageModel. | [`L49`](Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L49) |
| `public double Zoom` | Gets or sets the current page zoom ratio. | [`L58`](Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L58) |

### Methods

#### `Render`
```csharp
public override void Render(DrawingContext context)
```
- **Returns**: `void`
- **XML Summary**: Renders  .
- **Is Extension Method**: No
- **Parameters**:
  - `DrawingContext context`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs:L109](/Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L109)

#### `MeasureOverride`
```csharp
protected override Size MeasureOverride(Size availableSize)
```
- **Returns**: `Size`
- **XML Summary**: Performs the MeasureOverride operation.
- **Is Extension Method**: No
- **Parameters**:
  - `Size availableSize`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs:L281](/Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L281)

#### `OnPointerPressed`
```csharp
protected override void OnPointerPressed(PointerPressedEventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Raises the OnPointerPressed event.
- **Is Extension Method**: No
- **Parameters**:
  - `PointerPressedEventArgs e`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs:L296](/Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L296)

#### `OnPointerMoved`
```csharp
protected override void OnPointerMoved(PointerEventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Raises the OnPointerMoved event.
- **Is Extension Method**: No
- **Parameters**:
  - `PointerEventArgs e`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs:L350](/Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L350)

#### `OnPointerReleased`
```csharp
protected override void OnPointerReleased(PointerReleasedEventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Raises the OnPointerReleased event.
- **Is Extension Method**: No
- **Parameters**:
  - `PointerReleasedEventArgs e`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs:L458](/Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L458)

#### `OnPointerCaptureLost`
```csharp
protected override void OnPointerCaptureLost(PointerCaptureLostEventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Raises the OnPointerCaptureLost event.
- **Is Extension Method**: No
- **Parameters**:
  - `PointerCaptureLostEventArgs e`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs:L500](/Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L500)

#### `OnDoubleTapped`
```csharp
protected override void OnDoubleTapped(TappedEventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Raises the OnDoubleTapped event.
- **Is Extension Method**: No
- **Parameters**:
  - `TappedEventArgs e`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs:L516](/Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L516)

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `public static readonly StyledProperty<PdfPageViewModel?> PageModelProperty` | `AvaloniaProperty.Register<PdfPageView, PdfPageViewModel?>(nameof(PageModel))` | Gets or sets the value of PageModelProperty. | [`L35`](Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L35) |
| `public static readonly StyledProperty<double> ZoomProperty` | `AvaloniaProperty.Register<
        PdfPageView,
        double
    >(nameof(Zoom), 1d)` | Gets or sets the value of ZoomProperty. | [`L41`](Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L41) |

---

# AvaloniaPdfiumViewer.PdfPageViewModel

- **Assembly**: AvaloniaPdfiumViewer
- **Namespace**: AvaloniaPdfiumViewer
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs:L15](/Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs#L15)
- **Inheritance / Implements**: INotifyPropertyChanged, IDisposable
- **Platform**: cross-platform / windows (conditional)
- **Target Frameworks**: net8.0, net8.0-windows
- **XML Summary**: Avalonia single-page PDF view model.

## Declaration

```csharp
public sealed class PdfPageViewModel
```

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public IPdfPage PdfPage` | Gets or sets the value of PdfPage. | [`L42`](Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs#L42) |
| `public int PageIndex` | Gets or sets the value of PageIndex. | [`L47`](Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs#L47) |
| `public double PageWidth` | Gets or sets the value of PageWidth. | [`L55`](Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs#L55) |
| `public double PageHeight` | Gets or sets the value of PageHeight. | [`L60`](Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs#L60) |
| `public Bitmap? Image` | Gets or sets the value of Image. | [`L65`](Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs#L65) |
| `public bool IsRendering` | Gets or sets the value of IsRendering. | [`L83`](Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs#L83) |
| `public int SelectionVersion` | Text selection state version. Incremented on every selection change to trigger a page redraw for the highlight. | [`L98`](Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs#L98) |

### Methods

#### `Dispose`
```csharp
public void Dispose()
```
- **Returns**: `void`
- **XML Summary**: Releases the managed and unmanaged resources held by the current instance.
- **Is Extension Method**: No
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs:L283](/Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs#L283)

### Events

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public event PropertyChangedEventHandler? PropertyChanged` | Raised when PropertyChanged occurs. | [`L292`](Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs#L292) |

---

# AvaloniaPdfiumViewer.PdfPasswordRequiredEventArgs

- **Assembly**: AvaloniaPdfiumViewer
- **Namespace**: AvaloniaPdfiumViewer
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfPasswordRequiredEventArgs.cs:L8](/Avalonia/AvaloniaPdfiumViewer/PdfPasswordRequiredEventArgs.cs#L8)
- **Inheritance / Implements**: EventArgs
- **Platform**: cross-platform / windows (conditional)
- **Target Frameworks**: net8.0, net8.0-windows
- **XML Summary**: Provides data for the <see cref="PdfViewer.PasswordRequired"/> event.
A subscriber can call <see cref="SetPassword"/> to submit a password and continue loading,
or call <see cref="Cancel"/> to cancel loading.

## Declaration

```csharp
public sealed class PdfPasswordRequiredEventArgs
```

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public string? AttemptedPassword` | The password used in the last (failed) attempt; null when no password was specified on first load. | [`L19`](Avalonia/AvaloniaPdfiumViewer/PdfPasswordRequiredEventArgs.cs#L19) |

### Methods

#### `SetPassword`
```csharp
public void SetPassword(string password)
```
- **Returns**: `void`
- **XML Summary**: Submits a password and then continues loading the document.
- **Is Extension Method**: No
- **Parameters**:
  - `string password`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfPasswordRequiredEventArgs.cs:L25](/Avalonia/AvaloniaPdfiumViewer/PdfPasswordRequiredEventArgs.cs#L25)

#### `Cancel`
```csharp
public void Cancel()
```
- **Returns**: `void`
- **XML Summary**: Cancels loading (no password provided).
- **Is Extension Method**: No
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfPasswordRequiredEventArgs.cs:L28](/Avalonia/AvaloniaPdfiumViewer/PdfPasswordRequiredEventArgs.cs#L28)

---

# AvaloniaPdfiumViewer.PdfPointerEventArgs

- **Assembly**: AvaloniaPdfiumViewer
- **Namespace**: AvaloniaPdfiumViewer
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfPointerEventArgs.cs:L10](/Avalonia/AvaloniaPdfiumViewer/PdfPointerEventArgs.cs#L10)
- **Inheritance / Implements**: EventArgs
- **Platform**: cross-platform / windows (conditional)
- **Target Frameworks**: net8.0, net8.0-windows
- **XML Summary**: Provides data for the <see cref="PdfViewer.PdfPointerMoved"/> event,
continuously reporting the current PDF coordinates while the mouse moves over a page.

## Declaration

```csharp
public sealed class PdfPointerEventArgs
```

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfPagePoint Point` | The PDF page coordinate of the mouse (PDF user space, point units, Y-axis up). | [`L19`](Avalonia/AvaloniaPdfiumViewer/PdfPointerEventArgs.cs#L19) |
| `public Point ViewportPoint` | The mouse coordinate within the viewport (DIP). | [`L22`](Avalonia/AvaloniaPdfiumViewer/PdfPointerEventArgs.cs#L22) |

---

# AvaloniaPdfiumViewer.PdfPrintOptions

- **Assembly**: AvaloniaPdfiumViewer
- **Namespace**: AvaloniaPdfiumViewer
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfPrintOptions.cs:L8](/Avalonia/AvaloniaPdfiumViewer/PdfPrintOptions.cs#L8)
- **Inheritance / Implements**: None
- **Platform**: cross-platform / windows (conditional)
- **Target Frameworks**: net8.0, net8.0-windows
- **XML Summary**: Options for a print request: page range, print mode, and target printer.

## Declaration

```csharp
public sealed class PdfPrintOptions
```

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public int FromPage` | The starting page (1-based, inclusive). | [`L11`](Avalonia/AvaloniaPdfiumViewer/PdfPrintOptions.cs#L11) |
| `public int ToPage` | The ending page (1-based, inclusive). | [`L14`](Avalonia/AvaloniaPdfiumViewer/PdfPrintOptions.cs#L14) |
| `public PdfPrintMode Mode` | The print mode (how printer hard margins are handled). | [`L17`](Avalonia/AvaloniaPdfiumViewer/PdfPrintOptions.cs#L17) |
| `public string? PrinterName` | The target printer name; uses the default printer when <see langword="null"/>. | [`L20`](Avalonia/AvaloniaPdfiumViewer/PdfPrintOptions.cs#L20) |

---

# AvaloniaPdfiumViewer.PdfPrintServices

- **Assembly**: AvaloniaPdfiumViewer
- **Namespace**: AvaloniaPdfiumViewer
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/Printing/PdfPrintServices.cs:L7](/Avalonia/AvaloniaPdfiumViewer/Printing/PdfPrintServices.cs#L7)
- **Inheritance / Implements**: None
- **Platform**: cross-platform / windows (conditional) (conditional compilation: WINDOWS)
- **Target Frameworks**: net8.0, net8.0-windows
- **XML Summary**: Factory for platform-specific print services.

## Declaration

```csharp
public static class PdfPrintServices
```

### Methods

#### `CreateWindows`
```csharp
public static IPdfPrintService CreateWindows()
```
- **Returns**: `IPdfPrintService`
- **XML Summary**: Creates a Windows print service backed by <c>System.Drawing.Printing</c>.
- **Is Extension Method**: No
- **Source**: [Avalonia/AvaloniaPdfiumViewer/Printing/PdfPrintServices.cs:L12](/Avalonia/AvaloniaPdfiumViewer/Printing/PdfPrintServices.cs#L12)

---

# AvaloniaPdfiumViewer.PdfRectangleOverlay

- **Assembly**: AvaloniaPdfiumViewer
- **Namespace**: AvaloniaPdfiumViewer
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs:L11](/Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L11)
- **Inheritance / Implements**: IPdfOverlay
- **Platform**: cross-platform / windows (conditional)
- **Target Frameworks**: net8.0, net8.0-windows
- **XML Summary**: Rectangle overlay usable for text highlighting, annotation marks, crop regions, OCR text
boxes, selection screenshots, and similar scenarios. Supports fill and border;
<see cref="Bounds"/> is in PDF user space coordinates (Y-axis up).

## Declaration

```csharp
public sealed class PdfRectangleOverlay
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfRectangleOverlay(int page, PdfRectangle bounds)         : this(page, bounds, null, null, 1d)` | Initializes a new instance of the <see cref="PdfRectangleOverlay"/> class. | [`L18`](Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L18) |
| `public PdfRectangleOverlay(int page, PdfRectangle bounds, Color? fill, Color? border, double borderThickness = 1d)` | Initializes a new instance of the <see cref="PdfRectangleOverlay"/> class. | [`L31`](Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L31) |
| `public PdfRectangleOverlay(PdfPageRectangle pageBounds, Color? fill = null, Color? border = null, double borderThickness = 1d)         : this(pageBounds.Page, pageBounds.Bounds, fill, border, borderThickness)` | Initializes a new instance of the <see cref="PdfRectangleOverlay"/> class. | [`L47`](Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L47) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public int Page` | Gets or sets the currently displayed page index (zero-based). | [`L55`](Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L55) |
| `public PdfRectangle Bounds` | The overlay rectangle in PDF user space. | [`L58`](Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L58) |
| `public Color? Fill` | The fill color; no fill is drawn when <see langword="null"/>. | [`L61`](Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L61) |
| `public Color? Border` | The border color; no border is drawn when <see langword="null"/>. | [`L64`](Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L64) |
| `public double BorderThickness` | The border width (in point units). | [`L67`](Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L67) |
| `public object? Tag` | Optional associated data (e.g. search results, page-object references). | [`L70`](Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L70) |

### Methods

#### `Render`
```csharp
public void Render(DrawingContext context, PdfOverlayRenderContext renderContext)
```
- **Returns**: `void`
- **XML Summary**: <inheritdoc />
- **Is Extension Method**: No
- **Parameters**:
  - `DrawingContext context`
  - `PdfOverlayRenderContext renderContext`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs:L73](/Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L73)

---

# AvaloniaPdfiumViewer.PdfRegionSelectedEventArgs

- **Assembly**: AvaloniaPdfiumViewer
- **Namespace**: AvaloniaPdfiumViewer
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfRegionSelectedEventArgs.cs:L9](/Avalonia/AvaloniaPdfiumViewer/PdfRegionSelectedEventArgs.cs#L9)
- **Inheritance / Implements**: EventArgs
- **Platform**: cross-platform / windows (conditional)
- **Target Frameworks**: net8.0, net8.0-windows
- **XML Summary**: Provides data for the <see cref="PdfViewer.RegionSelected"/> event.
Raised after the user finishes a region selection in region-select mode.

## Declaration

```csharp
public sealed class PdfRegionSelectedEventArgs
```

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfPageRectangle Bounds` | The region selected by the user (PDF user space, in points, origin at bottom-left, Y axis up). | [`L17`](Avalonia/AvaloniaPdfiumViewer/PdfRegionSelectedEventArgs.cs#L17) |

---

# AvaloniaPdfiumViewer.PdfSelectionOverlay

- **Assembly**: AvaloniaPdfiumViewer
- **Namespace**: AvaloniaPdfiumViewer
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs:L14](/Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs#L14)
- **Inheritance / Implements**: IPdfOverlay
- **Platform**: cross-platform / windows (conditional)
- **Target Frameworks**: net8.0, net8.0-windows
- **XML Summary**: Object selection-box overlay: in addition to a rectangle, draws control handles at the
four corners and four edge midpoints, useful for page-object selection and move/scale/rotate
visual feedback. The host implements handle drag interaction itself using the coordinate
conversion APIs such as <see cref="PdfViewer.PointToPdf(Point)"/> and
<see cref="PdfViewer.BoundsFromPdf(PdfPageRectangle)"/>.

## Declaration

```csharp
public sealed class PdfSelectionOverlay
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfSelectionOverlay(int page, PdfRectangle bounds)         : this(page, bounds, Colors.DodgerBlue, 1d)` | Initializes a new instance of the <see cref="PdfSelectionOverlay"/> class. | [`L21`](Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs#L21) |
| `public PdfSelectionOverlay(int page, PdfRectangle bounds, Color color, double borderThickness = 1d)` | Initializes a new instance of the <see cref="PdfSelectionOverlay"/> class. | [`L33`](Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs#L33) |
| `public PdfSelectionOverlay(PdfPageRectangle pageBounds, Color? color = null, double borderThickness = 1d)         : this(pageBounds.Page, pageBounds.Bounds, color ?? Colors.DodgerBlue, borderThickness)` | Initializes a new instance of the <see cref="PdfSelectionOverlay"/> class. | [`L47`](Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs#L47) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public int Page` | Gets or sets the currently displayed page index (zero-based). | [`L55`](Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs#L55) |
| `public PdfRectangle Bounds` | The selection rectangle in PDF user space. | [`L58`](Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs#L58) |
| `public Color Color` | The selection-box color. | [`L61`](Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs#L61) |
| `public double BorderThickness` | The border width (in point units). | [`L64`](Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs#L64) |
| `public object? Tag` | Optional associated data. | [`L67`](Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs#L67) |

### Methods

#### `Render`
```csharp
public void Render(DrawingContext context, PdfOverlayRenderContext renderContext)
```
- **Returns**: `void`
- **XML Summary**: <inheritdoc />
- **Is Extension Method**: No
- **Parameters**:
  - `DrawingContext context`
  - `PdfOverlayRenderContext renderContext`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs:L70](/Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs#L70)

---

# AvaloniaPdfiumViewer.PdfViewer

- **Assembly**: AvaloniaPdfiumViewer
- **Namespace**: AvaloniaPdfiumViewer
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L28](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L28)
- **Inheritance / Implements**: TemplatedControl, IDisposable, INotifyPropertyChanged
- **Platform**: cross-platform / windows (conditional)
- **Target Frameworks**: net8.0, net8.0-windows
- **XML Summary**: Avalonia multi-page PDF viewer control.

## Declaration

```csharp
public sealed class PdfViewer
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfViewer()` | Initializes a new instance of the <see cref="PdfViewer"/> class. | [`L530`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L530) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public IPdfDocument? Document` | Gets or sets the currently loaded PDF document object. | [`L274`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L274) |
| `public int Page` | Gets or sets the currently displayed page index (zero-based). | [`L283`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L283) |
| `public int PageCount` | Gets the total number of pages of the current document. | [`L292`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L292) |
| `public double Zoom` | Gets or sets the current page zoom ratio. | [`L297`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L297) |
| `public double ZoomMin` | Gets or sets the minimum allowed zoom factor. | [`L304`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L304) |
| `public double ZoomMax` | Gets or sets the maximum allowed zoom factor. | [`L311`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L311) |
| `public double ZoomFactor` | Gets or sets the zoom step factor for each zoom in/out (including the wheel). | [`L318`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L318) |
| `public PdfMouseWheelMode MouseWheelMode` | Gets or sets the behavior mode of the mouse wheel. | [`L325`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L325) |
| `public string? DefaultPrinter` | Gets or sets the default printer name; uses the system default printer when <see langword="null"/>. | [`L332`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L332) |
| `public PdfPrintMode DefaultPrintMode` | Gets or sets the default print mode (how printer hard margins are handled). | [`L339`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L339) |
| `public IPdfPrintService? PrintService` | Gets or sets the cross-platform print service. Once set, <see cref="Print()"/> delegates
to this service; when <see langword="null"/> it falls back to raising the
<see cref="PrintRequested"/> event (handled by the host). | [`L350`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L350) |
| `public AvaloniaPdfViewerZoomMode ZoomMode` | Gets or sets the value of ZoomMode. | [`L355`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L355) |
| `public PdfRenderFlags RenderFlags` | Gets or sets the value of RenderFlags. | [`L364`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L364) |
| `public bool ShowToolbar` | Gets or sets whether the top toolbar is displayed. | [`L373`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L373) |
| `public double PageSpacing` | Gets or sets the value of PageSpacing. | [`L382`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L382) |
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
| `public bool IsLoading` | Gets or sets the value of IsLoading. | [`L433`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L433) |
| `public Exception? LoadError` | Gets or sets the value of LoadError. | [`L438`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L438) |
| `public ICommand SaveCommand` | Gets or sets the value of SaveCommand. | [`L448`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L448) |
| `public ICommand PrintCommand` | Gets or sets the value of PrintCommand. | [`L452`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L452) |
| `public ICommand ZoomInCommand` | Gets or sets the value of ZoomInCommand. | [`L456`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L456) |
| `public ICommand ZoomOutCommand` | Gets or sets the value of ZoomOutCommand. | [`L460`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L460) |
| `public ICommand CopyCommand` | Gets or sets the value of CopyCommand. | [`L464`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L464) |
| `public bool IsTextSelected` | Whether there is currently a valid text selection. | [`L742`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L742) |
| `public string? SelectedText` | Gets the currently selected text; returns <see langword="null"/> when nothing is selected. | [`L745`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L745) |
| `public int SearchMatchCount` | The total number of matches in the current search; 0 when there is no search or the search is empty. | [`L900`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L900) |
| `public int SearchCurrentIndex` | The current match index (zero-based); -1 when no match has been located yet. | [`L903`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L903) |

### Methods

#### `ZoomIn`
```csharp
public void ZoomIn()
```
- **Returns**: `void`
- **XML Summary**: Zooms in one step (step determined by <see cref="ZoomFactor"/>).
- **Is Extension Method**: No
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L582](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L582)

#### `ZoomOut`
```csharp
public void ZoomOut()
```
- **Returns**: `void`
- **XML Summary**: Zooms out one step (step determined by <see cref="ZoomFactor"/>).
- **Is Extension Method**: No
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L589](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L589)

#### `GoToPreviousPage`
```csharp
public void GoToPreviousPage()
```
- **Returns**: `void`
- **XML Summary**: Goes to the previous page.
- **Is Extension Method**: No
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L618](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L618)

#### `GoToNextPage`
```csharp
public void GoToNextPage()
```
- **Returns**: `void`
- **XML Summary**: Goes to the next page.
- **Is Extension Method**: No
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L621](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L621)

#### `ActualSize`
```csharp
public void ActualSize()
```
- **Returns**: `void`
- **XML Summary**: Switches to actual size (100%).
- **Is Extension Method**: No
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L624](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L624)

#### `FitWidth`
```csharp
public void FitWidth()
```
- **Returns**: `void`
- **XML Summary**: Fits to width.
- **Is Extension Method**: No
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L631](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L631)

#### `FitHeight`
```csharp
public void FitHeight()
```
- **Returns**: `void`
- **XML Summary**: Fits to height.
- **Is Extension Method**: No
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L634](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L634)

#### `FitPage`
```csharp
public void FitPage()
```
- **Returns**: `void`
- **XML Summary**: Fits to page (both width and height, ensuring the whole page is shown).
- **Is Extension Method**: No
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L637](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L637)

#### `RotateClockwise`
```csharp
public void RotateClockwise()
```
- **Returns**: `void`
- **XML Summary**: Rotates the current page 90 degrees clockwise.
- **Is Extension Method**: No
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L640](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L640)

#### `Save`
```csharp
public void Save(string path)
```
- **Returns**: `void`
- **XML Summary**: Saves the current document to the specified path.
- **Is Extension Method**: No
- **Parameters**:
  - `string path`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L655](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L655)

#### `Save`
```csharp
public void Save()
```
- **Returns**: `void`
- **XML Summary**: Raises the save request. The subscriber saves if it provides a save path.
Used by the toolbar "Save" button: the host handles the file picker dialog.
- **Is Extension Method**: No
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L664](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L664)

#### `Print`
```csharp
public void Print()
```
- **Returns**: `void`
- **XML Summary**: Prints the current document. If <see cref="PrintService"/> is set, delegates to the print
service; otherwise raises the <see cref="PrintRequested"/> event for the host to provide
the printing implementation.
- **Is Extension Method**: No
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L676](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L676)

#### `PrintRange`
```csharp
public void PrintRange(int fromPage, int toPage)
```
- **Returns**: `void`
- **XML Summary**: Prints the specified page range (1-based).
- **Is Extension Method**: No
- **Parameters**:
  - `int fromPage`
  - `int toPage`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L691](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L691)

#### `CopySelectionAsync`
```csharp
public async Task CopySelectionAsync()
```
- **Returns**: `Task`
- **XML Summary**: Writes the currently selected text to the system clipboard.
- **Is Extension Method**: No
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L777](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L777)

#### `CopySelection`
```csharp
public void CopySelection()
```
- **Returns**: `void`
- **XML Summary**: Copies the currently selected text to the clipboard (synchronous call, ignores the async result).
- **Is Extension Method**: No
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L789](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L789)

#### `SelectAll`
```csharp
public void SelectAll()
```
- **Returns**: `void`
- **XML Summary**: Selects all text in the current document.
- **Is Extension Method**: No
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L792](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L792)

#### `DeSelectAll`
```csharp
public void DeSelectAll()
```
- **Returns**: `void`
- **XML Summary**: Cancels the current text selection.
- **Is Extension Method**: No
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L810](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L810)

#### `SearchAsync`
```csharp
public async Task<bool> SearchAsync(string text, bool matchCase, bool wholeWord)
```
- **Returns**: `Task<bool>`
- **XML Summary**: Searches the whole document for the specified text. Searching and page rendering run serially
through the PDFium serial queue (<see cref="RenderGate"/>) to avoid accessing the same document
concurrently. Returns whether any match was found.
- **Is Extension Method**: No
- **Parameters**:
  - `string text`
  - `bool matchCase`
  - `bool wholeWord`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L910](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L910)

#### `FindNext`
```csharp
public bool FindNext()
```
- **Returns**: `bool`
- **XML Summary**: Jumps to the next match. Returns false when there is no match or it has looped back to the first match (cyclic).
- **Is Extension Method**: No
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L965](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L965)

#### `FindPrevious`
```csharp
public bool FindPrevious()
```
- **Returns**: `bool`
- **XML Summary**: Jumps to the previous match. Returns false when there is no match or it has looped back to the last match (cyclic).
- **Is Extension Method**: No
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L968](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L968)

#### `ClearSearch`
```csharp
public void ClearSearch()
```
- **Returns**: `void`
- **XML Summary**: Clears the search and removes all match highlights.
- **Is Extension Method**: No
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L971](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L971)

#### `OnApplyTemplate`
```csharp
protected override void OnApplyTemplate(TemplateAppliedEventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Raises the OnApplyTemplate event.
- **Is Extension Method**: No
- **Parameters**:
  - `TemplateAppliedEventArgs e`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1115](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1115)

#### `LoadAsync`
```csharp
public Task LoadAsync(string path, string? password = null)
```
- **Returns**: `Task`
- **XML Summary**: Loads asynchronously.
- **Is Extension Method**: No
- **Parameters**:
  - `string path`
  - `string? password = null`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1158](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1158)

#### `LoadAsync`
```csharp
public Task LoadAsync(Stream stream, string? password = null)
```
- **Returns**: `Task`
- **XML Summary**: Loads asynchronously.
- **Is Extension Method**: No
- **Parameters**:
  - `Stream stream`
  - `string? password = null`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1167](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1167)

#### `CloseDocument`
```csharp
public void CloseDocument()
```
- **Returns**: `void`
- **XML Summary**: Performs the CloseDocument operation.
- **Is Extension Method**: No
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1173](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1173)

#### `NavigateToPage`
```csharp
public void NavigateToPage(int index)
```
- **Returns**: `void`
- **XML Summary**: Programmatic navigation to the specified page: updates <see cref="Page"/> and scrolls to that page.
Suitable for page-turn commands, bookmark jumps, internal link navigation, and similar active navigation scenarios.
- **Is Extension Method**: No
- **Parameters**:
  - `int index`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1380](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1380)

#### `GetPageBounds`
```csharp
public Rect GetPageBounds(int page)
```
- **Returns**: `Rect`
- **XML Summary**: Gets the bounds of the specified page in the scroll-content coordinate system (DIP); the page is horizontally centered and spacing is excluded.
- **Is Extension Method**: No
- **Parameters**:
  - `int page`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1460](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1460)

#### `GetPageViewportBounds`
```csharp
public Rect GetPageViewportBounds(int page)
```
- **Returns**: `Rect`
- **XML Summary**: Gets the bounds of the specified page in the viewport coordinate system (DIP), i.e. the content bounds minus the scroll offset.
- **Is Extension Method**: No
- **Parameters**:
  - `int page`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1470](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1470)

#### `BoundsToPdf`
```csharp
public PdfPageRectangle BoundsToPdf(Rect bounds)
```
- **Returns**: `PdfPageRectangle`
- **XML Summary**: Converts a viewport-coordinate rectangle to a PDF page rectangle (PDF user space, Y-axis up).
Returns <see cref="PdfPageRectangle.Empty"/> when the rectangle is not on any page.
- **Is Extension Method**: No
- **Parameters**:
  - `Rect bounds`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1485](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1485)

#### `TryGetRenderedPage`
```csharp
public bool TryGetRenderedPage(int page, out Bitmap? bitmap)
```
- **Returns**: `bool`
- **XML Summary**: Attempts to get the currently cached rendered bitmap for the specified page; returns
<see langword="false"/> when the page has not been rendered or has been released.
- **Is Extension Method**: No
- **Parameters**:
  - `int page`
  - `out Bitmap? bitmap`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1505](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1505)

#### `PointToPdf`
```csharp
public PdfPagePoint PointToPdf(Point point)
```
- **Returns**: `PdfPagePoint`
- **XML Summary**: Converts viewport coordinates to PDF page coordinates; returns <see cref="PdfPagePoint.Empty"/> when the coordinate is not on any page.
- **Is Extension Method**: No
- **Parameters**:
  - `Point point`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1518](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1518)

#### `PointFromPdf`
```csharp
public Point PointFromPdf(PdfPagePoint point)
```
- **Returns**: `Point`
- **XML Summary**: Converts PDF page coordinates to viewport coordinates.
- **Is Extension Method**: No
- **Parameters**:
  - `PdfPagePoint point`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1563](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1563)

#### `BoundsFromPdf`
```csharp
public Rect BoundsFromPdf(PdfPageRectangle bounds)
```
- **Returns**: `Rect`
- **XML Summary**: Converts a PDF page rectangle to a viewport-coordinate rectangle.
- **Is Extension Method**: No
- **Parameters**:
  - `PdfPageRectangle bounds`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1584](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1584)

#### `ScrollIntoView`
```csharp
public void ScrollIntoView(PdfPageRectangle bounds)
```
- **Returns**: `void`
- **XML Summary**: Scrolls so the specified PDF region becomes visible (trying to center the region in the viewport).
- **Is Extension Method**: No
- **Parameters**:
  - `PdfPageRectangle bounds`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1656](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1656)

#### `GetBoundedTextAsync`
```csharp
public async Task<string> GetBoundedTextAsync(PdfPageRectangle bounds)
```
- **Returns**: `Task<string>`
- **XML Summary**: OCR text extraction: extracts the text within the specified PDF user space region.
The region uses point coordinates with a bottom-left origin and Y axis up, consistent with what
<see cref="RegionSelected"/> reports.
- **Is Extension Method**: No
- **Parameters**:
  - `PdfPageRectangle bounds`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1741](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1741)

#### `RenderRegionAsync`
```csharp
public async Task<Stream?> RenderRegionAsync(PdfPageRectangle bounds, float dpiX, float dpiY)
```
- **Returns**: `Task<Stream?>`
- **XML Summary**: Region screenshot: renders the specified region into a PNG image stream (cross-platform).
The region uses PDF user space coordinates (bottom-left origin, Y axis up).
- **Is Extension Method**: No
- **Parameters**:
  - `PdfPageRectangle bounds`
  - `float dpiX`
  - `float dpiY`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1761](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1761)

#### `OnPointerPressed`
```csharp
protected override void OnPointerPressed(PointerPressedEventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Raises the OnPointerPressed event.
- **Is Extension Method**: No
- **Parameters**:
  - `PointerPressedEventArgs e`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1954](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1954)

#### `OnPointerMoved`
```csharp
protected override void OnPointerMoved(PointerEventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Raises the OnPointerMoved event.
- **Is Extension Method**: No
- **Parameters**:
  - `PointerEventArgs e`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1973](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1973)

#### `OnPointerReleased`
```csharp
protected override void OnPointerReleased(PointerReleasedEventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Raises the OnPointerReleased event.
- **Is Extension Method**: No
- **Parameters**:
  - `PointerReleasedEventArgs e`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L1992](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L1992)

#### `OnPointerCaptureLost`
```csharp
protected override void OnPointerCaptureLost(PointerCaptureLostEventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Raises the OnPointerCaptureLost event.
- **Is Extension Method**: No
- **Parameters**:
  - `PointerCaptureLostEventArgs e`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L2009](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L2009)

#### `OnKeyDown`
```csharp
protected override void OnKeyDown(KeyEventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Raises the OnKeyDown event.
- **Is Extension Method**: No
- **Parameters**:
  - `KeyEventArgs e`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L2023](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L2023)

#### `OnDetachedFromLogicalTree`
```csharp
protected override void OnDetachedFromLogicalTree(LogicalTreeAttachmentEventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Raises the OnDetachedFromLogicalTree event.
- **Is Extension Method**: No
- **Parameters**:
  - `LogicalTreeAttachmentEventArgs e`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L2151](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L2151)

#### `Dispose`
```csharp
public void Dispose()
```
- **Returns**: `void`
- **XML Summary**: Releases the managed and unmanaged resources held by the current instance.
- **Is Extension Method**: No
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L2183](/Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L2183)

### Events

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public event EventHandler? DocumentLoaded` | Raised when DocumentLoaded occurs. | [`L469`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L469) |
| `public event EventHandler<Exception>? DocumentLoadFailed` | Raised when DocumentLoadFailed occurs. | [`L473`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L473) |
| `public event EventHandler? PageChanged` | Raised when PageChanged occurs. | [`L477`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L477) |
| `public event EventHandler? ZoomChanged` | Raised when ZoomChanged occurs. | [`L481`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L481) |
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
| `public event PropertyChangedEventHandler? PropertyChanged` | Raised when PropertyChanged occurs. | [`L2200`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L2200) |

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `public static readonly StyledProperty<IPdfDocument?> DocumentProperty` | `AvaloniaProperty.Register<PdfViewer, IPdfDocument?>(nameof(Document))` | Gets or sets the value of DocumentProperty. | [`L101`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L101) |
| `public static readonly StyledProperty<int> PageProperty` | `AvaloniaProperty.Register<
        PdfViewer,
        int
    >(
        nameof(Page),
        0,
        coerce: (viewer, value) =>
            Math.Clamp(value, 0, Math.Max(0, ((PdfViewer)viewer).PageCount - 1))
    )` | Gets or sets the value of PageProperty. | [`L107`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L107) |
| `public static readonly DirectProperty<PdfViewer, int> PageCountProperty` | `AvaloniaProperty.RegisterDirect<PdfViewer, int>(nameof(PageCount), o => o.PageCount)` | Gets or sets the value of PageCountProperty. | [`L120`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L120) |
| `public static readonly StyledProperty<double> ZoomProperty` | `AvaloniaProperty.Register<
        PdfViewer,
        double
    >(
        nameof(Zoom),
        1d,
        coerce: (o, value) => Math.Clamp(value, ((PdfViewer)o).ZoomMin, ((PdfViewer)o).ZoomMax)
    )` | Gets or sets the value of ZoomProperty. | [`L126`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L126) |
| `public static readonly StyledProperty<double> ZoomMinProperty` | `AvaloniaProperty.Register<
        PdfViewer,
        double
    >(nameof(ZoomMin), 0.1d)` | Gets or sets the value of ZoomMinProperty. | [`L138`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L138) |
| `public static readonly StyledProperty<double> ZoomMaxProperty` | `AvaloniaProperty.Register<
        PdfViewer,
        double
    >(nameof(ZoomMax), 8d)` | Gets or sets the value of ZoomMaxProperty. | [`L146`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L146) |
| `public static readonly StyledProperty<double> ZoomFactorProperty` | `AvaloniaProperty.Register<
        PdfViewer,
        double
    >(nameof(ZoomFactor), 1.25d)` | Gets or sets the value of ZoomFactorProperty. | [`L154`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L154) |
| `public static readonly StyledProperty<PdfMouseWheelMode> MouseWheelModeProperty` | `AvaloniaProperty.Register<PdfViewer, PdfMouseWheelMode>(
            nameof(MouseWheelMode),
            PdfMouseWheelMode.PanAndZoom
        )` | Gets or sets the value of MouseWheelModeProperty. | [`L162`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L162) |
| `public static readonly StyledProperty<string?> DefaultPrinterProperty` | `AvaloniaProperty.Register<PdfViewer, string?>(nameof(DefaultPrinter))` | Gets or sets the value of DefaultPrinterProperty. | [`L171`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L171) |
| `public static readonly StyledProperty<PdfPrintMode> DefaultPrintModeProperty` | `AvaloniaProperty.Register<PdfViewer, PdfPrintMode>(
            nameof(DefaultPrintMode),
            PdfPrintMode.CutMargin
        )` | Gets or sets the value of DefaultPrintModeProperty. | [`L177`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L177) |
| `public static readonly StyledProperty<AvaloniaPdfViewerZoomMode> ZoomModeProperty` | `AvaloniaProperty.Register<PdfViewer, AvaloniaPdfViewerZoomMode>(
            nameof(ZoomMode),
            AvaloniaPdfViewerZoomMode.FitPage
        )` | Gets or sets the value of ZoomModeProperty. | [`L186`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L186) |
| `public static readonly StyledProperty<PdfRenderFlags> RenderFlagsProperty` | `AvaloniaProperty.Register<PdfViewer, PdfRenderFlags>(
            nameof(RenderFlags),
            PdfRenderFlags.Annotations | PdfRenderFlags.LcdText
        )` | Gets or sets the value of RenderFlagsProperty. | [`L195`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L195) |
| `public static readonly StyledProperty<bool> ShowToolbarProperty` | `AvaloniaProperty.Register<
        PdfViewer,
        bool
    >(nameof(ShowToolbar), true)` | Gets or sets the value of ShowToolbarProperty. | [`L204`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L204) |
| `public static readonly StyledProperty<double> PageSpacingProperty` | `AvaloniaProperty.Register<
        PdfViewer,
        double
    >(nameof(PageSpacing), 12d)` | Gets or sets the value of PageSpacingProperty. | [`L212`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L212) |
| `public static readonly StyledProperty<bool> ShowBookmarksProperty` | `AvaloniaProperty.Register<
        PdfViewer,
        bool
    >(nameof(ShowBookmarks), false)` | Gets or sets the value of ShowBookmarksProperty. | [`L220`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L220) |
| `public static readonly StyledProperty<AvaloniaPdfViewerCursorMode> CursorModeProperty` | `AvaloniaProperty.Register<PdfViewer, AvaloniaPdfViewerCursorMode>(
            nameof(CursorMode),
            AvaloniaPdfViewerCursorMode.Pan
        )` | Gets or sets the value of CursorModeProperty. | [`L228`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L228) |
| `public static readonly StyledProperty<bool> PanningEnabledProperty` | `AvaloniaProperty.Register<
        PdfViewer,
        bool
    >(nameof(PanningEnabled), true)` | Gets or sets the value of PanningEnabledProperty. | [`L237`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L237) |
| `public static readonly DirectProperty<         PdfViewer,         IReadOnlyList<PdfBookmarkNode>?     > BookmarksProperty` | `AvaloniaProperty.RegisterDirect<
        PdfViewer,
        IReadOnlyList<PdfBookmarkNode>?
    >(nameof(Bookmarks), o => o.Bookmarks)` | Gets or sets the value of BookmarksProperty. | [`L248`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L248) |
| `public static readonly DirectProperty<PdfViewer, bool> HasBookmarksProperty` | `AvaloniaProperty.RegisterDirect<PdfViewer, bool>(nameof(HasBookmarks), o => o.HasBookmarks)` | Gets or sets the value of HasBookmarksProperty. | [`L256`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L256) |
| `public static readonly DirectProperty<PdfViewer, bool> IsLoadingProperty` | `AvaloniaProperty.RegisterDirect<PdfViewer, bool>(nameof(IsLoading), o => o.IsLoading)` | Gets or sets the value of IsLoadingProperty. | [`L262`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L262) |
| `public static readonly DirectProperty<PdfViewer, Exception?> LoadErrorProperty` | `AvaloniaProperty.RegisterDirect<PdfViewer, Exception?>(nameof(LoadError), o => o.LoadError)` | Gets or sets the value of LoadErrorProperty. | [`L268`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L268) |

---

# AvaloniaPdfiumViewer.PrintFailedEventArgs

- **Assembly**: AvaloniaPdfiumViewer
- **Namespace**: AvaloniaPdfiumViewer
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [Avalonia/AvaloniaPdfiumViewer/PrintFailedEventArgs.cs:L6](/Avalonia/AvaloniaPdfiumViewer/PrintFailedEventArgs.cs#L6)
- **Inheritance / Implements**: EventArgs
- **Platform**: cross-platform / windows (conditional)
- **Target Frameworks**: net8.0, net8.0-windows
- **XML Summary**: Provides data for the <see cref="PdfViewer.PrintFailed"/> event.

## Declaration

```csharp
public sealed class PrintFailedEventArgs
```

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public Exception Exception` | The exception that caused the print failure. | [`L14`](Avalonia/AvaloniaPdfiumViewer/PrintFailedEventArgs.cs#L14) |

