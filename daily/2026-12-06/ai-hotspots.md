<!-- markdownlint-disable MD013 -->

# AI 热点日报｜2026-12-06

- 采样：2026-12-06（Asia/Shanghai）本轮快照；GitHub `stars today` 是滚动 daily，API stars / forks / open issues、X views 和视频播放均为累计量，不换算本地自然日增量，不作跨平台排名。
- 范围：综合、Python、TypeScript、JavaScript、Rust、Go、C++、C、Shell、Jupyter Notebook 十个官方 daily 页；选三项本仓尚未建档的项目。首次建档不表示今天首次上榜或开源，其余项目未全量重审。
- 证据：A 为官方榜单、API、固定源码和产品文档；B 为可读原帖、有限跟帖、原生视频元数据 / oEmbed；C 为登录或尚未确认关联的入口。静态发现、作者报告和本轮实测分别说明。
- 获取：Web 直开 Trending、部分 X / Instagram / YouTube 失败；原生 HTTP 十个榜单均 200，并取得下列 X 原帖和视频页面。搜索混入历史或无关结果，未用自动生成的 X trending 摘要推断当日讨论。
- 去重：核 `projects/` 目录、owner/repo 与 ID `521655652` / `1387088139` / `1032420465`，未见同上游档案；实际目录 **1,087 → 1,090**，沿用三个分类，保留 AGENTS.md 既有修改。

## 今日重点

- **Infisical：不给真实密钥，仍须限制实际访问。** 综合 daily +513；Agent Vault 用代理附加凭据，但默认 Any host、session token、隔离拓扑和日志覆盖有具体边界。[新指南](../../projects/infisical/README.md)
- **Antumi：把多 Agent 组织起来，也要逐入口核权限。** TypeScript daily +51；正式桌面 v0.22.4、beta.3 和手机发行分开，当前群聊默认可优先 bypass，只读讨论规则不等于强隔离。[新指南](../../projects/antumi/README.md)
- **Figma MCP 指南：读设计、写代码与写画布分别验收。** 综合 daily +36；插件 manifest 2.2.257 不等于远程服务版本，接入目录、账户文件权限、读配额与 AI credits 分别核。[新指南](../../projects/mcp-server-guide/README.md)

## GitHub：三项新建档及其他榜单观察

| 项目 | 官方 daily | API 累计 stars / forks / open issues | 版本与核查范围 |
| --- | --- | --- | --- |
| [Infisical/infisical](https://github.com/Infisical/infisical) | 综合 / TypeScript **+513** | 31,928 / 2,721 / 897 | 正式 v0.167.23，main `bcaa9eb`；根目录、docs 子树及固定文件；未部署。 |
| [flyhero/antumi](https://github.com/flyhero/antumi) | TypeScript **+51** | 940 / 133 / 34 | 正式桌面 v0.22.4，较新桌面预发行 v0.22.5-beta.3，main `1629191`；未运行 CLI / 手机 / 平台联调。 |
| [figma/mcp-server-guide](https://github.com/figma/mcp-server-guide) | 综合 / Python **+36** | 2,382 / 303 / 18 | main `3214890`，无 GitHub Releases；plugin / extension 2.2.257；未授权或调用设计服务。 |

open issues 含 PR；同仓跨榜不累加。连接器核三项元数据、主线 SHA、发行及三个 tag commit；Antumi / Figma tree 非截断，仍只是指定文件抽查。Infisical 全仓 recursive tree 获取失败，改查根目录与 7,201 项完整 docs 子树，不称全仓安全审计。

| 其他项目 | daily 快照 | 取舍与边界 |
| --- | --- | --- |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 综合 / Shell +1,117 | 现有 `projects/skills` 是 vercel-labs/skills；保留 owner-aware 键待办，不能称该 owner 已建档或覆盖旧页。 |
| [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | 综合 +1,682 | 已有目录；此次仅记录榜单，未重验设计资产许可与生成质量。 |
| [thesysdev/openui](https://github.com/thesysdev/openui) | 综合 +969 | 已有档案；生成界面和业务动作批准仍需独立验证。 |
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | Python +738 | 已有档案，本轮不重审模型许可、646 语言覆盖或声音效果。 |
| [Niko1221/Strata](https://github.com/Niko1221/Strata) | 综合 / C++ +787 | 尚未建档的候选；未核“所有硬件”支持、实际模型规模和吞吐，不据榜单描述作性能结论。 |
| [stablyai/orca](https://github.com/stablyai/orca) | TypeScript +1,870 | 已有档案；未重核账户、设备和执行权限。 |

Bitcoin 综合 +309 不作为 AI 核心项目强行收录；PaddleOCR 等候选保留后续选择，本轮不声称覆盖全部新热点。

榜单来源：[综合](https://github.com/trending?since=daily)、[Python](https://github.com/trending/python?since=daily)、[TypeScript](https://github.com/trending/typescript?since=daily)、[JavaScript](https://github.com/trending/javascript?since=daily)、[Rust](https://github.com/trending/rust?since=daily)、[Go](https://github.com/trending/go?since=daily)、[C++](https://github.com/trending/c++?since=daily)、[C](https://github.com/trending/c?since=daily)、[Shell](https://github.com/trending/shell?since=daily)、[Notebook](https://github.com/trending/jupyter-notebook?since=daily)。

## X：凭据治理与画布协作，讨论样本有限

Infisical 的[固定上游 README](https://raw.githubusercontent.com/Infisical/infisical/bcaa9eb00f7635c55750b44591fcea2faa40797f/README.md)直接链接 [infisical](https://x.com/infisical)；[Figma 官网](https://www.figma.com/)回链 [figma](https://x.com/figma)，账号关联已核。

| 可读原帖 | 可核累计热度 | 内容与边界 |
| --- | --- | --- |
| [Infisical 12-04：Gartner IAM 活动预告](https://x.com/infisical/status/2128888415756124323) | **424 Views** | 宣传 12-07 至 12-09 的演示，涉及动态 secrets、轮换和 machine identity，以及不给 Agent 原始凭据的访问方式。是活动预告，不证明活动已举行或功能经独立实测。 |
| [Figma 12-03：ChatGPT 中的协作画布](https://x.com/figma/status/2128584174324031709) | **546.2K Views**，原帖约数标签 | 宣布在 ChatGPT 中协作、选元素取得上下文及在 Figma 编辑。是相关产品公告，不等于 mcp-server-guide 新版发布，也未证明 GitHub 增星由此引起。 |

有限跟帖中，[一位用户询问是否已内置到 GPT 应用并认为公告不够清楚](https://x.com/kkrll_kkrll/status/2128586084204568938)，[另一位用户询问 GPT 是否成为画布](https://x.com/YamK_K/status/2128595533178798304)；Infisical 帖下仅读到[邀请到展位交流的回复](https://x.com/kateneuens/status/2128895233874403421)。这些样本支持“部分用户对接入形态有疑问”，不足以代表社群共识、完整争议强度或性能意见。视频 / 图片本轮未播放或逐帧核验。

本轮未取得 Antumi 可确认归属的项目级 X 原帖，不推断平台没有讨论。上述原帖均早于采样日，views 是累计量，不能写成今日传播量。

## Instagram：官方入口登录，未取得项目级互动

- [Figma 官网](https://www.figma.com/)回链 [figma](https://www.instagram.com/figma/)；本轮原生请求跳转到登录页，未取得具体帖子、日期、互动和评论。
- [infisical 同名候选](https://www.instagram.com/infisical/)同样跳转登录；本轮未独立确认该 Instagram 账号的官方归属。
- Antumi 未取得可确认项目关联的具体 Instagram 帖子。此节记为 C 级访问缺口，不把账号存在、登录页或其他主题总量当作三项目的热度。

## YouTube：Agent Vault 官方教程，元数据可核而播放受限

Infisical [官方 Agent Vault 文档](https://infisical.com/docs/documentation/platform/agent-vault/overview)直接链接 [Infisical: A Complete Guide to Agent Vault](https://www.youtube.com/watch?v=73JY9sQ0_b0)。原生 watch 页面取得作者 **Infisical**、发布日期 **2026-11-19**、累计 **786 views**；[oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=73JY9sQ0_b0&format=json)与原生标题 / 频道一致，描述回链 Agent Vault 文档。

描述与章节列出代理、bundle、session、细粒度权限、sandbox / Kubernetes / Docker 和日志；本轮只核这些元数据，不能当作已看完演示或复现安全效果。播放器返回 `LOGIN_REQUIRED / Sign in to confirm you’re not a bot`，未登录、下载媒体、完整观看或采集评论。历史累计播放不代表今日热度；本轮亦未取得 Antumi / Figma 同日视频的独立可核样本。

## 讨论与争议：把访问、批准和产出分开验证

除前述有限 X 跟帖，以下是**固定文档 / 源码证据与工程判断**，不冒称平台舆论共识。

| 问题 | 可核依据 | 实践含义 |
| --- | --- | --- |
| 没有真实密钥是否就没有敏感权限 | Infisical Agent 持有 session token，默认代理 Any host，需隔离编排身份 / proxy token。 | 控制允许请求、网络出口与 session 生命周期，另核业务写入。 |
| 有日志是否就能完整复盘 | HTTP 不记 body / headers / query，MCP 不记参数 / 结果，缓存满时可丢行；数据库 / SSH 另有记录口径。 | 建立覆盖分母、丢失监测和协议相关隐私边界。 |
| 群聊“只讨论”是否等于强制只读 | Antumi 当前群聊初始化在支持时优先 bypass，beta.3 说明只读由讨论规则约束。 | 单独验证群聊、团队和无人值守权限，不沿用普通会话的安全预期。 |
| 支持聊天平台是否等于真实联调通过 | Antumi 文档区分飞书 / Lark 真实使用与部分平台模拟 / 未联调。 | 对实际平台与 CLI 版本建立独立测试，作者测试与本轮静态核查分开。 |
| 配额豁免是否等于免费 | Figma 区分按 seat / plan 的读工具限额、部分写工具豁免和生成操作 AI credits。 | 同时核文件编辑权限、工具范围与费用，先在草稿验收。 |

具体文件、版本和许可差异见三份指南；Infisical MIT / EE 分层、Antumi 外部 CLI / 模型条款，以及 Figma 仓库尚未确认通用许可，不能用统一“开源免费”口号代替。

## 验证范围与接续

- 三份新指南均有定位、用法、原理、价值、风险边界、补充建议和参考资料；同步三个既有分类、首页日期 / 实际项目数及 TODO。
- 接续：Infisical 代理 / 网络 / token 隔离、撤销时延、日志丢行和备份恢复；Antumi 逐入口权限、渠道真实联调、手机配对与恢复；Figma 客户端支持、设计副本读写、配额 / 费用与许可补证。
- 本轮只做公开资料、源码和元数据核查，未运行上游、登录授权、读取用户凭据、启动 Agent / 代理、连接业务账户、发布社媒、改设计文件、调用模型或下载独立制品 / 权重 / 数据 / 媒体。
- 检查通过：21 个项目章节、日报七节 / 四平台、三个分类、1,090 个实际目录及 416 个本地链接；64 个正文来源 / 访问入口均 HTTP 200，其中 Instagram 两项是已披露的登录重定向，不能当作内容可读。六文件 Markdown lint 与 diff 空白检查通过；提交范围只含本轮文件。
