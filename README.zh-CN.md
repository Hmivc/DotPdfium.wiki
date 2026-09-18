# DotPdfium 使用文档

本文档对应当前仓库结构与 API。代码位于 `src/`，测试位于 `test/`；WinForms 与 Avalonia 控件保留在各自目录。

## 组件选择

| 组件 | NuGet 包 | 用途 | 目标框架 |
| --- | --- | --- | --- |
| `DotPdfium.Core` | `DotPdfium` | 跨平台 PDF 加载、渲染流、文本、搜索和编辑 | net40、netstandard2.0、net5.0、net7.0、net8.0 |
| `DotPdfium.Windows` | `DotPdfium.Windows` | Windows GDI/Image 渲染与打印 | net40、net45、net5.0-windows、net8.0-windows |
| `PdfiumViewer` | `DotPdfiumViewer` | WinForms 查看控件 | Windows 桌面 |
| `AvaloniaPdfiumViewer` | `AvaloniaDotPdfiumViewer` | Avalonia 12 查看控件 | net8.0 |

## 目录

1. [项目概览](01_Overview.md)
2. [安装与引用](02_Installation.md)
3. [快速开始](03_QuickStart.md)
4. [渲染](04_Rendering.md)
5. [文本与搜索](05_TextAndSearch.md)
6. [编辑与 I/O](06_EditingAndIO.md)
7. [构建与测试](07_BuildAndTest.md)
8. [部署](08_Deployment.md)
9. [FAQ 与贡献](09_FAQ_and_Contributing.md)
10. [基于测试的示例](10_TestExamples.md)

各组件说明：[Core](../src/DotPdfium.Core/README.md) · [Windows](../src/DotPdfium.Windows/README.md) · [WinForms](../PdfiumViewer/PdfiumViewer/README.md) · [Avalonia](../Avalonia/AvaloniaPdfiumViewer/README.md)

> 所有组件都依赖 PDFium 原生库。NuGet 托管包不能替代与系统/架构匹配的 `pdfium.dll`、`libpdfium.so` 或 `libpdfium.dylib`。
