# DotPdfium.Core 公共 API 声明清单

- **程序集**：`DotPdfium.Core`
- **目标框架**：`net40; net45; netstandard2.0; net5.0; net7.0; net8.0`
- **平台标识**：`cross-platform`

---

# DotPdfium.PdfDocumentFactory

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/PdfDocumentFactory.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/PdfDocumentFactory.cs#L8)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Provides access to the default PDF document factory instance.

## 声明

```csharp
public static class PdfDocumentFactory
```

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public static IPdfDocumentFactory Default` | Gets the singleton default instance of the PDF document factory. | [`L13`](src/DotPdfium.Core/PdfDocumentFactory.cs#L13) |

---

# DotPdfium.PdfiumApiLevel

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/PdfiumConfiguration.cs:L76](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/PdfiumConfiguration.cs#L76)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Declares the target PDFium C API level for ABI compatibility negotiation.

## 声明

```csharp
public  enum PdfiumApiLevel
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `Auto = 0` | `0` | Automatically probes export capabilities in the loaded PDFium binary (default). | [`L81`](src/DotPdfium.Core/PdfiumConfiguration.cs#L81) |
| `V2024 = 2024` | `2024` | Forces PDFium public20240328 compatibility ABI (e.g. void return for FPDFPage_InsertObject). | [`L86`](src/DotPdfium.Core/PdfiumConfiguration.cs#L86) |
| `V2026 = 2026` | `2026` | Forces PDFium public20260924+ compatibility ABI (e.g. FPDF_BOOL return for FPDFPage_InsertObject). | [`L91`](src/DotPdfium.Core/PdfiumConfiguration.cs#L91) |

---

# DotPdfium.PdfiumConfiguration

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/PdfiumConfiguration.cs:L15](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/PdfiumConfiguration.cs#L15)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Global configuration for the DotPdfium native library resolution and diagnostics.

## 声明

```csharp
public static class PdfiumConfiguration
```

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public static string CustomPdfiumPath` | Gets or sets an explicit path to the pdfium native library file. | [`L20`](src/DotPdfium.Core/PdfiumConfiguration.cs#L20) |
| `public static string PdfiumDirectory` | Gets or sets an explicit directory containing the pdfium native library. | [`L29`](src/DotPdfium.Core/PdfiumConfiguration.cs#L29) |
| `public static Action<string> Logs` | Gets or sets the logger callback for native resolution diagnostics. | [`L38`](src/DotPdfium.Core/PdfiumConfiguration.cs#L38) |
| `public static PdfiumApiLevel ApiLevel` | Gets or sets the target PDFium API level. Defaults to <see cref="PdfiumApiLevel.Auto"/>. | [`L47`](src/DotPdfium.Core/PdfiumConfiguration.cs#L47) |

### 事件

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public event PdfiumResolveEventHandler Resolve` | 缺少 XML 文档 | [`L56`](src/DotPdfium.Core/PdfiumConfiguration.cs#L56) |

---

# DotPdfium.PdfiumResolveEventArgs

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Native/PdfiumResolveEventHandler.cs:L9](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Native/PdfiumResolveEventHandler.cs#L9)
- **继承/实现**：EventArgs
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public  class PdfiumResolveEventArgs
```

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public string PdfiumFileName` | 缺少 XML 文档 | [`L11`](src/DotPdfium.Core/Native/PdfiumResolveEventHandler.cs#L11) |
| `public OSPlatform OSPlatform` | 缺少 XML 文档 | [`L12`](src/DotPdfium.Core/Native/PdfiumResolveEventHandler.cs#L12) |

---

# DotPdfium.PdfiumResolveEventHandler

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium
- **类型**：`delegate`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Native/PdfiumResolveEventHandler.cs:L15](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Native/PdfiumResolveEventHandler.cs#L15)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public  delegate PdfiumResolveEventHandler
```

### 方法

#### `PdfiumResolveEventHandler`
```csharp
public delegate void PdfiumResolveEventHandler(object sender, PdfiumResolveEventArgs e);
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `object sender`
  - `PdfiumResolveEventArgs e`
- **源码**：[src/DotPdfium.Core/Native/PdfiumResolveEventHandler.cs:L15](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Native/PdfiumResolveEventHandler.cs#L15)

---

# DotPdfium.PdfiumServices

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/PdfiumServices.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/PdfiumServices.cs#L8)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Service locator providing central access to DotPdfium factories and operations.

## 声明

```csharp
public static class PdfiumServices
```

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public static IPdfDocumentFactory DocumentFactory` | Gets the singleton PDF document factory. | [`L13`](src/DotPdfium.Core/PdfiumServices.cs#L13) |
| `public static IPdfDocumentOperations DocumentOperations` | Gets the singleton document operations service (merge, split, page extraction). | [`L18`](src/DotPdfium.Core/PdfiumServices.cs#L18) |

---

# DotPdfium.PdfPrintMode

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfPrintMode.cs:L12](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPrintMode.cs#L12)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Specifies the mode in which the document should be printed.
<remarks>
Printers have a hard margin. This is a (small) margin on which it is not
possible to print. PdfPrintMode specifies whether the page should be
scaled to fit into this margin, or that the margin should be cut off of
the page.
</remarks>

## 声明

```csharp
public  enum PdfPrintMode
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `ShrinkToMargin = 0` | `0` | Shrink the print area to fall within the hard printer margin. | [`L17`](src/DotPdfium.Core/Models/PdfPrintMode.cs#L17) |
| `CutMargin = 1` | `1` | Cut the hard printer margin from the output. | [`L22`](src/DotPdfium.Core/Models/PdfPrintMode.cs#L22) |

---

# DotPdfium.Abstractions.IPdfAnnotation

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Abstractions
- **类型**：`interface`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfAnnotation.cs:L9](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Abstractions/IPdfAnnotation.cs#L9)
- **继承/实现**：IDisposable
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Represents an annotation attached to a PDF page.

## 声明

```csharp
public  interface IPdfAnnotation
```

---

# DotPdfium.Abstractions.IPdfAnnotationCollection

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Abstractions
- **类型**：`interface`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfAnnotationCollection.cs:L10](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Abstractions/IPdfAnnotationCollection.cs#L10)
- **继承/实现**：IEnumerable<IPdfAnnotation>, IDisposable
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Represents the collection of annotations on a PDF page.

## 声明

```csharp
public  interface IPdfAnnotationCollection
```

---

# DotPdfium.Abstractions.IPdfAttachment

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Abstractions
- **类型**：`interface`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfAttachment.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Abstractions/IPdfAttachment.cs#L8)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Represents an embedded file attachment within a PDF document.

## 声明

```csharp
public  interface IPdfAttachment
```

---

# DotPdfium.Abstractions.IPdfAttachmentCollection

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Abstractions
- **类型**：`interface`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfAttachmentCollection.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Abstractions/IPdfAttachmentCollection.cs#L8)
- **继承/实现**：IEnumerable<IPdfAttachment>
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Represents the collection of embedded attachments in a PDF document.

## 声明

```csharp
public  interface IPdfAttachmentCollection
```

---

# DotPdfium.Abstractions.IPdfBookmark

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Abstractions
- **类型**：`interface`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfBookmark.cs:L9](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Abstractions/IPdfBookmark.cs#L9)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Represents an entry in the document bookmark hierarchy.

## 声明

```csharp
public  interface IPdfBookmark
```

---

# DotPdfium.Abstractions.IPdfBookmarkCollection

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Abstractions
- **类型**：`interface`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfBookmark.cs:L30](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Abstractions/IPdfBookmark.cs#L30)
- **继承/实现**：IEnumerable<IPdfBookmark>
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Represents a collection of document bookmarks.

## 声明

```csharp
public  interface IPdfBookmarkCollection
```

---

# DotPdfium.Abstractions.IPdfDocument

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Abstractions
- **类型**：`interface`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfDocument.cs:L10](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Abstractions/IPdfDocument.cs#L10)
- **继承/实现**：IDisposable
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Represents an opened PDF document providing access to pages, metadata, bookmarks, and save operations.

## 声明

```csharp
public  interface IPdfDocument
```

---

# DotPdfium.Abstractions.IPdfDocumentEditor

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Abstractions
- **类型**：`interface`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfDocumentEditor.cs:L10](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Abstractions/IPdfDocumentEditor.cs#L10)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Provides structural editing operations for a PDF document.

## 声明

```csharp
public  interface IPdfDocumentEditor
```

---

# DotPdfium.Abstractions.IPdfDocumentFactory

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Abstractions
- **类型**：`interface`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfDocumentFactory.cs:L10](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Abstractions/IPdfDocumentFactory.cs#L10)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Factory for creating and opening PDF documents.

## 声明

```csharp
public  interface IPdfDocumentFactory
```

---

# DotPdfium.Abstractions.IPdfDocumentOperations

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Abstractions
- **类型**：`interface`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfDocumentOperations.cs:L9](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Abstractions/IPdfDocumentOperations.cs#L9)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Provides cross-document operations including merge, split, and page extraction.

## 声明

```csharp
public  interface IPdfDocumentOperations
```

---

# DotPdfium.Abstractions.IPdfFont

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Abstractions
- **类型**：`interface`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfFont.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Abstractions/IPdfFont.cs#L8)
- **继承/实现**：IDisposable
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Represents a loaded or embedded PDF font resource.

## 声明

```csharp
public  interface IPdfFont
```

---

# DotPdfium.Abstractions.IPdfFontService

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Abstractions
- **类型**：`interface`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfFontService.cs:L9](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Abstractions/IPdfFontService.cs#L9)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Provides font discovery, loading, and embedding services for a PDF document.

## 声明

```csharp
public  interface IPdfFontService
```

---

# DotPdfium.Abstractions.IPdfForm

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Abstractions
- **类型**：`interface`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfForm.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Abstractions/IPdfForm.cs#L8)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Represents the interactive form environment of a PDF document.

## 声明

```csharp
public  interface IPdfForm
```

---

# DotPdfium.Abstractions.IPdfFormField

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Abstractions
- **类型**：`interface`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfFormField.cs:L9](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Abstractions/IPdfFormField.cs#L9)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Represents an interactive form field on a PDF page.

## 声明

```csharp
public  interface IPdfFormField
```

---

# DotPdfium.Abstractions.IPdfMetadata

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Abstractions
- **类型**：`interface`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfMetadata.cs:L9](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Abstractions/IPdfMetadata.cs#L9)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Provides read-only access to standard and custom PDF document metadata.

## 声明

```csharp
public  interface IPdfMetadata
```

---

# DotPdfium.Abstractions.IPdfPage

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Abstractions
- **类型**：`interface`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfPage.cs:L11](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Abstractions/IPdfPage.cs#L11)
- **继承/实现**：IDisposable
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Represents a single page within a PDF document.

## 声明

```csharp
public  interface IPdfPage
```

---

# DotPdfium.Abstractions.IPdfPageCollection

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Abstractions
- **类型**：`interface`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfPageCollection.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Abstractions/IPdfPageCollection.cs#L8)
- **继承/实现**：IEnumerable<IPdfPage>
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Represents a read-only collection of PDF pages that is compatible across all target frameworks (.NET 4.0+).

## 声明

```csharp
public  interface IPdfPageCollection
```

---

# DotPdfium.Abstractions.IPdfPageEditor

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Abstractions
- **类型**：`interface`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfPageEditor.cs:L10](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Abstractions/IPdfPageEditor.cs#L10)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Provides content and geometry editing operations on a specific PDF page.

## 声明

```csharp
public  interface IPdfPageEditor
```

---

# DotPdfium.Abstractions.IPdfPageLink

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Abstractions
- **类型**：`interface`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfPageLink.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Abstractions/IPdfPageLink.cs#L8)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Represents a hyperlink or destination link on a PDF page.

## 声明

```csharp
public  interface IPdfPageLink
```

---

# DotPdfium.Abstractions.IPdfPageObject

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Abstractions
- **类型**：`interface`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfPageObject.cs:L10](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Abstractions/IPdfPageObject.cs#L10)
- **继承/实现**：IDisposable
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Represents an object (text, image, path, form) on a PDF page.

## 声明

```csharp
public  interface IPdfPageObject
```

---

# DotPdfium.Abstractions.IPdfPageRenderer

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Abstractions
- **类型**：`interface`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfPageRenderer.cs:L10](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Abstractions/IPdfPageRenderer.cs#L10)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Defines high-level rendering operations for a PDF page.

## 声明

```csharp
public  interface IPdfPageRenderer
```

---

# DotPdfium.Abstractions.IPdfSearchResult

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Abstractions
- **类型**：`interface`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfSearchResult.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Abstractions/IPdfSearchResult.cs#L8)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Represents an individual match found during text search.

## 声明

```csharp
public  interface IPdfSearchResult
```

---

# DotPdfium.Abstractions.IPdfSearchService

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Abstractions
- **类型**：`interface`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfSearchService.cs:L9](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Abstractions/IPdfSearchService.cs#L9)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Provides text search operations across a PDF document or specific page.

## 声明

```csharp
public  interface IPdfSearchService
```

---

# DotPdfium.Abstractions.IPdfTextPage

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Abstractions
- **类型**：`interface`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfTextPage.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Abstractions/IPdfTextPage.cs#L8)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Provides text extraction and character boundary inspection for a PDF page.

## 声明

```csharp
public  interface IPdfTextPage
```

---

# DotPdfium.Exceptions.PdfCorruptException

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Exceptions
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Exceptions/PdfCorruptException.cs:L9](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Exceptions/PdfCorruptException.cs#L9)
- **继承/实现**：PdfException
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Exception thrown when a PDF document is corrupt or has an invalid format.
- **特性**：`Serializable`

## 声明

```csharp
public  class PdfCorruptException
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfCorruptException()             : base("The PDF document is corrupt or has an invalid format.")` | 缺少 XML 文档 | [`L12`](src/DotPdfium.Core/Exceptions/PdfCorruptException.cs#L12) |
| `public PdfCorruptException(string message)             : base(message)` | 缺少 XML 文档 | [`L17`](src/DotPdfium.Core/Exceptions/PdfCorruptException.cs#L17) |
| `public PdfCorruptException(string message, Exception innerException)             : base(message, innerException)` | 缺少 XML 文档 | [`L22`](src/DotPdfium.Core/Exceptions/PdfCorruptException.cs#L22) |
| `protected PdfCorruptException(SerializationInfo info, StreamingContext context)             : base(info, context)` | 缺少 XML 文档 | [`L28`](src/DotPdfium.Core/Exceptions/PdfCorruptException.cs#L28) |

---

# DotPdfium.Exceptions.PdfErrorCode

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Exceptions
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Exceptions/PdfErrorCode.cs:L6](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Exceptions/PdfErrorCode.cs#L6)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：PDF error status codes.

## 声明

```csharp
public  enum PdfErrorCode
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `Success = 0` | `0` | 缺少 XML 文档 | [`L9`](src/DotPdfium.Core/Exceptions/PdfErrorCode.cs#L9) |
| `Unknown = 1` | `1` | 缺少 XML 文档 | [`L12`](src/DotPdfium.Core/Exceptions/PdfErrorCode.cs#L12) |
| `FileNotFound = 2` | `2` | 缺少 XML 文档 | [`L15`](src/DotPdfium.Core/Exceptions/PdfErrorCode.cs#L15) |
| `FormatError = 3` | `3` | 缺少 XML 文档 | [`L18`](src/DotPdfium.Core/Exceptions/PdfErrorCode.cs#L18) |
| `PasswordRequired = 4` | `4` | 缺少 XML 文档 | [`L21`](src/DotPdfium.Core/Exceptions/PdfErrorCode.cs#L21) |
| `SecurityError = 5` | `5` | 缺少 XML 文档 | [`L24`](src/DotPdfium.Core/Exceptions/PdfErrorCode.cs#L24) |
| `PageNotFound = 6` | `6` | 缺少 XML 文档 | [`L27`](src/DotPdfium.Core/Exceptions/PdfErrorCode.cs#L27) |
| `XfaLoadError = 7` | `7` | 缺少 XML 文档 | [`L30`](src/DotPdfium.Core/Exceptions/PdfErrorCode.cs#L30) |
| `XfaLayoutError = 8` | `8` | 缺少 XML 文档 | [`L33`](src/DotPdfium.Core/Exceptions/PdfErrorCode.cs#L33) |

---

# DotPdfium.Exceptions.PdfException

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Exceptions
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Exceptions/PdfException.cs:L11](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Exceptions/PdfException.cs#L11)
- **继承/实现**：Exception
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Base exception class for PDF operations.

## 声明

```csharp
public  class PdfException
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfException()             : this(MapNativeError(PdfSysfontinfo.GetLastError()))` | 缺少 XML 文档 | [`L16`](src/DotPdfium.Core/Exceptions/PdfException.cs#L16) |
| `public PdfException(PdfErrorCode errorCode)             : base($"PDF error (` | 缺少 XML 文档 | [`L21`](src/DotPdfium.Core/Exceptions/PdfException.cs#L21) |
| `public PdfException(string message)             : base(message)` | 缺少 XML 文档 | [`L27`](src/DotPdfium.Core/Exceptions/PdfException.cs#L27) |
| `public PdfException(string message, PdfErrorCode errorCode)             : base(message)` | 缺少 XML 文档 | [`L33`](src/DotPdfium.Core/Exceptions/PdfException.cs#L33) |
| `public PdfException(string message, Exception innerException)             : base(message, innerException)` | 缺少 XML 文档 | [`L39`](src/DotPdfium.Core/Exceptions/PdfException.cs#L39) |
| `public PdfException(string message, PdfErrorCode errorCode, Exception innerException)             : base(message, innerException)` | 缺少 XML 文档 | [`L45`](src/DotPdfium.Core/Exceptions/PdfException.cs#L45) |
| `protected PdfException(SerializationInfo info, StreamingContext context)             : base(info, context)` | 缺少 XML 文档 | [`L57`](src/DotPdfium.Core/Exceptions/PdfException.cs#L57) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfErrorCode ErrorCode` | 缺少 XML 文档 | [`L14`](src/DotPdfium.Core/Exceptions/PdfException.cs#L14) |

---

# DotPdfium.Exceptions.PdfInvalidPasswordException

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Exceptions
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Exceptions/PdfInvalidPasswordException.cs:L9](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Exceptions/PdfInvalidPasswordException.cs#L9)
- **继承/实现**：PdfException
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Exception thrown when opening a PDF document with an incorrect password.
- **特性**：`Serializable`

## 声明

```csharp
public  class PdfInvalidPasswordException
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfInvalidPasswordException()             : base("The provided password for this PDF document is incorrect.")` | 缺少 XML 文档 | [`L12`](src/DotPdfium.Core/Exceptions/PdfInvalidPasswordException.cs#L12) |
| `public PdfInvalidPasswordException(string message)             : base(message)` | 缺少 XML 文档 | [`L17`](src/DotPdfium.Core/Exceptions/PdfInvalidPasswordException.cs#L17) |
| `public PdfInvalidPasswordException(string message, Exception innerException)             : base(message, innerException)` | 缺少 XML 文档 | [`L22`](src/DotPdfium.Core/Exceptions/PdfInvalidPasswordException.cs#L22) |
| `protected PdfInvalidPasswordException(SerializationInfo info, StreamingContext context)             : base(info, context)` | 缺少 XML 文档 | [`L28`](src/DotPdfium.Core/Exceptions/PdfInvalidPasswordException.cs#L28) |

---

# DotPdfium.Exceptions.PdfPasswordRequiredException

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Exceptions
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Exceptions/PdfPasswordRequiredException.cs:L9](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Exceptions/PdfPasswordRequiredException.cs#L9)
- **继承/实现**：PdfException
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Exception thrown when attempting to open a password-protected PDF document without supplying a password.
- **特性**：`Serializable`

## 声明

```csharp
public  class PdfPasswordRequiredException
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfPasswordRequiredException()             : base("Password is required to open this PDF document.")` | 缺少 XML 文档 | [`L12`](src/DotPdfium.Core/Exceptions/PdfPasswordRequiredException.cs#L12) |
| `public PdfPasswordRequiredException(string message)             : base(message)` | 缺少 XML 文档 | [`L17`](src/DotPdfium.Core/Exceptions/PdfPasswordRequiredException.cs#L17) |
| `public PdfPasswordRequiredException(string message, Exception innerException)             : base(message, innerException)` | 缺少 XML 文档 | [`L22`](src/DotPdfium.Core/Exceptions/PdfPasswordRequiredException.cs#L22) |
| `protected PdfPasswordRequiredException(SerializationInfo info, StreamingContext context)             : base(info, context)` | 缺少 XML 文档 | [`L28`](src/DotPdfium.Core/Exceptions/PdfPasswordRequiredException.cs#L28) |

---

# DotPdfium.Exceptions.PdfUnsupportedFeatureException

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Exceptions
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Exceptions/PdfUnsupportedFeatureException.cs:L9](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Exceptions/PdfUnsupportedFeatureException.cs#L9)
- **继承/实现**：PdfException
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Exception thrown when a PDF document requires an unsupported feature or security scheme.
- **特性**：`Serializable`

## 声明

```csharp
public  class PdfUnsupportedFeatureException
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfUnsupportedFeatureException()             : base("The PDF document contains an unsupported feature or security scheme.")` | 缺少 XML 文档 | [`L12`](src/DotPdfium.Core/Exceptions/PdfUnsupportedFeatureException.cs#L12) |
| `public PdfUnsupportedFeatureException(string message)             : base(message)` | 缺少 XML 文档 | [`L17`](src/DotPdfium.Core/Exceptions/PdfUnsupportedFeatureException.cs#L17) |
| `public PdfUnsupportedFeatureException(string message, Exception innerException)             : base(message, innerException)` | 缺少 XML 文档 | [`L22`](src/DotPdfium.Core/Exceptions/PdfUnsupportedFeatureException.cs#L22) |
| `protected PdfUnsupportedFeatureException(SerializationInfo info, StreamingContext context)             : base(info, context)` | 缺少 XML 文档 | [`L28`](src/DotPdfium.Core/Exceptions/PdfUnsupportedFeatureException.cs#L28) |

---

# DotPdfium.Extensions.CharacterSetExtension

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Extensions
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Extensions/CharacterSetExtension.cs:L7](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Extensions/CharacterSetExtension.cs#L7)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：缺少 XML 文档
- **特性**：`CLSCompliant(false)`

## 声明

```csharp
public static class CharacterSetExtension
```

### 方法

#### `CreateSubSet`
```csharp
public static byte[] CreateSubSet(this string fontPath, string sourceText)
```
- **返回值**：`byte[]`
- **XML 摘要**：create SubCharacterSet
- **是否扩展方法**：是 (扩展目标: `string`)
- **参数说明**：
  - `this string fontPath`
  - `string sourceText`
- **源码**：[src/DotPdfium.Core/Extensions/CharacterSetExtension.cs:L16](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Extensions/CharacterSetExtension.cs#L16)

#### `GetSupportedCodePoints`
```csharp
public static List<int> GetSupportedCodePoints(this string fontPath, string sourceText)
```
- **返回值**：`List<int>`
- **XML 摘要**：Get Font Character key maybe can verify if it includes
- **是否扩展方法**：是 (扩展目标: `string`)
- **参数说明**：
  - `this string fontPath`
  - `string sourceText`
- **源码**：[src/DotPdfium.Core/Extensions/CharacterSetExtension.cs:L31](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Extensions/CharacterSetExtension.cs#L31)

#### `GetCharacterInfo`
```csharp
public static List<FontCharacterInfo> GetCharacterInfo(
            this string fontPath,
            string sourceText
        )
```
- **返回值**：`List<FontCharacterInfo>`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `string`)
- **参数说明**：
  - `this string fontPath`
  - `string sourceText`
- **源码**：[src/DotPdfium.Core/Extensions/CharacterSetExtension.cs:L42](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Extensions/CharacterSetExtension.cs#L42)

---

# DotPdfium.Extensions.FontCharacterInfo

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Extensions
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L960](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L960)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：缺少 XML 文档
- **特性**：`CLSCompliant(false)`

## 声明

```csharp
public sealed class FontCharacterInfo
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public FontCharacterInfo(int codePoint, ushort glyphId)` | 缺少 XML 文档 | [`L972`](src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L972) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public int CodePoint` | 缺少 XML 文档 | [`L963`](src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L963) |
| `public ushort GlyphId` | 缺少 XML 文档 | [`L965`](src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L965) |
| `public bool IsSupported` | 缺少 XML 文档 | [`L967`](src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L967) |

---

# DotPdfium.Extensions.PdfPageExtensions

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Extensions
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Extensions/PdfPageExtensions.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Extensions/PdfPageExtensions.cs#L8)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public static class PdfPageExtensions
```

### 方法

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
- **返回值**：`PdfRectangle`
- **XML 摘要**：Calculates the device pixel clip rectangle for a given user space bounding box and render dimensions.
- **是否扩展方法**：是 (扩展目标: `IPdfPage`)
- **参数说明**：
  - `this IPdfPage page`
  - `PdfRectangle bounds`
  - `int width`
  - `int height`
  - `PdfRotation rotate`
- **源码**：[src/DotPdfium.Core/Extensions/PdfPageExtensions.cs:L13](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Extensions/PdfPageExtensions.cs#L13)

#### `Close`
```csharp
public static void Close(this IPdfDocument document)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument document`
- **源码**：[src/DotPdfium.Core/Extensions/PdfPageExtensions.cs:L44](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Extensions/PdfPageExtensions.cs#L44)

#### `GetBoundedText`
```csharp
public static string GetBoundedText(this IPdfPage page, double left, double top, double right, double bottom)
```
- **返回值**：`string`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfPage`)
- **参数说明**：
  - `this IPdfPage page`
  - `double left`
  - `double top`
  - `double right`
  - `double bottom`
- **源码**：[src/DotPdfium.Core/Extensions/PdfPageExtensions.cs:L49](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Extensions/PdfPageExtensions.cs#L49)

#### `GetBoundedText`
```csharp
public static string GetBoundedText(this IPdfPage page, float left, float top, float right, float bottom)
```
- **返回值**：`string`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfPage`)
- **参数说明**：
  - `this IPdfPage page`
  - `float left`
  - `float top`
  - `float right`
  - `float bottom`
- **源码**：[src/DotPdfium.Core/Extensions/PdfPageExtensions.cs:L55](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Extensions/PdfPageExtensions.cs#L55)

#### `GetPdfEditable`
```csharp
public static bool GetPdfEditable(this IPdfPage page)
```
- **返回值**：`bool`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfPage`)
- **参数说明**：
  - `this IPdfPage page`
- **源码**：[src/DotPdfium.Core/Extensions/PdfPageExtensions.cs:L61](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Extensions/PdfPageExtensions.cs#L61)

#### `GetCharacterIndexAtPosition`
```csharp
public static int GetCharacterIndexAtPosition(this IPdfDocument document, int pageIndex, PdfPoint location, float xTolerance = 4f, float yTolerance = 4f)
```
- **返回值**：`int`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument document`
  - `int pageIndex`
  - `PdfPoint location`
  - `float xTolerance = 4f`
  - `float yTolerance = 4f`
- **源码**：[src/DotPdfium.Core/Extensions/PdfPageExtensions.cs:L66](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Extensions/PdfPageExtensions.cs#L66)

#### `GetWordAtPosition`
```csharp
public static bool GetWordAtPosition(this IPdfDocument document, int pageIndex, PdfPoint location, float xTolerance, float yTolerance, out PdfTextSpan span)
```
- **返回值**：`bool`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument document`
  - `int pageIndex`
  - `PdfPoint location`
  - `float xTolerance`
  - `float yTolerance`
  - `out PdfTextSpan span`
- **源码**：[src/DotPdfium.Core/Extensions/PdfPageExtensions.cs:L73](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Extensions/PdfPageExtensions.cs#L73)

---

# DotPdfium.Extensions.TrueTypeFontSubsetter

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Extensions
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L14](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L14)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：A small, dependency-free TrueType subsetter for sfnt fonts whose outlines are stored in glyf/loca.
It intentionally does not support CFF/CFF2 OpenType fonts, variable-font variation deltas, shaping,
GSUB/GPOS closure, or TTC collections.
- **特性**：`CLSCompliant(false)`

## 声明

```csharp
public static class TrueTypeFontSubsetter
```

### 方法

#### `GetCharacterInfo`
```csharp
public static List<FontCharacterInfo> GetCharacterInfo(string fontPath, string sourceText)
```
- **返回值**：`List<FontCharacterInfo>`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `string fontPath`
  - `string sourceText`
- **源码**：[src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L17](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L17)

#### `GetFontCharacters`
```csharp
public static List<int> GetFontCharacters(string fontPath, string sourceText)
```
- **返回值**：`List<int>`
- **XML 摘要**：Check whether the font contains each Unicode code point in the text.
The supported character returns the original code point, and the unsupported character returns 0.
The return order is consistent with the order of Unicode code points in the input text.
The corresponding Unicode code point is returned when the font is supported; Returns 0 when not supported.
</returns>
- **是否扩展方法**：否
- **参数说明**：
  - `string fontPath`
  - `string sourceText`
- **源码**：[src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L55](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L55)

#### `GetFontCharacters`
```csharp
public static List<int> GetFontCharacters(byte[] fontBytes, string sourceText)
```
- **返回值**：`List<int>`
- **XML 摘要**：Check whether the font data contains each Unicode code point in the text.
- **是否扩展方法**：否
- **参数说明**：
  - `byte[] fontBytes`
  - `string sourceText`
- **源码**：[src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L73](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L73)

#### `CreateSubset`
```csharp
public static byte[] CreateSubset(string fontPath, string text)
```
- **返回值**：`byte[]`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `string fontPath`
  - `string text`
- **源码**：[src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L101](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L101)

#### `CreateSubset`
```csharp
public static byte[] CreateSubset(byte[] fontBytes, string text)
```
- **返回值**：`byte[]`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `byte[] fontBytes`
  - `string text`
- **源码**：[src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L110](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L110)

---

# DotPdfium.Models.PageCharacterInformation

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`struct`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PageCharacterInformation.cs:L7](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PageCharacterInformation.cs#L7)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Describes a character in a PDF page text stream, including its position and
text rendering properties.

## 声明

```csharp
public readonly struct PageCharacterInformation
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PageCharacterInformation(             int page,             int offset,             string character,             string font,             double fontSize,             int fontWeight,             PdfFontDescriptorFlags flags,             PdfRectangle bounds,             PdfPoint? origin,             PdfColor fillColor,             PdfTextRenderingMode renderMode         )` | 缺少 XML 文档 | [`L21`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L21) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public int Page` | 缺少 XML 文档 | [`L9`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L9) |
| `public int Offset` | 缺少 XML 文档 | [`L10`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L10) |
| `public double FontSize` | 缺少 XML 文档 | [`L11`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L11) |
| `public int FontWeight` | 缺少 XML 文档 | [`L12`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L12) |
| `public string Font` | 缺少 XML 文档 | [`L13`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L13) |
| `public PdfFontDescriptorFlags FontFlags` | 缺少 XML 文档 | [`L14`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L14) |
| `public string Character` | 缺少 XML 文档 | [`L15`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L15) |
| `public PdfRectangle Bounds` | 缺少 XML 文档 | [`L16`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L16) |
| `public PdfPoint? Origin` | 缺少 XML 文档 | [`L17`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L17) |
| `public PdfColor FillColor` | 缺少 XML 文档 | [`L18`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L18) |
| `public PdfTextRenderingMode RenderMode` | 缺少 XML 文档 | [`L19`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L19) |

---

# DotPdfium.Models.PageCharacterPosition

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`struct`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PageCharacterPosition.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PageCharacterPosition.cs#L8)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Describes a character in a PDF page text stream and its position in PDF user space.

## 声明

```csharp
public readonly struct PageCharacterPosition
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PageCharacterPosition(             int page,             int offset,             string character,             float left,             float top,             float right,             float bottom,             PdfPoint? origin         )` | 缺少 XML 文档 | [`L23`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L23) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public int Page` | 缺少 XML 文档 | [`L10`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L10) |
| `public int Offset` | 缺少 XML 文档 | [`L11`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L11) |
| `public string Character` | 缺少 XML 文档 | [`L12`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L12) |
| `public float Left` | 缺少 XML 文档 | [`L13`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L13) |
| `public float Top` | 缺少 XML 文档 | [`L14`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L14) |
| `public float Right` | 缺少 XML 文档 | [`L15`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L15) |
| `public float Bottom` | 缺少 XML 文档 | [`L16`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L16) |
| `public PdfPoint? Origin` | 缺少 XML 文档 | [`L17`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L17) |
| `public PdfRectangle Bounds` | 缺少 XML 文档 | [`L19`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L19) |
| `public float Width` | 缺少 XML 文档 | [`L20`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L20) |
| `public float Height` | 缺少 XML 文档 | [`L21`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L21) |

---

# DotPdfium.Models.PdfAnnotationType

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfAnnotationType.cs:L6](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfAnnotationType.cs#L6)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Specifies the subtype of a PDF annotation.

## 声明

```csharp
public  enum PdfAnnotationType
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `Unknown = 0` | `0` | 缺少 XML 文档 | [`L9`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L9) |
| `Text = 1` | `1` | 缺少 XML 文档 | [`L12`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L12) |
| `Link = 2` | `2` | 缺少 XML 文档 | [`L15`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L15) |
| `FreeText = 3` | `3` | 缺少 XML 文档 | [`L18`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L18) |
| `Line = 4` | `4` | 缺少 XML 文档 | [`L21`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L21) |
| `Square = 5` | `5` | 缺少 XML 文档 | [`L24`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L24) |
| `Circle = 6` | `6` | 缺少 XML 文档 | [`L27`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L27) |
| `Polygon = 7` | `7` | 缺少 XML 文档 | [`L30`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L30) |
| `Polyline = 8` | `8` | 缺少 XML 文档 | [`L33`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L33) |
| `Highlight = 9` | `9` | 缺少 XML 文档 | [`L36`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L36) |
| `Underline = 10` | `10` | 缺少 XML 文档 | [`L39`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L39) |
| `Squiggly = 11` | `11` | 缺少 XML 文档 | [`L42`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L42) |
| `Strikeout = 12` | `12` | 缺少 XML 文档 | [`L45`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L45) |
| `Stamp = 13` | `13` | 缺少 XML 文档 | [`L48`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L48) |
| `Caret = 14` | `14` | 缺少 XML 文档 | [`L51`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L51) |
| `Ink = 15` | `15` | 缺少 XML 文档 | [`L54`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L54) |
| `Popup = 16` | `16` | 缺少 XML 文档 | [`L57`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L57) |
| `FileAttachment = 17` | `17` | 缺少 XML 文档 | [`L60`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L60) |
| `Sound = 18` | `18` | 缺少 XML 文档 | [`L63`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L63) |
| `Movie = 19` | `19` | 缺少 XML 文档 | [`L66`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L66) |
| `Widget = 20` | `20` | 缺少 XML 文档 | [`L69`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L69) |
| `Screen = 21` | `21` | 缺少 XML 文档 | [`L72`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L72) |
| `PrinterMark = 22` | `22` | 缺少 XML 文档 | [`L75`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L75) |
| `TrapNet = 23` | `23` | 缺少 XML 文档 | [`L78`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L78) |
| `Watermark = 24` | `24` | 缺少 XML 文档 | [`L81`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L81) |
| `ThreeD = 25` | `25` | 缺少 XML 文档 | [`L84`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L84) |
| `RichMedia = 26` | `26` | 缺少 XML 文档 | [`L87`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L87) |
| `XFAWidget = 27` | `27` | 缺少 XML 文档 | [`L90`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L90) |

---

# DotPdfium.Models.PdfAnnotFlag

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfAnnotFlag.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfAnnotFlag.cs#L8)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Flags specifying characteristics and display behavior of an annotation (PDF 32000-1 Table 165).
- **特性**：`Flags`

## 声明

```csharp
public  enum PdfAnnotFlag
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `None = 0` | `0` | 缺少 XML 文档 | [`L12`](src/DotPdfium.Core/Models/PdfAnnotFlag.cs#L12) |
| `Invisible = 1 << 0` | `1 << 0` | 缺少 XML 文档 | [`L15`](src/DotPdfium.Core/Models/PdfAnnotFlag.cs#L15) |
| `Hidden = 1 << 1` | `1 << 1` | 缺少 XML 文档 | [`L18`](src/DotPdfium.Core/Models/PdfAnnotFlag.cs#L18) |
| `Print = 1 << 2` | `1 << 2` | 缺少 XML 文档 | [`L21`](src/DotPdfium.Core/Models/PdfAnnotFlag.cs#L21) |
| `NoZoom = 1 << 3` | `1 << 3` | 缺少 XML 文档 | [`L24`](src/DotPdfium.Core/Models/PdfAnnotFlag.cs#L24) |
| `NoRotate = 1 << 4` | `1 << 4` | 缺少 XML 文档 | [`L27`](src/DotPdfium.Core/Models/PdfAnnotFlag.cs#L27) |
| `NoView = 1 << 5` | `1 << 5` | 缺少 XML 文档 | [`L30`](src/DotPdfium.Core/Models/PdfAnnotFlag.cs#L30) |
| `ReadOnly = 1 << 6` | `1 << 6` | 缺少 XML 文档 | [`L33`](src/DotPdfium.Core/Models/PdfAnnotFlag.cs#L33) |
| `Locked = 1 << 7` | `1 << 7` | 缺少 XML 文档 | [`L36`](src/DotPdfium.Core/Models/PdfAnnotFlag.cs#L36) |
| `ToggleNoView = 1 << 8` | `1 << 8` | 缺少 XML 文档 | [`L39`](src/DotPdfium.Core/Models/PdfAnnotFlag.cs#L39) |

---

# DotPdfium.Models.PdfColor

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`struct`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfColor.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfColor.cs#L8)
- **继承/实现**：IEquatable<PdfColor>
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Represents an ARGB (alpha, red, green, blue) color.

## 声明

```csharp
public readonly struct PdfColor
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfColor(byte a, byte r, byte green, byte b)` | 缺少 XML 文档 | [`L15`](src/DotPdfium.Core/Models/PdfColor.cs#L15) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public byte A` | 缺少 XML 文档 | [`L10`](src/DotPdfium.Core/Models/PdfColor.cs#L10) |
| `public byte R` | 缺少 XML 文档 | [`L11`](src/DotPdfium.Core/Models/PdfColor.cs#L11) |
| `public byte G` | 缺少 XML 文档 | [`L12`](src/DotPdfium.Core/Models/PdfColor.cs#L12) |
| `public byte B` | 缺少 XML 文档 | [`L13`](src/DotPdfium.Core/Models/PdfColor.cs#L13) |

### 方法

#### `FromArgb`
```csharp
public static PdfColor FromArgb(byte a, byte r, byte g, byte b)
```
- **返回值**：`PdfColor`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `byte a`
  - `byte r`
  - `byte g`
  - `byte b`
- **源码**：[src/DotPdfium.Core/Models/PdfColor.cs:L23](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfColor.cs#L23)

#### `FromArgb`
```csharp
public static PdfColor FromArgb(byte r, byte g, byte b)
```
- **返回值**：`PdfColor`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `byte r`
  - `byte g`
  - `byte b`
- **源码**：[src/DotPdfium.Core/Models/PdfColor.cs:L25](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfColor.cs#L25)

#### `FromRgb`
```csharp
public static PdfColor FromRgb(byte r, byte g, byte b)
```
- **返回值**：`PdfColor`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `byte r`
  - `byte g`
  - `byte b`
- **源码**：[src/DotPdfium.Core/Models/PdfColor.cs:L27](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfColor.cs#L27)

#### `FromArgb`
```csharp
public static PdfColor FromArgb(int argb)
```
- **返回值**：`PdfColor`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `int argb`
- **源码**：[src/DotPdfium.Core/Models/PdfColor.cs:L29](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfColor.cs#L29)

#### `ToArgb`
```csharp
public int ToArgb()
```
- **返回值**：`int`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfColor.cs:L39](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfColor.cs#L39)

#### `ToBgra`
```csharp
public int ToBgra()
```
- **返回值**：`int`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfColor.cs:L41](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfColor.cs#L41)

#### `ToRgba`
```csharp
public int ToRgba()
```
- **返回值**：`int`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfColor.cs:L43](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfColor.cs#L43)

#### `Equals`
```csharp
public bool Equals(PdfColor other)
```
- **返回值**：`bool`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `PdfColor other`
- **源码**：[src/DotPdfium.Core/Models/PdfColor.cs:L55](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfColor.cs#L55)

#### `Equals`
```csharp
public override bool Equals(object obj)
```
- **返回值**：`bool`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `object obj`
- **源码**：[src/DotPdfium.Core/Models/PdfColor.cs:L57](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfColor.cs#L57)

#### `GetHashCode`
```csharp
public override int GetHashCode()
```
- **返回值**：`int`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfColor.cs:L59](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfColor.cs#L59)

#### `ToString`
```csharp
public override string ToString()
```
- **返回值**：`string`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfColor.cs:L64](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfColor.cs#L64)

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `public static readonly PdfColor Empty` | `new PdfColor(0, 0, 0, 0)` | 缺少 XML 文档 | [`L45`](src/DotPdfium.Core/Models/PdfColor.cs#L45) |
| `public static readonly PdfColor Transparent` | `new PdfColor(0, 0, 0, 0)` | 缺少 XML 文档 | [`L46`](src/DotPdfium.Core/Models/PdfColor.cs#L46) |
| `public static readonly PdfColor Black` | `new PdfColor(255, 0, 0, 0)` | 缺少 XML 文档 | [`L47`](src/DotPdfium.Core/Models/PdfColor.cs#L47) |
| `public static readonly PdfColor White` | `new PdfColor(255, 255, 255, 255)` | 缺少 XML 文档 | [`L48`](src/DotPdfium.Core/Models/PdfColor.cs#L48) |
| `public static readonly PdfColor Red` | `new PdfColor(255, 255, 0, 0)` | 缺少 XML 文档 | [`L49`](src/DotPdfium.Core/Models/PdfColor.cs#L49) |
| `public static readonly PdfColor Green` | `new PdfColor(255, 0, 255, 0)` | 缺少 XML 文档 | [`L50`](src/DotPdfium.Core/Models/PdfColor.cs#L50) |
| `public static readonly PdfColor Blue` | `new PdfColor(255, 0, 0, 255)` | 缺少 XML 文档 | [`L51`](src/DotPdfium.Core/Models/PdfColor.cs#L51) |
| `public static readonly PdfColor Yellow` | `new PdfColor(255, 255, 255, 0)` | 缺少 XML 文档 | [`L52`](src/DotPdfium.Core/Models/PdfColor.cs#L52) |
| `public static readonly PdfColor Gray` | `new PdfColor(255, 128, 128, 128)` | 缺少 XML 文档 | [`L53`](src/DotPdfium.Core/Models/PdfColor.cs#L53) |

### 运算符

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public static bool operator ==(PdfColor left, PdfColor right)` | 缺少 XML 文档 | [`L61`](src/DotPdfium.Core/Models/PdfColor.cs#L61) |
| `public static bool operator !=(PdfColor left, PdfColor right)` | 缺少 XML 文档 | [`L62`](src/DotPdfium.Core/Models/PdfColor.cs#L62) |

---

# DotPdfium.Models.PdfFileidType

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfFileidType.cs:L6](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfFileidType.cs#L6)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Specifies the type of file identifier from the PDF trailer.

## 声明

```csharp
public  enum PdfFileidType
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `Permanent = 0` | `0` | 缺少 XML 文档 | [`L9`](src/DotPdfium.Core/Models/PdfFileidType.cs#L9) |
| `Changing = 1` | `1` | 缺少 XML 文档 | [`L12`](src/DotPdfium.Core/Models/PdfFileidType.cs#L12) |

---

# DotPdfium.Models.PdfFitMode

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfFitMode.cs:L6](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfFitMode.cs#L6)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Specifies how rendered content fits within a target dimension or bounding box.

## 声明

```csharp
public  enum PdfFitMode
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `None = 0` | `0` | 缺少 XML 文档 | [`L9`](src/DotPdfium.Core/Models/PdfFitMode.cs#L9) |
| `FitWidth = 1` | `1` | 缺少 XML 文档 | [`L12`](src/DotPdfium.Core/Models/PdfFitMode.cs#L12) |
| `FitHeight = 2` | `2` | 缺少 XML 文档 | [`L15`](src/DotPdfium.Core/Models/PdfFitMode.cs#L15) |
| `FitAuto = 3` | `3` | 缺少 XML 文档 | [`L18`](src/DotPdfium.Core/Models/PdfFitMode.cs#L18) |
| `Stretch = 4` | `4` | 缺少 XML 文档 | [`L21`](src/DotPdfium.Core/Models/PdfFitMode.cs#L21) |

---

# DotPdfium.Models.PdfFontDescriptorFlags

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L8)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：缺少 XML 文档
- **特性**：`Flags`

## 声明

```csharp
public  enum PdfFontDescriptorFlags
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `None = 0` | `0` | 缺少 XML 文档 | [`L11`](src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L11) |
| `FixedPitch = 1 << 0` | `1 << 0` | 缺少 XML 文档 | [`L12`](src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L12) |
| `Serif = 1 << 1` | `1 << 1` | 缺少 XML 文档 | [`L13`](src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L13) |
| `Symbolic = 1 << 2` | `1 << 2` | 缺少 XML 文档 | [`L14`](src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L14) |
| `Script = 1 << 3` | `1 << 3` | 缺少 XML 文档 | [`L15`](src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L15) |
| `NonSymbolic = 1 << 5` | `1 << 5` | 缺少 XML 文档 | [`L16`](src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L16) |
| `Italic = 1 << 6` | `1 << 6` | 缺少 XML 文档 | [`L17`](src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L17) |
| `AllCaps = 1 << 16` | `1 << 16` | 缺少 XML 文档 | [`L18`](src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L18) |
| `SmallCaps = 1 << 17` | `1 << 17` | 缺少 XML 文档 | [`L19`](src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L19) |
| `ForceBold = 1 << 18` | `1 << 18` | 缺少 XML 文档 | [`L20`](src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L20) |

---

# DotPdfium.Models.PdfFontType

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfFontType.cs:L6](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfFontType.cs#L6)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Specifies the PDF font type.

## 声明

```csharp
public  enum PdfFontType
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `Type1 = 1` | `1` | 缺少 XML 文档 | [`L8`](src/DotPdfium.Core/Models/PdfFontType.cs#L8) |
| `TrueType = 2` | `2` | 缺少 XML 文档 | [`L9`](src/DotPdfium.Core/Models/PdfFontType.cs#L9) |

---

# DotPdfium.Models.PdfFormFieldType

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfFormFieldType.cs:L6](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfFormFieldType.cs#L6)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Specifies the type of an interactive PDF form field.

## 声明

```csharp
public  enum PdfFormFieldType
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `Unknown = 0` | `0` | 缺少 XML 文档 | [`L9`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L9) |
| `PushButton = 1` | `1` | 缺少 XML 文档 | [`L12`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L12) |
| `CheckBox = 2` | `2` | 缺少 XML 文档 | [`L15`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L15) |
| `RadioButton = 3` | `3` | 缺少 XML 文档 | [`L18`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L18) |
| `ComboBox = 4` | `4` | 缺少 XML 文档 | [`L21`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L21) |
| `ListBox = 5` | `5` | 缺少 XML 文档 | [`L24`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L24) |
| `TextField = 6` | `6` | 缺少 XML 文档 | [`L27`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L27) |
| `Signature = 7` | `7` | 缺少 XML 文档 | [`L30`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L30) |
| `XFA = 8` | `8` | 缺少 XML 文档 | [`L33`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L33) |
| `XFACheckBox = 9` | `9` | 缺少 XML 文档 | [`L36`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L36) |
| `XFAComboBox = 10` | `10` | 缺少 XML 文档 | [`L39`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L39) |
| `XFAImageField = 11` | `11` | 缺少 XML 文档 | [`L42`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L42) |
| `XFAListBox = 12` | `12` | 缺少 XML 文档 | [`L45`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L45) |
| `XFAPushButton = 13` | `13` | 缺少 XML 文档 | [`L48`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L48) |
| `XFASignature = 14` | `14` | 缺少 XML 文档 | [`L51`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L51) |
| `XFATextField = 15` | `15` | 缺少 XML 文档 | [`L54`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L54) |

---

# DotPdfium.Models.PdfOpenOptions

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfOpenOptions.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfOpenOptions.cs#L8)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Options for opening a PDF document.

## 声明

```csharp
public  class PdfOpenOptions
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfOpenOptions()` | Initializes a new instance of the <see cref="PdfOpenOptions"/> class. | [`L24`](src/DotPdfium.Core/Models/PdfOpenOptions.cs#L24) |
| `public PdfOpenOptions(string password, bool leaveOpen = false)` | Initializes a new instance of the <see cref="PdfOpenOptions"/> class with the specified password and stream ownership. | [`L33`](src/DotPdfium.Core/Models/PdfOpenOptions.cs#L33) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public string Password` | Gets or sets the password used to open the PDF document. | [`L13`](src/DotPdfium.Core/Models/PdfOpenOptions.cs#L13) |
| `public bool LeaveOpen` | Gets or sets a value indicating whether to leave the underlying stream open
after the PDF document is disposed. Only applicable when opening from a stream. | [`L19`](src/DotPdfium.Core/Models/PdfOpenOptions.cs#L19) |

---

# DotPdfium.Models.PdfPageLink

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfPageLink.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPageLink.cs#L8)
- **继承/实现**：IPdfPageLink
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Describes a link on a PDF page.

## 声明

```csharp
public  class PdfPageLink
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfPageLink(             PdfRectangle bounds,             string uri,             int? destinationPageIndex = null,             PdfAnnotationType annotationType = PdfAnnotationType.Link,             string content = null,             string author = null)` | 缺少 XML 文档 | [`L31`](src/DotPdfium.Core/Models/PdfPageLink.cs#L31) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfRectangle Bounds` | 缺少 XML 文档 | [`L11`](src/DotPdfium.Core/Models/PdfPageLink.cs#L11) |
| `public string Uri` | 缺少 XML 文档 | [`L14`](src/DotPdfium.Core/Models/PdfPageLink.cs#L14) |
| `public int? DestinationPageIndex` | 缺少 XML 文档 | [`L17`](src/DotPdfium.Core/Models/PdfPageLink.cs#L17) |
| `public int? TargetPage` | 缺少 XML 文档 | [`L20`](src/DotPdfium.Core/Models/PdfPageLink.cs#L20) |
| `public PdfAnnotationType AnnotationType` | 缺少 XML 文档 | [`L23`](src/DotPdfium.Core/Models/PdfPageLink.cs#L23) |
| `public string Content` | 缺少 XML 文档 | [`L26`](src/DotPdfium.Core/Models/PdfPageLink.cs#L26) |
| `public string Author` | 缺少 XML 文档 | [`L29`](src/DotPdfium.Core/Models/PdfPageLink.cs#L29) |

---

# DotPdfium.Models.PdfPageObjectType

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfPageObjectType.cs:L6](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPageObjectType.cs#L6)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Specifies the type of a PDF page object.

## 声明

```csharp
public  enum PdfPageObjectType
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `Unknown = 0` | `0` | 缺少 XML 文档 | [`L8`](src/DotPdfium.Core/Models/PdfPageObjectType.cs#L8) |
| `Text = 1` | `1` | 缺少 XML 文档 | [`L9`](src/DotPdfium.Core/Models/PdfPageObjectType.cs#L9) |
| `Path = 2` | `2` | 缺少 XML 文档 | [`L10`](src/DotPdfium.Core/Models/PdfPageObjectType.cs#L10) |
| `Image = 3` | `3` | 缺少 XML 文档 | [`L11`](src/DotPdfium.Core/Models/PdfPageObjectType.cs#L11) |
| `Shading = 4` | `4` | 缺少 XML 文档 | [`L12`](src/DotPdfium.Core/Models/PdfPageObjectType.cs#L12) |
| `Form = 5` | `5` | 缺少 XML 文档 | [`L13`](src/DotPdfium.Core/Models/PdfPageObjectType.cs#L13) |

---

# DotPdfium.Models.PdfPagePoint

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`struct`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfPagePoint.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPagePoint.cs#L8)
- **继承/实现**：IEquatable<PdfPagePoint>
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Represents a point located on a specific page of a PDF document in PDF user space.

## 声明

```csharp
public readonly struct PdfPagePoint
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfPagePoint(int page, PdfPoint location)` | Initializes a new instance of the <see cref="PdfPagePoint"/> struct with a page index and a <see cref="PdfPoint"/>. | [`L38`](src/DotPdfium.Core/Models/PdfPagePoint.cs#L38) |
| `public PdfPagePoint(int page, float x, float y)             : this(page, new PdfPoint(x, y))` | Initializes a new instance of the <see cref="PdfPagePoint"/> struct with a page index and x/y coordinates. | [`L50`](src/DotPdfium.Core/Models/PdfPagePoint.cs#L50) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public int Page` | Gets the zero-based page index. Returns -1 for an empty or invalid point. | [`L21`](src/DotPdfium.Core/Models/PdfPagePoint.cs#L21) |
| `public PdfPoint Location` | Gets the coordinates in PDF user space (in points, origin typically at bottom-left). | [`L26`](src/DotPdfium.Core/Models/PdfPagePoint.cs#L26) |
| `public bool IsValid` | Gets a value indicating whether this point represents a valid location on a page. | [`L31`](src/DotPdfium.Core/Models/PdfPagePoint.cs#L31) |

### 方法

#### `Deconstruct`
```csharp
public void Deconstruct(out int page, out PdfPoint location)
```
- **返回值**：`void`
- **XML 摘要**：Deconstructs this instance into its page index and location.
- **是否扩展方法**：否
- **参数说明**：
  - `out int page`
  - `out PdfPoint location`
- **源码**：[src/DotPdfium.Core/Models/PdfPagePoint.cs:L58](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPagePoint.cs#L58)

#### `Deconstruct`
```csharp
public void Deconstruct(out int page, out float x, out float y)
```
- **返回值**：`void`
- **XML 摘要**：Deconstructs this instance into its page index and x/y coordinates.
- **是否扩展方法**：否
- **参数说明**：
  - `out int page`
  - `out float x`
  - `out float y`
- **源码**：[src/DotPdfium.Core/Models/PdfPagePoint.cs:L67](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPagePoint.cs#L67)

#### `Equals`
```csharp
public bool Equals(PdfPagePoint other)
```
- **返回值**：`bool`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `PdfPagePoint other`
- **源码**：[src/DotPdfium.Core/Models/PdfPagePoint.cs:L74](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPagePoint.cs#L74)

#### `Equals`
```csharp
public override bool Equals(object obj)
```
- **返回值**：`bool`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `object obj`
- **源码**：[src/DotPdfium.Core/Models/PdfPagePoint.cs:L77](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPagePoint.cs#L77)

#### `GetHashCode`
```csharp
public override int GetHashCode()
```
- **返回值**：`int`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfPagePoint.cs:L80](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPagePoint.cs#L80)

#### `ToString`
```csharp
public override string ToString()
```
- **返回值**：`string`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfPagePoint.cs:L92](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPagePoint.cs#L92)

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `public static readonly PdfPagePoint Empty` | `new PdfPagePoint()` | An empty, invalid page point instance with page index -1. | [`L13`](src/DotPdfium.Core/Models/PdfPagePoint.cs#L13) |

### 运算符

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public static bool operator ==(PdfPagePoint left, PdfPagePoint right)` | 缺少 XML 文档 | [`L88`](src/DotPdfium.Core/Models/PdfPagePoint.cs#L88) |
| `public static bool operator !=(PdfPagePoint left, PdfPagePoint right)` | 缺少 XML 文档 | [`L90`](src/DotPdfium.Core/Models/PdfPagePoint.cs#L90) |

---

# DotPdfium.Models.PdfPageRectangle

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`struct`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfPageRectangle.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPageRectangle.cs#L8)
- **继承/实现**：IEquatable<PdfPageRectangle>
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Represents a rectangular region located on a specific page of a PDF document in PDF user space.

## 声明

```csharp
public readonly struct PdfPageRectangle
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfPageRectangle(int page, PdfRectangle bounds)` | Initializes a new instance of the <see cref="PdfPageRectangle"/> struct with a page index and a <see cref="PdfRectangle"/>. | [`L38`](src/DotPdfium.Core/Models/PdfPageRectangle.cs#L38) |
| `public PdfPageRectangle(int page, float left, float top, float right, float bottom)             : this(page, new PdfRectangle(left, top, right, bottom))` | Initializes a new instance of the <see cref="PdfPageRectangle"/> struct with a page index and edge coordinates. | [`L52`](src/DotPdfium.Core/Models/PdfPageRectangle.cs#L52) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public int Page` | Gets the zero-based page index. Returns -1 for an empty or invalid rectangle. | [`L21`](src/DotPdfium.Core/Models/PdfPageRectangle.cs#L21) |
| `public PdfRectangle Bounds` | Gets the rectangle bounds in PDF user space. | [`L26`](src/DotPdfium.Core/Models/PdfPageRectangle.cs#L26) |
| `public bool IsValid` | Gets a value indicating whether this rectangle represents a valid region on a page. | [`L31`](src/DotPdfium.Core/Models/PdfPageRectangle.cs#L31) |

### 方法

#### `FromLTRB`
```csharp
public static PdfPageRectangle FromLTRB(int page, float left, float top, float right, float bottom)
```
- **返回值**：`PdfPageRectangle`
- **XML 摘要**：Creates a <see cref="PdfPageRectangle"/> from page index and left, top, right, bottom coordinates.
- **是否扩展方法**：否
- **参数说明**：
  - `int page`
  - `float left`
  - `float top`
  - `float right`
  - `float bottom`
- **源码**：[src/DotPdfium.Core/Models/PdfPageRectangle.cs:L60](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPageRectangle.cs#L60)

#### `FromXYWH`
```csharp
public static PdfPageRectangle FromXYWH(int page, float x, float y, float width, float height)
```
- **返回值**：`PdfPageRectangle`
- **XML 摘要**：Creates a <see cref="PdfPageRectangle"/> from page index, location (x, y) and size (width, height).
- **是否扩展方法**：否
- **参数说明**：
  - `int page`
  - `float x`
  - `float y`
  - `float width`
  - `float height`
- **源码**：[src/DotPdfium.Core/Models/PdfPageRectangle.cs:L66](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPageRectangle.cs#L66)

#### `Deconstruct`
```csharp
public void Deconstruct(out int page, out PdfRectangle bounds)
```
- **返回值**：`void`
- **XML 摘要**：Deconstructs this instance into its page index and bounds.
- **是否扩展方法**：否
- **参数说明**：
  - `out int page`
  - `out PdfRectangle bounds`
- **源码**：[src/DotPdfium.Core/Models/PdfPageRectangle.cs:L72](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPageRectangle.cs#L72)

#### `Deconstruct`
```csharp
public void Deconstruct(out int page, out float left, out float top, out float right, out float bottom)
```
- **返回值**：`void`
- **XML 摘要**：Deconstructs this instance into its page index and four edges.
- **是否扩展方法**：否
- **参数说明**：
  - `out int page`
  - `out float left`
  - `out float top`
  - `out float right`
  - `out float bottom`
- **源码**：[src/DotPdfium.Core/Models/PdfPageRectangle.cs:L81](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPageRectangle.cs#L81)

#### `Equals`
```csharp
public bool Equals(PdfPageRectangle other)
```
- **返回值**：`bool`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `PdfPageRectangle other`
- **源码**：[src/DotPdfium.Core/Models/PdfPageRectangle.cs:L90](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPageRectangle.cs#L90)

#### `Equals`
```csharp
public override bool Equals(object obj)
```
- **返回值**：`bool`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `object obj`
- **源码**：[src/DotPdfium.Core/Models/PdfPageRectangle.cs:L93](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPageRectangle.cs#L93)

#### `GetHashCode`
```csharp
public override int GetHashCode()
```
- **返回值**：`int`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfPageRectangle.cs:L96](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPageRectangle.cs#L96)

#### `ToString`
```csharp
public override string ToString()
```
- **返回值**：`string`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfPageRectangle.cs:L108](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPageRectangle.cs#L108)

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `public static readonly PdfPageRectangle Empty` | `new PdfPageRectangle()` | An empty, invalid page rectangle instance with page index -1. | [`L13`](src/DotPdfium.Core/Models/PdfPageRectangle.cs#L13) |

### 运算符

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public static bool operator ==(PdfPageRectangle left, PdfPageRectangle right)` | 缺少 XML 文档 | [`L104`](src/DotPdfium.Core/Models/PdfPageRectangle.cs#L104) |
| `public static bool operator !=(PdfPageRectangle left, PdfPageRectangle right)` | 缺少 XML 文档 | [`L106`](src/DotPdfium.Core/Models/PdfPageRectangle.cs#L106) |

---

# DotPdfium.Models.PdfPageTransform

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfPageTransform.cs:L9](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPageTransform.cs#L9)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Provides coordinate conversions between unrotated logical PDF coordinates,
page-rotation coordinates, and device pixels.

## 声明

```csharp
public static class PdfPageTransform
```

### 方法

#### `NormalizeRotation`
```csharp
public static PdfPoint NormalizeRotation(PdfPoint point, PdfRotation rotation, PdfRectangle mediaBox)
```
- **返回值**：`PdfPoint`
- **XML 摘要**：Normalizes a point in page-rotation space to an unrotated logical PDF point.
- **是否扩展方法**：否
- **参数说明**：
  - `PdfPoint point`
  - `PdfRotation rotation`
  - `PdfRectangle mediaBox`
- **源码**：[src/DotPdfium.Core/Models/PdfPageTransform.cs:L14](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPageTransform.cs#L14)

#### `NormalizeRotation`
```csharp
public static PdfRectangle NormalizeRotation(PdfRectangle bounds, PdfRotation rotation, PdfRectangle mediaBox)
```
- **返回值**：`PdfRectangle`
- **XML 摘要**：Normalizes bounding coordinates in page-rotation space to unrotated logical PDF bounds.
- **是否扩展方法**：否
- **参数说明**：
  - `PdfRectangle bounds`
  - `PdfRotation rotation`
  - `PdfRectangle mediaBox`
- **源码**：[src/DotPdfium.Core/Models/PdfPageTransform.cs:L40](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPageTransform.cs#L40)

#### `DenormalizeRotation`
```csharp
public static PdfPoint DenormalizeRotation(PdfPoint point, PdfRotation rotation, PdfRectangle mediaBox)
```
- **返回值**：`PdfPoint`
- **XML 摘要**：Converts an unrotated logical PDF point back to page-rotation space.
- **是否扩展方法**：否
- **参数说明**：
  - `PdfPoint point`
  - `PdfRotation rotation`
  - `PdfRectangle mediaBox`
- **源码**：[src/DotPdfium.Core/Models/PdfPageTransform.cs:L58](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPageTransform.cs#L58)

#### `DenormalizeRotation`
```csharp
public static PdfRectangle DenormalizeRotation(PdfRectangle bounds, PdfRotation rotation, PdfRectangle mediaBox)
```
- **返回值**：`PdfRectangle`
- **XML 摘要**：Converts unrotated logical PDF bounds back to page-rotation space.
- **是否扩展方法**：否
- **参数说明**：
  - `PdfRectangle bounds`
  - `PdfRotation rotation`
  - `PdfRectangle mediaBox`
- **源码**：[src/DotPdfium.Core/Models/PdfPageTransform.cs:L84](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPageTransform.cs#L84)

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
- **返回值**：`PdfPoint`
- **XML 摘要**：Converts a PDF page coordinate to a device pixel coordinate without requiring a native handle.
- **是否扩展方法**：否
- **参数说明**：
  - `int startX`
  - `int startY`
  - `int sizeX`
  - `int sizeY`
  - `PdfRotation rotation`
  - `float pageX`
  - `float pageY`
  - `float pageWidth`
  - `float pageHeight`
- **源码**：[src/DotPdfium.Core/Models/PdfPageTransform.cs:L102](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPageTransform.cs#L102)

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
- **返回值**：`PdfPoint`
- **XML 摘要**：Converts a device pixel coordinate to a PDF page coordinate without requiring a native handle.
- **是否扩展方法**：否
- **参数说明**：
  - `int startX`
  - `int startY`
  - `int sizeX`
  - `int sizeY`
  - `PdfRotation rotation`
  - `int deviceX`
  - `int deviceY`
  - `float pageWidth`
  - `float pageHeight`
- **源码**：[src/DotPdfium.Core/Models/PdfPageTransform.cs:L145](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPageTransform.cs#L145)

---

# DotPdfium.Models.PdfPixelFormat

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfPixelFormat.cs:L6](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPixelFormat.cs#L6)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Specifies the pixel format of a rendered bitmap or buffer.

## 声明

```csharp
public  enum PdfPixelFormat
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `Unknown = 0` | `0` | 缺少 XML 文档 | [`L9`](src/DotPdfium.Core/Models/PdfPixelFormat.cs#L9) |
| `Gray = 1` | `1` | 缺少 XML 文档 | [`L12`](src/DotPdfium.Core/Models/PdfPixelFormat.cs#L12) |
| `Bgr = 2` | `2` | 缺少 XML 文档 | [`L15`](src/DotPdfium.Core/Models/PdfPixelFormat.cs#L15) |
| `Bgrx = 3` | `3` | 缺少 XML 文档 | [`L18`](src/DotPdfium.Core/Models/PdfPixelFormat.cs#L18) |
| `Bgra = 4` | `4` | 缺少 XML 文档 | [`L21`](src/DotPdfium.Core/Models/PdfPixelFormat.cs#L21) |

---

# DotPdfium.Models.PdfPoint

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`struct`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfPoint.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPoint.cs#L8)
- **继承/实现**：IEquatable<PdfPoint>
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Represents an x- and y-coordinate pair in two-dimensional space.

## 声明

```csharp
public readonly struct PdfPoint
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfPoint(float x, float y)` | 缺少 XML 文档 | [`L17`](src/DotPdfium.Core/Models/PdfPoint.cs#L17) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public float X` | 缺少 XML 文档 | [`L12`](src/DotPdfium.Core/Models/PdfPoint.cs#L12) |
| `public float Y` | 缺少 XML 文档 | [`L13`](src/DotPdfium.Core/Models/PdfPoint.cs#L13) |
| `public bool IsEmpty` | 缺少 XML 文档 | [`L15`](src/DotPdfium.Core/Models/PdfPoint.cs#L15) |

### 方法

#### `Deconstruct`
```csharp
public void Deconstruct(out float x, out float y)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `out float x`
  - `out float y`
- **源码**：[src/DotPdfium.Core/Models/PdfPoint.cs:L23](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPoint.cs#L23)

#### `Equals`
```csharp
public bool Equals(PdfPoint other)
```
- **返回值**：`bool`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `PdfPoint other`
- **源码**：[src/DotPdfium.Core/Models/PdfPoint.cs:L29](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPoint.cs#L29)

#### `Equals`
```csharp
public override bool Equals(object obj)
```
- **返回值**：`bool`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `object obj`
- **源码**：[src/DotPdfium.Core/Models/PdfPoint.cs:L31](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPoint.cs#L31)

#### `GetHashCode`
```csharp
public override int GetHashCode()
```
- **返回值**：`int`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfPoint.cs:L33](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPoint.cs#L33)

#### `ToString`
```csharp
public override string ToString()
```
- **返回值**：`string`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfPoint.cs:L44](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfPoint.cs#L44)

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `public static readonly PdfPoint Empty` | `new PdfPoint(0f, 0f)` | 缺少 XML 文档 | [`L10`](src/DotPdfium.Core/Models/PdfPoint.cs#L10) |

### 运算符

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public static bool operator ==(PdfPoint left, PdfPoint right)` | 缺少 XML 文档 | [`L41`](src/DotPdfium.Core/Models/PdfPoint.cs#L41) |
| `public static bool operator !=(PdfPoint left, PdfPoint right)` | 缺少 XML 文档 | [`L42`](src/DotPdfium.Core/Models/PdfPoint.cs#L42) |

---

# DotPdfium.Models.PdfRectangle

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`struct`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfRectangle.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfRectangle.cs#L8)
- **继承/实现**：IEquatable<PdfRectangle>
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Represents a set of four floating-point numbers that determine the location and size of a rectangle.

## 声明

```csharp
public readonly struct PdfRectangle
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfRectangle(float left, float top, float right, float bottom)` | 缺少 XML 文档 | [`L25`](src/DotPdfium.Core/Models/PdfRectangle.cs#L25) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public float Left` | 缺少 XML 文档 | [`L12`](src/DotPdfium.Core/Models/PdfRectangle.cs#L12) |
| `public float Top` | 缺少 XML 文档 | [`L13`](src/DotPdfium.Core/Models/PdfRectangle.cs#L13) |
| `public float Right` | 缺少 XML 文档 | [`L14`](src/DotPdfium.Core/Models/PdfRectangle.cs#L14) |
| `public float Bottom` | 缺少 XML 文档 | [`L15`](src/DotPdfium.Core/Models/PdfRectangle.cs#L15) |
| `public float X` | 缺少 XML 文档 | [`L17`](src/DotPdfium.Core/Models/PdfRectangle.cs#L17) |
| `public float Y` | 缺少 XML 文档 | [`L18`](src/DotPdfium.Core/Models/PdfRectangle.cs#L18) |
| `public float Width` | 缺少 XML 文档 | [`L20`](src/DotPdfium.Core/Models/PdfRectangle.cs#L20) |
| `public float Height` | 缺少 XML 文档 | [`L21`](src/DotPdfium.Core/Models/PdfRectangle.cs#L21) |
| `public bool IsEmpty` | 缺少 XML 文档 | [`L23`](src/DotPdfium.Core/Models/PdfRectangle.cs#L23) |

### 方法

#### `FromLTRB`
```csharp
public static PdfRectangle FromLTRB(float left, float top, float right, float bottom)
```
- **返回值**：`PdfRectangle`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `float left`
  - `float top`
  - `float right`
  - `float bottom`
- **源码**：[src/DotPdfium.Core/Models/PdfRectangle.cs:L33](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfRectangle.cs#L33)

#### `FromXYWH`
```csharp
public static PdfRectangle FromXYWH(float x, float y, float width, float height)
```
- **返回值**：`PdfRectangle`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `float x`
  - `float y`
  - `float width`
  - `float height`
- **源码**：[src/DotPdfium.Core/Models/PdfRectangle.cs:L36](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfRectangle.cs#L36)

#### `Deconstruct`
```csharp
public void Deconstruct(out float left, out float top, out float right, out float bottom)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `out float left`
  - `out float top`
  - `out float right`
  - `out float bottom`
- **源码**：[src/DotPdfium.Core/Models/PdfRectangle.cs:L39](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfRectangle.cs#L39)

#### `Contains`
```csharp
public bool Contains(float x, float y)
```
- **返回值**：`bool`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `float x`
  - `float y`
- **源码**：[src/DotPdfium.Core/Models/PdfRectangle.cs:L47](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfRectangle.cs#L47)

#### `Contains`
```csharp
public bool Contains(PdfPoint point)
```
- **返回值**：`bool`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `PdfPoint point`
- **源码**：[src/DotPdfium.Core/Models/PdfRectangle.cs:L56](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfRectangle.cs#L56)

#### `IntersectsWith`
```csharp
public bool IntersectsWith(PdfRectangle rect)
```
- **返回值**：`bool`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `PdfRectangle rect`
- **源码**：[src/DotPdfium.Core/Models/PdfRectangle.cs:L58](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfRectangle.cs#L58)

#### `Equals`
```csharp
public bool Equals(PdfRectangle other)
```
- **返回值**：`bool`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `PdfRectangle other`
- **源码**：[src/DotPdfium.Core/Models/PdfRectangle.cs:L73](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfRectangle.cs#L73)

#### `Equals`
```csharp
public override bool Equals(object obj)
```
- **返回值**：`bool`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `object obj`
- **源码**：[src/DotPdfium.Core/Models/PdfRectangle.cs:L79](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfRectangle.cs#L79)

#### `GetHashCode`
```csharp
public override int GetHashCode()
```
- **返回值**：`int`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfRectangle.cs:L81](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfRectangle.cs#L81)

#### `ToString`
```csharp
public override string ToString()
```
- **返回值**：`string`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfRectangle.cs:L96](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfRectangle.cs#L96)

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `public static readonly PdfRectangle Empty` | `new PdfRectangle(0f, 0f, 0f, 0f)` | 缺少 XML 文档 | [`L10`](src/DotPdfium.Core/Models/PdfRectangle.cs#L10) |

### 运算符

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public static bool operator ==(PdfRectangle left, PdfRectangle right)` | 缺少 XML 文档 | [`L93`](src/DotPdfium.Core/Models/PdfRectangle.cs#L93) |
| `public static bool operator !=(PdfRectangle left, PdfRectangle right)` | 缺少 XML 文档 | [`L94`](src/DotPdfium.Core/Models/PdfRectangle.cs#L94) |

---

# DotPdfium.Models.PdfRenderBufferInfo

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`struct`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfRenderBufferInfo.cs:L6](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfRenderBufferInfo.cs#L6)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Describes pixels written by a buffer rendering operation.

## 声明

```csharp
public readonly struct PdfRenderBufferInfo
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfRenderBufferInfo(             int width,             int height,             int stride,             PdfPixelFormat format         )` | 缺少 XML 文档 | [`L8`](src/DotPdfium.Core/Models/PdfRenderBufferInfo.cs#L8) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public int Width` | 缺少 XML 文档 | [`L21`](src/DotPdfium.Core/Models/PdfRenderBufferInfo.cs#L21) |
| `public int Height` | 缺少 XML 文档 | [`L22`](src/DotPdfium.Core/Models/PdfRenderBufferInfo.cs#L22) |
| `public int Stride` | 缺少 XML 文档 | [`L23`](src/DotPdfium.Core/Models/PdfRenderBufferInfo.cs#L23) |
| `public PdfPixelFormat Format` | 缺少 XML 文档 | [`L24`](src/DotPdfium.Core/Models/PdfRenderBufferInfo.cs#L24) |
| `public int BytesWritten` | 缺少 XML 文档 | [`L25`](src/DotPdfium.Core/Models/PdfRenderBufferInfo.cs#L25) |

---

# DotPdfium.Models.PdfRenderFlags

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfRenderFlags.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfRenderFlags.cs#L8)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Flags that control page rendering behaviour and output quality.
- **特性**：`Flags`

## 声明

```csharp
public  enum PdfRenderFlags
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `None = 0x00` | `0x00` | 缺少 XML 文档 | [`L12`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L12) |
| `Annotations = 0x01` | `0x01` | 缺少 XML 文档 | [`L15`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L15) |
| `LcdText = 0x02` | `0x02` | 缺少 XML 文档 | [`L18`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L18) |
| `NoNativeText = 0x04` | `0x04` | 缺少 XML 文档 | [`L21`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L21) |
| `Grayscale = 0x08` | `0x08` | 缺少 XML 文档 | [`L24`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L24) |
| `ReverseByteOrder = 0x10` | `0x10` | 缺少 XML 文档 | [`L27`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L27) |
| `DebugInfo = 0x80` | `0x80` | 缺少 XML 文档 | [`L30`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L30) |
| `NoCatch = 0x100` | `0x100` | 缺少 XML 文档 | [`L33`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L33) |
| `N0Catch = NoCatch` | `NoCatch` | 缺少 XML 文档 | [`L36`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L36) |
| `LimitImageCacheSize = 0x200` | `0x200` | 缺少 XML 文档 | [`L39`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L39) |
| `ForceHalftone = 0x400` | `0x400` | 缺少 XML 文档 | [`L42`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L42) |
| `ForPrinting = 0x800` | `0x800` | 缺少 XML 文档 | [`L45`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L45) |
| `RenderNoSmoothText = 0x1000` | `0x1000` | 缺少 XML 文档 | [`L48`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L48) |
| `RenderNoSmoothImage = 0x2000` | `0x2000` | 缺少 XML 文档 | [`L51`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L51) |
| `RenderNoSmoothPath = 0x4000` | `0x4000` | 缺少 XML 文档 | [`L54`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L54) |
| `Thumbnail = 0x8000` | `0x8000` | 缺少 XML 文档 | [`L57`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L57) |
| `Transparent = 1 << 24` | `1 << 24` | 缺少 XML 文档 | [`L60`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L60) |
| `CorrectFromDpi = 1 << 25` | `1 << 25` | 缺少 XML 文档 | [`L63`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L63) |

---

# DotPdfium.Models.PdfRenderLayout

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`struct`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfRenderLayout.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfRenderLayout.cs#L8)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Calculates layout, scaling, clipping, and dimensions for rendering a PDF page.

## 声明

```csharp
public readonly struct PdfRenderLayout
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfRenderLayout(             int pixelWidth,             int pixelHeight,             int renderWidth,             int renderHeight,             int offsetX,             int offsetY,             PdfRotation rotation,             float scaleX,             float scaleY)` | 缺少 XML 文档 | [`L22`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L22) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public int PixelWidth` | 缺少 XML 文档 | [`L12`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L12) |
| `public int PixelHeight` | 缺少 XML 文档 | [`L13`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L13) |
| `public int RenderWidth` | 缺少 XML 文档 | [`L14`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L14) |
| `public int RenderHeight` | 缺少 XML 文档 | [`L15`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L15) |
| `public int OffsetX` | 缺少 XML 文档 | [`L16`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L16) |
| `public int OffsetY` | 缺少 XML 文档 | [`L17`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L17) |
| `public PdfRotation Rotation` | 缺少 XML 文档 | [`L18`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L18) |
| `public float ScaleX` | 缺少 XML 文档 | [`L19`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L19) |
| `public float ScaleY` | 缺少 XML 文档 | [`L20`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L20) |

### 方法

#### `Calculate`
```csharp
public static PdfRenderLayout Calculate(float pageWidth, float pageHeight, PdfRenderOptions options)
```
- **返回值**：`PdfRenderLayout`
- **XML 摘要**：Calculates the layout given page dimensions in points and render options.
- **是否扩展方法**：否
- **参数说明**：
  - `float pageWidth`
  - `float pageHeight`
  - `PdfRenderOptions options`
- **源码**：[src/DotPdfium.Core/Models/PdfRenderLayout.cs:L47](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfRenderLayout.cs#L47)

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `public const int MaxPixelDimension` | `32767` | 缺少 XML 文档 | [`L10`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L10) |

---

# DotPdfium.Models.PdfRenderOptions

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfRenderOptions.cs:L6](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfRenderOptions.cs#L6)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Configuration options specifying how a PDF page should be rendered.

## 声明

```csharp
public  class PdfRenderOptions
```

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public float DpiX` | 缺少 XML 文档 | [`L9`](src/DotPdfium.Core/Models/PdfRenderOptions.cs#L9) |
| `public float DpiY` | 缺少 XML 文档 | [`L12`](src/DotPdfium.Core/Models/PdfRenderOptions.cs#L12) |
| `public int? Width` | 缺少 XML 文档 | [`L15`](src/DotPdfium.Core/Models/PdfRenderOptions.cs#L15) |
| `public int? Height` | 缺少 XML 文档 | [`L18`](src/DotPdfium.Core/Models/PdfRenderOptions.cs#L18) |
| `public PdfRotation Rotation` | 缺少 XML 文档 | [`L21`](src/DotPdfium.Core/Models/PdfRenderOptions.cs#L21) |
| `public PdfRenderFlags Flags` | 缺少 XML 文档 | [`L24`](src/DotPdfium.Core/Models/PdfRenderOptions.cs#L24) |
| `public PdfColor BackgroundColor` | 缺少 XML 文档 | [`L27`](src/DotPdfium.Core/Models/PdfRenderOptions.cs#L27) |
| `public PdfFitMode FitMode` | 缺少 XML 文档 | [`L30`](src/DotPdfium.Core/Models/PdfRenderOptions.cs#L30) |
| `public PdfRectangle? Clip` | 缺少 XML 文档 | [`L33`](src/DotPdfium.Core/Models/PdfRenderOptions.cs#L33) |

### 方法

#### `Clone`
```csharp
public PdfRenderOptions Clone()
```
- **返回值**：`PdfRenderOptions`
- **XML 摘要**：Creates a copy of this options instance.
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfRenderOptions.cs:L38](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfRenderOptions.cs#L38)

---

# DotPdfium.Models.PdfRotation

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfRotation.cs:L6](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfRotation.cs#L6)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Specifies the rotation of a PDF page.

## 声明

```csharp
public  enum PdfRotation
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `Rotate0 = 0` | `0` | 缺少 XML 文档 | [`L9`](src/DotPdfium.Core/Models/PdfRotation.cs#L9) |
| `Rotate90 = 1` | `1` | 缺少 XML 文档 | [`L12`](src/DotPdfium.Core/Models/PdfRotation.cs#L12) |
| `Rotate180 = 2` | `2` | 缺少 XML 文档 | [`L15`](src/DotPdfium.Core/Models/PdfRotation.cs#L15) |
| `Rotate270 = 3` | `3` | 缺少 XML 文档 | [`L18`](src/DotPdfium.Core/Models/PdfRotation.cs#L18) |

---

# DotPdfium.Models.PdfSaveFlags

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfSaveFlags.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfSaveFlags.cs#L8)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Flags specifying document save options.
- **特性**：`Flags`

## 声明

```csharp
public  enum PdfSaveFlags
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `None = 0` | `0` | 缺少 XML 文档 | [`L12`](src/DotPdfium.Core/Models/PdfSaveFlags.cs#L12) |
| `Incremental = 1 << 0` | `1 << 0` | 缺少 XML 文档 | [`L15`](src/DotPdfium.Core/Models/PdfSaveFlags.cs#L15) |
| `NoIncremental = 1 << 1` | `1 << 1` | 缺少 XML 文档 | [`L18`](src/DotPdfium.Core/Models/PdfSaveFlags.cs#L18) |
| `No_Incremental = NoIncremental` | `NoIncremental` | 缺少 XML 文档 | [`L21`](src/DotPdfium.Core/Models/PdfSaveFlags.cs#L21) |
| `RemoveSecurity = 1 << 2` | `1 << 2` | 缺少 XML 文档 | [`L24`](src/DotPdfium.Core/Models/PdfSaveFlags.cs#L24) |
| `Remove_Security = RemoveSecurity` | `RemoveSecurity` | 缺少 XML 文档 | [`L27`](src/DotPdfium.Core/Models/PdfSaveFlags.cs#L27) |
| `SubsetNewFonts = 1 << 3` | `1 << 3` | 缺少 XML 文档 | [`L30`](src/DotPdfium.Core/Models/PdfSaveFlags.cs#L30) |
| `Subset_New_Fonts = SubsetNewFonts` | `SubsetNewFonts` | 缺少 XML 文档 | [`L33`](src/DotPdfium.Core/Models/PdfSaveFlags.cs#L33) |

---

# DotPdfium.Models.PdfSearchMatch

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfSearchMatch.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfSearchMatch.cs#L8)
- **继承/实现**：IPdfSearchResult
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Represents an individual text search match occurrence.

## 声明

```csharp
public  class PdfSearchMatch
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfSearchMatch(int pageIndex, int startIndex, int length, string text, PdfRectangle bounds)` | 缺少 XML 文档 | [`L28`](src/DotPdfium.Core/Models/PdfSearchMatch.cs#L28) |
| `public PdfSearchMatch(int pageIndex, PdfTextSpan textSpan, string text, PdfRectangle bounds)` | 缺少 XML 文档 | [`L37`](src/DotPdfium.Core/Models/PdfSearchMatch.cs#L37) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public int PageIndex` | 缺少 XML 文档 | [`L11`](src/DotPdfium.Core/Models/PdfSearchMatch.cs#L11) |
| `public int StartIndex` | 缺少 XML 文档 | [`L14`](src/DotPdfium.Core/Models/PdfSearchMatch.cs#L14) |
| `public int Length` | 缺少 XML 文档 | [`L17`](src/DotPdfium.Core/Models/PdfSearchMatch.cs#L17) |
| `public string Text` | 缺少 XML 文档 | [`L20`](src/DotPdfium.Core/Models/PdfSearchMatch.cs#L20) |
| `public PdfRectangle Bounds` | 缺少 XML 文档 | [`L23`](src/DotPdfium.Core/Models/PdfSearchMatch.cs#L23) |
| `public PdfTextSpan TextSpan` | 缺少 XML 文档 | [`L26`](src/DotPdfium.Core/Models/PdfSearchMatch.cs#L26) |

---

# DotPdfium.Models.PdfSearchOptions

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfSearchMatch.cs:L50](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfSearchMatch.cs#L50)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Options controlling text search behavior.

## 声明

```csharp
public  class PdfSearchOptions
```

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public bool MatchCase` | 缺少 XML 文档 | [`L53`](src/DotPdfium.Core/Models/PdfSearchMatch.cs#L53) |
| `public bool MatchWholeWord` | 缺少 XML 文档 | [`L56`](src/DotPdfium.Core/Models/PdfSearchMatch.cs#L56) |

---

# DotPdfium.Models.PdfSize

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`struct`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfSize.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfSize.cs#L8)
- **继承/实现**：IEquatable<PdfSize>
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Represents the dimensions of a 2D element (width and height).

## 声明

```csharp
public readonly struct PdfSize
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfSize(float width, float height)` | 缺少 XML 文档 | [`L17`](src/DotPdfium.Core/Models/PdfSize.cs#L17) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public float Width` | 缺少 XML 文档 | [`L12`](src/DotPdfium.Core/Models/PdfSize.cs#L12) |
| `public float Height` | 缺少 XML 文档 | [`L13`](src/DotPdfium.Core/Models/PdfSize.cs#L13) |
| `public bool IsEmpty` | 缺少 XML 文档 | [`L15`](src/DotPdfium.Core/Models/PdfSize.cs#L15) |

### 方法

#### `Deconstruct`
```csharp
public void Deconstruct(out float width, out float height)
```
- **返回值**：`void`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `out float width`
  - `out float height`
- **源码**：[src/DotPdfium.Core/Models/PdfSize.cs:L23](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfSize.cs#L23)

#### `Equals`
```csharp
public bool Equals(PdfSize other)
```
- **返回值**：`bool`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `PdfSize other`
- **源码**：[src/DotPdfium.Core/Models/PdfSize.cs:L29](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfSize.cs#L29)

#### `Equals`
```csharp
public override bool Equals(object obj)
```
- **返回值**：`bool`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `object obj`
- **源码**：[src/DotPdfium.Core/Models/PdfSize.cs:L31](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfSize.cs#L31)

#### `GetHashCode`
```csharp
public override int GetHashCode()
```
- **返回值**：`int`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfSize.cs:L33](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfSize.cs#L33)

#### `ToString`
```csharp
public override string ToString()
```
- **返回值**：`string`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfSize.cs:L44](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfSize.cs#L44)

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `public static readonly PdfSize Empty` | `new PdfSize(0f, 0f)` | 缺少 XML 文档 | [`L10`](src/DotPdfium.Core/Models/PdfSize.cs#L10) |

### 运算符

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public static bool operator ==(PdfSize left, PdfSize right)` | 缺少 XML 文档 | [`L41`](src/DotPdfium.Core/Models/PdfSize.cs#L41) |
| `public static bool operator !=(PdfSize left, PdfSize right)` | 缺少 XML 文档 | [`L42`](src/DotPdfium.Core/Models/PdfSize.cs#L42) |

---

# DotPdfium.Models.PdfTextRenderingMode

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfTextRenderingMode.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfTextRenderingMode.cs#L8)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：缺少 XML 文档

## 声明

```csharp
public  enum PdfTextRenderingMode
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `Unknown = -1` | `-1` | 缺少 XML 文档 | [`L10`](src/DotPdfium.Core/Models/PdfTextRenderingMode.cs#L10) |
| `Fill = 0` | `0` | 缺少 XML 文档 | [`L11`](src/DotPdfium.Core/Models/PdfTextRenderingMode.cs#L11) |
| `Stroke = 1` | `1` | 缺少 XML 文档 | [`L12`](src/DotPdfium.Core/Models/PdfTextRenderingMode.cs#L12) |
| `FillAndStroke = 2` | `2` | 缺少 XML 文档 | [`L13`](src/DotPdfium.Core/Models/PdfTextRenderingMode.cs#L13) |
| `Invisible = 3` | `3` | 缺少 XML 文档 | [`L14`](src/DotPdfium.Core/Models/PdfTextRenderingMode.cs#L14) |
| `FillAndClip = 4` | `4` | 缺少 XML 文档 | [`L15`](src/DotPdfium.Core/Models/PdfTextRenderingMode.cs#L15) |
| `StrokeAndClip = 5` | `5` | 缺少 XML 文档 | [`L16`](src/DotPdfium.Core/Models/PdfTextRenderingMode.cs#L16) |
| `FillStrokeAndClip = 6` | `6` | 缺少 XML 文档 | [`L17`](src/DotPdfium.Core/Models/PdfTextRenderingMode.cs#L17) |
| `Clip = 7` | `7` | 缺少 XML 文档 | [`L18`](src/DotPdfium.Core/Models/PdfTextRenderingMode.cs#L18) |

---

# DotPdfium.Models.PdfTextSpan

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`struct`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfTextSpan.cs:L8](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfTextSpan.cs#L8)
- **继承/实现**：IEquatable<PdfTextSpan>
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Represents a continuous span of text on a specific page.

## 声明

```csharp
public readonly struct PdfTextSpan
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfTextSpan(int pageIndex, int startIndex, int length)` | 缺少 XML 文档 | [`L22`](src/DotPdfium.Core/Models/PdfTextSpan.cs#L22) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public int PageIndex` | 缺少 XML 文档 | [`L11`](src/DotPdfium.Core/Models/PdfTextSpan.cs#L11) |
| `public int StartIndex` | 缺少 XML 文档 | [`L14`](src/DotPdfium.Core/Models/PdfTextSpan.cs#L14) |
| `public int Offset` | 缺少 XML 文档 | [`L17`](src/DotPdfium.Core/Models/PdfTextSpan.cs#L17) |
| `public int Length` | 缺少 XML 文档 | [`L20`](src/DotPdfium.Core/Models/PdfTextSpan.cs#L20) |

### 方法

#### `Equals`
```csharp
public bool Equals(PdfTextSpan other)
```
- **返回值**：`bool`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `PdfTextSpan other`
- **源码**：[src/DotPdfium.Core/Models/PdfTextSpan.cs:L29](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfTextSpan.cs#L29)

#### `Equals`
```csharp
public override bool Equals(object obj)
```
- **返回值**：`bool`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **参数说明**：
  - `object obj`
- **源码**：[src/DotPdfium.Core/Models/PdfTextSpan.cs:L34](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfTextSpan.cs#L34)

#### `GetHashCode`
```csharp
public override int GetHashCode()
```
- **返回值**：`int`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfTextSpan.cs:L39](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfTextSpan.cs#L39)

#### `ToString`
```csharp
public override string ToString()
```
- **返回值**：`string`
- **XML 摘要**：缺少 XML 文档
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfTextSpan.cs:L53](file:///D:/NaLong/一些有用的Demo/pdf/PdfiumViewer/Pdfium.Net/DotPdfium/src/DotPdfium.Core/Models/PdfTextSpan.cs#L53)

### 运算符

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public static bool operator ==(PdfTextSpan left, PdfTextSpan right)` | 缺少 XML 文档 | [`L50`](src/DotPdfium.Core/Models/PdfTextSpan.cs#L50) |
| `public static bool operator !=(PdfTextSpan left, PdfTextSpan right)` | 缺少 XML 文档 | [`L51`](src/DotPdfium.Core/Models/PdfTextSpan.cs#L51) |

