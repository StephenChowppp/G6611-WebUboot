# G6611-WebUboot

ZTE G6611（ZX279132，VID=147）专用 **Syzygy U-Boot M6.19-OPEN / SOBS v1.0** 适配方案与预编译产物。

目标：不拆机、不接 TTL，**断电后上电前按住面板 WPS（或 WLAN/Wi-Fi）按键约 30 秒 → 直接进入带 Web 页面的 U-Boot Recovery**；不按任何按键时则快速返回原厂启动流程，正常启动原厂 G6611 Linux 固件。

> 本方案已在实机 ZTE G6611 上完成刷入、按键触发、无按键回原厂、Web 双槽升级 U-Boot 的完整验证。

## 已验证特性

| 功能 | 结果 |
|---|---|
| 按住 WPS 上电进入 U-Boot | ✅ `boot_mode:"wps"` / `recovery_reason:"wps_wlan_key"` / `keys.wps:"PRESSED"` |
| 不按键上电正常启动原厂系统 | ✅ 两槽 fast-return 返回 `rc=0x0`，原厂 Stage-2 `bootzpon` 继续启动 `Linux G6611 4.19.136` |
| Web Recovery 页面 | ✅ `http://192.168.1.1`，DHCP 自动分配，4 个 LAN 口可用 |
| Web 升级 U-Boot | ✅ `POST /uboot-update?slot=both` 同时写入 Slot A/B，返回 `slot_a_ok:true`、`slot_b_ok:true` |
| 板级识别 | ✅ `ZTE ZXHN G6611 (ZX279132)`，`psci_ready:true` |
| 网口驱动 | ✅ G6611 4×内部 GEPHY（PHY 0xa..0xd） |
| 关键启动分区布局 | ✅ 保留原厂 `0x01700000` fence 起点与 `kernel 0x01700000 + 40 MiB` 起点/长度 |

## 为什么必须按住约 30 秒？

原厂 Stage-2 从冷上电到把控制权交给 U-Boot 入口大约需要 20 多秒。G6611 版 Syzygy 在入口处检测按键（20 ms 去抖）；如果只按 1～2 秒就松手，程序执行检测时按键早已释放，会走无按键路径返回原厂启动。

正确操作：**插电前按住 WPS 或 WLAN 键，插电后继续按住约 30 秒再松手。**

## 仓库内容

| 路径 | 说明 |
|---|---|
| `bin/g6611-syzygy-m619-uimg.bin` | 预编译 G6611 版 Syzygy U-Boot M6.19-OPEN uImage（262,144 字节，含无按键 fast-return 与按键恢复逻辑） |
| `bin/g6611-install-syzygy-uboot` | 静态 ARM64 一键安装器（内嵌上述 uImage，用于从原厂 root shell 刷入） |
| `installer/g6611-install-uboot.c` | 上述安装器源码 |
| `patches/g6611-syzygy-m619.patch` | 在 `U-Boot v2025.01 + Syzygy uboot 分支（M6.19-OPEN）` 上的 G6611 适配补丁 |
| `docs/DESIGN.md` | 启动链路、按键检测、fast-return、分区和板级适配细节 |
| `docs/BUILD.md` | 从干净源码应用补丁并构建的方法 |
| `docs/VERIFICATION.md` | 实机串口、Web API、按键冷启动和无按键原厂启动验证记录 |
| `LICENSE` | 上游 Syzygy 的 `MITNC-1.0` 许可证（含禁止条款与署名要求） |

### 完整源码下载

完整可编译的 U-Boot 适配源码包（42 MB，已包含 U-Boot v2025.01 + Syzygy M6.19-OPEN overlay + G6611 适配）作为 [Release v1.0.0](https://github.com/StephenChowppp/G6611-WebUboot/releases/tag/v1.0.0) 的附件提供：

- 附件名：`g6611-syzygy-m619-src.tar.gz`
- SHA-256：`02dbf99adcfb1b951113e402d63c7744264f465780a33bcc69d595f1381340c0`
- 解压：`tar -xzf g6611-syzygy-m619-src.tar.gz`（得到 `syzygy-g6611-src/`）
- 编译：进入解压目录后按 `docs/BUILD.md` 的配置步骤即可直接 `make`；`patches/g6611-syzygy-m619.patch` 是相对上游的纯补丁，便于审查改动。

## 预编译文件校验

```text
a788bf8507e998df40a135aebc44d71045360df80d5e2630a3b869509f79ef46  bin/g6611-syzygy-m619-uimg.bin
2a8a23b17697ab461bbf8c93eed086222338cef702289c4ef6cf1286daa5796a  bin/g6611-install-syzygy-uboot
```

## 使用方式

### 1. 进入 Web U-Boot（日常使用）

1. 拔掉 G6611 电源。
2. 按住面板 **WPS** 按钮（或 WLAN/Wi-Fi 按钮）不松手。
3. 插上电源，**保持按住约 30 秒**后再松手。
4. 电脑接到任意 LAN 口（DHCP），浏览器访问 `http://192.168.1.1`。
5. 可访问 `http://192.168.1.1/status` 核对状态：按键触发时显示 `boot_mode:"wps"`、`recovery_reason:"wps_wlan_key"`。

### 2. 退出 Recovery，正常回原厂系统

松开按键后，在 Web 页面点击重启，或：

```bash
curl -X POST http://192.168.1.1/reboot
```

等待原厂系统启动完成（约 40 秒）。之后 `http://192.168.1.1/status` 关闭、`ping 192.168.1.1` 恢复原厂 TTL 响应。

### 3. 从原厂 root shell 首次刷入（如需重刷/移植到另一台 G6611）

将 `bin/g6611-install-syzygy-uboot` 传到原厂系统 `/tmp/` 并执行：

```bash
chmod +x /tmp/g6611-install-syzygy-uboot
/tmp/g6611-install-syzygy-uboot --ip 192.168.1.1 --flash --reboot
```

安装器会先备份 mtd1、校验 Stage-1/Stage-2/PSCI 匹配，再按 `Slot B → Slot A → Env → Stage-2 blk3 → Stage-2 blk4` 顺序写入并整片回读校验。仅适用于 G6611 原厂 Stage-2；不要用 G7615 安装器替代。

### 4. Web 升级 U-Boot（双槽）

```bash
# 1) 上传到 Recovery 内存，记录返回的 sha256
curl -F "file=@bin/g6611-syzygy-m619-uimg.bin" http://192.168.1.1/upload

# 2) 用 sha256 前 8 位确认并同时写入 Slot A/B
curl -X POST "http://192.168.1.1/uboot-update?slot=both&confirm=<sha256前8位>&ip=192.168.1.1"

# 3) 重启
curl -X POST http://192.168.1.1/reboot
```

## 分区布局说明

- mtd1（3 MiB）结构与原厂保持兼容，仅使用 Syzygy 安装器约定的尾部块和 Slot：
  - Stage-1 所在区域 `[0x000000..0x060000)` 不动
  - U-Boot Slot A：`0x001c0000`，256 KiB
  - U-Boot Slot B：`0x00220000`，256 KiB
  - Env：`0x00280000`
  - 原厂 Stage-2 尾部 `blk3/blk4`（`0x060000` / `0x080000`）写入 `bootzpon` 钩子与 `o=run m6_a; run m6_b` 环境
- 启动关键分区：
  - `SYZYGY_FENCE_MIN_OFF = 0x01700000`（保留原厂 factory 只读边界）
  - 默认 `zwrt-full` 布局：`kernel = 0x01700000 + 40 MiB`（与原厂 kernel1 一致），`ubi = 0x03f00000 + 192 MiB`（末尾 1 MiB 为 BBT 保留）
  - 正常无按键启动不写任何 Flash 分区，原厂系统与数据保持原状；只有用户主动通过 Web Recovery 刷写固件时才按该布局写入。
- 原厂完整 mtd1 备份保存在 `D:\G6611-Backup`（未改动）。

## 许可与致谢

- 基于 [ASDguy9527/Syzygy](https://github.com/ASDguy9527/Syzygy) `uboot` 分支 **M6.19-OPEN** 与 U-Boot v2025.01 适配。
- Syzygy 原创部分采用 `MITNC-1.0` 许可证，详见 `LICENSE`；使用、分发或再发布请保留上游署名与许可证条款。
- 适配要点参考了 G6611 原厂固件/设备备份，以及 [fxfall/zwrt-uboot](https://github.com/fxfall/zwrt-uboot) 的 G6611 硬件初始化资料。