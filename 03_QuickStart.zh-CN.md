[Wiki 首页](./Home.zh-CN) | [English](./03_QuickStart) | 简体中文

# 快速开始

## 加载并渲染第一页

```csharp
using DotPdfium;
using DotPdfium.Abstractions;
using DotPdfium.Models;

using var document = PdfiumServices.DocumentFactory.Open("sample.pdf");
using var png = document.Pages[0].Renderer.RenderStream(new PdfRenderOptions
{
    DpiX = 144,
    DpiY = 144,
    Flags = PdfRenderFlags.Annotations
});
using var output = File.Create("page-1.png");
png.CopyTo(output);
```

## 加载流

```csharp
using DotPdfium;
using DotPdfium.Abstractions;
using DotPdfium.Models;

using var input = File.OpenRead("sample.pdf");
using var document = PdfiumServices.DocumentFactory.Open(input, new PdfOpenOptions
{
    LeaveOpen = true
});
```

`LeaveOpen = false`（默认）表示文档释放时也释放输入流。

## 文本与搜索

```csharp
using DotPdfium;
using DotPdfium.Abstractions;
using DotPdfium.Models;

using var document = PdfiumServices.DocumentFactory.Open("sample.pdf");
Console.WriteLine(document.Pages[0].GetPdfText());

var matches = document.Search.Find("关键字", new PdfSearchOptions { MatchCase = false, MatchWholeWord = false });
foreach (var match in matches)
    Console.WriteLine($"页 {match.PageIndex + 1}: {match.Text}");
```

WinForms 使用 `PdfiumViewer.PdfViewer`；Avalonia 使用 `AvaloniaPdfiumViewer.PdfViewer`。详细示例见各组件 README。

使用 `using` 释放文档、位图和流。密码缺失、密码错误、损坏文件与不支持功能可分别捕获对应的 `PdfException` 派生类型。

[← 返回 Wiki 首页](./Home.zh-CN)
