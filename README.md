# MECHREVO WUJIE 15X (8745HS) — macOS Tahoe Hackintosh

机械革命无界 15X（WUJIE15XA，Ryzen 7 8745HS / Radeon 780M）在 macOS Tahoe 26.7.3 上的 OpenCore EFI，实机验证可用。基于 [QiRanChenk 同型号仓库](https://github.com/QiRanChenk/MECHREVO-WUJIE15XA-8745HS-Hackintosh) + [nullarc](https://github.com/luuumi-dev/nullarc) 0.4.0-alpha 显卡驱动，本仓库做整理与版本管理。

完整步骤见 [docs/TUTORIAL.md](docs/TUTORIAL.md)。

## 状态

| 部件 | 状态 |
|---|---|
| 核显 780M / 内屏 2560×1600 | ✅ Metal，120Hz，HiDPI 1280/1440/1920（作者 fork scaled-modes 自编译 PhxAccel） |
| Wi-Fi / 蓝牙 MT7922 | ✅ 无 AirDrop / 接力 |
| 声卡 SN6140 / 电池 / 亮度键 | ✅ SimpleHDA + `alcid=21` |
| 触摸板 / 键盘 | ✅ VoodooI2C / VoodooPS2 |
| 有线网卡 YT6801 | ⚠️ 需另装 DEXT |
| 睡眠 / 外接屏 | ⚠️ 未配（固件无 S3，休眠 S4 待做） |

已知问题：半透明/图片界面偶有闪烁花屏；1440×900 档 WindowServer 崩过一次；浏览器视频无硬解、CPU 占用偏高。等上游修复中。

## 使用

1. 用 GenSMBIOS 生成 MacBookPro16,1 三码，填入 `EFI/OC/config.plist`（仓库内已清空）。
2. 补齐授权原因未分发的 kext 到 `EFI/OC/Kexts/`：`PhxBringup.kext`（nullarc release）、`AMFIPass.kext`、`SimpleHDA.kext`。
3. BIOS 里 UMA 设 512MB，U 盘引导进系统后按 nullarc 文档运行 `install.sh --windowserver`；HiDPI 用 scaled-modes 分支自编译 PhxAccel 替换。
4. 装同型号作者仓库的 `tools/gpuclk` 限频核显到 800MHz，否则风扇常转。
5. 睡眠先关闭：`sudo pmset -a disablesleep 1`。不要随手升级 macOS，更新会删 PhxGPU 插件。

## 版本

语义化版本 + [CHANGELOG](CHANGELOG.md)，每版打 tag。当前 v1.0.0（2026-12-27）。
