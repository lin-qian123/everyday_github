<!-- markdownlint-disable MD013 -->

# TODO（everyday_github）

## 待办事项

- 建立“已跟踪项目索引表”，减少重复更新。
- 为热点日报增加统一模板字段（发布时间、证据等级、争议标签）。
- 增加每周汇总（周趋势、重复热点、降温话题）。
- 评估是否为首页分类索引增加“自动统计脚本”，减少手工维护成本。
- 建立 `projects/` 的轻量索引脚本或清单，减少人工判断“是否已建档”。
- 设计 owner-aware 的项目键（如 `owner--repo` 或元数据映射）并保留旧链接兼容性，解决同名仓库无法无歧义建档的问题。2026-12-13 mattpocock/skills Shell daily +667，现有 `projects/skills` 仍记录 vercel-labs/skills；thesysdev/openui 本轮十榜未见，不沿用历史增长值，现有 `projects/openui` 记录 wandb/openui。两者均仅记候选，未覆盖。
- 2026-12-16 同名补充：openai/plugins 综合 / JavaScript daily +232，现有 `projects/plugins` 为 cursor/plugins；mattpocock/skills 综合 +904 与现有 vercel-labs/skills 不同。继续按 owner-aware 键处理，未覆盖旧档案。
- 核对 `projects/taste-skill` 的上游身份：2026-11-19 旧 `KOHbDS/taste-skill` API 404；当前上榜 `Leonxlnx/taste-skill` ID `1162099055`，缺同一 ID / 迁移证据，暂不覆盖旧档案。
- 核验并修复首页 6 个历史失效上游链接：`openclaude-improved`、`ponytail-improved`、`hybrid-cli-ai`、`claudish-to-english`、`bridgebench`、`InduSecAgent`；2026-09-11 聚焦范围的 73 个 URL 均可访问。

## 阶段性开发记录

- 2026-12-26：新增reverse-api-engineer / agent-hud-open / avoid-ai-writing七节指南和四平台日报，复用检索 / 前端交互 / 行业应用三类，实际目录1132→1135。十个官方daily页200，三项分别综合Python+1522 / Rust+108 / JavaScript+42；固定身份、发行、tag/main比较与非截断tree。RAE0.19.0与主线领先19、真实Chrome / HAR / 隔离生成及普通执行权限；HUD0.7.21与主线仅更新源、开源 / 发行网络与功能、MCP消息和Remote数据；写作3.43.0主线领先3、英文语料年代 / 作者归因与保留检查边界分别核。X仅JS提示，IG两入口429；YouTube两近期RAE视频原生核27 / 4462累计播放，oEmbed作者一致、第二条标题本地化，LOGIN_REQUIRED未观看。接续echo-dot-assist / dsh-Go / dsh-TUI身份与许可及本轮三项运行验收，保留同名键、TwinDesk和历史线索。保留AGENTS.md原修改，未安装运行上游或接业务账户。

- 2026-12-25：新增 `demolab` / `openidea` / `gui` 三份七节指南及四平台日报，复用Agent框架 / Coding Agents / 前端交互三类，实际目录 `1129 → 1132`。十个官方daily页200，DemoLab综合 / JavaScript+550、OpenIDEA TypeScript+310；Gui十榜未见，接续昨日且不沿用+43。连接器核ID / 固定提交 / 发行 / 比较与非截断tree37 / 13176 / 1085。DemoLab四技能 / 插件1.3、偏好与准确率分母和图像重试费用；OpenIDEA0.1.63今晨07:03发布、main分叉47/2、新任务默认权限 / MCP / 账户政策范围及启动基准工作量；Gui alpha.52 / main领先4、Auto / Ask / 无沙箱、外部MCP与默认遥测分别核。X原帖仅JS提示，IG同名聚合 / 登录无法归项目；YouTube两历史视频原生与oEmbed核3093 / 108累计播放，均LOGIN_REQUIRED未观看。接续reverse-api-engineer / agent-hud-open / avoid-ai-writing身份许可和三项运行 / 费用 / 恢复验收；保留TwinDesk、同名键、TokenEconomizer及历史线索。未安装运行上游、启用其技能、派发子Agent、调模型、读凭据、改宿主配置、接业务账户、发消息、建部署 / 调度或下载独立制品 / 模型 / 数据 / 媒体；保留AGENTS.md原修改。

- 2026-12-24：新增 `transitions.dev` / `anatomy` / `Mobiinfer-Android` 三份七节指南与四平台日报，复用前端交互 / 模型基础设施两类，实际目录 `1126 → 1129`。十个官方daily页200，分别综合+495 / JavaScript+244 / C+++87；连接器核ID / 固定提交 / 发行 / 比较与非截断tree814 / 195 / 8077。Transitions源码CLI0.6与npm0.3、Agent0.12 / Refine0.3.34、分组件许可、自动CLI权限及relay监听分别核；Anatomy正式1.1 / main领先53、主线打印与公开投稿元数据；MobiInfer0.5.11 / main仅改README、商用附款、SoC / 模型性能分母、默认loopback / 可选LAN、自愿日志上传和旧隐私文档漂移分别核。X仅JS提示，IG两标签初访429 / 复查200登录，YouTube12-23 / 10-15两条原生与oEmbed核25 / 827累计播放，均LOGIN_REQUIRED未观看。接续openidea / TwinDesk / gui身份许可、三项固定版本实际权限 / 恢复 / 输出验收；保留同名键、TokenEconomizer与历史线索。未安装运行上游、启用其技能、派发子Agent、调模型、读凭据、改宿主配置、接业务账户、发消息、建部署 / 调度或下载独立制品 / 模型 / 数据 / 媒体；保留AGENTS.md原修改。

- 2026-12-23：新增 `NOCA` / `3FS` / `agent-governance-toolkit` 三份七节指南及四平台日报，复用Agent框架 / 模型基础设施两类，实际目录 `1123 → 1126`。十个官方daily页200，NOCA综合 / Python +2494、3FS综合 / C++ +568；AGT十榜未见、不沿用+128。连接器核三项ID / 固定提交 / 发行 / 非截断tree5943 / 3127 / 6177。NOCA预发行0.0.2-dev-v1同main、较正式0.0.1领先74提交，分开核Native / Lite / Codex批准、目标权限、可选输入检查、预算及基准分母；3FS默认vnext、EC / 专用KVCache、Linux RDMA / FUSE与240 / 300节点聚合指标；AGT正式4.1 / main领先1190、PyPI总包4.1 / Core5与full依赖<5、独立runtime JSON两次404、OWASP7Full / 3Partial自评及Docker / ring默认值分别核。X两条原帖仅JS提示，镜像只作C级线索；IG两标签登录 / 429；YouTube近期NOCA及两条历史访谈 / 架构视频原生与oEmbed核1064 / 9540 / 49542累计播放，均LOGIN_REQUIRED未观看。接续transitions.dev / anatomy / Mobiinfer-Android身份与许可，以及三项固定环境 / 依赖 / 批准 / 恢复 / 性能验收；保留同名键、TokenEconomizer与历史待办。未运行上游、启用其技能、派发子Agent、调模型、读凭据、改Agent配置、接业务账户、发消息、创建部署 / 调度或下载独立制品 / 模型 / 数据 / 媒体；保留AGENTS.md原修改。

- 2026-12-22：新增 `knolo-core` / `unitycatalog` / `open-seo-mcp-claude-skills` 三份七节指南与四平台日报，复用 RAG / 模型基础设施 / 办公三类，实际目录 `1120 → 1123`。十个官方daily页200；Knolo综合 / JavaScript +471，后两项十榜未见、接续昨日候选不沿用旧增长。连接器核三项ID / 固定main，树2544 / 2558 / 51项非截断；Knolo npm Core6.2.7 / CLI6.2.13 / MCP0.2.6与多语言渠道、MCP身份 / 重建 / 收据保留；Unity0.8.0与0.9-SNAPSHOT分叉182/7、Ontology独立原型、默认授权关闭 / 客户端执行 / 存储与迁移；Ryze八技能 / 插件0.2.0、旧名同ID重定向、MIT与托管订阅、用户级覆盖安装及AI引荐口径分别核。X仅JS提示，IG两标签登录；YouTube12-19 / 20三条原生和oEmbed核332 / 59 / 1242累计播放，Ryze自述团队制作，均LOGIN_REQUIRED未观看。接续NOCA / 3FS / Agent Governance Toolkit身份与许可、三项实际权限 / 运行 / 恢复；保留同名键和TokenEconomizer待办。未安装运行上游、改Agent配置、调模型 / 子Agent、读凭据、接业务账户、发消息、建调度 / 部署或下载独立制品 / 数据 / 模型 / 媒体；保留AGENTS.md原修改。

- 2026-12-21：新增 `GNM` / `mimik` / `dossier` 三份七节指南与四平台日报，复用模型基础设施 / 办公两类，实际目录 `1117 → 1120`。11个官方daily页200；GNM综合 / Python +1241，Mimik / Dossier TypeScript +99 / +48。连接器核ID、默认提交、发行 / tag、Mimik分叉compare和非截断tree；GNM包3.0.0 / checkpoint v4、二维误差聚合 / 坐标单位及生成展示素材；Mimik扩展1.8 / 桌面1.4与dev分叉、权限 / DOM与桌面上下文 / favicon / 可选AI出口、Smart blur和bundle导出；Dossier1.16 tag同main、单实例 / 固定Compose、规则事实检查 / MCP写权限 / Gmail发送后收据、明文备份 / 保留和秘密恢复分别核。X 12-18 GNM发布帖仅镜像线索、原帖JS提示，无采互动量；IG标签 / 作者入口无项目原帖；YouTube10-19历史Mimik教程原生元数据965累计views、LOGIN_REQUIRED，oEmbed两次401，未观看，描述有通用affiliate披露。接续knolo-core / Unity Catalog / Ryze SEO身份与权限、三项实际运行 / 恢复 / 费用；保留同名键与TokenEconomizer线索。未运行上游、启用技能、派发子Agent / 模型、读凭据、改Agent配置、接业务账户、发消息、创建调度 / 部署或下载独立制品 / 数据 / 权重 / 媒体；保留AGENTS.md原修改。

- 2026-12-20：新增 `physicsnemo` / `AiToEarn` / `cloudroom` 三份七节指南与四平台日报，复用模型基础设施 / 办公 / Coding Agents三类，实际目录 `1114 → 1117`。十个官方daily页200；PhysicsNeMo综合 / Python +305、AiToEarn TypeScript +248，Cloudroom十榜未见、接续昨日候选不复用旧增星。连接器核ID、main / tag、发行 / compare / 非截断tree；PhysicsNeMo2.3.0 tag84ffe10 / mainc341084分叉102/6，核Python / GPU依赖、Darcy在线数据与归一化MSE / relative error图题、Discover4题2次且Effectiveness负uplift；AiToEarn2.5.0 / main13c893d领先92，核OAuth / API Key双接口、Relay、自动登录 / 默认密码 / latest镜像与技能Proprietary标注，本地部署文档缺失404改在线指南200；Cloudroom GUIv212同maina7f0f4e，核自托管共享机器 / 无批准、登录同步、历史 / 遥测分层及托管费用。X原生仅JavaScript提示，IG账号登录 / 标签popular；YouTube12-17作者Director及两条历史AiToEarn原生 / oEmbed核69120 / 7210 / 15962累计views，均LOGIN_REQUIRED未观看。接续GNM / Mimik / Dossier身份、三项实际运行 / 权限 / 恢复 / 费用；保留同名键与TokenEconomizer线索。未运行上游、启用上游技能、读凭据、改Agent配置、派发子Agent / 模型、授权业务账号、发帖、配对、创建调度 / 部署或下载独立制品 / 数据 / 权重 / 媒体；保留AGENTS.md原修改。

- 2026-12-19：新增 `magpie` / `cc-desk-tunnel` 两份七节指南与四平台日报，复用Coding Agents / 模型基础设施分类，实际目录 `1112 → 1114`。十个官方daily页200；Magpie Go +341，CC Desk Tunnel十榜未见、接续昨日候选不沿用+32。连接器核ID、main / tag、发行 / feed / compare与非截断tree；Magpie v0.1.6705 tag83260f2 / main9eaea0b领先8提交，核账号发现与Keychain开关、默认关闭脱敏、正式版每日计数分层开关、存档 / OTEL / 分享与Web管理key；CC Desk Tunnel v0.3.30 tage603554 / main2ba3a0c领先58提交，核同版本、同服务设备无强制隔离、条件Landlock与Claude自有凭据、审批 / 删除检查、系统凭据库回退文件、Web可选TOTP及备份秘密。X原生仅JavaScript提示，12-15遥测讨论与作者回应只有镜像、无采用互动量；IG泛标签popular / 登录；YouTube两条11月历史Magpie视频原生 / oEmbed核204587 / 2601累计播放，均LOGIN_REQUIRED未观看，多项目整片播放与项目热度分开。接续PhysicsNeMo / AiToEarn / Cloudroom、固定包与真实权限 / 流量 / 恢复 / 费用；保留同名键与TokenEconomizer线索。未安装上游、读凭据、改Agent配置、派发子Agent / 模型、接业务账号、配对设备、发消息、部署 / 创建调度或下载独立制品 / 模型 / 媒体；保留AGENTS.md原修改。

- 2026-12-18：新增 `passenger` / `cinetic` / `trueforge` 三份七节指南和四平台日报，复用Coding Agents / Agent框架 / 多模态分类，实际目录 `1109 → 1112`。十个官方daily页200；三项综合+388、TypeScript+670 / +263。核ID、提交 / 发行 / tree及固定源码；Passenger0.5.7与三份DB公告、attach会话授权 / 无窗口免提问、TLS与已选目标限制；Cinetic3.0.0 tag同main、Studio / 旧kit区别、QA选项 / 人工视听、发行哈希和素材许可；TrueForge包0.190.0 tag006ffaf与vtag a99606f不同、main209f007比较diverged21/3，npm Node>=22.14与main24要求、Daytona旧页 / 条件本地SRT、annotation审批与未发布changeset、14题3轮及status=ok单任务cell费用均值分别核。X三条原帖累计504.7K取整 / 555 / 690 Views，IG仅泛标签登录聚合；YouTube近期Passenger及项目方支持的历史TrueForge元数据66035 / 17468累计播放、均LOGIN_REQUIRED未观看，未核合作形式 / 金额。接续magpie / cc-desk-tunnel身份、凭据与跨机器权限，三项固定版本运行验收；保留Rusty / Delegate / 短剧 / TokenEconomizer与同名键线索。未安装运行上游、派发子Agent、改Agent配置、接业务 / 云账户、调模型 / 付费API、跑基准、创建调度 / 部署、发消息、生成或下载独立制品 / 数据 / 模型 / 媒体；保留AGENTS.md原修改。

- 2026-12-17：新增 `rusty-teams` / `delegate-skills` / `awesome-short-drama-skills` 三份七节指南及四平台日报，复用办公 / Agent框架 / 多模态分类，实际目录 `1106 → 1109`。十个官方daily页200；Rusty综合 / Rust +830，两项昨日候选十榜未见、不复用旧增长。连接器核三项ID / 默认提交 / 发行 / 非截断tree3002、263、5722项，tags改原生API。Rusty稳定0.10.1 / nightly / main分开，核MCP默认关闭、review默认开与限时直接发送、会话 / token、主线pipe修复晚于两发行及旧制品无attestation / checksums。Delegate21适配器加setup，v0.5.0 tag与master相差213提交，核配置内容信任、Codex恢复 / 环境 / 结果状态、advisory只读和agy软拒绝。短剧121技能项目+16平台，核动态finder、第三轮单题材 / 单生成模型 / 裁判一致332/630、费用重复累计更正与成片边界。X历史原帖取整56100及作者回复4371累计Views；IG两泛标签聚合不作项目热度；YouTube近期Rusty官方宣传和历史Delegate讲解原生 / oEmbed核2625 / 27197累计播放、LOGIN_REQUIRED未观看。接续passenger定位 / 权限、Rusty含修复发行与真实审核撤销、Delegate恢复 / 验收、短剧单集对照；保留TokenEconomizer、同名键和all-uncensored-ai候选。未安装运行上游 / 子Agent / 模型、读凭据、改Agent配置、登录账号 / 发消息、跑评测 / 开会、生成素材、调付费服务、部署或下载独立制品 / 数据 / 模型 / 媒体；保留AGENTS.md原修改。

- 2026-12-16：新增 `harness2` / `blender-skills` 两份七节指南与四平台日报，复用 Agent 框架分类，实际目录 `1104 → 1106`。十个官方 daily 页 200；Harness Python +246，Blender 十榜未见、接续昨日候选。连接器核 ID、main / releases / 非截断 tree183与977项；Harness0.1.0无GitHub发行，核4k rollout / 3k改进阶段、finals-only选择池 / k1直接交付、公开rubric泄漏披露、Codex绕批准 / sandbox、凭据过滤与超时保留产物。Blender1.3.0仍旧日期、95技能双镜像SHA一致，核Windows启动器、安装文档漂移、privacy与新增Meshy外发矛盾、付费任务恢复及资产验收。X10-19历史原帖52.1K取整累计Views、有限方法命名讨论；IG聚合 / 登录缺项目样本；YouTube10-24第三方原生 / oEmbed核138227累计播放、LOGIN_REQUIRED未完整观看。接续delegate-skills / awesome-short-drama-skills，TokenEconomizer留费用分母候选，保留同名键与all-uncensored-ai线索。未运行上游 / 模型 / 子助手、读凭据、改Agent / MCP配置、授权账号、跑基准、接Blender / 生成资产、调付费服务、发消息、部署或下载独立制品 / 数据 / 模型 / 媒体；保留AGENTS.md原修改。

- 2026-12-15：新增 `PraisonAI` / `agnes-harness` 两份七节指南及四平台日报，复用 Agent 框架分类，目录 `1102 → 1104`。十个官方 daily 页 200；Praison Python +312，Agnes 十榜未见、依昨日候选接续，不沿用旧增长。连接器核 ID、main / tag / compare / tree；Praison 聚合4.9.1 / 核心1.9.1，main领先15提交，核 approval=True 实为自动批准与 README 注释冲突、交互 / CI 默认差异、sandbox 覆盖与 early-access 企业交接。Agnes main6018153、无GitHub发行 / npm404，核默认workspace-write、插件进程内信任、平台隔离、默认统计 / Trace 上传及“无桌面”旧限制页与桌面源码 / 构建节冲突。X 官方回链作者原帖为2025-02-23历史样本、3.6M取整累计Views，有限署名质疑未核；近期样本未作项目传播证据。IG两标签仅聚合 / 登录；YouTube官方历史2.0视频2024-12-24、14839累计播放，LOGIN_REQUIRED未观看。接续harness2 / blender-skills、TokenEconomizer费用分母、真实批准 / 网络 / 恢复；同名键与all-uncensored-ai独立候选保留。未安装上游、调用模型 / 子助手、读凭据、改Agent配置、迁移 / 清理、接业务 / 发消息、控制设备、部署或下载独立制品 / 模型 / 媒体；保留AGENTS.md原修改。

- 2026-12-14：新增 `minimax-code`、原位刷新 `context-mode`，两份七节指南与四平台日报，复用 Coding Agents / Agent 框架两分类，目录 `1101 → 1102`。十个官方 daily 页 200，两项 +61 / +1067；连接器核 ID、main / tag、Release、compare 与非截断 tree6667 / 1059 项，npm latest 0.8.8 / 2.2.20。MiniMax GitHub v0.8.5 与 main7提交分开，核 PTC 手册与入口默认值漂移、Auto 权限 / OS沙箱默认关、旧网络 deny 归一化、主线启动联网修复、Goal 可选限额、数据目录和许可。Context v2.2.20，核历史36行字节中位数99.4%分母、宿主执行 / 规则文本边界、本地索引清扫与Gateway服务分开。X 作者 / 产品 / 两用户原帖累计 Views1124 / 1309 / 276 / 171，用户98.3%为未复现个人样本；MiniMaxAgent入口显示Account suspended，不推断原因。IG两标签仅popular / 登录，YouTube历史两片原生 / oEmbed核163819 / 991累计播放、LOGIN_REQUIRED未观看。接续PraisonAI / agnes-harness、真实权限 / 恢复 / 费用与同名键；保留all-uncensored-ai独立候选和AGENTS.md原修改。未运行上游、子助手 / 模型、读用户凭据、改Agent配置、清理索引、登录 / 接业务、发消息、部署或下载独立制品 / 权重 / 媒体。

- 2026-12-13：新增 `khazix-skills`，原位刷新 `orca` / `locally-uncensored`，三页各七节与四平台日报，同步三个既有分类，实际目录 `1100 → 1101`。十个官方 daily 页 200，Khazix Python +321、LU TypeScript +204；Orca 本轮十榜未见，依发行 / 昨日接续更新。连接器核三项 ID、默认 SHA、正式发行和实际 tag；Khazix v1.4.3 / main 一提交文案差异，核 CLI 平台权限 / ACP 自动批准、事后只读比对、磁盘服务 token / Host / 路径与 aihot 服务许可。Orca 1.4.308，整树失败后核根树 / docs346项，核默认 Full access、提问者批准、Cloud / cookie、运行时与 telemetry。LU 3.1.6 / master39提交分开，tree7165项，核可选 OS 沙箱默认关闭 / Windows 不支持、准确命令批准与旧文档漂移。X 官方两帖22.1K / 1551及社区主题原帖1661累计 Views，有限上下文体验提问未复现；IG 两标签仅聚合，YouTube 第三方12-11周榜原生 / oEmbed核9累计播放、登录限制，旧Khazix视频账号终止 / oEmbed404而排除。接续 context-mode / minimax-code、all-uncensored-ai独立候选、真实权限 / 费用 / 恢复与同名键。保留 AGENTS.md 原修改；未安装上游、调用子助手 / 模型、扫用户磁盘、清理、登录 / 配对 / 导入cookie、接业务账号、建VM、部署或下载独立制品 / 权重 / 媒体。

- 2026-12-12：新增 `sf-skills` / `threejs-game-skills` 两份七节指南与四平台日报，复用办公 / 技能两个既有分类，实际目录 `1098 → 1100`。十个官方 daily 页 200，两项 +213 / +41；连接器核 ID、main、发行与 sf-skills tag。Salesforce 库 1.75.0 / 插件 2.10.0，tag 与 main b7627a9，Release target 字段非 tag SHA；整仓树失败后改根树及 plugins 非截断 5435 项，核独立 skills / 插件、Claude / Codex hooks、生产批准、默认 telemetry 与 H360。游戏包 def2d5b、无 Release、tree152 项，核十技能、安装目标差异、profile source、素材 checkpoint / 不确定 POST / 阶段费用、manifest 与视觉 / 玩法证据边界。X 作者近期两帖 48.1K / 31.8K 取整累计 Views，加有限回复；IG 账号 / 标签均登录页；YouTube 官方 07-01 与第三方 10-04 教程元数据 / oEmbed 核 34792 / 68 累计播放，播放器登录限制，未观看。接续 `orca` / `locally-uncensored` 原位版本刷新，以及真 org 权限 / 恢复、游戏实际玩法 / 费用 / 视听；保留同名键待办与 AGENTS.md 原修改。未安装运行上游、读凭据、source 用户 profile、授权 org / 业务账号、调用模型 / 素材 API、生成游戏、部署或下载独立制品 / 权重 / 素材 / 媒体。

- 2026-12-11：新增 `LangBot`，原位刷新 `sellbird` 七节指南与四平台日报，沿用两个分类，实际目录 `1097 → 1098`。十个官方 daily 页 200；LangBot 综合 / Python +845，Sellbird 十榜未见、按接续刷新。连接器核 ID、旧 QChatGPT 重定向、正式 / 主线 SHA、tag、compare 与非截断 tree；LangBot v4.12.1 / 主线领先 48 commits，核插件声明 / 自动确认 / 兼容授权、事件发送、Box / Host / Docker socket、旧 host_path 拒绝、CVE 原始记录及迁移 0067；Sellbird v0.5.0 / 主线领先 6 commits，核 agent / pane / user、侧栏可点批准、扩展 routes、未发行 SMTP 收件失败 hold、Instantly / 社媒外部工具及托管产品边界。X 近期维护者与历史发行四帖累计 Views 151 / 62 / 6367 / 98；IG 找到官网链接的两条 Reel，但原帖仅登录页，标签 429；YouTube 官网收录的 11-10 第三方教程 watch / oEmbed 核 3110 累计播放，播放器登录限制，未观看。下一轮考虑原位刷新 `orca` 和 `locally-uncensored`，继续两项目权限 / 迁移 / 恢复与渠道真实测试，保留同名键待办及 AGENTS.md 原修改。未运行上游、读凭据、登录授权、接业务、调用模型、发消息、迁移数据库或下载独立制品 / 数据 / 权重 / 媒体。

- 2026-12-10：新增 `Decepticon`，原位刷新 `hindsight` / `chrome-devtools-mcp` 七节指南与四平台日报；复用三个分类，实际目录 `1096 → 1097`。十个官方 daily 页 200，Decepticon +602、Hindsight +1563，Chrome 本轮十榜未见，按昨晚 1.16.0 发行接续。连接器核三个 ID、主线 / tag commit、发行及非截断树；Hindsight 迁移同 ID，PyPI / npm 元数据核版本。重点为 Decepticon 正式 / 主线 RoE 迁移、HITL 默认关闭与 bash timeout allow、HTTP sandbox / host gateway socket、条件预算与 cycle-4 带提示基准；Hindsight v1.3.1 无鉴权默认 tenant、多租户扩展与仅未来写入脱敏；Chrome MCP / CLI profile、路径、rpc-timeout、取消 / idle 和采集出口。X 官方 CLI 近期帖 2981、历史迁名帖 3819、用户选型意见 675 累计 Views，有限跟帖不作独立基准；IG popular / 登录缺项目样本，YouTube 官方历史教程 watch / oEmbed 核 11850 累计播放，播放器登录限制，未观看。下一轮先核 LangBot 历史身份和渠道权限，再刷新 Sellbird v0.5.0 的 MCP / 批准 / 发送；保留同名键待办与 AGENTS.md 原修改。未运行上游、读用户凭据、登录授权、扫描目标、推理训练、接业务、发消息、部署或下载独立制品 / 数据 / 权重 / 媒体。

- 2026-12-09：原位刷新 `magnitude`、`ai-engineering-from-scratch`、`i-have-adhd` 三份七节指南与四平台日报，复用三个分类，实际目录 `1096 → 1096`。十个官方 daily 页 200，综合 +1416 / +219、Python +308；核三个 ID、主线 / tag、发行，Magnitude / skill 非截断树与 compare；课程整树失败后改根目录和 manuals / site 子树。接续：Magnitude 0.3.20 / 主线 40 commits、专家分层、gateway / 更新 pin、LAN / SSH / Docker、OTLP；课程 542 课 / tutor scope、项目 grader、SGLang 1.0 L4 与旧 0.5.22、skip / drift；skill v0.5.0 / 主线 5 commits、Copilot JSON / Kiro、历史 gate failed、工具 case 不匹配、预算分母 / 配置污染。X 两历史原帖 1078 / 19K 累计 Views 和一条 tutor 泄题建议，IG 标签跳 popular 无项目样本，YouTube 两历史视频原生 / oEmbed 核 4404 / 624 views，播放器登录限制，未观看。保留 AGENTS.md 原修改与同名键待办；Chrome DevTools MCP 留下一轮刷新。未运行上游、登录、读凭据、改宿主配置、模型推理 / 训练、目标扫描、外部发消息或下载独立数据 / 权重 / 制品 / 媒体。

- 2026-12-08：新增 `OpenCLI`、`graphrag`、`repomix` 三份七节指南和四平台日报，复用两个分类，实际目录 `1093 → 1096`。十个官方 daily 页 200，新档案综合 +217 / Python +86 / TypeScript +46；连接器核 ID、主线 / 三个 tag SHA、发行与非截断 tree，注册表核正式版本，指定文件静态阅读。重点为 OpenCLI 2.0.3 / 扩展 1.0.27、真实 profile / 写权限 / 清理；GraphRAG 3.3.0 维护模式、Python 3.11–3.13 与旧 quickstart 漂移、主线 Copilot / Zero 另分、索引成本和迁移；Repomix 1.19.0 扫描 / 配置执行 / MCP sandbox、压缩变更与取消恢复。X 11-08 发行原帖 359 累计 Views、作者补充非独立评价；OpenCLI 回链账号访问 404 不推断删除；IG 官方关联和标签缺项目样本，YouTube 11-17 官方视频原生 / oEmbed 核 1632 累计播放、播放器登录限制，未观看。保留 AGENTS.md 原修改；新增 openui 同名键候选与 Magnitude 版本刷新接续。未运行上游、读凭据、登录、连接浏览器、调用模型、扫描目标或下载独立制品 / 数据 / 权重 / 媒体。

- 2026-12-07：新增 `Strata`、`icm-architect`、`basalt` 三份七节指南与四平台日报，复用两个分类，实际目录 `1090 → 1093`。十个官方 daily 页 200，综合 +1171 / +2810 / +304；连接器核 ID、主线 SHA、发行 / 两个 tag commit 和非截断 tree，指定文件静态阅读。接续 Strata 应用 v0.2.28 / Control / engine 分版本、设备与 pack、Loop / MTP、Manual / Plan / 定时任务、共享及网络出口；ICM 无发行 / 10-24 主线、契约执行边界、迁移外部引用 / 大小写、links / quotes 检查范围；Basalt v0.7.0 / 主线 0.7.1 修复、Blackwell / 平台质量、官网 Python / build 漂移、pack / 基准分母和服务权限。X 作者 / 社区两原帖累计 139.7K / 21.6K Views，15% 质量与 75 / 150 tps 仅原帖主张；Instagram 同名宽泛标签非项目证据，YouTube 两历史视频 watch / oEmbed 核 50139 / 22365 累计播放、播放器登录限制，未观看。保留 AGENTS.md 原修改与同名键待办；未运行上游、授权登录、读用户凭据、改系统 / Agent 配置、迁移目录、调用模型或下载独立数据 / 权重 / 制品 / 媒体。

- 2026-12-06：新增 `infisical`、`antumi`、`mcp-server-guide` 三份七节指南与四平台日报，沿用三个分类，实际目录 `1087 → 1090`。十个官方 daily 页 200，综合 +513 / TypeScript +51 / 综合 +36；核 ID、主线 SHA、发行与三个 tag commit，前者根目录 / 完整 docs 子树、另两者非截断 tree，指定文件静态抽查。接续 Infisical Any host / session token / proxy 隔离、撤销轮询、日志丢行 / 费用 / 协议边界与 MIT / EE；Antumi 正式桌面 0.22.4 / beta.3 / 手机分版本、群聊 bypass 和新装无人值守默认、普通只读 / 渠道 lockdown、真实联调 / 模拟分开、0600 凭据与手机撤销；Figma manifest 2.2.257 / bundle header / 远程服务分开、客户端目录、读写 / seat 配额 / AI credits 和未确认通用许可。X 两原帖累计 424 / 546.2K Views，有限接入形态疑问；Instagram 官方 Figma / 同名 Infisical 候选均登录，YouTube 官方文档链接的 11-19 Agent Vault 教程 watch / oEmbed 核 786 累计播放、播放器 bot 登录限制，未观看。保留 AGENTS.md 原修改与同名键待办；未运行上游、授权登录、读用户凭据、连接业务 / 手机 / 聊天平台、调用模型、改设计或下载独立制品 / 数据 / 权重 / 媒体。

- 2026-12-05：新增 `openworker`、`A2A`、`LLMs-from-scratch` 三份七节指南和四平台日报，沿用三个分类，实际目录 `1084 → 1087`。十个官方 daily 页 200，综合 +291 / Shell +16 / Notebook +55；核三项 ID、主线 SHA、发行 / 两个 tag commit、非截断 tree 和注册表元数据。接续 OpenWorker Desktop Python 0.3.4 / 旧 runtime / 技能发行 / npm SDK beta.6 与旧版本文档 beta.4 差异、批准和 sandbox / 连接器 / 回调边界；A2A 规范 1.0.1 / SDK 1.4.0、可选消息幂等、取消和 webhook 非必达、tenant 与授权；LLM 1.0.20 依赖路径、单 batch loss / 裁判解析失败分母、state_dict 恢复与书图许可排除。X 两原帖累计 31.7K / 86.3K Views 和有限内存 / 差距跟帖可读，技术数据为作者报告未重跑；Instagram 候选账号登录 / 宽泛 129K，YouTube 作者 2025-02-26 环境教程 watch / oEmbed 核 266441 累计播放，页面 OK 但未观看。保留 AGENTS.md 原修改与历史身份待办；未运行上游、授权登录、读凭据、连接业务 / 发消息、调用模型、训练推理、改系统或下载独立模型 / 数据 / 制品 / 媒体。

- 2026-12-04：新增 `artex-global`，原位刷新 `plugins` / `firecrawl` 七节页与四平台日报，旧 `ARTEX` 仅补原 API 404 / 派生关系；复用三个分类，目录 `1083 → 1084`。十个官方 daily 页 200，综合 +287 / +969、Go +129；核 ID、默认 SHA、发行 / tag 与非截断 tree，指定文件静态抽查。接续 Cursor 165 条目录的目标客户端 / OAuth / 实际发布批准；Firecrawl Local manifest 0.1.1 / 云回退、内网、内存作业与完整自托管鉴权 / 持久化、包发布和基准 / 保留条款；artex-global 多语言漂移、防御规则独立样本、主线更新源修复未入最新正式 tag。X 两原帖累计 views 68080 / 314178，有限保留 / 本地 / 限流 / 代理疑问；Instagram 官方入口登录 / 宽泛 129K；YouTube 12-02 官方视频 watch / oEmbed 13615 views，播放器登录验证，未观看。保留 AGENTS.md 用户修改及历史身份待办；未运行上游、登录、读凭据、调用模型、抓业务数据、扫描目标、发布社媒、部署或下载独立数据 / 权重 / 制品 / 媒体。

- 2026-12-03：原位刷新 `CLI-Anything`、`AFFiNE`、`opensre` 三份七节页与四平台日报，补齐 / 更新两个既有分类，目录 `1083 → 1083`。十个官方 daily 页可读，综合 +578 / +466 / +303；核三个 ID / 默认 SHA / 发行与 tag，前后两项完整 tree、AFFiNE 根树与指定文件。核 Hub 0.4.1 / v0.4.0、远程目录安装、Matrix available / agent-installable 分母、测试总数漂移、遥测及真实 MuseScore 后端；AFFiNE 稳定 / beta / canary、0.27 兼容 / config / 旧目录和数据库、BYOK / 许可分层；OpenSRE CI/CD 转向、真实 push / repair loop、交互 High 与 headless 单次审批、日志及 #7174 局部修复。X AFFiNE 两原帖累计 views 975 / 5978，有限卡顿 / CRDT 提问与维护方新版本回复；Instagram 登录 / 宽泛 129K 标签，未证项目同名身份；YouTube 两历史视频 watch / oEmbed 累计 97 / 788，后者披露赞助，均未观看。接续上述依赖 / 输出、迁移 / 恢复 / 性能、审批 / 日志 / 故障金标及当日完整社媒证据。保留 AGENTS.md 原修改和历史身份待办；未运行上游、登录授权、读凭据、调用模型、连接生产 / Actions、操作软件 / 用户乐谱、写 PR / 云、迁移或下载独立数据 / 权重 / 二进制 / 媒体。

- 2026-12-02：新增 `Python-100-Days`，原位刷新 `minimind`、`openvino` 三份七节页与四平台日报，复用两个分类，目录 `1082 → 1083`。十个官方 daily 页可读；Notebook +41、综合 +696 / +165。核 ID / 默认 SHA / 发行与 tag；课程、MiniMind tree 完整非截断，OpenVINO 根目录和固定文件抽样。核课程历史环境 / 缺统一许可 / Titanic 先缩放后切验证与 test 重拟合；MiniMind 两小时仅一轮 SFT、旧文档 Release / 当前代码、warmup 修复、未锁 torch、恢复状态、SwanLab / 计时、trust_remote_code 与 0.0.0.0 无 key 示例、数据 NC 来源；OpenVINO 2026.5 / PyPI Python 3.11+ / namespace 迁移与 Preview / 分组件验收。X 两原帖 791 / 327 累计 views 和一条自荐可读，账号官网回链未独立确认；Instagram 官方入口 / 标签 429 与宽泛 129K；YouTube 历史 OVMS 演示 watch / oEmbed 46307 累计，播放器验证受限，未观看。接续上述环境 / 预处理 / 独立评价、阶段预算 / 许可 / 恢复与目标设备 / 组件迁移及完整社媒。保留 AGENTS.md 原修改及历史身份待办；未运行上游、登录授权、读凭据、调用模型、训练推理、启动服务、写云 / 数据库、提交预测或下载独立数据 / 权重 / 制品 / 媒体。

- 2026-12-01：新增 `google-research`、`polars`、`swirl-dynamics` 三份七节指南与四平台日报，复用两个分类，实际目录 `1079 → 1082`。十个官方 daily 页可读；Notebook +16 / Rust +19，GenFocal 从 11-30 官方公告发现，未冒称 daily 或今日首次开源，其稳定发行在 07-08。核三个 ID / 默认 SHA / 发行与两个 tag commit；Google Research 根 tree / 指定目录，另两项 tree 完整非截断。核研究集合局部 checkpoint 文件存在性 / adapter-only / 恢复限制；Polars 2.2 Python / PyPI 与 main、spill / 回退、SQL 写入 / pickle、文档 MCP 与 Nanook / Ray 分开；GenFocal 分阶段配置、CPU / 加速器环境、资源 / 许可、验证时段文字差异及成员层级。X 三原帖 5833 / 5343 / 3908 累计 views 与三条有限用户回复，账号均由官网链接确认；Instagram 标签 129K / 149K 均非项目级证据；YouTube 历史 Polars 教程元数据 / oEmbed 4356 累计播放，播放器受登录验证限制，未观看。接续任务环境 / 数据 / 恢复、实际执行计划 / 权限与分阶段独立科学评价及当日完整社媒。保留 AGENTS.md 原修改和历史身份待办；未运行上游、授权、读凭据、连接真实数据源、写云 / 数据库、调用模型或下载独立数据 / 权重 / 制品 / 媒体。

- 2026-11-30：新增 `mailflare`、`airflow`、`ml-course-hse` 三份七节指南与四平台日报，复用三个分类，实际目录 `1076 → 1079`。十个官方 daily 页可读，语言榜 +145 / +17 / +2；核三项 ID / 默认 SHA / 发行，Airflow 核心 3.4.0 annotated tag 与 TS SDK / AI providers 区分，大 tree 获取失败后查根目录 / 固定文件，另两项 tree 非截断。Mailflare manifest 0.5.7 / 文档旧镜像示例、发送快照审批 / 日历 MCP 创建直写、普通队列 / 自动草稿恢复区分；Airflow 可执行 DAG 权限、幂等 / 重试费用 / 同步 Responses 边界；HSE 旧首页 / 2026 目录、待实现骨架、校准重训练 / 冻结路径、未见依赖锁 / 授权文件。X 作者近期两原帖 16735 / 1744 累计 views、少量平台选择 / 开源收益提问，Airflow 2025 停更声明仅作账号状态；Instagram 标签 / 登录缺项目讨论，YouTube 第三方 Mailflare / README 课程视频核 watch / oEmbed，56136 / 28686 累计播放，排除 Mailflair 同名近似产品。接续权限 / 恢复 / 成本、provider 制品 / 隔离、课程环境 / 独立评估 / 许可与完整社媒内容。保留 AGENTS.md 原修改与历史身份待办；未运行上游、授权登录、改域名 / 主机 / 云、接邮箱 / 发消息 / 写日历、调用模型 / 执行 DAG / notebook 或下载独立数据集 / 权重 / 制品 / 媒体。

- 2026-11-29：新增 `semgrep`、`carla`、`zero-to-mastery-ml` 三份七节指南与四平台日报，复用三个分类，实际目录 `1073 → 1076`。十个官方 daily 页可读，语言榜 +25 / +2 / +4；核三项 ID、默认 SHA、发行 / tag 与课程非截断 tree。Semgrep 本地 CE / Guardian 与云端 beta、只读 URL / token 权限、工作区读取与 metrics 开关分开；CARLA 1.0 / UE5.8 与旧版、PyPI 文档差异（版本 API 两次 404 / 通用元数据 0.9.16）、同步 / 重载、编辑器写操作和 Cosmos mock / 待 GPU 验证分开；课程 2024 默认提交、v2 / 旧版、test 参与选择 / 时间 CV、云盘与未见许可。X 三条官方近期原帖及一条权限提问可读，249 / 18107 / 1119 累计 views；Instagram 标签 / 登录入口无项目讨论，YouTube 两官网嵌入视频元数据和 oEmbed 核对，7227 / 244 累计播放，课程仅标题 / 作者未冒用 PyTorch 播放量。接续目标授权 / 网络 / 回滚、CARLA 制品 / GPU / 同步与课程重跑 / holdout / 许可、当日社媒与完整回复。保留 AGENTS.md 原修改及历史身份待办；未安装运行、授权、改主机、发工单、挂云盘、上传业务数据或下载独立数据包 / 权重 / 制品 / 媒体。

- 2026-11-28：新增 `appwrite`、`intrinsic-core`、`undercover` 三份七节指南与四平台日报，复用三个既有分类，实际目录 `1070 → 1073`。十个 daily 页均可读，语言榜 +50 / +7 / +3；核三项 ID / 默认 SHA / 发行，Intrinsic main 与课末 UnderCover 非截断 tree，Appwrite 大 tree 获取失败后只查根目录及固定文件。Appwrite README 2.7.2 / 发行 2.7.4 / Cloud 区分，OAuth 与 stdio key、写确认字段、server ACL、事件不重放和 Docker socket；Intrinsic Ubuntu 文档差异、Core 固定 / OMTS latest、主机设置、SAM 许可及 debug 发布 / 预热 / plans；UnderCover main 骨架 / 课末实现、六操作 API、签核付款阶段变化、筛查 / 路由 / checkpoint 与未见许可。X 两 Appwrite 官方近期原帖可读，1100 / 1340 累计 Views，非本地今日增量；Instagram 宽泛标签 / 项目标签，YouTube 两历史元数据经 oEmbed 核对，2869 / 17136 累计，未完整观看或采评论。接续目标客户端权限 / 恢复、机器人仿真与工位验收、课程独立评估 / 许可及社媒评论补证。保留 AGENTS.md 原修改和既有身份 / 项目键待办；未安装运行上游、授权登录、改主机、接机器人、迁移 / 上传、调用模型 / 云或下载权重 / 制品 / 媒体。

- 2026-11-27：新增 `WorkDaddy`、`pytorch-deep-learning`、`Nemotron` 七节指南与四平台日报，复用三个分类，实际目录 `1067 → 1070`。十个 daily 页可读，三项 +49 / +12 / +2；ID / SHA / 非截断 tree / 发行与 tag 核对。WorkDaddy tag / main compare 无文件差异，核默认诊断、宿主免确认、原样凭据备份与加密导出区别；课程旧环境、双层模块路径、等 batch 指标 / 独立测试及 state_dict 恢复边界；Nemotron 主线晚于 v0.2.0，Python / 许可元数据漂移、Parse 分阶段锁定、48 GB 失败 / 80 GB 待完整验证建议、tiny batch 和 lineage / 恢复限制。X 搜索转登录；Instagram 129K 宽泛累计 / Nemotron 仅标题；YouTube 两上游关联历史元数据和 oEmbed 核，2207484 / 3144302 累计，不当今日传播。接续上述目标版本运行、数据与恢复、独立评估和当日社媒补证；保留 AGENTS.md 原修改及既有身份 / 项目键待办。未安装运行、授权、切号、接 CDP、改宿主、上传迁移、调用模型 / 云计算、下载权重 / 制品 / 媒体或完整观看。

- 2026-11-26：新增 `Antigravity-Manager`、`llm-universe`、`CLIP` 三份七节指南和四平台日报，复用三个分类，实际目录 `1064 → 1067`。十个官方 daily 页可读，语言榜 +134 / +9 / +8。核 Manager 稳定 5.0.4 / main 与 beta.2 的 SHA 和鉴权修复差异、JSON token 原子落盘与 README 加密 SQLite 宣传差异、默认关闭代理 / 开日志及 CC BY-NC-SA；课程 C1 新介绍 / C4-C5 旧示例、2024 PDF、云 API 与 Hit@K 条件、未见许可；CLIP 旧模型 / CI 更新、可学习相似度尺度 / 候选 softmax、MIT 与模型卡建议、77 token 和可信 checkpoint。X 两搜索登录，Instagram 宽泛 129K 累计 / 项目标签 429；YouTube 两历史元数据和 oEmbed 核，183575 / 420 累计，Google 同名 Manager 视频未归上游。接续目标版本修复 / 凭据日志恢复、课程环境 / 索引 / 独立评估和许可、图文目标领域 / 校准 / 拒识及当日社媒补证。保留 AGENTS.md 原修改及既有身份 / 项目键待办；未安装运行上游、读取用户凭据、授权、切号、开代理、调用模型、上传文档、迁移、下载权重 / 制品 / PDF / 媒体或完整观看。

- 2026-11-25：新增 `cc-switch-cli`、`pgvector`、`audiocraft` 三份七节指南与四平台日报，复用三个既有分类，实际目录 `1061 → 1064`。十个官方 daily 页均可达；三项语言榜 +8 / +12 / +9。核 CLI 发行 5.11.4 / schema 26 与主线 Unreleased / schema 27、共享历史和管理账户限制、代理默认关闭但日志开关默认开；pgvector 稳定 0.8.7 与主线未发行 0.9.0、Postgres 下限差异、过滤不足 / strict 排序非完整召回、实际 PostgreSQL 风格许可；AudioCraft PyPI 1.3.0 / 源码 1.4.0a2、旧依赖、MIT 代码 / CC-BY-NC 权重、token 步数非吞吐。X 两搜索登录，Instagram 129K 仅宽泛累计 / musicgen 429；YouTube 两历史教程元数据与 oEmbed 核，66700 / 1248 累计，标题翻译分开，桌面 CC Switch 视频未归 CLI。接续 CLI 副本恢复 / 日志计费，真实向量过滤负载 / 召回 / 恢复，音频环境 / 权重 / 完整试听及当日社媒原帖。保留 AGENTS.md 原修改及既有身份 / 项目键待办；未运行上游、授权账户、迁移同步配置 / 数据库、开代理、调用模型、下载权重 / 制品 / 媒体或完整观看。

- 2026-11-24：新增 `davinci-resolve-mcp`、`GenAI_Agents` 两份七节页；CozyClay 旧 API 转同一 ID，原位更新至 v3.3.0，同步两个既有分类与四平台日报，目录 `1059 → 1061`。官方语言 daily +19 / +8 / +21。核 Resolve v5.4.0 的分析默认写回 / host vision、safe mode 缺省 false、strict 清单文码出入与非 strict 归档失败、granular 不归档、provider 未随包和 legacy 覆盖分母；教程依赖区间 / 非全例 live、离线 fixture 与模拟退款、dry-run 云草稿 / review 上限 / 重跑操作 ID、自定义非商业许可；CozyClay 本地 06:57 发布 / npm 初查 404 后 07:06 就绪、v8 镜头兼容、writer 费用遗漏与托管 2 fps replay。X 作者主页可关联但置顶为另一个仓库，项目搜索登录；Instagram 129K 仅宽泛聚合 / 项目标签 429；YouTube 三条历史元数据 / oEmbed 核，12483 / 500 / 320 累计，标题翻译 / 漂移与版本分开，未完整观看 / 采评论。接续目标 Resolve 写入 / 拒绝 / 归档恢复，教程真实 trace / 审核身份 / mock 请求，CozyClay 工程副本重开 / 账单 / 画面及当日社媒补证。保留 AGENTS.md 原修改及既有身份 / 项目键待办；未运行上游、登录 / 授权、调用模型、创建草稿 / 排程、连接 Resolve、处理上传素材、迁移、改宿主或下载制品 / 媒体。

- 2026-11-23：新增 `DesktopCommanderMCP`、`rig`、`Mooncake` 三个七节指南，四平台日报及三个既有分类；目录 `1056 → 1059`，官方语言 daily +12 / +8 / +6。核 Desktop Commander v0.3.4、Node 22.12 / 旧 Remote 文档差异、默认空目录和 telemetry、护栏 / Remote 会话；Rig v0.47.0、settings 迁移、默认审批 / redaction / budget 关闭、MCP 指南与默认表出入、safe 构建恢复和在途账单；Mooncake 0.3.14 / main、TE / Store / 后端、SLO 分母、KV namespace 和默认关闭 quota admission。X 上游历史原帖 07-02 / README 08-17 日期差异保留，23.5K 为累计 Views；Instagram 项目标签 429；YouTube 三条历史元数据经 oEmbed 核，141450 / 13772 / 3947 累计播放，未完整观看 / 采评论。接续目标客户端权限与撤销、Rig 插件拒绝 / 预算 / 恢复、Mooncake 目标硬件与隔离 / SLO、当日社媒补证。保留 AGENTS.md 和既有身份 / 项目键待办；未安装运行上游、授权登录、调用模型 / 云、改宿主、下载制品 / 媒体或启动服务。

- 2026-11-22：新增 `torchtitan`、`cli-agent-orchestrator`、Python `agentscope` 三个七节指南，四平台日报及两个既有分类导航；实际目录 `1053 → 1056`，官方 Python daily +8 / +14 / +64。核 TorchTitan v0.4.0 / main、recipe 与单卡 debug、批次不变性条件和计算 / 整步分母、导出 / 恢复；CAO v2.5.3 / main 2.5.4、provider 强弱执行、Codex 默认 yolo / profile、委派上限和默认关闭认证 / token 继承；AgentScope v2.0.12 / latest 文档 2.0.13dev、权限 / 本机 backend / reply 预算。X 搜索登录，文档外链账号无项目关联证据而排除；Instagram 仅宽泛聚合 / 标题；YouTube 三条元数据经 oEmbed 核对，106 / 5390 / 30514 累计、9d / 1y / 5mo，未完整观看或采评论。接续目标硬件数值 / 性能 / 恢复、provider 权限与控制面、执行后端与团队费用、社媒原帖和版本对应。保留 AGENTS.md 原修改及 taste-skill / owner-aware 项目键待办；未运行上游、授权、登录、调用模型 / 云、改宿主或下载权重 / 媒体。

- 2026-11-21：新增 `nightshift`、`bend`、`vllm-ascend` 三个七节指南、四平台日报及两个既有分类导航；实际目录 `1050 → 1053`，官方语言 daily +35 / +95 / +7。核 Nightshift v0.37.2、默认 auto-add / 无隔离 / 证据 off 与宿主权限；Bend v2.0.40、laws / kernel / 翻译 / 后端边界、F32 与无 F64；Ascend stable v0.30.0 / RC v0.32.0rc1 / main、软件栈和限定场景回退。X 核作者 09-27 历史原帖与累计互动，不充当今日传播；Instagram 仅宽泛聚合和登录入口；YouTube 核近期 Bend 演讲与历史视频元数据，未完整观看 / 采评论。接续目标宿主运行、规格与后端验证、NPU 精度与修复状态及社媒当日原帖；未运行上游或改宿主配置。已有 taste-skill 身份和 owner-aware 项目键待办保留。

- 2026-11-20：新增 `FreeVideo`、`edgeever`、`splash` 三个七节页，同步三个既有分类与四平台日报，实际目录 `1047 → 1050`；官方 daily +99 / +57 / +61。核 FreeVideo v0.6.5 今日北京时间发布、代码 / 模型许可、Mac 实验性与耗时、插帧及草稿范围；edgeever v2.30.0 附件修复、MCP 权限、AI 直连 / Web 中转、每日自动更新与 migration 回退；splash 1.7.0 同配置作者回放的 decode / 全程 / 首 token 分母、部分回退、默认缓存精度 / 验证行数和认证。X 官网回链账号可读、搜索登录；Instagram 129K 仅宽泛聚合、项目标签 429；YouTube 三条标题 / 作者经 oEmbed 核对，累计播放 661 / 4610 / 12、相对 3w / 10h / 2d，Splash 视频版本 1.6.1 不等于最新 1.7.0，未完整观看。接续目标设备画质、同步 / 附件 / 恢复、数值 / 缓存 / 并发及社媒原帖补证。保留 AGENTS.md 原修改；未安装运行上游、连接知识库、授权、迁移、调用模型 / 云、修改宿主、下载权重 / 制品 / 媒体或部署。

- 2026-11-19：新增 `app-store-compliance`、`sellbird`、`openvino` 三个七节页，同步三类首页与四平台日报，目录 `1044 → 1047`；官方 daily +596 / +358 / +18。核 App Store 2.4.0 未检查 hook 放行、123 / 107 数据与 API 117 / 95 漂移、ORA；Sellbird 0.4.0 改名同 ID、审批 / autopilot、订阅 CLI / 数据出口、loopback token 与 AGPL；OpenVINO 2026.4.1 补丁、设备 / 数值、首 token 后吞吐及遥测。X 两回链账号概况可读、原帖缺口；Instagram 129K 仅宽泛聚合；YouTube Sellbird / OVMS 历史元数据 404 / 11,897 累计、9d / 5mo，未完整观看。taste-skill 旧 owner API 404，无法确认与当前榜单同一身份，旧页不覆盖。接续未检查与真实 hook、发送异常 / CLI 契约、固定设备数值性能和社媒补证。保留 AGENTS.md 原修改，未安装运行上游、扫描用户项目、读取登录材料、调用模型 / 邮箱 / 云、采集联系人、发送邮件、改宿主配置、迁移、下载权重 / 制品 / 媒体或部署。

- 2026-11-18：新增 `agenticos`、`BigMoeOnEdge`、`ai-agent-handbook` 三个七节页，同步三类导航与四平台日报，实际目录 `1041 → 1044`；官方 daily +42 / +46 / +71。AgenticOS 非预发行 v1.82.1 与旧 v1.38.2 部署例分开，核随附 runtime 网络 / 发布授权 / 并发预算与 vault；BigMoeOnEdge v0.44.0 为预发行，核 decode 分母 / 数值容差及发行说明与 API 文档的采样漂移；手册核 1,906 份特定沙龙问卷 / 教学判分 / 仿真与评价 / 黄金集冻结。X 两搜索、Instagram 三入口转登录，不沿用旧计数；YouTube 端侧话题候选元数据 6,970 累计 / 2mo / 11:43，未证仓库对应，AgenticOS 检索缺口保留。接续以上工程验证与社媒原帖补证。保留 AGENTS.md 原修改；未安装运行上游、登录、调用模型 / 云、下载权重 / 制品 / 媒体、部署、上传文档、做隔离 / 数值 / 性能实验或完整观看。

- 2026-11-17：新增 `Claude-BugHunter`、`paper-orchestra`、`whisper` 三个七节页，原位刷新 `stitch-skills`；四平台日报与四类导航同步，实际目录 `1038 → 1041`。官方 daily 新项 +1,057 / +306 / +123，刷新 +540。X 核 OpenAI 11-16 科研研究原帖 / oEmbed，253.8K 累计 Views；官网区分 1,819 人使用分析 / 251 人自报问卷，不建立因果与本轮项目关联。Instagram 129K 仅宽泛聚合、同名候选无帖子、官方账号登录 429；YouTube 第三方 PaperOrchestra / Whisper 元数据分别 46 / 167,916 累计、1d / 4y，不算日增。接续：BugHunter 双许可 / 83 与 82 漂移 / 范围 / 历史 paired eval；论文输出覆盖 / 引用匹配分母 / exec / 日志密钥；Whisper 版本与 turbo / 模型卡漂移 / CER / 回听；Stitch 浏览器采集 / 云写入 / 有限 validator。保留 AGENTS.md 原修改，未安装运行上游、扫描目标、调用模型或检索 API、下载权重 / 媒体、生成论文图、转写、登录、上传或完整观看。

- 2026-11-16：新增 `ggml`、`ai-infra-book`、`assistant-ui` 三个七节页，原位刷新 `univer` 至 1.5.0；四平台日报与四类导航同步，实际目录 `1035 → 1038`。官方 daily 日增新项 +53 / +151 / +92，刷新 +1,041。X 核 Univer 11-09 原帖 / oEmbed，204K 累计 Views；Instagram 129K 聚合 / 标签登录 429；YouTube 上游频道旧演示 370 / 5mo / 3:32 与短演示 oEmbed 已核，后者日期 / 播放量缺口保留。接续：GGML 1.0 API / RPC / 数值性能；书稿静态 / 实跑与历史编号、LFS 指针；assistant-ui 在线 guide / toolkit / Cloud workspace 与 retention；Univer Worker / native / chart schema / 保存草稿 / 商业额度。书稿递归树 Transport closed 后改根树与固定文件抽样，未审计整书。保留 AGENTS.md 原修改；未安装运行上游、调用模型或 Cloud、下载权重 / LFS / 媒体、迁移、部署或完整观看。

- 2026-11-15：新增 `claude-trading-skills`、`SkillEvaluator`、`ag-ui` 三个七节页，同步四平台日报与三个既有分类，实际目录 `1032 → 1035`。官方 daily 日增 +556 / +168 / +9。X 回链账号两原帖 / oEmbed 匹配：2025-05-12 AG-UI 首发 317.4K Views、11-14 OpenBot Routines 986 Views，分开历史与近期；Instagram 聚合 / 登录缺口；YouTube 官方直播及维护方 1.0 视频累计 6,918 / 5,057，相对 1mo，元数据非完整观看。接续：评测静态 / 激活 / 配对与 CI advisory、失败分母和预算；交易权威 YAML / 无 key 数据 / 宿主账户 / 无 release 与维护者自动化；AG-UI 中断覆盖 / state / 包版本 / 服务端授权与幂等；OpenBot 排程仅宣传观察。保留 AGENTS.md 原修改；未安装运行上游、调用模型 / 行情、连接账户、交易、启用维护排程、部署或完整观看。

- 2026-11-14 07 时段续更：在同日日报补充 `Veyra-NRVideo`、`locally-uncensored` 两个七节页与两个既有分类，实际目录 `1030 → 1032`；不重复凌晨三新一更。官方 daily +245 / +154。X 两搜索转登录，Instagram aiagents 129K 聚合 / aivideo 429；YouTube Veyra 第三方 GTA5 演示列表与 oEmbed 一致，699 累计 / 11d / 4:43，未核当日增量、未完整观看。接续：Veyra 软件帧节奏改善与延迟增加、实卡 / 组合许可 / 发行身份；LU 目录约束与宿主 shell、MCP override、Cloud 出口、聊天备份恢复、首装 / 更新签名及平台验收。保留 AGENTS.md 原修改；未安装运行上游、下载模型 / 发行包、登录、串流、恢复或做性能 / 权限 / 签名实验。

- 2026-11-14：新增 `Hy-MT2`、`ffmpeg-skill`、`avenoxbeyin` 三个七节页，原位刷新 `open-code-review`（1.11.7 → 1.13.9）；同步四平台日报与四类导航，实际目录 `1027 → 1030`。官方 daily 日增新项 +49 / +224 / +46，刷新 +206。X 搜索 / 作者账号 403，以 11-04 官方工程博客作明确标注的历史背景；Instagram 主题聚合 129K 仅宽泛话题、翻译标签限流；YouTube 两第三方历史视频列表 / oEmbed 一致，累计 775 / 212，相对 5mo / 8d，无每日增量。接续：Hy STQ PR 未合并 / 模型与数据双许可 / judge 与缺失分母；FFmpeg 3.x / MCP 全工具可调用 / 采样与帧 / 完整视听；记忆词法召回 / Desktop hook / global bridge / 本机 Web；OCR coverage / tools / provider-delegate / raw 日志。未把当前快照回填为 11-13；保留 AGENTS.md 原修改和 owner-aware 待办。未安装运行上游、调用模型、下载权重、处理媒体、改 hooks、启动服务、发评论或做权限性能实验。

- 2026-11-12：新增 `improve`、`modern-web-guidance-src`、`LoopForge`、`rag-from-scratch` 四个七节页，按同 ID 原位刷新 `OpenSandbox`；同步四平台日报与四类导航，目录 `1023 → 1027`。官方 daily 日增新项 +333 / +133 / +76 / +164，刷新 +88。X 官网回链核 Chrome 11-10 / 11-11 两原帖及 oEmbed，Views 136.5K / 9,229；Instagram 主题聚合 / 登录限流缺口；YouTube 官方 Chrome / RAG 列表与 oEmbed 绑定，累计 14,139 / 约 270K，相对 1d / 2y，不算每日增长。接续：计划漂移与总费用；Chrome 默认遥测 / 分发 / 双许可 / Baseline；LoopForge 注册 / 可信团队 / Docker 控制面 / Local 与迁移；OpenSandbox 稳定-RC / 包 / 签名缺口 / Vault / warm 成功分母；RAG tracing / 历史依赖 / prompt / 根许可。保留 AGENTS.md 原修改及 owner-aware 同名键待办；未安装执行上游、登录、调用模型、启动沙箱、验签、跑隔离性能或完整观看。

- 2026-11-11：新增 `sure`、`ohmygame`、`pocketpal-ai`、`ooosplat` 四个七节页，原位刷新 `claude-quickstarts`；同步四平台日报与四类导航，实际目录 `1019 → 1023`。官方 daily 日增新项依次 +184 / +201 / +50 / +38，刷新 +530。X 搜索 403 / 登录，Instagram pocketpal / gaussiansplatting 仅同名或宽泛聚合（58K / 32K，不归项目）；YouTube 两第三方历史视频列表 / oEmbed 一致，累计 294 / 6,956、相对 3w / 5mo，OhMyGame 搜索 500，无当日互动增量。接续：Sure 稳定 / alpha、AI 双流 / MCP read_write / 观测内容 / 恢复；OhMyGame 原生插件 / CLI 默认权限 / 开环试玩；PocketPal API POC / Plus / LAN 与 key；OOOSplat 默认统计 / 本地 MCP 共享 / macOS 哈希 / 几何尺度；Quickstarts Wiki 并发覆盖与混合语料 / 成本、Daily Brief 预算暂停和 Slack 写范围。skills 同名及 AGENTS.md 原修改保留；未运行上游、登录、调用模型、连接财务数据、重建、试玩或发布。

- 2026-11-10：新增 `mujoco`、`ha-mcp`、`CompanyOS`、`GeoLibre` 四个七节页，原位更新 `VoxCPM` 并补齐首页入口；四平台日报与四类导航同步，目录 `1015 → 1019`。官方日增新项依次 +579 / +31 / +27 / +66，刷新 +423。X 核 CompanyOS 11-06 / 11-07 原帖及 oEmbed，Views 91.5K / 1,812；Instagram 同名候选登录 / 主题聚合缺口；YouTube GeoLibre旧教程 / 3.7演示和MuJoCo第三方周刊列表及oEmbed一致，累计31,732 / 2,784 / 26，相对4mo / 1d / 1d，无每日增量。接续：MuJoCo 4.0.0数值回归与迁移；HA管理员token / readonly连接 / OIDC共享身份；CompanyOS worker自合并 / secret默认共享 / ELv2与白标；GeoLibre CRS / MCP根 / 多出口和部署策略；VoxCPM2版本 / Python范围 / 网络监听 / 后端与完整听评。skills同名问题及AGENTS.md原修改保留；未运行上游、登录、部署、操作设备、处理GIS、下载权重或试听。

- 2026-11-09：新增 `niubigeo`、`google-colab-cli`、`txtai`、`mini-swe-agent`、`Agentero` 五个七节页，原位刷新 `billion-context` 到 0.1.213 / 当前文档；同步四平台日报及四类导航，实际目录 `1010 → 1015`。官方日增依次 +1307 / +139 / +57 / +84 / +175，刷新 +460。X 官网回链核 NiubiGEO 09-09 推广与 mini 2025-11-19 测评及作者纠正，Views 26.6K / 49.3K；Instagram 同名身份未证 / 登录及主题聚合缺口；YouTube Colab 第三方 / txtai 上游教程列表与 oEmbed 一致，累计 1,157 / 247，相对 4mo / 10mo，无每日增量。接续：GEO 成功分母 / 独立采样与旧镜像标签；Colab ADC-keyring / runtime token / 静默超时 / 制品清理；txtai API / safeopen / MCP；mini local / 配置替换 / 预算和轨迹；Agentero provider 默认文档差异 / Catalog / 本机记录与遥测；billion 宿主接入 / 真实命中 / 独立 advisory。保留 skills 同名问题及 AGENTS.md 原修改；未运行上游、登录、下载模型 / 媒体、分配云资源、迁移资料、安装代理 / CA 或做隔离 / 性能验收。

- 2026-11-08：新增 `astryx`、`nvke`、`AutoRAG`、`gemini-api-cli`、`MNN` 五个七节页，原位刷新 `agent-browser`（0.36 → 稳定 0.41.2 / 当前文档），同步四平台日报和四类导航；实际目录 `1005 → 1010`。官方日增新项依次 +185 / +125 / +40 / +16 / +26，刷新项 +180。Astryx 官网回链核 X 10-27 / 10-21 历史帖和 oEmbed，明确 Views 721 / 1,650；Instagram 官方回链账号转登录、主题转聚合；YouTube 第三方 Astryx / Vercel 组合演示列表与 oEmbed 一致，累计 69,876 / 643、相对 3mo / 4d，无当日增量。接续：Astryx scoped 包 / 版本 / init / 无障碍；NVKE 预览 HTTP / auth / 全端点权力 / provider 口径与恢复；AutoRAG legacy / 入口 full / decision model / 模型出口；Gemini dry-run / keychain-YAML / 远端任务状态；MNN 数值 / 后端 / 条件性速度；浏览器 0.41 迁移 / session / allowlist。skills 同名问题保留；保留 AGENTS.md 原修改，未运行上游、登录连接、付费请求、下载模型 / 媒体、建集群、改用户文件或做性能 / 隔离实验。

- 2026-11-07：新增 `pipeshub-ai`、`cross-platform-llm-client`、`TensorRT-LLM`、`llm-zoomcamp` 四个七节页，原位更新 `superset`（Paradev 同 ID 更名 / 当前 MIT）与 `security-audit-skill`，同步四平台日报和六类导航；实际目录 `1001 → 1005`。新项官方日增依次 +76 / +137 / +10 / +31，刷新项 +62 / +2,524。X 核 DataTalksClub 11-06 两原帖及 oEmbed，明确 Views 146 / 304；Instagram 登录 / 聚合缺口；YouTube 开课视频累计 22,463 / 4mo 与 PipesHub 演示 oEmbed 可核，环境视频仅列表 8,383 / 5mo、oEmbed 401。接续：Paradev setup / relay / 删除；PipesHub v1 身份与撤权 / 双固定 / telemetry；PrivateLM 平台 / 集群 / Crashlytics / Hive；TRT rc3 已知错误 / main rc4 / 许可；课程当期入口 / Python / 合成题；安全技能真实 sandbox / 三态 / 覆盖与预算。skills 同名问题保留；AGENTS.md 原修改不入提交，未安装运行上游、下载模型、调用付费 API、登录连接或执行权限 / 漏洞 / GPU 实验。

- 2026-11-06：新增 `switch`、`gemini-skills`、`figma-console-mcp`、`dsh-memory-evolve`、`video2x` 五个七节页，原位刷新 `VibeVoice` 与四平台日报；复用四类，实际目录 `996 → 1001`。官方日增依次 +215 / +12 / +242 / +32 / +51，VibeVoice +214。X 官网回链核 Switch 08-26 / 10-16 / 10-28 历史帖及 oEmbed，无可靠互动量；Instagram 同名身份未证与登录 / 聚合缺口；YouTube Video2X 回链 / 第三方、Figma 教程累计 60,649 / 793 / 4,388，相对 6y / 3w / 9mo，oEmbed 一致。接续：Switch room / provider 权限、稳定包 / dev 包、分层遥测与 Commons Clause；Gemini 凭据 / 云存储及视频 30 / 40 秒差异；Figma PAT / 当前文件 / 云配对与检查覆盖；DSH 主 / 子写入门控、默认关闭同步与公开远端；视频伪影 / GPU 和语音模型 / 语言 / 200–300 ms 条件。skills 同名问题保留；保留 AGENTS.md 原修改，未安装运行上游、下载模型、API 调用、登录写入、同步记忆或处理媒体。

- 2026-11-05：新增 `kimi-k3-in-c`、`Horizon`、`open-duet`、`remote-mic-app` 四个七节页，原位刷新 `auto-ontology` 和四平台日报；复用四类，实际目录 `992 → 996`。官方日增新项依次 +351 / +121 / +105 / +78，Auto Ontology +2,053。X 官网回链核 SayAll 11-02 回复与 10-08 第三方原帖，无可靠互动增量；Instagram 同名身份未证、登录 / 429 与主题聚合；YouTube Open Duet 回链 / 第三方累计 324 / 6,707、相对 2d / 12d，oEmbed 一致。接续：Kimi 约 1.7 TB 存储、RSS / I/O / 124 CPU 条件及上游 128 GB 措辞冲突；Auto Ontology 3001 / 3002 私网与用户身份；Horizon 原始来源、错并与派生摘要；Open Duet 桌面账号、审批 / 设备 scope 和手机文档冲突；SayAll 稳定包 / 主线候选、真实语音与只读撤销。skills 同名问题保留；AGENTS.md 原修改不纳入提交，未安装运行上游、下载权重、登录采集、调用模型或操作外部服务。

- 2026-11-04：新增 `ai-goofish-monitor`、`sandcastle`、`nature-skills`、`SimpleEnglish`、`jan` 五个七节页，原位刷新 `worktrunk` 与四平台日报；复用四类，实际目录 `987 → 992`。官方日增依次 +204 / +28 / +167 / +50 / +70，Worktrunk +437。X 核 Jan 10-19 / 10-14 历史宣传原帖，无互动量；Instagram 同名身份未证、登录 / 429 和主题聚合缺口；YouTube Worktrunk 回链与第三方视频累计 74,480 / 37,302、相对 8mo / 3d，oEmbed 一致。接续：闲鱼后端认证、cookie、SQLite / latest 镜像一致性；Sandcastle 原生网络 / Keychain / key 与分支默认；Worktrunk stdin 迁移、hook 批准和默认暂存；科研技能共享包、来源及完整产物；英文技能旧版格式指标与新版读者测试；Jan API / Shell / 云与分层统计。skills / herdr 同名或 owner 沿革未覆盖；保留 AGENTS.md 原修改，未安装运行上游、采集登录、调用模型或创建 sandbox。

- 2026-11-03：新增 `doop`、`mlx`、`Portable-Local-Studio`、`nn-zero-to-hero` 四个七节页，原位刷新 `agent-desktop` 与 `scrapling` 及四平台日报；复用六类，实际目录 `983 → 987`。官方 daily 日增依次 +162 / +19 / +75 / +45，刷新项 +2,243 / +858。agent-desktop 旧 API 指向与 Vercel 相同 ID 1161958643，已闭合迁移；Scrapling 更新 0.5 接口与 HTTP MCP 默认认证。X 核 Scrapling 11-02 / 11-01 技巧原帖，无互动量；Instagram 同名未证身份账号转登录、主题转聚合；YouTube 两个上游回链历史视频累计 40,286 / 8,182,964，相对 3mo / 3y，oEmbed 一致。接续：桌面 OS / 应用契约和私密日志；采集迁移 / 凭据 / 跨运行去重；Doop Cloud 功能、key 权限和真实导出；MLX dtype / 后端 / 求值计时；Portable 下载身份 / 模型许可 / 断网与搜索；课程逐课依赖 / 梯度。skills / OmniRoute 同名或 owner 沿革未覆盖；保留 AGENTS.md 原修改，未安装运行上游、操作桌面、接入 MCP、下载权重或调用模型。

- 2026-11-02：新增 `FreeToken`、`kornia`、`ai-engineering-hub`、`serena`、`moonshine`、`LiteRT-LM` 六个七节页，原位纠正 `Kronos` 的 K 线输入 / token 机制并补齐首页入口及四平台日报；复用五类，实际目录 `977 → 983`。官方日增依次 +232 / +88 / +573 / +57 / +27 / +9，Kronos +611。X 核 Kornia 10-21 / 10-24 历史原帖，无可靠互动字段；Instagram 登录 / 聚合缺口；YouTube FreeToken 第三方、Serena 与 Moonshine 上游回链视频列表累计 331,831 / 38,171 / 1,107，相对 2mo / 6mo / 8mo，oEmbed 一致，无当日增量。接续：FreeToken 硬件 / wheel / 双控制面与 provider 写入；Kornia 坐标 / dtype / device；教程单目录依赖 / 云评估；Serena 后端 / REPL 权限 / GPL-MIT；Moonshine 模型 / CER-WER / 许可 / 首次下载；LiteRT SDK / C API / 模型后端；Kronos 默认时间区间交叠需追样本构造、purge 和独立评估，尚未定性泄漏。同名候选未覆盖，保留 AGENTS.md 原修改；未安装运行上游、采音、调用模型或回测。

- 2026-11-01：新增 `agent-sprite-forge`、`pr-agent`、`a2ui`、`anarlog`、`sherpa-onnx` 五个七节页，原位刷新 3 月 `lightpanda-browser` 与四平台日报；复用四类，实际目录 `972 → 977`。官方 daily 日增依次 +51 / +118 / +14 / +45 / +26，Lightpanda +929。X 核 10-31 本地 Agent 单任务演示与 Anarlog 10-13 历史宣传帖；Instagram 两个 popular 聚合缺口；YouTube 两条第三方视频列表累计 10 / 27,671、相对 4h / 6mo，另核 Sherpa 回链视频 oEmbed，无当日互动增量。接续：Sprite API live / QC / 预算 / 引擎导入；PR-Agent 默认发布 / diff 覆盖 / 宿主配置；A2UI 协议与组件版本 / catalog / 业务授权；Anarlog 双模型 / 默认统计 / 云数据流 / 临时音频与恢复；Sherpa 模型许可 / 后端 / WER；Lightpanda nightly / release / MCP 来源校验与认证 / telemetry / 同条件基准。同名候选未覆盖，保留 AGENTS.md 原修改；未安装运行上游或调用模型。

- 2026-10-31：新增 `deepagents`、`KiroCrew`、`Orkas`、`mesh-llm`、`nixl`、`RAG_Techniques` 六个七节页，原位刷新 `claude-mem` 及四平台日报；复用六类，实际目录 `966 → 972`。官方日增 +60 / +19 / +1,000 / +37 / +2 / +73，Claude-mem +1,145。X 核作者 10-30 赞助解析帖和 Claude-mem 10-29 功能帖，Instagram 登录 / 聚合缺口，YouTube 两历史视频列表累计约 1.9K / 292 及 oEmbed 一致，无当日互动增量。接续：Deep Agents 状态 / 宿主 shell；Kiro 平台隔离、凭证、日心跳及主线 0.12 / 发行 0.11；Orkas CLI 策略 / 云出口 / 后台学习 / 成品；Mesh token 与准入、analytics；NIXL descriptor pickle / buffer 生命周期 / KV 流量；RAG 非商用许可 / 赞助 / OCR 4 与帖文 4.1 / live-cache；Claude-mem 默认遥测 / observer / sync / 日志及 Apache 商业边界。同名与迁移候选未覆盖，保留 AGENTS.md 原修改；未安装运行上游或调用模型。

- 2026-10-30：新增 `OpenMausBot`、`AiSOC`、`QwenPaw`、`Concat`、`infinity`、`cuda-rust` 六个七节页，刷新 3 月 `impeccable` 原页及四平台日报；复用六类，实际目录 `960 → 966`。官方日增依次 +1,190 / +318 / +116 / +262 / +162 / +32，Impeccable +2,881。X 核 AgentScope 2026-09-09 历史帖；Instagram 官网第三方回链转登录、主题转聚合；YouTube 两条第三方视频列表 / oEmbed 一致，CLI Stack 相对 2h / 累计 7、Julian Goldie SEO 相对 2mo / 累计 15,231，无当日互动增量或胜负结论。接续：OpenMausBot job / 权限 / 明文 key / Cloud analytics 与 enterprise；AiSOC 旧审计版本漂移 / 真实回放；QwenPaw 主线日活遥测 / opt-out / 用户隔离 / Office 技能独立条款；Concat auto / window / headless / 工程与导出；Infinity FIFO / 持久化 / 外部幂等；CUDA Rust SIMT / Tile IR / 数值与兼容；Impeccable hook / catalog / 渲染与视觉验收。同名 openbot / ax 不覆盖，保留 AGENTS.md 原修改；未安装运行上游或调用模型。

- 2026-10-29：新增 `see-through`、`oh-my-claudecode`、`n8n`、`upscayl`、`seekdb`、`prompt-eng-interactive-tutorial` 六个七节页，刷新 `ai-design-skills` 原页与四平台日报；复用五类，实际目录 `954 → 960`。官方日增依次 +78 / +35 / +147 / +59 / +6 / +94，设计技能 +1,938。X 核 Upscayl 2025-10-10 历史 Cloud 帖，Instagram n8n 账号转登录、主题转聚合；YouTube 官方两视频累计约 5.4K / 19K、相对 8d，并披露首视频标题不一致，无今日传播结论。接续：PSD 与绑骨；OMC 两轨安装 / 自动批准 / 共享权限；n8n 许可 / 遥测 / 幂等；Upscayl 主线统计开关与发行包差异；seekdb runtime / 索引 / 数据分叉；教程旧模型 / key 持久化 / 分目录许可；设计规则裁剪 / 事实与可访问性。保留 AGENTS.md 用户修改；未安装运行上游或调用模型。

- 2026-10-28：新增 `AutoSwarm`、`auto-ontology`、`remotion`、`call.md`、`mcp-grafana`、`micrograd` 六个七节页，刷新 `DeepTutor` 原页及四平台日报；复用五类，实际目录 `948 → 954`。官方 daily 日增依次 +41 / +75 / +417 / +86 / +10 / +102，DeepTutor +1,587。X 核上游账号入口，Instagram 账号转登录 / 429、主题转聚合，YouTube 两官方历史视频列表累计约 15K / 4.2K、相对 7mo，oEmbed 核标题与作者，无当日传播结论。接续：AutoSwarm 原生能力 / dev 与历史架构；Auto Ontology Vault 回退 / SQL 权限；Remotion 特殊许可 / 成片；Call.md 云处理 / 自动工具 / 缺许可文本；Grafana MCP 双层认证 / 写工具 / 默认统计 / 查询成本；micrograd 梯度；DeepTutor 全局状态 / sandbox / 教学效果。保留 AGENTS.md 用户修改，未运行上游或调用模型。

- 2026-10-27：新增 `skill-recorder`、`harnessrouter`、`huashu-design`、`microduck`、`postiz-app`、`obsidian-second-brain` 六个七节页，刷新 `SkillSpector` 原页及四平台日报；复用五类，实际目录 `942 → 948`。官方 daily 增星依次 +257 / +95 / +409 / +844 / +146 / +35，SkillSpector +203。两轮检索未得当日社媒原帖；X 从 Postiz 官网核两条历史 oEmbed，YouTube 两个主视频累计 20,796 / 79,133 及 2026-06-04 / 2026-01-19，Instagram 两聚合入口，无日增或争议强度结论。接续：录制采集 / 云分析与按进程隐私确认；HarnessRouter 共享容器和密钥层；设计导出路线 / 母版；Microduck 模拟 / 真机与 manifest；Postiz token 模型 / 示例部署；知识库并发 / 恢复；SkillSpector 完整性和联网。保留 AGENTS.md 用户修改，未运行上游或产生产品外部写入。

- 2026-10-26：新增 `thinkrail`、`kandev`、`llama-swap`、`diy-llm`、`MAPIE` 五个七节页，刷新 `tuios` 原页及四平台日报；复用三类，实际目录 `937 → 942`。官方 daily 日增星依次 +52 / +4 / +12 / +66 / +13，TUIOS +197。两轮外部检索未取得可用当日原帖；YouTube 原生搜索和 oEmbed 核两第三方视频，累计 26,332 / 50,331、相对 2d，并记录标题不一致；Instagram 两聚合落点，X 保留 TUIOS 无账号声明和搜索缺口。接续：TUIOS ≤0.10.1 权限公告与 0.11.0 修复 / daemon 重启，未复现补丁；ThinkRail basic / additional 遥测区别；Kandev 默认认证关闭与 Office 实验状态；llama-swap 默认认证 / 捕获 / MCP；diy-llm 随机数据回退、年份 / 数据集与许可差异；MAPIE 依赖文档漂移和边际覆盖前提。保留 AGENTS.md 用户修改，未安装运行上游或调用模型。

- 2026-10-25：新增 `hallmark`、`cindy`、`agentskills`、`sandbox-runtime`、`langfuse`、`infinite-canvas`、`SenseNova-Skills` 七个七节页与四平台日报，复用五类，实际目录 `930 → 937`。官方 daily 日增星依次 +570 / +471 / +64 / +592 / +45 / +549 / +26。两轮检索未取得可用当日项目社媒原帖；X 核 Langfuse 上游账号，Instagram 两个主题重定向，YouTube 核官方两视频标题 / 作者及累计 8.9K / 868、相对 1mo / 2mo，未作日增或争议统计。接续：Hallmark 审美与功能验收；Cindy 官方服务、二进制与统计条件；Agent Skills 格式 / 宿主授权区别；srt 默认读取和弱化选项；Langfuse OSS / EE 遥测与许可；无限画布页面内插件权限、token / Origin 和旧数据；SenseNova .env 写入及 PPT 编辑性。同名 knowledge-work-plugins、herdr、agents 待身份核对，未覆盖既有页。保留 AGENTS.md 用户修改；未安装运行上游或调用模型。

- 2026-10-24：新增 `promptfoo`、`ds-harness-remote`、`hex`、`onnxruntime`、`tiny-engineer`、`happy-llm`、`chops`、`courses` 八个七节页及四平台日报，复用六类，实际目录 `922 → 930`。官方 daily 日增星依次 +68 / +331 / +28 / +7 / +24 / +18 / +34 / +7。社媒定向搜索未取可用当日原帖；X 核 Chops 作者账号，Instagram 两个主题页重定向，YouTube 上游固定 Tiny Engineer 视频核 oEmbed 标题 / 作者，观看页未取得日期 / 播放量。接续：Promptfoo 红队生成 / 遥测关闭事件静态路径；Remote 默认终端与 E2EE 文档范围差异；HEX 历史 / 云改写；ORT 1DS / ETW 与主线版本；Tiny Engineer LAN 默认认证 / 软硬件许可；Happy-LLM 远端 RL 和 ReTool 隔离；Chops SSH 首次身份 / FSL；courses 历史模型与 CC BY-NC。OpenHands 旧 owner 与同名插件集合须按身份后续核对，未覆盖既有页。保留 AGENTS.md 用户修改；未安装运行上游或调用模型。

- 2026-10-23：新增 `genoffice`、`dsh-context`、`OpenBot`、`litellm`、`onyx`、`FluidAudio`，按同一 repository ID 刷新 Graphify 原页；七个七节页、四平台日报，复用六类，总数按目录核为 `922`。官方 daily 增星依次 +191 / +321 / +89 / +101 / +201 / +17，Graphify +1,407。社媒搜索未取可用当日原帖；X 固定帖为 2025-10-13，Instagram 为主题聚合，YouTube 三条固定元数据与两条历史日期 / 累计播放已核，无当日传播结论。接续：GenOffice 默认统计 / 格式保真；dsh-context 计量与提示注入；OpenBot 单用户、自动学习 / 桌面遥测；LiteLLM 主线版本和 enterprise 许可路径漂移；Onyx CE / EE 权限同步；FluidAudio 下载、traits 与模型边界；Graphify backend / 查询日志 / CLI 与 MCP。保留原 AGENTS.md 用户修改，未安装运行上游。

- 2026-10-22：新增 `dsh-im`、`dsh-pocket`、`CozyClay`、`eino`、`uzu`、`FlashMLA`、`sam2`、`Biscotti` 七节页与四平台日报，复用五类，实际目录 `916`。官方语言榜日增星依次约 +49 / +189 / +29 / +13 / +15 / +42 / +10 / +49。search-layer 为空；X 三个来源映射账号可达，Instagram 两次登录重定向，YouTube 官方频道三条累计约数 / 相对时间与 oEmbed 标题作者已核，不作今日增量或社群争议统计。接续：IM 默认群归档 / 无逐群开关 / 已有文件回传；Pocket PIN / 代理宿主权限；CozyClay 官方制品遥测与 AGPL；Eino 默认工具并行及恢复副作用；uzu 平台下限 / 云模型；FlashMLA 移除 Hopper 与旧 KV 格式；SAM 2024 发布 / 编译差异；Biscotti 预发行 / 本机 MCP / 竞争许可。保留原 AGENTS.md 修改，未安装运行上游。

- 2026-10-21：新增 `dsh-pet`、`Scrapegraph-ai`、`copilot-cli`、`cc-skills-golang`、`gepa`、`Qwen3-VL`、`dinov3`、`udlbook` 七节页与四平台日报，复用七类导航，实际目录 `908`。官方 daily 增星依次约 +505 / +57 / +10 / +10 / +24 / +9 / +12 / +16。search-layer 为空，Web 社媒搜索未取可用当日原帖；X 三账号与一历史帖入口、Instagram 两次 popular、YouTube 两条固定元数据均标边界。接续：ScrapeGraphAI README 与内容遥测差异及关闭开关；Copilot 专有许可 / 自动授权 / 可选 sandbox；桌宠素材禁商用 / 独立 AI 默认关；Go 技能安装目标与作者评估；GEPA 独立测试 / 费用 / main 与 Release；Qwen 2025 日期与模型卡依赖漂移；DINOv3 自定义许可；UDL 正文 / notebooks 分层。保留原有 AGENTS.md 修改，未安装运行项目。

- 2026-10-20：新增 `claude-code-action`、`crm`、`itsaplan`、`smg`、`Codync`、`Fabric`、`os-taxonomy`、`generative-ai-for-beginners` 七节页与四平台日报，复用六类导航，实际目录 `900`。官方当日增星约 +10 / +54 / +112 / +8 / +49 / +27 / +301 / +72（按上述项目顺序）；累计 / Release 时间见日报。search-layer 为空，Web 未取得可用的当日社媒原帖，采用官方榜单 / API / 固定文件；X 三个有效身份入口及一项 404、Instagram 两次 popular、YouTube 三条固定元数据均标明边界，未填当日互动量。核 repository ID 确认 Headroom / Graphify owner 迁移并去重。接续：Action bot allowlist / PR secrets；CRM 空白字段证据写入与沙箱 / 遥测；Itsaplan 各 CLI 审批和默认遥测；SMG 默认监听 / 认证；Codync 完全信任配对设备；Fabric REST 当前 key / loopback guard；Marble 生成教学建议 / 多层许可及课程 provider 漂移。保留原有 AGENTS.md 修改，未安装运行项目。

- 2026-10-19：新增 `llm-course`、`ASPIRE`、`otari`、`claude-quickstarts`、`lazyskills`、`open-computer-use`、`cli`、`ComfyUI` 七节页与四平台日报，复用五类导航，实际目录 `892`。官方当日增星依次约 +81 / +99 / +46 / +453 / +107 / +29 / +51 / +155。search-layer 与社媒定向搜索为空，转官方榜单 / API / 文件；X 5 个身份入口、Instagram 官网回链 / login / popular、YouTube 3 条固定元数据与 Comfy 频道均标明边界，没有项目级当日互动量。接续：Otari v0.28 provider 配置迁移、预算与 key / trace；ASPIRE saved / seeded 与模拟 / 实体证据；Open Computer Use JS 权限、无 session approval 和 Locked Use 未闭环；gws 非正式支持、scope / Discovery / 可选清洗；ComfyUI offline 与自定义节点 / 版本差异；LazySkills 恢复与抽贴纸传播；学习材料依赖和费用。保留原有 AGENTS.md 修改，未安装运行项目。

- 2026-10-18：新增 `BMAD-METHOD`、`social-media-research-skills`、`rakazo`、`PilotDeck`、`OpenBitFun`、`Ghostex`、`Bonsai-demo`、`Hands-On-Large-Language-Models` 七节项目页及四平台日报；复用六类导航，实际项目数 `884`。官方语言榜当日增星依次约 +41 / +140 / +146 / +60 / +151 / +63 / +16 / +128。search-layer 三查询为空，以官方 Trending / API、README、许可与运行时来源补证。X 4 个身份入口、Instagram popular / login、YouTube Ghostex 固定视频标题 / 作者及 2 个频道均标明边界，没有项目级当日互动量。接续重点：BMad v6 稳定与 v7 alpha；Ghostex 默认写 CLI trusted-folder 状态；OpenBitFun 迁移及官方 Relay 文档与首页漂移；Rakazo Team 共享 OS / 工作区；PilotDeck UI auth / 端口与权限；Bonsai packing / 后端 / 总内存；教材旧依赖与 notebook 云调用。保留原有 AGENTS.md 修改，未安装运行项目。

- 2026-10-17：新增 `pstack-claude`、`artemis`、`superdesign`、`stitch-skills`、`picoclaw`、`scion`、`firstmate`、`NeuralNote` 七节项目页与四平台日报；沿用 Agent、前端、个人基础设施、多模态四类，总数按目录核验为 `876`。官方语言榜当日增星约 +501 / +221 / +59 / +11 / +49 / +49 / +62 / +33，累计与版本见日报。search-layer 三查询为空，以官方 Trending / API 和上游正文补证；X 4 个身份入口、Instagram popular / login / 429、YouTube 3 条固定视频元数据均明确边界，未取得当日项目互动量。重点接续：Superdesign 原扩展已停止积极维护且混合许可；PicoClaw 文档远程 exec 默认 false 与 main true 冲突、顶层 guard 不递归审查子进程；ARTEMIS 无账号 console 与作者 benchmark；Stitch 实际文件上传；Scion run-scope observe；Firstmate Calm 不删除上下文、Codex App backend blocked；NeuralNote 权重仅非商业。保留现有 AGENTS.md 用户修改，未安装运行项目。

- 2026-10-16：新增 `phone-harness`、`mcp-for-blender`、`HeliosGen`、`koharu`、`tokenspeed`、`dynamo`、`livekit`、`beads` 项目页与当日日报，沿用现有四类分类；按目录重算总数 `868`，修正首页最新日报入口。官方 Trending 增星依次约 +203 / +141 / +426 / +100 / +25 / +13 / +22 / +25；累计数据与版本详见日报。全文映射识别 OpenResearch 旧目录，未重复建档。search-layer 三查询为空，以官方 Trending / API 和上游文档、配置、隐私 / 遥测 / 上传源码补证；X 5 个身份入口、Instagram 登录限制、YouTube 2 条固定视频元数据与上游频道均保留证据等级，不虚构当日互动量。关键接续：Phone Harness 默认遥测可含 task / output；Blender 任意 Python 与 usage / content 两层遥测；HeliosGen 远端媒体上传、README-only MIT 与 Mac-only 未签名制品；Koharu hosted provider / Sentry；TokenSpeed 高权限 runner 与 nightly；Dynamo 可信内网；LiveKit dev key；Beads main / stable 文档漂移、Dolt metrics 和迁移 / 恢复。未安装运行上述项目。

- 2026-10-15：新增 `reversa`、`slashdocs`、`agentmesh`、`jadx-ai-mcp`、`jetbrains-cc-gui`、`android-reverse-engineering-skill`、`azure-skills` 项目说明与当日热点日报。七者在官方 GitHub JavaScript、Go、Java、Shell Trending 抓取时依次约为 +15、+42、+44、+6、+22、+40、+3 当日 stars；REST API 快照分别为 1,745/440/24（MIT，无 GitHub Release，API 最新 tag `v1.2.57`、manifest `1.3.4`）、286/36/39（MIT，`v0.2.1`）、1,060/173/29（Apache-2.0，`v0.1.0-rc.10`）、2,896/269/8（Apache-2.0，`V6.4.1`）、6,999/676/528（MIT，`v0.5.9`）、8,139/919/10（Apache-2.0，Release `v1.1.0`、tag `v1.7.0`）和 1,570/257/8（MIT，`v1.2.92`；均为 stars/forks/open issues）。首页总数重算至 `860`。`search-layer` 三组查询均返回 0 条，研究透明降级到官方 Trending、认证 API 与上游安全 / 隐私 / 配置 / manifest / Release / LICENSE；X 记录五个上游账号和两个登录受限搜索，Instagram 品牌 / 主题入口均重定向 login，YouTube oEmbed 核验一条 Azure Skills 第三方视频并保留 Sandeco 上游频道和动态搜索入口，不使用互动量排行。后续优先以脱敏只读仓库验 Reversa、双域恶意 HTML fixture 验 slashdocs、自建 mock mesh 验任务缩权、断网授权 APK 验两类逆向工具、专用 JetBrains profile 验 GUI parity，并在只读 Azure 测试订阅收敛 MCP / RBAC / telemetry / budget。

- 2026-10-14：新增 `Unlimited-OCR`、`sglang-omni`、`personaplex`、`apify-mcp-server`、`ai-native-callcenter`、`bifrost`、`edgequake`、`Product-Manager-Skills` 项目说明与当日热点日报。八者在官方 GitHub Python、TypeScript、Go、Rust、Shell Trending 抓取时依次约为 +210、+42、+123、+207、+7、+25、+28、+51 当日 stars；REST API 快照分别为 27,297/2,866/81（MIT，无 Release / tag）、1,440/590/822（Apache-2.0，`v0.1.8`）、11,154/1,529/70（API MIT，代码 MIT，权重 gated NVIDIA Open Model license，无 Release / tag）、11,025/329/203（MIT，Release `v0.18.0`，manifest `0.18.1`）、243/51/29（Apache-2.0，`v0.4.0`）、8,761/1,385/1,206（Apache-2.0，根最新 Release `cli/v1.0.0` / 最新 tag `transports/v2.3.0`）、2,237/267/59（Apache-2.0，`v0.35.0`）、7,342/872/9（API `NOASSERTION`，CC BY-NC-SA 4.0，`v0.84`；均为 stars/forks/open issues）。首页总数重算至 `853`。`search-layer` 三组查询均返回 0 条，研究透明降级到官方 Trending、认证 API 与上游论文 / 模型卡入口 / 架构 / 安全 / 隐私 / 配置文档；X 记录五个上游账号 / 固定帖和两个登录受限搜索，Instagram 只保留 login / popular 入口，YouTube oEmbed 核验两条 Apify 固定视频而不使用动态播放量。后续优先以公开 PDF 复测长 OCR，以认证 proxy 验证 omni serving，用授权声音验 PersonaPlex，只读 Actor + 硬预算验 Apify，测试号码 / mock backend 验 call center，假 key 验 gateway，auth-on compose 验 GraphRAG，并以历史案例盲测一个 PM component skill。

- 2026-10-13：新增 `obsidian-mind`、`billion-context`、`token-monitor`、`FounderOS`、`OpenWA`、`agents-towards-production`、`k-skill`、`unreal-engine-skills-for-claude-code-plugin` 项目说明与当日热点日报。八者在官方 GitHub TypeScript、JavaScript、Go、Jupyter Notebook、Shell Trending 抓取时依次约为 +82、+219、+156、+22、+141、+45、+33、+51 当日 stars；REST API 快照分别为 5,254/593/12（MIT，`v10.0.0`）、1,089/90/220（API `NOASSERTION`，MIT 文本加产品表面署名条款，`v0.1.195`）、2,963/281/118（MIT，`v0.69.0`）、1,088/308/5（MIT，无 Release，旧 v1 tag `v1-nextjs`）、15,382/3,604/14（MIT，`v0.24.0`）、21,667/2,874/5（API `NOASSERTION`，自定义非商业许可，无 Release / tag）、7,891/958/59（MIT，无 Release，`manus-bundle-latest` tag）、529/66/7（MIT，无 Release / tag）。首页总数重算至 `845`。`search-layer` 三组查询均返回 0 条，研究透明降级到官方 Trending、认证 API 与上游文档；X 仅记录四个可交叉识别账号和两个登录受限搜索，Instagram 仅记录 login / popular 入口，YouTube oEmbed 核验两个固定视频而不使用动态播放量。后续优先用脱敏副本验证 memory / compression / usage 三类本地数据边界，以 mock connector / 测试号码验证 Founder OS 与 OpenWA 的默认写入面，单 skill 固定 k-skill 动态依赖，并在 Unreal 工程副本中完成 read-only → 单资产写入 → save / reopen / diff / test 闭环。

- 2026-10-12：新增 `airllm`、`TRELLIS.2`、`repowise`、`OpenIntelligentUI`、`nao`、`sparkDash`、`whatsapp-mcp`、`agentscope-java` 项目说明与当日热点日报。八者在官方 GitHub Python、TypeScript、JavaScript、Go、Java Trending 抓取时依次约为 +541、+96、+68、+309、+27、+22、+63、+9 当日 stars；REST API 快照分别为 36,433/3,816/160（Apache-2.0，Release `v4.0.0`）、11,851/1,444/159（MIT，无 Release / tag，模型卡 MIT）、7,532/843/300（AGPL-3.0，`v0.55.0`）、2,650/303/66（MIT，无 Release / tag）、1,905/282/267（API `NOASSERTION`，根 LICENSE 为 Apache-2.0 + 标记文件商业条款，`v0.3.22`）、659/132/12（Apache-2.0，`v2.32.0`）、6,538/1,385/255（MIT，`v0.0.1`，最后 push 2025-07-13）和 5,924/1,465/887（Apache-2.0，`v2.0.4`；均为 stars/forks/open issues）。八者归入现有分类，首页项目总数重算为 `837`；大量头部项目已建档，非 AI 核心项目不因榜位强行收录。`search-layer` 三组查询返回 0 条可用结果，证据透明降级到官方 Trending、认证 REST API、README、architecture / security / deployment、论文 / 模型卡、release 与 LICENSE。X 核验两个上游账号、一条固定发布帖、两个登录受限搜索和一个 404 的上游账号链接；Instagram 两个账号重定向 login、两个主题重定向 popular；YouTube oEmbed 核验一条 Repowise 第三方固定视频，其余只保留动态搜索，未编造互动量。后续分别以固定小模型、授权图片、无敏感仓库 / 数据库、恶意 generated UI、单节点只读监控、测试 WhatsApp 账号与多类 sandbox backend 验证资源、网格、检索、SQL、bridge、远控、外发和隔离边界。

- 2026-10-09：新增 `flowsint`、`codex-security`、`docker-agent`、`mxc`、`Windows-MCP`、`atlassian-mcp-server`、`agent-framework`、`llm-d-router` 项目说明与当日热点日报。八者在官方 GitHub TypeScript、Go、Rust、Python、JavaScript Trending 抓取时依次约为 +85、+25、+628、+106、+411、+1、+24、+4 当日 stars；REST API 快照分别为 9,558/1,173/65（Apache-2.0，Release `v1.2.13`）、11,034/856/250（Apache-2.0，`npm-v0.2.0`）、4,229/494/45（Apache-2.0，`v1.149.0`）、1,767/103/54（MIT，`v1.0.0`）、8,313/923/24（MIT，Release / manifest `v0.8.7` / `0.8.7`）、1,087/139/92（Apache-2.0，无 Release / tag，server manifest `2.0.0`）、14,019/2,448/783（MIT，latest Release `python-1.21.0`）和 382/424/312（Apache-2.0，`v0.11.0`；均为 stars/forks/open issues）。八者归入现有分类，首页项目总数重算为 `829`；`anthropics/knowledge-work-plugins` 与既有 `skyworkai/knowledge-work-plugins` 发生 slug 冲突，在 owner-aware key 落地前未覆盖页面。`search-layer` 三组查询返回 0 条可用结果，证据透明降级到官方 Trending、认证 REST API、README、security / architecture、release、tag、manifest、源码与 LICENSE。X 核验六个账号入口和一个登录受限搜索；Instagram 四个账号返回 429 / login、两个主题重定向 popular；YouTube oEmbed 核验一条 Agent Framework README 固定视频，其余只保留动态搜索，未编造互动量。后续分别以合成身份、已知漏洞 fixture、固定 safety / telemetry、backend capability matrix、可恢复 Windows VM、Atlassian 测试 site、故障注入 workflow 与自有推理 workload 验证关联、扫描、权限、隔离、写入、恢复和路由边界。

- 2026-10-08：新增 `ADR`、`gbrain`、`gcx`、`agent-sandbox`、`open-ontologies`、`xerj`、`ghidra-mcp`、`n8n-skills` 项目说明与当日热点日报。八者在官方 GitHub Python、TypeScript、Go、Rust、Java、Shell Trending 抓取时依次约为 +36、+40、+1、+19、+110、+185、+192、+6 当日 stars；REST API 快照分别为 1,900/196/5（Apache-2.0，Release `sensor-v1.0.0`）、30,653/4,596/228（MIT，`v0.60.104.0`）、771/57/325（Apache-2.0，`v1.5.0`）、4,180/549/184（Apache-2.0，`v1.0.5`）、912/117/19（MIT，`v2.0.1`）、3,107/235/19（Apache-2.0，`v1.0.0-rc.89`）、4,764/222/48（Apache-2.0，Release `v6.0.0`、tag `v7.0.0-rc.1`）和 6,389/1,054/16（MIT，`v1.35.0`；均为 stars/forks/open issues）。八者归入现有分类，首页项目总数重算为 `821`；大量头部项目已建档，非 AI 核心项目不因榜位强行收录。`search-layer` 三组查询返回 0 条可用结果，证据透明降级到官方 Trending、认证 REST API、README、security / architecture、release、tag、源码与 LICENSE。X 使用一条上游固定帖、五个上游账号和三个登录受限搜索入口；Instagram 两个主题入口返回 429 / login、两个重定向 popular；YouTube oEmbed 核验一条 n8n Skills README 固定视频，其余只保留动态搜索入口，未编造互动量。后续分别用 packed synthetic conversations、双 profile 记忆、只读测试 Grafana、恶意多租户 cluster、篡改 certificate、小型私有检索任务、断网逆向 VM 与 fake n8n instance 验证检测、记忆、写入、隔离、证明、召回和 workflow 副作用边界。

- 2026-10-07：新增 `rea`、`DeepGEMM`、`hexstrike-ai`、`12306-mcp`、`claude-plugins-community`、`FalkorDB`、`Handy`、`artcraft` 项目说明与当日热点日报。八者在官方 GitHub 综合 / TypeScript、Python、JavaScript、Rust Trending 抓取时依次约为 +2,963、+363、+59、+310、+25、+348、+103、+300 当日 stars；REST API 快照分别为 9,133/1,002/101（MIT，Release / manifest `rea-agents-4.1.0` / `4.1.0`）、8,678/1,371/150（MIT，API latest Release `v2.1.1.post3`、源码 manifest `2.8.1`）、12,462/2,539/114（MIT，无 Release / tag，README 自称 `v6.0.0`）、2,230/325/10（MIT，`v0.3.10`）、4,517/324/62（根 Apache-2.0，无 Release / tag，registry 2,284 条）、7,701/516/913（SSPLv1，`v6.0.1`）、33,047/3,072/164（MIT，`v0.9.8`）和 3,167/332/44（WIP 自定义 fair-source，`artcraft-v0.41.0`；均为 stars/forks/open issues）。八者归入现有分类，首页项目总数重算为 `813`；大量头部项目已建档，非 AI 核心项目不因榜位强行收录。`search-layer` 三组 24 小时查询返回 0 条可用结果，证据透明降级到官方 Trending、认证 REST / Search API、README、security / architecture、release、tag、manifest、源码与 LICENSE。X 使用四个上游账号及四个登录受限搜索入口；Instagram 六个主题入口仅核验到 HTTP 200 动态壳层；YouTube oEmbed 核验 ArtCraft 与 HexStrike 两条 README 固定视频，其余只保留动态搜索入口，未编造互动量。后续分别用公开 fixture、固定 GPU workload、断网授权靶场、官方回查车次、单插件 allowlist、合成图 / 恢复演练、授权语音金标与去身份素材验证逆向证据、kernel、offensive scope、动态查询、插件供应链、GraphRAG、听写和媒体权利边界。

- 2026-10-06：新增 `OptMem`、`prompt-optimizer`、`ZeroScript-Free`、`leviathan`、`brewery-ai`、`agentmemoryrepo`、`pi-pocket`、`qiaomu-codex-imagegen` 项目说明与当日热点日报。前三者在官方 GitHub Python / TypeScript / JavaScript Trending 抓取时依次约为 +106、+153、+6 当日 stars；REST API 快照分别为 1,936/122/12（API `NOASSERTION`，无 Release / tag，最后 push 2026-07-31）、36,510/4,207/9（根 AGPL-3.0，Release / manifest `v2.11.10` / `2.11.10`）和 307/43/66（GPL-3.0，Release / manifest `v1.5.5` / `1.5.5`；均为 stars/forks/open issues）。后五者为 2026-10-04--05 新建的 Search API 早期信号，快照依次为 244/14/0（Apache-2.0，tag / manifest `v0.1.0` / `0.1.0`）、184/23/0（自定义月收入门槛许可证，tag `v0.2.1`，Alpha）、162/7/1（MIT，无 Release / tag）、105/5/0（MIT，Release / manifest `v0.8.0` / `0.8.0`）和 94/5/0（MIT，Release / manifest `v0.3.0` / `0.3.0`），明确不写成 Trending 或跨平台传播。八者归入现有分类，首页项目总数重算为 `805`；大量头部项目已建档，本轮去重，非 AI 核心项目不因榜位强行收录。`search-layer` 三组查询返回 0 条可用结果，证据透明降级到官方 Trending、认证 REST / Search API、README、architecture / security、benchmark、release、tag、manifest 与 LICENSE。X 使用三个上游账号、一条 README 固定第三方帖和三个登录受限搜索入口；Instagram 六个主题入口均重定向 `popular`；YouTube oEmbed 核验一条 ZeroScript README 固定教程，其余只保留动态搜索入口，未编造互动量。后续分别用合成记忆、盲评 prompt fixture、可丢弃 Roblox Place、真实检索金标、低额度公开训练、分用户私有 memory repo、低权限 loopback 控制面与无权利争议参考图验证记忆、优化、Studio 动作、检索、微调、共享、远控与生图边界。

- 2026-10-05：新增 `e2e`、`ds4`、`EchoMuse`、`semantic-router`、`uniterm`、`ninfer`、`FounderOS-DEMO`、`mesh-avatar-studio` 项目说明与当日热点日报。前七者在官方 GitHub 综合 / TypeScript、Python、Go、C++ Trending 抓取时依次约为 +344、+211、+50、+16、+11、+42、+9 当日 stars；REST API 快照分别为 3,032/114/42（Apache-2.0，主包 `e2e@0.17.0`）、23,429/2,251/756（MIT，无 Release / tag）、1,040/79/150（MIT，stable firmware `v2.17.0`、EA `v2.18.0-ea.1`、emOS `v0.10`）、6,030/1,008/617（Apache-2.0，`v0.4.0`）、672/95/46（Apache-2.0，Release `v1.10.0`、Wails manifest `0.1.0`）、2,694/536/129（Apache-2.0，无 Release / tag，v3 artifact）和 965/277/5（MIT，无 Release / tag，private manifest `1.0.0`；均为 stars/forks/open issues）。`mesh-avatar-studio` 创建于 2026-10-04 03:33 UTC，Search API 快照 123/11/0、MIT、无 Release / tag、manifest `0.1.0`，明确只作为早期开发者信号而非 Trending 记录。八者归入现有分类，首页项目总数重算为 `797`；大量头部项目已建档，本轮去重，同名 `skills` 候选继续等待 owner-aware key。`search-layer` 三组查询返回 0 条可用结果，证据透明降级到官方 Trending、REST / Search API、README、architecture / security / privacy、source、release、tag、manifest、model card 与 LICENSE。X 使用四个上游可交叉识别账号和四个登录受限搜索入口；Instagram 五个主题入口均重定向 `popular`；YouTube 使用 TesterArmy 官网固定频道、Semantic Router 仓库固定视频及六个动态搜索入口，未编造互动量。后续分别用隔离测试站点、固定本地模型制品、可恢复闲置 Echo、双模型合成 workload、低权限测试主机、固定 RTX 5090、fake connectors 与授权插画验证 Agent 测试、推理、语音、路由、运维、业务控制台与 avatar rig 边界。

- 2026-10-04：新增 `t3code`、`cloudflare-os`、`LongCat-Video`、`chandra`、`user-scanner`、`CLIProxyAPI`、`ARTEX` 项目说明与当日热点日报。七者在官方 GitHub 综合 / TypeScript、Python、Go Trending 抓取时依次约为 +251、+84、+43、+20、+70、+168、+78 当日 stars；REST API 快照分别为 24,660/6,436/1,975（MIT，stable Release `v0.0.45`、首个 tag 为 preview `v0.0.46-preview.20261002.2598`）、10,549/1,283/128（Apache-2.0，无 Release / tag，manifest `1.0.0`，Early Access）、8,720/1,523/80（MIT，无 Release / tag，权重独立发布）、12,400/1,250/61（代码 Apache-2.0，Release / manifest `v0.2.0` / `0.2.0`，权重为修改版 OpenRAIL-M）、5,208/528/18（MIT，Release `v1.5.2`、manifest `1.5.2.1`）、54,034/8,186/666（MIT，`v8.0.13`，配置 schema 8）和 1,466/270/41（AGPL-3.0，`v0.3.14`，README 另有严格用途限制；均为 stars/forks/open issues）。七者归入现有分类，首页项目总数重算为 `789`；大量头部项目已建档，本轮去重，多仓库同名 `skills` 继续等待 owner-aware key。`search-layer` 三组查询返回 0 条可用结果，证据透明降级到官方 Trending、REST API、README、架构 / 权限 / 隐私文档、source、release、tag、manifest、model card 与 LICENSE。X 使用四个上游可交叉识别账号及三个动态搜索入口；Instagram 五个主题入口均重定向 login / popular；YouTube 仅保留七个动态搜索入口，未找到由 README 固定识别的视频，也未编造互动量。后续分别用可丢弃仓库、独立 Cloudflare 测试账户、授权音视频、文档金标、书面授权标识符、低权限 loopback gateway 与断网本地靶场验证远程权限、capability、视频、OCR、OSINT、OAuth 代理与 offensive guard 边界。

- 2026-10-03：新增 `opensre`、`webbrain`、`mcp-server-excel`、`gh-aw`、`CopilotForXcode`、`gallery`、`agentgateway` 项目说明与当日热点日报。七者在各自官方 GitHub Python、JavaScript、C#、Go、Swift、Kotlin、Rust Trending 抓取时依次约为 +23、+18、+6、+12、+4、+4、+17 当日 stars；REST API 快照分别为 11,347/1,660/54（Apache-2.0，Release `v0.1.2026.10.2`、manifest `0.1`、public alpha）、1,184/134/16（API `NOASSERTION`、根 GPL-3.0-or-later，`v38.0.13`）、800/90/24（MIT，`v2.1.3`）、5,335/572/471（MIT，Release `v0.89.21`、tag `v0.90.2`）、6,313/2,040/250（MIT，Release `0.51.0`、tag `0.51.182`）、24,825/2,707/391（Apache-2.0，`1.0.19`、experimental Beta）和 5,144/908/308（Apache-2.0，`v1.6.0`；均为 stars/forks/open issues）。七者归入现有分类，首页项目总数重算为 `782`；大量头部项目已建档，本轮去重，多仓库同名 `skills` / `agent-skills` 继续等待 owner-aware key。`search-layer` 三组 24 小时查询返回 0 条可用结果，证据透明降级到官方 Trending、REST API、README、docs、security / privacy、release、tag、manifest、advisory、model allowlist 与 LICENSE。X 使用两个上游账号、一条官网固定第三方帖子和三个登录受限搜索入口；Instagram 一个上游账号及四类主题入口均受 login / popular 重定向限制；YouTube oEmbed 核验 ExcelMcp 与 Agentgateway 两条 README 固定视频，其余只保留动态搜索入口，未编造互动量。后续分别用合成 incident、专用 browser profile、可丢弃 Windows VM、测试 GitHub repo、非生产 Xcode 工程、固定端侧设备与隔离 gateway namespace 验证根因 / 写操作、permission gate、Excel 回读、safe output、Agent 权限、本地模型 / action 和多租户 policy 边界。

- 2026-10-02：新增 `awesome-codex-plugins`、`cordis`、`UniMate`、`Claude-Code-Game-Studios`、`planning-with-files`、`opendataloader-pdf`、`claude-octopus` 项目说明与当日热点日报。七者在各自官方 GitHub Python、TypeScript、综合 / Python、Shell、Shell、Java、Shell Trending 抓取时依次约为 +19、+15、+225、+47、+36、+16、+7 当日 stars；REST API 快照分别为 1,139/323/25（Apache-2.0，无 Release / tag，目录 `1.0.0` / 250 entries）、8,942/559/76（MIT，`v4.0.0-rc.10`）、1,055/100/9（代码 MIT、无 Release / tag；权重 CC BY-NC 4.0、数据混合许可）、25,624/3,650/58（MIT，`v1.1.2`）、27,249/2,265/7（MIT，`v3.22.0`）、29,454/2,807/90（Apache-2.0，`v2.5.12`）和 4,138/390/31（MIT，`v11.9.6`；均为 stars/forks/open issues）。七者归入现有分类，首页项目总数重算为 `775`；大量头部项目已建档，本轮去重，多仓库同名 `skills` 继续等待 owner-aware key。`search-layer` 三组 24 小时查询返回 0 条可用结果，证据透明降级到官方 Trending、REST API、README、docs、security、release、manifest、论文、model / dataset card 与 LICENSE。X 使用三个上游 profile 账号和四个登录受限搜索入口；Instagram 四个主题入口返回 429 / login、一个重定向 popular；YouTube 仅保留六个动态搜索入口，未找到可由上游 README 固定识别的视频，也未编造互动量。后续分别以固定 commit 的单 plugin、故障注入 plugin graph、OOD rig 金标、最小游戏 vertical slice、compaction / replay 隔离、PDF 金标与低额度多 provider fixture 验证目录供应链、lifecycle rollback、动画、游戏、计划、解析与共识边界。

- 2026-10-01：新增 `OpenKB`、`iFixAi`、`ARES`、`TokenTracker`、`skillhub`、`claude-seo`、`autoshorts`、`fframes` 项目说明与当日热点日报。官方 GitHub Python / JavaScript / Rust / Java Trending 抓取时依次约为 +46、+250、+23、+43、+10、+72、+93、+722 当日 stars；REST API 快照分别为 4,679/491/85（Apache-2.0，Release `v0.4.5`、tag `v0.5.0-rc1`）、17,354/1,361/23（Apache-2.0，`v4.0.0`）、561/100/8（MIT，`v6.0.0`）、1,917/193/40（MIT，`v1.1.5`）、5,196/846/30（Apache-2.0，`v0.2.21`）、18,049/2,652/18（MIT，`v2.4.1`）、1,023/195/17（API `NOASSERTION`、根 LICENSE 缺失，Release `v0.1.5`、manifest `0.1.3`）和 1,549/29/5（MIT，`v1.1.0`；均为 stars/forks/open issues）。八者归入现有分类，首页项目总数重算为 `768`；大量头部项目已建档，本轮去重，三个同名 `skills` 候选继续等待 owner-aware key。`search-layer` 三组 24 小时查询返回 0 条可用结果，证据透明降级到官方 Trending、REST API、README、docs、security / privacy、release、manifest 与 LICENSE。X 使用三个上游账号、一条 README 固定帖和三个登录受限搜索入口；Instagram 三个主题入口重定向 popular，另三个返回 429 / login；YouTube oEmbed 核验 Claude SEO 上游演示，其余保留动态搜索入口，未编造互动量。后续分别用脱敏文档、固定 fixture、授权靶场、可丢弃用户 profile、双 namespace 恶意包、自有测试站点、授权视频与固定 render fixture 验证知识编译、Agent score、scope、日志隐私、Skill 供应链、SEO、片段召回和视频 QA。

- 2026-09-30：新增 `dbx`、`tuios`、`cs249r_book`、`unity-mcp`、`qwen-audio-agent`、`ouroboros`、`InferenceX` 项目说明与当日热点日报。上述项目在官方 GitHub 综合 / Rust / Go / Python / C# / JavaScript Trending 抓取时依次约为 +349、+215、+62、+32、+15、+11、+8 当日 stars；REST API 快照分别为 21,941/2,084/1,248（Apache-2.0，`v0.6.28`）、4,312/184/18（MIT，`v0.8.1`）、28,718/3,625/6（API `NOASSERTION`、根 CC BY-NC-SA 4.0，Vol I Release `vol1-v0.7.2`、首个 tag `vol2-v0.2.1`）、14,603/1,525/99（MIT，Release `v10.2.0`、beta manifest `10.2.1-beta.6`）、2,819/277/11（Apache-2.0，`v2.0.1`）、6,139/619/90（MIT，`v0.55.2`）和 1,786/309/291（Apache-2.0，无 Release、首个 tag `tilert-v0.1.5.post2-inferencex.1`；均为 stars/forks/open issues）。七者归入现有分类，首页项目总数重算为 `760`；`VoiceStudio`、`hindsight`、`paperclip`、`openrig`、`PageIndex`、`univer`、`airi`、`mobile-mcp`、`SkillOpt`、`archify`、`agent-skills`、`magnitude`、`hydradb`、`OpenShell`、`Octop`、`ego-lite`、`power-platform-skills`、`cmux` 等已有页面，本轮去重；`cmux` 的当前 API / 多许可证分层仅在日报记录，未覆盖既有静态页；`dotnet/skills` 与 `expo/skills` 因同名目录冲突继续等待 owner-aware key。`search-layer` 三组扩展查询返回 0 条可用结果，证据透明降级到官方 Trending、REST API、README、docs、security / privacy、release、manifest 与 LICENSE。X 使用四个 GitHub profile / README 可交叉识别账号和三个登录受限搜索入口；Instagram 六个主题入口均 HTTP 200 但重定向 popular / login；YouTube oEmbed 核验 cmux 上游视频，其余保留动态搜索入口，未编造互动量。后续分别用只读测试数据库、专用 OS 用户、固定课程 commit、Unity 工程副本、授权音频 / mock tools、隐藏 verifier 与自有推理 workload 验证写入、审批、教学、Editor、语音、workflow 与 benchmark 边界。

- 2026-09-29：新增 `TensorFold`、`anythingmcp`、`SkillOpt`、`redamon`、`macro`、`syrtis`、`hermes-relay` 项目说明与当日热点日报。上述项目在官方 GitHub Python / TypeScript / Rust / Swift / Kotlin Trending 抓取时依次约为 +160、+84、+111、+97、+16、+2、+14 当日 stars；REST API 快照分别为 554/57/20（MIT，Release / package `v0.3.6.2`）、561/71/27（AGPL-3.0，`v0.15.0`）、17,800/1,669/54（MIT，`v0.2.0`）、2,747/567/16（根 MIT，Release `v6.14.1`、根 `VERSION=6.20.0`）、4,477/435/172（AGPL-3.0，Release `v2026.9.28.0`、根 `VERSION=v2026.4.28.0`）、381/37/7（MIT，`v2.2.0`）和 281/56/44（MIT，Android `v1.18.0`、server / Python `v1.12.0`；均为 stars/forks/open issues）。七者归入现有分类，首页项目总数重算为 `753`；`VoiceStudio`、`paperclip`、`hindsight`、`openrig`、`univer`、`airi`、`atlas`、`buzz`、`RuView`、`hermex` 等已有页面，本轮去重。`search-layer` 三组扩展查询返回 0 条可用结果，证据透明降级到官方 Trending、REST API、README、docs、security、release、manifest 与 LICENSE。X 使用四个 GitHub profile 可交叉识别账号及三个登录受限搜索入口；Instagram 七个主题入口均 HTTP 200 但重定向 popular / login；YouTube oEmbed 核验 SkillOpt 上游视频与两条 RedAmon README 固定视频，未编造互动量。后续分别固定 checkpoint / runtime、只读 connector / source-system account、冻结 holdout、安全靶场、seed persona 权限矩阵、账单对照 fixture 与专用设备 / 低权限主机，验证推理、企业工具、skill 优化、offensive scope、team memory、用量口径和远控边界。

- 2026-09-27：新增 `mobile-mcp`、`Libraries.dev`、`terminal-browser`、`monty`、`navop`、`interface-design`、`mcp` 项目说明与当日热点日报。上述项目在官方 GitHub TypeScript / Rust / Shell / C# Trending 抓取时依次约为 +143、+66、+68、+48、+65、+6、+6 当日 stars；REST API 快照分别为 7,318/640/43（Apache-2.0，Release `1.0.4`、tag `1.0.5`、manifest `0.0.1`）、3,867/230/14（MIT，多 package 独立发布）、3,460/157/68（MIT，`v0.11.1`）、8,344/423/123（MIT，`v1.0.0`）、1,671/165/55（API `NOASSERTION`，Apache-2.0 叠加限制商业分发 / 竞争产品的自定义许可，`v0.19.2`）、5,734/370/8（MIT，`v2026.6.12.1248`）和 3,715/629/306（MIT，多 server 独立发布，latest Release `Azure.Mcp.Server-3.0.0-beta.47`；均为 stars/forks/open issues）。七者归入现有分类，首页项目总数重算为 `746`；`paperclip`、`hindsight`、`Model-Optimizer`、`univer`、`buzz`、`reverse-skill`、`agentmemory`、`impeccable`、`starnet`、`engram`、`gentle-ai`、`deja-vu`、`hydradb` 等已有页面，本轮去重；`taste-skill` / `skills` 同名冲突继续等待 owner-aware key。`Portable-AI-USB` 虽上榜但 README 明确弃用，未把旧安装路径建成新页面。`search-layer` 最近 24 小时三组查询返回 0 条可用结果，证据透明降级到官方 Trending、REST API、README、docs、security、release、manifest 与 LICENSE。X 使用四个 GitHub profile 可交叉识别账号；Instagram 六个主题入口均 HTTP 200，但四个重定向登录、两个转 popular 页；YouTube 仅保留动态搜索入口，未编造互动量。后续分别以专用测试设备 / browser profile、低权限 worker、组件性能与无障碍 fixture、测试数据库 / SSH、项目副本和非生产 tenant 验证移动 / 浏览器权限、sandbox capability、UI 质量、Navop 集中权限、设计记忆与 Microsoft MCP scope。

- 2026-09-26：失败重跑后新增 `openrig`、`desktop-cc-gui`、`follow-builders`、`Pentest-Swarm-AI`、`nobodywho`、`ai-usagebar`、`tick-stock-panel`、`audio.cpp` 项目说明与当日热点日报。上述项目在官方 GitHub TypeScript / JavaScript / Go / Rust / Python / C++ Trending 抓取时依次约为 +80、+16、+7、+34、+30、+12、+44、+23 当日 stars；REST API 快照分别为 454/59/31（Apache-2.0，`v0.5.15`）、4,383/396/310（API 无 SPDX、根 LICENSE 缺失但 README 称 MIT，Release `v1.0.9`、package `1.1.0`）、6,794/887/57（API 无 SPDX、根 LICENSE 缺失但 README 称 MIT，无 Release / tag）、2,622/480/15（AGPL-3.0，`v0.2.26`、alpha）、1,414/87/20（EUPL-1.2、bindings 独立发布）、575/122/5（MIT，`v1.25.0`）、5,159/1,259/17（MIT，无 Release、tag `v0.3.1`、`VERSION=v0.2.2`）和 3,031/344/19（API `NOASSERTION`、根 Apache-2.0，Release `v0.8.2-audio8-perf-hotfix`；均为 stars/forks/open issues）。八者归入现有分类，首页项目总数重算为 `739`；`paperclip`、`hindsight`、`starnet`、`univer`、`Model-Optimizer`、`superpowers`、`youtube-automation-agent`、`deja-vu`、`RuView`、`hydradb`、`liteparse`、`buzz`、`stable-diffusion.cpp`、`spirula-studio` 等已有页面，本轮去重；`google/ax` 和 `BuilderIO/skills` 因同名目录冲突继续等待 owner-aware key。`search-layer` 24 小时三组查询返回 0 条可用结果，证据透明降级到官方 Trending、REST API、README、docs、security、release、manifest 与 LICENSE。X 使用四个 GitHub profile 可交叉识别账号和动态搜索；Instagram 六个主题入口均 HTTP 200、其中两个重定向登录；YouTube oEmbed 可核验 OpenRig 上游视频标题 / 作者，其余保留固定来源表或搜索入口，未编造互动量。后续分别用专用 OS 用户、无 secret 仓库、feed 原文抽样、隔离靶场、固定端侧设备、低额度测试账号、严格样本外数据和授权音频金标验证 trust / hook 写入、CLI 权限、摘要 provenance、scope bypass、模型质量、凭据刷新、量化偏差与声音 / 权重权利。

- 2026-09-25：新增 `hindsight`、`starnet`、`laya`、`zeron`、`Step-Code`、`llm-wiki-compiler`、`Model-Optimizer`、`stable-diffusion.cpp` 项目说明与当日热点日报。上述项目在官方 GitHub 综合 / Python / TypeScript / JavaScript / Rust / C++ Trending 抓取时依次约为 +1,607、+95、+79、+129、+37、+13、+22、+69 当日 stars；REST API 快照分别为 27,732/2,678/191（MIT，`v0.10.1`）、252/64/19（代码 MIT，`v0.12.4`，品牌 / artwork 另计）、280/45/7（Apache-2.0，Release `v1.6.0`、tag `v1.7.0`）、2,210/212/135（MIT，`v0.2.88`）、392/40/41（MIT，无 Release / tag、manifest `0.1.0`）、2,111/223/7（MIT，Release `v1.3.0`、manifest `1.4.0-dev.20260919`）、4,052/628/417（Apache-2.0，Release `0.47.0`、tag `0.48.0dev`）和 7,233/811/270（MIT，滚动 Release `master-913-b167b94`；均为 stars/forks/open issues）。八者归入现有分类，首页项目总数重算为 `731`；`ai-engineering-from-scratch`、`financial-services`、`univer`、`CLI-Anything`、`superpowers`、`harness-sdk`、`treg`、`orca`、`experiential`、`hydradb`、`nasiko` 等已有页面，本轮去重；`google/ax` 同名冲突继续等待 owner-aware key。`search-layer` 最近 24 小时三组扩展查询返回 0 条可用候选，证据透明降级到官方 Trending、REST API、README、docs、security / privacy、release、manifest 与 LICENSE。X 使用一条 Hindsight 上游旧帖、AtomicStrata 可交叉识别账号和动态搜索；Instagram 七个主题标签抓取时均返回 HTTP 200；YouTube oEmbed 可核验一条 stable-diffusion.cpp 第三方视频标题 / 作者，其余只保留搜索入口，未编造互动量。后续分别用合成时间线、可丢弃系统用户、测试连接器、无 secret workspace、恶意仓库 / Skill、引用金标、固定模型压缩集和跨 backend 图像 fixture 验证记忆、权限、egress、sync、prompt injection、知识编译、质量回归与 diffusion 一致性。

- 2026-09-24：新增 `spirula-studio`、`portal-ai-plugins`、`Atomic-Chat`、`agent-beacon`、`gortex`、`microsandbox` 项目说明与当日热点日报。上述项目在官方 GitHub 综合 / TypeScript / Go / Rust Trending 抓取时依次约为 +99、+34、+30、+186、+71、+15 当日 stars；REST API 快照分别为 720/55/35（GPL-3.0，Release `v2026.9.20`）、2,216/176/9（Apache-2.0，无 Release / tag，Portal manifests `0.1.0`、`shunt` `0.2.0`，最后 push 2026-08-17）、1,607/190/57（API `NOASSERTION`、根 Apache-2.0，Release `v2.0.44`、tag `v2.0.47`、根 package `0.0.0`）、1,297/99/5（MIT，`v1.3.22`）、1,723/162/82（Apache-2.0，`v0.64.5`）和 8,400/449/89（Apache-2.0，`v0.7.2`；均为 stars/forks/open issues）。六者归入现有分类，首页项目总数重算为 `723`；`codebase-memory-mcp`、`impeccable`、`oh-my-openagent`、`agent-browser` 等已有页面，本轮去重；`google/ax` 同名冲突继续等待 owner-aware key；`mimik`、`dbx`、`flexprice`、`mvt` 等通用工具不因 AI 描述 / 榜位强行收录。`search-layer` 最近 24 小时三组扩展查询返回 0 条可用候选，证据透明降级到官方 Trending、REST API、README、docs、release、manifest、benchmark 与 LICENSE。X 使用上游可交叉识别账号和动态搜索；Instagram 四个主题标签抓取时均返回 HTTP 200；YouTube oEmbed 可核验一条上游 Spirula 样例及 Atomic Chat / Gortex 两条第三方视频的标题 / 作者，其余只保留搜索入口，未编造互动量。后续分别用授权视频 / 金标场景、只读 Portal tenant、本地模型 prompt 集、假 secret session、跨语言仓库 query 金标和恶意 guest 样例验证 3DGS、action scope、推理、redaction、代码图谱与 microVM 边界。

- 2026-09-23：新增 `univer`、`treg`、`nasiko`、`helix-db`、`hydradb`、`bkn-foundry` 项目说明与当日热点日报。上述项目在官方 GitHub TypeScript / Python / Rust / Go Trending 抓取时依次约为 +202、+197、+734、+88、+794、+22 当日 stars；REST API 快照分别为 15,346/1,368/138（Apache-2.0，稳定 Release `v0.25.2`、tags 已有 `v1.0.0-rc.0`）、2,186/217/81（API `NOASSERTION`，无 Release / tag、manifest `0.21.0`，根 LICENSE 为 Apache-2.0 加 hosted-service 限制）、7,618/1,636/58（API `NOASSERTION`、根 Apache-2.0，Release `v1.0.0`、workspace `0.1.0`）、6,079/368/18（Apache-2.0，`v3.3.0`）、4,192/1,218/146（AGPL-3.0，无 GitHub Release、tags 有 `v0.1.1`，最后 push 2026-08-19）和 537/51/199（API `NOASSERTION`，latest Release `v0.1.4`、tag `v0.1.5`、仓库 `VERSION=0.2.0`，按文件多许可证；均为 stars/forks/open issues）。六者归入现有分类，首页项目总数重算为 `717`；`google/ax` 因 `projects/ax` 已指向 `Necmttn/ax`，在 owner-aware key 落地前不覆盖；`mvt`、`paperless-ngx` 等非 AI 核心候选不因榜位强行收录。`search-layer` 近期扩展检索返回 0 条可用结果，证据透明降级到官方 Trending、REST API、README、docs、release、tag、manifest 与 LICENSE。X 保留三个 README 直链上游账号和动态搜索入口；Instagram 四个宽泛主题标签抓取时均返回 HTTP 200；YouTube oEmbed 可核验一条 HelixDB 第三方视频标题 / 作者，其余只保留搜索入口，未编造同日项目级互动量。后续分别用 Office 金标文件、低额度只读工具组织、合成 A2A fleet、公开图数据、故障注入对象存储和小型可穷举业务 ontology 验证文档、凭据、控制面、graph-vector、分布式一致性与 policy / trace 边界。

- 2026-09-22：新增 `substrate`、`thinking-orbs`、`Crucix`、`easyeda-agent`、`PanWatch`、`new-api`、`claude-code-templates`、`destructive_command_guard` 项目说明与当日热点日报。上述项目在官方 GitHub Go / TypeScript / JavaScript / Python / Rust Trending 抓取时依次约为 +438、+203、+37、+13、+45、+103、+45、+11 当日 stars；REST API 快照分别为 2,595/357/521（Apache-2.0、`v0.1.0`）、3,107/249/20（MIT、无 Release、最后 push 2026-08-16）、11,837/1,840/79（AGPL-3.0、无 Release、最后 push 2026-05-20）、499/67/15（API `NOASSERTION`、根 MIT + 局部 Apache-2.0、`v1.5.2`）、1,156/252/63（MIT、`0.14.0`）、48,610/11,664/1,338（AGPL-3.0、`v1.0.0-rc.40`）、30,891/3,521/261（MIT、`v1.29.6`）和 6,032/246/11（API `NOASSERTION`、自定义 OpenAI / Anthropic rider、`v0.14.4`；均为 stars/forks/open issues）。八者归入现有分类，首页项目总数重算为 `711`；`Leonxlnx/taste-skill` 因 `projects/taste-skill` 已指向 `KOHbDS/taste-skill`，在 owner-aware key 落地前不覆盖。`search-layer` 四组近期多源检索返回 0 条可用结果，证据透明降级到官方 Trending、REST API、README、docs、release、manifest 与 LICENSE。X 保留 Crucix 上游账号和动态搜索入口；Instagram 四个主题标签中一个返回 429；YouTube oEmbed 可核验 Agent Substrate 官方演示标题 / 作者，其余只保留搜索入口，未编造同日项目级互动量。后续分别用隔离 Kubernetes 集群、浏览器 / 无障碍矩阵、少量公开 OSINT 源、工程副本、合成持仓、协议 contract suite、隔离 Claude 配置和 allow / deny 金标命令验证 sandbox、UI、source quality、EDA 回读、金融数据流、网关语义、组件供应链与 hook 覆盖。

- 2026-09-21：新增 `agent-desktop`、`tunnel-client`、`smolvm`、`hister`、`autoclip`、`OpenCreator`、`awesome-free-llm-apis`、`modern-software-dev-assignments` 项目说明与当日热点日报。上述项目在官方 GitHub 综合 / 对应分语言 Trending 抓取时依次约为 +41、+18、+40、+300、+325、+317、+138、+174 当日 stars；REST API 快照分别为 1,334/88/22（Apache-2.0、`v0.9.2`）、449/88/13（Apache-2.0、`v0.0.14`）、6,184/297/79（Apache-2.0、`v1.16.2`）、5,428/229/62（AGPL-3.0、`v0.19.0`）、7,881/1,543/14（MIT、`v1.3.0`）、11,947/1,193/31（API `NOASSERTION`、`v3.2.1`，README badge 写 Apache-2.0 但根目录未见 LICENSE）、7,944/759/17（CC0-1.0，无 Release）和 4,540/1,009/31（`NOASSERTION`，无 Release、默认分支最后 push 2025-11-10；均为 stars/forks/open issues）。八者归入现有分类，首页项目总数重算为 `703`；`diffusionstudio/editor` 因现有 `projects/editor` 已指向 `pascalorg/editor`，在 owner-aware key 落地前不覆盖。`search-layer` 近一周多源检索返回 0 条可用项目结果，证据透明降级到官方 Trending、REST API、README、docs、release、manifest 与 LICENSE。X 只有一个 README 直链作者账号与搜索入口，Instagram / YouTube 只保留主题标签 / 搜索入口，未编造同日项目级互动量。后续以专用 macOS 用户、测试组织、固定 microVM host、低敏感历史集、自有短素材、合成 provider probes 和固定课程 commit 分别验证桌面权限、MCP tunnel、隔离、个人检索、媒体权利 / 质量、免费层动态条款与教材时效。

- 2026-09-20：新增 `coder`、`OpenStock`、`higgsfield`、`docling`、`json-render`、`gitdiagram`、`yichen-skills`、`chinese-novelist-skill` 项目说明与当日热点日报。官方 GitHub 综合 / Python / TypeScript Trending 抓取时分别约为 +406、+477、+314、+94、+468、+357、+260、+44 当日 stars；REST API 快照分别为 15,602/1,521/1,047（AGPL-3.0、`v2.36.6`）、15,999/2,082/29（AGPL-3.0、无 Release）、4,929/910/13（Apache-2.0、2024 年 `v0.0.4-rc`，manifest `0.0.3`）、67,012/4,833/935（MIT、`v2.129.0`）、16,843/901/103（Apache-2.0、`v0.21.0`）、16,652/1,265/40（MIT、无 Release）、3,902/1,658/7（API `NOASSERTION`、个人学习 / 非商业 source-available、单 Skill release）和 3,109/453/15（MIT、无 Release，README `v2.0` 与仅见 `v1.0` tag 漂移；均为 stars/forks/open issues）。八者归入现有分类，首页项目总数重算为 `695`；`security-audit-skill`、`cua`、`agent-skills`、`claude-code`、`needle`、`BrowserSkill`、`OpenSpec`、`supermemory`、`open-code-review`、`WeKnora`、`router`、`webcodex`、`Open-Generative-AI`、`everything-claude-code`、`Codex-X` 等已有页面或历史记录，本轮去重。`search-layer` 近一周多源检索返回 0 条可用候选，证据透明降级到官方 Trending、API、README、docs、release、manifest 与 LICENSE。X 只保留 GitHub profile / README 可交叉识别账号与搜索入口；Instagram 仅保留主题标签；YouTube oEmbed 可确认 OpenStock 上游教程标题 / 作者，另保留 Yichen 上游频道和项目搜索入口，未编造同日互动量或跨平台排名。后续用隔离 workspace、双节点 GPU、文档 / 代码图金标、action gate、合成 watchlist 与短篇样本分别验证权限、恢复、解析、架构、UI 副作用、金融摘要和长篇一致性。

- 2026-09-19：新增 `code-review-graph`、`cc-haha`、`plannotator`、`Memoh`、`router`、`skill-up`、`buzz`、`power-platform-skills` 项目说明与当日热点日报。官方 GitHub Python / TypeScript / Go / Rust / JavaScript Trending 抓取时分别约为 +50、+38、+33、+35、+31、+12、+124、+11 当日 stars；REST API 快照分别为 31,592/2,872/132（MIT、`v2.3.9`）、14,626/8,567/192（MIT、`v0.6.4`）、8,789/660/164（API Apache-2.0、package `MIT OR Apache-2.0`、`v0.27.16`）、2,499/236/58（AGPL-3.0、`v0.20.0`）、4,464/123/126（API `NOASSERTION`、根 ELv2、无 GitHub Release）、968/75/21（Apache-2.0、`v0.12.0`）、33,626/4,409/3,615（Apache-2.0、`desktop-v0.5.23`）和 895/182/135（MIT、无 GitHub Release；均为 stars/forks/open issues）。八者归入现有分类，首页项目总数重算为 `687`；`security-audit-skill`、`claude-code`、`open-code-review`、`ECC`、`BrowserSkill`、`agent-skills`、`Octop`、`OpenSpec`、`knowledge-work-plugins`、`supermemory`、`tradingview-mcp`、`Graphify`、`hyperframes`、`OpenShell`、`agent-browser`、`webcodex`、`OpenResearch` 等已有页面或历史记录，本轮去重。`search-layer` 近一周多源检索返回 0 条可用候选，证据透明降级到官方 Trending、API、README、docs、release、manifest 与 LICENSE。X 只取得一条 Plannotator 上游引用旧帖和若干可交叉识别 profile；Instagram 仅保留宽泛主题标签；YouTube oEmbed 可确认三条 Plannotator 演示的标题 / 作者，但 player metadata 被登录 / bot check 限制，未编造日期或互动量。后续分别用固定仓库 benchmark、专用系统用户、minimal install、双用户 workspace、路由 smoke / full harness、隐藏 holdout、relay 故障 / 租户对抗和非生产 Power Platform tenant 验证上下文、权限、分享、隔离、费用、eval、审计和 telemetry 边界。

- 2026-09-18：新增 `BrowserSkill`、`Octop`、`fugleramme`、`harness-sdk`、`quant-mind`、`freebuff`、`runtime`、`gentle-ai` 项目说明与当日热点日报。官方 GitHub 综合 / Python / TypeScript / Go Trending 抓取时分别约为 +1,350、+386、+712、+46、+94、+76、+125、+65 当日 stars；REST API 快照分别为 4,070/288/51（MIT、CLI `v0.3.0`）、3,408/352/233（MIT、`v1.0.0`）、2,896/69/8（代码 MIT、`v0.22.1`，BirdNET / 素材另有许可）、7,328/1,151/764（Apache-2.0、Python `v1.56.0` / TypeScript `v1.18.0`）、2,978/481/32（MIT、package `0.2.0`、无 Release）、12,274/1,314/325（Apache-2.0、无 Release、npm `0.0.176`）、1,565/431/204（Apache-2.0、`2026.30`）和 6,965/760/1,066（MIT、`v3.1.0`；均为 stars/forks/open issues）。八者归入现有分类，首页项目总数重算为 `679`；`open-code-review`、`security-audit-skill`、`agent-skills`、`OpenResearch`、`claude-code`、`knowledge-work-plugins`、`WeKnora`、`voicebox`、`ECC`、`colibri`、`LibreChat`、`rowboat`、`LocalMiniDrama`、`youtube-automation-agent`、`ponytail`、`caveman`、`multica`、`OpenShell`、`webcodex` 等已有页面或历史记录，本轮去重。`search-layer` 近一周多源检索返回 0 条可用候选，证据透明降级到官方 Trending、API、README、docs、manifest、release、package 与 LICENSE。X 可追溯 Tencent AI 的 BrowserSkill 发布帖 URL，但直连返回 403，未写实时互动量；Instagram 仅保留宽泛标签；YouTube 可识别 BrowserSkill、fugleramme、Strands 与 Gentle-AI 四条视频并读取动态日期 / views / likes，未构造跨平台排名。后续以测试 browser profile、双用户本地控制面、录音金标、跨 SDK 只读任务、冻结金融来源、公开副本仓库、KVM 对抗环境和可丢弃用户配置分别验证权限、隔离、识别、harness、引用、数据使用、sandbox 与 telemetry / 恢复边界。

- 2026-09-16：新增 `ASC`、`awesome-claude-skills`、`Vane`、`youtube-automation-agent`、`LocalMiniDrama`、`SparkyFitness` 项目说明与当日热点日报。官方 GitHub 综合 / Python / TypeScript / JavaScript Trending 抓取时分别约为 +122、+80、+96、+62、+28、+55 当日 stars；REST API 快照分别为 1,138/194/6（Apache-2.0、package `0.1.0`、无 Release）、75,107/8,689/1,461（API `NOASSERTION`、根目录无 LICENSE、无 Release，当前 checkout 有 864 个 `SKILL.md`）、36,890/4,086/352（MIT、`v1.12.2`）、3,490/1,013/15（MIT、main package `2.10.0`，最新 GitHub Release 仍为 `v2.4.0`）、1,676/420/28（MIT、`v1.2.8`）和 6,002/367/154（API `NOASSERTION`、自定义非商业 source-available、`v1.7.1`；均为 stars/forks/open issues）。六者归入现有分类，首页项目总数重算为 `671`；`open-code-review`、`colibri`、`VoiceStudio`、`OpenResearch`、`DeskcommCRM`、`LibreChat`、`atlas`、`archify`、`security-audit-skill`、`Agent-Reach`、`Claude-Red`、`MiroFish`、`ai-agent-book`、`YuE`、`OpenMontage`、`TradingAgents`、`ux-ui-agent-skills`、`WeKnora`、`CubeSandbox`、`rtk`、`RuView`、`worktrunk`、`git-ai`、`codex` 等已有页面或历史记录，本轮去重。`tech-leads-club/agent-skills` 与 `thesysdev/openui` 分别和既有 `addyosmani/agent-skills`、`wandb/openui` 目录冲突，继续等待 owner-aware slug 规则。`search-layer` 近一周多源检索返回 0 条可用项目结果，证据降级到官方 Trending、API、README、docs、manifest、release 与 LICENSE。X 只取得可由 GitHub profile / README 交叉识别的账号与透明搜索入口；Instagram 只保留宽泛标签；YouTube 可识别 Awesome Claude Skills 与 SparkyFitness 两个项目视频，但日期/指标不完整且不构造跨平台排名。后续分别用自建 APK、最小 skill allowlist、引用金标、测试频道、自有视频素材和合成健康数据验证逆向、供应链、检索、发布、外发与高敏感数据边界。

- 2026-09-15：新增 `oh-my-hermes`、`no-ai-slop`、`eigenwise-toolshed`、`ux-ui-agent-skills`、`zeroclaw` 项目说明与当日热点日报。官方 GitHub 综合 / Python / JavaScript / Rust Trending 抓取时分别约为 +52、+448、+25、+63、+22 当日 stars；REST API 快照分别为 2,009/161/13（MIT、`v2.0.3`，产品 A/B 章节明确尚无发布 measured run）、9,528/687/22（MIT、`v1.0.6`，main 最近 push 2026-09-02）、247/26/8（MIT、`v3.566.0`）、1,306/134/14（MIT、`v2.10.0`，GitHub description 的 38 gates 与 README 的 41 gates 存在更新时差）和 32,809/4,942/807（API Apache-2.0，Cargo/README 为 MIT OR Apache-2.0，`v0.8.5`；均为 stars/forks/open issues）。五者归入现有分类，首页项目总数重算为 `665`；`MiroFish`、`Agent-Reach`、`project-nomad`、`TencentDB-Agent-Memory`、`VoxCPM`、`AI-Engineering-Coach`、`DeskcommCRM`、`TradingAgents`、`OpenMontage`、`YuE`、`VoiceStudio`、`OpenResearch`、`transformers`、`open-code-review`、`atlas`、`worktrunk`、`llmfit` 等已有页面或历史记录，本轮去重。`flowsint` 虽约 +279 当日 stars，但上游定位为通用 OSINT 图谱调查工具，缺少 AI 核心证据，本轮未收录；`tech-leads-club/agent-skills` 继续等待 owner-aware slug 规则。`search-layer` 的近一周和项目级跨平台检索均返回 0 条可用结果，证据降级到官方 Trending、API、README、docs、manifest、release 与 LICENSE。X 只取得由上游/GitHub profile 交叉识别的账号和搜索入口；Instagram 只有宽泛 topic；YouTube 可读取两个项目级与三个主题/历史视频的动态日期、views/likes，但没有统一口径，未构造跨平台排名。后续以可丢弃 profile、金标文本、测试订阅、真实框架组件和无凭据 agent 环境分别验证 workflow 状态、语义保持、plugin 数据流、render gate 与 sandbox/network 边界。

- 2026-09-14：新增 `AI-Engineering-Coach`、`dictionary-of-ai-coding`、`tradingview-mcp`、`gpt-load`、`git-ai` 项目说明与当日热点日报。官方 GitHub TypeScript / JavaScript / Go / Rust Trending 抓取时分别约为 +184、+207、+21、+80、+56 当日 stars；REST API 快照分别为 4,021/552/40（MIT、无 Release、根 package `0.1.0`，README/package 的 VS Code 最低版本不一致）、4,567/527/20（API 无 SPDX、根目录无 LICENSE、无 Release）、6,166/2,674/245（无 Release，API `NOASSERTION`、根 LICENSE 为 MIT 加额外声明，README/RESEARCH 工具数为 78/84）、6,722/724/15（MIT、`v2.0.0-rc.17`，2.0 不能原地迁移 1.x）和 2,683/291/213（Apache-2.0，Release `v1.7.5`、main package `1.7.6`；均为 stars/forks/open issues）。五者归入现有分类，首页项目总数重算为 `660`；`colibri`、`gods-eye-view`、`DeskcommCRM`、`OpenMontage`、`system_prompts_leaks`、`pentagi`、`YuE`、`OpenResearch`、`VoiceStudio`、`Claude-Red`、`open-code-review`、`MathModelAgent`、`hyperresearch`、`worktrunk`、`WeKnora`、`DeepSeek-Reasonix` 等已有页面或历史记录，本轮去重。`tech-leads-club/agent-skills` 因与现有 `addyosmani/agent-skills` 目录同名而仅在日报记录，等待 owner-aware slug 规则，未覆盖错误上游。`search-layer` 近一周检索返回 0 条可用项目结果，证据降级到官方 Trending、API、README、research/privacy 文档、release 与 LICENSE。X 只取得可识别 profile/search；Instagram 只取得宽泛 topic 入口；YouTube oEmbed 可确认 AI Engineer Coach、TradingView MCP 与 Git AI 三条视频的标题/作者但未提取同口径日期或播放量，均不构造跨平台排名。后续用脱敏 session、固定词条来源、loopback CDP、低额度测试 key/独立数据卷和合成 Git 归因仓库分层验证。

- 2026-09-13：新增 `DeskcommCRM`、`Claude-Red`、`YuE`、`book-to-skill`、`hyperresearch`、`worktrunk`、`OpenContext`、`CubeSandbox` 项目说明与当日热点日报。官方 GitHub 综合 / Python / TypeScript / JavaScript / Rust / Go Trending 抓取时分别约为 +505、+99、+193、+289、+712、+137、+48、+19 当日 stars；REST API 快照分别为 1,780/548/120（`v1.19.0`、MIT）、3,572/550/12（`v0.3.0`、MIT）、7,263/820/11（`yue2-v0.1.6`，源码 Apache-2.0、权重 CC BY-NC 4.0）、30,264/3,140/21（`v1.4.0`、MIT）、3,019/286/11（`v0.11.1`、MIT）、7,211/256/39（`v0.77.0`，API `NOASSERTION`、根 LICENSE 为 MIT OR Apache-2.0）、1,122/71/8（`desktop-v0.2.7`、MIT，main 最近 push 2026-06-16）和 12,185/1,108/130（`v0.7.1`，API `NOASSERTION`、根 LICENSE 为 Apache-2.0 加第三方清单；均为 stars/forks/open issues）。八者归入现有分类，首页项目总数重算为 `655`；`gods-eye-view`、`CloddsBot`、`system_prompts_leaks`、`MathModelAgent`、`llm_wiki`、`PI-Desktop`、`agent-native`、`OpenResearch`、`llmfit`、`pentagi` 等已有页面或历史记录，本轮去重。`search-layer` 近一周检索返回 0 条可用项目结果，证据降级到官方 Trending、API、README、docs、release 与 LICENSE。X 可用 oEmbed 识别 Worktrunk 2025-12-30 作者原帖，YouTube 可识别 README 引用的第三方视频；Deskcomm YouTube channel 可读但 Instagram profile 返回登录/429，CubeSandbox 上游所列 X 入口当前 404，其余只保留透明搜索入口，均不构造同日跨平台排名。后续以合成客户、授权靶场、开放许可文档、固定音乐模型、disposable repo、恶意 sandbox 样例和单项目非敏感 context 分层验证。

- 2026-09-11：新增 `gods-eye-view`、`CloddsBot`、`OmniRoute`、`colibri`、`llm_wiki`、`webcodex` 项目说明，更新既有 `openresearch-cli` 以跟随上游仓库改名为 `OpenResearch`，并新增当日热点日报。官方 GitHub 综合 / TypeScript / JavaScript / Rust Trending 抓取时分别约为 +1,588、+299、+591、+130、+94、+129、+185 当日 stars；REST API 快照分别为 24,111/5,020/178（`v0.1.1`，API `NOASSERTION`、源码 MIT、第三方数据/资产另计）、1,605/253/30（`v1.9.0`、MIT）、64,195/8,992/653（GitHub `v3.8.50`、根 package `3.8.51`、MIT）、27,434/3,005/114（`v1.10.2`、Apache-2.0）、18,066/2,098/257（`v0.6.11`，API `NOASSERTION`、根 GPL-3.0）、650/81/4（`v0.4.1`、Apache-2.0）和 982/77/11（`v0.1.122`、MIT，均为 stars/forks/open issues）。六个新项目归入现有分类，首页项目总数重算为 `647`；`i-have-adhd`、`teamai-cli`、`superpowers`、`llmfit`、`diagram-design`、`awesome-gpt-image-2`、`OpenMAIC`、`PI-Desktop`、`openai/skills`、`TradingAgents`、`context-mode` 等已有页面或历史记录，本轮去重。`search-layer` 近一周多源检索返回 0 条可用候选，证据降级到官方 Trending、API、README、docs、release 与 LICENSE。X 可读取 God's Eye View 的两条项目级 oEmbed；Instagram 可读取 OmniRoute 三条较早第三方 reel 的动态互动 metadata；YouTube 可确认三条项目视频标题，其中一条 Shorts 可读取动态 views，均未合并为同日跨平台排名。后续仅在无敏感副本/testnet/mock scheduler 中验证空间数据标签、交易 action gate、多 provider 路由/压缩、MoE cold/warm I/O、wiki citation/error propagation、WebCodex authority 与科研作业状态。

- 2026-09-10：新增 `editor`、`PI-Desktop`、`prime-agent`、`fff`、`open-code-review`、`lark-cli`、`all-agentic-architectures` 项目说明与当日热点日报。官方 GitHub 综合 / TypeScript / Rust / Go / Jupyter Notebook Trending 抓取时分别约为 +171、+393、+124、+107、+61、+27、+126 当日 stars；REST API 快照分别为 22,876/2,893/48（API 稳定 `v0.9.1`、MIT，另有更新的 CLI / skills prerelease）、1,634/153/45（`v0.14.5`、LGPL-3.0，main package `0.14.6-rc.4`、Early Preview）、20,412/2,238/104（`v0.9.4`、MIT）、10,657/443/90（`v0.10.6`、MIT）、22,148/1,653/166（`v1.11.7`、Apache-2.0）、17,098/1,376/665（`v1.0.94`、MIT）和 4,464/761/10（`v0.3.0`、MIT，main 最近 push 2026-06-22，均为 stars/forks/open issues）。七者归入现有分类，首页项目总数重算为 `641`；`i-have-adhd`、`teamai-cli`、`superpowers`、`text-to-cad`、`diagram-design`、`TradingAgents`、`ai-engineering-from-scratch`、`openai/plugins`、`awesome-gpt-image-2`、`ECC`、`voicebox`、`hyperframes`、`OpenHands`、`ruflo`、`supermemory`、`context-mode`、`magika`、`rtk`、`RuView`、`agent-browser` 等已有页面或历史记录，本轮去重。`search-layer` 近一周多源检索返回 0 条可用项目结果，证据降级到官方 Trending、API、README、docs、release 与 LICENSE。X 只取得 Pascal profile、fff 的 2026-04-07 上游技术帖和搜索壳层；Instagram 三个宽泛标签页提供动态库存，另两个入口返回登录 / 429；YouTube 可读取 Prime Agent、Pascal、OpenCodeReview、Lark CLI、fff 的项目 / 主题视频，但不与 GitHub stars 合并。后续在副本项目、受限用户、固定模型 / 仓库、测试 tenant 和多随机种子环境中分别验证版本 / scene 回读、插件与长期 harness、检索内存 / 正确率、code-review precision / recall、OAuth 写入和 architecture benchmark。

- 2026-09-09：新增 `i-have-adhd`、`teamai-cli`、`notfair-plugin`、`agentic-api`、`superplane`、`feynman` 项目说明与当日热点日报。官方 GitHub 综合 / Python / TypeScript / Rust / Go Trending 抓取时分别约为 +422、+1,215、+51、+22、+244、+268 当日 stars；REST API 快照分别为 30,225/1,845/31（MIT、无 GitHub release、根 package `0.2.0`）、2,311/153/26（`v0.23.0`，API `NOASSERTION`、根 LICENSE MIT）、3,680/467/14（MIT、无 GitHub release）、232/62/67（`v0.5.0`、Apache-2.0）、6,308/629/609（`v0.30.0`、Apache-2.0、beta）和 9,233/1,053/6（`v0.3.48`、MIT、main package `0.3.49`，均为 stars/forks/open issues）。六者归入现有分类，首页项目总数重算为 `634`；`diagram-design`、`openai/skills`、`ECC`、`hyperframes`、`marketingskills`、`superpowers`、`andrej-karpathy-skills`、`camofox-browser`、`browser-use`、`context-mode`、`AutoHedge`、`9router`、`ponytail`、`Open-Generative-AI`、`openwhispr`、`OpenBidKit_Yibiao`、`open-science`、`OmniVoice`、`WeKnora`、`RuView`、`caveman` 等已有页面或历史记录，本轮去重。`search-layer` 近一周多源检索返回 0 条可用项目结果，证据降级到官方 Trending、API、README、ROADMAP、CHANGELOG、release 与 LICENSE。X 只取得搜索壳层和 SuperPlane 官方 profile；Instagram 三个主题页只给动态标签库存；YouTube 可读取项目 / 主题视频的动态播放量，但未写成统一项目热度。后续用固定任务集、测试组织、脱敏 export、mock tools / vLLM、低后果 backlog 和熟悉论文，分别验证输出遗漏、团队级同步供应链、广告写 gate、gateway state/tool ownership、软件工厂幂等与科研证据分级。

- 2026-09-08：新增 `camofox-browser`、`cve-mcp-server`、`claude-ads`、`funes`、`WeKnora`、`OpenBidKit_Yibiao`、`openai-plugins` 项目说明与当日热点日报。官方 GitHub 综合 / Python / JavaScript / Rust / Go Trending 抓取时分别约为 +285、+46、+94、+42、+156、+93、+45 当日 stars；REST API 快照分别为 9,645/1,012/125（特殊 release 标签 `camoufox-backup-380139564`、MIT）、1,473/251/12（`v0.2.0`，API / LICENSE Apache-2.0 但 README badge 写 MIT）、8,981/1,339/39（`v2.0.1`、MIT）、260/18/6（`v1.3.0`、Apache-2.0）、21,693/3,143/674（`v0.8.0`，API `NOASSERTION`、根 LICENSE 为 MIT + 第三方清单）、2,834/733/49（`v2.25.27`、AGPL-3.0）和 5,475/788/39（无 release、无根 LICENSE、最新 push 2026-08-28，均为 stars/forks/open issues）。七者归入现有分类，首页项目总数重算为 `628`；`ECC`、`marketingskills`、`AutoHedge`、`hyperframes`、`markitdown`、`context-mode`、`deer-flow`、`openai/skills`、`ruflo`、`jcode`、`RuView`、`gstack`、`everything-claude-code`、`OmniVoice`、`agent-browser`、`LocalAI`、`github-mcp-server` 等已有页面或历史记录，本轮去重。`search-layer` 近一周多源检索返回 0 条可用项目结果，证据降级到官方 Trending、API、README、CHANGELOG、release、LICENSE 与 marketplace。X 只返回登录 / 客户端壳层；Instagram 一个标签重定向登录、两个只返回热门页；YouTube 可读取 OpenAI 官方 plugin 视频及若干第三方主题 / 项目视频的动态播放量，但未写成统一项目热度。后续在假账号 / mock provider / 脱敏 export / 两租户 sandbox 中分别验证浏览器、CVE 评分、广告写 gate、session secret、RAG 权限和标书漏检，并逐阅 plugin manifest / 权限 / 许可差异。

- 2026-09-07：新增 `marketingskills`、`openwhispr`、`AutoHedge`、`METATRON`、`experiential`、`wigolo`、`Konnect` 项目说明与当日热点日报。官方 GitHub Trending 抓取时分别约为 +355、+225、+137、+73、+568、+96、+31 当日 stars；REST API 快照分别为 47,481/7,384/106（`v2.11.1`、MIT）、7,316/929/333（`v1.9.2`、MIT）、4,684/774/17（MIT、无 release、最新 push 2026-05-11）、3,962/792/18（MIT、无 release、最新 push 2026-04-11）、1,921/103/32（`v0.7.44`、Apache-2.0）、5,132/410/60（API `NOASSERTION`、仓库 AGPL-3.0-only）、469/74/63（`v0.11.0`、AGPL-3.0 + commercial，均为 stars/forks/open issues）。七者归入现有分类，首页项目总数重算为 `621`；`ECC`、`mattpocock/skills`、`diagram-design`、`hermes-agent`、`openai/skills`、`opencode`、`humanizer`、`ponytail`、`ruflo`、`magnitude`、`open-science`、`hyperframes`、`rtk`、`context-mode`、`text-to-cad`、`Hands-On-AI-Engineering` 等已有页面或记录，本轮去重。`search-layer` 近一周多源检索返回 0 条可用项目结果，证据降级到官方 Trending、API、README、release、LICENSE 与 GitHub HydraFusion 官方博客。X 使用 wigolo/AutoHedge 上游账号和搜索入口，YouTube 使用 AutoHedge/GitHub 频道及搜索入口，Instagram 两个标签被登录/429 限制、一个只返回热门标签页；均未声称同日项目级互动量。后续隔离验证 marketing skills 供应链、openwhispr 数据流、wigolo 引用/注入、experiential 完整成本与 telemetry、AutoHedge mock execution、METATRON 授权范围和 Konnect 工程检查闭环。

- 2026-09-06：新增 `OmniVoice`、`context-mode`、`agent-teams-ai`、`lazycodex`、`dive-into-llms` 项目说明与当日热点日报。官方 GitHub Trending 抓取时分别约为 +83、+36、+19、+10、+186 当日 stars；REST API 快照分别为 9,910/1,609/58（代码 Apache-2.0、模型卡称预训练权重 CC-BY-NC）、20,402/1,486/210（API `NOASSERTION`、仓库 ELv2）、2,069/348/32（AGPL-3.0）、3,396/214/19（MIT）、52,004/6,216/15（根目录无 LICENSE，均为 stars/forks/open issues）。五者归入现有分类，首页项目总数重算为 `614`；`mattpocock/skills`、`ECC`、`ponytail`、`hermes-agent`、`anthropics/skills`、`diagram-design`、`opencode`、`ruflo`、`humanizer`、`magnitude`、`SkillSpector`、`Sequoia-X`、`miles`、`academic-research-skills`、`sglang`、`VoiceStudio` 等已有页面或记录，本轮去重。`search-layer` 近一周多源检索返回 0 条可用项目结果，证据降级到官方 Trending、API、README、release、LICENSE、模型卡和论文。X 使用 LazyCodex README 引用帖与搜索入口，YouTube 使用 context-mode README 直链 demo 与搜索入口，Instagram 仅保留标签入口；均未声称同日项目级互动量。后续对 context-mode 做 token/正确率 A/B，隔离审计 LazyCodex 的用户级改动，在测试仓库验证 agent-teams-ai 的冲突/审批/预算，以授权声音集验证 OmniVoice，并逐章刷新 dive-into-llms 的依赖与许可。

- 2026-09-05：新增 `miles`、`loopx`、`text-to-cad`、`MathModelAgent`、`OB1`、`Hands-On-AI-Engineering`、`agentdesktop` 项目说明与当日热点日报。前六个项目在官方 GitHub Trending 抓取时分别约为 +55、+82、+88、+47、+10、+76 当日 stars；REST API 快照分别为 2,545/442/955（Apache-2.0）、5,606/501/60（Apache-2.0）、14,337/1,520/18（MIT）、4,161/360/31（API 无 SPDX，README 限个人非商业使用）、4,557/879/211（API `NOASSERTION`，仓库为 FSL-1.1-MIT）、3,137/814/8（API 无 SPDX，README 声明 MIT 但根目录缺 LICENSE，均为 stars/forks/open issues）。`agentdesktop` 依据 Solo.io 9 月 3 日官方发布和 `v0.1.0` 收录，API 为 78/9/17、Apache-2.0，未写成 Trending 排名。七者归入现有分类，首页项目总数重算为 `609`；`mattpocock/skills` 已有历史日报覆盖，`ponytail`、`ECC`、`anthropics/skills`、`humanizer`、`hermes-agent`、`caveman`、`magnitude`、`VoiceStudio`、`timesfm`、`opencode`、`diagram-design` 等已有页面或记录，本轮去重。多源近一周检索返回 0 条可用项目候选，证据降级到 Trending、API、README、release 与官方发布。X 只采用上游链接账号/搜索入口，YouTube 与 Instagram 仅保留搜索/标签入口；均未声称同日项目级互动量。后续验证 Miles 训练闭环、LoopX 长时程 gate / quota、agentdesktop 身份与配置边界、CAD 物理安全、数学建模证据和 OB1 记忆隐私，并设计 owner-aware slug 解决多个 `skills` 同名仓库冲突。

- 2026-09-04：新增 `humanizer`、`portless`、`nodeterm`、`magnitude`、`skills-manager`、`ui-skills`、`skills-hub`、`deep-swe`、`Personal-AI-Router` 项目说明与当日热点日报。前八个项目在官方 GitHub Trending 抓取时分别约为 +1,214、+498、+246、+130、+69、+46、+43、+21 当日 stars；REST API 快照分别为 41,425/3,546/31（MIT）、12,046/394/125（Apache-2.0）、1,682/173/50（API `NOASSERTION`，README/LICENSE 为 BUSL-1.1）、1,921/142/13（Apache-2.0）、4,399/373/191（MIT）、8,052/363/13（MIT）、1,562/172/5（MIT）、1,592/106/72（Apache-2.0，均为 stars/forks/open issues）。NVIDIA `Personal-AI-Router` 依据 9 月 3 日官方发布说明收录，API 为 66/6/0、`v0.1.1`、Apache-2.0，未写成 Trending 排名。九者归入现有分类，首页项目总数重算为 `602`，并补回“最近日报”中遗漏的 9 月 3 日入口；`ponytail`、`VoiceStudio`、`timesfm`、`hermes-agent`、`skills`、`caveman`、`ECC`、`graphify`、`orca`、`pi`、`gstack`、`agent-browser` 等候选已建档，本轮去重。`search-layer` 近一周多源检索返回 0 条可用项目结果，证据降级到 Trending、API、README、release 和 NVIDIA 官方博客。X 仅使用上游链接账号，YouTube 使用 Skills Manager README 引用视频及搜索入口，Instagram 仅保留标签入口；均未声称同日项目级互动量。后续验证 skills 供应链的版本/回滚、本地推理的真实质量与网络边界、Nodeterm/Portless 的系统权限和远程表面，以及 DeepSWE 的污染、成本与人工补丁质量。

- 2026-09-03：新增 `atlas`、`arcbox`、`Sequoia-X`、`geo-seo-claude`、`agent-browser`、`sie`、`superset`、`BrowserOS` 项目说明与当日热点日报。官方 GitHub Trending 抓取时分别约为 +895、+506、+138、+96、+88、+61、+48、+45 当日 stars；REST API 快照分别为 2,845/186/21（MIT）、2,346/58/42（MIT OR Apache-2.0）、6,020/1,243/22（README 声明 MIT，但无独立 LICENSE 且 API 未识别 SPDX）、10,169/1,568/25（MIT）、41,801/2,786/677（Apache-2.0）、3,038/299/17（Apache-2.0）、13,668/1,242/609（Elastic License 2.0）和 13,503/1,421/89（AGPL-3.0，均为 stars/forks/open issues）。八者归入现有分类，首页项目总数重算为 `593`；`ponytail`、`VoiceStudio`、`openclaude`、`hermes-agent`、`academic-research-skills`、`ECC`、`pdf-inspector` 等候选已建档，本轮去重。多源近一周检索返回 0 条可用结果，项目证据降级到官方 Trending、API、README、release、changelog 与站点；X 使用 BrowserOS / Superset 官方账号，YouTube 使用 BrowserOS 官方演示与 SIE 上游引用的技术演讲，Instagram 仅保留标签入口，未将社媒观察写成当日互动量。后续分别验证跨 agent 记忆与 worktree 冲突、浏览器提示注入和真实登录态、ArcBox microVM 边界、SIE 冷启动/LRU/多租户、GEO 分数校准，以及 Sequoia-X 的许可证与样本外成本后回测。

- 2026-09-02：新增 `openclaude`、`open-seo`、`robin`、`openresearch-cli`、`OpenShell` 项目说明与当日热点日报。官方 GitHub Trending 抓取时分别约为 +37、+517、+127、+88、+25 当日 stars；REST API 快照分别为 31,251/8,945/71（许可证为复合边界：原始派生部分受 Anthropic 商业条款约束，修改/新增部分在法律允许范围内按 MIT）、16,123/1,958/126（MIT）、6,921/1,299/15（MIT）、644/47/7（MIT）、8,475/1,251/549（Apache-2.0，均为 stars/forks/open issues）。五者归入现有分类，首页项目总数重算为 `585`；`OpenMAIC`、`minimind`、`pdf-inspector`、`video-use`、`scientific-agent-skills`、`academic-research-skills`、`awesome-design-md`、`ECC`、`crawl4ai` 等头部候选已建档，本轮去重。多源近期新闻检索返回 0 条可用候选，因此项目证据降级到官方 Trending、API、release、README 与官方文档；X 使用 OpenClaude/OpenSEO 账号和 Robin README 引用帖，YouTube 仅保留一个可回溯的 OpenShell 第三方实操与搜索入口，Instagram 仅保留受登录和排序影响的标签入口，未将社媒观察写成当日互动量。后续分别审查 OpenClaude 的派生许可/凭据/后台日志，用固定数据核对 OpenSEO 成本与口径，只在授权合成样本上测试 Robin，以同布局小实验验证 OpenResearch 远端/调度边界，并对 OpenShell 做 deny-by-default、恶意 skill、container/MicroVM 与升级回滚测试。

- 2026-09-01：新增 `ODS`、`reverse-skill`、`pdf-inspector`、`microduck_rl`、`VoiceStudio`、`Soup`、`paperclip` 项目说明与当日热点日报。官方 GitHub Trending 抓取时分别约为 +163、+1,439、+199、+384、+400、+349、+77 当日 stars；REST API 快照分别为 5,455/772/1,526（Apache-2.0）、33,077/4,489/19（MIT）、17,335/1,198/195（MIT）、1,119/193/15（代码 Apache-2.0，3D 模型另为 CC BY-SA-NC）、12,684/1,964/28（AGPL-3.0）、4,188/639/62（Apache-2.0）、79,765/14,632/5,442（MIT，均为 stars/forks/open issues）。七者均归入现有分类，首页项目总数重算为 `580`；`OpenMAIC`、`archify`、`scientific-agent-skills`、`ECC`、`video-use` 等候选已建档，本轮去重。多源新闻检索返回 0 条可用候选，因此项目证据降级到官方 Trending、API 与 README；X 使用 Paperclip 官方账号和 Grok Imagine 官方规则，YouTube 使用 ODS/Soup 上游演示，Instagram 仅保留受登录与排序影响的标签入口，未将社媒搜索或视频写成当日互动量。后续分别验证 ODS 安装/恢复、PDF golden set、安全靶场路由、Microduck 真机保护、VoiceStudio 声音授权、Soup 显存/质量与 Paperclip 的 heartbeat/审批/隔离。

- 2026-08-31：新增 `OpenMAIC`、`patent-disclosure-skill`、`freellmapi` 项目说明与当日热点日报。官方 GitHub Trending 快照显示约 +4,468、+38、+505 当日 stars；REST API 快照分别为 23,865/4,479/218（MIT）、5,628/696/8（MIT）与 22,738/3,148/85（MIT，均为 stars/forks/open issues）。三者分别归入 AI 学习与教育资源、办公/商业与行业应用、模型/训练/推理基础设施；首页项目总数重算为 `573`。`scientific-agent-skills`、`archify`、`heretic` 等 Trending 候选已建档，本轮去重。X、Instagram、YouTube 只保留 OpenMAIC、免费模型路由、AI 专利和 agent 安全的主题搜索/标签入口，未独立核验项目级原帖、发布时间或互动量；OpenMAIC 上游 README/API 为 MIT，但官方站点仍有 AGPL 旧表述，已列入许可证复核风险。后续分别用公开/合成材料回归课堂生成、用脱敏案件核验专利证据与版本回滚、用低额度测试 key 测量 FreeLLMAPI 路由/回退/日志删除，并保持演示与运行结论边界。

- 2026-08-28：新增 `Megatron-LM`、`cutlass`、`OpenBB`、`transformers`、`fiftyone`、`datahub` 项目说明与当日日报。官方 GitHub Trending 快照显示它们分别约为 +16、+16、+58、+48、+4、+12 当日 stars；REST API 快照分别为 17,634/4,423/1,248（API SPDX 为 NOASSERTION，仓库 LICENSE 含 NVIDIA 条款）、10,328/2,049/695（仓库 LICENSE.txt 为 BSD-3-Clause）、72,384/7,466/108（README/LICENSE 为 AGPLv3，API SPDX 为 NOASSERTION）、164,515/34,386/2,405（Apache-2.0）、11,044/816/673（Apache-2.0）与 12,597/3,676/1,261（Apache-2.0）。六者分别归入模型、训练与推理基础设施、办公/行业应用和 RAG/检索；首页项目总数重算为 `570`。langchain 与 milvus 同在官方 Trending 但已有建档，本轮去重。X、Instagram、YouTube 的项目级原帖和互动量未独立核验，仅保留平台搜索/标签入口；另记录 OpenAI Hugging Face 安全事件和 Google Gemini Live 任务委派为近期可追溯讨论主题，未把社媒搜索结果写成传播结论。

- 2026-08-27：新增 `archify`、`garden-skills`、`ai-job-search`、`marin` 项目说明与当日热点日报。GitHub Trending 抓取时分别约为 +1,002、+537、+1,299、+130 当日 stars；REST API 快照分别为 17,804/1,232/30（stars/forks/open issues，MIT）、10,898/1,387/16（MIT）、36,428/12,407/5（MIT）与 2,443/212/568（Apache-2.0）。四者均归入现有分类，首页项目总数重算为 `564`。`free-claude-code`、`claude-plugins-official`、`awesome-agent-skills` 等候选已存在或与现有条目重叠，未重复创建。X、Instagram、YouTube 本轮未独立核验项目级原帖或互动量，仅保留可追溯搜索/标签入口。后续分别以固定 commit 核验 Archify 图形事实性、隔离安装 Garden Skills、以合成个人资料审计 AI Job Search 的隐私与自动提交边界，并用 CPU TinyStories 复现 Marin 的最小实验。

- 2026-08-26：新增 `maka`、`claude-obsidian` 项目说明与当日热点日报。GitHub Trending 抓取时分别约为 +538、+810 当日 stars；REST API 快照分别为 3,301/327/285（stars/forks/open issues，Apache-2.0）与 12,674/1,380/135（MIT），上游均在 2026-08-25 有提交。前者归入 Coding Agents 与终端助手，记录本地 Runtime Host、审批、可恢复执行事实与 eval；后者归入记忆层与个人 AI 基础设施，记录可审阅的来源/主张/Obsidian vault 工作流。首页分类、最新日期与实际项目数同步为 `560`。`awesome-gpt-image-2`、`openhuman`、`needle` 已建档，不重复创建。X、Instagram、YouTube 未独立核验同项目原帖或互动量，只保留搜索/标签观察入口。后续以无敏感 fixture 验证 Maka 的权限/恢复/评测，以副本 vault 验证 claude-obsidian 的来源、写入、回滚和数据出口。

- 2026-08-25：新增 `Evaan_Personal_Intelligence_Engine`、`sessiontrove` 项目说明与当日热点日报。GitHub REST API 核验两者均创建于 2026-08-24；快照分别为 10/0/0（stars/forks/open issues，API 未声明 SPDX 许可证）与 4/1/1（MIT）。均仅作为早期开发者信号：前者是本地 persona、规则式语气与 JSON 会话状态的聊天样例，后者归档多个 coding agent 的原始本地会话。两者归入记忆层与个人 AI 基础设施；首页分类、最新日期与实际项目数同步为 `558`。X、Instagram、YouTube 未独立核验同项目原帖或互动量，仅保留观察入口。后续分别用虚构数据测 Evaan 的删除/恢复/误判与性能，并在可丢弃 profile 上核验 sessiontrove 的发现、权限、恢复、加密和保留期策略后再处理真实会话。

- 2026-08-24：新增 `aura`、`agent_tutorial` 项目说明与当日热点日报。GitHub REST API 核验两者均创建于 2026-08-23，快照均为 3 stars、0 forks、0 个开放 issue、Apache-2.0；均明确标记为早期开发者信号，不是 Trending 或社媒热度。前者归入模型、训练与推理基础设施，后者归入 AI 学习与教育资源；首页分类、最新日期与实际项目数同步为 `556`。多源搜索层无可用新闻结果，X、Instagram、YouTube 未独立核验项目级原帖或互动量，仅保留可追溯观察入口。后续分别独立复现 `aura` 的内存约束/质量边界，并逐章核验 `agent_tutorial` 的依赖、密钥处理、测试和对抗评测。

- 2026-08-23：新增 `scroll-craft`、`clipfactory`、`netwalk` 项目说明与当日热点日报。GitHub REST API 快照分别约为 57/9、44/7、39/8 stars/forks，均创建于 2026-08-22，属于早期开发者信号而非 GitHub Trending 排名；`scroll-craft`、`netwalk` 为 MIT，`clipfactory` 的 API SPDX 为 `NOASSERTION`，但 README/LICENSE 标示 Elastic License 2.0，须以 LICENSE 与实际用途独立核验。主题覆盖可验证的滚动网页设计、可编辑的本地短视频生成流水线和受授权范围内的只读网络巡检。首页项目总数重算至 `554`。X、Instagram、YouTube 未独立核验同项目原帖或互动量，仅保留可追溯观察入口。后续应实测 scroll-craft 的无障碍/性能与 macOS 兼容性，以 fake provider 审计 ClipFactory 的网络、密钥、费用与素材权利，并仅在书面授权的隔离网络审计 netwalk 的命令策略、范围限制和配置脱敏。

- 2026-08-22：新增 `claudish-to-english`、`GamePhanes`、`modelprint` 项目说明与当日热点日报。GitHub REST API 快照分别约为 579/61、85/1、29/3 stars/forks，均为 MIT；三者均创建于 2026-08-21，因此是早期开发者信号而非 GitHub Trending 排名。主题覆盖 Claude Code 显示层可读性改写、Godot 游戏 coding-agent 的确定性评测、以及 OpenAI 兼容端点的基础设施指纹。首页项目总数重算至 `551`。X、Instagram、YouTube 未独立核验同项目原帖或互动量，仅保留可追溯观察入口。后续应以副本工程实测 GamePhanes 的断言覆盖与隔离边界，隔离审查 claudish 的 hook/云端数据流，并在获得供应商书面许可的前提下验证 modelprint 的误判、路由噪声和 API key 使用边界。

- 2026-08-21：新增 `obsidian-skills`、`modly` 项目说明与当日热点日报。GitHub REST API 快照分别约为 46.9k/3.4k、7.0k/671 stars/forks；前者许可证 MIT，后者 API 字段为 `NOASSERTION`，与 README 的 MIT 表述存在待独立核验差异。Trending 页面抓取时分别显示约 +292、+118 当日 stars，仅作为短期公开关注度。前者归入 Agent 框架与技能生态，覆盖 Obsidian Markdown、Bases、JSON Canvas、CLI 和网页抽取；后者归入语音、视频与多模态，覆盖本地 GPU 图像/提示词到 3D mesh、工作流、扩展和 CLI。首页项目总数重算至 `548`。`holaOS`、`LTX-2`、`Switchyard`、`agency-agents` 等 Trending 候选已建档，未重复创建。X、Instagram、YouTube 未独立核验同项目原帖或互动量，仅保留可追溯观察入口。后续用复制 vault 回归 agent 写入的链接/属性/Canvas 正确性，以有权使用图像验证 Modly 的网格质量、导出和失败恢复，并审计每一个外部扩展的许可、脚本和网络权限。

- 2026-08-20：新增 `munder-difflin` 项目说明与当日热点日报。GitHub REST API 快照约为 2.7k stars、318 forks、55 个开放 issue；创建于 2026-05-31、2026-08-19 有上游推送，API 许可证字段为 `NOASSERTION`（README 徽标为 MIT，仍须核验实际 LICENSE）。Trending 页面抓取时显示约 +797 个当日 stars，仅记录为短期公开关注度。项目归入 Coding Agents 与终端助手，因其将已有终端 agent CLI、PTy、文件型消息/记忆、任务板与人工门控合并为本地桌面 harness；首页项目总数重算至 `546`。`OpenViking`、`Anthropic-Cybersecurity-Skills`、`superpowers`、`omlx`、`career-ops` 等 Trending 候选已建档，未重复创建。X、Instagram、YouTube 未独立核验同项目原帖或互动量，仅保留可追溯观察入口。后续优先用无敏感仓库测量协作成功率、成本、冲突和人工返工，并审计 PTY、worktree、记忆、webhook 和自动更新权限。

- 2026-08-19：新增 `omlx`、`ai-agent-book`、`sprix-sage-router` 三个项目说明与当日热点日报。GitHub REST API 快照分别约为 19.4k/1.7k、39.1k/4.3k、153/9 stars/forks；许可证依次为 Apache-2.0、Apache-2.0、MIT。前两者为已有规模项目并在 2026-08-18 有上游提交，后者创建于 2026-08-18，明确只作为研究预览与早期公开关注信号记录。三者分别归入模型、训练与推理基础设施，AI 学习与教育资源，Agent 框架与技能生态；首页项目总数重算至 `545`。本轮 X、Instagram、YouTube 未独立核验同项目原帖或互动量，仅保留可追溯搜索/标签入口。后续优先在固定环境复测 oMLX，本地隔离跑书中少量实验，并用合成任务审计 SAGE 的不可信报价、权限与回滚边界。

- 2026-08-18：新增 `ai-memory`、`llmfit` 两个项目说明与当日热点日报。GitHub REST API 快照分别约为 2.0k/192、32.2k/2.0k stars/forks，均为 MIT；Trending 页面抓取时分别显示约 +207、+239 个当日 stars。前者归入记忆层与个人 AI 基础设施，关注 hook 采集、敏感上下文、过期 handoff 与跨用户隔离；后者归入模型、训练与推理基础设施，需以固定模型、量化、runtime、并发和提示集对估计与实测 TTFT/tok/s/质量交叉验证。首页项目总数重算至 `542`。本轮 X、Instagram、YouTube 未独立核验同项目原帖或互动量，仅保留可追溯搜索/标签入口。

- 2026-08-17：新增 `unsloth`、`ToolJet`、`research-radar` 三个项目说明与当日热点日报。GitHub REST API 快照分别约为 72.5k/6.5k、40.0k/5.3k、5/0 stars/forks；许可证依次为 Apache-2.0、AGPL-3.0、MIT。Trending 页面当时显示 `unsloth` 约 +580、`ToolJet` 约 +446 个当日 stars；`research-radar` 创建于 2026-08-16，作为 v0.1 alpha 的早期开发者信号记录。三者归入模型、训练与推理基础设施，办公、商业与行业应用，RAG、检索与知识处理；首页项目总数重算至 `540`。X、Instagram、YouTube 未独立核验项目级原帖或互动量，只保留官方/主题观察入口。后续优先隔离复现 Unsloth 的本地模型指标，审计 ToolJet 的连接器/RBAC/部署义务，并用少量 allowlist 数据源验证 Research Radar 的去重、排序和 workspace 隐私边界。

- 2026-08-16：新增 `needle`、`ego-lite`、`diagram-design` 三个项目说明与当日热点日报。GitHub REST API 快照分别约为 6.1k/402、10.9k/557、18.6k/1.1k stars/forks，均为 MIT；Trending 页面抓取时分别显示约 551、546、1.6k 个当日 stars，均只记录为短期公开关注度。三者分别归入模型、训练与推理基础设施，Coding Agents 与终端助手，前端、UI 与 Agent 交互层；首页项目总数重算至 `537`。X、Instagram、YouTube 未独立核验项目级原帖或互动量，只保留官方/主题观察入口。后续优先以 mock tools 验证 Needle 的端侧指标，以专用 profile 审计 ego-lite 的身份/数据边界，并对 diagram-design 的品牌 URL 抽取、SVG/HTML 输出和无障碍做人工复核。

- 2026-08-15：新增 `AI-For-Beginners` 项目说明和当日热点日报。GitHub REST API 快照约为 64.9k stars、12.6k forks，MIT；Trending 页面抓取时显示约 155 个当日 stars，仅作短期公开关注度信号。项目是 12 周、24 课的入门课程，因不属于现有工具类分类，新增“AI 学习与教育资源”并同步首页导航与 AGENTS 分类基线；首页项目总数重算至 `534`。`speech-to-speech`、`openwork` 已建档，未重复创建。X、Instagram、YouTube 未独立核验同项目当日原帖/互动量，仅保留官方/主题观察入口。

- 2026-08-14：新增 `semantica` 与 `Switchyard` 两个项目说明和当日热点日报。GitHub REST API 快照分别约为 6.6k/693 与 1.2k/107 stars/forks，许可证分别为 MIT、Apache-2.0；Trending 页面抓取时分别显示约 727、408 个当日 stars，均只作观察时点的公开关注度信号。前者归入 RAG、检索与知识处理，关注 Context Graph、provenance、抽取误差与敏感数据治理；后者归入模型、训练与推理基础设施，需重点验证协议兼容、provider 数据流、凭据和 pre-alpha 的回滚路径。首页项目总数重算至 `533`。X、Instagram、YouTube 未独立核验项目级互动量，仅保留公开观察入口。

- 2026-08-13：新增 `speech-to-speech` 与 `openwork` 两个项目说明和当日热点日报。GitHub REST API 快照分别约为 12.4k/1.5k 与 21.9k/2.2k stars/forks；前者为 Apache-2.0，后者 API 返回 `NOASSERTION`，不能据“开源”宣传推断完整许可。GitHub Trending 页面抓取时分别显示约 627、916 个当日 stars。前者归入语音、视频与多模态，后者归入 Agent 框架与技能生态；首页项目数重算至 `531`。X、Instagram、YouTube 未独立核验项目级原帖/互动量，仅保留可打开观察入口。后续以授权音频测试 `speech-to-speech` 的打断、延迟和数据流；以只读测试组织审计 OpenWork 的 OAuth scopes、能力执行与许可证/发行条款。

- 2026-08-12：新增 `chatbot-template`、`HERO-Anti-OverDefense`、`toolpermit`、`ai-nuclear-spectroscopy`、`agent-link` 5 个项目说明和当日日报。GitHub REST API 核验它们均创建于 2026-08-11、约 22--387 stars，许可证分别为 MIT、MIT、Apache-2.0、Apache-2.0、MIT；均明确作为早期开发者信号。主题覆盖 agent UI 模板、任务范围约束、MCP 工具审批审计、证据型科学工作流与跨机 coding-agent 加密协作；首页分类和项目总数同步至 `529`。X、Instagram、YouTube 的定向公开搜索未返回可独立核验的同项目互动量，仅保留观察入口。后续验证 chatbot 的认证/成本、ToolPermit 策略与脱敏、HERO 安全例外、agent-link 分支/密钥/transcript 边界，并将核谱项目限定在合成 benchmark。

- 2026-08-11：新增 `ai-smart-contract-auditor`、`constitution`、`moli`、`desktop-harness`、`inside-coding-agents` 5 个项目说明和当日日报。GitHub REST API 核验它们均创建于 2026-08-10、约 8--75 stars，许可证分别为 MIT、CC-BY-4.0、API 未声明 SPDX、MIT、Apache-2.0；均明确作为早期开发者信号。主题覆盖智能合约审计 agent、版本化 agent 原则、DOM 优先 browser-use、macOS 无障碍控制与证据型 coding-agent 教材；首页分类和项目总数同步至 `524`。X、Instagram、YouTube 未取得可独立核验的同项目互动量，仅保留观察入口。后续重点独立复现 AuditSentry 的检出率/PoC、测试 Moli 兼容性与数据边界，并以最小权限试用 desktop-harness。

- 2026-08-10：新增 `pi-from-scratch`、`lophius`、`hermes-starter-profile`、`scene-card-studio`、`rag-ci` 5 个项目说明和当日日报。GitHub REST API 核验它们均创建于 2026-08-09、约 9--63 stars，许可证分别为 MIT、AGPL-3.0、MIT、Apache-2.0、MIT；均明确作为早期开发者信号。主题覆盖最小 coding agent 教学、模型研究工作台、最小权限 agent profile、可审阅照片叙事与带统计置信区间的 RAG CI；首页分类与项目总数同步至 `519`。X、Instagram、YouTube 未取得可独立核验的同项目互动量，仅保留搜索/标签/演示观察入口。`Lophius` 的公开安装和架构材料不足，按待审计观察；其余项目的工具权限、照片同意与 provider 数据、golden set/CI 泄露边界均列为后续验证项。

- 2026-08-09：新增 `KADATH`、`unreal-mcp`、`research-evidence-agent`、`cove-sensory-mcp`、`remove-chinese-ai-tics` 5 个项目说明和当日日报。GitHub REST API 核验它们均创建于 2026-08-08、约 13--145 stars，许可证分别为 Apache-2.0、MIT、BSD-3-Clause、Apache-2.0、MIT；均明确作为早期开发者信号。主题覆盖进化式 agent runtime、UE Blueprint MCP、科研证据审计、受控多模态感知和中文写作 skill；首页分类与项目总数同步至 `514`。X、Instagram、YouTube 未取得可独立核验的项目级互动量，仅保留搜索/标签/演示观察入口。游戏脚本/瞄准类搜索噪声已排除；后续优先验证 KADATH 的评分与成本边界、Unreal MCP 的副本工程写入、Cove 的 provider 数据边界及两类文本/科研工具的误报和语义保持。
- 2026-08-07：新增 `Aetheris`、`macos-disk-cleanup`、`Distillery` 3 个项目说明和当日日报。GitHub REST API 核验它们均创建于 2026-08-06、约 11--32 stars、MIT；均明确作为早期开发者信号。主题覆盖学术研究工作台、带人工确认的 macOS 清理 skill、以及多 provider LLM 流量网关；首页分类与项目总数同步至 `509`。X、Instagram、YouTube 未取得可独立核验的同日互动量，仅保留搜索/标签/演示观察入口。已排除含“关闭杀毒软件并管理员安装”指引的 skills 聚合候选；`Distillery` 的采集/脱敏覆盖、`Aetheris` 的引文与外部访问、清理 skill 的删除边界均列为独立验证项。
- 2026-08-06：新增 `human-writing`、`open-kimi-ppt-skill`、`SparkFetch`、`portable-agent-skills`、`hud-mode`、`zeromem` 6 个项目说明和当日日报。GitHub REST API 核验它们均创建于 2026-08-05、约 8--1,013 stars；均明确标为早期开发者信号。主题覆盖中文写作 skill、可编辑演示文稿、网页抽取、跨宿主技能、coding agent 会话 HUD 与零 token 记忆；首页分类与项目总数同步至 `506`。X、Instagram、YouTube 未取得可独立复核的同日互动量，仅保留搜索/标签/演示观察入口。`open-kimi-ppt-skill` 是非官方兼容实现，`hud-mode` 会改动用户级配置，均标记为隔离安装与人工验收对象。
- 2026-08-05：新增 `LongHorizon-Harness`、`Fuxi`、`diri`、`ironcode`、`IngestReasonCreate`、`ai-evals` 6 个项目说明和当日日报。GitHub REST API 核验它们均创建于 2026-08-04、约 4--173 stars；均明确标为早期开发者信号。主题覆盖长时程 agent 验证、终端与 macOS 编排、工程质量门、本地文档核验与模型评测；首页分类与项目总数同步至 `500`。X、Instagram、YouTube 搜索未取得可独立复核的同日互动量，只保留平台搜索/官方频道观察入口。`ai-evals` 未声明 SPDX 许可证且公开细节有限，按待审计入口处理。
- 2026-08-04：新增 `qiaomu-seo`、`InduSecAgent`、`hbg-classical-poem-silk-video`、`reflection-engine`、`CUSTODY-framework`、`AbaoPal` 6 个项目说明和当日日报。GitHub REST API 核验它们均创建于 2026-08-03、约 6--114 stars；均明确标为早期开发者信号。主题覆盖 SEO/AI 搜索工作流、工业异常检测、生成视频 QA、个人记忆反思、agent containment 与 Android UI 自动化；首页分类与项目总数同步至 `494`。X、Instagram、YouTube 未获得可独立复核的互动量，只保留作者或官方观察入口。`InduSecAgent`、`reflection-engine` 的 API 许可证字段缺失，分别标记为 OT 隔离验证与个人数据边界。
- 2026-08-03：新增 `agent`、`phoenix`、`time-to-first-token`、`Resonant`、`codex-agent-team`、`celln` 6 个项目说明和当日日报。GitHub REST API 核验它们均创建于 2026-08-02、约 9--71 stars；均明确标为早期开发者信号。主题覆盖分析 MCP 接入、Hermes 治理插件、推理服务实践、本地音乐工作站、多 agent 决策与执行隔离；首页分类与项目总数同步至 `488`。X、Instagram、YouTube 未获得可独立复核的当日互动量，只保留观察入口。`phoenix` 的 API 许可证字段缺失（仓库 LICENSE 标示 CC BY-NC 4.0），`Resonant` 发布构建未签名，均已标记需人工核验。
- 2026-08-02：新增 `impeccable-lite`、`gbro-collage-info`、`hbg-life-simulation`、`codex-ds-sub-agents`、`agent-inbox`、`Tigriden` 6 个项目说明和当日日报。GitHub REST API 核验它们均创建于 2026-08-01、约 4--41 stars；均明确标为早期开发者信号。主题覆盖前端设计 skill、可审阅的视频生成、Codex 子 agent 集成、链接队列与 agent 监督界面；首页分类与项目总数同步至 `482`。X、Instagram、YouTube 仅保留可打开官方入口，未独立核验的互动量不编造。`codex-ds-sub-agents` 的 API 许可证字段缺失，且会改动用户级配置，已标记需人工核验。
- 2026-08-01：新增 `architect-agent`、`project-echo`、`hybrid-cli-ai`、`doubt`、`proxybaby`、`slopsource` 6 个项目说明和当日日报。GitHub REST API 核验它们均创建于 2026-07-31、约 1--5 stars；均明确标为早期开发者信号。主题覆盖可测的流程生成、视频档案检索、证据图谱、自然语言终端、AI 协议调试与自托管替代应用；首页分类与项目总数同步至 `476`。X、Instagram、YouTube 仅保留可打开官方入口，未独立核验的互动量不编造。`proxybaby` 与 `slopsource` 的 API 许可证字段为 `NOASSERTION`，已标记需人工核验。
- 2026-07-31：新增 `empathy`、`mubai-ears`、`video-to-skill`、`litecoder`、`skill-audit-router`、`project-continuity-memory` 6 个项目说明和当日日报。GitHub REST API 核验它们均创建于 2026-07-30、约 2--28 stars；均明确标为早期开发者信号。主题覆盖 agent 对外沟通、技能可发现性、视频证据转 skill、终端 runtime、仓库交接与本地语音处理；首页分类与项目总数同步至 `470`。X、Instagram、YouTube 均保留可打开官方入口，未独立核验的互动量不编造。
- 2026-07-30：新增 `ai-design-skills`、`fingertips`、`zhixin-companion`、`lit-review-skill`、`geolook`、`dreampaper` 6 个项目说明和当日日报。GitHub REST API 核验它们均创建于 2026-07-29、约 8--154 stars；均明确标为早期开发者信号。主题覆盖设计规则、输入节律隐私、个人反思、文献核验、GEO 与科研图/幻灯片；首页分类与项目总数同步至 `464`。X、Instagram、YouTube 均保留可打开官方入口，未独立核验的互动量不编造。
- 2026-07-29：新增 `ponytail-improved`、`deltafin`、`frieren-dast-ai`、`jaxotron`、`succubus`、`dreamvault` 6 个项目说明和当日日报。GitHub REST API 核验它们均创建于 2026-07-28、约 8--378 stars；均明确标为早期开发者信号。主题集中在 coding-agent 约束/协作、安全测试、超大 MoE 本地试验、JAX 训练与记忆治理；首页分类和项目总数同步至 `458`。X、Instagram、YouTube 均以可打开官方入口记录，未独立核验的互动量不编造。
- 2026-07-28：新增 `letsfinddomain-skill`、`oil-tone`、`open-free-router`、`council-lab`、`stackchan-cloud-mcp`、`llm-endpoint-doctor` 6 个项目说明和当日日报。GitHub REST API 核验它们均创建于 2026-07-27、约 6--61 stars；均明确记为早期开发者信号。主题集中于 agent skill、端点探测、模型路由、多模型审议和具身 MCP；首页分类与项目总数同步至 `452`。
- 2026-07-27：补跑当天未完成的热点任务。新增 `openclaude-improved`、`deer-workflow`、`ai-stock-pool`、`cursor-bridge`、`llmwiki-harness`、`crucible-agent-skill` 6 个项目说明与当日日报。GitHub REST API 核验它们均创建于 2026-07-26，约 4--175 stars；明确标记为早期信号，`llmwiki-harness` 因公开元数据有限仅作待审计观察项。首页分类、最新日报和项目总数同步至 `446`。
- 2026-07-26：新增 `kition`、`verchestra`、`ctx-diet`、`MagicTeX-mcp`、`docvion`、`OpenEyes-Live` 6 个项目说明及当日热点日报。GitHub REST API 核验它们均创建于 2026-07-25、约 2--4 stars；均作为早期开发者信号记录，而非全站 Trending 结论。主题集中于 agent 上下文压缩、带证据的交付 harness、PDF 批注改稿、文档解析适配与端侧多模态。首页分类、最新日报和项目总数同步至 `440`。
- 2026-07-25：新增 `mission-control-board`、`slide-meme-inserter`、`job-search-workflow`、`blinkface`、`capybara`、`scientific-illustrator` 6 个项目说明及当日热点日报。GitHub REST API 核验它们均创建于 2026-07-24、约 8--52 stars；均作为早期开发者信号记录，而非全站 Trending 结论。主题集中于 agent 依赖可视化、trace 追溯、可编辑图文交付、个人工作流和本地 GPU 交互。首页分类、最新日报和项目总数同步至 `434`。
- 2026-07-24：新增 `VinvAI`、`agent-notify`、`openhub`、`AxisAgentic`、`AgentBar`、`TokenScope`、`anchor-memory` 7 个项目说明与当日热点日报。GitHub REST API 核验它们均创建于 2026-07-23、约 3--20 stars；定位为早期开发者信号。主题集中在 coding agent 的独立验证、并行会话注意力、技能分发、长时程评测、token 卫生与本地记忆。首页分类、最新日报和项目总数同步至 `428`。
- 2026-07-23：补跑 2026-07-22 与 2026-07-23 因额度不足未完成的热点任务。新增 16 个项目说明和两份热点日报；GitHub API 核验项目创建时间、stars/forks 和仓库描述。7 月 22 日集中于交接、规则验证、记忆与并行合并；7 月 23 日集中于浏览器 prompt、项目记忆、agent 控制面与可执行验证 skill。多数项目仅 1--7 stars，日报均明确标为早期开发者信号；同一作者的 `checkup`/`repro`/`skeptic`/`fence`/`bisect` 作为一个方法套件观察。首页更新到 421 个 `projects/` 目录。
- 2026-07-21：
  - 新增 `projects/machine-genome/README.md`。
  - 新增 `projects/nativ/README.md`。
  - 新增 `projects/codex-router/README.md`。
  - 新增 `projects/software-periodic-table/README.md`。
  - 新增 `projects/open-kritt/README.md`。
  - 新增 `projects/video-shotcraft/README.md`。
  - 新增 `projects/fabrica/README.md`。
  - 新增 `projects/graphkit/README.md`。
  - 新增 `daily/2026-07-21/ai-hotspots.md`。
  - 同步首页 `README.md`：补充今日项目到对应分类，并更新最新日期与项目总数（`405`）。
- 2026-07-20：
  - 新增 `projects/harness-engineering/README.md`。
  - 新增 `projects/agentsmith/README.md`。
  - 新增 `projects/klaatcode/README.md`。
  - 新增 `projects/fastctx/README.md`。
  - 新增 `projects/memmy-agent/README.md`。
  - 新增 `projects/mentor/README.md`。
  - 新增 `projects/hig-mcp/README.md`。
  - 新增 `projects/conversation-steganography/README.md`。
  - 新增 `daily/2026-07-20/ai-hotspots.md`。
  - 同步首页 `README.md`：补充今日项目到对应分类，并更新最新日期与项目总数（`397`）。
- 2026-07-18：
  - 新增 `projects/clodex-ide/README.md`。
  - 新增 `projects/kill-ai-slop/README.md`。
  - 新增 `projects/cue/README.md`。
  - 新增 `projects/waku-agent/README.md`。
  - 新增 `projects/agent-pulse/README.md`。
  - 新增 `projects/managed-agents/README.md`。
  - 新增 `projects/bolt-slides/README.md`。
  - 新增 `projects/circuit-framework/README.md`。
  - 新增 `daily/2026-07-18/ai-hotspots.md`。
  - 同步首页 `README.md`：补充今日项目到对应分类，并更新最新日期与项目总数（`389`）。
- 2026-07-17：
  - 新增 `projects/grok-build/README.md`。
  - 新增 `projects/mindwalk/README.md`。
  - 新增 `projects/clawk/README.md`。
  - 新增 `projects/deja-vu/README.md`。
  - 新增 `projects/personal-model/README.md`。
  - 新增 `projects/pilotfish/README.md`。
  - 新增 `projects/moore-wechat-article-downloader/README.md`。
  - 新增 `projects/coder_eval/README.md`。
  - 新增 `daily/2026-07-17/ai-hotspots.md`。
  - 同步首页 `README.md`：补充今日项目到对应分类，并更新最新日期与项目总数（`381`）。
- 2026-05-13：
  - 新增 `projects/hello-agents/README.md`。
  - 新增 `projects/easy-vibe/README.md`。
  - 新增 `daily/2026-05-13/ai-hotspots.md`。
  - 补齐仓库根目录 `AGENTS.md`、`README.md`、`TODO.md`。
- 2026-05-15：
  - 新增 `projects/spec-kit/README.md`。
  - 新增 `projects/gstack/README.md`。
  - 新增 `projects/video-search-and-summarization/README.md`。
  - 新增 `daily/2026-05-15/ai-hotspots.md`。
- 2026-05-16：
  - 新增 `projects/openhuman/README.md`。
  - 新增 `projects/scientific-agent-skills/README.md`。
  - 新增 `projects/supertonic/README.md`。
  - 新增 `projects/RuView/README.md`。
  - 新增 `projects/qiaomu-anything-to-notebooklm/README.md`。
  - 新增 `daily/2026-05-16/ai-hotspots.md`。
- 2026-05-17：
  - 新增 `projects/CLI-Anything/README.md`。
  - 新增 `projects/DeepSeek-Reasonix/README.md`。
  - 新增 `projects/codegraph/README.md`。
  - 新增 `projects/whichllm/README.md`。
  - 新增 `projects/TencentDB-Agent-Memory/README.md`。
  - 新增 `daily/2026-05-17/ai-hotspots.md`。
- 2026-05-18：
  - 新增 `projects/x-algorithm/README.md`。
  - 新增 `projects/academic-research-skills/README.md`。
  - 新增 `daily/2026-05-18/ai-hotspots.md`。
- 2026-05-19：
  - 新增 `projects/semble/README.md`。
  - 新增 `daily/2026-05-19/ai-hotspots.md`。
- 2026-05-20：
  - 新增 `projects/agentmemory/README.md`。
  - 新增 `projects/claude-plugins-official/README.md`。
  - 新增 `projects/12-factor-agents/README.md`。
  - 新增 `projects/ai-agents-for-beginners/README.md`。
  - 新增 `projects/ViMax/README.md`。
  - 新增 `projects/rtk/README.md`。
  - 新增 `daily/2026-05-20/ai-hotspots.md`。
- 2026-05-21：
  - 新增 `projects/ai-engineering-from-scratch/README.md`。
  - 新增 `projects/oh-my-pi/README.md`。
  - 新增 `daily/2026-05-21/ai-hotspots.md`。
- 2026-05-22：
  - 新增 `projects/cline/README.md`。
  - 新增 `projects/autogen/README.md`。
  - 新增 `projects/anything-llm/README.md`。
  - 新增 `daily/2026-05-22/ai-hotspots.md`。
- 2026-05-23：
  - 新增 `projects/gpt4all/README.md`。
  - 新增 `projects/crewAI/README.md`。
  - 新增 `projects/Flowise/README.md`。
  - 新增 `projects/aider/README.md`。
  - 新增 `daily/2026-05-23/ai-hotspots.md`。
- 2026-05-24：
  - 新增 `projects/FinceptTerminal/README.md`。
  - 新增 `projects/Anthropic-Cybersecurity-Skills/README.md`。
  - 新增 `projects/presenton/README.md`。
  - 新增 `projects/LongLive/README.md`。
  - 新增 `daily/2026-05-24/ai-hotspots.md`。
- 2026-05-25：
  - 新增 `projects/knowledge-work-plugins/README.md`。
  - 新增 `projects/cmux/README.md`。
  - 新增 `projects/Kronos/README.md`。
  - 新增 `projects/pi/README.md`。
  - 新增 `daily/2026-05-25/ai-hotspots.md`。
- 2026-05-26：
  - 新增 `projects/ECC/README.md`。
  - 新增 `projects/paperless-ngx/README.md`。
  - 新增 `projects/claude-cookbooks/README.md`。
  - 新增 `projects/airi/README.md`。
  - 新增 `daily/2026-05-26/ai-hotspots.md`。

## 下一步行动

- 固定 Magnitude 新 Rust 推理引擎及发布版本，原位刷新旧指南；为 OpenCLI 验 CLI / 扩展 / profile、读写回执和清理；为 GraphRAG 验维护模式、环境 / schema 迁移及同预算基线；为 Repomix 验配置 / 路径 / 扫描边界、压缩遗漏和 MCP 取消恢复。
- 固定 Strata 的应用 / Control / engine / pack，在目标设备逐项验权限与网络；用副本试 ICM 无记忆接续、迁移冲突和失败停止；给 Basalt 正式 / 主线及旧 / 新 pack 做长 prompt、多会话、并发、取消和任务 holdout 回归。
- 在隔离 Coder deployment 中用单一 template 和只读 Agent 测 workspace、网络、secret、审计与回收；在双节点小模型上固定 Higgsfield commit / 镜像，测 checkpoint、失败恢复和 scale efficiency。
- 为 Docling 建带页码 / 坐标的多格式金标，为 GitDiagram 建人工组件 / 边金标；将解析成功、路径合法和语义正确分开评分。
- 给 json-render 查询 / 写入 action 分层鉴权、确认和幂等；仅用合成 watchlist 验证 OpenStock 的延迟、摘要引用、提醒与删除。
- 对 `yichen-skills` 逐 Skill、逐权限安装；对 `chinese-novelist-skill` 先做 3–5 章短样本，并在并行输出后人工检查人物、时间线和伏笔。
- 在固定大型仓库复跑 `code-review-graph`，以人工影响文件和真实 grep / LSP 作为外部基线，区分 token、F1、延迟和配置写入。
- 用低权限系统用户对 `cc-haha`、`Plannotator` 与 `Memoh` 做真实数据流和权限实验，覆盖 Worktree、Computer Use、分享、渠道、workspace 与凭据撤销。
- 按 `router` benchmark harness 先 smoke 再 full run；给 `skill-up` 保留隐藏 holdout，并把自动修 Skill 与自动修 eval 分开审查。
- 给 `Buzz` relay 外置限流并测试跨 community / audit failure；在非生产 tenant 手工安装单个 Power Platform plugin，核验 telemetry、本地 mirror、RBAC 与回滚。
- 用同一可丢弃仓库比较 `atlas` 与 `superset` 的跨 agent 交接、错误记忆传播、worktree 冲突、资源成本与恢复；把 Git checkpoint / UI 状态和真实测试结果分开。
- 用专用浏览器 profile 和测试账号验证 `agent-browser` / `BrowserOS` 的 WebMCP、提示注入、OAuth 过期、下载、回放、人工确认和日志删除。
- 在 M3+、macOS 15+ 测试机对 `arcbox` 做无网络/无凭据基线与恶意依赖、端口、文件复制、snapshot 对抗测试，不把上游性能数字写成实测。
- 为 `sie` 固定模型 revision、镜像 digest 与金标集，测冷/热延迟、LRU 抖动、OOM、多租户认证和 telemetry 出口。
- 校准 `geo-seo-claude` 的分项与真实平台原始结果；在复用 `Sequoia-X` 前先解决 LICENSE 文本，并完成无未来函数、交易成本和样本外回测。

- 回归 `ponytail-improved` 的代码量缩减主张，至少同时观测测试通过率、review 返工和安全/可访问性回归，避免把“少写”直接等同于质量。
- 对 `deltafin` 验证权重许可、完整下载空间、cache 增量和长超时行为；不要把实验 API 直接暴露到局域网或自动化生产任务。
- 在靶场中审计 `frieren-dast-ai` 的 CA、session 数据、主动 payload 与 stop conditions；只在书面授权范围内运行。
- 测试 `succubus` 在两 agent 文件冲突、daemon 故障和上下文压缩后的 lease/任务一致性；检查其本地日志保留与权限。
- 用合成数据测量 `dreamvault` 的隔离墙、误隔离和检索泄漏，并把隐私、删除与申诉流程作为独立交付物。
- 用长期会话与失败日志回归验证 `ctx-diet`，重点检查压缩是否丢失诊断证据；同时观察 `Verchestra` 能否从 qualification 进入可安装、可跨 agent 复现的稳定形态。
- 对 `MagicTeX-mcp` 测试 CJK、参考文献、TikZ 与导出一致性；对 `Docvion` 用多引擎/多质量文档基准验证 schema 丢失与置信度口径。
- 复核 `OpenEyes-Live` 的模型下载、网络出口、MCP gateway 与摄像头/麦克风同意机制；跟踪 `Kition` 的签名运行时边界、数据流和 AGPL 合规影响。
- 验证 `capybara` 对不同 OTEL 规范、敏感内容关闭、回放和导出 fixture 的行为，判断能否接入团队 CI 回归链路。
- 观察 `mission-control-board` 是否扩展多 owner、远程协作与可复核 CI/PR 状态，而不止本机任务可视化。
- 跟踪 `scientific-illustrator` 的非 Windows draw.io 实测、可编辑性审计样例和科研数据隐私边界。
- 复核 `blinkface` 的远程访问认证与同意记录；跟踪 `job-search-workflow` 的 alpha 完整度、许可证和个人资料最小化策略。
- 跟踪 `SkillSpector` 是否会和 `nvidia-skills`、`agents` 这类技能分发项目一起，把“agent skill 安全扫描”沉淀成长期基础设施层。
- 跟踪 `MinerU` 与 `markitdown`、`Hyper-Extract` 这类文档入口层项目的分工，判断复杂文档解析会不会继续成为独立热点带。
- 继续观察 `hermes-studio` 是否会把“本地 runtime + 桌面工作台 + Web 控制台”收敛成稳定的 agent 控制面形态。
- 跟踪 `ai-website-cloner-template` 与 `design-md`、`stitch-mcp` 的联动，看“设计读取 + 网站重建”会不会从单日传播题材变成稳定工作流赛道。
- 继续观察 `design-md` / `design.md` 这套格式规范会不会演化成前端仓库默认的 agent 设计契约文件。
- 跟踪 `ai-berkshire` 这类领域化 agent workflow 是否会扩展到法务、咨询、研究支持等更广的知识工作场景。
- 继续观察 `background-agents` 会不会从“热门新仓库”演化成稳定的后台 agent 控制面代表项目。
- 跟踪 `cognee` 与 `mem0`、`memsearch`、`codebase-memory-mcp` 的功能分层，判断其更偏通用记忆平台还是工程记忆底座。
- 继续观察 `stitch-mcp` 会不会把 Google Stitch 的设计结果稳定变成前端 agent 的主流上下文入口。
- 明日继续优先比对 GitHub Trending 与 OSSInsight AI 榜单，优先补齐 Top 50 中仍缺失且分类价值高的项目。
- 继续跟踪 `kilocode` 是否会从“多入口 coding agent”进一步演化成稳定平台层代表项目。
- 继续观察 `Rapid-MLX` 能否把“Apple Silicon 本地推理 + tool calling”从单机优化做成更稳定的 agent 底层选项。
- 跟踪 `mcphub` 与其他 MCP 网关/路由层项目的分化，判断它会停留在工具集成层还是进入团队基础设施层。
- 继续观察 `Archon` 这类 workflow engine 是否会把“YAML 化 agent 开发流程”沉淀成稳定赛道。
- 继续观察“代码记忆层 / MCP 索引”与“agent 化视频生产”会不会从单日热点变成稳定赛道，必要时补横向对照项目。
- 对 X/Instagram 热点补充更多可直接访问的官方帖链接，降低媒体复述占比。
- 持续把 X 聚合来源替换为原帖直链，减少二次聚合依赖。
- 为日报新增“可复核状态”字段（可直接打开 / 需登录 / 聚合摘录），提升可追溯性。
- 增加每条社媒热点的“时间戳字段”（发布日期 + 抓取日期），减少跨日混淆。
- 若 GitHub 头部高热项目已全部建档，转为优先刷新已有项目说明与首页分类代表项。
- 评估是否要把 `cursor`、`zed` 这类“AI 工作流入口型编辑器”做二级标签，避免与纯 CLI agent 混在一起。
- 持续补齐 `ollama`、`LocalAI`、`text-generation-webui` 这类“本地运行层 / 工作台 / 兼容层”的横向对照，避免仓库只看单项目热度。
- 继续观察 `ponytail`、`omnigent` 这类“agent 规则层 / harness 层”项目是否会从爆红仓库演化成稳定基础设施。
- 跟踪 `ppt-master` 与平台侧 PowerPoint AI 入口的分化，判断“本地工作流”与“闭环 SaaS”哪条更有长期代表性。
- 继续跟踪 `GLM-5` 这类“长时程 agent 底模”与 `Hyper-Extract`
  这类“结构化知识抽取层”是否会在未来几天持续留在 GitHub 热榜。
- 继续观察 `agent-native`、`flue` 这类“应用层 / 执行层 agent 框架”会不会从单日热度演化成稳定基础设施带。
- 跟踪 `palmier-pro` 与 `LTX-2` 是否会把“生成 + 编辑 + agent 协作”推成新的视频工作流组合。
- 继续观察 `ax` 会不会把“agent 复盘 + 成本 + 本地记忆图谱”从个人实验做成稳定子赛道。
- 继续跟踪 `firecrawl` 与 `crawl4ai` 这两条 Web 上下文路线，判断托管 API 层和本地抓取流水线会如何分化。
- 观察 `daily_stock_analysis` 这类“AI 分析 + 定时交付”项目会不会
  在办公/行业应用层持续留在热榜，而不是只靠一次性传播。
- 跟踪 `agentsmith` 与 `harness-engineering` 是否把 agent harness 从方法论推进到可复用团队配置层。
- 复测 `klaatcode` 的服务端路由 benchmark，重点验证成本口径、隐私边界和第三方可复现性。
- 观察 `fastctx` 是否成为 Codex / ChatGPT / Claude 等 MCP client 的通用本地 repo access 层。
- 跟踪 `memmy-agent` 与 `deja-vu`、`engram`、`personal-model` 的边界，区分个人记忆、会话检索和用户画像。
- 观察 `mentor` 这类 session-insights skill 是否会成为 agent 使用者的周复盘标准件。
- 跟踪 `hig-mcp` 是否能持续跟进 Apple HIG / Liquid Glass 更新，并避免非官方 token 过期。
- 将 `conversation-steganography` 与 GPT-Red、prompt injection red teaming、
  内容 provenance 放在同一 AI 安全趋势下观察。
- 继续观察 `agent-toolkit-for-aws` 这类官方云厂商插件仓库，会不会把 MCP / skills / plugin 变成默认接入层。
- 跟踪 `hyperframes` 是否会把“HTML 即视频”从单日热点沉淀成稳定的视频自动化渲染赛道。
- 继续观察 `worldmonitor` 这类 AI 情报工作台，判断其热度来自产品化工作流还是单次传播叙事。
- 跟踪 `orca` 会不会把“多 worktree 并行 agent 调度”从极客玩法做成稳定开发环境赛道。
- 继续观察 `agents` 这类跨 harness 插件市场会不会成为长期的 agent 生态分发层，而不只是大而全目录。
- 跟踪 `nvidia-skills` 与 `agent-toolkit-for-aws` 这类厂商官方能力目录
  是否会推动“verified skills / 官方插件注册表”成为新默认层。
- 继续观察 `Open-Generative-AI` 会不会把“多模型生成聚合层 + 桌面端 + agent 自动化”沉淀成稳定的媒体工作台赛道。
- 跟踪 `video-use` 与 `OpenMontage`、`hyperframes` 的分工，判断 AI 视频热点会更多落到生成层还是后期自动化层。
- 继续观察 `cherry-studio` 这类多模型桌面客户端，会不会从聊天壳演化成稳定的 MCP / assistant 分发入口。
- 跟踪 `strix` 与 `SkillSpector` 是否会把 agent 安全分成“应用漏洞验证”和“技能供应链审计”两条稳定路线。
- 继续观察 `openpencil` 与 `design-md`、`stitch-mcp` 的分工，看设计画布是否会成为 coding agent 的标准上下文入口。
- 跟踪 `FluidVoice` 这类本地离线听写工具，判断语音输入层是否会重新成为桌面 AI 高频入口。
- 观察 `lingbot-map` 是否会被机器人、AR 或具身智能项目复用，而不是只停留在论文 / demo 热度。
- 跟踪 `ai-maestro` 是否会从个人多终端 agent dashboard 演化成团队级 agent control plane。
- 跟踪 `awesome-harness-engineering` 是否能成为 agent harness 工程的稳定资料入口，并与厂商实践持续同步。
- 用 `GUI-Agents-Paper-List` 作为后续 GUI / computer-use agent 项目的论文与 benchmark 背景入口。
- 横向比较 `VulnClaw`、`strix`、`SkillSpector`，区分应用漏洞验证、
  授权渗透 agent、skill 供应链审计和 CI 安全门禁四条路线。
- 跟踪 `MiMo-Code` 是否能把模型厂商自有 coding agent、checkpoint、
  持久记忆和 goal judge 做成稳定长任务体验。
- 观察 `testsprite-cli` 是否会成为 coding agent 默认验收环节，并与现有
  Playwright / CI 测试体系形成互补。
- 跟踪 `superlog` 这类 agentic observability 项目，判断 AI 自愈软件
  会先落在摘要、triage 还是自动修复。
- 观察 `open-knowledge` 是否能把 Markdown wiki、MCP、skills 和 git
  同步组合成稳定的 agent second brain。
- 跟踪 `loop-engineering` 是否会把 agent loop 设计、预算、状态和
  审计分数沉淀成团队级 checklist。
- 观察 `codeseek` 与 `codebase-memory-mcp`、`memsearch` 的边界，判断
  调用图索引、语义搜索和长期记忆是否会合流。
- 跟踪 Cloudflare `security-audit-skill` 与 `SkillSpector`、`strix`、
  `VulnClaw` 的分工，区分 skill 供应链审计、单仓库代码审计和
  授权攻击验证。
- 继续观察 `dao-code` 的 DeepSeek V4 prefix cache 成本工程是否能在更多真实仓库中复现。
- 跟踪 `self-learning-skills` 是否会被 Claude Code / Codex / Cursor 用户实际用于团队技能库。
- 观察 `AgentsMeetRL` 是否继续把 agentic RL 项目语料做成可查询 skill / MCP 数据源。
- 跟踪 `Agent-S` S3 的 OSWorld、WindowsAgentArena、AndroidWorld 结果是否有第三方复测。
- 观察 `bumblebee` 是否扩展到 Codex `config.toml`、Continue YAML 和更多 agent 配置格式。
- 跟踪 `local-llm` 是否持续更新 GLM、Qwen、DeepSeek、Kimi 等开放权重
  模型 runner，并验证高端本地推理配置是否可复用。
- 观察 `learn-agent` 是否补充 MCP、Python 示例、CI 验收或更完整的生产 agent 对照。
- 跟踪 `fable-soul` 是否把行为 eval 自动化，验证 judgment rules 对
  coding agent 结果的实际影响。
- 观察 `ky-markdown-rebuilder` 是否补充真实文档样例、许可证和可重复测试，
  判断复杂文档重建 skill 能否成为稳定入口层。
- 跟踪 `open-science` 是否从 pre-alpha 愿景进入可运行 prototype，并明确
  科研数据 provenance 和本地部署接口。
- 跟踪 `Talos` 是否公开更清晰的收益、任务验证、worker 安全和模型质量控制机制。
- 观察 `hermex` 是否扩展到更多 self-hosted agent 后端，而不只绑定 Hermes。
- 跟踪 `token-diet` 是否补充许可证、第三方 benchmark 和不同 agent 的安装差异。
- 观察 `ConferenceWatch` 是否加入自动差异检测、日历导出和官方来源校验。
- 跟踪 `agent-runtime` 是否稳定 API，并给出 sandbox / durable execution 的推荐组合。
- 观察 `CSSwitch` 是否持续适配 Claude Science 变更，并补充 notarization、日志脱敏和本地模型支持。
- 跟踪 `T3MP3ST` 的 `verify-claims`、scope containment 和授权红队边界是否有第三方复测。
- 观察 `Godcoder` 的 Harness / CoWork 模式是否能形成稳定的本地优先桌面 coding agent 工作流。
- 跟踪 `lemma-platform` 是否把 pod、permissions、approvals 与 coding agent skills 组合成团队级结构化工作区。
- 观察 `agterm` 的 agent status hooks 和 `agtermctl` 是否会成为多 agent session 管理的常用终端层。
- 跟踪 `peerd` 的浏览器原生 actor / vault / WebAssembly sandbox 设计
  是否能经受 prompt injection 场景验证。
- 跟踪 `machine-genome` 是否出现真实 registry 使用和第三方 attestations，验证 agent provenance 协议是否有生态接受度。
- 观察 `nativ` 是否稳定发布 macOS app，并复测 OpenAI /
  Anthropic-compatible endpoint 对 Codex、Claude Code、OpenCode 的兼容性。
- 审查 `codex-router` 的配置迁移、rollback、凭据文件权限和 provider 生命周期，避免模型路由便利性掩盖本地安全边界。
- 跟踪 `open-kritt` 的 threat model、误报率、PoC 验证质量和专用 Docker host / VM 隔离建议是否完善。
- 横向比较 `fabrica`、`clawk`、`tupper`、`OpenSandbox` 的隔离模型、部署成本、网络策略和凭据注入边界。
- 观察 `graphkit` 是否从 Claude Code skill 扩展到 Codex / OpenCode 等多 runtime，并补充真实长任务案例。
- 跟踪 `video-shotcraft` 是否补充更多完整模板、渲染验证和版权/品牌 QA 流程。
- 观察 `tupper` 是否补齐 Firecracker / WSL 后端，并成为本地 agent code-execution sandbox 代表项目。
- 跟踪 `codex-plugin-cc` 是否成为 Claude Code 用户调用 Codex 审查、救援和会话转移的默认入口。
- 观察 `herdr` 与 `gastown` 的分工，判断终端 session 管理与多 agent 任务治理是否会拆成两个稳定层。
- 跟踪 `claude-video` 是否被 Codex、Cursor、Copilot、Gemini CLI 等非 Claude 宿主实际采用。
- 观察 `meetily` 的社区版 / PRO 边界、本地 diarization 和企业自托管能力是否持续清晰。
- 跟踪 `system_prompts_leaks` 的更新时效与来源标注，避免把社区捕获文本误当作官方当前规范。
- 跟踪 `claude-antigravity-agents` 是否形成跨 agent 委派的稳定模式，尤其是只读 sandbox、隔离 worktree 和结果验证流程。
- 观察 `system-prompts-and-models-of-ai-tools` 与 `system_prompts_leaks` 的来源标注、时效和版权/安全争议。
- 跟踪 `ui-ux-pro-max-skill` 是否能从设计规则库演化成可验证的 UI 质量评估工具。
- 观察 `oh-my-openagent` 是否能在真实复杂仓库中证明低 token agent harness 的优势。
- 跟踪 `awesome-claude-code` 是否成为 Claude Code 生态 skills / subagents / MCP 资源的长期入口。
- 观察 `nanobot` 是否继续把个人 agent kernel、聊天渠道、MCP、记忆和自动化稳定到日常使用层。
- 跟踪 `gzh-design-skill` 是否扩展到更多中文内容平台，并保持公众号 HTML 校验脚本有效。
- 观察 `OpenOPC` 是否能给出可复现 benchmark、失败案例和多 agent 成本统计。
- 跟踪 `Codex-X` 是否补齐安全模式、只读预览、密钥脱敏、配置备份和回滚能力。
- 观察 `engram` 是否能在 Claude Code / Codex 之外形成可迁移学习状态和复习记录格式。
- 跟踪 `Vibe-Research` 的数据质量、金融合规边界、本地隐私策略和研报索引能力。
- 观察 `claude-code-merge-queue` 是否被多 agent worktree 用户实际采用，并扩展到 Claude Code 之外的 agent。
- 跟踪 `open-connector` 是否能持续维护 provider/action catalog，并把
  OAuth、scope、运行日志和 MCP/OpenAPI contract 做成稳定连接层。
- 观察 `sim-use` 是否被移动端 coding agent、Appium/Detox 用户或 GUI agent benchmark 采用。
- 跟踪 `claude-real-video` 与 `claude-video` 的分工，判断视频理解入口会偏
  通用 keyframe extractor 还是宿主专用 skill。
- 观察 `motion-anything` 与 `FableCut`、`hyperframes` 的边界，判断 agent-native 视频/动效工作流会收敛到哪种编辑模型。
- 跟踪 `mcpsnoop` 是否成为 MCP server issue 复现和真实 client 调试的默认工具。
- 观察 `agent-chief` 是否能在真实多 agent heartbeat 场景中稳定降低噪音而不漏掉高风险事件。
- 观察 `video-production-skills` 是否能与 `FableCut`、`hyperframes`、
  `motion-anything` 形成稳定的 agent-native 视频制作链路。
- 跟踪 `guizang-material-illustration` 与 `gzh-design-skill`、社交卡片
  skill 的分工，判断中文内容生产 skill 是否会形成套件。
- 跟踪 `clodex-ide` 是否能从技术预览进入签名发布，并给出受控执行的真实任务证据。
- 观察 `kill-ai-slop` 是否成为 coding agent 生成前端后的通用 UI 审查 skill。
- 跟踪 `managed-agents` 的许可证、API 稳定性、审计导出和多用户权限能力。
- 观察 `bolt-slides` 是否让 agent-generated Web deck 进入真实汇报和办公交付流程。
- 跟踪 `cue` 这类隐藏式会议/屏幕 copilot 的隐私、伦理和企业合规边界。
- 观察 `circuit-framework` 是否能发布可复核的长期 paper trading 结果和失败案例。
- 跟踪 `reverse-flow-skill` 的授权沙盒边界、工具链 profile 和真实 CTF
  案例，避免安全 skill 泛化到未授权场景。
- 观察 `loopkit` 的 Plan-Act-Verify harness 是否被 Codex / Claude Code / Cursor 用户实际拆用。
- 验证 `Hy3` 的 tool call、长上下文和多轮约束继承是否有第三方实测。
- 跟踪 `homerail` 的语音入口、DAG replay、Docker worker 和生成式 UI 是否能走向稳定本地 runtime。
- 观察 `Browser-BC` 的浏览器 trace 脱敏、capability bucket 质量和 Claude
  Desktop / Code skill 安装体验。
- 跟踪 `OpenTag` 是否补齐 Slack OAuth、多实例存储、web admin UI 和更强 sandbox。
- 跟踪 `openwiki` 是否会和 LangGraph / LangSmith / CI 文档更新形成稳定闭环。
- 观察 `eve` 是否补齐 deployment、queue、MCP、observability 与 Vercel 平台集成。
- 跟踪 `loopy` 与 `loopkit`、`loop-engineering` 的分工，看 loop catalog 是否能成为团队 agent 流程库。
- 复测 `grok-build` 与 Codex、Claude Code、opencode 在同一任务集上的执行质量、权限边界和成本。
- 观察 `clawk` 是否补齐更成熟的 network policy、secret boundary、VM 后端和跨平台稳定性。
- 跟踪 `mindwalk` 是否能导出审查报告或 CI artifact，成为 agent session review 的常规工具。
- 比较 `deja-vu`、`paxm`、`personal-model` 三类记忆层：session log 搜索、项目决策记忆、个人模型上下文。
- 观察 `pilotfish` 的模型别名、Claude Code 版本依赖和全局配置副作用是否能长期稳定。
- 跟踪 `coder_eval` 是否形成 agent skill CI 的事实模板，并与 BridgeBench 这类公开榜单分工。
- 跟踪 `semantic-kernel` 到 `microsoft/agent-framework` 的迁移节奏，避免后续新项目押在旧 API 上。
- 比较 `Langflow`、`Flowise`、`Dify`、`Mastra`、`LangGraph` 在 agent workflow 生产化中的定位差异。
- 跟踪 `Composio` 与 `open-connector` 在 OAuth、MCP、OpenAPI 和 SDK adapter 上的边界。
- 观察 `Graphiti` 的 MCP server 是否会被 Claude、Cursor、Codex 等真实工作流采用。
- 对 `awesome-copilot` 的 third-party skills、hooks 和 plugins 做供应链风险观察。
- 观察 `dashiAI-ppt-skill`、`ppt-master`、`presenton` 是否继续向“可编辑交付物 + QA 检查”收敛。
- 跟踪 `pixel2motion` 与 `motion-anything`、`FableCut`、`hyperframes` 在品牌动效 / 视频自动化中的边界。
- 观察 `tau` 是否成为教学型 coding agent harness 的常用参考实现。
- 跟踪 `coreai-models` 的 Core AI skills 与 Apple 端侧模型导出 recipe 是否持续扩展。
- 验证 `brain0` 对 Codex / Claude Code transcript、DLP audit 和 AI 代码 provenance 的覆盖是否可靠。
- 观察 `exxperts` 的 approval-gated memory 是否能在真实长期项目里保持可审计。
- 跟踪 `ditto` 的日志脱敏、profile 分层和跨工具适配是否稳定。
- 比较 `contextvc` 与手写 `AGENTS.md` / `CLAUDE.md` / Cursor rules 的同步成本。
- 观察 `watch-skill` 是否能成为 agent UI 验收、视频证据和录屏复盘的通用层。
- 跟踪 `codex-hygiene` 是否随 Codex Desktop 本地数据库和插件结构变化持续维护。
- 跟踪 `awesome-mcp-servers` 是否引入更明确的 MCP server 质量分级、安全标注和维护状态字段。
- 观察 `lobehub` 是否能把多 agent 调度、任务验收、权限控制和审计日志做成稳定 control plane。
- 跟踪 `daytona` 开源仓库停更后，agent sandbox 选型是否转向 `E2B`、`OpenSandbox`、`tupper` 等替代项目。
- 观察 `CowAgent` 的 Skill Hub、长期记忆和多渠道入口是否形成中文个人 agent 生态。
- 跟踪 `browser-harness` 的 domain skill 机制是否会带来可复用浏览器操作资产，以及 Cookie / 登录态隔离规范。
- 继续观察 `learn-harness-engineering` 是否被团队用作 coding agent 工作流培训和模板来源。

## 阻塞点

- X/Instagram 原生公开互动指标抓取受限，无法稳定获取统一口径计数。

## 接续线索

- 延续 `daily/` 下按日期归档策略。
- 优先维护“新上榜且仓库尚未建立目录”的项目。
- 首页项目总数继续按 `projects/` 实际目录数重算，不复用旧数字。
- 继续优先观察 GitHub Trending 中“视频工作流”“多模型桌面客户端”“生成聚合工作台”三条线，看是否持续占据榜单前排。
- 2026-07-09：
  - 新增 `projects/gzh-design-skill/README.md`。
  - 新增 `projects/OpenOPC/README.md`。
  - 新增 `projects/Codex-X/README.md`。
  - 新增 `projects/engram/README.md`。
  - 新增 `projects/Vibe-Research/README.md`。
  - 新增 `projects/claude-code-merge-queue/README.md`。
  - 新增 `daily/2026-07-09/ai-hotspots.md`。
  - 同步首页 `README.md`：补充六个项目，并更新最新日期与项目总数（`319`）。
- 2026-07-10：
  - 新增 `projects/open-connector/README.md`。
  - 新增 `projects/sim-use/README.md`。
  - 新增 `projects/claude-real-video/README.md`。
  - 新增 `projects/motion-anything/README.md`。
  - 新增 `projects/mcpsnoop/README.md`。
  - 新增 `projects/FableCut/README.md`。
  - 新增 `projects/agent-chief/README.md`。
  - 新增 `daily/2026-07-10/ai-hotspots.md`。
  - 同步首页 `README.md`：补充七个项目，并更新最新日期与项目总数（`326`）。
- 2026-07-11：
  - 新增 `projects/video-production-skills/README.md`。
  - 新增 `projects/guizang-material-illustration/README.md`。
  - 新增 `projects/reverse-flow-skill/README.md`。
  - 新增 `projects/loopkit/README.md`。
  - 新增 `projects/Hy3/README.md`。
  - 新增 `projects/homerail/README.md`。
  - 新增 `projects/Browser-BC/README.md`。
  - 新增 `projects/OpenTag/README.md`。
  - 新增 `daily/2026-07-11/ai-hotspots.md`。
  - 同步首页 `README.md`：补充八个项目，并更新最新日期与项目总数（`334`）。
- 2026-07-12：
  - 新增 `projects/openwiki/README.md`。
  - 新增 `projects/eve/README.md`。
  - 新增 `projects/loopy/README.md`。
  - 新增 `projects/dashiAI-ppt-skill/README.md`。
  - 新增 `projects/pixel2motion/README.md`。
  - 新增 `projects/tau/README.md`。
  - 新增 `projects/coreai-models/README.md`。
  - 新增 `projects/brain0/README.md`。
  - 新增 `daily/2026-07-12/ai-hotspots.md`。
  - 同步首页 `README.md`：补充八个项目，并更新最新日期与项目总数（`342`）。
- 2026-07-13：
  - 新增 `projects/lapian-notes/README.md`。
  - 新增 `projects/exxperts/README.md`。
  - 新增 `projects/ditto/README.md`。
  - 新增 `projects/fable-method/README.md`。
  - 新增 `projects/Cognitive-Core-Skills/README.md`。
  - 新增 `projects/watch-skill/README.md`。
  - 新增 `projects/contextvc/README.md`。
  - 新增 `projects/codex-hygiene/README.md`。
  - 新增 `daily/2026-07-13/ai-hotspots.md`。
  - 同步首页 `README.md`：补充八个项目，并更新最新日期与项目总数（`350`）。
- 2026-07-14：
  - 新增 `projects/awesome-mcp-servers/README.md`。
  - 新增 `projects/lobehub/README.md`。
  - 新增 `projects/daytona/README.md`。
  - 新增 `projects/CowAgent/README.md`。
  - 新增 `projects/browser-harness/README.md`。
  - 新增 `projects/learn-harness-engineering/README.md`。
  - 新增 `daily/2026-07-14/ai-hotspots.md`。
  - 同步首页 `README.md`：补充六个项目，并更新最新日期与项目总数（`356`）。
- 2026-07-15：
  - 新增 `projects/langflow/README.md`。
  - 新增 `projects/semantic-kernel/README.md`。
  - 新增 `projects/awesome-llm-apps/README.md`。
  - 新增 `projects/composio/README.md`。
  - 新增 `projects/graphiti/README.md`。
  - 新增 `projects/fastmcp/README.md`。
  - 新增 `projects/mastra/README.md`。
  - 新增 `projects/awesome-copilot/README.md`。
  - 新增 `daily/2026-07-15/ai-hotspots.md`。
  - 同步首页 `README.md`：补充八个项目，并更新最新日期与项目总数（`364`）。
- 2026-07-16：
  - 新增 `projects/openscience/README.md`。
  - 新增 `projects/Flawless/README.md`。
  - 新增 `projects/fable5-mode/README.md`。
  - 新增 `projects/auto/README.md`。
  - 新增 `projects/GemType/README.md`。
  - 新增 `projects/oh-my-ai-company/README.md`。
  - 新增 `projects/generative-media-skills/README.md`。
  - 新增 `projects/bridgebench/README.md`。
  - 新增 `projects/tura/README.md`。
  - 新增 `daily/2026-07-16/ai-hotspots.md`。
  - 同步首页 `README.md`：补充九个项目，并更新最新日期与项目总数（`373`）。
- 2026-07-08：
  - 新增 `projects/claude-antigravity-agents/README.md`。
  - 新增 `projects/system-prompts-and-models-of-ai-tools/README.md`。
  - 新增 `projects/ui-ux-pro-max-skill/README.md`。
  - 新增 `projects/oh-my-openagent/README.md`。
  - 新增 `projects/awesome-claude-code/README.md`。
  - 新增 `projects/nanobot/README.md`。
  - 新增 `daily/2026-07-08/ai-hotspots.md`。
  - 同步首页 `README.md`：补充六个项目，并更新最新日期与项目总数（`313`）。
- 2026-06-29：
  - 新增 `projects/strix/README.md`。
  - 新增 `projects/openpencil/README.md`。
  - 新增 `projects/FluidVoice/README.md`。
  - 新增 `projects/lingbot-map/README.md`。
  - 新增 `daily/2026-06-29/ai-hotspots.md`。
  - 同步首页 `README.md`：补充 `strix`、`openpencil`、`FluidVoice`、`lingbot-map`，并更新最新日期与项目总数（`268`）。
- 2026-06-30：
  - 新增 `projects/ai-maestro/README.md`。
  - 新增 `projects/awesome-harness-engineering/README.md`。
  - 新增 `projects/GUI-Agents-Paper-List/README.md`。
  - 新增 `projects/VulnClaw/README.md`。
  - 更新 `projects/agency-agents/README.md`，补充桌面安装器、多工具安装和今日重新上榜信号。
  - 新增 `daily/2026-06-30/ai-hotspots.md`。
  - 同步首页 `README.md`：补充 `ai-maestro`、`awesome-harness-engineering`、`GUI-Agents-Paper-List`、`VulnClaw`，并更新最新日期与项目总数（`272`）。
- 2026-07-01：
  - 新增 `projects/MiMo-Code/README.md`。
  - 新增 `projects/testsprite-cli/README.md`。
  - 新增 `projects/superlog/README.md`。
  - 新增 `projects/open-knowledge/README.md`。
  - 新增 `daily/2026-07-01/ai-hotspots.md`。
  - 同步首页 `README.md`：补充 `MiMo-Code`、`testsprite-cli`、`superlog`、`open-knowledge`，并更新最新日期与项目总数（`276`）。
- 2026-07-02：
  - 新增 `projects/loop-engineering/README.md`。
  - 新增 `projects/codeseek/README.md`。
  - 新增 `projects/security-audit-skill/README.md`。
  - 新增 `projects/dao-code/README.md`。
  - 新增 `daily/2026-07-02/ai-hotspots.md`。
  - 同步首页 `README.md`：补充 `loop-engineering`、`codeseek`、`security-audit-skill`、`dao-code`，并更新最新日期与项目总数（`280`）。
- 2026-07-07：
  - 新增 `projects/system_prompts_leaks/README.md`。
  - 新增 `projects/codex-plugin-cc/README.md`。
  - 新增 `projects/herdr/README.md`。
  - 新增 `projects/claude-video/README.md`。
  - 新增 `projects/meetily/README.md`。
  - 新增 `projects/gastown/README.md`。
  - 新增 `daily/2026-07-07/ai-hotspots.md`。
  - 同步首页 `README.md`：补充六个项目，并更新最新日期与项目总数（`307`）。
- 2026-07-03：
  - 新增 `projects/self-learning-skills/README.md`。
  - 新增 `projects/AgentsMeetRL/README.md`。
  - 新增 `projects/Agent-S/README.md`。
  - 新增 `projects/bumblebee/README.md`。
  - 新增 `daily/2026-07-03/ai-hotspots.md`。
  - 同步首页 `README.md`：补充 `self-learning-skills`、`AgentsMeetRL`、`Agent-S`、`bumblebee`，并更新最新日期与项目总数（`284`）。
- 2026-07-04：
  - 新增 `projects/local-llm/README.md`。
  - 新增 `projects/learn-agent/README.md`。
  - 新增 `projects/fable-soul/README.md`。
  - 新增 `projects/ky-markdown-rebuilder/README.md`。
  - 新增 `projects/open-science/README.md`。
  - 新增 `daily/2026-07-04/ai-hotspots.md`。
  - 同步首页 `README.md`：补充 `local-llm`、`learn-agent`、`fable-soul`、
    `ky-markdown-rebuilder`、`open-science`，并更新最新日期与项目总数（`289`）。
- 2026-07-05：
  - 新增 `projects/Talos/README.md`。
  - 新增 `projects/hermex/README.md`。
  - 新增 `projects/token-diet/README.md`。
  - 新增 `projects/ConferenceWatch/README.md`。
  - 新增 `projects/agent-runtime/README.md`。
  - 新增 `projects/CSSwitch/README.md`。
  - 新增 `daily/2026-07-05/ai-hotspots.md`。
  - 同步首页 `README.md`：补充 `Talos`、`hermex`、`token-diet`、
    `ConferenceWatch`、`agent-runtime`、`CSSwitch`，并更新最新日期与项目总数（`295`）。
- 2026-07-06：
  - 新增 `projects/T3MP3ST/README.md`。
  - 新增 `projects/Godcoder/README.md`。
  - 新增 `projects/lemma-platform/README.md`。
  - 新增 `projects/agterm/README.md`。
  - 新增 `projects/peerd/README.md`。
  - 新增 `projects/tupper/README.md`。
  - 新增 `daily/2026-07-06/ai-hotspots.md`。
  - 同步首页 `README.md`：补充 `T3MP3ST`、`Godcoder`、
    `lemma-platform`、`agterm`、`peerd`、`tupper`，并更新最新日期与项目总数（`301`）。
- 2026-06-28：
  - 新增 `projects/Open-Generative-AI/README.md`。
  - 新增 `projects/video-use/README.md`。
  - 新增 `projects/cherry-studio/README.md`。
  - 新增 `daily/2026-06-28/ai-hotspots.md`。
  - 同步首页 `README.md`：补充 `Open-Generative-AI`、`video-use`、`cherry-studio`，并更新最新日期与项目总数（`264`）。
- 2026-06-27：
  - 新增 `projects/MinerU/README.md`。
  - 新增 `projects/hermes-studio/README.md`。
  - 新增 `projects/ai-website-cloner-template/README.md`。
  - 新增 `daily/2026-06-27/ai-hotspots.md`。
  - 同步首页 `README.md`：补充 `MinerU`、`hermes-studio`、`ai-website-cloner-template`，并更新最新日期与项目总数（`261`）。
- 2026-06-26：
  - 新增 `projects/ai-berkshire/README.md`。
  - 新增 `projects/SkillSpector/README.md`。
  - 新增 `daily/2026-06-26/ai-hotspots.md`。
  - 更新 `projects/design-md/README.md`。
  - 同步首页 `README.md`：补充 `ai-berkshire`、`SkillSpector`，刷新 `design-md` 条目，并更新最新日期与项目总数（`258`）。
- 2026-05-27：
  - 新增 `projects/stop-slop/README.md`。
  - 新增 `projects/taste-skill/README.md`。
  - 新增 `daily/2026-05-27/ai-hotspots.md`。
- 2026-05-29：
  - 新增 `projects/twenty/README.md`。
  - 新增 `projects/harness/README.md`。
  - 新增 `projects/crawl4ai/README.md`。
  - 新增 `projects/MOSS-TTS/README.md`。
  - 新增 `projects/compound-engineering-plugin/README.md`。
  - 新增 `daily/2026-05-29/ai-hotspots.md`。
- 2026-05-30：
  - 新增 `projects/MoneyPrinterTurbo/README.md`。
  - 新增 `projects/markitdown/README.md`。
  - 新增 `projects/plugins/README.md`。
  - 新增 `projects/liteparse/README.md`。
  - 新增 `projects/stable-worldmodel/README.md`。
  - 新增 `daily/2026-05-30/ai-hotspots.md`。

- 2026-05-31：
  - 新增 `daily/2026-05-31/ai-hotspots.md`。
  - 更新 `projects/claude-code/README.md`。
  - 更新 `projects/compound-engineering-plugin/README.md`。
  - 同步根文档 `README.md`（最新日期与当日处理项目）。

- 2026-06-01：
  - 新增 `projects/hermes-webui/README.md`。
  - 新增 `projects/VoxCPM/README.md`。
  - 新增 `projects/train-llm-from-scratch/README.md`。
  - 新增 `projects/supermemory/README.md`。
  - 新增 `daily/2026-06-01/ai-hotspots.md`。
  - 同步根文档 `README.md`（最新日期与当日处理项目）。

- 2026-06-02：
  - 新增 `daily/2026-06-02/ai-hotspots.md`。
  - 更新 `projects/scrapling/README.md`。
  - 更新 `projects/ruflo/README.md`。
  - 同步根文档 `README.md`（最新日期与“新建目录：无”状态）。

- 2026-06-03：
  - 新增 `projects/headroom/README.md`。
  - 新增 `projects/production-agentic-rag-course/README.md`。
  - 新增 `daily/2026-06-03/ai-hotspots.md`。
  - 同步根文档 `README.md`（最新日期与当日处理项目）。

- 2026-06-04：
  - 新增 `projects/Open-LLM-VTuber/README.md`。
  - 新增 `projects/Vibe-Trading/README.md`。
  - 新增 `daily/2026-06-04/ai-hotspots.md`。
  - 同步根文档 `README.md`（最新日期与当日处理项目）。

- 2026-06-05：
  - 新增 `projects/OpenSpec/README.md`。
  - 新增 `projects/agno/README.md`。
  - 新增 `daily/2026-06-05/ai-hotspots.md`。
  - 同步根文档 `README.md`（最新日期与当日处理项目）。

- 2026-06-06：
  - 新增 `projects/open-notebook/README.md`。
  - 新增 `projects/Agent-Reach/README.md`。
  - 新增 `projects/cosmos/README.md`。
  - 新增 `daily/2026-06-06/ai-hotspots.md`。
  - 同步根文档 `README.md`（最新日期与当日处理项目）。

- 2026-06-07：
  - 新增 `projects/CopilotKit/README.md`。
  - 新增 `projects/Personal_AI_Infrastructure/README.md`。
  - 新增 `daily/2026-06-07/ai-hotspots.md`。
  - 同步根文档 `README.md`（最新日期与当日处理项目）。

- 2026-06-08：
  - 新增 `projects/memsearch/README.md`。
  - 新增 `projects/openless/README.md`。
  - 新增 `daily/2026-06-08/ai-hotspots.md`。
  - 同步根文档 `README.md`（最新日期与当日处理项目）。

- 2026-06-09：
  - 新增 `projects/turbovec/README.md`。
  - 新增 `projects/pm-skills/README.md`。
  - 新增 `daily/2026-06-09/ai-hotspots.md`。
  - 同步根文档 `README.md`（最新日期与当日处理项目）。
  - 保留既有 `skills/` 目录，不覆盖为 `google/skills`，改在日报中记录其趋势信号与目录冲突取舍。
  - 新增 `projects/` 统一项目目录，后续自动化新增项目一律放在该目录下。
  - 更新自动化规则：后续每日运行需同步做项目分类、维护首页 `README.md`，并在成功后自动提交推送 GitHub。

- 2026-06-10：
  - 新增 `projects/LocalAI/README.md`。
  - 新增 `projects/continue/README.md`。
  - 新增 `projects/sglang/README.md`。
  - 新增 `daily/2026-06-10/ai-hotspots.md`。
  - 同步首页 `README.md`：补充 `continue`、`LocalAI`、`sglang` 到对应分类，并更新最新日期。
- 2026-06-11：
  - 新增 `projects/milvus/README.md`。
  - 新增 `projects/qdrant/README.md`。
  - 新增 `projects/haystack/README.md`。
  - 新增 `daily/2026-06-11/ai-hotspots.md`。
  - 同步首页 `README.md`：补充 `milvus`、`qdrant`、`haystack` 到 `RAG、检索与知识处理`，并更新最新日期。
- 2026-06-12：
  - 新增 `projects/llama_index/README.md`。
  - 新增 `projects/chroma/README.md`。
  - 新增 `projects/tabby/README.md`。
  - 新增 `daily/2026-06-12/ai-hotspots.md`。
  - 同步首页 `README.md`：补充 `tabby` 到 `Coding Agents 与终端助手`，
    补充 `llama_index`、`chroma` 到 `RAG、检索与知识处理`，并更新最新日期。
- 2026-06-13：
  - 新增 `projects/zed/README.md`。
  - 新增 `projects/FastChat/README.md`。
  - 新增 `projects/faiss/README.md`。
  - 新增 `projects/openui/README.md`。
  - 新增 `daily/2026-06-13/ai-hotspots.md`。
  - 同步首页 `README.md`：补充 `zed`、`FastChat`、`faiss`、`openui` 到对应分类，并更新最新日期。
- 2026-06-14：
  - 新增 `projects/text-generation-webui/README.md`。
  - 新增 `projects/chatbot-ui/README.md`。
  - 新增 `projects/llamafile/README.md`。
  - 新增 `daily/2026-06-14/ai-hotspots.md`。
  - 同步首页 `README.md`：补充 `chatbot-ui` 到 `前端、UI 与 Agent 交互层`，
    补充 `text-generation-webui`、`llamafile` 到 `模型、训练与推理基础设施`，
    并更新最新日期。
- 2026-06-15：
  - 新增 `projects/babyagi/README.md`。
  - 新增 `projects/JARVIS/README.md`。
  - 新增 `projects/cursor/README.md`。
  - 更新 `projects/ollama/README.md`。
  - 新增 `daily/2026-06-15/ai-hotspots.md`。
  - 同步首页 `README.md`：补充 `babyagi`、`JARVIS`、`cursor`、`ollama` 到对应分类，并更新最新日期。
- 2026-06-16：
  - 新增 `projects/cua/README.md`。
  - 新增 `projects/agentsview/README.md`。
  - 新增 `projects/postman-mcp-server/README.md`。
  - 新增 `daily/2026-06-16/ai-hotspots.md`。
  - 同步首页 `README.md`：补充 `cua`、`agentsview`、`postman-mcp-server` 到对应分类，并更新最新日期。
- 2026-06-17：
  - 新增 `projects/ponytail/README.md`。
  - 新增 `projects/omnigent/README.md`。
  - 新增 `projects/ppt-master/README.md`。
  - 新增 `daily/2026-06-17/ai-hotspots.md`。
  - 同步首页 `README.md`：补充 `ponytail`、`omnigent`、`ppt-master` 到对应分类，并更新最新日期。
- 2026-06-18：
  - 新增 `projects/codebase-memory-mcp/README.md`。
  - 新增 `projects/OpenMontage/README.md`。
  - 新增 `daily/2026-06-18/ai-hotspots.md`。
- 2026-06-24：
  - 新增 `projects/agent-toolkit-for-aws/README.md`。
  - 新增 `projects/hyperframes/README.md`。
  - 新增 `projects/worldmonitor/README.md`。
  - 新增 `daily/2026-06-24/ai-hotspots.md`。
  - 同步首页 `README.md`：补充 `agent-toolkit-for-aws`、`hyperframes`、`worldmonitor` 到对应分类，并更新最新日期与项目总数。
- 2026-06-25：
  - 新增 `projects/orca/README.md`。
  - 新增 `projects/agents/README.md`。
  - 新增 `projects/nvidia-skills/README.md`。
  - 新增 `daily/2026-06-25/ai-hotspots.md`。
  - 同步首页 `README.md`：补充 `orca`、`agents`、`nvidia-skills` 到对应分类，并更新最新日期与项目总数。
  - 同步首页 `README.md`：补充 `codebase-memory-mcp`、`OpenMontage` 到对应分类，并更新最新日期。
- 2026-06-19：
  - 新增 `projects/GLM-5/README.md`。
  - 新增 `projects/Hyper-Extract/README.md`。
  - 新增 `daily/2026-06-19/ai-hotspots.md`。
  - 同步首页 `README.md`：补充 `GLM-5`、`Hyper-Extract` 到对应分类，并更新最新日期。
- 2026-06-20：
  - 新增 `projects/agent-native/README.md`。
  - 新增 `projects/flue/README.md`。
  - 新增 `projects/palmier-pro/README.md`。
  - 新增 `projects/LTX-2/README.md`。
  - 新增 `daily/2026-06-20/ai-hotspots.md`。
  - 同步首页 `README.md`：补充 `agent-native`、`flue`、`palmier-pro`、`LTX-2` 到对应分类，并更新最新日期。
- 2026-06-21：
  - 新增 `projects/kilocode/README.md`。
  - 新增 `projects/Rapid-MLX/README.md`。
  - 新增 `projects/mcphub/README.md`。
  - 新增 `projects/Archon/README.md`。
  - 新增 `daily/2026-06-21/ai-hotspots.md`。
  - 同步首页 `README.md`：补充 `kilocode`、`Rapid-MLX`、`mcphub`、`Archon` 到对应分类，并更新最新日期与项目总数。
- 2026-06-22：
  - 新增 `projects/background-agents/README.md`。
  - 新增 `projects/cognee/README.md`。
  - 新增 `projects/stitch-mcp/README.md`。
  - 新增 `daily/2026-06-22/ai-hotspots.md`。
  - 同步首页 `README.md`：补充 `background-agents`、`cognee`、`stitch-mcp` 到对应分类，并更新最新日期。
- 2026-06-23：
  - 新增 `projects/ax/README.md`。
  - 新增 `projects/firecrawl/README.md`。
  - 新增 `projects/daily_stock_analysis/README.md`。
  - 新增 `daily/2026-06-23/ai-hotspots.md`。
  - 同步首页 `README.md`：补充 `ax`、`firecrawl`、`daily_stock_analysis` 到对应分类，并更新最新日期与项目总数（`251`）。
