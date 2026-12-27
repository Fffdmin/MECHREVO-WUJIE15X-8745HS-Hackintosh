# Changelog

## v1.0.0 — 2026-12-27

首个实机验证可用版本。

- EFI 基于 QiRanChenk 同型号仓库，OpenCore 1.0.8，`ocvalidate` 0 错误
- macOS Tahoe 26.7.3 (25G342)，内屏 BOE NE153QDM-NY1 正确识别，120Hz
- nullarc 0.4.0-alpha（PhxBringup build 34）WindowServer 接管成功，液态玻璃、亮度、声音、电池正常
- scaled-modes 分支自编译 PhxAccel，HiDPI 1280×800 / 1440×900 / 1920×1200
- gpuclk 限频 800MHz + 时钟门控，解决风扇常转
- config 去掉 `-v`，禁用自定义 Windows 入口（保留自动检测）
- SMBIOS 三码清空；PhxBringup/AMFIPass/SimpleHDA 不随仓库分发
