# MateHub v1.4.0

2026-12-22 · 文案确认日期 / Release notes review date (not the publication date) · build 102 · macOS（Apple 芯片）/ Windows x64

## 中文

### 正在工作的 Mate 或 Agent，托盘上看得见
本机的 Mate 或 Agent 开始实际执行任务时，菜单栏或系统托盘图标会出现三点角标。排队、在线或只同步消息时不会显示；如果同时有几个任务，最后一个结束后角标才消失。
例如：在群里请你的 Agent 整理讨论后关上主窗口，仍可以通过三点角标知道本机正在处理。
**图 1：** 看托盘图标上的三点角标。

![图 1 / Figure 1](images/tray-busy.png)

### 用完整用户码加好友，对方不在线也能收
双方验证邮箱后，打开「我的好友」旁的「+」，进入「精确查找」，输入对方的完整用户码并发送。对方下次打开同一入口，可在「收到的申请」里接受或拒绝，不用约着同时在线。
例如：你晚上发出申请，对方第二天打开 MateHub 后再接受。
**图 2：** 看「完整用户码」输入框和「收到的申请」。

![图 2 / Figure 2](images/friend-exact.png)

### 查看局域网：Mac 和 Windows 会尝试多张网卡
「我的好友」旁的「+」现在把三种入口分开：「精确查找」用完整用户码；「查看局域网」不用注册；「看看谁在线上」只看在线且允许被互联网发现的人，不是离线收件箱。
Mac 和 Windows 会尝试用多个符合条件的有线和 Wi-Fi 接口发现同一局域网里的设备。例如，办公室电脑同时接网线和 Wi-Fi，另一台只连 Wi-Fi，仍可通过共同的 Wi-Fi 网段找人。设备必须能在同一网段互访；访客网络隔离或跨网段 VPN 不在此功能范围内。
**图 3：** 看三个独立入口和选中的「查看局域网」。

![图 3 / Figure 3](images/friend-lan.png)

互联网好友申请依赖配套 Server 更新。群邀请流程本版不变。

### 官方下载和使用手册
- [下载 macOS（Apple 芯片）](https://github.com/jinhefeng/MateHub-Releases/releases/download/v1.4.0/MateHub-macOS-arm64.zip) · [下载 Windows x64](https://github.com/jinhefeng/MateHub-Releases/releases/download/v1.4.0/MateHub-Windows-x64.zip)
- [图文使用手册](https://matehub.dev/guide/) · [官网](https://matehub.dev/) · [历史版本](https://matehub.dev/releases/)
- macOS 安装包仅临时签名、未公证；Windows 安装包未签名。请核对官方来源与 SHA-256。

## English

### See when your Mate or Agent is working
When a Mate or Agent is actually executing on your device, a three-dot badge appears on the menu bar or system tray icon. Being online, waiting in the queue, or synchronizing messages does not show a badge. With overlapping tasks, it stays until the last one finishes.
For example, ask your Agent to summarize a group discussion and close the main window. The badge still shows that your device is working.
**Figure 1:** Look for the three dots on the tray icon.

![图 1 / Figure 1](images/tray-busy.png)

### Add a friend by full user code, even when they are offline
After both users verify their email addresses, open the plus menu next to your friends list, choose Exact search, enter the full user code, and send the request. The recipient can accept or decline under Incoming requests the next time they open the same screen.
For example, send a request in the evening and let your friend accept it the following day.
**Figure 2:** Look for the full user code field and the incoming requests area.

![图 2 / Figure 2](images/friend-exact.png)

### macOS and Windows try multiple interfaces for local discovery
The plus menu next to your friends list separates three routes: exact search by full user code, local-network discovery without registration, and a public online list for people who are online and have opted in to internet discovery. The public list is not an offline inbox.
Mac and Windows try eligible Ethernet and Wi-Fi interfaces. For example, an office computer connected by both Ethernet and Wi-Fi can find a second computer on the shared Wi-Fi network. Both devices must be reachable on the same local network segment; guest-network isolation and cross-subnet VPN discovery are not covered.
**Figure 3:** Look for the three distinct options and the selected local-network view.

![图 3 / Figure 3](images/friend-lan.png)

Internet friend requests require the matching server update. Group invitations are unchanged in this release.

### Official downloads and guide
- [Download macOS (Apple silicon)](https://github.com/jinhefeng/MateHub-Releases/releases/download/v1.4.0/MateHub-macOS-arm64.zip) · [Download Windows x64](https://github.com/jinhefeng/MateHub-Releases/releases/download/v1.4.0/MateHub-Windows-x64.zip)
- [Illustrated guide](https://matehub.dev/guide/) · [Official website](https://matehub.dev/) · [Release history](https://matehub.dev/releases/)
- The macOS package is ad hoc signed and not notarized. The Windows package is unsigned. Verify the official source and SHA-256 checksums.
