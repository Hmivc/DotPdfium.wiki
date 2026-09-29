English | [简体中文](./Internal-API-Index.zh-CN)

# Internal Implementation API Index

> [!IMPORTANT]
> The declarations listed in this document are `internal`, `private protected` or `private` internal implementation APIs. They are not part of the stable public API contract, so external callers must not depend on them directly.

## Assembly: AvaloniaPdfiumViewer

### `AvaloniaPdfiumViewer.RelayCommand`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`Avalonia/AvaloniaPdfiumViewer/PdfViewerCommands.cs:L5`](Avalonia/AvaloniaPdfiumViewer/PdfViewerCommands.cs#L5)

```csharp
internal sealed class RelayCommand
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private readonly Action _execute` | `private` | L7 |
| `field` | `private readonly Func<bool>? _canExecute` | `private` | L8 |
| `constructor` | `public RelayCommand(Action execute, Func<bool>? canExecute = null)` | `public` | L15 |
| `method` | `public bool CanExecute(object? parameter)` | `public` | L26 |
| `method` | `public void Execute(object? parameter)` | `public` | L32 |
| `event` | `public event EventHandler? CanExecuteChanged` | `public` | L37 |
| `method` | `public void RaiseCanExecuteChanged()` | `public` | L42 |

### `AvaloniaPdfiumViewer.TextSelectionState`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`Avalonia/AvaloniaPdfiumViewer/TextSelectionState.cs:L7`](Avalonia/AvaloniaPdfiumViewer/TextSelectionState.cs#L7)

```csharp
internal sealed class TextSelectionState
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `property` | `public int StartPage` | `public` | L12 |
| `property` | `public int StartIndex` | `public` | L16 |
| `property` | `public int EndPage` | `public` | L20 |
| `property` | `public int EndIndex` | `public` | L24 |
| `method` | `public TextSelectionState? GetNormalized()` | `public` | L31 |

## Assembly: DotPdfium.Core

### `DotPdfium.PdfDocumentOperations`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/PdfDocumentOperations.cs:L14`](src/DotPdfium.Core/PdfDocumentOperations.cs#L14)

```csharp
internal  class PdfDocumentOperations
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `property` | `public static IPdfDocumentOperations Default` | `public` | L19 |
| `method` | `public IPdfDocument Merge(IEnumerable<IPdfDocument> documents)` | `public` | L22 |
| `method` | `public IPdfDocument Merge(params IPdfDocument[] documents)` | `public` | L73 |
| `method` | `public IPdfDocument ExtractPages(IPdfDocument sourceDocument, IEnumerable<int> pageIndices)` | `public` | L79 |
| `method` | `public IPdfDocument ExtractPages(IPdfDocument sourceDocument, params int[] pageIndices)` | `public` | L123 |
| `method` | `public IList<IPdfDocument> Split(IPdfDocument sourceDocument, int pagesPerDocument = 1)` | `public` | L129 |
| `method` | `private static PdfDocument EnsurePdfDocument(IPdfDocument doc, string paramName)` | `private` | L171 |

### `DotPdfium.PdfiumDocumentFactory`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/PdfiumDocumentFactory.cs:L9`](src/DotPdfium.Core/PdfiumDocumentFactory.cs#L9)

```csharp
internal sealed class PdfiumDocumentFactory
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `public IPdfDocument Open(string path, PdfOpenOptions options = null)` | `public` | L17 |
| `method` | `public IPdfDocument Open(string path, string password)` | `public` | L28 |
| `method` | `public IPdfDocument Open(Stream stream, PdfOpenOptions options = null)` | `public` | L39 |
| `method` | `public IPdfDocument Open(Stream stream, string password, bool leaveOpen = false)` | `public` | L51 |
| `method` | `public IPdfDocument Open(byte[] buffer, PdfOpenOptions options = null)` | `public` | L62 |
| `method` | `public IPdfDocument Open(byte[] buffer, string password)` | `public` | L73 |
| `method` | `public IPdfDocument CreateNew()` | `public` | L94 |
| `method` | `public IPdfDocument CreateEmpty()` | `public` | L103 |

### `DotPdfium.PdfSupport`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/PdfSupport.cs:L6`](src/DotPdfium.Core/PdfSupport.cs#L6)

```csharp
internal static class PdfSupport
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `public static PdfDocument GetPage(this PdfDocument src_doc, params int[] srcPageIndices)` | `public` | L14 |
| `method` | `public static void MergePage(this PdfDocument dest_doc, params PdfDocument[] src_docs)` | `public` | L30 |
| `method` | `public static void ImportPage(this PdfDocument dest_doc, PdfDocument src_doc, int index)` | `public` | L56 |

### `DotPdfium.StreamManager`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/StreamManager.cs:L7`](src/DotPdfium.Core/StreamManager.cs#L7)

```csharp
internal static class StreamManager
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private static readonly object _syncRoot` | `private` | L9 |
| `field` | `private static int _nextId` | `private` | L10 |
| `field` | `private static readonly Dictionary<int, Stream> _files` | `private` | L11 |
| `method` | `public static int Register(Stream stream)` | `public` | L18 |
| `method` | `public static void Unregister(int id, bool disposeStream = true)` | `public` | L36 |
| `method` | `public static Stream Get(int id)` | `public` | L54 |

### `DotPdfium.Annotations.PdfAnnotationCollection`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Annotations/PdfAnnotationCollection.cs:L16`](src/DotPdfium.Core/Annotations/PdfAnnotationCollection.cs#L16)

```csharp
internal  class PdfAnnotationCollection
```

| Member Type | Declaration Signature | Visibility | Line |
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
| `method` | `public void Dispose()` | `public` | L114 |

### `DotPdfium.Attachments.PdfAttachmentCollection`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Attachments/PdfAttachmentCollection.cs:L15`](src/DotPdfium.Core/Attachments/PdfAttachmentCollection.cs#L15)

```csharp
internal  class PdfAttachmentCollection
```

| Member Type | Declaration Signature | Visibility | Line |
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
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Bookmarks/PdfDocumentBookmarks.cs:L14`](src/DotPdfium.Core/Bookmarks/PdfDocumentBookmarks.cs#L14)

```csharp
internal  class PdfDocumentBookmarks
```

| Member Type | Declaration Signature | Visibility | Line |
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
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Editor/PdfDocumentEditor.cs:L13`](src/DotPdfium.Core/Editor/PdfDocumentEditor.cs#L13)

```csharp
internal sealed class PdfDocumentEditor
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private readonly PdfDocument _document` | `private` | L15 |
| `constructor` | `public PdfDocumentEditor(PdfDocument document)` | `public` | L21 |
| `method` | `public IPdfPage InsertBlankPage(int index, double width, double height)` | `public` | L27 |
| `method` | `public IPdfPage AppendBlankPage(double width, double height)` | `public` | L41 |
| `method` | `public IPdfPage AddPage(double width, double height)` | `public` | L47 |
| `method` | `public void DeletePage(int index)` | `public` | L53 |
| `method` | `public void MovePage(int sourceIndex, int destinationIndex)` | `public` | L62 |
| `method` | `public void RotatePage(int index, PdfRotation rotation)` | `public` | L71 |
| `method` | `public void ImportPages(IPdfDocument sourceDocument, IEnumerable<int> sourcePageIndices = null, int destinationIndex = -1)` | `public` | L80 |
| `method` | `public IPdfDocument ImportNPagesToOne(float outputWidth, float outputHeight, int numPagesOnXAxis = 2, int numPagesOnYAxis = 1)` | `public` | L103 |

### `DotPdfium.Editor.PdfPageEditor`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Editor/PdfPageEditor.cs:L14`](src/DotPdfium.Core/Editor/PdfPageEditor.cs#L14)

```csharp
internal sealed class PdfPageEditor
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private readonly PdfPage _page` | `private` | L16 |
| `constructor` | `public PdfPageEditor(PdfPage page)` | `public` | L22 |
| `method` | `public void AddText(string text, float posX, float posY, float fontSize, PdfColor fillColor, string fontName = "Helvetica")` | `public` | L28 |
| `method` | `public void AddImage(string imagePath, float posX, float posY, float width, float height)` | `public` | L45 |
| `method` | `public void AddImage(Stream imageStream, float posX, float posY, float width, float height)` | `public` | L59 |
| `method` | `public void AddImage(byte[] imageData, float posX, float posY, float width, float height)` | `public` | L74 |
| `method` | `public IPdfPageObject CreateTextObject(IPdfFont font, double fontSize)` | `public` | L88 |
| `method` | `public IPdfPageObject CreateTextObject(string fontName, double fontSize)` | `public` | L101 |
| `method` | `public bool InsertObject(IPdfPageObject obj)` | `public` | L111 |
| `method` | `public bool InsertObject(IPdfPageObject obj, int index)` | `public` | L124 |
| `method` | `public bool RemoveObject(IPdfPageObject obj)` | `public` | L137 |
| `method` | `public bool GenerateContent()` | `public` | L150 |
| `method` | `public void RefreshTextPage()` | `public` | L157 |
| `method` | `public void Flatten(bool forPrinting = false)` | `public` | L164 |
| `method` | `public void SetRotation(PdfRotation rotation)` | `public` | L177 |

### `DotPdfium.Extensions.BigEndian`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L1043`](src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L1043)

```csharp
internal static class BigEndian
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `public static ushort ReadUInt16(byte[] data, int offset)` | `public` | L1051 |
| `method` | `public static short ReadInt16(byte[] data, int offset)` | `public` | L1062 |
| `method` | `public static uint ReadUInt32(byte[] data, int offset)` | `public` | L1073 |
| `method` | `public static void WriteUInt16(byte[] data, int offset, ushort value)` | `public` | L1087 |
| `method` | `public static void WriteUInt32(byte[] data, int offset, uint value)` | `public` | L1099 |

### `DotPdfium.Extensions.CmapBuilder`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L878`](src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L878)

```csharp
internal static class CmapBuilder
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `public static byte[] Build(             Dictionary<int, ushort> unicodeToOldGlyph,             Dictionary<ushort, ushort> oldToNew         )` | `public` | L886 |
| `method` | `private static byte[] BuildFormat4(CmapPair[] pairs)` | `private` | L925 |
| `method` | `private static byte[] BuildFormat12(CmapPair[] pairs)` | `private` | L974 |
| `method` | `private static void WriteU16(MemoryStream s, ushort v)` | `private` | L1009 |
| `method` | `private static void WriteU32(MemoryStream s, uint v)` | `private` | L1015 |
| `method` | `private static int HighestPowerOfTwo(int value)` | `private` | L1023 |
| `method` | `private static int Log2(int value)` | `private` | L1031 |

### `DotPdfium.Extensions.CmapGroup12`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L849`](src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L849)

```csharp
internal readonly struct CmapGroup12
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `public readonly uint Start` | `public` | L854 |
| `field` | `public readonly uint End` | `public` | L858 |
| `field` | `public readonly uint StartGlyph` | `public` | L862 |
| `constructor` | `public CmapGroup12(uint start, uint end, uint startGlyph)` | `public` | L870 |

### `DotPdfium.Extensions.CmapPair`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L765`](src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L765)

```csharp
internal readonly struct CmapPair
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `public readonly int CodePoint` | `public` | L770 |
| `field` | `public readonly ushort GlyphId` | `public` | L774 |
| `constructor` | `public CmapPair(int codePoint, ushort glyphId)` | `public` | L781 |
| `method` | `public bool Equals(CmapPair other)` | `public` | L792 |
| `method` | `public override bool Equals(object obj)` | `public` | L802 |
| `method` | `public override int GetHashCode()` | `public` | L811 |

### `DotPdfium.Extensions.CmapSegment4`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L820`](src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L820)

```csharp
internal readonly struct CmapSegment4
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `public readonly ushort Start` | `public` | L825 |
| `field` | `public readonly ushort End` | `public` | L829 |
| `field` | `public readonly short Delta` | `public` | L833 |
| `constructor` | `public CmapSegment4(ushort start, ushort end, short delta)` | `public` | L841 |

### `DotPdfium.Extensions.ColorExtension`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Extensions/ColorExtension.cs:L5`](src/DotPdfium.Core/Extensions/ColorExtension.cs#L5)

```csharp
internal static class ColorExtension
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `public static int ToArgb(this PdfColor color)` | `public` | L12 |

### `DotPdfium.Extensions.Extensions`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Extensions/Extensions.cs:L8`](src/DotPdfium.Core/Extensions/Extensions.cs#L8)

```csharp
internal static class Extensions
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `internal static FpdfRenderFlags ToFpdfRenderFlags(this PdfRenderFlags flags)` | `internal` | L10 |
| `method` | `internal static T ToEnum<T>(this int obj)` | `internal` | L17 |
| `method` | `internal static T ToEnum<T>(this uint obj)` | `internal` | L22 |
| `method` | `internal static int ToInt<T>(this T enumValue)             where T : Enum` | `internal` | L27 |
| `method` | `internal static uint ToUint<T>(this T enumValue)             where T : Enum` | `internal` | L33 |

### `DotPdfium.Extensions.FSRectFExtension`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Extensions/FSRectFExtension.cs:L6`](src/DotPdfium.Core/Extensions/FSRectFExtension.cs#L6)

```csharp
internal static class FSRectFExtension
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `public static PdfRectangle ToPdfRectangle(this FSRectF rect)` | `public` | L13 |
| `method` | `public static FSRectF ToFSRectF(this PdfRectangle rect)` | `public` | L23 |
| `method` | `public static PdfPoint ToPdfPoint(this FSPointF point)` | `public` | L33 |
| `method` | `public static FSPointF ToFSPointF(this PdfPoint point)` | `public` | L43 |
| `method` | `public static PdfSize ToPdfSize(this FSSizeF size)` | `public` | L53 |
| `method` | `public static FSSizeF ToFSSizeF(this PdfSize size)` | `public` | L63 |

### `DotPdfium.Extensions.PdfDocumentExtension`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Extensions/PdfDocumentExtension.cs:L9`](src/DotPdfium.Core/Extensions/PdfDocumentExtension.cs#L9)

```csharp
internal static class PdfDocumentExtension
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `public static PdfFont FindFontSupportingText(             this PdfDocument document,             string text,             string preferredFontName = null         )` | `public` | L15 |
| `method` | `public static bool SupportsText(this PdfFont font, string text)` | `public` | L43 |
| `method` | `private static string NormalizeSubsetFontName(string fontName)` | `private` | L70 |
| `method` | `public static void LoadFont(             this PdfDocument document,             string fontPath,             bool isSubSet,             string words,             PdfFontTypes fontTypes = PdfFontTypes.TrueType,             bool isVerification = false         )` | `public` | L87 |

### `DotPdfium.Extensions.SfntFont`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L178`](src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L178)

```csharp
internal sealed class SfntFont
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private static readonly byte[] EmptyBytes` | `private` | L180 |
| `field` | `private readonly byte[] _raw` | `private` | L181 |
| `field` | `private readonly uint _sfntVersion` | `private` | L182 |
| `field` | `private readonly Dictionary<string, TableRecord> _tables` | `private` | L183 |
| `constructor` | `private SfntFont(byte[] raw, uint sfntVersion, Dictionary<string, TableRecord> tables)` | `private` | L185 |
| `method` | `public static SfntFont Parse(byte[] raw)` | `public` | L197 |
| `method` | `public Dictionary<int, ushort> ReadBestCmap()` | `public` | L247 |
| `method` | `public void AddCompositeClosure(HashSet<ushort> glyphIds)` | `public` | L307 |
| `method` | `public byte[] BuildSubset(             ushort[] oldGlyphIds,             Dictionary<ushort, ushort> oldToNew,             Dictionary<int, ushort> unicodeToOldGlyph         )` | `public` | L349 |
| `method` | `private Dictionary<string, byte[]> CopyTables()` | `private` | L405 |
| `method` | `private uint[] ReadLoca()` | `private` | L416 |
| `method` | `private byte[] BuildHmtx(ushort[] oldGlyphIds, out ushort numberOfHMetrics)` | `private` | L431 |
| `method` | `private static byte[] BuildLoca(List<uint> loca, bool longFormat)` | `private` | L463 |
| `method` | `private static byte[] BuildPost3()` | `private` | L476 |
| `method` | `private static byte[] PatchHead(byte[] head, bool longLoca)` | `private` | L485 |
| `method` | `private static byte[] PatchMaxp(byte[] maxp, ushort glyphCount)` | `private` | L494 |
| `method` | `private static byte[] PatchHhea(byte[] hhea, ushort hMetrics)` | `private` | L501 |
| `method` | `private static void RewriteCompositeGlyphIds(             byte[] glyph,             Dictionary<ushort, ushort> oldToNew         )` | `private` | L508 |
| `method` | `private byte[] Assemble(Dictionary<string, byte[]> tables)` | `private` | L527 |
| `method` | `private void ReadCmap4(uint off, Dictionary<int, ushort> result)` | `private` | L570 |
| `method` | `private void ReadCmap12(uint off, Dictionary<int, ushort> result)` | `private` | L614 |
| `method` | `private byte[] Slice(uint offset, uint length)` | `private` | L634 |
| `method` | `private ushort ReadU16(uint off)` | `private` | L641 |
| `method` | `private short ReadI16(uint off)` | `private` | L646 |
| `method` | `private uint ReadU32(uint off)` | `private` | L651 |
| `method` | `private static uint CompositeComponentSize(ushort flags)` | `private` | L656 |
| `method` | `private static void WriteU16(MemoryStream s, ushort v)` | `private` | L669 |
| `method` | `private static void WriteI16(MemoryStream s, short v)` | `private` | L675 |
| `method` | `private static void WriteU32(MemoryStream s, uint v)` | `private` | L680 |
| `method` | `private static void PadTo4(MemoryStream s)` | `private` | L688 |
| `method` | `private static uint Checksum(byte[] data)` | `private` | L694 |
| `method` | `private static int HighestPowerOfTwo(int value)` | `private` | L710 |
| `method` | `private static int Log2(int value)` | `private` | L718 |

### `DotPdfium.Extensions.TableRecord`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L730`](src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L730)

```csharp
internal sealed class TableRecord
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `public readonly string Tag` | `public` | L735 |
| `field` | `public readonly uint Checksum` | `public` | L739 |
| `field` | `public readonly uint Offset` | `public` | L743 |
| `field` | `public readonly uint Length` | `public` | L747 |
| `constructor` | `public TableRecord(string tag, uint checksum, uint offset, uint length)` | `public` | L756 |

### `DotPdfium.Fonts.PdfFontResolver`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Fonts/PdfFontResolver.cs:L13`](src/DotPdfium.Core/Fonts/PdfFontResolver.cs#L13)

```csharp
internal sealed class PdfFontResolver
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private readonly ReaderWriterLockSlim _lock` | `private` | L15 |
| `field` | `private readonly Dictionary<string, PdfSystemFont> _fonts` | `private` | L16 |
| `field` | `private readonly Dictionary<string, PdfSystemFont> _fontsByPath` | `private` | L20 |
| `field` | `private readonly List<PdfSystemFont> _items` | `private` | L28 |
| `field` | `private  bool _defaultWasSet` | `private` | L29 |
| `property` | `public PdfSystemFont DefaultFont` | `public` | L34 |
| `method` | `public static PdfFontResolver CreateDefault(Action<string, Exception> onError = null)` | `public` | L37 |
| `property` | `public PdfSystemFont[] Fonts` | `public` | L47 |
| `method` | `public PdfSystemFont RegisterSubstitutionFont(string fontPath, params string[] aliases)` | `public` | L76 |
| `method` | `public int RegisterDirectory(             string directory,             bool recursive = true,             Action<string, Exception> onError = null         )` | `public` | L159 |
| `method` | `public int RegisterSystemFonts(Action<string, Exception> onError = null)` | `public` | L194 |
| `method` | `public PdfSystemFont FindFont(string name, string familyName = null)` | `public` | L225 |
| `method` | `public void SetMapping(string alias, PdfSystemFont font)` | `public` | L246 |
| `method` | `public void SetDefaultFont(PdfSystemFont font)` | `public` | L267 |
| `method` | `private void SelectPreferredDefault()` | `private` | L283 |
| `method` | `private bool TryFind(string name, out PdfSystemFont font)` | `private` | L315 |
| `method` | `private void AddName(string name, PdfSystemFont font, bool overwrite)` | `private` | L327 |
| `method` | `private static string NormalizeName(string value)` | `private` | L336 |
| `method` | `private static void AddDirectory(ISet<string> directories, string path)` | `private` | L339 |
| `method` | `private static string First(Dictionary<int, string> names, int id)` | `private` | L345 |
| `method` | `private static Dictionary<int, string> ReadNames(byte[] data)` | `private` | L351 |

### `DotPdfium.Fonts.PdfSystemFont`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Fonts/PdfSystemFont.cs:L9`](src/DotPdfium.Core/Fonts/PdfSystemFont.cs#L9)

```csharp
internal sealed class PdfSystemFont
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  byte[] _data` | `private` | L11 |
| `field` | `private readonly object _dataSync` | `private` | L12 |
| `constructor` | `internal PdfSystemFont(string path, string familyName, string faceName, string styleName)` | `internal` | L14 |
| `property` | `public string FilePath` | `public` | L25 |
| `property` | `public string FamilyName` | `public` | L29 |
| `property` | `public string FaceName` | `public` | L33 |
| `property` | `public string StyleName` | `public` | L37 |
| `property` | `public PdfCharacterSetTypes CharacterSet` | `public` | L41 |
| `method` | `internal byte[] GetData()` | `internal` | L44 |
| `method` | `internal byte[] GetTable(uint tag)` | `internal` | L56 |
| `method` | `internal static ushort ReadUInt16(byte[] data, int offset)` | `internal` | L83 |
| `method` | `internal static uint ReadUInt32(byte[] data, int offset)` | `internal` | L86 |

### `DotPdfium.Fonts.PdfSystemFontInfo`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Fonts/PdfSystemFontInfo.cs:L15`](src/DotPdfium.Core/Fonts/PdfSystemFontInfo.cs#L15)

```csharp
internal sealed class PdfSystemFontInfo
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private static readonly object InstallSync` | `private` | L17 |
| `field` | `private static PdfSystemFontInfo _installedProvider` | `private` | L18 |
| `field` | `private readonly PdfFontResolver _environment` | `private` | L19 |
| `field` | `private readonly FpdfSysfontinfo _callbacks` | `private` | L20 |
| `field` | `private  IntPtr _nativeInfo` | `private` | L21 |
| `field` | `private  bool _installed` | `private` | L22 |
| `constructor` | `public PdfSystemFontInfo(PdfFontResolver environment)` | `public` | L28 |
| `property` | `public PdfFontResolver Environment` | `public` | L48 |
| `property` | `public bool IsInstalled` | `public` | L52 |
| `method` | `public void Install()` | `public` | L57 |
| `method` | `private void EnumFonts(IntPtr _, IntPtr mapper)` | `private` | L69 |
| `method` | `private IntPtr MapFont(             IntPtr _,             int weight,             int italic,             int charset,             int pitchFamily,             IntPtr face,             IntPtr exact         )` | `private` | L82 |
| `method` | `private IntPtr GetFont(IntPtr _, IntPtr face)` | `private` | L105 |
| `method` | `private static IntPtr CreateHandle(PdfSystemFont font)` | `private` | L119 |
| `method` | `private static PdfSystemFont FontFromHandle(IntPtr handle)` | `private` | L124 |
| `method` | `private UIntPtr GetFontData(             IntPtr _,             IntPtr handle,             uint table,             IntPtr buffer,             UIntPtr bufferSize         )` | `private` | L138 |
| `method` | `private UIntPtr GetFaceName(IntPtr _, IntPtr handle, IntPtr buffer, UIntPtr bufferSize)` | `private` | L163 |
| `method` | `private int GetFontCharset(IntPtr _, IntPtr handle)` | `private` | L182 |
| `method` | `private static void DeleteFont(IntPtr _, IntPtr handle)` | `private` | L188 |
| `method` | `public void Dispose()` | `public` | L204 |
| `method` | `private void ThrowIfDisposed()` | `private` | L223 |

### `DotPdfium.Forms.PdfForm`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Forms/PdfForm.cs:L14`](src/DotPdfium.Core/Forms/PdfForm.cs#L14)

```csharp
internal  class PdfForm
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private readonly PdfDocument _doc` | `private` | L16 |
| `constructor` | `internal PdfForm(PdfDocument doc)` | `internal` | L18 |
| `property` | `public int FieldCount` | `public` | L24 |
| `property` | `public IEnumerable<IPdfFormField> Fields` | `public` | L39 |
| `method` | `public IEnumerable<IPdfFormField> GetFieldsOnPage(int pageIndex)` | `public` | L55 |
| `method` | `public IPdfFormField FindField(string name)` | `public` | L82 |
| `method` | `public void ClearFocus()` | `public` | L96 |

### `DotPdfium.Forms.PdfFormField`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Forms/PdfFormField.cs:L13`](src/DotPdfium.Core/Forms/PdfFormField.cs#L13)

```csharp
internal  class PdfFormField
```

| Member Type | Declaration Signature | Visibility | Line |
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
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Internal/Net40Polyfills.cs:L105`](src/DotPdfium.Core/Internal/Net40Polyfills.cs#L105)

```csharp
internal static class ArrayShim
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `[System.Runtime.CompilerServices.MethodImpl(System.Runtime.CompilerServices.MethodImplOptions.AggressiveInlining)]         public static T[] Empty<T>()` | `public` | L111 |

### `DotPdfium.Internal.CollectionExtensions`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Internal/Net40Polyfills.cs:L68`](src/DotPdfium.Core/Internal/Net40Polyfills.cs#L68)

```csharp
internal static class CollectionExtensions
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `[System.Runtime.CompilerServices.MethodImpl(System.Runtime.CompilerServices.MethodImplOptions.AggressiveInlining)]         public static System.Collections.Generic.IReadOnlyList<T> AsReadOnlyList<T>(this System.Collections.Generic.IList<T> list)` | `public` | L75 |
| `method` | `[System.Runtime.CompilerServices.MethodImpl(System.Runtime.CompilerServices.MethodImplOptions.AggressiveInlining)]         public static System.Collections.Generic.IReadOnlyList<T> AsReadOnlyList<T>(this T[] array)` | `public` | L86 |

### `DotPdfium.Internal.IPdfiumDocumentInternal`
- **Visibility**: `internal` | **Kind**: `interface` | **Source**: [`src/DotPdfium.Core/Internal/IPdfiumInternal.cs:L63`](src/DotPdfium.Core/Internal/IPdfiumInternal.cs#L63)

```csharp
internal  interface IPdfiumDocumentInternal
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `property` | `FpdfDocumentT DocumentHandle` | `private` | L68 |
| `property` | `IntPtr FormHandlePtr` | `private` | L72 |
| `method` | `void DrawForm(IntPtr bitmapHandle, IPdfPage page, int startX, int startY, int sizeX, int sizeY, PdfRotation rotation, PdfRenderFlags flags)` | `private` | L84 |

### `DotPdfium.Internal.IPdfiumPageInternal`
- **Visibility**: `internal` | **Kind**: `interface` | **Source**: [`src/DotPdfium.Core/Internal/IPdfiumInternal.cs:L9`](src/DotPdfium.Core/Internal/IPdfiumInternal.cs#L9)

```csharp
internal  interface IPdfiumPageInternal
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `property` | `FpdfPageT PageHandle` | `private` | L14 |
| `property` | `IPdfiumDocumentInternal DocumentInternal` | `private` | L18 |
| `property` | `PdfPage AsPdfPage` | `private` | L22 |
| `method` | `void RenderToHdc(IntPtr hdc, int startX, int startY, int sizeX, int sizeY, PdfRotation rotation, PdfRenderFlags flags)` | `private` | L33 |
| `method` | `void RenderToBitmapHandle(IntPtr bitmapHandle, int startX, int startY, int sizeX, int sizeY, PdfRotation rotation, PdfRenderFlags flags)` | `private` | L44 |
| `method` | `void DrawFormToBitmapHandle(IntPtr bitmapHandle, int startX, int startY, int sizeX, int sizeY, PdfRotation rotation, PdfRenderFlags flags)` | `private` | L55 |
| `method` | `byte[] GetDecodedThumbnailData()` | `private` | L60 |

### `DotPdfium.IO.PdfDocumentIO`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/IO/PdfDocumentIO.cs:L13`](src/DotPdfium.Core/IO/PdfDocumentIO.cs#L13)

```csharp
internal  class PdfDocumentIO
```

| Member Type | Declaration Signature | Visibility | Line |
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
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Metadata/PdfDocumentMetadata.cs:L18`](src/DotPdfium.Core/Metadata/PdfDocumentMetadata.cs#L18)

```csharp
internal  class PdfDocumentMetadata
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private readonly PdfDocument _document` | `private` | L20 |
| `field` | `private static readonly Regex PdfDateRegex` | `private` | L24 |
| `constructor` | `internal PdfDocumentMetadata(PdfDocument document)` | `internal` | L29 |
| `property` | `public string Title` | `public` | L37 |
| `property` | `public string Author` | `public` | L41 |
| `property` | `public string Subject` | `public` | L45 |
| `property` | `public string Keywords` | `public` | L49 |
| `property` | `public string Creator` | `public` | L53 |
| `property` | `public string Producer` | `public` | L57 |
| `property` | `public DateTime? CreationDate` | `public` | L61 |
| `property` | `public DateTime? ModificationDate` | `public` | L65 |
| `property` | `public string FileVersion` | `public` | L69 |
| `property` | `public int FileVersionNumber` | `public` | L73 |
| `property` | `public string Language` | `public` | L77 |
| `method` | `public string GetCustom(string key)` | `public` | L83 |
| `method` | `public Information GetInformation()` | `public` | L89 |
| `method` | `public string GetMetaText(string tag)` | `public` | L113 |
| `method` | `public int GetFileVersion()` | `public` | L122 |
| `method` | `public string GetFileVersionString()` | `public` | L133 |
| `method` | `public string GetFileIdentifier(PdfFileidType idType)` | `public` | L143 |
| `method` | `public byte[] GetFileIdentifierBytes(PdfFileidType idType)` | `public` | L154 |
| `method` | `public string GetPageLabel(int pageIndex)` | `public` | L164 |
| `method` | `private DateTime? GetMetaTextAsDate(string tag)` | `private` | L173 |

### `DotPdfium.Native.AutoPinner`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Native/AutoPinner.cs:L6`](src/DotPdfium.Core/Native/AutoPinner.cs#L6)

```csharp
internal  class AutoPinner
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  GCHandle _pinnedArray` | `private` | L8 |
| `constructor` | `public AutoPinner(Object obj)` | `public` | L14 |
| `operator` | `public static implicit operator IntPtr(AutoPinner ap)` | `public` | L24 |
| `method` | `public void Dispose()` | `public` | L32 |

### `DotPdfium.Native.IHandle<T>`
- **Visibility**: `internal` | **Kind**: `interface` | **Source**: [`src/DotPdfium.Core/Native/IHandle.cs:L3`](src/DotPdfium.Core/Native/IHandle.cs#L3)

```csharp
internal  interface IHandle<T>
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `property` | `bool IsNull` | `private` | L8 |
| `method` | `T SetToNull()` | `private` | L14 |

### `DotPdfium.Native.NativeWrapper<T>`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Native/NativeWrapper.cs:L6`](src/DotPdfium.Core/Native/NativeWrapper.cs#L6)

```csharp
internal abstract class NativeWrapper<T>
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `internal  bool _disposed` | `internal` | L9 |
| `field` | `private  T _handle` | `private` | L10 |
| `property` | `internal T Handle` | `internal` | L15 |
| `property` | `internal bool HasValidHandle` | `internal` | L24 |
| `property` | `public bool IsDisposed` | `public` | L30 |
| `constructor` | `protected NativeWrapper(T handle)` | `protected` | L36 |
| `constructor` | `protected NativeWrapper()` | `protected` | L44 |
| `method` | `protected void SetHandle(T handle)` | `protected` | L50 |
| `method` | `protected virtual void Dispose(bool disposing)` | `protected` | L60 |
| `method` | `public void Close()` | `public` | L81 |
| `method` | `public void Dispose()` | `public` | L89 |

### `DotPdfium.Native.PdfLibrary`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Native/PdfLibrary.cs:L6`](src/DotPdfium.Core/Native/PdfLibrary.cs#L6)

```csharp
internal  class PdfLibrary
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private static readonly object _syncRoot` | `private` | L8 |
| `field` | `private static PdfLibrary _library` | `private` | L9 |
| `method` | `public static void EnsureLoaded()` | `public` | L14 |
| `field` | `private  bool _disposed` | `private` | L22 |
| `constructor` | `private PdfLibrary()` | `private` | L24 |
| `method` | `public void Dispose()` | `public` | L37 |
| `method` | `private void Dispose(bool disposing)` | `private` | L44 |

### `DotPdfium.Native.Constant.Constants`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Native/Constant/Constants.cs:L3`](src/DotPdfium.Core/Native/Constant/Constants.cs#L3)

```csharp
internal static class Constants
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `public const int SW_ERASE` | `public` | L9 |
| `field` | `public const int SW_SMOOTHSCROLL` | `public` | L13 |
| `field` | `public const int WS_VSCROLL` | `public` | L17 |
| `field` | `public const int WS_HSCROLL` | `public` | L21 |
| `field` | `public const int WM_MOUSEWHEEL` | `public` | L25 |
| `field` | `public const int SB_HORZ` | `public` | L29 |
| `field` | `public const int SB_VERT` | `public` | L33 |
| `field` | `public const int SW_INVALIDATE` | `public` | L37 |
| `field` | `public const int SW_SCROLLCHILDREN` | `public` | L41 |
| `field` | `public const int SB_LINEUP` | `public` | L45 |
| `field` | `public const int SB_LINELEFT` | `public` | L49 |
| `field` | `public const int SB_LINEDOWN` | `public` | L53 |
| `field` | `public const int SB_LINERIGHT` | `public` | L57 |
| `field` | `public const int SB_PAGEUP` | `public` | L61 |
| `field` | `public const int SB_PAGELEFT` | `public` | L65 |
| `field` | `public const int SB_PAGEDOWN` | `public` | L69 |
| `field` | `public const int SB_PAGERIGHT` | `public` | L73 |
| `field` | `public const int SB_THUMBPOSITION` | `public` | L77 |
| `field` | `public const int SB_THUMBTRACK` | `public` | L81 |
| `field` | `public const int SB_TOP` | `public` | L85 |
| `field` | `public const int SB_LEFT` | `public` | L89 |
| `field` | `public const int SB_BOTTOM` | `public` | L93 |
| `field` | `public const int SB_RIGHT` | `public` | L97 |
| `field` | `public const int SB_ENDSCROLL` | `public` | L101 |
| `field` | `public const int WM_HSCROLL` | `public` | L105 |
| `field` | `public const int WM_VSCROLL` | `public` | L109 |
| `field` | `public const int WM_SETCURSOR` | `public` | L113 |
| `field` | `public const int SIF_TRACKPOS` | `public` | L117 |
| `field` | `public const int SIF_RANGE` | `public` | L121 |
| `field` | `public const int SIF_POS` | `public` | L125 |
| `field` | `public const int SIF_PAGE` | `public` | L129 |
| `field` | `public const int SIF_ALL` | `public` | L133 |
| `field` | `public const int LOGPIXELSX` | `public` | L137 |
| `field` | `public const int LOGPIXELSY` | `public` | L141 |
| `field` | `public const int GM_ADVANCED` | `public` | L145 |
| `field` | `public const int MWT_LEFTMULTIPLY` | `public` | L149 |

### `DotPdfium.Native.Enums.BlendMode`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Native/Enums/BlendMode.cs:L3`](src/DotPdfium.Core/Native/Enums/BlendMode.cs#L3)

```csharp
internal  class BlendMode
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `public const string Color` | `public` | L11 |
| `field` | `public const string ColorBurn` | `public` | L15 |
| `field` | `public const string ColorDodge` | `public` | L19 |
| `field` | `public const string Darken` | `public` | L23 |
| `field` | `public const string Difference` | `public` | L27 |
| `field` | `public const string Exclusion` | `public` | L31 |
| `field` | `public const string HardLight` | `public` | L35 |
| `field` | `public const string Hue` | `public` | L39 |
| `field` | `public const string Lighten` | `public` | L43 |
| `field` | `public const string Luminosity` | `public` | L47 |
| `field` | `public const string Multiply` | `public` | L51 |
| `field` | `public const string Normal` | `public` | L55 |
| `field` | `public const string Overlay` | `public` | L59 |
| `field` | `public const string Saturation` | `public` | L63 |
| `field` | `public const string Screen` | `public` | L67 |
| `field` | `public const string SoftLight` | `public` | L71 |

### `DotPdfium.Native.Enums.FileMapAccess`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/FileMapAccess.cs:L5`](src/DotPdfium.Core/Native/Enums/FileMapAccess.cs#L5)

```csharp
internal  enum FileMapAccess
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `FileMapCopy = 0x0001` | `internal` | L11 |
| `enum-member` | `FileMapWrite = 0x0002` | `internal` | L15 |
| `enum-member` | `FileMapRead = 0x0004` | `internal` | L19 |
| `enum-member` | `FileMapAllAccess = 0x001f` | `internal` | L23 |
| `enum-member` | `FileMapExecute = 0x0020` | `internal` | L27 |

### `DotPdfium.Native.Enums.FileSystemFeature`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/FileSystemFeature.cs:L5`](src/DotPdfium.Core/Native/Enums/FileSystemFeature.cs#L5)

```csharp
internal  enum FileSystemFeature
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `None = 0U` | `internal` | L11 |
| `enum-member` | `CasePreservedNames = 2U` | `internal` | L16 |
| `enum-member` | `CaseSensitiveSearch = 1U` | `internal` | L21 |
| `enum-member` | `DaxVolume = 536870912U` | `internal` | L26 |
| `enum-member` | `FileCompression = 16U` | `internal` | L31 |
| `enum-member` | `NamedStreams = 262144U` | `internal` | L36 |
| `enum-member` | `PersistentACLS = 8U` | `internal` | L41 |
| `enum-member` | `ReadOnlyVolume = 524288U` | `internal` | L46 |
| `enum-member` | `SequentialWriteOnce = 1048576U` | `internal` | L51 |
| `enum-member` | `SupportsEncryption = 131072U` | `internal` | L56 |
| `enum-member` | `SupportsExtendedAttributes = 8388608U` | `internal` | L63 |
| `enum-member` | `SupportsHardLinks = 4194304U` | `internal` | L68 |
| `enum-member` | `SupportsObjectIDs = 65536U` | `internal` | L73 |
| `enum-member` | `SupportsOpenByFileId = 16777216U` | `internal` | L78 |
| `enum-member` | `SupportsReparsePoints = 128U` | `internal` | L83 |
| `enum-member` | `SupportsSparseFiles = 64U` | `internal` | L88 |
| `enum-member` | `SupportsTransactions = 2097152U` | `internal` | L93 |
| `enum-member` | `SupportsUsnJournal = 33554432U` | `internal` | L99 |
| `enum-member` | `UnicodeOnDisk = 4U` | `internal` | L104 |
| `enum-member` | `VolumeIsCompressed = 32768U` | `internal` | L109 |
| `enum-member` | `VolumeQuotas = 32U` | `internal` | L114 |

### `DotPdfium.Native.Enums.PdfActionTypes`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfActionTypes.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfActionTypes.cs#L3)

```csharp
internal  enum PdfActionTypes
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `UnSupported = 0` | `internal` | L9 |
| `enum-member` | `GoTo = 1` | `internal` | L15 |
| `enum-member` | `ReMoteGoTo = 2` | `internal` | L21 |
| `enum-member` | `URI = 3` | `internal` | L27 |
| `enum-member` | `Launch = 4` | `internal` | L33 |
| `enum-member` | `EmbeddedGoTo = 5` | `internal` | L39 |

### `DotPdfium.Native.Enums.PdfAnnotationKeys`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfAnnotationKeys.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfAnnotationKeys.cs#L3)

```csharp
internal  class PdfAnnotationKeys
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `public const string kAuthorKey` | `public` | L8 |
| `field` | `public const string kType` | `public` | L15 |
| `field` | `public const string kSubtype` | `public` | L19 |
| `field` | `public const string kRect` | `public` | L23 |
| `field` | `public const string kContents` | `public` | L27 |
| `field` | `public const string kP` | `public` | L31 |
| `field` | `public const string kNM` | `public` | L35 |
| `field` | `public const string kM` | `public` | L39 |
| `field` | `public const string kF` | `public` | L43 |
| `field` | `public const string kAP` | `public` | L47 |
| `field` | `public const string kAS` | `public` | L51 |
| `field` | `public const string kBorder` | `public` | L55 |
| `field` | `public const string kC` | `public` | L59 |
| `field` | `public const string kStructParent` | `public` | L63 |
| `field` | `public const string kOC` | `public` | L67 |
| `field` | `public const string kVertices` | `public` | L73 |
| `field` | `public const string kInkList` | `public` | L79 |
| `field` | `public const string kL` | `public` | L85 |

### `DotPdfium.Native.Enums.PdfAnnotColorType`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfAnnotColorType.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfAnnotColorType.cs#L3)

```csharp
internal  enum PdfAnnotColorType
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `Color = 0` | `internal` | L8 |
| `enum-member` | `InteriorColor = 1` | `internal` | L12 |

### `DotPdfium.Native.Enums.PdfAnnotSubtypes`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfAnnotSubtypes.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfAnnotSubtypes.cs#L3)

```csharp
internal  enum PdfAnnotSubtypes
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `UnKnown = 0` | `internal` | L9 |
| `enum-member` | `Text = 1` | `internal` | L15 |
| `enum-member` | `Link = 2` | `internal` | L21 |
| `enum-member` | `FreeText = 3` | `internal` | L27 |
| `enum-member` | `Line = 4` | `internal` | L33 |
| `enum-member` | `Square = 5` | `internal` | L39 |
| `enum-member` | `Circle = 6` | `internal` | L45 |
| `enum-member` | `Polygon = 7` | `internal` | L51 |
| `enum-member` | `Plyline = 8` | `internal` | L57 |
| `enum-member` | `Highlight = 9` | `internal` | L63 |
| `enum-member` | `Underline = 10` | `internal` | L69 |
| `enum-member` | `Squiggle = 11` | `internal` | L75 |
| `enum-member` | `Strikeout = 12` | `internal` | L81 |
| `enum-member` | `Stamp = 13` | `internal` | L87 |
| `enum-member` | `Caret = 14` | `internal` | L93 |
| `enum-member` | `Ink = 15` | `internal` | L99 |
| `enum-member` | `Popup = 16` | `internal` | L105 |
| `enum-member` | `FileAttachment = 17` | `internal` | L111 |
| `enum-member` | `Sound = 18` | `internal` | L117 |
| `enum-member` | `Movie = 19` | `internal` | L123 |
| `enum-member` | `Widget = 20` | `internal` | L129 |
| `enum-member` | `SCREEN = 21` | `internal` | L135 |
| `enum-member` | `PrinterMark = 22` | `internal` | L141 |
| `enum-member` | `TrapNet = 23` | `internal` | L147 |
| `enum-member` | `Watermark = 24` | `internal` | L153 |
| `enum-member` | `Threed = 25` | `internal` | L157 |
| `enum-member` | `RichMedia = 26` | `internal` | L163 |
| `enum-member` | `XFAwidget = 27` | `internal` | L167 |
| `enum-member` | `Redact = 28` | `internal` | L171 |

### `DotPdfium.Native.Enums.PdfAppearanceStreamModes`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfAppearanceStreamModes.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfAppearanceStreamModes.cs#L3)

```csharp
internal  enum PdfAppearanceStreamModes
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `Normal = 0` | `internal` | L9 |
| `enum-member` | `Rollover = 1` | `internal` | L14 |
| `enum-member` | `Down = 2` | `internal` | L19 |

### `DotPdfium.Native.Enums.PdfBitmapFormats`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfBitmapFormats.cs:L5`](src/DotPdfium.Core/Native/Enums/PdfBitmapFormats.cs#L5)

```csharp
internal  enum PdfBitmapFormats
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `Unknown = 0` | `internal` | L12 |
| `enum-member` | `Gray = 1` | `internal` | L18 |
| `enum-member` | `BGR = 2` | `internal` | L24 |
| `enum-member` | `BGRx = 3` | `internal` | L30 |
| `enum-member` | `BGRA = 4` | `internal` | L36 |
| `enum-member` | `BGRA_Premul = 5` | `internal` | L42 |

### `DotPdfium.Native.Enums.PdfCharacterSetTypes`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfCharacterSetTypes.cs:L6`](src/DotPdfium.Core/Native/Enums/PdfCharacterSetTypes.cs#L6)

```csharp
internal  enum PdfCharacterSetTypes
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `Ansi = 0` | `internal` | L11 |
| `enum-member` | `Default = 1` | `internal` | L16 |
| `enum-member` | `Symbol = 2` | `internal` | L21 |
| `enum-member` | `Shiftjis = 128` | `internal` | L26 |
| `enum-member` | `Hangeul = 129` | `internal` | L31 |
| `enum-member` | `GB2312 = 134` | `internal` | L36 |
| `enum-member` | `ChineseBig5 = 136` | `internal` | L41 |
| `enum-member` | `Greek = 161` | `internal` | L45 |
| `enum-member` | `Vietnamese = 163` | `internal` | L49 |
| `enum-member` | `Hebrew = 177` | `internal` | L53 |
| `enum-member` | `Arabic = 178` | `internal` | L57 |
| `enum-member` | `Cyrillic = 204` | `internal` | L61 |
| `enum-member` | `Thai = 222` | `internal` | L65 |
| `enum-member` | `Easterneuropean = 238` | `internal` | L69 |

### `DotPdfium.Native.Enums.PdfCursorTypes`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfCursorTypes.cs:L6`](src/DotPdfium.Core/Native/Enums/PdfCursorTypes.cs#L6)

```csharp
internal  enum PdfCursorTypes
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `Arrow = 0` | `internal` | L11 |
| `enum-member` | `NESW = 1` | `internal` | L16 |
| `enum-member` | `NWSE = 2` | `internal` | L21 |
| `enum-member` | `VBeam = 3` | `internal` | L26 |
| `enum-member` | `HBeam = 4` | `internal` | L31 |
| `enum-member` | `Hand = 5` | `internal` | L36 |

### `DotPdfium.Native.Enums.PdfData`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfData.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfData.cs#L3)

```csharp
internal  enum PdfData
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `Error = -1` | `internal` | L8 |
| `enum-member` | `NotAvail = 0` | `internal` | L12 |
| `enum-member` | `Avail = 1` | `internal` | L16 |

### `DotPdfium.Native.Enums.PdfDestView`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfDestView.cs:L4`](src/DotPdfium.Core/Native/Enums/PdfDestView.cs#L4)

```csharp
internal  enum PdfDestView
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `UnknownMode = 0` | `internal` | L9 |
| `enum-member` | `XYZ = 1` | `internal` | L13 |
| `enum-member` | `FIT = 2` | `internal` | L17 |
| `enum-member` | `FITH = 3` | `internal` | L21 |
| `enum-member` | `FITV = 4` | `internal` | L25 |
| `enum-member` | `FITR = 5` | `internal` | L29 |
| `enum-member` | `FITB = 6` | `internal` | L33 |
| `enum-member` | `FITBH = 7` | `internal` | L37 |
| `enum-member` | `FITBV = 8` | `internal` | L41 |

### `DotPdfium.Native.Enums.PdfDocAction`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfDocAction.cs:L9`](src/DotPdfium.Core/Native/Enums/PdfDocAction.cs#L9)

```csharp
internal  enum PdfDocAction
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `WC = 0x10` | `internal` | L14 |
| `enum-member` | `WS = 0x11` | `internal` | L18 |
| `enum-member` | `DS = 0x12` | `internal` | L22 |
| `enum-member` | `WP = 0x13` | `internal` | L26 |
| `enum-member` | `DP = 0x14` | `internal` | L30 |

### `DotPdfium.Native.Enums.PdfDuplexType`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfDuplexType.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfDuplexType.cs#L3)

```csharp
internal  enum PdfDuplexType
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `DuplexUndefined = 0` | `internal` | L8 |
| `enum-member` | `Simplex = 1` | `internal` | L12 |
| `enum-member` | `DuplexFlipShortEdge = 2` | `internal` | L16 |
| `enum-member` | `DuplexFlipLongEdge = 3` | `internal` | L20 |

### `DotPdfium.Native.Enums.PdfError`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfError.cs:L5`](src/DotPdfium.Core/Native/Enums/PdfError.cs#L5)

```csharp
internal  enum PdfError
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `Success = 0` | `internal` | L10 |
| `enum-member` | `Unknown = 1` | `internal` | L16 |
| `enum-member` | `File = 2` | `internal` | L22 |
| `enum-member` | `Format = 3` | `internal` | L28 |
| `enum-member` | `Password = 4` | `internal` | L34 |
| `enum-member` | `Security = 5` | `internal` | L40 |
| `enum-member` | `Page = 6` | `internal` | L46 |
| `enum-member` | `XFALoad = 7` | `internal` | L52 |
| `enum-member` | `XFALayout = 8` | `internal` | L58 |

### `DotPdfium.Native.Enums.PdfFillMode`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfFillMode.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfFillMode.cs#L3)

```csharp
internal  enum PdfFillMode
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `None = 0` | `internal` | L8 |
| `enum-member` | `Alternate = 1` | `internal` | L12 |
| `enum-member` | `Winding = 2` | `internal` | L16 |

### `DotPdfium.Native.Enums.PdfFlattenFlags`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfFlattenFlags.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfFlattenFlags.cs#L3)

```csharp
internal  enum PdfFlattenFlags
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `NormalDisplay = 0` | `internal` | L8 |
| `enum-member` | `FlatPrint = 1` | `internal` | L13 |

### `DotPdfium.Native.Enums.PdfFontBackendType`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfFontBackendType.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfFontBackendType.cs#L3)

```csharp
internal  enum PdfFontBackendType
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `FreeType = 0` | `internal` | L9 |
| `enum-member` | `Fontations = 1` | `internal` | L15 |

### `DotPdfium.Native.Enums.PdfFontTypes`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfFontTypes.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfFontTypes.cs#L3)

```csharp
internal  enum PdfFontTypes
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `Type1 = 1` | `internal` | L8 |
| `enum-member` | `TrueType = 2` | `internal` | L12 |

### `DotPdfium.Native.Enums.PdfForm`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfForm.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfForm.cs#L3)

```csharp
internal  enum PdfForm
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `Error = -1` | `internal` | L8 |
| `enum-member` | `NoTavail = 0` | `internal` | L12 |
| `enum-member` | `Avail = 1` | `internal` | L16 |
| `enum-member` | `NoTexist = 2` | `internal` | L20 |

### `DotPdfium.Native.Enums.PdfFormField`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfFormField.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfFormField.cs#L3)

```csharp
internal  enum PdfFormField
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `Unknown = 0` | `internal` | L11 |
| `enum-member` | `PushButton = 1` | `internal` | L15 |
| `enum-member` | `CheckBox = 2` | `internal` | L19 |
| `enum-member` | `RadioButton = 3` | `internal` | L23 |
| `enum-member` | `ComboBox = 4` | `internal` | L27 |
| `enum-member` | `ListBox = 5` | `internal` | L31 |
| `enum-member` | `TextField = 6` | `internal` | L35 |
| `enum-member` | `SignaTure = 7` | `internal` | L39 |
| `enum-member` | `XFA = 8` | `internal` | L44 |
| `enum-member` | `XFA_CheckBox = 9` | `internal` | L48 |
| `enum-member` | `XFA_ComboBox = 10` | `internal` | L52 |
| `enum-member` | `XFA_ImageField = 11` | `internal` | L56 |
| `enum-member` | `XFA_ListBox = 12` | `internal` | L60 |
| `enum-member` | `XFA_PushButton = 13` | `internal` | L64 |
| `enum-member` | `XFA_SignaTure = 14` | `internal` | L68 |
| `enum-member` | `XFA_TextField = 15` | `internal` | L72 |

### `DotPdfium.Native.Enums.PdfFormflags`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfFormflags.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfFormflags.cs#L3)

```csharp
internal  enum PdfFormflags
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `None = 0` | `internal` | L10 |
| `enum-member` | `ReadOnly = 1 << 0` | `internal` | L14 |
| `enum-member` | `ReQuired = 1 << 1` | `internal` | L18 |
| `enum-member` | `NoExport = 1 << 2` | `internal` | L22 |
| `enum-member` | `TextMultiline = 1 << 12` | `internal` | L29 |
| `enum-member` | `TextPassword = 1 << 13` | `internal` | L33 |
| `enum-member` | `ChoiceCombo = 1 << 17` | `internal` | L40 |
| `enum-member` | `ChoiceEdit = 1 << 18` | `internal` | L44 |
| `enum-member` | `ChoiceMulitSelect = 1 << 21` | `internal` | L48 |

### `DotPdfium.Native.Enums.PdfFwlEventFlags`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfFwlEventFlags.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfFwlEventFlags.cs#L3)

```csharp
internal  enum PdfFwlEventFlags
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `ShiftKey = 1 << 0` | `internal` | L8 |
| `enum-member` | `ControlKey = 1 << 1` | `internal` | L12 |
| `enum-member` | `AltKey = 1 << 2` | `internal` | L16 |
| `enum-member` | `MetaKey = 1 << 3` | `internal` | L20 |
| `enum-member` | `KeyPad = 1 << 4` | `internal` | L24 |
| `enum-member` | `AutoRepeat = 1 << 5` | `internal` | L28 |
| `enum-member` | `LeftButtonDown = 1 << 6` | `internal` | L32 |
| `enum-member` | `MiddleButtonDown = 1 << 7` | `internal` | L36 |
| `enum-member` | `RightButtonDown = 1 << 8` | `internal` | L40 |

### `DotPdfium.Native.Enums.PdfFwlVkeyCodes`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfFwlVkeyCodes.cs:L6`](src/DotPdfium.Core/Native/Enums/PdfFwlVkeyCodes.cs#L6)

```csharp
internal  enum PdfFwlVkeyCodes
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `Vkey_Back = 0x08` | `internal` | L11 |
| `enum-member` | `Vkey_Tab = 0x09` | `internal` | L15 |
| `enum-member` | `Vkey_NewLine = 0x0A` | `internal` | L19 |
| `enum-member` | `Vkey_Clear = 0x0C` | `internal` | L23 |
| `enum-member` | `Vkey_Return = 0x0D` | `internal` | L27 |
| `enum-member` | `Vkey_Shift = 0x10` | `internal` | L31 |
| `enum-member` | `Vkey_Control = 0x11` | `internal` | L35 |
| `enum-member` | `Vkey_Menu = 0x12` | `internal` | L39 |
| `enum-member` | `Vkey_Pause = 0x13` | `internal` | L43 |
| `enum-member` | `Vkey_Capital = 0x14` | `internal` | L47 |
| `enum-member` | `Vkey_Kana = 0x15` | `internal` | L51 |
| `enum-member` | `Vkey_Hangul = 0x15` | `internal` | L55 |
| `enum-member` | `Vkey_Junja = 0x17` | `internal` | L59 |
| `enum-member` | `Vkey_Final = 0x18` | `internal` | L63 |
| `enum-member` | `Vkey_Hanja = 0x19` | `internal` | L67 |
| `enum-member` | `Vkey_Kanji = 0x19` | `internal` | L71 |
| `enum-member` | `Vkey_Escape = 0x1B` | `internal` | L75 |
| `enum-member` | `Vkey_Convert = 0x1C` | `internal` | L79 |
| `enum-member` | `Vkey_NonConvert = 0x1D` | `internal` | L83 |
| `enum-member` | `Vkey_Accept = 0x1E` | `internal` | L87 |
| `enum-member` | `Vkey_ModeChange = 0x1F` | `internal` | L91 |
| `enum-member` | `Vkey_Space = 0x20` | `internal` | L95 |
| `enum-member` | `Vkey_Prior = 0x21` | `internal` | L99 |
| `enum-member` | `Vkey_Next = 0x22` | `internal` | L103 |
| `enum-member` | `Vkey_End = 0x23` | `internal` | L107 |
| `enum-member` | `Vkey_Home = 0x24` | `internal` | L111 |
| `enum-member` | `Vkey_Left = 0x25` | `internal` | L115 |
| `enum-member` | `Vkey_Up = 0x26` | `internal` | L119 |
| `enum-member` | `Vkey_Right = 0x27` | `internal` | L123 |
| `enum-member` | `Vkey_Down = 0x28` | `internal` | L127 |
| `enum-member` | `Vkey_Select = 0x29` | `internal` | L131 |
| `enum-member` | `Vkey_Print = 0x2A` | `internal` | L135 |
| `enum-member` | `Vkey_Execute = 0x2B` | `internal` | L139 |
| `enum-member` | `Vkey_Snapshot = 0x2C` | `internal` | L143 |
| `enum-member` | `Vkey_Insert = 0x2D` | `internal` | L147 |
| `enum-member` | `Vkey_Delete = 0x2E` | `internal` | L151 |
| `enum-member` | `Vkey_Help = 0x2F` | `internal` | L155 |
| `enum-member` | `Vkey_0 = 0x30` | `internal` | L159 |
| `enum-member` | `Vkey_1 = 0x31` | `internal` | L163 |
| `enum-member` | `Vkey_2 = 0x32` | `internal` | L167 |
| `enum-member` | `Vkey_3 = 0x33` | `internal` | L171 |
| `enum-member` | `Vkey_4 = 0x34` | `internal` | L175 |
| `enum-member` | `Vkey_5 = 0x35` | `internal` | L179 |
| `enum-member` | `Vkey_6 = 0x36` | `internal` | L183 |
| `enum-member` | `Vkey_7 = 0x37` | `internal` | L187 |
| `enum-member` | `Vkey_8 = 0x38` | `internal` | L191 |
| `enum-member` | `Vkey_9 = 0x39` | `internal` | L195 |
| `enum-member` | `Vkey_A = 0x41` | `internal` | L199 |
| `enum-member` | `Vkey_B = 0x42` | `internal` | L203 |
| `enum-member` | `Vkey_C = 0x43` | `internal` | L207 |
| `enum-member` | `Vkey_D = 0x44` | `internal` | L211 |
| `enum-member` | `Vkey_E = 0x45` | `internal` | L215 |
| `enum-member` | `Vkey_F = 0x46` | `internal` | L219 |
| `enum-member` | `Vkey_G = 0x47` | `internal` | L223 |
| `enum-member` | `Vkey_H = 0x48` | `internal` | L227 |
| `enum-member` | `Vkey_I = 0x49` | `internal` | L231 |
| `enum-member` | `Vkey_J = 0x4A` | `internal` | L235 |
| `enum-member` | `Vkey_K = 0x4B` | `internal` | L239 |
| `enum-member` | `Vkey_L = 0x4C` | `internal` | L243 |
| `enum-member` | `Vkey_M = 0x4D` | `internal` | L247 |
| `enum-member` | `Vkey_N = 0x4E` | `internal` | L251 |
| `enum-member` | `Vkey_O = 0x4F` | `internal` | L255 |
| `enum-member` | `Vkey_P = 0x50` | `internal` | L259 |
| `enum-member` | `Vkey_Q = 0x51` | `internal` | L263 |
| `enum-member` | `Vkey_R = 0x52` | `internal` | L267 |
| `enum-member` | `Vkey_S = 0x53` | `internal` | L271 |
| `enum-member` | `Vkey_T = 0x54` | `internal` | L275 |
| `enum-member` | `Vkey_U = 0x55` | `internal` | L279 |
| `enum-member` | `Vkey_V = 0x56` | `internal` | L283 |
| `enum-member` | `Vkey_W = 0x57` | `internal` | L287 |
| `enum-member` | `Vkey_X = 0x58` | `internal` | L291 |
| `enum-member` | `Vkey_Y = 0x59` | `internal` | L295 |
| `enum-member` | `Vkey_Z = 0x5A` | `internal` | L299 |
| `enum-member` | `Vkey_LWin = 0x5B` | `internal` | L303 |
| `enum-member` | `Vkey_Command = 0x5B` | `internal` | L307 |
| `enum-member` | `Vkey_RWin = 0x5C` | `internal` | L311 |
| `enum-member` | `Vkey_Apps = 0x5D` | `internal` | L315 |
| `enum-member` | `Vkey_Sleep = 0x5F` | `internal` | L319 |
| `enum-member` | `Vkey_NumPad0 = 0x60` | `internal` | L323 |
| `enum-member` | `Vkey_NumPad1 = 0x61` | `internal` | L327 |
| `enum-member` | `Vkey_NumPad2 = 0x62` | `internal` | L331 |
| `enum-member` | `Vkey_NumPad3 = 0x63` | `internal` | L335 |
| `enum-member` | `Vkey_NumPad4 = 0x64` | `internal` | L339 |
| `enum-member` | `Vkey_NumPad5 = 0x65` | `internal` | L343 |
| `enum-member` | `Vkey_NumPad6 = 0x66` | `internal` | L347 |
| `enum-member` | `Vkey_NumPad7 = 0x67` | `internal` | L351 |
| `enum-member` | `Vkey_NumPad8 = 0x68` | `internal` | L355 |
| `enum-member` | `Vkey_NumPad9 = 0x69` | `internal` | L359 |
| `enum-member` | `Vkey_Multiply = 0x6A` | `internal` | L363 |
| `enum-member` | `Vkey_Add = 0x6B` | `internal` | L367 |
| `enum-member` | `Vkey_Separator = 0x6C` | `internal` | L371 |
| `enum-member` | `Vkey_Subtract = 0x6D` | `internal` | L375 |
| `enum-member` | `Vkey_Decimal = 0x6E` | `internal` | L379 |
| `enum-member` | `Vkey_Divide = 0x6F` | `internal` | L383 |
| `enum-member` | `Vkey_F1 = 0x70` | `internal` | L387 |
| `enum-member` | `Vkey_F2 = 0x71` | `internal` | L391 |
| `enum-member` | `Vkey_F3 = 0x72` | `internal` | L395 |
| `enum-member` | `Vkey_F4 = 0x73` | `internal` | L399 |
| `enum-member` | `Vkey_F5 = 0x74` | `internal` | L403 |
| `enum-member` | `Vkey_F6 = 0x75` | `internal` | L407 |
| `enum-member` | `Vkey_F7 = 0x76` | `internal` | L411 |
| `enum-member` | `Vkey_F8 = 0x77` | `internal` | L415 |
| `enum-member` | `Vkey_F9 = 0x78` | `internal` | L419 |
| `enum-member` | `Vkey_F10 = 0x79` | `internal` | L423 |
| `enum-member` | `Vkey_F11 = 0x7A` | `internal` | L427 |
| `enum-member` | `Vkey_F12 = 0x7B` | `internal` | L431 |
| `enum-member` | `Vkey_F13 = 0x7C` | `internal` | L435 |
| `enum-member` | `Vkey_F14 = 0x7D` | `internal` | L439 |
| `enum-member` | `Vkey_F15 = 0x7E` | `internal` | L443 |
| `enum-member` | `Vkey_F16 = 0x7F` | `internal` | L447 |
| `enum-member` | `Vkey_F17 = 0x80` | `internal` | L451 |
| `enum-member` | `Vkey_F18 = 0x81` | `internal` | L455 |
| `enum-member` | `Vkey_F19 = 0x82` | `internal` | L459 |
| `enum-member` | `Vkey_F20 = 0x83` | `internal` | L463 |
| `enum-member` | `Vkey_F21 = 0x84` | `internal` | L467 |
| `enum-member` | `Vkey_F22 = 0x85` | `internal` | L471 |
| `enum-member` | `Vkey_F23 = 0x86` | `internal` | L475 |
| `enum-member` | `Vkey_F24 = 0x87` | `internal` | L479 |
| `enum-member` | `Vkey_NunLock = 0x90` | `internal` | L483 |
| `enum-member` | `Vkey_Scroll = 0x91` | `internal` | L487 |
| `enum-member` | `Vkey_LShift = 0xA0` | `internal` | L491 |
| `enum-member` | `Vkey_RShift = 0xA1` | `internal` | L495 |
| `enum-member` | `Vkey_LControl = 0xA2` | `internal` | L499 |
| `enum-member` | `Vkey_RControl = 0xA3` | `internal` | L503 |
| `enum-member` | `Vkey_LMenu = 0xA4` | `internal` | L507 |
| `enum-member` | `Vkey_RMenu = 0xA5` | `internal` | L511 |
| `enum-member` | `Vkey_BROWSER_Back = 0xA6` | `internal` | L515 |
| `enum-member` | `Vkey_BROWSER_Forward = 0xA7` | `internal` | L519 |
| `enum-member` | `Vkey_BROWSER_Refresh = 0xA8` | `internal` | L523 |
| `enum-member` | `Vkey_BROWSER_Stop = 0xA9` | `internal` | L527 |
| `enum-member` | `Vkey_BROWSER_Search = 0xAA` | `internal` | L531 |
| `enum-member` | `Vkey_BROWSER_Favorites = 0xAB` | `internal` | L535 |
| `enum-member` | `Vkey_BROWSER_Home = 0xAC` | `internal` | L539 |
| `enum-member` | `Vkey_VOLUME_Mute = 0xAD` | `internal` | L543 |
| `enum-member` | `Vkey_VOLUME_Down = 0xAE` | `internal` | L547 |
| `enum-member` | `Vkey_VOLUME_Up = 0xAF` | `internal` | L551 |
| `enum-member` | `Vkey_MEDIA_NEXT_Track = 0xB0` | `internal` | L555 |
| `enum-member` | `Vkey_MEDIA_PREV_Track = 0xB1` | `internal` | L559 |
| `enum-member` | `Vkey_MEDIA_Stop = 0xB2` | `internal` | L563 |
| `enum-member` | `Vkey_MEDIA_PLAY_Pause = 0xB3` | `internal` | L567 |
| `enum-member` | `Vkey_MEDIA_LAUNCH_Mail = 0xB4` | `internal` | L571 |
| `enum-member` | `Vkey_MEDIA_LAUNCH_MEDIA_Select = 0xB5` | `internal` | L575 |
| `enum-member` | `Vkey_MEDIA_LAUNCH_APP1 = 0xB6` | `internal` | L579 |
| `enum-member` | `Vkey_MEDIA_LAUNCH_APP2 = 0xB7` | `internal` | L583 |
| `enum-member` | `Vkey_OEM_1 = 0xBA` | `internal` | L587 |
| `enum-member` | `Vkey_OEM_Plus = 0xBB` | `internal` | L591 |
| `enum-member` | `Vkey_OEM_Comma = 0xBC` | `internal` | L595 |
| `enum-member` | `Vkey_OEM_Minus = 0xBD` | `internal` | L599 |
| `enum-member` | `Vkey_OEM_Period = 0xBE` | `internal` | L603 |
| `enum-member` | `Vkey_OEM_2 = 0xBF` | `internal` | L607 |
| `enum-member` | `Vkey_OEM_3 = 0xC0` | `internal` | L611 |
| `enum-member` | `Vkey_OEM_4 = 0xDB` | `internal` | L615 |
| `enum-member` | `Vkey_OEM_5 = 0xDC` | `internal` | L619 |
| `enum-member` | `Vkey_OEM_6 = 0xDD` | `internal` | L623 |
| `enum-member` | `Vkey_OEM_7 = 0xDE` | `internal` | L627 |
| `enum-member` | `Vkey_OEM_8 = 0xDF` | `internal` | L631 |
| `enum-member` | `Vkey_OEM_102 = 0xE2` | `internal` | L635 |
| `enum-member` | `Vkey_ProcessKey = 0xE5` | `internal` | L639 |
| `enum-member` | `Vkey_Packet = 0xE7` | `internal` | L643 |
| `enum-member` | `Vkey_Attn = 0xF6` | `internal` | L647 |
| `enum-member` | `Vkey_Crsel = 0xF7` | `internal` | L651 |
| `enum-member` | `Vkey_Exsel = 0xF8` | `internal` | L655 |
| `enum-member` | `Vkey_Ereof = 0xF9` | `internal` | L659 |
| `enum-member` | `Vkey_Play = 0xFA` | `internal` | L663 |
| `enum-member` | `Vkey_Zoom = 0xFB` | `internal` | L667 |
| `enum-member` | `Vkey_NoName = 0xFC` | `internal` | L671 |
| `enum-member` | `Vkey_PA1 = 0xFD` | `internal` | L675 |
| `enum-member` | `Vkey_OEM_Clear = 0xFE` | `internal` | L679 |
| `enum-member` | `Vkey_Unknown = 0` | `internal` | L683 |

### `DotPdfium.Native.Enums.PdfFxfontFlags`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfFxfontFlags.cs:L5`](src/DotPdfium.Core/Native/Enums/PdfFxfontFlags.cs#L5)

```csharp
internal  enum PdfFxfontFlags
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `None = -1` | `internal` | L11 |
| `enum-member` | `FF_FixedPitch = 1 << 0` | `internal` | L17 |
| `enum-member` | `FF_Roman = 1 << 4` | `internal` | L21 |
| `enum-member` | `FF_Script = 4 << 4` | `internal` | L25 |
| `enum-member` | `FW_Normal = 400` | `internal` | L31 |
| `enum-member` | `FW_Bold = 700` | `internal` | L35 |
| `enum-member` | `FW_Bold_Bold = 900` | `internal` | L39 |
| `enum-member` | `Normal = 0` | `internal` | L45 |
| `enum-member` | `Fixed_Pitch = 1 << 0` | `internal` | L49 |
| `enum-member` | `Serif = 1 << 1` | `internal` | L53 |
| `enum-member` | `Symbolic = 1 << 2` | `internal` | L57 |
| `enum-member` | `Script = 1 << 3` | `internal` | L61 |
| `enum-member` | `NonSymbolic = 1 << 5` | `internal` | L65 |
| `enum-member` | `Italic = 1 << 6` | `internal` | L69 |
| `enum-member` | `AllCap = 1 << 16` | `internal` | L73 |
| `enum-member` | `SmallCap = 1 << 17` | `internal` | L77 |
| `enum-member` | `Force_Bold = 1 << 18` | `internal` | L81 |
| `enum-member` | `UseExternAttr = 0x80000` | `internal` | L87 |

### `DotPdfium.Native.Enums.PdfLine`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfLine.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfLine.cs#L3)

```csharp
internal  enum PdfLine
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `Linearization_UnKnown = -1` | `internal` | L8 |
| `enum-member` | `Not_Linearized = 0` | `internal` | L12 |
| `enum-member` | `Linearized = 1` | `internal` | L16 |

### `DotPdfium.Native.Enums.PdfLineCap`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfLineCap.cs:L8`](src/DotPdfium.Core/Native/Enums/PdfLineCap.cs#L8)

```csharp
internal  enum PdfLineCap
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `Butt = 0` | `internal` | L13 |
| `enum-member` | `Round = 1` | `internal` | L18 |
| `enum-member` | `Square = 2` | `internal` | L23 |

### `DotPdfium.Native.Enums.PdfLineJoin`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfLineJoin.cs:L10`](src/DotPdfium.Core/Native/Enums/PdfLineJoin.cs#L10)

```csharp
internal  enum PdfLineJoin
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `Miter = 0` | `internal` | L15 |
| `enum-member` | `Round = 1` | `internal` | L20 |
| `enum-member` | `Bevel = 2` | `internal` | L25 |

### `DotPdfium.Native.Enums.PdfObjectTypes`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfObjectTypes.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfObjectTypes.cs#L3)

```csharp
internal  enum PdfObjectTypes
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `UnKnown = 0` | `internal` | L9 |
| `enum-member` | `Boolean = 1` | `internal` | L13 |
| `enum-member` | `Number = 2` | `internal` | L17 |
| `enum-member` | `String = 3` | `internal` | L21 |
| `enum-member` | `Name = 4` | `internal` | L25 |
| `enum-member` | `Array = 5` | `internal` | L29 |
| `enum-member` | `Dictionary = 6` | `internal` | L33 |
| `enum-member` | `Stream = 7` | `internal` | L37 |
| `enum-member` | `NullObj = 8` | `internal` | L41 |
| `enum-member` | `Reference = 9` | `internal` | L45 |

### `DotPdfium.Native.Enums.PdfPageAction`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfPageAction.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfPageAction.cs#L3)

```csharp
internal  enum PdfPageAction
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `Open = 0` | `internal` | L8 |
| `enum-member` | `Close = 1` | `internal` | L13 |

### `DotPdfium.Native.Enums.PdfPageObjectOwnership`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfPageObjectOwnership.cs:L6`](src/DotPdfium.Core/Native/Enums/PdfPageObjectOwnership.cs#L6)

```csharp
internal  enum PdfPageObjectOwnership
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `OwnedByManaged = 0` | `internal` | L11 |
| `enum-member` | `BorrowedFromNative = 1` | `internal` | L17 |
| `enum-member` | `TransferredToNative = 2` | `internal` | L23 |
| `enum-member` | `Released = 3` | `internal` | L29 |

### `DotPdfium.Native.Enums.PdfPageObjType`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfPageObjType.cs:L4`](src/DotPdfium.Core/Native/Enums/PdfPageObjType.cs#L4)

```csharp
internal  enum PdfPageObjType
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `UnKnown = 0` | `internal` | L9 |
| `enum-member` | `Text = 1` | `internal` | L13 |
| `enum-member` | `Path = 2` | `internal` | L17 |
| `enum-member` | `Image = 3` | `internal` | L21 |
| `enum-member` | `Shading = 4` | `internal` | L25 |
| `enum-member` | `Form = 5` | `internal` | L29 |

### `DotPdfium.Native.Enums.PdfPitchFamilyFlags`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfPitchFamilyFlags.cs:L8`](src/DotPdfium.Core/Native/Enums/PdfPitchFamilyFlags.cs#L8)

```csharp
internal  enum PdfPitchFamilyFlags
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `FixedPitch = 1` | `internal` | L14 |
| `enum-member` | `Roman = 16` | `internal` | L19 |
| `enum-member` | `Script = 64` | `internal` | L24 |

### `DotPdfium.Native.Enums.PdfSandboxPolicies`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfSandboxPolicies.cs:L6`](src/DotPdfium.Core/Native/Enums/PdfSandboxPolicies.cs#L6)

```csharp
internal  enum PdfSandboxPolicies
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `MachineTime_Access = 0` | `internal` | L11 |

### `DotPdfium.Native.Enums.PdfSearchFlags`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfSearchFlags.cs:L5`](src/DotPdfium.Core/Native/Enums/PdfSearchFlags.cs#L5)

```csharp
internal  enum PdfSearchFlags
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `MatchCase = 1` | `internal` | L11 |
| `enum-member` | `MatchWholeWord = 2` | `internal` | L15 |

### `DotPdfium.Native.Enums.PdfSystemTime`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfSystemTime.cs:L8`](src/DotPdfium.Core/Native/Enums/PdfSystemTime.cs#L8)

```csharp
internal  struct PdfSystemTime
```

| Member Type | Declaration Signature | Visibility | Line |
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
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfTextDirection.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfTextDirection.cs#L3)

```csharp
internal  enum PdfTextDirection
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `Unknown = 0` | `internal` | L9 |
| `enum-member` | `Auto = 1` | `internal` | L15 |
| `enum-member` | `Ltr = 2` | `internal` | L21 |
| `enum-member` | `Rtl = 3` | `internal` | L27 |

### `DotPdfium.Native.Enums.PdfTextRenderMode`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfTextRenderMode.cs:L3`](src/DotPdfium.Core/Native/Enums/PdfTextRenderMode.cs#L3)

```csharp
internal  enum PdfTextRenderMode
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `UnKnown = -1` | `internal` | L8 |
| `enum-member` | `Fill = 0` | `internal` | L12 |
| `enum-member` | `Stroke = 1` | `internal` | L16 |
| `enum-member` | `Fill_Stroke = 2` | `internal` | L20 |
| `enum-member` | `Invisible = 3` | `internal` | L24 |
| `enum-member` | `Fill_Clip = 4` | `internal` | L28 |
| `enum-member` | `Stroke_Clip = 5` | `internal` | L32 |
| `enum-member` | `Fill_Stroke_Clip = 6` | `internal` | L36 |
| `enum-member` | `Clip = 7` | `internal` | L40 |
| `enum-member` | `Last = 7` | `internal` | L44 |

### `DotPdfium.Native.Enums.PdfZoomTypes`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Enums/PdfZoomTypes.cs:L6`](src/DotPdfium.Core/Native/Enums/PdfZoomTypes.cs#L6)

```csharp
internal  enum PdfZoomTypes
```

| Member Type | Declaration Signature | Visibility | Line |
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
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Native/Enums/StandardPDFFonts.cs:L3`](src/DotPdfium.Core/Native/Enums/StandardPDFFonts.cs#L3)

```csharp
internal  class StandardPDFFonts
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `public const string Arial` | `public` | L8 |
| `field` | `public const string ArialBold` | `public` | L12 |
| `field` | `public const string ArialBoldItalic` | `public` | L16 |
| `field` | `public const string ArialItalic` | `public` | L20 |
| `field` | `public const string Courier` | `public` | L24 |
| `field` | `public const string CourierBoldOblique` | `public` | L28 |
| `field` | `public const string CourierOblique` | `public` | L32 |
| `field` | `public const string CourierBold` | `public` | L36 |
| `field` | `public const string CourierNew` | `public` | L40 |
| `field` | `public const string CourierNewBold` | `public` | L44 |
| `field` | `public const string CourierNewBoldItalic` | `public` | L48 |
| `field` | `public const string CourierNewItalic` | `public` | L52 |
| `field` | `public const string Helvetica` | `public` | L56 |
| `field` | `public const string HelveticaBold` | `public` | L60 |
| `field` | `public const string HelveticaBoldOblique` | `public` | L64 |
| `field` | `public const string HelveticaOblique` | `public` | L68 |
| `field` | `public const string Symbol` | `public` | L72 |
| `field` | `public const string TimesNewRoman` | `public` | L76 |
| `field` | `public const string TimesNewRomanBold` | `public` | L80 |
| `field` | `public const string TimesNewRomanBoldItalic` | `public` | L84 |
| `field` | `public const string TimesNewRomanItalic` | `public` | L88 |
| `field` | `public const string ZapfDingbats` | `public` | L92 |

### `DotPdfium.Native.Pdfium.FPDF_FILEACCESS`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/FpdfView.cs:L1159`](src/DotPdfium.Core/Native/Pdfium/FpdfView.cs#L1159)

```csharp
internal  class FPDF_FILEACCESS
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `public  uint m_FileLen` | `public` | L1165 |
| `field` | `public  IntPtr m_GetBlock` | `public` | L1169 |
| `field` | `public  IntPtr m_Param` | `public` | L1173 |

### `DotPdfium.Native.Pdfium.FPDF_FILEWRITE`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/FpdfView.cs:L1176`](src/DotPdfium.Core/Native/Pdfium/FpdfView.cs#L1176)

```csharp
internal  class FPDF_FILEWRITE
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `public  int Version` | `public` | L1182 |
| `field` | `public  IntPtr WriteBlock` | `public` | L1186 |
| `field` | `public  IntPtr Stream` | `public` | L1190 |

### `DotPdfium.Native.Pdfium.FPDF_GetBlockDelegate`
- **Visibility**: `private` | **Kind**: `delegate` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/FpdfView.cs:L1104`](src/DotPdfium.Core/Native/Pdfium/FpdfView.cs#L1104)

```csharp
private  delegate FPDF_GetBlockDelegate
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]         private delegate int FPDF_GetBlockDelegate(             IntPtr param,             uint position,             IntPtr buffer,             uint size         );` | `private` | L1104 |

### `DotPdfium.Native.Pdfium.FPDF_SaveBlockDelegate`
- **Visibility**: `private` | **Kind**: `delegate` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/FpdfView.cs:L1112`](src/DotPdfium.Core/Native/Pdfium/FpdfView.cs#L1112)

```csharp
private  delegate FPDF_SaveBlockDelegate
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]         private delegate int FPDF_SaveBlockDelegate(IntPtr fileWrite, IntPtr data, uint size);` | `private` | L1112 |

### `DotPdfium.Native.Pdfium.GetStringHandler`
- **Visibility**: `internal` | **Kind**: `delegate` | **Source**: [`src/DotPdfium.Core/Native/NativeMethods.cs:L848`](src/DotPdfium.Core/Native/NativeMethods.cs#L848)

```csharp
internal  delegate GetStringHandler
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `internal delegate int GetStringHandler(ref byte buffer, int length);` | `internal` | L848 |

### `DotPdfium.Native.Pdfium.Internal`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/FpdfAnnot.cs:L9`](src/DotPdfium.Core/Native/Pdfium/FpdfAnnot.cs#L9)

```csharp
internal partial struct Internal
```

| Member Type | Declaration Signature | Visibility | Line |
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
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Platform.cs:L41`](src/DotPdfium.Core/Native/Pdfium/Platform.cs#L41)

```csharp
internal  class MappedViewHandle
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `constructor` | `public MappedViewHandle()                 : base(true)` | `public` | L46 |
| `method` | `protected override bool ReleaseHandle()` | `protected` | L53 |

### `DotPdfium.Native.Pdfium.MemoryMappedHandle`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Platform.cs:L17`](src/DotPdfium.Core/Native/Pdfium/Platform.cs#L17)

```csharp
internal  class MemoryMappedHandle
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `constructor` | `public MemoryMappedHandle()                 : base(true)` | `public` | L25 |
| `method` | `[ReliabilityContract(Consistency.WillNotCorruptState, Cer.MayFail)] #endif             protected override bool ReleaseHandle()` | `protected` | L33 |

### `DotPdfium.Native.Pdfium.NativeMethods`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Native/NativeMethods.cs:L18`](src/DotPdfium.Core/Native/NativeMethods.cs#L18)

```csharp
internal partial class NativeMethods
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private static readonly string LockString` | `private` | L25 |
| `constructor` | `static NativeMethods()` | `private` | L29 |
| `field` | `private static OSPlatform? _currentPlatform` | `private` | L110 |
| `property` | `public static OSPlatform CurrentPlatform` | `public` | L114 |
| `method` | `private static OSPlatform DetectPlatform()` | `private` | L135 |
| `method` | `[DllImport("libc", EntryPoint = "uname", CharSet = CharSet.Ansi)]         private static extern int uname_libc(IntPtr buf)` | `private` | L225 |
| `method` | `private static string GetUnixKernelName()` | `private` | L229 |
| `method` | `private static string GetUnixMachine()` | `private` | L255 |
| `property` | `private static string PdfiumDllName` | `private` | L284 |
| `method` | `public static IntPtr LoadLibrary(string path)` | `public` | L313 |
| `method` | `public static bool FreeLibrary(IntPtr handle)` | `public` | L351 |
| `method` | `public static IntPtr GetModuleHandle(string path)` | `public` | L381 |
| `method` | `public static bool IsLibraryLoaded(string path)` | `public` | L419 |
| `method` | `public static bool SetDllDirectory(string path)` | `public` | L429 |
| `method` | `public static string GetModuleFileName(IntPtr hModule)` | `public` | L443 |
| `method` | `public static void SetWorldTransform(IntPtr hdc, FSMatrix pMatrix)` | `public` | L473 |
| `method` | `public static int IntersectClipRect(IntPtr hdc, int left, int top, int right, int bottom)` | `public` | L493 |
| `method` | `public static int ToAscii(             int uVirtKey,             int uScanCode,             byte[] lpbKeyState,             byte[] lpChar,             int uFlags         )` | `public` | L511 |
| `method` | `public static int ToUnicode(             int uVirtKey,             int uScanCode,             byte[] lpbKeyState,             byte[] lpChar,             int buflen,             int uFlags         )` | `public` | L536 |
| `method` | `public static int SetGraphicsMode(IntPtr hdc, int iMode)` | `public` | L558 |
| `method` | `public static int GetKeyboardState(byte[] pbKeyState)` | `public` | L572 |
| `method` | `public static bool ModifyWorldTransform(IntPtr hdc, [In] ref XForm lpXform, int iMode)` | `public` | L588 |
| `method` | `public static bool SetViewportOrgEx(IntPtr hdc, int X, int Y, out LPoint lpPoint)` | `public` | L605 |
| `method` | `private static string GetArchFolder()` | `private` | L623 |
| `method` | `private static string GetWindowsArchFolderLegacy()` | `private` | L660 |
| `method` | `private static string GetUnixArchFolderLegacy()` | `private` | L692 |
| `method` | `private static bool TryLoadNativeLibrary(string basePath)` | `private` | L739 |
| `method` | `private static string GetPdfiumRuntimeIdentifier(string archFolder)` | `private` | L794 |
| `method` | `public static bool IsArm64()` | `public` | L815 |
| `method` | `public static void UnloadDllFromProcess()` | `public` | L823 |
| `method` | `public static string GetUtf16String(             GetStringHandler handler,             int lengthUnit,             bool lengthIncludesTerminator         )` | `public` | L857 |
| `method` | `public static string GetAsciiString(GetStringHandler handler)` | `public` | L880 |
| `method` | `public static string GetUtf8String(GetStringHandler handler)` | `public` | L896 |
| `method` | `public static byte[] GetHandlerByte(             GetStringHandler handler,             int lengthUnit,             bool lengthIncludesTerminator         )` | `public` | L914 |
| `method` | `public static string GetUnicode(byte[] data, bool isNullTerminatedData = true)` | `public` | L938 |
| `method` | `public static string GetUtf8(byte[] data)` | `public` | L952 |
| `method` | `public static byte[] StringToAnsi(string text, Encoding enc)` | `public` | L963 |
| `method` | `public static byte[] StringToUnicode(string text)` | `public` | L981 |
| `method` | `public static string AnsiToString(byte[] zeroEndedText, Encoding enc)` | `public` | L999 |
| `method` | `internal static IntPtr StringToUtf8Ptr(string text)` | `internal` | L1009 |
| `method` | `public static string UnicodeToString(byte[] zeroEndedText)` | `public` | L1026 |
| `method` | `public static char GetUnicodeCharacter(int uVirtKey)` | `public` | L1040 |
| `field` | `private static readonly object syncDefEnc` | `private` | L1052 |
| `field` | `private static Encoding defEnc` | `private` | L1053 |
| `property` | `public static Encoding DefaultAnsiEncoding` | `public` | L1057 |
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
| `nested-type` | `internal  class FPDF_FILEWRITE` | `internal` | L1176 |
| `method` | `internal static void FPDFInitLibraryWithConfig(FpdfLibraryConfig config)` | `internal` | L1202 |
| `method` | `internal static void FPDFInitLibrary()` | `internal` | L1224 |
| `method` | `internal static void FPDFDestroyLibrary()` | `internal` | L1247 |
| `method` | `internal static void FPDFSetSandBoxPolicy(uint policy, bool enable)` | `internal` | L1271 |
| `method` | `internal static FpdfDocumentT FPDFLoadDocument(string file_path, string password)` | `internal` | L1289 |
| `method` | `internal static FpdfDocumentT FPDFLoadMemDocument(             [MarshalAs(UnmanagedType.LPArray)] byte[] data_buf,             int size,             string password         )` | `internal` | L1330 |
| `method` | `internal static FpdfDocumentT FPDFLoadMemDocument64(             [MarshalAs(UnmanagedType.LPArray)] byte[] data_buf,             int size,             string password         )` | `internal` | L1371 |
| `method` | `internal static FpdfDocumentT FPDFLoadCustomDocument(Stream input, string password, int id)` | `internal` | L1412 |
| `method` | `internal static bool FPDFGetFileVersion(FpdfDocumentT doc, out int fileVersion)` | `internal` | L1458 |
| `method` | `internal static uint FPDFGetLastError()` | `internal` | L1476 |
| `method` | `internal static bool FPDFDocumentHasValidCrossReferenceTable(FpdfDocumentT document)` | `internal` | L1497 |
| `method` | `internal static int[] FPDFGetTrailerEnds(FpdfDocumentT document) //, out uint buffer, uint length)` | `internal` | L1518 |
| `method` | `internal static uint FPDFGetDocPermissions(FpdfDocumentT document)` | `internal` | L1548 |
| `method` | `internal static int FPDFGetDocUserPermissions(FpdfDocumentT document)` | `internal` | L1567 |
| `method` | `internal static int FPDFGetSecurityHandlerRevision(FpdfDocumentT document)` | `internal` | L1585 |
| `method` | `internal static int FPDFGetPageCount(FpdfDocumentT document)` | `internal` | L1601 |
| `method` | `internal static FpdfPageT FPDFLoadPage(FpdfDocumentT document, int page_index)` | `internal` | L1619 |
| `method` | `internal static float FPDFGetPageWidthF(FpdfPageT page)` | `internal` | L1636 |
| `method` | `internal static double FPDFGetPageWidth(FpdfPageT page)` | `internal` | L1656 |
| `method` | `internal static float FPDFGetPageHeightF(FpdfPageT page)` | `internal` | L1673 |
| `method` | `internal static double FPDFGetPageHeight(FpdfPageT page)` | `internal` | L1693 |
| `method` | `internal static bool FPDFGetPageBoundingBox(FpdfPageT page, FSRectF rect)` | `internal` | L1711 |
| `method` | `internal static bool FPDFGetPageSizeByIndexF(             FpdfDocumentT document,             int page_index,             FSSizeF size         )` | `internal` | L1736 |
| `method` | `internal static int FPDFGetPageSizeByIndex(             FpdfDocumentT document,             int page_index,             out double width,             out double height         )` | `internal` | L1773 |
| `method` | `internal static void FPDFRenderPage(             IntPtr dc,             FpdfPageT page,             int start_x,             int start_y,             int size_x,             int size_y,             uint rotate,             FpdfRenderFlags flags         )` | `internal` | L1814 |
| `method` | `internal static void FPDFRenderPageBitmap(             FpdfBitmapT bitmap,             FpdfPageT page,             int start_x,             int start_y,             int size_x,             int size_y,             uint rotate,             FpdfRenderFlags flags         )` | `internal` | L1846 |
| `method` | `internal static void FPDFRenderPageBitmapWithMatrix(             FpdfBitmapT bitmap,             FpdfPageT page,             FSMatrix matrix,             FSRectF clipping,             FpdfRenderFlags flags         )` | `internal` | L1884 |
| `method` | `internal static void FPDFClosePage(FpdfPageT page)` | `internal` | L1918 |
| `method` | `internal static void FPDFCloseDocument(FpdfDocumentT document)` | `internal` | L1934 |
| `method` | `internal static bool FPDFDeviceToPage(             FpdfPageT page,             int start_x,             int start_y,             int size_x,             int size_y,             uint rotate,             int device_x,             int device_y,             out double page_x,             out double page_y         )` | `internal` | L1964 |
| `method` | `internal static bool FPDFPageToDevice(             FpdfPageT page,             int start_x,             int start_y,             int size_x,             int size_y,             uint rotate,             double page_x,             double page_y,             out int device_x,             out int device_y         )` | `internal` | L2013 |
| `method` | `internal static FpdfBitmapT FPDFBitmapCreate(int width, int height, int alpha)` | `internal` | L2059 |
| `method` | `internal static FpdfBitmapT FPDFBitmapCreateEx(             int width,             int height,             int format,             IntPtr first_scan,             int stride         )` | `internal` | L2082 |
| `method` | `internal static uint FPDFBitmapGetFormat(FpdfBitmapT bitmap)` | `internal` | L2105 |
| `method` | `internal static void FPDFBitmapFillRect(             FpdfBitmapT bitmap,             int left,             int top,             int width,             int height,             int color         )` | `internal` | L2130 |
| `method` | `internal static IntPtr FPDFBitmapGetBuffer(FpdfBitmapT bitmap)` | `internal` | L2156 |
| `method` | `internal static int FPDFBitmapGetWidth(FpdfBitmapT bitmap)` | `internal` | L2173 |
| `method` | `internal static int FPDFBitmapGetHeight(FpdfBitmapT bitmap)` | `internal` | L2190 |
| `method` | `internal static int FPDFBitmapGetStride(FpdfBitmapT bitmap)` | `internal` | L2208 |
| `method` | `internal static void FPDFBitmapDestroy(FpdfBitmapT bitmap)` | `internal` | L2226 |
| `method` | `internal static bool FPDFVIEWERREFGetPrintScaling(FpdfDocumentT document)` | `internal` | L2242 |
| `method` | `internal static int FPDFVIEWERREFGetNumCopies(FpdfDocumentT document)` | `internal` | L2258 |
| `method` | `internal static FpdfPagerangeT FPDFVIEWERREFGetPrintPageRange(FpdfDocumentT document)` | `internal` | L2274 |
| `method` | `internal static long FPDFVIEWERREFGetPrintPageRangeCount(FpdfPagerangeT pagerange)` | `internal` | L2290 |
| `method` | `internal static int FPDFVIEWERREFGetPrintPageRangeElement(             FpdfPagerangeT pagerange,             ulong index         )` | `internal` | L2308 |
| `method` | `internal static uint FPDFVIEWERREFGetDuplex(FpdfDocumentT document)` | `internal` | L2328 |
| `method` | `internal static string FPDFVIEWERREFGetName(FpdfDocumentT document, string key) //, ref byte buffer, uint length)` | `internal` | L2352 |
| `method` | `internal static int FPDFCountNamedDests(FpdfDocumentT document)` | `internal` | L2385 |
| `method` | `internal static FpdfDestT FPDFGetNamedDestByName(FpdfDocumentT document, string name)` | `internal` | L2402 |
| `method` | `internal static FpdfDestT FPDFGetNamedDest(             FpdfDocumentT document,             int index,             out string name         ) //, IntPtr buffer, out int buflen)` | `internal` | L2432 |
| `method` | `internal static int FPDFGetXFAPacketCount(FpdfDocumentT document)` | `internal` | L2467 |
| `method` | `internal static string FPDFGetXFAPacketName(FpdfDocumentT document, int index) //, IntPtr buffer, uint buflen)` | `internal` | L2491 |
| `method` | `internal static string FPDFGetXFAPacketContent(FpdfDocumentT document, int index) //, IntPtr buffer, uint buflen, out uint out_buflen)` | `internal` | L2530 |
| `nested-type` | `internal  class MemoryMappedHandle` | `internal` | L17 |
| `nested-type` | `internal  class MappedViewHandle` | `internal` | L41 |
| `method` | `[DllImport("kernel32.dll", SetLastError = true)]         private static extern bool IsWow64Process2(             IntPtr process,             out ushort processMachine,             out ushort nativeMachine         )` | `private` | L69 |
| `method` | `[DllImport(             "kernel32",             EntryPoint = "LoadLibraryW",             SetLastError = true,             CharSet = CharSet.Auto         )]         private static extern IntPtr LoadLibraryWin(             [MarshalAs(UnmanagedType.LPTStr)] string lpFileName         )` | `private` | L85 |
| `method` | `[DllImport("libdl.so.2", EntryPoint = "dlopen")]         private static extern IntPtr dlopenLinux(string filename, int flags)` | `private` | L104 |
| `method` | `[DllImport("libdl.dylib", EntryPoint = "dlopen")]         private static extern IntPtr dlopenOSX(string filename, int flags)` | `private` | L116 |
| `method` | `[DllImport("Kernel32.dll", EntryPoint = "FreeLibrary", SetLastError = true)]         private static extern bool FreeLibraryWin(IntPtr handle)` | `private` | L125 |
| `method` | `[DllImport("libdl.so.2", EntryPoint = "dlclose")]         private static extern int dlcloseLinux(IntPtr handle)` | `private` | L133 |
| `method` | `[DllImport("libdl.dylib", EntryPoint = "dlclose")]         private static extern int dlcloseOSX(IntPtr handle)` | `private` | L141 |
| `method` | `[DllImport("Kernel32.dll", EntryPoint = "GetModuleHandleA", SetLastError = true)]         private static extern IntPtr GetModuleHandleWin(             [MarshalAs(UnmanagedType.LPStr)] string name         )` | `private` | L154 |
| `method` | `[DllImport("Gdi32.dll", EntryPoint = "SetWorldTransform", SetLastError = true)]         private static extern void SetWorldTransformWin(             IntPtr hdc,             [MarshalAs(UnmanagedType.LPStruct)] FSMatrix pMatrix         )` | `private` | L173 |
| `method` | `[DllImport("Gdi32.dll", EntryPoint = "IntersectClipRect", SetLastError = true)]         private static extern int IntersectClipRectWin(             IntPtr hdc,             int left,             int top,             int right,             int bottom         )` | `private` | L190 |
| `method` | `[DllImport(             "kernel32.dll",             CharSet = CharSet.Unicode,             EntryPoint = "SetDllDirectoryW",             SetLastError = true         )]         [return: MarshalAs(UnmanagedType.Bool)]         private static extern bool SetDllDirectoryWin(string lpPathName)` | `private` | L210 |
| `method` | `[DllImport("kernel32.dll", EntryPoint = "GetModuleFileNameW", SetLastError = true)]         private static extern int GetModuleFileNameWin(             [In] IntPtr hModule,             [MarshalAs(UnmanagedType.LPWStr)] [Out] StringBuilder lpFilename,             [MarshalAs(UnmanagedType.U4)] [In] int nSize         )` | `private` | L244 |
| `method` | `[DllImport("libdl.dylib", EntryPoint = "dladdr")]         private static extern int dladdrOSX(IntPtr hModule, out DlInfo info)` | `private` | L263 |
| `method` | `[DllImport(             "kernel32.dll",             EntryPoint = "CreateFileMapping",             SetLastError = true,             CharSet = CharSet.Auto         )]         private static extern MemoryMappedHandle CreateFileMappingWin(             SafeHandle hFile,             IntPtr lpFileMappingAttributes,             FileMapProtection flProtect,             uint dwMaximumSizeHigh,             uint dwMaximumSizeLow,             [MarshalAs(UnmanagedType.LPTStr)] string lpName         )` | `private` | L283 |
| `method` | `[DllImport("kernel32.dll", EntryPoint = "CloseHandle", SetLastError = true)]         [return: MarshalAs(UnmanagedType.Bool)]         private static extern bool CloseHandleWin(IntPtr hObject)` | `private` | L304 |
| `method` | `[DllImport("kernel32.dll", EntryPoint = "MapViewOfFile", SetLastError = true)]         private static extern MappedViewHandle MapViewOfFileWin(             SafeHandle hFileMappingObject,             FileMapAccess dwDesiredAccess,             uint dwFileOffsetHigh,             uint dwFileOffsetLow,             uint dwNumberOfBytesToMap         )` | `private` | L319 |
| `method` | `[DllImport("kernel32.dll", EntryPoint = "UnmapViewOfFile", SetLastError = true)]         private static extern bool UnmapViewOfFileWin(IntPtr lpBaseAddress)` | `private` | L334 |
| `method` | `[DllImport("gdi32.dll", EntryPoint = "SetGraphicsMode")]         private static extern int SetGraphicsModeWin(IntPtr hdc, int iMode)` | `private` | L342 |
| `method` | `[DllImport("gdi32.dll", EntryPoint = "ModifyWorldTransform")]         private static extern bool ModifyWorldTransformWin(             IntPtr hdc,             [In] ref XForm lpXform,             uint iMode         )` | `private` | L354 |
| `method` | `[DllImport("gdi32.dll", EntryPoint = "SetViewportOrgEx")]         private static extern bool SetViewportOrgExWin(             IntPtr hdc,             int X,             int Y,             out LPoint lpPoint         )` | `private` | L372 |
| `method` | `[DllImport("User32.dll", EntryPoint = "GetKeyboardState", SetLastError = true)]         private static extern int GetKeyboardStateWin(byte[] pbKeyState)` | `private` | L388 |
| `method` | `[DllImport("gdi32.dll", EntryPoint = "DeleteObject")]         [return: MarshalAs(UnmanagedType.Bool)]         private static extern bool DeleteObjectWin([In] IntPtr hObject)` | `private` | L396 |
| `method` | `[DllImport("gdi32.dll", EntryPoint = "GetDeviceCaps")]         private static extern int GetDeviceCapsWin(IntPtr hdc, int nIndex)` | `private` | L405 |
| `method` | `[DllImport("gdi32.dll", EntryPoint = "Rectangle")]         private static extern bool RectangleWin(             IntPtr hdc,             int nLeftRect,             int nTopRect,             int nRightRect,             int nBottomRect         )` | `private` | L420 |
| `method` | `[DllImport("gdi32.dll", EntryPoint = "CreateCompatibleDC", SetLastError = true)]         private static extern IntPtr CreateCompatibleDCWin([In] IntPtr hdc)` | `private` | L434 |
| `method` | `[DllImport("user32.dll", EntryPoint = "GetDC")]         private static extern IntPtr GetDCWin(IntPtr hWnd)` | `private` | L442 |
| `method` | `[DllImport("gdi32.dll", EntryPoint = "CreateCompatibleBitmap")]         private static extern IntPtr CreateCompatibleBitmapWin(             [In] IntPtr hdc,             int nWidth,             int nHeight         )` | `private` | L454 |
| `method` | `[DllImport("gdi32.dll", EntryPoint = "SelectObject")]         private static extern IntPtr SelectObjectWin([In] IntPtr hdc, [In] IntPtr hgdiobj)` | `private` | L466 |
| `method` | `[DllImport("gdi32.dll", EntryPoint = "CreateSolidBrush")]         private static extern IntPtr CreateSolidBrushWin(int crColor)` | `private` | L474 |
| `method` | `[DllImport("User32.dll", EntryPoint = "ToAscii", SetLastError = true)]         private static extern int ToAsciiWin(             int uVirtKey,             int uScanCode,             byte[] lpbKeyState,             byte[] lpChar,             int uFlags         )` | `private` | L492 |
| `method` | `[DllImport("User32.dll", EntryPoint = "ToUnicode", SetLastError = true)]         private static extern int ToUnicodeWin(             int uVirtKey,             int uScanCode,             byte[] lpbKeyState,             byte[] lpChar,             int buflen,             int uFlags         )` | `private` | L550 |

### `DotPdfium.Native.Pdfium.Enums.FpdfRenderFlags`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Enums/FpdfRenderFlags.cs:L6`](src/DotPdfium.Core/Native/Pdfium/Enums/FpdfRenderFlags.cs#L6)

```csharp
internal  enum FpdfRenderFlags
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `NONE = 0x00` | `internal` | L12 |
| `enum-member` | `ANNOT = 0x01` | `internal` | L18 |
| `enum-member` | `LCD_TEXT = 0x02` | `internal` | L24 |
| `enum-member` | `NO_NATIVETEXT = 0x04` | `internal` | L30 |
| `enum-member` | `GRAYSCALE = 0x08` | `internal` | L36 |
| `enum-member` | `DEBUG_INFO = 0x80` | `internal` | L42 |
| `enum-member` | `NO_CATCH = 0x100` | `internal` | L50 |
| `enum-member` | `RENDER_LIMITEDIMAGECACHE = 0x200` | `internal` | L56 |
| `enum-member` | `RENDER_FORCEHALFTONE = 0x400` | `internal` | L62 |
| `enum-member` | `PRINTING = 0x800` | `internal` | L68 |
| `enum-member` | `REVERSE_BYTE_ORDER = 0x10` | `internal` | L74 |
| `enum-member` | `THUMBNAIL = 0x8000` | `internal` | L82 |
| `enum-member` | `RENDER_NO_SMOOTHTEXT = 0x1000` | `internal` | L88 |
| `enum-member` | `RENDER_NO_SMOOTHIMAGE = 0x2000` | `internal` | L94 |
| `enum-member` | `RENDER_NO_SMOOTHPATH = 0x4000` | `internal` | L100 |

### `DotPdfium.Native.Pdfium.Enums.FpdfTypicalWeight`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Enums/FpdfTypicalWeight.cs:L6`](src/DotPdfium.Core/Native/Pdfium/Enums/FpdfTypicalWeight.cs#L6)

```csharp
internal  enum FpdfTypicalWeight
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `Normal = 400` | `internal` | L11 |
| `enum-member` | `FW_Bold = 700` | `internal` | L15 |

### `DotPdfium.Native.Pdfium.Structs.ActionAddSegment`
- **Visibility**: `internal` | **Kind**: `delegate` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FXFileAvail.cs:L6`](src/DotPdfium.Core/Native/Pdfium/Structs/FXFileAvail.cs#L6)

```csharp
internal  delegate ActionAddSegment
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate void ActionAddSegment(IntPtr FX_DOWNLOADHINTS, long offset, long size);` | `internal` | L6 |

### `DotPdfium.Native.Pdfium.Structs.DeleteFontCallback`
- **Visibility**: `internal` | **Kind**: `delegate` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs:L118`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs#L118)

```csharp
internal  delegate DeleteFontCallback
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate void DeleteFontCallback(IntPtr pThis, IntPtr hFont);` | `internal` | L118 |

### `DotPdfium.Native.Pdfium.Structs.EnumFontsCallback`
- **Visibility**: `internal` | **Kind**: `delegate` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs:L22`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs#L22)

```csharp
internal  delegate EnumFontsCallback
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate void EnumFontsCallback(IntPtr pThis, IntPtr pMapper);` | `internal` | L22 |

### `DotPdfium.Native.Pdfium.Structs.FFI_DoGoToActionCallback`
- **Visibility**: `internal` | **Kind**: `delegate` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L230`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L230)

```csharp
internal  delegate FFI_DoGoToActionCallback
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate void FFI_DoGoToActionCallback(         [MarshalAs(UnmanagedType.LPStruct)] FpdfFormFillInfo pThis,         int nPageIndex,         PdfZoomTypes zoomMode,         [MarshalAs(UnmanagedType.LPArray, ArraySubType = UnmanagedType.R4, SizeParamIndex = 4)]             float[] fPosArray,         int sizeofArray     );` | `internal` | L230 |

### `DotPdfium.Native.Pdfium.Structs.FFI_DoURIActionCallback`
- **Visibility**: `internal` | **Kind**: `delegate` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L214`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L214)

```csharp
internal  delegate FFI_DoURIActionCallback
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate void FFI_DoURIActionCallback(         [MarshalAs(UnmanagedType.LPStruct)] FpdfFormFillInfo pThis,         [MarshalAs(UnmanagedType.LPStr)] string bsURI     );` | `internal` | L214 |

### `DotPdfium.Native.Pdfium.Structs.FFI_ExecuteNamedActionCallback`
- **Visibility**: `internal` | **Kind**: `delegate` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L183`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L183)

```csharp
internal  delegate FFI_ExecuteNamedActionCallback
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate void FFI_ExecuteNamedActionCallback(         [MarshalAs(UnmanagedType.LPStruct)] FpdfFormFillInfo pThis,         [MarshalAs(UnmanagedType.LPStr)] string namedAction     );` | `internal` | L183 |

### `DotPdfium.Native.Pdfium.Structs.FFI_GetCurrentPageCallback`
- **Visibility**: `internal` | **Kind**: `delegate` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L156`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L156)

```csharp
internal  delegate FFI_GetCurrentPageCallback
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate IntPtr FFI_GetCurrentPageCallback(         [MarshalAs(UnmanagedType.LPStruct)] FpdfFormFillInfo pThis,         IntPtr document     );` | `internal` | L156 |

### `DotPdfium.Native.Pdfium.Structs.FFI_GetLocalTimeCallback`
- **Visibility**: `internal` | **Kind**: `delegate` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L117`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L117)

```csharp
internal  delegate FFI_GetLocalTimeCallback
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     [return: MarshalAs(UnmanagedType.Struct)]     internal delegate PdfSystemTime FFI_GetLocalTimeCallback(         [MarshalAs(UnmanagedType.LPStruct)] FpdfFormFillInfo pThis     );` | `internal` | L117 |

### `DotPdfium.Native.Pdfium.Structs.FFI_GetPageCallback`
- **Visibility**: `internal` | **Kind**: `delegate` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L142`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L142)

```csharp
internal  delegate FFI_GetPageCallback
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate IntPtr FFI_GetPageCallback(         [MarshalAs(UnmanagedType.LPStruct)] FpdfFormFillInfo pThis,         IntPtr document,         int nPageIndex     );` | `internal` | L142 |

### `DotPdfium.Native.Pdfium.Structs.FFI_GetRotationCallback`
- **Visibility**: `internal` | **Kind**: `delegate` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L169`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L169)

```csharp
internal  delegate FFI_GetRotationCallback
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate PdfRotation FFI_GetRotationCallback(         [MarshalAs(UnmanagedType.LPStruct)] FpdfFormFillInfo pThis,         IntPtr page     );` | `internal` | L169 |

### `DotPdfium.Native.Pdfium.Structs.FFI_InvalidateCallback`
- **Visibility**: `internal` | **Kind**: `delegate` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L29`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L29)

```csharp
internal  delegate FFI_InvalidateCallback
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate void FFI_InvalidateCallback(         [MarshalAs(UnmanagedType.LPStruct)] FpdfFormFillInfo pThis,         IntPtr page,         [MarshalAs(UnmanagedType.R8)] double left,         [MarshalAs(UnmanagedType.R8)] double top,         [MarshalAs(UnmanagedType.R8)] double right,         [MarshalAs(UnmanagedType.R8)] double bottom     );` | `internal` | L29 |

### `DotPdfium.Native.Pdfium.Structs.FFI_KillTimerCallback`
- **Visibility**: `internal` | **Kind**: `delegate` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L105`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L105)

```csharp
internal  delegate FFI_KillTimerCallback
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate void FFI_KillTimerCallback(         [MarshalAs(UnmanagedType.LPStruct)] FpdfFormFillInfo pThis,         int nTimerID     );` | `internal` | L105 |

### `DotPdfium.Native.Pdfium.Structs.FFI_OnChangeCallback`
- **Visibility**: `internal` | **Kind**: `delegate` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L128`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L128)

```csharp
internal  delegate FFI_OnChangeCallback
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate void FFI_OnChangeCallback(         [MarshalAs(UnmanagedType.LPStruct)] FpdfFormFillInfo pThis     );` | `internal` | L128 |

### `DotPdfium.Native.Pdfium.Structs.FFI_OutputSelectedRectCallback`
- **Visibility**: `internal` | **Kind**: `delegate` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L51`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L51)

```csharp
internal  delegate FFI_OutputSelectedRectCallback
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate void FFI_OutputSelectedRectCallback(         [MarshalAs(UnmanagedType.LPStruct)] FpdfFormFillInfo pThis,         IntPtr page,         [MarshalAs(UnmanagedType.R8)] double left,         [MarshalAs(UnmanagedType.R8)] double top,         [MarshalAs(UnmanagedType.R8)] double right,         [MarshalAs(UnmanagedType.R8)] double bottom     );` | `internal` | L51 |

### `DotPdfium.Native.Pdfium.Structs.FFI_SetCursorCallback`
- **Visibility**: `internal` | **Kind**: `delegate` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L67`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L67)

```csharp
internal  delegate FFI_SetCursorCallback
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate void FFI_SetCursorCallback(         [MarshalAs(UnmanagedType.LPStruct)] FpdfFormFillInfo pThis,         PdfCursorTypes nCursorType     );` | `internal` | L67 |

### `DotPdfium.Native.Pdfium.Structs.FFI_SetTextFieldFocusCallback`
- **Visibility**: `internal` | **Kind**: `delegate` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L198`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L198)

```csharp
internal  delegate FFI_SetTextFieldFocusCallback
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate void FFI_SetTextFieldFocusCallback(         [MarshalAs(UnmanagedType.LPStruct)] FpdfFormFillInfo pThis,         [MarshalAs(UnmanagedType.LPWStr)] string value,         [MarshalAs(UnmanagedType.I4)] int valueLen,         [MarshalAs(UnmanagedType.Bool)] bool is_focus,         IntPtr field     );` | `internal` | L198 |

### `DotPdfium.Native.Pdfium.Structs.FFI_SetTimerCallback`
- **Visibility**: `internal` | **Kind**: `delegate` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L92`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L92)

```csharp
internal  delegate FFI_SetTimerCallback
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate int FFI_SetTimerCallback(         [MarshalAs(UnmanagedType.LPStruct)] FpdfFormFillInfo pThis,         int uElapse,         TimerCallback lpTimerFunc     );` | `internal` | L92 |

### `DotPdfium.Native.Pdfium.Structs.FPDF_FORMFILLINFO1`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L357`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L357)

```csharp
internal  class FPDF_FORMFILLINFO1
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `public  int Version` | `public` | L363 |
| `field` | `public  ReleaseCallback Release` | `public` | L370 |
| `field` | `public  FFI_InvalidateCallback FFI_Invalidate` | `public` | L377 |
| `field` | `public  FFI_OutputSelectedRectCallback FFI_OutputSelectedRect` | `public` | L384 |
| `field` | `public  FFI_SetCursorCallback FFI_SetCursor` | `public` | L391 |
| `field` | `public  FFI_SetTimerCallback FFI_SetTimer` | `public` | L398 |
| `field` | `public  FFI_KillTimerCallback FFI_KillTimer` | `public` | L405 |
| `field` | `public  FFI_GetLocalTimeCallback FFI_GetLocalTime` | `public` | L412 |
| `field` | `public  FFI_OnChangeCallback FFI_OnChange` | `public` | L419 |
| `field` | `public  FFI_GetPageCallback FFI_GetPage` | `public` | L426 |
| `field` | `public  FFI_GetCurrentPageCallback FFI_GetCurrentPage` | `public` | L433 |
| `field` | `public  FFI_GetRotationCallback FFI_GetRotation` | `public` | L440 |
| `field` | `public  FFI_ExecuteNamedActionCallback FFI_ExecuteNamedAction` | `public` | L447 |
| `field` | `public  FFI_SetTextFieldFocusCallback FFI_SetTextFieldFocus` | `public` | L454 |
| `field` | `public  FFI_DoURIActionCallback FFI_DoURIAction` | `public` | L461 |
| `field` | `public  FFI_DoGoToActionCallback FFI_DoGoToAction` | `public` | L468 |
| `field` | `private  IntPtr m_pJsPlatform` | `private` | L473 |

### `DotPdfium.Native.Pdfium.Structs.FpdfActionT`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfActionT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfActionT.cs#L8)

```csharp
internal  struct FpdfActionT
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L20 |
| `property` | `public static FpdfActionT Null` | `public` | L23 |
| `constructor` | `FpdfActionT(IntPtr ptr)` | `private` | L25 |
| `method` | `FpdfActionT IHandle<FpdfActionT>.SetToNull()` | `private` | L30 |

### `DotPdfium.Native.Pdfium.Structs.FpdfAnnotationT`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfAnnotationT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfAnnotationT.cs#L8)

```csharp
internal  struct FpdfAnnotationT
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L20 |
| `property` | `public static FpdfAnnotationT Null` | `public` | L23 |
| `constructor` | `FpdfAnnotationT(IntPtr ptr)` | `private` | L25 |
| `method` | `FpdfAnnotationT IHandle<FpdfAnnotationT>.SetToNull()` | `private` | L30 |

### `DotPdfium.Native.Pdfium.Structs.FpdfAttachmentT`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfAttachmentT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfAttachmentT.cs#L8)

```csharp
internal  struct FpdfAttachmentT
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L20 |
| `property` | `public static FpdfAttachmentT Null` | `public` | L23 |
| `constructor` | `FpdfAttachmentT(IntPtr ptr)` | `private` | L25 |
| `method` | `FpdfAttachmentT IHandle<FpdfAttachmentT>.SetToNull()` | `private` | L30 |

### `DotPdfium.Native.Pdfium.Structs.FpdfAvailT`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfAvailT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfAvailT.cs#L8)

```csharp
internal  struct FpdfAvailT
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L20 |
| `property` | `public static FpdfAvailT Null` | `public` | L23 |
| `constructor` | `FpdfAvailT(IntPtr ptr)` | `private` | L25 |
| `method` | `FpdfAvailT IHandle<FpdfAvailT>.SetToNull()` | `private` | L30 |

### `DotPdfium.Native.Pdfium.Structs.FpdfBitmapT`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfBitmapT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfBitmapT.cs#L8)

```csharp
internal  struct FpdfBitmapT
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L20 |
| `property` | `public static FpdfBitmapT Null` | `public` | L23 |
| `property` | `internal IntPtr Handle` | `internal` | L25 |
| `constructor` | `internal FpdfBitmapT(IntPtr ptr)` | `internal` | L31 |
| `method` | `FpdfBitmapT IHandle<FpdfBitmapT>.SetToNull()` | `private` | L36 |

### `DotPdfium.Native.Pdfium.Structs.FpdfBookmarkT`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfBookmarkT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfBookmarkT.cs#L8)

```csharp
internal  struct FpdfBookmarkT
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L20 |
| `property` | `public static FpdfBookmarkT Null` | `public` | L23 |
| `constructor` | `FpdfBookmarkT(IntPtr ptr)` | `private` | L25 |
| `method` | `FpdfBookmarkT IHandle<FpdfBookmarkT>.SetToNull()` | `private` | L30 |

### `DotPdfium.Native.Pdfium.Structs.FpdfCharsetFontMap`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfCharsetFontMap.cs:L5`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfCharsetFontMap.cs#L5)

```csharp
internal  class FpdfCharsetFontMap
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `public  short Charset` | `public` | L11 |
| `field` | `public  string Fontname` | `public` | L15 |

### `DotPdfium.Native.Pdfium.Structs.FpdfClippathT`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfClippathT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfClippathT.cs#L8)

```csharp
internal  struct FpdfClippathT
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L20 |
| `property` | `public static FpdfClippathT Null` | `public` | L23 |
| `constructor` | `FpdfClippathT(IntPtr ptr)` | `private` | L25 |
| `method` | `FpdfClippathT IHandle<FpdfClippathT>.SetToNull()` | `private` | L30 |

### `DotPdfium.Native.Pdfium.Structs.FpdfColor`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfColor.cs:L5`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfColor.cs#L5)

```csharp
internal  class FpdfColor
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `property` | `public byte A` | `public` | L11 |
| `property` | `public byte R` | `public` | L15 |
| `property` | `public byte G` | `public` | L19 |
| `property` | `public byte B` | `public` | L23 |
| `property` | `public int ARGB` | `public` | L27 |

### `DotPdfium.Native.Pdfium.Structs.FpdfColorScheme`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfColorScheme.cs:L5`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfColorScheme.cs#L5)

```csharp
internal  class FpdfColorScheme
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `public  int PathFillColor` | `public` | L11 |
| `field` | `public  int PathStrokeColor` | `public` | L15 |
| `field` | `public  int TextFillColor` | `public` | L19 |
| `field` | `public  int TextStrokeColor` | `public` | L23 |

### `DotPdfium.Native.Pdfium.Structs.FpdfDestT`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfDestT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfDestT.cs#L8)

```csharp
internal  struct FpdfDestT
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L20 |
| `property` | `public static FpdfDestT Null` | `public` | L23 |
| `constructor` | `FpdfDestT(IntPtr ptr)` | `private` | L25 |
| `method` | `FpdfDestT IHandle<FpdfDestT>.SetToNull()` | `private` | L30 |

### `DotPdfium.Native.Pdfium.Structs.FpdfDocumentT`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfDocumentT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfDocumentT.cs#L8)

```csharp
internal  struct FpdfDocumentT
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L20 |
| `property` | `public static FpdfDocumentT Null` | `public` | L23 |
| `constructor` | `FpdfDocumentT(IntPtr ptr)` | `private` | L25 |
| `method` | `FpdfDocumentT IHandle<FpdfDocumentT>.SetToNull()` | `private` | L30 |

### `DotPdfium.Native.Pdfium.Structs.FpdfFontT`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFontT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFontT.cs#L8)

```csharp
internal  struct FpdfFontT
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L20 |
| `property` | `public static FpdfFontT Null` | `public` | L23 |
| `constructor` | `FpdfFontT(IntPtr ptr)` | `private` | L25 |
| `method` | `FpdfFontT IHandle<FpdfFontT>.SetToNull()` | `private` | L30 |

### `DotPdfium.Native.Pdfium.Structs.FpdfFormFillInfo`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L243`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L243)

```csharp
internal  class FpdfFormFillInfo
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `constructor` | `public FpdfFormFillInfo()` | `public` | L249 |
| `field` | `public  int Version` | `public` | L254 |
| `field` | `public  IntPtr Release` | `public` | L260 |
| `field` | `public  IntPtr FFI_Invalidate` | `public` | L266 |
| `field` | `public  IntPtr FFI_OutputSelectedRect` | `public` | L272 |
| `field` | `public  IntPtr FFI_SetCursor` | `public` | L278 |
| `field` | `public  IntPtr FFI_SetTimer` | `public` | L284 |
| `field` | `public  IntPtr FFI_KillTimer` | `public` | L290 |
| `field` | `public  IntPtr FFI_GetLocalTime` | `public` | L296 |
| `field` | `public  IntPtr FFI_OnChange` | `public` | L302 |
| `field` | `public  IntPtr FFI_GetPage` | `public` | L308 |
| `field` | `public  IntPtr FFI_GetCurrentPage` | `public` | L314 |
| `field` | `public  IntPtr FFI_GetRotation` | `public` | L320 |
| `field` | `public  IntPtr FFI_ExecuteNamedAction` | `public` | L326 |
| `field` | `public  IntPtr FFI_SetTextFieldFocus` | `public` | L332 |
| `field` | `public  IntPtr FFI_DoURIAction` | `public` | L338 |
| `field` | `public  IntPtr FFI_DoGoToAction` | `public` | L344 |
| `field` | `private  IntPtr m_pJsPlatform` | `private` | L349 |
| `property` | `internal IntPtr JsPlatform` | `internal` | L351 |

### `DotPdfium.Native.Pdfium.Structs.FpdfFormHandleT`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormHandleT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormHandleT.cs#L8)

```csharp
internal  struct FpdfFormHandleT
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L20 |
| `property` | `public static FpdfFormHandleT Null` | `public` | L23 |
| `property` | `internal IntPtr Handle` | `internal` | L25 |
| `constructor` | `internal FpdfFormHandleT(IntPtr ptr)` | `internal` | L27 |
| `method` | `FpdfFormHandleT IHandle<FpdfFormHandleT>.SetToNull()` | `private` | L32 |

### `DotPdfium.Native.Pdfium.Structs.FpdfGlyphpathT`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfGlyphpathT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfGlyphpathT.cs#L8)

```csharp
internal  struct FpdfGlyphpathT
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L20 |
| `property` | `public static FpdfGlyphpathT Null` | `public` | L23 |
| `constructor` | `FpdfGlyphpathT(IntPtr ptr)` | `private` | L25 |
| `method` | `FpdfGlyphpathT IHandle<FpdfGlyphpathT>.SetToNull()` | `private` | L30 |

### `DotPdfium.Native.Pdfium.Structs.FpdfImageObjMetaData`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfImageObjMetaData.cs:L5`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfImageObjMetaData.cs#L5)

```csharp
internal  class FpdfImageObjMetaData
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `public  int Width` | `public` | L12 |
| `field` | `public  int Height` | `public` | L18 |
| `field` | `public  float Horizontal_dpi` | `public` | L24 |
| `field` | `public  float Vertical_dpi` | `public` | L30 |
| `field` | `public  int Bits_per_pixel` | `public` | L36 |
| `field` | `public  int Colorspace` | `public` | L42 |
| `field` | `public  int MarkedContentId` | `public` | L49 |

### `DotPdfium.Native.Pdfium.Structs.FpdfJavascriptActionT`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfJavascriptActionT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfJavascriptActionT.cs#L8)

```csharp
internal  struct FpdfJavascriptActionT
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L20 |
| `property` | `public static FpdfJavascriptActionT Null` | `public` | L23 |
| `constructor` | `FpdfJavascriptActionT(IntPtr ptr)` | `private` | L25 |
| `method` | `FpdfJavascriptActionT IHandle<FpdfJavascriptActionT>.SetToNull()` | `private` | L30 |

### `DotPdfium.Native.Pdfium.Structs.FpdfLibraryConfig`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfLibraryConfig.cs:L7`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfLibraryConfig.cs#L7)

```csharp
internal  class FpdfLibraryConfig
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  int Version` | `private` | L12 |
| `field` | `private  IntPtr MPUserFontPaths` | `private` | L18 |
| `field` | `private  IntPtr MPIsolate` | `private` | L23 |
| `field` | `private  uint MV8EmbedderSlot` | `private` | L29 |
| `field` | `private  IntPtr MPPlatform` | `private` | L34 |

### `DotPdfium.Native.Pdfium.Structs.FpdfLinkT`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfLinkT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfLinkT.cs#L8)

```csharp
internal  struct FpdfLinkT
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L20 |
| `property` | `public static FpdfLinkT Null` | `public` | L23 |
| `constructor` | `FpdfLinkT(IntPtr ptr)` | `private` | L25 |
| `method` | `FpdfLinkT IHandle<FpdfLinkT>.SetToNull()` | `private` | L30 |

### `DotPdfium.Native.Pdfium.Structs.FpdfPagelinkT`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfPagelinkT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfPagelinkT.cs#L8)

```csharp
internal  struct FpdfPagelinkT
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L20 |
| `property` | `public static FpdfPagelinkT Null` | `public` | L23 |
| `constructor` | `FpdfPagelinkT(IntPtr ptr)` | `private` | L25 |
| `method` | `FpdfPagelinkT IHandle<FpdfPagelinkT>.SetToNull()` | `private` | L30 |

### `DotPdfium.Native.Pdfium.Structs.FpdfPageobjectmarkT`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfPageobjectmarkT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfPageobjectmarkT.cs#L8)

```csharp
internal  struct FpdfPageobjectmarkT
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L20 |
| `property` | `public static FpdfPageobjectmarkT Null` | `public` | L23 |
| `constructor` | `FpdfPageobjectmarkT(IntPtr ptr)` | `private` | L25 |
| `method` | `FpdfPageobjectmarkT IHandle<FpdfPageobjectmarkT>.SetToNull()` | `private` | L30 |

### `DotPdfium.Native.Pdfium.Structs.FpdfPageobjectT`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfPageobjectT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfPageobjectT.cs#L8)

```csharp
internal  struct FpdfPageobjectT
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L20 |
| `property` | `public static FpdfPageobjectT Null` | `public` | L23 |
| `constructor` | `FpdfPageobjectT(IntPtr ptr)` | `private` | L25 |
| `method` | `FpdfPageobjectT IHandle<FpdfPageobjectT>.SetToNull()` | `private` | L30 |

### `DotPdfium.Native.Pdfium.Structs.FpdfPagerangeT`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfPagerangeT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfPagerangeT.cs#L8)

```csharp
internal  struct FpdfPagerangeT
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L20 |
| `property` | `public static FpdfPagerangeT Null` | `public` | L23 |
| `constructor` | `FpdfPagerangeT(IntPtr ptr)` | `private` | L25 |
| `method` | `FpdfPagerangeT IHandle<FpdfPagerangeT>.SetToNull()` | `private` | L30 |

### `DotPdfium.Native.Pdfium.Structs.FpdfPageT`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfPageT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfPageT.cs#L8)

```csharp
internal  struct FpdfPageT
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L20 |
| `property` | `public static FpdfPageT Null` | `public` | L23 |
| `constructor` | `FpdfPageT(IntPtr ptr)` | `private` | L25 |
| `method` | `FpdfPageT IHandle<FpdfPageT>.SetToNull()` | `private` | L30 |

### `DotPdfium.Native.Pdfium.Structs.FpdfPathsegmentT`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfPathsegmentT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfPathsegmentT.cs#L8)

```csharp
internal  struct FpdfPathsegmentT
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L20 |
| `property` | `public static FpdfPathsegmentT Null` | `public` | L23 |
| `constructor` | `FpdfPathsegmentT(IntPtr ptr)` | `private` | L25 |
| `method` | `FpdfPathsegmentT IHandle<FpdfPathsegmentT>.SetToNull()` | `private` | L30 |

### `DotPdfium.Native.Pdfium.Structs.FpdfSchhandleT`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSchhandleT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSchhandleT.cs#L8)

```csharp
internal  struct FpdfSchhandleT
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L20 |
| `property` | `public static FpdfSchhandleT Null` | `public` | L23 |
| `constructor` | `FpdfSchhandleT(IntPtr ptr)` | `private` | L25 |
| `method` | `FpdfSchhandleT IHandle<FpdfSchhandleT>.SetToNull()` | `private` | L30 |

### `DotPdfium.Native.Pdfium.Structs.FpdfSignatureT`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSignatureT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSignatureT.cs#L8)

```csharp
internal  struct FpdfSignatureT
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L20 |
| `property` | `public static FpdfSignatureT Null` | `public` | L23 |
| `constructor` | `FpdfSignatureT(IntPtr ptr)` | `private` | L25 |
| `method` | `FpdfSignatureT IHandle<FpdfSignatureT>.SetToNull()` | `private` | L30 |

### `DotPdfium.Native.Pdfium.Structs.FpdfStructelementAttrT`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfStructelementAttrT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfStructelementAttrT.cs#L8)

```csharp
internal  struct FpdfStructelementAttrT
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L20 |
| `property` | `public static FpdfStructelementAttrT Null` | `public` | L23 |
| `constructor` | `FpdfStructelementAttrT(IntPtr ptr)` | `private` | L25 |
| `method` | `FpdfStructelementAttrT IHandle<FpdfStructelementAttrT>.SetToNull()` | `private` | L30 |

### `DotPdfium.Native.Pdfium.Structs.FpdfStructelementAttrValueT`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfStructelementAttrValueT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfStructelementAttrValueT.cs#L8)

```csharp
internal  struct FpdfStructelementAttrValueT
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L20 |
| `property` | `public static FpdfStructelementAttrValueT Null` | `public` | L23 |
| `constructor` | `FpdfStructelementAttrValueT(IntPtr ptr)` | `private` | L25 |
| `method` | `FpdfStructelementAttrValueT IHandle<FpdfStructelementAttrValueT>.SetToNull()` | `private` | L30 |

### `DotPdfium.Native.Pdfium.Structs.FpdfStructelementT`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfStructelementT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfStructelementT.cs#L8)

```csharp
internal  struct FpdfStructelementT
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L20 |
| `property` | `public static FpdfStructelementT Null` | `public` | L23 |
| `constructor` | `FpdfStructelementT(IntPtr ptr)` | `private` | L25 |
| `method` | `FpdfStructelementT IHandle<FpdfStructelementT>.SetToNull()` | `private` | L30 |

### `DotPdfium.Native.Pdfium.Structs.FpdfStructtreeT`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfStructtreeT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfStructtreeT.cs#L8)

```csharp
internal  struct FpdfStructtreeT
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L20 |
| `property` | `public static FpdfStructtreeT Null` | `public` | L23 |
| `constructor` | `FpdfStructtreeT(IntPtr ptr)` | `private` | L25 |
| `method` | `FpdfStructtreeT IHandle<FpdfStructtreeT>.SetToNull()` | `private` | L30 |

### `DotPdfium.Native.Pdfium.Structs.FpdfSysfontinfo`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs:L121`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs#L121)

```csharp
internal  class FpdfSysfontinfo
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `constructor` | `public FpdfSysfontinfo()` | `public` | L128 |
| `field` | `public  int Version` | `public` | L133 |
| `field` | `public  ReleaseFontsCallback Release` | `public` | L140 |
| `field` | `public  EnumFontsCallback EnumFonts` | `public` | L147 |
| `field` | `public  MapFontCallback MapFont` | `public` | L154 |
| `field` | `public  GetFontCallback GetFont` | `public` | L161 |
| `field` | `public  GetFontDataCallback GetFontData` | `public` | L168 |
| `field` | `public  GetFaceNameCallback GetFaceName` | `public` | L175 |
| `field` | `public  GetFontCharsetCallback GetFontCharset` | `public` | L182 |
| `field` | `public  DeleteFontCallback DeleteFont` | `public` | L189 |

### `DotPdfium.Native.Pdfium.Structs.FpdfTextpageT`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfTextpageT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfTextpageT.cs#L8)

```csharp
internal  struct FpdfTextpageT
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L20 |
| `property` | `public static FpdfTextpageT Null` | `public` | L23 |
| `constructor` | `FpdfTextpageT(IntPtr ptr)` | `private` | L25 |
| `method` | `FpdfTextpageT IHandle<FpdfTextpageT>.SetToNull()` | `private` | L30 |

### `DotPdfium.Native.Pdfium.Structs.FpdfXobjectT`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfXobjectT.cs:L8`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfXobjectT.cs#L8)

```csharp
internal  struct FpdfXobjectT
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  IntPtr _ptr` | `private` | L11 |
| `property` | `public bool IsNull` | `public` | L14 |
| `method` | `public override string ToString()` | `public` | L20 |
| `property` | `public static FpdfXobjectT Null` | `public` | L23 |
| `constructor` | `public FpdfXobjectT(IntPtr ptr)` | `public` | L29 |
| `method` | `FpdfXobjectT IHandle<FpdfXobjectT>.SetToNull()` | `private` | L34 |

### `DotPdfium.Native.Pdfium.Structs.FSMatrix`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FSMatrix.cs:L6`](src/DotPdfium.Core/Native/Pdfium/Structs/FSMatrix.cs#L6)

```csharp
internal  class FSMatrix
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `property` | `public float A` | `public` | L12 |
| `property` | `public float B` | `public` | L16 |
| `property` | `public float C` | `public` | L20 |
| `property` | `public float D` | `public` | L24 |
| `property` | `public float E` | `public` | L28 |
| `property` | `public float F` | `public` | L32 |
| `constructor` | `public FSMatrix(float a, float b, float c, float d, float e, float f)` | `public` | L43 |
| `method` | `public override string ToString()` | `public` | L57 |

### `DotPdfium.Native.Pdfium.Structs.FSPointF`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FSPointF.cs:L5`](src/DotPdfium.Core/Native/Pdfium/Structs/FSPointF.cs#L5)

```csharp
internal  class FSPointF
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `property` | `public float X` | `public` | L11 |
| `property` | `public float Y` | `public` | L15 |
| `constructor` | `public FSPointF()` | `public` | L20 |
| `constructor` | `public FSPointF(float x, float y)` | `public` | L27 |

### `DotPdfium.Native.Pdfium.Structs.FSQuadPointsF`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FSQuadPointsF.cs:L5`](src/DotPdfium.Core/Native/Pdfium/Structs/FSQuadPointsF.cs#L5)

```csharp
internal  class FSQuadPointsF
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `public  float X1` | `public` | L11 |
| `field` | `public  float Y1` | `public` | L15 |
| `field` | `public  float X2` | `public` | L19 |
| `field` | `public  float Y2` | `public` | L23 |
| `field` | `public  float X3` | `public` | L27 |
| `field` | `public  float Y3` | `public` | L31 |
| `field` | `public  float X4` | `public` | L35 |
| `field` | `public  float Y4` | `public` | L39 |

### `DotPdfium.Native.Pdfium.Structs.FSRectF`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FSRectF.cs:L5`](src/DotPdfium.Core/Native/Pdfium/Structs/FSRectF.cs#L5)

```csharp
internal  class FSRectF
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `property` | `public float Left` | `public` | L11 |
| `property` | `public float Top` | `public` | L15 |
| `property` | `public float Right` | `public` | L19 |
| `property` | `public float Bottom` | `public` | L23 |
| `constructor` | `public FSRectF(float left, float top, float right, float bottom)` | `public` | L32 |
| `constructor` | `public FSRectF()` | `public` | L43 |

### `DotPdfium.Native.Pdfium.Structs.FSSizeF`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FSSizeF.cs:L5`](src/DotPdfium.Core/Native/Pdfium/Structs/FSSizeF.cs#L5)

```csharp
internal  class FSSizeF
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `property` | `public float Width` | `public` | L11 |
| `property` | `public float Height` | `public` | L15 |
| `constructor` | `public FSSizeF()` | `public` | L20 |
| `constructor` | `public FSSizeF(float width, float height)` | `public` | L27 |

### `DotPdfium.Native.Pdfium.Structs.FuncIsDataAvail`
- **Visibility**: `internal` | **Kind**: `delegate` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FXFileAvail.cs:L9`](src/DotPdfium.Core/Native/Pdfium/Structs/FXFileAvail.cs#L9)

```csharp
internal  delegate FuncIsDataAvail
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate int FuncIsDataAvail(IntPtr FX_FILEAVAIL, long offset, long size);` | `internal` | L9 |

### `DotPdfium.Native.Pdfium.Structs.FuncNeedToPauseNow`
- **Visibility**: `internal` | **Kind**: `delegate` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/IFSdkPause.cs:L6`](src/DotPdfium.Core/Native/Pdfium/Structs/IFSdkPause.cs#L6)

```csharp
internal  delegate FuncNeedToPauseNow
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate int FuncNeedToPauseNow(IntPtr clientData);` | `internal` | L6 |

### `DotPdfium.Native.Pdfium.Structs.FXDownLoadHints`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FXDownLoadHints.cs:L5`](src/DotPdfium.Core/Native/Pdfium/Structs/FXDownLoadHints.cs#L5)

```csharp
internal  class FXDownLoadHints
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `public  int Version` | `public` | L12 |
| `field` | `public  ActionAddSegment AddSegment` | `public` | L32 |

### `DotPdfium.Native.Pdfium.Structs.FXFileAvail`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FXFileAvail.cs:L13`](src/DotPdfium.Core/Native/Pdfium/Structs/FXFileAvail.cs#L13)

```csharp
internal  class FXFileAvail
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `public  int Version` | `public` | L20 |
| `field` | `public  FuncIsDataAvail IsDataAvail` | `public` | L40 |

### `DotPdfium.Native.Pdfium.Structs.GetFaceNameCallback`
- **Visibility**: `internal` | **Kind**: `delegate` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs:L93`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs#L93)

```csharp
internal  delegate GetFaceNameCallback
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     //[CLSCompliant(false)]     internal delegate UIntPtr GetFaceNameCallback(         IntPtr pThis,         IntPtr hFont,         IntPtr buffer,         UIntPtr buf_size     );` | `internal` | L93 |

### `DotPdfium.Native.Pdfium.Structs.GetFontCallback`
- **Visibility**: `internal` | **Kind**: `delegate` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs:L61`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs#L61)

```csharp
internal  delegate GetFontCallback
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate IntPtr GetFontCallback(IntPtr pThis, IntPtr face);` | `internal` | L61 |

### `DotPdfium.Native.Pdfium.Structs.GetFontCharsetCallback`
- **Visibility**: `internal` | **Kind**: `delegate` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs:L109`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs#L109)

```csharp
internal  delegate GetFontCharsetCallback
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate int GetFontCharsetCallback(IntPtr pThis, IntPtr hFont);` | `internal` | L109 |

### `DotPdfium.Native.Pdfium.Structs.GetFontDataCallback`
- **Visibility**: `internal` | **Kind**: `delegate` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs:L74`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs#L74)

```csharp
internal  delegate GetFontDataCallback
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     //[CLSCompliant(false)]     internal delegate UIntPtr GetFontDataCallback(         IntPtr pThis,         IntPtr hFont,         uint table,         IntPtr buffer,         UIntPtr buf_size     );` | `internal` | L74 |

### `DotPdfium.Native.Pdfium.Structs.IFSdkPause`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/IFSdkPause.cs:L9`](src/DotPdfium.Core/Native/Pdfium/Structs/IFSdkPause.cs#L9)

```csharp
internal  class IFSdkPause
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `public  int Version` | `public` | L15 |
| `field` | `public  FuncNeedToPauseNow NeedToPauseNow` | `public` | L19 |
| `field` | `public  IntPtr User` | `public` | L23 |

### `DotPdfium.Native.Pdfium.Structs.MapFontCallback`
- **Visibility**: `internal` | **Kind**: `delegate` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs:L42`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs#L42)

```csharp
internal  delegate MapFontCallback
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate IntPtr MapFontCallback(         IntPtr pThis,         int weight,         int bItalic,         int charset,         int pitch_family,         IntPtr face,         IntPtr bExact     );` | `internal` | L42 |

### `DotPdfium.Native.Pdfium.Structs.MatrixExpansion`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FSMatrix.cs:L63`](src/DotPdfium.Core/Native/Pdfium/Structs/FSMatrix.cs#L63)

```csharp
internal static class MatrixExpansion
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `public static float[,] Add(this float[,] data, float[,] other)` | `public` | L71 |
| `method` | `public static float[,] Multiply(this float[,] data, float[,] other)` | `public` | L96 |
| `method` | `public static float[,] AsymmetricalMultiply(this float[,] data, float[,] other)` | `public` | L124 |

### `DotPdfium.Native.Pdfium.Structs.ReleaseCallback`
- **Visibility**: `internal` | **Kind**: `delegate` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L14`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L14)

```csharp
internal  delegate ReleaseCallback
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate void ReleaseCallback(         [MarshalAs(UnmanagedType.LPStruct)] FpdfFormFillInfo pThis     );` | `internal` | L14 |

### `DotPdfium.Native.Pdfium.Structs.ReleaseFontsCallback`
- **Visibility**: `internal` | **Kind**: `delegate` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs:L12`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfSysfontinfo.cs#L12)

```csharp
internal  delegate ReleaseFontsCallback
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate void ReleaseFontsCallback(IntPtr pThis);` | `internal` | L12 |

### `DotPdfium.Native.Pdfium.Structs.TimerCallback`
- **Visibility**: `internal` | **Kind**: `delegate` | **Source**: [`src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs:L77`](src/DotPdfium.Core/Native/Pdfium/Structs/FpdfFormFillInfo.cs#L77)

```csharp
internal  delegate TimerCallback
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `[UnmanagedFunctionPointer(CallingConvention.Cdecl)]     internal delegate void TimerCallback(int idEvent);` | `internal` | L77 |

### `DotPdfium.Native.Structs.DlInfo`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Native/Structs/DlInfo.cs:L19`](src/DotPdfium.Core/Native/Structs/DlInfo.cs#L19)

```csharp
internal  class DlInfo
```

| Member Type | Declaration Signature | Visibility | Line |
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
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Structs/FileMapProtection.cs:L5`](src/DotPdfium.Core/Native/Structs/FileMapProtection.cs#L5)

```csharp
internal  enum FileMapProtection
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `PageReadonly = 0x02` | `internal` | L11 |
| `enum-member` | `PageReadWrite = 0x04` | `internal` | L15 |
| `enum-member` | `PageWriteCopy = 0x08` | `internal` | L19 |
| `enum-member` | `PageExecuteRead = 0x20` | `internal` | L23 |
| `enum-member` | `PageExecuteReadWrite = 0x40` | `internal` | L27 |
| `enum-member` | `SectionCommit = 0x8000000` | `internal` | L31 |
| `enum-member` | `SectionImage = 0x1000000` | `internal` | L35 |
| `enum-member` | `SectionNoCache = 0x10000000` | `internal` | L39 |
| `enum-member` | `SectionReserve = 0x4000000` | `internal` | L43 |

### `DotPdfium.Native.Structs.HitTestValues`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Core/Native/Structs/HitTestValues.cs:L3`](src/DotPdfium.Core/Native/Structs/HitTestValues.cs#L3)

```csharp
internal  enum HitTestValues
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `HTERROR = -2` | `internal` | L8 |
| `enum-member` | `HTTRANSPARENT = -1` | `internal` | L12 |
| `enum-member` | `HTNOWHERE = 0` | `internal` | L16 |
| `enum-member` | `HTCLIENT = 1` | `internal` | L20 |
| `enum-member` | `HTCAPTION = 2` | `internal` | L24 |
| `enum-member` | `HTSYSMENU = 3` | `internal` | L28 |
| `enum-member` | `HTGROWBOX = 4` | `internal` | L32 |
| `enum-member` | `HTMENU = 5` | `internal` | L36 |
| `enum-member` | `HTHSCROLL = 6` | `internal` | L40 |
| `enum-member` | `HTVSCROLL = 7` | `internal` | L44 |
| `enum-member` | `HTMINBUTTON = 8` | `internal` | L48 |
| `enum-member` | `HTMAXBUTTON = 9` | `internal` | L52 |
| `enum-member` | `HTLEFT = 10` | `internal` | L56 |
| `enum-member` | `HTRIGHT = 11` | `internal` | L60 |
| `enum-member` | `HTTOP = 12` | `internal` | L64 |
| `enum-member` | `HTTOPLEFT = 13` | `internal` | L68 |
| `enum-member` | `HTTOPRIGHT = 14` | `internal` | L72 |
| `enum-member` | `HTBOTTOM = 15` | `internal` | L76 |
| `enum-member` | `HTBOTTOMLEFT = 16` | `internal` | L80 |
| `enum-member` | `HTBOTTOMRIGHT = 17` | `internal` | L84 |
| `enum-member` | `HTBORDER = 18` | `internal` | L88 |
| `enum-member` | `HTOBJECT = 19` | `internal` | L92 |
| `enum-member` | `HTCLOSE = 20` | `internal` | L96 |
| `enum-member` | `HTHELP = 21` | `internal` | L100 |

### `DotPdfium.Native.Structs.LPoint`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Native/Structs/LPoint.cs:L5`](src/DotPdfium.Core/Native/Structs/LPoint.cs#L5)

```csharp
internal  struct LPoint
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `public  int X` | `public` | L11 |
| `field` | `public  int Y` | `public` | L15 |

### `DotPdfium.Native.Structs.Util`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Native/Structs/Util.cs:L5`](src/DotPdfium.Core/Native/Structs/Util.cs#L5)

```csharp
internal static class Util
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `private static int LOWORD(int n)` | `private` | L7 |
| `method` | `public static int LOWORD(IntPtr n)` | `public` | L17 |

### `DotPdfium.Native.Structs.XForm`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Native/Structs/XForm.cs:L5`](src/DotPdfium.Core/Native/Structs/XForm.cs#L5)

```csharp
internal  struct XForm
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `public  float eM11` | `public` | L11 |
| `field` | `public  float eM12` | `public` | L15 |
| `field` | `public  float eM21` | `public` | L19 |
| `field` | `public  float eM22` | `public` | L23 |
| `field` | `public  float eDx` | `public` | L27 |
| `field` | `public  float eDy` | `public` | L31 |

### `DotPdfium.Rendering.PdfPageRenderer`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Rendering/PdfPageRenderer.cs:L16`](src/DotPdfium.Core/Rendering/PdfPageRenderer.cs#L16)

```csharp
internal sealed class PdfPageRenderer
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private readonly PdfPage _page` | `private` | L18 |
| `constructor` | `internal PdfPageRenderer(PdfPage page)` | `internal` | L20 |
| `method` | `public int GetRenderBufferSize(int width, int height)` | `public` | L31 |
| `method` | `public unsafe PdfRenderBufferInfo RenderToBuffer(             byte[] destination,             int width,             int height,             PdfRotation rotation = PdfRotation.Rotate0,             PdfRenderFlags flags = PdfRenderFlags.Annotations)` | `public` | L46 |
| `method` | `public unsafe PdfRenderBufferInfo RenderToBuffer(byte[] destination, PdfRenderOptions options)` | `public` | L74 |
| `method` | `public Stream RenderStream(             int width,             int height,             float dpiX = 72f,             float dpiY = 72f,             PdfRotation rotation = PdfRotation.Rotate0,             PdfRenderFlags flags = PdfRenderFlags.Annotations)` | `public` | L160 |
| `method` | `public Stream RenderStream(PdfRenderOptions options)` | `public` | L203 |
| `method` | `private PdfRenderBufferInfo RenderToBufferCore(             IntPtr destination,             int pixelWidth,             int pixelHeight,             int offsetX,             int offsetY,             int renderWidth,             int renderHeight,             PdfRotation rotation,             PdfRenderFlags flags,             PdfColor backgroundColor)` | `private` | L233 |
| `method` | `private static void ValidateDimensions(int width, int height)` | `private` | L272 |

### `DotPdfium.Wrapper.AnnotData`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PageLink.cs:L7`](src/DotPdfium.Core/Wrapper/PageLink.cs#L7)

```csharp
internal  class AnnotData
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `property` | `public string Author` | `public` | L12 |
| `property` | `public string Content` | `public` | L16 |
| `property` | `public PdfColor BackColor` | `public` | L20 |
| `property` | `public string FontName` | `public` | L24 |
| `property` | `public double FontSize` | `public` | L28 |

### `DotPdfium.Wrapper.FpdfPageCollection`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PdfPage.cs:L23`](src/DotPdfium.Core/Wrapper/PdfPage.cs#L23)

```csharp
internal  class FpdfPageCollection
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private readonly PdfDocument _doc` | `private` | L25 |
| `field` | `private readonly List<PdfPage> _pages` | `private` | L26 |
| `constructor` | `internal FpdfPageCollection(PdfDocument doc)` | `internal` | L28 |
| `property` | `public int Count` | `public` | L42 |
| `indexer` | `public PdfPage this[int index]` | `public` | L48 |
| `method` | `public IEnumerator<PdfPage> GetEnumerator()` | `public` | L79 |
| `method` | `IEnumerator<PdfPage> IEnumerable<PdfPage>.GetEnumerator()` | `private` | L85 |
| `indexer` | `IPdfPage IPdfPageCollection.this[int index]` | `private` | L87 |
| `method` | `IEnumerator<IPdfPage> IEnumerable<IPdfPage>.GetEnumerator()` | `private` | L89 |
| `method` | `IEnumerator IEnumerable.GetEnumerator()` | `private` | L95 |
| `method` | `public bool Insert(int index, PdfDocument sourceDocument, params int[] srcPageIndices)` | `public` | L104 |
| `method` | `public bool Add(PdfDocument sourceDocument, params int[] srcPageIndices)` | `public` | L148 |
| `method` | `public PdfPage Insert(int index, double width, double height)` | `public` | L156 |
| `method` | `public PdfPage Add(double width, double height)` | `public` | L179 |
| `method` | `public void RemoveAt(int index)` | `public` | L187 |
| `method` | `public void Remove(PdfPage page)` | `public` | L207 |
| `method` | `public void Move(int sourceIndex, int destinationIndex)` | `public` | L219 |
| `method` | `public void Clear()` | `public` | L247 |
| `method` | `bool IPdfPageCollection.Insert(int index, IPdfDocument sourceDocument, params int[] sourcePageIndices)` | `private` | L254 |
| `method` | `bool IPdfPageCollection.Add(IPdfDocument sourceDocument, params int[] sourcePageIndices)` | `private` | L264 |
| `method` | `IPdfPage IPdfPageCollection.Insert(int index, double width, double height)` | `private` | L269 |
| `method` | `IPdfPage IPdfPageCollection.Add(double width, double height)` | `private` | L271 |
| `method` | `void IPdfPageCollection.Remove(IPdfPage page)` | `private` | L273 |
| `method` | `public void Dispose()` | `public` | L283 |

### `DotPdfium.Wrapper.Information`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/Information.cs:L8`](src/DotPdfium.Core/Wrapper/Information.cs#L8)

```csharp
internal  class Information
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `property` | `public string Author` | `public` | L13 |
| `property` | `public string Creator` | `public` | L17 |
| `property` | `public DateTime? CreationDate` | `public` | L21 |
| `property` | `public string Keywords` | `public` | L25 |
| `property` | `public DateTime? ModificationDate` | `public` | L29 |
| `property` | `public string Producer` | `public` | L33 |
| `property` | `public string Subject` | `public` | L37 |
| `property` | `public string Title` | `public` | L41 |
| `property` | `public string FileVersion` | `public` | L45 |

### `DotPdfium.Wrapper.PageLink`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PageLink.cs:L34`](src/DotPdfium.Core/Wrapper/PageLink.cs#L34)

```csharp
internal  class PageLink
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `property` | `public PdfAnnotSubtypes Subtypes` | `public` | L39 |
| `property` | `public PdfRectangle Bounds` | `public` | L44 |
| `property` | `public int? TargetPage` | `public` | L49 |
| `property` | `public int? DestinationPageIndex` | `public` | L54 |
| `property` | `public PdfAnnotationType AnnotationType` | `public` | L59 |
| `property` | `public string Uri` | `public` | L64 |
| `property` | `public string Content` | `public` | L69 |
| `property` | `public string Author` | `public` | L74 |
| `property` | `public AnnotData LightAnnot` | `public` | L79 |
| `constructor` | `public PageLink(             PdfAnnotSubtypes subtypes,             PdfRectangle bounds,             int? targetPage,             string uri,             AnnotData lightAnnot         )` | `public` | L89 |

### `DotPdfium.Wrapper.PageLinks`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PageLinks.cs:L10`](src/DotPdfium.Core/Wrapper/PageLinks.cs#L10)

```csharp
internal  class PageLinks
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `property` | `public IList<PageLink> Links` | `public` | L15 |
| `constructor` | `public PageLinks(IList<PageLink> links)` | `public` | L21 |

### `DotPdfium.Wrapper.PagePoint`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Wrapper/PagePoint.cs:L6`](src/DotPdfium.Core/Wrapper/PagePoint.cs#L6)

```csharp
internal  struct PagePoint
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `public static readonly PagePoint Empty` | `public` | L11 |
| `field` | `private readonly int _page` | `private` | L13 |
| `property` | `public int Page` | `public` | L18 |
| `property` | `public PdfPoint Location` | `public` | L23 |
| `property` | `public bool IsValid` | `public` | L28 |
| `constructor` | `public PagePoint(int page, PdfPoint location)` | `public` | L35 |
| `method` | `public bool Equals(PagePoint other)` | `public` | L46 |
| `method` | `public override bool Equals(object obj)` | `public` | L53 |
| `method` | `public override int GetHashCode()` | `public` | L59 |
| `operator` | `public static bool operator ==(PagePoint left, PagePoint right)` | `public` | L73 |
| `operator` | `public static bool operator !=(PagePoint left, PagePoint right)` | `public` | L80 |

### `DotPdfium.Wrapper.PageRectangle`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Wrapper/PageRectangle.cs:L6`](src/DotPdfium.Core/Wrapper/PageRectangle.cs#L6)

```csharp
internal  struct PageRectangle
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `public static readonly PageRectangle Empty` | `public` | L11 |
| `field` | `private readonly int _page` | `private` | L13 |
| `property` | `public int Page` | `public` | L18 |
| `property` | `public PdfRectangle Bounds` | `public` | L23 |
| `property` | `public bool IsValid` | `public` | L28 |
| `constructor` | `public PageRectangle(int page, PdfRectangle bounds)` | `public` | L35 |
| `method` | `public bool Equals(PageRectangle other)` | `public` | L46 |
| `method` | `public override bool Equals(object obj)` | `public` | L53 |
| `method` | `public override int GetHashCode()` | `public` | L59 |
| `operator` | `public static bool operator ==(PageRectangle left, PageRectangle right)` | `public` | L73 |
| `operator` | `public static bool operator !=(PageRectangle left, PageRectangle right)` | `public` | L80 |

### `DotPdfium.Wrapper.PageTextSpan`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Core/Wrapper/PageTextSpan.cs:L5`](src/DotPdfium.Core/Wrapper/PageTextSpan.cs#L5)

```csharp
internal  struct PageTextSpan
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `property` | `public int Page` | `public` | L10 |
| `property` | `public int Offset` | `public` | L14 |
| `property` | `public int Length` | `public` | L18 |
| `constructor` | `public PageTextSpan(int page, int offset, int length)` | `public` | L26 |
| `method` | `public bool Equals(PageTextSpan other)` | `public` | L38 |
| `method` | `public override bool Equals(object obj)` | `public` | L48 |
| `method` | `public override int GetHashCode()` | `public` | L57 |
| `operator` | `public static bool operator ==(PageTextSpan left, PageTextSpan right)` | `public` | L74 |
| `operator` | `public static bool operator !=(PageTextSpan left, PageTextSpan right)` | `public` | L85 |

### `DotPdfium.Wrapper.PdfAction`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PdfAction.cs:L9`](src/DotPdfium.Core/Wrapper/PdfAction.cs#L9)

```csharp
internal  class PdfAction
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `internal static PdfAction Load(FpdfActionT handle)` | `internal` | L11 |
| `constructor` | `PdfAction(FpdfActionT handle)             : base(handle)` | `private` | L16 |
| `property` | `public bool IsNull` | `public` | L22 |
| `method` | `public PdfActionTypes GetActionType()` | `public` | L28 |
| `method` | `public string GetFilePath()` | `public` | L37 |

### `DotPdfium.Wrapper.PdfAnnotation`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PdfAnnotation.cs:L13`](src/DotPdfium.Core/Wrapper/PdfAnnotation.cs#L13)

```csharp
internal  class PdfAnnotation
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private readonly PdfPage _page` | `private` | L15 |
| `method` | `internal static PdfAnnotation Load(PdfPage page, FpdfAnnotationT handle)` | `internal` | L17 |
| `method` | `internal static PdfAnnotation Load(FpdfAnnotationT handle)` | `internal` | L22 |
| `constructor` | `internal PdfAnnotation(PdfPage page, FpdfAnnotationT handle)             : base(handle)` | `internal` | L27 |
| `constructor` | `internal PdfAnnotation(FpdfAnnotationT handle)             : base(handle)` | `internal` | L33 |
| `property` | `public int Index` | `public` | L39 |
| `property` | `PdfAnnotationType IPdfAnnotation.Subtype` | `private` | L41 |
| `property` | `public PdfRectangle Bounds` | `public` | L46 |
| `property` | `public string Contents` | `public` | L59 |
| `property` | `public string Author` | `public` | L68 |
| `property` | `public string ModificationDate` | `public` | L77 |
| `property` | `public DotPdfium.Models.PdfColor Color` | `public` | L82 |
| `property` | `DotPdfium.Models.PdfColor IPdfAnnotation.Color` | `private` | L97 |
| `property` | `public IPdfPage Page` | `public` | L106 |
| `property` | `public bool IsNull` | `public` | L111 |
| `method` | `public bool GetFontColor(PdfFormHandle formHandle, out PdfColor color)` | `public` | L116 |
| `method` | `public bool SetFontColor(PdfFormHandle formHandle, PdfColor color)` | `public` | L135 |
| `method` | `public bool SetFormFieldFlags(PdfFormHandle formHandle, int flags)` | `public` | L145 |
| `property` | `public int Count` | `public` | L156 |
| `property` | `public PdfAnnotSubtypes Subtype` | `public` | L165 |
| `property` | `public FSRectF Rect` | `public` | L174 |
| `property` | `public PdfAnnotFlag Flags` | `public` | L191 |
| `property` | `public bool HasAttachmentPoints` | `public` | L201 |
| `property` | `public long AttachmentPointsCount` | `public` | L210 |
| `method` | `public bool IsSupportedSubtype(PdfAnnotSubtypes subtype)` | `public` | L220 |
| `method` | `public bool AnnotIsObjectSupportedSubtype(PdfAnnotSubtypes subtype)` | `public` | L230 |
| `method` | `public int UpdateObject(PdfPageobject obj)` | `public` | L240 |
| `method` | `public int AddInkStroke(FSPointF points, long point_count)` | `public` | L251 |
| `method` | `public int RemoveInkList()` | `public` | L260 |
| `method` | `public int AppendObject(PdfPageobject obj)` | `public` | L270 |
| `method` | `public PdfPageobject GetObject(int index)` | `public` | L288 |
| `method` | `public int RemoveObject(int index)` | `public` | L298 |
| `method` | `public bool SetColor(PdfAnnotColorType type, int R, int G, int B, int A)` | `public` | L312 |
| `method` | `public PdfColor GetColor(PdfAnnotColorType type)` | `public` | L326 |
| `method` | `public bool SetAttachmentPoints(long quad_index, FSQuadPointsF quad_points)` | `public` | L345 |
| `method` | `public bool AppendAttachmentPoints(FSQuadPointsF quad_points)` | `public` | L359 |
| `method` | `public bool GetAttachmentPoints(long quad_index, FSQuadPointsF quad_points)` | `public` | L370 |
| `method` | `public bool SetRect(FSRectF rect)` | `public` | L384 |
| `method` | `public FSRectF GetRect()` | `public` | L393 |
| `method` | `public int GetVertices(FSPointF buffer, int length)` | `public` | L409 |
| `method` | `public int GetInkListCount()` | `public` | L418 |
| `method` | `public int GetInkListPath(int path_index, FSPointF buffer, int length)` | `public` | L430 |
| `method` | `public bool GetLine(FSPointF start, FSPointF end)` | `public` | L441 |
| `method` | `public bool SetBorder(float horizontal_radius, float vertical_radius, float border_width)` | `public` | L453 |
| `method` | `public bool GetBorder(             out float horizontal_radius,             out float vertical_radius,             out float border_width         )` | `public` | L470 |
| `method` | `public bool HasKey(string key)` | `public` | L489 |
| `method` | `public PdfObjectTypes GetValueType(string key)` | `public` | L499 |
| `method` | `public bool SetStringValue(string key, string value)` | `public` | L510 |
| `method` | `public string GetStringValue(string key)` | `public` | L520 |
| `method` | `public float GetNumberValue(string key)` | `public` | L531 |
| `method` | `public bool SetAP(int appearanceMode, string value)` | `public` | L547 |
| `method` | `public string GetAP(PdfAppearanceStreamModes appearanceMode)` | `public` | L557 |
| `method` | `public PdfAnnotation GetLinkedAnnot(string key)` | `public` | L567 |
| `method` | `public PdfAnnotFlag GetFlags()` | `public` | L576 |
| `method` | `public bool SetFlags(PdfAnnotFlag flags)` | `public` | L586 |
| `method` | `public PdfLink GetLink()` | `public` | L595 |
| `property` | `public string Uri` | `public` | L603 |
| `method` | `public bool SetUri(string uri)` | `public` | L625 |
| `method` | `public bool SetURI(string uri)` | `public` | L632 |
| `method` | `protected override void Dispose(bool disposing)` | `protected` | L641 |

### `DotPdfium.Wrapper.PdfAttachment`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PdfAttachment.cs:L10`](src/DotPdfium.Core/Wrapper/PdfAttachment.cs#L10)

```csharp
internal  class PdfAttachment
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `constructor` | `internal PdfAttachment(FpdfAttachmentT handle)             : base(handle)` | `internal` | L12 |
| `property` | `public bool IsNull` | `public` | L18 |
| `property` | `public string Name` | `public` | L23 |
| `property` | `public string AFRelationship` | `public` | L28 |
| `property` | `public string Description` | `public` | L33 |
| `property` | `public string Subtype` | `public` | L42 |
| `method` | `public byte[] GetData()` | `public` | L47 |
| `method` | `public Stream OpenRead()` | `public` | L57 |
| `method` | `public void Save(string filePath)` | `public` | L66 |
| `method` | `public bool HasKey(string key)` | `public` | L81 |
| `method` | `public int GetValueType(string key)` | `public` | L89 |
| `method` | `public bool SetStringValue(string key, string value)` | `public` | L97 |
| `method` | `public string GetStringValue(string key)` | `public` | L105 |

### `DotPdfium.Wrapper.PdfAvail`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PdfAvail.cs:L12`](src/DotPdfium.Core/Wrapper/PdfAvail.cs#L12)

```csharp
internal  class PdfAvail
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `internal static PdfAvail Load(FpdfAvailT handle)` | `internal` | L14 |
| `constructor` | `PdfAvail(FpdfAvailT handle)             : base(handle)` | `private` | L19 |
| `property` | `public bool IsNull` | `public` | L25 |
| `method` | `public static PdfAvail Create(FXFileAvail file_avail, FPDF_FILEACCESS file)` | `public` | L33 |
| `method` | `public PdfData FPDFAvailIsDocAvail(FXDownLoadHints hints)` | `public` | L44 |
| `method` | `public PdfDocument FPDFAvailGetDocument(string password)` | `public` | L55 |
| `method` | `public PdfData IsPageAvail(int page_index, FXDownLoadHints hints)` | `public` | L67 |
| `method` | `public PdfForm IsFormAvail(FXDownLoadHints hints)` | `public` | L78 |
| `method` | `public PdfLine IsLinearized()` | `public` | L88 |
| `method` | `protected override void Dispose(bool disposing)` | `protected` | L97 |

### `DotPdfium.Wrapper.PdfBitmap`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PdfBitmap.cs:L11`](src/DotPdfium.Core/Wrapper/PdfBitmap.cs#L11)

```csharp
internal  class PdfBitmap
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `internal static PdfBitmap Load(FpdfBitmapT handle)` | `internal` | L13 |
| `constructor` | `PdfBitmap(FpdfBitmapT handle)             : base(handle)` | `private` | L18 |
| `property` | `public bool IsNull` | `public` | L24 |
| `property` | `public IntPtr Scan0` | `public` | L30 |
| `property` | `public int Width` | `public` | L38 |
| `property` | `public int Height` | `public` | L46 |
| `property` | `public int Stride` | `public` | L55 |
| `property` | `public PdfBitmapFormats Format` | `public` | L64 |
| `property` | `public int BytesPerPixel` | `public` | L71 |
| `constructor` | `public PdfBitmap(int width, int height, bool hasAlpha)             : this(NativeMethods.FPDFBitmapCreate(width, height, hasAlpha ? 1 : 0))` | `public` | L79 |
| `constructor` | `public PdfBitmap(             int width,             int height,             PdfBitmapFormats format,             IntPtr first_scan,             int stride         )             : this(                 NativeMethods.FPDFBitmapCreateEx(width, height, format.ToInt(), first_scan, stride)             )` | `public` | L90 |
| `method` | `public void FillRect(int left, int top, int width, int height, int argb)` | `public` | L109 |
| `method` | `public Stream AsStream(double dpiX = 96, double dpiY = 96)` | `public` | L120 |
| `method` | `private int GetBytesPerPixel(PdfBitmapFormats format)` | `private` | L131 |
| `method` | `protected override void Dispose(bool disposing)` | `protected` | L151 |

### `DotPdfium.Wrapper.PdfBitmapStream`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PdfBitmapStream.cs:L8`](src/DotPdfium.Core/Wrapper/PdfBitmapStream.cs#L8)

```csharp
internal sealed class PdfBitmapStream
```

| Member Type | Declaration Signature | Visibility | Line |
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
| `property` | `public override bool CanRead` | `public` | L29 |
| `property` | `public override bool CanSeek` | `public` | L34 |
| `property` | `public override bool CanWrite` | `public` | L39 |
| `property` | `public override long Length` | `public` | L44 |
| `property` | `public override long Position` | `public` | L49 |
| `constructor` | `public PdfBitmapStream(PdfBitmap bitmap, double dpiX, double dpiY)` | `public` | L61 |
| `method` | `private static byte[] GetHeader(uint fileSize, PdfBitmap bitmap, double dpiX, double dpiY)` | `private` | L78 |
| `method` | `public override void Flush()` | `public` | L115 |
| `method` | `public override int Read(byte[] buffer, int offset, int count)` | `public` | L124 |
| `method` | `public override long Seek(long offset, SeekOrigin origin)` | `public` | L187 |
| `method` | `public override void SetLength(long value)` | `public` | L206 |
| `method` | `public override void Write(byte[] buffer, int offset, int count)` | `public` | L214 |

### `DotPdfium.Wrapper.PdfBookmark`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PdfBookmark.cs:L71`](src/DotPdfium.Core/Wrapper/PdfBookmark.cs#L71)

```csharp
internal  class PdfBookmark
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  PdfDocument _doc` | `private` | L73 |
| `property` | `public bool IsNull` | `public` | L77 |
| `property` | `public static PdfBookmark Null` | `public` | L81 |
| `method` | `internal static PdfBookmark Load(PdfDocument doc, FpdfBookmarkT handle)` | `internal` | L83 |
| `constructor` | `PdfBookmark(PdfDocument doc, FpdfBookmarkT handle)             : base(handle)` | `private` | L88 |
| `property` | `public string Title` | `public` | L101 |
| `property` | `public int PageIndex` | `public` | L105 |
| `property` | `public PdfColor? Color` | `public` | L110 |
| `property` | `public int Style` | `public` | L125 |
| `property` | `public PdfBookmarkCollection Children` | `public` | L130 |
| `property` | `IEnumerable<IPdfBookmark> IPdfBookmark.Children` | `private` | L132 |
| `method` | `public override string ToString()` | `public` | L139 |
| `method` | `public string GetTitle()` | `public` | L149 |
| `method` | `public int GetCount()` | `public` | L158 |
| `method` | `public PdfAction GetAction()` | `public` | L167 |

### `DotPdfium.Wrapper.PdfBookmarkCollection`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PdfBookmark.cs:L12`](src/DotPdfium.Core/Wrapper/PdfBookmark.cs#L12)

```csharp
internal  class PdfBookmarkCollection
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  PdfDocument _doc` | `private` | L14 |
| `indexer` | `IPdfBookmark IPdfBookmarkCollection.this[int index]` | `private` | L16 |
| `method` | `IEnumerator<IPdfBookmark> IEnumerable<IPdfBookmark>.GetEnumerator()` | `private` | L18 |
| `constructor` | `internal PdfBookmarkCollection(PdfDocument doc)` | `internal` | L24 |
| `method` | `public void LoadBookmarks(PdfBookmarkCollection bookmarks, PdfBookmark bookmark)` | `public` | L34 |
| `method` | `private PdfBookmark LoadBookmark(PdfBookmark bookmark)` | `private` | L43 |
| `method` | `private string GetBookmarkTitle(PdfBookmark bookmark)` | `private` | L54 |
| `method` | `private int GetBookmarkPageIndex(PdfBookmark bookmark)` | `private` | L62 |

### `DotPdfium.Wrapper.PdfClippath`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PdfClippath.cs:L7`](src/DotPdfium.Core/Wrapper/PdfClippath.cs#L7)

```csharp
internal  class PdfClippath
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `internal static PdfClippath Load(FpdfClippathT handle)` | `internal` | L9 |
| `constructor` | `PdfClippath(FpdfClippathT handle)             : base(handle)` | `private` | L14 |
| `property` | `public bool IsNull` | `public` | L20 |
| `property` | `public int Count` | `public` | L26 |
| `method` | `public int SegmentsPathCount(int path_index)` | `public` | L36 |
| `method` | `public PdfPathsegment GetSegmentPath(int path_index, int segment_index)` | `public` | L47 |
| `method` | `public PdfClippath Create(float left, float bottom, float right, float top)` | `public` | L63 |
| `method` | `protected override void Dispose(bool disposing)` | `protected` | L72 |

### `DotPdfium.Wrapper.PdfDest`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PdfDest.cs:L9`](src/DotPdfium.Core/Wrapper/PdfDest.cs#L9)

```csharp
internal  class PdfDest
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `internal static PdfDest Load(FpdfDestT handle)` | `internal` | L11 |
| `constructor` | `PdfDest(FpdfDestT handle)             : base(handle)` | `private` | L16 |
| `property` | `public bool IsNull` | `public` | L22 |
| `method` | `public PdfDestView GetDestView(out int pNumParams, out float pParams)` | `public` | L30 |
| `method` | `public bool GetLocationInPage(             out int hasXVal,             out int hasYVal,             out int hasZoomVal,             out float x,             out float y,             out float zoom         )` | `public` | L47 |

### `DotPdfium.Wrapper.PdfDocument`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PdfDocument.cs:L25`](src/DotPdfium.Core/Wrapper/PdfDocument.cs#L25)

```csharp
internal  class PdfDocument
```

| Member Type | Declaration Signature | Visibility | Line |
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
| `property` | `public FpdfPageCollection Pages` | `public` | L174 |
| `property` | `IPdfPageCollection IPdfDocument.Pages` | `private` | L176 |
| `property` | `IPdfMetadata IPdfDocument.Metadata` | `private` | L177 |
| `property` | `IPdfBookmarkCollection IPdfDocument.Bookmarks` | `private` | L178 |
| `field` | `private  IPdfAttachmentCollection _attachments` | `private` | L180 |
| `property` | `public IPdfAttachmentCollection Attachments` | `public` | L184 |
| `property` | `IPdfAttachmentCollection IPdfDocument.Attachments` | `private` | L185 |
| `field` | `private  IPdfForm _formInterface` | `private` | L187 |
| `property` | `public IPdfForm Form` | `public` | L191 |
| `property` | `IPdfForm IPdfDocument.Form` | `private` | L192 |
| `property` | `IPdfSearchService IPdfDocument.Search` | `private` | L194 |
| `field` | `private  IPdfDocumentEditor _editor` | `private` | L196 |
| `property` | `public IPdfDocumentEditor Editor` | `public` | L200 |
| `property` | `public IPdfFontService FontService` | `public` | L205 |
| `property` | `IPdfFontService IPdfDocument.FontService` | `private` | L206 |
| `method` | `public IPdfFont FindFontSupportingText(string text, string preferredFontName = null)` | `public` | L214 |
| `method` | `public IPdfFont LoadFont(byte[] fontData, PdfFontType fontType = PdfFontType.TrueType, bool embed = true)` | `public` | L226 |
| `method` | `public IPdfFont LoadStandardFont(string fontName)` | `public` | L246 |
| `method` | `IPdfPage IPdfDocument.GetPage(int index)` | `private` | L251 |
| `property` | `FpdfDocumentT IPdfiumDocumentInternal.DocumentHandle` | `private` | L253 |
| `property` | `IntPtr IPdfiumDocumentInternal.FormHandlePtr` | `private` | L254 |
| `method` | `void IPdfiumDocumentInternal.DrawForm(IntPtr bitmapHandle, IPdfPage page, int startX, int startY, int sizeX, int sizeY, PdfRotation rotation, PdfRenderFlags flags)` | `private` | L255 |
| `property` | `public PdfFont FontT` | `public` | L266 |
| `property` | `public PdfFormHandle PdfForm` | `public` | L270 |
| `method` | `internal static PdfDocument Load(FpdfDocumentT handle)` | `internal` | L275 |
| `constructor` | `PdfDocument(FpdfDocumentT handle)             : base(handle)` | `private` | L280 |
| `property` | `public bool IsNull` | `public` | L293 |
| `method` | `public static PdfDocument Load(byte[] buffer, int size = -1, string password = null)` | `public` | L302 |
| `method` | `public static PdfDocument Load(byte[] buffer, PdfOpenOptions options)` | `public` | L325 |
| `method` | `public static PdfDocument Load(string path, string password = null)` | `public` | L337 |
| `method` | `public static PdfDocument Load(string path, PdfOpenOptions options)` | `public` | L356 |
| `method` | `public static PdfDocument Load(Stream stream, string password = null, bool leaveOpen = false)` | `public` | L367 |
| `method` | `public static PdfDocument Load(Stream stream, PdfOpenOptions options)` | `public` | L383 |
| `constructor` | `PdfDocument(Stream stream, string password, bool leaveOpen = false)` | `private` | L405 |
| `constructor` | `PdfDocument(byte[] buffer, int size, string password)` | `private` | L431 |
| `constructor` | `PdfDocument(string path, string password)` | `private` | L442 |
| `method` | `private static void ThrowDocumentOpenError(string password = null, string filePath = null)` | `private` | L453 |
| `method` | `private void Initialize(FpdfDocumentT handle)` | `private` | L479 |
| `method` | `public static PdfDocument CreateNew()` | `public` | L503 |
| `method` | `public void LoadFont(             string fontPath,             PdfFontTypes fontTypes = PdfFontTypes.TrueType,             bool isVerification = false         )` | `public` | L517 |
| `method` | `public void LoadFont(PdfFont font)` | `public` | L561 |
| `method` | `public List<PdfFont> GetFonts()` | `public` | L572 |
| `property` | `public int Permissions` | `public` | L591 |
| `property` | `public bool HasValidCrossReferenceTable` | `public` | L596 |
| `method` | `public void Save(string path)` | `public` | L602 |
| `method` | `public void Save(string path, PdfSaveFlags flags, int fileVersion = 0)` | `public` | L610 |
| `method` | `public void Save(Stream stream)` | `public` | L625 |
| `method` | `public void Save(Stream stream, PdfSaveFlags flags, int fileVersion = 0)` | `public` | L633 |
| `method` | `public void DeletePage(int page)` | `public` | L646 |
| `method` | `public void RotatePage(int page, PdfRotation rotation)` | `public` | L656 |
| `method` | `public int GetCharacterIndexAtPosition(             int pageIndex,             PdfPoint location,             double xTolerance,             double yTolerance         )` | `public` | L669 |
| `method` | `public bool GetWordAtPosition(             int pageIndex,             PdfPoint location,             double xTolerance,             double yTolerance,             out PageTextSpan span         )` | `public` | L683 |
| `method` | `internal FpdfDocumentT LoadDocument(string path, string password)` | `internal` | L703 |
| `method` | `internal FpdfDocumentT LoadCustomDocument(Stream stream, string password, int id)` | `internal` | L716 |
| `method` | `internal FpdfDocumentT LoadMemDocument(             [MarshalAs(UnmanagedType.LPArray)] byte[] data_buf,             int size,             string password         )` | `internal` | L729 |
| `property` | `public int PageCount` | `public` | L749 |
| `method` | `public bool SaveAsCopy(Stream pFileWrite, PdfSaveFlags flags, int fileVersion = 0)` | `public` | L762 |
| `method` | `internal PdfPage CreateNewPage(int page_index, double width, double height)` | `internal` | L775 |
| `method` | `internal PdfPage LoadPage(int page_index)` | `internal` | L790 |
| `method` | `internal void PageDelete(int page_index)` | `internal` | L804 |
| `method` | `internal bool FPDFMovePages(int[] page_indices, uint page_indices_len, int dest_page_index)` | `internal` | L821 |
| `method` | `public int GetDocPermissions()` | `public` | L835 |
| `method` | `public PdfFormHandle DOCInitFormFillEnvironment(FpdfFormFillInfo formCallbacks)` | `public` | L845 |
| `method` | `public string ActionGetURIPath(PdfAction action)` | `public` | L858 |
| `method` | `public FSSizeF GetPageSizeByIndex(int page_index)` | `public` | L871 |
| `method` | `public PdfFont TextLoadFont(byte[] data, int size, PdfFontTypes font_type, bool cid)` | `public` | L891 |
| `method` | `public PdfFont TextLoadStandardFont(string font)` | `public` | L905 |
| `method` | `public PdfPageobject PageObjCreateTextObj(PdfFont font, float font_size)` | `public` | L916 |
| `method` | `public PdfPageobject PageObjCreateTextObj(string font, float font_size)` | `public` | L929 |
| `method` | `public PdfPageobject PageObjNewImageObj()` | `public` | L938 |
| `method` | `public int GetSignatureCount()` | `public` | L947 |
| `method` | `public PdfSignature GetSignatureObject(int index)` | `public` | L957 |
| `method` | `public bool MarkSetIntParam(             PdfPageobject page_object,             PdfPageobjectmark mark,             string key,             int value         )` | `public` | L970 |
| `method` | `public bool MarkSetStringParam(             PdfPageobject page_object,             PdfPageobjectmark mark,             string key,             string value         )` | `public` | L994 |
| `method` | `public bool MarkSetBlobParam(             PdfPageobject page_object,             PdfPageobjectmark mark,             string key,             IntPtr value,             int value_len         )` | `public` | L1019 |
| `method` | `public PdfBitmap ImageObjGetRenderedBitmap(PdfPage page, PdfPageobject image_object)` | `public` | L1043 |
| `method` | `public PdfBitmap TextObjGetRenderedBitmap(             PdfPage page,             PdfPageobject text_object,             float scale         )` | `public` | L1062 |
| `method` | `public bool DocumentHasValidCrossReferenceTable()` | `public` | L1083 |
| `method` | `public int[] GetTrailerEnds()` | `public` | L1092 |
| `method` | `public int GetDocUserPermissions()` | `public` | L1101 |
| `method` | `public int GetSecurityHandlerRevision()` | `public` | L1110 |
| `method` | `public FSSizeF GetPageSizeByIndexF(int page_index)` | `public` | L1121 |
| `method` | `public bool VIEWERREFGetPrintScaling()` | `public` | L1135 |
| `method` | `public int VIEWERREFGetNumCopies()` | `public` | L1144 |
| `method` | `public PdfPagerange VIEWERREFGetPrintPageRange()` | `public` | L1153 |
| `method` | `public PdfDuplexType VIEWERREFGetDuplex()` | `public` | L1162 |
| `method` | `public string VIEWERREFGetName(string key)` | `public` | L1172 |
| `method` | `public int CountNamedDests()` | `public` | L1181 |
| `method` | `public PdfDest GetNamedDestByName(string name)` | `public` | L1191 |
| `method` | `public PdfDest GetNamedDest(int index, out string name)` | `public` | L1203 |
| `method` | `public int GetXFAPacketCount()` | `public` | L1216 |
| `method` | `public string GetXFAPacketName(int index)` | `public` | L1228 |
| `method` | `public string GetXFAPacketContent(int index)` | `public` | L1239 |
| `method` | `public int DocGetJavaScriptActionCount()` | `public` | L1248 |
| `method` | `public PdfJavascriptAction DocGetJavaScriptAction(int index)` | `public` | L1258 |
| `method` | `public int GetFormType()` | `public` | L1270 |
| `method` | `public bool LoadXFA()` | `public` | L1279 |
| `method` | `public PdfDest ActionGetDest(PdfAction action)` | `public` | L1289 |
| `method` | `public int GetAvailFirstPageNum()` | `public` | L1299 |
| `method` | `public int CatalogIsTagged()` | `public` | L1308 |
| `method` | `public int GetDocAttachmentCount()` | `public` | L1317 |
| `method` | `public FpdfAttachmentT AddDocAttachment(string name)` | `public` | L1327 |
| `method` | `public FpdfAttachmentT GetDocAttachment(int index)` | `public` | L1337 |
| `method` | `public bool DeleteDocAttachment(int index)` | `public` | L1347 |
| `method` | `protected override void Dispose(bool disposing)` | `protected` | L1357 |
| `property` | `internal int Id` | `internal` | L1420 |
| `method` | `internal void SetHandleInternal(FpdfDocumentT handle)` | `internal` | L1425 |
| `method` | `internal void ResetPages()` | `internal` | L1442 |
| `method` | `private void ClearBookMark(PdfBookmarkCollection bookmarks)` | `private` | L1447 |

### `DotPdfium.Wrapper.PdfDocumentOperation`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PdfDocumentOperation.cs:L10`](src/DotPdfium.Core/Wrapper/PdfDocumentOperation.cs#L10)

```csharp
internal sealed class PdfDocumentOperation
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  PdfDocument _document` | `private` | L12 |
| `constructor` | `public PdfDocumentOperation(PdfDocument document)` | `public` | L18 |
| `method` | `public void Dispose()` | `public` | L26 |

### `DotPdfium.Wrapper.PdfDocumentRenderer`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Rendering/PdfDocumentRenderer.cs:L13`](src/DotPdfium.Core/Rendering/PdfDocumentRenderer.cs#L13)

```csharp
internal  class PdfDocumentRenderer
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private readonly PdfDocument _document` | `private` | L15 |
| `constructor` | `internal PdfDocumentRenderer(PdfDocument document)` | `internal` | L17 |
| `property` | `public PdfDocument Document` | `public` | L25 |
| `method` | `public IPdfPageRenderer GetPageRenderer(int page)` | `public` | L30 |
| `method` | `public static int GetRenderBufferSize(int width, int height)` | `public` | L35 |
| `method` | `public PdfRenderBufferInfo RenderToBuffer(             int page,             byte[] destination,             int width,             int height,             PdfRotation rotation,             PdfRenderFlags flags         )` | `public` | L41 |
| `method` | `public Stream RenderStream(int page, float dpiX, float dpiY, bool forPrinting)` | `public` | L86 |
| `method` | `public Stream RenderStream(             int page,             int width,             int height,             float dpiX,             float dpiY,             bool forPrinting         )` | `public` | L103 |
| `method` | `public Stream RenderStream(int page, float dpiX, float dpiY, PdfRenderFlags flags)` | `public` | L130 |
| `method` | `public Stream RenderStream(             int page,             int width,             int height,             float dpiX,             float dpiY,             PdfRenderFlags flags         )` | `public` | L147 |
| `method` | `public Stream RenderStream(             int page,             int width,             int height,             int clipX,             int clipY,             int clipWidth,             int clipHeight,             int dpiX,             int dpiY,             PdfRotation rotate,             PdfRenderFlags flags         )` | `public` | L175 |
| `method` | `public Stream RenderStream(             int page,             int width,             int height,             PdfRectangle bounds,             int dpiX,             int dpiY,             PdfRotation rotate,             PdfRenderFlags flags         )` | `public` | L216 |

### `DotPdfium.Wrapper.PdfDocumentSearch`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Search/PdfDocumentSearch.cs:L15`](src/DotPdfium.Core/Search/PdfDocumentSearch.cs#L15)

```csharp
internal  class PdfDocumentSearch
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private readonly PdfDocument _document` | `private` | L17 |
| `constructor` | `internal PdfDocumentSearch(PdfDocument document)` | `internal` | L19 |
| `method` | `public IReadOnlyList<IPdfSearchResult> Find(string query, PdfSearchOptions options = null)` | `public` | L30 |
| `method` | `public IReadOnlyList<IPdfSearchResult> FindOnPage(int pageIndex, string query, PdfSearchOptions options = null)` | `public` | L42 |
| `method` | `private IEnumerable<IPdfSearchResult> FindInPageRange(string query, int startPage, int endPage, PdfSearchOptions options)` | `private` | L47 |
| `method` | `public IReadOnlyList<IPdfSearchResult> Search(string text, bool matchCase, bool wholeWord)` | `public` | L88 |
| `method` | `public IReadOnlyList<IPdfSearchResult> Search(string text, bool matchCase, bool wholeWord, int page)` | `public` | L96 |
| `method` | `public IReadOnlyList<IPdfSearchResult> Search(             string text,             bool matchCase,             bool wholeWord,             int startPage,             int endPage,             bool isNext = true         )` | `public` | L104 |

### `DotPdfium.Wrapper.PdfDocumentWatermark`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Watermark/PdfDocumentWatermark.cs:L12`](src/DotPdfium.Core/Watermark/PdfDocumentWatermark.cs#L12)

```csharp
internal  class PdfDocumentWatermark
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private readonly PdfDocument _document` | `private` | L14 |
| `constructor` | `internal PdfDocumentWatermark(PdfDocument document)` | `internal` | L16 |
| `method` | `public bool WaterMark(             string text,             float font_size,             PdfColor fillColor,             float rotate = 0,             float totleHeight = 100f,             PdfTextRenderMode render_mode = PdfTextRenderMode.Fill,             PdfColor? strokeColor = null,             float strokeWidth = 0.2f         )` | `public` | L24 |

### `DotPdfium.Wrapper.PdfFont`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PdfFont.cs:L12`](src/DotPdfium.Core/Wrapper/PdfFont.cs#L12)

```csharp
internal  class PdfFont
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  bool _isPdfium` | `private` | L14 |
| `method` | `internal static PdfFont Load(FpdfFontT handle, bool isPdfium)` | `internal` | L16 |
| `constructor` | `PdfFont(FpdfFontT handle, bool isPdfium)             : base(handle)` | `private` | L21 |
| `property` | `public bool IsNull` | `public` | L30 |
| `property` | `public bool IsPdfium` | `public` | L38 |
| `property` | `public string FamilyName` | `public` | L46 |
| `property` | `public string BaseFontName` | `public` | L54 |
| `property` | `[Obsolete("PDFium: Use FamilyName instead.")]         public string FontName` | `public` | L62 |
| `property` | `public byte[] FontData` | `public` | L74 |
| `property` | `public int IsEmbedded` | `public` | L83 |
| `property` | `public int Flags` | `public` | L92 |
| `property` | `public int Weight` | `public` | L101 |
| `property` | `public int ItalicAngle` | `public` | L112 |
| `method` | `public float GetAscent(float fontSize)` | `public` | L128 |
| `method` | `public float GetDescent(float fontSize)` | `public` | L140 |
| `method` | `public float GetGlyphWidth(char glyph, float fontSize)` | `public` | L153 |
| `method` | `public PdfGlyphpath GetGlyphPath(char glyph, float font_size)` | `public` | L166 |
| `method` | `public new void Close()` | `public` | L174 |
| `method` | `public bool SupportsText(string text)` | `public` | L184 |
| `method` | `protected override void Dispose(bool disposing)` | `protected` | L207 |

### `DotPdfium.Wrapper.PdfFormHandle`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PdfFormHandle.cs:L12`](src/DotPdfium.Core/Wrapper/PdfFormHandle.cs#L12)

```csharp
internal  class PdfFormHandle
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `internal static PdfFormHandle Load(FpdfFormHandleT handle)` | `internal` | L14 |
| `constructor` | `PdfFormHandle(FpdfFormHandleT handle)             : base(handle)` | `private` | L19 |
| `property` | `public bool IsNull` | `public` | L31 |
| `method` | `public void DOCExitFormFillEnvironment()` | `public` | L36 |
| `method` | `public void SetFormFieldHighlightColor(PdfFormField fieldType, int color)` | `public` | L46 |
| `method` | `public void SetFormFieldHighlightAlpha(byte alpha)` | `public` | L55 |
| `method` | `public void RemoveFormFieldHighlight()` | `public` | L64 |
| `method` | `public bool SetIndexSelected(PdfPage page, int index, int selected)` | `public` | L77 |
| `method` | `public bool IsIndexSelected(PdfPage page, int index)` | `public` | L89 |
| `method` | `public void DoDocumentJSAction()` | `public` | L97 |
| `method` | `public void DoDocumentOpenAction()` | `public` | L105 |
| `method` | `public void DoDocumentAAction(PdfDocAction aaType)` | `public` | L115 |
| `method` | `public bool OnMouseMove(PdfPage page, int modifier, double page_x, double page_y)` | `public` | L128 |
| `method` | `public bool OnMouseWheel(             PdfPage page,             int modifier,             FSPointF page_coord,             int delta_x,             int delta_y         )` | `public` | L143 |
| `method` | `public bool OnFocus(PdfPage page, int modifier, double page_x, double page_y)` | `public` | L169 |
| `method` | `public bool OnLButtonDown(PdfPage page, int modifier, double page_x, double page_y)` | `public` | L182 |
| `method` | `public bool OnRButtonDown(PdfPage page, int modifier, double page_x, double page_y)` | `public` | L196 |
| `method` | `public bool OnLButtonUp(PdfPage page, int modifier, double page_x, double page_y)` | `public` | L212 |
| `method` | `public bool OnRButtonUp(PdfPage page, int modifier, double page_x, double page_y)` | `public` | L226 |
| `method` | `public bool OnLButtonDoubleClick(PdfPage page, int modifier, double page_x, double page_y)` | `public` | L239 |
| `method` | `public bool OnKeyDown(PdfPage page, PdfFwlVkeyCodes nKeyCode, PdfFwlEventFlags modifier)` | `public` | L257 |
| `method` | `public bool OnKeyUp(PdfPage page, PdfFwlVkeyCodes nKeyCode, PdfFwlEventFlags modifier)` | `public` | L277 |
| `method` | `public bool OnChar(PdfPage page, int nChar, PdfFwlEventFlags modifier)` | `public` | L294 |
| `method` | `public string GetSelectedText(PdfPage page)` | `public` | L304 |
| `method` | `public void ReplaceAndKeepSelection(PdfPage page, string wsText)` | `public` | L314 |
| `method` | `public void ReplaceSelection(PdfPage page, string wsText)` | `public` | L324 |
| `method` | `public bool SelectAllText(PdfPage page)` | `public` | L334 |
| `method` | `public bool CanUndo(PdfPage page)` | `public` | L344 |
| `method` | `public bool CanRedo(PdfPage page)` | `public` | L354 |
| `method` | `public bool Undo(PdfPage page)` | `public` | L364 |
| `method` | `public bool Redo(PdfPage page)` | `public` | L374 |
| `method` | `public bool ForceToKillFocus()` | `public` | L383 |
| `method` | `public int GetFocusedAnnot(PdfAnnotation annot)` | `public` | L395 |
| `method` | `public bool SetFocusedAnnot(PdfAnnotation annot)` | `public` | L411 |
| `method` | `public int PageHasFormFieldAtPoint(PdfPage page, double page_x, double page_y)` | `public` | L423 |
| `method` | `public int PageFormFieldZOrderAtPoint(PdfPage page, double page_x, double page_y)` | `public` | L435 |
| `method` | `public string AnnotGetFormAdditionalActionJavaScript(PdfAnnotation annot, int @event)` | `public` | L451 |
| `method` | `public PdfFormflags AnnotGetFormFieldFlags(PdfAnnotation annot)` | `public` | L465 |
| `method` | `public PdfAnnotation AnnotGetFormFieldAtPoint(PdfPage page, FSPointF point)` | `public` | L476 |
| `method` | `public string AnnotGetFormFieldName(PdfAnnotation annot)` | `public` | L488 |
| `method` | `public string AnnotGetFormFieldAlternateName(PdfAnnotation annot)` | `public` | L498 |
| `method` | `public PdfFormField AnnotGetFormFieldType(PdfAnnotation annot)` | `public` | L508 |
| `method` | `public string AnnotGetFormFieldValue(PdfAnnotation annot)` | `public` | L518 |
| `method` | `public int AnnotGetOptionCount(PdfAnnotation annot)` | `public` | L528 |
| `method` | `public string AnnotGetOptionLabel(PdfAnnotation annot, int index)` | `public` | L539 |
| `method` | `public bool AnnotIsOptionSelected(PdfAnnotation annot, int index)` | `public` | L550 |
| `method` | `public float AnnotGetFontSize(PdfAnnotation annot)` | `public` | L560 |
| `method` | `public bool FPDFAnnotIsChecked(PdfAnnotation annot)` | `public` | L572 |
| `method` | `public bool AnnotSetFocusableSubtypes(PdfAnnotSubtypes subtypes, long count)` | `public` | L583 |
| `method` | `public PdfAnnotSubtypes AnnotGetFocusableSubtypes(long count)` | `public` | L595 |
| `method` | `public int AnnotGetFocusableSubtypesCount()` | `public` | L609 |
| `method` | `public int AnnotGetFormControlCount(PdfAnnotation annot)` | `public` | L619 |
| `method` | `public int AnnotGetFormControlIndex(PdfAnnotation annot)` | `public` | L629 |
| `method` | `public string AnnotGetFormFieldExportValue(PdfAnnotation annot)` | `public` | L639 |
| `method` | `public void FFLDraw(             PdfBitmap bitmap,             PdfPage page,             int start_x,             int start_y,             int size_x,             int size_y,             PdfRotation rotate,             PdfRenderFlags flags         )` | `public` | L656 |
| `method` | `public PdfTextDirection GetTextDirection(PdfAnnotation annot)` | `public` | L685 |
| `method` | `public bool SetTextDirection(PdfAnnotation annot, PdfTextDirection direction)` | `public` | L694 |
| `method` | `protected override void Dispose(bool disposing)` | `protected` | L704 |

### `DotPdfium.Wrapper.PdfGlyphpath`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PdfGlyphpath.cs:L7`](src/DotPdfium.Core/Wrapper/PdfGlyphpath.cs#L7)

```csharp
internal  class PdfGlyphpath
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `internal static PdfGlyphpath Load(FpdfGlyphpathT handle)` | `internal` | L9 |
| `constructor` | `PdfGlyphpath(FpdfGlyphpathT handle)             : base(handle)` | `private` | L14 |
| `property` | `public bool IsNull` | `public` | L20 |
| `method` | `public int GlyphSegmentsCount()` | `public` | L26 |
| `method` | `public PdfPathsegment GetGlyphPathSegment(int index)` | `public` | L36 |

### `DotPdfium.Wrapper.PdfJavascriptAction`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PdfJavascriptAction.cs:L7`](src/DotPdfium.Core/Wrapper/PdfJavascriptAction.cs#L7)

```csharp
internal  class PdfJavascriptAction
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `internal static PdfJavascriptAction Load(FpdfJavascriptActionT handle)` | `internal` | L9 |
| `constructor` | `PdfJavascriptAction(FpdfJavascriptActionT handle)             : base(handle)` | `private` | L14 |
| `property` | `public bool IsNull` | `public` | L20 |
| `method` | `public string GetName()` | `public` | L26 |
| `method` | `public string FPDFJavaScriptActionGetScript()` | `public` | L35 |
| `method` | `protected override void Dispose(bool disposing)` | `protected` | L44 |

### `DotPdfium.Wrapper.PdfLink`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PdfLink.cs:L7`](src/DotPdfium.Core/Wrapper/PdfLink.cs#L7)

```csharp
internal  class PdfLink
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `internal static PdfLink Load(FpdfLinkT handle)` | `internal` | L9 |
| `constructor` | `PdfLink(FpdfLinkT handle)             : base(handle)` | `private` | L14 |
| `property` | `public bool IsNull` | `public` | L20 |
| `method` | `public PdfAction GetAction()` | `public` | L26 |
| `method` | `public bool GetAnnotRect(FSRectF rect)` | `public` | L36 |
| `method` | `public int QuadPointsCount()` | `public` | L45 |
| `method` | `public bool GetQuadPoints(int quad_index, FSQuadPointsF quad_points)` | `public` | L56 |

### `DotPdfium.Wrapper.PdfPage`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PdfPage.cs:L291`](src/DotPdfium.Core/Wrapper/PdfPage.cs#L291)

```csharp
internal  class PdfPage
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  PdfDocument _doc` | `private` | L293 |
| `field` | `private  PdfFormHandle _form` | `private` | L294 |
| `field` | `private  PdfTextpage _pageText` | `private` | L295 |
| `field` | `internal readonly int _pageStructureVersion` | `internal` | L296 |
| `field` | `private  IPdfPageRenderer _renderer` | `private` | L297 |
| `field` | `private  IPdfPageEditor _editor` | `private` | L298 |
| `field` | `private  IPdfAnnotationCollection _annotations` | `private` | L299 |
| `property` | `public PdfDocument Document` | `public` | L304 |
| `property` | `public PdfFormHandle Form` | `public` | L308 |
| `property` | `public IPdfPageRenderer Renderer` | `public` | L312 |
| `property` | `public IPdfPageEditor Editor` | `public` | L316 |
| `property` | `public IPdfAnnotationCollection Annotations` | `public` | L320 |
| `property` | `public IEnumerable<IPdfFormField> FormFields` | `public` | L324 |
| `property` | `FpdfPageT IPdfiumPageInternal.PageHandle` | `private` | L326 |
| `property` | `IPdfiumDocumentInternal IPdfiumPageInternal.DocumentInternal` | `private` | L327 |
| `property` | `PdfPage IPdfiumPageInternal.AsPdfPage` | `private` | L328 |
| `method` | `void IPdfiumPageInternal.RenderToHdc(IntPtr hdc, int startX, int startY, int sizeX, int sizeY, PdfRotation rotation, PdfRenderFlags flags)` | `private` | L329 |
| `method` | `void IPdfiumPageInternal.RenderToBitmapHandle(IntPtr bitmapHandle, int startX, int startY, int sizeX, int sizeY, PdfRotation rotation, PdfRenderFlags flags)` | `private` | L333 |
| `method` | `void IPdfiumPageInternal.DrawFormToBitmapHandle(IntPtr bitmapHandle, int startX, int startY, int sizeX, int sizeY, PdfRotation rotation, PdfRenderFlags flags)` | `private` | L337 |
| `method` | `byte[] IPdfiumPageInternal.GetDecodedThumbnailData()` | `private` | L341 |
| `property` | `PdfSize IPdfPage.PageSize` | `private` | L346 |
| `property` | `PdfRectangle IPdfPage.MediaBox` | `private` | L348 |
| `property` | `PdfRectangle IPdfPage.CropBox` | `private` | L357 |
| `property` | `PdfRectangle IPdfPage.BleedBox` | `private` | L366 |
| `property` | `PdfRectangle IPdfPage.TrimBox` | `private` | L375 |
| `property` | `PdfRectangle IPdfPage.ArtBox` | `private` | L384 |
| `property` | `float IPdfPage.WidthF` | `private` | L393 |
| `property` | `float IPdfPage.HeightF` | `private` | L394 |
| `property` | `bool IPdfPage.HasTransparency` | `private` | L395 |
| `property` | `IPdfTextPage IPdfPage.Text` | `private` | L397 |
| `property` | `IPdfTextPage IPdfPage.TextPage` | `private` | L398 |
| `property` | `public IPdfTextPage TextPage` | `public` | L402 |
| `method` | `public Stream RenderStream(PdfRenderOptions options)` | `public` | L409 |
| `method` | `public PdfRenderBufferInfo RenderToBuffer(byte[] destination, PdfRenderOptions options)` | `public` | L417 |
| `property` | `public int Index` | `public` | L428 |
| `method` | `public void EnsureValid()` | `public` | L432 |
| `method` | `internal void ThrowIfDisposed()` | `internal` | L434 |
| `method` | `internal static PdfPage Load(             PdfDocument doc,             PdfFormHandle form,             FpdfPageT handle,             int index         )` | `internal` | L444 |
| `constructor` | `PdfPage(PdfDocument doc, PdfFormHandle form, FpdfPageT handle, int index)             : base(handle)` | `private` | L454 |
| `method` | `public List<PageCharacterInformation> GetCharacterInformation()` | `public` | L469 |
| `method` | `public List<PageCharacterPosition> GetCharacterPositions()` | `public` | L518 |
| `method` | `private PageCharacterPosition GetCharacterPosition(PdfTextpage textPage, int index)` | `private` | L532 |
| `property` | `public PdfTextpage PageText` | `public` | L555 |
| `property` | `public PdfSize PageSize` | `public` | L567 |
| `method` | `public Stream RenderStream(             int width,             int height,             float dpiX,             float dpiY,             PdfRotation rotate,             PdfRenderFlags flags         )` | `public` | L579 |
| `method` | `public PdfBitmap RenderBitmap(             int width,             int height,             PdfRotation rotate,             PdfRenderFlags flags         )` | `public` | L617 |
| `method` | `public static int GetRenderBufferSize(int width, int height)` | `public` | L645 |
| `method` | `public unsafe PdfRenderBufferInfo RenderToBuffer(             byte[] destination,             int width,             int height,             PdfRotation rotate,             PdfRenderFlags flags         )` | `public` | L655 |
| `method` | `private PdfRenderBufferInfo RenderToBufferCore(             IntPtr destination,             int width,             int height,             PdfRotation rotate,             PdfRenderFlags flags         )` | `private` | L718 |
| `method` | `private static void ValidateRenderDimensions(int width, int height)` | `private` | L746 |
| `method` | `public Stream RenderStream(             int width,             int height,             int clipX,             int clipY,             int clipWidth,             int clipHeight,             float dpiX,             float dpiY,             PdfRotation rotate,             PdfRenderFlags flags         )` | `public` | L782 |
| `method` | `public Stream RenderStream(             int width,             int height,             PdfRectangle bounds,             float dpiX,             float dpiY,             PdfRotation rotate,             PdfRenderFlags flags         )` | `public` | L809 |
| `method` | `public Stream RenderThumbnailStream()` | `public` | L878 |
| `method` | `public string GetPdfText()` | `public` | L901 |
| `method` | `public string GetPdfText(PdfTextSpan textSpan)` | `public` | L912 |
| `method` | `public string GetText(PdfTextSpan span)` | `public` | L922 |
| `method` | `public string GetPdfText(PageTextSpan textSpan)` | `public` | L929 |
| `method` | `public bool GetPdfEditable()` | `public` | L938 |
| `method` | `public string GetBoundedText(double x1, double y1, double x2, double y2)` | `public` | L951 |
| `method` | `public string GetBoundedText(PdfRectangle rectangle)` | `public` | L965 |
| `method` | `public int GetCharIndexAtPos(double x, double y, double tol = 12)` | `public` | L973 |
| `method` | `public List<PdfRectangle> GetTextRectangles(int startIndex, int characterCount)` | `public` | L981 |
| `method` | `public List<PdfRectangle> GetTextBounds(PdfTextSpan textSpan)` | `public` | L997 |
| `method` | `IReadOnlyList<PdfRectangle> IPdfPage.GetTextBounds(PdfTextSpan textSpan)` | `private` | L1002 |
| `method` | `IReadOnlyList<PdfRectangle> IPdfPage.GetTextRectangles(int startIndex, int characterCount)` | `private` | L1004 |
| `method` | `public List<PdfRectangle> GetTextBounds(PageTextSpan textSpan)` | `public` | L1010 |
| `method` | `public List<PdfRectangle> GetTextBounds(int startIndex, int matchLength)` | `public` | L1018 |
| `method` | `public PdfPoint PointToPdf(PdfPoint point)` | `public` | L1056 |
| `method` | `public PdfPoint PointToLogicalPdf(PdfPoint point)` | `public` | L1064 |
| `method` | `public PdfRectangle BoundsToLogicalPdf(PdfRectangle bounds)` | `public` | L1072 |
| `method` | `public PdfRectangle LogicalBoundsToPdf(PdfRectangle bounds)` | `public` | L1080 |
| `method` | `private static PdfRectangle NormalizePdfBounds(PdfRectangle bounds)` | `private` | L1085 |
| `method` | `public static PdfPoint NormalizeRotation(             PdfPoint point,             PdfRotation rotation,             PdfRectangle mediaBox         )` | `public` | L1102 |
| `method` | `public static PdfRectangle NormalizeRotation(             PdfRectangle bounds,             PdfRotation rotation,             PdfRectangle mediaBox         )` | `public` | L1136 |
| `method` | `public static PdfPoint DenormalizeRotation(             PdfPoint point,             PdfRotation rotation,             PdfRectangle mediaBox         )` | `public` | L1165 |
| `method` | `public static PdfRectangle DenormalizeRotation(             PdfRectangle bounds,             PdfRotation rotation,             PdfRectangle mediaBox         )` | `public` | L1199 |
| `method` | `public PdfPoint PointFromPdf(PdfPoint point)` | `public` | L1226 |
| `method` | `public PdfRectangle RectangleToPdf(PdfRectangle rect)` | `public` | L1236 |
| `method` | `public PdfRectangle RectangleFromPdf(PdfRectangle rect)` | `public` | L1256 |
| `method` | `public int GetCharIndexAtPos(PdfPoint location, double xTolerance, double yTolerance)` | `public` | L1278 |
| `method` | `public string GetCharacter(int index)` | `public` | L1288 |
| `method` | `public int CountChars()` | `public` | L1297 |
| `method` | `public bool GetWordAtPosition(             PdfPoint location,             double xTolerance,             double yTolerance,             out PdfTextSpan span         )` | `public` | L1310 |
| `method` | `public bool GetWordAtPosition(             PdfPoint location,             double xTolerance,             double yTolerance,             out PageTextSpan span         )` | `public` | L1334 |
| `method` | `public PageLinks GetPageLinks()` | `public` | L1398 |
| `method` | `IReadOnlyList<IPdfPageLink> IPdfPage.GetPageLinks()` | `private` | L1535 |
| `property` | `public int ObjectCount` | `public` | L1547 |
| `method` | `IPdfPageObject IPdfPage.GetObject(int index)` | `private` | L1549 |
| `method` | `public IReadOnlyList<IPdfPageObject> GetObjects()` | `public` | L1555 |
| `method` | `public PdfFont GetTextObjFont(string inText, out float fontSize)` | `public` | L1574 |
| `method` | `public List<PdfFont> GetPageFonts()` | `public` | L1601 |
| `method` | `private bool AddTextCharcodes(byte[] charcodes, int posX, int posY, float font_size)` | `private` | L1631 |
| `method` | `public bool AddString(             string text,             int posX,             int posY,             float font_size,             PdfColor fillColor,             string fontName,             float scalex = 1f,             float scaley = 1,             float rotate = 0,             float shear = 0,             string blend = BlendMode.Darken,             PdfTextRenderMode render_mode = PdfTextRenderMode.Fill,             PdfColor? strokeColor = null,             float strokeWidth = 0.2f         )` | `public` | L1664 |
| `method` | `public bool AddString(             string text,             float posX,             float posY,             float font_size,             PdfColor fillColor,             PdfFont font,             float scalex = 1f,             float scaley = 1,             float rotate = 0,             float shear = 0,             string blend = BlendMode.Darken,             PdfTextRenderMode render_mode = PdfTextRenderMode.Fill,             PdfColor? strokeColor = null,             float strokeWidth = 0.2f         )` | `public` | L1722 |
| `method` | `public bool AddString(             string text,             float posX,             float posY,             float font_size,             PdfColor fillColor,             float scalex = 1f,             float scaley = 1,             float rotate = 0,             float shear = 0,             string blend = BlendMode.Darken,             PdfTextRenderMode render_mode = PdfTextRenderMode.Fill,             PdfColor? strokeColor = null,             float strokeWidth = 0.2f         )` | `public` | L1779 |
| `method` | `private bool AddStringP(             string text,             float posX,             float posY,             PdfPageobject pageobject,             PdfColor fillColor,             float scalex,             float scaley,             float rotate,             float shear,             string blend,             PdfTextRenderMode render_mode,             PdfColor? strokeColor,             float strokeWidth         )` | `private` | L1818 |
| `method` | `public bool AddImage(             string imagePath,             float posX,             float posY,             float scalex = 1f,             float scaley = 1,             float rotate = 0,             float shear = 0         )` | `public` | L1875 |
| `method` | `public bool AddImage(             Stream stream,             float posX,             float posY,             float scalex = 1f,             float scaley = 1,             float rotate = 0,             float shear = 0         )` | `public` | L1910 |
| `method` | `internal bool AddImageToSize(             Stream stream,             float posX,             float posY,             float width,             float height         )` | `internal` | L1925 |
| `method` | `private bool AddImageP(             Stream stream,             float posX,             float posY,             float scalex,             float scaley,             float rotate,             float shear,             float targetWidth = 0,             float targetHeight = 0         )` | `private` | L1943 |
| `method` | `public PdfRectangle BoundsToRenderClip(             PdfRectangle bounds,             int width,             int height,             PdfRotation rotate         )` | `public` | L2004 |
| `method` | `private string GetPdfText(PdfTextpage textpage, PageTextSpan textSpan)` | `private` | L2031 |
| `method` | `private PdfRectangle GetBounds(PdfTextpage textpage, int index)` | `private` | L2039 |
| `method` | `private bool AreClose(float p1, float p2)` | `private` | L2045 |
| `property` | `public int Alpha` | `public` | L2055 |
| `property` | `public int Width` | `public` | L2065 |
| `property` | `public int Height` | `public` | L2079 |
| `property` | `public float WidthF` | `public` | L2092 |
| `property` | `public double HeightF` | `public` | L2105 |
| `property` | `public FSRectF MediaBox` | `public` | L2118 |
| `property` | `public FSRectF CropBox` | `public` | L2174 |
| `property` | `public FSRectF BleedBox` | `public` | L2210 |
| `property` | `public FSRectF TrimBox` | `public` | L2246 |
| `property` | `public FSRectF ArtBox` | `public` | L2282 |
| `property` | `public PdfRotation Rotation` | `public` | L2318 |
| `property` | `public bool IsTransparency` | `public` | L2335 |
| `method` | `public FSRectF GetPageBoundingBox()` | `public` | L2344 |
| `method` | `public bool TransformWithClip(FSMatrix matrix, FSRectF clipRect)` | `public` | L2361 |
| `method` | `public void InsertClipPath(PdfClippath clipPath)` | `public` | L2371 |
| `method` | `public bool GenerateContent()` | `public` | L2381 |
| `method` | `public void TransformAnnots(FSMatrix matrix)` | `public` | L2390 |
| `method` | `public PdfPoint DeviceToPage(             int x,             int y,             int width,             int height,             PdfRotation rotate,             int deviceX,             int deviceY         )` | `public` | L2415 |
| `method` | `public PdfPoint PageToDevice(             int x,             int y,             int width,             int height,             PdfRotation rotate,             double pageX,             double pageY         )` | `public` | L2450 |
| `method` | `public void OnAfterLoadPage(PdfFormHandle formFill)` | `public` | L2486 |
| `method` | `public string GetFocusedText(PdfFormHandle formFill)` | `public` | L2500 |
| `method` | `public PdfTextpage LoadPageText()` | `public` | L2513 |
| `method` | `public void RefreshTextPage()` | `public` | L2523 |
| `method` | `public void RenderPage(             IntPtr dc,             int start_x,             int start_y,             int size_x,             int size_y,             PdfRotation rotate,             PdfRenderFlags flags         )` | `public` | L2540 |
| `method` | `public void RenderPage(             PdfBitmap bitmap,             int start_x,             int start_y,             int size_x,             int size_y,             PdfRotation rotate,             PdfRenderFlags flags         )` | `public` | L2572 |
| `method` | `public void RenderPageBitmapWithMatrix(             PdfBitmap bitmap,             FSMatrix matrix,             FSRectF clipping,             PdfRenderFlags flags         )` | `public` | L2602 |
| `method` | `public byte[] PageGetDecodedThumbnailData()` | `public` | L2622 |
| `method` | `public PdfBitmap PageGetThumbnailAsBitmap()` | `public` | L2631 |
| `method` | `public byte[] PageGetRawThumbnailData()` | `public` | L2640 |
| `method` | `public bool LinkEnumerate(out int start_pos, out PdfLink link_annot)` | `public` | L2651 |
| `method` | `public bool InsertObject(PdfPageobject page_obj)` | `public` | L2667 |
| `method` | `public bool InsertObjectAtIndex(PdfPageobject page_obj, int index)` | `public` | L2691 |
| `method` | `public bool RemoveObject(PdfPageobject page_obj)` | `public` | L2710 |
| `method` | `public bool ImageObjLoadJpegFile(             int count,             PdfPageobject image_object,             Stream input,             int id         )` | `public` | L2731 |
| `method` | `public bool LoadJpegFileInline(int count, PdfPageobject image_object, Stream input, int id)` | `public` | L2756 |
| `method` | `public bool ImageObjSetBitmap(int count, PdfPageobject image_object, PdfBitmap bitmap)` | `public` | L2774 |
| `method` | `public int GetObjectsCount()` | `public` | L2788 |
| `method` | `public PdfPageobject GetObject(int index)` | `public` | L2798 |
| `method` | `public PdfStructtree StructTreeGetForPage()` | `public` | L2807 |
| `method` | `public int RenderPageBitmapWithColorSchemeStart(             PdfBitmap bitmap,             int start_x,             int start_y,             int size_x,             int size_y,             PdfRotation rotate,             int flags,             FpdfColorScheme color_scheme,             IFSdkPause pause         )` | `public` | L2825 |
| `method` | `public int RenderPageBitmapStart(             PdfBitmap bitmap,             int start_x,             int start_y,             int size_x,             int size_y,             PdfRotation rotate,             int flags,             IFSdkPause pause         )` | `public` | L2863 |
| `method` | `public int RenderPageContinue(IFSdkPause pause)` | `public` | L2892 |
| `method` | `public void RenderPageClose()` | `public` | L2900 |
| `method` | `public int PageFlatten(PdfFlattenFlags nFlag)` | `public` | L2911 |
| `method` | `public PdfLink GetLinkAtPoint(double x, double y)` | `public` | L2923 |
| `method` | `public int GetLinkZOrderAtPoint(double x, double y)` | `public` | L2935 |
| `method` | `public PdfAnnotation GetLinkAnnot(PdfLink link_annot)` | `public` | L2945 |
| `method` | `public PdfAction GetPageAAction(PdfPageAction aa_type)` | `public` | L2955 |
| `method` | `public PdfAnnotation PageCreateAnnot(PdfAnnotSubtypes subtype)` | `public` | L2965 |
| `method` | `public int PageGetAnnotCount()` | `public` | L2974 |
| `method` | `public PdfAnnotation PageGetAnnot(int index)` | `public` | L2984 |
| `method` | `public int PageGetAnnotIndex(PdfAnnotation annot)` | `public` | L2994 |
| `method` | `public bool PageRemoveAnnot(int index)` | `public` | L3004 |
| `method` | `protected override void Dispose(bool disposing)` | `protected` | L3013 |

### `DotPdfium.Wrapper.PdfPagelink`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PdfPagelink.cs:L8`](src/DotPdfium.Core/Wrapper/PdfPagelink.cs#L8)

```csharp
internal  class PdfPagelink
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `internal static PdfPagelink Load(FpdfPagelinkT handle)` | `internal` | L10 |
| `constructor` | `PdfPagelink(FpdfPagelinkT handle)             : base(handle)` | `private` | L15 |
| `property` | `public bool IsNull` | `public` | L21 |
| `method` | `public int WebLinksCount()` | `public` | L28 |
| `method` | `public string GetURL(int link_index)` | `public` | L38 |
| `method` | `public int CountRects(int link_index)` | `public` | L48 |
| `method` | `public FSRectF GetRect(int link_index, int rect_index)` | `public` | L63 |
| `method` | `public bool GetTextRange(int link_index, out int start_char_index, out int char_count)` | `public` | L93 |
| `method` | `protected override void Dispose(bool disposing)` | `protected` | L107 |

### `DotPdfium.Wrapper.PdfPageobject`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PdfPageobject.cs:L16`](src/DotPdfium.Core/Wrapper/PdfPageobject.cs#L16)

```csharp
internal  class PdfPageobject
```

| Member Type | Declaration Signature | Visibility | Line |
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
| `property` | `public bool IsNull` | `public` | L64 |
| `field` | `public static PdfPageobject Null` | `public` | L69 |
| `property` | `public PdfPageObjectType ObjectType` | `public` | L74 |
| `property` | `public PdfRectangle Bounds` | `public` | L79 |
| `property` | `public IPdfFont Font` | `public` | L92 |
| `property` | `public double FontSize` | `public` | L97 |
| `property` | `public PdfColor FillColor` | `public` | L102 |
| `property` | `public PdfColor StrokeColor` | `public` | L111 |
| `property` | `public float StrokeWidth` | `public` | L120 |
| `property` | `public int TextRenderMode` | `public` | L129 |
| `property` | `public IReadOnlyList<IPdfPageObject> SubObjects` | `public` | L138 |
| `method` | `public void GetMatrix(out double a, out double b, out double c, out double d, out double e, out double f)` | `public` | L165 |
| `method` | `public void SetMatrix(double a, double b, double c, double d, double e, double f)` | `public` | L185 |
| `method` | `public string GetText(IPdfTextPage textPage = null)` | `public` | L195 |
| `method` | `public bool SetText(string text)` | `public` | L207 |
| `method` | `public void Transform(double a, double b, double c, double d, double e, double f)` | `public` | L218 |
| `method` | `public override bool Equals(object obj)` | `public` | L226 |
| `method` | `public override int GetHashCode()` | `public` | L237 |
| `method` | `public static PdfPageobject CreateNewPath(float x, float y)` | `public` | L245 |
| `method` | `public static PdfPageobject CreateNewRect(float x, float y, float w, float h)` | `public` | L258 |
| `method` | `public bool TextSetCharcodes(byte[] charcodes)` | `public` | L268 |
| `method` | `public bool TextSetText(string text)` | `public` | L278 |
| `method` | `public PdfTextRenderMode TextObjGetTextRenderMode()` | `public` | L287 |
| `method` | `public bool TextObjSetTextRenderMode(PdfTextRenderMode render_mode)` | `public` | L299 |
| `method` | `public void PageObjTransform(double a, double b, double c, double d, double e, double f)` | `public` | L317 |
| `method` | `public FSMatrix PageObjGetMatrix()` | `public` | L330 |
| `method` | `public bool PageObjSetMatrix(FSMatrix matrix)` | `public` | L348 |
| `method` | `public bool SetMatrix(float a, float b, float c, float d, float e, float f)` | `public` | L367 |
| `method` | `public int PageObjCountMarks()` | `public` | L431 |
| `method` | `public PdfPageobjectmark PageObjGetMark(int index)` | `public` | L441 |
| `method` | `public PdfPageobjectmark PageObjAddMark(string name)` | `public` | L451 |
| `method` | `public bool PageObjRemoveMark(PdfPageobjectmark mark)` | `public` | L461 |
| `method` | `public PdfPageObjType PageObjGetObjType()` | `public` | L470 |
| `method` | `public byte[] ImageObjGetImageDataDecoded()` | `public` | L479 |
| `method` | `public byte[] ImageObjGetImageDataRaw()` | `public` | L488 |
| `method` | `public PdfBitmap ImageObjGetBitmap()` | `public` | L498 |
| `method` | `public string TextObjGetText(PdfTextpage text_page)` | `public` | L508 |
| `method` | `public bool PageObjHasTransparency()` | `public` | L517 |
| `method` | `public bool PageObjMarkRemoveParam(PdfPageobjectmark mark, string key)` | `public` | L528 |
| `method` | `public bool ImageObjSetMatrix(double a, double b, double c, double d, double e, double f)` | `public` | L547 |
| `method` | `public int ImageObjGetImageFilterCount()` | `public` | L556 |
| `method` | `public string ImageObjGetImageFilter(int index)` | `public` | L566 |
| `method` | `public bool ImageObjGetImageMetadata(PdfPage page, FpdfImageObjMetaData metadata)` | `public` | L577 |
| `method` | `public FSSizeF ImageObjGetImagePixelSize()` | `public` | L588 |
| `method` | `public FSRectF PageObjGetBounds()` | `public` | L607 |
| `method` | `public bool PageObjGetRotatedBounds(FSQuadPointsF quad_points)` | `public` | L629 |
| `method` | `public void PageObjSetBlendMode(string blend_mode)` | `public` | L639 |
| `method` | `public bool PageObjSetStrokeColor(int R, int G, int B, int A)` | `public` | L652 |
| `method` | `public PdfColor PageObjGetStrokeColor()` | `public` | L665 |
| `method` | `public bool PageObjSetStrokeWidth(float width)` | `public` | L683 |
| `method` | `public float PageObjGetStrokeWidth()` | `public` | L692 |
| `method` | `public PdfLineJoin PageObjGetLineJoin()` | `public` | L704 |
| `method` | `public int PageObjSetLineJoin(PdfLineJoin line_join)` | `public` | L715 |
| `method` | `public PdfLineCap PageObjGetLineCap()` | `public` | L725 |
| `method` | `public int PageObjSetLineCap(PdfLineCap line_cap)` | `public` | L736 |
| `method` | `public bool PageObjSetFillColor(int R, int G, int B, int A)` | `public` | L749 |
| `method` | `public PdfColor PageObjGetFillColor()` | `public` | L762 |
| `method` | `public float PageObjGetDashPhase()` | `public` | L779 |
| `method` | `public bool PageObjSetDashPhase(float phase)` | `public` | L791 |
| `method` | `public int PageObjGetDashCount()` | `public` | L800 |
| `method` | `public float[] PageObjGetDashArray()` | `public` | L811 |
| `method` | `public bool PageObjSetDashArray(float[] dash_array, float phase)` | `public` | L843 |
| `method` | `public int PathCountSegments()` | `public` | L858 |
| `method` | `public PdfPathsegment PathGetPathSegment(int index)` | `public` | L868 |
| `method` | `public bool PathMoveTo(float x, float y)` | `public` | L880 |
| `method` | `public bool PathLineTo(float x, float y)` | `public` | L892 |
| `method` | `public bool PathBezierTo(float x1, float y1, float x2, float y2, float x3, float y3)` | `public` | L907 |
| `method` | `public bool PathClose()` | `public` | L917 |
| `method` | `public bool PathSetDrawMode(PdfFillMode fillmode, int stroke)` | `public` | L928 |
| `method` | `public bool PathGetDrawMode(out PdfFillMode fillmode, out int stroke)` | `public` | L940 |
| `method` | `public float TextObjGetFontSize()` | `public` | L956 |
| `method` | `public PdfFont TextObjGetFont()` | `public` | L969 |
| `method` | `public int FormObjCountObjects()` | `public` | L979 |
| `method` | `public PdfPageobject FormObjGetObject(int index)` | `public` | L989 |
| `method` | `public void PageObjTransformClipPath(             double a,             double b,             double c,             double d,             double e,             double f         )` | `public` | L1003 |
| `method` | `public PdfClippath PageObjGetClipPath()` | `public` | L1020 |
| `property` | `public bool IsActive` | `public` | L1028 |
| `property` | `public int MarkedContentId` | `public` | L1042 |
| `method` | `public bool TransformF(FSMatrix matrix)` | `public` | L1047 |
| `method` | `public bool AddExistingMark(PdfPageobjectmark mark)` | `public` | L1055 |
| `method` | `public PdfBitmap GetRenderedFillPattern(PdfDocument document)` | `public` | L1064 |
| `method` | `public PdfBitmap GetRenderedStrokePattern(PdfDocument document)` | `public` | L1073 |
| `method` | `public bool RemoveObject(PdfPageobject pageObject)` | `public` | L1082 |
| `method` | `public byte[] GetIccProfileDataDecoded(PdfPage page)` | `public` | L1096 |
| `method` | `public bool SetFontSize(float size)` | `public` | L1105 |
| `method` | `public bool SetPositions(float[] positions)` | `public` | L1113 |
| `method` | `protected override void Dispose(bool disposing)` | `protected` | L1122 |

### `DotPdfium.Wrapper.PdfPageobjectmark`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PdfPageobjectmark.cs:L7`](src/DotPdfium.Core/Wrapper/PdfPageobjectmark.cs#L7)

```csharp
internal  class PdfPageobjectmark
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `internal static PdfPageobjectmark Load(FpdfPageobjectmarkT handle)` | `internal` | L9 |
| `constructor` | `PdfPageobjectmark(FpdfPageobjectmarkT handle)             : base(handle)` | `private` | L14 |
| `property` | `public bool IsNull` | `public` | L20 |
| `method` | `public string GetName()` | `public` | L27 |
| `method` | `public int ParamsCount()` | `public` | L36 |
| `method` | `public string GetParamKey(int index)` | `public` | L48 |
| `method` | `public int GetParamValueType(string key)` | `public` | L58 |
| `method` | `public int GetParamIntValue(string key)` | `public` | L70 |
| `method` | `public string GetParamStringValue(string key)` | `public` | L86 |
| `method` | `public string GetParamBlobValue(string key)` | `public` | L98 |
| `method` | `public bool GetParamFloatValue(string key, out float out_value)` | `public` | L106 |
| `method` | `public bool SetFloatParam(FpdfDocumentT document, FpdfPageobjectT page_object, string key, float value)` | `public` | L114 |

### `DotPdfium.Wrapper.PdfPagerange`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PdfPagerange.cs:L7`](src/DotPdfium.Core/Wrapper/PdfPagerange.cs#L7)

```csharp
internal  class PdfPagerange
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `internal static PdfPagerange Load(FpdfPagerangeT handle)` | `internal` | L9 |
| `constructor` | `PdfPagerange(FpdfPagerangeT handle)             : base(handle)` | `private` | L14 |
| `property` | `public bool IsNull` | `public` | L20 |
| `method` | `public long VIEWERREFGetPrintPageRangeCount()` | `public` | L26 |
| `method` | `public int VIEWERREFGetPrintPageRangeElement(long index)` | `public` | L36 |

### `DotPdfium.Wrapper.PdfPathsegment`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PdfPathsegment.cs:L8`](src/DotPdfium.Core/Wrapper/PdfPathsegment.cs#L8)

```csharp
internal  class PdfPathsegment
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `internal static PdfPathsegment Load(FpdfPathsegmentT handle)` | `internal` | L10 |
| `constructor` | `PdfPathsegment(FpdfPathsegmentT handle)             : base(handle)` | `private` | L15 |
| `property` | `public bool IsNull` | `public` | L21 |
| `method` | `public PdfPoint PathSegmentGetPoint()` | `public` | L27 |
| `method` | `public bool PathSegmentGetType()` | `public` | L42 |
| `method` | `protected override void Dispose(bool disposing)` | `protected` | L51 |

### `DotPdfium.Wrapper.PdfSchhandle`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PdfSchhandle.cs:L7`](src/DotPdfium.Core/Wrapper/PdfSchhandle.cs#L7)

```csharp
internal  class PdfSchhandle
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `internal static PdfSchhandle Load(FpdfSchhandleT handle)` | `internal` | L9 |
| `property` | `public bool IsNull` | `public` | L17 |
| `constructor` | `PdfSchhandle(FpdfSchhandleT handle)             : base(handle)` | `private` | L19 |
| `method` | `public bool TextFindNext()` | `public` | L26 |
| `method` | `public bool TextFindPrev()` | `public` | L35 |
| `method` | `public int TextGetSchResultIndex()` | `public` | L44 |
| `method` | `public int TextGetSchCount()` | `public` | L53 |
| `method` | `protected override void Dispose(bool disposing)` | `protected` | L62 |

### `DotPdfium.Wrapper.PdfSignature`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PdfSignature.cs:L7`](src/DotPdfium.Core/Wrapper/PdfSignature.cs#L7)

```csharp
internal  class PdfSignature
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `constructor` | `internal PdfSignature(FpdfSignatureT handle)             : base(handle)` | `internal` | L9 |
| `property` | `public bool IsNull` | `public` | L15 |
| `method` | `public string GetSubFilter()` | `public` | L22 |
| `method` | `public byte[] GetContents()` | `public` | L32 |
| `method` | `public int[] GetByteRange()` | `public` | L42 |
| `method` | `public string GetReason()` | `public` | L52 |
| `method` | `public string GetTime()` | `public` | L62 |
| `method` | `public int GetDocMDPPermission()` | `public` | L71 |

### `DotPdfium.Wrapper.PdfStructelement`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PdfStructelement.cs:L7`](src/DotPdfium.Core/Wrapper/PdfStructelement.cs#L7)

```csharp
internal  class PdfStructelement
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `internal static PdfStructelement Load(FpdfStructelementT handle)` | `internal` | L9 |
| `constructor` | `PdfStructelement(FpdfStructelementT handle)             : base(handle)` | `private` | L14 |
| `property` | `public bool IsNull` | `public` | L20 |
| `method` | `public string GetAltText()` | `public` | L27 |
| `method` | `public string GetActualText()` | `public` | L37 |
| `method` | `public string GetID()` | `public` | L47 |
| `method` | `public string GetExpansion()` | `public` | L55 |
| `method` | `public string GetLang()` | `public` | L65 |
| `method` | `public string GetStringAttribute(string attr_name)` | `public` | L76 |
| `method` | `public int GetMarkedContentID()` | `public` | L85 |
| `method` | `public string GetStructType()` | `public` | L95 |
| `method` | `public string GetObjType()` | `public` | L105 |
| `method` | `public string GetTitle()` | `public` | L115 |
| `method` | `public int ChildrenCount()` | `public` | L124 |
| `method` | `public FpdfStructelementT GetChildAtIndex(int index)` | `public` | L135 |
| `method` | `public int GetChildMarkedContentID(int index)` | `public` | L146 |
| `method` | `public PdfStructelement GetParent()` | `public` | L156 |
| `method` | `public int GetAttributeCount()` | `public` | L165 |
| `method` | `public FpdfStructelementAttrT GetAttributeAtIndex(int index)` | `public` | L176 |
| `method` | `public int GetMarkedContentIdCount()` | `public` | L185 |
| `method` | `public int GetMarkedContentIdAtIndex(int index)` | `public` | L195 |

### `DotPdfium.Wrapper.PdfStructelementAttr`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PdfStructelementAttr.cs:L8`](src/DotPdfium.Core/Wrapper/PdfStructelementAttr.cs#L8)

```csharp
internal  class PdfStructelementAttr
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `constructor` | `PdfStructelementAttr(FpdfStructelementAttrT handle)             : base(handle)` | `private` | L10 |
| `property` | `public bool IsNull` | `public` | L16 |
| `method` | `public int GetAttrCount()` | `public` | L22 |
| `method` | `public string GetAttrName(int index)` | `public` | L32 |
| `method` | `public FpdfStructelementAttrValueT GetValue(string name)` | `public` | L40 |
| `method` | `public int CountChildren(FpdfStructelementAttrValueT value)` | `public` | L48 |
| `method` | `public FpdfStructelementAttrValueT GetChildAtIndex(FpdfStructelementAttrValueT value, int index)` | `public` | L56 |
| `method` | `public int GetType(FpdfStructelementAttrValueT value)` | `public` | L64 |
| `method` | `public bool GetBooleanValue(FpdfStructelementAttrValueT value, out int out_value)` | `public` | L72 |
| `method` | `public bool GetNumberValue(FpdfStructelementAttrValueT value, out float out_value)` | `public` | L80 |
| `method` | `public string GetStringValue(FpdfStructelementAttrValueT value)` | `public` | L88 |
| `method` | `public string GetBlobValue(FpdfStructelementAttrValueT value)` | `public` | L96 |
| `method` | `public int GetAttrType(string name)` | `public` | L106 |
| `method` | `public int GetAttrBooleanValue(string name)` | `public` | L117 |
| `method` | `public float GetAttrNumberValue(string name)` | `public` | L133 |
| `method` | `public string GetAttrStringValue(string name)` | `public` | L148 |
| `method` | `public string GetAttrBlobValue(string name)` | `public` | L158 |

### `DotPdfium.Wrapper.PdfStructtree`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PdfStructtree.cs:L7`](src/DotPdfium.Core/Wrapper/PdfStructtree.cs#L7)

```csharp
internal  class PdfStructtree
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `internal static PdfStructtree Load(FpdfStructtreeT handle)` | `internal` | L9 |
| `constructor` | `PdfStructtree(FpdfStructtreeT handle)             : base(handle)` | `private` | L14 |
| `property` | `public bool IsNull` | `public` | L20 |
| `method` | `public int ChildrenCount()` | `public` | L26 |
| `method` | `public PdfStructelement GetChildAtIndex(int index)` | `public` | L36 |
| `method` | `protected override void Dispose(bool disposing)` | `protected` | L47 |

### `DotPdfium.Wrapper.PdfSysfontinfo`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PdfSysfontinfo.cs:L10`](src/DotPdfium.Core/Wrapper/PdfSysfontinfo.cs#L10)

```csharp
internal  class PdfSysfontinfo
```

| Member Type | Declaration Signature | Visibility | Line |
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
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PdfTextpage.cs:L12`](src/DotPdfium.Core/Wrapper/PdfTextpage.cs#L12)

```csharp
internal  class PdfTextpage
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `internal static PdfTextpage Load(FpdfTextpageT handle)` | `internal` | L14 |
| `property` | `public bool IsNull` | `public` | L22 |
| `constructor` | `PdfTextpage(FpdfTextpageT handle)             : base(handle)` | `private` | L24 |
| `property` | `public int CharCount` | `public` | L30 |
| `method` | `public string GetText()` | `public` | L36 |
| `method` | `PdfRectangle IPdfTextPage.GetCharBox(int index)` | `private` | L38 |
| `method` | `PdfPoint IPdfTextPage.GetCharOrigin(int index)` | `private` | L44 |
| `method` | `public string GetBoundedText(PdfRectangle rect)` | `public` | L56 |
| `method` | `IPdfPageObject IPdfTextPage.GetTextObject(int index)` | `private` | L59 |
| `method` | `public PdfPageobject GetTextObject(int index)` | `public` | L68 |
| `method` | `public PdfPagelink LinkLoadWebLinks()` | `public` | L81 |
| `method` | `public PdfSchhandle FindStart(string findwhat, PdfSearchFlags flags, int start_index)` | `public` | L93 |
| `method` | `public string GetText(int start_index, int matchLength)` | `public` | L110 |
| `method` | `public FSRectF GetCharBox(int index)` | `public` | L127 |
| `method` | `public bool GetLooseCharBox(int index, FSRectF rect)` | `public` | L156 |
| `method` | `public bool GetMatrix(int index, FSMatrix matrix)` | `public` | L167 |
| `method` | `public bool GetCharOrigin(int index, out double x, out double y)` | `public` | L180 |
| `method` | `public string GetBoundedText(double left, double top, double right, double bottom)` | `public` | L196 |
| `method` | `public double GetFontSize(int index)` | `public` | L206 |
| `method` | `public int GetCharIndexAtPos(double x, double y, double xTolerance, double yTolerance)` | `public` | L219 |
| `method` | `public string GetUnicode(int index)` | `public` | L229 |
| `method` | `public int IsGenerated(int index)` | `public` | L239 |
| `method` | `public int IsHyphen(int index)` | `public` | L249 |
| `method` | `public int HasUnicodeMapError(int index)` | `public` | L259 |
| `method` | `public int CountChars()` | `public` | L270 |
| `method` | `public int CountRects(int start_index, int count)` | `public` | L282 |
| `method` | `public FSRectF GetRect(int rect_index)` | `public` | L297 |
| `method` | `public string GetFontInfo(int index, out PdfFxfontFlags flags)` | `public` | L325 |
| `method` | `public int GetFontWeight(int index)` | `public` | L335 |
| `method` | `public PdfTextRenderMode GetTextRenderMode(int index)` | `public` | L345 |
| `method` | `public PdfColor GetFillColor(int index)` | `public` | L361 |
| `method` | `public PdfColor GetStrokeColor(int index)` | `public` | L377 |
| `method` | `public float GetCharAngle(int index)` | `public` | L395 |
| `method` | `public int GetCharIndexFromTextIndex(int nTextIndex)` | `public` | L405 |
| `method` | `public int GetTextIndexFromCharIndex(int nCharIndex)` | `public` | L415 |
| `method` | `protected override void Dispose(bool disposing)` | `protected` | L425 |

### `DotPdfium.Wrapper.PdfXobject`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/PdfXobject.cs:L7`](src/DotPdfium.Core/Wrapper/PdfXobject.cs#L7)

```csharp
internal  class PdfXobject
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `internal static PdfXobject Load(FpdfXobjectT handle)` | `internal` | L9 |
| `constructor` | `PdfXobject(FpdfXobjectT handle)             : base(handle)` | `private` | L14 |
| `property` | `public bool IsNull` | `public` | L20 |
| `method` | `public PdfPageobject NewFormObjectFromXObject()` | `public` | L26 |
| `method` | `protected override void Dispose(bool disposing)` | `protected` | L35 |

### `DotPdfium.Wrapper.TextMatch`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/TextMatch.cs:L6`](src/DotPdfium.Core/Wrapper/TextMatch.cs#L6)

```csharp
internal  class TextMatch
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `property` | `public string Text` | `public` | L11 |
| `property` | `public PageTextSpan TextSpan` | `public` | L15 |
| `property` | `public int Page` | `public` | L19 |
| `property` | `public int PageIndex` | `public` | L24 |
| `property` | `public PdfTextSpan TextSpanModel` | `public` | L28 |
| `property` | `PdfTextSpan IPdfSearchResult.TextSpan` | `private` | L29 |
| `property` | `public PdfRectangle Bounds` | `public` | L33 |
| `constructor` | `public TextMatch(string text, PageTextSpan textSpan, int page)` | `public` | L41 |

### `DotPdfium.Wrapper.TextMatches`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Core/Wrapper/TextMatches.cs:L7`](src/DotPdfium.Core/Wrapper/TextMatches.cs#L7)

```csharp
internal  class TextMatches
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `property` | `public int StartPage` | `public` | L12 |
| `property` | `public int EndPage` | `public` | L17 |
| `property` | `public IList<TextMatch> Items` | `public` | L22 |
| `constructor` | `public TextMatches(int startPage, int endPage, IList<TextMatch> matches)` | `public` | L30 |

## Assembly: DotPdfium.Windows

### `DotPdfium.Orientation`
- **Visibility**: `private` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Windows/PdfPrintDocument.cs:L249`](src/DotPdfium.Windows/PdfPrintDocument.cs#L249)

```csharp
private  enum Orientation
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `Portrait = 0` | `private` | L251 |
| `enum-member` | `Landscape = 1` | `private` | L252 |
| `enum-member` | `Horizontal = 0` | `public` | L18 |
| `enum-member` | `Vertical = 1` | `public` | L23 |

### `DotPdfium.PdfPrintDocument`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Windows/PdfPrintDocument.cs:L14`](src/DotPdfium.Windows/PdfPrintDocument.cs#L14)

```csharp
internal  class PdfPrintDocument
```

| Member Type | Declaration Signature | Visibility | Line |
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
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Windows/Native/WinSpool/WinSpoolDrv.cs:L47`](src/DotPdfium.Windows/Native/WinSpool/WinSpoolDrv.cs#L47)

```csharp
internal  struct DOC_INFO_1
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `public  string pDocName` | `public` | L53 |
| `field` | `public  string pOutputFile` | `public` | L58 |
| `field` | `public  string pDataType` | `public` | L63 |

### `DotPdfium.Native.WinSpool.DRIVER_INFO_3`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Windows/Native/WinSpool/WinSpoolDrv.cs:L66`](src/DotPdfium.Windows/Native/WinSpool/WinSpoolDrv.cs#L66)

```csharp
internal  struct DRIVER_INFO_3
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `public  uint cVersion` | `public` | L72 |
| `field` | `public  string pName` | `public` | L76 |
| `field` | `public  string pEnvironment` | `public` | L80 |
| `field` | `public  string pDriverPath` | `public` | L84 |
| `field` | `public  string pDataFile` | `public` | L88 |
| `field` | `public  string pConfigFile` | `public` | L92 |
| `field` | `public  string pHelpFile` | `public` | L96 |
| `field` | `public  IntPtr pDependentFiles` | `public` | L100 |
| `field` | `public  string pMonitorName` | `public` | L104 |
| `field` | `public  string pDefaultDataType` | `public` | L108 |

### `DotPdfium.Native.WinSpool.IPrinterApi`
- **Visibility**: `internal` | **Kind**: `interface` | **Source**: [`src/DotPdfium.Windows/Native/WinSpool/WinSpoolDrv.cs:L143`](src/DotPdfium.Windows/Native/WinSpool/WinSpoolDrv.cs#L143)

```csharp
internal  interface IPrinterApi
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `int OpenPrinter(string pPrinterName, out IntPtr phPrinter, ref PRINTER_DEFAULTS pDefault)` | `private` | L152 |
| `method` | `int ClosePrinter(IntPtr hPrinter)` | `private` | L158 |
| `method` | `uint StartDocPrinter(IntPtr hPrinter, uint level, ref DOC_INFO_1 di1)` | `private` | L166 |
| `method` | `int EndDocPrinter(IntPtr hPrinter)` | `private` | L172 |
| `method` | `int StartPagePrinter(IntPtr hPrinter)` | `private` | L178 |
| `method` | `int EndPagePrinter(IntPtr hPrinter)` | `private` | L184 |
| `method` | `int WritePrinter(IntPtr hPrinter, byte[] pBuf, int cbBuf, ref int pcWritten)` | `private` | L193 |
| `method` | `int GetPrinterDriver(IntPtr hPrinter, string pEnvironment, int level, IntPtr pDriverInfo, int cbBuf, ref int pcbNeeded)` | `private` | L204 |
| `method` | `int SetJob(IntPtr hPrinter, uint JobId, uint level, IntPtr pJob, uint commandRenamed)` | `private` | L214 |
| `method` | `int GetLastWin32Error()` | `private` | L219 |

### `DotPdfium.Native.WinSpool.JobControl`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Windows/Native/WinSpool/WinSpoolDrv.cs:L111`](src/DotPdfium.Windows/Native/WinSpool/WinSpoolDrv.cs#L111)

```csharp
internal  enum JobControl
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `Pause = 0x01` | `internal` | L116 |
| `enum-member` | `Resume = 0x02` | `internal` | L120 |
| `enum-member` | `Cancel = 0x03` | `internal` | L124 |
| `enum-member` | `Restart = 0x04` | `internal` | L128 |
| `enum-member` | `Delete = 0x05` | `internal` | L132 |
| `enum-member` | `Retain = 0x08` | `internal` | L136 |
| `enum-member` | `Release = 0x09` | `internal` | L140 |

### `DotPdfium.Native.WinSpool.NativeMethods`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Windows/Native/WinSpool/WinSpoolDrv.cs:L321`](src/DotPdfium.Windows/Native/WinSpool/WinSpoolDrv.cs#L321)

```csharp
internal partial class NativeMethods
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `[DllImport("winspool.drv", SetLastError = true)]         public static extern int ClosePrinter(IntPtr hPrinter)` | `public` | L329 |
| `method` | `[DllImport("winspool.drv", CharSet = CharSet.Unicode, SetLastError = true)]         public static extern int GetPrinterDriver(             IntPtr hPrinter,             string pEnvironment,             int level,             IntPtr pDriverInfo,             int cbBuf,             ref int pcbNeeded         )` | `public` | L348 |
| `method` | `[DllImport("winspool.drv", CharSet = CharSet.Unicode, SetLastError = true)]         public static extern uint StartDocPrinterW(             IntPtr hPrinter,             uint level,             [MarshalAs(UnmanagedType.Struct)] ref DOC_INFO_1 di1         )` | `public` | L365 |
| `method` | `[DllImport("winspool.drv", CharSet = CharSet.Unicode, SetLastError = true)]         public static extern int EndDocPrinter(IntPtr hPrinter)` | `public` | L378 |
| `method` | `[DllImport("winspool.drv", CharSet = CharSet.Unicode, SetLastError = true)]         public static extern int StartPagePrinter(IntPtr hPrinter)` | `public` | L387 |
| `method` | `[DllImport("winspool.drv", CharSet = CharSet.Unicode, SetLastError = true)]         public static extern int EndPagePrinter(IntPtr hPrinter)` | `public` | L396 |
| `method` | `[DllImport("winspool.drv", CharSet = CharSet.Unicode, SetLastError = true)]         public static extern int WritePrinter(             IntPtr hPrinter,             [In, Out] byte[] pBuf,             int cbBuf,             ref int pcWritten         )` | `public` | L408 |
| `method` | `[DllImport("winspool.drv", CharSet = CharSet.Unicode, SetLastError = true)]         public static extern int OpenPrinterW(             string pPrinterName,             out IntPtr phPrinter,             ref PRINTER_DEFAULTS pDefault         )` | `public` | L423 |
| `method` | `[DllImport("winspool.drv", EntryPoint = "SetJobA", SetLastError = true)]         public static extern int SetJob(             IntPtr hPrinter,             uint JobId,             uint level,             IntPtr pJob,             uint commandRenamed         )` | `public` | L444 |

### `DotPdfium.Native.WinSpool.PRINTER_ACCESS_MASK`
- **Visibility**: `internal` | **Kind**: `enum` | **Source**: [`src/DotPdfium.Windows/Native/WinSpool/WinSpoolDrv.cs:L10`](src/DotPdfium.Windows/Native/WinSpool/WinSpoolDrv.cs#L10)

```csharp
internal  enum PRINTER_ACCESS_MASK
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `enum-member` | `PRINTER_ACCESS_ADMINISTER = 0x00000004` | `internal` | L16 |
| `enum-member` | `PRINTER_ACCESS_USE = 0x00000008` | `internal` | L20 |
| `enum-member` | `PRINTER_ACCESS_MANAGE_LIMITED = 0x00000040` | `internal` | L24 |
| `enum-member` | `PRINTER_ALL_ACCESS = 0x000F000C` | `internal` | L28 |

### `DotPdfium.Native.WinSpool.PRINTER_DEFAULTS`
- **Visibility**: `internal` | **Kind**: `struct` | **Source**: [`src/DotPdfium.Windows/Native/WinSpool/WinSpoolDrv.cs:L31`](src/DotPdfium.Windows/Native/WinSpool/WinSpoolDrv.cs#L31)

```csharp
internal  struct PRINTER_DEFAULTS
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `public  string pDatatype` | `public` | L37 |
| `field` | `private  IntPtr pDevMode` | `private` | L39 |
| `field` | `public  PRINTER_ACCESS_MASK DesiredPrinterAccess` | `public` | L44 |

### `DotPdfium.Native.WinSpool.SafePrinter`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Windows/Native/WinSpool/SafePrinter.cs:L11`](src/DotPdfium.Windows/Native/WinSpool/SafePrinter.cs#L11)

```csharp
internal  class SafePrinter
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `property` | `internal static IPrinterApi Api` | `internal` | L13 |
| `constructor` | `internal SafePrinter(IntPtr hPrinter)             : base(true)` | `internal` | L15 |
| `method` | `protected override bool ReleaseHandle()` | `protected` | L25 |
| `method` | `public uint StartDocPrinter(DOC_INFO_1 di1)` | `public` | L43 |
| `method` | `public void EndDocPrinter()` | `public` | L64 |
| `method` | `public void StartPagePrinter()` | `public` | L75 |
| `method` | `public void EndPagePrinter()` | `public` | L86 |
| `method` | `public void WritePrinter(byte[] buffer, int size)` | `public` | L99 |
| `method` | `public IEnumerable<string> GetPrinterDriverDependentFiles()` | `public` | L112 |
| `method` | `internal static IEnumerable<string> ReadMultiSz(IntPtr ptr)` | `internal` | L146 |
| `method` | `public static SafePrinter OpenPrinter(string printerName, ref PRINTER_DEFAULTS defaults)` | `public` | L185 |

### `DotPdfium.Native.WinSpool.WinSpoolPrinterApi`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Windows/Native/WinSpool/WinSpoolDrv.cs:L222`](src/DotPdfium.Windows/Native/WinSpool/WinSpoolDrv.cs#L222)

```csharp
internal  class WinSpoolPrinterApi
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `public static readonly WinSpoolPrinterApi Instance` | `public` | L227 |
| `method` | `public int OpenPrinter(string pPrinterName, out IntPtr phPrinter, ref PRINTER_DEFAULTS pDefault)` | `public` | L236 |
| `method` | `public int ClosePrinter(IntPtr hPrinter)` | `public` | L244 |
| `method` | `public uint StartDocPrinter(IntPtr hPrinter, uint level, ref DOC_INFO_1 di1)` | `public` | L253 |
| `method` | `public int EndDocPrinter(IntPtr hPrinter)` | `public` | L261 |
| `method` | `public int StartPagePrinter(IntPtr hPrinter)` | `public` | L268 |
| `method` | `public int EndPagePrinter(IntPtr hPrinter)` | `public` | L275 |
| `method` | `public int WritePrinter(IntPtr hPrinter, byte[] pBuf, int cbBuf, ref int pcWritten)` | `public` | L285 |
| `method` | `public int GetPrinterDriver(IntPtr hPrinter, string pEnvironment, int level, IntPtr pDriverInfo, int cbBuf, ref int pcbNeeded)` | `public` | L298 |
| `method` | `public int SetJob(IntPtr hPrinter, uint JobId, uint level, IntPtr pJob, uint commandRenamed)` | `public` | L310 |
| `method` | `public int GetLastWin32Error()` | `public` | L317 |

### `DotPdfium.Printing.PdfDocumentPrinter`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`src/DotPdfium.Windows/Printing/PdfDocumentPrinter.cs:L12`](src/DotPdfium.Windows/Printing/PdfDocumentPrinter.cs#L12)

```csharp
internal sealed class PdfDocumentPrinter
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private readonly IPdfDocument _document` | `private` | L14 |
| `constructor` | `public PdfDocumentPrinter(IPdfDocument document)` | `public` | L16 |
| `method` | `public PrintDocument CreatePrintDocument()` | `public` | L22 |
| `method` | `public PrintDocument CreatePrintDocument(PdfPrintMode printMode)` | `public` | L28 |
| `method` | `public PrintDocument CreatePrintDocument(PdfPrintSettings settings)` | `public` | L34 |

## Assembly: PdfiumViewer

### `PdfiumViewer.CachedLink`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`PdfiumViewer/PdfiumViewer/PageCache.cs:L63`](PdfiumViewer/PdfiumViewer/PageCache.cs#L63)

```csharp
internal  class CachedLink
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `property` | `public IPdfPageLink Link` | `public` | L68 |
| `property` | `public Rectangle Bounds` | `public` | L72 |
| `constructor` | `public CachedLink(IPdfPageLink link, Rectangle bounds)` | `public` | L79 |

### `PdfiumViewer.CharacterHelper`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`PdfiumViewer/PdfiumViewer/CharacterMarker.cs:L241`](PdfiumViewer/PdfiumViewer/CharacterMarker.cs#L241)

```csharp
internal  class CharacterHelper
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `public static int GetSelectedHandle(Point p, RectangleF rectangle)` | `public` | L248 |
| `method` | `public static RectangleF GetHandleRect(int index, RectangleF rectangle)` | `public` | L280 |
| `method` | `private static PointF GetHandle(int index, RectangleF rectangle)` | `private` | L289 |
| `method` | `public static float Distance(float deltaX, float deltaY)` | `public` | L347 |
| `method` | `public static float Direction(float deltaX, float deltaY)` | `public` | L357 |

### `PdfiumViewer.CharacterMarker`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`PdfiumViewer/PdfiumViewer/CharacterMarker.cs:L12`](PdfiumViewer/PdfiumViewer/CharacterMarker.cs#L12)

```csharp
internal  class CharacterMarker
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `property` | `public int Page` | `public` | L17 |
| `property` | `public List<ObjectInformation> ObjectInformation` | `public` | L21 |
| `field` | `private  List<ObjectInformation> _objectInformation` | `private` | L23 |
| `constructor` | `public CharacterMarker(int page, List<ObjectInformation> objectInformation)` | `public` | L29 |
| `method` | `public void Draw(PdfRenderer renderer, Graphics graphics)` | `public` | L40 |
| `method` | `private void TransformRect(Rectangle bounds, PdfRenderer renderer, Graphics graphics, ObjectInformation info, Pen penHighlight)` | `private` | L59 |
| `method` | `private void DrawControlPoints(Rectangle bounds, Graphics graphics, bool all = true)` | `private` | L79 |
| `method` | `private void DrawLine(PdfRenderer renderer, Graphics graphics, List<ObjectInformation> objects, Pen pen, Pen penHighlight)` | `private` | L108 |

### `PdfiumViewer.Constants`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`PdfiumViewer/PdfiumViewer/Win32.cs:L196`](PdfiumViewer/PdfiumViewer/Win32.cs#L196)

```csharp
internal static class Constants
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `public const int SB_HORZ` | `public` | L201 |
| `field` | `public const int SB_VERT` | `public` | L205 |
| `field` | `public const int SB_CTL` | `public` | L209 |
| `field` | `public const int SB_BOTH` | `public` | L213 |
| `field` | `public const int SIF_RANGE` | `public` | L218 |
| `field` | `public const int SIF_PAGE` | `public` | L222 |
| `field` | `public const int SIF_POS` | `public` | L226 |
| `field` | `public const int SIF_DISABLENOSCROLL` | `public` | L230 |
| `field` | `public const int SIF_TRACKPOS` | `public` | L234 |
| `field` | `public const int SIF_ALL` | `public` | L238 |
| `field` | `public const int WM_HSCROLL` | `public` | L243 |
| `field` | `public const int WM_VSCROLL` | `public` | L247 |
| `field` | `public const int WM_SETCURSOR` | `public` | L251 |
| `field` | `public const int WM_MOUSEWHEEL` | `public` | L255 |
| `field` | `public const int SB_LINEUP` | `public` | L260 |
| `field` | `public const int SB_LINELEFT` | `public` | L264 |
| `field` | `public const int SB_LINEDOWN` | `public` | L268 |
| `field` | `public const int SB_LINERIGHT` | `public` | L272 |
| `field` | `public const int SB_PAGEUP` | `public` | L276 |
| `field` | `public const int SB_PAGELEFT` | `public` | L280 |
| `field` | `public const int SB_PAGEDOWN` | `public` | L284 |
| `field` | `public const int SB_PAGERIGHT` | `public` | L288 |
| `field` | `public const int SB_THUMBPOSITION` | `public` | L292 |
| `field` | `public const int SB_THUMBTRACK` | `public` | L296 |
| `field` | `public const int SB_TOP` | `public` | L300 |
| `field` | `public const int SB_LEFT` | `public` | L304 |
| `field` | `public const int SB_BOTTOM` | `public` | L308 |
| `field` | `public const int SB_RIGHT` | `public` | L312 |
| `field` | `public const int SB_ENDSCROLL` | `public` | L316 |
| `field` | `public const int WS_HSCROLL` | `public` | L321 |
| `field` | `public const int WS_VSCROLL` | `public` | L325 |
| `field` | `public const uint SW_SCROLLCHILDREN` | `public` | L330 |
| `field` | `public const uint SW_INVALIDATE` | `public` | L334 |

### `PdfiumViewer.DeleBoundedEdit`
- **Visibility**: `internal` | **Kind**: `delegate` | **Source**: [`PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L60`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L60)

```csharp
internal  delegate DeleBoundedEdit
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `internal delegate void DeleBoundedEdit(int page, IPdfPageObject pdfobject);` | `internal` | L60 |

### `PdfiumViewer.DragState`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`PdfiumViewer/PdfiumViewer/PageState.cs:L11`](PdfiumViewer/PdfiumViewer/PageState.cs#L11)

```csharp
internal  class DragState
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `property` | `public IPdfPageLink Link` | `public` | L16 |
| `property` | `public Point Location` | `public` | L20 |

### `PdfiumViewer.MouseState`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`PdfiumViewer/PdfiumViewer/PageState.cs:L23`](PdfiumViewer/PdfiumViewer/PageState.cs#L23)

```csharp
internal  class MouseState
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `property` | `public Point MouseLocation` | `public` | L28 |
| `property` | `public PdfPagePoint PdfLocation` | `public` | L32 |
| `property` | `public int CharacterIndex` | `public` | L36 |

### `PdfiumViewer.ObjectInformation`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`PdfiumViewer/PdfiumViewer/ObjectInformation.cs:L12`](PdfiumViewer/PdfiumViewer/ObjectInformation.cs#L12)

```csharp
internal  class ObjectInformation
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `constructor` | `public ObjectInformation(int page, IPdfPageObject pdfPageobject, List<int> indexs, PdfPageObjectType fpdfPageObj, RectangleF bounds)` | `public` | L22 |
| `property` | `public int Page` | `public` | L34 |
| `property` | `public List<int> Indexs` | `public` | L39 |
| `property` | `public PdfPageObjectType PageObjType` | `public` | L44 |
| `property` | `public RectangleF ObjBounds` | `public` | L49 |
| `property` | `public bool Highlight` | `public` | L54 |
| `property` | `public bool IsSelect` | `public` | L59 |
| `property` | `public IPdfPageObject PdfPageobject` | `public` | L64 |
| `property` | `public Rectangle ObjRectangle` | `public` | L69 |
| `property` | `public Rectangle ObjMoveRectangle` | `public` | L74 |
| `property` | `public float Direction` | `public` | L79 |
| `property` | `public PointF DirectionEnd` | `public` | L84 |
| `property` | `public bool IsObjectValid` | `public` | L89 |
| `property` | `public List<ObjectInformation> SubObjectInformations` | `public` | L94 |
| `method` | `public override bool Equals(object obj)` | `public` | L101 |
| `method` | `public override int GetHashCode()` | `public` | L114 |

### `PdfiumViewer.PageCache`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`PdfiumViewer/PdfiumViewer/PageCache.cs:L10`](PdfiumViewer/PdfiumViewer/PageCache.cs#L10)

```csharp
internal  class PageCache
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `property` | `public List<CachedLink> CachedLinks` | `public` | L15 |
| `property` | `public Rectangle Bounds` | `public` | L19 |
| `property` | `public Rectangle OuterBounds` | `public` | L23 |
| `property` | `public Image Image` | `public` | L27 |
| `property` | `public List<ObjectInformation> ObjectInformation` | `public` | L31 |
| `field` | `private  bool dispose` | `private` | L32 |
| `method` | `private void Dispose(bool disposing)` | `private` | L33 |
| `method` | `public void Close()` | `public` | L48 |
| `method` | `void IDisposable.Dispose()` | `private` | L52 |

### `PdfiumViewer.ScrollProperties`
- **Visibility**: `private` | **Kind**: `class` | **Source**: [`PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L780`](PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L780)

```csharp
private  class ScrollProperties
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  int _smallChange` | `private` | L782 |
| `field` | `private  int _largeChange` | `private` | L783 |
| `field` | `private readonly int _orientation` | `private` | L784 |
| `field` | `private readonly CustomScrollControl _parentControl` | `private` | L785 |
| `constructor` | `public ScrollProperties(CustomScrollControl container, int orientation)` | `public` | L792 |
| `property` | `public int Maximum` | `public` | L803 |
| `property` | `public int Value` | `public` | L808 |
| `property` | `public bool Visible` | `public` | L813 |
| `property` | `public int LargeChange` | `public` | L818 |
| `property` | `public int SmallChange` | `public` | L827 |
| `method` | `public void UpdateScrollInfo()` | `public` | L836 |

### `PdfiumViewer.ShadeBorder`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`PdfiumViewer/PdfiumViewer/ShadeBorder.cs:L11`](PdfiumViewer/PdfiumViewer/ShadeBorder.cs#L11)

```csharp
internal  class ShadeBorder
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `public static readonly Padding Size` | `public` | L16 |
| `field` | `private  bool _disposed` | `private` | L17 |
| `field` | `private  TextureBrush _n` | `private` | L18 |
| `field` | `private  Image _ne` | `private` | L19 |
| `field` | `private  TextureBrush _e` | `private` | L20 |
| `field` | `private  Image _se` | `private` | L21 |
| `field` | `private  TextureBrush _s` | `private` | L22 |
| `field` | `private  Image _sw` | `private` | L23 |
| `field` | `private  TextureBrush _w` | `private` | L24 |
| `field` | `private  Image _nw` | `private` | L25 |
| `constructor` | `public ShadeBorder()` | `public` | L30 |
| `method` | `public void Draw(Graphics graphics, Rectangle bounds)` | `public` | L47 |
| `method` | `public void Dispose()` | `public` | L126 |

### `PdfiumViewer.ShearMarker`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`PdfiumViewer/PdfiumViewer/ShearMarker.cs:L10`](PdfiumViewer/PdfiumViewer/ShearMarker.cs#L10)

```csharp
internal  class ShearMarker
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `private  Rectangle _currRect` | `private` | L12 |
| `property` | `public int Page` | `public` | L16 |
| `property` | `public Rectangle Rectangle` | `public` | L20 |
| `property` | `public Rectangle MoveRectangle` | `public` | L24 |
| `constructor` | `public ShearMarker(int page, Rectangle currRect)` | `public` | L30 |
| `method` | `public void Draw(PdfRenderer renderer, Graphics graphics)` | `public` | L40 |
| `method` | `private void DrawInfoPanel(Graphics g, Rectangle rect)` | `private` | L73 |

### `PdfiumViewer.SizeInfo`
- **Visibility**: `private` | **Kind**: `class` | **Source**: [`PdfiumViewer/PdfiumViewer/AnnotMarker.cs:L151`](PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L151)

```csharp
private  class SizeInfo
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `property` | `public SizeF size` | `public` | L156 |
| `property` | `public string context` | `public` | L160 |
| `constructor` | `public SizeInfo(SizeF size, string context)` | `public` | L166 |

### `PdfiumViewer.StreamExtensions`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`PdfiumViewer/PdfiumViewer/StreamExtensions.cs:L8`](PdfiumViewer/PdfiumViewer/StreamExtensions.cs#L8)

```csharp
internal static class StreamExtensions
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `public static byte[] ToByteArray(Stream stream)` | `public` | L15 |
| `method` | `private static byte[] ReadBytesFast(Stream stream)` | `private` | L31 |
| `method` | `private static byte[] ReadBytesSlow(Stream stream)` | `private` | L52 |
| `method` | `public static void CopyStream(Stream from, Stream to)` | `public` | L67 |

### `PdfiumViewer.TextEditFontCacheEntry`
- **Visibility**: `private` | **Kind**: `class` | **Source**: [`PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L98`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L98)

```csharp
private sealed class TextEditFontCacheEntry
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `constructor` | `public TextEditFontCacheEntry(string fontPath, HashSet<int> codePoints, IPdfFont font)` | `public` | L106 |
| `property` | `public string FontPath` | `public` | L116 |
| `property` | `public HashSet<int> CodePoints` | `public` | L120 |
| `property` | `public IPdfFont Font` | `public` | L124 |

### `PdfiumViewer.TextSelectionState`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`PdfiumViewer/PdfiumViewer/PageState.cs:L39`](PdfiumViewer/PdfiumViewer/PageState.cs#L39)

```csharp
internal  class TextSelectionState
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `property` | `public int StartPage` | `public` | L44 |
| `property` | `public int StartIndex` | `public` | L48 |
| `property` | `public int EndPage` | `public` | L52 |
| `property` | `public int EndIndex` | `public` | L56 |
| `method` | `public TextSelectionState GetNormalized()` | `public` | L62 |

### `PdfiumViewer.Util`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`PdfiumViewer/PdfiumViewer/Win32.cs:L337`](PdfiumViewer/PdfiumViewer/Win32.cs#L337)

```csharp
internal static class Util
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `public static int LOWORD(IntPtr value)` | `public` | L344 |
| `method` | `public static int HIWORD(IntPtr value)` | `public` | L350 |
| `method` | `public static int LOWORD(int value)` | `public` | L356 |
| `method` | `public static int HIWORD(int value)` | `public` | L362 |
| `method` | `public static int SignedHIWORD(IntPtr value)` | `public` | L368 |
| `method` | `public static int SignedLOWORD(IntPtr value)` | `public` | L374 |
| `method` | `public static int SignedHIWORD(int value)` | `public` | L380 |
| `method` | `public static int SignedLOWORD(int value)` | `public` | L386 |

### `PdfiumViewer.WheelFilter`
- **Visibility**: `private` | **Kind**: `class` | **Source**: [`PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L354`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L354)

```csharp
private  class WheelFilter
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `method` | `public bool PreFilterMessage(ref Message m)` | `public` | L361 |

### `PdfiumViewer.Win32`
- **Visibility**: `internal` | **Kind**: `class` | **Source**: [`PdfiumViewer/PdfiumViewer/Win32.cs:L7`](PdfiumViewer/PdfiumViewer/Win32.cs#L7)

```csharp
internal static class Win32
```

| Member Type | Declaration Signature | Visibility | Line |
| --- | --- | --- | --- |
| `field` | `public const int SB_HORZ` | `public` | L12 |
| `field` | `public const int SB_VERT` | `public` | L16 |
| `field` | `public const int SB_CTL` | `public` | L20 |
| `field` | `public const int SB_BOTH` | `public` | L24 |
| `field` | `public const int SIF_RANGE` | `public` | L29 |
| `field` | `public const int SIF_PAGE` | `public` | L33 |
| `field` | `public const int SIF_POS` | `public` | L37 |
| `field` | `public const int SIF_DISABLENOSCROLL` | `public` | L41 |
| `field` | `public const int SIF_TRACKPOS` | `public` | L45 |
| `field` | `public const int SIF_ALL` | `public` | L49 |
| `field` | `public const int WM_HSCROLL` | `public` | L54 |
| `field` | `public const int WM_VSCROLL` | `public` | L58 |
| `field` | `public const int SB_LINEUP` | `public` | L63 |
| `field` | `public const int SB_LINELEFT` | `public` | L67 |
| `field` | `public const int SB_LINEDOWN` | `public` | L71 |
| `field` | `public const int SB_LINERIGHT` | `public` | L75 |
| `field` | `public const int SB_PAGEUP` | `public` | L79 |
| `field` | `public const int SB_PAGELEFT` | `public` | L83 |
| `field` | `public const int SB_PAGEDOWN` | `public` | L87 |
| `field` | `public const int SB_PAGERIGHT` | `public` | L91 |
| `field` | `public const int SB_THUMBPOSITION` | `public` | L95 |
| `field` | `public const int SB_THUMBTRACK` | `public` | L99 |
| `field` | `public const int SB_TOP` | `public` | L103 |
| `field` | `public const int SB_LEFT` | `public` | L107 |
| `field` | `public const int SB_BOTTOM` | `public` | L111 |
| `field` | `public const int SB_RIGHT` | `public` | L115 |
| `field` | `public const int SB_ENDSCROLL` | `public` | L119 |
| `field` | `public const int WS_HSCROLL` | `public` | L124 |
| `field` | `public const int WS_VSCROLL` | `public` | L128 |
| `field` | `public const int WM_SETCURSOR` | `public` | L133 |
| `field` | `public const int WM_MOUSEWHEEL` | `public` | L137 |
| `method` | `[DllImport("user32.dll", EntryPoint = "ScrollWindowEx")]         public static extern int ScrollWindowEx(HandleRef hWnd, int dx, int dy, IntPtr prcScroll, ref RECT prcClip, IntPtr hrgnUpdate, ref RECT prcUpdate, uint flags)` | `public` | L151 |
| `method` | `[DllImport("user32.dll", EntryPoint = "GetScrollInfo")]         [return: MarshalAs(UnmanagedType.Bool)]         public static extern bool GetScrollInfo(HandleRef hwnd, int fnBar, ScrollInfo lpsi)` | `public` | L161 |
| `method` | `[DllImport("user32.dll", EntryPoint = "SetScrollInfo")]         public static extern int SetScrollInfo(HandleRef hwnd, int fnBar, [In] ScrollInfo lpsi, bool fRedraw)` | `public` | L173 |
| `method` | `[DllImport("user32.dll", EntryPoint = "SendMessage", CharSet = CharSet.Auto)]         public static extern UIntPtr SendMessage(IntPtr handle, int message, IntPtr wParam, IntPtr lParam)` | `public` | L184 |
| `method` | `[DllImport("user32.dll", EntryPoint = "WindowFromPoint")]         public static extern IntPtr WindowFromPoint(Point pt)` | `public` | L192 |

