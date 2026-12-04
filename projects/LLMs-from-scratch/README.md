<!-- markdownlint-disable MD013 -->

# LLMs-from-scratch：从分词、注意力到预训练与微调

## 定位

[rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) 是 Sebastian Raschka《Build a Large Language Model (From Scratch)》的官方代码仓库，以 PyTorch 逐步实现 GPT 类模型。主线涵盖文本、注意力、模型、预训练、分类微调和指令微调；附录与 bonus 再扩展 LoRA、DPO、KV cache、MoE 和其他模型结构。

2026-12-05（Asia/Shanghai）Notebook daily **+55**；API 累计 **109,561 stars / 16,930 forks / 15 open issues**，后者含 PR。repository ID `669879380`；固定 main `af6f1ca1b7f3b9b4f3f819ea976cf514b751c04f`（12-04 UTC），最新提交为文档 / 链接修正。无 GitHub Releases；源码和本轮 PyPI 包版本均为 **1.0.20**，包要求 Python **≥3.10、<3.15**。包版本不表示每个 bonus 都有同等环境或测试覆盖。

本轮核完整非截断目录及指定代码 / 依赖 / 许可，未执行 notebook、训练、下载模型或测量性能。

## 用法

先按[setup](https://github.com/rasbt/LLMs-from-scratch/blob/af6f1ca1b7f3b9b4f3f819ea976cf514b751c04f/setup/README.md)建立独立环境。以下固定本轮源码，命令供复现，尚未执行：

```sh
git clone https://github.com/rasbt/LLMs-from-scratch.git
cd LLMs-from-scratch
git checkout af6f1ca1b7f3b9b4f3f819ea976cf514b751c04f
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyterlab
```

按 ch02 → ch03 → ch04 → ch05 → ch06 → ch07 学习；保留 notebook 所需同目录 Python 模块和数据文件。初学者先做张量形状、因果 mask、下一 token loss 与小样本生成，再决定是否运行 124M 训练或加载外部权重。

`requirements.txt` 多为下限范围，不是完整锁定；它的 torch 普通平台下限 2.2.2，与 `pyproject.toml` 在 Apple Silicon / Linux / Windows 要求 ≥2.6 不同，Intel Mac 则限制 <2.6。后者还按 Python <3.13 声明 TensorFlow 条件；不要把两种安装方式当作完全等价。选定一条路径后保存解析结果、Python / OS / wheel 来源及章节额外依赖。

## 原理

- **文本变为预测样本。** 分词产生 token ID，滑动窗口构建输入及右移一位目标，embedding 与位置编码变成模型输入。
- **从注意力到 GPT。** 逐步实现因果 self-attention、多头机制、归一化、残差和前馈块，用交叉熵优化下一 token 预测。
- **预训练。** 抽查 `gpt_train.py` 用 AdamW，在短文本前 90% / 后 10% 分别建训练 / 验证 loader，再训练和生成样例；数据先切分，再分别构造窗口。默认上下文 256、batch 2、10 epochs 是教学配置。
- **下游适配。** 分类与指令微调使用不同数据 / 目标；加载现成权重与从随机初始化预训练是不同阶段，不能用一个演示的成本代表完整基础模型训练。
- **模型评分。** ch07 的 `ollama_evaluate.py` 默认请求本地 `llama3`，让其按参考答案给 0–100 分。这是模型裁判示例，不是独立人工标注或跨任务通用基准。

## 价值

适合从实现层理解 shape、mask、梯度、采样与训练闭环，并把现代架构差异放回相同实验骨架中比较。主章节、精简脚本、习题与 bonus 互相对应，便于从可读代码进入研究原型；这类价值与模型最终能力、生产吞吐和安全性分开评价。

## 风险边界

1. **“普通笔记本可跑”有范围。** 这是作者对主章节的说明；抽查预训练脚本仅自动选择 CUDA 或 CPU，没有自动选 MPS。bonus 大模型、权重转换及更大数据可能需要额外内存 / 显存，本轮未计时或测资源。
2. **loss 和独立能力分开。** 该脚本定期评价 `eval_iter=1`，即仅看指定 loader 的一批，再对 batch loss 等权平均；不可直接称完整验证集的 token 加权 loss。单篇文本切分也不代表跨文档、跨任务泛化；增加独立测试与多 seed。
3. **模型裁判分母须报告。** `ollama_evaluate.py` 对空响应记 0，对不能转整数的裁判输出跳过，最后按成功入表的分数求平均；未验证分数在 0–100 内。应报告总数、空响应、解析失败和有效样本数，保留失败项并人工抽查。
4. **权重保存不等于精确续训。** 抽查脚本最终保存 `state_dict`，未同时保存 optimizer / scheduler / RNG / 数据位置；`weights_only=True` 重载权重不构成完整 checkpoint 恢复证据。
5. **数据、模型与许可分别核。** 缺本地文本时脚本会从浮动 main URL 下载；分词器、外部 GPT 权重和 Ollama 也可能产生额外下载。固定 SHA 不自动固定这些制品。`LICENSE.txt` 是 Apache-2.0 文本并修改 Source 定义，明确排除相关书籍和图片；API 因此为 NOASSERTION。不要把代码可用解释成书 / 图 / 权重全部可再分发。

## 补充建议

以固定短文本建立 shape / mask / loss 自检，再核完整验证集、独立测试、失败分母和多 seed；保存数据 hash、tokenizer、训练配置、设备及完整恢复状态。性能比较固定 batch、上下文、精度与计时范围。扩到 bonus 时逐项核模型 / 数据许可与依赖；作者的 reasoning-from-scratch 是另一仓库，不把其视频、方法和效果并入本项目验收。

## 参考资料

- [API 身份](https://api.github.com/repos/rasbt/LLMs-from-scratch)、[固定 README](https://github.com/rasbt/LLMs-from-scratch/blob/af6f1ca1b7f3b9b4f3f819ea976cf514b751c04f/README.md)、[PyPI 元数据](https://pypi.org/pypi/llms-from-scratch/json)。
- [requirements.txt](https://github.com/rasbt/LLMs-from-scratch/blob/af6f1ca1b7f3b9b4f3f819ea976cf514b751c04f/requirements.txt)、[pyproject.toml](https://github.com/rasbt/LLMs-from-scratch/blob/af6f1ca1b7f3b9b4f3f819ea976cf514b751c04f/pyproject.toml)、[许可原文](https://github.com/rasbt/LLMs-from-scratch/blob/af6f1ca1b7f3b9b4f3f819ea976cf514b751c04f/LICENSE.txt)。
- [预训练精简脚本](https://github.com/rasbt/LLMs-from-scratch/blob/af6f1ca1b7f3b9b4f3f819ea976cf514b751c04f/ch05/01_main-chapter-code/gpt_train.py)、[模型裁判脚本](https://github.com/rasbt/LLMs-from-scratch/blob/af6f1ca1b7f3b9b4f3f819ea976cf514b751c04f/ch07/01_main-chapter-code/ollama_evaluate.py)。
