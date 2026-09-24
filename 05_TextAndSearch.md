[Wiki Home](./Home) | English | [简体中文](./05_TextAndSearch.zh-CN)

# Text Extraction and Search

```csharp
using DotPdfium;
using DotPdfium.Abstractions;
using DotPdfium.Models;

using var document = PdfiumServices.DocumentFactory.Open("sample.pdf");
string text = document.Pages[0].GetPdfText();

var matches = document.Search.Find(
    "keyword",
    new PdfSearchOptions
    {
        MatchCase = false,
        MatchWholeWord = true
    });
```

`GetBoundedText(...)` can retrieve text within a page rectangle; `GetCharacterInformation()` and the text rectangle API can be used for selection and highlighting. Search also has overloads by page or with `PdfSearchOptions`; an empty search term returns an empty result.

PDF page coordinates and screen device coordinates differ in origin and Y-axis direction. Core code should prefer `PdfPagePoint`, `PdfPageRectangle`, and the page transform API; do not treat screen pixels directly as PDF points.

Some PDFs use custom encodings or lack a Unicode mapping, in which case the visible text and the extracted text may differ. This is a limitation of the source PDF's font/encoding information.

[← Back to Wiki Home](./Home)
