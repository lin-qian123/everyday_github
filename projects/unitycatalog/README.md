<!-- markdownlint-disable MD013 -->

# Unity Catalog：数据与 AI 资产目录及治理接口

## 定位

[unitycatalog/unitycatalog](https://github.com/unitycatalog/unitycatalog) 是 Apache-2.0 的开放目录实现与 API，把表、文件 / volume、函数、模型等资产放入共同的命名与权限体系，连接 Spark、DuckDB、Iceberg 客户端及 Agent 工具。它是数据 / AI 基础设施，与 Databricks 托管服务的产品能力和运维责任要分别理解。

2026-12-22 核查：repository ID **814708478**；正式版 **0.8.0**，12-10 发布，tag commit `9b024ca1ec65aaedbc49d3d6df4db7e57d1c00d7`。main 固定 `9be34e939f478d47c005890fb165dbb5d048b28e`，版本文件为 **0.9.0-SNAPSHOT**；compare 为分叉，main ahead182 / behind7，不能简单说主线完整包含发行全部提交。

## 用法

先在隔离的本地环境体验 0.8.0 示例目录；以下命令只供复现，**本轮未构建或运行**。准备 JDK 17+，首次构建会下载依赖。

```bash
git clone https://github.com/unitycatalog/unitycatalog.git
cd unitycatalog
git checkout 9b024ca1ec65aaedbc49d3d6df4db7e57d1c00d7
build/sbt package
bin/start-uc-server
```

另一终端进入同一目录查看示例元数据：

```bash
bin/uc table list --catalog unity --schema default
bin/uc table get --full_name unity.default.numbers
```

正式环境先完成身份提供方、授权策略、存储角色与数据库配置。AI 函数接入另走 [AI Core 指南](https://github.com/unitycatalog/unitycatalog/blob/9b024ca1ec65aaedbc49d3d6df4db7e57d1c00d7/ai/core/README.md)，明确函数实际在哪台机器执行，再选择 LangChain / OpenAI 等集成；不要直接向模型开放整个函数目录。

## 原理

服务端保存目录、schema、资产定义和访问策略，计算引擎通过开放接口发现资产并按授权访问底层存储；函数定义可以转换为 Agent tool，但登记函数与执行函数是不同步骤。OSS `UnitycatalogFunctionClient` 的 Python 函数在调用应用所在环境执行，而非天然在远端目录服务器隔离执行。

0.8.0 发行说明列出 S3-compatible / GCS 凭据、版本化数据库升级、OPA 授权提供方等能力。OPA 被选中时由外部策略决定权限，不能继续假设 UC grants 决定访问。主线 README 新增 **Unity Ontology**，明确是 `ontology` 分支原型、计划进入 1.0；Pages、Snippets、Domains 和 Ontology MCP 不属于已验证的 0.8.0 功能。

## 价值

- 用开放目录接口减少引擎、表格式与 AI 工具之间的元数据割裂。
- 将可发现资产、可读元数据、可访问数据及可调用函数分别治理。
- 让已有数据基础设施向 Agent 提供受控工具，而不是直接交出全部数据库凭据。

这些能力依赖真实身份、策略、计算环境和存储配置；本轮没有验证跨引擎兼容性或实际越权防护。

## 风险边界

- **示例默认关闭授权。** 0.8.0 tag 与所采 main 的 `server.properties` 都是 `server.authorization=disable`，审计 sink 默认未设置。启用身份验证、授权和审计需要独立配置 / 验收；不能因项目定位“治理”就直接暴露到公网。
- **客户端 sandbox 的说明随版本变化。** 0.8.0 AI Core 文档列出 CPU / 内存 / 超时与 import / `open` 检查，`local` 模式可在应用主进程执行。所采主线文档进一步明确：库的间接操作不受同等约束，Python 级检查不是不可信代码安全边界。这是主线的澄清，不声称已测试正式版的全部约束；函数工具仍应在无业务秘密的受限执行环境中运行。
- **元数据权限与对象存储权限分别核。** 存储 credential、临时下发权限和引擎自身凭据可能是不同路径；S3-compatible `endpoint-only` 默认与直接发静态 key 的配置不能混为一谈。
- **升级涉及业务状态。** 0.8.0 有数据库迁移和权限行为变化；先备份、核迁移说明并演练恢复。主线 Compose 发布 `8080:8080` / `3000:3000`，不能将示例启动命令理解为仅回环绑定或生产部署方案。
- **开放版本与托管 / 原型分别核。** 不将官网产品表述、Databricks 功能或 Ontology 分支演示直接归入正式 OSS tag；模型、工具执行和云存储费用也不包含在开源许可中。

## 补充建议

用两名测试用户、一张表、一个 volume 和一个无副作用函数建立最小权限矩阵，分别验证列举 / 元数据 / 数据读取 / 写入 / 函数调用、撤销后的行为和真实审计记录。然后测试一个计算引擎及实际临时凭据范围，保留请求和版本证据。

作为服务运营者，固定服务 / 客户端 / 引擎版本，收敛网络、数据库与云角色，安排数据库和配置 / 秘密恢复演练。若研究 Ontology，单独固定其分支提交和测试数据，不用原型状态替换正式服务。

## 参考资料

- [仓库 API](https://api.github.com/repos/unitycatalog/unitycatalog)
- [0.8.0 发行与迁移说明](https://github.com/unitycatalog/unitycatalog/releases/tag/v0.8.0)
- [0.8.0 README](https://github.com/unitycatalog/unitycatalog/blob/9b024ca1ec65aaedbc49d3d6df4db7e57d1c00d7/README.md)、[正式配置](https://github.com/unitycatalog/unitycatalog/blob/9b024ca1ec65aaedbc49d3d6df4db7e57d1c00d7/etc/conf/server.properties)、[AI Core 执行边界](https://github.com/unitycatalog/unitycatalog/blob/9b024ca1ec65aaedbc49d3d6df4db7e57d1c00d7/ai/core/README.md)
- [所采主线 README / Ontology 状态](https://github.com/unitycatalog/unitycatalog/blob/9be34e939f478d47c005890fb165dbb5d048b28e/README.md)、[主线版本](https://github.com/unitycatalog/unitycatalog/blob/9be34e939f478d47c005890fb165dbb5d048b28e/version.sbt)、[主线 Compose](https://github.com/unitycatalog/unitycatalog/blob/9be34e939f478d47c005890fb165dbb5d048b28e/compose.yaml)
- [主线 AI Core 对客户端 sandbox 的澄清](https://github.com/unitycatalog/unitycatalog/blob/9be34e939f478d47c005890fb165dbb5d048b28e/ai/core/README.md)
- [正式 tag / 主线比较](https://github.com/unitycatalog/unitycatalog/compare/9b024ca1ec65aaedbc49d3d6df4db7e57d1c00d7...9be34e939f478d47c005890fb165dbb5d048b28e)
