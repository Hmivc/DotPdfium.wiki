[Wiki Home](./Home) | English | [简体中文](./01_Overview.zh-CN)

# Project Overview

DotPdfium is a .NET wrapper for PDFium. The current architecture separates cross-platform document capabilities, Windows platform capabilities, and UI controls, so that UI/platform dependencies do not enter the core layer.

```text
DotPdfium.Core
└─ DotPdfium.Windows
   ├─ PdfiumViewer (WinForms)
   └─ AvaloniaPdfiumViewer (Avalonia 12)
```

`DotPdfium.Core` supports loading from path, byte array, and stream; page rendering; text and search; bookmarks, links, attachments, forms, annotations, and signatures; as well as creating new documents, saving, page importing, and editing.

`DotPdfium.Windows` provides `System.Drawing.Image`/HDC rendering and Windows printing. The two viewers provide the WinForms and Avalonia UI respectively.

## Design Constraints

- The PDFium native library must match the operating system and process architecture.
- All public document and page operations interact via pure interfaces (`IPdfDocument`, `IPdfPage`, `IPdfDocumentFactory`).
- The same `IPdfDocument` instance should not be invoked concurrently from multiple threads; when using the core API directly, the caller is responsible for synchronization.
- Native handle wrapper objects implement `IDisposable` and should be used with `using`.
- Page indices are zero-based; PDF page dimensions are usually expressed in points (1/72 inch).

[← Back to Wiki Home](./Home)
