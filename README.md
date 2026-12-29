# Legion Y7000 IRX9 Hackintosh — macOS Tahoe

联想拯救者 Legion Y7000 IRX9（83JJ）黑苹果记录：从 Sequoia 15.8.5 升级到 macOS Tahoe 26.7.5，Windows / macOS 双系统。

## 硬件
- CPU: Intel i7-13650HX（6 大核 + 8 小核）
- GPU: NVIDIA RTX 4060 Laptop（NullMoth / 1401 驱动，Metal 加速）；核显 8086:A78B
- 内存: 24GB
- 硬盘: YMTC 512GB（单盘双系统）
- Wi-Fi/蓝牙: Realtek RTL8852BE（AirPort_RTW89）
- 触控板: I2C（VoodooI2C）

## BIOS
- Discrete Graphics（独显直连）
- Secure Boot / Device Guard / VT-d: Disabled
- Hyper-Threading: Enabled
- Active Atom Cores（小核）: Enabled

## 已解决
- CPU 多核：官方 CpuTscSync 1.1.2，逻辑核 14
- 独显加速：NullMoth，Tahoe 需 MacPro7,1 SMBIOS
- Wi-Fi、电池、触控板双指滚动
- Tahoe 升级：`revpatch=sbvmm` + RestrictEvents，SecureBootModel Disabled；升级时 1401 会加 `-nvoff` 关显卡，装完必须删掉，否则每次开机显卡都被关

## 待修
- 声音（SimpleHDA，alcid=100）、摄像头/麦克风、蓝牙搜不到耳机、亮度调节、睡眠

## 使用说明
`EFI/OC/config.plist` 已脱敏：序列号、MLB、UUID、ROM 全部清空。使用前必须用 GenSMBIOS 为 MacPro7,1 生成自己的一套，**不要用别人的序列号**。

完整 EFI（Kexts/ACPI/Drivers）需从本机 ESP 复制，复制后务必检查不要带入个人序列号与日志。

## 免责声明
仅供学习交流，刷机/改引导有风险，先备份。

## 踩坑记录
见 [TROUBLESHOOTING.md](TROUBLESHOOTING.md)：这一路遇到的问题与解决方法。
