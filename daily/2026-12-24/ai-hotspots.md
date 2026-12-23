<!-- markdownlint-disable MD013 -->

# AI 热点日报｜2026-12-24

- 采样日期：2026-12-24（Asia/Shanghai）。GitHub `stars today` 为官方 daily 窗口显示值，不等于北京时间自然日精确增量；API stars / forks / open issues 和视频 views 为累计快照，不跨榜相加。
- 范围：综合、Python、TypeScript、JavaScript、Rust、Go、Java、Shell、C++、Jupyter Notebook 十个官方 daily 页均原生 HTTP200；网页工具无法读取 Trending，故回退原生 HTTP。GitHub 连接器核身份、固定提交、发行、比较与源码树，另核固定文件、npm 注册表和公开平台页面，不宣称全网排名或首次上榜。
- 证据：A＝官方榜单 / API / 固定源码文档 / 发行与注册表；B＝平台原生可读元数据；C＝二级资料 / 无法独立读取正文的观察入口。静态核读不等于安装、真机、性能复现或完整安全审计。
- 去重：目录、主上游 URL 与 repository ID 均无既有同一项目，本轮新增三项，实际目录 **1,126 → 1,129**；复用前端交互 / 模型基础设施两类，保留 AGENTS.md 既有修改。

## 今日重点

- **transitions.dev：综合 daily +495。** 配方、Agent 扫描 / 托管修复和 Refine 是不同工作流；源码 CLI0.6.0 与 npm0.3.0存在渠道漂移，Refine 默认可自动调模型，许可也分工具与动效库。[七节指南](../../projects/transitions.dev/README.md)
- **Anatomy：JavaScript daily +244。** 用交互等距插图解释机制，主线领先正式1.1版53次提交；打印、社区分享、事实正确性与几何检查要分开看。[七节指南](../../projects/anatomy/README.md)
- **MobiInfer-Android：C++ daily +87。** 正式0.5.11聚焦长上下文 / NPU优化与稳定性；本地推理、可选日志上传和 LAN API 不同，API的Apache标签没有表达商用附加条款。[七节指南](../../projects/Mobiinfer-Android/README.md)
- YouTube核到12-23的一条小规模项目介绍和10-15的一条历史讲解；X只返回JS提示，Instagram两标签初访429、复查跳登录，没有合成跨平台热度排名。

## GitHub：交互生成、动效与手机推理

| 项目 | 本轮 daily | API累计 stars / forks / open issues | 固定核查范围 |
| --- | --- | --- | --- |
| [Jakubantalik/transitions.dev](https://github.com/Jakubantalik/transitions.dev) | 综合 **+495** | **7,891 / 369 / 20** | ID1217396442；main b5a62e1；README、分组件许可、配方清单、三个包manifest / npm、Refine CLI解析与relay。 |
| [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy) | JavaScript **+244** | **32,866 / 2,821 / 76** | ID1410124849；main1482e84 / 正式be2fa9b；README、技能定义、打印与发布文档 / 脚本、许可。 |
| [IPADS-SAI/Mobiinfer-Android](https://github.com/IPADS-SAI/Mobiinfer-Android) | C++ **+87** | **989 / 112 / 26** | ID1420167679；main9613765 / 正式750fcc2；发行、商用附款、App配置 / 权限、LAN偏好、诊断上传与隐私。 |

三项非截断递归源码树分别 **814 / 195 / 8,077** 项，清单不代表逐文件审计；open issues包含PR。transitions.dev发行API为空，不等于没有npm发布。其CLI源码0.6.0，npm latest及完整版本表两次只见0.3.0；Agent0.12.0 / Refine0.3.34源码与npm版本号一致，但没有下载核包。`skills`安装器1.12.2要求Node>=22.20.0，与工具自身的Node要求分开。

Anatomy正式v1.1.0发布于10-12，主线领先53提交，打印工具属后续主线。MobiInfer v0.5.11发布于12-23 01:41:38 UTC（北京时间09:41:38），main仅领先一个README提交；发行页列普通 / debug APK、SHA256SUMS与update.json，未下载或验证制品。

来源：[Transitions API](https://api.github.com/repos/Jakubantalik/transitions.dev)、[发行API](https://api.github.com/repos/Jakubantalik/transitions.dev/releases)、[源码CLI manifest](https://github.com/Jakubantalik/transitions.dev/blob/b5a62e101c4dab56a63be5fd7839378131ebbeb7/cli/package.json)、[npm完整表](https://registry.npmjs.org/transitions-dev)、[Agent npm](https://registry.npmjs.org/transitions-agent/latest)、[Refine npm](https://registry.npmjs.org/transitions-refine/latest)、[skills npm](https://registry.npmjs.org/skills/latest)；[Anatomy API](https://api.github.com/repos/wheresryan22/anatomy)、[正式 / 主线比较](https://github.com/wheresryan22/anatomy/compare/be2fa9b47a7e4b05dec468be9ffc42e830c2101c...1482e8469b0a9e0d8cc18ea2740a01423d29ae80)；[MobiInfer API](https://api.github.com/repos/IPADS-SAI/Mobiinfer-Android)、[正式发行](https://github.com/IPADS-SAI/Mobiinfer-Android/releases/tag/v0.5.11)、[tag / main比较](https://github.com/IPADS-SAI/Mobiinfer-Android/compare/750fcc23fda34a689eb69e36a123370c0b17b5d2...96137656151f2cf0cfd5306f5bafc95077b85a3d)。

| 其他观察 | 本轮 daily | 处理 |
| --- | --- | --- |
| [NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) | 综合 / Python **+2,976** | 昨日已建档；仅记榜单，不重述昨日版本 / 运行验收。 |
| [deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) | 综合 / C++ **+494** | 已有指南；未重做RDMA / KVCache性能验证。 |
| [google/GNM](https://github.com/google/GNM) | 综合 / Python **+1,059** | 已有指南；未重新验证实拍精度。 |
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | 综合 / TypeScript **+1,287** | 已有指南；本轮未生成或验收成片。 |
| [l0ng-ai/openidea](https://github.com/l0ng-ai/openidea) | TypeScript **+326** | 后续候选，待核上游身份、许可与实际工作流。 |
| [InukaAsith/TwinDesk](https://github.com/InukaAsith/TwinDesk) | JavaScript **+116** | 后续候选，待核桌面控制、数据出口与审批。 |
| [brijr/gui](https://github.com/brijr/gui) | TypeScript **+43** | 后续候选，待核身份、依赖和交互产物。 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | Shell **+819** | 与已有vercel-labs/skills不同，继续保留owner-aware键待办，不覆盖。 |

openai/plugins本轮十榜未见，不沿用旧增长；google/skills和MengTo/Skills也不能因同名覆盖既有skills目录。候选只作榜单线索，未完成项目审计；非AI工具不因上榜自动收录。

榜单：[综合](https://github.com/trending?since=daily)、[Python](https://github.com/trending/python?since=daily)、[TypeScript](https://github.com/trending/typescript?since=daily)、[JavaScript](https://github.com/trending/javascript?since=daily)、[Rust](https://github.com/trending/rust?since=daily)、[Go](https://github.com/trending/go?since=daily)、[Java](https://github.com/trending/java?since=daily)、[Shell](https://github.com/trending/shell?since=daily)、[C++](https://github.com/trending/c++?since=daily)、[Notebook](https://github.com/trending/jupyter-notebook?since=daily)。

## X：历史原帖入口与作者账号，正文未读通

[Anatomy作者原帖](https://x.com/wheresryan22/status/2106439475551154186)由[MIT CDFG综述第153页的参考文献](https://mit-cdfg.github.io/Survey-AI-for-3D-modeling-Robotics/paper.pdf#page=153)回链，属于历史发布线索；[Transitions作者账号](https://x.com/Jakubantalik)作为后续观察入口。本轮网页工具均失败，原生请求虽200，但只有JavaScript不可用提示，无法核读帖子、回复与互动量。

不采用镜像热度、原帖日期或“在X爆火”等推断，也没有将作者账号等同于当天有项目新帖。当前只保留C级入口；可以核实的许可、自动调用与版本差异来自下方A类工程资料，不能冒充X讨论共识。

## Instagram：限流后复查转向登录

[transitionsdev标签](https://www.instagram.com/explore/tags/transitionsdev/)与[mobiinfer标签](https://www.instagram.com/explore/tags/mobiinfer/)本轮首次原生请求均HTTP429，网页工具也未读通；来源可达性复查时均转向`/accounts/login/`，返回HTTP200。登录页可达不等于标签正文可读，没有取得可独立核读的项目原帖，因此不报帖子数、点赞、评论或传播规模。

以上仅是C级观察入口；访问失败是覆盖缺口，不能推断平台没有相关内容，也不能把通用动效 / AI话题算作这两个项目的传播。

## YouTube：近期小样本介绍与历史讲解

| 视频 | 原生watch元数据 | 关联与限制 |
| --- | --- | --- |
| [GitHub - Jakubantalik/transitions.dev: UI motion agent…](https://www.youtube.com/watch?v=EixNeC6jzIY) | **GitHub Daily Trend AI Podcast，2026-12-23，累计25 views** | 描述回链同一仓库；第三方聚合频道，频道名不代表GitHub官方，不能据标题认定实测。 |
| [transitions.dev GitHub Explained: Motion Primitives for AI-Generated Interfaces](https://www.youtube.com/watch?v=c2nBMrB8c0g) | **Alex Hitt，2026-10-15，累计827 views** | 描述回链同一仓库并讲CSS tokens / reduced motion；原生页有“Content was made with AI”标记。历史讲解不能代表当前Refine / npm渠道测试。 |

网页工具无法读取watch后，以原生HTTP200中的`ytInitialData`核标题、作者、日期、播放和描述；两个oEmbed均200，标题 / 作者一致。两条播放器均`LOGIN_REQUIRED`，未播放、下载媒体或完整观看，也未读完整评论。这里只报告B级元数据与作者描述，累计播放不等于当日增量或平台排名；搜索摘要中较旧播放数未采用。

核对：[近期视频oEmbed](https://www.youtube.com/oembed?url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DEixNeC6jzIY&format=json)、[历史讲解oEmbed](https://www.youtube.com/oembed?url=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3Dc2nBMrB8c0g&format=json)。

## 工程讨论与争议

以下是根据固定上游资料提出的选型问题，不声称是社媒共识或已确认缺陷利用。

- **动效评分与执行权限如何对应？** Transitions的分数来自规则匹配，不能证明真实帧率 / 无障碍；托管fix发源码，Refine又可能自动选有较宽批准参数的CLI。固定relay没有显式loopback监听且JSON响应允许通配CORS，不能把“本地工具 / 点Accept”当作完整权限边界。[扫描器文档](https://github.com/Jakubantalik/transitions.dev/blob/b5a62e101c4dab56a63be5fd7839378131ebbeb7/agent/README.md)、[Agent解析](https://github.com/Jakubantalik/transitions.dev/blob/b5a62e101c4dab56a63be5fd7839378131ebbeb7/refine/server/agent-resolve.mjs)、[relay](https://github.com/Jakubantalik/transitions.dev/blob/b5a62e101c4dab56a63be5fd7839378131ebbeb7/refine/server/relay.mjs)
- **看起来准确与概念正确如何分验？** Anatomy的几何 / 浏览器检查不核科学事实；打印仍需验字体、分页和状态。社区分享可公开prompt / 模型与耗时tokens，发布脚本读取当前会话统计的路径需单独了解。[定义](https://github.com/wheresryan22/anatomy/blob/1482e8469b0a9e0d8cc18ea2740a01423d29ae80/SKILL.md)、[打印](https://github.com/wheresryan22/anatomy/blob/1482e8469b0a9e0d8cc18ea2740a01423d29ae80/references/print.md)、[发布脚本](https://github.com/wheresryan22/anatomy/blob/1482e8469b0a9e0d8cc18ea2740a01423d29ae80/scripts/publish.mjs)
- **手机上“能跑”与可持续工作是否一致？** MobiInfer的prefill / decode高值来自不同SoC、量化与上下文场景；商用附款、设备特例、可选日志上传也影响集成。旧隐私文档的绝对不上传描述与新同意上传流程需同步澄清，尚无本轮真机 / 隐私验收。[根README](https://github.com/IPADS-SAI/Mobiinfer-Android/blob/96137656151f2cf0cfd5306f5bafc95077b85a3d/README.md)、[许可](https://github.com/IPADS-SAI/Mobiinfer-Android/blob/96137656151f2cf0cfd5306f5bafc95077b85a3d/LICENSE)、[隐私](https://github.com/IPADS-SAI/Mobiinfer-Android/blob/96137656151f2cf0cfd5306f5bafc95077b85a3d/Android-App/PRIVACY.md)、[用户同意流程](https://github.com/IPADS-SAI/Mobiinfer-Android/blob/96137656151f2cf0cfd5306f5bafc95077b85a3d/Android-App/MobiInfer-Android/app/src/main/java/com/mobiinfer/demo/CrashReportCoordinator.kt)

## 后续观察与核验

- Transitions：跟进npm0.3 / 源码0.6渠道差异，固定实际包后测模型调用、监听、写权限、费用、退出恢复和交互质量。
- Anatomy：固定正式 / 主线、浏览器与模型，先小图验事实 / 状态 / 视觉，再测打印；分享前核源码和元数据范围。
- MobiInfer：核APK签名 / 模型组合，在真实设备测质量、持续吞吐、功耗、内存回收 / 恢复、LAN与诊断上传；跟进旧文档漂移与授权范围。
- openidea、TwinDesk、gui先做身份 / 许可核查；保留owner-aware同名键、TokenEconomizer费用分母及历史运行验收线索。
- 本轮只核公开文档、源码抽样、注册表与平台元数据，没有运行上游、启用其技能、派发子Agent、调用模型、读取凭据、改宿主Agent配置、接业务账户、发消息、创建部署 / 调度或下载独立制品 / 模型 / 数据 / 媒体。
- 已同步三份七节指南、首页两类导航 / 日期 / 实际目录数与TODO。21个项目章节、七节 / 四平台日报、1,129个目录、483个本地链接、3段Bash语法及六文件Markdown lint通过；77个正文来源URL复查均HTTP200，其中两项Instagram实际为登录页，初访429保留上文。提交范围限定本轮六文件，保留AGENTS.md原有修改；来源可达性与正文读取分开。
