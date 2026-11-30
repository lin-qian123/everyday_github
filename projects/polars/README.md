<!-- markdownlint-disable MD013 -->

# polars｜面向特征工程与分析的 DataFrame 查询引擎

- 上游：[pola-rs/polars](https://github.com/pola-rs/polars)，repository ID `263727855`。
- 核验：2026-12-01（Asia/Shanghai）；Rust daily **+19**；API 累计 **40,605 stars / 3,281 forks / 2,886 open issues**，issues 含 PR。
- 版本：Python 最新 [py-2.2.0](https://github.com/pola-rs/polars/releases/tag/py-2.2.0)，2026-11-24，tag commit `08b2814ce6386c0efe0fea512912353f42a8b7b6`；[PyPI](https://pypi.org/pypi/polars/json)同为 2.2.0 / Python ≥3.11。main 另为 [`3894d7fadefad72cb327d34f94a7fbcc106a8a28`](https://github.com/pola-rs/polars/commit/3894d7fadefad72cb327d34f94a7fbcc106a8a28)，11-30 UTC。
- 分类：`模型、训练与推理基础设施`，作为 ML 数据处理配套工具；代码 MIT。本轮查固定源码 / 文档和元数据，未安装或跑性能测试。

## 定位

Polars 是 Rust 实现的表格分析查询引擎，提供 Python 等语言入口，DataFrame 表达式与 SQL 共用优化 / 执行体系。它可用于模型前的清洗、连接、聚合和特征生成；本身不负责训练模型，也不保证特征有效或无泄漏。[主线说明](https://raw.githubusercontent.com/pola-rs/polars/3894d7fadefad72cb327d34f94a7fbcc106a8a28/README.md)

将其纳入 AI 工具索引有两项明确关联：官方介绍用它处理 ML 工作流的数据，且提供让 Agent 查询 Polars 文档的 MCP 与独立 skills。通用表格性能、Agent 生成代码质量和模型效果应分别评价。[ML / Ray 说明](https://pola.rs/posts/ray-actors/)、[固定 LLM 指南](https://raw.githubusercontent.com/pola-rs/polars/08b2814ce6386c0efe0fea512912353f42a8b7b6/docs/source/user-guide/misc/polars_llms.md)

## 用法

在 Python ≥3.11 的独立环境中固定版本；以下是未执行的最小示例，不涉及真实业务数据：

```bash
python -m pip install 'polars==2.2.0'
```

```python
import polars as pl

q = (
    pl.LazyFrame({"group": ["a", "a", "b"], "value": [1, 3, 2]})
    .group_by("group")
    .agg(pl.col("value").mean().alias("mean_value"))
    .sort("group")
)
print(q.explain())
print(q.collect(engine="streaming"))
```

真实文件宜从 `scan_parquet` 等 lazy scan 开始，让筛选 / 列裁剪能进入读取计划。先定 schema、缺失值、排序和训练 / 测试边界，再比较结果与内存；把全量文件先读入内存后 `.lazy()` 不能追回之前的读取成本。[优化说明](https://raw.githubusercontent.com/pola-rs/polars/08b2814ce6386c0efe0fea512912353f42a8b7b6/docs/source/user-guide/lazy/optimizations.md)

## 原理

lazy API 先构建计划，优化器做 predicate / projection / slice pushdown、公共子计划消除、表达式化简等，再由执行引擎处理。列式内存与向量化、多线程共同影响效率；单一“快多少倍”必须带数据、操作、硬件、版本和缓存条件。

2.2.0 的重点是 streaming equi-join 的 build side 超过预算时可分区并 spill 到磁盘。它扩展了可处理负载，不代表任意查询都有内存上限保证；不支持 streaming 的算子可能回退内存执行，最终 `.collect()` 仍产生物化结果。[2.2 公告](https://pola.rs/posts/polars-2-2/)、[固定 streaming 文档](https://raw.githubusercontent.com/pola-rs/polars/08b2814ce6386c0efe0fea512912353f42a8b7b6/docs/source/user-guide/concepts/streaming.md)

固定版本的 `collect` 说明中，`auto` 先看 engine affinity，未设置时默认 streaming；旧教程的 `streaming=True` 已移除，使用 `engine="streaming"`。[实现及 docstring](https://raw.githubusercontent.com/pola-rs/polars/08b2814ce6386c0efe0fea512912353f42a8b7b6/py-polars/src/polars/lazyframe/frame.py)

## 价值

- 对 ML 工程，适合把大表的筛选、连接与聚合写成可检查计划，减少不必要的列读取与中间表。
- 对 Agent，官方文档检索入口可减少过时 pandas / Polars API 混用；生成代码仍要用固定版本、小样本与预期结果核验。
- 对容量规划，spill、执行计划和分阶段计时有助于区分内存、I/O、CPU 与数据转换瓶颈，不把训练 GPU 空闲误判成模型问题。

## 风险边界

- **本地 OSS、GPU 与分布式是不同配置。** GPU backend 依赖 NVIDIA / CUDA / cuDF，文档标 Open Beta，不支持时可能回退 CPU；不能把默认 macOS 安装称作 GPU 加速。[固定 GPU 文档](https://raw.githubusercontent.com/pola-rs/polars/08b2814ce6386c0efe0fea512912353f42a8b7b6/docs/source/user-guide/gpu-support.md)
- **Nanook / Ray 不自动随 pip 安装获得。** 官方 Ray 示例另装 `polars-nanook-ray`，配置 Nanook service account 并启动资源；账户、许可、查询画像、网络与成本须另核，不能把主仓库 MIT 扩展为商业服务条款。
- **SQL 有写语义。** 2.2 的 `DELETE` 会改变 SQLContext 注册表，Iceberg catalog 也有写入 / 维护语句；把 LLM 生成的 SQL 接入真实数据前须限定允许语句、凭据和文件访问。`allow_file_reads=False` 不是完整权限系统。
- **反序列化需可信来源。** 固定 `LazyFrame.deserialize` 文档说明含 Python UDF 的计划会使用 pickle，可执行代码；序列化计划也不保证跨版本兼容。
- **文档 MCP 提供知识检索。** 固定指南描述的是远程 Polars / Nanook 文档服务，不等于数据库执行隔离层；查询内容可能发给远端。表达式 / IO 插件也应按代码依赖审查。
- **统计语义须重核。** null / NaN、时区、join 重复键与顺序、dtype、Unicode offset 和数据划分可能改变特征与评价；速度不能替代结果一致性。

## 补充建议

1. 从一个固定 Parquet 切片开始，核行数、schema、空值、重复键、聚合值与输出排序，再测吞吐 / 峰值 RSS / 临时磁盘。
2. 迁移 2.2 前核 Unicode 字符偏移、SQL DELETE、聚合 dtype 和 `from_dicts` 额外字段等破坏性变化；用业务预期检查，而非只看代码能运行。
3. 先按样本 ID / 时间划分数据，再拟合统计量与特征转换；保留独立最终测试集。
4. GPU 与 Ray 各自验证实际 engine、回退、依赖组合与端到端成本。文档中的性能数字只作为上游实验声明。

## 参考资料

- [官方 Rust daily](https://github.com/trending/rust?since=daily)、[仓库 API](https://api.github.com/repos/pola-rs/polars)、[发行](https://github.com/pola-rs/polars/releases/tag/py-2.2.0)。
- [固定包元数据](https://raw.githubusercontent.com/pola-rs/polars/08b2814ce6386c0efe0fea512912353f42a8b7b6/py-polars/pyproject.toml)、[MIT LICENSE](https://raw.githubusercontent.com/pola-rs/polars/08b2814ce6386c0efe0fea512912353f42a8b7b6/LICENSE)。
- [2.2 发布说明](https://pola.rs/posts/polars-2-2/)、[Ray / Nanook 的边界与步骤](https://pola.rs/posts/ray-actors/)、[LLM 指南](https://raw.githubusercontent.com/pola-rs/polars/08b2814ce6386c0efe0fea512912353f42a8b7b6/docs/source/user-guide/misc/polars_llms.md)。
