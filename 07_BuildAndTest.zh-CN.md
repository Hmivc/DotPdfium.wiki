[Wiki 首页](./Home.zh-CN) | [English](./07_BuildAndTest) | 简体中文

# 构建与测试

在仓库根目录执行：

```powershell
dotnet restore .\DotPdfium.sln
dotnet build .\DotPdfium.sln -c Release
```

只验证现代核心目标框架：

```powershell
dotnet build .\src\DotPdfium.Core\DotPdfium.Core.csproj -c Release -f net8.0
dotnet build .\src\DotPdfium.Windows\DotPdfium.Windows.csproj -c Release -f net8.0-windows
```

运行核心测试：

```powershell
dotnet test .\test\DotPdfiumTests\DotPdfiumTests.csproj -c Release
```

Avalonia 控件测试：

```powershell
dotnet test .\Avalonia\AvaloniaPdfiumViewer.Tests\AvaloniaPdfiumViewer.Tests.csproj -c Release
```

`DotPdfiumTests` 当前目标为 .NET Framework 4.8，需要 Windows/MSBuild 与相应 targeting pack。测试还需要可加载的 PDFium 原生库；架构相关测试应分别使用 x86、x64/arm64 job。

测试资源位于 `test/DotPdfiumTests/resources`，测试生成物不要提交为文档示例文件。

[← 返回 Wiki 首页](./Home.zh-CN)
