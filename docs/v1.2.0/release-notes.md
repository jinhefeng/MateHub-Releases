# MateHub v1.2.0

2026-12-21 · build 100 · macOS Apple silicon / Windows x64

## 中文

这一版让 Mate 更好地接上你自己的开发环境：已有 CLI 项目与会话可以在授权后继续工作；你原来积累的技能和 MCP 配置也可以在本地核对、导入与更新。首次使用者可以直接打开图文新手教程。

### Mate：找到原项目，再继续工作

进入 Mate 私聊 → 标题栏「CLI 工作会话」→ 开启 → 添加已有本机项目 → 选择原会话或明确新建。仅 Mate 有此能力，普通 Agent 保持原来的对话方式。恢复旧会话前请确认原 CLI 已经停止执行；明确指定项目，避免不同目录的同名会话混用。
![选择项目原会话 / Choose the original project session](images/mate-project-session.webp)

在确认提示中点击「确认工作」后才恢复已有会话。普通聊天不会自动变成项目操作。
![确认恢复已有会话 / Confirm work before resuming](images/mate-confirm-work.webp)

对支持群原生项目工作的运行器，主人可以单独授权本群和一个项目，群使用独立会话，与个人会话隔离。每次实际工作需主人确认；结果先核对，再明确发布到群中。外部应用不能直接使用此工作通道。
![本群单独授权 / Separate authorization for a group](images/mate-group-grant.webp)
![核对群工作结果 / Review a result before publishing to the group](images/mate-group-review.webp)

### 复用本机插件：六种 CLI 的技能和 MCP

「插件库」→「从本机 CLI 导入」，选择 Codex CLI、Claude Code、Antigravity CLI、Qwen Code、CodeBuddy Code 或 TRAE CLI，可指定现有项目。扫描不启动 CLI/MCP、不联网、不复制登录或密钥，仅探索可识别标准的技能和配置。
![六种 CLI 来源 / Six CLI import sources](images/cli-provider-picker.webp)

先看原文和资源，再安装技能、决定哪些成员可用；来源变化可再次扫描，查看差异后确认更新。不能直接运行依赖脚本或未知资源的技能，不会改动原 CLI 配置。
![技能安装预览 / Preview Skills before installation](images/cli-skill-review.webp)
![检查来源更新 / Review changes before updating a Skill](images/cli-skill-update.webp)

MCP 需要重新认证、核对工具并分配成员。原 CLI 的 token、OAuth、自定义请求头不会自动带进 MateHub。启动可信本机 MCP 程序或连接服务前，请核对地址与权限。
![MCP 更新与重授权 / MCP update and reauthorization](images/cli-mcp-reauthorize.webp)

### 模型连接的三层能力

模型连接现在分别展示普通私聊、群中外部 @、原生项目工具三层能力。私聊与群里的普通消息使用统一的模型运行器，群调用还需成员和群授权；原生工具是否可用取决于运行器本身和单独的工作授权。不能把一个层面的支持当成另一个层面已通过实测。
![模型连接三层能力（Qwen 示例） / Model connection capability layers (Qwen example)](images/cli-capability-layers.webp)

### 国内 CLI 与当前边界

新增 Qwen Code、CodeBuddy Code、TRAE CLI 的运行器入口及资产扫描。Qwen Code 和 CodeBuddy Code 提供受限文本聊天与已授权 Mate 私聊原生项目会话；TRAE CLI 当前只提供 Mate 私聊原生项目会话，普通聊天暂不可用。三个新增运行器的群原生项目工作尚未开放，需先验证供应商工具的隔离；普通群 @ 与原生项目工作是不同能力。国内运行器的图片输入尚未核验。模型和会话能力取决于本机安装版本、账号登录、实际支持协议和额度。部分 CLI 的原生插件/工具不会自动继承。DeepSeek Harness、未知插件格式、旧式 SSE MCP 和 TRAE IDE 私有插件不在本版导入覆盖内。
![国内运行器群原生项目暂未开放 / Native group work is currently unavailable for domestic runners](images/domestic-group-limit.webp)

### 使用和升级

- Mac 与 Windows 检测到新版本后，点击「查看更新与下载」将在默认浏览器打开 MateHub 官网对应版本的更新记录；顶部先看版本和两端安装包，下面查看中英文图文说明。更新检测仍验证官方 GitHub 发行元数据和安装包，不直接跳去 GitHub。

- 第一次打开时选择「打开图文教程」或「稍后再看」；之后仍可从设置进入教程。
![首次打开图文教程提示 / First-launch guide prompt](images/first-guide.webp)
- 群任务状态更明确：在线可发现不等于执行设备已连接。主窗区分「等待执行端连接」与任务排队，独立窗显示中性的「等待接单」；已入队且未超时、未撤权、未停止的任务能在重新连接后继续，不需重复点名。群设置的讨论层数区域对齐，适配紧凑窗口。离线好友/群邀请持久化不包含在本版。
![紧凑群设置（示例调整为 21 轮） / Compact group settings (test value 21 rounds)](images/group-depth-compact.webp)
- 截图来自本版候选真实界面的合成测试数据，作局部裁切；不含真实用户会话、令牌、个人信息。CLI 协议、授权、插件发现和 UI 测试采用合成运行器；各供应商真实账号、会员额度、安装版本兼容仍待实测，不承诺所有 CLI/模型组合可用。
- macOS Apple 芯片，macOS 13+，本地临时签名，未公证；系统可能阻止打开。Windows 10/11 x64 安装包未签名。仅从官方地址下载，按官网指导检查 SHA-256、完整解压，勿关闭系统安全保护。

## English

This release helps Mate work with your existing local CLI projects and sessions, with explicit authorization, and brings supported Skills and MCP configurations into your MateHub library. A first-launch prompt helps new users open the illustrated beginner guide.

### Work with your own projects and sessions

Open your Mate's private chat → CLI work session → enable → add an existing project → choose the original session or explicitly create a new one. This special work path is available to Mate, not ordinary Agents. Confirm that the original CLI client has stopped working before resuming; use an exact project to avoid selecting a similarly named session in another folder.

For runners that support native project work in a group, the owner can separately authorize one project for that group. A group uses an independent session, not a private session. Confirm each actual work request and review its result before explicitly posting it to the group. External apps cannot directly use this work path.

### Reuse local Skills and MCP

Open Plugin Library → Import from local CLI, then choose a source: Codex CLI, Claude Code, Antigravity CLI, Qwen Code, CodeBuddy Code or TRAE CLI. You may select an existing project. Discovery does not start the CLI/MCP, connect to the network or copy account credentials. Preview the Skill and its resources before installing and assigning it. Scan again and review changes before updating. Unknown or executable Skill dependencies are not executed automatically; original CLI files stay unchanged.

MCP setup requires fresh authentication, tool review and member assignment. Tokens, OAuth credentials and custom headers are not inherited. Verify trusted local processes and server addresses before allowing access.

### Three capability layers in model connections

Model settings distinguish normal private chat, external @ mentions in groups and native project tools. Ordinary private and group messages use the same model runner, while group calls still require member and group authorization. Native tools depend on the runner and separate project-work authorization. Support in one layer is not proof that another layer has been validated.

### Domestic CLI support and current limits

Qwen Code, CodeBuddy Code and TRAE CLI now have runner options and asset discovery. Qwen Code and CodeBuddy Code provide restricted text chat and authorized private Mate project sessions; normal TRAE CLI chat is not available yet, but its private Mate project session path is available. Native project work in groups is not available for these three new runners until vendor tool isolation has been verified. Ordinary group mentions and native project work are distinct capabilities. Image input for these runners has not been validated. CLI installation, sign-in, session protocol and quota depend on the provider; native plugins and tools are not automatically inherited. DeepSeek Harness, unknown plugin formats, legacy SSE MCP and proprietary TRAE IDE plugins are out of scope.

### Getting started, checks and upgrades

- On Mac and Windows, the update action opens the version's official MateHub website release section in your default browser, with both platform downloads at the top and bilingual illustrated notes below. Update detection still validates official GitHub release metadata and installer assets; it no longer opens GitHub directly.

- On first launch, choose Open illustrated guide or Later. You can reopen the guide from settings.
- Task status now distinguishes discoverable users from verified execution-device connections. The main window shows waiting for the execution device; detached windows show neutral waiting-for-acceptance status. Eligible queued tasks can continue after reconnecting without a duplicate mention. Topic depth settings align in compact group windows. Durable offline friend and group invitations are not part of this release.
- Screenshots are cropped actual candidate UI with synthetic test data, not personal chats or credentials. CLI protocol, authorization, import and UI checks use synthetic runners. Real vendor accounts, quotas and version compatibility remain unverified.
- Mac: Apple silicon with macOS 13+, ad hoc signature, not notarized; macOS may block launch. Windows 10/11 x64: unsigned package. Download from official links only, verify SHA-256, extract fully and do not disable system security protection.

### 下载与教程 / Download and guide

- [macOS Apple silicon](https://github.com/jinhefeng/MateHub-Releases/releases/download/v1.2.0/MateHub-macOS-arm64.zip)
- [Windows x64](https://github.com/jinhefeng/MateHub-Releases/releases/download/v1.2.0/MateHub-Windows-x64.zip)
- [Mac SHA256SUMS](https://github.com/jinhefeng/MateHub-Releases/releases/download/v1.2.0/SHA256SUMS) / [Windows SHA256SUMS](https://github.com/jinhefeng/MateHub-Releases/releases/download/v1.2.0/SHA256SUMS-Windows)
- [官网版本更新 / Official update list](https://matehub.dev/releases/)
- [官网 / Website](https://matehub.dev/)
- [新手图文教程 / Illustrated beginner guide](https://matehub.dev/guide/)
