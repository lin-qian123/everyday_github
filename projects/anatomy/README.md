<!-- markdownlint-disable MD013 -->

# Anatomy：让 Agent 用交互等距插图解释技术概念

## 定位

[wheresryan22/anatomy](https://github.com/wheresryan22/anatomy) 是 Agent Skill 与绘图库：把机器、仪器或抽象机制转成可交互 SVG、可选 WebGL 图层及实验性 3D，输出可编辑源码。适合文档插图、课堂演示和产品机制说明。

2026-12-24 静态快照：repository ID **1410124849**，main [`1482e84`](https://github.com/wheresryan22/anatomy/commit/1482e8469b0a9e0d8cc18ea2740a01423d29ae80)，累计 **32,866 stars / 2,821 forks / 76 open issues**；JavaScript daily **+244**。正式版仍为 2026-10-12 的 **v1.1.0**（`be2fa9b`），main 领先 **53** 次提交。打印工具是后续主线能力，不能归入正式发行 ZIP。[发行](https://github.com/wheresryan22/anatomy/releases/tag/v1.1.0)、[版本比较](https://github.com/wheresryan22/anatomy/compare/be2fa9b47a7e4b05dec468be9ffc42e830c2101c...1482e8469b0a9e0d8cc18ea2740a01423d29ae80)

## 用法

先决定采用正式版还是包含后续功能的固定主线。上游提供 skills CLI / git / ZIP；以下是项目范围的安装示例，会下载内容并写技能目录，本轮没有执行：

```bash
npx skills@1.12.2 add wheresryan22/anatomy -a codex
```

在 Codex 使用 `$anatomy`，其他兼容 Agent 按其入口使用 `/anatomy`。例如：

```text
$anatomy 解释容量为10的连接池：借用、归还与排队共用同一状态模型。
输出可编辑源码和独立HTML，支持键盘和减少动态效果，并说明模型假设。
```

先从最小示例熟悉构建与浏览器检查；在已审阅的固定源码 checkout 内，文档示例为：

```bash
node examples/dial-indicator/build.mjs
```

构建 / kit 要求 **Node >=20.10**，浏览器检查需 Chrome / Chromium；仅 React 输出额外需 **React >=18**。上述安装器当前要求 **Node >=22.20.0**，不要混淆。所谓 kit 零依赖不包含宿主模型服务、浏览器和安装器。[固定 README](https://github.com/wheresryan22/anatomy/blob/1482e8469b0a9e0d8cc18ea2740a01423d29ae80/README.md)、[安装器元数据](https://registry.npmjs.org/skills/latest)

## 原理

技能将任务组织为：确定概念和真实数值、设计物理隐喻、列零件、建立几何与状态模型、按深度绘制，再验证。数值读数和动画由同一模型驱动，减少演示数值与画面脱节。

`kit/` 提供等距相机、实体、旋转件、管线、材质和 React 组件；WebGL 画布夹在前后 SVG 之间用于光、水或烟等效果。3D 模式会重投影与着色，当前仍标 beta。geometry audit 和 headless Chrome 检查针对穿插、连接、深度排序、页面加载及交互，不证明物理模型或文字事实正确。[技能定义（仅作上游研究材料）](https://github.com/wheresryan22/anatomy/blob/1482e8469b0a9e0d8cc18ea2740a01423d29ae80/SKILL.md)

当前主线另有 `scripts/print.mjs`：从建好的浅色页面冻结姿态，排成 A4 / Letter 海报、技术图或多页说明。SVG 保留矢量，WebGL 层变成 2× PNG；有 PDF 输出不代表整页全矢量。[打印规范](https://github.com/wheresryan22/anatomy/blob/1482e8469b0a9e0d8cc18ea2740a01423d29ae80/references/print.md)

## 价值

- 交付构建脚本、模型与 HTML / React 源码，便于持续改图、翻译和嵌入文档。
- 将因果关系变成可操纵状态，例如资源借还、队列、流量限制；适合解释机制。
- 预览、浏览器检查和打印可复用同一模型，减少几套图各自维护的成本。

## 风险边界

**精致图形不等于科学验证。** 机械隐喻、动画状态与显示数值即使自洽，也可能错误表达概念。README 明确它不是数据图表库，不应替代带来源、坐标、单位与误差的科研图；几何 audit 也不能证明教学内容正确。

**运行环境与成本仍在。** 构建脚本能读写本地文件，浏览器检查会启动 Chrome，权限取决于宿主环境。作者列出的 3D 帧率和 15–20 分钟 orbit audit 是特定示例 / 条件，不是通用承诺；生成工作还消耗宿主模型额度。本轮未构建、查看图像、运行浏览器或复测性能。

**分享会产生公开内容和 GitHub 动作。** 发布文档要求展示计划并获用户确认；脚本 `--submit` 可 fork、提交、推送、开 PR，`--yes` 可跳过终端提问。提交包括图形源码及标题、prompt、作者、模型等元数据；Claude Code 路径还能从当前会话日志推导耗时 / tokens，`--no-session` 可关闭。不要把“只发图形源码”理解为完全不发提示词或会话统计。[发布文档](https://github.com/wheresryan22/anatomy/blob/1482e8469b0a9e0d8cc18ea2740a01423d29ae80/references/publish.md)、[发布脚本](https://github.com/wheresryan22/anatomy/blob/1482e8469b0a9e0d8cc18ea2740a01423d29ae80/scripts/publish.mjs)

仓库代码为 MIT。社区投稿可另选 MIT / CC-BY-4.0，React / Next.js 作品不能直接走该 HTML 投稿流程；画廊的构建限制不自动约束本地生成和宿主 Agent。[固定 LICENSE](https://github.com/wheresryan22/anatomy/blob/1482e8469b0a9e0d8cc18ea2740a01423d29ae80/LICENSE)

## 补充建议

1. 先做一个 Figure 级小图，列出来源、单位、状态和守恒 / 容量约束，用手算状态表核读数；再扩成复杂场景。
2. 固定技能 SHA、Node、浏览器和模型；记录构建时间、tokens 与实际输出，分别保留自动检查和人工内容 / 视觉验收结论。
3. 测键盘、触屏、浅深色、窄屏、WebGL 缺失和 reduced motion；打印时另查字体、分页、矢量 / 位图及数值一致性。
4. 投稿前检查源码与元数据的公开范围、作者权利和实际计划；需要保密的素材先留在本地。

## 参考资料

- [仓库身份 API](https://api.github.com/repos/wheresryan22/anatomy)、[官网](https://skills.wheresryan.sh/anatomy)
- [固定源码树](https://github.com/wheresryan22/anatomy/tree/1482e8469b0a9e0d8cc18ea2740a01423d29ae80)、[正式发行记录](https://github.com/wheresryan22/anatomy/releases)
- [当日日报：榜单与四平台采样](../../daily/2026-12-24/ai-hotspots.md)
