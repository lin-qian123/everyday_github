<!-- markdownlint-disable MD013 -->

# CC Desk Tunnel：服务器运行Claude Code，多台电脑作为执行端

## 定位

[sun168567/cc-desk-tunnel](https://github.com/sun168567/cc-desk-tunnel)把Claude Code、会话、记忆与Claude登录集中在自己的Linux服务器上，桌面客户端或`ccdt`主动连接，使各台电脑成为文件与命令执行端。它面向**单用户自己的多台设备**；同一服务没有多用户权限分级或设备间强制隔离。

2026-12-19约07时：API累计 **1,804 stars / 302 forks / 31 open issues（含PR）**，repository ID **1408200002**，Apache-2.0。本轮十个daily榜未见该项目，按昨日候选接续，**不沿用昨日+32为今日增长**。最新正式版 **v0.3.30**于12-13发布，tag为`e603554bc9b924ab376d0edfab230ed7b26655f2`；main为`2ba3a0c6e31f7fc1c513dd2fa6ad30462e27f21c`，领先58个提交。下文以发行tag资料为准。

## 用法

先准备可信、自己控制的Linux / Docker服务器与独立测试设备。从[v0.3.30发行](https://github.com/sun168567/cc-desk-tunnel/releases/tag/v0.3.30)取得同版本服务端及客户端，核对校验清单。上游自动脚本默认追最新正式版，固定版本复现时应记录实际脚本、包与镜像digest，本轮没有执行安装。

服务器装好后会给出服务地址、证书指纹与随机服务凭据，默认单一TCP端口8787。桌面客户端填这三项；纯终端在安装匹配版本后可按以下流程使用，凭据在交互提示中输入，不写进命令历史：

```bash
ccdt login
ccdt
```

`ccdt`在当前项目打开服务端的原版Claude Code终端；它与桌面端共享会话。另一个持续在线设备可用`ccdt online`提供执行通道；它保持在线就允许服务端操作该设备，不能把“后台在线”当作单纯消息接收。[固定CLI指南](https://github.com/sun168567/cc-desk-tunnel/blob/e603554bc9b924ab376d0edfab230ed7b26655f2/docs/cli.md)

主要支持Windows客户端与x86_64服务器；macOS 13+、Linux客户端及arm64服务器标注实验性。源码构建需要Node.js 24。客户端和服务端要同版本；版本间升级、持久数据与回滚应先在测试部署核对。[发行README](https://github.com/sun168567/cc-desk-tunnel/blob/e603554bc9b924ab376d0edfab230ed7b26655f2/README.md)

## 原理

电脑主动向服务器建立WSS连接，控制消息和承载SSH的执行通道使用同一入口；电脑无需公网IP或对外开放入站SSH。模型在服务器一侧被调用，读文件、运行工具链等操作经通道在项目所在设备执行，输出再经服务器发送给模型。

桌面端经官方Agent SDK驱动Claude Code，`ccdt`运行交互式原版CLI。会话和账号集中、文件留在设备上，并不意味着文件内容不会被读取后外发。浏览器 / 手机是可选控制界面，本身不是新的设备执行端。[固定安全说明](https://github.com/sun168567/cc-desk-tunnel/blob/e603554bc9b924ab376d0edfab230ed7b26655f2/SECURITY.md)

## 价值

- 不同电脑可以接续集中保存的会话，减少每台机器分别维护上下文与Claude登录的操作。
- 编译、测试及本地服务保留在设备上，服务器承担会话与模型连接；上游的2核1GB示例不等于所有并发或工作负载容量保证。
- 桌面、终端与可选手机入口覆盖多设备工作；NAS / 测试机可作为执行目标，但需要自己运维服务器、连接及凭据。

## 风险边界

- **服务凭据代表整组在线设备的控制权。** 持有者可读取会话、使用Claude账号，并以设备用户权限执行命令。服务器失陷也影响全部在线设备；不同信任级别的机器应分服务与凭据。项目目录、自动审批提示与设备名称都不是强制隔离。
- **Landlock是有条件的服务端保护。** 固定源码在支持的Linux内核上限制Claude / 插件读取服务配置、数据库或修改程序；不支持时按原方式运行并提示。它仍须允许Claude自己的登录态和设备SSH资料，且不把客户端命令关进沙箱。[实现](https://github.com/sun168567/cc-desk-tunnel/blob/e603554bc9b924ab376d0edfab230ed7b26655f2/apps/server/src/confinement.ts)
- **审批与删除检查有范围。** 上游说明自动审批依Claude Code规则，另检查发往设备的部分高风险删除命令；脚本内容、运行时生成命令及误判仍是限制。不能概括成“任何危险命令都能拦住”，本轮未执行拒绝路径测试。
- **保存凭据与备份需分别管理。** `ccdt`优先用系统凭据库；不可用时回退为仅当前账户可读的设置文件，登录时提示，`--no-save`可不保存。服务器备份包含账号、服务凭据、私钥及会话且无额外加密；拷贝备份也意味着拷贝控制能力。[CLI凭据说明](https://github.com/sun168567/cc-desk-tunnel/blob/e603554bc9b924ab376d0edfab230ed7b26655f2/docs/cli.md)、[威胁模型](https://github.com/sun168567/cc-desk-tunnel/blob/e603554bc9b924ab376d0edfab230ed7b26655f2/SECURITY.md)
- Web入口默认关闭，开启后有HTTPS、会话Cookie和可选TOTP；**TOTP只用于Web，不能抵消桌面服务凭据泄漏**。端口转发默认关闭，但服务端回环上的转发可被服务器其他程序使用。[浏览器边界](https://github.com/sun168567/cc-desk-tunnel/blob/e603554bc9b924ab376d0edfab230ed7b26655f2/docs/server-web.md)
- 上游明确未经过专业安全审计；Windows安装包未签名，macOS为临时签名且未经Apple公证。官方CLI / SDK遵循其自己的许可与服务条件，仓库Apache-2.0不覆盖全部组件。账号资料还引用社区“SDK的5小时额度约为交互CLI两倍”报告，本轮未复现，不能作为固定费率或省费保证。[账号须知](https://github.com/sun168567/cc-desk-tunnel/blob/e603554bc9b924ab376d0edfab230ed7b26655f2/docs/account.md)

## 补充建议

用一个无敏感数据的测试项目检验读写、审批拒绝、断线重连、停止会话与关闭执行端；再检查服务器重启、备份还原及更换服务凭据后的撤销效果。记录实际命令在哪台机器运行，并把“会话恢复”“原命令是否重跑”“后台进程是否继续”分别验收。

先保持Web、转发和定时任务关闭，仅在需要时逐项开启；多设备接入前明确哪些机器允许互相操作。以上是部署前的验证建议，**本轮没有部署、登录、配对设备、修改凭据、连接MCP、派发Agent或测试实际执行**。

## 参考资料

- [仓库API](https://api.github.com/repos/sun168567/cc-desk-tunnel)、[v0.3.30提交](https://github.com/sun168567/cc-desk-tunnel/commit/e603554bc9b924ab376d0edfab230ed7b26655f2)、[tag与采样主线比较](https://github.com/sun168567/cc-desk-tunnel/compare/e603554bc9b924ab376d0edfab230ed7b26655f2...2ba3a0c6e31f7fc1c513dd2fa6ad30462e27f21c)。
- [Apache-2.0许可](https://github.com/sun168567/cc-desk-tunnel/blob/e603554bc9b924ab376d0edfab230ed7b26655f2/LICENSE)、[当日日报](../../daily/2026-12-19/ai-hotspots.md)。
