<!-- markdownlint-disable MD013 -->

# context-mode（mksglu/context-mode）

> 更新：2026-12-14（Asia/Shanghai）。沿用原档案，核对 GitHub API、v2.2.20 固定源码、发行和 npm 元数据；本轮未安装、接入 Agent 或重跑基准。正式 tag 与采样 main 均为 `f9dbfa1430fac336c2435644bc531ac283476d59`。

## 定位

context-mode 是面向编码 Agent 的本地 MCP、hooks 与技能插件。大日志、文件和网页先进入项目自己的 SQLite FTS5 索引，Agent 用代码聚合和检索取回必要内容，减少工具原始输出占用上下文。它不是模型，也不扩大模型本身的上下文上限。

本轮官方综合 / JavaScript daily 均为 **+1,067 stars today**，同一项目不累加；API 累计 **38,978 stars / 2,777 forks / 19 open issues**，仓库 ID `1164477708`。GitHub 与 npm 当前同为 **2.2.20**，Node **>=24.15.0**。README 列 11 种宿主；ELv2 是源码可见许可，API `NOASSERTION` 不代表没有条款。[固定 README](https://github.com/mksglu/context-mode/blob/f9dbfa1430fac336c2435644bc531ac283476d59/README.md)、[package.json](https://github.com/mksglu/context-mode/blob/f9dbfa1430fac336c2435644bc531ac283476d59/package.json)。

免费本地插件与 **Context Mode Gateway 托管服务**分开：Gateway 会把模型请求经过其服务器，并保存用于 Recall / Search 的会话记录，需另核账户、订阅与隐私，不能用插件的本地声明覆盖它。

## 用法

先满足 Node 版本要求，在无敏感数据的项目试用。Claude Code 官方路径：

```bash
claude plugin marketplace add mksglu/context-mode
claude plugin install context-mode@context-mode
```

重启宿主后在会话中运行 `/ctx-doctor`；它会检查配置，也可能查询版本。Codex 使用自己的插件路径，并额外建立 hooks 信任：

```bash
codex plugin marketplace add mksglu/context-mode
codex plugin add context-mode@context-mode
npm i -g context-mode@2.2.20
context-mode setup --agents codex
codex mcp list
```

Codex 每次插件更新后需按宿主流程重新信任 hooks；npm 固定版本不会同时锁住 GitHub 插件渠道。通用 npm `context-mode setup` 会先展示修改计划、备份配置并应用；上游称步骤失败时恢复配置。本轮没有验证回滚。仅注册 MCP 不等于已配置完整 hooks / 技能，不能继续照搬旧指南当作完整安装。

试用时让 Agent 先聚合一个固定 JSON / 日志，再搜索原始命中，并检查 `/ctx-stats`；修改配置、卸载与数据库清理是不同操作，按[安装块](https://github.com/mksglu/context-mode/blob/f9dbfa1430fac336c2435644bc531ac283476d59/README.md#install)逐宿主处理。

## 原理

- **前置路由**：hooks 按宿主能力拦截或提示大 Read / fetch / shell 输出，转到 `ctx_execute`、`ctx_index` 等工具；能力随适配器而变。
- **代码侧计算**：`ctx_execute` 把脚本写入临时目录，在项目目录启动本机运行时，仅让打印的结果回到上下文；本机进程超时与取消有进程树回收路径。
- **索引与检索**：一个项目对应 `~/.context-mode` 下一个 `context.db`，使用 Node 内置 SQLite、WAL 和 FTS5，保留大输出供按需搜索。
- **会话续接**：compaction 时保存最多 2,048 B 的状态块，再由 `ctx_resume` / `ctx_search` 接续。状态摘要不是完整事实，原输出是否仍保留要另查。
- **保留与清理**：`ctx_purge` 接受 session / source / project 中一个范围；另有行保留与失活项目清扫。v2.2.20 修复跨项目清扫读取已有 store 的方式，并参考数据库 / WAL 文件时间保留使用中的 store。[执行实现](https://github.com/mksglu/context-mode/blob/f9dbfa1430fac336c2435644bc531ac283476d59/src/core/sandbox/spawn.ts)、[purge](https://github.com/mksglu/context-mode/blob/f9dbfa1430fac336c2435644bc531ac283476d59/src/core/tools/purge.ts)、[cleanup](https://github.com/mksglu/context-mode/blob/f9dbfa1430fac336c2435644bc531ac283476d59/src/core/store/cleanup.ts)。

## 价值

日志排错、批量 issue / PR、依赖清单和长会话适合先计算再检索；原始输出仍可定位，比只保留一段压缩摘要更利于追证。多宿主接入也便于比较同一 fixture 在不同 Agent 下的效果。

**99.4% 的分母必须保留**：上游 2026-11-01、macOS arm64、`2.0.0-next.23` 基准，从原始输出 >=10 KiB 的 36 行取值，每行 5 次运行的中位数，再汇总输出字节节省中位数。它不是本轮 2.2.20 新测，更不是全任务 token、账单或正确率改善 99.4%；bytes/4 只是 token 估计。Retrieval 类中位节省为 77.2%，小输入也保留负收益行。[基准方法](https://github.com/mksglu/context-mode/blob/f9dbfa1430fac336c2435644bc531ac283476d59/bench/README.md)、[固定 README 基准](https://github.com/mksglu/context-mode/blob/f9dbfa1430fac336c2435644bc531ac283476d59/README.md#benchmarks)。

## 风险边界

- **sandbox 不构成 OS 隔离**：脚本以当前用户运行，可访问其文件、网络和环境变量；源码清除 preload 类变量，不等于移除凭据。代码文本中的 deny / ask 规则不能覆盖运行时拼接或解码出来的全部命令，仍需宿主权限与系统隔离。
- **“零遥测”不等于零联网**：插件声明使用数据不外传；URL 索引、doctor 版本检查、升级、安装以及用户确认发送 debug issue 各有网络路径。内建 fetch 有私网地址 / 重定向检查，也不能约束脚本自己使用网络。[安全说明](https://github.com/mksglu/context-mode/blob/f9dbfa1430fac336c2435644bc531ac283476d59/README.md#security-and-privacy)。
- **本地保存仍有敏感性**：数据库、WAL、备份和宿主会话可能含输出、路径与决策；逻辑 purge 不等于全部介质、备份或宿主记录安全擦除。不要沿用旧版本“新会话必删上次数据”的泛化结论。
- **字节少与任务完成分开**：离线 replay 不运行模型，不测回答质量或后续补读；脚本摘要和检索遗漏可引起返工。应同时核原始数据召回、错误率和完整账单。
- **渠道和许可分开**：GitHub 插件、npm、宿主 API 和 Gateway 可能独立变化；ELv2 限制将实质功能作为第三方托管 / 管理服务提供，亦限制绕过许可功能和删除声明。[LICENSE](https://github.com/mksglu/context-mode/blob/f9dbfa1430fac336c2435644bc531ac283476d59/LICENSE)。

## 补充建议

1. 固定宿主版本、插件 SHA、模型和含必要证据的长日志，比较任务成功率、补读次数、字节、真实 token、延迟和实扣。
2. 用合成敏感标记、动态构造命令、私网 URL、并发项目、崩溃 / compaction 与失活清扫验证权限和恢复；本轮未运行这些实验。
3. 记录 setup 前后配置 diff、Codex hooks 信任、撤销和数据库备份恢复；分别验插件卸载与数据保留。
4. 需要 Gateway 时先核服务隐私、会话保留、导出 / 删除和费用；不要将插件免费或本地运行推及托管服务。

## 参考资料

- [GitHub 仓库](https://github.com/mksglu/context-mode)、[API 快照入口](https://api.github.com/repos/mksglu/context-mode)
- [v2.2.20 发行](https://github.com/mksglu/context-mode/releases/tag/v2.2.20)、[npm 当前元数据](https://registry.npmjs.org/context-mode/latest)
- [固定 README / 安全与渠道说明](https://github.com/mksglu/context-mode/blob/f9dbfa1430fac336c2435644bc531ac283476d59/README.md)
- [固定 bench 方法](https://github.com/mksglu/context-mode/blob/f9dbfa1430fac336c2435644bc531ac283476d59/bench/README.md)、[固定源码树](https://github.com/mksglu/context-mode/tree/f9dbfa1430fac336c2435644bc531ac283476d59)
- [Gateway 隐私](https://contextmode.ai/privacy)、[ELv2](https://github.com/mksglu/context-mode/blob/f9dbfa1430fac336c2435644bc531ac283476d59/LICENSE)
- [上游收录的 Better Stack 历史视频](https://www.youtube.com/watch?v=QUHrntlfPo4)；非官方产品实测，本轮只核元数据，未观看。
