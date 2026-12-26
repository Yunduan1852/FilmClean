# FilmClean

大家好，我是云端。平时帮大家冲扫照片，自己也拍一些胶片。一卷冲完，有时候空气里的灰尘、小绒毛会粘在底片上。翻拍的时候可能没发现，一旦变成数字照片，放大看就特别明显。所以我就猛踹 AI，搞了这个 FilmClean。

用起来也简单，把一卷拖进去先扫一遍。明显的灰，我自己一般看一眼就批量修掉了。要是有特别在意的照片，或者还有没扫出来的地方，也可以自己手动点一点。以我自己的 Mac mini M4 为例，**35 张 JPG，大概 2 分 50 秒扫完**。这个时间就是把候选扫出来，之后怎么修、怎么导出，还是按你自己的习惯来。

这个软件能找黑色的污点，也能找白色的污点、不规则的灰，还有像毛发一样的细线。有时候它也会把建筑上的纹理圈进去。我自己处理一整卷时，偶尔多选一小处，正常看图未必看得出来。要是这张照片我特别在意，就放大看一下，把误选的地方取消掉。

我还加了个「景物风险」。有些地方看着像灰，又可能是树枝、窗框或者墙上的纹理，软件会把它们单独列出来，默认不勾选。这功能还在试，但我自己用下来觉得挺有用，至少不用每次都从一堆候选里挨个找哪些是画面本来就有的东西。

具体能导入什么、能导出什么，以及镜头配置文件怎么读，我放在下面，大家可以按自己的相机和工作流程看。我也录了一些使用视频，做了几组样片对比，整理好之后会放到这里。

## 下载

前往本仓库的 [Releases](https://github.com/Yunduan1852/FilmClean/releases)，选择对应系统的安装包。

- **Mac（Apple 芯片）**：解压 macOS ZIP，打开 FilmClean.app。当前版本为本地签名，尚未经过 Apple 公证。
- **Windows 10 / 11 x64**：完整解压 Windows ZIP，再运行 `FilmClean.cmd`。首次运行需要联网安装依赖。可用 `Check.cmd` 生成诊断日志，或用 `CPU.cmd` 测试 CPU 路径。

## 能读什么，能导出什么？

JPEG、PNG、TIFF 可以直接导入。RAW 可以试 ARW、CR2、CR3、NEF、RAF、RW2、ORF、DNG 等。同一个后缀下面也有不同的机型和压缩方式，能否打开看实际文件和平台解码器。

| 想导出什么 | 2.7.2 能做什么 |
| --- | --- |
| TIFF / PNG / JPEG | TIFF 可保留源位深。PNG 是 8 位，JPEG 是 8 位、品质 95。导出会另存副本。 |
| 跟随原格式 | 普通图片跟随原格式。选到 RAW 时，输出的是 TIFF。 |
| 马赛克 DNG（实验） | 符合条件的 Bayer RAW 可以导出马赛克 DNG。要接着进 NLP 或其他 RAW 软件，先挑一张自己的样片试。 |
| 清灰后仍导出原厂 RAW（实验） | 目前只验证过 **Sony A7 IV 的横向、全画幅、14 位未压缩 ARW**。同机的压缩和无损压缩 ARW 也不在支持范围内。 |

以后有合适的样片，会考虑加更多机型。RAW 能读进 FilmClean，和清完还能存回相机原格式，是两回事。

## 镜头配置文件

如果电脑上已经装了 Camera Raw 或 Lightroom 的 Adobe LCP，FilmClean 可以去本机的配置目录找。也可以把 LCP 放进 FilmClean 的 `LensProfiles` 目录，或直接手选。软件会用 RAW 里有的镜头型号、焦距和光圈来匹配。转接镜头认不出来就手选，畸变和暗角可以分开调。

## 反馈

可以在 [Issues](https://github.com/Yunduan1852/FilmClean/issues) 提交问题，附上系统、FilmClean 版本、显卡（Windows）、操作步骤和第一条报错。请勿上传未经授权的客片。

QQ 胶片交流群：1057663689

## 检测模型与致谢

FilmClean 的 V5、V6 灰尘检测模型来自 [gradusnikov 的 film-dust 项目](https://github.com/gradusnikov/film-dust)：

- **V5**：[上游 v0.5.0](https://github.com/gradusnikov/film-dust/releases/tag/v0.5.0) 的 `r17-ultra`。
- **V6**：[上游 v0.6.0](https://github.com/gradusnikov/film-dust/releases/tag/v0.6.0) 的 `r22-dual`。

V5、V6 的原始权重来自上游，本版本没有重新训练权重。Windows 使用上游 ONNX 模型，通过 DirectML 加速。macOS 将模型的主要推理部分转换为 Core ML，并加入分块预处理和批量推理。

FilmClean 在上游模型之上调整了整套检测流程：

- **明暗双向检测。** 对正片分别检测原图和反相后的输入，把明暗两路候选合在一起，补查单一路径容易漏掉的白点。
- **高速整卷与原尺寸补查。** 大图先缩放后走模型，再从原尺寸图像补查细小和不规则的污点。需要仔细检查时，可以切换到全分辨率扫描。
- **景物保护与局部修复。** 结合候选周围的边缘和纹理，将疑似树枝、窗框等画面细节单列为「景物风险」。修复时从邻近区域取样，尽量保住底片颗粒。

实测的 35 张 JPG 约为 3000 万像素，使用 M4（24 GB）、V5 高速模式和三张并行。计时到候选生成结束。

上游资料引用的训练数据包括 D. Ivanova、J. Williamson 和 P. Henderson 的 [FILM-AA](https://doi.org/10.6084/m9.figshare.21803292.v1)。安装包内附 `models/NOTICE.txt`，上游第三方许可说明见 [THIRD_PARTY_LICENSES.md](https://github.com/gradusnikov/film-dust/blob/main/THIRD_PARTY_LICENSES.md)。
