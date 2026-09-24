[Wiki Home](./Home) | English | [简体中文](./04_Rendering.zh-CN)

# Rendering

## Cross-Platform Rendering

The core layer uses `IPdfPage.RenderStream(PdfRenderOptions)` to output an encoded image stream, or `RenderBitmap(...)` to access the PDFium bitmap.

```csharp
using DotPdfium;
using DotPdfium.Abstractions;
using DotPdfium.Models;

var options = new PdfRenderOptions
{
    Width = 1200,
    Height = 1600,
    Rotation = PdfRotation.Rotate0,
    Flags = PdfRenderFlags.Annotations,
    BackgroundColor = PdfColor.White
};
using var stream = document.Pages[0].RenderStream(options);
```

When only DPI is set, the pixel size is computed from the page ratio; when both width and height are set, rendering follows the target size. `Clip` can restrict the render region.

## Windows Image Rendering

The `System.Drawing.Image` return value belongs to `DotPdfium.Windows`:

```csharp
using DotPdfium;
using DotPdfium.Abstractions;
using DotPdfium.Models;

using var image = document.Pages[0].Render(
    1200, 1600, 144, 144,
    PdfRotation.Rotate0,
    PdfRenderFlags.Annotations);
```

Common flags include `Annotations`, `Transparent`, `ForPrinting`, and `Grayscale`.

## Performance

- Rendering, searching, and editing of the same document should be executed serially.
- Thumbnails and repeated pages should have their results cached.
- Dispose streams, `Image`, and `PdfBitmap` promptly.
- On the server side, prefer the core layer's stream/bitmap API to avoid pulling in Windows GDI.

[← Back to Wiki Home](./Home)
