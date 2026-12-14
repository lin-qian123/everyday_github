<!-- markdownlint-disable MD013 -->

# AI 热点日报｜2026-12-15

- 采样：2026-12-15（Asia/Shanghai），约 07 时。GitHub stars today 是滚动 daily；API stars / forks / open issues、X Views 和 YouTube views 是累计值，不当自然日新增，不跨榜相加。
- 范围：综合、Python、TypeScript、JavaScript、Rust、Go、C++、Java、Jupyter Notebook、HTML 十个官方 daily 页，原生 HTTP 均 200。Web 工具无法读取 Trending，改用原生页；不声称穷尽或首次上榜。
- 证据：A 为官方榜单 / API / 固定源码 / 发行 / 注册表；B 为可读社媒原帖或视频原生元数据；C 为观察入口。搜索结果只用于发现。
- 去重：按目录、主上游和 repository ID 核对，两项均无既有档案。新增 PraisonAI / agnes-harness，实际目录 **1,102 → 1,104**，均放入既有“Agent 框架与技能生态”分类。AGENTS.md 原修改保留。

## 今日重点

- **PraisonAI：Python daily +312，新增七节指南。** 聚合包 4.9.1、核心包 1.9.1 分开记录；离线模型、early-access 企业交接、工具执行位置与批准默认值各有条件。尤其 README 的 `approval=True` 人工门控注释与实际自动批准分支冲突。[指南](../../projects/PraisonAI/README.md)
- **agnes-harness：接续昨日候选，新增源码预览指南。** 本轮十榜未见，不沿用昨日 +122。核进程内插件信任、默认 workspace-write、平台隔离、默认遥测与旧环境迁移；限制页“无桌面”与同提交桌面源码 / 构建文档冲突，分开说明。[指南](../../projects/agnes-harness/README.md)
- 社媒本轮只有可核历史项目内容，缺近期同版本传播证据；不把旧帖、旧视频或泛标签补成今日热度。

## GitHub：新增两项，区分上榜与接续

| 项目 | 本轮 daily | API 累计 stars / forks / open issues | 版本与核读 |
| --- | --- | --- | --- |
| [MervinPraison/PraisonAI](https://github.com/MervinPraison/PraisonAI) | Python **+312** | **10,472 / 1,918 / 191** | v4.9.1 tag ba6215f，main aa9bbc6 领先 15 提交；PyPI praisonai 4.9.1 / praisonaiagents 1.9.1。正式 tree 9,069 项非截断；抽读 README、包配置、批准解析、Agent 初始化、sandbox、遥测和绑定 helper。 |
| [AgnesAI-Labs/agnes-harness](https://github.com/AgnesAI-Labs/agnes-harness) | 十榜未见；依[昨日候选](../2026-12-14/ai-hotspots.md)接续 | **4,501 / 535 / 115** | main 6018153；GitHub releases 空列表，npm @agnes/harness 404。tree 10,201 项非截断；抽读安装 / 安全 / 限制 / 升级、工具链、桌面 manifest 与遥测实现。 |

GitHub 连接器核两项 ID `774497032` / `1382019778`、默认提交、发行和实际 tag；open issues 含 PR，tree 只是定位清单，非全仓审计。未下载 PyPI / 桌面制品，注册表版本不证明制品与源码完全等价。

来源：[Praison 发行](https://github.com/MervinPraison/PraisonAI/releases/tag/v4.9.1)、[tag / main 差异](https://github.com/MervinPraison/PraisonAI/compare/ba6215fd56756863955cad11ccb26e6d16d4f920...aa9bbc6816ddba8f1a8d2afa01ebfd44f710885f)、[聚合包](https://pypi.org/pypi/praisonai/json)、[核心包](https://pypi.org/pypi/praisonaiagents/json)、[Agnes 发行列表](https://api.github.com/repos/AgnesAI-Labs/agnes-harness/releases)、[Agnes npm 未发布入口](https://registry.npmjs.org/@agnes/harness)（本轮 404，保留为负面核验结果）。

| 其他观察 | 本轮 daily | 取舍 |
| --- | --- | --- |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 综合 / TypeScript **+1,923**，综合首项 | 已有档案，本轮不重复全文核读。 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 综合 / JavaScript **+1,524** | 昨日已刷新，不把本次增长当版本更新证据。 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 综合 / Python **+676** | 已有档案，留后续版本刷新。 |
| [google-research/harness2](https://github.com/google-research/harness2) | Python **+304** | 无同名目录；下一轮先核定位、任务和评估分母。 |
| [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | TypeScript **+317** | 无同名目录；后续核工具执行、宿主权限和资产来源。 |
| [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | Python **+93** | 无同名目录；后续核节省分母、任务质量和完整费用。 |

同名 skills / openui 的 owner-aware 键待办保留，未覆盖既有不同 owner 的档案；本轮未抽 Shell 榜，不声称已复核其所有候选。非 AI 项目不因排名靠前自动收录。

榜单来源：[综合](https://github.com/trending?since=daily)、[Python](https://github.com/trending/python?since=daily)、[TypeScript](https://github.com/trending/typescript?since=daily)、[JavaScript](https://github.com/trending/javascript?since=daily)、[Rust](https://github.com/trending/rust?since=daily)、[Go](https://github.com/trending/go?since=daily)、[C++](https://github.com/trending/c++?since=daily)、[Java](https://github.com/trending/java?since=daily)、[Notebook](https://github.com/trending/jupyter-notebook?since=daily)、[HTML](https://github.com/trending/html?since=daily)。

## X：可读作者账号，项目原帖为历史内容

[PraisonAI 固定 README](https://github.com/MervinPraison/PraisonAI/blob/ba6215fd56756863955cad11ccb26e6d16d4f920/README.md)回链 [@MervinPraison](https://x.com/MervinPraison)。网页工具不可读，原生 HTTP 200 取得账号和原帖。

| 内容 | 日期 / 可核热度 | 证据与边界 |
| --- | --- | --- |
| [Grok 3 客服 Agent 置顶原帖](https://x.com/MervinPraison/status/1893747809741840387) | **2025-02-23**；页面取整累计 **3.6M Views** | 正文明示 @PraisonAI，可作历史项目样本；不是当前 4.9.1、也不是今日新增。跟帖有创意署名质疑，本轮未核原创链。 |
| 作者账号近期可见样本 | 12-11 至 12-14 的 4 条非置顶帖 | 可见内容主要谈其他模型 / 工具；不据作者身份归为 PraisonAI 当前传播，不引用其热度为项目背书。 |

这只是有限公开页面样本，不证明没有其他近期项目讨论。Agnes 固定 README 未给出可据此确认的 X 账号，本轮搜索也未取得可采用的近期原帖；不猜官方身份，不编造互动量。历史署名质疑不能推成今日广泛争议或抄袭事实。

## Instagram：标签可访问，项目原帖缺口保留

[aiagents](https://www.instagram.com/explore/tags/aiagents/)与 [praisonai](https://www.instagram.com/explore/tags/praisonai/) 均 HTTP 200 后转 popular 聚合 / 登录页。本轮没有取得项目帖的正文、作者、日期、评论或互动量，均记 C 级。

泛标签聚合数不是项目热度，同名标签也不能证明官方身份。未取得 Agnes 项目可验证原帖；登录限制不证明不存在相关讨论。

## YouTube：官方关联历史教程可核元数据

[PraisonAI README 收录的视频](https://www.youtube.com/watch?v=vLXobEN2Vc8)由 **Mervin Praison** 发布，原生 watch 的初始页面数据与 [oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=vLXobEN2Vc8&format=json)一致确认频道和标题：

- 标题：Self Reflecting AI Agents BEATS CrewAI and AutoGen in Accuracy! PraisonAI 2.0。
- 日期 **2024-12-24**；本轮累计 **14,839 views**。
- 这是历史 2.0 内容，标题中的准确率比较没有在本轮独立复现。描述中的旧安装拼写和自动运行例子不作为 4.9.1 使用说明。
- 播放器为 **LOGIN_REQUIRED / Sign in to confirm you’re not a bot**；未完整观看、试听或核评论。元数据可读不代表视频已验收。

未取得 Agnes 当前提交的可验证 YouTube 教程；不把仓库动画或其他产品演示推成同版本教学证据。

## 讨论与争议：批准布尔值、桌面文档漂移与“本地”边界

以下以固定源码引出的工程问题为主；不是社媒共识或已复现漏洞。

| 问题 | 已核事实 | 尚需验证 |
| --- | --- | --- |
| approval=True 是否人工批准 | Praison README 如此注释，但解析函数 True 分支为 AutoApproveBackend。 | 安装制品上的实际工具分类、批准 / 拒绝与 CI 行为。 |
| sandbox 参数是否保护全部工具 | Praison Agent 默认 None；显式代码 / shell API、managed backend 与任意 Python 工具覆盖不同。 | 实际后端、挂载、联网、环境与文件边界。 |
| “离线 / Private AI”是否交付证明 | 可配置本地模型；企业交接 early access，示意任务并非客户数据。 | 断网完整流程、业务黄金集、回退与审计。 |
| Agnes 是否没有桌面客户端 | 旧限制页称没有；同提交含桌面源码和构建节，private manifest 为 0.0.0。 | 公开制品、签名、干净机安装、各平台端到端。 |
| 本地运行是否没有遥测 | Praison 核心默认 opt-in；Agnes 统计与 Trace 上传默认开，CI / container 等有例外。 | 实际网络、脱敏内容、开关与已存数据生命周期。 |
| 插件与恢复是否足够可靠 | Agnes 普通插件进程内受信任；代码回退不撤销业务副作用，外部动作无 exactly-once 保证。 | 恶意插件信任边界、去重、重试、重启与人工接管。 |

依据：[Praison 批准解析](https://github.com/MervinPraison/PraisonAI/blob/ba6215fd56756863955cad11ccb26e6d16d4f920/src/praisonai-agents/praisonaiagents/config/agent_init.py)、[Agent 实现](https://github.com/MervinPraison/PraisonAI/blob/ba6215fd56756863955cad11ccb26e6d16d4f920/src/praisonai-agents/praisonaiagents/agent/agent.py)、[Praison 核心 telemetry](https://github.com/MervinPraison/PraisonAI/blob/ba6215fd56756863955cad11ccb26e6d16d4f920/src/praisonai-agents/praisonaiagents/telemetry/telemetry.py)、[Agnes 限制页](https://github.com/AgnesAI-Labs/agnes-harness/blob/6018153bf2f510747b20ed091205cc8cecf85c14/docs/reference/limitations.md)、[桌面 manifest](https://github.com/AgnesAI-Labs/agnes-harness/blob/6018153bf2f510747b20ed091205cc8cecf85c14/packages/desktop/package.json)、[安装文档](https://github.com/AgnesAI-Labs/agnes-harness/blob/6018153bf2f510747b20ed091205cc8cecf85c14/docs/guide/install.md)、[遥测设置](https://github.com/AgnesAI-Labs/agnes-harness/blob/6018153bf2f510747b20ed091205cc8cecf85c14/packages/daemon/src/supervisor/telemetry/settings.ts)、[安全与信任](https://github.com/AgnesAI-Labs/agnes-harness/blob/6018153bf2f510747b20ed091205cc8cecf85c14/docs/guide/security.md)。

## 验证范围与接续

- 两份新指南各七节；首页同步一个既有分类、最新日报和实际目录数，TODO 记录候选与未完成测试。
- 本轮为公开资料与指定文件静态核读。未安装运行上游、调用模型 / 子助手、读用户凭据、修改 Agent 配置、迁移 / 清理环境、连接业务渠道、发送外部消息、控制设备、部署或下载独立制品 / 模型 / 媒体；没有性能、安全、恢复或视听验收。
- 下一轮优先 harness2 / blender-skills，TokenEconomizer 留费用分母候选；保留同名键与 all-uncensored-ai 独立发现候选，不自动重复受限访问或未授权实测。
- 检查通过：14 个项目章节、日报七节 / 四平台、一个既有分类、1,104 个实际目录与 446 个本地链接；56 个正文来源 / 入口中 55 个 HTTP 200、1 个明确披露的 npm 404，社媒登录限制单列。五文件 Markdown lint、两段 bash / 一段 Python 示例语法与空白检查通过；AGENTS.md 原修改哈希未变。仅提交本轮五文件，推送后另核远端 SHA。
