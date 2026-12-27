# dynabook-g83fp-10gen-hackintosh-efi

东芝 dynabook G83/FP（Portege X30L-G，10 代 Comet Lake-U）黑苹果 EFI，macOS Sonoma 14.8.x，基于 **OpenCore 1.0.8 RELEASE**。

> 同机壳的 11 代（Tiger Lake + Iris Xe）方案请看 [xiananliu/g83-11gen-hackintosh-tahoe-efi](https://github.com/xiananliu/g83-11gen-hackintosh-tahoe-efi)。本 EFI 的 ACPI（SSDT-XOSI / GPI0 / GPRW / EC-USBX）和启动界面图标沿用该项目，核显部分因 UHD 620 与 Iris Xe 完全不同而自成一套。

## 1. 最低系统要求

| 项目 | 版本 / 说明 |
|------|------------|
| macOS | Sonoma 14.8.x（14.8.5 / 23J423 实测） |
| OpenCore | 1.0.8 RELEASE（仓库内已含） |
| BIOS | 关闭 **Secure Boot** 即可，其余保持默认。CFG Lock 未解锁，由 `AppleCpuPmCfgLock` / `AppleXcpmCfgLock` 处理 |

## 2. 机型信息

| 项目 | 值 |
|------|-----|
| 机器 | Toshiba dynabook G83/FP（Portege X30L-G） |
| CPU | Intel Core i7-10510U（Comet Lake-U，4 核 8 线程） |
| 核显 | Intel UHD Graphics 620（`0x9BC8`，原生 device-id） |
| 内存 | 32 GB DDR4-2667 |
| 硬盘 | NVMe SSD，与 Windows 双系统 |
| 网卡 | Intel Dual Band Wireless-AC 8265（`8086:24fd`）+ 蓝牙；有线 Intel I219-V |
| 声卡 | Realtek 板载（`layout-id 18`） |
| 读卡器 | Realtek RTS522A（`10ec:522a`） |
| 内屏 | 夏普 LQ133M1JW41，13.3" 1920×1080 |
| SMBIOS | MacBookPro16,2 |
| 系统 | macOS Sonoma 14.8.5 (23J423) |

不适配其他机型的部分（SSDT、核显属性、USB 定制表）请按需自行调整。

## 3. 正常功能

| 功能 | 状态 | 说明 |
|------|------|------|
| Wi-Fi | ✅ | ForbiddenItlwm 0.7.0-beta.4 (Sonoma)。实测 5 GHz 80 MHz，585～780 Mbps。AirportItlwm 2.3.0 在 14.4+ 有断流 / 漫游扫描问题，已弃用 |
| 蓝牙 | ✅ | IntelBluetoothFirmware 2.4.0 + IntelBTPatcher 2.4.0 + BlueToolFixup 2.6.8 |
| 有线网卡 | ✅ | IntelMausi 1.0.7。驱动加载正常，睡眠时确认较慢（见已知问题） |
| USB | ✅ | 本机 XHCI 只暴露 8 个端口（HS01–05、SS01–03），低于 15 口上限，无需端口映射。仓库内含 USBToolBox 1.1.1 + UTBMap（对本机不起作用，其他机型可替换） |
| SD 读卡器 | ✅ | RealtekCardReader 0.9.7 + RealtekCardReaderFriend 1.0.4 |
| 内屏点亮 | ✅ | 真实面板 EDID 注入，见第 5 节 |
| 内屏亮度 | ✅ | 滑块可调，带背光平滑。Fn 组合键由 BrightnessKeys 1.0.3 处理，未单独验证 |
| 睡眠 / 唤醒 | ✅ | S3 合盖与空闲睡眠实测正常（不写休眠镜像，见使用说明第 5 条） |
| HDMI 输出 | ✅ | 开机即亮（去 LSPCON 属性 + 只强制外接口在线） |
| Type-C 视频输出 | ⚠️ | **默认关闭**。开启方法见已知问题 |
| 声卡（扬声器 / 耳机 / 麦克风） | ✅ | AppleALC 1.9.5，`layout-id 18` |
| 电池状态 | ✅ | SMCBatteryManager 1.3.7 + ECEnabler 1.0.4。读数偶有抖动，见已知问题 |
| GPU 加速（Metal） | ✅ | UHD 620 原生 |
| H.264 / HEVC 硬解 | ✅ | 核显媒体引擎 |
| 摄像头 | ✅ | 内置 Chicony HD 摄像头 |
| 键盘 | ✅ | VoodooPS2Controller 2.3.7 |
| 触摸板 | ✅ | VoodooRMI 1.4.3 + VoodooSMBus 3.0（Synaptics RMI over SMBus，SSDT-GPI0 提供 GPIO 中断） |
| "关于本机" 显示真实 CPU | ✅ | RestrictEvents 1.1.3 + `ProcessorType 0x0601` + `revcpu=1 revpatch=cpuname`。显示 `Intel(R) Core(TM) i7-10510U CPU @ 1.80GHz` |
| iMessage / FaceTime | ❓ | 未验证。三码请自行生成 |

## 4. 已知问题

| 问题 | 现状 / 处理 |
|------|------------|
| Type-C 视频输出默认关闭 | 开启方法：`framebuffer-con0-alldata` 中把 con1 的 index 从 `0xFF` 改为 `1`（类型 DP、busId `0x05`），DP→HDMI 实测可点亮 1440p。但**开机后第一次插 Type-C 会让内屏花屏一次**：固件（GOP）训练好的内屏链路会被第一次 Type-C 链路训练冲乱；做过一次睡眠 / 熄屏唤醒后，内屏链路已由 macOS 重新训练，再插不再花。处理：开机后先合盖 / 熄屏一次再插 Type-C；已花屏则拔插一次 Type-C 或熄屏唤醒即可恢复。改 HDMI 类型、去 PowerWell2、限像素时钟均无效，确认无配置级根治 |
| RTC 中断注册失败 | `RTC0: registerInterrupt(0) error 0xe00002be`。只影响定时唤醒 / 闹钟类功能，普通睡眠唤醒正常 |
| 电池信息偶尔不准 | 两次开机读到的循环次数 / 满充容量可能不同，电量偶有跳变。DSDT 没有 `_BIX`，`_BIF` 依赖 EC 填缓冲区解析，属 EC 读取时序问题。不影响使用 |
| 有线网卡睡眠确认慢 | IntelMausi 进入睡眠时确认约 5 秒，不插网线也如此。只拖慢睡眠，不影响结果 |
| 显卡驱动日志刷屏 | `igfxonln` 轮询使 `AppleIntelCFLGraphicsFramebuffer` 每秒打印数十行 `get_gstate` / `HPDLineState`，功能无害 |
| 启动项多一个 "NO NAME" | 本机 OpenCore 放在一个 Windows 不认的隐藏分区（类型 GUID `142F5F5D-…`），OpenCore 以卷标 "NO NAME" 显示。`ScanPolicy=0x80503` 已隐藏 U 盘自身的同类项；隐藏该项需改 ScanPolicy 并在 `Misc → Entries` 自定义 Windows 项（需 OpenShell 取设备路径） |
| 内屏唤醒后约 2 秒黑屏 | 面板上电握手的固件行为，无配置可解 |
| 内屏花屏（历史） | 旧的 `AAPL00,override-no-connect` 伪 EDID 方式亮度不可调；去掉链路速率修复后夏普面板会触发除零 kernel panic。本版用真实 EDID + 保留修复解决，见第 5 节 |

## 5. 核显与内屏（UHD 620）修正点

| 作用 | 配置 |
|------|------|
| eDP 链路速率 | `enable-dpcd-max-link-rate-fix=1` + `dpcd-max-link-rate=0x0A`（HBR）。**必须保留**：去掉后夏普 LQ133M1JW41 面板会在驱动 `SetupDPTimings` 触发除零 kernel panic（WhateverGreen 手册有记载，本机实测） |
| 真实 EDID 注入 | `AAPL00,override-has-edid`：本机真实面板 EDID（`SHP b810` / LQ133M1JW41），只把 hblank 160 改 156 以匹配固件训练的时序。这样驱动保留固件已训练好的链路（不拆链路），同时把内屏当"正常连接的面板"走亮度路径。伪造东芝 TOS508F EDID 的旧方式会导致内屏黑或亮度死 |
| 帧缓冲 | `AAPL,ig-platform-id=0x3EA50009`；`framebuffer-patch-enable=1` + `framebuffer-con0-enable=1` + `framebuffer-con0-alldata`（con0 内屏 LVDS bus 0，con1 关闭，con2 HDMI bus 2）；`framebuffer-stolenmem=0x01300000`、`framebuffer-fbmem=0x00900000`、`framebuffer-unifiedmem=0x80000000` |
| 背光 | `-igfxblt -igfxbls` + `enable-backlight-registers-alternative-fix=1` + `enable-backlight-smoother=1`（间隔 7 / 步数 35 / 阈值 300） |
| HDMI 开机即亮 | 去掉 LSPCON 相关属性后 HDMI 口不再做 AUX 探测（之前探测超时被判离线）；`igfxonln=1` + `igfxonlnfbs=0xFFFFFFFFFFFFFF02` 只强制外接 HDMI 接口在线，内屏不受影响 |
| HDMI 分频 | `enable-hdmi-dividers-fix=1` |
| 其它 | `device-id=0x9BC8`（原生）、`disable-external-gpu=1`、`model=Intel UHD Graphics 620`、`hda-gfx=onboard-1` |

## 6. ACPI

| 表 / 补丁 | 作用 |
|----------|------|
| SSDT-PLUG | CPU 电源管理（XCPM） |
| SSDT-SBUS-MCHC | SMBus |
| SSDT-PNLF + 补丁 `PNLF→XNLF` | 内屏背光（WhateverGreen） |
| SSDT-RTC0 | RTC 设备 |
| SSDT-EC-USBX-LAPTOP | 嵌入式控制器与 USB 供电 |
| SSDT-GPI0 | 触摸板 GPIO 中断（VoodooRMI） |
| SSDT-GPRW + 补丁 `GPRW→XPRW` | 睡眠 / 唤醒稳定性 |
| SSDT-XOSI + 补丁 `_OSI→XOSI` | `_OSI` 重命名后的替代实现：Darwin 调用真正的 `_OSI`，其它系统一律答"否"。**必须成对使用**——只开重命名不加表，DSDT 里 `\_SB.PAGD` 的 `_STA` 每次开机报 4 次 `AE_NOT_FOUND`；关掉重命名则固件把系统识别成 Windows 2015+，给所有 PCIe 根口和 USB 控制器挂上 INT33A1 依赖，macOS 卡在苹果 logo |
| 补丁 `_OSID→XSID` | 配套 |

## 7. 使用说明

1. 挂载 EFI 分区（macOS 下 `diskutil mount diskXsY`，或 Windows 下用磁盘工具分配盘符），把本仓库的 `EFI` 目录复制进去。机器自带的 Windows 引导目录（`EFI/Microsoft`、`EFI/Boot`）保留不动。
2. BIOS：关闭 **Secure Boot**。
3. **三码替换（必做一次）**。发布版 `PlatformInfo → Generic` 的 `SystemSerialNumber`、`MLB`、`SystemUUID` 留空，`ROM` 为全零占位。用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 选择 `MacBookPro16,2` 生成后填入。`ProcessorType` 保持 `1537`（0x0601，4 核），这是"关于本机"显示真实 CPU 的前提。
4. **首次启动 Reset NVRAM**：启动选单按空格显示辅助项，选 ResetNvramEntry，再重启。
5. **电源设置（进系统后执行一次）**：
   ```bash
   sudo pmset -a hibernatemode 0 standby 0 autopoweroff 0
   ```
   关闭写盘休眠与待机，S3 睡眠仍正常。Reset NVRAM 后会恢复默认，需重跑。休眠时间按需，例如接电 2 小时后睡眠：`sudo pmset -c sleep 120`。
6. **SIP**：`csr-active-config=0x0A03`，`SecureBootModel=Disabled`，与本 EFI 配套。
7. **Type-C**：开机后先合盖 / 熄屏一次再插（见已知问题）。
8. 验证 XOSI：`log show --last boot --predicate 'process == "kernel"' | grep -c AE_NOT_FOUND` 应为 `0`。
9. CPU 名称由 RestrictEvents 实现，无需额外操作；想自定义可加 `revcpuname=<名称>`（≤ 20 字符）。

## 8. 启动参数

```
keepsyms=1 debug=0x100 alcverbs=1 alcdelay=1000 -igfxblt -igfxbls igfxonln=1 igfxonlnfbs=0xFFFFFFFFFFFFFF02 revcpu=1 revpatch=cpuname
```

| 参数 | 作用 |
|------|------|
| `keepsyms=1 debug=0x100` | panic 时在屏幕上显示文字 |
| `alcverbs=1 alcdelay=1000` | AppleALC 启动注入 |
| `-igfxblt -igfxbls` | 内屏背光（WhateverGreen） |
| `igfxonln=1 igfxonlnfbs=0xFFFFFFFFFFFFFF02` | 只强制外接 HDMI 接口在线 |
| `revcpu=1 revpatch=cpuname` | "关于本机"显示真实 CPU |

## 9. 关联项目

| 组件 | 版本 | 来源 |
|------|------|------|
| OpenCore | 1.0.8 RELEASE | [acidanthera/OpenCorePkg](https://github.com/acidanthera/OpenCorePkg) |
| Lilu | 1.7.1 | [acidanthera/Lilu](https://github.com/acidanthera/Lilu) |
| VirtualSMC（含 Battery / Processor / SuperIO / LightSensor 插件） | 1.3.7 | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) |
| WhateverGreen | 1.7.0 | [acidanthera/WhateverGreen](https://github.com/acidanthera/WhateverGreen) |
| AppleALC | 1.9.5 | [acidanthera/AppleALC](https://github.com/acidanthera/AppleALC) |
| CpuTscSync | 1.1.0 | [lvs1974/CpuTscSync](https://github.com/lvs1974/CpuTscSync) |
| HibernationFixup | 1.5.4 | [lvs1974/HibernationFixup](https://github.com/lvs1974/HibernationFixup) |
| CtlnaAHCIPort | 341.0.2 | [ctlna/CtlnaAHCIPort](https://github.com/ctlna/CtlnaAHCIPort) |
| VoodooPS2Controller | 2.3.7 | [acidanthera/VoodooPS2](https://github.com/acidanthera/VoodooPS2) |
| VoodooRMI（含 VoodooInput 1.1.7 / RMISMBus 1.0） | 1.4.3 | [1Revenger1/VoodooRMI](https://github.com/1Revenger1/VoodooRMI) |
| VoodooSMBus | 3.0 | [leo-labs/VoodooSMBus](https://github.com/leo-labs/VoodooSMBus) |
| USBToolBox / UTBMap | 1.1.1 / 1.1 | [USBToolBox/kext](https://github.com/USBToolBox/kext) |
| NVMeFix | 1.1.1 | [acidanthera/NVMeFix](https://github.com/acidanthera/NVMeFix) |
| BrightnessKeys | 1.0.3 | [acidanthera/BrightnessKeys](https://github.com/acidanthera/BrightnessKeys) |
| IntelBluetoothFirmware / IntelBTPatcher | 2.4.0 | [zxystd/IntelBluetoothFirmware](https://github.com/zxystd/IntelBluetoothFirmware) |
| BlueToolFixup | 2.6.8 | [acidanthera/BlueToolFixup](https://github.com/acidanthera/BlueToolFixup) |
| ECEnabler | 1.0.4 | [1Revenger1/ECEnabler](https://github.com/1Revenger1/ECEnabler) |
| NoTouchID | 1.0.3 | [racermaster/NoTouchID](https://github.com/racermaster/NoTouchID) |
| IntelMausi | 1.0.7 | [acidanthera/IntelMausi](https://github.com/acidanthera/IntelMausi) |
| RealtekCardReader / RealtekCardReaderFriend | 0.9.7 / 1.0.4 | [cholonam/RealtekCardReader](https://github.com/cholonam/RealtekCardReader) |
| RestrictEvents | 1.1.3 | [acidanthera/RestrictEvents](https://github.com/acidanthera/RestrictEvents) |
| ForbiddenItlwm | 0.7.0-beta.4 (Sonoma) | [retropineaple/ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm) |
| HfsPlus | — | OpenCore 包内 |
| GenSMBIOS | — | [corpnewt/GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) |

参考项目：[xiananliu/g83-11gen-hackintosh-tahoe-efi](https://github.com/xiananliu/g83-11gen-hackintosh-tahoe-efi)（同机壳 11 代，GoldenGate 图标与 ACPI 来源）；MizhiDR/Dynabook-G83FP-Hackintosh（配置起源）。

本仓库许可见 [LICENSE](LICENSE)（BSD-3-Clause）；仓库内 OpenCore / kext / 驱动等二进制组件版权与许可仍归各自上游。

## 10. 版本与更新

| 版本 | 日期 | 说明 |
|------|------|------|
| v1.0.0 | 2026-12-27 | 首个发布版。OpenCore 1.0.8；SSDT-XOSI 补齐（消除开机 AE_NOT_FOUND）；真实 CPU 名称显示；Wi-Fi 换用 ForbiddenItlwm |

## 免责声明

使用前请备份自己的 EFI。三码生成后请勿公开或与他人共用。因使用本仓库造成的任何数据损失，作者不承担责任。
