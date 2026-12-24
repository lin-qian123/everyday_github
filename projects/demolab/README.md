<!-- markdownlint-disable MD013 -->

# Gemini DemoLab：研究、前端与视觉工作流的技能集合

## 定位

[google-gemini/demolab](https://github.com/google-gemini/demolab) 是 Gemini 团队发布的实验性 Agent Skills 集合，帮助编码助手组织研究、设计前端和生成配套视觉。它提供指令、参考资料与脚本，需要宿主 Agent 和相应模型工具；README 明示它不是 Google 正式支持的产品。

2026-12-25 静态快照：repository ID **1426842914**，固定 main [19edd06](https://github.com/google-gemini/demolab/commit/19edd061dae1c4d792928177b7b8a16f0de8e7b6)；API 累计 **9,346 stars / 588 forks / 7 open issues**，综合 / JavaScript daily 均显示 **+550**，不跨榜相加。根插件版本 **1.3.0**，发行列表为空；完整递归树 37 项，本页只核文档、manifest 与指定脚本，没有安装或启用上游技能。[API](https://api.github.com/repos/google-gemini/demolab)、[插件定义](https://github.com/google-gemini/demolab/blob/19edd061dae1c4d792928177b7b8a16f0de8e7b6/plugin.json)

## 用法

先选一项技能，在能回滚的宿主环境中检查安装范围。以下是上游提供的安装示例，本轮未执行：

```bash
npx skills add google-gemini/demolab --skill deep-research
```

这会调用外部安装器并写入技能目录，不是只读查看。也可按固定 README 使用 Claude Code、Codex、Cursor 或 Antigravity 插件入口；不同宿主支持的工具、模型和登录方式要分别配置。[固定安装文档](https://github.com/google-gemini/demolab/blob/19edd061dae1c4d792928177b7b8a16f0de8e7b6/README.md)

| 技能 | 适合任务 | 需要另行准备 |
| --- | --- | --- |
| deep-research | 多角度调查、原始来源核验、带引用报告 | 搜索 / 页面读取；支持时使用研究子 Agent。 |
| gemini-frontend-design | 页面结构、视觉语言、文案和动效 | 可编辑前端项目及预览 / 验收环境。 |
| nano-banana-parallax | 多层透明图组成的滚动叙事页面 | 图像模型、Node / sharp 图层管线与 Playwright。 |
| research-visuals | 研究图表、示意图和配套插图 | HTML / SVG 渲染；特定图像任务再用图像模型。 |

研究技能在子 Agent 工具不可用时允许直接完成各条搜索轨道，不必把某个宿主专用的子 Agent 名称当成所有平台的硬依赖。模型调用和浏览器安装可能产生费用或下载，安装技能本身不包含这些资源。

## 原理

deep-research 先拆分互不重叠的问题，再给每条轨道限定来源、时间和搜索预算；窄问题控制并发，宽问题通常拆成 3–5 条，慢模型进一步减少。它要求核对一手来源、返回已验证的部分结果，并在停滞时结束该轨道，最后按用户语言合成引用与未解决项。这些都是执行指令，实际遵守程度取决于宿主模型。[研究定义](https://github.com/google-gemini/demolab/blob/19edd061dae1c4d792928177b7b8a16f0de8e7b6/skills/deep-research/SKILL.md)

前端技能把设计方向、信息密度、字体、图像和交互反馈写成可重复使用的指导。视觉技能把定量图表交给 HTML / SVG，把特定场景或透明素材交给图像模型；它要求表格保持原生、纯文字请求不输出图像。Parallax 再将透明素材处理成分层滚动场景，并做浏览器布局 / 对比度检查。[前端定义](https://github.com/google-gemini/demolab/blob/19edd061dae1c4d792928177b7b8a16f0de8e7b6/skills/gemini-frontend-design/SKILL.md)、[视觉定义](https://github.com/google-gemini/demolab/blob/19edd061dae1c4d792928177b7b8a16f0de8e7b6/skills/research-visuals/SKILL.md)、[Parallax 定义](https://github.com/google-gemini/demolab/blob/19edd061dae1c4d792928177b7b8a16f0de8e7b6/skills/nano-banana-parallax/SKILL.md)

## 价值

- 将研究预算、证据核验和未决问题变成具体步骤，便于检查报告是否有可追溯依据。
- 将前端设计经验放进可版本化文件，适合在同一批页面上比较有 / 无技能的效果。
- 研究与视觉分开组织，便于保留可编辑图表、真实数据和生成插图各自的来源。

## 风险边界

**作者评测的分母不同。** README 报告研究输出偏好超过 90%，前端相对无技能 / 第三方技能的偏好为 67% / 75%；这些是作者报告的偏好结果，不是事实准确率或跨模型保证。research-visuals 的 **78/80** 是 40 主题交换顺序后的有向比较，另一个 **54–17–7** 对应 39 个匹配主题；**5/5** 仅是小型 DeepSearchQA 子集，不能外推到科研正确性。[固定评测说明](https://github.com/google-gemini/demolab/blob/19edd061dae1c4d792928177b7b8a16f0de8e7b6/README.md)

**技能不提供宿主隔离。** 它会指导搜索、并发研究、执行本地脚本和调用图像服务，执行权限仍来自宿主。引用要求、视觉 QA 和“核对一手来源”不能自动排除错误引用、概念错误或页面中的不可信指令。

**图像与重试有独立成本。** 固定 `nb3.py` 将提示和可选参考图发往 Google Generative Language API，从环境读取 key；最多重试 3 次，单次请求超时 300 秒。脚本没有总费用上限；成功图像、质量合格图像与实际计费次数需要分别记录。不要把免费 Apache-2.0 源码理解为免费推理。[调用脚本](https://github.com/google-gemini/demolab/blob/19edd061dae1c4d792928177b7b8a16f0de8e7b6/skills/research-visuals/scripts/nb3.py)

## 补充建议

1. 固定源码 SHA、安装器和宿主模型；先用一项非敏感任务检查来源、耗时、费用和文件改动。
2. 对研究结果抽查引用是否真正支持结论，冲突与缺口保留在正文；对科学图核单位、坐标、数据和事实。
3. 视觉结果同时保留可编辑源文件与生成记录；按用户任务决定是否调用图像服务。
4. 评价时把偏好、事实准确率、可运行率、失败 / 重试次数与总费用分别统计，不把作者百分比当成本地验收。

## 参考资料

- [固定 README](https://github.com/google-gemini/demolab/blob/19edd061dae1c4d792928177b7b8a16f0de8e7b6/README.md)、[Apache-2.0 许可](https://github.com/google-gemini/demolab/blob/19edd061dae1c4d792928177b7b8a16f0de8e7b6/LICENSE)
- [发行列表](https://api.github.com/repos/google-gemini/demolab/releases)、[当日日报](../../daily/2026-12-25/ai-hotspots.md)
