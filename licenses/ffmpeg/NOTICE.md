# FFmpeg 随包组件说明

FilmClean 本身不调用 FFmpeg 处理视频。两个平台的状况不同，下面分开说明。

## macOS 2.8.0（当前线上资产：不包含 FFmpeg）

2026-12-27 起，线上 v2.8.0 的 macOS ZIP 已替换为由 OpenCV 5.0.0 源码自建的版本：

- 构建时设置 `WITH_FFMPEG=OFF`，未构建 videoio/highgui；
- 当前 ZIP 内不存在 FFmpeg 库文件，也不存在 `--enable-gpl` 等 GPL 构建标记；
- 当前 macOS ZIP 的 SHA-256 为 `3d66f46df19a651a513ed0bf60166e5f8ba0b9c76904dcbcc3372a8ac26fe05e`。

当前 macOS 包中的 OpenCV 及其自带的开放源码组件见 [../opencv-clean-5.0.0/](../opencv-clean-5.0.0/)。

### 历史：替换前的旧 macOS 2.8.0 包

替换前的 macOS ZIP 中，`FilmClean-2.8.0.app/Contents/Resources/cv2/.dylibs/` 曾包含由 opencv-python 5.0.0.93 轮子带入的 FFmpeg 7.1.1 库：

- `libavcodec.61.19.101.dylib`
- `libavdevice.61.3.100.dylib`
- `libavfilter.10.4.100.dylib`
- `libavformat.61.7.100.dylib`
- `libavutil.59.39.100.dylib`
- `libpostproc.58.3.100.dylib`
- `libswresample.5.3.100.dylib`
- `libswscale.8.3.100.dylib`

该 FFmpeg 7.1.1 是按 **GPLv3-or-later** 配置编译的（`--enable-gpl --enable-version3`，`libavcodec license: GPL version 3 or later`）。对于闭源分发的产品，这属于需要处理的结构性许可问题；仅补许可文本并不足够。该旧包（SHA-256 `20e7610c…`）已不再由 Release 提供，**不应继续转发或重新分发**。GPLv3 全文仍作为历史资料保留在 [../common/GPL-3.0.txt](../common/GPL-3.0.txt)。

相关源码（历史）：

- FFmpeg 7.1.1：<https://ffmpeg.org/releases/ffmpeg-7.1.1.tar.xz>
- OpenCV 的 Python 打包与 FFmpeg 构建配方：<https://github.com/opencv/opencv-python>
- FFmpeg 许可说明：<https://ffmpeg.org/legal.html>

## Windows 2.8.0（LGPL 2.1 或更高版本）

`cv2/opencv_videoio_ffmpeg4130_64.dll` 来自 opencv-python-headless 4.13.0.92。对安装包的构建产物做字符串检查，结果为：

```text
FFmpeg version 4.4.6
libavcodec license: LGPL version 2.1 or later
libavformat license: LGPL version 2.1 or later
...
```

该 DLL 没有带 `--enable-gpl` 标记，报告的是 **LGPL 2.1-or-later**。LGPL 2.1 全文见 [LGPL-2.1](../common/LGPL-2.1.txt)。

相关源码：

- FFmpeg 4.4.6：<https://ffmpeg.org/releases/ffmpeg-4.4.6.tar.xz>
- opencv-python 的构建配方：<https://github.com/opencv/opencv-python>

对 LGPL 组件的义务仍需在 Windows 安装包内提供对应许可文本与源码获取方式；本仓库的许可文件需要随下一个 Windows 构建一并进入安装目录。
