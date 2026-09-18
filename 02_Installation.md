[Wiki Home](./Home) | English | [简体中文](./02_Installation.zh-CN)

# Installation and References

## NuGet

Cross-platform core:

```powershell
dotnet add package DotPdfium
dotnet add package bblanchon.PDFium
```

Windows Image rendering or printing:

```powershell
dotnet add package DotPdfium.Windows
dotnet add package bblanchon.PDFium
```

Install `DotPdfiumViewer` or `AvaloniaDotPdfiumViewer` for the WinForms/Avalonia viewer respectively. If the published package does not transitively include the native PDFium, the application project still needs to add it explicitly.

## Reference from Source

```xml
<ProjectReference Include="..\src\DotPdfium.Core\DotPdfium.Core.csproj" />
```

Windows projects reference `src/DotPdfium.Windows/DotPdfium.Windows.csproj`; that project references the core project.

## Native Runtime

- Windows: `pdfium.dll`
- Linux: `libpdfium.so`
- macOS: `libpdfium.dylib`

The native library must match the RID and process architecture, e.g. `win-x64`, `linux-arm64`, `osx-arm64`. It is recommended to use a NuGet package that ships `runtimes/<rid>/native/` assets. After publishing, verify the final output directory rather than only the development machine's `bin/`.

[← Back to Wiki Home](./Home)
