[Wiki 首页](./Home.zh-CN) | [English](./04_Rendering) | 简体中文

# 渲染

## 跨平台渲染

核心层使用 `PdfPage.RenderStream(PdfRenderOptions)` 输出编码图像流，或使用 `RenderBitmap(...)` 访问 PDFium 位图。

```csharp
var options = new PdfRenderOptions
{
    Width = 1200,
    Height = 1600,
    Rotation = PdfRotation.Rotate0,
    Flags = PdfRenderFlags.Annotations,
    BackgroundColor = PdfColor.White
};
using var stream = document.Pages[0].RenderStream(options);
```

只设置 DPI 时会依据页面比例计算像素尺寸；同时设置宽高时按目标尺寸渲染。`Clip` 可限制渲染区域。

## Windows Image 渲染

`System.Drawing.Image` 返回值属于 `DotPdfium.Windows`：

```csharp
using DotPdfium;

using var image = document.Pages[0].Render(
    1200, 1600, 144, 144,
    PdfRotation.Rotate0,
    PdfRenderFlags.Annotations);
```

常用标志包括 `Annotations`、`Transparent`、`ForPrinting` 和 `Grayscale`。

## 性能

- 同一文档的渲染、搜索和编辑应串行执行。
- 缩略图和重复页面应缓存结果。
- 及时释放流、`Image` 和 `PdfBitmap`。
- 服务端优先使用核心层流/位图 API，避免引入 Windows GDI。

[← 返回 Wiki 首页](./Home.zh-CN)
