# 完整 U-Boot 源码

完整可编译源码包超过 GitHub 单文件 API 限制，因此作为 Release v1.0.0 附件提供：

- 下载页：https://github.com/StephenChowppp/G6611-WebUboot/releases/tag/v1.0.0
- 文件：`g6611-syzygy-m619-src.tar.gz`（43,238,807 字节）
- SHA-256：`02dbf99adcfb1b951113e402d63c7744264f465780a33bcc69d595f1381340c0`
- 解压：`tar -xzf g6611-syzygy-m619-src.tar.gz`，得到 `syzygy-g6611-src/`

该源码树包含 U-Boot v2025.01 + Syzygy M6.19-OPEN overlay + G6611 适配，进入目录后按 `docs/BUILD.md` 配置即可直接编译。

仓库中的 `patches/g6611-syzygy-m619.patch` 是对应上游的纯适配补丁，便于逐行审查。
