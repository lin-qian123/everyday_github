<!-- markdownlint-disable MD013 -->

# OpenWorker：桌面 AI 同事与独立 Harness SDK

## 定位

[andrewyng/openworker](https://github.com/andrewyng/openworker) 同时提供处理文件、研究、代码与连接器任务的 Desktop App，以及用于自建应用的 Harness SDK。桌面端使用 Python / aisuite；SDK 使用独立 Rust engine，TypeScript 客户端通过子进程通信。两条实现不能互相代替验收。

2026-12-05（Asia/Shanghai）采样：综合 / Python daily **+291**，只计一次；API 累计 **20,385 stars / 2,948 forks / 459 open issues**，后者含 PR。repository ID `1306128367`；固定主线 `83dc779b6e6f36316b4886a7ba460b687d5ae183`（12-04 UTC）。本轮核身份、版本、目录和指定文档 / manifest，未安装运行或测试权限拦截。

| 对象 | 本轮可核版本 | 解释 |
| --- | --- | --- |
| Python 主线 manifest | 0.3.4，Python ≥3.10 | 不是 GitHub 已发布桌面包的版本证明。 |
| GitHub 最新 release | skills-v0.1.0-beta.2，11-07 | 明确为技能资料包；不是 Desktop / runtime 发行。 |
| 较早运行时 release | v0.3.1，10-05 | tag commit `b9b35036668dfb1653f3aa35bafb9aeea6d47c3c`。 |
| npm Harness SDK | 0.1.0-beta.6，Node ≥20 | 注册表六个平台 optional runtime 依赖均指 beta.6；未下载包核内容。 |
| npm builder | 0.1.0-beta.9 | 元数据标注目标 SDK beta.6，独立于旧技能发行。 |

固定版本文档仍写“11-13 核实”的 SDK beta.4 / runtime beta.3 / builder beta.7，和本轮源码、注册表已有差异。其完整 Desktop / Web 示例要求 Node 22.12+；复现时须检查所选示例及实际锁文件，不能只看 SDK 的 Node 下限。

## 用法

桌面用户从[官网](https://openworker.com/)下载，先在独立样例目录添加模型，明确选择 **Ask for approval**，用几份虚构会议记录测试“读资料 → 拟摘要 → 预览写入 → 批准”。已有会话可保留历史模式 / 规则，打开界面后应重新核对。

开发者可按[固定 SDK README](https://github.com/andrewyng/openworker/blob/83dc779b6e6f36316b4886a7ba460b687d5ae183/harness/README.md)安装本轮注册表版本：

```sh
npm install @openworkerai/harness-sdk@0.1.0-beta.6
```

保留 optional dependencies 和 lockfile。先照其无工具例子验证模型、session 生命周期和 shutdown；该例显式 `sandbox: 'off'`，并关闭 tools / planning / memory / scheduling。加文件工具或业务回调前，另行实现目录约束、批准和账户权限。以上是待执行建议，本轮没有安装依赖、设置密钥或发起模型请求。

需要从源码运行 Desktop 时，根 README 要求 Python 3.10+、Node 20+ 和桌面壳 Rust 工具链；开发 bootstrap、server 和 `surfaces/gui` 是另一条流程，不等于安装 npm SDK。

## 原理

- **Desktop：** 本地 agent server 组织模型上下文、工具调用、MCP / 业务连接器、记忆和会话，React / Tauri 提供界面。云模型仍接收相关消息、附件和工具结果。
- **SDK：** 应用拥有 UI、登录、用户 / session 归属和工具政策，Rust engine 承担 agent loop、streaming、批准与持久会话。浏览器经应用服务器或 IPC 访问，业务回调保留应用进程权限。
- **批准与隔离分层：** 规则先决定允许、拒绝或需审；实验 Auto-approve 可让模型审查符合条件的动作，疑问交人；Bypass approvals 跳过普通审查，和 Auto-approve 不同。文档称部分受保护动作始终需人处理，本轮未做对抗验收。
- **OpenShell：** 配置后的命令 / 文件工具进入每 agent 的 Linux 容器；agent loop、模型 key 和连接器在外。Desktop 文档说明启用前可直接执行，设置为 OpenShell 后不可用则拒绝 session；不能把“支持 sandbox”理解为每次都已隔离。

## 价值

桌面端适合把资料整理、日程、代码审阅等流程组织在可查看工具活动的会话中；SDK 适合需要自有 UI、工具定义和 session 的应用。工程价值在于复用执行框架，同时明确应用仍需承担身份、权限、数据出口及恢复设计。

## 风险边界

1. **本地优先与离线分开。** 云模型、连接器、远程机器、第三方 MCP 和配置后的观测导出都有各自数据路径；本地模型不关闭连接器或 shell 网络。只读文件也可进入模型上下文。
2. **批准不是凭据隔离。** 模式不能补足缺失凭据，也不能放通被 sandbox 拒绝的主机；审查模型会增加费用 / 延迟，其判断不构成安全保证。无人值守待审动作进入 Inbox，等待不是批准。
3. **sandbox 的范围须核对。** OpenShell 文档基线为 0.1.2，Mac 需要 Docker Desktop host networking，初次基础镜像约 5 GB；还支持显式共享 CLI 凭据。文档前段“无 secrets”必须结合后段共享配置理解。SDK 应用回调及 Desktop 连接器并不自动进入该容器。
4. **发行与示例漂移。** main 0.3.4、运行时 v0.3.1、技能包和 SDK beta.6 分属不同对象；旧文档的 beta.3 helper 不能直接替换 beta.6 平台依赖。注册表元数据不证明包内行为已验收。
5. **日志与授权撤销。** transcript / 工具参数可含代码、路径和敏感内容；移除本机连接不保证远程副本或 provider token 已撤销。代码 MIT 与第三方模型、连接器、工具和数据条款分别核对。

## 补充建议

先固定 Desktop build 或 SDK + runtime + builder 的组合，记录锁文件与执行机器；分别验证拒绝写入、网络阻断、凭据共享、连接器真实发送、无人值守待审和断线恢复。用影子审查比较模型 verdict 与人工决定，再考虑自动批准。性能、恢复及安全结论均待目标环境运行验证。

## 参考资料

- [官方仓库 / 固定根 README](https://github.com/andrewyng/openworker/blob/83dc779b6e6f36316b4886a7ba460b687d5ae183/README.md)、[API 身份](https://api.github.com/repos/andrewyng/openworker)、[Releases](https://github.com/andrewyng/openworker/releases)。
- [SDK README](https://github.com/andrewyng/openworker/blob/83dc779b6e6f36316b4886a7ba460b687d5ae183/harness/README.md)、[源码 package.json](https://github.com/andrewyng/openworker/blob/83dc779b6e6f36316b4886a7ba460b687d5ae183/harness/typescript-sdk/package.json)、[旧版本说明](https://github.com/andrewyng/openworker/blob/83dc779b6e6f36316b4886a7ba460b687d5ae183/docs/harness/guides/releases.md)。
- [npm SDK 元数据](https://registry.npmjs.org/@openworkerai%2Fharness-sdk/latest)、[builder 元数据](https://registry.npmjs.org/@openworkerai%2Fopenworker-harness-builder/latest)、[Python manifest](https://github.com/andrewyng/openworker/blob/83dc779b6e6f36316b4886a7ba460b687d5ae183/pyproject.toml)。
- [批准模式](https://github.com/andrewyng/openworker/blob/83dc779b6e6f36316b4886a7ba460b687d5ae183/docs/desktop/guides/approvals.md)、[隐私与存储](https://github.com/andrewyng/openworker/blob/83dc779b6e6f36316b4886a7ba460b687d5ae183/docs/desktop/guides/privacy.md)、[OpenShell](https://github.com/andrewyng/openworker/blob/83dc779b6e6f36316b4886a7ba460b687d5ae183/docs/openshell.md)。
