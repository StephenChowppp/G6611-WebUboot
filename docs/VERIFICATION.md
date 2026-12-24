# 实机验证记录

测试日期：2026-12-24  
设备：ZTE G6611（ZX279132，原厂 Linux 4.19.136，SPI-NAND MT29F2G01ABAGD 256 MiB）  
固件：`g6611-syzygy-m619-uimg.bin`（SHA-256 `a788bf85...f79ef46`）

## 1. 按键冷启动进入 Web U-Boot（实测通过）

操作：拔电 → 按住 WPS → 插电保持按住约 30 秒 → 释放后访问 `http://192.168.1.1/status`。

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

结论：实体 WPS 按键在冷上电时被正确识别，进入 `mode=wps`，Web Recovery 正常监听 `192.168.1.1`。

## 2. Web 升级 U-Boot（双槽，实测通过）

### 上传到 RAM

```http
POST /upload
Content-Type: multipart/form-data; name="file"

=> ok:true, mode:"ram-only", kind:"UBOOT-UIMAGE", size:262144,
   addr:"0x91000000", sha256:"a788bf8507e998df40a135aebc44d71045360df80d5e2630a3b869509f79ef46"
```

### 写入 Slot A/B

```http
POST /uboot-update?slot=both&confirm=a788bf85&ip=192.168.1.1

=> ok:true, slot:"both", slot_b_ok:true, slot_a_ok:true,
   name:"G6611-M6.19-OPEN", bytes:243712,
   data_crc32:"0x29b83928", ms:208
```

结论：Web 页面/接口升级 U-Boot 功能可用，双槽均写入并校验成功。

## 3. 无按键 normal boot → 原厂系统（实测通过）

松开所有按键，从 Web Recovery 调用 `POST /reboot` 后抓取串口日志：

```text
## Application terminated, rc = 0x0     (Slot A fast-return)
## Application terminated, rc = 0x0     (Slot B fast-return)
zboot info ...
verify vmlinuz success!! RSA Verify OK
decry kernel...
Starting kernel ...

Linux G6611 4.19.136 #6 SMP Wed Jun 21 16:53:56 CST 2023 aarch64 GNU/Linux
```

系统启动后：

- `ping 192.168.1.1` 恢复原厂响应
- `http://192.168.1.1/status` 不再提供 Syzygy Web Recovery 接口
- telnet 使用原厂账号可登录，`uname -a` 返回：

```text
Linux G6611 4.19.136 #6 SMP Wed Jun 21 16:53:56 CST 2023 aarch64 GNU/Linux
```

结论：无按键时 fast-return 返回原厂 `go` 命令（`x0=0`），原厂 `bootzpon` 继续执行并正常启动原厂固件；日常使用无需拆机或 TTL。

## 4. 安装器离线模拟验证

在原始 mtd1 备份文件上用安装器 x86 模拟版执行完整 5 步写入校验：

```text
[OK] Step 3/5 Env       off=0x280000 ...
[OK] Step 4/5 S2 blk3   off=0x060000 ...
[OK] Step 5/5 S2 blk4   off=0x080000 ...
FLASH_ALL_VERIFIED_OK! Full 3 MiB /dev/mtd1 matches 100%!
```

实机首次刷写同样由该安装器完成，随后通过 Web 升级到包含 fast-return 的 v2 固件（uImage SHA-256 `a788bf85...`），重启后双槽均正常运行。

## 5. 已知注意事项

1. **按键保持时间**：原厂 Stage-2 冷启动到检测点约 20 多秒，必须插电前按住、插电后继续按住约 30 秒；按 1～2 秒无法触发。
2. **原厂备份**：`D:\G6611-Backup` 未改动；不要直接用来源不明的整片 mtd1 镜像覆盖，优先使用本仓库安装器从原厂 root shell 写入。
3. **恢复原厂启动**：只要不按住按键上电/重启，就会走 fast-return 回原厂系统；若在 Recovery 中误操作，松开按键后 `POST /reboot` 即可。
4. **刷写第三方系统**：本 U-Boot 默认 `zwrt-full` 布局面向 ZWRT/OpenWrt 类固件（kernel 0x1700000 + 40 MiB，ubi 0x3f00000 + 192 MiB）；刷写前确认固件匹配该布局，否则可能覆盖原厂其他分区数据。