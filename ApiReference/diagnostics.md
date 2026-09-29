English | [简体中文](./diagnostics.zh-CN)

# Architecture & API Diagnostics Report (Diagnostics Report)

## 1. Parsing & Scan Status

✅ **All C# source files were parsed successfully; there is no unparsable project or syntax tree file.**

## 2. Public APIs Missing XML Documentation

There are **0** public types and **0** public members missing XML comments.

## 3. Architecture Leak & Rule Check Report

According to the architecture purity requirements of `AGENTS.md`, the check results are as follows:

⚠️ **Found 3 suspected architecture leak issues**:

| Assembly | Declaration | Issue Type | Details | Source Location |
| --- | --- | --- | --- | --- |
| `PdfiumViewer` | `PdfiumViewer.Clipboard.OpenClipboard` | `IntPtr/UIntPtr Native Handle Leak` | Public member 'OpenClipboard' exposes native pointer handle in declaration: '[DllImport("User32")]
        public static extern bool OpenClipboard(IntPtr hWndNewOwner)' | [`Clipboard.cs:L18`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L18) |
| `PdfiumViewer` | `PdfiumViewer.Clipboard.GetClipboardData` | `IntPtr/UIntPtr Native Handle Leak` | Public member 'GetClipboardData' exposes native pointer handle in declaration: '[DllImport("User32")]
        public static extern IntPtr GetClipboardData(int uFormat)' | [`Clipboard.cs:L48`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L48) |
| `PdfiumViewer` | `PdfiumViewer.Clipboard.SetClipboardData` | `IntPtr/UIntPtr Native Handle Leak` | Public member 'SetClipboardData' exposes native pointer handle in declaration: '[DllImport("User32", CharSet = CharSet.Unicode)]
        public static extern IntPtr SetClipboardData(int uFormat, IntPtr hMem)' | [`Clipboard.cs:L57`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L57) |
