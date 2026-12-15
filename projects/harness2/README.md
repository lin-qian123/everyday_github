<!-- markdownlint-disable MD013 -->

# harness2（Harness²）

## 定位

Harness² 研究如何在**模型权重固定**时，递归改进 Agent 的提示、工具、记忆、技能、脚本和编排。它是可复现研究框架，适合比较执行轨迹与改进策略；Google Research 仓库明确表示它不是 Google 官方支持的产品。

2026-12-16 快照：Python daily **+246 stars**；API 累计 **29,008 stars / 2,911 forks / 224 open issues**（含 PR）。上游 ID `1407951147`，main 固定到 `6868817518876de8fd170c6a8354daca273b6191`，提交日期 2026-11-02 UTC。包配置为 `0.1.0`；本轮 GitHub releases 为空，不能把配置号当正式发行。以下为文档与指定源码静态核读，未安装或跑基准。

## 用法

上游基准环境为 Linux、Python 3.12；包声明支持 `>=3.12,<3.14`。先在独立研究环境固定源码，再选择无需模型凭据的确定性 demo：

```bash
git clone https://github.com/google-research/harness2.git
cd harness2
git checkout 6868817518876de8fd170c6a8354daca273b6191
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install -e '.[render]'
harness2-demo --output runs/demo --k 2
```

Demo 使用脚本化编辑器和真实 Python 执行，只验证研究流程接线，不证明模型会自主学习。正式实验另需 Node.js 20+、Google Cloud CLI、Vertex AI 项目 / 模型权限与凭据；LAB 需要 Pandoc / Poppler，WorkBuddy-Bench 需要 Docker。按[安装指南](https://github.com/google-research/harness2/blob/6868817518876de8fd170c6a8354daca273b6191/docs/SETUP.md)配置 `.env`，不要把凭据提交到仓库。

以单个 LAB 领域、单任务为例；安装会下载依赖和数据，正式运行及评判会产生 API 费用：

```bash
harness2-setup lab --dry-run
harness2-setup lab
harness2-check --bench lab
harness2 --bench lab --k 1 --mode parallel \
  --only-domains antitrust-competition --max-tasks 1 --dry-run
harness2 --bench lab --k 1 --mode parallel \
  --only-domains antitrust-competition --max-tasks 1
harness2-judge --bench lab --k 1 --mode parallel
harness2-report --bench lab --k 1 --mode parallel
```

`--max-tasks` 是**每领域**上限；检查不测试真实模型可用性。切换 Codex 时，setup / check / run / judge / report 都要一致加 `--substrate cx`；其 Responses API bridge 与 WorkBuddy 的容器联网配置另见安装指南。本文命令仅供复现，当前运行未执行。

## 原理

1. **任务层**：固定模型和当前任务，先运行基础 harness；提出一般性与领域性编辑，试跑候选，再根据行为差异组合新 harness。改进过程不把 ground truth / grader 结果作为反馈。
2. **改进层**：采用结果后反思，把 harness 与有证据支持的经验存入领域库，供后续任务使用；同领域按顺序执行，跨领域可并发。
3. **两种预算**：parallel 以 `k` 个基础执行支持 `k` 个一般候选、`k` 个领域候选和 `k` 个组合；sequential 进行 `k` 轮逐步改进。源码名义调度为 **4k 次 rollout + 3k 个改进阶段**，还未包含选择、反思、评判、重试的完整费用。
4. **选择与评判分离**：当前选择池只有 `k` 个最终候选，明确排除 base，没有“结果变差就保留 base”的选项。`k=1` 直接交付唯一最终候选，不启动选择模型；独立 judge 随后评分，失败评判保持未评分。

依据：[递归调度](https://github.com/google-research/harness2/blob/6868817518876de8fd170c6a8354daca273b6191/harness2/core/recursion.py)、[选择实现](https://github.com/google-research/harness2/blob/6868817518876de8fd170c6a8354daca273b6191/harness2/core/selection.py)、[领域库](https://github.com/google-research/harness2/blob/6868817518876de8fd170c6a8354daca273b6191/harness2/core/library.py)。

## 价值

价值在于把“改提示后似乎更好”变成带执行轨迹、候选比较、采用记录与领域经验的实验流程，并支持 OpenCode / Codex 及 JobBench / LAB / WorkBuddy-Bench。

上游 README 报告三种专业基准、四种模型—harness 配置下的最大收益：WorkBuddy **11.5 points**、JobBench **4.5 points**、LAB partial pass rate **11.8 个百分点**。这些是作者特定配置中的结果，不是所有任务的平均改善，也不是我们复现的结论。比较还应计入多次执行和评判成本，不能从“权重不变”推出“免费提高”。

## 风险边界

| 边界 | 已核事实与采用含义 |
| --- | --- |
| 执行权限 | 上游明示执行器不限网，Codex 使用绕过批准与 sandbox 的参数；harness 内 guardrails 或目录提示不构成 OS 隔离。用专用环境、最小权限与外部网络策略控制。 |
| 基准污染 | 官方实验指南披露，一次验证中的 Codex 自行下载了当前 JobBench 任务 rubric。去掉 improver 输入里的答案并不能阻止执行器联网获取公开评分标准；这不证明全部历史成绩受污染。 |
| 环境凭据 | `SCRUB_ENV` 清除列举的 token，按渠道保留所需项；未列出的变量继续传递，部分本地 helper 仍收全环境。它不是完整凭据隔离或源码脱敏。 |
| 成功与恢复 | JobBench 当前 runner 会记录超时 / 非零退出，但已有非空输出仍可能保留为 deliverable；有文件不等于正常完成或正确。重跑接续也不撤销网络 / 文件副作用。 |
| 数据与费用 | runs / 领域库存放产物、轨迹与经验；模型调用外发相应上下文。`k`、timeout、任务数不是美元预算上限。 |
| 许可与服务 | 核心 Apache-2.0；第三方 runner、数据集和模型另有条款。WorkBuddy 文档提示其自定义许可含地域限制，使用前须核原文；不能用根许可证覆盖全部依赖。 |

依据：[实验与联网披露](https://github.com/google-research/harness2/blob/6868817518876de8fd170c6a8354daca273b6191/docs/EXPERIMENTS.md)、[Codex 参数](https://github.com/google-research/harness2/blob/6868817518876de8fd170c6a8354daca273b6191/harness2/substrate/codex.py)、[环境过滤](https://github.com/google-research/harness2/blob/6868817518876de8fd170c6a8354daca273b6191/harness2/config.py)、[JobBench runner](https://github.com/google-research/harness2/blob/6868817518876de8fd170c6a8354daca273b6191/harness2/benchmarks/jb_opencode_runner.py)、[基准条款入口](https://github.com/google-research/harness2/blob/6868817518876de8fd170c6a8354daca273b6191/docs/BENCHMARKS.md)。

## 补充建议

- 固定模型、任务分区、judge、联网规则、源码 SHA 和下载时记录的 JobBench 数据 revision；`--seed` 控制任务顺序，不控制模型采样。
- 同时报告 base 与 refined 的质量、失败 / 未评分比例、总调用费和墙钟时间。base 需另用 `harness2-judge --bases` 评判，默认 report 只汇总 refined。
- 在已配置的测试环境中，从单领域单任务开始；专门验证拒绝越界、评分泄漏、超时保留产物和中断恢复。切换模型 / 任务选择时使用新的 `HARNESS2_RUNS_DIR`。
- 不把自改 guardrails、无标签选择或领域经验当作安全证明；新增脚本、plugins 和 subagent 行为应逐项审阅。本文未运行这些流程。

## 参考资料

- [主上游](https://github.com/google-research/harness2)、[固定 README](https://github.com/google-research/harness2/blob/6868817518876de8fd170c6a8354daca273b6191/README.md)、[项目网站](https://harness2.github.io/)。
- [包配置](https://github.com/google-research/harness2/blob/6868817518876de8fd170c6a8354daca273b6191/pyproject.toml)、[发行列表](https://api.github.com/repos/google-research/harness2/releases)、[第三方代码说明](https://github.com/google-research/harness2/blob/6868817518876de8fd170c6a8354daca273b6191/third_party/README.md)。
- [确定性 demo 实现](https://github.com/google-research/harness2/blob/6868817518876de8fd170c6a8354daca273b6191/harness2/demo.py)、[Python daily](https://github.com/trending/python?since=daily)、[本仓库当日日报](../../daily/2026-12-16/ai-hotspots.md)。
