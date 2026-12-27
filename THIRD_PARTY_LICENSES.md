# FilmClean 第三方软件与许可声明

最后更新：2026-12-27  
适用安装包：FilmClean 2.8.0（macOS arm64 ZIP、Windows x64 Setup）

本文件汇总 FilmClean 2.8.0 安装包中已核对的第三方软件、版本、许可协议、署名、许可全文位置与源码获取方式。**FilmClean 自研代码是专有软件，本文件不是对 FilmClean 自研代码的开源许可。** 第三方组件仍归其各自版权持有人所有，FilmClean 的商业授权不限制用户依照第三方许可享有的权利。

> 本文档是工程合规整理，不是正式法律意见，也不代表已经完成全部商业合规审计。尚未处理完的事项集中列在第 7 节。

## 1. 上游模型与训练数据

| 组件 | 版本 | 许可 | 安装包内位置 / 许可文件 | 来源 |
| --- | --- | --- | --- | --- |
| film-dust（上游模型权重与说明） | V5 = v0.5.0 r17-ultra；V6 = v0.6.0 r22-dual；两端相同 | 上游项目声明为 MIT；权重涉及训练数据，商业再分发权限尚待确认 | 包内 `models/v5-model.onnx`、`v6-model.onnx`、`v6.mlmodel`；`models/FILM-DUST-LICENSE.txt`、`models/FILM-DUST-THIRD-PARTY.md`、`models/NOTICE.txt`；本仓库：[许可](licenses/film-dust/LICENSE.txt)、[上游第三方说明](licenses/film-dust/THIRD_PARTY_LICENSES.md)、[模型通知](licenses/film-dust/MODEL-NOTICE.txt) | <https://github.com/gradusnikov/film-dust> |
| FILM-AA 数据集 | — | Figshare 记录没有单独列出许可；上游说明指出训练/权重再分发条款未另行声明 | 仅在上述说明与 `models/NOTICE.txt` 中署名，安装包不包含数据集图像、掩码或形状 | <https://doi.org/10.6084/m9.figshare.21803292.v1> |
| FilmDamageSimulator | — | MIT | 通过上游说明署名；安装包不包含其代码 | <https://github.com/daniela997/FilmDamageSimulator> |

说明：FilmClean 独立开发了检测流程、误检抑制、修复、RAW 工作流和桌面交互，并转换/适配了部分模型用于本地推理；底层原始权重来自上游。上游作者另提供主要基于程序化生成缺陷训练的 `r4-procedural` 模型，可降低对 FILM-AA 的直接依赖，但检测效果较弱。是否切换模型是产品与技术决策，需在确认许可后再决定。

## 2. 推理与视觉组件

| 组件 | 版本（macOS / Windows） | 许可 | 许可文件与随包情况 | 源码 |
| --- | --- | --- | --- | --- |
| ONNX Runtime | 1.28.0 / 1.24.4（DirectML 构建） | MIT | [MIT 全文](licenses/onnxruntime/LICENSE.txt)（包内有 `onnxruntime/LICENSE`）；[ThirdPartyNotices.txt](licenses/onnxruntime/ThirdPartyNotices.txt)（两版本内容一致；macOS 包内已包含，Windows 2.8.0 包内缺失，待下一个构建补入） | <https://github.com/microsoft/onnxruntime> |
| DirectML（`DirectML.dll`） | Windows：1.15.4 | Microsoft DirectML 许可条款（专有；允许随应用复制、分发，受条款约束） | Windows 包内有 DLL，但未随附许可文本；本仓库已补：[LICENSE](licenses/directml/LICENSE.txt)、[LICENSE-CODE](licenses/directml/LICENSE-CODE.txt)、[ThirdPartyNotices](licenses/directml/ThirdPartyNotices.txt) | <https://aka.ms/directml>、<https://api.nuget.org/v3-flatcontainer/microsoft.ai.directml/1.15.4/microsoft.ai.directml.nuspec> |
| YuNet 人脸检测模型（`face_detection_yunet_2023mar.onnx`） | 两端相同 | MIT，Copyright (c) 2020 Shiqi Yu | 两个安装包均有模型文件，均未附独立许可文本；本仓库已补：[许可全文](licenses/opencv-yunet/LICENSE.txt) | <https://github.com/opencv/opencv_zoo/tree/main/models/face_detection_yunet> |
| OpenCV | macOS：5.0.0.93（opencv-python 轮子）；Windows：4.13.0.92（opencv-python-headless 轮子） | Apache-2.0（OpenCV）；opencv-python 包装层为 MIT | 包内 `cv2/LICENSE.txt`、`cv2/LICENSE-3RD-PARTY.txt`；本仓库：[OpenCV Apache 许可](licenses/opencv/LICENSE.txt)、macOS [包装层](licenses/opencv-python/5.0.0.93-macOS-LICENSE.txt) / [第三方声明](licenses/opencv-python/5.0.0.93-macOS-LICENSE-3RD-PARTY.txt)、Windows [包装层](licenses/opencv-python/4.13.0.92-Windows-LICENSE.txt) / [第三方声明](licenses/opencv-python/4.13.0.92-Windows-LICENSE-3RD-PARTY.txt) | <https://github.com/opencv/opencv>、<https://github.com/opencv/opencv-python> |
| FFmpeg | macOS：7.1.1（GPLv3-or-later，OpenCV 自带）；Windows：4.4.6（LGPL-2.1-or-later，OpenCV videoio 插件） | macOS：GPL-3.0-or-later；Windows：LGPL-2.1-or-later | 详见专项说明 [licenses/ffmpeg/NOTICE.md](licenses/ffmpeg/NOTICE.md)。许可全文：[GPL-3.0](licenses/common/GPL-3.0.txt)、[LGPL-2.1](licenses/common/LGPL-2.1.txt) | <https://ffmpeg.org/legal.html> |

OpenCV 轮子内部还带有 libjpeg-turbo、libpng、libtiff、libwebp、zlib、protobuf、OpenSSL 等库，具体清单和许可见随包的 `LICENSE-3RD-PARTY.txt`。不同平台的 OpenCV 版本不同，第三方清单也不同，因此本仓库分别保留了两份。

### 2.1 macOS 2.8.0 的 FFmpeg 问题（重点）

macOS 正式安装包中的 FFmpeg 7.1.1 库位于 `Contents/Resources/cv2/.dylibs/`，编译参数含 `--enable-gpl --enable-version3`，二进制报告 `libavcodec license: GPL version 3 or later`。FilmClean 是闭源商业软件，而将 GPLv3 组件随闭源产品一起分发会触发 GPLv3 义务（以及可能的整体作品许可问题）。

- FilmClean 自身目前不调用 FFmpeg 的视频功能；该组件是 OpenCV 轮子带入的传递依赖。
- 补齐许可文本、署名和源码链接只能改善告知义务，**不能自动解决闭源分发与 GPLv3 的冲突**。
- 计划：在 2.8.1 中换用不含 FFmpeg 的 OpenCV，或采用许可明确的 LGPL 构建；重新打包、签名并做功能回归。在这之前，不应将当前 macOS 2.8.0 视为已完成 GPL 合规的版本。

Windows 2.8.0 中的 FFmpeg 插件报告 LGPL-2.1-or-later，不涉及 `--enable-gpl`，但仍需履行 LGPL 的许可文本与源码提供义务。

## 3. 界面与 RAW 处理

| 组件 | 版本 | 许可 | 许可文件 | 说明 |
| --- | --- | --- | --- | --- |
| PySide6-Essentials | 6.11.3（两端） | LGPL-3.0-only OR GPL-2.0-only OR GPL-3.0-only；本产品按 LGPLv3 使用 | [专项说明](licenses/qt/NOTICE.md)；[LGPL-3.0](licenses/common/LGPL-3.0.txt)、[GPL-3.0](licenses/common/GPL-3.0.txt) | 动态链接；官方轮子未修改 |
| shiboken6 | 6.11.3（两端） | 同上 | [专项说明](licenses/qt/NOTICE.md) | 同上 |
| Qt 6.11.3 库（Core、Gui、Widgets、Network、Svg、DBus、PrintSupport） | 6.11.3（macOS 含 DBus/PrintSupport；Windows 含 Core/Gui/Widgets/Network/Svg） | LGPL-3.0-only OR GPL-3.0-only OR commercial；本产品按 LGPLv3 使用 | [专项说明](licenses/qt/NOTICE.md) | 动态库可被用户替换；源码归档链接已核对 |
| rawpy | 0.28.0（两端） | MIT | [rawpy 许可](licenses/rawpy/LICENSE.txt) | 安装包内 `rawpy-0.28.0.dist-info/licenses/`（macOS） |
| LibRaw（rawpy 内置） | 随 rawpy 0.28.0：macOS `libraw_r.25.0.0.dylib`；Windows `raw_r.dll` | LGPL-2.1 / CDDL-1.0 双许可 | [LibRaw 许可全文](licenses/rawpy/LICENSE.LibRaw.txt) | 本声明按 LGPL-2.1 记录；动态链接，许可文本已随 macOS 包附带 |

## 4. 运行时与基础库

| 组件 | 版本（macOS / Windows） | 许可 | 许可文件 |
| --- | --- | --- | --- |
| Python | 3.14（macOS 内嵌 libpython3.14）/ 3.13（Windows python313.dll） | PSF License Agreement（PSF-2.0 家族） | [PSF 许可全文](licenses/python/LICENSE-PSF.txt)（取自 macOS 包内 Python 3.14 `LICENSE.txt`，同样适用于 Python 3.13） |
| NumPy | 2.4.6 / 2.2.6 | BSD-3-Clause | [2.4.6](licenses/numpy/LICENSE-2.4.6.txt)、[2.2.6](licenses/numpy/LICENSE-2.2.6.txt) |
| Pillow | 12.2.0（两端） | MIT-CMU（HPND 风格） | [许可全文](licenses/pillow/LICENSE.txt) |
| cryptography | 49.0.0（macOS）；Windows 随包 | Apache-2.0 OR BSD-3-Clause | [主文件](licenses/cryptography/LICENSE.txt)、[Apache 部分](licenses/cryptography/LICENSE.APACHE.txt)、[BSD 部分](licenses/cryptography/LICENSE.BSD.txt) |
| cffi | 2.0.0（macOS）；Windows 随包 | MIT | [许可全文](licenses/cffi/LICENSE.txt) |
| pycparser | 3.0（macOS）；Windows 随包 | BSD-3-Clause | [许可全文](licenses/pycparser/LICENSE.txt) |
| certifi | 2026.5.20（macOS）；Windows 随包 | MPL-2.0 | [证书包许可](licenses/certifi/LICENSE.txt)、[MPL-2.0 全文](licenses/common/MPL-2.0.txt) |
| OpenSSL（libcrypto / libssl 3） | macOS 3.5.7；Windows 随包 | Apache-2.0 | [OpenSSL 许可](licenses/openssl/LICENSE.txt)（Apache-2.0 全文亦见 [common/Apache-2.0.txt](licenses/common/Apache-2.0.txt)） |
| Tcl / Tk | macOS 9.0；Windows 8.6（tcl86t/tk86t） | Tcl/Tk 风格 BSD 许可 | [macOS Tcl 9.0](licenses/tcl-tk/macOS-9.0-Tcl-license.terms)、[macOS Tk 9.0](licenses/tcl-tk/macOS-9.0-Tk-license.terms)、[Windows](licenses/tcl-tk/Windows-license.terms) |
| ncurses（libncurses/form/menu/panel） | macOS 随包（soname 6） | MIT 风格许可 | [许可全文](licenses/ncurses/COPYING.txt) |
| zstd（libzstd） | macOS 1.5.7；Windows 随 zstandard/Nuitka 相关组件 | BSD-3-Clause | [许可全文](licenses/zstd/LICENSE.txt) |
| libffi | Windows `libffi-8.dll` | MIT | [许可全文](licenses/libffi/LICENSE.txt) |
| zlib | Windows `zlib1.dll`（macOS 由系统/Python 提供） | zlib License | [许可全文](licenses/zlib/LICENSE.txt) |
| Microsoft Visual C++ 运行时（vcruntime140、msvcp140、vcomp140 等） | Windows 随包 | Microsoft 可再分发运行时条款 | 不属于开源组件；再分发受 Microsoft 许可约束：<https://visualstudio.microsoft.com/license-terms/> |

## 5. 构建工具与内嵌运行时代码

| 组件 | 版本 / 范围 | 许可 | 许可文件 | 说明 |
| --- | --- | --- | --- | --- |
| Cython | 3.3.2（macOS 构建环境与 `.so` 中 runtime 标记） | Apache-2.0 | [许可全文](licenses/cython/LICENSE.txt) | 用于把 FilmClean 自有 Python 模块编译为本地扩展；Cython runtime 随 `.so` 分发 |
| Nuitka | 4.3（Windows 构建） | AGPL-3.0 + Nuitka Runtime Library Exception；也提供商业许可 | [AGPL-3.0 全文](licenses/nuitka/LICENSE-AGPL-3.0.txt)、[Runtime Library Exception](licenses/nuitka/LICENSE-RUNTIME.txt)、[NOTICE](licenses/nuitka/NOTICE.txt) | Runtime Library Exception 允许用 Nuitka 编译专有程序，输出程序不因此必须采用 AGPL；Windows `FilmClean.exe` 内嵌 Nuitka runtime |

Windows 构建环境中还安装了下列 Python 组件。构建脚本会把它们的许可文件复制到安装目录的 `licenses/` 下；其中部分主要用于构建或运行时工具链，不一定全部参与最终运行。本仓库 `licenses/windows-extra/` 保留了这些许可原文，并额外补齐了构建清单中出现的 flatbuffers 许可：

| 组件 | 版本（requirements / 构建脚本） | 许可 | 许可位置 |
| --- | --- | --- | --- |
| coloredlogs | 15.0.1 | MIT | [coloredlogs](licenses/windows-extra/coloredlogs/LICENSE.txt) |
| humanfriendly | 10.0 | MIT | [humanfriendly](licenses/windows-extra/humanfriendly/LICENSE.txt) |
| mpmath | 1.3.0 | BSD-3-Clause | [mpmath](licenses/windows-extra/mpmath/LICENSE) |
| packaging | 26.0 | Apache-2.0 OR BSD-2-Clause | [packaging](licenses/windows-extra/packaging/LICENSE) 及同目录 `LICENSE.APACHE`、`LICENSE.BSD` |
| pip | 随 Windows 构建环境 | MIT（含随附第三方许可） | [pip](licenses/windows-extra/pip/LICENSE.txt) 及同目录其他文件 |
| protobuf | 6.33.5 | BSD-3-Clause | [protobuf](licenses/windows-extra/protobuf/LICENSE) |
| pyreadline3 | 3.5.4 | BSD-3-Clause | [pyreadline3](licenses/windows-extra/pyreadline3/LICENSE.md) |
| sympy | 1.14.0 | BSD-3-Clause | [sympy](licenses/windows-extra/sympy/LICENSE) |
| zstandard | 随 Nuitka 构建环境 | BSD-3-Clause | [zstandard](licenses/windows-extra/zstandard/LICENSE) |
| flatbuffers | 25.12.19 | Apache-2.0 | [flatbuffers](licenses/windows-extra/flatbuffers/LICENSE.txt)（仓库补充） |

## 6. 许可全文与源码获取

所有许可全文集中在 [`licenses/`](licenses/) 目录：

- `licenses/common/`：GNU LGPL-3.0、LGPL-2.1、GPL-3.0、AGPL-3.0、Apache-2.0、MPL-2.0 的完整文本；
- 其余子目录按组件收录前述文件（MIT/BSD 等短许可直接放在对应组件目录）。

需要源码的弱 copyleft 组件：

| 组件 | 对应源码 |
| --- | --- |
| Qt 6.11.3（qtbase、qtsvg） | <https://download.qt.io/official_releases/qt/6.11/6.11.3/submodules/>（qtbase-everywhere-src-6.11.3.tar.xz、qtsvg-everywhere-src-6.11.3.tar.xz） |
| PySide6 / Shiboken6 6.11.3 | <https://download.qt.io/official_releases/QtForPython/pyside6/PySide6-6.11.3-src/pyside-setup-everywhere-src-6.11.3.tar.xz>；Git 镜像标签 <https://github.com/qtproject/pyside-pyside-setup/tree/v6.11.3> |
| LibRaw（随 rawpy 0.28.0） | rawpy 源码包内含 LibRaw 来源信息：<https://pypi.org/project/rawpy/0.28.0/#files>；上游：<https://www.libraw.org/download> |
| FFmpeg（Windows 2.8.0 的 LGPL 构建） | <https://ffmpeg.org/releases/ffmpeg-4.4.6.tar.xz>；打包配方见 <https://github.com/opencv/opencv-python> |
| FFmpeg（macOS 2.8.0 的 GPL 构建，待替换） | <https://ffmpeg.org/releases/ffmpeg-7.1.1.tar.xz>（仅用于说明现状，不代表已满足 GPL 义务） |

Qt/PySide6 的动态库替换方式、[LGPLv3](licenses/common/LGPL-3.0.txt) 文本和版权说明见 [licenses/qt/NOTICE.md](licenses/qt/NOTICE.md)。若官方链接变更，或需要与某个安装包对应的构建记录、补丁说明与源码副本，请通过本仓库 Issues 联系，我们会提供可行的获取方式。

## 7. 当前状态、已知限制与待办

以下事项是核对 FilmClean 2.8.0 实际安装包后确认的，**尚未全部解决**：

1. **macOS 2.8.0 内含 GPLv3 版 FFmpeg 7.1.1。** 这是当前最优先的结构性合规问题。需在 2.8.1 中移除或替换为许可兼容的 OpenCV 构建，不能仅靠补许可文件解决。在修复前，建议暂停继续分发 macOS 2.8.0，并避免把它宣传为“许可已全部处理完毕”的版本。
2. **V5 / V6 模型权重的训练数据再分发权尚未确认。** film-dust 的代码与权重上游声明为 MIT，但上游说明指出 FILM-AA 数据集本身没有单独许可字段，基于它训练的权重能否随商业软件再分发仍需询问上游作者及数据权利人。该事项不因闭源、开源或更换下载平台而消失。
3. **安装包内的许可文件尚不完整。** 核对结果：
   - macOS 2.8.0：已包含 film-dust 许可/第三方说明、ONNX Runtime MIT 与 ThirdPartyNotices、OpenCV 包装层与第三方声明、rawpy/LibRaw、NumPy、Pillow、cryptography、cffi、pycparser、certifi、Python 许可；**缺少** Qt/PySide6/Shiboken6 的 LGPL 文本与源码说明、YuNet 许可、Cython 许可、GPL-3.0 文本等。
   - Windows 2.8.0：安装目录的 `licenses/` 已包含 Nuitka、OpenCV、rawpy/LibRaw、NumPy、Pillow、cryptography、cffi、pycparser、certifi、Python 第三方包等的一批许可；**缺少** ONNX Runtime 的 MIT/ThirdPartyNotices、DirectML 许可、Qt/PySide6/Shiboken6 的 LGPL 文本与源码说明、YuNet 许可、FFmpeg 的 LGPL 文本与源码说明等。构建脚本只扫描 `.dist-info` 里的许可文件，导致这些放在包内的许可没被打包。
   - 本仓库补齐文本不等同于安装包已附带；下一个 2.8.1 构建需要把 `licenses/` 一并打进两个安装包，并增加软件内的第三方许可页面。
4. **逐文件完整依赖审计尚未完成。** 目前核对了主要组件及可执行文件层面的许可标记；Qt 库内部的第三方组件、OpenCV 轮子中每个 `.dylib/.dll` 的传递依赖、Windows 最终安装包与构建产物的逐字节一致性仍需后续核对。不能仅凭本文件就认定已完成全部商业合规审计。
5. **本文件不构成法律意见。** 涉及 GPLv3、模型训练数据权利和 LGPL 具体履行方式的问题，建议在上线规模扩大前请专业律师复核。

## 8. 本次核对依据

- 直接解压公开的 `FilmClean-2.8.0-macOS-arm64.zip`，检查 `Contents/Resources`、`Frameworks`、`models` 与 `cv2/.dylibs`。
- 检查与 `FilmClean-2.8.0-Windows-x64-Setup.exe` 同一构建批次生成的 Windows standalone 产物：核对 `licenses/`、Qt/DirectML/ONNX Runtime/OpenCV 动态库、Python 版本与模型文件，并用 `strings` 检查 FFmpeg 的许可标记。
- 许可原文优先取自安装包或构建产物自身；缺失部分从组件官方仓库、GNU/SPDX、Qt 官方下载站与 NuGet 取得，链接已在 2026-12-27 核对。
- 公开 Release 同时提供 `SHA256SUMS.txt` 供下载后校验安装包。

如需反馈许可问题或补充缺失署名，请在本仓库 Issues 留言，并注明组件名称、版本与所在安装包。
