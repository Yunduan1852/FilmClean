# FFmpeg 随包组件说明

FilmClean 本身不调用 FFmpeg 处理视频。两个安装包里的 FFmpeg 来自 OpenCV 的 Python 预编译包，但许可状态不同，需要分开处理。

## macOS 2.8.0（当前不满足闭源分发条件）

`FilmClean-2.8.0.app/Contents/Resources/cv2/.dylibs/` 中随 OpenCV 5.0.0.93 附带了以下 FFmpeg 库：

- `libavcodec.61.19.101.dylib`
- `libavdevice.61.3.100.dylib`
- `libavfilter.10.4.100.dylib`
- `libavformat.61.7.100.dylib`
- `libavutil.59.39.100.dylib`
- `libpostproc.58.3.100.dylib`
- `libswresample.5.3.100.dylib`
- `libswscale.8.3.100.dylib`

对正式发布的 macOS ZIP 内二进制文件做字符串检查，可以看到：

```text
FFmpeg version 7.1.1
--enable-gpl ... --enable-version3
libavcodec license: GPL version 3 or later
```

也就是说，这个 FFmpeg 7.1.1 是按 **GPLv3-or-later** 配置编译的。GPLv3 全文见 [GPL-3.0](../common/GPL-3.0.txt)，FFmpeg 的致谢与第三方声明同时收录在 [OpenCV 包的 LICENSE-3RD-PARTY.txt](../opencv-python/5.0.0.93-macOS-LICENSE-3RD-PARTY.txt) 中。

相关源码：

- FFmpeg 7.1.1：<https://ffmpeg.org/releases/ffmpeg-7.1.1.tar.xz>
- OpenCV 的 Python 打包与 FFmpeg 构建配方：<https://github.com/opencv/opencv-python>
- FFmpeg 许可说明：<https://ffmpeg.org/legal.html>

**状态：待解决。** FilmClean 2.8.0 的闭源 macOS 包内嵌了 GPLv3 版 FFmpeg。即使本仓库补齐许可文本和源码链接，也不等于 GPLv3 对闭源整体分发的义务已经处理完毕。需要在 2.8.1 中改用不包含 FFmpeg 的 OpenCV（或确定采用 LGPL 兼容的 FFmpeg 构建），重新打包并回归测试。在此之前，不应把 macOS 2.8.0 视为已完成 GPL 合规的版本。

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

对 LGPL 组件的义务仍需在安装包内提供对应许可文本与源码获取方式；本仓库的许可文件需要随下一个 Windows 构建一并进入安装目录。

## 建议的修复顺序

1. 在 macOS 侧重新构建 OpenCV，关闭 `WITH_FFMPEG`，或使用确定是 LGPL 许可的 FFmpeg 构建。
2. 同时确认没有其他 OpenCV 自带库、插件或传递依赖把 GPL 组件带入安装包。
3. 对 macOS 与 Windows 的最终安装包做回归测试，确保照片导入、RAW 解码、导出流程不受影响。
4. 发布 2.8.1 时，将本目录的许可文本一并打入安装包，并在软件内的第三方许可页面呈现。
