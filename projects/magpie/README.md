<!-- markdownlint-disable MD013 -->

# Magpie：统一模型配置、订阅接入与本地协议网关

## 定位

[yetone/magpie](https://github.com/yetone/magpie)把供应商、模型、账号与路由集中管理，再写入Claude Code、Codex等Agent自己的配置。本机网关负责API转换；模型推理仍由选中的供应商或本地模型执行。适合已有多个Agent / provider、需要统一切换的人。

2026-12-19约07时采样：Go daily **+341**；API累计 **50,225 stars / 4,746 forks / 7,242 open issues（含PR）**，repository ID **1383809012**，MIT。最新非预发行 **v0.1.6705**于12-19 06:59（北京时间）发布，源码tag为`83260f2a464c7c5b5216e6b6643dcffa0c770bd4`；采样main为`9eaea0bcc91f9b5769018d2f26bf0dbeb58b9cbb`，领先8个提交。下文按tag文档说明，主线行为不自动归入发行。

## 用法

1. 从[v0.1.6705发行页](https://github.com/yetone/magpie/releases/tag/v0.1.6705)选择桌面或纯终端包，记录文件SHA256、平台与版本；实际更新feed另在[magpie-releases](https://github.com/yetone/magpie-releases/releases/tag/v0.1.6705)。上游提供构建attestation说明，本轮未下载制品或验证证明。
2. 先检查“设置 → 隐私”，决定是否发现本机已有订阅、是否脱敏及发送计数。只接API key时也能使用，不必导入现有登录态。
3. 在“供应商”添加自己的provider，在“Agent”选模型，再开新会话。该操作会修改宿主配置，例如Codex的`~/.codex/config.toml`；运行中的会话不保证立即换模型。
4. 已安装环境中的终端示例如下，**本轮未执行**。最后一行要求已配置DeepSeek供应商和相应模型，会修改Codex配置。

```bash
MAGPIE_NO_ACCOUNTS=1 magpie tui
magpie ls
magpie codex deepseek/deepseek-v4-pro
```

`MAGPIE_NO_ACCOUNTS=1`只关闭这次运行的账号发现；持久开关是`magpie accounts discovery off`。`MAGPIE_NO_KEYCHAIN=1`只禁止本次访问系统凭据库，文件中的登录态仍可能读取，不能替代前一个开关。[固定README](https://github.com/yetone/magpie/blob/83260f2a464c7c5b5216e6b6643dcffa0c770bd4/README.md)、[配置指南](https://github.com/yetone/magpie/blob/83260f2a464c7c5b5216e6b6643dcffa0c770bd4/site/public/docs/zh/start.html)

## 原理

默认网关在`127.0.0.1:3425`，接收OpenAI Chat / Responses、Anthropic Messages与Gemini协议，转换流式输出、工具调用及相关字段，再发给目标provider。Agent按原生格式保存模型与网关地址，Magpie并不取代Agent的执行权限系统。

同一provider可有多个账号 / key，路由组可跨provider选模型，在额度耗尽、限流或不可用时选择其他成员。**只有一个账号且没有备用组时，错误仍返回Agent**；跨模型接续也需要验证工具schema、上下文和输出质量，不能从“自动切换”推导无损迁移、无限额度或必然省钱。[发行README](https://github.com/yetone/magpie/blob/83260f2a464c7c5b5216e6b6643dcffa0c770bd4/README.md)

## 价值

- 把分散在不同格式中的模型设置集中管理，便于同一任务在多个provider间比较。
- 路由组与账号额度展示可减少人工换配置，但成本收益需要同任务、同质量要求的实测。
- 支持本地桌面、TUI及自托管网关；服务器 / NAS可以统一提供模型入口，运维责任也集中到该服务。

## 风险边界

- **本地网关不等于数据不出本机。** 请求仍送到所选provider；provider key按指南存于`~/.config/magpie/providers.json`，文件访问权限不等于额外加密。账号发现可以读取Agent文件及系统凭据库。先备份受影响配置，并验证断开 / 卸载后能恢复。
- **脱敏默认关闭。** 开启后按规则及可选本地模型替换敏感值，回复中再还原；识别质量、误判、工具参数及跨协议语义都需验证。脱敏与Agent本机读写权限是不同边界，不能据此宣称所有秘密均不会外泄。
- **正式版默认每日计数，源码构建通常不发送。** 固定隐私页列出随机安装ID、版本 / 系统，以及启用分享时的Agent、provider、模型和合作伙伴交互等字段；不应把该清单写成上传完整对话或API key的证据。`noUsageStats`只关使用细项，ID等仍发；`noStats`、`DO_NOT_TRACK=1`或`MAGPIE_NO_STATS=1`才关整个每日计数。`noAutoUpdate`另管版本检查，并不代表禁止全部网络访问。[隐私说明](https://github.com/yetone/magpie/blob/83260f2a464c7c5b5216e6b6643dcffa0c770bd4/site/public/docs/zh/privacy.html)、[计数实现](https://github.com/yetone/magpie/blob/83260f2a464c7c5b5216e6b6643dcffa0c770bd4/internal/stats/stats.go)
- **存档、观测和分享另有出口。** 请求存档默认关闭，开启后可写本地或用户配置的对象存储；OpenTelemetry默认关闭，但可另选正文导出。Artifact、规则或指令分享会把相应内容发到网站。不能用“关遥测”覆盖这些独立功能。
- **自托管有独立的管理凭据。** Docker文档示例把3425 / 3430只发布到宿主回环，`/config`保存provider、登录、插件与用量。Web管理链接持有者可改设置并看到密钥；它与给Agent调用的网关密钥用途不同。远程接入应核TLS、网关key范围、管理入口和数据卷恢复。[Docker指南](https://github.com/yetone/magpie/blob/83260f2a464c7c5b5216e6b6643dcffa0c770bd4/site/public/docs/zh/docker.html)
- 订阅转接的技术可用性不证明服务商授权，也不保证账号状态；需按实际provider核使用条件。最新版发行说明称下载更新前询问确认，旧版或其他安装通道不能直接沿用这一结论。

## 补充建议

先在独立测试配置中接一个低额度API provider，用固定短任务检查流式输出、一次工具调用、取消与错误返回，再试备用成员。保存配置前后差异、实际请求目标、费用、输出质量和恢复结果；多模型费用应连同失败与重试计入，不能只比较单次token价格。

本轮只读取指定源码、文档和发行元数据，未安装、读取用户凭据、修改Agent配置、调用模型或实测网络流量。X原帖访问受限，镜像上的遥测讨论只作为待核线索，详见[当日日报](../../daily/2026-12-19/ai-hotspots.md)。

## 参考资料

- [仓库API](https://api.github.com/repos/yetone/magpie)、[tag提交](https://github.com/yetone/magpie/commit/83260f2a464c7c5b5216e6b6643dcffa0c770bd4)、[tag与采样主线比较](https://github.com/yetone/magpie/compare/83260f2a464c7c5b5216e6b6643dcffa0c770bd4...9eaea0bcc91f9b5769018d2f26bf0dbeb58b9cbb)。
- [固定配置实现](https://github.com/yetone/magpie/blob/83260f2a464c7c5b5216e6b6643dcffa0c770bd4/internal/settings/settings.go)、[MIT许可](https://github.com/yetone/magpie/blob/83260f2a464c7c5b5216e6b6643dcffa0c770bd4/LICENSE)。
