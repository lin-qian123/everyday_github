<!-- markdownlint-disable MD013 -->

# Chrome DevTools MCP

## 定位

Google 的 Chrome DevTools for agents，同时提供 MCP server、`chrome-devtools` CLI 与调试 skills，让编码 Agent 检查真实 Chrome 的页面、网络、控制台、性能、内存和无障碍问题。它把代码修改接到浏览器证据上；一次工具成功或 Lighthouse 分数仍不替代完整用户流程验收。

- 上游：[ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)，ID `1054793726`，Apache-2.0。
- 2026-12-10 07 时段 API 累计 stars / forks / open issues 为 **62,956 / 5,303 / 0**；本轮十个 daily 榜未见它，因昨晚发行及旧指南缺项而刷新，不沿用昨天增星。[API](https://api.github.com/repos/ChromeDevTools/chrome-devtools-mcp)
- 正式版 [1.16.0](https://github.com/ChromeDevTools/chrome-devtools-mcp/releases/tag/chrome-devtools-mcp-v1.16.0) 于 12-09 发布，tag commit `8c6159ed34145b0010343e89996c508dbfbdabec`；主线 `eed66ae3859a5f93dfa2d150001358482dbd7c62` 另列。npm latest 同为 1.16.0，本页按 tag 文档说明。

## 用法

[manifest](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/8c6159ed34145b0010343e89996c508dbfbdabec/package.json)要求 Node `^20.19.0 || ^22.12.0 || >=23`，按 README 选择仍受支持的 Node LTS、当前稳定 Chrome 或 Chrome for Testing；其他 Chromium 浏览器不在官方保证范围。

最小 MCP 配置示例，固定包版本、临时 profile，并关闭两条独立数据出口；首次 npx 会下载执行包，本轮未执行：

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y", "chrome-devtools-mcp@1.16.0",
        "--isolated", "--headless", "--idleTimeout=10m",
        "--no-usage-statistics", "--no-performance-crux"
      ],
      "env": { "CHROME_DEVTOOLS_MCP_NO_UPDATE_CHECKS": "1" }
    }
  }
}
```

先对无敏感测试页取 snapshot，再执行导航、检查控制台 / 网络和截图。连接 MCP 不会立刻启动浏览器，首次需要浏览器的工具才启动。既有 Chrome 可用 browserUrl / wsEndpoint，或 Chrome 144+ 的 autoConnect；后者需开启远程调试，接入会暴露真实会话。[README](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/8c6159ed34145b0010343e89996c508dbfbdabec/README.md)、[既有浏览器接入](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/8c6159ed34145b0010343e89996c508dbfbdabec/docs/advanced-usage.md)

CLI 适合将已验证流程保存为脚本：

```sh
npm install -g chrome-devtools-mcp@1.16.0
chrome-devtools start --workspace=/path/to/test-project --isolated --idleTimeout=10m --no-usage-statistics --no-performance-crux
chrome-devtools list_pages
# 根据实际 pageId 调用导航、截图或检查工具
chrome-devtools stop
```

路径应换成专用测试目录。CLI 默认 headless，未指定 userDataDir 时默认 isolated；MCP 的 isolated 默认为 false。CLI 默认允许任意文件路径，应显式设置 workspace；MCP 没有协商 roots 时默认限制在系统临时目录。这些限制都不构成 OS sandbox。[CLI](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/8c6159ed34145b0010343e89996c508dbfbdabec/docs/cli.md)、[配置](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/8c6159ed34145b0010343e89996c508dbfbdabec/docs/configuration.md)

## 原理

MCP 暴露结构化浏览器工具，Puppeteer / DevTools 通道执行动作。CLI 通过 Unix socket 或 Windows named pipe 复用后台 daemon，浏览器状态跨命令持续；stop 和 idle timeout 管理生命周期。配置依次选择显式 config、plugin data、全局文件中的首个文件，不合并，命令行覆盖文件。watchConfig 只热更新部分选项，浏览器启动 / 连接参数需重启。

1.16.0 默认开启 DevTools comments 工具，支持元素范围 accessibility snapshot，并新增 CLI rpc-timeout。CLI 默认等待 180 秒，工具自身 timeout 不延长 CLI 等待；取消时排队调用不执行，已运行的工具可能继续、结果被丢弃，不能理解为撤销网页副作用。idle 后新 daemon 也不会保留上次 start 的临时 flags。[发行说明](https://github.com/ChromeDevTools/chrome-devtools-mcp/releases/tag/chrome-devtools-mcp-v1.16.0)、[CLI](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/8c6159ed34145b0010343e89996c508dbfbdabec/docs/cli.md)、[配置](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/8c6159ed34145b0010343e89996c508dbfbdabec/docs/configuration.md)

## 价值

同一浏览器能力用于探索式 MCP 调试和确定性 CLI 回归，减少反复让模型寻找同一按钮。网络、source-mapped 控制台、trace 与 heap 能把问题定位推进到可检查证据；skills 应与安装版本一起更新，实际 token / 延迟收益仍按任务测量。

## 风险边界

- 浏览器工具可以读写页面、登录态和 DevTools 数据；临时 profile 只隔离会话存储，不证明没有外部请求或系统权限。
- usage statistics 默认开启，独立于 Chrome 自身指标；CrUX 性能工具可能外发 trace URL；npm 更新检查还有独立开关。关闭其中一项不能推出全流程离线。
- slim 只缩为三个工具，仍包括脚本执行。关闭 javascriptEvaluation 不阻止页面及交互触发的 JS；关闭 fileNavigations 也不是文件系统隔离。
- allowed URL patterns 要求 Chrome 149+，缺省端口、尾点域名、redirect / subresource 与热更新既有 target 都需核；部分正则 / 命名组模式会被拒绝。不能用一条模式推断所有网络面受控。
- 网络 header redaction 默认 false，trace、heap、截图、日志也可能含内容。超时后重试前应检查实际页面状态，避免重复提交。

上述为固定 [README](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/8c6159ed34145b0010343e89996c508dbfbdabec/README.md)、[配置](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/8c6159ed34145b0010343e89996c508dbfbdabec/docs/configuration.md)与 [CLI](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/8c6159ed34145b0010343e89996c508dbfbdabec/docs/cli.md)静态阅读，未安装或连接真实浏览器。

## 补充建议

先在无登录 profile 和测试站点验证路径 / 网络越界拒绝，取消、idle 后状态与 flags 恢复，以及固定 Chrome / viewport / 数据下脚本可重复完成。保留 trace、截图与断言，再验关键登录 / 上传 / 提交流程。固定 npm 版本与 skills 后测并发 session、完整资源消耗和升级迁移。

## 参考资料

- [官方入口](https://developer.chrome.com/docs/devtools/agents)、[固定 README](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/8c6159ed34145b0010343e89996c508dbfbdabec/README.md)、[1.16.0 Release](https://github.com/ChromeDevTools/chrome-devtools-mcp/releases/tag/chrome-devtools-mcp-v1.16.0)
- [npm 元数据](https://registry.npmjs.org/chrome-devtools-mcp/latest)、[配置](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/8c6159ed34145b0010343e89996c508dbfbdabec/docs/configuration.md)、[CLI](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/8c6159ed34145b0010343e89996c508dbfbdabec/docs/cli.md)、[高级接入](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/8c6159ed34145b0010343e89996c508dbfbdabec/docs/advanced-usage.md)
