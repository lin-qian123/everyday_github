<!-- markdownlint-disable MD013 -->

# OpenSRE（Tracer-Cloud/opensre）

> 上游：[Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre) · 分类：办公、商业与行业应用 · 更新：2026-12-03（Asia/Shanghai）。原位更新 10 月档案；核完整非截断 tree、指定源码和文档，未运行 Agent、连接 Actions / 生产系统、写 PR 或复跑上游测试。

- 官方综合 daily：**+303 stars**；API 累计 **17,577 stars / 2,393 forks / 39 open issues**（含 PR）。repository ID：`1133141258`。
- 最新非预发行 **v0.1.2026.12.2**（12-02 UTC）；该 tag 与默认 main 均落到 `804081b3dd58c423b07299e0cf43d6f6096f53fb`（11-30 UTC）。main-build 另属滚动预发行，日期版号不证明当天有新源码。
- Apache-2.0；源码 `pyproject.toml` 仍声明 `0.1`、Python **>=3.12**；项目仍标 **public alpha**。

## 定位

OpenSRE 当前首页重点转向 CI/CD 可靠性：读取 GitHub Actions 失败、区分 CI 与代码原因、生成修复并推送给人审查。它仍保留跨日志、指标、trace、云和 incident 系统调查能力；可以做只读分析，也能执行修复和排程，两种工作流权限不同。

## 用法

官方 Release 提供日期版安装；先下载并审阅安装器、选择目标平台及固定发行，再启动 CLI。默认 README 安装命令取最新 main，不能当成固定稳定版本。交互启动 `opensre` 需有效账户，首次激活 hosted model；源码 / 自托管路径另配 provider 和环境。

在已正确配置的测试环境，先只读提问：

```bash
opensre --json ask "summarize CI reliability for OWNER/TEST_REPO"
```

CI 文档把 Actions 读取与 PR 修复分开：后者需要对应仓库 Contents / Pull requests 写权限。Headless 模式的 mutating / external / 未声明副作用工具默认拒绝，按单次 `--allowed-tool` 授权；根 `--yes` 不授权 Agent 工具。不要把这个默认行为套到交互 REPL。

交互 REPL 源码默认 **Auto High**，应先核 `/auto`；需要逐工具审阅时用 `/auto off`。High 下多数动作不问，但 `execute_python_code` 有各级都确认的特例；这些选项不构成宿主文件、shell 或凭据沙箱。

## 原理

围绕一次调查建立 session，抓取失败检查、近期提交、部署、日志和指标，在可选标识符遮罩后进入工具调用循环，输出证据回链。CI 修复可调用编码 Agent、改文件、提交并推送 PR 分支，再等待检查；文档所述 repair loop 最多三次 push / 十分钟，不是普通问答无副作用的延伸。

审批由具体 host 和工具级别决定；调度、网关和本机 shell 也有不同执行边界。配置还包含 prompt / response 日志及统计 sink，不能只凭“用自己的模型”判断上下文、日志和凭据的实际去向。

## 价值

对反复失败、依赖多处证据的 CI，可把历史分析、修复轨迹和检查结果连成可审阅记录；一次只读提问适合作为接入起点。现有生产故障 connector 便于关联上下文，但根因准确率、flaky 识别、节省工时和修复后的行为正确仍需团队自己的故障集评价。

## 风险边界

- **修复会真实写入。** 文档称修复拒绝 fork PR、不直接推受保护分支；这是已读设计约束，未做对抗或权限实验。交互默认 High、headless allowlist、网关审批应分别配置，不能用“供你 review”推断 push 前总有人确认。
- **日志与模型出口。** 首次 hosted 激活、云 provider、MCP 和 connector 均可能发送上下文；optional masking 不保证自由文本全脱敏。README 的 first-party analytics / Sentry 默认 opt-out，可用 `OPENSRE_NO_TELEMETRY=1` 快速关闭相应遥测。
- **本地日志单独管理。** 当前 `PromptLogConfig` 默认启用本地日志、PostHog sink 配置与 redaction；实际上传还受统计层控制。`OPENSRE_PROMPT_LOG_DISABLED=1` 控制该日志功能，`OPENSRE_PROMPT_LOG_LOCAL_DISABLED=1` 控制本地副本；关上传不等于清理既有历史、session 或 prompt 文件。
- **修复范围有限。** [PR #7174](https://github.com/Tracer-Cloud/opensre/pull/7174)已合并，处理 patch staging 的文件创建方式及网关 gh / Node pin；作者报 80 个相关测试通过，本轮未复跑，不扩写成全系统安全认证。
- **alpha 与版本口径。** 日期 Release、main-build 和源码 `0.1` 不同；部署、依赖与二进制制品分别固定。日志和代码也可能携带不可信指令，工具权限、预算、回滚和人工责任仍须落实。

## 补充建议

先给只读 Actions token 和合成 CI 故障，比较真实根因、证据完整性、误判、成本及退出状态；JSON `status` 和检查通过也不能替代测试覆盖及业务正确。再在可丢弃仓库验证一次修复 push、审批拒绝、重复重试、超时、fork / protected branch 及恢复路径。排程和生产 remediation 分别验收后再启用；保留可审阅 diff 和最终检查证据。

## 参考资料

- [API 身份](https://api.github.com/repos/Tracer-Cloud/opensre)、[固定 README](https://raw.githubusercontent.com/Tracer-Cloud/opensre/804081b3dd58c423b07299e0cf43d6f6096f53fb/README.md)、[v0.1.2026.12.2](https://github.com/Tracer-Cloud/opensre/releases/tag/v0.1.2026.12.2)、[源码 manifest](https://raw.githubusercontent.com/Tracer-Cloud/opensre/804081b3dd58c423b07299e0cf43d6f6096f53fb/pyproject.toml)。
- [CI/CD 能力与写入](https://raw.githubusercontent.com/Tracer-Cloud/opensre/804081b3dd58c423b07299e0cf43d6f6096f53fb/docs/cicd/overview.mdx)、[headless 审批 / JSON](https://raw.githubusercontent.com/Tracer-Cloud/opensre/804081b3dd58c423b07299e0cf43d6f6096f53fb/docs/guides/headless-cli.mdx)、[REPL 默认级别与特例](https://raw.githubusercontent.com/Tracer-Cloud/opensre/804081b3dd58c423b07299e0cf43d6f6096f53fb/config/constants/repl_autonomy.py)。
- [可选 masking](https://raw.githubusercontent.com/Tracer-Cloud/opensre/804081b3dd58c423b07299e0cf43d6f6096f53fb/docs/platform/masking.mdx)、[prompt log 配置](https://raw.githubusercontent.com/Tracer-Cloud/opensre/804081b3dd58c423b07299e0cf43d6f6096f53fb/config/prompt_log.py)、[sink 记录代码](https://raw.githubusercontent.com/Tracer-Cloud/opensre/804081b3dd58c423b07299e0cf43d6f6096f53fb/infrastructure/analytics/prompt_log/recorder.py)。
- [安全说明](https://raw.githubusercontent.com/Tracer-Cloud/opensre/804081b3dd58c423b07299e0cf43d6f6096f53fb/SECURITY.md)、[LICENSE](https://raw.githubusercontent.com/Tracer-Cloud/opensre/804081b3dd58c423b07299e0cf43d6f6096f53fb/LICENSE)、[官网](https://www.opensre.com/)。
