[Wiki Home](./Home) | English | [简体中文](./10_TestExamples.zh-CN)

# Examples and Best Practices Based on Repository Tests

The examples below are based directly on the unit tests in the repository (DotPdfiumTests) and demonstrate common usage scenarios, boundary conditions, and recommended practices.

1) Document loading (path / byte array / stream)

```csharp
// Load from byte array
var bytes = File.ReadAllBytes(TestHelper.GetResourcePath("about_blank.pdf"));
using (var doc = PdfDocument.Load(bytes))
{
    Console.WriteLine($"PageCount={doc.PageCount}");
}

// Load from path
var path = Path.GetFullPath(TestHelper.GetResourcePath("about_blank.pdf"));
using (var doc = PdfDocument.Load(path))
{
    // doc is usable
}

// Load from Stream
using (var stream = new MemoryStream(File.ReadAllBytes(TestHelper.GetResourcePath("about_blank.pdf"))))
using (var doc = PdfDocument.Load(stream))
{
}

// CreateNew
using (var doc = PdfDocument.CreateNew())
{
    Debug.Assert(doc.PageCount == 0);
}
```

Note: Calling with a non-existent path or a null Stream throws ArgumentNullException; always catch it or validate the arguments before calling.

2) Rendering example (refer to RenderRegressionTests)

```csharp
using (var doc = PdfDocument.Load(new MemoryStream(File.ReadAllBytes(TestHelper.GetResourcePath("annotation_highlight_long_content.pdf")))))
{
    for (int i = 0; i < doc.PageCount; i++)
    {
        // Use Render on Page (returns Image, desktop/NETFRAMEWORK environment)
        using (var image = doc.Pages[i].Render(
            (int)doc.Pages[i].Width * 4 / 3,
            (int)doc.Pages[i].Height * 4 / 3,
            96, 96,
            PdfRotation.Rotate0,
            PdfRenderFlags.Annotations | PdfRenderFlags.CorrectFromDpi))
        {
            Console.WriteLine($"Rendered image {i}: {image.Width}x{image.Height}");
        }

        // Use RenderStream (cross-platform, no UI)
        using (var stream = doc.Pages[i].RenderStream(
            (int)doc.Pages[i].Width * 4 / 3,
            (int)doc.Pages[i].Height * 4 / 3,
            96, 96,
            PdfRotation.Rotate0,
            PdfRenderFlags.Annotations | PdfRenderFlags.CorrectFromDpi))
        {
            Console.WriteLine($"Rendered stream length={stream.Length}");
        }
    }
}
```

3) RenderBitmap usage (obtain raw BGRA data)

```csharp
using (var doc = PdfDocument.Load(TestHelper.GetResourcePath("viewer_ref.pdf")))
using (var bitmap = doc.Pages[0].RenderBitmap(320, 240, PdfRotation.Rotate0, PdfRenderFlags.Annotations))
{
    Console.WriteLine($"Bitmap: {bitmap.Width}x{bitmap.Height}, Stride={bitmap.Stride}, Format={bitmap.Format}");
    // Example of accessing the pixel pointer (note: be careful when manipulating native pointers)
    IntPtr scan0 = bitmap.Scan0;
    if (scan0 != IntPtr.Zero)
    {
        // For example, copy BGRA data into a managed array
        int bytes = bitmap.Stride * bitmap.Height;
        byte[] pixels = new byte[bytes];
        System.Runtime.InteropServices.Marshal.Copy(scan0, pixels, 0, bytes);
    }
}
```

4) Clipped rendering and dimension check

```csharp
using (var doc = PdfDocument.Load(new MemoryStream(File.ReadAllBytes(TestHelper.GetResourcePath("annotation_highlight_long_content.pdf")))))
{
    using (var image = doc.Pages[0].Render(
        (int)doc.Pages[0].Width,
        (int)doc.Pages[0].Height,
        16, 283, 555, 316,
        0, 0,
        PdfRotation.Rotate0,
        PdfRenderFlags.None))
    {
        Debug.Assert(image.Width == 555);
        Debug.Assert(image.Height == 316);
    }
}
```

5) Robustness of rotated rendering (no exception thrown)

```csharp
using (var doc = PdfDocument.Load(TestHelper.GetResourcePath("about_blank.pdf")))
{
    foreach (PdfRotation rotation in new[] { PdfRotation.Rotate0, PdfRotation.Rotate90, PdfRotation.Rotate180, PdfRotation.Rotate270 })
    {
        using (var img = doc.Pages[0].Render(100, 100, 72, 72, rotation, PdfRenderFlags.None))
        {
            Console.WriteLine($"Rotation {rotation}: image not null");
        }

        using (var s = doc.Pages[0].RenderStream(100, 100, 72, 72, rotation, PdfRenderFlags.None))
        {
            Console.WriteLine($"Rotation {rotation}: stream length={s.Length}");
        }
    }
}
```

6) Text search example (refer to SearchRegressionTests)

```csharp
using (var doc = PdfDocument.Load(new MemoryStream(File.ReadAllBytes(TestHelper.GetResourcePath("text_render_mode.pdf")))))
{
    // Search for existing text
    var matches = doc.SearchProvider.Search("fill", matchCase: false, wholeWord: false);
    Console.WriteLine($"Found {matches.Items.Count} matches for 'fill'");

    // Case-sensitive
    var caseMatches = doc.SearchProvider.Search("fill", matchCase: true, wholeWord: false);
    var upperMatches = doc.SearchProvider.Search("FILL", matchCase: true, wholeWord: false);
    Console.WriteLine($"caseMatches={caseMatches.Items.Count}, upperMatches={upperMatches.Items.Count}");

    // Empty string returns an empty collection
    var empty = doc.SearchProvider.Search("", matchCase: false, wholeWord: false);
    Debug.Assert(empty.Items.Count == 0);
}
```

7) Resource and boundary condition examples

```csharp
// Dispose can be called repeatedly
var doc2 = PdfDocument.Load(new MemoryStream(File.ReadAllBytes(TestHelper.GetResourcePath("about_blank.pdf"))));
((IDisposable)doc2).Dispose();
((IDisposable)doc2).Dispose();

// Handle empty or invalid input (tests allow throwing or returning IsNull)
try
{
    using (var doc3 = PdfDocument.Load(new byte[0]))
    {
        Console.WriteLine($"Loaded empty bytes, IsNull={doc3.IsNull}");
    }
}
catch (Exception ex)
{
    Console.WriteLine($"Load(empty) threw: {ex.GetType().Name}");
}
```

8) Additional project examples (more features: create/font/text/watermark/image/export/split/merge/sign/print)

The following lists more practical examples provided in the repository documentation, ready to copy and run in your project:

// Create and add a page example
```csharp
using (var doc = PdfDocument.CreateNew())
{
    doc.Pages.Add(612, 792);
    Debug.Assert(doc.Pages[0].Width == 612);
}
```

// Add and use a font example
```csharp
using (var doc = PdfDocument.CreateNew())
{
    var fontPath = @"c:\Windows\fonts\simhei.ttf";
    byte[] fontData = File.ReadAllBytes(fontPath);
    var font = doc.TextLoadFont(fontData, fontData.Length, PdfFontTypes.TrueType, true);
}
```

// Add an image (Image and Stream approaches)
```csharp
using (var doc = PdfDocument.CreateNew())
{
    var imagePath = "./test/DotPdfiumTests/resources/mona_lisa.jpg";
    var page = doc.Pages.Add(612, 792);
    using (var stream = new MemoryStream(File.ReadAllBytes(imagePath)))
    {
        page.AddImage(stream, 50, 100);
    }
    doc.Save("./artifacts/AddImage.pdf");
}
```

// Export each page as an image (example)
```csharp
var pathPdf = "./test/DotPdfiumTests/resources/annotation_highlight_long_content.pdf";
using (var doc = PdfDocument.Load(new MemoryStream(File.ReadAllBytes(pathPdf))))
for (int i = 0; i < doc.PageCount; i++)
{
    using (var stream = doc.RenderStream(i, (int)doc.Pages[i].Width * 4 / 3, (int)doc.Pages[i].Height * 4 / 3, 96 * 2, 96 * 2, PdfRenderFlags.Annotations | PdfRenderFlags.CorrectFromDpi))
    {
        var bitmap = SKBitmap.Decode(stream);
        var image = SKImage.FromBitmap(bitmap);
        using (var fs = new FileStream(Path.Combine("out", $"{i}.png"), FileMode.Create))
        {
            image.Encode(SKEncodedImageFormat.Png, 100).SaveTo(fs);
        }
    }
}
```

// Local clipped rendering example
```csharp
using (var doc = PdfDocument.Load(new MemoryStream(File.ReadAllBytes(pathPdf))))
for (int i = 0; i < doc.PageCount; i++)
{
    using (var s = doc.Pages[i].RenderStream((int)doc.Pages[i].Width, (int)doc.Pages[i].Height, 16, 283, 555, 316, 0, 0, PdfRotation.Rotate0, PdfRenderFlags.None))
    {
        // s is the clipped region image stream
    }
}
```

// Export thumbnails
```csharp
var pathThumb = "./test/DotPdfiumTests/resources/simple_thumbnail.pdf";
using (var doc = PdfDocument.Load(new MemoryStream(File.ReadAllBytes(pathThumb))))
{
    for (int i = 0; i < doc.PageCount; i++)
    {
        var thumb = doc.Pages[i].RenderThumbnail();
        Debug.Assert(thumb != null);
    }
}
```

// Split, merge, insert, replace examples
```csharp
using (var doc = PdfDocument.Load(new MemoryStream(File.ReadAllBytes(pathPdf))))
{
    // Split each page
    for (int i = 0; i < doc.PageCount; i++)
    {
        var single = doc.GetPage(i);
        Debug.Assert(single.PageCount == 1);
    }
}

// Merge
using (var a = PdfDocument.Load(new MemoryStream(File.ReadAllBytes(pathPdf))))
using (var b = PdfDocument.Load(new MemoryStream(File.ReadAllBytes(pathPdf))))
{
    a.MergePage(b);
}

// Insert/replace
using (var d = PdfDocument.Load(new MemoryStream(File.ReadAllBytes(pathPdf))))
using (var s = PdfDocument.Load(new MemoryStream(File.ReadAllBytes(pathPdf))))
{
    d.ImportPage(s, 1);
    d.DeletePage(1);
    d.ImportPage(s, 1);
}
```

// Signature and character information
```csharp
using (var doc = PdfDocument.Load(new MemoryStream(File.ReadAllBytes("./test/DotPdfiumTests/resources/signature_reason.pdf"))))
{
    var len = doc.GetSignatureCount();
    for (int i = 0; i < len; i++)
    {
        var sign = doc.GetSignatureObject(i);
        var enc = sign.GetSubFilter();
        var contents = sign.GetContents();
        var reason = sign.GetReason();
    }
}

using (var doc = PdfDocument.Load(new MemoryStream(File.ReadAllBytes("./test/DotPdfiumTests/resources/fontText.pdf"))))
{
    var infos = doc.Pages[0].GetCharacterInformation();
}

// Printing example
var printer = new PdfPrinter("Microsoft Print To PDF");
printer.Print(fileName, documentName: "with name");
```

How to Use These Examples

- Refer to these code snippets as integration tests or sample programs during development.
- If you would like any of these examples turned into a complete small demo project (console or WinForms/Avalonia), I can generate the complete project files and Program.cs for you.

[← Back to Wiki Home](./Home)
