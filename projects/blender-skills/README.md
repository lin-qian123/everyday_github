<!-- markdownlint-disable MD013 -->

# blender-skills

## 定位

`arjun988/blender-skills` 是 Blender 技术美术技能与参考文档包，供 Cursor、Claude Code、Kiro、Codex 的 Agent 规划建模、UV、材质、灯光、动画、风格与引擎导出。实际操作由另行安装的 Blender MCP / Blender Python 执行；技能数量不代表自主美术质量。

2026-12-16 快照：API 累计 **8,105 stars / 679 forks / 9 open issues**（含 PR），ID `1289817225`。本轮十个 daily 页未见，接续昨日候选，不沿用昨日增长。核 main `7b6c2b12b00c9774d4e504f785db32ce9761f250`（2026-12-10 UTC），GitHub releases 为空。README、plugin 和 `version.json` 为 **1.3.0 / 95 skills**；版本文件日期仍为 2026-07-10，GitHub description 仍写 94，不能仅凭版本号判断内容相同。

## 用法

先固定技能源码，选择需要的技能并合并到现有项目目录；下例只复制 director 及其共享参考资料。复制前检查同名内容，避免覆盖已有个人技能。

```bash
git clone https://github.com/arjun988/blender-skills.git
cd blender-skills
git checkout 7b6c2b12b00c9774d4e504f785db32ce9761f250
# 将占位路径改为实际项目目录；已有同名文件时先人工合并。
mkdir -p /path/to/project/.claude/skills
cp -R .claude/skills/blender-director /path/to/project/.claude/skills/
cp -R .claude/skills/references /path/to/project/.claude/skills/
```

执行具体任务时还需复制 director 选出的 specialist，例如 `hard-surface`、`uv-workflow`、`materials`、`asset-optimization` 和 `export-pipeline`；也可审阅后采用整个技能目录。其他宿主的发现路径按其当前文档配置，不能把占位路径直接照抄。

上游 README 提示 Anthropic marketplace listing 仍在审核并推荐直接 GitHub 安装；旧 QUICKSTART 却优先展示 marketplace 命令，且仍有“换成自己的用户名”的模板说明。本轮没有验证 listing 状态，安装指导以固定源码和当前宿主规则为准。

要直接控制 Blender，另行安装并固定 [Blender MCP 上游](https://github.com/ahujasid/blender-mcp)的 addon 与服务；在 Blender 启动连接，再由客户端检查实际工具 schema，先读取场景信息。**包内 `.mcp.json` 和 `.cursor/mcp.json` 都使用 `cmd /c uvx --python 3.11 blender-mcp`，是 Windows 配置**；macOS / Linux 需按 MCP 上游改为对应命令。`uvx` 与 addon 的 main 下载链接也没有固定运行时版本。

首次任务可写：“先读取副本场景，规划一个 1,500 tris 的科幻箱子，列出尺寸、UV、材质和 Unity 导出验收项；确认计划后分阶段生成并截图比较。”Meshy 是可选付费路径，无需为了使用基本技能包提供其 API key。以上均为说明，本轮未安装技能、连接 Blender 或生成资产。

## 原理

- `blender-director` 把需求拆为 discipline / style / pipeline，按共享参考文档选择 specialist；不是独立的多 Agent 调度服务。
- `.claude/skills` 与 `.cursor/skills` 各有 **95 个 SKILL.md**；本轮 tree blob SHA 比较显示全部技能与参考文件镜像一致。不要把两套镜像相加为 190 个独立技能。
- MCP 协议要求先读 schema / 场景，规划后分阶段操作，查询对象 / 材质 / 面数，取得 viewport screenshot，再导出；无 MCP 时退回计划与可手动运行的 bpy 脚本。
- 最新 `meshy-3d` 提供文本 / 图片生成和重贴图 helper：宿主请求 Meshy、轮询任务并下载 GLB，在 Blender 中只执行导入和检查；不是本地免费生成模型。

依据：[director](https://github.com/arjun988/blender-skills/blob/7b6c2b12b00c9774d4e504f785db32ce9761f250/.claude/skills/blender-director/SKILL.md)、[MCP 集成规则](https://github.com/arjun988/blender-skills/blob/7b6c2b12b00c9774d4e504f785db32ce9761f250/.claude/skills/references/mcp-integration.md)、[Meshy 技能与 helper](https://github.com/arjun988/blender-skills/blob/7b6c2b12b00c9774d4e504f785db32ce9761f250/.claude/skills/meshy-3d/SKILL.md)。

## 价值

它把技术美术实践整理成可编辑、可组合的技能，尤其适合把面数、尺度、命名、UV、LOD、碰撞体和目标引擎导入要求提前写进任务。参考图流程要求拆开检查相机、轮廓、几何、材质和灯光，便于定位偏差。

价值应以同任务、同模型与同预算下的实际资产和返工量验证。README 的“Senior Technical Art team”“game-ready”是产品表述；截图相似、GLB 成功下载或清单勾选都不能代替拓扑、贴图、动画和目标引擎验收。

## 风险边界

| 边界 | 已核事实与采用含义 |
| --- | --- |
| 宿主权限 | `execute_blender_code` 可在 Blender 内执行任意 Python；技能的备份 / 无损要求属于文本流程，不能代替进程权限隔离。保存副本后再操作。 |
| 配置与依赖 | 不应整份覆盖现有 MCP JSON；Windows 启动器、浮动 `uvx` 包和 addon main 均需单独核版本。本文未审计完整 MCP 运行时。 |
| 隐私表述 | 网站 privacy 源码仍称 Blender MCP 不向外传数据；但同提交已含 Meshy 上传 / 下载流程，宿主模型也按各自政策处理上下文。该概括不能覆盖整个使用链路。 |
| 遥测范围 | 随附两份 JSON 显式设置 `DISABLE_TELEMETRY=true`；安装指南的部分手工配置例子没有此项。仅有环境变量不证明实际运行时已关闭全部采集。 |
| Meshy 费用与恢复 | 技能要求确认上传和积分消耗；helper 会 POST、轮询最多 900 秒，超时消息含任务路径。代码未提供持久任务清单或幂等键，网络不确定时须先查同任务，不能盲目重提。 |
| API 与资产 | 生成采用 `ai_model=latest`，输出会随服务变化；GLB header / 字节长度检查仅说明文件结构。源图、模型、材质和服务条款需独立核权利。 |
| 许可 | 技能包 MIT；不覆盖模型服务、Blender MCP、第三方素材或生成结果的全部使用条件。 |

依据：[MCP 配置](https://github.com/arjun988/blender-skills/blob/7b6c2b12b00c9774d4e504f785db32ce9761f250/.mcp.json)、[Cursor 配置](https://github.com/arjun988/blender-skills/blob/7b6c2b12b00c9774d4e504f785db32ce9761f250/.cursor/mcp.json)、[连接 / 执行说明](https://github.com/arjun988/blender-skills/blob/7b6c2b12b00c9774d4e504f785db32ce9761f250/docs/BLENDER_MCP_SETUP.md)、[privacy 页面源码](https://github.com/arjun988/blender-skills/blob/7b6c2b12b00c9774d4e504f785db32ce9761f250/site/src/app/privacy/page.tsx)。

## 补充建议

- 技能包、MCP 包、addon、Blender 和宿主 Agent 分别记录版本 / SHA；`1.3.0` 与旧 94 技能快照不能画等号。
- 小任务只启用所需技能。先验证只读场景查询，再在副本验证建模、导出与恢复；对外发图像 / 模型和付费生成单独确认范围。
- 每项资产保留 `.blend`、导出物、正侧顶及 3/4 视图、tris / UV / 尺度和目标引擎导入记录。动画另验 rig、播放和导出，不凭静帧判定合格。
- 用[资产清单](https://github.com/arjun988/blender-skills/blob/7b6c2b12b00c9774d4e504f785db32ce9761f250/.claude/skills/references/validation-checklist.md)作验收输入，明确人工视觉结论与程序测量。本轮未完成场景、美术、网络或费用实测。

## 参考资料

- [主上游](https://github.com/arjun988/blender-skills)、[固定 README](https://github.com/arjun988/blender-skills/blob/7b6c2b12b00c9774d4e504f785db32ce9761f250/README.md)、[旧 QUICKSTART](https://github.com/arjun988/blender-skills/blob/7b6c2b12b00c9774d4e504f785db32ce9761f250/QUICKSTART.md)。
- [版本文件](https://github.com/arjun988/blender-skills/blob/7b6c2b12b00c9774d4e504f785db32ce9761f250/version.json)、[plugin manifest](https://github.com/arjun988/blender-skills/blob/7b6c2b12b00c9774d4e504f785db32ce9761f250/.claude-plugin/plugin.json)、[MIT 许可](https://github.com/arjun988/blender-skills/blob/7b6c2b12b00c9774d4e504f785db32ce9761f250/LICENSE)、[发行列表](https://api.github.com/repos/arjun988/blender-skills/releases)。
- [本仓库当日日报](../../daily/2026-12-16/ai-hotspots.md)。
