English | [简体中文](./README.zh-CN)

# DotPdfium API / Declaration Reference


## 1. Projects and Scan Scope

This API scan covers the following 4 production code projects:
1. **`DotPdfium.Core`** (`src/DotPdfium.Core`) — cross-platform core interfaces and document model
2. **`DotPdfium.Windows`** (`src/DotPdfium.Windows`) — Windows GDI/Printing extensions
3. **`PdfiumViewer`** (`PdfiumViewer/PdfiumViewer`) — WinForms PDF viewer control
4. **`AvaloniaPdfiumViewer`** (`Avalonia/AvaloniaPdfiumViewer`) — Avalonia cross-platform / Windows control

### Exclusion Rules
- Automatically excludes the `bin`, `obj`, `.git` and `packages` directories
- Automatically excludes test projects and test code (`DotPdfium.PublicApiTests`, `DotPdfiumTests`, `DotPdfium.TestNet8`, `AvaloniaPdfiumViewer.Tests`)
- Automatically excludes Sample/Demo projects (`AvaloniaPdfiumViewer.Demo`, `PdfiumViewer.Demo`, `PdfiumViewer.WPFDemo`)
- Automatically excludes generated code (`*.g.cs`, `*.g.i.cs`, `*.designer.cs`, `AssemblyInfo.cs`)

## 2. API Statistics Summary

| Metric | Value |
| --- | --- |
| **Project assemblies** | 4 |
| **Total types (Types)** | 374 |
| **Externally visible types (Public Types)** | 130 |
| **Internal implementation types (Internal Types)** | 244 |
| **Externally visible members (Public Members)** | 931 |
| **Internal implementation members (Internal Members)** | 3443 |
| **Public APIs missing XML comments** | 0 |
| **Architecture leak warnings (Leak Warnings)** | 3 |

## 3. Assembly API Navigation

- 📘 [**Public API Master Index (Public-API-Index.md)**](Public-API-Index.md)
- 🟢 [**DotPdfium.Core Public API**](DotPdfium.Core.md)
- 🪟 [**DotPdfium.Windows Public API (Windows only)**](DotPdfium.Windows.md)
- 🖼️ [**PdfiumViewer Public API (WinForms)**](PdfiumViewer.md)
- 🎨 [**AvaloniaPdfiumViewer Public API (Avalonia multi-target)**](AvaloniaPdfiumViewer.md)
- 🔒 [**Internal Implementation API Index (Internal-API-Index.md)**](Internal-API-Index.md)
- 🩺 [**Architecture & Diagnostics Report (diagnostics.md)**](diagnostics.md)

## 4. Structured Data Files

- 📄 [`api-index.json`](api-index.json) — Structured JSON containing all type and member declarations, for AI and tool retrieval
- 📊 [`api-summary.json`](api-summary.json) — Detailed API dimension and count statistics JSON
