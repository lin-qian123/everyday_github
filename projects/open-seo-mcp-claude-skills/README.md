<!-- markdownlint-disable MD013 -->

# Ryze Open SEO MCP Skills：SEO 分析技能与托管数据连接

## 定位

[Ryze-AI-Adgent/open-seo-mcp-claude-skills](https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills) 是八份 SEO / GEO 工作流技能，覆盖站点审计、关键词、排名、竞争缺口、外链、AI 引荐、内容简报和 SEO / Ads 对照。技能文本采用 MIT；实时数据通过 Ryze 托管 MCP 和用户授权的平台账户取得，也可对匹配的现有导出做有限分析。

2026-12-22 静态核查：repository ID **1350978527**，main `8a417253da24e8378b609f71fd68411e42d7da7f`，插件 manifest **0.2.0**，GitHub releases / tags API 均为空。README 中旧名 `ryze-open-seo-mcp-claude-skills` 本轮 HTTP 重定向和连接器均解析到同一个 ID，不是另一个项目；与仓库已有 every-app/open-seo 也不相同。

## 用法

先选输入路径：提供相同站点 / 时间范围的 Search Console、GA4 等导出，或连接自己的 Ryze workspace。离线数据不足时应列出缺口，不估造竞争者指标，也不为补数据自动上传文件。

Claude Code 可按上游插件方式安装，以下沿用当前已核的规范仓库名；**本轮未执行、未连接业务账户**：

```bash
claude plugin marketplace add Ryze-AI-Adgent/open-seo-mcp-claude-skills
claude plugin install open-seo-mcp-skills@ryze-open-seo
```

插件 manifest 已包含 `https://connector.get-ryze.ai/mcp` HTTP 服务，通常无需再重复注册。随后按 [官方连接说明](https://help.get-ryze.ai/claude/connect) 由用户完成登录、选择 workspace / property 并核权限，再请求“比较本站两个相同时长区间的查询点击，列出数据缺口”。实时工具要求有效套餐或试用；不同 workspace 的工具可用性不同。

备选 `install.sh` 会复制所有技能到 `~/.claude/skills/<name>/`，作用于用户级环境，并可能覆盖已有同名文件；它不是只读预览或有回滚保障的安装器。使用前先核目录冲突和备份，选择符合自己环境的加载方式。

## 原理

技能是供宿主模型遵循的 Markdown 步骤，不是本仓库内实现的完整数据服务。它们调用 namespaced provider tools：GSC 提供自身查询 / 点击 / 展现 / 位置，GA4 提供流量和转化，Google Ads / DataForSEO 等补关键词与竞争数据。工具 schema 不清楚时使用 provider 文档；缺平台数据时走明确 fallback。

例如 `seo-audit` 对比两个 90 天窗口、结合查询 / 页面和流量报告确定待核问题；`ai-visibility` 读取 AI 来源会话、趋势和 landing pages。技能里的阈值与优先级是启发规则，不能自动成为业务因果结论。

## 价值

- 把散落在搜索、分析和广告平台的数据组织成可重复提问的报告流程。
- 使用站点自身 GSC / GA4 观测，而不是把第三方估计当作自身真实流量。
- 技能文本可检查和修改，也能在不连接服务时解释合格导出的有限结果。

本轮没有验证工具实际返回字段、报告准确率、节省工时、排名提升或成本优势。

## 风险边界

- **开源技能与服务分别计费 / 授权。** MIT 不包含 Ryze 服务端、数据供应商额度或平台账户权限；没有订阅 / 试用可能只能列 workspace 和连接平台。README 的价格比较和“唯一 / 最好”等属于作者宣传，未独立核实。
- **只读技能不能替代服务端权限控制。** 所采技能要求先确认账户、仅读授权数据，但插件接入的是可跨搜索 / 广告等平台的托管服务；实际工具清单、scope、写批准、token 撤销与数据保留必须按账户检查。README 的“changes require approval”没有在本仓库中提供托管端实现证明。
- **AI 引荐不等于全部 AI 可见度。** GA4 能记录被归因的访问 / landing pages，未点击引用、无 referrer 的访问与模型答案中的品牌提及不是同一个观测量；流量变化不能单独证明“某模型开始引用”或内容改写造成增长。
- **跨平台口径要对齐。** GSC 位置 / 查询、GA4 会话和广告支出有维度、归因与时间差；缺行不能自动归为零。按点击 / 会话比率得出的建议仍需人工检查页面和业务结果。
- **本地安装与实时请求有不同副作用。** 安装改用户目录，实时请求将查询 / 数据经过托管连接器与宿主模型。离线文件仅在明确选择后按其路径处理，不因技能名带“Open”就推断所有数据留在本机。

## 补充建议

先用去标识的匹配导出生成一份审计，保留日期、时区、property、过滤器、缺失字段和计算过程。连接服务后以小范围只读请求对照官方控制台，验证同一 workspace 和账户、缺权限 / 无套餐反馈及撤销行为，再评估业务采用。

作为运营者，把建议、拟修改和真实平台写入分别记录；固定技能提交、审查更新，核服务合同中的保留 / 删除 / 子处理方以及套餐额度。AI 可见度报告分别展示引荐流量、答案引用采样和品牌提及，避免一个指标覆盖三种含义。

## 参考资料

- [仓库 API](https://api.github.com/repos/Ryze-AI-Adgent/open-seo-mcp-claude-skills)
- [固定 README](https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills/blob/8a417253da24e8378b609f71fd68411e42d7da7f/README.md)
- [固定插件 manifest](https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills/blob/8a417253da24e8378b609f71fd68411e42d7da7f/.claude-plugin/plugin.json)、[marketplace](https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills/blob/8a417253da24e8378b609f71fd68411e42d7da7f/.claude-plugin/marketplace.json)、[用户级安装脚本](https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills/blob/8a417253da24e8378b609f71fd68411e42d7da7f/install.sh)
- [SEO 审计技能](https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills/blob/8a417253da24e8378b609f71fd68411e42d7da7f/skills/seo-audit/SKILL.md)、[AI 引荐技能](https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills/blob/8a417253da24e8378b609f71fd68411e42d7da7f/skills/ai-visibility/SKILL.md)
- [官方连接与套餐前提](https://help.get-ryze.ai/claude/connect)
