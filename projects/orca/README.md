<!-- markdownlint-disable MD013 -->

# orca：桌面、手机与自管运行时中的编码 Agent 和 bots

- 上游：[`stablyai/orca`](https://github.com/stablyai/orca)，ID `1183888342`；[官网](https://orca.dev/)。2026-06-25 初录，2026-12-13 原位刷新。
- 正式 [v1.4.308](https://github.com/stablyai/orca/releases/tag/v1.4.308)，UTC 12-12 10:07 发布，tag `793dd75aa78902f328be633ec0dff17550b74cb3`；main 快照 `3fa6e163b1569066ac727e846967611f258ef9ff` 单独记录。
- [API 累计](https://api.github.com/repos/stablyai/orca)：**177,673 stars / 11,463 forks / 12,473 open issues**（含 PR）。本轮十个官方 daily 页未见，依昨日接续和新发行刷新，不搬用历史日增。

## 定位

Orca 统一 Chat / 原始终端、worktree、代码审查、浏览器、手机与 bots。底层仍用用户自己的 Claude Code、Codex 等工具和账户，不提供可替代所有 provider 的统一模型权限。

Bots 可从 Slack、GitHub、Linear 等接收请求，在指定电脑运行并供接管。README 的“返回测试过的 PR”是产品目标，不能推断每个任务都通过测试、获得发布许可或满足业务验收。

## 用法

从[官方发行 / 下载](https://orca.dev/download)选桌面包，先打开可恢复的测试仓库，创建 worktree，选已登录的 Agent，再在 diff 中审阅。worktree 分开工作文件与分支，磁盘、进程、网络和账户权限另管。

运行地点有本机、SSH 主机、自管 Remote Orca Server、每工作区按 recipe 创建的 VM / sandbox。Cloud VM 位于 Experimental，provider 账户、镜像、费用与销毁脚本归用户；文档明确 Orca 不出售托管 VPS。桌面与手机配对到同一运行时后可接管任务。

Bot 的 Who can ask 默认仅自己；分享前核身份清单、连接器和权限。新会话默认继承 chat 权限，而文档写明 Orca 默认 **Full access**；需要控制时选支持批准的 Agent 并设置 Ask for approval，已有会话不会自动切换。

1.4.308 包含同日 1.4.307 的手机聊天、Linux、MCP Apps、浏览器登录导入和用量显示，再修 Windows 标题栏，并暂将 Linux 窗口按钮恢复为 Orca 布局。手机变化可经 OTA 到达，桌面版本、商店包与 OTA 不是同一制品。

## 原理

Electron 工作台协调 CLI、会话与 Git 目录；Remote Server 保存项目、终端和进程，客户端提供 UI，SSH worktree 的运行时归属又不同。每工作区环境通过 orca.yaml 与生命周期脚本创建、暂停、恢复和销毁，普通 worktree 不自动成为容器。

Bot 的 soul / memory / abilities 是运行电脑上的文件，聊天在该机存储。Slack / GitHub / Linear / webhooks 经过 Orca Cloud；Google 使用用户自建 Cloud app，登录材料留在电脑，从本机调用 Google。读取内容仍可能进入底层模型与发布的回答。

MCP Apps 在 Claude / Codex 聊天中显示工具界面，可发送消息、提供上下文、保存文件等。浏览器按站点导入其他浏览器登录态会带入真实访问能力，不能按静态预览对待。

## 价值

适合处理多个工作区、需要桌面与手机接管长任务的开发者。统一 diff、问题卡、CLI 与远程运行时，可以减少切换，也方便核“谁在何处用哪个账户执行”；是否省时省钱仍需固定任务测量。

## 风险边界

- **执行身份**：获准向 bot 提问的人使用它所在电脑的访问能力，文档写明提问者也可批准请求。部分 Agent 没有批准模式。Who can ask 不等于每项业务操作授权，也不收窄已有凭据。
- **强制与提示**：Cloud 请求身份检查、只读项目巡查、无工具记忆整理是文档列出的强制限制；“被要求才 merge”“先写邮件草稿”等是模型规则。Full access 不逐次询问命令和文件改动，不能把提示写成硬权限。
- **远程与登录态**：配对客户端有独立可撤销 token，撤销会断开对应连接。链接、cookie、SSH 和 provider 凭据分别管理，按站点最小导入。文档建议受控 LAN、Tailscale / WireGuard 或认证隧道，勿直曝公网端口。
- **数据与 telemetry**：模型、Cloud、Relay、通知和诊断各有出口。Bot 文档称睡眠请求可等一天，部分上下文 / 未送达文本暂存，webhook body 最长七天。产品 telemetry 使用可关联的假名 ID，不能称完全匿名；Privacy 或支持的启动方式下 DO_NOT_TRACK=1 / ORCA_TELEMETRY_DISABLED=1 可关闭产品统计，不关闭其他在线功能。
- **费用与回收**：并行任务、VM 和 provider 分别计费。“今日花费”需开 usage tracking，发行说明限定相关 API-key 登录，不能当完整账单。磁盘清理与环境 destroy 须核保留和恢复。应用 MIT 不覆盖外部服务、模型或素材。

## 补充建议

固定 1.4.308、一个 CLI、一个无敏感仓库和运行地点，核停止 / 重连、批准发给谁、旧会话模式、撤权、worktree 回收和真实账单，再扩连接器。每个 PR 保留实际测试与人工审阅证据。

本轮核固定 README、manifest、bots 安全、运行方式、远程与 telemetry 文档。整仓递归树读取失败后核根树和非截断 docs 子树 346 项，仅抽读指定文件；未安装、配对、导入 cookie 或联调 bot。manifest 的 Node 24 是源码开发条件，不代表桌面用户要自行安装 Node。

## 参考资料

- [固定 README](https://github.com/stablyai/orca/blob/793dd75aa78902f328be633ec0dff17550b74cb3/README.md)、[manifest](https://github.com/stablyai/orca/blob/793dd75aa78902f328be633ec0dff17550b74cb3/package.json)、[1.4.308](https://github.com/stablyai/orca/releases/tag/v1.4.308)。
- [Bot 权限与数据](https://github.com/stablyai/orca/blob/793dd75aa78902f328be633ec0dff17550b74cb3/docs/site/content/docs/bots/security.mdx)、[四种运行方式](https://github.com/stablyai/orca/blob/793dd75aa78902f328be633ec0dff17550b74cb3/docs/site/content/docs/ways-to-run.mdx)。
- [远程与撤权](https://github.com/stablyai/orca/blob/793dd75aa78902f328be633ec0dff17550b74cb3/docs/site/content/docs/remote-servers.mdx)、[telemetry 关闭与边界](https://github.com/stablyai/orca/blob/793dd75aa78902f328be633ec0dff17550b74cb3/docs/site/content/docs/telemetry.mdx)。
