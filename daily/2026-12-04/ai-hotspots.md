<!-- markdownlint-disable MD013 -->

# AI 热点日报｜2026-12-04

- 采样：2026-12-04（Asia/Shanghai）06:58 起。官方 `stars today` 是滚动 daily 快照；API stars / forks / open issues、X 互动和视频播放是累计量，不当作本地自然日增量，不做跨平台排名。
- 范围：综合、Python、TypeScript、JavaScript、Rust、Go、C++、C、Shell、Jupyter Notebook 十个官方 daily 页。新增一项 AI 派生项目、原位刷新两项旧指南；“首次建档”不等于今日首次上榜或发布。
- 证据：A 为官方榜单、API、固定源码 / 文档；B 为可读原帖、有限回复、原生视频元数据及 oEmbed；C 为登录与宽泛聚合入口。作者宣称、静态发现及本轮实测分开。
- 获取：Web 工具直开 Trending / 部分社媒失败，原生 HTTP 十榜均 200，X 与 YouTube 的部分公开 HTML 可读。GitHub 连接器核身份、SHA、发行 / tag 和非截断 tree；Cursor raw README 原生请求曾 429，改由连接器读取同 SHA。crates.io API 首次不能解析 JSON，复查 HTTP 403 / 空正文；Local 仅报告源码 manifest，未确认发布状态与包内容。
- 去重：核 `projects/`、owner/repo 和 ID `1403307052` / `1140229822` / `787076358`。artex-global 自述 ARTEX 派生，独立 ID 不当作原项目改名；旧 ARTEX 仅补 404 状态及关联入口。目录 **1,083 → 1,084**，复用三个分类，保留用户 AGENTS.md 修改。

## 今日重点

- **Firecrawl Local 默认仍可出云。** 综合 daily +969；Local、完整自托管、Cloud / Alexandria 的能力、鉴权和持久化分别核。X 新解析宣传引出保留条款和本地运行疑问。[更新指南](../../projects/firecrawl/README.md)
- **插件目录格式与业务权限分开。** Cursor plugins 综合 daily +287；固定目录 165 条，最新 Publer 例子包含真实社媒发布 / 删除，客户端兼容、OAuth 角色和执行批准需分别验证。[更新指南](../../projects/plugins/README.md)
- **派生版与原项目、主线与发行分别识别。** artex-global Go daily +129；新增多语言 / 防御资料解读，最新正式 tag 尚未包含主线自更新源修复。[新指南](../../projects/artex-global/README.md)

## GitHub：一项新增，两项刷新

| 项目 | 官方 daily | API 累计 stars / forks / open issues | 版本及边界 |
| --- | --- | --- | --- |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | 综合 **+969** | 216,210 / 11,534 / 879 | main `dcff969`，12-03 UTC；GitHub 最新 v2.11.0，06-19；Local manifest 0.1.1 单独发布，不能混作统一版本。 |
| [cursor/plugins](https://github.com/cursor/plugins) | 综合 **+287** | 21,357 / 2,532 / 748 | main `4d76584`，12-03 UTC；无 GitHub Releases；Publer manifest 1.0.0、最低 Cursor 3.13.0。根 README MIT，API 未识别统一许可。 |
| [jiwoochris/artex-global](https://github.com/jiwoochris/artex-global) | Go **+129** | 5,797 / 4,317 / 20 | main `06b36d7`，11-19 UTC；v0.3.15-global.1，10-13；AGPL-3.0，另有用途要求。 |

open issues 含 PR；同仓跨榜不累加。完整 SHA、tag commit 和固定文件来源见指南。API 的 `fork: false` 不否定 README 声明的源码派生关系。原 [ARTEX API](https://api.github.com/repos/Autumn-27/ARTEX) 本轮 404，仅表示当前公开访问失败，不判断删除或私有化。

综合榜其他已建档项目只记本次热度，未重验旧指南：

| 项目 | 综合 daily | 观察边界 |
| --- | --- | --- |
| [Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | +1,418 | 热度不证明授权、漏洞有效或已复现。 |
| [superpowers](https://github.com/obra/superpowers) | +906 | 流程采用仍需匹配任务规模。 |
| [diagram-design](https://github.com/cathrynlavery/diagram-design) | +761 | 规范与成图可读性分开验收。 |
| [autoclip](https://github.com/zhouxiaoka/autoclip) | +702 | 成功生成不等于完整视听验收。 |
| [last30days-skill](https://github.com/mvanhorn/last30days-skill) | +687 | 聚合发现与原帖证据仍需区分。 |

NGINX +119、Ghost-Downloader-3 +834 未仅因热度归为 AI 项目。入口：[综合](https://github.com/trending?since=daily)、[Python](https://github.com/trending/python?since=daily)、[TypeScript](https://github.com/trending/typescript?since=daily)、[JavaScript](https://github.com/trending/javascript?since=daily)、[Rust](https://github.com/trending/rust?since=daily)、[Go](https://github.com/trending/go?since=daily)、[C++](https://github.com/trending/c++?since=daily)、[C](https://github.com/trending/c?since=daily)、[Shell](https://github.com/trending/shell?since=daily)、[Notebook](https://github.com/trending/jupyter-notebook?since=daily)。

## X：Firecrawl 的速度宣传与有限用户疑问

[Firecrawl 官网](https://www.firecrawl.dev/)回链 [firecrawl 账号](https://x.com/firecrawl)。两条原帖可读，以下取原帖带标签字段，日期按页面显示，不推定页面时区：

| 原帖 | 可核累计量 | 内容与边界 |
| --- | --- | --- |
| [12-03：文件解析](https://x.com/firecrawl/status/2128537034008461805) | **68,080 views / 885 likes / 65 reposts / 42 replies** | 作者称低于 5 ms、比开源替代快 100×、平均 PDF 便宜 42×；本轮未核完整基准、计价样本或重跑。 |
| [12-02：Local crawl](https://x.com/firecrawl/status/2128169597937266930) | **314,178 views / 2,546 likes / 195 reposts / 122 replies** | 作者称 100 页 550 ms、比自托管快 20×、峰值内存少 9×；不当作所有站点端到端表现。 |

仅读到部分回复：[用户问基础计划保留多久、是否另用上传资料](https://x.com/kingdrale/status/2128587843928985942)，[另一人问能否本地运行](https://x.com/AKATVA93/status/2128541978853863845)；Local 帖下有人问[站点限流是否允许该速度](https://x.com/toriodev/status/2128184674199519629)、[是否提供代理及封禁风险](https://x.com/lutjenlee/status/2128231625896984599)。这些是用户疑问，不证明资料被永久保留、用于训练、已被封禁或存在普遍缺陷；本轮未读到完整答复，亦非完整评论样本。

[Cursor Marketplace](https://cursor.com/marketplace)仍链接 [cursor_ai](https://x.com/cursor_ai)，该入口本轮 404，原因未知；未用同名账户替代。没有取得 Cursor plugins / artex-global 的同日项目级原帖，不推断平台没有讨论。

## Instagram：官方入口可识别，帖子仍需登录

- 官网回链的 [firecrawl_dev](https://www.instagram.com/firecrawl_dev/)转登录；候选 [firecrawl](https://www.instagram.com/firecrawl/)也转登录，未将候选当官方账号。
- [aiagents 标签](https://www.instagram.com/explore/tags/aiagents/)转 popular，标题 **129K reels**，仅为宽泛主题累计约数，不能分配给本轮项目或算今日热度。
- 本轮未读到相关项目的具体帖子、日期、互动或评论，记为 C 级访问缺口。

## YouTube：近期官方 Alexandria 视频，核元数据未观看

[官网](https://www.firecrawl.dev/)链接 [Firecrawl_dev 频道](https://www.youtube.com/@Firecrawl_dev)。[Introducing Firecrawl Alexandria - The 113M-Source Library Your AI Agent Needs](https://www.youtube.com/watch?v=h9hGvobVeNA) 的原生页显示 **2026-12-02 / 13,615 views**；[oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=h9hGvobVeNA&format=json)核对同一标题、作者和频道。搜索列表亦为该频道、时长 5:32，但不把列表当播放证据。

描述直链同一 GitHub 仓库及 Alexandria 资源，并含额外 credits 优惠码；“113M 来源”等为作者宣传，未独立核数据提供方清单或有效覆盖。播放器返回 `LOGIN_REQUIRED`，要求确认非机器人；本轮未播放、下载、完整观看或采集评论。视频时间早于当天采样，不称今天新发布或今日新增 13,615 播放。

## 讨论与争议：格式、本地与修复各自意味着什么

除上面可读用户回复，以下为**静态发现与工程判断**，不冒称社媒共识或本轮复现实验。

| 问题 | 可核证据 | 实践含义 |
| --- | --- | --- |
| 本地工具是否默认全部本地处理 | Firecrawl Local 文档与 cloud.rs 定义默认云回退、search / off 模式。 | 按命令、目标与配置核出网，区分本地处理与云服务。 |
| 相同 API 是否等于相同恢复能力 | Local 作业在内存，自托管文档另列无鉴权默认和持久卷待配置。 | 分开测试重启、鉴权、保留与恢复。 |
| 插件格式通过是否证明写操作已获批准 | Cursor schema 必需字段只有 name；Publer 描述要求发布前确认。 | 核客户端强制机制、OAuth 角色、预览及实际发布目标。 |
| 多语言是否证明质量等价 | artex-global 用 prompt 指令控制输出，文档承认语言 / 格式漂移。 | 分角色和模型检查输出及证据。 |
| 主线已修复是否代表稳定版已修复 | artex-global main 更新源已改，最新 tag 仍是旧源。 | 对照固定 tag 与二进制，避免把 main 结论归给正式版。 |

## 验证范围与接续

- 新增 artex-global 七节指南，原位刷新 plugins / firecrawl 七节指南，仅给旧 ARTEX 补状态；同步三个既有分类及首页日报入口，项目目录 1,083 → 1,084。
- 三个 ID、默认 SHA、发行列表和两个 tag commit 已核；tree 均非截断，但只抽查指定文件，不称全仓审计。
- 已核 21 个项目章节、日报七节 / 四平台、三个分类、1,084 个目录及 410 个本地链接；65 个来源 / 访问入口中 62 个 HTTP 200，另两项为已披露的 ARTEX API / Cursor X 404，一项为 crates.io API 403。七文件 Markdown lint 与 diff 空白检查通过；仅提交本轮文件，保留原 AGENTS.md 修改。
- 接续：Firecrawl 固定安装包、出云 / 内网边界、格式质量、端到端基准与保留条款；Cursor 目标版本、OAuth 撤销、实际批准 / 发布边界；artex-global 发行修复、独立检测样本及隔离；补充完整社媒和视频内容证据。
- 本轮未安装执行上游、登录授权、读取用户凭据、调用模型、抓取业务内容、访问靶场 / 生产目标、发布社媒、部署 / 改配置、下载独立二进制 / 数据 / 权重 / 媒体或完整观看视频。
