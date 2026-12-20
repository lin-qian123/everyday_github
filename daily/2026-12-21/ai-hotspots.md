<!-- markdownlint-disable MD013 -->

# AI 热点日报｜2026-12-21

- 采样：2026-12-21（Asia/Shanghai），07:05起。GitHub `stars today` 为官方daily窗口的显示值，不宣称精确滚动24小时或北京时间自然日增量；API stars / forks / open issues和视频views均为累计快照，不跨榜累加。
- 范围：综合、Python、TypeScript、JavaScript、Go、Rust、C++、Java、Jupyter Notebook、Shell十个官方daily页，另补HTML，共11页原生HTTP200；网页工具无法读取Trending后改用原生HTTP。项目内容取认证连接器、固定源码、模型卡和发行，非全网热度排名或首次上榜证明。
- 证据：A为官方榜单 / API / 固定源码 / 发行，B为平台原生可读元数据，C为搜索或镜像线索 / 无法读取原帖的入口。静态核查不等于安装运行、独立基准或完整安全审计。
- 去重：三项按目录、主上游和repository ID核对后新建七节指南，实际目录 **1,117 → 1,120**；复用模型基础设施与办公应用两类，保留AGENTS.md原有修改。

## 今日重点

- **GNM：综合 / Python daily +1,241，综合首项。** 参数化头部与单目视频拟合生态；源码包3.0.0和checkpoint v4分开，二维关键点误差与三维 / 最终角色质量分开验收。[指南](../../projects/GNM/README.md)
- **Mimik：TypeScript daily +99。** 将网页 / 桌面操作变成可编辑步骤；基础本地录制、可选AI外发、Smart blur局限及扩展 / 桌面独立版本须分别核。[指南](../../projects/mimik/README.md)
- **Dossier：TypeScript daily +48。** 自托管履历、定制简历和申请台账；无模型也能手工跟踪，Job agent草稿、MCP写权限和Gmail真实发送各有边界。[指南](../../projects/dossier/README.md)
- 社媒可核内容有限：YouTube有10-19历史Mimik视频的原生标题 / 作者 / 日期 / 累计views；X只有GNM发布帖镜像线索，Instagram只有登录 / 聚合页，不能据此给出今日跨平台热度排序。

## GitHub：头部模型、操作文档与求职流程

| 项目 | 本轮daily | API累计stars / forks / open issues | 固定核查范围 |
| --- | --- | --- | --- |
| [google/GNM](https://github.com/google/GNM) | 综合 / Python **+1,241** | **4,136 / 382 / 64** | ID1189671154，main90ba15b；README、pyproject、Shape / Prediction指南、两模型卡与远程加载入口。 |
| [westpoint-io/mimik](https://github.com/westpoint-io/mimik) | TypeScript **+99** | **2,792 / 291 / 12** | ID1187304686，devaafb84e；扩展1.8.0 tag3d90743、桌面1.4.0 tagcf3bd11、compare、权限 / 上下文 / bundle与隐私。 |
| [AienTech/dossier](https://github.com/AienTech/dossier) | TypeScript **+48** | **6,224 / 1,231 / 24** | ID1403649056，v1.16.0与main同4810ce9；README、生产Compose、隐私 / 安全、fact guard、MCP和发送实现。 |

连接器核三项元数据、默认提交、最近发行和非截断递归tree，分别447 / 1,233 / 1,578项；tree清单不是逐文件审计，open issues含PR。Mimik两正式tag相对dev的compare均分叉（dev ahead3 / behind50及ahead3 / behind46），不能按默认分支包版本1.6.0否定已发布1.8.0，也不能把dev新提交自动归入发行。GNM当前GitHub发行均为媒体 / avatar预发行，不是感知包稳定tag。

来源：[GNM API](https://api.github.com/repos/google/GNM)、[固定README](https://github.com/google/GNM/blob/90ba15b0d4ab97c32414a363463f66e8e9215b18/README.md)；[Mimik API](https://api.github.com/repos/westpoint-io/mimik)、[扩展发行](https://github.com/westpoint-io/mimik/releases/tag/v1.8.0)、[桌面发行](https://github.com/westpoint-io/mimik/releases/tag/desktop-v1.4.0)、[扩展tag / dev比较](https://github.com/westpoint-io/mimik/compare/3d907433a06184d0e4c00b1650e643672299390d...aafb84eb6595991cc4e9a97eaefef9bd0acc3a9c)；[Dossier API](https://api.github.com/repos/AienTech/dossier)、[1.16.0发行](https://github.com/AienTech/dossier/releases/tag/v1.16.0)。

| 其他观察 | 本轮daily | 取舍 |
| --- | --- | --- |
| [HiveForensics-AI/knolo-core](https://github.com/HiveForensics-AI/knolo-core) | 综合 / JavaScript **+326** | 新候选，后续核知识打包、MCP挂载、数据与许可边界；本轮不作功能审计。 |
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | 综合 / TypeScript **+1,368** | 已有指南，只更新榜单观察，未重做视频或人工视听验收。 |
| [google-research/harness2](https://github.com/google-research/harness2) | 综合 / Python **+357** | 已建档，本轮未重跑基准。 |
| [antirez/ds4](https://github.com/antirez/ds4) | 综合 **+202** | 已有指南，本轮未测试新设备、模型权重或吞吐。 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Shell **+937** | 与现有vercel-labs/skills不同上游，继续保留owner-aware键待办，不覆盖。 |
| [unitycatalog/unitycatalog](https://github.com/unitycatalog/unitycatalog) | Java **+103** | 新候选，先核元数据 / AI能力与实际访问控制，再决定建档。 |
| [Ryze-AI-Adgent/open-seo-mcp-claude-skills](https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills) | Shell **+279** | 新候选，先核连接器、账户权限与收费；未启用技能。 |

openai/plugins本轮11榜未见，不复用昨日增长；同名cursor/plugins待办继续保留。其余项目不因出现排名就自动作为已核AI项目收录。

榜单：[综合](https://github.com/trending?since=daily)、[Python](https://github.com/trending/python?since=daily)、[TypeScript](https://github.com/trending/typescript?since=daily)、[JavaScript](https://github.com/trending/javascript?since=daily)、[Go](https://github.com/trending/go?since=daily)、[Rust](https://github.com/trending/rust?since=daily)、[C++](https://github.com/trending/c++?since=daily)、[Java](https://github.com/trending/java?since=daily)、[Notebook](https://github.com/trending/jupyter-notebook?since=daily)、[Shell](https://github.com/trending/shell?since=daily)、[HTML](https://github.com/trending/html?since=daily)。

## X：GNM发布帖仅核到镜像，讨论线索不升级为原帖证据

搜索发现署名Erroll Wood的[12-18发布帖镜像](https://xitter.gq/errollw/status/2133846756534505976)，其链接指向GNM官网；有限回复显示用户询问与ARKit的区别、远距离 / 非正脸跟踪、贴图与下游角色流程。[对应X原帖](https://x.com/errollw/status/2133846756534505976)网页工具不可读，原生HTTP200仅返回JavaScript不可用提示。

该镜像属C级线索，未独立核账号归属、原帖媒体、完整回复或互动量；不采用镜像播放 / 点赞 / 转帖数，不将个别回复视为社群共识。官网与模型卡只支持已公开组件和用途边界，不证明评论者工作流已复现。

[GNM实时搜索](https://x.com/search?q=%22GNM%22%20%22Google%22&src=typed_query&f=live)与[Mimik实时搜索](https://x.com/search?q=%22mimik%22%20%22westpoint%22&src=typed_query&f=live)也只有JavaScript提示；未据检索缺口推断平台没有讨论。

## Instagram：同名聚合与作者账号均不能证明项目走红

[gnm标签](https://www.instagram.com/explore/tags/gnm/)重定向popular聚合，出现宽泛累计reels计数，但无法归属Google模型，未采用其数量。[mimik标签](https://www.instagram.com/explore/tags/mimik/)转到登录页。

下述YouTube描述回链的[Sascha Brockel账号](https://www.instagram.com/saschabrockel/)本轮也未读到可核项目原帖。因此没有项目级发布时间、互动量或评论样本，以上均C级入口；不将同名标签或作者跨平台账号当作Instagram传播证据。

## YouTube：一条历史Mimik教程，原生元数据可读

| 视频 | 本轮原生watch元数据 | 关联与限制 |
| --- | --- | --- |
| [Mimik: Schritt-für-Schritt-Anleitungen in Sekunden erstellen – kostenlos, lokal & ohne Account](https://www.youtube.com/watch?v=_gCPHg29BL4) | **Sascha Brockel，2026-10-19，累计965 views**。 | 描述回链同一westpoint-io/mimik仓库及官网，是第三方历史教程；描述有通用affiliate links披露，不推断与项目方的具体合作。 |

元数据来自watch页的 `ytInitialData`，播放器为 **LOGIN_REQUIRED / Sign in to confirm you’re not a bot**；[oEmbed接口](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=_gCPHg29BL4&format=json)本轮两次请求均 **401 Unauthorized**，没有声称双接口交叉核验。B级仅覆盖原生标题、作者、日期、描述和累计播放，未完整观看、听音、核字幕或评论。

描述中的“100%本地”需结合当前隐私政策的favicon与可选AI出口理解；历史教程的浏览器范围也不能代替今天的桌面发行支持表。未找到经原生读取确认的当日GNM / Dossier视频样本，不拿其他简历产品视频补充其热度。

## 讨论与争议：漂亮输出、本地处理和自动申请分别证明什么

| 问题 | 本轮已核材料 | 判断边界 / 验收重点 |
| --- | --- | --- |
| GNM是否已证明真实视频的三维精度 | GLR / GMR模型卡报告工作室数据上的MPPE 2D，前者frame-level、后者sequence-level；展示页注明图片 / 视频为生成素材。 | 不把二维像素误差换写成毫米精度；用授权实拍素材测遮挡、坐标系、时序和最终角色。 |
| Mimik本地录制是否等于零外发 | 隐私政策披露默认favicon发送域名，可选AI发DOM / URL / 文本，转写发音频、配音发步骤。 | 基础录制、AI服务和分享导出分别核流量；无截图上传也可能含字段值 / 路径。 |
| Smart blur是否自动保证分享安全 | 主动进入模式、顶层DOM覆盖，不能追溯遮挡旧截图；bundle默认裁query / fragment及剔除部分输入。 | iframe、动态页面、截图像素、路径及不同导出格式分别检查。 |
| Dossier是否自动完成申请 | Job agent只准备草稿，MCP有读写草稿 / 状态工具；Gmail独立接入并要求确认。 | 草稿、台账“已发送”、真实邮件收据分开；异常先查邮箱再重试。 |
| 自托管是否保证不编造 / 可完整恢复 | fact guard为规则提示；数据库、明文备份、环境秘密及导出覆盖各不同。 | 人工核经历；用测试数据恢复、撤销token、验证备份及费用，不能凭UI标签保证。 |

来源：[GLR卡](https://github.com/google/GNM/blob/90ba15b0d4ab97c32414a363463f66e8e9215b18/gnm/prediction/models/cards/glr_head_v4_0.md)、[GMR卡](https://github.com/google/GNM/blob/90ba15b0d4ab97c32414a363463f66e8e9215b18/gnm/prediction/models/cards/gmr_head_v4_0.md)、[GNM展示页](https://google.github.io/GNM/prediction/)、[Mimik隐私](https://mimik.westpoint.io/privacy/)、[bundle](https://github.com/westpoint-io/mimik/blob/3d907433a06184d0e4c00b1650e643672299390d/packages/core/src/transfer/bundle.ts)、[Dossier事实检查](https://github.com/AienTech/dossier/blob/4810ce947a132941817d8b5eedad8906f440cb2f/src/lib/ai/fact-guard.ts)、[隐私](https://github.com/AienTech/dossier/blob/4810ce947a132941817d8b5eedad8906f440cb2f/PRIVACY.md)、[发送](https://github.com/AienTech/dossier/blob/4810ce947a132941817d8b5eedad8906f440cb2f/src/lib/google/send.ts)。以上区分上游自报和工程分析，未核社媒争议规模。

## 后续跟踪与维护结果

- GNM：固定checkpoint与设备，实拍单图 / 视频、分阶段速度与三维 / 动画验收；Mimik：固定扩展 / 桌面发行，脱敏、实际请求字段、导出 / 导入和回放副作用；Dossier：测试履历、PDF、队列 / 恢复、权限撤销与真实发送收据。
- 新候选为knolo-core、Unity Catalog和Ryze SEO技能；保留owner-aware同名键、TokenEconomizer费用分母及前几日运行验收，不重复宣称已完成。
- 本轮静态读上游和平台元数据，未安装运行上游、启用其技能、派发子Agent / 模型、读取用户凭据、改Agent配置、接业务 / 社媒账户、生成 / 下载独立模型 / 数据 / 媒体 / 发行制品、发消息、创建调度或部署服务。
- 已同步三份七节指南、首页两个既有分类 / 日期 / 实际目录数及TODO；21个项目章节、日报7节 / 四平台、1,120目录、468个本地链接、示例Bash语法及六文件Markdown lint通过。60个正文来源URL中59个HTTP200，唯一例外为已注明的YouTube oEmbed 401；HTTP200不代表已读社媒原帖或可观看视频。提交范围限定本轮六文件，保留AGENTS.md原修改。
