<!-- markdownlint-disable MD013 -->

# AI 热点日报｜2026-12-01

- 采样：2026-12-01（Asia/Shanghai）07:04 起。GitHub `stars today` 是官方滚动 daily 快照；API stars / forks / open issues、X 互动及视频播放为累计量，不当作本地自然日增量，不合成跨平台排名。
- 范围：综合、Python、TypeScript、JavaScript、Rust、Go、C++、C、Shell、Jupyter Notebook 十个官方 daily 页。有界抽样后补录两项语言榜基础项目，另从 11-30 一手公告补录 GenFocal 所在仓库；不称三项今天首次上榜 / 发布。
- 证据：A 为官方榜单、API、固定源码与项目文档；B 为可读原帖 / 部分回复和原生视频元数据 / oEmbed；C 为登录 / 标签等受限入口。静态核读、作者宣传与工程判断分别表述。
- 获取：Web 直开 Trending 受限，改用原生 HTTP，十页均 200。广搜只作发现，技术结论回到上游；连接器核身份、SHA、发行 / tag 和 tree，固定文本、X 与视频元数据经 HTTP 核读。Google Research 仅查根 tree 与指定子目录，另两项完整 tree 未截断，不把目录枚举当全仓审计。
- 去重：核 `projects/`、owner/repo、三个 repository ID `151619717` / `263727855` / `602199477`，未见既有同身份主档；Google Research 的集合与 swirl-dynamics 分开建档。保留历史身份待办和用户原有 `AGENTS.md` 修改。

## 今日重点

- **近期宣传与原始开放时间分开。** Google Research 的 11-30 GenFocal 公告链接 `swirl-dynamics`，其 GenFocal-Stable 发行却在 7 月；项目是概率气候降尺度，不能按同日期风暴图当逐日预报验证。[七节解读](../../projects/swirl-dynamics/README.md)
- **大表可 spill，仍需核完整执行计划。** Polars 在 Rust daily +19，Python 2.2.0 增加 out-of-core joins；CPU OSS、GPU backend、Nanook / Ray 和文档 MCP 是不同配置与权限面。[七节解读](../../projects/polars/README.md)
- **研究集合的新提交只说明局部变化。** Google Research 在 Notebook daily +16，最新是某子项目 checkpoint 补丁；文件存在性检查不等于全状态可恢复，也不覆盖所有 adapter-only 训练。[七节解读](../../projects/google-research/README.md)

## GitHub：两项语言榜补档、一项公告发现

| 项目 | 本轮信号 | API 累计 stars / forks / open issues | 版本与身份 |
| --- | --- | --- | --- |
| [google-research/google-research](https://github.com/google-research/google-research) | Notebook daily **+16** | 39,607 / 8,545 / 2,026 | master `d726dac`，11-30 UTC；Releases 空；根说明源文件 Apache-2.0 / 仓库数据 CC BY 4.0；ID `151619717`。 |
| [pola-rs/polars](https://github.com/pola-rs/polars) | Rust daily **+19** | 40,605 / 3,281 / 2,886 | Python py-2.2.0 / PyPI 2.2.0，11-24；main `3894d7f` 另计；MIT；ID `263727855`。 |
| [google-research/swirl-dynamics](https://github.com/google-research/swirl-dynamics) | 11-30 官方 GenFocal 公告；**无本轮 daily 日增证据** | 100 / 20 / 40 | main `2371d8f`；GenFocal-Stable 07-08 / `d9db776`；API NOASSERTION，实际许可按代码 / 数据区分；ID `602199477`。 |

open issues 含 PR。Polars 是通用数据处理配套工具；Google Research 是研究代码集合，两者不是今天新出的 AI 模型。GenFocal 的官方公告链接的是 swirl-dynamics 内的具体目录，不能把它的互动量归入同组织的 google-research 集合。三项完整 SHA 与固定技术来源见各解读。

综合榜 AI 项目已有档案，本轮记录信号而未重验旧指南：

| 已建档项目 | 综合 daily 增星 | 观察边界 |
| --- | --- | --- |
| [Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) / [解读](../../projects/Claude-BugHunter/README.md) | +1,514 | stars 不证明发现有效、授权充分或漏洞已复现。 |
| [superpowers](https://github.com/obra/superpowers) / [解读](../../projects/superpowers/README.md) | +910 | 关注度不决定每个任务的流程规模。 |
| [firecrawl](https://github.com/firecrawl/firecrawl) / [解读](../../projects/firecrawl/README.md) | +796 | 内容可抓取与可信、可使用须分别核。 |
| [last30days-skill](https://github.com/mvanhorn/last30days-skill) / [解读](../../projects/last30days-skill/README.md) | +768 | 多平台汇总仍受每个平台来源可读性约束。 |
| [autoclip](https://github.com/zhouxiaoka/autoclip) / [解读](../../projects/autoclip/README.md) | +737 | 发布功能与实际成片质量分开。 |

未仅因 NGINX +145、Ghost-Downloader-3 +815 的综合榜热度便将其当 AI 项目。官方来源：[综合](https://github.com/trending?since=daily)、[Python](https://github.com/trending/python?since=daily)、[TypeScript](https://github.com/trending/typescript?since=daily)、[JavaScript](https://github.com/trending/javascript?since=daily)、[Rust](https://github.com/trending/rust?since=daily)、[Go](https://github.com/trending/go?since=daily)、[C++](https://github.com/trending/c++?since=daily)、[C](https://github.com/trending/c?since=daily)、[Shell](https://github.com/trending/shell?since=daily)、[Jupyter Notebook](https://github.com/trending/jupyter-notebook?since=daily)。

## X：近期原帖与有限用户反馈

[Polars 官网](https://pola.rs)链接 [DataPolars](https://x.com/DataPolars)，[Google Research 官网](https://research.google)链接 [GoogleResearch](https://x.com/GoogleResearch)；账号关联由上游链接确认。以下原帖 HTTP 200，正文、日期与带标签互动可读；采用原帖精确累计数，不混用主页缩写，页面时间不推定时区。

| 原帖 | 本轮可核累计量 | 内容与边界 |
| --- | --- | --- |
| [Polars 2.2 发布](https://x.com/DataPolars/status/2125295153971699788) | 2026-11-24；**5,833 views / 147 likes / 14 reposts / 7 replies**。 | 作者介绍 out-of-core join、SQL 写语句与 Iceberg；[正式公告](https://pola.rs/posts/polars-2-2/)可交叉核，性能仍是上游声明。 |
| [Polars 分布式引擎接入 Ray](https://x.com/DataPolars/status/2123071809113243873) | 2026-11-18；**5,343 views / 131 likes / 13 reposts / 0 replies**。 | 文本明确面向 ML 预处理；[链接公告](https://pola.rs/posts/ray-actors/)要求 Nanook service account 与单独包，不等于本地 MIT 库自动获得分布式服务。 |
| [Google Research 介绍 GenFocal](https://x.com/GoogleResearch/status/2127486508605358209) | 2026-11-30；**3,908 views / 36 likes / 7 reposts / 1 reply**。 | [短链落地官方文章](https://research.google/blog/bringing-climate-risk-into-focus-with-genfocal/)再链接 swirl-dynamics；这是近期可读宣传信号，不是今日新增播放 / 已复现实验。 |

Polars 发布帖下本轮读到三条回复：[Matt Harrison](https://x.com/__mharrison__/status/2125296180989149436)提到自己的教程刚更新至 2.1，[Leon](https://x.com/LamedB/status/2125298893319741819)关注 Parquet KMS 集成，[一位用户](https://x.com/snappercayt/status/2125472365198860614)欢迎 SQL 更新。只说明有限用户关注版本跟进、集成与 SQL，不扩大为性能共识或普遍争议；未取得完整七条回复，也未取得 GenFocal 那一条回复的内容。未采到 google-research 集合本身的当日可核原帖。

## Instagram：标签可读，项目讨论未闭环

- [aiagents 标签](https://www.instagram.com/explore/tags/aiagents/)HTTP 200 后转 popular 页，标题 **129K reels**；是宽泛主题累计约数，不能指向本轮项目或本日增长。
- [polars 标签](https://www.instagram.com/explore/tags/polars/)HTTP 200 后转 popular 页，标题 **149K reels**；没有逐帖内容、日期和与 Python 查询引擎的身份关联，存在同词混淆，**不作为 Polars 项目热度**。
- 本轮没有取得三项的可独立核实项目帖、评论或当日互动。以上是 C 级访问记录；不能由缺口推断平台没有讨论。

## YouTube：历史 Polars 教程的元数据

[Polars for Data Analysis in Python（Kimberly Fessel）](https://www.youtube.com/watch?v=5V_MvnwTVwc)原生 watch 页 HTTP 200。播放器提示登录以确认非机器人，但嵌入的 `ytInitialData` 仍给出标题、作者 **Data Umbrella**、首播 **2024-10-08** 和 **4,356 views**；[oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=5V_MvnwTVwc&format=json)独立核对相同标题 / 作者。

这是一条历史第三方 Polars 教程入口，累计播放不能当今天热度；本轮未播放、完整观看或采视频评论，不能用它验证 2026 年 2.2 API、Nanook、MCP 或 GenFocal。没有为另外两项取得项目级当日 YouTube 证据。

## 讨论与争议：版本、数据与“完整”的定义

除上文列出的有限回复，以下均为官方资料引出的**工程判断 / 待验问题**，不是社媒共识，也不声称已有安全事故。

| 问题 | 已核证据 | 实践含义 |
| --- | --- | --- |
| 近日公告是否就是新开源 | GenFocal 公告 11-30，稳定发行 07-08，main 又是另一 SHA。 | 分开宣传时间、发行时间和具体实验快照。 |
| checkpoint “完整”指什么 | Google Research 局部补丁检查文件 / 索引存在，并排除 adapter-only；未验证内容和所有恢复状态。 | 在目标任务、存储和抢占条件下测试；不推广成全仓训练可恢复保证。 |
| lazy / streaming 是否始终低内存、只读 | Polars 有算子回退 / 物化，2.2 SQL 有表与 catalog 写入，序列化 UDF 还涉及 pickle。 | 核实际执行计划、输出量、临时磁盘和数据权限；文档 MCP 不是执行隔离。 |
| GenFocal 示例是否直接复现论文 | debiasing 示例小于论文模型，SR 配置说明不同；验证时段文字与 test 图注尚待消歧。 | 固定阶段配置、时间 / member holdout、归一化与独立评价；不能先宣布复现成功或已经泄漏。 |
| 800 个输出是否独立证据 | 上游是 100 个 LENS members × 8 个条件 SR samples。 | 分层报告不确定性，不把所有输出当独立气候模式。 |

## 验证范围与接续

- 三份七节指南复用 AI 学习、模型 / 训练基础设施两个既有分类；目录 `1079 → 1082`，首页最新日报、分类、计数和 TODO 同步。
- 核 repository ID、默认 SHA、发行和 tag commit；Polars Python tag / PyPI / main 与 GenFocal tag / main 分开。技术判断限固定文件，未完整精读论文、审计全仓或验证发行制品内容。
- 已通过 21 个项目章节、日报七节 / 四平台、两个分类与 1,082 个目录核对；402 个受影响本地链接存在，69 个来源 / 访问状态 URL 均 HTTP 200（登录或标签入口仍不当作项目内容）。六文件 Markdown lint 与 diff 空白检查通过；发布时仅提交本轮文件，推送后核本地与远端 master 一致。
- 接续：研究集合具体任务的环境 / 数据划分 / 恢复；Polars 2.2 迁移、执行计划 / 资源与权限；GenFocal 配置 / 许可 / 时段与分层评价；当日社媒原帖、完整评论及指定视频内容。
- 本轮为文档维护与静态 / 元数据核验，未安装运行上游、登录授权、读取用户凭据、连接数据源、写数据库 / 云资源、调用模型、训练采样或下载独立数据集、权重、二进制及媒体。
