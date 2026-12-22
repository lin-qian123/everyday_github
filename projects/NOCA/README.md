<!-- markdownlint-disable MD013 -->

# NOCA 中文解读

> 主上游：[NVIDIA/NOCA](https://github.com/NVIDIA/NOCA) · 分类：Agent 框架与技能生态 · 核查日期：2026-12-23。repository ID `1308157901`；main / 预发行 `v0.0.2-dev-v1` 均为 `ae9ed5d148dfca28a785139aa37b3e50e23b9c1e`；正式 `v0.0.1` 为 `9f8e5467dd15b950cb00017c225e88d0e4275787`，主线领先74次提交。本页为固定文档、配置和发行元数据静态核查，未安装、调用模型或操作桌面。

## 定位

NVIDIA-Labs Open Computer Agent 是研究电脑操作 Agent 的实验工具：Go CLI 管理目标机与运行环境，Python Agent 在 OpenShell sandbox 内规划任务，通过目标机上的 computer / browser / terminal 三类 HTTPS 控制器执行操作。它不附带模型权重，规划、执行、视觉与评估需要配置模型服务。

适合研究多台隔离桌面、不同模型与操作轨迹；面向研究者的工具定位、目标机权限和最终产物验收都需要保留。OpenShell 约束 Agent 运行环境，目标机控制器仍通过目标用户的会话工作。

## 用法

先读[固定 quickstart](https://github.com/NVIDIA/NOCA/blob/ae9ed5d148dfca28a785139aa37b3e50e23b9c1e/hosted_docs/docs/quickstart/index.mdx)，准备 Linux amd64 / arm64 或 Apple Silicon Mac、Docker、Cosign；创建演示桌面还需 Multipass 与虚拟化。Windows 文档走 WSL2 配独立现有 Ubuntu 桌面，不在 WSL2 内套建 Multipass。独立 Python Agent 要 Python 3.12+、uv 和已运行控制器的目标机。

安装时固定一套完整发行的 CLI、控制器和 `agent-image.json`；quickstart 仍以正式 `v0.0.1` 为例，最新预发行在北京时间12-23发布。开发发行不更新镜像 `latest`，已有 Multipass base 可能复用旧控制器，不能只改下载 tag 就认为环境同步升级。安装脚本、镜像和本机服务的创建步骤应先在一次性环境检查。

完成上游的 gateway、模型路由、VM / sandbox 创建和 link 后，可按以下方式检查并开始小任务；命令未在本轮执行：

```bash
noca version
noca sandbox info docs-native
noca router probe docs-native
noca task start docs-native --task-id docs-screenshot-1 \
  --query 'Take a screenshot of the current desktop and describe what is visible. Do not interact with applications or change files on the target.'
noca task status docs-native --task-id docs-screenshot-1
```

`router probe` 检查连通性而不请求模型；task start 返回启动确认，随后要查状态、批准请求、事件和结果。文档中的只观察提示是任务要求，实际权限应由目标账户和运行配置落实。

## 原理

- CLI 在宿主路由模型请求、保管 provider 凭据，将 sandbox 与独立目标机配对；目标机控制器提供观察、鼠标键盘、浏览器及命令接口。
- 原生运行时由 planner 分解任务、executors 操作、assessor 对要求与证据做完成判断，保存事件与恢复状态。
- 图形操作绑定保存的观察状态；中断后先核对未确定的动作结果，避免直接重复有副作用的动作。完成声明还需关联已记录观察。
- Native、Lite 与 Codex 是不同执行路径。Lite 由外部操作者 / harness 决定请求，不能将原生规划器的行为保证直接移植过去。

出处：[CLI 行为与模式](https://github.com/NVIDIA/NOCA/blob/ae9ed5d148dfca28a785139aa37b3e50e23b9c1e/docs/cli/README.md)、[Agent 架构](https://github.com/NVIDIA/NOCA/blob/ae9ed5d148dfca28a785139aa37b3e50e23b9c1e/agent/docs/architecture.md)。

## 价值

它让“模型能力、目标机操作、批准、证据与恢复”可以分别观察。对需要 GUI、浏览器和终端混用的任务，保存轨迹比仅看模型回答更利于定位失败；多 sandbox / 多目标机便于比较条件一致的模型配置。

上游 README 的 OSWorld 1.0 为 Claude Opus 5.5、360题、完整成功88.1% / 含部分分90.8%；OSWorld 2.1 为108题、44.4% / 83.0%。WebArena-Verified 的76.4%仅对应运行的678 / 812题。题集、完整成功与部分得分分母不同；这些是作者结果，未独立复现，也不等于当前预发行在用户任务上的成功率。

## 风险边界

- 原生任务默认需要工具批准；`--approve-tools` 会为新任务预批全部可用工具。Codex 模式不弹工具批准，不能用原生默认值描述它。目标账户权限、可访问数据与外部网站仍需单独限定。
- 可选 Guardrails 的这条路由集成检查用户文本输入；它不检查模型输出、工具参数 / 结果、图像、parser completions 或 embeddings。启用输入检查不代表所有出口受内容检查。[路由架构](https://github.com/NVIDIA/NOCA/blob/ae9ed5d148dfca28a785139aa37b3e50e23b9c1e/docs/architecture.md)
- 默认 `max_steps=400`、每 executor `max_substeps=400`，全任务 `max_model_requests` 默认无上限。请求、预测、动作与实际费用是不同口径；暂停恢复也不会自动重置预算。[预算与审计](https://github.com/NVIDIA/NOCA/blob/ae9ed5d148dfca28a785139aa37b3e50e23b9c1e/agent/docs/guides/budgets-and-audit.md)
- 截图、浏览内容、模型与工具交换及本地轨迹可能含敏感信息。宿主代持模型 key 不代表模型服务收不到任务内容；还要检查 provider、MCP、目标机和日志的真实数据流。
- NVIDIA 自有代码为 Apache-2.0，第三方与镜像组件保留各自条款。发行列出校验和 / 签名材料属于元数据证据，本轮未下载独立制品并验证其内容。

## 补充建议

先用无业务账户的桌面做观察、一次写文件、批准拒绝、断线恢复和成果核验，再扩大任务。记录 CLI / 控制器 / 镜像 digest、模型路由、提示和批准策略；使用不同模式时分别建验收表。为请求数、运行时间、磁盘和费用设上限，保留可删除的轨迹与目标机快照。先验证任务成功与权限范围，再讨论跨模型或跨产品比较。

## 参考资料

- [固定 README、基准与许可范围](https://github.com/NVIDIA/NOCA/blob/ae9ed5d148dfca28a785139aa37b3e50e23b9c1e/README.md)
- [正式 v0.0.1](https://github.com/NVIDIA/NOCA/releases/tag/v0.0.1)、[预发行 v0.0.2-dev-v1](https://github.com/NVIDIA/NOCA/releases/tag/v0.0.2-dev-v1)、[两版本比较](https://github.com/NVIDIA/NOCA/compare/9f8e5467dd15b950cb00017c225e88d0e4275787...ae9ed5d148dfca28a785139aa37b3e50e23b9c1e)
- [Agent 安装](https://github.com/NVIDIA/NOCA/blob/ae9ed5d148dfca28a785139aa37b3e50e23b9c1e/agent/README.md)、[安全报告入口](https://github.com/NVIDIA/NOCA/blob/ae9ed5d148dfca28a785139aa37b3e50e23b9c1e/SECURITY.md)、[LICENSE](https://github.com/NVIDIA/NOCA/blob/ae9ed5d148dfca28a785139aa37b3e50e23b9c1e/LICENSE)
- [官方文档](https://docs.nvidia.com/noca/docs/overview)、[GitHub API](https://api.github.com/repos/NVIDIA/NOCA)
