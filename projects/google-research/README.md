<!-- markdownlint-disable MD013 -->

# google-research｜按论文与子目录使用的研究代码集合

- 上游：[google-research/google-research](https://github.com/google-research/google-research)，repository ID `151619717`。
- 核验：2026-12-01（Asia/Shanghai）；Jupyter Notebook daily **+16**；API 累计 **39,607 stars / 8,545 forks / 2,026 open issues**，issues 含 PR。
- 版本：master 固定 [`d726dacd9a94e2aef5554e51f5e5de0ae5d97149`](https://github.com/google-research/google-research/commit/d726dacd9a94e2aef5554e51f5e5de0ae5d97149)，2026-11-30 UTC；[Releases API](https://api.github.com/repos/google-research/google-research/releases?per_page=3) 返回空数组。
- 分类：`AI 学习与教育资源`。本轮核根目录、README 及 Uboreshaji_Modeli 的部分固定文件，未遍历所有子项目、安装或训练。

## 定位

这是 Google Research 发布研究代码的集合，覆盖多个彼此独立的课题；根 README 明确声明并非受官方支持的 Google 产品。应把它当作“论文 → 对应目录 → 配置与数据”的入口，而不是统一模型、统一 SDK 或同一环境即可运行的产品。[根说明](https://raw.githubusercontent.com/google-research/google-research/d726dacd9a94e2aef5554e51f5e5de0ae5d97149/README.md)

本轮用近期发生变更的 `Uboreshaji_Modeli` 作局部实例：它是基于 PyTorch 的视觉、文本、语音与视觉语言模型微调框架，README 列出 OWL-v2 检测、文本 SFT、ASR 等工作流。所列模型与效果属于上游说明，不代表所有组合均经本轮验证。[子项目说明](https://raw.githubusercontent.com/google-research/google-research/d726dacd9a94e2aef5554e51f5e5de0ae5d97149/Uboreshaji_Modeli/README.md)

## 用法

先从论文找到确切目录、提交和实验配置。根 README 推荐只取感兴趣的目录；需要本地 Git 时，可用以下固定版本的稀疏检出方案，避免先下载整个历史。以下命令仅作操作示例，本轮未执行：

```bash
git clone --filter=blob:none --sparse https://github.com/google-research/google-research.git
cd google-research
git checkout d726dacd9a94e2aef5554e51f5e5de0ae5d97149
git sparse-checkout set Uboreshaji_Modeli
```

进入实验前阅读该目录的 `README.md`、`USER_GUIDE.md`、配置及依赖。Uboreshaji 要求 Python 3.11+，依赖多为下限约束，例如 torch ≥2.6、transformers ≥5；这份 requirements 不能单独充当可复现环境锁。[依赖](https://raw.githubusercontent.com/google-research/google-research/d726dacd9a94e2aef5554e51f5e5de0ae5d97149/Uboreshaji_Modeli/requirements.txt)

其 WAXAL / Gemma ASR 示例还要求 ffmpeg、相应模型访问许可和 token，README 针对 rank-1024 LoRA 列 H100 80 GB；不能泛化为所有任务的最低硬件。先核数据按 speaker 划分，再准备数据与模型。上游 `run.sh` 会创建环境、安装依赖并运行 pytest，而且硬编码 `python3`；本地若采用 `python`，应在独立环境中逐步执行相应步骤，不直接把此脚本当作无副作用检查。[脚本](https://raw.githubusercontent.com/google-research/google-research/d726dacd9a94e2aef5554e51f5e5de0ae5d97149/Uboreshaji_Modeli/run.sh)

## 原理

集合本身没有统一算法。Uboreshaji 的设计把数据预处理、模型 engine、训练策略与预测解码拆开，由配置组合；检测路径使用匹配与集合损失，文本 / 语音路径有不同 trainer，不能由一个检测实验推断全部模态的能力。

最新提交增加了检测训练路径的 checkpoint 提交 / 恢复保护：[trainer](https://raw.githubusercontent.com/google-research/google-research/d726dacd9a94e2aef5554e51f5e5de0ae5d97149/Uboreshaji_Modeli/common/trainer.py)先写相邻临时目录，等待分布式 rank 写入，再交给 [checkpoint_utils](https://raw.githubusercontent.com/google-research/google-research/d726dacd9a94e2aef5554e51f5e5de0ae5d97149/Uboreshaji_Modeli/common/checkpoint_utils.py)检查并 rename；恢复按步数倒序找候选，连续三个不完整候选会报错。

这里的“完整”只检查目录、`config.json`、`trainer_state.json` 与若干全模型权重文件或索引文件是否存在；**没有校验文件内容、分片齐全、哈希或 optimizer / RNG 可恢复性**。函数说明明确不支持仅 PEFT / LoRA adapter 的 checkpoint，不能把这一补丁当作所有 SFT / ASR 路径的恢复保证。

## 价值

- 适合从论文实现学习数据管线、损失、训练策略和实验组织；价值来自确切子项目与论文对应关系。
- Uboreshaji 的临时目录提交、rank 同步与恢复筛选可作为长时间训练可靠性的代码阅读案例。
- 对科研复现，可建立“论文版本、源码 SHA、环境锁、数据划分、配置、结果”的逐项账本；根仓库的关注量不能替代这些证据。

## 风险边界

- **维护与环境分散。** 集合有新提交不代表旧目录已适配当前 Python / CUDA / 框架；没有统一 Release 不意味着子项目没有独立论文版本或工件。
- **恢复语义有限。** 同文件系统 rename 方案仍需在实际存储后端验证；源码注明若在旧目录移到 `.old` 后中断，可能需要人工恢复。文件存在不等于内容可加载。
- **代码、数据、外部模型分开授权。** 根 README 声明仓库源文件 Apache-2.0、仓库数据 CC BY 4.0；外链 WAXAL、Gemma 等的访问和使用须另核，不能继承根仓库许可。
- **执行会产生实际成本。** 训练、模型下载、token、远端数据和输出目录均需单独准备。本轮未读用户凭据、下载独立权重 / 数据或调用计算。

## 补充建议

1. 先选一个目录、一种任务和一个小数据切片，冻结全部依赖与加速器版本，再扩大运行。
2. 若使用 checkpoint 补丁，加入真实保存 / 加载、损坏分片、抢占、adapter-only、optimizer / RNG 与分布式恢复验证；已有测试文件的存在不等于本轮执行通过。
3. 对 WAXAL 核说话人互斥、语言与划分版本；分开训练、校准 / 选择与最终评估，记录 WER 等指标的分母和预处理。
4. [贡献规则](https://raw.githubusercontent.com/google-research/google-research/d726dacd9a94e2aef5554e51f5e5de0ae5d97149/CONTRIBUTING.md)要求 CLA 与代码审查；阅读开源代码和提交贡献是不同流程。

## 参考资料

- [官方 daily：Jupyter Notebook](https://github.com/trending/jupyter-notebook?since=daily)、[仓库 API](https://api.github.com/repos/google-research/google-research)。
- [固定根说明](https://raw.githubusercontent.com/google-research/google-research/d726dacd9a94e2aef5554e51f5e5de0ae5d97149/README.md)、[根许可证](https://raw.githubusercontent.com/google-research/google-research/d726dacd9a94e2aef5554e51f5e5de0ae5d97149/LICENSE)。
- [固定 Uboreshaji 说明](https://raw.githubusercontent.com/google-research/google-research/d726dacd9a94e2aef5554e51f5e5de0ae5d97149/Uboreshaji_Modeli/README.md)、[checkpoint 实现](https://raw.githubusercontent.com/google-research/google-research/d726dacd9a94e2aef5554e51f5e5de0ae5d97149/Uboreshaji_Modeli/common/checkpoint_utils.py)。
- [独立 swirl-dynamics / GenFocal 解读](../swirl-dynamics/README.md)：属于同一组织的另一个 repository ID，不把它的公告当作本集合新发布。
