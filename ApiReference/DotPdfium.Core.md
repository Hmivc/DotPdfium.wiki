English | [简体中文](./DotPdfium.Core.zh-CN)

# DotPdfium.Core Public API Declaration Reference

- **Assembly**: `DotPdfium.Core`
- **Target Frameworks**: `net40; net45; netstandard2.0; net5.0; net7.0; net8.0`
- **Platform Identifier**: `cross-platform`

---

# DotPdfium.PdfDocumentFactory

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/PdfDocumentFactory.cs:L8](/src/DotPdfium.Core/PdfDocumentFactory.cs#L8)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Provides access to the default PDF document factory instance.

## Declaration

```csharp
public static class PdfDocumentFactory
```

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public static IPdfDocumentFactory Default` | Gets the singleton default instance of the PDF document factory. | [`L13`](src/DotPdfium.Core/PdfDocumentFactory.cs#L13) |

---

# DotPdfium.PdfiumApiLevel

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium
- **Type**: `enum`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/PdfiumConfiguration.cs:L79](/src/DotPdfium.Core/PdfiumConfiguration.cs#L79)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Declares the target PDFium C API level for ABI compatibility negotiation.

## Declaration

```csharp
public  enum PdfiumApiLevel
```

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `Auto = 0` | `0` | Automatically probes export capabilities in the loaded PDFium binary (default). | [`L84`](src/DotPdfium.Core/PdfiumConfiguration.cs#L84) |
| `V2024 = 2024` | `2024` | Forces PDFium public20240328 compatibility ABI (e.g. void return for FPDFPage_InsertObject). | [`L89`](src/DotPdfium.Core/PdfiumConfiguration.cs#L89) |
| `V2026 = 2026` | `2026` | Forces PDFium public20260924+ compatibility ABI (e.g. FPDF_BOOL return for FPDFPage_InsertObject). | [`L94`](src/DotPdfium.Core/PdfiumConfiguration.cs#L94) |

---

# DotPdfium.PdfiumConfiguration

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/PdfiumConfiguration.cs:L15](/src/DotPdfium.Core/PdfiumConfiguration.cs#L15)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Global configuration for the DotPdfium native library resolution and diagnostics.

## Declaration

```csharp
public static class PdfiumConfiguration
```

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public static string CustomPdfiumPath` | Gets or sets an explicit path to the pdfium native library file. | [`L20`](src/DotPdfium.Core/PdfiumConfiguration.cs#L20) |
| `public static string PdfiumDirectory` | Gets or sets an explicit directory containing the pdfium native library. | [`L29`](src/DotPdfium.Core/PdfiumConfiguration.cs#L29) |
| `public static Action<string> Logs` | Gets or sets the logger callback for native resolution diagnostics. | [`L38`](src/DotPdfium.Core/PdfiumConfiguration.cs#L38) |
| `public static PdfiumApiLevel ApiLevel` | Gets or sets the target PDFium API level. Defaults to <see cref="PdfiumApiLevel.Auto"/>. | [`L47`](src/DotPdfium.Core/PdfiumConfiguration.cs#L47) |

### Events

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public event PdfiumResolveEventHandler Resolve` | Raised when Resolve occurs. | [`L59`](src/DotPdfium.Core/PdfiumConfiguration.cs#L59) |

---

# DotPdfium.PdfiumResolveEventArgs

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Native/PdfiumResolveEventHandler.cs:L12](/src/DotPdfium.Core/Native/PdfiumResolveEventHandler.cs#L12)
- **Inheritance / Implements**: EventArgs
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: PDFium native library load resolution event arguments.

## Declaration

```csharp
public  class PdfiumResolveEventArgs
```

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public string PdfiumFileName` | Gets or sets the value of PdfiumFileName. | [`L17`](src/DotPdfium.Core/Native/PdfiumResolveEventHandler.cs#L17) |
| `public OSPlatform OSPlatform` | Gets or sets the value of OSPlatform. | [`L21`](src/DotPdfium.Core/Native/PdfiumResolveEventHandler.cs#L21) |

---

# DotPdfium.PdfiumResolveEventHandler

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium
- **Type**: `delegate`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Native/PdfiumResolveEventHandler.cs:L29](/src/DotPdfium.Core/Native/PdfiumResolveEventHandler.cs#L29)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: PDFium native library load resolution event handler delegate.

## Declaration

```csharp
public  delegate PdfiumResolveEventHandler
```

### Methods

#### `PdfiumResolveEventHandler`
```csharp
public delegate void PdfiumResolveEventHandler(object sender, PdfiumResolveEventArgs e);
```
- **Returns**: `void`
- **XML Summary**: PDFium native library load resolution event handler delegate.
- **Is Extension Method**: No
- **Parameters**:
  - `object sender`
  - `PdfiumResolveEventArgs e`
- **Source**: [src/DotPdfium.Core/Native/PdfiumResolveEventHandler.cs:L29](/src/DotPdfium.Core/Native/PdfiumResolveEventHandler.cs#L29)

---

# DotPdfium.PdfiumServices

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/PdfiumServices.cs:L8](/src/DotPdfium.Core/PdfiumServices.cs#L8)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Service locator providing central access to DotPdfium factories and operations.

## Declaration

```csharp
public static class PdfiumServices
```

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public static IPdfDocumentFactory DocumentFactory` | Gets the singleton PDF document factory. | [`L13`](src/DotPdfium.Core/PdfiumServices.cs#L13) |
| `public static IPdfDocumentOperations DocumentOperations` | Gets the singleton document operations service (merge, split, page extraction). | [`L18`](src/DotPdfium.Core/PdfiumServices.cs#L18) |

---

# DotPdfium.PdfPrintMode

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium
- **Type**: `enum`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Models/PdfPrintMode.cs:L12](/src/DotPdfium.Core/Models/PdfPrintMode.cs#L12)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Specifies the mode in which the document should be printed.
<remarks>
Printers have a hard margin. This is a (small) margin on which it is not
possible to print. PdfPrintMode specifies whether the page should be
scaled to fit into this margin, or that the margin should be cut off of
the page.
</remarks>

## Declaration

```csharp
public  enum PdfPrintMode
```

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `ShrinkToMargin = 0` | `0` | Shrink the print area to fall within the hard printer margin. | [`L17`](src/DotPdfium.Core/Models/PdfPrintMode.cs#L17) |
| `CutMargin = 1` | `1` | Cut the hard printer margin from the output. | [`L22`](src/DotPdfium.Core/Models/PdfPrintMode.cs#L22) |

---

# DotPdfium.Abstractions.IPdfAnnotation

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Abstractions
- **Type**: `interface`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Abstractions/IPdfAnnotation.cs:L9](/src/DotPdfium.Core/Abstractions/IPdfAnnotation.cs#L9)
- **Inheritance / Implements**: IDisposable
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Represents an annotation attached to a PDF page.

## Declaration

```csharp
public  interface IPdfAnnotation
```

---

# DotPdfium.Abstractions.IPdfAnnotationCollection

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Abstractions
- **Type**: `interface`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Abstractions/IPdfAnnotationCollection.cs:L10](/src/DotPdfium.Core/Abstractions/IPdfAnnotationCollection.cs#L10)
- **Inheritance / Implements**: IEnumerable<IPdfAnnotation>, IDisposable
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Represents the collection of annotations on a PDF page.

## Declaration

```csharp
public  interface IPdfAnnotationCollection
```

---

# DotPdfium.Abstractions.IPdfAttachment

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Abstractions
- **Type**: `interface`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Abstractions/IPdfAttachment.cs:L8](/src/DotPdfium.Core/Abstractions/IPdfAttachment.cs#L8)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Represents an embedded file attachment within a PDF document.

## Declaration

```csharp
public  interface IPdfAttachment
```

---

# DotPdfium.Abstractions.IPdfAttachmentCollection

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Abstractions
- **Type**: `interface`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Abstractions/IPdfAttachmentCollection.cs:L8](/src/DotPdfium.Core/Abstractions/IPdfAttachmentCollection.cs#L8)
- **Inheritance / Implements**: IEnumerable<IPdfAttachment>
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Represents the collection of embedded attachments in a PDF document.

## Declaration

```csharp
public  interface IPdfAttachmentCollection
```

---

# DotPdfium.Abstractions.IPdfBookmark

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Abstractions
- **Type**: `interface`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Abstractions/IPdfBookmark.cs:L9](/src/DotPdfium.Core/Abstractions/IPdfBookmark.cs#L9)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Represents an entry in the document bookmark hierarchy.

## Declaration

```csharp
public  interface IPdfBookmark
```

---

# DotPdfium.Abstractions.IPdfBookmarkCollection

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Abstractions
- **Type**: `interface`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Abstractions/IPdfBookmark.cs:L30](/src/DotPdfium.Core/Abstractions/IPdfBookmark.cs#L30)
- **Inheritance / Implements**: IEnumerable<IPdfBookmark>
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Represents a collection of document bookmarks.

## Declaration

```csharp
public  interface IPdfBookmarkCollection
```

---

# DotPdfium.Abstractions.IPdfDocument

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Abstractions
- **Type**: `interface`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Abstractions/IPdfDocument.cs:L10](/src/DotPdfium.Core/Abstractions/IPdfDocument.cs#L10)
- **Inheritance / Implements**: IDisposable
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Represents an opened PDF document providing access to pages, metadata, bookmarks, and save operations.

## Declaration

```csharp
public  interface IPdfDocument
```

---

# DotPdfium.Abstractions.IPdfDocumentEditor

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Abstractions
- **Type**: `interface`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Abstractions/IPdfDocumentEditor.cs:L10](/src/DotPdfium.Core/Abstractions/IPdfDocumentEditor.cs#L10)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Provides structural editing operations for a PDF document.

## Declaration

```csharp
public  interface IPdfDocumentEditor
```

---

# DotPdfium.Abstractions.IPdfDocumentFactory

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Abstractions
- **Type**: `interface`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Abstractions/IPdfDocumentFactory.cs:L10](/src/DotPdfium.Core/Abstractions/IPdfDocumentFactory.cs#L10)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Factory for creating and opening PDF documents.

## Declaration

```csharp
public  interface IPdfDocumentFactory
```

---

# DotPdfium.Abstractions.IPdfDocumentOperations

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Abstractions
- **Type**: `interface`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Abstractions/IPdfDocumentOperations.cs:L9](/src/DotPdfium.Core/Abstractions/IPdfDocumentOperations.cs#L9)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Provides cross-document operations including merge, split, page extraction, deletion, and replacement.

## Declaration

```csharp
public  interface IPdfDocumentOperations
```

---

# DotPdfium.Abstractions.IPdfFont

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Abstractions
- **Type**: `interface`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Abstractions/IPdfFont.cs:L8](/src/DotPdfium.Core/Abstractions/IPdfFont.cs#L8)
- **Inheritance / Implements**: IDisposable
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Represents a loaded or embedded PDF font resource.

## Declaration

```csharp
public  interface IPdfFont
```

---

# DotPdfium.Abstractions.IPdfFontService

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Abstractions
- **Type**: `interface`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Abstractions/IPdfFontService.cs:L9](/src/DotPdfium.Core/Abstractions/IPdfFontService.cs#L9)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Provides font discovery, loading, and embedding services for a PDF document.

## Declaration

```csharp
public  interface IPdfFontService
```

---

# DotPdfium.Abstractions.IPdfForm

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Abstractions
- **Type**: `interface`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Abstractions/IPdfForm.cs:L8](/src/DotPdfium.Core/Abstractions/IPdfForm.cs#L8)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Represents the interactive form environment of a PDF document.

## Declaration

```csharp
public  interface IPdfForm
```

---

# DotPdfium.Abstractions.IPdfFormField

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Abstractions
- **Type**: `interface`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Abstractions/IPdfFormField.cs:L9](/src/DotPdfium.Core/Abstractions/IPdfFormField.cs#L9)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Represents an interactive form field on a PDF page.

## Declaration

```csharp
public  interface IPdfFormField
```

---

# DotPdfium.Abstractions.IPdfMetadata

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Abstractions
- **Type**: `interface`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Abstractions/IPdfMetadata.cs:L9](/src/DotPdfium.Core/Abstractions/IPdfMetadata.cs#L9)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Provides read-only access to standard and custom PDF document metadata.

## Declaration

```csharp
public  interface IPdfMetadata
```

---

# DotPdfium.Abstractions.IPdfPage

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Abstractions
- **Type**: `interface`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Abstractions/IPdfPage.cs:L11](/src/DotPdfium.Core/Abstractions/IPdfPage.cs#L11)
- **Inheritance / Implements**: IDisposable
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Represents a single page within a PDF document.

## Declaration

```csharp
public  interface IPdfPage
```

---

# DotPdfium.Abstractions.IPdfPageCollection

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Abstractions
- **Type**: `interface`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Abstractions/IPdfPageCollection.cs:L8](/src/DotPdfium.Core/Abstractions/IPdfPageCollection.cs#L8)
- **Inheritance / Implements**: IEnumerable<IPdfPage>
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Represents a read-only collection of PDF pages that is compatible across all target frameworks (.NET 4.0+).

## Declaration

```csharp
public  interface IPdfPageCollection
```

---

# DotPdfium.Abstractions.IPdfPageEditor

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Abstractions
- **Type**: `interface`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Abstractions/IPdfPageEditor.cs:L10](/src/DotPdfium.Core/Abstractions/IPdfPageEditor.cs#L10)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Provides content and geometry editing operations on a specific PDF page.

## Declaration

```csharp
public  interface IPdfPageEditor
```

---

# DotPdfium.Abstractions.IPdfPageLink

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Abstractions
- **Type**: `interface`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Abstractions/IPdfPageLink.cs:L8](/src/DotPdfium.Core/Abstractions/IPdfPageLink.cs#L8)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Represents a hyperlink or destination link on a PDF page.

## Declaration

```csharp
public  interface IPdfPageLink
```

---

# DotPdfium.Abstractions.IPdfPageObject

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Abstractions
- **Type**: `interface`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Abstractions/IPdfPageObject.cs:L10](/src/DotPdfium.Core/Abstractions/IPdfPageObject.cs#L10)
- **Inheritance / Implements**: IDisposable
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Represents an object (text, image, path, form) on a PDF page.

## Declaration

```csharp
public  interface IPdfPageObject
```

---

# DotPdfium.Abstractions.IPdfPageRenderer

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Abstractions
- **Type**: `interface`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Abstractions/IPdfPageRenderer.cs:L10](/src/DotPdfium.Core/Abstractions/IPdfPageRenderer.cs#L10)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Defines high-level rendering operations for a PDF page.

## Declaration

```csharp
public  interface IPdfPageRenderer
```

---

# DotPdfium.Abstractions.IPdfSearchResult

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Abstractions
- **Type**: `interface`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Abstractions/IPdfSearchResult.cs:L8](/src/DotPdfium.Core/Abstractions/IPdfSearchResult.cs#L8)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Represents an individual match found during text search.

## Declaration

```csharp
public  interface IPdfSearchResult
```

---

# DotPdfium.Abstractions.IPdfSearchService

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Abstractions
- **Type**: `interface`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Abstractions/IPdfSearchService.cs:L9](/src/DotPdfium.Core/Abstractions/IPdfSearchService.cs#L9)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Provides text search operations across a PDF document or specific page.

## Declaration

```csharp
public  interface IPdfSearchService
```

---

# DotPdfium.Abstractions.IPdfTextPage

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Abstractions
- **Type**: `interface`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Abstractions/IPdfTextPage.cs:L8](/src/DotPdfium.Core/Abstractions/IPdfTextPage.cs#L8)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Provides text extraction and character boundary inspection for a PDF page.

## Declaration

```csharp
public  interface IPdfTextPage
```

---

# DotPdfium.Exceptions.PdfCorruptException

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Exceptions
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Exceptions/PdfCorruptException.cs:L9](/src/DotPdfium.Core/Exceptions/PdfCorruptException.cs#L9)
- **Inheritance / Implements**: PdfException
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Exception thrown when a PDF document is corrupt or has an invalid format.
- **Attributes**: `Serializable`

## Declaration

```csharp
public  class PdfCorruptException
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfCorruptException()             : base("The PDF document is corrupt or has an invalid format.")` | Initializes a new instance of the <see cref="PdfCorruptException"/> class. | [`L15`](src/DotPdfium.Core/Exceptions/PdfCorruptException.cs#L15) |
| `public PdfCorruptException(string message)             : base(message)` | Initializes a new instance of the <see cref="PdfCorruptException"/> class. | [`L24`](src/DotPdfium.Core/Exceptions/PdfCorruptException.cs#L24) |
| `public PdfCorruptException(string message, Exception innerException)             : base(message, innerException)` | Initializes a new instance of the <see cref="PdfCorruptException"/> class. | [`L34`](src/DotPdfium.Core/Exceptions/PdfCorruptException.cs#L34) |
| `protected PdfCorruptException(SerializationInfo info, StreamingContext context)             : base(info, context)` | Initializes a new instance of the <see cref="PdfCorruptException"/> class. | [`L45`](src/DotPdfium.Core/Exceptions/PdfCorruptException.cs#L45) |

---

# DotPdfium.Exceptions.PdfErrorCode

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Exceptions
- **Type**: `enum`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Exceptions/PdfErrorCode.cs:L6](/src/DotPdfium.Core/Exceptions/PdfErrorCode.cs#L6)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: PDF error status codes.

## Declaration

```csharp
public  enum PdfErrorCode
```

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `Success = 0` | `0` | No error. | [`L9`](src/DotPdfium.Core/Exceptions/PdfErrorCode.cs#L9) |
| `Unknown = 1` | `1` | Unknown error. | [`L12`](src/DotPdfium.Core/Exceptions/PdfErrorCode.cs#L12) |
| `FileNotFound = 2` | `2` | File not found or could not be opened. | [`L15`](src/DotPdfium.Core/Exceptions/PdfErrorCode.cs#L15) |
| `FormatError = 3` | `3` | File not in PDF format or corrupted. | [`L18`](src/DotPdfium.Core/Exceptions/PdfErrorCode.cs#L18) |
| `PasswordRequired = 4` | `4` | Password required or incorrect password. | [`L21`](src/DotPdfium.Core/Exceptions/PdfErrorCode.cs#L21) |
| `SecurityError = 5` | `5` | Unsupported security scheme. | [`L24`](src/DotPdfium.Core/Exceptions/PdfErrorCode.cs#L24) |
| `PageNotFound = 6` | `6` | Page not found or content error. | [`L27`](src/DotPdfium.Core/Exceptions/PdfErrorCode.cs#L27) |
| `XfaLoadError = 7` | `7` | Load XFA error. | [`L30`](src/DotPdfium.Core/Exceptions/PdfErrorCode.cs#L30) |
| `XfaLayoutError = 8` | `8` | Layout XFA error. | [`L33`](src/DotPdfium.Core/Exceptions/PdfErrorCode.cs#L33) |

---

# DotPdfium.Exceptions.PdfException

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Exceptions
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Exceptions/PdfException.cs:L11](/src/DotPdfium.Core/Exceptions/PdfException.cs#L11)
- **Inheritance / Implements**: Exception
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Base exception class for PDF operations.

## Declaration

```csharp
public  class PdfException
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfException()             : this(MapNativeError(PdfSysfontinfo.GetLastError()))` | Initializes a new instance of the <see cref="PdfException"/> class. | [`L19`](src/DotPdfium.Core/Exceptions/PdfException.cs#L19) |
| `public PdfException(PdfErrorCode errorCode)             : base($"PDF error (` | Initializes a new instance of the <see cref="PdfException"/> class. | [`L28`](src/DotPdfium.Core/Exceptions/PdfException.cs#L28) |
| `public PdfException(string message)             : base(message)` | Initializes a new instance of the <see cref="PdfException"/> class. | [`L38`](src/DotPdfium.Core/Exceptions/PdfException.cs#L38) |
| `public PdfException(string message, PdfErrorCode errorCode)             : base(message)` | Initializes a new instance of the <see cref="PdfException"/> class. | [`L49`](src/DotPdfium.Core/Exceptions/PdfException.cs#L49) |
| `public PdfException(string message, Exception innerException)             : base(message, innerException)` | Initializes a new instance of the <see cref="PdfException"/> class. | [`L60`](src/DotPdfium.Core/Exceptions/PdfException.cs#L60) |
| `public PdfException(string message, PdfErrorCode errorCode, Exception innerException)             : base(message, innerException)` | Initializes a new instance of the <see cref="PdfException"/> class. | [`L72`](src/DotPdfium.Core/Exceptions/PdfException.cs#L72) |
| `protected PdfException(SerializationInfo info, StreamingContext context)             : base(info, context)` | Initializes a new instance of the <see cref="PdfException"/> class. | [`L89`](src/DotPdfium.Core/Exceptions/PdfException.cs#L89) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfErrorCode ErrorCode` | Gets the associated PDF error code. | [`L14`](src/DotPdfium.Core/Exceptions/PdfException.cs#L14) |

---

# DotPdfium.Exceptions.PdfInvalidPasswordException

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Exceptions
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Exceptions/PdfInvalidPasswordException.cs:L9](/src/DotPdfium.Core/Exceptions/PdfInvalidPasswordException.cs#L9)
- **Inheritance / Implements**: PdfException
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Exception thrown when opening a PDF document with an incorrect password.
- **Attributes**: `Serializable`

## Declaration

```csharp
public  class PdfInvalidPasswordException
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfInvalidPasswordException()             : base("The provided password for this PDF document is incorrect.")` | Initializes a new instance of the <see cref="PdfInvalidPasswordException"/> class. | [`L15`](src/DotPdfium.Core/Exceptions/PdfInvalidPasswordException.cs#L15) |
| `public PdfInvalidPasswordException(string message)             : base(message)` | Initializes a new instance of the <see cref="PdfInvalidPasswordException"/> class. | [`L24`](src/DotPdfium.Core/Exceptions/PdfInvalidPasswordException.cs#L24) |
| `public PdfInvalidPasswordException(string message, Exception innerException)             : base(message, innerException)` | Initializes a new instance of the <see cref="PdfInvalidPasswordException"/> class. | [`L34`](src/DotPdfium.Core/Exceptions/PdfInvalidPasswordException.cs#L34) |
| `protected PdfInvalidPasswordException(SerializationInfo info, StreamingContext context)             : base(info, context)` | Initializes a new instance of the <see cref="PdfInvalidPasswordException"/> class. | [`L45`](src/DotPdfium.Core/Exceptions/PdfInvalidPasswordException.cs#L45) |

---

# DotPdfium.Exceptions.PdfPasswordRequiredException

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Exceptions
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Exceptions/PdfPasswordRequiredException.cs:L9](/src/DotPdfium.Core/Exceptions/PdfPasswordRequiredException.cs#L9)
- **Inheritance / Implements**: PdfException
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Exception thrown when attempting to open a password-protected PDF document without supplying a password.
- **Attributes**: `Serializable`

## Declaration

```csharp
public  class PdfPasswordRequiredException
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfPasswordRequiredException()             : base("Password is required to open this PDF document.")` | Initializes a new instance of the <see cref="PdfPasswordRequiredException"/> class. | [`L15`](src/DotPdfium.Core/Exceptions/PdfPasswordRequiredException.cs#L15) |
| `public PdfPasswordRequiredException(string message)             : base(message)` | Initializes a new instance of the <see cref="PdfPasswordRequiredException"/> class. | [`L24`](src/DotPdfium.Core/Exceptions/PdfPasswordRequiredException.cs#L24) |
| `public PdfPasswordRequiredException(string message, Exception innerException)             : base(message, innerException)` | Initializes a new instance of the <see cref="PdfPasswordRequiredException"/> class. | [`L34`](src/DotPdfium.Core/Exceptions/PdfPasswordRequiredException.cs#L34) |
| `protected PdfPasswordRequiredException(SerializationInfo info, StreamingContext context)             : base(info, context)` | Initializes a new instance of the <see cref="PdfPasswordRequiredException"/> class. | [`L45`](src/DotPdfium.Core/Exceptions/PdfPasswordRequiredException.cs#L45) |

---

# DotPdfium.Exceptions.PdfUnsupportedFeatureException

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Exceptions
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Exceptions/PdfUnsupportedFeatureException.cs:L9](/src/DotPdfium.Core/Exceptions/PdfUnsupportedFeatureException.cs#L9)
- **Inheritance / Implements**: PdfException
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Exception thrown when a PDF document requires an unsupported feature or security scheme.
- **Attributes**: `Serializable`

## Declaration

```csharp
public  class PdfUnsupportedFeatureException
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfUnsupportedFeatureException()             : base("The PDF document contains an unsupported feature or security scheme.")` | Initializes a new instance of the <see cref="PdfUnsupportedFeatureException"/> class. | [`L15`](src/DotPdfium.Core/Exceptions/PdfUnsupportedFeatureException.cs#L15) |
| `public PdfUnsupportedFeatureException(string message)             : base(message)` | Initializes a new instance of the <see cref="PdfUnsupportedFeatureException"/> class. | [`L24`](src/DotPdfium.Core/Exceptions/PdfUnsupportedFeatureException.cs#L24) |
| `public PdfUnsupportedFeatureException(string message, Exception innerException)             : base(message, innerException)` | Initializes a new instance of the <see cref="PdfUnsupportedFeatureException"/> class. | [`L34`](src/DotPdfium.Core/Exceptions/PdfUnsupportedFeatureException.cs#L34) |
| `protected PdfUnsupportedFeatureException(SerializationInfo info, StreamingContext context)             : base(info, context)` | Initializes a new instance of the <see cref="PdfUnsupportedFeatureException"/> class. | [`L45`](src/DotPdfium.Core/Exceptions/PdfUnsupportedFeatureException.cs#L45) |

---

# DotPdfium.Extensions.CharacterSetExtension

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Extensions
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Extensions/CharacterSetExtension.cs:L10](/src/DotPdfium.Core/Extensions/CharacterSetExtension.cs#L10)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Character set encoding and text extraction extension methods.
- **Attributes**: `CLSCompliant(false)`

## Declaration

```csharp
public static class CharacterSetExtension
```

### Methods

#### `CreateSubSet`
```csharp
public static byte[] CreateSubSet(this string fontPath, string sourceText)
```
- **Returns**: `byte[]`
- **XML Summary**: create SubCharacterSet
- **Is Extension Method**: Yes (Extension Target: `string`)
- **Parameters**:
  - `this string fontPath`
  - `string sourceText`
- **Source**: [src/DotPdfium.Core/Extensions/CharacterSetExtension.cs:L19](/src/DotPdfium.Core/Extensions/CharacterSetExtension.cs#L19)

#### `GetSupportedCodePoints`
```csharp
public static List<int> GetSupportedCodePoints(this string fontPath, string sourceText)
```
- **Returns**: `List<int>`
- **XML Summary**: Get Font Character key maybe can verify if it includes
- **Is Extension Method**: Yes (Extension Target: `string`)
- **Parameters**:
  - `this string fontPath`
  - `string sourceText`
- **Source**: [src/DotPdfium.Core/Extensions/CharacterSetExtension.cs:L34](/src/DotPdfium.Core/Extensions/CharacterSetExtension.cs#L34)

#### `GetCharacterInfo`
```csharp
public static List<FontCharacterInfo> GetCharacterInfo(
            this string fontPath,
            string sourceText
        )
```
- **Returns**: `List<FontCharacterInfo>`
- **XML Summary**: Gets detailed information about the font characters.
- **Is Extension Method**: Yes (Extension Target: `string`)
- **Parameters**:
  - `this string fontPath`
  - `string sourceText`
- **Source**: [src/DotPdfium.Core/Extensions/CharacterSetExtension.cs:L45](/src/DotPdfium.Core/Extensions/CharacterSetExtension.cs#L45)

---

# DotPdfium.Extensions.FontCharacterInfo

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Extensions
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L1111](/src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L1111)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Font character information and outline metrics model.
- **Attributes**: `CLSCompliant(false)`

## Declaration

```csharp
public sealed class FontCharacterInfo
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public FontCharacterInfo(int codePoint, ushort glyphId)` | Initializes a new instance of the <see cref="FontCharacterInfo"/> class. | [`L1137`](src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L1137) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public int CodePoint` | Gets or sets the value of CodePoint. | [`L1117`](src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L1117) |
| `public ushort GlyphId` | Gets or sets the value of GlyphId. | [`L1122`](src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L1122) |
| `public bool IsSupported` | Gets or sets the value of IsSupported. | [`L1127`](src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L1127) |

---

# DotPdfium.Extensions.PdfPageExtensions

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Extensions
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Extensions/PdfPageExtensions.cs:L11](/src/DotPdfium.Core/Extensions/PdfPageExtensions.cs#L11)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: PDF page rendering and object operation extension methods.

## Declaration

```csharp
public static class PdfPageExtensions
```

### Methods

#### `BoundsToRenderClip`
```csharp
public static PdfRectangle BoundsToRenderClip(
            this IPdfPage page,
            PdfRectangle bounds,
            int width,
            int height,
            PdfRotation rotate
        )
```
- **Returns**: `PdfRectangle`
- **XML Summary**: Calculates the device pixel clip rectangle for a given user space bounding box and render dimensions.
- **Is Extension Method**: Yes (Extension Target: `IPdfPage`)
- **Parameters**:
  - `this IPdfPage page`
  - `PdfRectangle bounds`
  - `int width`
  - `int height`
  - `PdfRotation rotate`
- **Source**: [src/DotPdfium.Core/Extensions/PdfPageExtensions.cs:L16](/src/DotPdfium.Core/Extensions/PdfPageExtensions.cs#L16)

#### `Close`
```csharp
public static void Close(this IPdfDocument document)
```
- **Returns**: `void`
- **XML Summary**: Performs the Close operation.
- **Is Extension Method**: Yes (Extension Target: `IPdfDocument`)
- **Parameters**:
  - `this IPdfDocument document`
- **Source**: [src/DotPdfium.Core/Extensions/PdfPageExtensions.cs:L51](/src/DotPdfium.Core/Extensions/PdfPageExtensions.cs#L51)

#### `GetBoundedText`
```csharp
public static string GetBoundedText(this IPdfPage page, double left, double top, double right, double bottom)
```
- **Returns**: `string`
- **XML Summary**: Gets BoundedText.
- **Is Extension Method**: Yes (Extension Target: `IPdfPage`)
- **Parameters**:
  - `this IPdfPage page`
  - `double left`
  - `double top`
  - `double right`
  - `double bottom`
- **Source**: [src/DotPdfium.Core/Extensions/PdfPageExtensions.cs:L65](/src/DotPdfium.Core/Extensions/PdfPageExtensions.cs#L65)

#### `GetBoundedText`
```csharp
public static string GetBoundedText(this IPdfPage page, float left, float top, float right, float bottom)
```
- **Returns**: `string`
- **XML Summary**: Gets BoundedText.
- **Is Extension Method**: Yes (Extension Target: `IPdfPage`)
- **Parameters**:
  - `this IPdfPage page`
  - `float left`
  - `float top`
  - `float right`
  - `float bottom`
- **Source**: [src/DotPdfium.Core/Extensions/PdfPageExtensions.cs:L80](/src/DotPdfium.Core/Extensions/PdfPageExtensions.cs#L80)

#### `GetPdfEditable`
```csharp
public static bool GetPdfEditable(this IPdfPage page)
```
- **Returns**: `bool`
- **XML Summary**: Gets PdfEditable.
- **Is Extension Method**: Yes (Extension Target: `IPdfPage`)
- **Parameters**:
  - `this IPdfPage page`
- **Source**: [src/DotPdfium.Core/Extensions/PdfPageExtensions.cs:L91](/src/DotPdfium.Core/Extensions/PdfPageExtensions.cs#L91)

#### `GetCharacterIndexAtPosition`
```csharp
public static int GetCharacterIndexAtPosition(this IPdfDocument document, int pageIndex, PdfPoint location, float xTolerance = 4f, float yTolerance = 4f)
```
- **Returns**: `int`
- **XML Summary**: Gets CharacterIndexAtPosition.
- **Is Extension Method**: Yes (Extension Target: `IPdfDocument`)
- **Parameters**:
  - `this IPdfDocument document`
  - `int pageIndex`
  - `PdfPoint location`
  - `float xTolerance = 4f`
  - `float yTolerance = 4f`
- **Source**: [src/DotPdfium.Core/Extensions/PdfPageExtensions.cs:L105](/src/DotPdfium.Core/Extensions/PdfPageExtensions.cs#L105)

#### `GetWordAtPosition`
```csharp
public static bool GetWordAtPosition(this IPdfDocument document, int pageIndex, PdfPoint location, float xTolerance, float yTolerance, out PdfTextSpan span)
```
- **Returns**: `bool`
- **XML Summary**: Gets WordAtPosition.
- **Is Extension Method**: Yes (Extension Target: `IPdfDocument`)
- **Parameters**:
  - `this IPdfDocument document`
  - `int pageIndex`
  - `PdfPoint location`
  - `float xTolerance`
  - `float yTolerance`
  - `out PdfTextSpan span`
- **Source**: [src/DotPdfium.Core/Extensions/PdfPageExtensions.cs:L122](/src/DotPdfium.Core/Extensions/PdfPageExtensions.cs#L122)

---

# DotPdfium.Extensions.TrueTypeFontSubsetter

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Extensions
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L14](/src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L14)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: A small, dependency-free TrueType subsetter for sfnt fonts whose outlines are stored in glyf/loca.
It intentionally does not support CFF/CFF2 OpenType fonts, variable-font variation deltas, shaping,
GSUB/GPOS closure, or TTC collections.
- **Attributes**: `CLSCompliant(false)`

## Declaration

```csharp
public static class TrueTypeFontSubsetter
```

### Methods

#### `GetCharacterInfo`
```csharp
public static List<FontCharacterInfo> GetCharacterInfo(string fontPath, string sourceText)
```
- **Returns**: `List<FontCharacterInfo>`
- **XML Summary**: Gets CharacterInfo.
- **Is Extension Method**: No
- **Parameters**:
  - `string fontPath`
  - `string sourceText`
- **Source**: [src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L23](/src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L23)

#### `GetFontCharacters`
```csharp
public static List<int> GetFontCharacters(string fontPath, string sourceText)
```
- **Returns**: `List<int>`
- **XML Summary**: Check whether the font contains each Unicode code point in the text.
The supported character returns the original code point, and the unsupported character returns 0.
The return order is consistent with the order of Unicode code points in the input text.
The corresponding Unicode code point is returned when the font is supported; Returns 0 when not supported.
</returns>
- **Is Extension Method**: No
- **Parameters**:
  - `string fontPath`
  - `string sourceText`
- **Source**: [src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L61](/src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L61)

#### `GetFontCharacters`
```csharp
public static List<int> GetFontCharacters(byte[] fontBytes, string sourceText)
```
- **Returns**: `List<int>`
- **XML Summary**: Check whether the font data contains each Unicode code point in the text.
- **Is Extension Method**: No
- **Parameters**:
  - `byte[] fontBytes`
  - `string sourceText`
- **Source**: [src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L79](/src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L79)

#### `CreateSubset`
```csharp
public static byte[] CreateSubset(string fontPath, string text)
```
- **Returns**: `byte[]`
- **XML Summary**: Creates a subset.
- **Is Extension Method**: No
- **Parameters**:
  - `string fontPath`
  - `string text`
- **Source**: [src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L113](/src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L113)

#### `CreateSubset`
```csharp
public static byte[] CreateSubset(byte[] fontBytes, string text)
```
- **Returns**: `byte[]`
- **XML Summary**: Creates a subset.
- **Is Extension Method**: No
- **Parameters**:
  - `byte[] fontBytes`
  - `string text`
- **Source**: [src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L128](/src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L128)

---

# DotPdfium.Models.PageCharacterInformation

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Models
- **Type**: `struct`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Models/PageCharacterInformation.cs:L7](/src/DotPdfium.Core/Models/PageCharacterInformation.cs#L7)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Describes a character in a PDF page text stream, including its position and
text rendering properties.

## Declaration

```csharp
public readonly struct PageCharacterInformation
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PageCharacterInformation(             int page,             int offset,             string character,             string font,             double fontSize,             int fontWeight,             PdfFontDescriptorFlags flags,             PdfRectangle bounds,             PdfPoint? origin,             PdfColor fillColor,             PdfTextRenderingMode renderMode         )` | Initializes a new instance of the <see cref="PageCharacterInformation"/> class. | [`L68`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L68) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public int Page` | Gets or sets the currently displayed page index (zero-based). | [`L12`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L12) |
| `public int Offset` | Gets or sets the value of Offset. | [`L16`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L16) |
| `public double FontSize` | Gets or sets the value of FontSize. | [`L20`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L20) |
| `public int FontWeight` | Gets or sets the value of FontWeight. | [`L24`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L24) |
| `public string Font` | Gets or sets the value of Font. | [`L28`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L28) |
| `public PdfFontDescriptorFlags FontFlags` | Gets or sets the value of FontFlags. | [`L32`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L32) |
| `public string Character` | Gets or sets the value of Character. | [`L36`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L36) |
| `public PdfRectangle Bounds` | Gets or sets the geometric bounding rectangle. | [`L40`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L40) |
| `public PdfPoint? Origin` | Gets or sets the value of Origin. | [`L44`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L44) |
| `public PdfColor FillColor` | Gets or sets the value of FillColor. | [`L48`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L48) |
| `public PdfTextRenderingMode RenderMode` | Gets or sets the value of RenderMode. | [`L52`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L52) |

---

# DotPdfium.Models.PageCharacterPosition

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Models
- **Type**: `struct`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Models/PageCharacterPosition.cs:L8](/src/DotPdfium.Core/Models/PageCharacterPosition.cs#L8)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Describes a character in a PDF page text stream and its position in PDF user space.

## Declaration

```csharp
public readonly struct PageCharacterPosition
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PageCharacterPosition(             int page,             int offset,             string character,             float left,             float top,             float right,             float bottom,             PdfPoint? origin         )` | Initializes a new instance of the <see cref="PageCharacterPosition"/> class. | [`L67`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L67) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public int Page` | Gets or sets the currently displayed page index (zero-based). | [`L13`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L13) |
| `public int Offset` | Gets or sets the value of Offset. | [`L17`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L17) |
| `public string Character` | Gets or sets the value of Character. | [`L21`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L21) |
| `public float Left` | Gets or sets the value of Left. | [`L25`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L25) |
| `public float Top` | Gets or sets the value of Top. | [`L29`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L29) |
| `public float Right` | Gets or sets the value of Right. | [`L33`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L33) |
| `public float Bottom` | Gets or sets the value of Bottom. | [`L37`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L37) |
| `public PdfPoint? Origin` | Gets or sets the value of Origin. | [`L41`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L41) |
| `public PdfRectangle Bounds` | Gets or sets the geometric bounding rectangle. | [`L46`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L46) |
| `public float Width` | Gets or sets the value of Width. | [`L50`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L50) |
| `public float Height` | Gets or sets the value of Height. | [`L54`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L54) |

---

# DotPdfium.Models.PdfAnnotationType

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Models
- **Type**: `enum`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Models/PdfAnnotationType.cs:L6](/src/DotPdfium.Core/Models/PdfAnnotationType.cs#L6)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Specifies the subtype of a PDF annotation.

## Declaration

```csharp
public  enum PdfAnnotationType
```

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `Unknown = 0` | `0` | Unknown annotation type. | [`L9`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L9) |
| `Text = 1` | `1` | Text annotation (sticky note). | [`L12`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L12) |
| `Link = 2` | `2` | Hyperlink or document destination annotation. | [`L15`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L15) |
| `FreeText = 3` | `3` | Free text annotation displayed directly on page. | [`L18`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L18) |
| `Line = 4` | `4` | Line annotation with endpoints. | [`L21`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L21) |
| `Square = 5` | `5` | Square (rectangle) annotation. | [`L24`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L24) |
| `Circle = 6` | `6` | Circle (ellipse) annotation. | [`L27`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L27) |
| `Polygon = 7` | `7` | Polygon annotation composed of multiple vertices. | [`L30`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L30) |
| `Polyline = 8` | `8` | Polyline annotation composed of connected line segments. | [`L33`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L33) |
| `Highlight = 9` | `9` | Highlight text markup annotation. | [`L36`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L36) |
| `Underline = 10` | `10` | Underline text markup annotation. | [`L39`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L39) |
| `Squiggly = 11` | `11` | Squiggly underline text markup annotation. | [`L42`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L42) |
| `Strikeout = 12` | `12` | Strikeout text markup annotation. | [`L45`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L45) |
| `Stamp = 13` | `13` | Rubber stamp annotation. | [`L48`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L48) |
| `Caret = 14` | `14` | Caret annotation indicating text insertion. | [`L51`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L51) |
| `Ink = 15` | `15` | Ink freehand drawing annotation. | [`L54`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L54) |
| `Popup = 16` | `16` | Pop-up window associated with another annotation. | [`L57`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L57) |
| `FileAttachment = 17` | `17` | Embedded file attachment annotation. | [`L60`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L60) |
| `Sound = 18` | `18` | Sound annotation. | [`L63`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L63) |
| `Movie = 19` | `19` | Movie annotation. | [`L66`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L66) |
| `Widget = 20` | `20` | Interactive form field widget annotation. | [`L69`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L69) |
| `Screen = 21` | `21` | Screen media annotation. | [`L72`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L72) |
| `PrinterMark = 22` | `22` | Printer's mark annotation. | [`L75`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L75) |
| `TrapNet = 23` | `23` | Trap network annotation. | [`L78`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L78) |
| `Watermark = 24` | `24` | Watermark annotation. | [`L81`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L81) |
| `ThreeD = 25` | `25` | 3D artwork annotation. | [`L84`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L84) |
| `RichMedia = 26` | `26` | Rich media annotation. | [`L87`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L87) |
| `XFAWidget = 27` | `27` | XFA form widget annotation. | [`L90`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L90) |

---

# DotPdfium.Models.PdfAnnotFlag

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Models
- **Type**: `enum`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Models/PdfAnnotFlag.cs:L8](/src/DotPdfium.Core/Models/PdfAnnotFlag.cs#L8)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Flags specifying characteristics and display behavior of an annotation (PDF 32000-1 Table 165).
- **Attributes**: `Flags`

## Declaration

```csharp
public  enum PdfAnnotFlag
```

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `None = 0` | `0` | Default flags. | [`L12`](src/DotPdfium.Core/Models/PdfAnnotFlag.cs#L12) |
| `Invisible = 1 << 0` | `1 << 0` | Do not display annotation if handler unavailable. | [`L15`](src/DotPdfium.Core/Models/PdfAnnotFlag.cs#L15) |
| `Hidden = 1 << 1` | `1 << 1` | Do not display or print annotation. | [`L18`](src/DotPdfium.Core/Models/PdfAnnotFlag.cs#L18) |
| `Print = 1 << 2` | `1 << 2` | Print annotation when page is printed. | [`L21`](src/DotPdfium.Core/Models/PdfAnnotFlag.cs#L21) |
| `NoZoom = 1 << 3` | `1 << 3` | Do not scale annotation appearance with page zoom. | [`L24`](src/DotPdfium.Core/Models/PdfAnnotFlag.cs#L24) |
| `NoRotate = 1 << 4` | `1 << 4` | Do not rotate annotation appearance with page rotation. | [`L27`](src/DotPdfium.Core/Models/PdfAnnotFlag.cs#L27) |
| `NoView = 1 << 5` | `1 << 5` | Do not display annotation on screen. | [`L30`](src/DotPdfium.Core/Models/PdfAnnotFlag.cs#L30) |
| `ReadOnly = 1 << 6` | `1 << 6` | Do not allow user interaction. | [`L33`](src/DotPdfium.Core/Models/PdfAnnotFlag.cs#L33) |
| `Locked = 1 << 7` | `1 << 7` | Do not allow annotation modification or deletion. | [`L36`](src/DotPdfium.Core/Models/PdfAnnotFlag.cs#L36) |
| `ToggleNoView = 1 << 8` | `1 << 8` | Invert interpretation of NoView flag. | [`L39`](src/DotPdfium.Core/Models/PdfAnnotFlag.cs#L39) |

---

# DotPdfium.Models.PdfColor

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Models
- **Type**: `struct`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Models/PdfColor.cs:L8](/src/DotPdfium.Core/Models/PdfColor.cs#L8)
- **Inheritance / Implements**: IEquatable<PdfColor>
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Represents an ARGB (alpha, red, green, blue) color.

## Declaration

```csharp
public readonly struct PdfColor
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfColor(byte a, byte r, byte green, byte b)` | Initializes a new instance of the <see cref="PdfColor"/> class. | [`L34`](src/DotPdfium.Core/Models/PdfColor.cs#L34) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public byte A` | Gets or sets the value of A. | [`L13`](src/DotPdfium.Core/Models/PdfColor.cs#L13) |
| `public byte R` | Gets or sets the value of R. | [`L17`](src/DotPdfium.Core/Models/PdfColor.cs#L17) |
| `public byte G` | Gets or sets the value of G. | [`L21`](src/DotPdfium.Core/Models/PdfColor.cs#L21) |
| `public byte B` | Gets or sets the value of B. | [`L25`](src/DotPdfium.Core/Models/PdfColor.cs#L25) |

### Methods

#### `FromArgb`
```csharp
public static PdfColor FromArgb(byte a, byte r, byte g, byte b)
```
- **Returns**: `PdfColor`
- **XML Summary**: Performs the FromArgb operation.
- **Is Extension Method**: No
- **Parameters**:
  - `byte a`
  - `byte r`
  - `byte g`
  - `byte b`
- **Source**: [src/DotPdfium.Core/Models/PdfColor.cs:L50](/src/DotPdfium.Core/Models/PdfColor.cs#L50)

#### `FromArgb`
```csharp
public static PdfColor FromArgb(byte r, byte g, byte b)
```
- **Returns**: `PdfColor`
- **XML Summary**: Performs the FromArgb operation.
- **Is Extension Method**: No
- **Parameters**:
  - `byte r`
  - `byte g`
  - `byte b`
- **Source**: [src/DotPdfium.Core/Models/PdfColor.cs:L59](/src/DotPdfium.Core/Models/PdfColor.cs#L59)

#### `FromRgb`
```csharp
public static PdfColor FromRgb(byte r, byte g, byte b)
```
- **Returns**: `PdfColor`
- **XML Summary**: Performs the FromRgb operation.
- **Is Extension Method**: No
- **Parameters**:
  - `byte r`
  - `byte g`
  - `byte b`
- **Source**: [src/DotPdfium.Core/Models/PdfColor.cs:L68](/src/DotPdfium.Core/Models/PdfColor.cs#L68)

#### `FromArgb`
```csharp
public static PdfColor FromArgb(int argb)
```
- **Returns**: `PdfColor`
- **XML Summary**: Performs the FromArgb operation.
- **Is Extension Method**: No
- **Parameters**:
  - `int argb`
- **Source**: [src/DotPdfium.Core/Models/PdfColor.cs:L75](/src/DotPdfium.Core/Models/PdfColor.cs#L75)

#### `ToArgb`
```csharp
public int ToArgb()
```
- **Returns**: `int`
- **XML Summary**: Performs the ToArgb operation.
- **Is Extension Method**: No
- **Source**: [src/DotPdfium.Core/Models/PdfColor.cs:L89](/src/DotPdfium.Core/Models/PdfColor.cs#L89)

#### `ToBgra`
```csharp
public int ToBgra()
```
- **Returns**: `int`
- **XML Summary**: Performs the ToBgra operation.
- **Is Extension Method**: No
- **Source**: [src/DotPdfium.Core/Models/PdfColor.cs:L95](/src/DotPdfium.Core/Models/PdfColor.cs#L95)

#### `ToRgba`
```csharp
public int ToRgba()
```
- **Returns**: `int`
- **XML Summary**: Performs the ToRgba operation.
- **Is Extension Method**: No
- **Source**: [src/DotPdfium.Core/Models/PdfColor.cs:L101](/src/DotPdfium.Core/Models/PdfColor.cs#L101)

#### `Equals`
```csharp
public bool Equals(PdfColor other)
```
- **Returns**: `bool`
- **XML Summary**: Performs the Equals operation.
- **Is Extension Method**: No
- **Parameters**:
  - `PdfColor other`
- **Source**: [src/DotPdfium.Core/Models/PdfColor.cs:L145](/src/DotPdfium.Core/Models/PdfColor.cs#L145)

#### `Equals`
```csharp
public override bool Equals(object obj)
```
- **Returns**: `bool`
- **XML Summary**: Performs the Equals operation.
- **Is Extension Method**: No
- **Parameters**:
  - `object obj`
- **Source**: [src/DotPdfium.Core/Models/PdfColor.cs:L152](/src/DotPdfium.Core/Models/PdfColor.cs#L152)

#### `GetHashCode`
```csharp
public override int GetHashCode()
```
- **Returns**: `int`
- **XML Summary**: Gets the hash code.
- **Is Extension Method**: No
- **Source**: [src/DotPdfium.Core/Models/PdfColor.cs:L158](/src/DotPdfium.Core/Models/PdfColor.cs#L158)

#### `ToString`
```csharp
public override string ToString()
```
- **Returns**: `string`
- **XML Summary**: Performs the ToString operation.
- **Is Extension Method**: No
- **Source**: [src/DotPdfium.Core/Models/PdfColor.cs:L179](/src/DotPdfium.Core/Models/PdfColor.cs#L179)

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `public static readonly PdfColor Empty` | `new PdfColor(0, 0, 0, 0)` | Gets or sets the value of Empty. | [`L106`](src/DotPdfium.Core/Models/PdfColor.cs#L106) |
| `public static readonly PdfColor Transparent` | `new PdfColor(0, 0, 0, 0)` | Gets or sets the value of Transparent. | [`L110`](src/DotPdfium.Core/Models/PdfColor.cs#L110) |
| `public static readonly PdfColor Black` | `new PdfColor(255, 0, 0, 0)` | Gets or sets the value of Black. | [`L114`](src/DotPdfium.Core/Models/PdfColor.cs#L114) |
| `public static readonly PdfColor White` | `new PdfColor(255, 255, 255, 255)` | Gets or sets the value of White. | [`L118`](src/DotPdfium.Core/Models/PdfColor.cs#L118) |
| `public static readonly PdfColor Red` | `new PdfColor(255, 255, 0, 0)` | Gets or sets the value of Red. | [`L122`](src/DotPdfium.Core/Models/PdfColor.cs#L122) |
| `public static readonly PdfColor Green` | `new PdfColor(255, 0, 255, 0)` | Gets or sets the value of Green. | [`L126`](src/DotPdfium.Core/Models/PdfColor.cs#L126) |
| `public static readonly PdfColor Blue` | `new PdfColor(255, 0, 0, 255)` | Gets or sets the value of Blue. | [`L130`](src/DotPdfium.Core/Models/PdfColor.cs#L130) |
| `public static readonly PdfColor Yellow` | `new PdfColor(255, 255, 255, 0)` | Gets or sets the value of Yellow. | [`L134`](src/DotPdfium.Core/Models/PdfColor.cs#L134) |
| `public static readonly PdfColor Gray` | `new PdfColor(255, 128, 128, 128)` | Gets or sets the value of Gray. | [`L138`](src/DotPdfium.Core/Models/PdfColor.cs#L138) |

### Operators

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public static bool operator ==(PdfColor left, PdfColor right)` | Determines whether two instances are equal. | [`L166`](src/DotPdfium.Core/Models/PdfColor.cs#L166) |
| `public static bool operator !=(PdfColor left, PdfColor right)` | Determines whether two instances are not equal. | [`L173`](src/DotPdfium.Core/Models/PdfColor.cs#L173) |

---

# DotPdfium.Models.PdfFileidType

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Models
- **Type**: `enum`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Models/PdfFileidType.cs:L6](/src/DotPdfium.Core/Models/PdfFileidType.cs#L6)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Specifies the type of file identifier from the PDF trailer.

## Declaration

```csharp
public  enum PdfFileidType
```

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `Permanent = 0` | `0` | Permanent file identifier created when document was first created. | [`L9`](src/DotPdfium.Core/Models/PdfFileidType.cs#L9) |
| `Changing = 1` | `1` | Changing file identifier updated each time document is modified. | [`L12`](src/DotPdfium.Core/Models/PdfFileidType.cs#L12) |

---

# DotPdfium.Models.PdfFitMode

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Models
- **Type**: `enum`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Models/PdfFitMode.cs:L6](/src/DotPdfium.Core/Models/PdfFitMode.cs#L6)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Specifies how rendered content fits within a target dimension or bounding box.

## Declaration

```csharp
public  enum PdfFitMode
```

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `None = 0` | `0` | No fitting; use explicit dimensions or DPI. | [`L9`](src/DotPdfium.Core/Models/PdfFitMode.cs#L9) |
| `FitWidth = 1` | `1` | Fit target width while maintaining original aspect ratio. | [`L12`](src/DotPdfium.Core/Models/PdfFitMode.cs#L12) |
| `FitHeight = 2` | `2` | Fit target height while maintaining original aspect ratio. | [`L15`](src/DotPdfium.Core/Models/PdfFitMode.cs#L15) |
| `FitAuto = 3` | `3` | Fit within the target rectangle (letterbox) while maintaining original aspect ratio. | [`L18`](src/DotPdfium.Core/Models/PdfFitMode.cs#L18) |
| `Stretch = 4` | `4` | Stretch content to exactly fill target width and height without maintaining aspect ratio. | [`L21`](src/DotPdfium.Core/Models/PdfFitMode.cs#L21) |

---

# DotPdfium.Models.PdfFontDescriptorFlags

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Models
- **Type**: `enum`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs:L11](/src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L11)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: PDF font descriptor flags enum.
- **Attributes**: `Flags`

## Declaration

```csharp
public  enum PdfFontDescriptorFlags
```

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `None = 0` | `0` | None / default state. | [`L17`](src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L17) |
| `FixedPitch = 1 << 0` | `1 << 0` | FixedPitch option. | [`L21`](src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L21) |
| `Serif = 1 << 1` | `1 << 1` | Serif option. | [`L25`](src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L25) |
| `Symbolic = 1 << 2` | `1 << 2` | Symbolic option. | [`L29`](src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L29) |
| `Script = 1 << 3` | `1 << 3` | Script option. | [`L33`](src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L33) |
| `NonSymbolic = 1 << 5` | `1 << 5` | NonSymbolic option. | [`L37`](src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L37) |
| `Italic = 1 << 6` | `1 << 6` | Italic option. | [`L41`](src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L41) |
| `AllCaps = 1 << 16` | `1 << 16` | AllCaps option. | [`L45`](src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L45) |
| `SmallCaps = 1 << 17` | `1 << 17` | SmallCaps option. | [`L49`](src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L49) |
| `ForceBold = 1 << 18` | `1 << 18` | ForceBold option. | [`L53`](src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L53) |

---

# DotPdfium.Models.PdfFontType

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Models
- **Type**: `enum`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Models/PdfFontType.cs:L6](/src/DotPdfium.Core/Models/PdfFontType.cs#L6)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Specifies the PDF font type.

## Declaration

```csharp
public  enum PdfFontType
```

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `Type1 = 1` | `1` | Type1 option. | [`L11`](src/DotPdfium.Core/Models/PdfFontType.cs#L11) |
| `TrueType = 2` | `2` | TrueType option. | [`L15`](src/DotPdfium.Core/Models/PdfFontType.cs#L15) |

---

# DotPdfium.Models.PdfFormFieldType

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Models
- **Type**: `enum`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Models/PdfFormFieldType.cs:L6](/src/DotPdfium.Core/Models/PdfFormFieldType.cs#L6)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Specifies the type of an interactive PDF form field.

## Declaration

```csharp
public  enum PdfFormFieldType
```

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `Unknown = 0` | `0` | Unknown or unrecognized field type. | [`L9`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L9) |
| `PushButton = 1` | `1` | Push button control. | [`L12`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L12) |
| `CheckBox = 2` | `2` | Check box toggle control. | [`L15`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L15) |
| `RadioButton = 3` | `3` | Radio button choice control. | [`L18`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L18) |
| `ComboBox = 4` | `4` | Drop-down combo box list control. | [`L21`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L21) |
| `ListBox = 5` | `5` | Scrollable list box control. | [`L24`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L24) |
| `TextField = 6` | `6` | Text input field. | [`L27`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L27) |
| `Signature = 7` | `7` | Digital signature field. | [`L30`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L30) |
| `XFA = 8` | `8` | Generic XFA field. | [`L33`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L33) |
| `XFACheckBox = 9` | `9` | XFA check box control. | [`L36`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L36) |
| `XFAComboBox = 10` | `10` | XFA combo box control. | [`L39`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L39) |
| `XFAImageField = 11` | `11` | XFA image field. | [`L42`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L42) |
| `XFAListBox = 12` | `12` | XFA list box control. | [`L45`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L45) |
| `XFAPushButton = 13` | `13` | XFA push button control. | [`L48`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L48) |
| `XFASignature = 14` | `14` | XFA signature field. | [`L51`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L51) |
| `XFATextField = 15` | `15` | XFA text field. | [`L54`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L54) |

---

# DotPdfium.Models.PdfOpenOptions

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Models
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Models/PdfOpenOptions.cs:L8](/src/DotPdfium.Core/Models/PdfOpenOptions.cs#L8)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Options for opening a PDF document.

## Declaration

```csharp
public  class PdfOpenOptions
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfOpenOptions()` | Initializes a new instance of the <see cref="PdfOpenOptions"/> class. | [`L24`](src/DotPdfium.Core/Models/PdfOpenOptions.cs#L24) |
| `public PdfOpenOptions(string password, bool leaveOpen = false)` | Initializes a new instance of the <see cref="PdfOpenOptions"/> class with the specified password and stream ownership. | [`L33`](src/DotPdfium.Core/Models/PdfOpenOptions.cs#L33) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public string Password` | Gets or sets the password used to open the PDF document. | [`L13`](src/DotPdfium.Core/Models/PdfOpenOptions.cs#L13) |
| `public bool LeaveOpen` | Gets or sets a value indicating whether to leave the underlying stream open
after the PDF document is disposed. Only applicable when opening from a stream. | [`L19`](src/DotPdfium.Core/Models/PdfOpenOptions.cs#L19) |

---

# DotPdfium.Models.PdfPageLink

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Models
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Models/PdfPageLink.cs:L8](/src/DotPdfium.Core/Models/PdfPageLink.cs#L8)
- **Inheritance / Implements**: IPdfPageLink
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Describes a link on a PDF page.

## Declaration

```csharp
public  class PdfPageLink
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfPageLink(             PdfRectangle bounds,             string uri,             int? destinationPageIndex = null,             PdfAnnotationType annotationType = PdfAnnotationType.Link,             string content = null,             string author = null)` | Initializes a new instance of the <see cref="PdfPageLink"/> class. | [`L40`](src/DotPdfium.Core/Models/PdfPageLink.cs#L40) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfRectangle Bounds` | Gets the bounding box of the link in PDF user space coordinates. | [`L11`](src/DotPdfium.Core/Models/PdfPageLink.cs#L11) |
| `public string Uri` | Gets the target destination URI, or null if it is an internal page jump. | [`L14`](src/DotPdfium.Core/Models/PdfPageLink.cs#L14) |
| `public int? DestinationPageIndex` | Gets the zero-based target page index, or null if it targets an external URI. | [`L17`](src/DotPdfium.Core/Models/PdfPageLink.cs#L17) |
| `public int? TargetPage` | Gets the zero-based target page index (alias for DestinationPageIndex). | [`L20`](src/DotPdfium.Core/Models/PdfPageLink.cs#L20) |
| `public PdfAnnotationType AnnotationType` | Gets the annotation subtype of this link. | [`L23`](src/DotPdfium.Core/Models/PdfPageLink.cs#L23) |
| `public string Content` | Gets the textual content or comment associated with this annotation, or null. | [`L26`](src/DotPdfium.Core/Models/PdfPageLink.cs#L26) |
| `public string Author` | Gets the author of this annotation, or null. | [`L29`](src/DotPdfium.Core/Models/PdfPageLink.cs#L29) |

---

# DotPdfium.Models.PdfPageObjectType

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Models
- **Type**: `enum`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Models/PdfPageObjectType.cs:L6](/src/DotPdfium.Core/Models/PdfPageObjectType.cs#L6)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Specifies the type of a PDF page object.

## Declaration

```csharp
public  enum PdfPageObjectType
```

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `Unknown = 0` | `0` | Unknown option. | [`L11`](src/DotPdfium.Core/Models/PdfPageObjectType.cs#L11) |
| `Text = 1` | `1` | Text option. | [`L15`](src/DotPdfium.Core/Models/PdfPageObjectType.cs#L15) |
| `Path = 2` | `2` | Path option. | [`L19`](src/DotPdfium.Core/Models/PdfPageObjectType.cs#L19) |
| `Image = 3` | `3` | Image option. | [`L23`](src/DotPdfium.Core/Models/PdfPageObjectType.cs#L23) |
| `Shading = 4` | `4` | Shading option. | [`L27`](src/DotPdfium.Core/Models/PdfPageObjectType.cs#L27) |
| `Form = 5` | `5` | Form option. | [`L31`](src/DotPdfium.Core/Models/PdfPageObjectType.cs#L31) |

---

# DotPdfium.Models.PdfPagePoint

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Models
- **Type**: `struct`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Models/PdfPagePoint.cs:L8](/src/DotPdfium.Core/Models/PdfPagePoint.cs#L8)
- **Inheritance / Implements**: IEquatable<PdfPagePoint>
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Represents a point located on a specific page of a PDF document in PDF user space.

## Declaration

```csharp
public readonly struct PdfPagePoint
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfPagePoint(int page, PdfPoint location)` | Initializes a new instance of the <see cref="PdfPagePoint"/> struct with a page index and a <see cref="PdfPoint"/>. | [`L38`](src/DotPdfium.Core/Models/PdfPagePoint.cs#L38) |
| `public PdfPagePoint(int page, float x, float y)             : this(page, new PdfPoint(x, y))` | Initializes a new instance of the <see cref="PdfPagePoint"/> struct with a page index and x/y coordinates. | [`L50`](src/DotPdfium.Core/Models/PdfPagePoint.cs#L50) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public int Page` | Gets the zero-based page index. Returns -1 for an empty or invalid point. | [`L21`](src/DotPdfium.Core/Models/PdfPagePoint.cs#L21) |
| `public PdfPoint Location` | Gets the coordinates in PDF user space (in points, origin typically at bottom-left). | [`L26`](src/DotPdfium.Core/Models/PdfPagePoint.cs#L26) |
| `public bool IsValid` | Gets a value indicating whether this point represents a valid location on a page. | [`L31`](src/DotPdfium.Core/Models/PdfPagePoint.cs#L31) |

### Methods

#### `Deconstruct`
```csharp
public void Deconstruct(out int page, out PdfPoint location)
```
- **Returns**: `void`
- **XML Summary**: Deconstructs this instance into its page index and location.
- **Is Extension Method**: No
- **Parameters**:
  - `out int page`
  - `out PdfPoint location`
- **Source**: [src/DotPdfium.Core/Models/PdfPagePoint.cs:L58](/src/DotPdfium.Core/Models/PdfPagePoint.cs#L58)

#### `Deconstruct`
```csharp
public void Deconstruct(out int page, out float x, out float y)
```
- **Returns**: `void`
- **XML Summary**: Deconstructs this instance into its page index and x/y coordinates.
- **Is Extension Method**: No
- **Parameters**:
  - `out int page`
  - `out float x`
  - `out float y`
- **Source**: [src/DotPdfium.Core/Models/PdfPagePoint.cs:L67](/src/DotPdfium.Core/Models/PdfPagePoint.cs#L67)

#### `Equals`
```csharp
public bool Equals(PdfPagePoint other)
```
- **Returns**: `bool`
- **XML Summary**: Performs the Equals operation.
- **Is Extension Method**: No
- **Parameters**:
  - `PdfPagePoint other`
- **Source**: [src/DotPdfium.Core/Models/PdfPagePoint.cs:L79](/src/DotPdfium.Core/Models/PdfPagePoint.cs#L79)

#### `Equals`
```csharp
public override bool Equals(object obj)
```
- **Returns**: `bool`
- **XML Summary**: Performs the Equals operation.
- **Is Extension Method**: No
- **Parameters**:
  - `object obj`
- **Source**: [src/DotPdfium.Core/Models/PdfPagePoint.cs:L87](/src/DotPdfium.Core/Models/PdfPagePoint.cs#L87)

#### `GetHashCode`
```csharp
public override int GetHashCode()
```
- **Returns**: `int`
- **XML Summary**: Gets the hash code.
- **Is Extension Method**: No
- **Source**: [src/DotPdfium.Core/Models/PdfPagePoint.cs:L94](/src/DotPdfium.Core/Models/PdfPagePoint.cs#L94)

#### `ToString`
```csharp
public override string ToString()
```
- **Returns**: `string`
- **XML Summary**: Performs the ToString operation.
- **Is Extension Method**: No
- **Source**: [src/DotPdfium.Core/Models/PdfPagePoint.cs:L122](/src/DotPdfium.Core/Models/PdfPagePoint.cs#L122)

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `public static readonly PdfPagePoint Empty` | `new PdfPagePoint()` | An empty, invalid page point instance with page index -1. | [`L13`](src/DotPdfium.Core/Models/PdfPagePoint.cs#L13) |

### Operators

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public static bool operator ==(PdfPagePoint left, PdfPagePoint right)` | Determines whether two instances are equal. | [`L108`](src/DotPdfium.Core/Models/PdfPagePoint.cs#L108) |
| `public static bool operator !=(PdfPagePoint left, PdfPagePoint right)` | Determines whether two instances are not equal. | [`L116`](src/DotPdfium.Core/Models/PdfPagePoint.cs#L116) |

---

# DotPdfium.Models.PdfPageRectangle

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Models
- **Type**: `struct`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Models/PdfPageRectangle.cs:L8](/src/DotPdfium.Core/Models/PdfPageRectangle.cs#L8)
- **Inheritance / Implements**: IEquatable<PdfPageRectangle>
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Represents a rectangular region located on a specific page of a PDF document in PDF user space.

## Declaration

```csharp
public readonly struct PdfPageRectangle
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfPageRectangle(int page, PdfRectangle bounds)` | Initializes a new instance of the <see cref="PdfPageRectangle"/> struct with a page index and a <see cref="PdfRectangle"/>. | [`L38`](src/DotPdfium.Core/Models/PdfPageRectangle.cs#L38) |
| `public PdfPageRectangle(int page, float left, float top, float right, float bottom)             : this(page, new PdfRectangle(left, top, right, bottom))` | Initializes a new instance of the <see cref="PdfPageRectangle"/> struct with a page index and edge coordinates. | [`L52`](src/DotPdfium.Core/Models/PdfPageRectangle.cs#L52) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public int Page` | Gets the zero-based page index. Returns -1 for an empty or invalid rectangle. | [`L21`](src/DotPdfium.Core/Models/PdfPageRectangle.cs#L21) |
| `public PdfRectangle Bounds` | Gets the rectangle bounds in PDF user space. | [`L26`](src/DotPdfium.Core/Models/PdfPageRectangle.cs#L26) |
| `public bool IsValid` | Gets a value indicating whether this rectangle represents a valid region on a page. | [`L31`](src/DotPdfium.Core/Models/PdfPageRectangle.cs#L31) |

### Methods

#### `FromLTRB`
```csharp
public static PdfPageRectangle FromLTRB(int page, float left, float top, float right, float bottom)
```
- **Returns**: `PdfPageRectangle`
- **XML Summary**: Creates a <see cref="PdfPageRectangle"/> from page index and left, top, right, bottom coordinates.
- **Is Extension Method**: No
- **Parameters**:
  - `int page`
  - `float left`
  - `float top`
  - `float right`
  - `float bottom`
- **Source**: [src/DotPdfium.Core/Models/PdfPageRectangle.cs:L60](/src/DotPdfium.Core/Models/PdfPageRectangle.cs#L60)

#### `FromXYWH`
```csharp
public static PdfPageRectangle FromXYWH(int page, float x, float y, float width, float height)
```
- **Returns**: `PdfPageRectangle`
- **XML Summary**: Creates a <see cref="PdfPageRectangle"/> from page index, location (x, y) and size (width, height).
- **Is Extension Method**: No
- **Parameters**:
  - `int page`
  - `float x`
  - `float y`
  - `float width`
  - `float height`
- **Source**: [src/DotPdfium.Core/Models/PdfPageRectangle.cs:L66](/src/DotPdfium.Core/Models/PdfPageRectangle.cs#L66)

#### `Deconstruct`
```csharp
public void Deconstruct(out int page, out PdfRectangle bounds)
```
- **Returns**: `void`
- **XML Summary**: Deconstructs this instance into its page index and bounds.
- **Is Extension Method**: No
- **Parameters**:
  - `out int page`
  - `out PdfRectangle bounds`
- **Source**: [src/DotPdfium.Core/Models/PdfPageRectangle.cs:L72](/src/DotPdfium.Core/Models/PdfPageRectangle.cs#L72)

#### `Deconstruct`
```csharp
public void Deconstruct(out int page, out float left, out float top, out float right, out float bottom)
```
- **Returns**: `void`
- **XML Summary**: Deconstructs this instance into its page index and four edges.
- **Is Extension Method**: No
- **Parameters**:
  - `out int page`
  - `out float left`
  - `out float top`
  - `out float right`
  - `out float bottom`
- **Source**: [src/DotPdfium.Core/Models/PdfPageRectangle.cs:L81](/src/DotPdfium.Core/Models/PdfPageRectangle.cs#L81)

#### `Equals`
```csharp
public bool Equals(PdfPageRectangle other)
```
- **Returns**: `bool`
- **XML Summary**: Performs the Equals operation.
- **Is Extension Method**: No
- **Parameters**:
  - `PdfPageRectangle other`
- **Source**: [src/DotPdfium.Core/Models/PdfPageRectangle.cs:L95](/src/DotPdfium.Core/Models/PdfPageRectangle.cs#L95)

#### `Equals`
```csharp
public override bool Equals(object obj)
```
- **Returns**: `bool`
- **XML Summary**: Performs the Equals operation.
- **Is Extension Method**: No
- **Parameters**:
  - `object obj`
- **Source**: [src/DotPdfium.Core/Models/PdfPageRectangle.cs:L103](/src/DotPdfium.Core/Models/PdfPageRectangle.cs#L103)

#### `GetHashCode`
```csharp
public override int GetHashCode()
```
- **Returns**: `int`
- **XML Summary**: Gets the hash code.
- **Is Extension Method**: No
- **Source**: [src/DotPdfium.Core/Models/PdfPageRectangle.cs:L110](/src/DotPdfium.Core/Models/PdfPageRectangle.cs#L110)

#### `ToString`
```csharp
public override string ToString()
```
- **Returns**: `string`
- **XML Summary**: Performs the ToString operation.
- **Is Extension Method**: No
- **Source**: [src/DotPdfium.Core/Models/PdfPageRectangle.cs:L138](/src/DotPdfium.Core/Models/PdfPageRectangle.cs#L138)

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `public static readonly PdfPageRectangle Empty` | `new PdfPageRectangle()` | An empty, invalid page rectangle instance with page index -1. | [`L13`](src/DotPdfium.Core/Models/PdfPageRectangle.cs#L13) |

### Operators

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public static bool operator ==(PdfPageRectangle left, PdfPageRectangle right)` | Determines whether two instances are equal. | [`L124`](src/DotPdfium.Core/Models/PdfPageRectangle.cs#L124) |
| `public static bool operator !=(PdfPageRectangle left, PdfPageRectangle right)` | Determines whether two instances are not equal. | [`L132`](src/DotPdfium.Core/Models/PdfPageRectangle.cs#L132) |

---

# DotPdfium.Models.PdfPageTransform

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Models
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Models/PdfPageTransform.cs:L9](/src/DotPdfium.Core/Models/PdfPageTransform.cs#L9)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Provides coordinate conversions between unrotated logical PDF coordinates,
page-rotation coordinates, and device pixels.

## Declaration

```csharp
public static class PdfPageTransform
```

### Methods

#### `NormalizeRotation`
```csharp
public static PdfPoint NormalizeRotation(PdfPoint point, PdfRotation rotation, PdfRectangle mediaBox)
```
- **Returns**: `PdfPoint`
- **XML Summary**: Normalizes a point in page-rotation space to an unrotated logical PDF point.
- **Is Extension Method**: No
- **Parameters**:
  - `PdfPoint point`
  - `PdfRotation rotation`
  - `PdfRectangle mediaBox`
- **Source**: [src/DotPdfium.Core/Models/PdfPageTransform.cs:L14](/src/DotPdfium.Core/Models/PdfPageTransform.cs#L14)

#### `NormalizeRotation`
```csharp
public static PdfRectangle NormalizeRotation(PdfRectangle bounds, PdfRotation rotation, PdfRectangle mediaBox)
```
- **Returns**: `PdfRectangle`
- **XML Summary**: Normalizes bounding coordinates in page-rotation space to unrotated logical PDF bounds.
- **Is Extension Method**: No
- **Parameters**:
  - `PdfRectangle bounds`
  - `PdfRotation rotation`
  - `PdfRectangle mediaBox`
- **Source**: [src/DotPdfium.Core/Models/PdfPageTransform.cs:L40](/src/DotPdfium.Core/Models/PdfPageTransform.cs#L40)

#### `DenormalizeRotation`
```csharp
public static PdfPoint DenormalizeRotation(PdfPoint point, PdfRotation rotation, PdfRectangle mediaBox)
```
- **Returns**: `PdfPoint`
- **XML Summary**: Converts an unrotated logical PDF point back to page-rotation space.
- **Is Extension Method**: No
- **Parameters**:
  - `PdfPoint point`
  - `PdfRotation rotation`
  - `PdfRectangle mediaBox`
- **Source**: [src/DotPdfium.Core/Models/PdfPageTransform.cs:L58](/src/DotPdfium.Core/Models/PdfPageTransform.cs#L58)

#### `DenormalizeRotation`
```csharp
public static PdfRectangle DenormalizeRotation(PdfRectangle bounds, PdfRotation rotation, PdfRectangle mediaBox)
```
- **Returns**: `PdfRectangle`
- **XML Summary**: Converts unrotated logical PDF bounds back to page-rotation space.
- **Is Extension Method**: No
- **Parameters**:
  - `PdfRectangle bounds`
  - `PdfRotation rotation`
  - `PdfRectangle mediaBox`
- **Source**: [src/DotPdfium.Core/Models/PdfPageTransform.cs:L84](/src/DotPdfium.Core/Models/PdfPageTransform.cs#L84)

#### `PageToDevice`
```csharp
public static PdfPoint PageToDevice(
            int startX,
            int startY,
            int sizeX,
            int sizeY,
            PdfRotation rotation,
            float pageX,
            float pageY,
            float pageWidth,
            float pageHeight)
```
- **Returns**: `PdfPoint`
- **XML Summary**: Converts a PDF page coordinate to a device pixel coordinate without requiring a native handle.
- **Is Extension Method**: No
- **Parameters**:
  - `int startX`
  - `int startY`
  - `int sizeX`
  - `int sizeY`
  - `PdfRotation rotation`
  - `float pageX`
  - `float pageY`
  - `float pageWidth`
  - `float pageHeight`
- **Source**: [src/DotPdfium.Core/Models/PdfPageTransform.cs:L102](/src/DotPdfium.Core/Models/PdfPageTransform.cs#L102)

#### `DeviceToPage`
```csharp
public static PdfPoint DeviceToPage(
            int startX,
            int startY,
            int sizeX,
            int sizeY,
            PdfRotation rotation,
            int deviceX,
            int deviceY,
            float pageWidth,
            float pageHeight)
```
- **Returns**: `PdfPoint`
- **XML Summary**: Converts a device pixel coordinate to a PDF page coordinate without requiring a native handle.
- **Is Extension Method**: No
- **Parameters**:
  - `int startX`
  - `int startY`
  - `int sizeX`
  - `int sizeY`
  - `PdfRotation rotation`
  - `int deviceX`
  - `int deviceY`
  - `float pageWidth`
  - `float pageHeight`
- **Source**: [src/DotPdfium.Core/Models/PdfPageTransform.cs:L145](/src/DotPdfium.Core/Models/PdfPageTransform.cs#L145)

---

# DotPdfium.Models.PdfPixelFormat

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Models
- **Type**: `enum`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Models/PdfPixelFormat.cs:L6](/src/DotPdfium.Core/Models/PdfPixelFormat.cs#L6)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Specifies the pixel format of a rendered bitmap or buffer.

## Declaration

```csharp
public  enum PdfPixelFormat
```

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `Unknown = 0` | `0` | Unknown or unsupported format. | [`L9`](src/DotPdfium.Core/Models/PdfPixelFormat.cs#L9) |
| `Gray = 1` | `1` | Grayscale bitmap, 1 byte per pixel. | [`L12`](src/DotPdfium.Core/Models/PdfPixelFormat.cs#L12) |
| `Bgr = 2` | `2` | 3 bytes per pixel in BGR order. | [`L15`](src/DotPdfium.Core/Models/PdfPixelFormat.cs#L15) |
| `Bgrx = 3` | `3` | 4 bytes per pixel in BGRx order (unused alpha byte). | [`L18`](src/DotPdfium.Core/Models/PdfPixelFormat.cs#L18) |
| `Bgra = 4` | `4` | 4 bytes per pixel in BGRA order (with alpha channel). | [`L21`](src/DotPdfium.Core/Models/PdfPixelFormat.cs#L21) |

---

# DotPdfium.Models.PdfPoint

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Models
- **Type**: `struct`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Models/PdfPoint.cs:L8](/src/DotPdfium.Core/Models/PdfPoint.cs#L8)
- **Inheritance / Implements**: IEquatable<PdfPoint>
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Represents an x- and y-coordinate pair in two-dimensional space.

## Declaration

```csharp
public readonly struct PdfPoint
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfPoint(float x, float y)` | Initializes a new instance of the <see cref="PdfPoint"/> class. | [`L34`](src/DotPdfium.Core/Models/PdfPoint.cs#L34) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public float X` | Gets or sets the value of X. | [`L18`](src/DotPdfium.Core/Models/PdfPoint.cs#L18) |
| `public float Y` | Gets or sets the value of Y. | [`L22`](src/DotPdfium.Core/Models/PdfPoint.cs#L22) |
| `public bool IsEmpty` | Gets or sets the value of IsEmpty. | [`L27`](src/DotPdfium.Core/Models/PdfPoint.cs#L27) |

### Methods

#### `Deconstruct`
```csharp
public void Deconstruct(out float x, out float y)
```
- **Returns**: `void`
- **XML Summary**: Performs the Deconstruct operation.
- **Is Extension Method**: No
- **Parameters**:
  - `out float x`
  - `out float y`
- **Source**: [src/DotPdfium.Core/Models/PdfPoint.cs:L45](/src/DotPdfium.Core/Models/PdfPoint.cs#L45)

#### `Equals`
```csharp
public bool Equals(PdfPoint other)
```
- **Returns**: `bool`
- **XML Summary**: Performs the Equals operation.
- **Is Extension Method**: No
- **Parameters**:
  - `PdfPoint other`
- **Source**: [src/DotPdfium.Core/Models/PdfPoint.cs:L56](/src/DotPdfium.Core/Models/PdfPoint.cs#L56)

#### `Equals`
```csharp
public override bool Equals(object obj)
```
- **Returns**: `bool`
- **XML Summary**: Performs the Equals operation.
- **Is Extension Method**: No
- **Parameters**:
  - `object obj`
- **Source**: [src/DotPdfium.Core/Models/PdfPoint.cs:L63](/src/DotPdfium.Core/Models/PdfPoint.cs#L63)

#### `GetHashCode`
```csharp
public override int GetHashCode()
```
- **Returns**: `int`
- **XML Summary**: Gets the hash code.
- **Is Extension Method**: No
- **Source**: [src/DotPdfium.Core/Models/PdfPoint.cs:L69](/src/DotPdfium.Core/Models/PdfPoint.cs#L69)

#### `ToString`
```csharp
public override string ToString()
```
- **Returns**: `string`
- **XML Summary**: Performs the ToString operation.
- **Is Extension Method**: No
- **Source**: [src/DotPdfium.Core/Models/PdfPoint.cs:L96](/src/DotPdfium.Core/Models/PdfPoint.cs#L96)

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `public static readonly PdfPoint Empty` | `new PdfPoint(0f, 0f)` | Gets or sets the value of Empty. | [`L13`](src/DotPdfium.Core/Models/PdfPoint.cs#L13) |

### Operators

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public static bool operator ==(PdfPoint left, PdfPoint right)` | Determines whether two instances are equal. | [`L83`](src/DotPdfium.Core/Models/PdfPoint.cs#L83) |
| `public static bool operator !=(PdfPoint left, PdfPoint right)` | Determines whether two instances are not equal. | [`L90`](src/DotPdfium.Core/Models/PdfPoint.cs#L90) |

---

# DotPdfium.Models.PdfRectangle

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Models
- **Type**: `struct`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Models/PdfRectangle.cs:L8](/src/DotPdfium.Core/Models/PdfRectangle.cs#L8)
- **Inheritance / Implements**: IEquatable<PdfRectangle>
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Represents a set of four floating-point numbers that determine the location and size of a rectangle.

## Declaration

```csharp
public readonly struct PdfRectangle
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfRectangle(float left, float top, float right, float bottom)` | Initializes a new instance of the <see cref="PdfRectangle"/> class. | [`L62`](src/DotPdfium.Core/Models/PdfRectangle.cs#L62) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public float Left` | Gets or sets the value of Left. | [`L18`](src/DotPdfium.Core/Models/PdfRectangle.cs#L18) |
| `public float Top` | Gets or sets the value of Top. | [`L22`](src/DotPdfium.Core/Models/PdfRectangle.cs#L22) |
| `public float Right` | Gets or sets the value of Right. | [`L26`](src/DotPdfium.Core/Models/PdfRectangle.cs#L26) |
| `public float Bottom` | Gets or sets the value of Bottom. | [`L30`](src/DotPdfium.Core/Models/PdfRectangle.cs#L30) |
| `public float X` | Gets or sets the value of X. | [`L35`](src/DotPdfium.Core/Models/PdfRectangle.cs#L35) |
| `public float Y` | Gets or sets the value of Y. | [`L39`](src/DotPdfium.Core/Models/PdfRectangle.cs#L39) |
| `public float Width` | Gets or sets the value of Width. | [`L44`](src/DotPdfium.Core/Models/PdfRectangle.cs#L44) |
| `public float Height` | Gets or sets the value of Height. | [`L48`](src/DotPdfium.Core/Models/PdfRectangle.cs#L48) |
| `public bool IsEmpty` | Gets or sets the value of IsEmpty. | [`L53`](src/DotPdfium.Core/Models/PdfRectangle.cs#L53) |

### Methods

#### `FromLTRB`
```csharp
public static PdfRectangle FromLTRB(float left, float top, float right, float bottom)
```
- **Returns**: `PdfRectangle`
- **XML Summary**: Performs the FromLTRB operation.
- **Is Extension Method**: No
- **Parameters**:
  - `float left`
  - `float top`
  - `float right`
  - `float bottom`
- **Source**: [src/DotPdfium.Core/Models/PdfRectangle.cs:L78](/src/DotPdfium.Core/Models/PdfRectangle.cs#L78)

#### `FromXYWH`
```csharp
public static PdfRectangle FromXYWH(float x, float y, float width, float height)
```
- **Returns**: `PdfRectangle`
- **XML Summary**: Performs the FromXYWH operation.
- **Is Extension Method**: No
- **Parameters**:
  - `float x`
  - `float y`
  - `float width`
  - `float height`
- **Source**: [src/DotPdfium.Core/Models/PdfRectangle.cs:L89](/src/DotPdfium.Core/Models/PdfRectangle.cs#L89)

#### `Deconstruct`
```csharp
public void Deconstruct(out float left, out float top, out float right, out float bottom)
```
- **Returns**: `void`
- **XML Summary**: Performs the Deconstruct operation.
- **Is Extension Method**: No
- **Parameters**:
  - `out float left`
  - `out float top`
  - `out float right`
  - `out float bottom`
- **Source**: [src/DotPdfium.Core/Models/PdfRectangle.cs:L99](/src/DotPdfium.Core/Models/PdfRectangle.cs#L99)

#### `Contains`
```csharp
public bool Contains(float x, float y)
```
- **Returns**: `bool`
- **XML Summary**: Performs the Contains operation.
- **Is Extension Method**: No
- **Parameters**:
  - `float x`
  - `float y`
- **Source**: [src/DotPdfium.Core/Models/PdfRectangle.cs:L113](/src/DotPdfium.Core/Models/PdfRectangle.cs#L113)

#### `Contains`
```csharp
public bool Contains(PdfPoint point)
```
- **Returns**: `bool`
- **XML Summary**: Performs the Contains operation.
- **Is Extension Method**: No
- **Parameters**:
  - `PdfPoint point`
- **Source**: [src/DotPdfium.Core/Models/PdfRectangle.cs:L127](/src/DotPdfium.Core/Models/PdfRectangle.cs#L127)

#### `IntersectsWith`
```csharp
public bool IntersectsWith(PdfRectangle rect)
```
- **Returns**: `bool`
- **XML Summary**: Performs the IntersectsWith operation.
- **Is Extension Method**: No
- **Parameters**:
  - `PdfRectangle rect`
- **Source**: [src/DotPdfium.Core/Models/PdfRectangle.cs:L134](/src/DotPdfium.Core/Models/PdfRectangle.cs#L134)

#### `Equals`
```csharp
public bool Equals(PdfRectangle other)
```
- **Returns**: `bool`
- **XML Summary**: Performs the Equals operation.
- **Is Extension Method**: No
- **Parameters**:
  - `PdfRectangle other`
- **Source**: [src/DotPdfium.Core/Models/PdfRectangle.cs:L154](/src/DotPdfium.Core/Models/PdfRectangle.cs#L154)

#### `Equals`
```csharp
public override bool Equals(object obj)
```
- **Returns**: `bool`
- **XML Summary**: Performs the Equals operation.
- **Is Extension Method**: No
- **Parameters**:
  - `object obj`
- **Source**: [src/DotPdfium.Core/Models/PdfRectangle.cs:L165](/src/DotPdfium.Core/Models/PdfRectangle.cs#L165)

#### `GetHashCode`
```csharp
public override int GetHashCode()
```
- **Returns**: `int`
- **XML Summary**: Gets the hash code.
- **Is Extension Method**: No
- **Source**: [src/DotPdfium.Core/Models/PdfRectangle.cs:L171](/src/DotPdfium.Core/Models/PdfRectangle.cs#L171)

#### `ToString`
```csharp
public override string ToString()
```
- **Returns**: `string`
- **XML Summary**: Performs the ToString operation.
- **Is Extension Method**: No
- **Source**: [src/DotPdfium.Core/Models/PdfRectangle.cs:L202](/src/DotPdfium.Core/Models/PdfRectangle.cs#L202)

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `public static readonly PdfRectangle Empty` | `new PdfRectangle(0f, 0f, 0f, 0f)` | Gets or sets the value of Empty. | [`L13`](src/DotPdfium.Core/Models/PdfRectangle.cs#L13) |

### Operators

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public static bool operator ==(PdfRectangle left, PdfRectangle right)` | Determines whether two instances are equal. | [`L189`](src/DotPdfium.Core/Models/PdfRectangle.cs#L189) |
| `public static bool operator !=(PdfRectangle left, PdfRectangle right)` | Determines whether two instances are not equal. | [`L196`](src/DotPdfium.Core/Models/PdfRectangle.cs#L196) |

---

# DotPdfium.Models.PdfRenderBufferInfo

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Models
- **Type**: `struct`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Models/PdfRenderBufferInfo.cs:L6](/src/DotPdfium.Core/Models/PdfRenderBufferInfo.cs#L6)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Describes pixels written by a buffer rendering operation.

## Declaration

```csharp
public readonly struct PdfRenderBufferInfo
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfRenderBufferInfo(             int width,             int height,             int stride,             PdfPixelFormat format         )` | Initializes a new instance of the <see cref="PdfRenderBufferInfo"/> class. | [`L15`](src/DotPdfium.Core/Models/PdfRenderBufferInfo.cs#L15) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public int Width` | Gets or sets the value of Width. | [`L31`](src/DotPdfium.Core/Models/PdfRenderBufferInfo.cs#L31) |
| `public int Height` | Gets or sets the value of Height. | [`L35`](src/DotPdfium.Core/Models/PdfRenderBufferInfo.cs#L35) |
| `public int Stride` | Gets or sets the value of Stride. | [`L39`](src/DotPdfium.Core/Models/PdfRenderBufferInfo.cs#L39) |
| `public PdfPixelFormat Format` | Gets or sets the value of Format. | [`L43`](src/DotPdfium.Core/Models/PdfRenderBufferInfo.cs#L43) |
| `public int BytesWritten` | Gets or sets the value of BytesWritten. | [`L47`](src/DotPdfium.Core/Models/PdfRenderBufferInfo.cs#L47) |

---

# DotPdfium.Models.PdfRenderFlags

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Models
- **Type**: `enum`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Models/PdfRenderFlags.cs:L8](/src/DotPdfium.Core/Models/PdfRenderFlags.cs#L8)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Flags that control page rendering behaviour and output quality.
- **Attributes**: `Flags`

## Declaration

```csharp
public  enum PdfRenderFlags
```

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `None = 0x00` | `0x00` | No rendering flags. | [`L12`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L12) |
| `Annotations = 0x01` | `0x01` | Render interactive and page annotations. | [`L15`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L15) |
| `LcdText = 0x02` | `0x02` | Optimize text rendering for LCD subpixel display. | [`L18`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L18) |
| `NoNativeText = 0x04` | `0x04` | Do not use native platform text rendering. | [`L21`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L21) |
| `Grayscale = 0x08` | `0x08` | Render page in grayscale. | [`L24`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L24) |
| `ReverseByteOrder = 0x10` | `0x10` | Render in reverse byte order (useful for direct bitmap output). | [`L27`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L27) |
| `DebugInfo = 0x80` | `0x80` | Include rendering debug information. | [`L30`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L30) |
| `NoCatch = 0x100` | `0x100` | Do not catch native rendering exceptions. | [`L33`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L33) |
| `N0Catch = NoCatch` | `NoCatch` | Backward-compatible alias for NoCatch. | [`L36`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L36) |
| `LimitImageCacheSize = 0x200` | `0x200` | Limit image cache size during rendering. | [`L39`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L39) |
| `ForceHalftone = 0x400` | `0x400` | Always use halftone algorithm for image stretching. | [`L42`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L42) |
| `ForPrinting = 0x800` | `0x800` | Render output optimized for printing. | [`L45`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L45) |
| `RenderNoSmoothText = 0x1000` | `0x1000` | Disable anti-aliasing on text. | [`L48`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L48) |
| `RenderNoSmoothImage = 0x2000` | `0x2000` | Disable anti-aliasing on images. | [`L51`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L51) |
| `RenderNoSmoothPath = 0x4000` | `0x4000` | Disable anti-aliasing on vector paths. | [`L54`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L54) |
| `Thumbnail = 0x8000` | `0x8000` | Render page as a thumbnail. | [`L57`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L57) |
| `Transparent = 1 << 24` | `1 << 24` | Render with a transparent background instead of solid white. | [`L60`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L60) |
| `CorrectFromDpi = 1 << 25` | `1 << 25` | Correct width and height according to target DPI. | [`L63`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L63) |

---

# DotPdfium.Models.PdfRenderLayout

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Models
- **Type**: `struct`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Models/PdfRenderLayout.cs:L8](/src/DotPdfium.Core/Models/PdfRenderLayout.cs#L8)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Calculates layout, scaling, clipping, and dimensions for rendering a PDF page.

## Declaration

```csharp
public readonly struct PdfRenderLayout
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfRenderLayout(             int pixelWidth,             int pixelHeight,             int renderWidth,             int renderHeight,             int offsetX,             int offsetY,             PdfRotation rotation,             float scaleX,             float scaleY)` | Initializes a new instance of the <see cref="PdfRenderLayout"/> class. | [`L64`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L64) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public int PixelWidth` | Gets or sets the value of PixelWidth. | [`L18`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L18) |
| `public int PixelHeight` | Gets or sets the value of PixelHeight. | [`L22`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L22) |
| `public int RenderWidth` | Gets or sets the value of RenderWidth. | [`L26`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L26) |
| `public int RenderHeight` | Gets or sets the value of RenderHeight. | [`L30`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L30) |
| `public int OffsetX` | Gets or sets the value of OffsetX. | [`L34`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L34) |
| `public int OffsetY` | Gets or sets the value of OffsetY. | [`L38`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L38) |
| `public PdfRotation Rotation` | Gets or sets the value of Rotation. | [`L42`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L42) |
| `public float ScaleX` | Gets or sets the value of ScaleX. | [`L46`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L46) |
| `public float ScaleY` | Gets or sets the value of ScaleY. | [`L50`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L50) |

### Methods

#### `Calculate`
```csharp
public static PdfRenderLayout Calculate(float pageWidth, float pageHeight, PdfRenderOptions options)
```
- **Returns**: `PdfRenderLayout`
- **XML Summary**: Calculates the layout given page dimensions in points and render options.
- **Is Extension Method**: No
- **Parameters**:
  - `float pageWidth`
  - `float pageHeight`
  - `PdfRenderOptions options`
- **Source**: [src/DotPdfium.Core/Models/PdfRenderLayout.cs:L89](/src/DotPdfium.Core/Models/PdfRenderLayout.cs#L89)

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `public const int MaxPixelDimension` | `32767` | Gets or sets the value of MaxPixelDimension. | [`L13`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L13) |

---

# DotPdfium.Models.PdfRenderOptions

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Models
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Models/PdfRenderOptions.cs:L6](/src/DotPdfium.Core/Models/PdfRenderOptions.cs#L6)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Configuration options specifying how a PDF page should be rendered.

## Declaration

```csharp
public  class PdfRenderOptions
```

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public float DpiX` | Horizontal DPI for rendering. Defaults to 72. | [`L9`](src/DotPdfium.Core/Models/PdfRenderOptions.cs#L9) |
| `public float DpiY` | Vertical DPI for rendering. Defaults to 72. | [`L12`](src/DotPdfium.Core/Models/PdfRenderOptions.cs#L12) |
| `public int? Width` | Target output width in pixels, or null to compute from DPI and aspect ratio. | [`L15`](src/DotPdfium.Core/Models/PdfRenderOptions.cs#L15) |
| `public int? Height` | Target output height in pixels, or null to compute from DPI and aspect ratio. | [`L18`](src/DotPdfium.Core/Models/PdfRenderOptions.cs#L18) |
| `public PdfRotation Rotation` | Orientation rotation to apply when rendering. | [`L21`](src/DotPdfium.Core/Models/PdfRenderOptions.cs#L21) |
| `public PdfRenderFlags Flags` | Rendering flags controlling quality, annotations, grayscale, etc. | [`L24`](src/DotPdfium.Core/Models/PdfRenderOptions.cs#L24) |
| `public PdfColor BackgroundColor` | Background color to fill behind the rendered content. | [`L27`](src/DotPdfium.Core/Models/PdfRenderOptions.cs#L27) |
| `public PdfFitMode FitMode` | Fit mode controlling aspect ratio and scaling. | [`L30`](src/DotPdfium.Core/Models/PdfRenderOptions.cs#L30) |
| `public PdfRectangle? Clip` | Optional clip rectangle in page coordinates (or device coordinates depending on layout). | [`L33`](src/DotPdfium.Core/Models/PdfRenderOptions.cs#L33) |

### Methods

#### `Clone`
```csharp
public PdfRenderOptions Clone()
```
- **Returns**: `PdfRenderOptions`
- **XML Summary**: Creates a copy of this options instance.
- **Is Extension Method**: No
- **Source**: [src/DotPdfium.Core/Models/PdfRenderOptions.cs:L38](/src/DotPdfium.Core/Models/PdfRenderOptions.cs#L38)

---

# DotPdfium.Models.PdfRotation

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Models
- **Type**: `enum`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Models/PdfRotation.cs:L6](/src/DotPdfium.Core/Models/PdfRotation.cs#L6)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Specifies the rotation of a PDF page.

## Declaration

```csharp
public  enum PdfRotation
```

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `Rotate0 = 0` | `0` | Rotates 0 degrees (default orientation). | [`L9`](src/DotPdfium.Core/Models/PdfRotation.cs#L9) |
| `Rotate90 = 1` | `1` | Rotates 90 degrees clockwise. | [`L12`](src/DotPdfium.Core/Models/PdfRotation.cs#L12) |
| `Rotate180 = 2` | `2` | Rotates 180 degrees. | [`L15`](src/DotPdfium.Core/Models/PdfRotation.cs#L15) |
| `Rotate270 = 3` | `3` | Rotates 270 degrees clockwise. | [`L18`](src/DotPdfium.Core/Models/PdfRotation.cs#L18) |

---

# DotPdfium.Models.PdfSaveFlags

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Models
- **Type**: `enum`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Models/PdfSaveFlags.cs:L8](/src/DotPdfium.Core/Models/PdfSaveFlags.cs#L8)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Flags specifying document save options.
- **Attributes**: `Flags`

## Declaration

```csharp
public  enum PdfSaveFlags
```

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `None = 0` | `0` | Default save behavior (full rewrite). | [`L12`](src/DotPdfium.Core/Models/PdfSaveFlags.cs#L12) |
| `Incremental = 1 << 0` | `1 << 0` | Incremental update mode. | [`L15`](src/DotPdfium.Core/Models/PdfSaveFlags.cs#L15) |
| `NoIncremental = 1 << 1` | `1 << 1` | No incremental update (full rewrite). | [`L18`](src/DotPdfium.Core/Models/PdfSaveFlags.cs#L18) |
| `No_Incremental = NoIncremental` | `NoIncremental` | Compatibility alias for <see cref="NoIncremental"/>. | [`L21`](src/DotPdfium.Core/Models/PdfSaveFlags.cs#L21) |
| `RemoveSecurity = 1 << 2` | `1 << 2` | Remove security / encryption handlers upon saving. | [`L24`](src/DotPdfium.Core/Models/PdfSaveFlags.cs#L24) |
| `Remove_Security = RemoveSecurity` | `RemoveSecurity` | Compatibility alias for <see cref="RemoveSecurity"/>. | [`L27`](src/DotPdfium.Core/Models/PdfSaveFlags.cs#L27) |
| `SubsetNewFonts = 1 << 3` | `1 << 3` | Subset newly added fonts upon saving. | [`L30`](src/DotPdfium.Core/Models/PdfSaveFlags.cs#L30) |
| `Subset_New_Fonts = SubsetNewFonts` | `SubsetNewFonts` | Compatibility alias for <see cref="SubsetNewFonts"/>. | [`L33`](src/DotPdfium.Core/Models/PdfSaveFlags.cs#L33) |

---

# DotPdfium.Models.PdfSearchMatch

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Models
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Models/PdfSearchMatch.cs:L8](/src/DotPdfium.Core/Models/PdfSearchMatch.cs#L8)
- **Inheritance / Implements**: IPdfSearchResult
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Represents an individual text search match occurrence.

## Declaration

```csharp
public  class PdfSearchMatch
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfSearchMatch(int pageIndex, int startIndex, int length, string text, PdfRectangle bounds)` | Initializes a new instance of the <see cref="PdfSearchMatch"/> class. | [`L36`](src/DotPdfium.Core/Models/PdfSearchMatch.cs#L36) |
| `public PdfSearchMatch(int pageIndex, PdfTextSpan textSpan, string text, PdfRectangle bounds)` | Initializes a new instance of the <see cref="PdfSearchMatch"/> class. | [`L52`](src/DotPdfium.Core/Models/PdfSearchMatch.cs#L52) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public int PageIndex` | Gets the zero-based page index where the match was found. | [`L11`](src/DotPdfium.Core/Models/PdfSearchMatch.cs#L11) |
| `public int StartIndex` | Gets the character offset where the match begins on the page. | [`L14`](src/DotPdfium.Core/Models/PdfSearchMatch.cs#L14) |
| `public int Length` | Gets the length of the matched text. | [`L17`](src/DotPdfium.Core/Models/PdfSearchMatch.cs#L17) |
| `public string Text` | Gets the matched text content. | [`L20`](src/DotPdfium.Core/Models/PdfSearchMatch.cs#L20) |
| `public PdfRectangle Bounds` | Gets the bounding box of the match in page coordinates. | [`L23`](src/DotPdfium.Core/Models/PdfSearchMatch.cs#L23) |
| `public PdfTextSpan TextSpan` | Gets the text span of the match. | [`L26`](src/DotPdfium.Core/Models/PdfSearchMatch.cs#L26) |

---

# DotPdfium.Models.PdfSearchOptions

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Models
- **Type**: `class`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Models/PdfSearchMatch.cs:L65](/src/DotPdfium.Core/Models/PdfSearchMatch.cs#L65)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Options controlling text search behavior.

## Declaration

```csharp
public  class PdfSearchOptions
```

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public bool MatchCase` | Whether search is case-sensitive. | [`L68`](src/DotPdfium.Core/Models/PdfSearchMatch.cs#L68) |
| `public bool MatchWholeWord` | Whether to match entire words only. | [`L71`](src/DotPdfium.Core/Models/PdfSearchMatch.cs#L71) |

---

# DotPdfium.Models.PdfSize

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Models
- **Type**: `struct`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Models/PdfSize.cs:L8](/src/DotPdfium.Core/Models/PdfSize.cs#L8)
- **Inheritance / Implements**: IEquatable<PdfSize>
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Represents the dimensions of a 2D element (width and height).

## Declaration

```csharp
public readonly struct PdfSize
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfSize(float width, float height)` | Initializes a new instance of the <see cref="PdfSize"/> class. | [`L34`](src/DotPdfium.Core/Models/PdfSize.cs#L34) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public float Width` | Gets or sets the value of Width. | [`L18`](src/DotPdfium.Core/Models/PdfSize.cs#L18) |
| `public float Height` | Gets or sets the value of Height. | [`L22`](src/DotPdfium.Core/Models/PdfSize.cs#L22) |
| `public bool IsEmpty` | Gets or sets the value of IsEmpty. | [`L27`](src/DotPdfium.Core/Models/PdfSize.cs#L27) |

### Methods

#### `Deconstruct`
```csharp
public void Deconstruct(out float width, out float height)
```
- **Returns**: `void`
- **XML Summary**: Performs the Deconstruct operation.
- **Is Extension Method**: No
- **Parameters**:
  - `out float width`
  - `out float height`
- **Source**: [src/DotPdfium.Core/Models/PdfSize.cs:L45](/src/DotPdfium.Core/Models/PdfSize.cs#L45)

#### `Equals`
```csharp
public bool Equals(PdfSize other)
```
- **Returns**: `bool`
- **XML Summary**: Performs the Equals operation.
- **Is Extension Method**: No
- **Parameters**:
  - `PdfSize other`
- **Source**: [src/DotPdfium.Core/Models/PdfSize.cs:L56](/src/DotPdfium.Core/Models/PdfSize.cs#L56)

#### `Equals`
```csharp
public override bool Equals(object obj)
```
- **Returns**: `bool`
- **XML Summary**: Performs the Equals operation.
- **Is Extension Method**: No
- **Parameters**:
  - `object obj`
- **Source**: [src/DotPdfium.Core/Models/PdfSize.cs:L63](/src/DotPdfium.Core/Models/PdfSize.cs#L63)

#### `GetHashCode`
```csharp
public override int GetHashCode()
```
- **Returns**: `int`
- **XML Summary**: Gets the hash code.
- **Is Extension Method**: No
- **Source**: [src/DotPdfium.Core/Models/PdfSize.cs:L69](/src/DotPdfium.Core/Models/PdfSize.cs#L69)

#### `ToString`
```csharp
public override string ToString()
```
- **Returns**: `string`
- **XML Summary**: Performs the ToString operation.
- **Is Extension Method**: No
- **Source**: [src/DotPdfium.Core/Models/PdfSize.cs:L96](/src/DotPdfium.Core/Models/PdfSize.cs#L96)

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `public static readonly PdfSize Empty` | `new PdfSize(0f, 0f)` | Gets or sets the value of Empty. | [`L13`](src/DotPdfium.Core/Models/PdfSize.cs#L13) |

### Operators

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public static bool operator ==(PdfSize left, PdfSize right)` | Determines whether two instances are equal. | [`L83`](src/DotPdfium.Core/Models/PdfSize.cs#L83) |
| `public static bool operator !=(PdfSize left, PdfSize right)` | Determines whether two instances are not equal. | [`L90`](src/DotPdfium.Core/Models/PdfSize.cs#L90) |

---

# DotPdfium.Models.PdfTextRenderingMode

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Models
- **Type**: `enum`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Models/PdfTextRenderingMode.cs:L11](/src/DotPdfium.Core/Models/PdfTextRenderingMode.cs#L11)
- **Inheritance / Implements**: None
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: PDF text rendering mode enum.

## Declaration

```csharp
public  enum PdfTextRenderingMode
```

### Fields / Enum Members

| Declaration | Value | XML Summary | Source |
| --- | --- | --- | --- |
| `Unknown = -1` | `-1` | Unknown option. | [`L16`](src/DotPdfium.Core/Models/PdfTextRenderingMode.cs#L16) |
| `Fill = 0` | `0` | Fill option. | [`L20`](src/DotPdfium.Core/Models/PdfTextRenderingMode.cs#L20) |
| `Stroke = 1` | `1` | Stroke option. | [`L24`](src/DotPdfium.Core/Models/PdfTextRenderingMode.cs#L24) |
| `FillAndStroke = 2` | `2` | FillAndStroke option. | [`L28`](src/DotPdfium.Core/Models/PdfTextRenderingMode.cs#L28) |
| `Invisible = 3` | `3` | Invisible option. | [`L32`](src/DotPdfium.Core/Models/PdfTextRenderingMode.cs#L32) |
| `FillAndClip = 4` | `4` | FillAndClip option. | [`L36`](src/DotPdfium.Core/Models/PdfTextRenderingMode.cs#L36) |
| `StrokeAndClip = 5` | `5` | StrokeAndClip option. | [`L40`](src/DotPdfium.Core/Models/PdfTextRenderingMode.cs#L40) |
| `FillStrokeAndClip = 6` | `6` | FillStrokeAndClip option. | [`L44`](src/DotPdfium.Core/Models/PdfTextRenderingMode.cs#L44) |
| `Clip = 7` | `7` | Clip option. | [`L48`](src/DotPdfium.Core/Models/PdfTextRenderingMode.cs#L48) |

---

# DotPdfium.Models.PdfTextSpan

- **Assembly**: DotPdfium.Core
- **Namespace**: DotPdfium.Models
- **Type**: `struct`
- **Visibility**: `public`
- **Source**: [src/DotPdfium.Core/Models/PdfTextSpan.cs:L8](/src/DotPdfium.Core/Models/PdfTextSpan.cs#L8)
- **Inheritance / Implements**: IEquatable<PdfTextSpan>
- **Platform**: cross-platform
- **Target Frameworks**: net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML Summary**: Represents a continuous span of text on a specific page.

## Declaration

```csharp
public readonly struct PdfTextSpan
```

### Constructors

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public PdfTextSpan(int pageIndex, int startIndex, int length)` | Initializes a new instance of the <see cref="PdfTextSpan"/> class. | [`L28`](src/DotPdfium.Core/Models/PdfTextSpan.cs#L28) |

### Properties / Indexers

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public int PageIndex` | Gets the zero-based page index. | [`L11`](src/DotPdfium.Core/Models/PdfTextSpan.cs#L11) |
| `public int StartIndex` | Gets the zero-based character start offset. | [`L14`](src/DotPdfium.Core/Models/PdfTextSpan.cs#L14) |
| `public int Offset` | Gets the zero-based character start offset (alias for StartIndex). | [`L17`](src/DotPdfium.Core/Models/PdfTextSpan.cs#L17) |
| `public int Length` | Gets the number of characters in the span. | [`L20`](src/DotPdfium.Core/Models/PdfTextSpan.cs#L20) |

### Methods

#### `Equals`
```csharp
public bool Equals(PdfTextSpan other)
```
- **Returns**: `bool`
- **XML Summary**: Performs the Equals operation.
- **Is Extension Method**: No
- **Parameters**:
  - `PdfTextSpan other`
- **Source**: [src/DotPdfium.Core/Models/PdfTextSpan.cs:L40](/src/DotPdfium.Core/Models/PdfTextSpan.cs#L40)

#### `Equals`
```csharp
public override bool Equals(object obj)
```
- **Returns**: `bool`
- **XML Summary**: Performs the Equals operation.
- **Is Extension Method**: No
- **Parameters**:
  - `object obj`
- **Source**: [src/DotPdfium.Core/Models/PdfTextSpan.cs:L50](/src/DotPdfium.Core/Models/PdfTextSpan.cs#L50)

#### `GetHashCode`
```csharp
public override int GetHashCode()
```
- **Returns**: `int`
- **XML Summary**: Gets the hash code.
- **Is Extension Method**: No
- **Source**: [src/DotPdfium.Core/Models/PdfTextSpan.cs:L59](/src/DotPdfium.Core/Models/PdfTextSpan.cs#L59)

#### `ToString`
```csharp
public override string ToString()
```
- **Returns**: `string`
- **XML Summary**: Performs the ToString operation.
- **Is Extension Method**: No
- **Source**: [src/DotPdfium.Core/Models/PdfTextSpan.cs:L89](/src/DotPdfium.Core/Models/PdfTextSpan.cs#L89)

### Operators

| Declaration | XML Summary | Source |
| --- | --- | --- |
| `public static bool operator ==(PdfTextSpan left, PdfTextSpan right)` | Determines whether two instances are equal. | [`L76`](src/DotPdfium.Core/Models/PdfTextSpan.cs#L76) |
| `public static bool operator !=(PdfTextSpan left, PdfTextSpan right)` | Determines whether two instances are not equal. | [`L83`](src/DotPdfium.Core/Models/PdfTextSpan.cs#L83) |

