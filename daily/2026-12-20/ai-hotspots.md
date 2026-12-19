<!-- markdownlint-disable MD013 -->

# AI 热点日报｜2026-12-20

- 采样：2026-12-20（Asia/Shanghai），约07时。`stars today`是官方滚动daily；API stars / forks / open issues和YouTube views均是累计快照，不当作自然日新增，不跨榜累加。
- 范围：综合、Python、TypeScript、JavaScript、Rust、Go、C++、Java、Jupyter Notebook、HTML十个官方daily页，原生HTTP均200。网页工具读取Trending失败后改读原生HTTP；不是全网热度排名，也不声称首次上榜。
- 证据：A为官方榜单 / API / 固定源码 / 发行，B为平台原生可读元数据，C为搜索发现或未能读取原帖的观察入口。源代码和文档核查不等于安装、运行或完整安全审计。
- 去重：按projects目录、主上游及repository ID核对，新建三份中文七节指南，实际目录 **1,114 → 1,117**；复用Coding Agents、模型基础设施、办公应用三个分类，保留AGENTS.md原有修改。

## 今日重点

- **PhysicsNeMo：综合 / Python daily +305。** PyTorch科学机器学习框架，重点核正式2.3.0 / 主线分叉、GPU依赖，以及Darcy例子的归一化指标；“relative error”图题不能代替定义。[指南](../../projects/physicsnemo/README.md)
- **AiToEarn：TypeScript daily +248。** 统一内容、社媒渠道和发布；OAuth插件与API Key接口分别配置，自部署自动登录、示例密码、Relay与真实费用须核。[指南](../../projects/AiToEarn/README.md)
- **Cloudroom：接续昨日候选，本轮十榜未见。** 最新GUI v212与main同提交；自托管线程共享一台机器，区别于托管版每线程沙箱，默认无审批提示。[指南](../../projects/cloudroom/README.md)
- 社媒可核重点是12-17的Cloudroom Director视频元数据；“超越其他Agent”是作者标题，没有本轮同条件比较。X原生只返回JavaScript提示，Instagram仍为登录 / 聚合页。

## GitHub：科学模型、内容发布与云Agent

| 项目 | 本轮daily | API累计stars / forks / open issues | 固定核查范围 |
| --- | --- | --- | --- |
| [NVIDIA/physicsnemo](https://github.com/NVIDIA/physicsnemo) | 综合 / Python **+305** | **4,110 / 907 / 157** | ID593782352；v2.3.0 tag84ffe10、mainc341084，分叉ahead102 / behind6；抽读依赖、Darcy训练 / 配置 / 验证器与Discover技能评估。 |
| [yikart/AiToEarn](https://github.com/yikart/AiToEarn) | TypeScript **+248** | **30,501 / 5,191 / 7** | ID937970237；v2.5.0 tag3140363、main13c893d领先92提交；抽读README、Compose、Server配置、OAuth / 发布指南与许可。 |
| [davidondrej/cloudroom](https://github.com/davidondrej/cloudroom) | 十榜未见，**无本轮增长值** | **2,801 / 426 / 132** | ID1374933474；gui-v212与main同a7f0f4e；抽读Core部署 / harness / 存储、GUI README与遥测实现。 |

连接器核元数据、提交、发行、compare及main递归tree；三树分别5,975 / 3,685 / 7,305项，均非截断，树清单不等于逐文件审计。open issues含PR。PhysicsNeMo PyPI2.3.0 / Python>=3.11,<3.15另核；Cloudroom GUI发行时间为北京时间12-20 02:26，Core版本独立。未下载发行制品或比对镜像 / 包内容。

来源：[PhysicsNeMo API](https://api.github.com/repos/NVIDIA/physicsnemo)、[正式发行](https://github.com/NVIDIA/physicsnemo/releases/tag/v2.3.0)、[102/6比较](https://github.com/NVIDIA/physicsnemo/compare/84ffe103a9e228335ca59987ed3674c0c2715195...c34108443f3bb5f491d4e4d587606cfcb1ad3322)、[PyPI](https://pypi.org/pypi/nvidia-physicsnemo/json)；[AiToEarn API](https://api.github.com/repos/yikart/AiToEarn)、[正式发行](https://github.com/yikart/AiToEarn/releases/tag/v2.5.0)、[92提交比较](https://github.com/yikart/AiToEarn/compare/3140363cfafda60adbf932a882220505c3f16b27...13c893d103f98d1698ab12749072ff88c48c3995)；[Cloudroom API](https://api.github.com/repos/davidondrej/cloudroom)、[v212发行](https://github.com/davidondrej/cloudroom/releases/tag/gui-v212)。

| 其他观察 | 本轮daily | 取舍 |
| --- | --- | --- |
| [google/GNM](https://github.com/google/GNM) | 综合 / Python **+329**，综合首项 | 新候选，先核身份、模型 / 数据许可与可复现范围；本轮未作项目审计。 |
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | 综合 / TypeScript **+1,319** | 已建档，沿用Studio / 旧kit与人工视听验收线索，不称今天重测。 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 综合 **+1,170** | 与现有vercel-labs/skills同名，继续保留独立上游待办，不覆盖。 |
| [fastrepl/anarlog](https://github.com/fastrepl/anarlog) | 综合 / Rust **+598** | 已有项目页，本轮只记榜单变化，不宣称重新审计。 |
| [openai/plugins](https://github.com/openai/plugins) | JavaScript **+434** | 与现有cursor/plugins同名，继续独立候选。 |
| [westpoint-io/mimik](https://github.com/westpoint-io/mimik) | TypeScript **+261** | 新候选，后续先核项目身份、执行环境与权限，再决定建档。 |
| [AienTech/dossier](https://github.com/AienTech/dossier) | TypeScript **+125** | 新候选，后续先核资料来源、数据处理与对外服务。 |

非AI核心项目不因排名自动建档；本轮优先完成昨日三项候选。榜单：[综合](https://github.com/trending?since=daily)、[Python](https://github.com/trending/python?since=daily)、[TypeScript](https://github.com/trending/typescript?since=daily)、[JavaScript](https://github.com/trending/javascript?since=daily)、[Rust](https://github.com/trending/rust?since=daily)、[Go](https://github.com/trending/go?since=daily)、[C++](https://github.com/trending/c++?since=daily)、[Java](https://github.com/trending/java?since=daily)、[Notebook](https://github.com/trending/jupyter-notebook?since=daily)、[HTML](https://github.com/trending/html?since=daily)。

## X：原生入口无法读取，不填写热度与社群共识

[David Ondrej入口](https://x.com/DavidOndrej1)在本轮可读的Director视频描述中有直接回链。网页工具无法打开，原生HTTP200仅为“JavaScript is not available”；[PhysicsNeMo实时搜索](https://x.com/search?q=%22PhysicsNeMo%22&src=typed_query&f=live)与[AiToEarn实时搜索](https://x.com/search?q=%22AiToEarn%22&src=typed_query&f=live)也是同一提示。

本轮没有独立可读的相关原帖 / 完整回复线程，不填写Views、点赞、转帖或争议规模。搜索出现的历史NVIDIA聚合主题不等同PhysicsNeMo当日讨论；第三方AiToEarn作者资料未据此升级为原生账号验证。上述均C级观察入口，不据此判断平台没有讨论。

## Instagram：账号登录与泛标签聚合仍是缺口

搜索发现的[David Ondrej账号入口](https://www.instagram.com/davidondrej1/)原生HTTP200后重定向到登录；本轮不能独立核账号内容和项目原帖。[physicsnemo标签](https://www.instagram.com/explore/tags/physicsnemo/)转到popular聚合，只有登录 / 导航文本，无可归属的项目原帖、日期和互动量。

这些C级入口不能证明三项目在Instagram走红，未采用标签累计数或搜索发现页的播放量；也未把AiToEarn支持Instagram发布写成其自身在Instagram的传播证据。

## YouTube：一条近期Cloudroom宣传与两条历史AiToEarn演示

| 视频 | 本轮原生元数据 | 关联与限制 |
| --- | --- | --- |
| [Director just destroyed all other AI agents… it’s insane](https://www.youtube.com/watch?v=hkMvZsa8s8g) | David Ondrej，**2026-12-17**，累计 **69,120 views**；[oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=hkMvZsa8s8g&format=json)同标题 / 作者。 | 描述直接回链cloudroom仓库与官网，是项目作者宣传；标题的优越性与free不作独立基准 / 费用结论。 |
| [How to publish content to 4 social media platforms in 40 seconds using Nano Banana pro?](https://www.youtube.com/watch?v=5041jEKaiU8) | Harry w，**2025-11-21**，累计 **7,210 views**；[oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=5041jEKaiU8&format=json)同标题 / 作者。 | 当前AiToEarn README直接链接的历史Publish演示；标题中的40秒不是本轮计时。 |
| [Generating an episode of an animated cartoon with just one sentence?](https://www.youtube.com/watch?v=y900LxIrZT4) | Harry w，**2026-01-04**，累计 **15,962 views**；[oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=y900LxIrZT4&format=json)同标题 / 作者。 | README链接的Create演示，描述回链aitoearn.ai并作营销对比；未复现成片质量、成本或“10x”主张。 |

元数据取自watch页`ytInitialData`，播放器均 **LOGIN_REQUIRED / Sign in to confirm you’re not a bot**；播放器本身没有videoDetails不妨碍页面另一处元数据可读。B级仅覆盖标题、作者、日期、描述和累计views，未完整观看、听音、核字幕或评论，不作为今日增量。Cloudroom搜索页的相对“2d ago”没有代替watch页的12-17日期。

## 讨论与争议：输出好看、开源与自托管分别证明什么

| 问题 | 本轮已核材料 | 判断边界 / 验收重点 |
| --- | --- | --- |
| 物理图像是否等于正确物理解 | PhysicsNeMo Darcy训练采用归一化MSE，验证图默认norm为单位变换，所谓relative error为归一化变量差。 | 重新定义物理单位、误差分母、边界 / 守恒及独立测试；不凭图题作物理验收。 |
| 开源技能是否稳定提升Agent | Discover技能4任务、2次尝试的自报评估，Effectiveness相对无技能基线Claude -9%、Codex -5%。 | PASS不是全面提升；小样本不是物理模型基准或完整安全证明。 |
| 一键发布是否始终等待确认 | AiToEarn文档省略publishAt即立即发布，渠道和模式按实际工具目录。 | 授权发布请求、产品确认界面、任务收据和原平台成功分别核；超时先回查。 |
| 自托管是否等于每会话隔离 / 不外发 | Cloudroom自托管线程共享机器，默认无批准提示；托管历史外存、模型请求及桌面遥测各自独立。 | 一个可信用户一台VM，核真实权限、登录同步、网络出口与恢复。 |
| 免费开源是否覆盖托管 / 模型账单 | AiToEarn Relay / 模型及媒体probe有服务费用，Cloudroom v212部分保存 / Publish属付费能力。 | 分列软件许可、算力、模型、存储与运维；不将视频宣传当价格或质量保证。 |

来源：[Darcy训练](https://github.com/NVIDIA/physicsnemo/blob/84ffe103a9e228335ca59987ed3674c0c2715195/examples/cfd/darcy_fno/train_fno_darcy.py)、[验证器](https://github.com/NVIDIA/physicsnemo/blob/84ffe103a9e228335ca59987ed3674c0c2715195/examples/cfd/darcy_fno/validator.py)、[技能评估](https://github.com/NVIDIA/physicsnemo/blob/c34108443f3bb5f491d4e4d587606cfcb1ad3322/skills/physicsnemo-discover/BENCHMARK.md)、[AiToEarn发布指南](https://github.com/yikart/AiToEarn/blob/13c893d103f98d1698ab12749072ff88c48c3995/skills/aitoearn/references/publishing.md)、[Cloudroom部署边界](https://github.com/davidondrej/cloudroom/blob/a7f0f4e2386397655c42effe3c2a838d6ca1d277/core/docs/setup.md)。以上为上游公开材料与工程分析，未称已核社媒共识或争议规模。

## 后续跟踪与维护结果

- PhysicsNeMo：固定GPU环境、小例子与物理单位误差 / OOD / 恢复；AiToEarn：测试账号单条发布、OAuth撤销、镜像digest / 自动登录 / Relay与费用；Cloudroom：固定Core / GUI / harness、停止 / 断线恢复 / 登录同步、托管和自托管分开验收。
- 新候选先核GNM、Mimik、Dossier；保留同名键、TokenEconomizer费用分母与前几日运行验收，未重复宣称已完成。
- 本轮静态读取上游和平台元数据，未安装运行上游、启用其技能、读取用户凭据、修改Agent配置、调用模型 / 子Agent、授权业务 / 社媒账号、发布内容、配对设备、创建调度、部署或下载独立制品 / 数据 / 权重 / 媒体。
- 已同步三份七节指南、首页三个既有分类 / 日期 / 实际目录数及TODO；21个项目章节、日报7节 / 四平台、1,117目录、464个本地链接、示例Bash语法均通过。62个正文来源URL均HTTP200，六文件Markdown lint通过；精确提交本轮六文件并保留AGENTS.md原修改。AiToEarn README所提本地部署文档已缺失（单独核得404），正文改用在线部署指南并注明漂移；HTTP200不代表已读到社媒原帖或可观看视频。
