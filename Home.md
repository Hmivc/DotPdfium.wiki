English | [简体中文](./Home.zh-CN)

# DotPdfium Usage Documentation

This documentation corresponds to the current repository structure and API. Code is located in `src/`, tests in `test/`; the WinForms and Avalonia controls are kept in their respective directories.

## Component Selection

| Component | NuGet Package | Purpose | Target Frameworks |
| --- | --- | --- | --- |
| `DotPdfium.Core` | `DotPdfium` | Cross-platform PDF loading, render streams, text, search, and editing | net40, netstandard2.0, net5.0, net7.0, net8.0 |
| `DotPdfium.Windows` | `DotPdfium.Windows` | Windows GDI/Image rendering and printing | net40, net45, net5.0-windows, net8.0-windows |
| `PdfiumViewer` | `DotPdfiumViewer` | WinForms viewer control | Windows desktop |
| `AvaloniaPdfiumViewer` | `AvaloniaDotPdfiumViewer` | Avalonia 12 viewer control | net8.0 |

## Table of Contents

1. [Project Overview](./01_Overview)
2. [Installation and References](./02_Installation)
3. [Quick Start](./03_QuickStart)
4. [Rendering](./04_Rendering)
5. [Text and Search](./05_TextAndSearch)
6. [Editing and I/O](./06_EditingAndIO)
7. [Build and Test](./07_BuildAndTest)
8. [Deployment](./08_Deployment)
9. [FAQ and Contributing](./09_FAQ_and_Contributing)
10. [Test-Based Examples](./10_TestExamples)

## API Reference

- [API Reference Overview](./README)
- [Public API Master Index](./Public-API-Index)
- [DotPdfium.Core Public API](./DotPdfium.Core)
- [DotPdfium.Windows Public API (Windows)](./DotPdfium.Windows)
- [PdfiumViewer Public API (WinForms)](./PdfiumViewer)
- [AvaloniaPdfiumViewer Public API](./AvaloniaPdfiumViewer)
- [Internal Implementation API Index](./Internal-API-Index)
- [Architecture & Diagnostics Report](./diagnostics)
- Structured data: [`api-index.json`](./ApiReference/api-index.json) / [`api-summary.json`](./ApiReference/api-summary.json)

> All components depend on the PDFium native library. A NuGet-hosted package cannot replace the `pdfium.dll`, `libpdfium.so`, or `libpdfium.dylib` that matches the system/architecture.
