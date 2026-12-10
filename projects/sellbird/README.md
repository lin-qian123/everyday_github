<!-- markdownlint-disable MD013 -->

# sellbird

## 定位

Sellbird 从公司发现、联系人与地址验证，接到邮件草拟、审批、发送和回复处理。0.5 把操作卡片和控制台接入 Claude Code、Claude desktop、Codex；程序本地保存数据，通过订阅 CLI 调用模型，但业务发现、地址验证与邮箱仍是独立联网服务。

- 上游：[ethanplusai/sellbird](https://github.com/ethanplusai/sellbird)，仓库 ID `1179388779`，沿用已核身份的原目录；旧名 Harvey 不指同名法律 AI 产品。
- 2026-12-11（Asia/Shanghai）约 07 时：API 累计 stars / forks / open issues（含 PR）**10,310 / 2,062 / 152**。本轮十个 daily 榜未见它，不沿用昨日增星。[API](https://api.github.com/repos/ethanplusai/sellbird)
- 正式 [v0.5.0](https://github.com/ethanplusai/sellbird/releases/tag/v0.5.0)，GitHub 发布于 UTC 11-25，tag commit `8c743f1c475f61f7b2c04e50501cf6938a126ed6`；CHANGELOG 标 11-24，两种日期保留。主线 `6b118c61ce5a855268708a26264b0288fe2ee258` 领先 6 commits，manifest 仍为 0.5.0，不能由相同版本号推断代码一致。
- 分类：`办公、商业与行业应用`。当前 `AGPL-3.0-only`，历史 0.3.x 及以前 MIT 与 NOTICE 分开看；官网托管产品的电话、日历与整套销售服务不能直接归入此开源 checkout。[包配置](https://github.com/ethanplusai/sellbird/blob/6b118c61ce5a855268708a26264b0288fe2ee258/pyproject.toml)、[官网创作者说明](https://sellbird.ai/creators/)

## 用法

需要 Python **3.11+**、已登录且兼容的 Claude / Codex CLI。下面固定的是含未发行修复的本轮主线，只作安装参考；本轮未执行、未读凭据或连接邮箱。

```bash
git clone https://github.com/ethanplusai/sellbird.git
cd sellbird
git checkout 6b118c61ce5a855268708a26264b0288fe2ee258
python -m venv .venv
source .venv/bin/activate
python -m pip install -e .
cp .env.example .env
```

先用虚构产品、`.test` 联系人与测试邮箱核草稿和队列，再分阶段配置真实服务。`sellbird train <网址>` 联网并写产品配置，`signals --confirm free` 确认线索，`discover` 找公司，`dashboard` 启动本地控制台，`run` 启动循环；这些命令不是只读演示。`sellbird connect` 会发现本机宿主、展示修改并在确认后写 MCP 配置与备份，已有宿主要按文档重启 / 新建会话。[README](https://github.com/ethanplusai/sellbird/blob/6b118c61ce5a855268708a26264b0288fe2ee258/README.md)、[MCP 配置写入](https://github.com/ethanplusai/sellbird/blob/6b118c61ce5a855268708a26264b0288fe2ee258/sellbird/mcp_install.py)

## 原理

- **确定性循环与文本模型。** 程序处理公司、邮箱、队列和预算；模型 CLI 返回文本。订阅可用额度、CLI 版本和隔离配置要分别核，不能由“没有模型 API key”推出免费、离线或无限额度。
- **三种身份。** dashboard user token、MCP agent token、Agent 打开的 pane session 权限不同。`AgentPolicy` 对 agent 身份做路径 allowlist：可读、提议 / 草拟、记录阶段和暂停等，不能批准、购买、恢复发送；扩展还能追加 agent routes 和 MCP tools，因此默认表不是全部安装的固定边界。[策略实现](https://github.com/ethanplusai/sellbird/blob/6b118c61ce5a855268708a26264b0288fe2ee258/sellbird/agent_policy.py)、[MCP server](https://github.com/ethanplusai/sellbird/blob/6b118c61ce5a855268708a26264b0288fe2ee258/sellbird/mcp_server.py)
- **卡片、登录与操作分层。** 卡片只展示和导航；`dashboard_open` 提供两分钟内一次性兑换的登录码，兑换后 pane session 为 12 小时。关闭 Agent 访问或重启控制台会使 pane 失效。卡片 fallback 的短期 navigation pass 只能切换已打开的页面，不是 dashboard token。[0.5 正式文档](https://github.com/ethanplusai/sellbird/blob/8c743f1c475f61f7b2c04e50501cf6938a126ed6/docs/agent-app.md)、[鉴权实现](https://github.com/ethanplusai/sellbird/blob/6b118c61ce5a855268708a26264b0288fe2ee258/sellbird/dashboard_auth.py)
- **Outbox。** 默认 approval，发送前再核收件人、地址可投递性、模板和链接等规则；autopilot 允许自动批准，但可疑链接 / 电话 / 付款请求或指令泄露内容仍可能被 hold。回到 approval 会收回尚未发送的自动批准项，人工批准项保留。[发送文档](https://github.com/ethanplusai/sellbird/blob/6b118c61ce5a855268708a26264b0288fe2ee258/docs/approval-and-sending.md)、[sender](https://github.com/ethanplusai/sellbird/blob/6b118c61ce5a855268708a26264b0288fe2ee258/sellbird/agents/sender.py)

## 价值

把线索依据、草稿、审批和回复放到可追溯流程，并能停在验证后导出 CSV。0.5 的 Agent 卡片适合先看“哪些需要人处理”，减少切换界面。有效回复、会议质量、退信、退订、错误事实和人工审核时间应共同评估；stars、演示、发现的公司数不能证明销售收益。

## 风险边界

- **MCP 禁批不等于 Agent 无法点击批准。** 正式 0.5 文档明确：pane 是用户会话，驱动它的人或 Agent 可以点 Approve。`_yours_alone` 另挡重新开放 Agent、恢复发送、开启 autopilot、连接 / 移除 Agent 等扩大权限动作。不要把“始终由你点击”的宣传语理解为完整 UI 自动化隔离；应在有人看护时使用 pane，用完登出。[pane 说明](https://github.com/ethanplusai/sellbird/blob/8c743f1c475f61f7b2c04e50501cf6938a126ed6/docs/agent-app.md)、[控制台实现](https://github.com/ethanplusai/sellbird/blob/6b118c61ce5a855268708a26264b0288fe2ee258/sellbird/dashboard.py)
- **本机权限和密钥仍敏感。** 控制台默认 `127.0.0.1:5555`，检查 Host、Origin、Bearer；user / agent token 分文件保护，同一 OS 用户仍能读配置和数据库。应用内 Agent allowlist 不会收窄其另有的 shell、浏览器或邮件工具。[安全边界](https://github.com/ethanplusai/sellbird/blob/6b118c61ce5a855268708a26264b0288fe2ee258/SECURITY.md)
- **主线 SMTP 修复尚未单独发行。** CHANGELOG 的 Unreleased 写明：过去 IMAP 登录失败可能被当作无回复，漏读退订后仍发跟进；现在读取错误会 hold sending，并避免待发草稿阻塞找客户 / 写作。不能把这一修复直接归入 v0.5.0 tag；需要在选定 checkout 验证收件失败、部分读取和恢复。[CHANGELOG](https://github.com/ethanplusai/sellbird/blob/6b118c61ce5a855268708a26264b0288fe2ee258/CHANGELOG.md)、[发送状态](https://github.com/ethanplusai/sellbird/blob/6b118c61ce5a855268708a26264b0288fe2ee258/sellbird/sending_mode.py)
- **暂停有提供方边界。** 本地 approval / pause 不会暂停已经在 Instantly 运行的 campaign，需到 Instantly 另停；提供方接受发送但本机未落库等不确定结果要对账，不能盲目重试。事实规则无法判断每个商业陈述，异步预约组件或其他网页会使“没有预约入口”等判断失真。
- **社媒台账不控制外部连接器。** 开源 Social 默认关闭，只存草稿 / 审批 / posted 记录，不存社媒登录或自己发帖；若 Agent 自己有社媒工具，Sellbird 无法强制它只发批准内容。[Social 原文](https://github.com/ethanplusai/sellbird/blob/6b118c61ce5a855268708a26264b0288fe2ee258/docs/social.md)
- **成本、数据和功能分开核。** 提示仍到模型服务，邮箱、验证、发现、短信和 webhook 有各自数据出口与费用；新短信需服务凭据及逐人同意记录。官网创作者页把托管整套服务与自托管区分，不能用电话演示证明本地版能力。主 README 披露 TrulyInbox 推广链接可能有佣金，不把推荐服务清单当作独立比较。

## 补充建议

用虚构数据测试 agent / pane / user 三种身份对同一动作的拒绝与允许，检查过期登录码、登出、扩展 routes 和 MCP 配置恢复。再测 SMTP 收件失败 / 退订 / hold 恢复、approval / autopilot 切换、Instantly 外部残留和发送结果未知。升级前停进程并备份 SQLite、配置、token 与宿主 MCP 配置；首次启动会迁移表和旧 Harvey 文件，发行方的回滚可读声明需要在副本上验证。

本轮核元数据、345 项非截断 tree、tag / 主线比较及指定文件，没有安装运行、接业务账号、调用模型、发送邮件 / 短信 / 社媒或验证实际收益。宿主支持表中的 Checked 是上游自报：Codex 卡片 / pane、Claude desktop pane 有记录，Claude desktop 卡片及 ChatGPT desktop 等仍有未验项，不转写成全宿主验收。

## 参考资料

- [v0.5.0 发行说明](https://github.com/ethanplusai/sellbird/releases/tag/v0.5.0)、[tag 与本轮主线比较](https://github.com/ethanplusai/sellbird/compare/8c743f1c475f61f7b2c04e50501cf6938a126ed6...6b118c61ce5a855268708a26264b0288fe2ee258)
- [LICENSE](https://github.com/ethanplusai/sellbird/blob/6b118c61ce5a855268708a26264b0288fe2ee258/LICENSE)、[官网](https://sellbird.ai/)；其余固定 SHA 来源按用途链接于各节。
