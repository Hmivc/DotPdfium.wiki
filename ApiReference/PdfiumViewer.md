English | [简体中文](./PdfiumViewer.zh-CN)

# PdfiumViewer Public API Declaration Reference

- **Assembly**: `PdfiumViewer`
- **Target Frameworks**: `net40; net45; net5.0-windows; net8.0-windows`
- **Platform Identifier**: `windows`

---

# PdfiumViewer.AnnotMarker

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/AnnotMarker.cs:L12](/PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L12)
- **Inheritance / Implements**: IPdfMarker
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: PDF page annotation marker.

## Declaration

```csharp
public  class AnnotMarker
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public AnnotMarker(int page, string author, string content, RectangleF bounds, double zoom, string fontName = null, double fontSize = 6, Color? backColor = null)` | Initializes a new instance of the <see cref="AnnotMarker"/> class. | [`L52`](PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L52) |
| `public AnnotMarker(int page, IPdfPageLink link, RectangleF bounds, double zoom)             : this(page, link?.Author, link?.Content, bounds, zoom)` | Initializes a new instance of the <see cref="AnnotMarker"/> class. | [`L71`](PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L71) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public int Page` | Gets or sets the currently displayed page index (zero-based). | [`L17`](PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L17) |
| `public string Author` | Gets or sets the value of Author. | [`L21`](PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L21) |
| `public string Content` | Gets or sets the value of Content. | [`L25`](PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L25) |
| `public double FontSize` | Gets or sets the value of FontSize. | [`L29`](PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L29) |
| `public string FontName` | Gets or sets the value of FontName. | [`L33`](PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L33) |
| `public Color BackColor` | Gets or sets the value of BackColor. | [`L37`](PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L37) |

### Methods

#### `Draw`
```csharp
public void Draw(PdfRenderer renderer, Graphics graphics)
```
- **Returns**: `void`
- **XML Summary**: Performs the Draw operation.
- **Is Extension Method**: No
- **Parameters**:
  - `PdfRenderer renderer`
  - `Graphics graphics`
- **Source**: [PdfiumViewer/PdfiumViewer/AnnotMarker.cs:L81](/PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L81)

---

# PdfiumViewer.Clipboard

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/Clipboard.cs:L11](/PdfiumViewer/PdfiumViewer/Clipboard.cs#L11)
- **Inheritance / Implements**: None
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: Clipboard data operation helper class.

## Declaration

```csharp
public  class Clipboard
```

### Methods

#### `OpenClipboard`
```csharp
[DllImport("User32")]
        public static extern bool OpenClipboard(IntPtr hWndNewOwner)
```
- **Returns**: `bool`
- **XML Summary**: Performs the OpenClipboard operation.
- **Is Extension Method**: No
- **Parameters**:
  - `IntPtr hWndNewOwner`
- **Source**: [PdfiumViewer/PdfiumViewer/Clipboard.cs:L18](/PdfiumViewer/PdfiumViewer/Clipboard.cs#L18)

#### `CloseClipboard`
```csharp
[DllImport("User32")]
        public static extern bool CloseClipboard()
```
- **Returns**: `bool`
- **XML Summary**: Performs the CloseClipboard operation.
- **Is Extension Method**: No
- **Source**: [PdfiumViewer/PdfiumViewer/Clipboard.cs:L25](/PdfiumViewer/PdfiumViewer/Clipboard.cs#L25)

#### `EmptyClipboard`
```csharp
[DllImport("User32")]
        public static extern bool EmptyClipboard()
```
- **Returns**: `bool`
- **XML Summary**: Performs the EmptyClipboard operation.
- **Is Extension Method**: No
- **Source**: [PdfiumViewer/PdfiumViewer/Clipboard.cs:L32](/PdfiumViewer/PdfiumViewer/Clipboard.cs#L32)

#### `IsClipboardFormatAvailable`
```csharp
[DllImport("User32")]
        public static extern bool IsClipboardFormatAvailable(int format)
```
- **Returns**: `bool`
- **XML Summary**: Performs the IsClipboardFormatAvailable operation.
- **Is Extension Method**: No
- **Parameters**:
  - `int format`
- **Source**: [PdfiumViewer/PdfiumViewer/Clipboard.cs:L40](/PdfiumViewer/PdfiumViewer/Clipboard.cs#L40)

#### `GetClipboardData`
```csharp
[DllImport("User32")]
        public static extern IntPtr GetClipboardData(int uFormat)
```
- **Returns**: `IntPtr`
- **XML Summary**: Gets ClipboardData.
- **Is Extension Method**: No
- **Parameters**:
  - `int uFormat`
- **Source**: [PdfiumViewer/PdfiumViewer/Clipboard.cs:L48](/PdfiumViewer/PdfiumViewer/Clipboard.cs#L48)

#### `SetClipboardData`
```csharp
[DllImport("User32", CharSet = CharSet.Unicode)]
        public static extern IntPtr SetClipboardData(int uFormat, IntPtr hMem)
```
- **Returns**: `IntPtr`
- **XML Summary**: Sets ClipboardData.
- **Is Extension Method**: No
- **Parameters**:
  - `int uFormat`
  - `IntPtr hMem`
- **Source**: [PdfiumViewer/PdfiumViewer/Clipboard.cs:L57](/PdfiumViewer/PdfiumViewer/Clipboard.cs#L57)

#### `SetText`
```csharp
public static void SetText(string text)
```
- **Returns**: `void`
- **XML Summary**: Adds text to the clipboard.
- **Is Extension Method**: No
- **Parameters**:
  - `string text`
- **Source**: [PdfiumViewer/PdfiumViewer/Clipboard.cs:L64](/PdfiumViewer/PdfiumViewer/Clipboard.cs#L64)

---

# PdfiumViewer.ClipboardFormat

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/Clipboard.cs:L96](/PdfiumViewer/PdfiumViewer/Clipboard.cs#L96)
- **Inheritance / Implements**: None
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: Clipboard data format enum.

## Declaration

```csharp
public static class ClipboardFormat
```

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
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

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L19](/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L19)
- **Inheritance / Implements**: Control
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: Custom scroll view base control.

## Declaration

```csharp
public  class CustomScrollControl
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public CustomScrollControl()` | Initializes a new instance of the <see cref="CustomScrollControl"/> class. | [`L137`](PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L137) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `protected override CreateParams CreateParams` | Gets or sets the value of CreateParams. | [`L79`](PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L79) |
| `public override Rectangle DisplayRectangle` | Gets or sets the value of DisplayRectangle. | [`L101`](PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L101) |
| `[Browsable(false)]         public bool HScroll` | Gets or sets the value of HScroll. | [`L125`](PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L125) |
| `[Browsable(false)]         public bool VScroll` | Gets or sets the value of VScroll. | [`L131`](PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L131) |

### Methods

#### `OnScroll`
```csharp
protected virtual void OnScroll(ScrollEventArgs se)
```
- **Returns**: `void`
- **XML Summary**: Raises the OnScroll event.
- **Is Extension Method**: No
- **Parameters**:
  - `ScrollEventArgs se`
- **Source**: [PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L36](/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L36)

#### `OnDisplayRectangleChanged`
```csharp
protected virtual void OnDisplayRectangleChanged(EventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Raises the OnDisplayRectangleChanged event.
- **Is Extension Method**: No
- **Parameters**:
  - `EventArgs e`
- **Source**: [PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L53](/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L53)

#### `OnSetCursor`
```csharp
protected virtual void OnSetCursor(SetCursorEventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Raises the OnSetCursor event.
- **Is Extension Method**: No
- **Parameters**:
  - `SetCursorEventArgs e`
- **Source**: [PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L69](/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L69)

#### `SetDisplaySize`
```csharp
protected void SetDisplaySize(Size size)
```
- **Returns**: `void`
- **XML Summary**: Sets DisplaySize.
- **Is Extension Method**: No
- **Parameters**:
  - `Size size`
- **Source**: [PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L151](/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L151)

#### `OnLayout`
```csharp
protected override void OnLayout(LayoutEventArgs levent)
```
- **Returns**: `void`
- **XML Summary**: Raises the OnLayout event.
- **Is Extension Method**: No
- **Parameters**:
  - `LayoutEventArgs levent`
- **Source**: [PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L226](/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L226)

#### `OnMouseWheel`
```csharp
protected override void OnMouseWheel(MouseEventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Raises the OnMouseWheel event.
- **Is Extension Method**: No
- **Parameters**:
  - `MouseEventArgs e`
- **Source**: [PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L237](/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L237)

#### `OnVisibleChanged`
```csharp
protected override void OnVisibleChanged(EventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Raises the OnVisibleChanged event.
- **Is Extension Method**: No
- **Parameters**:
  - `EventArgs e`
- **Source**: [PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L285](/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L285)

#### `SetDisplayRectLocation`
```csharp
public void SetDisplayRectLocation(Point offset)
```
- **Returns**: `void`
- **XML Summary**: Sets DisplayRectLocation.
- **Is Extension Method**: No
- **Parameters**:
  - `Point offset`
- **Source**: [PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L297](/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L297)

#### `SetDisplayRectLocation`
```csharp
public void SetDisplayRectLocation(Point offset, bool preserveContents)
```
- **Returns**: `void`
- **XML Summary**: Sets DisplayRectLocation.
- **Is Extension Method**: No
- **Parameters**:
  - `Point offset`
  - `bool preserveContents`
- **Source**: [PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L307](/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L307)

#### `PerformScroll`
```csharp
public void PerformScroll(ScrollAction action, Orientation scrollBar)
```
- **Returns**: `void`
- **XML Summary**: Performs the PerformScroll operation.
- **Is Extension Method**: No
- **Parameters**:
  - `ScrollAction action`
  - `Orientation scrollBar`
- **Source**: [PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L597](/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L597)

#### `WndProc`
```csharp
[EditorBrowsable(EditorBrowsableState.Advanced)]
#if NETFRAMEWORK
        [SecurityPermission(SecurityAction.LinkDemand, Flags = SecurityPermissionFlag.UnmanagedCode)]
#endif
        protected override void WndProc(ref System.Windows.Forms.Message m)
```
- **Returns**: `void`
- **XML Summary**: Performs the WndProc operation.
- **Is Extension Method**: No
- **Parameters**:
  - `ref System.Windows.Forms.Message m`
- **Source**: [PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L707](/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L707)

#### `IsInputKey`
```csharp
protected override bool IsInputKey(Keys keyData)
```
- **Returns**: `bool`
- **XML Summary**: Determines whether the specified key is a regular input key or a special key that requires preprocessing.
true if the specified key is a regular input key; otherwise, false.
</returns>
- **Is Extension Method**: No
- **Parameters**:
  - `Keys keyData`
- **Source**: [PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L747](/PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L747)

### Events

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public event ScrollEventHandler Scroll` | Raised when Scroll occurs. | [`L30`](PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L30) |
| `public event EventHandler DisplayRectangleChanged` | Raised when DisplayRectangleChanged occurs. | [`L47`](PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L47) |
| `public event SetCursorEventHandler SetCursor` | Raised when SetCursor occurs. | [`L63`](PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L63) |

---

# PdfiumViewer.DeleBoundedCut

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer
- **Type**: `delegate`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L54](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L54)
- **Inheritance / Implements**: None
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: DeleBoundedCut delegate.

## Declaration

```csharp
public  delegate DeleBoundedCut
```

### Methods

#### `DeleBoundedCut`
```csharp
public delegate void DeleBoundedCut(int page, Rectangle rectangle);
```
- **Returns**: `void`
- **XML Summary**: DeleBoundedCut delegate.
- **Is Extension Method**: No
- **Parameters**:
  - `int page`
  - `Rectangle rectangle`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L54](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L54)

---

# PdfiumViewer.DeleBoundedText

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer
- **Type**: `delegate`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L33](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L33)
- **Inheritance / Implements**: None
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: DeleBoundedText delegate.

## Declaration

```csharp
public  delegate DeleBoundedText
```

### Methods

#### `DeleBoundedText`
```csharp
public delegate void DeleBoundedText(int page, int x, int y, int x1, int y1, string txt, bool isEdit);
```
- **Returns**: `void`
- **XML Summary**: DeleBoundedText delegate.
- **Is Extension Method**: No
- **Parameters**:
  - `int page`
  - `int x`
  - `int y`
  - `int x1`
  - `int y1`
  - `string txt`
  - `bool isEdit`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L33](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L33)

---

# PdfiumViewer.DelePdfPoint

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer
- **Type**: `delegate`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L43](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L43)
- **Inheritance / Implements**: None
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: DelePdfPoint delegate.

## Declaration

```csharp
public  delegate DelePdfPoint
```

### Methods

#### `DelePdfPoint`
```csharp
public delegate void DelePdfPoint(PdfPagePoint point);
```
- **Returns**: `void`
- **XML Summary**: DelePdfPoint delegate.
- **Is Extension Method**: No
- **Parameters**:
  - `PdfPagePoint point`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L43](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L43)

---

# PdfiumViewer.HitTest

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer
- **Type**: `enum`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/HitTest.cs:L6](/PdfiumViewer/PdfiumViewer/HitTest.cs#L6)
- **Inheritance / Implements**: None
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: PDF view hit-test region enum.

## Declaration

```csharp
public  enum HitTest
```

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `Border = 18` | `18` | Border option. | [`L11`](PdfiumViewer/PdfiumViewer/HitTest.cs#L11) |
| `Bottom = 15` | `15` | Bottom option. | [`L15`](PdfiumViewer/PdfiumViewer/HitTest.cs#L15) |
| `BottomLeft = 16` | `16` | BottomLeft option. | [`L19`](PdfiumViewer/PdfiumViewer/HitTest.cs#L19) |
| `BottomRight = 17` | `17` | BottomRight option. | [`L23`](PdfiumViewer/PdfiumViewer/HitTest.cs#L23) |
| `Caption = 2` | `2` | Caption option. | [`L27`](PdfiumViewer/PdfiumViewer/HitTest.cs#L27) |
| `Client = 1` | `1` | Client option. | [`L31`](PdfiumViewer/PdfiumViewer/HitTest.cs#L31) |
| `CloseButton = 20` | `20` | CloseButton option. | [`L35`](PdfiumViewer/PdfiumViewer/HitTest.cs#L35) |
| `Error = -2` | `-2` | Error option. | [`L39`](PdfiumViewer/PdfiumViewer/HitTest.cs#L39) |
| `GrowBox = 4` | `4` | GrowBox option. | [`L43`](PdfiumViewer/PdfiumViewer/HitTest.cs#L43) |
| `HelpButton = 21` | `21` | HelpButton option. | [`L47`](PdfiumViewer/PdfiumViewer/HitTest.cs#L47) |
| `HorizontalScroll = 6` | `6` | HorizontalScroll option. | [`L51`](PdfiumViewer/PdfiumViewer/HitTest.cs#L51) |
| `Left = 10` | `10` | Left option. | [`L55`](PdfiumViewer/PdfiumViewer/HitTest.cs#L55) |
| `MaximizeButton = 9` | `9` | MaximizeButton option. | [`L59`](PdfiumViewer/PdfiumViewer/HitTest.cs#L59) |
| `Menu = 5` | `5` | Menu option. | [`L63`](PdfiumViewer/PdfiumViewer/HitTest.cs#L63) |
| `MinimizeButton = 8` | `8` | MinimizeButton option. | [`L67`](PdfiumViewer/PdfiumViewer/HitTest.cs#L67) |
| `Nowhere = 0` | `0` | Nowhere option. | [`L71`](PdfiumViewer/PdfiumViewer/HitTest.cs#L71) |
| `Object = 19` | `19` | Object option. | [`L75`](PdfiumViewer/PdfiumViewer/HitTest.cs#L75) |
| `Right = 11` | `11` | Right option. | [`L79`](PdfiumViewer/PdfiumViewer/HitTest.cs#L79) |
| `SystemMenu = 3` | `3` | SystemMenu option. | [`L83`](PdfiumViewer/PdfiumViewer/HitTest.cs#L83) |
| `Top = 12` | `12` | Top option. | [`L87`](PdfiumViewer/PdfiumViewer/HitTest.cs#L87) |
| `TopLeft = 13` | `13` | TopLeft option. | [`L91`](PdfiumViewer/PdfiumViewer/HitTest.cs#L91) |
| `TopRight = 14` | `14` | TopRight option. | [`L95`](PdfiumViewer/PdfiumViewer/HitTest.cs#L95) |
| `Transparent = -1` | `-1` | Transparent option. | [`L99`](PdfiumViewer/PdfiumViewer/HitTest.cs#L99) |
| `VerticalScroll = 7` | `7` | VerticalScroll option. | [`L103`](PdfiumViewer/PdfiumViewer/HitTest.cs#L103) |

---

# PdfiumViewer.IPdfMarker

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer
- **Type**: `interface`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/IPdfMarker.cs:L11](/PdfiumViewer/PdfiumViewer/IPdfMarker.cs#L11)
- **Inheritance / Implements**: None
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: Represents a marker on a PDF page.

## Declaration

```csharp
public  interface IPdfMarker
```

---

# PdfiumViewer.LinkClickEventArgs

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/LinkClickEventHandler.cs:L11](/PdfiumViewer/PdfiumViewer/LinkClickEventHandler.cs#L11)
- **Inheritance / Implements**: HandledEventArgs
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: PDF hyperlink click event arguments.

## Declaration

```csharp
public  class LinkClickEventArgs
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public LinkClickEventArgs(IPdfPageLink link)` | Initializes a new instance of the <see cref="LinkClickEventArgs"/> class. | [`L22`](PdfiumViewer/PdfiumViewer/LinkClickEventHandler.cs#L22) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public IPdfPageLink Link` | Gets the link that was clicked. | [`L16`](PdfiumViewer/PdfiumViewer/LinkClickEventHandler.cs#L16) |

---

# PdfiumViewer.LinkClickEventHandler

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer
- **Type**: `delegate`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/LinkClickEventHandler.cs:L33](/PdfiumViewer/PdfiumViewer/LinkClickEventHandler.cs#L33)
- **Inheritance / Implements**: None
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: PDF hyperlink click event handler delegate.

## Declaration

```csharp
public  delegate LinkClickEventHandler
```

### Methods

#### `LinkClickEventHandler`
```csharp
public delegate void LinkClickEventHandler(object sender, LinkClickEventArgs e);
```
- **Returns**: `void`
- **XML Summary**: PDF hyperlink click event handler delegate.
- **Is Extension Method**: No
- **Parameters**:
  - `object sender`
  - `LinkClickEventArgs e`
- **Source**: [PdfiumViewer/PdfiumViewer/LinkClickEventHandler.cs:L33](/PdfiumViewer/PdfiumViewer/LinkClickEventHandler.cs#L33)

---

# PdfiumViewer.MouseWheelMode

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer
- **Type**: `enum`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/MouseWheelMode.cs:L12](/PdfiumViewer/PdfiumViewer/MouseWheelMode.cs#L12)
- **Inheritance / Implements**: None
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: Mouse wheel operation mode enum.

## Declaration

```csharp
public  enum MouseWheelMode
```

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `PanAndZoom = 0` | `0` | PanAndZoom option. | [`L17`](PdfiumViewer/PdfiumViewer/MouseWheelMode.cs#L17) |
| `Pan = 1` | `1` | Pan/drag mode. | [`L21`](PdfiumViewer/PdfiumViewer/MouseWheelMode.cs#L21) |
| `Zoom = 2` | `2` | Custom zoom ratio. | [`L25`](PdfiumViewer/PdfiumViewer/MouseWheelMode.cs#L25) |

---

# PdfiumViewer.PanningZoomingScrollControl

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L15](/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L15)
- **Inheritance / Implements**: CustomScrollControl
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: Scroll view control that supports panning and zooming.

## Declaration

```csharp
public  class PanningZoomingScrollControl
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `protected PanningZoomingScrollControl()` | Initializes a new instance of the <see cref="PanningZoomingScrollControl"/> class. | [`L121`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L121) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `[Browsable(false)]         [DefaultValue(1.0)]         public double Zoom` | Gets or sets the current zoom level. | [`L85`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L85) |
| `[DefaultValue(DefaultZoomFactor)]         public double ZoomFactor` | Gets or sets the value of ZoomFactor. | [`L115`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L115) |
| `[DefaultValue(DefaultZoomMin)]         public double ZoomMin` | Gets or sets the value of ZoomMin. | [`L131`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L131) |
| `[DefaultValue(DefaultZoomMax)]         public double ZoomMax` | Gets or sets the value of ZoomMax. | [`L145`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L145) |
| `[DefaultValue(MouseWheelMode.PanAndZoom)]         public MouseWheelMode MouseWheelMode` | Gets or sets the value of MouseWheelMode. | [`L175`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L175) |

### Methods

#### `OnZoomChanged`
```csharp
protected virtual void OnZoomChanged(EventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Raises the OnZoomChanged event.
- **Is Extension Method**: No
- **Parameters**:
  - `EventArgs e`
- **Source**: [PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L74](/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L74)

#### `SetZoom`
```csharp
protected virtual void SetZoom(double value, Point? focus)
```
- **Returns**: `void`
- **XML Summary**: Sets Zoom.
- **Is Extension Method**: No
- **Parameters**:
  - `double value`
  - `Point? focus`
- **Source**: [PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L103](/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L103)

#### `ZoomIn`
```csharp
public void ZoomIn()
```
- **Returns**: `void`
- **XML Summary**: Zooms the PDF document in one step.
- **Is Extension Method**: No
- **Source**: [PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L159](/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L159)

#### `ZoomOut`
```csharp
public void ZoomOut()
```
- **Returns**: `void`
- **XML Summary**: Zooms the PDF document out one step.
- **Is Extension Method**: No
- **Source**: [PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L167](/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L167)

#### `OnMouseWheel`
```csharp
protected override void OnMouseWheel(MouseEventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Raises the <see cref="E:System.Windows.Forms.Control.MouseWheel"/> event.
- **Is Extension Method**: No
- **Parameters**:
  - `MouseEventArgs e`
- **Source**: [PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L182](/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L182)

#### `GetDocumentBounds`
```csharp
protected virtual Rectangle GetDocumentBounds()
```
- **Returns**: `Rectangle`
- **XML Summary**: Gets DocumentBounds.
- **Is Extension Method**: No
- **Source**: [PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L224](/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L224)

#### `IsInputKey`
```csharp
protected override bool IsInputKey(Keys keyData)
```
- **Returns**: `bool`
- **XML Summary**: Determines whether the specified key is a regular input key or a special key that requires preprocessing.
true if the specified key is a regular input key; otherwise, false.
</returns>
- **Is Extension Method**: No
- **Parameters**:
  - `Keys keyData`
- **Source**: [PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L236](/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L236)

#### `OnSetCursor`
```csharp
protected override void OnSetCursor(SetCursorEventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Raises the OnSetCursor event.
- **Is Extension Method**: No
- **Parameters**:
  - `SetCursorEventArgs e`
- **Source**: [PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L293](/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L293)

#### `OnLayout`
```csharp
protected override void OnLayout(LayoutEventArgs levent)
```
- **Returns**: `void`
- **XML Summary**: Raises the OnLayout event.
- **Is Extension Method**: No
- **Parameters**:
  - `LayoutEventArgs levent`
- **Source**: [PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L305](/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L305)

#### `OnMouseDown`
```csharp
protected override void OnMouseDown(MouseEventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Raises the OnMouseDown event.
- **Is Extension Method**: No
- **Parameters**:
  - `MouseEventArgs e`
- **Source**: [PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L316](/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L316)

#### `OnMouseMove`
```csharp
protected override void OnMouseMove(MouseEventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Raises the OnMouseMove event.
- **Is Extension Method**: No
- **Parameters**:
  - `MouseEventArgs e`
- **Source**: [PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L332](/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L332)

#### `OnMouseUp`
```csharp
protected override void OnMouseUp(MouseEventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Raises the OnMouseUp event.
- **Is Extension Method**: No
- **Parameters**:
  - `MouseEventArgs e`
- **Source**: [PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L348](/PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L348)

### Events

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public event EventHandler ZoomChanged` | Raised when ZoomChanged occurs. | [`L52`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L52) |

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `public const double DefaultZoomMin` | `0.1` | Gets or sets the value of DefaultZoomMin. | [`L20`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L20) |
| `public const double DefaultZoomMax` | `5` | Gets or sets the value of DefaultZoomMax. | [`L24`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L24) |
| `public const double DefaultZoomFactor` | `1.2` | Gets or sets the value of DefaultZoomFactor. | [`L28`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L28) |
| `public  bool PanningEnabled` | `true` | If true, cursor will be a hand and the mouse can be used to pan
within the document.  If false, cursor will be an arrow and
mouse operations can be defined by consumers of the control. | [`L59`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L59) |

---

# PdfiumViewer.PasswordForm

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/PasswordForm.cs:L14](/PdfiumViewer/PdfiumViewer/PasswordForm.cs#L14)
- **Inheritance / Implements**: Form
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: PDF password input dialog form.

## Declaration

```csharp
public partial class PasswordForm
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PasswordForm()` | Initializes a new instance of the <see cref="PasswordForm"/> class. | [`L27`](PdfiumViewer/PdfiumViewer/PasswordForm.cs#L27) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public string Password` | Gets or sets the value of Password. | [`L19`](PdfiumViewer/PdfiumViewer/PasswordForm.cs#L19) |

---

# PdfiumViewer.PdfDocumentGdi

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfDocumentGdi.cs:L13](/PdfiumViewer/PdfiumViewer/PdfDocumentGdi.cs#L13)
- **Inheritance / Implements**: None
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: Provides functionality to render a PDF document.

## Declaration

```csharp
public  class PdfDocumentGdi
```

### Methods

#### `Load`
```csharp
public static IPdfDocument Load(IWin32Window owner, string path, string password = null)
```
- **Returns**: `IPdfDocument`
- **XML Summary**: Initializes a new instance of the PdfDocument class with the provided path.
- **Is Extension Method**: No
- **Parameters**:
  - `IWin32Window owner`
  - `string path`
  - `string password = null`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfDocumentGdi.cs:L23](/PdfiumViewer/PdfiumViewer/PdfDocumentGdi.cs#L23)

#### `Load`
```csharp
public static IPdfDocument Load(IWin32Window owner, byte[] buffer, int size = -1, string password = null)
```
- **Returns**: `IPdfDocument`
- **XML Summary**: Initializes a new instance of the PdfDocument class with the provided buffer.
- **Is Extension Method**: No
- **Parameters**:
  - `IWin32Window owner`
  - `byte[] buffer`
  - `int size = -1`
  - `string password = null`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfDocumentGdi.cs:L64](/PdfiumViewer/PdfiumViewer/PdfDocumentGdi.cs#L64)

#### `Load`
```csharp
public static IPdfDocument Load(IWin32Window owner, Stream stream, string password = null)
```
- **Returns**: `IPdfDocument`
- **XML Summary**: Initializes a new instance of the PdfDocument class with the provided Stream.
- **Is Extension Method**: No
- **Parameters**:
  - `IWin32Window owner`
  - `Stream stream`
  - `string password = null`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfDocumentGdi.cs:L112](/PdfiumViewer/PdfiumViewer/PdfDocumentGdi.cs#L112)

---

# PdfiumViewer.PdfMarker

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfMarker.cs:L15](/PdfiumViewer/PdfiumViewer/PdfMarker.cs#L15)
- **Inheritance / Implements**: IPdfMarker
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: PDF view marker base class.

## Declaration

```csharp
public  class PdfMarker
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfMarker(int page, RectangleF bounds, Color color)             : this(page, bounds, color, Color.Transparent, 0)` | Initializes a new instance of the <see cref="PdfMarker"/> class. | [`L44`](PdfiumViewer/PdfiumViewer/PdfMarker.cs#L44) |
| `public PdfMarker(int page, RectangleF bounds, Color color, Color borderColor, float borderWidth)` | Initializes a new instance of the <see cref="PdfMarker"/> class. | [`L57`](PdfiumViewer/PdfiumViewer/PdfMarker.cs#L57) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public int Page` | Gets or sets the currently displayed page index (zero-based). | [`L20`](PdfiumViewer/PdfiumViewer/PdfMarker.cs#L20) |
| `public RectangleF Bounds` | Gets or sets the geometric bounding rectangle. | [`L24`](PdfiumViewer/PdfiumViewer/PdfMarker.cs#L24) |
| `public Color Color` | Gets or sets the value of Color. | [`L28`](PdfiumViewer/PdfiumViewer/PdfMarker.cs#L28) |
| `public Color BorderColor` | Gets or sets the value of BorderColor. | [`L32`](PdfiumViewer/PdfiumViewer/PdfMarker.cs#L32) |
| `public float BorderWidth` | Gets or sets the value of BorderWidth. | [`L36`](PdfiumViewer/PdfiumViewer/PdfMarker.cs#L36) |

### Methods

#### `Draw`
```csharp
public void Draw(PdfRenderer renderer, Graphics graphics)
```
- **Returns**: `void`
- **XML Summary**: Performs the Draw operation.
- **Is Extension Method**: No
- **Parameters**:
  - `PdfRenderer renderer`
  - `Graphics graphics`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfMarker.cs:L71](/PdfiumViewer/PdfiumViewer/PdfMarker.cs#L71)

---

# PdfiumViewer.PdfMarkerCollection

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs:L13](/PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs#L13)
- **Inheritance / Implements**: Collection<IPdfMarker>
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: PDF view marker collection.

## Declaration

```csharp
public  class PdfMarkerCollection
```

### Methods

#### `ClearItems`
```csharp
protected override void ClearItems()
```
- **Returns**: `void`
- **XML Summary**: Clears Items.
- **Is Extension Method**: No
- **Source**: [PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs:L23](/PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs#L23)

#### `InsertItem`
```csharp
protected override void InsertItem(int index, IPdfMarker item)
```
- **Returns**: `void`
- **XML Summary**: Performs the InsertItem operation.
- **Is Extension Method**: No
- **Parameters**:
  - `int index`
  - `IPdfMarker item`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs:L35](/PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs#L35)

#### `RemoveItem`
```csharp
protected override void RemoveItem(int index)
```
- **Returns**: `void`
- **XML Summary**: Removes Item.
- **Is Extension Method**: No
- **Parameters**:
  - `int index`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs:L46](/PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs#L46)

#### `SetItem`
```csharp
protected override void SetItem(int index, IPdfMarker item)
```
- **Returns**: `void`
- **XML Summary**: Sets Item.
- **Is Extension Method**: No
- **Parameters**:
  - `int index`
  - `IPdfMarker item`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs:L58](/PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs#L58)

#### `OnCollectionChanged`
```csharp
protected virtual void OnCollectionChanged(EventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Raises the OnCollectionChanged event.
- **Is Extension Method**: No
- **Parameters**:
  - `EventArgs e`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs:L69](/PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs#L69)

### Events

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public event EventHandler CollectionChanged` | Raised when CollectionChanged occurs. | [`L18`](PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs#L18) |

---

# PdfiumViewer.PdfOperate

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer
- **Type**: `enum`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfOperate.cs:L11](/PdfiumViewer/PdfiumViewer/PdfOperate.cs#L11)
- **Inheritance / Implements**: None
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: PDF rendering and operation interaction callback delegate.

## Declaration

```csharp
public  enum PdfOperate
```

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `None = 0` | `0` | None / default state. | [`L16`](PdfiumViewer/PdfiumViewer/PdfOperate.cs#L16) |
| `Matching = 1` | `1` | Matching option. | [`L20`](PdfiumViewer/PdfiumViewer/PdfOperate.cs#L20) |
| `Shear = 2` | `2` | Shear option. | [`L24`](PdfiumViewer/PdfiumViewer/PdfOperate.cs#L24) |
| `Copy = 3` | `3` | Copy option. | [`L28`](PdfiumViewer/PdfiumViewer/PdfOperate.cs#L28) |
| `Edit = 4` | `4` | Edit option. | [`L32`](PdfiumViewer/PdfiumViewer/PdfOperate.cs#L32) |

---

# PdfiumViewer.PdfRenderer

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L21](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L21)
- **Inheritance / Implements**: PanningZoomingScrollControl
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: Control to render PDF documents.

## Declaration

```csharp
public  class PdfRenderer
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfRenderer()` | Initializes a new instance of the PdfRenderer class. | [`L823`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L823) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public string TextEditFontPath` | The full TrueType font path used to generate a new subset of fonts when editing text.
After setting, modifying the text will generate a new subset with "all edited text",
And replace the text object that may be missing words in the original PDF with a new font object.
At present, the subset only supports independent TTF (glyf/loca), not ttc/cff/cff2. | [`L133`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L133) |
| `public bool ReuseEmbeddedTextEditFonts` | Whether to allow reusing other fonts already embedded in the PDF that can cover the edited text.
A font with the same name as the original text object is preferred; note that other fonts may still change the glyph appearance. | [`L150`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L150) |
| `public IPdfDocument Document` | The associated PDF document. | [`L155`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L155) |
| `public PdfOperate PdfOperate` | Gets or sets the value of PdfOperate. | [`L160`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L160) |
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

### Methods

#### `PrepareForSave`
```csharp
public void PrepareForSave()
```
- **Returns**: `void`
- **XML Summary**: Commit an active text edit before saving the document.
- **Is Extension Method**: No
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L365](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L365)

#### `GetOuterBounds`
```csharp
public Rectangle GetOuterBounds(int page)
```
- **Returns**: `Rectangle`
- **XML Summary**: Get the outer bounds of the page.
- **Is Extension Method**: No
- **Parameters**:
  - `int page`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L681](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L681)

#### `GetBoundsOffset`
```csharp
public Rectangle GetBoundsOffset(int page)
```
- **Returns**: `Rectangle`
- **XML Summary**: Get the  BoundsOffset of the page.
- **Is Extension Method**: No
- **Parameters**:
  - `int page`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L694](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L694)

#### `GetBounds`
```csharp
public Rectangle GetBounds(int page)
```
- **Returns**: `Rectangle`
- **XML Summary**: Get the  Bounds of the page.
- **Is Extension Method**: No
- **Parameters**:
  - `int page`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L710](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L710)

#### `GetImage`
```csharp
public System.Drawing.Image GetImage(int page)
```
- **Returns**: `System.Drawing.Image`
- **XML Summary**: Get the image of the page.
- **Is Extension Method**: No
- **Parameters**:
  - `int page`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L724](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L724)

#### `PointToPdf`
```csharp
public PdfPagePoint PointToPdf(Point location)
```
- **Returns**: `PdfPagePoint`
- **XML Summary**: Converts client coordinates to PDF coordinates.
- **Is Extension Method**: No
- **Parameters**:
  - `Point location`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L845](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L845)

#### `PointToLogicalPdf`
```csharp
public PdfPagePoint PointToLogicalPdf(Point location)
```
- **Returns**: `PdfPagePoint`
- **XML Summary**: Converts client coordinates to PDF user space coordinates.
- **Is Extension Method**: No
- **Parameters**:
  - `Point location`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L887](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L887)

#### `PointFromPdf`
```csharp
public Point PointFromPdf(PdfPagePoint point)
```
- **Returns**: `Point`
- **XML Summary**: Converts a PDF point to a client point.
- **Is Extension Method**: No
- **Parameters**:
  - `PdfPagePoint point`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L897](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L897)

#### `BoundsToPdf`
```csharp
public PdfPageRectangle BoundsToPdf(Rectangle bounds)
```
- **Returns**: `PdfPageRectangle`
- **XML Summary**: Converts client bounds to PDF bounds.
- **Is Extension Method**: No
- **Parameters**:
  - `Rectangle bounds`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L922](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L922)

#### `BoundsToLogicalPdf`
```csharp
public PdfPageRectangle BoundsToLogicalPdf(Rectangle bounds)
```
- **Returns**: `PdfPageRectangle`
- **XML Summary**: Converts client bounds to normalized PDF user space bounds.
- **Is Extension Method**: No
- **Parameters**:
  - `Rectangle bounds`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L940](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L940)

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
- **Returns**: `Image`
- **XML Summary**: Renders PDF user space bounds without exposing render clip coordinate conversion to callers.
- **Is Extension Method**: No
- **Parameters**:
  - `int page`
  - `RectangleF bounds`
  - `int width`
  - `int height`
  - `int dpiX`
  - `int dpiY`
  - `DotPdfium.Models.PdfRenderFlags flags`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L977](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L977)

#### `BoundsFromPdf`
```csharp
public Rectangle BoundsFromPdf(PdfPageRectangle bounds)
```
- **Returns**: `Rectangle`
- **XML Summary**: Converts PDF bounds to client bounds.
- **Is Extension Method**: No
- **Parameters**:
  - `PdfPageRectangle bounds`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1003](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1003)

#### `OnLayout`
```csharp
protected override void OnLayout(LayoutEventArgs levent)
```
- **Returns**: `void`
- **XML Summary**: Raises the <see cref="E:System.Windows.Forms.Control.Layout"/> event.
- **Is Extension Method**: No
- **Parameters**:
  - `LayoutEventArgs levent`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1068](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1068)

#### `OnZoomChanged`
```csharp
protected override void OnZoomChanged(EventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Called when the zoom level changes.
- **Is Extension Method**: No
- **Parameters**:
  - `EventArgs e`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1079](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1079)

#### `OnKeyDown`
```csharp
protected override void OnKeyDown(KeyEventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Raises the OnKeyDown event.
- **Is Extension Method**: No
- **Parameters**:
  - `KeyEventArgs e`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1092](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1092)

#### `DeSelectAll`
```csharp
public void DeSelectAll()
```
- **Returns**: `void`
- **XML Summary**: Cancels the current text selection.
- **Is Extension Method**: No
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1124](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1124)

#### `SelectAll`
```csharp
public void SelectAll()
```
- **Returns**: `void`
- **XML Summary**: Selects all text or content.
- **Is Extension Method**: No
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1135](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1135)

#### `CopySelection`
```csharp
public void CopySelection()
```
- **Returns**: `void`
- **XML Summary**: Copies the currently selected text to the clipboard.
- **Is Extension Method**: No
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1153](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1153)

#### `RemoveObject`
```csharp
public void RemoveObject()
```
- **Returns**: `void`
- **XML Summary**: Removes Object.
- **Is Extension Method**: No
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1166](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1166)

#### `Load`
```csharp
public void Load(IPdfDocument document)
```
- **Returns**: `void`
- **XML Summary**: Load a <see cref="IPdfDocument"/> into the control.
- **Is Extension Method**: No
- **Parameters**:
  - `IPdfDocument document`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1196](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1196)

#### `OnPaint`
```csharp
protected override void OnPaint(PaintEventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Raises the <see cref="E:System.Windows.Forms.Control.Paint"/> event.
- **Is Extension Method**: No
- **Parameters**:
  - `PaintEventArgs e`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1404](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1404)

#### `GetDocumentBounds`
```csharp
protected override Rectangle GetDocumentBounds()
```
- **Returns**: `Rectangle`
- **XML Summary**: Gets the document bounds.
- **Is Extension Method**: No
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1528](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1528)

#### `OnSetCursor`
```csharp
protected override void OnSetCursor(SetCursorEventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Called whent he cursor changes.
- **Is Extension Method**: No
- **Parameters**:
  - `SetCursorEventArgs e`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1568](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1568)

#### `OnMouseDown`
```csharp
protected override void OnMouseDown(MouseEventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Raises the <see cref="E:System.Windows.Forms.Control.MouseDown" /> event.
- **Is Extension Method**: No
- **Parameters**:
  - `MouseEventArgs e`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1658](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1658)

#### `OnMouseUp`
```csharp
protected override void OnMouseUp(MouseEventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Raises the <see cref="E:System.Windows.Forms.Control.MouseUp" /> event.
- **Is Extension Method**: No
- **Parameters**:
  - `MouseEventArgs e`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1689](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1689)

#### `OnMouseMove`
```csharp
protected override void OnMouseMove(MouseEventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Raises the OnMouseMove event.
- **Is Extension Method**: No
- **Parameters**:
  - `MouseEventArgs e`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1718](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1718)

#### `OnMouseDoubleClick`
```csharp
protected override void OnMouseDoubleClick(MouseEventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Raises the OnMouseDoubleClick event.
- **Is Extension Method**: No
- **Parameters**:
  - `MouseEventArgs e`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L1747](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L1747)

#### `OnLinkClick`
```csharp
protected virtual void OnLinkClick(LinkClickEventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Called when a link is clicked.
- **Is Extension Method**: No
- **Parameters**:
  - `LinkClickEventArgs e`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L2688](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L2688)

#### `RotateLeft`
```csharp
public void RotateLeft()
```
- **Returns**: `void`
- **XML Summary**: Rotate the PDF document left.
- **Is Extension Method**: No
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L2698](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L2698)

#### `RotateRight`
```csharp
public void RotateRight()
```
- **Returns**: `void`
- **XML Summary**: Rotate the PDF document right.
- **Is Extension Method**: No
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L2706](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L2706)

#### `SetZoom`
```csharp
protected override void SetZoom(double zoom, Point? focus)
```
- **Returns**: `void`
- **XML Summary**: Called when the zoom level changes.
- **Is Extension Method**: No
- **Parameters**:
  - `double zoom`
  - `Point? focus`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L2741](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L2741)

#### `ScrollIntoView`
```csharp
public void ScrollIntoView(PdfPageRectangle bounds)
```
- **Returns**: `void`
- **XML Summary**: Scroll the PDF bounds into view.
- **Is Extension Method**: No
- **Parameters**:
  - `PdfPageRectangle bounds`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L2926](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L2926)

#### `ScrollIntoView`
```csharp
public void ScrollIntoView(Rectangle rectangle)
```
- **Returns**: `void`
- **XML Summary**: Scroll the client rectangle into view.
- **Is Extension Method**: No
- **Parameters**:
  - `Rectangle rectangle`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L2935](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L2935)

#### `Dispose`
```csharp
protected override void Dispose(bool disposing)
```
- **Returns**: `void`
- **XML Summary**: Releases the unmanaged resources used by the <see cref="T:System.Windows.Forms.Control"/> and its child controls and optionally releases the managed resources.
- **Is Extension Method**: No
- **Parameters**:
  - `bool disposing`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L3008](/PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L3008)

### Events

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public event DeleBoundedText BoundedTextHandler` | Raised when BoundedTextHandler occurs. | [`L37`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L37) |
| `public event DelePdfPoint PdfPointhandler` | Raised when PdfPointhandler occurs. | [`L47`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L47) |
| `public event DeleBoundedCut BoundedCutHandler` | Raised when BoundedCutHandler occurs. | [`L58`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L58) |
| `public event LinkClickEventHandler LinkClick` | Occurs when a link in the pdf document is clicked. | [`L2682`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L2682) |

---

# PdfiumViewer.PdfSearchManager

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfSearchManager.cs:L13](/PdfiumViewer/PdfiumViewer/PdfSearchManager.cs#L13)
- **Inheritance / Implements**: None
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: Helper class for searching through PDF documents.

## Declaration

```csharp
public  class PdfSearchManager
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfSearchManager(PdfRenderer renderer)` | Creates a new instance of the search manager. | [`L86`](PdfiumViewer/PdfiumViewer/PdfSearchManager.cs#L86) |

### Properties / Indexers

| Declaration | XML Summary | Source |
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

### Methods

#### `Search`
```csharp
public bool Search(string text)
```
- **Returns**: `bool`
- **XML Summary**: Searches for the specified text.
- **Is Extension Method**: No
- **Parameters**:
  - `string text`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfSearchManager.cs:L103](/PdfiumViewer/PdfiumViewer/PdfSearchManager.cs#L103)

#### `FindNext`
```csharp
public bool FindNext(bool forward)
```
- **Returns**: `bool`
- **XML Summary**: Find the next matched term.
- **Is Extension Method**: No
- **Parameters**:
  - `bool forward`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfSearchManager.cs:L150](/PdfiumViewer/PdfiumViewer/PdfSearchManager.cs#L150)

#### `Reset`
```csharp
public void Reset()
```
- **Returns**: `void`
- **XML Summary**: Resets the search manager.
- **Is Extension Method**: No
- **Source**: [PdfiumViewer/PdfiumViewer/PdfSearchManager.cs:L212](/PdfiumViewer/PdfiumViewer/PdfSearchManager.cs#L212)

---

# PdfiumViewer.PdfViewer

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfViewer.cs:L16](/PdfiumViewer/PdfiumViewer/PdfViewer.cs#L16)
- **Inheritance / Implements**: UserControl
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: Control to host PDF documents with support for printing.

## Declaration

```csharp
public partial class PdfViewer
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfViewer()` | Initializes a new instance of the PdfViewer class. | [`L149`](PdfiumViewer/PdfiumViewer/PdfViewer.cs#L149) |

### Properties / Indexers

| Declaration | XML Summary | Source |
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

### Methods

#### `SetLogs`
```csharp
public void SetLogs(Action<string> action)
```
- **Returns**: `void`
- **XML Summary**: Sets Logs.
- **Is Extension Method**: No
- **Parameters**:
  - `Action<string> action`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfViewer.cs:L25](/PdfiumViewer/PdfiumViewer/PdfViewer.cs#L25)

#### `OnLinkClick`
```csharp
protected virtual void OnLinkClick(LinkClickEventArgs e)
```
- **Returns**: `void`
- **XML Summary**: Called when a link is clicked.
- **Is Extension Method**: No
- **Parameters**:
  - `LinkClickEventArgs e`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfViewer.cs:L123](/PdfiumViewer/PdfiumViewer/PdfViewer.cs#L123)

#### `Close`
```csharp
public void Close()
```
- **Returns**: `void`
- **XML Summary**: Performs the Close operation.
- **Is Extension Method**: No
- **Source**: [PdfiumViewer/PdfiumViewer/PdfViewer.cs:L165](/PdfiumViewer/PdfiumViewer/PdfViewer.cs#L165)

### Events

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public event LinkClickEventHandler LinkClick` | Occurs when a link in the pdf document is clicked. | [`L117`](PdfiumViewer/PdfiumViewer/PdfViewer.cs#L117) |

---

# PdfiumViewer.RECT

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer
- **Type**: `struct`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/RECT.cs:L9](/PdfiumViewer/PdfiumViewer/RECT.cs#L9)
- **Inheritance / Implements**: None
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: Win32 rectangle region structure.
- **Attributes**: `StructLayout(LayoutKind.Sequential)`

## Declaration

```csharp
public  struct RECT
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public RECT(Rectangle r)` | Initializes a new instance of the <see cref="RECT"/> class. | [`L33`](PdfiumViewer/PdfiumViewer/RECT.cs#L33) |

### Methods

#### `ToRectangle`
```csharp
public Rectangle ToRectangle()
```
- **Returns**: `Rectangle`
- **XML Summary**: Performs the ToRectangle operation.
- **Is Extension Method**: No
- **Source**: [PdfiumViewer/PdfiumViewer/RECT.cs:L45](/PdfiumViewer/PdfiumViewer/RECT.cs#L45)

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `public  int left` | `-` | Gets or sets the value of left. | [`L15`](PdfiumViewer/PdfiumViewer/RECT.cs#L15) |
| `public  int top` | `-` | Gets or sets the value of top. | [`L19`](PdfiumViewer/PdfiumViewer/RECT.cs#L19) |
| `public  int right` | `-` | Gets or sets the value of right. | [`L23`](PdfiumViewer/PdfiumViewer/RECT.cs#L23) |
| `public  int bottom` | `-` | Gets or sets the value of bottom. | [`L27`](PdfiumViewer/PdfiumViewer/RECT.cs#L27) |

---

# PdfiumViewer.ResourceHelper

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/ResourceHelper.cs:L13](/PdfiumViewer/PdfiumViewer/ResourceHelper.cs#L13)
- **Inheritance / Implements**: None
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: Assembly embedded resource loading helper class.

## Declaration

```csharp
public static class ResourceHelper
```

### Methods

#### `LoadImage1`
```csharp
public static Bitmap LoadImage1(string resourceName)
```
- **Returns**: `Bitmap`
- **XML Summary**: Loads Image1.
- **Is Extension Method**: No
- **Parameters**:
  - `string resourceName`
- **Source**: [PdfiumViewer/PdfiumViewer/ResourceHelper.cs:L20](/PdfiumViewer/PdfiumViewer/ResourceHelper.cs#L20)

#### `LoadImage`
```csharp
public static Bitmap LoadImage(string resourceName)
```
- **Returns**: `Bitmap`
- **XML Summary**: Loads Image.
- **Is Extension Method**: No
- **Parameters**:
  - `string resourceName`
- **Source**: [PdfiumViewer/PdfiumViewer/ResourceHelper.cs:L40](/PdfiumViewer/PdfiumViewer/ResourceHelper.cs#L40)

---

# PdfiumViewer.ScrollAction

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer
- **Type**: `enum`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/ScrollAction.cs:L12](/PdfiumViewer/PdfiumViewer/ScrollAction.cs#L12)
- **Inheritance / Implements**: None
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: View scroll action enum.

## Declaration

```csharp
public  enum ScrollAction
```

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `LineUp = 0` | `0` | LineUp option. | [`L17`](PdfiumViewer/PdfiumViewer/ScrollAction.cs#L17) |
| `LineDown = 1` | `1` | LineDown option. | [`L21`](PdfiumViewer/PdfiumViewer/ScrollAction.cs#L21) |
| `PageUp = 2` | `2` | PageUp option. | [`L25`](PdfiumViewer/PdfiumViewer/ScrollAction.cs#L25) |
| `PageDown = 3` | `3` | PageDown option. | [`L29`](PdfiumViewer/PdfiumViewer/ScrollAction.cs#L29) |
| `Home = 4` | `4` | Home option. | [`L33`](PdfiumViewer/PdfiumViewer/ScrollAction.cs#L33) |
| `End = 5` | `5` | End option. | [`L37`](PdfiumViewer/PdfiumViewer/ScrollAction.cs#L37) |

---

# PdfiumViewer.ScrollInfo

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/SCROLLINFO.cs:L8](/PdfiumViewer/PdfiumViewer/SCROLLINFO.cs#L8)
- **Inheritance / Implements**: None
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: Win32 scroll bar information structure.
- **Attributes**: `StructLayout(LayoutKind.Sequential)`

## Declaration

```csharp
public  class ScrollInfo
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public ScrollInfo()` | Initializes a new instance of the <see cref="ScrollInfo"/> class. | [`L43`](PdfiumViewer/PdfiumViewer/SCROLLINFO.cs#L43) |
| `public ScrollInfo(int mask, int min, int max, int page, int pos)` | Initializes a new instance of the <see cref="ScrollInfo"/> class. | [`L55`](PdfiumViewer/PdfiumViewer/SCROLLINFO.cs#L55) |

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `public  int cbSize` | `Marshal.SizeOf(typeof(ScrollInfo))` | Gets or sets the value of cbSize. | [`L14`](PdfiumViewer/PdfiumViewer/SCROLLINFO.cs#L14) |
| `public  int fMask` | `-` | Gets or sets the value of fMask. | [`L18`](PdfiumViewer/PdfiumViewer/SCROLLINFO.cs#L18) |
| `public  int nMin` | `-` | Gets or sets the value of nMin. | [`L22`](PdfiumViewer/PdfiumViewer/SCROLLINFO.cs#L22) |
| `public  int nMax` | `-` | Gets or sets the value of nMax. | [`L26`](PdfiumViewer/PdfiumViewer/SCROLLINFO.cs#L26) |
| `public  int nPage` | `-` | Gets or sets the value of nPage. | [`L30`](PdfiumViewer/PdfiumViewer/SCROLLINFO.cs#L30) |
| `public  int nPos` | `-` | Gets or sets the value of nPos. | [`L34`](PdfiumViewer/PdfiumViewer/SCROLLINFO.cs#L34) |
| `public  int nTrackPos` | `-` | Gets or sets the value of nTrackPos. | [`L38`](PdfiumViewer/PdfiumViewer/SCROLLINFO.cs#L38) |

---

# PdfiumViewer.SetCursorEventArgs

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs:L14](/PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs#L14)
- **Inheritance / Implements**: EventArgs
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: Event arguments for setting the mouse cursor.

## Declaration

```csharp
public  class SetCursorEventArgs
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public SetCursorEventArgs(Point location, HitTest hitTest)` | Initializes a new instance of the <see cref="SetCursorEventArgs"/> class. | [`L36`](PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs#L36) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public Point Location` | Gets or sets the value of Location. | [`L19`](PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs#L19) |
| `public HitTest HitTest` | Gets or sets the value of HitTest. | [`L24`](PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs#L24) |
| `public Cursor Cursor` | Gets or sets the value of Cursor. | [`L29`](PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs#L29) |

---

# PdfiumViewer.SetCursorEventHandler

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer
- **Type**: `delegate`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs:L48](/PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs#L48)
- **Inheritance / Implements**: None
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: Event handler delegate for setting the mouse cursor.

## Declaration

```csharp
public  delegate SetCursorEventHandler
```

### Methods

#### `SetCursorEventHandler`
```csharp
public delegate void SetCursorEventHandler(object sender, SetCursorEventArgs e);
```
- **Returns**: `void`
- **XML Summary**: Event handler delegate for setting the mouse cursor.
- **Is Extension Method**: No
- **Parameters**:
  - `object sender`
  - `SetCursorEventArgs e`
- **Source**: [PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs:L48](/PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs#L48)

---

# PdfiumViewer.WinFormsPdfViewerCursorMode

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer
- **Type**: `enum`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs:L10](/PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L10)
- **Inheritance / Implements**: None
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: WinForms PDF viewer cursor mode enum.

## Declaration

```csharp
public  enum WinFormsPdfViewerCursorMode
```

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `None = 0` | `0` | None / default state. | [`L15`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L15) |
| `Pan = 1` | `1` | Pan/drag mode. | [`L19`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L19) |
| `TextSelection = 2` | `2` | TextSelection option. | [`L23`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L23) |
| `Cross = 3` | `3` | Cross option. | [`L27`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L27) |
| `Move = 4` | `4` | Move option. | [`L31`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L31) |
| `LeftTop = 5` | `5` | LeftTop option. | [`L35`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L35) |
| `Top = 6` | `6` | Top option. | [`L39`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L39) |
| `RightTop = 7` | `7` | RightTop option. | [`L43`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L43) |
| `Right = 8` | `8` | Right option. | [`L47`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L47) |
| `RightBottom = 9` | `9` | RightBottom option. | [`L51`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L51) |
| `Bottom = 10` | `10` | Bottom option. | [`L55`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L55) |
| `LeftBottom = 11` | `11` | LeftBottom option. | [`L59`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L59) |
| `Left = 12` | `12` | Left option. | [`L63`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L63) |
| `Rotation = 13` | `13` | Rotation option. | [`L67`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L67) |

---

# PdfiumViewer.WinFormsPdfViewerZoomMode

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer
- **Type**: `enum`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/PdfViewerZoomMode.cs:L8](/PdfiumViewer/PdfiumViewer/PdfViewerZoomMode.cs#L8)
- **Inheritance / Implements**: None
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: WinForms PDF viewer zoom mode enum.

## Declaration

```csharp
public  enum WinFormsPdfViewerZoomMode
```

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `None = 0` | `0` | None / default state. | [`L13`](PdfiumViewer/PdfiumViewer/PdfViewerZoomMode.cs#L13) |
| `FitHeight = 1` | `1` | Fit height. | [`L17`](PdfiumViewer/PdfiumViewer/PdfViewerZoomMode.cs#L17) |
| `FitWidth = 2` | `2` | Fit width. | [`L21`](PdfiumViewer/PdfiumViewer/PdfViewerZoomMode.cs#L21) |
| `FitBest = 3` | `3` | FitBest option. | [`L25`](PdfiumViewer/PdfiumViewer/PdfViewerZoomMode.cs#L25) |

---

# PdfiumViewer.UControl.DeleChangeTextFont

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer.UControl
- **Type**: `delegate`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs:L22](/PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs#L22)
- **Inheritance / Implements**: None
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: Callback delegate for changing the text font.

## Declaration

```csharp
public  delegate DeleChangeTextFont
```

### Methods

#### `DeleChangeTextFont`
```csharp
public delegate void DeleChangeTextFont(Color color, float size);
```
- **Returns**: `void`
- **XML Summary**: Callback delegate for changing the text font.
- **Is Extension Method**: No
- **Parameters**:
  - `Color color`
  - `float size`
- **Source**: [PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs:L22](/PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs#L22)

---

# PdfiumViewer.UControl.DeleModifyTextFont

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer.UControl
- **Type**: `delegate`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs:L36](/PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L36)
- **Inheritance / Implements**: None
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: Callback delegate for modifying the text font.

## Declaration

```csharp
public  delegate DeleModifyTextFont
```

### Methods

#### `DeleModifyTextFont`
```csharp
public delegate void DeleModifyTextFont(Color color, float size, TextBoxOperate operate);
```
- **Returns**: `void`
- **XML Summary**: Callback delegate for modifying the text font.
- **Is Extension Method**: No
- **Parameters**:
  - `Color color`
  - `float size`
  - `TextBoxOperate operate`
- **Source**: [PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs:L36](/PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L36)

---

# PdfiumViewer.UControl.PositionEnum

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer.UControl
- **Type**: `enum`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs:L243](/PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L243)
- **Inheritance / Implements**: None
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: Text control block position anchor enum.
- **Attributes**: `Flags`

## Declaration

```csharp
public  enum PositionEnum
```

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `None = 0x00000000` | `0x00000000` | None / default state. | [`L249`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L249) |
| `Left = 0x00000001` | `0x00000001` | Left option. | [`L253`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L253) |
| `Top = 0x00000010` | `0x00000010` | Top option. | [`L257`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L257) |
| `Right = 0x00000100` | `0x00000100` | Right option. | [`L261`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L261) |
| `Bottom = 0x00001000` | `0x00001000` | Bottom option. | [`L265`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L265) |
| `All = 0x00001111` | `0x00001111` | All option. | [`L269`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L269) |

---

# PdfiumViewer.UControl.TextBoxOperate

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer.UControl
- **Type**: `enum`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs:L12](/PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L12)
- **Inheritance / Implements**: None
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: Text edit control operation type enum.

## Declaration

```csharp
public  enum TextBoxOperate
```

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `Enter = 0` | `0` | Enter option. | [`L17`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L17) |
| `ChangeText = 1` | `1` | ChangeText option. | [`L21`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L21) |

---

# PdfiumViewer.UControl.TextEditor

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer.UControl
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs:L27](/PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L27)
- **Inheritance / Implements**: TextBox
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: PDF text editing and drawing control.
- **Attributes**: `ToolboxItem(true)`

## Declaration

```csharp
public  class TextEditor
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public TextEditor()` | Initializes a new instance of the <see cref="TextEditor"/> class. | [`L128`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L128) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `[Description("The border color")]         public Color BorderColor` | Gets or sets the value of BorderColor. | [`L55`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L55) |
| `[Description("The border width")]         public int BorderWidth` | Gets or sets the value of BorderWidth. | [`L70`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L70) |
| `public PositionEnum BorderPositionStyle` | Gets or sets the value of BorderPositionStyle. | [`L85`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L85) |
| `public int Page` | Gets or sets the currently displayed page index (zero-based). | [`L97`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L97) |
| `public string OrgText` | Gets or sets the value of OrgText. | [`L101`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L101) |
| `public IPdfPageObject PageObject` | Gets or sets the value of PageObject. | [`L106`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L106) |
| `public float FontSize` | Gets or sets the value of FontSize. | [`L111`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L111) |
| `public Color FontColor` | Gets or sets the value of FontColor. | [`L116`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L116) |
| `public RectangleF ObjBounds` | Gets or sets the value of ObjBounds. | [`L120`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L120) |
| `public bool EnterCommits` | Whether Enter commits. When true in multiline editing, Enter only inserts a newline and Ctrl+Enter must be used to commit. | [`L123`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L123) |

### Methods

#### `ProcessCmdKey`
```csharp
protected override bool ProcessCmdKey(ref Message msg, Keys keyData)
```
- **Returns**: `bool`
- **XML Summary**: Intercepts key presses via <see cref="ProcessCmdKey"/>:
1. Unlike OnKeyUp, it can intercept the key before it bubbles up;
2. It can check ImeMode to determine whether an IME composition is in progress, avoiding a false commit when an Enter confirms a CJK candidate.
- **Is Extension Method**: No
- **Parameters**:
  - `ref Message msg`
  - `Keys keyData`
- **Source**: [PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs:L138](/PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L138)

#### `WndProc`
```csharp
protected override void WndProc(ref Message m)
```
- **Returns**: `void`
- **XML Summary**: Performs the WndProc operation.
- **Is Extension Method**: No
- **Parameters**:
  - `ref Message m`
- **Source**: [PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs:L199](/PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L199)

#### `Dispose`
```csharp
protected override void Dispose(bool disposing)
```
- **Returns**: `void`
- **XML Summary**: Releases the managed and unmanaged resources held by the current instance.
- **Is Extension Method**: No
- **Parameters**:
  - `bool disposing`
- **Source**: [PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs:L233](/PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L233)

### Events

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public event EventHandler CommitRequested` | Raised when the user confirms and commits (Enter while not in an IME composition state). | [`L43`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L43) |
| `public event EventHandler CancelRequested` | Raised when the user cancels editing (Escape). | [`L46`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L46) |

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `public  DeleModifyTextFont ModifyTextFontHandler` | `-` | Gets or sets the value of ModifyTextFontHandler. | [`L40`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L40) |

---

# PdfiumViewer.UControl.TextEditTool

- **Assembly**: PdfiumViewer
- **Namespace**: PdfiumViewer.UControl
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs:L15](/PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs#L15)
- **Inheritance / Implements**: Form
- **Platform**: windows
- **Target Frameworks**: net40, net45, net5.0-windows, net8.0-windows
- **XML Summary**: PDF text edit toolbar component.

## Declaration

```csharp
public partial class TextEditTool
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public TextEditTool()` | Initializes a new instance of the <see cref="TextEditTool"/> class. | [`L30`](PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs#L30) |

### Methods

#### `SetData`
```csharp
public void SetData(Color color, float size)
```
- **Returns**: `void`
- **XML Summary**: Sets Data.
- **Is Extension Method**: No
- **Parameters**:
  - `Color color`
  - `float size`
- **Source**: [PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs:L39](/PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs#L39)

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `public  DeleChangeTextFont ChangeTextFontHandle` | `-` | Gets or sets the value of ChangeTextFontHandle. | [`L26`](PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs#L26) |

