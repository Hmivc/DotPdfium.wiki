# DotPdfium API / 函数声明清单

---
* **生成时间**：2026-09-29T09:05:56+08:00
* **Git Commit**：`378dff9b9ed6c7e21ac1beca650df4eba7fde5be`
* **源码根目录**：`D:\NaLong\一些有用的Demo\pdf\PdfiumViewer\Pdfium.Net\DotPdfium`
---

## 一、项目与扫描范围

本次 API 扫描覆盖以下 4 个生产代码项目：
1. **`DotPdfium.Core`** (`src/DotPdfium.Core`) — 跨平台核心接口与文档模型
2. **`DotPdfium.Windows`** (`src/DotPdfium.Windows`) — Windows GDI/Printing 扩展
3. **`PdfiumViewer`** (`PdfiumViewer/PdfiumViewer`) — WinForms PDF 查看器控件
4. **`AvaloniaPdfiumViewer`** (`Avalonia/AvaloniaPdfiumViewer`) — Avalonia 跨平台/Windows 控件

### 排除规则
- 自动排除 `bin`, `obj`, `.git`, `packages` 目录
- 自动排除测试项目及测试代码（`DotPdfium.PublicApiTests`, `DotPdfiumTests`, `DotPdfium.TestNet8`, `AvaloniaPdfiumViewer.Tests`）
- 自动排除 Sample/Demo 项目（`AvaloniaPdfiumViewer.Demo`, `PdfiumViewer.Demo`, `PdfiumViewer.WPFDemo`）
- 自动排除自动生成代码（`*.g.cs`, `*.g.i.cs`, `*.designer.cs`, `AssemblyInfo.cs`）

## 二、API 统计数据摘要

| 指标类别 | 统计数值 |
| --- | --- |
| **项目程序集数** | 4 |
| **总类型数 (Types)** | 375 |
| **外部可见类型 (Public Types)** | 131 |
| **内部实现类型 (Internal Types)** | 244 |
| **外部可见成员数 (Public Members)** | 932 |
| **内部实现成员数 (Internal Members)** | 3443 |
| **缺少 XML 注释的公共 API 数量** | 796 |
| **架构泄漏警告数 (Leak Warnings)** | 3 |

## 三、程序集 API 导航

- 📘 [**外部公共 API 总索引 (Public-API-Index.md)**](Public-API-Index.md)
- 🟢 [**DotPdfium.Core 公共 API**](DotPdfium.Core.md)
- 🪟 [**DotPdfium.Windows 公共 API (Windows 专属)**](DotPdfium.Windows.md)
- 🖼️ [**PdfiumViewer 公共 API (WinForms)**](PdfiumViewer.md)
- 🎨 [**AvaloniaPdfiumViewer 公共 API (Avalonia 多目标)**](AvaloniaPdfiumViewer.md)
- 🔒 [**内部实现 API 索引 (Internal-API-Index.md)**](Internal-API-Index.md)
- 🩺 [**架构与诊断报告 (diagnostics.md)**](diagnostics.md)

## 四、结构化数据文件

- 📄 [`api-index.json`](api-index.json) — 包含全部类型与成员声明的结构化 JSON，供 AI 和工具检索
- 📊 [`api-summary.json`](api-summary.json) — 详细的 API 维度与数量统计 JSON
