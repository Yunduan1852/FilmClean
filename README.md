# FilmClean

我是云端，平时拍胶片，也帮人冲扫。做 FilmClean 是因为我不想再对着一卷照片，放大、找灰、点一下，再放大、找灰、点一下。尤其是天空上那几根白毛，缩小看没事，放大了就再也看不顺眼。

FilmClean 可以先扫一整卷，把疑似灰点和细毛圈出来。你看一眼，勾中要修的，再批量处理。有漏掉的地方就用画笔补。导出会另存副本，原片还在。

FilmClean 免费使用，照片在本机处理。如果它帮你少点了几下鼠标，可以请我吃根烤肠。我都不介意 😋

## 下载

前往本仓库的 [Releases](https://github.com/Yunduan1852/FilmClean/releases)，选择对应系统的安装包。

- **Mac（Apple 芯片）**：解压 macOS ZIP，打开 FilmClean.app。当前版本为本地签名，尚未经过 Apple 公证。
- **Windows 10 / 11 x64**：完整解压 Windows ZIP，再运行 `FilmClean.cmd`。首次运行需要联网安装依赖。可用 `Check.cmd` 生成诊断日志，或用 `CPU.cmd` 测试 CPU 路径。

## 一卷要扫多久？

一次实测中，Mac mini M4（24 GB）使用 V5、高速整卷模式和 3 张并行，**35 张约 3000 万像素的 JPG 用了约 2 分 50 秒**，平均约 4.9 秒一张。计时包含读图到候选生成，人工复核、修复和导出另计。这是单次 JPG 测试，RAW 和 Windows 暂无同口径数据。

高速模式用缩小图跑模型，再回到原尺寸补查小污点。碰到难认的细毛，可以单独切到全分辨率复扫。Apple 芯片使用 Core ML，Windows 可用 DirectML 并在加速不可用时回退 CPU。

## 功能

- **整卷扫描和复核。** 黑点、白点、异形污点和细毛分开看，景物风险候选留给人工确认。支持放大检查、单击勾选和拖框反选。
- **批量修复和手动补修。** 可以修复勾选项，也能用污点工具或画笔补漏。修复会尽量保留附近的胶片颗粒，支持撤销。
- **负片预览。** 可反相查看污点，预览反相不会应用到导出文件。

## 读取和导出格式

| 用途 | 格式与范围 |
| --- | --- |
| 普通图像读取 | JPEG、PNG、TIFF |
| 相机 RAW 读取 | 可尝试打开 ARW、CR2、CR3、NEF、RAF、RW2、ORF、DNG 等，具体取决于机型、压缩方式和平台解码器。 |
| 普通图像导出 | TIFF 可保留源位深，PNG 为 8 位，JPEG 为 8 位、品质 95。也可跟随原格式，这时 RAW 转 TIFF。 |
| 马赛克 DNG 导出（实验） | 支持符合条件的 Bayer RAW。用于后续 RAW 工作流前，建议先用自己的机型试一张。 |
| 原格式 ARW 导出（实验） | 清灰写回限 Sony A7 IV 特定未压缩 14 位全画幅 ARW 布局。 |

## 镜头配置文件

FilmClean 可以从本机 Camera Raw 或 Lightroom 的配置目录读取已有的 Adobe LCP，也可以从 FilmClean 的 `LensProfiles` 目录读取，或在软件里手选文件。自动模式根据 RAW 中可用的镜头型号、焦距和光圈尝试匹配。畸变和暗角可以分别调整强度。转接镜头或缺少镜头信息时，可以手动选择配置。

## 反馈

可以在 [Issues](https://github.com/Yunduan1852/FilmClean/issues) 提交问题，附上系统、FilmClean 版本、显卡（Windows）、操作步骤和第一条报错。请勿上传未经授权的客片。

QQ 胶片交流群：1057663689

## 检测模型与致谢

FilmClean 的 V5、V6 灰尘检测模型来自 [gradusnikov 的 film-dust 项目](https://github.com/gradusnikov/film-dust)：

- **V5**：[上游 v0.5.0](https://github.com/gradusnikov/film-dust/releases/tag/v0.5.0) 的 `r17-ultra`。
- **V6**：[上游 v0.6.0](https://github.com/gradusnikov/film-dust/releases/tag/v0.6.0) 的 `r22-dual`。

Windows 使用上游 ONNX 权重。macOS 的 Core ML 推理部分由对应的上游模型转换而来。FilmClean 提供模型集成、候选复核、批量处理、修复与导出工作流。V5 和 V6 的原始权重由上游项目提供。

上游资料引用的训练数据包括 D. Ivanova、J. Williamson 和 P. Henderson 的 [FILM-AA](https://doi.org/10.6084/m9.figshare.21803292.v1)。安装包内附 `models/NOTICE.txt`，上游第三方许可说明见 [THIRD_PARTY_LICENSES.md](https://github.com/gradusnikov/film-dust/blob/main/THIRD_PARTY_LICENSES.md)。
