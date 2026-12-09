<!-- markdownlint-disable MD013 -->

# AI 热点日报｜2026-12-10

- 采样：2026-12-10（Asia/Shanghai）本轮约 07 时快照；stars today 是 GitHub 滚动 daily，API stars / forks / open issues、X Views 与 YouTube views 为累计量，不换算自然日增量或跨平台排名。
- 范围：综合、Python、TypeScript、JavaScript、Rust、Go、C++、C、Shell、Jupyter Notebook 十个官方 daily 页；新增一项、原位刷新两项，不声称穷尽全部新项目或首次上榜。
- 证据：A 为官方榜单、API、发行与固定源码；B 为可读原帖、有限回复、视频原生元数据 / oEmbed；C 为仅入口或内容未核实样本。源码阅读和实际运行分别报告。
- 获取：十榜原生 HTTP 均 200；Web 直开 Trending 未取得可用正文，search-layer 两条近期新闻查询为空，Web 搜索补发现后核一手资料，未用第三方榜单替代 daily。
- 去重：核目录、owner/repo 与 ID `997390194` / `1086419061` / `1054793726`；Hindsight 迁移前后同一 ID，沿用原目录。实际项目数 **1,096 → 1,097**，同步三个既有分类，保留原 AGENTS.md 修改。

## 今日重点

- **Decepticon：先区分正式发行和已改变的主线控制。** 综合 / Python +602；v2.2.2 的应用 RoE 与主线 OpenShell 策略不同，HITL / 预算默认值和基准提示条件值得核查。[新增指南](../../projects/Decepticon/README.md)
- **Hindsight：上游迁名，bank 与鉴权仍是两层。** 综合 / Python +1,563；更新到 v1.3.1 文档，核默认无认证、static-keys 租户扩展与只影响未来写入的 Memory Defense。[更新指南](../../projects/hindsight/README.md)
- **Chrome DevTools MCP：昨晚 1.16.0，接续刷新旧指南。** 本轮十榜未见，不沿用昨日增星；MCP / CLI profile 与文件权限、rpc-timeout、取消和数据出口分别说明。[更新指南](../../projects/chrome-devtools-mcp/README.md)

## GitHub：两项榜单信号，一项发行跟踪

| 项目 | 本轮官方 daily | API 累计 stars / forks / open issues | 版本与阅读范围 |
| --- | --- | --- | --- |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | 综合 / Python **+602** | 9,886 / 1,881 / 25 | 正式 v2.2.2 / tag d839e0a，主线 f5321cc；3,791 项 tree，RoE、HITL、Compose、budget、benchmark 抽查。 |
| [hindsightai/hindsight](https://github.com/hindsightai/hindsight) | 综合 / Python **+1,563** | 68,318 / 8,210 / 208 | 正式 v1.3.1 / tag 931ace5，主线 9f06aa5；6,334 项 tree，tag README、tenant、扩展、Memory Defense 与 manifest。 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 未见于本轮十榜 | 62,956 / 5,303 / 0 | 正式 1.16.0 / tag 8c6159e，主线 eed66ae；502 项 tree，tag README、配置、CLI / 接入与 manifest。 |

连接器核元数据、默认分支、Release、三个 tag 解引用及非截断整树；列出 tree 不等于全仓审计。Hindsight 旧 API 返回迁移 ID，连接器解析到新 owner；12-01 [官方公告](https://hindsight.ai/blog/vectorize-is-now-hindsight-ai)也确认迁移，npm 旧 scope 暂保留。PyPI 的 hindsight-api / client 都为 1.3.1；Chrome npm latest 为 1.16.0，仅元数据核查，不代表安装包或镜像内容已验证。open issues 含 PR，同仓跨榜不累加。

| 其他观察 | daily 快照 | 本轮取舍 |
| --- | --- | --- |
| [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) | 综合 / Rust +1,585 | 昨日已刷新，本轮不重复引擎与网关审阅。 |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | 综合 / Python +344 | 已有档案，保留 UI / 模型与训练环境复核候选。 |
| [langbot-app/LangBot](https://github.com/langbot-app/LangBot) | 综合 / Python +387 | 下一轮先核历史目录 / 迁移身份，再核渠道凭据、插件和实际发送权限。 |
| [ethanplusai/sellbird](https://github.com/ethanplusai/sellbird) | 综合 / Python +241 | 已有目录及同一 ID 1179388779；核到新 v0.5.0，批准 / 发送 / MCP 变更留下一轮，不冒称已刷新。 |
| [thesysdev/openui](https://github.com/thesysdev/openui) | TypeScript +767 | 与现有 wandb/openui 不同上游；不覆盖，保留 owner-aware 键待办。 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Shell +798 | 与现有 vercel-labs/skills 不同 owner，不错误去重。 |
| [monid-ai/monid](https://github.com/monid-ai/monid) | TypeScript +437 | 候选；需先核工具代理的数据、费用和授权边界。 |

Helm、Rancher、Prettier 等通用设施不因上榜就强行认定为 AI 新项目；增星不证明质量、成熟度或社媒因果传播。

来源：[综合](https://github.com/trending?since=daily)、[Python](https://github.com/trending/python?since=daily)、[TypeScript](https://github.com/trending/typescript?since=daily)、[JavaScript](https://github.com/trending/javascript?since=daily)、[Rust](https://github.com/trending/rust?since=daily)、[Go](https://github.com/trending/go?since=daily)、[C++](https://github.com/trending/c++?since=daily)、[C](https://github.com/trending/c?since=daily)、[Shell](https://github.com/trending/shell?since=daily)、[Notebook](https://github.com/trending/jupyter-notebook?since=daily)。

## X：近期 CLI 讨论与记忆选型意见，热度分开记录

身份链：[Chrome 官网](https://developer.chrome.com/docs/devtools/agents)回链 ChromiumDev；[Hindsight 迁移公告](https://hindsight.ai/blog/vectorize-is-now-hindsight-ai)回链 hindsightdotai。Web 直开失败后，原生 HTTP 可读有限时间线和下列原帖，未登录。

| 原帖 | 页面日期 / 本轮累计 Views | 可核内容与边界 |
| --- | --- | --- |
| [Chrome：MCP 调试后生成 CLI 脚本](https://x.com/ChromiumDev/status/2130742040979755284) | 2026-12-09；**2,981** | 建议先用 Agent 调试，再把流程写为 Bash / CLI，在 terminal / CI 重跑。帖称两秒、零 token，指该复用脚本示例，不是探索、编写、模型调用和 CI 全成本为零。 |
| [Hindsight 改名公告](https://x.com/hindsightdotai/status/2127795630235885647) | 2026-12-01；**3,819** | 官方历史公告，不当作今天新发布；LongMemEval / 星数为发帖时作者陈述。 |
| [Mind Flow Log 的记忆项目比较](https://x.com/MindFlowLog/status/2130738029757415531) | 2026-12-09；**675** | 用户称用三个模型评价项目并均把 Hindsight 排首；未展示可复现检索金标、统一配置或运行成本，属于选型意见。 |

第三条下面可读一位用户表示得到类似结论，同时承认自己的评价有缺陷；这是有限个人经验，不是独立系统评测。官方 [引用该帖](https://x.com/hindsightdotai/status/2130791671390478576)本轮 44 累计 Views，也不增加一份独立证据。原帖涉及其他产品功能变化的断言本轮未核源码，未据此作事实结论。未取得 Decepticon 的可独立确认项目原帖及热度，不从同名内容补数。

## Instagram：入口可达，项目级证据仍缺失

[agentmemory 标签](https://www.instagram.com/explore/tags/agentmemory/)原生 HTTP 200 后跳 popular 页，只见标题 / 登录 / 页脚；[chromedevtools 标签](https://www.instagram.com/explore/tags/chromedevtools/)跳登录页。Web 访问和检索未补到能核身份、日期与内容的三项目原帖、评论或互动量。

记为 C 级覆盖缺口；宽泛标签、同名账号和 HTTP 成功均不建立项目传播关联，也不能推断平台没有相关讨论。

## YouTube：官方历史教程可核元数据，未观看

[How to set up Chrome DevTools for agents](https://www.youtube.com/watch?v=hokTkVqKujY)，Chrome for Developers，原生 watch 页 ytInitialData 给出 **2026-04-23、11,850 累计 views**，标题 / 频道由 [oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=hokTkVqKujY&format=json)交叉核对；频道与 [Chrome 官方入口](https://developer.chrome.com/docs/devtools/agents)的 YouTube 回链对应。搜索缓存只有 10,270，本轮采用 watch 原生值，不把差值当日增长。

描述涵盖环境、安装范围、配置和首次测试；它早于 1.16.0，不能验证新版本的 CLI 超时与权限默认值。播放器返回 LOGIN_REQUIRED / bot 登录验证，本轮未下载媒体、完整观看、听评或采集全部评论。未取得三项目同日新视频样本。

## 讨论与争议：判断应匹配证据条件

除上述有限 X 意见外，下列是源码 / 工程层待验问题，不声称存在大规模争论。

| 问题 | 已核证据 | 仍需验证 |
| --- | --- | --- |
| 自主红队是否默认每步批准 | Decepticon 主线 HITL opt-in，bash timeout allow；RoE 正式 / 主线不同。 | 固定版本的越界、升级迁移、策略物化、停止与残留服务。 |
| 98.08% 是否代表未知目标成功率 | 上游 cycle-4、102/104、带 vulnerability tags，链接 winning traces。 | 全部尝试、相同提示 / 模型 / 重试预算、失败、时间和账单。 |
| 记忆 bank 是否已实现用户权限隔离 | 默认 tenant 不鉴权；static-keys 扩展另配 schema。 | API / MCP 坏 key、跨用户拒绝、worker 配置和备份恢复。 |
| Memory Defense 是否清除了旧敏感记录 | opt-in 正则，只影响未来 retain。 | 历史清除 / 再摄取、漏检、误判及其他内容与日志出口。 |
| CLI 是否零 token 且取消即停止 | 确定性脚本可不调用模型，已有工具取消后可能继续。 | 探索 / 编写总成本、页面实际状态、重试幂等、idle 后配置。 |

Decepticon 与 Chrome 项目 Apache-2.0、Hindsight MIT；模型、镜像内容、平台账号和第三方工具分别核许可与条款。

## 验证范围与接续

- 三份指南均覆盖定位、用法、原理、价值、风险边界、补充建议、参考资料；首页同步三个既有分类、最新日报与实际目录计数，TODO 更新接续。
- 下一轮：先核 LangBot 历史身份 / 渠道权限，刷新 Sellbird v0.5.0 的 MCP、批准与发送边界；保留两个同名键候选。三项目的实际安装、权限、恢复、成本及完整视听仍未验收。
- 本轮是公开资料和指定源码静态核查；未运行上游、读取用户凭据、登录授权、接浏览器 / 业务账号、扫描目标、模型推理 / 训练、发送消息、部署或下载独立制品 / 数据 / 权重 / 媒体。
- 检查通过：21 个项目章节、日报七节 / 四平台、三个既有分类、1,097 个实际项目目录、432 个本地链接；58 个正文来源 / 入口全部 HTTP 200，Instagram 跳转已披露。六文件 Markdown lint 与空白检查通过；精确暂存本轮六文件，推送后另核远端 SHA。
