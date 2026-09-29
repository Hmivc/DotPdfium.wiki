English | [简体中文](./Public-API-Index.zh-CN)

# Public API Master Index

This document summarizes all externally visible (`public` / `protected` / `protected internal`) types of the project and provides navigation.

## Assembly: AvaloniaPdfiumViewer

### Namespace: `AvaloniaPdfiumViewer`

| Type Name | Type Kind | Inheritance / Implements | Source File |
| --- | --- | --- | --- |
| `AvaloniaPdfViewerCursorMode` | `enum` | `-` | [`PdfViewerCursorMode.cs:L4`](Avalonia/AvaloniaPdfiumViewer/PdfViewerCursorMode.cs#L4) |
| `AvaloniaPdfViewerZoomMode` | `enum` | `-` | [`PdfViewerZoomMode.cs:L6`](Avalonia/AvaloniaPdfiumViewer/PdfViewerZoomMode.cs#L6) |
| `IPdfOverlay` | `interface` | `-` | [`IPdfOverlay.cs:L10`](Avalonia/AvaloniaPdfiumViewer/IPdfOverlay.cs#L10) |
| `IPdfPrintService` | `interface` | `-` | [`IPdfPrintService.cs:L12`](Avalonia/AvaloniaPdfiumViewer/IPdfPrintService.cs#L12) |
| `PdfBookmarkNode` | `class` | `INotifyPropertyChanged` | [`PdfBookmarkNode.cs:L15`](Avalonia/AvaloniaPdfiumViewer/PdfBookmarkNode.cs#L15) |
| `PdfLinkClickedEventArgs` | `class` | `EventArgs` | [`PdfLinkClickedEventArgs.cs:L9`](Avalonia/AvaloniaPdfiumViewer/PdfLinkClickedEventArgs.cs#L9) |
| `PdfMouseWheelMode` | `enum` | `-` | [`PdfMouseWheelMode.cs:L4`](Avalonia/AvaloniaPdfiumViewer/PdfMouseWheelMode.cs#L4) |
| `PdfOverlayRenderContext` | `class` | `-` | [`PdfOverlayRenderContext.cs:L11`](Avalonia/AvaloniaPdfiumViewer/PdfOverlayRenderContext.cs#L11) |
| `PdfPageView` | `class` | `Control` | [`PdfPageView.cs:L13`](Avalonia/AvaloniaPdfiumViewer/PdfPageView.cs#L13) |
| `PdfPageViewModel` | `class` | `INotifyPropertyChanged, IDisposable` | [`PdfPageViewModel.cs:L15`](Avalonia/AvaloniaPdfiumViewer/PdfPageViewModel.cs#L15) |
| `PdfPasswordRequiredEventArgs` | `class` | `EventArgs` | [`PdfPasswordRequiredEventArgs.cs:L8`](Avalonia/AvaloniaPdfiumViewer/PdfPasswordRequiredEventArgs.cs#L8) |
| `PdfPointerEventArgs` | `class` | `EventArgs` | [`PdfPointerEventArgs.cs:L10`](Avalonia/AvaloniaPdfiumViewer/PdfPointerEventArgs.cs#L10) |
| `PdfPrintOptions` | `class` | `-` | [`PdfPrintOptions.cs:L8`](Avalonia/AvaloniaPdfiumViewer/PdfPrintOptions.cs#L8) |
| `PdfPrintServices` | `class` | `-` | [`PdfPrintServices.cs:L7`](Avalonia/AvaloniaPdfiumViewer/Printing/PdfPrintServices.cs#L7) |
| `PdfRectangleOverlay` | `class` | `IPdfOverlay` | [`PdfRectangleOverlay.cs:L11`](Avalonia/AvaloniaPdfiumViewer/PdfRectangleOverlay.cs#L11) |
| `PdfRegionSelectedEventArgs` | `class` | `EventArgs` | [`PdfRegionSelectedEventArgs.cs:L9`](Avalonia/AvaloniaPdfiumViewer/PdfRegionSelectedEventArgs.cs#L9) |
| `PdfSelectionOverlay` | `class` | `IPdfOverlay` | [`PdfSelectionOverlay.cs:L14`](Avalonia/AvaloniaPdfiumViewer/PdfSelectionOverlay.cs#L14) |
| `PdfViewer` | `class` | `TemplatedControl, IDisposable, INotifyPropertyChanged` | [`PdfViewer.cs:L28`](Avalonia/AvaloniaPdfiumViewer/PdfViewer.cs#L28) |
| `PrintFailedEventArgs` | `class` | `EventArgs` | [`PrintFailedEventArgs.cs:L6`](Avalonia/AvaloniaPdfiumViewer/PrintFailedEventArgs.cs#L6) |

## Assembly: DotPdfium.Core

### Namespace: `DotPdfium`

| Type Name | Type Kind | Inheritance / Implements | Source File |
| --- | --- | --- | --- |
| `PdfDocumentFactory` | `class` | `-` | [`PdfDocumentFactory.cs:L8`](src/DotPdfium.Core/PdfDocumentFactory.cs#L8) |
| `PdfiumApiLevel` | `enum` | `-` | [`PdfiumConfiguration.cs:L79`](src/DotPdfium.Core/PdfiumConfiguration.cs#L79) |
| `PdfiumConfiguration` | `class` | `-` | [`PdfiumConfiguration.cs:L15`](src/DotPdfium.Core/PdfiumConfiguration.cs#L15) |
| `PdfiumResolveEventArgs` | `class` | `EventArgs` | [`PdfiumResolveEventHandler.cs:L12`](src/DotPdfium.Core/Native/PdfiumResolveEventHandler.cs#L12) |
| `PdfiumResolveEventHandler` | `delegate` | `-` | [`PdfiumResolveEventHandler.cs:L29`](src/DotPdfium.Core/Native/PdfiumResolveEventHandler.cs#L29) |
| `PdfiumServices` | `class` | `-` | [`PdfiumServices.cs:L8`](src/DotPdfium.Core/PdfiumServices.cs#L8) |
| `PdfPrintMode` | `enum` | `-` | [`PdfPrintMode.cs:L12`](src/DotPdfium.Core/Models/PdfPrintMode.cs#L12) |

### Namespace: `DotPdfium.Abstractions`

| Type Name | Type Kind | Inheritance / Implements | Source File |
| --- | --- | --- | --- |
| `IPdfAnnotation` | `interface` | `IDisposable` | [`IPdfAnnotation.cs:L9`](src/DotPdfium.Core/Abstractions/IPdfAnnotation.cs#L9) |
| `IPdfAnnotationCollection` | `interface` | `IEnumerable<IPdfAnnotation>, IDisposable` | [`IPdfAnnotationCollection.cs:L10`](src/DotPdfium.Core/Abstractions/IPdfAnnotationCollection.cs#L10) |
| `IPdfAttachment` | `interface` | `-` | [`IPdfAttachment.cs:L8`](src/DotPdfium.Core/Abstractions/IPdfAttachment.cs#L8) |
| `IPdfAttachmentCollection` | `interface` | `IEnumerable<IPdfAttachment>` | [`IPdfAttachmentCollection.cs:L8`](src/DotPdfium.Core/Abstractions/IPdfAttachmentCollection.cs#L8) |
| `IPdfBookmark` | `interface` | `-` | [`IPdfBookmark.cs:L9`](src/DotPdfium.Core/Abstractions/IPdfBookmark.cs#L9) |
| `IPdfBookmarkCollection` | `interface` | `IEnumerable<IPdfBookmark>` | [`IPdfBookmark.cs:L30`](src/DotPdfium.Core/Abstractions/IPdfBookmark.cs#L30) |
| `IPdfDocument` | `interface` | `IDisposable` | [`IPdfDocument.cs:L10`](src/DotPdfium.Core/Abstractions/IPdfDocument.cs#L10) |
| `IPdfDocumentEditor` | `interface` | `-` | [`IPdfDocumentEditor.cs:L10`](src/DotPdfium.Core/Abstractions/IPdfDocumentEditor.cs#L10) |
| `IPdfDocumentFactory` | `interface` | `-` | [`IPdfDocumentFactory.cs:L10`](src/DotPdfium.Core/Abstractions/IPdfDocumentFactory.cs#L10) |
| `IPdfDocumentOperations` | `interface` | `-` | [`IPdfDocumentOperations.cs:L9`](src/DotPdfium.Core/Abstractions/IPdfDocumentOperations.cs#L9) |
| `IPdfFont` | `interface` | `IDisposable` | [`IPdfFont.cs:L8`](src/DotPdfium.Core/Abstractions/IPdfFont.cs#L8) |
| `IPdfFontService` | `interface` | `-` | [`IPdfFontService.cs:L9`](src/DotPdfium.Core/Abstractions/IPdfFontService.cs#L9) |
| `IPdfForm` | `interface` | `-` | [`IPdfForm.cs:L8`](src/DotPdfium.Core/Abstractions/IPdfForm.cs#L8) |
| `IPdfFormField` | `interface` | `-` | [`IPdfFormField.cs:L9`](src/DotPdfium.Core/Abstractions/IPdfFormField.cs#L9) |
| `IPdfMetadata` | `interface` | `-` | [`IPdfMetadata.cs:L9`](src/DotPdfium.Core/Abstractions/IPdfMetadata.cs#L9) |
| `IPdfPage` | `interface` | `IDisposable` | [`IPdfPage.cs:L11`](src/DotPdfium.Core/Abstractions/IPdfPage.cs#L11) |
| `IPdfPageCollection` | `interface` | `IEnumerable<IPdfPage>` | [`IPdfPageCollection.cs:L8`](src/DotPdfium.Core/Abstractions/IPdfPageCollection.cs#L8) |
| `IPdfPageEditor` | `interface` | `-` | [`IPdfPageEditor.cs:L10`](src/DotPdfium.Core/Abstractions/IPdfPageEditor.cs#L10) |
| `IPdfPageLink` | `interface` | `-` | [`IPdfPageLink.cs:L8`](src/DotPdfium.Core/Abstractions/IPdfPageLink.cs#L8) |
| `IPdfPageObject` | `interface` | `IDisposable` | [`IPdfPageObject.cs:L10`](src/DotPdfium.Core/Abstractions/IPdfPageObject.cs#L10) |
| `IPdfPageRenderer` | `interface` | `-` | [`IPdfPageRenderer.cs:L10`](src/DotPdfium.Core/Abstractions/IPdfPageRenderer.cs#L10) |
| `IPdfSearchResult` | `interface` | `-` | [`IPdfSearchResult.cs:L8`](src/DotPdfium.Core/Abstractions/IPdfSearchResult.cs#L8) |
| `IPdfSearchService` | `interface` | `-` | [`IPdfSearchService.cs:L9`](src/DotPdfium.Core/Abstractions/IPdfSearchService.cs#L9) |
| `IPdfTextPage` | `interface` | `-` | [`IPdfTextPage.cs:L8`](src/DotPdfium.Core/Abstractions/IPdfTextPage.cs#L8) |

### Namespace: `DotPdfium.Exceptions`

| Type Name | Type Kind | Inheritance / Implements | Source File |
| --- | --- | --- | --- |
| `PdfCorruptException` | `class` | `PdfException` | [`PdfCorruptException.cs:L9`](src/DotPdfium.Core/Exceptions/PdfCorruptException.cs#L9) |
| `PdfErrorCode` | `enum` | `-` | [`PdfErrorCode.cs:L6`](src/DotPdfium.Core/Exceptions/PdfErrorCode.cs#L6) |
| `PdfException` | `class` | `Exception` | [`PdfException.cs:L11`](src/DotPdfium.Core/Exceptions/PdfException.cs#L11) |
| `PdfInvalidPasswordException` | `class` | `PdfException` | [`PdfInvalidPasswordException.cs:L9`](src/DotPdfium.Core/Exceptions/PdfInvalidPasswordException.cs#L9) |
| `PdfPasswordRequiredException` | `class` | `PdfException` | [`PdfPasswordRequiredException.cs:L9`](src/DotPdfium.Core/Exceptions/PdfPasswordRequiredException.cs#L9) |
| `PdfUnsupportedFeatureException` | `class` | `PdfException` | [`PdfUnsupportedFeatureException.cs:L9`](src/DotPdfium.Core/Exceptions/PdfUnsupportedFeatureException.cs#L9) |

### Namespace: `DotPdfium.Extensions`

| Type Name | Type Kind | Inheritance / Implements | Source File |
| --- | --- | --- | --- |
| `CharacterSetExtension` | `class` | `-` | [`CharacterSetExtension.cs:L10`](src/DotPdfium.Core/Extensions/CharacterSetExtension.cs#L10) |
| `FontCharacterInfo` | `class` | `-` | [`TrueTypeFontSubsetter.cs:L1111`](src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L1111) |
| `PdfPageExtensions` | `class` | `-` | [`PdfPageExtensions.cs:L11`](src/DotPdfium.Core/Extensions/PdfPageExtensions.cs#L11) |
| `TrueTypeFontSubsetter` | `class` | `-` | [`TrueTypeFontSubsetter.cs:L14`](src/DotPdfium.Core/Extensions/TrueTypeFontSubsetter.cs#L14) |

### Namespace: `DotPdfium.Models`

| Type Name | Type Kind | Inheritance / Implements | Source File |
| --- | --- | --- | --- |
| `PageCharacterInformation` | `struct` | `-` | [`PageCharacterInformation.cs:L7`](src/DotPdfium.Core/Models/PageCharacterInformation.cs#L7) |
| `PageCharacterPosition` | `struct` | `-` | [`PageCharacterPosition.cs:L8`](src/DotPdfium.Core/Models/PageCharacterPosition.cs#L8) |
| `PdfAnnotationType` | `enum` | `-` | [`PdfAnnotationType.cs:L6`](src/DotPdfium.Core/Models/PdfAnnotationType.cs#L6) |
| `PdfAnnotFlag` | `enum` | `-` | [`PdfAnnotFlag.cs:L8`](src/DotPdfium.Core/Models/PdfAnnotFlag.cs#L8) |
| `PdfColor` | `struct` | `IEquatable<PdfColor>` | [`PdfColor.cs:L8`](src/DotPdfium.Core/Models/PdfColor.cs#L8) |
| `PdfFileidType` | `enum` | `-` | [`PdfFileidType.cs:L6`](src/DotPdfium.Core/Models/PdfFileidType.cs#L6) |
| `PdfFitMode` | `enum` | `-` | [`PdfFitMode.cs:L6`](src/DotPdfium.Core/Models/PdfFitMode.cs#L6) |
| `PdfFontDescriptorFlags` | `enum` | `-` | [`PdfFontDescriptorFlags.cs:L11`](src/DotPdfium.Core/Models/PdfFontDescriptorFlags.cs#L11) |
| `PdfFontType` | `enum` | `-` | [`PdfFontType.cs:L6`](src/DotPdfium.Core/Models/PdfFontType.cs#L6) |
| `PdfFormFieldType` | `enum` | `-` | [`PdfFormFieldType.cs:L6`](src/DotPdfium.Core/Models/PdfFormFieldType.cs#L6) |
| `PdfOpenOptions` | `class` | `-` | [`PdfOpenOptions.cs:L8`](src/DotPdfium.Core/Models/PdfOpenOptions.cs#L8) |
| `PdfPageLink` | `class` | `IPdfPageLink` | [`PdfPageLink.cs:L8`](src/DotPdfium.Core/Models/PdfPageLink.cs#L8) |
| `PdfPageObjectType` | `enum` | `-` | [`PdfPageObjectType.cs:L6`](src/DotPdfium.Core/Models/PdfPageObjectType.cs#L6) |
| `PdfPagePoint` | `struct` | `IEquatable<PdfPagePoint>` | [`PdfPagePoint.cs:L8`](src/DotPdfium.Core/Models/PdfPagePoint.cs#L8) |
| `PdfPageRectangle` | `struct` | `IEquatable<PdfPageRectangle>` | [`PdfPageRectangle.cs:L8`](src/DotPdfium.Core/Models/PdfPageRectangle.cs#L8) |
| `PdfPageTransform` | `class` | `-` | [`PdfPageTransform.cs:L9`](src/DotPdfium.Core/Models/PdfPageTransform.cs#L9) |
| `PdfPixelFormat` | `enum` | `-` | [`PdfPixelFormat.cs:L6`](src/DotPdfium.Core/Models/PdfPixelFormat.cs#L6) |
| `PdfPoint` | `struct` | `IEquatable<PdfPoint>` | [`PdfPoint.cs:L8`](src/DotPdfium.Core/Models/PdfPoint.cs#L8) |
| `PdfRectangle` | `struct` | `IEquatable<PdfRectangle>` | [`PdfRectangle.cs:L8`](src/DotPdfium.Core/Models/PdfRectangle.cs#L8) |
| `PdfRenderBufferInfo` | `struct` | `-` | [`PdfRenderBufferInfo.cs:L6`](src/DotPdfium.Core/Models/PdfRenderBufferInfo.cs#L6) |
| `PdfRenderFlags` | `enum` | `-` | [`PdfRenderFlags.cs:L8`](src/DotPdfium.Core/Models/PdfRenderFlags.cs#L8) |
| `PdfRenderLayout` | `struct` | `-` | [`PdfRenderLayout.cs:L8`](src/DotPdfium.Core/Models/PdfRenderLayout.cs#L8) |
| `PdfRenderOptions` | `class` | `-` | [`PdfRenderOptions.cs:L6`](src/DotPdfium.Core/Models/PdfRenderOptions.cs#L6) |
| `PdfRotation` | `enum` | `-` | [`PdfRotation.cs:L6`](src/DotPdfium.Core/Models/PdfRotation.cs#L6) |
| `PdfSaveFlags` | `enum` | `-` | [`PdfSaveFlags.cs:L8`](src/DotPdfium.Core/Models/PdfSaveFlags.cs#L8) |
| `PdfSearchMatch` | `class` | `IPdfSearchResult` | [`PdfSearchMatch.cs:L8`](src/DotPdfium.Core/Models/PdfSearchMatch.cs#L8) |
| `PdfSearchOptions` | `class` | `-` | [`PdfSearchMatch.cs:L65`](src/DotPdfium.Core/Models/PdfSearchMatch.cs#L65) |
| `PdfSize` | `struct` | `IEquatable<PdfSize>` | [`PdfSize.cs:L8`](src/DotPdfium.Core/Models/PdfSize.cs#L8) |
| `PdfTextRenderingMode` | `enum` | `-` | [`PdfTextRenderingMode.cs:L11`](src/DotPdfium.Core/Models/PdfTextRenderingMode.cs#L11) |
| `PdfTextSpan` | `struct` | `IEquatable<PdfTextSpan>` | [`PdfTextSpan.cs:L8`](src/DotPdfium.Core/Models/PdfTextSpan.cs#L8) |

## Assembly: DotPdfium.Windows

### Namespace: `DotPdfium`

| Type Name | Type Kind | Inheritance / Implements | Source File |
| --- | --- | --- | --- |
| `PdfPrinter` | `class` | `-` | [`PdfPrinter.cs:L16`](src/DotPdfium.Windows/PdfPrinter.cs#L16) |
| `PdfPrintMultiplePages` | `class` | `-` | [`PdfPrintMultiplePages.cs:L9`](src/DotPdfium.Windows/PdfPrintMultiplePages.cs#L9) |
| `PdfPrintSettings` | `class` | `-` | [`PdfPrintSettings.cs:L8`](src/DotPdfium.Windows/PdfPrintSettings.cs#L8) |
| `WindowsRenderExtensions` | `class` | `-` | [`WindowsRenderExtensions.cs:L26`](src/DotPdfium.Windows/Rendering/WindowsRenderExtensions.cs#L26) |

### Namespace: `DotPdfium.Printing`

| Type Name | Type Kind | Inheritance / Implements | Source File |
| --- | --- | --- | --- |
| `IPdfPrintService` | `interface` | `-` | [`IPdfPrintService.cs:L10`](src/DotPdfium.Windows/Printing/IPdfPrintService.cs#L10) |

## Assembly: PdfiumViewer

### Namespace: `PdfiumViewer`

| Type Name | Type Kind | Inheritance / Implements | Source File |
| --- | --- | --- | --- |
| `AnnotMarker` | `class` | `IPdfMarker` | [`AnnotMarker.cs:L12`](PdfiumViewer/PdfiumViewer/AnnotMarker.cs#L12) |
| `Clipboard` | `class` | `-` | [`Clipboard.cs:L11`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L11) |
| `ClipboardFormat` | `class` | `-` | [`Clipboard.cs:L96`](PdfiumViewer/PdfiumViewer/Clipboard.cs#L96) |
| `CustomScrollControl` | `class` | `Control` | [`CustomScrollControl.cs:L19`](PdfiumViewer/PdfiumViewer/CustomScrollControl.cs#L19) |
| `DeleBoundedCut` | `delegate` | `-` | [`PdfRenderer.cs:L54`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L54) |
| `DeleBoundedText` | `delegate` | `-` | [`PdfRenderer.cs:L33`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L33) |
| `DelePdfPoint` | `delegate` | `-` | [`PdfRenderer.cs:L43`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L43) |
| `HitTest` | `enum` | `-` | [`HitTest.cs:L6`](PdfiumViewer/PdfiumViewer/HitTest.cs#L6) |
| `IPdfMarker` | `interface` | `-` | [`IPdfMarker.cs:L11`](PdfiumViewer/PdfiumViewer/IPdfMarker.cs#L11) |
| `LinkClickEventArgs` | `class` | `HandledEventArgs` | [`LinkClickEventHandler.cs:L11`](PdfiumViewer/PdfiumViewer/LinkClickEventHandler.cs#L11) |
| `LinkClickEventHandler` | `delegate` | `-` | [`LinkClickEventHandler.cs:L33`](PdfiumViewer/PdfiumViewer/LinkClickEventHandler.cs#L33) |
| `MouseWheelMode` | `enum` | `-` | [`MouseWheelMode.cs:L12`](PdfiumViewer/PdfiumViewer/MouseWheelMode.cs#L12) |
| `PanningZoomingScrollControl` | `class` | `CustomScrollControl` | [`PanningZoomingScrollControl.cs:L15`](PdfiumViewer/PdfiumViewer/PanningZoomingScrollControl.cs#L15) |
| `PasswordForm` | `class` | `Form` | [`PasswordForm.cs:L14`](PdfiumViewer/PdfiumViewer/PasswordForm.cs#L14) |
| `PdfDocumentGdi` | `class` | `-` | [`PdfDocumentGdi.cs:L13`](PdfiumViewer/PdfiumViewer/PdfDocumentGdi.cs#L13) |
| `PdfMarker` | `class` | `IPdfMarker` | [`PdfMarker.cs:L15`](PdfiumViewer/PdfiumViewer/PdfMarker.cs#L15) |
| `PdfMarkerCollection` | `class` | `Collection<IPdfMarker>` | [`PdfMarkerCollection.cs:L13`](PdfiumViewer/PdfiumViewer/PdfMarkerCollection.cs#L13) |
| `PdfOperate` | `enum` | `-` | [`PdfOperate.cs:L11`](PdfiumViewer/PdfiumViewer/PdfOperate.cs#L11) |
| `PdfRenderer` | `class` | `PanningZoomingScrollControl` | [`PdfRenderer.cs:L21`](PdfiumViewer/PdfiumViewer/PdfRenderer.cs#L21) |
| `PdfSearchManager` | `class` | `-` | [`PdfSearchManager.cs:L13`](PdfiumViewer/PdfiumViewer/PdfSearchManager.cs#L13) |
| `PdfViewer` | `class` | `UserControl` | [`PdfViewer.cs:L16`](PdfiumViewer/PdfiumViewer/PdfViewer.cs#L16) |
| `RECT` | `struct` | `-` | [`RECT.cs:L9`](PdfiumViewer/PdfiumViewer/RECT.cs#L9) |
| `ResourceHelper` | `class` | `-` | [`ResourceHelper.cs:L13`](PdfiumViewer/PdfiumViewer/ResourceHelper.cs#L13) |
| `ScrollAction` | `enum` | `-` | [`ScrollAction.cs:L12`](PdfiumViewer/PdfiumViewer/ScrollAction.cs#L12) |
| `ScrollInfo` | `class` | `-` | [`SCROLLINFO.cs:L8`](PdfiumViewer/PdfiumViewer/SCROLLINFO.cs#L8) |
| `SetCursorEventArgs` | `class` | `EventArgs` | [`SetCursorEventHandler.cs:L14`](PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs#L14) |
| `SetCursorEventHandler` | `delegate` | `-` | [`SetCursorEventHandler.cs:L48`](PdfiumViewer/PdfiumViewer/SetCursorEventHandler.cs#L48) |
| `WinFormsPdfViewerCursorMode` | `enum` | `-` | [`PdfViewerCursorMode.cs:L10`](PdfiumViewer/PdfiumViewer/PdfViewerCursorMode.cs#L10) |
| `WinFormsPdfViewerZoomMode` | `enum` | `-` | [`PdfViewerZoomMode.cs:L8`](PdfiumViewer/PdfiumViewer/PdfViewerZoomMode.cs#L8) |

### Namespace: `PdfiumViewer.UControl`

| Type Name | Type Kind | Inheritance / Implements | Source File |
| --- | --- | --- | --- |
| `DeleChangeTextFont` | `delegate` | `-` | [`TextEditTool.cs:L22`](PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs#L22) |
| `DeleModifyTextFont` | `delegate` | `-` | [`TextEditor.cs:L36`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L36) |
| `PositionEnum` | `enum` | `-` | [`TextEditor.cs:L243`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L243) |
| `TextBoxOperate` | `enum` | `-` | [`TextEditor.cs:L12`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L12) |
| `TextEditor` | `class` | `TextBox` | [`TextEditor.cs:L27`](PdfiumViewer/PdfiumViewer/UControl/TextEditor.cs#L27) |
| `TextEditTool` | `class` | `Form` | [`TextEditTool.cs:L15`](PdfiumViewer/PdfiumViewer/UControl/TextEditTool.cs#L15) |

