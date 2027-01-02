# 这一路遇到的问题与解决

Legion Y7000 IRX9（i7-13650HX / RTX 4060 Laptop / RTL8852BE）从零到 macOS Tahoe 26.7.5 的完整踩坑记录。无 U 盘、无网线，单盘双系统。

## 1. 安装与进桌面
- 无 U 盘方案：C 盘缩出空间，建 2GB FAT32 恢复分区放 Sequoia BaseSystem，OpenCore 入 ESP，Windows 引导保留不动。
- 首次设置向导卡“选择国家或地区”：离线版 config 也卡同一页。最终在恢复环境用脚本建管理员账户并写 `.AppleSetupDone` 标记跳过 Setup Assistant 进桌面。
- Wi-Fi 是唯一联网路径，安装阶段 Wi-Fi 驱动栈（AirPort_RTW89 + IOSkywalkFamily + IO80211FamilyLegacy + AMFIPass）必须一直开着。

## 2. CPU 多核（最久的一个坑）
现象：只能单核（cpus=1），加核就卡。
试过且失败：cpus=2、CpuTopologyRebuild 单独/加 ctrsmt、关超线程、简单 SSDT-PLUG、无 PLUG、SMCProcessor+SMCSuperIO（崩溃重启）。
解决：DSDT 派生的 SSDT-PLUG-ALT + SSDT-RTCAWAC 是地基；在其上只加官方 **CpuTscSync 1.1.2**，cpus=1/2/4/12 逐级都能进；再放开小核（BIOS Active Atom Cores = Enabled）+ 拓扑重建 + 去核数限制，逻辑核 14、物理核 6。

## 3. 独显加速（RTX 4060）
- 核显路线：WhateverXe staging 版两次蓝屏卡 logo，未断言不可能。
- 独显路线成功：BIOS 切 **Discrete Graphics** + 超线程 Enabled + SMBIOS iMacPro1,1（Sequoia 时），NullMoth/1401 装驱动后 Metal 可见。
- 回滚：OpenCore 菜单里 1401 的 Remove NVIDIA driver，或 BIOS 改回 Dynamic + 恢复旧 config。

## 4. 基础设施逐项
- 声音（Sequoia）：AppleALC layout 100。
- 电池：SMCBatteryManager。
- 触控板：I2C 型，VoodooI2C 全套 + SSDT-GPI0，双指滚动正常；PS2Trackpad 无效。
- 蓝牙：能打开，但查找不到耳机，Sequoia 与 Tahoe 都一样，未解决（BlueToolFixup Tahoe 版待测）。

## 5. 升级 Tahoe 26.7.5
- 前置：1401 点 Prepare Tahoe，它把 SMBIOS 改成 **MacPro7,1** 并加 `-nvoff` 临时关显卡驱动——这是故意的，不是搞坏。
- 禁止符号卡了很久，逐个试过：`-no_compat_check`、禁用 USB 映射、换全套新序列号、SecureBootModel 改 J160（被叫停，没测）。最后确认机型已是 MacPro7,1，问题在安装包/OTA 残留，重下后装成。
- 必备参数：RestrictEvents + `revpatch=sbvmm`、SecureBootModel = Disabled、`-amfipassbeta`、`-lilubetaall`、Kernel Block `AppleSkywalkAVB` 与 `AppleEthernetRL`（MinKernel 25.0.0）。
- **大坑**：装完后 `-nvoff` 还留在 config 里，每次开机显卡都被关、要去 1401 重开。装完必须把 `-nvoff` 删掉。
- Tahoe 声音失效：AppleHDA 被移除，AppleALC 单独没用，需 SimpleHDA（alcid=100，排在 AppleALC 之后）。

## 6. OpenCore 菜单
目标：开机自动出现 Windows / macOS 二选一、经典图标、短等待、无日志刷屏。
- 关日志：boot-args 去掉 `-v`。
- 只留两个：HideAuxiliary = True 还不够，ScanPolicy 不能是 0（扫全部会让隐藏失效），要限制为 APFS+NTFS+NVMe；1401 的两个工具设 Auxiliary。
- 图标：经典 Apple logo + 蓝色四格 Windows logo 放 Resources/Image 主题目录。

## 7. 后续进展（2026-12-30 至 2027-01-02）
- 蓝牙已能搜到耳机，声音可外放、蓝牙耳机选对输出后可播放；声音输出列表里的 NVIDIA/HDMI 是显卡音频口，没接外接显示器不用管。
- 中文输入法：设置 → 键盘 → 文本输入 → 编辑 → + → 简体中文拼音，Control+空格切换。
- 右侧数字小键盘仍不可用：Num Lock 灯不亮、按键有系统提示音、鼠标键已确认关闭，属 VoodooPS2 在拯救者上的已知映射问题，待改键映射。

## 8. 还没解决
- 亮度无法自由调节（MacPro 机型限制）
- 摄像头/麦克风（USB 映射在升级时被关，重新打开待测）
- 右侧数字小键盘无效果
- 睡眠、丝滑程度（144Hz 已满，剩驱动差距）

## 经验
- 一次查全再动手：日志、成功案例、官方文档、公告都看过，总结完再给一版，不要挤牙膏。
- 只在进度最深的版本上针对问题改，一次一改，不碰已搞好的部分。
- 每版交付前核对内容与哈希，说清成功长什么样、失败怎么退回。
- 序列号不是万能药：禁止符号先查机型支持与安装包，别先改序列号。
