[Wiki 首页](./Home.zh-CN) | [English](./05_TextAndSearch) | 简体中文

# 文本提取与搜索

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

`GetBoundedText(...)` 可获取页面矩形内的文本；`GetCharacterInformation()` 和文本矩形 API 可用于选择与高亮。搜索也有按页或 `PdfSearchOptions` 的重载；空搜索词返回空结果。

PDF 页面坐标与屏幕设备坐标的原点和 Y 轴方向不同。核心代码优先使用 `PdfPagePoint`、`PdfPageRectangle` 和页面转换 API；不要直接把屏幕像素当作 PDF point。

某些 PDF 使用自定义编码或缺失 Unicode 映射，此时可见文字与提取文字可能不同，这是源 PDF 字体/编码信息的限制。

[← 返回 Wiki 首页](./Home.zh-CN)
