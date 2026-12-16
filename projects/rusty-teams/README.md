<!-- markdownlint-disable MD013 -->

# rusty-teams：带可选 MCP 的非官方原生 Teams 客户端

## 定位

[danieldaeschle/rusty-teams](https://github.com/danieldaeschle/rusty-teams) 用 Rust / GPUI 提供 Teams 聊天、频道、日历与通话界面，并通过可选本地 MCP 接入 Agent。它是办公客户端与 Agent 交互入口，不是 Microsoft 官方客户端或独立大模型。

2026-12-17 综合 / Rust daily **+830**；repository ID `1409045630`。稳定版 **v0.10.1**（12-16 UTC，tag `7c0d7e3`）；另有预发行 **v0.11.0-nightly.202612161335**（`066eb32`）。本页主线抽读固定 **`70533cc`**（12-16 22:21 UTC），根 manifest 仍0.10.1，不能由该数字判断主线修复已发布。完整非截断 tree 3,002 项，本轮仅指定文件核读。

## 用法

从[发行页](https://github.com/danieldaeschle/rusty-teams/releases)选明确渠道、系统和架构，核 release notes 后安装。README列 Windows x64 / ARM64、Linux 多种包及 macOS 14+ Apple Silicon；本轮未下载或安装。macOS 目前尚未 notarize，不应为了试用盲目跳过系统提示，应先核对应发行的来源与组织使用要求。

首次登录通过独立 Teams 浏览器会话。先验证普通聊天与本地缓存，再按需求开启 Settings → MCP；默认无需开启 Agent。接入时先允许单个无敏感聊天，保持 Review before sending，确认客户端配置改动、数据范围及 MCP token；之后再考虑日历、转录和会议管理权限。

通话功能被上游明确标为不稳定，尚可能掉音、入会失败或崩溃。关键会议应保留已验证的会议工具入口。Google Calendar 是单独 OAuth 连接，涉及刷新令牌与会议写入，不能因 Teams 登录成功就认为已验收。

## 原理

- 隐藏 Teams 网页维持 Microsoft 登录态，Rust 客户端使用该会话令牌调用网页使用的 API；原生 UI、实时同步、SQLite 缓存与全文检索分层实现。非官方网页 API 变化会影响兼容性。
- 本地主线 MCP policy 默认 `enabled=false`，聊天 / 频道访问为 None、write=false、review=true，日历 / 转录 / 会议开关也关闭。
- MCP 鉴权中间件检查 loopback Host、可选 Origin 与 Bearer token；32字节随机 token 存在本地 store 元数据。它不等于云端模型的数据保留或整机同用户隔离。
- 主线 Linux / macOS Chromium 登录浏览器已改 DevTools pipe；Firefox、WSL、显式调试端口 / 用户自启 endpoint 仍有端口路径。相应 ADR 状态仍写 proposed，但本轮提交与 config 的 uses_pipe 逻辑已包含实现；不把文档状态单独当运行证明。

## 价值

把聊天、缓存检索与草稿审阅放在同一原生工作台，适合评估“Agent 读指定会话 → 形成可审阅建议”的办公流。是否比官方客户端更省资源、通话质量是否达标、企业租户能否长期使用，仍需同设备、同账户条件下测试；本轮未作性能或兼容性实测。

## 风险边界

| 边界 | 已核事实与含义 |
| --- | --- |
| 默认审核不是永远不能发送 | README概括“agents never do”，但主线 write_message / add_reaction 在 review 关闭或当前会话获限时 free-writing 授权时可直接进入 sending。限时申请范围5–480分钟；需以实际 policy / grant 为准。 |
| 排队不等于送达 | 工具描述的 sent 表示进入投递队列；pending / sending、实际接收和失败恢复需分别验证。同会话新草稿可替换旧的 pending message。 |
| 本地界面不等于无敏感数据 | Microsoft会话驻留浏览器 profile，应用读取会话令牌、缓存聊天；Google刷新令牌按README存OS keyring。Agent读到的聊天还可能发给其模型服务。 |
| 调试通道有版本与平台范围 | pipe改动晚于稳定tag和本轮nightly；不能声称下载v0.10.1或该nightly就已有新隔离。端口例外也不能由MCP鉴权替代。 |
| 制品验证有历史限制 | 主线 SECURITY 说明后续制品的 provenance / SHA256SUMS 流程，同时明确 **至0.10.1均没有这两项**；未下载验证任何制品，不能为稳定包背书。 |
| 自动更新分平台 | README列Windows后台更新、部分Linux安装询问更新、macOS打开release页；nightly会跟随nightly再到下个正式版，不能混淆渠道。 |
| 通话诊断 | README称每次通话在app数据目录保存去标识化call report、保留最新30份，可在Devices关闭。去标识化不等于无隐私风险或已完成匿名性审计。 |

上述权限分析针对主线指定文件，未对稳定版逐工具比较、运行本地服务、验证浏览器端口或企业租户策略。仓库API与根manifest为MIT；vendored组件及Microsoft / Google服务范围另核。

## 补充建议

用测试会话验收四类情形：未授权聊天不可读；默认写操作产生草稿；用户明确开启限时写入后能发送且到期失效；断网 / 重启 / 发送失败能恢复并正确显示状态。对各平台另核浏览器profile、调试端口、MCP配置与token撤销，再做一场无敏感通话。先确认包含所需修复的实际发行，避免只根据main说明安装旧包。

## 参考资料

- [固定 README：安装、功能与平台边界](https://github.com/danieldaeschle/rusty-teams/blob/70533ccbd43109154446a399fc2c99c7f1f138fb/README.md)、[根manifest](https://github.com/danieldaeschle/rusty-teams/blob/70533ccbd43109154446a399fc2c99c7f1f138fb/Cargo.toml)
- [稳定版v0.10.1](https://github.com/danieldaeschle/rusty-teams/releases/tag/v0.10.1)、[本轮nightly](https://github.com/danieldaeschle/rusty-teams/releases/tag/v0.11.0-nightly.202612161335)、[最新主线提交](https://github.com/danieldaeschle/rusty-teams/commit/70533ccbd43109154446a399fc2c99c7f1f138fb)
- [默认policy](https://github.com/danieldaeschle/rusty-teams/blob/70533ccbd43109154446a399fc2c99c7f1f138fb/crates/mcp/src/policy.rs)、[工具与实际发送路径](https://github.com/danieldaeschle/rusty-teams/blob/70533ccbd43109154446a399fc2c99c7f1f138fb/crates/mcp/src/tools.rs)、[限时审核逻辑](https://github.com/danieldaeschle/rusty-teams/blob/70533ccbd43109154446a399fc2c99c7f1f138fb/crates/mcp/src/hub.rs)、[鉴权](https://github.com/danieldaeschle/rusty-teams/blob/70533ccbd43109154446a399fc2c99c7f1f138fb/crates/mcp/src/auth.rs)、[token持久化](https://github.com/danieldaeschle/rusty-teams/blob/70533ccbd43109154446a399fc2c99c7f1f138fb/crates/mcp/src/settings.rs)
- [浏览器pipe决策与例外](https://github.com/danieldaeschle/rusty-teams/blob/70533ccbd43109154446a399fc2c99c7f1f138fb/docs/decisions/0045-chromium-sign-in-browser-uses-a-debugging-pipe.md)、[实际config选择](https://github.com/danieldaeschle/rusty-teams/blob/70533ccbd43109154446a399fc2c99c7f1f138fb/crates/browser/src/config.rs)、[制品验证范围](https://github.com/danieldaeschle/rusty-teams/blob/70533ccbd43109154446a399fc2c99c7f1f138fb/SECURITY.md)、[仓库API](https://api.github.com/repos/danieldaeschle/rusty-teams)
