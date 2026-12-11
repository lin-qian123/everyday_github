<!-- markdownlint-disable MD013 -->

# AI 热点日报｜2026-12-12

- 采样：2026-12-12（Asia/Shanghai）本轮约 07 时快照。官方 `stars today` 为滚动 daily；API stars / forks / open issues、X Views、YouTube views 为累计值，不当作自然日增量，不跨榜累加。
- 范围：综合、Python、TypeScript、JavaScript、Rust、Go、C++、C、Shell、Jupyter Notebook 十个官方 daily 页；本轮为两个昨日候选建档，不声称穷尽新项目或证明首次上榜。
- 证据：A 为官方榜单、API、固定源码与发行；B 为可读社媒原帖、原生视频元数据 / oEmbed；C 为只读到入口或登录页。静态核查、真实运行与完整视听分别记录。
- 获取：十榜原生 HTTP 均 200，Web 直开 Trending 失败；search-layer 两条近期查询为空，用 Web 补发现后回到上游核对。搜索为空不代表没有新热点。
- 去重：核目录、主上游与仓库 ID `1091890109` / `1268895491`，本地无对应档案。实际目录 **1,098 → 1,100**，复用“办公、商业与行业应用”和“Agent 框架与技能生态”，保留 AGENTS.md 原修改。

## 今日重点

- **sf-skills：正式库昨天发 1.75.0，开发插件另为 2.10.0。** 今日综合 / Python +213；优先看独立技能与插件差异、Codex Beta、真实 org 写入、hooks 信任、生产批准和默认 telemetry。[项目指南](../../projects/sf-skills/README.md)
- **threejs-game-skills：从演示走向可复核的玩法与画面。** Python +41；十技能、当前 run 的 QA manifest 和付费任务恢复有工程价值，但文件 / 像素检查不证明“AAA”或完整成品。[项目指南](../../projects/threejs-game-skills/README.md)

## GitHub：两项候选建档，版本与热度分开

| 项目 | 官方 daily | API 累计 stars / forks / open issues | 版本与核读范围 |
| --- | --- | --- | --- |
| [forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills) | 综合 / Python **+213** | **1,502 / 541 / 105** | 库 1.75.0；tag / main b7627a9，开发插件 2.10.0。整仓递归树失败后核根树、plugins 非截断子树 5,435 项与 skills 根层 275 项；抽读 manifest、配置、部署 / Codex hooks、telemetry 和两项技能。 |
| [majidmanzarpour/threejs-game-skills](https://github.com/majidmanzarpour/threejs-game-skills) | Python **+41** | **3,681 / 378 / 5** | main def2d5b，12-10 添加 Kurohana 演示；releases 列表为空，private package 的 0.1.0 不当作 npm 正式版。tree 152 项非截断；核安装、导演 / QA、凭据探测、证据和素材脚本。 |

连接器验证两个 ID、默认 commit、发行 / 空 releases 列表与 sf-skills tag。sf-skills Release `target_commitish` ea6e3f6 与实际 tag b7627a9 不同，tag 以解引用结果为准；发行说明“155 skills”是本次变更批次，不能直接当全部技能总数。tree 列表不是全仓审计，open issues 含 PR。[库发行](https://github.com/forcedotcom/sf-skills/releases/tag/1.75.0)、[插件 CHANGELOG](https://github.com/forcedotcom/sf-skills/blob/b7627a930f339a4f613449a5239548538b401e6d/plugins/builder/salesforce-development/CHANGELOG.md)、[游戏包固定提交](https://github.com/majidmanzarpour/threejs-game-skills/commit/def2d5b2525bde4cfc1a4f4be33049f7a09c60c9)。

| 其他观察 | 今日 daily | 本轮取舍 |
| --- | --- | --- |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | 综合 / JavaScript +469，综合页首项 | 已建档；上下文节省分母、工具隔离和多宿主兼容留作刷新候选。 |
| [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | 综合 / JavaScript +453 | 已建档；finding 的独立验证与真实扫描范围另核。 |
| [langbot-app/LangBot](https://github.com/langbot-app/LangBot) | 综合 / Python +1,555 | 昨日已建档，本轮只刷新榜单观察，不重复权限审阅。 |
| [hindsightai/hindsight](https://github.com/hindsightai/hindsight) | 综合 / Python +1,288 | 12-10 已刷新，继续跟踪。 |
| [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) | Rust +1,473 | 12-09 已刷新，继续观察固定硬件与版本。 |
| [stablyai/orca](https://github.com/stablyai/orca) | TypeScript +3,200 | 已有档案，下一轮候选仍保留；不把本轮只核榜单写成已更新实现。 |
| [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) | TypeScript +1,036 | 已建档；模型来源、更新、权限与许可待按新版本接续。 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Shell +698 | 与现有 vercel-labs/skills 同名，保留 owner-aware 键待办，不覆盖。 |

thesysdev/openui 本轮十榜未见，不沿用历史增长值；GPUI、Xcode 替代工具等不因上榜自动归为 AI 新项目。上述增长不是质量、销售转化或社媒传播因果证据。

来源：[综合](https://github.com/trending?since=daily)、[Python](https://github.com/trending/python?since=daily)、[TypeScript](https://github.com/trending/typescript?since=daily)、[JavaScript](https://github.com/trending/javascript?since=daily)、[Rust](https://github.com/trending/rust?since=daily)、[Go](https://github.com/trending/go?since=daily)、[C++](https://github.com/trending/c++?since=daily)、[C](https://github.com/trending/c?since=daily)、[Shell](https://github.com/trending/shell?since=daily)、[Notebook](https://github.com/trending/jupyter-notebook?since=daily)。

## X：作者近期更新与演示可读，有限回复不作质量基准

身份链：[固定 README](https://github.com/majidmanzarpour/threejs-game-skills/blob/def2d5b2525bde4cfc1a4f4be33049f7a09c60c9/README.md)直接链接作者 [@majidmanzarpour](https://x.com/majidmanzarpour) 与演示原帖。本轮原生 HTTP 可读，无需登录；页面日期按其显示记录，未把旧帖当今日发布。

| 原帖 | 页面日期 / 本轮累计 Views | 讨论内容与证据边界 |
| --- | --- | --- |
| [作者更新素材 API 支持](https://x.com/majidmanzarpour/status/2130516370546721279) | 2026-12-09；**48.1K**，页面取整 | 自述图像、Tripo 3D、ElevenLabs 更新；有限跟帖谈分层素材与音效原型。未验证全部供应商功能或据此归因 GitHub 增长。 |
| [Kurohana 演示](https://x.com/majidmanzarpour/status/2130851204565483679) | 2026-12-10；**31.8K**，页面取整 | 作者列出代码、模型、纹理和声音来源，补发仓库 / 可玩入口；本轮未播放视频或打开游戏。 |
| [Eliza Huang 对演示的回复](https://x.com/eliza_huang/status/2130871391729922215) | 2026-12-10；**1,172** | 称画面流畅；作者随后谈 token 使用。只是观看感受和开发者自述，回复者简介列相关工具工作背景，不作为独立游戏试玩、成本基准或厂商背书。 |

作者时间线还转述他人改编，但本轮未逐一读原帖或试玩，不计为验证成功案例。sf-skills 检索混入同名旧库与摘要聚合，未取得本轮足以单列的关联原帖；不移用其他项目的 X 热度，也不声称存在大规模争论。

## Instagram：账号与标签仍只读到登录页

本轮探测 [salesforcedevs 账号入口](https://www.instagram.com/salesforcedevs/)和 [threejs 标签](https://www.instagram.com/explore/tags/threejs/)，原生 HTTP 均 200 后跳 `accounts/login`，可读文本只有登录页。前者未独立完成当前账号身份 / 帖子核验，后者是宽泛标签；均记 C 级，不是本轮项目热度证据。

没有可核的相关原帖日期、正文、评论或互动量，不沿用历史标签计数，不从登录限制推断平台没有讨论。

## YouTube：官方与第三方历史教程，元数据可核但未观看

候选由搜索和[聚合入口](https://ximpulso.com/?repo=forcedotcom%2Fsf-skills)发现，再以原生 watch 页 `ytInitialData` 和 oEmbed 核对。Salesforce [开发者官网](https://developer.salesforce.com/)回链该 Developers 频道，官方教程描述也直接链接 forcedotcom/sf-skills。

| 视频 | 作者 / 页面日期 / 累计播放 | 本轮采用范围 |
| --- | --- | --- |
| [Configure Your Coding Agent for Salesforce Development with Salesforce Skills and Salesforce DX MCP](https://www.youtube.com/watch?v=T7R2CFr3_F0) | Salesforce Developers；2026-07-01；**34,792** | 官方历史教程，描述涵盖 skills 与 DX MCP；不能代表 12 月插件或 Codex Beta 已实测。[oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=T7R2CFr3_F0&format=json)核标题 / 频道。 |
| [What's Inside sf-skills? A Walkthrough of Salesforce's Agent Skills Library](https://www.youtube.com/watch?v=fOIIe9T-4_c) | The AI Briefing Book；2026-10-04；**68** | 明示不隶属 Salesforce，描述链接同一官方库；其中 241 项的历史计数不当作今天总数。[oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=fOIIe9T-4_c&format=json)核标题 / 频道。 |

播放器均返回 LOGIN_REQUIRED / bot 登录限制；本轮未下载媒体、完整观看、听评或读取完整评论。另一个标题含“零违规 / production ready”的候选只核到标题和部分元数据，不采为效果证据；未获得足以单列的 Three.js 同项目 YouTube 样本。播放量不是今天新增，也不能与 X Views 比作同一传播分母。

## 讨论与争议：宿主能力与验收分母决定结论

下列为已读实现引出的工程问题；除注明的历史 issue 和有限社媒回复外，不声称为广泛舆论。

| 问题 | 已核证据 | 接续验证 |
| --- | --- | --- |
| Salesforce skills-first 是否在所有客户端强制 | 固定插件资料区分 Claude 拦截与 Codex advisory；独立安装不带完整插件组件。 | 固定客户端、hooks 信任、真实数据写入与拒绝行为。 |
| 旧查询误拦是否仍未修 | [issue #379](https://github.com/forcedotcom/sf-skills/issues/379) 的 10 月用户报告及 12-05 维护者答复可读，后者称 2.10.0 已修；CHANGELOG 日期写 12-04。 | 作为历史修复线索保留，不把旧症状直接贴到现版；独立回归另做。 |
| 一次授权是否覆盖全部 org 操作 | Codex 生产批准限 org / 一次 / 十分钟，validate 与 dry-run start 不同；已写脚本内容和回调启动仍有覆盖边界。 | 真实错误目标、审批失效、destructive 与恢复；不靠修改命令绕过拒绝。 |
| 本地插件是否无数据出口 | telemetry 默认开，有本地缓冲和 session-end 上传；模型、CLI、MCP 路径不同。 | 分别对账配置、采集字段、org ID 与各网络出口。 |
| Three.js manifest 通过是否等于好游戏 | 文档明确只检查本次证据字段 / 文件等；非空画布不能证明审美或玩法。 | 真实输入、胜负 / 重开、移动端、性能、motion 与试听，加人工接受。 |
| checkpoint 是否保证没有额外费用 | 3D 脚本记录 task ID / stage，读操作有限重试；resume 可继续后续阶段，未设全链路总费用硬上限。 | 不确定 POST 的任务恢复、阶段停止、实际账单与素材权利。 |

## 验证范围与接续

- 两份指南各有定位、用法、原理、价值、风险边界、补充建议、参考资料；同步首页两个既有分类、最近日报与实际总数，TODO 接续。
- 本轮为公开资料和指定源码静态核查；未安装运行上游、读用户凭据、source 用户 profile、授权 org / 业务账号、调用模型 / 素材 API、创建游戏、部署、下载独立制品 / 权重 / 素材 / 媒体或完整观看。
- 下一轮优先考虑已有 `orca` 的多设备 / 订阅运行时、`locally-uncensored` 的模型 / 更新权限刷新；新增候选继续去重，保留 skills / openui 同名键待办。Salesforce 真 org 的权限 / 恢复、Three.js 实际玩法 / 费用 / 视听仍未验收。
- 检查通过：14 个项目章节、日报七节 / 四平台、两个既有分类、1,100 个实际目录和 438 个本地链接；62 个正文来源 / 入口均 HTTP 200，其中两项 Instagram 明确为登录页。五文件 Markdown lint、空白和两份指南 bash 示例语法检查通过；仅提交本轮五文件，推送后另核 HEAD 与远端 SHA。
