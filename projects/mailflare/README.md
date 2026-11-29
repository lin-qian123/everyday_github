<!-- markdownlint-disable MD013 -->

# mailflare：邮件、日历与 AI 助手的自托管工作区

## 定位

[hieunc229/mailflare](https://github.com/hieunc229/mailflare) 把自定义域名邮件、共享邮箱、日历、预约和文件存储放进一个工作区，并提供内置 AI 助手与外部 MCP 接口。它是带 AI 工具的业务系统，不能只按聊天客户端评估。

2026-11-30 采样：TypeScript daily **+145**；API 累计 **8,024 stars / 1,448 forks / 110 open issues**（含 PR），repository ID `1249703818`。默认 `main` 固定 SHA `b33fc54261e4e5bbf87785b3bc16d3ace9a80eb5`，提交时间 2026-11-29 18:11 UTC；`package.json` 为 **0.5.7**，Releases 列表为空。包内版本号、持续构建镜像和独立发行不是同一证据。

## 用法

先读固定版本的部署与自托管文档，选测试域名、空邮箱和独立存储。上游 Docker 路径如下；本轮仅核读，未安装、部署、修改 DNS 或收发邮件。

```sh
git clone https://github.com/hieunc229/mailflare.git
cd mailflare
git checkout b33fc54261e4e5bbf87785b3bc16d3ace9a80eb5
cp .env.docker.example .env.docker
# 先配置测试环境的收发方式、APP_URL、TLS 与持久卷，再执行：
docker compose up -d --build
```

打开部署后的 `/setup` 创建管理员并接入域名。Docker 使用持久卷中的 SQLite 与文件，也可另选数据库 / 对象存储；Cloudflare、Docker 和 Vercel 的队列、迁移与外部服务依赖不同，不能互换配置。Cloudflare 接入会涉及域名 / Email Routing 权限，应按实际资源核 token 范围。

- **内置助手**：在 Admin → Agent 配置 Workers AI 或兼容 provider。配置后聊天默认可用；每邮箱自动草稿另行开启。自定义 UI provider URL 要求公网 HTTPS；私有端点通过 `AI_BASE_URL` / `AI_API_KEY` 环境配置。
- **外部 MCP**：Settings → API keys 创建允许 MCP 的专用 key，选择邮箱和工具，经 Streamable HTTP 连接 `https://<origin>/mcp`，使用 Bearer header。无需先配置内置 AI provider，但外部客户端仍有自己的模型与数据出口。
- **动作权限**：从读取开始，草稿、整理、申请发送和日历权限分别开放。`request_send` 只创建复核请求，发送仍由 Mailflare 中的已登录用户确认；**MCP 的 `create_event` 可立即保存事件**，不能把邮件发送审批概括为所有写操作都审批。

固定助手文档与自托管文档的 MCP 菜单名称不同；以目标 UI 核验入口，并以实际 key scope / 工具列表确认权限。

## 原理

邮件由 SMTP、Cloudflare relay 或其他收发 provider 进入业务存储；助手在所选邮箱范围检索、起草和提出操作。MCP 鉴权把 key 的 scope、所选邮箱与 key 所有者当前访问权组合起来，别名共享父邮箱；管理 key 的域名 / 账户权限与邮件正文权限分开。

固定 `requestAgentSend` 实现检查草稿 revision，计算含收件人、正文、附件等字段的快照 hash，并创建 15 分钟有效的审批。确认时重查 revision / hash，以条件更新领取发送任务；失败可标记 `unknown`，防止直接重复发送。这里的 `sent` 返回还可能带 `scheduled=true`，不等于收件方已投递成功，也不是端到端 exactly-once 证明。

日历另有读 / 写权限：内置助手的创建是提案，MCP 创建立即保存；更新 / 删除在两条路径都走提案。固定文档说更新 / 删除作用于整个重复事件系列，工具记录参会人但不发送邀请 / 取消通知；时间要求带 offset 的绝对 ISO 8601，查询区间最多 90 天。

## 价值

适合希望把共享邮箱、检索、草稿复核和预约串起来的小团队；工具范围与复核快照比只靠提示词约束更便于检查。可自选存储和模型出口，也方便用无敏感邮件建立测试集。

“替代 Google Workspace”“免费收发”和送达能力属于产品定位 / 条件性宣传。收发服务、存储、模型、运维与商业计划仍有各自限制，本轮未测送达率、成本或团队替代效果。

## 风险边界

| 议题 | 已核事实与限制 |
| --- | --- |
| 数据出口 | 自托管不自动阻止邮件正文、附件或工具结果发往 AI / 邮件 provider；服务端保存模型 key 不代表内容不外发。 |
| 写权限 | 邮件发送需复核，但 MCP 日历创建可直接写；邮件整理、管理工具与事件系列影响须单独配置。 |
| 提示注入 | 邮件是第三方输入；源码对外部内容作提示标记，仍需用恶意邮件、收件人变更和附件测试真实行为。 |
| 重启恢复 | Docker 普通 jobs 在内存，重启后不重排；未解析入站原文可能被 24 小时清理，未发送的定时 / undo-send 邮件不会自动发送。AI 自动草稿另有 SQLite 记录和本地调度重试，不能混为同一恢复保证。 |
| 升级回退 | `latest` 和同版本镜像 tag 可移动；自托管文档举 0.5.5，固定 manifest 已是 0.5.7。迁移只向前，换回旧镜像还需恢复迁移前备份；本轮未核镜像 digest。 |
| Relay / TLS | 当前提交修复非 ASCII 邮件头的签名一致性；`INBOUND_REQUIRE_SIGNED_HEADERS=1` 要在 relay 更新后开启。SMTP listener 默认未配 STARTTLS 证书，不能称默认全链路加密。 |
| 许可与服务 | 根 LICENSE 的项目声明为 AGPL v3 或后续版本；API 简称 AGPL-3.0。代码许可、托管计划、收发 / 模型条款分别核对。 |

## 补充建议

1. 固定源码 SHA 与镜像 digest，用测试域名走通入站、草稿修改后重新复核、定时发送、`unknown` 对账与撤权。
2. 分别演练普通队列和自动草稿在重启后的恢复，再演练迁移前备份 / 旧镜像恢复；不要只检查卷存在。
3. 对邮箱、日历、管理 MCP 使用分开的最小 scope key，测试别名、共享邮箱、事件系列与收件人快照。
4. 记录真正的模型数据出口、收发成功 / 退信、总体费用与人工修改率，再判断是否替换既有工作区。

## 参考资料

- [仓库 API](https://api.github.com/repos/hieunc229/mailflare)、[Releases](https://github.com/hieunc229/mailflare/releases)。
- 固定文件：[README](https://raw.githubusercontent.com/hieunc229/mailflare/b33fc54261e4e5bbf87785b3bc16d3ace9a80eb5/README.md)、[package.json](https://raw.githubusercontent.com/hieunc229/mailflare/b33fc54261e4e5bbf87785b3bc16d3ace9a80eb5/package.json)、[LICENSE](https://raw.githubusercontent.com/hieunc229/mailflare/b33fc54261e4e5bbf87785b3bc16d3ace9a80eb5/LICENSE)。
- 固定指南：[部署](https://raw.githubusercontent.com/hieunc229/mailflare/b33fc54261e4e5bbf87785b3bc16d3ace9a80eb5/docs/deployment.md)、[Docker 与恢复](https://raw.githubusercontent.com/hieunc229/mailflare/b33fc54261e4e5bbf87785b3bc16d3ace9a80eb5/docs/self-hosting.md)、[助手 / MCP](https://raw.githubusercontent.com/hieunc229/mailflare/b33fc54261e4e5bbf87785b3bc16d3ace9a80eb5/docs/email-assistant-and-mcp.md)、[安全说明](https://raw.githubusercontent.com/hieunc229/mailflare/b33fc54261e4e5bbf87785b3bc16d3ace9a80eb5/docs/security.md)。
- 固定实现：[MCP 鉴权](https://raw.githubusercontent.com/hieunc229/mailflare/b33fc54261e4e5bbf87785b3bc16d3ace9a80eb5/src/lib/mcp/auth.ts)、[工具注册](https://raw.githubusercontent.com/hieunc229/mailflare/b33fc54261e4e5bbf87785b3bc16d3ace9a80eb5/src/lib/mcp/server.ts)、[发送审批](https://raw.githubusercontent.com/hieunc229/mailflare/b33fc54261e4e5bbf87785b3bc16d3ace9a80eb5/src/lib/agent/approvals/utils.ts)。
