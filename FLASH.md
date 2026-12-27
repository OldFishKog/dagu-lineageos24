# Xiaomi Pad 5 Pro 12.4 (dagu) — LineageOS 24 线刷教程

本包为 **小米平板 5 Pro 12.4（dagu，SM8250）** 的 LineageOS 24 移植版 **fastboot 线刷包**，可在电脑上通过 `fastboot` 直接刷入，无需 Recovery / SD 卡。

> 刷机有风险，请先备份数据并确认已解锁 bootloader。仅适用于 dagu（小米平板 5 Pro 12.4），刷入其它机型会变砖。

---

## 1. 包内容

```
dagu-lineageos24-fastboot/
├── README.md            ← 本教程
├── flash_all.sh         ← 自动线刷脚本（Linux / macOS）
├── flash_all.bat        ← 自动线刷脚本（Windows）
├── SHA256SUMS           ← 镜像校验值
└── images/
    ├── boot.img         ← 内核 + ramdisk + DTB（slot a）
    ├── dtbo.img         ← 设备树 overlay（dagu 专属配置）
    ├── vendor_boot.img  ← vendor ramdisk + Recovery/fastbootd 资源
    ├── vbmeta.img       ← AVB 校验（关闭 verification，允许刷入自编译镜像）
    ├── vbmeta_system.img
    ├── system.img       ← 系统（含框架、输入/键盘翻面补丁等）
    ├── system_ext.img
    ├── product.img
    ├── vendor.img       ← 音频 HAL、mixer_paths、ACDB、thermal 配置等
    └── odm.img
```

> 说明：本包按本机当前 **slot a** 布局制作（该机为 Virtual A/B，`super` 里只有 slot a 的逻辑分区）。包内**不含** MIUI 专有固件（modem、蓝牙固件等），这些保留在设备原有分区中，不会被本包改动。
>
> **镜像来源**：`boot.img` / `dtbo.img` / `vendor_boot.img` / `vbmeta*.img` / `vendor.img` 为当前源码树构建；`system.img` / `system_ext.img` / `product.img` / `odm.img` 为当前工作设备的系统分区镜像（已注入最新 framework 补丁 `services.jar` + oat 及 48 kHz 单声道录音机）。本包已在本机实机通过 `flash_all.sh` 完整验证（正常开机，键盘翻面/音频等模块生效）。

---

## 2. 前置条件

1. **已解锁 bootloader**（`fastboot getvar unlocked` 应为 `yes`）。未解锁请先在小米官方/社区完成解锁。
2. **Android platform-tools**（`adb` / `fastboot`）已加入 PATH：
   - Linux：`sudo apt install android-tools-adb android-tools-fastboot` 或下载 [platform-tools](https://developer.android.com/tools/releases/platform-tools)
   - Windows：下载 platform-tools 解压，并把目录加入 PATH（或在命令行 `cd` 到该目录运行）
   - Windows 还需安装小米/高通 USB 驱动（或 Google USB Driver），确保设备管理器里能看到 `Android Bootloader Interface`
3. **电量 ≥ 50%**，使用原装/质量好的 USB 数据线，尽量不要用 USB Hub。
4. **备份数据**：`--wipe` 会清空用户数据；不 wipe 也建议先备份。
5. 平板当前能进系统（`adb devices` 能识别）或能手动进 bootloader（关机后按住「音量下 + 电源」）。

---

## 3. 一键线刷（推荐）

### Linux / macOS

```bash
cd dagu-lineageos24-fastboot
chmod +x flash_all.sh
bash flash_all.sh --wipe      # 首次安装/清数据（推荐）
# 或
bash flash_all.sh             # 保留用户数据（仅升级系统时可试）
```

### Windows

双击运行 `flash_all.bat`，或在命令提示符里：

```bat
cd /d dagu-lineageos24-fastboot
flash_all.bat --wipe
```

脚本会自动依次完成：

1. 若设备在 Android 系统内 → `adb reboot bootloader` 重启进 bootloader；
2. 确认 fastboot 设备与当前 slot；
3. 在 bootloader 刷入：`boot_a`、`dtbo_a`、`vendor_boot_a`、`vbmeta_a`、`vbmeta_system_a`；
4. `fastboot reboot fastboot` 进入 **fastbootd**（用户态），刷入逻辑分区：`system_a`、`system_ext_a`、`product_a`、`vendor_a`、`odm_a`；
5. （`--wipe` 时）清空 `userdata` 与 `metadata`；
6. `fastboot reboot` 重启。

---

## 4. 手动线刷（分步，便于排查）

> 全程需要 **slot a**（本机当前 `current-slot: a`）。

### 4.1 进入 bootloader

```bash
adb reboot bootloader        # 设备在系统内时
# 或：关机后按住「音量下 + 电源」直到出现 Fastboot 界面
```

确认连接：

```bash
fastboot devices             # 应看到一串序列号
fastboot getvar current-slot # 应显示 current-slot: a
```

若当前不是 slot a：`fastboot --set-active=a`（或 `fastboot set_active a`）。

### 4.2 在 bootloader 刷入 bootloader 分区

```bash
cd dagu-lineageos24-fastboot
fastboot flash boot_a          images/boot.img
fastboot flash dtbo_a          images/dtbo.img
fastboot flash vendor_boot_a   images/vendor_boot.img
fastboot flash vbmeta_a        images/vbmeta.img
fastboot flash vbmeta_system_a images/vbmeta_system.img
```

### 4.3 进入 fastbootd 刷入逻辑分区

```bash
fastboot reboot fastboot
# 等几秒，确认已在 fastbootd（is-userspace: yes）
fastboot getvar is-userspace

fastboot flash system_a     images/system.img
fastboot flash system_ext_a images/system_ext.img
fastboot flash product_a    images/product.img
fastboot flash vendor_a     images/vendor.img
fastboot flash odm_a        images/odm.img
```

> ⚠️ 逻辑分区在 fastbootd 里必须用 **`_a` 后缀**（`system_a` 等），直接写 `fastboot flash system` 会报 `Could not open partition` / `Partition not found`。

### 4.4 清数据（可选，首刷建议）

```bash
fastboot erase userdata
fastboot erase metadata
```

### 4.5 重启

```bash
fastboot reboot
```

首次开机会比平时久（5–10 分钟），耐心等待。

---

## 5. 常见问题

| 现象 | 处理 |
|---|---|
| `fastboot devices` 没输出、`< waiting for any device >` | 换 USB 口/线；Windows 装驱动；确认已进 bootloader（屏幕显示 FASTBOOT）；`lsusb` 看有没有 `18d1:d00d` |
| `adb devices` 显示 `unauthorized` | 在平板上点「允许 USB 调试」 |
| `FAILED (remote: 'Partition not found')` / `Could not open partition` | 确认在 **fastbootd**（`is-userspace: yes`）并且用了 `_a` 后缀分区名 |
| `fastboot reboot fastboot` 卡住 / 进不去 fastbootd | 在系统内执行 `adb reboot fastboot` 后重试；或重新 `fastboot reboot bootloader` 再试 |
| `FAILED (remote: 'Not enough space to resize partition')` | 重进 fastbootd 后重试；或先 `fastboot erase system_a` 等再刷（脚本会按顺序覆盖） |
| `FAILED (remote: 'Device is locked')` | bootloader 未解锁，需先解锁 |
| 刷完卡在开机动画 / 进不去系统 | 回 bootloader → `bash flash_all.sh --wipe`；仍不行就确认刷的是 dagu 的包 |
| Recovery 白屏 | 已修复（QTI DRM 后端）；请确认刷的是本包（2026-12-27 更新）里的 `vendor_boot.img`——旧包里的 recovery 为通用 DRM 后端，在双 DSI 面板上会白屏 |
| 键盘 Caps Lock 指示灯不亮 | 已修复（内核 nanosic 驱动下发 LED 命令）；请确认刷的是本包（2026-12-27 更新）里的 `boot.img`——旧内核的 `Nanosic_input_set_report` 是空桩，会丢弃 LED 报告 |
| 刷 `dtbo` / `boot` 报错 | 确认 `dtbo.img`/`boot.img` 完整（可用 `SHA256SUMS` 校验） |
| 想回到原系统 | 刷回 MIUI 官方 fastboot 包（MIUI 官网下载），或刷之前备份的 boot/vendor 等镜像 |

校验镜像完整性（可选）：

```bash
sha256sum -c SHA256SUMS          # Linux
certutil -hashfile images\boot.img SHA256   # Windows 可逐个比对
```

---

## 6. 本包包含的改动速览

- 音频：扬声器（cs35l41 DSP 路由）、麦克风（模拟麦 `main-mic` + `TX_CDC_DMA_TX_4`/AIF2）、相机视频录制立体声采集修复
- 键盘翻到背面自动停用输入（Hall `SW_TABLET_MODE` + `InputManagerService`）
- 手写笔（`himax-stylus`）
- **键盘 Caps Lock 指示灯**：修复内核 nanosic 驱动丢弃 HID LED 输出报告的问题，把 CapsLock 状态翻译成 MCU 命令（`32 00 4E 31 80 38 26 01 01/00`）经 I2C 下发；按 Caps Lock 键指示灯同步亮/灭（新内核在本包 `boot.img` 中）
- 电源/充电驱动修复、触觉打印修复、DSI 面板默认配置、debugfs 配置
- **Recovery 显示修复**：`vendor_boot.img` 中的 LineageOS recovery 已启用 **QTI DRM 后端**（`MinuiBackendDrmQti`），修复了双 DSI 面板（2 个 LM）下 recovery 白屏的问题；现在 recovery 菜单可正常显示，可用于 sideload 刷 GApps / 恢复出厂 / 重启等
- 首次开机后可到「设置 → XiaomiParts」给游戏 App 设置 Gaming 热配置（`/sys/class/thermal/thermal_message/sconfig=9`）

更详细的根因分析、验证数据与源码仓库地址见：
https://github.com/OldFishKog/dagu-lineageos24 （`SUMMARY.md`）

---

## 7. 免责声明

本包为非官方 LineageOS 移植，按现状提供，刷机导致的数据丢失、设备损坏等风险由使用者自行承担。请确保已解锁 bootloader 并备份重要数据。


---

## 8. 镜像来源与构建说明

- 源码仓库与详细技术总结：https://github.com/OldFishKog/dagu-lineageos24
- `boot/dtbo/vendor_boot/vbmeta/vbmeta_system/vendor`：由当前 Source Tree（含 dagu 全部提交）构建；
- `system/system_ext/product/odm`：取自当前工作设备的系统分区，并在 `system.img` 中注入了最新 framework 补丁（`/system/framework/services.jar` + `oat/arm64/services.{odex,vdex,art}`，SELinux 标签与文件权限已保持正确）；
- 如后续从源码全量重新构建（`make bacon`），只需把新生成的同名镜像替换进 `images/` 即可，脚本与分区布局不变。

```
# 全量构建（在源码树根目录）
source build/envsetup.sh && breakfast dagu
GOMEMLIMIT=12GiB GOGC=100 make bacon -j6
# 产物：out/target/product/dagu/{boot,dtbo,vendor_boot,vbmeta,vbmeta_system,vendor,system,system_ext,product,odm}.img
```
