# 构建说明

## 1. 源码基线

本项目基于以下上游源码：

- U-Boot `v2025.01`（commit `6d41f0a3`）
- [ASDguy9527/Syzygy](https://github.com/ASDguy9527/Syzygy) `uboot` 分支（M6.19-OPEN / SOBS v1.0）的 `uboot-overlay`
- 叠加本项目补丁：`patches/g6611-syzygy-m619.patch`（v1.0.1 已包含冷启动修复）

该补丁只新增/修改 G6611 目标相关内容，不修改上游 G7615 V1 的原有文件内容：

- `arch/arm/Kconfig`、`arch/arm/dts/Makefile`
- `arch/arm/dts/zx279132-g6611.dts`
- `configs/zte_g6611_defconfig`
- `include/configs/zte_g6611.h`
- `board/zte/zx279132_g6611/*`
- `drivers/net/zte_zx279132_eth.c`

也可以直接下载 [Release v1.0.1](https://github.com/StephenChowppp/G6611-WebUboot/releases/tag/v1.0.1) 的完整源码包 `g6611-syzygy-m619-src.tar.gz` 解压得到 `syzygy-g6611-src/`，跳过第 2 节。

## 2. 准备源码树

```bash
# 1) 获取 U-Boot v2025.01
git clone --depth 1 --branch v2025.01 https://github.com/u-boot/u-boot.git uboot-g6611
cd uboot-g6611

# 2) 获取 Syzygy M6.19-OPEN 源码中的 uboot-overlay
git clone --depth 1 --branch uboot https://github.com/ASDguy9527/Syzygy.git syzygy
cp -a syzygy/uboot-overlay/. .

# 3) 应用 Syzygy 对 Kconfig/Makefile 的接入补丁
patch -p1 < patches/0001-zte-zx279132-kconfig-makefile.patch
rm -rf patches

# 4) 应用本项目 G6611 适配补丁
git apply /path/to/G6611-WebUboot/patches/g6611-syzygy-m619.patch
```

## 3. 编译

工具链：`aarch64-none-elf-` 或 `aarch64-linux-gnu-`（v1.0.1 已用 Ubuntu `gcc-aarch64-linux-gnu` 实测编译通过）。

```bash
make O=build-g6611 ARCH=arm CROSS_COMPILE=aarch64-linux-gnu- zte_g6611_defconfig
make O=build-g6611 ARCH=arm CROSS_COMPILE=aarch64-linux-gnu- -j"$(nproc)"
```

产物：

```text
build-g6611/u-boot.bin
```

> 若交叉工具链前缀不同，请同步替换 `CROSS_COMPILE`。主机需有正常的 `bison`、`flex`、`device-tree-compiler`、`libssl-dev`、`swig`；缺少时先安装（Debian/Ubuntu：`sudo apt install bison flex device-tree-compiler libssl-dev swig`）。

## 4. 生成 256 KiB padded uImage

```bash
build-g6611/tools/mkimage -A arm64 -O u-boot -T standalone -C none \
  -a 0x81000000 -e 0x81000000 \
  -n "G6611-M6.19-OPEN" \
  -d build-g6611/u-boot.bin g6611-syzygy-m619-unpadded.uimg

# Syzygy Slot A/B 预留 256 KiB，使用 0xFF 补齐
cp g6611-syzygy-m619-unpadded.uimg g6611-syzygy-m619-uimg.bin
python3 - <<'PY'
p = "g6611-syzygy-m619-uimg.bin"
b = bytearray(open(p, "rb").read())
if len(b) < 262144:
    b.extend(b"\xff" * (262144 - len(b)))
open(p, "wb").write(b)
PY
```

校验：

```bash
build-g6611/tools/mkimage -l g6611-syzygy-m619-uimg.bin
sha256sum g6611-syzygy-m619-uimg.bin
```

v1.0.1 预编译产物为 262,144 字节，SHA-256：

```text
e77722453b1200522710f5a60bb1ffdcf953c6200b9e670b89bccec60def7e4a
```

反汇编确认 `save_boot_params` 无按键路径为 `mov w10, #3`（`mode=3 auto-directboot`），按键路径为 `mov w10, #1`（`mode=1 httpd`）。

## 5. 编译安装器（可选）

安装器源码：`installer/g6611-install-uboot.c`。

它内嵌一个 `build/m612_embedded.h`（由 padded uImage 生成）头文件；重新编译时先用 Python 把 uImage 转成该头文件，再用静态 musl 交叉编译（v1.0.1 使用 `python3 -m ziglang` 0.17.1）：

```bash
python3 - "$PWD/g6611-syzygy-m619-uimg.bin" build/m612_embedded.h <<'PY'
import sys, pathlib
data = pathlib.Path(sys.argv[1]).read_bytes()
lines = ["#ifndef __M612_EMBEDDED_H__", "#define __M612_EMBEDDED_H__",
         "#include <stddef.h>", "#include <stdint.h>",
         f"static const size_t g_m612_uimg_len = {len(data)}U;",
         "static const uint8_t g_m612_uimg[] = {"]
for i in range(0, len(data), 16):
    lines.append("  " + ", ".join(f"0x{b:02x}" for b in data[i:i+16]) + ",")
lines += ["};", "#endif", ""]
pathlib.Path(sys.argv[2]).write_text("\n".join(lines))
PY

python3 -m ziglang cc -target aarch64-linux-musl -static -Os -Wall -Wextra -Werror \
  -Ibuild -o g6611-install-syzygy-uboot installer/g6611-install-uboot.c
python3 -m ziglang strip g6611-install-syzygy-uboot
sha256sum g6611-install-syzygy-uboot
```

v1.0.1 预编译安装器 339,720 字节，SHA-256：

```text
8c12e601bc00526201835aacf4051f74e220391e39aadf7b9a623b1586740d46
```

> 预编译的 `bin/g6611-install-syzygy-uboot` 已内嵌 v1.0.1 uImage，可直接使用。

## 6. 刷入与验证

- 已有 Syzygy Recovery 时升级（推荐）：见 README「已有 Syzygy Recovery 升级 U-Boot（双槽）」。
- 原厂 root shell 首次刷入：见 README「从原厂 root shell 首次刷入」。
- 刷写完成后的记录见 `docs/VERIFICATION.md`。
