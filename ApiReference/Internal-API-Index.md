# 内部实现 API 索引 (Internal API Index)

> [!IMPORTANT]
> 本文档罗列的声明属于 `internal`、`private protected` 或 `private` 内部实现 API，不属于稳定的公共 API 契约，外部调用方请勿直接依赖。

## 程序集：AvaloniaPdfiumViewer

### `AvaloniaPdfiumViewer.RelayCommand`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`Avalonia/AvaloniaPdfiumViewer/PdfViewerCommands.cs:L5`](Avalonia/AvaloniaPdfiumViewer/PdfViewerCommands.cs#L5)

```csharp
internal sealed class RelayCommand
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private readonly Action _execute` | `private` | L7 |
| `field` | `private readonly Func<bool>? _canExecute` | `private` | L8 |
| `constructor` | `public RelayCommand(Action execute, Func<bool>? canExecute = null)` | `public` | L10 |
| `method` | `public bool CanExecute(object? parameter)` | `public` | L16 |
| `method` | `public void Execute(object? parameter)` | `public` | L18 |
| `event` | `public event EventHandler? CanExecuteChanged` | `public` | L20 |
| `method` | `public void RaiseCanExecuteChanged()` | `public` | L22 |

### `AvaloniaPdfiumViewer.TextSelectionState`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`Avalonia/AvaloniaPdfiumViewer/TextSelectionState.cs:L7`](Avalonia/AvaloniaPdfiumViewer/TextSelectionState.cs#L7)

```csharp
internal sealed class TextSelectionState
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `property` | `public int StartPage` | `public` | L9 |
| `property` | `public int StartIndex` | `public` | L10 |
| `property` | `public int EndPage` | `public` | L11 |
| `property` | `public int EndIndex` | `public` | L12 |
| `method` | `public TextSelectionState? GetNormalized()` | `public` | L19 |

## 程序集：DotPdfium.Core

### `DotPdfium.PdfDocumentOperations`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/PdfDocumentOperations.cs:L14`](src/DotPdfium.Core/PdfDocumentOperations.cs#L14)

```csharp
internal  class PdfDocumentOperations
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `property` | `public static IPdfDocumentOperations Default` | `public` | L19 |
| `method` | `public IPdfDocument Merge(IEnumerable<IPdfDocument> documents)` | `public` | L22 |
| `method` | `public IPdfDocument Merge(params IPdfDocument[] documents)` | `public` | L73 |
| `method` | `public IPdfDocument ExtractPages(IPdfDocument sourceDocument, IEnumerable<int> pageIndices)` | `public` | L79 |
| `method` | `public IPdfDocument ExtractPages(IPdfDocument sourceDocument, params int[] pageIndices)` | `public` | L123 |
| `method` | `public IList<IPdfDocument> Split(IPdfDocument sourceDocument, int pagesPerDocument = 1)` | `public` | L129 |
| `method` | `private static PdfDocument EnsurePdfDocument(IPdfDocument doc, string paramName)` | `private` | L171 |

### `DotPdfium.PdfiumDocumentFactory`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/PdfiumDocumentFactory.cs:L9`](src/DotPdfium.Core/PdfiumDocumentFactory.cs#L9)

```csharp
internal sealed class PdfiumDocumentFactory
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `public IPdfDocument Open(string path, PdfOpenOptions options = null)` | `public` | L11 |
| `method` | `public IPdfDocument Open(string path, string password)` | `public` | L16 |
| `method` | `public IPdfDocument Open(Stream stream, PdfOpenOptions options = null)` | `public` | L21 |
| `method` | `public IPdfDocument Open(Stream stream, string password, bool leaveOpen = false)` | `public` | L26 |
| `method` | `public IPdfDocument Open(byte[] buffer, PdfOpenOptions options = null)` | `public` | L31 |
| `method` | `public IPdfDocument Open(byte[] buffer, string password)` | `public` | L36 |
| `method` | `public IPdfDocument CreateNew()` | `public` | L53 |
| `method` | `public IPdfDocument CreateEmpty()` | `public` | L58 |

### `DotPdfium.PdfSupport`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/PdfSupport.cs:L6`](src/DotPdfium.Core/PdfSupport.cs#L6)

```csharp
internal static class PdfSupport
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `public static PdfDocument GetPage(this PdfDocument src_doc, params int[] srcPageIndices)` | `public` | L14 |
| `method` | `public static void MergePage(this PdfDocument dest_doc, params PdfDocument[] src_docs)` | `public` | L30 |
| `method` | `public static void ImportPage(this PdfDocument dest_doc, PdfDocument src_doc, int index)` | `public` | L56 |

### `DotPdfium.StreamManager`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/StreamManager.cs:L7`](src/DotPdfium.Core/StreamManager.cs#L7)

```csharp
internal static class StreamManager
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private static readonly object _syncRoot` | `private` | L9 |
| `field` | `private static int _nextId` | `private` | L10 |
| `field` | `private static readonly Dictionary<int, Stream> _files` | `private` | L11 |
| `method` | `public static int Register(Stream stream)` | `public` | L13 |
| `method` | `public static void Unregister(int id, bool disposeStream = true)` | `public` | L26 |
| `method` | `public static Stream Get(int id)` | `public` | L39 |

### `DotPdfium.Annotations.PdfAnnotationCollection`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Annotations/PdfAnnotationCollection.cs:L16`](src/DotPdfium.Core/Annotations/PdfAnnotationCollection.cs#L16)

```csharp
internal  class PdfAnnotationCollection
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private readonly PdfPage _page` | `private` | L18 |
| `field` | `private readonly List<PdfAnnotation> _cachedAnnotations` | `private` | L19 |
| `field` | `private  bool _disposed` | `private` | L20 |
| `constructor` | `internal PdfAnnotationCollection(PdfPage page)` | `internal` | L22 |
| `property` | `public int Count` | `public` | L30 |
| `indexer` | `public IPdfAnnotation this[int index]` | `public` | L43 |
| `method` | `public IPdfAnnotation Add(PdfAnnotationType subtype, PdfRectangle bounds)` | `public` | L64 |
| `method` | `public bool Delete(int index)` | `public` | L81 |
| `method` | `public IEnumerator<IPdfAnnotation> GetEnumerator()` | `public` | L93 |
| `method` | `IEnumerator IEnumerable.GetEnumerator()` | `private` | L102 |
| `method` | `private void ThrowIfDisposed()` | `private` | L104 |
| `method` | `public void Dispose()` | `public` | L111 |

### `DotPdfium.Attachments.PdfAttachmentCollection`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Attachments/PdfAttachmentCollection.cs:L15`](src/DotPdfium.Core/Attachments/PdfAttachmentCollection.cs#L15)

```csharp
internal  class PdfAttachmentCollection
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private readonly PdfDocument _doc` | `private` | L17 |
| `constructor` | `internal PdfAttachmentCollection(PdfDocument doc)` | `internal` | L19 |
| `property` | `public int Count` | `public` | L27 |
| `indexer` | `public IPdfAttachment this[int index]` | `public` | L40 |
| `method` | `public IPdfAttachment Add(string name, byte[] data)` | `public` | L59 |
| `method` | `public bool Delete(int index)` | `public` | L80 |
| `method` | `public IEnumerator<IPdfAttachment> GetEnumerator()` | `public` | L92 |
| `method` | `IEnumerator IEnumerable.GetEnumerator()` | `private` | L101 |

### `DotPdfium.Bookmarks.PdfDocumentBookmarks`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Bookmarks/PdfDocumentBookmarks.cs:L14`](src/DotPdfium.Core/Bookmarks/PdfDocumentBookmarks.cs#L14)

```csharp
internal  class PdfDocumentBookmarks
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private readonly PdfDocument _document` | `private` | L16 |
| `field` | `private  PdfBookmarkCollection _bookmarks` | `private` | L17 |
| `constructor` | `internal PdfDocumentBookmarks(PdfDocument document)` | `internal` | L19 |
| `property` | `public PdfBookmarkCollection Bookmarks` | `public` | L27 |
| `method` | `public PdfBookmark BookmarkGetNextSibling(PdfBookmark bookmark)` | `public` | L45 |
| `method` | `public PdfBookmark BookmarkGetFirstChild(PdfBookmark bookmark)` | `public` | L58 |
| `method` | `public PdfBookmark BookmarkFind(string title)` | `public` | L74 |
| `method` | `public PdfDest BookmarkGetDest(PdfBookmark bookmark)` | `public` | L84 |
| `method` | `public PdfDest LinkGetDest(PdfLink link)` | `public` | L94 |
| `method` | `public int DestGetDestPageIndex(PdfDest dest)` | `public` | L104 |
| `method` | `internal void Clear()` | `internal` | L112 |
| `method` | `private static void ClearBookMark(PdfBookmarkCollection bookmarks)` | `private` | L122 |

### `DotPdfium.Editor.PdfDocumentEditor`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Editor/PdfDocumentEditor.cs:L13`](src/DotPdfium.Core/Editor/PdfDocumentEditor.cs#L13)

```csharp
internal sealed class PdfDocumentEditor
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private readonly PdfDocument _document` | `private` | L15 |
| `constructor` | `public PdfDocumentEditor(PdfDocument document)` | `public` | L17 |
| `method` | `public IPdfPage InsertBlankPage(int index, double width, double height)` | `public` | L23 |
| `method` | `public IPdfPage AppendBlankPage(double width, double height)` | `public` | L37 |
| `method` | `public IPdfPage AddPage(double width, double height)` | `public` | L43 |
| `method` | `public void DeletePage(int index)` | `public` | L49 |
| `method` | `public void MovePage(int sourceIndex, int destinationIndex)` | `public` | L58 |
| `method` | `public void RotatePage(int index, PdfRotation rotation)` | `public` | L67 |
| `method` | `public void ImportPages(IPdfDocument sourceDocument, IEnumerable<int> sourcePageIndices = null, int destinationIndex = -1)` | `public` | L76 |
| `method` | `public IPdfDocument ImportNPagesToOne(float outputWidth, float outputHeight, int numPagesOnXAxis = 2, int numPagesOnYAxis = 1)` | `public` | L99 |

### `DotPdfium.Editor.PdfPageEditor`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Editor/PdfPageEditor.cs:L14`](src/DotPdfium.Core/Editor/PdfPageEditor.cs#L14)

```csharp
internal sealed class PdfPageEditor
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private readonly PdfPage _page` | `private` | L16 |
| `constructor` | `public PdfPageEditor(PdfPage page)` | `public` | L18 |
| `method` | `public void AddText(string text, float posX, float posY, float fontSize, PdfColor fillColor, string fontName = "Helvetica")` | `public` | L24 |
| `method` | `public void AddImage(string imagePath, float posX, float posY, float width, float height)` | `public` | L41 |
| `method` | `public void AddImage(Stream imageStream, float posX, float posY, float width, float height)` | `public` | L55 |
| `method` | `public void AddImage(byte[] imageData, float posX, float posY, float width, float height)` | `public` | L70 |
| `method` | `public IPdfPageObject CreateTextObject(IPdfFont font, double fontSize)` | `public` | L84 |
| `method` | `public IPdfPageObject CreateTextObject(string fontName, double fontSize)` | `public` | L97 |
| `method` | `public bool InsertObject(IPdfPageObject obj)` | `public` | L107 |
| `method` | `public bool InsertObject(IPdfPageObject obj, int index)` | `public` | L120 |
| `method` | `public bool RemoveObject(IPdfPageObject obj)` | `public` | L133 |
| `method` | `public bool GenerateContent()` | `public` | L146 |
| `method` | `public void RefreshTextPage()` | `public` | L153 |
| `method` | `public void Flatten(bool forPrinting = false)` | `public` | L160 |
| `method` | `public void SetRotation(PdfRotation rotation)` | `public` | L173 |

### `DotPdfium.Extensions.BigEndian`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L925`](src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L925)

```csharp
internal static class BigEndian
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `public static ushort ReadUInt16(byte[] data, int offset)` | `public` | L927 |
| `method` | `public static short ReadInt16(byte[] data, int offset)` | `public` | L932 |
| `method` | `public static uint ReadUInt32(byte[] data, int offset)` | `public` | L937 |
| `method` | `public static void WriteUInt16(byte[] data, int offset, ushort value)` | `public` | L945 |
| `method` | `public static void WriteUInt32(byte[] data, int offset, uint value)` | `public` | L951 |

### `DotPdfium.Extensions.CmapBuilder`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L766`](src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L766)

```csharp
internal static class CmapBuilder
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `public static byte[] Build(             Dictionary<int, ushort> unicodeToOldGlyph,             Dictionary<ushort, ushort> oldToNew         )` | `public` | L768 |
| `method` | `private static byte[] BuildFormat4(CmapPair[] pairs)` | `private` | L807 |
| `method` | `private static byte[] BuildFormat12(CmapPair[] pairs)` | `private` | L856 |
| `method` | `private static void WriteU16(MemoryStream s, ushort v)` | `private` | L891 |
| `method` | `private static void WriteU32(MemoryStream s, uint v)` | `private` | L897 |
| `method` | `private static int HighestPowerOfTwo(int value)` | `private` | L905 |
| `method` | `private static int Log2(int value)` | `private` | L913 |

### `DotPdfium.Extensions.CmapGroup12`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L752`](src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L752)

```csharp
internal readonly struct CmapGroup12
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `public readonly uint Start` | `public` | L754 |
| `field` | `public readonly uint End` | `public` | L755 |
| `field` | `public readonly uint StartGlyph` | `public` | L756 |
| `constructor` | `public CmapGroup12(uint start, uint end, uint startGlyph)` | `public` | L758 |

### `DotPdfium.Extensions.CmapPair`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L708`](src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L708)

```csharp
internal readonly struct CmapPair
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `public readonly int CodePoint` | `public` | L710 |
| `field` | `public readonly ushort GlyphId` | `public` | L711 |
| `constructor` | `public CmapPair(int codePoint, ushort glyphId)` | `public` | L713 |
| `method` | `public bool Equals(CmapPair other)` | `public` | L719 |
| `method` | `public override bool Equals(object obj)` | `public` | L724 |
| `method` | `public override int GetHashCode()` | `public` | L729 |

### `DotPdfium.Extensions.CmapSegment4`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L738`](src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L738)

```csharp
internal readonly struct CmapSegment4
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `public readonly ushort Start` | `public` | L740 |
| `field` | `public readonly ushort End` | `public` | L741 |
| `field` | `public readonly short Delta` | `public` | L742 |
| `constructor` | `public CmapSegment4(ushort start, ushort end, short delta)` | `public` | L744 |

### `DotPdfium.Extensions.ColorExtension`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Extensions/ColorExtension.cs:L5`](src/DotPdfium.Core/Extensions/ColorExtension.cs#L5)

```csharp
internal static class ColorExtension
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `public static int ToArgb(this PdfColor color)` | `public` | L7 |

### `DotPdfium.Extensions.Extensions`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Extensions/Extensions.cs:L8`](src/DotPdfium.Core/Extensions/Extensions.cs#L8)

```csharp
internal static class Extensions
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `internal static FpdfRenderFlags ToFpdfRenderFlags(this PdfRenderFlags flags)` | `internal` | L10 |
| `method` | `internal static T ToEnum<T>(this int obj)` | `internal` | L17 |
| `method` | `internal static T ToEnum<T>(this uint obj)` | `internal` | L22 |
| `method` | `internal static int ToInt<T>(this T enumValue)             where T : Enum` | `internal` | L27 |
| `method` | `internal static uint ToUint<T>(this T enumValue)             where T : Enum` | `internal` | L33 |

### `DotPdfium.Extensions.FSRectFExtension`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Extensions/FSRectFExtension.cs:L6`](src/DotPdfium.Core/Extensions/FSRectFExtension.cs#L6)

```csharp
internal static class FSRectFExtension
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `public static PdfRectangle ToPdfRectangle(this FSRectF rect)` | `public` | L8 |
| `method` | `public static FSRectF ToFSRectF(this PdfRectangle rect)` | `public` | L13 |
| `method` | `public static PdfPoint ToPdfPoint(this FSPointF point)` | `public` | L18 |
| `method` | `public static FSPointF ToFSPointF(this PdfPoint point)` | `public` | L23 |
| `method` | `public static PdfSize ToPdfSize(this FSSizeF size)` | `public` | L28 |
| `method` | `public static FSSizeF ToFSSizeF(this PdfSize size)` | `public` | L33 |

### `DotPdfium.Extensions.PdfDocumentExtension`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Extensions/PdfDocumentExtension.cs:L9`](src/DotPdfium.Core/Extensions/PdfDocumentExtension.cs#L9)

```csharp
internal static class PdfDocumentExtension
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `public static PdfFont FindFontSupportingText(             this PdfDocument document,             string text,             string preferredFontName = null         )` | `public` | L15 |
| `method` | `public static bool SupportsText(this PdfFont font, string text)` | `public` | L43 |
| `method` | `private static string NormalizeSubsetFontName(string fontName)` | `private` | L70 |
| `method` | `public static void LoadFont(             this PdfDocument document,             string fontPath,             bool isSubSet,             string words,             PdfFontTypes fontTypes = PdfFontTypes.TrueType,             bool isVerification = false         )` | `public` | L87 |

### `DotPdfium.Extensions.SfntFont`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L160`](src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L160)

```csharp
internal sealed class SfntFont
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private static readonly byte[] EmptyBytes` | `private` | L162 |
| `field` | `private readonly byte[] _raw` | `private` | L163 |
| `field` | `private readonly uint _sfntVersion` | `private` | L164 |
| `field` | `private readonly Dictionary<string, TableRecord> _tables` | `private` | L165 |
| `constructor` | `private SfntFont(byte[] raw, uint sfntVersion, Dictionary<string, TableRecord> tables)` | `private` | L167 |
| `method` | `public static SfntFont Parse(byte[] raw)` | `public` | L174 |
| `method` | `public Dictionary<int, ushort> ReadBestCmap()` | `public` | L220 |
| `method` | `public void AddCompositeClosure(HashSet<ushort> glyphIds)` | `public` | L276 |
| `method` | `public byte[] BuildSubset(             ushort[] oldGlyphIds,             Dictionary<ushort, ushort> oldToNew,             Dictionary<int, ushort> unicodeToOldGlyph         )` | `public` | L311 |
| `method` | `private Dictionary<string, byte[]> CopyTables()` | `private` | L367 |
| `method` | `private uint[] ReadLoca()` | `private` | L378 |
| `method` | `private byte[] BuildHmtx(ushort[] oldGlyphIds, out ushort numberOfHMetrics)` | `private` | L393 |
| `method` | `private static byte[] BuildLoca(List<uint> loca, bool longFormat)` | `private` | L425 |
| `method` | `private static byte[] BuildPost3()` | `private` | L438 |
| `method` | `private static byte[] PatchHead(byte[] head, bool longLoca)` | `private` | L447 |
| `method` | `private static byte[] PatchMaxp(byte[] maxp, ushort glyphCount)` | `private` | L456 |
| `method` | `private static byte[] PatchHhea(byte[] hhea, ushort hMetrics)` | `private` | L463 |
| `method` | `private static void RewriteCompositeGlyphIds(             byte[] glyph,             Dictionary<ushort, ushort> oldToNew         )` | `private` | L470 |
| `method` | `private byte[] Assemble(Dictionary<string, byte[]> tables)` | `private` | L489 |
| `method` | `private void ReadCmap4(uint off, Dictionary<int, ushort> result)` | `private` | L532 |
| `method` | `private void ReadCmap12(uint off, Dictionary<int, ushort> result)` | `private` | L576 |
| `method` | `private byte[] Slice(uint offset, uint length)` | `private` | L596 |
| `method` | `private ushort ReadU16(uint off)` | `private` | L603 |
| `method` | `private short ReadI16(uint off)` | `private` | L608 |
| `method` | `private uint ReadU32(uint off)` | `private` | L613 |
| `method` | `private static uint CompositeComponentSize(ushort flags)` | `private` | L618 |
| `method` | `private static void WriteU16(MemoryStream s, ushort v)` | `private` | L631 |
| `method` | `private static void WriteI16(MemoryStream s, short v)` | `private` | L637 |
| `method` | `private static void WriteU32(MemoryStream s, uint v)` | `private` | L642 |
| `method` | `private static void PadTo4(MemoryStream s)` | `private` | L650 |
| `method` | `private static uint Checksum(byte[] data)` | `private` | L656 |
| `method` | `private static int HighestPowerOfTwo(int value)` | `private` | L672 |
| `method` | `private static int Log2(int value)` | `private` | L680 |

### `DotPdfium.Extensions.TableRecord`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L692`](src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L692)

```csharp
internal sealed class TableRecord
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `public readonly string Tag` | `public` | L694 |
| `field` | `public readonly uint Checksum` | `public` | L695 |
| `field` | `public readonly uint Offset` | `public` | L696 |
| `field` | `public readonly uint Length` | `public` | L697 |
| `constructor` | `public TableRecord(string tag, uint checksum, uint offset, uint length)` | `public` | L699 |

### `DotPdfium.Fonts.PdfFontResolver`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Fonts/PdfFontResolver.cs:L13`](src/DotPdfium.Core/Fonts/PdfFontResolver.cs#L13)

```csharp
internal sealed class PdfFontResolver
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private readonly ReaderWriterLockSlim _lock` | `private` | L15 |
| `field` | `private readonly Dictionary<string, PdfSystemFont> _fonts` | `private` | L16 |
| `field` | `private readonly Dictionary<string, PdfSystemFont> _fontsByPath` | `private` | L20 |
| `field` | `private readonly List<PdfSystemFont> _items` | `private` | L28 |
| `field` | `private  bool _defaultWasSet` | `private` | L29 |
| `property` | `public PdfSystemFont DefaultFont` | `public` | L31 |
| `method` | `public static PdfFontResolver CreateDefault(Action<string, Exception> onError = null)` | `public` | L34 |
| `property` | `public PdfSystemFont[] Fonts` | `public` | L41 |
| `method` | `public PdfSystemFont RegisterSubstitutionFont(string fontPath, params string[] aliases)` | `public` | L70 |
| `method` | `public int RegisterDirectory(             string directory,             bool recursive = true,             Action<string, Exception> onError = null         )` | `public` | L146 |
| `method` | `public int RegisterSystemFonts(Action<string, Exception> onError = null)` | `public` | L181 |
| `method` | `public PdfSystemFont FindFont(string name, string familyName = null)` | `public` | L206 |
| `method` | `public void SetMapping(string alias, PdfSystemFont font)` | `public` | L222 |
| `method` | `public void SetDefaultFont(PdfSystemFont font)` | `public` | L239 |
| `method` | `private void SelectPreferredDefault()` | `private` | L255 |
| `method` | `private bool TryFind(string name, out PdfSystemFont font)` | `private` | L287 |
| `method` | `private void AddName(string name, PdfSystemFont font, bool overwrite)` | `private` | L299 |
| `method` | `private static string NormalizeName(string value)` | `private` | L308 |
| `method` | `private static void AddDirectory(ISet<string> directories, string path)` | `private` | L311 |
| `method` | `private static string First(Dictionary<int, string> names, int id)` | `private` | L317 |
| `method` | `private static Dictionary<int, string> ReadNames(byte[] data)` | `private` | L323 |

### `DotPdfium.Fonts.PdfSystemFont`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Fonts/PdfSystemFont.cs:L9`](src/DotPdfium.Core/Fonts/PdfSystemFont.cs#L9)

```csharp
internal sealed class PdfSystemFont
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  byte[] _data` | `private` | L11 |
| `field` | `private readonly object _dataSync` | `private` | L12 |
| `constructor` | `internal PdfSystemFont(string path, string familyName, string faceName, string styleName)` | `internal` | L14 |
| `property` | `public string FilePath` | `public` | L22 |
| `property` | `public string FamilyName` | `public` | L23 |
| `property` | `public string FaceName` | `public` | L24 |
| `property` | `public string StyleName` | `public` | L25 |
| `property` | `public PdfCharacterSetTypes CharacterSet` | `public` | L26 |
| `method` | `internal byte[] GetData()` | `internal` | L29 |
| `method` | `internal byte[] GetTable(uint tag)` | `internal` | L41 |
| `method` | `internal static ushort ReadUInt16(byte[] data, int offset)` | `internal` | L68 |
| `method` | `internal static uint ReadUInt32(byte[] data, int offset)` | `internal` | L71 |

### `DotPdfium.Fonts.PdfSystemFontInfo`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Fonts/PdfSystemFontInfo.cs:L15`](src/DotPdfium.Core/Fonts/PdfSystemFontInfo.cs#L15)

```csharp
internal sealed class PdfSystemFontInfo
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private static readonly object InstallSync` | `private` | L17 |
| `field` | `private static PdfSystemFontInfo _installedProvider` | `private` | L18 |
| `field` | `private readonly PdfFontResolver _environment` | `private` | L19 |
| `field` | `private readonly FpdfSysfontinfo _callbacks` | `private` | L20 |
| `field` | `private  IntPtr _nativeInfo` | `private` | L21 |
| `field` | `private  bool _installed` | `private` | L22 |
| `constructor` | `public PdfSystemFontInfo(PdfFontResolver environment)` | `public` | L24 |
| `property` | `public PdfFontResolver Environment` | `public` | L41 |
| `property` | `public bool IsInstalled` | `public` | L42 |
| `method` | `public void Install()` | `public` | L44 |
| `method` | `private void EnumFonts(IntPtr _, IntPtr mapper)` | `private` | L56 |
| `method` | `private IntPtr MapFont(             IntPtr _,             int weight,             int italic,             int charset,             int pitchFamily,             IntPtr face,             IntPtr exact         )` | `private` | L69 |
| `method` | `private IntPtr GetFont(IntPtr _, IntPtr face)` | `private` | L92 |
| `method` | `private static IntPtr CreateHandle(PdfSystemFont font)` | `private` | L106 |
| `method` | `private static PdfSystemFont FontFromHandle(IntPtr handle)` | `private` | L111 |
| `method` | `private UIntPtr GetFontData(             IntPtr _,             IntPtr handle,             uint table,             IntPtr buffer,             UIntPtr bufferSize         )` | `private` | L125 |
| `method` | `private UIntPtr GetFaceName(IntPtr _, IntPtr handle, IntPtr buffer, UIntPtr bufferSize)` | `private` | L150 |
| `method` | `private int GetFontCharset(IntPtr _, IntPtr handle)` | `private` | L169 |
| `method` | `private static void DeleteFont(IntPtr _, IntPtr handle)` | `private` | L175 |
| `method` | `public void Dispose()` | `public` | L188 |
| `method` | `private void ThrowIfDisposed()` | `private` | L207 |

### `DotPdfium.Forms.PdfForm`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Forms/PdfForm.cs:L14`](src/DotPdfium.Core/Forms/PdfForm.cs#L14)

```csharp
internal  class PdfForm
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private readonly PdfDocument _doc` | `private` | L16 |
| `constructor` | `internal PdfForm(PdfDocument doc)` | `internal` | L18 |
| `property` | `public int FieldCount` | `public` | L24 |
| `property` | `public IEnumerable<IPdfFormField> Fields` | `public` | L39 |
| `method` | `public IEnumerable<IPdfFormField> GetFieldsOnPage(int pageIndex)` | `public` | L55 |
| `method` | `public IPdfFormField FindField(string name)` | `public` | L82 |
| `method` | `public void ClearFocus()` | `public` | L96 |

### `DotPdfium.Forms.PdfFormField`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Forms/PdfFormField.cs:L13`](src/DotPdfium.Core/Forms/PdfFormField.cs#L13)

```csharp
internal  class PdfFormField
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private readonly PdfPage _page` | `private` | L15 |
| `field` | `private readonly PdfAnnotation _annot` | `private` | L16 |
| `field` | `private readonly PdfFormHandle _formHandle` | `private` | L17 |
| `constructor` | `internal PdfFormField(PdfPage page, PdfAnnotation annot, PdfFormHandle formHandle)` | `internal` | L19 |
| `property` | `public string Name` | `public` | L27 |
| `property` | `public string AlternateName` | `public` | L30 |
| `property` | `public PdfFormFieldType FieldType` | `public` | L33 |
| `property` | `public string Value` | `public` | L36 |
| `property` | `public PdfRectangle Bounds` | `public` | L62 |
| `property` | `public bool IsReadOnly` | `public` | L65 |
| `property` | `public bool IsRequired` | `public` | L75 |
| `property` | `public bool IsChecked` | `public` | L85 |
| `property` | `public int PageIndex` | `public` | L88 |
| `property` | `public IEnumerable<string> Options` | `public` | L91 |
| `method` | `public void SetChecked(bool isChecked)` | `public` | L107 |
| `method` | `public void SetSelectedIndex(int index)` | `public` | L127 |

### `DotPdfium.Internal.ArrayShim`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Internal/Net40Polyfills.cs:L95`](src/DotPdfium.Core/Internal/Net40Polyfills.cs#L95)

```csharp
internal static class ArrayShim
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[System.Runtime.CompilerServices.MethodImpl(System.Runtime.CompilerServices.MethodImplOptions.AggressiveInlining)]         public static T[] Empty<T>()` | `public` | L97 |

### `DotPdfium.Internal.CollectionExtensions`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Internal/Net40Polyfills.cs:L68`](src/DotPdfium.Core/Internal/Net40Polyfills.cs#L68)

```csharp
internal static class CollectionExtensions
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[System.Runtime.CompilerServices.MethodImpl(System.Runtime.CompilerServices.MethodImplOptions.AggressiveInlining)]         public static System.Collections.Generic.IReadOnlyList<T> AsReadOnlyList<T>(this System.Collections.Generic.IList<T> list)` | `public` | L70 |
| `method` | `[System.Runtime.CompilerServices.MethodImpl(System.Runtime.CompilerServices.MethodImplOptions.AggressiveInlining)]         public static System.Collections.Generic.IReadOnlyList<T> AsReadOnlyList<T>(this T[] array)` | `public` | L76 |

### `DotPdfium.Internal.IPdfiumDocumentInternal`
- **可见性**：`internal` | **Kind**：`interface` | **源码**：[`src/DotPdfium.Core/Internal/IPdfiumInternal.cs:L20`](src/DotPdfium.Core/Internal/IPdfiumInternal.cs#L20)

```csharp
internal  interface IPdfiumDocumentInternal
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `property` | `FpdfDocumentT DocumentHandle` | `private` | L22 |
| `property` | `IntPtr FormHandlePtr` | `private` | L23 |
| `method` | `void DrawForm(IntPtr bitmapHandle, IPdfPage page, int startX, int startY, int sizeX, int sizeY, PdfRotation rotation, PdfRenderFlags flags)` | `private` | L24 |

### `DotPdfium.Internal.IPdfiumPageInternal`
- **可见性**：`internal` | **Kind**：`interface` | **源码**：[`src/DotPdfium.Core/Internal/IPdfiumInternal.cs:L9`](src/DotPdfium.Core/Internal/IPdfiumInternal.cs#L9)

```csharp
internal  interface IPdfiumPageInternal
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `property` | `FpdfPageT PageHandle` | `private` | L11 |
| `property` | `IPdfiumDocumentInternal DocumentInternal` | `private` | L12 |
| `property` | `PdfPage AsPdfPage` | `private` | L13 |
| `method` | `void RenderToHdc(IntPtr hdc, int startX, int startY, int sizeX, int sizeY, PdfRotation rotation, PdfRenderFlags flags)` | `private` | L14 |
| `method` | `void RenderToBitmapHandle(IntPtr bitmapHandle, int startX, int startY, int sizeX, int sizeY, PdfRotation rotation, PdfRenderFlags flags)` | `private` | L15 |
| `method` | `void DrawFormToBitmapHandle(IntPtr bitmapHandle, int startX, int startY, int sizeX, int sizeY, PdfRotation rotation, PdfRenderFlags flags)` | `private` | L16 |
| `method` | `byte[] GetDecodedThumbnailData()` | `private` | L17 |

### `DotPdfium.IO.PdfDocumentIO`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/IO/PdfDocumentIO.cs:L13`](src/DotPdfium.Core/IO/PdfDocumentIO.cs#L13)

```csharp
internal  class PdfDocumentIO
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private readonly PdfDocument _document` | `private` | L15 |
| `constructor` | `internal PdfDocumentIO(PdfDocument document)` | `internal` | L17 |
| `method` | `public static PdfDocument MergePage(params string[] files)` | `public` | L27 |
| `method` | `public bool ImportPagesByIndex(PdfDocument src_doc, int[] page_indices, int index = 0)` | `public` | L51 |
| `method` | `public bool ImportPages(PdfDocument src_doc, string pagerange, int index)` | `public` | L65 |
| `method` | `public PdfDocument ImportNPagesToOne(             float output_width,             float output_height,             int num_pages_on_x_axis = 2,             int num_pages_on_y_axis = 1         )` | `public` | L79 |
| `method` | `public PdfXobject NewXObjectFromPage(PdfDocument src_doc, int src_page_index)` | `public` | L106 |
| `method` | `public bool CopyViewerPreferences(PdfDocument src_doc)` | `public` | L120 |

### `DotPdfium.Metadata.PdfDocumentMetadata`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Metadata/PdfDocumentMetadata.cs:L18`](src/DotPdfium.Core/Metadata/PdfDocumentMetadata.cs#L18)

```csharp
internal  class PdfDocumentMetadata
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private readonly PdfDocument _document` | `private` | L20 |
| `field` | `private static readonly Regex PdfDateRegex` | `private` | L24 |
| `constructor` | `internal PdfDocumentMetadata(PdfDocument document)` | `internal` | L29 |
| `property` | `public string Title` | `public` | L34 |
| `property` | `public string Author` | `public` | L35 |
| `property` | `public string Subject` | `public` | L36 |
| `property` | `public string Keywords` | `public` | L37 |
| `property` | `public string Creator` | `public` | L38 |
| `property` | `public string Producer` | `public` | L39 |
| `property` | `public DateTime? CreationDate` | `public` | L40 |
| `property` | `public DateTime? ModificationDate` | `public` | L41 |
| `property` | `public string FileVersion` | `public` | L42 |
| `property` | `public int FileVersionNumber` | `public` | L43 |
| `property` | `public string Language` | `public` | L44 |
| `method` | `public string GetCustom(string key)` | `public` | L45 |
| `method` | `public Information GetInformation()` | `public` | L51 |
| `method` | `public string GetMetaText(string tag)` | `public` | L75 |
| `method` | `public int GetFileVersion()` | `public` | L84 |
| `method` | `public string GetFileVersionString()` | `public` | L95 |
| `method` | `public string GetFileIdentifier(PdfFileidType idType)` | `public` | L105 |
| `method` | `public byte[] GetFileIdentifierBytes(PdfFileidType idType)` | `public` | L116 |
| `method` | `public string GetPageLabel(int pageIndex)` | `public` | L126 |
| `method` | `private DateTime? GetMetaTextAsDate(string tag)` | `private` | L135 |

### `DotPdfium.Native.AutoPinner`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Native/AutoPinner.cs:L6`](src/DotPdfium.Core/Native/AutoPinner.cs#L6)

```csharp
internal  class AutoPinner
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  GCHandle _pinnedArray` | `private` | L8 |
| `constructor` | `public AutoPinner(Object obj)` | `public` | L10 |
| `operator` | `public static implicit operator IntPtr(AutoPinner ap)` | `public` | L15 |
| `method` | `public void Dispose()` | `public` | L20 |

### `DotPdfium.Native.IHandle<T>`
- **可见性**：`internal` | **Kind**：`interface` | **源码**：[`src/DotPdfium.Core/Native/IHandle.cs:L3`](src/DotPdfium.Core/Native/IHandle.cs#L3)

```csharp
internal  interface IHandle<T>
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `property` | `bool IsNull` | `private` | L5 |
| `method` | `T SetToNull()` | `private` | L7 |

### `DotPdfium.Native.NativeWrapper<T>`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Native/NativeWrapper.cs:L6`](src/DotPdfium.Core/Native/NativeWrapper.cs#L6)

```csharp
internal abstract class NativeWrapper<T>
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `internal  bool _disposed` | `internal` | L9 |
| `field` | `private  T _handle` | `private` | L10 |
| `property` | `internal T Handle` | `internal` | L15 |
| `property` | `internal bool HasValidHandle` | `internal` | L24 |
| `property` | `public bool IsDisposed` | `public` | L30 |
| `constructor` | `protected NativeWrapper(T handle)` | `protected` | L32 |
| `constructor` | `protected NativeWrapper()` | `protected` | L37 |
| `method` | `protected void SetHandle(T handle)` | `protected` | L39 |
| `method` | `protected virtual void Dispose(bool disposing)` | `protected` | L49 |
| `method` | `public void Close()` | `public` | L67 |
| `method` | `public void Dispose()` | `public` | L72 |

### `DotPdfium.Native.PdfLibrary`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Native/PdfLibrary.cs:L6`](src/DotPdfium.Core/Native/PdfLibrary.cs#L6)

```csharp
internal  class PdfLibrary
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private static readonly object _syncRoot` | `private` | L8 |
| `field` | `private static PdfLibrary _library` | `private` | L9 |
| `method` | `public static void EnsureLoaded()` | `public` | L11 |
| `field` | `private  bool _disposed` | `private` | L19 |
| `constructor` | `private PdfLibrary()` | `private` | L21 |
| `method` | `public void Dispose()` | `public` | L31 |
| `method` | `private void Dispose(bool disposing)` | `private` | L38 |

### `DotPdfium.Native.Constant.Constants`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Native/Constant/Constants.cs:L3`](src/DotPdfium.Core/Native/Constant/Constants.cs#L3)

```csharp
internal static class Constants
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `public const int SW_ERASE` | `public` | L6 |
| `field` | `public const int SW_SMOOTHSCROLL` | `public` | L7 |
| `field` | `public const int WS_VSCROLL` | `public` | L8 |
| `field` | `public const int WS_HSCROLL` | `public` | L9 |
| `field` | `public const int WM_MOUSEWHEEL` | `public` | L10 |
| `field` | `public const int SB_HORZ` | `public` | L11 |
| `field` | `public const int SB_VERT` | `public` | L12 |
| `field` | `public const int SW_INVALIDATE` | `public` | L13 |
| `field` | `public const int SW_SCROLLCHILDREN` | `public` | L14 |
| `field` | `public const int SB_LINEUP` | `public` | L15 |
| `field` | `public const int SB_LINELEFT` | `public` | L16 |
| `field` | `public const int SB_LINEDOWN` | `public` | L17 |
| `field` | `public const int SB_LINERIGHT` | `public` | L18 |
| `field` | `public const int SB_PAGEUP` | `public` | L19 |
| `field` | `public const int SB_PAGELEFT` | `public` | L20 |
| `field` | `public const int SB_PAGEDOWN` | `public` | L21 |
| `field` | `public const int SB_PAGERIGHT` | `public` | L22 |
| `field` | `public const int SB_THUMBPOSITION` | `public` | L23 |
| `field` | `public const int SB_THUMBTRACK` | `public` | L24 |
| `field` | `public const int SB_TOP` | `public` | L25 |
| `field` | `public const int SB_LEFT` | `public` | L26 |
| `field` | `public const int SB_BOTTOM` | `public` | L27 |
| `field` | `public const int SB_RIGHT` | `public` | L28 |
| `field` | `public const int SB_ENDSCROLL` | `public` | L29 |
| `field` | `public const int WM_HSCROLL` | `public` | L30 |
| `field` | `public const int WM_VSCROLL` | `public` | L31 |
| `field` | `public const int WM_SETCURSOR` | `public` | L32 |
| `field` | `public const int SIF_TRACKPOS` | `public` | L33 |
| `field` | `public const int SIF_RANGE` | `public` | L34 |
| `field` | `public const int SIF_POS` | `public` | L35 |
| `field` | `public const int SIF_PAGE` | `public` | L36 |
| `field` | `public const int SIF_ALL` | `public` | L37 |
| `field` | `public const int LOGPIXELSX` | `public` | L38 |
| `field` | `public const int LOGPIXELSY` | `public` | L39 |
| `field` | `public const int GM_ADVANCED` | `public` | L40 |
| `field` | `public const int MWT_LEFTMULTIPLY` | `public` | L41 |

### `DotPdfium.Native.Enums.BlendMode`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Native/Enums/BlendMode.cs:L3`](src/DotPdfium.Core/Native/Enums/BlendMode.cs#L3)

```csharp
internal  class BlendMode
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `public const string Color` | `public` | L8 |
| `field` | `public const string ColorBurn` | `public` | L9 |
| `field` | `public const string ColorDodge` | `public` | L10 |
| `field` | `public const string Darken` | `public` | L11 |
| `field` | `public const string Difference` | `public` | L12 |
| `field` | `public const string Exclusion` | `public` | L13 |
| `field` | `public const string HardLight` | `public` | L14 |
| `field` | `public const string Hue` | `public` | L15 |
| `field` | `public const string Lighten` | `public` | L16 |
| `field` | `public const string Luminosity` | `public` | L17 |
| `field` | `public const string Multiply` | `public` | L18 |
| `field` | `public const string Normal` | `public` | L19 |
| `field` | `public const string Overlay` | `public` | L20 |
| `field` | `public const string Saturation` | `public` | L21 |
| `field` | `public const string Screen` | `public` | L22 |
| `field` | `public const string SoftLight` | `public` | L23 |

### `DotPdfium.Native.Enums.FileMapAccess`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/FileMapAccess.cs:L5`](src/DotPdfium.Core/Native/Enums/FileMapAccess.cs#L5)

```csharp
internal  enum FileMapAccess
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `FileMapCopy = 0x0001` | `internal` | L8 |
| `enum-member` | `FileMapWrite = 0x0002` | `internal` | L9 |
| `enum-member` | `FileMapRead = 0x0004` | `internal` | L10 |
| `enum-member` | `FileMapAllAccess = 0x001f` | `internal` | L11 |
| `enum-member` | `FileMapExecute = 0x0020` | `internal` | L12 |

### `DotPdfium.Native.Enums.FileSystemFeature`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/FileSystemFeature.cs:L5`](src/DotPdfium.Core/Native/Enums/FileSystemFeature.cs#L5)

```csharp
internal  enum FileSystemFeature
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `None = 0U` | `internal` | L8 |
| `enum-member` | `CasePreservedNames = 2U` | `internal` | L13 |
| `enum-member` | `CaseSensitiveSearch = 1U` | `internal` | L18 |
| `enum-member` | `DaxVolume = 536870912U` | `internal` | L23 |
| `enum-member` | `FileCompression = 16U` | `internal` | L28 |
| `enum-member` | `NamedStreams = 262144U` | `internal` | L33 |
| `enum-member` | `PersistentACLS = 8U` | `internal` | L38 |
| `enum-member` | `ReadOnlyVolume = 524288U` | `internal` | L43 |
| `enum-member` | `SequentialWriteOnce = 1048576U` | `internal` | L48 |
| `enum-member` | `SupportsEncryption = 131072U` | `internal` | L53 |
| `enum-member` | `SupportsExtendedAttributes = 8388608U` | `internal` | L60 |
| `enum-member` | `SupportsHardLinks = 4194304U` | `internal` | L65 |
| `enum-member` | `SupportsObjectIDs = 65536U` | `internal` | L70 |
| `enum-member` | `SupportsOpenByFileId = 16777216U` | `internal` | L75 |
| `enum-member` | `SupportsReparsePoints = 128U` | `internal` | L80 |
| `enum-member` | `SupportsSparseFiles = 64U` | `internal` | L85 |
| `enum-member` | `SupportsTransactions = 2097152U` | `internal` | L90 |
| `enum-member` | `SupportsUsnJournal = 33554432U` | `internal` | L96 |
| `enum-member` | `UnicodeOnDisk = 4U` | `internal` | L101 |
| `enum-member` | `VolumeIsCompressed = 32768U` | `internal` | L106 |
| `enum-member` | `VolumeQuotas = 32U` | `internal` | L111 |

### `DotPdfium.Native.Enums.PdfActionTypes`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfActionTypes.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfActionTypes.cs#L3)

```csharp
internal  enum PdfActionTypes
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `UnSupported = 0` | `internal` | L6 |
| `enum-member` | `GoTo = 1` | `internal` | L9 |
| `enum-member` | `ReMoteGoTo = 2` | `internal` | L12 |
| `enum-member` | `URI = 3` | `internal` | L15 |
| `enum-member` | `Launch = 4` | `internal` | L18 |
| `enum-member` | `EmbeddedGoTo = 5` | `internal` | L21 |

### `DotPdfium.Native.Enums.PdfAnnotationKeys`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfAnnotationKeys.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfAnnotationKeys.cs#L3)

```csharp
internal  class PdfAnnotationKeys
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `public const string kAuthorKey` | `public` | L5 |
| `field` | `public const string kType` | `public` | L9 |
| `field` | `public const string kSubtype` | `public` | L10 |
| `field` | `public const string kRect` | `public` | L11 |
| `field` | `public const string kContents` | `public` | L12 |
| `field` | `public const string kP` | `public` | L13 |
| `field` | `public const string kNM` | `public` | L14 |
| `field` | `public const string kM` | `public` | L15 |
| `field` | `public const string kF` | `public` | L16 |
| `field` | `public const string kAP` | `public` | L17 |
| `field` | `public const string kAS` | `public` | L18 |
| `field` | `public const string kBorder` | `public` | L19 |
| `field` | `public const string kC` | `public` | L20 |
| `field` | `public const string kStructParent` | `public` | L21 |
| `field` | `public const string kOC` | `public` | L22 |
| `field` | `public const string kVertices` | `public` | L25 |
| `field` | `public const string kInkList` | `public` | L28 |
| `field` | `public const string kL` | `public` | L31 |

### `DotPdfium.Native.Enums.PdfAnnotColorType`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfAnnotColorType.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfAnnotColorType.cs#L3)

```csharp
internal  enum PdfAnnotColorType
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `Color = 0` | `internal` | L5 |
| `enum-member` | `InteriorColor = 1` | `internal` | L6 |

### `DotPdfium.Native.Enums.PdfAnnotSubtypes`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfAnnotSubtypes.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfAnnotSubtypes.cs#L3)

```csharp
internal  enum PdfAnnotSubtypes
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `UnKnown = 0` | `internal` | L6 |
| `enum-member` | `Text = 1` | `internal` | L9 |
| `enum-member` | `Link = 2` | `internal` | L12 |
| `enum-member` | `FreeText = 3` | `internal` | L15 |
| `enum-member` | `Line = 4` | `internal` | L18 |
| `enum-member` | `Square = 5` | `internal` | L21 |
| `enum-member` | `Circle = 6` | `internal` | L24 |
| `enum-member` | `Polygon = 7` | `internal` | L27 |
| `enum-member` | `Plyline = 8` | `internal` | L30 |
| `enum-member` | `Highlight = 9` | `internal` | L33 |
| `enum-member` | `Underline = 10` | `internal` | L36 |
| `enum-member` | `Squiggle = 11` | `internal` | L39 |
| `enum-member` | `Strikeout = 12` | `internal` | L42 |
| `enum-member` | `Stamp = 13` | `internal` | L45 |
| `enum-member` | `Caret = 14` | `internal` | L48 |
| `enum-member` | `Ink = 15` | `internal` | L51 |
| `enum-member` | `Popup = 16` | `internal` | L54 |
| `enum-member` | `FileAttachment = 17` | `internal` | L57 |
| `enum-member` | `Sound = 18` | `internal` | L60 |
| `enum-member` | `Movie = 19` | `internal` | L63 |
| `enum-member` | `Widget = 20` | `internal` | L66 |
| `enum-member` | `SCREEN = 21` | `internal` | L69 |
| `enum-member` | `PrinterMark = 22` | `internal` | L72 |
| `enum-member` | `TrapNet = 23` | `internal` | L75 |
| `enum-member` | `Watermark = 24` | `internal` | L78 |
| `enum-member` | `Threed = 25` | `internal` | L79 |
| `enum-member` | `RichMedia = 26` | `internal` | L82 |
| `enum-member` | `XFAwidget = 27` | `internal` | L83 |
| `enum-member` | `Redact = 28` | `internal` | L84 |

### `DotPdfium.Native.Enums.PdfAppearanceStreamModes`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfAppearanceStreamModes.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfAppearanceStreamModes.cs#L3)

```csharp
internal  enum PdfAppearanceStreamModes
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `Normal = 0` | `internal` | L9 |
| `enum-member` | `Rollover = 1` | `internal` | L14 |
| `enum-member` | `Down = 2` | `internal` | L19 |

### `DotPdfium.Native.Enums.PdfBitmapFormats`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfBitmapFormats.cs:L5`](src/DotPdfium.Core/Native/Enums/PdfBitmapFormats.cs#L5)

```csharp
internal  enum PdfBitmapFormats
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `Unknown = 0` | `internal` | L9 |
| `enum-member` | `Gray = 1` | `internal` | L12 |
| `enum-member` | `BGR = 2` | `internal` | L15 |
| `enum-member` | `BGRx = 3` | `internal` | L18 |
| `enum-member` | `BGRA = 4` | `internal` | L21 |
| `enum-member` | `BGRA_Premul = 5` | `internal` | L24 |

### `DotPdfium.Native.Enums.PdfCharacterSetTypes`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfCharacterSetTypes.cs:L6`](src/DotPdfium.Core/Native/Enums/PdfCharacterSetTypes.cs#L6)

```csharp
internal  enum PdfCharacterSetTypes
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `Ansi = 0` | `internal` | L11 |
| `enum-member` | `Default = 1` | `internal` | L16 |
| `enum-member` | `Symbol = 2` | `internal` | L21 |
| `enum-member` | `Shiftjis = 128` | `internal` | L26 |
| `enum-member` | `Hangeul = 129` | `internal` | L31 |
| `enum-member` | `GB2312 = 134` | `internal` | L36 |
| `enum-member` | `ChineseBig5 = 136` | `internal` | L41 |
| `enum-member` | `Greek = 161` | `internal` | L42 |
| `enum-member` | `Vietnamese = 163` | `internal` | L43 |
| `enum-member` | `Hebrew = 177` | `internal` | L44 |
| `enum-member` | `Arabic = 178` | `internal` | L45 |
| `enum-member` | `Cyrillic = 204` | `internal` | L46 |
| `enum-member` | `Thai = 222` | `internal` | L47 |
| `enum-member` | `Easterneuropean = 238` | `internal` | L48 |

### `DotPdfium.Native.Enums.PdfCursorTypes`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfCursorTypes.cs:L6`](src/DotPdfium.Core/Native/Enums/PdfCursorTypes.cs#L6)

```csharp
internal  enum PdfCursorTypes
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `Arrow = 0` | `internal` | L11 |
| `enum-member` | `NESW = 1` | `internal` | L16 |
| `enum-member` | `NWSE = 2` | `internal` | L21 |
| `enum-member` | `VBeam = 3` | `internal` | L26 |
| `enum-member` | `HBeam = 4` | `internal` | L31 |
| `enum-member` | `Hand = 5` | `internal` | L36 |

### `DotPdfium.Native.Enums.PdfData`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfData.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfData.cs#L3)

```csharp
internal  enum PdfData
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `Error = -1` | `internal` | L5 |
| `enum-member` | `NotAvail = 0` | `internal` | L6 |
| `enum-member` | `Avail = 1` | `internal` | L7 |

### `DotPdfium.Native.Enums.PdfDestView`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfDestView.cs:L4`](src/DotPdfium.Core/Native/Enums/PdfDestView.cs#L4)

```csharp
internal  enum PdfDestView
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `UnknownMode = 0` | `internal` | L6 |
| `enum-member` | `XYZ = 1` | `internal` | L7 |
| `enum-member` | `FIT = 2` | `internal` | L8 |
| `enum-member` | `FITH = 3` | `internal` | L9 |
| `enum-member` | `FITV = 4` | `internal` | L10 |
| `enum-member` | `FITR = 5` | `internal` | L11 |
| `enum-member` | `FITB = 6` | `internal` | L12 |
| `enum-member` | `FITBH = 7` | `internal` | L13 |
| `enum-member` | `FITBV = 8` | `internal` | L14 |

### `DotPdfium.Native.Enums.PdfDocAction`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfDocAction.cs:L9`](src/DotPdfium.Core/Native/Enums/PdfDocAction.cs#L9)

```csharp
internal  enum PdfDocAction
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `WC = 0x10` | `internal` | L11 |
| `enum-member` | `WS = 0x11` | `internal` | L12 |
| `enum-member` | `DS = 0x12` | `internal` | L13 |
| `enum-member` | `WP = 0x13` | `internal` | L14 |
| `enum-member` | `DP = 0x14` | `internal` | L15 |

### `DotPdfium.Native.Enums.PdfDuplexType`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfDuplexType.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfDuplexType.cs#L3)

```csharp
internal  enum PdfDuplexType
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `DuplexUndefined = 0` | `internal` | L5 |
| `enum-member` | `Simplex = 1` | `internal` | L6 |
| `enum-member` | `DuplexFlipShortEdge = 2` | `internal` | L7 |
| `enum-member` | `DuplexFlipLongEdge = 3` | `internal` | L8 |

### `DotPdfium.Native.Enums.PdfError`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfError.cs:L5`](src/DotPdfium.Core/Native/Enums/PdfError.cs#L5)

```csharp
internal  enum PdfError
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `Success = 0` | `internal` | L7 |
| `enum-member` | `Unknown = 1` | `internal` | L10 |
| `enum-member` | `File = 2` | `internal` | L13 |
| `enum-member` | `Format = 3` | `internal` | L16 |
| `enum-member` | `Password = 4` | `internal` | L19 |
| `enum-member` | `Security = 5` | `internal` | L22 |
| `enum-member` | `Page = 6` | `internal` | L25 |
| `enum-member` | `XFALoad = 7` | `internal` | L28 |
| `enum-member` | `XFALayout = 8` | `internal` | L31 |

### `DotPdfium.Native.Enums.PdfFillMode`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfFillMode.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfFillMode.cs#L3)

```csharp
internal  enum PdfFillMode
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `None = 0` | `internal` | L5 |
| `enum-member` | `Alternate = 1` | `internal` | L6 |
| `enum-member` | `Winding = 2` | `internal` | L7 |

### `DotPdfium.Native.Enums.PdfFlattenFlags`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfFlattenFlags.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfFlattenFlags.cs#L3)

```csharp
internal  enum PdfFlattenFlags
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `NormalDisplay = 0` | `internal` | L8 |
| `enum-member` | `FlatPrint = 1` | `internal` | L13 |

### `DotPdfium.Native.Enums.PdfFontBackendType`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfFontBackendType.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfFontBackendType.cs#L3)

```csharp
internal  enum PdfFontBackendType
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `FreeType = 0` | `internal` | L6 |
| `enum-member` | `Fontations = 1` | `internal` | L9 |

### `DotPdfium.Native.Enums.PdfFontTypes`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfFontTypes.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfFontTypes.cs#L3)

```csharp
internal  enum PdfFontTypes
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `Type1 = 1` | `internal` | L5 |
| `enum-member` | `TrueType = 2` | `internal` | L6 |

### `DotPdfium.Native.Enums.PdfForm`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfForm.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfForm.cs#L3)

```csharp
internal  enum PdfForm
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `Error = -1` | `internal` | L5 |
| `enum-member` | `NoTavail = 0` | `internal` | L6 |
| `enum-member` | `Avail = 1` | `internal` | L7 |
| `enum-member` | `NoTexist = 2` | `internal` | L8 |

### `DotPdfium.Native.Enums.PdfFormField`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfFormField.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfFormField.cs#L3)

```csharp
internal  enum PdfFormField
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `Unknown = 0` | `internal` | L8 |
| `enum-member` | `PushButton = 1` | `internal` | L9 |
| `enum-member` | `CheckBox = 2` | `internal` | L10 |
| `enum-member` | `RadioButton = 3` | `internal` | L11 |
| `enum-member` | `ComboBox = 4` | `internal` | L12 |
| `enum-member` | `ListBox = 5` | `internal` | L13 |
| `enum-member` | `TextField = 6` | `internal` | L14 |
| `enum-member` | `SignaTure = 7` | `internal` | L15 |
| `enum-member` | `XFA = 8` | `internal` | L17 |
| `enum-member` | `XFA_CheckBox = 9` | `internal` | L18 |
| `enum-member` | `XFA_ComboBox = 10` | `internal` | L19 |
| `enum-member` | `XFA_ImageField = 11` | `internal` | L20 |
| `enum-member` | `XFA_ListBox = 12` | `internal` | L21 |
| `enum-member` | `XFA_PushButton = 13` | `internal` | L22 |
| `enum-member` | `XFA_SignaTure = 14` | `internal` | L23 |
| `enum-member` | `XFA_TextField = 15` | `internal` | L24 |

### `DotPdfium.Native.Enums.PdfFormflags`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfFormflags.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfFormflags.cs#L3)

```csharp
internal  enum PdfFormflags
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `None = 0` | `internal` | L7 |
| `enum-member` | `ReadOnly = 1 << 0` | `internal` | L8 |
| `enum-member` | `ReQuired = 1 << 1` | `internal` | L9 |
| `enum-member` | `NoExport = 1 << 2` | `internal` | L10 |
| `enum-member` | `TextMultiline = 1 << 12` | `internal` | L14 |
| `enum-member` | `TextPassword = 1 << 13` | `internal` | L15 |
| `enum-member` | `ChoiceCombo = 1 << 17` | `internal` | L19 |
| `enum-member` | `ChoiceEdit = 1 << 18` | `internal` | L20 |
| `enum-member` | `ChoiceMulitSelect = 1 << 21` | `internal` | L21 |

### `DotPdfium.Native.Enums.PdfFwlEventFlags`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfFwlEventFlags.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfFwlEventFlags.cs#L3)

```csharp
internal  enum PdfFwlEventFlags
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `ShiftKey = 1 << 0` | `internal` | L5 |
| `enum-member` | `ControlKey = 1 << 1` | `internal` | L6 |
| `enum-member` | `AltKey = 1 << 2` | `internal` | L7 |
| `enum-member` | `MetaKey = 1 << 3` | `internal` | L8 |
| `enum-member` | `KeyPad = 1 << 4` | `internal` | L9 |
| `enum-member` | `AutoRepeat = 1 << 5` | `internal` | L10 |
| `enum-member` | `LeftButtonDown = 1 << 6` | `internal` | L11 |
| `enum-member` | `MiddleButtonDown = 1 << 7` | `internal` | L12 |
| `enum-member` | `RightButtonDown = 1 << 8` | `internal` | L13 |

### `DotPdfium.Native.Enums.PdfFwlVkeyCodes`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfFwlVkeyCodes.cs:L6`](src/DotPdfium.Core/Native/Enums/PdfFwlVkeyCodes.cs#L6)

```csharp
internal  enum PdfFwlVkeyCodes
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `Vkey_Back = 0x08` | `internal` | L8 |
| `enum-member` | `Vkey_Tab = 0x09` | `internal` | L9 |
| `enum-member` | `Vkey_NewLine = 0x0A` | `internal` | L10 |
| `enum-member` | `Vkey_Clear = 0x0C` | `internal` | L11 |
| `enum-member` | `Vkey_Return = 0x0D` | `internal` | L12 |
| `enum-member` | `Vkey_Shift = 0x10` | `internal` | L13 |
| `enum-member` | `Vkey_Control = 0x11` | `internal` | L14 |
| `enum-member` | `Vkey_Menu = 0x12` | `internal` | L15 |
| `enum-member` | `Vkey_Pause = 0x13` | `internal` | L16 |
| `enum-member` | `Vkey_Capital = 0x14` | `internal` | L17 |
| `enum-member` | `Vkey_Kana = 0x15` | `internal` | L18 |
| `enum-member` | `Vkey_Hangul = 0x15` | `internal` | L19 |
| `enum-member` | `Vkey_Junja = 0x17` | `internal` | L20 |
| `enum-member` | `Vkey_Final = 0x18` | `internal` | L21 |
| `enum-member` | `Vkey_Hanja = 0x19` | `internal` | L22 |
| `enum-member` | `Vkey_Kanji = 0x19` | `internal` | L23 |
| `enum-member` | `Vkey_Escape = 0x1B` | `internal` | L24 |
| `enum-member` | `Vkey_Convert = 0x1C` | `internal` | L25 |
| `enum-member` | `Vkey_NonConvert = 0x1D` | `internal` | L26 |
| `enum-member` | `Vkey_Accept = 0x1E` | `internal` | L27 |
| `enum-member` | `Vkey_ModeChange = 0x1F` | `internal` | L28 |
| `enum-member` | `Vkey_Space = 0x20` | `internal` | L29 |
| `enum-member` | `Vkey_Prior = 0x21` | `internal` | L30 |
| `enum-member` | `Vkey_Next = 0x22` | `internal` | L31 |
| `enum-member` | `Vkey_End = 0x23` | `internal` | L32 |
| `enum-member` | `Vkey_Home = 0x24` | `internal` | L33 |
| `enum-member` | `Vkey_Left = 0x25` | `internal` | L34 |
| `enum-member` | `Vkey_Up = 0x26` | `internal` | L35 |
| `enum-member` | `Vkey_Right = 0x27` | `internal` | L36 |
| `enum-member` | `Vkey_Down = 0x28` | `internal` | L37 |
| `enum-member` | `Vkey_Select = 0x29` | `internal` | L38 |
| `enum-member` | `Vkey_Print = 0x2A` | `internal` | L39 |
| `enum-member` | `Vkey_Execute = 0x2B` | `internal` | L40 |
| `enum-member` | `Vkey_Snapshot = 0x2C` | `internal` | L41 |
| `enum-member` | `Vkey_Insert = 0x2D` | `internal` | L42 |
| `enum-member` | `Vkey_Delete = 0x2E` | `internal` | L43 |
| `enum-member` | `Vkey_Help = 0x2F` | `internal` | L44 |
| `enum-member` | `Vkey_0 = 0x30` | `internal` | L45 |
| `enum-member` | `Vkey_1 = 0x31` | `internal` | L46 |
| `enum-member` | `Vkey_2 = 0x32` | `internal` | L47 |
| `enum-member` | `Vkey_3 = 0x33` | `internal` | L48 |
| `enum-member` | `Vkey_4 = 0x34` | `internal` | L49 |
| `enum-member` | `Vkey_5 = 0x35` | `internal` | L50 |
| `enum-member` | `Vkey_6 = 0x36` | `internal` | L51 |
| `enum-member` | `Vkey_7 = 0x37` | `internal` | L52 |
| `enum-member` | `Vkey_8 = 0x38` | `internal` | L53 |
| `enum-member` | `Vkey_9 = 0x39` | `internal` | L54 |
| `enum-member` | `Vkey_A = 0x41` | `internal` | L55 |
| `enum-member` | `Vkey_B = 0x42` | `internal` | L56 |
| `enum-member` | `Vkey_C = 0x43` | `internal` | L57 |
| `enum-member` | `Vkey_D = 0x44` | `internal` | L58 |
| `enum-member` | `Vkey_E = 0x45` | `internal` | L59 |
| `enum-member` | `Vkey_F = 0x46` | `internal` | L60 |
| `enum-member` | `Vkey_G = 0x47` | `internal` | L61 |
| `enum-member` | `Vkey_H = 0x48` | `internal` | L62 |
| `enum-member` | `Vkey_I = 0x49` | `internal` | L63 |
| `enum-member` | `Vkey_J = 0x4A` | `internal` | L64 |
| `enum-member` | `Vkey_K = 0x4B` | `internal` | L65 |
| `enum-member` | `Vkey_L = 0x4C` | `internal` | L66 |
| `enum-member` | `Vkey_M = 0x4D` | `internal` | L67 |
| `enum-member` | `Vkey_N = 0x4E` | `internal` | L68 |
| `enum-member` | `Vkey_O = 0x4F` | `internal` | L69 |
| `enum-member` | `Vkey_P = 0x50` | `internal` | L70 |
| `enum-member` | `Vkey_Q = 0x51` | `internal` | L71 |
| `enum-member` | `Vkey_R = 0x52` | `internal` | L72 |
| `enum-member` | `Vkey_S = 0x53` | `internal` | L73 |
| `enum-member` | `Vkey_T = 0x54` | `internal` | L74 |
| `enum-member` | `Vkey_U = 0x55` | `internal` | L75 |
| `enum-member` | `Vkey_V = 0x56` | `internal` | L76 |
| `enum-member` | `Vkey_W = 0x57` | `internal` | L77 |
| `enum-member` | `Vkey_X = 0x58` | `internal` | L78 |
| `enum-member` | `Vkey_Y = 0x59` | `internal` | L79 |
| `enum-member` | `Vkey_Z = 0x5A` | `internal` | L80 |
| `enum-member` | `Vkey_LWin = 0x5B` | `internal` | L81 |
| `enum-member` | `Vkey_Command = 0x5B` | `internal` | L82 |
| `enum-member` | `Vkey_RWin = 0x5C` | `internal` | L83 |
| `enum-member` | `Vkey_Apps = 0x5D` | `internal` | L84 |
| `enum-member` | `Vkey_Sleep = 0x5F` | `internal` | L85 |
| `enum-member` | `Vkey_NumPad0 = 0x60` | `internal` | L86 |
| `enum-member` | `Vkey_NumPad1 = 0x61` | `internal` | L87 |
| `enum-member` | `Vkey_NumPad2 = 0x62` | `internal` | L88 |
| `enum-member` | `Vkey_NumPad3 = 0x63` | `internal` | L89 |
| `enum-member` | `Vkey_NumPad4 = 0x64` | `internal` | L90 |
| `enum-member` | `Vkey_NumPad5 = 0x65` | `internal` | L91 |
| `enum-member` | `Vkey_NumPad6 = 0x66` | `internal` | L92 |
| `enum-member` | `Vkey_NumPad7 = 0x67` | `internal` | L93 |
| `enum-member` | `Vkey_NumPad8 = 0x68` | `internal` | L94 |
| `enum-member` | `Vkey_NumPad9 = 0x69` | `internal` | L95 |
| `enum-member` | `Vkey_Multiply = 0x6A` | `internal` | L96 |
| `enum-member` | `Vkey_Add = 0x6B` | `internal` | L97 |
| `enum-member` | `Vkey_Separator = 0x6C` | `internal` | L98 |
| `enum-member` | `Vkey_Subtract = 0x6D` | `internal` | L99 |
| `enum-member` | `Vkey_Decimal = 0x6E` | `internal` | L100 |
| `enum-member` | `Vkey_Divide = 0x6F` | `internal` | L101 |
| `enum-member` | `Vkey_F1 = 0x70` | `internal` | L102 |
| `enum-member` | `Vkey_F2 = 0x71` | `internal` | L103 |
| `enum-member` | `Vkey_F3 = 0x72` | `internal` | L104 |
| `enum-member` | `Vkey_F4 = 0x73` | `internal` | L105 |
| `enum-member` | `Vkey_F5 = 0x74` | `internal` | L106 |
| `enum-member` | `Vkey_F6 = 0x75` | `internal` | L107 |
| `enum-member` | `Vkey_F7 = 0x76` | `internal` | L108 |
| `enum-member` | `Vkey_F8 = 0x77` | `internal` | L109 |
| `enum-member` | `Vkey_F9 = 0x78` | `internal` | L110 |
| `enum-member` | `Vkey_F10 = 0x79` | `internal` | L111 |
| `enum-member` | `Vkey_F11 = 0x7A` | `internal` | L112 |
| `enum-member` | `Vkey_F12 = 0x7B` | `internal` | L113 |
| `enum-member` | `Vkey_F13 = 0x7C` | `internal` | L114 |
| `enum-member` | `Vkey_F14 = 0x7D` | `internal` | L115 |
| `enum-member` | `Vkey_F15 = 0x7E` | `internal` | L116 |
| `enum-member` | `Vkey_F16 = 0x7F` | `internal` | L117 |
| `enum-member` | `Vkey_F17 = 0x80` | `internal` | L118 |
| `enum-member` | `Vkey_F18 = 0x81` | `internal` | L119 |
| `enum-member` | `Vkey_F19 = 0x82` | `internal` | L120 |
| `enum-member` | `Vkey_F20 = 0x83` | `internal` | L121 |
| `enum-member` | `Vkey_F21 = 0x84` | `internal` | L122 |
| `enum-member` | `Vkey_F22 = 0x85` | `internal` | L123 |
| `enum-member` | `Vkey_F23 = 0x86` | `internal` | L124 |
| `enum-member` | `Vkey_F24 = 0x87` | `internal` | L125 |
| `enum-member` | `Vkey_NunLock = 0x90` | `internal` | L126 |
| `enum-member` | `Vkey_Scroll = 0x91` | `internal` | L127 |
| `enum-member` | `Vkey_LShift = 0xA0` | `internal` | L128 |
| `enum-member` | `Vkey_RShift = 0xA1` | `internal` | L129 |
| `enum-member` | `Vkey_LControl = 0xA2` | `internal` | L130 |
| `enum-member` | `Vkey_RControl = 0xA3` | `internal` | L131 |
| `enum-member` | `Vkey_LMenu = 0xA4` | `internal` | L132 |
| `enum-member` | `Vkey_RMenu = 0xA5` | `internal` | L133 |
| `enum-member` | `Vkey_BROWSER_Back = 0xA6` | `internal` | L134 |
| `enum-member` | `Vkey_BROWSER_Forward = 0xA7` | `internal` | L135 |
| `enum-member` | `Vkey_BROWSER_Refresh = 0xA8` | `internal` | L136 |
| `enum-member` | `Vkey_BROWSER_Stop = 0xA9` | `internal` | L137 |
| `enum-member` | `Vkey_BROWSER_Search = 0xAA` | `internal` | L138 |
| `enum-member` | `Vkey_BROWSER_Favorites = 0xAB` | `internal` | L139 |
| `enum-member` | `Vkey_BROWSER_Home = 0xAC` | `internal` | L140 |
| `enum-member` | `Vkey_VOLUME_Mute = 0xAD` | `internal` | L141 |
| `enum-member` | `Vkey_VOLUME_Down = 0xAE` | `internal` | L142 |
| `enum-member` | `Vkey_VOLUME_Up = 0xAF` | `internal` | L143 |
| `enum-member` | `Vkey_MEDIA_NEXT_Track = 0xB0` | `internal` | L144 |
| `enum-member` | `Vkey_MEDIA_PREV_Track = 0xB1` | `internal` | L145 |
| `enum-member` | `Vkey_MEDIA_Stop = 0xB2` | `internal` | L146 |
| `enum-member` | `Vkey_MEDIA_PLAY_Pause = 0xB3` | `internal` | L147 |
| `enum-member` | `Vkey_MEDIA_LAUNCH_Mail = 0xB4` | `internal` | L148 |
| `enum-member` | `Vkey_MEDIA_LAUNCH_MEDIA_Select = 0xB5` | `internal` | L149 |
| `enum-member` | `Vkey_MEDIA_LAUNCH_APP1 = 0xB6` | `internal` | L150 |
| `enum-member` | `Vkey_MEDIA_LAUNCH_APP2 = 0xB7` | `internal` | L151 |
| `enum-member` | `Vkey_OEM_1 = 0xBA` | `internal` | L152 |
| `enum-member` | `Vkey_OEM_Plus = 0xBB` | `internal` | L153 |
| `enum-member` | `Vkey_OEM_Comma = 0xBC` | `internal` | L154 |
| `enum-member` | `Vkey_OEM_Minus = 0xBD` | `internal` | L155 |
| `enum-member` | `Vkey_OEM_Period = 0xBE` | `internal` | L156 |
| `enum-member` | `Vkey_OEM_2 = 0xBF` | `internal` | L157 |
| `enum-member` | `Vkey_OEM_3 = 0xC0` | `internal` | L158 |
| `enum-member` | `Vkey_OEM_4 = 0xDB` | `internal` | L159 |
| `enum-member` | `Vkey_OEM_5 = 0xDC` | `internal` | L160 |
| `enum-member` | `Vkey_OEM_6 = 0xDD` | `internal` | L161 |
| `enum-member` | `Vkey_OEM_7 = 0xDE` | `internal` | L162 |
| `enum-member` | `Vkey_OEM_8 = 0xDF` | `internal` | L163 |
| `enum-member` | `Vkey_OEM_102 = 0xE2` | `internal` | L164 |
| `enum-member` | `Vkey_ProcessKey = 0xE5` | `internal` | L165 |
| `enum-member` | `Vkey_Packet = 0xE7` | `internal` | L166 |
| `enum-member` | `Vkey_Attn = 0xF6` | `internal` | L167 |
| `enum-member` | `Vkey_Crsel = 0xF7` | `internal` | L168 |
| `enum-member` | `Vkey_Exsel = 0xF8` | `internal` | L169 |
| `enum-member` | `Vkey_Ereof = 0xF9` | `internal` | L170 |
| `enum-member` | `Vkey_Play = 0xFA` | `internal` | L171 |
| `enum-member` | `Vkey_Zoom = 0xFB` | `internal` | L172 |
| `enum-member` | `Vkey_NoName = 0xFC` | `internal` | L173 |
| `enum-member` | `Vkey_PA1 = 0xFD` | `internal` | L174 |
| `enum-member` | `Vkey_OEM_Clear = 0xFE` | `internal` | L175 |
| `enum-member` | `Vkey_Unknown = 0` | `internal` | L176 |

### `DotPdfium.Native.Enums.PdfFxfontFlags`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfFxfontFlags.cs:L5`](src/DotPdfium.Core/Native/Enums/PdfFxfontFlags.cs#L5)

```csharp
internal  enum PdfFxfontFlags
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `None = -1` | `internal` | L8 |
| `enum-member` | `FF_FixedPitch = 1 << 0` | `internal` | L11 |
| `enum-member` | `FF_Roman = 1 << 4` | `internal` | L12 |
| `enum-member` | `FF_Script = 4 << 4` | `internal` | L13 |
| `enum-member` | `FW_Normal = 400` | `internal` | L16 |
| `enum-member` | `FW_Bold = 700` | `internal` | L17 |
| `enum-member` | `FW_Bold_Bold = 900` | `internal` | L18 |
| `enum-member` | `Normal = 0` | `internal` | L21 |
| `enum-member` | `Fixed_Pitch = 1 << 0` | `internal` | L22 |
| `enum-member` | `Serif = 1 << 1` | `internal` | L23 |
| `enum-member` | `Symbolic = 1 << 2` | `internal` | L24 |
| `enum-member` | `Script = 1 << 3` | `internal` | L25 |
| `enum-member` | `NonSymbolic = 1 << 5` | `internal` | L26 |
| `enum-member` | `Italic = 1 << 6` | `internal` | L27 |
| `enum-member` | `AllCap = 1 << 16` | `internal` | L28 |
| `enum-member` | `SmallCap = 1 << 17` | `internal` | L29 |
| `enum-member` | `Force_Bold = 1 << 18` | `internal` | L30 |
| `enum-member` | `UseExternAttr = 0x80000` | `internal` | L33 |

### `DotPdfium.Native.Enums.PdfLine`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfLine.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfLine.cs#L3)

```csharp
internal  enum PdfLine
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `Linearization_UnKnown = -1` | `internal` | L5 |
| `enum-member` | `Not_Linearized = 0` | `internal` | L6 |
| `enum-member` | `Linearized = 1` | `internal` | L7 |

### `DotPdfium.Native.Enums.PdfLineCap`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfLineCap.cs:L8`](src/DotPdfium.Core/Native/Enums/PdfLineCap.cs#L8)

```csharp
internal  enum PdfLineCap
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `Butt = 0` | `internal` | L13 |
| `enum-member` | `Round = 1` | `internal` | L18 |
| `enum-member` | `Square = 2` | `internal` | L23 |

### `DotPdfium.Native.Enums.PdfLineJoin`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfLineJoin.cs:L10`](src/DotPdfium.Core/Native/Enums/PdfLineJoin.cs#L10)

```csharp
internal  enum PdfLineJoin
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `Miter = 0` | `internal` | L15 |
| `enum-member` | `Round = 1` | `internal` | L20 |
| `enum-member` | `Bevel = 2` | `internal` | L25 |

### `DotPdfium.Native.Enums.PdfObjectTypes`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfObjectTypes.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfObjectTypes.cs#L3)

```csharp
internal  enum PdfObjectTypes
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `UnKnown = 0` | `internal` | L6 |
| `enum-member` | `Boolean = 1` | `internal` | L7 |
| `enum-member` | `Number = 2` | `internal` | L8 |
| `enum-member` | `String = 3` | `internal` | L9 |
| `enum-member` | `Name = 4` | `internal` | L10 |
| `enum-member` | `Array = 5` | `internal` | L11 |
| `enum-member` | `Dictionary = 6` | `internal` | L12 |
| `enum-member` | `Stream = 7` | `internal` | L13 |
| `enum-member` | `NullObj = 8` | `internal` | L14 |
| `enum-member` | `Reference = 9` | `internal` | L15 |

### `DotPdfium.Native.Enums.PdfPageAction`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfPageAction.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfPageAction.cs#L3)

```csharp
internal  enum PdfPageAction
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `Open = 0` | `internal` | L8 |
| `enum-member` | `Close = 1` | `internal` | L13 |

### `DotPdfium.Native.Enums.PdfPageObjectOwnership`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfPageObjectOwnership.cs:L6`](src/DotPdfium.Core/Native/Enums/PdfPageObjectOwnership.cs#L6)

```csharp
internal  enum PdfPageObjectOwnership
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `OwnedByManaged = 0` | `internal` | L11 |
| `enum-member` | `BorrowedFromNative = 1` | `internal` | L17 |
| `enum-member` | `TransferredToNative = 2` | `internal` | L23 |
| `enum-member` | `Released = 3` | `internal` | L29 |

### `DotPdfium.Native.Enums.PdfPageObjType`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfPageObjType.cs:L4`](src/DotPdfium.Core/Native/Enums/PdfPageObjType.cs#L4)

```csharp
internal  enum PdfPageObjType
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `UnKnown = 0` | `internal` | L6 |
| `enum-member` | `Text = 1` | `internal` | L7 |
| `enum-member` | `Path = 2` | `internal` | L8 |
| `enum-member` | `Image = 3` | `internal` | L9 |
| `enum-member` | `Shading = 4` | `internal` | L10 |
| `enum-member` | `Form = 5` | `internal` | L11 |

### `DotPdfium.Native.Enums.PdfPitchFamilyFlags`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfPitchFamilyFlags.cs:L8`](src/DotPdfium.Core/Native/Enums/PdfPitchFamilyFlags.cs#L8)

```csharp
internal  enum PdfPitchFamilyFlags
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `FixedPitch = 1` | `internal` | L14 |
| `enum-member` | `Roman = 16` | `internal` | L19 |
| `enum-member` | `Script = 64` | `internal` | L24 |

### `DotPdfium.Native.Enums.PdfSandboxPolicies`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfSandboxPolicies.cs:L6`](src/DotPdfium.Core/Native/Enums/PdfSandboxPolicies.cs#L6)

```csharp
internal  enum PdfSandboxPolicies
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `MachineTime_Access = 0` | `internal` | L11 |

### `DotPdfium.Native.Enums.PdfSearchFlags`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfSearchFlags.cs:L5`](src/DotPdfium.Core/Native/Enums/PdfSearchFlags.cs#L5)

```csharp
internal  enum PdfSearchFlags
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `MatchCase = 1` | `internal` | L8 |
| `enum-member` | `MatchWholeWord = 2` | `internal` | L9 |

### `DotPdfium.Native.Enums.PdfSystemTime`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfSystemTime.cs:L8`](src/DotPdfium.Core/Native/Enums/PdfSystemTime.cs#L8)

```csharp
internal  struct PdfSystemTime
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `public  short wYear` | `public` | L14 |
| `field` | `public  short wMonth` | `public` | L20 |
| `field` | `public  short wDayOfWeek` | `public` | L26 |
| `field` | `public  short wDay` | `public` | L32 |
| `field` | `public  short wHour` | `public` | L38 |
| `field` | `public  short wMinute` | `public` | L44 |
| `field` | `public  short wSecond` | `public` | L50 |
| `field` | `public  short wMilliseconds` | `public` | L56 |

### `DotPdfium.Native.Enums.PdfTextDirection`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfTextDirection.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfTextDirection.cs#L3)

```csharp
internal  enum PdfTextDirection
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `Unknown = 0` | `internal` | L6 |
| `enum-member` | `Auto = 1` | `internal` | L9 |
| `enum-member` | `Ltr = 2` | `internal` | L12 |
| `enum-member` | `Rtl = 3` | `internal` | L15 |

### `DotPdfium.Native.Enums.PdfTextRenderMode`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfTextRenderMode.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfTextRenderMode.cs#L3)

```csharp
internal  enum PdfTextRenderMode
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `UnKnown = -1` | `internal` | L5 |
| `enum-member` | `Fill = 0` | `internal` | L6 |
| `enum-member` | `Stroke = 1` | `internal` | L7 |
| `enum-member` | `Fill_Stroke = 2` | `internal` | L8 |
| `enum-member` | `Invisible = 3` | `internal` | L9 |
| `enum-member` | `Fill_Clip = 4` | `internal` | L10 |
| `enum-member` | `Stroke_Clip = 5` | `internal` | L11 |
| `enum-member` | `Fill_Stroke_Clip = 6` | `internal` | L12 |
| `enum-member` | `Clip = 7` | `internal` | L13 |
| `enum-member` | `Last = 7` | `internal` | L14 |

### `DotPdfium.Native.Enums.PdfZoomTypes`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Enums/PdfZoomTypes.cs:L6`](src/DotPdfium.Core/Native/Enums/PdfZoomTypes.cs#L6)

```csharp
internal  enum PdfZoomTypes
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `XYZ = 1` | `internal` | L11 |
| `enum-member` | `FitPage = 2` | `internal` | L16 |
| `enum-member` | `FitHorz = 3` | `internal` | L21 |
| `enum-member` | `FitVert = 4` | `internal` | L26 |
| `enum-member` | `FitRect = 5` | `internal` | L31 |
| `enum-member` | `FitBbox = 6` | `internal` | L36 |
| `enum-member` | `FitBhorz = 7` | `internal` | L41 |
| `enum-member` | `FitBvert = 8` | `internal` | L46 |

### `DotPdfium.Native.Enums.StandardPDFFonts`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Native/Enums/StandardPDFFonts.cs:L3`](src/DotPdfium.Core/Native/Enums/StandardPDFFonts.cs#L3)

```csharp
internal  class StandardPDFFonts
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `public const string Arial` | `public` | L5 |
| `field` | `public const string ArialBold` | `public` | L6 |
| `field` | `public const string ArialBoldItalic` | `public` | L7 |
| `field` | `public const string ArialItalic` | `public` | L8 |
| `field` | `public const string Courier` | `public` | L9 |
| `field` | `public const string CourierBoldOblique` | `public` | L10 |
| `field` | `public const string CourierOblique` | `public` | L11 |
| `field` | `public const string CourierBold` | `public` | L12 |
| `field` | `public const string CourierNew` | `public` | L13 |
| `field` | `public const string CourierNewBold` | `public` | L14 |
| `field` | `public const string CourierNewBoldItalic` | `public` | L15 |
| `field` | `public const string CourierNewItalic` | `public` | L16 |
| `field` | `public const string Helvetica` | `public` | L17 |
| `field` | `public const string HelveticaBold` | `public` | L18 |
| `field` | `public const string HelveticaBoldOblique` | `public` | L19 |
| `field` | `public const string HelveticaOblique` | `public` | L20 |
| `field` | `public const string Symbol` | `public` | L21 |
| `field` | `public const string TimesNewRoman` | `public` | L22 |
| `field` | `public const string TimesNewRomanBold` | `public` | L23 |
| `field` | `public const string TimesNewRomanBoldItalic` | `public` | L24 |
| `field` | `public const string TimesNewRomanItalic` | `public` | L25 |
| `field` | `public const string ZapfDingbats` | `public` | L26 |

### `DotPdfium.Native.Pdfium.FPDF_FILEACCESS`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/FpdfView.cs:L1159`](src/DotPdfium.Core/Native/Pdfium/FpdfView.cs#L1159)

```csharp
internal  class FPDF_FILEACCESS
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `public  uint m_FileLen` | `public` | L1162 |
| `field` | `public  IntPtr m_GetBlock` | `public` | L1163 |
| `field` | `public  IntPtr m_Param` | `public` | L1164 |

### `DotPdfium.Native.Pdfium.FPDF_FILEWRITE`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/FpdfView.cs:L1167`](src/DotPdfium.Core/Native/Pdfium/FpdfView.cs#L1167)

```csharp
internal  class FPDF_FILEWRITE
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `public  int Version` | `public` | L1170 |
| `field` | `public  IntPtr WriteBlock` | `public` | L1171 |
| `field` | `public  IntPtr Stream` | `public` | L1172 |

### `DotPdfium.Native.Pdfium.FPDF_GetBlockDelegate`
- **可见性**：`private` | **Kind**：`delegate` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/FpdfView.cs:L1104`](src/DotPdfium.Core/Native/Pdfium/FpdfView.cs#L1104)

```csharp
private  delegate FPDF_GetBlockDelegate
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]         private delegate int FPDF_GetBlockDelegate(             IntPtr param,             uint position,             IntPtr buffer,             uint size         );` | `private` | L1104 |

### `DotPdfium.Native.Pdfium.FPDF_SaveBlockDelegate`
- **可见性**：`private` | **Kind**：`delegate` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/FpdfView.cs:L1112`](src/DotPdfium.Core/Native/Pdfium/FpdfView.cs#L1112)

```csharp
private  delegate FPDF_SaveBlockDelegate
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]         private delegate int FPDF_SaveBlockDelegate(IntPtr fileWrite, IntPtr data, uint size);` | `private` | L1112 |

### `DotPdfium.Native.Pdfium.GetStringHandler`
- **可见性**：`internal` | **Kind**：`delegate` | **源码**：[`src/DotPdfium.Core/Native/NativeMethods.cs:L772`](src/DotPdfium.Core/Native/NativeMethods.cs#L772)

```csharp
internal  delegate GetStringHandler
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `internal delegate int GetStringHandler(ref byte buffer, int length);` | `internal` | L772 |

### `DotPdfium.Native.Pdfium.Internal`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/FpdfAnnot.cs:L9`](src/DotPdfium.Core/Native/Pdfium/FpdfAnnot.cs#L9)

```csharp
internal partial struct Internal
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_IsSupportedSubtype",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFAnnotIsSupportedSubtype(int subtype)` | `internal` | L19 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_CreateAnnot",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfAnnotationT FPDFPageCreateAnnot(FpdfPageT page, int subtype)` | `internal` | L37 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_GetAnnotCount",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFPageGetAnnotCount(FpdfPageT page)` | `internal` | L52 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_GetAnnot",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfAnnotationT FPDFPageGetAnnot(FpdfPageT page, int index)` | `internal` | L67 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_GetAnnotIndex",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFPageGetAnnotIndex(FpdfPageT page, FpdfAnnotationT annot)` | `internal` | L85 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_CloseAnnot",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDFPageCloseAnnot(FpdfAnnotationT annot)` | `internal` | L100 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_RemoveAnnot",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageRemoveAnnot(FpdfPageT page, int index)` | `internal` | L116 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetSubtype",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFAnnotGetSubtype(FpdfAnnotationT annot)` | `internal` | L131 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_IsObjectSupportedSubtype",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFAnnotIsObjectSupportedSubtype(int subtype)` | `internal` | L147 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_UpdateObject",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFAnnotUpdateObject(                 FpdfAnnotationT annot,                 FpdfPageobjectT obj             )` | `internal` | L165 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_AddInkStroke",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFAnnotAddInkStroke(                 FpdfAnnotationT annot,                 FSPointF points,                 ulong point_count             )` | `internal` | L187 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_RemoveInkList",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFAnnotRemoveInkList(FpdfAnnotationT annot)` | `internal` | L206 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_AppendObject",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFAnnotAppendObject(                 FpdfAnnotationT annot,                 FpdfPageobjectT obj             )` | `internal` | L224 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetObjectCount",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFAnnotGetObjectCount(FpdfAnnotationT annot)` | `internal` | L242 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetObject",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfPageobjectT FPDFAnnotGetObject(                 FpdfAnnotationT annot,                 int index             )` | `internal` | L260 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_RemoveObject",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFAnnotRemoveObject(FpdfAnnotationT annot, int index)` | `internal` | L278 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_SetColor",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFAnnotSetColor(                 FpdfAnnotationT annot,                 uint type,                 int R,                 int G,                 int B,                 int A             )` | `internal` | L301 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetColor",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFAnnotGetColor(                 FpdfAnnotationT annot,                 uint type,                 out int R,                 out int G,                 out int B,                 out int A             )` | `internal` | L331 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_HasAttachmentPoints",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFAnnotHasAttachmentPoints(FpdfAnnotationT annot)` | `internal` | L354 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_SetAttachmentPoints",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFAnnotSetAttachmentPoints(                 FpdfAnnotationT annot,                 ulong quad_index,                 FSQuadPointsF quad_points             )` | `internal` | L374 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_AppendAttachmentPoints",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFAnnotAppendAttachmentPoints(                 FpdfAnnotationT annot,                 FSQuadPointsF quad_points             )` | `internal` | L397 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_CountAttachmentPoints",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern ulong FPDFAnnotCountAttachmentPoints(FpdfAnnotationT annot)` | `internal` | L415 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetAttachmentPoints",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFAnnotGetAttachmentPoints(                 FpdfAnnotationT annot,                 ulong quad_index,                 FSQuadPointsF quad_points             )` | `internal` | L435 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_SetRect",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFAnnotSetRect(FpdfAnnotationT annot, FSRectF rect)` | `internal` | L458 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetRect",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFAnnotGetRect(FpdfAnnotationT annot, FSRectF rect)` | `internal` | L477 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetVertices",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFAnnotGetVertices(                 FpdfAnnotationT annot,                 FSPointF buffer,                 uint length             )` | `internal` | L496 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetInkListCount",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFAnnotGetInkListCount(FpdfAnnotationT annot)` | `internal` | L515 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetInkListPath",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFAnnotGetInkListPath(                 FpdfAnnotationT annot,                 uint path_index,                 FSPointF buffer,                 uint length             )` | `internal` | L535 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetLine",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFAnnotGetLine(                 FpdfAnnotationT annot,                 FSPointF start,                 FSPointF end             )` | `internal` | L560 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_SetBorder",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFAnnotSetBorder(                 FpdfAnnotationT annot,                 float horizontal_radius,                 float vertical_radius,                 float border_width             )` | `internal` | L585 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetBorder",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFAnnotGetBorder(                 FpdfAnnotationT annot,                 out float horizontal_radius,                 out float vertical_radius,                 out float border_width             )` | `internal` | L611 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetFormAdditionalActionJavaScript",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFAnnotGetFormAdditionalActionJavaScript(                 FpdfFormHandleT hHandle,                 FpdfAnnotationT annot,                 int @event,                 ref byte buffer,                 uint buflen             )` | `internal` | L637 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_HasKey",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFAnnotHasKey(FpdfAnnotationT annot, IntPtr key)` | `internal` | L659 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetValueType",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFAnnotGetValueType(FpdfAnnotationT annot, IntPtr key)` | `internal` | L674 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_SetStringValue",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFAnnotSetStringValue(                 FpdfAnnotationT annot,                 IntPtr key,                 [MarshalAs(UnmanagedType.LPWStr)] string value             )` | `internal` | L698 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetStringValue",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFAnnotGetStringValue(                 FpdfAnnotationT annot,                 IntPtr key,                 ref byte buffer,                 uint buflen             )` | `internal` | L722 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetNumberValue",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFAnnotGetNumberValue(                 FpdfAnnotationT annot,                 IntPtr key,                 out float value             )` | `internal` | L747 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_SetAP",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFAnnotSetAP(                 FpdfAnnotationT annot,                 int appearanceMode,                 [MarshalAs(UnmanagedType.LPWStr)] string value             )` | `internal` | L775 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetAP",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFAnnotGetAP(                 FpdfAnnotationT annot,                 int appearanceMode,                 ref byte buffer,                 uint buflen             )` | `internal` | L799 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetLinkedAnnot",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfAnnotationT FPDFAnnotGetLinkedAnnot(                 FpdfAnnotationT annot,                 IntPtr key             )` | `internal` | L822 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetFlags",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFAnnotGetFlags(FpdfAnnotationT annot)` | `internal` | L840 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_SetFlags",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFAnnotSetFlags(FpdfAnnotationT annot, int flags)` | `internal` | L856 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetFormFieldFlags",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFAnnotGetFormFieldFlags(                 FpdfFormHandleT handle,                 FpdfAnnotationT annot             )` | `internal` | L874 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetFormFieldAtPoint",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfAnnotationT FPDFAnnotGetFormFieldAtPoint(                 FpdfFormHandleT hHandle,                 FpdfPageT page,                 FSPointF point             )` | `internal` | L896 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetFormFieldName",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFAnnotGetFormFieldName(                 FpdfFormHandleT hHandle,                 FpdfAnnotationT annot,                 ref byte buffer,                 uint buflen             )` | `internal` | L920 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetFormFieldAlternateName",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFAnnotGetFormFieldAlternateName(                 FpdfFormHandleT hHandle,                 FpdfAnnotationT annot,                 ref byte buffer,                 uint buflen             )` | `internal` | L945 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetFormFieldType",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFAnnotGetFormFieldType(                 FpdfFormHandleT hHandle,                 FpdfAnnotationT annot             )` | `internal` | L968 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetFormFieldValue",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFAnnotGetFormFieldValue(                 FpdfFormHandleT hHandle,                 FpdfAnnotationT annot,                 ref byte buffer,                 uint buflen             )` | `internal` | L991 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetOptionCount",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFAnnotGetOptionCount(                 FpdfFormHandleT hHandle,                 FpdfAnnotationT annot             )` | `internal` | L1014 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetOptionLabel",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFAnnotGetOptionLabel(                 FpdfFormHandleT hHandle,                 FpdfAnnotationT annot,                 int index,                 ref byte buffer,                 uint buflen             )` | `internal` | L1038 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_IsOptionSelected",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFAnnotIsOptionSelected(                 FpdfFormHandleT handle,                 FpdfAnnotationT annot,                 int index             )` | `internal` | L1064 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetFontSize",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFAnnotGetFontSize(                 FpdfFormHandleT hHandle,                 FpdfAnnotationT annot,                 out float value             )` | `internal` | L1088 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_IsChecked",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFAnnotIsChecked(                 FpdfFormHandleT hHandle,                 FpdfAnnotationT annot             )` | `internal` | L1111 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_SetFocusableSubtypes",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFAnnotSetFocusableSubtypes(                 FpdfFormHandleT hHandle,                 int subtypes,                 ulong count             )` | `internal` | L1134 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetFocusableSubtypesCount",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFAnnotGetFocusableSubtypesCount(FpdfFormHandleT hHandle)` | `internal` | L1153 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetFocusableSubtypes",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFAnnotGetFocusableSubtypes(                 FpdfFormHandleT hHandle,                 out int subtypes,                 ulong count             )` | `internal` | L1173 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetLink",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfLinkT FPDFAnnotGetLink(FpdfAnnotationT annot)` | `internal` | L1192 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetFormControlCount",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFAnnotGetFormControlCount(                 FpdfFormHandleT hHandle,                 FpdfAnnotationT annot             )` | `internal` | L1210 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetFormControlIndex",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFAnnotGetFormControlIndex(                 FpdfFormHandleT hHandle,                 FpdfAnnotationT annot             )` | `internal` | L1231 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetFormFieldExportValue",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFAnnotGetFormFieldExportValue(                 FpdfFormHandleT hHandle,                 FpdfAnnotationT annot,                 ref byte buffer,                 uint buflen             )` | `internal` | L1254 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_SetURI",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFAnnotSetURI(FpdfAnnotationT annot, IntPtr uri)` | `internal` | L1275 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_GetFontColor",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFAnnot_GetFontColor(                 FpdfFormHandleT hHandle,                 FpdfAnnotationT annot,                 out uint R,                 out uint G,                 out uint B             )` | `internal` | L1297 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_SetFontColor",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFAnnot_SetFontColor(                 FpdfFormHandleT handle,                 FpdfAnnotationT annot,                 uint R,                 uint G,                 uint B             )` | `internal` | L1325 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAnnot_SetFormFieldFlags",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFAnnot_SetFormFieldFlags(                 FpdfFormHandleT handle,                 FpdfAnnotationT annot,                 int flags             )` | `internal` | L1351 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFDoc_GetAttachmentCount",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFDocGetAttachmentCount(FpdfDocumentT document)` | `internal` | L18 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFDoc_AddAttachment",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfAttachmentT FPDFDocAddAttachment(                 FpdfDocumentT document,                 [MarshalAs(UnmanagedType.LPWStr)] string name             )` | `internal` | L40 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFDoc_GetAttachment",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfAttachmentT FPDFDocGetAttachment(                 FpdfDocumentT document,                 int index             )` | `internal` | L61 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFDoc_DeleteAttachment",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFDocDeleteAttachment(FpdfDocumentT document, int index)` | `internal` | L80 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAttachment_GetName",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFAttachmentGetName(                 FpdfAttachmentT attachment,                 ref byte buffer,                 uint buflen             )` | `internal` | L99 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAttachment_HasKey",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFAttachmentHasKey(                 FpdfAttachmentT attachment,                 IntPtr key             )` | `internal` | L122 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAttachment_GetValueType",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFAttachmentGetValueType(                 FpdfAttachmentT attachment,                 IntPtr key             )` | `internal` | L143 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAttachment_SetStringValue",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFAttachmentSetStringValue(                 FpdfAttachmentT attachment,                 IntPtr key,                 [MarshalAs(UnmanagedType.LPWStr)] string value             )` | `internal` | L170 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAttachment_GetStringValue",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFAttachmentGetStringValue(                 FpdfAttachmentT attachment,                 IntPtr key,                 ref byte buffer,                 uint buflen             )` | `internal` | L194 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAttachment_SetFile",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFAttachmentSetFile(                 FpdfAttachmentT attachment,                 FpdfDocumentT document,                 IntPtr contents,                 uint len             )` | `internal` | L220 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAttachment_GetFile",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFAttachmentGetFile(                 FpdfAttachmentT attachment,                 [Out] byte[] buffer,                 uint buflen,                 out uint out_buflen             )` | `internal` | L250 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAttachment_GetAFRelationship",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFAttachmentGetAFRelationship(                 FpdfAttachmentT attachment,                 ref byte buffer,                 uint buflen             )` | `internal` | L274 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAttachment_GetDescription",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFAttachmentGetDescription(                 FpdfAttachmentT attachment,                 ref byte buffer,                 uint buflen             )` | `internal` | L297 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAttachment_GetSubtype",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFAttachmentGetSubtype(                 FpdfAttachmentT attachment,                 ref byte buffer,                 uint buflen             )` | `internal` | L320 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAttachment_SetDescription",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFAttachmentSetDescription(                 FpdfAttachmentT attachment,                 [MarshalAs(UnmanagedType.LPWStr)] string value             )` | `internal` | L347 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFCatalog_IsTagged",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFCatalogIsTagged(FpdfDocumentT document)` | `internal` | L17 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFCatalog_GetLanguage",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFCatalog_GetLanguage(                 FpdfDocumentT document,                 ref byte buffer,                 uint buflen             )` | `internal` | L35 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFCatalog_SetLanguage",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFCatalog_SetLanguage(                 FpdfDocumentT document,                 [MarshalAs(UnmanagedType.LPWStr)] string language             )` | `internal` | L62 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAvail_Create",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfAvailT FPDFAvailCreate(                 FXFileAvail file_avail,                 FPDF_FILEACCESS file             )` | `internal` | L48 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAvail_Destroy",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDFAvailDestroy(FpdfAvailT avail)` | `internal` | L66 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAvail_IsDocAvail",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFAvailIsDocAvail(FpdfAvailT avail, FXDownLoadHints hints)` | `internal` | L81 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAvail_GetDocument",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfDocumentT FPDFAvailGetDocument(                 FpdfAvailT avail,                 IntPtr password             )` | `internal` | L99 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAvail_GetFirstPageNum",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFAvailGetFirstPageNum(FpdfDocumentT doc)` | `internal` | L117 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAvail_IsPageAvail",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFAvailIsPageAvail(                 FpdfAvailT avail,                 int page_index,                 FXDownLoadHints hints             )` | `internal` | L136 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAvail_IsFormAvail",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFAvailIsFormAvail(                 FpdfAvailT avail,                 FXDownLoadHints hints             )` | `internal` | L155 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAvail_IsLinearized",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFAvailIsLinearized(FpdfAvailT avail)` | `internal` | L173 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFBookmark_GetFirstChild",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfBookmarkT FPDFBookmarkGetFirstChild(                 FpdfDocumentT document,                 FpdfBookmarkT bookmark             )` | `internal` | L21 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFBookmark_GetNextSibling",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfBookmarkT FPDFBookmarkGetNextSibling(                 FpdfDocumentT document,                 FpdfBookmarkT bookmark             )` | `internal` | L42 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFBookmark_GetTitle",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFBookmarkGetTitle(                 FpdfBookmarkT bookmark,                 out byte buffer,                 uint buflen             )` | `internal` | L64 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFBookmark_GetCount",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFBookmarkGetCount(FpdfBookmarkT bookmark)` | `internal` | L83 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFBookmark_Find",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfBookmarkT FPDFBookmarkFind(                 FpdfDocumentT document,                 [MarshalAs(UnmanagedType.LPWStr)] string title             )` | `internal` | L105 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFBookmark_GetDest",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfDestT FPDFBookmarkGetDest(                 FpdfDocumentT document,                 FpdfBookmarkT bookmark             )` | `internal` | L126 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFBookmark_GetAction",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfActionT FPDFBookmarkGetAction(FpdfBookmarkT bookmark)` | `internal` | L144 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAction_GetType",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFActionGetType(FpdfActionT action)` | `internal` | L159 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAction_GetDest",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfDestT FPDFActionGetDest(                 FpdfDocumentT document,                 FpdfActionT action             )` | `internal` | L177 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAction_GetFilePath",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFActionGetFilePath(                 FpdfActionT action,                 out byte buffer,                 uint buflen             )` | `internal` | L199 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFAction_GetURIPath",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFActionGetURIPath(                 FpdfDocumentT document,                 FpdfActionT action,                 out byte buffer,                 uint buflen             )` | `internal` | L223 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFDest_GetDestPageIndex",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFDestGetDestPageIndex(                 FpdfDocumentT document,                 FpdfDestT dest             )` | `internal` | L246 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFDest_GetPageIndex",                 CallingConvention = CallingConvention.Cdecl             )]             [Obsolete("Pdfium API removed FPDFDest_GetPageIndex")]             internal static extern int FPDFDest_GetPageIndex(                 FpdfDocumentT document,                 FpdfDestT dest             )` | `internal` | L267 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFDest_GetView",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFDestGetView(                 FpdfDestT dest,                 out uint pNumParams,                 out float pParams             )` | `internal` | L289 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFDest_GetLocationInPage",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFDestGetLocationInPage(                 FpdfDestT dest,                 out int hasXVal,                 out int hasYVal,                 out int hasZoomVal,                 out float x,                 out float y,                 out float zoom             )` | `internal` | L317 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFLink_GetLinkAtPoint",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfLinkT FPDFLinkGetLinkAtPoint(                 FpdfPageT page,                 double x,                 double y             )` | `internal` | L344 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFLink_GetLinkZOrderAtPoint",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFLinkGetLinkZOrderAtPoint(                 FpdfPageT page,                 double x,                 double y             )` | `internal` | L367 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFLink_GetDest",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfDestT FPDFLinkGetDest(                 FpdfDocumentT document,                 FpdfLinkT link             )` | `internal` | L389 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFLink_GetAction",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfActionT FPDFLinkGetAction(FpdfLinkT link)` | `internal` | L407 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFLink_Enumerate",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFLinkEnumerate(                 FpdfPageT page,                 out int start_pos,                 out FpdfLinkT link_annot             )` | `internal` | L427 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFLink_GetAnnot",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfAnnotationT FPDFLinkGetAnnot(                 FpdfPageT page,                 FpdfLinkT link_annot             )` | `internal` | L449 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFLink_GetAnnotRect",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFLinkGetAnnotRect(FpdfLinkT link_annot, FSRectF rect)` | `internal` | L471 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFLink_CountQuadPoints",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFLinkCountQuadPoints(FpdfLinkT link_annot)` | `internal` | L486 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFLink_GetQuadPoints",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFLinkGetQuadPoints(                 FpdfLinkT link_annot,                 int quad_index,                 FSQuadPointsF quad_points             )` | `internal` | L506 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_GetPageAAction",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfActionT FPDF_GetPageAAction(FpdfPageT page, uint aa_type)` | `internal` | L525 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_GetFileIdentifier",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDF_GetFileIdentifier(                 FpdfDocumentT document,                 uint id_type,                 out byte buffer,                 uint buflen             )` | `internal` | L545 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_GetMetaText",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDF_GetMetaText(                 FpdfDocumentT document,                 IntPtr tag,                 out byte buffer,                 uint buflen             )` | `internal` | L570 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_GetPageLabel",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDF_GetPageLabel(                 FpdfDocumentT document,                 int page_index,                 out byte buffer,                 uint buflen             )` | `internal` | L595 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFBookmark_GetColor",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFBookmark_GetColor(                 FpdfBookmarkT bookmark,                 out float R,                 out float G,                 out float B             )` | `internal` | L621 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFBookmark_GetStyle",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFBookmark_GetStyle(FpdfBookmarkT bookmark)` | `internal` | L641 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_CreateNewDocument",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfDocumentT FPDF_CreateNewDocument()` | `internal` | L21 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_New",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfPageT FPDFPageNew(                 FpdfDocumentT document,                 int page_index,                 double width,                 double height             )` | `internal` | L41 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_Delete",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDFPageDelete(FpdfDocumentT document, int page_index)` | `internal` | L61 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_MovePages",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDF_MovePages(                 FpdfDocumentT document,                 int[] page_indices,                 uint page_indices_len,                 int dest_page_index             )` | `internal` | L85 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_GetRotation",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFPageGetRotation(FpdfPageT page)` | `internal` | L105 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_SetRotation",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDFPageSetRotation(FpdfPageT page, uint rotate)` | `internal` | L120 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_InsertObject",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDFPageInsertObject_2024(                 FpdfPageT page,                 FpdfPageobjectT page_obj             )` | `internal` | L148 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_InsertObject",                 CallingConvention = CallingConvention.Cdecl             )]             [return: MarshalAs(UnmanagedType.Bool)]             internal static extern bool FPDFPageInsertObject_2026(                 FpdfPageT page,                 FpdfPageobjectT page_obj             )` | `internal` | L158 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_RemoveObject",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageRemoveObject(                 FpdfPageT page,                 FpdfPageobjectT page_obj             )` | `internal` | L181 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_CountObjects",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFPageCountObjects(FpdfPageT page)` | `internal` | L199 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_GetObject",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfPageobjectT FPDFPageGetObject(FpdfPageT page, int index)` | `internal` | L214 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_HasTransparency",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageHasTransparency(FpdfPageT page)` | `internal` | L230 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_GenerateContent",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageGenerateContent(FpdfPageT page)` | `internal` | L246 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_Destroy",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDFPageObjDestroy(FpdfPageobjectT page_obj)` | `internal` | L261 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_HasTransparency",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageObjHasTransparency(FpdfPageobjectT page_object)` | `internal` | L277 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_GetType",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFPageObjGetType(FpdfPageobjectT page_object)` | `internal` | L292 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_Transform",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDFPageObjTransform(                 FpdfPageobjectT page_object,                 double a,                 double b,                 double c,                 double d,                 double e,                 double f             )` | `internal` | L315 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_GetMatrix",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageObjGetMatrix(                 FpdfPageobjectT page_object,                 FSMatrix matrix             )` | `internal` | L342 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_SetMatrix",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageObjSetMatrix(                 FpdfPageobjectT page_object,                 FSMatrix matrix             )` | `internal` | L364 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_TransformAnnots",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDFPageTransformAnnots(                 FpdfPageT page,                 double a,                 double b,                 double c,                 double d,                 double e,                 double f             )` | `internal` | L390 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_NewImageObj",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfPageobjectT FPDFPageObjNewImageObj(FpdfDocumentT document)` | `internal` | L413 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_CountMarks",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFPageObjCountMarks(FpdfPageobjectT page_object)` | `internal` | L428 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_GetMark",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfPageobjectmarkT FPDFPageObjGetMark(                 FpdfPageobjectT page_object,                 uint index             )` | `internal` | L446 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_AddMark",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfPageobjectmarkT FPDFPageObjAddMark(                 FpdfPageobjectT page_object,                 IntPtr name             )` | `internal` | L467 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_RemoveMark",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageObjRemoveMark(                 FpdfPageobjectT page_object,                 FpdfPageobjectmarkT mark             )` | `internal` | L489 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObjMark_GetName",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageObjMarkGetName(                 FpdfPageobjectmarkT mark,                 [Out] byte[] buffer,                 uint buflen,                 out uint out_buflen             )` | `internal` | L517 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObjMark_CountParams",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFPageObjMarkCountParams(FpdfPageobjectmarkT mark)` | `internal` | L537 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObjMark_GetParamKey",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageObjMarkGetParamKey(                 FpdfPageobjectmarkT mark,                 uint index,                 [Out] byte[] buffer,                 uint buflen,                 out uint out_buflen             )` | `internal` | L563 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObjMark_GetParamValueType",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFPageObjMarkGetParamValueType(                 FpdfPageobjectmarkT mark,                 IntPtr key             )` | `internal` | L587 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObjMark_GetParamIntValue",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageObjMarkGetParamIntValue(                 FpdfPageobjectmarkT mark,                 IntPtr key,                 out int out_value             )` | `internal` | L610 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObjMark_GetParamStringValue",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageObjMarkGetParamStringValue(                 FpdfPageobjectmarkT mark,                 IntPtr key,                 [Out] byte[] buffer,                 uint buflen,                 out uint out_buflen             )` | `internal` | L640 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObjMark_GetParamBlobValue",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageObjMarkGetParamBlobValue(                 FpdfPageobjectmarkT mark,                 IntPtr key,                 [Out] byte[] buffer,                 uint buflen,                 out uint out_buflen             )` | `internal` | L672 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObjMark_SetIntParam",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageObjMarkSetIntParam(                 FpdfDocumentT document,                 FpdfPageobjectT page_object,                 FpdfPageobjectmarkT mark,                 IntPtr key,                 int value             )` | `internal` | L700 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObjMark_SetStringParam",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageObjMarkSetStringParam(                 FpdfDocumentT document,                 FpdfPageobjectT page_object,                 FpdfPageobjectmarkT mark,                 IntPtr key,                 [MarshalAs(UnmanagedType.LPWStr)] string value             )` | `internal` | L732 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObjMark_SetBlobParam",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageObjMarkSetBlobParam(                 FpdfDocumentT document,                 FpdfPageobjectT page_object,                 FpdfPageobjectmarkT mark,                 IntPtr key,                 IntPtr value,                 uint value_len             )` | `internal` | L761 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObjMark_RemoveParam",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageObjMarkRemoveParam(                 FpdfPageobjectT page_object,                 FpdfPageobjectmarkT mark,                 IntPtr key             )` | `internal` | L788 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFImageObj_LoadJpegFile",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFImageObjLoadJpegFile(                 FpdfPageT pages,                 int count,                 FpdfPageobjectT image_object,                 FPDF_FILEACCESS file_access             )` | `internal` | L813 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFImageObj_LoadJpegFileInline",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFImageObjLoadJpegFileInline(                 FpdfPageT pages,                 int count,                 FpdfPageobjectT image_object,                 FPDF_FILEACCESS file_access             )` | `internal` | L839 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFImageObj_SetMatrix",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFImageObjSetMatrix(                 FpdfPageobjectT image_object,                 double a,                 double b,                 double c,                 double d,                 double e,                 double f             )` | `internal` | L868 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFImageObj_SetBitmap",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFImageObjSetBitmap(                 FpdfPageT pages,                 int count,                 FpdfPageobjectT image_object,                 FpdfBitmapT bitmap             )` | `internal` | L897 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFImageObj_GetBitmap",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfBitmapT FPDFImageObjGetBitmap(FpdfPageobjectT image_object)` | `internal` | L917 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFImageObj_GetRenderedBitmap",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfBitmapT FPDFImageObjGetRenderedBitmap(                 FpdfDocumentT document,                 FpdfPageT page,                 FpdfPageobjectT image_object             )` | `internal` | L936 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFImageObj_GetImageDataDecoded",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFImageObjGetImageDataDecoded(                 FpdfPageobjectT image_object,                 out byte buffer,                 uint buflen             )` | `internal` | L959 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFImageObj_GetImageDataRaw",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFImageObjGetImageDataRaw(                 FpdfPageobjectT image_object,                 out byte buffer,                 uint buflen             )` | `internal` | L982 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFImageObj_GetImageFilterCount",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFImageObjGetImageFilterCount(                 FpdfPageobjectT image_object             )` | `internal` | L1003 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFImageObj_GetImageFilter",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFImageObjGetImageFilter(                 FpdfPageobjectT image_object,                 int index,                 out byte buffer,                 uint buflen             )` | `internal` | L1025 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFImageObj_GetImageMetadata",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFImageObjGetImageMetadata(                 FpdfPageobjectT image_object,                 FpdfPageT page,                 FpdfImageObjMetaData metadata             )` | `internal` | L1050 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFImageObj_GetImagePixelSize",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFImageObjGetImagePixelSize(                 FpdfPageobjectT image_object,                 out uint width,                 out uint height             )` | `internal` | L1074 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_CreateNewPath",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfPageobjectT FPDFPageObjCreateNewPath(float x, float y)` | `internal` | L1093 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_CreateNewRect",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfPageobjectT FPDFPageObjCreateNewRect(                 float x,                 float y,                 float w,                 float h             )` | `internal` | L1113 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_GetBounds",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageObjGetBounds(                 FpdfPageobjectT page_object,                 out float left,                 out float bottom,                 out float right,                 out float top             )` | `internal` | L1140 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_GetRotatedBounds",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageObjGetRotatedBounds(                 FpdfPageobjectT page_object,                 FSQuadPointsF quad_points             )` | `internal` | L1165 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_SetBlendMode",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDFPageObjSetBlendMode(                 FpdfPageobjectT page_object,                 [MarshalAs(UnmanagedType.LPStr)] string blend_mode             )` | `internal` | L1190 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_SetStrokeColor",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageObjSetStrokeColor(                 FpdfPageobjectT page_object,                 int R,                 int G,                 int B,                 int A             )` | `internal` | L1215 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_GetStrokeColor",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageObjGetStrokeColor(                 FpdfPageobjectT page_object,                 out int R,                 out int G,                 out int B,                 out int A             )` | `internal` | L1243 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_SetStrokeWidth",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageObjSetStrokeWidth(                 FpdfPageobjectT page_object,                 float width             )` | `internal` | L1268 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_GetStrokeWidth",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageObjGetStrokeWidth(                 FpdfPageobjectT page_object,                 out float width             )` | `internal` | L1290 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_GetLineJoin",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFPageObjGetLineJoin(FpdfPageobjectT page_object)` | `internal` | L1308 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_SetLineJoin",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFPageObjSetLineJoin(                 FpdfPageobjectT page_object,                 uint line_join             )` | `internal` | L1326 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_GetLineCap",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFPageObjGetLineCap(FpdfPageobjectT page_object)` | `internal` | L1344 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_SetLineCap",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFPageObjSetLineCap(                 FpdfPageobjectT page_object,                 uint line_cap             )` | `internal` | L1362 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_SetFillColor",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageObjSetFillColor(                 FpdfPageobjectT page_object,                 int R,                 int G,                 int B,                 int A             )` | `internal` | L1387 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_GetFillColor",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageObjGetFillColor(                 FpdfPageobjectT page_object,                 out int R,                 out int G,                 out int B,                 out int A             )` | `internal` | L1415 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_GetDashPhase",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageObjGetDashPhase(                 FpdfPageobjectT page_object,                 out float phase             )` | `internal` | L1440 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_SetDashPhase",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageObjSetDashPhase(                 FpdfPageobjectT page_object,                 float phase             )` | `internal` | L1462 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_GetDashCount",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFPageObjGetDashCount(FpdfPageobjectT page_object)` | `internal` | L1480 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_GetDashArray",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageObjGetDashArray(                 FpdfPageobjectT page_object,                 IntPtr dash_array,                 int dash_count             )` | `internal` | L1500 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_SetDashArray",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageObjSetDashArray(                 FpdfPageobjectT page_object,                 float[] dash_array,                 int dash_count,                 float phase             )` | `internal` | L1528 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPath_CountSegments",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFPathCountSegments(FpdfPageobjectT path)` | `internal` | L1548 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPath_GetPathSegment",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfPathsegmentT FPDFPathGetPathSegment(                 FpdfPageobjectT path,                 int index             )` | `internal` | L1566 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPathSegment_GetPoint",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPathSegmentGetPoint(                 FpdfPathsegmentT segment,                 out float x,                 out float y             )` | `internal` | L1589 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPathSegment_GetType",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPathSegmentGetType(FpdfPathsegmentT segment)` | `internal` | L1609 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPathSegment_GetClose",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFPathSegmentGetClose(FpdfPathsegmentT segment)` | `internal` | L1624 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPath_MoveTo",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPathMoveTo(FpdfPageobjectT path, float x, float y)` | `internal` | L1640 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPath_LineTo",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPathLineTo(FpdfPageobjectT path, float x, float y)` | `internal` | L1656 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPath_BezierTo",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPathBezierTo(                 FpdfPageobjectT path,                 float x1,                 float y1,                 float x2,                 float y2,                 float x3,                 float y3             )` | `internal` | L1680 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPath_Close",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPathClose(FpdfPageobjectT path)` | `internal` | L1704 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPath_SetDrawMode",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPathSetDrawMode(                 FpdfPageobjectT path,                 uint fillmode,                 int stroke             )` | `internal` | L1724 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPath_GetDrawMode",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPathGetDrawMode(                 FpdfPageobjectT path,                 out uint fillmode,                 out int stroke             )` | `internal` | L1748 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_NewTextObj",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfPageobjectT FPDFPageObjNewTextObj(                 FpdfDocumentT document,                 IntPtr font,                 float font_size             )` | `internal` | L1771 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_SetText",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFTextSetText(                 FpdfPageobjectT text_object,                 [MarshalAs(UnmanagedType.LPWStr)] string text             )` | `internal` | L1795 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_SetCharcodes",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFTextSetCharcodes(                 FpdfPageobjectT text_object,                 [MarshalAs(UnmanagedType.LPArray)] byte[] charcodes,                 uint count             )` | `internal` | L1818 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_LoadFont",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfFontT FPDFTextLoadFont(                 FpdfDocumentT document,                 [MarshalAs(UnmanagedType.LPArray)] byte[] data,                 uint size,                 uint font_type,                 bool cid             )` | `internal` | L1846 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_LoadStandardFont",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfFontT FPDFTextLoadStandardFont(                 FpdfDocumentT document,                 IntPtr font             )` | `internal` | L1870 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFTextObj_GetFontSize",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFTextObjGetFontSize(                 FpdfPageobjectT text,                 out float size             )` | `internal` | L1892 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFFont_Close",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDFFontClose(FpdfFontT font)` | `internal` | L1910 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_CreateTextObj",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfPageobjectT FPDFPageObjCreateTextObj(                 FpdfDocumentT document,                 FpdfFontT font,                 float font_size             )` | `internal` | L1929 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFTextObj_GetTextRenderMode",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFTextObjGetTextRenderMode(FpdfPageobjectT text)` | `internal` | L1948 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFTextObj_SetTextRenderMode",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFTextObjSetTextRenderMode(                 FpdfPageobjectT text,                 uint render_mode             )` | `internal` | L1967 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFTextObj_GetText",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFTextObjGetText(                 FpdfPageobjectT text_object,                 FpdfTextpageT text_page,                 out byte buffer,                 uint length             )` | `internal` | L1990 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFTextObj_GetRenderedBitmap",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfBitmapT FPDFTextObjGetRenderedBitmap(                 FpdfDocumentT document,                 FpdfPageT page,                 FpdfPageobjectT text_object,                 float scale             )` | `internal` | L2015 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFTextObj_GetFont",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfFontT FPDFTextObjGetFont(FpdfPageobjectT text)` | `internal` | L2035 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFFont_GetFamilyName",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern UIntPtr FPDFFontGetFamilyName(                 FpdfFontT font,                 out byte buffer,                 UIntPtr length             )` | `internal` | L2054 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFFont_GetBaseFontName",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern UIntPtr FPDFFontGetBaseFontName(                 FpdfFontT font,                 out byte buffer,                 UIntPtr length             )` | `internal` | L2077 |
| `method` | `[Obsolete(                 "PDFium 2024 API: FPDFFont_GetFontName has been replaced by FPDFFont_GetFamilyName. Retained for compatibility with older PDFium binaries."             )] #if NET7_0_OR_GREATER             [LibraryImport("pdfium", EntryPoint = "FPDFFont_GetFontName")]             [UnmanagedCallConv(                 CallConvs = new[]` | `internal` | L2089 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFFont_GetFontData",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFFontGetFontData(                 FpdfFontT font,                 [MarshalAs(UnmanagedType.LPArray)] byte[] buffer,                 [MarshalAs(UnmanagedType.I4)] uint buflen,                 [MarshalAs(UnmanagedType.I4)] out uint out_buflen             )` | `internal` | L2132 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFFont_GetIsEmbedded",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFFontGetIsEmbedded(FpdfFontT font)` | `internal` | L2152 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFFont_GetFlags",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFFontGetFlags(FpdfFontT font)` | `internal` | L2167 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFFont_GetWeight",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFFontGetWeight(FpdfFontT font)` | `internal` | L2182 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFFont_GetItalicAngle",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFFontGetItalicAngle(FpdfFontT font, out int angle)` | `internal` | L2198 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFFont_GetAscent",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFFontGetAscent(                 FpdfFontT font,                 float font_size,                 out float ascent             )` | `internal` | L2218 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFFont_GetDescent",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFFontGetDescent(                 FpdfFontT font,                 float font_size,                 out float descent             )` | `internal` | L2242 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFFont_GetGlyphWidth",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFFontGetGlyphWidth(                 FpdfFontT font,                 char glyph,                 float font_size,                 out float width             )` | `internal` | L2267 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFFont_GetGlyphPath",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfGlyphpathT FPDFFontGetGlyphPath(                 FpdfFontT font,                 char glyph,                 float font_size             )` | `internal` | L2291 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFGlyphPath_CountGlyphSegments",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFGlyphPathCountGlyphSegments(FpdfGlyphpathT glyphpath)` | `internal` | L2310 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFGlyphPath_GetGlyphPathSegment",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfPathsegmentT FPDFGlyphPathGetGlyphPathSegment(                 FpdfGlyphpathT glyphpath,                 int index             )` | `internal` | L2328 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFFormObj_CountObjects",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFFormObjCountObjects(FpdfPageobjectT form_object)` | `internal` | L2346 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFFormObj_GetObject",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfPageobjectT FPDFFormObjGetObject(                 FpdfPageobjectT form_object,                 uint index             )` | `internal` | L2364 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFFormObj_RemoveObject",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFFormObj_RemoveObject(                 FpdfPageobjectT form_object,                 FpdfPageobjectT page_object             )` | `internal` | L2385 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFImageObj_GetIccProfileDataDecoded",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFImageObj_GetIccProfileDataDecoded(                 FpdfPageobjectT image_object,                 FpdfPageT page,                 [Out] byte[] buffer,                 UIntPtr buflen,                 out UIntPtr out_buflen             )` | `internal` | L2414 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObjMark_GetParamFloatValue",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageObjMark_GetParamFloatValue(                 FpdfPageobjectmarkT mark,                 IntPtr key,                 out float out_value             )` | `internal` | L2440 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObjMark_SetFloatParam",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageObjMark_SetFloatParam(                 FpdfDocumentT document,                 FpdfPageobjectT page_object,                 FpdfPageobjectmarkT mark,                 IntPtr key,                 float value             )` | `internal` | L2466 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_AddExistingMark",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageObj_AddExistingMark(                 FpdfPageobjectT page_object,                 FpdfPageobjectmarkT mark             )` | `internal` | L2491 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_GetIsActive",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageObj_GetIsActive(                 FpdfPageobjectT page_object,                 [MarshalAs(UnmanagedType.Bool)] out bool active             )` | `internal` | L2513 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_GetMarkedContentID",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFPageObj_GetMarkedContentID(FpdfPageobjectT page_object)` | `internal` | L2531 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_GetRenderedFillPattern",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfBitmapT FPDFPageObj_GetRenderedFillPattern(                 FpdfDocumentT document,                 FpdfPageobjectT page_object             )` | `internal` | L2549 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_GetRenderedStrokePattern",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfBitmapT FPDFPageObj_GetRenderedStrokePattern(                 FpdfDocumentT document,                 FpdfPageobjectT page_object             )` | `internal` | L2570 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_SetIsActive",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageObj_SetIsActive(                 FpdfPageobjectT page_object,                 [MarshalAs(UnmanagedType.Bool)] bool active             )` | `internal` | L2592 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_TransformF",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageObj_TransformF(                 FpdfPageobjectT page_object,                 FSMatrix matrix             )` | `internal` | L2614 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_InsertObjectAtIndex",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPage_InsertObjectAtIndex(                 FpdfPageT page,                 FpdfPageobjectT page_object,                 UIntPtr index             )` | `internal` | L2637 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPath_GetBezierControlPoints",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPath_GetBezierControlPoints(                 FpdfPageobjectT path,                 UIntPtr index,                 FSPointF first_control_point,                 FSPointF second_control_point             )` | `internal` | L2662 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFTextObj_SetFontSize",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFTextObj_SetFontSize(                 FpdfPageobjectT text,                 float size             )` | `internal` | L2686 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_SetPositions",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFText_SetPositions(                 FpdfPageobjectT text_object,                 float[] positions,                 UIntPtr count             )` | `internal` | L2712 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_Flatten",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFPageFlatten(FpdfPageT page, uint nFlag)` | `internal` | L17 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFDOC_InitFormFillEnvironment",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfFormHandleT FPDFDOC_InitFormFillEnvironment(                 FpdfDocumentT document,                 FpdfFormFillInfo formInfo             )` | `internal` | L31 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFDOC_ExitFormFillEnvironment",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDFDOC_ExitFormFillEnvironment(FpdfFormHandleT hHandle)` | `internal` | L49 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_OnAfterLoadPage",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FORM_OnAfterLoadPage(                 FpdfPageT page,                 FpdfFormHandleT hHandle             )` | `internal` | L67 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_OnBeforeClosePage",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FORM_OnBeforeClosePage(                 FpdfPageT page,                 FpdfFormHandleT hHandle             )` | `internal` | L88 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_DoDocumentJSAction",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FORM_DoDocumentJSAction(FpdfFormHandleT hHandle)` | `internal` | L106 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_DoDocumentOpenAction",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FORM_DoDocumentOpenAction(FpdfFormHandleT hHandle)` | `internal` | L121 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_DoDocumentAAction",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FORM_DoDocumentAAction(                 FpdfFormHandleT hHandle,                 uint aaType             )` | `internal` | L139 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_DoPageAAction",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FORM_DoPageAAction(                 FpdfPageT page,                 FpdfFormHandleT hHandle,                 uint aaType             )` | `internal` | L161 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_OnMouseMove",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FORM_OnMouseMove(                 FpdfFormHandleT hHandle,                 FpdfPageT page,                 int modifier,                 double page_x,                 double page_y             )` | `internal` | L187 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_OnMouseWheel",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FORM_OnMouseWheel(                 FpdfFormHandleT hHandle,                 FpdfPageT page,                 int modifier,                 FSPointF page_coord,                 int delta_x,                 int delta_y             )` | `internal` | L216 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_OnFocus",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FORM_OnFocus(                 FpdfFormHandleT hHandle,                 FpdfPageT page,                 int modifier,                 double page_x,                 double page_y             )` | `internal` | L245 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_OnLButtonDown",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FORM_OnLButtonDown(                 FpdfFormHandleT hHandle,                 FpdfPageT page,                 int modifier,                 double page_x,                 double page_y             )` | `internal` | L273 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_OnRButtonDown",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FORM_OnRButtonDown(                 FpdfFormHandleT hHandle,                 FpdfPageT page,                 int modifier,                 double page_x,                 double page_y             )` | `internal` | L301 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_OnLButtonUp",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FORM_OnLButtonUp(                 FpdfFormHandleT hHandle,                 FpdfPageT page,                 int modifier,                 double page_x,                 double page_y             )` | `internal` | L329 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_OnRButtonUp",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FORM_OnRButtonUp(                 FpdfFormHandleT hHandle,                 FpdfPageT page,                 int modifier,                 double page_x,                 double page_y             )` | `internal` | L357 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_OnLButtonDoubleClick",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FORM_OnLButtonDoubleClick(                 FpdfFormHandleT hHandle,                 FpdfPageT page,                 int modifier,                 double page_x,                 double page_y             )` | `internal` | L385 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_OnKeyDown",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FORM_OnKeyDown(                 FpdfFormHandleT hHandle,                 FpdfPageT page,                 uint nKeyCode,                 uint modifier             )` | `internal` | L412 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_OnKeyUp",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FORM_OnKeyUp(                 FpdfFormHandleT hHandle,                 FpdfPageT page,                 uint nKeyCode,                 uint modifier             )` | `internal` | L438 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_OnChar",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FORM_OnChar(                 FpdfFormHandleT hHandle,                 FpdfPageT page,                 int nChar,                 uint modifier             )` | `internal` | L464 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_GetFocusedText",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FORM_GetFocusedText(                 FpdfFormHandleT hHandle,                 FpdfPageT page,                 out byte buffer,                 uint buflen             )` | `internal` | L489 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_GetSelectedText",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FORM_GetSelectedText(                 FpdfFormHandleT hHandle,                 FpdfPageT page,                 out byte buffer,                 uint buflen             )` | `internal` | L514 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_ReplaceAndKeepSelection",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FORM_ReplaceAndKeepSelection(                 FpdfFormHandleT hHandle,                 FpdfPageT page,                 [MarshalAs(UnmanagedType.LPWStr)] string wsText             )` | `internal` | L542 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_ReplaceSelection",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FORM_ReplaceSelection(                 FpdfFormHandleT hHandle,                 FpdfPageT page,                 [MarshalAs(UnmanagedType.LPWStr)] string wsText             )` | `internal` | L569 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_SelectAllText",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FORM_SelectAllText(FpdfFormHandleT hHandle, FpdfPageT page)` | `internal` | L592 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_CanUndo",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FORM_CanUndo(FpdfFormHandleT hHandle, FpdfPageT page)` | `internal` | L608 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_CanRedo",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FORM_CanRedo(FpdfFormHandleT hHandle, FpdfPageT page)` | `internal` | L624 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_Undo",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FORM_Undo(FpdfFormHandleT hHandle, FpdfPageT page)` | `internal` | L640 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_Redo",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FORM_Redo(FpdfFormHandleT hHandle, FpdfPageT page)` | `internal` | L656 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_ForceToKillFocus",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FORM_ForceToKillFocus(FpdfFormHandleT hHandle)` | `internal` | L672 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_GetFocusedAnnot",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FORM_GetFocusedAnnot(                 FpdfFormHandleT handle,                 out int page_index,                 FpdfAnnotationT annot             )` | `internal` | L692 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_SetFocusedAnnot",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FORM_SetFocusedAnnot(                 FpdfFormHandleT handle,                 FpdfAnnotationT annot             )` | `internal` | L715 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_HasFormFieldAtPoint",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFPageHasFormFieldAtPoint(                 FpdfFormHandleT hHandle,                 FpdfPageT page,                 double page_x,                 double page_y             )` | `internal` | L738 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_FormFieldZOrderAtPoint",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFPageFormFieldZOrderAtPoint(                 FpdfFormHandleT hHandle,                 FpdfPageT page,                 double page_x,                 double page_y             )` | `internal` | L763 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_SetFormFieldHighlightColor",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDF_SetFormFieldHighlightColor(                 FpdfFormHandleT hHandle,                 int fieldType,                 int color             )` | `internal` | L787 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_SetFormFieldHighlightAlpha",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDF_SetFormFieldHighlightAlpha(                 FpdfFormHandleT hHandle,                 byte alpha             )` | `internal` | L809 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_RemoveFormFieldHighlight",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDF_RemoveFormFieldHighlight(FpdfFormHandleT hHandle)` | `internal` | L827 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_FFLDraw",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDF_FFLDraw(                 FpdfFormHandleT hHandle,                 FpdfBitmapT bitmap,                 FpdfPageT page,                 int start_x,                 int start_y,                 int size_x,                 int size_y,                 uint rotate,                 FpdfRenderFlags flags             )` | `internal` | L852 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_GetFormType",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDF_GetFormType(FpdfDocumentT document)` | `internal` | L877 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_SetIndexSelected",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FORM_SetIndexSelected(                 FpdfFormHandleT hHandle,                 FpdfPageT page,                 int index,                 int selected             )` | `internal` | L898 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_IsIndexSelected",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FORM_IsIndexSelected(                 FpdfFormHandleT hHandle,                 FpdfPageT page,                 int index             )` | `internal` | L923 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_LoadXFA",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDF_LoadXFA(FpdfDocumentT document)` | `internal` | L943 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_GetTextDirection",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FORM_GetTextDirection(                 FpdfFormHandleT handle,                 FpdfAnnotationT annot             )` | `internal` | L960 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FORM_SetTextDirection",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FORM_SetTextDirection(                 FpdfFormHandleT handle,                 FpdfAnnotationT annot,                 int direction             )` | `internal` | L983 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFDoc_GetJavaScriptActionCount",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFDocGetJavaScriptActionCount(FpdfDocumentT document)` | `internal` | L17 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFDoc_GetJavaScriptAction",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfJavascriptActionT FPDFDocGetJavaScriptAction(                 FpdfDocumentT document,                 int index             )` | `internal` | L35 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFDoc_CloseJavaScriptAction",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDFDocCloseJavaScriptAction(                 FpdfJavascriptActionT javascript             )` | `internal` | L55 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFJavaScriptAction_GetName",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFJavaScriptActionGetName(                 FpdfJavascriptActionT javascript,                 ref byte buffer,                 uint buflen             )` | `internal` | L76 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFJavaScriptAction_GetScript",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFJavaScriptActionGetScript(                 FpdfJavascriptActionT javascript,                 ref byte buffer,                 uint buflen             )` | `internal` | L99 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_ImportPagesByIndex",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDF_ImportPagesByIndex(                 FpdfDocumentT dest_doc,                 FpdfDocumentT src_doc,                 int[] page_indices,                 uint length,                 int index             )` | `internal` | L28 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_ImportPages",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDF_ImportPages(                 FpdfDocumentT dest_doc,                 FpdfDocumentT src_doc,                 IntPtr pagerange,                 int index             )` | `internal` | L55 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_ImportNPagesToOne",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfDocumentT FPDF_ImportNPagesToOne(                 FpdfDocumentT src_doc,                 float output_width,                 float output_height,                 uint num_pages_on_x_axis,                 uint num_pages_on_y_axis             )` | `internal` | L81 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_NewXObjectFromPage",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfXobjectT FPDF_NewXObjectFromPage(                 FpdfDocumentT dest_doc,                 FpdfDocumentT src_doc,                 int src_page_index             )` | `internal` | L106 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_CloseXObject",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDF_CloseXObject(FpdfXobjectT xobject)` | `internal` | L125 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_NewFormObjectFromXObject",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfPageobjectT FPDF_NewFormObjectFromXObject(                 FpdfXobjectT xobject             )` | `internal` | L142 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_CopyViewerPreferences",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDF_CopyViewerPreferences(                 FpdfDocumentT dest_doc,                 FpdfDocumentT src_doc             )` | `internal` | L163 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_RenderPageBitmapWithColorScheme_Start",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDF_RenderPageBitmapWithColorSchemeStart(                 FpdfBitmapT bitmap,                 FpdfPageT page,                 int start_x,                 int start_y,                 int size_x,                 int size_y,                 int rotate,                 int flags,                 FpdfColorScheme color_scheme,                 IFSdkPause pause             )` | `internal` | L29 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_RenderPageBitmap_Start",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDF_RenderPageBitmapStart(                 FpdfBitmapT bitmap,                 FpdfPageT page,                 int start_x,                 int start_y,                 int size_x,                 int size_y,                 int rotate,                 int flags,                 IFSdkPause pause             )` | `internal` | L65 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_RenderPage_Continue",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDF_RenderPageContinue(FpdfPageT page, IFSdkPause pause)` | `internal` | L90 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_RenderPage_Close",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDF_RenderPageClose(FpdfPageT page)` | `internal` | L105 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_SaveAsCopy",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDF_SaveAsCopy(                 FpdfDocumentT document,                 [MarshalAs(UnmanagedType.LPStruct)] FPDF_FILEWRITE pFileWrite,                 [MarshalAs(UnmanagedType.I4)] int flags             )` | `internal` | L24 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_SaveWithVersion",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDF_SaveWithVersion(                 FpdfDocumentT document,                 [MarshalAs(UnmanagedType.LPStruct)] FPDF_FILEWRITE pFileWrite,                 [MarshalAs(UnmanagedType.I4)] int flags,                 int fileVersion             )` | `internal` | L49 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_GetCharIndexFromTextIndex",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFTextGetCharIndexFromTextIndex(                 FpdfTextpageT text_page,                 int nTextIndex             )` | `internal` | L20 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_GetTextIndexFromCharIndex",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFTextGetTextIndexFromCharIndex(                 FpdfTextpageT text_page,                 int nCharIndex             )` | `internal` | L41 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_GetSignatureCount",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDF_GetSignatureCount(FpdfDocumentT document)` | `internal` | L17 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_GetSignatureObject",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfSignatureT FPDF_GetSignatureObject(                 FpdfDocumentT document,                 int index             )` | `internal` | L35 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFSignatureObj_GetContents",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFSignatureObjGetContents(                 FpdfSignatureT signature,                 out byte buffer,                 uint length             )` | `internal` | L57 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFSignatureObj_GetByteRange",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFSignatureObjGetByteRange(                 FpdfSignatureT signature,                 [Out] int[] buffer,                 uint length             )` | `internal` | L84 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFSignatureObj_GetSubFilter",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFSignatureObjGetSubFilter(                 FpdfSignatureT signature,                 out byte buffer,                 uint length             )` | `internal` | L107 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFSignatureObj_GetReason",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFSignatureObjGetReason(                 FpdfSignatureT signature,                 out byte buffer,                 uint length             )` | `internal` | L130 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFSignatureObj_GetTime",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFSignatureObjGetTime(                 FpdfSignatureT signature,                 out byte buffer,                 uint length             )` | `internal` | L153 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFSignatureObj_GetDocMDPPermission",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFSignatureObjGetDocMDPPermission(                 FpdfSignatureT signature             )` | `internal` | L174 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_StructTree_GetForPage",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfStructtreeT FPDF_StructTreeGetForPage(FpdfPageT page)` | `internal` | L22 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_StructTree_Close",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDF_StructTreeClose(FpdfStructtreeT struct_tree)` | `internal` | L37 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_StructTree_CountChildren",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDF_StructTreeCountChildren(FpdfStructtreeT struct_tree)` | `internal` | L52 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_StructTree_GetChildAtIndex",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfStructelementT FPDF_StructTreeGetChildAtIndex(                 FpdfStructtreeT struct_tree,                 int index             )` | `internal` | L70 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_StructElement_GetAltText",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDF_StructElementGetAltText(                 FpdfStructelementT struct_element,                 out byte buffer,                 uint buflen             )` | `internal` | L92 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_StructElement_GetActualText",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDF_StructElementGetActualText(                 FpdfStructelementT struct_element,                 out byte buffer,                 uint buflen             )` | `internal` | L115 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_StructElement_GetID",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDF_StructElementGetID(                 FpdfStructelementT struct_element,                 out byte buffer,                 uint buflen             )` | `internal` | L138 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_StructElement_GetExpansion",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDF_StructElementGetExpansion(                 FpdfStructelementT struct_element,                 out byte buffer,                 uint buflen             )` | `internal` | L160 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_StructElement_GetLang",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDF_StructElementGetLang(                 FpdfStructelementT struct_element,                 out byte buffer,                 uint buflen             )` | `internal` | L183 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_StructElement_GetStringAttribute",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDF_StructElementGetStringAttribute(                 FpdfStructelementT struct_element,                 IntPtr attr_name,                 out byte buffer,                 uint buflen             )` | `internal` | L207 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_StructElement_GetMarkedContentID",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDF_StructElementGetMarkedContentID(                 FpdfStructelementT struct_element             )` | `internal` | L229 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_StructElement_GetType",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDF_StructElementGetType(                 FpdfStructelementT struct_element,                 out byte buffer,                 uint buflen             )` | `internal` | L250 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_StructElement_GetObjType",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDF_StructElementGetObjType(                 FpdfStructelementT struct_element,                 out byte buffer,                 uint buflen             )` | `internal` | L273 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_StructElement_GetTitle",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDF_StructElementGetTitle(                 FpdfStructelementT struct_element,                 out byte buffer,                 uint buflen             )` | `internal` | L296 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_StructElement_CountChildren",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDF_StructElementCountChildren(                 FpdfStructelementT struct_element             )` | `internal` | L317 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_StructElement_GetChildAtIndex",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfStructelementT FPDF_StructElementGetChildAtIndex(                 FpdfStructelementT struct_element,                 int index             )` | `internal` | L337 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_StructElement_GetChildMarkedContentID",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDF_StructElementGetChildMarkedContentID(                 FpdfStructelementT struct_element,                 int index             )` | `internal` | L358 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_StructElement_GetParent",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfStructelementT FPDF_StructElementGetParent(                 FpdfStructelementT struct_element             )` | `internal` | L378 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_StructElement_GetAttributeCount",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDF_StructElementGetAttributeCount(                 FpdfStructelementT struct_element             )` | `internal` | L397 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_StructElement_GetAttributeAtIndex",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfStructelementAttrT FPDF_StructElementGetAttributeAtIndex(                 FpdfStructelementT struct_element,                 int index             )` | `internal` | L417 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_StructElement_Attr_GetCount",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDF_StructElementAttrGetCount(                 FpdfStructelementAttrT struct_attribute             )` | `internal` | L437 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_StructElement_Attr_GetName",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDF_StructElementAttrGetName(                 FpdfStructelementAttrT struct_attribute,                 int index,                 [Out] byte[] buffer,                 uint buflen,                 out uint out_buflen             )` | `internal` | L465 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_StructElement_Attr_GetValue",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfStructelementAttrValueT FPDF_StructElement_Attr_GetValue(                 FpdfStructelementAttrT struct_attribute,                 IntPtr name             )` | `internal` | L489 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_StructElement_Attr_CountChildren",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDF_StructElement_Attr_CountChildren(                 FpdfStructelementAttrValueT value             )` | `internal` | L509 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_StructElement_Attr_GetChildAtIndex",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfStructelementAttrValueT FPDF_StructElement_Attr_GetChildAtIndex(                 FpdfStructelementAttrValueT value,                 int index             )` | `internal` | L529 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_StructElement_Attr_GetType",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDF_StructElementAttrGetType_Value(                 FpdfStructelementAttrValueT value             )` | `internal` | L549 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_StructElement_Attr_GetBooleanValue",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDF_StructElementAttrGetBooleanValue_Value(                 FpdfStructelementAttrValueT value,                 out int out_value             )` | `internal` | L570 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_StructElement_Attr_GetNumberValue",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDF_StructElementAttrGetNumberValue_Value(                 FpdfStructelementAttrValueT value,                 out float out_value             )` | `internal` | L592 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_StructElement_Attr_GetStringValue",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDF_StructElementAttrGetStringValue_Value(                 FpdfStructelementAttrValueT value,                 [MarshalAs(UnmanagedType.LPArray)] byte[] buffer,                 uint buflen,                 out uint out_buflen             )` | `internal` | L620 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_StructElement_Attr_GetBlobValue",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDF_StructElementAttrGetBlobValue_Value(                 FpdfStructelementAttrValueT value,                 [MarshalAs(UnmanagedType.LPArray)] byte[] buffer,                 uint buflen,                 out uint out_buflen             )` | `internal` | L650 |
| `method` | `[Obsolete("PDFium 2026: FPDF_StructElement_Attr_GetType by name is replaced by value-based API. Retained for compatibility.")] #if NET7_0_OR_GREATER             [LibraryImport("pdfium", EntryPoint = "FPDF_StructElement_Attr_GetType")]             [UnmanagedCallConv(                 CallConvs = new[]` | `internal` | L663 |
| `method` | `[Obsolete("PDFium 2026: FPDF_StructElement_Attr_GetBooleanValue by name is replaced by value-based API. Retained for compatibility.")] #if NET7_0_OR_GREATER             [LibraryImport("pdfium", EntryPoint = "FPDF_StructElement_Attr_GetBooleanValue")]             [UnmanagedCallConv(                 CallConvs = new[]` | `internal` | L685 |
| `method` | `[Obsolete("PDFium 2026: FPDF_StructElement_Attr_GetNumberValue by name is replaced by value-based API. Retained for compatibility.")] #if NET7_0_OR_GREATER             [LibraryImport("pdfium", EntryPoint = "FPDF_StructElement_Attr_GetNumberValue")]             [UnmanagedCallConv(                 CallConvs = new[]` | `internal` | L710 |
| `method` | `[Obsolete("PDFium 2026: FPDF_StructElement_Attr_GetStringValue by name is replaced by value-based API. Retained for compatibility.")] #if NET7_0_OR_GREATER             [LibraryImport("pdfium", EntryPoint = "FPDF_StructElement_Attr_GetStringValue")]             [UnmanagedCallConv(                 CallConvs = new[]` | `internal` | L735 |
| `method` | `[Obsolete("PDFium 2026: FPDF_StructElement_Attr_GetBlobValue by name is replaced by value-based API. Retained for compatibility.")] #if NET7_0_OR_GREATER             [LibraryImport("pdfium", EntryPoint = "FPDF_StructElement_Attr_GetBlobValue")]             [UnmanagedCallConv(                 CallConvs = new[]` | `internal` | L768 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_StructElement_GetMarkedContentIdCount",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDF_StructElementGetMarkedContentIdCount(                 FpdfStructelementT struct_element             )` | `internal` | L810 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_StructElement_GetMarkedContentIdAtIndex",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDF_StructElementGetMarkedContentIdAtIndex(                 FpdfStructelementT struct_element,                 int index             )` | `internal` | L830 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_GetDefaultTTFMap",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern IntPtr FPDF_GetDefaultTTFMap()` | `internal` | L19 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_AddInstalledFont",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDF_AddInstalledFont(                 IntPtr mapper,                 IntPtr face,                 uint charset             )` | `internal` | L38 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_SetSystemFontInfo",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDF_SetSystemFontInfo(IntPtr pFontInfo)` | `internal` | L57 |
| `method` | `[DllImport("pdfium", EntryPoint = "FPDF_GetDefaultSystemFontInfo")]             internal static extern IntPtr FPDF_GetDefaultSystemFontInfo()` | `internal` | L69 |
| `method` | `[DllImport("pdfium", EntryPoint = "FPDF_FreeDefaultSystemFontInfo")]             internal static extern void FPDF_FreeDefaultSystemFontInfo(IntPtr pFontInfo)` | `internal` | L77 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_GetDefaultTTFMapCount",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern UIntPtr FPDF_GetDefaultTTFMapCount()` | `internal` | L88 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_GetDefaultTTFMapEntry",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern IntPtr FPDF_GetDefaultTTFMapEntry(UIntPtr index)` | `internal` | L103 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_LoadPage",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfTextpageT FPDFTextLoadPage(FpdfPageT page)` | `internal` | L21 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_ClosePage",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDFTextClosePage(FpdfTextpageT text_page)` | `internal` | L36 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_CountChars",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFTextCountChars(FpdfTextpageT text_page)` | `internal` | L51 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_GetUnicode",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFTextGetUnicode(FpdfTextpageT text_page, int index)` | `internal` | L66 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_IsGenerated",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFTextIsGenerated(FpdfTextpageT text_page, int index)` | `internal` | L81 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_IsHyphen",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFTextIsHyphen(FpdfTextpageT text_page, int index)` | `internal` | L96 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_HasUnicodeMapError",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFTextHasUnicodeMapError(                 FpdfTextpageT text_page,                 int index             )` | `internal` | L114 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_GetFontSize",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern double FPDFTextGetFontSize(FpdfTextpageT text_page, int index)` | `internal` | L132 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_GetFontInfo",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFTextGetFontInfo(                 FpdfTextpageT text_page,                 int index,                 byte[] buffer,                 uint buflen,                 out int flags             )` | `internal` | L157 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_GetFontWeight",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFTextGetFontWeight(FpdfTextpageT text_page, int index)` | `internal` | L178 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_GetTextObject",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfPageobjectT FPDFText_GetTextObject(                 FpdfTextpageT text_page,                 int index             )` | `internal` | L196 |
| `method` | `[Obsolete(                 "PDFium 2026: FPDFText_GetTextRenderMode is no longer in PDFium public headers. Use FPDFText_GetTextObject and FPDFTextObj_GetTextRenderMode instead."             )] #if NET7_0_OR_GREATER             [LibraryImport("pdfium", EntryPoint = "FPDFText_GetTextRenderMode")]             [UnmanagedCallConv(                 CallConvs = new[]` | `internal` | L207 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_GetFillColor",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFTextGetFillColor(                 FpdfTextpageT text_page,                 int index,                 out uint R,                 out uint G,                 out uint B,                 out uint A             )` | `internal` | L246 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_GetStrokeColor",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFTextGetStrokeColor(                 FpdfTextpageT text_page,                 int index,                 out uint R,                 out uint G,                 out uint B,                 out uint A             )` | `internal` | L276 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_GetCharAngle",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern float FPDFTextGetCharAngle(FpdfTextpageT text_page, int index)` | `internal` | L298 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_GetCharBox",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFTextGetCharBox(                 FpdfTextpageT text_page,                 int index,                 out double left,                 out double right,                 out double bottom,                 out double top             )` | `internal` | L321 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_GetLooseCharBox",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFTextGetLooseCharBox(                 FpdfTextpageT text_page,                 int index,                 FSRectF rect             )` | `internal` | L348 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_GetMatrix",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFTextGetMatrix(                 FpdfTextpageT text_page,                 int index,                 FSMatrix matrix             )` | `internal` | L372 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_GetCharOrigin",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFTextGetCharOrigin(                 FpdfTextpageT text_page,                 int index,                 out double x,                 out double y             )` | `internal` | L397 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_GetCharIndexAtPos",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFTextGetCharIndexAtPos(                 FpdfTextpageT text_page,                 double x,                 double y,                 double xTolerance,                 double yTolerance             )` | `internal` | L423 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_GetText",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFTextGetText(                 FpdfTextpageT text_page,                 int start_index,                 int count,                 [MarshalAs(UnmanagedType.LPArray)] byte[] result             )` | `internal` | L449 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_CountRects",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFTextCountRects(                 FpdfTextpageT text_page,                 int start_index,                 int count             )` | `internal` | L473 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_GetRect",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFTextGetRect(                 FpdfTextpageT text_page,                 int rect_index,                 out double left,                 out double top,                 out double right,                 out double bottom             )` | `internal` | L500 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_GetBoundedText",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFTextGetBoundedText(                 FpdfTextpageT text_page,                 double left,                 double top,                 double right,                 double bottom,                 out byte buffer,                 uint buflen             )` | `internal` | L530 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_FindStart",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfSchhandleT FPDFTextFindStart(                 FpdfTextpageT text_page,                 [MarshalAs(UnmanagedType.LPWStr)] string findwhat,                 uint flags,                 int start_index             )` | `internal` | L562 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_FindNext",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFTextFindNext(FpdfSchhandleT handle)` | `internal` | L583 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_FindPrev",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFTextFindPrev(FpdfSchhandleT handle)` | `internal` | L599 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_GetSchResultIndex",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFTextGetSchResultIndex(FpdfSchhandleT handle)` | `internal` | L614 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_GetSchCount",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFTextGetSchCount(FpdfSchhandleT handle)` | `internal` | L629 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFText_FindClose",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDFTextFindClose(FpdfSchhandleT handle)` | `internal` | L644 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFLink_LoadWebLinks",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfPagelinkT FPDFLinkLoadWebLinks(FpdfTextpageT text_page)` | `internal` | L659 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFLink_CountWebLinks",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFLinkCountWebLinks(FpdfPagelinkT link_page)` | `internal` | L674 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFLink_GetURL",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFLinkGetURL(                 FpdfPagelinkT link_page,                 int link_index,                 out byte buffer,                 uint buflen             )` | `internal` | L694 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFLink_CountRects",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFLinkCountRects(FpdfPagelinkT link_page, int link_index)` | `internal` | L714 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFLink_GetRect",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFLinkGetRect(                 FpdfPagelinkT link_page,                 int link_index,                 int rect_index,                 out double left,                 out double top,                 out double right,                 out double bottom             )` | `internal` | L738 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFLink_GetTextRange",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFLinkGetTextRange(                 FpdfPagelinkT link_page,                 int link_index,                 out int start_char_index,                 out int char_count             )` | `internal` | L767 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFLink_CloseWebLinks",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDFLinkCloseWebLinks(FpdfPagelinkT link_page)` | `internal` | L787 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_GetDecodedThumbnailData",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFPageGetDecodedThumbnailData(                 FpdfPageT page,                 out byte buffer,                 uint buflen             )` | `internal` | L21 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_GetRawThumbnailData",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFPageGetRawThumbnailData(                 FpdfPageT page,                 out byte buffer,                 uint buflen             )` | `internal` | L44 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_GetThumbnailAsBitmap",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfBitmapT FPDFPageGetThumbnailAsBitmap(FpdfPageT page)` | `internal` | L63 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_SetMediaBox",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDFPageSetMediaBox(                 FpdfPageT page,                 float left,                 float bottom,                 float right,                 float top             )` | `internal` | L23 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_SetCropBox",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDFPageSetCropBox(                 FpdfPageT page,                 float left,                 float bottom,                 float right,                 float top             )` | `internal` | L50 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_SetBleedBox",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDFPageSetBleedBox(                 FpdfPageT page,                 float left,                 float bottom,                 float right,                 float top             )` | `internal` | L77 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_SetTrimBox",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDFPageSetTrimBox(                 FpdfPageT page,                 float left,                 float bottom,                 float right,                 float top             )` | `internal` | L104 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_SetArtBox",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDFPageSetArtBox(                 FpdfPageT page,                 float left,                 float bottom,                 float right,                 float top             )` | `internal` | L131 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_GetMediaBox",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageGetMediaBox(                 FpdfPageT page,                 out float left,                 out float bottom,                 out float right,                 out float top             )` | `internal` | L159 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_GetCropBox",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageGetCropBox(                 FpdfPageT page,                 out float left,                 out float bottom,                 out float right,                 out float top             )` | `internal` | L187 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_GetBleedBox",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageGetBleedBox(                 FpdfPageT page,                 out float left,                 out float bottom,                 out float right,                 out float top             )` | `internal` | L215 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_GetTrimBox",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageGetTrimBox(                 FpdfPageT page,                 out float left,                 out float bottom,                 out float right,                 out float top             )` | `internal` | L243 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_GetArtBox",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageGetArtBox(                 FpdfPageT page,                 out float left,                 out float bottom,                 out float right,                 out float top             )` | `internal` | L271 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_TransFormWithClip",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDFPageTransFormWithClip(                 FpdfPageT page,                 FSMatrix matrix,                 FSRectF clipRect             )` | `internal` | L297 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_TransformClipPath",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDFPageObjTransformClipPath(                 FpdfPageobjectT page_object,                 double a,                 double b,                 double c,                 double d,                 double e,                 double f             )` | `internal` | L324 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPageObj_GetClipPath",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfClippathT FPDFPageObjGetClipPath(                 FpdfPageobjectT page_object             )` | `internal` | L349 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFClipPath_CountPaths",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFClipPathCountPaths(FpdfClippathT clip_path)` | `internal` | L366 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFClipPath_CountPathSegments",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFClipPathCountPathSegments(                 FpdfClippathT clip_path,                 int path_index             )` | `internal` | L384 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFClipPath_GetPathSegment",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfPathsegmentT FPDFClipPathGetPathSegment(                 FpdfClippathT clip_path,                 int path_index,                 int segment_index             )` | `internal` | L406 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_CreateClipPath",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfClippathT FPDF_CreateClipPath(                 float left,                 float bottom,                 float right,                 float top             )` | `internal` | L430 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_DestroyClipPath",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDF_DestroyClipPath(FpdfClippathT clipPath)` | `internal` | L450 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFPage_InsertClipPath",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDFPageInsertClipPath(                 FpdfPageT page,                 FpdfClippathT clipPath             )` | `internal` | L468 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_InitLibraryWithConfig",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDF_InitLibraryWithConfig(FpdfLibraryConfig config)` | `internal` | L23 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_InitLibrary",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDF_InitLibrary()` | `internal` | L38 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_DestroyLibrary",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDF_DestroyLibrary()` | `internal` | L53 |
| `method` | `[DllImport("pdfium", CallingConvention = CallingConvention.Cdecl)]             [Obsolete("Pdfium API removed FPDF_AddRef")]             internal static extern void FPDF_AddRef()` | `internal` | L69 |
| `method` | `[DllImport("pdfium", CallingConvention = CallingConvention.Cdecl)]             [Obsolete("Pdfium API removed FPDF_Release")]             internal static extern void FPDF_Release()` | `internal` | L82 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_SetSandBoxPolicy",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDF_SetSandBoxPolicy(uint policy, bool enable)` | `internal` | L97 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_LoadDocument",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfDocumentT FPDF_LoadDocument(                 IntPtr file_path,                 IntPtr password             )` | `internal` | L115 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_LoadMemDocument",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfDocumentT FPDF_LoadMemDocument(                 [MarshalAs(UnmanagedType.LPArray)] byte[] data_buf,                 int size,                 IntPtr password             )` | `internal` | L139 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_LoadMemDocument64",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfDocumentT FPDF_LoadMemDocument64(                 [MarshalAs(UnmanagedType.LPArray)] byte[] data_buf,                 int size,                 IntPtr password             )` | `internal` | L165 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_LoadCustomDocument",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfDocumentT FPDF_LoadCustomDocument(                 [MarshalAs(UnmanagedType.LPStruct)] FPDF_FILEACCESS pFileAccess,                 IntPtr password             )` | `internal` | L187 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_GetFileVersion",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDF_GetFileVersion(FpdfDocumentT doc, out int fileVersion)` | `internal` | L209 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_GetLastError",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDF_GetLastError()` | `internal` | L224 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_DocumentHasValidCrossReferenceTable",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDF_DocumentHasValidCrossReferenceTable(                 FpdfDocumentT document             )` | `internal` | L242 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_GetTrailerEnds",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDF_GetTrailerEnds(                 FpdfDocumentT document,                 out uint buffer,                 uint length             )` | `internal` | L263 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_GetDocPermissions",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDF_GetDocPermissions(FpdfDocumentT document)` | `internal` | L282 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_GetDocUserPermissions",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDF_GetDocUserPermissions(FpdfDocumentT document)` | `internal` | L297 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_GetSecurityHandlerRevision",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDF_GetSecurityHandlerRevision(FpdfDocumentT document)` | `internal` | L312 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_GetPageCount",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDF_GetPageCount(FpdfDocumentT document)` | `internal` | L327 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_LoadPage",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfPageT FPDF_LoadPage(FpdfDocumentT document, int page_index)` | `internal` | L342 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_GetPageWidthF",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern float FPDF_GetPageWidthF(FpdfPageT page)` | `internal` | L357 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_GetPageWidth",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern double FPDF_GetPageWidth(FpdfPageT page)` | `internal` | L372 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_GetPageHeightF",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern float FPDF_GetPageHeightF(FpdfPageT page)` | `internal` | L387 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_GetPageHeight",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern double FPDF_GetPageHeight(FpdfPageT page)` | `internal` | L402 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_GetPageBoundingBox",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDF_GetPageBoundingBox(FpdfPageT page, FSRectF rect)` | `internal` | L421 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_GetPageSizeByIndexF",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDF_GetPageSizeByIndexF(                 FpdfDocumentT document,                 int page_index,                 FSSizeF size             )` | `internal` | L441 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_GetPageSizeByIndex",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDF_GetPageSizeByIndex(                 FpdfDocumentT document,                 int page_index,                 out double width,                 out double height             )` | `internal` | L465 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_RenderPage",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDF_RenderPage(                 IntPtr dc,                 FpdfPageT page,                 int start_x,                 int start_y,                 int size_x,                 int size_y,                 uint rotate,                 FpdfRenderFlags flags             )` | `internal` | L494 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_RenderPageBitmap",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDF_RenderPageBitmap(                 FpdfBitmapT bitmap,                 FpdfPageT page,                 int start_x,                 int start_y,                 int size_x,                 int size_y,                 uint rotate,                 FpdfRenderFlags flags             )` | `internal` | L527 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_RenderPageBitmapWithMatrix",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDF_RenderPageBitmapWithMatrix(                 FpdfBitmapT bitmap,                 FpdfPageT page,                 FSMatrix matrix,                 FSRectF clipping,                 FpdfRenderFlags flags             )` | `internal` | L557 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_ClosePage",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDF_ClosePage(FpdfPageT page)` | `internal` | L578 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_CloseDocument",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDF_CloseDocument(FpdfDocumentT document)` | `internal` | L593 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_DeviceToPage",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDF_DeviceToPage(                 FpdfPageT page,                 int start_x,                 int start_y,                 int size_x,                 int size_y,                 uint rotate,                 int device_x,                 int device_y,                 out double page_x,                 out double page_y             )` | `internal` | L620 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_PageToDevice",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDF_PageToDevice(                 FpdfPageT page,                 int start_x,                 int start_y,                 int size_x,                 int size_y,                 uint rotate,                 double page_x,                 double page_y,                 out int device_x,                 out int device_y             )` | `internal` | L658 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFBitmap_Create",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfBitmapT FPDFBitmapCreate(int width, int height, int alpha)` | `internal` | L684 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFBitmap_CreateEx",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfBitmapT FPDFBitmapCreateEx(                 int width,                 int height,                 int format,                 IntPtr first_scan,                 int stride             )` | `internal` | L705 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFBitmap_GetFormat",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDFBitmapGetFormat(FpdfBitmapT bitmap)` | `internal` | L726 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFBitmap_FillRect",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDFBitmapFillRect(                 FpdfBitmapT bitmap,                 int left,                 int top,                 int width,                 int height,                 int color             )` | `internal` | L748 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFBitmap_GetBuffer",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern IntPtr FPDFBitmapGetBuffer(FpdfBitmapT bitmap)` | `internal` | L770 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFBitmap_GetWidth",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFBitmapGetWidth(FpdfBitmapT bitmap)` | `internal` | L785 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFBitmap_GetHeight",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFBitmapGetHeight(FpdfBitmapT bitmap)` | `internal` | L800 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFBitmap_GetStride",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDFBitmapGetStride(FpdfBitmapT bitmap)` | `internal` | L815 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDFBitmap_Destroy",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern void FPDFBitmapDestroy(FpdfBitmapT bitmap)` | `internal` | L830 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_VIEWERREF_GetPrintScaling",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDF_VIEWERREF_GetPrintScaling(FpdfDocumentT document)` | `internal` | L846 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_VIEWERREF_GetNumCopies",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDF_VIEWERREF_GetNumCopies(FpdfDocumentT document)` | `internal` | L861 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_VIEWERREF_GetPrintPageRange",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfPagerangeT FPDF_VIEWERREF_GetPrintPageRange(                 FpdfDocumentT document             )` | `internal` | L878 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_VIEWERREF_GetPrintPageRangeCount",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern ulong FPDF_VIEWERREF_GetPrintPageRangeCount(                 FpdfPagerangeT pagerange             )` | `internal` | L897 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_VIEWERREF_GetPrintPageRangeElement",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDF_VIEWERREF_GetPrintPageRangeElement(                 FpdfPagerangeT pagerange,                 ulong index             )` | `internal` | L917 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_VIEWERREF_GetDuplex",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDF_VIEWERREF_GetDuplex(FpdfDocumentT document)` | `internal` | L935 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_VIEWERREF_GetName",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDF_VIEWERREF_GetName(                 FpdfDocumentT document,                 IntPtr key,                 ref byte buffer,                 int length             )` | `internal` | L955 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_CountNamedDests",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDF_CountNamedDests(FpdfDocumentT document)` | `internal` | L975 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_GetNamedDestByName",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfDestT FPDF_GetNamedDestByName(                 FpdfDocumentT document,                 IntPtr name             )` | `internal` | L993 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_GetNamedDest",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern FpdfDestT FPDF_GetNamedDest(                 FpdfDocumentT document,                 int index,                 [MarshalAs(UnmanagedType.LPArray)] byte[] buffer,                 [MarshalAs(UnmanagedType.I4)] ref int buflen             )` | `internal` | L1020 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_GetXFAPacketCount",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern int FPDF_GetXFAPacketCount(FpdfDocumentT document)` | `internal` | L1040 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_GetXFAPacketName",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern uint FPDF_GetXFAPacketName(                 FpdfDocumentT document,                 int index,                 out byte buffer,                 uint buflen             )` | `internal` | L1060 |
| `method` | `[DllImport(                 "pdfium",                 EntryPoint = "FPDF_GetXFAPacketContent",                 CallingConvention = CallingConvention.Cdecl             )]             internal static extern bool FPDF_GetXFAPacketContent(                 FpdfDocumentT document,                 int index,                 [MarshalAs(UnmanagedType.LPArray)] byte[] buffer,                 [MarshalAs(UnmanagedType.I4)] ref int buflen             )` | `internal` | L1090 |

### `DotPdfium.Native.Pdfium.MappedViewHandle`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Platform.cs:L34`](src/DotPdfium.Core/Native/Pdfium/Platform.cs#L34)

```csharp
internal  class MappedViewHandle
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `constructor` | `public MappedViewHandle()                 : base(true)` | `public` | L36 |
| `method` | `protected override bool ReleaseHandle()` | `protected` | L39 |

### `DotPdfium.Native.Pdfium.MemoryMappedHandle`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Platform.cs:L17`](src/DotPdfium.Core/Native/Pdfium/Platform.cs#L17)

```csharp
internal  class MemoryMappedHandle
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `constructor` | `public MemoryMappedHandle()                 : base(true)` | `public` | L22 |
| `method` | `[ReliabilityContract(Consistency.WillNotCorruptState, Cer.MayFail)] #endif             protected override bool ReleaseHandle()` | `protected` | L26 |

### `DotPdfium.Native.Pdfium.NativeMethods`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Native/NativeMethods.cs:L18`](src/DotPdfium.Core/Native/NativeMethods.cs#L18)

```csharp
internal partial class NativeMethods
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private static readonly string LockString` | `private` | L25 |
| `constructor` | `static NativeMethods()` | `private` | L29 |
| `field` | `private static OSPlatform? _currentPlatform` | `private` | L110 |
| `property` | `public static OSPlatform CurrentPlatform` | `public` | L111 |
| `method` | `private static OSPlatform DetectPlatform()` | `private` | L132 |
| `method` | `[DllImport("libc", EntryPoint = "uname", CharSet = CharSet.Ansi)]         private static extern int uname_libc(IntPtr buf)` | `private` | L222 |
| `method` | `private static string GetUnixKernelName()` | `private` | L226 |
| `method` | `private static string GetUnixMachine()` | `private` | L252 |
| `property` | `private static string PdfiumDllName` | `private` | L281 |
| `method` | `public static IntPtr LoadLibrary(string path)` | `public` | L305 |
| `method` | `public static bool FreeLibrary(IntPtr handle)` | `public` | L338 |
| `method` | `public static IntPtr GetModuleHandle(string path)` | `public` | L363 |
| `method` | `public static bool IsLibraryLoaded(string path)` | `public` | L396 |
| `method` | `public static bool SetDllDirectory(string path)` | `public` | L406 |
| `method` | `public static string GetModuleFileName(IntPtr hModule)` | `public` | L415 |
| `method` | `public static void SetWorldTransform(IntPtr hdc, FSMatrix pMatrix)` | `public` | L445 |
| `method` | `public static int IntersectClipRect(IntPtr hdc, int left, int top, int right, int bottom)` | `public` | L465 |
| `method` | `public static int ToAscii(             int uVirtKey,             int uScanCode,             byte[] lpbKeyState,             byte[] lpChar,             int uFlags         )` | `public` | L474 |
| `method` | `public static int ToUnicode(             int uVirtKey,             int uScanCode,             byte[] lpbKeyState,             byte[] lpChar,             int buflen,             int uFlags         )` | `public` | L489 |
| `method` | `public static int SetGraphicsMode(IntPtr hdc, int iMode)` | `public` | L505 |
| `method` | `public static int GetKeyboardState(byte[] pbKeyState)` | `public` | L514 |
| `method` | `public static bool ModifyWorldTransform(IntPtr hdc, [In] ref XForm lpXform, int iMode)` | `public` | L523 |
| `method` | `public static bool SetViewportOrgEx(IntPtr hdc, int X, int Y, out LPoint lpPoint)` | `public` | L532 |
| `method` | `private static string GetArchFolder()` | `private` | L550 |
| `method` | `private static string GetWindowsArchFolderLegacy()` | `private` | L587 |
| `method` | `private static string GetUnixArchFolderLegacy()` | `private` | L619 |
| `method` | `private static bool TryLoadNativeLibrary(string basePath)` | `private` | L666 |
| `method` | `private static string GetPdfiumRuntimeIdentifier(string archFolder)` | `private` | L721 |
| `method` | `public static bool IsArm64()` | `public` | L742 |
| `method` | `public static void UnloadDllFromProcess()` | `public` | L747 |
| `method` | `public static string GetUtf16String(             GetStringHandler handler,             int lengthUnit,             bool lengthIncludesTerminator         )` | `public` | L774 |
| `method` | `public static string GetAsciiString(GetStringHandler handler)` | `public` | L792 |
| `method` | `public static string GetUtf8String(GetStringHandler handler)` | `public` | L803 |
| `method` | `public static byte[] GetHandlerByte(             GetStringHandler handler,             int lengthUnit,             bool lengthIncludesTerminator         )` | `public` | L814 |
| `method` | `public static string GetUnicode(byte[] data, bool isNullTerminatedData = true)` | `public` | L832 |
| `method` | `public static string GetUtf8(byte[] data)` | `public` | L841 |
| `method` | `public static byte[] StringToAnsi(string text, Encoding enc)` | `public` | L846 |
| `method` | `public static byte[] StringToUnicode(string text)` | `public` | L859 |
| `method` | `public static string AnsiToString(byte[] zeroEndedText, Encoding enc)` | `public` | L871 |
| `method` | `internal static IntPtr StringToUtf8Ptr(string text)` | `internal` | L881 |
| `method` | `public static string UnicodeToString(byte[] zeroEndedText)` | `public` | L893 |
| `method` | `public static char GetUnicodeCharacter(int uVirtKey)` | `public` | L902 |
| `field` | `private static readonly object syncDefEnc` | `private` | L914 |
| `field` | `private static Encoding defEnc` | `private` | L915 |
| `property` | `public static Encoding DefaultAnsiEncoding` | `public` | L916 |
| `nested-type` | `internal partial struct Internal` | `internal` | L9 |
| `method` | `internal static bool FPDFAnnotIsSupportedSubtype(int subtype)` | `internal` | L1383 |
| `method` | `internal static FpdfAnnotationT FPDFPageCreateAnnot(FpdfPageT page, int subtype)` | `internal` | L1402 |
| `method` | `internal static int FPDFPageGetAnnotCount(FpdfPageT page)` | `internal` | L1416 |
| `method` | `internal static FpdfAnnotationT FPDFPageGetAnnot(FpdfPageT page, int index)` | `internal` | L1433 |
| `method` | `internal static int FPDFPageGetAnnotIndex(FpdfPageT page, FpdfAnnotationT annot)` | `internal` | L1449 |
| `method` | `internal static void FPDFPageCloseAnnot(FpdfAnnotationT annot)` | `internal` | L1465 |
| `method` | `internal static bool FPDFPageRemoveAnnot(FpdfPageT page, int index)` | `internal` | L1480 |
| `method` | `internal static int FPDFAnnotGetSubtype(FpdfAnnotationT annot)` | `internal` | L1495 |
| `method` | `internal static bool FPDFAnnotIsObjectSupportedSubtype(int subtype)` | `internal` | L1512 |
| `method` | `internal static int FPDFAnnotUpdateObject(FpdfAnnotationT annot, FpdfPageobjectT obj)` | `internal` | L1532 |
| `method` | `internal static int FPDFAnnotAddInkStroke(             FpdfAnnotationT annot,             FSPointF points,             ulong point_count         )` | `internal` | L1554 |
| `method` | `internal static int FPDFAnnotRemoveInkList(FpdfAnnotationT annot)` | `internal` | L1588 |
| `method` | `internal static int FPDFAnnotAppendObject(FpdfAnnotationT annot, FpdfPageobjectT obj)` | `internal` | L1608 |
| `method` | `internal static int FPDFAnnotGetObjectCount(FpdfAnnotationT annot)` | `internal` | L1624 |
| `method` | `internal static FpdfPageobjectT FPDFAnnotGetObject(FpdfAnnotationT annot, int index)` | `internal` | L1640 |
| `method` | `internal static int FPDFAnnotRemoveObject(FpdfAnnotationT annot, int index)` | `internal` | L1655 |
| `method` | `internal static bool FPDFAnnotSetColor(             FpdfAnnotationT annot,             uint type,             int R,             int G,             int B,             int A         )` | `internal` | L1675 |
| `method` | `internal static bool FPDFAnnotGetColor(             FpdfAnnotationT annot,             uint type,             out int R,             out int G,             out int B,             out int A         )` | `internal` | L1703 |
| `method` | `internal static bool FPDFAnnotHasAttachmentPoints(FpdfAnnotationT annot)` | `internal` | L1731 |
| `method` | `internal static bool FPDFAnnotSetAttachmentPoints(             FpdfAnnotationT annot,             ulong quad_index,             FSQuadPointsF quad_points         )` | `internal` | L1753 |
| `method` | `internal static bool FPDFAnnotAppendAttachmentPoints(             FpdfAnnotationT annot,             FSQuadPointsF quad_points         )` | `internal` | L1785 |
| `method` | `internal static long FPDFAnnotCountAttachmentPoints(FpdfAnnotationT annot)` | `internal` | L1808 |
| `method` | `internal static bool FPDFAnnotGetAttachmentPoints(             FpdfAnnotationT annot,             ulong quad_index,             FSQuadPointsF quad_points         )` | `internal` | L1825 |
| `method` | `internal static bool FPDFAnnotSetRect(FpdfAnnotationT annot, FSRectF rect)` | `internal` | L1858 |
| `method` | `internal static bool FPDFAnnotGetRect(FpdfAnnotationT annot, FSRectF rect)` | `internal` | L1879 |
| `method` | `internal static int FPDFAnnotGetVertices(FpdfAnnotationT annot, FSPointF buffer, int length)` | `internal` | L1905 |
| `method` | `internal static int FPDFAnnotGetInkListCount(FpdfAnnotationT annot)` | `internal` | L1937 |
| `method` | `internal static int FPDFAnnotGetInkListPath(             FpdfAnnotationT annot,             int path_index,             FSPointF buffer,             int length         )` | `internal` | L1958 |
| `method` | `internal static bool FPDFAnnotGetLine(FpdfAnnotationT annot, FSPointF start, FSPointF end)` | `internal` | L2007 |
| `method` | `internal static bool FPDFAnnotSetBorder(             FpdfAnnotationT annot,             float horizontal_radius,             float vertical_radius,             float border_width         )` | `internal` | L2036 |
| `method` | `internal static bool FPDFAnnotGetBorder(             FpdfAnnotationT annot,             out float horizontal_radius,             out float vertical_radius,             out float border_width         )` | `internal` | L2065 |
| `method` | `internal static string FPDFAnnotGetFormAdditionalActionJavaScript(             FpdfFormHandleT hHandle,             FpdfAnnotationT annot,             int values         ) //, out ushort buffer, uint buflen)` | `internal` | L2102 |
| `method` | `internal static bool FPDFAnnotHasKey(FpdfAnnotationT annot, string key)` | `internal` | L2135 |
| `method` | `internal static int FPDFAnnotGetValueType(FpdfAnnotationT annot, string key)` | `internal` | L2159 |
| `method` | `internal static bool FPDFAnnotSetStringValue(             FpdfAnnotationT annot,             string key,             [MarshalAs(UnmanagedType.LPWStr)] string value         )` | `internal` | L2186 |
| `method` | `internal static string FPDFAnnotGetStringValue(FpdfAnnotationT annot, string key) //, out ushort buffer, uint buflen)` | `internal` | L2222 |
| `method` | `internal static bool FPDFAnnotGetNumberValue(             FpdfAnnotationT annot,             string key,             out float value         )` | `internal` | L2262 |
| `method` | `internal static bool FPDFAnnotSetAP(             FpdfAnnotationT annot,             int appearanceMode,             [MarshalAs(UnmanagedType.LPWStr)] string value         )` | `internal` | L2295 |
| `method` | `internal static string FPDFAnnotGetAP(FpdfAnnotationT annot, int appearanceMode) //, out ushort buffer, uint buflen)` | `internal` | L2325 |
| `method` | `internal static FpdfAnnotationT FPDFAnnotGetLinkedAnnot(FpdfAnnotationT annot, string key)` | `internal` | L2356 |
| `method` | `internal static int FPDFAnnotGetFlags(FpdfAnnotationT annot)` | `internal` | L2378 |
| `method` | `internal static bool FPDFAnnotSetFlags(FpdfAnnotationT annot, int flags)` | `internal` | L2394 |
| `method` | `internal static int FPDFAnnotGetFormFieldFlags(             FpdfFormHandleT handle,             FpdfAnnotationT annot         )` | `internal` | L2411 |
| `method` | `internal static FpdfAnnotationT FPDFAnnotGetFormFieldAtPoint(             FpdfFormHandleT hHandle,             FpdfPageT page,             FSPointF point         )` | `internal` | L2435 |
| `method` | `internal static string FPDFAnnotGetFormFieldName(             FpdfFormHandleT hHandle,             FpdfAnnotationT annot         ) //, out ushort buffer, uint buflen)` | `internal` | L2465 |
| `method` | `internal static string FPDFAnnotGetFormFieldAlternateName(             FpdfFormHandleT hHandle,             FpdfAnnotationT annot         ) //, out ushort buffer, uint buflen)` | `internal` | L2503 |
| `method` | `internal static int FPDFAnnotGetFormFieldType(             FpdfFormHandleT hHandle,             FpdfAnnotationT annot         )` | `internal` | L2537 |
| `method` | `internal static string FPDFAnnotGetFormFieldValue(             FpdfFormHandleT hHandle,             FpdfAnnotationT annot         ) //, out ushort buffer, uint buflen)` | `internal` | L2562 |
| `method` | `internal static int FPDFAnnotGetOptionCount(FpdfFormHandleT hHandle, FpdfAnnotationT annot)` | `internal` | L2596 |
| `method` | `internal static string FPDFAnnotGetOptionLabel(             FpdfFormHandleT hHandle,             FpdfAnnotationT annot,             int index         ) //, out ushort buffer, uint buflen)` | `internal` | L2623 |
| `method` | `internal static bool FPDFAnnotIsOptionSelected(             FpdfFormHandleT handle,             FpdfAnnotationT annot,             int index         )` | `internal` | L2660 |
| `method` | `internal static bool FPDFAnnotGetFontSize(             FpdfFormHandleT hHandle,             FpdfAnnotationT annot,             out float value         )` | `internal` | L2685 |
| `method` | `internal static bool FPDFAnnotIsChecked(FpdfFormHandleT hHandle, FpdfAnnotationT annot)` | `internal` | L2707 |
| `method` | `internal static bool FPDFAnnotSetFocusableSubtypes(             FpdfFormHandleT hHandle,             int subtypes,             ulong count         )` | `internal` | L2728 |
| `method` | `internal static int FPDFAnnotGetFocusableSubtypesCount(FpdfFormHandleT hHandle)` | `internal` | L2750 |
| `method` | `internal static bool FPDFAnnotGetFocusableSubtypes(             FpdfFormHandleT hHandle,             out int subtypes,             ulong count         )` | `internal` | L2773 |
| `method` | `internal static FpdfLinkT FPDFAnnotGetLink(FpdfAnnotationT annot)` | `internal` | L2793 |
| `method` | `internal static int FPDFAnnotGetFormControlCount(             FpdfFormHandleT hHandle,             FpdfAnnotationT annot         )` | `internal` | L2812 |
| `method` | `internal static int FPDFAnnotGetFormControlIndex(             FpdfFormHandleT hHandle,             FpdfAnnotationT annot         )` | `internal` | L2835 |
| `method` | `internal static string FPDFAnnotGetFormFieldExportValue(             FpdfFormHandleT hHandle,             FpdfAnnotationT annot         ) //, out ushort buffer, uint buflen)` | `internal` | L2861 |
| `method` | `internal static bool FPDFAnnotSetURI(FpdfAnnotationT annot, string uri)` | `internal` | L2892 |
| `method` | `internal static bool FPDFAnnotGetFontColor(             FpdfFormHandleT hHandle,             FpdfAnnotationT annot,             out uint R,             out uint G,             out uint B         )` | `internal` | L2913 |
| `method` | `internal static bool FPDFAnnotSetFontColor(             FpdfFormHandleT handle,             FpdfAnnotationT annot,             uint R,             uint G,             uint B         )` | `internal` | L2931 |
| `method` | `internal static bool FPDFAnnotSetFormFieldFlags(             FpdfFormHandleT handle,             FpdfAnnotationT annot,             int flags         )` | `internal` | L2949 |
| `method` | `internal static int FPDFDocGetAttachmentCount(FpdfDocumentT document)` | `internal` | L365 |
| `method` | `internal static FpdfAttachmentT FPDFDocAddAttachment(             FpdfDocumentT document,             [MarshalAs(UnmanagedType.LPWStr)] string name         )` | `internal` | L384 |
| `method` | `internal static FpdfAttachmentT FPDFDocGetAttachment(FpdfDocumentT document, int index)` | `internal` | L403 |
| `method` | `internal static bool FPDFDocDeleteAttachment(FpdfDocumentT document, int index)` | `internal` | L421 |
| `method` | `internal static string FPDFAttachmentGetName(FpdfAttachmentT attachment) //, out ushort buffer, uint buflen)` | `internal` | L440 |
| `method` | `internal static bool FPDFAttachmentHasKey(FpdfAttachmentT attachment, string key)` | `internal` | L462 |
| `method` | `internal static int FPDFAttachmentGetValueType(FpdfAttachmentT attachment, string key)` | `internal` | L487 |
| `method` | `internal static bool FPDFAttachmentSetStringValue(             FpdfAttachmentT attachment,             string key,             [MarshalAs(UnmanagedType.LPWStr)] string value         )` | `internal` | L514 |
| `method` | `internal static string FPDFAttachmentGetStringValue(FpdfAttachmentT attachment, string key) //, out ushort buffer, uint buflen)` | `internal` | L551 |
| `method` | `internal static bool FPDFAttachmentSetFile(             FpdfAttachmentT attachment,             FpdfDocumentT document,             IntPtr contents,             uint len         )` | `internal` | L591 |
| `method` | `internal static bool FPDFAttachmentSetFile(             FpdfAttachmentT attachment,             FpdfDocumentT document,             byte[] contents         )` | `internal` | L605 |
| `method` | `internal static byte[] FPDFAttachmentGetFile(FpdfAttachmentT attachment) //, IntPtr buffer, uint buflen, out uint out_buflen)` | `internal` | L642 |
| `method` | `internal static string FPDFAttachmentGetAFRelationship(FpdfAttachmentT attachment)` | `internal` | L671 |
| `method` | `internal static string FPDFAttachmentGetDescription(FpdfAttachmentT attachment)` | `internal` | L688 |
| `method` | `internal static string FPDFAttachmentGetSubtype(FpdfAttachmentT attachment)` | `internal` | L705 |
| `method` | `internal static bool FPDFAttachmentSetDescription(             FpdfAttachmentT attachment,             [MarshalAs(UnmanagedType.LPWStr)] string value         )` | `internal` | L722 |
| `method` | `internal static int FPDFCatalogIsTagged(FpdfDocumentT document)` | `internal` | L83 |
| `method` | `internal static string FPDFCatalogGetLanguage(FpdfDocumentT document)` | `internal` | L96 |
| `method` | `internal static bool FPDFCatalogSetLanguage(             FpdfDocumentT document,             [MarshalAs(UnmanagedType.LPWStr)] string language         )` | `internal` | L113 |
| `method` | `internal static FpdfAvailT FPDFAvailCreate(FXFileAvail file_avail, FPDF_FILEACCESS file)` | `internal` | L189 |
| `method` | `internal static void FPDFAvailDestroy(FpdfAvailT avail)` | `internal` | L211 |
| `method` | `internal static int FPDFAvailIsDocAvail(FpdfAvailT avail, FXDownLoadHints hints)` | `internal` | L241 |
| `method` | `internal static FpdfDocumentT FPDFAvailGetDocument(FpdfAvailT avail, string password)` | `internal` | L280 |
| `method` | `internal static int FPDFAvailGetFirstPageNum(FpdfDocumentT doc)` | `internal` | L304 |
| `method` | `internal static int FPDFAvailIsPageAvail(             FpdfAvailT avail,             int page_index,             FXDownLoadHints hints         )` | `internal` | L332 |
| `method` | `internal static int FPDFAvailIsFormAvail(FpdfAvailT avail, FXDownLoadHints hints)` | `internal` | L385 |
| `method` | `internal static int FPDFAvailIsLinearized(FpdfAvailT avail)` | `internal` | L426 |
| `method` | `internal static FpdfBookmarkT FPDFBookmarkGetFirstChild(             FpdfDocumentT document,             FpdfBookmarkT bookmark         )` | `internal` | L658 |
| `method` | `internal static FpdfBookmarkT FPDFBookmarkGetNextSibling(             FpdfDocumentT document,             FpdfBookmarkT bookmark         )` | `internal` | L678 |
| `method` | `internal static string FPDFBookmarkGetTitle(FpdfBookmarkT bookmark) //, IntPtr buffer, uint buflen)` | `internal` | L701 |
| `method` | `internal static int FPDFBookmarkGetCount(FpdfBookmarkT bookmark)` | `internal` | L726 |
| `method` | `internal static FpdfBookmarkT FPDFBookmarkFind(             FpdfDocumentT document,             [MarshalAs(UnmanagedType.LPWStr)] string title         )` | `internal` | L743 |
| `method` | `internal static FpdfDestT FPDFBookmarkGetDest(             FpdfDocumentT document,             FpdfBookmarkT bookmark         )` | `internal` | L761 |
| `method` | `internal static FpdfActionT FPDFBookmarkGetAction(FpdfBookmarkT bookmark)` | `internal` | L782 |
| `method` | `internal static uint FPDFActionGetType(FpdfActionT action)` | `internal` | L800 |
| `method` | `internal static FpdfDestT FPDFActionGetDest(FpdfDocumentT document, FpdfActionT action)` | `internal` | L820 |
| `method` | `internal static string FPDFActionGetFilePath(FpdfActionT action) //, IntPtr buffer, uint buflen)` | `internal` | L841 |
| `method` | `internal static string FPDFActionGetURIPath(FpdfDocumentT document, FpdfActionT action) //, IntPtr buffer, uint buflen` | `internal` | L874 |
| `method` | `internal static int FPDFDestGetDestPageIndex(FpdfDocumentT document, FpdfDestT dest)` | `internal` | L899 |
| `method` | `internal static uint FPDFDestGetView(FpdfDestT dest, out int pNumParams, out float pParams)` | `internal` | L924 |
| `method` | `internal static bool FPDFDestGetLocationInPage(             FpdfDestT dest,             out int hasXVal,             out int hasYVal,             out int hasZoomVal,             out float x,             out float y,             out float zoom         )` | `internal` | L949 |
| `method` | `internal static FpdfLinkT FPDFLinkGetLinkAtPoint(FpdfPageT page, double x, double y)` | `internal` | L983 |
| `method` | `internal static int FPDFLinkGetLinkZOrderAtPoint(FpdfPageT page, double x, double y)` | `internal` | L1001 |
| `method` | `internal static FpdfDestT FPDFLinkGetDest(FpdfDocumentT document, FpdfLinkT link)` | `internal` | L1018 |
| `method` | `internal static FpdfActionT FPDFLinkGetAction(FpdfLinkT link)` | `internal` | L1033 |
| `method` | `internal static bool FPDFLinkEnumerate(             FpdfPageT page,             out int start_pos,             out FpdfLinkT link_annot         )` | `internal` | L1049 |
| `method` | `internal static FpdfAnnotationT FPDFLinkGetAnnot(FpdfPageT page, FpdfLinkT link_annot)` | `internal` | L1070 |
| `method` | `internal static bool FPDFLinkGetAnnotRect(FpdfLinkT link_annot, FSRectF rect)` | `internal` | L1084 |
| `method` | `internal static int FPDFLinkCountQuadPoints(FpdfLinkT link_annot)` | `internal` | L1104 |
| `method` | `internal static bool FPDFLinkGetQuadPoints(             FpdfLinkT link_annot,             int quad_index,             FSQuadPointsF quad_points         )` | `internal` | L1120 |
| `method` | `internal static FpdfActionT FPDFGetPageAAction(FpdfPageT page, uint aa_type)` | `internal` | L1154 |
| `method` | `internal static byte[] FPDFGetFileIdentifier(FpdfDocumentT document, uint id_type) //, IntPtr buffer, uint buflen)` | `internal` | L1175 |
| `method` | `internal static string FPDFGetMetaText(FpdfDocumentT document, string tag) //, IntPtr buffer, uint buflen)` | `internal` | L1211 |
| `method` | `internal static string FPDFGetPageLabel(FpdfDocumentT document, int page_index) //, IntPtr buffer, uint buflen)` | `internal` | L1251 |
| `method` | `internal static bool FPDFBookmarkGetColor(             FpdfBookmarkT bookmark,             out float R,             out float G,             out float B         )` | `internal` | L1276 |
| `method` | `internal static int FPDFBookmarkGetStyle(FpdfBookmarkT bookmark)` | `internal` | L1293 |
| `method` | `internal static FpdfDocumentT FPDFCreateNewDocument()` | `internal` | L2729 |
| `method` | `internal static FpdfPageT FPDFPageNew(             FpdfDocumentT document,             int page_index,             double width,             double height         )` | `internal` | L2749 |
| `method` | `internal static void FPDFPageDelete(FpdfDocumentT document, int page_index)` | `internal` | L2767 |
| `method` | `internal static bool FPDFMovePages(             FpdfDocumentT document,             int[] page_indices,             uint page_indices_len,             int dest_page_index         )` | `internal` | L2798 |
| `method` | `internal static uint FPDFPageGetRotation(FpdfPageT page)` | `internal` | L2826 |
| `method` | `internal static void FPDFPageSetRotation(FpdfPageT page, uint rotate)` | `internal` | L2844 |
| `field` | `private static bool? _isPdfium2026OrGreater` | `private` | L2852 |
| `method` | `internal static void ResetPdfiumDetectionCache()` | `internal` | L2854 |
| `method` | `internal static bool IsPdfium2026OrGreater()` | `internal` | L2859 |
| `method` | `internal static bool FPDFPageInsertObjectCore(FpdfPageT page, FpdfPageobjectT page_obj, PdfiumApiLevel? forcedApiLevel = null)` | `internal` | L2890 |
| `method` | `internal static bool FPDFPageInsertObject(FpdfPageT page, FpdfPageobjectT page_obj)` | `internal` | L2920 |
| `method` | `internal static bool FPDFPageRemoveObject(FpdfPageT page, FpdfPageobjectT page_obj)` | `internal` | L2937 |
| `method` | `internal static int FPDFPageCountObjects(FpdfPageT page)` | `internal` | L2951 |
| `method` | `internal static FpdfPageobjectT FPDFPageGetObject(FpdfPageT page, int index)` | `internal` | L2966 |
| `method` | `internal static bool FPDFPageHasTransparency(FpdfPageT page)` | `internal` | L2979 |
| `method` | `internal static bool FPDFPageGenerateContent(FpdfPageT page)` | `internal` | L2995 |
| `method` | `internal static void FPDFPageObjDestroy(FpdfPageobjectT page_obj)` | `internal` | L3012 |
| `method` | `internal static bool FPDFPageObjHasTransparency(FpdfPageobjectT page_object)` | `internal` | L3025 |
| `method` | `internal static uint FPDFPageObjGetType(FpdfPageobjectT page_object)` | `internal` | L3040 |
| `method` | `internal static void FPDFPageObjTransform(             FpdfPageobjectT page_object,             double a,             double b,             double c,             double d,             double e,             double f         )` | `internal` | L3063 |
| `method` | `internal static bool FPDFPageObjGetMatrix(FpdfPageobjectT page_object, FSMatrix matrix)` | `internal` | L3090 |
| `method` | `internal static bool FPDFPageObjSetMatrix(FpdfPageobjectT page_object, FSMatrix matrix)` | `internal` | L3116 |
| `method` | `internal static void FPDFPageTransformAnnots(             FpdfPageT page,             double a,             double b,             double c,             double d,             double e,             double f         )` | `internal` | L3144 |
| `method` | `internal static FpdfPageobjectT FPDFPageObjNewImageObj(FpdfDocumentT document)` | `internal` | L3165 |
| `method` | `internal static int FPDFPageObjCountMarks(FpdfPageobjectT page_object)` | `internal` | L3180 |
| `method` | `internal static FpdfPageobjectmarkT FPDFPageObjGetMark(             FpdfPageobjectT page_object,             uint index         )` | `internal` | L3199 |
| `method` | `internal static FpdfPageobjectmarkT FPDFPageObjAddMark(             FpdfPageobjectT page_object,             string name         )` | `internal` | L3220 |
| `method` | `internal static bool FPDFPageObjRemoveMark(             FpdfPageobjectT page_object,             FpdfPageobjectmarkT mark         )` | `internal` | L3247 |
| `method` | `internal static string FPDFPageObjMarkGetName(FpdfPageobjectmarkT mark) //, IntPtr buffer, uint buflen, out uint out_buflen)` | `internal` | L3272 |
| `method` | `internal static int FPDFPageObjMarkCountParams(FpdfPageobjectmarkT mark)` | `internal` | L3299 |
| `method` | `internal static string FPDFPageObjMarkGetParamKey(FpdfPageobjectmarkT mark, uint index) //, IntPtr buffer, uint buflen, out uint out_buflen)` | `internal` | L3322 |
| `method` | `internal static int FPDFPageObjMarkGetParamValueType(FpdfPageobjectmarkT mark, string key)` | `internal` | L3363 |
| `method` | `internal static bool FPDFPageObjMarkGetParamIntValue(             FpdfPageobjectmarkT mark,             string key,             out int out_value         )` | `internal` | L3391 |
| `method` | `internal static string FPDFPageObjMarkGetParamStringValue(             FpdfPageobjectmarkT mark,             string key         ) //, IntPtr buffer, uint buflen, out uint out_buflen)` | `internal` | L3427 |
| `method` | `internal static string FPDFPageObjMarkGetParamBlobValue(             FpdfPageobjectmarkT mark,             string key         ) //, IntPtr buffer, uint buflen, out uint out_buflen)` | `internal` | L3486 |
| `method` | `internal static bool FPDFPageObjMarkSetIntParam(             FpdfDocumentT document,             FpdfPageobjectT page_object,             FpdfPageobjectmarkT mark,             string key,             int value         )` | `internal` | L3543 |
| `method` | `internal static bool FPDFPageObjMarkSetStringParam(             FpdfDocumentT document,             FpdfPageobjectT page_object,             FpdfPageobjectmarkT mark,             string key,             string value         )` | `internal` | L3584 |
| `method` | `internal static bool FPDFPageObjMarkSetBlobParam(             FpdfDocumentT document,             FpdfPageobjectT page_object,             FpdfPageobjectmarkT mark,             string key,             IntPtr value,             uint value_len         )` | `internal` | L3626 |
| `method` | `internal static bool FPDFPageObjMarkRemoveParam(             FpdfPageobjectT page_object,             FpdfPageobjectmarkT mark,             string key         )` | `internal` | L3665 |
| `method` | `internal static bool FPDFImageObjLoadJpegFile(             FpdfPageT pages,             int count,             FpdfPageobjectT image_object,             Stream input,             int id         )` | `internal` | L3699 |
| `method` | `internal static bool FPDFImageObjLoadJpegFileInline(             FpdfPageT pages,             int count,             FpdfPageobjectT image_object,             Stream input,             int id         )` | `internal` | L3751 |
| `method` | `internal static bool FPDFImageObjSetMatrix(             FpdfPageobjectT image_object,             double a,             double b,             double c,             double d,             double e,             double f         )` | `internal` | L3804 |
| `method` | `internal static bool FPDFImageObjSetBitmap(             FpdfPageT pages,             int count,             FpdfPageobjectT image_object,             FpdfBitmapT bitmap         )` | `internal` | L3829 |
| `method` | `internal static FpdfBitmapT FPDFImageObjGetBitmap(FpdfPageobjectT image_object)` | `internal` | L3852 |
| `method` | `internal static FpdfBitmapT FPDFImageObjGetRenderedBitmap(             FpdfDocumentT document,             FpdfPageT page,             FpdfPageobjectT image_object         )` | `internal` | L3873 |
| `method` | `internal static byte[] FPDFImageObjGetImageDataDecoded(FpdfPageobjectT image_object) //, IntPtr buffer, uint buflen)` | `internal` | L3895 |
| `method` | `internal static byte[] FPDFImageObjGetImageDataRaw(FpdfPageobjectT image_object) //, IntPtr buffer, uint buflen)` | `internal` | L3924 |
| `method` | `internal static int FPDFImageObjGetImageFilterCount(FpdfPageobjectT image_object)` | `internal` | L3949 |
| `method` | `internal static string FPDFImageObjGetImageFilter(FpdfPageobjectT image_object, int index) //, IntPtr buffer, uint buflen)` | `internal` | L3969 |
| `method` | `internal static bool FPDFImageObjGetImageMetadata(             FpdfPageobjectT image_object,             FpdfPageT page,             FpdfImageObjMetaData metadata         )` | `internal` | L3999 |
| `method` | `internal static bool FPDFImageObjGetImagePixelSize(             FpdfPageobjectT image_object,             out uint width,             out uint height         )` | `internal` | L4030 |
| `method` | `internal static FpdfPageobjectT FPDFPageObjCreateNewPath(float x, float y)` | `internal` | L4053 |
| `method` | `internal static FpdfPageobjectT FPDFPageObjCreateNewRect(float x, float y, float w, float h)` | `internal` | L4069 |
| `method` | `internal static bool FPDFPageObjGetBounds(             FpdfPageobjectT page_object,             out float left,             out float bottom,             out float right,             out float top         )` | `internal` | L4086 |
| `method` | `internal static bool FPDFPageObjGetRotatedBounds(             FpdfPageobjectT page_object,             FSQuadPointsF quad_points         )` | `internal` | L4120 |
| `method` | `internal static void FPDFPageObjSetBlendMode(FpdfPageobjectT page_object, string blend_mode)` | `internal` | L4149 |
| `method` | `internal static bool FPDFPageObjSetStrokeColor(             FpdfPageobjectT page_object,             int R,             int G,             int B,             int A         )` | `internal` | L4166 |
| `method` | `internal static bool FPDFPageObjGetStrokeColor(             FpdfPageobjectT page_object,             out int R,             out int G,             out int B,             out int A         )` | `internal` | L4190 |
| `method` | `internal static bool FPDFPageObjSetStrokeWidth(FpdfPageobjectT page_object, float width)` | `internal` | L4217 |
| `method` | `internal static bool FPDFPageObjGetStrokeWidth(FpdfPageobjectT page_object, out float width)` | `internal` | L4232 |
| `method` | `internal static uint FPDFPageObjGetLineJoin(FpdfPageobjectT page_object)` | `internal` | L4248 |
| `method` | `internal static int FPDFPageObjSetLineJoin(FpdfPageobjectT page_object, uint line_join)` | `internal` | L4264 |
| `method` | `internal static uint FPDFPageObjGetLineCap(FpdfPageobjectT page_object)` | `internal` | L4280 |
| `method` | `internal static int FPDFPageObjSetLineCap(FpdfPageobjectT page_object, uint line_cap)` | `internal` | L4296 |
| `method` | `internal static bool FPDFPageObjSetFillColor(             FpdfPageobjectT page_object,             int R,             int G,             int B,             int A         )` | `internal` | L4314 |
| `method` | `internal static bool FPDFPageObjGetFillColor(             FpdfPageobjectT page_object,             out int R,             out int G,             out int B,             out int A         )` | `internal` | L4338 |
| `method` | `internal static bool FPDFPageObjGetDashPhase(FpdfPageobjectT page_object, out float phase)` | `internal` | L4360 |
| `method` | `internal static bool FPDFPageObjSetDashPhase(FpdfPageobjectT page_object, float phase)` | `internal` | L4376 |
| `method` | `internal static int FPDFPageObjGetDashCount(FpdfPageobjectT page_object)` | `internal` | L4391 |
| `method` | `internal static bool FPDFPageObjGetDashArray(             FpdfPageobjectT page_object,             IntPtr dash_array,             int dash_count         )` | `internal` | L4408 |
| `method` | `internal static bool FPDFPageObjSetDashArray(             FpdfPageobjectT page_object,             float[] dash_array,             int dash_count,             float phase         )` | `internal` | L4430 |
| `method` | `internal static int FPDFPathCountSegments(FpdfPageobjectT path)` | `internal` | L4456 |
| `method` | `internal static FpdfPathsegmentT FPDFPathGetPathSegment(FpdfPageobjectT path, int index)` | `internal` | L4471 |
| `method` | `internal static bool FPDFPathSegmentGetPoint(             FpdfPathsegmentT segment,             out float x,             out float y         )` | `internal` | L4486 |
| `method` | `internal static bool FPDFPathSegmentGetType(FpdfPathsegmentT segment)` | `internal` | L4505 |
| `method` | `internal static int FPDFPathSegmentGetClose(FpdfPathsegmentT segment)` | `internal` | L4519 |
| `method` | `internal static bool FPDFPathMoveTo(FpdfPageobjectT path, float x, float y)` | `internal` | L4537 |
| `method` | `internal static bool FPDFPathLineTo(FpdfPageobjectT path, float x, float y)` | `internal` | L4554 |
| `method` | `internal static bool FPDFPathBezierTo(             FpdfPageobjectT path,             float x1,             float y1,             float x2,             float y2,             float x3,             float y3         )` | `internal` | L4574 |
| `method` | `internal static bool FPDFPathClose(FpdfPageobjectT path)` | `internal` | L4598 |
| `method` | `internal static bool FPDFPathSetDrawMode(FpdfPageobjectT path, uint fillmode, int stroke)` | `internal` | L4614 |
| `method` | `internal static bool FPDFPathGetDrawMode(             FpdfPageobjectT path,             out uint fillmode,             out int stroke         )` | `internal` | L4630 |
| `method` | `internal static FpdfPageobjectT FPDFPageObjNewTextObj(             FpdfDocumentT document,             string font,             float font_size         )` | `internal` | L4650 |
| `method` | `internal static bool FPDFTextSetText(             FpdfPageobjectT text_object,             [MarshalAs(UnmanagedType.LPWStr)] string text         )` | `internal` | L4676 |
| `method` | `internal static bool FPDFTextSetCharcodes(             FpdfPageobjectT text_object,             byte[] charcodes,             uint count         )` | `internal` | L4697 |
| `method` | `internal static FpdfFontT FPDFTextLoadFont(             FpdfDocumentT document,             byte[] data,             uint size,             uint font_type,             bool cid         )` | `internal` | L4740 |
| `method` | `internal static FpdfFontT FPDFTextLoadStandardFont(FpdfDocumentT document, string font)` | `internal` | L4764 |
| `method` | `internal static bool FPDFTextObjGetFontSize(FpdfPageobjectT text, out float size)` | `internal` | L4787 |
| `method` | `internal static void FPDFFontClose(FpdfFontT font)` | `internal` | L4800 |
| `method` | `internal static FpdfPageobjectT FPDFPageObjCreateTextObj(             FpdfDocumentT document,             FpdfFontT font,             float font_size         )` | `internal` | L4815 |
| `method` | `internal static int FPDFTextObjGetTextRenderMode(FpdfPageobjectT text)` | `internal` | L4833 |
| `method` | `internal static bool FPDFTextObjSetTextRenderMode(FpdfPageobjectT text, uint render_mode)` | `internal` | L4853 |
| `method` | `internal static string FPDFTextObjGetText(             FpdfPageobjectT text_object,             FpdfTextpageT text_page         ) //, out ushort buffer, uint length)` | `internal` | L4874 |
| `method` | `internal static FpdfBitmapT FPDFTextObjGetRenderedBitmap(             FpdfDocumentT document,             FpdfPageT page,             FpdfPageobjectT text_object,             float scale         )` | `internal` | L4911 |
| `method` | `internal static FpdfFontT FPDFTextObjGetFont(FpdfPageobjectT text)` | `internal` | L4930 |
| `method` | `internal static string FPDFFontGetFamilyName(FpdfFontT font)` | `internal` | L4944 |
| `method` | `internal static string FPDFFontGetBaseFontName(FpdfFontT font)` | `internal` | L4971 |
| `method` | `[Obsolete(             "PDFium 2024 API: FPDFFont_GetFontName has been replaced by FPDFFont_GetFamilyName. Use FPDFFontGetFamilyName instead."         )]         internal static string FPDFFontGetFontName(FpdfFontT font)` | `internal` | L4987 |
| `method` | `internal static byte[] FPDFFontGetFontData(FpdfFontT font) //, out byte buffer, ulong buflen, out ulong out_buflen)` | `internal` | L5012 |
| `method` | `internal static int FPDFFontGetIsEmbedded(FpdfFontT font)` | `internal` | L5039 |
| `method` | `internal static int FPDFFontGetFlags(FpdfFontT font)` | `internal` | L5055 |
| `method` | `internal static int FPDFFontGetWeight(FpdfFontT font)` | `internal` | L5071 |
| `method` | `internal static bool FPDFFontGetItalicAngle(FpdfFontT font, out int angle)` | `internal` | L5089 |
| `method` | `internal static bool FPDFFontGetAscent(FpdfFontT font, float font_size, out float ascent)` | `internal` | L5108 |
| `method` | `internal static bool FPDFFontGetDescent(FpdfFontT font, float font_size, out float descent)` | `internal` | L5127 |
| `method` | `internal static bool FPDFFontGetGlyphWidth(             FpdfFontT font,             char glyph,             float font_size,             out float width         )` | `internal` | L5147 |
| `method` | `internal static FpdfGlyphpathT FPDFFontGetGlyphPath(             FpdfFontT font,             char glyph,             float font_size         )` | `internal` | L5169 |
| `method` | `internal static int FPDFGlyphPathCountGlyphSegments(FpdfGlyphpathT glyphpath)` | `internal` | L5187 |
| `method` | `internal static FpdfPathsegmentT FPDFGlyphPathGetGlyphPathSegment(             FpdfGlyphpathT glyphpath,             int index         )` | `internal` | L5203 |
| `method` | `internal static int FPDFFormObjCountObjects(FpdfPageobjectT form_object)` | `internal` | L5219 |
| `method` | `internal static FpdfPageobjectT FPDFFormObjGetObject(             FpdfPageobjectT form_object,             uint index         )` | `internal` | L5234 |
| `method` | `internal static bool FPDFFormObjRemoveObject(             FpdfPageobjectT form_object,             FpdfPageobjectT page_object         )` | `internal` | L5249 |
| `method` | `internal static byte[] FPDFImageObjGetIccProfileDataDecoded(             FpdfPageobjectT image_object,             FpdfPageT page         )` | `internal` | L5264 |
| `method` | `internal static bool FPDFPageObjMarkGetParamFloatValue(             FpdfPageobjectmarkT mark,             string key,             out float out_value         )` | `internal` | L5326 |
| `method` | `internal static bool FPDFPageObjMarkSetFloatParam(             FpdfDocumentT document,             FpdfPageobjectT page_object,             FpdfPageobjectmarkT mark,             string key,             float value         )` | `internal` | L5350 |
| `method` | `internal static bool FPDFPageObjAddExistingMark(             FpdfPageobjectT page_object,             FpdfPageobjectmarkT mark         )` | `internal` | L5382 |
| `method` | `internal static bool FPDFPageObjGetIsActive(             FpdfPageobjectT page_object,             out bool active         )` | `internal` | L5397 |
| `method` | `internal static int FPDFPageObjGetMarkedContentID(FpdfPageobjectT page_object)` | `internal` | L5412 |
| `method` | `internal static FpdfBitmapT FPDFPageObjGetRenderedFillPattern(             FpdfDocumentT document,             FpdfPageobjectT page_object         )` | `internal` | L5424 |
| `method` | `internal static FpdfBitmapT FPDFPageObjGetRenderedStrokePattern(             FpdfDocumentT document,             FpdfPageobjectT page_object         )` | `internal` | L5439 |
| `method` | `internal static bool FPDFPageObjSetIsActive(             FpdfPageobjectT page_object,             bool active         )` | `internal` | L5454 |
| `method` | `internal static bool FPDFPageObjTransformF(             FpdfPageobjectT page_object,             FSMatrix matrix         )` | `internal` | L5469 |
| `method` | `internal static bool FPDFPageInsertObjectAtIndex(             FpdfPageT page,             FpdfPageobjectT page_object,             int index         )` | `internal` | L5489 |
| `method` | `internal static bool FPDFPathGetBezierControlPoints(             FpdfPageobjectT path,             uint index,             out FSPointF first_control_point,             out FSPointF second_control_point         )` | `internal` | L5519 |
| `method` | `internal static bool FPDFTextObjSetFontSize(             FpdfPageobjectT text,             float size         )` | `internal` | L5557 |
| `method` | `internal static bool FPDFTextSetPositions(             FpdfPageobjectT text_object,             float[] positions         )` | `internal` | L5572 |
| `method` | `internal static int FPDFPageFlatten(FpdfPageT page, uint nFlag)` | `internal` | L34 |
| `method` | `internal static FpdfFormHandleT FPDFDOCInitFormFillEnvironment(             FpdfDocumentT document,             FpdfFormFillInfo formInfo         )` | `internal` | L1006 |
| `method` | `internal static void FPDFDOCExitFormFillEnvironment(FpdfFormHandleT hHandle)` | `internal` | L1045 |
| `method` | `internal static void FORMOnAfterLoadPage(FpdfPageT page, FpdfFormHandleT hHandle)` | `internal` | L1070 |
| `method` | `internal static void FORMOnBeforeClosePage(FpdfPageT page, FpdfFormHandleT hHandle)` | `internal` | L1088 |
| `method` | `internal static void FORMDoDocumentJSAction(FpdfFormHandleT hHandle)` | `internal` | L1106 |
| `method` | `internal static void FORMDoDocumentOpenAction(FpdfFormHandleT hHandle)` | `internal` | L1124 |
| `method` | `internal static void FORMDoDocumentAAction(FpdfFormHandleT hHandle, uint aaType)` | `internal` | L1143 |
| `method` | `internal static void FORMDoPageAAction(FpdfPageT page, FpdfFormHandleT hHandle, uint aaType)` | `internal` | L1163 |
| `method` | `internal static bool FORMOnMouseMove(             FpdfFormHandleT hHandle,             FpdfPageT page,             int modifier,             double page_x,             double page_y         )` | `internal` | L1183 |
| `method` | `internal static bool FORMOnMouseWheel(             FpdfFormHandleT hHandle,             FpdfPageT page,             int modifier,             FSPointF page_coord,             int delta_x,             int delta_y         )` | `internal` | L1213 |
| `method` | `internal static bool FORMOnFocus(             FpdfFormHandleT hHandle,             FpdfPageT page,             int modifier,             double page_x,             double page_y         )` | `internal` | L1262 |
| `method` | `internal static bool FORMOnLButtonDown(             FpdfFormHandleT hHandle,             FpdfPageT page,             int modifier,             double page_x,             double page_y         )` | `internal` | L1290 |
| `method` | `internal static bool FORMOnRButtonDown(             FpdfFormHandleT hHandle,             FpdfPageT page,             int modifier,             double page_x,             double page_y         )` | `internal` | L1310 |
| `method` | `internal static bool FORMOnLButtonUp(             FpdfFormHandleT hHandle,             FpdfPageT page,             int modifier,             double page_x,             double page_y         )` | `internal` | L1342 |
| `method` | `internal static bool FORMOnRButtonUp(             FpdfFormHandleT hHandle,             FpdfPageT page,             int modifier,             double page_x,             double page_y         )` | `internal` | L1362 |
| `method` | `internal static bool FORMOnLButtonDoubleClick(             FpdfFormHandleT hHandle,             FpdfPageT page,             int modifier,             double page_x,             double page_y         )` | `internal` | L1390 |
| `method` | `internal static bool FORMOnKeyDown(             FpdfFormHandleT hHandle,             FpdfPageT page,             uint nKeyCode,             uint modifier         )` | `internal` | L1422 |
| `method` | `internal static bool FORMOnKeyUp(             FpdfFormHandleT hHandle,             FpdfPageT page,             uint nKeyCode,             uint modifier         )` | `internal` | L1448 |
| `method` | `internal static bool FORMOnChar(             FpdfFormHandleT hHandle,             FpdfPageT page,             int nChar,             uint modifier         )` | `internal` | L1474 |
| `method` | `internal static string FORMGetFocusedText(FpdfFormHandleT hHandle, FpdfPageT page) //, IntPtr buffer, uint buflen)` | `internal` | L1501 |
| `method` | `internal static string FORMGetSelectedText(FpdfFormHandleT hHandle, FpdfPageT page) //, IntPtr buffer, uint buflen)` | `internal` | L1529 |
| `method` | `internal static void FORMReplaceAndKeepSelection(             FpdfFormHandleT hHandle,             FpdfPageT page,             [MarshalAs(UnmanagedType.LPWStr)] string wsText         )` | `internal` | L1560 |
| `method` | `internal static void FORMReplaceSelection(             FpdfFormHandleT hHandle,             FpdfPageT page,             [MarshalAs(UnmanagedType.LPWStr)] string wsText         )` | `internal` | L1587 |
| `method` | `internal static bool FORMSelectAllText(FpdfFormHandleT hHandle, FpdfPageT page)` | `internal` | L1610 |
| `method` | `internal static bool FORMCanUndo(FpdfFormHandleT hHandle, FpdfPageT page)` | `internal` | L1629 |
| `method` | `internal static bool FORMCanRedo(FpdfFormHandleT hHandle, FpdfPageT page)` | `internal` | L1648 |
| `method` | `internal static bool FORMUndo(FpdfFormHandleT hHandle, FpdfPageT page)` | `internal` | L1666 |
| `method` | `internal static bool FORMRedo(FpdfFormHandleT hHandle, FpdfPageT page)` | `internal` | L1684 |
| `method` | `internal static bool FORMForceToKillFocus(FpdfFormHandleT hHandle)` | `internal` | L1703 |
| `method` | `internal static bool FORMGetFocusedAnnot(             FpdfFormHandleT handle,             out int page_index,             FpdfAnnotationT annot         )` | `internal` | L1725 |
| `method` | `internal static bool FORM_SetFocusedAnnot(FpdfFormHandleT handle, FpdfAnnotationT annot)` | `internal` | L1749 |
| `method` | `internal static int FPDFPageHasFormFieldAtPoint(             FpdfFormHandleT hHandle,             FpdfPageT page,             double page_x,             double page_y         )` | `internal` | L1770 |
| `method` | `internal static int FPDFPageFormFieldZOrderAtPoint(             FpdfFormHandleT hHandle,             FpdfPageT page,             double page_x,             double page_y         )` | `internal` | L1796 |
| `method` | `internal static void FPDFSetFormFieldHighlightColor(             FpdfFormHandleT hHandle,             int fieldType,             int color         )` | `internal` | L1823 |
| `method` | `internal static void FPDFSetFormFieldHighlightAlpha(FpdfFormHandleT hHandle, byte alpha)` | `internal` | L1846 |
| `method` | `internal static void FPDFRemoveFormFieldHighlight(FpdfFormHandleT hHandle)` | `internal` | L1863 |
| `method` | `internal static void FPDFFFLDraw(             FpdfFormHandleT hHandle,             FpdfBitmapT bitmap,             FpdfPageT page,             int start_x,             int start_y,             int size_x,             int size_y,             uint rotate,             FpdfRenderFlags flags         )` | `internal` | L1889 |
| `method` | `internal static int FPDFGetFormType(FpdfDocumentT document)` | `internal` | L1927 |
| `method` | `internal static bool FORMSetIndexSelected(             FpdfFormHandleT hHandle,             FpdfPageT page,             int index,             int selected         )` | `internal` | L1951 |
| `method` | `internal static bool FORMIsIndexSelected(FpdfFormHandleT hHandle, FpdfPageT page, int index)` | `internal` | L1980 |
| `method` | `internal static bool FPDFLoadXFA(FpdfDocumentT document)` | `internal` | L1999 |
| `method` | `internal static int FORMGetTextDirection(FpdfFormHandleT handle, FpdfAnnotationT annot)` | `internal` | L2012 |
| `method` | `internal static bool FORMSetTextDirection(             FpdfFormHandleT handle,             FpdfAnnotationT annot,             int direction         )` | `internal` | L2024 |
| `method` | `internal static int FPDFDocGetJavaScriptActionCount(FpdfDocumentT document)` | `internal` | L118 |
| `method` | `internal static FpdfJavascriptActionT FPDFDocGetJavaScriptAction(             FpdfDocumentT document,             int index         )` | `internal` | L136 |
| `method` | `internal static void FPDFDocCloseJavaScriptAction(FpdfJavascriptActionT javascript)` | `internal` | L148 |
| `method` | `internal static string FPDFJavaScriptActionGetName(FpdfJavascriptActionT javascript) //, out ushort buffer, uint buflen)` | `internal` | L166 |
| `method` | `internal static string FPDFJavaScriptActionGetScript(FpdfJavascriptActionT javascript) //, out ushort buffer, uint buflen)` | `internal` | L196 |
| `method` | `internal static bool FPDFImportPagesByIndex(             FpdfDocumentT dest_doc,             FpdfDocumentT src_doc,             int[] page_indices,             uint length,             int index         )` | `internal` | L189 |
| `method` | `internal static bool FPDFImportPages(             FpdfDocumentT dest_doc,             FpdfDocumentT src_doc,             string pagerange,             int index         )` | `internal` | L221 |
| `method` | `internal static FpdfDocumentT FPDFImportNPagesToOne(             FpdfDocumentT src_doc,             float output_width,             float output_height,             uint num_pages_on_x_axis,             uint num_pages_on_y_axis         )` | `internal` | L258 |
| `method` | `internal static FpdfXobjectT FPDFNewXObjectFromPage(             FpdfDocumentT dest_doc,             FpdfDocumentT src_doc,             int src_page_index         )` | `internal` | L285 |
| `method` | `internal static void FPDFCloseXObject(FpdfXobjectT xobject)` | `internal` | L302 |
| `method` | `internal static FpdfPageobjectT FPDFNewFormObjectFromXObject(FpdfXobjectT xobject)` | `internal` | L316 |
| `method` | `internal static bool FPDFCopyViewerPreferences(             FpdfDocumentT dest_doc,             FpdfDocumentT src_doc         )` | `internal` | L330 |
| `method` | `internal static int FPDFRenderPageBitmapWithColorSchemeStart(             FpdfBitmapT bitmap,             FpdfPageT page,             int start_x,             int start_y,             int size_x,             int size_y,             int rotate,             int flags,             FpdfColorScheme color_scheme,             IFSdkPause pause         )` | `internal` | L133 |
| `method` | `internal static int FPDF_RenderPageBitmapStart(             FpdfBitmapT bitmap,             FpdfPageT page,             int start_x,             int start_y,             int size_x,             int size_y,             int rotate,             int flags,             IFSdkPause pause         )` | `internal` | L217 |
| `method` | `internal static int FPDF_RenderPageContinue(FpdfPageT page, IFSdkPause pause)` | `internal` | L281 |
| `method` | `internal static void FPDF_RenderPageClose(FpdfPageT page)` | `internal` | L318 |
| `method` | `internal static bool FPDFSaveAsCopy(             FpdfDocumentT document,             Stream pFileWrite,             int flags,             int fileVersion = 0         )` | `internal` | L74 |
| `method` | `internal static int FPDFTextGetCharIndexFromTextIndex(             FpdfTextpageT text_page,             int nTextIndex         )` | `internal` | L59 |
| `method` | `internal static int FPDFTextGetTextIndexFromCharIndex(             FpdfTextpageT text_page,             int nCharIndex         )` | `internal` | L77 |
| `method` | `internal static int FPDFGetSignatureCount(FpdfDocumentT document)` | `internal` | L193 |
| `method` | `internal static FpdfSignatureT FPDFGetSignatureObject(FpdfDocumentT document, int index)` | `internal` | L213 |
| `method` | `internal static byte[] FPDFSignatureObjGetContents(FpdfSignatureT signature) //, IntPtr buffer, uint length)` | `internal` | L234 |
| `method` | `internal static int[] FPDFSignatureObjGetByteRange(FpdfSignatureT signature) //, out int buffer, uint length)` | `internal` | L270 |
| `method` | `internal static string FPDFSignatureObjGetSubFilter(FpdfSignatureT signature) //, out sbyte buffer, uint length)` | `internal` | L297 |
| `method` | `internal static string FPDFSignatureObjGetReason(FpdfSignatureT signature) //, IntPtr buffer, uint length)` | `internal` | L328 |
| `method` | `internal static string FPDFSignatureObjGetTime(FpdfSignatureT signature) //, out byte buffer, uint length)` | `internal` | L361 |
| `method` | `internal static int FPDFSignatureObjGetDocMDPPermission(FpdfSignatureT signature)` | `internal` | L382 |
| `method` | `internal static FpdfStructtreeT FPDFStructTreeGetForPage(FpdfPageT page)` | `internal` | L850 |
| `method` | `internal static void FPDFStructTreeClose(FpdfStructtreeT struct_tree)` | `internal` | L866 |
| `method` | `internal static int FPDFStructTreeCountChildren(FpdfStructtreeT struct_tree)` | `internal` | L882 |
| `method` | `internal static FpdfStructelementT FPDFStructTreeGetChildAtIndex(             FpdfStructtreeT struct_tree,             int index         )` | `internal` | L900 |
| `method` | `internal static string FPDFStructElementGetAltText(FpdfStructelementT struct_element) //, IntPtr buffer, uint buflen)` | `internal` | L924 |
| `method` | `internal static string FPDFStructElementGetActualText(FpdfStructelementT struct_element) //, IntPtr buffer, uint buflen)` | `internal` | L957 |
| `method` | `internal static string FPDFStructElementGetID(FpdfStructelementT struct_element) //, IntPtr buffer, uint buflen)` | `internal` | L990 |
| `method` | `internal static string FPDFStructElementGetLang(FpdfStructelementT struct_element) //, IntPtr buffer, uint buflen)` | `internal` | L1023 |
| `method` | `internal static string FPDFStructElementGetStringAttribute(             FpdfStructelementT struct_element,             string attr_name         ) //, IntPtr buffer, uint buflen)` | `internal` | L1057 |
| `method` | `internal static int FPDFStructElementGetMarkedContentID(FpdfStructelementT struct_element)` | `internal` | L1098 |
| `method` | `internal static string FPDFStructElementGetType(FpdfStructelementT struct_element) //, IntPtr buffer, uint buflen)` | `internal` | L1120 |
| `method` | `internal static string FPDFStructElementGetObjType(FpdfStructelementT struct_element) //, IntPtr buffer, uint buflen)` | `internal` | L1153 |
| `method` | `internal static string FPDFStructElementGetTitle(FpdfStructelementT struct_element) //, IntPtr buffer, uint buflen)` | `internal` | L1186 |
| `method` | `internal static int FPDFStructElementCountChildren(FpdfStructelementT struct_element)` | `internal` | L1214 |
| `method` | `internal static FpdfStructelementT FPDFStructElementGetChildAtIndex(             FpdfStructelementT struct_element,             int index         )` | `internal` | L1233 |
| `method` | `internal static int FPDFStructElementGetChildMarkedContentID(             FpdfStructelementT struct_element,             int index         )` | `internal` | L1254 |
| `method` | `internal static FpdfStructelementT FPDFStructElementGetParent(             FpdfStructelementT struct_element         )` | `internal` | L1274 |
| `method` | `internal static int FPDFStructElementGetAttributeCount(FpdfStructelementT struct_element)` | `internal` | L1292 |
| `method` | `internal static FpdfStructelementAttrT FPDFStructElementGetAttributeAtIndex(             FpdfStructelementT struct_element,             int index         )` | `internal` | L1311 |
| `method` | `internal static int FPDFStructElementAttrGetCount(FpdfStructelementAttrT struct_attribute)` | `internal` | L1330 |
| `method` | `internal static string FPDFStructElementAttrGetName(             FpdfStructelementAttrT struct_attribute,             int index         ) //, IntPtr buffer, uint buflen, out uint out_buflen)` | `internal` | L1350 |
| `method` | `internal static string FPDFStructElementGetExpansion(FpdfStructelementT struct_element)` | `internal` | L1395 |
| `method` | `internal static FpdfStructelementAttrValueT FPDFStructElementAttrGetValue(             FpdfStructelementAttrT struct_attribute,             string name         )` | `internal` | L1417 |
| `method` | `internal static int FPDFStructElementAttrCountChildren(FpdfStructelementAttrValueT value)` | `internal` | L1440 |
| `method` | `internal static FpdfStructelementAttrValueT FPDFStructElementAttrGetChildAtIndex(             FpdfStructelementAttrValueT value,             int index         )` | `internal` | L1452 |
| `method` | `internal static int FPDFStructElementAttrGetType(FpdfStructelementAttrValueT value)` | `internal` | L1467 |
| `method` | `internal static bool FPDFStructElementAttrGetBooleanValue(             FpdfStructelementAttrValueT value,             out int out_value         )` | `internal` | L1479 |
| `method` | `internal static bool FPDFStructElementAttrGetNumberValue(             FpdfStructelementAttrValueT value,             out float out_value         )` | `internal` | L1494 |
| `method` | `internal static string FPDFStructElementAttrGetStringValue(FpdfStructelementAttrValueT value)` | `internal` | L1509 |
| `method` | `internal static string FPDFStructElementAttrGetBlobValue(FpdfStructelementAttrValueT value)` | `internal` | L1543 |
| `method` | `[Obsolete("PDFium 2026: FPDF_StructElement_Attr_GetType by name is replaced by value-based API. Retained for compatibility.")]         internal static int FPDFStructElementAttrGetType(             FpdfStructelementAttrT struct_attribute,             string name         )` | `internal` | L1582 |
| `method` | `[Obsolete("PDFium 2026: FPDF_StructElement_Attr_GetBooleanValue by name is replaced by value-based API. Retained for compatibility.")]         internal static bool FPDFStructElementAttrGetBooleanValue(             FpdfStructelementAttrT struct_attribute,             string name,             out int out_value         )` | `internal` | L1624 |
| `method` | `[Obsolete("PDFium 2026: FPDF_StructElement_Attr_GetNumberValue by name is replaced by value-based API. Retained for compatibility.")]         internal static bool FPDFStructElementAttrGetNumberValue(             FpdfStructelementAttrT struct_attribute,             string name,             out float out_value         )` | `internal` | L1672 |
| `method` | `[Obsolete("PDFium 2026: FPDF_StructElement_Attr_GetStringValue by name is replaced by value-based API. Retained for compatibility.")]         internal static string FPDFStructElementAttrGetStringValue(             FpdfStructelementAttrT struct_attribute,             string name         )` | `internal` | L1719 |
| `method` | `[Obsolete("PDFium 2026: FPDF_StructElement_Attr_GetBlobValue by name is replaced by value-based API. Retained for compatibility.")]         internal static string FPDFStructElementAttrGetBlobValue(             FpdfStructelementAttrT struct_attribute,             string name         )` | `internal` | L1784 |
| `method` | `internal static int FPDFStructElementGetMarkedContentIdCount(             FpdfStructelementT struct_element         )` | `internal` | L1848 |
| `method` | `internal static int FPDFStructElementGetMarkedContentIdAtIndex(             FpdfStructelementT struct_element,             int index         )` | `internal` | L1869 |
| `method` | `internal static IntPtr FPDFGetDefaultTTFMap()` | `internal` | L122 |
| `method` | `internal static void FPDFAddInstalledFont(IntPtr mapper, string face, uint charset)` | `internal` | L141 |
| `method` | `internal static void FPDFSetSystemFontInfo(IntPtr pFontInfo)` | `internal` | L166 |
| `method` | `[HandleProcessCorruptedStateExceptions]         internal static IntPtr FPDFGetDefaultSystemFontInfo()` | `internal` | L187 |
| `method` | `internal static void FPDFFreeDefaultSystemFontInfo(IntPtr pFontInfo)` | `internal` | L228 |
| `method` | `internal static int FPDFGetDefaultTTFMapCount()` | `internal` | L240 |
| `method` | `internal static FpdfCharsetFontMap FPDFGetDefaultTTFMapEntry(int index)` | `internal` | L256 |
| `method` | `internal static FpdfTextpageT FPDFTextLoadPage(FpdfPageT page)` | `internal` | L806 |
| `method` | `internal static void FPDFTextClosePage(FpdfTextpageT text_page)` | `internal` | L823 |
| `method` | `internal static int FPDFTextCountChars(FpdfTextpageT text_page)` | `internal` | L842 |
| `method` | `internal static string FPDFTextGetUnicode(FpdfTextpageT text_page, int index)` | `internal` | L863 |
| `method` | `internal static int FPDFTextIsGenerated(FpdfTextpageT text_page, int index)` | `internal` | L887 |
| `method` | `internal static int FPDFTextIsHyphen(FpdfTextpageT text_page, int index)` | `internal` | L907 |
| `method` | `internal static int FPDFTextHasUnicodeMapError(FpdfTextpageT text_page, int index)` | `internal` | L927 |
| `method` | `internal static double FPDFTextGetFontSize(FpdfTextpageT text_page, int index)` | `internal` | L948 |
| `method` | `internal static string FPDFTextGetFontInfo(             FpdfTextpageT text_page,             int index,             out PdfFxfontFlags flags         ) //,  IntPtr buffer, uint buflen, out int flags)` | `internal` | L973 |
| `method` | `internal static int FPDFTextGetFontWeight(FpdfTextpageT text_page, int index)` | `internal` | L1007 |
| `method` | `internal static int FPDFTextGetTextRenderMode(FpdfTextpageT text_page, int index)` | `internal` | L1028 |
| `method` | `internal static int FPDFTextGetTextRenderModeCore(             FpdfTextpageT text_page,             int index,             Func<FpdfTextpageT, int, FpdfPageobjectT> getTextObjectFunc,             Func<FpdfPageobjectT, int> getTextObjRenderModeFunc,             Func<FpdfTextpageT, int, int> legacyGetRenderModeFunc         )` | `internal` | L1045 |
| `method` | `internal static FpdfPageobjectT FPDFTextGetTextObject(FpdfTextpageT text_page, int index)` | `internal` | L1082 |
| `method` | `internal static bool FPDFTextGetFillColor(             FpdfTextpageT text_page,             int index,             out uint R,             out uint G,             out uint B,             out uint A         )` | `internal` | L1104 |
| `method` | `internal static bool FPDFTextGetStrokeColor(             FpdfTextpageT text_page,             int index,             out uint R,             out uint G,             out uint B,             out uint A         )` | `internal` | L1141 |
| `method` | `internal static float FPDFTextGetCharAngle(FpdfTextpageT text_page, int index)` | `internal` | L1175 |
| `method` | `internal static bool FPDFTextGetCharBox(             FpdfTextpageT text_page,             int index,             out double left,             out double right,             out double bottom,             out double top         )` | `internal` | L1200 |
| `method` | `internal static bool FPDFTextGetLooseCharBox(             FpdfTextpageT text_page,             int index,             FSRectF rect         )` | `internal` | L1238 |
| `method` | `internal static bool FPDFTextGetMatrix(FpdfTextpageT text_page, int index, FSMatrix matrix)` | `internal` | L1269 |
| `method` | `internal static bool FPDFTextGetCharOrigin(             FpdfTextpageT text_page,             int index,             out double x,             out double y         )` | `internal` | L1296 |
| `method` | `internal static int FPDFTextGetCharIndexAtPos(             FpdfTextpageT text_page,             double x,             double y,             double xTolerance,             double yTolerance         )` | `internal` | L1325 |
| `method` | `internal static int FPDFTextGetText(             FpdfTextpageT text_page,             int start_index,             int count,             byte[] result         )` | `internal` | L1359 |
| `method` | `internal static int FPDFTextCountRects(FpdfTextpageT text_page, int start_index, int count)` | `internal` | L1403 |
| `method` | `internal static bool FPDFTextGetRect(             FpdfTextpageT text_page,             int rect_index,             out double left,             out double top,             out double right,             out double bottom         )` | `internal` | L1430 |
| `method` | `internal static string FPDFTextGetBoundedText(             FpdfTextpageT text_page,             double left,             double top,             double right,             double bottom         ) //, byte[] buffer, int buflen)` | `internal` | L1476 |
| `method` | `internal static FpdfSchhandleT FPDFTextFindStart(             FpdfTextpageT text_page,             [MarshalAs(UnmanagedType.LPWStr)] string findwhat,             uint flags,             int start_index         )` | `internal` | L1529 |
| `method` | `internal static bool FPDFTextFindNext(FpdfSchhandleT handle)` | `internal` | L1550 |
| `method` | `internal static bool FPDFTextFindPrev(FpdfSchhandleT handle)` | `internal` | L1567 |
| `method` | `internal static int FPDFTextGetSchResultIndex(FpdfSchhandleT handle)` | `internal` | L1584 |
| `method` | `internal static int FPDFTextGetSchCount(FpdfSchhandleT handle)` | `internal` | L1601 |
| `method` | `internal static void FPDFTextFindClose(FpdfSchhandleT handle)` | `internal` | L1618 |
| `method` | `internal static FpdfPagelinkT FPDFLinkLoadWebLinks(FpdfTextpageT text_page)` | `internal` | L1637 |
| `method` | `internal static int FPDFLinkCountWebLinks(FpdfPagelinkT link_page)` | `internal` | L1653 |
| `method` | `internal static string FPDFLinkGetURL(FpdfPagelinkT link_page, int link_index) //, byte[] buffer, int buflen)` | `internal` | L1681 |
| `method` | `internal static int FPDFLinkCountRects(FpdfPagelinkT link_page, int link_index)` | `internal` | L1712 |
| `method` | `internal static bool FPDFLinkGetRect(             FpdfPagelinkT link_page,             int link_index,             int rect_index,             out double left,             out double top,             out double right,             out double bottom         )` | `internal` | L1738 |
| `method` | `internal static bool FPDFLinkGetTextRange(             FpdfPagelinkT link_page,             int link_index,             out int start_char_index,             out int char_count         )` | `internal` | L1777 |
| `method` | `internal static void FPDFLinkCloseWebLinks(FpdfPagelinkT link_page)` | `internal` | L1804 |
| `method` | `internal static byte[] FPDFPageGetDecodedThumbnailData(FpdfPageT page) //, IntPtr buffer, uint buflen)` | `internal` | L83 |
| `method` | `internal static byte[] FPDFPageGetRawThumbnailData(FpdfPageT page) //, IntPtr buffer, uint buflen)` | `internal` | L114 |
| `method` | `internal static FpdfBitmapT FPDFPageGetThumbnailAsBitmap(FpdfPageT page)` | `internal` | L135 |
| `method` | `internal static void FPDFPageSetMediaBox(             FpdfPageT page,             float left,             float bottom,             float right,             float top         )` | `internal` | L489 |
| `method` | `internal static void FPDFPageSetCropBox(             FpdfPageT page,             float left,             float bottom,             float right,             float top         )` | `internal` | L512 |
| `method` | `internal static void FPDFPageSetBleedBox(             FpdfPageT page,             float left,             float bottom,             float right,             float top         )` | `internal` | L535 |
| `method` | `internal static void FPDFPageSetTrimBox(             FpdfPageT page,             float left,             float bottom,             float right,             float top         )` | `internal` | L558 |
| `method` | `internal static void FPDFPageSetArtBox(             FpdfPageT page,             float left,             float bottom,             float right,             float top         )` | `internal` | L581 |
| `method` | `internal static bool FPDFPageGetMediaBox(             FpdfPageT page,             out float left,             out float bottom,             out float right,             out float top         )` | `internal` | L606 |
| `method` | `internal static bool FPDFPageGetCropBox(             FpdfPageT page,             out float left,             out float bottom,             out float right,             out float top         )` | `internal` | L638 |
| `method` | `internal static bool FPDFPageGetBleedBox(             FpdfPageT page,             out float left,             out float bottom,             out float right,             out float top         )` | `internal` | L670 |
| `method` | `internal static bool FPDFPageGetTrimBox(             FpdfPageT page,             out float left,             out float bottom,             out float right,             out float top         )` | `internal` | L702 |
| `method` | `internal static bool FPDFPageGetArtBox(             FpdfPageT page,             out float left,             out float bottom,             out float right,             out float top         )` | `internal` | L734 |
| `method` | `internal static bool FPDFPageTransFormWithClip(             FpdfPageT page,             FSMatrix matrix,             FSRectF clipRect         )` | `internal` | L768 |
| `method` | `internal static void FPDFPageObjTransformClipPath(             FpdfPageobjectT page_object,             double a,             double b,             double c,             double d,             double e,             double f         )` | `internal` | L803 |
| `method` | `internal static FpdfClippathT FPDFPageObjGetClipPath(FpdfPageobjectT page_object)` | `internal` | L828 |
| `method` | `internal static int FPDFClipPathCountPaths(FpdfClippathT clip_path)` | `internal` | L842 |
| `method` | `internal static int FPDFClipPathCountPathSegments(FpdfClippathT clip_path, int path_index)` | `internal` | L858 |
| `method` | `internal static FpdfPathsegmentT FPDFClipPathGetPathSegment(             FpdfClippathT clip_path,             int path_index,             int segment_index         )` | `internal` | L877 |
| `method` | `internal static FpdfClippathT FPDFCreateClipPath(             float left,             float bottom,             float right,             float top         )` | `internal` | L899 |
| `method` | `internal static void FPDFDestroyClipPath(FpdfClippathT clipPath)` | `internal` | L917 |
| `method` | `internal static void FPDFPageInsertClipPath(FpdfPageT page, FpdfClippathT clipPath)` | `internal` | L934 |
| `field` | `private static readonly FPDF_GetBlockDelegate _getBlockDelegate` | `private` | L1115 |
| `field` | `private static readonly FPDF_SaveBlockDelegate _saveBlockDelegate` | `private` | L1117 |
| `method` | `private static int FPDF_GetBlock(IntPtr param, uint position, IntPtr buffer, uint size)` | `private` | L1119 |
| `method` | `private static int FPDF_SaveBlock(IntPtr fileWrite, IntPtr data, uint size)` | `private` | L1135 |
| `nested-type` | `internal  class FPDF_FILEACCESS` | `internal` | L1159 |
| `nested-type` | `internal  class FPDF_FILEWRITE` | `internal` | L1167 |
| `method` | `internal static void FPDFInitLibraryWithConfig(FpdfLibraryConfig config)` | `internal` | L1184 |
| `method` | `internal static void FPDFInitLibrary()` | `internal` | L1206 |
| `method` | `internal static void FPDFDestroyLibrary()` | `internal` | L1229 |
| `method` | `internal static void FPDFSetSandBoxPolicy(uint policy, bool enable)` | `internal` | L1253 |
| `method` | `internal static FpdfDocumentT FPDFLoadDocument(string file_path, string password)` | `internal` | L1271 |
| `method` | `internal static FpdfDocumentT FPDFLoadMemDocument(             [MarshalAs(UnmanagedType.LPArray)] byte[] data_buf,             int size,             string password         )` | `internal` | L1312 |
| `method` | `internal static FpdfDocumentT FPDFLoadMemDocument64(             [MarshalAs(UnmanagedType.LPArray)] byte[] data_buf,             int size,             string password         )` | `internal` | L1353 |
| `method` | `internal static FpdfDocumentT FPDFLoadCustomDocument(Stream input, string password, int id)` | `internal` | L1394 |
| `method` | `internal static bool FPDFGetFileVersion(FpdfDocumentT doc, out int fileVersion)` | `internal` | L1440 |
| `method` | `internal static uint FPDFGetLastError()` | `internal` | L1458 |
| `method` | `internal static bool FPDFDocumentHasValidCrossReferenceTable(FpdfDocumentT document)` | `internal` | L1479 |
| `method` | `internal static int[] FPDFGetTrailerEnds(FpdfDocumentT document) //, out uint buffer, uint length)` | `internal` | L1500 |
| `method` | `internal static uint FPDFGetDocPermissions(FpdfDocumentT document)` | `internal` | L1530 |
| `method` | `internal static int FPDFGetDocUserPermissions(FpdfDocumentT document)` | `internal` | L1549 |
| `method` | `internal static int FPDFGetSecurityHandlerRevision(FpdfDocumentT document)` | `internal` | L1567 |
| `method` | `internal static int FPDFGetPageCount(FpdfDocumentT document)` | `internal` | L1583 |
| `method` | `internal static FpdfPageT FPDFLoadPage(FpdfDocumentT document, int page_index)` | `internal` | L1601 |
| `method` | `internal static float FPDFGetPageWidthF(FpdfPageT page)` | `internal` | L1618 |
| `method` | `internal static double FPDFGetPageWidth(FpdfPageT page)` | `internal` | L1638 |
| `method` | `internal static float FPDFGetPageHeightF(FpdfPageT page)` | `internal` | L1655 |
| `method` | `internal static double FPDFGetPageHeight(FpdfPageT page)` | `internal` | L1675 |
| `method` | `internal static bool FPDFGetPageBoundingBox(FpdfPageT page, FSRectF rect)` | `internal` | L1693 |
| `method` | `internal static bool FPDFGetPageSizeByIndexF(             FpdfDocumentT document,             int page_index,             FSSizeF size         )` | `internal` | L1718 |
| `method` | `internal static int FPDFGetPageSizeByIndex(             FpdfDocumentT document,             int page_index,             out double width,             out double height         )` | `internal` | L1755 |
| `method` | `internal static void FPDFRenderPage(             IntPtr dc,             FpdfPageT page,             int start_x,             int start_y,             int size_x,             int size_y,             uint rotate,             FpdfRenderFlags flags         )` | `internal` | L1796 |
| `method` | `internal static void FPDFRenderPageBitmap(             FpdfBitmapT bitmap,             FpdfPageT page,             int start_x,             int start_y,             int size_x,             int size_y,             uint rotate,             FpdfRenderFlags flags         )` | `internal` | L1828 |
| `method` | `internal static void FPDFRenderPageBitmapWithMatrix(             FpdfBitmapT bitmap,             FpdfPageT page,             FSMatrix matrix,             FSRectF clipping,             FpdfRenderFlags flags         )` | `internal` | L1866 |
| `method` | `internal static void FPDFClosePage(FpdfPageT page)` | `internal` | L1900 |
| `method` | `internal static void FPDFCloseDocument(FpdfDocumentT document)` | `internal` | L1916 |
| `method` | `internal static bool FPDFDeviceToPage(             FpdfPageT page,             int start_x,             int start_y,             int size_x,             int size_y,             uint rotate,             int device_x,             int device_y,             out double page_x,             out double page_y         )` | `internal` | L1946 |
| `method` | `internal static bool FPDFPageToDevice(             FpdfPageT page,             int start_x,             int start_y,             int size_x,             int size_y,             uint rotate,             double page_x,             double page_y,             out int device_x,             out int device_y         )` | `internal` | L1995 |
| `method` | `internal static FpdfBitmapT FPDFBitmapCreate(int width, int height, int alpha)` | `internal` | L2041 |
| `method` | `internal static FpdfBitmapT FPDFBitmapCreateEx(             int width,             int height,             int format,             IntPtr first_scan,             int stride         )` | `internal` | L2064 |
| `method` | `internal static uint FPDFBitmapGetFormat(FpdfBitmapT bitmap)` | `internal` | L2087 |
| `method` | `internal static void FPDFBitmapFillRect(             FpdfBitmapT bitmap,             int left,             int top,             int width,             int height,             int color         )` | `internal` | L2112 |
| `method` | `internal static IntPtr FPDFBitmapGetBuffer(FpdfBitmapT bitmap)` | `internal` | L2138 |
| `method` | `internal static int FPDFBitmapGetWidth(FpdfBitmapT bitmap)` | `internal` | L2155 |
| `method` | `internal static int FPDFBitmapGetHeight(FpdfBitmapT bitmap)` | `internal` | L2172 |
| `method` | `internal static int FPDFBitmapGetStride(FpdfBitmapT bitmap)` | `internal` | L2190 |
| `method` | `internal static void FPDFBitmapDestroy(FpdfBitmapT bitmap)` | `internal` | L2208 |
| `method` | `internal static bool FPDFVIEWERREFGetPrintScaling(FpdfDocumentT document)` | `internal` | L2224 |
| `method` | `internal static int FPDFVIEWERREFGetNumCopies(FpdfDocumentT document)` | `internal` | L2240 |
| `method` | `internal static FpdfPagerangeT FPDFVIEWERREFGetPrintPageRange(FpdfDocumentT document)` | `internal` | L2256 |
| `method` | `internal static long FPDFVIEWERREFGetPrintPageRangeCount(FpdfPagerangeT pagerange)` | `internal` | L2272 |
| `method` | `internal static int FPDFVIEWERREFGetPrintPageRangeElement(             FpdfPagerangeT pagerange,             ulong index         )` | `internal` | L2290 |
| `method` | `internal static uint FPDFVIEWERREFGetDuplex(FpdfDocumentT document)` | `internal` | L2310 |
| `method` | `internal static string FPDFVIEWERREFGetName(FpdfDocumentT document, string key) //, ref byte buffer, uint length)` | `internal` | L2334 |
| `method` | `internal static int FPDFCountNamedDests(FpdfDocumentT document)` | `internal` | L2367 |
| `method` | `internal static FpdfDestT FPDFGetNamedDestByName(FpdfDocumentT document, string name)` | `internal` | L2384 |
| `method` | `internal static FpdfDestT FPDFGetNamedDest(             FpdfDocumentT document,             int index,             out string name         ) //, IntPtr buffer, out int buflen)` | `internal` | L2414 |
| `method` | `internal static int FPDFGetXFAPacketCount(FpdfDocumentT document)` | `internal` | L2449 |
| `method` | `internal static string FPDFGetXFAPacketName(FpdfDocumentT document, int index) //, IntPtr buffer, uint buflen)` | `internal` | L2473 |
| `method` | `internal static string FPDFGetXFAPacketContent(FpdfDocumentT document, int index) //, IntPtr buffer, uint buflen, out uint out_buflen)` | `internal` | L2512 |
| `nested-type` | `internal  class MemoryMappedHandle` | `internal` | L17 |
| `nested-type` | `internal  class MappedViewHandle` | `internal` | L34 |
| `method` | `[DllImport("kernel32.dll", SetLastError = true)]         private static extern bool IsWow64Process2(             IntPtr process,             out ushort processMachine,             out ushort nativeMachine         )` | `private` | L55 |
| `method` | `[DllImport(             "kernel32",             EntryPoint = "LoadLibraryW",             SetLastError = true,             CharSet = CharSet.Auto         )]         private static extern IntPtr LoadLibraryWin(             [MarshalAs(UnmanagedType.LPTStr)] string lpFileName         )` | `private` | L71 |
| `method` | `[DllImport("libdl.so.2", EntryPoint = "dlopen")]         private static extern IntPtr dlopenLinux(string filename, int flags)` | `private` | L90 |
| `method` | `[DllImport("libdl.dylib", EntryPoint = "dlopen")]         private static extern IntPtr dlopenOSX(string filename, int flags)` | `private` | L102 |
| `method` | `[DllImport("Kernel32.dll", EntryPoint = "FreeLibrary", SetLastError = true)]         private static extern bool FreeLibraryWin(IntPtr handle)` | `private` | L111 |
| `method` | `[DllImport("libdl.so.2", EntryPoint = "dlclose")]         private static extern int dlcloseLinux(IntPtr handle)` | `private` | L119 |
| `method` | `[DllImport("libdl.dylib", EntryPoint = "dlclose")]         private static extern int dlcloseOSX(IntPtr handle)` | `private` | L127 |
| `method` | `[DllImport("Kernel32.dll", EntryPoint = "GetModuleHandleA", SetLastError = true)]         private static extern IntPtr GetModuleHandleWin(             [MarshalAs(UnmanagedType.LPStr)] string name         )` | `private` | L140 |
| `method` | `[DllImport("Gdi32.dll", EntryPoint = "SetWorldTransform", SetLastError = true)]         private static extern void SetWorldTransformWin(             IntPtr hdc,             [MarshalAs(UnmanagedType.LPStruct)] FSMatrix pMatrix         )` | `private` | L159 |
| `method` | `[DllImport("Gdi32.dll", EntryPoint = "IntersectClipRect", SetLastError = true)]         private static extern int IntersectClipRectWin(             IntPtr hdc,             int left,             int top,             int right,             int bottom         )` | `private` | L176 |
| `method` | `[DllImport(             "kernel32.dll",             CharSet = CharSet.Unicode,             EntryPoint = "SetDllDirectoryW",             SetLastError = true         )]         [return: MarshalAs(UnmanagedType.Bool)]         private static extern bool SetDllDirectoryWin(string lpPathName)` | `private` | L196 |
| `method` | `[DllImport("kernel32.dll", EntryPoint = "GetModuleFileNameW", SetLastError = true)]         private static extern int GetModuleFileNameWin(             [In] IntPtr hModule,             [MarshalAs(UnmanagedType.LPWStr)] [Out] StringBuilder lpFilename,             [MarshalAs(UnmanagedType.U4)] [In] int nSize         )` | `private` | L230 |
| `method` | `[DllImport("libdl.dylib", EntryPoint = "dladdr")]         private static extern int dladdrOSX(IntPtr hModule, out DlInfo info)` | `private` | L249 |
| `method` | `[DllImport(             "kernel32.dll",             EntryPoint = "CreateFileMapping",             SetLastError = true,             CharSet = CharSet.Auto         )]         private static extern MemoryMappedHandle CreateFileMappingWin(             SafeHandle hFile,             IntPtr lpFileMappingAttributes,             FileMapProtection flProtect,             uint dwMaximumSizeHigh,             uint dwMaximumSizeLow,             [MarshalAs(UnmanagedType.LPTStr)] string lpName         )` | `private` | L269 |
| `method` | `[DllImport("kernel32.dll", EntryPoint = "CloseHandle", SetLastError = true)]         [return: MarshalAs(UnmanagedType.Bool)]         private static extern bool CloseHandleWin(IntPtr hObject)` | `private` | L290 |
| `method` | `[DllImport("kernel32.dll", EntryPoint = "MapViewOfFile", SetLastError = true)]         private static extern MappedViewHandle MapViewOfFileWin(             SafeHandle hFileMappingObject,             FileMapAccess dwDesiredAccess,             uint dwFileOffsetHigh,             uint dwFileOffsetLow,             uint dwNumberOfBytesToMap         )` | `private` | L305 |
| `method` | `[DllImport("kernel32.dll", EntryPoint = "UnmapViewOfFile", SetLastError = true)]         private static extern bool UnmapViewOfFileWin(IntPtr lpBaseAddress)` | `private` | L320 |
| `method` | `[DllImport("gdi32.dll", EntryPoint = "SetGraphicsMode")]         private static extern int SetGraphicsModeWin(IntPtr hdc, int iMode)` | `private` | L328 |
| `method` | `[DllImport("gdi32.dll", EntryPoint = "ModifyWorldTransform")]         private static extern bool ModifyWorldTransformWin(             IntPtr hdc,             [In] ref XForm lpXform,             uint iMode         )` | `private` | L340 |
| `method` | `[DllImport("gdi32.dll", EntryPoint = "SetViewportOrgEx")]         private static extern bool SetViewportOrgExWin(             IntPtr hdc,             int X,             int Y,             out LPoint lpPoint         )` | `private` | L358 |
| `method` | `[DllImport("User32.dll", EntryPoint = "GetKeyboardState", SetLastError = true)]         private static extern int GetKeyboardStateWin(byte[] pbKeyState)` | `private` | L374 |
| `method` | `[DllImport("gdi32.dll", EntryPoint = "DeleteObject")]         [return: MarshalAs(UnmanagedType.Bool)]         private static extern bool DeleteObjectWin([In] IntPtr hObject)` | `private` | L382 |
| `method` | `[DllImport("gdi32.dll", EntryPoint = "GetDeviceCaps")]         private static extern int GetDeviceCapsWin(IntPtr hdc, int nIndex)` | `private` | L391 |
| `method` | `[DllImport("gdi32.dll", EntryPoint = "Rectangle")]         private static extern bool RectangleWin(             IntPtr hdc,             int nLeftRect,             int nTopRect,             int nRightRect,             int nBottomRect         )` | `private` | L406 |
| `method` | `[DllImport("gdi32.dll", EntryPoint = "CreateCompatibleDC", SetLastError = true)]         private static extern IntPtr CreateCompatibleDCWin([In] IntPtr hdc)` | `private` | L420 |
| `method` | `[DllImport("user32.dll", EntryPoint = "GetDC")]         private static extern IntPtr GetDCWin(IntPtr hWnd)` | `private` | L428 |
| `method` | `[DllImport("gdi32.dll", EntryPoint = "CreateCompatibleBitmap")]         private static extern IntPtr CreateCompatibleBitmapWin(             [In] IntPtr hdc,             int nWidth,             int nHeight         )` | `private` | L440 |
| `method` | `[DllImport("gdi32.dll", EntryPoint = "SelectObject")]         private static extern IntPtr SelectObjectWin([In] IntPtr hdc, [In] IntPtr hgdiobj)` | `private` | L452 |
| `method` | `[DllImport("gdi32.dll", EntryPoint = "CreateSolidBrush")]         private static extern IntPtr CreateSolidBrushWin(int crColor)` | `private` | L460 |
| `method` | `[DllImport("User32.dll", EntryPoint = "ToAscii", SetLastError = true)]         private static extern int ToAsciiWin(             int uVirtKey,             int uScanCode,             byte[] lpbKeyState,             byte[] lpChar,             int uFlags         )` | `private` | L478 |
| `method` | `[DllImport("User32.dll", EntryPoint = "ToUnicode", SetLastError = true)]         private static extern int ToUnicodeWin(             int uVirtKey,             int uScanCode,             byte[] lpbKeyState,             byte[] lpChar,             int buflen,             int uFlags         )` | `private` | L536 |

### `DotPdfium.Native.Pdfium.Enums.FpdfRenderFlags`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Enums/FpdfRenderFlags.cs:L6`](src/DotPdfium.Core/Native/Pdfium/Enums/FpdfRenderFlags.cs#L6)

```csharp
internal  enum FpdfRenderFlags
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `NONE = 0x00` | `internal` | L9 |
| `enum-member` | `ANNOT = 0x01` | `internal` | L12 |
| `enum-member` | `LCD_TEXT = 0x02` | `internal` | L15 |
| `enum-member` | `NO_NATIVETEXT = 0x04` | `internal` | L18 |
| `enum-member` | `GRAYSCALE = 0x08` | `internal` | L21 |
| `enum-member` | `DEBUG_INFO = 0x80` | `internal` | L24 |
| `enum-member` | `NO_CATCH = 0x100` | `internal` | L29 |
| `enum-member` | `RENDER_LIMITEDIMAGECACHE = 0x200` | `internal` | L32 |
| `enum-member` | `RENDER_FORCEHALFTONE = 0x400` | `internal` | L35 |
| `enum-member` | `PRINTING = 0x800` | `internal` | L38 |
| `enum-member` | `REVERSE_BYTE_ORDER = 0x10` | `internal` | L41 |
| `enum-member` | `THUMBNAIL = 0x8000` | `internal` | L46 |
| `enum-member` | `RENDER_NO_SMOOTHTEXT = 0x1000` | `internal` | L49 |
| `enum-member` | `RENDER_NO_SMOOTHIMAGE = 0x2000` | `internal` | L52 |
| `enum-member` | `RENDER_NO_SMOOTHPATH = 0x4000` | `internal` | L55 |

### `DotPdfium.Native.Pdfium.Enums.FpdfTypicalWeight`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Enums/FpdfTypicalWeight.cs:L6`](src/DotPdfium.Core/Native/Pdfium/Enums/FpdfTypicalWeight.cs#L6)

```csharp
internal  enum FpdfTypicalWeight
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `Normal = 400` | `internal` | L8 |
| `enum-member` | `FW_Bold = 700` | `internal` | L9 |

### `DotPdfium.Native.Pdfium.Structs.ActionAddSegment`
- **可见性**：`internal` | **Kind**：`delegate` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FXFileAvail.cs:L6`](src/DotPdfium.Core/Native/Pdfium/Structs/FXFileAvail.cs#L6)

```csharp
internal  delegate ActionAddSegment
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate void ActionAddSegment(IntPtr FX_DOWNLOADHINTS, long offset, long size);` | `internal` | L6 |

### `DotPdfium.Native.Pdfium.Structs.DeleteFontCallback`
- **可见性**：`internal` | **Kind**：`delegate` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs:L118`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs#L118)

```csharp
internal  delegate DeleteFontCallback
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate void DeleteFontCallback(IntPtr pThis, IntPtr hFont);` | `internal` | L118 |

### `DotPdfium.Native.Pdfium.Structs.EnumFontsCallback`
- **可见性**：`internal` | **Kind**：`delegate` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs:L22`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs#L22)

```csharp
internal  delegate EnumFontsCallback
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate void EnumFontsCallback(IntPtr pThis, IntPtr pMapper);` | `internal` | L22 |

### `DotPdfium.Native.Pdfium.Structs.FFI_DoGoToActionCallback`
- **可见性**：`internal` | **Kind**：`delegate` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L230`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L230)

```csharp
internal  delegate FFI_DoGoToActionCallback
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate void FFI_DoGoToActionCallback(         [MarshalAs(UnmanagedType.LPStruct)] FpdfFormFillInfo pThis,         int nPageIndex,         PdfZoomTypes zoomMode,         [MarshalAs(UnmanagedType.LPArray, ArraySubType = UnmanagedType.R4, SizeParamIndex = 4)]             float[] fPosArray,         int sizeofArray     );` | `internal` | L230 |

### `DotPdfium.Native.Pdfium.Structs.FFI_DoURIActionCallback`
- **可见性**：`internal` | **Kind**：`delegate` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L214`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L214)

```csharp
internal  delegate FFI_DoURIActionCallback
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate void FFI_DoURIActionCallback(         [MarshalAs(UnmanagedType.LPStruct)] FpdfFormFillInfo pThis,         [MarshalAs(UnmanagedType.LPStr)] string bsURI     );` | `internal` | L214 |

### `DotPdfium.Native.Pdfium.Structs.FFI_ExecuteNamedActionCallback`
- **可见性**：`internal` | **Kind**：`delegate` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L183`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L183)

```csharp
internal  delegate FFI_ExecuteNamedActionCallback
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate void FFI_ExecuteNamedActionCallback(         [MarshalAs(UnmanagedType.LPStruct)] FpdfFormFillInfo pThis,         [MarshalAs(UnmanagedType.LPStr)] string namedAction     );` | `internal` | L183 |

### `DotPdfium.Native.Pdfium.Structs.FFI_GetCurrentPageCallback`
- **可见性**：`internal` | **Kind**：`delegate` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L156`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L156)

```csharp
internal  delegate FFI_GetCurrentPageCallback
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate IntPtr FFI_GetCurrentPageCallback(         [MarshalAs(UnmanagedType.LPStruct)] FpdfFormFillInfo pThis,         IntPtr document     );` | `internal` | L156 |

### `DotPdfium.Native.Pdfium.Structs.FFI_GetLocalTimeCallback`
- **可见性**：`internal` | **Kind**：`delegate` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L117`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L117)

```csharp
internal  delegate FFI_GetLocalTimeCallback
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     [return: MarshalAs(UnmanagedType.Struct)]     internal delegate PdfSystemTime FFI_GetLocalTimeCallback(         [MarshalAs(UnmanagedType.LPStruct)] FpdfFormFillInfo pThis     );` | `internal` | L117 |

### `DotPdfium.Native.Pdfium.Structs.FFI_GetPageCallback`
- **可见性**：`internal` | **Kind**：`delegate` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L142`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L142)

```csharp
internal  delegate FFI_GetPageCallback
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate IntPtr FFI_GetPageCallback(         [MarshalAs(UnmanagedType.LPStruct)] FpdfFormFillInfo pThis,         IntPtr document,         int nPageIndex     );` | `internal` | L142 |

### `DotPdfium.Native.Pdfium.Structs.FFI_GetRotationCallback`
- **可见性**：`internal` | **Kind**：`delegate` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L169`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L169)

```csharp
internal  delegate FFI_GetRotationCallback
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate PdfRotation FFI_GetRotationCallback(         [MarshalAs(UnmanagedType.LPStruct)] FpdfFormFillInfo pThis,         IntPtr page     );` | `internal` | L169 |

### `DotPdfium.Native.Pdfium.Structs.FFI_InvalidateCallback`
- **可见性**：`internal` | **Kind**：`delegate` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L29`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L29)

```csharp
internal  delegate FFI_InvalidateCallback
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate void FFI_InvalidateCallback(         [MarshalAs(UnmanagedType.LPStruct)] FpdfFormFillInfo pThis,         IntPtr page,         [MarshalAs(UnmanagedType.R8)] double left,         [MarshalAs(UnmanagedType.R8)] double top,         [MarshalAs(UnmanagedType.R8)] double right,         [MarshalAs(UnmanagedType.R8)] double bottom     );` | `internal` | L29 |

### `DotPdfium.Native.Pdfium.Structs.FFI_KillTimerCallback`
- **可见性**：`internal` | **Kind**：`delegate` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L105`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L105)

```csharp
internal  delegate FFI_KillTimerCallback
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate void FFI_KillTimerCallback(         [MarshalAs(UnmanagedType.LPStruct)] FpdfFormFillInfo pThis,         int nTimerID     );` | `internal` | L105 |

### `DotPdfium.Native.Pdfium.Structs.FFI_OnChangeCallback`
- **可见性**：`internal` | **Kind**：`delegate` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L128`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L128)

```csharp
internal  delegate FFI_OnChangeCallback
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate void FFI_OnChangeCallback(         [MarshalAs(UnmanagedType.LPStruct)] FpdfFormFillInfo pThis     );` | `internal` | L128 |

### `DotPdfium.Native.Pdfium.Structs.FFI_OutputSelectedRectCallback`
- **可见性**：`internal` | **Kind**：`delegate` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L51`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L51)

```csharp
internal  delegate FFI_OutputSelectedRectCallback
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate void FFI_OutputSelectedRectCallback(         [MarshalAs(UnmanagedType.LPStruct)] FpdfFormFillInfo pThis,         IntPtr page,         [MarshalAs(UnmanagedType.R8)] double left,         [MarshalAs(UnmanagedType.R8)] double top,         [MarshalAs(UnmanagedType.R8)] double right,         [MarshalAs(UnmanagedType.R8)] double bottom     );` | `internal` | L51 |

### `DotPdfium.Native.Pdfium.Structs.FFI_SetCursorCallback`
- **可见性**：`internal` | **Kind**：`delegate` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L67`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L67)

```csharp
internal  delegate FFI_SetCursorCallback
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate void FFI_SetCursorCallback(         [MarshalAs(UnmanagedType.LPStruct)] FpdfFormFillInfo pThis,         PdfCursorTypes nCursorType     );` | `internal` | L67 |

### `DotPdfium.Native.Pdfium.Structs.FFI_SetTextFieldFocusCallback`
- **可见性**：`internal` | **Kind**：`delegate` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L198`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L198)

```csharp
internal  delegate FFI_SetTextFieldFocusCallback
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate void FFI_SetTextFieldFocusCallback(         [MarshalAs(UnmanagedType.LPStruct)] FpdfFormFillInfo pThis,         [MarshalAs(UnmanagedType.LPWStr)] string value,         [MarshalAs(UnmanagedType.I4)] int valueLen,         [MarshalAs(UnmanagedType.Bool)] bool is_focus,         IntPtr field     );` | `internal` | L198 |

### `DotPdfium.Native.Pdfium.Structs.FFI_SetTimerCallback`
- **可见性**：`internal` | **Kind**：`delegate` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L92`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L92)

```csharp
internal  delegate FFI_SetTimerCallback
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate int FFI_SetTimerCallback(         [MarshalAs(UnmanagedType.LPStruct)] FpdfFormFillInfo pThis,         int uElapse,         TimerCallback lpTimerFunc     );` | `internal` | L92 |

### `DotPdfium.Native.Pdfium.Structs.FPDF_FORMFILLINFO1`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L354`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L354)

```csharp
internal  class FPDF_FORMFILLINFO1
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `public  int Version` | `public` | L360 |
| `field` | `public  ReleaseCallback Release` | `public` | L367 |
| `field` | `public  FFI_InvalidateCallback FFI_Invalidate` | `public` | L374 |
| `field` | `public  FFI_OutputSelectedRectCallback FFI_OutputSelectedRect` | `public` | L381 |
| `field` | `public  FFI_SetCursorCallback FFI_SetCursor` | `public` | L388 |
| `field` | `public  FFI_SetTimerCallback FFI_SetTimer` | `public` | L395 |
| `field` | `public  FFI_KillTimerCallback FFI_KillTimer` | `public` | L402 |
| `field` | `public  FFI_GetLocalTimeCallback FFI_GetLocalTime` | `public` | L409 |
| `field` | `public  FFI_OnChangeCallback FFI_OnChange` | `public` | L416 |
| `field` | `public  FFI_GetPageCallback FFI_GetPage` | `public` | L423 |
| `field` | `public  FFI_GetCurrentPageCallback FFI_GetCurrentPage` | `public` | L430 |
| `field` | `public  FFI_GetRotationCallback FFI_GetRotation` | `public` | L437 |
| `field` | `public  FFI_ExecuteNamedActionCallback FFI_ExecuteNamedAction` | `public` | L444 |
| `field` | `public  FFI_SetTextFieldFocusCallback FFI_SetTextFieldFocus` | `public` | L451 |
| `field` | `public  FFI_DoURIActionCallback FFI_DoURIAction` | `public` | L458 |
| `field` | `public  FFI_DoGoToActionCallback FFI_DoGoToAction` | `public` | L465 |
| `field` | `private  IntPtr m_pJsPlatform` | `private` | L470 |

### `DotPdfium.Native.Pdfium.Structs.FpdfActionT`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfActionT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfActionT.cs#L8)

```csharp
internal  struct FpdfActionT
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L16 |
| `property` | `public static FpdfActionT Null` | `public` | L19 |
| `constructor` | `FpdfActionT(IntPtr ptr)` | `private` | L21 |
| `method` | `FpdfActionT IHandle<FpdfActionT>.SetToNull()` | `private` | L26 |

### `DotPdfium.Native.Pdfium.Structs.FpdfAnnotationT`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfAnnotationT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfAnnotationT.cs#L8)

```csharp
internal  struct FpdfAnnotationT
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L16 |
| `property` | `public static FpdfAnnotationT Null` | `public` | L19 |
| `constructor` | `FpdfAnnotationT(IntPtr ptr)` | `private` | L21 |
| `method` | `FpdfAnnotationT IHandle<FpdfAnnotationT>.SetToNull()` | `private` | L26 |

### `DotPdfium.Native.Pdfium.Structs.FpdfAttachmentT`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfAttachmentT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfAttachmentT.cs#L8)

```csharp
internal  struct FpdfAttachmentT
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L16 |
| `property` | `public static FpdfAttachmentT Null` | `public` | L19 |
| `constructor` | `FpdfAttachmentT(IntPtr ptr)` | `private` | L21 |
| `method` | `FpdfAttachmentT IHandle<FpdfAttachmentT>.SetToNull()` | `private` | L26 |

### `DotPdfium.Native.Pdfium.Structs.FpdfAvailT`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfAvailT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfAvailT.cs#L8)

```csharp
internal  struct FpdfAvailT
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L16 |
| `property` | `public static FpdfAvailT Null` | `public` | L19 |
| `constructor` | `FpdfAvailT(IntPtr ptr)` | `private` | L21 |
| `method` | `FpdfAvailT IHandle<FpdfAvailT>.SetToNull()` | `private` | L26 |

### `DotPdfium.Native.Pdfium.Structs.FpdfBitmapT`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfBitmapT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfBitmapT.cs#L8)

```csharp
internal  struct FpdfBitmapT
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L16 |
| `property` | `public static FpdfBitmapT Null` | `public` | L19 |
| `property` | `internal IntPtr Handle` | `internal` | L21 |
| `constructor` | `internal FpdfBitmapT(IntPtr ptr)` | `internal` | L27 |
| `method` | `FpdfBitmapT IHandle<FpdfBitmapT>.SetToNull()` | `private` | L32 |

### `DotPdfium.Native.Pdfium.Structs.FpdfBookmarkT`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfBookmarkT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfBookmarkT.cs#L8)

```csharp
internal  struct FpdfBookmarkT
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L16 |
| `property` | `public static FpdfBookmarkT Null` | `public` | L19 |
| `constructor` | `FpdfBookmarkT(IntPtr ptr)` | `private` | L21 |
| `method` | `FpdfBookmarkT IHandle<FpdfBookmarkT>.SetToNull()` | `private` | L26 |

### `DotPdfium.Native.Pdfium.Structs.FpdfCharsetFontMap`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfCharsetFontMap.cs:L5`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfCharsetFontMap.cs#L5)

```csharp
internal  class FpdfCharsetFontMap
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `public  short Charset` | `public` | L8 |
| `field` | `public  string Fontname` | `public` | L9 |

### `DotPdfium.Native.Pdfium.Structs.FpdfClippathT`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfClippathT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfClippathT.cs#L8)

```csharp
internal  struct FpdfClippathT
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L16 |
| `property` | `public static FpdfClippathT Null` | `public` | L19 |
| `constructor` | `FpdfClippathT(IntPtr ptr)` | `private` | L21 |
| `method` | `FpdfClippathT IHandle<FpdfClippathT>.SetToNull()` | `private` | L26 |

### `DotPdfium.Native.Pdfium.Structs.FpdfColor`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfColor.cs:L5`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfColor.cs#L5)

```csharp
internal  class FpdfColor
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `property` | `public byte A` | `public` | L8 |
| `property` | `public byte R` | `public` | L9 |
| `property` | `public byte G` | `public` | L10 |
| `property` | `public byte B` | `public` | L11 |
| `property` | `public int ARGB` | `public` | L12 |

### `DotPdfium.Native.Pdfium.Structs.FpdfColorScheme`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfColorScheme.cs:L5`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfColorScheme.cs#L5)

```csharp
internal  class FpdfColorScheme
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `public  int PathFillColor` | `public` | L8 |
| `field` | `public  int PathStrokeColor` | `public` | L9 |
| `field` | `public  int TextFillColor` | `public` | L10 |
| `field` | `public  int TextStrokeColor` | `public` | L11 |

### `DotPdfium.Native.Pdfium.Structs.FpdfDestT`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfDestT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfDestT.cs#L8)

```csharp
internal  struct FpdfDestT
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L16 |
| `property` | `public static FpdfDestT Null` | `public` | L19 |
| `constructor` | `FpdfDestT(IntPtr ptr)` | `private` | L21 |
| `method` | `FpdfDestT IHandle<FpdfDestT>.SetToNull()` | `private` | L26 |

### `DotPdfium.Native.Pdfium.Structs.FpdfDocumentT`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfDocumentT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfDocumentT.cs#L8)

```csharp
internal  struct FpdfDocumentT
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L16 |
| `property` | `public static FpdfDocumentT Null` | `public` | L19 |
| `constructor` | `FpdfDocumentT(IntPtr ptr)` | `private` | L21 |
| `method` | `FpdfDocumentT IHandle<FpdfDocumentT>.SetToNull()` | `private` | L26 |

### `DotPdfium.Native.Pdfium.Structs.FpdfFontT`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFontT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFontT.cs#L8)

```csharp
internal  struct FpdfFontT
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L16 |
| `property` | `public static FpdfFontT Null` | `public` | L19 |
| `constructor` | `FpdfFontT(IntPtr ptr)` | `private` | L21 |
| `method` | `FpdfFontT IHandle<FpdfFontT>.SetToNull()` | `private` | L26 |

### `DotPdfium.Native.Pdfium.Structs.FpdfFormFillInfo`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L243`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L243)

```csharp
internal  class FpdfFormFillInfo
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `constructor` | `public FpdfFormFillInfo()` | `public` | L246 |
| `field` | `public  int Version` | `public` | L251 |
| `field` | `public  IntPtr Release` | `public` | L257 |
| `field` | `public  IntPtr FFI_Invalidate` | `public` | L263 |
| `field` | `public  IntPtr FFI_OutputSelectedRect` | `public` | L269 |
| `field` | `public  IntPtr FFI_SetCursor` | `public` | L275 |
| `field` | `public  IntPtr FFI_SetTimer` | `public` | L281 |
| `field` | `public  IntPtr FFI_KillTimer` | `public` | L287 |
| `field` | `public  IntPtr FFI_GetLocalTime` | `public` | L293 |
| `field` | `public  IntPtr FFI_OnChange` | `public` | L299 |
| `field` | `public  IntPtr FFI_GetPage` | `public` | L305 |
| `field` | `public  IntPtr FFI_GetCurrentPage` | `public` | L311 |
| `field` | `public  IntPtr FFI_GetRotation` | `public` | L317 |
| `field` | `public  IntPtr FFI_ExecuteNamedAction` | `public` | L323 |
| `field` | `public  IntPtr FFI_SetTextFieldFocus` | `public` | L329 |
| `field` | `public  IntPtr FFI_DoURIAction` | `public` | L335 |
| `field` | `public  IntPtr FFI_DoGoToAction` | `public` | L341 |
| `field` | `private  IntPtr m_pJsPlatform` | `private` | L346 |
| `property` | `internal IntPtr JsPlatform` | `internal` | L348 |

### `DotPdfium.Native.Pdfium.Structs.FpdfFormHandleT`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormHandleT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormHandleT.cs#L8)

```csharp
internal  struct FpdfFormHandleT
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L16 |
| `property` | `public static FpdfFormHandleT Null` | `public` | L19 |
| `property` | `internal IntPtr Handle` | `internal` | L21 |
| `constructor` | `internal FpdfFormHandleT(IntPtr ptr)` | `internal` | L23 |
| `method` | `FpdfFormHandleT IHandle<FpdfFormHandleT>.SetToNull()` | `private` | L28 |

### `DotPdfium.Native.Pdfium.Structs.FpdfGlyphpathT`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfGlyphpathT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfGlyphpathT.cs#L8)

```csharp
internal  struct FpdfGlyphpathT
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L16 |
| `property` | `public static FpdfGlyphpathT Null` | `public` | L19 |
| `constructor` | `FpdfGlyphpathT(IntPtr ptr)` | `private` | L21 |
| `method` | `FpdfGlyphpathT IHandle<FpdfGlyphpathT>.SetToNull()` | `private` | L26 |

### `DotPdfium.Native.Pdfium.Structs.FpdfImageObjMetaData`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfImageObjMetaData.cs:L5`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfImageObjMetaData.cs#L5)

```csharp
internal  class FpdfImageObjMetaData
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `public  int Width` | `public` | L9 |
| `field` | `public  int Height` | `public` | L12 |
| `field` | `public  float Horizontal_dpi` | `public` | L15 |
| `field` | `public  float Vertical_dpi` | `public` | L18 |
| `field` | `public  int Bits_per_pixel` | `public` | L21 |
| `field` | `public  int Colorspace` | `public` | L24 |
| `field` | `public  int MarkedContentId` | `public` | L28 |

### `DotPdfium.Native.Pdfium.Structs.FpdfJavascriptActionT`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfJavascriptActionT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfJavascriptActionT.cs#L8)

```csharp
internal  struct FpdfJavascriptActionT
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L16 |
| `property` | `public static FpdfJavascriptActionT Null` | `public` | L19 |
| `constructor` | `FpdfJavascriptActionT(IntPtr ptr)` | `private` | L21 |
| `method` | `FpdfJavascriptActionT IHandle<FpdfJavascriptActionT>.SetToNull()` | `private` | L26 |

### `DotPdfium.Native.Pdfium.Structs.FpdfLibraryConfig`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfLibraryConfig.cs:L7`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfLibraryConfig.cs#L7)

```csharp
internal  class FpdfLibraryConfig
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  int Version` | `private` | L12 |
| `field` | `private  IntPtr MPUserFontPaths` | `private` | L18 |
| `field` | `private  IntPtr MPIsolate` | `private` | L23 |
| `field` | `private  uint MV8EmbedderSlot` | `private` | L29 |
| `field` | `private  IntPtr MPPlatform` | `private` | L34 |

### `DotPdfium.Native.Pdfium.Structs.FpdfLinkT`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfLinkT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfLinkT.cs#L8)

```csharp
internal  struct FpdfLinkT
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L16 |
| `property` | `public static FpdfLinkT Null` | `public` | L19 |
| `constructor` | `FpdfLinkT(IntPtr ptr)` | `private` | L21 |
| `method` | `FpdfLinkT IHandle<FpdfLinkT>.SetToNull()` | `private` | L26 |

### `DotPdfium.Native.Pdfium.Structs.FpdfPagelinkT`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfPagelinkT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfPagelinkT.cs#L8)

```csharp
internal  struct FpdfPagelinkT
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L16 |
| `property` | `public static FpdfPagelinkT Null` | `public` | L19 |
| `constructor` | `FpdfPagelinkT(IntPtr ptr)` | `private` | L21 |
| `method` | `FpdfPagelinkT IHandle<FpdfPagelinkT>.SetToNull()` | `private` | L26 |

### `DotPdfium.Native.Pdfium.Structs.FpdfPageobjectmarkT`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfPageobjectmarkT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfPageobjectmarkT.cs#L8)

```csharp
internal  struct FpdfPageobjectmarkT
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L16 |
| `property` | `public static FpdfPageobjectmarkT Null` | `public` | L19 |
| `constructor` | `FpdfPageobjectmarkT(IntPtr ptr)` | `private` | L21 |
| `method` | `FpdfPageobjectmarkT IHandle<FpdfPageobjectmarkT>.SetToNull()` | `private` | L26 |

### `DotPdfium.Native.Pdfium.Structs.FpdfPageobjectT`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfPageobjectT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfPageobjectT.cs#L8)

```csharp
internal  struct FpdfPageobjectT
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L16 |
| `property` | `public static FpdfPageobjectT Null` | `public` | L19 |
| `constructor` | `FpdfPageobjectT(IntPtr ptr)` | `private` | L21 |
| `method` | `FpdfPageobjectT IHandle<FpdfPageobjectT>.SetToNull()` | `private` | L26 |

### `DotPdfium.Native.Pdfium.Structs.FpdfPagerangeT`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfPagerangeT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfPagerangeT.cs#L8)

```csharp
internal  struct FpdfPagerangeT
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L16 |
| `property` | `public static FpdfPagerangeT Null` | `public` | L19 |
| `constructor` | `FpdfPagerangeT(IntPtr ptr)` | `private` | L21 |
| `method` | `FpdfPagerangeT IHandle<FpdfPagerangeT>.SetToNull()` | `private` | L26 |

### `DotPdfium.Native.Pdfium.Structs.FpdfPageT`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfPageT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfPageT.cs#L8)

```csharp
internal  struct FpdfPageT
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L16 |
| `property` | `public static FpdfPageT Null` | `public` | L19 |
| `constructor` | `FpdfPageT(IntPtr ptr)` | `private` | L21 |
| `method` | `FpdfPageT IHandle<FpdfPageT>.SetToNull()` | `private` | L26 |

### `DotPdfium.Native.Pdfium.Structs.FpdfPathsegmentT`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfPathsegmentT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfPathsegmentT.cs#L8)

```csharp
internal  struct FpdfPathsegmentT
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L16 |
| `property` | `public static FpdfPathsegmentT Null` | `public` | L19 |
| `constructor` | `FpdfPathsegmentT(IntPtr ptr)` | `private` | L21 |
| `method` | `FpdfPathsegmentT IHandle<FpdfPathsegmentT>.SetToNull()` | `private` | L26 |

### `DotPdfium.Native.Pdfium.Structs.FpdfSchhandleT`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSchhandleT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSchhandleT.cs#L8)

```csharp
internal  struct FpdfSchhandleT
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L16 |
| `property` | `public static FpdfSchhandleT Null` | `public` | L19 |
| `constructor` | `FpdfSchhandleT(IntPtr ptr)` | `private` | L21 |
| `method` | `FpdfSchhandleT IHandle<FpdfSchhandleT>.SetToNull()` | `private` | L26 |

### `DotPdfium.Native.Pdfium.Structs.FpdfSignatureT`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSignatureT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSignatureT.cs#L8)

```csharp
internal  struct FpdfSignatureT
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L16 |
| `property` | `public static FpdfSignatureT Null` | `public` | L19 |
| `constructor` | `FpdfSignatureT(IntPtr ptr)` | `private` | L21 |
| `method` | `FpdfSignatureT IHandle<FpdfSignatureT>.SetToNull()` | `private` | L26 |

### `DotPdfium.Native.Pdfium.Structs.FpdfStructelementAttrT`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfStructelementAttrT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfStructelementAttrT.cs#L8)

```csharp
internal  struct FpdfStructelementAttrT
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L16 |
| `property` | `public static FpdfStructelementAttrT Null` | `public` | L19 |
| `constructor` | `FpdfStructelementAttrT(IntPtr ptr)` | `private` | L21 |
| `method` | `FpdfStructelementAttrT IHandle<FpdfStructelementAttrT>.SetToNull()` | `private` | L26 |

### `DotPdfium.Native.Pdfium.Structs.FpdfStructelementAttrValueT`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfStructelementAttrValueT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfStructelementAttrValueT.cs#L8)

```csharp
internal  struct FpdfStructelementAttrValueT
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L16 |
| `property` | `public static FpdfStructelementAttrValueT Null` | `public` | L19 |
| `constructor` | `FpdfStructelementAttrValueT(IntPtr ptr)` | `private` | L21 |
| `method` | `FpdfStructelementAttrValueT IHandle<FpdfStructelementAttrValueT>.SetToNull()` | `private` | L26 |

### `DotPdfium.Native.Pdfium.Structs.FpdfStructelementT`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfStructelementT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfStructelementT.cs#L8)

```csharp
internal  struct FpdfStructelementT
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L16 |
| `property` | `public static FpdfStructelementT Null` | `public` | L19 |
| `constructor` | `FpdfStructelementT(IntPtr ptr)` | `private` | L21 |
| `method` | `FpdfStructelementT IHandle<FpdfStructelementT>.SetToNull()` | `private` | L26 |

### `DotPdfium.Native.Pdfium.Structs.FpdfStructtreeT`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfStructtreeT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfStructtreeT.cs#L8)

```csharp
internal  struct FpdfStructtreeT
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L16 |
| `property` | `public static FpdfStructtreeT Null` | `public` | L19 |
| `constructor` | `FpdfStructtreeT(IntPtr ptr)` | `private` | L21 |
| `method` | `FpdfStructtreeT IHandle<FpdfStructtreeT>.SetToNull()` | `private` | L26 |

### `DotPdfium.Native.Pdfium.Structs.FpdfSysfontinfo`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs:L121`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs#L121)

```csharp
internal  class FpdfSysfontinfo
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `constructor` | `public FpdfSysfontinfo()` | `public` | L125 |
| `field` | `public  int Version` | `public` | L130 |
| `field` | `public  ReleaseFontsCallback Release` | `public` | L137 |
| `field` | `public  EnumFontsCallback EnumFonts` | `public` | L144 |
| `field` | `public  MapFontCallback MapFont` | `public` | L151 |
| `field` | `public  GetFontCallback GetFont` | `public` | L158 |
| `field` | `public  GetFontDataCallback GetFontData` | `public` | L165 |
| `field` | `public  GetFaceNameCallback GetFaceName` | `public` | L172 |
| `field` | `public  GetFontCharsetCallback GetFontCharset` | `public` | L179 |
| `field` | `public  DeleteFontCallback DeleteFont` | `public` | L186 |

### `DotPdfium.Native.Pdfium.Structs.FpdfTextpageT`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfTextpageT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfTextpageT.cs#L8)

```csharp
internal  struct FpdfTextpageT
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L16 |
| `property` | `public static FpdfTextpageT Null` | `public` | L19 |
| `constructor` | `FpdfTextpageT(IntPtr ptr)` | `private` | L21 |
| `method` | `FpdfTextpageT IHandle<FpdfTextpageT>.SetToNull()` | `private` | L26 |

### `DotPdfium.Native.Pdfium.Structs.FpdfXobjectT`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfXobjectT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfXobjectT.cs#L8)

```csharp
internal  struct FpdfXobjectT
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L16 |
| `property` | `public static FpdfXobjectT Null` | `public` | L19 |
| `constructor` | `public FpdfXobjectT(IntPtr ptr)` | `public` | L21 |
| `method` | `FpdfXobjectT IHandle<FpdfXobjectT>.SetToNull()` | `private` | L26 |

### `DotPdfium.Native.Pdfium.Structs.FSMatrix`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FSMatrix.cs:L6`](src/DotPdfium.Core/Native/Pdfium/Structs/FSMatrix.cs#L6)

```csharp
internal  class FSMatrix
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `property` | `public float A` | `public` | L9 |
| `property` | `public float B` | `public` | L10 |
| `property` | `public float C` | `public` | L11 |
| `property` | `public float D` | `public` | L12 |
| `property` | `public float E` | `public` | L13 |
| `property` | `public float F` | `public` | L14 |
| `constructor` | `public FSMatrix(float a, float b, float c, float d, float e, float f)` | `public` | L16 |
| `method` | `public override string ToString()` | `public` | L26 |

### `DotPdfium.Native.Pdfium.Structs.FSPointF`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FSPointF.cs:L5`](src/DotPdfium.Core/Native/Pdfium/Structs/FSPointF.cs#L5)

```csharp
internal  class FSPointF
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `property` | `public float X` | `public` | L8 |
| `property` | `public float Y` | `public` | L9 |
| `constructor` | `public FSPointF()` | `public` | L11 |
| `constructor` | `public FSPointF(float x, float y)` | `public` | L13 |

### `DotPdfium.Native.Pdfium.Structs.FSQuadPointsF`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FSQuadPointsF.cs:L5`](src/DotPdfium.Core/Native/Pdfium/Structs/FSQuadPointsF.cs#L5)

```csharp
internal  class FSQuadPointsF
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `public  float X1` | `public` | L8 |
| `field` | `public  float Y1` | `public` | L9 |
| `field` | `public  float X2` | `public` | L10 |
| `field` | `public  float Y2` | `public` | L11 |
| `field` | `public  float X3` | `public` | L12 |
| `field` | `public  float Y3` | `public` | L13 |
| `field` | `public  float X4` | `public` | L14 |
| `field` | `public  float Y4` | `public` | L15 |

### `DotPdfium.Native.Pdfium.Structs.FSRectF`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FSRectF.cs:L5`](src/DotPdfium.Core/Native/Pdfium/Structs/FSRectF.cs#L5)

```csharp
internal  class FSRectF
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `property` | `public float Left` | `public` | L8 |
| `property` | `public float Top` | `public` | L9 |
| `property` | `public float Right` | `public` | L10 |
| `property` | `public float Bottom` | `public` | L11 |
| `constructor` | `public FSRectF(float left, float top, float right, float bottom)` | `public` | L13 |
| `constructor` | `public FSRectF()` | `public` | L21 |

### `DotPdfium.Native.Pdfium.Structs.FSSizeF`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FSSizeF.cs:L5`](src/DotPdfium.Core/Native/Pdfium/Structs/FSSizeF.cs#L5)

```csharp
internal  class FSSizeF
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `property` | `public float Width` | `public` | L8 |
| `property` | `public float Height` | `public` | L9 |
| `constructor` | `public FSSizeF()` | `public` | L11 |
| `constructor` | `public FSSizeF(float width, float height)` | `public` | L13 |

### `DotPdfium.Native.Pdfium.Structs.FuncIsDataAvail`
- **可见性**：`internal` | **Kind**：`delegate` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FXFileAvail.cs:L9`](src/DotPdfium.Core/Native/Pdfium/Structs/FXFileAvail.cs#L9)

```csharp
internal  delegate FuncIsDataAvail
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate int FuncIsDataAvail(IntPtr FX_FILEAVAIL, long offset, long size);` | `internal` | L9 |

### `DotPdfium.Native.Pdfium.Structs.FuncNeedToPauseNow`
- **可见性**：`internal` | **Kind**：`delegate` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/IFSdkPause.cs:L6`](src/DotPdfium.Core/Native/Pdfium/Structs/IFSdkPause.cs#L6)

```csharp
internal  delegate FuncNeedToPauseNow
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate int FuncNeedToPauseNow(IntPtr clientData);` | `internal` | L6 |

### `DotPdfium.Native.Pdfium.Structs.FXDownLoadHints`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FXDownLoadHints.cs:L5`](src/DotPdfium.Core/Native/Pdfium/Structs/FXDownLoadHints.cs#L5)

```csharp
internal  class FXDownLoadHints
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `public  int Version` | `public` | L9 |
| `field` | `public  ActionAddSegment AddSegment` | `public` | L26 |

### `DotPdfium.Native.Pdfium.Structs.FXFileAvail`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FXFileAvail.cs:L13`](src/DotPdfium.Core/Native/Pdfium/Structs/FXFileAvail.cs#L13)

```csharp
internal  class FXFileAvail
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `public  int Version` | `public` | L17 |
| `field` | `public  FuncIsDataAvail IsDataAvail` | `public` | L34 |

### `DotPdfium.Native.Pdfium.Structs.GetFaceNameCallback`
- **可见性**：`internal` | **Kind**：`delegate` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs:L93`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs#L93)

```csharp
internal  delegate GetFaceNameCallback
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     //[CLSCompliant(false)]     internal delegate UIntPtr GetFaceNameCallback(         IntPtr pThis,         IntPtr hFont,         IntPtr buffer,         UIntPtr buf_size     );` | `internal` | L93 |

### `DotPdfium.Native.Pdfium.Structs.GetFontCallback`
- **可见性**：`internal` | **Kind**：`delegate` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs:L61`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs#L61)

```csharp
internal  delegate GetFontCallback
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate IntPtr GetFontCallback(IntPtr pThis, IntPtr face);` | `internal` | L61 |

### `DotPdfium.Native.Pdfium.Structs.GetFontCharsetCallback`
- **可见性**：`internal` | **Kind**：`delegate` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs:L109`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs#L109)

```csharp
internal  delegate GetFontCharsetCallback
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate int GetFontCharsetCallback(IntPtr pThis, IntPtr hFont);` | `internal` | L109 |

### `DotPdfium.Native.Pdfium.Structs.GetFontDataCallback`
- **可见性**：`internal` | **Kind**：`delegate` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs:L74`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs#L74)

```csharp
internal  delegate GetFontDataCallback
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     //[CLSCompliant(false)]     internal delegate UIntPtr GetFontDataCallback(         IntPtr pThis,         IntPtr hFont,         uint table,         IntPtr buffer,         UIntPtr buf_size     );` | `internal` | L74 |

### `DotPdfium.Native.Pdfium.Structs.IFSdkPause`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/IFSdkPause.cs:L9`](src/DotPdfium.Core/Native/Pdfium/Structs/IFSdkPause.cs#L9)

```csharp
internal  class IFSdkPause
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `public  int Version` | `public` | L12 |
| `field` | `public  FuncNeedToPauseNow NeedToPauseNow` | `public` | L13 |
| `field` | `public  IntPtr User` | `public` | L14 |

### `DotPdfium.Native.Pdfium.Structs.MapFontCallback`
- **可见性**：`internal` | **Kind**：`delegate` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs:L42`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs#L42)

```csharp
internal  delegate MapFontCallback
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate IntPtr MapFontCallback(         IntPtr pThis,         int weight,         int bItalic,         int charset,         int pitch_family,         IntPtr face,         IntPtr bExact     );` | `internal` | L42 |

### `DotPdfium.Native.Pdfium.Structs.MatrixExpansion`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FSMatrix.cs:L32`](src/DotPdfium.Core/Native/Pdfium/Structs/FSMatrix.cs#L32)

```csharp
internal static class MatrixExpansion
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `public static float[,] Add(this float[,] data, float[,] other)` | `public` | L34 |
| `method` | `public static float[,] Multiply(this float[,] data, float[,] other)` | `public` | L53 |
| `method` | `public static float[,] AsymmetricalMultiply(this float[,] data, float[,] other)` | `public` | L75 |

### `DotPdfium.Native.Pdfium.Structs.ReleaseCallback`
- **可见性**：`internal` | **Kind**：`delegate` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L14`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L14)

```csharp
internal  delegate ReleaseCallback
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate void ReleaseCallback(         [MarshalAs(UnmanagedType.LPStruct)] FpdfFormFillInfo pThis     );` | `internal` | L14 |

### `DotPdfium.Native.Pdfium.Structs.ReleaseFontsCallback`
- **可见性**：`internal` | **Kind**：`delegate` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs:L12`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs#L12)

```csharp
internal  delegate ReleaseFontsCallback
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate void ReleaseFontsCallback(IntPtr pThis);` | `internal` | L12 |

### `DotPdfium.Native.Pdfium.Structs.TimerCallback`
- **可见性**：`internal` | **Kind**：`delegate` | **源码**：[`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L77`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L77)

```csharp
internal  delegate TimerCallback
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate void TimerCallback(int idEvent);` | `internal` | L77 |

### `DotPdfium.Native.Structs.DlInfo`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Native/Structs/DlInfo.cs:L19`](src/DotPdfium.Core/Native/Structs/DlInfo.cs#L19)

```csharp
internal  class DlInfo
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  string Dli_Fname` | `private` | L22 |
| `field` | `private  IntPtr Dli_Fbase` | `private` | L23 |
| `field` | `private  string Dli_Sname` | `private` | L26 |
| `field` | `private  IntPtr Dli_Saddr` | `private` | L27 |
| `property` | `internal string FileName` | `internal` | L29 |
| `property` | `internal IntPtr FileBase` | `internal` | L30 |
| `property` | `internal string SymbolName` | `internal` | L31 |
| `property` | `internal IntPtr SymbolAddress` | `internal` | L32 |

### `DotPdfium.Native.Structs.FileMapProtection`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Structs/FileMapProtection.cs:L5`](src/DotPdfium.Core/Native/Structs/FileMapProtection.cs#L5)

```csharp
internal  enum FileMapProtection
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `PageReadonly = 0x02` | `internal` | L8 |
| `enum-member` | `PageReadWrite = 0x04` | `internal` | L9 |
| `enum-member` | `PageWriteCopy = 0x08` | `internal` | L10 |
| `enum-member` | `PageExecuteRead = 0x20` | `internal` | L11 |
| `enum-member` | `PageExecuteReadWrite = 0x40` | `internal` | L12 |
| `enum-member` | `SectionCommit = 0x8000000` | `internal` | L13 |
| `enum-member` | `SectionImage = 0x1000000` | `internal` | L14 |
| `enum-member` | `SectionNoCache = 0x10000000` | `internal` | L15 |
| `enum-member` | `SectionReserve = 0x4000000` | `internal` | L16 |

### `DotPdfium.Native.Structs.HitTestValues`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Core/Native/Structs/HitTestValues.cs:L3`](src/DotPdfium.Core/Native/Structs/HitTestValues.cs#L3)

```csharp
internal  enum HitTestValues
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `HTERROR = -2` | `internal` | L5 |
| `enum-member` | `HTTRANSPARENT = -1` | `internal` | L6 |
| `enum-member` | `HTNOWHERE = 0` | `internal` | L7 |
| `enum-member` | `HTCLIENT = 1` | `internal` | L8 |
| `enum-member` | `HTCAPTION = 2` | `internal` | L9 |
| `enum-member` | `HTSYSMENU = 3` | `internal` | L10 |
| `enum-member` | `HTGROWBOX = 4` | `internal` | L11 |
| `enum-member` | `HTMENU = 5` | `internal` | L12 |
| `enum-member` | `HTHSCROLL = 6` | `internal` | L13 |
| `enum-member` | `HTVSCROLL = 7` | `internal` | L14 |
| `enum-member` | `HTMINBUTTON = 8` | `internal` | L15 |
| `enum-member` | `HTMAXBUTTON = 9` | `internal` | L16 |
| `enum-member` | `HTLEFT = 10` | `internal` | L17 |
| `enum-member` | `HTRIGHT = 11` | `internal` | L18 |
| `enum-member` | `HTTOP = 12` | `internal` | L19 |
| `enum-member` | `HTTOPLEFT = 13` | `internal` | L20 |
| `enum-member` | `HTTOPRIGHT = 14` | `internal` | L21 |
| `enum-member` | `HTBOTTOM = 15` | `internal` | L22 |
| `enum-member` | `HTBOTTOMLEFT = 16` | `internal` | L23 |
| `enum-member` | `HTBOTTOMRIGHT = 17` | `internal` | L24 |
| `enum-member` | `HTBORDER = 18` | `internal` | L25 |
| `enum-member` | `HTOBJECT = 19` | `internal` | L26 |
| `enum-member` | `HTCLOSE = 20` | `internal` | L27 |
| `enum-member` | `HTHELP = 21` | `internal` | L28 |

### `DotPdfium.Native.Structs.LPoint`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Native/Structs/LPoint.cs:L5`](src/DotPdfium.Core/Native/Structs/LPoint.cs#L5)

```csharp
internal  struct LPoint
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `public  int X` | `public` | L8 |
| `field` | `public  int Y` | `public` | L9 |

### `DotPdfium.Native.Structs.Util`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Native/Structs/Util.cs:L5`](src/DotPdfium.Core/Native/Structs/Util.cs#L5)

```csharp
internal static class Util
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `private static int LOWORD(int n)` | `private` | L7 |
| `method` | `public static int LOWORD(IntPtr n)` | `public` | L12 |

### `DotPdfium.Native.Structs.XForm`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Native/Structs/XForm.cs:L5`](src/DotPdfium.Core/Native/Structs/XForm.cs#L5)

```csharp
internal  struct XForm
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `public  float eM11` | `public` | L8 |
| `field` | `public  float eM12` | `public` | L9 |
| `field` | `public  float eM21` | `public` | L10 |
| `field` | `public  float eM22` | `public` | L11 |
| `field` | `public  float eDx` | `public` | L12 |
| `field` | `public  float eDy` | `public` | L13 |

### `DotPdfium.Rendering.PdfPageRenderer`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Rendering/PdfPageRenderer.cs:L16`](src/DotPdfium.Core/Rendering/PdfPageRenderer.cs#L16)

```csharp
internal sealed class PdfPageRenderer
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private readonly PdfPage _page` | `private` | L18 |
| `constructor` | `internal PdfPageRenderer(PdfPage page)` | `internal` | L20 |
| `method` | `public int GetRenderBufferSize(int width, int height)` | `public` | L25 |
| `method` | `public unsafe PdfRenderBufferInfo RenderToBuffer(             byte[] destination,             int width,             int height,             PdfRotation rotation = PdfRotation.Rotate0,             PdfRenderFlags flags = PdfRenderFlags.Annotations)` | `public` | L31 |
| `method` | `public unsafe PdfRenderBufferInfo RenderToBuffer(byte[] destination, PdfRenderOptions options)` | `public` | L53 |
| `method` | `public Stream RenderStream(             int width,             int height,             float dpiX = 72f,             float dpiY = 72f,             PdfRotation rotation = PdfRotation.Rotate0,             PdfRenderFlags flags = PdfRenderFlags.Annotations)` | `public` | L129 |
| `method` | `public Stream RenderStream(PdfRenderOptions options)` | `public` | L167 |
| `method` | `private PdfRenderBufferInfo RenderToBufferCore(             IntPtr destination,             int pixelWidth,             int pixelHeight,             int offsetX,             int offsetY,             int renderWidth,             int renderHeight,             PdfRotation rotation,             PdfRenderFlags flags,             PdfColor backgroundColor)` | `private` | L197 |
| `method` | `private static void ValidateDimensions(int width, int height)` | `private` | L236 |

### `DotPdfium.Wrapper.AnnotData`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PageLink.cs:L7`](src/DotPdfium.Core/Wrapper/PageLink.cs#L7)

```csharp
internal  class AnnotData
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `property` | `public string Author` | `public` | L9 |
| `property` | `public string Content` | `public` | L10 |
| `property` | `public PdfColor BackColor` | `public` | L11 |
| `property` | `public string FontName` | `public` | L12 |
| `property` | `public double FontSize` | `public` | L13 |

### `DotPdfium.Wrapper.FpdfPageCollection`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PdfPage.cs:L23`](src/DotPdfium.Core/Wrapper/PdfPage.cs#L23)

```csharp
internal  class FpdfPageCollection
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private readonly PdfDocument _doc` | `private` | L25 |
| `field` | `private readonly List<PdfPage> _pages` | `private` | L26 |
| `constructor` | `internal FpdfPageCollection(PdfDocument doc)` | `internal` | L28 |
| `property` | `public int Count` | `public` | L39 |
| `indexer` | `public PdfPage this[int index]` | `public` | L40 |
| `method` | `public IEnumerator<PdfPage> GetEnumerator()` | `public` | L67 |
| `method` | `IEnumerator<PdfPage> IEnumerable<PdfPage>.GetEnumerator()` | `private` | L73 |
| `indexer` | `IPdfPage IPdfPageCollection.this[int index]` | `private` | L75 |
| `method` | `IEnumerator<IPdfPage> IEnumerable<IPdfPage>.GetEnumerator()` | `private` | L77 |
| `method` | `IEnumerator IEnumerable.GetEnumerator()` | `private` | L83 |
| `method` | `public bool Insert(int index, PdfDocument sourceDocument, params int[] srcPageIndices)` | `public` | L85 |
| `method` | `public bool Add(PdfDocument sourceDocument, params int[] srcPageIndices)` | `public` | L129 |
| `method` | `public PdfPage Insert(int index, double width, double height)` | `public` | L137 |
| `method` | `public PdfPage Add(double width, double height)` | `public` | L160 |
| `method` | `public void RemoveAt(int index)` | `public` | L168 |
| `method` | `public void Remove(PdfPage page)` | `public` | L184 |
| `method` | `public void Move(int sourceIndex, int destinationIndex)` | `public` | L191 |
| `method` | `public void Clear()` | `public` | L216 |
| `method` | `bool IPdfPageCollection.Insert(int index, IPdfDocument sourceDocument, params int[] sourcePageIndices)` | `private` | L223 |
| `method` | `bool IPdfPageCollection.Add(IPdfDocument sourceDocument, params int[] sourcePageIndices)` | `private` | L233 |
| `method` | `IPdfPage IPdfPageCollection.Insert(int index, double width, double height)` | `private` | L238 |
| `method` | `IPdfPage IPdfPageCollection.Add(double width, double height)` | `private` | L240 |
| `method` | `void IPdfPageCollection.Remove(IPdfPage page)` | `private` | L242 |
| `method` | `public void Dispose()` | `public` | L249 |

### `DotPdfium.Wrapper.Information`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/Information.cs:L8`](src/DotPdfium.Core/Wrapper/Information.cs#L8)

```csharp
internal  class Information
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `property` | `public string Author` | `public` | L10 |
| `property` | `public string Creator` | `public` | L11 |
| `property` | `public DateTime? CreationDate` | `public` | L12 |
| `property` | `public string Keywords` | `public` | L13 |
| `property` | `public DateTime? ModificationDate` | `public` | L14 |
| `property` | `public string Producer` | `public` | L15 |
| `property` | `public string Subject` | `public` | L16 |
| `property` | `public string Title` | `public` | L17 |
| `property` | `public string FileVersion` | `public` | L18 |

### `DotPdfium.Wrapper.PageLink`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PageLink.cs:L19`](src/DotPdfium.Core/Wrapper/PageLink.cs#L19)

```csharp
internal  class PageLink
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `property` | `public PdfAnnotSubtypes Subtypes` | `public` | L21 |
| `property` | `public PdfRectangle Bounds` | `public` | L26 |
| `property` | `public int? TargetPage` | `public` | L31 |
| `property` | `public int? DestinationPageIndex` | `public` | L33 |
| `property` | `public PdfAnnotationType AnnotationType` | `public` | L35 |
| `property` | `public string Uri` | `public` | L40 |
| `property` | `public string Content` | `public` | L42 |
| `property` | `public string Author` | `public` | L44 |
| `property` | `public AnnotData LightAnnot` | `public` | L46 |
| `constructor` | `public PageLink(             PdfAnnotSubtypes subtypes,             PdfRectangle bounds,             int? targetPage,             string uri,             AnnotData lightAnnot         )` | `public` | L48 |

### `DotPdfium.Wrapper.PageLinks`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PageLinks.cs:L10`](src/DotPdfium.Core/Wrapper/PageLinks.cs#L10)

```csharp
internal  class PageLinks
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `property` | `public IList<PageLink> Links` | `public` | L12 |
| `constructor` | `public PageLinks(IList<PageLink> links)` | `public` | L14 |

### `DotPdfium.Wrapper.PagePoint`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Wrapper/PagePoint.cs:L6`](src/DotPdfium.Core/Wrapper/PagePoint.cs#L6)

```csharp
internal  struct PagePoint
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `public static readonly PagePoint Empty` | `public` | L8 |
| `field` | `private readonly int _page` | `private` | L10 |
| `property` | `public int Page` | `public` | L12 |
| `property` | `public PdfPoint Location` | `public` | L14 |
| `property` | `public bool IsValid` | `public` | L16 |
| `constructor` | `public PagePoint(int page, PdfPoint location)` | `public` | L18 |
| `method` | `public bool Equals(PagePoint other)` | `public` | L24 |
| `method` | `public override bool Equals(object obj)` | `public` | L26 |
| `method` | `public override int GetHashCode()` | `public` | L28 |
| `operator` | `public static bool operator ==(PagePoint left, PagePoint right)` | `public` | L36 |
| `operator` | `public static bool operator !=(PagePoint left, PagePoint right)` | `public` | L37 |

### `DotPdfium.Wrapper.PageRectangle`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Wrapper/PageRectangle.cs:L6`](src/DotPdfium.Core/Wrapper/PageRectangle.cs#L6)

```csharp
internal  struct PageRectangle
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `public static readonly PageRectangle Empty` | `public` | L8 |
| `field` | `private readonly int _page` | `private` | L10 |
| `property` | `public int Page` | `public` | L12 |
| `property` | `public PdfRectangle Bounds` | `public` | L14 |
| `property` | `public bool IsValid` | `public` | L16 |
| `constructor` | `public PageRectangle(int page, PdfRectangle bounds)` | `public` | L18 |
| `method` | `public bool Equals(PageRectangle other)` | `public` | L24 |
| `method` | `public override bool Equals(object obj)` | `public` | L26 |
| `method` | `public override int GetHashCode()` | `public` | L28 |
| `operator` | `public static bool operator ==(PageRectangle left, PageRectangle right)` | `public` | L36 |
| `operator` | `public static bool operator !=(PageRectangle left, PageRectangle right)` | `public` | L37 |

### `DotPdfium.Wrapper.PageTextSpan`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Core/Wrapper/PageTextSpan.cs:L5`](src/DotPdfium.Core/Wrapper/PageTextSpan.cs#L5)

```csharp
internal  struct PageTextSpan
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `property` | `public int Page` | `public` | L7 |
| `property` | `public int Offset` | `public` | L8 |
| `property` | `public int Length` | `public` | L9 |
| `constructor` | `public PageTextSpan(int page, int offset, int length)` | `public` | L11 |
| `method` | `public bool Equals(PageTextSpan other)` | `public` | L18 |
| `method` | `public override bool Equals(object obj)` | `public` | L23 |
| `method` | `public override int GetHashCode()` | `public` | L28 |
| `operator` | `public static bool operator ==(PageTextSpan left, PageTextSpan right)` | `public` | L39 |
| `operator` | `public static bool operator !=(PageTextSpan left, PageTextSpan right)` | `public` | L44 |

### `DotPdfium.Wrapper.PdfAction`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PdfAction.cs:L9`](src/DotPdfium.Core/Wrapper/PdfAction.cs#L9)

```csharp
internal  class PdfAction
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `internal static PdfAction Load(FpdfActionT handle)` | `internal` | L11 |
| `constructor` | `PdfAction(FpdfActionT handle)             : base(handle)` | `private` | L16 |
| `property` | `public bool IsNull` | `public` | L19 |
| `method` | `public PdfActionTypes GetActionType()` | `public` | L25 |
| `method` | `public string GetFilePath()` | `public` | L34 |

### `DotPdfium.Wrapper.PdfAnnotation`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PdfAnnotation.cs:L13`](src/DotPdfium.Core/Wrapper/PdfAnnotation.cs#L13)

```csharp
internal  class PdfAnnotation
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private readonly PdfPage _page` | `private` | L15 |
| `method` | `internal static PdfAnnotation Load(PdfPage page, FpdfAnnotationT handle)` | `internal` | L17 |
| `method` | `internal static PdfAnnotation Load(FpdfAnnotationT handle)` | `internal` | L22 |
| `constructor` | `internal PdfAnnotation(PdfPage page, FpdfAnnotationT handle)             : base(handle)` | `internal` | L27 |
| `constructor` | `internal PdfAnnotation(FpdfAnnotationT handle)             : base(handle)` | `internal` | L33 |
| `property` | `public int Index` | `public` | L36 |
| `property` | `PdfAnnotationType IPdfAnnotation.Subtype` | `private` | L38 |
| `property` | `public PdfRectangle Bounds` | `public` | L40 |
| `property` | `public string Contents` | `public` | L50 |
| `property` | `public string Author` | `public` | L56 |
| `property` | `public string ModificationDate` | `public` | L62 |
| `property` | `public DotPdfium.Models.PdfColor Color` | `public` | L64 |
| `property` | `DotPdfium.Models.PdfColor IPdfAnnotation.Color` | `private` | L79 |
| `property` | `public IPdfPage Page` | `public` | L85 |
| `property` | `public bool IsNull` | `public` | L87 |
| `method` | `public bool GetFontColor(PdfFormHandle formHandle, out PdfColor color)` | `public` | L92 |
| `method` | `public bool SetFontColor(PdfFormHandle formHandle, PdfColor color)` | `public` | L111 |
| `method` | `public bool SetFormFieldFlags(PdfFormHandle formHandle, int flags)` | `public` | L121 |
| `property` | `public int Count` | `public` | L132 |
| `property` | `public PdfAnnotSubtypes Subtype` | `public` | L141 |
| `property` | `public FSRectF Rect` | `public` | L150 |
| `property` | `public PdfAnnotFlag Flags` | `public` | L167 |
| `property` | `public bool HasAttachmentPoints` | `public` | L177 |
| `property` | `public long AttachmentPointsCount` | `public` | L186 |
| `method` | `public bool IsSupportedSubtype(PdfAnnotSubtypes subtype)` | `public` | L196 |
| `method` | `public bool AnnotIsObjectSupportedSubtype(PdfAnnotSubtypes subtype)` | `public` | L206 |
| `method` | `public int UpdateObject(PdfPageobject obj)` | `public` | L216 |
| `method` | `public int AddInkStroke(FSPointF points, long point_count)` | `public` | L227 |
| `method` | `public int RemoveInkList()` | `public` | L236 |
| `method` | `public int AppendObject(PdfPageobject obj)` | `public` | L246 |
| `method` | `public PdfPageobject GetObject(int index)` | `public` | L264 |
| `method` | `public int RemoveObject(int index)` | `public` | L274 |
| `method` | `public bool SetColor(PdfAnnotColorType type, int R, int G, int B, int A)` | `public` | L288 |
| `method` | `public PdfColor GetColor(PdfAnnotColorType type)` | `public` | L302 |
| `method` | `public bool SetAttachmentPoints(long quad_index, FSQuadPointsF quad_points)` | `public` | L321 |
| `method` | `public bool AppendAttachmentPoints(FSQuadPointsF quad_points)` | `public` | L335 |
| `method` | `public bool GetAttachmentPoints(long quad_index, FSQuadPointsF quad_points)` | `public` | L346 |
| `method` | `public bool SetRect(FSRectF rect)` | `public` | L360 |
| `method` | `public FSRectF GetRect()` | `public` | L369 |
| `method` | `public int GetVertices(FSPointF buffer, int length)` | `public` | L385 |
| `method` | `public int GetInkListCount()` | `public` | L394 |
| `method` | `public int GetInkListPath(int path_index, FSPointF buffer, int length)` | `public` | L406 |
| `method` | `public bool GetLine(FSPointF start, FSPointF end)` | `public` | L417 |
| `method` | `public bool SetBorder(float horizontal_radius, float vertical_radius, float border_width)` | `public` | L429 |
| `method` | `public bool GetBorder(             out float horizontal_radius,             out float vertical_radius,             out float border_width         )` | `public` | L446 |
| `method` | `public bool HasKey(string key)` | `public` | L465 |
| `method` | `public PdfObjectTypes GetValueType(string key)` | `public` | L475 |
| `method` | `public bool SetStringValue(string key, string value)` | `public` | L486 |
| `method` | `public string GetStringValue(string key)` | `public` | L496 |
| `method` | `public float GetNumberValue(string key)` | `public` | L507 |
| `method` | `public bool SetAP(int appearanceMode, string value)` | `public` | L523 |
| `method` | `public string GetAP(PdfAppearanceStreamModes appearanceMode)` | `public` | L533 |
| `method` | `public PdfAnnotation GetLinkedAnnot(string key)` | `public` | L543 |
| `method` | `public PdfAnnotFlag GetFlags()` | `public` | L552 |
| `method` | `public bool SetFlags(PdfAnnotFlag flags)` | `public` | L562 |
| `method` | `public PdfLink GetLink()` | `public` | L571 |
| `property` | `public string Uri` | `public` | L576 |
| `method` | `public bool SetUri(string uri)` | `public` | L593 |
| `method` | `public bool SetURI(string uri)` | `public` | L600 |
| `method` | `protected override void Dispose(bool disposing)` | `protected` | L605 |

### `DotPdfium.Wrapper.PdfAttachment`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PdfAttachment.cs:L10`](src/DotPdfium.Core/Wrapper/PdfAttachment.cs#L10)

```csharp
internal  class PdfAttachment
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `constructor` | `internal PdfAttachment(FpdfAttachmentT handle)             : base(handle)` | `internal` | L12 |
| `property` | `public bool IsNull` | `public` | L15 |
| `property` | `public string Name` | `public` | L20 |
| `property` | `public string AFRelationship` | `public` | L25 |
| `property` | `public string Description` | `public` | L30 |
| `property` | `public string Subtype` | `public` | L39 |
| `method` | `public byte[] GetData()` | `public` | L44 |
| `method` | `public Stream OpenRead()` | `public` | L54 |
| `method` | `public void Save(string filePath)` | `public` | L63 |
| `method` | `public bool HasKey(string key)` | `public` | L78 |
| `method` | `public int GetValueType(string key)` | `public` | L86 |
| `method` | `public bool SetStringValue(string key, string value)` | `public` | L94 |
| `method` | `public string GetStringValue(string key)` | `public` | L102 |

### `DotPdfium.Wrapper.PdfAvail`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PdfAvail.cs:L12`](src/DotPdfium.Core/Wrapper/PdfAvail.cs#L12)

```csharp
internal  class PdfAvail
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `internal static PdfAvail Load(FpdfAvailT handle)` | `internal` | L14 |
| `constructor` | `PdfAvail(FpdfAvailT handle)             : base(handle)` | `private` | L19 |
| `property` | `public bool IsNull` | `public` | L22 |
| `method` | `public static PdfAvail Create(FXFileAvail file_avail, FPDF_FILEACCESS file)` | `public` | L30 |
| `method` | `public PdfData FPDFAvailIsDocAvail(FXDownLoadHints hints)` | `public` | L41 |
| `method` | `public PdfDocument FPDFAvailGetDocument(string password)` | `public` | L52 |
| `method` | `public PdfData IsPageAvail(int page_index, FXDownLoadHints hints)` | `public` | L64 |
| `method` | `public PdfForm IsFormAvail(FXDownLoadHints hints)` | `public` | L75 |
| `method` | `public PdfLine IsLinearized()` | `public` | L85 |
| `method` | `protected override void Dispose(bool disposing)` | `protected` | L90 |

### `DotPdfium.Wrapper.PdfBitmap`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PdfBitmap.cs:L11`](src/DotPdfium.Core/Wrapper/PdfBitmap.cs#L11)

```csharp
internal  class PdfBitmap
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `internal static PdfBitmap Load(FpdfBitmapT handle)` | `internal` | L13 |
| `constructor` | `PdfBitmap(FpdfBitmapT handle)             : base(handle)` | `private` | L18 |
| `property` | `public bool IsNull` | `public` | L21 |
| `property` | `public IntPtr Scan0` | `public` | L27 |
| `property` | `public int Width` | `public` | L35 |
| `property` | `public int Height` | `public` | L43 |
| `property` | `public int Stride` | `public` | L52 |
| `property` | `public PdfBitmapFormats Format` | `public` | L61 |
| `property` | `public int BytesPerPixel` | `public` | L65 |
| `constructor` | `public PdfBitmap(int width, int height, bool hasAlpha)             : this(NativeMethods.FPDFBitmapCreate(width, height, hasAlpha ? 1 : 0))` | `public` | L73 |
| `constructor` | `public PdfBitmap(             int width,             int height,             PdfBitmapFormats format,             IntPtr first_scan,             int stride         )             : this(                 NativeMethods.FPDFBitmapCreateEx(width, height, format.ToInt(), first_scan, stride)             )` | `public` | L84 |
| `method` | `public void FillRect(int left, int top, int width, int height, int argb)` | `public` | L103 |
| `method` | `public Stream AsStream(double dpiX = 96, double dpiY = 96)` | `public` | L114 |
| `method` | `private int GetBytesPerPixel(PdfBitmapFormats format)` | `private` | L125 |
| `method` | `protected override void Dispose(bool disposing)` | `protected` | L141 |

### `DotPdfium.Wrapper.PdfBitmapStream`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PdfBitmapStream.cs:L8`](src/DotPdfium.Core/Wrapper/PdfBitmapStream.cs#L8)

```csharp
internal sealed class PdfBitmapStream
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private const uint BmpHeaderSize` | `private` | L10 |
| `field` | `private const uint DibHeaderSize` | `private` | L11 |
| `field` | `private const uint PixelArrayOffset` | `private` | L12 |
| `field` | `private const uint CompressionMethod` | `private` | L13 |
| `field` | `private const uint MaskR` | `private` | L14 |
| `field` | `private const uint MaskG` | `private` | L15 |
| `field` | `private const uint MaskB` | `private` | L16 |
| `field` | `private const uint MaskA` | `private` | L17 |
| `field` | `private readonly PdfBitmap _bitmap` | `private` | L19 |
| `field` | `private readonly byte[] _header` | `private` | L20 |
| `field` | `private readonly uint _length` | `private` | L21 |
| `field` | `private readonly uint _stride` | `private` | L22 |
| `field` | `private readonly uint _rowLength` | `private` | L23 |
| `field` | `private  uint _pos` | `private` | L24 |
| `property` | `public override bool CanRead` | `public` | L26 |
| `property` | `public override bool CanSeek` | `public` | L28 |
| `property` | `public override bool CanWrite` | `public` | L30 |
| `property` | `public override long Length` | `public` | L32 |
| `property` | `public override long Position` | `public` | L34 |
| `constructor` | `public PdfBitmapStream(PdfBitmap bitmap, double dpiX, double dpiY)` | `public` | L40 |
| `method` | `private static byte[] GetHeader(uint fileSize, PdfBitmap bitmap, double dpiX, double dpiY)` | `private` | L57 |
| `method` | `public override void Flush()` | `public` | L91 |
| `method` | `public override int Read(byte[] buffer, int offset, int count)` | `public` | L93 |
| `method` | `public override long Seek(long offset, SeekOrigin origin)` | `public` | L150 |
| `method` | `public override void SetLength(long value)` | `public` | L165 |
| `method` | `public override void Write(byte[] buffer, int offset, int count)` | `public` | L167 |

### `DotPdfium.Wrapper.PdfBookmark`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PdfBookmark.cs:L66`](src/DotPdfium.Core/Wrapper/PdfBookmark.cs#L66)

```csharp
internal  class PdfBookmark
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  PdfDocument _doc` | `private` | L68 |
| `property` | `public bool IsNull` | `public` | L69 |
| `property` | `public static PdfBookmark Null` | `public` | L70 |
| `method` | `internal static PdfBookmark Load(PdfDocument doc, FpdfBookmarkT handle)` | `internal` | L72 |
| `constructor` | `PdfBookmark(PdfDocument doc, FpdfBookmarkT handle)             : base(handle)` | `private` | L77 |
| `property` | `public string Title` | `public` | L87 |
| `property` | `public int PageIndex` | `public` | L88 |
| `property` | `public PdfColor? Color` | `public` | L90 |
| `property` | `public int Style` | `public` | L102 |
| `property` | `public PdfBookmarkCollection Children` | `public` | L104 |
| `property` | `IEnumerable<IPdfBookmark> IPdfBookmark.Children` | `private` | L106 |
| `method` | `public override string ToString()` | `public` | L109 |
| `method` | `public string GetTitle()` | `public` | L119 |
| `method` | `public int GetCount()` | `public` | L128 |
| `method` | `public PdfAction GetAction()` | `public` | L137 |

### `DotPdfium.Wrapper.PdfBookmarkCollection`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PdfBookmark.cs:L12`](src/DotPdfium.Core/Wrapper/PdfBookmark.cs#L12)

```csharp
internal  class PdfBookmarkCollection
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  PdfDocument _doc` | `private` | L14 |
| `indexer` | `IPdfBookmark IPdfBookmarkCollection.this[int index]` | `private` | L16 |
| `method` | `IEnumerator<IPdfBookmark> IEnumerable<IPdfBookmark>.GetEnumerator()` | `private` | L18 |
| `constructor` | `internal PdfBookmarkCollection(PdfDocument doc)` | `internal` | L24 |
| `method` | `public void LoadBookmarks(PdfBookmarkCollection bookmarks, PdfBookmark bookmark)` | `public` | L29 |
| `method` | `private PdfBookmark LoadBookmark(PdfBookmark bookmark)` | `private` | L38 |
| `method` | `private string GetBookmarkTitle(PdfBookmark bookmark)` | `private` | L49 |
| `method` | `private int GetBookmarkPageIndex(PdfBookmark bookmark)` | `private` | L57 |

### `DotPdfium.Wrapper.PdfClippath`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PdfClippath.cs:L7`](src/DotPdfium.Core/Wrapper/PdfClippath.cs#L7)

```csharp
internal  class PdfClippath
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `internal static PdfClippath Load(FpdfClippathT handle)` | `internal` | L9 |
| `constructor` | `PdfClippath(FpdfClippathT handle)             : base(handle)` | `private` | L14 |
| `property` | `public bool IsNull` | `public` | L17 |
| `property` | `public int Count` | `public` | L23 |
| `method` | `public int SegmentsPathCount(int path_index)` | `public` | L33 |
| `method` | `public PdfPathsegment GetSegmentPath(int path_index, int segment_index)` | `public` | L44 |
| `method` | `public PdfClippath Create(float left, float bottom, float right, float top)` | `public` | L60 |
| `method` | `protected override void Dispose(bool disposing)` | `protected` | L65 |

### `DotPdfium.Wrapper.PdfDest`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PdfDest.cs:L9`](src/DotPdfium.Core/Wrapper/PdfDest.cs#L9)

```csharp
internal  class PdfDest
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `internal static PdfDest Load(FpdfDestT handle)` | `internal` | L11 |
| `constructor` | `PdfDest(FpdfDestT handle)             : base(handle)` | `private` | L16 |
| `property` | `public bool IsNull` | `public` | L19 |
| `method` | `public PdfDestView GetDestView(out int pNumParams, out float pParams)` | `public` | L27 |
| `method` | `public bool GetLocationInPage(             out int hasXVal,             out int hasYVal,             out int hasZoomVal,             out float x,             out float y,             out float zoom         )` | `public` | L44 |

### `DotPdfium.Wrapper.PdfDocument`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PdfDocument.cs:L25`](src/DotPdfium.Core/Wrapper/PdfDocument.cs#L25)

```csharp
internal  class PdfDocument
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  int _id` | `private` | L27 |
| `field` | `private  FpdfFormFillInfo _formCallbacks` | `private` | L28 |
| `field` | `private  GCHandle _formCallbacksHandle` | `private` | L29 |
| `field` | `private  PdfFormHandle _form` | `private` | L30 |
| `field` | `private  PdfDocumentMetadata _metadata` | `private` | L31 |
| `field` | `private  PdfDocumentSearch _search` | `private` | L32 |
| `field` | `private  PdfDocumentBookmarks _bookmarksManager` | `private` | L33 |
| `field` | `private  PdfDocumentRenderer _renderer` | `private` | L34 |
| `field` | `private  PdfDocumentIO _io` | `private` | L36 |
| `field` | `private  PdfDocumentWatermark _watermark` | `private` | L37 |
| `field` | `private  int _activeOperations` | `private` | L39 |
| `field` | `private volatile bool _isDisposing` | `private` | L40 |
| `field` | `private readonly object _lifecycleLock` | `private` | L41 |
| `field` | `private  bool _leaveOpen` | `private` | L42 |
| `property` | `internal int StructureVersion` | `internal` | L48 |
| `method` | `internal void IncrementStructureVersion()` | `internal` | L50 |
| `method` | `internal PdfDocumentOperation AcquireOperation()` | `internal` | L58 |
| `method` | `internal void ReleaseOperation()` | `internal` | L70 |
| `method` | `internal void ThrowIfDisposed()` | `internal` | L75 |
| `property` | `public PdfDocumentBookmarks Bookmarks` | `public` | L85 |
| `property` | `public PdfDocumentMetadata Metadata` | `public` | L98 |
| `property` | `public string Language` | `public` | L111 |
| `property` | `public PdfDocumentSearch SearchProvider` | `public` | L120 |
| `property` | `public PdfDocumentRenderer Renderer` | `public` | L133 |
| `property` | `public PdfDocumentIO IO` | `public` | L148 |
| `property` | `public PdfDocumentWatermark Watermark` | `public` | L161 |
| `property` | `public FpdfPageCollection Pages` | `public` | L171 |
| `property` | `IPdfPageCollection IPdfDocument.Pages` | `private` | L173 |
| `property` | `IPdfMetadata IPdfDocument.Metadata` | `private` | L174 |
| `property` | `IPdfBookmarkCollection IPdfDocument.Bookmarks` | `private` | L175 |
| `field` | `private  IPdfAttachmentCollection _attachments` | `private` | L177 |
| `property` | `public IPdfAttachmentCollection Attachments` | `public` | L178 |
| `property` | `IPdfAttachmentCollection IPdfDocument.Attachments` | `private` | L179 |
| `field` | `private  IPdfForm _formInterface` | `private` | L181 |
| `property` | `public IPdfForm Form` | `public` | L182 |
| `property` | `IPdfForm IPdfDocument.Form` | `private` | L183 |
| `property` | `IPdfSearchService IPdfDocument.Search` | `private` | L185 |
| `field` | `private  IPdfDocumentEditor _editor` | `private` | L187 |
| `property` | `public IPdfDocumentEditor Editor` | `public` | L188 |
| `property` | `public IPdfFontService FontService` | `public` | L190 |
| `property` | `IPdfFontService IPdfDocument.FontService` | `private` | L191 |
| `method` | `public IPdfFont FindFontSupportingText(string text, string preferredFontName = null)` | `public` | L193 |
| `method` | `public IPdfFont LoadFont(byte[] fontData, PdfFontType fontType = PdfFontType.TrueType, bool embed = true)` | `public` | L198 |
| `method` | `public IPdfFont LoadStandardFont(string fontName)` | `public` | L213 |
| `method` | `IPdfPage IPdfDocument.GetPage(int index)` | `private` | L218 |
| `property` | `FpdfDocumentT IPdfiumDocumentInternal.DocumentHandle` | `private` | L220 |
| `property` | `IntPtr IPdfiumDocumentInternal.FormHandlePtr` | `private` | L221 |
| `method` | `void IPdfiumDocumentInternal.DrawForm(IntPtr bitmapHandle, IPdfPage page, int startX, int startY, int sizeX, int sizeY, PdfRotation rotation, PdfRenderFlags flags)` | `private` | L222 |
| `property` | `public PdfFont FontT` | `public` | L230 |
| `property` | `public PdfFormHandle PdfForm` | `public` | L231 |
| `method` | `internal static PdfDocument Load(FpdfDocumentT handle)` | `internal` | L236 |
| `constructor` | `PdfDocument(FpdfDocumentT handle)             : base(handle)` | `private` | L241 |
| `property` | `public bool IsNull` | `public` | L251 |
| `method` | `public static PdfDocument Load(byte[] buffer, int size = -1, string password = null)` | `public` | L260 |
| `method` | `public static PdfDocument Load(byte[] buffer, PdfOpenOptions options)` | `public` | L277 |
| `method` | `public static PdfDocument Load(string path, string password = null)` | `public` | L289 |
| `method` | `public static PdfDocument Load(string path, PdfOpenOptions options)` | `public` | L302 |
| `method` | `public static PdfDocument Load(Stream stream, string password = null, bool leaveOpen = false)` | `public` | L313 |
| `method` | `public static PdfDocument Load(Stream stream, PdfOpenOptions options)` | `public` | L323 |
| `constructor` | `PdfDocument(Stream stream, string password, bool leaveOpen = false)` | `private` | L345 |
| `constructor` | `PdfDocument(byte[] buffer, int size, string password)` | `private` | L371 |
| `constructor` | `PdfDocument(string path, string password)` | `private` | L382 |
| `method` | `private static void ThrowDocumentOpenError(string password = null, string filePath = null)` | `private` | L393 |
| `method` | `private void Initialize(FpdfDocumentT handle)` | `private` | L419 |
| `method` | `public static PdfDocument CreateNew()` | `public` | L443 |
| `method` | `public void LoadFont(             string fontPath,             PdfFontTypes fontTypes = PdfFontTypes.TrueType,             bool isVerification = false         )` | `public` | L457 |
| `method` | `public void LoadFont(PdfFont font)` | `public` | L501 |
| `method` | `public List<PdfFont> GetFonts()` | `public` | L512 |
| `property` | `public int Permissions` | `public` | L531 |
| `property` | `public bool HasValidCrossReferenceTable` | `public` | L536 |
| `method` | `public void Save(string path)` | `public` | L542 |
| `method` | `public void Save(string path, PdfSaveFlags flags, int fileVersion = 0)` | `public` | L550 |
| `method` | `public void Save(Stream stream)` | `public` | L565 |
| `method` | `public void Save(Stream stream, PdfSaveFlags flags, int fileVersion = 0)` | `public` | L573 |
| `method` | `public void DeletePage(int page)` | `public` | L586 |
| `method` | `public void RotatePage(int page, PdfRotation rotation)` | `public` | L596 |
| `method` | `public int GetCharacterIndexAtPosition(             int pageIndex,             PdfPoint location,             double xTolerance,             double yTolerance         )` | `public` | L609 |
| `method` | `public bool GetWordAtPosition(             int pageIndex,             PdfPoint location,             double xTolerance,             double yTolerance,             out PageTextSpan span         )` | `public` | L623 |
| `method` | `internal FpdfDocumentT LoadDocument(string path, string password)` | `internal` | L643 |
| `method` | `internal FpdfDocumentT LoadCustomDocument(Stream stream, string password, int id)` | `internal` | L656 |
| `method` | `internal FpdfDocumentT LoadMemDocument(             [MarshalAs(UnmanagedType.LPArray)] byte[] data_buf,             int size,             string password         )` | `internal` | L669 |
| `property` | `public int PageCount` | `public` | L689 |
| `method` | `public bool SaveAsCopy(Stream pFileWrite, PdfSaveFlags flags, int fileVersion = 0)` | `public` | L702 |
| `method` | `internal PdfPage CreateNewPage(int page_index, double width, double height)` | `internal` | L715 |
| `method` | `internal PdfPage LoadPage(int page_index)` | `internal` | L730 |
| `method` | `internal void PageDelete(int page_index)` | `internal` | L744 |
| `method` | `internal bool FPDFMovePages(int[] page_indices, uint page_indices_len, int dest_page_index)` | `internal` | L761 |
| `method` | `public int GetDocPermissions()` | `public` | L775 |
| `method` | `public PdfFormHandle DOCInitFormFillEnvironment(FpdfFormFillInfo formCallbacks)` | `public` | L785 |
| `method` | `public string ActionGetURIPath(PdfAction action)` | `public` | L798 |
| `method` | `public FSSizeF GetPageSizeByIndex(int page_index)` | `public` | L811 |
| `method` | `public PdfFont TextLoadFont(byte[] data, int size, PdfFontTypes font_type, bool cid)` | `public` | L831 |
| `method` | `public PdfFont TextLoadStandardFont(string font)` | `public` | L845 |
| `method` | `public PdfPageobject PageObjCreateTextObj(PdfFont font, float font_size)` | `public` | L856 |
| `method` | `public PdfPageobject PageObjCreateTextObj(string font, float font_size)` | `public` | L869 |
| `method` | `public PdfPageobject PageObjNewImageObj()` | `public` | L878 |
| `method` | `public int GetSignatureCount()` | `public` | L887 |
| `method` | `public PdfSignature GetSignatureObject(int index)` | `public` | L897 |
| `method` | `public bool MarkSetIntParam(             PdfPageobject page_object,             PdfPageobjectmark mark,             string key,             int value         )` | `public` | L910 |
| `method` | `public bool MarkSetStringParam(             PdfPageobject page_object,             PdfPageobjectmark mark,             string key,             string value         )` | `public` | L934 |
| `method` | `public bool MarkSetBlobParam(             PdfPageobject page_object,             PdfPageobjectmark mark,             string key,             IntPtr value,             int value_len         )` | `public` | L959 |
| `method` | `public PdfBitmap ImageObjGetRenderedBitmap(PdfPage page, PdfPageobject image_object)` | `public` | L983 |
| `method` | `public PdfBitmap TextObjGetRenderedBitmap(             PdfPage page,             PdfPageobject text_object,             float scale         )` | `public` | L1002 |
| `method` | `public bool DocumentHasValidCrossReferenceTable()` | `public` | L1023 |
| `method` | `public int[] GetTrailerEnds()` | `public` | L1032 |
| `method` | `public int GetDocUserPermissions()` | `public` | L1041 |
| `method` | `public int GetSecurityHandlerRevision()` | `public` | L1050 |
| `method` | `public FSSizeF GetPageSizeByIndexF(int page_index)` | `public` | L1061 |
| `method` | `public bool VIEWERREFGetPrintScaling()` | `public` | L1075 |
| `method` | `public int VIEWERREFGetNumCopies()` | `public` | L1084 |
| `method` | `public PdfPagerange VIEWERREFGetPrintPageRange()` | `public` | L1093 |
| `method` | `public PdfDuplexType VIEWERREFGetDuplex()` | `public` | L1102 |
| `method` | `public string VIEWERREFGetName(string key)` | `public` | L1112 |
| `method` | `public int CountNamedDests()` | `public` | L1121 |
| `method` | `public PdfDest GetNamedDestByName(string name)` | `public` | L1131 |
| `method` | `public PdfDest GetNamedDest(int index, out string name)` | `public` | L1143 |
| `method` | `public int GetXFAPacketCount()` | `public` | L1156 |
| `method` | `public string GetXFAPacketName(int index)` | `public` | L1168 |
| `method` | `public string GetXFAPacketContent(int index)` | `public` | L1179 |
| `method` | `public int DocGetJavaScriptActionCount()` | `public` | L1188 |
| `method` | `public PdfJavascriptAction DocGetJavaScriptAction(int index)` | `public` | L1198 |
| `method` | `public int GetFormType()` | `public` | L1210 |
| `method` | `public bool LoadXFA()` | `public` | L1219 |
| `method` | `public PdfDest ActionGetDest(PdfAction action)` | `public` | L1229 |
| `method` | `public int GetAvailFirstPageNum()` | `public` | L1239 |
| `method` | `public int CatalogIsTagged()` | `public` | L1248 |
| `method` | `public int GetDocAttachmentCount()` | `public` | L1257 |
| `method` | `public FpdfAttachmentT AddDocAttachment(string name)` | `public` | L1267 |
| `method` | `public FpdfAttachmentT GetDocAttachment(int index)` | `public` | L1277 |
| `method` | `public bool DeleteDocAttachment(int index)` | `public` | L1287 |
| `method` | `protected override void Dispose(bool disposing)` | `protected` | L1293 |
| `property` | `internal int Id` | `internal` | L1356 |
| `method` | `internal void SetHandleInternal(FpdfDocumentT handle)` | `internal` | L1361 |
| `method` | `internal void ResetPages()` | `internal` | L1378 |
| `method` | `private void ClearBookMark(PdfBookmarkCollection bookmarks)` | `private` | L1383 |

### `DotPdfium.Wrapper.PdfDocumentOperation`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PdfDocumentOperation.cs:L10`](src/DotPdfium.Core/Wrapper/PdfDocumentOperation.cs#L10)

```csharp
internal sealed class PdfDocumentOperation
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  PdfDocument _document` | `private` | L12 |
| `constructor` | `public PdfDocumentOperation(PdfDocument document)` | `public` | L14 |
| `method` | `public void Dispose()` | `public` | L19 |

### `DotPdfium.Wrapper.PdfDocumentRenderer`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Rendering/PdfDocumentRenderer.cs:L13`](src/DotPdfium.Core/Rendering/PdfDocumentRenderer.cs#L13)

```csharp
internal  class PdfDocumentRenderer
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private readonly PdfDocument _document` | `private` | L15 |
| `constructor` | `internal PdfDocumentRenderer(PdfDocument document)` | `internal` | L17 |
| `property` | `public PdfDocument Document` | `public` | L22 |
| `method` | `public IPdfPageRenderer GetPageRenderer(int page)` | `public` | L27 |
| `method` | `public static int GetRenderBufferSize(int width, int height)` | `public` | L32 |
| `method` | `public PdfRenderBufferInfo RenderToBuffer(             int page,             byte[] destination,             int width,             int height,             PdfRotation rotation,             PdfRenderFlags flags         )` | `public` | L38 |
| `method` | `public Stream RenderStream(int page, float dpiX, float dpiY, bool forPrinting)` | `public` | L83 |
| `method` | `public Stream RenderStream(             int page,             int width,             int height,             float dpiX,             float dpiY,             bool forPrinting         )` | `public` | L100 |
| `method` | `public Stream RenderStream(int page, float dpiX, float dpiY, PdfRenderFlags flags)` | `public` | L127 |
| `method` | `public Stream RenderStream(             int page,             int width,             int height,             float dpiX,             float dpiY,             PdfRenderFlags flags         )` | `public` | L144 |
| `method` | `public Stream RenderStream(             int page,             int width,             int height,             int clipX,             int clipY,             int clipWidth,             int clipHeight,             int dpiX,             int dpiY,             PdfRotation rotate,             PdfRenderFlags flags         )` | `public` | L172 |
| `method` | `public Stream RenderStream(             int page,             int width,             int height,             PdfRectangle bounds,             int dpiX,             int dpiY,             PdfRotation rotate,             PdfRenderFlags flags         )` | `public` | L213 |

### `DotPdfium.Wrapper.PdfDocumentSearch`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Search/PdfDocumentSearch.cs:L15`](src/DotPdfium.Core/Search/PdfDocumentSearch.cs#L15)

```csharp
internal  class PdfDocumentSearch
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private readonly PdfDocument _document` | `private` | L17 |
| `constructor` | `internal PdfDocumentSearch(PdfDocument document)` | `internal` | L19 |
| `method` | `public IReadOnlyList<IPdfSearchResult> Find(string query, PdfSearchOptions options = null)` | `public` | L24 |
| `method` | `public IReadOnlyList<IPdfSearchResult> FindOnPage(int pageIndex, string query, PdfSearchOptions options = null)` | `public` | L29 |
| `method` | `private IEnumerable<IPdfSearchResult> FindInPageRange(string query, int startPage, int endPage, PdfSearchOptions options)` | `private` | L34 |
| `method` | `public IReadOnlyList<IPdfSearchResult> Search(string text, bool matchCase, bool wholeWord)` | `public` | L75 |
| `method` | `public IReadOnlyList<IPdfSearchResult> Search(string text, bool matchCase, bool wholeWord, int page)` | `public` | L83 |
| `method` | `public IReadOnlyList<IPdfSearchResult> Search(             string text,             bool matchCase,             bool wholeWord,             int startPage,             int endPage,             bool isNext = true         )` | `public` | L91 |

### `DotPdfium.Wrapper.PdfDocumentWatermark`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Watermark/PdfDocumentWatermark.cs:L12`](src/DotPdfium.Core/Watermark/PdfDocumentWatermark.cs#L12)

```csharp
internal  class PdfDocumentWatermark
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private readonly PdfDocument _document` | `private` | L14 |
| `constructor` | `internal PdfDocumentWatermark(PdfDocument document)` | `internal` | L16 |
| `method` | `public bool WaterMark(             string text,             float font_size,             PdfColor fillColor,             float rotate = 0,             float totleHeight = 100f,             PdfTextRenderMode render_mode = PdfTextRenderMode.Fill,             PdfColor? strokeColor = null,             float strokeWidth = 0.2f         )` | `public` | L24 |

### `DotPdfium.Wrapper.PdfFont`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PdfFont.cs:L12`](src/DotPdfium.Core/Wrapper/PdfFont.cs#L12)

```csharp
internal  class PdfFont
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  bool _isPdfium` | `private` | L14 |
| `method` | `internal static PdfFont Load(FpdfFontT handle, bool isPdfium)` | `internal` | L16 |
| `constructor` | `PdfFont(FpdfFontT handle, bool isPdfium)             : base(handle)` | `private` | L21 |
| `property` | `public bool IsNull` | `public` | L27 |
| `property` | `public bool IsPdfium` | `public` | L32 |
| `property` | `public string FamilyName` | `public` | L40 |
| `property` | `public string BaseFontName` | `public` | L48 |
| `property` | `[Obsolete("PDFium: Use FamilyName instead.")]         public string FontName` | `public` | L56 |
| `property` | `public byte[] FontData` | `public` | L68 |
| `property` | `public int IsEmbedded` | `public` | L77 |
| `property` | `public int Flags` | `public` | L86 |
| `property` | `public int Weight` | `public` | L95 |
| `property` | `public int ItalicAngle` | `public` | L106 |
| `method` | `public float GetAscent(float fontSize)` | `public` | L122 |
| `method` | `public float GetDescent(float fontSize)` | `public` | L134 |
| `method` | `public float GetGlyphWidth(char glyph, float fontSize)` | `public` | L147 |
| `method` | `public PdfGlyphpath GetGlyphPath(char glyph, float font_size)` | `public` | L160 |
| `method` | `public new void Close()` | `public` | L165 |
| `method` | `public bool SupportsText(string text)` | `public` | L170 |
| `method` | `protected override void Dispose(bool disposing)` | `protected` | L189 |

### `DotPdfium.Wrapper.PdfFormHandle`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PdfFormHandle.cs:L12`](src/DotPdfium.Core/Wrapper/PdfFormHandle.cs#L12)

```csharp
internal  class PdfFormHandle
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `internal static PdfFormHandle Load(FpdfFormHandleT handle)` | `internal` | L14 |
| `constructor` | `PdfFormHandle(FpdfFormHandleT handle)             : base(handle)` | `private` | L19 |
| `property` | `public bool IsNull` | `public` | L28 |
| `method` | `public void DOCExitFormFillEnvironment()` | `public` | L33 |
| `method` | `public void SetFormFieldHighlightColor(PdfFormField fieldType, int color)` | `public` | L43 |
| `method` | `public void SetFormFieldHighlightAlpha(byte alpha)` | `public` | L52 |
| `method` | `public void RemoveFormFieldHighlight()` | `public` | L61 |
| `method` | `public bool SetIndexSelected(PdfPage page, int index, int selected)` | `public` | L74 |
| `method` | `public bool IsIndexSelected(PdfPage page, int index)` | `public` | L86 |
| `method` | `public void DoDocumentJSAction()` | `public` | L94 |
| `method` | `public void DoDocumentOpenAction()` | `public` | L102 |
| `method` | `public void DoDocumentAAction(PdfDocAction aaType)` | `public` | L112 |
| `method` | `public bool OnMouseMove(PdfPage page, int modifier, double page_x, double page_y)` | `public` | L125 |
| `method` | `public bool OnMouseWheel(             PdfPage page,             int modifier,             FSPointF page_coord,             int delta_x,             int delta_y         )` | `public` | L140 |
| `method` | `public bool OnFocus(PdfPage page, int modifier, double page_x, double page_y)` | `public` | L166 |
| `method` | `public bool OnLButtonDown(PdfPage page, int modifier, double page_x, double page_y)` | `public` | L179 |
| `method` | `public bool OnRButtonDown(PdfPage page, int modifier, double page_x, double page_y)` | `public` | L193 |
| `method` | `public bool OnLButtonUp(PdfPage page, int modifier, double page_x, double page_y)` | `public` | L209 |
| `method` | `public bool OnRButtonUp(PdfPage page, int modifier, double page_x, double page_y)` | `public` | L223 |
| `method` | `public bool OnLButtonDoubleClick(PdfPage page, int modifier, double page_x, double page_y)` | `public` | L236 |
| `method` | `public bool OnKeyDown(PdfPage page, PdfFwlVkeyCodes nKeyCode, PdfFwlEventFlags modifier)` | `public` | L254 |
| `method` | `public bool OnKeyUp(PdfPage page, PdfFwlVkeyCodes nKeyCode, PdfFwlEventFlags modifier)` | `public` | L274 |
| `method` | `public bool OnChar(PdfPage page, int nChar, PdfFwlEventFlags modifier)` | `public` | L291 |
| `method` | `public string GetSelectedText(PdfPage page)` | `public` | L301 |
| `method` | `public void ReplaceAndKeepSelection(PdfPage page, string wsText)` | `public` | L311 |
| `method` | `public void ReplaceSelection(PdfPage page, string wsText)` | `public` | L321 |
| `method` | `public bool SelectAllText(PdfPage page)` | `public` | L331 |
| `method` | `public bool CanUndo(PdfPage page)` | `public` | L341 |
| `method` | `public bool CanRedo(PdfPage page)` | `public` | L351 |
| `method` | `public bool Undo(PdfPage page)` | `public` | L361 |
| `method` | `public bool Redo(PdfPage page)` | `public` | L371 |
| `method` | `public bool ForceToKillFocus()` | `public` | L380 |
| `method` | `public int GetFocusedAnnot(PdfAnnotation annot)` | `public` | L392 |
| `method` | `public bool SetFocusedAnnot(PdfAnnotation annot)` | `public` | L408 |
| `method` | `public int PageHasFormFieldAtPoint(PdfPage page, double page_x, double page_y)` | `public` | L420 |
| `method` | `public int PageFormFieldZOrderAtPoint(PdfPage page, double page_x, double page_y)` | `public` | L432 |
| `method` | `public string AnnotGetFormAdditionalActionJavaScript(PdfAnnotation annot, int @event)` | `public` | L448 |
| `method` | `public PdfFormflags AnnotGetFormFieldFlags(PdfAnnotation annot)` | `public` | L462 |
| `method` | `public PdfAnnotation AnnotGetFormFieldAtPoint(PdfPage page, FSPointF point)` | `public` | L473 |
| `method` | `public string AnnotGetFormFieldName(PdfAnnotation annot)` | `public` | L485 |
| `method` | `public string AnnotGetFormFieldAlternateName(PdfAnnotation annot)` | `public` | L495 |
| `method` | `public PdfFormField AnnotGetFormFieldType(PdfAnnotation annot)` | `public` | L505 |
| `method` | `public string AnnotGetFormFieldValue(PdfAnnotation annot)` | `public` | L515 |
| `method` | `public int AnnotGetOptionCount(PdfAnnotation annot)` | `public` | L525 |
| `method` | `public string AnnotGetOptionLabel(PdfAnnotation annot, int index)` | `public` | L536 |
| `method` | `public bool AnnotIsOptionSelected(PdfAnnotation annot, int index)` | `public` | L547 |
| `method` | `public float AnnotGetFontSize(PdfAnnotation annot)` | `public` | L557 |
| `method` | `public bool FPDFAnnotIsChecked(PdfAnnotation annot)` | `public` | L569 |
| `method` | `public bool AnnotSetFocusableSubtypes(PdfAnnotSubtypes subtypes, long count)` | `public` | L580 |
| `method` | `public PdfAnnotSubtypes AnnotGetFocusableSubtypes(long count)` | `public` | L592 |
| `method` | `public int AnnotGetFocusableSubtypesCount()` | `public` | L606 |
| `method` | `public int AnnotGetFormControlCount(PdfAnnotation annot)` | `public` | L616 |
| `method` | `public int AnnotGetFormControlIndex(PdfAnnotation annot)` | `public` | L626 |
| `method` | `public string AnnotGetFormFieldExportValue(PdfAnnotation annot)` | `public` | L636 |
| `method` | `public void FFLDraw(             PdfBitmap bitmap,             PdfPage page,             int start_x,             int start_y,             int size_x,             int size_y,             PdfRotation rotate,             PdfRenderFlags flags         )` | `public` | L653 |
| `method` | `public PdfTextDirection GetTextDirection(PdfAnnotation annot)` | `public` | L682 |
| `method` | `public bool SetTextDirection(PdfAnnotation annot, PdfTextDirection direction)` | `public` | L691 |
| `method` | `protected override void Dispose(bool disposing)` | `protected` | L697 |

### `DotPdfium.Wrapper.PdfGlyphpath`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PdfGlyphpath.cs:L7`](src/DotPdfium.Core/Wrapper/PdfGlyphpath.cs#L7)

```csharp
internal  class PdfGlyphpath
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `internal static PdfGlyphpath Load(FpdfGlyphpathT handle)` | `internal` | L9 |
| `constructor` | `PdfGlyphpath(FpdfGlyphpathT handle)             : base(handle)` | `private` | L14 |
| `property` | `public bool IsNull` | `public` | L17 |
| `method` | `public int GlyphSegmentsCount()` | `public` | L23 |
| `method` | `public PdfPathsegment GetGlyphPathSegment(int index)` | `public` | L33 |

### `DotPdfium.Wrapper.PdfJavascriptAction`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PdfJavascriptAction.cs:L7`](src/DotPdfium.Core/Wrapper/PdfJavascriptAction.cs#L7)

```csharp
internal  class PdfJavascriptAction
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `internal static PdfJavascriptAction Load(FpdfJavascriptActionT handle)` | `internal` | L9 |
| `constructor` | `PdfJavascriptAction(FpdfJavascriptActionT handle)             : base(handle)` | `private` | L14 |
| `property` | `public bool IsNull` | `public` | L17 |
| `method` | `public string GetName()` | `public` | L23 |
| `method` | `public string FPDFJavaScriptActionGetScript()` | `public` | L32 |
| `method` | `protected override void Dispose(bool disposing)` | `protected` | L37 |

### `DotPdfium.Wrapper.PdfLink`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PdfLink.cs:L7`](src/DotPdfium.Core/Wrapper/PdfLink.cs#L7)

```csharp
internal  class PdfLink
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `internal static PdfLink Load(FpdfLinkT handle)` | `internal` | L9 |
| `constructor` | `PdfLink(FpdfLinkT handle)             : base(handle)` | `private` | L14 |
| `property` | `public bool IsNull` | `public` | L17 |
| `method` | `public PdfAction GetAction()` | `public` | L23 |
| `method` | `public bool GetAnnotRect(FSRectF rect)` | `public` | L33 |
| `method` | `public int QuadPointsCount()` | `public` | L42 |
| `method` | `public bool GetQuadPoints(int quad_index, FSQuadPointsF quad_points)` | `public` | L53 |

### `DotPdfium.Wrapper.PdfPage`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PdfPage.cs:L257`](src/DotPdfium.Core/Wrapper/PdfPage.cs#L257)

```csharp
internal  class PdfPage
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  PdfDocument _doc` | `private` | L259 |
| `field` | `private  PdfFormHandle _form` | `private` | L260 |
| `field` | `private  PdfTextpage _pageText` | `private` | L261 |
| `field` | `internal readonly int _pageStructureVersion` | `internal` | L262 |
| `field` | `private  IPdfPageRenderer _renderer` | `private` | L263 |
| `field` | `private  IPdfPageEditor _editor` | `private` | L264 |
| `field` | `private  IPdfAnnotationCollection _annotations` | `private` | L265 |
| `property` | `public PdfDocument Document` | `public` | L267 |
| `property` | `public PdfFormHandle Form` | `public` | L268 |
| `property` | `public IPdfPageRenderer Renderer` | `public` | L269 |
| `property` | `public IPdfPageEditor Editor` | `public` | L270 |
| `property` | `public IPdfAnnotationCollection Annotations` | `public` | L271 |
| `property` | `public IEnumerable<IPdfFormField> FormFields` | `public` | L272 |
| `property` | `FpdfPageT IPdfiumPageInternal.PageHandle` | `private` | L274 |
| `property` | `IPdfiumDocumentInternal IPdfiumPageInternal.DocumentInternal` | `private` | L275 |
| `property` | `PdfPage IPdfiumPageInternal.AsPdfPage` | `private` | L276 |
| `method` | `void IPdfiumPageInternal.RenderToHdc(IntPtr hdc, int startX, int startY, int sizeX, int sizeY, PdfRotation rotation, PdfRenderFlags flags)` | `private` | L277 |
| `method` | `void IPdfiumPageInternal.RenderToBitmapHandle(IntPtr bitmapHandle, int startX, int startY, int sizeX, int sizeY, PdfRotation rotation, PdfRenderFlags flags)` | `private` | L281 |
| `method` | `void IPdfiumPageInternal.DrawFormToBitmapHandle(IntPtr bitmapHandle, int startX, int startY, int sizeX, int sizeY, PdfRotation rotation, PdfRenderFlags flags)` | `private` | L285 |
| `method` | `byte[] IPdfiumPageInternal.GetDecodedThumbnailData()` | `private` | L289 |
| `property` | `PdfSize IPdfPage.PageSize` | `private` | L294 |
| `property` | `PdfRectangle IPdfPage.MediaBox` | `private` | L296 |
| `property` | `PdfRectangle IPdfPage.CropBox` | `private` | L305 |
| `property` | `PdfRectangle IPdfPage.BleedBox` | `private` | L314 |
| `property` | `PdfRectangle IPdfPage.TrimBox` | `private` | L323 |
| `property` | `PdfRectangle IPdfPage.ArtBox` | `private` | L332 |
| `property` | `float IPdfPage.WidthF` | `private` | L341 |
| `property` | `float IPdfPage.HeightF` | `private` | L342 |
| `property` | `bool IPdfPage.HasTransparency` | `private` | L343 |
| `property` | `IPdfTextPage IPdfPage.Text` | `private` | L345 |
| `property` | `IPdfTextPage IPdfPage.TextPage` | `private` | L346 |
| `property` | `public IPdfTextPage TextPage` | `public` | L347 |
| `method` | `public Stream RenderStream(PdfRenderOptions options)` | `public` | L349 |
| `method` | `public PdfRenderBufferInfo RenderToBuffer(byte[] destination, PdfRenderOptions options)` | `public` | L351 |
| `property` | `public int Index` | `public` | L359 |
| `method` | `public void EnsureValid()` | `public` | L360 |
| `method` | `internal void ThrowIfDisposed()` | `internal` | L362 |
| `method` | `internal static PdfPage Load(             PdfDocument doc,             PdfFormHandle form,             FpdfPageT handle,             int index         )` | `internal` | L372 |
| `constructor` | `PdfPage(PdfDocument doc, PdfFormHandle form, FpdfPageT handle, int index)             : base(handle)` | `private` | L382 |
| `method` | `public List<PageCharacterInformation> GetCharacterInformation()` | `public` | L393 |
| `method` | `public List<PageCharacterPosition> GetCharacterPositions()` | `public` | L442 |
| `method` | `private PageCharacterPosition GetCharacterPosition(PdfTextpage textPage, int index)` | `private` | L456 |
| `property` | `public PdfTextpage PageText` | `public` | L476 |
| `property` | `public PdfSize PageSize` | `public` | L485 |
| `method` | `public Stream RenderStream(             int width,             int height,             float dpiX,             float dpiY,             PdfRotation rotate,             PdfRenderFlags flags         )` | `public` | L497 |
| `method` | `public PdfBitmap RenderBitmap(             int width,             int height,             PdfRotation rotate,             PdfRenderFlags flags         )` | `public` | L535 |
| `method` | `public static int GetRenderBufferSize(int width, int height)` | `public` | L563 |
| `method` | `public unsafe PdfRenderBufferInfo RenderToBuffer(             byte[] destination,             int width,             int height,             PdfRotation rotate,             PdfRenderFlags flags         )` | `public` | L573 |
| `method` | `private PdfRenderBufferInfo RenderToBufferCore(             IntPtr destination,             int width,             int height,             PdfRotation rotate,             PdfRenderFlags flags         )` | `private` | L636 |
| `method` | `private static void ValidateRenderDimensions(int width, int height)` | `private` | L664 |
| `method` | `public Stream RenderStream(             int width,             int height,             int clipX,             int clipY,             int clipWidth,             int clipHeight,             float dpiX,             float dpiY,             PdfRotation rotate,             PdfRenderFlags flags         )` | `public` | L700 |
| `method` | `public Stream RenderStream(             int width,             int height,             PdfRectangle bounds,             float dpiX,             float dpiY,             PdfRotation rotate,             PdfRenderFlags flags         )` | `public` | L727 |
| `method` | `public Stream RenderThumbnailStream()` | `public` | L796 |
| `method` | `public string GetPdfText()` | `public` | L815 |
| `method` | `public string GetPdfText(PdfTextSpan textSpan)` | `public` | L821 |
| `method` | `public string GetText(PdfTextSpan span)` | `public` | L826 |
| `method` | `public string GetPdfText(PageTextSpan textSpan)` | `public` | L828 |
| `method` | `public bool GetPdfEditable()` | `public` | L833 |
| `method` | `public string GetBoundedText(double x1, double y1, double x2, double y2)` | `public` | L846 |
| `method` | `public string GetBoundedText(PdfRectangle rectangle)` | `public` | L860 |
| `method` | `public int GetCharIndexAtPos(double x, double y, double tol = 12)` | `public` | L868 |
| `method` | `public List<PdfRectangle> GetTextRectangles(int startIndex, int characterCount)` | `public` | L876 |
| `method` | `public List<PdfRectangle> GetTextBounds(PdfTextSpan textSpan)` | `public` | L892 |
| `method` | `IReadOnlyList<PdfRectangle> IPdfPage.GetTextBounds(PdfTextSpan textSpan)` | `private` | L897 |
| `method` | `IReadOnlyList<PdfRectangle> IPdfPage.GetTextRectangles(int startIndex, int characterCount)` | `private` | L899 |
| `method` | `public List<PdfRectangle> GetTextBounds(PageTextSpan textSpan)` | `public` | L905 |
| `method` | `public List<PdfRectangle> GetTextBounds(int startIndex, int matchLength)` | `public` | L913 |
| `method` | `public PdfPoint PointToPdf(PdfPoint point)` | `public` | L951 |
| `method` | `public PdfPoint PointToLogicalPdf(PdfPoint point)` | `public` | L959 |
| `method` | `public PdfRectangle BoundsToLogicalPdf(PdfRectangle bounds)` | `public` | L967 |
| `method` | `public PdfRectangle LogicalBoundsToPdf(PdfRectangle bounds)` | `public` | L975 |
| `method` | `private static PdfRectangle NormalizePdfBounds(PdfRectangle bounds)` | `private` | L980 |
| `method` | `public static PdfPoint NormalizeRotation(             PdfPoint point,             PdfRotation rotation,             PdfRectangle mediaBox         )` | `public` | L997 |
| `method` | `public static PdfRectangle NormalizeRotation(             PdfRectangle bounds,             PdfRotation rotation,             PdfRectangle mediaBox         )` | `public` | L1024 |
| `method` | `public static PdfPoint DenormalizeRotation(             PdfPoint point,             PdfRotation rotation,             PdfRectangle mediaBox         )` | `public` | L1046 |
| `method` | `public static PdfRectangle DenormalizeRotation(             PdfRectangle bounds,             PdfRotation rotation,             PdfRectangle mediaBox         )` | `public` | L1073 |
| `method` | `public PdfPoint PointFromPdf(PdfPoint point)` | `public` | L1095 |
| `method` | `public PdfRectangle RectangleToPdf(PdfRectangle rect)` | `public` | L1100 |
| `method` | `public PdfRectangle RectangleFromPdf(PdfRectangle rect)` | `public` | L1115 |
| `method` | `public int GetCharIndexAtPos(PdfPoint location, double xTolerance, double yTolerance)` | `public` | L1130 |
| `method` | `public string GetCharacter(int index)` | `public` | L1135 |
| `method` | `public int CountChars()` | `public` | L1140 |
| `method` | `public bool GetWordAtPosition(             PdfPoint location,             double xTolerance,             double yTolerance,             out PdfTextSpan span         )` | `public` | L1145 |
| `method` | `public bool GetWordAtPosition(             PdfPoint location,             double xTolerance,             double yTolerance,             out PageTextSpan span         )` | `public` | L1161 |
| `method` | `public PageLinks GetPageLinks()` | `public` | L1225 |
| `method` | `IReadOnlyList<IPdfPageLink> IPdfPage.GetPageLinks()` | `private` | L1362 |
| `property` | `public int ObjectCount` | `public` | L1371 |
| `method` | `IPdfPageObject IPdfPage.GetObject(int index)` | `private` | L1373 |
| `method` | `public IReadOnlyList<IPdfPageObject> GetObjects()` | `public` | L1375 |
| `method` | `public PdfFont GetTextObjFont(string inText, out float fontSize)` | `public` | L1394 |
| `method` | `public List<PdfFont> GetPageFonts()` | `public` | L1417 |
| `method` | `private bool AddTextCharcodes(byte[] charcodes, int posX, int posY, float font_size)` | `private` | L1447 |
| `method` | `public bool AddString(             string text,             int posX,             int posY,             float font_size,             PdfColor fillColor,             string fontName,             float scalex = 1f,             float scaley = 1,             float rotate = 0,             float shear = 0,             string blend = BlendMode.Darken,             PdfTextRenderMode render_mode = PdfTextRenderMode.Fill,             PdfColor? strokeColor = null,             float strokeWidth = 0.2f         )` | `public` | L1480 |
| `method` | `public bool AddString(             string text,             float posX,             float posY,             float font_size,             PdfColor fillColor,             PdfFont font,             float scalex = 1f,             float scaley = 1,             float rotate = 0,             float shear = 0,             string blend = BlendMode.Darken,             PdfTextRenderMode render_mode = PdfTextRenderMode.Fill,             PdfColor? strokeColor = null,             float strokeWidth = 0.2f         )` | `public` | L1538 |
| `method` | `public bool AddString(             string text,             float posX,             float posY,             float font_size,             PdfColor fillColor,             float scalex = 1f,             float scaley = 1,             float rotate = 0,             float shear = 0,             string blend = BlendMode.Darken,             PdfTextRenderMode render_mode = PdfTextRenderMode.Fill,             PdfColor? strokeColor = null,             float strokeWidth = 0.2f         )` | `public` | L1595 |
| `method` | `private bool AddStringP(             string text,             float posX,             float posY,             PdfPageobject pageobject,             PdfColor fillColor,             float scalex,             float scaley,             float rotate,             float shear,             string blend,             PdfTextRenderMode render_mode,             PdfColor? strokeColor,             float strokeWidth         )` | `private` | L1634 |
| `method` | `public bool AddImage(             string imagePath,             float posX,             float posY,             float scalex = 1f,             float scaley = 1,             float rotate = 0,             float shear = 0         )` | `public` | L1691 |
| `method` | `public bool AddImage(             Stream stream,             float posX,             float posY,             float scalex = 1f,             float scaley = 1,             float rotate = 0,             float shear = 0         )` | `public` | L1726 |
| `method` | `internal bool AddImageToSize(             Stream stream,             float posX,             float posY,             float width,             float height         )` | `internal` | L1741 |
| `method` | `private bool AddImageP(             Stream stream,             float posX,             float posY,             float scalex,             float scaley,             float rotate,             float shear,             float targetWidth = 0,             float targetHeight = 0         )` | `private` | L1759 |
| `method` | `public PdfRectangle BoundsToRenderClip(             PdfRectangle bounds,             int width,             int height,             PdfRotation rotate         )` | `public` | L1812 |
| `method` | `private string GetPdfText(PdfTextpage textpage, PageTextSpan textSpan)` | `private` | L1839 |
| `method` | `private PdfRectangle GetBounds(PdfTextpage textpage, int index)` | `private` | L1847 |
| `method` | `private bool AreClose(float p1, float p2)` | `private` | L1853 |
| `property` | `public int Alpha` | `public` | L1860 |
| `property` | `public int Width` | `public` | L1870 |
| `property` | `public int Height` | `public` | L1884 |
| `property` | `public float WidthF` | `public` | L1897 |
| `property` | `public double HeightF` | `public` | L1910 |
| `property` | `public FSRectF MediaBox` | `public` | L1923 |
| `property` | `public FSRectF CropBox` | `public` | L1979 |
| `property` | `public FSRectF BleedBox` | `public` | L2015 |
| `property` | `public FSRectF TrimBox` | `public` | L2051 |
| `property` | `public FSRectF ArtBox` | `public` | L2087 |
| `property` | `public PdfRotation Rotation` | `public` | L2123 |
| `property` | `public bool IsTransparency` | `public` | L2140 |
| `method` | `public FSRectF GetPageBoundingBox()` | `public` | L2149 |
| `method` | `public bool TransformWithClip(FSMatrix matrix, FSRectF clipRect)` | `public` | L2166 |
| `method` | `public void InsertClipPath(PdfClippath clipPath)` | `public` | L2176 |
| `method` | `public bool GenerateContent()` | `public` | L2186 |
| `method` | `public void TransformAnnots(FSMatrix matrix)` | `public` | L2195 |
| `method` | `public PdfPoint DeviceToPage(             int x,             int y,             int width,             int height,             PdfRotation rotate,             int deviceX,             int deviceY         )` | `public` | L2220 |
| `method` | `public PdfPoint PageToDevice(             int x,             int y,             int width,             int height,             PdfRotation rotate,             double pageX,             double pageY         )` | `public` | L2255 |
| `method` | `public void OnAfterLoadPage(PdfFormHandle formFill)` | `public` | L2291 |
| `method` | `public string GetFocusedText(PdfFormHandle formFill)` | `public` | L2305 |
| `method` | `public PdfTextpage LoadPageText()` | `public` | L2318 |
| `method` | `public void RefreshTextPage()` | `public` | L2328 |
| `method` | `public void RenderPage(             IntPtr dc,             int start_x,             int start_y,             int size_x,             int size_y,             PdfRotation rotate,             PdfRenderFlags flags         )` | `public` | L2345 |
| `method` | `public void RenderPage(             PdfBitmap bitmap,             int start_x,             int start_y,             int size_x,             int size_y,             PdfRotation rotate,             PdfRenderFlags flags         )` | `public` | L2377 |
| `method` | `public void RenderPageBitmapWithMatrix(             PdfBitmap bitmap,             FSMatrix matrix,             FSRectF clipping,             PdfRenderFlags flags         )` | `public` | L2407 |
| `method` | `public byte[] PageGetDecodedThumbnailData()` | `public` | L2427 |
| `method` | `public PdfBitmap PageGetThumbnailAsBitmap()` | `public` | L2436 |
| `method` | `public byte[] PageGetRawThumbnailData()` | `public` | L2445 |
| `method` | `public bool LinkEnumerate(out int start_pos, out PdfLink link_annot)` | `public` | L2456 |
| `method` | `public bool InsertObject(PdfPageobject page_obj)` | `public` | L2472 |
| `method` | `public bool InsertObjectAtIndex(PdfPageobject page_obj, int index)` | `public` | L2496 |
| `method` | `public bool RemoveObject(PdfPageobject page_obj)` | `public` | L2515 |
| `method` | `public bool ImageObjLoadJpegFile(             int count,             PdfPageobject image_object,             Stream input,             int id         )` | `public` | L2536 |
| `method` | `public bool LoadJpegFileInline(int count, PdfPageobject image_object, Stream input, int id)` | `public` | L2561 |
| `method` | `public bool ImageObjSetBitmap(int count, PdfPageobject image_object, PdfBitmap bitmap)` | `public` | L2579 |
| `method` | `public int GetObjectsCount()` | `public` | L2593 |
| `method` | `public PdfPageobject GetObject(int index)` | `public` | L2603 |
| `method` | `public PdfStructtree StructTreeGetForPage()` | `public` | L2612 |
| `method` | `public int RenderPageBitmapWithColorSchemeStart(             PdfBitmap bitmap,             int start_x,             int start_y,             int size_x,             int size_y,             PdfRotation rotate,             int flags,             FpdfColorScheme color_scheme,             IFSdkPause pause         )` | `public` | L2630 |
| `method` | `public int RenderPageBitmapStart(             PdfBitmap bitmap,             int start_x,             int start_y,             int size_x,             int size_y,             PdfRotation rotate,             int flags,             IFSdkPause pause         )` | `public` | L2668 |
| `method` | `public int RenderPageContinue(IFSdkPause pause)` | `public` | L2697 |
| `method` | `public void RenderPageClose()` | `public` | L2705 |
| `method` | `public int PageFlatten(PdfFlattenFlags nFlag)` | `public` | L2716 |
| `method` | `public PdfLink GetLinkAtPoint(double x, double y)` | `public` | L2728 |
| `method` | `public int GetLinkZOrderAtPoint(double x, double y)` | `public` | L2740 |
| `method` | `public PdfAnnotation GetLinkAnnot(PdfLink link_annot)` | `public` | L2750 |
| `method` | `public PdfAction GetPageAAction(PdfPageAction aa_type)` | `public` | L2760 |
| `method` | `public PdfAnnotation PageCreateAnnot(PdfAnnotSubtypes subtype)` | `public` | L2770 |
| `method` | `public int PageGetAnnotCount()` | `public` | L2779 |
| `method` | `public PdfAnnotation PageGetAnnot(int index)` | `public` | L2789 |
| `method` | `public int PageGetAnnotIndex(PdfAnnotation annot)` | `public` | L2799 |
| `method` | `public bool PageRemoveAnnot(int index)` | `public` | L2809 |
| `method` | `protected override void Dispose(bool disposing)` | `protected` | L2814 |

### `DotPdfium.Wrapper.PdfPagelink`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PdfPagelink.cs:L8`](src/DotPdfium.Core/Wrapper/PdfPagelink.cs#L8)

```csharp
internal  class PdfPagelink
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `internal static PdfPagelink Load(FpdfPagelinkT handle)` | `internal` | L10 |
| `constructor` | `PdfPagelink(FpdfPagelinkT handle)             : base(handle)` | `private` | L15 |
| `property` | `public bool IsNull` | `public` | L18 |
| `method` | `public int WebLinksCount()` | `public` | L25 |
| `method` | `public string GetURL(int link_index)` | `public` | L35 |
| `method` | `public int CountRects(int link_index)` | `public` | L45 |
| `method` | `public FSRectF GetRect(int link_index, int rect_index)` | `public` | L60 |
| `method` | `public bool GetTextRange(int link_index, out int start_char_index, out int char_count)` | `public` | L90 |
| `method` | `protected override void Dispose(bool disposing)` | `protected` | L100 |

### `DotPdfium.Wrapper.PdfPageobject`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PdfPageobject.cs:L16`](src/DotPdfium.Core/Wrapper/PdfPageobject.cs#L16)

```csharp
internal  class PdfPageobject
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  PdfPageObjectOwnership _ownership` | `private` | L18 |
| `property` | `internal PdfPageObjectOwnership Ownership` | `internal` | L20 |
| `property` | `internal bool OwnsHandle` | `internal` | L22 |
| `method` | `internal void TransferOwnershipToNative()` | `internal` | L24 |
| `method` | `internal void TakeOwnershipFromNative()` | `internal` | L29 |
| `method` | `internal void MarkReleased()` | `internal` | L37 |
| `method` | `internal static PdfPageobject Load(FpdfPageobjectT handle, PdfPageObjectOwnership ownership = PdfPageObjectOwnership.OwnedByManaged)` | `internal` | L43 |
| `method` | `internal static PdfPageobject Load(FpdfPageobjectT handle, bool ownsHandle)` | `internal` | L50 |
| `constructor` | `PdfPageobject(FpdfPageobjectT handle, PdfPageObjectOwnership ownership = PdfPageObjectOwnership.OwnedByManaged)             : base(handle)` | `private` | L55 |
| `property` | `public bool IsNull` | `public` | L61 |
| `field` | `public static PdfPageobject Null` | `public` | L63 |
| `property` | `public PdfPageObjectType ObjectType` | `public` | L65 |
| `property` | `public PdfRectangle Bounds` | `public` | L67 |
| `property` | `public IPdfFont Font` | `public` | L77 |
| `property` | `public double FontSize` | `public` | L79 |
| `property` | `public PdfColor FillColor` | `public` | L81 |
| `property` | `public PdfColor StrokeColor` | `public` | L87 |
| `property` | `public float StrokeWidth` | `public` | L93 |
| `property` | `public int TextRenderMode` | `public` | L99 |
| `property` | `public IReadOnlyList<IPdfPageObject> SubObjects` | `public` | L105 |
| `method` | `public void GetMatrix(out double a, out double b, out double c, out double d, out double e, out double f)` | `public` | L123 |
| `method` | `public void SetMatrix(double a, double b, double c, double d, double e, double f)` | `public` | L134 |
| `method` | `public string GetText(IPdfTextPage textPage = null)` | `public` | L139 |
| `method` | `public bool SetText(string text)` | `public` | L146 |
| `method` | `public void Transform(double a, double b, double c, double d, double e, double f)` | `public` | L148 |
| `method` | `public override bool Equals(object obj)` | `public` | L151 |
| `method` | `public override int GetHashCode()` | `public` | L158 |
| `method` | `public static PdfPageobject CreateNewPath(float x, float y)` | `public` | L166 |
| `method` | `public static PdfPageobject CreateNewRect(float x, float y, float w, float h)` | `public` | L179 |
| `method` | `public bool TextSetCharcodes(byte[] charcodes)` | `public` | L189 |
| `method` | `public bool TextSetText(string text)` | `public` | L199 |
| `method` | `public PdfTextRenderMode TextObjGetTextRenderMode()` | `public` | L208 |
| `method` | `public bool TextObjSetTextRenderMode(PdfTextRenderMode render_mode)` | `public` | L220 |
| `method` | `public void PageObjTransform(double a, double b, double c, double d, double e, double f)` | `public` | L238 |
| `method` | `public FSMatrix PageObjGetMatrix()` | `public` | L251 |
| `method` | `public bool PageObjSetMatrix(FSMatrix matrix)` | `public` | L269 |
| `method` | `public bool SetMatrix(float a, float b, float c, float d, float e, float f)` | `public` | L288 |
| `method` | `public int PageObjCountMarks()` | `public` | L352 |
| `method` | `public PdfPageobjectmark PageObjGetMark(int index)` | `public` | L362 |
| `method` | `public PdfPageobjectmark PageObjAddMark(string name)` | `public` | L372 |
| `method` | `public bool PageObjRemoveMark(PdfPageobjectmark mark)` | `public` | L382 |
| `method` | `public PdfPageObjType PageObjGetObjType()` | `public` | L391 |
| `method` | `public byte[] ImageObjGetImageDataDecoded()` | `public` | L400 |
| `method` | `public byte[] ImageObjGetImageDataRaw()` | `public` | L409 |
| `method` | `public PdfBitmap ImageObjGetBitmap()` | `public` | L419 |
| `method` | `public string TextObjGetText(PdfTextpage text_page)` | `public` | L429 |
| `method` | `public bool PageObjHasTransparency()` | `public` | L438 |
| `method` | `public bool PageObjMarkRemoveParam(PdfPageobjectmark mark, string key)` | `public` | L449 |
| `method` | `public bool ImageObjSetMatrix(double a, double b, double c, double d, double e, double f)` | `public` | L468 |
| `method` | `public int ImageObjGetImageFilterCount()` | `public` | L477 |
| `method` | `public string ImageObjGetImageFilter(int index)` | `public` | L487 |
| `method` | `public bool ImageObjGetImageMetadata(PdfPage page, FpdfImageObjMetaData metadata)` | `public` | L498 |
| `method` | `public FSSizeF ImageObjGetImagePixelSize()` | `public` | L509 |
| `method` | `public FSRectF PageObjGetBounds()` | `public` | L528 |
| `method` | `public bool PageObjGetRotatedBounds(FSQuadPointsF quad_points)` | `public` | L550 |
| `method` | `public void PageObjSetBlendMode(string blend_mode)` | `public` | L560 |
| `method` | `public bool PageObjSetStrokeColor(int R, int G, int B, int A)` | `public` | L573 |
| `method` | `public PdfColor PageObjGetStrokeColor()` | `public` | L586 |
| `method` | `public bool PageObjSetStrokeWidth(float width)` | `public` | L604 |
| `method` | `public float PageObjGetStrokeWidth()` | `public` | L613 |
| `method` | `public PdfLineJoin PageObjGetLineJoin()` | `public` | L625 |
| `method` | `public int PageObjSetLineJoin(PdfLineJoin line_join)` | `public` | L636 |
| `method` | `public PdfLineCap PageObjGetLineCap()` | `public` | L646 |
| `method` | `public int PageObjSetLineCap(PdfLineCap line_cap)` | `public` | L657 |
| `method` | `public bool PageObjSetFillColor(int R, int G, int B, int A)` | `public` | L670 |
| `method` | `public PdfColor PageObjGetFillColor()` | `public` | L683 |
| `method` | `public float PageObjGetDashPhase()` | `public` | L700 |
| `method` | `public bool PageObjSetDashPhase(float phase)` | `public` | L712 |
| `method` | `public int PageObjGetDashCount()` | `public` | L721 |
| `method` | `public float[] PageObjGetDashArray()` | `public` | L732 |
| `method` | `public bool PageObjSetDashArray(float[] dash_array, float phase)` | `public` | L764 |
| `method` | `public int PathCountSegments()` | `public` | L779 |
| `method` | `public PdfPathsegment PathGetPathSegment(int index)` | `public` | L789 |
| `method` | `public bool PathMoveTo(float x, float y)` | `public` | L801 |
| `method` | `public bool PathLineTo(float x, float y)` | `public` | L813 |
| `method` | `public bool PathBezierTo(float x1, float y1, float x2, float y2, float x3, float y3)` | `public` | L828 |
| `method` | `public bool PathClose()` | `public` | L838 |
| `method` | `public bool PathSetDrawMode(PdfFillMode fillmode, int stroke)` | `public` | L849 |
| `method` | `public bool PathGetDrawMode(out PdfFillMode fillmode, out int stroke)` | `public` | L861 |
| `method` | `public float TextObjGetFontSize()` | `public` | L877 |
| `method` | `public PdfFont TextObjGetFont()` | `public` | L890 |
| `method` | `public int FormObjCountObjects()` | `public` | L900 |
| `method` | `public PdfPageobject FormObjGetObject(int index)` | `public` | L910 |
| `method` | `public void PageObjTransformClipPath(             double a,             double b,             double c,             double d,             double e,             double f         )` | `public` | L924 |
| `method` | `public PdfClippath PageObjGetClipPath()` | `public` | L941 |
| `property` | `public bool IsActive` | `public` | L949 |
| `property` | `public int MarkedContentId` | `public` | L963 |
| `method` | `public bool TransformF(FSMatrix matrix)` | `public` | L968 |
| `method` | `public bool AddExistingMark(PdfPageobjectmark mark)` | `public` | L976 |
| `method` | `public PdfBitmap GetRenderedFillPattern(PdfDocument document)` | `public` | L985 |
| `method` | `public PdfBitmap GetRenderedStrokePattern(PdfDocument document)` | `public` | L994 |
| `method` | `public bool RemoveObject(PdfPageobject pageObject)` | `public` | L1003 |
| `method` | `public byte[] GetIccProfileDataDecoded(PdfPage page)` | `public` | L1017 |
| `method` | `public bool SetFontSize(float size)` | `public` | L1026 |
| `method` | `public bool SetPositions(float[] positions)` | `public` | L1034 |
| `method` | `protected override void Dispose(bool disposing)` | `protected` | L1039 |

### `DotPdfium.Wrapper.PdfPageobjectmark`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PdfPageobjectmark.cs:L7`](src/DotPdfium.Core/Wrapper/PdfPageobjectmark.cs#L7)

```csharp
internal  class PdfPageobjectmark
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `internal static PdfPageobjectmark Load(FpdfPageobjectmarkT handle)` | `internal` | L9 |
| `constructor` | `PdfPageobjectmark(FpdfPageobjectmarkT handle)             : base(handle)` | `private` | L14 |
| `property` | `public bool IsNull` | `public` | L17 |
| `method` | `public string GetName()` | `public` | L24 |
| `method` | `public int ParamsCount()` | `public` | L33 |
| `method` | `public string GetParamKey(int index)` | `public` | L45 |
| `method` | `public int GetParamValueType(string key)` | `public` | L55 |
| `method` | `public int GetParamIntValue(string key)` | `public` | L67 |
| `method` | `public string GetParamStringValue(string key)` | `public` | L83 |
| `method` | `public string GetParamBlobValue(string key)` | `public` | L95 |
| `method` | `public bool GetParamFloatValue(string key, out float out_value)` | `public` | L103 |
| `method` | `public bool SetFloatParam(FpdfDocumentT document, FpdfPageobjectT page_object, string key, float value)` | `public` | L111 |

### `DotPdfium.Wrapper.PdfPagerange`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PdfPagerange.cs:L7`](src/DotPdfium.Core/Wrapper/PdfPagerange.cs#L7)

```csharp
internal  class PdfPagerange
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `internal static PdfPagerange Load(FpdfPagerangeT handle)` | `internal` | L9 |
| `constructor` | `PdfPagerange(FpdfPagerangeT handle)             : base(handle)` | `private` | L14 |
| `property` | `public bool IsNull` | `public` | L17 |
| `method` | `public long VIEWERREFGetPrintPageRangeCount()` | `public` | L23 |
| `method` | `public int VIEWERREFGetPrintPageRangeElement(long index)` | `public` | L33 |

### `DotPdfium.Wrapper.PdfPathsegment`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PdfPathsegment.cs:L8`](src/DotPdfium.Core/Wrapper/PdfPathsegment.cs#L8)

```csharp
internal  class PdfPathsegment
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `internal static PdfPathsegment Load(FpdfPathsegmentT handle)` | `internal` | L10 |
| `constructor` | `PdfPathsegment(FpdfPathsegmentT handle)             : base(handle)` | `private` | L15 |
| `property` | `public bool IsNull` | `public` | L18 |
| `method` | `public PdfPoint PathSegmentGetPoint()` | `public` | L24 |
| `method` | `public bool PathSegmentGetType()` | `public` | L39 |
| `method` | `protected override void Dispose(bool disposing)` | `protected` | L44 |

### `DotPdfium.Wrapper.PdfSchhandle`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PdfSchhandle.cs:L7`](src/DotPdfium.Core/Wrapper/PdfSchhandle.cs#L7)

```csharp
internal  class PdfSchhandle
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `internal static PdfSchhandle Load(FpdfSchhandleT handle)` | `internal` | L9 |
| `property` | `public bool IsNull` | `public` | L14 |
| `constructor` | `PdfSchhandle(FpdfSchhandleT handle)             : base(handle)` | `private` | L16 |
| `method` | `public bool TextFindNext()` | `public` | L23 |
| `method` | `public bool TextFindPrev()` | `public` | L32 |
| `method` | `public int TextGetSchResultIndex()` | `public` | L41 |
| `method` | `public int TextGetSchCount()` | `public` | L50 |
| `method` | `protected override void Dispose(bool disposing)` | `protected` | L55 |

### `DotPdfium.Wrapper.PdfSignature`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PdfSignature.cs:L7`](src/DotPdfium.Core/Wrapper/PdfSignature.cs#L7)

```csharp
internal  class PdfSignature
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `constructor` | `internal PdfSignature(FpdfSignatureT handle)             : base(handle)` | `internal` | L9 |
| `property` | `public bool IsNull` | `public` | L12 |
| `method` | `public string GetSubFilter()` | `public` | L19 |
| `method` | `public byte[] GetContents()` | `public` | L29 |
| `method` | `public int[] GetByteRange()` | `public` | L39 |
| `method` | `public string GetReason()` | `public` | L49 |
| `method` | `public string GetTime()` | `public` | L59 |
| `method` | `public int GetDocMDPPermission()` | `public` | L68 |

### `DotPdfium.Wrapper.PdfStructelement`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PdfStructelement.cs:L7`](src/DotPdfium.Core/Wrapper/PdfStructelement.cs#L7)

```csharp
internal  class PdfStructelement
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `internal static PdfStructelement Load(FpdfStructelementT handle)` | `internal` | L9 |
| `constructor` | `PdfStructelement(FpdfStructelementT handle)             : base(handle)` | `private` | L14 |
| `property` | `public bool IsNull` | `public` | L17 |
| `method` | `public string GetAltText()` | `public` | L24 |
| `method` | `public string GetActualText()` | `public` | L34 |
| `method` | `public string GetID()` | `public` | L44 |
| `method` | `public string GetExpansion()` | `public` | L52 |
| `method` | `public string GetLang()` | `public` | L62 |
| `method` | `public string GetStringAttribute(string attr_name)` | `public` | L73 |
| `method` | `public int GetMarkedContentID()` | `public` | L82 |
| `method` | `public string GetStructType()` | `public` | L92 |
| `method` | `public string GetObjType()` | `public` | L102 |
| `method` | `public string GetTitle()` | `public` | L112 |
| `method` | `public int ChildrenCount()` | `public` | L121 |
| `method` | `public FpdfStructelementT GetChildAtIndex(int index)` | `public` | L132 |
| `method` | `public int GetChildMarkedContentID(int index)` | `public` | L143 |
| `method` | `public PdfStructelement GetParent()` | `public` | L153 |
| `method` | `public int GetAttributeCount()` | `public` | L162 |
| `method` | `public FpdfStructelementAttrT GetAttributeAtIndex(int index)` | `public` | L173 |
| `method` | `public int GetMarkedContentIdCount()` | `public` | L182 |
| `method` | `public int GetMarkedContentIdAtIndex(int index)` | `public` | L192 |

### `DotPdfium.Wrapper.PdfStructelementAttr`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PdfStructelementAttr.cs:L8`](src/DotPdfium.Core/Wrapper/PdfStructelementAttr.cs#L8)

```csharp
internal  class PdfStructelementAttr
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `constructor` | `PdfStructelementAttr(FpdfStructelementAttrT handle)             : base(handle)` | `private` | L10 |
| `property` | `public bool IsNull` | `public` | L13 |
| `method` | `public int GetAttrCount()` | `public` | L19 |
| `method` | `public string GetAttrName(int index)` | `public` | L29 |
| `method` | `public FpdfStructelementAttrValueT GetValue(string name)` | `public` | L37 |
| `method` | `public int CountChildren(FpdfStructelementAttrValueT value)` | `public` | L45 |
| `method` | `public FpdfStructelementAttrValueT GetChildAtIndex(FpdfStructelementAttrValueT value, int index)` | `public` | L53 |
| `method` | `public int GetType(FpdfStructelementAttrValueT value)` | `public` | L61 |
| `method` | `public bool GetBooleanValue(FpdfStructelementAttrValueT value, out int out_value)` | `public` | L69 |
| `method` | `public bool GetNumberValue(FpdfStructelementAttrValueT value, out float out_value)` | `public` | L77 |
| `method` | `public string GetStringValue(FpdfStructelementAttrValueT value)` | `public` | L85 |
| `method` | `public string GetBlobValue(FpdfStructelementAttrValueT value)` | `public` | L93 |
| `method` | `public int GetAttrType(string name)` | `public` | L103 |
| `method` | `public int GetAttrBooleanValue(string name)` | `public` | L114 |
| `method` | `public float GetAttrNumberValue(string name)` | `public` | L130 |
| `method` | `public string GetAttrStringValue(string name)` | `public` | L145 |
| `method` | `public string GetAttrBlobValue(string name)` | `public` | L155 |

### `DotPdfium.Wrapper.PdfStructtree`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PdfStructtree.cs:L7`](src/DotPdfium.Core/Wrapper/PdfStructtree.cs#L7)

```csharp
internal  class PdfStructtree
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `internal static PdfStructtree Load(FpdfStructtreeT handle)` | `internal` | L9 |
| `constructor` | `PdfStructtree(FpdfStructtreeT handle)             : base(handle)` | `private` | L14 |
| `property` | `public bool IsNull` | `public` | L17 |
| `method` | `public int ChildrenCount()` | `public` | L23 |
| `method` | `public PdfStructelement GetChildAtIndex(int index)` | `public` | L33 |
| `method` | `protected override void Dispose(bool disposing)` | `protected` | L40 |

### `DotPdfium.Wrapper.PdfSysfontinfo`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PdfSysfontinfo.cs:L10`](src/DotPdfium.Core/Wrapper/PdfSysfontinfo.cs#L10)

```csharp
internal  class PdfSysfontinfo
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private static readonly object FontEnvironmentSync` | `private` | L12 |
| `field` | `private static Fonts.PdfSystemFontInfo _configuredFontInfo` | `private` | L13 |
| `method` | `public static void InitLibraryWithConfig(FpdfLibraryConfig config)` | `public` | L20 |
| `method` | `public static void SetSandBoxPolicy(PdfSandboxPolicies policy, bool enable)` | `public` | L30 |
| `method` | `public static FpdfCharsetFontMap[] GetDefaultTTFMaps()` | `public` | L39 |
| `method` | `public static IntPtr GetDefaultSystemFontInfo()` | `public` | L68 |
| `method` | `public static void FreeDefaultSystemFontInfo(IntPtr pFontInfo)` | `public` | L83 |
| `method` | `public static PdfError GetLastError()` | `public` | L93 |
| `method` | `public static Fonts.PdfSystemFontInfo UseFontEnvironment(Fonts.PdfFontResolver environment)` | `public` | L102 |
| `method` | `public static void ConfigureFontEnvironment(Fonts.PdfFontResolver environment)` | `public` | L113 |
| `method` | `public static Fonts.PdfFontResolver ConfigureDefaultFonts(             Action<string, Exception> onError = null         )` | `public` | L140 |
| `method` | `public static void ClearFontEnvironment()` | `public` | L153 |

### `DotPdfium.Wrapper.PdfTextpage`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PdfTextpage.cs:L12`](src/DotPdfium.Core/Wrapper/PdfTextpage.cs#L12)

```csharp
internal  class PdfTextpage
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `internal static PdfTextpage Load(FpdfTextpageT handle)` | `internal` | L14 |
| `property` | `public bool IsNull` | `public` | L19 |
| `constructor` | `PdfTextpage(FpdfTextpageT handle)             : base(handle)` | `private` | L21 |
| `property` | `public int CharCount` | `public` | L24 |
| `method` | `public string GetText()` | `public` | L26 |
| `method` | `PdfRectangle IPdfTextPage.GetCharBox(int index)` | `private` | L28 |
| `method` | `PdfPoint IPdfTextPage.GetCharOrigin(int index)` | `private` | L34 |
| `method` | `public string GetBoundedText(PdfRectangle rect)` | `public` | L41 |
| `method` | `IPdfPageObject IPdfTextPage.GetTextObject(int index)` | `private` | L44 |
| `method` | `public PdfPageobject GetTextObject(int index)` | `public` | L53 |
| `method` | `public PdfPagelink LinkLoadWebLinks()` | `public` | L66 |
| `method` | `public PdfSchhandle FindStart(string findwhat, PdfSearchFlags flags, int start_index)` | `public` | L78 |
| `method` | `public string GetText(int start_index, int matchLength)` | `public` | L95 |
| `method` | `public FSRectF GetCharBox(int index)` | `public` | L112 |
| `method` | `public bool GetLooseCharBox(int index, FSRectF rect)` | `public` | L141 |
| `method` | `public bool GetMatrix(int index, FSMatrix matrix)` | `public` | L152 |
| `method` | `public bool GetCharOrigin(int index, out double x, out double y)` | `public` | L165 |
| `method` | `public string GetBoundedText(double left, double top, double right, double bottom)` | `public` | L181 |
| `method` | `public double GetFontSize(int index)` | `public` | L191 |
| `method` | `public int GetCharIndexAtPos(double x, double y, double xTolerance, double yTolerance)` | `public` | L204 |
| `method` | `public string GetUnicode(int index)` | `public` | L214 |
| `method` | `public int IsGenerated(int index)` | `public` | L224 |
| `method` | `public int IsHyphen(int index)` | `public` | L234 |
| `method` | `public int HasUnicodeMapError(int index)` | `public` | L244 |
| `method` | `public int CountChars()` | `public` | L255 |
| `method` | `public int CountRects(int start_index, int count)` | `public` | L267 |
| `method` | `public FSRectF GetRect(int rect_index)` | `public` | L282 |
| `method` | `public string GetFontInfo(int index, out PdfFxfontFlags flags)` | `public` | L310 |
| `method` | `public int GetFontWeight(int index)` | `public` | L320 |
| `method` | `public PdfTextRenderMode GetTextRenderMode(int index)` | `public` | L330 |
| `method` | `public PdfColor GetFillColor(int index)` | `public` | L346 |
| `method` | `public PdfColor GetStrokeColor(int index)` | `public` | L362 |
| `method` | `public float GetCharAngle(int index)` | `public` | L380 |
| `method` | `public int GetCharIndexFromTextIndex(int nTextIndex)` | `public` | L390 |
| `method` | `public int GetTextIndexFromCharIndex(int nCharIndex)` | `public` | L400 |
| `method` | `protected override void Dispose(bool disposing)` | `protected` | L406 |

### `DotPdfium.Wrapper.PdfXobject`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/PdfXobject.cs:L7`](src/DotPdfium.Core/Wrapper/PdfXobject.cs#L7)

```csharp
internal  class PdfXobject
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `internal static PdfXobject Load(FpdfXobjectT handle)` | `internal` | L9 |
| `constructor` | `PdfXobject(FpdfXobjectT handle)             : base(handle)` | `private` | L14 |
| `property` | `public bool IsNull` | `public` | L17 |
| `method` | `public PdfPageobject NewFormObjectFromXObject()` | `public` | L23 |
| `method` | `protected override void Dispose(bool disposing)` | `protected` | L28 |

### `DotPdfium.Wrapper.TextMatch`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/TextMatch.cs:L6`](src/DotPdfium.Core/Wrapper/TextMatch.cs#L6)

```csharp
internal  class TextMatch
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `property` | `public string Text` | `public` | L8 |
| `property` | `public PageTextSpan TextSpan` | `public` | L9 |
| `property` | `public int Page` | `public` | L10 |
| `property` | `public int PageIndex` | `public` | L12 |
| `property` | `public PdfTextSpan TextSpanModel` | `public` | L13 |
| `property` | `PdfTextSpan IPdfSearchResult.TextSpan` | `private` | L14 |
| `property` | `public PdfRectangle Bounds` | `public` | L15 |
| `constructor` | `public TextMatch(string text, PageTextSpan textSpan, int page)` | `public` | L17 |

### `DotPdfium.Wrapper.TextMatches`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Core/Wrapper/TextMatches.cs:L7`](src/DotPdfium.Core/Wrapper/TextMatches.cs#L7)

```csharp
internal  class TextMatches
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `property` | `public int StartPage` | `public` | L9 |
| `property` | `public int EndPage` | `public` | L11 |
| `property` | `public IList<TextMatch> Items` | `public` | L13 |
| `constructor` | `public TextMatches(int startPage, int endPage, IList<TextMatch> matches)` | `public` | L15 |

## 程序集：DotPdfium.Windows

### `DotPdfium.Orientation`
- **可见性**：`private` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Windows/PdfPrintDocument.cs:L249`](src/DotPdfium.Windows/PdfPrintDocument.cs#L249)

```csharp
private  enum Orientation
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `Portrait = 0` | `private` | L251 |
| `enum-member` | `Landscape = 1` | `private` | L252 |
| `enum-member` | `Horizontal = 0` | `public` | L12 |
| `enum-member` | `Vertical = 1` | `public` | L13 |

### `DotPdfium.PdfPrintDocument`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Windows/PdfPrintDocument.cs:L14`](src/DotPdfium.Windows/PdfPrintDocument.cs#L14)

```csharp
internal  class PdfPrintDocument
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private readonly IPdfDocument _document` | `private` | L16 |
| `field` | `private readonly PdfPrintSettings _settings` | `private` | L17 |
| `field` | `private  int _currentPage` | `private` | L18 |
| `event` | `public event QueryPageSettingsEventHandler BeforeQueryPageSettings` | `public` | L20 |
| `method` | `protected virtual void OnBeforeQueryPageSettings(QueryPageSettingsEventArgs e)` | `protected` | L22 |
| `event` | `public event PrintPageEventHandler BeforePrintPage` | `public` | L29 |
| `method` | `protected virtual void OnBeforePrintPage(PrintPageEventArgs e)` | `protected` | L31 |
| `constructor` | `public PdfPrintDocument(IPdfDocument document, PdfPrintSettings settings)` | `public` | L38 |
| `method` | `protected override void OnBeginPrint(PrintEventArgs e)` | `protected` | L47 |
| `method` | `protected override void OnQueryPageSettings(QueryPageSettingsEventArgs e)` | `protected` | L54 |
| `method` | `protected override void OnPrintPage(PrintPageEventArgs e)` | `protected` | L78 |
| `method` | `private void PrintMultiplePages(PrintPageEventArgs e)` | `private` | L90 |
| `method` | `private void PrintSinglePage(PrintPageEventArgs e)` | `private` | L136 |
| `method` | `private void RenderPage(             PrintPageEventArgs e,             int page,             double left,             double top,             double width,             double height         )` | `private` | L183 |
| `method` | `private static void Swap(ref double a, ref double b)` | `private` | L223 |
| `method` | `private static int AdjustDpi(double value, double dpi)` | `private` | L230 |
| `method` | `private Orientation GetOrientation(PdfSize pageSize)` | `private` | L235 |
| `method` | `private Orientation GetOrientation(Size size)` | `private` | L242 |
| `nested-type` | `private  enum Orientation` | `private` | L249 |

### `DotPdfium.Native.WinSpool.DOC_INFO_1`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Windows/Native/WinSpool/WinSpoolDrv.cs:L29`](src/DotPdfium.Windows/Native/WinSpool/WinSpoolDrv.cs#L29)

```csharp
internal  struct DOC_INFO_1
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `public  string pDocName` | `public` | L32 |
| `field` | `public  string pOutputFile` | `public` | L34 |
| `field` | `public  string pDataType` | `public` | L36 |

### `DotPdfium.Native.WinSpool.DRIVER_INFO_3`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Windows/Native/WinSpool/WinSpoolDrv.cs:L39`](src/DotPdfium.Windows/Native/WinSpool/WinSpoolDrv.cs#L39)

```csharp
internal  struct DRIVER_INFO_3
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `public  uint cVersion` | `public` | L42 |
| `field` | `public  string pName` | `public` | L43 |
| `field` | `public  string pEnvironment` | `public` | L44 |
| `field` | `public  string pDriverPath` | `public` | L45 |
| `field` | `public  string pDataFile` | `public` | L46 |
| `field` | `public  string pConfigFile` | `public` | L47 |
| `field` | `public  string pHelpFile` | `public` | L48 |
| `field` | `public  IntPtr pDependentFiles` | `public` | L49 |
| `field` | `public  string pMonitorName` | `public` | L50 |
| `field` | `public  string pDefaultDataType` | `public` | L51 |

### `DotPdfium.Native.WinSpool.IPrinterApi`
- **可见性**：`internal` | **Kind**：`interface` | **源码**：[`src/DotPdfium.Windows/Native/WinSpool/WinSpoolDrv.cs:L65`](src/DotPdfium.Windows/Native/WinSpool/WinSpoolDrv.cs#L65)

```csharp
internal  interface IPrinterApi
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `int OpenPrinter(string pPrinterName, out IntPtr phPrinter, ref PRINTER_DEFAULTS pDefault)` | `private` | L67 |
| `method` | `int ClosePrinter(IntPtr hPrinter)` | `private` | L68 |
| `method` | `uint StartDocPrinter(IntPtr hPrinter, uint level, ref DOC_INFO_1 di1)` | `private` | L69 |
| `method` | `int EndDocPrinter(IntPtr hPrinter)` | `private` | L70 |
| `method` | `int StartPagePrinter(IntPtr hPrinter)` | `private` | L71 |
| `method` | `int EndPagePrinter(IntPtr hPrinter)` | `private` | L72 |
| `method` | `int WritePrinter(IntPtr hPrinter, byte[] pBuf, int cbBuf, ref int pcWritten)` | `private` | L73 |
| `method` | `int GetPrinterDriver(IntPtr hPrinter, string pEnvironment, int level, IntPtr pDriverInfo, int cbBuf, ref int pcbNeeded)` | `private` | L74 |
| `method` | `int SetJob(IntPtr hPrinter, uint JobId, uint level, IntPtr pJob, uint commandRenamed)` | `private` | L75 |
| `method` | `int GetLastWin32Error()` | `private` | L76 |

### `DotPdfium.Native.WinSpool.JobControl`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Windows/Native/WinSpool/WinSpoolDrv.cs:L54`](src/DotPdfium.Windows/Native/WinSpool/WinSpoolDrv.cs#L54)

```csharp
internal  enum JobControl
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `Pause = 0x01` | `internal` | L56 |
| `enum-member` | `Resume = 0x02` | `internal` | L57 |
| `enum-member` | `Cancel = 0x03` | `internal` | L58 |
| `enum-member` | `Restart = 0x04` | `internal` | L59 |
| `enum-member` | `Delete = 0x05` | `internal` | L60 |
| `enum-member` | `Retain = 0x08` | `internal` | L61 |
| `enum-member` | `Release = 0x09` | `internal` | L62 |

### `DotPdfium.Native.WinSpool.NativeMethods`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Windows/Native/WinSpool/WinSpoolDrv.cs:L110`](src/DotPdfium.Windows/Native/WinSpool/WinSpoolDrv.cs#L110)

```csharp
internal partial class NativeMethods
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `[DllImport("winspool.drv", SetLastError = true)]         public static extern int ClosePrinter(IntPtr hPrinter)` | `public` | L118 |
| `method` | `[DllImport("winspool.drv", CharSet = CharSet.Unicode, SetLastError = true)]         public static extern int GetPrinterDriver(             IntPtr hPrinter,             string pEnvironment,             int level,             IntPtr pDriverInfo,             int cbBuf,             ref int pcbNeeded         )` | `public` | L137 |
| `method` | `[DllImport("winspool.drv", CharSet = CharSet.Unicode, SetLastError = true)]         public static extern uint StartDocPrinterW(             IntPtr hPrinter,             uint level,             [MarshalAs(UnmanagedType.Struct)] ref DOC_INFO_1 di1         )` | `public` | L147 |
| `method` | `[DllImport("winspool.drv", CharSet = CharSet.Unicode, SetLastError = true)]         public static extern int EndDocPrinter(IntPtr hPrinter)` | `public` | L160 |
| `method` | `[DllImport("winspool.drv", CharSet = CharSet.Unicode, SetLastError = true)]         public static extern int StartPagePrinter(IntPtr hPrinter)` | `public` | L169 |
| `method` | `[DllImport("winspool.drv", CharSet = CharSet.Unicode, SetLastError = true)]         public static extern int EndPagePrinter(IntPtr hPrinter)` | `public` | L178 |
| `method` | `[DllImport("winspool.drv", CharSet = CharSet.Unicode, SetLastError = true)]         public static extern int WritePrinter(             IntPtr hPrinter,             [In, Out] byte[] pBuf,             int cbBuf,             ref int pcWritten         )` | `public` | L190 |
| `method` | `[DllImport("winspool.drv", CharSet = CharSet.Unicode, SetLastError = true)]         public static extern int OpenPrinterW(             string pPrinterName,             out IntPtr phPrinter,             ref PRINTER_DEFAULTS pDefault         )` | `public` | L205 |
| `method` | `[DllImport("winspool.drv", EntryPoint = "SetJobA", SetLastError = true)]         public static extern int SetJob(             IntPtr hPrinter,             uint JobId,             uint level,             IntPtr pJob,             uint commandRenamed         )` | `public` | L226 |

### `DotPdfium.Native.WinSpool.PRINTER_ACCESS_MASK`
- **可见性**：`internal` | **Kind**：`enum` | **源码**：[`src/DotPdfium.Windows/Native/WinSpool/WinSpoolDrv.cs:L10`](src/DotPdfium.Windows/Native/WinSpool/WinSpoolDrv.cs#L10)

```csharp
internal  enum PRINTER_ACCESS_MASK
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `enum-member` | `PRINTER_ACCESS_ADMINISTER = 0x00000004` | `internal` | L13 |
| `enum-member` | `PRINTER_ACCESS_USE = 0x00000008` | `internal` | L14 |
| `enum-member` | `PRINTER_ACCESS_MANAGE_LIMITED = 0x00000040` | `internal` | L15 |
| `enum-member` | `PRINTER_ALL_ACCESS = 0x000F000C` | `internal` | L16 |

### `DotPdfium.Native.WinSpool.PRINTER_DEFAULTS`
- **可见性**：`internal` | **Kind**：`struct` | **源码**：[`src/DotPdfium.Windows/Native/WinSpool/WinSpoolDrv.cs:L19`](src/DotPdfium.Windows/Native/WinSpool/WinSpoolDrv.cs#L19)

```csharp
internal  struct PRINTER_DEFAULTS
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `public  string pDatatype` | `public` | L22 |
| `field` | `private  IntPtr pDevMode` | `private` | L24 |
| `field` | `public  PRINTER_ACCESS_MASK DesiredPrinterAccess` | `public` | L26 |

### `DotPdfium.Native.WinSpool.SafePrinter`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Windows/Native/WinSpool/SafePrinter.cs:L11`](src/DotPdfium.Windows/Native/WinSpool/SafePrinter.cs#L11)

```csharp
internal  class SafePrinter
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `property` | `internal static IPrinterApi Api` | `internal` | L13 |
| `constructor` | `internal SafePrinter(IntPtr hPrinter)             : base(true)` | `internal` | L15 |
| `method` | `protected override bool ReleaseHandle()` | `protected` | L21 |
| `method` | `public uint StartDocPrinter(DOC_INFO_1 di1)` | `public` | L34 |
| `method` | `public void EndDocPrinter()` | `public` | L52 |
| `method` | `public void StartPagePrinter()` | `public` | L60 |
| `method` | `public void EndPagePrinter()` | `public` | L68 |
| `method` | `public void WritePrinter(byte[] buffer, int size)` | `public` | L76 |
| `method` | `public IEnumerable<string> GetPrinterDriverDependentFiles()` | `public` | L85 |
| `method` | `internal static IEnumerable<string> ReadMultiSz(IntPtr ptr)` | `internal` | L119 |
| `method` | `public static SafePrinter OpenPrinter(string printerName, ref PRINTER_DEFAULTS defaults)` | `public` | L152 |

### `DotPdfium.Native.WinSpool.WinSpoolPrinterApi`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Windows/Native/WinSpool/WinSpoolDrv.cs:L79`](src/DotPdfium.Windows/Native/WinSpool/WinSpoolDrv.cs#L79)

```csharp
internal  class WinSpoolPrinterApi
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `public static readonly WinSpoolPrinterApi Instance` | `public` | L81 |
| `method` | `public int OpenPrinter(string pPrinterName, out IntPtr phPrinter, ref PRINTER_DEFAULTS pDefault)` | `public` | L83 |
| `method` | `public int ClosePrinter(IntPtr hPrinter)` | `public` | L86 |
| `method` | `public uint StartDocPrinter(IntPtr hPrinter, uint level, ref DOC_INFO_1 di1)` | `public` | L88 |
| `method` | `public int EndDocPrinter(IntPtr hPrinter)` | `public` | L91 |
| `method` | `public int StartPagePrinter(IntPtr hPrinter)` | `public` | L93 |
| `method` | `public int EndPagePrinter(IntPtr hPrinter)` | `public` | L95 |
| `method` | `public int WritePrinter(IntPtr hPrinter, byte[] pBuf, int cbBuf, ref int pcWritten)` | `public` | L97 |
| `method` | `public int GetPrinterDriver(IntPtr hPrinter, string pEnvironment, int level, IntPtr pDriverInfo, int cbBuf, ref int pcbNeeded)` | `public` | L100 |
| `method` | `public int SetJob(IntPtr hPrinter, uint JobId, uint level, IntPtr pJob, uint commandRenamed)` | `public` | L103 |
| `method` | `public int GetLastWin32Error()` | `public` | L106 |

### `DotPdfium.Printing.PdfDocumentPrinter`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`src/DotPdfium.Windows/Printing/PdfDocumentPrinter.cs:L12`](src/DotPdfium.Windows/Printing/PdfDocumentPrinter.cs#L12)

```csharp
internal sealed class PdfDocumentPrinter
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private readonly IPdfDocument _document` | `private` | L14 |
| `constructor` | `public PdfDocumentPrinter(IPdfDocument document)` | `public` | L16 |
| `method` | `public PrintDocument CreatePrintDocument()` | `public` | L22 |
| `method` | `public PrintDocument CreatePrintDocument(PdfPrintMode printMode)` | `public` | L28 |
| `method` | `public PrintDocument CreatePrintDocument(PdfPrintSettings settings)` | `public` | L34 |

## 程序集：PdfiumViewer

### `PdfiumViewer.CachedLink`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`PdfiumViewer/PdfiumViewer/PageCache.cs:L45`](PdfiumViewer/PdfiumViewer/PageCache.cs#L45)

```csharp
internal  class CachedLink
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `property` | `public IPdfPageLink Link` | `public` | L47 |
| `property` | `public Rectangle Bounds` | `public` | L48 |
| `constructor` | `public CachedLink(IPdfPageLink link, Rectangle bounds)` | `public` | L50 |

### `PdfiumViewer.CharacterHelper`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`PdfiumViewer/PdfiumViewer/CharacterMarker.cs:L225`](PdfiumViewer/PdfiumViewer/CharacterMarker.cs#L225)

```csharp
internal  class CharacterHelper
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `public static int GetSelectedHandle(Point p, RectangleF rectangle)` | `public` | L232 |
| `method` | `public static RectangleF GetHandleRect(int index, RectangleF rectangle)` | `public` | L264 |
| `method` | `private static PointF GetHandle(int index, RectangleF rectangle)` | `private` | L273 |
| `method` | `public static float Distance(float deltaX, float deltaY)` | `public` | L325 |
| `method` | `public static float Direction(float deltaX, float deltaY)` | `public` | L329 |

### `PdfiumViewer.CharacterMarker`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`PdfiumViewer/PdfiumViewer/CharacterMarker.cs:L12`](PdfiumViewer/PdfiumViewer/CharacterMarker.cs#L12)

```csharp
internal  class CharacterMarker
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `property` | `public int Page` | `public` | L14 |
| `property` | `public List<ObjectInformation> ObjectInformation` | `public` | L15 |
| `field` | `private  List<ObjectInformation> _objectInformation` | `private` | L17 |
| `constructor` | `public CharacterMarker(int page, List<ObjectInformation> objectInformation)` | `public` | L18 |
| `method` | `public void Draw(PdfRenderer renderer, Graphics graphics)` | `public` | L24 |
| `method` | `private void TransformRect(Rectangle bounds, PdfRenderer renderer, Graphics graphics, ObjectInformation info, Pen penHighlight)` | `private` | L43 |
| `method` | `private void DrawControlPoints(Rectangle bounds, Graphics graphics, bool all = true)` | `private` | L63 |
| `method` | `private void DrawLine(PdfRenderer renderer, Graphics graphics, List<ObjectInformation> objects, Pen pen, Pen penHighlight)` | `private` | L92 |

### `PdfiumViewer.Constants`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`PdfiumViewer/PdfiumViewer/Win32.cs:L63`](PdfiumViewer/PdfiumViewer/Win32.cs#L63)

```csharp
internal static class Constants
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `public const int SB_HORZ` | `public` | L65 |
| `field` | `public const int SB_VERT` | `public` | L66 |
| `field` | `public const int SB_CTL` | `public` | L67 |
| `field` | `public const int SB_BOTH` | `public` | L68 |
| `field` | `public const int SIF_RANGE` | `public` | L70 |
| `field` | `public const int SIF_PAGE` | `public` | L71 |
| `field` | `public const int SIF_POS` | `public` | L72 |
| `field` | `public const int SIF_DISABLENOSCROLL` | `public` | L73 |
| `field` | `public const int SIF_TRACKPOS` | `public` | L74 |
| `field` | `public const int SIF_ALL` | `public` | L75 |
| `field` | `public const int WM_HSCROLL` | `public` | L77 |
| `field` | `public const int WM_VSCROLL` | `public` | L78 |
| `field` | `public const int WM_SETCURSOR` | `public` | L79 |
| `field` | `public const int WM_MOUSEWHEEL` | `public` | L80 |
| `field` | `public const int SB_LINEUP` | `public` | L82 |
| `field` | `public const int SB_LINELEFT` | `public` | L83 |
| `field` | `public const int SB_LINEDOWN` | `public` | L84 |
| `field` | `public const int SB_LINERIGHT` | `public` | L85 |
| `field` | `public const int SB_PAGEUP` | `public` | L86 |
| `field` | `public const int SB_PAGELEFT` | `public` | L87 |
| `field` | `public const int SB_PAGEDOWN` | `public` | L88 |
| `field` | `public const int SB_PAGERIGHT` | `public` | L89 |
| `field` | `public const int SB_THUMBPOSITION` | `public` | L90 |
| `field` | `public const int SB_THUMBTRACK` | `public` | L91 |
| `field` | `public const int SB_TOP` | `public` | L92 |
| `field` | `public const int SB_LEFT` | `public` | L93 |
| `field` | `public const int SB_BOTTOM` | `public` | L94 |
| `field` | `public const int SB_RIGHT` | `public` | L95 |
| `field` | `public const int SB_ENDSCROLL` | `public` | L96 |
| `field` | `public const int WS_HSCROLL` | `public` | L98 |
| `field` | `public const int WS_VSCROLL` | `public` | L99 |
| `field` | `public const uint SW_SCROLLCHILDREN` | `public` | L101 |
| `field` | `public const uint SW_INVALIDATE` | `public` | L102 |

### `PdfiumViewer.DeleBoundedEdit`
- **可见性**：`internal` | **Kind**：`delegate` | **源码**：[`PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L32`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L32)

```csharp
internal  delegate DeleBoundedEdit
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `internal delegate void DeleBoundedEdit(int page, IPdfPageObject pdfobject);` | `internal` | L32 |

### `PdfiumViewer.DragState`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`PdfiumViewer/PdfiumViewer/PageState.cs:L11`](PdfiumViewer/PdfiumViewer/PageState.cs#L11)

```csharp
internal  class DragState
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `property` | `public IPdfPageLink Link` | `public` | L13 |
| `property` | `public Point Location` | `public` | L14 |

### `PdfiumViewer.MouseState`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`PdfiumViewer/PdfiumViewer/PageState.cs:L17`](PdfiumViewer/PdfiumViewer/PageState.cs#L17)

```csharp
internal  class MouseState
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `property` | `public Point MouseLocation` | `public` | L19 |
| `property` | `public PdfPagePoint PdfLocation` | `public` | L20 |
| `property` | `public int CharacterIndex` | `public` | L21 |

### `PdfiumViewer.ObjectInformation`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`PdfiumViewer/PdfiumViewer/ObjectInformation.cs:L12`](PdfiumViewer/PdfiumViewer/ObjectInformation.cs#L12)

```csharp
internal  class ObjectInformation
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `constructor` | `public ObjectInformation(int page, IPdfPageObject pdfPageobject, List<int> indexs, PdfPageObjectType fpdfPageObj, RectangleF bounds)` | `public` | L14 |
| `property` | `public int Page` | `public` | L23 |
| `property` | `public List<int> Indexs` | `public` | L25 |
| `property` | `public PdfPageObjectType PageObjType` | `public` | L27 |
| `property` | `public RectangleF ObjBounds` | `public` | L29 |
| `property` | `public bool Highlight` | `public` | L31 |
| `property` | `public bool IsSelect` | `public` | L33 |
| `property` | `public IPdfPageObject PdfPageobject` | `public` | L35 |
| `property` | `public Rectangle ObjRectangle` | `public` | L37 |
| `property` | `public Rectangle ObjMoveRectangle` | `public` | L39 |
| `property` | `public float Direction` | `public` | L41 |
| `property` | `public PointF DirectionEnd` | `public` | L43 |
| `property` | `public bool IsObjectValid` | `public` | L45 |
| `property` | `public List<ObjectInformation> SubObjectInformations` | `public` | L47 |
| `method` | `public override bool Equals(object obj)` | `public` | L49 |
| `method` | `public override int GetHashCode()` | `public` | L58 |

### `PdfiumViewer.PageCache`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`PdfiumViewer/PdfiumViewer/PageCache.cs:L10`](PdfiumViewer/PdfiumViewer/PageCache.cs#L10)

```csharp
internal  class PageCache
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `property` | `public List<CachedLink> CachedLinks` | `public` | L12 |
| `property` | `public Rectangle Bounds` | `public` | L13 |
| `property` | `public Rectangle OuterBounds` | `public` | L14 |
| `property` | `public Image Image` | `public` | L15 |
| `property` | `public List<ObjectInformation> ObjectInformation` | `public` | L16 |
| `field` | `private  bool dispose` | `private` | L17 |
| `method` | `private void Dispose(bool disposing)` | `private` | L18 |
| `method` | `public void Close()` | `public` | L30 |
| `method` | `void IDisposable.Dispose()` | `private` | L34 |

### `PdfiumViewer.ScrollProperties`
- **可见性**：`private` | **Kind**：`class` | **源码**：[`PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L707`](PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L707)

```csharp
private  class ScrollProperties
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  int _smallChange` | `private` | L709 |
| `field` | `private  int _largeChange` | `private` | L710 |
| `field` | `private readonly int _orientation` | `private` | L711 |
| `field` | `private readonly CustomScrollControl _parentControl` | `private` | L712 |
| `constructor` | `public ScrollProperties(CustomScrollControl container, int orientation)` | `public` | L714 |
| `property` | `public int Maximum` | `public` | L722 |
| `property` | `public int Value` | `public` | L724 |
| `property` | `public bool Visible` | `public` | L726 |
| `property` | `public int LargeChange` | `public` | L728 |
| `property` | `public int SmallChange` | `public` | L734 |
| `method` | `public void UpdateScrollInfo()` | `public` | L740 |

### `PdfiumViewer.ShadeBorder`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`PdfiumViewer/PdfiumViewer/ShadeBorder.cs:L11`](PdfiumViewer/PdfiumViewer/ShadeBorder.cs#L11)

```csharp
internal  class ShadeBorder
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `public static readonly Padding Size` | `public` | L13 |
| `field` | `private  bool _disposed` | `private` | L14 |
| `field` | `private  TextureBrush _n` | `private` | L15 |
| `field` | `private  Image _ne` | `private` | L16 |
| `field` | `private  TextureBrush _e` | `private` | L17 |
| `field` | `private  Image _se` | `private` | L18 |
| `field` | `private  TextureBrush _s` | `private` | L19 |
| `field` | `private  Image _sw` | `private` | L20 |
| `field` | `private  TextureBrush _w` | `private` | L21 |
| `field` | `private  Image _nw` | `private` | L22 |
| `constructor` | `public ShadeBorder()` | `public` | L24 |
| `method` | `public void Draw(Graphics graphics, Rectangle bounds)` | `public` | L36 |
| `method` | `public void Dispose()` | `public` | L112 |

### `PdfiumViewer.ShearMarker`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`PdfiumViewer/PdfiumViewer/ShearMarker.cs:L10`](PdfiumViewer/PdfiumViewer/ShearMarker.cs#L10)

```csharp
internal  class ShearMarker
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `private  Rectangle _currRect` | `private` | L12 |
| `property` | `public int Page` | `public` | L13 |
| `property` | `public Rectangle Rectangle` | `public` | L14 |
| `property` | `public Rectangle MoveRectangle` | `public` | L15 |
| `constructor` | `public ShearMarker(int page, Rectangle currRect)` | `public` | L16 |
| `method` | `public void Draw(PdfRenderer renderer, Graphics graphics)` | `public` | L21 |
| `method` | `private void DrawInfoPanel(Graphics g, Rectangle rect)` | `private` | L54 |

### `PdfiumViewer.SizeInfo`
- **可见性**：`private` | **Kind**：`class` | **源码**：[`PdfiumViewer/PdfiumViewer/AnnotMarker.cs:L107`](PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L107)

```csharp
private  class SizeInfo
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `property` | `public SizeF size` | `public` | L109 |
| `property` | `public string context` | `public` | L110 |
| `constructor` | `public SizeInfo(SizeF size, string context)` | `public` | L111 |

### `PdfiumViewer.StreamExtensions`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`PdfiumViewer/PdfiumViewer/StreamExtensions.cs:L8`](PdfiumViewer/PdfiumViewer/StreamExtensions.cs#L8)

```csharp
internal static class StreamExtensions
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `public static byte[] ToByteArray(Stream stream)` | `public` | L10 |
| `method` | `private static byte[] ReadBytesFast(Stream stream)` | `private` | L26 |
| `method` | `private static byte[] ReadBytesSlow(Stream stream)` | `private` | L47 |
| `method` | `public static void CopyStream(Stream from, Stream to)` | `public` | L57 |

### `PdfiumViewer.TextEditFontCacheEntry`
- **可见性**：`private` | **Kind**：`class` | **源码**：[`PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L70`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L70)

```csharp
private sealed class TextEditFontCacheEntry
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `constructor` | `public TextEditFontCacheEntry(string fontPath, HashSet<int> codePoints, IPdfFont font)` | `public` | L72 |
| `property` | `public string FontPath` | `public` | L79 |
| `property` | `public HashSet<int> CodePoints` | `public` | L80 |
| `property` | `public IPdfFont Font` | `public` | L81 |

### `PdfiumViewer.TextSelectionState`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`PdfiumViewer/PdfiumViewer/PageState.cs:L24`](PdfiumViewer/PdfiumViewer/PageState.cs#L24)

```csharp
internal  class TextSelectionState
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `property` | `public int StartPage` | `public` | L26 |
| `property` | `public int StartIndex` | `public` | L27 |
| `property` | `public int EndPage` | `public` | L28 |
| `property` | `public int EndIndex` | `public` | L29 |
| `method` | `public TextSelectionState GetNormalized()` | `public` | L31 |

### `PdfiumViewer.Util`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`PdfiumViewer/PdfiumViewer/Win32.cs:L105`](PdfiumViewer/PdfiumViewer/Win32.cs#L105)

```csharp
internal static class Util
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `public static int LOWORD(IntPtr value)` | `public` | L107 |
| `method` | `public static int HIWORD(IntPtr value)` | `public` | L108 |
| `method` | `public static int LOWORD(int value)` | `public` | L109 |
| `method` | `public static int HIWORD(int value)` | `public` | L110 |
| `method` | `public static int SignedHIWORD(IntPtr value)` | `public` | L111 |
| `method` | `public static int SignedLOWORD(IntPtr value)` | `public` | L112 |
| `method` | `public static int SignedHIWORD(int value)` | `public` | L113 |
| `method` | `public static int SignedLOWORD(int value)` | `public` | L114 |

### `PdfiumViewer.WheelFilter`
- **可见性**：`private` | **Kind**：`class` | **源码**：[`PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L291`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L291)

```csharp
private  class WheelFilter
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `method` | `public bool PreFilterMessage(ref Message m)` | `public` | L293 |

### `PdfiumViewer.Win32`
- **可见性**：`internal` | **Kind**：`class` | **源码**：[`PdfiumViewer/PdfiumViewer/Win32.cs:L7`](PdfiumViewer/PdfiumViewer/Win32.cs#L7)

```csharp
internal static class Win32
```

| 成员类型 | 声明签名 | 可见性 | 行号 |
| --- | --- | --- | --- |
| `field` | `public const int SB_HORZ` | `public` | L9 |
| `field` | `public const int SB_VERT` | `public` | L10 |
| `field` | `public const int SB_CTL` | `public` | L11 |
| `field` | `public const int SB_BOTH` | `public` | L12 |
| `field` | `public const int SIF_RANGE` | `public` | L14 |
| `field` | `public const int SIF_PAGE` | `public` | L15 |
| `field` | `public const int SIF_POS` | `public` | L16 |
| `field` | `public const int SIF_DISABLENOSCROLL` | `public` | L17 |
| `field` | `public const int SIF_TRACKPOS` | `public` | L18 |
| `field` | `public const int SIF_ALL` | `public` | L19 |
| `field` | `public const int WM_HSCROLL` | `public` | L21 |
| `field` | `public const int WM_VSCROLL` | `public` | L22 |
| `field` | `public const int SB_LINEUP` | `public` | L24 |
| `field` | `public const int SB_LINELEFT` | `public` | L25 |
| `field` | `public const int SB_LINEDOWN` | `public` | L26 |
| `field` | `public const int SB_LINERIGHT` | `public` | L27 |
| `field` | `public const int SB_PAGEUP` | `public` | L28 |
| `field` | `public const int SB_PAGELEFT` | `public` | L29 |
| `field` | `public const int SB_PAGEDOWN` | `public` | L30 |
| `field` | `public const int SB_PAGERIGHT` | `public` | L31 |
| `field` | `public const int SB_THUMBPOSITION` | `public` | L32 |
| `field` | `public const int SB_THUMBTRACK` | `public` | L33 |
| `field` | `public const int SB_TOP` | `public` | L34 |
| `field` | `public const int SB_LEFT` | `public` | L35 |
| `field` | `public const int SB_BOTTOM` | `public` | L36 |
| `field` | `public const int SB_RIGHT` | `public` | L37 |
| `field` | `public const int SB_ENDSCROLL` | `public` | L38 |
| `field` | `public const int WS_HSCROLL` | `public` | L40 |
| `field` | `public const int WS_VSCROLL` | `public` | L41 |
| `field` | `public const int WM_SETCURSOR` | `public` | L43 |
| `field` | `public const int WM_MOUSEWHEEL` | `public` | L44 |
| `method` | `[DllImport("user32.dll", EntryPoint = "ScrollWindowEx")]         public static extern int ScrollWindowEx(HandleRef hWnd, int dx, int dy, IntPtr prcScroll, ref RECT prcClip, IntPtr hrgnUpdate, ref RECT prcUpdate, uint flags)` | `public` | L46 |
| `method` | `[DllImport("user32.dll", EntryPoint = "GetScrollInfo")]         [return: MarshalAs(UnmanagedType.Bool)]         public static extern bool GetScrollInfo(HandleRef hwnd, int fnBar, ScrollInfo lpsi)` | `public` | L49 |
| `method` | `[DllImport("user32.dll", EntryPoint = "SetScrollInfo")]         public static extern int SetScrollInfo(HandleRef hwnd, int fnBar, [In] ScrollInfo lpsi, bool fRedraw)` | `public` | L53 |
| `method` | `[DllImport("user32.dll", EntryPoint = "SendMessage", CharSet = CharSet.Auto)]         public static extern UIntPtr SendMessage(IntPtr handle, int message, IntPtr wParam, IntPtr lParam)` | `public` | L56 |
| `method` | `[DllImport("user32.dll", EntryPoint = "WindowFromPoint")]         public static extern IntPtr WindowFromPoint(Point pt)` | `public` | L59 |

