<!-- markdownlint-disable MD013 -->

# antumi：把既有 Coding Agents 组织成任务工作台

- 上游：[flyhero/antumi](https://github.com/flyhero/antumi)，repository ID `1387088139`；分类：Coding Agents 与终端助手。
- 核查：2026-12-06（Asia/Shanghai）；TypeScript daily **+51**，API 累计 **940 stars / 133 forks / 34 open issues**，后者含 PR。
- 版本：正式桌面 [v0.22.4](https://github.com/flyhero/antumi/releases/tag/v0.22.4)，tag commit `8b4d93c2ab355b80a87c3780ac2b7d4a0c4b9911`；较新的桌面预发行 [v0.22.5-beta.3](https://github.com/flyhero/antumi/releases/tag/v0.22.5-beta.3)，tag commit `e395984093517fb3f61acaa74e16f75e72202936`。main `1629191981612c48a2265da7786901806b3f2236`，manifest 仍为 beta.3。
- 证据：完整 2,845 项非截断 tree、发行与固定文件抽查；未安装、运行 Agent、配对手机、登录账户或联调聊天平台。作者报告的测试不作为本轮实测。

## 定位

Antumi（安图米）是现有 Agent CLI 前面的桌面工作台，用任务收件箱、Git worktree、会话、委派、团队与群聊组织开发。它复用已安装 CLI 的登录和能力，还提供多账户额度、远程运行与手机控制。[固定 README](https://raw.githubusercontent.com/flyhero/antumi/1629191981612c48a2265da7786901806b3f2236/README.md)

适合已经使用多个编码 Agent，希望集中查看计划、批准、diff 与任务进展的人。任务 worktree 解决代码目录的并行组织；底层执行权限仍取决于 Agent、运行模式和所在机器。

## 用法

1. 从对应发行选择平台和版本。正式桌面 v0.22.4、beta.3 与 Android mobile-v0.1.14 是不同对象；手机发行说明要求桌面至少 0.22.1，部分新功能需 beta.3。
2. 先安装并登录至少一个支持的 Agent CLI，再让工作台检测。用测试仓库建立一个小任务，确认权限模式、计划、worktree、diff 和项目检查，最后手动验收。
3. 分别配置普通聊天、委派、团队、群聊和无人值守任务；每种入口的默认权限不同，不能由一次普通会话审批推断其他入口。
4. 多账户、来源回写、聊天机器人、SSH 与手机配对逐项开启；核对实际使用的账户、项目范围、写入和外发目标。

若从源码开发，[package.json](https://raw.githubusercontent.com/flyhero/antumi/1629191981612c48a2265da7786901806b3f2236/package.json)要求 Node `>=22.13`，packageManager 为 `pnpm@12.5.1`；`pnpm dev` 并行启动 daemon、core 和 desktop，安装有 postinstall 脚本。桌面发行包则自带运行环境，不要求另装 Node。固定源码后再按上游开发说明安装，本轮未执行。

README 说明 macOS 包为 ad-hoc 签名，并提供去隔离属性的命令；这改变系统对该应用的信任处理，应先核对制品来源与摘要。本指南未运行去隔离命令或关闭 sandbox。

## 原理

[架构说明](https://raw.githubusercontent.com/flyhero/antumi/1629191981612c48a2265da7786901806b3f2236/docs/ARCHITECTURE.md)区分 desktop、core 和 daemon：界面负责交互，core 管理任务与状态，daemon 承接 Agent / 终端进程；`~/.antumi/` 默认保存数据库、session、worktree、技能、MCP 配置与凭据。

委派可只读分析或在独立 worktree 开发；团队成员可在同一个 worktree 协作，因此并非每位成员都文件隔离。群聊用于讨论，当前 main 的 [initialMemberMode](https://raw.githubusercontent.com/flyhero/antumi/1629191981612c48a2265da7786901806b3f2236/packages/desktop/src/renderer/src/discussion-member-mode.ts)在支持时优先选择 `bypass`，其注释明确只读由讨论规则维持。beta.3 发行说明也写明新建群聊默认全部放行；不能把“只讨论”理解为操作系统只读隔离。

来源 / MCP / model provider 凭据由 [CredentialStore](https://raw.githubusercontent.com/flyhero/antumi/1629191981612c48a2265da7786901806b3f2236/packages/core/src/credential-store.ts)交给 `writePrivateJson` 保存，文档标明 `credentials.json` 权限 0600。该文件路径不是操作系统密钥库；抽查函数中未见额外加密。部分 provider key 会注入 Agent 子进程环境，应与“来源 token 不交给 Agent”的特定路径区分。

## 价值

- 将任务来源、Agent 会话、代码差异和人工验收放在连续流程中，减少多个终端间手工衔接。
- 将账户用量、失败与恢复集中显示，帮助安排长任务；额度显示不等于服务商账单或执行成功。
- 通过工作树和任务状态组织并行开发，允许在已有 CLI 之间移交上下文。
- 手机与聊天平台可提供远程入口，但收益依赖版本、连接器及实际权限配置；本轮没有测量效率提升或多 Agent 交付质量。

## 风险边界

1. **默认权限按入口核。** main 架构记录新安装的无人值守模式默认为“全部放行”，旧安装保留原选项；普通 Agent 模式、群聊默认和无人值守代答不能混为一谈。对于 Codex，全部放行映射到 `never` 审批与 `danger-full-access`；这是 main 文档口径，未重跑或证明所有发行均相同。
2. **提示规则和强制限制分开。** [聊天接入文档](https://raw.githubusercontent.com/flyhero/antumi/1629191981612c48a2265da7786901806b3f2236/docs/CHANNELS.md)将普通只读会话的历史问题与新渠道 lockdown 设计分开；其中“现状”段不能直接当作渠道当前漏洞结论。渠道另有工具、连接和项目限制，仍需对目标 Agent / CLI 版本验收。
3. **实现与联调分开。** 渠道文档写明飞书有真实联调、Lark 有用户使用，Slack / 钉钉尚未真实联调；企业微信的连接恢复等采用本地模拟，真实租户验证另列。不能把支持列表全部写成真实平台已验证。
4. **远程控制是实际主机权限。** [手机文档](https://raw.githubusercontent.com/flyhero/antumi/1629191981612c48a2265da7786901806b3f2236/docs/MOBILE.md)说明 Noise 端到端加密与只读 / 可操作设备授权；可操作手机能驱动会话、放宽权限。撤销会断开连接，但不会擦除离线缓存或撤回已发消息。加密不代替终端身份与配对核验。
5. **凭据、来源和供应链。** 0600 限制文件访问者，不使同用户进程天然不可读；MCP / skills / 插件、本地 CLI 和模型服务商仍在信任范围。多账户切换还需遵守各服务条款，不据“不断档”推断无限额度。
6. **许可按组件看。** 上游根 [LICENSE](https://raw.githubusercontent.com/flyhero/antumi/1629191981612c48a2265da7786901806b3f2236/LICENSE)为 Apache-2.0；外部 CLI、模型、图标和服务条款另核。已读源码 / 哈希不等于已验收二进制签名和运行行为。

## 补充建议

- 为每个入口记下 Agent / CLI / 桌面版本、权限、模型和工作目录；首先验证普通模式，再单独验证定时与群聊。
- 在测试仓库验证目录越界、外部 MCP、命令执行、计划批准、代答、断线重连及真实写入，保存 diff 和退出状态。
- 将聊天平台项目范围、提问者白名单、脱敏、回写与任务创建作为独立测试；作者的模拟结果不能替代本团队平台联调。
- 手机先选只读，核对确认码和设备记录；备份数据库、session 与凭据后在隔离副本中做恢复，避免无差别复制有效 token。
- 报告“执行完毕”时检查测试和业务结果，不能只看任务卡片、CLI 回执或额度恢复。

## 参考资料

- [仓库](https://github.com/flyhero/antumi)、[API 元数据](https://api.github.com/repos/flyhero/antumi)、[v0.22.4](https://github.com/flyhero/antumi/releases/tag/v0.22.4)、[v0.22.5-beta.3](https://github.com/flyhero/antumi/releases/tag/v0.22.5-beta.3)、[mobile-v0.1.14](https://github.com/flyhero/antumi/releases/tag/mobile-v0.1.14)。
- [main README](https://raw.githubusercontent.com/flyhero/antumi/1629191981612c48a2265da7786901806b3f2236/README.md)、[架构与权限](https://raw.githubusercontent.com/flyhero/antumi/1629191981612c48a2265da7786901806b3f2236/docs/ARCHITECTURE.md)、[聊天接入与联调状态](https://raw.githubusercontent.com/flyhero/antumi/1629191981612c48a2265da7786901806b3f2236/docs/CHANNELS.md)、[手机信任模型](https://raw.githubusercontent.com/flyhero/antumi/1629191981612c48a2265da7786901806b3f2236/docs/MOBILE.md)。
