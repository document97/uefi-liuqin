# Project Silicium UEFI：Xiaomi Pad 6 Pro (`liuqin`)

**简体中文** · 小米平板 6 Pro（代号 **`liuqin`**，高通 **SM8475** / 骁龙 8+ Gen1）的 UniXNU UEFI 固件仓库。

本仓库基于 [uefi-pong](https://github.com/Chengdong-Yu/uefi-pong)（Nothing Phone (2)，同为 SM8475）派生，在 `liuqin` 分支新增了 `Platforms/Xiaomi/liuqinPkg` 板级包，并与设备仓库 [UniXNU-liuqin](https://github.com/document97/UniXNU-liuqin) 配套，用于小米平板 6 Pro 的实验性 UniXNU / iPadOS 18 引导验证（整体仍处于早期实验阶段，远不可日用，具体限制见设备仓库 README）。

> **硬件配置说明**：当前仅在 **`8 GB RAM + 128 GB UFS`（CSOT 屏幕面板，MIUI `V14.0.9.0.TMYCNXM` 基线）** 真机上验证；其他内存/存储组合（如 `8+256`、`12+256`、`12+512`）或其他屏幕批次请自行核对内存表与分区配置后再适配。

## liuqin 板级配置要点

- **SoC / 架构**：ARM64 / Qualcomm SM8475（Cape）
- **固件卷（FD）**：`0xA7100000` / 3 MiB（位于原厂 UEFI FD 保留窗口内）
- **显示输出**：SimpleFbDxe GOP，原生 `1800 × 2880`（`stride 7200`，帧缓冲 `0xB8000000`）
- **板级目录**：`Platforms/Xiaomi/liuqinPkg`
- **启动集成**：已集成 UniXNU 与 `DarwinBoot`（支持从 `PONGFAT1` ramdisk 容器加载内核与 payload 并交接控制权）
- **启动镜像封装**：`scripts/build-bootimg.py` 将 `gzip(BootShim + FD)` 与原厂 `vendor_boot` 的 Cape SoC DTB 打包为 Android boot image v4 容器（`Mu-liuqin.img`），全程支持纯内存 `fastboot boot` 启动。

> 本仓库仅包含开源固件源码与构建脚本，不包含任何 Apple、小米或高通闭源二进制文件。

## 构建方式

### 方式一：GitHub Actions（推荐）
1. 在仓库 `Settings → Secrets and variables → Actions` 设置 `LIUQIN_ARTIFACT_PASSWORD`（≥12 位）。
2. 准备好从小米平板 6 Pro 原厂线刷包 / OTA（如 `V14.0.9.0.TMYCNXM`）提取并加密的 Release（或工作流输入 `ota_url`）。
3. 运行 Actions → **liuqin UEFI**（`.github/workflows/liuqin-uefi.yml`），下载加密产物 `liuqin-uefi.7z` 并解密得到 `Mu-liuqin.img`。
4. 纯内存验证启动菜单（不刷写任何分区）：
   ```sh
   fastboot boot Mu-liuqin.img
   ```

### 方式二：与 UniXNU-liuqin 联合打包完整镜像
设备仓库 [UniXNU-liuqin](https://github.com/document97/UniXNU-liuqin) 的 `package.yml` 会自动检出本仓库 `liuqin` 分支，将 UEFI 与 XNU 内核、`PONGFAT1` payload 打包为可直接 `fastboot boot` 的 `liuqin-xnu-initial.img`。

## 相关仓库与文档

- 设备仓库：[UniXNU-liuqin](https://github.com/document97/UniXNU-liuqin)
- 上游固件基线：[uefi-pong](https://github.com/Chengdong-Yu/uefi-pong)
- UniXNU 主线文档：[UniXNU](https://github.com/UniXNU/UniXNU) / [unixnu.com](https://unixnu.com)
- 本地构建参考：[Building.md](Building.md)

## 致谢

本仓库基于 [Project Silicium / Mu-Silicium](https://github.com/Project-Silicium/Mu-Silicium)、[uefi-pong](https://github.com/Chengdong-Yu/uefi-pong)、Project Mu，以及子模块所引用的 Qualcomm 和 ARM 平台包。

## 许可证

Mu-Silicium 使用 BSD-2-Clause-Patent 许可证，上游 GPL 例外条款见许可证文件。各源码文件保留其 SPDX 标记。
