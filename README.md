# everyday_github

一个持续更新的 AI 开源项目与平台热点中文索引仓库，按天记录 GitHub / X / Instagram / YouTube 的热点变化，并为重点项目沉淀中文解读。

## 目录

- [这是什么](#这是什么)
- [收录范围](#收录范围)
- [如何使用](#如何使用)
- [仓库结构](#仓库结构)
- [项目分类索引](#项目分类索引)
  - [Coding Agents 与终端助手](#coding-agents-与终端助手)
  - [Agent 框架与技能生态](#agent-框架与技能生态)
  - [记忆层与个人 AI 基础设施](#记忆层与个人-ai-基础设施)
  - [RAG、检索与知识处理](#rag检索与知识处理)
  - [前端、UI 与 Agent 交互层](#前端ui-与-agent-交互层)
  - [语音、视频与多模态](#语音视频与多模态)
  - [模型、训练与推理基础设施](#模型训练与推理基础设施)
  - [AI 学习与教育资源](#ai-学习与教育资源)
  - [办公、商业与行业应用](#办公商业与行业应用)
- [完整索引与每日热点](#完整索引与每日热点)
- [当前状态](#当前状态)
- [维护约定](#维护约定)

## 这是什么

这个仓库主要做三件事：

- 每日跟踪 GitHub 上靠前的 AI 开源项目。
- 为重点项目建立中文说明，记录定位、用法、原理、价值与风险边界。
- 汇总 X、GitHub、Instagram、YouTube 等平台的 AI 热点，形成可追溯的日报。

它不是单纯的“项目收藏夹”，而是一个面向研究、选型和长期跟踪的中文工作仓库。

## 收录范围

- `AI coding / agent`：终端助手、代码代理、自动化工作流。
- `Agent infra`：技能系统、MCP、浏览器控制、沙箱、上下文注入。
- `Memory / RAG`：长期记忆、知识库、索引、抓取、检索。
- `Multimodal`：语音、视频、数字人、搜索与摘要。
- `Models / Systems`：模型训练、推理框架、量化、向量检索。
- `Applied AI`：金融、产品管理、演示文稿、个人效率等应用层项目。

## 如何使用

1. 先看 [`daily/`](./daily/) 下最近一天的 `ai-hotspots.md`，快速了解当天热点。
2. 再按下面的分类索引进入感兴趣的项目目录。
3. 深入时直接打开 [`projects/`](./projects/) 下对应项目的 `README.md`。

如果你是第一次进入这个仓库，建议从这几个入口开始：

- 最新日报：[`daily/2026-12-26/ai-hotspots.md`](./daily/2026-12-26/ai-hotspots.md)
- 项目总目录：[`projects/`](./projects/)
- 自动化约束：[`AGENTS.md`](./AGENTS.md)
- 开发续接记录：[`TODO.md`](./TODO.md)

## 仓库结构

- `daily/`：按日期归档的热点日报。
- `projects/`：统一存放所有项目说明目录。
- `projects/<project>/README.md`：单个项目的中文介绍与分析。
- `AGENTS.md`：自动化执行规则。
- `TODO.md`：待办事项、阶段记录与接续线索。

## 项目分类索引

说明：

- 首页只放“精选索引”，强调可读性，不把全部项目堆在首页。
- 每个项目都可在 [`projects/`](./projects/) 找到独立中文说明。
- 链接优先放 GitHub 仓库主页，便于快速打开与二次判断。

### Coding Agents 与终端助手

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| `openidea` | Rust IDE与编码Agent工作台；正式 / 主线分叉、新任务默认权限、MCP与基准工作量须分别核。 | [GitHub](https://github.com/l0ng-ai/openidea) / [解读](./projects/openidea/README.md) |
| `cloudroom` | 本机 / 云端编码Agent与会话恢复；自托管共享机器、无审批、登录同步及托管费用须分别核。 | [GitHub](https://github.com/davidondrej/cloudroom) / [解读](./projects/cloudroom/README.md) |
| `cc-desk-tunnel` | 自托管Claude Code、多设备执行与共享会话；同版本、整组设备控制权、条件Landlock与审批须分开核。 | [GitHub](https://github.com/sun168567/cc-desk-tunnel) / [解读](./projects/cc-desk-tunnel/README.md) |
| `passenger` | .NET IDE向Agent开放语义 / 调试 / 数据库工具；0.5.7只读查询修复、附着批准与无窗口免提问须分开核。 | [GitHub](https://github.com/Zaneris/passenger) / [解读](./projects/passenger/README.md) |
| `minimax-code` | 公开 TUI / CLI / ACP harness；源码 / npm 分渠道，PTC 默认、Auto 权限、沙箱与联网修复须分别核。 | [GitHub](https://github.com/MiniMax-AI/minimax-code) / [解读](./projects/minimax-code/README.md) |
| `Decepticon` | 授权红队 Agent harness；正式 / 主线 RoE、HITL 默认值、宿主权限与带提示基准条件须分别核。 | [GitHub](https://github.com/BitterSecurity/Decepticon) / [解读](./projects/Decepticon/README.md) |
| `antumi` | 多 Agent 任务、团队与手机工作台；正式 / beta、群聊和无人值守默认权限、凭据与渠道联调分别核。 | [GitHub](https://github.com/flyhero/antumi) / [解读](./projects/antumi/README.md) |
| `openworker` | 桌面 AI 同事与独立 Rust Harness SDK；版本漂移、批准模式、sandbox / 连接器与回调权限须分别核。 | [GitHub](https://github.com/andrewyng/openworker) / [解读](./projects/openworker/README.md) |
| `semgrep` | 静态扫描与 Guardian / MCP 安全反馈；CE、云端 AI、只读凭据和实际写批准须分别核。 | [GitHub](https://github.com/semgrep/semgrep) / [解读](./projects/semgrep/README.md) |
| `WorkDaddy` | CDP 桌面增强与账户 / 会话管理；免确认策略、原样凭据备份、默认诊断和恢复须分别核。 | [GitHub](https://github.com/babygoton/WorkDaddy) / [解读](./projects/WorkDaddy/README.md) |
| `Antigravity-Manager` | 账户、配额与协议代理；稳定 / beta 鉴权修复、JSON 凭据路径、日志和非商业许可须分别核。 | [GitHub](https://github.com/lbjlaq/Antigravity-Manager) / [解读](./projects/Antigravity-Manager/README.md) |
| `cc-switch-cli` | 多种 AI 终端的配置、账户与会话管理；发行 / 主线 schema、历史共享和代理日志须分开核。 | [GitHub](https://github.com/SaladDay/cc-switch-cli) / [解读](./projects/cc-switch-cli/README.md) |
| `DesktopCommanderMCP` | MCP 文件 / 编辑 / 进程工具；目录护栏、默认统计、自动更新与 Remote 设备授权须分别核。 | [GitHub](https://github.com/wonderwhy-er/DesktopCommanderMCP) / [解读](./projects/DesktopCommanderMCP/README.md) |
| `nightshift` | 以持久清单、hooks、恢复和收据接续长任务；默认权限、预算与证据内容须独立验收。 | [GitHub](https://github.com/orwa-mahmoud/nightshift) / [解读](./projects/nightshift/README.md) |
| `mini-swe-agent` | bash 与线性轨迹构成的极简编码 Agent；默认本机执行、确认、预算与基准条件分别核。 | [GitHub](https://github.com/SWE-agent/mini-swe-agent) / [解读](./projects/mini-swe-agent/README.md) |
| `serena` | 为编码 Agent 提供 LSP / JetBrains 语义工具；REPL 权限与分组件 GPL / MIT 许可须分别核。 | [GitHub](https://github.com/oraios/serena) / [解读](./projects/serena/README.md) |
| `pr-agent` | 社区维护的 PR 审查工具；本地 diff / JSON 与默认评论发布分开管理。 | [GitHub](https://github.com/The-PR-Agent/pr-agent) / [解读](./projects/pr-agent/README.md) |
| `KiroCrew` | 持久开发工作区与 Gateway 调度；平台相关 sandbox、凭证可见性和日心跳需分别配置。 | [GitHub](https://github.com/kirodotdev/KiroCrew) / [解读](./projects/KiroCrew/README.md) |
| `OpenMausBot` | 多 provider 机器人团队与电脑工作台；主机权限、Cloud 数据出口和企业许可需分别核。 | [GitHub](https://github.com/milind-soni/OpenMausBot) / [解读](./projects/OpenMausBot/README.md) |
| `kandev` | 看板与多执行器编码 Agent 工作台；默认认证关闭、Office 实验状态和日志 / 分享数据须核。 | [GitHub](https://github.com/kdlbs/kandev) / [解读](./projects/kandev/README.md) |
| `thinkrail` | 围绕 pi 组织工作区、规格与审阅的 Agent IDE；worktree、MCP 授权和分层遥测须分别核对。 | [GitHub](https://github.com/JetBrains/thinkrail) / [解读](./projects/thinkrail/README.md) |
| `cindy` | 以桌面与手机客户端统一 Claude Code / Codex、记忆和自动化；默认云服务、真实登录态、二进制下载与遥测须核。 | [GitHub](https://github.com/makecindy/cindy) / [解读](./projects/cindy/README.md) |
| `copilot-cli` | GitHub 官方终端编码 Agent；当前许可限制修改 / 再分发，自动授权、MCP 与可选 sandbox 需独立配置。 | [GitHub](https://github.com/github/copilot-cli) / [解读](./projects/copilot-cli/README.md) |
| `claude-code-action` | 将 Claude Code 接入 PR / issue 与 CI；触发者、bot allowlist、runner 和 secrets 边界须分别核对。 | [GitHub](https://github.com/anthropics/claude-code-action) / [解读](./projects/claude-code-action/README.md) |
| `OpenBitFun` | Rust runtime + 四种 harness + 多设备；1.0 数据迁移和 README / Relay 文档漂移要先处理。 | [GitHub](https://github.com/GCWing/OpenBitFun) / [解读](./projects/OpenBitFun/README.md) |
| `Ghostex` | CLI / GUI / 手机工作台；最新默认会写各 CLI 的项目信任记录，需检查自动信任开关。 | [GitHub](https://github.com/maddada/Ghostex) / [解读](./projects/Ghostex/README.md) |
| `reversa` | 用多 Agent 从遗留源码提取可追溯规格、架构与业务规则；目录约束不是 sandbox，forward coding、源码外发和版本漂移须验证。 | [GitHub](https://github.com/sandeco/reversa) |
| `jadx-ai-mcp` | 将 JADX GUI 的反编译、导航、重命名与 debug context 暴露给 MCP；远程 HTTP 无 TLS / auth，只能在授权隔离环境使用。 | [GitHub](https://github.com/zinja-coder/jadx-ai-mcp) |
| `jetbrains-cc-gui` | 在 JetBrains 中统一 Claude、Codex 等 CLI 的会话、diff、MCP 与配置；GUI 与权限弹窗不会降低底层工具权限。 | [GitHub](https://github.com/zhukunpenglinyutong/jetbrains-cc-gui) |
| `android-reverse-engineering-skill` | 用本地脚本编排 Android 指纹、双 decompiler、调用链和 API 清单；合法授权、依赖下载与模型数据出口须先治理。 | [GitHub](https://github.com/SimoneAvogadro/android-reverse-engineering-skill) |
| `billion-context` | 多宿主上下文压缩代理与插件；接入差异、真实代理命中、独立 advisory 更新及附加署名须核。 | [GitHub](https://github.com/ranxianglei/billion-context) / [解读](./projects/billion-context/README.md) |
| `token-monitor` | 本地聚合 44+ AI 工具的 token、成本、限额与 session，并可自托管跨设备同步；凭据、标题、archive 和公网 Hub 须逐项 opt-in。 | [GitHub](https://github.com/Javis603/token-monitor) |
| `codex-security` | 用 Agent 串联漏洞发现、验证、补丁、威胁模型与 SARIF；模型 finding、源码外发、成本和无认证 preview findings service 须治理。 | [GitHub](https://github.com/openai/codex-security) |
| `Windows-MCP` | 以 UIA、截图、PowerShell、文件、进程与注册表让 Agent 控制 Windows；默认全工具、远程网络面和 telemetry 须在专用 VM 收敛。 | [GitHub](https://github.com/CursorTouch/Windows-MCP) |
| `ghidra-mcp` | 以 GUI plugin、headless server 与 MCP bridge 暴露 200+ Ghidra 工具；script、debugger、共享 server 和项目写入须在断网 VM 收敛。 | [GitHub](https://github.com/bethington/ghidra-mcp) |
| `gcx` | Grafana 面向人和 Coding Agent 的统一 CLI / skills，覆盖资源、signals 与 Cloud products；token scope、raw API、写入和费用须治理。 | [GitHub](https://github.com/grafana/gcx) |
| `rea` | 以 CLI / MCP、provider adapter 与 Evidence 串联原生、JS / Electron、.NET、APK、固件和网页逆向调查；法律授权、动态执行与同用户权限须隔离。 | [GitHub](https://github.com/morluto/rea) |
| `ZeroScript-Free` | 用浏览器扩展与本机 Bridge 把多种网页聊天接入 Roblox Studio MCP；真实登录态、DOM 漂移、Luau 执行和资产来源须治理。 | [GitHub](https://github.com/sebattfg/ZeroScript-Free) |
| `uniterm` | 汇总 30+ 运维协议、AI Agent 与 MCP 的跨平台终端；真实 shell / 数据库 / 集群权限、集中凭据、sync 和未签名制品须治理。 | [GitHub](https://github.com/ys-ll/uniterm) |
| `t3code` | 跨 Web / Electron / mobile 控制 Codex、Claude、Cursor 等本地 Agent 的工作台；新线程默认 Full access，远程连接和 provider 凭据须联合治理。 | [GitHub](https://github.com/pingdotgg/t3code) |
| `CopilotForXcode` | GitHub 官方 Xcode 补全、Chat、Review 与 Agent Mode；background / Accessibility / editor extension、terminal / MCP、托管数据和计费须逐层治理。 | [GitHub](https://github.com/github/CopilotForXcode) |
| `TokenTracker` | 从多种 coding-agent 本地日志汇总 token、费用与 quota；会安装用户级 hooks、读取本地 auth / usage metadata，有限 telemetry 与账单口径须审计。 | [GitHub](https://github.com/xiufengsun/TokenTracker) |
| `tuios` | Agent 终端窗口、会话与 Inbox；0.11.0 修复跨 pane 代答权限提示，上游明确没有 X 账号。 | [GitHub](https://github.com/Gaurav-Gosain/tuios) / [解读](./projects/tuios/README.md) |
| `syrtis` | 原生 macOS 菜单栏聚合 25+ coding tools 的 session、token、cost 与 quota；本地日志隐私、provider OAuth、pricing 与 parser 漂移须对账。 | [GitHub](https://github.com/Nanako0129/syrtis) |
| `terminal-browser` | 以 Electron offscreen rendering 与 kitty graphics 在终端运行真实 Chromium，并向 coding agent 提供 action CLI；真实 profile、网页注入和实验 plugin 须隔离。 | [GitHub](https://github.com/zenbu-labs/terminal-browser) |
| `navop` | 将 database、SSH / SFTP、terminal、RDP 与 Agent Hub 合并的 Rust / GPUI 原生工作台；凭据集中、Auto tools、sync 与附加许可证须治理。 | [GitHub](https://github.com/feigeCode/navop) |
| `desktop-cc-gui` | 用 Tauri / Rust 专用 adapter 汇总 Claude Code、Codex、OpenCode 等十类 CLI 的 session、权限、provider 与 Git UI；GUI 不是 sandbox，根许可证仍待补齐。 | [GitHub](https://github.com/zhukunpenglinyutong/desktop-cc-gui) |
| `ai-usagebar` | 聚合 Claude、Codex、Copilot、OpenRouter 等套餐用量的 Waybar / TUI / tray 工具；会读取或刷新高价值 CLI / Keychain 凭据。 | [GitHub](https://github.com/akitaonrails/ai-usagebar) |
| `zeron` | Claude Code、Codex、Cursor 等 coding agents 的本地优先控制面；可选 sync 会把同账户设备提升为可读写 workspace 的互信节点。 | [GitHub](https://github.com/zeronsh/zeron) |
| `Step-Code` | Step provider 的终端 coding agent，整合 MCP / Skill / plugin、`/goal`、`/cron` 与 StepPage；无 sandbox，须外部隔离。 | [GitHub](https://github.com/stepfun-ai/Step-Code) |
| `gortex` | 面向 Coding Agent / IDE 的本地多仓库代码 graph、SQLite 增量索引与 CLI / MCP；作者 benchmark、动态语义和网络可选项须独立验证。 | [GitHub](https://github.com/zzet/gortex) |
| `claude-code-templates` | Claude Code 的第三方 agents / hooks / MCP / skills / settings 目录与安装器；组件来源、权限、许可和 tunnel 数据边界须逐项审计。 | [GitHub](https://github.com/davila7/claude-code-templates) |
| `destructive_command_guard` | 在多类 coding-agent 执行前拦截危险 shell / git 命令的 Rust hook；不是 sandbox，且自定义 OpenAI / Anthropic rider 有实质采用限制。 | [GitHub](https://github.com/Dicklesworthstone/destructive_command_guard) |
| `agent-desktop` | 已迁入 Vercel Labs 的跨平台桌面 CLI；完整 ref、平台契约、56 个可运行命令与可选模型 helper 数据流分别核。 | [GitHub](https://github.com/vercel-labs/agent-desktop) / [解读](./projects/agent-desktop/README.md) |
| `coder` | 用 Terraform、加密连接、AI Gateway 与审计为开发者和 Coding Agent 供应自托管 workspace；环境存在不等于强隔离。 | [GitHub](https://github.com/coder/coder) |
| `cc-haha` | 跨平台 Claude Code / Agent 桌面工作台，整合 Worktree、Diff、权限、SubAgent、Computer Use、H5 与 IM；本地优先不等于零外发。 | [GitHub](https://github.com/NanmiCoder/cc-haha) |
| `freebuff` | 以广告和访问层级支持的 Desktop / CLI / Web / Cloud / Chat coding-agent 产品组；模型路由、OAuth、广告和 data-use 提示须逐次核验。 | [GitHub](https://github.com/CodebuffAI/freebuff) |
| `gentle-ai` | 为 16 类既有 coding agents 配置 memory、ODD / SDD、skills 和 opt-in review；用户级写入、恢复与 telemetry 须独立审计。 | [GitHub](https://github.com/Gentleman-Programming/gentle-ai) |
| `AI-Engineering-Coach` | 本地解析多类 coding-agent session，以规则和仪表盘观察实践模式；score 不是绩效或代码质量证明。 | [GitHub](https://github.com/microsoft/AI-Engineering-Coach) |
| `git-ai` | 用 agent checkpoint 与 Git Notes 记录行级 AI 代码归因；Notes 身份、默认错误遥测和 cloud 上传须治理。 | [GitHub](https://github.com/git-ai-project/git-ai) |
| `worktrunk` | 并行 coding agents 的 Git worktree CLI；v0.81 hook / stdin 迁移、默认暂存与合并需核，目录隔离不替代权限隔离。 | [GitHub](https://github.com/max-sixty/worktrunk) / [解读](./projects/worktrunk/README.md) |
| `webcodex` | 通过 MCP/HTTPS Server 与本地 Runner，让 cloud agent 使用真实 checkout、Git 和 toolchain；代码在本机不等于内容不外发，tunnel 也不收窄执行权限。 | [GitHub](https://github.com/yyjeqhc/webcodex) |
| `PI-Desktop` | Electron + Rust host core + pi sidecar 的 local-first coding-agent 桌面工作区；Early Preview、插件信任和云端 provider 数据流须独立治理。 | [GitHub](https://github.com/vastsa/PI-Desktop) |
| `prime-agent` | 以 RLM、持久 Python REPL、subagents 与 continual harness 支撑长时程任务；生成代码以用户权限运行，生命周期隔离不是 sandbox。 | [GitHub](https://github.com/PrimeIntellect-ai/prime-agent) |
| `open-code-review` | 确定性覆盖与 LLM 审查的混合 CLI；1.13.9 单列 excluded / warnings，模型鉴权、低 recall 与本地原始日志须核。 | [GitHub](https://github.com/alibaba/open-code-review) / [解读](./projects/open-code-review/README.md) |
| `lazycodex` | 为 Codex 分发 OmO 的项目记忆、规划、验证、skills、hooks 与多模型路由；安装会修改用户级配置，须按第三方供应链审查。 | [GitHub](https://github.com/code-yeongyu/lazycodex) |
| `portless` | 用稳定 `.localhost` 与 worktree 子域名替代本地端口，方便人和 agents 复用开发入口；本地 CA、sudo 服务与共享模式须审计。 | [GitHub](https://github.com/vercel-labs/portless) |
| `nodeterm` | 把真实终端、coding-agent sessions、画布、Kanban、Git 与远程监督合并；tmux 不是隔离，当前许可证为 BUSL-1.1。 | [GitHub](https://github.com/eneskirca/nodeterm) |
| `atlas` | 面向 coding agents 的 source-control 桌面工作台，将共享记忆、会话、工具调用与 Git checkpoint 关联；本地默认和 secret scrub 仍需独立验证。 | [GitHub](https://github.com/pacifio/atlas) |
| `superset`（现 Paradev） | CLI Agent 工作台；同一仓库更名并改 MIT，setup 时序、relay host 与删除 warnings 须核。 | [GitHub](https://github.com/ParadevAI/Paradev) / [解读](./projects/superset/README.md) |
| `openclaude` | 跨云端 API、本地模型和多类工具的 coding-agent CLI；对话 fork 不是文件隔离，派生代码与 MIT 修改部分的许可边界须分别审查。 | [GitHub](https://github.com/Gitlawb/openclaude) |
| `maka` | Apache 孵化中的 local-first agent 工作区，把桌面、CLI、工具审批和评测统一到可恢复的执行记录；sandbox、网络和日志仍需独立治理。 | [GitHub](https://github.com/apache/maka) |
| `claudish-to-english` | Claude Code 显示层改写插件，默认以本地 Ollama 将助手输出转成更直白的表述；云端 provider 会产生额外数据外发。 | [GitHub](https://github.com/Leutenegger/claudish-to-english) |
| `agent-link` | 以私有 Git 分支或 relay 在跨机 coding agents 间传递加密协作消息；仍须防范元数据、明文 transcript 与未可信输入。 | [GitHub](https://github.com/Riccardo8888/agent-link) |
| `ai-smart-contract-auditor` | 面向 Claude Code 的智能合约审计技能/MCP 组合；PoC、基准与链上动作必须独立人工复核。 | [GitHub](https://github.com/iktok90-design/ai-smart-contract-auditor) |
| `desktop-harness` | macOS 上以 Accessibility 树优先的本地 GUI 控制 CLI；高权限自动化必须最小授权。 | [GitHub](https://github.com/xfreeze2/desktop-harness) |
| `pi-from-scratch` | 用 600 行 TypeScript 和可回放 Trace 拆解最小 coding agent；真实工具调用需在隔离工作区审查。 | [GitHub](https://github.com/SaladDay/pi-from-scratch) |
| `hud-mode` | 面向 Claude Code、Codex、OpenCode 的紧凑终端 HUD，以事件流呈现状态、token 与可排队交互；会改动用户级配置。 | [GitHub](https://github.com/adrida/hud-mode) |
| `Fuxi` | 单二进制终端 coding agent，提供多模型路由、MCP、持久会话与工具调用；需控制凭据、费用与自动更新。 | [GitHub](https://github.com/fuxicodex/Fuxi) |
| `diri` | macOS 原生多 agent 编排器，用 worktree、持久 PTY、状态识别和远端 host 管理并行会话。 | [GitHub](https://github.com/cristicretu/diri) |
| `codex-ds-sub-agents` | 以本地任务文件、原子领取和回执让 Codex Desktop 试用 DeepSeek 子 agent 的第三方集成。 | [GitHub](https://github.com/wongchisum/codex-ds-sub-agents) |
| `Tigriden` | 专为监督终端 coding agents 设计的轻量 macOS IDE，合并会话、文件树、编辑器与查看器。 | [GitHub](https://github.com/Sompote/Tigriden) |
| `hybrid-cli-ai` | 在 Ollama 与 Groq 间切换、默认先预览再执行的跨平台自然语言终端助手。 | [GitHub](https://github.com/HereIsMuhammad/hybrid-cli-ai) |
| `proxybaby` | 面向 AI/SSE/ACP 会话的跨平台代理调试器；仅可在授权抓包范围内使用。 | [GitHub](https://github.com/imcuttle/proxybaby) |
| `LiteCoder` | 终端优先 coding agent，结合持久会话、项目记忆、权限、trace、MCP 与协作。 | [GitHub](https://github.com/ikooky/litecoder) |
| `llm-endpoint-doctor` | 探测 LLM 中继的协议、SSE 与工具循环能力，并生成可复用诊断报告。 | [GitHub](https://github.com/xinlizhu/llm-endpoint-doctor) |
| `ponytail-improved` | 用 skills 与 hook 让 coding agent 先复用、后新增的“反过度工程”规则包。 | [GitHub](https://github.com/0xwilliamortiz/ponytail-improved) |
| `succubus` | 为同仓库并行 coding agents 提供共享任务板、问题区与带 TTL 的文件租约。 | [GitHub](https://github.com/enowdev/succubus) |
| `openclaude-improved` | 主打跨环境、可替换工具接入的开源 agent 项目。 | [GitHub](https://github.com/0xwilliamortiz/openclaude-improved) |
| `cursor-bridge` | 连接 Claude Code 与 Cursor 订阅工作流的单 Rust 二进制桥接工具。 | [GitHub](https://github.com/hkc5/cursor-bridge) |
| `ctx-diet` | Claude Code 的 PostToolUse hook，在工具输出入模前压缩冗余内容以控制长会话 token 成本。 | [GitHub](https://github.com/illuwa/ctx-diet) |
| `VinvAI` | 以真实运行 trace、代码图谱和独立验收验证 coding agent 修复的本地工具。 | [GitHub](https://github.com/VinvAI/VinvAI) |
| `agent-notify` | macOS 上给并行终端 agent 会话使用的自清理通知注意力队列。 | [GitHub](https://github.com/yauyauyauhen/agent-notify) |
| `AgentBar` | 统一显示 coding agent 状态、并可处理 Claude Code 权限请求的 macOS 菜单栏应用。 | [GitHub](https://github.com/michalstrnadel/AgentBar) |
| `sigbound` | 用 Git 并行运行 coding agents，并以构建/测试作为自动合并门槛。 | [GitHub](https://github.com/surya-koritala/sigbound) |
| `aidd` | 本地优先的跨 CLI AI coding agent 监督控制面。 | [GitHub](https://github.com/NomadicDaddy/aidd) |
| `codex` | OpenAI 的开源 coding agent，偏终端协作与代码任务执行。 | [GitHub](https://github.com/openai/codex) |
| `claude-code` | Anthropic 的终端代码助手，强调仓库理解、改动执行与工作流协作。 | [GitHub](https://github.com/anthropics/claude-code) |
| `OpenHands` | 面向通用软件任务的开源 AI 开发代理。 | [GitHub](https://github.com/All-Hands-AI/OpenHands) |
| `opencode` | 增长很快的开源 coding agent，强调终端中的 agentic 开发体验。 | [GitHub](https://github.com/anomalyco/opencode) |
| `kilocode` | 覆盖 VS Code、JetBrains 与 CLI 的开源 coding agent 平台。 | [GitHub](https://github.com/Kilo-Org/kilocode) |
| `goose` | 可扩展的通用代理执行器，适合自动化与工程操作。 | [GitHub](https://github.com/aaif-goose/goose) |
| `cline` | 面向 IDE 工作流的 AI 编码助手，社区热度长期较高。 | [GitHub](https://github.com/cline/cline) |
| `aider` | 偏向实际改代码与提交循环的老牌 CLI 助手。 | [GitHub](https://github.com/paul-gauthier/aider) |
| `continue` | 从 IDE 助手演进到 PR / CI 中的 AI 检查与代码治理路线。 | [GitHub](https://github.com/continuedev/continue) |
| `cursor` | 产品化 AI IDE 代表项，体现“编辑器即 Agent 入口”的路线。 | [GitHub](https://github.com/cursor/cursor) |
| `qwen-code` | 阿里系开源终端 coding agent，围绕 Qwen coder 能力优化。 | [GitHub](https://github.com/QwenLM/qwen-code) |
| `MiMo-Code` | 小米 MiMo 团队的终端原生 coding agent，强调持久记忆、checkpoint、subagent 与目标判定。 | [GitHub](https://github.com/XiaomiMiMo/MiMo-Code) |
| `dao-code` | 围绕 DeepSeek V4 长上下文与 prefix cache 优化的低成本终端 coding agent。 | [GitHub](https://github.com/tigicion/dao-code) |
| `learn-agent` | 从零实现 coding agent 的渐进式教程，覆盖 agent loop、预算、压缩、权限和工具披露。 | [GitHub](https://github.com/7-e1even/learn-agent) |
| `Godcoder` | 本地优先的桌面 coding agent，强调 BYOK、Harness mode、CoWork mode 与 MCP 接入。 | [GitHub](https://github.com/eli-labz/Godcoder) |
| `agterm` | 面向多 agent session 的 macOS 原生终端，用 workspace、status hooks 和 `agtermctl` 管理长任务。 | [GitHub](https://github.com/umputun/agterm) |
| `codex-plugin-cc` | OpenAI 的 Claude Code 插件，在 Claude Code 内调用 Codex 做审查、对抗式审查、救援和会话转移。 | [GitHub](https://github.com/openai/codex-plugin-cc) |
| `herdr` | 终端原生的多 agent session 管理器，用真实 pane、持久会话和状态识别管理 Claude Code、Codex、Copilot 等工具。 | [GitHub](https://github.com/ogulcancelik/herdr) |
| `claude-antigravity-agents` | Claude Code skill，把长审查、研究和第二意见任务委派给 Google Antigravity CLI 子 agent。 | [GitHub](https://github.com/markfulton/claude-antigravity-agents) |
| `oh-my-openagent` | 面向复杂代码库的低 token coding agent harness，围绕 Codex、OpenCode 等生态做上下文与编排优化。 | [GitHub](https://github.com/code-yeongyu/oh-my-openagent) |
| `Codex-X` | Codex 桌面/CLI 的本地配置控制面，覆盖 Provider、Auth、TOML、会话、Skills 与 MCP 管理。 | [GitHub](https://github.com/yynxxxxx/Codex-X) |
| `tau` | Hugging Face 组织下的极简终端 coding agent，也是可读的 agent harness 教学实现。 | [GitHub](https://github.com/huggingface/tau) |
| `codex-hygiene` | 面向 Codex Desktop 的上下文、工具表面、MCP / app / skill 可用性和长线程 replay 诊断 skill。 | [GitHub](https://github.com/sunflower-of-parchman/codex-hygiene) |
| `tabby` | 自托管、可本地部署的开源 AI 编码助手。 | [GitHub](https://github.com/TabbyML/tabby) |
| `zed` | 高性能、多人协作的代码编辑器，体现 AI 时代开发入口向编辑器本体回流。 | [GitHub](https://github.com/zed-industries/zed) |
| `orca` | 桌面、手机与自管运行时的 bots / 编码工作台；默认 Full access、请求者批准与 Cloud / cookie 出口须分别核。 | [GitHub](https://github.com/stablyai/orca) / [解读](./projects/orca/README.md) |
| `tura` | 本地开源 coding agent，强调用更少 turn / token 完成长时程工程任务并保留 benchmark 证据。 | [GitHub](https://github.com/Tura-AI/tura) |
| `grok-build` | xAI/SpaceXAI 开源的终端 coding agent harness，支持 TUI、headless/CI 与 ACP。 | [GitHub](https://github.com/xai-org/grok-build) |
| `clodex-ide` | 本地优先、强调受控执行和用户审查的开源 agentic IDE。 | [GitHub](https://github.com/mereyabdenbekuly-ctrl/clodex-ide) |
| `klaatcode` | KlaatAI 的终端原生 coding agent，用服务端模型路由和代码图谱降低长任务成本。 | [GitHub](https://github.com/KlaatAI/klaatcode) |
| `codex-router` | Codex 外部模型路由器，把 Kimi、DeepSeek 等 provider 接入 Codex model picker。 | [GitHub](https://github.com/duolahypercho/codex-router) |
| `ego-lite` | 为外部 coding agent 提供独立 browser Space 的 macOS 浏览器；迁移登录态前须隔离 profile、最小权限并审计网络数据流。 | [GitHub](https://github.com/citrolabs/ego-lite) |
| `munder-difflin` | 以真实终端 CLI、文件型消息/记忆与人工闸门编排本地多 agent 的桌面 harness；不是沙箱，须审计权限和许可证。 | [GitHub](https://github.com/chaitanyagiri/munder-difflin) |
| `LoopForge` | 自托管 Coding Agent 聊天与 SOP 交付，组合脚本、独立复核和人工关卡；默认注册、团队可见性、Docker socket 与迁移须治理。 | [GitHub](https://github.com/Tencent/LoopForge) / [解读](./projects/LoopForge/README.md) |

### Agent 框架与技能生态

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| `demolab` | Gemini团队研究 / 前端 / 视觉技能；四项工作流、作者偏好评测、宿主权限与图像调用费用须分别核。 | [GitHub](https://github.com/google-gemini/demolab) / [解读](./projects/demolab/README.md) |
| `NOCA` | 隔离目标机的电脑操作研究工具；正式 / 预发行、三种模式的批准、任务证据与预算须分开核。 | [GitHub](https://github.com/NVIDIA/NOCA) / [解读](./projects/NOCA/README.md) |
| `agent-governance-toolkit` | Agent策略 / 身份 / sandbox与审计组件；包版本、真实接入路径、7Full / 3Partial自评与认证须分开核。 | [GitHub](https://github.com/microsoft/agent-governance-toolkit) / [解读](./projects/agent-governance-toolkit/README.md) |
| `trueforge` | Chat / API / UI SDK的Agent运行层；分渠道版本、annotation审批、条件本地sandbox与评测费用分母须分别核。 | [GitHub](https://github.com/truefoundry/trueforge) / [解读](./projects/trueforge/README.md) |
| `delegate-skills` | 21种CLI执行器与lane技能；tag / 主线、只读强度、恢复配置和真实diff验收须分别核。 | [GitHub](https://github.com/amElnagdy/delegate-skills) / [解读](./projects/delegate-skills/README.md) |
| `harness2` | 固定权重的递归 harness 研究框架；最终选择池、完整费用、公开评分泄漏和执行权限须分别核。 | [GitHub](https://github.com/google-research/harness2) / [解读](./projects/harness2/README.md) |
| `blender-skills` | 95 项 Blender 技术美术技能；版本漂移、Windows MCP 配置、Meshy 费用与真实资产验收须分别核。 | [GitHub](https://github.com/arjun988/blender-skills) / [解读](./projects/blender-skills/README.md) |
| `PraisonAI` | Python Agent、工作流与本地模型；分包版本、批准布尔值漂移、执行位置与企业早期功能须分别核。 | [GitHub](https://github.com/MervinPraison/PraisonAI) / [解读](./projects/PraisonAI/README.md) |
| `agnes-harness` | 面向现场交付的插件运行框架；源码预览、桌面文档漂移、平台隔离与默认 Trace 上传须分别核。 | [GitHub](https://github.com/AgnesAI-Labs/agnes-harness) / [解读](./projects/agnes-harness/README.md) |
| `khazix-skills` | 七项中文技能与本机 CLI 协作；只读场景、ACP 自动批准、磁盘清理和服务许可分别核。 | [GitHub](https://github.com/KKKKhazix/khazix-skills) / [解读](./projects/khazix-skills/README.md) |
| `threejs-game-skills` | Three.js 玩法、画面、素材与 QA 技能包；当前 run 证据、真实视听、付费恢复与素材许可须分别核。 | [GitHub](https://github.com/majidmanzarpour/threejs-game-skills) / [解读](./projects/threejs-game-skills/README.md) |
| `LangBot` | 多平台聊天机器人、工作流与插件平台；正式 / 主线、插件自动授权、Box 宿主权限与升级恢复须分别核。 | [GitHub](https://github.com/langbot-app/LangBot) / [解读](./projects/LangBot/README.md) |
| `icm-architect` | 以目录、契约与检查组织可接续流程；方法边界、迁移引用和脚本检查覆盖须分别核。 | [GitHub](https://github.com/RinDig/icm-architect) / [解读](./projects/icm-architect/README.md) |
| `infisical` | 凭据、访问与 Agent Vault 代理；session token、默认转发、隔离拓扑、日志与 MIT / EE 许可分别核。 | [GitHub](https://github.com/Infisical/infisical) / [解读](./projects/infisical/README.md) |
| `A2A` | 跨框架 Agent 发现与任务通信规范；协议 / SDK 版本、发送去重、取消、通知和多租户授权分别核。 | [GitHub](https://github.com/a2aproject/A2A) / [解读](./projects/A2A/README.md) |
| `plugins` | Cursor 插件目录与 manifest schema；165 条目、宿主兼容、OAuth 角色与真实写入批准分别核。 | [GitHub](https://github.com/cursor/plugins) / [解读](./projects/plugins/README.md) |
| `CLI-Anything` | 生成软件 CLI 与 Hub / Matrix；0.4.1、远程安装、可安装预检和真实后端输出须分别核。 | [GitHub](https://github.com/HKUDS/CLI-Anything) / [解读](./projects/CLI-Anything/README.md) |
| `airflow` | DAG 编排数据、模型与 Agent 步骤；核心 / provider 版本、可执行作者权限、重试副作用与费用须分别核。 | [GitHub](https://github.com/apache/airflow) / [解读](./projects/airflow/README.md) |
| `appwrite` | 应用与 Agent 的统一后端；Cloud OAuth / 本地 MCP、server key、写批准及发行差异须分别核。 | [GitHub](https://github.com/appwrite/appwrite) / [解读](./projects/appwrite/README.md) |
| `rig` | Rust LLM 库与 Bevy 插件编码 Agent；0.47 配置迁移、默认审批 / 脱敏 / 预算与 safe 含义须核。 | [GitHub](https://github.com/0xPlaygrounds/rig) / [解读](./projects/rig/README.md) |
| `cli-agent-orchestrator` | AWS Labs 的多 CLI Agent 控制面；provider 限制强度、Codex 默认 yolo、委派上限与认证须分别核。 | [GitHub](https://github.com/awslabs/cli-agent-orchestrator) / [解读](./projects/cli-agent-orchestrator/README.md) |
| `agentscope` | Python Agent SDK 与应用服务；权限模式、本机 / sandbox 后端、reply 预算与开发版文档须分别验收。 | [GitHub](https://github.com/agentscope-ai/agentscope) / [解读](./projects/agentscope/README.md) |
| `app-store-compliance` | 商店发布手册、静态 guard 与 Agent 技能；未检查放行、人工证据、宿主安装和 ORA 许可须核。 | [GitHub](https://github.com/mjmirza/app-store-compliance) / [解读](./projects/app-store-compliance/README.md) |
| `Claude-BugHunter` | 授权安全研究技能与决策支持流程；范围匹配、宿主安装、历史评测和双许可须分别核。 | [GitHub](https://github.com/elementalsouls/Claude-BugHunter) / [解读](./projects/Claude-BugHunter/README.md) |
| `SkillEvaluator` | 三层技能评测与有 / 无技能对照；静态质量、CI advisory、失败覆盖、模型出口和费用分别核。 | [GitHub](https://github.com/NVIDIA/SkillEvaluator) / [解读](./projects/SkillEvaluator/README.md) |
| `ha-mcp` | Home Assistant 的 MCP 管理面；管理员身份、普通 / readonly 入口与客户端策略分别核。 | [GitHub](https://github.com/homeassistant-ai/ha-mcp) / [解读](./projects/ha-mcp/README.md) |
| `gemini-api-cli` | 让现有 Agent 经 Shell 调用 Gemini 模型与托管任务；dry-run、凭据来源、远端状态和预算需分别核。 | [GitHub](https://github.com/google-gemini/gemini-api-cli) / [解读](./projects/gemini-api-cli/README.md) |
| `switch` | 将聊天频道连接人与 Agent 的 room；稳定包、执行器权限、默认遥测与 Commons Clause 须分别核。 | [GitHub](https://github.com/sandbox-quantum/switch) / [解读](./projects/switch/README.md) |
| `gemini-skills` | 四个 Gemini API 开发技能；动态文档、CLI 凭据、云端存储与视频上限冲突需核。 | [GitHub](https://github.com/google-gemini/gemini-skills) / [解读](./projects/gemini-skills/README.md) |
| `open-duet` | 具名 AI 同事、记忆与审批工作区；桌面账号、单 owner 自托管、可选电脑和实验功能须分别验收。 | [GitHub](https://github.com/Anil-matcha/open-duet) / [解读](./projects/open-duet/README.md) |
| `sandcastle` | TypeScript 编排 coding agents 与原生 / 云 sandbox；网络、凭据、分支默认和自动合并须分别核对。 | [GitHub](https://github.com/mattpocock/sandcastle) / [解读](./projects/sandcastle/README.md) |
| `nature-skills` | 论文阅读、写作与图件技能库；完整共享依赖、来源、安装更新与评估范围需核对。 | [GitHub](https://github.com/Yuan1z0825/nature-skills) / [解读](./projects/nature-skills/README.md) |
| `SimpleEnglish` | 用受控语言规则约束英文技术写作；技能 / hook、旧版格式指标与读者理解分开评估。 | [GitHub](https://github.com/AminBlg/SimpleEnglish) / [解读](./projects/SimpleEnglish/README.md) |
| `deepagents` | LangGraph 上的长任务 harness；默认状态文件、宿主执行与真正 sandbox 的边界要分清。 | [GitHub](https://github.com/langchain-ai/deepagents) / [解读](./projects/deepagents/README.md) |
| `infinity` | Rust 消息驱动 Agent runtime / RAP；FIFO、持久存储与外部动作幂等须独立验收。 | [GitHub](https://github.com/hydro-project/infinity) / [解读](./projects/infinity/README.md) |
| `impeccable` | 设计词汇、24 命令与确定性 detector；安装 hook、catalog 联网和视觉验收须核。 | [GitHub](https://github.com/pbakaus/impeccable) / [解读](./projects/impeccable/README.md) |
| `oh-my-claudecode` | Claude Code 任务编排与终端 workers；插件 / CLI 两轨、自动批准与共享权限须核。 | [GitHub](https://github.com/Yeachan-Heo/oh-my-claudecode) / [解读](./projects/oh-my-claudecode/README.md) |
| `mcp-grafana` | 让 Agent 查询监控并管理资源；写开关、双层认证、默认使用统计与查询成本须治理。 | [GitHub](https://github.com/grafana/mcp-grafana) / [解读](./projects/mcp-grafana/README.md) |
| `AutoSwarm` | 把已有 Agent 接成可跟踪委派流程；dev 主线、原生能力、上下文出口与权限须分别核。 | [GitHub](https://github.com/HKUDS/AutoSwarm) / [解读](./projects/AutoSwarm/README.md) |
| `harnessrouter` | 统一多种 Agent harness 的任务 / 会话 API；默认口令、共享容器与 provider 数据出口须核。 | [GitHub](https://github.com/HarnessRouter/harnessrouter) / [解读](./projects/harnessrouter/README.md) |
| `skill-recorder` | 把屏幕工作录制整理为步骤、技能和自动化；完整采集、云端分析与按进程隐私确认须核。 | [GitHub](https://github.com/microsoft/skill-recorder) / [解读](./projects/skill-recorder/README.md) |
| `agentskills` | Agent Skills 开放格式与渐进加载规范；元数据兼容不保证脚本安全、宿主权限一致或业务正确。 | [GitHub](https://github.com/agentskills/agentskills) / [解读](./projects/agentskills/README.md) |
| `sandbox-runtime` | 用 OS 原语及网络代理约束命令 / MCP；默认可读、宽域名、Unix socket 与弱化开关决定实际隔离边界。 | [GitHub](https://github.com/anthropics/sandbox-runtime) / [解读](./projects/sandbox-runtime/README.md) |
| `chops` | macOS 多工具技能管理器；无 App Sandbox，远程可写及 FSL 许可需明确。 | [GitHub](https://github.com/Shpigford/chops) / [解读](./projects/chops/README.md) |
| `OpenBot` | 基于 AG-UI 的 AI 同事平台，提供独立浏览器、策略和审计；默认单用户与自动学习须配置。 | [GitHub](https://github.com/CopilotKit/OpenBot) / [解读](./projects/OpenBot/README.md) |
| `dsh-im` | 把 IM 机器人接到 DeepSeek Harness；渠道访问模式、默认群归档和文件回传范围须逐项核。 | [GitHub](https://github.com/xmanrui/dsh-im) / [解读](./projects/dsh-im/README.md) |
| `eino` | Go 的组件、图编排与 ADK；支持流式、工具和中断恢复，审批规则、并发副作用及状态存储由应用治理。 | [GitHub](https://github.com/cloudwego/eino) / [解读](./projects/eino/README.md) |
| `cc-skills-golang` | Go 专项 Agent 指令与参考资料；跨技能依赖、安装指向及作者评估口径须核。 | [GitHub](https://github.com/samber/cc-skills-golang) / [解读](./projects/cc-skills-golang/README.md) |
| `gepa` | 用执行反馈、LLM 反思与 Pareto 搜索优化文本参数；评估泄漏、执行权限、模型费用和版本须治理。 | [GitHub](https://github.com/gepa-ai/gepa) / [解读](./projects/gepa/README.md) |
| `Fabric` | 以可复用 patterns 和 CLI 管道调用模型；当前 REST 对非回环监听要求 key，模板和数据出口须审查。 | [GitHub](https://github.com/danielmiessler/Fabric) / [解读](./projects/Fabric/README.md) |
| `ASPIRE` | 让 coding agent 在模拟反馈中积累机器人技能；seed 初始化、结构检查和实体实验边界需分开。 | [GitHub](https://github.com/NVlabs/ASPIRE) / [解读](./projects/ASPIRE/README.md) |
| `lazyskills` | Agent skills 库存、可见性、doctor 与恢复 TUI；需审技能来源；README 有 star 抽贴纸活动。 | [GitHub](https://github.com/alvinunreal/lazyskills) / [解读](./projects/lazyskills/README.md) |
| `open-computer-use` | 跨平台本地 MCP 桌面控制与 JS REPL；无 session approval，系统认证集成需独立验收。 | [GitHub](https://github.com/iFurySt/open-computer-use) / [解读](./projects/open-computer-use/README.md) |
| `BMAD-METHOD` | 把需求、架构、构建与评审串起来；稳定 v6 与 main v7 alpha 分开，安装模块相当于执行代码。 | [GitHub](https://github.com/bmad-code-org/BMAD-METHOD) / [解读](./projects/BMAD-METHOD/README.md) |
| `pstack-claude` | 跨宿主移植严谨开发工作流；hook、模型费用、源码 / transcript 外发和兼容性须分别验证。 | [GitHub](https://github.com/michael-denyer/pstack-claude) |
| `artemis` | Android 测试闭环与 replay 有工程价值；99%+ 为作者报告，真实设备权限与无账号 console 须收敛。 | [GitHub](https://github.com/google/artemis) |
| `scion` | Hub / Broker、身份和容器支撑协作；agent full role、共享 mount 和 token observe / enforce 边界须审阅。 | [GitHub](https://github.com/GoogleCloudPlatform/scion) |
| `firstmate` | 指令与脚本把 CLI agent 变为主管；worktree 不是 OS 隔离，Calm 不删上下文，codex-app backend 仍 blocked。 | [GitHub](https://github.com/kunchenguid/firstmate) |
| `phone-harness` | 通过 iPhone Mirroring / adb / HTTPS 为 Agent 提供手机屏幕与动作；默认内容相关遥测、真实账号与外部动作须收敛。 | [解读](./projects/phone-harness/README.md) · [GitHub](https://github.com/ShawnPana/phone-harness) |
| `agentmesh` | 以 workload identity、task attenuation、加密 P2P 与 egress 凭据连接跨环境 Agent；明确不提供 OS / 容器 sandbox。 | [GitHub](https://github.com/google/agentmesh) |
| `azure-skills` | 微软官方 Azure skills + Azure / Foundry MCP 插件；200+ tools 的云写权限、`npx` 供应链、telemetry、RBAC 与预算须联合治理。 | [GitHub](https://github.com/microsoft/azure-skills) |
| `apify-mcp-server` | 把 Apify Store 中数千个 scraper / automation Actors 暴露为可动态发现的 MCP tools；默认遥测、外部网站访问、可写工具和 agentic payment 须显式收敛。 | [GitHub](https://github.com/apify/apify-mcp-server) |
| `k-skill` | 面向韩国交通、政务、法律、金融、医疗与生活服务的 125 个 Agent Skills；动态 CLI、proxy、浏览器权限与全局安装须按 skill 收敛。 | [GitHub](https://github.com/NomaDamas/k-skill) |
| `unreal-engine-skills-for-claude-code-plugin` | Epic 官方 Claude Code / Unreal MCP skills 与 hook；live editor、任意 Python、跳过权限和批量资产写入须在工程副本中验收。 | [GitHub](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin) |
| `agentscope-java` | 面向 Java 企业生态的长时程 Agent framework / harness，覆盖事件、权限、memory、subagent、sandbox 与分布式恢复；统一接口不等于统一隔离强度。 | [GitHub](https://github.com/agentscope-ai/agentscope-java) |
| `docker-agent` | Docker 的声明式 Agent builder / runtime，覆盖 MCP、多 Agent、RAG、评估、OCI 与 sandbox 编排；safety default、telemetry、secret 和 mount 须治理。 | [GitHub](https://github.com/docker/docker-agent) |
| `mxc` | Microsoft 的跨平台不可信执行 SDK，以统一 policy 连接 ProcessContainer、Bubblewrap、Seatbelt 与多类 VM backend；隔离强度须逐 backend 验证。 | [GitHub](https://github.com/microsoft/mxc) |
| `agent-framework` | Microsoft 的 Python / .NET Agent 与 graph workflow 框架，覆盖 checkpoint、hosting、skills 和观测；多包版本、provider 数据流和恢复语义须固定。 | [GitHub](https://github.com/microsoft/agent-framework) |
| `ADR` | Uber 的 Agent 工具发现、遥测、合成安全 benchmark 与 detector 套件；开源版不含 Prevention / Explorer，敏感日志和复现范围须分开。 | [GitHub](https://github.com/uber/ADR) |
| `agent-sandbox` | 用 Kubernetes CRD、Claim 与 WarmPool 管理有状态 Agent workload；生命周期控制不等于强隔离，runtime、egress 与 service account 须外部收敛。 | [GitHub](https://github.com/kubernetes-sigs/agent-sandbox) |
| `n8n-skills` | 以 14 个 skills、router 与 hooks 指导 n8n workflow 构建和校验；提醒 / validation 不是授权层，credential、trigger 与生产写入须审批。 | [GitHub](https://github.com/czlonkowski/n8n-skills) |
| `claude-plugins-community` | Anthropic 的社区插件市场只读镜像，registry 含固定来源 SHA；自动扫描 / 审批不替代逐插件权限、外发、许可与副作用审计。 | [GitHub](https://github.com/anthropics/claude-plugins-community) |
| `hexstrike-ai` | 汇总 150+ offensive tools 与 MCP / Agent 的安全自动化平台；默认全网卡监听、通用执行路由和授权范围要求断网靶场收敛。 | [GitHub](https://github.com/0x4m4/hexstrike-ai) |
| `e2e` | 将自然语言 Agent 步骤、确定性 locator / assertion 与 replay cache 结合的 Web / mobile 测试框架；code-trust、跨 origin 和 telemetry 须审计。 | [GitHub](https://github.com/tester-army/e2e) |
| `webbrain` | 以 accessibility tree、权限模式和 MCP 操作真实已登录浏览器；prompt injection、云 / 本地 provider、分享开关与跳过权限须审计。 | [GitHub](https://github.com/webbrain-one/webbrain) |
| `gh-aw` | 将 Markdown Agent workflow 编译为 GitHub Actions，并用只读 job / safe output 控制写入；权限、runner、网络、锁文件和版本漏洞仍须复核。 | [GitHub](https://github.com/github/gh-aw) |
| `agentgateway` | 面向 LLM / MCP / A2A 的 Rust proxy，统一 routing、RBAC、budget、guardrail 与 telemetry；集中数据面和 policy 配置须做对抗验证。 | [GitHub](https://github.com/agentgateway/agentgateway) |
| `awesome-codex-plugins` | 含 250 个条目与镜像 bundle 的 Codex / ChatGPT plugin marketplace；集中 scanner 阈值、可选 source CI 与浮动 main 不能替代逐包审计。 | [GitHub](https://github.com/hashgraph-online/awesome-codex-plugins) |
| `planning-with-files` | 用三份 Markdown、lifecycle hook、attestation 与 completion gate 持久化长任务计划；重注入和显式 session replay 须按敏感上下文治理。 | [GitHub](https://github.com/OthmanAdi/planning-with-files) |
| `claude-octopus` | 以显式命令编排十二类外部 provider、council、审查与长流程；共识、自动路由、成本、外发和安全文档漂移须独立治理。 | [GitHub](https://github.com/nyldn/claude-octopus) |
| `Claude-Code-Game-Studios` | 把 49 Agent、74 Skill、hooks、rules 与模板编码为游戏开发工作室；角色与文档门不能替代引擎运行和真实 playtest。 | [GitHub](https://github.com/Donchitos/Claude-Code-Game-Studios) |
| `cordis` | 以可撤销 effect、reactive coeffect、service 与 HMR 管理动态组件生命周期；RC API 和未登记外部副作用不受自动回滚保证。 | [GitHub](https://github.com/cordiverse/cordis) |
| `iFixAi` | 以固定 60 项检查、fixture、跨 provider judge 与 manifest 诊断 Agent 治理行为；分数不是认证，报告可能保存敏感模型输入输出。 | [GitHub](https://github.com/ifixai-ai/iFixAi) |
| `skillhub` | 自托管 Agent Skill registry，提供 namespace、版本、RBAC、审核、扫描与 CLI；扫描和上架不能证明包安全或许可可再分发。 | [GitHub](https://github.com/iflytek/skillhub) |
| `ouroboros` | 用 interview、冻结 Seed、ledger 与 evaluation gate 组织多宿主 coding workflow；“Agent OS”不是 sandbox，默认有限 telemetry 须按政策配置。 | [GitHub](https://github.com/Q00/ouroboros) |
| `unity-mcp` | 以 47 个 MCP 工具操作 Unity scene、asset、script、test 与 build；须在工程副本、固定实例和最小 tool group 中验收。 | [GitHub](https://github.com/CoplayDev/unity-mcp) |
| `anythingmcp` | 把 REST / SOAP / GraphQL / OData / SQL 转成 MCP tools 的自托管 gateway；集中凭据、完整响应审计、写操作与模型数据流须最小化。 | [GitHub](https://github.com/HelpCode-ai/anythingmcp) |
| `SkillOpt` | 用 rollout、reflection、edit selection 与 validation gate 训练 Markdown skill；作者增益、数据泄漏和持久规则安全须用私有 holdout 重验。 | [GitHub](https://github.com/microsoft/SkillOpt) |
| `redamon` | 把 recon、exploit、post-exploitation、triage 与修复 PR 串联的高危 Agent 红队平台；只可用于书面授权目标和隔离靶场。 | [GitHub](https://github.com/samugit83/redamon) |
| `mobile-mcp` | 以统一 MCP tools 控制 iOS / Android 模拟器与真机；工具覆盖安装、屏幕、日志、剪贴板和 cloud device，须使用专用测试设备。 | [GitHub](https://github.com/mobile-next/mobile-mcp) |
| `monty` | Pydantic 的 Rust 语言级 Python sandbox，默认无文件 / 网络 / FFI；不是 OS 隔离，host capability 和资源生命周期须最小化。 | [GitHub](https://github.com/pydantic/monty) |
| `mcp` | Microsoft 官方 MCP server 源码与目录；每个 local / remote server、tenant scope、write capability 和独立版本必须分开治理。 | [GitHub](https://github.com/microsoft/mcp) |
| `openrig` | 用 RigSpec、稳定 seat、tmux、daemon、队列和快照编排 Claude Code / Codex 团队；会写用户级 trust、hooks 与 skills，控制面不是 sandbox。 | [GitHub](https://github.com/mvschwarz/openrig) |
| `starnet` | 用像素风 station 投影真实多 Agent、能力、预算、交接和交付；local-first 外发项、明文状态与无人值守执行须审计。 | [GitHub](https://github.com/androoAGI/starnet) |
| `portal-ai-plugins` | Spotify Portal 的官方 Claude Code / Codex / Cursor plugin marketplace；认证、生产 actions、AiKA 数据流和无 Release 版本固定须治理。 | [GitHub](https://github.com/spotify/portal-ai-plugins) |
| `microsandbox` | 以本地 microVM、OCI、snapshot / branch 与多语言 SDK 隔离 Agent workload；beta、egress、secret、volume 和安装供应链须对抗验证。 | [GitHub](https://github.com/superradcompany/microsandbox) |
| `treg` | 面向 Agent 工具的 registry、credential relay 与按次计费目录；集中 secret / 执行权限、扫描上传和非标准 hosted-service 许可须严格治理。 | [GitHub](https://github.com/superdesigndev/treg) |
| `nasiko` | 统一 A2A、MCP、LLM router、OCI registry、flow guard 和 trace 的自托管多 Agent 控制面；用户级 hook / 路由与容器隔离须实测。 | [GitHub](https://github.com/Nasiko-Labs/nasiko) |
| `substrate` | 在 Kubernetes 上复用 worker、快照与路由来运行大量有状态 Agent 的执行底座；早期 threat model 明写当前实现几乎未安全加固。 | [GitHub](https://github.com/agent-substrate/substrate) |
| `tunnel-client` | OpenAI 的客户侧 Secure MCP Tunnel client，以出站连接把私有 MCP 接到 ChatGPT / Codex / API；连接安全不替代工具授权。 | [GitHub](https://github.com/openai/tunnel-client) |
| `smolvm` | 以独立 guest kernel、OCI image、Smolfile 与 live branch 运行 Agent workload 的轻量 microVM；显式转发能力与 release 供应链须审计。 | [GitHub](https://github.com/smol-machines/smolvm) |
| `yichen-skills` | 覆盖内容、研究、微信 / 企业微信、本地数据与记忆的个人 Skill 集合；根许可仅限个人学习 / 非商业使用，高权限能力须逐项授权。 | [GitHub](https://github.com/mcncarl/yichen-skills) |
| `skill-up` | 阿里巴巴的 Agent Skill 评测与演进 CLI，用 YAML、多 engine、judge、报告与 CI 建立回归闭环；须防自动改 eval 过拟合。 | [GitHub](https://github.com/alibaba/skill-up) |
| `buzz` | Block 的人机协作 relay，把人类、Agent、workflow、Git 与 audit 写入同一签名事件流；rate limit 和部分 workflow 仍未完成。 | [GitHub](https://github.com/block/buzz) |
| `BrowserSkill` | 通过本地 CLI / daemon 与 Chrome / Edge 扩展把 Agent 接到真实登录态；借用确认重要，但 `<all_urls>`、debugger 与真实账号仍是高权限边界。 | [GitHub](https://github.com/Tencent/BrowserSkill) |
| `harness-sdk` | Strands 的 Python / TypeScript 进程内 agent harness SDK，覆盖 tools、memory、hooks、guardrails、tracing 与 eval；工具权限仍需应用层治理。 | [GitHub](https://github.com/strands-agents/harness-sdk) |
| `runtime` | E2B 的 Firecracker microVM sandbox backend，支持 snapshot、pause/resume、fork 与 envd；单机 Embed 只是 evaluation package。 | [GitHub](https://github.com/e2b-dev/runtime) |
| `ASC` | 面向 agent / 移动研究者的按需 Android 反编译 CLI，以只读查询和最小 DEX 重建减少大型 APK 预处理；性能与恶意输入边界须独立复现。 | [GitHub](https://github.com/MG1937/ASC) |
| `awesome-claude-skills` | Composio 维护的跨 agent skill 目录与 SaaS 动作集合；目录收录不是安全/质量认证，根许可与各 skill 许可须逐项核验。 | [GitHub](https://github.com/ComposioHQ/awesome-claude-skills) |
| `oh-my-hermes` | Hermes Agent 的工作流、模型路由、skills、证据状态和 review-first memory 操作层；产品 A/B 尚无发布 measured run。 | [GitHub](https://github.com/rlaope/oh-my-hermes) |
| `eigenwise-toolshed` | 六个可独立安装的 Claude Code 插件，覆盖仓库地图、条件规则、side work、模型网关、observability 与维护。 | [GitHub](https://github.com/Eigenwise/eigenwise-toolshed) |
| `zeroclaw` | Rust 多 provider / 多 channel 个人 agent runtime；sandbox 自动降级、默认网络和 YOLO 高权限边界须实测。 | [GitHub](https://github.com/zeroclaw-labs/zeroclaw) |
| `Claude-Red` | 将 23 类进攻安全方法封装成 78 个 Claude skills；只限书面授权靶场，skill 文本和模型策略不能替代访问控制。 | [GitHub](https://github.com/SnailSploit/Claude-Red) |
| `book-to-skill` | 把书籍、文档目录或多源资料转换为分章节可按需加载的 agent skill；解析、token 降幅和衍生笔记版权须核验。 | [GitHub](https://github.com/virgiliojr94/book-to-skill) |
| `CubeSandbox` | 基于 RustVMM/KVM 的 E2B-compatible agent microVM sandbox，提供 egress 与 credential proxy；性能和隔离均须对抗复现。 | [GitHub](https://github.com/TencentCloud/CubeSandbox) |
| `i-have-adhd` | 行动优先的回答规则与多宿主接入；0.5.0 / 主线 hooks、持久配置和历史失败评测须分别核。 | [GitHub](https://github.com/ayghri/i-have-adhd) / [解读](./projects/i-have-adhd/README.md) |
| `teamai-cli` | 用 Git/MR 在多种 agent 宿主间同步 skills、rules、hooks、MCP 与团队知识；自动 pull 和用户级注入须按高信任供应链治理。 | [GitHub](https://github.com/Tencent/teamai-cli) |
| `superplane` | 以 factory、work order、automation line 与 run 把高置信 backlog 转成可审阅 PR；beta、connector 权限、幂等和官网比例须复核。 | [GitHub](https://github.com/superplanehq/superplane) |
| `camofox-browser` | 面向 agents 的 Camoufox / REST 浏览器服务，支持 accessibility refs、持久会话和反检测能力；绕过宣传、登录态、默认网络绑定与 telemetry 须严格审计。 | [GitHub](https://github.com/jo-inc/camofox-browser) |
| `cve-mcp-server` | 聚合 CVE、EPSS、CISA KEV、PoC 和威胁情报的 MCP server；风险公式、缓存、资产映射与 README / LICENSE 许可冲突须复核。 | [GitHub](https://github.com/mukul975/cve-mcp-server) |
| `openai-plugins` | OpenAI 的 Codex plugin 示例和 64-entry marketplace 清单；官方 / curated 不等于逐项安全、兼容或已有统一许可。 | [GitHub](https://github.com/openai/plugins) |
| `marketingskills` | 用共享产品定位连接 CRO、文案、SEO/AEO、广告、分析与 RevOps 的 agent skills；不能替代市场事实、真实实验或发布审批。 | [GitHub](https://github.com/coreyhaines31/marketingskills) |
| `METATRON` | 本地编排 nmap/nikto 等侦察并由 Ollama 分析的渗透测试 CLI；仅限书面授权靶场，模型与免责声明不能防止越界。 | [GitHub](https://github.com/sooryathejas/METATRON) |
| `context-mode` | 本地 MCP / hooks / FTS5 与 Code Mode；字节节省分母、宿主权限、清扫与另行托管 Gateway 须分别核。 | [GitHub](https://github.com/mksglu/context-mode) / [解读](./projects/context-mode/README.md) |
| `agent-teams-ai` | 将多 runtime 团队、Kanban、消息、日志、diff、终端与预算合入 Electron 控制面；worktree 和审批不证明隔离或正确完成。 | [GitHub](https://github.com/777genius/agent-teams-ai) |
| `agentdesktop` | Solo.io 的桌面 AI 工具治理层，清点并管理 harness、MCP、skills、sandbox 意图、身份和 gateway 凭据；client label 不是进程级证明。 | [GitHub](https://github.com/agentdesktop-dev/agentdesktop) |
| `loopx` | 跨 Codex、Claude Code 等 harness 保存 goal、gate、evidence、quota 与 handoff 的长时程控制层；不是 OS sandbox 或自主生产控制器。 | [GitHub](https://github.com/huangruiteng/loopx) |
| `text-to-cad` | CAD、DXF、URDF / SRDF / SDF、DfAM、G-code 与打印交接的 agent skills；生成与 watertight 不能替代工程审核和物理安全。 | [GitHub](https://github.com/earthtojake/text-to-cad) |
| `humanizer` | 用 35 类可审阅写作规则减少 AI 腔的跨宿主 skill；自然度不能替代事实、原创、语义保持和 AI 辅助披露审核。 | [GitHub](https://github.com/blader/humanizer) |
| `skills-manager` | 以中央库、CLI、Git 备份和多设备同步管理 53 个上游列出的 agent/tool skills；跨宿主写入与后台 push 是高权限边界。 | [GitHub](https://github.com/xingkongliang/skills-manager) |
| `ui-skills` | 通过 Web、CLI 与 MCP 分发设计工程 skills；规则不能替代品牌、无障碍、视觉回归和用户验证。 | [GitHub](https://github.com/ibelick/ui-skills) |
| `skills-hub` | 以中央库和 symlink/copy 管理 47 个上游列出的 coding-tool skills；自动更新与批量同步会扩大供应链风险。 | [GitHub](https://github.com/qufei1993/skills-hub) |
| `agent-browser` | 用快照引用驱动浏览器；0.41 工具 / session 迁移、opt-in 策略与 allowlist 后端限制需分别核。 | [GitHub](https://github.com/vercel-labs/agent-browser) / [解读](./projects/agent-browser/README.md) |
| `arcbox` | 在 macOS 上以独立内核 Firecracker microVM 运行 agents 与不可信代码；需 M3+/macOS 15+，网络、凭据和控制面仍须对抗验证。 | [GitHub](https://github.com/arcboxlabs/arcbox) |
| `OpenShell` | NVIDIA 的 agent 隔离运行时，在进程外用 gateway、sandbox、策略与推理路由约束文件、网络和凭据；真实隔离强度须按后端对抗验证。 | [GitHub](https://github.com/NVIDIA/OpenShell) |
| `reverse-skill` | 面向授权逆向、CTF、取证和渗透测试的 agent 技能路由包，以 scope、场景 playbook 和证据链约束执行；不能替代书面授权与隔离靶场。 | [GitHub](https://github.com/zhaoxuya520/reverse-skill) |
| `paperclip` | 用组织图、目标、任务、心跳、预算和日志协调外部 agents 的控制面；预算与审计记录不是 OS sandbox，外部动作仍需人工闸门。 | [GitHub](https://github.com/paperclipai/paperclip) |
| `archify` | 将代码库或系统描述转换为带 schema、验证和多格式导出的交互式系统图；图形正确性仍需回到源码和运行时核验。 | [GitHub](https://github.com/tt-a1i/archify) |
| `garden-skills` | 面向 Claude Code、Cursor、Codex 等宿主的网页设计、检索、图像和文章生成技能集合；skill 不是沙箱或事实核验器。 | [GitHub](https://github.com/ConardLi/garden-skills) |
| `netwalk` | 用代码级只读命令策略与范围限制辅助 agent 做已授权网络巡检；配置、扫描与报告仍须最小权限和人工复核。 | [GitHub](https://github.com/ripmilla/netwalk) |
| `GamePhanes` | Godot 游戏 coding agent 的构建、试玩、测试与修复环境，借助外置 harness 做确定性断言；临时副本不等同于 OS 级隔离。 | [GitHub](https://github.com/GamePhanes/GamePhanes) |
| `obsidian-skills` | 让 Claude Code、Codex、OpenCode 等 agent 按技能规范处理 Obsidian Markdown、Bases、Canvas 与 CLI；真实 vault 仍需最小写入权限和可回滚审查。 | [GitHub](https://github.com/kepano/obsidian-skills) |
| `sprix-sage-router` | 面向开放 A2A 网络的多 agent 路由研究预览，比较独立执行、协作与交接，并显式约束权限、预算、任务 DAG 与上下文转移。 | [GitHub](https://github.com/wang2122/sprix-sage-router) |
| `openwork` | 跨 agent 复用 skills、MCP 与企业连接的桌面工作区/远程 MCP；接入业务系统前应单独核验 OAuth、执行权限与许可。 | [GitHub](https://github.com/different-ai/openwork) |
| `HERO-Anti-OverDefense` | 用四类模式约束 agent 过度防御；不覆盖真实安全和用户指定验证。 | [GitHub](https://github.com/wanshuiyin/HERO-Anti-OverDefense) |
| `toolpermit` | 给本地 MCP `stdio` 调用加 YAML 策略、一次性审批与脱敏审计；不是 OS sandbox。 | [GitHub](https://github.com/sunhao123456sun-svg/toolpermit) |
| `constitution` | 可固定版本的 coding-agent 工作原则；应在下游审阅合并，不能取代权限或沙箱。 | [GitHub](https://github.com/kenn-io/constitution) |
| `inside-coding-agents` | 将 coding-agent 机制、来源证据与可重放实验组织成双语教材和图谱。 | [GitHub](https://github.com/vpromise/inside-coding-agents) |
| `hermes-starter-profile` | Hermes 的最小权限入门 profile，默认关闭终端、文件、浏览器控制和自动化；仍不是 OS 沙箱。 | [GitHub](https://github.com/teknium1/hermes-starter-profile) |
| `KADATH` | 以可锁定基准、冻结证据和种群选择探索 agent 策略的进化 runtime；须约束模型成本、容器和外部权限。 | [GitHub](https://github.com/i3T4AN/KADATH) |
| `unreal-mcp` | 用 MCP 对 UE 5.6/5.8 Blueprint 做分级读取、增量索引和可撤销编辑的本地 bridge。 | [GitHub](https://github.com/ZiggyMar/unreal-mcp) |
| `remove-chinese-ai-tics` | 将中文模型化口癖审计和改写封装为 agent skill；仍需人工核验语义、事实和声口。 | [GitHub](https://github.com/AAzzAAzzAAzzAA/remove-chinese-ai-tics) |
| `macos-disk-cleanup` | 为 coding agent 提供唯读扫描与三级删除风险规则的 macOS 磁盘清理 skill；任何清理动作须人工核验与备份。 | [GitHub](https://github.com/himynameisben/macos-disk-cleanup) |
| `human-writing` | 将中文写作的材料门槛、段落推进与修订硬规则打包为 agent skill；不能替代事实、版权与作者审核。 | [GitHub](https://github.com/KKKKhazix/human-writing) |
| `portable-agent-skills` | 三个跨宿主 skills，覆盖证据型研究、部署前执行 gate 与安装前静态安全审查。 | [GitHub](https://github.com/ch1109/portable-agent-skills) |
| `LongHorizon-Harness` | 用管理、执行、独立审计三角色保存长时程 agent 的已验证状态；外接 MCP 与真实权限仍须另行约束。 | [GitHub](https://github.com/AMAP-ML/LongHorizon-Harness) |
| `ironcode` | 面向 Claude Code/Codex 的工程质量 gate skill，要求用实际测试、构建或运行证据支持完成声明。 | [GitHub](https://github.com/djfksjd/ironcode) |
| `CUSTODY-framework` | 面向组织内自治 agent 的 containment 控制框架，用 Level/Mandate/Reach 盘点权限与可达性。 | [GitHub](https://github.com/malwarejake/CUSTODY-framework) |
| `phoenix` | Hermes Agent 的第三方治理插件，组合模型路由、熔断、自愈、长任务守护与复核；需审阅非商业许可证和 provider 数据边界。 | [GitHub](https://github.com/xyaz1313/phoenix) |
| `codex-agent-team` | 为 Codex 选择最小协作拓扑、验证方式与人工闸门的第三方 skill 及校验脚本。 | [GitHub](https://github.com/youngfor-shoot/codex-agent-team) |
| `celln` | 用 microVM、只读借用工具与 agent/tool 执行通道隔离来运行 agent 生成程序的早期工具。 | [GitHub](https://github.com/sympozium-ai/celln) |
| `impeccable-lite` | 面向 coding agent 的单文件前端设计 judgment skill，刻意不携带插件和运行时 machinery。 | [GitHub](https://github.com/ilindaniel/impeccable-lite) |
| `architect-agent` | 研究型 BPMN 到工具、代码与测试生成工作流，强调确定性流程与评测。 | [GitHub](https://github.com/Commonwealth-Bank-of-Australia/architect-agent) |
| `doubt` | 用可定位的支持、反驳、限定与缺失证据生成可审阅的交互式图谱。 | [GitHub](https://github.com/alsoleg89/doubt) |
| `empathy` | 约束 agent 在对人发布前披露身份、尊重注意力，并判断是否应发送。 | [GitHub](https://github.com/danielroe/empathy) |
| `video-to-skill` | 将有权访问的视频或课程转为带时间戳证据、可安装的 Claude Code/Codex skill。 | [GitHub](https://github.com/Lum1104/video-to-skill) |
| `skill-audit-router` | 盘点可加载 skills、重复/遮蔽项与难路由描述，并支持重测改进。 | [GitHub](https://github.com/rushindrasinha/skill-audit-router) |
| `letsfinddomain-skill` | 为 Codex/Claude Code/Cursor 生成域名候选、批量检查可用性与续费价的只读 skill。 | [GitHub](https://github.com/meepo-it/letsfinddomain-skill) |
| `ai-design-skills` | 落地页策略与视觉规则；硬性风格、真实证明、可访问性与 MIT 通知须分别审查。 | [GitHub](https://github.com/elayadesign/ai-design-skills) / [解读](./projects/ai-design-skills/README.md) |
| `lit-review-skill` | 为 Claude/Codex 等 agent 提供文献检索、书目核验与主张支持度审计。 | [GitHub](https://github.com/Zachariah9420/lit-review-skill) |
| `frieren-dast-ai` | 将 MITM 代理、规则扫描、多 agent 检查与仪表板组合的授权 DAST 工具。 | [GitHub](https://github.com/knowbe4/frieren-dast-ai) |
| `oil-tone` | 面向中英写作的 agent skill，以明确规则和轻量 lint 压制无信息文案。 | [GitHub](https://github.com/oil-oil/oil-tone) |
| `deer-workflow` | 将 TypeScript 编排与可替换 agent runtime 解耦的动态工作流 runtime。 | [GitHub](https://github.com/deerwork-ai/deer-workflow) |
| `llmwiki-harness` | 面向知识组织与 LLM 任务循环的早期 harness 观察项。 | [GitHub](https://github.com/cookyman74/llmwiki-harness) |
| `crucible-agent-skill` | 以减少冗余和收缩 diff 为目标的 coding agent skill。 | [GitHub](https://github.com/ryanelian/crucible-agent-skill) |
| `Verchestra` | 用策略门、只读探针、签名证据与人工审查组织可移植 AI 软件交付的早期 harness。 | [GitHub](https://github.com/accd/verchestra) |
| `capybara` | 本地终端 trace debugger，接收 OTLP/会话记录来定位 agent 工具失败、漂移、循环和成本尖峰。 | [GitHub](https://github.com/tonquoc0407/capybara) |
| `openhub` | 终端内发现、安装并导出 AI 工具、MCP 与 agent skills 的本地目录中心。 | [GitHub](https://github.com/24KaratAu/openhub) |
| `AxisAgentic` | 可扩展的长时程 agent runtime 与评测框架，保留状态忠实 trace 和可重放产物。 | [GitHub](https://github.com/XYZ-AI-Lab/AxisAgentic) |
| `handoff-skill` | 将 AI 对话与任务状态整理为结构化交接文档的 Claude skill。 | [GitHub](https://github.com/ToolMonsters/handoff-skill) |
| `OptiMCP` | 用确定性规则校验 agent 数学与逻辑输出的 MCP。 | [GitHub](https://github.com/ProfessionalQwerty/OptiMCP) |
| `minos` | 为 coding agent 编写的硬规则集合。 | [GitHub](https://github.com/FlavioZanoni/minos) |
| `content-core` | 组合 LLM、RAG、MCP、workflow 与评测的 AI 平台内核。 | [GitHub](https://github.com/sai-chaithanya-navuluri/content-core) |
| `Baker-Street` | 用多认知视角寻找论证冲突与盲区的 Claude Code 框架。 | [GitHub](https://github.com/tywinlu1988/Baker-Street) |
| `checkup` | 检查链接、依赖、CI 与文档衰退的 Claude Code skill。 | [GitHub](https://github.com/tokyubevoxelverse/checkup) |
| `repro` | 将偶发失败收敛为最小复现与回归测试的 Claude Code skill。 | [GitHub](https://github.com/tokyubevoxelverse/repro) |
| `skeptic` | 用对抗性测试审查 PR 声明的 Claude Code skill。 | [GitHub](https://github.com/tokyubevoxelverse/skeptic) |
| `fence` | 用 Git 历史调查代码删除风险的 Claude Code skill。 | [GitHub](https://github.com/tokyubevoxelverse/fence) |
| `bisect` | 驱动隔离 `git bisect` 定位回归提交的 Claude Code skill。 | [GitHub](https://github.com/tokyubevoxelverse/bisect) |
| `autogen` | Microsoft 的多代理编排框架。 | [GitHub](https://github.com/microsoft/autogen) |
| `crewAI` | 面向多角色协作的 agent workflow 框架。 | [GitHub](https://github.com/crewAIInc/crewAI) |
| `Flowise` | 低代码 AI workflow / agent 编排平台。 | [GitHub](https://github.com/FlowiseAI/Flowise) |
| `agno` | 面向 agent 应用构建的全栈式框架。 | [GitHub](https://github.com/agno-agi/agno) |
| `CopilotKit` | 面向 Agent Native 应用的前端交互层框架。 | [GitHub](https://github.com/CopilotKit/CopilotKit) |
| `browser-use` | 把浏览器控制能力接进 agent 工作流。 | [GitHub](https://github.com/browser-use/browser-use) |
| `cua` | computer-use agent 基础设施套件，覆盖桌面驱动、沙箱、基准与虚拟化。 | [GitHub](https://github.com/trycua/cua) |
| `chrome-devtools-mcp` | Chrome MCP / CLI 与调试 skills；1.16.0 的 profile、文件权限、超时取消和数据出口分别核。 | [GitHub](https://github.com/ChromeDevTools/chrome-devtools-mcp) / [解读](./projects/chrome-devtools-mcp/README.md) |
| `skills` | 面向多代理环境的技能安装与分发工具。 | [GitHub](https://github.com/vercel-labs/skills) |
| `context7` | 为 LLM / agent 提供更稳定上下文注入的开发基础设施。 | [GitHub](https://github.com/upstash/context7) |
| `modelcontextprotocol-servers` | MCP 官方服务器集合，是当前 agent 工具生态的基础目录之一。 | [GitHub](https://github.com/modelcontextprotocol/servers) |
| `postman-mcp-server` | Postman 官方 MCP Server，把 API 工作区与集合管理能力接进 agent。 | [GitHub](https://github.com/postmanlabs/postman-mcp-server) |
| `babyagi` | 经典 autonomous agent 名字的新实验版本，偏函数式 agent 研究样本。 | [GitHub](https://github.com/yoheinakajima/babyagi) |
| `JARVIS` | HuggingGPT 路线代表项目，用 LLM 做任务规划与外部模型路由。 | [GitHub](https://github.com/microsoft/JARVIS) |
| `ponytail` | 把“少写代码、优先现成能力”的工程约束注入多种 coding agent。 | [GitHub](https://github.com/DietrichGebert/ponytail) |
| `omnigent` | 多 agent 共享会话、共享策略和共享沙箱的 meta-harness。 | [GitHub](https://github.com/omnigent-ai/omnigent) |
| `agent-native` | 把 Agent、UI、动作层和共享状态统一到同一产品架构里的 agent-native 应用框架。 | [GitHub](https://github.com/BuilderIO/agent-native) |
| `flue` | 强调 sandbox、durable execution、skills 和 subagents 的 TypeScript agent harness 框架。 | [GitHub](https://github.com/withastro/flue) |
| `mcphub` | 面向多 MCP server 的统一网关与路由层，强调管理、编排与权限控制。 | [GitHub](https://github.com/samanhappy/mcphub) |
| `Archon` | 把 AI 编码流程写成 YAML workflow 的工作流引擎，强调确定性与可重复执行。 | [GitHub](https://github.com/coleam00/Archon) |
| `background-agents` | 面向团队后台异步执行的开源 coding agent 系统，覆盖 Web、Slack、GitHub 和定时任务入口。 | [GitHub](https://github.com/ColeMurray/background-agents) |
| `agent-toolkit-for-aws` | AWS 官方维护的 agent 插件、skills 与 MCP 接入工具包。 | [GitHub](https://github.com/aws/agent-toolkit-for-aws) |
| `agents` | 面向 Claude Code、Codex、Cursor 等多种 harness 的插件市场与技能分发仓库。 | [GitHub](https://github.com/wshobson/agents) |
| `nvidia-skills` | NVIDIA 官方验证的 agent skill 目录，面向 CUDA-X、蓝图与平台工具。 | [GitHub](https://github.com/NVIDIA/skills) |
| `SkillSpector` | Agent 技能静态 / 语义扫描；完整性、抑制规则、联网与 MCP 目标范围须核，评分不是安全证明。 | [GitHub](https://github.com/NVIDIA/SkillSpector) / [解读](./projects/SkillSpector/README.md) |
| `strix` | 用 AI hacker agents 做应用漏洞发现、PoC 验证和 CI 安全门禁。 | [GitHub](https://github.com/usestrix/strix) |
| `ai-maestro` | 面向多终端、多机器、多 agent 协作的 AI agent 控制面与编排系统。 | [GitHub](https://github.com/23blocks-OS/ai-maestro) |
| `awesome-harness-engineering` | 汇总 agent harness 工程的上下文、工具、记忆、权限、验证与可观测性模式。 | [GitHub](https://github.com/ai-boost/awesome-harness-engineering) |
| `testsprite-cli` | 面向 coding agent 的测试验证 CLI，把失败证据打包成 agent 可处理的修复输入。 | [GitHub](https://github.com/TestSprite/testsprite-cli) |
| `superlog` | agentic observability 工作台，把 OpenTelemetry 数据、incident 分组和 agent 调查摘要接起来。 | [GitHub](https://github.com/superloglabs/superlog) |
| `VulnClaw` | 基于 LLM Agent、MCP 工具链和渗透 skill 的授权安全测试工作流。 | [GitHub](https://github.com/Unclecheng-li/VulnClaw) |
| `loop-engineering` | 面向 AI coding agent 的 loop 工程模式、脚手架和预算/审计 CLI。 | [GitHub](https://github.com/cobusgreyling/loop-engineering) |
| `security-audit-skill` | Cloudflare 审计技能；覆盖账本、三态与独立复核需真实 sandbox，结构校验不能证明漏洞。 | [GitHub](https://github.com/cloudflare/security-audit-skill) / [解读](./projects/security-audit-skill/README.md) |
| `self-learning-skills` | 面向 coding agent 的自学习元技能，把会话中验证过的黄金路径沉淀成可复用 skill / rule / memory。 | [GitHub](https://github.com/Kulaxyz/self-learning-skills) |
| `bumblebee` | Perplexity 开源的开发端点供应链清点工具，覆盖 MCP 配置、agent skills 和扩展暴露面。 | [GitHub](https://github.com/perplexityai/bumblebee) |
| `fable-soul` | 面向 Codex / Claude Code 的 agent 判断层规则包，把验证、根因和完成度纪律写成可加载 skill。 | [GitHub](https://github.com/akseolabs-seo/fable-soul) |
| `token-diet` | 面向 Claude Code、Codex、Cursor 等 coding agent 的 token 成本控制 skill。 | [GitHub](https://github.com/Kulaxyz/token-diet) |
| `ConferenceWatch` | 跟踪 AI/ML 会议 deadline、CFP、地点和录用率趋势的 agent skill。 | [GitHub](https://github.com/Zsun79/ConferenceWatch) |
| `agent-runtime` | Provider-neutral 的 agent runtime core，把 loop、工具调度、预算和消息类型抽成可复用内核。 | [GitHub](https://github.com/easylink-ai-open/agent-runtime) |
| `T3MP3ST` | 面向授权红队测试的多代理 offensive-security meta-harness，强调 scope、工具链和可复算声明。 | [GitHub](https://github.com/elder-plinius/T3MP3ST) |
| `lemma-platform` | 人类与 AI agents 共用的结构化 workspace，用 pod 承载表格、workflow、权限和审批。 | [GitHub](https://github.com/lemma-work/lemma-platform) |
| `tupper` | 本地 agent code-execution sandbox，提供 E2B-style TypeScript SDK、MCP server 和多后端隔离路线。 | [GitHub](https://github.com/lightbearco/tupper) |
| `system_prompts_leaks` | 收集 Claude、ChatGPT / Codex、Gemini、Copilot、Cursor 等产品系统提示词，用于研究 agent 工具边界与安全策略。 | [GitHub](https://github.com/asgeirtj/system_prompts_leaks) |
| `gastown` | 多 agent workspace manager，用 git-backed hooks、任务 ledger、handoff 和合并队列协调多个 coding agents。 | [GitHub](https://github.com/gastownhall/gastown) |
| `system-prompts-and-models-of-ai-tools` | 覆盖多款 AI 工具系统提示词、内部工具说明和模型线索的社区资料库，用于研究 agent 边界。 | [GitHub](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools) |
| `awesome-claude-code` | Claude Code 生态资源索引，收集 skills、subagents、status lines、插件、MCP 和工作流资料。 | [GitHub](https://github.com/hesreallyhim/awesome-claude-code) |
| `OpenOPC` | AI-native company 工作台，把角色招聘、任务分派、交接、组织记忆和 Office UI 串成多 agent 公司流程。 | [GitHub](https://github.com/HKUDS/OpenOPC) |
| `claude-code-merge-queue` | 本地 Claude Code 并行 worktree 合并队列，串行化 rebase、push、build 与 test。 | [GitHub](https://github.com/funador/claude-code-merge-queue) |
| `open-connector` | 面向 AI agents 的开源连接器网关，用 SDK、CLI、MCP、HTTP 和 OpenAPI 统一 SaaS action 与凭据边界。 | [GitHub](https://github.com/oomol-lab/open-connector) |
| `sim-use` | 让 AI agent 观察并操作 iOS Simulator 与 Android emulator/device 的移动端验证 CLI。 | [GitHub](https://github.com/lycorp-jp/sim-use) |
| `mcpsnoop` | MCP 透明代理调试器，捕获真实客户端与 server 之间的 JSON-RPC 工具调用流。 | [GitHub](https://github.com/kerlenton/mcpsnoop) |
| `awesome-mcp-servers` | MCP server 目录入口，收集本地、云端、数据库、浏览器、API 等工具接入能力。 | [GitHub](https://github.com/punkpeye/awesome-mcp-servers) |
| `reverse-flow-skill` | 面向 Codex / AI Agent 的本地 CTF 逆向工程流程 skill，覆盖样本分诊、静态分析、深度逆向和报告输出。 | [GitHub](https://github.com/lingbol088-spec/reverse-flow-skill) |
| `loopkit` | 可落盘的 `.claude/` harness 与 49 个小 skill，用 Plan-Act-Verify、hooks 和 verifier subagent 约束 coding agent。 | [GitHub](https://github.com/Archive228/loopkit) |
| `homerail` | 语音优先的本地 agent DAG runtime，用 CLI、Docker worker、scorecard 和 replay 管理可审计工作流。 | [GitHub](https://github.com/xiaotianfotos/homerail) |
| `OpenTag` | Slack-first 团队 agent gateway，把 Codex、Claude Code、OpenCode 等 runtime 接进线程、审批、记忆和审计流。 | [GitHub](https://github.com/linxidnju/OpenTag) |
| `eve` | Vercel 的 filesystem-first agent framework，用文件约定组织 instructions、tools、skills、channels 和 schedules。 | [GitHub](https://github.com/vercel/eve) |
| `loopy` | AI-agent loop library 与可安装 skill，把重复工作写成带反馈、度量和停止条件的流程。 | [GitHub](https://github.com/Forward-Future/loopy) |
| `fable-method` | 把 think / act / prove 写成可安装 skills 与 judge eval 的 agent 工作流方法论。 | [GitHub](https://github.com/Sahir619/fable-method) |
| `Cognitive-Core-Skills` | 面向 LLM / SLM / agents / world models 的认知能力 taxonomy、schema 和 159 张 skill cards。 | [GitHub](https://github.com/eli-labz/Cognitive-Core-Skills) |
| `contextvc` | Git-native agent 上下文控制面，用 `.context/` 渲染 AGENTS、CLAUDE、Cursor、Copilot、Gemini 等规则文件。 | [GitHub](https://github.com/HaochengLu/contextvc) |
| `lobehub` | 多 agent control plane，把 agent 创建、调度、协作、汇报和 7x24 运行组织到同一工作台。 | [GitHub](https://github.com/lobehub/lobehub) |
| `daytona` | 面向 AI-generated code 的安全弹性 sandbox / runtime 基础设施，公开仓库已声明停止维护。 | [GitHub](https://github.com/daytonaio/daytona) |
| `CowAgent` | 多渠道个人 AI agent harness，整合任务规划、记忆、知识库、skills、MCP 和多模型接入。 | [GitHub](https://github.com/zhayujie/CowAgent) |
| `learn-harness-engineering` | Harness engineering 项目式课程，覆盖环境、状态、验证、控制机制与 loop engineering。 | [GitHub](https://github.com/walkinglabs/learn-harness-engineering) |
| `langflow` | 可视化 agent/workflow builder，可把流程部署为 API 或 MCP server。 | [GitHub](https://github.com/langflow-ai/langflow) |
| `semantic-kernel` | Microsoft 的模型无关 agent SDK，正向 Microsoft Agent Framework 迁移。 | [GitHub](https://github.com/microsoft/semantic-kernel) |
| `awesome-llm-apps` | 可运行的 AI agents、agent skills 与 RAG 应用模板集合。 | [GitHub](https://github.com/Shubhamsaboo/awesome-llm-apps) |
| `composio` | 面向 AI agents 的工具接入、认证、per-user session 与 sandbox 网关。 | [GitHub](https://github.com/ComposioHQ/composio) |
| `fastmcp` | 用 Python 快速构建 MCP servers 和 clients 的框架。 | [GitHub](https://github.com/PrefectHQ/fastmcp) |
| `mastra` | 面向 TypeScript 的 agent 应用框架，覆盖 workflows、memory、MCP、evals 与 observability。 | [GitHub](https://github.com/mastra-ai/mastra) |
| `awesome-copilot` | GitHub Copilot 的 agents、instructions、skills、hooks、plugins 与 workflows 资源目录。 | [GitHub](https://github.com/github/awesome-copilot) |
| `fable5-mode` | Claude Code skill 与 guard hooks，用 plan gate、验收命令和自检约束 coding agent 工作纪律。 | [GitHub](https://github.com/cozytab/fable5-mode) |
| `bridgebench` | 面向 vibe coding 模型的可复核 arena benchmark，用盲评、journal 和 Elo 记录工程任务表现。 | [GitHub](https://github.com/bridge-mind/bridgebench) |
| `Flawless` | AI-native SRE control plane，把告警、证据、审批、修复预演和恢复验证接成 AgenticOps 闭环。 | [GitHub](https://github.com/William-Lu-stack/Flawless) |
| `mindwalk` | 本地回放 Claude Code / Codex session log，用代码地图复盘 agent 搜索、阅读和编辑轨迹。 | [GitHub](https://github.com/cosmtrek/mindwalk) |
| `clawk` | 给 coding agent 分配 disposable Linux VM，用虚拟机边界、网络 allow-list 和可销毁环境隔离执行。 | [GitHub](https://github.com/clawkwork/clawk) |
| `pilotfish` | Claude Code 多模型编排配置层，让强模型规划、便宜模型执行，并用 fresh-context verifier 控制质量。 | [GitHub](https://github.com/Nanako0129/pilotfish) |
| `coder_eval` | 用 YAML 任务、sandbox、连续评分和 CI 验证 coding agents 与 agent skills 的评测框架。 | [GitHub](https://github.com/UiPath/coder_eval) |
| `waku-agent` | 可读的本地个人 agent harness，覆盖 loop、memory、eval 和 dashboard。 | [GitHub](https://github.com/ShenSeanChen/waku-agent) |
| `managed-agents` | 本地优先的 agent runtime/control plane，覆盖 session、审批、sandbox、凭据、审计和 MCP。 | [GitHub](https://github.com/sandbaseai/managed-agents) |
| `harness-engineering` | Ryan Lopopolo 的 agent harness 工程资料库，把上下文、工具、权限和验证组织成可复用环境。 | [GitHub](https://github.com/lopopolo/harness-engineering) |
| `agentsmith` | 模型无关的 agent operating harness，用 core + profile 组合 Codex、Claude Code、Gemini 等规则文件。 | [GitHub](https://github.com/PromptPartner/agentsmith) |
| `fastctx` | Rust MCP runtime，把仓库读取、搜索、替换和命令执行封装成结构化 agent 工具。 | [GitHub](https://github.com/yc-duan/fastctx) |
| `machine-genome` | 面向模型、agent、harness、数据集和产物的开放身份与 provenance 协议。 | [GitHub](https://github.com/paxlabs-inc/machine-genome) |
| `software-periodic-table` | 把常见业务软件拆成 115 个可复用元素，供 LLM coding agent 检索与组合。 | [GitHub](https://github.com/NullLabTests/software-periodic-table) |
| `open-kritt` | 开源 agentic security scanner，用多 agent workflow 查找、验证并构建漏洞 PoC。 | [GitHub](https://github.com/Kritt-ai/open-kritt) |
| `fabrica` | 基于 Kubernetes、Kata Containers 和 Cloud Hypervisor 的 agent microVM sandbox 平台。 | [GitHub](https://github.com/mitkox/fabrica) |
| `graphkit` | Claude Code graph engineering skill，用 executor、supervisor、ledger 拆解长时程 coding 任务。 | [GitHub](https://github.com/levi-qiao/graphkit) |
| `improve` | 强模型调查并写自包含计划，执行者另行实施；提示词只读、worktree、漂移与总费用须分别验证。 | [GitHub](https://github.com/shadcn/improve) / [解读](./projects/improve/README.md) |

### 记忆层与个人 AI 基础设施

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| `edgeever` | 自托管笔记与 MCP 工作区；AI 数据出口、同步恢复和默认自动升级须分别核。 | [GitHub](https://github.com/tianma-if/edgeever) / [解读](./projects/edgeever/README.md) |
| `locally-uncensored` | 本地创作与可选 Cloud；普通确认、准确命令批准、默认关闭的 OS 沙箱和正式 / 主线范围分别核。 | [GitHub](https://github.com/PurpleDoubleD/locally-uncensored) / [解读](./projects/locally-uncensored/README.md) |
| `avenoxbeyin` | Markdown 来源、词法索引与跨客户端任务 / receipt；Desktop 自动 hook、可选 global bridge 与本机 Web 信任面须分别验证。 | [GitHub](https://github.com/avenoxai/avenoxbeyin) / [解读](./projects/avenoxbeyin/README.md) |
| `dsh-memory-evolve` | DSH 分轨记忆、技能与会话评审插件；写入确认差异、公开 Git 远端与宿主版本须核。 | [GitHub](https://github.com/csyangwen/dsh-memory-evolve) / [解读](./projects/dsh-memory-evolve/README.md) |
| `QwenPaw` | 多渠道 Agent 工作站与 ReMe 记忆；运行期遥测、插件权限和内置素材许可须核。 | [GitHub](https://github.com/agentscope-ai/QwenPaw) / [解读](./projects/QwenPaw/README.md) |
| `obsidian-second-brain` | 多宿主技能维护 Markdown 知识库；云模型出口、并发写入、索引新鲜度和恢复须核。 | [GitHub](https://github.com/eugeniughelbur/obsidian-second-brain) / [解读](./projects/obsidian-second-brain/README.md) |
| `ds-harness-remote` | 多设备延续 Harness / Codex 工作区；默认远程终端与 E2EE 文档差异须核。 | [GitHub](https://github.com/liguobao/ds-harness-remote) / [解读](./projects/ds-harness-remote/README.md) |
| `dsh-context` | DeepSeek Harness 上下文洞察插件；展示构成、历史和费用估算，并可注入系统提示前后缀。 | [GitHub](https://github.com/bowenliang123/dsh-context) / [解读](./projects/dsh-context/README.md) |
| `Codync` | 将本机 coding agents 变成手机 / 桌面可聊天 bot；配对设备按拥有者信任，relay 加密不等于推理离线。 | [GitHub](https://github.com/leepokai/Codync) / [解读](./projects/Codync/README.md) |
| `rakazo` | 持久队友与独立 computer provider；Team 子目录 / Chrome profile 不构成同容器进程隔离。 | [GitHub](https://github.com/elie222/rakazo) / [解读](./projects/rakazo/README.md) |
| `PilotDeck` | 可编辑记忆、路由和后台任务；Workspace 组织与 OS 边界不同，需核 UI auth、端口和 shell 权限。 | [GitHub](https://github.com/OpenBMB/PilotDeck) / [解读](./projects/PilotDeck/README.md) |
| `picoclaw` | Go 多架构轻量个人 AI 助手；远程 exec 的 main 默认 true 与文档 false 冲突，子进程不受递归检查。 | [GitHub](https://github.com/sipeed/picoclaw) |
| `beads` | 用 Dolt 与依赖图持久化 Agent 任务；schema、明文数据、依赖遥测和各后端差异须验证。 | [解读](./projects/beads/README.md) · [GitHub](https://github.com/gastownhall/beads) |
| `obsidian-mind` | 以 Obsidian、Git、hooks、QMD 与 MCP 为 Claude Code / Codex / Gemini 保存跨 session 工作记忆；PII、transcript、索引过期和 unsandboxed mod 须治理。 | [GitHub](https://github.com/breferrari/obsidian-mind) |
| `gbrain` | 用来源、纠正、撤回、visibility 与 facts / takes 分层提供跨 Agent 记忆；默认共享、provider 外发和后台改写须做隔离测试。 | [GitHub](https://github.com/garrytan/gbrain) |
| `OptMem` | 用固定宽度 append-only log 与二叉摘要缓存提供本地 Agent 记忆；无许可证、浮动安装、隐私和持久注入须先处理。 | [GitHub](https://github.com/VictorTaelin/OptMem) |
| `agentmemoryrepo` | Cognition 发起的 Git-backed Agent Memory Repo 开放规范；Git 历史不等于加密、事实验证或语义冲突消解。 | [GitHub](https://github.com/AgentMemoryRepo/agentmemoryrepo) |
| `hindsight` | 已迁至 Hindsight AI 的 Agent 记忆服务；v1.3.1 默认无鉴权、多租户和未来写入脱敏须分别核。 | [GitHub](https://github.com/hindsightai/hindsight) / [解读](./projects/hindsight/README.md) |
| `agent-beacon` | 跨 harness 采集 Agent session、统一为 OTel / JSONL 并抽取可审阅记忆；完整内容 retention、Managed 转发和 redaction 须严格治理。 | [GitHub](https://github.com/Asymptote-Labs/agent-beacon) |
| `Memoh` | 为每个 Agent 提供持久 workspace container、长期记忆、浏览器、桌面、MCP 与渠道；容器、egress 和凭据隔离须独立验证。 | [GitHub](https://github.com/felinics/Memoh) |
| `Octop` | 自托管多人、多 Agent 助手控制面，整合 IM、RAG、memory、browser、remote desktop 与 ACP；self-hosted 不等于外部 provider 零外发。 | [GitHub](https://github.com/TencentCloud/Octop) |
| `OpenContext` | 跨 Codex、Claude Code、OpenCode 等宿主的个人 context store、MCP、skills 与 GUI；全局记忆会放大越界、过期和敏感信息风险。 | [GitHub](https://github.com/0xranx/OpenContext) |
| `funes` | 跨 Claude Code、Codex、pi、Hermes 索引会话并可发布为 Hugging Face dataset 的记忆层；hook、原始 transcript、secret gate 与 Hub 可见性须审计。 | [GitHub](https://github.com/huggingface/funes) |
| `OB1` | 以数据库、向量检索、MCP / gateway、导入 recipe 与治理 schema 让多种 AI 共享个人记忆；当前为 FSL-1.1-MIT，RLS、来源和删除须审计。 | [GitHub](https://github.com/NateBJones-Projects/OB1) |
| `claude-obsidian` | 将来源、主张、链接笔记与 Obsidian vault 组织成 local-first 知识系统；模型、检索和批量写入仍须审计。 | [GitHub](https://github.com/AgriciDaniel/claude-obsidian) |
| `Evaan_Personal_Intelligence_Engine` | 用小型本地模型、prompt、规则式语气与 JSON 状态实现陪伴式聊天示例；明文记忆、心理陪伴边界与许可证须先审计。 | [GitHub](https://github.com/Tahirpathan-AiLab/Evaan_Personal_Intelligence_Engine) |
| `sessiontrove` | 私有归档 Claude Code、Codex 等 agent 的原始会话；其中可能含密钥、路径与第三方材料，训练或同步前必须脱敏治理。 | [GitHub](https://github.com/maedmatt/sessiontrove) |
| `ai-memory` | 用 Markdown/Git wiki、MCP 与生命周期 hook 让 coding agent 跨会话、跨宿主交接上下文；敏感采集、权限隔离和过期 handoff 须独立治理。 | [GitHub](https://github.com/akitaonrails/ai-memory) |
| `zeromem` | Rust 的 agent 记忆实现，从原始对话 turn 重建图、时间和混合检索；检索效果与隐私仍须独立验证。 | [GitHub](https://github.com/ptaranat/zeromem) |
| `reflection-engine` | 要求 AI 基于既有个人上下文生成带证据、置信度与行动建议的反思 prompt；输出敏感。 | [GitHub](https://github.com/kropdx/reflection-engine) |
| `agent-inbox` | 将手机或浏览器发现的链接投递到 REST 队列，交给任意 agent/MCP client 后续处理。 | [GitHub](https://github.com/OGZamasu/agent-inbox) |
| `Project Continuity Memory` | 用仓库内稳定记忆与当前交接双文件，让 agent 从已验证项目状态恢复工作。 | [GitHub](https://github.com/YSjandj-design/project-continuity-memory) |
| `anchor-memory` | SQLite-first 的本地 agent 记忆链，覆盖混合召回、belief 与夜间维护。 | [GitHub](https://github.com/anhe2021212-spec/anchor-memory) |
| `zhixin-companion` | 用事实、感受、解释三层框架辅助个人记录与反思的本地提示词/agent 配置。 | [GitHub](https://github.com/LotusDecoder/zhixin-companion) |
| `dreamvault` | 将 companion 的未锚定生成隔离在主记忆检索路径之外的治理规范与参考实现。 | [GitHub](https://github.com/SilviaYue/dreamvault) |
| `TokenScope` | 解析 Claude Code 本地 transcript 的 token profiler，定位可量化的上下文浪费。 | [GitHub](https://github.com/AviVAvi/TokenScope) |
| `RAG-OS` | 用 Git/Markdown 知识库构建的自托管个人 agent/RAG 工作台。 | [GitHub](https://github.com/csnyder256/RAG-OS) |
| `not-goldfish` | SQLite/FTS5 驱动的跨 agent 本地记忆与上下文卫生层。 | [GitHub](https://github.com/vmelooo/not-goldfish) |
| `XPC.md` | 用 Markdown 维护跨会话、跨模型项目记忆的 prompt 框架。 | [GitHub](https://github.com/tk-wxy/XPC.md) |
| `mem0` | 热度很高的长期记忆基础设施项目。 | [GitHub](https://github.com/mem0ai/mem0) |
| `memsearch` | 面向 coding agent 的可检索持久记忆层。 | [GitHub](https://github.com/zilliztech/memsearch) |
| `agentmemory` | 强调 agent 可复用记忆的轻量项目。 | [GitHub](https://github.com/rohitg00/agentmemory) |
| `claude-mem` | 跨会话捕获、压缩与分层检索；区分 observer、云同步、默认遥测、本地日志和截图开关。 | [GitHub](https://github.com/thedotmack/claude-mem) / [解读](./projects/claude-mem/README.md) |
| `Personal_AI_Infrastructure` | Daniel Miessler 的个人 AI 基础设施方案。 | [GitHub](https://github.com/danielmiessler/Personal_AI_Infrastructure) |
| `supermemory` | 试图把“记忆”做成可复用产品层能力。 | [GitHub](https://github.com/supermemoryai/supermemory) |
| `open-notebook` | 把笔记与 AI 工作流结合的本地化知识项目。 | [GitHub](https://github.com/lfnovo/open-notebook) |
| `openless` | 强调输入整理、提示加工和结构化输出的效率工具。 | [GitHub](https://github.com/Open-Less/openless) |
| `agentsview` | 本地优先的 coding agent 会话搜索、成本统计与使用分析面板。 | [GitHub](https://github.com/kenn-io/agentsview) |
| `codebase-memory-mcp` | 面向 agent 的代码知识图谱与持久记忆层，把仓库结构索引成可查询 MCP 能力。 | [GitHub](https://github.com/DeusData/codebase-memory-mcp) |
| `cognee` | 面向 agent 的开源长期记忆平台，把文档、工具调用和上下文沉淀为可查询知识图谱。 | [GitHub](https://github.com/topoteretes/cognee) |
| `ax` | 面向 Claude Code、Codex 等工具的本地 agent 复盘、记忆、成本与 observability 图谱层。 | [GitHub](https://github.com/Necmttn/ax) |
| `open-knowledge` | AI-native Markdown 编辑器与 LLM Wiki，把本地知识库、MCP、skills 和 git 同步接入 agent 工作流。 | [GitHub](https://github.com/inkeep/open-knowledge) |
| `nanobot` | 轻量个人 AI agent kernel，整合 WebUI、聊天渠道、MCP、记忆、自动化和模型路由。 | [GitHub](https://github.com/HKUDS/nanobot) |
| `engram` | 面向 Claude Code / Codex 的本地学习记忆引擎，用 free recall、盲评和 FSRS 复习调度沉淀知识。 | [GitHub](https://github.com/nagisanzenin/engram) |
| `agent-chief` | 本地优先的 agent 注意力路由层，过滤空报告、批处理事件、委派任务并验证完成结果。 | [GitHub](https://github.com/SmileLikeYe/agent-chief) |
| `openwiki` | LangChain 的代码库 / 个人知识库 wiki CLI，把 agent 需要长期读取的上下文落盘并可由 CI 更新。 | [GitHub](https://github.com/langchain-ai/openwiki) |
| `brain0` | AI 写代码的本地黑盒审计层，把 commit、prompt、读取上下文、风险评分和 provenance 连接成决策图。 | [GitHub](https://github.com/Brain0-ai/brain0) |
| `exxperts` | 本地优先的 AI rooms 与审批式长期记忆工作台，把 room、memory、KB 和 artifacts 保存在本机。 | [GitHub](https://github.com/EXXETA/exxperts) |
| `ditto` | 从 Claude Code、Codex、Copilot CLI 本地日志中挖掘个人工作画像，生成 agent 可读 profile。 | [GitHub](https://github.com/ohad6k/ditto) |
| `oh-my-ai-company` | 持续更新的 AI 公司对象图谱和研究库，把公司、产品、投资人、流量信号和证据来源结构化。 | [GitHub](https://github.com/yan5xu/oh-my-ai-company) |
| `deja-vu` | 本地索引 Claude Code、Codex、opencode 等会话日志，并通过搜索、MCP recall 和自动上下文注入复用历史经验。 | [GitHub](https://github.com/vshulcz/deja-vu) |
| `personal-model` | 本地优先的 Personal Model / HUMAN.md，通过 MCP 给 agent 提供带证据的用户工作方式与偏好上下文。 | [GitHub](https://github.com/Intuition-Lab/personal-model) |
| `memmy-agent` | 跨 Codex、Claude Code、Cursor 等 agent 的个人长期记忆中心和本地 runtime。 | [GitHub](https://github.com/MemTensor/memmy-agent) |
| `mentor` | 读取 Claude Code 与 Codex 本地历史的 session-insights skill，生成个人 agent 使用复盘报告。 | [GitHub](https://github.com/smixs/mentor) |

### RAG、检索与知识处理

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| `reverse-api-engineer` | 从授权网页请求生成客户端；正式 / 主线、真实登录态、隔离生成、执行权限与费用须分别核。 | [GitHub](https://github.com/kalil0321/reverse-api-engineer) / [解读](./projects/reverse-api-engineer/README.md) |
| `knolo-core` | 可携带知识镜像与检索收据；npm / 多语言版本、事实边界、MCP身份与审计保留分别核。 | [GitHub](https://github.com/HiveForensics-AI/knolo-core) / [解读](./projects/knolo-core/README.md) |
| `graphrag` | 图索引与跨文档问答；维护模式、Python 要求、迁移、模型费用和 GraphRAG Zero 制品边界分别核。 | [GitHub](https://github.com/microsoft/graphrag) / [解读](./projects/graphrag/README.md) |
| `repomix` | 将代码整理为可检查的模型上下文；压缩损失、扫描覆盖、可执行配置和 MCP 目录限制分别核。 | [GitHub](https://github.com/yamadashy/repomix) / [解读](./projects/repomix/README.md) |
| `pgvector` | PostgreSQL 向量扩展与 HNSW / IVFFlat；稳定 tag、过滤召回、排序和数据库权限须分别核。 | [GitHub](https://github.com/pgvector/pgvector) / [解读](./projects/pgvector/README.md) |
| `txtai` | 向量 / SQL / 图检索、RAG 与模型工作流；默认 HTTP、safeopen 范围和 MCP 工具须核。 | [GitHub](https://github.com/neuml/txtai) / [解读](./projects/txtai/README.md) |
| `Agentero` | PDF、结构化正文、笔记和 Agent 科研工作台；Catalog 备份、provider 出口及本地活动 / 遥测分开。 | [GitHub](https://github.com/poco-ai/Agentero) / [解读](./projects/Agentero/README.md) |
| `AutoRAG` | 原位检索与整理个人文件的 Librarian 引擎；legacy Python、入口默认权限、模型数据出口与 FSL 桌面分开。 | [GitHub](https://github.com/Marker-Inc-Korea/AutoRAG) / [解读](./projects/AutoRAG/README.md) |
| `pipeshub-ai` | 企业知识上下文与引用检索；v1 身份迁移、权限撤回、provider 出口及 telemetry 分层须核。 | [GitHub](https://github.com/pipeshub-ai/pipeshub-ai) / [解读](./projects/pipeshub-ai/README.md) |
| `Horizon` | 用 Profile 配置多源采集、筛选和双语日报；历史摘要不是独立证据，模型与投递出口须核。 | [GitHub](https://github.com/Thysrael/Horizon) / [解读](./projects/Horizon/README.md) |
| `scrapling` | HTTP、浏览器与 spider 采集层；0.5 破坏性迁移、登录会话、写工具与 HTTP MCP 认证须分别核。 | [GitHub](https://github.com/D4Vinci/Scrapling) / [解读](./projects/scrapling/README.md) |
| `RAG_Techniques` | RAG notebooks 与脚本教材；优先诊断解析 / 分块，注意自定义非商用许可及赞助样例边界。 | [GitHub](https://github.com/NirDiamant/RAG_Techniques) / [解读](./projects/RAG_Techniques/README.md) |
| `seekdb` | Agent 状态、混合检索与数据分叉；runtime / 主线版本、作者性能结果及库外副作用须核。 | [GitHub](https://github.com/oceanbase/seekdb) / [解读](./projects/seekdb/README.md) |
| `auto-ontology` | 给 NL-to-SQL 补业务语义与来源；用户级 MCP OAuth、后端信任头与无认证 ingestion 的私网边界须核。 | [GitHub](https://github.com/NVIDIA/auto-ontology) / [解读](./projects/auto-ontology/README.md) |
| `onyx` | 连接企业资料的 RAG 与 Agent 平台；Standard 才能索引，CE 与 EE 权限同步能力须区分。 | [GitHub](https://github.com/onyx-dot-app/onyx) / [解读](./projects/onyx/README.md) |
| `graphify` | 将代码与资料转为可查询图谱；旧 owner 已迁移，需区分本地 AST、语义模型与 Cloud 数据流。 | [GitHub](https://github.com/Graphify-Labs/graphify) / [解读](./projects/graphify/README.md) |
| `Scrapegraph-ai` | 用图式流水线与 LLM 从网页 / 文档提取结构化数据；默认内容遥测、数据出口和结果准确性须核。 | [GitHub](https://github.com/ScrapeGraphAI/Scrapegraph-ai) / [解读](./projects/Scrapegraph-ai/README.md) |
| `Unlimited-OCR` | 百度的长文档 OCR / parsing 模型，以 R-SWA 约束长序列 KV cache；remote code、自带开发 wheel、作者 benchmark 与无认证 serving 须审计。 | [GitHub](https://github.com/baidu/Unlimited-OCR) |
| `edgequake` | Rust + PostgreSQL / pgvector / AGE 的 GraphRAG 平台；quickstart open mode、模型抽取事实、citation 与版本漂移须复核。 | [GitHub](https://github.com/raphaelmansuy/edgequake) |
| `repowise` | 将代码图、Git、测试、文档与决策编成本地 MCP 索引；动态语义、作者 benchmark、衍生索引与 opt-out telemetry 须独立验证。 | [GitHub](https://github.com/repowise-dev/repowise) |
| `flowsint` | 将 OSINT enrichers、任务队列和多类实体组织为本地调查图；个人数据、误关联、外部查询与公网部署边界须治理。 | [GitHub](https://github.com/reconurge/flowsint) |
| `open-ontologies` | 用语义 plan、blast radius 与独立 checker certificate 审计本体变化；证明范围、用户规则与无证书 reasoner opinion 必须分层。 | [GitHub](https://github.com/fabio-rovai/open-ontologies) |
| `xerj` | 本地 Elasticsearch-compatible 自动索引、搜索 / RAG / memory 引擎；私有语料吸入、RC 兼容、作者 benchmark 与 rerank 外发须复测。 | [GitHub](https://github.com/xerj-org/xerj) |
| `FalkorDB` | 用 Rust、GraphBLAS、稀疏矩阵与 OpenCypher 构建 property graph / GraphRAG 数据库；SSPL、公开端口、图谱权限和作者 benchmark 须治理。 | [GitHub](https://github.com/FalkorDB/FalkorDB) |
| `leviathan` | 用本地 SQLite FTS5、BM25 与只读 MCP 把大规模记录压成短引用卡；合成 benchmark、召回与索引隐私须复验。 | [GitHub](https://github.com/elstongun/leviathan) |
| `chandra` | 将 PDF / 图像转成带布局的 HTML、Markdown 或 JSON 的多语言 OCR；代码与权重许可分离，识别和注入风险须回到原页验收。 | [GitHub](https://github.com/datalab-to/chandra) |
| `opendataloader-pdf` | 本地 PDF → Markdown / JSON / HTML / Tagged PDF，并可启 hybrid AI；作者 benchmark、prompt-injection filtering 和 PDF/UA 相关主张须复验。 | [GitHub](https://github.com/opendataloader-project/opendataloader-pdf) |
| `OpenKB` | 把多格式资料编译成 Markdown wiki、概念 / 实体页、query / chat 与 Skill；LLM 正确性、重编译覆盖、默认无认证 Web 与 provider 数据流须治理。 | [GitHub](https://github.com/VectifyAI/OpenKB) |
| `llm-wiki-compiler` | 把原始材料编译为 citation-aware typed wiki，并提供 hybrid retrieval、lifecycle gate、MCP / SDK / OKF；持久化错误与版本兼容须审阅。 | [GitHub](https://github.com/atomicstrata/llm-wiki-compiler) |
| `helix-db` | 面向知识图谱、RAG 与 Agent memory 的 graph-vector database；一键 chef、Cloud 数据边界和多组件版本须固定审计。 | [GitHub](https://github.com/HelixDB/helix-db) |
| `hydradb` | 以对象存储为持久层、分离 data node / indexer 的分布式图数据库；一致性、故障恢复、Bolt 差分和 AGPL 义务须复现。 | [GitHub](https://github.com/hydra-db/hydradb) |
| `bkn-foundry` | 用 ontology、Context Loader、policy、execution 与 trace 构建企业 Agent 知识 / 执行后端；作者 benchmark 与多许可证须独立核验。 | [GitHub](https://github.com/openbkn-ai/bkn-foundry) |
| `Crucix` | 聚合 27 类开放情报源、delta、告警与可选 LLM 的个人情报 dashboard；本地托管不等于外部 feed / 模型零外发。 | [GitHub](https://github.com/calesthio/Crucix) |
| `hister` | 自托管浏览历史 / 本地文件全文搜索与 MCP，支持可选 semantic endpoint；集中浏览史、远端 embedding 与过期内容须治理。 | [GitHub](https://github.com/asciimoo/hister) |
| `docling` | 将 PDF、Office、图片、音视频、邮件和专业 XML 解析为统一文档结构；关键表格、公式、阅读顺序和模型许可须回到原证据核验。 | [GitHub](https://github.com/docling-project/docling) |
| `gitdiagram` | 读取仓库树、README 与有限源码生成可点击架构图；抽样、模型外发和持久 artifact 使私有仓库使用需谨慎。 | [GitHub](https://github.com/ahmedkhaleel2004/gitdiagram) |
| `code-review-graph` | 用 Tree-sitter、SQLite 图、MCP 与 CI 为 Coding Agent 提供 blast radius 和最小上下文；上游 benchmark 基线与 recall 循环性须保留。 | [GitHub](https://github.com/tirth8205/code-review-graph) |
| `quant-mind` | 将论文 / 新闻加工为带类型、时间和引用的量化金融知识，并以 repo-as-harness 约束 Agent；知识质量 benchmark 仍在设计。 | [GitHub](https://github.com/LLMQuant/quant-mind) |
| `Vane` | 自托管 SearXNG + 本地/云模型的检索增强问答与文件研究引擎；云端数据流、引用精度和缺省认证须治理。 | [GitHub](https://github.com/ItzCrazyKns/Vane) |
| `hyperresearch` | 16 步 Claude Code 深度研究 harness 与 Markdown/SQLite 持久 vault；内部 leaderboard 投影、多来源质量和浏览器数据边界须核验。 | [GitHub](https://github.com/jordan-gibbs/hyperresearch) |
| `llm_wiki` | 把 raw sources 增量编译为带链接和来源字段的持久 Markdown wiki；生成错误、cloud 数据流与 GPL-3.0 义务须独立治理。 | [GitHub](https://github.com/nashsu/llm_wiki) |
| `fff` | 以 Rust 常驻文件树、内容索引、frecency 和 Git 状态优化 agent 的重复检索；速度收益依赖 warm workload，并以额外内存换取。 | [GitHub](https://github.com/dmtrKovalenko/fff) |
| `feynman` | 将 paper access、文献综述、citation graph、代码审计与复现计划合入本地 research agent；source-grounded、下载或运行不等于科学结论已复现。 | [GitHub](https://github.com/advaitpaliwal/feynman) |
| `WeKnora` | 腾讯的 RAG、Agent、Wiki、长期记忆、skill sandbox 与多租户知识平台；connector、RBAC、数据出口和复合许可证清单须逐层核验。 | [GitHub](https://github.com/Tencent/WeKnora) |
| `wigolo` | 为 agents 本地组合 search、fetch、crawl、cache 与证据定位；公共 Web、prompt injection、缓存和 AGPL 服务边界须审查。 | [GitHub](https://github.com/KnockOutEZ/wigolo) |
| `pdf-inspector` | Rust PDF 分类、位置感知抽取和选择性 OCR 路由层，覆盖 CLI、Python、Node 与 Wasm；关键数字、表格和阅读顺序仍须版面对照。 | [GitHub](https://github.com/firecrawl/pdf-inspector) |
| `datahub` | 面向数据发现、治理、血缘和可观测性的 AI data catalog，以 metadata graph 为 agent/RAG 提供上下文；连接器、权限、数据新鲜度和生产部署须独立核验。 | [GitHub](https://github.com/datahub-project/datahub) |
| `research-radar` | workspace-first 的自托管研究订阅、去重、透明排序与本地检索工具；当前为 v0.1 alpha，真实订阅/反馈数据须独立保护。 | [GitHub](https://github.com/researchradar/research-radar) |
| `semantica` | 将数据、知识图谱、向量检索与 agent 决策 provenance 组织为可查询的 Context Graph；关键事实与审批仍要回到原始证据。 | [GitHub](https://github.com/semantica-agi/semantica) |
| `rag-ci` | 以配对 bootstrap、置信区间和最小效应门控 RAG 回归的 CLI/CI 工具；结论仍受 golden set 质量限制。 | [GitHub](https://github.com/Nokimalos/rag-ci) |
| `research-evidence-agent` | 本地生成证据 manifest 并审计 claim—evidence 类型对应关系的科研发布预检工具。 | [GitHub](https://github.com/zxxasdfrty/research-evidence-agent) |
| `SparkFetch` | 自托管网页抓取与清洗 API，输出适合 LLM/RAG 的 Markdown 和结构化数据；需单独约束授权与注入风险。 | [GitHub](https://github.com/Sparkfetch/sparkfetch) |
| `IngestReasonCreate` | 本地文档工作流 playbook：抽取为带页码 Markdown、推理、真实引擎构建、回读核验，避免 agent 编造文档事实。 | [GitHub](https://github.com/shinmingh/IngestReasonCreate) |
| `Docvion` | 为 Docling、Tesseract、PaddleOCR 等解析器提供统一文档 schema 与结构感知 chunking 的 Python 适配层。 | [GitHub](https://github.com/prolixis/docvion) |
| `ragflow` | 开源 RAG 平台，长期位于高热榜。 | [GitHub](https://github.com/infiniflow/ragflow) |
| `anything-llm` | 一体化知识库问答与本地 LLM 工作台。 | [GitHub](https://github.com/Mintplex-Labs/anything-llm) |
| `dify` | AI 应用平台，也常被用来快速搭建知识库应用。 | [GitHub](https://github.com/langgenius/dify) |
| `cocoindex` | 索引构建与持续更新导向的知识处理基础设施。 | [GitHub](https://github.com/cocoindex-io/cocoindex) |
| `crawl4ai` | 面向 LLM 场景的网页抓取与结构化提取工具。 | [GitHub](https://github.com/unclecode/crawl4ai) |
| `firecrawl` | Local / Cloud / 完整自托管与 Alexandria 数据入口；默认云回退、内网、鉴权和持久化分别核。 | [GitHub](https://github.com/firecrawl/firecrawl) / [解读](./projects/firecrawl/README.md) |
| `turbovec` | 低内存向量检索库，代表检索压缩层热点。 | [GitHub](https://github.com/RyanCodrai/turbovec) |
| `paperless-ngx` | 文档归档、OCR 与可搜索知识仓库工具。 | [GitHub](https://github.com/paperless-ngx/paperless-ngx) |
| `local-deep-research` | 偏本地化 deep research / 文献搜集工作流。 | [GitHub](https://github.com/LearningCircuit/local-deep-research) |
| `milvus` | 大规模向量检索底座，适合生产级 RAG 基础设施。 | [GitHub](https://github.com/milvus-io/milvus) |
| `qdrant` | 强调过滤、混合检索和多向量表达的 AI 搜索引擎。 | [GitHub](https://github.com/qdrant/qdrant) |
| `haystack` | 面向生产级 LLM / RAG / agent 的透明编排框架。 | [GitHub](https://github.com/deepset-ai/haystack) |
| `llama_index` | 把文档解析、索引、检索与 agent 连接起来的数据接入层框架。 | [GitHub](https://github.com/run-llama/llama_index) |
| `chroma` | 轻量、AI 友好的搜索与向量检索基础设施。 | [GitHub](https://github.com/chroma-core/chroma) |
| `faiss` | Meta 主导的向量相似度搜索与聚类库，是很多检索系统的底层内核。 | [GitHub](https://github.com/facebookresearch/faiss) |
| `Hyper-Extract` | 把非结构化文档抽成强类型知识对象、图谱和超图的知识抽取 CLI。 | [GitHub](https://github.com/yifanfeng97/Hyper-Extract) |
| `MinerU` | 面向 LLM / agent 的复杂文档解析基础设施，强调把 PDF / Office 资料转成结构化 Markdown / JSON。 | [GitHub](https://github.com/opendatalab/MinerU) |
| `codeseek` | Rust 代码智能 CLI，为 coding agent 提供调用图、混合语义搜索和 MCP 工具。 | [GitHub](https://github.com/CodeBendKit/codeseek) |
| `ky-markdown-rebuilder` | Codex / Claude Code 文档重建 skill，把视觉复杂 PDF、PPT、长截图整理成按页对齐 Markdown。 | [GitHub](https://github.com/KyrieCheungYep/ky-markdown-rebuilder) |
| `graphiti` | Zep 的 temporal context graph 引擎，为 agents 提供可追踪、可随时间变化的图谱记忆。 | [GitHub](https://github.com/getzep/graphiti) |

### 前端、UI 与 Agent 交互层

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| `agent-hud-open` | 编码Agent用量与会话工作台；开源 / 发行功能、MCP写入、网络默认与Remote数据出口须分别核。 | [GitHub](https://github.com/jazzenchen/agent-hud-open) / [解读](./projects/agent-hud-open/README.md) |
| `gui` | 用页面选取驱动已有Agent改源码；alpha / 主线、默认Auto、无沙箱命令、Undo及遥测须分别核。 | [GitHub](https://github.com/brijr/gui) / [解读](./projects/gui/README.md) |
| `transitions.dev` | 动效配方、扫描与Refine；源码 / npm漂移、自动模型调用、权限及分组件许可须分别核。 | [GitHub](https://github.com/Jakubantalik/transitions.dev) / [解读](./projects/transitions.dev/README.md) |
| `anatomy` | 交互等距SVG / WebGL与打印；正式 / 主线、事实正确性、几何检查及社区分享元数据须分开核。 | [GitHub](https://github.com/wheresryan22/anatomy) / [解读](./projects/anatomy/README.md) |
| `OpenCLI` | 网站 adapter 与浏览器命令；CLI / 扩展版本、真实登录态权限、数据出口和动作回执分别核。 | [GitHub](https://github.com/jackwener/OpenCLI) / [解读](./projects/OpenCLI/README.md) |
| `mcp-server-guide` | Figma 官方 MCP 配置与 skills 指南；远程服务、读写权限、客户端目录、配额 / credits 与许可分别核。 | [GitHub](https://github.com/figma/mcp-server-guide) / [解读](./projects/mcp-server-guide/README.md) |
| `assistant-ui` | React 对话 primitives 与多 runtime；在线 setup、工具执行位置和可选 Cloud 身份 / 保留策略分别核。 | [GitHub](https://github.com/assistant-ui/assistant-ui) / [解读](./projects/assistant-ui/README.md) |
| `ag-ui` | Agent 与应用的类型化事件协议；1.0 / 包版本、中断覆盖、状态信任和真实动作授权分开验收。 | [GitHub](https://github.com/ag-ui-protocol/ag-ui) / [解读](./projects/ag-ui/README.md) |
| `pocketpal-ai` | 手机端 GGUF / 语音 / 工具客户端；离线聊天、可选联网和本地 API POC 分项验收。 | [GitHub](https://github.com/a-ghorbani/pocketpal-ai) / [解读](./projects/pocketpal-ai/README.md) |
| `astryx` | Meta React 19 设计系统与 Agent CLI；Beta、scoped 包名、版本一致性、项目写入和无障碍需核。 | [GitHub](https://github.com/meta/astryx) / [解读](./projects/astryx/README.md) |
| `figma-console-mcp` | 设计 token / 组件读写与一致性检查；本地 / 云模式、PAT 范围与桥插件版本须分开。 | [GitHub](https://github.com/southleft/figma-console-mcp) / [解读](./projects/figma-console-mcp/README.md) |
| `doop` | 人与 MCP Agent 共用的 HTML 设计画布；账户权限、脚本演示、Cloud 功能与 AGPL 边界须核。 | [GitHub](https://github.com/kgoedecke/doop) / [解读](./projects/doop/README.md) |
| `a2ui` | 声明式 Agent UI 格式与 renderer；固定协议 / catalog，业务动作另做授权。 | [GitHub](https://github.com/a2ui-project/a2ui) / [解读](./projects/a2ui/README.md) |
| `huashu-design` | 用真实参照、多方向初稿和 HTML 管线组织设计；PPTX 编辑性、模板继承与素材许可须分别验收。 | [GitHub](https://github.com/alchaincyf/huashu-design) / [解读](./projects/huashu-design/README.md) |
| `hallmark` | 用主题、页面任务与浏览器检查约束 AI 网页设计；规则通过不等于审美、转化或功能验收，照片许可独立。 | [GitHub](https://github.com/Nutlope/hallmark) / [解读](./projects/hallmark/README.md) |
| `infinite-canvas` | 图片 / 视频与 Agent 的无限画布工作台；浏览器存储、页面内插件权限、本机 Agent token 和历史数据兼容须核。 | [GitHub](https://github.com/basketikun/infinite-canvas) / [解读](./projects/infinite-canvas/README.md) |
| `tiny-engineer` | 将 Agent 事件变成 ESP32 桌面机器人动作；默认 LAN 免认证，软硬件许可分层。 | [GitHub](https://github.com/jamro/tiny-engineer) / [解读](./projects/tiny-engineer/README.md) |
| `dsh-pocket` | 用手机同步操作 Harness Web，支持 LAN 与 Cloudflare 隧道；代理拥有宿主操作能力，PIN 和监听面须核。 | [GitHub](https://github.com/shaobeichen/dsh-pocket) / [解读](./projects/dsh-pocket/README.md) |
| `dsh-pet` | 把 DSH 会话状态接到透明动画桌宠，含独立模式与素材管线；代码、素材和二创条款须分开核。 | [GitHub](https://github.com/PC2005-cloud/dsh-pet) / [解读](./projects/dsh-pet/README.md) |
| `superdesign` | 在 IDE 生成与迭代 UI 的历史设计扩展，已停止积极维护；当前 Web / skill 和混合许可须分别核对。 | [GitHub](https://github.com/superdesigndev/superdesign) |
| `stitch-skills` | Stitch 设计、快照与上传技能；浏览器采集、云端写入及有限组件校验须分开验收。 | [GitHub](https://github.com/google-labs-code/stitch-skills) / [解读](./projects/stitch-skills/README.md) |
| `OpenIntelligentUI` | CopilotKit 的 Generative UI 完整示例，在文本、原生组件与 sandboxed custom UI 间路由；事实、bridge、CSP、provider 与持久化须补齐。 | [GitHub](https://github.com/CopilotKit/OpenIntelligentUI) |
| `prompt-optimizer` | 跨 Web / desktop / extension / Docker / MCP 的提示词优化与评测工作台；provider 外发、key / backup、网络面和自评偏差须审计。 | [GitHub](https://github.com/linshenkx/prompt-optimizer) |
| `pi-pocket` | 自托管、移动优先的 Pi Agent 持久会话与多人控制面；steer、public tunnel、server browser 和无人值守任务须严格限权。 | [GitHub](https://github.com/TannerMidd/pi-pocket) |
| `hermes-relay` | Hermes Agent 的 Android companion 与 desktop relay；sideload Device Control、终端 / 文件工具、远程路由和多 release tracks 必须分别授权。 | [GitHub](https://github.com/Codename-11/hermes-relay) |
| `Libraries.dev` | 为 AI 产品提供七类 React 动效组件与 agent copy-prompt；WebGL 性能、reduced motion、DOM 语义和 Pro 内容授权须独立验证。 | [GitHub](https://github.com/Jakubantalik/Libraries.dev) |
| `interface-design` | 用 skill 与 `.interface-design/system.md` 记录产品 UI 决策；一致性不替代 accessibility、用户研究、性能和人工审批。 | [GitHub](https://github.com/Dammyjay93/interface-design) |
| `thinking-orbs` | 以 Canvas 2D、九种语义状态、reduced motion 与主题适配呈现 Agent 工作反馈；动效不是任务进度或真实推理证据。 | [GitHub](https://github.com/Jakubantalik/thinking-orbs) |
| `json-render` | 用 component catalog、schema 与多端 renderer 约束 Generative UI；组件 allowlist 不等于 action 副作用安全。 | [GitHub](https://github.com/vercel-labs/json-render) |
| `plannotator` | 为 Agent 计划、文档、HTML 与 Diff 提供本地浏览器批注和结构化反馈；Ask AI、URL 抓取、分享与 hosted Workspaces 是不同数据边界。 | [GitHub](https://github.com/backnotprop/plannotator) |
| `ux-ui-agent-skills` | DTCG token、19 skills、5 commands 与 rendered gates 组成的 Claude 设计知识层；gate 通过不等于审美或可用性。 | [GitHub](https://github.com/plugin87/ux-ui-agent-skills) |
| `editor` | Pascal 的 local-first 3D 建筑编辑器，以 CLI、MCP 与 skills 让人和 agent 操作场景；版本面、并发状态和专业工程审核须分开验证。 | [GitHub](https://github.com/pascalorg/editor) |
| `BrowserOS` | 同仓库提供 agent 专用第二浏览器与内置 agent 的 Chromium fork，可复用真实登录态并本地回放；真实账号副作用与日志隐私须严格治理。 | [GitHub](https://github.com/browseros-ai/BrowserOS) |
| `scroll-craft` | Claude Code 的滚动网页设计与验证 skill，使用浏览器截图检查交互和显示问题；不替代无障碍与人工设计验收。 | [GitHub](https://github.com/nateherkai/scroll-craft) |
| `chatbot-template` | shadcn-ui 的 Next.js/AI SDK 聊天模板，含流式消息、工具状态与人机问卷；公开部署前须补认证、限流和预算保护。 | [GitHub](https://github.com/shadcn-ui/chatbot-template) |
| `moli` | Rust agent 浏览器，默认 DOM/结构化数据、布局和像素按需计算；需实测兼容性与数据边界。 | [GitHub](https://github.com/lexmount/moli) |
| `AbaoPal` | Android 原生手机自动化 agent，结合无障碍 UI、截图、多 agent 循环、录制回放与 skills。 | [GitHub](https://github.com/banye-technology/AbaoPal) |
| `council-lab` | 本地优先的多模型顺序审议工作台，支持人类中途介入、预算与过程导出。 | [GitHub](https://github.com/loveramarois-byte/council-lab) |
| `fingertips` | 将打字时长、停顿等非内容节律信号接入对话 AI 的轻量组件。 | [GitHub](https://github.com/eveacla11/fingertips) |
| `MagicTeX-mcp` | 面向 agent 的 LaTeX MCP 工作区，用 WASM 编译、PDF 锚定评论和可视化编辑构成改稿闭环。 | [GitHub](https://github.com/ZoeLinUTS/MagicTeX-mcp) |
| `mission-control-board` | 单 HTML 的依赖感知任务板，将人/agent 任务和阻塞关系可视化为可推导状态。 | [GitHub](https://github.com/rockthemike712/mission-control-board) |
| `promptamp` | 浏览器输入框的开源 BYOK prompt 增强器。 | [GitHub](https://github.com/Sina-Amare/promptamp) |
| `awesome-design-md` | 收集 `DESIGN.md` 模板的设计约束索引仓库。 | [GitHub](https://github.com/VoltAgent/awesome-design-md) |
| `design-md` | Google Labs 推动的设计契约格式，把视觉系统写成 coding agent 可读取的文本规范。 | [GitHub](https://github.com/google-labs-code/design.md) |
| `open-design` | 面向开放设计流程和组件思路的项目。 | [GitHub](https://github.com/nexu-io/open-design) |
| `AionUi` | 偏 AI 应用界面的组件/模板方向。 | [GitHub](https://github.com/iOfficeAI/AionUi) |
| `UI-TARS-desktop` | 偏桌面 Agent UI 与可操作前端表面。 | [GitHub](https://github.com/bytedance/UI-TARS-desktop) |
| `OpenSandbox` | AAIF 项目的统一 Agent 沙箱 API，组织迁移已核同 ID；稳定 / RC、组件版本、默认认证、签名缺口和 warm 成功率须核验。 | [GitHub](https://github.com/opensandbox-group/OpenSandbox) / [解读](./projects/OpenSandbox/README.md) |
| `page-agent` | 页面级 agent 交互与操作路线。 | [GitHub](https://github.com/alibaba/page-agent) |
| `lightpanda-browser` | Zig 无头浏览器与原生 MCP / Agent / 脚本；注意版本、默认统计和作者基准条件。 | [GitHub](https://github.com/lightpanda-io/browser) / [解读](./projects/lightpanda-browser/README.md) |
| `openui` | 开源生成式 UI 原型工具，支持描述界面并导出到多种前端框架。 | [GitHub](https://github.com/wandb/openui) |
| `chatbot-ui` | 开源 AI 聊天前端骨架，适合做多模型、自托管聊天入口。 | [GitHub](https://github.com/mckaywrigley/chatbot-ui) |
| `stitch-mcp` | 把 Google Stitch 生成的 UI 设计接入本地开发与 coding agent 工作流的 CLI / MCP 桥接层。 | [GitHub](https://github.com/davideast/stitch-mcp) |
| `hermes-studio` | Hermes Agent 的桌面工作台、本地运行时与 Web 控制台组合，强调会话、任务与控制面。 | [GitHub](https://github.com/EKKOLearnAI/hermes-studio) |
| `hig-mcp` | 把 Apple HIG、Liquid Glass 约束和 SwiftUI 映射转成结构化 MCP design tokens。 | [GitHub](https://github.com/aka-kika/hig-mcp) |
| `ai-website-cloner-template` | 用 AI coding agent 复刻网站的 Next.js 工作流模板，强调设计 token 抽取与并行重建。 | [GitHub](https://github.com/JCodesMore/ai-website-cloner-template) |
| `cherry-studio` | 跨平台多模型 AI 桌面客户端，集成预置助手、文档处理与 MCP 能力。 | [GitHub](https://github.com/CherryHQ/cherry-studio) |
| `openpencil` | AI-native 矢量设计工具，把 prompt、agent team、Design-as-Code 与 MCP 接入同一画布。 | [GitHub](https://github.com/ZSeven-W/openpencil) |
| `GUI-Agents-Paper-List` | GUI agent 论文、基准、数据集和研究趋势的结构化索引。 | [GitHub](https://github.com/OSU-NLP-Group/GUI-Agents-Paper-List) |
| `Agent-S` | Simular AI 的 computer-use / GUI agent 框架，围绕 OSWorld 等桌面操作基准推进 Agent S3。 | [GitHub](https://github.com/simular-ai/Agent-S) |
| `hermex` | iPhone 原生 self-hosted agent 控制面，用手机管理 Hermes 会话、任务、skills 和 workspace。 | [GitHub](https://github.com/uzairansaruzi/hermex) |
| `peerd` | 浏览器原生 AI agent harness，用扩展、vault、actor agent 和 WASM sandbox 驱动真实网页任务。 | [GitHub](https://github.com/NotASithLord/peerd) |
| `ui-ux-pro-max-skill` | 面向 coding agent 的 UI/UX 设计 skill，把行业风格、设计系统、色彩、排版和交付检查结构化。 | [GitHub](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| `gzh-design-skill` | 面向 AI agent 的微信公众号排版 skill，把 Markdown 转为可粘贴的内联 HTML 并提供主题与校验脚本。 | [GitHub](https://github.com/isjiamu/gzh-design-skill) |
| `guizang-material-illustration` | 面向中文内容生产的材质插画 skill，把文章、图表、教学材料和工作汇报转成带中文标签的解释图。 | [GitHub](https://github.com/op7418/guizang-material-illustration) |
| `Browser-BC` | 本地记录浏览器任务轨迹，并按站点 capability bucket 蒸馏成 Claude / Codex 可复用 skill。 | [GitHub](https://github.com/Einsia/Browser-BC) |
| `browser-harness` | Browser Use 的真实浏览器 CDP harness，让 agent 在运行中沉淀 helper 与 domain skill。 | [GitHub](https://github.com/browser-use/browser-harness) |
| `kill-ai-slop` | 把 AI 生成产品的视觉/文案套路整理成 taxonomy，并提供 agent skill 扫描与修复。 | [GitHub](https://github.com/yetone/kill-ai-slop) |
| `bolt-slides` | StackBlitz 的 agent 友好型 React/Web slide 框架，让演示文稿成为可运行 Web app。 | [GitHub](https://github.com/stackblitz/bolt-slides) |
| `diagram-design` | 面向 Claude Code、Codex、Pi 的图表设计 skill，输出可审阅 HTML/SVG；品牌 URL 抽取与事实准确性需独立审查。 | [GitHub](https://github.com/cathrynlavery/diagram-design) |
| `modern-web-guidance-src` | 现代 Web 指南的创作、检索与评测源仓库；分发技能、Baseline、默认遥测和代码 / 指南许可须分开核对。 | [GitHub](https://github.com/GoogleChrome/modern-web-guidance-src) / [解读](./projects/modern-web-guidance-src/README.md) |

### 语音、视频与多模态

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| `cinetic` | 用Coding Agent制作动效影片与可编辑源码；v3 Studio、旧Remotion kit、导出QA / 人工视听及素材许可分别核。 | [GitHub](https://github.com/Leonxlnx/cinetic) / [解读](./projects/cinetic/README.md) |
| `awesome-short-drama-skills` | 短剧技能目录与finder；单模型写作盲评、费用更正、素材许可和实际成片效果须分别核。 | [GitHub](https://github.com/UnderleveledBuilder/awesome-short-drama-skills) / [解读](./projects/awesome-short-drama-skills/README.md) |
| `CLIP` | 图文对比学习与零样本分类；候选相关分数、模型卡用途、英语评测和可信权重须分开核。 | [GitHub](https://github.com/openai/CLIP) / [解读](./projects/CLIP/README.md) |
| `audiocraft` | Meta 音频生成研究工具箱；稳定包 / 源码、MusicGen 权重非商业许可与完整听评分开核。 | [GitHub](https://github.com/facebookresearch/audiocraft) / [解读](./projects/audiocraft/README.md) |
| `davinci-resolve-mcp` | Resolve API 与编辑工作流 MCP；分析默认写回、归档 / safe mode 和实机版本须分别核。 | [GitHub](https://github.com/samuelgursky/davinci-resolve-mcp) / [解读](./projects/davinci-resolve-mcp/README.md) |
| `FreeVideo` | 消费级硬件 MiniMax H3 / ComfyUI 视频生成；模型许可、原生帧率、Mac 实验路径与耗时须核。 | [GitHub](https://github.com/FlashML-org/FreeVideo) / [解读](./projects/FreeVideo/README.md) |
| `whisper` | 多语言本地 ASR 参考实现；turbo 非翻译、首次权重下载、幻觉和逐段回听分别验收。 | [GitHub](https://github.com/openai/whisper) / [解读](./projects/whisper/README.md) |
| `Veyra-NRVideo` | Windows 超分 / NR / HDR / 补帧与采集预览；呈现节奏、真实延迟、社区后端和组合许可须分别核。 | [GitHub](https://github.com/Likely7/Veyra-NRVideo) / [解读](./projects/Veyra-NRVideo/README.md) |
| `ffmpeg-skill` | 42 个本地 FFmpeg 工具与生成式 CLI / MCP 契约；精简工具列表不限制调用，技术 QA 与完整视听验收分开。 | [GitHub](https://github.com/kajisho5/ffmpeg-skill) / [解读](./projects/ffmpeg-skill/README.md) |
| `ooosplat` | 本机 COLMAP / Brush 高斯重建、编辑与导出；默认统计、MCP 身份、平台与尺度边界需核。 | [GitHub](https://github.com/ooolabdev/ooosplat) / [解读](./projects/ooosplat/README.md) |
| `VoxCPM` | 连续声学表征 TTS；VoxCPM2 / 旧版、参考条件、网络监听与真实听感分别核。 | [GitHub](https://github.com/OpenBMB/VoxCPM) / [解读](./projects/VoxCPM/README.md) |
| `cross-platform-llm-client` | PrivateLM 手机本地 / 云端客户端；Android master 集群、崩溃上报、Hive key 和发行包需分别验。 | [GitHub](https://github.com/orailnoor/cross-platform-llm-client) / [解读](./projects/cross-platform-llm-client/README.md) |
| `video2x` | C++ 视频超分与插帧流水线；Vulkan、AVX2、历史演示和生成伪影需单独验收。 | [GitHub](https://github.com/k4yt3x/video2x) / [解读](./projects/video2x/README.md) |
| `remote-mic-app` | SayAll 蓝牙遥控器语音入口与可选只读历史 MCP；候选能力、第三方转写、授权与模型外发分开核。 | [GitHub](https://github.com/HD838A/remote-mic-app) / [解读](./projects/remote-mic-app/README.md) |
| `Portable-Local-Studio` | 图像、GGUF 聊天、Whisper 与 Kokoro 本地工作台；首次下载、可选搜索、硬件和模型许可须核。 | [GitHub](https://github.com/techjarves/Portable-Local-Studio) / [解读](./projects/Portable-Local-Studio/README.md) |
| `moonshine` | 端侧流式语音工具包；STT / TTS、历史模型许可、中文 CER 与英文 WER 分开核。 | [GitHub](https://github.com/moonshine-ai/moonshine) / [解读](./projects/moonshine/README.md) |
| `agent-sprite-forge` | 原画到多动作精灵的生成与后处理链；预算、人工审片与引擎回读分层验收。 | [GitHub](https://github.com/0x0funky/agent-sprite-forge) / [解读](./projects/agent-sprite-forge/README.md) |
| `sherpa-onnx` | 跨平台端侧语音工具集；识别 / 合成 / VAD / 分离及模型许可逐项确认。 | [GitHub](https://github.com/k2-fsa/sherpa-onnx) / [解读](./projects/sherpa-onnx/README.md) |
| `Concat` | Rust 本地视频编辑与 MCP；beta、工程锁、API token、媒体和模型授权须核。 | [GitHub](https://github.com/jub0t/Concat) / [解读](./projects/Concat/README.md) |
| `see-through` | 动漫单图分层与补绘，输出语义 PSD；仍需美术和绑骨，显存 / 质量须实测。 | [GitHub](https://github.com/shitagaki-lab/see-through) / [解读](./projects/see-through/README.md) |
| `upscayl` | 本地原生 AI 图像放大；推断细节、GPU 兼容和主线统计初始化路径须复核。 | [GitHub](https://github.com/upscayl/upscayl) / [解读](./projects/upscayl/README.md) |
| `remotion` | React 源码驱动视频与 Agent Skills；特殊许可、素材权利、编辑性与成片需单独验收。 | [GitHub](https://github.com/remotion-dev/remotion) / [解读](./projects/remotion/README.md) |
| `hex` | Rust 本地语音听写；云改写、历史保留、权限与主线 / 发行配置分别核对。 | [GitHub](https://github.com/anomalyco/hex) / [解读](./projects/hex/README.md) |
| `FluidAudio` | Apple 设备的 CoreML 语音 SDK，覆盖转写、TTS、VAD 和分说话人；下载、模型许可与硬件须核。 | [GitHub](https://github.com/FluidInference/FluidAudio) / [解读](./projects/FluidAudio/README.md) |
| `CozyClay` | 浏览器 3D 运动预演与视频参考；3.3.0 工程兼容、motion writer 费用和托管录屏须分别核。 | [GitHub](https://github.com/HaD0Yun/CozyClay) / [解读](./projects/CozyClay/README.md) |
| `sam2` | 图像与视频的可提示分割模型，依靠流式记忆传播掩膜；旧发布日期、模型配置、编译差异与数据许可须区分。 | [GitHub](https://github.com/facebookresearch/sam2) / [解读](./projects/sam2/README.md) |
| `Qwen3-VL` | Dense / MoE 视觉语言模型与图像、视频工具；权重、视觉 token 预算、时序采样和 API 数据出口须固定。 | [GitHub](https://github.com/QwenLM/Qwen3-VL) / [解读](./projects/Qwen3-VL/README.md) |
| `ComfyUI` | 多模态节点工作流引擎；本地 / partner / custom nodes 的网络、权限和模型条款分别治理。 | [GitHub](https://github.com/Comfy-Org/ComfyUI) / [解读](./projects/ComfyUI/README.md) |
| `NeuralNote` | 本机多乐器 audio-to-MIDI 适合人工修订初稿；权重仅非商业、MIDI 不等于正式谱面。 | [GitHub](https://github.com/DamRsn/NeuralNote) |
| `mcp-for-blender` | 把 Blender 场景、viewport、Python 和素材工具接给 Agent；任意代码、默认 usage 遥测与资产权利须治理。 | [解读](./projects/mcp-for-blender/README.md) · [GitHub](https://github.com/ahujasid/mcp-for-blender) |
| `HeliosGen` | 本地 Tauri 节点画布管理生成媒体，但 kie.ai 请求 / 参考图外发；许可文本、未签名制品和模型缺口须核实。 | [解读](./projects/HeliosGen/README.md) · [GitHub](https://github.com/SegFault42/HeliosGen) |
| `koharu` | 串联漫画检测、OCR、翻译、去字修复与排版；hosted provider、Sentry、漏译和模型 / 字体许可须复核。 | [解读](./projects/koharu/README.md) · [GitHub](https://github.com/koharu-rs/koharu) |
| `livekit` | Go WebRTC SFU 为人、设备和 Agent 转发实时音视频；server / Agents / Cloud、JWT 与媒体数据出口须分清。 | [解读](./projects/livekit/README.md) · [GitHub](https://github.com/livekit/livekit) |
| `personaplex` | NVIDIA 的 7B 全双工 speech-to-speech 模型，以文本控制角色、音频控制声音；代码 MIT、权重 gated 且声纹同意与冒充风险须治理。 | [GitHub](https://github.com/NVIDIA/personaplex) |
| `TRELLIS.2` | Microsoft 的 4B image-to-3D 模型，以 O-Voxel 生成复杂拓扑和 PBR 材质；小孔、非流形、H100 benchmark 与素材权利须人工验收。 | [GitHub](https://github.com/microsoft/TRELLIS.2) |
| `Handy` | 用 Silero VAD 与 Whisper / Parakeet 做跨平台本地听写；模型 / 更新供应链、历史、麦克风 / 辅助功能 / 剪贴板权限与识别误差须验收。 | [GitHub](https://github.com/cjpais/Handy) |
| `artcraft` | 以 2D / 3D scene、角色姿态、camera 与多 provider 模型构建可编辑媒体 IDE；WIP 非 OSI 许可、素材外发、费用和权利须逐层核验。 | [GitHub](https://github.com/storytold/artcraft) |
| `qiaomu-codex-imagegen` | 把 Codex 生图封装成 Skill / MCP / CLI，并提供中文场景模板与验收项；额度、参考图外发和素材权利须逐张治理。 | [GitHub](https://github.com/joeseesun/qiaomu-codex-imagegen) |
| `EchoMuse` | 将第二代 Echo Dot 改造成 Home Assistant 本地语音卫星；刷机恢复、麦克风模式、软件 mute、LAN 配对与 Assist cloud path 须实测。 | [GitHub](https://github.com/wilbowes/EchoMuse) |
| `mesh-avatar-studio` | 用 coding agent 初步 rig 单张插画、再在本地编辑器校准 2D avatar；视觉坐标、生成外发和角色 / 素材许可须分开治理。 | [GitHub](https://github.com/shinshin86/mesh-avatar-studio) |
| `LongCat-Video` | 美团 13.6B 统一视频生成、续写、长视频与音频 Avatar 模型；作者 MOS、GPU 成本、重复动作和肖像 / 声音权利须独立验收。 | [GitHub](https://github.com/meituan-longcat/LongCat-Video) |
| `UniMate` | 用 flow matching 为不同 skeleton 生成文本条件动画；代码 MIT、权重 CC BY-NC 4.0、数据混合许可，OOD rig 与失败样例须独立验证。 | [GitHub](https://github.com/Friedrich-M/UniMate) |
| `fframes` | 用 Rust / SVG / GPU / FFmpeg 和 Agent-readable QA 构建程序化视频；速度数据、native build、codec / 素材许可与最终观看须独立验收。 | [GitHub](https://github.com/dmtrKovalenko/fframes) |
| `autoshorts` | Tauri 桌面端串联转写、片段排名、竖屏裁剪和渲染；根许可证缺失、未签名构建、版本漂移与云端媒体数据流须先审计。 | [GitHub](https://github.com/JayWebtech/autoshorts) |
| `qwen-audio-agent` | 将实时语音前台、conversation coordinator 与 ACP / A2A 后台 Agent 分层；provider、视觉、memory、MCP 与远程数据流须逐项治理。 | [GitHub](https://github.com/QwenAudio/qwen-audio-agent) |
| `audio.cpp` | 基于 ggml 的原生 C++ 音频推理框架，统一 TTS / ASR / 克隆 / 转换 / 音乐等模型；权重许可、声音同意、backend 与性能须逐模型复核。 | [GitHub](https://github.com/0xShug0/audio.cpp) |
| `stable-diffusion.cpp` | 基于 ggml 的纯 C++ diffusion runtime，跨 CPU / CUDA / Vulkan / Metal 等运行图像与视频模型；模型权利、backend 差异和滚动 API 须治理。 | [GitHub](https://github.com/leejet/stable-diffusion.cpp) |
| `spirula-studio` | 跨 NVIDIA / AMD / Intel / Apple GPU 的一体化 3DGS 训练、SfM、AI masking 与 mesh 工具；画质、影像权利、SAM 和视频专利须分别审查。 | [GitHub](https://github.com/harry7557558/spirula-studio) |
| `autoclip` | 以下载 / 上传、AI 时间线和高光评分、FFmpeg、Celery、CLI / MCP 组成自动切片流水线；版权与发布仍须人工确认。 | [GitHub](https://github.com/zhouxiaoka/autoclip) |
| `OpenCreator` | 复用 Codex loop、Skills 与 MCP 的本地 AI 创作工作区，覆盖视频、图像、语音与版本化 review；provider 数据流和许可须审查。 | [GitHub](https://github.com/krillinai/OpenCreator) |
| `fugleramme` | 用本地 BirdNET-Go 鸟声识别驱动电子墨水自然图鉴；检测不能替代生态调查，BirdNET 与素材许可证须和 MIT 代码分开审查。 | [GitHub](https://github.com/arnegiacomo/fugleramme) |
| `youtube-automation-agent` | AgentTube 将研究、脚本、素材、事实/权利审阅、排期和发布做成可恢复的审批优先流水线；OAuth、费用、版本时差和平台政策须独立验收。 | [GitHub](https://github.com/darkzOGx/youtube-automation-agent) |
| `LocalMiniDrama` | 本地 SQLite / 文件与画布驱动的 AI 短剧工作台；调用外部文本、图像、视频、资产库或图床时，素材仍会离开本机。 | [GitHub](https://github.com/xuanyustudio/LocalMiniDrama) |
| `YuE` | 用可编辑 score、semantic token、acoustic latent 与 VAE 统一歌曲创作、翻唱和 agentic editing；代码/权重许可及版权须分开审查。 | [GitHub](https://github.com/multimodal-art-projection/YuE) |
| `openwhispr` | 跨平台听写、会议、笔记和语音 agent，支持本地/云端模型；麦克风、声纹、日历、截图、分享与自动粘贴须逐项治理。 | [GitHub](https://github.com/OpenWhispr/openwhispr) |
| `OmniVoice` | 支持 600+ 语言的 zero-shot TTS、voice cloning/design 与批量合成；代码 Apache-2.0、预训练模型 CC-BY-NC，声音授权是前置门。 | [GitHub](https://github.com/k2-fsa/OmniVoice) |
| `VoiceStudio` | 本地优先的语音克隆、配音、转写、听写与长音频工作台；声音同意、模型许可、可选网络功能和水印效果须独立审查。 | [GitHub](https://github.com/debpalash/VoiceStudio) |
| `clipfactory` | 自托管短视频流水线，保存脚本、镜头、字幕和渲染中间产物；无认证 API、外部 provider、费用与 Elastic 2.0 条款需审查。 | [GitHub](https://github.com/feyzilim/clipfactory) |
| `modly` | 本地 GPU 图像/提示词到 3D mesh 桌面工作台，带工作流、扩展与 CLI；扩展供应链、模型许可和输出网格须独立验收。 | [GitHub](https://github.com/lightningpixel/modly) |
| `speech-to-speech` | 组合可替换 VAD、STT、LLM、TTS 的本地语音 agent 链路；需分别管理语音同意、数据流和模型许可。 | [GitHub](https://github.com/huggingface/speech-to-speech) |
| `Scene Card Studio` | 将个人照片转为可编辑 Scene Card、版本化提示和生成审阅链的视觉叙事管线；需审查同意、版权和 provider 数据流。 | [GitHub](https://github.com/swping999/scene-card-studio) |
| `Cove Sensory MCP` | 以本地 stdio MCP 和授权路径为文本 agent 提供图像、视频、音频、音乐感知；云端 provider 数据边界需单独审查。 | [GitHub](https://github.com/moonlin1213/cove-sensory-mcp) |
| `hbg-classical-poem-silk-video` | 将古诗词转为国风竖屏动态视频的 agent skill，覆盖分镜、I2V、书法字幕与成片 QA。 | [GitHub](https://github.com/Mr-funny/hbg-classical-poem-silk-video) |
| `Resonant` | Windows 本地优先音乐工作站，可选本地 ACE-Step 生成、MCP 辅助创作与 WAV 导出；发布构建目前未签名。 | [GitHub](https://github.com/calesthio/Resonant) |
| `gbro-collage-info` | 基于 HyperFrames 的中文口播拼贴信息动画 skill，以本地 HTML/CSS/GSAP 输出 MP4。 | [GitHub](https://github.com/pyang5166/gbro-collage-info) |
| `hbg-life-simulation` | 将中文人生叙事组织为角色一致、TTS 对齐、字幕完整且经过 MP4 QA 的视频 skill。 | [GitHub](https://github.com/Mr-funny/hbg-life-simulation) |
| `project-echo` | 把档案录像的转写、关键帧描述与摘要存为可检索知识库的多模态管线。 | [GitHub](https://github.com/Commonwealth-Bank-of-Australia/project-echo) |
| `mubai-ears` | 本地转写并提取音高、能量、停顿等韵律摘要的语音预处理工具。 | [GitHub](https://github.com/hmh323/mubai-ears) |
| `stackchan-cloud-mcp` | 通过 OAuth、VPS 与 MCP 将 StackChan 桌面机器人接入 claude.ai 的工程实现。 | [GitHub](https://github.com/tianyupaipai-cmd/stackchan-cloud-mcp) |
| `OpenEyes-Live` | 可插拔端侧多模态运行时，按需组合视觉、VAD、ASR 与声纹引擎处理实时相机/麦克风输入。 | [GitHub](https://github.com/vfvincentwong2026/-OpenEyes-Live) |
| `blinkface` | 以双手取景框控制的 FLUX 实时人像风格化实验，采用 GPU server 与浏览器客户端分离架构。 | [GitHub](https://github.com/xcc3641/blinkface) |
| `scientific-illustrator` | Codex 插件，在 PowerPoint/draw.io 中用原生对象绘制、审查并修正可编辑科研插图。 | [GitHub](https://github.com/icebird1998/scientific-illustrator) |
| `MOSS-TTS` | OpenMOSS 的语音生成模型家族。 | [GitHub](https://github.com/OpenMOSS/MOSS-TTS) |
| `fish-speech` | 社区热度很高的开源语音模型项目。 | [GitHub](https://github.com/fishaudio/fish-speech) |
| `Open-LLM-VTuber` | 把 LLM、角色扮演与 VTuber 工作流结合。 | [GitHub](https://github.com/Open-LLM-VTuber/Open-LLM-VTuber) |
| `Deep-Live-Cam` | 偏实时视觉生成与视频增强。 | [GitHub](https://github.com/hacksider/Deep-Live-Cam) |
| `Pixelle-Video` | 视频生成/编辑方向的高热项目。 | [GitHub](https://github.com/AIDC-AI/Pixelle-Video) |
| `video-search-and-summarization` | NVIDIA 的视频搜索与摘要蓝图。 | [GitHub](https://github.com/NVIDIA-AI-Blueprints/video-search-and-summarization) |
| `voicebox` | 本地优先的语音合成与声音工作台。 | [GitHub](https://github.com/jamiepine/voicebox) |
| `VibeVoice` | 分开核离线 / 增量 ASR 与单人 Realtime TTS；原多说话人 TTS 代码已撤下，语言 / 延迟与默认监听须核。 | [GitHub](https://github.com/microsoft/VibeVoice) / [解读](./projects/VibeVoice/README.md) |
| `OpenMontage` | 多代理驱动的开源视频生产系统，把研究、脚本、素材、字幕和合成串成完整流水线。 | [GitHub](https://github.com/calesthio/OpenMontage) |
| `palmier-pro` | 面向 macOS 的 AI 时间线视频编辑器，支持通过 MCP 与 Claude / Codex / Cursor 协作。 | [GitHub](https://github.com/palmier-io/palmier-pro) |
| `LTX-2` | Lightricks 的音视频基础模型与推理/训练工具栈，覆盖 audio-to-video、lipdub 与多条视频 pipeline。 | [GitHub](https://github.com/Lightricks/LTX-2) |
| `hyperframes` | 用 HTML/CSS 与可 seek 动画直接渲染视频的 agent 友好型开源框架。 | [GitHub](https://github.com/heygen-com/hyperframes) |
| `Open-Generative-AI` | 面向图像与视频生成的开源聚合工作台，覆盖多模型、桌面端与 Web 端。 | [GitHub](https://github.com/Anil-matcha/Open-Generative-AI) |
| `video-use` | 让 coding agent 驱动视频剪辑、字幕、调色与渲染检查的自动化工作流。 | [GitHub](https://github.com/browser-use/video-use) |
| `FluidVoice` | 面向 macOS 的本地离线语音转文字应用，强调设备端 AI 后处理。 | [GitHub](https://github.com/altic-dev/FluidVoice) |
| `lingbot-map` | 流式 3D 重建基础模型，把视频/传感器流转成可用空间表示。 | [GitHub](https://github.com/Robbyant/lingbot-map) |
| `claude-video` | `/watch` agent skill，用字幕、Whisper、关键帧和去重机制让 Claude / Codex 等工具理解视频内容。 | [GitHub](https://github.com/bradautomates/claude-video) |
| `claude-real-video` | 本地视频关键帧、去重、转写和 contact sheet 工具，让任意 LLM 可审计地读取视频内容。 | [GitHub](https://github.com/HUANGCHIHHUNGLeo/claude-real-video) |
| `motion-anything` | Agentic motion layer，用自然语言生成和编辑页面动效、launch video，并导出 CSS、React、Lottie、MP4、GIF。 | [GitHub](https://github.com/nexu-io/motion-anything) |
| `FableCut` | 浏览器非线性视频编辑器，把时间线暴露为 JSON、REST 和 MCP，方便 agent 直接剪辑。 | [GitHub](https://github.com/ronak-create/FableCut) |
| `video-production-skills` | AI 视频制作 skill 集合，覆盖动效导演、参考视频复刻、暗色 SaaS 短片和片头包装。 | [GitHub](https://github.com/Pluviobyte/video-production-skills) |
| `pixel2motion` | Codex / Claude logo 动效 skill，把 raster logo 转成 SVG、HTML motion demo、GIF / video 预览和 QA 证据。 | [GitHub](https://github.com/nolangz/pixel2motion) |
| `lapian-notes` | 本地拉片笔记工具，把影片抽帧、字幕、AI 分析包、剧情泳道和结构树接成可编辑影视研究工作流。 | [GitHub](https://github.com/bkingfilm/lapian-notes) |
| `watch-skill` | 本地优先的视频理解与自验证层，让 agent 读取视频、录屏、会议并引用时间戳证据。 | [GitHub](https://github.com/oxbshw/watch-skill) |
| `generative-media-skills` | 生成媒体 agent skill 套件，覆盖图像、视频、音频、3D、avatar、权利和交付 QA。 | [GitHub](https://github.com/calesthio/generative-media-skills) |
| `video-shotcraft` | 面向 Claude Code / Codex 的 Remotion 视频制作 skill，沉淀镜头卡、动效预览和产品宣传片模板。 | [GitHub](https://github.com/Vincentwei1021/video-shotcraft) |

### 模型、训练与推理基础设施

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| `Mobiinfer-Android` | 手机NPU多模态 / MoE推理；商用附款、设备 / 模型条件、LAN与自愿日志上传须分别核。 | [GitHub](https://github.com/IPADS-SAI/Mobiinfer-Android) / [解读](./projects/Mobiinfer-Android/README.md) |
| `3FS` | 面向训练与推理的SSD / RDMA分布式存储；vnext纠删码 / KVCache、硬件条件与聚合生产指标须分开核。 | [GitHub](https://github.com/deepseek-ai/3FS) / [解读](./projects/3FS/README.md) |
| `unitycatalog` | 数据 / AI资产目录与开放治理接口；正式 / 主线 / Ontology原型、默认授权、函数执行与迁移分别核。 | [GitHub](https://github.com/unitycatalog/unitycatalog) / [解读](./projects/unitycatalog/README.md) |
| `GNM` | 参数化头部与单目视频拟合；包 / checkpoint版本、二维误差、生成演示与真实动画验收须分别核。 | [GitHub](https://github.com/google/GNM) / [解读](./projects/GNM/README.md) |
| `physicsnemo` | PyTorch物理模型、数据与域并行；正式 / 主线依赖、Darcy归一化误差和技能评估须分开核。 | [GitHub](https://github.com/NVIDIA/physicsnemo) / [解读](./projects/physicsnemo/README.md) |
| `magpie` | 集中配置模型与provider的本地协议网关；账号发现、默认计数、脱敏、存档及远程管理权限须分别核。 | [GitHub](https://github.com/yetone/magpie) / [解读](./projects/magpie/README.md) |
| `Strata` | 本地模型引擎与桌面 / Terminal 工作台；应用 / 引擎、设备兼容、Loop、权限与数据出口分别核。 | [GitHub](https://github.com/Niko1221/Strata) / [解读](./projects/Strata/README.md) |
| `basalt` | 面向 Blackwell 的推理与兼容 API；正式 / 主线修复、模型 pack、平台和基准分母须分别核。 | [GitHub](https://github.com/jesdga95/basalt) / [解读](./projects/basalt/README.md) |
| `swirl-dynamics` | JAX 科学机器学习与 GenFocal 气候降尺度；公告 / 标签、分阶段配置、数据许可和独立评价须核。 | [GitHub](https://github.com/google-research/swirl-dynamics) / [解读](./projects/swirl-dynamics/README.md) |
| `polars` | 面向 ML 特征工程的 DataFrame / SQL 引擎；2.2 迁移、spill / 回退、写权限和 Nanook 边界须核。 | [GitHub](https://github.com/pola-rs/polars) / [解读](./projects/polars/README.md) |
| `carla` | 自动驾驶仿真、传感器数据与 Agent 技能；UE 版本、匹配 wheel、同步及 GPU 模型验收须核。 | [GitHub](https://github.com/carla-simulator/carla) / [解读](./projects/carla/README.md) |
| `Nemotron` | 模型家族配方、steps 与部署入口；发行 / 主线、许可元数据、阶段锁定和 Parse 显存边界须分别核。 | [GitHub](https://github.com/NVIDIA-NeMo/Nemotron) / [解读](./projects/Nemotron/README.md) |
| `Mooncake` | KV cache / tensor 传输、共享 Store 与并行后端；协议矩阵、SLO 分母、namespace 和默认租户配额须核。 | [GitHub](https://github.com/kvcache-ai/Mooncake) / [解读](./projects/Mooncake/README.md) |
| `torchtitan` | PyTorch 原生预训练 / SFT / RL；recipe、数值一致性条件、性能分母与可恢复 checkpoint 须分别核。 | [GitHub](https://github.com/pytorch/torchtitan) / [解读](./projects/torchtitan/README.md) |
| `bend` | 用 laws 与证明约束 AI 实现的并行语言；内核、编译器、浮点与后端边界须分层核验。 | [GitHub](https://github.com/bendlang/bend) / [解读](./projects/bend/README.md) |
| `vllm-ascend` | vLLM 昇腾 NPU 插件；稳定版、RC、驱动软件栈及模型与功能组合需匹配。 | [GitHub](https://github.com/vllm-project/vllm-ascend) / [解读](./projects/vllm-ascend/README.md) |
| `splash` | Apple silicon 本地推理与推测解码；按首 token、并发、缓存数值及默认认证边界评价。 | [GitHub](https://github.com/incoai/splash) / [解读](./projects/splash/README.md) |
| `openvino` | 模型优化与异构推理；2026.5 Python 3.11+ 迁移、Preview 组件、数值与性能须分别核。 | [GitHub](https://github.com/openvinotoolkit/openvino) / [解读](./projects/openvino/README.md) |
| `BigMoeOnEdge` | 用专家缓存与闪存流式读取运行超 RAM MoE；预发行状态、吞吐分母、数值和采样参数漂移须核。 | [GitHub](https://github.com/Helldez/BigMoeOnEdge) / [解读](./projects/BigMoeOnEdge/README.md) |
| `ggml` | 轻量张量图、量化与异构后端；1.0 旧 API / RPC 迁移、缓冲规划与性能需按配置验证。 | [GitHub](https://github.com/ggml-org/ggml) / [解读](./projects/ggml/README.md) |
| `Hy-MT2` | 多尺寸翻译模型、低比特权重与 IFMTBench；STQ 未合并后端、模型 / 数据双许可和评分分母须核。 | [GitHub](https://github.com/Tencent-Hunyuan/Hy-MT2) / [解读](./projects/Hy-MT2/README.md) |
| `mujoco` | 机器人与学习环境物理引擎；4.0 数值回归、模型迁移、步长和实验适用性需核。 | [GitHub](https://github.com/google-deepmind/mujoco) / [解读](./projects/mujoco/README.md) |
| `google-colab-cli` | 终端申请 Colab runtime 并执行脚本 / 管理文件；账户、配额、超时、下载和资源清理须核。 | [GitHub](https://github.com/googlecolab/google-colab-cli) / [解读](./projects/google-colab-cli/README.md) |
| `nvke` | 自有 GPU 基础设施的 Kubernetes 管理面预览；默认 HTTP / 认证关闭、全端点权限与恢复缺口须核。 | [GitHub](https://github.com/dsx-ai-factory/nvke) / [解读](./projects/nvke/README.md) |
| `MNN` | 端侧推理引擎与 LLM 导出 / runtime；模型、后端、量化正确性和特定硬件吞吐分项验证。 | [GitHub](https://github.com/alibaba/MNN) / [解读](./projects/MNN/README.md) |
| `TensorRT-LLM` | NVIDIA GPU 推理框架；main / rc / wheel 区别、KV 量化正确性和分组件许可需核。 | [GitHub](https://github.com/NVIDIA/TensorRT-LLM) / [解读](./projects/TensorRT-LLM/README.md) |
| `kimi-k3-in-c` | C99 CPU 推理以磁盘流式读取换低 RSS；约 1.7 TB 存储、124 CPU 基准和单 token 记录须带条件解读。 | [GitHub](https://github.com/FareedKhan-dev/kimi-k3-in-c) / [解读](./projects/kimi-k3-in-c/README.md) |
| `jan` | 本地模型桌面工作台与兼容 API；云模型、工具权限、Trusted Hosts 和分层统计须分别核。 | [GitHub](https://github.com/janhq/jan) / [解读](./projects/jan/README.md) |
| `mlx` | 惰性数组、自动微分与 CPU / GPU 后端；Apple 统一内存、Linux 依赖及求值计时须分别核。 | [GitHub](https://github.com/ml-explore/mlx) / [解读](./projects/mlx/README.md) |
| `FreeToken` | 面向消费硬件的 MoE 推理服务；RAM / 带宽、CUDA 主路线、双控制面和 wheel 身份须核。 | [GitHub](https://github.com/FlashML-org/FreeToken) / [解读](./projects/FreeToken/README.md) |
| `kornia` | PyTorch 可微视觉与几何库；坐标约定、数值、设备 / dtype 支持和性能需逐算子验。 | [GitHub](https://github.com/kornia/kornia) / [解读](./projects/kornia/README.md) |
| `LiteRT-LM` | LiteRT 端侧 LLM 编排层；SDK 状态、C API 变更、适配模型与硬件后端须匹配。 | [GitHub](https://github.com/google-ai-edge/LiteRT-LM) / [解读](./projects/LiteRT-LM/README.md) |
| `mesh-llm` | 跨机器汇聚 GPU / 内存并提供兼容 API；发现、令牌、准入和传输加密是不同边界。 | [GitHub](https://github.com/Mesh-LLM/mesh-llm) / [解读](./projects/mesh-llm/README.md) |
| `nixl` | AI 推理点对点数据传输抽象；GPU / CPU / 存储插件、可信 descriptor 和端到端性能需分别验。 | [GitHub](https://github.com/ai-dynamo/nixl) / [解读](./projects/nixl/README.md) |
| `cuda-rust` | NVIDIA Rust SIMT / Tile GPU 研究平台；工具链、设备兼容、数值和性能需实测。 | [GitHub](https://github.com/NVIDIA/cuda-rust) / [解读](./projects/cuda-rust/README.md) |
| `microduck` | Microduck 机载 RL 策略运行、控制与更新；与训练仓库分开，模拟与实体安全独立验证。 | [GitHub](https://github.com/pollen-robotics/microduck) / [解读](./projects/microduck/README.md) |
| `MAPIE` | 用 conformal prediction 为预测加区间 / 集合并控制指定风险；可交换性、边际 / 条件覆盖和版本依赖须核。 | [GitHub](https://github.com/scikit-learn-contrib/MAPIE) / [解读](./projects/MAPIE/README.md) |
| `llama-swap` | 按模型请求启动 / 切换推理进程；默认无认证、请求捕获、容器监听与实际显存容量须核。 | [GitHub](https://github.com/mostlygeek/llama-swap) / [解读](./projects/llama-swap/README.md) |
| `langfuse` | 把 trace、prompt、数据集与评测关联起来的开源核心平台；敏感 trace、默认遥测、EE 条款与基础设施须分别治理。 | [GitHub](https://github.com/langfuse/langfuse) / [解读](./projects/langfuse/README.md) |
| `promptfoo` | 配置化模型 / Agent 回归与红队评测；目标、生成、裁判和遥测数据流应分开核。 | [GitHub](https://github.com/promptfoo/promptfoo) / [解读](./projects/promptfoo/README.md) |
| `onnxruntime` | 跨平台 ONNX 推理运行时；EP 分配、导出误差、版本和遥测影响实际部署。 | [GitHub](https://github.com/microsoft/onnxruntime) / [解读](./projects/onnxruntime/README.md) |
| `litellm` | 统一多模型 API 的 Python SDK 与网关；路由、费用和日志集中管理，需核服务语义与版本。 | [GitHub](https://github.com/BerriAI/litellm) / [解读](./projects/litellm/README.md) |
| `uzu` | 面向 Apple 设备的多语言推理引擎，支持本地与云模型；API、系统版本、权重下载和真实延迟须分别固定。 | [GitHub](https://github.com/trymirai/uzu) / [解读](./projects/uzu/README.md) |
| `FlashMLA` | DeepSeek 注意力内核；当前主线面向 SM100/103 与 Ascend 950，已移除 Hopper 和旧 KV 格式，集成须固定版本。 | [GitHub](https://github.com/deepseek-ai/FlashMLA) / [解读](./projects/FlashMLA/README.md) |
| `dinov3` | 自监督视觉 backbone 与稠密特征；下游任务头、权重获取及自定义 DINOv3 License 须分别核。 | [GitHub](https://github.com/facebookresearch/dinov3) / [解读](./projects/dinov3/README.md) |
| `smg` | Rust 模型路由与缓存感知网关；默认监听、数据 / 控制面认证、上游 key 和存储需分层配置。 | [GitHub](https://github.com/smg-project/smg) / [解读](./projects/smg/README.md) |
| `otari` | 自托管多 provider 网关，统一 keys / 预算 / 路由；v0.28 provider 声明与 hybrid / trace 边界需核。 | [GitHub](https://github.com/mozilla-ai/otari) / [解读](./projects/otari/README.md) |
| `Bonsai-demo` | 低比特本地模型入口；packing、图变换和后端必须匹配，权重体积不是总内存。 | [GitHub](https://github.com/PrismML-Eng/Bonsai-demo) / [解读](./projects/Bonsai-demo/README.md) |
| `tokenspeed` | C++ 调度、Python 执行与可插拔 kernels 的 LLM 引擎；特权 runner、nightly 制品与性能口径须固定。 | [解读](./projects/tokenspeed/README.md) · [GitHub](https://github.com/lightseekorg/tokenspeed) |
| `dynamo` | 在 vLLM / SGLang / TensorRT-LLM 上编排多节点、KV 与扩缩容；可信内网、认证网关和同硬件评测是前提。 | [解读](./projects/dynamo/README.md) · [GitHub](https://github.com/ai-dynamo/dynamo) |
| `sglang-omni` | 面向 omni、ASR、TTS 与音乐模型的多阶段 serving runtime；router 不内置 client auth / TLS，模型许可、声音权利和 backend 差异须逐项治理。 | [GitHub](https://github.com/sgl-project/sglang-omni) |
| `bifrost` | 统一 23+ provider、MCP、cache、virtual key、budget 与 logs 的 Go AI gateway；集中 secrets / prompt 数据、插件与模块版本须收敛。 | [GitHub](https://github.com/maximhq/bifrost) |
| `airllm` | 通过逐层权重流式让低显存单卡运行 / 训练超大模型；磁盘、主存、I/O、吞吐、质量、模型许可和远端代码须联合验收。 | [GitHub](https://github.com/lyogavin/airllm) |
| `sparkDash` | 汇总 DGX Spark / GPU、LLM、ComfyUI、Hermes、benchmark 与电源动作的 fleet 面板；SSH key、主机可见性和远程认证须严格收敛。 | [GitHub](https://github.com/MiaAI-Lab/sparkDash) |
| `llm-d-router` | 用 EPP、Envoy / Gateway API、KV-cache locality 与 priority 路由推理请求；集中数据面、API 演进和 workload 依赖收益须实测。 | [GitHub](https://github.com/llm-d/llm-d-router) |
| `DeepGEMM` | 面向 SM90 / SM100 的 FP8 / FP4 / BF16 GEMM、MQA 与 Mega MoE DeepJIT kernel 库；硬件、数值、JIT 供应链、benchmark 和版本漂移须固定复测。 | [GitHub](https://github.com/deepseek-ai/DeepGEMM) |
| `brewery-ai` | 引导数据、模型选择、SSH GPU、CPT / SFT / DPO、评测与发布的微调 Agent；费用、远端权限、数据许可和自定义许可证须拆分治理。 | [GitHub](https://github.com/empero-org/brewery-ai) |
| `ds4` | 为少数 DeepSeek / GLM / Qwen 模型定向优化的 Metal / CUDA / ROCm 原生推理引擎；beta、硬件外推、浮动 commit 和独立权重许可须审计。 | [GitHub](https://github.com/antirez/ds4) |
| `semantic-router` | vLLM 的可编程 Mixture-of-Models signal / decision / route 层；路由正确、交付、答案质量、cache / replay 与管理面须分开验收。 | [GitHub](https://github.com/vllm-project/semantic-router) |
| `ninfer` | 为单张 RTX 5090 与少数 Qwen checkpoint 窄优化的 C++ / CUDA runtime；作者 benchmark、artifact provenance、无 tag 与服务暴露须治理。 | [GitHub](https://github.com/Neroued/ninfer) |
| `CLIProxyAPI` | 将多 provider CLI / OAuth 账号统一成 OpenAI、Gemini、Claude 兼容 API；默认网络监听、TLS、集中 token、协议语义和订阅条款须治理。 | [GitHub](https://github.com/router-for-me/CLIProxyAPI) |
| `gallery` | Google AI Edge 的多端本地模型试用 / benchmark、skills 与 mobile actions 应用；模型许可、设备差异、网络工具和动作权限须分开验证。 | [GitHub](https://github.com/google-ai-edge/gallery) |
| `InferenceX` | 持续追踪 e2e serving、collective、operator、power 与 AgentX workload 的开放推理研究平台；作者 dashboard 与 benchmark 须按自身负载复跑。 | [GitHub](https://github.com/SemiAnalysisAI/InferenceX) |
| `TensorFold` | 为指定模型族提供 Apple Silicon MLX / NVIDIA CUDA serving、draft verification 与 OpenAI-compatible API；实验 kernel、checkpoint 许可和 benchmark 须复核。 | [GitHub](https://github.com/ashhart/TensorFold) |
| `nobodywho` | 用 Rust core、llama.cpp 与 ONNX Runtime 向 Python / Kotlin / Swift / RN / Flutter / Godot 暴露本地多模态推理；binding、模型与设备矩阵须固定。 | [GitHub](https://github.com/nobodywho-ooo/nobodywho) |
| `Model-Optimizer` | NVIDIA 的量化、QAT、剪枝、蒸馏、speculative decoding 与多 backend export 工具库；性能、质量回归、版本和第三方许可须固定实测。 | [GitHub](https://github.com/NVIDIA/Model-Optimizer) |
| `Atomic-Chat` | 将 llama.cpp / MLX 等本地推理统一为桌面应用和 OpenAI-compatible endpoint；cloud / MCP / LAN 数据边界、模型许可和版本漂移须实测。 | [GitHub](https://github.com/AtomicBot-ai/Atomic-Chat) |
| `new-api` | 统一 OpenAI / Responses / Anthropic / Gemini 协议、路由、认证、配额与计费的自托管 AI gateway；协议转换和集中密钥须回归审计。 | [GitHub](https://github.com/QuantumNous/new-api) |
| `awesome-free-llm-apis` | 汇总带免费层的 LLM provider、model、context 与 quota；“permanent free”、协议兼容、数据使用和限额必须回到官方条款复核。 | [GitHub](https://github.com/mnfst/awesome-free-llm-apis) |
| `higgsfield` | 将 GPU 调度、ZeRO-3 / FSDP、实验队列和 GitHub 部署接成训练框架；release / manifest 时差与高权限节点安装须先处理。 | [GitHub](https://github.com/higgsfield-ai/higgsfield) |
| `router` | Weave 的 Anthropic / OpenAI / Gemini 兼容 action-level 模型路由器；hosted / self-hosted 数据流、费用口径、公开 benchmark 与 ELv2 须分别审查。 | [GitHub](https://github.com/weave-os/router) |
| `gpt-load` | 集中管理多 provider、API/OAuth 凭据、协议、路由和用量的自托管网关；2.0 RC 不可原地迁移 1.x，集中密钥面须治理。 | [GitHub](https://github.com/tbphp/gpt-load) |
| `OmniRoute` | 统一多 provider、quota、自动回退、compression 与 MCP/A2A 的本地 AI gateway；免费额度、模型语义、数据去向和高权限扩展须独立验证。 | [GitHub](https://github.com/diegosouzapw/OmniRoute) |
| `colibri` | 用纯 C runtime 在 VRAM/RAM/NVMe 间按需流式加载 MoE experts；超大模型“能加载”不能写成消费级实时 serving，benchmark 依赖硬件和缓存。 | [GitHub](https://github.com/JustVugg/colibri) |
| `agentic-api` | vLLM 前方的 Rust stateful Responses/tool gateway；production storage / observability 尚在 roadmap，协议兼容不代表模型语义等价。 | [GitHub](https://github.com/vllm-project/agentic-api) |
| `experiential` | 统一 hosted/BYOK/local 模型、身份、预算与 trace-driven router 的开源网关；集中 keys/traces/费用和默认 telemetry 须审计。 | [GitHub](https://github.com/experientiallabs/experiential) |
| `miles` | 用 SGLang rollout、Megatron-LM / FSDP2、MoE routing replay 与低精度训练组织大规模 agent / VLM 后训练；性能和稳定性须固定集群复现。 | [GitHub](https://github.com/radixark/miles) |
| `magnitude` | GPU / RAM / SSD 分层推理；0.3.20 与主线修复、gateway、更新 pin 和网络权限须分别核。 | [GitHub](https://github.com/magnitudedev/magnitude) / [解读](./projects/magnitude/README.md) |
| `Personal-AI-Router` | NVIDIA PAIR 在局域网多节点间路由独立 Ollama/LM Studio 请求；不合并 VRAM，PIN、telemetry 与本地 API 仍需治理。 | [GitHub](https://github.com/NVIDIA/Personal-AI-Router) |
| `deep-swe` | 用 113 个长时程原始工程任务、隔离 verifier 和 trajectory 评测 coding agents；公开榜单仍需污染、版本、成本和人工质量审计。 | [GitHub](https://github.com/datacurve-ai/deep-swe) |
| `sie` | 为 agents 统一服务 embedding、rerank、抽取与生成等任务模型的自托管推理引擎；模型目录与 MTEB 信息不能替代私有任务验证。 | [GitHub](https://github.com/superlinked/sie) |
| `ODS` | 将本地推理、Web UI、工作流、RAG、语音和图像服务组织成可安装/运维的私有 AI 栈；安装脚本、端口、网络出口和升级恢复须审计。 | [GitHub](https://github.com/Osmantic/ODS) |
| `Soup` | 用单份 YAML 组织 LoRA/QLoRA、数据、评测与交付的消费级硬件微调 CLI；低显存演示须以固定模型和硬件独立复现。 | [GitHub](https://github.com/MakazhanAlpamys/Soup) |
| `microduck_rl` | 面向 Microduck 双足机器人的 RL、执行器/齿隙建模、ONNX 导出与 sim2real 环境；真机须在保护架、限幅和急停下验证。 | [GitHub](https://github.com/pollen-robotics/microduck_rl) |
| `Megatron-LM` | NVIDIA 的 GPU 优化 Transformer 大规模训练库，覆盖 TP/PP/DP/EP/CP、混合精度、MoE、checkpoint 与推理；规模、性能和许可证须按固定环境独立核验。 | [GitHub](https://github.com/NVIDIA/Megatron-LM) |
| `freellmapi` | 本地优先的单用户 LLM 统一路由器，提供多 provider 兼容端点、限额跟踪、健康检查和自动回退；免费额度、ToS、数据代理与无 SLA 边界须独立核验。 | [GitHub](https://github.com/tashfeenahmed/freellmapi) |
| `cutlass` | NVIDIA 的 CUDA 高性能 GEMM、CuTe 和 CuTe DSL 抽象库；适合构建/调优训练与推理 kernel，性能与兼容性依赖 GPU、CUDA、形状和编译选项。 | [GitHub](https://github.com/NVIDIA/cutlass) |
| `transformers` | Hugging Face 的文本、视觉、音频、视频和多模态模型定义与训练/推理框架；模型代码、权重、数据和 benchmark 仍需逐项审计。 | [GitHub](https://github.com/huggingface/transformers) |
| `fiftyone` | 面向视觉数据集和模型质量的可视化、标注、清洗、评估与错误分析工具；数据隐私、标签 schema 和评测切分须独立治理。 | [GitHub](https://github.com/voxel51/fiftyone) |
| `marin` | 记录数据、训练、评测和失败过程的 foundation model 研究框架，支持从 CPU 教程到 GPU/TPU 实验；复现性和数据许可仍需独立核验。 | [GitHub](https://github.com/marin-community/marin) |
| `aura` | 用硬件探测、预算规划和 OS 级约束协调 Ollama/GGUF/llama.cpp 的低内存本地推理；实际内存边界与质量须独立复现。 | [GitHub](https://github.com/Grevix/aura) |
| `modelprint` | 在浏览器对 OpenAI 兼容端点跑 tokenizer、错误与响应形状探针；相似指纹只支持基础设施层面的推断。 | [GitHub](https://github.com/unclecode/modelprint) |
| `omlx` | Apple Silicon 本地 LLM 推理服务器与菜单栏管理工具，提供连续批处理、分层 KV cache 和 OpenAI 兼容 API。 | [GitHub](https://github.com/jundot/omlx) |
| `llmfit` | 用本机 RAM、CPU、GPU/VRAM 和 runtime 为本地 LLM 做适配与速度估计，并支持真实基准；估计须以实际模型、负载和质量任务复验。 | [GitHub](https://github.com/AlexsJones/llmfit) |
| `unsloth` | 本地运行、训练和部署模型的 Desktop/Studio/Core 工具栈；安装脚本、远程访问和 agent 工具权限均需独立审计。 | [GitHub](https://github.com/unslothai/unsloth) |
| `Switchyard` | NVIDIA NeMo 的预览期 LLM 路由/协议适配层；代理凭据、数据流、兼容性与路由回退需独立验证。 | [GitHub](https://github.com/NVIDIA-NeMo/Switchyard) |
| `Distillery` | 多 provider LLM API 网关，集中路由、代理凭据、配额、用量与可选脱敏/采集；提示词和日志仍需独立治理。 | [GitHub](https://github.com/TonicAI/distillery) |
| `ai-evals` | Rails 发布的早期 AI 模型评测入口；任务、数据与许可信息仍需审计，不能据此推导模型排名。 | [GitHub](https://github.com/rails/ai-evals) |
| `time-to-first-token` | 以一个可部署服务串起 LLM 推理、TTFT/成本观测、压测、量化和可复现 benchmark 的十周实践路线。 | [GitHub](https://github.com/patchy631/time-to-first-token) |
| `slopsource` | 持续发布可自托管 AI 应用替代实现的单仓库计划；功能与许可需逐项核验。 | [GitHub](https://github.com/micahc123/slopsource) |
| `open-free-router` | 聚合多个免费模型上游、按模型 ID 路由的本地代理和同步工具。 | [GitHub](https://github.com/NoelJudeNoel/open-free-router) |
| `deltafin` | 在 Apple Silicon 上以按需 MoE expert 缓存探索运行 Kimi K3 的本地推理实验。 | [GitHub](https://github.com/gavamedia/deltafin) |
| `jaxotron` | 用 JAX/Equinox 展示数据、全分片、张量 3D 并行的极简 LLM 训练器。 | [GitHub](https://github.com/rishiraj/jaxotron) |
| `llama.cpp` | 本地推理生态的标志性项目。 | [GitHub](https://github.com/ggml-org/llama.cpp) |
| `vllm` | 高性能推理服务框架。 | [GitHub](https://github.com/vllm-project/vllm) |
| `LocalAI` | 本地优先的开源 AI 引擎，兼容 OpenAI / Anthropic API。 | [GitHub](https://github.com/mudler/LocalAI) |
| `ollama` | 当前最主流的本地模型运行底座之一，承担拉取、运行与统一接口暴露。 | [GitHub](https://github.com/ollama/ollama) |
| `sglang` | 面向大模型与多模态模型的高性能 serving 基础设施。 | [GitHub](https://github.com/sgl-project/sglang) |
| `gemini-cli` | Google 的 CLI 入口项目，兼具模型调用与开发体验属性。 | [GitHub](https://github.com/google-gemini/gemini-cli) |
| `FastChat` | 老牌 LLM 训练、服务与评测底座，连接 Chatbot Arena 与多模型 API 路线。 | [GitHub](https://github.com/lm-sys/FastChat) |
| `BitNet` | 微软系低比特模型路线代表项目。 | [GitHub](https://github.com/microsoft/BitNet) |
| `TabPFN` | 表格机器学习方向的高热项目。 | [GitHub](https://github.com/PriorLabs/TabPFN) |
| `timesfm` | Google 的时间序列基础模型。 | [GitHub](https://github.com/google-research/timesfm) |
| `train-llm-from-scratch` | 从零训练 LLM 的学习型项目。 | [GitHub](https://github.com/FareedKhan-dev/train-llm-from-scratch) |
| `minimind` | 小型 LLM 分阶段训练；两小时 SFT 口径、warmup、恢复状态、数据许可与服务边界须核。 | [GitHub](https://github.com/jingyaogong/minimind) / [解读](./projects/minimind/README.md) |
| `text-generation-webui` | 本地模型工作台，兼顾 UI、多后端和 OpenAI-compatible API。 | [GitHub](https://github.com/oobabooga/text-generation-webui) |
| `llamafile` | 把本地大模型打包成单文件可执行体的分发方案。 | [GitHub](https://github.com/Mozilla-Ocho/llamafile) |
| `GLM-5` | 智谱 / Z.ai 面向长时程 agentic engineering 的开源大模型系列。 | [GitHub](https://github.com/zai-org/GLM-5) |
| `Rapid-MLX` | 面向 Apple Silicon 的本地 AI 推理引擎，主打 OpenAI-compatible 接口与 agent 工具调用。 | [GitHub](https://github.com/raullenchai/Rapid-MLX) |
| `AgentsMeetRL` | 聚焦用强化学习训练 LLM agents 的项目索引与 Claude Code skill，覆盖奖励、环境、工具调用和 GUI agent。 | [GitHub](https://github.com/thinkwee/AgentsMeetRL) |
| `local-llm` | 本地运行高端 LLM 的硬件、GPU 互联、vLLM runner 和语音转文字实践记录。 | [GitHub](https://github.com/jamesob/local-llm) |
| `Talos` | 将本机 Ollama / GPU 作为 Talos network worker，接收开放模型推理任务并回传在线与使用状态。 | [GitHub](https://github.com/jmerelnyc/Talos) |
| `Hy3` | 腾讯混元 295B MoE / 21B active 开放权重模型，强调 256K 上下文、工具调用和 agentic 任务能力。 | [GitHub](https://github.com/Tencent-Hunyuan/Hy3) |
| `coreai-models` | Apple 的 Core AI 模型导出、Python primitives、Swift runtime utilities 和 agent skills 仓库。 | [GitHub](https://github.com/apple/coreai-models) |
| `auto` | 记录并编译 LLM agent 重复行为为受能力约束的 WASM fast path，探索 agent 成本和安全边界。 | [GitHub](https://github.com/RightNow-AI/auto) |
| `conversation-steganography` | LLM 隐写 proof of concept，把加密消息伪装成普通聊天文本，双重用途风险高。 | [GitHub](https://github.com/nethical6/conversation-steganography) |
| `nativ` | Apple Silicon 本地 AI 工作台，用 SwiftUI 封装 MLX 模型服务、性能监控和兼容 API。 | [GitHub](https://github.com/Blaizzy/nativ) |
| `needle` | 面向端侧受约束工具调用和结构化抽取的小模型；schema 约束不能替代工具权限、参数校验或人工确认。 | [GitHub](https://github.com/cactus-compute/needle) |

### AI 学习与教育资源

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| `ai-engineering-from-scratch` | 小实现、tutor 与分阶段 grader；环境、SGLang 混合版本、skip 和教学安全边界须核。 | [GitHub](https://github.com/rohitg00/ai-engineering-from-scratch) / [解读](./projects/ai-engineering-from-scratch/README.md) |
| `LLMs-from-scratch` | PyTorch 实现 GPT、预训练及微调；环境路径、教学评价分母、权重恢复和书 / 图许可须分别核。 | [GitHub](https://github.com/rasbt/LLMs-from-scratch) / [解读](./projects/LLMs-from-scratch/README.md) |
| `Python-100-Days` | Python / 数据分析与经典 ML 中文课程；环境版本、Titanic 预处理与评价及内容授权须核。 | [GitHub](https://github.com/jackfrued/Python-100-Days) / [解读](./projects/Python-100-Days/README.md) |
| `google-research` | 多论文研究代码集合；按目录固定环境 / 数据，局部 checkpoint 补丁不代表全仓恢复保证。 | [GitHub](https://github.com/google-research/google-research) / [解读](./projects/google-research/README.md) |
| `ml-course-hse` | HSE 机器学习讲义、研讨课与作业；学期入口、待实现骨架、校准路径、独立评价与授权须核。 | [GitHub](https://github.com/esokolov/ml-course-hse) / [解读](./projects/ml-course-hse/README.md) |
| `zero-to-mastery-ml` | 从表格建模到视觉迁移学习；材料版本、环境重跑、独立评估和未见通用许可须核。 | [GitHub](https://github.com/mrdbourke/zero-to-mastery-ml) / [解读](./projects/zero-to-mastery-ml/README.md) |
| `undercover` | 虚构理赔业务的 Agent 工程课程；main 骨架 / 课末分支、审核恢复、云费用和缺失许可须分别核。 | [GitHub](https://github.com/ed-donner/undercover) / [解读](./projects/undercover/README.md) |
| `pytorch-deep-learning` | 从张量到 FoodVision / 论文复现 / 部署的课程；旧环境、batch 指标、独立测试和状态恢复须核。 | [GitHub](https://github.com/mrdbourke/pytorch-deep-learning) / [解读](./projects/pytorch-deep-learning/README.md) |
| `llm-universe` | 中文个人知识库 / RAG 课程；PDF 与源码版本、云 API 数据出口、Hit@K 和缺失许可须核。 | [GitHub](https://github.com/datawhalechina/llm-universe) / [解读](./projects/llm-universe/README.md) |
| `GenAI_Agents` | Agent 模式与 notebook 教程；离线 fixtures、真实云端草稿 / 审批和自定义非商业许可需分开。 | [GitHub](https://github.com/NirDiamant/GenAI_Agents) / [解读](./projects/GenAI_Agents/README.md) |
| `ai-agent-handbook` | 阿里云企业 Agent 工程手册与浏览器练习；Harness、仿真、黄金集及特定问卷样本须区分证据范围。 | [GitHub](https://github.com/aliyun/ai-agent-handbook) / [解读](./projects/ai-agent-handbook/README.md) |
| `ai-infra-book` | 从硬件约束推导 AI 系统的中文初稿与配套计算；逻辑载荷、共享设备实测和历史实验状态分开。 | [GitHub](https://github.com/bojieli/ai-infra-book) / [解读](./projects/ai-infra-book/README.md) |
| `llm-zoomcamp` | DataTalks.Club 的 RAG / Agent 课程；当期入口、Python 版本、合成评估和证书条件分别核。 | [GitHub](https://github.com/DataTalksClub/llm-zoomcamp) / [解读](./projects/llm-zoomcamp/README.md) |
| `nn-zero-to-hero` | 从 micrograd 手写反传到 GPT / tokenizer 的代码课程；视频、七个 notebook 与逐课环境分开核。 | [GitHub](https://github.com/karpathy/nn-zero-to-hero) / [解读](./projects/nn-zero-to-hero/README.md) |
| `ai-engineering-hub` | 按难度组织的 RAG / Agent 教程集合；单目录锁依赖、外部服务和独立评估须补齐。 | [GitHub](https://github.com/patchy631/ai-engineering-hub) / [解读](./projects/ai-engineering-hub/README.md) |
| `prompt-eng-interactive-tutorial` | Anthropic 九章提示词练习；旧模型、key 持久变量及分目录许可须处理。 | [GitHub](https://github.com/anthropics/prompt-eng-interactive-tutorial) / [解读](./projects/prompt-eng-interactive-tutorial/README.md) |
| `DeepTutor` | 知识、练习与长期学习的 Agent 工作区；全局记忆、代码执行后端和教学效果须分别验证。 | [GitHub](https://github.com/HKUDS/DeepTutor) / [解读](./projects/DeepTutor/README.md) |
| `micrograd` | 以标量计算图教授反向传播；梯度累加与教学 / 生产性能范围需明确。 | [GitHub](https://github.com/karpathy/micrograd) / [解读](./projects/micrograd/README.md) |
| `diy-llm` | CS336 方向中文课程与六类作业；模拟训练数据、作业年份 / 评测集差异、GPU 与分层许可须核。 | [GitHub](https://github.com/datawhalechina/diy-llm) / [解读](./projects/diy-llm/README.md) |
| `happy-llm` | 中文大模型原理与实践教程；按章隔离依赖，远端 RL 费用和代码执行须核。 | [GitHub](https://github.com/datawhalechina/happy-llm) / [解读](./projects/happy-llm/README.md) |
| `courses` | Anthropic 五条 notebook 课程；示例模型年代、API 费用与 CC 非商业许可须核。 | [GitHub](https://github.com/anthropics/courses) / [解读](./projects/courses/README.md) |
| `udlbook` | Simon J.D. Prince 教材配套站、notebooks 与 slides；正文 CC BY-NC-ND 和 notebooks MIT 分层使用。 | [GitHub](https://github.com/udlbook/udlbook) / [解读](./projects/udlbook/README.md) |
| `os-taxonomy` | 基础教育微主题与前置知识图谱；Agent 教学建议、缺覆盖及数据库 / 正文 / 标准多层许可需分开。 | [GitHub](https://github.com/withmarbleapp/os-taxonomy) / [解读](./projects/os-taxonomy/README.md) |
| `generative-ai-for-beginners` | 21 节生成式 AI 课程与 Python / TypeScript 实践；provider 迁移、依赖、费用和翻译需逐课复核。 | [GitHub](https://github.com/microsoft/generative-ai-for-beginners) / [解读](./projects/generative-ai-for-beginners/README.md) |
| `llm-course` | LLM 基础 / 训练 / 应用三路线与 notebook 入口；外链环境、模型条款和云成本需逐项复现。 | [GitHub](https://github.com/mlabonne/llm-course) / [解读](./projects/llm-course/README.md) |
| `claude-quickstarts` | Anthropic 应用参考集；知识 Wiki 的来源 / 并发完整性、日报状态、桌面权限和成本分别评估。 | [GitHub](https://github.com/anthropics/claude-quickstarts) / [解读](./projects/claude-quickstarts/README.md) |
| `Hands-On-Large-Language-Models` | 12 章 LLM 实验骨架；旧依赖复现、现代 API 迁移和云调用费用需分别评估。 | [GitHub](https://github.com/HandsOnLLM/Hands-On-Large-Language-Models) / [解读](./projects/Hands-On-Large-Language-Models/README.md) |
| `agents-towards-production` | 覆盖工具、RAG、memory、部署、安全、观测与评测的可运行 Agent 教程集；逐目录依赖、赞助内容和自定义非商业许可须核验。 | [GitHub](https://github.com/NirDiamant/agents-towards-production) |
| `cs249r_book` | Harvard ML systems 四卷课程仓库，连接书稿、labs、TinyTorch、硬件与模拟；preview / in-development 状态和 CC BY-NC-SA 4.0 须明确。 | [GitHub](https://github.com/harvard-edge/cs249r_book) |
| `modern-software-dev-assignments` | Stanford CS146S 八周 AI 软件开发作业，覆盖 prompting、MCP、Agent、Semgrep、AI review 与多 stack build；年份、依赖和无 LICENSE 须复核。 | [GitHub](https://github.com/mihail911/modern-software-dev-assignments) |
| `dictionary-of-ai-coding` | 将 model、context、tool、handoff、memory 和工作模式整理为通俗词典；术语漂移、来源与无 LICENSE 再利用边界须复核。 | [GitHub](https://github.com/mattpocock/dictionary-of-ai-coding) |
| `all-agentic-architectures` | 用统一 Python contract 与 notebooks 实现 35 种 agent pattern；17-task 自报 benchmark 适合作为 A/B 起点，不是生产可靠性证明。 | [GitHub](https://github.com/FareedKhan-dev/all-agentic-architectures) |
| `dive-into-llms` | 中文大模型课件、教程与 notebook，覆盖微调、知识编辑、多模态、GUI agent 和安全；依赖时效与缺失根许可证须核验。 | [GitHub](https://github.com/Lordog/dive-into-llms) |
| `Hands-On-AI-Engineering` | 覆盖 agent、OCR、音频、多模态、RAG 和微调的实践样例库；“production-ready”须逐项目验证，README 的 MIT 声明缺少根目录 LICENSE 支撑。 | [GitHub](https://github.com/Sumanth077/Hands-On-AI-Engineering) |
| `agent_tutorial` | 中文八章智能体教程，按模型调用、RAG、工具、记忆、harness 与协作递进；生产级安全、评测和依赖仍须逐章补齐。 | [GitHub](https://github.com/gitzyong812/agent_tutorial) |
| `ai-agent-book` | 覆盖上下文、工具、评估、后训练与协作的开源 AI Agent 书稿，配有 10 章和 103 个实验入口。 | [GitHub](https://github.com/bojieli/ai-agent-book) |
| `AI-For-Beginners` | Microsoft 的 12 周、24 课 AI 入门课程，覆盖经典 AI、深度学习、视觉、NLP、多智能体与伦理；课程时效与外部依赖须另行复核。 | [GitHub](https://github.com/microsoft/AI-For-Beginners) |
| `OpenMAIC` | 清华 THU-MAIC 的多智能体互动课堂平台，把主题/材料生成课程、幻灯片、测验、交互场景和课堂讨论；教育效果、材料、模型和导出结果须独立审核。 | [GitHub](https://github.com/THU-MAIC/OpenMAIC) |
| `rag-from-scratch` | LangChain 五份历史 Notebook 拆解 RAG；依赖、远端 tracing、引用质量和根许可缺口须先核对。 | [GitHub](https://github.com/langchain-ai/rag-from-scratch) / [解读](./projects/rag-from-scratch/README.md) |

### 办公、商业与行业应用

| 项目 | 简介 | 链接 |
| --- | --- | --- |
| `avoid-ai-writing` | 英文写作规则、检测和保留校验；语料年代、作者归因、语言适用性及最终事实须分别核。 | [GitHub](https://github.com/conorbronsdon/avoid-ai-writing) / [解读](./projects/avoid-ai-writing/README.md) |
| `open-seo-mcp-claude-skills` | 八类SEO / GEO技能与Ryze托管MCP；离线导出、套餐 / 账户权限、用户级安装和AI引荐口径分别核。 | [GitHub](https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills) / [解读](./projects/open-seo-mcp-claude-skills/README.md) |
| `mimik` | 本地操作录制与步骤指南；扩展 / 桌面发行、脱敏覆盖、可选AI出口及导出 / 回放须分别核。 | [GitHub](https://github.com/westpoint-io/mimik) / [解读](./projects/mimik/README.md) |
| `dossier` | 自托管履历、定制简历与申请台账；草稿 / 真实发送、MCP写权限、数据出口和恢复须分别核。 | [GitHub](https://github.com/AienTech/dossier) / [解读](./projects/dossier/README.md) |
| `AiToEarn` | 内容生成与多渠道发布；OAuth / API Key、自动登录、Relay、镜像和费用须分别核。 | [GitHub](https://github.com/yikart/AiToEarn) / [解读](./projects/AiToEarn/README.md) |
| `rusty-teams` | 非官方原生Teams客户端与可选MCP；默认审核 / 限时直接发送、会话数据和分渠道修复须分别核。 | [GitHub](https://github.com/danieldaeschle/rusty-teams) / [解读](./projects/rusty-teams/README.md) |
| `sf-skills` | Salesforce 官方技能与开发插件库；库 / 插件版本、Codex hooks、真实 org 批准与 telemetry 出口须分别核。 | [GitHub](https://github.com/forcedotcom/sf-skills) / [解读](./projects/sf-skills/README.md) |
| `artex-global` | ARTEX 多语言派生版与防御检测资料；隔离范围、检测有效性和主线 / 发行更新源差异须核。 | [GitHub](https://github.com/jiwoochris/artex-global) / [解读](./projects/artex-global/README.md) |
| `AFFiNE` | 文档 / 白板 / 数据库与 AI 工作区；稳定 / canary、0.27 迁移、BYOK 出口和分层许可须核。 | [GitHub](https://github.com/toeverything/AFFiNE) / [解读](./projects/AFFiNE/README.md) |
| `mailflare` | 邮件、日历、Drive 与 AI / MCP 工作区；发送与日历审批、普通队列 / 自动草稿恢复及版本漂移须分别核。 | [GitHub](https://github.com/hieunc229/mailflare) / [解读](./projects/mailflare/README.md) |
| `intrinsic-core` | 工业机器人本地感知 / 规划 / 控制栈；主机改动、平台组合、模型许可与实机验收须分别核。 | [GitHub](https://github.com/intrinsic-ai/intrinsic-core) / [解读](./projects/intrinsic-core/README.md) |
| `sellbird` | Agent 内的外联与审批流程；MCP / pane / user 权限、未发行收件修复、外部发送与托管产品须分别核。 | [GitHub](https://github.com/ethanplusai/sellbird) / [解读](./projects/sellbird/README.md) |
| `agenticos` | 自托管团队 Agent、RAG、工具与治理平台；沙箱网络、共享授权、并发预算和数据出口须分别验证。 | [GitHub](https://github.com/vstorm-co/agenticos) / [解读](./projects/agenticos/README.md) |
| `paper-orchestra` | 多 Agent 论文写作与 LaTeX 管线；引文分母、输出清理、远端模型与生成代码执行须核。 | [GitHub](https://github.com/google-research/paper-orchestra) / [解读](./projects/paper-orchestra/README.md) |
| `claude-trading-skills` | 交易研究、风险与复盘技能流程；YAML 关卡、行情 / 账户权限、开发包和维护自动化边界须核。 | [GitHub](https://github.com/tradermonty/claude-trading-skills) / [解读](./projects/claude-trading-skills/README.md) |
| `sure` | 带可选 AI 的个人财务账本；聊天 / 分类双流水线、MCP 写权限、数据出口与完整恢复分别核。 | [GitHub](https://github.com/we-promise/sure) / [解读](./projects/sure/README.md) |
| `ohmygame` | Pi 驱动的游戏设计、素材与试玩工作台；原生插件权限、CLI 默认模式和发布质量须分别审。 | [GitHub](https://github.com/WhiteTowerAI/ohmygame) / [解读](./projects/ohmygame/README.md) |
| `CompanyOS` | Kortix 团队 agent 运行平台；worker 自合并、secret 共享、云成本与 ELv2 / 白标条款须核。 | [GitHub](https://github.com/kortix-ai/CompanyOS) / [解读](./projects/CompanyOS/README.md) |
| `GeoLibre` | 本地 GIS 与 AI / MCP 操作平台；坐标数值、数据出口、分享与部署策略分别核。 | [GitHub](https://github.com/opengeos/GeoLibre) / [解读](./projects/GeoLibre/README.md) |
| `niubigeo` | 自托管品牌 AI 回答与竞品观测；原始证据、成功分母、独立采样、费用和镜像身份分别核。 | [GitHub](https://github.com/Albert-Weasker/niubigeo) / [解读](./projects/niubigeo/README.md) |
| `ai-goofish-monitor` | 闲鱼多任务采集、关键词 / AI 筛选和通知；前端登录不代表 API 鉴权，SQLite / 镜像升级须核对。 | [GitHub](https://github.com/Usagi-org/ai-goofish-monitor) / [解读](./projects/ai-goofish-monitor/README.md) |
| `Kronos` | K 线离散 token 与自回归预测模型；切分交叠、样本窗口及扣费策略评估需独立核。 | [GitHub](https://github.com/shiyu-coder/Kronos) / [解读](./projects/Kronos/README.md) |
| `anarlog` | 本地优先会议笔记；转写 / 摘要双模型与统计、同步、connectors 独立配置。 | [GitHub](https://github.com/fastrepl/anarlog) / [解读](./projects/anarlog/README.md) |
| `Orkas` | Commander 协调专业 Agent 与本地 CLI，交付文档 / 视频等；云出口、后台学习和逐任务授权须核。 | [GitHub](https://github.com/Orkas-AI/Orkas) / [解读](./projects/Orkas/README.md) |
| `AiSOC` | 安全遥测检测、Agent 调查与证据账本；合成回放、真实准确率和响应权限分开验收。 | [GitHub](https://github.com/beenuar/AiSOC) / [解读](./projects/AiSOC/README.md) |
| `n8n` | 可视化 AI / 业务工作流；Sustainable Use / Enterprise、默认遥测与外部动作须治理。 | [GitHub](https://github.com/n8n-io/n8n) / [解读](./projects/n8n/README.md) |
| `call.md` | 会议实时转写、MCP 与会后工作流；VideoDB 云处理、可写工具及许可文本缺口须核。 | [GitHub](https://github.com/video-db/call.md) / [解读](./projects/call.md/README.md) |
| `postiz-app` | Agent / API 驱动的多平台社媒排程；OAuth 审批、token 保存、示例部署与真实发布权限须核。 | [GitHub](https://github.com/gitroomhq/postiz-app) / [解读](./projects/postiz-app/README.md) |
| `SenseNova-Skills` | 按 Agent Skills 格式组织办公、研究、PPT 与图像工作流；模型费用、环境写入、PPT 编辑性及事实来源须独立验收。 | [GitHub](https://github.com/OpenSenseNova/SenseNova-Skills) / [解读](./projects/SenseNova-Skills/README.md) |
| `genoffice` | 本地 Office 编辑器与 Agent CLI，支持真实文档格式；默认统计、云 AI 和格式往返须分别验收。 | [GitHub](https://github.com/genspark-ai/genoffice) / [解读](./projects/genoffice/README.md) |
| `Biscotti` | macOS 本地会议录音、分说话人转写和摘要；MCP 默认关闭但启用后本机应用可读，许可含竞争限制。 | [GitHub](https://github.com/scosman/Biscotti) / [解读](./projects/Biscotti/README.md) |
| `crm` | 单租户 Agent CRM，用队列、预算与证据写入管理客户记录；空白字段自动填充及沙箱 / 遥测边界需核。 | [GitHub](https://github.com/trycompai/crm) / [解读](./projects/crm/README.md) |
| `itsaplan` | 自托管任务系统，人和 Agent 共用看板；外部 CLI 审批模式、默认遥测及主体 / runner 许可不同。 | [GitHub](https://github.com/croffasia/itsaplan) / [解读](./projects/itsaplan/README.md) |
| `cli` | gws 动态生成 Workspace CLI 与 skills；非正式支持产品，OAuth scope、凭据继承和写入需验权。 | [GitHub](https://github.com/googleworkspace/cli) / [解读](./projects/cli/README.md) |
| `social-media-research-skills` | 用账号内中位数基线识别异常表现；依赖第三方 API，不提供免费、完整或私有社媒访问保证。 | [GitHub](https://github.com/ScrapeCreators/social-media-research-skills) / [解读](./projects/social-media-research-skills/README.md) |
| `slashdocs` | 让 Agent 发布可版本化 HTML、供人评论并经 MCP 迭代；不可信 HTML 分域、dev secrets、分享与 service account 须生产化治理。 | [GitHub](https://github.com/razorpay/slashdocs) |
| `ai-native-callcenter` | 自托管 AI 呼叫中心，把实时语音 bot、FreeSWITCH queue、人工接管、CDR、transcript 与 recording 接成一条记录；录音、DTMF 与 backend 写入须合规治理。 | [GitHub](https://github.com/rasonyang/ai-native-callcenter) |
| `Product-Manager-Skills` | 将 77 个 PM 方法封装成 component / interactive / workflow skills；框架完整度不等于业务结论，CC BY-NC-SA 4.0 义务须审查。 | [GitHub](https://github.com/deanpeters/Product-Manager-Skills) |
| `FounderOS` | 将通信、漏斗、财务、内容、Agent 与知识图谱组织成个人公司控制面；开发默认 secret / 端口、connector 权限与外部写入须生产化治理。 | [GitHub](https://github.com/Bennettxai/FounderOS) |
| `OpenWA` | 自托管 WhatsApp 多 session API / dashboard / MCP，支持 session / chat scoped key；非官方协议、私聊、外发和 Docker 控制面风险很高。 | [GitHub](https://github.com/rmyndharis/OpenWA) |
| `nao` | 将数据、metadata、规则、工具与 SQL evaluation 组织成 analytics-agent context；指标口径、数据权限、模型出口和复合许可证须审计。 | [GitHub](https://github.com/getnao/nao) |
| `whatsapp-mcp` | 以 Go bridge、SQLite 与 Python MCP 读取 / 搜索真实 WhatsApp 并发送消息和媒体；注入、私聊外发、非官方协议和旧维护状态风险很高。 | [GitHub](https://github.com/lharries/whatsapp-mcp) |
| `atlassian-mcp-server` | Atlassian 官方托管 MCP 连接 Jira、Confluence、JSM、Bitbucket、Loom 与 Teamwork Graph；写权限、托管服务边界和 v1 / v2 漂移须治理。 | [GitHub](https://github.com/atlassian/atlassian-mcp-server) |
| `12306-mcp` | 把车站、余票、中转与经停查询封装为 MCP tools；第三方接口、动态数据、HTTP 网络面和“查询不等于购票”须显式保留。 | [GitHub](https://github.com/Joooook/12306-mcp) |
| `FounderOS-DEMO` | 带 seeded 数据、typed repository、connector status、Agent / knowledge contract 的单人公司控制台样板；demo UI 不等于真实业务自动化或生产治理。 | [GitHub](https://github.com/Bennettxai/FounderOS-DEMO) |
| `cloudflare-os` | 以 Gadget、Dynamic Worker、Gatekeeper 和 capability 组织企业 AI 工作区；Early Access、模拟审批、分享与绝对安全宣传须独立复测。 | [GitHub](https://github.com/cloudflare/cloudflare-os) |
| `user-scanner` | Email / username OSINT、cross-scan、breach intel 与 MCP 工具；个人数据、同名误判、递归范围和平台条款须严格控制。 | [GitHub](https://github.com/kaifcodec/user-scanner) |
| `ARTEX` | 自主渗透研究系统历史档案；2026-12-04 原 API 404，派生 artex-global 独立建档，不认定为官方迁移。 | [历史上游](https://github.com/Autumn-27/ARTEX) / [解读](./projects/ARTEX/README.md) |
| `opensre` | CI/CD 调查与修复 Agent；交互 / headless 审批、真实 push、排程和 prompt 日志须分别核。 | [GitHub](https://github.com/Tracer-Cloud/opensre) / [解读](./projects/opensre/README.md) |
| `mcp-server-excel` | 经 COM 让 Agent 操作真实 Excel、Power Query、DAX、VBA 与 Pivot；Windows-only，同用户 daemon、云功能和 telemetry 须逐项控制。 | [GitHub](https://github.com/sbroenne/mcp-server-excel) |
| `ARES` | 面向书面授权红队的 campaign、attack DAG、vault、scope 与报告平台；Python hook / Docker bridge 不是完整 egress 边界，内核隔离须实测。 | [GitHub](https://github.com/Mafifrizi/ARES) |
| `claude-seo` | 以 26 个 SEO skill、19 个 Agent、确定性脚本及可选外部 API 生成审计；效果、成本、客户数据和写操作须分层验证。 | [GitHub](https://github.com/AgriciDaniel/claude-seo) |
| `dbx` | 统一 100+ 数据库、AI SQL、CLI 与独立 MCP server 的 Rust / Tauri 客户端；真实写入、集中凭据、driver 差异和插件隔离须验证。 | [GitHub](https://github.com/t8y2/dbx) |
| `macro` | 把邮件、聊天、文档、任务、CRM、PR 与 nightly team memory 合并的 AGPL 团队工作区；派生记忆、模型出口和 Agent 写操作须治理。 | [GitHub](https://github.com/macro-inc/macro) |
| `follow-builders` | 把 X、YouTube 与博客内容汇入公共 feed，再由本地 Agent 生成 digest；来源策展、转录、中心服务、注入与交付渠道须治理。 | [GitHub](https://github.com/zarazhangrui/follow-builders) |
| `Pentest-Swarm-AI` | 用共享 blackboard、pheromone 和真实安全工具运行 offensive Agent swarm；alpha 级高危工具，只可在书面授权范围与隔离靶场中使用。 | [GitHub](https://github.com/Armur-Ai/Pentest-Swarm-AI) |
| `tick-stock-panel` | 自托管 A 股数据路由、因子、回测、监控与只读 AI 问答工作台；数据、样本外、版本和非投资建议边界须明确。 | [GitHub](https://github.com/shy3130/tick-stock-panel) |
| `laya` | 聚合邮件、聊天、issue、日历与 coding-agent workspace 的 local-first Action Card 控制面；连接器、自动 egress、n8n 与集中敏感数据须治理。 | [GitHub](https://github.com/aayushch/laya) |
| `univer` | Office SDK 1.5；开源 / 商业边界、Worker 迁移、原生导出额度及可编辑文件回读分别核。 | [GitHub](https://github.com/dream-num/univer) / [解读](./projects/univer/README.md) |
| `easyeda-agent` | 用 typed actions、Connector、写前守卫和写后回读让 Agent 操作 EasyEDA Pro；DRC 不等于实物电气、安规或制造验证。 | [GitHub](https://github.com/zhoushoujianwork/easyeda-agent) |
| `PanWatch` | 自托管多市场持仓、指标、TradingAgents、模拟盘与通知工作台；多 Agent 分析不是持牌投资建议或收益证明。 | [GitHub](https://github.com/TNT-Likely/PanWatch) |
| `OpenStock` | 股票观察、图表、提醒与可选 AI 邮件 / 新闻摘要应用；不是券商或投资顾问，行情可能延迟。 | [GitHub](https://github.com/Open-Dev-Society/OpenStock) |
| `chinese-novelist-skill` | 用问答、大纲、人物、持久计划和多 Agent 生成中文长篇；字数与自评不证明原创性、版权或文学质量。 | [GitHub](https://github.com/PenglongHuang/chinese-novelist-skill) |
| `power-platform-skills` | 微软官方 Power Platform Agent 插件市场，覆盖 Pages、Apps、MCP、Canvas 与 Automate；真实租户权限、自动更新和 telemetry 须治理。 | [GitHub](https://github.com/microsoft/power-platform-skills) |
| `SparkyFitness` | 自托管家庭健康/健身数据平台，带多源同步和 beta AI；采用非商业 source-available 许可，高敏感数据与医学边界须严格治理。 | [GitHub](https://github.com/CodeWithCJ/SparkyFitness) |
| `no-ai-slop` | 用 20 多类可点名模式审阅和最小改写 AI 腔；它不是作者身份、事实、原创或披露证明。 | [GitHub](https://github.com/petergyang/no-ai-slop) |
| `tradingview-mcp` | 通过 CDP 把 TradingView Desktop 图表、Pine、提醒和回放接入 MCP/CLI；高权限端口、行情时效、数据条款与人工 gate 须治理。 | [GitHub](https://github.com/tradesdontlie/tradingview-mcp) |
| `DeskcommCRM` | 自托管 WhatsApp AI 销售 CRM，将按租户 RAG、agent、人工接管、漏斗和自动化统一；个人数据、发送权限和 provider 出口须治理。 | [GitHub](https://github.com/melgarafael/DeskcommCRM) |
| `gods-eye-view` | 将航班、卫星、船舶、火点、摄像头等公开信号融合到 3D globe，并由 voice agent 操作；simulated/estimated 数据、聚合风险与第三方许可须核验。 | [GitHub](https://github.com/bilawalsidhu/gods-eye-view) |
| `CloddsBot` | 将 LLM 接到预测市场、交易所、DEX、钱包、杠杆和 token launch 的 AI 交易终端；真实资产操作必须默认关闭并外部审批。 | [GitHub](https://github.com/alsk1992/CloddsBot) |
| `lark-cli` | larksuite 官方 Lark / 飞书 CLI，以 200+ commands 和 26 skills 连接消息、文档、表格、日历与审批；OAuth scope 和 actor identity 必须最小化。 | [GitHub](https://github.com/larksuite/cli) |
| `notfair-plugin` | 45 个 SEO/GEO/广告/分析 skills 加 hosted OAuth MCP；行为 guardrail 不能替代账户 scope、预算限制、回读与人工审批。 | [GitHub](https://github.com/nowork-studio/notfair-plugin) |
| `claude-ads` | 覆盖 12 个广告平台的只读优先运营 skill，以证据覆盖、partial run 和 capability gate 约束账户变更；真实预算写入须沙箱复现和外部审批。 | [GitHub](https://github.com/AgriciDaniel/claude-ads) |
| `OpenBidKit_Yibiao` | Electron AI 标书工作台，覆盖解析、知识库、生成、查重和废标项检查；关键承诺、报价、签章、保密和 AGPL 义务须人工闭环。 | [GitHub](https://github.com/FB208/OpenBidKit_Yibiao) |
| `AutoHedge` | 将交易研究、量化、风险与执行拆成多 agent 流水线；真实钱包、收益、维护时效和监管边界须独立验证。 | [GitHub](https://github.com/The-Swarm-Corporation/AutoHedge) |
| `Konnect` | 通过 KiCAD 10 IPC、原子原理图写入、ERC/DRC 与制造导出辅助 PCB；beta 与检查通过不等于电气安全或可制造。 | [GitHub](https://github.com/mixelpixx/Konnect) |
| `MathModelAgent` | 数学建模、代码、图表、Typst 与验收的 skills / 桌面工作流；功能表与 TODO 状态不一致，且当前许可限制商业用途。 | [GitHub](https://github.com/jihe520/MathModelAgent) |
| `Sequoia-X` | 基于 baostock、SQLite 和规则策略的 A 股收盘后筛选系统；形态不是收益证据，README 的 MIT 声明与缺失 LICENSE 文件须复核。 | [GitHub](https://github.com/sngyai/Sequoia-X) |
| `geo-seo-claude` | 将 GEO / SEO、crawler、schema 与报告封装成 Claude Code skills；复合分数和营销数字不能证明 AI 搜索引用或转化。 | [GitHub](https://github.com/zubair-trabzada/geo-seo-claude) |
| `openresearch-cli` | 本地优先的科研 agent 工作区，用 worktree、实验树、commit archive 与多类计算后端保存运行谱系；上游已改名 OpenResearch，记录完整不等于科学结论成立。 | [GitHub](https://github.com/alphaXiv/OpenResearch) |
| `open-seo` | 将关键词、排名、链接、站点审计和 AI visibility 数据通过 Web、MCP 与 skills 提供给人和 agent；自托管仍依赖付费数据 API。 | [GitHub](https://github.com/every-app/open-seo) |
| `robin` | 通过 Tor、搜索/抓取模块和 LLM 组织暗网 OSINT 调查；仅限书面授权与合法范围，摘要不能替代证据复核。 | [GitHub](https://github.com/apurvsinghgautam/robin) |
| `OpenBB` | 面向分析师、量化人员和 AI agent 的金融数据集成层，统一连接 provider、Python、Workspace、Excel、MCP 与 REST；数据许可、金融风险和 AGPL 义务须分别审查。 | [GitHub](https://github.com/OpenBB-finance/OpenBB) |
| `patent-disclosure-skill` | 中文专利交底、专利解读、政策观察和审查答复辅助 skill，结合项目扫描、图示、Obsidian 与案例 RAG；法律判断、机密材料和查新证据必须人工核验。 | [GitHub](https://github.com/handsomestWei/patent-disclosure-skill) |
| `ai-job-search` | 在本机用 Claude Code 组织职位搜索、匹配、CV/求职信、面试和结果追踪；个人资料、职位站点条款与自动提交须人工控制。 | [GitHub](https://github.com/MadsLorentzen/ai-job-search) |
| `ToolJet` | 构建内部工具、工作流与 agent 的低代码平台；连接器、脚本、服务账号、行列级权限和 AGPL-3.0 义务须分别审计。 | [GitHub](https://github.com/ToolJet/ToolJet) |
| `ai-nuclear-spectroscopy` | 从公开核数据到 GCD 寿命估计的可审计人机协同参考流程；当前为合成数据 alpha，不能替代真实实验验证。 | [GitHub](https://github.com/JWP-p/ai-nuclear-spectroscopy) |
| `Lophius` | 语言模型研究工作台观察项；公开 README 尚无可复核安装/架构细节，AGPL-3.0 义务须按部署评估。 | [GitHub](https://github.com/p-e-w/lophius) |
| `Aetheris` | 面向学术研究流程的 Web/桌面 Agent，覆盖检索、写作、分析和子 agent；生成结论、引文与数据必须独立核验。 | [GitHub](https://github.com/shiqiaoshangxue/aetheris) |
| `open-kimi-ppt-skill` | 非官方 Kimi Slides 兼容 skill，生成可续改 PPTD 与 PPTX，并提供本地编辑器；协议兼容性与安装范围需核验。 | [GitHub](https://github.com/Binaryify/open-kimi-ppt-skill) |
| `qiaomu-seo` | 覆盖技术 SEO、迁移、流量诊断与 AI 搜索可见性边界的 agent skill。 | [GitHub](https://github.com/joeseesun/qiaomu-seo) |
| `InduSecAgent` | 将工业流程、PLC 点位与时序建为工业时空图，用于异常检测和溯源原型。 | [GitHub](https://github.com/yuhuangerdi/InduSecAgent) |
| `agent` | Talivia 的 MCP agent kit，协助将网站追踪、事件核验和支付归因接入代码项目。 | [GitHub](https://github.com/talivia-group/agent) |
| `ai-stock-pool` | 覆盖美股/A 股映射与产业链线索的 AI 行业股票池研究工具。 | [GitHub](https://github.com/yaoleifly/ai-stock-pool) |
| `geolook` | 本地自托管的 GEO 工作台，覆盖生成式引擎采样、诊断、工单与验收。 | [GitHub](https://github.com/bingqiang2021/geolook) |
| `dreampaper` | 本地模板驱动的科研图与学术幻灯片生成应用。 | [GitHub](https://github.com/dream-rec/dreampaper) |
| `Kition` | 将关联 Markdown、表格、浏览器研究、AI agent 与可视化自动化放入同一桌面工作区。 | [GitHub](https://github.com/KitionAI/kition) |
| `slide-meme-inserter` | Claude Code / Codex 共享的 HTML 演示文稿 skill，用明确叙事角色和审计流程插入梗图。 | [GitHub](https://github.com/amnotyoung/slide-meme-inserter) |
| `job-search-workflow` | 本地优先的 AI 辅助求职框架，覆盖职位分诊、材料起草、决策记录和申请追踪。 | [GitHub](https://github.com/rcnsnr/job-search-workflow) |
| `pm-skills` | 把 PM 方法论封装成 agent 可调用技能。 | [GitHub](https://github.com/phuryn/pm-skills) |
| `career-ops` | 面向求职、简历、职业运营的 AI 工作流项目。 | [GitHub](https://github.com/santifer/career-ops) |
| `financial-services` | Anthropic 的金融服务场景能力示例。 | [GitHub](https://github.com/anthropics/financial-services) |
| `financial-services-plugins` | 配套金融插件与行业工作流扩展。 | [GitHub](https://github.com/anthropics/financial-services-plugins) |
| `AI-Trader` | 交易与量化分析方向的 AI 项目。 | [GitHub](https://github.com/HKUDS/AI-Trader) |
| `TradingAgents` | 多代理交易研究与决策框架。 | [GitHub](https://github.com/TauricResearch/TradingAgents) |
| `Vibe-Trading` | 偏交易工作流的 agent 化项目。 | [GitHub](https://github.com/HKUDS/Vibe-Trading) |
| `presenton` | 开源 AI 演示文稿生成器。 | [GitHub](https://github.com/presenton/presenton) |
| `ppt-master` | 生成原生可编辑 PPTX 的 agent 工作流，强调真实办公交付物。 | [GitHub](https://github.com/hugohe3/ppt-master) |
| `daily_stock_analysis` | 用大模型驱动多市场股票分析、定时推送与 Web 工作台的行业应用型系统。 | [GitHub](https://github.com/ZhuLinsen/daily_stock_analysis) |
| `worldmonitor` | 面向全球情报与基础设施监测的 AI 工作台，强调多源新闻聚合与态势感知。 | [GitHub](https://github.com/koala73/worldmonitor) |
| `ai-berkshire` | 把价值投资研究拆成技能与多 Agent 流程的领域化投研框架。 | [GitHub](https://github.com/xbtlin/ai-berkshire) |
| `open-science` | 面向科研发现的开源 AI 工作台愿景项目，强调模型无关、本地可部署和可审计 provenance。 | [GitHub](https://github.com/aipoch/open-science) |
| `openscience` | Synthetic Sciences 的开源科研 AI workbench，把文献、代码、实验、科学数据库和报告写作接入同一浏览器工作区。 | [GitHub](https://github.com/synthetic-sciences/openscience) |
| `CSSwitch` | Claude Science 的第三方模型接入切换工具，用本地代理连接 DeepSeek、Qwen、GLM、Kimi 等端点。 | [GitHub](https://github.com/SuperJJ007/CSSwitch) |
| `meetily` | 隐私优先的本地 AI 会议助手，覆盖实时转写、说话人分离、Ollama 摘要和自托管会议记录。 | [GitHub](https://github.com/Zackriya-Solutions/meetily) |
| `Vibe-Research` | 个人 AI 投研看板，整合 A 股/美股/港股数据、资讯、持仓、研报和本地 AI 分析入口。 | [GitHub](https://github.com/simonlin1212/Vibe-Research) |
| `dashiAI-ppt-skill` | 中文 AI PPT skill，生成可浏览器编辑的 HTML deck，并导出 PDF / 可编辑 PPTX。 | [GitHub](https://github.com/chuspeeism/dashiAI-ppt-skill) |
| `GemType` | 开源 BYOK AI 写作助手和 Grammarly 替代品，覆盖浏览器扩展与 Word add-in。 | [GitHub](https://github.com/riponcm/GemType) |
| `moore-wechat-article-downloader` | 本地优先的微信公众号内容情报库，把文章、评论和互动数据沉淀成可搜索资料。 | [GitHub](https://github.com/Moore-developers/moore-wechat-article-downloader) |
| `cue` | 开源 macOS 悬浮 AI copilot，面向屏幕、会议和 BYOK 实时辅助场景。 | [GitHub](https://github.com/Blueturboguy07/cue) |
| `agent-pulse` | 证据驱动 AI 行业情报项目，把来源、事件、判断和刷新节奏分离。 | [GitHub](https://github.com/barretlee/agent-pulse) |
| `circuit-framework` | 面向 crypto paper trading 的多 agent 研究框架，用确定性风险门控约束交易提案。 | [GitHub](https://github.com/PengZhang64/circuit-framework) |

## 完整索引与每日热点

- 全量项目目录：[`projects/`](./projects/)
- 最近日报：
  - [`2026-12-26`](./daily/2026-12-26/ai-hotspots.md)
  - [`2026-12-25`](./daily/2026-12-25/ai-hotspots.md)
  - [`2026-12-24`](./daily/2026-12-24/ai-hotspots.md)
  - [`2026-12-23`](./daily/2026-12-23/ai-hotspots.md)
  - [`2026-12-22`](./daily/2026-12-22/ai-hotspots.md)
  - [`2026-12-21`](./daily/2026-12-21/ai-hotspots.md)
  - [`2026-12-20`](./daily/2026-12-20/ai-hotspots.md)
  - [`2026-12-19`](./daily/2026-12-19/ai-hotspots.md)
  - [`2026-12-18`](./daily/2026-12-18/ai-hotspots.md)
  - [`2026-12-17`](./daily/2026-12-17/ai-hotspots.md)
  - [`2026-12-16`](./daily/2026-12-16/ai-hotspots.md)
  - [`2026-12-15`](./daily/2026-12-15/ai-hotspots.md)
  - [`2026-12-14`](./daily/2026-12-14/ai-hotspots.md)
  - [`2026-12-13`](./daily/2026-12-13/ai-hotspots.md)
  - [`2026-12-12`](./daily/2026-12-12/ai-hotspots.md)
  - [`2026-12-11`](./daily/2026-12-11/ai-hotspots.md)
  - [`2026-12-10`](./daily/2026-12-10/ai-hotspots.md)
  - [`2026-12-09`](./daily/2026-12-09/ai-hotspots.md)
  - [`2026-12-08`](./daily/2026-12-08/ai-hotspots.md)
  - [`2026-12-07`](./daily/2026-12-07/ai-hotspots.md)
  - [`2026-12-06`](./daily/2026-12-06/ai-hotspots.md)
  - [`2026-12-05`](./daily/2026-12-05/ai-hotspots.md)
  - [`2026-12-04`](./daily/2026-12-04/ai-hotspots.md)
  - [`2026-12-03`](./daily/2026-12-03/ai-hotspots.md)
  - [`2026-12-02`](./daily/2026-12-02/ai-hotspots.md)
  - [`2026-12-01`](./daily/2026-12-01/ai-hotspots.md)
  - [`2026-11-30`](./daily/2026-11-30/ai-hotspots.md)
  - [`2026-11-29`](./daily/2026-11-29/ai-hotspots.md)
  - [`2026-11-28`](./daily/2026-11-28/ai-hotspots.md)
  - [`2026-11-27`](./daily/2026-11-27/ai-hotspots.md)
  - [`2026-11-26`](./daily/2026-11-26/ai-hotspots.md)
  - [`2026-11-25`](./daily/2026-11-25/ai-hotspots.md)
  - [`2026-11-24`](./daily/2026-11-24/ai-hotspots.md)
  - [`2026-11-23`](./daily/2026-11-23/ai-hotspots.md)
  - [`2026-11-22`](./daily/2026-11-22/ai-hotspots.md)
  - [`2026-11-21`](./daily/2026-11-21/ai-hotspots.md)
  - [`2026-11-20`](./daily/2026-11-20/ai-hotspots.md)
  - [`2026-11-19`](./daily/2026-11-19/ai-hotspots.md)
  - [`2026-11-18`](./daily/2026-11-18/ai-hotspots.md)
  - [`2026-11-17`](./daily/2026-11-17/ai-hotspots.md)
  - [`2026-11-16`](./daily/2026-11-16/ai-hotspots.md)
  - [`2026-11-15`](./daily/2026-11-15/ai-hotspots.md)
  - [`2026-11-14`](./daily/2026-11-14/ai-hotspots.md)
  - [`2026-11-12`](./daily/2026-11-12/ai-hotspots.md)
  - [`2026-11-11`](./daily/2026-11-11/ai-hotspots.md)
  - [`2026-11-10`](./daily/2026-11-10/ai-hotspots.md)
  - [`2026-11-09`](./daily/2026-11-09/ai-hotspots.md)
  - [`2026-11-08`](./daily/2026-11-08/ai-hotspots.md)
  - [`2026-11-07`](./daily/2026-11-07/ai-hotspots.md)
  - [`2026-11-06`](./daily/2026-11-06/ai-hotspots.md)
  - [`2026-11-05`](./daily/2026-11-05/ai-hotspots.md)
  - [`2026-11-04`](./daily/2026-11-04/ai-hotspots.md)
  - [`2026-11-03`](./daily/2026-11-03/ai-hotspots.md)
  - [`2026-11-02`](./daily/2026-11-02/ai-hotspots.md)
  - [`2026-11-01`](./daily/2026-11-01/ai-hotspots.md)
  - [`2026-10-31`](./daily/2026-10-31/ai-hotspots.md)
  - [`2026-10-30`](./daily/2026-10-30/ai-hotspots.md)
  - [`2026-10-29`](./daily/2026-10-29/ai-hotspots.md)
  - [`2026-10-28`](./daily/2026-10-28/ai-hotspots.md)
  - [`2026-10-27`](./daily/2026-10-27/ai-hotspots.md)
  - [`2026-10-26`](./daily/2026-10-26/ai-hotspots.md)
  - [`2026-10-25`](./daily/2026-10-25/ai-hotspots.md)
  - [`2026-10-24`](./daily/2026-10-24/ai-hotspots.md)
  - [`2026-10-23`](./daily/2026-10-23/ai-hotspots.md)
  - [`2026-10-22`](./daily/2026-10-22/ai-hotspots.md)
  - [`2026-10-21`](./daily/2026-10-21/ai-hotspots.md)
  - [`2026-10-20`](./daily/2026-10-20/ai-hotspots.md)
  - [`2026-10-19`](./daily/2026-10-19/ai-hotspots.md)
  - [`2026-10-18`](./daily/2026-10-18/ai-hotspots.md)
  - [`2026-10-17`](./daily/2026-10-17/ai-hotspots.md)
  - [`2026-10-16`](./daily/2026-10-16/ai-hotspots.md)
  - [`2026-10-15`](./daily/2026-10-15/ai-hotspots.md)
  - [`2026-10-14`](./daily/2026-10-14/ai-hotspots.md)
  - [`2026-10-13`](./daily/2026-10-13/ai-hotspots.md)
  - [`2026-10-12`](./daily/2026-10-12/ai-hotspots.md)
  - [`2026-10-09`](./daily/2026-10-09/ai-hotspots.md)
  - [`2026-10-08`](./daily/2026-10-08/ai-hotspots.md)
  - [`2026-10-07`](./daily/2026-10-07/ai-hotspots.md)
  - [`2026-10-06`](./daily/2026-10-06/ai-hotspots.md)
  - [`2026-10-05`](./daily/2026-10-05/ai-hotspots.md)
  - [`2026-10-04`](./daily/2026-10-04/ai-hotspots.md)
  - [`2026-10-03`](./daily/2026-10-03/ai-hotspots.md)
  - [`2026-10-02`](./daily/2026-10-02/ai-hotspots.md)
  - [`2026-10-01`](./daily/2026-10-01/ai-hotspots.md)
  - [`2026-09-30`](./daily/2026-09-30/ai-hotspots.md)
  - [`2026-09-29`](./daily/2026-09-29/ai-hotspots.md)
  - [`2026-09-27`](./daily/2026-09-27/ai-hotspots.md)
  - [`2026-09-26`](./daily/2026-09-26/ai-hotspots.md)
  - [`2026-09-25`](./daily/2026-09-25/ai-hotspots.md)
  - [`2026-09-24`](./daily/2026-09-24/ai-hotspots.md)
  - [`2026-09-23`](./daily/2026-09-23/ai-hotspots.md)
  - [`2026-09-22`](./daily/2026-09-22/ai-hotspots.md)
  - [`2026-09-21`](./daily/2026-09-21/ai-hotspots.md)
  - [`2026-09-20`](./daily/2026-09-20/ai-hotspots.md)
  - [`2026-09-19`](./daily/2026-09-19/ai-hotspots.md)
  - [`2026-09-18`](./daily/2026-09-18/ai-hotspots.md)
  - [`2026-09-16`](./daily/2026-09-16/ai-hotspots.md)
  - [`2026-09-15`](./daily/2026-09-15/ai-hotspots.md)
  - [`2026-09-14`](./daily/2026-09-14/ai-hotspots.md)
  - [`2026-09-13`](./daily/2026-09-13/ai-hotspots.md)
  - [`2026-09-11`](./daily/2026-09-11/ai-hotspots.md)
  - [`2026-09-10`](./daily/2026-09-10/ai-hotspots.md)
  - [`2026-09-09`](./daily/2026-09-09/ai-hotspots.md)
  - [`2026-09-08`](./daily/2026-09-08/ai-hotspots.md)
  - [`2026-09-07`](./daily/2026-09-07/ai-hotspots.md)
  - [`2026-09-06`](./daily/2026-09-06/ai-hotspots.md)
  - [`2026-09-05`](./daily/2026-09-05/ai-hotspots.md)
  - [`2026-09-04`](./daily/2026-09-04/ai-hotspots.md)
  - [`2026-09-03`](./daily/2026-09-03/ai-hotspots.md)
  - [`2026-09-02`](./daily/2026-09-02/ai-hotspots.md)
  - [`2026-09-01`](./daily/2026-09-01/ai-hotspots.md)
  - [`2026-08-31`](./daily/2026-08-31/ai-hotspots.md)
  - [`2026-08-28`](./daily/2026-08-28/ai-hotspots.md)
  - [`2026-08-27`](./daily/2026-08-27/ai-hotspots.md)
  - [`2026-08-26`](./daily/2026-08-26/ai-hotspots.md)
  - [`2026-08-25`](./daily/2026-08-25/ai-hotspots.md)
  - [`2026-08-24`](./daily/2026-08-24/ai-hotspots.md)
  - [`2026-08-23`](./daily/2026-08-23/ai-hotspots.md)
  - [`2026-08-22`](./daily/2026-08-22/ai-hotspots.md)
  - [`2026-08-21`](./daily/2026-08-21/ai-hotspots.md)
  - [`2026-08-20`](./daily/2026-08-20/ai-hotspots.md)
  - [`2026-08-19`](./daily/2026-08-19/ai-hotspots.md)
  - [`2026-08-18`](./daily/2026-08-18/ai-hotspots.md)
  - [`2026-08-17`](./daily/2026-08-17/ai-hotspots.md)
  - [`2026-08-16`](./daily/2026-08-16/ai-hotspots.md)
  - [`2026-08-15`](./daily/2026-08-15/ai-hotspots.md)
  - [`2026-08-14`](./daily/2026-08-14/ai-hotspots.md)
  - [`2026-08-13`](./daily/2026-08-13/ai-hotspots.md)
  - [`2026-08-12`](./daily/2026-08-12/ai-hotspots.md)
  - [`2026-08-11`](./daily/2026-08-11/ai-hotspots.md)
  - [`2026-08-10`](./daily/2026-08-10/ai-hotspots.md)
  - [`2026-08-09`](./daily/2026-08-09/ai-hotspots.md)
  - [`2026-08-07`](./daily/2026-08-07/ai-hotspots.md)
  - [`2026-08-06`](./daily/2026-08-06/ai-hotspots.md)
  - [`2026-08-05`](./daily/2026-08-05/ai-hotspots.md)
  - [`2026-08-04`](./daily/2026-08-04/ai-hotspots.md)
  - [`2026-08-03`](./daily/2026-08-03/ai-hotspots.md)
  - [`2026-08-02`](./daily/2026-08-02/ai-hotspots.md)
  - [`2026-08-01`](./daily/2026-08-01/ai-hotspots.md)
  - [`2026-07-31`](./daily/2026-07-31/ai-hotspots.md)
  - [`2026-07-30`](./daily/2026-07-30/ai-hotspots.md)
  - [`2026-07-29`](./daily/2026-07-29/ai-hotspots.md)
  - [`2026-07-28`](./daily/2026-07-28/ai-hotspots.md)
  - [`2026-07-27`](./daily/2026-07-27/ai-hotspots.md)
  - [`2026-07-26`](./daily/2026-07-26/ai-hotspots.md)
  - [`2026-07-25`](./daily/2026-07-25/ai-hotspots.md)
  - [`2026-07-24`](./daily/2026-07-24/ai-hotspots.md)
  - [`2026-07-23`](./daily/2026-07-23/ai-hotspots.md)
  - [`2026-07-22`](./daily/2026-07-22/ai-hotspots.md)
  - [`2026-07-21`](./daily/2026-07-21/ai-hotspots.md)
  - [`2026-07-20`](./daily/2026-07-20/ai-hotspots.md)
  - [`2026-07-18`](./daily/2026-07-18/ai-hotspots.md)
  - [`2026-07-17`](./daily/2026-07-17/ai-hotspots.md)
  - [`2026-07-16`](./daily/2026-07-16/ai-hotspots.md)
  - [`2026-07-15`](./daily/2026-07-15/ai-hotspots.md)
  - [`2026-07-14`](./daily/2026-07-14/ai-hotspots.md)
  - [`2026-07-13`](./daily/2026-07-13/ai-hotspots.md)
  - [`2026-07-12`](./daily/2026-07-12/ai-hotspots.md)
  - [`2026-07-11`](./daily/2026-07-11/ai-hotspots.md)
  - [`2026-07-10`](./daily/2026-07-10/ai-hotspots.md)
  - [`2026-07-09`](./daily/2026-07-09/ai-hotspots.md)
  - [`2026-07-08`](./daily/2026-07-08/ai-hotspots.md)
  - [`2026-07-07`](./daily/2026-07-07/ai-hotspots.md)
  - [`2026-07-06`](./daily/2026-07-06/ai-hotspots.md)
  - [`2026-07-05`](./daily/2026-07-05/ai-hotspots.md)
  - [`2026-07-04`](./daily/2026-07-04/ai-hotspots.md)
  - [`2026-07-03`](./daily/2026-07-03/ai-hotspots.md)
  - [`2026-07-02`](./daily/2026-07-02/ai-hotspots.md)
  - [`2026-07-01`](./daily/2026-07-01/ai-hotspots.md)
  - [`2026-06-30`](./daily/2026-06-30/ai-hotspots.md)
  - [`2026-06-29`](./daily/2026-06-29/ai-hotspots.md)
  - [`2026-06-28`](./daily/2026-06-28/ai-hotspots.md)
  - [`2026-06-27`](./daily/2026-06-27/ai-hotspots.md)

如果你要找的是某个具体项目，而不是看分类，直接在 [`projects/`](./projects/) 中按名称查找会更快。

## 当前状态

- 状态：持续日更中。
- 最新更新：`2026-12-26`。
- 当前项目总数：`1135`。
- 最近维护：新增 `reverse-api-engineer` / `agent-hud-open` / `avoid-ai-writing`，
  核正式 / 主线、生成权限、跨设备数据与检测证据，同步三个既有分类及四平台日报。
- 覆盖平台：GitHub、X、Instagram、YouTube。

## 维护约定

- 默认直接在当前分支更新，不新建分支。
- 所有项目目录统一收纳到 `projects/`。
- 每日自动化不仅更新 `daily/` 与 `projects/`，还要同步维护首页分类导航、项目简介和链接。
- 新项目优先归入既有分类；只有在现有分类明显不合适时才新增分类。
- 自动化成功完成后，默认提交并推送到 `origin/master`。
- 热点内容优先采用官方来源与主流媒体交叉验证。
- 社媒条目须标注可复核状态；无法独立读取原帖时，只能作为观察入口，不得虚构互动量或传播结论。
- 对争议性结论明确区分“事实、判断、不确定性”。
- 若 GitHub 头部热点已在仓库中建立目录，则优先刷新既有项目说明，并在当日日报中显式说明取舍。
