<!-- markdownlint-disable MD013 -->

# airflow：为数据、模型与 Agent 步骤提供可追踪调度

## 定位

[apache/airflow](https://github.com/apache/airflow) 用代码定义 DAG、调度任务、记录状态并提供运维界面。它适合相对稳定的批处理依赖图，也能编排数据准备、训练、评估、模型调用与工具步骤；具体 Agent 循环和模型能力来自所用 provider / 外部服务。

2026-11-30：Python daily **+17**；API 累计 **47,747 stars / 18,431 forks / 1,962 open issues**（含 PR），repository ID `33884891`。默认 `main` 固定 SHA `d900cf21c2ca8bbba5da9b061d3fb12475d6f115`，提交日 11-28。PyPI 核心当前 **3.4.0**；其 annotated tag 日期为 11-06，tag commit `619a787ac81e8b7c8a9102fc78e3f0b00625d04e`。GitHub Releases 最近一项却是 **ts-sdk/1.0.0**，不能将它当核心版本。

## 用法

核心 3.4.0 的固定 README 列 Python 3.11–3.14；生产支持 Linux，macOS 可开发，SQLite 只适合开发 / 测试。以下安装示例要求当前 `python` 已是独立环境里的 **3.12**；本轮未执行安装或启动服务。

```sh
python --version
python -m pip install 'apache-airflow==3.4.0' \
  --constraint 'https://raw.githubusercontent.com/apache/airflow/constraints-3.4.0/constraints-3.12.txt'
airflow version
```

constraints 必须匹配 Airflow 与 Python 次版本；这只是已发布约束入口，不代替记录实际解析环境与制品。按官方 quick start 在隔离环境初始化后，从不调用模型的两个小任务开始，再加入一种 provider。不要把整个业务数据塞进 XCom，应传外部存储地址、分区和摘要。

当前官方文档 / 注册表分别列 **OpenAI provider 2.2.0**、**common.ai 1.2.0**：前者提供 Embedding、Responses、Batch 等原生 API 接入；后者用 pydantic-ai 提供跨 provider 的 LLM / Agent / RAG 等工作流。它们独立于核心发行，另有最低 Airflow、Python、SDK 和 extras 约束；不要假定装核心就有这些工具，或给 3.4.0 的旧约束强行追加最新依赖而不重新解析验证。

模型凭据通过目标 Connection / secrets backend 配置，先用合成文本和预算有限的测试连接。DAG 调度、模型调用成功、工具动作批准和业务结果验收是四个检查点。

## 原理

DAG 定义依赖；scheduler 判断何时可执行，executor / worker 执行 task，元数据库记录 task instance 与状态，XCom 传小型返回值 / 元数据。重试或补跑会再次执行代码，作者需要把业务写入设计成幂等，或使用幂等键和外部结果对账。

在本轮固定 **main** 的 `OpenAIResponseOperator` 中，同步调用默认返回聚合文本，结构化路径返回经 schema 解析的值；`response_id` 和 usage 可另存 XCom。当前 2.2.0 文档也说明此接口，但本轮未比对发行 wheel 内容，不把 main SHA 当 provider 制品身份。

主线源码特别区分：达到 `max_output_tokens` 可能得到 incomplete / 空文本；`max_tool_calls` 达限不一定产生明确失败状态；token / tool 限额不是金额上限。该同步 operator 不应直接传 `background=True` 或 `stream=True`；需要完整响应 / 后台工作时走相应 hook 并自行管理完成状态。usage XCom 只反映最近一次尝试，重试总费用要跨尝试记账。

## 价值

适合已有数据工程体系、需要可追踪依赖、重试、补跑和运行记录的 ML / AI 项目。例如将“取固定数据分区 → 生成 embedding → 写向量库 → 独立评估”分成任务，可以定位失败步骤并保留输入 / 版本信息。

这些是工程用途；本轮没有运行 DAG、测调度吞吐、调用模型或复现 provider 的可靠性宣传。对需要连续事件流或高度自由的交互循环，应先核任务模型是否合适。

## 风险边界

| 议题 | 已核事实与限制 |
| --- | --- |
| 版本 | 核心 3.4.0、TS SDK、独立 AI providers 和 main 各有版本；当前 main 的兼容表已不同于核心 tag。 |
| 作者权限 | DAG 文件是可执行 Python。官方安全模型把部署管理员、DAG 作者和 UI 用户区分；UI 的某个 DAG 权限不是进程 / 主机隔离。 |
| 隔离 | Airflow 3 worker 经 Execution API 访问；解析器 / Triggerer 的软件 guard 不等于对恶意 DAG 作者的 OS 隔离，仍需按部署核凭据和 Unix 用户边界。 |
| 重试副作用 | 任务重试不自动撤销已发送请求 / 邮件 / 写库，也不保证外部系统 exactly-once；模型输出成功不代表业务动作完成。 |
| 成本与结果 | 最近一次 usage 不等于重试总花费；返回文本、schema 合法和任务绿灯都不能替代内容、工具完成与独立评估。 |
| 数据与运行环境 | Connection、日志、XCom、prompt 和外部工具可能携带敏感数据；SQLite 与 quick start 配置不作为生产部署方案。 |
| 许可 | 根项目为 Apache-2.0；外部 provider、模型、数据及托管服务仍需分别核条款。 |

## 补充建议

1. 固定核心 tag、provider 版本、Python 次版本、constraints 与部署镜像；用小 DAG 验导入、执行与升级。
2. 用可重复的分区和幂等键处理写入；测试“远端已成功但本地超时”与补跑场景，保留对账路径。
3. 为每次尝试记录模型 / prompt / 输入 SHA、请求 ID、usage、费用与结果；用独立评估集判断输出质量。
4. 按信任域拆 worker、网络和凭据；真正接入 Agent 工具前验证 scope、人工批准、超时、取消和恢复。

## 参考资料

- [仓库 API](https://api.github.com/repos/apache/airflow)、[GitHub Releases](https://github.com/apache/airflow/releases)、[核心 PyPI 元数据](https://pypi.org/pypi/apache-airflow/json)、[3.4.0 tag](https://github.com/apache/airflow/tree/3.4.0)、[发行固定 README](https://raw.githubusercontent.com/apache/airflow/619a787ac81e8b7c8a9102fc78e3f0b00625d04e/README.md)。
- 核心 3.4.0：[安装](https://airflow.apache.org/docs/apache-airflow/3.4.0/installation/installing-from-pypi.html)、[最佳实践](https://airflow.apache.org/docs/apache-airflow/3.4.0/best-practices.html)、[安全模型](https://airflow.apache.org/docs/apache-airflow/3.4.0/security/security_model.html)。
- 独立 provider：[OpenAI 文档](https://airflow.apache.org/docs/apache-airflow-providers-openai/stable/index.html)、[操作与返回边界](https://airflow.apache.org/docs/apache-airflow-providers-openai/stable/operators/openai.html)、[PyPI 元数据](https://pypi.org/pypi/apache-airflow-providers-openai/json)、[common.ai](https://airflow.apache.org/docs/apache-airflow-providers-common-ai/stable/index.html)。这些 stable 页面随发行变化。
- 主线局部核读：[README](https://raw.githubusercontent.com/apache/airflow/d900cf21c2ca8bbba5da9b061d3fb12475d6f115/README.md)、[OpenAI operators](https://raw.githubusercontent.com/apache/airflow/d900cf21c2ca8bbba5da9b061d3fb12475d6f115/providers/openai/src/airflow/providers/openai/operators/openai.py)、[安全模型源码](https://raw.githubusercontent.com/apache/airflow/d900cf21c2ca8bbba5da9b061d3fb12475d6f115/airflow-core/docs/security/security_model.rst)。
