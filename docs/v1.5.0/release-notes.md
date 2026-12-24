# MateHub v1.5.0

2026-12-24 · 文案送审日期 / Submitted for review · build 116 · 仅限 macOS（Apple 芯片）/ macOS only (Apple silicon)

## 中文

从 v1.4.0 升级后，你可以在群里列出问题，邀请成员轮流回答，把结论留在提纲里，再把完整答复转成工作稿。积压的群消息会分批整理，中断后可以接着处理。下文也按场景说明好友、模型和权限等变化。配图使用虚构的演示账号和对话。

### 1. 从提出问题到记下结论

**把问题列出来**

在群里输入 `#上线排期# 哪天上线？`，看到「发布话题」后按回车。按 Shift + 回车可以分行写多个问题。输入 `#上线` 可查找已有话题，或用 `/` 选「新增话题」。用表单发布时可选提醒对象，也可以勾选「请 Mate 完善」，让自己的 Mate 调用一次模型来整理标题、顺序和问题。

**图 1：** 看新话题的标题、分行提纲、「请 Mate 完善」和「提醒谁」。

![图 1 / Figure 1](images/topic-plan.png)

**离开再回来，接着聊同一项**

选中“谁来验收？”，后续消息会跟着这道题。收起提纲、切群或重启后都能接着聊。点输入框上方的「×」可退出。点击旧消息的话题标签可定位当时的问题，已移除的分项会打开修改历史。复制到其他群不会带过去原群的讨论关联。

**图 2：** 对照消息上的话题标签、提纲选中项和输入框上方的退出按钮。

![图 2 / Figure 2](images/topic-focus.png)

**让回答对准正在讨论的问题**

选中“怎么判断上线是否成功？”，再发“@所有人 大家怎么看”。参与回答的成员都会收到这道题。默认提示词引导大家直接作答。明确要求复查上一项、对引用作批注或分配不同职责时，成员会优先参考你的要求。实际回复仍受模型和原有自定义提示词影响。

**图 3：** 看当前问题和同一问题下不同成员的回复。

![图 3 / Figure 3](images/topic-replies.png)

**安排轮流发言，也能中途叫停**

点「轮流讨论」，选 2 至 12 位可参与的 Mate 或 Agent，设置轮数后点「开始讨论」，成员按列表顺序发言。默认三轮，实际可选轮数受群和成员的接力上限约束。两位成员谈两轮最多发言四次，也可能提前结束。发起人或有权限的管理者可「叫停」，之后可重新确认并「继续讨论」。收起面板、切群不会叫停，已发出的请求可能计费。

**图 4：** 看两位参与者的顺序、「最多轮数」和「开始讨论」。

![图 4 / Figure 4](images/topic-rotation.png)

**把讨论结果记在问题下面**

用「＋」补充问题，点「…」可编辑、排序、移除或暂缓一天。点「完成」，选择「已决定」「不再讨论」或「转为待办」。比如记下“周四由小林验收”，待办只记录负责人和下一步。完成后可以接着聊下一项，有未发草稿时会保留文字并提醒重新选题。全部处理完可关闭话题，也能从已关闭列表重开。

**图 5：** 看「完成分项」里的处置方式和填写结论的位置。

![图 5 / Figure 5](images/topic-result.png)

**和成员一起改提纲，改错可以恢复**

Mate 和 Agent 可在群聊中发起提纲，也能按讨论结果更新关联的话题。比如请成员“把上线日改成周五”，点「历史与原文」核对谁在何时改了什么、回到原消息或恢复旧版。恢复操作也会记入历史。多人同时改动时，过期操作会提示未生效。模型能否完成修改取决于实际返回。

**图 6：** 看修改历史里的操作人、时间、「原文」和「恢复此版本」。

![图 6 / Figure 6](images/topic-history.png)

**记得回来处理没聊完的问题**

主持人开启群记忆整理，并把自己已启用的 Mate 加入群。整理完成后，Mate 可在原群提醒继续未完的问题，或询问是否关闭已完成的提纲。比如上线日已定，验收人未定，点提醒里的话题就能接着讨论。同一状态只提醒一次，也能暂缓一天。清空群记忆仍保留提纲。

**图 7：** 看原群提醒里的话题名称和待讨论问题。

![图 7 / Figure 7](images/topic-reminder.png)

### 2. 在群里提问、引用和分工

**让全群参与，或只请指定成员回答**

输入 `@` 或点击点名按钮，候选按所有人、Mate、Agent、真人排列，也能按名字筛选。用 `/` 也能找到「所有人」。例如发“@所有人 各提一个上线风险”，发送后直接邀请符合条件的成员各自回答，可能产生多次模型费用。只想通知大家时，发普通消息即可。

**图 8：** 看「所有人」在点名列表中的位置和后面的成员顺序。

![图 8 / Figure 8](images/mention-all.png)

**引用整条消息时可以改收件人**

在普通群聊里引用另一位群成员的整条消息，输入框会带上可删除的点名，并保留正在写的文字。比如引用小林的计划后，删掉自动点名即可只带原话。选段、批注、私聊和已进入的话题讨论都不会自动点名作者。

**图 9：** 看引用卡片和输入框里可以删除的作者名。

![图 9 / Figure 9](images/quote-recipient.png)

**接力讨论时直接点正文中的人名**

Mate 或 Agent 写“@测试经理 请补充用例”时，已确认的点名在原句里就能点开名片。旧回复末尾分开的点名也会就近显示。提到两个人时，接力规则仍可只选一人发言。普通文字和引文中的名字不会额外派发任务。

**图 10：** 看回复正文中的成员名和点开后的名片。

![图 10 / Figure 10](images/inline-member.png)

**群发附件前核对谁能读取**

例如把验收表发给“@所有人”核对，发送前会列出需要读取附件的助手。授权必须覆盖本次所有实际接收者，也只针对这条消息。若有助手无法读取，可返回调整，或选「仅发送到会话」保留附件，群成员仍可查看，模型不会被调用。

**图 11：** 看附件不可用的原因、「返回调整」和「仅发送到会话」。

![图 11 / Figure 11](images/attachment-options.png)

### 3. 配置助手，接收短答和完整文档

**创建助手时分清公开资料和私有设置**

新建 Agent 时，昵称、对外描述和擅长领域用于名片，职责和模型配置仅自己可见，头像只在本机显示。点「更换头像」展开选项。中途去添加连接再回来，已填内容会保留。退出前可以继续填写或放弃。新建时默认勾选多任务委派和自动汇总，可能多次计费。只需独立校对时可取消勾选，已有成员保留原设置。

**图 12：** 看「工作设置」下的委派复选框和费用提示。

![图 12 / Figure 12](images/agent-delegation.png)

**让值班助手简答，让评审助手详答**

在成员的「工作设置 → 沟通风格」中，选简短、标准或详细，聊天正文上限分别为 120、240、480 字。比如值班时只看结论，评审时多看条件和风险。旧成员默认标准，保存后从下次调用起生效，文件正文不受这一长度限制。

**图 13：** 看「沟通风格」中选中的长度和下方的示例。

![图 13 / Figure 13](images/reply-style.png)

**一条消息拿到摘要和全文**

群聊点名成员或打开私聊，输入 `/` 选「生成文档」，再写“请起草周五上线预案”。超长普通回复默认也会附上 Markdown 全文，可明确要求不另存。模型输出被截断时会提示内容不完整。本机 CLI 工作会话的结果过大时，会提示回原会话查看全文。私聊文档留在原会话，引用给模型时仍需授权。

**图 14：** 看聊天里的简短答复和可打开的 Markdown 文件。

![图 14 / Figure 14](images/chat-document.png)

**从聊天文档继续协作**

点文件名，或从「文件 → 聊天文档」找回上线预案。可下载、引用、跳回原消息。在群聊中点「转为工作稿」，确认保存位置和文件名后，按项目权限修改。原消息附件保持原样，群文件里的工作稿对群成员可见。

**图 15：** 看文档预览中的「转为工作稿」「原消息」和「引用文档」。

![图 15 / Figure 15](images/document-preview.png)

### 4. 整理群记忆，找回依据

**把积压的消息分批处理**

主持人在本群「记忆」开启自动整理。在「记忆库 → 全局设置 → 群聊协作」可分别设置何时开始、每批多少条和多少字。默认每批最多 16 条、8,000 字，最多可设 32 条，已保存的自定义值会保留。例如 40 条短消息可按 16、16、8 条处理，最后 8 条无需另等触发。模型预算不足时会缩小批次，连续处理仍受每日用量限制。

**图 16：** 对照触发条件和每批消息数、字数上限。

![图 16 / Figure 16](images/memory-batch.png)

**同一议题看最新结论，也能查到原话**

打开群记忆中的一个议题。比如上线日期从周四改到周五，整理结果会合并显示最新结论、未完成事项、最近三条不同的历史摘要摘录和原文链接。每批只处理当前可见原文，之后在本机合并可核验的结果，保留原聊天，无需再把整段历史交给模型。

**图 17：** 看同一议题下的结论、待办、历史摘录和原文入口。

![图 17 / Figure 17](images/memory-history.png)

**整理失败后只在出错群处理**

服务暂时不可用、格式错误等情况最多自动重试两次，默认分别等 15 秒和 30 秒。格式错误或内容过长会缩小批次。权限、凭据、预算等问题会直接提示。重试可能计费。比如某群的整理成员使用的密钥已失效，只有主持人在该群「对话」顶部看到提醒。若主持人是 Mate 或 Agent，由它的本机主人处理。

**图 18：** 看群名下的「本群记忆整理失败」和「查看原因」。

![图 18 / Figure 18](images/memory-notice.png)

**核对进度后从未完成的消息继续**

点「查看原因」或本群「记忆 → 整理设置」。加宽的窗口把错误、已整理和待整理条数、整理成员与模型放在一起，窄窗按钮会换行。比如已完成 32 条，还有 8 条，修好连接后点「确认并继续」并确认调用，只补剩余部分。旧版停住的批次也能这样恢复。暂停会取消排队的重试。

**图 19：** 看失败原因、进度、整理成员和「确认并继续」。

![图 19 / Figure 19](images/memory-recovery.png)

**跨群查阅前看清可选范围**

打开记忆库的「本次跨群查阅」，先看每位成员可查多少个群。比如查“验收日期”，选定成员、勾选群并填写问题后才可提交。中途换成员，问题保留，已勾选的群会清空，需按新成员的权限重选。

**图 20：** 看成员旁的群数、勾选项和「查阅所选群」旁的提示。

![图 20 / Figure 20](images/memory-scope.png)

**离开笔记和设置前确认改动**

编辑成员笔记后关闭窗口，可以保存、返回编辑或放弃，未保存的笔记不会参与回答。比如同时改了群聊和应用记忆规则，离开时会按页签列出修改数，可一次保存。成员设置里还能分清哪些规则跟随全局、哪些可以恢复继承。

**图 21：** 看「记忆设置尚未保存」中的页签清单和「保存全部设置」。

![图 21 / Figure 21](images/memory-save.png)

### 5. 登录和管理自己的资料

**在出错的位置改邮箱和验证码**

例如漏写邮箱域名或只输入六位验证码，错误会显示在对应输入框旁，光标回到出错位置。可直接改邮箱、重新发送八位验证码，也可返回单机使用。

**图 22：** 看邮箱或验证码输入框下的具体提示。

![图 22 / Figure 22](images/account-email.png)

**查看自己的头像和可见范围**

在个人资料中选择预设造型，头像会提示「待保存」。在账号页的「好友发现」里，可一起查看局域网和互联网的可见状态。例如只想让同事在办公室找到你，点「管理好友发现」，只开局域网即可。

**图 23：** 对照两种可见状态和「管理好友发现」入口。

![图 23 / Figure 23](images/account-visibility.png)

**删除账号前核对保留范围**

进入账号删除页，先看将删除什么、哪些资料留在本机、哪些共享需要另行处理。例如要交接群管理权，请先完成交接。输入验证码后仍可点「返回账号」，确认永久删除后无法恢复。

**图 24：** 看删除说明的三个分区。

![图 24 / Figure 24](images/account-delete.png)

### 6. 添加好友，控制谁能找到你

**选合适的查找方式**

点「我的好友」旁的「＋」，可在「用户码查找」「局域网」「在线用户」间切换。在办公室同一网段找同事可直接选局域网，另两种方式需验证邮箱。窄窗会缩短标签或分行。打开右上角「好友管理」再返回，仍在原来的页签，已输入的搜索词也会保留。管理页还在加载时关掉窗口，加载完成后也不会重新弹出。

**图 25：** 看三种查找方式和右上角的「好友管理」。

![图 25 / Figure 25](images/find-friends.png)

**查找不到用户时知道该改哪里**

在「用户码查找」中登录后可接着查找。比如只输入 `MH-1234`，缺失提示会出现在输入框下方，可直接补齐三组四位字符，只能用 0–9 或 A–F。服务暂时不可用会单独提示。发送成功后，对方可在下次登录时处理申请。

**图 26：** 看输入框下方的用户码提示和「收到的申请」。

![图 26 / Figure 26](images/check-code.png)

**好友申请失败时只重试这一位**

在局域网或在线名单里按昵称或用户码搜索。申请发送中、已提交、被婉拒、过期或失败，状态都跟着对应的人。比如一位同事的申请超时，直接点他旁边的「重新申请」，其他人的状态不变。已有好友断线时可点「重新连接」。

**图 27：** 看同一名单中不同人的状态和重试按钮。

![图 27 / Figure 27](images/request-retry.png)

**分开设置局域网和互联网可见性**

两个名单各有「谁能发现我」。例如想让办公室同事找到你，可以只开启局域网可见性。关闭互联网可见性后仍可主动找人、接收用户码申请。在线名单会显示查询进度和最近更新时间，过期记录会移除。

**图 28：** 看「在线用户」页的「名单更新于」和「谁能发现我」。

![图 28 / Figure 28](images/online-list.png)

**知道登录后会报告哪些信息**

登录时和账号页会说明设备在线状态。设备启动并登录后立即上报，之后每 10 分钟一次。比如开会时隐藏自己，其他用户的在线名单里看不到你，服务管理员仍可查看昵称、用户码、可见性和最近 20 次心跳。退出登录停止上报，本机资料保留。

**图 29：** 看账号页关于上报间隔、管理员可见范围和退出登录的说明。

![图 29 / Figure 29](images/account-presence.png)

### 7. 管理好友，邀请对方入群

**把自己的用户码发给对方**

在「用户码查找」里点「复制我的用户码」。例如和同事互加好友时，可以保留正在输入的对方用户码，复制自己的码发给同事。系统无法写入剪贴板时会选中内容方便手动复制。

**图 30：** 看「我的用户码」和复制结果提示。

![图 30 / Figure 30](images/share-code.png)

**分清断开、删除、拉黑和举报**

从「好友管理」打开某人的详情。临时离线可只断开，删除后需要重新添加，拉黑还会隐藏对方的群消息。举报前可核对昵称和用户码，避免选错同名好友。

**图 31：** 看连接管理、好友关系和安全与隐私三组选项。

![图 31 / Figure 31](images/manage-friend.png)

**发邀请前确认将共享的内容**

从群成员面板添加好友或搜索在线好友。比如首次邀请小林加入评审群，先核对成员、聊天范围、群任务和群文件历史。首次共享后本机邀请码会失效，私聊和本机文件仍留在本机。

**图 32：** 看「确认邀请」里的共享范围和首次邀请提示。

![图 32 / Figure 32](images/confirm-invite.png)

**收到邀请先看群信息**

打开入群邀请，查看邀请人、群名、邀请时的成员数，以及能否看到已共享的历史聊天。例如只分享新聊天的群，会明确显示从这次邀请开始。旧邀请缺少的资料标为「未提供」。

**图 33：** 看邀请卡片里的成员数和可见聊天范围。

![图 33 / Figure 33](images/group-invite.png)

**按身份查找群管理人**

打开「群信息」查看群主、主持人、自己的身份和群文件审核人。比如需要改群记忆设置时，可以找到主持人。只有群主能看见删除群聊入口。

**图 34：** 看身份和权限列表中的群主、主持人和审核人。

![图 34 / Figure 34](images/group-roles.png)

### 8. 在桌面上处理未读消息和后台任务

**分清未读消息、好友申请和入群邀请**

看侧栏就能分清要处理什么。「我的好友」旁是待处理申请数，私聊未读跟在好友名旁。「主题群组」汇总群未读，折叠后仍可见，入群邀请单独标「邀」。比如有 3 条群消息和 1 份邀请，会分别显示 3 和「邀 1」。超过 99 时悬停可看实际数量。

**图 35：** 对照两个分组标题旁的数字和「邀」标记。

![图 35 / Figure 35](images/sidebar-counts.png)

**在小窗口边查边写**

在群里写到一半时打开搜索、成员或话题面板，输入区仍可用，已插入的文件和草稿会保留。窗口很窄时，文件和全员点名移到「更多」，提纲移到聊天上方。长按回车只触发一次发送。

**图 36：** 看窄窗口中面板下方的草稿、「更多」和发送按钮。

![图 36 / Figure 36](images/narrow-chat.png)

**看本机助手是否还在工作**

请本机 Mate 或 Agent 整理报告，开始执行后，侧栏和 Mac 菜单栏会显示 Mate 打字。关上主窗口仍可查看。多个任务都结束后图标恢复，排队或只同步消息时不会播放，开启系统减弱动态效果时使用静态提示。

**图 37：** 看侧栏中正在打字的 Mate。

![图 37 / Figure 37](images/mate-typing.png)

**工作区打不开时可以重试**

启动时若连不上本机服务，或暂时读不到资料，界面会分别说明原因。比如服务刚刚恢复，点「重新打开工作区」即可。关掉弹窗后，主窗口仍保留重试入口。

**图 38：** 看工作区里的错误说明和「重新打开工作区」。

![图 38 / Figure 38](images/workspace-retry.png)

### 9. 调整提示词和模型连接

**修改多条提示词时逐条检查**

在「提示词工程 → 群组聊天」里可以预览或修改「日常聊天与开放讨论」和「当前讨论问题」。比如同时调整讨论方式和任务总结，关闭或切换范围前会列出未保存项。多条可以逐条检查，单条可以保存并离开。变量有误时保留原文供修改。

**图 39：** 看未保存提示词的分类、名称和「逐条检查」。

![图 39 / Figure 39](images/prompt-review.png)

**查看模型连接最近一次成功对话**

编辑模型连接时，可分别看到未验证、未登录、已获取模型列表、最近对话成功时间和连接错误。比如列表加载成功但对话失败，可按提示重试、重新检测登录或手填模型 ID。展开「三层执行能力」能分别核对私聊、群聊普通回复和原生工作能力。

**图 40：** 看连接状态、最近成功时间和展开后的三项能力。

![图 40 / Figure 40](images/model-status.png)

**换模型前先看影响范围**

展开「使用范围」查看哪些成员、群记忆和应用共用这条连接。例如只改连接名称不会打断请求，更换模型、地址或凭据则会列出影响，确认后停止相关未完成请求，从新消息开始。原地更改服务地址或凭据时，相关应用需重新核对服务。

**图 41：** 看受影响的对象和「保存并中断相关请求」。

![图 41 / Figure 41](images/model-impact.png)

### 10. 决定成员、插件和外部应用可以做什么

**确认群友和应用能否使用本机 CLI**

在桌面主窗口「我的设置 → 后台设置 → 模型调用」查看「阻止群友和外部应用使用本机 CLI」。默认开启。比如你自己发起的团队任务仍可使用 CLI。关闭前会提醒账号用量，只有已获授权的外部请求才可使用。切换只影响当前工作区，会取消相关未完成的外部请求，已经产生的用量仍会计入。

**图 42：** 看「模型调用」下方的开关和当前工作区的限制说明。

![图 42 / Figure 42](images/cli-access.png)

**修改群文件权限前看清会中断哪些任务**

在插件与权限中打开群文件设置。比如关闭某个成员的读取权限，修改工作稿也会关闭，新建文件权限保持原样。确认后自动保存。确认框会说明这项修改涉及该成员参加的所有群，以及将停止多少项任务。重新打开读取后，需要单独开启修改权限，已停止的任务需要重发。

**图 43：** 看权限变更清单、适用范围和受影响的任务数。

![图 43 / Figure 43](images/file-access.png)

**启用 MCP 自动调用前核对具体工具**

添加或修改 MCP 服务时，选择可自动调用的成员，展开工具清单再确认。例如订单服务同时提供查询和写入工具，若需要逐次核对，可选「保留每次确认」。自动调用可能写入数据，群回复全群可见，外部应用仍需另行授权。

**图 44：** 看服务名、获准成员、工具数量和「保留每次确认」。

![图 44 / Figure 44](images/mcp-automatic.png)

**确认协作 Agent 加入应用后能否被调用**

打开外部应用的协作 Agent 列表。比如新加入的校对助手显示「调用暂停」，可查看原因并点「设置调用方式」，核对直接调用和接受委派的状态。从新建应用跳到名片前，还会提醒先保存只显示一次的密钥。

**图 45：** 看协作 Agent 旁的调用状态、暂停原因和「设置调用方式」。

![图 45 / Figure 45](images/app-agents.png)

### 11. 管理服务，核对在线人数

**区分在线人数和设备数**

服务管理员登录「服务概览」，点「当前在线用户」，按昵称或用户码搜索。例如同一账号同时登录两台设备，统计为 1 人、2 台设备。概览还单列注册人数和允许被发现的人数。列表打开时每 5 秒刷新，点设备可查看上线时间、连续在线时长、平均心跳间隔和最近 20 次记录。新版设备断网后，距上次心跳超过 11 分钟会标记延迟，满 20 分钟后移出。旧版发现信号单独标记，10 秒未更新即移出。在线只代表近期收到设备信号。

**图 46：** 看演示后台里的设备行、最近心跳和连续在线时长。

![图 46 / Figure 46](images/admin-devices.png)

### 升级与下载

本次仅发布 Apple 芯片 Mac 版。升级前请完全退出旧版。Windows 用户请继续使用 v1.4.0。与旧版成员协作时，提纲的新改动可能无法同步，建议在群消息中同步重要结论。在线状态功能需要 Server 1.5.0，官方服务已升级。

- [下载 macOS 版（Apple 芯片）](https://github.com/jinhefeng/MateHub-Releases/releases/download/v1.5.0/MateHub-macOS-arm64.zip)
- [图文手册](https://matehub.dev/guide/) · [官网](https://matehub.dev/) · [版本更新](https://matehub.dev/releases/)
- macOS 版采用临时签名，未公证。请核对官方下载来源和 SHA-256 校验值。

## English

Since v1.4.0, you can take a group discussion from an open question to a recorded decision, turn an answer into a shared draft and resume group memory processing after an interruption. The sections below also cover finding friends, model connections and permissions. Screenshots use fictional demo accounts and conversations.

### 1. Running a discussion from the first question to a decision

**Start with a list of questions**

Type `#Launch schedule# Which day should we launch?` in a group. Press Enter at the publish prompt or Shift + Enter to add lines. Type `#Launch` to find a topic or use `/` to add one. Choose whom to remind. Optionally ask your Mate to review the outline in one model call, refining the title, order and questions.

**Figure 1:** Check the title, questions, Mate review option and reminder recipient.

![图 1 / Figure 1](images/topic-plan.png)

**Pick up where you left off**

Select “Who signs off?” to keep follow-up messages together, even after closing the outline, switching groups or restarting. Select × above the composer to leave. Click a past message’s label to revisit its original question or see history if the question was removed. Pasting into another group leaves the original topic link behind.

**Figure 2:** Compare the label, selected question and exit button above the composer.

![图 2 / Figure 2](images/topic-focus.png)

**Focus replies on the selected question**

Select “How will we know the launch succeeded?” and ask “@Everyone what do you think?” Responding members receive that question. Default prompts encourage direct answers and prioritize explicit requests to revisit a previous item, address an annotation or split the work. Models and custom prompts can affect results.

**Figure 3:** Compare the selected question with the replies from different members.

![图 3 / Figure 3](images/topic-replies.png)

**Take turns and stop when ready**

Choose Take turns and select 2–12 eligible Mates or Agents. Set the round limit and start the discussion. Members speak in list order. The default is three rounds, subject to group and member limits. Two members over two rounds can give up to four replies. The discussion may finish early. Initiators and authorized managers can stop it and confirm a new run later. Switching groups or hiding the panel leaves it running. Submitted calls may incur charges.

**Figure 4:** Check the participant order, round limit and Start discussion button.

![图 4 / Figure 4](images/topic-rotation.png)

**Record the outcome under each question**

Add questions and use the item menu to edit, reorder, remove or defer them for a day. Select Complete to record a decision, drop the question or mark a follow-up such as “Lin checks the build on Thursday.” A follow-up records the owner and next step only. Chat advances to the next question, preserving unsent text for review. Close a finished topic or reopen it from the closed list.

**Figure 5:** Find the outcome selector and the space for a decision.

![图 5 / Figure 5](images/topic-result.png)

**Edit together and restore an earlier outline**

Mates and Agents can propose outlines and update the topic being discussed, depending on model output. Ask a member to change the launch to Friday. Open History and source to see who changed what and when, revisit the original message or restore a version. Restores create a new entry. Conflicting edits based on an older version are flagged.

**Figure 6:** Find the author, timestamp, source link and restore action.

![图 6 / Figure 6](images/topic-history.png)

**Return to open questions**

The host can enable group memory and add their active Mate. After processing, Mate can remind the group about unfinished questions or suggest closing a completed outline. If the date is set but the reviewer is missing, follow the reminder back. Each unchanged state prompts once. You can defer a day. Clearing group memory preserves outlines.

**Figure 7:** Look for the topic link and the open question in the group reminder.

![图 7 / Figure 7](images/topic-reminder.png)

### 2. Asking questions, quoting and assigning work

**Invite the group or select a few people**

Type `@` or use the mention button. Everyone comes first, followed by Mates, Agents and people. Filter by name or find Everyone under `/`. Sending “@Everyone suggest one launch risk each” directly invites eligible members to respond and can incur multiple model charges. For a simple announcement, send plain text.

**Figure 8:** Check the position of Everyone and the order of members below it.

![图 8 / Figure 8](images/mention-all.png)

**Edit who gets mentioned when quoting**

Quote a whole message from another member in regular group chat. The composer adds an editable mention and keeps your draft. For example, remove Lin’s mention to keep just the quote. Selections, annotations, private chats and active topic discussions do not add the author automatically.

**Figure 9:** Find the quoted message and removable author mention in the composer.

![图 9 / Figure 9](images/quote-recipient.png)

**Follow handoffs from the message itself**

When an Agent writes “@QA please add test cases,” click the confirmed name in the sentence to open its profile. Older mentions are also displayed inline where possible. The relay may choose one of two nominees. Names in plain text or quotes do not add recipients.

**Figure 10:** Find the linked name in the reply and the profile it opens.

![图 10 / Figure 10](images/inline-member.png)

**Check the readers of a group attachment**

For example, mention Everyone with a checklist. Check the named assistants before sending. Consent must cover every model recipient and applies only to that message. If an assistant cannot read the file, adjust your selection or send to chat only. People in the group can still see the file and no model is called.

**Figure 11:** Check the reason and the options to go back or send to chat only.

![图 11 / Figure 11](images/attachment-options.png)

### 3. Setting up assistants and working with long answers

**Separate public details from private settings**

When creating an Agent, its name, description and specialties go on its profile. Its role and model settings stay private and its avatar stays local. Expand the avatar picker or add a connection without losing the draft. You can resume or discard it on exit. Delegation and automatic summaries default on for new Agents and may incur multiple charges. Clear the option for a solo proofreader. Existing Agents keep their settings.

**Figure 12:** Find Work settings, the delegation checkbox and cost notice.

![图 12 / Figure 12](images/agent-delegation.png)

**Choose the right length for each assistant**

In Work settings, choose Brief, Standard or Detailed under Communication style. Chat text is capped at 120, 240 or 480 characters. Use Brief for on-call updates and Detailed for review risks. Existing members default to Standard. Changes apply to the next call. File contents are independent of this limit.

**Figure 13:** Read the selected length and its example.

![图 13 / Figure 13](images/reply-style.png)

**Get a short reply and the full document**

Mention a member in a group or open a private chat. Type `/`, choose Generate document and ask for a Friday launch plan. Long answers also include the full Markdown file by default unless you ask to skip it. Truncated output is flagged. Oversized local CLI results point you back to the original work session. Private documents stay in their conversation and require permission to share with a model.

**Figure 14:** Look for the short answer and the Markdown file.

![图 14 / Figure 14](images/chat-document.png)

**Turn an answer into a working draft**

Open the filename or find the plan under Files → Chat documents. Download it, quote it or jump to the original message. In a group, select Create working draft, check the destination and choose a filename. Project permissions still apply. The original attachment stays intact. Drafts in group files are visible to the group.

**Figure 15:** Locate the draft, source and quote actions in the document preview.

![图 15 / Figure 15](images/document-preview.png)

### 4. Processing group memory and checking sources

**Work through a backlog in batches**

The host enables automatic processing in the group’s Memory tab. In Memory library → Global settings → Group collaboration, set the trigger separately from batch limits. Defaults are 16 messages and 8,000 characters, with up to 32 messages allowed. Saved limits are preserved. A backlog of 40 short messages can run as 16, 16 and 8 without waiting for a new trigger. Model budgets can reduce batches and daily limits still apply.

**Figure 16:** Compare the trigger with the message and character limits per batch.

![图 16 / Figure 16](images/memory-batch.png)

**See the current decision and its sources**

Open a topic in group memory. If launch moves from Thursday to Friday, the combined view keeps the latest decision, open actions, up to three distinct recent summary excerpts and source links. Each model call uses the visible text of its batch. Your device combines verifiable results locally, keeping the original chat and avoiding a second pass over the full history.

**Figure 17:** Find the decision, open actions, prior excerpts and source links together.

![图 17 / Figure 17](images/memory-history.png)

**Keep failures in the affected group**

Temporary outages and invalid responses can trigger up to two retries, normally after 15 and 30 seconds. Invalid formats or oversized input reduce the batch size. Permission, credential and budget errors prompt immediately. Retries can incur charges. For example, an invalid key alerts only the host in that group’s chat. For a Mate or Agent host, its local owner handles the alert.

**Figure 18:** Find the group memory warning and View reason at the top of the chat.

![图 18 / Figure 18](images/memory-notice.png)

**Resume where processing stopped**

Select View reason or open the group’s memory settings. The wider dialog puts the error, progress, assigned member and model together. Buttons wrap on small screens. If 32 messages are complete and 8 remain, fix the connection, then confirm and resume the remaining 8. This also works for batches halted in older versions. Pausing cancels queued retries.

**Figure 19:** Find the cause, progress, assigned member and resume button.

![图 19 / Figure 19](images/memory-recovery.png)

**Check the scope before looking across groups**

Open the one-time cross-group lookup in Memory library. Each member shows a count of accessible groups. To check “sign-off date,” choose a member, select groups and enter your question. Switching members keeps the question and clears the selection so you can choose from the new member’s groups.

**Figure 20:** Check the group counts, selected groups and hint next to the lookup button.

![图 20 / Figure 20](images/memory-scope.png)

**Review notes and settings before leaving**

Close an edited member note to save, resume or discard it. Unsaved notes stay out of answers. If you changed both group and app memory rules, the exit dialog counts edits by tab and lets you save them together. Member settings also show which rules follow global settings and which can revert to them.

**Figure 21:** Find the changes by tab and Save all settings in the exit dialog.

![图 21 / Figure 21](images/memory-save.png)

### 5. Signing in and managing your profile

**Fix a sign-in error in place**

If you leave out the email domain or enter only six digits, the field receives focus and shows the error. Edit your address, request a new eight-digit code or continue offline.

**Figure 22:** Find the hint beneath the field that needs attention.

![图 22 / Figure 22](images/account-email.png)

**Check your profile and visibility**

Choose a preset avatar to see its unsaved state. On the account page, review both discovery settings. For example, open Manage discovery and enable only local visibility for office use.

**Figure 23:** Compare both visibility settings and the management button.

![图 23 / Figure 23](images/account-visibility.png)

**Check what remains after account deletion**

Open account deletion to review what will be removed, what stays local and what you must manage separately. For example, transfer group ownership first. You can return to the account screen before confirming permanent deletion.

**Figure 24:** Read the three sections explaining the consequences.

![图 24 / Figure 24](images/account-delete.png)

### 6. Finding people and managing visibility

**Choose how to find a friend**

Click the plus sign beside My friends. On the same office network, try Local network without an account. User code and Online users require a verified email. Tabs shorten or wrap in small windows. Open Manage friends and go back to keep your tab and search text. Closing the dialog while the directory loads now keeps it closed.

**Figure 25:** Locate the three tabs and Manage friends at the top right.

![图 25 / Figure 25](images/find-friends.png)

**Correct a user code in place**

Sign in from the User code tab to return to the lookup form. Entering only `MH-1234` highlights the incomplete field so you can finish all three groups of four characters using 0–9 or A–F. Service errors appear separately. The recipient can act on a submitted request the next time they sign in.

**Figure 26:** Look below the code field for the warning and the incoming requests section.

![图 26 / Figure 26](images/check-code.png)

**Retry from the right person’s row**

Search by name or code on the local network or online list. Each row tracks sending, pending, declined, expired and failed requests. If one request times out, retry it without disturbing the others. Use Reconnect for an existing friend whose connection dropped.

**Figure 27:** Compare the status and retry actions on different rows.

![图 27 / Figure 27](images/request-retry.png)

**Set local and internet visibility separately**

Use Who can find me on each list. For example, enable local discovery only for office colleagues. With internet discovery off, you can still look up people and receive code-based requests. The online list shows lookup progress and the last refresh time, and removes stale entries.

**Figure 28:** Find the last refresh time and visibility switch under Online users.

![图 28 / Figure 28](images/online-list.png)

**See what a signed-in device reports**

Sign-in and account screens explain presence reporting. Signed-in devices report at startup and every 10 minutes. For example, hiding during a meeting removes you from other users’ online lists. The service administrator can still see your nickname, user code, visibility and last 20 heartbeats. Sign out to stop reporting and keep local data.

**Figure 29:** Read the account notice about timing, administrator access and signing out.

![图 29 / Figure 29](images/account-presence.png)

### 7. Managing friendships and group invitations

**Share your own code**

In User code, copy your code to send it to a colleague without replacing the code you were typing. If clipboard access fails, the code is selected for manual copying.

**Figure 30:** Find your own code and the copy status.

![图 30 / Figure 30](images/share-code.png)

**Distinguish disconnecting, removing, blocking and reporting**

Open a person’s details in Manage friends. Disconnect temporarily, remove the friendship or block to hide their group messages too. When two people share a name, check the name and code before reporting.

**Figure 31:** Compare connection, friendship and privacy actions.

![图 31 / Figure 31](images/manage-friend.png)

**Check what an invitation shares**

Add a friend or find an online friend in the members panel. Before inviting Lin to a review group, check the roster, chat scope, group tasks and file history. First-time sharing disables the local invitation code. Private chats and local files stay local.

**Figure 32:** Read the sharing scope and first-invitation warning.

![图 32 / Figure 32](images/confirm-invite.png)

**Preview an invitation before joining**

Open the invitation to review the inviter, group name, size when invited and available chat history. A new-chat-only invitation says when visibility begins. Missing information on older invitations is labeled unavailable.

**Figure 33:** Check the member count and visible history on the card.

![图 33 / Figure 33](images/group-invite.png)

**Find the right group contact**

Open group information to check the owner, host, your role and the file reviewer. For example, find the host to discuss memory settings. Only owners see the option to delete the group.

**Figure 34:** Identify the owner, host and reviewer in the role list.

![图 34 / Figure 34](images/group-roles.png)

### 8. Opening your workspace and catching up

**Tell unread chats from pending requests**

Check the sidebar. My friends counts pending requests, with unread private messages beside each friend. Groups totals unread group messages even when collapsed. Three messages and one invitation appear as separate counts. Hover over 99+ for the exact total.

**Figure 35:** Compare the two section counters and the separate invitation badge.

![图 35 / Figure 35](images/sidebar-counts.png)

**Keep writing in a narrow window**

Open search, members or topics while drafting a message. The composer stays available with your text and inserted files intact. In a narrow window, file and Everyone actions move under More and the outline sits above chat. Holding Enter no longer repeats the send action.

**Figure 36:** Find the draft, More and Send below the open panel.

![图 36 / Figure 36](images/narrow-chat.png)

**See when a local assistant is working**

Ask a local Mate or Agent to prepare a report. Mate types in the sidebar and the Mac menu bar during execution. You can check the icon with the window closed. It resets after the last task. Queuing and syncing alone do not start the animation. Reduced motion uses a still indicator.

**Figure 37:** Find the typing Mate in the sidebar.

![图 37 / Figure 37](images/mate-typing.png)

**Retry without leaving the workspace**

Startup now distinguishes an unavailable local service from a problem reading workspace data. Once the service is back, select Reopen workspace. The same action remains in the main window after you dismiss the dialog.

**Figure 38:** Find the explanation and Reopen workspace button.

![图 38 / Figure 38](images/workspace-retry.png)

### 9. Editing prompts and model connections

**Review changes across prompts**

Under Prompt engineering → Group chat, preview or edit the prompts for open discussion and the current question. For example, change the discussion style and the task summary. Before you leave or switch scope, review pending changes one by one or save the last item and exit. Invalid variables leave your text available for correction.

**Figure 39:** Check the prompt categories, names and review action.

![图 39 / Figure 39](images/prompt-review.png)

**Distinguish a model list from a successful chat**

Edit a connection to see whether it is unverified, signed out, has fetched models or has completed a chat. Errors appear separately. If the list loads but chat fails, use the relevant retry, sign-in check or manual model ID option. Expand the capability details to check private replies, group replies and native work separately.

**Figure 40:** Find the connection status, last successful chat and three capability rows.

![图 40 / Figure 40](images/model-status.png)

**Check who uses a connection before changing it**

Expand Usage to see the members, group memories and apps sharing a connection. Renaming it keeps requests running. Changing the model, address or credentials shows the impact before you confirm. Affected pending requests stop and the new connection starts with new messages. Changes to the service address or credentials require affected apps to verify the service again.

**Figure 41:** Find the affected users and the save-and-interrupt action.

![图 41 / Figure 41](images/model-impact.png)

### 10. Controlling access for members, tools and apps

**Control outside access to local CLIs**

In the desktop window, open My settings → Backend settings → Model calls. Blocking local CLI use by group peers and external apps defaults on. Your own team tasks can still use a CLI. Turning the block off warns about account usage and permits only authorized callers. Changing it cancels affected pending external requests in this workspace. Prior usage still counts.

**Figure 42:** Read the switch label and the current workspace policy under Model calls.

![图 42 / Figure 42](images/cli-access.png)

**Check which file tasks will stop**

Open group file permissions. For example, removing read access also turns off draft editing and leaves file creation unchanged. Confirm to save. The dialog covers all groups the member has joined and counts unfinished tasks that will stop. Restoring read access leaves editing off until you enable it separately. Resend stopped tasks if needed.

**Figure 43:** Check the permission changes, group scope and affected task count.

![图 43 / Figure 43](images/file-access.png)

**Review MCP tools before enabling automatic calls**

When adding or changing an MCP service, check the selected members and expand its tools. If an order service can both read and write, you may prefer to keep approval for every call. Automatic calls can write data. Group replies are visible to the group. External apps still need separate permission.

**Figure 44:** Find the service, members, tool count and option to keep per-call approval.

![图 44 / Figure 44](images/mcp-automatic.png)

**Check how an app can reach a collaborating Agent**

Open the app’s collaborating Agents. If a newly added proofreader is paused, read the reason and open its call settings to review direct requests and delegation. Before leaving a new app for a member profile, a reminder asks you to save the key shown only once.

**Figure 45:** Look for call status, the pause reason and the call settings action.

![图 45 / Figure 45](images/app-agents.png)

### 11. Checking service activity as an administrator

**Count users and devices separately**

As a service administrator, open Current online users from the overview and search by nickname or code. One account on two devices counts as one user and two devices. The overview also lists registrations and discoverable users. The open list refreshes every five seconds. Select a device for its start time, session duration, average heartbeat interval and last 20 reports. Current clients show a delay after 11 minutes and expire after 20 minutes without a heartbeat. Legacy discovery is labeled separately and expires after 10 seconds. Presence only indicates recent device activity.

**Figure 46:** Check the device rows, latest heartbeat and session duration in the demo dashboard.

![图 46 / Figure 46](images/admin-devices.png)

### Upgrading and downloading

This release is for Macs with Apple silicon only. Quit the old app completely before upgrading. Windows users should stay on v1.4.0. Older clients may miss changes to shared outlines, so post important decisions in the group chat as well. Online status requires Server 1.5.0. The official service has been upgraded.

- [Download macOS (Apple silicon)](https://github.com/jinhefeng/MateHub-Releases/releases/download/v1.5.0/MateHub-macOS-arm64.zip)
- [Illustrated guide](https://matehub.dev/guide/) · [Official website](https://matehub.dev/) · [Release history](https://matehub.dev/releases/)
- The macOS package is ad hoc signed and not notarized. Verify the official source and SHA-256 checksums.
