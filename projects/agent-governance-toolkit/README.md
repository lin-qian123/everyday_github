<!-- markdownlint-disable MD013 -->

# Agent Governance Toolkit 中文解读

> 主上游：[microsoft/agent-governance-toolkit](https://github.com/microsoft/agent-governance-toolkit) · 分类：Agent 框架与技能生态 · 核查日期：2026-12-23。repository ID `1171111467`；main `998f6ac4d66352aed63bd32a8582f70409027e08`，相对正式 `v4.1.0`（`0de71ca6c95cf8b9b975ac96f48eaa7826bbe258`）领先1,190次提交。仅静态核文档、配置、部分实现与 PyPI 元数据，未安装、启用插件、接业务账户或验证策略执行。

## 定位

AGT 为 AI Agent 提供工具调用策略、身份与信任、运行环境、审计和可靠性组件。可以从包装一个函数开始，再接框架中间件、执行 provider、审批、SLO与控制面。Python 覆盖完整组件，其他语言 SDK 的能力范围需分别核对。

它位于应用与工具之间，保护效果取决于真实调用是否经过接入点、是否执行批准结果和底层运行环境。仓库内的 AgentMesh 是该套件的组件，与本仓库已收录的 google/agentmesh 属于不同上游。

## 用法

先选择发行路线。正式 GitHub 最新版为4.1.0；本轮 PyPI 总包也是4.1.0（声明 Python>=3.9），Core 最新为5.0.0（>=3.11），主线 Core manifest 同为5.0.0。主线 quickstart 写 Python3.11+，后面的通用 prerequisites 仍写3.10+；应以所选包及依赖要求为准。

在隔离 Python 环境中先检查依赖计划，示例未在本轮执行：

```bash
python -m venv .venv
. .venv/bin/activate
python -m pip install --dry-run --report agt-install-plan.json \
  'agent-governance-toolkit[full]==4.1.0'
```

该总包的 `full` 元数据要求 Core / integrations / CLI / protocols 均 `>=4.0.0,<5.0`，并非自动安装最新 Core5；PyPI 仍列有未撤回的 Core4.1.0。先核解析结果再实际安装并配套阅读[4.1.0 README](https://github.com/microsoft/agent-governance-toolkit/blob/0de71ca6c95cf8b9b975ac96f48eaa7826bbe258/README.md)。本轮未完成依赖解析，不能据这些元数据报告安装成功或失败。

上游最小接入是以 `govern(my_tool, policy="policy.yaml")` 包装已有工具，再让 Agent 只能调用包装后的入口。用假数据先验证允许、拒绝和 require_approval，再接真实工具。README 示例 `default_action: allow`，不能视为默认拒绝策略。`agt verify` 属于工具自检与映射检查，需要另外验证实际调用链。

新项目如采用主线 ACS，按[迁移说明](https://github.com/microsoft/agent-governance-toolkit/blob/998f6ac4d66352aed63bd32a8582f70409027e08/BREAKING_CHANGES.md)与对应 SDK 固定版本；主线已移除旧 `agent_os.policies` 规则模型，不能把4.1示例和5.x API混装。

## 原理

- 应用 wrapper / adapter 在工具调用前提取 action、身份、参数和策略上下文，取得允许、拒绝或批准要求，再由宿主执行决定并记审计。
- 主线策略决策依赖上游 `agent-control-spec` 与拦截契约；AGT 保留 AgentControl 宿主接口和框架适配，政策评估与具体工具执行责任不同。
- AgentMesh 管身份、委派和信任；Runtime / sandbox provider 管执行；SRE 管熔断、错误预算和运行反馈。安装模块不代表各层已接入。
- Docker provider 默认配置禁网、只读根文件系统，并配置降权和资源限制；工具权限与出站域名过滤有不同实现入口。[provider](https://github.com/microsoft/agent-governance-toolkit/blob/998f6ac4d66352aed63bd32a8582f70409027e08/agent-governance-python/agent-sandbox/src/agent_sandbox/docker_provider/provider.py)

## 价值

工程价值在于把规则、批准、执行结果和审计串进具体调用，便于重建“谁请求什么、为何允许、实际发生什么”。框架适配和多语言接口可减少重复接入工作，但每个 adapter 的覆盖与失败行为仍需在自己的应用验证。

当前 OWASP 文档将10类风险逐项映射为 **7项 Full、3项 Partial**，并明确是内部自评。部分项包括供应链、记忆与上下文污染、人与 Agent 信任：MemoryGuard 需主动插入读写路径，批准也没有通用 UI 集成。仓库描述中的“覆盖10/10”是风险类别映射，不表示10项完整实现或通过第三方认证。[固定自评](https://github.com/microsoft/agent-governance-toolkit/blob/998f6ac4d66352aed63bd32a8582f70409027e08/docs/compliance/owasp-agentic-top10-architecture.md)

## 风险边界

- wrapper 只约束经过它的入口；未接入的工具、原始数据库连接、外部 memory 和底层凭据仍需由应用与基础设施限定。不能用提示词中的审批要求替代真实批准后再执行。
- Docker provider 对 `network_allowlist` / `tool_allowlist` 显式报不支持，分别需要适配 provider 或 ACS 工具控制；不能以配置字段存在就认定已实施。`SandboxConfig` 注释称 ring 默认最严格，但字段实际为 `None`，provider 仅在 ring 非空时附加 ring 约束，应显式配置并验收。[配置源码](https://github.com/microsoft/agent-governance-toolkit/blob/998f6ac4d66352aed63bd32a8582f70409027e08/agent-governance-python/agent-sandbox/src/agent_sandbox/sandbox_provider.py)
- README 的合并包表仍列 `agent-governance-toolkit-runtime`；其 PyPI JSON 本轮两次404。不过总包4.1.0的 `full` 元数据依赖并未列它，不能因此断言 `full` 无法安装。这是需要按真实发行核对的文档 / 包名漂移。
- 审计会接触调用内容、身份与参数；保留时间、导出、脱敏、第三方 provider 的数据位置与权限要另外配置。映射到标准或记录轨迹不等于满足具体组织的合规要求。
- 主线与正式 tag 相隔大量提交；主线默认值和修复不能直接归入4.1.0。MIT 是项目源码许可，外部框架与服务各有条款。

## 补充建议

先锁定一组可解析的包 / Python / SDK / adapter / policy，再做允许、拒绝、批准后执行、批准拒绝、provider不可用、重启恢复与日志导出验收。使用最小权限假账户与测试工具，对照业务工具自身的审计，确认拒绝前没有产生副作用。Docker、云沙箱和普通函数包装分开测；上线前将自评文档转成自己的控制证据，不把徽章当验收报告。

## 参考资料

- [固定主线 README](https://github.com/microsoft/agent-governance-toolkit/blob/998f6ac4d66352aed63bd32a8582f70409027e08/README.md)、[4.1.0发行](https://github.com/microsoft/agent-governance-toolkit/releases/tag/v4.1.0)、[tag / 主线比较](https://github.com/microsoft/agent-governance-toolkit/compare/0de71ca6c95cf8b9b975ac96f48eaa7826bbe258...998f6ac4d66352aed63bd32a8582f70409027e08)
- [PyPI 总包 JSON](https://pypi.org/pypi/agent-governance-toolkit/json)、[Core JSON](https://pypi.org/pypi/agent-governance-toolkit-core/json)、[runtime JSON（本轮404）](https://pypi.org/pypi/agent-governance-toolkit-runtime/json)
- [Core manifest](https://github.com/microsoft/agent-governance-toolkit/blob/998f6ac4d66352aed63bd32a8582f70409027e08/agent-governance-python/agent-governance-toolkit-core/pyproject.toml)、[Python 包说明](https://github.com/microsoft/agent-governance-toolkit/blob/998f6ac4d66352aed63bd32a8582f70409027e08/agent-governance-python/README.md)
- [威胁模型](https://github.com/microsoft/agent-governance-toolkit/blob/998f6ac4d66352aed63bd32a8582f70409027e08/docs/security/threat-model.md)、[安全入口](https://github.com/microsoft/agent-governance-toolkit/blob/998f6ac4d66352aed63bd32a8582f70409027e08/SECURITY.md)、[MIT LICENSE](https://github.com/microsoft/agent-governance-toolkit/blob/998f6ac4d66352aed63bd32a8582f70409027e08/LICENSE)、[GitHub API](https://api.github.com/repos/microsoft/agent-governance-toolkit)
