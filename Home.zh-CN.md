[English](./Home) | 简体中文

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

1. [项目概览](./01_Overview.zh-CN)
2. [安装与引用](./02_Installation.zh-CN)
3. [快速开始](./03_QuickStart.zh-CN)
4. [渲染](./04_Rendering.zh-CN)
5. [文本与搜索](./05_TextAndSearch.zh-CN)
6. [编辑与输入输出](./06_EditingAndIO.zh-CN)
7. [构建与测试](./07_BuildAndTest.zh-CN)
8. [部署](./08_Deployment.zh-CN)
9. [常见问题与贡献](./09_FAQ_and_Contributing.zh-CN)
10. [基于测试的示例](./10_TestExamples.zh-CN)

## API 参考

- [API 参考总览](./ApiReference/README.zh-CN)
- [外部公共 API 总索引](./ApiReference/Public-API-Index.zh-CN)
- [DotPdfium.Core 公共 API](./ApiReference/DotPdfium.Core.zh-CN)
- [DotPdfium.Windows 公共 API (Windows)](./ApiReference/DotPdfium.Windows.zh-CN)
- [PdfiumViewer 公共 API (WinForms)](./ApiReference/PdfiumViewer.zh-CN)
- [AvaloniaPdfiumViewer 公共 API](./ApiReference/AvaloniaPdfiumViewer.zh-CN)
- [内部实现 API 索引](./ApiReference/Internal-API-Index.zh-CN)
- [架构与诊断报告](./ApiReference/diagnostics.zh-CN)
- 结构化数据：[`api-index.json`](./ApiReference/api-index.json) / [`api-summary.json`](./ApiReference/api-summary.json)

> 所有组件都依赖 PDFium 原生库。NuGet 托管包不能替代与系统/架构匹配的 `pdfium.dll`、`libpdfium.so` 或 `libpdfium.dylib`。
