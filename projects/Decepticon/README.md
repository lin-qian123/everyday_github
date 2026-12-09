<!-- markdownlint-disable MD013 -->

# Decepticon

## 定位

面向授权安全研究 / 红队演练的 Agent harness，将目标、Rules of Engagement（RoE）、计划、专门角色、终端工具与证据组织为可恢复流程。它能执行真实命令与网络操作，采用前须有明确授权和经验证的执行边界。

- 上游：[BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)，ID `997390194`，Apache-2.0。
- 2026-12-10 07 时段综合 / Python daily **+602**；API 累计 stars / forks / open issues（含 PR）为 **9,886 / 1,881 / 25**。[API](https://api.github.com/repos/BitterSecurity/Decepticon)
- 最新正式版 [v2.2.2](https://github.com/BitterSecurity/Decepticon/releases/tag/v2.2.2) 发布于 10-28，tag commit `d839e0ab97f554c7b8ad0b16173def499bd24d5f`。主线 `f5321cc2c64e706adbb51c4271e2e114a4109314` 已改变执行边界，不能混写。README 宣布 Rust 移植、桌面应用与将提供自托管 web workspace，不据此认定全部已正式交付。

## 用法

OSS launcher 依赖 Docker 和 Compose v2，审阅安装器与固定版本后，`decepticon onboard` 设置 provider、key 和档位，`decepticon` 启动服务与 CLI。本轮没有安装或启动。[主线安装说明](https://github.com/BitterSecurity/Decepticon/blob/f5321cc2c64e706adbb51c4271e2e114a4109314/README.md#install)

1. 在可丢弃主机 / VM 与自有靶场部署，明确地址、时窗、出口、资源和停止条件。
2. 由操作者审阅 engagement 的 `plan/roe.json`；Agent 可以准备候选，但不能自行扩大批准范围。
3. 按实际运行版本配置 RoE、HITL 与预算，检查物化策略后再开始演练。
4. 用 `/status`、`/sessions`、`/resume` 查连接和接续；`/quit` 退出聊天后服务和服务器工作可能继续，须另核停止清理。

`/plan` 是可选规划，并非强制 Red 审批。README 明示部分新命令便利性未发行，源码合并不会更新安装镜像。外部 Claude Code / Codex 可通过 `decepticon mcp serve` 接入，skill install 会写宿主配置；pip 包是客户端 SDK，运行仍需 LLM proxy、sandbox 等 HTTP runtime，不是独立完整环境。[主线 README](https://github.com/BitterSecurity/Decepticon/blob/f5321cc2c64e706adbb51c4271e2e114a4109314/README.md)

## 原理

角色分工、LangGraph 持久状态、LiteLLM 模型路由、数据库和知识图共同支撑 engagement。主线 sandbox 通过 HTTP daemon 提供执行，OpenShell gateway 编译并绑定网络策略，部分专用负载按需启动。README 的旧 Docker socket transport 描述与当前 Compose 已有漂移。[Compose](https://github.com/BitterSecurity/Decepticon/blob/f5321cc2c64e706adbb51c4271e2e114a4109314/docker-compose.yml)

| 控制 | v2.2.2 tag | 本轮主线 |
| --- | --- | --- |
| 目标 / 网络范围 | 应用 RoE middleware 提取目标并检查；空 in_scope 不自动拒绝所有目标。 | OpenShell 是网络边界权威；空 in_scope 编译失败，创建时绑定、执行前重验。 |
| 禁止命令、并发、请求间隔 | 对门控调用执行，不覆盖 shell 内每个连接。 | 旧字段不再执行，仅警告；旧 RoE 模块是 deprecated inert shim。 |
| 测试时窗 | 门控调用中检查。 | TimeWindowMiddleware 在 run / model hook 检查并暂停，已经运行的工具先结束。 |

来源：[v2.2.2 RoE](https://github.com/BitterSecurity/Decepticon/blob/d839e0ab97f554c7b8ad0b16173def499bd24d5f/docs/security/roe-machine-enforcement.md)、[主线 RoE](https://github.com/BitterSecurity/Decepticon/blob/f5321cc2c64e706adbb51c4271e2e114a4109314/docs/security/roe-machine-enforcement.md)。升级须迁移策略，不能将旧配置原样保留后认定继续生效。

## 价值

把授权范围、计划、执行、恢复和证据放进同一流程，适合研究工具编排、控制边界及失败恢复。逐挑战结果与 trace 入口便于审查成功样本；真实项目适用性仍依赖独立评测、操作治理和数据控制。

## 风险边界

- **HITL 默认关闭。** 主线 slot 仅在 HITL 环境开关为真时装载；启用也只拦匹配规则。默认 bash 规则超时为 allow，其他若干高影响规则才默认 deny；有审批 UI 不代表每次调用都要批准。[文档](https://github.com/BitterSecurity/Decepticon/blob/f5321cc2c64e706adbb51c4271e2e114a4109314/docs/security/hitl-approval.md)、[slot](https://github.com/BitterSecurity/Decepticon/blob/f5321cc2c64e706adbb51c4271e2e114a4109314/packages/decepticon/decepticon/agents/middleware_slots.py)
- **容器仍有宿主权限。** HTTP sandbox 不等于全栈无 Docker socket；gateway 采用 host network、compute socket，部分运维路径也挂 socket。主要端口绑定 loopback 不证明全网络隔离，Compose 还含开发默认口令。[Compose](https://github.com/BitterSecurity/Decepticon/blob/f5321cc2c64e706adbb51c4271e2e114a4109314/docker-compose.yml)
- **预算有条件。** 主线默认不启用，按 LiteLLM tag 累计 spend 在模型调用前查询 / 缓存，不实时中断工具；对特定未定价计费 fallback 有预检拒绝，仍不等于完整账单或零超支。[预算](https://github.com/BitterSecurity/Decepticon/blob/f5321cc2c64e706adbb51c4271e2e114a4109314/packages/decepticon/decepticon/middleware/budget.py)
- **98.08% 有条件。** 上游 XBOW 表是 cycle-4 最终 **102/104**，分难度 45/45、50/51、7/8；黑盒输入包含 vulnerability tags 提示，trace 是 winning run。不能直接视为单次 pass@1，也未统一其他项目模型、提示、重试和成本。[明细](https://github.com/BitterSecurity/Decepticon/blob/f5321cc2c64e706adbb51c4271e2e114a4109314/benchmark/results/README.md)
- provider、fallback、trace、报告、镜像、工具和数据库分别有凭据 / 内容出口；Rust、web、desktop 与正式镜像分别验收。官网样例是保存的演示，不是本轮实测。

## 补充建议

固定 launcher、Compose、镜像 digest 与源码，在自有封闭测试网络验证越界、重定向、时窗、取消、恢复及残留服务。重点测旧字段迁移、HITL 未匹配路径和预算延迟。性能研究记录全部尝试、失败、模型 / 提示、总 token、完整时间和费用，再与相同预算基线比较。本轮仅公开资料与指定文件静态核查，未扫描任何目标。

## 参考资料

- [仓库](https://github.com/BitterSecurity/Decepticon)、[v2.2.2 Release](https://github.com/BitterSecurity/Decepticon/releases/tag/v2.2.2)、[主线 README](https://github.com/BitterSecurity/Decepticon/blob/f5321cc2c64e706adbb51c4271e2e114a4109314/README.md)
- [正式版 RoE](https://github.com/BitterSecurity/Decepticon/blob/d839e0ab97f554c7b8ad0b16173def499bd24d5f/docs/security/roe-machine-enforcement.md)、[主线 RoE](https://github.com/BitterSecurity/Decepticon/blob/f5321cc2c64e706adbb51c4271e2e114a4109314/docs/security/roe-machine-enforcement.md)、[HITL](https://github.com/BitterSecurity/Decepticon/blob/f5321cc2c64e706adbb51c4271e2e114a4109314/docs/security/hitl-approval.md)
- [Compose](https://github.com/BitterSecurity/Decepticon/blob/f5321cc2c64e706adbb51c4271e2e114a4109314/docker-compose.yml)、[预算](https://github.com/BitterSecurity/Decepticon/blob/f5321cc2c64e706adbb51c4271e2e114a4109314/packages/decepticon/decepticon/middleware/budget.py)、[benchmark](https://github.com/BitterSecurity/Decepticon/blob/f5321cc2c64e706adbb51c4271e2e114a4109314/benchmark/results/README.md)
