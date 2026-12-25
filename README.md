# G6611-WebUboot

ZTE G6611（ZX279132，VID=147）专用 **Syzygy U-Boot M6.19-OPEN / SOBS v1.0** 适配方案与预编译产物。

目标：不拆机、不接 TTL，**断电后上电前按住面板 WPS（或 WLAN/Wi-Fi / RESET）按键约 30 秒 → 直接进入带 Web 页面的 U-Boot Recovery**；不按任何按键时，由 Syzygy U-Boot 的 `g7615boot auto` 直接加载 Flash 中已刷入的 **ZWRT 共享 UBI 固件**，解决 v1.0.0 关机再开机无法启动的问题。

> **v1.0.1 冷启动修复**：v1.0.0 在无按键时走 fast-return 返回原厂 `bootzpon`，而原厂 `bootzpon` 只能启动 ZTE 签名封装的原厂 FIT，无法启动普通 ZWRT FIT；因此通过 Web Recovery 刷入 ZWRT 后，RAM 直启可以正常使用，但**关机重新上电后就会卡在原厂 Stage-2，无法进入 ZWRT**。v1.0.1 已改为与 G7615A 相同的模式：无按键冷启动留在 Syzygy，执行 `g7615boot auto` 从 Flash 加载已安装固件（自动按当前分区预设修正 DTB），按键仍进入 Web Recovery。

## 已验证与待确认

| 功能 | 状态 |
|---|---|
| 按住 WPS 上电进入 U-Boot Web Recovery | ✅ v1.0.0 实机验证通过（`boot_mode:"wps"` / `recovery_reason:"wps_wlan_key"`） |
| Web Recovery 页面 `http://192.168.113.1` | ✅ v1.0.0 实机验证通过，DHCP 自动分配，4 个 LAN 口可用 |
| Web 升级 U-Boot（Slot A/B 双槽） | ✅ v1.0.0 实机验证通过：`POST /uboot-update?slot=both` 返回 `slot_a_ok:true`、`slot_b_ok:true` |
| 板级识别 / PSCI / 4×内部 GEPHY | ✅ v1.0.0 实机验证通过（`ZTE ZXHN G6611 (ZX279132)`，`psci_ready:true`） |
| 无按键冷启动直接启动 ZWRT 固件 | 🔧 v1.0.1 修复：无按键分支由 fast-return 改为 `mode=3 auto-directboot`，与 G7615A 已验证逻辑一致；反汇编已确认指令路径，**待刷入本版 U-Boot 后断电重上电实测确认** |
| 按键冷启动进入 Web Recovery（v1.0.1） | 🔧 按键分支保持原逻辑未改动，待升级后一并确认 |

## 为什么必须按住约 30 秒？

原厂 Stage-2 从冷上电到把控制权交给 U-Boot 入口大约需要 20 多秒。G6611 版 Syzygy 在入口处检测按键（20 ms 去抖）；如果只按 1～2 秒就松手，程序执行检测时按键早已释放，会走无按键路径（v1.0.1 为直接启动 ZWRT 固件）。

正确进入 Recovery 的操作：**插电前按住 WPS（或 WLAN / RESET）键，插电后继续按住约 30 秒再松手。**

## 仓库内容

| 路径 | 说明 |
|---|---|
| `bin/g6611-syzygy-m619-uimg.bin` | 预编译 G6611 版 Syzygy U-Boot M6.19-OPEN uImage（262,144 字节，v1.0.1：无按键 `g7615boot auto` 直接启动 ZWRT + 按键 Web Recovery） |
| `bin/g6611-install-syzygy-uboot` | 静态 ARM64 一键安装器（内嵌上述 v1.0.1 uImage，用于从原厂 root shell 刷入） |
| `installer/g6611-install-uboot.c` | 上述安装器源码（编译时内嵌 uImage） |
| `patches/g6611-syzygy-m619.patch` | 在 `U-Boot v2025.01 + Syzygy uboot 分支（M6.19-OPEN）` 上的 G6611 适配补丁（v1.0.1 已更新 `lowlevel_init.S`） |
| `docs/DESIGN.md` | 启动链路、按键检测、auto-directboot、分区和板级适配细节 |
| `docs/BUILD.md` | 从干净源码应用补丁并构建的方法 |
| `docs/VERIFICATION.md` | v1.0.0 实机记录与 v1.0.1 静态验证/待实测项 |
| `LICENSE` | 上游 Syzygy 的 `MITNC-1.0` 许可证（含禁止条款与署名要求） |

### 完整源码下载

完整可编译的 U-Boot 适配源码包（约 41 MiB，已包含 U-Boot v2025.01 + Syzygy M6.19-OPEN overlay + G6611 适配 + v1.0.1 冷启动修复）作为 [Release v1.0.1](https://github.com/StephenChowppp/G6611-WebUboot/releases/tag/v1.0.1) 的附件提供：

- 附件名：`g6611-syzygy-m619-src.tar.gz`
- 大小：43,233,657 字节
- SHA-256：`8799dbba160fe0ae7c92bd9e9fe4b5dd4d3b6a000ab9a03537fb0a7df4b705f7`
- 解压：`tar -xzf g6611-syzygy-m619-src.tar.gz`（得到 `syzygy-g6611-src/`）
- 编译：进入解压目录后按 `docs/BUILD.md` 的配置步骤即可直接 `make`；`patches/g6611-syzygy-m619.patch` 是相对上游的纯补丁，便于审查改动。

## 预编译文件校验

```text
e77722453b1200522710f5a60bb1ffdcf953c6200b9e670b89bccec60def7e4a  bin/g6611-syzygy-m619-uimg.bin
8c12e601bc00526201835aacf4051f74e220391e39aadf7b9a623b1586740d46  bin/g6611-install-syzygy-uboot
```

完整校验见 `SHA256SUMS`。

## 使用方式

### 1. 进入 Web U-Boot（升级 U-Boot / 刷写固件 / Failsafe）

1. 拔掉 G6611 电源。
2. 按住面板 **WPS** 按钮（或 WLAN/Wi-Fi、RESET 按钮）不松手。
3. 插上电源，**保持按住约 30 秒**后再松手。
4. 电脑接到任意 LAN 口（DHCP），浏览器访问 `http://192.168.113.1`。
5. 可访问 `http://192.168.113.1/status` 核对状态：按键触发时显示 `boot_mode:"wps"`、`recovery_reason:"wps_wlan_key"`。

### 2. 升级 U-Boot 后正常启动（v1.0.1）

升级 U-Boot 后，不按任何按键重新上电/重启，Syzygy 会执行 `g7615boot auto`，自动按当前分区预设（`zwrt-full` / `unified-242m` / `openwrt-single-ubi`）从 Flash 加载已安装的 ZWRT 固件。**不需要每次开机都按住按键，也不会再返回原厂 `bootzpon`。**

如果 Flash 中没有可引导的 ZWRT 固件，`g7615boot auto` 会自动进入 Web Recovery，方便重新刷写固件。

在 Web Recovery 中，松开按键后点击重启或执行：

```bash
curl -X POST http://192.168.113.1/reboot
```

会按正常无按键流程启动 ZWRT 固件（约 40 秒）。

### 3. 从原厂 root shell 首次刷入（重刷/另一台 G6611）

将 `bin/g6611-install-syzygy-uboot` 传到原厂系统 `/tmp/` 并执行：

```bash
chmod +x /tmp/g6611-install-syzygy-uboot
/tmp/g6611-install-syzygy-uboot --ip 192.168.113.1 --flash --reboot
```

安装器会先备份 mtd1、校验 Stage-1/Stage-2/PSCI 匹配，再按 `Slot B → Slot A → Env → Stage-2 blk3 → Stage-2 blk4` 顺序写入并整片回读校验。仅适用于 G6611 原厂 Stage-2；不要用 G7615 安装器替代。

> 注意：v1.0.1 U-Boot 默认按 **ZWRT 共享 UBI 固件**布局引导。若刷入 U-Boot 后尚未刷 ZWRT 固件，设备会停留在 Web Recovery（不会自动回到原厂系统），请在 Web Recovery 的固件页刷入 G6611 共享固件。需要长期保留原厂系统启动时请使用 v1.0.0。

### 4. 已有 Syzygy Recovery 升级 U-Boot（双槽，推荐）

```bash
# 1) 上传到 Recovery 内存，记录返回的 sha256（v1.0.1 前缀应为 e7772245）
curl -F "file=@bin/g6611-syzygy-m619-uimg.bin" http://192.168.113.1/upload

# 2) 用 sha256 前 8 位确认并同时写入 Slot A/B
curl -X POST "http://192.168.113.1/uboot-update?slot=both&confirm=e7772245&ip=192.168.113.1"

# 3) 重启（之后不按键上电即自动启动 ZWRT 固件）
curl -X POST http://192.168.113.1/reboot
```

也可以直接在 Web Recovery 页面选择本仓库的 `bin/g6611-syzygy-m619-uimg.bin` 上传并更新双槽。

> **Recovery IP 说明**：本仓库 uImage 内嵌的默认 Recovery IP 是 `192.168.113.1`；如果你之前用安装器 `--ip 192.168.1.1` 刷过，当前 Recovery 可能是 `192.168.1.1`。把上面命令中的 `192.168.113.1` 换成你当前能打开的 IP 即可；`uboot-update` 的 `ip=` 参数会同时决定升级后新 U-Boot 的 Recovery IP，例如想保持 `192.168.1.1` 就写 `ip=192.168.1.1`，省略则保留 uImage 默认的 `192.168.113.1`。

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
  - 共享固件支持的三套 Syzygy 预设：`zwrt-full`、`unified-242m`、`openwrt-single-ubi`；`g7615boot auto` 会按当前活动预设修正 DTB 分区后启动
  - 正常无按键启动只读加载已刷入的 ZWRT 固件，不写 Flash 分区；只有用户主动通过 Web Recovery 刷写固件时才按所选布局写入。
- 原厂完整 mtd1 备份保存在 `D:\G6611-Backup`（未改动）。

## 许可与致谢

- 基于 [ASDguy9527/Syzygy](https://github.com/ASDguy9527/Syzygy) `uboot` 分支 **M6.19-OPEN** 与 U-Boot v2025.01 适配。
- Syzygy 原创部分采用 `MITNC-1.0` 许可证，详见 `LICENSE`；使用、分发或再发布请保留上游署名与许可证条款。
- 适配要点参考了 G6611 原厂固件/设备备份，以及 [fxfall/zwrt-uboot](https://github.com/fxfall/zwrt-uboot) 的 G6611 硬件初始化资料。
