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

项目支持页面新增、删除、导入、合并，以及文本、图片、水印和页面对象操作。优先通过 `IPdfDocument.Editor`、`IPdfPage.Editor` 和文档操作服务使用高层 API；只有高层 API 不覆盖需求时才直接调用 `NativeMethods`。

添加中文等非标准字体前，应加载对应字体文件并确认嵌入许可。编辑页面对象后需要生成页面内容；高层编辑器会集中处理必要步骤，直接使用底层对象时必须按 API 要求调用内容生成。

输入流的所有权由 `PdfOpenOptions.LeaveOpen` 控制。输出流的生命周期始终由调用方管理。保存前不要释放源文档或被导入页面所属的文档。

[← 返回 Wiki 首页](./Home.zh-CN)
