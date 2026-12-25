<!-- markdownlint-disable MD013 -->

# Agent HUD：编码Agent的用量与会话工作台

核查日期：2026-12-26（Asia/Shanghai）。上游 [jazzenchen/agent-hud-open](https://github.com/jazzenchen/agent-hud-open)，repository ID 1429521601；累计 stars / forks / open issues **1,960 / 204 / 29**，Apache-2.0。本轮Rust daily **+108**。正式 **0.7.21** 于12-25 18:01:55 UTC发布，tag **ada2163**；固定main **5ad3b76** 仅领先一次提交，修改更新源两文件。本文区分开源构建、桌面发行版和手机服务，未安装、读取本机Agent记录或连接账户。

## 定位

Agent HUD把Claude Code、Codex等编码Agent的额度、Token、状态和会话放在屏幕边缘及统一工作台。发行版还支持部分会话审批、继续对话、手机 / 手表和Agent间消息。它是观察与操作入口；不同Agent、客户端、平台和构建的功能覆盖不同。

当前仓库是Tauri / Rust / React实现；旧Swift版已移至agent-hud-native-open，不能混用旧仓库的功能、维护状态和测试结果。macOS / Windows已有版本，Linux仍为预览；发行说明要求Mac为Apple Silicon、macOS14+。

## 用法

先在[正式发行页](https://github.com/jazzenchen/agent-hud-open/releases/tag/v0.7.21)选择系统并核版本。iPhone / Apple Watch同步要求iPhone App **1.7.2+**，发行说明要求先更新手机；这不是所有客户端都自动兼容的承诺。Remote订阅和各Agent模型套餐分别计费，本轮未核实时售价。

开源构建依[固定构建文档](https://github.com/jazzenchen/agent-hud-open/blob/5ad3b7611ddcd2dd6897ac942b01cf5c8cc9545e/docs/build-from-source.zh-CN.md)要求Node.js24+、pnpm、Rust1.90+与Tauri平台依赖，首次构建会拉取固定Tao分支提交。文档提供以下示例数据入口：

~~~text
构建后以 --demo 启动，先查看示例数据。
~~~

该构建仍处于与旧原生版逐项对齐的预览阶段，文档明确暂不安装客户端回调，因此批准、提问和多数回复仍留在各Agent原提示里。不要只按首页截图判断自编译版本已经具有发行版全部交互能力。

## 原理

Rust核心读取各客户端已经保存的记录，计算用量并存入本机SQLite；React呈现HUD与工作台。额度 / 余额查询使用已有登录或配置的密钥，查询本身不向模型发送消息；继续对话和新建会话则是另外的执行动作。

[MCP说明](https://github.com/jazzenchen/agent-hud-open/blob/5ad3b7611ddcd2dd6897ac942b01cf5c8cc9545e/src/apps/mcp/README.md)将快照、会话、统计等读取与外观写入分开，relay经运行中应用和本地socket工作，不自行开启记录收集。独立的host-tools组可发送消息、启动会话和提出归档；读取工具不能代表整个MCP服务只读。公开文档对启动自动注册和手动Add的叙述并存，实际注册行为应按构建和客户端验证。

## 价值

多会话开发时，集中看到等待审批、额度和Token分布，可以减少切窗和漏看。会话交接与消息有助于跨客户端接续，但只有支持相应投递方式的客户端才适用；“受限”项通常要等下一轮结束，不能保证空闲时立即收到。

按API标价折算的Token价值、订阅回本倍数与真实支付额不是同一指标。上游资源占用是作者依其机器和方法测量的结果，本轮不把它作为本机常驻性能结论。

## 风险边界

- **构建与网络。** [网络协议](https://github.com/jazzenchen/agent-hud-open/blob/5ad3b7611ddcd2dd6897ac942b01cf5c8cc9545e/docs/local-network.md)称开源构建共享默认关闭，关闭时无监听；开启后使用HTTPS、证书固定与配对令牌。发行版的Allow local network access开关在可用处默认开启，关闭停止手机与Web监听、保留配对；旧0.7.16 / 0.7.17没有该开关。各版默认值须分别核。
- **数据出口。** [数据说明](https://github.com/jazzenchen/agent-hud-open/blob/5ad3b7611ddcd2dd6897ac942b01cf5c8cc9545e/docs/data.zh-CN.md)称源码构建不上传记录，但仍会向厂商查额度，启用局域网共享也会发送数据。发行版Remote经自己的iCloud同步正文；提醒显示文字不在正文加密范围内，实时活动另经项目中转与Apple推送。不能把“本地数据库”概括为全程离线。
- **授权与消息。** 启用回调会修改客户端设置；Add HUD工具还可能写MCP配置和托管skill。host-tools可开启真实Agent任务并消耗额度。取消发送只停止后续投递，客户端已收到的消息仍可能执行；错误后重试前要核收件会话和回执。
- **客户端差异。** Antigravity相关连接默认关闭；上游分别披露agy并发会话接管问题和内部language server接口限制。这里仅记录官方项目文档的边界，未独立复现，也未调用相关接口。
- **开源与托管服务。** Apache-2.0覆盖公开代码；手机商店、Remote订阅、厂商账户和许可证服务有独立条件。本轮未验制品签名、数据包或端到端运行。

## 补充建议

先以demo和低权限测试账户核支持矩阵，再逐项启用记录读取、MCP、回调、局域网和Remote。记录哪些文件被修改、哪个地址监听、哪些数据离机，以及关闭和撤销后的行为。用测试会话验证批准 / 拒绝、交接、延迟消息、重复发送与恢复；对真实任务以Agent日志及业务回执确认完成，不能凭HUD显示推定。

## 参考资料

- [固定中文README与功能矩阵](https://github.com/jazzenchen/agent-hud-open/blob/5ad3b7611ddcd2dd6897ac942b01cf5c8cc9545e/README.zh-CN.md)
- [0.7.21发行](https://github.com/jazzenchen/agent-hud-open/releases/tag/v0.7.21)、[tag与main比较](https://github.com/jazzenchen/agent-hud-open/compare/ada216359dddb160f7ad6e4fafa702e198bb78e3...5ad3b7611ddcd2dd6897ac942b01cf5c8cc9545e)
- [旧Swift仓库](https://github.com/jazzenchen/agent-hud-native-open)
- [仓库API](https://api.github.com/repos/jazzenchen/agent-hud-open)、[Apache-2.0](https://github.com/jazzenchen/agent-hud-open/blob/5ad3b7611ddcd2dd6897ac942b01cf5c8cc9545e/LICENSE)
