# DotPdfium Usage Guide

DotPdfium is a .NET wrapper around Google's Pdfium. This document is based on the test cases
(`DotPdfiumTests` and `DotPdfium.TestNet8`) in the repository and documents the accurate API usage for developers.

## Table of Contents

1. [Feature Overview](#feature-overview)
2. [Installation & References](#installation--references)
3. [Quick Start](#quick-start)
4. [Document Loading](#document-loading)
5. [Page Rendering](#page-rendering)
6. [Text Extraction & Search](#text-extraction--search)
7. [Page Editing (Text / Image / Watermark)](#page-editing-text--image--watermark)
8. [Split / Merge / Import / Delete / Rotate](#split--merge--import--delete--rotate)
9. [Metadata & Signatures](#metadata--signatures)
10. [Font Loading](#font-loading)
11. [Resource Disposal & Exception Handling](#resource-disposal--exception-handling)
12. [Native Library Deployment](#native-library-deployment)

---

## Feature Overview

- Load PDF: from path / byte array / stream (`PdfDocument.Load`)
- Create a blank document (`PdfDocument.CreateNew`)
- Page rendering: image stream / `Image` / `PdfBitmap` / thumbnail
- Text extraction and full-text search (`GetPdfText` / `GetBoundedText` / `SearchProvider.Search`)
- Page editing: add pages, add text, add images, watermark
- Split (`GetPage`), merge (`MergePage`), import (`ImportPage`), delete (`DeletePage`), rotate (`RotatePage`), N-up (`IO.ImportNPagesToOne`)
- Metadata (title / author / version / page labels), signature info, bookmarks, annotations, forms

> Note: This library requires the matching pdfium native binary (Windows: `pdfium.dll`, Linux: `libpdfium.so`, macOS: `libpdfium.dylib`),
> and it must match the process bitness (x86 / x64 / arm64). See [bblanchon/pdfium-binaries](https://github.com/bblanchon/pdfium-binaries) or the NuGet package `bblanchon.PDFium`.

---

## Installation & References

**NuGet (recommended)**

```bash
dotnet add package bblanchon.PDFium
```

**Manual reference**

- Add `DotPdfium.dll` to your project references.
- Place the pdfium native library matching your platform bitness into the output directory or the system `PATH`.

**Custom native library path**

Use the `PdfiumResolver.Resolve` event to customize the native library load path per platform (see the `AddPdfiumResolver` example in `DotPdfiumTests`):

```csharp
PdfiumResolver.Resolve += (s, e) =>
{
    if (e.OSPlatform == OSPlatform.Windows)
        e.PdfiumFileName = Path.Combine("runtimes", "win-x64", "native", "pdfium.dll");
    else if (e.OSPlatform == OSPlatform.Linux)
        e.PdfiumFileName = Path.Combine("runtimes", "linux-x64", "native", "libpdfium.so");
    else if (e.OSPlatform == OSPlatform.OSX)
        e.PdfiumFileName = Path.Combine("runtimes", "osx-arm64", "native", "libpdfium.dylib");
};
```

---

## Quick Start

```csharp
using DotPdfium;
using DotPdfium.Native.Enums;
using DotPdfium.Wrapper;

using (var doc = PdfDocument.Load("sample.pdf"))
{
    // Render page 0 as an image stream (PNG), with dpiX/dpiY = 96
    using (var stream = doc.Renderer.RenderStream(0, 96, 96, PdfRenderFlags.None))
    using (var fs = File.Create("page0.png"))
    {
        stream.CopyTo(fs);
    }

    // Extract text from page 0
    string pageText = doc.Pages[0].GetPdfText();

    // Full-text search
    var matches = doc.SearchProvider.Search("keyword", matchCase: false, wholeWord: false);
    foreach (var m in matches.Items)
        Console.WriteLine($"Page {m.Page}: {m.Text}");
}
```

---

## Document Loading

`PdfDocument.Load` provides three overloads accepting `byte[]`, `string path`, and `Stream` respectively. All support an optional `password` parameter (for encrypted PDFs).

```csharp
// Load from byte array
var bytes = File.ReadAllBytes("about_blank.pdf");
using (var doc = PdfDocument.Load(bytes)) { /* ... */ }

// Load from path
using (var doc = PdfDocument.Load("about_blank.pdf")) { /* ... */ }

// Load from stream
using (var stream = new MemoryStream(File.ReadAllBytes("about_blank.pdf")))
using (var doc = PdfDocument.Load(stream)) { /* ... */ }

// Encrypted PDF (wrong password throws PdfException)
using (var doc = PdfDocument.Load(stream, "correct-password")) { /* ... */ }

// Create a blank document (PageCount == 0)
using (var doc = PdfDocument.CreateNew())
{
    Console.WriteLine(doc.PageCount); // 0
    Console.WriteLine(doc.IsNull);    // False
}
```

**Notes**

- A missing path or a `null` stream throws `ArgumentNullException`.
- An empty byte array: may return `IsNull == true` or may throw; handle both cases.
- `Dispose` can be called safely multiple times.
- `doc.IsNull` indicates whether the document handle is valid.
- `doc.PageCount` returns the total page count.

---

## Page Rendering

### Core entry points

- `doc.Renderer` (`PdfDocumentRenderer`): provides the `RenderStream` / `Render` overload family.
- `doc.Pages[i]` (`PdfPage`): directly provides `RenderStream` / `Render` / `RenderBitmap` / `RenderThumbnail`.

### 1) Render as image stream (cross-platform, no UI dependency)

```csharp
using (var doc = PdfDocument.Load("sample.pdf"))
{
    // Render the whole page by DPI
    using (var stream = doc.Renderer.RenderStream(0, 96, 96, PdfRenderFlags.None)) { /* ... */ }

    // Render the whole page at a specified output size (pixels)
    int w = (int)doc.Pages[0].Width * 4 / 3;
    int h = (int)doc.Pages[0].Height * 4 / 3;
    using (var stream = doc.Pages[0].RenderStream(
        w, h, 96, 96, PdfRotation.Rotate0,
        PdfRenderFlags.Annotations | PdfRenderFlags.CorrectFromDpi))
    { /* ... */ }
}
```

### 2) Clipped-region rendering

```csharp
// Clip a region starting at (16, 283) with size 555x316 from the whole page
using (var image = doc.Pages[0].Render(
    (int)doc.Pages[0].Width, (int)doc.Pages[0].Height,
    16, 283, 555, 316,   // clipX, clipY, clipWidth, clipHeight
    0, 0,                 // dpiX, dpiY
    PdfRotation.Rotate0,
    PdfRenderFlags.None))
{
    // image.Width == 555, image.Height == 316
}

// Stream version (same clip parameters)
using (var stream = doc.Pages[0].RenderStream(
    (int)doc.Pages[0].Width, (int)doc.Pages[0].Height,
    16, 283, 555, 316,
    0, 0,
    PdfRotation.Rotate0,
    PdfRenderFlags.None))
{ /* ... */ }
```

### 3) Render to `Image` (NETFRAMEWORK / WINDOWS only)

```csharp
// Render the whole page to an Image by DPI
using (var image = doc.Renderer.Render(0, 96, 96, PdfRenderFlags.None))
{
    pictureBox.Image = (Image)image.Clone();
}
```

### 4) Render to GDI `Graphics` (desktop environment)

```csharp
var page = doc.Pages[0];
using (var image = new Bitmap((int)page.Width, (int)page.Height))
using (var g = Graphics.FromImage(image))
{
    page.Render(g, g.DpiX, g.DpiY,
        new Rectangle(0, 0, image.Width, image.Height),
        PdfRotation.Rotate0, PdfRenderFlags.None);
    image.Save("render.png");
}
```

### 5) Get raw BGRA bitmap (`PdfBitmap`)

```csharp
using (var doc = PdfDocument.Load("viewer_ref.pdf"))
using (var bitmap = doc.Pages[0].RenderBitmap(320, 240, PdfRotation.Rotate0, PdfRenderFlags.Annotations))
{
    // bitmap.Format == PdfBitmapFormats.BGRA
    // bitmap.Width / Height / Stride / Scan0
    IntPtr scan0 = bitmap.Scan0;
    if (scan0 != IntPtr.Zero)
    {
        int bytes = bitmap.Stride * bitmap.Height;
        byte[] pixels = new byte[bytes];
        System.Runtime.InteropServices.Marshal.Copy(scan0, pixels, 0, bytes);
    }
}
```

### 6) Thumbnail

```csharp
using (var doc = PdfDocument.Load("simple_thumbnail.pdf"))
{
    for (int i = 0; i < doc.PageCount; i++)
    {
        var thumb = doc.Pages[i].RenderThumbnail(); // may be null
    }
}
```

### Render flags (`PdfRenderFlags`)

| Flag | Description |
| --- | --- |
| `None` | No special handling |
| `Annotations` | Render annotations / form appearances |
| `Transparent` | Transparent background |
| `ForPrinting` | Optimize rendering for printing |
| `CorrectFromDpi` | Correct output size by DPI |

Flags can be combined with `|`, e.g. `PdfRenderFlags.Annotations | PdfRenderFlags.CorrectFromDpi`.

> Note: In `doc.Renderer.RenderStream(page, dpiX, dpiY, flags)`, the third and fourth parameters are **DPI (float)**,
> not pixel width/height. Use the overload that takes `width` / `height` parameters when you need to specify pixel size.

---

## Text Extraction & Search

### Extract whole-page text

```csharp
using (var doc = PdfDocument.Load("text_render_mode.pdf"))
{
    string text = doc.Pages[0].GetPdfText(); // e.g. "fill\r\nstroke\0"
}
```

### Extract text from a region

```csharp
// Device coordinates (x1, y1, x2, y2)
string text = doc.Pages[0].GetBoundedText(235, 238, 327, 287); // "fill"

// Overload with specified render width/height
string text2 = doc.Pages[0].GetBoundedText(left, top, right, bottom, renderWidth, renderHeight);
```

### Get word by position

```csharp
var page = doc.Pages[0];
PointF p = new PointF(100f, 200f);
if (page.GetWordAtPosition(p, 4, 4, out var span))
{
    string word = page.GetPdfText(span);
}
```

### Full-text search

```csharp
var matches = doc.SearchProvider.Search("fill", matchCase: false, wholeWord: false);
foreach (var m in matches.Items)
    Console.WriteLine($"Page {m.Page}: {m.Text} (offset {m.TextSpan.Offset}, length {m.TextSpan.Length})");
```

`Search` overloads:

| Signature | Description |
| --- | --- |
| `Search(text, matchCase, wholeWord)` | Search the whole document |
| `Search(text, matchCase, wholeWord, page)` | Search a single page |
| `Search(text, matchCase, wholeWord, startPage, endPage, isNext = true)` | Search a page range |

**Return value `TextMatches`**: contains `StartPage`, `EndPage`, `Items` (`IList<TextMatch>`).

**`TextMatch`** properties: `Text` (matched text), `Page` (page index), `TextSpan` (`PageTextSpan`, with `Page` / `Offset` / `Length`).

**Boundary behavior**

- Searching for non-existent text: returns an empty `Items` (no exception).
- Searching for an empty string: returns an empty `Items`.
- `matchCase: true` is case-sensitive (e.g. `"FILL"` does not match `"fill"`).

### Coordinate conversion

`PdfPage` provides coordinate conversion methods (for converting between PDF user space and device coordinates):

```csharp
var page = doc.Pages[0];
PointF pdfPoint = page.PointToPdf(devicePoint);          // device -> PDF
PointF logical = page.PointToLogicalPdf(devicePoint);    // device -> logical PDF
var fsPoint = page.PageToDevice(0, 0, (int)page.Width, (int)page.Height,
                                PdfRotation.Rotate0, pdfPoint.X, pdfPoint.Y);
```

---

## Page Editing (Text / Image / Watermark)

### Create a new document and add pages

```csharp
using (var doc = PdfDocument.CreateNew())
{
    var page = doc.Pages.Add(612, 792);   // width 612, height 792 (points)
    Console.WriteLine($"{page.Width}x{page.Height}");
    doc.Save("out.pdf");
}
```

### Add text (`AddString`)

`AddString` supports three font sources: a loaded font (`PdfFont`), a standard font name, or the document default font `FontT`.

```csharp
using (var doc = PdfDocument.CreateNew())
{
    var page = doc.Pages.Add(612, 792);

    // Method 1: load a TTF font then use the default font FontT
    doc.LoadFont(@"C:\Windows\Fonts\simhei.ttf");
    page.AddString("This is the first sentence.", 10, 50, 12, System.Drawing.Color.Black);

    // Method 2: use a standard PDF font name (no loading needed, but no CJK support)
    page.AddString("Hello World", 10, 80, 12, System.Drawing.Color.Black,
                   StandardPDFFonts.TimesNewRoman);

    doc.Save("out.pdf");
}
```

`AddString` full signature (one of the core overloads):

```csharp
bool AddString(
    string text,
    float posX, float posY, float font_size,
    Color fillColor,
    PdfFont font,                       // or string fontName
    float scalex = 1f, float scaley = 1f,
    float rotate = 0, float shear = 0,
    string blend = BlendMode.Darken,
    PdfTextRenderMode render_mode = PdfTextRenderMode.Fill,
    Color? strokeColor = null,
    float strokeWidth = 0.2f);
```

> Note: Before using the `AddString(text, posX, posY, font_size, fillColor)` overload that relies on `doc.FontT`,
> you must call `doc.LoadFont(...)` first, otherwise an `ArgumentException` ("LoadFont must be call before AddString") is thrown.

### Add image (`AddImage`)

Images can be added from a file path, `Stream`, or `Image`.

```csharp
using (var doc = PdfDocument.CreateNew())
{
    var page = doc.Pages.Add(612, 792);

    // From path
    page.AddImage("mona_lisa.jpg", 50, 100);

    // From stream
    using (var stream = new MemoryStream(File.ReadAllBytes("mona_lisa.jpg")))
        page.AddImage(stream, 50, 100);

    // From Image
    var image = Image.FromFile("mona_lisa.jpg", true);
    page.AddImage(image, 50, 100);

    doc.Save("out.pdf");
}
```

### Watermark (`doc.Watermark.WaterMark`)

```csharp
using (var doc = PdfDocument.CreateNew())
{
    doc.Pages.Add(612, 792);
    doc.LoadFont(@"C:\Windows\Fonts\simhei.ttf");

    doc.Watermark.WaterMark(
        "Watermark text",
        20,
        Color.FromArgb(50, 255, 0, 0),          // semi-transparent red
        totleHeight: 120,
        render_mode: PdfTextRenderMode.Stroke);  // or PdfTextRenderMode.Fill

    doc.Save("out.pdf");
}
```

> Note: You must call `LoadFont` before using the watermark.

---

## Split / Merge / Import / Delete / Rotate

> `GetPage` / `MergePage` / `ImportPage` are extension methods located in the `DotPdfium` namespace (`PdfSupport` class).
> Add `using DotPdfium;` before use.

### Split (`GetPage`)

```csharp
using (var doc = PdfDocument.Load("viewer_ref.pdf"))
{
    // Extract a single page
    var single = doc.GetPage(0);            // PageCount == 1

    // Extract multiple pages (index 1, 2, 3)
    var multi = doc.GetPage(1, 2, 3);       // PageCount == 3
}
```

### Merge (`MergePage`)

```csharp
using (var a = PdfDocument.Load("a.pdf"))
using (var b = PdfDocument.Load("b.pdf"))
{
    a.MergePage(b);   // append all pages of b to a
    a.Save("merged.pdf");
}
```

### Import (`ImportPage`)

```csharp
using (var doc = PdfDocument.Load("target.pdf"))
using (var src = PdfDocument.Load("source.pdf"))
{
    doc.ImportPage(src, 1);   // insert all pages of src into doc at index 1
    doc.Save("out.pdf");
}
```

### Delete page

```csharp
doc.DeletePage(0);            // delete page 0 (equivalent to doc.Pages.RemoveAt(0))
```

### Rotate page

```csharp
doc.RotatePage(0, PdfRotation.Rotate90);  // Rotate0 / Rotate90 / Rotate180 / Rotate270
```

### Page collection operations (`doc.Pages`, `FpdfPageCollection`)

```csharp
// Append page i of the source document to the end of the target document
bool added = destDoc.Pages.Add(srcDoc, i);

// Insert a source document page at a specific position
bool inserted = destDoc.Pages.Insert(index, srcDoc, 0, 1);

// Remove a page by index
destDoc.Pages.RemoveAt(0);
```

### N-up (`doc.IO.ImportNPagesToOne`)

```csharp
using (var doc = PdfDocument.Load("rectangles_multi_pages.pdf"))
{
    using (var doc1 = doc.IO.ImportNPagesToOne(612 * 2, 792))
    {
        Console.WriteLine(doc1.Pages[0].Width); // 1224
    }
}
```

> Note: `ImportNPagesToOne` is a destructive operation — it replaces the current document handle and returns the merged document.

---

## Metadata & Signatures

### Metadata (`doc.Metadata`)

```csharp
using (var doc = PdfDocument.Load("sample.pdf"))
{
    var info = doc.Metadata.GetInformation();
    // info.Title / Author / Subject / Keywords / Creator / Producer / CreationDate / ModificationDate / FileVersion

    string title = doc.Metadata.GetMetaText("Title");
    string author = doc.Metadata.GetMetaText("Author");
    int version = doc.Metadata.GetFileVersion();        // 14 means 1.4
    string versionStr = doc.Metadata.GetFileVersionString(); // "V1.4"
    string label = doc.Metadata.GetPageLabel(0);        // page label (may be empty)
}
```

> Note: Metadata fields of a blank PDF may be null or empty strings, but no exception is thrown.

### Signature information

```csharp
using (var doc = PdfDocument.Load("signature_reason.pdf"))
{
    int count = doc.GetSignatureCount();
    for (int i = 0; i < count; i++)
    {
        var sign = doc.GetSignatureObject(i);
        var subFilter = sign.GetSubFilter();
        var contents = sign.GetContents();
        var byteRange = sign.GetByteRange();
        var reason = sign.GetReason();
        var time = sign.GetTime();
        var permission = sign.GetDocMDPPermission();
    }
}
```

### Character information and page objects

```csharp
// Get page character info
var infos = doc.Pages[0].GetCharacterInformation();

// Enumerate page objects
var page = doc.Pages[0];
int count = page.GetObjectsCount();
for (int i = 0; i < count; i++)
{
    var obj = page.GetObject(i);
    if (!obj.IsNull)
    {
        var objType = obj.PageObjGetObjType(); // PdfPageObjType.Text / Path / Image / ...
    }
}
```

---

## Font Loading

```csharp
// Load a TTF font file (as the default font FontT)
doc.LoadFont(@"C:\Windows\Fonts\simhei.ttf");

// With verification: reuse if the font is already embedded in the PDF
doc.LoadFont(@"C:\Windows\Fonts\simhei.ttf", PdfFontTypes.TrueType, isVerification: true);

// Load a font from a byte array
byte[] fontData = File.ReadAllBytes(@"C:\Windows\Fonts\simhei.ttf");
PdfFont font = doc.TextLoadFont(fontData, fontData.Length, PdfFontTypes.TrueType, true);

// Load one of the standard 14 fonts
PdfFont standard = doc.TextLoadStandardFont(StandardPDFFonts.Arial);
```

> `LoadFont` can only be called successfully once; repeated calls throw `InvalidOperationException`.

---

## Resource Disposal & Exception Handling

- `PdfDocument`, the returned `Image` / `Stream` / `PdfBitmap` are all wrappers over unmanaged resources. Always use `using` or call `Dispose` explicitly.
- `Dispose` can be called safely multiple times.
- Common exception types:
  - `ArgumentNullException`: missing path, `null` stream, etc.
  - `ArgumentException`: `AddString` before loading a font, empty `MergePage` argument, etc.
  - `PdfException`: underlying Pdfium operation failure (e.g. wrong password, save failure).

---

## Native Library Deployment

- Windows: copy `pdfium.dll` to the executable directory or add it to `PATH`.
- Linux / macOS: place `libpdfium.so` / `libpdfium.dylib` accordingly and ensure the runtime linker can find it.
- Ensure the native library architecture matches the process bitness (x86 program needs x86 pdfium, x64 program needs x64 pdfium, arm64 likewise).
- In headless environments (Linux / containers / server-side) prefer `RenderStream` to avoid depending on GDI / `System.Drawing`.
- For high-concurrency rendering, avoid sharing a single `PdfDocument` instance; use an independent instance per concurrent task or external synchronization.

---

## Test Case Reference

This repository provides two test projects that serve as authoritative references for API usage:

- `DotPdfiumTests` (xUnit, with categories `Core` / `Rendering` / `Search` / `Integration` / `Metadata` / `Wrapper` / `Extensions`, etc.)
- `DotPdfium.TestNet8` (.NET 8 + SkiaSharp, demonstrating `Load` / `Render` / `Merge` / `Split` / `Import` / `Search`, etc.)

Run the tests:

```bash
dotnet test
```
