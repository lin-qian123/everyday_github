<!-- markdownlint-disable MD013 -->

# AI 热点日报｜2026-12-25

- 采样日期：2026-12-25（Asia/Shanghai，07 时段）。GitHub `stars today` 是官方 daily 窗口快照，不等于北京时间自然日精确增长；API stars / forks / open issues、视频 views 为累计值，跨榜不相加。
- 范围：综合及 Python / TypeScript / JavaScript / Rust / Go / Java / Shell / C++ / Notebook 十个官方 daily 页均原生 HTTP200；网页工具无法读取 Trending，改用原生 HTTP。GitHub 连接器核项目身份、固定提交、发行、比较和非截断源码树，抽查相关文档与指定文件。
- 证据：A＝官方榜单 / API / 固定源码与文档；B＝平台原生可读元数据；C＝二级资料 / 不能独立读取正文的观察入口。静态核读不代表安装、运行、安全审计、性能复现或完整观看。
- 去重：核目录名、主上游 URL 和 repository ID 后新增三项，实际项目目录 **1,129 → 1,132**；复用三个既有分类，保留 AGENTS.md 既有修改。

## 今日重点

- **Gemini DemoLab：综合 / JavaScript daily +550。** 当前四项技能覆盖研究、前端、Parallax 和研究视觉；插件1.3.0，作者偏好评测、事实准确率与真实费用需分别看。[七节指南](../../projects/demolab/README.md)
- **OpenIDEA：TypeScript daily +310。** 正式0.1.63在北京时间今晨07:03发布；main与正式tag分叉，任务默认权限、MCP和账户隐私政策范围值得先核。[七节指南](../../projects/openidea/README.md)
- **Gui：接续昨日候选，本轮十榜未见。** 新预发行alpha.52与主线领先4次提交；选页面改源码、Auto批准、无沙箱命令和官方构建遥测应分别验收，不沿用昨日+43。[七节指南](../../projects/gui/README.md)
- X / Instagram 未取得可独立核读的项目原帖讨论；YouTube核到两条历史视频，不合成跨平台热度排名。

## GitHub：技能集合与 Agent 开发界面

| 项目 | 本轮 daily | API累计 stars / forks / open issues | 固定核查 |
| --- | --- | --- | --- |
| [google-gemini/demolab](https://github.com/google-gemini/demolab) | 综合 / JavaScript **+550** | **9,346 / 588 / 7** | ID1426842914；main19edd06；README、四项技能、插件1.3.0、许可与图像调用脚本。 |
| [l0ng-ai/openidea](https://github.com/l0ng-ai/openidea) | TypeScript **+310** | **17,008 / 1,688 / 585** | ID1428347546；main a8c48aa / 正式7e204e1；发行、Agent、MCP、构建和账户政策。 |
| [brijr/gui](https://github.com/brijr/gui) | 十榜未见，候选续接 | **848 / 105 / 13** | ID1403794255；main9b0ac5b / alpha.52 tag2def7f5；安全、权限、MCP、偏好 / 遥测与条款。 |

三项递归源码树分别 **37 / 13,176 / 1,085** 项，均未截断；清单不代表逐文件审计，open issues包含PR。DemoLab发行API为空，不能把插件manifest版本当成已验证的发行制品。

OpenIDEA **v0.1.63** 发布时间为 **12-24 23:03:51 UTC / 北京时间12-25 07:03:51**；其main比较正式tag **ahead47 / behind2**。Agent文档在两处提交相同，MCP文档不同。Gui **alpha.52** 发布于 **12-24 14:53:14 UTC**；main领先4提交，README / 安全文档已有变化，本文针对固定main核读，不将全部行为归给发行包。

来源：[DemoLab API](https://api.github.com/repos/google-gemini/demolab)、[固定 README](https://github.com/google-gemini/demolab/blob/19edd061dae1c4d792928177b7b8a16f0de8e7b6/README.md)、[发行API](https://api.github.com/repos/google-gemini/demolab/releases)；[OpenIDEA API](https://api.github.com/repos/l0ng-ai/openidea)、[正式发行](https://github.com/l0ng-ai/openidea/releases/tag/v0.1.63)、[tag / main比较](https://github.com/l0ng-ai/openidea/compare/7e204e15aed6c2305d36e565c8133a2b03639484...a8c48aad37fffc69346c4dd82736a727270830ef)；[Gui API](https://api.github.com/repos/brijr/gui)、[预发行](https://github.com/brijr/gui/releases/tag/v0.1.0-alpha.52)、[比较](https://github.com/brijr/gui/compare/2def7f52cc21380b0d029e2ea3ddd43393f74ea5...9b0ac5be76e2e8b0a99bb921fcc90f3d738e92c5)。

| 其他榜单观察 | 本轮 daily | 处理 |
| --- | --- | --- |
| [stablyai/orca](https://github.com/stablyai/orca) | 综合 **+3,015** | 已有指南；本轮只记榜单，不重做账号 / 执行验收。 |
| [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | 综合 **+1,654** | 已有指南，未重新验证运行权限和性能。 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | 综合 / Go **+440** | 已有指南；只记录新榜单值，不复用旧版本结论。 |
| [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | 综合 / Python **+1,391** | 后续候选，待核身份、许可、授权范围和生成客户端行为。 |
| [jazzenchen/agent-hud-open](https://github.com/jazzenchen/agent-hud-open) | Rust **+167** | 后续候选，待核账户 / session数据读取与写入权限。 |
| [conorbronsdon/avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing) | JavaScript **+106** | 后续候选，待核技能内容、许可和事实 / 语气评测。 |
| [google/skills](https://github.com/google/skills) | 综合 **+265** | 与既有vercel-labs/skills不是同一owner，保留同名键待办。 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Shell **+765** | 同名不同owner，不覆盖已有skills档案。 |

TwinDesk本轮十榜未见，保留昨日候选，不沿用+116；其文档提到AI插件，但尚未核定插件与设备权限。openai/plugins也未见，不沿用旧增长。非AI项目不因上榜自动收录，候选不等于已完成项目审计。

榜单：[综合](https://github.com/trending?since=daily)、[Python](https://github.com/trending/python?since=daily)、[TypeScript](https://github.com/trending/typescript?since=daily)、[JavaScript](https://github.com/trending/javascript?since=daily)、[Rust](https://github.com/trending/rust?since=daily)、[Go](https://github.com/trending/go?since=daily)、[Java](https://github.com/trending/java?since=daily)、[Shell](https://github.com/trending/shell?since=daily)、[C++](https://github.com/trending/c++?since=daily)、[Notebook](https://github.com/trending/jupyter-notebook?since=daily)。

## X：DemoLab 原帖入口，正文仍不可读

[DemoLab前端设计原帖入口](https://x.com/okapi_fukugyo/status/2132476096700383317)由[二级索引](https://tomelook.com/video/ai-google-gemini-frontend-design-1-github)回链。网页工具无法读取；原生HTTP200只有JavaScript不可用提示，未核原帖正文、日期、回复与互动量。当前仅作C级观察入口，不据镜像或搜索摘要推断当日传播规模。

另有[二级工程综述](https://agentgid.com/guides/google-gemini-developer-repos-18-checked/)讨论“一条安装命令”与实际图像管线 / 费用的差别，可作为问题线索；其旧三技能清单已落后于本轮四项技能，不能取代固定上游，也不能写成X用户的共识。

## Instagram：同名聚合与登录缺口

[demolab标签](https://www.instagram.com/explore/tags/demolab/)原生HTTP200转向同名popular聚合页，只取得标题与登录 / 页脚等壳层，不能确认与Gemini项目有关；[openidea标签](https://www.instagram.com/explore/tags/openidea/)原生HTTP200转向登录页。网页工具均无法读通，没有可核项目原帖或互动指标。

不把同名标签归给项目，不报告帖子数、点赞或评论。缺少可读正文是本轮覆盖缺口，不意味着平台没有相关内容。

## YouTube：OpenIDEA 历史讲解，累计量可核

| 视频 | 原生watch元数据 | 关联与边界 |
| --- | --- | --- |
| [OpenIDEA GitHub Explained: Native Rust IDE Architecture and Memory Trade-offs](https://www.youtube.com/watch?v=moLLxyFw3hw) | **Alex Hitt；2026-10-27；累计3,093 views** | 描述回链同一仓库，介绍架构与内存权衡。历史讲解不是本轮0.1.63性能测试。 |
| [l0ng-ai/openidea - The IDE you know, rebuilt in Rust…](https://www.youtube.com/watch?v=Bad-_R0t7Cc) | **Git Radar；2026-11-21；累计108 views** | 描述回链同一仓库；其中旧stars值不作为今天的GitHub指标，不能据短介绍认定实测。 |

网页工具无法读取watch，以原生HTTP200中的`ytInitialData`核标题、作者、日期、播放和描述；两个oEmbed均200，标题 / 作者一致。播放器均为`LOGIN_REQUIRED`，未播放、下载媒体或完整观看，也未读完整评论。这里是B级元数据，不是当日增长、平台排名或独立产品验收。DemoLab / Gui检索未取得可确认关联的视频样本，未用同名音乐频道补位。

核对：[架构讲解oEmbed](https://www.youtube.com/oembed?url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DmoLLxyFw3hw&format=json)、[项目介绍oEmbed](https://www.youtube.com/oembed?url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DBad-_R0t7Cc&format=json)。

## 工程讨论与争议

以下依据固定上游提出选型问题，属于A类资料支持的工程分析，不声称已取得社媒讨论共识或确认可利用缺陷。

- **偏好胜率能否代表研究可靠性？** DemoLab作者报告的研究 / 前端偏好、40主题80个有向视觉比较和5/5小子集准确率，分母与任务不同。研究指令要求引用不等于引用真实支持结论；图像脚本的重试、输出成功和费用也须另记。[评测说明](https://github.com/google-gemini/demolab/blob/19edd061dae1c4d792928177b7b8a16f0de8e7b6/README.md)、[图像调用](https://github.com/google-gemini/demolab/blob/19edd061dae1c4d792928177b7b8a16f0de8e7b6/skills/research-visuals/scripts/nb3.py)
- **IDE / worktree会收敛执行权限吗？** OpenIDEA文档中的新任务默认全部批准、独立项目信任和MCP服务是不同设置。169MB基准还有Windows硬件、热缓存、五次中位数与分析深度差异，不能从更轻界面推导同等语义能力或更安全执行。[Agent权限](https://github.com/l0ng-ai/openidea/blob/a8c48aad37fffc69346c4dd82736a727270830ef/docs/en/guide/agents.mdx)、[MCP](https://github.com/l0ng-ai/openidea/blob/a8c48aad37fffc69346c4dd82736a727270830ef/docs/en/guide/mcp.mdx)、[基准](https://github.com/l0ng-ai/openidea/blob/a8c48aad37fffc69346c4dd82736a727270830ef/README.md)
- **“本地设计”包含哪些外部流量？** Gui的默认Auto会一次性批准广泛请求，命令无沙箱；官方构建又默认开启可关闭的统计与崩溃报告，Agent provider和GitHub账户有独立数据出口。预览隔离、Undo和外部MCP allow-list不能替代全部宿主权限与数据流验收。[安全](https://github.com/brijr/gui/blob/9b0ac5be76e2e8b0a99bb921fcc90f3d738e92c5/docs/security.md)、[默认偏好](https://github.com/brijr/gui/blob/9b0ac5be76e2e8b0a99bb921fcc90f3d738e92c5/src/main/prefs.ts)、[隐私](https://usegui.com/privacy)

## 后续观察与核验

- DemoLab：固定宿主 / 模型、实际安装内容和费用，抽查引用 / 科学图事实；把偏好、准确性、失败和重试分母分别记录。
- OpenIDEA：正式与主线分开验收，核Ask设置、MCP项目 / 监听范围、拒绝 / 恢复及本地项目的同工作量性能。
- Gui：固定alpha包和Agent，核Auto / Ask、自身权限模式、遥测选择、Undo边界和跨平台源码映射。
- 后续候选优先reverse-api-engineer、agent-hud-open、avoid-ai-writing；保留TwinDesk、owner-aware同名键、TokenEconomizer及历史运行验收线索。
- 本轮只读公开资料、源码抽样和平台元数据，没有安装运行上游、启用其技能、派发子Agent、调用模型、读凭据、修改宿主配置、接业务账户、发消息、建立部署 / 调度或下载独立制品 / 模型 / 数据 / 媒体。
- 同步三份七节指南、首页三个分类 / 日期 / 实际目录数与TODO；验证范围限本轮六文件及直接受影响的导航、来源和提交。21个项目章节、七节 / 四平台日报、1,132目录、487个本地链接、3段Bash语法及70个正文来源URL可达性通过；Instagram的200仍只代表聚合 / 登录页，未当作正文读取。
