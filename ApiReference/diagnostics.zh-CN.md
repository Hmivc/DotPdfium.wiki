[English](./diagnostics) | 简体中文

# 架构与 API 诊断报告 (Diagnostics Report)

## 一、解析与扫描状态

✅ **所有 C# 源码文件均已正常解析，没有无法解析的项目或语法树文件。**

## 二、缺失 XML 文档的公共 API

共有 **0** 个公共类型和 **0** 个公共成员缺失 XML 注释。

## 三、架构泄漏与规则检查报告

根据 `AGENTS.md` 的架构纯净度要求，检查结果如下：

⚠️ **共发现 3 处疑似架构泄漏问题**：

| 程序集 | 声明 | 问题类型 | 详细说明 | 源码位置 |
| --- | --- | --- | --- | --- |
| `PdfiumViewer` | `PdfiumViewer.Clipboard.OpenClipboard` | `IntPtr/UIntPtr Native Handle Leak` | Public member 'OpenClipboard' exposes native pointer handle in declaration: '[DllImport("User32")]
        public static extern bool OpenClipboard(IntPtr hWndNewOwner)' | [`Clipboard.cs:L18`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L18) |
| `PdfiumViewer` | `PdfiumViewer.Clipboard.GetClipboardData` | `IntPtr/UIntPtr Native Handle Leak` | Public member 'GetClipboardData' exposes native pointer handle in declaration: '[DllImport("User32")]
        public static extern IntPtr GetClipboardData(int uFormat)' | [`Clipboard.cs:L48`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L48) |
| `PdfiumViewer` | `PdfiumViewer.Clipboard.SetClipboardData` | `IntPtr/UIntPtr Native Handle Leak` | Public member 'SetClipboardData' exposes native pointer handle in declaration: '[DllImport("User32", CharSet = CharSet.Unicode)]
        public static extern IntPtr SetClipboardData(int uFormat, IntPtr hMem)' | [`Clipboard.cs:L57`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L57) |
