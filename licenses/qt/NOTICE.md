# Qt、PySide6 与 Shiboken6 许可说明

本说明适用于 FilmClean 2.8.0 的 macOS arm64 与 Windows x64 安装包。

## 随包分发的组件

| 组件 | 版本 | 许可 | macOS 位置 | Windows 位置 |
| --- | --- | --- | --- | --- |
| PySide6-Essentials | 6.11.3 | LGPL-3.0-only OR GPL-2.0-only OR GPL-3.0-only | `FilmClean-2.8.0.app/Contents/Resources/PySide6/` | `PySide6/`、`pyside6.abi3.dll` |
| shiboken6 | 6.11.3 | LGPL-3.0-only OR GPL-2.0-only OR GPL-3.0-only | `FilmClean-2.8.0.app/Contents/Resources/shiboken6/` | `shiboken6/`、`shiboken6.abi3.dll` |
| Qt Core、Gui、Widgets、Network、Svg、DBus、PrintSupport | 6.11.3 | LGPL-3.0-only OR GPL-3.0-only OR commercial | `FilmClean-2.8.0.app/Contents/Resources/PySide6/Qt/lib/` | `qt6core.dll`、`qt6gui.dll`、`qt6widgets.dll`、`qt6network.dll`、`qt6svg.dll` |

FilmClean 按 **LGPLv3** 的条款接收和再分发这些组件（PySide6 与 Shiboken6 的 wheel 元数据同时列出 GPL 选项，本项目不使用 GPL 选项）。

- 许可全文：[LGPL-3.0](../common/LGPL-3.0.txt)、[GPL-3.0](../common/GPL-3.0.txt)
- 版权：Qt 与 Qt for Python 的版权归 The Qt Company Ltd.、Qt for Python Team 及各贡献者所有。具体版权持有人与年份以对应源码文件为准。
- 许可元数据：可查看安装包内 `pyside6_essentials-6.11.3.dist-info/METADATA` 与 `shiboken6-6.11.3.dist-info/METADATA`（macOS 包内保留）。

## 动态链接与可替换性

Qt、PySide6 与 Shiboken6 均以独立的动态库形式随包分发，没有与 FilmClean 的自研代码静态合并：

- **macOS：** Qt 以 framework 形式位于 `Contents/Resources/PySide6/Qt/lib/`；绑定模块位于 `Contents/Resources/PySide6/*.abi3.so`、`Contents/Resources/shiboken6/`。用户可以用自己构建的兼容版本替换这些文件。安装包使用 ad-hoc 签名，替换库后需要在本机重新做 ad-hoc 签名才能正常启动。
- **Windows：** Qt 动态库与绑定模块位于安装目录，用户可以用兼容的 Qt/PySide6 DLL 替换对应文件。

FilmClean 的商业授权仅针对 FilmClean 自研部分，不限制用户依据 LGPLv3 使用、研究、修改或再分发这些第三方库，也不限制为调试此类修改而进行的逆向工程。

## 对应源码

以下为与本安装包版本对应的官方源码归档。链接已于 2026-12-27 核对可访问：

- **Qt 6.11.3 模块源码目录**
  <https://download.qt.io/official_releases/qt/6.11/6.11.3/submodules/>
  - 包含 QtCore、QtDBus、QtGui、QtNetwork、QtPrintSupport、QtWidgets 的 qtbase：
    <https://download.qt.io/official_releases/qt/6.11/6.11.3/submodules/qtbase-everywhere-src-6.11.3.tar.xz>
  - 包含 QtSvg 的 qtsvg：
    <https://download.qt.io/official_releases/qt/6.11/6.11.3/submodules/qtsvg-everywhere-src-6.11.3.tar.xz>
- **PySide6 与 Shiboken6 6.11.3 源码**
  <https://download.qt.io/official_releases/QtForPython/pyside6/PySide6-6.11.3-src/pyside-setup-everywhere-src-6.11.3.tar.xz>
  - Git 镜像归档：<https://github.com/qtproject/pyside-pyside-setup/archive/refs/tags/v6.11.3.tar.gz>
  - 代码仓库：<https://code.qt.io/cgit/pyside/pyside-setup.git/>

上述源码为本项目实际使用的官方 6.11.3 版本；FilmClean 未修改这些 Qt/PySide6/Shiboken6 二进制文件。若官方下载地址变更，或需要与安装包对应的构建记录、补丁说明，请通过仓库 Issues 联系我们。

## 当前安装包的实际情况

FilmClean 2.8.0 的两个安装包都还未附带完整的 Qt/PySide6/Shiboken6 LGPL 许可文本（Windows 包的 `licenses/PySide6_Essentials/` 中只有商业许可指引，macOS 包没有 Qt 许可文件）。本仓库已补齐许可文本与源码获取方式，但还需要在下一个构建版本中把它们真正放进安装包，并同步到软件内的“关于/第三方许可”入口。
