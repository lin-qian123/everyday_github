<!-- markdownlint-disable MD013 -->

# Knolo Core：可携带的知识镜像与检索收据

## 定位

[HiveForensics-AI/knolo-core](https://github.com/HiveForensics-AI/knolo-core) 将知识打包成可固定版本、在本地挂载和检查的 Knowledge Image，供不同 Agent 复用。核心负责知识与证据状态，模型调用和 Agent 执行由宿主负责；适合团队手册、技能知识包和需要追溯输入的检索流程。

2026-12-22 静态核查：repository ID **1043885575**，main 固定为 `386962ea771253944ed2f33ac99b098270770d76`，Apache-2.0。npm 原生元数据确认 Core **6.2.7**、CLI **6.2.13**、MCP **0.2.6**；CLI / MCP 要求 Node.js ≥20。所采 tag `v6.2.0` 与最近 GitHub Release `knolo-python-5.6.0` 是不同渠道，不能用统一版本号代表所有实现。

## 用法

先用公开测试文本走本地打包流程。以下依据固定主线指南整理，**本轮未执行**；`npx` 首次会下载包，固定顶层包也不等于锁住所有传递依赖。

```bash
npx -y @knolo/cli@6.2.13 skill init refund-policy
printf '%s\n' 'Annual enterprise refunds are available within 30 days.' \
  > refund-policy/knowledge/policy.md
npx -y @knolo/cli@6.2.13 skill check refund-policy
npx -y @knolo/cli@6.2.13 skill pack refund-policy --out dist/refund-policy.knolo-skill
```

检查产物中的 `knowledge.v5` 与 `manifest.json`，再依据 [MCP 配置文档](https://github.com/HiveForensics-AI/knolo-core/blob/386962ea771253944ed2f33ac99b098270770d76/packages/mcp/README.md) 填写绝对路径、镜像 pin、policy、允许的 agent、principal 和审计目录。镜像需要事先在磁盘上，stdio 服务不替你下载；准备好配置后才启动：

```bash
npx -y @knolo/mcp@0.2.6 --config /absolute/knolo-mcp.json
```

基础工具是 `knolo_search / get / verify / status`，配置 KAR / KITE 后才增加对应工具。`skill publish` 属于向 Hub 发布的独立操作，不是本地打包的必要步骤；读取收据也需要保留生成它的文件。

## 原理

V5 镜像保存知识对象、事件和提交状态，以确定性编码及摘要标识输入；查询给出证据片段、镜像状态与收据。KAR 在已提交的证据图上检查声明的证据要求；`SATISFIED` 表示要求满足，不能翻译成“命题已证明”。Cortex 增加有界检索轨迹，主入口与 `@knolo/core/kar` 等子入口也有区别。

MCP 的搜索按规范化后的词 / 短语匹配，不等同于向量语义检索；直接 EQL `SEARCH` 又有不同的匹配约定。调用身份来自启动配置的 `agentId`，工具参数不能改身份，每个挂载的 `principal` 参与 policy 判断。这是一个 stdio 进程的配置身份，不能自动当作多个终端用户的独立认证。

## 价值

- 让知识包可以检查、分发、迁移和固定版本，减少只保存在某次对话中的上下文。
- 为检索留下可核输入与结果线索，适合比较知识更新前后的行为。
- 基础镜像 / 检索不要求向量数据库或托管推理服务，宿主可以自行选择模型。

以上为设计与静态文档支持的价值，没有本轮准确率、延迟、费用或跨语言检索实测。

## 风险边界

- **完整性与真实性分别验收。** pin / 收据只能支持字节和计划的一致性；来源可信、事实正确、法律有效和检索充分都需要额外判断。内置合同 / policy / operations Domain Packs 标记为 `review-required`。
- **本地边界按组件核对。** MCP 文档称运行期不主动联网，但下载包、Hub 发布、可选语义适配器和宿主模型各有数据出口；本地文件也可能含个人资料或恶意提示内容。
- **只读工具仍有本地副作用。** 搜索先写审计收据；可选 `autoRebuild` 会以进程权限运行本地命令，失败 / 超时本身不使调用失败，随后仍检查已安装镜像的 pins。不要将它理解为可信任意代码的隔离层。
- **收据有保留期限。** 默认最多 10,000 条 / 256 MiB，按文件修改时间删除最旧记录；过期后验证可能 `NOT_FOUND`。不可写审计目录则不给出结果。需要长期复核时另行保护备份。
- **版本与能力不齐。** TypeScript、Rust、Python、ICP 的能力和版本不同；npm 元数据不代表包内容已独立核验，主线文档也不能替代固定发行的运行测试。

## 补充建议

先取一小套授权知识，记录来源日期、同义词 / 中文查询、无答案问题和冲突材料，比较召回、拒答、引用与实际模型回答。固定依赖和镜像，关闭不需要的重建 / 发布入口；用不同 principal 验证授权结果、配置变更与回滚，再做收据归档 / 恢复测试。

作为服务器运营者，分别管理镜像、policy、审计目录与宿主模型出口，限制磁盘配额并监测失败。不要用 digest 代替内容审核，也不要把词法检索收据当作回答正确性评分。

## 参考资料

- [仓库 API](https://api.github.com/repos/HiveForensics-AI/knolo-core)
- [固定 README 与版本边界](https://github.com/HiveForensics-AI/knolo-core/blob/386962ea771253944ed2f33ac99b098270770d76/README.md)
- [本地打包 / 分享指南](https://github.com/HiveForensics-AI/knolo-core/blob/386962ea771253944ed2f33ac99b098270770d76/docs/guides/agents-sharing-knowledge.md)
- [固定 MCP 配置、权限与保留规则](https://github.com/HiveForensics-AI/knolo-core/blob/386962ea771253944ed2f33ac99b098270770d76/packages/mcp/README.md)
- [npm Core 元数据](https://registry.npmjs.org/@knolo/core/latest)、[CLI 元数据](https://registry.npmjs.org/@knolo/cli/latest)、[MCP 元数据](https://registry.npmjs.org/@knolo/mcp/latest)（`latest` 是采样时状态）
