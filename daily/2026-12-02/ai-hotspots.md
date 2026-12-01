<!-- markdownlint-disable MD013 -->

# AI 热点日报｜2026-12-02

- 采样：2026-12-02（Asia/Shanghai）07:02 起。GitHub `stars today` 为官方滚动 daily 快照；API stars / forks / open issues、X 互动和视频播放均是累计量，不当作本地自然日增量，不合成跨平台排名。
- 范围：综合、Python、TypeScript、JavaScript、Rust、Go、C++、C、Shell、Jupyter Notebook 十个官方 daily 页；有界抽样后补录一项 AI 基础课程，原位刷新两项既有项目，不称三项今日首次上榜 / 发布。
- 证据：A 为官方榜单、API、固定代码和文档；B 为可读原帖 / 部分回复及视频原生元数据 / oEmbed；C 为登录、标签与限流入口。作者宣传、静态发现和工程判断分开。
- 获取：Web 直开 Trending 受限，改用原生 HTTP，十页均 200。广搜用于发现；连接器核身份、默认提交、发行 / tag 与目录，HTTP 核固定文本和社媒。课程、MiniMind 完整 tree 非截断；OpenVINO 只核根目录和指定文件，不称全仓审计。
- 去重：核 `projects/`、owner/repo 和 repository ID `123458551` / `834369920` / `153097643`；前者未见既有同身份主档，后二者复用原目录。保留用户原有 AGENTS.md 修改和历史身份待办。

## 今日重点

- **升级先看环境与能力状态。** OpenVINO 综合 daily +165，最新 2026.5.0 要求 Python 3.11+；GGUF、GPU BF16、U3 / QAD 等仍有 Preview 标签，runtime、GenAI、NNCF 与 Model Server 分组件验收。[七节指南](../../projects/openvino/README.md)
- **训练预算有明确阶段。** MiniMind 综合 daily +696；“两小时”是单张 3090 的一轮 SFT，不能当全流程总耗时。当前代码有 warmup 修复，GitHub 最新 Release 却是旧文档标签。[七节指南](../../projects/minimind/README.md)
- **经典 ML 教材也要核评价管线。** Python-100-Days Notebook daily +41，补录为 AI 基础资源；Titanic 示例的预处理拟合与训练 / 验证划分顺序需要修正。[七节指南](../../projects/Python-100-Days/README.md)

## GitHub：一项补档、两项原位刷新

| 项目 | 本轮信号 | API 累计 stars / forks / open issues | 版本与身份 |
| --- | --- | --- | --- |
| [jackfrued/Python-100-Days](https://github.com/jackfrued/Python-100-Days) | Notebook daily **+41**；新增档案 | 188,094 / 55,653 / 722 | master `44b2575`，07-29 UTC；Releases 空；API license null，tree 未见通用 LICENSE；ID `123458551`。 |
| [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | 综合 daily **+696**；刷新既有指南 | 74,260 / 9,852 / 80 | master `96de892`，11-26 UTC；最新 Release 为 2025-10-21 的 MiniMind Docs / v2；代码 Apache-2.0；ID `834369920`。 |
| [openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino) | 综合 daily **+165**；刷新 2026.5 指南 | 13,465 / 4,024 / 1,278 | 2026.5.0 发行 11-30 UTC / tag `f36b4c1`；master `c890661` 另计；Apache-2.0；ID `153097643`。 |

open issues 含 PR。同一仓库跨语言榜不累加；源码 commit、Release 日期和模型 / wheel 制品是不同证据。Python 课程定位为 AI 学习前置资源，最新提交不是今日；MiniMind 代码与数据 / 权重许可分别核。完整 SHA、固定来源和实用命令见三份指南。

综合榜其他头部 AI 项目已有档案，本轮仅记录热度，未重验旧指南：

| 项目 | 综合 daily 增星 | 观察边界 |
| --- | --- | --- |
| [Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) / [解读](../../projects/Claude-BugHunter/README.md) | +1,590 | 关注度不证明漏洞有效、目标授权或已复现。 |
| [superpowers](https://github.com/obra/superpowers) / [解读](../../projects/superpowers/README.md) | +1,020 | 热度不决定每个任务需要的流程规模。 |
| [diagram-design](https://github.com/cathrynlavery/diagram-design) / [解读](../../projects/diagram-design/README.md) | +893 | 设计规范与生成物可读性需分别验收。 |
| [firecrawl](https://github.com/firecrawl/firecrawl) / [解读](../../projects/firecrawl/README.md) | +814 | 内容可获取与来源可信、可使用分别核。 |
| [autoclip](https://github.com/zhouxiaoka/autoclip) / [解读](../../projects/autoclip/README.md) | +796 | 自动剪辑功能与完整成片视听质量分开。 |

NGINX +145、Ghost-Downloader-3 +826 未仅凭高热度归为 AI 项目。官方采样入口：[综合](https://github.com/trending?since=daily)、[Python](https://github.com/trending/python?since=daily)、[TypeScript](https://github.com/trending/typescript?since=daily)、[JavaScript](https://github.com/trending/javascript?since=daily)、[Rust](https://github.com/trending/rust?since=daily)、[Go](https://github.com/trending/go?since=daily)、[C++](https://github.com/trending/c++?since=daily)、[C](https://github.com/trending/c?since=daily)、[Shell](https://github.com/trending/shell?since=daily)、[Notebook](https://github.com/trending/jupyter-notebook?since=daily)。

## X：OpenVINO 近期原帖与有限用户反馈

[Intel Devs 账号](https://x.com/inteldevs)及下列原帖 HTTP 200，正文、日期和带标签互动可读；帖子短链均落地 Intel 官网，但本轮未从官网独立确认该账号回链，按账号原帖证据记录。页面时间不推定时区。

| 原帖 | 本轮可核累计量 | 内容与边界 |
| --- | --- | --- |
| [OpenVINO 2026.5](https://x.com/inteldevs/status/2127491535042179322) | 2026-11-30；**791 views / 4 likes / 1 repost / 2 replies**。 | 介绍模型覆盖、缓存、推测解码、GGUF / BF16；[短链](https://t.co/tspjxIB3nF)落地 Intel OpenVINO 产品页。技术状态以正式发行说明为准。 |
| [现有机器人环境接入 AI](https://x.com/inteldevs/status/2127794857783578891) | 2026-12-01；**327 views / 1 like / 0 reposts / 0 replies**。 | 提及 AWS re:Invent、Capgemini 与机器视觉；[短链](https://t.co/ucH0huCqx1)同样落地产品页，不足以证明部署成本、机器人可靠性或用户实测。 |

发布帖下仅核到[一条回复](https://x.com/thesoragirls/status/2127493216283000842)：用户自称开发了在 Intel GPU 运行 OpenVINO 模型的桌面应用，并表达合作意愿；未核该应用身份、性能或合作关系，未读到全部两条回复。没有把这条自荐扩大为普遍采用或争议。MiniMind [实时搜索](https://x.com/search?q=minimind%20jingyaogong&f=live)转登录，未取得其或课程的当日可核原帖；同名 `@OpenVino` 页面显示 0 帖，不作为项目账号。

## Instagram：官方入口限流，标签不是项目热度

- [Intel Developer 官网](https://www.intel.com/content/www/us/en/developer/overview.html)链接 [intel 账号](https://www.instagram.com/intel/)，本轮账号入口转登录并 HTTP **429**；[openvino 标签](https://www.instagram.com/explore/tags/openvino/)也转登录 / 429，未核正文或评论。
- [aiagents 标签](https://www.instagram.com/explore/tags/aiagents/)HTTP 200 后转 popular，标题 **129K reels**。这是宽泛主题累计约数，不能分配给本轮三项或作为今日增长。
- 本轮没有取得三项的项目级当日帖和互动；属 C 级访问缺口，不推断 Instagram 没有相关讨论。

## YouTube：历史 Model Server 演示，仅核元数据

[OpenVino Model Server Demo（Intel Devs）](https://www.youtube.com/watch?v=He1TOoslxdg)原生 watch 页 HTTP 200；嵌入元数据为 **2026-05-25 / 46,307 views**，[oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=He1TOoslxdg&format=json)交叉核标题与作者。搜索摘要曾给出较低的旧播放数，本轮采用直接 watch 页的精确累计量。

描述称演示把既有 OpenAI API 应用改接本地优化推理，所列教程路径含 `2025/model-s...`；它是历史 Model Server 入口，不能验证 2026.5 新增能力、当前部署安全或三个项目的当日热度。播放器要求登录以确认非机器人；本轮未播放、完整观看或采评论，也未为 MiniMind / 课程取得项目级当日视频证据。

## 讨论与争议：预算、评价与预览的证据范围

除 X 的一条有限自荐和 GitHub 已合并修复，下面为**静态发现 / 工程判断**，不是社媒共识或已复现实验。

| 问题 | 可核证据 | 实践含义 |
| --- | --- | --- |
| 两小时能否覆盖从零训练全流程 | MiniMind 根说明把时间限定为单 3090 一轮 SFT。 | 预训练、数据、RL、评价、失败重跑和部署另计。 |
| warmup 修复是否提升默认训练质量 | [PR #960](https://github.com/jingyaogong/minimind/pull/960)修正 one-based step；默认 warmup_ratio=0。 | 不将特定路径代码修复扩写成全流程性能提升。 |
| checkpoint 是否保存所有状态 | 模型 / optimizer / scaler 等可恢复，采样路径未见完整 RNG / 累积梯度保存。 | 中断恢复、world size 变动与逐位一致分别测。 |
| 教程验证分数是否能直接当泛化结果 | Titanic 示例先缩放再切验证集，并对 test 重新拟合缩放。 | 预处理只在训练拟合；在 CV 中用 Pipeline，冻结最终评价。 |
| runtime 安装是否代表新能力全部可用 | 2026.5 Python 下限改变，多项能力标 Preview，服务 / 压缩另属组件。 | 分环境、组件、模型、设备和精度逐项回归。 |
| 小模型 / 教材公开是否授权所有用途 | MiniMind 数据声明涉及 NC 来源；课程未见通用 LICENSE。 | 代码、内容、数据和权重授权逐项确认，不用 stars 替代。 |

## 验证范围与接续

- 新增 Python-100-Days，原位刷新 MiniMind 与 OpenVINO；复用 AI 学习与模型 / 训练基础设施两个分类，实际目录 `1082 → 1083`；首页最新日报、精选导航、计数和 TODO 同步。
- 核三个 repository ID、默认提交、发行列表及两个 tag commit；固定源码、PyPI 元数据和部分官方文档为静态证据，不代表模型、wheel、数值、性能或服务授权已验收。
- 已通过 21 个项目章节、日报七节 / 四平台、两个分类与 1,083 个目录核对；404 个受影响本地链接存在，67 个来源 / 访问状态 URL 中 65 个 HTTP 200，另 2 个为已披露的 Instagram 429。六文件 Markdown lint 与 diff 空白检查通过；只提交本轮文件，推送后核本地 / 远端 master 一致。
- 接续：课程按章节固定环境、修正预处理并独立评价；MiniMind 分阶段预算、数据 / 权重许可、恢复 / 多卡、服务边界；OpenVINO 3.11+ 迁移、Preview 组件和目标设备回归；完整社媒回复与指定视频内容。
- 本轮未安装运行上游、登录 / 授权、读取用户凭据、调用模型、训练 / 推理、启动服务、写数据库 / 云资源、提交 Kaggle 结果或下载独立数据集、权重、二进制和媒体。
