# HUA 司瞰-EDA 浏览器 / HUA EDA Viewer

**v1.3.0 · Windows x64 · 构建 / Build 1.3.0.8 · MIT**

离线查看原理图、PCB、三维装配和制造资料。按位号在原理图和电路板之间跳转，核对焊盘与网络。支持七种界面语言。

View schematics, PCB layouts, 3D assemblies and fabrication data offline. Cross-probe components by reference designator to check pads and nets. The interface is available in seven languages.

## 下载 / Downloads

[GitHub 发布页 / GitHub release](https://github.com/HuaSugar/HUA-EDA-Viewer/releases/tag/v1.3.0) · [GitCode 发布页 / GitCode release](https://gitcode.com/smallmoons/HUA-EDA-Viewer/releases/v1.3.0)

| 文件 / File | 用途 / Purpose |
| --- | --- |
| `HUA-002-EDA-Viewer-v1.3.0-win-x64.zip` | Windows 程序和五套示例 / Windows app and five sample projects |
| `HUA-EDA-Viewer-v1.3.0-source.zip` | 完整源码与测试 / Full source and tests |
| `SHA256SUMS.txt` | 下载校验 / Download checksums |

程序未做数字签名。运行前请核对 Windows ZIP 的 SHA-256。

The executable is unsigned. Verify the Windows ZIP before running it.

```text
a4d248addaf606e0b79034621e23a0e9f9a590187acbc722c3e860ae5c6eaf6b
```

## 快速上手 / Quick start

完整解压 Windows 包，保留随附的 DLL，双击 `EDAViewer.exe`。需要 .NET Framework 4.8、Microsoft Edge WebView2 Runtime 和 WebGL 2。

Extract the entire Windows ZIP, keep the DLLs beside `EDAViewer.exe` and double-click the executable. You need .NET Framework 4.8, Microsoft Edge WebView2 Runtime and WebGL 2.

打开 `Examples/01-LimeSDR-USB.zip`，搜索 `IC8`。在 PCB 视图中按 `3` 查看三维装配，按 `F1` 查看指南。

Open `Examples/01-LimeSDR-USB.zip` and search for `IC8`. In the PCB view, press `3` to see the 3D assembly or `F1` for help.

此版本的程序窗口仍显示旧名 `HUA 司瞰-EDA Viewer`。

The window title in this build still uses the earlier name, `HUA 司瞰-EDA Viewer`.

## 格式与使用限制 / Formats and limitations

可查阅部分 Altium Designer 和 KiCad 设计，以及 Gerber、钻孔、STEP 和线束文件。支持范围取决于格式、版本和模型完整性。生产前请用原始工程和设计工具复核。

The viewer reads selected Altium Designer and KiCad designs, along with Gerber, drill, STEP and wiring harness files. Results depend on file versions and the models available. Verify the original design in its authoring tool before manufacturing.

按 `F1` 查看支持的软件和版本。源码包中的 `docs/eda-viewer/EDAViewer用户指南.md` 提供中文指南。解压后的程序目录中，`Docs/Guide.en-US.txt` 提供英文指南。

Press `F1` for the supported formats and versions. The Windows package includes an English guide in `Docs/Guide.en-US.txt`. The source ZIP includes the Chinese guide in `docs/eda-viewer/EDAViewer用户指南.md`.

程序目录下的 `.tmp` 可能含本机路径和缓存。分享时请使用原始发行包。

The `.tmp` folder may contain local paths and cached data. Share the original distribution ZIP.

## 从源码构建 / Build from source

下载并解压完整源码 ZIP，进入包含 `package.json` 的目录。网页仓库只存放源码压缩包和说明，克隆后也需要解压。建议使用 Windows x64、Node.js 24、npm、Git 和 Windows PowerShell 5.1。

Extract the full source ZIP and open the folder containing `package.json`. If you cloned the repository, extract the ZIP inside it first. We recommend Windows x64, Node.js 24, npm, Git and Windows PowerShell 5.1.

桌面构建会记录 Git 提交号。在新解压的源码目录中初始化独立的 Git 仓库并提交源码，保持工作区干净。

The desktop build records the Git commit. Initialize a separate Git repository in the extracted source folder, commit the sources and keep the working tree clean.

```powershell
npm ci
npm test
npm run build:eda -- --empty .tmp/EDAViewer.html
npm run desktop:eda
```

第三条命令生成空白网页版。桌面构建需要 .NET Framework 64 位编译器，首次运行时从 NuGet 下载 WebView2 SDK 并校验摘要。终端会显示输出路径和 ZIP 摘要。同一工作区不能重复使用构建号。

The third command builds an empty web viewer. The desktop build requires the 64-bit .NET Framework compiler. On first use it downloads the WebView2 SDK from NuGet and verifies its checksum. The terminal reports the output path and ZIP hash. Each build number can be used only once per working tree.

### 打包示例 / Package the examples

基础包不含示例。使用 Python 3.10 或更新版本，按 `apps/eda-viewer/tools/advanced.json` 从各上游仓库的指定提交取得文件。保留相对路径，放入 `local/inputs/eda-viewer/eda-advanced/<revision>/`。将下方三个占位符换成实际路径和摘要。

The base package excludes the examples. Use Python 3.10 or later. Fetch the files listed in `apps/eda-viewer/tools/advanced.json` from the specified upstream commits. Preserve their relative paths under `local/inputs/eda-viewer/eda-advanced/<revision>/`. Replace the three placeholders below with the actual path and hashes.

```text
python -B -X utf8 apps/eda-viewer/tools/release.py <base.zip> <zip-sha256> <exe-sha256>
```

可选命令行 STEP 转换的依赖见 `apps/shared/geometry/requirements.txt`。

For optional STEP conversion from the command line, see `apps/shared/geometry/requirements.txt`.

## 许可与反馈 / License and feedback

Copyright © 2026 HuaSugar · [MIT](LICENSE)

自研代码采用 MIT 许可。第三方组件和五套公开示例按各自许可使用。

The original code is licensed under MIT. Third-party components and the five sample projects retain their own licenses.

组件清单 / Component list · `apps/eda-viewer/tools/license-files.json`

随包许可 / Bundled notices · `Licenses/` · `Docs/ThirdParty.txt` · `Examples/LICENSES.txt`

- 开源交流 / Open source · [HuaSugar27@gmail.com](mailto:HuaSugar27@gmail.com)
- 其他反馈 / General feedback · [HuaSugar27@163.com](mailto:HuaSugar27@163.com)

请使用合成样例复现问题，避免提交客户工程、日志、本机路径或凭据。

Please reproduce issues with synthetic examples. Keep customer designs, logs, local paths and credentials private.
