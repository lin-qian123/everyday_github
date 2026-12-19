<!-- markdownlint-disable MD013 -->

# PhysicsNeMo：面向物理场的 PyTorch 模型与训练组件

## 定位

[NVIDIA/physicsnemo](https://github.com/NVIDIA/physicsnemo) 面向科学机器学习，提供神经算子、图网络、几何感知模型、数据管线与分布式训练组件，覆盖流体、天气、结构等领域。它适合把已有模拟数据接入可复用训练流程，也有物理约束和在线生成数据的例子；不能将所有模型统称为 PINN，或把代理模型输出直接当作新的物理实验。

2026-12-20 静态核查：repository ID **593782352**；最新非预发行为 **v2.3.0**，发布于11-21，tag提交 `84ffe103a9e228335ca59987ed3674c0c2715195`；主线 `c34108443f3bb5f491d4e4d587606cfcb1ad3322` 与tag分叉，比较为 **ahead 102 / behind 6**。PyPI当前也为2.3.0，但未核安装包内容与tag一致性。[发行](https://github.com/NVIDIA/physicsnemo/releases/tag/v2.3.0)、[比较](https://github.com/NVIDIA/physicsnemo/compare/84ffe103a9e228335ca59987ed3674c0c2715195...c34108443f3bb5f491d4e4d587606cfcb1ad3322)、[PyPI元数据](https://pypi.org/pypi/nvidia-physicsnemo/json)。

## 用法

正式版依赖声明为 **Python >=3.11,<3.15**，基础依赖含 `torch>=2.13.0`。按目标GPU、驱动和可选功能选择环境；macOS不要照搬CUDA extras。以下是供用户在独立环境采用的固定版本入口，本轮没有执行安装或训练：

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install 'nvidia-physicsnemo==2.3.0'
```

基础安装不包含所有GPU数据组件。v2.3.0已区分 `cu12` / `cu13`，不能同时启用；CUDA12入口需显式选PyTorch cu129索引，`pip`不会读取uv索引设置。单GPUDarcy示例还使用GPU数据生成器，应先按固定版依赖选好后端，再装示例requirements：

```bash
git clone --branch v2.3.0 --depth 1 https://github.com/NVIDIA/physicsnemo.git
cd physicsnemo/examples/cfd/darcy_fno
python -m pip install -r requirements.txt
python train_fno_darcy.py
```

该命令不是CPU / Mac兼容性验收，也没有锁定全部传递依赖。[固定版安装说明](https://github.com/NVIDIA/physicsnemo/blob/84ffe103a9e228335ca59987ed3674c0c2715195/README.md)、[依赖声明](https://github.com/NVIDIA/physicsnemo/blob/84ffe103a9e228335ca59987ed3674c0c2715195/pyproject.toml)、[示例依赖](https://github.com/NVIDIA/physicsnemo/blob/84ffe103a9e228335ca59987ed3674c0c2715195/examples/cfd/darcy_fno/requirements.txt)。

## 原理

规则网格可用FNO学习输入场到解场的映射；非结构网格可用MeshGraphNet在节点和边上传递信息；点云与几何条件可选GeoTransolver等模型。分布式方面，`ShardTensor`用于把单个大样本按空间域拆到多GPU，与样本间的数据并行用途不同。[主线架构与模型目录](https://github.com/NVIDIA/physicsnemo/blob/c34108443f3bb5f491d4e4d587606cfcb1ad3322/README.md)。

固定版Darcy训练脚本将渗透率输入FNO，预测Darcy解，以归一化场的MSE优化；`Darcy2D`持续生成数据，训练与验证从同一个在线生成器继续取批次，不能据此指称数据泄漏，也不能称已有固定外部分布测试集。默认配置分辨率256、batch64，256个pseudo-epoch、每个名义2048样本；pseudo-epoch是训练计数单位。[训练脚本](https://github.com/NVIDIA/physicsnemo/blob/84ffe103a9e228335ca59987ed3674c0c2715195/examples/cfd/darcy_fno/train_fno_darcy.py)、[配置](https://github.com/NVIDIA/physicsnemo/blob/84ffe103a9e228335ca59987ed3674c0c2715195/examples/cfd/darcy_fno/config.yaml)。

## 价值

- 把模型、网格 / 数据变换、日志和checkpoint接成完整参考流程，减少重复搭建。
- 按数据表示选择模型，便于在相同数据、切分和指标下比较方法。
- 大场数据可研究域并行，工程问题可逐步接入已有高保真求解器产生的数据。

工程价值取决于数据制作、训练、推理及维护的总成本。本轮未测加速比、显存、跨几何泛化、守恒误差或与传统求解器的同精度比较。

## 风险边界

1. **图题与指标须回到代码。** Darcy的`GridValidator`虽有反归一化接口，但训练端未传`norm`，默认是均值0、标准差1；图中“relative error”实际为`prediction-target`，仍在归一化空间，并非逐点除以真值或真实物理单位误差。MSE在绘图变换前计算。[验证器](https://github.com/NVIDIA/physicsnemo/blob/84ffe103a9e228335ca59987ed3674c0c2715195/examples/cfd/darcy_fno/validator.py)。
2. **主线与正式版分开。** 当前主线新增对固定commit的`physicsnemo-ops`直接依赖，不能把主线安装结果等同PyPI2.3.0；experimental命名空间明确允许API变化。[主线依赖](https://github.com/NVIDIA/physicsnemo/blob/c34108443f3bb5f491d4e4d587606cfcb1ad3322/pyproject.toml)。
3. **物理可信度需要独立检验。** 低训练损失不保证守恒、边界条件、长期稳定或分布外可靠；模拟标签误差也会传入模型。
4. **开源范围与外部材料分开。** 仓库采用Apache-2.0；权重、数据和外部依赖各有条款，某些例子按请求下载外部材料。源码能读不代表全部数据可自由再分发。
5. **技能评估不是物理模型基准。** Discover技能的公开评估为4任务、每任务2次；报告中Effectiveness相对无技能基线为Claude Code -9%、Codex -5%，总体PASS不能解释成所有维度提升，也不是CFD精度或全面安全证明。[技能评估](https://github.com/NVIDIA/physicsnemo/blob/c34108443f3bb5f491d4e4d587606cfcb1ad3322/skills/physicsnemo-discover/BENCHMARK.md)。

## 补充建议

先固定版本与GPU环境，跑一个小规模Darcy例子；保留配置、随机性设置、数据生成规则、权重与恢复记录。随后制作固定测试集，加入不同参数 / 分辨率 / 几何，分别报告归一化误差、物理单位误差、守恒和边界残差。若用于PIC或HEDP研究，应自行定义状态量、闭合关系和适用区间，不能直接把流体示例泛化为等离子体机制验证。

计时同时记录数据生成、训练、加载和推理，比较同精度求解器；图像验收前明确每一栏的单位、归一化和差值方向。本页为静态抽读，未运行训练、下载数据 / 权重或启用上游技能。

## 参考资料

- [官方仓库与API](https://api.github.com/repos/NVIDIA/physicsnemo)
- [v2.3.0正式发行](https://github.com/NVIDIA/physicsnemo/releases/tag/v2.3.0)
- [固定版README](https://github.com/NVIDIA/physicsnemo/blob/84ffe103a9e228335ca59987ed3674c0c2715195/README.md)
- [主线README](https://github.com/NVIDIA/physicsnemo/blob/c34108443f3bb5f491d4e4d587606cfcb1ad3322/README.md)
- [PyPI版本与Python要求](https://pypi.org/pypi/nvidia-physicsnemo/json)
