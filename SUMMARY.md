# Xiaomi Pad 5 Pro 12.4 (dagu) — LineageOS 24 适配总结

> 设备：Xiaomi Pad 5 Pro 12.4（代号 `dagu`，SoC SM8250 / Snapdragon 870，国行 Wi-Fi）
> 系统：LineageOS 24（Android 17 基线）
> 源码树：`/home/oldfish/Projects/lineage-24`（repo 管理的 LineageOS 24.0 树）
> 设备 serial：`ee03886b`

---

## 1. 目标与最终状态

| 功能 | 状态 | 验证方式 |
|---|---|---|
| 音频 — 扬声器 | ✅ 正常 | 用户实机确认；cs35l41 功放 DSP 路由 + 音量修复 |
| 音频 — 麦克风 | ✅ 正常 | 多次录音全长、98–99% 非零样本、真实声音；用户实机确认 |
| 音频 — 相机视频录制 | ✅ 正常 | 视频音轨全长 4.42s、98.9% 非零、左右声道均有声 |
| 手写笔 | ✅ 正常 | `himax-stylus` 输入设备注册正常且 enabled |
| 键盘翻到背面后停止输入 | ✅ 正常 | tablet mode 下键盘盖设备被禁用；用户确认翻回正常位置后键盘可用 |
| citsensorservice SSC 通信 | ⏳ 未解决（非阻塞） | — |
| DMIC(dmic2) 采集 / TX3(AIF1) 采集 | ⏳ 已知问题（当前用模拟麦 + TX4 替代） | — |

---

## 2. 音频（扬声器 + 麦克风）

### 2.1 扬声器

- cs35l41 功放：`cs35l41.c` 中强制 `DAC_PCM1_SRC=0x32`、`ASP_TX1_SRC=0x32`、`ASP_TX2_SRC=0x32`，让播放数据走 DSP 到功放；配合 mixer_paths 中的音量配置（817）出声。
- 相关文件：`kernel/.../techpack/audio/asoc/codecs/cs35l41_k81/cs35l41.c`、`device/xiaomi/dagu/audio/mixer_paths.xml`。
- 本轮未改动扬声器链路；录音中能录到系统提示音亦佐证播放正常。

### 2.2 麦克风（核心修复）

**现象**：录制文件极短（~10 倍时长压缩）、内容静音；HAL 日志 `in_read: pcm_read failed ret=-1 errno=5`（EIO），每 ~100ms 超时一次并清零缓冲。

**根因（两层）**：

1. **`TX_CDC_DMA_TX_3`（tx_macro_tx1 / AIF1）采集链路不传数据**：ASM 会话打开、READ 命令下发、RUN 成功，但 ADSP 从不返回带数据的 READ_DONE → ALSA `wait_for_avail()` 超时 → EIO → HAL 清零 + 10 倍压缩循环（之前的"静音/4.8kHz/8kHz"均由此造成）。
2. **DMIC（dmic2）路径本身静音**：即使把采集切到能传数据的 `TX_CDC_DMA_TX_4`（AIF2），DMIC 内容仍全 0（仅启动时 DC 瞬态）。已排除 DMIC 时钟/供电/抽取率等因素（VA_MCLK 已上电、0x3084=0x05、MIC BIAS3 2750/1800mV 均无效）。

**对照实验**（决定修复方案）：

| 组合 | 结果 |
|---|---|
| TX3 + DMIC (`dmic2`) | ❌ EIO，无数据 |
| TX3 + 模拟麦 (`main-mic`) | ❌ EIO，无数据 |
| TX4 + DMIC (`dmic2`) | ⚠️ 全长数据，但内容全 0 |
| **TX4 + 模拟麦 (`main-mic`)** | ✅ **全长 + 真实声音** |

**修复**：

- 采集 BE 切换到 **`TX_CDC_DMA_TX_4`（tx_macro_tx2 / AIF2）**；`handset-mic` 改走 **模拟麦 `main-mic`**（wcd938x ADC1：`SWR_MIC → TX DEC0 → AIF2`）。
- `device/xiaomi/dagu/audio/audio_platform_info.xml`：`TX_CDC_DMA_TX_3` 接口 → `TX_CDC_DMA_TX_4`
- `device/xiaomi/dagu/audio/mixer_paths.xml`：
  - `audio-record` 路径 → `TX_CDC_DMA_TX_4` 控件（Mixer/SampleRate/Channels/Format）
  - `main-mic` 路径 → `TX_CDC_DMA_TX_4 Channels` + `TX_AIF2_CAP Mixer DEC0=1`
  - `handset-mic` → `main-mic`
  - 全局把剩余的 `TX_CDC_DMA_TX_3` → `TX_CDC_DMA_TX_4`、`TX_AIF1_CAP Mixer` → `TX_AIF2_CAP Mixer`（所有采集路径与新 BE 一致）
- 相关内核/DT 配套：`dagu-audio-overlay.dtsi`（TX DMIC0/1 → MIC BIAS3 + VA_MCLK 依赖）、`soc-dapm.c`（`SND_SOC_DAPM_MIC` 作为 source endpoint）、`wcd938x.c`（DMIC/ADC SWR 时钟与数据通路调整）。
- `packages/apps/Recorder`：默认录音参数改为 48 kHz 单声道（匹配单麦采集路径）。

**验证**（录音文件 WAV 分析）：

```
多次录音：5.96s / 6.08s / 7.98s / 13.80s 全长
非零样本 ≈ 98–99%（如 655416/662400）
峰值 1412 / RMS 112（13.8s 录音）
HAL pcm_read failed = 0 次（无 EIO、无拆链循环）
```

### 2.3 相机视频录制（立体声采集）

**现象**：相机录制的视频音轨异常——AAC 包间隔 ~115ms（每包仅 21ms 音频）、内容全零（静音 + 时间轴拉伸）；与麦克风问题同类。

**根因（两层）**：

1. **通道数被覆盖导致 AFE 启动被拒**：相机使用 `AUDIO_SOURCE_CAMCORDER` + 立体声（2 声道，`channel_mask=0xc`）→ HAL `platform_get_input_snd_device()` 选中 `SND_DEVICE_IN_SPEAKER_DMIC_STEREO`（acdb 35）→ mixer 路径 `speaker-stereo-dmic-ef` → `speaker-dmic-endfire`（`TX_CDC_DMA_TX_4 Channels = Two`）。但随后应用的 `audio-record` 路径又把 `TX_CDC_DMA_TX_4 Channels` 覆盖回 `One`，与 2 声道/通道掩码 0x6 不一致 → ADSP 拒绝 `AFE_PORT_CMD_SET_PARAM_V3`（`ADSP_EBADPARAM`，-22）→ `__afe_port_start: AFE enable for port 0xb039 failed -22` → `pcm_prepare returned -1` 重试循环（每 ~110ms 重开）→ 录音静音/稀疏。
2. **endfire 路径用 DMIC**：即使 AFE 起来（通道数修复后），`speaker-dmic-endfire` / `handset-dmic-endfire` 配的是 DMIC 输入（DMIC1/DMIC4），而 dagu 的 DMIC 路径静音 → 仍无声音。

**修复**（`device/xiaomi/dagu/audio/mixer_paths.xml`）：

- 从 `audio-record` 路径移除 `TX_CDC_DMA_TX_4 Channels` 控件，让设备路径自己决定通道数（`main-mic`=One；`endfire`=Two）
- `speaker-dmic-endfire` / `handset-dmic-endfire` 改为使用已验证的**模拟麦**（`TX DEC0/DEC1 ← SWR_MIC/ADC0`，`TX_AIF2_CAP Mixer DEC0/DEC1=1`，`ADC1_MIXER Switch=1`），双 DEC 输出相同信号形成立体声

**验证**：

```
相机视频 4.42s 音轨 → 解码 PCM 4.42s（不再稀疏）
非零样本 419727/424410 (98.9%)，峰值 517，RMS 94
左/右声道均有声音（各 ~210k 非零样本）
AFE: [CSPL] crus_afe_port_start: 0xb039 成功；adm_open ... channel_mode:2
HAL: start_input_stream exit 正常、pcm_read failed = 0
```

同时确认普通录音机（单声道 `handset-mic → main-mic`）仍正常（3.94s、97% 非零）。

---

## 3. 手写笔

- `himax-stylus` 输入设备正常注册、`dmesg`/`getevent -pl` 可见，`dumpsys input` 中 Enabled=true。
- 此前轮次已完成适配，本轮未改动。

---

## 4. 键盘翻到背面后停止输入

**发现**：dagu 的 `gpio_keys` 带两个霍尔开关（`dagu-sm8250.dtsi`）：
- `hall_key`：GPIO110 → `SW_LID`
- `hall_key1`：GPIO121 → **`SW_TABLET_MODE`**（键盘盖翻到背面时上报 pressed）

**实现**（框架层 `frameworks/base/services/core/java/com/android/server/input/InputManagerService.java`）：

1. `deliverTabletModeChanged()` 中，`SW_TABLET_MODE` 变化时调用 `updateKeyboardCoverInputDevices(inTabletMode)`：
   - 对键盘盖虚拟设备（`Xiaomi Keyboard` / `Xiaomi Consumer` / `Xiaomi Mouse` / `Xiaomi Touch`）
   - tablet mode 时 `mNative.disableInputDevice(id)`，翻回时 `mNative.enableInputDevice(id)`
2. `systemRunning()` 中读取 `getSwitchState(-1, SOURCE_ANY, SW_TABLET_MODE)` 应用初始状态（`SwitchInputMapper` 只上报变化、不上报初始值，否则开机即处于平板模式时不会触发）。

**验证**：

```
I InputManager: Tablet mode: disabling keyboard cover device Xiaomi Mouse (id=9)
I InputManager: Tablet mode: disabling keyboard cover device Xiaomi Keyboard (id=4)
I InputManager: Tablet mode: disabling keyboard cover device Xiaomi Consumer (id=3)
I InputManager: Tablet mode: disabling keyboard cover device Xiaomi Touch (id=2)
```

`dumpsys input` 确认：Xiaomi Keyboard / Consumer / Mouse / Touch 均 `Enabled: false`；`himax-touchscreen`、`himax-stylus`、`xiaomi-touch`、`gpio-keys`、`qpnp_pon` 保持 `Enabled: true`。
用户实测确认：翻回正常位置时键盘可正常输入（enable 路径生效），翻到背面时停止输入。

**其他**：`dagu-pinctrl.dtsi` 中给 gpio110/121 配置了输入 + 上拉（hall 传感器 pinctrl）。

---

## 5. 其他适配修复（内核/设备树/框架）

- **电源/充电**：`smb5-lib-dagu.c` 修正 `return 0` 位置与 typec recheck 括号；`bq2597x_charger_dagu.c` 用整数运算替代内核中非法的浮点/NEON 计算。
- **触觉反馈**：`aw8697_dagu.c` 修正 `printk` 格式（`%p`）。
- **调试配置**：`debugfs.config` / `sm8250-common.config` 打开 `DEBUG_FS`、`DYNAMIC_DEBUG`、`SND_DEBUG`。
- **显示**：`dagu-sm8250.dtsi` 指定 `sde_dsi` 默认面板 `dsi_k81_42_02_0a_dual_cphy_video`。
- **设备树公共库**：`device/xiaomi/sm8250-common` 的 `extract-files.py` / `proprietary-files.txt` 针对平板（无蜂窝/GNSS/NFC）与 LineageOS 24 的 WFD/音频 blob 依赖做了调整。
- **设备树 `device/xiaomi/dagu`**：FCM nanoapp（`touchfeature`/`keyboardnanodev`/键盘相关）、SELinux 策略与 `hwservice_contexts`、RRO overlay、sensors、`keyboardflipd` 等随整棵设备树提交。

---

## 6. 源码改动清单与提交

全部改动已分别提交到各自仓库的 **`dagu-24.0`** 分支（基于 LineageOS 24.0 上游）：

| 仓库 | 分支 | 提交 | 说明 |
|---|---|---|---|
| `kernel/xiaomi/sm8250` | `dagu-24.0` | `a2eb8173b`、`ff3a594f1`、`9a6779276`、`863aca477`、`318d09615` | 电源/触觉/debugfs；DSI 面板；音频（soc-dapm、cs35l41、wcd938x、audio-overlay）；hall pinctrl；键盘 Caps Lock LED 命令 |
| `frameworks/base` | `dagu-24.0` | `ac6dbeeec` | tablet mode 禁用/恢复键盘盖设备 |
| `device/xiaomi/sm8250-common` | `dagu-24.0` | `8a03ecd`、`1a221c3` | blob 提取脚本与清单调整；recovery QTI DRM 后端 |
| `packages/apps/Recorder` | `dagu-24.0` | `65ce5a4` | 默认 48 kHz 单声道录音 |
| `device/xiaomi/dagu` | `lineage-24.0`（新建） | `392eaa6`、`b85a164` | 设备树（98 个文件，5.7 MB）；音频 XML 修复（含相机立体声采集路径） |

> `hardware/qcom-caf/sm8250/audio` 已恢复干净（无改动）。

**补丁/备份产物**（本目录）：

```
dagu-los24/
├── SUMMARY.md                    ← 本文档
├── patches/
│   ├── kernel/0001..0004-*.patch
│   ├── frameworks-base/0001-*.patch
│   ├── sm8250-common/0001-*.patch
│   └── recorder/0001-*.patch
├── device_xiaomi_dagu.tar.gz     ← 设备树归档
├── device_xiaomi_dagu.bundle     ← 设备树 git bundle（可用 git clone 恢复）
└── local_manifests/dagu.xml      ← 开源发布用的 repo local manifest 模板
```

---

## 7. 构建与部署

```bash
cd /home/oldfish/Projects/lineage-24
source build/envsetup.sh
breakfast dagu
GOMEMLIMIT=12GiB GOGC=100 make bootimage dtboimage audio.primary.kona services vendorimage -j6
```

- **boot / dtbo**：`fastboot flash boot out/target/product/dagu/boot.img`、`fastboot flash dtbo out/target/product/dagu/dtbo.img`（`BOARD_KERNEL_SEPARATED_DTBO := true`，dtbo 是独立分区）
- **音频配置**：`device/xiaomi/dagu/device.mk` 用 `find-copy-subdir-files` 把 `device/xiaomi/dagu/audio/*` 装到 `/vendor/etc`，随 `vendorimage` 生效
- **框架**：`services` 产物推送 `/system/framework/services.jar` + `/system/framework/oat/arm64/services.{odex,vdex,art}`
- **HAL**：`audio.primary.kona.so` → `/vendor/lib/hw/`
- 设备 `/vendor`、`/system` 需 `adb root` + `mount -o remount,rw`

> 说明：设备当前 boot 为清理调试日志后的版本（`soc-pcm.c` 中还保留了一条 `dev_info`）；源码树中该行也已移除，下次重新编译 boot 即完全一致，不影响功能。其余已提交源码与设备上刷入/推送的版本一致。

---

## 8. 如何验证

**录音分析**（拉取最新 WAV）：

```bash
adb pull "/data/media/0/Recordings/Sound records/xxx.wav" /tmp/rec.wav
python3 - <<'EOF'
import struct, array
d=open('/tmp/rec.wav','rb').read(); h=struct.unpack('<HHIIHH', d[20:36]); s=array.array('h', d[44:])
nz=sum(1 for v in s if v!=0); pk=max(abs(v) for v in s); rms=(sum(v*v for v in s)/len(s))**0.5
print('rate=%d 时长=%.2fs 非零=%d/%d 峰值=%d RMS=%.0f' % (h[2], len(s)/h[2], nz, len(s), pk, rms))
EOF
```

正常：时长为实际录音时长、非零样本 >95%、无 `in_read: pcm_read failed` 日志。

**键盘翻面**：

```bash
adb shell dumpsys input | grep -E '^    [0-9]+: (Xiaomi|himax|xiaomi)'
adb shell logcat -d -s InputManager | grep 'Tablet mode'
```

**其他**：`adb shell getprop init.svc.audioserver`（应为 running）；`adb shell getevent -pl | grep -A3 himax-stylus`。

---

## 9. 已知遗留

1. **citsensorservice SSC 通信失败**（非阻塞，传感器本身功能正常）。
2. **DMIC（dmic2）采集静音**、**`TX_CDC_DMA_TX_3`/AIF1 不传数据**：当前所有采集（录音机、相机视频）均已改用模拟麦 + `TX_CDC_DMA_TX_4`/AIF2，功能正常；DMIC 根因未继续深挖（已排除 DMIC 时钟/供电/抽取率）。
3. 设备树 `prebuilts/`（固件、HAL 预编译）和 `proprietary/`（ACDB 校准数据）来自 MIUI，若公开发布需注意版权/许可（见下节）。

---

## 10. 开源发布指南

**不要上传整棵 100 GB 源码树**。LineageOS 源码由官方 manifest 管理，任何人都能 `repo init` 拉取；你只需要公开「你新增/改动的部分」。

### 10.1 需要公开的内容

| 内容 | 形式 | 说明 |
|---|---|---|
| `device/xiaomi/dagu` | 独立 git 仓库 | 你的设备树，最核心的作品（98 文件 / 5.7 MB） |
| `kernel/xiaomi/sm8250` | fork 上游 + `dagu-24.0` 分支 | 内核 GPL-2.0：**分发 boot.img 就必须公开对应内核源码** |
| `frameworks/base`、`packages/apps/Recorder`、`device/xiaomi/sm8250-common` | fork + 分支，或 patch 系列 | 改动很小（1–2 个提交），也可只发布 `git format-patch` |
| 构建说明 + local manifest + 补丁 | README / `local_manifests/dagu.xml` / `patches/` | 让别人能一键同步 + 构建 |

**不要公开**：
- `vendor/xiaomi/dagu/proprietary` 等 MIUI 专有 blob（653 MB+，版权属于小米/高通）——按 LineageOS 惯例只放 `proprietary-files.txt` 清单 + `extract-files.py`，让使用者自己从 MIUI ROM 提取；
- `out/` 构建输出、`/home/oldfish/Projects/lineage-24` 整树、密钥等。

### 10.2 推荐做法（GitHub/GitLab）

1. 建一个组织/账号，创建仓库（可参考本目录 `local_manifests/dagu.xml` 的命名）：
   - `android_device_xiaomi_dagu`（新建仓库，推 `device/xiaomi/dagu`）
   - `android_kernel_xiaomi_sm8250`（fork 内核仓库，推 `dagu-24.0` 分支）
   - `android_frameworks_base`、`android_packages_apps_Recorder`、`android_device_xiaomi_sm8250-common`（fork 后推 `dagu-24.0`）
2. 写 `README.md`：设备信息、功能状态、构建步骤（repo init + local manifest + extract blobs + breakfast + make）、已知问题、致谢。
3. 用 `repo init -u https://github.com/LineageOS/android.git -b lineage-24.0` 初始化官方树，把 `local_manifests/dagu.xml` 放入 `.repo/local_manifests/`（把里面的 `OldFish` 换成你的 GitHub 用户名/组织名），`repo sync -c -j8` 即可拉到你的仓库。
4. 发布 Release（可选）：`boot.img`、`dtbo.img`、完整 ROM zip；记得同时公开内核源码（GPL 要求），并附构建说明。
5. 许可与署名：保留 LineageOS 原有版权声明；对你改动的文件在提交中说明作者；框架/设备树沿用 Apache-2.0，内核沿用 GPL-2.0。

### 10.3 备选方案

- **纯补丁包**：公开 `device/xiaomi/dagu` + `patches/`（本项目已生成 `git format-patch` 补丁），别人 `git am` 即可复现；缺点是不如直接 fork 仓库方便。
- **整树打包**：不推荐——100 GB 体积大、含大量与设备无关内容且易违反第三方许可；仅在无法使用 git 托管时才考虑（并排除 `out/`、专有 blob、密钥）。

### 10.4 注意（MIUI 专有文件）

`device/xiaomi/dagu/prebuilts/`（cs35l41 固件、HAL 预编译等）与 `device/xiaomi/dagu/proprietary/`（ACDB 音频校准）来自 MIUI。公开前建议：
- 将这些目录 `git rm --cached` 并加入 `.gitignore`，改用提取脚本从用户自己的 MIUI 包中获取；或
- 保留但由你自行评估合规性（不要分发 MIUI 系统镜像本身）。

## 11. Recovery 白屏修复（QTI DRM 后端）

**现象**：进入 LineageOS recovery 后屏幕白屏。

**定位**：
- recovery 本身运行正常（adbd、`Starting recovery`、minui 日志都在）；
- 日志显示 recovery 用的是通用 DRM 后端 `MinuiBackendDrm`：`Display Mode 0` → `Choosing display mode #0` → 分配 framebuffer → 单一整宽 plane 提交；
- DRM 状态确认管线已 active（DSI-1 ↔ crtc-0），但对 **双 DSI / 2 个 LM** 的面板（`1600x2560@120`，topology `lm:2 comp_enc:2 intf:2`）通用后端只提交了一个 1600 宽 plane，没有按 2 个 LM 左右分割 → 白屏；
- 树里已有 QTI 专用后端 `MinuiBackendDrmQti`（`bootable/recovery/minui/graphics_drm_qti.cpp`，atomic commit + 按 LM 拆分 plane + SPR 初始化），但 soong 配置 `recovery.target_recovery_uses_qti_drm` 在本树中从未被设置（`build/make/core/android_soong_config_vars.mk` 未接线）。

**修复**（`android_device_xiaomi_sm8250-common` 提交 `1a221c3`）：

```makefile
# device/xiaomi/sm8250-common/BoardConfigCommon.mk
TARGET_RECOVERY_USES_QTI_DRM := true
$(call soong_config_set_bool, recovery, target_recovery_uses_qti_drm, true)
```

**验证**：
- `librecovery_ui.so` 含 `MinuiBackendDrmQti` 符号；
- recovery 日志：`number of lms in topology 2`；
- DRM 状态：`plane-0: 800x2560+0+0`、`plane-1: 800x2560+800+0`、`crtc-0 active=1`、`plane_mask=3` —— 前后半屏分别由 2 个 plane 驱动；
- 注意 `graphics_drm_qti.cpp` 里的 `Atomic Commit failed ...` 提示判断写反了（`drmModeAtomicCommit` 返回 0 才成功），实际提交是成功的。

**线刷包**：`vendor_boot.img` 更新为启用 QTI 后端的版本（sha256 `c339d3e3…`）。

## 12. 键盘 Caps Lock 指示灯修复

**现象**：小米平板 5 Pro 12.4 的磁吸键盘带 Caps Lock 指示灯，但无论大小写如何切换，灯都不亮。

**定位**：
- 键盘盖是 Nanosic 方案（I2C `0x4c`，`compatible = "nanosic,803"`）；内核 `drivers/input/keyboard/nanosic_driver/` 注册了 4 个虚拟 HID 设备（`Xiaomi Keyboard / Mouse / Touch / Consumer`，VID `15D9`），键盘 HID 报告描述符里包含 LED Output 报告（Report ID `0x05`，bit1 = CapsLock）；
- Android 侧链路完整：`KeyboardInputMapper::updateLedState()` → `setLedState(ALED_CAPS_LOCK)` → 写 `EV_LED` 到 `/dev/input/event3` → 内核 `hidinput_input_event` → `hidinput_led_worker` → `hid_hw_output_report`；
- 但 `nano_input.c` 的 HID `output_report` 回调 **`Nanosic_input_set_report` 是空桩**：只打印 `"would not write i2c cmd"` 就返回 `-EINVAL`（真正的 `Nanosic_i2c_write` 被注释掉了）→ LED 报告全部被丢弃。

**修复**（`android_kernel_xiaomi_sm8250` 提交 `318d09615`）：在 `Nanosic_input_set_report` 中把 HID LED 报告翻译成 MCU feature 命令帧，经 I2C 发送：

```
32 00 4E 31 80 38 26 01 <01=亮|00=灭> <checksum（4E+31+80+38+26+01+val）>
```
（与驱动已有的 `read_keypad_status` 等命令同格式；帧补零到 66 字节）

**验证**（`dagu-24.0` 新内核 `#58`）：
- 触发 EV_LED 后 dmesg 出现 `nanodev: set keyboard caps LED -> [[[32004E3180382601015F...]]]`，MCU 回执 `...802601013300...`（开关对应 `26 01 01` / `26 01 00`）；
- 实机按 Caps Lock：大小写切换与指示灯亮/灭同步 ✅。

---

*文档生成：2026-12-27；源码树提交于 `lineage-24.0` + `dagu-24.0` 分支。*
