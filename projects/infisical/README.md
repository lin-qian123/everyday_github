<!-- markdownlint-disable MD013 -->

# infisical：为应用和 AI Agent 管理凭据与访问

- 上游：[Infisical/infisical](https://github.com/Infisical/infisical)，repository ID `521655652`；分类：Agent 框架与技能生态。
- 核查：2026-12-06（Asia/Shanghai）；官方综合 / TypeScript daily **+513**，API 累计 **31,928 stars / 2,721 forks / 897 open issues**，后者含 PR。
- 版本：最新正式发行 [v0.167.23](https://github.com/Infisical/infisical/releases/tag/v0.167.23)，2026-12-04 UTC 发布，tag commit `9e9493b037fd86566ba61561c6d06420885b0e05`；main `bcaa9eb00f7635c55750b44591fcea2faa40797f`。下文固定文件来自 main，不自动代表 tag 或 CLI 发布包。
- 证据：官方 API、根目录、完整 docs 子树与指定文件静态抽查。全仓 recursive tree 获取失败，未完成全仓审计，也未部署、接入凭据或实测权限。

## 定位

Infisical 将 secrets、证书、KMS、特权访问和 Agent 访问放在同一平台。与本仓 AI 主题直接相关的是 **Agent Vault**：让 Agent 通过代理调用 API / MCP 等服务，由代理附加真实凭据；这与把 secrets 注入进程环境的普通用法是不同路径。[项目说明](https://raw.githubusercontent.com/Infisical/infisical/bcaa9eb00f7635c55750b44591fcea2faa40797f/README.md)

它适合已有多个 Agent、环境或业务服务，需要集中限制访问、撤销授权和查看记录的团队。它提供访问基础设施，任务规划和业务正确性仍由 Agent 应用承担。v0.167.23 的变更包括 MCP 审计日志工具等；“最近发行”不表示 Agent Vault 今日首次开源。

## 用法

建议先用测试项目走完 [Agent Vault quickstart](https://raw.githubusercontent.com/Infisical/infisical/bcaa9eb00f7635c55750b44591fcea2faa40797f/docs/documentation/platform/agent-vault/quickstart.mdx)：

1. 创建 Agent Vault 项目，登记目标服务的 host、认证方式和测试凭据；用 access bundle 组合本次任务所需服务。
2. 在 Agent 之外运行编排程序和代理，分别保管创建 session 的身份及 proxy token；Agent 仅取得限时 session token。
3. 将 Agent 网络出口限制到代理，并配置服务级限制、代理 traffic policy 和 session 到期 / 撤销。完成后检查实际请求与拒绝记录。
4. 先验证只读查询，再独立验证写入、取消、失联和撤销；正式业务账户采用单独授权和恢复方案。

自托管入口见 [官方部署说明](https://infisical.com/docs/self-hosting/overview)。仓库的 [Compose 示例](https://raw.githubusercontent.com/Infisical/infisical/bcaa9eb00f7635c55750b44591fcea2faa40797f/docker-compose.prod.yml)使用应用 `latest`、未固定的 Redis 镜像和 `80:8080` 端口映射；[示例环境](https://raw.githubusercontent.com/Infisical/infisical/bcaa9eb00f7635c55750b44591fcea2faa40797f/.env.example)明确标有不可用于生产的示例加密 / 认证密钥和数据库口令。先替换样例、固定镜像、配置网络与备份，再启动。仅复制 `.env` 并运行默认 Compose 不能视为生产部署验收。

本轮未执行这些步骤，亦未下载镜像或 CLI 制品。Server tag、CLI 版本和具体套餐功能应分别记录；main 文档不是已安装包的行为证明。

## 原理

[架构文档](https://raw.githubusercontent.com/Infisical/infisical/bcaa9eb00f7635c55750b44591fcea2faa40797f/docs/documentation/platform/agent-vault/how-it-works.mdx)将四个角色分开：Infisical 保存真实凭据；编排程序选择 access bundle 并创建 session；Agent 携 session token 请求代理；代理取得真实凭据并在请求出口附加认证。隔离的关键是 Agent 不能读取编排身份和 proxy token，也不能绕过代理直连服务。

[代理文档](https://raw.githubusercontent.com/Infisical/infisical/bcaa9eb00f7635c55750b44591fcea2faa40797f/docs/documentation/platform/agent-vault/proxies.mdx)说明：默认 **Any host** 会转发任意目标，仅对匹配服务附加凭据；**Service hosts only** 才限制为 session 服务覆盖的 host，另可配置例外。服务的 method / path 规则还需独立配置。代理默认每 60 秒轮询设置，可设 10–300 秒，因此不能把撤销描述为任意拓扑下瞬时生效。

[Session logs](https://raw.githubusercontent.com/Infisical/infisical/bcaa9eb00f7635c55750b44591fcea2faa40797f/docs/documentation/platform/agent-vault/session-logs.mdx)记录请求时间、method、host、path、状态及代理结果。HTTP 不记 body、headers、query；MCP 不记工具参数和结果。数据库 / SSH 则有单独的语句、命令及有限输入输出记录口径，不能把 HTTP 的日志边界推广到所有协议。

## 价值

- 将真实服务凭据与 Agent 运行环境分离，减少 Agent 直接读取长期密钥的机会。
- 用 bundle 和限时 session 把任务需要的访问集中表达，便于任务结束后撤销及对账。
- 把 brokered、passthrough、blocked、error 分开，帮助判断请求是否真正经过凭据代理；这些状态不证明业务操作正确完成。
- 对支持的 Anthropic / OpenAI API 可统计 token 和估算费用，便于排查用量；它按公开 API 标价估计，可能漏计未知用量 / 未知价格、搜索费，也不等于订阅套餐账单。

以上为固定文档所述用途及工程判断，本轮未测量密钥泄漏减少比例、吞吐、可用性或真实账单误差。

## 风险边界

1. **无真实服务密钥仍然有权限。** 泄露 session token 的人，在到期 / 撤销前可取得同样的 session 访问；授权 API 仍可能被用于错误写入或读取业务数据。代理不代替业务权限和任务审批。
2. **拓扑决定隔离是否成立。** 文档说明常见 HTTP 代理连接会以明文 HTTP 传 session token，适用于受控私网；不同托管 sandbox / SOCKS5 拓扑另有方案。不能将普通共享代理直接暴露公网，也不能让 Agent 与 proxy / orchestrator 共享可读凭据。
3. **默认转发不是网络白名单。** Any host、例外 host 和外部网络规则需要一起核验；代理只是流量路径的一部分。
4. **日志有覆盖与隐私边界。** 缓冲区满时可丢行并记录丢失数量；MCP 解析失败可能只显示路径。HTTP 不存参数不表示数据库语句、SSH 输出或 path 没有敏感内容，保留与读取权限须按实际协议配置。
5. **许可分层。** [根 LICENSE](https://raw.githubusercontent.com/Infisical/infisical/bcaa9eb00f7635c55750b44591fcea2faa40797f/LICENSE)对一般内容采用 MIT Expat，但排除 `ee/` 与第三方组件；[backend/src/ee/LICENSE.md](https://raw.githubusercontent.com/Infisical/infisical/bcaa9eb00f7635c55750b44591fcea2faa40797f/backend/src/ee/LICENSE.md)列出企业条款。API 的 NOASSERTION 和根 package.json 的 ISC 字段均不足以替代这些实际文件；不可概括成“全部功能 MIT 免费”。

## 补充建议

- 建立测试矩阵：许可 host / 非许可 host、读 / 写 method、路径越界、过期与撤销、代理失联、设置轮询期间、日志丢行。记录请求结果与实际业务副作用。
- 对编排身份、proxy token、session token 分别存储与轮换，明确各自能扩大访问的范围；将 Agent 文件 / 网络隔离作为独立部署检查。
- 保存固定 Server / CLI / 镜像版本、数据库和加密密钥的受控备份，先在副本中演练恢复和升级。
- 对日志和费用建立覆盖分母：总请求、可解析 MCP、未知 token、无价格项目、丢行数；用服务账单和业务审计核对。

## 参考资料

- [上游仓库](https://github.com/Infisical/infisical)、[API 元数据](https://api.github.com/repos/Infisical/infisical)、[正式发行 v0.167.23](https://github.com/Infisical/infisical/releases/tag/v0.167.23)。
- [main 固定 README](https://raw.githubusercontent.com/Infisical/infisical/bcaa9eb00f7635c55750b44591fcea2faa40797f/README.md)、[Agent Vault 官方入口](https://infisical.com/docs/documentation/platform/agent-vault/overview)。
- [架构与隔离](https://raw.githubusercontent.com/Infisical/infisical/bcaa9eb00f7635c55750b44591fcea2faa40797f/docs/documentation/platform/agent-vault/how-it-works.mdx)、[代理策略](https://raw.githubusercontent.com/Infisical/infisical/bcaa9eb00f7635c55750b44591fcea2faa40797f/docs/documentation/platform/agent-vault/proxies.mdx)、[日志与费用](https://raw.githubusercontent.com/Infisical/infisical/bcaa9eb00f7635c55750b44591fcea2faa40797f/docs/documentation/platform/agent-vault/session-logs.mdx)。
