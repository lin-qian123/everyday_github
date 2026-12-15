<!-- markdownlint-disable MD013 -->

# AI 热点日报｜2026-12-16

- 采样：2026-12-16（Asia/Shanghai），约 07 时。GitHub stars today 为滚动 daily；API stars / forks / open issues、X Views 与 YouTube views 是累计值，不当自然日新增，不跨榜相加。
- 范围：综合、Python、TypeScript、JavaScript、Rust、Go、C++、Java、Jupyter Notebook、HTML 十个官方 daily 页，原生 HTTP 均 200；网页工具无法读取 Trending，改用原生页。搜索用于发现，最终回到原始来源，不声称穷尽或首次上榜。
- 证据：A 为官方榜单 / API / 固定源码 / 发行；B 为可读社媒原帖或视频原生元数据；C 为观察入口。版本、性能、工程推断与实测分开。
- 去重：按 `projects/` 目录、主上游及 repository ID 核对，新增 harness2 / blender-skills；实际目录 **1,104 → 1,106**，复用“Agent 框架与技能生态”分类。保留 AGENTS.md 原修改。

## 今日重点

- **harness2：Python daily +246，新增七节研究指南。** 固定权重，递归改 harness；名义每任务 4k rollout / 3k 改进阶段，费用还需加选择、反思、评判与重试。当前最终选择池排除 base，不能假设会自动回退到原始结果。[指南](../../projects/harness2/README.md)
- **blender-skills：接续昨日候选，新增七节美术技能指南。** 本轮十榜未见，故不沿用昨日 +317。main 已有 95 个技能，manifest 仍 1.3.0、版本日期仍 07-10；核 Windows MCP 配置、旧安装 / 隐私文档和新增 Meshy 付费路径。[指南](../../projects/blender-skills/README.md)
- 本轮社媒项目证据为历史 X 讨论与历史 YouTube 讲解；不把旧内容、累计播放或 Instagram 泛标签补成今日传播热度。

## GitHub：一项今日上榜，一项候选接续

| 项目 | 本轮 daily | API 累计 stars / forks / open issues | 源码与核读 |
| --- | --- | --- | --- |
| [google-research/harness2](https://github.com/google-research/harness2) | Python **+246** | **29,008 / 2,911 / 224** | main 6868817，2026-11-02 UTC；pyproject 0.1.0，无 GitHub releases。tree 183 项非截断；抽读安装、实验、基准、递归 / 选择 / 领域库、环境过滤、Codex 参数与 JobBench runner。 |
| [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | 十榜未见；接续[昨日候选](../2026-12-15/ai-hotspots.md) | **8,105 / 679 / 9** | main 7b6c2b1，2026-12-10 UTC；manifest 1.3.0，无 GitHub releases。tree 977 项非截断；95 个技能的 Claude / Cursor 镜像及共享参考 blob SHA 一致，抽读配置、director、Meshy、验收与 privacy。 |

连接器核 ID `1407951147` / `1289817225`、默认 SHA、发行空列表和 tree。open issues 含 PR；树清单与抽读不等于全仓安全审计，也不证明安装制品与源码等价。

来源：[Harness API](https://api.github.com/repos/google-research/harness2)、[Harness 提交](https://github.com/google-research/harness2/commit/6868817518876de8fd170c6a8354daca273b6191)、[发行列表](https://api.github.com/repos/google-research/harness2/releases)、[Blender API](https://api.github.com/repos/arjun988/blender-skills)、[Blender 提交](https://github.com/arjun988/blender-skills/commit/7b6c2b12b00c9774d4e504f785db32ce9761f250)、[发行列表](https://api.github.com/repos/arjun988/blender-skills/releases)。

| 其他观察 | 本轮 daily | 取舍 |
| --- | --- | --- |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | 综合 / Python **+1,689**，综合首项 | 已有档案，12-10 已核正式 / 主线与默认权限；本轮不重复全文审计。 |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 综合 / TypeScript **+3,188** | 已有档案，增长不直接证明新功能可用。 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 综合 / Python **+671** | 已有档案，留后续版本刷新。 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 综合 / JavaScript **+970** | 12-14 已刷新，不重复写相同版本说明。 |
| [AgnesAI-Labs/agnes-harness](https://github.com/AgnesAI-Labs/agnes-harness) | TypeScript **+182** | 昨日刚建档，后续关注桌面制品与版本变化。 |
| [openai/plugins](https://github.com/openai/plugins) | 综合 / JavaScript **+232** | 现有 `projects/plugins` 为 cursor/plugins，身份不同；仅留独立候选，不覆盖。 |
| [amElnagdy/delegate-skills](https://github.com/amElnagdy/delegate-skills) | JavaScript **+37** | 后续先核安装副作用、代理权限与交付评判。 |
| [UnderleveledBuilder/awesome-short-drama-skills](https://github.com/UnderleveledBuilder/awesome-short-drama-skills) | HTML **+35** | 后续核技能来源、素材权利与付费视频服务边界。 |

`microsoft/TokenEconomizer` 本轮十榜未见，仅保留昨日费用分母候选，不沿用 +93。`mattpocock/skills` 综合 +904 与现有 `projects/skills` 的 vercel-labs/skills 身份不同，继续保留 owner-aware 键待办；未覆盖旧档案。非 AI 排名项目不自动收录。

榜单来源：[综合](https://github.com/trending?since=daily)、[Python](https://github.com/trending/python?since=daily)、[TypeScript](https://github.com/trending/typescript?since=daily)、[JavaScript](https://github.com/trending/javascript?since=daily)、[Rust](https://github.com/trending/rust?since=daily)、[Go](https://github.com/trending/go?since=daily)、[C++](https://github.com/trending/c++?since=daily)、[Java](https://github.com/trending/java?since=daily)、[Notebook](https://github.com/trending/jupyter-notebook?since=daily)、[HTML](https://github.com/trending/html?since=daily)。

## X：历史原帖讨论“自改 harness”的方法边界

[Sydney Runkle 的原帖](https://x.com/sydneyrunkle/status/2112043827553005651)通过原生 HTTP 200 可读，正文谈固定模型下的 harness²，线程回链 `google-research/harness2`。页面显示 **2026-10-19、取整累计 52.1K Views**，属历史 B 级项目讨论，不是今日新增或官方性能背书。

原帖把方法联系到 hill climbing / continual learning，并以执行轨迹与评估解释两层递归；有限可见回复质疑是否只是重新命名 prompt engineering / hill climbing。这是方法命名与增量价值的讨论，不能推成“无技术贡献”或广泛争议。回帖对“保留更好结果”的概括，还需与当前源码的 finals-only 选择池分别看，不能作为回退保证。

[实时搜索入口](https://x.com/search?q=%22harness2%22&src=typed_query&f=live)转登录页；搜索未取得可采用的近期 blender-skills 原帖，不猜作者账号或编造互动量。当前可见样本不证明其他讨论不存在。

## Instagram：聚合 / 登录入口，项目级证据缺失

[aiagents](https://www.instagram.com/explore/tags/aiagents/) HTTP 200 后转 popular 聚合页，[blender3d](https://www.instagram.com/explore/tags/blender3d/) HTTP 200 后转登录页，均为 C 级观察入口。

本轮未取得 harness2 / blender-skills 原帖正文、作者、日期和互动量；不把泛标签聚合数当项目热度，也不从访问受限推断没有相关内容。

## YouTube：第三方历史讲解，元数据可核

[Harness² Explained: Self-Improving Agents Without Training](https://www.youtube.com/watch?v=pW2ktrJlsyE)的 watch 初始页面与 [oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=pW2ktrJlsyE&format=json)确认标题和 **Prompt Engineering** 频道；watch 原生数据给出 **2026-10-24**、累计 **138,227 views**。

它是第三方历史讲解，早于本轮 11-02 源码，不作当前安装命令、评估公允性或性能证明。播放器返回 **LOGIN_REQUIRED / Sign in to confirm you’re not a bot**；未完整观看、试听、核字幕或评论。元数据 B 级，实际内容未验收。本轮未取得 blender-skills 当前版本的可验证视频样本。

## 讨论与争议：比较质量、执行权限与文档漂移

以下主要来自固定源码 / 官方文档，是工程问题；除上述有限历史 X 回复外，不声称已形成社媒共识。

| 问题 | 已核事实 | 尚待验证 |
| --- | --- | --- |
| 固定权重是否等于低成本 | Harness² 不训练权重，但会多次 rollout、编辑、反思与评判；k 非金额限额。 | 同任务同模型的完整质量—费用—耗时曲线。 |
| 是否总能退回 base | 当前选择池排除 base；k=1 直接交付唯一 final。 | 质量下降率、保留 base 的对照策略和失败比例。 |
| 无答案反馈是否无泄漏 | 官方实验指南披露一次执行器下载公开 rubric；当前不限网，Codex 关闭 sandbox。 | 外部联网限制下的完整重跑；不能泛化为所有历史分数污染。 |
| 有输出是否正常完成 | JobBench 非零退出会记错误，非空输出仍可能保留。 | 超时 / 中断产物完整性和 judge 对失败任务的处理。 |
| 1.3.0 是否固定 94 技能 | Blender 当前 tree 为95技能，两镜像一致；API description / 旧材料仍94，version日期未随12-10更新。 | 干净机安装、MCP版本和宿主兼容性。 |
| 本地技能是否全链路不外发 | privacy 源码仍概括 MCP 不外发，同提交 Meshy 明确上传 / 调API；两配置禁遥测但部分手工例子省略。 | 实际客户端 / runtime 的网络、遥测开关和素材流向。 |
| 下载 GLB 是否可交付 | Meshy helper 检 GLB头与长度；资产仍需尺度 / 拓扑 / UV / 材质和引擎验收。 | 幂等恢复、真实费用、人工视觉和引擎导入结果。 |

依据：[递归调度](https://github.com/google-research/harness2/blob/6868817518876de8fd170c6a8354daca273b6191/harness2/core/recursion.py)、[最终选择池](https://github.com/google-research/harness2/blob/6868817518876de8fd170c6a8354daca273b6191/harness2/core/selection.py)、[实验披露](https://github.com/google-research/harness2/blob/6868817518876de8fd170c6a8354daca273b6191/docs/EXPERIMENTS.md)、[JobBench runner](https://github.com/google-research/harness2/blob/6868817518876de8fd170c6a8354daca273b6191/harness2/benchmarks/jb_opencode_runner.py)、[Blender版本](https://github.com/arjun988/blender-skills/blob/7b6c2b12b00c9774d4e504f785db32ce9761f250/version.json)、[MCP配置](https://github.com/arjun988/blender-skills/blob/7b6c2b12b00c9774d4e504f785db32ce9761f250/.mcp.json)、[privacy源码](https://github.com/arjun988/blender-skills/blob/7b6c2b12b00c9774d4e504f785db32ce9761f250/site/src/app/privacy/page.tsx)、[Meshy技能](https://github.com/arjun988/blender-skills/blob/7b6c2b12b00c9774d4e504f785db32ce9761f250/.claude/skills/meshy-3d/SKILL.md)。

## 验证范围与接续

- 新增两份七节指南，首页同步一个既有分类、最新日报和实际目录数；TODO 只记录本轮结果与接续。
- 本轮为公开资料 / 指定源码静态核读。未安装运行上游、调用模型 / 子助手、读用户凭据、修改 Agent / MCP 配置、授权账号、运行基准、连接 Blender、生成 / 导入资产、调用付费服务、发外部消息或部署；未下载独立制品、数据集、模型或媒体。性能、安全、恢复、美术与视听实测均未完成。
- 接续优先 delegate-skills / awesome-short-drama-skills 的身份、安装和服务边界，TokenEconomizer 留费用分母候选；保留同名键与 all-uncensored-ai 独立发现线索。受限社媒仅在有新证据时再核。
- 检查通过：14 个项目章节、日报七节 / 四平台、一个既有分类、1,106 个实际目录、451 个本地链接与三段 bash 示例语法；60 个正文来源 / 入口均 HTTP 200，社媒登录限制另列。五文件 Markdown lint 和空白检查通过，AGENTS.md 原修改哈希未变。仅提交本轮五文件，推送后另核远端 SHA。
