# NUC13 — Intel NUC13VYKi5（i5-1340P）黑苹果 EFI

Intel NUC 13 Pro（NUC13ANBi5 / NUC13VYKi5，13 代 Raptor Lake-P，i5-1340P）的黑苹果 OpenCore 引导配置与原始 ACPI 表备份。

- 目标系统：macOS Tahoe（26.x）
- 引导程序：OpenCore 1.0.8
- 机型 SMBIOS：`iMac20,2`
- 状态：显卡、有线网、音频、睡眠、USB 已可用；无线/蓝牙走 Intel 原生方案

## 一、硬件配置

| 部件 | 型号 | 备注 |
| --- | --- | --- |
| 主机 | Intel NUC13VYKi5（NUC13ANBi5，Arena Canyon） | BIOS ANRPL357.0038.2025.0416.1002 |
| CPU | Intel Core i5-1340P | 12 核 16 线程，最高 4.36GHz，Raptor Lake-P |
| 核显 | Intel Iris Xe Graphics | `PciRoot(0x0)/Pci(0x2,0x0)`，DeviceID `8086-A7A0` |
| 内存 | 16GB DDR4-3200（Micron 2×8GB） | 双通道 |
| 硬盘 | YSSDM-512GN2000 NVMe 512GB | `PciRoot(0x0)/Pci(0x6,0x0)/Pci(0x0,0x0)` |
| 有线网 | Intel Ethernet Controller I226-V | `8086-125C`，2.5G |
| 无线 | Intel Wi-Fi 6E AX211 | `8086-51F1` |
| 蓝牙 | Intel AX211 蓝牙（USB `8087-0033`） | 走 USB 端口 |
| 声卡 | Realtek ALC256 | Codec `10EC-0256`，控制器 `8086-51CA`（Intel SST 总线） |

## 二、BIOS 设置

- Above 4G Decoding：**Enabled**
- Re-Size BAR Support：**Disabled**
- Secure Boot：**Disabled**（或设置为 Other OS）
- CSM / Legacy Boot：**Disabled**（纯 UEFI）
- VT-d：可开启，但需保持 `DisableIoMapper` 为 true；不折腾直通则建议直接关闭
- CFG Lock：建议用 `ControlMsrE2` 解锁，或保持 `AppleCpuPmCfgLock` / `AppleXcpmCfgLock` 为 true
- DVMT Pre-Allocated：**64MB 或以上**（不够大时靠 `-igfxdvmt` 兜底）
- 快速启动 / Fast Boot：**Disabled**

## 三、引导参数（boot-args）

```
-v keepsyms=1 debug=0x100 amfi=0x80 ipc_control_port_options=0 -igfxdvmt igfxonln=1 -allow3d -disablegfxfirmware alcid=5
```

- `-v keepsyms=1 debug=0x100`：啰嗦模式 + 崩溃符号，装完可去掉
- `amfi=0x80`：配合 AMFIAnchor 系列 kext 放开签名校验
- `ipc_control_port_options=0`：修复部分 Tahoe 下的 IPC 端口问题
- `-igfxdvmt`：核显显存不足时由 WhateverXe 动态分配
- `igfxonln=1`：强制核显在线，避免开机黑屏
- `-allow3d -disablegfxfirmware`：核显 3D 加速相关
- `alcid=5`：ALC256 的音频布局 ID，无声/爆音可依次尝试 5 / 11 / 21 / 66

## 四、ACPI 补丁

| 文件 | 作用 |
| --- | --- |
| `SSDT-AWAC.aml` | 屏蔽 AWAC，强制使用 RTC 时钟 |
| `SSDT-EC-USBX-DESKTOP.aml` | 伪造 EC + USB 供电属性（桌面机型） |
| `SSDT-PLUG-ALT.aml` | 注入 `plugin-type=1`，启用 XCPM 原生电源管理 |

## 五、驱动（Kexts）

| Kext | 作用 |
| --- | --- |
| `Lilu.kext` | 各补丁 kext 的依赖框架 |
| `VirtualSMC.kext` + `SMCProcessor.kext` + `SMCSuperIO.kext` | 模拟 SMC，提供温度/风扇/传感器 |
| `WhateverXe.kext` | Intel Xe 核显（Alder/Raptor Lake）显示补丁，本机核显输出的核心 |
| `AMFIAnchor.kext` / `AMFIAnchorInjector.kext` | Tahoe 下 AMFI 签名绕过（配 `amfi=0x80`） |
| `AppleALC.kext` + `SimpleHDA.kext` | 音频（ALC256 + Intel SST 控制器支持） |
| `AppleMCEReporterDisabler.kext` | 屏蔽 MCE 报告，避免部分机型 panic |
| `RestrictEvents.kext` | 屏蔽无关的 CPU 型号/内存告警 |
| `AppleIGC.kext` | Intel I225/I226 2.5G 有线网 |
| `USBInjectAll.kext` + `XHCI-unsupported.kext` | USB 端口注入（未做定制端口映射时使用） |
| `AirportItlwm_Tahoe.kext` | Intel AX211 无线（Tahoe 版本，走原生 Wi-Fi 菜单） |
| `BlueToolFixup.kext` + `IntelBluetoothFirmware.kext` + `IntelBTPatcher.kext` | Intel 蓝牙三件套 |

## 六、驱动与工具（UEFI Drivers）

`apfs_aligned.efi`、`HfsPlus.efi`、`OpenRuntime.efi`、`OpenCanopy.efi`（图形引导菜单，PickerMode=External）、`ResetNvramEntry.efi`、`OpenShell.efi`（内置 Shell 工具）

## 七、安装步骤

1. 准备一个 16GB 以上 U 盘，用 macOS 或 Windows 下的镜像工具写入 macOS Tahoe 安装镜像，分区方案 GPT + APFS。
2. 把本仓库的 `EFI` 文件夹整体放到 U 盘 EFI 分区的根目录（即 `EFI/BOOT/BOOTx64.efi` + `EFI/OC/...`）。
3. 进 BIOS 按第二节设置，关闭 Secure Boot，保存重启。
4. 开机按 F 键（NUC 一般为 F10/F2 进 BIOS、F10 出引导菜单）选择 U 盘上的 `EFI` 引导项，进 OpenCore 菜单后选 macOS 安装盘。
5. 首次进系统前建议保留 `-v`，看清卡住的位置；装完系统后可把 `-v keepsyms=1 debug=0x100` 去掉。
6. 系统盘也要复制一份 EFI（挂载内置硬盘 EFI 分区，把 `EFI` 放进去），并在 BIOS 里把 `EFI/BOOT/BOOTX64.efi` 设为第一启动项。
7. 装好后重新生成自己的 SMBIOS 三码（机型 `iMac20,2`），**不要直接使用本仓库里的序列号**。

## 八、已知问题与排查

- 开机黑屏 / 花屏：确认 DVMT ≥ 64MB，保留 `-igfxdvmt`；HDMI 输出异常时优先试核显的 `igfxonln=1`。
- 睡眠唤醒异常：确认 `SSDT-AWAC`、`SSDT-PLUG-ALT` 已加载；`HibernationFixup` 类方案按需追加。
- 无声：改 `alcid`（5 / 11 / 21 / 66 依次试），ALC256 常见可用值为 5 或 66。
- 无线开关灰色：确认加载的是 `AirportItlwm_Tahoe.kext`（Tahoe 专用版本），并检查 `IO80211` 相关冲突 kext 未同时加载。
- 蓝牙不可用：确认 USB 端口已注入（AX211 蓝牙挂在 USB 上），`IntelBluetoothFirmware` + `IntelBTPatcher` + `BlueToolFixup` 三者顺序不能乱。
- 有线网不通：`AppleIGC` 需要 2.5G 的 I226-V，若识别不到可在 DeviceProperties 里补 `PciRoot(0x0)/Pci(0x1D,0x0)/Pci(0x0,0x0)` 的 `device-id`。

## 九、文件说明

- `EFI/`：可直接使用的 OpenCore 引导目录（BOOT + OC）
- `EFI.zip`：上面 `EFI/` 的打包版，方便直接下载解压
- `configModel`：EFI 的配置模型（用于对照修改）
- `ACPI-origin/`：本机原始 ACPI 表备份（`ACPI/*.aml`）与硬件报告 `sysInfo.txt`，供自行制作 SSDT 补丁时参考

## 免责声明

黑苹果属于非官方支持的折腾方案，配置基于本机实测，仅供同型号参考；刷写前请备份原机数据与 BIOS 设置。
