# FilmClean

我是云端，平时拍胶片，也帮人冲扫。翻拍完一卷，最磨我的就是清灰。尤其是蓝天上那根白毛，没发现的时候还好，发现了就只看得见它。

所以我猛踹 AI 做了 FilmClean。把一卷拖进去，先扫一遍。明显的灰可以勾起来一起修，树枝和细毛分不清的地方就放大看，实在没扫到的再用画笔补两下。修完另存一份，底片原文件还在。

软件免费，照片在本机处理。用着顺手的话，欢迎请我吃根烤肠 😋

## 下载

前往本仓库的 [Releases](https://github.com/Yunduan1852/FilmClean/releases)，选择对应系统的安装包。

- **Mac（Apple 芯片）**：解压 macOS ZIP，打开 FilmClean.app。当前版本为本地签名，尚未经过 Apple 公证。
- **Windows 10 / 11 x64**：完整解压 Windows ZIP，再运行 `FilmClean.cmd`。首次运行需要联网安装依赖。可用 `Check.cmd` 生成诊断日志，或用 `CPU.cmd` 测试 CPU 路径。

## 我平时怎么用

整卷先用高速模式扫。我的 Mac mini M4（24 GB）用 V5 跑了 **35 张约 3000 万像素的 JPG，3 张并行，候选全部出来花了约 2 分 50 秒**，平均每张约 4.9 秒。这一遍从读图算起，之后看候选、修图和导出另计。RAW 和 Windows 还没做同口径测速。

黑点、白点、细毛和不规则的污点可以分开看。遇到树冠、建筑边缘这种容易误认的地方，可以单独看景物风险候选。几张特别难扫的就换全分辨率再查。负片也可以先反相看一眼，这个预览不会写进导出的文件。Mac 使用 Core ML，Windows 支持 DirectML，显卡加速不可用时走 CPU。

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

Windows 使用上游 ONNX 权重。macOS 的 Core ML 推理部分由对应的上游模型转换而来。FilmClean 提供模型集成、候选复核、批量处理、修复与导出工作流。V5 和 V6 的原始权重由上游项目提供。

上游资料引用的训练数据包括 D. Ivanova、J. Williamson 和 P. Henderson 的 [FILM-AA](https://doi.org/10.6084/m9.figshare.21803292.v1)。安装包内附 `models/NOTICE.txt`，上游第三方许可说明见 [THIRD_PARTY_LICENSES.md](https://github.com/gradusnikov/film-dust/blob/main/THIRD_PARTY_LICENSES.md)。
