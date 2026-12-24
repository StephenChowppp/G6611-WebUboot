# 构建说明

## 1. 源码基线

本项目基于以下上游源码：

- U-Boot `v2025.01`（commit `6d41f0a3`）
- [ASDguy9527/Syzygy](https://github.com/ASDguy9527/Syzygy) `uboot` 分支（M6.19-OPEN / SOBS v1.0）的 `uboot-overlay`
- 叠加本项目补丁：`patches/g6611-syzygy-m619.patch`

该补丁只新增/修改 G6611 目标相关内容，不修改上游 G7615 V1 的原有文件内容：

- `arch/arm/Kconfig`、`arch/arm/dts/Makefile`
- `arch/arm/dts/zx279132-g6611.dts`
- `configs/zte_g6611_defconfig`
- `include/configs/zte_g6611.h`
- `board/zte/zx279132_g6611/*`
- `drivers/net/zte_zx279132_eth.c`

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

工具链：`aarch64-none-elf-`（例如 xpack aarch64-none-elf GCC）。

```bash
make O=build-g6611 ARCH=arm CROSS_COMPILE=aarch64-none-elf- zte_g6611_defconfig
make O=build-g6611 ARCH=arm CROSS_COMPILE=aarch64-none-elf- -j"$(nproc)"
```

产物：

```text
build-g6611/u-boot.bin
```

> 若交叉工具链前缀不同，请同步替换 `CROSS_COMPILE`。主机需有正常的 `bison`、`flex`、`dtc`；缺少时先安装（Debian/Ubuntu：`sudo apt install bison flex device-tree-compiler`）。

## 4. 生成 256 KiB padded uImage

```bash
mkimage -A arm64 -O u-boot -T standalone -C none \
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
mkimage -l g6611-syzygy-m619-uimg.bin
sha256sum g6611-syzygy-m619-uimg.bin
```

预编译产物应为 262,144 字节，SHA-256：

```text
a788bf8507e998df40a135aebc44d71045360df80d5e2630a3b869509f79ef46
```

## 5. 编译安装器（可选）

安装器源码：`installer/g6611-install-uboot.c`。

它内嵌一个 `build/m612_embedded.h`（由 padded uImage 生成）头文件；如需重新编译，先根据上述 uImage 重新生成该头文件，再用静态 musl 交叉编译：

```bash
# 示例：使用 zig cc 生成静态 ARM64 ELF
zig cc -target aarch64-linux-musl -Os -static \
  -I build -o g6611-install-syzygy-uboot g6611-install-uboot.c
```

> 预编译的 `bin/g6611-install-syzygy-uboot` 已内嵌本仓库的 uImage，可直接使用。

## 6. 刷入与验证

- 原厂 root shell 首次刷入：见 README「从原厂 root shell 首次刷入」。
- 已有 Syzygy Recovery 时升级：见 README「Web 升级 U-Boot（双槽）」。
- 刷写完成后的实机验证结果见 `docs/VERIFICATION.md`。