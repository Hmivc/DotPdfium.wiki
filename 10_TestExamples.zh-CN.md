[Wiki 首页](./Home.zh-CN) | [English](./10_TestExamples) | 简体中文

# 基于仓库测试的示例与最佳实践

下面示例直接基于仓库中的单元测试（DotPdfiumTests），演示常见使用场景、边界条件和推荐做法。

1) 文档加载（路径 / 字节数组 / 流）

```csharp
// 从字节数组加载
var bytes = File.ReadAllBytes(TestHelper.GetResourcePath("about_blank.pdf"));
using (var doc = PdfDocument.Load(bytes))
{
    Console.WriteLine($"PageCount={doc.PageCount}");
}

// 从路径加载
var path = Path.GetFullPath(TestHelper.GetResourcePath("about_blank.pdf"));
using (var doc = PdfDocument.Load(path))
{
    // doc 可用
}

// 从 Stream 加载
using (var stream = new MemoryStream(File.ReadAllBytes(TestHelper.GetResourcePath("about_blank.pdf"))))
using (var doc = PdfDocument.Load(stream))
{
}

// CreateNew
using (var doc = PdfDocument.CreateNew())
{
    Debug.Assert(doc.PageCount == 0);
}
```

注意：对不存在路径或 null Stream 的调用，会抛出 ArgumentNullException，务必捕获或在调用前验证参数。

2) 渲染示例（参考 RenderRegressionTests）

```csharp
using (var doc = PdfDocument.Load(new MemoryStream(File.ReadAllBytes(TestHelper.GetResourcePath("annotation_highlight_long_content.pdf")))))
{
    for (int i = 0; i < doc.PageCount; i++)
    {
        // 使用 Page 上的 Render（返回 Image，桌面/NETFRAMEWORK 环境）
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
        using (var stream = doc.Pages[i].RenderStream(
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

3) RenderBitmap 使用（获取原始 BGRA 数据）

```csharp
using (var doc = PdfDocument.Load(TestHelper.GetResourcePath("viewer_ref.pdf")))
using (var bitmap = doc.Pages[0].RenderBitmap(320, 240, PdfRotation.Rotate0, PdfRenderFlags.Annotations))
{
    Console.WriteLine($"Bitmap: {bitmap.Width}x{bitmap.Height}, Stride={bitmap.Stride}, Format={bitmap.Format}");
    // 访问像素指针示例（注意：操作本机指针需小心）
    IntPtr scan0 = bitmap.Scan0;
    if (scan0 != IntPtr.Zero)
    {
        // 例如将 BGRA 数据复制到托管数组
        int bytes = bitmap.Stride * bitmap.Height;
        byte[] pixels = new byte[bytes];
        System.Runtime.InteropServices.Marshal.Copy(scan0, pixels, 0, bytes);
    }
}
```

4) 裁剪渲染与维度检查

```csharp
using (var doc = PdfDocument.Load(new MemoryStream(File.ReadAllBytes(TestHelper.GetResourcePath("annotation_highlight_long_content.pdf")))))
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
using (var doc = PdfDocument.Load(TestHelper.GetResourcePath("about_blank.pdf")))
{
    foreach (PdfRotation rotation in new[] { PdfRotation.Rotate0, PdfRotation.Rotate90, PdfRotation.Rotate180, PdfRotation.Rotate270 })
    {
        using (var img = doc.Pages[0].Render(100, 100, 72, 72, rotation, PdfRenderFlags.None))
        {
            Console.WriteLine($"Rotation {rotation}: image not null");
        }

        using (var s = doc.Pages[0].RenderStream(100, 100, 72, 72, rotation, PdfRenderFlags.None))
        {
            Console.WriteLine($"Rotation {rotation}: stream length={s.Length}");
        }
    }
}
```

6) 文本搜索示例（参考 SearchRegressionTests）

```csharp
using (var doc = PdfDocument.Load(new MemoryStream(File.ReadAllBytes(TestHelper.GetResourcePath("text_render_mode.pdf")))))
{
    // 搜索存在的文本
    var matches = doc.SearchProvider.Search("fill", matchCase: false, wholeWord: false);
    Console.WriteLine($"Found {matches.Items.Count} matches for 'fill'");

    // 区分大小写
    var caseMatches = doc.SearchProvider.Search("fill", matchCase: true, wholeWord: false);
    var upperMatches = doc.SearchProvider.Search("FILL", matchCase: true, wholeWord: false);
    Console.WriteLine($"caseMatches={caseMatches.Items.Count}, upperMatches={upperMatches.Items.Count}");

    // 空字符串返回空集合
    var empty = doc.SearchProvider.Search("", matchCase: false, wholeWord: false);
    Debug.Assert(empty.Items.Count == 0);
}
```

7) 资源与边界条件示例

```csharp
// Dispose 可重复调用
var doc2 = PdfDocument.Load(new MemoryStream(File.ReadAllBytes(TestHelper.GetResourcePath("about_blank.pdf"))));
((IDisposable)doc2).Dispose();
((IDisposable)doc2).Dispose();

// 处理空或无效输入（测试允许抛出或返回 IsNull）
try
{
    using (var doc3 = PdfDocument.Load(new byte[0]))
    {
        Console.WriteLine($"Loaded empty bytes, IsNull={doc3.IsNull}");
    }
}
catch (Exception ex)
{
    Console.WriteLine($"Load(empty) threw: {ex.GetType().Name}");
}
```

8) 项目补充示例（更多功能：创建/字体/文字/水印/图片/导出/拆分/合并/签名/打印）

下面列出仓库说明中提供的更多实用示例，直接可复制到项目中运行：

// 创建并添加页面示例
```csharp
using (var doc = PdfDocument.CreateNew())
{
    doc.Pages.Add(612, 792);
    Debug.Assert(doc.Pages[0].Width == 612);
}
```

// 添加并使用字体示例
```csharp
using (var doc = PdfDocument.CreateNew())
{
    var fontPath = @"c:\Windows\fonts\simhei.ttf";
    byte[] fontData = File.ReadAllBytes(fontPath);
    var font = doc.TextLoadFont(fontData, fontData.Length, PdfFontTypes.TrueType, true);
}
```

// 添加图片（Image 与 Stream 两种方式）
```csharp
using (var doc = PdfDocument.CreateNew())
{
    var imagePath = "./test/DotPdfiumTests/resources/mona_lisa.jpg";
    var page = doc.Pages.Add(612, 792);
    using (var stream = new MemoryStream(File.ReadAllBytes(imagePath)))
    {
        page.AddImage(stream, 50, 100);
    }
    doc.Save("./artifacts/AddImage.pdf");
}
```

// 导出每页为图片（示例）
```csharp
var pathPdf = "./test/DotPdfiumTests/resources/annotation_highlight_long_content.pdf";
using (var doc = PdfDocument.Load(new MemoryStream(File.ReadAllBytes(pathPdf))))
for (int i = 0; i < doc.PageCount; i++)
{
    using (var stream = doc.RenderStream(i, (int)doc.Pages[i].Width * 4 / 3, (int)doc.Pages[i].Height * 4 / 3, 96 * 2, 96 * 2, PdfRenderFlags.Annotations | PdfRenderFlags.CorrectFromDpi))
    {
        var bitmap = SKBitmap.Decode(stream);
        var image = SKImage.FromBitmap(bitmap);
        using (var fs = new FileStream(Path.Combine("out", $"{i}.png"), FileMode.Create))
        {
            image.Encode(SKEncodedImageFormat.Png, 100).SaveTo(fs);
        }
    }
}
```

// 局部裁剪渲染示例
```csharp
using (var doc = PdfDocument.Load(new MemoryStream(File.ReadAllBytes(pathPdf))))
for (int i = 0; i < doc.PageCount; i++)
{
    using (var s = doc.Pages[i].RenderStream((int)doc.Pages[i].Width, (int)doc.Pages[i].Height, 16, 283, 555, 316, 0, 0, PdfRotation.Rotate0, PdfRenderFlags.None))
    {
        // s 为裁剪区域图像流
    }
}
```

// 导出缩略图
```csharp
var pathThumb = "./test/DotPdfiumTests/resources/simple_thumbnail.pdf";
using (var doc = PdfDocument.Load(new MemoryStream(File.ReadAllBytes(pathThumb))))
{
    for (int i = 0; i < doc.PageCount; i++)
    {
        var thumb = doc.Pages[i].RenderThumbnail();
        Debug.Assert(thumb != null);
    }
}
```

// 拆分、合并、插入、替换示例
```csharp
using (var doc = PdfDocument.Load(new MemoryStream(File.ReadAllBytes(pathPdf))))
{
    // 拆分每页
    for (int i = 0; i < doc.PageCount; i++)
    {
        var single = doc.GetPage(i);
        Debug.Assert(single.PageCount == 1);
    }
}

// 合并
using (var a = PdfDocument.Load(new MemoryStream(File.ReadAllBytes(pathPdf))))
using (var b = PdfDocument.Load(new MemoryStream(File.ReadAllBytes(pathPdf))))
{
    a.MergePage(b);
}

// 插入/替换
using (var d = PdfDocument.Load(new MemoryStream(File.ReadAllBytes(pathPdf))))
using (var s = PdfDocument.Load(new MemoryStream(File.ReadAllBytes(pathPdf))))
{
    d.ImportPage(s, 1);
    d.DeletePage(1);
    d.ImportPage(s, 1);
}
```

// 签名与字符信息
```csharp
using (var doc = PdfDocument.Load(new MemoryStream(File.ReadAllBytes("./test/DotPdfiumTests/resources/signature_reason.pdf"))))
{
    var len = doc.GetSignatureCount();
    for (int i = 0; i < len; i++)
    {
        var sign = doc.GetSignatureObject(i);
        var enc = sign.GetSubFilter();
        var contents = sign.GetContents();
        var reason = sign.GetReason();
    }
}

using (var doc = PdfDocument.Load(new MemoryStream(File.ReadAllBytes("./test/DotPdfiumTests/resources/fontText.pdf"))))
{
    var infos = doc.Pages[0].GetCharacterInformation();
}

// 打印示例
var printer = new PdfPrinter("Microsoft Print To PDF");
printer.Print(fileName, documentName: "with name");

如何使用这些示例

- 在开发时参考这些代码片段作为集成测试或示例程序。
- 如果你希望把其中任意示例转成完整的小型 demo 项目（控制台或 WinForms/Avalonia），我可以为你生成完整项目文件与 Program.cs。

[← 返回 Wiki 首页](./Home.zh-CN)
