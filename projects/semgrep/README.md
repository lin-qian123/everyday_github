<!-- markdownlint-disable MD013 -->

# semgrep：把静态扫描与 Agent 安全工作流分开评估

## 定位

[semgrep/semgrep](https://github.com/semgrep/semgrep) 是语义代码搜索与静态分析工具，可接入终端、IDE、CI，以及 AI 编码助手的 MCP / hooks。Community Edition（CE）引擎本身不是大语言模型；云端 AppSec Platform、Pro 引擎、AI 判断与工单工作流是不同能力层。

2026-11-29 采样：C daily **+25**，API 累计 **18,045 stars / 1,225 forks / 1,015 open issues**（含 PR），repository ID `227803815`。默认 `develop` 所见 SHA `c4dbe9ee2fc6d0022ba02ef6b97c5954ed9549e3`，提交日 11-20；最新所见非预发行 **v1.187.0** 于 11-24 发布，tag commit `082ca45478ee4dcc4275d805c0325a7fcd509990`。默认分支与发行 tag 不是同一快照，下文局部源码以发行 tag 为准。

## 用法

先在独立环境与无敏感信息的测试目录试规则。PyPI `1.187.0` 元数据本轮可读，声明 Python ≥3.10；这不代表本轮已安装或验证制品。

```sh
python -m pip install 'semgrep==1.187.0'
semgrep --version
semgrep scan --config ./rule.yml --metrics=off --json ./demo
```

其中 `rule.yml` 可从最简单的 Python 规则开始：

```yaml
rules:
  - id: review-eval
    languages: [python]
    message: Review this eval call and its input source.
    severity: WARNING
    pattern: eval(...)
```

这只标出需要审查的位置，不直接判定可利用漏洞。使用本地规则便于固定规则版本；远程 Registry、版本检查、平台连接与模型服务的数据出口需分别检查，关闭 metrics 不等于已验证完全离线。

- **本地 Agent 扫描**：`semgrep mcp` 启动 CLI 内的 MCP，Guardian 再组合 hooks / skills。先核客户端读取范围、自动触发与所用规则，再授权接入。
- **托管平台 MCP**：当前官网将其标为 beta，要求 Teams / Enterprise（含试用）组织及远程 HTTP 客户端。仅调查时选择 `https://semgrep.dev/api/mcp/read-only`，并配只读 API token；只读 URL 限制工具面，**不会缩小凭据本身的权限**。
- 托管完整端点可分诊、忽略 / 重开告警、发起修复 / 扫描、调整策略或建工单；应单独批准这些实际写操作。本轮未连接任何账号、创建工单或启动扫描。

## 原理

引擎按语言解析代码，结合类似源码的 pattern、条件与污点规则寻找匹配，输出位置和规则信息；CE 的跨函数 / 跨文件分析范围与 Pro 不同。扫描无命中只说明所选规则在所扫范围内未命中。

发行 tag 的 MCP `validate_local_files` 在读文件前核工作区边界；缺客户端 root 时尝试服务进程工作目录，在不安全的 home 范围无法确定 root 时拒绝。`SEMGREP_MCP_ALLOW_SCAN_OUTSIDE_WORKSPACE=true` 可关闭这项检查。它是该读取路径的护栏，不能据此声称整个 Agent 或全部工具都被 OS 沙箱隔离。

本地 MCP 的 `SEMGREP_SEND_METRICS=off` 同时关闭所见 tracing / metrics；如果未指定 config、默认采用 `auto`，扫描参数构造会拒绝这一组合，要求明确规则或允许 metrics。v1.186.0 发行记录说明修复了 MCP metrics 开关与错误文本上报问题；v1.187.0 的固定源码可见此逻辑，不能将旧版本也视为已有修复。

托管 MCP 则访问平台 API，按组织角色、token scope、计划和端点提供工具。官网旧 Assistant 路径现转向 **Semgrep Multimodal**，仍需区分规则分析、AI 检测、解释、建议修复与生成 PR；不能把这些云端能力都归入开源 CLI。

## 价值

适合把项目内重复出现的错误模式变成可复核规则，并为编码 Agent 提供更明确的反馈。规则 ID、扫描版本、命中位置和代码 diff 便于复查；平台 MCP 可进一步减少在告警、扫描日志和工单之间搬运上下文的工作。

README 的降噪、检出率与 AI 决策一致率是作者宣传，未在本轮复现。实际价值应由本仓库的真实缺陷、误报成本、修复质量与漏报样本评估。

## 风险边界

| 议题 | 已核事实与边界 |
| --- | --- |
| 本地与云 | 本地引擎、Registry 请求、Agent provider、托管平台及 AI 服务不是同一数据面；“本地扫描”不能证明全部流程无外发。 |
| 只读授权 | 只读 URL 不改变 token 权限；同时保留完整端点或高权限凭据仍需治理，角色限制也不等于每次操作有人确认。 |
| 自动分诊 | 官方原帖已有用户询问 Agent 能否自行判误报；这是一条可读提问，不代表已有答案或用户共识。忽略告警和改策略应留审计记录。 |
| 路径与指标 | 发行 tag 有工作区读取护栏和 telemetry 开关；显式越界开关、其它工具与客户端权限另核。未进行绕过或网络抓包测试。 |
| 检出与修复 | CE / Pro / AI 覆盖不同；扫描干净、AI 建议或生成 PR 均不能替代真实利用条件核验、回归检查与人工审阅。 |
| 许可 | 根 LICENSE / API 为 LGPL-2.1；Pro 引擎、规则、托管服务与模型条款需按组件另核，不从根许可证外推。 |

## 补充建议

1. 建一组已知真阳性、误报与漏报样例，固定 CLI、规则 SHA 和扫描范围；记录每次规则修改的收益与代价。
2. 先用测试代码和本地明确 config，再测试 MCP root、越界拒绝、metrics / tracing 与实际网络行为。
3. 托管端从只读 URL 和只读 token 开始；单独验收忽略、策略、修复 PR、工单、撤销与审计记录。
4. 将生成的补丁按普通代码评审处理，检查功能、输入约束与新风险；不以 Agent 自报或单次扫描代替验收。

## 参考资料

- [仓库 API](https://api.github.com/repos/semgrep/semgrep)、[发行 README](https://raw.githubusercontent.com/semgrep/semgrep/082ca45478ee4dcc4275d805c0325a7fcd509990/README.md)、[v1.187.0](https://github.com/semgrep/semgrep/releases/tag/v1.187.0)、[v1.186.0 修复记录](https://github.com/semgrep/semgrep/releases/tag/v1.186.0)、[PyPI 固定版本元数据](https://pypi.org/pypi/semgrep/1.187.0/json)。
- 发行固定文件：[MCP / Guardian README](https://raw.githubusercontent.com/semgrep/semgrep/082ca45478ee4dcc4275d805c0325a7fcd509990/cli/src/semgrep/mcp/README.md)、[server.py](https://raw.githubusercontent.com/semgrep/semgrep/082ca45478ee4dcc4275d805c0325a7fcd509990/cli/src/semgrep/mcp/server.py)、[utils.py](https://raw.githubusercontent.com/semgrep/semgrep/082ca45478ee4dcc4275d805c0325a7fcd509990/cli/src/semgrep/mcp/utilities/utils.py)、[tracing.py](https://raw.githubusercontent.com/semgrep/semgrep/082ca45478ee4dcc4275d805c0325a7fcd509990/cli/src/semgrep/mcp/utilities/tracing.py)、[LICENSE](https://raw.githubusercontent.com/semgrep/semgrep/082ca45478ee4dcc4275d805c0325a7fcd509990/LICENSE)。
- 当前官网：[托管 MCP](https://docs.semgrep.dev/mcp/overview)、[认证与只读 URL](https://docs.semgrep.dev/mcp/authentication)、[工具范围](https://docs.semgrep.dev/mcp/tools)、[Multimodal](https://docs.semgrep.dev/semgrep-multimodal/overview)、[metrics](https://docs.semgrep.dev/metrics)、[11-12 MCP 公告](https://semgrep.dev/blog/2026/semgrep-mcp-server/)。Cloud 文档不作为旧 CLI 的固定功能契约。
