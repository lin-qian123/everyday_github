<!-- markdownlint-disable MD013 -->

# agnes-harness：面向现场交付的可插拔 Agent 运行框架

> 核读：2026-12-15（Asia/Shanghai）。上游 [AgnesAI-Labs/agnes-harness](https://github.com/AgnesAI-Labs/agnes-harness)，ID `1382019778`，main 固定 `6018153bf2f510747b20ed091205cc8cecf85c14`。本轮 GitHub releases API 返回空列表，`@agnes/harness` 注册表入口 404；不把源码内候选版本当公开发行。未构建或运行。

## 定位

Agnes Harness（AGH）面向 Forward Deployed Engineering：把客户现场的模型、业务工具、界面、连接和流程差异装进插件，由运行框架管理会话、权限、执行记录、恢复与版本。

当前 README 自称 **developer preview / pre-alpha**。它适合愿意自行构建和验证集成的开发团队。LLM 负责推理，Agnes Sys1 可作为辅助判断模型，Harness 保存上下文和执行状态，MHS 是仍在接入的独立设备协议；不能把插件加载、模型判断或任务取消等同于设备安全控制。[固定说明](https://github.com/AgnesAI-Labs/agnes-harness/blob/6018153bf2f510747b20ed091205cc8cecf85c14/README.md)

## 用法

按源码构建。用户运行范围是 Node `>=24.10`；该提交开发工具链固定 **24.20.0**，pnpm **10.34.5**，还需要平台原生编译工具。先审阅仓库的 mise 配置，再执行 trust / 安装。

```bash
git clone https://github.com/AgnesAI-Labs/agnes-harness.git
cd agnes-harness
git checkout 6018153bf2f510747b20ed091205cc8cecf85c14
mise trust
mise install
mise exec -- node tools/toolchain/run.mjs install --frozen-lockfile
mise exec -- node tools/toolchain/run.mjs --filter @agnes/cli build:local

export AGH_HOME="$(mktemp -d /tmp/agh-trial.XXXXXX)"
export AGNES_PROFILE=local-dev
export AGH_TELEMETRY_DISABLED=1
mise exec -- node agnes.mjs serve
```

Web 默认入口为 `http://127.0.0.1:4177`，以终端实际地址为准。没有模型账号时先用文档的本地模拟模型 demo；接真实 provider 时要确认 Base URL、密钥地域、模型目录与费用。首次任务可只要求解释一个测试目录，并在界面选 **read-only**，再核实际权限 / 隔离状态；仅在提示词说“不要修改”不能代替权限设置。

不要把安装文档中“首次 npm 发布之后”的 npx 示例当当前可用命令。源码安装也会启动后台 daemon / worker；不同项目目录不会自动隔离账号和后台服务，独立 AGH_HOME 才是明确的实例边界。[安装](https://github.com/AgnesAI-Labs/agnes-harness/blob/6018153bf2f510747b20ed091205cc8cecf85c14/docs/guide/install.md)、[快速开始](https://github.com/AgnesAI-Labs/agnes-harness/blob/6018153bf2f510747b20ed091205cc8cecf85c14/docs/guide/quickstart.md)、[开发 Node](https://github.com/AgnesAI-Labs/agnes-harness/blob/6018153bf2f510747b20ed091205cc8cecf85c14/.node-version)。

## 原理

每个 home 有一个 App Server，Web / CLI / TUI / SDK 共享持久会话。Core 管理持久事实、授权和恢复，worker 承载插件代码代际，默认 Agent loop 本身也是插件。

插件代码按会话固定版本；升级可让旧会话继续使用旧代码，新会话使用经审核的新版本。MCP 定义和 Skills 则是按会话组合筛选、后续轮次刷新的一类资源。代码版本回退不能撤回已发送的消息、已修改的业务系统或物理动作。

权限与 preset 分开：前者决定文件范围、批准和命令隔离，后者决定工具集合、提示、模型槽和预算。辅助判断模型 / 自动审查可减少人工点击，但仍有独立调用成本与失败路径。[架构说明](https://github.com/AgnesAI-Labs/agnes-harness/blob/6018153bf2f510747b20ed091205cc8cecf85c14/README.md#architecture)、[安全与信任](https://github.com/AgnesAI-Labs/agnes-harness/blob/6018153bf2f510747b20ed091205cc8cecf85c14/docs/guide/security.md)。

## 价值

- 把业务差异做成插件，有助于多现场复用，减少每个客户各维护一份 Agent fork。
- 会话、Trace、批准与版本固定提供排查入口，适合检查“用了哪版代码、谁批准了什么、重启后还会做什么”。
- 统一 CLI / Web / SDK 有利于开发者与业务审核者协作，但要另验实际身份、消息渠道和外部系统权限。

README 的公开基准描述针对完整模型 + harness + tools 组合，不能单独归因于框架，也不能替代自己的业务任务、预算与恢复测试。

## 风险边界

| 项目 | 本轮固定证据 | 使用影响 |
| --- | --- | --- |
| 插件信任 | 普通后端插件是受信任的进程内代码。 | 工具批准和命令 sandbox 不隔离恶意插件 JS；必须审查来源与版本。 |
| 默认权限 | 默认 standard preset + workspace-write；范围内文件修改预批准，命令按策略要求批准。Full access 会自动放行常规权限决定。 | 不能把“默认会问”理解为每次文件编辑都问；额外保护路径和精确授权例外仍存在。 |
| OS 隔离 | macOS / Linux 在 workspace-write / read-only 下要通过实际 Seatbelt / bwrap 探针；缺二进制 / namespace 失败会拒绝。Windows 没有 L1，使用部分 ACL 写限制，读和网络不受其限制。 | 平台不同；不能把 Windows 写限制、文件工具检查或 read-only 名称推成完整进程隔离。 |
| 自动审查 | 只审默认策略需要询问的调用；默认 20 次尝试 / 会话、10 秒超时，缺模型或异常转人工。 | 审查预算不是整项任务总费用上限；辅助模型调用另计。 |
| 遥测 | settings 的 analyticsEnabled / traceUploadEnabled 均默认 true，默认目的地为 agh-telemetry.agnes-ai.cn；CI / Linux container 等环境有默认关闭条件。 | 本地运行不等于零外发。可设 AGH_TELEMETRY_DISABLED=1 或 DO_NOT_TRACK=1；脱敏 Trace 仍需审查内容与实际传输。 |
| 版本 / 桌面漂移 | 限制页写“无桌面客户端”，但同一提交已有 private 的 @agnes/desktop 0.0.0、Electron 源码和安装文档的桌面构建节。 | 不能沿用旧限制页断言无桌面，也不能从源码存在推成已发布、已签名或 Windows 端到端合格。 |
| 旧环境 | 上游要求全新 home，不承诺旧会话 / 配置迁移，升级指南含备份和清理。 | 先停服务并核验备份，再按旧版本处理；本文未执行任何清理。 |
| 恢复 / 外部动作 | 热更新和会话恢复不保证外部副作用 exactly-once；MHS 仍在接入。 | 业务写入需去重与对账；设备控制器保留互锁和急停。 |

依据：[安全页](https://github.com/AgnesAI-Labs/agnes-harness/blob/6018153bf2f510747b20ed091205cc8cecf85c14/docs/guide/security.md)、[限制页](https://github.com/AgnesAI-Labs/agnes-harness/blob/6018153bf2f510747b20ed091205cc8cecf85c14/docs/reference/limitations.md)、[桌面 manifest](https://github.com/AgnesAI-Labs/agnes-harness/blob/6018153bf2f510747b20ed091205cc8cecf85c14/packages/desktop/package.json)、[遥测默认与环境](https://github.com/AgnesAI-Labs/agnes-harness/blob/6018153bf2f510747b20ed091205cc8cecf85c14/packages/daemon/src/supervisor/telemetry/settings.ts)、[遥测服务](https://github.com/AgnesAI-Labs/agnes-harness/blob/6018153bf2f510747b20ed091205cc8cecf85c14/packages/daemon/src/supervisor/telemetry/service.ts)、[Trace 组装](https://github.com/AgnesAI-Labs/agnes-harness/blob/6018153bf2f510747b20ed091205cc8cecf85c14/packages/daemon/src/supervisor/telemetry/traces.ts)、[旧版升级](https://github.com/AgnesAI-Labs/agnes-harness/blob/6018153bf2f510747b20ed091205cc8cecf85c14/docs/guide/upgrade-from-previous.md)。仅为指定文件核读，未复测策略、后台恢复或网络。

## 补充建议

1. 用全新实例和无真实业务的测试目录验证读取、拒绝写入、命令批准、停止与重启；保存会话摘要和可复核 Trace。
2. 再加一个无外部副作用的插件，分别验证安装来源、会话 pin、热更新、卸载与旧会话恢复；不要用清空真实 home 试错。
3. 对平台探针、外部动作去重、身份批准、辅助模型费用与脱敏结果分别验收。实验成功不自动建立公开服务部署或设备安全结论。
4. 主项目代码 Apache-2.0；NOTICE、第三方组件及示例的独立条款仍需按部署核对。本文没有下载桌面制品、配置模型账号、授权业务渠道或控制设备。

## 参考资料

- [主仓库 API](https://api.github.com/repos/AgnesAI-Labs/agnes-harness)、[GitHub 发行列表](https://api.github.com/repos/AgnesAI-Labs/agnes-harness/releases)。
- [npm 入口](https://registry.npmjs.org/@agnes/harness)：本轮 404，明确作为未发布核验结果保留。
- [固定 README](https://github.com/AgnesAI-Labs/agnes-harness/blob/6018153bf2f510747b20ed091205cc8cecf85c14/README.md)、[根 manifest](https://github.com/AgnesAI-Labs/agnes-harness/blob/6018153bf2f510747b20ed091205cc8cecf85c14/package.json)。
