# 设计说明（G6611 + Syzygy M6.19-OPEN）

## 1. 启动链路概述

G6611 原厂启动流程中，Stage-1 会对 Stage-2 前 128 KiB 做局部验签，然后跳入 Stage-2 执行 `bootzpon` 启动原厂系统。普通第三方 U-Boot 直接占用启动介质，无法稳定拦截冷启动；ZG6611 需要一种既不破坏原厂启动、又能在按键时进入 Web Recovery 的方案。

Syzygy M6.19-OPEN 的做法是修改原厂 Stage-2 的 `bootzpon` 调用点，将其变为：

```text
run o; bootzpon
```

其中 `o=run m6_a; run m6_b`：

1. `m6_a` 从 Slot A（`0x001c0000`）读取 256 KiB uImage 到 `0x89200000`；
2. `m6_b` 从 Slot B（`0x00220000`）读取备用 uImage，实现双槽冗余；
3. 使用 `bootm start` / `bootm loados` 把 U-Boot 加载到 `0x81000000`；
4. 执行 `go 81000000 wps` 进入我们的 U-Boot 入口。

Stage-1 只验签 Stage-2 前 128 KiB，因此修改 Stage-2 尾部块（`0x060000` / `0x080000`）不会破坏 Stage-1 的校验链。

## 2. G6611 的按键与 fast-return 设计

G6611 面板按键均为低有效：

| 按键 | GPIO | Bank / Bit |
|---|---|---|
| WLAN / Wi-Fi | GPIO1 | bank 0, bit 1 |
| WPS | GPIO20 | bank 1, bit 4 |
| RESET | GPIO26 | bank 1, bit 10 |

入口在 `board/zte/zx279132_g6611/lowlevel_init.S`。启动时先读取按键原始电平并做 20 ms 去抖：

- **所有按键都未按下**：直接执行 `.Lwps_fast_ret`：
  ```asm
  mov x0, #0
  ret
  ```
  因为当前 `x30` 仍保留原厂 `go` 命令的返回地址，函数直接返回原厂 U-Boot，`run m6_a; run m6_b` 两槽各返回一次（串口显示 `## Application terminated, rc = 0x0`），随后原厂 Stage-2 继续执行 `bootzpon`，正常启动原厂内核。
- **WPS / WLAN / RESET 任一按键按住**：跳过 fast-return，继续执行 Syzygy 初始化；`g7615_boot_mode_str()` 根据传参 `wps` 返回 `"wps"`，`g7615_set_recovery_reason("wps_wlan_key")`，并将 `bootcmd` 设为 `httpd`，启动 Web Recovery（`192.168.1.1`）。

### 按键时序重点

原厂 Stage-2 的硬件初始化与引导耗时约 20 多秒，所以按键检测发生在冷上电后的第 25 秒左右。实际使用必须：

- 插电前就按住 WPS 或 WLAN；
- 插电后保持按住约 30 秒再松手；
- 只按 1～2 秒会在检测前释放，进入普通启动。

## 3. 分区与 Flash 保护

G6611 SPI-NAND：`MT29F2G01ABAGD`，256 MiB，2 planes，OOB 128 B，2 KiB page，128 KiB block。

Syzygy 使用 `zwrt-full` 默认布局，关键参数（见 `board/zte/zx279132_g6611/syzygy_board_config.h`）：

```text
SYZYGY_FENCE_MIN_OFF       = 0x01700000   # 原厂不可变区结束（23 MiB）
SYZYGY_DEFAULT_KERNEL_OFF  = 0x01700000
SYZYGY_DEFAULT_KERNEL_SIZE = 0x02800000   # 40 MiB，对应原厂 kernel1
SYZYGY_DEFAULT_DATA_OFF    = 0x03f00000   # UBI 起点
UBI 区域                    = 0x03f00000 + 192 MiB
BBT 保留                    = 末尾 1 MiB（0x0ff00000 起）
```

mtd1 内部分区（3 MiB）：

```text
0x000000..0x060000   Stage-1（绝不写入）
0x001c0000           U-Boot Slot A（256 KiB）
0x00220000           U-Boot Slot B（256 KiB）
0x00280000           Env 区
0x060000 / 0x080000  Stage-2 blk3 / blk4（bootzpon 钩子）
```

正常无按键启动只运行 fast-return，不写 Flash；原厂系统继续使用其原有分区。只有用户主动通过 Web Recovery 刷写固件时，才按 `zwrt-full` 布局写入 `kernel + ubi`。

## 4. G6611 板级适配要点

新增目标 `TARGET_ZTE_G6611`：

- 配置：`configs/zte_g6611_defconfig`、`include/configs/zte_g6611.h`
- 设备树：`arch/arm/dts/zx279132-g6611.dts`
- 板级目录：`board/zte/zx279132_g6611/`
- 加载地址：`TEXT_BASE = 0x81000000`
- 默认管理地址：`192.168.1.1`

相对 Syzygy G7615 V1 适配的主要差异：

1. **以太网**：改为 G6611 的 4×内部 GEPHY（SMAC0..3、hw_port 1..4、PHY 0xa..0xd），移除 G7615/HX5 的 pinctrl 写操作（不再清 `pm2[23:19]`），避免破坏 G6611 原厂 pinctrl 配置。
2. **MDIO0 时钟/复位**：按 G6611 原厂/ZWRT 参考改为 `TOPCRM + 0x38` 的 bit 23 / bit 21 / bit 20。
3. **PSCI 快速路径白名单**：加入 G6611 的 PSCI blob 偏移 `0x000614e0`（SHA-256 `65c8da7396fb9f88db3f6846e49650ce3c6585737e881f4472c4670107998e66`）。
4. **LED**：G6611 面板 LED 接线未完全映射，设置 `SYZYGY_HAS_WPS_LED=0`，冷启动不写未知 LED GPIO，避免误操作其他引脚。
5. **按键**：lowlevel 使用 GPIO1/20/26 的 G6611 映射，低有效。

## 5. 安装器对 G6611 的适配

`installer/g6611-install-uboot.c` 在 Syzygy 原 G7615 安装器基础上：

- 增加 G6611 原厂 Stage-1 SHA-256 白名单：
  `2eebdc9d922a962248bafbe3a275037a94189f29e5868851e2f72b5ca9794bf5`
- 增加 G6611 PSCI 偏移 `0x614e0`
- 默认管理 IP 设为 `192.168.1.1`
- 按 5 步顺序写入：Slot B → Slot A → Env → Stage-2 blk3 → Stage-2 blk4；每一步都做回读/CRC/SHA-256 校验
- 写入前自动备份原 3 MiB mtd1
- 硬性写保护 `0x000000..0x060000` 与 `0x140000..0x1c0000`

## 6. Web Recovery 接口

- `GET /`：Web Recovery 页面
- `GET /status`：JSON 状态（板型、布局、`boot_mode`、`recovery_reason`、`keys`、`psci_ready`、网口、Flash 信息等）
- `GET /flash`：分区信息
- `POST /upload`：multipart 字段 `file`，上传 U-Boot uImage 到 RAM `0x91000000`，返回 sha256
- `POST /uboot-update?slot=both&confirm=<sha前8位>&ip=192.168.1.1`：写入 Slot A/B
- `POST /reboot`：重启