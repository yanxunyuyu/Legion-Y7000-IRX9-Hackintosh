# 安装教程（照着做版）

适用机型：联想拯救者 Legion Y7000 IRX9（83JJ），i7-13650HX + RTX 4060 Laptop。
其他机型不要直接套用。

## 先说清风险
- 这是主力机双系统方案，改分区、改引导都有风险，**先备份重要文件**。
- Windows 设备加密（BitLocker）先关掉并等解密完成，否则改分区可能锁盘。
- 本教程是无 U 盘方案：靠恢复镜像 + Wi-Fi 联网安装。没有网线也能装，但必须有能连的 Wi-Fi（校园网要认证的先想好怎么过认证，手机热点最稳）。

## 第 1 步：分区
在 Windows 磁盘管理里从 C 盘压缩出约 80GB 空间，分成两块：
- 2GB，FAT32，卷标 MACRECOVERY（放恢复镜像）
- 其余约 78GB，先不格式化，安装时在 macOS 里抹成 APFS

不要动 ESP、MSR、Windows 恢复分区和 D 盘。

## 第 2 步：BIOS 设置
重启进 BIOS，按下面设置：
- Graphics：Discrete Graphics（独显直连）
- Secure Boot：Disabled
- Device Guard：Disabled
- VT-d：Disabled
- Hyper-Threading：Enabled
- Active Atom Cores（小核）：Enabled

## 第 3 步：放 EFI
1. 下载 Release 里的 `Legion-Y7000-IRX9-EFI-v1.0-Tahoe.zip` 并解压。
2. 用 GenSMBIOS 为 MacPro7,1 生成你自己的序列号、MLB、UUID、ROM，填进 `EFI/OC/config.plist` 的 PlatformInfo → Generic。**不要用别人的序列号，包里已清空，必须自己生成。**
3. 把整个 EFI 文件夹复制到 ESP 分区根目录（和 Microsoft 文件夹并列，不要覆盖它）。
4. 把 Sequoia 恢复镜像放进 MACRECOVERY 分区。

## 第 4 步：安装 macOS
1. 重启，在 OpenCore 菜单选恢复镜像启动。
2. 进恢复环境后连 Wi-Fi，用磁盘工具把 78GB 分区抹成 APFS，装 Sequoia。
3. 安装过程会重启几次，每次都在 OpenCore 菜单选 macOS 安装盘/系统盘，耐心等进度条走完，不要一两分钟就判定卡死。
4. 首次设置向导如果卡在「选择国家或地区」，是已知问题，需要跳过 Setup Assistant 建管理员账户（见 TROUBLESHOOTING.md）。

## 第 5 步：装显卡驱动
1. 进桌面后装 1401（NullMoth NVIDIA 驱动），打开显卡驱动开关，重启。
2. 关于本机里能看到 RTX 4060、动画流畅，就是加速成功。
3. 内屏刷新率在设置 → 显示器里拉到最高 144Hz。

## 第 6 步：升级 Tahoe（可选）
1. 先备份整个 EFI 文件夹。
2. 用 1401 的「Prepare this Mac for Tahoe」准备（它会把机型换成 MacPro7,1 并临时加 `-nvoff` 关显卡，这是正常的）。
3. 系统设置里升级到 Tahoe，重启后在 OpenCore 选 macOS。
4. **升级完成后必须把 config 里的 `-nvoff` 删掉**，否则每次开机显卡驱动都被关，要手动重开。
5. 不要随便点后续的系统更新，先确认驱动兼容再升。

## 常见问题
- **开机只有 Windows 没有 macOS**：检查 ESP 里 EFI/OC 是否完整，BIOS 启动顺序把 OpenCore 放前面。
- **显卡没加速、动画卡**：检查 config 里有没有残留 `-nvoff`，删掉后重启；再确认 1401 驱动开关是开的。
- **蓝牙搜不到耳机**：耳机进配对模式再搜；声音没输出先看设置 → 声音 → 输出选对设备（NVIDIA/HDMI 是外接显示器音频口，没接显示器不用管）。
- **没有中文输入法**：设置 → 键盘 → 文本输入 → 编辑 → + → 简体中文拼音，Control+空格切换。
- **右侧数字小键盘没反应**：已知问题（VoodooPS2 映射），暂时无解，待改键映射。
- **亮度调不了**：MacPro7,1 是台式机型，系统按台式机处理，亮度滑杆不可用，属已知限制。
- **Google 打不开**：国内网络本来就打不开，不是 Wi-Fi 坏了，试百度/B站确认联网。

## 已知待修
摄像头/麦克风、亮度调节、睡眠、数字小键盘。

踩坑全记录见 [TROUBLESHOOTING.md](TROUBLESHOOTING.md)。
