<!-- markdownlint-disable MD013 -->

# AI 热点日报｜2026-12-23

- 采样日期：2026-12-23（Asia/Shanghai）。`stars today` 是 GitHub 官方 daily 窗口的显示值，不声称等于北京时间自然日或精确滚动24小时增量；API stars / forks / open issues 与视频 views 是累计快照，不跨榜相加。
- 范围：综合、Python、TypeScript、JavaScript、Rust、Go、Java、Shell、C++、Jupyter Notebook 十个官方 daily 页均由原生 HTTP200读取；网页工具读 Trending 失败后采用该回退。GitHub连接器核身份、固定提交、发行和 tree，补固定文档 / 配置与 PyPI 元数据，不宣称全网排名或首次上榜。
- 证据：A＝官方榜单 / API / 固定源码文档 / 发行与注册表；B＝平台原生可读元数据；C＝二级报道 / 镜像 / 无法读取正文的入口。静态检查不等于安装运行、基准复现或完整安全审计。
- 去重：按目录、主上游及 repository ID 新增三项，项目目录实际 **1,123 → 1,126**，复用 Agent框架和模型基础设施两类；保留 AGENTS.md 既有修改。

## 今日重点

- **NOCA：综合 / Python daily +2,494。** 模型外的运行约束、观察状态与任务证据是重点；正式0.0.1、今日预发行0.0.2-dev-v1与Native / Lite / Codex路径要分开。[七节指南](../../projects/NOCA/README.md)
- **3FS：综合 / C++ daily +568。** 默认分支已为vnext，含纠删码与专用KVCache client；240 / 300节点的聚合生产指标不能当作单机性能。[七节指南](../../projects/3FS/README.md)
- **Agent Governance Toolkit：按昨日候选接续，本轮十榜未见。** PyPI总包4.1.0、Core5.0.0和主线API不同；OWASP自评为7项Full / 3项Partial，不代表认证。[七节指南](../../projects/agent-governance-toolkit/README.md)
- YouTube核到一条12-21 NOCA视频及两条历史相关视频的原生元数据；X两条原帖只返回JavaScript提示，Instagram两标签跳登录且429，没有据此计算跨平台热度。

## GitHub：电脑操作、存储与治理的真实边界

| 项目 | 本轮 daily | API累计 stars / forks / open issues | 固定核查范围 |
| --- | --- | --- | --- |
| [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | 综合 / Python **+2,494** | **8,585 / 769 / 55** | ID1308157901；main / 新预发行ae9ed5d，正式9f8e546；quickstart、CLI、架构、预算与许可。 |
| [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) | 综合 / C++ **+568** | **12,106 / 1,291 / 236** | ID940018401；默认vnext a17ef08；README、构建 / 容器、文件系统demo、KVCache / fio和布局。 |
| [microsoft/agent-governance-toolkit](https://github.com/microsoft/agent-governance-toolkit) | 十榜未见，不沿用昨日+128 | **6,844 / 1,110 / 209** | ID1171111467；main998f6ac / 正式0de71ca；PyPI、包manifest、OWASP自评、sandbox配置与Docker provider抽样。 |

三项非截断递归tree分别5,943 / 3,127 / 6,177项，清单不代表逐文件审计；open issues包含PR。NOCA预发行于2026-12-22 19:58:59 UTC（北京时间12-23 03:58:59）发布，tag与本轮main相同；相对正式0.0.1领先74提交。3FS发行API为空。AGT主线相对4.1.0领先1,190提交，不能把主线行为归入半年前的正式版。

AGT PyPI总包4.1.0的`full`依赖Core / integrations / CLI / protocols `<5`；Core最新版虽为5.0.0，注册表仍有未撤回4.1.0。README列出的独立runtime包JSON两次404，但它并未列在总包4.1.0的full依赖中，不能据此声称full安装失败。本轮没有实际解析或安装依赖。

来源：[NOCA API](https://api.github.com/repos/NVIDIA/NOCA)、[新预发行](https://github.com/NVIDIA/NOCA/releases/tag/v0.0.2-dev-v1)、[正式 / 新版比较](https://github.com/NVIDIA/NOCA/compare/9f8e5467dd15b950cb00017c225e88d0e4275787...ae9ed5d148dfca28a785139aa37b3e50e23b9c1e)；[3FS API](https://api.github.com/repos/deepseek-ai/3FS)、[固定README](https://github.com/deepseek-ai/3FS/blob/a17ef08a098acd5427c9179dbed7c3d82335e3f7/README.md)、[发行列表API](https://api.github.com/repos/deepseek-ai/3FS/releases)；[AGT API](https://api.github.com/repos/microsoft/agent-governance-toolkit)、[tag / 主线比较](https://github.com/microsoft/agent-governance-toolkit/compare/0de71ca6c95cf8b9b975ac96f48eaa7826bbe258...998f6ac4d66352aed63bd32a8582f70409027e08)、[总包PyPI](https://pypi.org/pypi/agent-governance-toolkit/json)、[Core PyPI](https://pypi.org/pypi/agent-governance-toolkit-core/json)、[runtime PyPI（本轮404）](https://pypi.org/pypi/agent-governance-toolkit-runtime/json)。

| 其他观察 | 本轮 daily | 处理 |
| --- | --- | --- |
| [google/GNM](https://github.com/google/GNM) | 综合 / Python **+2,300** | 已有指南；只记榜单变化，未重做实拍与精度验收。 |
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | 综合 / TypeScript **+1,932** | 已有指南；未新增成片与视听验收。 |
| [HiveForensics-AI/knolo-core](https://github.com/HiveForensics-AI/knolo-core) | JavaScript **+266** | 昨日已建档；本轮未重新核包与检索效果。 |
| [Jakubantalik/transitions.dev](https://github.com/Jakubantalik/transitions.dev) | 综合 **+298** | 后续候选，先核身份、动效 / 技能许可与实际产物。 |
| [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy) | JavaScript **+299** | 后续候选，先核交互插图工作流、依赖和内容准确性。 |
| [IPADS-SAI/Mobiinfer-Android](https://github.com/IPADS-SAI/Mobiinfer-Android) | C++ **+188** | 后续候选，先核设备 / 模型条件、许可和端侧基准。 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Shell **+857** | 与已有vercel-labs/skills不同，保留owner-aware键待办，不覆盖。 |

openai/plugins本轮十榜未见，不沿用旧增长；google/skills和MengTo/Skills也不能因名称相近覆盖已有skills目录。非AI工具不因上榜直接纳入本轮。新候选只记录榜单线索，未完成身份 / 功能审计。

榜单：[综合](https://github.com/trending?since=daily)、[Python](https://github.com/trending/python?since=daily)、[TypeScript](https://github.com/trending/typescript?since=daily)、[JavaScript](https://github.com/trending/javascript?since=daily)、[Rust](https://github.com/trending/rust?since=daily)、[Go](https://github.com/trending/go?since=daily)、[Java](https://github.com/trending/java?since=daily)、[Shell](https://github.com/trending/shell?since=daily)、[C++](https://github.com/trending/c++?since=daily)、[Notebook](https://github.com/trending/jupyter-notebook?since=daily)。

## X：有原帖线索，正文未独立读通

[NVIDIAAI的NOCA原帖](https://x.com/NVIDIAAI/status/2134419454968971293)由[12-21二级文章](https://cellcog.ai/blog/nvidia-noca-open-computer-agent/)回链；[ThinkersLens原帖](https://x.com/ThinkersLens/status/2134205421871354015)另有[镜像搜索线索](https://nitter.cf/ThinkersLens/status/2134205421871354015)。本轮两个X原生URL均HTTP200，但只有JavaScript不可用提示，网页工具也未读到正文，故不采用原帖日期、互动量或二级文章转述的曝光数。

镜像可见“与消费级电脑助手如何比较”的不同看法，也出现开放权重模型坐标适配的实验声称；这些仅为C级待核线索，未复核完整回复、实验或关联issue。二级文章兼有自家产品推广，不能作为独立安全验收。当前能落到A证据的问题是：NOCA的三种模式、目标机权限、模型配置与基准分母各不相同，见项目指南所引固定文档。

## Instagram：标签重定向与限流

[noca标签](https://www.instagram.com/explore/tags/noca/)和[deepseek标签](https://www.instagram.com/explore/tags/deepseek/)本轮均重定向到登录页并返回HTTP429；定向搜索没有提供可独立核读的项目原帖。没有采用帖子数、点赞、评论或账号活跃度，也不把通用deepseek标签算成3FS讨论。

仅保留C级观察入口；这是采集覆盖缺口，不能推断平台没有相关传播。

## YouTube：一条近期体验与两条历史讲解

| 视频 | 原生watch元数据 | 关联与限制 |
| --- | --- | --- |
| [NVIDIA NOCA: I Tested NVIDIA's Free AI Computer Agent (Honest Results)](https://www.youtube.com/watch?v=NVhiTO0ymyc) | **Berzaf \| AI Automation，2026-12-21，累计1,064 views** | 描述回链同一仓库，作者自述Mac / Docker / Multipass、0.0.1和Nemotron3.5 Super；未验证成功与否，不代表新预发行测试。 |
| [Open Source Friday: Governance for AI agents with Imran Siddique](https://www.youtube.com/watch?v=bIioEmT2KEM) | **GitHub，2026-06-05直播，累计9,540 views** | 描述明确讲AGT；历史项目访谈，不能代表12月主线 / Core5或第三方认证。 |
| [How Deepseek reads 6 TB of files per second.](https://www.youtube.com/watch?v=v1iBpI0Z2gw) | **Gaurav Sen，2025-07-05，累计49,542 views** | 描述明确3FS，并推广课程；历史架构介绍，6TB标题与当前vnext的不同集群指标分开。 |

网页工具无法读取watch页后，以原生HTTP200中的`ytInitialData`核标题、作者、日期、播放数和描述；三条oEmbed均200，标题 / 作者一致。播放器响应均为`LOGIN_REQUIRED`，没有播放、下载媒体或完整观看，也没有读取完整评论。以上为B级元数据与作者自述，不是本轮运行复现；累计播放不能推算今天新增播放或平台排名。

交叉核对：[NOCA oEmbed](https://www.youtube.com/oembed?url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DNVhiTO0ymyc&format=json)、[AGT oEmbed](https://www.youtube.com/oembed?url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DbIioEmT2KEM&format=json)、[3FS oEmbed](https://www.youtube.com/oembed?url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3Dv1iBpI0Z2gw&format=json)。

## 工程讨论与争议

以下依据上游文档做工程分析，不冒充社媒共识。

- **NOCA：分开看观察、批准与权限。** 原生任务默认批准，Codex模式不弹工具批准；可选Guardrails只覆盖特定用户文本入口。OSWorld2.1的44.4%完整成功与83.0%含部分分应同时保留，不能只摘较高值；目标账户仍需最小权限。[模式说明](https://github.com/NVIDIA/NOCA/blob/ae9ed5d148dfca28a785139aa37b3e50e23b9c1e/docs/cli/README.md)、[基准表](https://github.com/NVIDIA/NOCA/blob/ae9ed5d148dfca28a785139aa37b3e50e23b9c1e/README.md)
- **3FS：聚合峰值与接入收益分开。** 当前300节点KVCache集群读平均6.3 / 峰值10.8TiB/s、读请求中位14.7ms属于作者生产观察；需要给自己的工作负载补尾延迟、命中率、重建性能和端到端推理收益。[固定指标与条件](https://github.com/deepseek-ai/3FS/blob/a17ef08a098acd5427c9179dbed7c3d82335e3f7/README.md)
- **AGT：标准映射与实际控制分开。** OWASP自评写7Full / 3Partial；MemoryGuard要主动接入，批准没有通用UI。Docker provider拒绝未能执行的网络 / 工具allowlist；配置注释说ring默认最严，但实际字段为None，需显式配置并测调用路径。[自评](https://github.com/microsoft/agent-governance-toolkit/blob/998f6ac4d66352aed63bd32a8582f70409027e08/docs/compliance/owasp-agentic-top10-architecture.md)、[sandbox配置](https://github.com/microsoft/agent-governance-toolkit/blob/998f6ac4d66352aed63bd32a8582f70409027e08/agent-governance-python/agent-sandbox/src/agent_sandbox/sandbox_provider.py)、[Docker provider](https://github.com/microsoft/agent-governance-toolkit/blob/998f6ac4d66352aed63bd32a8582f70409027e08/agent-governance-python/agent-sandbox/src/agent_sandbox/docker_provider/provider.py)

## 后续观察与核验

- NOCA：完整固定发行 / 镜像 / 控制器组合，测默认批准、模式差异、中断恢复、实际产物、数据出口与预算；3FS：固定构建和布局，测RDMA / FUSE、冷 / 热IO、故障恢复与KVCache端到端收益。
- AGT：先核版本一致的依赖解析、policy与adapter，再测允许 / 拒绝 / 批准 / provider故障与审计；跟进包表漂移和显式ring配置。
- transitions.dev、anatomy、Mobiinfer-Android先核上游身份与许可；保留owner-aware同名键、TokenEconomizer费用分母及历史运行验收待办。
- 本轮仅读取官方文档 / 源码抽样 / 元数据与公开平台页面，未运行上游、启用上游技能、派发子Agent、调用模型、读取用户凭据、改宿主Agent配置、接业务账户、发消息、创建部署 / 调度或下载独立制品 / 模型 / 数据 / 媒体。
- 已同步三份七节指南、首页两类导航 / 日期 / 实际目录数与TODO。21个项目章节、七节 / 四平台日报、1,126个目录、476个本地链接、3段Bash语法及六文件Markdown lint通过；74个正文来源URL中71个HTTP200，另有已说明的runtime404和两项Instagram429。提交范围限定本轮六文件，保留AGENTS.md原有修改；来源可达性与正文读取分开，平台限制按上文保留。
