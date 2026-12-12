<!-- markdownlint-disable MD013 -->

# AI 热点日报｜2026-12-13

- 采样：2026-12-13（Asia/Shanghai），本轮约 07 时快照。官方 stars today 是滚动 daily；API stars / forks / open issues、X Views、YouTube views 是累计值，不当自然日增量，不跨榜累加。
- 范围：综合、Python、TypeScript、JavaScript、Rust、Go、C++、C、Shell、Jupyter Notebook 十个官方 daily 页，原生 HTTP 均 200。本轮选一项新档案、两项既有档案刷新，不声称穷尽或首次上榜。
- 证据：A 为官方榜单 / API / 固定源码 / 发行，B 为可读社媒原帖和原生视频元数据，C 为入口或宽泛聚合。Web 搜索用于发现，混入无关和过期条目时回到上游与原页核对；Web 直开 Trending 失败，榜单改用官方原生 HTTP。
- 去重：按目录、主上游和 ID 核对；khazix-skills 未建档，orca / locally-uncensored 原位更新。目录 **1,100 → 1,101**，同步三个既有分类，保留 AGENTS.md 原修改。

## 今日重点

- **khazix-skills：新收录七项中文技能，重点是 agent-cast 的真实权限。** Python +321。v1.4.3 整理安装包，跨 CLI 协作的只读场景仍主要靠提示与事后比对；ACP 会自动选择允许选项。[指南](../../projects/khazix-skills/README.md)
- **Orca：从旧 worktree 指南刷新到 1.4.308 的多设备 bots。** 本轮十榜未见，按新发行与昨日接续更新；优先核默认 Full access、提问者批准、Cloud / cookie 和自管运行时。[指南](../../projects/orca/README.md)
- **LU：从 3.0.10 刷新到 3.1.6，目录约束与 OS 沙箱必须分开。** TypeScript +204。macOS / Linux 可选沙箱默认关闭；master 多 39 提交，不能把整机范围调整或 Windows 开发目录写成正式包已支持。[指南](../../projects/locally-uncensored/README.md)

## GitHub：新增一项，原位刷新两项

| 项目 | 本轮官方 daily | API 累计 stars / forks / open issues | 发行与固定核读 |
| --- | --- | --- | --- |
| [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) | Python **+321** | **23,653 / 2,525 / 12** | v1.4.3，tag e9a59f4；main d7d6b2b 多一个首页文案提交。main tree 242 项非截断，抽读 tag 安装、cast.py、磁盘服务、neat-freak、aihot。 |
| [stablyai/orca](https://github.com/stablyai/orca) | 十榜未见，不沿用昨日 +3,200 | **177,673 / 11,463 / 12,473** | v1.4.308，tag 793dd75；main 3fa6e16。整仓树失败后读根树与非截断 docs 子树 346 项，抽读版本、bots 安全 / 运行时 / 远程 / telemetry 文档。 |
| [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) | TypeScript **+204** | **8,186 / 1,142 / 50** | v3.1.6，tag 5897b44；master 5fe8986 多 39 提交。master tree 7,165 项非截断，抽读正式与主线沙箱、默认权限、隐私 / 安全与旧手册。 |

连接器核三项仓库 ID `1202599845` / `1183888342` / `1191052193`、默认提交、发行和 tag 实际 SHA。tree 是定位清单，非全仓审计；open issues 含 PR。LU tag README 仍写 3.1.5，Sandbox 手册仍针对 3.0.6，不能覆盖较新发行和实现。[Khazix 发行](https://github.com/KKKKhazix/khazix-skills/releases/tag/v1.4.3)、[Orca 发行](https://github.com/stablyai/orca/releases/tag/v1.4.308)、[LU 发行](https://github.com/PurpleDoubleD/locally-uncensored/releases/tag/v3.1.6)。

| 其他观察 | 本轮 daily | 取舍 |
| --- | --- | --- |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 综合 / JavaScript +1,273，综合首项 | 已有档案，下一轮优先刷新版本、上下文节省分母与宿主边界。 |
| [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | 综合 / JavaScript +1,418 | 已建档；不重复全文审阅，finding 的独立复核另验。 |
| [langbot-app/LangBot](https://github.com/langbot-app/LangBot) | 综合 / Python +926 | 12-11 已建档，保留观察。 |
| [hindsightai/hindsight](https://github.com/hindsightai/hindsight) | Python +1,059 | 12-10 已刷新。 |
| [MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code) | TypeScript +263 | 本地无同名目录，保留下一轮身份 / 版本核读候选，不称已完成指南。 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Shell +667 | 与现有 vercel-labs/skills 同名，继续保留 owner-aware 键待办，不覆盖。 |

搜索另发现 [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai)，已核 API / main / 空 releases，但本轮十榜未见；第三方速度榜和官方 Trending 口径不同，暂不把它当本轮官方上榜记录。thesysdev/openui 同样未见，不搬历史增长。非 AI 工具不因靠前自动归入 AI 新项目。

来源：[综合](https://github.com/trending?since=daily)、[Python](https://github.com/trending/python?since=daily)、[TypeScript](https://github.com/trending/typescript?since=daily)、[JavaScript](https://github.com/trending/javascript?since=daily)、[Rust](https://github.com/trending/rust?since=daily)、[Go](https://github.com/trending/go?since=daily)、[C++](https://github.com/trending/c++?since=daily)、[C](https://github.com/trending/c?since=daily)、[Shell](https://github.com/trending/shell?since=daily)、[Notebook](https://github.com/trending/jupyter-notebook?since=daily)。

## X：近期官方原帖与有限用户反馈可读

身份链：[Orca 固定 README](https://github.com/stablyai/orca/blob/793dd75aa78902f328be633ec0dff17550b74cb3/README.md)直接链接 [@orca_build](https://x.com/orca_build)，账号又回链相同仓库。原生 HTTP 可读以下正文；日期按页面显示，不自行换算页面时区或当作今日首发。

| 原帖 | 页面日期 / 本轮累计 Views | 内容与证据边界 |
| --- | --- | --- |
| [官方视频标注演示宣传](https://x.com/orca_build/status/2131533376985411757) | Last edited 2026-12-11；**22.1K**，取整 | 作者称用 GPT-6.3-Astra 一次生成演示视频；本轮未播放，不能采为模型能力基准。有限回复有称赞，也有用户询问 Codex 上下文容量 / 交接体验；后者未独立复现，不能归纳为普遍故障。 |
| [官方转介节日主题](https://x.com/orca_build/status/2131841729712288122) | 2026-12-12；**1,551** | 链接社区作者作品；是主题更新观察，不证明 bots 权限和工作流通过验收。 |
| [Peter Cruckshank 原帖](https://x.com/PeteCapeCod/status/2131806587366814079) | Last edited 2026-12-12；**1,661** | 作者自述制作 / 使用明暗主题，官方转介能核关联；不是独立整体产品评测。本轮未安装插件。 |

未取得足以单列的 khazix-skills / LU 当前关联原帖。搜索返回的无关金融、娱乐内容已排除，不以其他项目热度补缺，不声称存在大规模争论。

## Instagram：只核到宽泛标签聚合

[aiagents](https://www.instagram.com/explore/tags/aiagents/)与 [localai](https://www.instagram.com/explore/tags/localai/) 均 HTTP 200 后转 popular 聚合，只读到标签标题、宽泛累计 reels 数和登录界面；没有可核项目原帖、日期、评论或互动量，记 C 级。

不把标签总量套给三项项目，不沿用旧数值，不从登录限制推断平台没有讨论。本轮没有建立三项项目的 Instagram 官方身份链。

## YouTube：一条近期第三方周榜，排除已失效旧候选

[Orca Gained 18,651 Stars This Week (Top 10 AI Repos)](https://www.youtube.com/watch?v=2wdk-LjppnQ)，AI Repos Explained，原生 watch 元数据日期 **2026-12-11**、累计 **9 views**；[oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=2wdk-LjppnQ&format=json)核标题 / 频道。描述指向 stablyai/orca，采用其项目关联，不采标题中的周增作为今天官方 daily，也不把第三方排行榜当独立产品测试。

播放器 LOGIN_REQUIRED，未完整观看、试听或读取完整评论；本轮没有可采用的 LU 同项目视频样本。

搜索还返回旧 [KKKKhazix/khazix-skills 视频](https://www.youtube.com/watch?v=oZE8zhwJ8R0)，摘要称 06-02、17 views；实际 watch 的 player ERROR，说明关联账号已终止，[oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=oZE8zhwJ8R0&format=json) HTTP 404。因此排除其元数据和热度，不把搜索缓存当当前可复核视频。

## 讨论与争议：授权、隔离和版本决定结论

以下主要是固定实现 / 文档引出的工程问题，除 X 有限回复外，不声称为广泛社媒争议。

| 问题 | 已核证据 | 仍需验证 |
| --- | --- | --- |
| 多助手“只读审查”是否限制写入 | cast.py 的 Codex workspace-write、Claude 平台差异与 ACP 自动批准，加事后目录比对。 | 固定宿主权限、网络 / 外部副作用、脏目录和超时回收，不以提示充当 OS 隔离。 |
| 清理技能是否能自行删用户内容 | 扫描与删除分开，本地服务有 token / Host / 白名单和黄灯仅移废纸篓；neat-freak 对生成记忆只读。 | 真实路径归属、拒读遗漏、链接变化、授权范围与恢复。 |
| 分享 bot 是否仅分享聊天 | Orca 文档默认 Full access，受邀提问者用 bot 所在电脑的访问能力并可批准。 | Ask 模式、已有会话、连接器最小权限、撤权和真实发送 / 发布。 |
| LU 是否仍完全没有系统沙箱 | 3.1.5 / 3.1.6 已有默认关闭的 macOS / Linux OS 沙箱，Windows 所核构建仍不支持。 | 平台探测、网络开关、命令批准、MCP 和真实越界拒绝；旧手册不能替代版本核对。 |
| 下载有 checksum 是否代表整体安全 | 目录模型 / 特定依赖有固定校验，独立制品签名与模型许可另有边界。 | 实际包、供应链、权重 revision、模型行为及备份恢复。 |
| 一次调用或摘要重试是否可控成本 | cast 默认超时非费用上限；Orca 今日费用有覆盖条件；LU 发行称修复 Cloud 摘要计费故障。 | 各 provider 实扣、并行 / 重试、摘要换模型和停止后的后台费用。 |

## 验证范围与接续

- 三份项目页均含七节，同步首页三个既有分类、最新日报与实际项目总数，TODO 记录接续。
- 本轮为公开资料与指定文件静态核查；未安装上游、调用子助手 / 模型、读取用户凭据、扫描磁盘、运行删除服务、登录 / 配对 / 导入 cookie、连接业务账号、创建 VM、部署或下载独立制品 / 权重 / 媒体，未完成视听或安全 / 性能验收。
- 下一轮优先 context-mode 原位刷新与 minimax-code 身份 / 版本核读；all-uncensored-ai 保留独立候选口径。继续处理同名 skills / openui 键，真实权限、恢复、费用与社媒原帖仍需独立补证。
- 检查通过：21 个项目章节、日报七节 / 四平台、三个分类、1,101 个实际目录与 440 个本地链接；63 个正文来源 / 入口中 62 个 HTTP 200，唯一 404 是已明示排除的旧视频 oEmbed。六文件 Markdown lint、空白与 bash 示例语法通过；AGENTS.md 原修改哈希未变。仅提交本轮六文件，推送后另核远端 SHA。
