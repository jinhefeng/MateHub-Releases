# MateHub v1.6.0

2026-12-25 · 文案确认日期 / Copy approval date · build 127 · 仅限 macOS（Apple 芯片）/ macOS only (Apple silicon)
Mac 临时签名、未公证 / Mac is ad hoc signed, not notarized. Windows 维持此前正式版本 1.4.0 / Windows remains on the previously published 1.4.0.

[下载 Mac / Download Mac](https://github.com/jinhefeng/MateHub-Releases/releases/download/v1.6.0/MateHub-macOS-arm64.zip) · [SHA-256](https://github.com/jinhefeng/MateHub-Releases/releases/download/v1.6.0/SHA256SUMS) · [官网 / Website](https://matehub.dev/) · [新手手册 / Guide](https://matehub.dev/guide/) · [版本列表 / Releases](https://matehub.dev/releases/)

## 中文

本版重点是让跨设备协作不再依赖双方同时在线，并让记忆、文件、技能、模型和外部应用的操作更清楚。

### 1. 对方不在线，也能发送好友和群邀请

通过准确用户编号申请好友，或向支持新版邀请的已知设备发送请求。对方下次登录时可以在收件箱处理，同一账号的其他已验证设备也能接受好友邀请。群主可以给离线同事发送群邀请；对方接受后显示等待群主确认，只有合法群主设备确认后才真正入群。可以拒绝、撤回及查看过期状态。好友邀请待处理有效期 180 天，群邀请有效期 30 天。旧客户端仍可使用原有在线邀请流程。

**图 1：** 好友与群邀请收件箱、接受及等待群主确认。

![图 1 / Figure 1](images/01-invitations.png)

### 2. 聊天简短，完整回复仍可查看

讨论时可围绕当前话题继续提问、引用和分工，引用保留原文入口。聊天中先读关键结论，再打开全文附件；自动转文档的长度阈值可设置，默认 600 字。明确要求生成文档时仍可生成工作稿。经授权的私聊可信图片优先显示图片预览，不会仅因文字阈值被转成文档。

例如请 Agent 评审一份上线方案，先看结论，必要时再读完整评审文档。

**图 2：** 简短答复、全文附件和图片预览。

![图 2 / Figure 2](images/02-chat-documents.png)

### 3. 记忆和待办：看清依据、范围与保存状态

群记忆将个人引用、主持人整理、高级重置分开。更正摘要时可以核对当前有权查看的原话。待办区分「尚未查看」与「已查看，暂无待办」，部分授权不再误显示为零。个人与成员记忆的设置、录入、历史和统计口径更清晰，未保存的修改不会悄悄生效。

例如群记忆记错了验收日期，打开更正面板对照时间、发言人与原文，再修改，不必重新调用模型。

**图 3：** 摘要与原文对照、待办查看范围。

![图 3 / Figure 3](images/03-memory-evidence.png)

### 4. 文件、评论和评审更容易操作

新建文件后直接进入正文工作稿，并显示未合入状态。文件操作按阅读、分享、整理及删除申请分组；复制、移动、上传新版本明确原件与目标。评论与指派可以核对原评论、文件版本及相关讨论，待合入清单先展示变更摘要，再按需查看差异。不能比较正文的文件明确提示，不会误显示为一致。

例如将三条群消息整理成验收方案工作稿，邀请相关成员评审，最后由有权限的人确认合入，不自动覆盖正式文件。

**图 4：** 文件工作稿、评论和待合入摘要。

![图 4 / Figure 4](images/04-file-review.png)

### 5. 模型连接、提示词与用量更透明

模型连接先填写必要信息，再按需展开能力、高级设置与使用该连接的成员。安装、登录、模型列表和成功聊天的状态分开显示；断开前可查看受影响的未完成请求。提示词预览显示变量替换后的可读示例，不会调用模型；切换、保存、恢复默认时集中核对草稿。

例如某个 CLI 装好了但还没登录，可以直接看相关字段的提示；断开模型连接会说明影响，并保留历史聊天。

**图 5：** 模型连接状态、使用成员及提示词预览。

![图 5 / Figure 5](images/05-model-prompts.png)

### 6. 安装、试用和分配技能、MCP 更清楚

技能库区分内置、已安装、自建和 CLI 导入来源。安装时可以只放入插件库，或明确选择成员后启用。试用对象、输入和结果分开，成员技能状态区分未选、依赖限制和不适用。MCP 服务的工具范围和参数、确认方式更清晰；扫描 CLI 前先选来源范围，再选需要导入的技能或配置。

例如安装一个表格整理技能，先只存入插件库试用，再分配给自己的 Mate。安装不等于自动授予工具权限，也不会擅自发送数据。

**图 6：** 技能来源、安装选择及 MCP 调用确认。

![图 6 / Figure 6](images/06-skills-mcp.png)

### 7. Mate 本机工作会话更直观

将长期项目授权、当前项目和会话、本次工作请求分成三个层次。选择会话并不自动执行，实际工作仍需要明确发起并确认；群内工作需要主人授权，结果发布前可核对目标群和受众。私人路径及会话不向群公开，受信任的本地图片结果可在 Mate 私聊中直接预览。

例如选择 Mate 已授权的本机项目和会话，让它完成一次工作；要把结果发到评审群时，先确认群名称与正文。

**图 7：** CLI 项目、工作会话和本次任务；结果发布确认。

![图 7 / Figure 7](images/07-cli-work.png)

### 8. 外部应用授权与调用记录更易理解

应用管理分清默认调用对象、可参与的 Agent、网页来源规则及额外插件授权。调用详情首屏先展示是否成功、最终回复与任务状态，再展开技术信息。密钥仍必需，网页来源设置不会自动向其他设备开放服务。

例如一个内部工具调用 Mate 失败时，可以在该条记录直接找到原因及关联任务，不用猜测执行状态。

**图 8：** 应用授权范围及调用详情。

![图 8 / Figure 8](images/08-app-access.png)

### 9. 统一从官网检查更新

新版客户端从 MateHub 官方网站检查各平台最新正式版本，不再依赖 GitHub 匿名更新接口。启动时检查一次，每天本地时间 12 点检查一次，也可手动检查。点击更新说明打开官网版本页；对同一个版本选择稍后提醒后，24 小时内不重复提示。

**图 9：** 更新提示、官网版本号及平台下载入口。

![图 9 / Figure 9](images/09-update.png)

### 升级提醒

- 1.6.0 客户端依赖 Server 1.6.0。官方 Server 已升级且版本、指纹和健康检查通过；正式发布前仍需真实生产兼容验收。
- 升级前完全退出旧客户端并保留工作区备份；正常升级不主动清空历史记录。
- 完整 Office/PDF/OCR 文件理解引擎和整体插件化架构重构是后续计划，不属于本次已实现能力。
- 本次仅发布 Mac，Windows 保留 1.4.0；新 Windows 版完成原生验收后再发布。

## English

This update makes cross-device collaboration less dependent on both people being online, and makes memory, file collaboration, skills, models and application access easier to understand and manage.

### 1. Offline friend and group invitations

Send a friend request using an exact user code or a known compatible device. Recipients can handle pending requests in their inbox when they sign in; another verified device on the same account can accept a friend invitation. Group owners can invite offline members. Accepting a group invitation remains pending until the authorized owner's device confirms membership. Friend requests expire after 180 days and group invitations after 30 days; older clients retain their online invitation flow.

**Figure 1:** Invitation inbox, acceptance and waiting-for-owner status.

![图 1 / Figure 1](images/01-invitations.png)

### 2. Concise chat with full replies available

Continue the selected discussion, refer back to source messages and open full replies separately. Configure the automatic document threshold (600 characters by default); explicit document requests still create drafts. Authorized, trusted private image attachments retain image previews. For example, read an Agent's key review findings in chat and open the full document when needed.

**Figure 2:** Concise answer, full text attachment and image preview.

![图 2 / Figure 2](images/02-chat-documents.png)

### 3. Memory and tasks with visible evidence and scope

Group memory distinguishes personal references, host consolidation and advanced resets. Correct a summary alongside the accessible source message. Pending tasks distinguish unchecked groups from groups checked with no items. Member memory settings, notes, history and token usage have clearer scopes and saved states. For example, fix a mistaken review date from its original message without calling the model again.

**Figure 3:** Summary correction, source message and task visibility scope.

![图 3 / Figure 3](images/03-memory-evidence.png)

### 4. Clearer file collaboration, comments and review

New files open directly in a working draft, with an unmerged status. File actions are grouped; copy, move and version upload identify the source and target. Comments and delegated replies show the relevant version and original comment. The review queue starts with a change summary, with complete differences available on demand. Unsupported comparisons are explicitly marked. Turn three messages into a review draft and merge only after authorized review.

**Figure 4:** Working draft, comments and review summary.

![图 4 / Figure 4](images/04-file-review.png)

### 5. Transparent model connections, prompts and usage

Configure connection requirements first; review capabilities, advanced settings and members using the connection as needed. Installation, sign-in, retrieved models and successful chat checks show separate statuses. Review affected tasks before disconnecting. Prompt previews display readable substituted examples without model calls, with clearer handling of unsaved changes and resets.

**Figure 5:** Connection status, usage and prompt preview.

![图 5 / Figure 5](images/05-model-prompts.png)

### 6. Clearer skill and MCP installation, trials and assignment

Identify built-in, installed, created and CLI-imported skills. Install into the library alone or enable for explicitly selected members. Trials distinguish the selected member, input and output. Member skill states show selection, dependencies and applicability. MCP settings clarify service tools, call parameters and approval; choose a local source scope before scanning and importing. Installation never automatically grants tool permissions or sends data.

**Figure 6:** Skill sources, installation choices and MCP call approval.

![图 6 / Figure 6](images/06-skills-mcp.png)

### 7. See which local workspace and session Mate will use

Separate long-term project access, the current project and session, and the specific work request. Session selection never executes work. Group work requires separate owner authorization, and results are reviewed against the intended audience before posting. Private paths and sessions stay private; trusted native images can be previewed in Mate's private chat.

**Figure 7:** CLI project, session and work request, plus group result confirmation.

![图 7 / Figure 7](images/07-cli-work.png)

### 8. Easier application access management and call records

Distinguish the default call target, collaborating Agents, permitted web origins and extra plugin grants. Call details show the outcome, final reply and task state before technical information. An application still needs its own key; web origin configuration does not expose the service to other devices.

**Figure 8:** Application permissions and call details.

![图 8 / Figure 8](images/08-app-access.png)

### 9. Updates through the official website

Desktop clients use the official MateHub website for platform-specific release information instead of anonymous GitHub update requests. Check at startup, local noon each day and manually. Open the official release page from the prompt; snoozing the same version lasts 24 hours.

**Figure 9:** The update prompt and official platform downloads.

![图 9 / Figure 9](images/09-update.png)

### Upgrade notes

- Desktop 1.6.0 requires Server 1.6.0. The official server upgrade, version, package fingerprint and health have been checked; production client compatibility remains a release gate.
- Quit the previous app and keep a workspace backup before upgrading. Normal upgrades retain existing local records.
- Full Office/PDF/OCR content understanding and the overall plugin architecture refactor are future plans, not included in this release.
- This release is Mac-only. Windows remains on 1.4.0 until a new Windows version passes native validation.
