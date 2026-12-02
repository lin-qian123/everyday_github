<!-- markdownlint-disable MD013 -->

# AI 热点日报｜2026-12-03

- 采样：2026-12-03（Asia/Shanghai）06:58 起。`stars today` 为官方滚动 daily 快照；API stars / forks / open issues、X 互动和视频播放均为累计量，不当作本地自然日增量，不合成跨平台排名。
- 范围：综合、Python、TypeScript、JavaScript、Rust、Go、C++、C、Shell、Jupyter Notebook 十个官方 daily 页。有界抽样后，选择三项已收录 AI 工具原位刷新；没有为凑新增数量收录通用高热软件，不称三项今日首次上榜或发布。
- 证据：A 为官方榜单、API、固定源码 / 文档；B 为可读原帖、有限回复及原生视频元数据 / oEmbed；C 为登录及宽泛主题入口。作者宣传、静态发现与本轮实测分开。
- 获取：Web 直开 Trending 失败，原生 HTTP 十页均 200；GitHub 连接器核身份、默认提交、Release / tag。OpenSRE、CLI-Anything tree 完整非截断，AFFiNE 只读根树与指定文件；其官网及三份文档原生 HTTP 403，Web 可读；部分 GitHub 文件展示页返回 503，项目指南改用同 SHA 的官方 raw 文本，文件路径未变。
- 去重：核 `projects/`、owner/repo 和 repository ID `1176011916` / `519859998` / `1133141258`，均复用原目录。项目总数仍为 **1,083**，补齐 / 更新两个既有分类导航；保留用户 AGENTS.md 修改和历史身份待办。

## 今日重点

- **CLI 工具预检要区分已就绪与可安装。** CLI-Anything 综合 daily +578；Matrix 会把 Agent 可安装后备计入覆盖。Hub 0.4.1、v0.4.0 Release、远程目录及真实应用分别固定。[七节指南](../../projects/CLI-Anything/README.md)
- **知识库升级先认清版本与数据路径。** AFFiNE 综合 daily +466；稳定 0.27.4、beta、canary 并存，0.27 涉及客户端兼容、配置和持久目录。local-first 不代表 BYOK 自动离线。[七节指南](../../projects/AFFiNE/README.md)
- **CI 诊断与修复是不同权限。** OpenSRE 综合 daily +303；当前主打 CI/CD 调查及修复，交互默认 High 与 headless 默认拒绝写工具不同，repair loop 能推送代码。[七节指南](../../projects/opensre/README.md)

## GitHub：三项既有指南更新

| 项目 | 官方 daily | API 累计 stars / forks / open issues | 版本与身份 |
| --- | --- | --- | --- |
| [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | 综合 **+578** | 69,937 / 6,558 / 375 | main `34f5195`，09-22 UTC；最新 Release v0.4.0，06-25；Hub 源码 / PyPI 0.4.1。ID `1176011916`。 |
| [toeverything/AFFiNE](https://github.com/toeverything/AFFiNE) | 综合 **+466** | 81,722 / 6,131 / 682 | 默认 canary `5b779b4`，12-01 UTC；稳定 v0.27.4 / 08-18，另有 beta 与 canary 预发行；分目录许可，API NOASSERTION。ID `519859998`。 |
| [Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) | 综合 **+303** | 17,577 / 2,393 / 39 | v0.1.2026.12.2，12-02 UTC；tag / main 同为 `804081b`，源码提交 11-30；Apache-2.0、public alpha。ID `1133141258`。 |

open issues 含 PR；同仓跨榜不累加。CLI 仓库 Apache-2.0 与 Hub MIT 包元数据分别记录；AFFiNE 按根 / 后端许可文本判断，不能简化为全仓 MIT。完整 SHA、固定来源和命令见各指南。版本 / manifest / 注册表的静态读取不等于二进制、后端运行或安全验收。

综合榜其他高热 AI 项目已有档案，本轮只记热度，未重验其旧指南：

| 项目 | 综合 daily 增星 | 观察边界 |
| --- | --- | --- |
| [Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) / [解读](../../projects/Claude-BugHunter/README.md) | +1,593 | 关注度不证明目标授权、漏洞有效或已复现。 |
| [superpowers](https://github.com/obra/superpowers) / [解读](../../projects/superpowers/README.md) | +975 | 流程按任务规模采用，热度不决定流程成本。 |
| [firecrawl](https://github.com/firecrawl/firecrawl) / [解读](../../projects/firecrawl/README.md) | +842 | 可抓取、可使用、内容可信分别判断。 |
| [diagram-design](https://github.com/cathrynlavery/diagram-design) / [解读](../../projects/diagram-design/README.md) | +807 | 规范与生成图的可读性分别验收。 |
| [autoclip](https://github.com/zhouxiaoka/autoclip) / [解读](../../projects/autoclip/README.md) | +793 | 成功生成不等于成片完整视听验收。 |

NGINX +130、Ghost-Downloader-3 +771 未仅因榜单热度归为 AI 项目。官方入口：[综合](https://github.com/trending?since=daily)、[Python](https://github.com/trending/python?since=daily)、[TypeScript](https://github.com/trending/typescript?since=daily)、[JavaScript](https://github.com/trending/javascript?since=daily)、[Rust](https://github.com/trending/rust?since=daily)、[Go](https://github.com/trending/go?since=daily)、[C++](https://github.com/trending/c++?since=daily)、[C](https://github.com/trending/c?since=daily)、[Shell](https://github.com/trending/shell?since=daily)、[Notebook](https://github.com/trending/jupyter-notebook?since=daily)。

## X：AFFiNE 近期宣传与有限异议

[官网](https://affine.pro/)链接 AFFiNEOfficial 账号；[账号页](https://x.com/AFFiNEOfficial)和两条原帖可读，以下互动取原帖带标签数据，不靠数字位置猜测。页面时间不推定时区。

| 原帖 | 本轮可核累计量 | 内容及边界 |
| --- | --- | --- |
| [11-29：80,000 GitHub stars](https://x.com/AFFiNEOfficial/status/2126955775784587685) | **975 views / 22 likes / 1 repost / 4 replies** | 项目里程碑，不是当日增长或用户规模。 |
| [11-27：y-octo / Rust CRDT](https://x.com/AFFiNEOfficial/status/2126192688798273706) | **5,978 views / 77 likes / 1 repost / 6 replies** | 作者宣称最高 12.5× 编辑速度、21× 内存改善和 6.3× 轨迹重放；本轮未取得完整基准条件或复跑。 |

仅核到部分回复：[一名用户](https://x.com/_vohes/status/2126982471581655436)批评 bug / 慢并对比另一产品，未提供版本和复现步骤；[另一名用户](https://x.com/ArmelDjimo/status/2126456579524301035)问为何不用 Loro；[维护方回复](https://x.com/AFFiNEOfficial/status/2126196382658871742)称细节将随新版本发布。三者不构成完整评论样本，不将个人体验写成普遍结论，也不把宣传指标归到当前稳定版。

[OpenSRE 官网](https://www.opensre.com/)回链 [open_sre 账号](https://x.com/open_sre)，本轮可读列表最新展示至 8 月，只作历史账号入口；[opensre 实时搜索](https://x.com/search?q=opensre&f=live)转登录。未取得 OpenSRE / CLI-Anything 的当日项目级可核原帖，不推断平台没有讨论。

## Instagram：登录与主题聚合的证据缺口

- [affine_official 同名候选](https://www.instagram.com/affine_official/)转登录，未确认项目官方回链，也未读到帖子、日期或互动；不以名称相似确认身份。
- [aiagents 标签](https://www.instagram.com/explore/tags/aiagents/)HTTP 200 后转 popular，标题 **129K reels**。这是宽泛主题累计约数，不能分配给本轮项目或称为今日热度。
- 本轮没有三项的项目级当日帖或评论证据；记为 C 级访问缺口，不沿用旧计数为项目背书。

## YouTube：两项历史内容，核元数据而未观看

| 视频 | 本轮原生页 / oEmbed 核验 | 解释边界 |
| --- | --- | --- |
| [HKUDS/CLI-Anything - Gource visualisation](https://www.youtube.com/watch?v=c3o9JEbDf0o) | Gourcer；**2026-05-20 / 97 views**；[oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=c3o9JEbDf0o&format=json)匹配标题 / 作者。 | 描述直链同一仓库，是第三方提交历史可视化；不证明 CLI 功能、测试、0.4.1 或今日热度。 |
| [I Replaced Notion With THIS — Self-Hosted & I Own Everything](https://www.youtube.com/watch?v=Of0A-CcJXjQ) | Prompt Engineer 48；**2026-07-06 / 788 views**；[oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=Of0A-CcJXjQ&format=json)匹配。 | 描述链接 AFFiNE 自托管指南并披露 Hostinger 赞助；早于 0.27.4，不用其“一键 / 无订阅”叙述替代当前许可、升级和 AI 成本核验。 |

搜索摘要中的较旧播放量和作者显示名未作为当前值。CLI 视频播放器要求登录以确认非机器人；本轮均未播放、下载媒体、完整观看或采集评论，也未取得 OpenSRE 的当日视频证据。

## 讨论与争议：可安装、可升级、可自动修复各指什么

除上述有限 X 回复和上游已合并 PR，以下为**静态发现 / 工程判断**，不冒称社媒共识或本轮复现实验。

| 问题 | 可核证据 | 实践含义 |
| --- | --- | --- |
| Matrix 无缺口是否等于环境已经就绪 | CLI `covered` 包含 available 或 agent-installable provider。 | 分别记录就绪、可安装及未托管依赖，跑真实输出任务。 |
| “100% 测试通过”是否覆盖全软件 | CLI README 总数 2,461 / 2,464 混用，分项 1,732+579+19=2,330，另有 skipped。 | 重算目标后端实际执行分母，不推断全部测试失败。 |
| 自托管升级是否只是替换镜像 | AFFiNE 官方升级指南涉及卷路径、数据库连接、自动迁移和备份。 | 固定版本并先演练恢复，避免把空目录误当原数据损坏。 |
| 自托管 AI 是否全部离线且许可统一 | BYOK 仍调用 provider；根 MIT、后端 EE / CE MPL 分层。 | 按数据流、功能和具体目录核，不用宣传标题代替。 |
| 供人 review 是否意味着每次写入前审批 | OpenSRE REPL 默认 High；headless 写 / external 工具默认拒绝，有单次 allowlist。 | host、工具、排程与实际 push 权限分别验证。 |
| 一项安全修复是否证明全系统安全 | [OpenSRE PR #7174](https://github.com/Tracer-Cloud/opensre/pull/7174)修 patch staging / 网关依赖，作者报 80 项相关测试。 | 标明作者报告与未复跑范围，另核日志、凭据、审批和恢复。 |

## 验证范围与接续

- 原位更新三项七节指南，首页补齐 CLI-Anything / AFFiNE 导航并更新 OpenSRE 简介与解读链接；复用 Agent 框架、办公应用两个分类。实际目录 **1,083 → 1,083**，没有新增目录。
- 核三个 repository ID、默认 SHA、发行列表及 tag commit；固定源码、PyPI 元数据和滚动官方文档为静态证据。AFFiNE 只核根树 / 指定文件；未把根树非截断称作完整递归审计。
- 已通过 21 个项目章节、日报七节 / 四平台、两个分类与 1,083 个目录核对；408 个本地链接存在。73 个来源 / 访问入口中 69 个 HTTP 200，另 4 个为已披露且经 Web 可读的 AFFiNE 官网 / 文档 403。六文件 Markdown lint 和 diff 空白检查通过；仅发布本轮文件，保留原 AGENTS.md 修改。
- 接续：CLI 固定注册表 / 后端、预检分母、依赖 / 许可与真实输出；AFFiNE 兼容矩阵、旧目录迁移 / 恢复、BYOK / 多端和性能；OpenSRE 审批 / push / 排程、prompt / session 日志与故障金标；补充同日完整社媒和视频内容证据。
- 本轮未安装运行上游、读取用户凭据、登录授权、调用模型、连接生产 / Actions、操作软件或用户乐谱、写 PR / 云资源、迁移数据库、下载独立二进制 / 数据集 / 权重 / 媒体或完整观看视频。
