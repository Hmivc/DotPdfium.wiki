[Wiki Home](./Home) | English | [简体中文](./08_Deployment.zh-CN)

# Deployment

## Native Library

The published output must include the PDFium matching the current RID: `pdfium.dll` on Windows, `libpdfium.so` on Linux, or `libpdfium.dylib` on macOS. Do not mix files of different architectures in the same search directory.

```powershell
dotnet publish .\YourApp.csproj -c Release -r win-x64 --self-contained false
```

After publishing, actually launch once from the `publish/` directory and verify the native library ships with the package. Single-file, trimming, and NativeAOT publishing may change how native assets are handled; re-verify after upgrading the publish configuration.

## Platform Selection

- Server/container: reference `DotPdfium` and use `RenderStream`/`RenderBitmap`.
- Windows desktop: reference `DotPdfium.Windows` when `Image` or printing is needed.
- WinForms/Avalonia: additionally add the corresponding viewer package.

Linux containers may also need fonts and the C/C++ runtime. When using a non-root user, confirm the application directory and temp directory are readable and writable. The Windows printing service depends on installed printers and the running account's permissions.

## Operational Assurance

- Limit concurrent render count and the maximum pixel size of a single page.
- Set file size, page count, execution time, and memory limits for untrusted PDFs.
- Dispose all native resources promptly.
- When distributing, comply with the licenses of the project, PDFium, fonts, and other third-party binaries.

[← Back to Wiki Home](./Home)
