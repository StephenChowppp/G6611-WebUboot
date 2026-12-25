# 完整 U-Boot 源码

完整可编译源码包超过 GitHub 单文件 API 限制，因此作为 Release v1.0.1 附件提供：

- 下载页：https://github.com/StephenChowppp/G6611-WebUboot/releases/tag/v1.0.1
- 文件：`g6611-syzygy-m619-src.tar.gz`（43,233,657 字节）
- SHA-256：`8799dbba160fe0ae7c92bd9e9fe4b5dd4d3b6a000ab9a03537fb0a7df4b705f7`
- 解压：`tar -xzf g6611-syzygy-m619-src.tar.gz`，得到 `syzygy-g6611-src/`

该源码树包含 U-Boot v2025.01 + Syzygy M6.19-OPEN overlay + G6611 适配 + v1.0.1 冷启动修复（无按键 `g7615boot auto` 直接启动 ZWRT），进入目录后按 `docs/BUILD.md` 配置即可直接编译。

仓库中的 `patches/g6611-syzygy-m619.patch` 是对应上游的纯适配补丁，便于逐行审查。
