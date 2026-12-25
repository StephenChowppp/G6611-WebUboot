# 验证记录

## v1.0.0（2026-12-24 实机验证，历史记录）

测试设备：ZTE G6611（ZX279132，原厂 Linux 4.19.136，SPI-NAND MT29F2G01ABAGD 256 MiB）  
固件：`g6611-syzygy-m619-uimg.bin`（v1.0.0，SHA-256 `a788bf85...f79ef46`）

> 注意：以下 1–4 节记录的是 **v1.0.0** 的行为（无按键 fast-return 回原厂系统）。v1.0.1 已把无按键路径改为 `g7615boot auto` 直接启动 ZWRT，见第 5 节。

### 1. 按键冷启动进入 Web U-Boot（实测通过）

操作：拔电 → 按住 WPS → 插电保持按住约 30 秒 → 释放后访问 `http://192.168.113.1/status`。

返回关键字段：

```json
{
  "spec": "SOBS-1.0",
  "uboot_version": "M6.19-OPEN",
  "board": "ZTE ZXHN G6611 (ZX279132)",
  "layout": "zwrt-full",
  "boot_mode": "wps",
  "recovery_reason": "wps_wlan_key",
  "keys": { "reset": "up", "wps": "PRESSED", "wlan": "up" },
  "psci_ready": true,
  "lan1_phy": "G6611 4x internal GEPHY (0xa..0xd)",
  "flash": {
    "model": "MT29F2G01ABAGD",
    "size_mib": 256,
    "guard": "FENCED [0x01700000..0x0ff00000)",
    "uboot_slots": "0x001c0000/0x00220000 (2x256 KiB)"
  }
}
```

结论：实体 WPS 按键在冷上电时被正确识别，进入 `mode=wps`，Web Recovery 正常监听 `192.168.113.1`。

### 2. Web 升级 U-Boot（双槽，实测通过）

```text
POST /upload => ok:true, mode:"ram-only", kind:"UBOOT-UIMAGE", size:262144,
                addr:"0x91000000", sha256:"a788bf8507e998df40a135aebc44d71045360df80d5e2630a3b869509f79ef46"
POST /uboot-update?slot=both&confirm=a788bf85&ip=192.168.113.1
     => ok:true, slot:"both", slot_b_ok:true, slot_a_ok:true, ms:208
```

结论：Web 页面/接口升级 U-Boot 功能可用，双槽均写入并校验成功。

### 3. 无按键 normal boot → 原厂系统（v1.0.0 实测通过）

v1.0.0 松开所有按键后 `POST /reboot`，串口显示两槽 fast-return 返回 `rc = 0x0`，随后原厂 `bootzpon` 启动 `Linux G6611 4.19.136`。这是 v1.0.0 的设计行为，也是刷入 ZWRT 后关机再开机无法启动的根因。

### 4. 安装器离线模拟验证

在原始 mtd1 备份文件上用安装器 x86 模拟版执行完整 5 步写入校验：

```text
[OK] Step 3/5 Env       off=0x280000 ...
[OK] Step 4/5 S2 blk3   off=0x060000 ...
[OK] Step 5/5 S2 blk4   off=0x080000 ...
FLASH_ALL_VERIFIED_OK! Full 3 MiB /dev/mtd1 matches 100%!
```

实机首次刷写同样由该安装器完成。

## v1.0.1（2026-12-25 冷启动修复）

### 修改内容

- `board/zte/zx279132_g6611/lowlevel_init.S`：无按键路径由 `.Lwps_fast_ret`（`mov x0,#0; ret` 返回原厂 Stage-2 `bootzpon`）改为 `.Lno_key_autoboot`（`mov w10,#3; b .Lcontinue_boot`），即进入 Syzygy `mode=3 auto-directboot`，由 `g7615boot auto` 从 Flash 加载当前活动分区预设对应的 ZWRT 固件。
- 按键路径未改动：WLAN/WPS/RESET 任一按住 -> `mode=1 httpd` Web Recovery。
- 与 G7615A 已验证的 `lowlevel_init.S` 无按键逻辑（`mode=3`）一致；`g7615_boot.c` 使用相同的自动引导、PSCI 捕获和 DTB 分区修正流程。

### 静态验证

- 构建产物：`bin/g6611-syzygy-m619-uimg.bin`，262,144 字节（uImage 数据长度 244,720 字节，0xFF 补齐），SHA-256：
  `e77722453b1200522710f5a60bb1ffdcf953c6200b9e670b89bccec60def7e4a`
- `mkimage -l`：Image Name `G6611-M6.19-OPEN`，Type `AArch64 U-Boot Standalone Program`，Load/Entry `0x81000000`。
- `aarch64-linux-gnu-objdump -d u-boot` 确认 `save_boot_params`：
  - 按键分支 -> `mov w10, #0x1`；
  - 无按键分支 -> `mov w10, #0x3`（不再存在 `mov x0,#0; ret` 返回原厂 `go` 的路径）。
- 安装器重新编译为静态 ARM64 musl ELF，内嵌上述 uImage，`--help` 在 `qemu-aarch64-static` 下运行正常；SHA-256：
  `8c12e601bc00526201835aacf4051f74e220391e39aadf7b9a623b1586740d46`
- 完整源码包仅改动 `board/zte/zx279132_g6611/lowlevel_init.S` 一个文件（与原源码包逐文件对比确认），SHA-256：
  `8799dbba160fe0ae7c92bd9e9fe4b5dd4d3b6a000ab9a03537fb0a7df4b705f7`

### 待实机确认

本环境无法连接 G6611 实机，以下项目需在升级 v1.0.1 U-Boot 后确认：

1. 进入 Web Recovery 上传 v1.0.1 uImage，确认返回 sha256 前 8 位为 `e7772245`，写入双槽成功；
2. 拔电，不按任何按键重新上电，串口应出现 `[M6]` 以及 `g7615boot: M6.19-OPEN ...` 日志，并启动 ZWRT 固件；
3. 在 ZWRT 中修改配置保存，执行关机（完全断电）再上电，确认仍能自动进入 ZWRT；
4. 拔电按住 WPS/WLAN/RESET 约 30 秒上电，确认仍能进入 Web Recovery `192.168.113.1`。

## 已知注意事项

1. **按键保持时间**：原厂 Stage-2 冷启动到检测点约 20 多秒，必须插电前按住、插电后继续按住约 30 秒；按 1～2 秒无法触发 Recovery。
2. **v1.0.1 无按键行为**：无按键 -> `g7615boot auto` 直接启动 ZWRT；若 Flash 中没有可引导 ZWRT 固件，则自动进入 Web Recovery，不会回原厂系统。需要保留原厂系统日常启动时请使用 v1.0.0。
3. **原厂备份**：`D:\G6611-Backup` 未改动；不要直接用来源不明的整片 mtd1 镜像覆盖，优先使用本仓库安装器从原厂 root shell 写入。
4. **刷写第三方系统**：默认 `zwrt-full` 布局面向 ZWRT/OpenWrt 共享 UBI 固件（kernel `0x01700000` + 40 MiB，ubi `0x03f00000` + 192 MiB）；共享固件也支持 `unified-242m` 与 `openwrt-single-ubi`，由 Web Recovery 所选预设和 bootmeta 决定。刷写前确认固件匹配当前布局，否则可能覆盖原厂其他分区数据。
