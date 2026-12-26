# FilmClean

胶片翻拍与扫描照片的本地清灰工具。支持候选复核、批量清灰和颗粒纹理修复。

## 下载

前往本仓库的 [Releases](../../releases)，选择对应系统的安装包。

- **Mac（Apple 芯片）**：解压 macOS ZIP，打开 FilmClean.app。当前版本为本地签名，尚未经过 Apple 公证。
- **Windows 10 / 11 x64**：完整解压 Windows ZIP，再运行 `FilmClean.cmd`。首次运行需要联网安装依赖。可用 `Check.cmd` 生成诊断日志，或用 `CPU.cmd` 测试 CPU 路径。

## 反馈

可以在 [Issues](../../issues) 提交问题，附上系统、FilmClean 版本、显卡（Windows）、操作步骤和第一条报错。请勿上传未经授权的客片。

QQ 胶片交流群：1057663689

## 检测模型与致谢

FilmClean 的 V5、V6 灰尘检测模型来自 [gradusnikov 的 film-dust 项目](https://github.com/gradusnikov/film-dust)：

- **V5**：[上游 v0.5.0](https://github.com/gradusnikov/film-dust/releases/tag/v0.5.0) 的 `r17-ultra`。
- **V6**：[上游 v0.6.0](https://github.com/gradusnikov/film-dust/releases/tag/v0.6.0) 的 `r22-dual`。

Windows 使用上游 ONNX 权重。macOS 的 Core ML 推理部分由对应的上游模型转换而来。FilmClean 提供模型集成、候选复核、批量处理、修复与导出工作流。V5 和 V6 的原始权重由上游项目提供。

上游资料引用的训练数据包括 D. Ivanova、J. Williamson 和 P. Henderson 的 [FILM-AA](https://doi.org/10.6084/m9.figshare.21803292.v1)。安装包内附 `models/NOTICE.txt`，上游第三方许可说明见 [THIRD_PARTY_LICENSES.md](https://github.com/gradusnikov/film-dust/blob/main/THIRD_PARTY_LICENSES.md)。
