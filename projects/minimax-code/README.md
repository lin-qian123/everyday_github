<!-- markdownlint-disable MD013 -->

# minimax-code（MiniMax-AI/minimax-code）

> 记录：2026-12-14（Asia/Shanghai）。公开资料与指定源码静态核查；未安装发行包、登录、接入模型 / MCP / 业务、运行 PTC 或重跑性能基准。正式 v0.8.5 为 `bafeb38276f881d152fbb17848f81f3b063cdc9a`，采样 main `787f87af8420e55fb7f3c51e254db696e6eb3ab2` 领先 7 提交。

## 定位

MiniMax Code 的公开仓库提供终端 TUI、headless CLI、ACP 与共用本地 runtime，并提供 TypeScript SDK 和插件扩展。它可用 MiniMax 账户 / Token Plan，也可接第三方或自托管兼容 API。仓库兼收桌面应用问题，但**不包含桌面应用源码**；不能把桌面宣传能力全部当作公开 CLI 已有功能。

本轮官方 TypeScript daily **+61 stars today**；API 累计 **3,533 stars / 526 forks / 231 open issues**，ID `1256070689`。GitHub 最新正式 Release 是 **v0.8.5**，而 npm `@minimax-ai/code` 当前 `latest` 已为 **0.8.8**；两渠道和制品身份分开，未下载核对 npm 包与公开源码等价性。[GitHub API](https://api.github.com/repos/MiniMax-AI/minimax-code)、[发行](https://github.com/MiniMax-AI/minimax-code/releases/tag/v0.8.5)、[npm 元数据](https://registry.npmjs.org/@minimax-ai/code/latest)。

## 用法

复现实次核读可从 GitHub Release 下载 `minimax-code-0.8.5.tar.gz` 和同名 `.sha256`，核对校验后安装。Release 给出的 archive SHA-256 为 `d3704f09973bfb3504c6272a6f9370cf61bf22d1086e9500f2b20fcba8594e4f`；本轮只核元数据，未下载验包。

```bash
shasum -a 256 -c minimax-code-0.8.5.tar.gz.sha256
npm install --global ./minimax-code-0.8.5.tar.gz --registry=https://registry.npmjs.org/ --include=optional --ignore-scripts=false --allow-scripts=better-sqlite3
mcode --version
```

该源码发行要求 Node 22.19+ 的 22.x、24.2+ 的 24.x，或 25 / 26；无 SQLite 预编译绑定时还需 C/C++ 工具链和 Python。上游称该 archive 通过 Linux / macOS 安装及离线 CLI / BYOK 测试，**Windows 与在线服务未验收**；不是本仓库重测。内置 updater 跟随 npm，后续 GitHub archive 应显式安装，避免不知情换渠道。

在测试工作区启动 `mcode`，以 `/permission status` 检查并选择 Ask，再核 sandbox 设置。大陆账户 `mcode login`、Global `mcode login --region global`；BYOK 可用已配置的 `MCODE_PROVIDER_API_KEY`，示例地址和模型需换成自己的值：

```bash
mcode provider add --name my-provider --base-url https://example.com/v1 \
  --api-format openai-completions --model my-model \
  --api-key-env MCODE_PROVIDER_API_KEY --use
mcode
```

`--use` 会真实连接测试首个模型，通过后保存并选择；失败不保存。省略它会保存但不测试 / 切换。支持 OpenAI Completions、Responses 和 Anthropic Messages 兼容协议；环境变量名不是凭据本身，勿把真实密钥写进项目。[正式 README](https://github.com/MiniMax-AI/minimax-code/blob/bafeb38276f881d152fbb17848f81f3b063cdc9a/README.md)、[安装 / 数据目录](https://github.com/MiniMax-AI/minimax-code/blob/bafeb38276f881d152fbb17848f81f3b063cdc9a/docs/installation.md)。

## 原理

- **共享 runtime**：TUI、普通 `mcode exec` 和 ACP 复用会话、工具调度、权限与持久化层；不是每种界面各有一套模型。
- **PTC / Code Mode**：Agent 生成 `run_code` 程序，由 QuickJS WebAssembly worker 编排工具，把过滤结果交给模型；底层文件 / shell / MCP 仍由宿主执行并经过相应批准。解释器隔离与工具所获主机权限分开。
- **PTC 默认值有文档漂移**：tag 的旧 `tui-capabilities.md` 写默认关闭，但同一 tag 的 `effective-ptc.ts` 与 TUI / 普通 headless / ACP 入口启用默认值；显式选择可覆盖，`mcode exec review` 例外沿用 build default。不可只抄旧手册。[解析](https://github.com/MiniMax-AI/minimax-code/blob/bafeb38276f881d152fbb17848f81f3b063cdc9a/packages/config/src/effective-ptc.ts)、[TUI 入口](https://github.com/MiniMax-AI/minimax-code/blob/bafeb38276f881d152fbb17848f81f3b063cdc9a/packages/tui/src/tui/launcher.ts)、[exec 入口](https://github.com/MiniMax-AI/minimax-code/blob/bafeb38276f881d152fbb17848f81f3b063cdc9a/packages/tui/src/cli/run-exec-command.ts)、[ACP 入口](https://github.com/MiniMax-AI/minimax-code/blob/bafeb38276f881d152fbb17848f81f3b063cdc9a/packages/tui/src/cli/run-acp-command.ts)。
- **长任务**：Goal 有 worker token / turn / active-time 可选限制与重复回复断路器，并可采用 evaluator / verifier；配置默认未填 token / turn / active-time 硬限，验证器另有预算项。[Goal 配置](https://github.com/MiniMax-AI/minimax-code/blob/bafeb38276f881d152fbb17848f81f3b063cdc9a/packages/config/src/goal-config.ts)。
- **接入与扩展**：BYOK、MCP、插件、托管 connectors、媒体和 mcode-tools 各自有授权、额度与分发依赖；公开源码不是这些外部服务的实现或访问许可。

## 价值

可比较一个共享 runtime 如何处理交互、自动脚本与编辑器接入，以及工具批量执行、会话恢复、权限和成本约束之间的取舍。PTC 有望减少工具往返和上下文冗余，实际收益应同时测任务正确率、完整 token / 实扣和重试，不能从“默认开启”推出速度 / 成本必然改善。

main 新 README 和技术报告入口提供 harness 设计线索；本轮未逐页核读报告或复现其评测，不摘性能结论。公开问题总数也不能直接视为 CLI 未修复 bug 数，含 PR 与桌面产品报告。

## 风险边界

- **权限与沙箱独立**：tag `permissionMode` 默认 **auto**；sandbox 默认 **disabled / full_access**。显式启用的模式仍需实际验证。`sandbox-config.ts` 将旧 network deny / deniedDomains 校验后归一成 `allow_all`，不能把这些旧配置当网络隔离。[默认配置](https://github.com/MiniMax-AI/minimax-code/blob/bafeb38276f881d152fbb17848f81f3b063cdc9a/packages/config/src/config.ts)、[沙箱默认](https://github.com/MiniMax-AI/minimax-code/blob/bafeb38276f881d152fbb17848f81f3b063cdc9a/packages/config/src/sandbox-settings.ts)、[网络归一化](https://github.com/MiniMax-AI/minimax-code/blob/bafeb38276f881d152fbb17848f81f3b063cdc9a/packages/config/src/sandbox-config.ts)。
- **遥测默认关闭不等于无联网**：三个自动通道各需 opt-in；账户关联诊断和用户反馈另有数据边界。v0.8.5 的关闭变量针对遥测，不能承诺阻止所有启动联网；main 后续 `2d23ee8` 才补充阻止自动更新检查 / 模型目录刷新的行为，并退役旧 updater / encrypted prompt 路径。该修复尚未进入 GitHub v0.8.5，不推定 npm 0.8.8 是否已含。[正式遥测](https://github.com/MiniMax-AI/minimax-code/blob/bafeb38276f881d152fbb17848f81f3b063cdc9a/docs/telemetry.md)、[后续修复](https://github.com/MiniMax-AI/minimax-code/commit/2d23ee8e7a7114e8d424ef455537069b2dcd102a)、[main 遥测](https://github.com/MiniMax-AI/minimax-code/blob/787f87af8420e55fb7f3c51e254db696e6eb3ab2/docs/telemetry.md)。
- **本地数据可含凭据**：默认 `~/.minimax`，profile 与 `MINIMAX_DATA_DIR` / `MAVIS_DATA_DIR` 可改变位置；配置可能存 API keys，源码版与 npm 版可能共享用户数据。安装目录不同不代表凭据隔离，切换路径也不会自动迁移。
- **暂停不等于取消全部工作**：tag 文档区分 Esc 取消本进程会话拥有的任务，与 `/clear` / 切换会话只暂停当前 turn、保留后台工作；另一 runtime 的任务不会一并取消。Goal worker 限额也不自动构成含验证器、子任务、媒体、重试的总账单上限。[能力与停止行为](https://github.com/MiniMax-AI/minimax-code/blob/bafeb38276f881d152fbb17848f81f3b063cdc9a/docs/tui-capabilities.md)。
- **源码、制品与服务不同**：GitHub tag、main、npm、桌面和后端分别核验；checksum 校验一致性不证明业务正确或依赖安全。第一方默认 MIT，Sandbox Runtime、第三方、素材和工具制品保留各自许可。[许可范围](https://github.com/MiniMax-AI/minimax-code/blob/bafeb38276f881d152fbb17848f81f3b063cdc9a/LICENSE-STATUS.md)、[安全说明](https://github.com/MiniMax-AI/minimax-code/blob/bafeb38276f881d152fbb17848f81f3b063cdc9a/SECURITY.md)。

## 补充建议

1. 固定具体制品 / SHA，在隔离数据目录和合成项目试用；分别确认 Ask / Auto / Full access、PTC 子调用批准与实际文件 / 网络边界。
2. A/B 比较普通工具与 PTC，检查全量子结果、过滤遗漏、取消、compaction 和多会话，不只比较返回长度。
3. 显式设置 Goal 限额，统计 worker / verifier / 后台与外部服务实扣；测试 Esc、切换会话、崩溃和跨进程恢复。
4. 以本地 mock 和联网记录比较 v0.8.5 / main 的启动路径，再决定是否升级；上游离线测试不能替代真实账户、媒体、业务写入和 Windows 验收。

## 参考资料

- [仓库](https://github.com/MiniMax-AI/minimax-code)、[v0.8.5 Release](https://github.com/MiniMax-AI/minimax-code/releases/tag/v0.8.5)、[main 比较](https://github.com/MiniMax-AI/minimax-code/compare/bafeb38276f881d152fbb17848f81f3b063cdc9a...787f87af8420e55fb7f3c51e254db696e6eb3ab2)
- [正式 README](https://github.com/MiniMax-AI/minimax-code/blob/bafeb38276f881d152fbb17848f81f3b063cdc9a/README.md)、[main README](https://github.com/MiniMax-AI/minimax-code/blob/787f87af8420e55fb7f3c51e254db696e6eb3ab2/README.md)
- [安装与渠道](https://github.com/MiniMax-AI/minimax-code/blob/bafeb38276f881d152fbb17848f81f3b063cdc9a/docs/installation.md)、[能力 / 证据范围](https://github.com/MiniMax-AI/minimax-code/blob/bafeb38276f881d152fbb17848f81f3b063cdc9a/docs/tui-capabilities.md)
- [QuickJS worker](https://github.com/MiniMax-AI/minimax-code/blob/bafeb38276f881d152fbb17848f81f3b063cdc9a/packages/harness/src/agent-host/runner/ptc/quickjs-worker.ts)、[许可范围](https://github.com/MiniMax-AI/minimax-code/blob/bafeb38276f881d152fbb17848f81f3b063cdc9a/LICENSE-STATUS.md)
