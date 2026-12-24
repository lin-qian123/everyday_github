<!-- markdownlint-disable MD013 -->

# OpenIDEA：Rust IDE 中的编码 Agent 与语义工具

## 定位

[l0ng-ai/openidea](https://github.com/l0ng-ai/openidea) 是采用 IntelliJ IDEA 式键位、工具窗口和搜索习惯的跨平台 IDE，提供编辑、调试、Git、终端、数据库及编码 Agent 工作台。它不隶属于 JetBrains，也不自带模型账号；AI 能力通过用户已有的 CLI、登录和服务接入。

2026-12-25 API 快照：repository ID **1428347546**，累计 **17,008 stars / 1,688 forks / 585 open issues**；TypeScript daily **+310**。本页固定 main [a8c48aa](https://github.com/l0ng-ai/openidea/commit/a8c48aad37fffc69346c4dd82736a727270830ef)；完整递归树 13,176 项，仅抽查 README、构建、Agent / MCP / 账户隐私资料和指定源码，没有安装或做 IDE 性能测试。[身份 API](https://api.github.com/repos/l0ng-ai/openidea)

## 用法

上游提供 macOS、Windows、Linux 发行包。macOS 的安装示例如下，本轮未执行：

```bash
brew install --cask l0ng-ai/tap/openidea
```

正式 **0.1.63** 发布于 **2026-12-24 23:03:51 UTC，即北京时间 12-25 07:03:51**。tag 固定为 `7e204e1`；main 与它分叉，比较显示 **ahead 47 / behind 2**，不能把主线全部功能写成正式版功能。本文 Agent 文档在两处提交内容相同，MCP 文档存在差异；安装后仍须按实际版本复核。[正式发行](https://github.com/l0ng-ai/openidea/releases/tag/v0.1.63)、[tag / main 比较](https://github.com/l0ng-ai/openidea/compare/7e204e15aed6c2305d36e565c8133a2b03639484...a8c48aad37fffc69346c4dd82736a727270830ef)

在可信的小项目中，先确认代码导航和构建，再从 Agents 新建任务，选择已安装并登录的 Agent。任务可直接使用 checkout 或新建 worktree；后者隔离工作目录里的修改，不隔离进程权限。源码构建另需 Rust >=1.96、Node 22.x >=22.22.2、pnpm 11，以及平台工具链。[Agent 指南](https://github.com/l0ng-ai/openidea/blob/a8c48aad37fffc69346c4dd82736a727270830ef/docs/en/guide/agents.mdx)、[构建要求](https://github.com/l0ng-ai/openidea/blob/a8c48aad37fffc69346c4dd82736a727270830ef/docs/en/contribute/setup.mdx)

## 原理

应用采用 Tauri 2：Rust 后端负责 IDE 服务，React / TypeScript 前端承载交互；LSP / DAP 用于语言语义和调试集成。Agent 面板组织任务、会话、diff 和批准。通用 Agent 可通过 ACP 接入，但 Claude Code 使用 stream-json、Codex 使用 app-server 原生协议，不能把所有接入都简化成同一种 ACP 适配。[架构与构建](https://github.com/l0ng-ai/openidea/blob/a8c48aad37fffc69346c4dd82736a727270830ef/docs/en/contribute/setup.mdx)、[接入协议](https://github.com/l0ng-ai/openidea/blob/a8c48aad37fffc69346c4dd82736a727270830ef/docs/en/guide/agents.mdx)

独立 MCP 服务让外部 Agent 调用搜索、符号导航、文件修改、运行 / 调试、HTTP 和数据库等 IDE 工具。固定 main 文档描述默认关闭；开启后默认监听 loopback、要求 bearer token，并对 Host / Origin 作限制。远程监听、持久 token、后台项目和自动化工具分别扩展可访问范围。[固定 MCP 指南](https://github.com/l0ng-ai/openidea/blob/a8c48aad37fffc69346c4dd82736a727270830ef/docs/en/guide/mcp.mdx)

## 价值

- 让习惯 IntelliJ 工作流的人在同一界面里连接语言工具、终端和多个 Agent。
- Agent 可以利用 IDE 的符号与项目结构信息，减少仅依靠文本搜索的上下文损失。
- 会话、diff 与 worktree 方便检查并行修改；实际收益取决于语言分析覆盖和项目规模。

## 风险边界

**新任务默认权限需要主动检查。** 固定 Agent 文档写明：某 Agent 运行过任务后，新任务默认进入可批准全部操作的模式，例如 Claude bypass、Codex Full access；要改变它，需要在 Settings › Agents › Permissions › New tasks start 选择 Asking for approval。IDE 的项目可信状态、Codex 自己的项目信任与 Agent 执行模式是三项不同设置。[权限与信任](https://github.com/l0ng-ai/openidea/blob/a8c48aad37fffc69346c4dd82736a727270830ef/docs/en/guide/agents.mdx)

**MCP 的鉴权不等于只读。** 工具集中有写文件、命令和运行配置，访问 token 的持有者获得的是工具能力。默认端口 26371，每次启动默认更换 token；改 LAN / 全地址监听或保留 token 后，要重新检查客户端、项目选择及审批。这里是公开设计文档核读，没有做权限拒绝或网络隔离实验。[MCP 设置与工具表](https://github.com/l0ng-ai/openidea/blob/a8c48aad37fffc69346c4dd82736a727270830ef/docs/en/guide/mcp.mdx)

**启动基准的工作量不相同。** README 的 169 MB 对 2,011 MB USS、1.1 秒对 13.2 秒 ready，来自 Windows 11、32 核 AMD、62 GB RAM、约 770 文件的 freqtrade 项目、热缓存和五次中位数；作者同时说明 IDEA 分析 Python 更深入。不能将它外推为同等功能下的速度 / 内存保证。[固定基准](https://github.com/l0ng-ai/openidea/blob/a8c48aad37fffc69346c4dd82736a727270830ef/README.md)

**账户隐私页只覆盖可选的插件评价账户。** 它描述 GitHub 公开资料、评价 / 回复、设备登录及删除 / 备份保留，不是模型提供商、远程主机或所有 IDE 网络流量的统一政策。代码和提示发往哪里仍需按所选 Agent / provider 核查。源码采用 Apache-2.0，捆绑资产另有第三方许可。[账户政策](https://github.com/l0ng-ai/openidea/blob/a8c48aad37fffc69346c4dd82736a727270830ef/docs/en/policies/privacy.mdx)、[许可](https://github.com/l0ng-ai/openidea/blob/a8c48aad37fffc69346c4dd82736a727270830ef/LICENSE)

## 补充建议

1. 分别记录正式 tag、main 和安装包身份，先检查常用语言的导航、重构、调试及数据库工作流。
2. 首次任务前设 Asking for approval，实测拒绝、取消、恢复和项目外文件访问；备份现有 Agent 配置。
3. MCP 先保留 loopback 和短期 token，只开放所需项目；将只读查询、命令、HTTP 与真实业务连接分开验收。
4. 用自己的项目测冷 / 热启动、相同分析深度、内存、正确性和模型费用，保留失败样本。

## 参考资料

- [固定 README](https://github.com/l0ng-ai/openidea/blob/a8c48aad37fffc69346c4dd82736a727270830ef/README.md)、[正式版 Agent 文档](https://github.com/l0ng-ai/openidea/blob/7e204e15aed6c2305d36e565c8133a2b03639484/docs/en/guide/agents.mdx)
- [固定构建 manifest](https://github.com/l0ng-ai/openidea/blob/a8c48aad37fffc69346c4dd82736a727270830ef/Cargo.toml)、[第三方许可清单](https://github.com/l0ng-ai/openidea/blob/a8c48aad37fffc69346c4dd82736a727270830ef/THIRD_PARTY_LICENSES.md)
- [当日日报：榜单与平台采样](../../daily/2026-12-25/ai-hotspots.md)
