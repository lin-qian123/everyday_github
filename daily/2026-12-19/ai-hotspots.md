<!-- markdownlint-disable MD013 -->

# AI 热点日报｜2026-12-19

- 采样：2026-12-19（Asia/Shanghai），约07时。GitHub `stars today`是滚动daily；API stars / forks / open issues与YouTube views是累计快照，不记作自然日新增，也不跨榜累加。
- 范围：综合、Python、TypeScript、JavaScript、Rust、Go、C++、Java、Jupyter Notebook、HTML十个官方daily页，原生HTTP均200。网页工具无法打开Trending后改读原生页；搜索与镜像只用于发现，不声称穷尽或首次上榜。
- 证据：A为官方榜单 / API / 固定源码 / 发行；B为平台原生可读元数据；C为未能回到原帖核验的搜索、镜像及观察入口。文档主张、静态抽读与实际运行分开。
- 去重：按projects目录、主上游与repository ID核对，新建两份七节指南；实际目录 **1,112 → 1,114**。沿用Coding Agents与模型基础设施分类，保留AGENTS.md原有修改。

## 今日重点

- **Magpie：Go daily +341。** 集中配置Agent模型与provider，本机网关转换协议、按账号 / 路由组接续。正式版默认计数、账号发现、默认关闭的脱敏与独立请求存档须分别看待。[指南](../../projects/magpie/README.md)
- **CC Desk Tunnel：接续昨日候选，本轮十榜未见。** Claude Code在自己的服务器运行，设备主动连出成为执行端；同服务在线设备没有强制隔离，凭据代表整组设备的控制能力。[指南](../../projects/cc-desk-tunnel/README.md)
- 社媒的“本地”“免费”“不上传隐私”表述都需明确范围：X原帖受JavaScript限制，镜像讨论不作为已核原帖；YouTube两条历史视频仅核元数据，标题不等于费用结论。

## GitHub：统一模型入口与远程执行的不同边界

| 项目 | 本轮daily | API累计stars / forks / open issues | 固定范围 |
| --- | --- | --- | --- |
| [yetone/magpie](https://github.com/yetone/magpie) | Go **+341** | **50,225 / 4,746 / 7,242** | ID1383809012；v0.1.6705 tag83260f2、main9eaea0b，主线领先8提交。抽读tag的README、配置 / 隐私 / Docker文档、settings及stats。 |
| [sun168567/cc-desk-tunnel](https://github.com/sun168567/cc-desk-tunnel) | 十榜未见，**无本轮增长值** | **1,804 / 302 / 31** | ID1408200002；v0.3.30 tage603554、main2ba3a0c，主线领先58提交。抽读tag的README、安全说明、CLI / 账号 / Web文档及confinement。 |

连接器核对仓库元数据、默认 / tag提交、发行、compare与tree；main树分别15,441 / 669项，均非截断，**树清单不等于逐文件审计**。open issues含PR。Magpie本轮最新非预发行于北京时间12-19 06:59发布，更新feed另在magpie-releases；只核发行元数据与源码，未下载制品、验attestation或运行更新。CC Desk Tunnel发行于12-13，不能把之后58个主线提交归入正式包。

来源：[Magpie API](https://api.github.com/repos/yetone/magpie)、[v0.1.6705](https://github.com/yetone/magpie/releases/tag/v0.1.6705)、[实际更新feed](https://github.com/yetone/magpie-releases/releases/tag/v0.1.6705)、[8提交比较](https://github.com/yetone/magpie/compare/83260f2a464c7c5b5216e6b6643dcffa0c770bd4...9eaea0bcc91f9b5769018d2f26bf0dbeb58b9cbb)、[CC Desk Tunnel API](https://api.github.com/repos/sun168567/cc-desk-tunnel)、[v0.3.30](https://github.com/sun168567/cc-desk-tunnel/releases/tag/v0.3.30)、[58提交比较](https://github.com/sun168567/cc-desk-tunnel/compare/e603554bc9b924ab376d0edfab230ed7b26655f2...2ba3a0c6e31f7fc1c513dd2fa6ad30462e27f21c)。

| 其他观察 | 本轮daily | 取舍 |
| --- | --- | --- |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 综合 **+1,242**，综合首项 | 现有projects/skills是vercel-labs/skills，不覆盖旧档案，保留同名键待办。 |
| [openai/plugins](https://github.com/openai/plugins) | 综合 / JavaScript **+1,117** | 现有projects/plugins是cursor/plugins，继续独立候选，不跨榜累加。 |
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | 综合 / TypeScript **+768** | 昨日已建档，沿用Studio与旧kit、技术QA及人工视听的接续事项，本轮不称重新审计。 |
| [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) | 综合 / Python **+711** | 已建档；技能能访问哪些数据与服务依宿主和配置，榜单不证明执行效果。 |
| [NVIDIA/physicsnemo](https://github.com/NVIDIA/physicsnemo) | 综合 / Python **+37** | 新候选，后续核物理AI模型、训练样例、平台与基准条件。 |
| [yikart/AiToEarn](https://github.com/yikart/AiToEarn) | TypeScript **+497** | 新候选，后续核账号 / 社媒发布权限、服务成本及可运行范围。 |
| [davidondrej/cloudroom](https://github.com/davidondrej/cloudroom) | TypeScript **+94** | 新候选，后续核云沙箱、会话移动、密钥和实际交付。 |

非AI核心项目不因排名自动建档。本轮优先完成昨日两项接续；其他候选不当作已审计或已运行项目，TokenEconomizer与既有同名上游线索继续保留。

榜单：[综合](https://github.com/trending?since=daily)、[Python](https://github.com/trending/python?since=daily)、[TypeScript](https://github.com/trending/typescript?since=daily)、[JavaScript](https://github.com/trending/javascript?since=daily)、[Rust](https://github.com/trending/rust?since=daily)、[Go](https://github.com/trending/go?since=daily)、[C++](https://github.com/trending/c++?since=daily)、[Java](https://github.com/trending/java?since=daily)、[Notebook](https://github.com/trending/jupyter-notebook?since=daily)、[HTML](https://github.com/trending/html?since=daily)。

## X：遥测争议只有镜像线索，原帖未独立核实

[Magpie作者入口](https://x.com/yetone)与[GitHub公开资料](https://api.github.com/users/yetone)的twitter_username一致。网页工具读取X失败；原生HTTP200仅得到“JavaScript is not available”页面，不能据状态码称已读原帖。

搜索定位到[12-15用户帖](https://x.com/Lovislexus/status/2132824822313046109)及[作者回复](https://x.com/yetone/status/2132848819494957142)的[用户帖镜像](https://nitter.gq/Lovislexus/status/2132824822313046109) / [回复镜像](https://nitter.gq/yetone/status/2132848819494957142)：镜像呈现的讨论聚焦默认启用统计、用户知情与能否关闭，作者回应称可以关闭。**这些内容与日期均仅由镜像呈现，原帖及完整线程未独立核实，列C级；不采用镜像互动数或相对时间。**

可独立核到的是固定版本[隐私文档](https://github.com/yetone/magpie/blob/83260f2a464c7c5b5216e6b6643dcffa0c770bd4/site/public/docs/zh/privacy.html)与[计数实现](https://github.com/yetone/magpie/blob/83260f2a464c7c5b5216e6b6643dcffa0c770bd4/internal/stats/stats.go)：正式版默认每日计数、可关闭；关闭使用细项与关闭整个每日计数不是同一开关。这不构成运行中网络流量验证，也没有完整对话或API key被遥测上传的本轮证据。

[CC Desk Tunnel实时搜索](https://x.com/search?q=%22cc-desk-tunnel%22&src=typed_query&f=live)同样只得JavaScript提示，无项目原帖或热度样本；不据此推断无人讨论。

## Instagram：泛标签聚合，缺项目原帖

[aiagents](https://www.instagram.com/explore/tags/aiagents/)和[claudecode](https://www.instagram.com/explore/tags/claudecode/)原生HTTP200后转popular聚合并显示登录入口。标题中的宽泛reels累计数不能归给Magpie或CC Desk Tunnel，也不能当作今天的新增热度。

本轮未取得可归属的项目原帖、发布者、日期与互动量，保留C级观察入口；没有据此声称项目在Instagram走红或没有相关内容。

## YouTube：两条历史Magpie视频的原生元数据

| 视频 | 本轮可核实数据 | 内容与限制 |
| --- | --- | --- |
| [7 AI GitHub repos blowing up right now (all FREE)](https://www.youtube.com/watch?v=byR1sFpVlAI) | Simon Høiberg，**2026-11-30**，累计 **204,587 views**；[oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=byR1sFpVlAI&format=json)同标题 / 作者。 | 原生描述列出Magpie仓库及07:24章节，并推广作者自己的FeedHive；这是整条多项目视频的累计观看，不能全部归给Magpie。 |
| [Use Free AI Models in Any Coding Agent (Thanks to Magpie)](https://www.youtube.com/watch?v=sQxEU1Szegc) | Cand Dev，**2026-11-10**，累计 **2,601 views**；[oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=sQxEU1Szegc&format=json)同标题 / 作者。 | 原生描述回链yetone/magpie，另含标为affiliate的工具链接；标题中的Free不证明订阅 / API请求免费。 |

日期、累计views与描述取自watch页初始元数据；播放器均为 **LOGIN_REQUIRED / Sign in to confirm you’re not a bot**。本轮未完整观看、听音、核字幕或评论，B级仅覆盖元数据，不证明教程符合12月最新版或有同条件效果优势。搜索页第二条显示2,585，与watch快照不同，未据差值推算新增观看；第三方发现页的旧播放量也未采用。

[CC Desk Tunnel搜索](https://www.youtube.com/results?search_query=cc-desk-tunnel)返回了通用Cloudflare / 远程终端等内容；本轮未确认属于同一仓库的视频，未将它们的播放量归给项目。

## 讨论与争议：本地、免费、隔离各自如何验证

| 问题 | 已核材料 | 验收重点 |
| --- | --- | --- |
| 本地工具是否没有外发 | Magpie固定隐私页披露计数、目录 / 更新请求，模型请求另往provider；X知情同意讨论只有镜像线索。 | 按版本和开关检查实际目标、字段与时间，不能把关一项统计写成全部离线。 |
| 换模型是否必然省钱 | 路由组能换成员；单账号无备用仍返回错误，视频Free只是标题。 | 质量、成功率、重试与全部费用按同任务比较。 |
| 服务端保护是否隔离设备 | CC Desk Tunnel的Landlock取决于内核，且保护服务端自身文件；同服务设备不强制隔离。 | 分开验证服务端文件拒绝、设备用户权限及凭据撤销。 |
| 会话共享是否没有数据出口 | CC Desk Tunnel将会话 / Claude登录集中在服务器，文件片段和结果经服务器送模型；备份含秘密。 | 明确数据保留、备份访问、恢复与账号服务条件。 |

上述判断主要来自固定上游资料与工程分析；镜像意见没有提升为已核社媒共识，源码也不等于正式制品行为或完整安全审计。

## 后续跟踪与维护结果

- Magpie：固定包、配置恢复、计数 / 脱敏 / 存档独立开关、路由失败与真实费用；CC Desk Tunnel：同版本部署、实际审批 / 撤销、断线恢复、备份还原与跨设备权限。
- 新候选先核PhysicsNeMo、AiToEarn、Cloudroom；保留同名键、TokenEconomizer费用分母及前几日项目的运行验收，未重复宣称已闭环。
- 本轮只静态读取上游及平台元数据，未安装上游、读用户凭据、改Agent配置、调用模型 / 子Agent、接业务账号、配对设备、发消息、部署、创建调度或下载独立制品 / 模型 / 媒体。
- 已同步两份七节指南、首页两类入口 / 日期 / 真实目录数及TODO；14个项目章节、日报7节 / 四平台、1,114目录、461个本地链接检查通过。56个来源URL最终均HTTP200；两个tag提交API链接原生429、连接器可读，改用已核固定SHA提交页200。五文件Markdown lint与空白检查通过；精确提交本轮文件，保留AGENTS.md原有修改。
