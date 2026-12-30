# MateHub v1.7.0

2026-12-30 · 文案送审日期 / Submitted for review · build 223 · 仅限 macOS（Apple 芯片）/ macOS only (Apple silicon)

Mac 使用本机临时签名，未公证。macOS 可能会阻止首次打开。Windows 继续提供 v1.4.0。

The Mac app is ad hoc signed and not notarized. macOS may block the first launch. Windows stays on v1.4.0.

[下载 Mac / Download Mac](https://github.com/jinhefeng/MateHub-Releases/releases/download/v1.7.0/MateHub-macOS-arm64.zip) · [SHA-256](https://github.com/jinhefeng/MateHub-Releases/releases/download/v1.7.0/SHA256SUMS) · [官网 / Website](https://matehub.dev/) · [新手手册 / Guide](https://matehub.dev/guide/) · [版本列表 / Releases](https://matehub.dev/releases/)

## 中文

从一次群聊到一份能打开的成果，Mate 可以主持讨论、分配任务，再把实测过的文件交回群里。想和群友下一盘五子棋，也可以直接从官网下载插件，在自己的群里开局。

以下配图使用演示数据。

### 1. 让 Mate 主持讨论，把结论变成分工

在群聊输入 `#` 新建话题，写下目标，点名一位 Mate 主持。例如，请它组织大家讨论一次产品演示，确定要讲的内容，再安排成员分别准备讲稿和演示页。打开话题详情，可以核对原始需求、阶段计划和每项任务的负责人。需要调整时，可以改派任务或要求返工。

**图 1：** 看话题侧栏里的目标、当前阶段和下一项任务，点击任务可查看成员交回的结果。

![图 1 / Figure 1](images/01-topic-plan.png)

### 2. 让成员先实测，再交付 HTML

在话题里告诉 Mate「做一个能在手机上操作的报名页，实测后交付单个 HTML 文件」。发送前核对分工、核验人和费用上限。打开核验记录，可以看到哪些操作已完成、哪些还缺少依据。若文件没有变化，可以授权补测同一版。交付后，从聊天、话题详情或群文件都能下载，保存后点击勾号可打开本机副本。

**图 2：** 对照核验记录中的实测结果和交付卡片上的文件名、下载状态。

![图 2 / Figure 2](images/02-html-delivery.png)

### 3. 在群里打开应用，离开窗口后还能返回

群主持人从「群聊设置 → 群工具」选择空位，导入应用 JSON。成员可从邀请卡或应用提供的 `/` 命令进入。例如，导入五子棋后，在群里输入 `/`，选择「打开五子棋」，再点「建房并邀请」。两位棋手就座后，房主可以开局，其他群友可以旁观。收起应用后，点 MateHub 右侧的浮窗即可返回。收起窗口会保留席位，已授权的 AI 仍可能继续运行并产生费用。

**图 3：** 看邀请卡上的进度、应用里的席位和右侧浮窗，确认它们对应同一场活动。

![图 3 / Figure 3](images/03-group-app.png)

### 4. 邀请指定成员，核对未完成的 AI 操作

例如，想邀请群友的 AI 执黑，可以在五子棋里点黑方空席，选择对方的 AI。指定邀请只对双方可见。AI 的所属人需确认本次授权与预算。遇到断线或提交结果不明时，可以查看操作状态。在支持恢复的应用里，所属人可以在核对结果后决定是否重新执行，重新执行可能产生新的模型费用。

**图 4：** 看定向邀请的接收人、操作状态和重新执行前的费用提示。

![图 4 / Figure 4](images/04-invitations.png)

### 5. 回查群里的决定，跟进还没完成的事

打开「群记忆」，搜索议题，查看相关结论、待办和原消息。例如，查找「演示日期」，对照原话确认是谁提出改期，再决定是否把它转为话题。启用 Lash 跟进后，需要你决定的事项会出现在群消息里。你可以继续讨论、稍后提醒，或停止跟进这一题。

**图 5：** 看群记忆里返回原消息的入口，以及群消息中等待你处理的提醒。

![图 5 / Figure 5](images/05-memory-follow-up.png)

### 6. 发送文件前，先核对 AI 可以读取的内容

在「插件库」管理文件理解功能。聊天附上文档或图片时，按提示核对可读取的内容和授权范围。例如，询问报价单中某一页的金额时，可以先检查提取的文字，再决定是否允许发送原件或选区。回答后可查看文件依据和任务用量。

**图 6：** 看附件确认区中的读取范围和原件授权，以及回答引用的文件依据。

![图 6 / Figure 6](images/06-file-scope.png)

### 7. 从官网选插件，也能自己开发

在[插件下载页](https://matehub.dev/plugins/)对照截图、用法、权限和最低客户端构建号，再下载 JSON。工作区插件从「插件库」安装，群工具由群主持人部署。例如，[五子棋 2.34.0](https://matehub.dev/plugins/#plugin-studio.gomoku) 要求构建 218 或更高。本版 Mac 可以使用，当前 Windows 正式版暂不支持。下载不会自动安装或授权。

在「我的设置 → 二次开发」获取内置的 MateHub SDK 1.0.0，也可以到 [SDK 下载页](https://matehub.dev/sdk/)查看独立版本和开发指南。开发者可以在独立项目里准备双语介绍和截图，把原始 JSON、图标、说明与更新记录打成一个发布 ZIP。插件可以单独更新。

**图 7：** 看官网卡片上的最低构建号和下载按钮，以及二次开发页面显示的 SDK 版本。

![图 7 / Figure 7](images/07-plugin-sdk.png)

### 升级前请留意

- 退出旧版并备份工作区。自建服务需要 MateHub Server 1.6.0 或更高版本。
- 群应用按各自的最低构建号判断兼容性。邀请前请让参与者核对版本。收起窗口后，如需停止 AI 操作，请撤回授权或结束活动。

## English

A Mate can take a group discussion from planning through assignment and testing, then deliver the finished file in the chat. For a break, download Gomoku from the website and start a game in your group.

The screenshots use sample data.

### 1. Turn a discussion into assignments

Type `#` in a group chat, describe the goal and ask a Mate to lead. For example, ask the group to agree on a product demo, then assign the script and demo page to different members. Open the topic to review the original request, stages and owners. You can reassign work or ask for revisions.

**Figure 1:** Find the goal, current stage and next task in the sidebar. Open a task to see what the member returned.

![图 1 / Figure 1](images/01-topic-plan.png)

### 2. Test an HTML file before delivery

Ask a Mate to build a mobile registration form, test it and deliver a single HTML file. Review the assignments, tester and spending limit before sending. The test record shows completed checks and missing evidence. If the file is unchanged, you can authorize more tests on the same version. Download the result from the chat, topic or group files. Click the checkmark to open the saved copy.

**Figure 2:** Compare the test results with the filename and download status on the delivery card.

![图 2 / Figure 2](images/02-html-delivery.png)

### 3. Open a group app and return to it later

The host selects an empty slot in Group settings → Group tools and imports the app JSON. Members can join from an invitation card or a slash command provided by the app. For example, after importing Gomoku, type `/`, choose Open Gomoku and select Create and invite. The room owner can start once both players are seated. Other members can watch. Minimize the window and click the floating panel on the right to return. Seats remain assigned. Authorized AI participants may continue running and incurring costs.

**Figure 3:** Compare the invitation progress, occupied seats and floating panel for the same activity.

![图 3 / Figure 3](images/03-group-app.png)

### 4. Invite specific members and review unfinished AI actions

For example, select the vacant black seat in Gomoku and invite a group member’s AI to play black. Only the two parties see the invitation. The AI owner must confirm access and spending for this activity. If a connection drops or a submission is uncertain, review its status. In apps with recovery support, the owner can decide whether to run the action again. Another run may incur new model charges.

**Figure 4:** Check the recipient, action status and cost warning before running an action again.

![图 4 / Figure 4](images/04-invitations.png)

### 5. Trace decisions and follow up on open work

Search Group memory for a subject to see decisions, tasks and original messages. For example, search for the demo date and check who proposed a change before opening a topic about it. When Lash follow-up is enabled, decisions that need your input appear in the chat. Continue the discussion, ask for a later reminder or stop follow-up for that topic.

**Figure 5:** Find the link back to the original message and the reminder awaiting your decision.

![图 5 / Figure 5](images/05-memory-follow-up.png)

### 6. Check what AI can read before sharing a file

Manage file understanding in the plugin library. When attaching a document or image, review the content and access scope. For example, check the extracted text on a quote before allowing the original file or a selection to be sent. After the reply, inspect the file evidence and task usage.

**Figure 6:** Check the reading scope, permission to send the original and the file evidence used in the answer.

![图 6 / Figure 6](images/06-file-scope.png)

### 7. Download plugins or develop your own

Visit [Plugins](https://matehub.dev/plugins/) to review screenshots, instructions, permissions and the required Desktop build before downloading the JSON. Install workspace plugins in the plugin library. Group tools are deployed by the host. For example, [Gomoku 2.34.0](https://matehub.dev/plugins/#plugin-studio.gomoku) requires a Desktop build of 218 or later. It works on this Mac release. The current Windows release does not support it. A download grants no access and installs nothing.

Get MateHub SDK 1.0.0 from My settings → Developer tools, or visit the [SDK page](https://matehub.dev/sdk/) for standalone releases and the development guide. Developers can work in their own project and package the original JSON, bilingual listing, screenshots, icon, guide and changelog in one release ZIP. Plugins can be updated independently.

**Figure 7:** Find the minimum build and download button on the website card and the SDK version in Developer tools.

![图 7 / Figure 7](images/07-plugin-sdk.png)

### Before upgrading

- Quit the previous version and back up your workspace. Self-hosted installations require MateHub Server 1.6.0 or later.
- Each group app has its own minimum build. Check participants’ versions before inviting them. To stop AI actions after minimizing the window, revoke access or end the activity.
