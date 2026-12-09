<!-- markdownlint-disable MD013 -->

# Hindsight（hindsightai/hindsight）

## 定位

Hindsight 是 Agent 长期记忆服务，用 retain、recall、reflect 管理事实、经历、observations 和 mental models，供 SDK、REST、MCP、编码助手及 Agent 框架复用。模型综合判断应与原始事实区分。

- 上游：[hindsightai/hindsight](https://github.com/hindsightai/hindsight)，ID `1086419061`；旧 vectorize-io/hindsight 的迁移响应与连接器均指向同一 ID，原目录更新，不重复建档。[迁移公告](https://hindsight.ai/blog/vectorize-is-now-hindsight-ai)
- 2026-12-10 07 时段综合 / Python daily **+1,563**；API 累计 stars / forks / open issues（含 PR）为 **68,318 / 8,210 / 208**。[API](https://api.github.com/repos/hindsightai/hindsight)
- MIT；最新正式版 [v1.3.1](https://github.com/hindsightai/hindsight/releases/tag/v1.3.1) 于 12-02 发布，annotated tag 解到 `931ace5ed911be6e988ed388f115823eb25109f6`。主线 `9f06aa5021425f6119b9d8c4c86fc9c4a0b4c2da` 另列，下面以固定 tag 为主。

## 用法

可选 Docker、独立 API、外部数据库、Helm、嵌入式 pg0 或托管 Cloud。自托管先选 provider、数据库和鉴权；Cloud 有独立服务地址与账号。官方 Docker quickstart 用 latest 且将 8888 / 9999 发布到所有接口，部署时应固定经核验镜像 digest、收窄绑定接口并设置认证。[固定 README](https://github.com/hindsightai/hindsight/blob/931ace5ed911be6e988ed388f115823eb25109f6/README.md)

已有本机 API 时的最小合成数据示例：

```sh
pip install hindsight-client==1.3.1
```

```python
from hindsight_client import Hindsight

client = Hindsight(base_url="http://127.0.0.1:8888")
client.retain(bank_id="synthetic-demo", content="测试用户偏好中文说明。")
result = client.recall(bank_id="synthetic-demo", query="测试用户偏好什么语言？")
print(result)
```

示例是无认证本机测试；启用认证后须按 SDK 设置 key，不直接接真实记忆。PyPI API / client 当前均为 1.3.1，分别要求 Python >=3.11 / >=3.10；API 的 Intel Mac 本地模型依赖路线须按说明用 slim 或 Docker，下限不等于全平台安装保证。[PyPI API](https://pypi.org/pypi/hindsight-api/json)、[PyPI client](https://pypi.org/pypi/hindsight-client/json)、[发行 README](https://github.com/hindsightai/hindsight/blob/931ace5ed911be6e988ed388f115823eb25109f6/README.md)

MCP 默认有每 bank 的 `/mcp/{bank_id}/` endpoint。编码助手集成可自动采集 Git 历史与既有会话、写宿主配置并注入记忆，接入前核采集范围。改名后 npm `@vectorize-io/*` 暂仍沿用旧名，不自行猜测新 scope。[集成](https://github.com/hindsightai/hindsight/blob/931ace5ed911be6e988ed388f115823eb25109f6/README.md#coding-agents)、[公告](https://hindsight.ai/blog/vectorize-is-now-hindsight-ai)

## 原理

retain 用 LLM 抽取事实、时间、实体和关系，归一化后写入存储与索引；后台 consolidation 汇成有支持证据的 observations。recall 并行做语义、关键词、图关系和时间检索，用 reciprocal rank fusion 与 reranker 合并，再裁到 token 预算。reflect 以记忆为依据生成更深入回答。[机制](https://github.com/hindsightai/hindsight/blob/931ace5ed911be6e988ed388f115823eb25109f6/README.md#core-concepts)

Mental models 是围绕固定问题持续更新的答案，Pages 将其组织为可检索、可投影到 Markdown 的知识页。读取已生成页可只是数据库读取，后台刷新仍可能调用模型。可选 decision / rerank / embedding 模型减少部分通用 LLM 判断；本地运行与 Hindsight Inference 托管分别核出口，模型许可也与引擎 MIT 分开。

## 价值

把记忆写入、证据更新和召回预算从 prompt 拆成独立服务，适合跨会话项目助手、个性化与长任务接续。observations、bank 和知识页便于建立纠错、删除、延迟与成本验收；简单短流程仍应比较引入数据库和后台模型任务的代价。

## 风险边界

- **bank 不是鉴权。** v1.3.1 默认 tenant 直接返回同一 schema，不验证身份。内置 ApiKeyTenantExtension 是共享 schema 的单 key 鉴权，还允许配置跳过 MCP 鉴权。[固定实现](https://github.com/hindsightai/hindsight/blob/931ace5ed911be6e988ed388f115823eb25109f6/hindsight-api-slim/hindsight_api/extensions/builtin/tenant.py)
- **多租户单独部署。** tag 内 static-keys 扩展按用户分 PostgreSQL schema，拒绝规范化用户名碰撞，不允许 MCP 免鉴权。扩展未独立发布 PyPI，要随镜像 / Python 路径打包，API 和 worker 应配置一致。[扩展](https://github.com/hindsightai/hindsight/blob/931ace5ed911be6e988ed388f115823eb25109f6/hindsight-extensions/static-keys-tenant/README.md)
- **脱敏默认关闭且不追溯。** Memory Defense 为每 bank opt-in 的 45 条正则，可 redact / block，仅影响后续 retain。旧记录不会自动清洗，全批 block 返回 422；不证明所有 PII、变形密钥、attachments、应用日志或恶意指令均被覆盖。[1.3 文档](https://github.com/hindsightai/hindsight/blob/931ace5ed911be6e988ed388f115823eb25109f6/hindsight-docs/versioned_docs/version-1.3/developer/memory-defense/index.md)
- 自托管仍须分别核抽取、reflect、embedding、rerank 与后台刷新 provider；wrapper / 集成可能摄取源码、会话和模型推断。保留期、导出、删除传播及备份要联测。
- LongMemEval 领先与独立复现属于上游陈述，本轮未重跑题集、污染检查、模型、延迟或账单；X 上让模型给项目打分不等于检索金标或部署性能实验。

## 补充建议

先在合成 bank 建立更新、矛盾、忘记、跨用户拒绝、坏 key、MCP 鉴权与防注入验收集，并为历史记录制定再摄取 / 清除方案。固定发行、模型、索引、数据库和 prompt，联合记录 recall accuracy、P95、注入 token、后台费用、删除完成时间和恢复结果。自动推断与人工确认事实保留不同来源标记。

## 参考资料

- [仓库](https://github.com/hindsightai/hindsight)、[v1.3.1 Release](https://github.com/hindsightai/hindsight/releases/tag/v1.3.1)、[固定 README](https://github.com/hindsightai/hindsight/blob/931ace5ed911be6e988ed388f115823eb25109f6/README.md)
- [迁移公告](https://hindsight.ai/blog/vectorize-is-now-hindsight-ai)、[官方文档](https://hindsight.ai/oss)、[benchmark](https://benchmarks.hindsight.ai/)
- [默认 tenant](https://github.com/hindsightai/hindsight/blob/931ace5ed911be6e988ed388f115823eb25109f6/hindsight-api-slim/hindsight_api/extensions/builtin/tenant.py)、[多租户扩展](https://github.com/hindsightai/hindsight/blob/931ace5ed911be6e988ed388f115823eb25109f6/hindsight-extensions/static-keys-tenant/README.md)、[Memory Defense](https://github.com/hindsightai/hindsight/blob/931ace5ed911be6e988ed388f115823eb25109f6/hindsight-docs/versioned_docs/version-1.3/developer/memory-defense/index.md)
