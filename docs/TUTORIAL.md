# 无界 15X（8745HS）macOS Tahoe 黑苹果完整教程

当前稳定版方案，2026-12-28 实机验证。只保留最终走通的路线，前期试错路线已剔除。

## 0. 硬件与目标状态

| 部件 | 规格 | 状态 |
|---|---|---|
| 机型 | 机械革命无界 15X（WUJIE15XA），BIOS N.1.14MRO50 | — |
| CPU / 核显 | Ryzen 7 8745HS / Radeon 780M（1002:1900） | Metal，内屏 2560×1600@120Hz，HiDPI |
| 内存 / 硬盘 | 32GB DDR5-5600 / Crucial P3 Plus 1TB | macOS 分区约 162GB APFS |
| 内屏 | BOE NE153QDM-NY1，2560×1600@120Hz | 正确识别，亮度可调 |
| Wi-Fi / 蓝牙 | MT7922（14c3:7922）/ USB 13d3:3585 | Wi-Fi 6、蓝牙、AirDrop 均可用 |
| 声卡 | Senary SN6140（14f1:1f87） | SimpleHDA + `alcid=21` |
| 触摸板 / 键盘 | I2C HID UNIW0001 / PS/2 | VoodooI2C / VoodooPS2 |
| 有线网卡 | Motorcomm YT6801 | 未装 DEXT，可选 |
| 睡眠 | 固件无 S3 | 先关闭，休眠 S4 待配 |

系统：macOS Tahoe **26.7.3（25G342）**，OpenCore 1.0.8。版本必须对齐驱动验证版本，不要用在线恢复装最新版。

## 1. 用到的工具与来源

| 工具 | 用途 | 来源 |
|---|---|---|
| 同型号 EFI 仓库 | EFI 本体（SSDT、补丁、kext 组合） | QiRanChenk/MECHREVO-WUJIE15XA-8745HS-Hackintosh |
| nullarc 0.4.0-alpha | 780M 显卡驱动（PhxBringup + 系统侧 PhxAccel/phxboot） | luuumi-dev/nullarc release |
| 作者 fork scaled-modes | HiDPI 缩放模式 PhxAccel | QiRanChenk/nullarc `scaled-modes` 分支自编译 |
| AirportMtkWlan 2.4.8 + AirportMtkBt | MT7922 Wi-Fi/蓝牙/AirDrop（awdl0） | Arxusion/AirportMtkWlan release |
| AMFIPass 1.4.1 / SimpleHDA 1.0.3 | 授权原因未随 EFI 分发，单独下载 | 各自官方 release |
| GenSMBIOS | 生成 MacBookPro16,1 三码 | corpnewt/GenSMBIOS |
| Xcode Command Line Tools + MacKernelSDK | 自编译 PhxAccel | Apple / acidanthera |
| 作者 tools/gpuclk | 核显限频 800MHz 治风扇 | 同型号仓库 `tools/gpuclk` |
| 微PE / DiskGenius | PE 下加 BCD 启动项 | 任意 PE |
| ocvalidate | config 校验 | OpenCorePkg Utilities |

本仓库 EFI 即上述组合的整理版（脱敏三码，缺 PhxBringup/AMFIPass/SimpleHDA 三个 kext 需自备）。

## 2. 前期准备

1. **BIOS**：UMA 显存设 **512MB**，Secure Boot 关闭。
2. **分区**：Windows 磁盘管理在内置盘分出约 160GB 未分配空间（或先建 NTFS 卷占位，安装时在磁盘工具抹成 APFS）。
3. **系统镜像**：下载 **26.7.3 完整 InstallAssistant.pkg**，做成离线安装 U 盘（createinstallmedia）。不要用恢复模式在线安装，会装成最新小版本且与驱动验证版本不一致。
4. **安全红线**：任何抹盘/格式化命令，先用 `diskutil list` 核对确切磁盘标识、容量、内置还是外置，绝不只按卷名定位（同名卷会误格内置数据分区）。唯一引导 U 盘在验证新路径前不动。

## 3. 组装 EFI（U 盘引导先行）

1. 以同型号仓库 EFI 为本体，或直接用本仓库 `EFI/`。
2. 补齐三个 kext 到 `EFI/OC/Kexts/`：`PhxBringup.kext`（取 nullarc 0.4.0-alpha release 里的）、`AMFIPass.kext`、`SimpleHDA.kext`。
3. 用 GenSMBIOS 生成 MacBookPro16,1 三码填入 `config.plist` 的 PlatformInfo（仓库内已清空）。
4. Wi-Fi/蓝牙用新版栈：`AirportMtkWlan.kext` 2.4.8 + `AirportMtkBtFw.kext` + `AirportMtkBtPatcher.kext`，不要与 SimpleMtk 系列混装；config 里三条 kext 条目对应改名。
5. boot-args 保持仓库默认（`alcid=21` 等），首次引导可加 `-v` 看日志，稳定后去掉。不要加 fork 专属的 `phxgfxoff=1 phxfb2=1 phxfb3=1`，对应组件没装时不要开。
6. `ocvalidate config.plist` 校验 0 错误，确认 config 引用的文件都存在。
7. EFI 放到 U 盘独立 FAT32 分区（本机方案：Ventoy / VTOYEFI / OPENCORE 三分区共存，OPENCORE 分区放 EFI）。

关键配置点（仓库已带，勿改）：4 个 SSDT（EC-USBX-WUJIE、PLUG-ALT、BAT-WUJIE、AC0-WUJIE）、3 条 ACPI 补丁（BAT0 `_BIF`、AC0 `_PSR`、XS3→`_S3`）、15XA 固件的细粒度 AMD MmioWhitelist、Booter 的 MAT 组合（EnableWriteUnprotector=false、RebuildAppleMemoryMap=true、SyncRuntimePermissions=true）、`SetApfsTrimTimeout=0`（P3 Plus）。

## 4. 安装 macOS

1. F7 选 U 盘 OpenCore，选安装器。
2. 磁盘工具把预留分区抹成 APFS（卷名随意），安装到该卷。安装器里 Wi-Fi 可用（MT7922 驱动在 EFI 里）；不行就 iPhone USB 共享网络。
3. 装完进桌面先验证：显示器名称应为 **BOE NE153QDM-NY1**（显示 Unknown Display 说明 EFI 不对，不要继续装显卡驱动）、电池可读、声音有输出设备、Wi-Fi/蓝牙/触摸板正常。
4. 立刻关睡眠：`sudo pmset -a disablesleep 1`。休眠没配好之前不要合盖睡眠、不要拔电源试（曾冻结）。

## 5. 显卡驱动（WindowServer 接管）

1. 下载 nullarc 0.4.0-alpha release 解压，先自检：`sudo ./install.sh --check`（应报 26.7.3、boot-args 齐、SIP 已放松、找到 780M）。
2. 确认 EFI 里的 PhxBringup 是 release 版（build 34），不是旧的。
3. 安装：`sudo ./install.sh --windowserver`。
4. 重启两次：第一次武装，第二次接管。成功标志：桌面流畅、液态玻璃渲染、亮度可调、无 WindowServer 崩溃弹窗；`sysctl debug.nvaccel_iop_ok` 持续增长。
5. 回退：`sudo touch /Users/Shared/gpu/phxboot-off` 后重启回软件帧缓冲排障。

## 6. HiDPI（可选但推荐）

1. 装 Xcode Command Line Tools，克隆 QiRanChenk/nullarc 的 `scaled-modes` 分支和 MacKernelSDK。
2. 编译 PhxAccel，备份原版后替换 `/Library/Extensions/PhxAccel.kext`，修正权限，跑 `sudo /Users/Shared/gpu/kinst.sh` 重建 AuxKC。
3. 重启后显示设置里有 1280×800 / 1440×900 / 1920×1200 三档 HiDPI。实测 1920×1200@120Hz 可用；1440×900 档出现过闪烁和一次 WindowServer 崩溃，慎用。

## 7. 风扇与功耗

nullarc 把核显频率钉在 2600MHz 是风扇常转主因。克隆同型号仓库，装限频守护：

```bash
cd ~/wujie15xa/tools/gpuclk && sudo ./install.sh
cat /var/log/gpuclk.log   # 应看到 SMU 800MHz cap 成功
```

浏览器视频无硬件解码（VCN 未接），看视频风扇转属正常，关浏览器明显安静。

## 8. AirDrop

AirportMtkWlan 2.4.8 起 Tahoe 原生出 `awdl0`。升级 Wi-Fi/蓝牙 kext 到 2.4.8 全套（见第 3 步）后重启，`ifconfig awdl0` 有输出即可隔空投送，实测双向可用。

## 9. 引导转到硬盘（默认 Windows，F7 选 macOS）

1. macOS 里 `diskutil list` 确认内置 ESP 标识（本机 disk0s1，314.6MB），挂载：`sudo diskutil mount disk0s1`。
2. 先备份 ESP 现有引导：把 `EFI/Microsoft` 和 `EFI/Boot` 整份拷到 Mac 用户目录留底。
3. 拷贝 OpenCore 进 ESP（与 Microsoft 并排，不覆盖其文件）：
   ```bash
   cp -R /Volumes/OPENCORE/EFI/OC "/Volumes/NO NAME/EFI/"
   cp /Volumes/OPENCORE/EFI/BOOT/BOOTx64.efi "/Volumes/NO NAME/EFI/Boot/bootx64.efi"
   ```
   第二条是把 fallback 引导换成 OpenCore 的（24KB），Windows 本体引导在 Microsoft 目录里不受影响。
4. PE 或 Windows 管理员终端给 ESP 分配盘符 S 后加启动项：
   ```
   bcdedit /store S:\EFI\Microsoft\Boot\BCD /copy {bootmgr} /d "OpenCore"
   bcdedit /store S:\EFI\Microsoft\Boot\BCD /set {返回的GUID} path \EFI\OC\OpenCore.efi
   bcdedit /store S:\EFI\Microsoft\Boot\BCD /set {返回的GUID} device partition=S:
   ```
5. 验证：拔 U 盘，不按 F7 直进 Windows；按 F7 选 OpenCore 进 macOS。U 盘留作救援盘。
6. 双系统时间同步：Windows 管理员终端跑
   `reg add "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\TimeZoneInformation" /v RealTimeIsUniversal /t REG_DWORD /d 1 /f`，再同步一次时间。

## 10. 日常注意事项

- **不要随手升级 macOS**：系统更新会删 PhxGPU 插件导致显卡驱动失效。关掉自动更新，升级前等上游确认兼容。
- 睡眠保持关闭，直到休眠 S4 按作者 fork + phxwake 配好再开。
- 已知问题：图片/半透明界面偶有撕裂闪烁（surface 同步类，等上游 surface 修复分支合并）；登录界面缩放偏小偏右下；1440 档不稳定；无 VCN 硬解；外接屏未配（需 hdmi-fb2 分支）。
- 每次改 EFI 前备份当前可用版，改完先 U 盘验证再同步到硬盘 ESP。
- 上游盯守：同型号仓库、luuumi-dev/nullarc、QiRanChenk/nullarc fork、AirportMtkWlan，每天两次，只报实质变化。

## 11. 版本管理

本仓库语义化版本 + CHANGELOG + tag。当前 v1.0.0 为首个实机验证版。后续每次驱动/EFI 变更：更新 CHANGELOG、打新 tag、config 永远脱敏三码、不能分发的 kext 不入库。
