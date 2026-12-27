# 许可文件目录说明

本目录存放 FilmClean 2.8.0 安装包中使用的第三方软件许可原文与补充说明。总览、版本对应关系和待办事项请先阅读上级目录的 [THIRD_PARTY_LICENSES.md](../THIRD_PARTY_LICENSES.md)。

- `common/`：GNU LGPL-3.0、LGPL-2.1、GPL-3.0、AGPL-3.0、Apache-2.0、MPL-2.0 的完整通用文本。
- `film-dust/`：上游 film-dust 的 MIT 许可、第三方说明和模型训练数据署名。
- `opencv-clean-5.0.0/`：当前 macOS 2.8.0 包中源码自建、无 FFmpeg 的 OpenCV 5.0.0 许可与构建记录。
- `onnxruntime/`、`directml/`、`opencv/`、`opencv-python/`、`opencv-yunet/`、`rawpy/`、`numpy/`、`pillow/`、`cryptography/`、`certifi/`、`cffi/`、`pycparser/`：对应安装包中的第三方组件。版本不同者以文件名标注平台与版本；`opencv-python/5.0.0.93-macOS-*` 为 2026-12-27 替换前旧 macOS 包的历史资料。
- `qt/`：Qt、PySide6、Shiboken6 的 LGPL 说明与 6.11.3 源码归档链接。
- `ffmpeg/`：当前 macOS 包不再包含 FFmpeg；Windows 使用 LGPL 2.1+ 的 FFmpeg，文件中同时保留替换前 macOS 旧包的 GPLv3 历史说明。
- `cython/`、`nuitka/`：编译工具及内嵌 runtime 的许可。
- `tcl-tk/`、`openssl/`、`zlib/`、`libffi/`、`zstd/`、`ncurses/`：其他随包原生库。
- `windows-extra/`：Windows 构建环境中其他 Python 组件的许可原文（其中部分只与构建工具链有关）。

来源约定：凡是安装包或构建产物中已有的文件，均原样复制；缺失部分取自组件官方发布（GNU、SPDX、Qt 官方下载站、组件 GitHub 仓库、NuGet）。许可原文请勿改写；有错误或遗漏请通过仓库 Issues 反馈。

**注意：** 本目录的文本补齐不代表 FilmClean 2.8.0 安装包已经包含这些文件，也不代表第 7 节列出的其余待办（例如模型权重训练数据授权、Windows 安装包内许可文本）已经解决。
