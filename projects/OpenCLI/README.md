<!-- markdownlint-disable MD013 -->

# OpenCLI：把网站操作变成可复用命令

- 更新：2026-12-08；分类：前端、UI 与 Agent 交互层。
- 上游：[jackwener/OpenCLI](https://github.com/jackwener/OpenCLI)，GitHub ID `1181982220`；累计 32,160 stars / 3,186 forks / 362 open issues（含 PR），为本轮 API 快照。
- 版本：最新正式版 / npm `2.0.3`（2026-11-07），正式 tag commit `9bc5f5ca132ec4d4e48d7ee517d4303bf159e8e8`；配套扩展 `1.0.27`。主线 `98c19c700fcd811027515a0d026f9083f6800322`（12-07），不能只看未变的 package version 判断发行内容。
- 核查：官方资料、注册表、正式版配置与文档、主线 2,621 项非截断 tree；指定文件静态阅读，未安装、连接浏览器或执行网站动作。

## 定位

OpenCLI 提供两层接口：一层是适用于不同网站的 `browser` 浏览器操作，另一层是已编写好的站点 adapter，将搜索、读取、发布等动作包装成参数化命令。Agent 可调用相同接口，也可通过配套 skill 辅助编写 adapter；CLI 本身不要求内置 LLM 推理。[上游说明](https://github.com/jackwener/OpenCLI/blob/98c19c700fcd811027515a0d026f9083f6800322/README.md)

“任何网站”是扩展目标；现成 adapter 的覆盖、目标站点登录和页面变化仍决定具体命令是否可用。

## 用法

npm 安装要求 **Node.js >=20.18.1**。以下是供人工试用的命令，本轮未执行；先在独立测试环境查看能力，公开 Hacker News 接口不需要浏览器登录。

```bash
node --version
npm install -g @jackwener/opencli@2.0.3
opencli --version
opencli list
opencli hackernews top --limit 5
```

需要浏览器时，再安装并核对配套 Browser Bridge 扩展，运行 `opencli doctor`。连接的是所选 Chrome / Chromium profile 的真实会话；多 profile 应先用 `opencli profile list` 确认对象。桌面 OpenCLIApp 是另一种分发入口，本页没有核其独立制品版本。

```bash
opencli doctor
opencli browser --session review open https://example.com
opencli browser --session review state
opencli browser --session review close
```

先以公开页面验证选页、读取和清理，再考虑测试账号；参数以固定版本 `--help` 为准。不要为了排查关闭标签页失败而重做已完成的发布或发送动作。[正式版 Browser Bridge 文档](https://github.com/jackwener/OpenCLI/blob/9bc5f5ca132ec4d4e48d7ee517d4303bf159e8e8/docs/guide/browser-bridge.md)

## 原理

| 层次 | 工作方式 | 要分清的边界 |
| --- | --- | --- |
| CLI / adapter | 解析参数，用公开 API、页面交互或登录态调用完成站点任务。 | 结构化返回值不保证远端业务成功或数据完整。 |
| 本地 daemon / 扩展 | 本地 WebSocket 转发指令，扩展在浏览器页面上下文中执行操作。 | daemon 自动启动且持续存活；本地转发仍能触发远端网站动作。 |
| session / tab | 命名 session 和目标 ID 路由连续操作。 | session 分开管理标签页，不构成账号或操作系统权限隔离。 |

浏览器 snapshot / network 检查可辅助编写 adapter；静态分析发现的候选 API 并未被实际调用，也不表示完整覆盖网站。原生输入的页面可见性检查仅是动作前置条件。[桥接机制与发现限制](https://github.com/jackwener/OpenCLI/blob/9bc5f5ca132ec4d4e48d7ee517d4303bf159e8e8/docs/guide/browser-bridge.md)

## 价值

- 把重复网站读取整理成可追踪的命令与输出，减少每次从页面重新探索的成本。
- 同时保留通用浏览器操作与站点 adapter，便于先探索、再固化重复任务。
- 无须在每次普通命令中加入模型推理；若由外部 Agent 规划，模型费用和数据出口仍由该 Agent 决定。

这些是接口设计带来的工程用途；本轮没有测量成功率、速度、账号风控概率或长期维护成本。

## 风险边界

1. **真实登录态带来真实权限。** 正式版扩展 manifest 包含 `debugger`、`tabs`、`cookies`、`downloads` 等权限及 `<all_urls>`；命令目录含发布、回复、关注、删除等写动作。文档中的低风险宣传不能替代逐动作授权。[正式版 manifest](https://github.com/jackwener/OpenCLI/blob/9bc5f5ca132ec4d4e48d7ee517d4303bf159e8e8/extension/manifest.json)
2. **版本和页面变化影响正确性。** v2.0.3 修复登录识别、页面解析和交互量未加载时误报零等问题；错误、零结果、部分结果必须分别处理。主线新说明不能自动当作已安装 npm 制品的承诺。[发行说明](https://github.com/jackwener/OpenCLI/releases/tag/v2.0.3)
3. **数据读取后还有出口。** 页面、网络响应、截图或命令输出交给外部 Agent 时，需要另核模型、日志与存储的处理方式；复用会话不证明整个工作流不会外发数据。第三方 adapter 也是需要审阅的可执行代码。
4. **清理与业务结果分开。** owned / bound 标签页生命周期不同；关闭 session 不等于退出网站账号，清理失败也不等于远端写入失败。网络超时后应先核对业务状态，避免重复提交。
5. **许可分层。** 根项目 Apache-2.0 不授予目标网站数据、商标、第三方内容或账号的额外使用权。[LICENSE](https://github.com/jackwener/OpenCLI/blob/9bc5f5ca132ec4d4e48d7ee517d4303bf159e8e8/LICENSE)

## 补充建议

- 固定 CLI / 扩展组合，用专用 profile 和测试账号验证；先列出允许的网站、命令和输出接收方。
- 选一项读取任务，检查分页、登录失效、字段缺失、重复执行和站点改版时的错误；不要只验正常返回。
- 写动作另设人工批准与业务回执核对；记录目标 profile、session、操作 ID 和最终状态。
- 审阅插件 / adapter 与 Agent skill 的更新差异，分别验收浏览器权限、模型出口和制品来源。

## 参考资料

- [上游仓库](https://github.com/jackwener/OpenCLI)与[本轮元数据入口](https://api.github.com/repos/jackwener/OpenCLI)。
- [正式版 v2.0.3](https://github.com/jackwener/OpenCLI/releases/tag/v2.0.3)、[npm 元数据](https://registry.npmjs.org/@jackwener%2fopencli/latest)与[固定 package.json](https://github.com/jackwener/OpenCLI/blob/9bc5f5ca132ec4d4e48d7ee517d4303bf159e8e8/package.json)。
- [官网](https://opencli.info/)；实际安装及能力应与固定版本核对。
