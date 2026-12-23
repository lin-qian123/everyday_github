<!-- markdownlint-disable MD013 -->

# transitions.dev：把 UI 动效变成可复用配方与 Agent 工作流

## 定位

[Jakubantalik/transitions.dev](https://github.com/Jakubantalik/transitions.dev) 提供 CSS / React 动效配方、Agent Skills、代码扫描器和实时调节工具。适合给已有页面补齐展开、退出、加载与状态反馈，也适合让编码 Agent 按统一 motion tokens 工作。

2026-12-24 静态快照：repository ID **1217396442**，main [`b5a62e1`](https://github.com/Jakubantalik/transitions.dev/commit/b5a62e101c4dab56a63be5fd7839378131ebbeb7)，API 累计 **7,891 stars / 369 forks / 20 open issues**；综合 daily 显示 **+495**。发行列表为空。本文抽读文档、许可、manifest、CLI 与 Refine 关键代码，没有安装或运行上游。

## 用法

先在可回滚的开发项目里挑一个交互，下面是上游使用方式示例，本轮未执行：

```bash
# 查看配方；add 会把选定配方写入当前项目
npx transitions-dev list
npx transitions-dev add card-resize
```

动效 CLI 的源码 manifest 为 **0.6.0 / Node >=18**，但 npm 先核 `latest`、再核完整版本表，两次均仅见 **0.3.0**；不能把 main 功能视为实际下载包功能。独立 `transitions-agent` 源码 / npm 为 **0.12.0**，`transitions-refine` 为 **0.3.34**。先记录解析到的包版本和产物，再选用相应文档。[源码 manifest](https://github.com/Jakubantalik/transitions.dev/blob/b5a62e101c4dab56a63be5fd7839378131ebbeb7/cli/package.json)、[npm 版本表](https://registry.npmjs.org/transitions-dev)、[Agent 注册表](https://registry.npmjs.org/transitions-agent/latest)、[Refine 注册表](https://registry.npmjs.org/transitions-refine/latest)

技能入口是 `npx skills add Jakubantalik/transitions.dev`；它会写技能目录，安装范围应显式选择。当前 `skills` 安装器 **1.12.2 要求 Node >=22.20.0**，与动效 CLI 的 Node 要求不同。[安装器元数据](https://registry.npmjs.org/skills/latest)

三条工作流应分别试用：

| 入口 | 产物与外部动作 |
| --- | --- |
| 配方 / Skill | 复制 CSS 或由宿主 Agent 编辑项目；Pro 配方另需登录和方案授权。 |
| `transitions-agent` | 扫描得到 0–100 分和配方建议；`fix` 将受影响源码送托管修复服务，展示 diff 后应用；`--pr` 可建分支、提交、推送和开 PR。 |
| Refine `live` | 注入页面脚本、写入 `.agents/skills/`、启动 relay，并可自动选宿主 Agent CLI；预览覆盖与 Accept 写源码是不同步骤，结束需 stop / 清理注入。 |

## 原理

配方用 CSS 自定义属性表达时长、距离和 easing，以语义类隔离组件，并包含 `prefers-reduced-motion` 处理。构建器从展示页提取规则生成技能参考，减少示例与配方脱节；根 README 的十八项描述已有滞后，具体范围应核当前 manifest。[固定 README](https://github.com/Jakubantalik/transitions.dev/blob/b5a62e101c4dab56a63be5fd7839378131ebbeb7/README.md)、[免费配方清单](https://github.com/Jakubantalik/transitions.dev/blob/b5a62e101c4dab56a63be5fd7839378131ebbeb7/cli/free-manifest.json)

扫描器通过组件名、ARIA、类名、样式及 Motion 属性识别状态过渡，再与配方的用途和 token 比较。这个分数表达规则匹配程度，不能直接证明用户体验、帧率或无障碍合规。

Refine 从浏览器收集动效状态，经 relay 建 scan / refine / apply job；有可用 CLI 时可自动调 Agent，无 Agent 时部分建议退回确定性 token 匹配。`--llm` 不是唯一会用模型的入口，还可能安装 Cursor CLI；外部轮询模式与每 job 一次调用的成本也应分开。[扫描器文档](https://github.com/Jakubantalik/transitions.dev/blob/b5a62e101c4dab56a63be5fd7839378131ebbeb7/agent/README.md)、[Refine 文档](https://github.com/Jakubantalik/transitions.dev/blob/b5a62e101c4dab56a63be5fd7839378131ebbeb7/refine/README.md)

## 价值

- 给 Agent 一套具体的交互状态和动效词汇，减少每次凭描述重造 CSS。
- 可把缺失退出动画、过长时长、`transition: all` 和 reduced-motion 缺口变成可审查的整改项。
- Refine 能把参数调整与实际组件联系起来；本地配方、托管修复和自有模型应按数据出口、预算及代码权限分别选型。

## 风险边界

**许可是分组件的。** 工具目录采用 MIT；动效 / 技能采用自定义条款，允许在个人和商业产品中使用，但限制把库本身或实质部分重新打包成竞争动效库。模板 / UI kit 使用及付费功能还有方案、署名与席位条件。API 为 `NOASSERTION`，npm 的 MIT 标记也不能代表整库。[固定 LICENSE](https://github.com/Jakubantalik/transitions.dev/blob/b5a62e101c4dab56a63be5fd7839378131ebbeb7/LICENSE)

**浏览器里点 Accept 不能概括整个进程的权限。** 固定 `agent-resolve.mjs` 为 Claude 组装 `--dangerously-skip-permissions`，Cursor 自动补 `--trust` / `--force`，Codex 使用 `workspace-write`；这些路径控制强度不同。relay 代码是 `server.listen(PORT)`，未显式指定 loopback，JSON 响应允许通配 CORS；日志打印 localhost 不能证明仅监听本机。本轮未做网络攻击面或实际拒绝测试。[CLI 解析](https://github.com/Jakubantalik/transitions.dev/blob/b5a62e101c4dab56a63be5fd7839378131ebbeb7/refine/server/agent-resolve.mjs)、[relay](https://github.com/Jakubantalik/transitions.dev/blob/b5a62e101c4dab56a63be5fd7839378131ebbeb7/refine/server/relay.mjs)

**自动化会产生费用与仓库动作。** Agent README 的 CI 示例启用 auto-fix，需要写权限、许可和允许 Actions 建 PR 的设置；`--yes` 可跳过 CLI 提问。托管修复会上传受影响文件，Refine 会消费所选 provider 的额度。免费扫描、免费修复额度、付费配方与企业自有模型 CI 授权不是同一件事；方案与价格按使用时官方条款核对。

## 补充建议

1. 固定实际 npm 版本、源码 SHA 和安装器；先查 `list` 与一个小组件的实际输出，跟进 0.3 / 0.6 渠道差异。
2. 在最小开发副本中核监听地址、模型调用和写文件范围；分别测试取消、Accept、退出、stop 后技能 / 注入残留与恢复。
3. 用键盘、触屏、reduced motion 和慢设备验收打开 / 关闭全周期；看真实长帧、焦点和状态，不能只比较扫描分数。
4. CI 先评估 score-only，再决定自动修复；发往托管服务的源码、PR 权限和每次修复费用均需可追踪。

## 参考资料

- [仓库与身份 API](https://api.github.com/repos/Jakubantalik/transitions.dev)、[发行列表](https://api.github.com/repos/Jakubantalik/transitions.dev/releases)
- [固定 CLI 实现](https://github.com/Jakubantalik/transitions.dev/blob/b5a62e101c4dab56a63be5fd7839378131ebbeb7/cli/bin/transitions-dev.mjs)、[官网](https://transitions.dev/)
- [当日日报：榜单与四平台采样](../../daily/2026-12-24/ai-hotspots.md)
