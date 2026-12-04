<!-- markdownlint-disable MD013 -->

# A2A：跨框架 Agent 的发现与任务通信协议

## 定位

[a2aproject/A2A](https://github.com/a2aproject/A2A) 定义 Agent2Agent 协议，使独立部署、不同框架的 Agent 能发现能力、交换消息、委派与跟踪任务，同时保留内部 memory / tools / 实现的不透明性。它提供协议规范与文档；Python、Go、JS 等 SDK、samples 和 CLI 是独立仓库 / 制品。

2026-12-05（Asia/Shanghai）Shell daily **+16**；API 累计 **26,826 stars / 2,731 forks / 349 open issues**，后者含 PR。repository ID `954873280`；固定 main `33e0c1a62d5d660673b98b73e6ec81ddd73e287d`（12-04 UTC）。GitHub 最新规范 release **v1.0.1** 发布于 05-28，tag commit `3303592588e388e62e0f69f701af531d2f4e3991`；不是今天新发布。

本轮 PyPI `a2a-sdk` 为 **1.4.0 / Python ≥3.10**，与规范 1.0.1 分别编号。以下主线语义以固定 main 为准，不把后续文档都归于旧 tag。项目 08-27 官方文章说明加入 AAIF；其生态采用数量是作者陈述，本轮没有独立统计。

## 用法

从[官网文档](https://a2a-protocol.org/)和[规范](https://github.com/a2aproject/A2A/blob/33e0c1a62d5d660673b98b73e6ec81ddd73e287d/docs/specification.md)开始，选双方共同支持的 binding、protocol version 和 SDK。Python 最小环境准备可用：

```sh
python -m venv .venv
source .venv/bin/activate
python -m pip install a2a-sdk==1.4.0
python -c "import a2a; print('SDK import OK')"
```

此命令只检查 SDK 导入，不创建可工作的 Agent。完整示例还需实现 executor、Agent Card、server、client 及相应模型 / 框架依赖，参考[官方 samples](https://github.com/a2aproject/a2a-samples)并固定其 revision；本轮未安装或启动。

已有受控测试服务时，可按[10-01 CLI 介绍](https://github.com/a2aproject/A2A/blob/33e0c1a62d5d660673b98b73e6ec81ddd73e287d/docs/blog/posts/introducing-a2a-cli.md)使用 `a2a card get <URL>` 发现，再用 `a2a send -a <URL> ...` 或 `--stream`。CLI 在独立仓库发行；`--exec` 模式会调用真实脚本，不应把演示服务接入生产凭据。

## 原理

1. **发现与协商。** Agent Card 声明 skills、security 及 `supportedInterfaces`；常用发现路径为 `/.well-known/agent-card.json`。固定主线规范涵盖 JSON-RPC、gRPC、HTTP/REST 等 binding，根 README 的 JSON-RPC 简介不代表全部实现。
2. **消息与任务。** 即时结果可直接返回无状态 Message；长任务使用 Task、状态更新和 Artifacts。`contextId` 聚合关联交互，`taskId` 标识某个工作单元；已终止任务不能重启，改进结果需在同一 context 发起新任务。
3. **异步交互。** 支持 SSE、活动任务重新订阅及离线 webhook。Agent Card 必须广告相应能力；“有流式事件”不能代替持久化和断线恢复实现。
4. **认证和路由。** 凭据在协议外取得，经 HTTP headers 等传递，服务端负责认证与业务授权。主线支持 URL、认证头或 `tenant` 路由；客户端回传卡片声明的 tenant，未声明则省略。路由字符串本身不构成租户身份认证。

协议版本协商使用 Major.Minor，例如 `1.0`；规范 patch 不作为兼容性协商依据。SDK 版本、规范 patch、所选 binding 和扩展能力应分别记录。

## 价值

对跨团队、跨模型 / 框架的任务交接，A2A 提供统一的能力声明、状态和结果结构，可减少每对系统单独设计通信格式的工作。与 MCP 可以互补：Agent 通过 A2A 对接另一 Agent，再在各自边界内用工具协议完成实际动作。

## 风险边界

1. **发送操作不保证幂等。** 主线规范只说 Send Message 可以利用 `messageId` 去重。网络超时后重发可能触发重复业务动作；必须结合服务实现、业务键和对账设计，不能宣传 exactly-once。
2. **取消与回滚不同。** Cancel Task 是尝试取消，规范明确不保证成功；已经发送的消息、写入或支付不会因取消自然撤回。终态任务后续重做也是新工作单元。
3. **webhook 不保证最终必达。** 规范要求至少尝试投递一次，重试可选，连续失败后可停止；接收端应验证来源、任务归属和重复通知，并提供主动查询 / 对账。
4. **卡片、tenant 与权限分开。** 生产 HTTPS、每次请求认证、按身份 / skill / 数据 / 动作授权均需落在实现；知道 taskId 或 tenant 不代表有权读取结果。远程 Agent 的产物与指令也需按不可信输入处理。
5. **规范兼容与业务可信分开。** 不透明性不会证明远端执行正确、数据不外流、模型无误或任务可恢复；各服务的账户权限、费用、日志保留及数据条款仍需核。仓库 Apache-2.0 不统一覆盖依赖和远端服务。

## 补充建议

先用两个无业务写权限的本地示例核 card / binding / version，再测试重复 messageId、请求超时后重试、SSE 断开、webhook 失败、越权 taskId / tenant 和取消竞态。分别记录协议响应、底层业务副作用与恢复结果。本轮仅静态阅读规范 / 指定文档及元数据，没有验证 SDK 互通、服务授权或故障恢复。

## 参考资料

- [API 身份](https://api.github.com/repos/a2aproject/A2A)、[固定 README](https://github.com/a2aproject/A2A/blob/33e0c1a62d5d660673b98b73e6ec81ddd73e287d/README.md)、[v1.0.1 Release](https://github.com/a2aproject/A2A/releases/tag/v1.0.1)、[PyPI SDK 元数据](https://pypi.org/pypi/a2a-sdk/json)。
- [固定规范](https://github.com/a2aproject/A2A/blob/33e0c1a62d5d660673b98b73e6ec81ddd73e287d/docs/specification.md)、[任务生命周期](https://github.com/a2aproject/A2A/blob/33e0c1a62d5d660673b98b73e6ec81ddd73e287d/docs/topics/life-of-a-task.md)、[流式和异步](https://github.com/a2aproject/A2A/blob/33e0c1a62d5d660673b98b73e6ec81ddd73e287d/docs/topics/streaming-and-async.md)。
- [企业认证 / 授权](https://github.com/a2aproject/A2A/blob/33e0c1a62d5d660673b98b73e6ec81ddd73e287d/docs/topics/enterprise-ready.md)、[多租户路由](https://github.com/a2aproject/A2A/blob/33e0c1a62d5d660673b98b73e6ec81ddd73e287d/docs/topics/multi-tenancy.md)、[加入 AAIF](https://github.com/a2aproject/A2A/blob/33e0c1a62d5d660673b98b73e6ec81ddd73e287d/docs/blog/posts/a2a-joins-aaif.md)。
