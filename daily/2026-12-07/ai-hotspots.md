<!-- markdownlint-disable MD013 -->

# AI 热点日报｜2026-12-07

- 采样：2026-12-07（Asia/Shanghai）本轮快照；GitHub `stars today` 为滚动 daily，API stars / forks / open issues、X Views 和视频播放为累计量，均不换算成本地自然日增量，不作跨平台排名。
- 范围：综合、Python、TypeScript、JavaScript、Rust、Go、C++、C、Shell、Jupyter Notebook 十个官方 daily 页；首次建档三项，不表示今天首次开源或上榜，其他项目未全量重审。
- 证据：A 为官方榜单、API、固定源码 / 文档；B 为可读原帖、有限回复、原生视频元数据与 oEmbed；C 为关联未确认或不能取得项目内容的观察入口。作者报告、静态阅读与本轮实测分开。
- 获取：Web 工具直开 Trending 与部分社媒失败；原生 HTTP 十个榜单均 200，取得下述 X 原帖及 YouTube 页面。`search-layer` 两条近期查询为空，Web 搜索补充了发现入口；第三方摘要未代替上游事实核查。
- 去重：核 `projects/` 目录、owner/repo、ID `1385946301` / `1304957651` / `1407972121`，未见同上游旧档；实际目录 **1,090 → 1,093**，复用两个既有分类，保留 AGENTS.md 原有修改。

## 今日重点

- **Strata：本地模型工作台，先核设备与实际权限。** 综合 daily +1,171；应用、Control 与 engine 分版本，Manual 批准不构成目录隔离，Loop 与 speculative drafting 分开。[新指南](../../projects/Strata/README.md)
- **icm-architect：把可接续流程写进文件，但检查仍需落实。** 综合 daily +2,810；以编号、契约、模板与检查组织工作，无发行版，现主线最后提交为 10-24；重组已有目录须核外部引用与大小写冲突。[新指南](../../projects/icm-architect/README.md)
- **Basalt：收窄到 Blackwell，基准与版本一起读。** 综合 daily +304；最新正式 v0.7.0，主线已有 0.7.1 修复说明；不能把并发总吞吐、BF16 分布一致性或主线修复当作全面任务表现。[新指南](../../projects/basalt/README.md)

## GitHub：三项新建档及其他榜单观察

| 项目 | 官方 daily | API 累计 stars / forks / open issues | 版本与核查范围 |
| --- | --- | --- | --- |
| [Niko1221/Strata](https://github.com/Niko1221/Strata) | 综合 / C++ **+1,171** | 53,705 / 6,197 / 2,389 | 应用 v0.2.28，主线 `209be8e`；9,694 项 tree、指定文件静态阅读；未启动。 |
| [RinDig/icm-architect](https://github.com/RinDig/icm-architect) | 综合 / Python **+2,810** | 7,217 / 633 / 16 | 无 Releases，主线 `8bc2f56`；29 项 tree、方法与脚本；未安装或迁移。 |
| [jesdga95/basalt](https://github.com/jesdga95/basalt) | 综合 / C++ **+304** | 3,381 / 608 / 306 | 正式 v0.7.0，主线 `c12e85b`；2,312 项 tree、平台 / 配置 / 基准等；未编译或推理。 |

open issues 含 PR；同仓跨榜不累加。连接器核三项元数据、默认分支 SHA、发行列表、两个 tag commit 和三棵非截断 tree；完整 tree 不等于逐文件安全审计。Strata 与 Basalt 虽有代码派生关系，ID 与当前工程定位不同，分别建档。

| 其他项目 | daily 快照 | 本轮取舍 |
| --- | --- | --- |
| [andrewyng/openworker](https://github.com/andrewyng/openworker) | 综合 / Python +498 | 已有指南；本轮不重验版本、callback 与 sandbox。 |
| [Infisical/infisical](https://github.com/Infisical/infisical) | 综合 / TypeScript +702 | 昨日已建档，今天仅记榜单，不重复写同一指南。 |
| [dmtrKovalenko/fframes](https://github.com/dmtrKovalenko/fframes) | Rust +505 | 已有档案；本轮浅查元数据见 v1.4.2，未重审渲染质量与 CPU / GPU 差异。 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Shell +928 | 现有 `projects/skills` 是 vercel-labs/skills，继续保留 owner-aware 键待办，不覆盖旧页。 |
| [ArnasDon/wacrm](https://github.com/ArnasDon/wacrm) | 综合 / TypeScript +357 | 未建档候选；营销发送、账号与数据处理尚未核，不据榜单声称可生产使用。 |
| [Hao0321/Editkin](https://github.com/Hao0321/Editkin) | TypeScript +284 | 未建档候选；可编辑时间线、AI 命令和媒体授权待后续验证。 |

Bitcoin 综合 +276 不强行纳入 AI 核心项目。本次是重点选择，不声称覆盖全部新上榜项目。

榜单来源：[综合](https://github.com/trending?since=daily)、[Python](https://github.com/trending/python?since=daily)、[TypeScript](https://github.com/trending/typescript?since=daily)、[JavaScript](https://github.com/trending/javascript?since=daily)、[Rust](https://github.com/trending/rust?since=daily)、[Go](https://github.com/trending/go?since=daily)、[C++](https://github.com/trending/c++?since=daily)、[C](https://github.com/trending/c?since=daily)、[Shell](https://github.com/trending/shell?since=daily)、[Notebook](https://github.com/trending/jupyter-notebook?since=daily)。

## X：Loop 的速度与质量，要分别提供证据

[GitHub 作者资料](https://github.com/Niko1221)直接回链 [coldniko](https://x.com/coldniko)，X 简介也回链 Strata，账号关联已核。

| 可读原帖 | 可核累计热度 | 内容与边界 |
| --- | --- | --- |
| [作者 12-04：Qwen4 接入 Strata](https://x.com/coldniko/status/2128881917902660037) | **139.7K Views**，原帖约数标签 | 宣布模型接入并声称 Loop 质量约提升 15%；未在原帖给出统一评测任务、指标与分母，不能据此写成已证提升。 |
| [unbug 12-04：Loop 与 no loop + MTP 对比](https://x.com/unbug/status/2128917066371768536) | **21.6K Views**，原帖约数标签 | 自报 Q4_K_XL 两种配置约 75 / 150 tps；是单用户演示表述，本轮未播放视频、核硬件 / 完整输入或重测，不构成独立引擎排名。 |

作者帖可读回复主要是后续计划和简短反应；社区对比帖一条可读回复谈到画面中的物理系统，并明确自己另做的 Loop 尚未亲测。有限样本支持“有人比较速度 / 输出并期待后续”，不能概括为社群共识或完整争议。Loop 增加推理计算与 MTP 猜后验证的目标不同，不能混称同一种免费加速。

本轮没有取得可确认 icm-architect / Basalt 项目关联的独立 X 原帖；[同名 RinDig 候选](https://x.com/RinDig)显示历史无关内容，未认作 GitHub owner。原帖日期早于本地采样日，累计 Views 不代表今日触达，也不证明 GitHub 增星由它们引起。

## Instagram：同名标签不等于项目传播

原生请求取得 [Strata 标签入口](https://www.instagram.com/explore/tags/strata/)，重定向到宽泛 popular 页，显示 **1.1M reels**；该词可用于许多无关主题，未取得能关联本项目的具体帖子、日期、互动或评论。这个累计标签量不计入 AI 项目热度。

[artificialintelligence 标签入口](https://www.instagram.com/explore/tags/artificialintelligence/)同样只有宽泛页面，不能证明今日三项目的传播。icm-architect / Basalt 亦未取得可确认项目级 Instagram 样本；本节记为 C 级证据缺口，不推断平台没有讨论。

## YouTube：两段历史内容可核元数据，播放受限

| 视频 | 原生页面累计播放 / 日期 | 关联与范围 |
| --- | --- | --- |
| [ICM Explained (Folders Over Agents) in Five Minutes.](https://www.youtube.com/watch?v=dZ8P7zevuGw) | **50,139 views**；2026-09-21；Jake Van Clief | 从第三方索引发现，再核原生描述直接链接 RinDig/icm-architect 与 ICM 论文；标题、频道经 [oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=dZ8P7zevuGw&format=json)交叉确认。不是 12 月新发布的教程。 |
| [New Strata App: Qwen3.8-Flash-Next Q5 at 1M Context on M5 Max + Q2 on M6 Mac mini](https://www.youtube.com/watch?v=DWqHGeNExgA) | **22,365 views**；2026-10-20；Execute Automation | 第三方演示，描述回链 Strata 0.2，元数据经 [oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=DWqHGeNExgA&format=json)核对；不能代表当前 v0.2.28 或 Qwen4。 |

描述中 ICM 侧重方法，Strata 列量化、Apple 配置、加载与性能章节，后者还包含课程推广；仅据标题 / 描述不评价实际画面、答案或效果。两播放器均返回 `LOGIN_REQUIRED / Sign in to confirm you’re not a bot`，本轮未登录、下载媒体、完整观看或采集完整评论。历史累计播放不代表今日热度；未取得 Basalt 同日可核视频样本。

## 讨论与争议：结构、速度和权限都需要自己的验收

除上述有限 X 样本，以下为**固定文档 / 源码与工程判断**，不冒称社媒舆论统计。

| 问题 | 可核依据 | 实践含义 |
| --- | --- | --- |
| “本地”是否就不会外发或改其他目录 | Strata 文档列搜索、外部模型、MCP / tunnel；Manual 不限制在聊天起始目录。 | 对每个入口、数据出口和工具权限独立验证。 |
| “目录取代编排”是否适合所有任务 | ICM 自述适合顺序、可检查、可重复工作，明确排除部分实时协作 / 高并发场景。 | 流程约定、宿主执行与真实锁 / 状态一致性分开。 |
| 链接和引文脚本通过是否就可以发布 | links 跳过 web / anchor 等，quotes 检字面和指定位置。 | 仍核来源、语义、完整性与交付文件，模型 `pass` 不是独立证明。 |
| 正式版是否已包含 changelog 的所有修复 | Basalt 最新正式 v0.7.0，主线 0.7.1 文档列出特定 pack、RAM expert 和并发回归修复。 | 同时固定 engine / pack SHA，主线静态报告与正式制品分开。 |
| 更高 tok/s 或更低 KLD 是否就是任务更好 | 社区 run 有固定 RAM / fixture 条件，quality suite 用 teacher forcing 与概率截断。 | 报首 token、单用户 / 总吞吐、错误率及任务 holdout，避免互换指标。 |

Strata / ICM / Basalt 根代码为 MIT；第三方代码、模型 / drafter、导入资料分别核许可，不能将“开源”写成对所有输入输出的统一授权。

## 验证范围与接续

- 三份指南均含定位、用法、原理、价值、风险边界、补充建议与参考资料；同步两个分类、首页最新日期 / 实际目录数和 TODO。
- 接续：Strata 逐设备 / 模型 / engine 兼容、Manual / Plan / 定时任务与网络共享；ICM 在目录副本上的无记忆接续、迁移 / 外部引用 / 冲突 / 检查失败；Basalt 正式 / 主线与 pack 组合、跨会话 / 长 prompt / 并发 / 取消恢复和独立任务基准。
- 本轮为公开资料、源码与元数据核查；未安装运行上游、读用户凭据、授权登录、调用模型、迁移目录、启动服务、改系统 / Agent 配置、发社媒或下载独立制品 / 数据 / 权重 / 媒体。
- 检查通过：21 个项目章节、日报七节 / 四平台、两个分类、1,093 个实际目录及 420 个本地链接；64 个正文来源 / 访问入口均 HTTP 200，其中两项 Instagram 为已披露的宽泛 popular 页跳转，不代表项目内容可读。六文件 Markdown lint 与 diff 空白检查通过；提交只含本轮六个文件。
