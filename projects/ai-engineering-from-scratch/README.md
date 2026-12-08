<!-- markdownlint-disable MD013 -->

# AI Engineering from Scratch：从小实现到可检查的工程产物

## 定位

`rohitg00/ai-engineering-from-scratch` 覆盖数学、模型、检索、Agent 与交付，提供网页、仓库代码、AI tutor、分阶段项目和专门手册。当前 README 声明 **20 phases / 542 lessons**，语言包括 Python、TypeScript、Rust、Julia、Go；数量是上游口径，本轮未逐课验收。[仓库](https://github.com/rohitg00/ai-engineering-from-scratch)

2026-12-09 综合 / Python daily **+219**；API **82,358 stars / 14,891 forks / 76 open issues**，ID `1185590488`，MIT。最新 Release `v2026.12.1`（12-06），tag `31b15de`；主线 `37de61e`。网页持续部署、课程发行和被讲解的第三方软件版本须分别记录。[发行说明](https://github.com/rohitg00/ai-engineering-from-scratch/releases/tag/v2026.12.1)

## 用法

先选一个目标，从[学习路径](https://aiengineeringfromscratch.com/learning-paths.html)进入；纯网页阅读无需安装。本地实践可在独立目录固定主线，以下命令供阅读，未执行：

```sh
git clone https://github.com/rohitg00/ai-engineering-from-scratch.git
cd ai-engineering-from-scratch
git checkout 37de61e822a7b7054554a94e099cd3bf65d6427b
python -m venv .venv
. .venv/bin/activate
python phases/00-setup-and-tooling/01-dev-environment/code/verify.py --route beginner
python phases/01-math-foundations/01-linear-algebra-intuition/code/vectors.py
```

命令从仓库根目录运行。先做 route preflight，再按课装依赖；根 requirements 多为版本下限，不是覆盖所有语言 / GPU / 模型的冻结环境。[固定 README](https://github.com/rohitg00/ai-engineering-from-scratch/blob/37de61e822a7b7054554a94e099cd3bf65d6427b/README.md) / [依赖](https://github.com/rohitg00/ai-engineering-from-scratch/blob/37de61e822a7b7054554a94e099cd3bf65d6427b/requirements.txt)

Tutor 入口为 `npx skills add rohitg00/ai-engineering-from-scratch`，会写所选宿主 / scope 的 skills 目录，先审阅并固定内容。Codex 用 `start-learning` 或 /skills 选择，Claude Code 用 `/start-learning`；旧社媒的统一斜杠命令不能照搬给所有宿主。学习计划写入 LEARNING.md，专题路径有独立进度文件。[Tutor 源码](https://github.com/rohitg00/ai-engineering-from-scratch/blob/37de61e822a7b7054554a94e099cd3bf65d6427b/skills/learn/SKILL.md)

## 原理

课程采用“问题 → 小实现 → 对照生产工具 → 留存产物”的循环。阅读、推导、运行、修改和测验形成证据；完成一课应能解释输出并做有意义的改动，不能只凭 tutor 宣布完成。

项目有 starter、solution、stage grader；starter 未实现时失败属于预期，例如：

```sh
python scripts/project_test.py retrieval-evaluation-lab --init learning-artifacts/retrieval-evaluation-lab
python scripts/project_test.py retrieval-evaluation-lab --all --path learning-artifacts/retrieval-evaluation-lab --strict
```

检索实验保留逐 query 排名差异；Trace Debugger 区分重叠时间与 exclusive token；Tool Call Firewall 验角色、路径与请求绑定的 approval，批准只在单次 invocation 内消费，不提供持久鉴权或 OS sandbox。[检索](https://github.com/rohitg00/ai-engineering-from-scratch/blob/37de61e822a7b7054554a94e099cd3bf65d6427b/projects/retrieval-evaluation-lab/README.md) / [Trace](https://github.com/rohitg00/ai-engineering-from-scratch/blob/37de61e822a7b7054554a94e099cd3bf65d6427b/projects/agent-trace-debugger/README.md) / [Firewall](https://github.com/rohitg00/ai-engineering-from-scratch/blob/37de61e822a7b7054554a94e099cd3bf65d6427b/projects/tool-call-firewall/README.md)

## 价值

将模型机制和检索、工具、观测、失败恢复放在同一路径，便于用小实现定位框架隐藏的行为。项目证据比看完课数更便于团队复核，手册可用于查版本差异与运行故障。

## 风险边界

- **环境分层**：基础 vectors 示例无额外依赖；Trace 项目需 Node 22.18+ 与 Python，Rust 项目另需工具链，GPU 手册需指定 CUDA / backend / 模型。网站构建的 Node >=20 不代表所有项目要求。
- **SGLang 混合版本**：v2026.12.1 将命令迁到 1.0.0，L4 数据在 12-05 / 06 重跑；Mac、GB10、vLLM 对照和部分事故仍是 0.5.22。双空闲 L4 的 1.0 TP 启动挂在 NCCL，没有吞吐结果。Release 的 542 对 255 tok/s 是特定负载 / 并发下双卡 DP 与单卡的上游测量，不代表所有双卡或 TP 速度。[手册](https://github.com/rohitg00/ai-engineering-from-scratch/blob/37de61e822a7b7054554a94e099cd3bf65d6427b/manuals/sglang-101/README.md) / [采集条件](https://github.com/rohitg00/ai-engineering-from-scratch/blob/37de61e822a7b7054554a94e099cd3bf65d6427b/manuals/sglang-101/capture/README.md)
- **成功退出与计算完成分开**：手册 capture/run.py --check 缺目标 SGLang / MLX 等条件时打印 skipped 并退出 0；旧记录在新环境可报 drift。须读实际记录与跳过原因。
- **教学评价有限**：排名指标只对给定 judgments 成立，不证明生成答案正确；grader 通过不等于生产安全，同模型生成与批改不能替代独立学习评价。
- **导入与隐私分开**：Release 声明 machine trace / benchmark 文件在浏览器解析、不上传；抽查解析器有 4 MiB、记录数和深度限制，但未完成线上网络审计。trace 先脱敏；tutor、模型 API、托管页和训练资源的费用 / 数据出口独立核。

## 补充建议

1. 先选基础课与相关项目，留版本、命令、退出码、输出、跳过项及自己的改动。
2. 课内测试增加未见输入，自述失败原因，区分参考答案通过、迁移任务完成与理解。
3. 图表逐项记软件版本、模型 / quant、并发、输出 token、GPU 时钟 / 占用和重复次数，同条件比较。
4. Tutor 安装前后核 scope / 文件 diff，卸载后查进度与配置；脚本和 Agent 权限用独立环境。

## 参考资料

- [REST 元数据](https://api.github.com/repos/rohitg00/ai-engineering-from-scratch)、[固定 ROADMAP](https://github.com/rohitg00/ai-engineering-from-scratch/blob/37de61e822a7b7054554a94e099cd3bf65d6427b/ROADMAP.md)
- [官网](https://aiengineeringfromscratch.com)、[项目入口](https://aiengineeringfromscratch.com/projects.html)
- [导入限制源码](https://github.com/rohitg00/ai-engineering-from-scratch/blob/37de61e822a7b7054554a94e099cd3bf65d6427b/scripts/machine-import/core.mjs)、[LICENSE](https://github.com/rohitg00/ai-engineering-from-scratch/blob/37de61e822a7b7054554a94e099cd3bf65d6427b/LICENSE)

核查范围：连接器核元数据、主线 / tag 和发行。整仓 recursive tree 获取失败，改核根目录和非截断 manuals / site 子树（7,233 / 1,755 项），并抽查指定文件；未运行课程、grader、网站或 GPU / 模型实验，未逐课审计。
