# MateHub v1.7.0 · 新手教程 / Beginner guide

[官网图文教程 / Official illustrated guide](https://matehub.dev/guide/)

## 中文

MATEHUB GUIDE · v1.7.0

## 第一次用 MateHub？从这里开始。

不用懂编程，也不必一次学完。从下载安装到第一次 AI 回复，再到和好友组成团队、共享文件，照着图文一步步做。
[开始安装 ↓](https://matehub.dev/guide/#install)[本版图文发布说明](https://matehub.dev/releases/#v1.7.0)[已经装好了？连接模型](https://matehub.dev/guide/#models) 

适用于 Mac 版 MateHub v1.7.0（构建 223）。Windows 仍为 v1.4.0，部分功能和界面有差异。各章的实操示例使用虚构账号与本地演示数据。点击图片可查看大图，旧版参考图标有版本号。


![MateHub 的 AI 团队](images/team.webp)

1安装2连模型3开始私聊4组建团队5协作   

### 01 下载和安装

第一次安装只需准备电脑、Git 和一份官方安装包；不会要求你先注册邮箱或购买模型。之后检测到新版本时，点「查看更新与下载」直接进入官网该版更新说明，从页面顶部下载适用的安装包。

#### macOS（Apple 芯片）
[下载 macOS 版 ↗](https://github.com/jinhefeng/MateHub-Releases/releases/download/v1.7.0/MateHub-macOS-arm64.zip)

- 先检查电脑：点左上角  → 关于本机，确认是 Apple 芯片（M 系列）和 macOS 13 或更高版本。

- 打开终端，输入 git --version 并回车。版本需要 2.38 或以上；没有 Git 时按系统提示安装命令行工具，完成后再次检查。

- 从官网点「下载 macOS 版」，在访达的下载目录找到 MateHub-macOS-arm64.zip，双击解压。

- 将解压出来的 MateHub.app 拖到「应用程序」。从应用程序打开 MateHub，不要在 ZIP 内直接运行。

目前该版本使用临时签名，未获 Apple 公证。仅在确认官方发布页、SHA-256 完整性且没有恶意软件警告后，若系统提示无法验证开发者，可到「系统设置 → 隐私与安全性」查看是否有“仍要打开”。不要全局关闭安全保护；若明确提示恶意软件或单位电脑禁止安装，停止并联系管理员。


#### Windows（x64）· v1.4.0
[下载 Windows 版 ↗](https://github.com/jinhefeng/MateHub-Releases/releases/download/v1.4.0/MateHub-Windows-x64.zip)

- 打开「设置 → 系统 → 系统信息/关于」，确认 Windows 10 或 11、系统类型为基于 x64 的处理器。ARM 设备不是此安装包的目标。

- 如果还没有 Git，到其官方网站 [git-scm.com/download/win](https://git-scm.com/download/win) 下载并安装。打开 PowerShell，运行 git --version，确认 Git 2.38 或以上。

- 从官网选择 Windows 安装包，右键 ZIP → 全部解压，选一个长期保留的目录（例如自己的 Documents 下的 MateHub）。

- 进入解压后的 MateHub 文件夹，双击 MateHub.exe。不要只复制一个 EXE；resources 及其他文件必须和它在一起。可以给 EXE 建一个桌面快捷方式。

Windows 安装包的最新签名状态请以官方发布说明为准。未签名时 SmartScreen 可能警告。只在来源和校验值完全正确、没有明确恶意软件告警时按系统允许的方式打开；不关闭 Defender 或其他安全保护。

[官方发布说明与 SHA-256 校验文件 ↗](https://matehub.dev/releases/#v1.7.0)

![首次打开的主工作台（合成资料）](images/guide-home.png)

首次打开的主工作台（合成资料）1我的 Mate2新建智能体3新建主题群组4我的设置v1.0.0 界面参考 · 点击查看大图

记住这一点成功标志：首次打开能看到左侧「我的 Mate」「我的团队」「主题群组」的主工作台。

#### 从官网检查和下载更新

发现新版时点「查看更新与下载」进入官网对应版本；也可选「24 小时后提醒」。Mac 与 Windows 的版本独立显示，请下载适合自己系统的版本。

![图 9：从官网检查和下载更新](images/v1-6-0-09-update.png)

图 9：从官网检查和下载更新v1.6.0 真实候选界面 · 合成演示资料


### 02 认识界面和首次使用

把 MateHub 想象成一个带着自己 AI 团队的聊天工具。Mate 是你的专属数字分身，Agent 是你创建的不同专业助手，主题群组是共同讨论与共享文件的地方。

- 第一次打开 MateHub 会提示新手教程。点「打开图文教程」在浏览器进入本手册；暂时不想看可以点「稍后再看」。以后从「我的设置」仍可以打开教程，不会每次启动重复提示。

- 左侧「我的 Mate」：点击昵称/头像进入私聊；不需要先把它加入群。

- 「我的团队」：管理你创建的 Agent，右侧 + 新建。成员后面的 … 是管理入口。

- 「主题群组」：点 + 创建工作空间；顶部对话、记忆、文件、变更、任务是该群的内容，而非全局数据。

- 左下角 … 打开「我的设置」，模型、个人资料和账号都从这里管理。单机群聊/文件无需认证邮箱，也无需先连模型。

记住这一点接下来先连接一个模型，就可以让 Mate 开始回答。


#### 分清未读消息、好友申请和入群邀请


看侧栏就能分清要处理什么。「我的好友」旁是待处理申请数，私聊未读跟在好友名旁。「主题群组」汇总群未读，折叠后仍可见，入群邀请单独标「邀」。比如有 3 条群消息和 1 份邀请，会分别显示 3 和「邀 1」。超过 99 时悬停可看实际数量。


![分清未读消息、好友申请和入群邀请](images/v1-5-0-sidebar-counts.png)

图 35：对照两个分组标题旁的数字和「邀」标记。v1.5.0 · 演示数据 · 点击放大


#### 在小窗口边查边写


在群里写到一半时打开搜索、成员或话题面板，输入区仍可用，已插入的文件和草稿会保留。窗口很窄时，文件和全员点名移到「更多」，提纲移到聊天上方。长按回车只触发一次发送。


![在小窗口边查边写](images/v1-5-0-narrow-chat.png)

图 36：看窄窗口中面板下方的草稿、「更多」和发送按钮。v1.5.0 · 演示数据 · 点击放大


#### 看本机助手是否还在工作


请本机 Mate 或 Agent 整理报告，开始执行后，侧栏和 Mac 菜单栏会显示 Mate 打字。关上主窗口仍可查看。多个任务都结束后图标恢复，排队或只同步消息时不会播放，开启系统减弱动态效果时使用静态提示。


![看本机助手是否还在工作](images/v1-5-0-mate-typing.png)

图 37：看侧栏中正在打字的 Mate。v1.5.0 · macOS 本机工作状态与侧栏局部 · 点击放大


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


#### 查看模型连接最近一次成功对话


编辑模型连接时，可分别看到未验证、未登录、已获取模型列表、最近对话成功时间和连接错误。比如列表加载成功但对话失败，可按提示重试、重新检测登录或手填模型 ID。展开「三层执行能力」能分别核对私聊、群聊普通回复和原生工作能力。


![查看模型连接最近一次成功对话](images/v1-5-0-model-status.png)

图 40：看连接状态、最近成功时间和展开后的三项能力。v1.5.0 · 演示数据 · 点击放大


#### 换模型前先看影响范围


展开「使用范围」查看哪些成员、群记忆和应用共用这条连接。例如只改连接名称不会打断请求，更换模型、地址或凭据则会列出影响，确认后停止相关未完成请求，从新消息开始。原地更改服务地址或凭据时，相关应用需重新核对服务。


![换模型前先看影响范围](images/v1-5-0-model-impact.png)

图 41：看受影响的对象和「保存并中断相关请求」。v1.5.0 · 演示数据 · 点击放大


#### 确认群友和应用能否使用本机 CLI


在桌面主窗口「我的设置 → 后台设置 → 模型调用」查看「阻止群友和外部应用使用本机 CLI」。默认开启。比如你自己发起的团队任务仍可使用 CLI。关闭前会提醒账号用量，只有已获授权的外部请求才可使用。切换只影响当前工作区，会取消相关未完成的外部请求，已经产生的用量仍会计入。


![确认群友和应用能否使用本机 CLI](images/v1-5-0-cli-access.png)

图 42：看「模型调用」下方的开关和当前工作区的限制说明。v1.5.0 · 演示数据 · 点击放大


#### 模型状态与提示词预览

在模型连接里先看安装、登录和可用模型状态，断开前核对影响。设置中打开提示词预览，不调用模型也能查看变量替换结果。

![图 5：模型状态与提示词预览](images/v1-6-0-05-model-prompts.png)

图 5：模型状态与提示词预览v1.6.0 真实候选界面 · 合成演示资料


### 04 配置 Mate 并发送第一条消息

- 点左侧「我的 Mate」进入私聊；点击标题栏右侧的三横线配置按钮（也可点成员旁 … → 基础资料）。

- 在「配置我的 Mate」填写昵称、对外描述、私有职责，例如昵称“小麦”、职责“先说结论，再列行动清单”。对外描述会随成员名片共享，勿填写隐私或密钥。

- 向下滚动到工作设置，在「使用的模型（可选）」选择上一节保存的连接，点击「保存」；如果暂不连接，消息可以保存但不会获得模型回答。

- 在私聊输入框写“你好，请用一句话介绍自己”，按 Enter 或点发送。Shift + Enter 换行；私聊不需要输入 @。回复可能先流式显示，等待完成。

- 再发送“请记住：以后汇报先说结论”。通过顶部记忆按钮查看成员记忆或在左侧记忆库管理，请核对已保存的真实记忆。需要删除时在对应记忆页面进行。

![配置时选择连接，并明确区分对外资料和私有职责。](images/guide-mate-setup.png)

配置时选择连接，并明确区分对外资料和私有职责。v1.0.0 界面参考 · 点击查看大图


![私聊中的示例消息及回复（本地合成模型）。](images/guide-private-chat.png)

私聊中的示例消息及回复（本地合成模型）。v1.0.0 界面参考 · 点击查看大图

记住这一点第一条模型回复出现即完成基本设置。个人聊天和记忆不因邀请别人进群而自动共享。


#### 让值班助手简答，让评审助手详答


在成员的「工作设置 → 沟通风格」中，选简短、标准或详细，聊天正文上限分别为 120、240、480 字。比如值班时只看结论，评审时多看条件和风险。旧成员默认标准，保存后从下次调用起生效，文件正文不受这一长度限制。


![让值班助手简答，让评审助手详答](images/v1-5-0-reply-style.png)

图 13：看「沟通风格」中选中的长度和下方的示例。v1.5.0 · 演示数据 · 点击放大


#### 一条消息拿到摘要和全文


群聊点名成员或打开私聊，输入 / 选「生成文档」，再写“请起草周五上线预案”。超长普通回复默认也会附上 Markdown 全文，可明确要求不另存。模型输出被截断时会提示内容不完整。本机 CLI 工作会话的结果过大时，会提示回原会话查看全文。私聊文档留在原会话，引用给模型时仍需授权。


![一条消息拿到摘要和全文](images/v1-5-0-chat-document.png)

图 14：看聊天里的简短答复和可打开的 Markdown 文件。v1.5.0 · 演示数据 · 点击放大


#### 从聊天文档继续协作


点文件名，或从「文件 → 聊天文档」找回上线预案。可下载、引用、跳回原消息。在群聊中点「转为工作稿」，确认保存位置和文件名后，按项目权限修改。原消息附件保持原样，群文件里的工作稿对群成员可见。


![从聊天文档继续协作](images/v1-5-0-document-preview.png)

图 15：看文档预览中的「转为工作稿」「原消息」和「引用文档」。v1.5.0 · 演示数据 · 点击放大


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


#### 创建助手时分清公开资料和私有设置


新建 Agent 时，昵称、对外描述和擅长领域用于名片，职责和模型配置仅自己可见，头像只在本机显示。点「更换头像」展开选项。中途去添加连接再回来，已填内容会保留。退出前可以继续填写或放弃。新建时默认勾选多任务委派和自动汇总，可能多次计费。只需独立校对时可取消勾选，已有成员保留原设置。


![创建助手时分清公开资料和私有设置](images/v1-5-0-agent-delegation.png)

图 12：看「工作设置」下的委派复选框和费用提示。v1.5.0 · 演示数据 · 点击放大


#### 修改多条提示词时逐条检查


在「提示词工程 → 群组聊天」里可以预览或修改「日常聊天与开放讨论」和「当前讨论问题」。比如同时调整讨论方式和任务总结，关闭或切换范围前会列出未保存项。多条可以逐条检查，单条可以保存并离开。变量有误时保留原文供修改。


![修改多条提示词时逐条检查](images/v1-5-0-prompt-review.png)

图 39：看未保存提示词的分类、名称和「逐条检查」。v1.5.0 · 演示数据 · 点击放大


#### 启用 MCP 自动调用前核对具体工具


添加或修改 MCP 服务时，选择可自动调用的成员，展开工具清单再确认。例如订单服务同时提供查询和写入工具，若需要逐次核对，可选「保留每次确认」。自动调用可能写入数据，群回复全群可见，外部应用仍需另行授权。


![启用 MCP 自动调用前核对具体工具](images/v1-5-0-mcp-automatic.png)

图 44：看服务名、获准成员、工具数量和「保留每次确认」。v1.5.0 · 演示数据 · 点击放大


#### 确认协作 Agent 加入应用后能否被调用


打开外部应用的协作 Agent 列表。比如新加入的校对助手显示「调用暂停」，可查看原因并点「设置调用方式」，核对直接调用和接受委派的状态。从新建应用跳到名片前，还会提醒先保存只显示一次的密钥。


![确认协作 Agent 加入应用后能否被调用](images/v1-5-0-app-agents.png)

图 45：看协作 Agent 旁的调用状态、暂停原因和「设置调用方式」。v1.5.0 · 演示数据 · 点击放大


#### 外部应用和调用记录

在外部应用管理核对默认调用成员、协作成员及插件授权。进入调用记录，点开对应任务，先读状态和最终答复，再查看具体过程。

![图 8：外部应用和调用记录](images/v1-6-0-08-app-access.png)

图 8：外部应用和调用记录v1.6.0 真实候选界面 · 合成演示资料


#### 选择插件和 SDK

在[官网插件页](https://matehub.dev/plugins/)核对最低构建号和权限。开发者可在「二次开发」下载内置 ZIP，在[SDK 页面](https://matehub.dev/sdk/)查阅版本说明与兼容要求。

![图 7：选择插件和 SDK](images/07-plugin-sdk.png)

图 7：选择插件和 SDKv1.7.0 真实候选界面 · 合成演示资料


### 06 建立主题群组，让人和 Agent 一起工作

- 点左侧「主题群组」右侧 +。输入主题名称，例如“周五项目评审”，选择初始主持人（可选），点击创建。

- 打开新群，点标题栏群成员/头像区域 →「添加成员」。在“我的 Mate 和 Agent”选择你自己的已启用成员；点击即可加入，无需单独发布名片。

- 在输入框输入 @，从出现的成员菜单选中“项目助理”，再写“请整理本周待办”并发送。也可点「点名」按钮。被点名成员用它自己的模型回答。

- 只想通知大家时，发送普通消息。要分别听取建议，从点名列表选择「所有人」再发送。符合条件的成员会各自回答，可能产生多次模型费用。引用整条群消息后，发送前可删掉自动带入的作者名。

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


#### 让全群参与，或只请指定成员回答


输入 @ 或点击点名按钮，候选按所有人、Mate、Agent、真人排列，也能按名字筛选。用 / 也能找到「所有人」。例如发“@所有人 各提一个上线风险”，发送后直接邀请符合条件的成员各自回答，可能产生多次模型费用。只想通知大家时，发普通消息即可。


![让全群参与，或只请指定成员回答](images/v1-5-0-mention-all.png)

图 8：看「所有人」在点名列表中的位置和后面的成员顺序。v1.5.0 · 演示数据 · 点击放大


#### 引用整条消息时可以改收件人


在普通群聊里引用另一位群成员的整条消息，输入框会带上可删除的点名，并保留正在写的文字。比如引用小林的计划后，删掉自动点名即可只带原话。选段、批注、私聊和已进入的话题讨论都不会自动点名作者。


![引用整条消息时可以改收件人](images/v1-5-0-quote-recipient.png)

图 9：看引用卡片和输入框里可以删除的作者名。v1.5.0 · 演示数据 · 点击放大


#### 接力讨论时直接点正文中的人名


Mate 或 Agent 写“@测试经理 请补充用例”时，已确认的点名在原句里就能点开名片。旧回复末尾分开的点名也会就近显示。提到两个人时，接力规则仍可只选一人发言。普通文字和引文中的名字不会额外派发任务。


![接力讨论时直接点正文中的人名](images/v1-5-0-inline-member.png)

图 10：看回复正文中的成员名和点开后的名片。v1.5.0 · 两步实拍并列展示 · 点击放大


#### 把问题列出来


在群里输入 #上线排期# 哪天上线？，看到「发布话题」后按回车。按 Shift + 回车可以分行写多个问题。输入 #上线 可查找已有话题，或用 / 选「新增话题」。用表单发布时可选提醒对象，也可以勾选「请 Mate 完善」，让自己的 Mate 调用一次模型来整理标题、顺序和问题。


![把问题列出来](images/v1-5-0-topic-plan.png)

图 1：看新话题的标题、分行提纲、「请 Mate 完善」和「提醒谁」。v1.5.0 · 演示数据 · 点击放大


#### 离开再回来，接着聊同一项


选中“谁来验收？”，后续消息会跟着这道题。收起提纲、切群或重启后都能接着聊。点输入框上方的「×」可退出。点击旧消息的话题标签可定位当时的问题，已移除的分项会打开修改历史。复制到其他群不会带过去原群的讨论关联。


![离开再回来，接着聊同一项](images/v1-5-0-topic-focus.png)

图 2：对照消息上的话题标签、提纲选中项和输入框上方的退出按钮。v1.5.0 · 演示数据 · 点击放大


#### 让回答对准正在讨论的问题


选中“怎么判断上线是否成功？”，再发“@所有人 大家怎么看”。参与回答的成员都会收到这道题。默认提示词引导大家直接作答。明确要求复查上一项、对引用作批注或分配不同职责时，成员会优先参考你的要求。实际回复仍受模型和原有自定义提示词影响。


![让回答对准正在讨论的问题](images/v1-5-0-topic-replies.png)

图 3：看当前问题和同一问题下不同成员的回复。v1.5.0 · 演示数据 · 点击放大


#### 安排轮流发言，也能中途叫停


点「轮流讨论」，选 2 至 12 位可参与的 Mate 或 Agent，设置轮数后点「开始讨论」，成员按列表顺序发言。默认三轮，实际可选轮数受群和成员的接力上限约束。两位成员谈两轮最多发言四次，也可能提前结束。发起人或有权限的管理者可「叫停」，之后可重新确认并「继续讨论」。收起面板、切群不会叫停，已发出的请求可能计费。


![安排轮流发言，也能中途叫停](images/v1-5-0-topic-rotation.png)

图 4：看两位参与者的顺序、「最多轮数」和「开始讨论」。v1.5.0 · 演示数据 · 点击放大


#### 把讨论结果记在问题下面


用「＋」补充问题，点「…」可编辑、排序、移除或暂缓一天。点「完成」，选择「已决定」「不再讨论」或「转为待办」。比如记下“周四由小林验收”，待办只记录负责人和下一步。完成后可以接着聊下一项，有未发草稿时会保留文字并提醒重新选题。全部处理完可关闭话题，也能从已关闭列表重开。


![把讨论结果记在问题下面](images/v1-5-0-topic-result.png)

图 5：看「完成分项」里的处置方式和填写结论的位置。v1.5.0 · 演示数据 · 点击放大


#### 和成员一起改提纲，改错可以恢复


Mate 和 Agent 可在群聊中发起提纲，也能按讨论结果更新关联的话题。比如请成员“把上线日改成周五”，点「历史与原文」核对谁在何时改了什么、回到原消息或恢复旧版。恢复操作也会记入历史。多人同时改动时，过期操作会提示未生效。模型能否完成修改取决于实际返回。


![和成员一起改提纲，改错可以恢复](images/v1-5-0-topic-history.png)

图 6：看修改历史里的操作人、时间、「原文」和「恢复此版本」。v1.5.0 · 演示数据 · 点击放大


#### 记得回来处理没聊完的问题


主持人开启群记忆整理，并把自己已启用的 Mate 加入群。整理完成后，Mate 可在原群提醒继续未完的问题，或询问是否关闭已完成的提纲。比如上线日已定，验收人未定，点提醒里的话题就能接着讨论。同一状态只提醒一次，也能暂缓一天。清空群记忆仍保留提纲。


![记得回来处理没聊完的问题](images/v1-5-0-topic-reminder.png)

图 7：看原群提醒里的话题名称和待讨论问题。v1.5.0 · 演示数据 · 点击放大


#### 按身份查找群管理人


打开「群信息」查看群主、主持人、自己的身份和群文件审核人。比如需要改群记忆设置时，可以找到主持人。只有群主能看见删除群聊入口。


![按身份查找群管理人](images/v1-5-0-group-roles.png)

图 34：看身份和权限列表中的群主、主持人和审核人。v1.5.0 · 演示数据 · 点击放大


#### 阅读简短回复和完整文档

先看聊天里的摘要，再点击全文附件阅读完整回复；要生成工作稿，明确写出需求。受信任的个人图片直接预览。

![图 2：阅读简短回复和完整文档](images/v1-6-0-02-chat-documents.png)

图 2：阅读简短回复和完整文档v1.6.0 真实候选界面 · 合成演示资料


#### 按阶段分工

在群聊输入 #，写下演示目标并选定主持人。展开话题侧栏的「目标」，逐项查看负责人和回执。确认上一阶段的结果后再继续。

![图 1：按阶段分工](images/01-topic-plan.png)

图 1：按阶段分工v1.7.0 真实候选界面 · 合成演示资料


#### 核验并下载交付文件

让 Mate 制作一个 HTML 报名页，指定成员实测提交按钮。打开「核验记录」，核对文件名和操作结果。确认交付后，点附件右侧的下载按钮。

![图 2：核验并下载交付文件](images/02-html-delivery.png)

图 2：核验并下载交付文件v1.7.0 真实候选界面 · 合成演示资料


#### 在群里开一局五子棋

从[插件页](https://matehub.dev/plugins/)下载 JSON。主持人在群聊设置的「群工具」空位导入后，输入 / 打开五子棋，点「建房并邀请」。收起窗口后点右侧浮窗返回同一局。

![图 3：在群里开一局五子棋](images/03-group-app.png)

图 3：在群里开一局五子棋v1.7.0 真实候选界面 · 合成演示资料


#### 邀请成员与重试

选择空席时核对接收人。邀请他人的 AI 时，由所属人确认授权。遇到中断，先检查操作状态和结果，再决定是否重试。重试可能另计费用。

![图 4：邀请成员与重试](images/04-invitations.png)

图 4：邀请成员与重试v1.7.0 真实候选界面 · 合成演示资料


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


#### 群发附件前核对谁能读取


例如把验收表发给“@所有人”核对，发送前会列出需要读取附件的助手。授权必须覆盖本次所有实际接收者，也只针对这条消息。若有助手无法读取，可返回调整，或选「仅发送到会话」保留附件，群成员仍可查看，模型不会被调用。


![群发附件前核对谁能读取](images/v1-5-0-attachment-options.png)

图 11：看附件不可用的原因、「返回调整」和「仅发送到会话」。v1.5.0 · 演示数据 · 点击放大


#### 修改群文件权限前看清会中断哪些任务


在插件与权限中打开群文件设置。比如关闭某个成员的读取权限，修改工作稿也会关闭，新建文件权限保持原样。确认后自动保存。确认框会说明这项修改涉及该成员参加的所有群，以及将停止多少项任务。重新打开读取后，需要单独开启修改权限，已停止的任务需要重发。


![修改群文件权限前看清会中断哪些任务](images/v1-5-0-file-access.png)

图 43：看权限变更清单、适用范围和受影响的任务数。v1.5.0 · 演示数据 · 点击放大


#### 文件评论与合入

打开群文件，点击批注，核对目标文件与版本再填写意见。合入前在待合入详情检查变化和风险，避免覆盖其他成员的修改。

![图 4：文件评论与合入](images/v1-6-0-04-file-review.png)

图 4：文件评论与合入v1.6.0 真实候选界面 · 合成演示资料


#### 核对文件读取范围

提问时写明页码或单元格范围。发送前核对确认框，按需选择仅发文字或允许本次自动选择。收到回答后展开文件依据，核对引用的页码或数据。

![图 6：核对文件读取范围](images/06-file-scope.png)

图 6：核对文件读取范围v1.7.0 真实候选界面 · 合成演示资料


### 08 邮箱认证、添加好友与跨设备群聊

在「我的好友」旁点「+」，你会看到三个入口。邮箱不是公开搜索字段，分享完整用户码即可。

- 点左下角「未认证」标签，或「我的设置 → 账号与隐私」。输入常用邮箱，点击“发送验证码”。第一次验证会创建账号。

- 到收件箱查看 8 位验证码，输入后按界面确认；验证码 10 分钟内有效。收不到时检查垃圾邮件、邮箱拼写和网络；等待重发间隔，使用最近一次收到的码。

- 在「我的设置 → 账号与隐私 → 管理好友发现」分别选择是否允许局域网和互联网发现。只有已验证邮箱且开启互联网可见性的用户才会出现在在线名单中。

- 在「我的好友」右侧点 +。选「用户码查找」「局域网」或「在线用户」，用昵称和用户码核对对方，发起申请。对方可在「收到的申请」确认。

- 好友关系成立后点击其头像可进入私聊；群主打开主题群的成员面板 → 添加成员 → 邀请好友，选择好友并确认。对方接受后加入群，各自可以加入所属的 Mate 和 Agent。

- Mac 从采用 v10 群同步协议的 v1.1.0 或之后的版本升级时，请先退出旧版。Windows 请继续使用 v1.4.0。与旧版成员协作时，提纲的改动可能无法同步，建议把重要结论也发到群里。在线状态需要 Server 1.5.0，官方服务已升级。

- 第一次共享已有本机群之前仔细核对范围。旧的本机资料不会自动全部共享；群内新共享的内容和文件版本可能被已授权设备保存，删除好友不能远程撤回已发送副本。

![实际邮箱验证界面（本地合成账号服务）；验证码只应在这里输入，勿在群聊发送。](images/guide-email.png)

实际邮箱验证界面（本地合成账号服务）；验证码只应在这里输入，勿在群聊发送。1邮箱地址2发送验证码v1.0.0 界面参考 · 点击查看大图

记住这一点成功标志：左下角显示“已认证”，好友列表出现对方；对方接受群邀请之后，在成员栏看到他的身份。


#### 在出错的位置改邮箱和验证码


例如漏写邮箱域名或只输入六位验证码，错误会显示在对应输入框旁，光标回到出错位置。可直接改邮箱、重新发送八位验证码，也可返回单机使用。


![在出错的位置改邮箱和验证码](images/v1-5-0-account-email.png)

图 22：看邮箱或验证码输入框下的具体提示。v1.5.0 · 演示数据 · 点击放大


#### 查看自己的头像和可见范围


在个人资料中选择预设造型，头像会提示「待保存」。在账号页的「好友发现」里，可一起查看局域网和互联网的可见状态。例如只想让同事在办公室找到你，点「管理好友发现」，只开局域网即可。


![查看自己的头像和可见范围](images/v1-5-0-account-visibility.png)

图 23：对照两种可见状态和「管理好友发现」入口。v1.5.0 · 演示数据 · 点击放大


#### 选合适的查找方式


点「我的好友」旁的「＋」，可在「用户码查找」「局域网」「在线用户」间切换。在办公室同一网段找同事可直接选局域网，另两种方式需验证邮箱。窄窗会缩短标签或分行。打开右上角「好友管理」再返回，仍在原来的页签，已输入的搜索词也会保留。管理页还在加载时关掉窗口，加载完成后也不会重新弹出。


![选合适的查找方式](images/v1-5-0-find-friends.png)

图 25：看三种查找方式和右上角的「好友管理」。v1.5.0 · 演示数据 · 点击放大


#### 查找不到用户时知道该改哪里


在「用户码查找」中登录后可接着查找。比如只输入 MH-1234，缺失提示会出现在输入框下方，可直接补齐三组四位字符，只能用 0–9 或 A–F。服务暂时不可用会单独提示。发送成功后，对方可在下次登录时处理申请。


![查找不到用户时知道该改哪里](images/v1-5-0-check-code.png)

图 26：看输入框下方的用户码提示和「收到的申请」。v1.5.0 · 演示数据 · 点击放大


#### 好友申请失败时只重试这一位


在局域网或在线名单里按昵称或用户码搜索。申请发送中、已提交、被婉拒、过期或失败，状态都跟着对应的人。比如一位同事的申请超时，直接点他旁边的「重新申请」，其他人的状态不变。已有好友断线时可点「重新连接」。


![好友申请失败时只重试这一位](images/v1-5-0-request-retry.png)

图 27：看同一名单中不同人的状态和重试按钮。v1.5.0 · 演示数据 · 点击放大


#### 分开设置局域网和互联网可见性


两个名单各有「谁能发现我」。例如想让办公室同事找到你，可以只开启局域网可见性。关闭互联网可见性后仍可主动找人、接收用户码申请。在线名单会显示查询进度和最近更新时间，过期记录会移除。


![分开设置局域网和互联网可见性](images/v1-5-0-online-list.png)

图 28：看「在线用户」页的「名单更新于」和「谁能发现我」。v1.5.0 · 演示数据 · 点击放大


#### 知道登录后会报告哪些信息


登录时和账号页会说明设备在线状态。设备启动并登录后立即上报，之后每 10 分钟一次。比如开会时隐藏自己，其他用户的在线名单里看不到你，服务管理员仍可查看昵称、用户码、可见性和最近 20 次心跳。退出登录停止上报，本机资料保留。


![知道登录后会报告哪些信息](images/v1-5-0-account-presence.png)

图 29：看账号页关于上报间隔、管理员可见范围和退出登录的说明。v1.5.0 · 演示数据 · 点击放大


#### 把自己的用户码发给对方


在「用户码查找」里点「复制我的用户码」。例如和同事互加好友时，可以保留正在输入的对方用户码，复制自己的码发给同事。系统无法写入剪贴板时会选中内容方便手动复制。


![把自己的用户码发给对方](images/v1-5-0-share-code.png)

图 30：看「我的用户码」和复制结果提示。v1.5.0 · 演示数据 · 点击放大


#### 分清断开、删除、拉黑和举报


从「好友管理」打开某人的详情。临时离线可只断开，删除后需要重新添加，拉黑还会隐藏对方的群消息。举报前可核对昵称和用户码，避免选错同名好友。


![分清断开、删除、拉黑和举报](images/v1-5-0-manage-friend.png)

图 31：看连接管理、好友关系和安全与隐私三组选项。v1.5.0 · 演示数据 · 点击放大


#### 发邀请前确认将共享的内容


从群成员面板添加好友或搜索在线好友。比如首次邀请小林加入评审群，先核对成员、聊天范围、群任务和群文件历史。首次共享后本机邀请码会失效，私聊和本机文件仍留在本机。


![发邀请前确认将共享的内容](images/v1-5-0-confirm-invite.png)

图 32：看「确认邀请」里的共享范围和首次邀请提示。v1.5.0 · 演示数据 · 点击放大


#### 收到邀请先看群信息


打开入群邀请，查看邀请人、群名、邀请时的成员数，以及能否看到已共享的历史聊天。例如只分享新聊天的群，会明确显示从这次邀请开始。旧邀请缺少的资料标为「未提供」。


![收到邀请先看群信息](images/v1-5-0-group-invite.png)

图 33：看邀请卡片里的成员数和可见聊天范围。v1.5.0 · 演示数据 · 点击放大


#### 删除账号前核对保留范围


进入账号删除页，先看将删除什么、哪些资料留在本机、哪些共享需要另行处理。例如要交接群管理权，请先完成交接。输入验证码后仍可点「返回账号」，确认永久删除后无法恢复。


![删除账号前核对保留范围](images/v1-5-0-account-delete.png)

图 24：看删除说明的三个分区。v1.5.0 · 演示数据 · 点击放大


#### 离线好友和群邀请

打开左侧好友申请或入群邀请收件箱。选择接受、拒绝；接受群邀请后，只有群主确认才会正式入群。对方不在线也能提交，待办持续保留。

![图 1：离线好友和群邀请](images/v1-6-0-01-invitations.png)

图 1：离线好友和群邀请v1.6.0 真实候选界面 · 合成演示资料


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


#### 把积压的消息分批处理


主持人在本群「记忆」开启自动整理。在「记忆库 → 全局设置 → 群聊协作」可分别设置何时开始、每批多少条和多少字。默认每批最多 16 条、8,000 字，最多可设 32 条，已保存的自定义值会保留。例如 40 条短消息可按 16、16、8 条处理，最后 8 条无需另等触发。模型预算不足时会缩小批次，连续处理仍受每日用量限制。


![把积压的消息分批处理](images/v1-5-0-memory-batch.png)

图 16：对照触发条件和每批消息数、字数上限。v1.5.0 · 演示数据 · 点击放大


#### 同一议题看最新结论，也能查到原话


打开群记忆中的一个议题。比如上线日期从周四改到周五，整理结果会合并显示最新结论、未完成事项、最近三条不同的历史摘要摘录和原文链接。每批只处理当前可见原文，之后在本机合并可核验的结果，保留原聊天，无需再把整段历史交给模型。


![同一议题看最新结论，也能查到原话](images/v1-5-0-memory-history.png)

图 17：看同一议题下的结论、待办、历史摘录和原文入口。v1.5.0 · 演示数据 · 点击放大


#### 整理失败后只在出错群处理


服务暂时不可用、格式错误等情况最多自动重试两次，默认分别等 15 秒和 30 秒。格式错误或内容过长会缩小批次。权限、凭据、预算等问题会直接提示。重试可能计费。比如某群的整理成员使用的密钥已失效，只有主持人在该群「对话」顶部看到提醒。若主持人是 Mate 或 Agent，由它的本机主人处理。


![整理失败后只在出错群处理](images/v1-5-0-memory-notice.png)

图 18：看群名下的「本群记忆整理失败」和「查看原因」。v1.5.0 · 演示数据 · 点击放大


#### 核对进度后从未完成的消息继续


点「查看原因」或本群「记忆 → 整理设置」。加宽的窗口把错误、已整理和待整理条数、整理成员与模型放在一起，窄窗按钮会换行。比如已完成 32 条，还有 8 条，修好连接后点「确认并继续」并确认调用，只补剩余部分。旧版停住的批次也能这样恢复。暂停会取消排队的重试。


![核对进度后从未完成的消息继续](images/v1-5-0-memory-recovery.png)

图 19：看失败原因、进度、整理成员和「确认并继续」。v1.5.0 · 演示数据 · 点击放大


#### 跨群查阅前看清可选范围


打开记忆库的「本次跨群查阅」，先看每位成员可查多少个群。比如查“验收日期”，选定成员、勾选群并填写问题后才可提交。中途换成员，问题保留，已勾选的群会清空，需按新成员的权限重选。


![跨群查阅前看清可选范围](images/v1-5-0-memory-scope.png)

图 20：看成员旁的群数、勾选项和「查阅所选群」旁的提示。v1.5.0 · 演示数据 · 点击放大


#### 离开笔记和设置前确认改动


编辑成员笔记后关闭窗口，可以保存、返回编辑或放弃，未保存的笔记不会参与回答。比如同时改了群聊和应用记忆规则，离开时会按页签列出修改数，可一次保存。成员设置里还能分清哪些规则跟随全局、哪些可以恢复继承。


![离开笔记和设置前确认改动](images/v1-5-0-memory-save.png)

图 21：看「记忆设置尚未保存」中的页签清单和「保存全部设置」。v1.5.0 · 演示数据 · 点击放大


#### 区分在线人数和设备数


服务管理员登录「服务概览」，点「当前在线用户」，按昵称或用户码搜索。例如同一账号同时登录两台设备，统计为 1 人、2 台设备。概览还单列注册人数和允许被发现的人数。列表打开时每 5 秒刷新，点设备可查看上线时间、连续在线时长、平均心跳间隔和最近 20 次记录。新版设备断网后，距上次心跳超过 11 分钟会标记延迟，满 20 分钟后移出。旧版发现信号单独标记，10 秒未更新即移出。在线只代表近期收到设备信号。


![区分在线人数和设备数](images/v1-5-0-admin-devices.png)

图 46：看演示后台里的设备行、最近心跳和连续在线时长。v1.5.0 · Server 1.5.0 演示后台 · 点击放大


#### 记忆核对与待办状态

打开群记忆，选择需要更正的摘要，核对原消息与发言人，再保存。待办列表先确认是否已经查看及覆盖范围。

![图 3：记忆核对与待办状态](images/v1-6-0-03-memory-evidence.png)

图 3：记忆核对与待办状态v1.6.0 真实候选界面 · 合成演示资料


#### 找到原话并跟进

在群记忆里搜索会议日期，展开结果并点「查看原文」。启用 Lash 后，在群里打开跟进提醒，选择继续讨论或稍后提醒。

![图 5：找到原话并跟进](images/05-memory-follow-up.png)

图 5：找到原话并跟进v1.7.0 真实候选界面 · 合成演示资料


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


#### 工作区打不开时可以重试


启动时若连不上本机服务，或暂时读不到资料，界面会分别说明原因。比如服务刚刚恢复，点「重新打开工作区」即可。关掉弹窗后，主窗口仍保留重试入口。


![工作区打不开时可以重试](images/v1-5-0-workspace-retry.png)

图 38：看工作区里的错误说明和「重新打开工作区」。v1.5.0 · 演示数据 · 点击放大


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

#### 选择工作会话和确认结果

进入自己的 Mate 私聊，打开 CLI 工作会话，选择现有项目和会话；明确提交工作。群工作结束后先核对目标群及结果，再发布。

![图 7：选择工作会话和确认结果](images/v1-6-0-07-cli-work.png)

图 7：选择工作会话和确认结果v1.6.0 真实候选界面 · 合成演示资料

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

#### 安装技能和确认 MCP 调用

左侧插件库选择技能来源，打开详情，先只安装到库或明确分配成员。打开 MCP 服务查看工具和授权范围，调用前核对参数与权限。

![图 6：安装技能和确认 MCP 调用](images/v1-6-0-06-skills-mcp.png)

图 6：安装技能和确认 MCP 调用v1.6.0 真实候选界面 · 合成演示资料

## English

MATEHUB GUIDE · v1.7.0

## New to MateHub? Start here.

No coding needed. Start with installing the app and receiving your first AI reply, then learn team collaboration and shared files step by step.
[Start installation ↓](https://matehub.dev/guide/#install)[Release notes for this version](https://matehub.dev/releases/#v1.7.0)[Already installed? Connect a model](https://matehub.dev/guide/#models) 

For MateHub v1.7.0 (build 223) on Mac. Some features and screens differ on Windows v1.4.0. Examples use fictional accounts and local demo data. Click any screenshot to enlarge it. Earlier references carry a version label.


![MateHub AI team](images/team.webp)

1Install2Connect3Private chat4Team5Collaborate   

### 01 Download and install

For your first install, you need your computer, Git and the official package. You do not need to register an email or buy an AI service first. Later, choose View update and download to open the new version on the official website and download the available installer at the top.

#### macOS (Apple silicon)
[Download for Mac ↗](https://github.com/jinhefeng/MateHub-Releases/releases/download/v1.7.0/MateHub-macOS-arm64.zip)

- Check Apple menu → About This Mac. You need Apple silicon (M-series) and macOS 13+.

- Open Terminal and type git --version. You need 2.38 or later. If Git is missing, follow macOS’s prompt to install Command Line Tools, then check again.

- Click Download for Mac on the website. Find MateHub-macOS-arm64.zip in Finder → Downloads and double-click it to extract.

- Drag the extracted MateHub.app to Applications. Open it from Applications, not from within the ZIP.

This build is temporarily signed and not Apple-notarized. Only after checking the official release and SHA-256, and if there is no malware warning, macOS may offer Open Anyway under System Settings → Privacy & Security. Never disable system protections globally; stop for explicit malware warnings or managed-device restrictions.


#### Windows (x64) · v1.4.0
[Download for Windows ↗](https://github.com/jinhefeng/MateHub-Releases/releases/download/v1.4.0/MateHub-Windows-x64.zip)

- Open Settings → System → About. Confirm Windows 10 or 11 and an x64-based processor. ARM is not the target of this package.

- If Git is missing, download Git for Windows from [git-scm.com/download/win](https://git-scm.com/download/win) and install it. Open PowerShell, run git --version and confirm 2.38+.

- Choose the Windows package on this site. Right-click the ZIP → Extract All and select a permanent folder, e.g. MateHub under your Documents.

- Open the extracted MateHub folder and double-click MateHub.exe. Keep its resources and other files together; you can make a desktop shortcut.

Check the official release notes for the Windows package’s signing status. Unsigned packages may trigger a SmartScreen warning. Open only if the source and checksums match and no explicit malware alert is present. Do not turn off Defender or other protections.

[Official release notes and SHA-256 checksums ↗](https://matehub.dev/releases/#v1.7.0)

![The first-launch workspace (synthetic data).](images/guide-home.png)

The first-launch workspace (synthetic data).1My Mate2Create Agent3Create topic group4My Settingsv1.0.0 UI reference · click to enlarge

What to checkSuccess: you see the main workspace with My Mate, My Team and Topic Groups in the sidebar.

#### Check and download updates from the official website

When an update appears, select View update and download to open the corresponding official release, or snooze for 24 hours. Mac and Windows versions are listed separately; download the correct platform.

![Figure 9: Check and download updates from the official website](images/v1-6-0-09-update.png)

Figure 9: Check and download updates from the official websitev1.6.0 candidate interface · synthetic demo data


### 02 Know your workspace

Think of MateHub as a chat workspace with your own AI team. Your Mate is your personal digital assistant; Agents are specialists you create; Topic Groups are places for shared discussion and files.

- The first launch offers the beginner guide. Choose 打开图文教程 (Open illustrated guide) to open this manual in a browser or 稍后再看 (Later). Reopen the guide from My Settings; the prompt is not repeated on every launch.

- My Mate (我的 Mate): select its name/avatar to open private chat. It does not need to join a group first.

- My Team (我的团队): manage your Agents. The + creates one; the … beside a member opens management.

- Topic Groups (主题群组): + creates a workspace; the conversation, memory, files, changes and tasks tabs belong to that group.

- The … at bottom left opens My Settings (我的设置) for models, profile and account. Local chat and files do not require an email or AI connection.

What to checkNext, connect one model so your Mate can start answering.


#### Tell unread chats from pending requests


Check the sidebar. My friends counts pending requests, with unread private messages beside each friend. Groups totals unread group messages even when collapsed. Three messages and one invitation appear as separate counts. Hover over 99+ for the exact total.


![Tell unread chats from pending requests](images/v1-5-0-sidebar-counts.png)

Figure 35: Compare the two section counters and the separate invitation badge.v1.5.0 · Demo data · Click to enlarge


#### Keep writing in a narrow window


Open search, members or topics while drafting a message. The composer stays available with your text and inserted files intact. In a narrow window, file and Everyone actions move under More and the outline sits above chat. Holding Enter no longer repeats the send action.


![Keep writing in a narrow window](images/v1-5-0-narrow-chat.png)

Figure 36: Find the draft, More and Send below the open panel.v1.5.0 · Demo data · Click to enlarge


#### See when a local assistant is working


Ask a local Mate or Agent to prepare a report. Mate types in the sidebar and the Mac menu bar during execution. You can check the icon with the window closed. It resets after the last task. Queuing and syncing alone do not start the animation. Reduced motion uses a still indicator.


![See when a local assistant is working](images/v1-5-0-mate-typing.png)

Figure 37: Find the typing Mate in the sidebar.v1.5.0 · macOS sidebar detail during a local task · Click to enlarge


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


#### Distinguish a model list from a successful chat


Edit a connection to see whether it is unverified, signed out, has fetched models or has completed a chat. Errors appear separately. If the list loads but chat fails, use the relevant retry, sign-in check or manual model ID option. Expand the capability details to check private replies, group replies and native work separately.


![Distinguish a model list from a successful chat](images/v1-5-0-model-status.png)

Figure 40: Find the connection status, last successful chat and three capability rows.v1.5.0 · Demo data · Click to enlarge


#### Check who uses a connection before changing it


Expand Usage to see the members, group memories and apps sharing a connection. Renaming it keeps requests running. Changing the model, address or credentials shows the impact before you confirm. Affected pending requests stop and the new connection starts with new messages. Changes to the service address or credentials require affected apps to verify the service again.


![Check who uses a connection before changing it](images/v1-5-0-model-impact.png)

Figure 41: Find the affected users and the save-and-interrupt action.v1.5.0 · Demo data · Click to enlarge


#### Control outside access to local CLIs


In the desktop window, open My settings → Backend settings → Model calls. Blocking local CLI use by group peers and external apps defaults on. Your own team tasks can still use a CLI. Turning the block off warns about account usage and permits only authorized callers. Changing it cancels affected pending external requests in this workspace. Prior usage still counts.


![Control outside access to local CLIs](images/v1-5-0-cli-access.png)

Figure 42: Read the switch label and the current workspace policy under Model calls.v1.5.0 · Demo data · Click to enlarge


#### Model status and prompt preview

Check installation, sign-in and available model states under Model connections. Review impact before disconnecting. Preview prompts and resolved variables in Settings without calling a model.

![Figure 5: Model status and prompt preview](images/v1-6-0-05-model-prompts.png)

Figure 5: Model status and prompt previewv1.6.0 candidate interface · synthetic demo data


### 04 Configure Mate and send your first message

- Open My Mate (我的 Mate) in the sidebar; click the sliders/settings icon at the right of the chat header, or … → 基础资料 (Basic profile).

- In 配置我的 Mate (Configure My Mate), enter a nickname, public description and private role. Example: Xiaomai; lead with conclusions and list actions. Public descriptions can be shared; never put secrets there.

- Scroll down to Work settings, choose the saved model under 使用的模型 (Model to use) and press 保存 (Save). An unbound Mate can keep messages but cannot answer via a model.

- Type “Hello, introduce yourself in one sentence” in private chat. Press Enter or Send (Shift + Enter makes a new line). No @ is needed in private chat. Wait for the reply to finish.

- Send “Remember: lead progress reports with conclusions.” Open the member memory button or Memory Library in the sidebar to check what was saved and manage it.

![Choose a saved connection and distinguish public profile from private role.](images/guide-mate-setup.png)

Choose a saved connection and distinguish public profile from private role.v1.0.0 UI reference · click to enlarge


![Example private message and reply from a local synthetic model.](images/guide-private-chat.png)

Example private message and reply from a local synthetic model.v1.0.0 UI reference · click to enlarge

What to checkYour first AI reply completes basic setup. Private chats and memories do not automatically become shared when you invite people to a group.


#### Choose the right length for each assistant


In Work settings, choose Brief, Standard or Detailed under Communication style. Chat text is capped at 120, 240 or 480 characters. Use Brief for on-call updates and Detailed for review risks. Existing members default to Standard. Changes apply to the next call. File contents are independent of this limit.


![Choose the right length for each assistant](images/v1-5-0-reply-style.png)

Figure 13: Read the selected length and its example.v1.5.0 · Demo data · Click to enlarge


#### Get a short reply and the full document


Mention a member in a group or open a private chat. Type /, choose Generate document and ask for a Friday launch plan. Long answers also include the full Markdown file by default unless you ask to skip it. Truncated output is flagged. Oversized local CLI results point you back to the original work session. Private documents stay in their conversation and require permission to share with a model.


![Get a short reply and the full document](images/v1-5-0-chat-document.png)

Figure 14: Look for the short answer and the Markdown file.v1.5.0 · Demo data · Click to enlarge


#### Turn an answer into a working draft


Open the filename or find the plan under Files → Chat documents. Download it, quote it or jump to the original message. In a group, select Create working draft, check the destination and choose a filename. Project permissions still apply. The original attachment stays intact. Drafts in group files are visible to the group.


![Turn an answer into a working draft](images/v1-5-0-document-preview.png)

Figure 15: Locate the draft, source and quote actions in the document preview.v1.5.0 · Demo data · Click to enlarge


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


#### Separate public details from private settings


When creating an Agent, its name, description and specialties go on its profile. Its role and model settings stay private and its avatar stays local. Expand the avatar picker or add a connection without losing the draft. You can resume or discard it on exit. Delegation and automatic summaries default on for new Agents and may incur multiple charges. Clear the option for a solo proofreader. Existing Agents keep their settings.


![Separate public details from private settings](images/v1-5-0-agent-delegation.png)

Figure 12: Find Work settings, the delegation checkbox and cost notice.v1.5.0 · Demo data · Click to enlarge


#### Review changes across prompts


Under Prompt engineering → Group chat, preview or edit the prompts for open discussion and the current question. For example, change the discussion style and the task summary. Before you leave or switch scope, review pending changes one by one or save the last item and exit. Invalid variables leave your text available for correction.


![Review changes across prompts](images/v1-5-0-prompt-review.png)

Figure 39: Check the prompt categories, names and review action.v1.5.0 · Demo data · Click to enlarge


#### Review MCP tools before enabling automatic calls


When adding or changing an MCP service, check the selected members and expand its tools. If an order service can both read and write, you may prefer to keep approval for every call. Automatic calls can write data. Group replies are visible to the group. External apps still need separate permission.


![Review MCP tools before enabling automatic calls](images/v1-5-0-mcp-automatic.png)

Figure 44: Find the service, members, tool count and option to keep per-call approval.v1.5.0 · Demo data · Click to enlarge


#### Check how an app can reach a collaborating Agent


Open the app’s collaborating Agents. If a newly added proofreader is paused, read the reason and open its call settings to review direct requests and delegation. Before leaving a new app for a member profile, a reminder asks you to save the key shown only once.


![Check how an app can reach a collaborating Agent](images/v1-5-0-app-agents.png)

Figure 45: Look for call status, the pause reason and the call settings action.v1.5.0 · Demo data · Click to enlarge


#### External apps and call records

Review the default target, collaborators and plugin grants in external app settings. In the call list, open the task to see its status and final reply before inspecting execution details.

![Figure 8: External apps and call records](images/v1-6-0-08-app-access.png)

Figure 8: External apps and call recordsv1.6.0 candidate interface · synthetic demo data


#### Choose a plugin and SDK

Check the required build and permissions in the [plugin catalog](https://matehub.dev/plugins/). Developers can get the bundled ZIP under Development and review the release notes and compatibility on the [SDK page](https://matehub.dev/sdk/).

![Figure 7: Choose a plugin and SDK](images/07-plugin-sdk.png)

Figure 7: Choose a plugin and SDKv1.7.0 candidate interface · synthetic demo data


### 06 Create a topic group and collaborate

- Click + next to 主题群组 (Topic Groups). Enter a topic name, e.g. Friday Project Review; choose an initial host if offered, then create.

- Open the group, click its member avatars → 添加成员 (Add members). Select an enabled Mate or Agent from your team; joining is enough, no separate publish step.

- Type @ in the composer, choose Project Assistant in the member menu, type “Organize this week's tasks,” and send. You can also use 点名 (Mention). That member uses its own model.

- Send a plain message for an announcement. Choose Everyone from the mention list to request individual replies. Eligible members may each incur a model charge. When quoting a whole group message, remove the suggested author mention before sending if you only want to quote the text.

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


#### Invite the group or select a few people


Type @ or use the mention button. Everyone comes first, followed by Mates, Agents and people. Filter by name or find Everyone under /. Sending “@Everyone suggest one launch risk each” directly invites eligible members to respond and can incur multiple model charges. For a simple announcement, send plain text.


![Invite the group or select a few people](images/v1-5-0-mention-all.png)

Figure 8: Check the position of Everyone and the order of members below it.v1.5.0 · Demo data · Click to enlarge


#### Edit who gets mentioned when quoting


Quote a whole message from another member in regular group chat. The composer adds an editable mention and keeps your draft. For example, remove Lin’s mention to keep just the quote. Selections, annotations, private chats and active topic discussions do not add the author automatically.


![Edit who gets mentioned when quoting](images/v1-5-0-quote-recipient.png)

Figure 9: Find the quoted message and removable author mention in the composer.v1.5.0 · Demo data · Click to enlarge


#### Follow handoffs from the message itself


When an Agent writes “@QA please add test cases,” click the confirmed name in the sentence to open its profile. Older mentions are also displayed inline where possible. The relay may choose one of two nominees. Names in plain text or quotes do not add recipients.


![Follow handoffs from the message itself](images/v1-5-0-inline-member.png)

Figure 10: Find the linked name in the reply and the profile it opens.v1.5.0 · Two consecutive UI captures · Click to enlarge


#### Start with a list of questions


Type #Launch schedule# Which day should we launch? in a group. Press Enter at the publish prompt or Shift + Enter to add lines. Type #Launch to find a topic or use / to add one. Choose whom to remind. Optionally ask your Mate to review the outline in one model call, refining the title, order and questions.


![Start with a list of questions](images/v1-5-0-topic-plan.png)

Figure 1: Check the title, questions, Mate review option and reminder recipient.v1.5.0 · Demo data · Click to enlarge


#### Pick up where you left off


Select “Who signs off?” to keep follow-up messages together, even after closing the outline, switching groups or restarting. Select × above the composer to leave. Click a past message’s label to revisit its original question or see history if the question was removed. Pasting into another group leaves the original topic link behind.


![Pick up where you left off](images/v1-5-0-topic-focus.png)

Figure 2: Compare the label, selected question and exit button above the composer.v1.5.0 · Demo data · Click to enlarge


#### Focus replies on the selected question


Select “How will we know the launch succeeded?” and ask “@Everyone what do you think?” Responding members receive that question. Default prompts encourage direct answers and prioritize explicit requests to revisit a previous item, address an annotation or split the work. Models and custom prompts can affect results.


![Focus replies on the selected question](images/v1-5-0-topic-replies.png)

Figure 3: Compare the selected question with the replies from different members.v1.5.0 · Demo data · Click to enlarge


#### Take turns and stop when ready


Choose Take turns and select 2–12 eligible Mates or Agents. Set the round limit and start the discussion. Members speak in list order. The default is three rounds, subject to group and member limits. Two members over two rounds can give up to four replies. The discussion may finish early. Initiators and authorized managers can stop it and confirm a new run later. Switching groups or hiding the panel leaves it running. Submitted calls may incur charges.


![Take turns and stop when ready](images/v1-5-0-topic-rotation.png)

Figure 4: Check the participant order, round limit and Start discussion button.v1.5.0 · Demo data · Click to enlarge


#### Record the outcome under each question


Add questions and use the item menu to edit, reorder, remove or defer them for a day. Select Complete to record a decision, drop the question or mark a follow-up such as “Lin checks the build on Thursday.” A follow-up records the owner and next step only. Chat advances to the next question, preserving unsent text for review. Close a finished topic or reopen it from the closed list.


![Record the outcome under each question](images/v1-5-0-topic-result.png)

Figure 5: Find the outcome selector and the space for a decision.v1.5.0 · Demo data · Click to enlarge


#### Edit together and restore an earlier outline


Mates and Agents can propose outlines and update the topic being discussed, depending on model output. Ask a member to change the launch to Friday. Open History and source to see who changed what and when, revisit the original message or restore a version. Restores create a new entry. Conflicting edits based on an older version are flagged.


![Edit together and restore an earlier outline](images/v1-5-0-topic-history.png)

Figure 6: Find the author, timestamp, source link and restore action.v1.5.0 · Demo data · Click to enlarge


#### Return to open questions


The host can enable group memory and add their active Mate. After processing, Mate can remind the group about unfinished questions or suggest closing a completed outline. If the date is set but the reviewer is missing, follow the reminder back. Each unchanged state prompts once. You can defer a day. Clearing group memory preserves outlines.


![Return to open questions](images/v1-5-0-topic-reminder.png)

Figure 7: Look for the topic link and the open question in the group reminder.v1.5.0 · Demo data · Click to enlarge


#### Find the right group contact


Open group information to check the owner, host, your role and the file reviewer. For example, find the host to discuss memory settings. Only owners see the option to delete the group.


![Find the right group contact](images/v1-5-0-group-roles.png)

Figure 34: Identify the owner, host and reviewer in the role list.v1.5.0 · Demo data · Click to enlarge


#### Read short replies and full documents

Read the short chat summary first, then open the full-response attachment. Explicitly request a document for a work draft. Trusted private images can be previewed directly.

![Figure 2: Read short replies and full documents](images/v1-6-0-02-chat-documents.png)

Figure 2: Read short replies and full documentsv1.6.0 candidate interface · synthetic demo data


#### Assign work in stages

Type # in a group, describe the demo and choose a moderator. Expand the goal in the sidebar to check assignments. Review the results before confirming the next stage.

![Figure 1: Assign work in stages](images/01-topic-plan.png)

Figure 1: Assign work in stagesv1.7.0 candidate interface · synthetic demo data


#### Verify and download a file

Ask Mate to build an HTML signup form. Assign someone to test the submit button. Check the filename and result in the verification record, confirm delivery and click the download icon on the attachment.

![Figure 2: Verify and download a file](images/02-html-delivery.png)

Figure 2: Verify and download a filev1.7.0 candidate interface · synthetic demo data


#### Play Gomoku in a group

Download the JSON from [Plugins](https://matehub.dev/plugins/). The host imports it into an empty Group tools slot in group settings. Type / to open Gomoku and invite players. After minimizing, click the floating card on the right to return.

![Figure 3: Play Gomoku in a group](images/03-group-app.png)

Figure 3: Play Gomoku in a groupv1.7.0 candidate interface · synthetic demo data


#### Send an invitation and review retries

Check the recipient when filling a seat. The owner must approve use of their AI. After an interruption, check the action and its result before retrying. A retry may incur another charge.

![Figure 4: Send an invitation and review retries](images/04-invitations.png)

Figure 4: Send an invitation and review retriesv1.7.0 candidate interface · synthetic demo data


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


#### Check the readers of a group attachment


For example, mention Everyone with a checklist. Check the named assistants before sending. Consent must cover every model recipient and applies only to that message. If an assistant cannot read the file, adjust your selection or send to chat only. People in the group can still see the file and no model is called.


![Check the readers of a group attachment](images/v1-5-0-attachment-options.png)

Figure 11: Check the reason and the options to go back or send to chat only.v1.5.0 · Demo data · Click to enlarge


#### Check which file tasks will stop


Open group file permissions. For example, removing read access also turns off draft editing and leaves file creation unchanged. Confirm to save. The dialog covers all groups the member has joined and counts unfinished tasks that will stop. Restoring read access leaves editing off until you enable it separately. Resend stopped tasks if needed.


![Check which file tasks will stop](images/v1-5-0-file-access.png)

Figure 43: Check the permission changes, group scope and affected task count.v1.5.0 · Demo data · Click to enlarge


#### File review and merge

Open a group file and use the comment action. Review the file and version before adding feedback. Inspect pending changes and risks before merging.

![Figure 4: File review and merge](images/v1-6-0-04-file-review.png)

Figure 4: File review and mergev1.6.0 candidate interface · synthetic demo data


#### Check what will be shared

Specify the pages or cells in your question. Review the prompt and choose text only or allow automatic selection for this message. Expand the file evidence in the reply to check the pages or values.

![Figure 6: Check what will be shared](images/06-file-scope.png)

Figure 6: Check what will be sharedv1.7.0 candidate interface · synthetic demo data


### 08 Email verification, friends and cross-device groups

Click + next to My Friends to see three routes. Email is not a public search field; share the full user code instead.

- Click the 未认证 (Unverified) badge, or 我的设置 → 账号与隐私 (My Settings → Account & Privacy). Enter the email and choose 发送验证码 (Send verification code). First verification creates an account.

- Check your inbox for an eight-digit code, enter it and confirm. Codes are valid for 10 minutes. Check spam, email spelling and network if missing; wait before resending and use the latest code.

- Go to My Settings → Account and privacy → Manage friend discovery. Set LAN and internet visibility separately. Appearing in the online list requires a verified email and internet visibility.

- Click + next to My Friends. Choose User code, LAN or Online users. Verify the nickname and code, then send a request. The other person can accept it in Received requests.

- Once friends, click their avatar for private chat. The group owner can open the roster → 添加成员 → 邀请好友 (Invite Friend), select the friend and confirm. The friend accepts, then each can add their own Mate and Agents.

- Quit the previous Mac app before upgrading. Stay on v1.4.0 on Windows. Older clients may miss outline edits, so share important decisions in group chat as well. Online status requires Server 1.5.0, already available on the official service.

- Before sharing an existing local group, check the sharing scope. Old local materials are not automatically all shared; newly shared content may be retained by authorized devices. Deleting a friend cannot remotely erase previously delivered copies.

![Actual email verification panel using a synthetic local account service. Enter the code here, never in chat.](images/guide-email.png)

Actual email verification panel using a synthetic local account service. Enter the code here, never in chat.1Email address2Send verification codev1.0.0 UI reference · click to enlarge

What to checkSuccess: the badge shows 已认证 (Verified), your friend is listed, and after accepting the group invitation their identity appears in its roster.


#### Fix a sign-in error in place


If you leave out the email domain or enter only six digits, the field receives focus and shows the error. Edit your address, request a new eight-digit code or continue offline.


![Fix a sign-in error in place](images/v1-5-0-account-email.png)

Figure 22: Find the hint beneath the field that needs attention.v1.5.0 · Demo data · Click to enlarge


#### Check your profile and visibility


Choose a preset avatar to see its unsaved state. On the account page, review both discovery settings. For example, open Manage discovery and enable only local visibility for office use.


![Check your profile and visibility](images/v1-5-0-account-visibility.png)

Figure 23: Compare both visibility settings and the management button.v1.5.0 · Demo data · Click to enlarge


#### Choose how to find a friend


Click the plus sign beside My friends. On the same office network, try Local network without an account. User code and Online users require a verified email. Tabs shorten or wrap in small windows. Open Manage friends and go back to keep your tab and search text. Closing the dialog while the directory loads now keeps it closed.


![Choose how to find a friend](images/v1-5-0-find-friends.png)

Figure 25: Locate the three tabs and Manage friends at the top right.v1.5.0 · Demo data · Click to enlarge


#### Correct a user code in place


Sign in from the User code tab to return to the lookup form. Entering only MH-1234 highlights the incomplete field so you can finish all three groups of four characters using 0–9 or A–F. Service errors appear separately. The recipient can act on a submitted request the next time they sign in.


![Correct a user code in place](images/v1-5-0-check-code.png)

Figure 26: Look below the code field for the warning and the incoming requests section.v1.5.0 · Demo data · Click to enlarge


#### Retry from the right person’s row


Search by name or code on the local network or online list. Each row tracks sending, pending, declined, expired and failed requests. If one request times out, retry it without disturbing the others. Use Reconnect for an existing friend whose connection dropped.


![Retry from the right person’s row](images/v1-5-0-request-retry.png)

Figure 27: Compare the status and retry actions on different rows.v1.5.0 · Demo data · Click to enlarge


#### Set local and internet visibility separately


Use Who can find me on each list. For example, enable local discovery only for office colleagues. With internet discovery off, you can still look up people and receive code-based requests. The online list shows lookup progress and the last refresh time, and removes stale entries.


![Set local and internet visibility separately](images/v1-5-0-online-list.png)

Figure 28: Find the last refresh time and visibility switch under Online users.v1.5.0 · Demo data · Click to enlarge


#### See what a signed-in device reports


Sign-in and account screens explain presence reporting. Signed-in devices report at startup and every 10 minutes. For example, hiding during a meeting removes you from other users’ online lists. The service administrator can still see your nickname, user code, visibility and last 20 heartbeats. Sign out to stop reporting and keep local data.


![See what a signed-in device reports](images/v1-5-0-account-presence.png)

Figure 29: Read the account notice about timing, administrator access and signing out.v1.5.0 · Demo data · Click to enlarge


#### Share your own code


In User code, copy your code to send it to a colleague without replacing the code you were typing. If clipboard access fails, the code is selected for manual copying.


![Share your own code](images/v1-5-0-share-code.png)

Figure 30: Find your own code and the copy status.v1.5.0 · Demo data · Click to enlarge


#### Distinguish disconnecting, removing, blocking and reporting


Open a person’s details in Manage friends. Disconnect temporarily, remove the friendship or block to hide their group messages too. When two people share a name, check the name and code before reporting.


![Distinguish disconnecting, removing, blocking and reporting](images/v1-5-0-manage-friend.png)

Figure 31: Compare connection, friendship and privacy actions.v1.5.0 · Demo data · Click to enlarge


#### Check what an invitation shares


Add a friend or find an online friend in the members panel. Before inviting Lin to a review group, check the roster, chat scope, group tasks and file history. First-time sharing disables the local invitation code. Private chats and local files stay local.


![Check what an invitation shares](images/v1-5-0-confirm-invite.png)

Figure 32: Read the sharing scope and first-invitation warning.v1.5.0 · Demo data · Click to enlarge


#### Preview an invitation before joining


Open the invitation to review the inviter, group name, size when invited and available chat history. A new-chat-only invitation says when visibility begins. Missing information on older invitations is labeled unavailable.


![Preview an invitation before joining](images/v1-5-0-group-invite.png)

Figure 33: Check the member count and visible history on the card.v1.5.0 · Demo data · Click to enlarge


#### Check what remains after account deletion


Open account deletion to review what will be removed, what stays local and what you must manage separately. For example, transfer group ownership first. You can return to the account screen before confirming permanent deletion.


![Check what remains after account deletion](images/v1-5-0-account-delete.png)

Figure 24: Read the three sections explaining the consequences.v1.5.0 · Demo data · Click to enlarge


#### Offline invitations

Open the friend request or group invitation inbox. Accept or decline. After accepting a group invite, wait for its owner to confirm membership. Invitations persist while the other person is offline.

![Figure 1: Offline invitations](images/v1-6-0-01-invitations.png)

Figure 1: Offline invitationsv1.6.0 candidate interface · synthetic demo data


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


#### Work through a backlog in batches


The host enables automatic processing in the group’s Memory tab. In Memory library → Global settings → Group collaboration, set the trigger separately from batch limits. Defaults are 16 messages and 8,000 characters, with up to 32 messages allowed. Saved limits are preserved. A backlog of 40 short messages can run as 16, 16 and 8 without waiting for a new trigger. Model budgets can reduce batches and daily limits still apply.


![Work through a backlog in batches](images/v1-5-0-memory-batch.png)

Figure 16: Compare the trigger with the message and character limits per batch.v1.5.0 · Demo data · Click to enlarge


#### See the current decision and its sources


Open a topic in group memory. If launch moves from Thursday to Friday, the combined view keeps the latest decision, open actions, up to three distinct recent summary excerpts and source links. Each model call uses the visible text of its batch. Your device combines verifiable results locally, keeping the original chat and avoiding a second pass over the full history.


![See the current decision and its sources](images/v1-5-0-memory-history.png)

Figure 17: Find the decision, open actions, prior excerpts and source links together.v1.5.0 · Demo data · Click to enlarge


#### Keep failures in the affected group


Temporary outages and invalid responses can trigger up to two retries, normally after 15 and 30 seconds. Invalid formats or oversized input reduce the batch size. Permission, credential and budget errors prompt immediately. Retries can incur charges. For example, an invalid key alerts only the host in that group’s chat. For a Mate or Agent host, its local owner handles the alert.


![Keep failures in the affected group](images/v1-5-0-memory-notice.png)

Figure 18: Find the group memory warning and View reason at the top of the chat.v1.5.0 · Demo data · Click to enlarge


#### Resume where processing stopped


Select View reason or open the group’s memory settings. The wider dialog puts the error, progress, assigned member and model together. Buttons wrap on small screens. If 32 messages are complete and 8 remain, fix the connection, then confirm and resume the remaining 8. This also works for batches halted in older versions. Pausing cancels queued retries.


![Resume where processing stopped](images/v1-5-0-memory-recovery.png)

Figure 19: Find the cause, progress, assigned member and resume button.v1.5.0 · Demo data · Click to enlarge


#### Check the scope before looking across groups


Open the one-time cross-group lookup in Memory library. Each member shows a count of accessible groups. To check “sign-off date,” choose a member, select groups and enter your question. Switching members keeps the question and clears the selection so you can choose from the new member’s groups.


![Check the scope before looking across groups](images/v1-5-0-memory-scope.png)

Figure 20: Check the group counts, selected groups and hint next to the lookup button.v1.5.0 · Demo data · Click to enlarge


#### Review notes and settings before leaving


Close an edited member note to save, resume or discard it. Unsaved notes stay out of answers. If you changed both group and app memory rules, the exit dialog counts edits by tab and lets you save them together. Member settings also show which rules follow global settings and which can revert to them.


![Review notes and settings before leaving](images/v1-5-0-memory-save.png)

Figure 21: Find the changes by tab and Save all settings in the exit dialog.v1.5.0 · Demo data · Click to enlarge


#### Count users and devices separately


As a service administrator, open Current online users from the overview and search by nickname or code. One account on two devices counts as one user and two devices. The overview also lists registrations and discoverable users. The open list refreshes every five seconds. Select a device for its start time, session duration, average heartbeat interval and last 20 reports. Current clients show a delay after 11 minutes and expire after 20 minutes without a heartbeat. Legacy discovery is labeled separately and expires after 10 seconds. Presence only indicates recent device activity.


![Count users and devices separately](images/v1-5-0-admin-devices.png)

Figure 46: Check the device rows, latest heartbeat and session duration in the demo dashboard.v1.5.0 · Server 1.5.0 demo dashboard · Click to enlarge


#### Memory evidence and task status

Open group memory, select a summary to amend, review the original message and speaker, then save. Check whether task lists have been read and what their scope covers.

![Figure 3: Memory evidence and task status](images/v1-6-0-03-memory-evidence.png)

Figure 3: Memory evidence and task statusv1.6.0 candidate interface · synthetic demo data


#### Trace a decision and follow up

Search group memory for the meeting date, expand the result and open the source message. With Lash enabled, use the reminder in chat to continue or postpone the discussion.

![Figure 5: Trace a decision and follow up](images/05-memory-follow-up.png)

Figure 5: Trace a decision and follow upv1.7.0 candidate interface · synthetic demo data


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


#### Retry without leaving the workspace


Startup now distinguishes an unavailable local service from a problem reading workspace data. Once the service is back, select Reopen workspace. The same action remains in the main window after you dismiss the dialog.


![Retry without leaving the workspace](images/v1-5-0-workspace-retry.png)

Figure 38: Find the explanation and Reopen workspace button.v1.5.0 · Demo data · Click to enlarge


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

#### Select work sessions and review results

In your Mate private chat, open CLI Work, choose an existing project and session, and explicitly request the task. Review the target group and result before publishing group work.

![Figure 7: Select work sessions and review results](images/v1-6-0-07-cli-work.png)

Figure 7: Select work sessions and review resultsv1.6.0 candidate interface · synthetic demo data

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

#### Install skills and approve MCP calls

Choose a skill source in the Plugin Library and open its details. Install in the library alone or explicitly assign members. Open MCP service details and review tool scope, arguments and authorization before calling.

![Figure 6: Install skills and approve MCP calls](images/v1-6-0-06-skills-mcp.png)

Figure 6: Install skills and approve MCP callsv1.6.0 candidate interface · synthetic demo data
