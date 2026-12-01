<!-- markdownlint-disable MD013 -->

# MiniMind｜可阅读的小型语言模型训练链路

- 上游：[jingyaogong/minimind](https://github.com/jingyaogong/minimind)，repository ID `834369920`；原位更新既有指南。
- 核验：2026-12-02（Asia/Shanghai）；综合 daily **+696**；API 累计 **74,260 stars / 9,852 forks / 80 open issues**，issues 含 PR。分类：`模型、训练与推理基础设施`。
- 代码：master [`96de8920ad12d888fb5c1c8ab4a42065f4c2ed98`](https://github.com/jingyaogong/minimind/commit/96de8920ad12d888fb5c1c8ab4a42065f4c2ed98)，2026-11-26 UTC。GitHub 最新 Release 是 2025-10-21 的 **MiniMind Docs / v2**，tag commit `f44ee7a1b0eef3d77bd56e50aa3ce9d6fbb6f8d2`；它不是当前 MiniMind-3 代码或模型权重的发行凭据。

## 定位

MiniMind 用原生 PyTorch 展示 tokenizer、模型、预训练、全参 / LoRA SFT、偏好优化与强化学习等环节。根说明列出 MiniMind-3 Dense 约 **64M**、MoE **198M 总参数 / 64M 激活参数**；旧 MiniMind2 的 26M / 104M 属于不同版本。适合教学和小规模消融，生成能力需要独立任务评价。[固定根说明](https://github.com/jingyaogong/minimind/blob/96de8920ad12d888fb5c1c8ab4a42065f4c2ed98/README.md)

“两小时、三块钱”在上游现有注释中限定为**单张 NVIDIA 3090 上 SFT 的一轮**及对应租卡成本，不能当从零预训练、SFT、全部 RL、评测与部署的总预算。本轮没有复测时间或价格。

## 用法

固定代码后，先按目标设备 / 驱动安装匹配的 PyTorch，再处理项目依赖；requirements 中 torch、torchvision、peft 等仍是注释，包版本列表不是完整可复现锁。[依赖文件](https://github.com/jingyaogong/minimind/blob/96de8920ad12d888fb5c1c8ab4a42065f4c2ed98/requirements.txt)

```bash
git clone https://github.com/jingyaogong/minimind.git
cd minimind
git checkout 96de8920ad12d888fb5c1c8ab4a42065f4c2ed98
python -m venv .venv
source .venv/bin/activate
# 先在此环境安装匹配硬件的 PyTorch
python -m pip install -r requirements.txt
```

上游参考环境含 Python 3.10.16 / CUDA 12.2 / RTX 3090；不外推为任意 CPU / MPS 已验证。若已另行核准并准备 `dataset/pretrain_t2t_mini.jsonl` 和 `dataset/sft_t2t_mini.jsonl`，从仓库根目录依次运行：

```bash
(cd trainer && python train_pretrain.py)
(cd trainer && python train_full_sft.py)
python eval_llm.py --load_from ./model --weight full_sft --max_new_tokens 256
```

这是训练路径，输出为 `out/pretrain_768.pth`、`out/full_sft_768.pth`，默认参数还须按资源调整。若使用已准备好的 Transformers 格式目录，则运行 `python eval_llm.py --load_from ./minimind-3 --max_new_tokens 256`。两种目录和权重格式不能混用；本轮未下载数据 / 模型或运行命令。[预训练](https://github.com/jingyaogong/minimind/blob/96de8920ad12d888fb5c1c8ab4a42065f4c2ed98/trainer/train_pretrain.py)、[SFT](https://github.com/jingyaogong/minimind/blob/96de8920ad12d888fb5c1c8ab4a42065f4c2ed98/trainer/train_full_sft.py)、[推理入口](https://github.com/jingyaogong/minimind/blob/96de8920ad12d888fb5c1c8ab4a42065f4c2ed98/eval_llm.py)

## 原理

主线是自回归 Transformer，默认 8 层、hidden size 768，使用 RMSNorm、RoPE 与分组查询注意力，可切换 MoE。先学习 token 分布，再从指令 / 对话及偏好或奖励信号调整行为；支持某算法不证明各阶段均已收敛或具备可靠工具执行能力。[模型实现](https://github.com/jingyaogong/minimind/blob/96de8920ad12d888fb5c1c8ab4a42065f4c2ed98/model/model_minimind.py)

默认提交合入 [warmup 修复 PR #960](https://github.com/jingyaogong/minimind/pull/960)：循环传入从 1 开始的 step，warmup 改为 `lr * current_step / warmup`，避免再次加 1。变动针对启用 warmup 的路径；默认 `warmup_ratio=0` 没有由此获得新的质量证明。PR 内测试是贡献者报告，本轮仅核代码与合并状态。

## 价值

- 训练 loop、数据接口、模型与推理入口规模较小，适合从单个 batch 理解 LLM。
- 小参数配置便于结构、数据和损失消融；资源仍取决于 token 数、序列长度及训练阶段。
- 原生权重与 Transformers 路径便于学习格式转换；接口兼容不代表服务和结果可靠性相同。

## 风险边界

- **恢复不等于逐位一致。** 工具函数分别原子替换权重与 `_resume.pth`；后者保存模型、optimizer、epoch / step、world size 及传入 scaler 等。此路径未见全部 RNG 状态或累积中的梯度；跨 GPU 数量恢复只是换算 step。应验证连续训练 / 中断恢复结果，不能把“完整检查点”当所有状态无损。[恢复实现](https://github.com/jingyaogong/minimind/blob/96de8920ad12d888fb5c1c8ab4a42065f4c2ed98/trainer/trainer_utils.py)
- **日志与计时须看代码。** 预训练 / SFT 的 `--use_wandb` 实际导入 `swanlab as wandb`，默认未启用。推理的 `[Speed]` 用整个 generate 调用耗时计算，含 prompt 处理与流式打印，不能当纯 decode benchmark；默认 8192 最大生成长度也不证明长上下文能力。
- **加载与服务有宿主权限。** 非原生目录路径启用 `trust_remote_code=True`；API 示例监听 `0.0.0.0:8998`，本次核读未见 API-key 验证。受控使用并补认证、请求 / 并发限制与网络边界；工具调用格式本身不是 sandbox。[服务脚本](https://github.com/jingyaogong/minimind/blob/96de8920ad12d888fb5c1c8ab4a42065f4c2ed98/scripts/serve_openai_api.py)
- **代码和训练来源许可分开。** 代码为 Apache-2.0；README 数据来源同时提及 Apache-2.0、CC-BY-NC-2.0 等，不能推导所有训练数据、合成数据和权重统一允许商业使用。本轮未逐一核数据卡 / 权重许可。[代码许可](https://github.com/jingyaogong/minimind/blob/96de8920ad12d888fb5c1c8ab4a42065f4c2ed98/LICENSE)

## 补充建议

固定代码、数据 / 权重哈希、tokenizer、配置与完整环境。先完成小规模预训练 → SFT → 独立固定题集，再扩展 RL；记录数据去重、训练 / 评价隔离、多种子差异、完整耗时与失败率。恢复、MPS / 多卡、远程代码和服务授权分别验收。本轮枚举完整非截断 tree，抽样阅读上述固定文件，未安装、训练、推理、启动服务或做隔离 / 性能实验。

## 参考资料

- [官方综合 daily](https://github.com/trending?since=daily)、[仓库 API](https://api.github.com/repos/jingyaogong/minimind)：本轮热度与身份。
- [MiniMind Docs / v2](https://github.com/jingyaogong/minimind/releases/tag/v2)、[v2 tag ref](https://api.github.com/repos/jingyaogong/minimind/git/ref/tags/v2)：与当前代码分开。
- 技术原文与修复 PR 见各节；不沿用旧指南的第三方 Trending 镜像值。
