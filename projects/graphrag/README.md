<!-- markdownlint-disable MD013 -->

# GraphRAG：用图结构组织跨文档问答证据

- 更新：2026-12-08；分类：RAG、检索与知识处理。
- 上游：[microsoft/graphrag](https://github.com/microsoft/graphrag)，GitHub ID `778431525`；累计 36,954 stars / 3,919 forks / 73 open issues（含 PR），为本轮 API 快照。
- 版本：最新正式版 / PyPI `3.3.0`（2026-10-08），tag commit `5faaaf4f5685fa2056fa8c3bf9342cb089f2942f`；主线 `ad2c4f33cbb2c4b981bab7c0be23613c339b7d13`（11-30）另有 LiteLLM Copilot 支持，不能视为正式版已经包含。
- 核查：官方文档、PyPI、正式版 CLI / 包元数据 / FAQ 和主线 1,154 项非截断 tree；指定文件静态阅读，未安装、建索引、调用模型或评测答案。

## 定位

GraphRAG 是将文本加工成实体、关系、社区报告及向量索引，再组织检索上下文的研究软件。它适合探索“整批报告有哪些主题”“不同文档中的实体如何关联”等问题，也保留基础向量检索作为比较路径。

**当前上游明确以维护为主**：主要进行适当的缺陷和依赖更新，不接受一般新功能 PR；它也不是 Microsoft 正式支持的商业产品。选型需要把这个维护承诺纳入考虑。[固定 README](https://github.com/microsoft/graphrag/blob/ad2c4f33cbb2c4b981bab7c0be23613c339b7d13/README.md)

## 用法

采用 **Python >=3.11,<3.14**：正式版 package 和 PyPI 一致；快速入门页仍写 3.10–3.12，不能直接沿用其旧范围。[正式版包要求](https://github.com/microsoft/graphrag/blob/5faaaf4f5685fa2056fa8c3bf9342cb089f2942f/packages/graphrag/pyproject.toml)、[PyPI](https://pypi.org/project/graphrag/3.3.0/)

以下仅供在独立目录中复现，本轮未执行。先准备少量获准使用的纯文本，确认模型、embedding、预算与数据出口。

```bash
python --version
python -m venv .venv
source .venv/bin/activate
python -m pip install 'graphrag==3.3.0'
mkdir graphrag-demo
cd graphrag-demo
graphrag init
```

根据初始化提示核对 chat / embedding 模型和生成的 `settings.yaml`、`.env`，再把测试文本放入 `input/`。配置完成后才运行下列会消耗模型资源的步骤；密钥不应提交到仓库。

```bash
graphrag index
graphrag query '这些材料共同讨论了哪些主题？' --method global
graphrag query '指定实体之间有哪些有来源的关系？' --method local
graphrag query '指定事实在哪段原文中？' --method basic
```

3.3.0 的查询正文是**位置参数**；旧教程中的 `--query` 不应直接复制。升级前备份配置、prompts 和索引，在副本中做配置迁移；`init --force` 会覆盖已有设置。[正式版 CLI](https://github.com/microsoft/graphrag/blob/5faaaf4f5685fa2056fa8c3bf9342cb089f2942f/packages/graphrag/graphrag/cli/main.py)、[快速入门](https://microsoft.github.io/graphrag/get_started/)

## 原理

标准索引流程从分块文本中抽取实体 / 关系，聚类形成社区并生成多层报告，同时创建向量表示。默认中间产物为 Parquet 表，embedding 写入配置的向量存储；抽取与汇总本身也会引入模型错误。[索引说明](https://github.com/microsoft/graphrag/blob/5faaaf4f5685fa2056fa8c3bf9342cb089f2942f/docs/index/overview.md)

| 查询路径 | 主要上下文 | 适用问题与代价 |
| --- | --- | --- |
| Local | 实体 / 关系与原文块 | 具体对象及关联；仍需核实体消歧与证据。 |
| Global | 社区报告的 map / reduce 汇总 | 全库主题；可能需要较多调用。 |
| DRIFT | 社区线索与后续局部探索 | 将概览展开为细问题；额外搜索有成本。 |
| Basic | 向量匹配原文块 | 具体事实基线；便于检验图结构是否值得。 |

[查询机制](https://github.com/microsoft/graphrag/blob/ad2c4f33cbb2c4b981bab7c0be23613c339b7d13/docs/query/overview.md)描述不同路径，不能把“用了图”解释成所有题型都更准确。

## 价值

- 将分散在不同文档中的关联显式整理出来，便于分析者从主题概览下钻到实体和原文。
- 索引、查询和 prompts 可分开检查，适合研究证据组织与检索方法。
- Basic / Local / Global 等路径允许在同一语料上比较质量和成本，帮助判断是否需要重型图索引。

11-17 的 Microsoft Research 文章还讨论了 **GraphRAG Zero**、Foundry IQ 和 Repo Mind Light；这些研究 / 产品路径不能直接等同于 `pip install graphrag==3.3.0` 的能力。[官方进展说明](https://www.microsoft.com/en-us/research/story/the-evolution-of-graphrag-advancing-systems-and-evaluation-together/)

## 风险边界

1. **本地索引不等于离线处理。** 配置的 LLM / embedding 服务可能收到原文与查询；还要治理缓存、日志、Parquet 和向量存储中的副本。部署方应自己落实访问控制、语料分区与删除传播。
2. **成本包括建库和问答。** 抽取、社区报告、重建和查询分别计量；样本上的资源需求不能直接外推到整库。上游明确提醒从小语料开始。[FAQ](https://github.com/microsoft/graphrag/blob/5faaaf4f5685fa2056fa8c3bf9342cb089f2942f/RAI_TRANSPARENCY.md)
3. **图不是事实保证。** 错误抽取、实体合并和多层总结可能放大偏差；引用存在仍须核对是否真正支持结论。文档或用户输入的提示注入也不能因上游做过评估而视为已消除。
4. **维护、版本与迁移独立判断。** 主线更新不改变既有正式制品；新配置、存储 schema 或模型变化均需要回归，强制初始化不能直接作用于唯一工作副本。
5. **代码与语料许可不同。** 根代码 MIT，商标、原文、模型和外部服务另核；建立索引不会自动获得重新分发文档或派生数据的权利。[LICENSE](https://github.com/microsoft/graphrag/blob/5faaaf4f5685fa2056fa8c3bf9342cb089f2942f/LICENSE)

## 补充建议

- 先为少量领域文本建立可追溯金标，覆盖局部事实、跨文档关系、全局主题、冲突信息与无答案问题。
- 固定语料 / prompts / 模型 / 版本，比较 Basic、Local、Global 的证据支持率、遗漏、延迟和总调用费用。
- 将检索质量、答案组织和裁判偏好分开评估；对图边、社区报告及最终引用抽样回查原文。
- 在副本中验证升级、索引重建、删除文档和恢复路径；如果依赖长期新功能，应先核维护计划和替代方案。

## 参考资料

- [仓库](https://github.com/microsoft/graphrag)、[API 元数据](https://api.github.com/repos/microsoft/graphrag)、[v3.3.0 发行](https://github.com/microsoft/graphrag/releases/tag/v3.3.0)。
- [完整文档](https://microsoft.github.io/graphrag/)、[负责任使用 FAQ](https://github.com/microsoft/graphrag/blob/5faaaf4f5685fa2056fa8c3bf9342cb089f2942f/RAI_TRANSPARENCY.md)。
- [主线 Copilot 变更](https://github.com/microsoft/graphrag/commit/ad2c4f33cbb2c4b981bab7c0be23613c339b7d13)，仅作为主线与发行差异的证据。
