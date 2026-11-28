<!-- markdownlint-disable MD013 -->

# AI 热点日报｜2026-11-29

- 采样：2026-11-29（Asia/Shanghai）07:01 起。官方 `stars today` 是滚动 daily 快照，API stars / forks / open issues、X 互动与视频播放是累计值；不当作本地自然日增量，也不合成跨平台排行榜。
- 范围：综合、Python、TypeScript、JavaScript、Rust、Go、C++、C、Shell、Jupyter Notebook 十个官方 daily 页有界抽样；综合榜 AI 头部均已建档，本轮从语言榜选择三项未收录样本。不是三项今天首次发布 / 上榜，也不声称穷尽全部 AI 项目。
- 证据：A 为官方榜单、GitHub API / 固定文件、官网与注册表；B 为可读社媒原帖 / 少量回复、原生视频元数据及 oEmbed；C 为受限入口 / 标签。作者宣称、静态观察与工程判断分开写。
- 获取：Web 直开 Trending 受限，原生 HTTP 十页均 200；广搜含第三方聚合、旧新闻和另需核验的结果，不直接支撑技术结论。GitHub 连接器核身份、默认 SHA、发行、tag 和目录；较大 Notebook / 固定文件经 HTTP 抽取源码单元，无上游运行。
- 去重：检查 `projects/` 目录、owner/repo 与三个 repository ID；未见既有同身份档案。同作者课程仍分别建档，保留历史同名 / 身份待办和用户已有 `AGENTS.md` 修改。

## 今日重点

- **Agent 的扫描、分诊和实际写权限需要分层。** Semgrep 在 C daily +25，本地 CE、Guardian / MCP、Pro 与托管平台 beta 不同；只读 URL 不缩小凭据权限。[七节解读](../../projects/semgrep/README.md)
- **仿真版本、安装制品与模型验收不能合并。** CARLA 在 C++ daily +2，1.0 转向 UE5.8 和 Agent 技能；入门文档 / PyPI 有可复现差异，Cosmos mock 不是 GPU 模型验收。[七节解读](../../projects/carla/README.md)
- **课程热度不代表维护新鲜或评价独立。** zero-to-mastery-ml 在 Notebook daily +4，默认最新所见提交仍是 2024-10-30；心脏病分类、回归 v2 与狗品种 v2 的评价 / 模型路径需分别看。[七节解读](../../projects/zero-to-mastery-ml/README.md)

## GitHub：三项新增档案与已有热点

| 项目 | 官方 daily 增星 | API 累计 stars / forks / open issues | 版本、许可与身份 |
| --- | --- | --- | --- |
| [semgrep/semgrep](https://github.com/semgrep/semgrep) | C +25 | 18,045 / 1,225 / 1,015 | develop 所见提交 11-20；最新所见 v1.187.0 于 11-24 发布，二者 SHA 不同；根 LGPL-2.1；ID `227803815`。 |
| [carla-simulator/carla](https://github.com/carla-simulator/carla) | C++ +2 | 14,724 / 4,760 / 976 | ue58-dev 提交 11-28；1.0 于 11-17 发布；代码 MIT / 自有资产 CC-BY / UE 与集成另核；ID `108102826`。 |
| [mrdbourke/zero-to-mastery-ml](https://github.com/mrdbourke/zero-to-mastery-ml) | Jupyter Notebook +4 | 7,687 / 4,258 / 45 | master 提交 2024-10-30；Releases 空，API license 空、非截断 tree 未见通用 LICENSE / COPYING；ID `210267713`。 |

open issues 含 PR；榜单与 API 存在采样差。三项固定 SHA 与来源见项目页；CARLA 和课程是低增星研究 / 教学样本，不称跨平台高热或本日新发布。

综合榜已有项目只记录本轮信号，没有重新验收其历史指南：

| 已收录项目 | 综合 daily 增星 | 观察边界 |
| --- | --- | --- |
| [Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) / [解读](../../projects/Claude-BugHunter/README.md) | +1,372 | 流行与漏洞有效性、授权范围分别判断。 |
| [superpowers](https://github.com/obra/superpowers) / [解读](../../projects/superpowers/README.md) | +809 | 增星不代表全部任务都需要重流程。 |
| [CLI-Anything](https://github.com/HKUDS/CLI-Anything) / [解读](../../projects/CLI-Anything/README.md) | +561 | 具体软件的命令契约与副作用仍需核。 |
| [firecrawl](https://github.com/firecrawl/firecrawl) / [解读](../../projects/firecrawl/README.md) | +717 | 获取能力、来源真实性和使用权分开看。 |
| [autoclip](https://github.com/zhouxiaoka/autoclip) / [解读](../../projects/autoclip/README.md) | +517 | 画面、字幕、版权和发布效果仍需实际验收。 |

未仅因综合榜增星就把 NGINX +131、Ghost-Downloader-3 +664 当作 AI 新项目；不同语言榜也不是同一分母的 AI 排名。

来源：[综合](https://github.com/trending?since=daily)、[Python](https://github.com/trending/python?since=daily)、[TypeScript](https://github.com/trending/typescript?since=daily)、[JavaScript](https://github.com/trending/javascript?since=daily)、[Rust](https://github.com/trending/rust?since=daily)、[Go](https://github.com/trending/go?since=daily)、[C++](https://github.com/trending/c++?since=daily)、[C](https://github.com/trending/c?since=daily)、[Shell](https://github.com/trending/shell?since=daily)、[Jupyter Notebook](https://github.com/trending/jupyter-notebook?since=daily)。

## X：官方近期原帖与一条权限提问

Semgrep 固定 README / 官方博客关联 [semgrep](https://x.com/semgrep)；CARLA 官网关联 [carlasimulator](https://x.com/carlasimulator)。主页和下列原帖原生 HTTP 均 200，读到正文、页面日期和带标签的累计互动；保留页面日期，不推定其为北京时间。

| 原帖 | 本轮可核元数据 | 内容与边界 |
| --- | --- | --- |
| [Semgrep MCP beta](https://x.com/semgrep/status/2125198364958499162) | 2026-11-24；249 Views、1 like、0 reposts、3 replies。 | 作者介绍连接编码 Agent、分诊、修复、重试扫描和建 Jira / Linear 工单；[11-12 官方公告](https://semgrep.dev/blog/2026/semgrep-mcp-server/)对应托管平台 beta，不能全部归入本地开源 MCP。 |
| [CARLA 1.0 发布](https://x.com/carlasimulator/status/2122630826152104202) | 2026-11-17；18,107 views、292 likes、43 reposts、8 replies（完整数取原生 aria 标签，页面显示 18.1K）。 | 介绍 UE5.8、64 skills / MCP、NuRec / Cosmos / DLSS 等；发布热度累计，不是 11-29 新传播，也不证明所有模型路径已验证。 |
| [CARLA 发布一周回顾](https://x.com/carlasimulator/status/2125152455050846439) | 2026-11-24；1,119 views、29 likes、1 repost、0 replies。 | 作者感谢下载 / 测试 / 报告，并提供 issues / discussions / Discord；未从该帖推导下载量或测试成功率。 |

Semgrep 原帖下读到 Jess（`@atomicbyte_`）的一条[回复](https://x.com/atomicbyte_/status/2125199422632104166)，询问 Agent 能否自行把告警标为误报，还是仍需人工。这是实际讨论样本；本轮未见该问题的官方答复，不将其扩大为普遍争议或已知缺陷。CARLA 原帖只采到两条简短庆祝 / 玩笑回复，未据此推断技术评价或满意度。

回复采样不完整：3 / 8 是原帖显示总数，不是本轮已读条数。未统计立场比例，也未证明 X 原帖造成 GitHub 增星。

## Instagram：仅有受限入口与宽泛标签

- [aiagents 标签](https://www.instagram.com/explore/tags/aiagents/)本轮 HTTP 200 后转 popular 页，标题 **129K reels**；仅为宽泛主题累计约数，没有项目身份、日期或逐帖互动。
- [carlasimulator 账号名观察入口](https://www.instagram.com/carlasimulator/)转登录页，仅显示 Instagram；官网本轮未提供该 Instagram 身份关联，不称官方账号。
- 未取得三项目在 Instagram 上当日可独立核实的帖子或评论，不能声称本日热度或平台无讨论。以上仅为 C 级观察 / 可访问性记录。

## YouTube：两条官网关联的近期视频

两官方博客分别嵌入下列视频；原生搜索元数据与 oEmbed 的标题 / 作者相符，watch 页均 HTTP 200。只核元数据，未完整观看、听评或读取视频评论。

| 视频 | 本轮原生元数据 | 关联与边界 |
| --- | --- | --- |
| [CARLA 1.0 发布展示](https://www.youtube.com/watch?v=U3SVjC6xJb8) | CARLA Simulator；**7,227 views / 11d ago / 6:45**；[oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=U3SVjC6xJb8&format=json)。 | [11-17 公告](https://carla.org/2026/11/17/release-1.0/)嵌入；展示与发行相关，但元数据不证明模型 / GPU 性能、同步或真实道路效果。 |
| [Semgrep MCP: detect, triage, and remediate from your coding agent](https://www.youtube.com/watch?v=IfWEcZAg7-0) | semgrep；**244 views / 2w ago / 0:57**；[oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=IfWEcZAg7-0&format=json)。 | 官方 MCP 公告嵌入；对应托管平台演示，不用同频道一年前另一条 MCP 视频替代当前 beta 的证据。 |

原生 [CARLA 搜索](https://www.youtube.com/results?search_query=CARLA+1.0+simulator)与 [Semgrep 搜索](https://www.youtube.com/results?search_query=Semgrep+MCP+server)含第三方和历史样本；没有合并播放量。课程固定 README 另链接[免费前十小时视频](https://www.youtube.com/watch?v=r67SfaiYaDI)，[oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=r67SfaiYaDI&format=json)核作者为 Zero To Mastery、标题为机器学习 / 数据科学入门；本轮未得到可靠原生播放量，不把它当本日热度样本，也未沿用同作者 PyTorch 视频数据。

## 讨论与争议：权限、制品与评估独立性

除上文标明的一条用户回复，以下均为官方材料引出的**工程判断 / 待验问题**，不是已采集的社媒共识。

| 议题 | 已核事实 | 应关注的问题 |
| --- | --- | --- |
| Agent 能否自行忽略告警 | 托管完整 MCP 可做分诊与策略写；只读 URL 限制工具，不改变 token 权限。 | 给 Agent 的角色、token、端点和每次实际批准是否一致，忽略 / 回滚是否有记录。 |
| 本地扫描是否等于全程无外发 | CE、Registry、MCP telemetry、Agent 模型、Multimodal / 平台是不同数据面。 | 所选版本与规则的工作区边界、metrics / tracing、代码 / finding 的真实网络出口。 |
| 文档出现安装命令是否证明包已发布 | CARLA 1.0 固定 quick start 称 PyPI 可装；07:05:19、07:05:58 的版本 API 均 404，通用注册表列 0.9.16。 | 安装前核[1.0 注册表](https://pypi.org/pypi/carla/1.0/json)和[通用元数据](https://pypi.org/pypi/carla/json)，优先匹配发行包内 wheel，仍需验制品。 |
| mock 与逼真展示是否证明模型路径可用 | CARLA 1.0 固定文档称 Cosmos mock 返回输入，真实 worker 待 GPU 验证。 | GPU 执行、资源、标签几何一致性、模型许可与失败恢复；不把队列走通当生成完成。 |
| 固定步长是否证明可复现 / 实时 | CARLA 需同步、substep、TM seed、重载与可选碰撞确定性。 | 模拟秒与实际耗时、帧对应、丢帧、轨迹重复性和跨版本差异。 |
| 教学高分是否能作为独立评价 | 课程有演示训练分数、test 参与比较、时间数据随机 CV，且 v2 与旧版并存。 | 单独留最终 holdout、按时间分割、折内拟合预处理、重跑当前环境；不外推医疗或业务效果。 |
| 公开代码是否统一授权 | Semgrep LGPL / 商业层，CARLA MIT / CC-BY / UE，课程未见通用许可证。 | 按代码、规则、资产、模型和服务分别核授权。 |

## 验证范围与接续

- 核三 repository ID、默认提交、发行与 tag commit；课程完整 tree 不截断，未见通用许可或依赖锁。Semgrep / CARLA 只核相关根目录与固定文件，不称全仓安全审计。
- 新增三份七节指南，复用既有 Coding Agents、模型基础设施、AI 学习分类；实际项目目录 `1073 → 1076`，首页最新日期 / 导航 / 计数与 TODO 同步。
- 已通过 21 个项目章节、日报七节 / 四平台、三个分类与 1,076 个目录检查，393 个本地链接存在；70 个来源 / 访问状态 URL 中 69 个 HTTP 200、1 个为上文披露的 CARLA 1.0 注册表 404。YouTube 搜索一次 500 后复查为 200；登录页仍不按可读内容计。六文件 Markdown lint 和 diff 空白检查通过，只提交本轮六文件，推送后核本地与远端 master。
- 接续：Semgrep 目标客户端权限 / 网络 / 分诊回滚；CARLA wheel 与服务器、同步 / 传感器、GPU 模型与实车证据；课程隔离环境 / 独立评估 / 许可；社媒当日原帖、完整回复与指定视频内容。
- 本轮仅维护文档与静态证据；未安装运行上游、读取用户凭据、登录授权、挂载 Drive、开服务、改主机 / 云资源、发工单、上传业务数据、运行模型 / 训练 / 仿真，或下载独立数据包 / 权重 / 二进制 / 媒体。Notebook 原文含既有输出，仅抽取源码单元核读，未完整观看视频。
