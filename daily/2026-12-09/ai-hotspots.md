<!-- markdownlint-disable MD013 -->

# AI 热点日报｜2026-12-09

- 采样：2026-12-09 07:04 起（Asia/Shanghai）本轮快照；GitHub stars today 是滚动 daily，API stars / forks / open issues、X Views 和 YouTube views 为累计量，不换算为本地自然日增量，不作跨平台排名。
- 范围：综合、Python、TypeScript、JavaScript、Rust、Go、C++、C、Shell、Jupyter Notebook 十个官方 daily 页；选择三项旧档案原位刷新，不声称覆盖全部新项目或当天首次上榜。
- 证据：A 为官方榜单、API、固定源码 / 文档；B 为可读原帖、有限回复、视频原生元数据 / oEmbed；C 为只有入口或身份 / 内容未核实的样本。静态阅读和实际运行分别报告。
- 获取：Web 直开 Trending / 部分社媒失败，原生 HTTP 十榜均 200；search-layer 两条近期查询为空。Web 搜索用于发现，随后核上游与原帖，未使用第三方榜单代替官方 daily。
- 去重：目录与 owner/repo 一一对应，核 ID `1267145484` / `1185590488` / `1238120057`，原位更新 magnitude、ai-engineering-from-scratch、i-have-adhd；实际目录 **1,096 → 1,096**，同步三个既有分类。保留 AGENTS.md 原修改。

## 今日重点

- **Magnitude：旧 CLI 指南需要升级为引擎与网络拓扑说明。** 综合 / Rust +1,416；0.3.20 与主线 40 commits 分开，核分层专家、harness gateway、更新 pin、LAN / SSH / Docker 权限。[更新指南](../../projects/magnitude/README.md)
- **AI Engineering from Scratch：关注可检查产物和版本化测量。** 综合 / Python +219；v2026.12.1，SGLang 1.0 L4 与旧 0.5.22 数据分开，不能把 skip 或平均吞吐当全面复现。[更新指南](../../projects/ai-engineering-from-scratch/README.md)
- **i-have-adhd：发行、宿主实现与历史评测分别核。** Python +308；v0.5.0 已发布，主线还有 hook 修正；旧评测虽平均分上涨，仍标明 gate failed。[更新指南](../../projects/i-have-adhd/README.md)

## GitHub：三项原位刷新与榜单取舍

| 项目 | 官方 daily | API 累计 stars / forks / open issues | 版本与核查范围 |
| --- | --- | --- | --- |
| [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) | 综合 / Rust **+1,416** | 12,992 / 1,091 / 78 | CLI 0.3.20；主线 0cedf16，7,258 项 tree；tag 文档、配置与 telemetry 静态抽查。 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 综合 / Python **+219** | 82,358 / 14,891 / 76 | v2026.12.1；主线 37de61e；根目录、manuals / site 子树及指定文件。 |
| [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) | Python **+308** | 65,544 / 3,862 / 44 | v0.5.0；主线 a4335cf，116 项 tree；manifest / hooks / 评测与安装文档。 |

连接器核元数据、主线 / 三个 tag SHA、Release；Magnitude / i-have-adhd 非截断整树，课程整仓 recursive tree 失败后改核非截断 manuals / site 子树（7,233 / 1,755 项）。tree 可列举不等于全仓审计。Magnitude 正式版到主线 40 commits，i-have-adhd 5 commits；版本差异与引用在各指南中。open issues 含 PR，同仓跨榜只计一次。

| 其他观察 | daily 快照 | 本轮取舍 |
| --- | --- | --- |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 综合 / TypeScript +400 | 已有档案，保留下一轮版本 / 权限刷新候选；本轮未重验。 |
| [RinDig/icm-architect](https://github.com/RinDig/icm-architect) | 综合 / Python +1,704 | 12-07 已建档，不重复同一方法指南。 |
| [thesysdev/openui](https://github.com/thesysdev/openui) | 综合 / TypeScript +1,182 | 现有 projects/openui 指向 wandb/openui，不是同一上游；保留 owner-aware 键待办，未覆盖。 |
| [Niko1221/Strata](https://github.com/Niko1221/Strata) | C++ +1,879 | 已有档案，本轮仅榜单观察。 |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | 综合 / Python +713 | 继续作为候选，尚未核任务范围 / 执行权限；未扫描任何目标或确认自主测试效果。 |
| [ArnasDon/wacrm](https://github.com/ArnasDon/wacrm) | TypeScript +110 | 继续候选，账号、发送与业务数据边界待核。 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Shell +808 | 与现有 vercel-labs/skills 不同 owner；不错误去重或覆盖。 |
| [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI) | 综合 / JavaScript +576 | 昨日新建档，本轮不重复 CLI / 扩展 / profile 审阅。 |

Helm、Flux、Node 等通用基础设施不因上榜就强行纳入 AI；增星不证明质量、因果传播或生产成熟度。

来源：[综合](https://github.com/trending?since=daily)、[Python](https://github.com/trending/python?since=daily)、[TypeScript](https://github.com/trending/typescript?since=daily)、[JavaScript](https://github.com/trending/javascript?since=daily)、[Rust](https://github.com/trending/rust?since=daily)、[Go](https://github.com/trending/go?since=daily)、[C++](https://github.com/trending/c++?since=daily)、[C](https://github.com/trending/c?since=daily)、[Shell](https://github.com/trending/shell?since=daily)、[Notebook](https://github.com/trending/jupyter-notebook?since=daily)。

## X：两条历史原帖可读，不冒充今日传播

身份链：Magnitude [固定 README](https://github.com/magnitudedev/magnitude/blob/85dcc5a8670583b4e03d831deba66f7184b13335/README.md)回链 [usemagnitude](https://x.com/usemagnitude)，账号反向链接同一仓库；[rohitg00 的 GitHub 资料](https://github.com/rohitg00)回链 [ghumare64](https://x.com/ghumare64)。

| 可读原帖 | 本轮可核累计量 | 内容与边界 |
| --- | --- | --- |
| [Magnitude Inkling 2 公告](https://x.com/usemagnitude/status/2127792014871650484) | **1,078 Views**；2026-12-01 | 列 Mini 的 RTX 5090 396 tok/s、M5 Pro 80、RTX 3060 54，以及 Small 的 Spark 17；模型 / quant / 设备不同，都是上游报告，未独立复测。 |
| [课程作者介绍](https://x.com/ghumare64/status/2127006093217857642) | **19K Views**；2026-11-29，平台取整 | 介绍 20 phases / 542 lessons 与 tutor，原帖的宿主调用写法须与当前 README 对照，不能替代当日安装验证。 |

课程线程可读[一条 11-30 回复](https://x.com/kiranadimatyam/status/2127194245194743841)，建议 tutor 在问答中不要过早泄露答案，并称自己修改了反馈文件。这是一个用户建议，不是课程广泛失效或已修复的证据；未采集完整评论。[ayghri GitHub](https://github.com/ayghri)回链 [AyGhriTweets](https://x.com/AyGhriTweets)，可读有限时间线，但本轮未取得同日项目原帖与明确热度。

以上是历史累计数，不证明今天触达、GitHub 增星来自这些帖子，或社区形成共识。

## Instagram：标签入口可访问，项目证据仍缺失

[ihaveadhd 标签](https://www.instagram.com/explore/tags/ihaveadhd/)和 [aiengineering 标签](https://www.instagram.com/explore/tags/aiengineering/)原生 HTTP 200，但均跳转 popular 页面，只取得标题 / 登录 / 页脚。前者是宽泛生活与健康同名标签，不能关联为本 skill 的传播；后者也未取得能回链课程的具体帖子、日期、评论或互动量。未取得 Magnitude 项目级样本。

搜索未补到可独立核实的项目原帖；记为 C 级覆盖缺口，不把 HTTP 成功、标签总量或同名账号当作项目热度，也不推断平台无相关讨论。

## YouTube：两条第三方历史视频，已核元数据未观看

| 视频与关联 | 原生累计量 / 日期 | 可复核状态 |
| --- | --- | --- |
| [I Tried This ADHD Skill and Claude Stopped Yapping](https://www.youtube.com/watch?v=NEl8kPWZP_Y)，Kacper Rutkiewicz / AI Made Simple | **4,404 views**；2026-08-19 | 当前上游 README 推荐并明确是早期版本；描述回链 ayghri/i-have-adhd，不能当 v0.5.0 验收。 |
| [AI Engineering from Scratch: 523 Lessons Built From the Math Up](https://www.youtube.com/watch?v=IDDFWwDYeQY)，CLI Stack | **624 views**；2026-09-25 | 描述对应课程、注明旧 commit 319c898，并讨论旧课数 / 跳过项；不把 523 与当前 542 的差异误写成同时矛盾。 |

原生 watch 页的 ytInitialData 给出日期与 views；两条 [skill oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=NEl8kPWZP_Y&format=json) / [course oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=IDDFWwDYeQY&format=json)核对标题与频道。播放器均返回 LOGIN_REQUIRED / bot 登录验证，本轮未登录、下载媒体、完整观看或听评；内容判断仅限描述与源码对应，描述声称的实验不是本轮验证。未取得三项目同日新视频样本。

## 讨论与争议：把指标和验收条件放回具体范围

除上述有限课程回复外，以下是机制 / 文档层评估问题，不声称发生了大规模争论。

| 议题 | 已有证据 | 仍需验证 |
| --- | --- | --- |
| SSD 专家流送是否等于任何大模型都可用 | Magnitude 依赖支持家族、活跃计算、分层带宽与量化。 | 长 prompt、并发、质量、冷启动、NVMe / RAM 条件与完整成本。 |
| 本地推理是否等于全流程不外发 | Codex hosted 路由经过 gateway，下载、更新和 OTLP 各有入口。 | 各路由实际请求、harness 配置回滚与日志出口。 |
| 课程新版是否让所有图表都成为 SGLang 1.0 | Release / capture 区分新 L4 与旧 Mac / GB10 / vLLM。 | 逐图版本、相同 GPU 占用 / 时钟、DP / TP 分母；skip 不能当完成。 |
| grader 通过是否等于生产安全 | 教学 Firewall 无持久授权 / OS sandbox；检索 judgments 不覆盖生成正确性。 | 未见输入、持久重放、真实调用者身份与独立理解评估。 |
| 简短风格是否已证明无正确性损失 | i-have-adhd 历史均分上升，仍有 blockers，partial-success 有退步。 | 修正 case / 工具不匹配，独立 judge、更多重复与目标用户试读。 |

Magnitude 引擎 Apache-2.0，另两项 MIT；模型、数据、平台账号、第三方服务与媒体分别核授权。

## 验证范围与接续

- 三份指南各有定位、用法、原理、价值、风险边界、补充建议、参考资料七节；首页更新三个既有分类、最新日报与按实际目录重算的总数，TODO 保留同名键及接续。
- 下一轮：Chrome DevTools MCP 的版本 / 权限刷新；Magnitude 正式 / 主线修复、gateway / 网络 key、固定模型评测；课程 scope / grader、SGLang 混合版本和失败 / skip；i-have-adhd 宿主差异、持久配置清理与独立质量评测。
- 本轮是公开资料与指定源码静态核查；未运行上游、读用户凭据、授权登录、连接浏览器 / 业务账号、扫描目标、训练 / 推理、发送消息、部署或下载独立制品 / 权重 / 数据 / 媒体。
- 检查通过：21 个项目章节、日报七节 / 四平台、三个分类、1,096 个实际项目目录、428 个本地链接；77 个正文来源 / 访问入口全部 HTTP 200，Instagram popular 跳转已披露。六文件 Markdown lint 和空白检查通过，提交范围限定本轮六文件；推送后另核远端 SHA。
