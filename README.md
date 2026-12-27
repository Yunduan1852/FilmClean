# FilmClean

[在爱发电支持云端 photography](https://ifdian.net/a/yunduan1852)

FilmClean 是一个给胶片翻拍和扫描照片清灰的小工具。冲洗、晾干时沾上的灰尘和绒毛，在底片上有时不太显眼，翻拍后放大看就很明显。做这个工具，是为了少花些时间逐张找灰。

> 实测中，自动清灰有时会改动原有景物的细节，痕迹通常不明显。对细节比较在意的照片，建议先放大复核，再酌情清理。

## 下载 FilmClean 2.7.2

- **[Mac · Apple 芯片](https://github.com/Yunduan1852/FilmClean/releases/download/v2.7.2/FilmClean-2.7.2-macOS-arm64.zip)**。解压 ZIP 后打开 FilmClean.app。当前版本为本地签名，尚未经过 Apple 公证。
- **[Windows 10 / 11 x64](https://github.com/Yunduan1852/FilmClean/releases/download/v2.7.2/FilmClean-2.7.2-Windows-x64.zip)**。完整解压后运行 `FilmClean.cmd`。首次运行需要联网安装依赖，可用 `Check.cmd` 生成诊断日志，或用 `CPU.cmd` 测试 CPU 路径。

[最新版与更新说明](https://github.com/Yunduan1852/FilmClean/releases/latest) · [SHA-256 校验文件](https://github.com/Yunduan1852/FilmClean/releases/download/v2.7.2/SHA256SUMS.txt)

## 一卷怎么处理

把整卷照片导进去，先批量扫描。FilmClean 会标出黑点、白点、不规则污点和细毛。明显的灰可以勾选后一起修，漏掉的地方用画笔补。修完导出副本，原文件会保留。

树枝、窗框和建筑纹理有时也会被识别成污点。软件会把一部分容易误判的候选归到「景物风险」，默认不勾选。这个功能还在试，纹理复杂或特别在意的照片，建议放大看一遍再修。

## 操作方法和快捷键

1. **导入。** 把照片拖进窗口，也可以用左上角的按钮添加照片或文件夹。
2. **扫描。** 点「综合扫描」扫描当前照片。多选后可以一起扫，点「整卷扫描」则处理目录里的全部照片。只想查一块区域时，先用「选区」工具在图上拖框，再扫描。
3. **复核。** 打开候选框显示，在「移动」模式下可以单击框来勾选或取消。右侧候选缩略图也可以单击勾选，右键会在画面里放大定位。漏掉的地方可以用「污点」点一下，或者用「画笔」沿着灰痕划过去。
4. **修复并导出。** 点「修复勾选」，用对比模式拖动分界线检查前后效果，再点「导出副本」。

| 操作 | 效果 |
| --- | --- |
| **Shift + 左键拖框** | 显示候选框时，反选与拖框相交的可见候选。已勾选的取消，未勾选的勾上。这个动作只改勾选状态，扫描范围用「选区」工具单独设置。 |
| 滚轮 | 以鼠标位置为中心缩放画面。 |
| 方向键 | 左／上切到上一张，右／下切到下一张。 |
| 空格 | 切换单图和修复前后对比。 |
| F | 让照片适应窗口。 |
| V | 显示或隐藏候选框。 |
| N | 切换正片预览。 |
| ⌘Z（Mac）／Ctrl+Z（Windows） | 撤销。 |
| ⌘O（Mac）／Ctrl+O（Windows） | 添加照片。 |
| ⌘E（Mac）／Ctrl+E（Windows） | 打开导出副本窗口。 |
| Enter／Esc | 裁切时应用／取消。平时按 Esc 回到「移动」工具。 |

## 扫一卷要多久

一次实测中，Mac mini M4（24 GB）用 V5 高速整卷模式、三张并行扫描 **35 张约 3000 万像素的 JPG，用了约 2 分 50 秒**。这个时间算到候选生成，复核、修复和导出另计。RAW 和 Windows 暂无同口径的测速。

## 样片对比和使用录屏

下面是样片 1–7 的完整画面对比。每组**左边是原片，右边是同一张照片的清灰副本**。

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

三段完整录屏可以下载观看：

- [样片 1 · 使用差异（2:17）](https://github.com/Yunduan1852/FilmClean/releases/download/demo-media-v2.7.2/filmclean-demo-01.mp4)
- [样片 2 · 使用体验（1:56）](https://github.com/Yunduan1852/FilmClean/releases/download/demo-media-v2.7.2/filmclean-demo-02.mp4)
- [样片 3–7 · 总使用流程（4:26）](https://github.com/Yunduan1852/FilmClean/releases/download/demo-media-v2.7.2/filmclean-demo-03.mp4)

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


上游资料引用的训练数据包括 D. Ivanova、J. Williamson 和 P. Henderson 的 [FILM-AA](https://doi.org/10.6084/m9.figshare.21803292.v1)。安装包内附 `models/NOTICE.txt`，上游第三方许可说明见 [THIRD_PARTY_LICENSES.md](https://github.com/gradusnikov/film-dust/blob/main/THIRD_PARTY_LICENSES.md)。
