<!-- markdownlint-disable MD013 -->

# TrueForge：把模型、工具、审批与会话组织成 Agent 运行层

## 定位

[truefoundry/trueforge](https://github.com/truefoundry/trueforge) 是MIT许可的Agent harness，以Chat UI、HTTP API / TypeScript SDK和可嵌入UI SDK提供模型调用、MCP、技能、执行环境、上下文处理与会话持久化。它解决模型外的运行与管理层，模型和外部工具服务仍需自己选择、授权和计费。

2026-12-18约07时：repository ID `1309751899`；TypeScript daily **+263**，API累计 **7,232 stars / 622 forks / 177 open issues（含PR）**。npm latest为 **0.190.0**；12-17的包发行标签`@truefoundry/trueforge@0.190.0`指向 `006ffaf59f2b737c580f4a16eb7eb51aa72fc403`，通用`v0.190.0`却指向 `a99606f6336707066328a202752673440d0869a5`。抽读main为 `209f007c0f5199d4dc6e4d706ba08465e3e88bbb`；包标签到main比较为**diverged（ahead21 / behind3）**，不能声称main简单包含该发行全部内容。

## 用法

按[Quickstart](https://trueforge.dev/quickstart)，在自己的本机环境先启动固定包版本：

```bash
npx @truefoundry/trueforge@0.190.0
```

默认入口为本机8790端口，standalone使用SQLite。**Node要求有渠道差异：**npm元数据及对应包标签manifest为`>=22.14.0`，抽读main及当前安装文档要求Node24+；按当前文档用24+较稳妥，不能把主线限制说成已发布包声明。本轮未安装或检验npm包内容。

然后配置模型、需要的MCP连接器 / 技能，保存Agent并逐项设置工具审批与sandbox；技能和Code Mode需要可用的执行环境。调度每次新建session，支持小时 / 日 / 周与时区，服务器必须持续运行。多人服务按hosted方案配置Postgres、Redis、登录与持久存储；仅启动Docker / Helm不代表登录已启用。[调度](https://github.com/truefoundry/trueforge/blob/209f007c0f5199d4dc6e4d706ba08465e3e88bbb/docs/schedules.mdx)

## 原理

运行循环在server上调用模型与MCP，并将工具、token、状态及结果写入session；sandbox按需处理代码 / 文件，跨轮复用。上下文机制包含deferred tools、结果外存、压缩及子Agent，减少每轮全部重发的负担，也增加了恢复、预算与结果验收需求。

工具策略按启用、禁用、预加载和审批selector区分。抽读代码默认审批`@write`与`@destructive`，但显式空列表表示不要求；判断依赖MCP服务器的annotations，`@write`只匹配明确`readOnlyHint === false`且非destructive者，未标注不能自动视为受此门控。会话 / 限时授权能让后续同名工具免逐次提问，过期在调用时核验。[selectors](https://github.com/truefoundry/trueforge/blob/209f007c0f5199d4dc6e4d706ba08465e3e88bbb/packages/trueforge-core/src/core/mcp/toolSelectors.ts)、[ToolSet](https://github.com/truefoundry/trueforge/blob/209f007c0f5199d4dc6e4d706ba08465e3e88bbb/packages/trueforge-core/src/core/mcp/ToolSet.ts)

## 价值

- 把聊天、API、嵌入界面和长期session汇在同一个运行层，适合已有模型与业务MCP、但缺统一执行和人工检查点的团队。
- 本机SQLite与团队hosted形态便于分阶段验证；模型可替换不等于所有工具、供应商与权限语义都相同。
- 可比较上下文处理对工具往返和费用的影响；需要以自己的任务成功率、恢复结果与总账判断收益。

## 风险边界

- **认证默认值必须核：**官方README明确本地无默认登录、只宜localhost。Helm文档的OIDC默认关，未启用时为共享本地管理员；控制器API key与人的登录是不同边界，hosted本身不自动解决公网授权。[安装文档](https://github.com/truefoundry/trueforge/blob/209f007c0f5199d4dc6e4d706ba08465e3e88bbb/docs/quickstart.mdx)、[chart说明](https://github.com/truefoundry/trueforge/blob/a99606f6336707066328a202752673440d0869a5/charts/trueforge/README.md)
- **文档与执行环境有漂移：**sandbox页仍称只支持Daytona、每Agent默认关；main已有LocalSandboxProvider及standalone探测成功后的fallback，平台限macOS / Linux，还需UDS、SRT依赖、shell与Python探测。不能据旧页断言所有执行都在远程Daytona，也不能据源码目录断言当前机器已支持或默认已开启Agent sandbox。[localRuntime](https://github.com/truefoundry/trueforge/blob/209f007c0f5199d4dc6e4d706ba08465e3e88bbb/packages/trueforge/src/sandbox/localRuntime.ts)、[本地provider](https://github.com/truefoundry/trueforge/blob/209f007c0f5199d4dc6e4d706ba08465e3e88bbb/packages/trueforge/src/sandbox/local/provider/LocalSandboxProvider.ts)
- [Daytona环境文档](https://github.com/truefoundry/trueforge/blob/209f007c0f5199d4dc6e4d706ba08465e3e88bbb/docs/sandbox.mdx)说明默认出站不限；环境变量明文且进执行环境，另有按目标host的secret机制。网络 / 镜像修改多在新sandbox生效，secret轮换对已挂载者可即时同步，新增secret需新建。模型 / MCP密钥留harness的说法不能扩成“所有秘密永不离开server”。本地provider明确不支持org secrets，不能把云secret保证套过去。
- 审批selector及服务器标签不是独立安全证明；对高影响工具宜逐项或`@all`核验。主线有“恢复MCP调用时拒绝不同目标”的changeset，包tag下该文件404；这仅是主线变更记录，未完整追踪执行链，不能宣称0.190.0已修复或已证实存在可利用漏洞。[changeset](https://github.com/truefoundry/trueforge/blob/209f007c0f5199d4dc6e4d706ba08465e3e88bbb/.changeset/mcp-approval-bound-to-destination.md)
- 0.190.0发行还披露内部`list-permissions`请求 / 响应形状发生破坏性变化；直接调用内部SDK者需升级匹配，不能按“patch”字样判断完全兼容。[发行](https://github.com/truefoundry/trueforge/releases/tag/%40truefoundry/trueforge%400.190.0)
- 上游[benchmark](https://github.com/truefoundry/trueforge/blob/209f007c0f5199d4dc6e4d706ba08465e3e88bbb/docs/benchmarking.mdx)为14项Enterprise-Bench L1/L2任务、每配置3轮、模型裁判。表中Opus4.8：TrueForge平均10.7/14、$8.6/run，对比CMA10.7/14、$11.8和deepagents10.0/14、$21.2；同分均值不是统计等效或生产质量证明。**分母不同：**[aggregate.py](https://github.com/truefoundry/trueforge/blob/209f007c0f5199d4dc6e4d706ba08465e3e88bbb/benchmark/aggregate.py)先按`status=ok`的单任务×trial cell计算token牌价成本，再取cell均值；$8.6不能当整套14题成本，failed cell不进费用均值，ok也不等于裁判PASS。约75%节费又换了GLM-5.2。裁判、全部重试、运维、人工与实扣总账未闭环，本轮未复现。

## 补充建议

以固定包版本、本地认证边界、脱敏任务和一个低权限MCP开始：验证标签缺失时的审批、拒绝 / 超时 / 会话授权、恢复后目标变化、实际provider与网络规则、费用和session结果。团队上线另验登录、租户 / 分享权限、数据库迁移、备份恢复及调度暂停；先以自有任务建立对照，之后再讨论省费。

本轮为公开资料与指定源码静态核读，未启动server、安装npm包、连MCP / 模型 / Daytona、配置登录、创建调度、跑基准或部署。固定tree清单不代表逐文件审计；执行隔离、数据保留和恢复仍需运行验收。

## 参考资料

- [仓库API](https://api.github.com/repos/truefoundry/trueforge)、[主线README](https://github.com/truefoundry/trueforge/blob/209f007c0f5199d4dc6e4d706ba08465e3e88bbb/README.md)、[npm元数据](https://registry.npmjs.org/@truefoundry%2ftrueforge/latest)。
- [包标签manifest](https://github.com/truefoundry/trueforge/blob/006ffaf59f2b737c580f4a16eb7eb51aa72fc403/packages/trueforge/package.json)、[包标签与main比较](https://github.com/truefoundry/trueforge/compare/006ffaf59f2b737c580f4a16eb7eb51aa72fc403...209f007c0f5199d4dc6e4d706ba08465e3e88bbb)。
- [安全政策](https://github.com/truefoundry/trueforge/blob/209f007c0f5199d4dc6e4d706ba08465e3e88bbb/SECURITY.md)、[当日日报](../../daily/2026-12-18/ai-hotspots.md)。
