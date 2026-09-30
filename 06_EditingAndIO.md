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

The project supports adding, deleting, importing, and merging pages, as well as text, image, watermark, and page-object operations. Prefer the high-level API via `IPdfDocument.Editor`, `IPdfPage.Editor`, and `PdfiumServices.DocumentOperations`; only call lower-level native APIs when high-level abstractions do not cover the need.

### 1. Fast PDF Merging

```csharp
using (var first = PdfiumServices.DocumentFactory.Open("a.pdf"))
using (var second = PdfiumServices.DocumentFactory.Open("b.pdf"))
using (var merged = PdfiumServices.DocumentOperations.Merge(first, second))
{
    merged.Save("merged.pdf");
}

// Direct file merging:
PdfiumServices.DocumentOperations.MergeFiles(new[] { "a.pdf", "b.pdf" }, "merged.pdf");
```

### 2. Fast PDF Splitting

```csharp
using var document = PdfiumServices.DocumentFactory.Open("source.pdf");

// Split by fixed page count:
var parts = PdfiumServices.DocumentOperations.Split(document, pagesPerDocument: 2);
foreach (var part in parts)
{
    // ...
    part.Dispose();
}

// Split and reorder by page groups:
var customParts = PdfiumServices.DocumentOperations.Split(document, new[]
{
    new[] { 3, 1 }, // Part 1: pages 4 and 2 (0-based)
    new[] { 0, 2 }  // Part 2: pages 1 and 3
});

// Direct file splitting into directory:
var generatedFiles = PdfiumServices.DocumentOperations.SplitFile("source.pdf", "output_dir", pagesPerDocument: 1);
```

### 3. Batch Delete Pages

```csharp
// In-place batch deletion:
using (var document = PdfiumServices.DocumentFactory.Open("source.pdf"))
{
    document.Editor.DeletePages(new[] { 1, 3, 5 });
    document.Save("deleted.pdf");
}

// Non-destructive page removal (returns new document):
using (var source = PdfiumServices.DocumentFactory.Open("source.pdf"))
using (var modified = PdfiumServices.DocumentOperations.RemovePages(source, new[] { 1, 3, 5 }))
{
    modified.Save("deleted.pdf");
}
```

### 4. Batch Replace Pages

```csharp
// In-place batch replacement:
using (var target = PdfiumServices.DocumentFactory.Open("target.pdf"))
using (var source = PdfiumServices.DocumentFactory.Open("replacement.pdf"))
{
    target.Editor.ReplacePages(
        destinationIndex: 2,
        destinationPageCount: 1,
        sourceDocument: source,
        sourcePageIndices: new[] { 0 });

    target.Save("replaced.pdf");
}

// Direct file replacement:
PdfiumServices.DocumentOperations.ReplacePagesInFile(
    destinationPath: "target.pdf",
    sourcePath: "replacement.pdf",
    outputPath: "replaced.pdf",
    destinationIndex: 2,
    destinationPageCount: 1,
    sourcePageIndices: new[] { 0 });
```

Before adding non-standard fonts such as Chinese, the corresponding font file should be loaded and embedding permission confirmed. After editing page objects, page content must be generated; the high-level editor handles the necessary steps centrally. When working directly with low-level objects, content generation must be invoked as required by the API.

The ownership of the input stream is controlled by `PdfOpenOptions.LeaveOpen`. The output stream's lifecycle is always managed by the caller. Do not dispose the source document or the document that owns imported pages before saving.

[← Back to Wiki Home](./Home)
