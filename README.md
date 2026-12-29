# FilmClean · 胶片清灰与修复

[在爱发电支持云端 photography](https://ifdian.net/a/yunduan1852)

拍完一卷，冲洗、晾干、翻拍，终于可以坐下来看照片了。第一张放大到 100%，天空里有七八个白点。点完，切到下一张，又来一遍。

我们做 FilmClean，就是想把这一卷里反复找灰的时间省下来。

FilmClean 会在本机找出照片上的灰尘、细毛和划痕，把可疑的地方排成一列小图。你可以一眼扫过几十颗白点，也可以停下来，把一根横穿画面的细线放大看清楚。修完另存副本，原片留在手里。胶片翻拍、扫描文件和数码照片都能用。

[先看清灰前后对比](#样片对比与使用录屏) · [第一张照片怎么修](#拿一张自己的照片试试) · [2.9.0 开发手记](https://github.com/Yunduan1852/FilmClean/releases/tag/v2.9.0)

## 下载 FilmClean 2.9.0

- **[macOS · Apple 芯片](https://github.com/Yunduan1852/FilmClean/releases/download/v2.9.0/FilmClean-2.9.0-macOS-arm64.zip)**：下载 ZIP，解压后打开 FilmClean.app。尚未经过 Apple 公证。
- **[Windows 10 / 11 x64](https://github.com/Yunduan1852/FilmClean/releases/download/v2.9.0/FilmClean-2.9.0-Windows-x64-Setup.exe)**：运行安装程序。尚未进行系统级代码签名。

[最新版与更新说明](https://github.com/Yunduan1852/FilmClean/releases/latest) · [SHA-256 校验文件](https://github.com/Yunduan1852/FilmClean/releases/download/v2.9.0/SHA256SUMS.txt)

## 拿一张自己的照片试试

挑一张有天空、树枝或灯光的照片拖进来。先用默认的 **AI 增强** 扫一遍。扫描结束后，照片上会出现一些框，右边的小图会告诉你每个框里具体圈中了什么。你可以从照片上点一个框，也可以从小图右键回到原图看它周围的景物。

第一次用，记住两种勾的意思就够了。

| 你在哪一步 | 打勾会怎样 | 这时可以做什么 |
| --- | --- | --- |
| 🟢 确认景物保护 | 留下这一处 | 用保护笔涂过树枝、灯串等细节。看到混进来的灰，取消绿勾 |
| 🟠 候选复核 | 等你点击修复 | 分别查看白点、异形、细毛和黑点，点「修复勾选」处理当前列表 |

### 要留的细节很多，怎么选得快一点？

按 **[** 和 **]** 改变保护笔大小，沿着要保留的地方画。整颗被笔迹盖住的候选会从列表里收起。画多了，按住 Mac 的 **Option** 或 Windows 的 **Alt** 擦回来，候选会重新出现。

如果保护列表里混进了几颗灰，取消它们的绿勾，点「修复未保护项」就能当场清掉。也可以直接确认保护，让它们带着橙勾回到各自的分类。两种做法都用刚才那次扫描的结果。

> 「修复剩余」适合已经用笔画好保护区、打算清理本类剩余全部候选的时候。它会连列表中仍打绿勾的项一起处理，手绘保护区会保留。

### 白点可以一屏看很多，细毛值得放大看

拖动复核栏左边缘改变列数，再用下面的滑块调缩略图大小。打开「轮廓」，一根细毛从哪里开始、在哪里拐弯，小图里就能看见。候选再多也可以连续滚动。切换分类时，之前的勾选会保留，全选、取消、反选只作用于眼前这份列表。

### 哪些照片适合 Ultra？

日常翻拍和扫描用 **AI 增强**。如果底片上有一片很淡的污点，或是对着光才能看清的细划痕，可以直接选 **Ultra 扫描**。扫描会慢一些，能找出更多浅淡的痕迹。轻度适合明显的污点，均衡兼顾小白点与细毛，深度适合仔细检查微弱的划痕。只想细看一块天空，也可以框选那一块补扫。

修完按空格来回对比，最后导出副本。第一次打开有六步引导，随时按 **F1** 都能再看。想知道这次为什么把保护放到清灰前面，可以读读 [2.9.0 开发手记 · 那棵圣诞树](https://github.com/Yunduan1852/FilmClean/releases/tag/v2.9.0)。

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
