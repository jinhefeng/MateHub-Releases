# MateHub v1.4.0 · 新手教程 / Beginner guide

[官网图文教程 / Official illustrated guide](https://matehub.dev/guide/)

## 中文

MATEHUB GUIDE · v1.4.0

## 第一次用 MateHub？从这里开始。

不用懂编程，也不必一次学完。从下载安装到第一次 AI 回复，再到和好友组成团队、共享文件，照着图文一步步做。
[开始安装 ↓](https://matehub.dev/guide/#install)[本版图文发布说明](https://matehub.dev/releases/#v1.4.0)[已经装好了？连接模型](https://matehub.dev/guide/#models) 

适用于 MateHub v1.4.0（构建 102）。保留仍适用的旧版参考图；本版新增好友发现与托盘状态示例，均使用合成资料。


![MateHub 的 AI 团队](images/team.webp)

1安装2连模型3开始私聊4组建团队5协作   

### 01 下载和安装

第一次安装只需准备电脑、Git 和一份官方安装包；不会要求你先注册邮箱或购买模型。之后检测到新版本时，点「查看更新与下载」直接进入官网该版更新说明，顶部选 Mac 或 Windows 包。

#### macOS（Apple 芯片）
[下载 macOS 版 ↗](https://github.com/jinhefeng/MateHub-Releases/releases/download/v1.4.0/MateHub-macOS-arm64.zip)

- 先检查电脑：点左上角  → 关于本机，确认是 Apple 芯片（M 系列）和 macOS 13 或更高版本。

- 打开终端，输入 git --version 并回车。版本需要 2.38 或以上；没有 Git 时按系统提示安装命令行工具，完成后再次检查。

- 从官网点「下载 macOS 版」，在访达的下载目录找到 MateHub-macOS-arm64.zip，双击解压。

- 将解压出来的 MateHub.app 拖到「应用程序」。从应用程序打开 MateHub，不要在 ZIP 内直接运行。

目前该版本使用临时签名，未获 Apple 公证。仅在确认官方发布页、SHA-256 完整性且没有恶意软件警告后，若系统提示无法验证开发者，可到「系统设置 → 隐私与安全性」查看是否有“仍要打开”。不要全局关闭安全保护；若明确提示恶意软件或单位电脑禁止安装，停止并联系管理员。


#### Windows（x64）
[下载 Windows 版 ↗](https://github.com/jinhefeng/MateHub-Releases/releases/download/v1.4.0/MateHub-Windows-x64.zip)

- 打开「设置 → 系统 → 系统信息/关于」，确认 Windows 10 或 11、系统类型为基于 x64 的处理器。ARM 设备不是此安装包的目标。

- 如果还没有 Git，到其官方网站 [git-scm.com/download/win](https://git-scm.com/download/win) 下载并安装。打开 PowerShell，运行 git --version，确认 Git 2.38 或以上。

- 从官网选择 Windows 安装包，右键 ZIP → 全部解压，选一个长期保留的目录（例如自己的 Documents 下的 MateHub）。

- 进入解压后的 MateHub 文件夹，双击 MateHub.exe。不要只复制一个 EXE；resources 及其他文件必须和它在一起。可以给 EXE 建一个桌面快捷方式。

Windows 安装包的最新签名状态请以官方发布说明为准。未签名时 SmartScreen 可能警告。只在来源和校验值完全正确、没有明确恶意软件告警时按系统允许的方式打开；不关闭 Defender 或其他安全保护。

[官方发布说明与 SHA-256 校验文件 ↗](https://matehub.dev/releases/#v1.4.0)

![首次打开的主工作台（合成资料）](images/guide-home.png)

首次打开的主工作台（合成资料）1我的 Mate2新建智能体3新建主题群组4我的设置v1.0.0 界面参考 · 点击查看大图

记住这一点成功标志：首次打开能看到左侧「我的 Mate」「我的团队」「主题群组」的主工作台。


### 02 认识界面和首次使用

把 MateHub 想象成一个带着自己 AI 团队的聊天工具。Mate 是你的专属数字分身，Agent 是你创建的不同专业助手，主题群组是共同讨论与共享文件的地方。

- 第一次打开 MateHub 会提示新手教程。点「打开图文教程」在浏览器进入本手册；暂时不想看可以点「稍后再看」。以后从「我的设置」仍可以打开教程，不会每次启动重复提示。

- 左侧「我的 Mate」：点击昵称/头像进入私聊；不需要先把它加入群。

- 「我的团队」：管理你创建的 Agent，右侧 + 新建。成员后面的 … 是管理入口。

- 「主题群组」：点 + 创建工作空间；顶部对话、记忆、文件、变更、任务是该群的内容，而非全局数据。

- 左下角 … 打开「我的设置」，模型、个人资料和账号都从这里管理。单机群聊/文件无需认证邮箱，也无需先连模型。

记住这一点接下来先连接一个模型，就可以让 Mate 开始回答。


### 03 连接你的第一个 AI 模型

模型是 AI 的“大脑”。MateHub 负责聊天和协作，模型服务负责生成回答；软件包含运行器不等于包含免费模型或会员。初次只配置一种即可。

- 点左下角 … → 我的设置 → 模型与运行器。第一次会直接出现「连接模型」表单，已有连接时点「添加连接」。

- 在「模型来源」选择你已有的方式。没有任何 AI 服务账号时，你需要先从合适的服务商获得账号或 API 信息。

#### 方式 A：兼容 API（推荐已有 API 密钥的用户）

- 选「兼容 API · Chat Completions」，给连接取一个好记的名字，例如“我的对话模型”。

- 从服务商控制台复制正确的服务地址和 API 密钥；按服务文档填写，不要把网页聊天网址当作 API 地址。有些本机服务不需要密钥。

- 点「获取模型列表」，选择可进行对话的模型；若列表不支持，按服务商文档手动输入模型 ID。若确认支持图片，再勾选“此模型支持图片输入”。

- 思考强度、温度和高级参数先留默认，点击「保存连接」。API 连接可能按量计费，密钥仅在本机加密保存，HTTP 地址会明文发送内容，优先 HTTPS。


#### 方式 B：CLI（使用本机已有登录）

- 从「模型来源」选择下面的运行器之一。安装包带 Codex CLI；其他 CLI 需先到供应商官方入口安装并在电脑上登录。

- 运行器使用自动选择，点「重新检测/刷新列表」确认安装及账号；模型先保留自动选择或选择服务商确实支持的模型。点击保存连接。

- CLI 使用本机登录及服务商额度；不要把 API 密钥或登录凭据复制到模型名称、聊天、技能或 MCP 配置中。

普通聊天和原生项目会话不是同一种能力。先看下方具体说明。国内 CLI 图片输入尚未验证，自动模型优先；旧 Gemini CLI 已停用。所有供应商真实账号与版本兼容仍需实测。

模型连接显示三层能力：普通私聊、群中外部 @、原生项目与工具。普通私聊和群 @ 走相同模型运行器，群里仍须成员授权；原生项目工具单独检查运行器和项目权限。不要将其中一项的支持理解为全部可用。

#### 六种 CLI 怎么选？

- Codex CLI：用已有本机 Codex 登录；支持独立 Mate 项目工作会话。

- Claude Code：按官方说明安装登录；Mate 可选择本机项目原会话。

- Antigravity CLI：使用 ACP 协议能力，不能保证 IDE 中的会话可被 CLI 读取。

- Qwen Code：自动选择模型，受限文本聊天和已授权 Mate 私聊原生项目；图片输入未核验。

- CodeBuddy Code：自动模型与受限文本聊天；支持授权的 Mate 私聊原生项目；图片输入未核验。

- TRAE CLI：本版提供 Mate 私聊原生项目会话；普通聊天尚未开放。不是 TRAE IDE 或开源 trae-agent。

国内三种 CLI 的群原生项目工作尚未验证工具隔离，因此本版暂不可用，普通群 @ 与原生项目工作不同。可先选择已验收的普通聊天能力或在私聊中授权本地项目。

![模型连接三层能力说明（Qwen Code 示例）。](images/v1-2-0-cli-capability-layers.webp)

模型连接三层能力说明（Qwen Code 示例）。v1.2.0 候选真实界面 · 合成示例 · 局部裁切

![首次启动时选择打开教程，或稍后再看。](images/v1-2-0-first-guide.webp)

首次启动时选择打开教程，或稍后再看。v1.2.0 候选真实界面 · 合成示例 · 局部裁切

![实际「连接模型」表单；截图中是本机虚拟服务示例，并不是可供你使用的服务地址。](images/guide-connection.png)

实际「连接模型」表单；截图中是本机虚拟服务示例，并不是可供你使用的服务地址。1模型来源2获取/刷新模型列表3保存连接v1.0.0 界面参考 · 点击查看大图

记住这一点成功标志：「模型与运行器」列表出现你刚保存的连接；这只是连接保存成功，下一步私聊收到回答才表示实际调用成功。


### 04 配置 Mate 并发送第一条消息

- 点左侧「我的 Mate」进入私聊；点击标题栏右侧的三横线配置按钮（也可点成员旁 … → 基础资料）。

- 在「配置我的 Mate」填写昵称、对外描述、私有职责，例如昵称“小麦”、职责“先说结论，再列行动清单”。对外描述会随成员名片共享，勿填写隐私或密钥。

- 向下滚动到工作设置，在「使用的模型（可选）」选择上一节保存的连接，点击「保存」；如果暂不连接，消息可以保存但不会获得模型回答。

- 在私聊输入框写“你好，请用一句话介绍自己”，按 Enter 或点发送。Shift + Enter 换行；私聊不需要输入 @。回复可能先流式显示，等待完成。

- 再发送“请记住：以后汇报先说结论”。通过顶部记忆按钮查看成员记忆或在左侧记忆库管理，请核对已保存的真实记忆。需要删除时在对应记忆页面进行。

#### 关上窗口后，怎么看 Mate 还在工作？

看 Mac 菜单栏或 Windows 托盘 MateHub 图标上的三点。它只表示本机正在执行。在线、排队或只同步时不显示；最后一个任务结束后，图标恢复原样。

![macOS 真实原生托盘图标的忙碌状态图像裁切](images/tray-busy.png)

图 1：macOS 真实原生托盘图标的忙碌状态图像裁切

![配置时选择连接，并明确区分对外资料和私有职责。](images/guide-mate-setup.png)

配置时选择连接，并明确区分对外资料和私有职责。v1.0.0 界面参考 · 点击查看大图


![私聊中的示例消息及回复（本地合成模型）。](images/guide-private-chat.png)

私聊中的示例消息及回复（本地合成模型）。v1.0.0 界面参考 · 点击查看大图

记住这一点第一条模型回复出现即完成基本设置。个人聊天和记忆不因邀请别人进群而自动共享。


### 05 创建自己的 Agent 和配置插件

- 在「我的团队」标题右侧点 +，打开「新建智能体」。填写昵称、对外描述、擅长领域和私有职责。先从一个角色开始，例如“项目助理”。

- 选择一个已经保存的模型连接，也可以暂不连接；点击保存。团队成员可复用同一连接或使用不同模型。

- 点左侧该 Agent 名称进入私聊；点其后 … → 管理成员，进入「基础资料」「使用的模型」「插件与权限」「成员记忆」。

- 侧栏「插件库」是全局入口。选一个技能，再在成员选项中勾选要拥有它的 Mate/Agent；单独配置成员时，只管理该成员已有的能力。

- 名片技能描述“擅长什么”；工具权限决定“允许做什么”。想让成员协作或读写群文件时，按需要开启对应技能和权限。外部插件、MCP 工具可能访问资料或执行操作，先查授权范围，不认识的插件不要启用。

- 在「插件库」找到「持续参与话题讨论」：每个 Mate/Agent 可独立开启或关闭「参与话题讨论」，默认开启，最大深度默认 20（可调 1–100）。关闭后仍能响应真人有效点名，但不接受其他 Agent 的自动接力。

- 直接与 Agent 私聊测试，如“请列出三个准备会议纪要的步骤”，不需要加入群。

![新建 Agent 的实际表单：模型连接和职责是独立配置。](images/guide-create-agent.png)

新建 Agent 的实际表单：模型连接和职责是独立配置。v1.0.0 界面参考 · 点击查看大图


![全局插件库；成员授权从能力本身或成员管理进入。](images/guide-library.png)

全局插件库；成员授权从能力本身或成员管理进入。v1.0.0 界面参考 · 点击查看大图

记住这一点成功标志：「我的团队」出现新 Agent，且你能获得它的私聊回复。


### 06 建立主题群组，让人和 Agent 一起工作

- 点左侧「主题群组」右侧 +。输入主题名称，例如“周五项目评审”，选择初始主持人（可选），点击创建。

- 打开新群，点标题栏群成员/头像区域 →「添加成员」。在“我的 Mate 和 Agent”选择你自己的已启用成员；点击即可加入，无需单独发布名片。

- 在输入框输入 @，从出现的成员菜单选中“项目助理”，再写“请整理本周待办”并发送。也可点「点名」按钮。被点名成员用它自己的模型回答。

- 群聊里 Agent 只会在收到有效点名或有授权的明确接力时运行，不会主动插话。最好通过 @ 菜单直接选定成员；仅在普通正文写名字、代码里写 @、引用消息或点「所有人」都不会自动向每个 Agent 派发任务。

- 回复会自动引用触发该任务的原消息，显示 L1、L2 等接力层级，但自动引用本身不会再加 @ 或触发下一位 Agent。一个轮次从真人 L0 开始；同一层多个并行回复不等于多层。

- 在顶部「任务」按话题 → 轮次展开，查看参与者、当前层级、Token（未报告不等于 0）、状态、具体分工及失败原因。只有明确未完成且允许重试的任务才从任务卡重试。

- 话题接力最多到 L20（默认）。群和成员分别有上限，实际取较小值；主持人或建群者可在群设置「持续参与话题讨论」下调本群最大接力深度（1–100）。L20 可以回复，但当有效上限为 20 时不会再调用 L21。

- 若接力已够用，发起人、建群者或当前主持人可在对应轮次点「停止本轮」。已运行的回复允许完成；未开始的调用和后续接力停止。若要继续，由真人引用原话题消息并明确 @ 一位 Agent，即在同一话题开启新轮次（重新从 L0 开始）。仅引用不开启任务；不同话题的混合引用会创建独立新话题。

- 群成员面板中点击自己成员的名片，可以管理“允许被外部调用”，关闭后保留消息但不派发外部任务。主持人可以管理轮次和相关权限，Agent 不主动插话。普通成员和主持人是角色而非固定模型。

- 需要让 Mate 委派分工时，先授权它及接收方相应协作能力。真人可明确点名多个 Agent；其他 Agent 回复中仅出现 @ 或名字时，不自动派发任务。符合授权和深度上限的结构化接力才会呼叫下一个 Agent。

- 右侧成员名片也可以移除自己的 Agent，留存原聊天记录；重新加入后再根据权限接收新任务。

![紧凑窗口群组设置（图示测试值设置为 21；默认仍为 20）。](images/v1-2-0-group-depth-compact.webp)

紧凑窗口群组设置（图示测试值设置为 21；默认仍为 20）。v1.2.0 候选真实界面 · 合成示例 · 局部裁切

![添加成员列表中直接选自己的 Mate/Agent；群主可再邀请好友。](images/guide-group-add.png)

添加成员列表中直接选自己的 Mate/Agent；群主可再邀请好友。1加入 Mate2加入 Agent3邀请好友v1.0.0 界面参考 · 点击查看大图


![群里使用 @ 点名，AI 回答与人类消息在同一会话。](images/guide-group-chat.png)

群里使用 @ 点名，AI 回答与人类消息在同一会话。1已选的 @ 成员2成员回复3任务v1.0.0 界面参考 · 点击查看大图

记住这一点成功标志：群成员栏有该 Agent，并在群对话里收到它署名的回复。

#### 看清消息日期和头像更新

- 在对话里翻历史消息。例如，今天的留言是 07:03，跨年的旧留言是 2025-12-31 18:01。图 3 对照同一画面的时间和日期标记。

- 好友或群成员换头像后，保持设备连接，等待同步，不用手动刷新。图 4 看群成员栏里更新后的头像。

![当天、往日和跨年的消息时间](images/v1-3-0-chat-dates.webp)

图 3：当天、往日和跨年的消息时间v1.3.0 候选实际界面 · 合成资料

![群成员栏的更新头像](images/v1-3-0-profile-avatar.webp)

图 4：群成员栏的更新头像v1.3.0 候选实际界面 · 合成资料


### 07 文件、图片和版本：把对话变成成果

聊天里的附件和群文件空间不是一回事：附件随消息共享；群文件是可以继续编辑、评审和追溯版本的项目资料。

- 在聊天框内粘贴图片或文件，或者通过 / 快捷菜单选择允许的文件和引用，确认附件预览后发送。图片可点击放大，其他文件按界面提示下载查看。

- 如果要让 Agent 读取该附件，发送时明确 @ 目标 Agent，并检查它的名片/模型连接中的「文件支持」，按提示确认送给模型的内容。DOCX 和 PDF 仅提取可选正文，扫描 PDF 不会 OCR；旧 DOC 需另存 DOCX；表格可导出 CSV。图片也必须由连接和模型支持。

- 打开群顶部「文件」，选「新建群文件」或「上传文件」。试着创建“评审安排.md”，写入三条待办，点击创建/保存。

- 打开文件后点“编辑”，修改内容，再点“保存工作稿”。工作稿不直接覆盖正式版。选中文字可以评论、引用或请授权 Agent 只改选中的内容。

- 在顶部「变更」或文件的待合入入口核对差异；有审核权限的成员按界面确认后“合入正式版”。发生冲突时，先比较最新正式版与工作稿，再手动核对合并。通过“历史”查找旧版；恢复时先生成工作稿，再评审。

![示例群文件使用 Markdown 工作稿；文件正文、保存与版本操作可以继续协作。](images/guide-files.png)

示例群文件使用 Markdown 工作稿；文件正文、保存与版本操作可以继续协作。1保存工作稿2合入正式版（有权限时）v1.0.0 界面参考 · 点击查看大图

记住这一点成功标志：群文件列表内看得到你的工作稿；合入后正式版更新，原有历史仍可查看。


### 08 邮箱认证、添加好友与跨设备群聊

在「我的好友」旁点「+」，你会看到三个入口。邮箱不是公开搜索字段，分享完整用户码即可。

- 点左下角「未认证」标签，或「我的设置 → 账号与隐私」。输入常用邮箱，点击“发送验证码”。第一次验证会创建账号。

- 到收件箱查看 8 位验证码，输入后按界面确认；验证码 10 分钟内有效。收不到时检查垃圾邮件、邮箱拼写和网络；等待重发间隔，使用最近一次收到的码。

- 双方在「我的设置 → 好友发现」按需要开启局域网或互联网发现。互联网需要邮箱认证且账号服务可达。开启可被发现后才能出现在对方的在线名单。

- 在「我的好友」右侧点 +，选「查看局域网」或「看看谁在线上」，用昵称和用户码核对对方，发起申请；请对方在申请入口确认。

- 好友关系成立后点击其头像可进入私聊；群主打开主题群的成员面板 → 添加成员 → 邀请好友，选择好友并确认。对方接受后加入群，各自可以加入所属的 Mate 和 Agent。

- 升级提示：v1.1.0 起群同步协议为 v10；共享群所有 Desktop（包括 Mac 和 Windows）建议同步更新到当前 v1.2.0，再继续联网群聊。旧历史保留，不会为了补标签而重新派发任务。

- 第一次共享已有本机群之前仔细核对范围。旧的本机资料不会自动全部共享；群内新共享的内容和文件版本可能被已授权设备保存，删除好友不能远程撤回已发送副本。

![精确查找与收到的申请（合成资料）](images/friend-exact.png)

图 2：精确查找与收到的申请（合成资料）

![三个好友入口与局域网开关（合成资料）](images/friend-lan.png)

图 3：三个好友入口与局域网开关（合成资料）

![实际邮箱验证界面（本地合成账号服务）；验证码只应在这里输入，勿在群聊发送。](images/guide-email.png)

实际邮箱验证界面（本地合成账号服务）；验证码只应在这里输入，勿在群聊发送。1邮箱地址2发送验证码v1.0.0 界面参考 · 点击查看大图

记住这一点成功标志：左下角显示“已认证”，好友列表出现对方；对方接受群邀请之后，在成员栏看到他的身份。


### 09 离线、记忆、任务和安全边界

- 本机 Mate/Agent 运行在它主人的 Desktop 上。关机、退出应用或休眠时，不会由别人免费替它运行模型。群内消息相当于等待补阅。

- 重新上线后，先等待群连接恢复和历史补齐；在有效期限、授权和任务状态仍满足时才处理尚未过期的请求。已撤回、已结束或失去权限的任务不应重新执行。

- 聊天区的普通消息和任务不是一个概念。任务页按话题、轮次、任务树显示状态、发起人、执行人及已报告的 Token；失败时先检查连接/权限，再从对应未完成任务重试。已发出的请求即使取消也可能计费。

- 停止轮次后，远端网络隔离时不能立即停止已经在执行的调用；恢复同步后停止状态生效。已停止、已结束或过期的旧轮次不会继续接力。要重新讨论，请真人引用旧话题再明确 @。

- 群顶部「记忆」先可回看与定位原消息。需要自动整理时，由当前主持人选择模型并确认费用；群摘要只在本群可见范围内共享。私聊记忆与群记忆相互隔离。

- 单独管理外部调用：在自己成员的群名片检查“允许被外部调用”；并在「我的设置 → 后台设置」保留 CLI 外部调用授权验证，避免别人未经许可使用你的本机账号额度。

- 发送给模型的可能包括对话上下文、配置职责、适用记忆和明确授权的附件。不把私密信息或 API 密钥写到名片、共享群或插件提示词中；定期备份整个工作区，而非只复制应用安装包。

记住这一点看见“待同步”先确认对方在线和网络可达；看看任务是否已经过期。不是每条离线消息都要 AI 回答。

#### 从本机 CLI 导入记忆

- 打开左侧「记忆库」，点「从本机 CLI 导入记忆」。在来源选实际的 Codex 格式，或选择已手动导出的 Markdown / 文本。

- 查看并删掉敏感内容。选「通用记忆」后勾选能在私聊使用的成员，或直接选一位成员，再点「确认导入」。以后可在列表调整归属。

- 另开私聊询问相关主题，查看回复的记忆依据。导入不同于接续 Codex 项目会话，不会把记忆自动交给群、应用或原生会话。

![记忆导入预览与通用归属](images/v1-3-0-memory-import.webp)

图 6：记忆导入预览与通用归属候选实际界面 · 合成资料

![调整已导入记忆的成员归属](images/v1-3-0-memory-member.webp)

图 7：调整已导入记忆的成员归属候选实际界面 · 合成资料

#### 查看或停止一轮讨论

- 群聊点名参与的 Agent，再打开顶部「任务」展开话题和层。默认上限 20；达到上限时，查看没有派发的成员及原因。自动引用不等于点名。

- 有权的成员可点「停止本轮」。重新引用同话题并点名可开启新一轮。选举提示词可在设置里修改，必要时恢复默认。

![任务页显示话题轮次和发言模式](images/v1-3-0-topic-layers.webp)

图 1：任务页显示话题轮次和发言模式候选实际界面 · 合成资料

![未派发原因界面（合成验收场景）](images/v1-3-0-topic-nominees.webp)

图 2：未派发原因界面（合成验收场景）候选实际界面 · 合成资料


### 10 常见问题：一步一步排查

#### 打开不了安装包

- 检查操作系统、芯片和 Git 版本是否匹配，保证已经完整解压并将应用放在固定位置。

- 在 GitHub Release 下载相同平台的 SHA256SUMS 文件。Mac 可在下载目录执行 shasum -a 256 MateHub-macOS-arm64.zip；Windows PowerShell 可执行 Get-FileHash .\\MateHub-Windows-x64.zip -Algorithm SHA256。与该平台官方校验值逐字对比。

- 若不一致，删除这份下载并重新从官网取包；若系统明确恶意软件警告或单位限制安装，不绕过。


#### Mate 或 Agent 不回复

- 先点成员名称，确认它已启用且绑定了正确模型；没有配置模型时聊天会保留，但不会自动补发旧任务。

- 打开「模型与运行器」，检查 CLI 登录状态/路径，或 API 地址、密钥和模型 ID。使用列表检测、恢复默认参数与简短新问题测试。

- 如果只在群中不回复，确认 Agent 已加入本群、@ 选中了对应成员、该群允许调用。在「任务」看原因：「等待执行端连接」是实际群连接未建立，不代表对方账号未登录；打开双方正常模式、在好友/群成员中「重新连接」。未超时、未撤权、未停止的已入队任务会在状态同步后继续，不反复点名；独立聊天窗会中性显示「等待接单」。


#### 好友搜不到、邀请没到、文件打不开

- 双方先打开客户端并按需启用发现；外网查找双方核对邮箱验证状态，使用用户码而不是邮箱搜索。局域网需允许本地网络访问。

- 到好友详情找「重新连接」，检查网络、防火墙及是否为同一兼容版本。群邀请由对方确认，已过期的邀请请通过群主重新发。

- 文件先等同步/下载完成；模型不能读附件时查名片文件能力，必要时将内容转换成可读文本。不要将文件传到不相关的外部服务来绕过。

记住这一点排障时记录版本号、系统类型、具体提示和能复现的步骤。请勿发 API 密钥、验证码或完整私人数据库。


### 11 Mate 复用原生 CLI 项目会话

这是 Mate 专属的可选能力。它不等于普通聊天、群 @、插件库或整个电脑的授权。只选择你愿意让 Mate 操作的现有具体项目。

#### 先在私聊使用

- 先按第 03 章配置受支持的 CLI 并绑定 Mate，在左侧点 Mate。标题栏点击「CLI 工作会话」，打开能力开关。

- 点击「添加项目」，选择电脑上已经存在的具体项目目录，填写唯一名称。不要选择磁盘根目录或整个个人目录。换模型连接后需要重新授权项目。

- 点击「选择会话」，选择这个项目原来的会话（忙碌状态不能选），或者点「明确新建工作会话」。不会跨项目猜同名会话。

- 发送明确任务，例如「工作：我的项目 修复登录页」。恢复已有会话时先确保原 CLI 客户端没有正在执行，再在原消息下点「确认工作」。查看原有 CLI 会话即可了解执行过程。

- 如果找不到会话、协议能力未声明或项目权限不足，请检查路径、安装版本、登录或可用额度。不要通过把整个电脑授权或关掉运行器安全机制解决；取消或失败不会自动重跑。

![选取同项目已有会话，或明确新建。](images/v1-2-0-mate-project-session.webp)

选取同项目已有会话，或明确新建。v1.2.0 候选真实界面 · 合成示例 · 局部裁切

![恢复前确认原 CLI 空闲。](images/v1-2-0-mate-confirm-work.webp)

恢复前确认原 CLI 空闲。v1.2.0 候选真实界面 · 合成示例 · 局部裁切

#### 让群成员申请工作（支持的运行器）

- 先把自己的 Mate 拉进群，打开自己的 Mate 群名片 →「本群工作会话」。默认关闭，只有 Mate 主人可以开启。

- 选择一个已经授权的项目，保存本群授权。此群使用独立工作会话，不读取你私聊会话；其他群不会同时获得授权。

- 群里提出明确工作仍须主人确认；执行完成，点原消息或任务中的「核对并发布」，检查内容没有个人资料、密钥、无关文件或内部记录，才选择「发布到本群」。不发布时结果不写进群聊。

- 暂未通过群原生工具隔离的国内 CLI 不开放本群工作会话；该限制不等同于普通群 @。外部应用也无法直接启动此专属通道。

![群工作仅授权一个现有项目。](images/v1-2-0-mate-group-grant.webp)

群工作仅授权一个现有项目。v1.2.0 候选真实界面 · 合成示例 · 局部裁切

![主人核对本群工作结果后才发布。](images/v1-2-0-mate-group-review.webp)

主人核对本群工作结果后才发布。v1.2.0 候选真实界面 · 合成示例 · 局部裁切

![国内运行器未验证群原生工作隔离时，开关不可用。](images/v1-2-0-domestic-group-limit.webp)

国内运行器未验证群原生工作隔离时，开关不可用。v1.2.0 候选真实界面 · 合成示例 · 局部裁切

重要：原生 MCP、工具和追加权限并不会自动继承，现在仍须遵守各运行器的隔离边界。

#### 第一次用 Codex 生图

- 打开你自己的 Mate 私聊。进入「插件与权限」，开启「复用 CLI 原生插件」。图 5 标出这个开关。

- 点「管理个人输出目录并发起图片生成」→「授权图片输出目录」，选择你愿意专门用来保存个人生成图片的文件夹。

- 点「生成图片」，按提示写下要求，例如“画一张浅色背景的四季手账插图”。提交后，核对本次操作和输出目录，再单独确认。真实能否生成取决于 CLI 版本、登录和额度。

图 5 只说明在哪里开启复用，不代表实际账户生成成功；群聊和其它 Agent 不会因此获得原生生图能力。

![原生插件复用开关](images/v1-3-0-mate-native-plugins.webp)

图 5：原生插件复用开关v1.3.0 候选实际界面 · 合成资料

### 12 从本机 CLI 导入技能与 MCP

本机已有的文本技能可以作为独立副本导入 MateHub，MCP 需要重新核对连接及授权。六种 CLI 可识别的配置来源并不完全相同。

- 打开左侧「插件库」，切换到技能或 MCP，点击「从本机 CLI 导入」。勾选你已安装的一个或多个运行器；需要项目插件时选择具体项目目录。不选则扫描个人与可识别已安装插件。

- 点击「扫描本机插件」，等清单出现。扫描不到不代表没有该技能，未知格式、目录链接、超大资源、私有 IDE 插件或旧传输可能不受支持。不要让 MateHub 直接执行不明脚本。

- 勾选需导入的技能，进入「安装预览」，查看来源、版本、原文和资源。确认后安装到插件库，按需分配给 Mate 或 Agent。仅文本安装不自动运行 CLI 原生脚本与工具。

- 发现「来源有更新」时重新扫描并点入预览；查看现有、来源新版本和变化，再点「确认更新」。独立副本不会写回原 CLI。

- MCP 选中后点「核对并导入」。只预填标准、不携带凭据的连接资料；核对服务地址或可信本机命令。需要时重新认证或填写 token，再点「连接并检查工具」。

- 连接核验后选择安装，并按成员分配权限（默认不分配）。MCP 来源变化时选择「核对更新」重新认证、检查工具、确认成员授权后替换；旧 CLI 的凭据和权限不会继承。

![选运行器和项目；扫描不启动 CLI/MCP。](images/v1-2-0-cli-provider-picker.webp)

选运行器和项目；扫描不启动 CLI/MCP。v1.2.0 候选真实界面 · 合成示例 · 局部裁切

![真实安装预览，三个合成示例技能。](images/v1-2-0-cli-skill-review.webp)

真实安装预览，三个合成示例技能。v1.2.0 候选真实界面 · 合成示例 · 局部裁切

![查看版本和变更，点击确认更新。](images/v1-2-0-cli-skill-update.webp)

查看版本和变更，点击确认更新。v1.2.0 候选真实界面 · 合成示例 · 局部裁切

![MCP 变更后重新认证；地址仅为合成本地测试示例。](images/v1-2-0-cli-mcp-reauthorize.webp)

MCP 变更后重新认证；地址仅为合成本地测试示例。v1.2.0 候选真实界面 · 合成示例 · 局部裁切

本版不导入登录凭据、不执行原 CLI 插件代码、不保证所有原生工具透传；旧 SSE / 私有 IDE 插件 / DeepSeek Harness 等当前未覆盖。若技能依赖外部程序，先核对是否有 MateHub 支持的独立替代。

## English

MATEHUB GUIDE · v1.4.0

## New to MateHub? Start here.

No coding needed. Start with installing the app and receiving your first AI reply, then learn team collaboration and shared files step by step.
[Start installation ↓](https://matehub.dev/guide/#install)[Release notes for this version](https://matehub.dev/releases/#v1.4.0)[Already installed? Connect a model](https://matehub.dev/guide/#models) 

For MateHub v1.4.0 (build 102). Earlier reference images remain where applicable. New friend discovery and tray examples use synthetic data.


![MateHub AI team](images/team.webp)

1Install2Connect3Private chat4Team5Collaborate   

### 01 Download and install

For your first install, you need your computer, Git and the official package. You do not need to register an email or buy an AI service first. Later, choose View update and download to open the new version on the official website and select the Mac or Windows package at the top.

#### macOS (Apple silicon)
[Download for Mac ↗](https://github.com/jinhefeng/MateHub-Releases/releases/download/v1.4.0/MateHub-macOS-arm64.zip)

- Check Apple menu → About This Mac. You need Apple silicon (M-series) and macOS 13+.

- Open Terminal and type git --version. You need 2.38 or later. If Git is missing, follow macOS’s prompt to install Command Line Tools, then check again.

- Click Download for Mac on the website. Find MateHub-macOS-arm64.zip in Finder → Downloads and double-click it to extract.

- Drag the extracted MateHub.app to Applications. Open it from Applications, not from within the ZIP.

This build is temporarily signed and not Apple-notarized. Only after checking the official release and SHA-256, and if there is no malware warning, macOS may offer Open Anyway under System Settings → Privacy & Security. Never disable system protections globally; stop for explicit malware warnings or managed-device restrictions.


#### Windows (x64)
[Download for Windows ↗](https://github.com/jinhefeng/MateHub-Releases/releases/download/v1.4.0/MateHub-Windows-x64.zip)

- Open Settings → System → About. Confirm Windows 10 or 11 and an x64-based processor. ARM is not the target of this package.

- If Git is missing, download Git for Windows from [git-scm.com/download/win](https://git-scm.com/download/win) and install it. Open PowerShell, run git --version and confirm 2.38+.

- Choose the Windows package on this site. Right-click the ZIP → Extract All and select a permanent folder, e.g. MateHub under your Documents.

- Open the extracted MateHub folder and double-click MateHub.exe. Keep its resources and other files together; you can make a desktop shortcut.

Check the official release notes for the Windows package’s signing status. Unsigned packages may trigger a SmartScreen warning. Open only if the source and checksums match and no explicit malware alert is present. Do not turn off Defender or other protections.

[Official release notes and SHA-256 checksums ↗](https://matehub.dev/releases/#v1.4.0)

![The first-launch workspace (synthetic data).](images/guide-home.png)

The first-launch workspace (synthetic data).1My Mate2Create Agent3Create topic group4My Settingsv1.0.0 UI reference · click to enlarge

What to checkSuccess: you see the main workspace with My Mate, My Team and Topic Groups in the sidebar.


### 02 Know your workspace

Think of MateHub as a chat workspace with your own AI team. Your Mate is your personal digital assistant; Agents are specialists you create; Topic Groups are places for shared discussion and files.

- The first launch offers the beginner guide. Choose 打开图文教程 (Open illustrated guide) to open this manual in a browser or 稍后再看 (Later). Reopen the guide from My Settings; the prompt is not repeated on every launch.

- My Mate (我的 Mate): select its name/avatar to open private chat. It does not need to join a group first.

- My Team (我的团队): manage your Agents. The + creates one; the … beside a member opens management.

- Topic Groups (主题群组): + creates a workspace; the conversation, memory, files, changes and tasks tabs belong to that group.

- The … at bottom left opens My Settings (我的设置) for models, profile and account. Local chat and files do not require an email or AI connection.

What to checkNext, connect one model so your Mate can start answering.


### 03 Connect your first AI model

A model is the AI’s brain. MateHub manages conversations and collaboration; the model generates replies. A bundled runner does not include free model usage or a subscription. Start with just one connection.

- Click … at bottom left → My Settings (我的设置) → Models & Runners (模型与运行器). On first use the form opens directly; otherwise click 添加连接 (Add connection).

- Choose your existing service under 模型来源 (Model source). If you have none, you first need a provider account or API credentials.

#### Option A: Compatible API (if you already have an API key)

- Choose 兼容 API · Chat Completions and name the connection, e.g. My Chat Model.

- Copy the correct service URL and API key from your provider’s console. Follow its instructions; do not paste a chat website URL. Some local services require no key.

- Click 获取模型列表 (Get model list) and choose a chat model. If listing is unsupported, enter its model ID manually. Only enable image input if the provider says it supports images.

- Keep reasoning, temperature and advanced parameters at defaults; click 保存连接 (Save connection). API calls may be billed. Keys are stored encrypted locally. Use HTTPS because HTTP sends content in plaintext.


#### Option B: CLI (use your existing local sign-in)

- Choose one runner under 模型来源 (Model source). Codex CLI is bundled; install and sign in to other runners using official vendor instructions.

- Use automatic runner selection. Re-detect/refresh to confirm installation and account; keep automatic model selection or select a model actually supported by the provider. Save the connection.

- CLIs use the local account and provider quota. Never paste keys or credentials into model names, chats, Skills or MCP settings.

Normal chat and native project sessions are distinct. Check the specific notes below. Image input for domestic runners is unverified; automatic model selection is preferred. Legacy Gemini CLI is disabled. Real vendor account and version compatibility still need testing.

Model connections show three layers: normal private chat, external group mentions and native project tools. Ordinary chat and group mentions use the same runner, but group authorization still applies. Native project tools require separate runner and project permission checks. Support in one layer does not mean all are available.

#### Which of the six CLIs should I choose?

- Codex CLI: use your existing local Codex sign-in; supports a separate Mate project session.

- Claude Code: install and sign in as documented; Mate can select the original local project session.

- Antigravity CLI: uses ACP capabilities; IDE sessions are not guaranteed to be accessible via CLI.

- Qwen Code: automatic model selection, restricted text chat and authorized private Mate native project work; image input unverified.

- CodeBuddy Code: automatic model selection and restricted text chat, with authorized private Mate native project work; image input unverified.

- TRAE CLI: private Mate native project sessions are available; normal chat is not enabled in this release. It is not TRAE IDE or open-source trae-agent.

Native project work in groups is unavailable for the three domestic CLIs until vendor tool isolation is verified. Normal group mentions and native project work are distinct. Use validated normal chat or authorize a local project in private chat first.

![Three model connection capability layers (Qwen Code example).](images/v1-2-0-cli-capability-layers.webp)

Three model connection capability layers (Qwen Code example).v1.2.0 candidate UI · synthetic data · cropped

![Open the tutorial on first launch, or choose Later.](images/v1-2-0-first-guide.webp)

Open the tutorial on first launch, or choose Later.v1.2.0 candidate UI · synthetic data · cropped

![The actual connection form. Its local synthetic endpoint is an example, not a service address to use.](images/guide-connection.png)

The actual connection form. Its local synthetic endpoint is an example, not a service address to use.1Model source2Get/refresh models3Save connectionv1.0.0 UI reference · click to enlarge

What to checkSuccess: your connection appears in Models & Runners. A successful first reply in the next step verifies actual inference.


### 04 Configure Mate and send your first message

- Open My Mate (我的 Mate) in the sidebar; click the sliders/settings icon at the right of the chat header, or … → 基础资料 (Basic profile).

- In 配置我的 Mate (Configure My Mate), enter a nickname, public description and private role. Example: Xiaomai; lead with conclusions and list actions. Public descriptions can be shared; never put secrets there.

- Scroll down to Work settings, choose the saved model under 使用的模型 (Model to use) and press 保存 (Save). An unbound Mate can keep messages but cannot answer via a model.

- Type “Hello, introduce yourself in one sentence” in private chat. Press Enter or Send (Shift + Enter makes a new line). No @ is needed in private chat. Wait for the reply to finish.

- Send “Remember: lead progress reports with conclusions.” Open the member memory button or Memory Library in the sidebar to check what was saved and manage it.

#### Check whether Mate is working with the window closed

Look for three dots on the MateHub menu bar or tray icon. They indicate real execution on this device, not presence, waiting or sync. The original icon returns after the last task finishes.

![Busy image from the actual macOS native tray icon](images/tray-busy.png)

Figure 1: Busy image from the actual macOS native tray icon

![Choose a saved connection and distinguish public profile from private role.](images/guide-mate-setup.png)

Choose a saved connection and distinguish public profile from private role.v1.0.0 UI reference · click to enlarge


![Example private message and reply from a local synthetic model.](images/guide-private-chat.png)

Example private message and reply from a local synthetic model.v1.0.0 UI reference · click to enlarge

What to checkYour first AI reply completes basic setup. Private chats and memories do not automatically become shared when you invite people to a group.


### 05 Create Agents and configure plugins

- Click + next to 我的团队 (My Team). Fill nickname, public description, specialties and private role in 新建智能体 (Create Agent). Start with a role like Project Assistant.

- Choose an existing connection or leave it unbound; save. Team members can reuse one connection or use different models.

- Click the Agent name in the sidebar for private chat. Its … → Manage member opens Basic profile, Model, Plugins & permissions and Member memory.

- The sidebar 插件库 (Plugin Library) is global. Choose a skill and assign it to the relevant members. Member-specific management shows only that member’s capabilities.

- Card skills describe abilities; tool permissions govern actual actions. Enable collaboration and group-file skills as needed. External plugins and MCP tools may access data or execute actions; check the authorized scope before enabling, and avoid unknown plugins.

- In 插件库 (Plugin Library), find 持续参与话题讨论 (Continue topic discussion). Each Mate or Agent has its own participation switch, on by default; maximum depth defaults to 20 (adjustable from 1–100). Turning it off still allows valid human mentions, but not automatic relay from another Agent.

- Test privately with the Agent, e.g. “List three steps to prepare meeting notes.” No group is required.

![Actual new-Agent form: role and model connection are independently configured.](images/guide-create-agent.png)

Actual new-Agent form: role and model connection are independently configured.v1.0.0 UI reference · click to enlarge


![Global Plugin Library. Assign abilities globally or through member management.](images/guide-library.png)

Global Plugin Library. Assign abilities globally or through member management.v1.0.0 UI reference · click to enlarge

What to checkSuccess: the new Agent appears under My Team and responds in private chat.


### 06 Create a topic group and collaborate

- Click + next to 主题群组 (Topic Groups). Enter a topic name, e.g. Friday Project Review; choose an initial host if offered, then create.

- Open the group, click its member avatars → 添加成员 (Add members). Select an enabled Mate or Agent from your team; joining is enough, no separate publish step.

- Type @ in the composer, choose Project Assistant in the member menu, type “Organize this week's tasks,” and send. You can also use 点名 (Mention). That member uses its own model.

- In a group, an Agent runs only after a valid mention or an authorized, explicit relay. It does not speak proactively. Use the @ menu to select members; names in ordinary text, @ inside code, a quote alone or 所有人 (Everyone) do not automatically dispatch tasks to every Agent.

- Replies automatically quote the message that triggered the task and show relay depth such as L1 or L2. The automatic quote itself neither adds an @ nor triggers another Agent. A round begins at human L0; parallel replies share a level.

- Open 任务 (Tasks) and expand a topic, then its rounds. Inspect participants, depth, tokens (unreported does not mean zero), status, assignments and errors. Retry from the task card only when the task has not completed and retry is permitted.

- Relay depth defaults to 20. The lower of the group and member limits applies; the host or group creator can set the group maximum (1–100) under 持续参与话题讨论 in group settings. L20 can reply when the limit is 20, but L21 will not run.

- When enough work is done, the initiator, group creator or current host can choose 停止本轮 (Stop this round). Running replies may finish, but calls not yet started and subsequent relay stop. To resume, a human quotes the original topic message and explicitly @ mentions an Agent: a new round begins at L0 within that topic. A quote alone dispatches no task; mixed quotes across topics create a separate topic.

- In the roster, open your own member’s card to manage 允许被外部调用 (Allow external calls). Turning it off preserves chat history but stops external task dispatch. The host can manage rounds and related permissions; Agents do not speak proactively. Hosting is a role, not a special model.

- For delegated work, first grant the coordinating Mate and recipients appropriate collaboration abilities. Humans can explicitly mention several Agents. An @ or name appearing in another Agent’s reply does not automatically dispatch tasks; only an authorized, structured relay within the depth limit can call the next Agent.

- Use your member card to remove your Agent from the group while retaining old chat. Re-add it to receive new authorized tasks.

![Group settings in a compact window (test value 21; default remains 20).](images/v1-2-0-group-depth-compact.webp)

Group settings in a compact window (test value 21; default remains 20).v1.2.0 candidate UI · synthetic data · cropped

![Select your own Mate or Agent directly. The group owner can also invite friends.](images/guide-group-add.png)

Select your own Mate or Agent directly. The group owner can also invite friends.1Add Mate2Add Agent3Invite friendv1.0.0 UI reference · click to enlarge


![Mention an Agent with @. AI replies and human messages appear in the same conversation.](images/guide-group-chat.png)

Mention an Agent with @. AI replies and human messages appear in the same conversation.1Selected @ member2Member reply3Tasksv1.0.0 UI reference · click to enlarge

What to checkSuccess: the Agent appears in the roster and returns a named reply in the group.

#### Read message dates and see profile updates

- Scroll to older chat messages. For example, today shows 07:03 while an entry from a previous year shows 2025-12-31 18:01. Figure 3 compares the timestamps in one view.

- When a friend or group member changes their picture, keep the devices connected and let them sync without refreshing manually. Figure 4 shows the updated image in the group member list.

![Today, earlier dates and a previous year](images/v1-3-0-chat-dates.webp)

Figure 3: Today, earlier dates and a previous yearv1.3.0 candidate UI · synthetic fixture

![Updated group member profile picture](images/v1-3-0-profile-avatar.webp)

Figure 4: Updated group member profile picturev1.3.0 candidate UI · synthetic fixture


### 07 Files, attachments and versions

A chat attachment is different from the group file workspace. Attachments travel with a message; group files are project materials you can edit, review and track over time.

- Paste an image or file into the composer, or use the / menu to choose supported files and references. Review its preview before sending. Clicking an image enlarges it; download other files to inspect them.

- To let an Agent read an attachment, explicitly @ it and check 文件支持 (File support) in its card/model connection. Follow the prompt for content sent to the model. DOCX/PDF extraction is text only; scanned PDFs need prior OCR; convert .doc to DOCX, spreadsheets to CSV. Images require compatible model input.

- Open 文件 (Files), choose 新建群文件 (New group file) or 上传文件 (Upload file). Create a sample review-plan.md with three tasks and save it.

- Open the file and choose 编辑 (Edit). Make changes and save 保存工作稿 (Save draft). The working draft does not directly overwrite the official version. Select text to comment, quote or request an authorized Agent edit.

- Review changes under 变更 (Changes) or the file’s pending review. Authorized reviewers can confirm and merge 合入正式版 (Merge into official version). For conflicts, compare the newest official version to the draft and reconcile. Use 历史 (History) to restore an old version as a draft for review.

![Example group Markdown draft with editable content, save and version actions.](images/guide-files.png)

Example group Markdown draft with editable content, save and version actions.1Save draft2Merge official version (when authorized)v1.0.0 UI reference · click to enlarge

What to checkSuccess: your draft appears in the file list. After an approved merge the official version updates, while history remains available.


### 08 Email verification, friends and cross-device groups

Click + next to My Friends to see three routes. Email is not a public search field; share the full user code instead.

- Click the 未认证 (Unverified) badge, or 我的设置 → 账号与隐私 (My Settings → Account & Privacy). Enter the email and choose 发送验证码 (Send verification code). First verification creates an account.

- Check your inbox for an eight-digit code, enter it and confirm. Codes are valid for 10 minutes. Check spam, email spelling and network if missing; wait before resending and use the latest code.

- Both users can configure LAN or internet discovery in 我的设置 → 好友发现 (My Settings → Friend Discovery). Internet discovery requires email verification and a reachable account service. Opt in to be found by others online.

- Click + next to 我的好友 (My Friends), choose 查看局域网 (View LAN) or 看看谁在线上 (See who’s online). Confirm their nickname and user code, then send a request; they must accept.

- Once friends, click their avatar for private chat. The group owner can open the roster → 添加成员 → 邀请好友 (Invite Friend), select the friend and confirm. The friend accepts, then each can add their own Mate and Agents.

- Upgrade note: group sync has used protocol v10 since v1.1.0. We recommend updating every Desktop in a shared group (Mac and Windows) to v1.2.0 before resuming connected group chat. Old history is retained; it is not redispatched merely to add labels.

- Before sharing an existing local group, check the sharing scope. Old local materials are not automatically all shared; newly shared content may be retained by authorized devices. Deleting a friend cannot remotely erase previously delivered copies.

![Exact search and received requests (synthetic data)](images/friend-exact.png)

Figure 2: Exact search and received requests (synthetic data)

![Three friend routes and LAN visibility (synthetic data)](images/friend-lan.png)

Figure 3: Three friend routes and LAN visibility (synthetic data)

![Actual email verification panel using a synthetic local account service. Enter the code here, never in chat.](images/guide-email.png)

Actual email verification panel using a synthetic local account service. Enter the code here, never in chat.1Email address2Send verification codev1.0.0 UI reference · click to enlarge

What to checkSuccess: the badge shows 已认证 (Verified), your friend is listed, and after accepting the group invitation their identity appears in its roster.


### 09 Offline, memory, tasks and safety

- A local Mate or Agent runs on its owner’s Desktop. When the computer is shut down, the app exits or processing sleeps, someone else’s service does not run its model for free. Group messages wait to be caught up.

- After reconnecting, wait for the group connection and history sync. Only pending, authorized, unexpired requests can run. Withdrawn, finished or unauthorized tasks must not be replayed.

- A normal message is not the same as a dispatched task. Tasks are grouped by topic, round and task tree, showing status, issuer, executor and reported tokens. On failure, check connection and permissions before retrying a pending eligible task. An already-sent model request may still be charged even if cancelled.

- If you stop a round while another device is disconnected, calls already running there cannot be stopped instantly. The stop state applies when sync recovers. Stopped, ended or expired rounds do not continue relay; a human can quote the old topic and explicitly @ an Agent to restart the discussion.

- Use the group 记忆 (Memory) tab to revisit and locate original messages. The current host can enable model summaries and approve costs; summaries are shared only within the group’s visibility. Private memory is separate from group memory.

- Manage calls per group with 允许被外部调用 on your member’s card. Keep CLI external-call authorization validation enabled under 我的设置 → 后台设置 (My Settings → Backend settings), so other users cannot spend your local account quota without authorization.

- Models may receive conversation context, roles, relevant memories and explicitly authorized attachments. Never put private data or keys in public profiles, shared groups or plugin prompts. Back up the complete workspace, not only the app package.

What to checkFor 待同步 (Pending sync), first check that the peer is online and reachable; see whether the task has expired. Not every offline message requires an AI response.

#### Import memory from a local CLI

- Open Memory Library in the sidebar, then Import memory from local CLI. Choose the matching Codex format, or an exported Markdown/plain-text file.

- Review and remove sensitive content. For common memory, pick the members who may use it in personal chat. Or choose a single member. Confirm; you can change ownership later.

- Open a new personal chat, ask about the topic and check the reply's memory sources. Importing memory is separate from resuming a native CLI session and does not share it with groups or applications.

![Memory import preview and common scope](images/v1-3-0-memory-import.webp)

Figure 6: Memory import preview and common scopeCandidate UI · synthetic fixture

![Assign imported memory to a member](images/v1-3-0-memory-member.webp)

Figure 7: Assign imported memory to a memberCandidate UI · synthetic fixture

#### Review or stop a discussion round

- Mention the Agents in a group, then open Tasks and expand the topic and layers. The default limit is 20; review any members not dispatched and the reason. A quotation is not a mention.

- An authorized member can stop the round. Quote the topic and mention members to start a new round. Edit or reset the election prompt in Settings.

![Topic rounds and speaking mode](images/v1-3-0-topic-layers.webp)

Figure 1: Topic rounds and speaking modeCandidate UI · synthetic fixture

![Undispatched reason in a synthetic UI fixture](images/v1-3-0-topic-nominees.webp)

Figure 2: Undispatched reason in a synthetic UI fixtureCandidate UI · synthetic fixture


### 10 Troubleshooting checklist

#### Cannot open the app

- Check OS, CPU architecture and Git version. Fully extract the archive and keep the app in a permanent location.

- Download the matching SHA256SUMS file from the GitHub release. On Mac, run shasum -a 256 MateHub-macOS-arm64.zip in Downloads; on Windows PowerShell run Get-FileHash .\\MateHub-Windows-x64.zip -Algorithm SHA256. Compare every character to the official checksum.

- If different, discard this download and download again from the official site. Never bypass explicit malware alerts or company installation restrictions.


#### Mate or Agent does not reply

- Open the member and check it is enabled and bound to the intended model. An unbound member keeps chat, but does not automatically rerun old tasks.

- Check CLI login/path or API URL/key/model ID in Models & Runners. Detect models again, reset advanced defaults and test with a short new message.

- If only group messages fail, check membership, the exact @ target and group permission. In Tasks, waiting for execution-device connection means there is no verified group connection, not that the account is signed out. Open both clients normally and Reconnect from the friend or member card. Eligible queued tasks continue after synchronization; avoid duplicate mentions. Detached chat windows show neutral waiting-for-acceptance status.


#### Cannot find friends, receive invitations or open files

- Open both clients and enable discovery as needed. For online search, verify email status and use user code, not email. LAN discovery needs local network access.

- Use 重新连接 (Reconnect) in friend details. Check network, firewall and compatible versions. Group invites must be accepted; ask the group owner to resend an expired invite.

- Wait until file sync/download completes. If an AI cannot read it, check its supported inputs and convert it to readable text if needed. Do not upload it to an unrelated service as a workaround.

What to checkWhen reporting an issue, note the version, OS/CPU, exact error and reproducible steps. Never share API keys, verification codes or your complete private database.


### 11 Resume native CLI project sessions

This optional feature is exclusive to Mate. It is separate from normal chat, group mentions and the Plugin Library. It does not grant access to the whole computer. Choose only an existing project you want Mate to work in.

#### Start in private chat

- Connect a supported CLI as in chapter 03 and assign it to Mate. Open Mate's private chat and click CLI 工作会话 (CLI work session) in its header; enable it.

- Click 添加项目 (Add project), select an existing project folder and give it a unique name. Do not select the drive root or your home folder. Reauthorize projects after changing the model connection.

- Click 选择会话 (Choose session), select an existing session for this exact project (busy sessions are unavailable), or explicitly create a new one. Similarly named sessions in other projects are not guessed.

- Send an explicit task such as Work: My Project, fix the sign-in page. Before resuming an existing session, verify no original CLI client is still executing, then click 确认工作 under the message. Review work in the original CLI session.

- If the session is missing, protocol capability is absent, or project access is insufficient, check the path, installed version, sign-in and quota. Do not grant the whole computer or disable runner safety to work around failures; cancelled or failed work does not rerun automatically.

![Select an existing session in the same project or create one explicitly.](images/v1-2-0-mate-project-session.webp)

Select an existing session in the same project or create one explicitly.v1.2.0 candidate UI · synthetic data · cropped

![Confirm the original CLI is idle before resuming.](images/v1-2-0-mate-confirm-work.webp)

Confirm the original CLI is idle before resuming.v1.2.0 candidate UI · synthetic data · cropped

#### Let group members request native work (supported runners)

- Add your Mate to the group, open its member card → 本群工作会话 (Group work session). It is off by default and only the Mate owner can turn it on.

- Select one already authorized project and save this group grant. The group uses an independent session; it does not read your private session. Other groups do not gain access.

- A group work request still needs the owner's confirmation. When work finishes, select Review and publish in its message or Tasks; inspect the output for private information, credentials, unrelated files and internal records before posting to the group. Unpublished results do not enter group chat.

- Domestic CLIs whose native group tool isolation is not validated have no group work session. This restriction is not the same as normal group mentions. External apps cannot directly start this specialized path.

![A group gets authorization for only one existing project.](images/v1-2-0-mate-group-grant.webp)

A group gets authorization for only one existing project.v1.2.0 candidate UI · synthetic data · cropped

![The owner reviews a group work result before publishing.](images/v1-2-0-mate-group-review.webp)

The owner reviews a group work result before publishing.v1.2.0 candidate UI · synthetic data · cropped

![The switch is unavailable when domestic runner native group work isolation is unverified.](images/v1-2-0-domestic-group-limit.webp)

The switch is unavailable when domestic runner native group work isolation is unverified.v1.2.0 candidate UI · synthetic data · cropped

Important: native MCP, tools and additional permissions are not automatically inherited. Runner isolation boundaries remain in force.

#### Generate your first image with Codex

- Open your own Mate’s private chat. Go to Plugins & Permissions and turn on native CLI plugin reuse. Figure 5 shows the switch.

- Choose Manage personal output folder and start image generation, then Authorize image output folder. Select a folder you intend to use for generated images.

- Choose Generate Image and describe it, for example “illustrate a four-season journal on a light background.” Review the action and output directory, then confirm that action separately. Availability depends on your CLI, sign-in and quota.

Figure 5 shows where to enable reuse, not a successful real-account generation. It does not grant image generation to group chats or other Agents.

![Native plugin reuse switch](images/v1-3-0-mate-native-plugins.webp)

Figure 5: Native plugin reuse switchv1.3.0 candidate UI · synthetic fixture

### 12 Import Skills and MCP from local CLI

Existing local text Skills can be imported as independent copies into MateHub; MCP connections require fresh review and authorization. Recognized configuration sources differ between the six CLIs.

- Open Plugin Library, switch to Skills or MCP, and choose 从本机 CLI 导入 (Import from local CLI). Select installed runners. For project assets choose the exact project folder; without one, personal and recognized installed plugins are scanned.

- Click 扫描本机插件 (Scan local plugins) and wait for results. A missing item may use an unsupported format, linked folder, oversized resource, proprietary IDE plugin or legacy transport. Do not run untrusted scripts.

- Select Skills, open 安装预览 (Installation preview), and review the source, version, text and resources. Install after confirmation and assign to members as needed. Text import does not execute native scripts or tools.

- When a source has an update, rescan, open the preview and compare the installed and new versions. Click 确认更新 (Confirm update) only after review. An imported copy is independent and is not written back to the original CLI.

- For MCP, select an item and choose Review and import. Only standard credential-free connection data is prefilled. Verify the server address or trusted local command; reauthenticate or enter a token if needed, then choose Connect and check tools.

- After checking the connection, install and assign permission per member (unassigned by default). For changed MCP sources, review the update, reauthenticate and check tools, then confirm member authorization before replacing it. CLI credentials and permissions are not inherited.

![Choose runners and project; discovery does not launch the CLI/MCP.](images/v1-2-0-cli-provider-picker.webp)

Choose runners and project; discovery does not launch the CLI/MCP.v1.2.0 candidate UI · synthetic data · cropped

![Actual installation preview with three synthetic Skills.](images/v1-2-0-cli-skill-review.webp)

Actual installation preview with three synthetic Skills.v1.2.0 candidate UI · synthetic data · cropped

![Review versions and changes, then confirm the update.](images/v1-2-0-cli-skill-update.webp)

Review versions and changes, then confirm the update.v1.2.0 candidate UI · synthetic data · cropped

![Reauthenticate after MCP changes; the address is a synthetic local test fixture.](images/v1-2-0-cli-mcp-reauthorize.webp)

Reauthenticate after MCP changes; the address is a synthetic local test fixture.v1.2.0 candidate UI · synthetic data · cropped

This release does not import login credentials, execute original CLI plugin code or promise passthrough to every native tool. Legacy SSE, proprietary IDE plugins and DeepSeek Harness are not covered. Check for an independently supported MateHub capability when a Skill depends on another program.
