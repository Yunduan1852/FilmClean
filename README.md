# FilmClean · 胶片清灰与修复

[在爱发电支持云端 photography](https://ifdian.net/a/yunduan1852)

FilmClean 是一款在本机运行的照片清灰与修复工具，支持胶片翻拍、扫描文件和数码照片。软件检测灰尘、细毛和划痕，用户可以按类别复核检测结果，手动指定保护区域，并将修复结果导出为副本。

[样片对比与操作录屏](#样片对比与使用录屏) · [2.9.0 更新说明](https://github.com/Yunduan1852/FilmClean/releases/tag/v2.9.0)

## 下载 FilmClean 2.9.0

- **[macOS · Apple 芯片](https://github.com/Yunduan1852/FilmClean/releases/download/v2.9.0/FilmClean-2.9.0-macOS-arm64.zip)**：下载 ZIP，解压后打开 FilmClean.app。尚未经过 Apple 公证。
- **[Windows 10 / 11 x64](https://github.com/Yunduan1852/FilmClean/releases/download/v2.9.0/FilmClean-2.9.0-Windows-x64-Setup.exe)**：运行安装程序。尚未进行系统级代码签名。

[最新版与更新说明](https://github.com/Yunduan1852/FilmClean/releases/latest) · [SHA-256 校验文件](https://github.com/Yunduan1852/FilmClean/releases/download/v2.9.0/SHA256SUMS.txt)

## 操作流程

1. **导入与扫描**　拖入照片或文件夹，选择 AI 增强或 Ultra 扫描。Ultra 可选轻度、均衡和深度三档。局部检测可使用区域补扫。
2. **确认景物保护**　绿色勾选表示保留。使用保护笔添加保护区，按住 Option 或 Alt 擦除。用 [ 和 ] 调节笔径。
3. **处理误判项**　取消绿勾后，可点击「修复未保护项」直接处理，也可确认保护，让候选按原分类进入下一步。两步共用一次扫描结果。
4. **分类复核**　橙色勾选表示待修复。可分别查看白点、黑点、异形和细毛。全选、取消、反选只影响当前列表。点击「修复勾选」应用修复。
5. **检查与导出**　按空格对比修复前后的画面，确认导出范围后保存副本。按 F1 可查看完整操作引导。

> 保护复核中的「修复剩余」会处理当前分类列表中的全部剩余项，包括仍打绿勾的候选。手绘保护区保留。

## 常用快捷键

| 操作 | 效果 |
| --- | --- |
| Shift + 左键拖框 | 加选范围内候选 |
| Shift + Option（Windows 用 Alt）+ 左键拖框 | 减选范围内候选 |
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
