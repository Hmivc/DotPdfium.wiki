[Wiki 首页](./Home.zh-CN) | [English](./02_Installation) | 简体中文

# 安装与引用

## NuGet

跨平台核心：

```powershell
dotnet add package DotPdfium
dotnet add package bblanchon.PDFium
```

Windows Image 渲染或打印：

```powershell
dotnet add package DotPdfium.Windows
dotnet add package bblanchon.PDFium
```

WinForms/Avalonia 查看器分别安装 `DotPdfiumViewer` 或 `AvaloniaDotPdfiumViewer`。如果发布包没有传递引入原生 PDFium，应用项目仍需显式添加它。

## 从源码引用

```xml
<ProjectReference Include="..\src\DotPdfium.Core\DotPdfium.Core.csproj" />
```

Windows 项目引用 `src/DotPdfium.Windows/DotPdfium.Windows.csproj`；该项目会引用核心项目。

## 原生运行时

- Windows：`pdfium.dll`
- Linux：`libpdfium.so`
- macOS：`libpdfium.dylib`

原生库必须匹配 RID 和进程架构，例如 `win-x64`、`linux-arm64`、`osx-arm64`。推荐使用带 `runtimes/<rid>/native/` 资产的 NuGet 包。发布后应检查最终输出目录，而不只是开发机的 `bin/`。

[← 返回 Wiki 首页](./Home.zh-CN)
