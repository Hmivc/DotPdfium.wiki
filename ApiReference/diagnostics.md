# 架构与 API 诊断报告 (Diagnostics Report)

## 一、解析与扫描状态

✅ **所有 C# 源码文件均已正常解析，没有无法解析的项目或语法树文件。**

## 二、缺失 XML 文档的公共 API

共有 **45** 个公共类型和 **751** 个公共成员缺失 XML 注释。

### 缺失 XML 注释的类型清单

- `DotPdfium.Extensions.CharacterSetExtension` (`DotPdfium.Core`, [`src/DotPdfium.Core/Extensions/CharacterSetExtension.cs:L7`](src/DotPdfium.Core/Extensions/CharacterSetExtension.cs#L7))
- `DotPdfium.Extensions.PdfPageExtensions` (`DotPdfium.Core`, [`src/DotPdfium.Core/Extensions/PdfPageExtensions.cs:L8`](src/DotPdfium.Core/Extensions/PdfPageExtensions.cs#L8))
- `DotPdfium.Extensions.FontCharacterInfo` (`DotPdfium.Core`, [`src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs:L960`](src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L960))
- `DotPdfium.Models.PdfFontDescriptorFlags` (`DotPdfium.Core`, [`src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs:L8`](src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L8))
- `DotPdfium.Models.PdfTextRenderingMode` (`DotPdfium.Core`, [`src/DotPdfium.Core/Models/PdfTextRenderingMode.cs:L8`](src/DotPdfium.Core/Models/PdfTextRenderingMode.cs#L8))
- `DotPdfium.PdfiumResolveEventArgs` (`DotPdfium.Core`, [`src/DotPdfium.Core/Native/PdfiumResolveEventHandler.cs:L9`](src/DotPdfium.Core/Native/PdfiumResolveEventHandler.cs#L9))
- `DotPdfium.PdfiumResolveEventHandler` (`DotPdfium.Core`, [`src/DotPdfium.Core/Native/PdfiumResolveEventHandler.cs:L15`](src/DotPdfium.Core/Native/PdfiumResolveEventHandler.cs#L15))
- `DotPdfium.PdfPrinter` (`DotPdfium.Windows`, [`src/DotPdfium.Windows/PdfPrinter.cs:L13`](src/DotPdfium.Windows/PdfPrinter.cs#L13))
- `DotPdfium.WindowsRenderExtensions` (`DotPdfium.Windows`, [`src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs:L23`](src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L23))
- `PdfiumViewer.AnnotMarker` (`PdfiumViewer`, [`PdfiumViewer/PdfiumViewer/AnnotMarker.cs:L9`](PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L9))
- `PdfiumViewer.Clipboard` (`PdfiumViewer`, [`PdfiumViewer/PdfiumViewer/Clipboard.cs:L8`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L8))
- `PdfiumViewer.ClipboardFormat` (`PdfiumViewer`, [`PdfiumViewer/PdfiumViewer/Clipboard.cs:L61`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L61))
- `PdfiumViewer.CustomScrollControl` (`PdfiumViewer`, [`PdfiumViewer/PdfiumViewer/CustomScrollControl.cs:L16`](PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L16))
- `PdfiumViewer.HitTest` (`PdfiumViewer`, [`PdfiumViewer/PdfiumViewer/HitTest.cs:L3`](PdfiumViewer/PdfiumViewer/HitTest.cs#L3))
- `PdfiumViewer.LinkClickEventArgs` (`PdfiumViewer`, [`PdfiumViewer/PdfiumViewer/LinkClickEventHandler.cs:L8`](PdfiumViewer/PdfiumViewer/LinkClickEventHandler.cs#L8))
- `PdfiumViewer.LinkClickEventHandler` (`PdfiumViewer`, [`PdfiumViewer/PdfiumViewer/LinkClickEventHandler.cs:L21`](PdfiumViewer/PdfiumViewer/LinkClickEventHandler.cs#L21))
- `PdfiumViewer.MouseWheelMode` (`PdfiumViewer`, [`PdfiumViewer/PdfiumViewer/MouseWheelMode.cs:L9`](PdfiumViewer/PdfiumViewer/MouseWheelMode.cs#L9))
- `PdfiumViewer.PanningZoomingScrollControl` (`PdfiumViewer`, [`PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs:L12`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L12))
- `PdfiumViewer.PasswordForm` (`PdfiumViewer`, [`PdfiumViewer/PdfiumViewer/PasswordForm.cs:L11`](PdfiumViewer/PdfiumViewer/PasswordForm.cs#L11))
- `PdfiumViewer.PdfMarker` (`PdfiumViewer`, [`PdfiumViewer/PdfiumViewer/PdfMarker.cs:L12`](PdfiumViewer/PdfiumViewer/PdfMarker.cs#L12))
- `PdfiumViewer.PdfMarkerCollection` (`PdfiumViewer`, [`PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs:L10`](PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs#L10))
- `PdfiumViewer.PdfOperate` (`PdfiumViewer`, [`PdfiumViewer/PdfiumViewer/PdfOperate.cs:L8`](PdfiumViewer/PdfiumViewer/PdfOperate.cs#L8))
- `PdfiumViewer.DeleBoundedText` (`PdfiumViewer`, [`PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L23`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L23))
- `PdfiumViewer.DelePdfPoint` (`PdfiumViewer`, [`PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L26`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L26))
- `PdfiumViewer.DeleBoundedCut` (`PdfiumViewer`, [`PdfiumViewer/PdfiumViewer/PdfRenderer.cs:L29`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L29))
- `PdfiumViewer.WinFormsPdfViewerCursorMode` (`PdfiumViewer`, [`PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs:L7`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L7))
- `PdfiumViewer.WinFormsPdfViewerZoomMode` (`PdfiumViewer`, [`PdfiumViewer/PdfiumViewer/PdfViewerZoomMode.cs:L5`](PdfiumViewer/PdfiumViewer/PdfViewerZoomMode.cs#L5))
- `PdfiumViewer.RECT` (`PdfiumViewer`, [`PdfiumViewer/PdfiumViewer/RECT.cs:L6`](PdfiumViewer/PdfiumViewer/RECT.cs#L6))
- `PdfiumViewer.ResourceHelper` (`PdfiumViewer`, [`PdfiumViewer/PdfiumViewer/ResourceHelper.cs:L10`](PdfiumViewer/PdfiumViewer/ResourceHelper.cs#L10))
- `PdfiumViewer.ScrollAction` (`PdfiumViewer`, [`PdfiumViewer/PdfiumViewer/ScrollAction.cs:L9`](PdfiumViewer/PdfiumViewer/ScrollAction.cs#L9))
- `PdfiumViewer.ScrollInfo` (`PdfiumViewer`, [`PdfiumViewer/PdfiumViewer/SCROLLINFO.cs:L5`](PdfiumViewer/PdfiumViewer/SCROLLINFO.cs#L5))
- `PdfiumViewer.SetCursorEventArgs` (`PdfiumViewer`, [`PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs:L11`](PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs#L11))
- `PdfiumViewer.SetCursorEventHandler` (`PdfiumViewer`, [`PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs:L26`](PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs#L26))
- `PdfiumViewer.UControl.TextBoxOperate` (`PdfiumViewer`, [`PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs:L9`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L9))
- `PdfiumViewer.UControl.DeleModifyTextFont` (`PdfiumViewer`, [`PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs:L18`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L18))
- `PdfiumViewer.UControl.TextEditor` (`PdfiumViewer`, [`PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs:L15`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L15))
- `PdfiumViewer.UControl.PositionEnum` (`PdfiumViewer`, [`PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs:L181`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L181))
- `PdfiumViewer.UControl.DeleChangeTextFont` (`PdfiumViewer`, [`PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs:L14`](PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs#L14))
- `PdfiumViewer.UControl.TextEditTool` (`PdfiumViewer`, [`PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs:L12`](PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs#L12))
- `AvaloniaPdfiumViewer.PdfMouseWheelMode` (`AvaloniaPdfiumViewer`, [`Avalonia/AvaloniaPdfiumViewer/PdfMouseWheelMode.cs:L4`](Avalonia/AvaloniaPdfiumViewer/PdfMouseWheelMode.cs#L4))
- `AvaloniaPdfiumViewer.PdfPageView` (`AvaloniaPdfiumViewer`, [`Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs:L10`](Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L10))
- `AvaloniaPdfiumViewer.PdfPageViewModel` (`AvaloniaPdfiumViewer`, [`Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs:L12`](Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs#L12))
- `AvaloniaPdfiumViewer.PdfViewer` (`AvaloniaPdfiumViewer`, [`Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs:L25`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L25))
- `AvaloniaPdfiumViewer.AvaloniaPdfViewerCursorMode` (`AvaloniaPdfiumViewer`, [`Avalonia/AvaloniaPdfiumViewer/PdfViewerCursorMode.cs:L4`](Avalonia/AvaloniaPdfiumViewer/PdfViewerCursorMode.cs#L4))
- `AvaloniaPdfiumViewer.AvaloniaPdfViewerZoomMode` (`AvaloniaPdfiumViewer`, [`Avalonia/AvaloniaPdfiumViewer/PdfViewerZoomMode.cs:L3`](Avalonia/AvaloniaPdfiumViewer/PdfViewerZoomMode.cs#L3))

## 三、架构泄漏与规则检查报告

根据 `AGENTS.md` 的架构纯净度要求，检查结果如下：

⚠️ **共发现 3 处疑似架构泄漏问题**：

| 程序集 | 声明 | 问题类型 | 详细说明 | 源码位置 |
| --- | --- | --- | --- | --- |
| `PdfiumViewer` | `PdfiumViewer.Clipboard.OpenClipboard` | `IntPtr/UIntPtr Native Handle Leak` | Public member 'OpenClipboard' exposes native pointer handle in declaration: '[DllImport("User32")]
        public static extern bool OpenClipboard(IntPtr hWndNewOwner)' | [`Clipboard.cs:L10`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L10) |
| `PdfiumViewer` | `PdfiumViewer.Clipboard.GetClipboardData` | `IntPtr/UIntPtr Native Handle Leak` | Public member 'GetClipboardData' exposes native pointer handle in declaration: '[DllImport("User32")]
        public static extern IntPtr GetClipboardData(int uFormat)' | [`Clipboard.cs:L22`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L22) |
| `PdfiumViewer` | `PdfiumViewer.Clipboard.SetClipboardData` | `IntPtr/UIntPtr Native Handle Leak` | Public member 'SetClipboardData' exposes native pointer handle in declaration: '[DllImport("User32", CharSet = CharSet.Unicode)]
        public static extern IntPtr SetClipboardData(int uFormat, IntPtr hMem)' | [`Clipboard.cs:L25`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L25) |
