[Wiki 首页](./Home.zh-CN) | [English](./10_TestExamples) | 简体中文

# 基于仓库测试的示例与最佳实践

下面示例直接基于仓库中的单元测试（DotPdfiumTests），演示常见使用场景、边界条件和推荐做法。

1) 文档加载（路径 / 字节数组 / 流）

```csharp
using DotPdfium;
using DotPdfium.Abstractions;

// 从字节数组加载
var bytes = File.ReadAllBytes(TestHelper.GetResourcePath("about_blank.pdf"));
using (IPdfDocument doc = PdfiumServices.DocumentFactory.Open(bytes))
{
    Console.WriteLine($"PageCount={doc.PageCount}");
}

// 从路径加载
var path = Path.GetFullPath(TestHelper.GetResourcePath("about_blank.pdf"));
using (IPdfDocument doc = PdfiumServices.DocumentFactory.Open(path))
{
    // doc 可用
}

// 从 Stream 加载
using (var stream = new MemoryStream(File.ReadAllBytes(TestHelper.GetResourcePath("about_blank.pdf"))))
using (IPdfDocument doc = PdfiumServices.DocumentFactory.Open(stream))
{
}

// CreateEmpty
using (IPdfDocument doc = PdfiumServices.DocumentFactory.CreateEmpty())
{
    Debug.Assert(doc.PageCount == 0);
}
```

注意：对不存在路径或 null Stream 的调用，会抛出 ArgumentNullException/FileNotFoundException，务必捕获或在调用前验证参数。

2) 渲染示例（参考 RenderRegressionTests）

```csharp
using DotPdfium;
using DotPdfium.Abstractions;
using DotPdfium.Models;

using (IPdfDocument doc = PdfiumServices.DocumentFactory.Open(new MemoryStream(File.ReadAllBytes(TestHelper.GetResourcePath("annotation_highlight_long_content.pdf")))))
{
    for (int i = 0; i < doc.PageCount; i++)
    {
        // 使用 Page 上的 Render（返回 Image，Windows/GDI 环境基于 DotPdfium.Windows）
        using (var image = doc.Pages[i].Render(
            (int)doc.Pages[i].Width * 4 / 3,
            (int)doc.Pages[i].Height * 4 / 3,
            96, 96,
            PdfRotation.Rotate0,
            PdfRenderFlags.Annotations | PdfRenderFlags.CorrectFromDpi))
        {
            Console.WriteLine($"Rendered image {i}: {image.Width}x{image.Height}");
        }

        // 使用 RenderStream（跨平台、无 UI）
        using (var stream = doc.Pages[i].Renderer.RenderStream(
            (int)doc.Pages[i].Width * 4 / 3,
            (int)doc.Pages[i].Height * 4 / 3,
            96, 96,
            PdfRotation.Rotate0,
            PdfRenderFlags.Annotations | PdfRenderFlags.CorrectFromDpi))
        {
            Console.WriteLine($"Rendered stream length={stream.Length}");
        }
    }
}
```

3) RenderToBuffer 使用（获取原始 BGRA 数据）

```csharp
using DotPdfium;
using DotPdfium.Abstractions;
using DotPdfium.Models;

using (IPdfDocument doc = PdfiumServices.DocumentFactory.Open(TestHelper.GetResourcePath("viewer_ref.pdf")))
{
    int width = 320;
    int height = 240;
    int bufferSize = doc.Pages[0].Renderer.GetRenderBufferSize(width, height);
    byte[] buffer = new byte[bufferSize];

    var info = doc.Pages[0].Renderer.RenderToBuffer(buffer, width, height, PdfRotation.Rotate0, PdfRenderFlags.Annotations);
    Console.WriteLine($"Rendered: {info.Width}x{info.Height}, Stride={info.Stride}, Format={info.Format}, BytesWritten={info.BytesWritten}");
}
```

4) 裁剪渲染与维度检查

```csharp
using DotPdfium;
using DotPdfium.Abstractions;
using DotPdfium.Models;

using (IPdfDocument doc = PdfiumServices.DocumentFactory.Open(new MemoryStream(File.ReadAllBytes(TestHelper.GetResourcePath("annotation_highlight_long_content.pdf")))))
{
    using (var image = doc.Pages[0].Render(
        (int)doc.Pages[0].Width,
        (int)doc.Pages[0].Height,
        16, 283, 555, 316,
        0, 0,
        PdfRotation.Rotate0,
        PdfRenderFlags.None))
    {
        Debug.Assert(image.Width == 555);
        Debug.Assert(image.Height == 316);
    }
}
```

5) 旋转渲染的稳健性（不抛异常）

```csharp
using DotPdfium;
using DotPdfium.Abstractions;
using DotPdfium.Models;

using (IPdfDocument doc = PdfiumServices.DocumentFactory.Open(TestHelper.GetResourcePath("about_blank.pdf")))
{
    foreach (PdfRotation rotation in new[] { PdfRotation.Rotate0, PdfRotation.Rotate90, PdfRotation.Rotate180, PdfRotation.Rotate270 })
    {
        using (var img = doc.Pages[0].Render(100, 100, 72, 72, rotation, PdfRenderFlags.None))
        {
            Console.WriteLine($"Rotation {rotation}: image not null");
        }

        using (var s = doc.Pages[0].Renderer.RenderStream(100, 100, 72, 72, rotation, PdfRenderFlags.None))
        {
            Console.WriteLine($"Rotation {rotation}: stream length={s.Length}");
        }
    }
}
```

6) 文本搜索示例（参考 SearchRegressionTests）

```csharp
using DotPdfium;
using DotPdfium.Abstractions;
using DotPdfium.Models;

using (IPdfDocument doc = PdfiumServices.DocumentFactory.Open(new MemoryStream(File.ReadAllBytes(TestHelper.GetResourcePath("text_render_mode.pdf")))))
{
    // 搜索存在的文本
    var matches = doc.Search.Find("fill", new PdfSearchOptions { MatchCase = false, MatchWholeWord = false });
    Console.WriteLine($"Found matches for 'fill'");

    // 区分大小写
    var caseMatches = doc.Search.Find("fill", new PdfSearchOptions { MatchCase = true, MatchWholeWord = false });
    var upperMatches = doc.Search.Find("FILL", new PdfSearchOptions { MatchCase = true, MatchWholeWord = false });

    // 空字符串返回空集合
    var empty = doc.Search.Find("", new PdfSearchOptions { MatchCase = false, MatchWholeWord = false });
}
```

7) 资源与边界条件示例

```csharp
using DotPdfium;
using DotPdfium.Abstractions;

// Dispose 可重复调用
var doc2 = PdfiumServices.DocumentFactory.Open(new MemoryStream(File.ReadAllBytes(TestHelper.GetResourcePath("about_blank.pdf"))));
doc2.Dispose();
doc2.Dispose();

// 处理空或无效输入
try
{
    using (var doc3 = PdfiumServices.DocumentFactory.Open(new byte[0]))
    {
        Console.WriteLine($"Loaded empty bytes, PageCount={doc3.PageCount}");
    }
}
catch (Exception ex)
{
    Console.WriteLine($"Load(empty) threw: {ex.GetType().Name}");
}
```

8) 项目补充示例（创建 / 页面 / 文字 / 图片 / 导入 / 打印）

```csharp
// 创建并添加页面示例
using (IPdfDocument doc = PdfiumServices.DocumentFactory.CreateEmpty())
{
    var page = doc.Editor.AddPage(612, 792);
    Debug.Assert(page.Width == 612);
}

// 添加图片
using (IPdfDocument doc = PdfiumServices.DocumentFactory.CreateEmpty())
{
    var imagePath = "./test/DotPdfiumTests/resources/mona_lisa.jpg";
    var page = doc.Editor.AddPage(612, 792);
    using (var stream = new MemoryStream(File.ReadAllBytes(imagePath)))
    {
        page.Editor.AddImage(stream, 50, 100, 200, 200);
        page.Editor.GenerateContent();
    }
    doc.Save("./artifacts/AddImage.pdf");
}

// 导入页面与合并
using (IPdfDocument a = PdfiumServices.DocumentFactory.Open("docA.pdf"))
using (IPdfDocument b = PdfiumServices.DocumentFactory.Open("docB.pdf"))
{
    a.Editor.ImportPages(b, new int[] { 0 }, destinationIndex: -1);
    a.Save("merged.pdf");
}

// Windows 打印示例
using (IPdfDocument doc = PdfiumServices.DocumentFactory.Open("sample.pdf"))
{
    var printer = PdfPrintServices.CreateWindows(doc);
    printer.Print("Microsoft Print To PDF", new PdfPrintSettings { DocumentName = "Sample Print" });
}
```

[← 返回 Wiki 首页](./Home.zh-CN)
