<!-- markdownlint-disable MD013 -->

# Gui：指着页面，让已有编码 Agent 修改真实源码

## 定位

[brijr/gui](https://github.com/brijr/gui) 是 macOS、Windows、Linux 上的界面设计工作台：运行或连接开发服务器，显示应用预览，把用户选中的元素 / 区域交给编码 Agent 修改。它复用用户自己的模型账号和 CLI，不包含模型。

2026-12-25 快照：repository ID **1403794255**，API 累计 **848 stars / 105 forks / 13 open issues**。本轮十个官方 daily 榜未见，接续昨日候选，不沿用昨日 +43。固定 main [9b0ac5b](https://github.com/brijr/gui/commit/9b0ac5be76e2e8b0a99bb921fcc90f3d738e92c5)；完整递归树 1,085 项，仅抽查说明、安全 / 隐私、manifest、权限、MCP 和遥测代码，没有安装或运行。[身份 API](https://api.github.com/repos/brijr/gui)

## 用法

当前是 alpha 产品；最近发布版本 **0.1.0-alpha.52**，发布时间 **2026-12-24 14:53:14 UTC**，tag `2def7f5`。main 领先 4 次提交；本页功能分析针对固定 main，安全与 README 文档相对 tag 有变化，不代替发行包验收。[预发行](https://github.com/brijr/gui/releases/tag/v0.1.0-alpha.52)、[比较](https://github.com/brijr/gui/compare/2def7f52cc21380b0d029e2ea3ddd43393f74ea5...9b0ac5be76e2e8b0a99bb921fcc90f3d738e92c5)

可从官网获取对应平台发行包。上游 macOS 示例，本轮未执行：

```bash
brew install --cask brijr/gui/gui
```

连接已有编码 Agent，在 Open project 中选择小型项目并核对开发服务器命令；也可 New canvas 先比较设计。按 ⌘D 选元素或框选区域，描述目标，检查源码 diff 和预览。Gui 账户只在连接 GitHub 时需要；Agent 的登录与模型费用另计。

源码构建要求 Bun 1.4+ 和平台工具链；安装依赖会执行 postinstall，其中会设置该 checkout 的 Git hooks 路径。官方发行包可自动更新，源码构建不自动更新也不发送使用统计 / 崩溃报告。[固定 README](https://github.com/brijr/gui/blob/9b0ac5be76e2e8b0a99bb921fcc90f3d738e92c5/README.md)、[manifest](https://github.com/brijr/gui/blob/9b0ac5be76e2e8b0a99bb921fcc90f3d738e92c5/package.json)

## 原理

Electron 主进程管理项目、开发服务器、会话和本地工具；预览与 Gui 自身 UI 使用不同的权限和 preload。选择元素时，Agent 获得截图、HTML / 样式及可识别的源文件位置，再通过自身工具修改代码，开发服务器刷新预览。ACP 接入复用已有 CLI 与登录；并非生成一个与项目分离的静态设计稿。[使用指南](https://github.com/brijr/gui/blob/9b0ac5be76e2e8b0a99bb921fcc90f3d738e92c5/docs/using-gui.md)

Undo 在应用数据目录保存每次修改前后的本地副本，不修改项目的 `.git`；它提供文件恢复线索，不能回滚已发出的网络请求、shell 外部动作或业务写入。

内部预览 MCP 和供外部 Agent 使用的 MCP 是不同入口。外部入口默认关闭，开启后为 loopback 服务、使用可轮换 token；可选 Tailscale Serve 将它扩展至 tailnet。固定文档的外部工具 allow-list 不提供 shell、开发服务器控制、打开网站或聊天工具。[安全模型](https://github.com/brijr/gui/blob/9b0ac5be76e2e8b0a99bb921fcc90f3d738e92c5/docs/security.md)

## 价值

- 把“改这个间距 / 区域”直接关联到截图和真实组件，减少文字描述的歧义。
- 将视觉反馈、代码修改和已有 Agent 会话放在一起，适合逐组件迭代。
- 可比较响应式尺寸、画布变体和本地修改历史；成品质量仍需浏览器与人工验收。

## 风险边界

**默认 Auto 范围很宽。** 它对 Agent 发出的权限请求选择一次批准，包含命令、项目外文件、敏感文件和网络请求；一次批准虽不永久改写 Agent 设置，当前操作仍会真实执行。切换 Ask 后，普通项目源码修改仍可自动批准，其余请求才询问。部分 Agent 使用自身权限设置，Gui 不统一接管；两种模式的命令都没有沙箱。[权限说明](https://github.com/brijr/gui/blob/9b0ac5be76e2e8b0a99bb921fcc90f3d738e92c5/docs/security.md)、[权限控制代码](https://github.com/brijr/gui/blob/9b0ac5be76e2e8b0a99bb921fcc90f3d738e92c5/src/main/permission-modes.ts)

**预览隔离与宿主执行权限要分别核。** 浏览器默认拒绝权限、页面结果按不可信上下文处理，并不限制 Agent 的 shell 权限。Tailscale 的可达性也不是所有操作的人工批准；token、tailnet 成员和外部工具范围仍需检查。[MCP 实现](https://github.com/brijr/gui/blob/9b0ac5be76e2e8b0a99bb921fcc90f3d738e92c5/src/main/mcp-server.ts)

**本地项目与遥测是不同的数据流。** 官方构建的 `crashReports` / `shareUsage` 默认 true，可分别关闭。使用统计通过 usegui.com 转至 PostHog，使用随机安装 ID 和固定事件字段；崩溃报告带错误与环境信息并处理用户路径。隐私政策称不发送代码、聊天和预览页面，但 Agent 自身仍向 provider 发提示 / 代码；连接 GitHub 也涉及账户服务与 access token。这里未抓包验证。[默认偏好](https://github.com/brijr/gui/blob/9b0ac5be76e2e8b0a99bb921fcc90f3d738e92c5/src/main/prefs.ts)、[统计代码](https://github.com/brijr/gui/blob/9b0ac5be76e2e8b0a99bb921fcc90f3d738e92c5/src/main/analytics.ts)、[隐私政策](https://usegui.com/privacy)

**平台功能和恢复能力有条件。** iPhone 预览要求 Apple silicon / macOS 14+；语音模式要求 macOS 26+，Android 预览另需 Android Studio / AVD。Vue / Svelte 与部分 Next.js 的精确源码映射仍有缺口。不能从“支持三个桌面系统”推断功能完全对等。

## 补充建议

1. 固定 alpha 版本和 Agent CLI，先切 Ask，使用可回滚项目验证一次选取、修改、拒绝与 Undo。
2. 先核开发服务器命令、配置 / lockfile 修改及外部文件访问，再接入实际项目和账户。
3. 分别选择统计、崩溃报告、更新与外部 MCP；检查退出 / 重启后的 token、历史与恢复。
4. 按目标框架和设备验证源码映射、键盘、响应式、动画与无障碍；模型额度和后台服务费用单独记录。

## 参考资料

- [固定安全文档](https://github.com/brijr/gui/blob/9b0ac5be76e2e8b0a99bb921fcc90f3d738e92c5/docs/security.md)、[崩溃上报](https://github.com/brijr/gui/blob/9b0ac5be76e2e8b0a99bb921fcc90f3d738e92c5/src/main/crash-reports.ts)
- [Apache-2.0 许可](https://github.com/brijr/gui/blob/9b0ac5be76e2e8b0a99bb921fcc90f3d738e92c5/LICENSE)：项目名称 / 标志不在该授权范围内。
- [费用与服务条款](https://usegui.com/terms)、[当日日报](../../daily/2026-12-25/ai-hotspots.md)
