[Wiki Home](./Home) | English | [简体中文](./10_TestExamples.zh-CN)

# Examples and Best Practices Based on Repository Tests

The examples below are based directly on the unit tests in the repository (DotPdfiumTests) and demonstrate common usage scenarios, boundary conditions, and recommended practices.

1) Document loading (path / byte array / stream)

```csharp
using DotPdfium;
using DotPdfium.Abstractions;

// Load from byte array
var bytes = File.ReadAllBytes(TestHelper.GetResourcePath("about_blank.pdf"));
using (IPdfDocument doc = PdfiumServices.DocumentFactory.Open(bytes))
{
    Console.WriteLine($"PageCount={doc.PageCount}");
}

// Load from path
var path = Path.GetFullPath(TestHelper.GetResourcePath("about_blank.pdf"));
using (IPdfDocument doc = PdfiumServices.DocumentFactory.Open(path))
{
    // doc is usable
}

// Load from Stream
using (var stream = new MemoryStream(File.ReadAllBytes(TestHelper.GetResourcePath("about_blank.pdf"))))
using (IPdfDocument doc = PdfiumServices.DocumentFactory.Open(stream))
{
}

// CreateEmpty
using (IPdfDocument doc = PdfiumServices.DocumentFactory.CreateEmpty())
{
    Debug.Assert(doc.PageCount == 0);
}
```

Note: Calling with a non-existent path or a null Stream throws ArgumentNullException/FileNotFoundException; always validate arguments before calling.

2) Rendering example (refer to RenderRegressionTests)

```csharp
using DotPdfium;
using DotPdfium.Abstractions;
using DotPdfium.Models;

using (IPdfDocument doc = PdfiumServices.DocumentFactory.Open(new MemoryStream(File.ReadAllBytes(TestHelper.GetResourcePath("annotation_highlight_long_content.pdf")))))
{
    for (int i = 0; i < doc.PageCount; i++)
    {
        // Use Render on Page (returns Image, Windows/GDI environment via DotPdfium.Windows)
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
        using (var stream = doc.Pages[i].Renderer.RenderStream(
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

3) RenderToBuffer usage (obtain raw BGRA data)

```csharp
using DotPdfium;
using DotPdfium.Abstractions;
using DotPdfium.Models;

using (IPdfDocument doc = PdfiumServices.DocumentFactory.Open(TestHelper.GetResourcePath("viewer_ref.pdf")))
{
    int width = 320;
    int height = 240;
    int bufferSize = doc.Pages[0].Renderer.GetRenderBufferSize(width, height);
    byte[] buffer = new byte[bufferSize];

    var info = doc.Pages[0].Renderer.RenderToBuffer(buffer, width, height, PdfRotation.Rotate0, PdfRenderFlags.Annotations);
    Console.WriteLine($"Rendered: {info.Width}x{info.Height}, Stride={info.Stride}, Format={info.Format}, BytesWritten={info.BytesWritten}");
}
```

4) Clipped rendering and dimension check

```csharp
using DotPdfium;
using DotPdfium.Abstractions;
using DotPdfium.Models;

using (IPdfDocument doc = PdfiumServices.DocumentFactory.Open(new MemoryStream(File.ReadAllBytes(TestHelper.GetResourcePath("annotation_highlight_long_content.pdf")))))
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
using DotPdfium;
using DotPdfium.Abstractions;
using DotPdfium.Models;

using (IPdfDocument doc = PdfiumServices.DocumentFactory.Open(TestHelper.GetResourcePath("about_blank.pdf")))
{
    foreach (PdfRotation rotation in new[] { PdfRotation.Rotate0, PdfRotation.Rotate90, PdfRotation.Rotate180, PdfRotation.Rotate270 })
    {
        using (var img = doc.Pages[0].Render(100, 100, 72, 72, rotation, PdfRenderFlags.None))
        {
            Console.WriteLine($"Rotation {rotation}: image not null");
        }

        using (var s = doc.Pages[0].Renderer.RenderStream(100, 100, 72, 72, rotation, PdfRenderFlags.None))
        {
            Console.WriteLine($"Rotation {rotation}: stream length={s.Length}");
        }
    }
}
```

6) Text search example (refer to SearchRegressionTests)

```csharp
using DotPdfium;
using DotPdfium.Abstractions;
using DotPdfium.Models;

using (IPdfDocument doc = PdfiumServices.DocumentFactory.Open(new MemoryStream(File.ReadAllBytes(TestHelper.GetResourcePath("text_render_mode.pdf")))))
{
    // Search for existing text
    var matches = doc.Search.Find("fill", new PdfSearchOptions { MatchCase = false, MatchWholeWord = false });
    Console.WriteLine($"Found matches for 'fill'");

    // Case-sensitive
    var caseMatches = doc.Search.Find("fill", new PdfSearchOptions { MatchCase = true, MatchWholeWord = false });
    var upperMatches = doc.Search.Find("FILL", new PdfSearchOptions { MatchCase = true, MatchWholeWord = false });

    // Empty string returns an empty collection
    var empty = doc.Search.Find("", new PdfSearchOptions { MatchCase = false, MatchWholeWord = false });
}
```

7) Resource and boundary condition examples

```csharp
using DotPdfium;
using DotPdfium.Abstractions;

// Dispose can be called repeatedly
var doc2 = PdfiumServices.DocumentFactory.Open(new MemoryStream(File.ReadAllBytes(TestHelper.GetResourcePath("about_blank.pdf"))));
doc2.Dispose();
doc2.Dispose();

// Handle empty or invalid input
try
{
    using (var doc3 = PdfiumServices.DocumentFactory.Open(new byte[0]))
    {
        Console.WriteLine($"Loaded empty bytes, PageCount={doc3.PageCount}");
    }
}
catch (Exception ex)
{
    Console.WriteLine($"Load(empty) threw: {ex.GetType().Name}");
}
```

8) Additional project examples (create / add page / text / image / import / print)

```csharp
// Create and add a page example
using (IPdfDocument doc = PdfiumServices.DocumentFactory.CreateEmpty())
{
    var page = doc.Editor.AddPage(612, 792);
    Debug.Assert(page.Width == 612);
}

// Add an image
using (IPdfDocument doc = PdfiumServices.DocumentFactory.CreateEmpty())
{
    var imagePath = "./test/DotPdfiumTests/resources/mona_lisa.jpg";
    var page = doc.Editor.AddPage(612, 792);
    using (var stream = new MemoryStream(File.ReadAllBytes(imagePath)))
    {
        page.Editor.AddImage(stream, 50, 100, 200, 200);
        page.Editor.GenerateContent();
    }
    doc.Save("./artifacts/AddImage.pdf");
}

// Page import and manipulation
using (IPdfDocument a = PdfiumServices.DocumentFactory.Open("docA.pdf"))
using (IPdfDocument b = PdfiumServices.DocumentFactory.Open("docB.pdf"))
{
    a.Editor.ImportPages(b, new int[] { 0 }, destinationIndex: -1);
    a.Save("merged.pdf");
}

// Windows printing example
using (IPdfDocument doc = PdfiumServices.DocumentFactory.Open("sample.pdf"))
{
    var printer = PdfPrintServices.CreateWindows(doc);
    printer.Print("Microsoft Print To PDF", new PdfPrintSettings { DocumentName = "Sample Print" });
}
```

[← Back to Wiki Home](./Home)
