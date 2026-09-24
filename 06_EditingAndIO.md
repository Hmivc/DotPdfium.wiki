[Wiki Home](./Home) | English | [简体中文](./06_EditingAndIO.zh-CN)

# Editing and I/O

## Create and Save

```csharp
using DotPdfium;
using DotPdfium.Abstractions;

using var document = PdfiumServices.DocumentFactory.CreateEmpty();
var page = document.Editor.AddPage(595, 842);
document.Save("created.pdf");
```

`Save(string)` saves to a file; `Save(Stream)` saves to a caller-provided stream.

## Page and Content Editing

The project supports adding, deleting, importing, and merging pages, as well as text, image, watermark, and page-object operations. Prefer the high-level API via `IPdfDocument.Editor`, `IPdfPage.Editor`, and the document operation services; only call native APIs directly when high-level abstractions do not cover the need.

Before adding non-standard fonts such as Chinese, the corresponding font file should be loaded and embedding permission confirmed. After editing page objects, page content must be generated; the high-level editor handles the necessary steps centrally. When working directly with low-level objects, content generation must be invoked as required by the API.

The ownership of the input stream is controlled by `PdfOpenOptions.LeaveOpen`. The output stream's lifecycle is always managed by the caller. Do not dispose the source document or the document that owns imported pages before saving.

[← Back to Wiki Home](./Home)
