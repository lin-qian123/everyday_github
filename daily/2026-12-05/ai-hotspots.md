<!-- markdownlint-disable MD013 -->

# AI 热点日报｜2026-12-05

- 采样：2026-12-05（Asia/Shanghai）07:03 起；GitHub `stars today` 为滚动 daily 快照，API stars / forks / open issues、X views 和视频播放均为累计量，不换算本地自然日增量，不做跨平台排名。
- 范围：综合、Python、TypeScript、JavaScript、Rust、Go、C++、C、Shell、Jupyter Notebook 十个官方 daily 页；选择三项尚未建档的 AI 项目。“本仓首次建档”不表示今天首次上榜或开源，其余项目不作全量重审。
- 证据：A 为官方榜单、API、固定源码 / 文档与注册表；B 为可读原帖、有限回复和原生视频元数据 / oEmbed；C 为登录或宽泛聚合入口。作者报告、静态发现和本轮实测分别说明。
- 获取：Web 工具直开四个 Trending 页报不可访问，原生 HTTP 十页均 200；跨平台搜索仅取得部分 YouTube 结果，X 改读公开原帖。GitHub 连接器核三个 ID、主线 SHA、发行与非截断 tree；注册表只核元数据，未下载发布包。
- 去重：核 `projects/`、owner/repo 及 ID `1306128367` / `954873280` / `669879380`，未见同一上游或 ID 档案；目录 **1,084 → 1,087**，沿用三个分类，保留 AGENTS.md 用户既有修改。

## 今日重点

- **OpenWorker：桌面应用与 SDK 要分版本看。** 综合 daily +291；桌面 Python 主线 0.3.4、旧 runtime tag、技能发行与 npm SDK beta.6 各有对象，版本文档还停在 beta.4。批准、sandbox 和业务回调权限也须分别核。[新指南](../../projects/openworker/README.md)
- **A2A：通信规范不能代替业务去重。** Shell daily +16；规范 v1.0.1 与 Python SDK 1.4.0 不同编号，Send Message 仅可选幂等，取消不保证成功，webhook 也不是最终必达保证。[新指南](../../projects/A2A/README.md)
- **LLMs-from-scratch：读懂训练闭环，也读懂评价分母。** Notebook daily +55；1.0.20 的依赖路径、教学 loss、模型裁判解析失败、权重保存和书 / 图许可有明确边界。[新指南](../../projects/LLMs-from-scratch/README.md)

## GitHub：三项新建档及榜单观察

| 项目 | 官方 daily | API 累计 stars / forks / open issues | 版本与范围 |
| --- | --- | --- | --- |
| [andrewyng/openworker](https://github.com/andrewyng/openworker) | 综合 / Python **+291** | 20,385 / 2,948 / 459 | main `83dc779`；最新 GitHub release 是 11-07 技能包，不是 runtime。npm SDK beta.6 / builder beta.9，均未安装。 |
| [a2aproject/A2A](https://github.com/a2aproject/A2A) | Shell **+16** | 26,826 / 2,731 / 349 | main `33e0c1a`；规范 v1.0.1 于 05-28 发布，PyPI SDK 1.4.0；未做互通测试。 |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Notebook **+55** | 109,561 / 16,930 / 15 | main `af6f1ca`；无 GitHub Releases，源码 / PyPI 1.0.20；未训练或推理。 |

open issues 含 PR；同仓跨榜不累加。完整 SHA、tag commit、固定文件和注册表入口见各指南。OpenWorker、A2A 目录 tree 均非截断，仍只抽查相关文件，不能称全仓审计。

其他榜单观察如下；本轮未重验旧指南或解决同名目录映射：

| 项目 | daily 快照 | 观察边界 |
| --- | --- | --- |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 综合 +743 | 现有 `projects/skills` 记录 vercel-labs/skills，不能因此称该 owner 已建档；保留同名键待办，不覆盖。 |
| [openui](https://github.com/thesysdev/openui) | 综合 +222 | 界面规范、生成内容与业务授权分别验证。 |
| [plugins](https://github.com/cursor/plugins) | 综合 +279 | 12-04 已刷新；今日只记榜单，不重复改指南。 |
| [chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 综合 +156 | 浏览器访问权与会话敏感数据须另核。 |
| [TradingAgents](https://github.com/TauricResearch/TradingAgents) | 综合 +212 | 研究框架热度不作为真实交易表现证据。 |
| [orca](https://github.com/stablyai/orca) | TypeScript +2,417 | 未重核多设备、账户授权及底层执行边界。 |

Infisical 综合 +102、antumi TypeScript +190、PaddleOCR Python +73 等留作候选，未在本轮形成完整指南。Bitcoin +47 等非 AI 核心项目不因榜位强行收录。

榜单入口：[综合](https://github.com/trending?since=daily)、[Python](https://github.com/trending/python?since=daily)、[TypeScript](https://github.com/trending/typescript?since=daily)、[JavaScript](https://github.com/trending/javascript?since=daily)、[Rust](https://github.com/trending/rust?since=daily)、[Go](https://github.com/trending/go?since=daily)、[C++](https://github.com/trending/c++?since=daily)、[C](https://github.com/trending/c?since=daily)、[Shell](https://github.com/trending/shell?since=daily)、[Notebook](https://github.com/trending/jupyter-notebook?since=daily)。

## X：本地模型实测报告与开放权重差距讨论

[rasbt 账号](https://x.com/rasbt)简介的作者名及书籍链接与仓库相符；其个人官网本轮返回 406，未独立确认官网回链。以下是可读原帖的作者陈述，不作为官方模型发布或本轮独立实测。

| 原帖 | 可核累计热度 | 内容与证据限制 |
| --- | --- | --- |
| [12-04：Qwen4 本地比较](https://x.com/rasbt/status/2128877203689521377) | **31.7K Views**，原帖标签约数 | 作者报告 DGX Spark、8K context、Q4_K_M 下，Qwen4 约 55 tokens/s，dense Qwen3.8-27B 约 11.5；峰值 RAM 32.5 / 20.2 GB。未核日志、模型制品、完整基准或重跑，不能直接跨硬件推广。 |
| [12-03：开放权重与前沿的差距](https://x.com/rasbt/status/2128511153374482839) | **86.3K Views**，原帖标签约数 | 正文提出差距问题，具体比较包含媒体；本轮未独立读取图中全部数据或复算，不据此给出“落后几个月”的定论。 |

仅读到有限跟帖：作者[补充同类 MoE 比较多约 12 GB 内存](https://x.com/rasbt/status/2128889828884250926)，又称[可用 lazy-mode 把 n-gram table 放 SSD](https://x.com/rasbt/status/2128927958647926911)；这些仍是作者自报。另一帖下，[Nathan Lambert 提供自己维护的指标面板入口](https://x.com/natolambert/status/2128595954446303424)，[用户表示原以为差距在扩大](https://x.com/cmitsakis/status/2128511953173635535)。样本不足以代表完整评论或社群共识。

上述是学习仓库作者的相关模型讨论，不能当作 LLMs-from-scratch 的性能。Andrew Ng 的[官网](https://www.andrewng.org/)回链 [AndrewYNg](https://x.com/AndrewYNg)，公开主页可读，但本轮没有取得 OpenWorker 同日项目级原帖；A2A 项目级 X 原帖亦未取得，不推断平台没有讨论。

## Instagram：候选账号登录，缺项目级互动证据

- 候选 [andrewyng](https://www.instagram.com/andrewyng/) 与 [sebastianraschka](https://www.instagram.com/sebastianraschka/) 均重定向登录。本轮没有独立确认这两个 Instagram 账号的官方归属，也未读到相关具体帖子 / 日期 / 互动 / 评论。
- [aiagents 标签](https://www.instagram.com/explore/tags/aiagents/)转 popular，标题 **129K reels** 是宽泛主题累计约数，不能分配给 OpenWorker / A2A 或换算今日增长。
- 记为 C 级访问缺口，不编造项目在 Instagram 的讨论和传播范围。

## YouTube：作者历史环境教程，核元数据未观看

LLMs-from-scratch 的[固定 setup 文档](https://github.com/rasbt/LLMs-from-scratch/blob/af6f1ca1b7f3b9b4f3f819ea976cf514b751c04f/setup/README.md)直接链接 [Build an LLM from Scratch 1: Set up your code environment](https://www.youtube.com/watch?v=yAcWnfsZhzo)。本轮原生页核到作者 **Sebastian Raschka**、发布日期 **2025-02-26**、累计 **266,441 views**；[oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=yAcWnfsZhzo&format=json)核对标题、作者和频道。描述回链同一 GitHub 仓库，内容定位为 uv / Python 环境补充教程。

搜索快照仍为 230,041 views，与本轮原生元数据不同，采用本轮原生值；不把历史累计播放写成今日热度。页面 playabilityStatus 为 OK，但本轮未实际播放、下载、完整观看或采评论，亦未用较新的 reasoning-from-scratch 视频替代本项目证据。旧视频环境建议与当前依赖应分开核。

## 讨论与争议：框架承诺如何落到可验证行为

除上面有限 X 跟帖，以下为**静态证据与工程判断**，不冒称社媒争议已形成共识。

| 问题 | 可核证据 | 实践含义 |
| --- | --- | --- |
| 同一仓库是否等于一个版本 | OpenWorker main manifest 0.3.4、SDK beta.6，版本文档仍列 beta.4 / runtime beta.3。 | 分别固定 Desktop、SDK、helper 与技能，不能把旧文档自动归入当前包。 |
| 支持 sandbox 是否表示所有动作都隔离 | OpenWorker 文档将命令 / 文件、模型循环、连接器及应用回调分开，并允许显式共享凭据。 | 核实际执行模式、共享配置和连接器账户，不只看 UI 模式。 |
| A2A 重试是否不会重复执行 | 规范的 Send Message 幂等为可选；取消不保证成功，webhook 重试也可选。 | 建业务去重、查询与对账，不能靠 protocol 标签保证一次执行。 |
| 单个教学分数是否代表完整能力 | LLM 教学脚本一次评一批；裁判无法解析的输出被跳过。 | 报告评价范围、有效 / 失败分母，并增加独立测试与人工抽查。 |
| 权重保存是否等于完整恢复 | 抽查脚本只保存 model state_dict。 | 续训需另外保存优化器、随机数及数据位置并实际恢复验证。 |

## 验证范围与接续

- 三份新指南均为中文七节，沿用 Coding Agents、Agent 框架、AI 学习三个分类；首页日报入口 / 项目数和 TODO 同步更新。
- 三项身份、主线 SHA、发行列表、两个 tag commit、完整非截断 tree 和包元数据已核；只做指定文件静态抽查，未验收发布包内容、互通或性能。
- 已核 21 个项目章节、日报七节 / 四平台、三个分类、1,087 个实际目录及 412 个本地链接；68 个正文来源 / 访问入口均返回 HTTP 200，登录重定向不当作内容可读。六文件 Markdown lint 和 diff 空白检查通过，仅提交本轮文件。
- 接续：OpenWorker 固定版本组合 / 实际批准和执行边界；A2A 去重、取消、通知失败与多租户越权；LLM 环境、完整评价分母、独立测试及恢复；补 Instagram 项目级原帖和完整视频 / 评论证据。
- 本轮未安装运行上游、登录授权、读取用户凭据、调用模型、启动 Agent 服务、连接业务账户、发布社媒、训练 / 推理、修改系统或下载独立模型 / 数据 / 二进制 / 媒体。
