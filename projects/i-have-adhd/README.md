<!-- markdownlint-disable MD013 -->

# i-have-adhd：行动优先的回答规则与多宿主接入

## 定位

`ayghri/i-have-adhd` 以十条规则约束 coding-agent 输出：行动优先、编号、减少旁支、展示状态与具体下一步。它是提示与交互配置，名称借用 ADHD 友好表达，README 明确不要求诊断；不是临床工具或有效性证明。[仓库](https://github.com/ayghri/i-have-adhd)

2026-12-09 Python daily **+308**；API **65,544 stars / 3,862 forks / 44 open issues**，ID `1238120057`，MIT。正式 Release **v0.5.0**（12-06），tag `8347fdd`；主线 `a4335cf` 比它领先 **5 commits**。旧档案“无 Release / 0.2.0”已过时；Kiro CLI 文档与 Copilot hook JSON 修正属于主线差异，不能写成 0.5.0 已包含。[发行](https://github.com/ayghri/i-have-adhd/releases/tag/v0.5.0) / [差异](https://github.com/ayghri/i-have-adhd/compare/8347fdd7968f65f25748708f3baa59626b42dce5...a4335cffce3664fbbd2731f6f7f376972641a3d8)

## 用法

先读 [INSTALL](https://github.com/ayghri/i-have-adhd/blob/a4335cffce3664fbbd2731f6f7f376972641a3d8/INSTALL.md)、[核心规则](https://github.com/ayghri/i-have-adhd/blob/a4335cffce3664fbbd2731f6f7f376972641a3d8/skills/i-have-adhd/SKILL.md)及目标 manifest；skill-only、plugin、extension、用户级规则不是相同安装。以当前 Codex 文档为例：

```sh
codex plugin marketplace add ayghri/i-have-adhd --ref main
codex plugin add i-have-adhd@i-have-adhd
codex plugin list
```

上游例子的 main 会变化，评估应固定已审阅 ref 并核实际安装内容。显式调用 `$i-have-adhd`，停止用 `stop adhd mode` / `normal mode`。卸载用 `codex plugin remove i-have-adhd` 与 `codex plugin marketplace remove i-have-adhd`。Codex 文档的 always-on 方案是修改 `~/.codex/AGENTS.md`，会扩大到多个项目；不能把 Claude flag 路线照搬为该文档方案。本轮未安装、激活或改用户配置。

## 原理

- **持续提示约束**：核心 skill 的 disable-model-invocation 为 true，表达显式调用意图；实际语义依宿主，规则要求跨话题持续到停止指令。
- **完整性例外**：完整解释请求应完整回答，列表上限只管呈现，不得限制检索 / 分析或删必须信息，更高优先级宿主指令优先。
- **包装含可执行逻辑**：通用 plugin.json 经 extensions.com.openai.hooks 声明 hook；Claude / Copilot 可选 always-on 检查配置目录标志并读 skill；Pi / OpenCode 等另有代码与状态。整个仓库不能描述为“仅 Markdown、无脚本”。[manifest](https://github.com/ayghri/i-have-adhd/blob/a4335cffce3664fbbd2731f6f7f376972641a3d8/plugin.json) / [Node hook](https://github.com/ayghri/i-have-adhd/blob/a4335cffce3664fbbd2731f6f7f376972641a3d8/hooks/always-on.mjs)
- **评测入口**：generation 与 judge 分开、条件名打乱、相同 case / trial 比较并支持恢复；工具存在不等于所有宿主和真实工具执行已验证。

## 价值

把“简洁、先说怎么做”变成可审阅、可版本化的规则，便于团队调整及 A/B。收益应以目标用户理解、任务完成率和关键条件保留情况评价。

## 风险边界

- **历史评测未过门槛**：[RESULTS](https://github.com/ayghri/i-have-adhd/blob/a4335cffce3664fbbd2731f6f7f376972641a3d8/evals/RESULTS.md)记录 08-02 Claude Opus 4.8 / Claude Code 2.1.220、14 cases × 3 trials，每条件 42 rows；weighted 4.045 → 4.473，但 candidate 仍有 3 blockers，明确 **Release gate: FAILED**。这是历史 harness 结果，不是本轮运行或 0.5.0 新版验收。
- **分母与机制限制**：该运行禁用工具，agent-owned-edit 却要求真实修改；剔除此不匹配 case 后仍有 blocker。partial-success 记录无证据断言原因的退步；同模型家族 judge、三次重复限制外推。
- **预算不是完整账单**：metered runner 默认每 condition 的 harness 预算 25 美元；unmetered 默认拒绝，启用后不能同时配显式美元预算，因为无法强制累计额度。measure 排除 judge 及未落盘失败 / 重试费用，缺成本填 null，不是 0。[评测说明](https://github.com/ayghri/i-have-adhd/blob/a4335cffce3664fbbd2731f6f7f376972641a3d8/evals/README.md)
- **基线污染与残留**：用户 plugins / hooks / memory / always-on 可能进入 baseline，须隔离设置来源并固定模型。停止本次模式不等于删持久 flag / 用户规则，卸载按路线清理。
- **表达与效果分开**：短输出不证明正确、少遗漏或适合每位用户；具体时间 / 原因没有证据时不应凭格式编造。MIT 许可不保证远端 skill 或插件代码安全。

## 补充建议

1. 独立 profile 做 opt-in 试用，固定宿主、模型、规则 ref；验调用、跨话题、停止、重开和卸载。
2. 联合评价答案位置、关键条件漏失、追问、任务完成率、token / 成本，加入无证据失败与长解释案例。
3. 修复真实工具 case 的 fixture / 权限匹配，再增加独立 judge 和目标用户试读，保留失败 blocker。
4. Copilot JSON hook 与 Kiro 主线支持单独验收，核 flag、用户级规则与卸载残留。

## 参考资料

- [REST 元数据](https://api.github.com/repos/ayghri/i-have-adhd)、[v0.5.0](https://github.com/ayghri/i-have-adhd/releases/tag/v0.5.0)
- [固定 rubric](https://github.com/ayghri/i-have-adhd/blob/a4335cffce3664fbbd2731f6f7f376972641a3d8/evals/rubric.md)、[生成脚本](https://github.com/ayghri/i-have-adhd/blob/a4335cffce3664fbbd2731f6f7f376972641a3d8/scripts/run_evals.py)
- [上游推荐的早期第三方视频](https://www.youtube.com/watch?v=NEl8kPWZP_Y)、[LICENSE](https://github.com/ayghri/i-have-adhd/blob/a4335cffce3664fbbd2731f6f7f376972641a3d8/LICENSE)

核查范围：连接器核元数据、主线 / tag、发行、5-commit compare 和非截断 116 项 tree；抽查文档、规则、manifest、hook、评测脚本，未运行宿主或评测，未完成视频观看。
