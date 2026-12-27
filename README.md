# Xiaomi Pad 5 Pro 12.4 (dagu) — LineageOS 24 移植

[English](#english) | 中文

本项目是 **小米平板 5 Pro 12.4（代号 `dagu`，SM8250 / 骁龙 870，国行 Wi-Fi）** 的 LineageOS 24（Android 17 基线）非官方移植。

已适配：**扬声器、麦克风、相机视频录制（带声音）、手写笔、键盘翻盖自动停用输入、键盘 Caps Lock 指示灯、Recovery 显示**。

---

## 仓库结构

| 仓库 | 分支 | 说明 |
|---|---|---|
| [android_device_xiaomi_dagu](https://github.com/OldFishKog/android_device_xiaomi_dagu) | `lineage-24.0` | 设备树（音频 mixer paths / ACDB、sepolicy、RRO、HAL prebuilts、blob 提取脚本等） |
| [android_kernel_xiaomi_sm8250](https://github.com/OldFishKog/android_kernel_xiaomi_sm8250) | `dagu-24.0` | 内核（fork 自 LineageOS，含 dagu 适配提交） |
| [android_device_xiaomi_sm8250-common](https://github.com/OldFishKog/android_device_xiaomi_sm8250-common) | `dagu-24.0` | sm8250 公共设备树（fork，含平板适配调整） |
| [android_frameworks_base](https://github.com/OldFishKog/android_frameworks_base) | `dagu-24.0` | 框架（fork，键盘翻面停止输入） |
| [android_packages_apps_Recorder](https://github.com/OldFishKog/android_packages_apps_Recorder) | `dagu-24.0` | 录音机（fork，默认 48 kHz 单声道） |
| [dagu-lineageos24](https://github.com/OldFishKog/dagu-lineageos24)（本仓库） | `main` | README、local manifest、补丁、详细总结 |

> 上游均来自 [LineageOS](https://github.com/LineageOS)；设备树为本项目新增。内核 GPL-2.0，其余沿用上游许可（Apache-2.0 等）。
> 不包含任何 MIUI 专有二进制（vendor blob 请自行从 MIUI ROM 提取，见下文）。

---

## 功能状态

| 功能 | 状态 | 说明 |
|---|---|---|
| 扬声器 | ✅ | cs35l41 功放 DSP 路由 + 音量 |
| 麦克风 | ✅ | 采集走模拟麦（`main-mic`）+ `TX_CDC_DMA_TX_4`/AIF2 |
| 相机视频录制（音频） | ✅ | 立体声采集路径修复（模拟麦、通道数正确） |
| 手写笔 | ✅ | `himax-stylus` |
| 键盘翻到背面停止输入 | ✅ | Hall 开关 `SW_TABLET_MODE` → 框架层禁用键盘盖虚拟设备 |
| Recovery（LineageOS recovery） | ✅ | 修复白屏：启用 QTI DRM 后端（`MinuiBackendDrmQti`），双 DSI 2-LM 面板正常显示 |
| 键盘 Caps Lock 指示灯 | ✅ | 内核 nanosic 驱动把 HID LED 输出报告翻译为 MCU 命令（`0x26`）经 I2C 下发，按 Caps Lock 灯同步亮/灭 |
| citsensorservice SSC 通信 | ⚠️ 未解决（非阻塞） | 传感器功能本身正常 |
| DMIC 采集 | ⚠️ 已知问题 | 当前所有采集均走模拟麦，不受影响 |

详细技术说明、根因分析与验证数据见 [SUMMARY.md](SUMMARY.md)。

fastboot 线刷包与教程见 [FLASH.md](FLASH.md)（包内 `vendor_boot.img` 已含 recovery 修复）。

---

## 构建

### 1. 同步源码

```bash
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0
mkdir -p .repo/local_manifests
cp local_manifests/dagu.xml .repo/local_manifests/
# 如果上游 manifest 镜像不可用，可把 local_manifests/dagu.xml 里的 remote 改成自己的镜像
repo sync -c -j8
```

`local_manifests/dagu.xml` 会把本项目的 5 个代码仓库加到 `device/xiaomi/dagu`、`kernel/xiaomi/sm8250`、`device/xiaomi/sm8250-common`、`frameworks/base`、`packages/apps/Recorder` 路径。

### 2. 提取 vendor 专有文件（可选，需自备 MIUI 固件）

专有二进制未随本项目分发。请从自己设备/ROM 按 LineageOS 常规方式提取到 `vendor/xiaomi/dagu`、`vendor/xiaomi/sm8250-common`，参考设备树中的 `proprietary-files.txt`、`extract-files.py`（`device/xiaomi/dagu`、`device/xiaomi/sm8250-common`）。

### 3. 编译

```bash
source build/envsetup.sh
breakfast dagu

# 完整 ROM（生成 out/target/product/dagu/lineage-24.0-*.zip）
make bacon -j6

# 或只编需要刷写的镜像
make bootimage dtboimage vendorimage -j6
```

### 4. 刷入

- 完整 ROM：`adb sideload` / `fastboot flash`（按 LineageOS 常规流程）
- 单独刷写：`fastboot flash boot out/target/product/dagu/boot.img`、`fastboot flash dtbo out/target/product/dagu/dtbo.img`（**dtbo 是独立分区**）；`vendor.img`、`system` 按需 `fastboot flash`

---

## 补丁包（patches/）

若不想 fork 仓库，可只用 [patches/](patches/) 里的 `git format-patch` 补丁：
`patches/kernel/`、`patches/frameworks-base/`、`patches/sm8250-common/`、`patches/recorder/`（设备树即 `android_device_xiaomi_dagu` 仓库本身）。

```bash
# 在对应仓库根目录
git am /path/to/patches/kernel/*.patch
```

---

## 主要修复摘要

- **麦克风**：`TX_CDC_DMA_TX_3`/AIF1 采集链路不传数据（HAL `in_read` EIO→静音+时长压缩），DMIC 路径静音；改用 `TX_CDC_DMA_TX_4`/AIF2 + 模拟麦 `main-mic`（wcd938x ADC1）。
- **相机视频录制**：`audio-record` 路径把 `TX_CDC_DMA_TX_4 Channels` 覆盖为 One 导致立体声 AFE 启动被 ADSP 拒绝（-22）；移除该覆盖并把 endfire 路径改为模拟麦。
- **键盘翻面**：dagu 的 Hall 开关 GPIO121 → `SW_TABLET_MODE`；`InputManagerService` 在 tablet mode 下禁用键盘盖虚拟设备（`Xiaomi Keyboard/Consumer/Mouse/Touch`），翻回恢复。
- **其他**：电源/充电驱动修复（smb5、bq2597x）、aw8697 触觉打印修复、debugfs 配置、DSI 面板默认配置、blob 提取适配。

详见 [SUMMARY.md](SUMMARY.md)。

---

## 已知问题 / 限制

- `citsensorservice` SSC 通信失败（非阻塞）。
- DMIC 采集静音、`TX_CDC_DMA_TX_3`/AIF1 不传数据（当前用模拟麦 + TX4 替代）。
- 立体声为同一模拟麦双声道复制（非双麦独立立体声）。
- 需要用户自行准备 MIUI 专有 blob 才能完整构建。

---

## 致谢

- [LineageOS](https://lineageos.org/) 社区及其设备/内核维护者
- 小米开源内核与 MIUI 固件
- 本项目基于前期的 dagu 移植工作继续完善

---

## English

Unofficial LineageOS 24 port for the **Xiaomi Pad 5 Pro 12.4 (dagu, SM8250)**.

**Status**: speaker ✅, microphone ✅, camera video recording with audio ✅, stylus ✅, keyboard cover flipped to the back stops input ✅. Known leftovers: citsensorservice SSC (non-blocking), DMIC capture (analog main mic is used instead).

**Repositories**: see the table above; build with the official LineageOS 24.0 manifest plus `local_manifests/dagu.xml`. Proprietary MIUI blobs are not redistributed — extract them from your own MIUI firmware.

**Technotes**: see [SUMMARY.md](SUMMARY.md).

**License**: kernel is GPL-2.0 (fork of LineageOS/android_kernel_xiaomi_sm8250); other repos keep their upstream licenses. Device tree follows the LineageOS device tree conventions (Apache-2.0).
