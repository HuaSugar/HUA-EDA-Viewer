# HUA 司瞰-EDA Viewer

**Windows x64 · v1.3.0 · 构建 1.3.0.8**

在本机查阅电路设计。按位号在 PCB 和原理图之间跳转，核对焊盘与网络，查看板层、孔位和三维装配。支持部分 Altium Designer、KiCad 设计，以及 Gerber、钻孔、STEP、线束等资料。具体格式、版本和限制见[用户指南](docs/eda-viewer/EDAViewer用户指南.md)。

**[下载 Windows 版](https://github.com/HuaSugar/HUA-EDA-Viewer/releases/latest)** · [开源许可](LICENSE)

## 第一次使用

1. 下载 `HUA-002-EDA-Viewer-v1.3.0-win-x64.zip` 并核对 SHA-256。程序未做数字签名。
2. 把整个 ZIP 解压到可写的新目录，保留随附 DLL。双击 `EDAViewer.exe`。运行环境需要 .NET Framework 4.8、Microsoft Edge WebView2 Runtime 和 WebGL 2。
3. 点「打开文件」，选择 `Examples/01-LimeSDR-USB.zip`。搜索 `IC8`，查看它在原理图中的分部，再从 PCB 按 `3` 查看三维。按 `F1` 查看快捷键。

只读查看，显示结果受源文件和模型完整性影响。生产前请用原始工程和设计工具复核。程序目录下的 `.tmp` 可能包含路径记录和缓存，分享时请使用原始发行包。

## 从源码构建

建议用 Windows x64、Node.js 24、npm、Git 和 Windows PowerShell 5.1。在干净的 Git 工作区根目录运行以下命令。

```powershell
npm ci
npm test
npm run build:eda -- --empty .tmp/EDAViewer.html
npm run desktop:eda
```

网页命令生成空白查看器。桌面命令需要 .NET Framework 64 位编译器，首次构建从 NuGet 获取指定版本的 WebView2 SDK 并核对摘要。输出目录和 ZIP 摘要见终端。脚本会记录源码提交和构建号，同一工作区拒绝覆盖已有构建。下载源码 ZIP 时，请先在解压目录初始化 Git 并提交源码，或直接克隆仓库。

基础包不含示例。制作含示例的发行包需使用 Python 3.10 或更新版本，按 [示例清单](apps/eda-viewer/tools/advanced.json) 从各上游仓库指定提交取得列出的文件，保持相对路径放在 `local/inputs/eda-viewer/eda-advanced/<revision>/` 下。运行 `python -B -X utf8 apps/eda-viewer/tools/release.py <基础包路径> <ZIP的SHA256> <EXE的SHA256>`。可选的命令行 STEP 转换依赖见 [requirements.txt](apps/shared/geometry/requirements.txt)。

## 许可与反馈

自研代码采用 [MIT](LICENSE)，版权归 HuaSugar。第三方组件和公开工程遵循各自许可，详见[组件清单](apps/eda-viewer/tools/license-files.json)和发行包内的 `Licenses`、`Docs/ThirdParty.txt`、`Examples/LICENSES.txt`。

开源交流可联系 HuaSugar27@gmail.com，其他反馈可联系 HuaSugar27@163.com。请使用合成样例复现问题，避免提交客户工程、日志、路径或凭据。

## English

HUA EDA Viewer is an offline, read-only schematic and PCB viewer for Windows x64. Extract the complete Windows archive and start `EDAViewer.exe`. Open a sample ZIP from `Examples`, search for a component and press `F1` for help. Support varies by format and version. Verify engineering decisions against the original design. The original code is MIT licensed. Bundled libraries and example designs retain their respective licenses.
