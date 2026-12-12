<!-- markdownlint-disable MD013 -->

# locally-uncensored：本地创作、可选 Cloud 与分层 Agent 权限

- 上游：[`PurpleDoubleD/locally-uncensored`](https://github.com/PurpleDoubleD/locally-uncensored)，ID `1191052193`。2026-11-14 初录，2026-12-13 原位刷新。
- 正式 [v3.1.6](https://github.com/PurpleDoubleD/locally-uncensored/releases/tag/v3.1.6)，UTC 12-08 18:47 发布，tag `5897b44c7e04398f7fc65f9fabac4f63845b3176`；master 快照 `5fe8986b8addd778d61c501ad68c3f4c155ab33f` 多 39 个提交，未发布行为不归正式包。
- TypeScript daily **+204**；[API 累计](https://api.github.com/repos/PurpleDoubleD/locally-uncensored)为 **8,186 stars / 1,142 forks / 50 open issues**（含 PR）。

## 定位

LU 整合聊天、检索、Code、Agent、图像 / 视频、语音与模型管理。本地用 LU Engine、Ollama、LM Studio、ComfyUI 或 Mac 后端，也可选 BYOK provider、LU Cloud 与远程访问。“本地”取决于所选功能和后端。

3.1.6 加入 Qwen 4 普通 / uncensored 目录、更新 LU Engine，并修 Cloud 长历史压缩、GPU 部分卸载提示和 Mac 图像环境安装。依据发行说明与指定源码，未独立运行模型或生成媒体。

## 用法

按固定 Release 选 Windows 10 / 11 x64、Linux 包、macOS 14+ Apple Silicon DMG 或 Android 7+ arm64 APK；Intel Mac 不支持。tag 的 README 仍写 3.1.5 下载与当前版本，应以已核 3.1.6 发行页为准。该版 Android 说明称手机无新功能，不能把所有桌面修复套到手机。

先验证硬件容纳的聊天模型，再开媒体 / Agent。Qwen 4 的 20–50 GB 文件范围与设备门槛是目录建议，不保证所有上下文下实际内存；权重、视觉组件、后端和许可都需固定。

在 Agent Permissions 分别看普通类别 / 单工具权限、Run agent commands in a sandbox 和命令批准检查。后两者默认关闭，不能从 Ask First 推断已启用。要隔离时先核平台、目录和网络选项，不能只选界面的 Sandbox 文件夹。

聊天先保留独立备份并验恢复。3.0.10 修复过 3.0.8 / 3.0.9 的备份覆盖，是历史故障线索；更新不能重建已无副本的数据。Mac README 仍列 Beta 与部分功能未充分验证，有 DMG 不代表平台等价。

## 原理

TypeScript / Tauri / Rust 调度推理、文件、命令与媒体。桌面默认 filesystem、terminal、desktop、image、video、workflow、mcp 为 confirm，web / system 为 auto；单工具覆盖优先，手机另有默认值。模型在 Cloud 时，获准的本机工具仍可能在用户电脑执行。

旧 3.0.6 手册只讲目录约束；3.1.5 正式说明已引入可选 OS 沙箱，3.1.6 固定 agent_sandbox.rs 有 macOS Seatbelt、Linux bubblewrap 探测实现，Windows 此构建不支持。默认 mode Off、block_network false；启用后的工作区写入、秘密目录保护与联网开关分别核，降低限制会弹系统确认。

命令批准检查是另一默认关闭机制，由 core 为准确命令给出一次性批准。3.1.6 批准卡增加 shell、参数和输入，Always allow 仅覆盖普通命令；普通工具确认、该检查与 OS 沙箱不是同一层。

## 价值

适合统一管理本机模型与创作后端。近期工程价值在依赖 / 模型校验、命令完整展示、可选隔离、恢复和平台限制；“uncensored”不证明质量、工具可靠性或模型适配。

## 风险边界

- **版本漂移**：tag 中 Sandbox 手册仍标针对 3.0.6。master 后续包含整机工具范围调整，另有 Windows sandbox 开发目录，但所核 master agent_sandbox.rs 仍明言 Windows 不支持；目录存在不能当已交付功能。
- **执行与停止**：沙箱关闭时命令有当前用户能力；目录不能限制全部 shell / MCP。上游称开启 OS 沙箱时，本机命令启动的 MCP 也在各自文件夹内运行；远程 MCP、桌面控制和业务授权另核。停止一轮不等于后台全停，需看 Agents 面板和费用。
- **下载与更新**：3.1.6 加强目录模型文件校验，并固定 Mac 图像依赖版本 / checksum，不覆盖任意自加模型或插件。安全说明列启动后与至多每六小时检查更新；Windows 初装器当时仍无代码签名，更新 minisign 与 Mac notarization 是不同保证。本轮未验包、验签或核构建复现。
- **隐私与 Cloud**：模型目录、下载、更新、Web、BYOK、Cloud、远程各有出口。隐私页还列 Cloud 切换计数与目录请求，“无 analytics kit”不等于零网络事件。密钥的系统 keychain / 本地回退、共享日志和备份须另核。
- **压缩与费用**：发行称修复 Cloud 摘要截断仍计费，并可能用另一模型为无限思考模型摘要；未独立核上下文、重试账单和恢复。checksum 不证明权重来源许可、无恶意或答案正确。
- **许可与验收**：应用 AGPL-3.0-only，模型、LoRA、插件和服务分别核许可。作者硬件试跑、演示和目录不能推广为完整兼容、独立安全审计或媒体艺术验收。

## 补充建议

固定 3.1.6、模型 revision、后端和平台，在可恢复目录分别验允许 / 拒绝、一次性批准、沙箱读写 / 联网、MCP、停止、恢复与更新失败。媒体还需完整观看、试听与人工接受。

本轮仅公开资料与指定源码静态抽查；master 非截断 tree 7,165 项用于定位，不是整仓审计。未安装、改用户配置、连接后端 / 账户、调用 Cloud、下载独立权重 / 制品 / 媒体或做性能与安全实验。

## 参考资料

- [3.1.6](https://github.com/PurpleDoubleD/locally-uncensored/releases/tag/v3.1.6)、[3.1.5 沙箱与批准检查](https://github.com/PurpleDoubleD/locally-uncensored/releases/tag/v3.1.5)、[tag 中旧 README](https://github.com/PurpleDoubleD/locally-uncensored/blob/5897b44c7e04398f7fc65f9fabac4f63845b3176/README.md)。
- [正式版 OS 沙箱](https://github.com/PurpleDoubleD/locally-uncensored/blob/5897b44c7e04398f7fc65f9fabac4f63845b3176/src-tauri/src/agent_sandbox.rs)、[工具默认值](https://github.com/PurpleDoubleD/locally-uncensored/blob/5897b44c7e04398f7fc65f9fabac4f63845b3176/src/api/mcp/types.ts)、[覆盖与迁移](https://github.com/PurpleDoubleD/locally-uncensored/blob/5897b44c7e04398f7fc65f9fabac4f63845b3176/src/stores/permissionStore.ts)。
- [针对 3.0.6 的目录手册](https://github.com/PurpleDoubleD/locally-uncensored/blob/5897b44c7e04398f7fc65f9fabac4f63845b3176/docs/guide/agent-sandbox/index.html)、[隐私](https://github.com/PurpleDoubleD/locally-uncensored/blob/5897b44c7e04398f7fc65f9fabac4f63845b3176/docs/privacy/index.html)、[安全与更新](https://github.com/PurpleDoubleD/locally-uncensored/blob/5897b44c7e04398f7fc65f9fabac4f63845b3176/SECURITY.md)。
- [正式到 master 的 39 个提交](https://github.com/PurpleDoubleD/locally-uncensored/compare/v3.1.6...5fe8986b8addd778d61c501ad68c3f4c155ab33f)、[master 沙箱支持](https://github.com/PurpleDoubleD/locally-uncensored/blob/5fe8986b8addd778d61c501ad68c3f4c155ab33f/src-tauri/src/agent_sandbox.rs)。
