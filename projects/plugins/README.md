<!-- markdownlint-disable MD013 -->

# plugins（cursor/plugins）

> 2026-12-04 静态更新；归类：Agent 框架与技能生态。ID `1140229822`；main `4d765844c6c93c170ea776e338068c78f9d56030`，12-03 UTC。综合 daily **+287**；累计 **21,357 stars / 2,532 forks / 748 open issues**，含 PR。未安装、登录或执行插件。

## 定位

Cursor 官方维护的多插件目录、manifest schema 与示例集合，覆盖开发流程、规则、skills、hooks 和远程 MCP。固定 marketplace 有 **165 个条目**，这是目录数，不是已安装、兼容或已安全验收数量。发行列表为空，不给集合虚构统一稳定版本。API 未识别统一许可；根 README 声明 MIT，具体插件还应核对目录 LICENSE。[仓库](https://github.com/cursor/plugins)、[API](https://api.github.com/repos/cursor/plugins)、[固定目录](https://raw.githubusercontent.com/cursor/plugins/4d765844c6c93c170ea776e338068c78f9d56030/.cursor-plugin/marketplace.json)

## 用法

在 **Cursor Settings → Plugins** 搜索所需插件，安装后按服务要求授权。以最新合入的 Publer 为例，也可用聊天命令 `/add-plugin publer`；manifest 标记插件 **1.0.0**、最低 Cursor **3.13.0**。它需要 Publer Business 或 Enterprise 账户，代码的 MIT 声明不代表服务免费。[Publer 指南](https://raw.githubusercontent.com/cursor/plugins/4d765844c6c93c170ea776e338068c78f9d56030/third_party/publer/README.md)、[manifest](https://raw.githubusercontent.com/cursor/plugins/4d765844c6c93c170ea776e338068c78f9d56030/third_party/publer/.cursor-plugin/plugin.json)

开发时建立 `.cursor-plugin/plugin.json`，按需添加 skills、rules、agents、commands、hooks 和 MCP 配置，再把相对目录登记到 marketplace。官方 scaffold skill 默认写入 `~/.cursor/plugins/local/<plugin-name>/`；这是上游开发说明，本轮没有修改用户配置。[scaffold](https://raw.githubusercontent.com/cursor/plugins/4d765844c6c93c170ea776e338068c78f9d56030/create-plugin/skills/create-plugin-scaffold/SKILL.md)

## 原理

marketplace 负责发现，单插件 manifest 声明元数据、组件路径和客户端要求，宿主再加载具体组件。当前 schema 必需字段只有 `name`；格式通过不证明内容可信、路径可用或权限合适。[schema](https://raw.githubusercontent.com/cursor/plugins/4d765844c6c93c170ea776e338068c78f9d56030/schemas/plugin.schema.json)

Publer 示例指向 `https://mcp.publer.com`，使用 OAuth / PKCE，访问权跟随用户的 workspace 角色。`placement: server` 的文档说明涉及 Grok Bot 托管连接路径，不据此推定所有 Cursor 客户端都在同一位置执行。远端工具清单可以独立于仓库变化。[MCP 配置](https://raw.githubusercontent.com/cursor/plugins/4d765844c6c93c170ea776e338068c78f9d56030/third_party/publer/mcp.json)

## 价值

- 将工作流与工具连接封成可分发目录，便于团队统一审查、安装和维护。
- schema、manifest 和真实示例可对照，减少猜测配置格式的成本。
- 接入前可按读写能力盘点业务副作用；收益仍需目标工作流验证。

## 风险边界

- **入目录与强制审批分别核。** Publer 文档要求 Agent 在发布前获取明确确认；本轮没有验证客户端是否每次强制拦截。`when: now`、发布草稿及排程会产生真实社媒内容。
- **预览与永久删除分开。** 文档区分 `delete_*` 预览和 `confirm_delete_*` 实删；角色、账号、媒体与时间均需核对，不能因默认草稿就认定整套服务只读。[工具与限制](https://raw.githubusercontent.com/cursor/plugins/4d765844c6c93c170ea776e338068c78f9d56030/third_party/publer/README.md)
- **兼容与授权有生命周期。** Publer 文档称不发 refresh token，到期可能重新登录；交互卡片、回调 URI 与宿主版本需实际测试。
- hooks、脚本和其他插件可能读写本地文件或连接外部服务。目录与 MIT 声明不构成整套插件的隔离证明。

## 补充建议

先选一个插件，在测试工作区核对 manifest、文件、远端域名和角色；以指南建议的只读 `get_publer_user` 做接通检查，再验证草稿、批准、发布及撤销授权。团队分发记录插件版本、源码 SHA、宿主版本、远端 schema 与可接受的写入范围。

本轮读取完整非截断 tree（3,299 项）及指定文件，没有逐项审计 165 个插件或连接 Publer。

## 参考资料

- [固定 README](https://raw.githubusercontent.com/cursor/plugins/4d765844c6c93c170ea776e338068c78f9d56030/README.md)
- [Publer 合入提交](https://github.com/cursor/plugins/commit/4d765844c6c93c170ea776e338068c78f9d56030)
- [Cursor Marketplace](https://cursor.com/marketplace)
- [发行列表](https://github.com/cursor/plugins/releases)
- [官方综合 daily](https://github.com/trending?since=daily)
