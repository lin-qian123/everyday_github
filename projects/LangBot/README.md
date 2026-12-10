<!-- markdownlint-disable MD013 -->

# LangBot

## 定位

LangBot 把模型、知识库、Agent 与工作流接到即时通讯平台，用 WebUI 管理机器人、聊天、消息路由和扩展。适合群聊问答、内部助手和业务通知；支持某个平台，不代表已取得该平台的账号权限或完成真实消息联调。

- 上游：[langbot-app/LangBot](https://github.com/langbot-app/LangBot)，仓库 ID `575321313`。旧 [RockChinQ/QChatGPT API](https://api.github.com/repos/RockChinQ/QChatGPT)指向同一数字 ID；本地未发现对应旧名或同一上游档案，因此新增目录。
- 2026-12-11（Asia/Shanghai）约 07 时：官方综合 / Python daily **+845**；API 累计 stars / forks / open issues（含 PR）**21,681 / 2,034 / 67**。[API](https://api.github.com/repos/langbot-app/LangBot)
- 正式版 [v4.12.1](https://github.com/langbot-app/LangBot/releases/tag/v4.12.1)，UTC 12-08 发布，tag commit `4ba0a77574d0e1d899df836e1af007112eb908c7`。主线 `659cd08b446424514281b3f3ddd4cc6417a11c81` 已领先 48 commits；本页权限、Compose、依赖和 stdio loader 以正式 tag 为准，工作区助手独立文档另标主线。
- 分类：`Agent 框架与技能生态`；核心 Apache-2.0，插件、模型和云服务另核。[LICENSE](https://github.com/langbot-app/LangBot/blob/4ba0a77574d0e1d899df836e1af007112eb908c7/LICENSE)

## 用法

先用独立测试机器人、虚构知识库和测试群。正式 tag 的 Python 下限是 **3.11.5**，manifest 写 `<4.0`，并固定 `langbot-plugin==0.7.33`；README 的 Python 3.11–3.14 徽章不能代替目标平台依赖验收。[pyproject](https://github.com/langbot-app/LangBot/blob/4ba0a77574d0e1d899df836e1af007112eb908c7/pyproject.toml)

Docker 参考路径如下，本轮未执行。先审阅 Compose，将三个 `rockchin/langbot:latest` 换为自己核实的固定镜像 digest，设置控制令牌，并收窄宿主端口和目录映射，再启动：固定源码并不会自动固定镜像内容。

```bash
git clone https://github.com/langbot-app/LangBot.git
cd LangBot
git checkout 4ba0a77574d0e1d899df836e1af007112eb908c7
cd docker
# 先编辑 docker-compose.yaml，核对镜像、端口、挂载和控制令牌
docker compose --profile all up -d
```

打开本机 `http://localhost:5300`，按向导配置模型、适配器、聊天和消息路由，检查插件安装所申请的能力，然后只向测试群发送验证消息。默认 README 也提供在线脚本安装 lbctl / 原生部署及托管 Cloud；这些路径涉及不同下载、持久数据和服务权限，不能将 Cloud 操作当作本地 Compose 的验证。[正式 README](https://github.com/langbot-app/LangBot/blob/4ba0a77574d0e1d899df836e1af007112eb908c7/README.md)、[Compose](https://github.com/langbot-app/LangBot/blob/4ba0a77574d0e1d899df836e1af007112eb908c7/docker/docker-compose.yaml)

## 原理

- **消息和处理器分层。** 平台适配器接收事件，经路由交给聊天、Agent 或外部 Runner；RAG 提供检索内容，插件可以提供工具、命令和事件监听。Workflows 仍标 Beta，可由消息、命令、定时、平台事件或 webhook 触发；配置完成不等于业务流程正确。
- **两种 MCP 方向。** 对外 `/mcp` 是工作区管理接口，以 `X-API-Key` 或 Bearer key 鉴权，作用域属于一个工作区，可按授权创建 / 修改资源、运行聊天或触发任务；它不只是检索服务。向机器人接入外部 MCP 则是另一条工具执行路径。[管理 MCP](https://github.com/langbot-app/LangBot/blob/4ba0a77574d0e1d899df836e1af007112eb908c7/docs/zh/deploy/mcp-server.mdx)
- **声明、授予、工具选择分开。** 插件 manifest 的能力和工作区操作要经过授权；Agent 中选中的工作区工具，还要与运行器安装已获授权取交集。调用当前事件的回复等能力由事件 / run 本身授权，不能概括成“未勾全局发送能力就绝不回复”。[插件权限](https://github.com/langbot-app/LangBot/blob/4ba0a77574d0e1d899df836e1af007112eb908c7/docs/zh/plugin/dev/permissions.mdx)、[实现](https://github.com/langbot-app/LangBot/blob/4ba0a77574d0e1d899df836e1af007112eb908c7/src/langbot/pkg/api/application/plugin_permissions.py)
- **执行环境单独选型。** Plugin Runtime 负责长驻插件，Box 负责代码 / 文件工具及 stdio MCP，Skills 是按需注入的指令包。Docker / nsjail / E2B 各有隔离边界；Host 直接用运行时主机进程，不提供会话间主机隔离。[运行时关系](https://github.com/langbot-app/LangBot/blob/4ba0a77574d0e1d899df836e1af007112eb908c7/docs/zh/usage/sandbox/runtime-relationships.mdx)

## 价值

把多平台接入、知识检索、扩展安装和运行记录放在一处，减少重复写聊天适配器的工作。可以先从只读知识问答开始，逐步开放工作流和工具。生产价值仍要以目标渠道的答复正确率、跨群隔离、失败恢复、人审时间和实际模型账单来衡量；“生产级”是上游定位，本轮没有压测或业务验收。

## 风险边界

- **部分界面安装会自动确认。** API Key / lbctl 不能新增插件授权，但初始化向导勾选自动授权、在 Agent / 聊天 / 知识库表单直接安装，以及迁移等成员路径可能自动确认声明权限。无权限声明的兼容插件涉及固定 16 项旧能力；已有安装迁移会保留已确认状态。授权属于安装，批准人离开后仍可能有效，必须审计实际 grants。插件的全局 API 能力授权也不等于所有进程 I/O 都被 OS sandbox 拦截。
- **群聊触发不只看 @。** v4.12.1 明确允许群里未 @ 时运行已注册命令；“只在被 @ 时回复”需要一并核命令 / 事件路由、定时及插件主动消息，不能只测试一条普通聊天。
- **Compose 有宿主权限。** `--profile all` 会启动 Box，示例挂载 Docker socket；Core 暴露 5300 和平台回调端口，Runtime 还有 5401 / 8766 映射。示例两端控制令牌默认可空，不能把本地测试配置直接当作公网部署。Box 的容器管理权限、网络出口、挂载与工作区 API key 应分别收敛。
- **历史 stdio staging 问题须迁移。** [CVE-2026-144586 原始记录](https://cveawg.mitre.org/api/cve/CVE-2026-144586)把受影响版本列为至 4.11.9：旧共享工作区路径可被 sandbox 中的符号链接引导，导致宿主服务权限下的文件覆盖 / 删除。CNA 的 CVSS 3.1 为 8.2，4.0 为 7.2，是不同版本评分。正式 4.12.1 的 [loader](https://github.com/langbot-app/LangBot/blob/4ba0a77574d0e1d899df836e1af007112eb908c7/src/langbot/pkg/provider/tools/loaders/mcp_stdio.py)已明确拒绝旧 `box.host_path`，使用 Box 托管进程；本轮只核这一代码路径，未复现漏洞或证明其他配置均安全。
- **升级不是只换镜像。** 4.12.1 增加迁移 0067，把聊天的 remove-think 合并到 Runner 配置；发行说明要求先备份 `data/`，PostgreSQL 部署也要备份数据库，降级用备份恢复。[迁移实现](https://github.com/langbot-app/LangBot/blob/4ba0a77574d0e1d899df836e1af007112eb908c7/src/langbot/pkg/persistence/alembic/versions/0067_remove_think_runner_only.py)
- **附件、记录与云端出口。** 4.12.1 工作区助手支持文件 / 图片；当前[主线助手文档](https://github.com/langbot-app/LangBot/blob/659cd08b446424514281b3f3ddd4cc6417a11c81/docs/zh/usage/workspace-assistant.mdx)说明提取内容随消息交模型并保留对话和操作记录，该独立页面在正式 tag 下 404，不能把主线全部限制数值直接归给发行版。IM、模型、Cloud、插件和监控分别核内容与保留范围。

## 补充建议

固定 Core / SDK / 镜像，建立一套测试工作区：核 API key 跨工作区拒绝、Viewer / Operator / Developer 的读写边界、成员自动确认与兼容插件迁移、撤权后工具调用、未 @ 命令与主动发送、Box 停机和消息重试。先备份再在副本上走升级 / 回滚；模型成本、外部工具副作用和真实消息去重另列验收。本轮仅核元数据、8170 项非截断主线 tree 和指定 tag / 主线文件，没有安装、接账号、发消息或调用模型。

## 参考资料

- [v4.12.1 发行说明](https://github.com/langbot-app/LangBot/releases/tag/v4.12.1)、[正式版与本轮主线比较](https://github.com/langbot-app/LangBot/compare/4ba0a77574d0e1d899df836e1af007112eb908c7...659cd08b446424514281b3f3ddd4cc6417a11c81)
- [角色权限实现](https://github.com/langbot-app/LangBot/blob/4ba0a77574d0e1d899df836e1af007112eb908c7/src/langbot/pkg/api/authz.py)、[官网](https://langbot.app/)；其余固定源码和原始公告见各节。
