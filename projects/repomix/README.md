<!-- markdownlint-disable MD013 -->

# Repomix：为模型整理代码上下文与可检查的打包产物

- 更新：2026-12-08；分类：RAG、检索与知识处理。
- 上游：[yamadashy/repomix](https://github.com/yamadashy/repomix)，GitHub ID `828119367`；累计 29,715 stars / 1,682 forks / 184 open issues（含 PR），为本轮 API 快照。
- 版本：最新正式版 / npm `1.19.0`（2026-11-08），tag commit `20cc7837e9a72e646c7dbfeeb20dbf7b6f5ea12d`；主线 `597d8773d6e8dd21203df1da02b9f17b957a4dd9`（12-06）。
- 核查：官方文档、注册表、正式版 MCP / 安全文档 / 指定源码和主线 1,667 项非截断 tree；静态阅读，未安装、打包用户目录、启动 MCP 或调用模型。

## 定位

Repomix 将选定代码文件、目录信息与可选 Git 信息整理成 XML、Markdown、JSON 或纯文本，便于给模型审阅、理解和问答。它还提供 MCP 工具，让客户端按需打包、读取或搜索产物；它自身不是代码执行 Agent，也不保证模型读懂了打包内容。[上游 README](https://github.com/yamadashy/repomix/blob/597d8773d6e8dd21203df1da02b9f17b957a4dd9/README.md)

## 用法

**Node.js >=22.0.0**，以 npm 和正式版 package 要求为准。下列是供人工复现的示例，本轮未执行；先在已审阅的无敏感信息副本中使用，`npx` 会获取并执行 npm 包。

```bash
node --version
npx --yes repomix@1.19.0 --version
cd sample-repo
npx --yes repomix@1.19.0 --include 'src/**,README.md' --output review.xml
```

先核完整输出的文件清单与正文，再考虑 `--compress`；压缩会省略实现细节，不能替代完整源码审查。`--include` 指定内容不应被误认为隐藏了全部目录名；目录结构、Git diff / log 和其他选项也要独立核对。

如需 MCP，为不完全可信的目录使用应用提供的目录限制：

```bash
npx --yes repomix@1.19.0 --mcp --sandbox .
```

此时工具参数使用相对 sandbox 根目录的路径；服务器只注册受限工具，并跳过本地及全局配置。`--sandbox` 仅作用于 MCP，普通 CLI 命令不能靠加这个参数获得同样的限制。[正式版 MCP 文档](https://github.com/yamadashy/repomix/blob/20cc7837e9a72e646c7dbfeeb20dbf7b6f5ea12d/website/client/src/en/guide/mcp-server.md)

## 原理

| 环节 | 处理 | 要验证的内容 |
| --- | --- | --- |
| 选择文件 | include / ignore、Git 规则和配置决定范围。 | 匹配到什么、漏了什么，不能凭 glob 外观猜测。 |
| 读取与检查 | 排除二进制正文，使用 Secretlint 识别部分已知凭据格式。 | 密钥扫描是启发式检查，不识别全部敏感业务数据。 |
| 转换与输出 | 可选去注释 / Tree-sitter 压缩、结构化封装与 token 统计。 | 转换可能损失语义；计数依 tokenizer，并不代表任意模型的实际计费。 |
| MCP 访问 | 客户端打包后用 output ID 分段读取或搜索。 | 客户端拿到的内容及其模型 / 日志出口仍需独立治理。 |

v1.19.0 引入 MCP SDK v2、进度与取消，修复多个语言的压缩结果以及 ignore 匹配；升级后的输出差异应经过人工或任务级回归。[正式发行说明](https://github.com/yamadashy/repomix/releases/tag/v1.19.0)

## 价值

- 将一次给模型的代码上下文落成可检查文件，方便复核输入范围并重复比较回答。
- 用路径选择和分段检索控制上下文，适合阅读陌生仓库或准备局部审查材料。
- 在完整源码与结构摘要之间提供不同粒度，便于按问题决定传递多少上下文。

本轮未验证压缩率、模型质量或总成本；“更少 token”仍需与任务遗漏率一起看。

## 风险边界

1. **扫描不构成访问边界。** 正式版 `pack_codebase` 强制启用 secret scan，普通 CLI 则仍可遵循关闭扫描的配置；通过扫描不能证明可对外分享。[正式版工具实现](https://github.com/yamadashy/repomix/blob/20cc7837e9a72e646c7dbfeeb20dbf7b6f5ea12d/src/mcp/tools/packCodebaseTool.ts)
2. **配置可以执行代码。** JS / TS 配置、外部 processors 或越目录引用具有额外能力。远程仓库配置默认不加载；显式信任后，记住的批准仅绑定入口配置哈希，不覆盖它导入的文件或调用脚本。非 sandbox 的本地 MCP 打包会信任目标目录配置。[正式版安全说明](https://github.com/yamadashy/repomix/blob/20cc7837e9a72e646c7dbfeeb20dbf7b6f5ea12d/website/client/src/en/guide/security.md)
3. **sandbox 不是 OS 隔离。** 它限制工具路径、配置加载和可用工具，默认非 sandbox MCP 则能访问宿主用户可读目录。即使工具标注只读，打包仍会产生临时输出；跨不可信用户托管需要额外的进程、用户和网络隔离。
4. **远程路径不等于选择子目录。** v1.19.0 对 remote URL 中被忽略的子路径给出告警；需要显式 `--include`。URL 中的分支、commit 和实际打包范围分别核对，不能只看浏览器地址。[v1.19.0](https://github.com/yamadashy/repomix/releases/tag/v1.19.0)
5. **工具许可不覆盖输入。** 根代码 MIT；打包文件、专有代码、第三方依赖和发送目标各有许可 / 保密要求。在线网页、浏览器版、CLI 与 MCP 是不同入口，不能互换隐私结论。[LICENSE](https://github.com/yamadashy/repomix/blob/20cc7837e9a72e646c7dbfeeb20dbf7b6f5ea12d/LICENSE)

## 补充建议

- 先显式列允许路径，检查生成的目录树和全文，再批准发给模型；敏感文件从源选择中排除。
- 用合成 fixture 检查 ignore、已知 / 未知凭据、二进制名称、越目录引用、symlink 和配置执行边界，避免在用户主目录做试验。
- 比较完整 / 压缩输入的同一组任务，既记 token 数，也记引用、答案正确率和被省略的实现细节。
- MCP 升级后验证协议协商、进度、取消 / 断连清理、output ID 生命周期及宿主日志；本轮仅核源码与说明，未验证运行表现。

## 参考资料

- [仓库](https://github.com/yamadashy/repomix)、[API 元数据](https://api.github.com/repos/yamadashy/repomix)、[v1.19.0](https://github.com/yamadashy/repomix/releases/tag/v1.19.0)。
- [npm 元数据](https://registry.npmjs.org/repomix/latest)和[正式版 package.json](https://github.com/yamadashy/repomix/blob/20cc7837e9a72e646c7dbfeeb20dbf7b6f5ea12d/package.json)。
- [官网](https://repomix.com/)、[安全指南](https://repomix.com/guide/security)、[MCP 指南](https://repomix.com/guide/mcp-server)。
