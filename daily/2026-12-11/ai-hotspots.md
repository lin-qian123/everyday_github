<!-- markdownlint-disable MD013 -->

# AI 热点日报｜2026-12-11

- 采样：2026-12-11（Asia/Shanghai）本轮约 07 时快照。`stars today` 是官方滚动 daily；API stars / forks / open issues、X Views 和 YouTube views 都是累计量，不换算自然日增量，也不跨榜累加。
- 范围：综合、Python、TypeScript、JavaScript、Rust、Go、C++、C、Shell、Jupyter Notebook 十个官方 daily 页。本轮新增一份、原位刷新一份指南，不声称穷尽新项目或首次上榜。
- 证据：A 为官方榜单、API、发行、固定源码与 CVE 原始记录；B 为可读原帖和视频原生元数据 / oEmbed；C 为仅入口或未读到内容的样本。指定文件静态核查与安装运行分开。
- 获取：十榜原生 HTTP 均 200；Web 直开 Trending 失败，search-layer 两条近期查询为空，以 Web 搜索补发现，再核一手资料。
- 去重：核目录、owner/repo 与仓库 ID `575321313` / `1179388779`。旧 QChatGPT API 指向 LangBot 同一 ID，本地无对应旧档案；Sellbird 原位更新。实际目录 **1,097 → 1,098**，复用两个既有分类，保留 AGENTS.md 原修改。

## 今日重点

- **LangBot：今日综合榜首，把配置助手与执行权限一起看。** 综合 / Python +845；正式 v4.12.1 的工作流 Beta、插件自动确认、Box 宿主权限、旧 MCP 路径迁移和数据库恢复是本轮重点。[新增指南](../../projects/LangBot/README.md)
- **Sellbird：接续 0.5，MCP key 和已登录侧栏权限不同。** 本轮十榜未见，按昨日待办刷新；agent key 禁止批准，pane 可点 Approve，主线还有未发行 SMTP 收件失败修复。[更新指南](../../projects/sellbird/README.md)

## GitHub：一项榜单建档，一项版本接续

| 项目 | 本轮官方 daily | API 累计 stars / forks / open issues | 版本与核读范围 |
| --- | --- | --- | --- |
| [langbot-app/LangBot](https://github.com/langbot-app/LangBot) | 综合 / Python **+845**，综合页首项 | **21,681 / 2,034 / 67** | 正式 v4.12.1 / tag 4ba0a77；主线 659cd08 领先 48 commits。主线 tree 8170 项非截断，正式 tag 抽读依赖、Compose、权限、stdio loader、迁移，助手文档另读主线。 |
| [ethanplusai/sellbird](https://github.com/ethanplusai/sellbird) | 未见于本轮十榜 | **10,310 / 2,062 / 152** | 正式 v0.5.0 / tag 8c743f1；主线 6b118c6 领先 6 commits，tree 345 项非截断。核 tag pane 文档和主线身份策略、发送、Social、MCP 与变更日志。 |

连接器核元数据、默认 commit、发行、两个 tag 解引用、compare 与 tree；列出全树不是全仓审计。LangBot 旧 [QChatGPT API](https://api.github.com/repos/RockChinQ/QChatGPT)重定向到同一 ID。Sellbird GitHub 正式发布时间是 UTC 11-25，CHANGELOG 写 11-24；主线虽仍标 0.5.0，Unreleased 的 IMAP 错误 hold 不应归入正式 tag。open issues 含 PR。

| 其他观察 | daily 快照 | 本轮取舍 |
| --- | --- | --- |
| [hindsightai/hindsight](https://github.com/hindsightai/hindsight) | 综合 / Python +2,236 | 昨日已刷新，本轮不重复记忆层静态审阅。 |
| [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) | 综合 / Rust +1,750 | 12-09 已刷新，继续观察引擎版本与固定硬件基准。 |
| [stablyai/orca](https://github.com/stablyai/orca) | TypeScript +3,294 | 已有目录；多设备、订阅账户和运行时权限留作下一轮刷新候选。 |
| [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) | 综合 / TypeScript +1,094 | 已有目录；模型 / 插件来源、下载、设备兼容和许可需按新版本接续。 |
| [forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills) | 综合 / Python +4 | 未建档候选；后续核 Salesforce 环境、技能安装与真实业务写入，不凭官方 owner 推断已安全验收。 |
| [majidmanzarpour/threejs-game-skills](https://github.com/majidmanzarpour/threejs-game-skills) | Python +77 | 未建档候选；后续区分脚本、资产生成费用、素材许可和成品 QA。 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Shell +798 | 同名不同 owner，现有 projects/skills 对应 vercel-labs/skills，不覆盖。 |

thesysdev/openui 本轮未见于这十榜，不沿用昨日 +767；它与现有 wandb/openui 的同名键待办保留。GPUI、Rancher 等通用设施不因上榜就自动变成 AI 新项目。星数不是代码质量、商业效果或跨平台传播因果证据。

来源：[综合](https://github.com/trending?since=daily)、[Python](https://github.com/trending/python?since=daily)、[TypeScript](https://github.com/trending/typescript?since=daily)、[JavaScript](https://github.com/trending/javascript?since=daily)、[Rust](https://github.com/trending/rust?since=daily)、[Go](https://github.com/trending/go?since=daily)、[C++](https://github.com/trending/c++?since=daily)、[C](https://github.com/trending/c?since=daily)、[Shell](https://github.com/trending/shell?since=daily)、[Notebook](https://github.com/trending/jupyter-notebook?since=daily)。

## X：维护者近期帖子与历史发行帖，热度分别核实

身份链：[RockChinQ GitHub 个人页](https://github.com/RockChinQ)回链 RockChinCN，后者简介也回链该 GitHub；Sellbird 的[固定 README](https://github.com/ethanplusai/sellbird/blob/6b118c61ce5a855268708a26264b0288fe2ee258/README.md)和[官网](https://sellbird.ai/)回链 sellbirdagent。原生 HTTP 可读下列原帖，Web 直开失败，未登录。

| 原帖 | 页面日期 / 本轮累计 Views | 可核内容与边界 |
| --- | --- | --- |
| [LangBot 维护者：综合榜首](https://x.com/RockChinCN/status/2131064232997527831) | Last edited 2026-12-10；**151** | 感谢用户并说明当日 GitHub 热榜首位；本轮官方综合页也排首，但不是累计 stars 全球第一。原帖已编辑，未核完整编辑历史。 |
| [LangBot：4.12 工作流与宣言](https://x.com/RockChinCN/status/2130711418303553738) | 2026-12-09；**62** | 维护者介绍工作流和自动搭建愿景；是产品陈述，不是成功率或免确认执行基准。 |
| [Sellbird 0.5 发布帖](https://x.com/sellbirdagent/status/2125517624281079823) | 2026-11-25；**6,367** | 历史正式发布宣传，未当作今天新发；帖中“所有 Agent / 电话”等能力须对照自托管与托管产品区别。 |
| [Sellbird：历史榜单致谢](https://x.com/sellbirdagent/status/2129270572840259699) | 2026-12-05；**98** | 当时的 #2 自报，不当作今天排名；本轮十榜未见 Sellbird。 |

只读到有限时间线、原帖和 Sellbird 自己补发的仓库链接；未取得足够独立用户回复来判断争论规模。开发者自述和官方转述不算独立效果验证；Views 不代表用户、客户或销售转化人数。

## Instagram：找到项目关联入口，原帖内容与热度仍不可核

[Sellbird 创作者页](https://sellbird.ai/creators/)明确链接 [DfuZf5eKAby](https://www.instagram.com/reel/DfuZf5eKAby/)（页面标 @kayvon.ai）和 [DfwP4mWv3yZ](https://www.instagram.com/reel/DfwP4mWv3yZ/)（页面标 @princegupta.ai）。这比同名标签更能建立项目观察入口，但只是厂商选编与归属说明；两条 Reel 原生 HTTP 200 仅有登录 / 页脚，未独立读到作者、日期、正文、评论或互动量，均记 C 级。

[langbot 标签](https://www.instagram.com/explore/tags/langbot/)和 [sellbird 标签](https://www.instagram.com/explore/tags/sellbird/)本轮均跳登录、HTTP 429；Web 未补足可核原帖。未据此推断平台没有讨论，也未采用创作者页“无人要求他们宣传”的说法判断赞助关系。

## YouTube：第三方历史教程的元数据可核，未观看

[This AI Agent Finds Customers for Your Business using Claude Code (2026)](https://www.youtube.com/watch?v=D80TMbh81_8)，Vivek Shetye。视频从 Sellbird 创作者页发现；原生 watch 页 ytInitialData 为 **2026-11-10、3,110 累计 views**，[oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=D80TMbh81_8&format=json)核标题与频道一致。未用第三方缓存的旧播放数。

描述称用虚构产品寻找多伦多牙科公司，发现 96 家、读 26 个网站并生成草稿；这些是作者报告，不是本轮复测、真实成交或完整成本证明。视频早于 0.5 发布，不能验证新的 pane / MCP 权限。播放器返回 LOGIN_REQUIRED / bot 登录验证；本轮未下载媒体、完整观看、听评或采集全部评论。搜索中另有名为 LangBot 的 Streamlit 教程，缺同一上游关联，未混入项目证据。

## 讨论与争议：权限路径和证据版本应对齐

下列是基于公开实现的工程待验问题；本轮没有足够独立社媒回复证明存在广泛争论。

| 问题 | 本轮已核 | 尚需验证 |
| --- | --- | --- |
| LangBot 安装是否总会等一次手动授权 | 成员的部分界面 / 迁移路径可自动确认，API Key 不能新增授权；兼容插件有旧能力集合。 | 实际安装 grants、撤权、成员离开后的授权和 Agent 工具选择。 |
| sandbox 是否收窄所有宿主权限 | Box 后端不同，Host 不隔离；Compose all 挂 Docker socket，控制 token 可空。 | 固定镜像、控制面认证、网络出口、挂载和跨工作区拒绝。 |
| 历史 stdio 问题是否等于现版全安全 | [CVE 原始记录](https://cveawg.mitre.org/api/cve/CVE-2026-144586)列至 4.11.9；4.12.1 固定 loader 拒绝旧 box.host_path。 | 真实部署迁移、独立回归和其他路径；未运行漏洞复现。 |
| Sellbird 的 Agent 能否批准邮件 | agent token 路由禁止，已登录 pane 可以点击批准；扩大权限动作另核 user 身份。 | 同一操作在 agent / pane / user 和外部工具下的完整行为。 |
| “0.5.0”是否已包含收件失败 hold | main 领先 tag 6 commits，Unreleased 单列 SMTP / IMAP 修复。 | 选定 checkout 的收件失败、退订、暂停、重试与恢复对账。 |
| 社媒批准是否拦住外部直接发布 | 开源 Social 只存审批台账，不控制 Agent 另有的社媒连接器。 | 连接器权限和人工发布流程；本轮未接账号或发布。 |

## 验证范围与接续

- 两份指南各含定位、用法、原理、价值、风险边界、补充建议、参考资料；首页同步两个既有分类、最新日报和实际项目数，TODO 接续。
- 重点接续 LangBot 固定版本的真实渠道 / 插件授权 / Box / 迁移恢复，以及 Sellbird 三身份 / SMTP hold / 外部服务对账；orca 与 locally-uncensored 留作下一轮版本刷新候选，保留两个同名键待办。
- 本轮为公开资料与指定源码静态核查，没有运行上游、读用户凭据、登录授权、连业务平台、发送消息、调用模型、迁移数据库或下载独立制品 / 数据 / 权重 / 媒体；真实运行和视听均未验收。
- 检查通过：14 个项目章节、日报七节 / 四平台、两个既有分类、1,098 个实际目录和 432 个本地链接；68 个正文来源 / 入口为 66 个 HTTP 200、两个已披露 Instagram 标签 429。五文件 Markdown lint、空白与两份 bash 示例语法检查通过；仅提交本轮五文件，推送后另核 HEAD 与远端 SHA。
