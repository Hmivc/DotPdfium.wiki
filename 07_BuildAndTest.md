[Wiki Home](./Home) | English | [简体中文](./07_BuildAndTest.zh-CN)

# Build and Test

Run from the repository root:

```powershell
dotnet restore .\DotPdfium.sln
dotnet build .\DotPdfium.sln -c Release
```

To validate only the modern core target frameworks:

```powershell
dotnet build .\src\DotPdfium.Core\DotPdfium.Core.csproj -c Release -f net8.0
dotnet build .\src\DotPdfium.Windows\DotPdfium.Windows.csproj -c Release -f net8.0-windows
```

Run the core tests:

```powershell
dotnet test .\test\DotPdfiumTests\DotPdfiumTests.csproj -c Release
```

Avalonia control tests:

```powershell
dotnet test .\Avalonia\AvaloniaPdfiumViewer.Tests\AvaloniaPdfiumViewer.Tests.csproj -c Release
```

`DotPdfiumTests` currently targets .NET Framework 4.8 and requires Windows/MSBuild with the corresponding targeting pack. Tests also need a loadable PDFium native library; architecture-dependent tests should use separate x86, x64/arm64 jobs.

Test resources are located in `test/DotPdfiumTests/resources`; do not commit test-generated artifacts as documentation example files.

[← Back to Wiki Home](./Home)
