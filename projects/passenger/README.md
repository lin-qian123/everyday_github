<!-- markdownlint-disable MD013 -->

# Passenger：把 .NET IDE 的调试与工程工具交给 Coding Agent

## 定位

[Zaneris/passenger](https://github.com/Zaneris/passenger) 是 MIT 许可的 C# / .NET IDE，覆盖 Windows、macOS 和 Linux，以 Avalonia 构建界面、Roslyn 提供 C# 语义能力，并集成调试、Hot Reload、性能分析、数据库、容器及游戏开发。AI 关联在于 MCP：既有 Coding Agent 可以调用 IDE 的语义、构建、调试和运行中应用工具，模型本身不包含在 IDE 内。

2026-12-18 约07时核验：repository ID `1414867785`；综合 daily **+388**，API累计 **2,147 stars / 151 forks / 180 open issues（含PR）**。稳定版 **0.5.7** 于12-16发布，tag `ebfb2ddc0514906abea8374f41753f4511570493`；主线 `f73f81bbe4c856f035edd2aafa6db8cf1d56348b` 另列，不把后续修改归入稳定包。

## 用法

1. 从[官网](https://passenger-ide.net/#download)或[0.5.7发行](https://github.com/Zaneris/passenger/releases/tag/v0.5.7)选择系统与架构；发行有 `SHA256SUMS`，下载后另行核对。macOS也提供 `brew install passenger-ide`，Windows提供 `winget install PassengerIDE.Passenger`；包管理器实际版本须检查。
2. 用户工程需要相应的 .NET SDK（支持的工程从.NET 8起）、Git；Web语言另需Node.js / Bun，Godot、容器等需各自工具。**构建IDE源码**要求.NET 11 SDK `11.0.101`或较新11.0 SDK、just，测试还需.NET 10，别与运行用户项目的要求混淆。
3. 先在副本工程打开、构建和调试，再接Agent。下面为macOS已安装后的上游命令示例，本轮未执行：

```bash
passenger-ide . --file Program.cs --caret 12:5
codex mcp add passenger -- /Applications/Passenger.app/Contents/MacOS/Passenger --mcp-attach
```

`--mcp-attach`连接对应工程的可见窗口：通常先问准入，改变状态的工具再问一次或授权到本次连接结束；总括授权可覆盖多个工具，启用MCP Server也会改变准入提问。`--mcp FOLDER`则启动无窗口实例，**不提问**，适用权限前提完全不同。内置“连接Agent”也可能修改项目级或用户级配置，先看其预览。[稳定版接入说明](https://github.com/Zaneris/passenger/blob/ebfb2ddc0514906abea8374f41753f4511570493/README.md#your-coding-agent-using-the-ide-as-you-do)

## 原理

Agent通过MCP调用IDE已有服务，而非自行猜测字符串重命名或从终端重建调试状态。附着模式把断点、运行、变量与人工界面放在同一工程中；长工具调用可给进度。文件工具的主线`AgentReach`按规范路径、已信任工程及其引用范围判断可达性，部分外部语义来源只读；这不是对任意终端进程的OS沙箱承诺。

数据库查询另有`HeldReads`：先判断语句是否可确定为读，再尽可能由数据库侧限制。不同引擎使用只读事务、单语句准备或SQL Server计划判定等不同路径，不能概括为“每种库都在只读事务中”。三类未证实可限制的引擎会拒绝Agent查询。该文件在抽读的0.5.7与主线中内容一致。[HeldReads](https://github.com/Zaneris/passenger/blob/ebfb2ddc0514906abea8374f41753f4511570493/src/Passenger.App/Mcp/HeldReads.cs)、[主线文件可达性](https://github.com/Zaneris/passenger/blob/f73f81bbe4c856f035edd2aafa6db8cf1d56348b/src/Passenger.App/Mcp/AgentReach.cs)

## 价值

- 把“找符号→修复→运行→断点检查→性能定位”连成可检查流程，适合已有.NET测试和调试习惯的团队。
- 可见窗口让人工与Agent共用上下文，能检查其实际运行状态；无窗口模式支持另外一种自动化工作方式。
- MIT源码、跨平台包和可移植模式降低试用门槛；作者与第三方的速度或替代付费IDE主张仍需同工程验证。

## 风险边界

- **已披露漏洞而非假想风险：**[只读查询公告](https://github.com/Zaneris/passenger/security/advisories/GHSA-8cr3-rcrw-8m9m)列0.5.0–0.5.6受影响：Agent持有可写登录时，SQL Server / MySQL / MariaDB默认设置、MongoDB及特定旧设置的PostgreSQL可能被构造查询写入；工具标只读因而不提问。0.5.7修复，并暂禁Agent查询Netezza / Snowflake / Redshift。人仍可在DB Deck操作，不代表整个引擎支持被移除。
- [云登录公告](https://github.com/Zaneris/passenger/security/advisories/GHSA-gwf5-8938-68x2)披露旧版TLS与连接目标绑定问题。升级后仍要检查连接显示的服务器；已被改写的同云目标可能被记作已选目标。RDS / Aurora证书验证还有提供Amazon证书文件的条件，不能仅用“总加密”推断已验证服务器。
- [Netezza公告](https://github.com/Zaneris/passenger/security/advisories/GHSA-cpr6-jrr7-3vg8)的Netezza影响范围特指0.5.6；MySQL / MariaDB旧版仅在非默认`AllowLoadLocalInfile`开启时有同类服务器索取本机文件问题，不能把所有0.5.x连接都写成已泄露。0.5.7拒绝相应请求。
- 信任工程会允许构建、分析器与工程工具执行代码；会话批准、目录判定与数据库只读标签不能代替低权限账户和主机隔离。开启协议Trace会将调用写入`mcp.log`；设置、历史、日志及系统凭据库须按真实内容治理。
- 上游just配方设置`AVALONIA_TELEMETRY_OPTOUT=1`；自行在配方外构建需自己设置，不能据此声称任何构建都不发Avalonia构建遥测。第三方代码与资产另有许可。

## 补充建议

先以0.5.7或后续修复版、脱敏工程、只读数据库账户和`--mcp-attach`做一次可重现演练：符号重命名、构建 / 测试、一次写工具拒绝、断开后重连授权，以及三种暂停支持的数据库返回。保留实际版本、diff、测试结果与权限记录；使用真实业务数据前再测目标服务器与TLS。无窗口无人值守流程应另做验收。

本轮仅核公开资料与指定源码，未安装IDE、修改MCP配置、连接数据库 / 云账户或运行工程；未验证制品签名、调试器、性能或漏洞修复的运行效果。

## 参考资料

- [仓库与API](https://api.github.com/repos/Zaneris/passenger)、[稳定发行](https://github.com/Zaneris/passenger/releases/tag/v0.5.7)、[稳定README](https://github.com/Zaneris/passenger/blob/ebfb2ddc0514906abea8374f41753f4511570493/README.md)。
- [0.5.7说明](https://github.com/Zaneris/passenger/blob/ebfb2ddc0514906abea8374f41753f4511570493/docs/release-notes/0.5.7.md)、[安全政策](https://github.com/Zaneris/passenger/blob/f73f81bbe4c856f035edd2aafa6db8cf1d56348b/SECURITY.md)、[第三方声明](https://github.com/Zaneris/passenger/blob/ebfb2ddc0514906abea8374f41753f4511570493/THIRD_PARTY_NOTICES.md)。
- [当日日报](../../daily/2026-12-18/ai-hotspots.md)记录榜单与社媒采样，累计热度不等于质量或修复验收。
