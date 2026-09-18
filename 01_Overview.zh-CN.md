[Wiki 首页](./Home.zh-CN) | [English](./01_Overview) | 简体中文

# 项目概览

DotPdfium 是 PDFium 的 .NET 封装。当前架构把跨平台文档能力、Windows 平台能力和 UI 控件分开，以减少 UI/平台依赖进入核心层。

```text
DotPdfium.Core
└─ DotPdfium.Windows
   ├─ PdfiumViewer (WinForms)
   └─ AvaloniaPdfiumViewer (Avalonia 12)
```

`DotPdfium.Core` 支持路径、字节、流加载，页面渲染，文本与搜索，书签、链接、附件、表单、注释、签名，以及新建、保存、页面导入和编辑。

`DotPdfium.Windows` 提供 `System.Drawing.Image`/HDC 渲染和 Windows 打印。两个查看器分别提供 WinForms 与 Avalonia UI。

## 设计约束

- PDFium 原生库必须匹配操作系统和进程架构。
- 同一 `PdfDocument` 不应被多个线程并发调用；直接使用核心 API 时由调用方同步。
- 原生句柄包装对象实现 `IDisposable`，应使用 `using`。
- 页面索引从 0 开始；PDF 页面尺寸通常以 point（1/72 英寸）表示。

[← 返回 Wiki 首页](./Home.zh-CN)
