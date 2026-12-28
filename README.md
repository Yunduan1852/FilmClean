# FilmClean · 胶片清灰与修复

[在爱发电支持云端 photography](https://ifdian.net/a/yunduan1852)

FilmClean 是面向胶片翻拍与扫描照片的本地清灰软件。它将灰尘、绒毛等候选的自动检测、人工复核、局部修复和批量导出整合到一个非破坏式工作流中，减少逐张找灰的时间。照片处理在本机完成，无需上传原片。

**支持负片，正片，甚至数码照片，只要是图片就行哦！**

## 下载 FilmClean 2.8.1

- **[macOS · Apple 芯片](https://github.com/Yunduan1852/FilmClean/releases/download/v2.8.1/FilmClean-2.8.1-macOS-arm64.zip)**：下载 ZIP，解压后打开 FilmClean.app。尚未经过 Apple 公证。
- **[Windows 10 / 11 x64](https://github.com/Yunduan1852/FilmClean/releases/download/v2.8.1/FilmClean-2.8.1-Windows-x64-Setup.exe)**：运行安装程序。尚未进行系统级代码签名。

[最新版与更新说明](https://github.com/Yunduan1852/FilmClean/releases/latest) · [SHA-256 校验文件](https://github.com/Yunduan1852/FilmClean/releases/download/v2.8.1/SHA256SUMS.txt)

### 2.8.1 更新说明

- **误清回撤**：除尘后框选误修区域，松开鼠标即可恢复框内原始纹理。支持连续框选和单次撤销。
- **TIFF 兼容**：扩展部分 LZW、Deflate 无损压缩及方向标签的 16 位 RGB TIFF 支持，涵盖 .tif 和 .tiff。读取失败时在画布提示原因。
- **更多图片格式**：保留原有导入格式，新增静态 WebP、BMP、AVIF。
- **免费版手动更新**：免费版可点击“检查更新”并下载经过签名校验的更新。Pro 版继续支持后台定期检查。

旧版免费用户需先手动下载安装一次 2.8.1。Windows 下载后确认启动安装程序，macOS 下载后解压并替换旧应用。请先导出正在处理的照片。

### 免费版与 Pro

免费版每台设备每天可联网导出 15 张 JPG（近期活动改到100张！），JPG 品质可选 1–100。FilmClean Pro 为 2.x 永久授权，可绑定两台电脑，支持全部导出格式、不限张数、精细模式。免费版可手动检查、下载和安装更新，Pro 版另支持后台定期检查。联网用于授权及免费额度统计；照片处理在本机完成。

## 一卷怎么处理

1. **导入：** 拖入照片或文件夹。
2. **扫描：** 综合扫描当前照片，或进行多选、整卷与选区扫描。
3. **复核：** 点击候选框或右侧缩略图勾选、取消，漏掉的地方用污点笔或画笔补充。
4. **修复与导出：** 修复勾选候选后，用前后对比检查效果，再导出副本，原文件不受影响。

复杂纹理、眼睛高光等画面细节仍可能误检，建议放大复核，不建议不经检查直接批量修复。

| 操作 | 效果 |
| --- | --- |
| Shift + 左键拖框 | 反选与拖框相交的可见候选 |
| 滚轮 | 以鼠标位置为中心缩放 |
| 方向键 | 切换照片 |
| 空格 | 切换单图及修复前后对比 |
| F | 适应窗口 |
| V | 显示或隐藏候选框 |
| N | 切换正片预览 |
| ⌘Z / Ctrl+Z | 撤销 |
| ⌘O / Ctrl+O | 添加照片 |
| ⌘E / Ctrl+E | 导出副本 |
| Enter / Esc | 应用或取消裁切 |

## 整卷处理速度

此前一次实测中，Mac mini M4（24 GB）用 V5 高速整卷模式、三张并行扫描 35 张约 3000 万像素 JPG，用时约 2 分 50 秒。仅统计候选生成，不含复核、修复及导出；不同设备、图片和扫描模式的耗时会有所不同。

## 样片对比与使用录屏

以下每组左边为原片，右边为清灰副本。

**样片 1**

![样片 1：左原片，右清灰副本](media/sample-01.jpg)

**样片 2**

![样片 2：左原片，右清灰副本](media/sample-02.jpg)

**样片 3**

![样片 3：左原片，右清灰副本](media/sample-03.jpg)

**样片 4**

![样片 4：左原片，右清灰副本](media/sample-04.jpg)

**样片 5**

![样片 5：左原片，右清灰副本](media/sample-05.jpg)

**样片 6**

![样片 6：左原片，右清灰副本](media/sample-06.jpg)

**样片 7**

![样片 7：左原片，右清灰副本](media/sample-07.jpg)

- [样片 1 · 使用差异（2:17）](https://github.com/Yunduan1852/FilmClean/releases/download/demo-media-v2.7.2/filmclean-demo-01.mp4)
- [样片 2 · 使用体验（1:56）](https://github.com/Yunduan1852/FilmClean/releases/download/demo-media-v2.7.2/filmclean-demo-02.mp4)
- [样片 3–7 · 总使用流程（4:26）](https://github.com/Yunduan1852/FilmClean/releases/download/demo-media-v2.7.2/filmclean-demo-03.mp4)

## 图像格式与输出

支持 JPEG、PNG、TIFF 导入，并可尝试 ARW、CR2、CR3、NEF、RAF、RW2、ORF、DNG 等 RAW 格式，具体兼容性取决于实际机型和解码器。

| Pro 导出格式 | 说明 |
| --- | --- |
| TIFF / PNG / JPG | TIFF 可保留源位深，PNG 为 8 位，JPG 为 8 位且品质可调。 |
| 跟随原格式 | 普通图片跟随原格式，RAW 输出 TIFF。 |
| 马赛克 DNG（实验） | 符合条件的 Bayer RAW 可导出马赛克 DNG。请在目标 RAW 软件测试兼容性。 |
| 原厂 RAW 副本（实验） | 已验证 Sony A7 IV 横向、全画幅、14 位未压缩 ARW；不代表所有 ARW 均支持。 |

FilmClean 支持读取本机 Adobe LCP 镜头配置，也可手动选择配置文件，独立调整畸变和暗角。请始终保留原片。

## 反馈

欢迎在 [Issues](https://github.com/Yunduan1852/FilmClean/issues) 反馈问题，附上系统、版本、显卡（Windows）、操作步骤和报错。请勿上传未经授权的客片。

QQ 胶片交流群：1057663689

## FilmClean 的开发工作

FilmClean 并非仅为上游灰尘检测模型增加一个图形界面。我们围绕真实胶片冲洗、翻拍和扫描流程，独立设计并实现了从候选生成、人工复核、图像修复到批量处理、高位深输出的完整桌面工作流。

- **胶片专用检测流程：** 明暗双向推理，结合细毛、白点和小污点补查；高速整卷预扫与原尺寸精细检查结合，兼顾效率和细节。
- **画面细节保护：** 结合局部纹理、边缘与候选形态识别景物风险，引入人脸及眼部保护，尽量减少眼睛高光等细节的误修，提供人工复核机制。
- **局部修复与颗粒保留：** 污点笔、画笔、候选框选、撤销和邻域取样修复，尽量保留胶片颗粒与画面纹理。
- **原始影像工作流：** RAW 解码、正负片预览、16 位 TIFF、Bayer 马赛克 DNG 及特定 Sony 未压缩 ARW 副本输出；集成镜头配置矫正、裁切及非破坏式导出。
- **跨平台本地推理：** macOS 将模型主要推理部分转换为 Core ML，并实现分块预处理和批量调度；Windows 提供 ONNX/DirectML 加速路径。
- **桌面产品工程：** 批量扫描、多图操作、候选复核、导出、授权以及版本更新，围绕完整的本地摄影后期工作流实现。

## 开源工具

部分通用工程工具以 Apache-2.0 随主仓库开源，位于 [labs/](labs/) 目录，说明见 [labs/README.md](labs/README.md)。目前包含 LCP 镜头配置解析与校正、Core Image RAW 桥、TIFF 局部写入，以及无 FFmpeg 的 OpenCV 构建与合规检查。

## 上游模型与致谢

FilmClean 使用 [gradusnikov 的 film-dust 项目](https://github.com/gradusnikov/film-dust) 的 V5（[v0.5.0](https://github.com/gradusnikov/film-dust/releases/tag/v0.5.0)，r17-ultra）和 V6（[v0.6.0](https://github.com/gradusnikov/film-dust/releases/tag/v0.6.0)，r22-dual）模型。原始权重来自上游。感谢上游作者的研究与开源贡献。

上游资料引用的训练数据包括 D. Ivanova、J. Williamson 和 P. Henderson 的 [FILM-AA](https://doi.org/10.6084/m9.figshare.21803292.v1)。安装包附 models/NOTICE.txt；上游第三方许可说明见 [THIRD_PARTY_LICENSES.md](https://github.com/gradusnikov/film-dust/blob/main/THIRD_PARTY_LICENSES.md)。

FilmClean 的付费授权面向上述独立开发的桌面软件、工作流集成、图像处理与持续维护，不将上游开放模型的权重宣称为自研成果，也不限制用户依照其原有许可使用上游项目。

## 第三方组件与许可

FilmClean 使用 Qt / PySide6、LibRaw、ONNX Runtime、OpenCV 等第三方组件。各组件的版本、许可协议、版权声明、许可全文与对应源码获取方式见 [第三方许可清单](THIRD_PARTY_LICENSES.md)（全文收录在 [licenses/](licenses/)）。

FilmClean 的商业授权仅针对其自研部分，不限制用户依照第三方组件许可享有的权利。macOS 2.8.0 的下载包已改为从 OpenCV 5.0.0 源码构建的无 FFmpeg 版本（2026-12-27 替换线上资产）；当前仍待处理的事项——包括 V5 / V6 模型权重的训练数据授权确认，以及安装包内部分第三方许可文本和软件内许可页的完善——已在该清单末尾如实列出。
