<!-- markdownlint-disable MD013 -->

# AI 热点日报｜2026-12-18

- 采样：2026-12-18（Asia/Shanghai），约07时。GitHub `stars today`是滚动daily；API stars / forks / open issues、X Views与YouTube views是累计快照，不记为自然日新增、不跨榜累加。
- 范围：综合、Python、TypeScript、JavaScript、Rust、Go、C++、Java、Jupyter Notebook、HTML十个官方daily页，原生HTTP均200；网页工具Trending读取失败后改原生页。搜索 / 镜像用于发现，事实回到原帖、官方API与固定源码，不声称穷尽或首次上榜。
- 证据：A为官方榜单 / API / 固定源码 / 发行；B为可读社媒原帖、视频原生元数据；C为观察入口。静态核读、上游主张与本地实测分开。
- 去重：按projects目录、主上游与repository ID检查，新增三份七节指南；实际目录 **1,109 → 1,112**。复用Coding Agents、Agent框架、语音视频多模态三个分类，保留AGENTS.md原有修改。

## 今日重点

- **Passenger：综合daily +388。** .NET IDE把语义、调试、性能与数据库工具交给Agent。0.5.7修复“只读查询可写库”等已披露问题；可见窗口附着与无窗口免提问两种接入必须分开。[指南](../../projects/passenger/README.md)
- **Cinetic：TypeScript daily +670。** v3 Studio交付影片及可编辑源码；短proof、字体 / 转场、配乐、解码QA与人工视听各有作用，MIT不覆盖全部录音与宣传片资产。[指南](../../projects/cinetic/README.md)
- **TrueForge：TypeScript daily +263。** Agent运行层有Chat / API / UI SDK；核包标签与主线分叉、Node要求与沙箱文档漂移、annotation审批及费用均值分母。[指南](../../projects/trueforge/README.md)

## GitHub：三项新建档与同名候选

| 项目 | 本轮daily | API累计stars / forks / open issues | 固定范围 |
| --- | --- | --- | --- |
| [Zaneris/passenger](https://github.com/Zaneris/passenger) | 综合 **+388** | **2,147 / 151 / 180** | ID1414867785；稳定v0.5.7 / ebfb2dd，mainf73f81b。tree6978项非截断；抽读稳定 / 主线README、DB安全公告、HeldReads、文件可达性、信任界面与构建要求。 |
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | TypeScript **+670** | **2,980 / 214 / 9** | ID1393935935；v3.0.0 tag / main均ba59853。tree496项非截断；抽读Studio技能、field guide、review / listen脚本、发行校验与旧kit依赖。 |
| [truefoundry/trueforge](https://github.com/truefoundry/trueforge) | TypeScript **+263** | **7,232 / 622 / 177** | ID1309751899；main209f007；包0.190.0 tag006ffaf、通用v0.190.0 taga99606f分列。tree4612项非截断；抽读安装 / sandbox / 调度、selector与ToolSet、local provider、manifest及benchmark聚合。 |

元数据、默认提交、发行和tree由GitHub连接器核读；tags / scoped-ref端点连接器不支持，原生API、`git ls-remote`与固定SHA文件补核，原生scoped-commit一度429。TrueForge包标签到main比较为diverged、ahead21 / behind3，并非直接领先21。open issues含PR；完整树清单不等于逐文件审计，源码不证明下载制品行为。

来源：[Passenger API](https://api.github.com/repos/Zaneris/passenger)、[0.5.7](https://github.com/Zaneris/passenger/releases/tag/v0.5.7)、[数据库只读公告](https://github.com/Zaneris/passenger/security/advisories/GHSA-8cr3-rcrw-8m9m)、[Cinetic API](https://api.github.com/repos/Leonxlnx/cinetic)、[v3.0.0](https://github.com/Leonxlnx/cinetic/releases/tag/v3.0.0)、[TrueForge API](https://api.github.com/repos/truefoundry/trueforge)、[包发行](https://github.com/truefoundry/trueforge/releases/tag/%40truefoundry/trueforge%400.190.0)、[npm latest](https://registry.npmjs.org/@truefoundry%2ftrueforge/latest)、[包标签到main](https://github.com/truefoundry/trueforge/compare/006ffaf59f2b737c580f4a16eb7eb51aa72fc403...209f007c0f5199d4dc6e4d706ba08465e3e88bbb)。

| 其他观察 | 本轮daily | 取舍 |
| --- | --- | --- |
| [openai/plugins](https://github.com/openai/plugins) | 综合 / JavaScript **+1,238**，综合首项 | projects/plugins仍是cursor/plugins；不同owner，不覆盖旧档案，保留同名键待办。 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 综合 **+1,341** | projects/skills仍是vercel-labs/skills，继续独立候选。 |
| [danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams) | 综合 / Rust **+669** | 昨日已细核；后续关注含pipe修复的发行与实际审核 / 撤销，不重复整页。 |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | 综合 / Python **+1,432** | 已建档，权限 / 基准边界沿既有记录，本轮不称重新审计。 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | TypeScript **+1,633** | 已建档，后续可与Cinetic同brief比较可编辑交付，未运行对照。 |
| [yetone/magpie](https://github.com/yetone/magpie) | Go **+407** | 新候选，后续先核订阅接入、凭据与服务条款。 |
| [sun168567/cc-desk-tunnel](https://github.com/sun168567/cc-desk-tunnel) | TypeScript **+32** | 新候选，后续先核跨机器执行、连接授权与断线恢复。 |

其他非AI核心项目不因排名自动收录。既有TokenEconomizer、openui与all-uncensored-ai线索保留，未把旧增长当成本轮数据。

榜单：[综合](https://github.com/trending?since=daily)、[Python](https://github.com/trending/python?since=daily)、[TypeScript](https://github.com/trending/typescript?since=daily)、[JavaScript](https://github.com/trending/javascript?since=daily)、[Rust](https://github.com/trending/rust?since=daily)、[Go](https://github.com/trending/go?since=daily)、[C++](https://github.com/trending/c++?since=daily)、[Java](https://github.com/trending/java?since=daily)、[Notebook](https://github.com/trending/jupyter-notebook?since=daily)、[HTML](https://github.com/trending/html?since=daily)。

## X：Cinetic发布原帖与Passenger作者帖可读

[Cinetic v3原帖](https://x.com/LexnLin/status/2133244776971698626)原生HTTP200，**2026-12-16**，页面显示取整累计 **504.7K Views**。GitHub作者[公开资料](https://api.github.com/users/Leonxlnx)回链`lexnlin`，同线程作者回复链接目标仓库、安装命令与素材署名，项目关联明确；可见用户有正面展示回复。帖子内有一分钟影片，但本轮未播放、试听或验证“用本技能做成”流程；不采用发现镜像的精确互动数，不记作今日新增或全网传播规模。

[Passenger作者榜单帖](https://x.com/Zaneris/status/2133587320104464533)为 **12-17**，累计 **555 Views**；它指star-history，不与GitHub官方榜等同。[作者转发Nick视频](https://x.com/Zaneris/status/2132848916152369208)为 **12-15**、累计 **690 Views**，有限可见回复说视频促成其在Linux从Rider切换。单人自述不能证明普遍迁移、速度优势或生产适用。未取得完整反面讨论 / 安全事件用户样本，不把缺口写成没有争议。

网页工具无法直接读取上述X页面后使用原生HTTP。Cinetic作者主页当前只展示有限新帖，v3原帖通过发现镜像定位后回到X核验；主页样本与搜索缺口不作为降温证据。

## Instagram：只有泛标签观察入口

[aiagents](https://www.instagram.com/explore/tags/aiagents/)与[motiondesign](https://www.instagram.com/explore/tags/motiondesign/)原生HTTP200后转popular聚合，带登录入口；标题129K / 16M reels属于宽泛标签累计展示，**不能归给本轮三个项目**。

未取得可归属的项目原帖、作者、日期与互动数据，保留C级入口。没有据此声称项目正在Instagram走红或没有相关内容。

## YouTube：近期Passenger评介与历史合作讲解

| 视频 | 可核实原生元数据 | 限制 |
| --- | --- | --- |
| [I Replaced my .NET IDEs With This Free One](https://www.youtube.com/watch?v=ntwZ5MrQ1RI) | Nick Chapsas，**2026-12-15**，累计 **66,035 views**；作者X转发同标题，[oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=ntwZ5MrQ1RI&format=json)核同video ID / 频道。 | 先于0.5.7安全发行，标题是个人选型表述；不能证明新版DB限制、全部IDE特性或性能优势。 |
| [TrueForge: Anthropic's Managed Agent Harness, But Open Source](https://www.youtube.com/watch?v=PKMikGcIhIc) | Prompt Engineering，**2026-09-09**，累计 **17,468 views**；[oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=PKMikGcIhIc&format=json)核标题 / 作者，描述致谢TrueFoundry使视频得以制作。 | 项目方支持的历史内容，未核支持形式 / 金额；不能当独立测评，也不能证明12月0.190.0功能或节费。 |

两条watch初始数据均为 **LOGIN_REQUIRED / Sign in to confirm you’re not a bot**。本轮未完整观看、试听、核字幕或评论；B级只覆盖元数据。发现页 / 搜索索引的旧播放量未替代本轮原生值，未下载媒体。

## 讨论与争议：只读、成片与省费如何验收

以下主要来自上游已披露安全问题或工程分析；仅上述有限X回复属于本轮可读社媒讨论，不声称已形成广泛争议或共识。

| 问题 | 已核事实 | 尚待验证 |
| --- | --- | --- |
| 只读标签是否足够 | Passenger公告披露0.5.0–0.5.6特定引擎 / 账户条件下可写；0.5.7收紧。 | 真实数据库角色、拒绝路径、目标绑定与升级后的运行行为。 |
| 同为MCP是否同样提问 | Passenger attach有准入与会话授权，无窗口`--mcp`不提问。 | 重连撤销、总括授权、工程信任与实际执行面。 |
| 技术QA能否代替看成片 | Cinetic有解码 / cadence / 音频等选项，技能另要求完整视听与手机宽度检查。 | 中文字形 / 断行、音画、转场、素材许可和最终master。 |
| 同版本名是否同源码 | TrueForge包tag、vtag与main不同，包 / main Node要求也不同。 | npm包字节、迁移兼容及实际provider / 权限。 |
| 有sandbox是否默认断网 | 文档Daytona环境默认出站不限；main另有条件启用的本地SRT provider，旧页仍称只支持Daytona。 | 当前平台、依赖、Agent开关与运行中网络策略。 |
| 默认写审批能否覆盖未知工具 | TrueForge按annotations匹配`@write` / `@destructive`，缺标注不一定被默认拦住。 | 实际服务器标签、`@all`策略、会话 / 超时批准与恢复时目标绑定。 |
| 省费表的run是什么 | TrueForge14题×3轮用模型裁判；solved是每轮通过题数均值，费用却是`status=ok`单任务cell的token牌价均值，failed不进费用均值。 | 原始结果、所有失败 / 重试、裁判、sandbox与运维 / 人工总账；未复测。 |

依据：[Passenger公告](https://github.com/Zaneris/passenger/security/advisories/GHSA-8cr3-rcrw-8m9m)、[稳定接入方式](https://github.com/Zaneris/passenger/blob/ebfb2ddc0514906abea8374f41753f4511570493/README.md#your-coding-agent-using-the-ide-as-you-do)、[Cinetic技能](https://github.com/Leonxlnx/cinetic/blob/ba59853731b5c1a8053fcdc979120f62921ce040/skills/cinetic-studio/SKILL.md)、[review选项](https://github.com/Leonxlnx/cinetic/blob/ba59853731b5c1a8053fcdc979120f62921ce040/skills/cinetic-studio/scripts/review.py)、[TrueForge sandbox文档](https://github.com/truefoundry/trueforge/blob/209f007c0f5199d4dc6e4d706ba08465e3e88bbb/docs/sandbox.mdx)、[本地fallback](https://github.com/truefoundry/trueforge/blob/209f007c0f5199d4dc6e4d706ba08465e3e88bbb/packages/trueforge/src/sandbox/localRuntime.ts)、[selectors](https://github.com/truefoundry/trueforge/blob/209f007c0f5199d4dc6e4d706ba08465e3e88bbb/packages/trueforge-core/src/core/mcp/toolSelectors.ts)、[benchmark聚合](https://github.com/truefoundry/trueforge/blob/209f007c0f5199d4dc6e4d706ba08465e3e88bbb/benchmark/aggregate.py)。

## 验证范围与接续

- 新增三份七节说明、四平台七节日报，同步三个既有分类、最新入口、实际目录数与TODO；AGENTS.md无本轮改动。
- 本轮为公开资料与指定源码静态核读，未安装 / 运行上游、修改Agent / MCP配置、调用模型 / 子Agent / 付费服务、连接业务数据库 / 云账户、创建调度 / 部署、跑基准、发送消息或生成素材；未下载独立软件制品、数据集、模型或媒体。功能、安全、费用与视听交付仍待运行验收。
- 接续优先magpie与cc-desk-tunnel身份 / 凭据 / 跨机器权限，Passenger修复版低权限演练、Cinetic单镜可编辑交付、TrueForge固定包下真实审批 / provider / 总费用。保留Rusty修复发行、Delegate恢复、短剧同条件单集、TokenEconomizer分母与同名键；受限社媒有新证据再核。
- 检查通过：21个项目章节、日报七节 / 四平台、三个既有分类、1,112个实际目录、460个本地链接、四段bash语法；72个正文来源 / 观察入口均HTTP200，登录页不因此提升证据等级。六文件Markdown lint与空白检查通过；本次发布只暂存六个任务文件，保留原有AGENTS.md修改。
