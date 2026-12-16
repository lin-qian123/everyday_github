<!-- markdownlint-disable MD013 -->

# AI 热点日报｜2026-12-17

- 采样：2026-12-17（Asia/Shanghai），约07时。GitHub stars today 是滚动daily；API stars / forks / open issues、X Views、YouTube views 为累计快照，不当自然日新增，不跨榜累加。
- 范围：综合、Python、TypeScript、JavaScript、Rust、Go、C++、Java、Jupyter Notebook、HTML十个官方daily页，原生HTTP均200；网页工具读取Trending失败后改用原生页。搜索只用于发现，结论回到上游 / 原帖，未声称穷尽全网或首次上榜。
- 证据：A为官方榜单 / API / 固定源码 / 发行；B为可读社媒原帖或原生视频元数据；C为观察入口。上游测评、静态核读和本地实测分开。
- 去重：按projects目录、主上游和repository ID检查，新增三份七节指南；实际目录 **1,106 → 1,109**。复用Agent框架、语音视频多模态、办公应用三个分类，保留原有AGENTS.md修改。

## 今日重点

- **rusty-teams：综合 / Rust daily +830。** 非官方原生Teams客户端通过可选MCP接入Agent；主线默认关MCP、写操作需审核，但关闭review / 授限时写入后可直接发送。稳定、nightly和最新主线的浏览器隔离修复分开核。[指南](../../projects/rusty-teams/README.md)
- **delegate-skills：昨日候选接续。** 本轮十榜未见，不沿用昨日+37；核21种CLI适配器、lane配置内容信任、恢复与默认环境继承，“只读”强度依底层CLI而异。[指南](../../projects/delegate-skills/README.md)
- **awesome-short-drama-skills：昨日候选接续。** 本轮十榜未见，不沿用昨日+35；121技能项目+16平台，核finder、单模型盲评与第三轮费用更正，不能把文本排名当成片效果。[指南](../../projects/awesome-short-drama-skills/README.md)

## GitHub：一项今日上榜，两项候选接续

| 项目 | 本轮daily | API累计stars / forks / open issues | 固定版本与抽读范围 |
| --- | --- | --- | --- |
| [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams) | 综合 / Rust **+830** | **2,570 / 292 / 262** | ID1409045630；稳定v0.10.1 / 7c0d7e3，nightly / 066eb32，main70533cc分别核。tree3002项非截断；抽读README、manifest、MCP policy / auth / tools / hub、浏览器config、ADR和SECURITY。 |
| [amElnagdy/delegate-skills](https://github.com/amElnagdy/delegate-skills) | 十榜未见；接续昨日候选 | **2,842 / 271 / 21** | ID1269124956；masterb61f641；GitHub releases空但有v0.5.0 tag3b09007，master领先213提交。tree263项非截断，21个delegate加1个setup；抽读Codex、agy、fleet配置和结果接口。 |
| [UnderleveledBuilder/awesome-short-drama-skills](https://github.com/UnderleveledBuilder/awesome-short-drama-skills) | 十榜未见；接续昨日候选 | **3,523 / 414 / 29** | ID1417945786；mainbf92ab9；无GitHub releases / tags。tree5722项非截断；抽读README、finder、元数据、评测方法、第三轮环境和费用更正。在线data.json为12-14的137条，含16平台。 |

元数据、提交、发行和tree由GitHub连接器核读；tags端点连接器不支持，改原生API，避免把无GitHub Release写成无tag。open issues含PR，完整树清单不代表逐文件安全审计，源码行为也不证明下载制品已包含。

来源：[Rusty API](https://api.github.com/repos/danieldaeschle/rusty-teams)、[stable](https://github.com/danieldaeschle/rusty-teams/releases/tag/v0.10.1)、[nightly](https://github.com/danieldaeschle/rusty-teams/releases/tag/v0.11.0-nightly.202612161335)、[main提交](https://github.com/danieldaeschle/rusty-teams/commit/70533ccbd43109154446a399fc2c99c7f1f138fb)、[Delegate API](https://api.github.com/repos/amElnagdy/delegate-skills)、[tag到master](https://github.com/amElnagdy/delegate-skills/compare/3b0900706e4fba88c13f590ea8dd43014c6a3e55...b61f641b8a84a8be7659de9818cabefbb0e2eefb)、[短剧API](https://api.github.com/repos/UnderleveledBuilder/awesome-short-drama-skills)、[目录数据](https://shortdramaskills.com/data.json)。

| 其他观察 | 本轮daily | 取舍 |
| --- | --- | --- |
| [openai/plugins](https://github.com/openai/plugins) | 综合 / JavaScript **+621**，综合首项 | 现有projects/plugins是cursor/plugins，身份不同，继续保留独立候选，未覆盖旧页。 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 综合 **+1,313** | 现有projects/skills是vercel-labs/skills，同名键仍待处理。 |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | 综合 / Python **+2,615** | 已有说明，12-10已核权限 / 基准；本轮不重复全文审计。 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 综合 / TypeScript **+2,126** | 已建档，后续关注版本变化与实际视频交付。 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | JavaScript **+794** | 12-14刚刷新，未重复相同版本解读。 |
| [Zaneris/passenger](https://github.com/Zaneris/passenger) | 综合 **+521** | 新发现候选，后续先核定位、权限与版本，本轮未写完整指南。 |

`microsoft/TokenEconomizer` 本轮十榜未见，保留费用分母候选，不沿用旧增长。其他非AI核心项目不因排名自动收录；rusty-teams因有明确MCP / 编码Agent交互面归入办公应用。

榜单：[综合](https://github.com/trending?since=daily)、[Python](https://github.com/trending/python?since=daily)、[TypeScript](https://github.com/trending/typescript?since=daily)、[JavaScript](https://github.com/trending/javascript?since=daily)、[Rust](https://github.com/trending/rust?since=daily)、[Go](https://github.com/trending/go?since=daily)、[C++](https://github.com/trending/c++?since=daily)、[Java](https://github.com/trending/java?since=daily)、[Notebook](https://github.com/trending/jupyter-notebook?since=daily)、[HTML](https://github.com/trending/html?since=daily)。

## X：历史短剧原帖可读，盲评表述需回到上游

[GitHubDaily的短剧目录原帖](https://x.com/GitHub_Daily/status/2113842948945412240)原生HTTP200，页面日期 **2026-10-24**，取整累计 **56.1K Views**；正文回链目标仓库，讨论人工筛选、对照组与少量技能组合。有限可见回复认可对照方法，也建议固定同一大纲、集数和评价维度，先做一集验证。它是历史项目讨论，不能计为今日新增或当前传播规模。

该帖仍写83技能、两轮实验，并概括“五个三次赢对照”。当前README第一轮更细地区分：四个在剧本与人物大纲上均满足两位裁判三次全胜，另一个只在人设大纲上满足、剧本表现不稳。二手概括不能替代分任务结论；更不能把今日121条目录或第三轮实验反套回旧帖。

上游README回链的作者账号[历史回复](https://x.com/UnderleveledDev/status/2113889387193012408)同日可读，累计 **4,371 Views**，回链本目录，支持身份与项目关联。[账号](https://x.com/UnderleveledDev)当前有限近期可见内容未提供本项目新发布证据；[Delegate实时搜索](https://x.com/search?q=%22delegate-skills%22&src=typed_query&f=live)转登录。未取得今日三个项目的完整讨论样本，不将缺口写成没有争议。

## Instagram：泛标签聚合，缺项目原帖

[aiagents](https://www.instagram.com/explore/tags/aiagents/)与[shortdrama](https://www.instagram.com/explore/tags/shortdrama/)均HTTP200后转popular聚合，页面带登录入口。标题中的129K / 8.8M reels属宽泛标签累计展示，**不作为任何本轮项目热度**。

本轮未取得可归属三个项目的原帖、作者、发布日期和互动数据；只保留C级观察入口，不据此推断没有内容或特定项目正在走红。

## YouTube：近期官方宣传与历史Delegate讲解

| 视频 | 可核实元数据 | 证据边界 |
| --- | --- | --- |
| [Rusty Teams Promo](https://www.youtube.com/watch?v=TbThfI_MqEI) | 上游README直接链接；Daniel Däschle，**2026-12-15**，累计 **2,625 views**；watch初始数据与[oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=TbThfI_MqEI&format=json)核对标题 / 作者。 | 项目方宣传，早于本轮main的pipe修复，不能证明当前MCP发送、通话或稳定包行为。 |
| [Delegate Skills：多订阅与费用主题](https://www.youtube.com/watch?v=YZbu0fndK40) | Ahmed Nagdy频道，**2026-08-10**，累计 **27,197 views**；watch显示英文标题，[oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=YZbu0fndK40&format=json)为阿拉伯文标题，同一video ID / 作者。 | 历史教程元数据，标题节费主张未复测，不作为12月版本命令或全流程节费证明。 |

两条播放器均为 **LOGIN_REQUIRED / Sign in to confirm you’re not a bot**。本轮未完整观看、试听、核字幕或评论；B级仅覆盖元数据，不把旧播放量、标题翻译差异或宣传片当功能验收。

## 讨论与争议：审核、只读与实验分母

以下主要是上游源码 / 文档的工程问题；仅上述有限历史X回复可作为社媒讨论，不声称形成广泛争议或共识。

| 问题 | 已核事实 | 尚待验证 |
| --- | --- | --- |
| Agent是否永不发送 | Rusty主线默认审核，但关review / 限时授权可直接发送，与README概括不同。 | 实际授权范围、到期撤销、队列送达与失败恢复。 |
| 主线隔离是否已进稳定包 | pipe修复main70533cc晚于stable7c0d7e3与nightly066eb32；Firefox / WSL / 调试端口仍有例外。 | 包含修复的实际发行与各平台运行行为。 |
| 无Release是否无版本 | Delegate有v0.5.0 tag而releases空，master领先213提交；技能内部版本号不足以固定脚本。 | 安装解析到的ref / 内容与CLI兼容性。 |
| 统一接口是否统一权限 | CLI默认批准、OS沙箱和事后tripwire不同；Git状态无法覆盖仓库外或ignored写入。 | 每个目标CLI的实际权限与完整改动面。 |
| completed是否任务成功 | Codex relay以退出码 / watchdog为主要状态，仍需读报告、stderr和diff。 | 真实项目验收、子任务失败与总费用。 |
| 写作盲评是否能代表成片 | 短剧第三轮为单生成模型 / 单题材骨架实验，裁判成对一致332/630，未测成片或观众。 | 换模型 / 题材、人工评价与一集视听交付。 |
| 评测费用能否直接相加 | 第三轮生成费按API折算更正$68.72，旧$238.77重复加累计数；评审另计。 | 实扣、其他裁判 / 重试 / 视频服务与人工时间总账。 |

依据：[Rusty工具](https://github.com/danieldaeschle/rusty-teams/blob/70533ccbd43109154446a399fc2c99c7f1f138fb/crates/mcp/src/tools.rs)、[pipe范围](https://github.com/danieldaeschle/rusty-teams/blob/70533ccbd43109154446a399fc2c99c7f1f138fb/docs/decisions/0045-chromium-sign-in-browser-uses-a-debugging-pipe.md)、[Delegate权限 / 版本说明](https://github.com/amElnagdy/delegate-skills/blob/b61f641b8a84a8be7659de9818cabefbb0e2eefb/README.md)、[Codex relay](https://github.com/amElnagdy/delegate-skills/blob/b61f641b8a84a8be7659de9818cabefbb0e2eefb/skills/codex-delegate/scripts/relay.mjs)、[短剧第一轮与目录](https://github.com/UnderleveledBuilder/awesome-short-drama-skills/blob/bf92ab93d055a9bf9f6cfc3d49250c8d743c6162/README.md)、[第三轮记录 / 费用更正](https://github.com/UnderleveledBuilder/awesome-short-drama-skills/blob/bf92ab93d055a9bf9f6cfc3d49250c8d743c6162/evals/runs/003-skeleton/run.md)。

## 验证范围与接续

- 本轮新增三份七节说明和四平台日报，同步三个既有分类、最新日期、实际目录数与TODO；AGENTS.md无本轮改动。
- 本轮为公开资料与指定源码静态核读，未安装 / 运行上游、派发子Agent、调用模型 / 付费服务、读用户凭据、改Agent配置、登录Teams / Google / 社媒、发消息、运行盲评、生成素材、开会或部署；未下载独立软件制品、模型、数据集或媒体。三类项目的功能、安全、费用与视听实测仍待完成。
- 接续优先passenger定位与权限、Rusty含pipe修复的发行及真实审核 / 撤销、Delegate固定ref下的恢复和交付、短剧同条件单集对照。保留TokenEconomizer费用分母、同名键和all-uncensored-ai独立候选；受限社媒有新证据再核。
- 检查通过：21个项目章节、日报七节 / 四平台、三个既有分类、1,109个实际目录、453个本地链接、三段bash示例语法；65个正文来源 / 入口均HTTP200，社媒登录限制另列。六文件Markdown lint与空白检查通过，AGENTS.md原修改哈希未变。仅提交本轮六文件，推送后另核远端SHA。
