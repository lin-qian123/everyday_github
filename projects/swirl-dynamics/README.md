<!-- markdownlint-disable MD013 -->

# swirl-dynamics｜科学机器学习与 GenFocal 气候降尺度

- 上游：[google-research/swirl-dynamics](https://github.com/google-research/swirl-dynamics)，repository ID `602199477`，与 `google-research/google-research` 为独立仓库。
- 核验：2026-12-01（Asia/Shanghai）；API 累计 **100 stars / 20 forks / 40 open issues**，issues 含 PR；从 11-30 [官方 GenFocal 公告](https://research.google/blog/bringing-climate-risk-into-focus-with-genfocal/)发现，**未采到官方 daily 上榜或日增值**。
- 版本：main 固定 [`2371d8f27fdc468c98adaceecceb5ab1e299320c`](https://github.com/google-research/swirl-dynamics/commit/2371d8f27fdc468c98adaceecceb5ab1e299320c)，11-30 UTC；[GenFocal-Stable](https://github.com/google-research/swirl-dynamics/releases/tag/GenFocal-Stable)发布于 2026-07-08，tag commit `d9db7768b81f61094c46506c4a7e873eefee6e0e`。近期公告不等于代码首次开放或该标签今日发布。
- 分类：`模型、训练与推理基础设施`。核完整非截断 tree 以定位文件，技术核读限于部分说明、配置与包元数据，未安装、下载独立数据 / checkpoint 或训练采样。

## 定位

Swirl-Dynamics 是 JAX / Flax 科学机器学习库，提供动力系统模型、数值求解器、训练模板与研究项目。根说明明确不是受官方支持的 Google 产品；本页聚焦此次被官方介绍的 GenFocal，不把它的结论推广到整个库。[固定根说明](https://raw.githubusercontent.com/google-research/swirl-dynamics/2371d8f27fdc468c98adaceecceb5ab1e299320c/README.md)

GenFocal 面向气候模拟的区域风险评估，把粗分辨率气候场转为细时间 / 空间尺度的随机天气轨迹。它生成条件样本及统计分布，不是对某个历史日期真实风暴的逐日预报。[固定项目说明](https://raw.githubusercontent.com/google-research/swirl-dynamics/2371d8f27fdc468c98adaceecceb5ab1e299320c/swirl_dynamics/projects/genfocal/README.md)

## 用法

根包要求 Python ≥3.11；GenFocal 文档推荐 Python 3.12 和 Linux / 高显存 GPU 或 TPU。安装主库默认 CPU JAX，加速器依赖需按机器另选。以下是固定 main 快照的安装示意，本轮未执行：

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install 'git+https://github.com/google-research/swirl-dynamics.git@2371d8f27fdc468c98adaceecceb5ab1e299320c'
```

论文标签是另一快照；复现论文应先核对应 tag / checkpoint 配置，不能混用 main 配方并称“严格原版”。[包元数据](https://raw.githubusercontent.com/google-research/swirl-dynamics/2371d8f27fdc468c98adaceecceb5ab1e299320c/pyproject.toml)包含未锁定的 jax、TensorFlow、grain-nightly 等，以及 flax ≥0.12.8 的兼容注释；固定源码仍需锁定依赖。

实际工作分两步：先按 [debiasing 说明](https://raw.githubusercontent.com/google-research/swirl-dynamics/2371d8f27fdc468c98adaceecceb5ab1e299320c/swirl_dynamics/projects/genfocal/debiasing/README.md)准备重网格 LENS2 / ERA5、气候态与配置；再按 [super-resolution 说明](https://raw.githubusercontent.com/google-research/swirl-dynamics/2371d8f27fdc468c98adaceecceb5ab1e299320c/swirl_dynamics/projects/genfocal/super_resolution/README.md)准备残差、归一化统计量和 SR checkpoint。示例 YAML 的 `/super_resolution/...` 是待改路径，不是下载后自动有效的目录。

## 原理

1. **非配对分布校正。** 自由运行气候模拟与真实历史天气没有逐日配对关系；Rectified Flow 在粗网格上对齐分布，而非把相同日期当作同一场风暴。
2. **条件扩散超分辨率。** 用粗场条件生成区域高分辨率残差，再用气候态还原；示例配置从 1.5° 日均值到 0.25°、每 2 小时输出。
3. **多日窗口衔接。** 相邻窗口重叠并同步，形成连续轨迹；[CONUS 示例](https://raw.githubusercontent.com/google-research/swirl-dynamics/2371d8f27fdc468c98adaceecceb5ab1e299320c/swirl_dynamics/projects/genfocal/super_resolution/configs/conus_sample.yaml)设 7 日窗口、1 日 overlap、256 diffusion steps 和随机种子。参数不是吞吐或精度保证。

官方公告将其用于风暴、湿热和空间相关等风险分析。本文只核上游解释和配置，没有完整精读论文、重新计算指标或独立证明生成场的物理一致性。

## 价值

- 给出分布偏差校正与时空生成拆分的科研实现，可用于学习如何处理无法按日匹配的科学数据。
- 提供独立训练 / 采样配置、统计评价入口及预生成集合，便于先做小范围后处理，再决定是否承担训练成本。
- 可借鉴其对空间 / 时间谱、极端事件与联合分布的检查思路；视觉上像风暴只是验收的一部分。

## 风险边界

- **数据与计算开销大。** debiasing 文档给出约 80 GB 的示例数据与多 GPU 多日训练声明；SR 文档针对其训练配置报告 H100 80 GB，针对较小采样示例报告 A100 / V100 16 GB。它们是不同阶段的上游经验，不是本轮测得的最低资源，也不代表全评价只需这些资源。
- **配置不一定等于论文配置。** debiasing 明确示例模型比论文模型小，原始配置在 checkpoint；SR 则称所附训练配置对应论文。须逐阶段核对，不能用一个结论覆盖两步。
- **时间划分说明需消歧。** debiasing 脚本概述写默认 validation 为 2000–2009，workflow 文字却称 2010s validation；根项目图注把 2010–2019 标作 out-of-sample test。本轮未追完全部调用与论文协议，不能据此断言存在泄漏，也不能直接当独立测试已落实。
- **样本层级与泛化。** 文档集合为 100 个 LENS members × 每个 8 个 SR samples；800 条输出不等于 800 个独立气候模式。新地区、情景、极端尾部与物理守恒仍需验证。
- **许可分层。** 根 API SPDX 为 `NOASSERTION`；实际 [LICENSE](https://raw.githubusercontent.com/google-research/swirl-dynamics/2371d8f27fdc468c98adaceecceb5ab1e299320c/LICENSE)按路径列 Apache-2.0 与 CC BY 4.0，[数据说明](https://raw.githubusercontent.com/google-research/swirl-dynamics/2371d8f27fdc468c98adaceecceb5ab1e299320c/swirl_dynamics/projects/genfocal/data/README.md)区分数据与 Colab，并注明修改后的 Copernicus 来源。API 未识别不等于没有许可；外部权重、数据和重分发须另核具体工件。

## 补充建议

1. 固定 tag / SHA、完整环境、checkpoint 与数据版本，先核一个变量、一个区域和几天的坐标、单位、时间步及归一化逆变换。
2. 原始数据卡文字、路径缩写与实际坐标要核对，例如 NAO 说明中的季节文字与 `aso` 路径；按真实元数据决定分析时段。
3. 单独保留最终时间 / member holdout，重算极端概率、空间相关与时空谱；把成员间变异和同成员条件采样变异分开报告。
4. 本地读取与对象存储按不同 chunk 方案估算 I/O、临时磁盘与费用。先用小切片检查，不因公告成功开放便自动启动全量下载或训练。

## 参考资料

- [11-30 官方公告](https://research.google/blog/bringing-climate-risk-into-focus-with-genfocal/)、[对应 X 原帖](https://x.com/GoogleResearch/status/2127486508605358209)。
- [仓库 API](https://api.github.com/repos/google-research/swirl-dynamics)、[GenFocal-Stable 发行](https://github.com/google-research/swirl-dynamics/releases/tag/GenFocal-Stable)。
- [固定项目 README](https://raw.githubusercontent.com/google-research/swirl-dynamics/2371d8f27fdc468c98adaceecceb5ab1e299320c/swirl_dynamics/projects/genfocal/README.md)、[数据说明](https://raw.githubusercontent.com/google-research/swirl-dynamics/2371d8f27fdc468c98adaceecceb5ab1e299320c/swirl_dynamics/projects/genfocal/data/README.md)、[包元数据](https://raw.githubusercontent.com/google-research/swirl-dynamics/2371d8f27fdc468c98adaceecceb5ab1e299320c/pyproject.toml)。
