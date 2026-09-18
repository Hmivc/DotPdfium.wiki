[Wiki 首页](./Home.zh-CN) | [English](./08_Deployment) | 简体中文

# 部署

## 原生库

发布输出必须包含当前 RID 对应的 PDFium：Windows 的 `pdfium.dll`、Linux 的 `libpdfium.so` 或 macOS 的 `libpdfium.dylib`。不要把不同架构文件混在同一搜索目录中。

```powershell
dotnet publish .\YourApp.csproj -c Release -r win-x64 --self-contained false
```

发布后从 `publish/` 目录实际启动一次，并检查原生库随包存在。单文件、裁剪和 NativeAOT 发布可能改变原生资产处理方式，升级发布配置后要重新验证。

## 平台选择

- 服务端/容器：引用 `DotPdfium`，使用 `RenderStream`/`RenderBitmap`。
- Windows 桌面：需要 `Image` 或打印时引用 `DotPdfium.Windows`。
- WinForms/Avalonia：再添加相应查看器包。

Linux 容器还可能需要字体与 C/C++ 运行库。使用非 root 用户时，确认应用目录和临时目录可读写。Windows 打印服务依赖已安装打印机及运行账户权限。

## 运行保障

- 限制并发渲染数和单页最大像素尺寸。
- 对不可信 PDF 设置文件大小、页数、执行时间和内存限制。
- 及时释放所有原生资源。
- 分发时遵循项目、PDFium、字体和其他第三方二进制的许可证。

[← 返回 Wiki 首页](./Home.zh-CN)
