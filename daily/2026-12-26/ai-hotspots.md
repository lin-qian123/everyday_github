<!-- markdownlint-disable MD013 -->

# AI 热点日报｜2026-12-26

- 采样：2026-12-26，Asia/Shanghai，07时段。官方daily的stars today是采样窗口，不是北京时间自然日精确增长；API stars / forks / open issues、视频views为累计值，跨榜不相加。
- 范围：综合与Python / TypeScript / JavaScript / Rust / Go / Java / Shell / C++ / Notebook十个官方daily页原生HTTP200。网页工具无法读Trending，改用原生HTTP；GitHub连接器核身份、提交、发行、比较和完整tree，再抽查指定资料。
- 证据：A＝官方榜单 / API / 固定文档源码；B＝平台原生可读元数据；C＝二级资料或不能独立读取正文的观察入口。静态核读不等于安装、安全审计、实测或完整观看。
- 去重：按projects目录、主上游URL及repository ID核对后新增三项；实际目录 **1,132 → 1,135**，复用三个既有分类，保留AGENTS.md原修改。

## 今日重点

- **Reverse API Engineer：综合 / Python +1,522。** 网站请求生成有类型客户端，0.19.0新增本地隔离生成和可选CLI / MCP；普通执行、真实Chrome登录态、HAR留存和主线新功能须分开看。[七节指南](../../projects/reverse-api-engineer/README.md)
- **Agent HUD：Rust +108。** 正式0.7.21今晨发布，用量面板延伸到审批、消息和手机；开源预览构建、发行版网络默认和Remote数据出口不同。[七节指南](../../projects/agent-hud-open/README.md)
- **Avoid AI Writing：JavaScript +42。** 英文写作规则、检测与保留校验；main最新修订收窄语料结论，风格分数不能当作作者身份证明。[七节指南](../../projects/avoid-ai-writing/README.md)
- X仅脚本提示，Instagram两入口429，未取得项目原帖讨论；YouTube核到两条近期RAE视频的元数据，未播放，不合成跨平台热度排名。

## GitHub：从生成能力看权限、构建与证据

| 项目 | 本轮daily | API累计 stars / forks / open issues | 固定基线 |
| --- | --- | --- | --- |
| [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | 综合 / Python **+1,522** | **11,443 / 1,063 / 14** | ID1121759870；正式0.19.0 / 9aad47a，main3a4443a领先19；使用段落按正式版核。 |
| [jazzenchen/agent-hud-open](https://github.com/jazzenchen/agent-hud-open) | Rust **+108** | **1,960 / 204 / 29** | ID1429521601；0.7.21 / ada2163，main5ad3b76仅多一次更新源提交。 |
| [conorbronsdon/avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing) | JavaScript **+42** | **7,053 / 602 / 16** | ID1174224707；3.43.0 / 4bb8904，main31c6a9a领先3；语料结论按固定main说明。 |

main递归tree分别 **462 / 2,673 / 887** 项，均未截断；RAE另核正式tree338项。清单不代表逐文件审计，open issues包含PR。三项根许可证依次MIT / Apache-2.0 / MIT；服务、账户和目标数据另有条件。

RAE正式版发布于 **12-23 03:58:36 UTC**，PyPI0.19.0要求Python>=3.11；main已重组源码，不能仅凭版本字段相同把新sandbox选项当成正式包能力。HUD0.7.21发布于 **12-25 18:01:55 UTC / 北京时间12-26 02:01:55**，手机同步要求iPhone App1.7.2+。写作检测器npm3.43.0要求Node>=18；其仅规则副本、带脚本插件和npm包有不同内容。

来源：[RAE API](https://api.github.com/repos/kalil0321/reverse-api-engineer)、[正式发行](https://github.com/kalil0321/reverse-api-engineer/releases/tag/v0.19.0)、[tag / main比较](https://github.com/kalil0321/reverse-api-engineer/compare/9aad47acc654b502f13d5b7aae16ad2d39e45bdd...3a4443a404ac90fe197e6cfadc04840a462d7c4c)、[PyPI](https://pypi.org/pypi/reverse-api-engineer/0.19.0/json)；[HUD API](https://api.github.com/repos/jazzenchen/agent-hud-open)、[0.7.21](https://github.com/jazzenchen/agent-hud-open/releases/tag/v0.7.21)、[比较](https://github.com/jazzenchen/agent-hud-open/compare/ada216359dddb160f7ad6e4fafa702e198bb78e3...5ad3b7611ddcd2dd6897ac942b01cf5c8cc9545e)；[写作项目API](https://api.github.com/repos/conorbronsdon/avoid-ai-writing)、[3.43.0](https://github.com/conorbronsdon/avoid-ai-writing/releases/tag/v3.43.0)、[比较](https://github.com/conorbronsdon/avoid-ai-writing/compare/4bb8904c437c0cdaa54c40e40f37c4860a93b674...31c6a9aab87c6dcb17a42d1769d351613b4e2751)、[npm](https://registry.npmjs.org/avoid-ai-writing-detector/3.43.0)。

| 其他榜单观察 | 本轮daily | 处理 |
| --- | --- | --- |
| [google-gemini/demolab](https://github.com/google-gemini/demolab) | 综合 **+882** | 已有指南，只记录新榜单，不重新认定模型效果 / 费用。 |
| [stablyai/orca](https://github.com/stablyai/orca) | TypeScript **+2,961** | 已有指南，未重新验收账户与执行。 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 综合 **+455** | 已有指南，本轮不沿用旧版本运行结论。 |
| [Gamer92000/echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist) | 综合 **+293** | 后续候选，待核AI关系、设备控制、账户和许可。 |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | 综合 **+2,386** | 后续候选，先核官方关联、后端、权限和上游身份。 |
| [ccch1mneyyy/dsh-TUI](https://github.com/ccch1mneyyy/dsh-TUI) | 综合 **+55** | 后续候选，与dsh-Go及既有档案分别去重。 |
| [google/skills](https://github.com/google/skills) | Python **+422** | 与既有vercel-labs/skills不同，保留owner-aware键待办。 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Shell **+770** | 同名不同owner，不覆盖既有skills。 |

TwinDesk和openai/plugins本轮十榜未见，不复用旧增长。非AI项目不因上榜自动收录；候选尚未完成身份 / 功能核验。

榜单：[综合](https://github.com/trending?since=daily)、[Python](https://github.com/trending/python?since=daily)、[TypeScript](https://github.com/trending/typescript?since=daily)、[JavaScript](https://github.com/trending/javascript?since=daily)、[Rust](https://github.com/trending/rust?since=daily)、[Go](https://github.com/trending/go?since=daily)、[Java](https://github.com/trending/java?since=daily)、[Shell](https://github.com/trending/shell?since=daily)、[C++](https://github.com/trending/c++?since=daily)、[Notebook](https://github.com/trending/jupyter-notebook?since=daily)。

## X：官方关联作者入口，正文缺口保留

[HUD作者Jazzen_Chen](https://x.com/Jazzen_Chen)与[写作工具作者ConorBronsdon](https://x.com/ConorBronsdon)均由固定上游README回链。网页工具无法读通，原生HTTP200只有JavaScript不可用提示，未取得本轮原帖、日期、回复或互动量，只作为C级观察入口。

检索混入旧二级资料与泛化X帮助页，没有据此补造当日讨论。无法读到正文不意味着平台没有相关内容，也不据作者主页推断项目传播量。

## Instagram：两个项目标签入口429

[agenthud标签](https://www.instagram.com/explore/tags/agenthud/)与[reverseapiengineer标签](https://www.instagram.com/explore/tags/reverseapiengineer/)原生请求均返回 **HTTP429**；网页工具对HUD标签也未读通。它们只是检索入口，尚未取得可确认与项目有关的原帖或互动指标。

不报告帖子数、点赞、评论或传播规模，也不把同名内容自动归给项目。YouTube作者描述中的Instagram账户链接仅说明作者跨平台入口，不能补作项目Instagram热度证据。

## YouTube：RAE两条近期视频，原生元数据可核

| 视频 | 本轮原生watch元数据 | 内容与证据边界 |
| --- | --- | --- |
| [NEW Reverse API Engineer is WILD!](https://www.youtube.com/watch?v=-GhlBqzX1mg) | **AI Profit Boardroom；2026-12-24；累计27 views** | 描述回链RAE，称在自制样例商店生成Python客户端、CLI和MCP；同时推销课程，披露AI配音 / 画面及项目自身demo，不能据此认定独立完整实测。 |
| [Reverse API Engineer: Turn any site into an API #Shorts](https://www.youtube.com/watch?v=ZEy-0XVN4lY) | **Riccardo Belli Contarini；2026-12-23；累计4,462 views** | 描述介绍浏览器请求生成接口，带指南 / 模板推广，并提醒只用于允许的网站；短介绍不证明接口稳定性或权限隔离。 |

两条原生watch均HTTP200，以ytInitialData核标题、作者、日期、累计播放与描述；oEmbed均200，作者一致，第二条oEmbed显示意大利语标题变体。网页搜索中的旧标题 / 旧播放值未当成本轮快照。播放器均 **LOGIN_REQUIRED**，本轮未播放、下载媒体、完整观看或读完整评论。这里是B级元数据，不能当作日增、平台排名或项目效果验收。

核对：[第一条oEmbed](https://www.youtube.com/oembed?url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3D-GhlBqzX1mg&format=json)、[第二条oEmbed](https://www.youtube.com/oembed?url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DZEy-0XVN4lY&format=json)。

## 工程讨论与争议

以下是固定上游资料支持的选型问题；本轮没有可独立核读的X / Instagram项目讨论，不声称这些问题已形成社媒共识，也不确认可利用缺陷。

- **本地隔离是否覆盖抓取和执行？** RAE0.19.0的isolated只对已有HAR做本地结构归约和生成，拒绝抓取 / 恢复 / 执行；普通Codex后端full_access，真实Chrome模式又接触原登录态。独立配置、不上传生成请求和整个流程受沙箱约束是不同承诺。[正式说明](https://github.com/kalil0321/reverse-api-engineer/blob/9aad47acc654b502f13d5b7aae16ad2d39e45bdd/README.md)、[Codex配置](https://github.com/kalil0321/reverse-api-engineer/blob/9aad47acc654b502f13d5b7aae16ad2d39e45bdd/src/reverse_api/codex_engineer.py)
- **监控面板是否只读、离线？** HUD的统计读取与host-tools消息 / 新会话不同；开源构建与发行版的网络默认不同，Remote还有iCloud、提醒文字和推送中转。模型额度读取不发消息，不代表后续继续对话没有执行或费用。[MCP](https://github.com/jazzenchen/agent-hud-open/blob/5ad3b7611ddcd2dd6897ac942b01cf5c8cc9545e/src/apps/mcp/README.md)、[网络](https://github.com/jazzenchen/agent-hud-open/blob/5ad3b7611ddcd2dd6897ac942b01cf5c8cc9545e/docs/local-network.md)、[数据](https://github.com/jazzenchen/agent-hud-open/blob/5ad3b7611ddcd2dd6897ac942b01cf5c8cc9545e/docs/data.zh-CN.md)
- **检测到写作习惯能否证明作者？** Avoid AI Writing公开的HC3 / RAID历史语料文档级合并ROC-AUC0.623、段落级0.501有特定采样与模型年代，其他切片不同；不能外推当前模型，更不能拿分数处罚个人。保留校验仍有有限句式和语义盲区，最终稿的事实、单位与条件要人工核。[语料页](https://github.com/conorbronsdon/avoid-ai-writing/blob/31c6a9aab87c6dcb17a42d1769d351613b4e2751/corpus/README.md)、[保留校验](https://github.com/conorbronsdon/avoid-ai-writing/blob/4bb8904c437c0cdaa54c40e40f37c4860a93b674/docs/preservation-validator.md)

## 后续观察与核验

- RAE：固定正式包 / provider / 模型，在自有假数据站核权限、HAR留存、来源过滤、重试、费用和输出；主线sandbox另作验收。
- HUD：先核demo与构建功能矩阵，再分开验回调、MCP、局域网、Remote、撤销和消息回执。
- 写作工具：按语言 / 文体做盲评，记录可读性、事实保留与误报；核规则副本和实际是否执行检测器。
- 后续优先echo-dot-assist / dsh-Go / dsh-TUI身份、AI关联和许可；保留TwinDesk、同名owner键、TokenEconomizer及历史运行验收线索。
- 本轮限公开资料、固定源码抽样与平台元数据；未安装运行上游、启用其技能、派发子Agent、调用模型、读凭据、改宿主配置、接业务账户、发消息、建部署 / 调度，或下载独立制品 / 模型 / 数据 / 媒体。
- 同步三份七节指南、首页三个既有分类 / 日期 / 实际目录数和TODO；检查范围限本轮六文件与直接受影响导航、来源及提交。
- 验证通过：21个项目章节、七节 / 四平台日报、1,135目录、488个本地链接、3段Bash语法与六文件Markdown格式；60个正文来源URL中58个HTTP200，另两个为已披露的Instagram429。未将HTTP200的X壳页当成原帖读取。
