[English](./DotPdfium.Core) | 简体中文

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
- **源码**：[src/DotPdfium.Core/PdfDocumentFactory.cs:L8](/src/DotPdfium.Core/PdfDocumentFactory.cs#L8)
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
- **源码**：[src/DotPdfium.Core/PdfiumConfiguration.cs:L79](/src/DotPdfium.Core/PdfiumConfiguration.cs#L79)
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
| `Auto = 0` | `0` | Automatically probes export capabilities in the loaded PDFium binary (default). | [`L84`](src/DotPdfium.Core/PdfiumConfiguration.cs#L84) |
| `V2024 = 2024` | `2024` | Forces PDFium public20240328 compatibility ABI (e.g. void return for FPDFPage_InsertObject). | [`L89`](src/DotPdfium.Core/PdfiumConfiguration.cs#L89) |
| `V2026 = 2026` | `2026` | Forces PDFium public20260924+ compatibility ABI (e.g. FPDF_BOOL return for FPDFPage_InsertObject). | [`L94`](src/DotPdfium.Core/PdfiumConfiguration.cs#L94) |

---

# DotPdfium.PdfiumConfiguration

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/PdfiumConfiguration.cs:L15](/src/DotPdfium.Core/PdfiumConfiguration.cs#L15)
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
| `public event PdfiumResolveEventHandler Resolve` | 当 Resolve 发生时触发。 | [`L59`](src/DotPdfium.Core/PdfiumConfiguration.cs#L59) |

---

# DotPdfium.PdfiumResolveEventArgs

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Native/PdfiumResolveEventHandler.cs:L12](/src/DotPdfium.Core/Native/PdfiumResolveEventHandler.cs#L12)
- **继承/实现**：EventArgs
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：PDFium 原生动态库加载解析事件参数。

## 声明

```csharp
public  class PdfiumResolveEventArgs
```

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public string PdfiumFileName` | 获取或设置 PdfiumFileName 的值。 | [`L17`](src/DotPdfium.Core/Native/PdfiumResolveEventHandler.cs#L17) |
| `public OSPlatform OSPlatform` | 获取或设置 OSPlatform 的值。 | [`L21`](src/DotPdfium.Core/Native/PdfiumResolveEventHandler.cs#L21) |

---

# DotPdfium.PdfiumResolveEventHandler

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium
- **类型**：`delegate`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Native/PdfiumResolveEventHandler.cs:L29](/src/DotPdfium.Core/Native/PdfiumResolveEventHandler.cs#L29)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：PDFium 原生动态库加载解析事件处理委托。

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
- **XML 摘要**：PDFium 原生动态库加载解析事件处理委托。
- **是否扩展方法**：否
- **参数说明**：
  - `object sender`
  - `PdfiumResolveEventArgs e`
- **源码**：[src/DotPdfium.Core/Native/PdfiumResolveEventHandler.cs:L29](/src/DotPdfium.Core/Native/PdfiumResolveEventHandler.cs#L29)

---

# DotPdfium.PdfiumServices

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/PdfiumServices.cs:L8](/src/DotPdfium.Core/PdfiumServices.cs#L8)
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
- **源码**：[src/DotPdfium.Core/Models/PdfPrintMode.cs:L12](/src/DotPdfium.Core/Models/PdfPrintMode.cs#L12)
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
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfAnnotation.cs:L9](/src/DotPdfium.Core/Abstractions/IPdfAnnotation.cs#L9)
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
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfAnnotationCollection.cs:L10](/src/DotPdfium.Core/Abstractions/IPdfAnnotationCollection.cs#L10)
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
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfAttachment.cs:L8](/src/DotPdfium.Core/Abstractions/IPdfAttachment.cs#L8)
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
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfAttachmentCollection.cs:L8](/src/DotPdfium.Core/Abstractions/IPdfAttachmentCollection.cs#L8)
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
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfBookmark.cs:L9](/src/DotPdfium.Core/Abstractions/IPdfBookmark.cs#L9)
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
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfBookmark.cs:L30](/src/DotPdfium.Core/Abstractions/IPdfBookmark.cs#L30)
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
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfDocument.cs:L10](/src/DotPdfium.Core/Abstractions/IPdfDocument.cs#L10)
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
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfDocumentEditor.cs:L10](/src/DotPdfium.Core/Abstractions/IPdfDocumentEditor.cs#L10)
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
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfDocumentFactory.cs:L10](/src/DotPdfium.Core/Abstractions/IPdfDocumentFactory.cs#L10)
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
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfDocumentOperations.cs:L9](/src/DotPdfium.Core/Abstractions/IPdfDocumentOperations.cs#L9)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：Provides cross-document operations including merge, split, page extraction, deletion, and replacement.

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
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfFont.cs:L8](/src/DotPdfium.Core/Abstractions/IPdfFont.cs#L8)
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
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfFontService.cs:L9](/src/DotPdfium.Core/Abstractions/IPdfFontService.cs#L9)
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
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfForm.cs:L8](/src/DotPdfium.Core/Abstractions/IPdfForm.cs#L8)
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
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfFormField.cs:L9](/src/DotPdfium.Core/Abstractions/IPdfFormField.cs#L9)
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
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfMetadata.cs:L9](/src/DotPdfium.Core/Abstractions/IPdfMetadata.cs#L9)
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
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfPage.cs:L11](/src/DotPdfium.Core/Abstractions/IPdfPage.cs#L11)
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
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfPageCollection.cs:L8](/src/DotPdfium.Core/Abstractions/IPdfPageCollection.cs#L8)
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
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfPageEditor.cs:L10](/src/DotPdfium.Core/Abstractions/IPdfPageEditor.cs#L10)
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
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfPageLink.cs:L8](/src/DotPdfium.Core/Abstractions/IPdfPageLink.cs#L8)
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
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfPageObject.cs:L10](/src/DotPdfium.Core/Abstractions/IPdfPageObject.cs#L10)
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
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfPageRenderer.cs:L10](/src/DotPdfium.Core/Abstractions/IPdfPageRenderer.cs#L10)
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
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfSearchResult.cs:L8](/src/DotPdfium.Core/Abstractions/IPdfSearchResult.cs#L8)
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
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfSearchService.cs:L9](/src/DotPdfium.Core/Abstractions/IPdfSearchService.cs#L9)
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
- **源码**：[src/DotPdfium.Core/Abstractions/IPdfTextPage.cs:L8](/src/DotPdfium.Core/Abstractions/IPdfTextPage.cs#L8)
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
- **源码**：[src/DotPdfium.Core/Exceptions/PdfCorruptException.cs:L9](/src/DotPdfium.Core/Exceptions/PdfCorruptException.cs#L9)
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
| `public PdfCorruptException()             : base("The PDF document is corrupt or has an invalid format.")` | 初始化 <see cref="PdfCorruptException"/> 类的新实例。 | [`L15`](src/DotPdfium.Core/Exceptions/PdfCorruptException.cs#L15) |
| `public PdfCorruptException(string message)             : base(message)` | 初始化 <see cref="PdfCorruptException"/> 类的新实例。 | [`L24`](src/DotPdfium.Core/Exceptions/PdfCorruptException.cs#L24) |
| `public PdfCorruptException(string message, Exception innerException)             : base(message, innerException)` | 初始化 <see cref="PdfCorruptException"/> 类的新实例。 | [`L34`](src/DotPdfium.Core/Exceptions/PdfCorruptException.cs#L34) |
| `protected PdfCorruptException(SerializationInfo info, StreamingContext context)             : base(info, context)` | 初始化 <see cref="PdfCorruptException"/> 类的新实例。 | [`L45`](src/DotPdfium.Core/Exceptions/PdfCorruptException.cs#L45) |

---

# DotPdfium.Exceptions.PdfErrorCode

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Exceptions
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Exceptions/PdfErrorCode.cs:L6](/src/DotPdfium.Core/Exceptions/PdfErrorCode.cs#L6)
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

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Exceptions
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Exceptions/PdfException.cs:L11](/src/DotPdfium.Core/Exceptions/PdfException.cs#L11)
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
| `public PdfException()             : this(MapNativeError(PdfSysfontinfo.GetLastError()))` | 初始化 <see cref="PdfException"/> 类的新实例。 | [`L19`](src/DotPdfium.Core/Exceptions/PdfException.cs#L19) |
| `public PdfException(PdfErrorCode errorCode)             : base($"PDF error (` | 初始化 <see cref="PdfException"/> 类的新实例。 | [`L28`](src/DotPdfium.Core/Exceptions/PdfException.cs#L28) |
| `public PdfException(string message)             : base(message)` | 初始化 <see cref="PdfException"/> 类的新实例。 | [`L38`](src/DotPdfium.Core/Exceptions/PdfException.cs#L38) |
| `public PdfException(string message, PdfErrorCode errorCode)             : base(message)` | 初始化 <see cref="PdfException"/> 类的新实例。 | [`L49`](src/DotPdfium.Core/Exceptions/PdfException.cs#L49) |
| `public PdfException(string message, Exception innerException)             : base(message, innerException)` | 初始化 <see cref="PdfException"/> 类的新实例。 | [`L60`](src/DotPdfium.Core/Exceptions/PdfException.cs#L60) |
| `public PdfException(string message, PdfErrorCode errorCode, Exception innerException)             : base(message, innerException)` | 初始化 <see cref="PdfException"/> 类的新实例。 | [`L72`](src/DotPdfium.Core/Exceptions/PdfException.cs#L72) |
| `protected PdfException(SerializationInfo info, StreamingContext context)             : base(info, context)` | 初始化 <see cref="PdfException"/> 类的新实例。 | [`L89`](src/DotPdfium.Core/Exceptions/PdfException.cs#L89) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public PdfErrorCode ErrorCode` | Gets the associated PDF error code. | [`L14`](src/DotPdfium.Core/Exceptions/PdfException.cs#L14) |

---

# DotPdfium.Exceptions.PdfInvalidPasswordException

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Exceptions
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Exceptions/PdfInvalidPasswordException.cs:L9](/src/DotPdfium.Core/Exceptions/PdfInvalidPasswordException.cs#L9)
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
| `public PdfInvalidPasswordException()             : base("The provided password for this PDF document is incorrect.")` | 初始化 <see cref="PdfInvalidPasswordException"/> 类的新实例。 | [`L15`](src/DotPdfium.Core/Exceptions/PdfInvalidPasswordException.cs#L15) |
| `public PdfInvalidPasswordException(string message)             : base(message)` | 初始化 <see cref="PdfInvalidPasswordException"/> 类的新实例。 | [`L24`](src/DotPdfium.Core/Exceptions/PdfInvalidPasswordException.cs#L24) |
| `public PdfInvalidPasswordException(string message, Exception innerException)             : base(message, innerException)` | 初始化 <see cref="PdfInvalidPasswordException"/> 类的新实例。 | [`L34`](src/DotPdfium.Core/Exceptions/PdfInvalidPasswordException.cs#L34) |
| `protected PdfInvalidPasswordException(SerializationInfo info, StreamingContext context)             : base(info, context)` | 初始化 <see cref="PdfInvalidPasswordException"/> 类的新实例。 | [`L45`](src/DotPdfium.Core/Exceptions/PdfInvalidPasswordException.cs#L45) |

---

# DotPdfium.Exceptions.PdfPasswordRequiredException

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Exceptions
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Exceptions/PdfPasswordRequiredException.cs:L9](/src/DotPdfium.Core/Exceptions/PdfPasswordRequiredException.cs#L9)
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
| `public PdfPasswordRequiredException()             : base("Password is required to open this PDF document.")` | 初始化 <see cref="PdfPasswordRequiredException"/> 类的新实例。 | [`L15`](src/DotPdfium.Core/Exceptions/PdfPasswordRequiredException.cs#L15) |
| `public PdfPasswordRequiredException(string message)             : base(message)` | 初始化 <see cref="PdfPasswordRequiredException"/> 类的新实例。 | [`L24`](src/DotPdfium.Core/Exceptions/PdfPasswordRequiredException.cs#L24) |
| `public PdfPasswordRequiredException(string message, Exception innerException)             : base(message, innerException)` | 初始化 <see cref="PdfPasswordRequiredException"/> 类的新实例。 | [`L34`](src/DotPdfium.Core/Exceptions/PdfPasswordRequiredException.cs#L34) |
| `protected PdfPasswordRequiredException(SerializationInfo info, StreamingContext context)             : base(info, context)` | 初始化 <see cref="PdfPasswordRequiredException"/> 类的新实例。 | [`L45`](src/DotPdfium.Core/Exceptions/PdfPasswordRequiredException.cs#L45) |

---

# DotPdfium.Exceptions.PdfUnsupportedFeatureException

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Exceptions
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Exceptions/PdfUnsupportedFeatureException.cs:L9](/src/DotPdfium.Core/Exceptions/PdfUnsupportedFeatureException.cs#L9)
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
| `public PdfUnsupportedFeatureException()             : base("The PDF document contains an unsupported feature or security scheme.")` | 初始化 <see cref="PdfUnsupportedFeatureException"/> 类的新实例。 | [`L15`](src/DotPdfium.Core/Exceptions/PdfUnsupportedFeatureException.cs#L15) |
| `public PdfUnsupportedFeatureException(string message)             : base(message)` | 初始化 <see cref="PdfUnsupportedFeatureException"/> 类的新实例。 | [`L24`](src/DotPdfium.Core/Exceptions/PdfUnsupportedFeatureException.cs#L24) |
| `public PdfUnsupportedFeatureException(string message, Exception innerException)             : base(message, innerException)` | 初始化 <see cref="PdfUnsupportedFeatureException"/> 类的新实例。 | [`L34`](src/DotPdfium.Core/Exceptions/PdfUnsupportedFeatureException.cs#L34) |
| `protected PdfUnsupportedFeatureException(SerializationInfo info, StreamingContext context)             : base(info, context)` | 初始化 <see cref="PdfUnsupportedFeatureException"/> 类的新实例。 | [`L45`](src/DotPdfium.Core/Exceptions/PdfUnsupportedFeatureException.cs#L45) |

---

# DotPdfium.Extensions.CharacterSetExtension

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Extensions
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Extensions/CharacterSetExtension.cs:L10](/src/DotPdfium.Core/Extensions/CharacterSetExtension.cs#L10)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：字符集编码与文字提取扩展方法。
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
- **源码**：[src/DotPdfium.Core/Extensions/CharacterSetExtension.cs:L19](/src/DotPdfium.Core/Extensions/CharacterSetExtension.cs#L19)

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
- **源码**：[src/DotPdfium.Core/Extensions/CharacterSetExtension.cs:L34](/src/DotPdfium.Core/Extensions/CharacterSetExtension.cs#L34)

#### `GetCharacterInfo`
```csharp
public static List<FontCharacterInfo> GetCharacterInfo(
            this string fontPath,
            string sourceText
        )
```
- **返回值**：`List<FontCharacterInfo>`
- **XML 摘要**：获取字体字符详细信息。
- **是否扩展方法**：是 (扩展目标: `string`)
- **参数说明**：
  - `this string fontPath`
  - `string sourceText`
- **源码**：[src/DotPdfium.Core/Extensions/CharacterSetExtension.cs:L45](/src/DotPdfium.Core/Extensions/CharacterSetExtension.cs#L45)

---

# DotPdfium.Extensions.FontCharacterInfo

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Extensions
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L1111](/src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L1111)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：字体字符信息与轮廓度量模型。
- **特性**：`CLSCompliant(false)`

## 声明

```csharp
public sealed class FontCharacterInfo
```

### 构造函数

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public FontCharacterInfo(int codePoint, ushort glyphId)` | 初始化 <see cref="FontCharacterInfo"/> 类的新实例。 | [`L1137`](src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L1137) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public int CodePoint` | 获取或设置 CodePoint 的值。 | [`L1117`](src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L1117) |
| `public ushort GlyphId` | 获取或设置 GlyphId 的值。 | [`L1122`](src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L1122) |
| `public bool IsSupported` | 获取或设置 IsSupported 的值。 | [`L1127`](src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L1127) |

---

# DotPdfium.Extensions.PdfPageExtensions

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Extensions
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Extensions/PdfPageExtensions.cs:L11](/src/DotPdfium.Core/Extensions/PdfPageExtensions.cs#L11)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：PDF 页面渲染与对象操作扩展方法。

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
- **源码**：[src/DotPdfium.Core/Extensions/PdfPageExtensions.cs:L16](/src/DotPdfium.Core/Extensions/PdfPageExtensions.cs#L16)

#### `Close`
```csharp
public static void Close(this IPdfDocument document)
```
- **返回值**：`void`
- **XML 摘要**：执行 Close 操作。
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument document`
- **源码**：[src/DotPdfium.Core/Extensions/PdfPageExtensions.cs:L51](/src/DotPdfium.Core/Extensions/PdfPageExtensions.cs#L51)

#### `GetBoundedText`
```csharp
public static string GetBoundedText(this IPdfPage page, double left, double top, double right, double bottom)
```
- **返回值**：`string`
- **XML 摘要**：获取 BoundedText。
- **是否扩展方法**：是 (扩展目标: `IPdfPage`)
- **参数说明**：
  - `this IPdfPage page`
  - `double left`
  - `double top`
  - `double right`
  - `double bottom`
- **源码**：[src/DotPdfium.Core/Extensions/PdfPageExtensions.cs:L65](/src/DotPdfium.Core/Extensions/PdfPageExtensions.cs#L65)

#### `GetBoundedText`
```csharp
public static string GetBoundedText(this IPdfPage page, float left, float top, float right, float bottom)
```
- **返回值**：`string`
- **XML 摘要**：获取 BoundedText。
- **是否扩展方法**：是 (扩展目标: `IPdfPage`)
- **参数说明**：
  - `this IPdfPage page`
  - `float left`
  - `float top`
  - `float right`
  - `float bottom`
- **源码**：[src/DotPdfium.Core/Extensions/PdfPageExtensions.cs:L80](/src/DotPdfium.Core/Extensions/PdfPageExtensions.cs#L80)

#### `GetPdfEditable`
```csharp
public static bool GetPdfEditable(this IPdfPage page)
```
- **返回值**：`bool`
- **XML 摘要**：获取 PdfEditable。
- **是否扩展方法**：是 (扩展目标: `IPdfPage`)
- **参数说明**：
  - `this IPdfPage page`
- **源码**：[src/DotPdfium.Core/Extensions/PdfPageExtensions.cs:L91](/src/DotPdfium.Core/Extensions/PdfPageExtensions.cs#L91)

#### `GetCharacterIndexAtPosition`
```csharp
public static int GetCharacterIndexAtPosition(this IPdfDocument document, int pageIndex, PdfPoint location, float xTolerance = 4f, float yTolerance = 4f)
```
- **返回值**：`int`
- **XML 摘要**：获取 CharacterIndexAtPosition。
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument document`
  - `int pageIndex`
  - `PdfPoint location`
  - `float xTolerance = 4f`
  - `float yTolerance = 4f`
- **源码**：[src/DotPdfium.Core/Extensions/PdfPageExtensions.cs:L105](/src/DotPdfium.Core/Extensions/PdfPageExtensions.cs#L105)

#### `GetWordAtPosition`
```csharp
public static bool GetWordAtPosition(this IPdfDocument document, int pageIndex, PdfPoint location, float xTolerance, float yTolerance, out PdfTextSpan span)
```
- **返回值**：`bool`
- **XML 摘要**：获取 WordAtPosition。
- **是否扩展方法**：是 (扩展目标: `IPdfDocument`)
- **参数说明**：
  - `this IPdfDocument document`
  - `int pageIndex`
  - `PdfPoint location`
  - `float xTolerance`
  - `float yTolerance`
  - `out PdfTextSpan span`
- **源码**：[src/DotPdfium.Core/Extensions/PdfPageExtensions.cs:L122](/src/DotPdfium.Core/Extensions/PdfPageExtensions.cs#L122)

---

# DotPdfium.Extensions.TrueTypeFontSubsetter

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Extensions
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L14](/src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L14)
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
- **XML 摘要**：获取 CharacterInfo。
- **是否扩展方法**：否
- **参数说明**：
  - `string fontPath`
  - `string sourceText`
- **源码**：[src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L23](/src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L23)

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
- **源码**：[src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L61](/src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L61)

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
- **源码**：[src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L79](/src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L79)

#### `CreateSubset`
```csharp
public static byte[] CreateSubset(string fontPath, string text)
```
- **返回值**：`byte[]`
- **XML 摘要**：创建 Subset。
- **是否扩展方法**：否
- **参数说明**：
  - `string fontPath`
  - `string text`
- **源码**：[src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L113](/src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L113)

#### `CreateSubset`
```csharp
public static byte[] CreateSubset(byte[] fontBytes, string text)
```
- **返回值**：`byte[]`
- **XML 摘要**：创建 Subset。
- **是否扩展方法**：否
- **参数说明**：
  - `byte[] fontBytes`
  - `string text`
- **源码**：[src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L128](/src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L128)

---

# DotPdfium.Models.PageCharacterInformation

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`struct`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PageCharacterInformation.cs:L7](/src/DotPdfium.Core/Models/PageCharacterInformation.cs#L7)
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
| `public PageCharacterInformation(             int page,             int offset,             string character,             string font,             double fontSize,             int fontWeight,             PdfFontDescriptorFlags flags,             PdfRectangle bounds,             PdfPoint? origin,             PdfColor fillColor,             PdfTextRenderingMode renderMode         )` | 初始化 <see cref="PageCharacterInformation"/> 类的新实例。 | [`L68`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L68) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public int Page` | 获取或设置当前显示的页面索引（基于 0）。 | [`L12`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L12) |
| `public int Offset` | 获取或设置 Offset 的值。 | [`L16`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L16) |
| `public double FontSize` | 获取或设置 FontSize 的值。 | [`L20`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L20) |
| `public int FontWeight` | 获取或设置 FontWeight 的值。 | [`L24`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L24) |
| `public string Font` | 获取或设置 Font 的值。 | [`L28`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L28) |
| `public PdfFontDescriptorFlags FontFlags` | 获取或设置 FontFlags 的值。 | [`L32`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L32) |
| `public string Character` | 获取或设置 Character 的值。 | [`L36`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L36) |
| `public PdfRectangle Bounds` | 获取或设置几何边界矩形。 | [`L40`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L40) |
| `public PdfPoint? Origin` | 获取或设置 Origin 的值。 | [`L44`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L44) |
| `public PdfColor FillColor` | 获取或设置 FillColor 的值。 | [`L48`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L48) |
| `public PdfTextRenderingMode RenderMode` | 获取或设置 RenderMode 的值。 | [`L52`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L52) |

---

# DotPdfium.Models.PageCharacterPosition

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`struct`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PageCharacterPosition.cs:L8](/src/DotPdfium.Core/Models/PageCharacterPosition.cs#L8)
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
| `public PageCharacterPosition(             int page,             int offset,             string character,             float left,             float top,             float right,             float bottom,             PdfPoint? origin         )` | 初始化 <see cref="PageCharacterPosition"/> 类的新实例。 | [`L67`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L67) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public int Page` | 获取或设置当前显示的页面索引（基于 0）。 | [`L13`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L13) |
| `public int Offset` | 获取或设置 Offset 的值。 | [`L17`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L17) |
| `public string Character` | 获取或设置 Character 的值。 | [`L21`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L21) |
| `public float Left` | 获取或设置 Left 的值。 | [`L25`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L25) |
| `public float Top` | 获取或设置 Top 的值。 | [`L29`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L29) |
| `public float Right` | 获取或设置 Right 的值。 | [`L33`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L33) |
| `public float Bottom` | 获取或设置 Bottom 的值。 | [`L37`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L37) |
| `public PdfPoint? Origin` | 获取或设置 Origin 的值。 | [`L41`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L41) |
| `public PdfRectangle Bounds` | 获取或设置几何边界矩形。 | [`L46`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L46) |
| `public float Width` | 获取或设置 Width 的值。 | [`L50`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L50) |
| `public float Height` | 获取或设置 Height 的值。 | [`L54`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L54) |

---

# DotPdfium.Models.PdfAnnotationType

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfAnnotationType.cs:L6](/src/DotPdfium.Core/Models/PdfAnnotationType.cs#L6)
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

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfAnnotFlag.cs:L8](/src/DotPdfium.Core/Models/PdfAnnotFlag.cs#L8)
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

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`struct`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfColor.cs:L8](/src/DotPdfium.Core/Models/PdfColor.cs#L8)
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
| `public PdfColor(byte a, byte r, byte green, byte b)` | 初始化 <see cref="PdfColor"/> 类的新实例。 | [`L34`](src/DotPdfium.Core/Models/PdfColor.cs#L34) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public byte A` | 获取或设置 A 的值。 | [`L13`](src/DotPdfium.Core/Models/PdfColor.cs#L13) |
| `public byte R` | 获取或设置 R 的值。 | [`L17`](src/DotPdfium.Core/Models/PdfColor.cs#L17) |
| `public byte G` | 获取或设置 G 的值。 | [`L21`](src/DotPdfium.Core/Models/PdfColor.cs#L21) |
| `public byte B` | 获取或设置 B 的值。 | [`L25`](src/DotPdfium.Core/Models/PdfColor.cs#L25) |

### 方法

#### `FromArgb`
```csharp
public static PdfColor FromArgb(byte a, byte r, byte g, byte b)
```
- **返回值**：`PdfColor`
- **XML 摘要**：执行 FromArgb 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `byte a`
  - `byte r`
  - `byte g`
  - `byte b`
- **源码**：[src/DotPdfium.Core/Models/PdfColor.cs:L50](/src/DotPdfium.Core/Models/PdfColor.cs#L50)

#### `FromArgb`
```csharp
public static PdfColor FromArgb(byte r, byte g, byte b)
```
- **返回值**：`PdfColor`
- **XML 摘要**：执行 FromArgb 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `byte r`
  - `byte g`
  - `byte b`
- **源码**：[src/DotPdfium.Core/Models/PdfColor.cs:L59](/src/DotPdfium.Core/Models/PdfColor.cs#L59)

#### `FromRgb`
```csharp
public static PdfColor FromRgb(byte r, byte g, byte b)
```
- **返回值**：`PdfColor`
- **XML 摘要**：执行 FromRgb 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `byte r`
  - `byte g`
  - `byte b`
- **源码**：[src/DotPdfium.Core/Models/PdfColor.cs:L68](/src/DotPdfium.Core/Models/PdfColor.cs#L68)

#### `FromArgb`
```csharp
public static PdfColor FromArgb(int argb)
```
- **返回值**：`PdfColor`
- **XML 摘要**：执行 FromArgb 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `int argb`
- **源码**：[src/DotPdfium.Core/Models/PdfColor.cs:L75](/src/DotPdfium.Core/Models/PdfColor.cs#L75)

#### `ToArgb`
```csharp
public int ToArgb()
```
- **返回值**：`int`
- **XML 摘要**：执行 ToArgb 操作。
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfColor.cs:L89](/src/DotPdfium.Core/Models/PdfColor.cs#L89)

#### `ToBgra`
```csharp
public int ToBgra()
```
- **返回值**：`int`
- **XML 摘要**：执行 ToBgra 操作。
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfColor.cs:L95](/src/DotPdfium.Core/Models/PdfColor.cs#L95)

#### `ToRgba`
```csharp
public int ToRgba()
```
- **返回值**：`int`
- **XML 摘要**：执行 ToRgba 操作。
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfColor.cs:L101](/src/DotPdfium.Core/Models/PdfColor.cs#L101)

#### `Equals`
```csharp
public bool Equals(PdfColor other)
```
- **返回值**：`bool`
- **XML 摘要**：执行 Equals 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `PdfColor other`
- **源码**：[src/DotPdfium.Core/Models/PdfColor.cs:L145](/src/DotPdfium.Core/Models/PdfColor.cs#L145)

#### `Equals`
```csharp
public override bool Equals(object obj)
```
- **返回值**：`bool`
- **XML 摘要**：执行 Equals 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `object obj`
- **源码**：[src/DotPdfium.Core/Models/PdfColor.cs:L152](/src/DotPdfium.Core/Models/PdfColor.cs#L152)

#### `GetHashCode`
```csharp
public override int GetHashCode()
```
- **返回值**：`int`
- **XML 摘要**：获取 HashCode。
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfColor.cs:L158](/src/DotPdfium.Core/Models/PdfColor.cs#L158)

#### `ToString`
```csharp
public override string ToString()
```
- **返回值**：`string`
- **XML 摘要**：执行 ToString 操作。
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfColor.cs:L179](/src/DotPdfium.Core/Models/PdfColor.cs#L179)

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `public static readonly PdfColor Empty` | `new PdfColor(0, 0, 0, 0)` | 获取或设置 Empty 的值。 | [`L106`](src/DotPdfium.Core/Models/PdfColor.cs#L106) |
| `public static readonly PdfColor Transparent` | `new PdfColor(0, 0, 0, 0)` | 获取或设置 Transparent 的值。 | [`L110`](src/DotPdfium.Core/Models/PdfColor.cs#L110) |
| `public static readonly PdfColor Black` | `new PdfColor(255, 0, 0, 0)` | 获取或设置 Black 的值。 | [`L114`](src/DotPdfium.Core/Models/PdfColor.cs#L114) |
| `public static readonly PdfColor White` | `new PdfColor(255, 255, 255, 255)` | 获取或设置 White 的值。 | [`L118`](src/DotPdfium.Core/Models/PdfColor.cs#L118) |
| `public static readonly PdfColor Red` | `new PdfColor(255, 255, 0, 0)` | 获取或设置 Red 的值。 | [`L122`](src/DotPdfium.Core/Models/PdfColor.cs#L122) |
| `public static readonly PdfColor Green` | `new PdfColor(255, 0, 255, 0)` | 获取或设置 Green 的值。 | [`L126`](src/DotPdfium.Core/Models/PdfColor.cs#L126) |
| `public static readonly PdfColor Blue` | `new PdfColor(255, 0, 0, 255)` | 获取或设置 Blue 的值。 | [`L130`](src/DotPdfium.Core/Models/PdfColor.cs#L130) |
| `public static readonly PdfColor Yellow` | `new PdfColor(255, 255, 255, 0)` | 获取或设置 Yellow 的值。 | [`L134`](src/DotPdfium.Core/Models/PdfColor.cs#L134) |
| `public static readonly PdfColor Gray` | `new PdfColor(255, 128, 128, 128)` | 获取或设置 Gray 的值。 | [`L138`](src/DotPdfium.Core/Models/PdfColor.cs#L138) |

### 运算符

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public static bool operator ==(PdfColor left, PdfColor right)` | 判断两个实例是否相等。 | [`L166`](src/DotPdfium.Core/Models/PdfColor.cs#L166) |
| `public static bool operator !=(PdfColor left, PdfColor right)` | 判断两个实例是否不相等。 | [`L173`](src/DotPdfium.Core/Models/PdfColor.cs#L173) |

---

# DotPdfium.Models.PdfFileidType

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfFileidType.cs:L6](/src/DotPdfium.Core/Models/PdfFileidType.cs#L6)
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
| `Permanent = 0` | `0` | Permanent file identifier created when document was first created. | [`L9`](src/DotPdfium.Core/Models/PdfFileidType.cs#L9) |
| `Changing = 1` | `1` | Changing file identifier updated each time document is modified. | [`L12`](src/DotPdfium.Core/Models/PdfFileidType.cs#L12) |

---

# DotPdfium.Models.PdfFitMode

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfFitMode.cs:L6](/src/DotPdfium.Core/Models/PdfFitMode.cs#L6)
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
| `None = 0` | `0` | No fitting; use explicit dimensions or DPI. | [`L9`](src/DotPdfium.Core/Models/PdfFitMode.cs#L9) |
| `FitWidth = 1` | `1` | Fit target width while maintaining original aspect ratio. | [`L12`](src/DotPdfium.Core/Models/PdfFitMode.cs#L12) |
| `FitHeight = 2` | `2` | Fit target height while maintaining original aspect ratio. | [`L15`](src/DotPdfium.Core/Models/PdfFitMode.cs#L15) |
| `FitAuto = 3` | `3` | Fit within the target rectangle (letterbox) while maintaining original aspect ratio. | [`L18`](src/DotPdfium.Core/Models/PdfFitMode.cs#L18) |
| `Stretch = 4` | `4` | Stretch content to exactly fill target width and height without maintaining aspect ratio. | [`L21`](src/DotPdfium.Core/Models/PdfFitMode.cs#L21) |

---

# DotPdfium.Models.PdfFontDescriptorFlags

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs:L11](/src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L11)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：PDF 字体描述符标志枚举。
- **特性**：`Flags`

## 声明

```csharp
public  enum PdfFontDescriptorFlags
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `None = 0` | `0` | 无 / 默认状态。 | [`L17`](src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L17) |
| `FixedPitch = 1 << 0` | `1 << 0` | FixedPitch 选项。 | [`L21`](src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L21) |
| `Serif = 1 << 1` | `1 << 1` | Serif 选项。 | [`L25`](src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L25) |
| `Symbolic = 1 << 2` | `1 << 2` | Symbolic 选项。 | [`L29`](src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L29) |
| `Script = 1 << 3` | `1 << 3` | Script 选项。 | [`L33`](src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L33) |
| `NonSymbolic = 1 << 5` | `1 << 5` | NonSymbolic 选项。 | [`L37`](src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L37) |
| `Italic = 1 << 6` | `1 << 6` | Italic 选项。 | [`L41`](src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L41) |
| `AllCaps = 1 << 16` | `1 << 16` | AllCaps 选项。 | [`L45`](src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L45) |
| `SmallCaps = 1 << 17` | `1 << 17` | SmallCaps 选项。 | [`L49`](src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L49) |
| `ForceBold = 1 << 18` | `1 << 18` | ForceBold 选项。 | [`L53`](src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L53) |

---

# DotPdfium.Models.PdfFontType

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfFontType.cs:L6](/src/DotPdfium.Core/Models/PdfFontType.cs#L6)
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
| `Type1 = 1` | `1` | Type1 选项。 | [`L11`](src/DotPdfium.Core/Models/PdfFontType.cs#L11) |
| `TrueType = 2` | `2` | TrueType 选项。 | [`L15`](src/DotPdfium.Core/Models/PdfFontType.cs#L15) |

---

# DotPdfium.Models.PdfFormFieldType

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfFormFieldType.cs:L6](/src/DotPdfium.Core/Models/PdfFormFieldType.cs#L6)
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

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfOpenOptions.cs:L8](/src/DotPdfium.Core/Models/PdfOpenOptions.cs#L8)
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
- **源码**：[src/DotPdfium.Core/Models/PdfPageLink.cs:L8](/src/DotPdfium.Core/Models/PdfPageLink.cs#L8)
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
| `public PdfPageLink(             PdfRectangle bounds,             string uri,             int? destinationPageIndex = null,             PdfAnnotationType annotationType = PdfAnnotationType.Link,             string content = null,             string author = null)` | 初始化 <see cref="PdfPageLink"/> 类的新实例。 | [`L40`](src/DotPdfium.Core/Models/PdfPageLink.cs#L40) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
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

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfPageObjectType.cs:L6](/src/DotPdfium.Core/Models/PdfPageObjectType.cs#L6)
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
| `Unknown = 0` | `0` | Unknown 选项。 | [`L11`](src/DotPdfium.Core/Models/PdfPageObjectType.cs#L11) |
| `Text = 1` | `1` | Text 选项。 | [`L15`](src/DotPdfium.Core/Models/PdfPageObjectType.cs#L15) |
| `Path = 2` | `2` | Path 选项。 | [`L19`](src/DotPdfium.Core/Models/PdfPageObjectType.cs#L19) |
| `Image = 3` | `3` | Image 选项。 | [`L23`](src/DotPdfium.Core/Models/PdfPageObjectType.cs#L23) |
| `Shading = 4` | `4` | Shading 选项。 | [`L27`](src/DotPdfium.Core/Models/PdfPageObjectType.cs#L27) |
| `Form = 5` | `5` | Form 选项。 | [`L31`](src/DotPdfium.Core/Models/PdfPageObjectType.cs#L31) |

---

# DotPdfium.Models.PdfPagePoint

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`struct`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfPagePoint.cs:L8](/src/DotPdfium.Core/Models/PdfPagePoint.cs#L8)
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
- **源码**：[src/DotPdfium.Core/Models/PdfPagePoint.cs:L58](/src/DotPdfium.Core/Models/PdfPagePoint.cs#L58)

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
- **源码**：[src/DotPdfium.Core/Models/PdfPagePoint.cs:L67](/src/DotPdfium.Core/Models/PdfPagePoint.cs#L67)

#### `Equals`
```csharp
public bool Equals(PdfPagePoint other)
```
- **返回值**：`bool`
- **XML 摘要**：执行 Equals 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `PdfPagePoint other`
- **源码**：[src/DotPdfium.Core/Models/PdfPagePoint.cs:L79](/src/DotPdfium.Core/Models/PdfPagePoint.cs#L79)

#### `Equals`
```csharp
public override bool Equals(object obj)
```
- **返回值**：`bool`
- **XML 摘要**：执行 Equals 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `object obj`
- **源码**：[src/DotPdfium.Core/Models/PdfPagePoint.cs:L87](/src/DotPdfium.Core/Models/PdfPagePoint.cs#L87)

#### `GetHashCode`
```csharp
public override int GetHashCode()
```
- **返回值**：`int`
- **XML 摘要**：获取 HashCode。
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfPagePoint.cs:L94](/src/DotPdfium.Core/Models/PdfPagePoint.cs#L94)

#### `ToString`
```csharp
public override string ToString()
```
- **返回值**：`string`
- **XML 摘要**：执行 ToString 操作。
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfPagePoint.cs:L122](/src/DotPdfium.Core/Models/PdfPagePoint.cs#L122)

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `public static readonly PdfPagePoint Empty` | `new PdfPagePoint()` | An empty, invalid page point instance with page index -1. | [`L13`](src/DotPdfium.Core/Models/PdfPagePoint.cs#L13) |

### 运算符

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public static bool operator ==(PdfPagePoint left, PdfPagePoint right)` | 判断两个实例是否相等。 | [`L108`](src/DotPdfium.Core/Models/PdfPagePoint.cs#L108) |
| `public static bool operator !=(PdfPagePoint left, PdfPagePoint right)` | 判断两个实例是否不相等。 | [`L116`](src/DotPdfium.Core/Models/PdfPagePoint.cs#L116) |

---

# DotPdfium.Models.PdfPageRectangle

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`struct`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfPageRectangle.cs:L8](/src/DotPdfium.Core/Models/PdfPageRectangle.cs#L8)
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
- **源码**：[src/DotPdfium.Core/Models/PdfPageRectangle.cs:L60](/src/DotPdfium.Core/Models/PdfPageRectangle.cs#L60)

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
- **源码**：[src/DotPdfium.Core/Models/PdfPageRectangle.cs:L66](/src/DotPdfium.Core/Models/PdfPageRectangle.cs#L66)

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
- **源码**：[src/DotPdfium.Core/Models/PdfPageRectangle.cs:L72](/src/DotPdfium.Core/Models/PdfPageRectangle.cs#L72)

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
- **源码**：[src/DotPdfium.Core/Models/PdfPageRectangle.cs:L81](/src/DotPdfium.Core/Models/PdfPageRectangle.cs#L81)

#### `Equals`
```csharp
public bool Equals(PdfPageRectangle other)
```
- **返回值**：`bool`
- **XML 摘要**：执行 Equals 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `PdfPageRectangle other`
- **源码**：[src/DotPdfium.Core/Models/PdfPageRectangle.cs:L95](/src/DotPdfium.Core/Models/PdfPageRectangle.cs#L95)

#### `Equals`
```csharp
public override bool Equals(object obj)
```
- **返回值**：`bool`
- **XML 摘要**：执行 Equals 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `object obj`
- **源码**：[src/DotPdfium.Core/Models/PdfPageRectangle.cs:L103](/src/DotPdfium.Core/Models/PdfPageRectangle.cs#L103)

#### `GetHashCode`
```csharp
public override int GetHashCode()
```
- **返回值**：`int`
- **XML 摘要**：获取 HashCode。
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfPageRectangle.cs:L110](/src/DotPdfium.Core/Models/PdfPageRectangle.cs#L110)

#### `ToString`
```csharp
public override string ToString()
```
- **返回值**：`string`
- **XML 摘要**：执行 ToString 操作。
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfPageRectangle.cs:L138](/src/DotPdfium.Core/Models/PdfPageRectangle.cs#L138)

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `public static readonly PdfPageRectangle Empty` | `new PdfPageRectangle()` | An empty, invalid page rectangle instance with page index -1. | [`L13`](src/DotPdfium.Core/Models/PdfPageRectangle.cs#L13) |

### 运算符

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public static bool operator ==(PdfPageRectangle left, PdfPageRectangle right)` | 判断两个实例是否相等。 | [`L124`](src/DotPdfium.Core/Models/PdfPageRectangle.cs#L124) |
| `public static bool operator !=(PdfPageRectangle left, PdfPageRectangle right)` | 判断两个实例是否不相等。 | [`L132`](src/DotPdfium.Core/Models/PdfPageRectangle.cs#L132) |

---

# DotPdfium.Models.PdfPageTransform

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfPageTransform.cs:L9](/src/DotPdfium.Core/Models/PdfPageTransform.cs#L9)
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
- **源码**：[src/DotPdfium.Core/Models/PdfPageTransform.cs:L14](/src/DotPdfium.Core/Models/PdfPageTransform.cs#L14)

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
- **源码**：[src/DotPdfium.Core/Models/PdfPageTransform.cs:L40](/src/DotPdfium.Core/Models/PdfPageTransform.cs#L40)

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
- **源码**：[src/DotPdfium.Core/Models/PdfPageTransform.cs:L58](/src/DotPdfium.Core/Models/PdfPageTransform.cs#L58)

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
- **源码**：[src/DotPdfium.Core/Models/PdfPageTransform.cs:L84](/src/DotPdfium.Core/Models/PdfPageTransform.cs#L84)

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
- **源码**：[src/DotPdfium.Core/Models/PdfPageTransform.cs:L102](/src/DotPdfium.Core/Models/PdfPageTransform.cs#L102)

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
- **源码**：[src/DotPdfium.Core/Models/PdfPageTransform.cs:L145](/src/DotPdfium.Core/Models/PdfPageTransform.cs#L145)

---

# DotPdfium.Models.PdfPixelFormat

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfPixelFormat.cs:L6](/src/DotPdfium.Core/Models/PdfPixelFormat.cs#L6)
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
| `Unknown = 0` | `0` | Unknown or unsupported format. | [`L9`](src/DotPdfium.Core/Models/PdfPixelFormat.cs#L9) |
| `Gray = 1` | `1` | Grayscale bitmap, 1 byte per pixel. | [`L12`](src/DotPdfium.Core/Models/PdfPixelFormat.cs#L12) |
| `Bgr = 2` | `2` | 3 bytes per pixel in BGR order. | [`L15`](src/DotPdfium.Core/Models/PdfPixelFormat.cs#L15) |
| `Bgrx = 3` | `3` | 4 bytes per pixel in BGRx order (unused alpha byte). | [`L18`](src/DotPdfium.Core/Models/PdfPixelFormat.cs#L18) |
| `Bgra = 4` | `4` | 4 bytes per pixel in BGRA order (with alpha channel). | [`L21`](src/DotPdfium.Core/Models/PdfPixelFormat.cs#L21) |

---

# DotPdfium.Models.PdfPoint

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`struct`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfPoint.cs:L8](/src/DotPdfium.Core/Models/PdfPoint.cs#L8)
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
| `public PdfPoint(float x, float y)` | 初始化 <see cref="PdfPoint"/> 类的新实例。 | [`L34`](src/DotPdfium.Core/Models/PdfPoint.cs#L34) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public float X` | 获取或设置 X 的值。 | [`L18`](src/DotPdfium.Core/Models/PdfPoint.cs#L18) |
| `public float Y` | 获取或设置 Y 的值。 | [`L22`](src/DotPdfium.Core/Models/PdfPoint.cs#L22) |
| `public bool IsEmpty` | 获取或设置 IsEmpty 的值。 | [`L27`](src/DotPdfium.Core/Models/PdfPoint.cs#L27) |

### 方法

#### `Deconstruct`
```csharp
public void Deconstruct(out float x, out float y)
```
- **返回值**：`void`
- **XML 摘要**：执行 Deconstruct 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `out float x`
  - `out float y`
- **源码**：[src/DotPdfium.Core/Models/PdfPoint.cs:L45](/src/DotPdfium.Core/Models/PdfPoint.cs#L45)

#### `Equals`
```csharp
public bool Equals(PdfPoint other)
```
- **返回值**：`bool`
- **XML 摘要**：执行 Equals 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `PdfPoint other`
- **源码**：[src/DotPdfium.Core/Models/PdfPoint.cs:L56](/src/DotPdfium.Core/Models/PdfPoint.cs#L56)

#### `Equals`
```csharp
public override bool Equals(object obj)
```
- **返回值**：`bool`
- **XML 摘要**：执行 Equals 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `object obj`
- **源码**：[src/DotPdfium.Core/Models/PdfPoint.cs:L63](/src/DotPdfium.Core/Models/PdfPoint.cs#L63)

#### `GetHashCode`
```csharp
public override int GetHashCode()
```
- **返回值**：`int`
- **XML 摘要**：获取 HashCode。
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfPoint.cs:L69](/src/DotPdfium.Core/Models/PdfPoint.cs#L69)

#### `ToString`
```csharp
public override string ToString()
```
- **返回值**：`string`
- **XML 摘要**：执行 ToString 操作。
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfPoint.cs:L96](/src/DotPdfium.Core/Models/PdfPoint.cs#L96)

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `public static readonly PdfPoint Empty` | `new PdfPoint(0f, 0f)` | 获取或设置 Empty 的值。 | [`L13`](src/DotPdfium.Core/Models/PdfPoint.cs#L13) |

### 运算符

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public static bool operator ==(PdfPoint left, PdfPoint right)` | 判断两个实例是否相等。 | [`L83`](src/DotPdfium.Core/Models/PdfPoint.cs#L83) |
| `public static bool operator !=(PdfPoint left, PdfPoint right)` | 判断两个实例是否不相等。 | [`L90`](src/DotPdfium.Core/Models/PdfPoint.cs#L90) |

---

# DotPdfium.Models.PdfRectangle

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`struct`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfRectangle.cs:L8](/src/DotPdfium.Core/Models/PdfRectangle.cs#L8)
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
| `public PdfRectangle(float left, float top, float right, float bottom)` | 初始化 <see cref="PdfRectangle"/> 类的新实例。 | [`L62`](src/DotPdfium.Core/Models/PdfRectangle.cs#L62) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public float Left` | 获取或设置 Left 的值。 | [`L18`](src/DotPdfium.Core/Models/PdfRectangle.cs#L18) |
| `public float Top` | 获取或设置 Top 的值。 | [`L22`](src/DotPdfium.Core/Models/PdfRectangle.cs#L22) |
| `public float Right` | 获取或设置 Right 的值。 | [`L26`](src/DotPdfium.Core/Models/PdfRectangle.cs#L26) |
| `public float Bottom` | 获取或设置 Bottom 的值。 | [`L30`](src/DotPdfium.Core/Models/PdfRectangle.cs#L30) |
| `public float X` | 获取或设置 X 的值。 | [`L35`](src/DotPdfium.Core/Models/PdfRectangle.cs#L35) |
| `public float Y` | 获取或设置 Y 的值。 | [`L39`](src/DotPdfium.Core/Models/PdfRectangle.cs#L39) |
| `public float Width` | 获取或设置 Width 的值。 | [`L44`](src/DotPdfium.Core/Models/PdfRectangle.cs#L44) |
| `public float Height` | 获取或设置 Height 的值。 | [`L48`](src/DotPdfium.Core/Models/PdfRectangle.cs#L48) |
| `public bool IsEmpty` | 获取或设置 IsEmpty 的值。 | [`L53`](src/DotPdfium.Core/Models/PdfRectangle.cs#L53) |

### 方法

#### `FromLTRB`
```csharp
public static PdfRectangle FromLTRB(float left, float top, float right, float bottom)
```
- **返回值**：`PdfRectangle`
- **XML 摘要**：执行 FromLTRB 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `float left`
  - `float top`
  - `float right`
  - `float bottom`
- **源码**：[src/DotPdfium.Core/Models/PdfRectangle.cs:L78](/src/DotPdfium.Core/Models/PdfRectangle.cs#L78)

#### `FromXYWH`
```csharp
public static PdfRectangle FromXYWH(float x, float y, float width, float height)
```
- **返回值**：`PdfRectangle`
- **XML 摘要**：执行 FromXYWH 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `float x`
  - `float y`
  - `float width`
  - `float height`
- **源码**：[src/DotPdfium.Core/Models/PdfRectangle.cs:L89](/src/DotPdfium.Core/Models/PdfRectangle.cs#L89)

#### `Deconstruct`
```csharp
public void Deconstruct(out float left, out float top, out float right, out float bottom)
```
- **返回值**：`void`
- **XML 摘要**：执行 Deconstruct 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `out float left`
  - `out float top`
  - `out float right`
  - `out float bottom`
- **源码**：[src/DotPdfium.Core/Models/PdfRectangle.cs:L99](/src/DotPdfium.Core/Models/PdfRectangle.cs#L99)

#### `Contains`
```csharp
public bool Contains(float x, float y)
```
- **返回值**：`bool`
- **XML 摘要**：执行 Contains 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `float x`
  - `float y`
- **源码**：[src/DotPdfium.Core/Models/PdfRectangle.cs:L113](/src/DotPdfium.Core/Models/PdfRectangle.cs#L113)

#### `Contains`
```csharp
public bool Contains(PdfPoint point)
```
- **返回值**：`bool`
- **XML 摘要**：执行 Contains 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `PdfPoint point`
- **源码**：[src/DotPdfium.Core/Models/PdfRectangle.cs:L127](/src/DotPdfium.Core/Models/PdfRectangle.cs#L127)

#### `IntersectsWith`
```csharp
public bool IntersectsWith(PdfRectangle rect)
```
- **返回值**：`bool`
- **XML 摘要**：执行 IntersectsWith 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `PdfRectangle rect`
- **源码**：[src/DotPdfium.Core/Models/PdfRectangle.cs:L134](/src/DotPdfium.Core/Models/PdfRectangle.cs#L134)

#### `Equals`
```csharp
public bool Equals(PdfRectangle other)
```
- **返回值**：`bool`
- **XML 摘要**：执行 Equals 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `PdfRectangle other`
- **源码**：[src/DotPdfium.Core/Models/PdfRectangle.cs:L154](/src/DotPdfium.Core/Models/PdfRectangle.cs#L154)

#### `Equals`
```csharp
public override bool Equals(object obj)
```
- **返回值**：`bool`
- **XML 摘要**：执行 Equals 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `object obj`
- **源码**：[src/DotPdfium.Core/Models/PdfRectangle.cs:L165](/src/DotPdfium.Core/Models/PdfRectangle.cs#L165)

#### `GetHashCode`
```csharp
public override int GetHashCode()
```
- **返回值**：`int`
- **XML 摘要**：获取 HashCode。
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfRectangle.cs:L171](/src/DotPdfium.Core/Models/PdfRectangle.cs#L171)

#### `ToString`
```csharp
public override string ToString()
```
- **返回值**：`string`
- **XML 摘要**：执行 ToString 操作。
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfRectangle.cs:L202](/src/DotPdfium.Core/Models/PdfRectangle.cs#L202)

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `public static readonly PdfRectangle Empty` | `new PdfRectangle(0f, 0f, 0f, 0f)` | 获取或设置 Empty 的值。 | [`L13`](src/DotPdfium.Core/Models/PdfRectangle.cs#L13) |

### 运算符

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public static bool operator ==(PdfRectangle left, PdfRectangle right)` | 判断两个实例是否相等。 | [`L189`](src/DotPdfium.Core/Models/PdfRectangle.cs#L189) |
| `public static bool operator !=(PdfRectangle left, PdfRectangle right)` | 判断两个实例是否不相等。 | [`L196`](src/DotPdfium.Core/Models/PdfRectangle.cs#L196) |

---

# DotPdfium.Models.PdfRenderBufferInfo

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`struct`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfRenderBufferInfo.cs:L6](/src/DotPdfium.Core/Models/PdfRenderBufferInfo.cs#L6)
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
| `public PdfRenderBufferInfo(             int width,             int height,             int stride,             PdfPixelFormat format         )` | 初始化 <see cref="PdfRenderBufferInfo"/> 类的新实例。 | [`L15`](src/DotPdfium.Core/Models/PdfRenderBufferInfo.cs#L15) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public int Width` | 获取或设置 Width 的值。 | [`L31`](src/DotPdfium.Core/Models/PdfRenderBufferInfo.cs#L31) |
| `public int Height` | 获取或设置 Height 的值。 | [`L35`](src/DotPdfium.Core/Models/PdfRenderBufferInfo.cs#L35) |
| `public int Stride` | 获取或设置 Stride 的值。 | [`L39`](src/DotPdfium.Core/Models/PdfRenderBufferInfo.cs#L39) |
| `public PdfPixelFormat Format` | 获取或设置 Format 的值。 | [`L43`](src/DotPdfium.Core/Models/PdfRenderBufferInfo.cs#L43) |
| `public int BytesWritten` | 获取或设置 BytesWritten 的值。 | [`L47`](src/DotPdfium.Core/Models/PdfRenderBufferInfo.cs#L47) |

---

# DotPdfium.Models.PdfRenderFlags

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfRenderFlags.cs:L8](/src/DotPdfium.Core/Models/PdfRenderFlags.cs#L8)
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

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`struct`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfRenderLayout.cs:L8](/src/DotPdfium.Core/Models/PdfRenderLayout.cs#L8)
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
| `public PdfRenderLayout(             int pixelWidth,             int pixelHeight,             int renderWidth,             int renderHeight,             int offsetX,             int offsetY,             PdfRotation rotation,             float scaleX,             float scaleY)` | 初始化 <see cref="PdfRenderLayout"/> 类的新实例。 | [`L64`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L64) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public int PixelWidth` | 获取或设置 PixelWidth 的值。 | [`L18`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L18) |
| `public int PixelHeight` | 获取或设置 PixelHeight 的值。 | [`L22`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L22) |
| `public int RenderWidth` | 获取或设置 RenderWidth 的值。 | [`L26`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L26) |
| `public int RenderHeight` | 获取或设置 RenderHeight 的值。 | [`L30`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L30) |
| `public int OffsetX` | 获取或设置 OffsetX 的值。 | [`L34`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L34) |
| `public int OffsetY` | 获取或设置 OffsetY 的值。 | [`L38`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L38) |
| `public PdfRotation Rotation` | 获取或设置 Rotation 的值。 | [`L42`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L42) |
| `public float ScaleX` | 获取或设置 ScaleX 的值。 | [`L46`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L46) |
| `public float ScaleY` | 获取或设置 ScaleY 的值。 | [`L50`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L50) |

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
- **源码**：[src/DotPdfium.Core/Models/PdfRenderLayout.cs:L89](/src/DotPdfium.Core/Models/PdfRenderLayout.cs#L89)

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `public const int MaxPixelDimension` | `32767` | 获取或设置 MaxPixelDimension 的值。 | [`L13`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L13) |

---

# DotPdfium.Models.PdfRenderOptions

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfRenderOptions.cs:L6](/src/DotPdfium.Core/Models/PdfRenderOptions.cs#L6)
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
| `public float DpiX` | Horizontal DPI for rendering. Defaults to 72. | [`L9`](src/DotPdfium.Core/Models/PdfRenderOptions.cs#L9) |
| `public float DpiY` | Vertical DPI for rendering. Defaults to 72. | [`L12`](src/DotPdfium.Core/Models/PdfRenderOptions.cs#L12) |
| `public int? Width` | Target output width in pixels, or null to compute from DPI and aspect ratio. | [`L15`](src/DotPdfium.Core/Models/PdfRenderOptions.cs#L15) |
| `public int? Height` | Target output height in pixels, or null to compute from DPI and aspect ratio. | [`L18`](src/DotPdfium.Core/Models/PdfRenderOptions.cs#L18) |
| `public PdfRotation Rotation` | Orientation rotation to apply when rendering. | [`L21`](src/DotPdfium.Core/Models/PdfRenderOptions.cs#L21) |
| `public PdfRenderFlags Flags` | Rendering flags controlling quality, annotations, grayscale, etc. | [`L24`](src/DotPdfium.Core/Models/PdfRenderOptions.cs#L24) |
| `public PdfColor BackgroundColor` | Background color to fill behind the rendered content. | [`L27`](src/DotPdfium.Core/Models/PdfRenderOptions.cs#L27) |
| `public PdfFitMode FitMode` | Fit mode controlling aspect ratio and scaling. | [`L30`](src/DotPdfium.Core/Models/PdfRenderOptions.cs#L30) |
| `public PdfRectangle? Clip` | Optional clip rectangle in page coordinates (or device coordinates depending on layout). | [`L33`](src/DotPdfium.Core/Models/PdfRenderOptions.cs#L33) |

### 方法

#### `Clone`
```csharp
public PdfRenderOptions Clone()
```
- **返回值**：`PdfRenderOptions`
- **XML 摘要**：Creates a copy of this options instance.
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfRenderOptions.cs:L38](/src/DotPdfium.Core/Models/PdfRenderOptions.cs#L38)

---

# DotPdfium.Models.PdfRotation

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfRotation.cs:L6](/src/DotPdfium.Core/Models/PdfRotation.cs#L6)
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
| `Rotate0 = 0` | `0` | Rotates 0 degrees (default orientation). | [`L9`](src/DotPdfium.Core/Models/PdfRotation.cs#L9) |
| `Rotate90 = 1` | `1` | Rotates 90 degrees clockwise. | [`L12`](src/DotPdfium.Core/Models/PdfRotation.cs#L12) |
| `Rotate180 = 2` | `2` | Rotates 180 degrees. | [`L15`](src/DotPdfium.Core/Models/PdfRotation.cs#L15) |
| `Rotate270 = 3` | `3` | Rotates 270 degrees clockwise. | [`L18`](src/DotPdfium.Core/Models/PdfRotation.cs#L18) |

---

# DotPdfium.Models.PdfSaveFlags

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfSaveFlags.cs:L8](/src/DotPdfium.Core/Models/PdfSaveFlags.cs#L8)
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

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfSearchMatch.cs:L8](/src/DotPdfium.Core/Models/PdfSearchMatch.cs#L8)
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
| `public PdfSearchMatch(int pageIndex, int startIndex, int length, string text, PdfRectangle bounds)` | 初始化 <see cref="PdfSearchMatch"/> 类的新实例。 | [`L36`](src/DotPdfium.Core/Models/PdfSearchMatch.cs#L36) |
| `public PdfSearchMatch(int pageIndex, PdfTextSpan textSpan, string text, PdfRectangle bounds)` | 初始化 <see cref="PdfSearchMatch"/> 类的新实例。 | [`L52`](src/DotPdfium.Core/Models/PdfSearchMatch.cs#L52) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public int PageIndex` | Gets the zero-based page index where the match was found. | [`L11`](src/DotPdfium.Core/Models/PdfSearchMatch.cs#L11) |
| `public int StartIndex` | Gets the character offset where the match begins on the page. | [`L14`](src/DotPdfium.Core/Models/PdfSearchMatch.cs#L14) |
| `public int Length` | Gets the length of the matched text. | [`L17`](src/DotPdfium.Core/Models/PdfSearchMatch.cs#L17) |
| `public string Text` | Gets the matched text content. | [`L20`](src/DotPdfium.Core/Models/PdfSearchMatch.cs#L20) |
| `public PdfRectangle Bounds` | Gets the bounding box of the match in page coordinates. | [`L23`](src/DotPdfium.Core/Models/PdfSearchMatch.cs#L23) |
| `public PdfTextSpan TextSpan` | Gets the text span of the match. | [`L26`](src/DotPdfium.Core/Models/PdfSearchMatch.cs#L26) |

---

# DotPdfium.Models.PdfSearchOptions

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`class`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfSearchMatch.cs:L65](/src/DotPdfium.Core/Models/PdfSearchMatch.cs#L65)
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
| `public bool MatchCase` | Whether search is case-sensitive. | [`L68`](src/DotPdfium.Core/Models/PdfSearchMatch.cs#L68) |
| `public bool MatchWholeWord` | Whether to match entire words only. | [`L71`](src/DotPdfium.Core/Models/PdfSearchMatch.cs#L71) |

---

# DotPdfium.Models.PdfSize

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`struct`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfSize.cs:L8](/src/DotPdfium.Core/Models/PdfSize.cs#L8)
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
| `public PdfSize(float width, float height)` | 初始化 <see cref="PdfSize"/> 类的新实例。 | [`L34`](src/DotPdfium.Core/Models/PdfSize.cs#L34) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public float Width` | 获取或设置 Width 的值。 | [`L18`](src/DotPdfium.Core/Models/PdfSize.cs#L18) |
| `public float Height` | 获取或设置 Height 的值。 | [`L22`](src/DotPdfium.Core/Models/PdfSize.cs#L22) |
| `public bool IsEmpty` | 获取或设置 IsEmpty 的值。 | [`L27`](src/DotPdfium.Core/Models/PdfSize.cs#L27) |

### 方法

#### `Deconstruct`
```csharp
public void Deconstruct(out float width, out float height)
```
- **返回值**：`void`
- **XML 摘要**：执行 Deconstruct 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `out float width`
  - `out float height`
- **源码**：[src/DotPdfium.Core/Models/PdfSize.cs:L45](/src/DotPdfium.Core/Models/PdfSize.cs#L45)

#### `Equals`
```csharp
public bool Equals(PdfSize other)
```
- **返回值**：`bool`
- **XML 摘要**：执行 Equals 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `PdfSize other`
- **源码**：[src/DotPdfium.Core/Models/PdfSize.cs:L56](/src/DotPdfium.Core/Models/PdfSize.cs#L56)

#### `Equals`
```csharp
public override bool Equals(object obj)
```
- **返回值**：`bool`
- **XML 摘要**：执行 Equals 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `object obj`
- **源码**：[src/DotPdfium.Core/Models/PdfSize.cs:L63](/src/DotPdfium.Core/Models/PdfSize.cs#L63)

#### `GetHashCode`
```csharp
public override int GetHashCode()
```
- **返回值**：`int`
- **XML 摘要**：获取 HashCode。
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfSize.cs:L69](/src/DotPdfium.Core/Models/PdfSize.cs#L69)

#### `ToString`
```csharp
public override string ToString()
```
- **返回值**：`string`
- **XML 摘要**：执行 ToString 操作。
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfSize.cs:L96](/src/DotPdfium.Core/Models/PdfSize.cs#L96)

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `public static readonly PdfSize Empty` | `new PdfSize(0f, 0f)` | 获取或设置 Empty 的值。 | [`L13`](src/DotPdfium.Core/Models/PdfSize.cs#L13) |

### 运算符

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public static bool operator ==(PdfSize left, PdfSize right)` | 判断两个实例是否相等。 | [`L83`](src/DotPdfium.Core/Models/PdfSize.cs#L83) |
| `public static bool operator !=(PdfSize left, PdfSize right)` | 判断两个实例是否不相等。 | [`L90`](src/DotPdfium.Core/Models/PdfSize.cs#L90) |

---

# DotPdfium.Models.PdfTextRenderingMode

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`enum`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfTextRenderingMode.cs:L11](/src/DotPdfium.Core/Models/PdfTextRenderingMode.cs#L11)
- **继承/实现**：无
- **平台**：cross-platform
- **目标框架**：net40, net45, netstandard2.0, net5.0, net7.0, net8.0
- **XML 摘要**：PDF 文本渲染模式枚举。

## 声明

```csharp
public  enum PdfTextRenderingMode
```

### 字段 / 枚举成员

| 声明 | 值 | XML 摘要 | 源码 |
| --- | --- | --- | --- |
| `Unknown = -1` | `-1` | Unknown 选项。 | [`L16`](src/DotPdfium.Core/Models/PdfTextRenderingMode.cs#L16) |
| `Fill = 0` | `0` | Fill 选项。 | [`L20`](src/DotPdfium.Core/Models/PdfTextRenderingMode.cs#L20) |
| `Stroke = 1` | `1` | Stroke 选项。 | [`L24`](src/DotPdfium.Core/Models/PdfTextRenderingMode.cs#L24) |
| `FillAndStroke = 2` | `2` | FillAndStroke 选项。 | [`L28`](src/DotPdfium.Core/Models/PdfTextRenderingMode.cs#L28) |
| `Invisible = 3` | `3` | Invisible 选项。 | [`L32`](src/DotPdfium.Core/Models/PdfTextRenderingMode.cs#L32) |
| `FillAndClip = 4` | `4` | FillAndClip 选项。 | [`L36`](src/DotPdfium.Core/Models/PdfTextRenderingMode.cs#L36) |
| `StrokeAndClip = 5` | `5` | StrokeAndClip 选项。 | [`L40`](src/DotPdfium.Core/Models/PdfTextRenderingMode.cs#L40) |
| `FillStrokeAndClip = 6` | `6` | FillStrokeAndClip 选项。 | [`L44`](src/DotPdfium.Core/Models/PdfTextRenderingMode.cs#L44) |
| `Clip = 7` | `7` | Clip 选项。 | [`L48`](src/DotPdfium.Core/Models/PdfTextRenderingMode.cs#L48) |

---

# DotPdfium.Models.PdfTextSpan

- **程序集**：DotPdfium.Core
- **命名空间**：DotPdfium.Models
- **类型**：`struct`
- **可见性**：`public`
- **源码**：[src/DotPdfium.Core/Models/PdfTextSpan.cs:L8](/src/DotPdfium.Core/Models/PdfTextSpan.cs#L8)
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
| `public PdfTextSpan(int pageIndex, int startIndex, int length)` | 初始化 <see cref="PdfTextSpan"/> 类的新实例。 | [`L28`](src/DotPdfium.Core/Models/PdfTextSpan.cs#L28) |

### 属性 / 索引器

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public int PageIndex` | Gets the zero-based page index. | [`L11`](src/DotPdfium.Core/Models/PdfTextSpan.cs#L11) |
| `public int StartIndex` | Gets the zero-based character start offset. | [`L14`](src/DotPdfium.Core/Models/PdfTextSpan.cs#L14) |
| `public int Offset` | Gets the zero-based character start offset (alias for StartIndex). | [`L17`](src/DotPdfium.Core/Models/PdfTextSpan.cs#L17) |
| `public int Length` | Gets the number of characters in the span. | [`L20`](src/DotPdfium.Core/Models/PdfTextSpan.cs#L20) |

### 方法

#### `Equals`
```csharp
public bool Equals(PdfTextSpan other)
```
- **返回值**：`bool`
- **XML 摘要**：执行 Equals 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `PdfTextSpan other`
- **源码**：[src/DotPdfium.Core/Models/PdfTextSpan.cs:L40](/src/DotPdfium.Core/Models/PdfTextSpan.cs#L40)

#### `Equals`
```csharp
public override bool Equals(object obj)
```
- **返回值**：`bool`
- **XML 摘要**：执行 Equals 操作。
- **是否扩展方法**：否
- **参数说明**：
  - `object obj`
- **源码**：[src/DotPdfium.Core/Models/PdfTextSpan.cs:L50](/src/DotPdfium.Core/Models/PdfTextSpan.cs#L50)

#### `GetHashCode`
```csharp
public override int GetHashCode()
```
- **返回值**：`int`
- **XML 摘要**：获取 HashCode。
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfTextSpan.cs:L59](/src/DotPdfium.Core/Models/PdfTextSpan.cs#L59)

#### `ToString`
```csharp
public override string ToString()
```
- **返回值**：`string`
- **XML 摘要**：执行 ToString 操作。
- **是否扩展方法**：否
- **源码**：[src/DotPdfium.Core/Models/PdfTextSpan.cs:L89](/src/DotPdfium.Core/Models/PdfTextSpan.cs#L89)

### 运算符

| 声明 | XML 摘要 | 源码 |
| --- | --- | --- |
| `public static bool operator ==(PdfTextSpan left, PdfTextSpan right)` | 判断两个实例是否相等。 | [`L76`](src/DotPdfium.Core/Models/PdfTextSpan.cs#L76) |
| `public static bool operator !=(PdfTextSpan left, PdfTextSpan right)` | 判断两个实例是否不相等。 | [`L83`](src/DotPdfium.Core/Models/PdfTextSpan.cs#L83) |

