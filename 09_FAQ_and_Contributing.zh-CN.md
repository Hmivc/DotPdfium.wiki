[Wiki 首页](./Home.zh-CN) | [English](./09_FAQ_and_Contributing) | 简体中文

# FAQ 与贡献

## 找不到 PDFium 原生库

确认最终运行目录包含当前操作系统与进程架构对应的文件，并确认进程实际架构。Windows x64 进程不能加载 x86 `pdfium.dll`。

## `BadImageFormatException`

通常是托管进程与原生库架构不一致，或文件并非当前平台的动态库。检查 RID、`PlatformTarget` 和发布输出。

## 内存占用持续增长

确保释放 `IPdfDocument`、`IPdfPage`、`PdfBitmap`、`Image` 和流；限制并发与渲染尺寸。GC 不能替代及时释放原生缓冲区。

## 密码 PDF 无法打开

核心 API 使用密码参数或 `PdfOpenOptions.Password` 配合 `PdfiumServices.DocumentFactory.Open(...)`。Avalonia 查看器通过 `PasswordRequired` 让宿主提供密码；WinForms 可使用 `PdfDocumentGdi.Load(...)` 的密码交互。

## 文本提取与画面不一致

PDF 可能缺少 Unicode 映射或使用自定义字体编码。渲染正常不代表一定能恢复原始字符。

## 贡献

- 源码修改放在 `src/`，核心测试放在 `test/DotPdfiumTests`。
- 平台/UI 改动同时运行对应项目测试。
- 原生句柄、并发、坐标或 ABI 修改必须附回归测试。
- PR 说明目标框架、操作系统、架构、PDFium 版本和复现样例。
- 不提交测试生成的 PDF/图像、`bin/`、`obj/` 或密钥文件。

[← 返回 Wiki 首页](./Home.zh-CN)
