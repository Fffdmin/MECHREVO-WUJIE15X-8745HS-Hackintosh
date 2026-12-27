# MECHREVO WUJIE 15X (8745HS) — macOS Tahoe Hackintosh

机械革命无界 15X（WUJIE15XA，Ryzen 7 8745HS / Radeon 780M）在 macOS Tahoe 26.7.3 上的 OpenCore EFI，实机验证可用。

## 硬件

| 部件 | 型号 | 状态 |
|---|---|---|
| CPU | AMD Ryzen 7 8745HS (Zen 4) | ✅ AMDRyzenCPUPowerManagement |
| 核显 | Radeon 780M `1002:1900` | ✅ nullarc 驱动，Metal，内屏 120Hz |
| 内屏 | BOE NE153QDM-NY1 2560×1600@120Hz | ✅ HiDPI 1280×800 / 1440×900 / 1920×1200（作者 fork scaled-modes） |
| Wi-Fi / 蓝牙 | MediaTek MT7922 | ✅ AirportMtkWlan + SimpleMtkBt（无 AirDrop/接力） |
| 声卡 | Senary SN6140 | ✅ SimpleHDA + AppleALC `alcid=21` |
| 电池 / AC | — | ✅ SSDT-BAT / SSDT-AC0 |
| 触摸板 / 键盘 | I2C HID / PS2 | ✅ VoodooI2C / VoodooPS2 |
| 有线网卡 | Motorcomm YT6801 | ⚠️ 需另装 DEXT |
| 睡眠 | — | ⚠️ 关闭中，休眠 S4 待配（固件无可用 S3） |
| 外接显示器 | HDMI / USB-C | ⚠️ 待测（作者 fork hdmi-fb2） |

## 来源与致谢

EFI 基于 [QiRanChenk/MECHREVO-WUJIE15XA-8745HS-Hackintosh](https://github.com/QiRanChenk/MECHREVO-WUJIE15XA-8745HS-Hackintosh)（同型号作者的日用配置），显卡驱动为 [luuumi-dev/nullarc](https://github.com/luuumi-dev/nullarc) 0.4.0-alpha + [QiRanChenk/nullarc](https://github.com/QiRanChenk/nullarc) `scaled-modes` 分支自编译的 PhxAccel。本仓库是个人实机验证后的整理与版本管理，功劳归上游作者。

## 使用前必读

1. **生成自己的 SMBIOS**：`EFI/OC/config.plist` 里三码已清空，用 GenSMBIOS 生成 MacBookPro16,1 的序列号/MLB/UUID/ROM 填入，不要用别人的。
2. **补齐三个 kext**（授权原因不随仓库分发）：`PhxBringup.kext`（nullarc release 里）、`AMFIPass.kext`、`SimpleHDA.kext`，放进 `EFI/OC/Kexts/`，config 里已有对应条目。
3. **系统侧驱动**：进桌面后按 nullarc 的 INSTALL 文档运行 `install.sh --windowserver` 安装 PhxAccel/插件；HiDPI 需用 scaled-modes 分支自编译 PhxAccel 替换。
4. **GPU 限频**：装同型号作者仓库的 `tools/gpuclk`，把核显上限压到 800MHz，否则风扇常转。
5. BIOS 里 UMA 设 512MB；睡眠先保持关闭（`sudo pmset -a disablesleep 1`），休眠配好前不要合盖睡。
6. 不要随手升级 macOS，更新会删 PhxGPU 插件；升级前先确认 nullarc 兼容。

## 已知问题

- 带图片/半透明材质的界面偶有闪烁、花屏（插件 surface 混合问题，等上游修）
- 1440×900 档 WindowServer 崩过一次，1920×1200 档相对稳定
- WindowServer CPU 占用偏高（驱动每帧 CPU 拷贝画面，固有成本）
- 无 AirDrop / 接力 / 通用剪贴板（MT7922 无 AWDL）
- 拔电源冻结未复测；外接屏、休眠未配

## 版本管理

语义化版本 + CHANGELOG，每版打 tag 并附 EFI zip。见 [CHANGELOG.md](CHANGELOG.md)。
