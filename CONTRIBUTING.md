# 参与贡献

感谢你帮助改进 FilmClean 和 `labs/` 工具。

## Issue

- **产品使用/功能建议：** 先搜索已有 Issue，附系统、FilmClean 版本、显卡（Windows）、操作步骤和报错；功能建议请说明使用场景。
- **开源工具问题：** 在 Issue 中注明 `labs/` 模块，并尽量给出最小复现和使用的库版本。
- 不要在公开 Issue 中上传未经授权的客片、真实 RAW 文件、个人 LCP 配置、激活码、令牌或私钥。安全漏洞请按 [SECURITY.md](SECURITY.md) 私下报告。

## Pull Request

主仓库接受 `labs/` 下的工具代码、测试、构建/合规脚本和文档贡献，也接受主仓库 README、第三方许可说明等文档修正。FilmClean 产品的检测、修复、模型权重和授权系统是闭源专有代码，不接受这些部分的代码 PR。

一个 PR 只做一件事，附上复现步骤和测试。`labs/` 下本地运行：

```sh
cd labs
PYTHONPATH=src python -m unittest discover -s tests -v
bash -n tools/build_opencv_macos_noffmpeg.sh
bash -n native/build_rawbridge.sh
```

持续集成会在 `labs/` 目录运行 Python 测试和 macOS RAW 桥构建。**不要提交**：

- FilmClean 的检测、修复、模型权重、界面或授权代码；
- 真实客片、未授权照片、个人配置、密钥、令牌、管理员数据；
- 从网络下载的第三方二进制包或源码（构建脚本在本地下载并校验）。

新依赖需要与 Apache-2.0 兼容，并在 `labs/pyproject.toml` 中声明版本和用途。

## 开发者贡献许可

`labs/` 工具使用 Apache-2.0。请用 `git commit -s` 添加 Signed-off-by（Developer Certificate of Origin），确认你拥有提交内容的权利并同意按 Apache-2.0 授权。如果你代表雇主贡献，请确认你已有相应授权。产品文档修正不改变 FilmClean 产品的专有许可。

## 行为与安全问题

请遵守 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。安全漏洞不要公开提 Issue，按 [SECURITY.md](SECURITY.md) 私下报告。
