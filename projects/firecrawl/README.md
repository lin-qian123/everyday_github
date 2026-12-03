<!-- markdownlint-disable MD013 -->

# firecrawl（firecrawl/firecrawl）

> 2026-12-04 静态更新；归类：RAG、检索与知识处理。ID `787076358`；综合 daily **+969**；累计 **216,210 stars / 11,534 forks / 879 open issues**，含 PR。未安装运行、抓取业务数据、登录或调用收费服务。

## 定位

面向 Agent 的网页与数据接入基础设施，当前分三条路径：Rust 单二进制 **Firecrawl Local**、托管 **Cloud**，以及 `apps/api` 的完整自托管服务。Cloud 还提供 Alexandria 数据 provider；完整自托管不包含 Alexandria，Local 访问它也需要云端账户。[固定 README](https://raw.githubusercontent.com/firecrawl/firecrawl/dcff96984f9784971f61b99c3e39064e890ed80a/README.md)

本页主线为 `dcff96984f9784971f61b99c3e39064e890ed80a`（12-03 UTC）；最新 GitHub Release 是 **v2.11.0**（06-19），tag commit `ef12eb36b2f3382838dfe0a0c1a5add3d5df7fe5`。Local manifest 为 **0.1.1**，走 crates.io 独立发布流程；本轮[注册表 API](https://crates.io/api/v1/crates/firecrawl-local)复查为 HTTP 403 / 空正文，未确认发布状态或校验 crate 内容，不能把当前 Local / Alexandria 全部归入六月 Release。[API](https://api.github.com/repos/firecrawl/firecrawl)、[Release](https://github.com/firecrawl/firecrawl/releases/tag/v2.11.0)、[Local manifest](https://raw.githubusercontent.com/firecrawl/firecrawl/dcff96984f9784971f61b99c3e39064e890ed80a/apps/local/Cargo.toml)

## 用法

Local 官方安装入口为 `cargo install firecrawl-local`，需要 Rust 与 C 编译器；JavaScript 页面还需 Chrome / Chromium。若按本页复现，应记录 SHA 并从固定 checkout 构建，滚动安装命令未锁版本。以下是安装后的示例，本轮未执行：

```bash
# 禁止 Firecrawl Cloud 回退；仍会访问目标网站
FIRECRAWL_CLOUD=off firecrawl-local scrape https://example.com --markdown

# 预览给一个 Agent 的 MCP 配置修改
firecrawl-local init --dry-run --agent cursor
```

`init` 默认发现并修改多个 Agent 的配置，虽然会备份，仍应先看 dry-run。MCP 依赖 Node.js 22+，通过 `npx` 运行 `firecrawl-mcp`；本地二进制不是全部依赖。[Local 指南](https://raw.githubusercontent.com/firecrawl/firecrawl/dcff96984f9784971f61b99c3e39064e890ed80a/apps/local/README.md)

需要兼容 v2 SDK 时，启动 `firecrawl-local serve` 并把 SDK 的 `api_url` 指向 `http://localhost:3002`。Cloud 使用托管 API，完整自托管则按固定版本 Compose 另行部署；三者鉴权、持久化、格式与能力分别验收。[自托管说明](https://raw.githubusercontent.com/firecrawl/firecrawl/dcff96984f9784971f61b99c3e39064e890ed80a/SELF_HOST.md)

## 原理

Local 共享 `firecrawl-core` 清洗代码，以本地 HTTP / 浏览器取得页面，解析成 Markdown、HTML 和链接，PDF / Office 也可本地解析。Cloud 额外提供索引搜索、结构化提取、Interact、Agent 等。Alexandria 负责发现 provider、检查输入与报价、调用源服务；其“来源数量”不等于本地下载的数据集或已独立验证的知识。[能力表](https://raw.githubusercontent.com/firecrawl/firecrawl/dcff96984f9784971f61b99c3e39064e890ed80a/README.md)

Local 默认 `FIRECRAWL_CLOUD=auto`，搜索及受阻页面可转云端；回退结果标记 `source: firecrawl-cloud`，云调用带随机 install ID 与工具来源。`search` 仅允许搜索出云，`off` 关闭交接，未知值按 off；登录命令自身仍访问云端。源码定义了这些模式，本轮未抓包验证全部路径。[cloud.rs](https://raw.githubusercontent.com/firecrawl/firecrawl/dcff96984f9784971f61b99c3e39064e890ed80a/apps/local/src/cloud.rs)

## 价值

- 相同 v2 API / SDK 承接本地试用与云端扩容，减少接入改写。
- Local 适合轻量网页与站点内容采集；完整自托管适合需要队列、workers 和基础设施控制的团队。
- Alexandria 提供结构化源服务的发现与计费入口；覆盖、许可、质量与费用按 provider 判断。

## 风险边界

- **本地处理与不出云分别核。** 默认回退、搜索、登录和 MCP 子进程各有路径。`off` 禁止 Firecrawl Cloud 交接，不禁止访问网页或安装 npm 依赖。[Local 数据流](https://raw.githubusercontent.com/firecrawl/firecrawl/dcff96984f9784971f61b99c3e39064e890ed80a/apps/local/README.md)
- **CLI / MCP 与 serve 默认权限不同。** 文档说明 CLI / MCP 可访问内网；不可信网页场景的 MCP 可用 `--public-only` 收紧。serve 默认 loopback、拒绝私网目标，非 loopback 绑定要求 token，源码亦有该检查；未做绕过或 SSRF 实验。[serve.rs](https://raw.githubusercontent.com/firecrawl/firecrawl/dcff96984f9784971f61b99c3e39064e890ed80a/apps/local/src/serve.rs)
- **任务与数据持久性不同。** Local crawl / batch 作业在内存里，服务停止会丢失作业状态。自托管文档明确默认 API 无鉴权，根 Compose 未为 NuQ PostgreSQL、Redis、RabbitMQ 配持久卷；生产部署需自行完成鉴权和恢复设计。[固定说明](https://raw.githubusercontent.com/firecrawl/firecrawl/dcff96984f9784971f61b99c3e39064e890ed80a/SELF_HOST.md)
- **宣传基准需要条件。** X 作者称百页 550 ms、快 20× / 内存少 9×，另一帖称文件解析低于 5 ms；本轮未重跑，解析时间不当作完整网络、OCR 或任务耗时。
- 主项目及 Local 声明 AGPL-3.0，SDK / 部分 UI 为 MIT；网页权限、robots、内容再利用及 provider 条款另核。Interact 还可执行真实页面操作。[许可说明](https://raw.githubusercontent.com/firecrawl/firecrawl/dcff96984f9784971f61b99c3e39064e890ed80a/README.md)

## 补充建议

用自有或明确授权的静态页、JavaScript 页和文档做小样本，记录 SHA、浏览器、格式、出云模式、端到端耗时与正确性。分别查正文缺失、表格、页序、引用、重试和费用；对比时保持样本、缓存、并发和质量要求一致。受限资料先核服务数据保留条款，不能把 X 用户疑问当作已发生的数据滥用。

本轮完整非截断 tree（1,809 项）只用于核结构，指定文件为抽查；没有全仓审计、性能或部署验收。

## 参考资料

- [官网](https://www.firecrawl.dev/) / [官方文档](https://docs.firecrawl.dev/)
- [Local 爬取原帖](https://x.com/firecrawl/status/2128169597937266930) / [文件解析原帖](https://x.com/firecrawl/status/2128537034008461805)
- [官方综合 daily](https://github.com/trending?since=daily)
