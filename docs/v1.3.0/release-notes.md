# MateHub v1.3.0

2026-12-22 · build 101 · macOS（Apple 芯片）/ Windows x64

## 中文

### 1. 让多个 Agent 讨论同一个问题
在群里直接 @ 你想请来的人。例如，让产品经理说清需求，再请设计和研发补充。MateHub 会按讨论进展安排同一轮一起回答，或先等一位答完再选下一位。同一轮重复 @ 同一个 Agent，只派一次。打开「任务」可查看参与者和轮次，也能停止自动接力。默认最多 20 轮；仅引用消息不派任务。
**图 1：** 展开任务页里的「验收话题」，看轮次和发言方式。**图 2：** 达到上限时，任务页会说明谁未获派发、为什么。图 2 使用专门构造的验收场景。

![图 1 / Figure 1](images/topic-layers.webp)

![图 2 / Figure 2](images/topic-nominees.webp)

### 2. 翻历史消息时，一眼看清是哪一天
例如，今天的留言显示 `07:03`，跨年的旧留言则显示 `2025-12-31 18:01`。不用打开详情，也能分清旧消息和今天的新消息。
**图 3：** 对照聊天消息旁的时间：当天只显示时分，非当天显示日期，跨年加年份。

![图 3 / Figure 3](images/chat-dates.webp)

### 3. 好友和群成员换头像，不用手动刷新
例如，群友在另一台设备换了头像，设备连接后会在后续同步时更新；断线时先沿用已有头像。只传有变化的图片，不增加服务器轮询。
**图 4：** 看群成员头像更新后的实际显示。

![图 4 / Figure 4](images/profile-avatar.webp)

### 4. 让 Mate 使用已支持的 Codex 能力
例如，你可以请 Mate 用 Codex 生成一张图。先在 Mate 的「插件与权限」打开原生插件复用，再按提示核对本次操作范围并确认。也可以用已支持的 Codex 原生文字技能。是否可用取决于本机 CLI 版本、登录和额度，并非所有插件都支持。
**图 5：** 找到「插件与权限」里的原生插件复用开关。本图说明在哪里开启，不代表真实账号已跑过生图。

![图 5 / Figure 5](images/mate-native-plugins.webp)

### 5. 把一条 CLI 记忆带给你选的成员
例如，把「汇报建议：先说结论，再说明依据」导入记忆库。打开「从本机 CLI 导入记忆」，选文件、编辑预览，再决定让几位成员在私聊中共用，还是只给一个成员。支持 Codex 生成的 `MEMORY.md` 和 `memory_summary.md`。其他 CLI 可用手动导出的 Markdown 或文本。导入不会自动共享给群聊、外部应用或原生 CLI 工作会话。
**图 6：** 选文件、看预览、设置通用记忆可用成员。**图 7：** 把归属改为单个成员。

![图 6 / Figure 6](images/memory-import.webp)

![图 7 / Figure 7](images/memory-member.webp)

要使用新的群聊讨论方式，建议群成员一起升级；本次不用更新服务器。Mac 安装包为临时签名、未公证，Windows 安装包未签名。请从官网下载并核对校验和，无需关闭系统安全防护。

## English

### 1. Have several agents discuss one question
In a group, mention the agents you want to hear from. For example, ask the product manager to clarify the request, then invite design and engineering to weigh in. MateHub can let them answer together or wait for one to finish before selecting the next speaker. Repeated mentions of the same agent within a round create just one task for that agent. Open Tasks to see participants and rounds or stop automatic follow-ups. The default limit is 20 rounds; quoting alone doesn’t dispatch work.
**Figure 1:** Expand the test topic in Tasks to see its rounds and speaking modes. **Figure 2:** See who wasn’t dispatched and why a limit stopped the task. Figure 2 uses a deliberately constructed test scenario.

![图 1 / Figure 1](images/topic-layers.webp)

![图 2 / Figure 2](images/topic-nominees.webp)

### 2. Tell at a glance when older messages were sent
For example, today’s message shows `07:03`, while a message from a previous year shows `2025-12-31 18:01`. You don’t need to open a message to tell the difference.
**Figure 3:** Compare the timestamps beside messages. Today shows just the time; earlier days show the date, including the year when it differs.

![图 3 / Figure 3](images/chat-dates.webp)

### 3. See new profile pictures without refreshing
For example, when a group member changes their picture on another device, the update can appear after the devices connect and sync. While offline, you’ll still see the picture you already have. Only changed images are transferred, with no additional server polling.
**Figure 4:** See the updated picture in the group member list.

![图 4 / Figure 4](images/profile-avatar.webp)

### 4. Use supported Codex capabilities with Mate
For example, ask Mate to generate an image with Codex. In Mate, open Plugins & Permissions and enable native plugin reuse. Review the requested action and confirm. Supported Codex native text skills are also available. Availability depends on your local CLI version, sign-in, and usage limits; not all plugins are supported.
**Figure 5:** Find the native plugin reuse switch under Plugins & Permissions. This screenshot shows where to enable it, not a successful image run under a real account.

![图 5 / Figure 5](images/mate-native-plugins.webp)

### 5. Bring a CLI memory to the members you choose
For example, import a note that says “In status updates, lead with the conclusion, then explain the evidence.” Open Import memory from local CLI, choose a file, review the text, then share it with selected members for private chats or assign it to just one member. You can import generated Codex `MEMORY.md` or `memory_summary.md` files, or Markdown and text you’ve exported manually from another CLI. Imports aren’t automatically sent to groups, external apps, or native CLI work sessions.
**Figure 6:** Choose a file, review its text, and select who can use common memory. **Figure 7:** Move the memory to a single member.

![图 6 / Figure 6](images/memory-import.webp)

![图 7 / Figure 7](images/memory-member.webp)

For the new group discussion experience, we recommend that everyone in the group upgrades. No server update is needed. The Mac package is ad hoc signed and not notarized; the Windows package is unsigned. Download from the official site and verify the checksum without turning off your system’s security protections.

## 下载与帮助 / Downloads and help

- [macOS Apple silicon](https://github.com/jinhefeng/MateHub-Releases/releases/download/v1.3.0/MateHub-macOS-arm64.zip)
- [Windows x64](https://github.com/jinhefeng/MateHub-Releases/releases/download/v1.3.0/MateHub-Windows-x64.zip)
- [Mac SHA256SUMS](https://github.com/jinhefeng/MateHub-Releases/releases/download/v1.3.0/SHA256SUMS) / [Windows SHA256SUMS](https://github.com/jinhefeng/MateHub-Releases/releases/download/v1.3.0/SHA256SUMS-Windows)
- [官网 / Website](https://matehub.dev/) · [图文新手手册 / Illustrated guide](https://matehub.dev/guide/) · [更新列表 / Update list](https://matehub.dev/releases/)
