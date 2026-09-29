[English](./PdfiumViewer) | 简体中文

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
- **源码**：[PdfiumViewer/PdfiumViewer/AnnotMarker.cs:L12](/PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L12)
- **继承/实现**：IPdfMarker
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：PDF 页面批注标记。

## 声明

```csharp
public  class AnnotMarker
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public AnnotMarker(int page, string author, string content, RectangleF bounds, double zoom, string fontName = null, double fontSize = 6, Color? backColor = null)` | 初始化 <see cref="AnnotMarker"/> 类的新实例。 | [`L52`](PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L52) |
| `public AnnotMarker(int page, IPdfPageLink link, RectangleF bounds, double zoom)             : this(page, link?.Author, link?.Content, bounds, zoom)` | 初始化 <see cref="AnnotMarker"/> 类的新实例。 | [`L71`](PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L71) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public int Page` | 获取或设置当前显示的页面索引（基于 0）。 | [`L17`](PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L17) |
| `public string Author` | 获取或设置 Author 的值。 | [`L21`](PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L21) |
| `public string Content` | 获取或设置 Content 的值。 | [`L25`](PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L25) |
| `public double FontSize` | 获取或设置 FontSize 的值。 | [`L29`](PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L29) |
| `public string FontName` | 获取或设置 FontName 的值。 | [`L33`](PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L33) |
| `public Color BackColor` | 获取或设置 BackColor 的值。 | [`L37`](PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L37) |

### 方法

#### `Draw`
```csharp
public void Draw(PdfRenderer renderer, Graphics graphics)
```
- **返回值**：`void`
- **XML 摘要**：执行 Draw 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `PdfRenderer renderer`
  - `Graphics graphics`
- **源码**：[PdfiumViewer/PdfiumViewer/AnnotMarker.cs:L81](/PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L81)

---

# PdfiumViewer.Clipboard

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/Clipboard.cs:L11](/PdfiumViewer/PdfiumViewer/Clipboard.cs#L11)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：剪贴板数据操作辅助类。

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
- **XML 摘要**：执行 OpenClipboard 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `IntPtr hWndNewOwner`
- **源码**：[PdfiumViewer/PdfiumViewer/Clipboard.cs:L18](/PdfiumViewer/PdfiumViewer/Clipboard.cs#L18)

#### `CloseClipboard`
```csharp
[DllImport("User32")]
        public static extern bool CloseClipboard()
```
- **返回值**：`bool`
- **XML 摘要**：执行 CloseClipboard 操作。
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/Clipboard.cs:L25](/PdfiumViewer/PdfiumViewer/Clipboard.cs#L25)

#### `EmptyClipboard`
```csharp
[DllImport("User32")]
        public static extern bool EmptyClipboard()
```
- **返回值**：`bool`
- **XML 摘要**：执行 EmptyClipboard 操作。
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/Clipboard.cs:L32](/PdfiumViewer/PdfiumViewer/Clipboard.cs#L32)

#### `IsClipboardFormatAvailable`
```csharp
[DllImport("User32")]
        public static extern bool IsClipboardFormatAvailable(int format)
```
- **返回值**：`bool`
- **XML 摘要**：执行 IsClipboardFormatAvailable 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `int format`
- **源码**：[PdfiumViewer/PdfiumViewer/Clipboard.cs:L40](/PdfiumViewer/PdfiumViewer/Clipboard.cs#L40)

#### `GetClipboardData`
```csharp
[DllImport("User32")]
        public static extern IntPtr GetClipboardData(int uFormat)
```
- **返回值**：`IntPtr`
- **XML 摘要**：获取 ClipboardData。
- **是否扩展方法**：否
- **参数说明**：
  - `int uFormat`
- **源码**：[PdfiumViewer/PdfiumViewer/Clipboard.cs:L48](/PdfiumViewer/PdfiumViewer/Clipboard.cs#L48)

#### `SetClipboardData`
```csharp
[DllImport("User32", CharSet = CharSet.Unicode)]
        public static extern IntPtr SetClipboardData(int uFormat, IntPtr hMem)
```
- **返回值**：`IntPtr`
- **XML 摘要**：设置 ClipboardData。
- **是否扩展方法**：否
- **参数说明**：
  - `int uFormat`
  - `IntPtr hMem`
- **源码**：[PdfiumViewer/PdfiumViewer/Clipboard.cs:L57](/PdfiumViewer/PdfiumViewer/Clipboard.cs#L57)

#### `SetText`
```csharp
public static void SetText(string text)
```
- **返回值**：`void`
- **XML 摘要**：Adds text to the clipboard.
- **是否扩展方法**：否
- **参数说明**：
  - `string text`
- **源码**：[PdfiumViewer/PdfiumViewer/Clipboard.cs:L64](/PdfiumViewer/PdfiumViewer/Clipboard.cs#L64)

---

# PdfiumViewer.ClipboardFormat

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/Clipboard.cs:L96](/PdfiumViewer/PdfiumViewer/Clipboard.cs#L96)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：剪贴板数据格式枚举。

## 声明

```csharp
public static class ClipboardFormat
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `public const int CF_TEXT` | `1` | Text format. Each line ends with a carriage return/linefeed (CR-LF) combination. A null character signals
the end of the data. Use this format for ANSI text. | [`L102`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L102) |
| `public const int CF_BITMAP` | `2` | A handle to a bitmap (<c>HBITMAP</c>). | [`L107`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L107) |
| `public const int CF_METAFILEPICT` | `3` | Handle to a metafile picture format as defined by the <c>METAFILEPICT</c> structure. When passing a
<c>CF_METAFILEPICT</c> handle by means of DDE, the application responsible for deleting <c>hMem</c> should
also free the metafile referred to by the <c>CF_METAFILEPICT</c> handle. | [`L114`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L114) |
| `public const int CF_SYLK` | `4` | Microsoft Symbolic Link (SYLK) format. | [`L119`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L119) |
| `public const int CF_DIF` | `5` | Software Arts' Data Interchange Format. | [`L124`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L124) |
| `public const int CF_TIFF` | `6` | Tagged-image file format. | [`L129`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L129) |
| `public const int CF_OEMTEXT` | `7` | Text format containing characters in the OEM character set. Each line ends with a carriage return/linefeed
(CR-LF) combination. A null character signals the end of the data. | [`L135`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L135) |
| `public const int CF_DIB` | `8` | A memory object containing a <c>BITMAPINFO</c> structure followed by the bitmap bits. | [`L140`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L140) |
| `public const int CF_PALETTE` | `9` | Handle to a color palette. Whenever an application places data in the clipboard that depends on or assumes
a color palette, it should place the palette on the clipboard as well. If the clipboard contains data in
the <see cref="CF_PALETTE"/> (logical color palette) format, the application should use the
<c>SelectPalette</c> and <c>RealizePalette</c> functions to realize (compare) any other data in the
clipboard against that logical palette. When displaying clipboard data, the clipboard always uses as its
current palette any object on the clipboard that is in the <c>CF_PALETTE</c> format. | [`L150`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L150) |
| `public const int CF_PENDATA` | `10` | Data for the pen extensions to the Microsoft Windows for Pen Computing. | [`L155`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L155) |
| `public const int CF_RIFF` | `11` | Represents audio data more complex than can be represented in a CF_WAVE standard wave format. | [`L160`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L160) |
| `public const int CF_WAVE` | `12` | Represents audio data in one of the standard wave formats, such as 11 kHz or 22 kHz PCM. | [`L165`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L165) |
| `public const int CF_UNICODETEXT` | `13` | Unicode text format. Each line ends with a carriage return/linefeed (CR-LF) combination. A null character
signals the end of the data. | [`L171`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L171) |
| `public const int CF_ENHMETAFILE` | `14` | A handle to an enhanced metafile (<c>HENHMETAFILE</c>). | [`L176`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L176) |
| `public const int CF_HDROP` | `15` | A handle to type <c>HDROP</c> that identifies a list of files. An application can retrieve information
about the files by passing the handle to the <c>DragQueryFile</c> function. | [`L182`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L182) |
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
the conversion. | [`L197`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L197) |
| `public const int CF_DIBV5` | `17` | A memory object containing a <c>BITMAPV5HEADER</c> structure followed by the bitmap color space
information and the bitmap bits. | [`L203`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L203) |
| `public const int CF_OWNERDISPLAY` | `0x0080` | Owner-display format. The clipboard owner must display and update the clipboard viewer window, and receive
the <see cref="ClipboardMessages.WM_ASKCBFORMATNAME"/>, <see cref="ClipboardMessages.WM_HSCROLLCLIPBOARD"/>,
<see cref="ClipboardMessages.WM_PAINTCLIPBOARD"/>, <see cref="ClipboardMessages.WM_SIZECLIPBOARD"/>, and
<see cref="ClipboardMessages.WM_VSCROLLCLIPBOARD"/> messages. The <c>hMem</c> parameter must be <c>null</c>. | [`L211`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L211) |
| `public const int CF_DSPTEXT` | `0x0081` | Text display format associated with a private format. The <c>hMem</c> parameter must be a handle to data
that can be displayed in text format in lieu of the privately formatted data. | [`L217`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L217) |
| `public const int CF_DSPBITMAP` | `0x0082` | Bitmap display format associated with a private format. The <c>hMem</c> parameter must be a handle to
data that can be displayed in bitmap format in lieu of the privately formatted data. | [`L223`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L223) |
| `public const int CF_DSPMETAFILEPICT` | `0x0083` | Metafile-picture display format associated with a private format. The <c>hMem</c> parameter must be a
handle to data that can be displayed in metafile-picture format in lieu of the privately formatted data. | [`L229`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L229) |
| `public const int CF_DSPENHMETAFILE` | `0x008E` | Enhanced metafile display format associated with a private format. The <c>hMem</c> parameter must be a
handle to data that can be displayed in enhanced metafile format in lieu of the privately formatted data. | [`L235`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L235) |
| `public const int CF_GDIOBJFIRST` | `0x0300` | Start of a range of integer values for application-defined GDI object clipboard formats. The end of the
range is <see cref="CF_GDIOBJLAST"/>. Handles associated with clipboard formats in this range are not
automatically deleted using the <c>GlobalFree</c> function when the clipboard is emptied. Also, when using
values in this range, the <c>hMem</c> parameter is not a handle to a GDI object, but is a handle allocated
by the <c>GlobalAlloc</c> function with the <c>GMEM_MOVEABLE</c> flag. | [`L244`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L244) |
| `public const int CF_GDIOBJLAST` | `0x03FF` | See <see cref="CF_GDIOBJFIRST"/>. | [`L249`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L249) |
| `public const int CF_PRIVATEFIRST` | `0x0200` | Start of a range of integer values for private clipboard formats. The range ends with
<see cref="CF_PRIVATELAST"/>. Handles associated with private clipboard formats are not freed
automatically; the clipboard owner must free such handles, typically in response to the
<see cref="ClipboardMessages.WM_DESTROYCLIPBOARD"/> message. | [`L257`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L257) |
| `public const int CF_PRIVATELAST` | `0x02FF` | See <see cref="CF_PRIVATEFIRST"/>. | [`L262`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L262) |

---

# PdfiumViewer.CustomScrollControl

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L19](/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L19)
- **继承/实现**：Control
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：自定义滚动视图基类控件。

## 声明

```csharp
public  class CustomScrollControl
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public CustomScrollControl()` | 初始化 <see cref="CustomScrollControl"/> 类的新实例。 | [`L137`](PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L137) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `protected override CreateParams CreateParams` | 获取或设置 CreateParams 的值。 | [`L79`](PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L79) |
| `public override Rectangle DisplayRectangle` | 获取或设置 DisplayRectangle 的值。 | [`L101`](PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L101) |
| `[Browsable(false)]         public bool HScroll` | 获取或设置 HScroll 的值。 | [`L125`](PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L125) |
| `[Browsable(false)]         public bool VScroll` | 获取或设置 VScroll 的值。 | [`L131`](PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L131) |

### 方法

#### `OnScroll`
```csharp
protected virtual void OnScroll(ScrollEventArgs se)
```
- **返回值**：`void`
- **XML 摘要**：引发 OnScroll 事件。
- **是否扩展方法**：否
- **参数说明**：
  - `ScrollEventArgs se`
- **源码**：[PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L36](/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L36)

#### `OnDisplayRectangleChanged`
```csharp
protected virtual void OnDisplayRectangleChanged(EventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：引发 OnDisplayRectangleChanged 事件。
- **是否扩展方法**：否
- **参数说明**：
  - `EventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L53](/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L53)

#### `OnSetCursor`
```csharp
protected virtual void OnSetCursor(SetCursorEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：引发 OnSetCursor 事件。
- **是否扩展方法**：否
- **参数说明**：
  - `SetCursorEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L69](/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L69)

#### `SetDisplaySize`
```csharp
protected void SetDisplaySize(Size size)
```
- **返回值**：`void`
- **XML 摘要**：设置 DisplaySize。
- **是否扩展方法**：否
- **参数说明**：
  - `Size size`
- **源码**：[PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L151](/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L151)

#### `OnLayout`
```csharp
protected override void OnLayout(LayoutEventArgs levent)
```
- **返回值**：`void`
- **XML 摘要**：引发 OnLayout 事件。
- **是否扩展方法**：否
- **参数说明**：
  - `LayoutEventArgs levent`
- **源码**：[PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L226](/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L226)

#### `OnMouseWheel`
```csharp
protected override void OnMouseWheel(MouseEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：引发 OnMouseWheel 事件。
- **是否扩展方法**：否
- **参数说明**：
  - `MouseEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L237](/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L237)

#### `OnVisibleChanged`
```csharp
protected override void OnVisibleChanged(EventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：引发 OnVisibleChanged 事件。
- **是否扩展方法**：否
- **参数说明**：
  - `EventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L285](/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L285)

#### `SetDisplayRectLocation`
```csharp
public void SetDisplayRectLocation(Point offset)
```
- **返回值**：`void`
- **XML 摘要**：设置 DisplayRectLocation。
- **是否扩展方法**：否
- **参数说明**：
  - `Point offset`
- **源码**：[PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L297](/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L297)

#### `SetDisplayRectLocation`
```csharp
public void SetDisplayRectLocation(Point offset, bool preserveContents)
```
- **返回值**：`void`
- **XML 摘要**：设置 DisplayRectLocation。
- **是否扩展方法**：否
- **参数说明**：
  - `Point offset`
  - `bool preserveContents`
- **源码**：[PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L307](/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L307)

#### `PerformScroll`
```csharp
public void PerformScroll(ScrollAction action, Orientation scrollBar)
```
- **返回值**：`void`
- **XML 摘要**：执行 PerformScroll 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `ScrollAction action`
  - `Orientation scrollBar`
- **源码**：[PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L597](/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L597)

#### `WndProc`
```csharp
[EditorBrowsable(EditorBrowsableState.Advanced)]
#if NETFRAMEWORK
        [SecurityPermission(SecurityAction.LinkDemand, Flags = SecurityPermissionFlag.UnmanagedCode)]
#endif
        protected override void WndProc(ref System.Windows.Forms.Message m)
```
- **返回值**：`void`
- **XML 摘要**：执行 WndProc 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `ref System.Windows.Forms.Message m`
- **源码**：[PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L707](/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L707)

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
- **源码**：[PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L747](/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L747)

### 事件

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public event ScrollEventHandler Scroll` | 当 Scroll 发生时触发。 | [`L30`](PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L30) |
| `public event EventHandler DisplayRectangleChanged` | 当 DisplayRectangleChanged 发生时触发。 | [`L47`](PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L47) |
| `public event SetCursorEventHandler SetCursor` | 当 SetCursor 发生时触发。 | [`L63`](PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L63) |

---

# PdfiumViewer.DeleBoundedCut

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`delegate`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L54](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L54)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：DeleBoundedCut 委托。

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
- **XML 摘要**：DeleBoundedCut 委托。
- **是否扩展方法**：否
- **参数说明**：
  - `int page`
  - `Rectangle rectangle`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L54](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L54)

---

# PdfiumViewer.DeleBoundedText

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`delegate`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L33](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L33)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：DeleBoundedText 委托。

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
- **XML 摘要**：DeleBoundedText 委托。
- **是否扩展方法**：否
- **参数说明**：
  - `int page`
  - `int x`
  - `int y`
  - `int x1`
  - `int y1`
  - `string txt`
  - `bool isEdit`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L33](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L33)

---

# PdfiumViewer.DelePdfPoint

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`delegate`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L43](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L43)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：DelePdfPoint 委托。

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
- **XML 摘要**：DelePdfPoint 委托。
- **是否扩展方法**：否
- **参数说明**：
  - `PdfPagePoint point`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L43](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L43)

---

# PdfiumViewer.HitTest

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/HitTest.cs:L6](/PdfiumViewer/PdfiumViewer/HitTest.cs#L6)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：PDF 视图点击测试区域枚举。

## 声明

```csharp
public  enum HitTest
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `Border = 18` | `18` | Border 选项。 | [`L11`](PdfiumViewer/PdfiumViewer/HitTest.cs#L11) |
| `Bottom = 15` | `15` | Bottom 选项。 | [`L15`](PdfiumViewer/PdfiumViewer/HitTest.cs#L15) |
| `BottomLeft = 16` | `16` | BottomLeft 选项。 | [`L19`](PdfiumViewer/PdfiumViewer/HitTest.cs#L19) |
| `BottomRight = 17` | `17` | BottomRight 选项。 | [`L23`](PdfiumViewer/PdfiumViewer/HitTest.cs#L23) |
| `Caption = 2` | `2` | Caption 选项。 | [`L27`](PdfiumViewer/PdfiumViewer/HitTest.cs#L27) |
| `Client = 1` | `1` | Client 选项。 | [`L31`](PdfiumViewer/PdfiumViewer/HitTest.cs#L31) |
| `CloseButton = 20` | `20` | CloseButton 选项。 | [`L35`](PdfiumViewer/PdfiumViewer/HitTest.cs#L35) |
| `Error = -2` | `-2` | Error 选项。 | [`L39`](PdfiumViewer/PdfiumViewer/HitTest.cs#L39) |
| `GrowBox = 4` | `4` | GrowBox 选项。 | [`L43`](PdfiumViewer/PdfiumViewer/HitTest.cs#L43) |
| `HelpButton = 21` | `21` | HelpButton 选项。 | [`L47`](PdfiumViewer/PdfiumViewer/HitTest.cs#L47) |
| `HorizontalScroll = 6` | `6` | HorizontalScroll 选项。 | [`L51`](PdfiumViewer/PdfiumViewer/HitTest.cs#L51) |
| `Left = 10` | `10` | Left 选项。 | [`L55`](PdfiumViewer/PdfiumViewer/HitTest.cs#L55) |
| `MaximizeButton = 9` | `9` | MaximizeButton 选项。 | [`L59`](PdfiumViewer/PdfiumViewer/HitTest.cs#L59) |
| `Menu = 5` | `5` | Menu 选项。 | [`L63`](PdfiumViewer/PdfiumViewer/HitTest.cs#L63) |
| `MinimizeButton = 8` | `8` | MinimizeButton 选项。 | [`L67`](PdfiumViewer/PdfiumViewer/HitTest.cs#L67) |
| `Nowhere = 0` | `0` | Nowhere 选项。 | [`L71`](PdfiumViewer/PdfiumViewer/HitTest.cs#L71) |
| `Object = 19` | `19` | Object 选项。 | [`L75`](PdfiumViewer/PdfiumViewer/HitTest.cs#L75) |
| `Right = 11` | `11` | Right 选项。 | [`L79`](PdfiumViewer/PdfiumViewer/HitTest.cs#L79) |
| `SystemMenu = 3` | `3` | SystemMenu 选项。 | [`L83`](PdfiumViewer/PdfiumViewer/HitTest.cs#L83) |
| `Top = 12` | `12` | Top 选项。 | [`L87`](PdfiumViewer/PdfiumViewer/HitTest.cs#L87) |
| `TopLeft = 13` | `13` | TopLeft 选项。 | [`L91`](PdfiumViewer/PdfiumViewer/HitTest.cs#L91) |
| `TopRight = 14` | `14` | TopRight 选项。 | [`L95`](PdfiumViewer/PdfiumViewer/HitTest.cs#L95) |
| `Transparent = -1` | `-1` | Transparent 选项。 | [`L99`](PdfiumViewer/PdfiumViewer/HitTest.cs#L99) |
| `VerticalScroll = 7` | `7` | VerticalScroll 选项。 | [`L103`](PdfiumViewer/PdfiumViewer/HitTest.cs#L103) |

---

# PdfiumViewer.IPdfMarker

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`interface`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/IPdfMarker.cs:L11](/PdfiumViewer/PdfiumViewer/IPdfMarker.cs#L11)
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
- **源码**：[PdfiumViewer/PdfiumViewer/LinkClickEventHandler.cs:L11](/PdfiumViewer/PdfiumViewer/LinkClickEventHandler.cs#L11)
- **继承/实现**：HandledEventArgs
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：PDF 超链接点击事件参数。

## 声明

```csharp
public  class LinkClickEventArgs
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public LinkClickEventArgs(IPdfPageLink link)` | 初始化 <see cref="LinkClickEventArgs"/> 类的新实例。 | [`L22`](PdfiumViewer/PdfiumViewer/LinkClickEventHandler.cs#L22) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public IPdfPageLink Link` | Gets the link that was clicked. | [`L16`](PdfiumViewer/PdfiumViewer/LinkClickEventHandler.cs#L16) |

---

# PdfiumViewer.LinkClickEventHandler

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`delegate`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/LinkClickEventHandler.cs:L33](/PdfiumViewer/PdfiumViewer/LinkClickEventHandler.cs#L33)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：PDF 超链接点击事件处理委托。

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
- **XML 摘要**：PDF 超链接点击事件处理委托。
- **是否扩展方法**：否
- **参数说明**：
  - `object sender`
  - `LinkClickEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/LinkClickEventHandler.cs:L33](/PdfiumViewer/PdfiumViewer/LinkClickEventHandler.cs#L33)

---

# PdfiumViewer.MouseWheelMode

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/MouseWheelMode.cs:L12](/PdfiumViewer/PdfiumViewer/MouseWheelMode.cs#L12)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：鼠标滚轮操作模式枚举。

## 声明

```csharp
public  enum MouseWheelMode
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `PanAndZoom = 0` | `0` | PanAndZoom 选项。 | [`L17`](PdfiumViewer/PdfiumViewer/MouseWheelMode.cs#L17) |
| `Pan = 1` | `1` | 平移/拖拽模式。 | [`L21`](PdfiumViewer/PdfiumViewer/MouseWheelMode.cs#L21) |
| `Zoom = 2` | `2` | 自定义缩放比例。 | [`L25`](PdfiumViewer/PdfiumViewer/MouseWheelMode.cs#L25) |

---

# PdfiumViewer.PanningZoomingScrollControl

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L15](/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L15)
- **继承/实现**：CustomScrollControl
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：支持平移与缩放的滚动视图控件。

## 声明

```csharp
public  class PanningZoomingScrollControl
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `protected PanningZoomingScrollControl()` | 初始化 <see cref="PanningZoomingScrollControl"/> 类的新实例。 | [`L121`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L121) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `[Browsable(false)]         [DefaultValue(1.0)]         public double Zoom` | Gets or sets the current zoom level. | [`L85`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L85) |
| `[DefaultValue(DefaultZoomFactor)]         public double ZoomFactor` | 获取或设置 ZoomFactor 的值。 | [`L115`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L115) |
| `[DefaultValue(DefaultZoomMin)]         public double ZoomMin` | 获取或设置 ZoomMin 的值。 | [`L131`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L131) |
| `[DefaultValue(DefaultZoomMax)]         public double ZoomMax` | 获取或设置 ZoomMax 的值。 | [`L145`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L145) |
| `[DefaultValue(MouseWheelMode.PanAndZoom)]         public MouseWheelMode MouseWheelMode` | 获取或设置 MouseWheelMode 的值。 | [`L175`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L175) |

### 方法

#### `OnZoomChanged`
```csharp
protected virtual void OnZoomChanged(EventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：引发 OnZoomChanged 事件。
- **是否扩展方法**：否
- **参数说明**：
  - `EventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L74](/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L74)

#### `SetZoom`
```csharp
protected virtual void SetZoom(double value, Point? focus)
```
- **返回值**：`void`
- **XML 摘要**：设置 Zoom。
- **是否扩展方法**：否
- **参数说明**：
  - `double value`
  - `Point? focus`
- **源码**：[PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L103](/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L103)

#### `ZoomIn`
```csharp
public void ZoomIn()
```
- **返回值**：`void`
- **XML 摘要**：Zooms the PDF document in one step.
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L159](/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L159)

#### `ZoomOut`
```csharp
public void ZoomOut()
```
- **返回值**：`void`
- **XML 摘要**：Zooms the PDF document out one step.
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L167](/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L167)

#### `OnMouseWheel`
```csharp
protected override void OnMouseWheel(MouseEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：Raises the <see cref="E:System.Windows.Forms.Control.MouseWheel"/> event.
- **是否扩展方法**：否
- **参数说明**：
  - `MouseEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L182](/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L182)

#### `GetDocumentBounds`
```csharp
protected virtual Rectangle GetDocumentBounds()
```
- **返回值**：`Rectangle`
- **XML 摘要**：获取 DocumentBounds。
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L224](/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L224)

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
- **源码**：[PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L236](/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L236)

#### `OnSetCursor`
```csharp
protected override void OnSetCursor(SetCursorEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：引发 OnSetCursor 事件。
- **是否扩展方法**：否
- **参数说明**：
  - `SetCursorEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L293](/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L293)

#### `OnLayout`
```csharp
protected override void OnLayout(LayoutEventArgs levent)
```
- **返回值**：`void`
- **XML 摘要**：引发 OnLayout 事件。
- **是否扩展方法**：否
- **参数说明**：
  - `LayoutEventArgs levent`
- **源码**：[PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L305](/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L305)

#### `OnMouseDown`
```csharp
protected override void OnMouseDown(MouseEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：引发 OnMouseDown 事件。
- **是否扩展方法**：否
- **参数说明**：
  - `MouseEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L316](/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L316)

#### `OnMouseMove`
```csharp
protected override void OnMouseMove(MouseEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：引发 OnMouseMove 事件。
- **是否扩展方法**：否
- **参数说明**：
  - `MouseEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L332](/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L332)

#### `OnMouseUp`
```csharp
protected override void OnMouseUp(MouseEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：引发 OnMouseUp 事件。
- **是否扩展方法**：否
- **参数说明**：
  - `MouseEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L348](/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L348)

### 事件

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public event EventHandler ZoomChanged` | 当 ZoomChanged 发生时触发。 | [`L52`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L52) |

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `public const double DefaultZoomMin` | `0.1` | 获取或设置 DefaultZoomMin 的值。 | [`L20`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L20) |
| `public const double DefaultZoomMax` | `5` | 获取或设置 DefaultZoomMax 的值。 | [`L24`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L24) |
| `public const double DefaultZoomFactor` | `1.2` | 获取或设置 DefaultZoomFactor 的值。 | [`L28`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L28) |
| `public  bool PanningEnabled` | `true` | If true, cursor will be a hand and the mouse can be used to pan
within the document.  If false, cursor will be an arrow and
mouse operations can be defined by consumers of the control. | [`L59`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L59) |

---

# PdfiumViewer.PasswordForm

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/PasswordForm.cs:L14](/PdfiumViewer/PdfiumViewer/PasswordForm.cs#L14)
- **继承/实现**：Form
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：PDF 密码输入对话框表单。

## 声明

```csharp
public partial class PasswordForm
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PasswordForm()` | 初始化 <see cref="PasswordForm"/> 类的新实例。 | [`L27`](PdfiumViewer/PdfiumViewer/PasswordForm.cs#L27) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public string Password` | 获取或设置 Password 的值。 | [`L19`](PdfiumViewer/PdfiumViewer/PasswordForm.cs#L19) |

---

# PdfiumViewer.PdfDocumentGdi

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfDocumentGdi.cs:L13](/PdfiumViewer/PdfiumViewer/PdfDocumentGdi.cs#L13)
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
- **源码**：[PdfiumViewer/PdfiumViewer/PdfDocumentGdi.cs:L23](/PdfiumViewer/PdfiumViewer/PdfDocumentGdi.cs#L23)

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
- **源码**：[PdfiumViewer/PdfiumViewer/PdfDocumentGdi.cs:L64](/PdfiumViewer/PdfiumViewer/PdfDocumentGdi.cs#L64)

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
- **源码**：[PdfiumViewer/PdfiumViewer/PdfDocumentGdi.cs:L112](/PdfiumViewer/PdfiumViewer/PdfDocumentGdi.cs#L112)

---

# PdfiumViewer.PdfMarker

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfMarker.cs:L15](/PdfiumViewer/PdfiumViewer/PdfMarker.cs#L15)
- **继承/实现**：IPdfMarker
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：PDF 视图标记基类。

## 声明

```csharp
public  class PdfMarker
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfMarker(int page, RectangleF bounds, Color color)             : this(page, bounds, color, Color.Transparent, 0)` | 初始化 <see cref="PdfMarker"/> 类的新实例。 | [`L44`](PdfiumViewer/PdfiumViewer/PdfMarker.cs#L44) |
| `public PdfMarker(int page, RectangleF bounds, Color color, Color borderColor, float borderWidth)` | 初始化 <see cref="PdfMarker"/> 类的新实例。 | [`L57`](PdfiumViewer/PdfiumViewer/PdfMarker.cs#L57) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public int Page` | 获取或设置当前显示的页面索引（基于 0）。 | [`L20`](PdfiumViewer/PdfiumViewer/PdfMarker.cs#L20) |
| `public RectangleF Bounds` | 获取或设置几何边界矩形。 | [`L24`](PdfiumViewer/PdfiumViewer/PdfMarker.cs#L24) |
| `public Color Color` | 获取或设置 Color 的值。 | [`L28`](PdfiumViewer/PdfiumViewer/PdfMarker.cs#L28) |
| `public Color BorderColor` | 获取或设置 BorderColor 的值。 | [`L32`](PdfiumViewer/PdfiumViewer/PdfMarker.cs#L32) |
| `public float BorderWidth` | 获取或设置 BorderWidth 的值。 | [`L36`](PdfiumViewer/PdfiumViewer/PdfMarker.cs#L36) |

### 方法

#### `Draw`
```csharp
public void Draw(PdfRenderer renderer, Graphics graphics)
```
- **返回值**：`void`
- **XML 摘要**：执行 Draw 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `PdfRenderer renderer`
  - `Graphics graphics`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfMarker.cs:L71](/PdfiumViewer/PdfiumViewer/PdfMarker.cs#L71)

---

# PdfiumViewer.PdfMarkerCollection

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs:L13](/PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs#L13)
- **继承/实现**：Collection<IPdfMarker>
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：PDF 视图标记集合。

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
- **XML 摘要**：清空 Items。
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs:L23](/PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs#L23)

#### `InsertItem`
```csharp
protected override void InsertItem(int index, IPdfMarker item)
```
- **返回值**：`void`
- **XML 摘要**：执行 InsertItem 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `int index`
  - `IPdfMarker item`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs:L35](/PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs#L35)

#### `RemoveItem`
```csharp
protected override void RemoveItem(int index)
```
- **返回值**：`void`
- **XML 摘要**：移除 Item。
- **是否扩展方法**：否
- **参数说明**：
  - `int index`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs:L46](/PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs#L46)

#### `SetItem`
```csharp
protected override void SetItem(int index, IPdfMarker item)
```
- **返回值**：`void`
- **XML 摘要**：设置 Item。
- **是否扩展方法**：否
- **参数说明**：
  - `int index`
  - `IPdfMarker item`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs:L58](/PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs#L58)

#### `OnCollectionChanged`
```csharp
protected virtual void OnCollectionChanged(EventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：引发 OnCollectionChanged 事件。
- **是否扩展方法**：否
- **参数说明**：
  - `EventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs:L69](/PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs#L69)

### 事件

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public event EventHandler CollectionChanged` | 当 CollectionChanged 发生时触发。 | [`L18`](PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs#L18) |

---

# PdfiumViewer.PdfOperate

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfOperate.cs:L11](/PdfiumViewer/PdfiumViewer/PdfOperate.cs#L11)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：PDF 渲染与操作交互回调委托。

## 声明

```csharp
public  enum PdfOperate
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `None = 0` | `0` | 无 / 默认状态。 | [`L16`](PdfiumViewer/PdfiumViewer/PdfOperate.cs#L16) |
| `Matching = 1` | `1` | Matching 选项。 | [`L20`](PdfiumViewer/PdfiumViewer/PdfOperate.cs#L20) |
| `Shear = 2` | `2` | Shear 选项。 | [`L24`](PdfiumViewer/PdfiumViewer/PdfOperate.cs#L24) |
| `Copy = 3` | `3` | Copy 选项。 | [`L28`](PdfiumViewer/PdfiumViewer/PdfOperate.cs#L28) |
| `Edit = 4` | `4` | Edit 选项。 | [`L32`](PdfiumViewer/PdfiumViewer/PdfOperate.cs#L32) |

---

# PdfiumViewer.PdfRenderer

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L21](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L21)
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
| `public PdfRenderer()` | Initializes a new instance of the PdfRenderer class. | [`L823`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L823) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public string TextEditFontPath` | The full TrueType font path used to generate a new subset of fonts when editing text.
After setting, modifying the text will generate a new subset with "all edited text",
And replace the text object that may be missing words in the original PDF with a new font object.
At present, the subset only supports independent TTF (glyf/loca), not ttc/cff/cff2. | [`L133`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L133) |
| `public bool ReuseEmbeddedTextEditFonts` | Whether to allow reusing other fonts already embedded in the PDF that can cover the edited text.
A font with the same name as the original text object is preferred; note that other fonts may still change the glyph appearance. | [`L150`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L150) |
| `public IPdfDocument Document` | The associated PDF document. | [`L155`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L155) |
| `public PdfOperate PdfOperate` | 获取或设置 PdfOperate 的值。 | [`L160`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L160) |
| `public bool IsEditMinimum` | more FPDF_PAGEOBJ_PATH will be effect select,so default edit text and image | [`L613`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L613) |
| `[DefaultValue(true)]         public new bool TabStop` | Gets or sets a value indicating whether the user can give the focus to this control using the TAB key.
true if the user can give the focus to the control using the TAB key; otherwise, false. The default is true.Note:This property will always return true for an instance of the <see cref="T:System.Windows.Forms.Form"/> class.
</returns>
<filterpriority>1</filterpriority><PermissionSet><IPermission class="System.Security.Permissions.EnvironmentPermission, mscorlib, Version=2.0.3600.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" version="1" Unrestricted="true"/><IPermission class="System.Security.Permissions.FileIOPermission, mscorlib, Version=2.0.3600.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" version="1" Unrestricted="true"/><IPermission class="System.Security.Permissions.SecurityPermission, mscorlib, Version=2.0.3600.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" version="1" Flags="UnmanagedCode, ControlEvidence"/><IPermission class="System.Diagnostics.PerformanceCounterPermission, System, Version=2.0.3600.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" version="1" Unrestricted="true"/></PermissionSet> | [`L624`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L624) |
| `public int Page` | Gets or sets the currently focused page. | [`L634`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L634) |
| `public WinFormsPdfViewerZoomMode ZoomMode` | Gets or sets the way the document should be zoomed initially. | [`L735`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L735) |
| `public DotPdfium.Models.PdfRotation Rotation` | Gets or sets the current rotation of the PDF document. | [`L748`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L748) |
| `public bool IsTextSelected` | Indicates whether the user currently has text selected | [`L766`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L766) |
| `public string SelectedText` | Gets the currently selected text | [`L784`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L784) |
| `public PdfMarkerCollection Markers` | Gets a collection with all markers. | [`L818`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L818) |

### 方法

#### `PrepareForSave`
```csharp
public void PrepareForSave()
```
- **返回值**：`void`
- **XML 摘要**：Commit an active text edit before saving the document.
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L365](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L365)

#### `GetOuterBounds`
```csharp
public Rectangle GetOuterBounds(int page)
```
- **返回值**：`Rectangle`
- **XML 摘要**：Get the outer bounds of the page.
- **是否扩展方法**：否
- **参数说明**：
  - `int page`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L681](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L681)

#### `GetBoundsOffset`
```csharp
public Rectangle GetBoundsOffset(int page)
```
- **返回值**：`Rectangle`
- **XML 摘要**：Get the  BoundsOffset of the page.
- **是否扩展方法**：否
- **参数说明**：
  - `int page`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L694](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L694)

#### `GetBounds`
```csharp
public Rectangle GetBounds(int page)
```
- **返回值**：`Rectangle`
- **XML 摘要**：Get the  Bounds of the page.
- **是否扩展方法**：否
- **参数说明**：
  - `int page`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L710](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L710)

#### `GetImage`
```csharp
public System.Drawing.Image GetImage(int page)
```
- **返回值**：`System.Drawing.Image`
- **XML 摘要**：Get the image of the page.
- **是否扩展方法**：否
- **参数说明**：
  - `int page`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L724](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L724)

#### `PointToPdf`
```csharp
public PdfPagePoint PointToPdf(Point location)
```
- **返回值**：`PdfPagePoint`
- **XML 摘要**：Converts client coordinates to PDF coordinates.
- **是否扩展方法**：否
- **参数说明**：
  - `Point location`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L845](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L845)

#### `PointToLogicalPdf`
```csharp
public PdfPagePoint PointToLogicalPdf(Point location)
```
- **返回值**：`PdfPagePoint`
- **XML 摘要**：Converts client coordinates to PDF user space coordinates.
- **是否扩展方法**：否
- **参数说明**：
  - `Point location`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L887](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L887)

#### `PointFromPdf`
```csharp
public Point PointFromPdf(PdfPagePoint point)
```
- **返回值**：`Point`
- **XML 摘要**：Converts a PDF point to a client point.
- **是否扩展方法**：否
- **参数说明**：
  - `PdfPagePoint point`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L897](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L897)

#### `BoundsToPdf`
```csharp
public PdfPageRectangle BoundsToPdf(Rectangle bounds)
```
- **返回值**：`PdfPageRectangle`
- **XML 摘要**：Converts client bounds to PDF bounds.
- **是否扩展方法**：否
- **参数说明**：
  - `Rectangle bounds`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L922](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L922)

#### `BoundsToLogicalPdf`
```csharp
public PdfPageRectangle BoundsToLogicalPdf(Rectangle bounds)
```
- **返回值**：`PdfPageRectangle`
- **XML 摘要**：Converts client bounds to normalized PDF user space bounds.
- **是否扩展方法**：否
- **参数说明**：
  - `Rectangle bounds`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L940](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L940)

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
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L977](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L977)

#### `BoundsFromPdf`
```csharp
public Rectangle BoundsFromPdf(PdfPageRectangle bounds)
```
- **返回值**：`Rectangle`
- **XML 摘要**：Converts PDF bounds to client bounds.
- **是否扩展方法**：否
- **参数说明**：
  - `PdfPageRectangle bounds`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1003](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1003)

#### `OnLayout`
```csharp
protected override void OnLayout(LayoutEventArgs levent)
```
- **返回值**：`void`
- **XML 摘要**：Raises the <see cref="E:System.Windows.Forms.Control.Layout"/> event.
- **是否扩展方法**：否
- **参数说明**：
  - `LayoutEventArgs levent`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1068](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1068)

#### `OnZoomChanged`
```csharp
protected override void OnZoomChanged(EventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：Called when the zoom level changes.
- **是否扩展方法**：否
- **参数说明**：
  - `EventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1079](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1079)

#### `OnKeyDown`
```csharp
protected override void OnKeyDown(KeyEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：引发 OnKeyDown 事件。
- **是否扩展方法**：否
- **参数说明**：
  - `KeyEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1092](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1092)

#### `DeSelectAll`
```csharp
public void DeSelectAll()
```
- **返回值**：`void`
- **XML 摘要**：取消当前文本选择。
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1124](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1124)

#### `SelectAll`
```csharp
public void SelectAll()
```
- **返回值**：`void`
- **XML 摘要**：选中所有文本或内容。
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1135](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1135)

#### `CopySelection`
```csharp
public void CopySelection()
```
- **返回值**：`void`
- **XML 摘要**：复制当前选中的文本到剪贴板。
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1153](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1153)

#### `RemoveObject`
```csharp
public void RemoveObject()
```
- **返回值**：`void`
- **XML 摘要**：移除 Object。
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1166](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1166)

#### `Load`
```csharp
public void Load(IPdfDocument document)
```
- **返回值**：`void`
- **XML 摘要**：Load a <see cref="IPdfDocument"/> into the control.
- **是否扩展方法**：否
- **参数说明**：
  - `IPdfDocument document`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1196](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1196)

#### `OnPaint`
```csharp
protected override void OnPaint(PaintEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：Raises the <see cref="E:System.Windows.Forms.Control.Paint"/> event.
- **是否扩展方法**：否
- **参数说明**：
  - `PaintEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1404](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1404)

#### `GetDocumentBounds`
```csharp
protected override Rectangle GetDocumentBounds()
```
- **返回值**：`Rectangle`
- **XML 摘要**：Gets the document bounds.
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1528](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1528)

#### `OnSetCursor`
```csharp
protected override void OnSetCursor(SetCursorEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：Called whent he cursor changes.
- **是否扩展方法**：否
- **参数说明**：
  - `SetCursorEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1568](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1568)

#### `OnMouseDown`
```csharp
protected override void OnMouseDown(MouseEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：Raises the <see cref="E:System.Windows.Forms.Control.MouseDown" /> event.
- **是否扩展方法**：否
- **参数说明**：
  - `MouseEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1658](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1658)

#### `OnMouseUp`
```csharp
protected override void OnMouseUp(MouseEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：Raises the <see cref="E:System.Windows.Forms.Control.MouseUp" /> event.
- **是否扩展方法**：否
- **参数说明**：
  - `MouseEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1689](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1689)

#### `OnMouseMove`
```csharp
protected override void OnMouseMove(MouseEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：引发 OnMouseMove 事件。
- **是否扩展方法**：否
- **参数说明**：
  - `MouseEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1718](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1718)

#### `OnMouseDoubleClick`
```csharp
protected override void OnMouseDoubleClick(MouseEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：引发 OnMouseDoubleClick 事件。
- **是否扩展方法**：否
- **参数说明**：
  - `MouseEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1747](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1747)

#### `OnLinkClick`
```csharp
protected virtual void OnLinkClick(LinkClickEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：Called when a link is clicked.
- **是否扩展方法**：否
- **参数说明**：
  - `LinkClickEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L2688](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L2688)

#### `RotateLeft`
```csharp
public void RotateLeft()
```
- **返回值**：`void`
- **XML 摘要**：Rotate the PDF document left.
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L2698](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L2698)

#### `RotateRight`
```csharp
public void RotateRight()
```
- **返回值**：`void`
- **XML 摘要**：Rotate the PDF document right.
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L2706](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L2706)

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
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L2741](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L2741)

#### `ScrollIntoView`
```csharp
public void ScrollIntoView(PdfPageRectangle bounds)
```
- **返回值**：`void`
- **XML 摘要**：Scroll the PDF bounds into view.
- **是否扩展方法**：否
- **参数说明**：
  - `PdfPageRectangle bounds`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L2926](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L2926)

#### `ScrollIntoView`
```csharp
public void ScrollIntoView(Rectangle rectangle)
```
- **返回值**：`void`
- **XML 摘要**：Scroll the client rectangle into view.
- **是否扩展方法**：否
- **参数说明**：
  - `Rectangle rectangle`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L2935](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L2935)

#### `Dispose`
```csharp
protected override void Dispose(bool disposing)
```
- **返回值**：`void`
- **XML 摘要**：Releases the unmanaged resources used by the <see cref="T:System.Windows.Forms.Control"/> and its child controls and optionally releases the managed resources.
- **是否扩展方法**：否
- **参数说明**：
  - `bool disposing`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L3008](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L3008)

### 事件

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public event DeleBoundedText BoundedTextHandler` | 当 BoundedTextHandler 发生时触发。 | [`L37`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L37) |
| `public event DelePdfPoint PdfPointhandler` | 当 PdfPointhandler 发生时触发。 | [`L47`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L47) |
| `public event DeleBoundedCut BoundedCutHandler` | 当 BoundedCutHandler 发生时触发。 | [`L58`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L58) |
| `public event LinkClickEventHandler LinkClick` | Occurs when a link in the pdf document is clicked. | [`L2682`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L2682) |

---

# PdfiumViewer.PdfSearchManager

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfSearchManager.cs:L13](/PdfiumViewer/PdfiumViewer/PdfSearchManager.cs#L13)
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
- **源码**：[PdfiumViewer/PdfiumViewer/PdfSearchManager.cs:L103](/PdfiumViewer/PdfiumViewer/PdfSearchManager.cs#L103)

#### `FindNext`
```csharp
public bool FindNext(bool forward)
```
- **返回值**：`bool`
- **XML 摘要**：Find the next matched term.
- **是否扩展方法**：否
- **参数说明**：
  - `bool forward`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfSearchManager.cs:L150](/PdfiumViewer/PdfiumViewer/PdfSearchManager.cs#L150)

#### `Reset`
```csharp
public void Reset()
```
- **返回值**：`void`
- **XML 摘要**：Resets the search manager.
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/PdfSearchManager.cs:L212](/PdfiumViewer/PdfiumViewer/PdfSearchManager.cs#L212)

---

# PdfiumViewer.PdfViewer

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfViewer.cs:L16](/PdfiumViewer/PdfiumViewer/PdfViewer.cs#L16)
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
| `public PdfViewer()` | Initializes a new instance of the PdfViewer class. | [`L149`](PdfiumViewer/PdfiumViewer/PdfViewer.cs#L149) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `[DefaultValue(null)]         public IPdfDocument Document` | Gets or sets the PDF document. | [`L33`](PdfiumViewer/PdfiumViewer/PdfViewer.cs#L33) |
| `public PdfRenderer Renderer` | Get the <see cref="PdfRenderer"/> that renders the PDF document. | [`L54`](PdfiumViewer/PdfiumViewer/PdfViewer.cs#L54) |
| `[DefaultValue(null)]         public string DefaultDocumentName` | Gets or sets the default document name used when saving the document. | [`L62`](PdfiumViewer/PdfiumViewer/PdfViewer.cs#L62) |
| `[DefaultValue(PdfPrintMode.CutMargin)]         public PdfPrintMode DefaultPrintMode` | Gets or sets the default print mode. | [`L68`](PdfiumViewer/PdfiumViewer/PdfViewer.cs#L68) |
| `[DefaultValue(WinFormsPdfViewerZoomMode.FitHeight)]         public WinFormsPdfViewerZoomMode ZoomMode` | Gets or sets the way the document should be zoomed initially. | [`L74`](PdfiumViewer/PdfiumViewer/PdfViewer.cs#L74) |
| `[DefaultValue(true)]         public bool ShowToolbar` | Gets or sets whether the toolbar should be shown. | [`L84`](PdfiumViewer/PdfiumViewer/PdfViewer.cs#L84) |
| `[DefaultValue(true)]         public bool ShowBookmarks` | Gets or sets whether the bookmarks panel should be shown. | [`L94`](PdfiumViewer/PdfiumViewer/PdfViewer.cs#L94) |
| `[DefaultValue(null)]         public string DefaultPrinter` | Gets or sets the pre-selected printer to be used when the print
dialog shows up. | [`L109`](PdfiumViewer/PdfiumViewer/PdfViewer.cs#L109) |

### 方法

#### `SetLogs`
```csharp
public void SetLogs(Action<string> action)
```
- **返回值**：`void`
- **XML 摘要**：设置 Logs。
- **是否扩展方法**：否
- **参数说明**：
  - `Action<string> action`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfViewer.cs:L25](/PdfiumViewer/PdfiumViewer/PdfViewer.cs#L25)

#### `OnLinkClick`
```csharp
protected virtual void OnLinkClick(LinkClickEventArgs e)
```
- **返回值**：`void`
- **XML 摘要**：Called when a link is clicked.
- **是否扩展方法**：否
- **参数说明**：
  - `LinkClickEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfViewer.cs:L123](/PdfiumViewer/PdfiumViewer/PdfViewer.cs#L123)

#### `Close`
```csharp
public void Close()
```
- **返回值**：`void`
- **XML 摘要**：执行 Close 操作。
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/PdfViewer.cs:L165](/PdfiumViewer/PdfiumViewer/PdfViewer.cs#L165)

### 事件

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public event LinkClickEventHandler LinkClick` | Occurs when a link in the pdf document is clicked. | [`L117`](PdfiumViewer/PdfiumViewer/PdfViewer.cs#L117) |

---

# PdfiumViewer.RECT

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`struct`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/RECT.cs:L9](/PdfiumViewer/PdfiumViewer/RECT.cs#L9)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：Win32 矩形区域结构体。
- **特性**：`StructLayout(LayoutKind.Sequential)`

## 声明

```csharp
public  struct RECT
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public RECT(Rectangle r)` | 初始化 <see cref="RECT"/> 类的新实例。 | [`L33`](PdfiumViewer/PdfiumViewer/RECT.cs#L33) |

### 方法

#### `ToRectangle`
```csharp
public Rectangle ToRectangle()
```
- **返回值**：`Rectangle`
- **XML 摘要**：执行 ToRectangle 操作。
- **是否扩展方法**：否
- **源码**：[PdfiumViewer/PdfiumViewer/RECT.cs:L45](/PdfiumViewer/PdfiumViewer/RECT.cs#L45)

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `public  int left` | `-` | 获取或设置 left 的值。 | [`L15`](PdfiumViewer/PdfiumViewer/RECT.cs#L15) |
| `public  int top` | `-` | 获取或设置 top 的值。 | [`L19`](PdfiumViewer/PdfiumViewer/RECT.cs#L19) |
| `public  int right` | `-` | 获取或设置 right 的值。 | [`L23`](PdfiumViewer/PdfiumViewer/RECT.cs#L23) |
| `public  int bottom` | `-` | 获取或设置 bottom 的值。 | [`L27`](PdfiumViewer/PdfiumViewer/RECT.cs#L27) |

---

# PdfiumViewer.ResourceHelper

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/ResourceHelper.cs:L13](/PdfiumViewer/PdfiumViewer/ResourceHelper.cs#L13)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：程序集嵌入资源加载辅助类。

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
- **XML 摘要**：加载 Image1。
- **是否扩展方法**：否
- **参数说明**：
  - `string resourceName`
- **源码**：[PdfiumViewer/PdfiumViewer/ResourceHelper.cs:L20](/PdfiumViewer/PdfiumViewer/ResourceHelper.cs#L20)

#### `LoadImage`
```csharp
public static Bitmap LoadImage(string resourceName)
```
- **返回值**：`Bitmap`
- **XML 摘要**：加载 Image。
- **是否扩展方法**：否
- **参数说明**：
  - `string resourceName`
- **源码**：[PdfiumViewer/PdfiumViewer/ResourceHelper.cs:L40](/PdfiumViewer/PdfiumViewer/ResourceHelper.cs#L40)

---

# PdfiumViewer.ScrollAction

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/ScrollAction.cs:L12](/PdfiumViewer/PdfiumViewer/ScrollAction.cs#L12)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：视图滚动动作枚举。

## 声明

```csharp
public  enum ScrollAction
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `LineUp = 0` | `0` | LineUp 选项。 | [`L17`](PdfiumViewer/PdfiumViewer/ScrollAction.cs#L17) |
| `LineDown = 1` | `1` | LineDown 选项。 | [`L21`](PdfiumViewer/PdfiumViewer/ScrollAction.cs#L21) |
| `PageUp = 2` | `2` | PageUp 选项。 | [`L25`](PdfiumViewer/PdfiumViewer/ScrollAction.cs#L25) |
| `PageDown = 3` | `3` | PageDown 选项。 | [`L29`](PdfiumViewer/PdfiumViewer/ScrollAction.cs#L29) |
| `Home = 4` | `4` | Home 选项。 | [`L33`](PdfiumViewer/PdfiumViewer/ScrollAction.cs#L33) |
| `End = 5` | `5` | End 选项。 | [`L37`](PdfiumViewer/PdfiumViewer/ScrollAction.cs#L37) |

---

# PdfiumViewer.ScrollInfo

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/SCROLLINFO.cs:L8](/PdfiumViewer/PdfiumViewer/SCROLLINFO.cs#L8)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：Win32 滚动条信息结构体。
- **特性**：`StructLayout(LayoutKind.Sequential)`

## 声明

```csharp
public  class ScrollInfo
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public ScrollInfo()` | 初始化 <see cref="ScrollInfo"/> 类的新实例。 | [`L43`](PdfiumViewer/PdfiumViewer/SCROLLINFO.cs#L43) |
| `public ScrollInfo(int mask, int min, int max, int page, int pos)` | 初始化 <see cref="ScrollInfo"/> 类的新实例。 | [`L55`](PdfiumViewer/PdfiumViewer/SCROLLINFO.cs#L55) |

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `public  int cbSize` | `Marshal.SizeOf(typeof(ScrollInfo))` | 获取或设置 cbSize 的值。 | [`L14`](PdfiumViewer/PdfiumViewer/SCROLLINFO.cs#L14) |
| `public  int fMask` | `-` | 获取或设置 fMask 的值。 | [`L18`](PdfiumViewer/PdfiumViewer/SCROLLINFO.cs#L18) |
| `public  int nMin` | `-` | 获取或设置 nMin 的值。 | [`L22`](PdfiumViewer/PdfiumViewer/SCROLLINFO.cs#L22) |
| `public  int nMax` | `-` | 获取或设置 nMax 的值。 | [`L26`](PdfiumViewer/PdfiumViewer/SCROLLINFO.cs#L26) |
| `public  int nPage` | `-` | 获取或设置 nPage 的值。 | [`L30`](PdfiumViewer/PdfiumViewer/SCROLLINFO.cs#L30) |
| `public  int nPos` | `-` | 获取或设置 nPos 的值。 | [`L34`](PdfiumViewer/PdfiumViewer/SCROLLINFO.cs#L34) |
| `public  int nTrackPos` | `-` | 获取或设置 nTrackPos 的值。 | [`L38`](PdfiumViewer/PdfiumViewer/SCROLLINFO.cs#L38) |

---

# PdfiumViewer.SetCursorEventArgs

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs:L14](/PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs#L14)
- **继承/实现**：EventArgs
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：设置鼠标光标事件参数。

## 声明

```csharp
public  class SetCursorEventArgs
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public SetCursorEventArgs(Point location, HitTest hitTest)` | 初始化 <see cref="SetCursorEventArgs"/> 类的新实例。 | [`L36`](PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs#L36) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public Point Location` | 获取或设置 Location 的值。 | [`L19`](PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs#L19) |
| `public HitTest HitTest` | 获取或设置 HitTest 的值。 | [`L24`](PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs#L24) |
| `public Cursor Cursor` | 获取或设置 Cursor 的值。 | [`L29`](PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs#L29) |

---

# PdfiumViewer.SetCursorEventHandler

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`delegate`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs:L48](/PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs#L48)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：设置鼠标光标事件处理委托。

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
- **XML 摘要**：设置鼠标光标事件处理委托。
- **是否扩展方法**：否
- **参数说明**：
  - `object sender`
  - `SetCursorEventArgs e`
- **源码**：[PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs:L48](/PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs#L48)

---

# PdfiumViewer.WinFormsPdfViewerCursorMode

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs:L10](/PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L10)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：WinForms PDF 查看器光标模式枚举。

## 声明

```csharp
public  enum WinFormsPdfViewerCursorMode
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `None = 0` | `0` | 无 / 默认状态。 | [`L15`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L15) |
| `Pan = 1` | `1` | 平移/拖拽模式。 | [`L19`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L19) |
| `TextSelection = 2` | `2` | TextSelection 选项。 | [`L23`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L23) |
| `Cross = 3` | `3` | Cross 选项。 | [`L27`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L27) |
| `Move = 4` | `4` | Move 选项。 | [`L31`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L31) |
| `LeftTop = 5` | `5` | LeftTop 选项。 | [`L35`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L35) |
| `Top = 6` | `6` | Top 选项。 | [`L39`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L39) |
| `RightTop = 7` | `7` | RightTop 选项。 | [`L43`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L43) |
| `Right = 8` | `8` | Right 选项。 | [`L47`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L47) |
| `RightBottom = 9` | `9` | RightBottom 选项。 | [`L51`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L51) |
| `Bottom = 10` | `10` | Bottom 选项。 | [`L55`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L55) |
| `LeftBottom = 11` | `11` | LeftBottom 选项。 | [`L59`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L59) |
| `Left = 12` | `12` | Left 选项。 | [`L63`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L63) |
| `Rotation = 13` | `13` | Rotation 选项。 | [`L67`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L67) |

---

# PdfiumViewer.WinFormsPdfViewerZoomMode

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/PdfViewerZoomMode.cs:L8](/PdfiumViewer/PdfiumViewer/PdfViewerZoomMode.cs#L8)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：WinForms PDF 查看器缩放模式枚举。

## 声明

```csharp
public  enum WinFormsPdfViewerZoomMode
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `None = 0` | `0` | 无 / 默认状态。 | [`L13`](PdfiumViewer/PdfiumViewer/PdfViewerZoomMode.cs#L13) |
| `FitHeight = 1` | `1` | 适合高度。 | [`L17`](PdfiumViewer/PdfiumViewer/PdfViewerZoomMode.cs#L17) |
| `FitWidth = 2` | `2` | 适合宽度。 | [`L21`](PdfiumViewer/PdfiumViewer/PdfViewerZoomMode.cs#L21) |
| `FitBest = 3` | `3` | FitBest 选项。 | [`L25`](PdfiumViewer/PdfiumViewer/PdfViewerZoomMode.cs#L25) |

---

# PdfiumViewer.UControl.DeleChangeTextFont

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer.UControl
- **类型**：`delegate`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs:L22](/PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs#L22)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：变更文本字体回调委托。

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
- **XML 摘要**：变更文本字体回调委托。
- **是否扩展方法**：否
- **参数说明**：
  - `Color color`
  - `float size`
- **源码**：[PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs:L22](/PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs#L22)

---

# PdfiumViewer.UControl.DeleModifyTextFont

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer.UControl
- **类型**：`delegate`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs:L36](/PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L36)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：修改文本字体回调委托。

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
- **XML 摘要**：修改文本字体回调委托。
- **是否扩展方法**：否
- **参数说明**：
  - `Color color`
  - `float size`
  - `TextBoxOperate operate`
- **源码**：[PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs:L36](/PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L36)

---

# PdfiumViewer.UControl.PositionEnum

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer.UControl
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs:L243](/PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L243)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：文本控制块位置锚点枚举。
- **特性**：`Flags`

## 声明

```csharp
public  enum PositionEnum
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `None = 0x00000000` | `0x00000000` | 无 / 默认状态。 | [`L249`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L249) |
| `Left = 0x00000001` | `0x00000001` | Left 选项。 | [`L253`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L253) |
| `Top = 0x00000010` | `0x00000010` | Top 选项。 | [`L257`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L257) |
| `Right = 0x00000100` | `0x00000100` | Right 选项。 | [`L261`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L261) |
| `Bottom = 0x00001000` | `0x00001000` | Bottom 选项。 | [`L265`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L265) |
| `All = 0x00001111` | `0x00001111` | All 选项。 | [`L269`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L269) |

---

# PdfiumViewer.UControl.TextBoxOperate

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer.UControl
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs:L12](/PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L12)
- **继承/实现**：无
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：文本编辑控件操作类型枚举。

## 声明

```csharp
public  enum TextBoxOperate
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `Enter = 0` | `0` | Enter 选项。 | [`L17`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L17) |
| `ChangeText = 1` | `1` | ChangeText 选项。 | [`L21`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L21) |

---

# PdfiumViewer.UControl.TextEditor

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer.UControl
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs:L27](/PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L27)
- **继承/实现**：TextBox
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：PDF 文本编辑与绘制控件。
- **特性**：`ToolboxItem(true)`

## 声明

```csharp
public  class TextEditor
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public TextEditor()` | 初始化 <see cref="TextEditor"/> 类的新实例。 | [`L128`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L128) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `[Description("The border color")]         public Color BorderColor` | 获取或设置 BorderColor 的值。 | [`L55`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L55) |
| `[Description("The border width")]         public int BorderWidth` | 获取或设置 BorderWidth 的值。 | [`L70`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L70) |
| `public PositionEnum BorderPositionStyle` | 获取或设置 BorderPositionStyle 的值。 | [`L85`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L85) |
| `public int Page` | 获取或设置当前显示的页面索引（基于 0）。 | [`L97`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L97) |
| `public string OrgText` | 获取或设置 OrgText 的值。 | [`L101`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L101) |
| `public IPdfPageObject PageObject` | 获取或设置 PageObject 的值。 | [`L106`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L106) |
| `public float FontSize` | 获取或设置 FontSize 的值。 | [`L111`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L111) |
| `public Color FontColor` | 获取或设置 FontColor 的值。 | [`L116`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L116) |
| `public RectangleF ObjBounds` | 获取或设置 ObjBounds 的值。 | [`L120`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L120) |
| `public bool EnterCommits` | Whether Enter commits. When true in multiline editing, Enter only inserts a newline and Ctrl+Enter must be used to commit. | [`L123`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L123) |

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
- **源码**：[PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs:L138](/PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L138)

#### `WndProc`
```csharp
protected override void WndProc(ref Message m)
```
- **返回值**：`void`
- **XML 摘要**：执行 WndProc 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `ref Message m`
- **源码**：[PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs:L199](/PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L199)

#### `Dispose`
```csharp
protected override void Dispose(bool disposing)
```
- **返回值**：`void`
- **XML 摘要**：释放由当前实例占用的托管与非托管资源。
- **是否扩展方法**：否
- **参数说明**：
  - `bool disposing`
- **源码**：[PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs:L233](/PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L233)

### 事件

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public event EventHandler CommitRequested` | Raised when the user confirms and commits (Enter while not in an IME composition state). | [`L43`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L43) |
| `public event EventHandler CancelRequested` | Raised when the user cancels editing (Escape). | [`L46`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L46) |

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `public  DeleModifyTextFont ModifyTextFontHandler` | `-` | 获取或设置 ModifyTextFontHandler 的值。 | [`L40`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L40) |

---

# PdfiumViewer.UControl.TextEditTool

- **程序集**：PdfiumViewer
- **命名空间**：PdfiumViewer.UControl
- **类型**：`class`
- **可见性**：`public`
- **源码**：[PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs:L15](/PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs#L15)
- **继承/实现**：Form
- **平台**：windows
- **目标框架**：net40, net45, net5.0-windows, net8.0-windows
- **XML 摘要**：PDF 文本编辑工具条组件。

## 声明

```csharp
public partial class TextEditTool
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public TextEditTool()` | 初始化 <see cref="TextEditTool"/> 类的新实例。 | [`L30`](PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs#L30) |

### 方法

#### `SetData`
```csharp
public void SetData(Color color, float size)
```
- **返回值**：`void`
- **XML 摘要**：设置 Data。
- **是否扩展方法**：否
- **参数说明**：
  - `Color color`
  - `float size`
- **源码**：[PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs:L39](/PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs#L39)

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `public  DeleChangeTextFont ChangeTextFontHandle` | `-` | 获取或设置 ChangeTextFontHandle 的值。 | [`L26`](PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs#L26) |

