<!-- markdownlint-disable MD013 -->

# mcp-server-guide：连接 Figma 设计上下文与 Agent 工作流

- 上游：[figma/mcp-server-guide](https://github.com/figma/mcp-server-guide)，repository ID `1032420465`；分类：前端、UI 与 Agent 交互层。
- 核查：2026-12-06（Asia/Shanghai）；综合 / Python daily **+36**，API 累计 **2,382 stars / 303 forks / 18 open issues**，后者含 PR。
- 版本：main `32148902b8b40873145127839ed5bd8df8d48e4f`，2026-12-03 UTC；无 GitHub Releases。plugin / Gemini extension manifest 为 **2.2.257**；MCP 配置里的 bundle header 为 `figma_prod@2_2_211`，是另一个字段，不能据此判定服务版本或缺陷。
- 证据：完整 324 项非截断 tree、固定 README / manifest / skill 与官方开发文档抽查。未安装插件、授权账户、调用 Figma 工具、读取用户文件或改动画布。

## 定位

这是 Figma 官方的 **MCP 接入指南、客户端配置与 Agent skills 仓库**，提供设计转代码、Code Connect、设计系统规则等工作流。它连接官方远程服务；不能将仓库克隆理解为获得可离线自托管的同等 server。[固定 README](https://raw.githubusercontent.com/figma/mcp-server-guide/32148902b8b40873145127839ed5bd8df8d48e4f/README.md)

它适合希望让编码 Agent 使用 Figma 的布局、变量、组件和视觉参考的团队。本仓既有 `figma-console-mcp` 是不同 owner 的工具，不能用来替代此项目身份或权限说明。

## 用法

1. 先查 [官方远程接入说明](https://developers.figma.com/docs/figma-mcp-server/remote-server-installation/)，确认客户端在支持目录内，以及组织允许相应插件 / OAuth。当前文档明确限制为列入目录的客户端；README 中较宽泛的“支持 Streamable HTTP 即可”不足以保证新客户端接入。
2. 优先采用客户端对应的 Figma 插件。手动添加远程 server 只添加连接，不自动安装 skills；两者需分开核对。
3. 用测试文件中一个明确 frame / layer 的链接开始，给出目标框架、已有组件路径、变量和布局要求。
4. 获取节点上下文与截图，把生成结构转换为项目约定的代码；复用组件后检查视觉、响应式、交互与无障碍。

通用配置形状如下，实际字段以客户端文档为准；首次连接还需用户完成 Figma 授权：

```json
{
  "mcpServers": {
    "figma": {
      "url": "https://mcp.figma.com/mcp"
    }
  }
}
```

该示例来自官方指南，本轮未写入本机配置。远程 server 不要求 Figma 桌面应用；桌面 server 属于另一路设置，不能混用端点、登录要求或功能覆盖。

## 原理

Agent 从链接识别 file / node，MCP 返回结构化上下文、变量、资产或截图。`get_design_context` 返回的 React / Tailwind 表达是设计到实现的中间参考；Agent 再按项目技术栈与组件规范改写，而非必须把生成代码原样放进仓库。

Code Connect 关联设计组件与真实代码组件，减少模型猜测。Make 项目上下文还使用 MCP resources，客户端需要支持相应能力；工具可用不自动代表 resources 可用。

当前远程服务还支持 [Write to canvas](https://developers.figma.com/docs/figma-mcp-server/write-to-canvas/)：`use_figma` 可通过 Plugin API 创建或修改真实设计结构。它与读取设计生成代码，以及将运行网页捕获成平面图层的流程不同。仓库中的指导规则 / skills 帮助 Agent 选工具和验收，实际账户权限由服务及文件授权执行。

## 价值

- 将图像之外的组件、变量、布局和节点关系提供给 Agent，方便复用已有设计系统。
- 把设计参考和代码库规范同时带入实现流程，减少手工抄颜色、尺寸和资产。
- 支持在真实画布上迭代与协作，但代码正确、视觉一致和可编辑性仍须分别验收。
- 统一多个客户端的工作流提示；该仓库的增星反映关注度，不能证明接入成功率、开发提速或生成质量。

## 风险边界

1. **指南版本不等于 SaaS 版本。** 无 GitHub Release，manifest 2.2.257、bundle header 与远程工具列表各有口径。官网文档也可能比固定 README 新，应保存本次所用版本和日期。
2. **读写能力与权限分开。** 当前官方写画布说明要求受支持客户端、远程 server、编辑权限及合适套餐；不是所有接入都只读。先在副本或草稿文件验证，避免把生产设计文件当试验对象。
3. **配额与费用分开。** [Rate limits & access](https://developers.figma.com/docs/figma-mcp-server/rate-limits-access/)按 plan / seat 区分读工具限额：View / Collab 为最多 20 次 / 月；Professional / Organization 的 Full / Dev 为最多 200 次 / 日，Enterprise 为最多 600 次 / 日，另有每分钟限制。部分写工具豁免此类限额，但图像、向量或 Make 操作另可能消耗 AI credits；“不计读配额”不能写成“全部免费”。规则可变，以实际账户和最新官方页为准。
4. **上下文与资产有边界。** 大 frame 可能过慢或截断，宜分节点读取并用截图核验。可读取文件内容不表示素材、字体或设计可不受限制复制；模型服务商收到哪些内容还需按具体客户端确认。
5. **开源许可尚未确认。** API license 字段为空，完整 tree 中未见通用 LICENSE；仓库仅对图标指向 Figma Brand Usage Guidelines。公开可读、官方维护和可安装插件都不足以推断全仓 MIT / Apache 或任意再分发许可。

## 补充建议

- 建立小型固定样例：组件实例、变量模式、Auto layout、多断点、长中文文本、交互状态，逐项比对截图与可编辑结构。
- 将资源下载、代码写入、设计文件写入分别作为动作范围记录；只添加 MCP 连接不会自动替业务批准每次修改。
- 对输出先检查实际组件复用、token 对应、语义 / 键盘操作，再评视觉；不能用截图相似代替功能测试。
- 将插件 manifest、服务工具清单、客户端版本和账户 plan / seat 存入项目接入记录；身份错误时先确认实际登录账户。
- 核验代码 / 设计 / 素材许可与使用范围；需要复制仓库内容时先补齐通用授权证据。

## 参考资料

- [上游仓库](https://github.com/figma/mcp-server-guide)、[API 元数据](https://api.github.com/repos/figma/mcp-server-guide)、[固定 README](https://raw.githubusercontent.com/figma/mcp-server-guide/32148902b8b40873145127839ed5bd8df8d48e4f/README.md)。
- [plugin manifest](https://raw.githubusercontent.com/figma/mcp-server-guide/32148902b8b40873145127839ed5bd8df8d48e4f/.claude-plugin/plugin.json)、[Gemini extension](https://raw.githubusercontent.com/figma/mcp-server-guide/32148902b8b40873145127839ed5bd8df8d48e4f/gemini-extension.json)、[MCP 配置](https://raw.githubusercontent.com/figma/mcp-server-guide/32148902b8b40873145127839ed5bd8df8d48e4f/mcp.json)。
- [远程设置与客户端范围](https://developers.figma.com/docs/figma-mcp-server/remote-server-installation/)、[写画布](https://developers.figma.com/docs/figma-mcp-server/write-to-canvas/)、[配额和访问](https://developers.figma.com/docs/figma-mcp-server/rate-limits-access/)。
