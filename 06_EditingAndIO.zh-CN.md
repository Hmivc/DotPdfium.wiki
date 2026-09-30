[Wiki 首页](./Home.zh-CN) | [English](./06_EditingAndIO) | 简体中文

# 编辑与 I/O

## 新建和保存

```csharp
using DotPdfium;
using DotPdfium.Abstractions;

using var document = PdfiumServices.DocumentFactory.CreateEmpty();
var page = document.Editor.AddPage(595, 842);
document.Save("created.pdf");
```

`Save(string)` 保存到文件，`Save(Stream)` 保存到调用方提供的流。

## 页面与内容编辑

项目支持页面新增、删除、导入、合并，以及文本、图片、水印和页面对象操作。优先通过 `IPdfDocument.Editor`、`IPdfPage.Editor` 和文档操作服务 `PdfiumServices.DocumentOperations` 使用高层 API；只有高层 API 不覆盖需求时才直接调用底层能力。

### 1. 快速合并 PDF

```csharp
using (var first = PdfiumServices.DocumentFactory.Open("a.pdf"))
using (var second = PdfiumServices.DocumentFactory.Open("b.pdf"))
using (var merged = PdfiumServices.DocumentOperations.Merge(first, second))
{
    merged.Save("merged.pdf");
}

// 直接合并文件：
PdfiumServices.DocumentOperations.MergeFiles(new[] { "a.pdf", "b.pdf" }, "merged.pdf");
```

### 2. 快速拆分 PDF

```csharp
using var document = PdfiumServices.DocumentFactory.Open("source.pdf");

// 按固定页数拆分：
var parts = PdfiumServices.DocumentOperations.Split(document, pagesPerDocument: 2);
foreach (var part in parts)
{
    // 处理子文档...
    part.Dispose();
}

// 按指定页码组/范围重排并拆分：
var customParts = PdfiumServices.DocumentOperations.Split(document, new[]
{
    new[] { 3, 1 }, // 第 1 份
    new[] { 0, 2 }  // 第 2 份
});

// 直接拆分文件到目标目录：
var generatedFiles = PdfiumServices.DocumentOperations.SplitFile("source.pdf", "output_dir", pagesPerDocument: 1);
```

### 3. 批量删除页面

```csharp
// 原地批量删除页面
using (var document = PdfiumServices.DocumentFactory.Open("source.pdf"))
{
    document.Editor.DeletePages(new[] { 1, 3, 5 });
    document.Save("deleted.pdf");
}

// 非破坏性删除（返回新文档）
using (var source = PdfiumServices.DocumentFactory.Open("source.pdf"))
using (var modified = PdfiumServices.DocumentOperations.RemovePages(source, new[] { 1, 3, 5 }))
{
    modified.Save("deleted.pdf");
}
```

### 4. 批量替换页面

```csharp
// 原地批量替换页面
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

// 直接在文件中替换页面：
PdfiumServices.DocumentOperations.ReplacePagesInFile(
    destinationPath: "target.pdf",
    sourcePath: "replacement.pdf",
    outputPath: "replaced.pdf",
    destinationIndex: 2,
    destinationPageCount: 1,
    sourcePageIndices: new[] { 0 });
```

添加中文等非标准字体前，应加载对应字体文件并确认嵌入许可。编辑页面对象后需要生成页面内容；高层编辑器会集中处理必要步骤，直接使用底层对象时必须按 API 要求调用内容生成。

输入流的所有权由 `PdfOpenOptions.LeaveOpen` 控制。输出流的生命周期始终由调用方管理。保存前不要释放源文档或被导入页面所属的文档。

[← 返回 Wiki 首页](./Home.zh-CN)
