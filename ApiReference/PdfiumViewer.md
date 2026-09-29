# PdfiumViewer 公共 API 声明清单

- **程序集**：`PdfiumViewer`
- **目标框架**：`net40; net45; net5.0-windows; net8.0-windows`
- **平台标识**：`windows`

---

# PdfiumViewer.AnnotMarker

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/AnnotMarker.cs:L9](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L9)
- **继承/实现**：IPdfMarker
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public  class AnnotMarker
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public AnnotMarker(int page, string author, string content, RectangleF bounds, double zoom, string fontName = null, double fontSize = 6, Color? backColor = null)` | 缺少 XML 文档 | [`L20`](PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L20) |
| `public AnnotMarker(int page, IPdfPageLink link, RectangleF bounds, double zoom)             : this(page, link?.Author, link?.Content, bounds, zoom)` | 缺少 XML 文档 | [`L32`](PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L32) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public int Page` | 缺少 XML 文档 | [`L11`](PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L11) |
| `public string Author` | 缺少 XML 文档 | [`L12`](PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L12) |
| `public string Content` | 缺少 XML 文档 | [`L13`](PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L13) |
| `public double FontSize` | 缺少 XML 文档 | [`L14`](PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L14) |
| `public string FontName` | 缺少 XML 文档 | [`L15`](PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L15) |
| `public Color BackColor` | 缺少 XML 文档 | [`L16`](PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L16) |

### 方法

#### `Draw`
```csharp
public void Draw(PdfRenderer renderer, Graphics graphics)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `PdfRenderer renderer`
  - `Graphics graphics`
- **源码**：[PdfiumViewer/PdfiumViewer/AnnotMarker.cs:L37](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L37)

---

# PdfiumViewer.Clipboard

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/Clipboard.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/Clipboard.cs#L8)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public  class Clipboard
```

### 方法

#### `OpenClipboard`
```csharp
[DllImport("User32")]
        public static extern bool OpenClipboard(IntPtr hWndNewOwner)
```
- **返回值**：`bool`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `IntPtr hWndNewOwner`
- **源码**：[PdfiumViewer/PdfiumViewer/Clipboard.cs:L10](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/Clipboard.cs#L10)

#### `CloseClipboard`
```csharp
[DllImport("User32")]
        public static extern bool CloseClipboard()
```
- **返回值**：`bool`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/Clipboard.cs:L13](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/Clipboard.cs#L13)

#### `EmptyClipboard`
```csharp
[DllImport("User32")]
        public static extern bool EmptyClipboard()
```
- **返回值**：`bool`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/Clipboard.cs:L16](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/Clipboard.cs#L16)

#### `IsClipboardFormatAvailable`
```csharp
[DllImport("User32")]
        public static extern bool IsClipboardFormatAvailable(int format)
```
- **返回值**：`bool`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `int format`
- **源码**：[PdfiumViewer/PdfiumViewer/Clipboard.cs:L19](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/Clipboard.cs#L19)

#### `GetClipboardData`
```csharp
[DllImport("User32")]
        public static extern IntPtr GetClipboardData(int uFormat)
```
- **返回值**：`IntPtr`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `int uFormat`
- **源码**：[PdfiumViewer/PdfiumViewer/Clipboard.cs:L22](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/Clipboard.cs#L22)

#### `SetClipboardData`
```csharp
[DllImport("User32", CharSet = CharSet.Unicode)]
        public static extern IntPtr SetClipboardData(int uFormat, IntPtr hMem)
```
- **返回值**：`IntPtr`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `int uFormat`
  - `IntPtr hMem`
- **源码**：[PdfiumViewer/PdfiumViewer/Clipboard.cs:L25](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/Clipboard.cs#L25)

#### `SetText`
```csharp
public static void SetText(string text)
```
- **返回值**：`void`
- **XML 摘要**：Adds text to the clipboard.
- **是否扩展方法**：否
- **参数说明**：
  - `string text`
- **源码**：[PdfiumViewer/PdfiumViewer/Clipboard.cs:L32](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/Clipboard.cs#L32)

---

# PdfiumViewer.ClipboardFormat

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/Clipboard.cs:L61](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/Clipboard.cs#L61)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public static class ClipboardFormat
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `public const int CF_TEXT` | `1` | Text format. Each line ends with a carriage return/linefeed (CR-LF) combination. A null character signals
the end of the data. Use this format for ANSI text. | [`L67`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L67) |
| `public const int CF_BITMAP` | `2` | A handle to a bitmap (<c>HBITMAP</c>). | [`L72`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L72) |
| `public const int CF_METAFILEPICT` | `3` | Handle to a metafile picture format as defined by the <c>METAFILEPICT</c> structure. When passing a
<c>CF_METAFILEPICT</c> handle by means of DDE, the application responsible for deleting <c>hMem</c> should
also free the metafile referred to by the <c>CF_METAFILEPICT</c> handle. | [`L79`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L79) |
| `public const int CF_SYLK` | `4` | Microsoft Symbolic Link (SYLK) format. | [`L84`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L84) |
| `public const int CF_DIF` | `5` | Software Arts' Data Interchange Format. | [`L89`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L89) |
| `public const int CF_TIFF` | `6` | Tagged-image file format. | [`L94`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L94) |
| `public const int CF_OEMTEXT` | `7` | Text format containing characters in the OEM character set. Each line ends with a carriage return/linefeed
(CR-LF) combination. A null character signals the end of the data. | [`L100`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L100) |
| `public const int CF_DIB` | `8` | A memory object containing a <c>BITMAPINFO</c> structure followed by the bitmap bits. | [`L105`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L105) |
| `public const int CF_PALETTE` | `9` | Handle to a color palette. Whenever an application places data in the clipboard that depends on or assumes
a color palette, it should place the palette on the clipboard as well. If the clipboard contains data in
the <see cref="CF_PALETTE"/> (logical color palette) format, the application should use the
<c>SelectPalette</c> and <c>RealizePalette</c> functions to realize (compare) any other data in the
clipboard against that logical palette. When displaying clipboard data, the clipboard always uses as its
current palette any object on the clipboard that is in the <c>CF_PALETTE</c> format. | [`L115`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L115) |
| `public const int CF_PENDATA` | `10` | Data for the pen extensions to the Microsoft Windows for Pen Computing. | [`L120`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L120) |
| `public const int CF_RIFF` | `11` | Represents audio data more complex than can be represented in a CF_WAVE standard wave format. | [`L125`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L125) |
| `public const int CF_WAVE` | `12` | Represents audio data in one of the standard wave formats, such as 11 kHz or 22 kHz PCM. | [`L130`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L130) |
| `public const int CF_UNICODETEXT` | `13` | Unicode text format. Each line ends with a carriage return/linefeed (CR-LF) combination. A null character
signals the end of the data. | [`L136`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L136) |
| `public const int CF_ENHMETAFILE` | `14` | A handle to an enhanced metafile (<c>HENHMETAFILE</c>). | [`L141`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L141) |
| `public const int CF_HDROP` | `15` | A handle to type <c>HDROP</c> that identifies a list of files. An application can retrieve information
about the files by passing the handle to the <c>DragQueryFile</c> function. | [`L147`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L147) |
| `public const int CF_LOCALE` | `16` | The data is a handle to the locale identifier associated with text in the clipboard. When you close the
clipboard, if it contains <c>CF_TEXT</c> data but no <c>CF_LOCALE</c> data, the system automatically sets
the <c>CF_LOCALE</c> format to the current input language. You can use the <c>CF_LOCALE</c> format to
associate a different locale with the clipboard text.
An application that pastes text from the clipboard can retrieve this format to determine which character
set was used to generate the text.
Note that the clipboard does not support plain text in multiple character sets. To achieve this, use a
formatted text data type such as RTF instead.
The system uses the code page associated with <c>CF_LOCALE</c> to implicitly convert from
<see cref="CF_TEXT"/> to <see cref="CF_UNICODETEXT"/>. Therefore, the correct code page table is used for
the conversion. | [`L162`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L162) |
| `public const int CF_DIBV5` | `17` | A memory object containing a <c>BITMAPV5HEADER</c> structure followed by the bitmap color space
information and the bitmap bits. | [`L168`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L168) |
| `public const int CF_OWNERDISPLAY` | `0x0080` | Owner-display format. The clipboard owner must display and update the clipboard viewer window, and receive
the <see cref="ClipboardMessages.WM_ASKCBFORMATNAME"/>, <see cref="ClipboardMessages.WM_HSCROLLCLIPBOARD"/>,
<see cref="ClipboardMessages.WM_PAINTCLIPBOARD"/>, <see cref="ClipboardMessages.WM_SIZECLIPBOARD"/>, and
<see cref="ClipboardMessages.WM_VSCROLLCLIPBOARD"/> messages. The <c>hMem</c> parameter must be <c>null</c>. | [`L176`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L176) |
| `public const int CF_DSPTEXT` | `0x0081` | Text display format associated with a private format. The <c>hMem</c> parameter must be a handle to data
that can be displayed in text format in lieu of the privately formatted data. | [`L182`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L182) |
| `public const int CF_DSPBITMAP` | `0x0082` | Bitmap display format associated with a private format. The <c>hMem</c> parameter must be a handle to
data that can be displayed in bitmap format in lieu of the privately formatted data. | [`L188`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L188) |
| `public const int CF_DSPMETAFILEPICT` | `0x0083` | Metafile-picture display format associated with a private format. The <c>hMem</c> parameter must be a
handle to data that can be displayed in metafile-picture format in lieu of the privately formatted data. | [`L194`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L194) |
| `public const int CF_DSPENHMETAFILE` | `0x008E` | Enhanced metafile display format associated with a private format. The <c>hMem</c> parameter must be a
handle to data that can be displayed in enhanced metafile format in lieu of the privately formatted data. | [`L200`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L200) |
| `public const int CF_GDIOBJFIRST` | `0x0300` | Start of a range of integer values for application-defined GDI object clipboard formats. The end of the
range is <see cref="CF_GDIOBJLAST"/>. Handles associated with clipboard formats in this range are not
automatically deleted using the <c>GlobalFree</c> function when the clipboard is emptied. Also, when using
values in this range, the <c>hMem</c> parameter is not a handle to a GDI object, but is a handle allocated
by the <c>GlobalAlloc</c> function with the <c>GMEM_MOVEABLE</c> flag. | [`L209`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L209) |
| `public const int CF_GDIOBJLAST` | `0x03FF` | See <see cref="CF_GDIOBJFIRST"/>. | [`L214`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L214) |
| `public const int CF_PRIVATEFIRST` | `0x0200` | Start of a range of integer values for private clipboard formats. The range ends with
<see cref="CF_PRIVATELAST"/>. Handles associated with private clipboard formats are not freed
automatically; the clipboard owner must free such handles, typically in response to the
<see cref="ClipboardMessages.WM_DESTROYCLIPBOARD"/> message. | [`L222`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L222) |
| `public const int CF_PRIVATELAST` | `0x02FF` | See <see cref="CF_PRIVATEFIRST"/>. | [`L227`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L227) |

---

# PdfiumViewer.CustomScrollControl

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L16](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L16)
- **继承/实现**：Control
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public  class CustomScrollControl
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public CustomScrollControl()` | 缺少 XML 文档 | [`L98`](PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L98) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `protected override CreateParams CreateParams` | 缺少 XML 文档 | [`L52`](PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L52) |
| `public override Rectangle DisplayRectangle` | 缺少 XML 文档 | [`L71`](PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L71) |
| `[Browsable(false)]         public bool HScroll` | 缺少 XML 文档 | [`L92`](PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L92) |
| `[Browsable(false)]         public bool VScroll` | 缺少 XML 文档 | [`L95`](PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L95) |

### 方法

#### `OnScroll`
```csharp
protected virtual void OnScroll(ScrollEventArgs se)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `ScrollEventArgs se`
- **源码**：[PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L26](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L26)

#### `OnDisplayRectangleChanged`
```csharp
protected virtual void OnDisplayRectangleChanged(EventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `EventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L36](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L36)

#### `OnSetCursor`
```csharp
protected virtual void OnSetCursor(SetCursorEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `SetCursorEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L45](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L45)

#### `SetDisplaySize`
```csharp
protected void SetDisplaySize(Size size)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `Size size`
- **源码**：[PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L108](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L108)

#### `OnLayout`
```csharp
protected override void OnLayout(LayoutEventArgs levent)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `LayoutEventArgs levent`
- **源码**：[PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L179](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L179)

#### `OnMouseWheel`
```csharp
protected override void OnMouseWheel(MouseEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `MouseEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L186](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L186)

#### `OnVisibleChanged`
```csharp
protected override void OnVisibleChanged(EventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `EventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L230](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L230)

#### `SetDisplayRectLocation`
```csharp
public void SetDisplayRectLocation(Point offset)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `Point offset`
- **源码**：[PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L238](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L238)

#### `SetDisplayRectLocation`
```csharp
public void SetDisplayRectLocation(Point offset, bool preserveContents)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `Point offset`
  - `bool preserveContents`
- **源码**：[PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L243](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L243)

#### `PerformScroll`
```csharp
public void PerformScroll(ScrollAction action, Orientation scrollBar)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `ScrollAction action`
  - `Orientation scrollBar`
- **源码**：[PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L528](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L528)

#### `WndProc`
```csharp
[EditorBrowsable(EditorBrowsableState.Advanced)]
#if NETFRAMEWORK
        [SecurityPermission(SecurityAction.LinkDemand, Flags = SecurityPermissionFlag.UnmanagedCode)]
#endif
        protected override void WndProc(ref System.Windows.Forms.Message m)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `ref System.Windows.Forms.Message m`
- **源码**：[PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L634](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L634)

#### `IsInputKey`
```csharp
protected override bool IsInputKey(Keys keyData)
```
- **返回值**：`bool`
- **XML 摘要**：Determines whether the specified key is a regular input key or a special key that requires preprocessing.
true if the specified key is a regular input key; otherwise, false.
</returns>
- **是否扩展方法**：否
- **参数说明**：
  - `Keys keyData`
- **源码**：[PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L674](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L674)

### 事件

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public event ScrollEventHandler Scroll` | 缺少 XML 文档 | [`L24`](PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L24) |
| `public event EventHandler DisplayRectangleChanged` | 缺少 XML 文档 | [`L34`](PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L34) |
| `public event SetCursorEventHandler SetCursor` | 缺少 XML 文档 | [`L43`](PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L43) |

---

# PdfiumViewer.DeleBoundedCut

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`delegate`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L29](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L29)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public  delegate DeleBoundedCut
```

### 方法

#### `DeleBoundedCut`
```csharp
public delegate void DeleBoundedCut(int page, Rectangle rectangle);
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `int page`
  - `Rectangle rectangle`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L29](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L29)

---

# PdfiumViewer.DeleBoundedText

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`delegate`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L23](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L23)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public  delegate DeleBoundedText
```

### 方法

#### `DeleBoundedText`
```csharp
public delegate void DeleBoundedText(int page, int x, int y, int x1, int y1, string txt, bool isEdit);
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `int page`
  - `int x`
  - `int y`
  - `int x1`
  - `int y1`
  - `string txt`
  - `bool isEdit`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L23](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L23)

---

# PdfiumViewer.DelePdfPoint

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`delegate`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L26](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L26)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public  delegate DelePdfPoint
```

### 方法

#### `DelePdfPoint`
```csharp
public delegate void DelePdfPoint(PdfPagePoint point);
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `PdfPagePoint point`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L26](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L26)

---

# PdfiumViewer.HitTest

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/HitTest.cs:L3](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/HitTest.cs#L3)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public  enum HitTest
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `Border = 18` | `18` | 缺少 XML 文档 | [`L5`](PdfiumViewer/PdfiumViewer/HitTest.cs#L5) |
| `Bottom = 15` | `15` | 缺少 XML 文档 | [`L6`](PdfiumViewer/PdfiumViewer/HitTest.cs#L6) |
| `BottomLeft = 16` | `16` | 缺少 XML 文档 | [`L7`](PdfiumViewer/PdfiumViewer/HitTest.cs#L7) |
| `BottomRight = 17` | `17` | 缺少 XML 文档 | [`L8`](PdfiumViewer/PdfiumViewer/HitTest.cs#L8) |
| `Caption = 2` | `2` | 缺少 XML 文档 | [`L9`](PdfiumViewer/PdfiumViewer/HitTest.cs#L9) |
| `Client = 1` | `1` | 缺少 XML 文档 | [`L10`](PdfiumViewer/PdfiumViewer/HitTest.cs#L10) |
| `CloseButton = 20` | `20` | 缺少 XML 文档 | [`L11`](PdfiumViewer/PdfiumViewer/HitTest.cs#L11) |
| `Error = -2` | `-2` | 缺少 XML 文档 | [`L12`](PdfiumViewer/PdfiumViewer/HitTest.cs#L12) |
| `GrowBox = 4` | `4` | 缺少 XML 文档 | [`L13`](PdfiumViewer/PdfiumViewer/HitTest.cs#L13) |
| `HelpButton = 21` | `21` | 缺少 XML 文档 | [`L14`](PdfiumViewer/PdfiumViewer/HitTest.cs#L14) |
| `HorizontalScroll = 6` | `6` | 缺少 XML 文档 | [`L15`](PdfiumViewer/PdfiumViewer/HitTest.cs#L15) |
| `Left = 10` | `10` | 缺少 XML 文档 | [`L16`](PdfiumViewer/PdfiumViewer/HitTest.cs#L16) |
| `MaximizeButton = 9` | `9` | 缺少 XML 文档 | [`L17`](PdfiumViewer/PdfiumViewer/HitTest.cs#L17) |
| `Menu = 5` | `5` | 缺少 XML 文档 | [`L18`](PdfiumViewer/PdfiumViewer/HitTest.cs#L18) |
| `MinimizeButton = 8` | `8` | 缺少 XML 文档 | [`L19`](PdfiumViewer/PdfiumViewer/HitTest.cs#L19) |
| `Nowhere = 0` | `0` | 缺少 XML 文档 | [`L20`](PdfiumViewer/PdfiumViewer/HitTest.cs#L20) |
| `Object = 19` | `19` | 缺少 XML 文档 | [`L21`](PdfiumViewer/PdfiumViewer/HitTest.cs#L21) |
| `Right = 11` | `11` | 缺少 XML 文档 | [`L22`](PdfiumViewer/PdfiumViewer/HitTest.cs#L22) |
| `SystemMenu = 3` | `3` | 缺少 XML 文档 | [`L23`](PdfiumViewer/PdfiumViewer/HitTest.cs#L23) |
| `Top = 12` | `12` | 缺少 XML 文档 | [`L24`](PdfiumViewer/PdfiumViewer/HitTest.cs#L24) |
| `TopLeft = 13` | `13` | 缺少 XML 文档 | [`L25`](PdfiumViewer/PdfiumViewer/HitTest.cs#L25) |
| `TopRight = 14` | `14` | 缺少 XML 文档 | [`L26`](PdfiumViewer/PdfiumViewer/HitTest.cs#L26) |
| `Transparent = -1` | `-1` | 缺少 XML 文档 | [`L27`](PdfiumViewer/PdfiumViewer/HitTest.cs#L27) |
| `VerticalScroll = 7` | `7` | 缺少 XML 文档 | [`L28`](PdfiumViewer/PdfiumViewer/HitTest.cs#L28) |

---

# PdfiumViewer.IPdfMarker

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`interface`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/IPdfMarker.cs:L11](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/IPdfMarker.cs#L11)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：Represents a marker on a PDF page.

## 声明

```csharp
public  interface IPdfMarker
```

---

# PdfiumViewer.LinkClickEventArgs

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/LinkClickEventHandler.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/LinkClickEventHandler.cs#L8)
- **继承/实现**：HandledEventArgs
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public  class LinkClickEventArgs
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public LinkClickEventArgs(IPdfPageLink link)` | 缺少 XML 文档 | [`L15`](PdfiumViewer/PdfiumViewer/LinkClickEventHandler.cs#L15) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public IPdfPageLink Link` | Gets the link that was clicked. | [`L13`](PdfiumViewer/PdfiumViewer/LinkClickEventHandler.cs#L13) |

---

# PdfiumViewer.LinkClickEventHandler

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`delegate`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/LinkClickEventHandler.cs:L21](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/LinkClickEventHandler.cs#L21)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public  delegate LinkClickEventHandler
```

### 方法

#### `LinkClickEventHandler`
```csharp
public delegate void LinkClickEventHandler(object sender, LinkClickEventArgs e);
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `object sender`
  - `LinkClickEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/LinkClickEventHandler.cs:L21](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/LinkClickEventHandler.cs#L21)

---

# PdfiumViewer.MouseWheelMode

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/MouseWheelMode.cs:L9](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/MouseWheelMode.cs#L9)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public  enum MouseWheelMode
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `PanAndZoom = 0` | `0` | 缺少 XML 文档 | [`L11`](PdfiumViewer/PdfiumViewer/MouseWheelMode.cs#L11) |
| `Pan = 1` | `1` | 缺少 XML 文档 | [`L12`](PdfiumViewer/PdfiumViewer/MouseWheelMode.cs#L12) |
| `Zoom = 2` | `2` | 缺少 XML 文档 | [`L13`](PdfiumViewer/PdfiumViewer/MouseWheelMode.cs#L13) |

---

# PdfiumViewer.PanningZoomingScrollControl

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L12](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L12)
- **继承/实现**：CustomScrollControl
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public  class PanningZoomingScrollControl
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `protected PanningZoomingScrollControl()` | 缺少 XML 文档 | [`L91`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L91) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `[Browsable(false)]         [DefaultValue(1.0)]         public double Zoom` | Gets or sets the current zoom level. | [`L66`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L66) |
| `[DefaultValue(DefaultZoomFactor)]         public double ZoomFactor` | 缺少 XML 文档 | [`L88`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L88) |
| `[DefaultValue(DefaultZoomMin)]         public double ZoomMin` | 缺少 XML 文档 | [`L98`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L98) |
| `[DefaultValue(DefaultZoomMax)]         public double ZoomMax` | 缺少 XML 文档 | [`L109`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L109) |
| `[DefaultValue(MouseWheelMode.PanAndZoom)]         public MouseWheelMode MouseWheelMode` | 缺少 XML 文档 | [`L136`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L136) |

### 方法

#### `OnZoomChanged`
```csharp
protected virtual void OnZoomChanged(EventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `EventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L55](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L55)

#### `SetZoom`
```csharp
protected virtual void SetZoom(double value, Point? focus)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `double value`
  - `Point? focus`
- **源码**：[PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L79](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L79)

#### `ZoomIn`
```csharp
public void ZoomIn()
```
- **返回值**：`void`
- **XML 摘要**：Zooms the PDF document in one step.
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L123](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L123)

#### `ZoomOut`
```csharp
public void ZoomOut()
```
- **返回值**：`void`
- **XML 摘要**：Zooms the PDF document out one step.
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L131](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L131)

#### `OnMouseWheel`
```csharp
protected override void OnMouseWheel(MouseEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：Raises the <see cref="E:System.Windows.Forms.Control.MouseWheel"/> event.
- **是否扩展方法**：否
- **参数说明**：
  - `MouseEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L143](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L143)

#### `GetDocumentBounds`
```csharp
protected virtual Rectangle GetDocumentBounds()
```
- **返回值**：`Rectangle`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L181](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L181)

#### `IsInputKey`
```csharp
protected override bool IsInputKey(Keys keyData)
```
- **返回值**：`bool`
- **XML 摘要**：Determines whether the specified key is a regular input key or a special key that requires preprocessing.
true if the specified key is a regular input key; otherwise, false.
</returns>
- **是否扩展方法**：否
- **参数说明**：
  - `Keys keyData`
- **源码**：[PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L193](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L193)

#### `OnSetCursor`
```csharp
protected override void OnSetCursor(SetCursorEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `SetCursorEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L246](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L246)

#### `OnLayout`
```csharp
protected override void OnLayout(LayoutEventArgs levent)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `LayoutEventArgs levent`
- **源码**：[PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L254](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L254)

#### `OnMouseDown`
```csharp
protected override void OnMouseDown(MouseEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `MouseEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L261](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L261)

#### `OnMouseMove`
```csharp
protected override void OnMouseMove(MouseEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `MouseEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L273](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L273)

#### `OnMouseUp`
```csharp
protected override void OnMouseUp(MouseEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `MouseEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L285](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L285)

### 事件

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public event EventHandler ZoomChanged` | 缺少 XML 文档 | [`L37`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L37) |

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `public const double DefaultZoomMin` | `0.1` | 缺少 XML 文档 | [`L14`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L14) |
| `public const double DefaultZoomMax` | `5` | 缺少 XML 文档 | [`L15`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L15) |
| `public const double DefaultZoomFactor` | `1.2` | 缺少 XML 文档 | [`L16`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L16) |
| `public  bool PanningEnabled` | `true` | If true, cursor will be a hand and the mouse can be used to pan
within the document.  If false, cursor will be an arrow and
mouse operations can be defined by consumers of the control. | [`L44`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L44) |

---

# PdfiumViewer.PasswordForm

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/PasswordForm.cs:L11](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PasswordForm.cs#L11)
- **继承/实现**：Form
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public partial class PasswordForm
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PasswordForm()` | 缺少 XML 文档 | [`L18`](PdfiumViewer/PdfiumViewer/PasswordForm.cs#L18) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public string Password` | 缺少 XML 文档 | [`L13`](PdfiumViewer/PdfiumViewer/PasswordForm.cs#L13) |

---

# PdfiumViewer.PdfDocumentGdi

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfDocumentGdi.cs:L13](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfDocumentGdi.cs#L13)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：Provides functionality to render a PDF document.

## 声明

```csharp
public  class PdfDocumentGdi
```

### 方法

#### `Load`
```csharp
public static IPdfDocument Load(IWin32Window owner, string path, string password = null)
```
- **返回值**：`IPdfDocument`
- **XML 摘要**：Initializes a new instance of the PdfDocument class with the provided path.
- **是否扩展方法**：否
- **参数说明**：
  - `IWin32Window owner`
  - `string path`
  - `string password = null`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfDocumentGdi.cs:L23](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfDocumentGdi.cs#L23)

#### `Load`
```csharp
public static IPdfDocument Load(IWin32Window owner, byte[] buffer, int size = -1, string password = null)
```
- **返回值**：`IPdfDocument`
- **XML 摘要**：Initializes a new instance of the PdfDocument class with the provided buffer.
- **是否扩展方法**：否
- **参数说明**：
  - `IWin32Window owner`
  - `byte[] buffer`
  - `int size = -1`
  - `string password = null`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfDocumentGdi.cs:L64](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfDocumentGdi.cs#L64)

#### `Load`
```csharp
public static IPdfDocument Load(IWin32Window owner, Stream stream, string password = null)
```
- **返回值**：`IPdfDocument`
- **XML 摘要**：Initializes a new instance of the PdfDocument class with the provided Stream.
- **是否扩展方法**：否
- **参数说明**：
  - `IWin32Window owner`
  - `Stream stream`
  - `string password = null`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfDocumentGdi.cs:L112](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfDocumentGdi.cs#L112)

---

# PdfiumViewer.PdfMarker

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfMarker.cs:L12](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfMarker.cs#L12)
- **继承/实现**：IPdfMarker
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public  class PdfMarker
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfMarker(int page, RectangleF bounds, Color color)             : this(page, bounds, color, Color.Transparent, 0)` | 缺少 XML 文档 | [`L20`](PdfiumViewer/PdfiumViewer/PdfMarker.cs#L20) |
| `public PdfMarker(int page, RectangleF bounds, Color color, Color borderColor, float borderWidth)` | 缺少 XML 文档 | [`L25`](PdfiumViewer/PdfiumViewer/PdfMarker.cs#L25) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public int Page` | 缺少 XML 文档 | [`L14`](PdfiumViewer/PdfiumViewer/PdfMarker.cs#L14) |
| `public RectangleF Bounds` | 缺少 XML 文档 | [`L15`](PdfiumViewer/PdfiumViewer/PdfMarker.cs#L15) |
| `public Color Color` | 缺少 XML 文档 | [`L16`](PdfiumViewer/PdfiumViewer/PdfMarker.cs#L16) |
| `public Color BorderColor` | 缺少 XML 文档 | [`L17`](PdfiumViewer/PdfiumViewer/PdfMarker.cs#L17) |
| `public float BorderWidth` | 缺少 XML 文档 | [`L18`](PdfiumViewer/PdfiumViewer/PdfMarker.cs#L18) |

### 方法

#### `Draw`
```csharp
public void Draw(PdfRenderer renderer, Graphics graphics)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `PdfRenderer renderer`
  - `Graphics graphics`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfMarker.cs:L34](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfMarker.cs#L34)

---

# PdfiumViewer.PdfMarkerCollection

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs:L10](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs#L10)
- **继承/实现**：Collection<IPdfMarker>
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public  class PdfMarkerCollection
```

### 方法

#### `ClearItems`
```csharp
protected override void ClearItems()
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs:L14](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs#L14)

#### `InsertItem`
```csharp
protected override void InsertItem(int index, IPdfMarker item)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `int index`
  - `IPdfMarker item`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs:L21](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs#L21)

#### `RemoveItem`
```csharp
protected override void RemoveItem(int index)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `int index`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs:L28](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs#L28)

#### `SetItem`
```csharp
protected override void SetItem(int index, IPdfMarker item)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `int index`
  - `IPdfMarker item`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs:L35](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs#L35)

#### `OnCollectionChanged`
```csharp
protected virtual void OnCollectionChanged(EventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `EventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs:L42](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs#L42)

### 事件

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public event EventHandler CollectionChanged` | 缺少 XML 文档 | [`L12`](PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs#L12) |

---

# PdfiumViewer.PdfOperate

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfOperate.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfOperate.cs#L8)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public  enum PdfOperate
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `None = 0` | `0` | 缺少 XML 文档 | [`L10`](PdfiumViewer/PdfiumViewer/PdfOperate.cs#L10) |
| `Matching = 1` | `1` | 缺少 XML 文档 | [`L11`](PdfiumViewer/PdfiumViewer/PdfOperate.cs#L11) |
| `Shear = 2` | `2` | 缺少 XML 文档 | [`L12`](PdfiumViewer/PdfiumViewer/PdfOperate.cs#L12) |
| `Copy = 3` | `3` | 缺少 XML 文档 | [`L13`](PdfiumViewer/PdfiumViewer/PdfOperate.cs#L13) |
| `Edit = 4` | `4` | 缺少 XML 文档 | [`L14`](PdfiumViewer/PdfiumViewer/PdfOperate.cs#L14) |

---

# PdfiumViewer.PdfRenderer

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L21](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L21)
- **继承/实现**：PanningZoomingScrollControl
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：Control to render PDF documents.

## 声明

```csharp
public  class PdfRenderer
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfRenderer()` | Initializes a new instance of the PdfRenderer class. | [`L777`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L777) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public string TextEditFontPath` | The full TrueType font path used to generate a new subset of fonts when editing text.
After setting, modifying the text will generate a new subset with "all edited text",
And replace the text object that may be missing words in the original PDF with a new font object.
At present, the subset only supports independent TTF (glyf/loca), not ttc/cff/cff2. | [`L90`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L90) |
| `public bool ReuseEmbeddedTextEditFonts` | Whether to allow reusing other fonts already embedded in the PDF that can cover the edited text.
A font with the same name as the original text object is preferred; note that other fonts may still change the glyph appearance. | [`L107`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L107) |
| `public IPdfDocument Document` | The associated PDF document. | [`L112`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L112) |
| `public PdfOperate PdfOperate` | 缺少 XML 文档 | [`L114`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L114) |
| `public bool IsEditMinimum` | more FPDF_PAGEOBJ_PATH will be effect select,so default edit text and image | [`L567`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L567) |
| `[DefaultValue(true)]         public new bool TabStop` | Gets or sets a value indicating whether the user can give the focus to this control using the TAB key.
true if the user can give the focus to the control using the TAB key; otherwise, false. The default is true.Note:This property will always return true for an instance of the <see cref="T:System.Windows.Forms.Form"/> class.
</returns>
<filterpriority>1</filterpriority><PermissionSet><IPermission class="System.Security.Permissions.EnvironmentPermission, mscorlib, Version=2.0.3600.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" version="1" Unrestricted="true"/><IPermission class="System.Security.Permissions.FileIOPermission, mscorlib, Version=2.0.3600.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" version="1" Unrestricted="true"/><IPermission class="System.Security.Permissions.SecurityPermission, mscorlib, Version=2.0.3600.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" version="1" Flags="UnmanagedCode, ControlEvidence"/><IPermission class="System.Diagnostics.PerformanceCounterPermission, System, Version=2.0.3600.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" version="1" Unrestricted="true"/></PermissionSet> | [`L578`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L578) |
| `public int Page` | Gets or sets the currently focused page. | [`L588`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L588) |
| `public WinFormsPdfViewerZoomMode ZoomMode` | Gets or sets the way the document should be zoomed initially. | [`L689`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L689) |
| `public DotPdfium.Models.PdfRotation Rotation` | Gets or sets the current rotation of the PDF document. | [`L702`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L702) |
| `public bool IsTextSelected` | Indicates whether the user currently has text selected | [`L720`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L720) |
| `public string SelectedText` | Gets the currently selected text | [`L738`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L738) |
| `public PdfMarkerCollection Markers` | Gets a collection with all markers. | [`L772`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L772) |

### 方法

#### `PrepareForSave`
```csharp
public void PrepareForSave()
```
- **返回值**：`void`
- **XML 摘要**：Commit an active text edit before saving the document.
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L319](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L319)

#### `GetOuterBounds`
```csharp
public Rectangle GetOuterBounds(int page)
```
- **返回值**：`Rectangle`
- **XML 摘要**：Get the outer bounds of the page.
- **是否扩展方法**：否
- **参数说明**：
  - `int page`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L635](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L635)

#### `GetBoundsOffset`
```csharp
public Rectangle GetBoundsOffset(int page)
```
- **返回值**：`Rectangle`
- **XML 摘要**：Get the  BoundsOffset of the page.
- **是否扩展方法**：否
- **参数说明**：
  - `int page`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L648](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L648)

#### `GetBounds`
```csharp
public Rectangle GetBounds(int page)
```
- **返回值**：`Rectangle`
- **XML 摘要**：Get the  Bounds of the page.
- **是否扩展方法**：否
- **参数说明**：
  - `int page`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L664](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L664)

#### `GetImage`
```csharp
public System.Drawing.Image GetImage(int page)
```
- **返回值**：`System.Drawing.Image`
- **XML 摘要**：Get the image of the page.
- **是否扩展方法**：否
- **参数说明**：
  - `int page`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L678](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L678)

#### `PointToPdf`
```csharp
public PdfPagePoint PointToPdf(Point location)
```
- **返回值**：`PdfPagePoint`
- **XML 摘要**：Converts client coordinates to PDF coordinates.
- **是否扩展方法**：否
- **参数说明**：
  - `Point location`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L799](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L799)

#### `PointToLogicalPdf`
```csharp
public PdfPagePoint PointToLogicalPdf(Point location)
```
- **返回值**：`PdfPagePoint`
- **XML 摘要**：Converts client coordinates to PDF user space coordinates.
- **是否扩展方法**：否
- **参数说明**：
  - `Point location`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L841](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L841)

#### `PointFromPdf`
```csharp
public Point PointFromPdf(PdfPagePoint point)
```
- **返回值**：`Point`
- **XML 摘要**：Converts a PDF point to a client point.
- **是否扩展方法**：否
- **参数说明**：
  - `PdfPagePoint point`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L851](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L851)

#### `BoundsToPdf`
```csharp
public PdfPageRectangle BoundsToPdf(Rectangle bounds)
```
- **返回值**：`PdfPageRectangle`
- **XML 摘要**：Converts client bounds to PDF bounds.
- **是否扩展方法**：否
- **参数说明**：
  - `Rectangle bounds`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L876](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L876)

#### `BoundsToLogicalPdf`
```csharp
public PdfPageRectangle BoundsToLogicalPdf(Rectangle bounds)
```
- **返回值**：`PdfPageRectangle`
- **XML 摘要**：Converts client bounds to normalized PDF user space bounds.
- **是否扩展方法**：否
- **参数说明**：
  - `Rectangle bounds`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L894](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L894)

#### `RenderLogicalBounds`
```csharp
public Image RenderLogicalBounds(
            int page,
            RectangleF bounds,
            int width,
            int height,
            int dpiX,
            int dpiY,
            DotPdfium.Models.PdfRenderFlags flags
        )
```
- **返回值**：`Image`
- **XML 摘要**：Renders PDF user space bounds without exposing render clip coordinate conversion to callers.
- **是否扩展方法**：否
- **参数说明**：
  - `int page`
  - `RectangleF bounds`
  - `int width`
  - `int height`
  - `int dpiX`
  - `int dpiY`
  - `DotPdfium.Models.PdfRenderFlags flags`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L931](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L931)

#### `BoundsFromPdf`
```csharp
public Rectangle BoundsFromPdf(PdfPageRectangle bounds)
```
- **返回值**：`Rectangle`
- **XML 摘要**：Converts PDF bounds to client bounds.
- **是否扩展方法**：否
- **参数说明**：
  - `PdfPageRectangle bounds`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L957](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L957)

#### `OnLayout`
```csharp
protected override void OnLayout(LayoutEventArgs levent)
```
- **返回值**：`void`
- **XML 摘要**：Raises the <see cref="E:System.Windows.Forms.Control.Layout"/> event.
- **是否扩展方法**：否
- **参数说明**：
  - `LayoutEventArgs levent`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1022](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1022)

#### `OnZoomChanged`
```csharp
protected override void OnZoomChanged(EventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：Called when the zoom level changes.
- **是否扩展方法**：否
- **参数说明**：
  - `EventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1033](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1033)

#### `OnKeyDown`
```csharp
protected override void OnKeyDown(KeyEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `KeyEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1042](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1042)

#### `DeSelectAll`
```csharp
public void DeSelectAll()
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1071](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1071)

#### `SelectAll`
```csharp
public void SelectAll()
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1079](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1079)

#### `CopySelection`
```csharp
public void CopySelection()
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1094](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1094)

#### `RemoveObject`
```csharp
public void RemoveObject()
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1104](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1104)

#### `Load`
```csharp
public void Load(IPdfDocument document)
```
- **返回值**：`void`
- **XML 摘要**：Load a <see cref="IPdfDocument"/> into the control.
- **是否扩展方法**：否
- **参数说明**：
  - `IPdfDocument document`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1134](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1134)

#### `OnPaint`
```csharp
protected override void OnPaint(PaintEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：Raises the <see cref="E:System.Windows.Forms.Control.Paint"/> event.
- **是否扩展方法**：否
- **参数说明**：
  - `PaintEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1342](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1342)

#### `GetDocumentBounds`
```csharp
protected override Rectangle GetDocumentBounds()
```
- **返回值**：`Rectangle`
- **XML 摘要**：Gets the document bounds.
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1466](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1466)

#### `OnSetCursor`
```csharp
protected override void OnSetCursor(SetCursorEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：Called whent he cursor changes.
- **是否扩展方法**：否
- **参数说明**：
  - `SetCursorEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1506](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1506)

#### `OnMouseDown`
```csharp
protected override void OnMouseDown(MouseEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `MouseEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1596](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1596)

#### `OnMouseUp`
```csharp
protected override void OnMouseUp(MouseEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `MouseEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1627](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1627)

#### `OnMouseMove`
```csharp
protected override void OnMouseMove(MouseEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `MouseEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1652](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1652)

#### `OnMouseDoubleClick`
```csharp
protected override void OnMouseDoubleClick(MouseEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `MouseEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1677](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1677)

#### `OnLinkClick`
```csharp
protected virtual void OnLinkClick(LinkClickEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：Called when a link is clicked.
- **是否扩展方法**：否
- **参数说明**：
  - `LinkClickEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L2618](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L2618)

#### `RotateLeft`
```csharp
public void RotateLeft()
```
- **返回值**：`void`
- **XML 摘要**：Rotate the PDF document left.
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L2628](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L2628)

#### `RotateRight`
```csharp
public void RotateRight()
```
- **返回值**：`void`
- **XML 摘要**：Rotate the PDF document right.
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L2636](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L2636)

#### `SetZoom`
```csharp
protected override void SetZoom(double zoom, Point? focus)
```
- **返回值**：`void`
- **XML 摘要**：Called when the zoom level changes.
- **是否扩展方法**：否
- **参数说明**：
  - `double zoom`
  - `Point? focus`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L2671](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L2671)

#### `ScrollIntoView`
```csharp
public void ScrollIntoView(PdfPageRectangle bounds)
```
- **返回值**：`void`
- **XML 摘要**：Scroll the PDF bounds into view.
- **是否扩展方法**：否
- **参数说明**：
  - `PdfPageRectangle bounds`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L2856](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L2856)

#### `ScrollIntoView`
```csharp
public void ScrollIntoView(Rectangle rectangle)
```
- **返回值**：`void`
- **XML 摘要**：Scroll the client rectangle into view.
- **是否扩展方法**：否
- **参数说明**：
  - `Rectangle rectangle`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L2865](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L2865)

#### `Dispose`
```csharp
protected override void Dispose(bool disposing)
```
- **返回值**：`void`
- **XML 摘要**：Releases the unmanaged resources used by the <see cref="T:System.Windows.Forms.Control"/> and its child controls and optionally releases the managed resources.
- **是否扩展方法**：否
- **参数说明**：
  - `bool disposing`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L2938](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L2938)

### 事件

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public event DeleBoundedText BoundedTextHandler` | 缺少 XML 文档 | [`L24`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L24) |
| `public event DelePdfPoint PdfPointhandler` | 缺少 XML 文档 | [`L27`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L27) |
| `public event DeleBoundedCut BoundedCutHandler` | 缺少 XML 文档 | [`L30`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L30) |
| `public event LinkClickEventHandler LinkClick` | Occurs when a link in the pdf document is clicked. | [`L2612`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L2612) |

---

# PdfiumViewer.PdfSearchManager

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfSearchManager.cs:L13](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfSearchManager.cs#L13)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：Helper class for searching through PDF documents.

## 声明

```csharp
public  class PdfSearchManager
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfSearchManager(PdfRenderer renderer)` | Creates a new instance of the search manager. | [`L86`](PdfiumViewer/PdfiumViewer/PdfSearchManager.cs#L86) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfRenderer Renderer` | The renderer associated with the search manager. | [`L24`](PdfiumViewer/PdfiumViewer/PdfSearchManager.cs#L24) |
| `public bool MatchCase` | Gets or sets whether to match case. | [`L29`](PdfiumViewer/PdfiumViewer/PdfSearchManager.cs#L29) |
| `public bool MatchWholeWord` | Gets or sets whether to match whole words. | [`L34`](PdfiumViewer/PdfiumViewer/PdfSearchManager.cs#L34) |
| `public Color MatchColor` | Gets or sets the color of matched search terms. | [`L39`](PdfiumViewer/PdfiumViewer/PdfSearchManager.cs#L39) |
| `public Color MatchBorderColor` | Gets or sets the border color of matched search terms. | [`L44`](PdfiumViewer/PdfiumViewer/PdfSearchManager.cs#L44) |
| `public float MatchBorderWidth` | Gets or sets the border width of matched search terms. | [`L49`](PdfiumViewer/PdfiumViewer/PdfSearchManager.cs#L49) |
| `public Color CurrentMatchColor` | Gets or sets the color of the current match. | [`L54`](PdfiumViewer/PdfiumViewer/PdfSearchManager.cs#L54) |
| `public Color CurrentMatchBorderColor` | Gets or sets the border color of the current match. | [`L59`](PdfiumViewer/PdfiumViewer/PdfSearchManager.cs#L59) |
| `public float CurrentMatchBorderWidth` | Gets or sets the border width of the current match. | [`L64`](PdfiumViewer/PdfiumViewer/PdfSearchManager.cs#L64) |
| `public bool HighlightAllMatches` | Gets or sets whether all matches should be highlighted. | [`L69`](PdfiumViewer/PdfiumViewer/PdfSearchManager.cs#L69) |

### 方法

#### `Search`
```csharp
public bool Search(string text)
```
- **返回值**：`bool`
- **XML 摘要**：Searches for the specified text.
- **是否扩展方法**：否
- **参数说明**：
  - `string text`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfSearchManager.cs:L103](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfSearchManager.cs#L103)

#### `FindNext`
```csharp
public bool FindNext(bool forward)
```
- **返回值**：`bool`
- **XML 摘要**：Find the next matched term.
- **是否扩展方法**：否
- **参数说明**：
  - `bool forward`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfSearchManager.cs:L150](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfSearchManager.cs#L150)

#### `Reset`
```csharp
public void Reset()
```
- **返回值**：`void`
- **XML 摘要**：Resets the search manager.
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/PdfSearchManager.cs:L212](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfSearchManager.cs#L212)

---

# PdfiumViewer.PdfViewer

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfViewer.cs:L16](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfViewer.cs#L16)
- **继承/实现**：UserControl
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：Control to host PDF documents with support for printing.

## 声明

```csharp
public partial class PdfViewer
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfViewer()` | Initializes a new instance of the PdfViewer class. | [`L145`](PdfiumViewer/PdfiumViewer/PdfViewer.cs#L145) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `[DefaultValue(null)]         public IPdfDocument Document` | Gets or sets the PDF document. | [`L29`](PdfiumViewer/PdfiumViewer/PdfViewer.cs#L29) |
| `public PdfRenderer Renderer` | Get the <see cref="PdfRenderer"/> that renders the PDF document. | [`L50`](PdfiumViewer/PdfiumViewer/PdfViewer.cs#L50) |
| `[DefaultValue(null)]         public string DefaultDocumentName` | Gets or sets the default document name used when saving the document. | [`L58`](PdfiumViewer/PdfiumViewer/PdfViewer.cs#L58) |
| `[DefaultValue(PdfPrintMode.CutMargin)]         public PdfPrintMode DefaultPrintMode` | Gets or sets the default print mode. | [`L64`](PdfiumViewer/PdfiumViewer/PdfViewer.cs#L64) |
| `[DefaultValue(WinFormsPdfViewerZoomMode.FitHeight)]         public WinFormsPdfViewerZoomMode ZoomMode` | Gets or sets the way the document should be zoomed initially. | [`L70`](PdfiumViewer/PdfiumViewer/PdfViewer.cs#L70) |
| `[DefaultValue(true)]         public bool ShowToolbar` | Gets or sets whether the toolbar should be shown. | [`L80`](PdfiumViewer/PdfiumViewer/PdfViewer.cs#L80) |
| `[DefaultValue(true)]         public bool ShowBookmarks` | Gets or sets whether the bookmarks panel should be shown. | [`L90`](PdfiumViewer/PdfiumViewer/PdfViewer.cs#L90) |
| `[DefaultValue(null)]         public string DefaultPrinter` | Gets or sets the pre-selected printer to be used when the print
dialog shows up. | [`L105`](PdfiumViewer/PdfiumViewer/PdfViewer.cs#L105) |

### 方法

#### `SetLogs`
```csharp
public void SetLogs(Action<string> action)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `Action<string> action`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfViewer.cs:L21](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfViewer.cs#L21)

#### `OnLinkClick`
```csharp
protected virtual void OnLinkClick(LinkClickEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：Called when a link is clicked.
- **是否扩展方法**：否
- **参数说明**：
  - `LinkClickEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfViewer.cs:L119](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfViewer.cs#L119)

#### `Close`
```csharp
public void Close()
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/PdfViewer.cs:L158](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfViewer.cs#L158)

### 事件

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public event LinkClickEventHandler LinkClick` | Occurs when a link in the pdf document is clicked. | [`L113`](PdfiumViewer/PdfiumViewer/PdfViewer.cs#L113) |

---

# PdfiumViewer.RECT

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`struct`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/RECT.cs:L6](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/RECT.cs#L6)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：缺少 XML 文档
- **特性**：`StructLayout(LayoutKind.Sequential)`

## 声明

```csharp
public  struct RECT
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public RECT(Rectangle r)` | 缺少 XML 文档 | [`L14`](PdfiumViewer/PdfiumViewer/RECT.cs#L14) |

### 方法

#### `ToRectangle`
```csharp
public Rectangle ToRectangle()
```
- **返回值**：`Rectangle`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/RECT.cs:L22](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/RECT.cs#L22)

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `public  int left` | `-` | 缺少 XML 文档 | [`L9`](PdfiumViewer/PdfiumViewer/RECT.cs#L9) |
| `public  int top` | `-` | 缺少 XML 文档 | [`L10`](PdfiumViewer/PdfiumViewer/RECT.cs#L10) |
| `public  int right` | `-` | 缺少 XML 文档 | [`L11`](PdfiumViewer/PdfiumViewer/RECT.cs#L11) |
| `public  int bottom` | `-` | 缺少 XML 文档 | [`L12`](PdfiumViewer/PdfiumViewer/RECT.cs#L12) |

---

# PdfiumViewer.ResourceHelper

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/ResourceHelper.cs:L10](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/ResourceHelper.cs#L10)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public static class ResourceHelper
```

### 方法

#### `LoadImage1`
```csharp
public static Bitmap LoadImage1(string resourceName)
```
- **返回值**：`Bitmap`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `string resourceName`
- **源码**：[PdfiumViewer/PdfiumViewer/ResourceHelper.cs:L12](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/ResourceHelper.cs#L12)

#### `LoadImage`
```csharp
public static Bitmap LoadImage(string resourceName)
```
- **返回值**：`Bitmap`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `string resourceName`
- **源码**：[PdfiumViewer/PdfiumViewer/ResourceHelper.cs:L27](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/ResourceHelper.cs#L27)

---

# PdfiumViewer.ScrollAction

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/ScrollAction.cs:L9](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/ScrollAction.cs#L9)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public  enum ScrollAction
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `LineUp = 0` | `0` | 缺少 XML 文档 | [`L11`](PdfiumViewer/PdfiumViewer/ScrollAction.cs#L11) |
| `LineDown = 1` | `1` | 缺少 XML 文档 | [`L12`](PdfiumViewer/PdfiumViewer/ScrollAction.cs#L12) |
| `PageUp = 2` | `2` | 缺少 XML 文档 | [`L13`](PdfiumViewer/PdfiumViewer/ScrollAction.cs#L13) |
| `PageDown = 3` | `3` | 缺少 XML 文档 | [`L14`](PdfiumViewer/PdfiumViewer/ScrollAction.cs#L14) |
| `Home = 4` | `4` | 缺少 XML 文档 | [`L15`](PdfiumViewer/PdfiumViewer/ScrollAction.cs#L15) |
| `End = 5` | `5` | 缺少 XML 文档 | [`L16`](PdfiumViewer/PdfiumViewer/ScrollAction.cs#L16) |

---

# PdfiumViewer.ScrollInfo

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/SCROLLINFO.cs:L5](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/SCROLLINFO.cs#L5)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：缺少 XML 文档
- **特性**：`StructLayout(LayoutKind.Sequential)`

## 声明

```csharp
public  class ScrollInfo
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public ScrollInfo()` | 缺少 XML 文档 | [`L16`](PdfiumViewer/PdfiumViewer/SCROLLINFO.cs#L16) |
| `public ScrollInfo(int mask, int min, int max, int page, int pos)` | 缺少 XML 文档 | [`L20`](PdfiumViewer/PdfiumViewer/SCROLLINFO.cs#L20) |

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `public  int cbSize` | `Marshal.SizeOf(typeof(ScrollInfo))` | 缺少 XML 文档 | [`L8`](PdfiumViewer/PdfiumViewer/SCROLLINFO.cs#L8) |
| `public  int fMask` | `-` | 缺少 XML 文档 | [`L9`](PdfiumViewer/PdfiumViewer/SCROLLINFO.cs#L9) |
| `public  int nMin` | `-` | 缺少 XML 文档 | [`L10`](PdfiumViewer/PdfiumViewer/SCROLLINFO.cs#L10) |
| `public  int nMax` | `-` | 缺少 XML 文档 | [`L11`](PdfiumViewer/PdfiumViewer/SCROLLINFO.cs#L11) |
| `public  int nPage` | `-` | 缺少 XML 文档 | [`L12`](PdfiumViewer/PdfiumViewer/SCROLLINFO.cs#L12) |
| `public  int nPos` | `-` | 缺少 XML 文档 | [`L13`](PdfiumViewer/PdfiumViewer/SCROLLINFO.cs#L13) |
| `public  int nTrackPos` | `-` | 缺少 XML 文档 | [`L14`](PdfiumViewer/PdfiumViewer/SCROLLINFO.cs#L14) |

---

# PdfiumViewer.SetCursorEventArgs

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs:L11](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs#L11)
- **继承/实现**：EventArgs
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public  class SetCursorEventArgs
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public SetCursorEventArgs(Point location, HitTest hitTest)` | 缺少 XML 文档 | [`L19`](PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs#L19) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public Point Location` | 缺少 XML 文档 | [`L13`](PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs#L13) |
| `public HitTest HitTest` | 缺少 XML 文档 | [`L15`](PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs#L15) |
| `public Cursor Cursor` | 缺少 XML 文档 | [`L17`](PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs#L17) |

---

# PdfiumViewer.SetCursorEventHandler

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`delegate`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs:L26](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs#L26)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public  delegate SetCursorEventHandler
```

### 方法

#### `SetCursorEventHandler`
```csharp
public delegate void SetCursorEventHandler(object sender, SetCursorEventArgs e);
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `object sender`
  - `SetCursorEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs:L26](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs#L26)

---

# PdfiumViewer.WinFormsPdfViewerCursorMode

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs:L7](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L7)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public  enum WinFormsPdfViewerCursorMode
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `None = 0` | `0` | 缺少 XML 文档 | [`L9`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L9) |
| `Pan = 1` | `1` | 缺少 XML 文档 | [`L10`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L10) |
| `TextSelection = 2` | `2` | 缺少 XML 文档 | [`L11`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L11) |
| `Cross = 3` | `3` | 缺少 XML 文档 | [`L12`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L12) |
| `Move = 4` | `4` | 缺少 XML 文档 | [`L13`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L13) |
| `LeftTop = 5` | `5` | 缺少 XML 文档 | [`L14`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L14) |
| `Top = 6` | `6` | 缺少 XML 文档 | [`L15`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L15) |
| `RightTop = 7` | `7` | 缺少 XML 文档 | [`L16`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L16) |
| `Right = 8` | `8` | 缺少 XML 文档 | [`L17`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L17) |
| `RightBottom = 9` | `9` | 缺少 XML 文档 | [`L18`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L18) |
| `Bottom = 10` | `10` | 缺少 XML 文档 | [`L19`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L19) |
| `LeftBottom = 11` | `11` | 缺少 XML 文档 | [`L20`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L20) |
| `Left = 12` | `12` | 缺少 XML 文档 | [`L21`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L21) |
| `Rotation = 13` | `13` | 缺少 XML 文档 | [`L22`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L22) |

---

# PdfiumViewer.WinFormsPdfViewerZoomMode

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfViewerZoomMode.cs:L5](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/PdfViewerZoomMode.cs#L5)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public  enum WinFormsPdfViewerZoomMode
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `None = 0` | `0` | 缺少 XML 文档 | [`L7`](PdfiumViewer/PdfiumViewer/PdfViewerZoomMode.cs#L7) |
| `FitHeight = 1` | `1` | 缺少 XML 文档 | [`L8`](PdfiumViewer/PdfiumViewer/PdfViewerZoomMode.cs#L8) |
| `FitWidth = 2` | `2` | 缺少 XML 文档 | [`L9`](PdfiumViewer/PdfiumViewer/PdfViewerZoomMode.cs#L9) |
| `FitBest = 3` | `3` | 缺少 XML 文档 | [`L10`](PdfiumViewer/PdfiumViewer/PdfViewerZoomMode.cs#L10) |

---

# PdfiumViewer.UControl.DeleChangeTextFont

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer.UControl
- **类型**：`delegate`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs:L14](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs#L14)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public  delegate DeleChangeTextFont
```

### 方法

#### `DeleChangeTextFont`
```csharp
public delegate void DeleChangeTextFont(Color color, float size);
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `Color color`
  - `float size`
- **源码**：[PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs:L14](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs#L14)

---

# PdfiumViewer.UControl.DeleModifyTextFont

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer.UControl
- **类型**：`delegate`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs:L18](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L18)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public  delegate DeleModifyTextFont
```

### 方法

#### `DeleModifyTextFont`
```csharp
public delegate void DeleModifyTextFont(Color color, float size, TextBoxOperate operate);
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `Color color`
  - `float size`
  - `TextBoxOperate operate`
- **源码**：[PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs:L18](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L18)

---

# PdfiumViewer.UControl.PositionEnum

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer.UControl
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs:L181](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L181)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：缺少 XML 文档
- **特性**：`Flags`

## 声明

```csharp
public  enum PositionEnum
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `None = 0x00000000` | `0x00000000` | 缺少 XML 文档 | [`L184`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L184) |
| `Left = 0x00000001` | `0x00000001` | 缺少 XML 文档 | [`L185`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L185) |
| `Top = 0x00000010` | `0x00000010` | 缺少 XML 文档 | [`L186`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L186) |
| `Right = 0x00000100` | `0x00000100` | 缺少 XML 文档 | [`L187`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L187) |
| `Bottom = 0x00001000` | `0x00001000` | 缺少 XML 文档 | [`L188`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L188) |
| `All = 0x00001111` | `0x00001111` | 缺少 XML 文档 | [`L189`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L189) |

---

# PdfiumViewer.UControl.TextBoxOperate

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer.UControl
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs:L9](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L9)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public  enum TextBoxOperate
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `Enter = 0` | `0` | 缺少 XML 文档 | [`L11`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L11) |
| `ChangeText = 1` | `1` | 缺少 XML 文档 | [`L12`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L12) |

---

# PdfiumViewer.UControl.TextEditor

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer.UControl
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs:L15](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L15)
- **继承/实现**：TextBox
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：缺少 XML 文档
- **特性**：`ToolboxItem(true)`

## 声明

```csharp
public  class TextEditor
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public TextEditor()` | 缺少 XML 文档 | [`L77`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L77) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `[Description("The border color")]         public Color BorderColor` | 缺少 XML 文档 | [`L31`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L31) |
| `[Description("The border width")]         public int BorderWidth` | 缺少 XML 文档 | [`L43`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L43) |
| `public PositionEnum BorderPositionStyle` | 缺少 XML 文档 | [`L55`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L55) |
| `public int Page` | 缺少 XML 文档 | [`L64`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L64) |
| `public string OrgText` | 缺少 XML 文档 | [`L65`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L65) |
| `public IPdfPageObject PageObject` | 缺少 XML 文档 | [`L67`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L67) |
| `public float FontSize` | 缺少 XML 文档 | [`L69`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L69) |
| `public Color FontColor` | 缺少 XML 文档 | [`L71`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L71) |
| `public RectangleF ObjBounds` | 缺少 XML 文档 | [`L72`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L72) |
| `public bool EnterCommits` | 缺少 XML 文档 | [`L75`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L75) |

### 方法

#### `ProcessCmdKey`
```csharp
protected override bool ProcessCmdKey(ref Message msg, Keys keyData)
```
- **返回值**：`bool`
- **XML 摘要**：Intercepts key presses via <see cref="ProcessCmdKey"/>:
1. Unlike OnKeyUp, it can intercept the key before it bubbles up;
2. It can check ImeMode to determine whether an IME composition is in progress, avoiding a false commit when an Enter confirms a CJK candidate.
- **是否扩展方法**：否
- **参数说明**：
  - `ref Message msg`
  - `Keys keyData`
- **源码**：[PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs:L87](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L87)

#### `WndProc`
```csharp
protected override void WndProc(ref Message m)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `ref Message m`
- **源码**：[PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs:L144](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L144)

#### `Dispose`
```csharp
protected override void Dispose(bool disposing)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `bool disposing`
- **源码**：[PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs:L174](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L174)

### 事件

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public event EventHandler CommitRequested` | 缺少 XML 文档 | [`L22`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L22) |
| `public event EventHandler CancelRequested` | 缺少 XML 文档 | [`L25`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L25) |

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `public  DeleModifyTextFont ModifyTextFontHandler` | `-` | 缺少 XML 文档 | [`L19`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L19) |

---

# PdfiumViewer.UControl.TextEditTool

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer.UControl
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs:L12](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs#L12)
- **继承/实现**：Form
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public partial class TextEditTool
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public TextEditTool()` | 缺少 XML 文档 | [`L16`](PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs#L16) |

### 方法

#### `SetData`
```csharp
public void SetData(Color color, float size)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `Color color`
  - `float size`
- **源码**：[PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs:L20](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs#L20)

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `public  DeleChangeTextFont ChangeTextFontHandle` | `-` | 缺少 XML 文档 | [`L15`](PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs#L15) |

