[Wiki Home](./Home) | English | [简体中文](./03_QuickStart.zh-CN)

# Quick Start

## Load and Render the First Page

```csharp
using DotPdfium;
using DotPdfium.Abstractions;
using DotPdfium.Models;

using var document = PdfiumServices.DocumentFactory.Open("sample.pdf");
using var png = document.Pages[0].Renderer.RenderStream(new PdfRenderOptions
{
    DpiX = 144,
    DpiY = 144,
    Flags = PdfRenderFlags.Annotations
});
using var output = File.Create("page-1.png");
png.CopyTo(output);
```

## Load from a Stream

```csharp
using DotPdfium;
using DotPdfium.Abstractions;
using DotPdfium.Models;

using var input = File.OpenRead("sample.pdf");
using var document = PdfiumServices.DocumentFactory.Open(input, new PdfOpenOptions
{
    LeaveOpen = true
});
```

`LeaveOpen = false` (the default) means the input stream is also disposed when the document is disposed.

## Text and Search

```csharp
using DotPdfium;
using DotPdfium.Abstractions;
using DotPdfium.Models;

using var document = PdfiumServices.DocumentFactory.Open("sample.pdf");
Console.WriteLine(document.Pages[0].GetPdfText());

var matches = document.Search.Find("keyword", new PdfSearchOptions
{
    MatchCase = false,
    MatchWholeWord = false
});
foreach (var match in matches)
    Console.WriteLine($"Page {match.PageIndex + 1}: {match.Text}");
```

WinForms uses `PdfiumViewer.PdfViewer`; Avalonia uses `AvaloniaPdfiumViewer.PdfViewer`. See each component's README for detailed examples.

Use `using` to dispose documents, bitmaps, and streams. Missing password, wrong password, corrupted files, and unsupported features can be caught via their corresponding `PdfException` derived types.

[← Back to Wiki Home](./Home)
