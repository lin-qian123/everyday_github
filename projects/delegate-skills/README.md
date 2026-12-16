<!-- markdownlint-disable MD013 -->

# delegate-skills：把编码任务交给不同 CLI，并由调用方审查落地

## 定位

[amElnagdy/delegate-skills](https://github.com/amElnagdy/delegate-skills) 是跨编码 CLI 的技能与本地调度脚本集合：写任务简报，启动独立 implementer，读取结果，审查真实 diff，再由调用方提交。适合有多个 CLI / 订阅、希望按任务分工的开发者。

2026-12-17 核读默认 **master `b61f641`**（12-09 UTC），repository ID `1269124956`。非截断 tree 263 项中有 **21 个 delegate skill + 1 个 setup skill**。GitHub releases 列表为空，但 tags 有 `v0.5.0`（`3b09007`）；master 已领先该 tag **213 个提交**。`codex-delegate` 的 metadata.version 也为 0.5.0，不能据此认定当前脚本等于 tag 制品。本轮未安装或派发任务。

## 用法

先有 Node 18+、git、可执行 shell 的主 Agent，以及已安装并按终端方式认证的目标 CLI。各 implementer 的平台、版本和参数要求分别看对应 SKILL.md。

```bash
# 以下为上游安装示例，本轮未执行；--list 也会调用远程安装工具
npx skills add amElnagdy/delegate-skills --list
npx skills add amElnagdy/delegate-skills --skill codex-delegate
# 需要历史固定版本时可用 @v0.5.0；本页当前行为以 master SHA 为准
```

也可单装 `delegate-setup`，先发现 CLI，再提出 feature / tests / ui 等 lane 配置，审阅完整内容后写入。setup 不派发编码任务；发现过程可能启动目标 CLI 做版本 / 模型列表探测，目标 CLI 可能联网。

使用时在简报中写全目标、允许修改范围、已有修改、验收命令和交付要求。Codex 示例：

```bash
# <skill-dir> 是所安装 codex-delegate 的目录；示例路径需替换
node "<skill-dir>/scripts/relay.mjs" --brief brief.txt --cd /path/to/repo --timeout 2h
# 审查任务可加 --read-only；隔离用户配置可另加 --ignore-user-config
```

完成需同时看退出码、`result.json`、stderr、工作区 diff 和实际验收结果。优先按结果中的 `threadId` 用 `--session` 接续；`--resume-last` 的“最近”可能被其他会话改变。首次写入的默认 sandbox 与恢复时继承的配置不同，恢复时需要的 sandbox / 网络 / 项目文档等覆盖参数应重新明确。

## 原理

- 每个 delegate 自带 Node 内置模块实现的 `relay.mjs`，启动真实 CLI 与 git，输出 `delegate-relay.result.v1`：状态、退出码、信号、CLI 版本、最终报告、Git 可见文件状态及可用的会话 ID。临时目录保存 brief、日志和结果。
- Fleet 将任务 lane 映射到 implementer 与 model / effort 等可选参数。全局配置可按 orchestrator 身份覆盖；项目 `.delegate/config.json` 按整条 lane 覆盖全局。显式运行参数优先。
- 项目 lane 的信任绑定配置内容的 SHA-256，批准记录存于工作树 Git 元数据；克隆或编辑配置后不匹配就拒绝调度。这个机制针对 lane 配置，不证明整个仓库内容可信。
- Codex 新任务默认 `workspace-write`；恢复任务未显式指定 sandbox 时使用 Codex 的恢复配置。`--clean-env` 默认关闭，打开后只过滤继承环境变量；用户目录、文件凭据与系统权限仍取决于宿主。

## 价值

统一 brief → dispatch → result → review → commit 的交付接口，减少切换 CLI 的重复劳动。lane 适合明确边界的重构、补测试或界面任务；统一结果方便排队与失败接续。是否更省钱取决于具体订阅条款、模型消耗、失败重试和复核工时，本轮没有费用或质量对照实验。

## 风险边界

| 边界 | 已核事实与使用含义 |
| --- | --- |
| 同名“只读”强度不同 | Codex 使用 read-only sandbox；Grok / MiniMax 等路径主要是指令或事后 Git tripwire，不能统一理解为操作系统拒写。Antigravity 的 terminal sandbox 不阻止 Edit 工具写文件。 |
| 默认权限并不统一 | Codex workspace-write、Claude acceptEdits、Cursor force、Kimi auto 等各不相同。简报中的目录范围不能替代宿主隔离。 |
| 不提交的范围 | 上游约定 relay 不负责提交，并对 Aider 显式关闭自动提交；这不证明每种底层 CLI 的所有 shell / 工具都无法运行 Git。仍须检查 HEAD 与预存修改。 |
| 状态不等于交付质量 | Codex completed 主要由进程退出与 watchdog 判定；部分子任务错误可能仅在报告 / stderr。必须重跑目标项目验收。 |
| 文件状态不等于完整审计 | touchedFiles 基于 Git 状态，不能穷尽 ignored 文件、已还原编辑或仓库外写入，也不能自动归因给某个并发进程。 |
| 无自有遥测不等于无外发 | 上游称 relay 自身不联网、不读凭据、不发遥测；它启动的模型 CLI、MCP 和继承配置各有数据出口。简报 / 日志也可能含源代码。 |
| 时间不等于费用 | Codex watchdog 默认关闭；显式 timeout 只限制时长，不是 token / 金额限额。终止后可能已有文件修改。 |
| 修复的具体范围 | 最新 agy relay 会把日志中的 MCP print-mode soft-deny 标成 failed 并记录 deniedTool；未证明所有 CLI 都能捕获每一种“退出成功但没做事”。 |

README 的平台 / 版本验证清单是维护者报告，混合真实调用、stub 与契约测试。本页只抽读 Codex、setup、agy 和总体接口，未复现该清单，也未审计全部 21 个适配器。源码 MIT，第三方 CLI / 模型与服务条款分别适用。

## 补充建议

先固定技能提交、CLI 版本、模型和费用上限，用无敏感仓库跑一个小任务。接续时指定准确 session，保留简报、完整 stderr、结果与前后 diff。把“进程正常结束、任务做对、权限受限、费用可接受”分别验收；对 advisory read-only 路径使用可丢弃副本和实际 OS 隔离。随后再评估一条 lane，不宜一次启用全部执行器。

## 参考资料

- [固定 README：权限矩阵、安装与维护者验证范围](https://github.com/amElnagdy/delegate-skills/blob/b61f641b8a84a8be7659de9818cabefbb0e2eefb/README.md)
- [Codex skill](https://github.com/amElnagdy/delegate-skills/blob/b61f641b8a84a8be7659de9818cabefbb0e2eefb/skills/codex-delegate/SKILL.md)、[dispatch / 恢复 / 环境说明](https://github.com/amElnagdy/delegate-skills/blob/b61f641b8a84a8be7659de9818cabefbb0e2eefb/skills/codex-delegate/references/dispatch-and-poll.md)、[relay 源码](https://github.com/amElnagdy/delegate-skills/blob/b61f641b8a84a8be7659de9818cabefbb0e2eefb/skills/codex-delegate/scripts/relay.mjs)
- [Fleet schema](https://github.com/amElnagdy/delegate-skills/blob/b61f641b8a84a8be7659de9818cabefbb0e2eefb/skills/delegate-setup/references/schema.md)、[配置与内容信任实现](https://github.com/amElnagdy/delegate-skills/blob/b61f641b8a84a8be7659de9818cabefbb0e2eefb/skills/delegate-setup/scripts/config.mjs)、[agy relay](https://github.com/amElnagdy/delegate-skills/blob/b61f641b8a84a8be7659de9818cabefbb0e2eefb/skills/agy-delegate/scripts/relay.mjs)
- [仓库 API](https://api.github.com/repos/amElnagdy/delegate-skills)、[Releases](https://api.github.com/repos/amElnagdy/delegate-skills/releases)、[Tags](https://api.github.com/repos/amElnagdy/delegate-skills/tags)、[v0.5.0 到本轮 master](https://github.com/amElnagdy/delegate-skills/compare/3b0900706e4fba88c13f590ea8dd43014c6a3e55...b61f641b8a84a8be7659de9818cabefbb0e2eefb)
