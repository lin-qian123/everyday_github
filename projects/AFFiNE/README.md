<!-- markdownlint-disable MD013 -->

# AFFiNE（toeverything/AFFiNE）

> 上游：[toeverything/AFFiNE](https://github.com/toeverything/AFFiNE) · 分类：办公、商业与行业应用 · 更新：2026-12-03（Asia/Shanghai）。原位替换 4 月旧快照；核根目录、指定文件、Release 与官方文档，未审计全仓、部署、迁移数据或调用 AI。

- 官方综合 daily：**+466 stars**；API 累计 **81,722 stars / 6,131 forks / 682 open issues**（含 PR）。repository ID：`519859998`。
- 默认 **canary**：`5b779b42fa036f7a29fa7913ce8a2ef2c44bb094`（2026-12-01 UTC），root package `0.27.5`；源码 Node **>=22.12.0 <23**、Yarn **4.18.0**。
- 最新稳定 Release **v0.27.4**（08-18，tag commit `b4c8548c09da21b2898443559a5b846f0ccf5dd8`）；另有 **v0.27.5-beta.4**（11-29）和 **v2026.11.30-canary.907**（11-30）预发行。默认分支、稳定版、预发行和滚动文档不能互相替代。

## 定位

AFFiNE 把块文档、无限白板、数据库视图及 AI 辅助放在同一知识工作区，提供网页、桌面和自托管路径。适合团队 wiki、资料整理、可视化规划和内容生产；AI 既可辅助写作，也涉及转录、图像、结构化输出和工作区索引，但能力受 provider、密钥存储位置及部署配置限制。

## 用法

体验可从[官网](https://affine.pro/)或官方客户端开始。自托管按官方 Docker Compose 文档选择**明确版本**，先在测试目录检查 Compose、配置与持久卷；不要以仓库 canary 代码直接代表稳定镜像。

当前官方文档用 `config/config.json` 管理应用设置，例如：

```json
{
  "server": {"externalUrl": "http://localhost:3010"},
  "copilot": {
    "enabled": true,
    "byok": {"enabled": true}
  }
}
```

文件只是启用能力，不包含 provider 密钥。官方 AI 指南要求在 **Workspace Settings → Integrations → AI BYOK** 添加并测试 key；服务端存储便于网页及多设备，桌面本地存储只限该设备。确认目标版本配置后再按其文档重建容器。

旧部署升级前备份 Postgres、上传文件、配置与旧 Compose / `.env`；对照目标版本的挂载目录和数据库身份，再在备份副本演练恢复。源码开发环境是 Node / Yarn / Rust 工具链，区别于使用客户端或容器。

## 原理

BlockSuite 承担块与画布编辑；同步使用 CRDT 处理多端操作，README 同时列出 Yjs 与 Rust y-octo 相关上游。桌面、本地存储、服务端数据库、实时同步和 AI provider 是不同层。当前官方 Compose 包含 AFFiNE、启动迁移任务、Redis 与带 pgvector 的 Postgres，并分别挂载数据库、上传文件和配置。

11-27 官方 X 宣传 y-octo 文本编辑 / 内存 / 轨迹重放加速，回复又称细节随新版本推出；该宣传不能直接归属于 8 月稳定版，也不能代表所有平台、文档规模或完整用户工作流的测量结果。

## 价值

同一份知识可在文档和白板间组织，适合把阅读、梳理和规划连起来；本地工作与自托管提供更多数据管理选择。BYOK 能按工作区选择模型来源，但仍需分别管理供应商费用、内容出口和索引生命周期，不能只根据“local-first”判断全部 AI 在离线设备运行。

## 风险边界

- **版本兼容与迁移。** v0.27.4 发行说明称 0.27 客户端要求服务端 >=0.27，0.27 服务端要求客户端 >=0.26。官方升级文档指出 Compose 目录和数据库连接曾改变；直接换文件可能接到空数据库或无法认证，`trust` 不迁移数据、不改已有目录的认证。
- **启动具有副作用。** 当前 Compose 用浮动 `stable` 镜像并自动执行 predeploy / 迁移，Postgres 使用 `POSTGRES_HOST_AUTH_METHOD=trust` 且未向宿主发布数据库端口；容器内可达范围仍须按实际网络核对。固定镜像与恢复能力应在升级前确认。
- **许可分层。** 根 LICENSE 将 `packages/backend`、`packages/common/native` 指向后端许可证，其余适用 MIT；后端文本为 EE 条款，并对随 CE 分发 / 客户端部分另规定 MPL-2.0。README 的“CE MIT”简写不足以概括全部源码，API `NOASSERTION` 也不等于无许可。
- **AI 范围不同。** 当前指南的转录及工作区索引要求服务端 Gemini BYOK 或可用的 AI plan fallback；结构化输出和写作支持的 provider 也不同。BYOK 仍是对 provider 的真实请求，不能把自托管当作自动离线。
- **宣传与反馈。** X 上一名用户批评卡顿和 bug，另一名询问为何不用 Loro；缺平台、版本、样本和重现步骤，既不能证明普遍性能退化，也不能被“最高加速”数字消除。

## 补充建议

先用非敏感知识库验文档 / 白板往返、导入导出、多端冲突、附件、权限与备份恢复，再启用指定 AI 能力。固定客户端、服务端、镜像 digest、配置和 provider；自定义 endpoint 按管理员信任范围开放，官方文档建议保持私网 endpoint 关闭。性能评价分文本编辑、内存峰值、同步重放和完整任务，记录相同硬件 / 数据及失败率；本轮没有复现这些指标。

## 参考资料

- [仓库 API](https://api.github.com/repos/toeverything/AFFiNE)、[固定 README](https://raw.githubusercontent.com/toeverything/AFFiNE/5b779b42fa036f7a29fa7913ce8a2ef2c44bb094/README.md)、[源码环境](https://raw.githubusercontent.com/toeverything/AFFiNE/5b779b42fa036f7a29fa7913ce8a2ef2c44bb094/package.json)。
- [v0.27.4 稳定发行](https://github.com/toeverything/AFFiNE/releases/tag/v0.27.4)、[发行列表与预发行](https://github.com/toeverything/AFFiNE/releases)。
- [当前 Compose 样本](https://raw.githubusercontent.com/toeverything/AFFiNE/5b779b42fa036f7a29fa7913ce8a2ef2c44bb094/.docker/selfhost/compose.yml)、[配置](https://docs.affine.pro/self-host-affine/install/configuration)、[升级与旧目录](https://docs.affine.pro/self-host-affine/install/upgrade)、[AI BYOK 能力表](https://docs.affine.pro/self-host-affine/administer/ai)。文档本轮经 Web 可读，原生 HTTP 403，不将滚动指南强行回填到所有旧版本。
- [根 LICENSE](https://raw.githubusercontent.com/toeverything/AFFiNE/5b779b42fa036f7a29fa7913ce8a2ef2c44bb094/LICENSE)、[后端 EE / CE 许可文本](https://raw.githubusercontent.com/toeverything/AFFiNE/5b779b42fa036f7a29fa7913ce8a2ef2c44bb094/packages/backend/server/LICENSE)。
- [11-27 y-octo 宣传原帖](https://x.com/AFFiNEOfficial/status/2126192688798273706)、[同日版本说明回复](https://x.com/AFFiNEOfficial/status/2126196382658871742)、[11-29 星标里程碑及有限回复](https://x.com/AFFiNEOfficial/status/2126955775784587685)。
