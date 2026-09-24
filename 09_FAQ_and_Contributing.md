[Wiki Home](./Home) | English | [简体中文](./09_FAQ_and_Contributing.zh-CN)

# FAQ and Contributing

## Cannot Find the PDFium Native Library

Confirm that the final run directory contains the file matching the current operating system and process architecture, and confirm the process's actual architecture. A Windows x64 process cannot load an x86 `pdfium.dll`.

## `BadImageFormatException`

Usually caused by a mismatch between the managed process and the native library architecture, or the file not being a dynamic library for the current platform. Check the RID, `PlatformTarget`, and the publish output.

## Continuously Growing Memory Usage

Make sure to dispose `PdfDocument`, `PdfPage`, `PdfBitmap`, `Image`, and streams; limit concurrency and render sizes. The GC cannot replace timely disposal of native buffers.

## Password-Protected PDF Cannot Be Opened

The core API uses a password parameter or `PdfOpenOptions.Password` with `PdfiumServices.DocumentFactory.Open(...)`. The Avalonia viewer uses `PasswordRequired` to let the host provide the password; WinForms can use `PdfiumServices.DocumentFactory.Open(path, options)`.

## Text Extraction Differs from Rendering

The PDF may lack a Unicode mapping or use custom font encoding. Successful rendering does not guarantee that the original characters can be recovered.

## Contributing

- Put source changes in `src/`, and core tests in `test/DotPdfiumTests`.
- Run the corresponding project tests for platform/UI changes.
- Changes to native handles, concurrency, coordinates, or ABI must include regression tests.
- PR descriptions should state the target framework, OS, architecture, PDFium version, and a reproduction sample.
- Do not commit test-generated PDFs/images, `bin/`, `obj/`, or key files.

[← Back to Wiki Home](./Home)
