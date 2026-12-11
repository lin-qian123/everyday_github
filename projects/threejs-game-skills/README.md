<!-- markdownlint-disable MD013 -->

# threejs-game-skills：从 Three.js 玩法到画面与 QA 的技能包

## 定位

[majidmanzarpour/threejs-game-skills](https://github.com/majidmanzarpour/threejs-game-skills) 是供 Codex、Claude Code、Antigravity 使用的十项技能：导演入口协调玩法、画面、VFX、UI、调试、QA，以及可选的 3D、图像、音频生成。适合浏览器游戏原型和已有 Three.js 项目的定向改进，不是独立游戏引擎或一键质量保证。

2026-12-12 核查：仓库 ID `1268895491`，API 累计 **3,681 stars / 378 forks / 5 open issues**（含 PR），官方 Python daily **+41**。本轮 main 固定 `def2d5b2525bde4cfc1a4f4be33049f7a09c60c9`，12-10 的最新提交添加 Kurohana 演示；公开 releases API 为空。根 package 虽写 `0.1.0`，同时是 `private: true`，不能称为已验证 npm 正式发行；第三方技能目录自己的版本号也不替代上游 commit。

## 用法

上游的直接入口如下，会把全包安装到对应宿主的全局技能目录；它跟随安装时上游，不固定本页 SHA：

```bash
npx skills add majidmanzarpour/threejs-game-skills --skill '*' -a codex -g -y
```

若先审阅固定版本，可只取源码，不执行安装：

```bash
git clone https://github.com/majidmanzarpour/threejs-game-skills.git
cd threejs-game-skills
git checkout def2d5b2525bde4cfc1a4f4be33049f7a09c60c9
```

随后按[固定 README](https://github.com/majidmanzarpour/threejs-game-skills/blob/def2d5b2525bde4cfc1a4f4be33049f7a09c60c9/README.md)选择目标：公共 skills CLI 的 Codex 入口写 `~/.agents/skills`；源码 `install.sh --codex` 默认写 `${CODEX_HOME:-~/.codex}/skills`，不要两处重复安装。`--all` 仅含 Codex 与 Claude，Antigravity 要单独选择；`--force` 替换同名技能，`--prune-managed` 按管理清单删除过期技能。先备份自己改过的同名目录。

试用可在空项目请求：

```text
使用 threejs-game-director 做一个桌面端单关卡塔防原型。
只使用程序化本地素材，不调用外部生成服务；先完成可玩的核心循环。
记录固定随机种子、实际输入测试、active-play 截图和剩余缺陷。
```

不提供付费素材 key 也能用核心流程，但 Agent 宿主 / 模型自身仍可能收费。如需要生成服务，再按任务范围提供 Tripo、Gemini、ElevenLabs 的 key、预算和素材政策。本轮没有安装技能或探测本机 key。

## 原理

导演技能按阶段加载九个专门技能；包内附 Vite / TypeScript / Three.js 脚手架、VFX 组件、seeded RNG 和 `__THREE_GAME_TEST_HOOKS__`。脚手架 package 的开发 / 预览默认绑定 loopback，含 build、Playwright、visual 和 canvas 检查入口；完整依赖版本与 browser 安装仍需按锁文件和目标机器核实。

QA 先声明本次 run ID、viewport 与 state，再由 canvas inspector 调用并等待状态 hooks、冻结模拟、截图和采集像素 / 渲染指标；`check_evidence.py --manifest` 检查已声明报告、run ID、状态、文件和错误字段。旧 `--report` 仅核所引用文件存在，不能保证新鲜度与覆盖。**有效截图、非空画布或通过文件检查，不证明玩法、动效、碰撞、听感或审美合格。**[证据契约](https://github.com/majidmanzarpour/threejs-game-skills/blob/def2d5b2525bde4cfc1a4f4be33049f7a09c60c9/skills/threejs-game-director/references/evidence-manifest.md)

可选素材脚本向供应商 API 提交任务，再轮询、下载和集成。Tripo helper 支持 checkpoint、任务 ID、分阶段停止和 resume；安全读取有有限重试，付费提交不自动重试。POST 是否成功不确定时应先从供应商历史恢复 task ID，不能盲目补单；character resume 若不指定 stop-after，可继续后续付费阶段。[3D 技能](https://github.com/majidmanzarpour/threejs-game-skills/blob/def2d5b2525bde4cfc1a4f4be33049f7a09c60c9/skills/threejs-3d-generator/SKILL.md)

## 价值

- 把“做出游戏”拆成可玩循环、艺术方向、素材、UI、性能和证据，减少只交静态场景的情况。
- 脚手架与测试 hooks 使固定 seed、场景和 viewport 的比较更容易复现；小改动可只查受影响范围。
- 任务 checkpoint 能保留已付费生成结果和恢复线索；价值取决于实际工作流是否使用，不能从存在脚本推断零重复收费。
- README 直接回链作者 X 与可玩演示，可追踪实例。作者演示和技能自己的评分都不构成独立、配对的模型效果基准。

## 风险边界

| 边界 | 本轮依据与采用条件 |
| --- | --- |
| 主机权限 | 技能可引导执行本地 shell、安装依赖、启动浏览器及写工程；宿主权限决定实际范围，安装技能不增加 sandbox，也不自动开启并行 Agent 能力。 |
| 凭据探测 | `probe_asset_credentials.sh` 启动 login shell 并 source 常见 shell profile；只打印 SET / MISSING，但 source 会执行 profile 内容。不得把它描述为无执行副作用的环境读取。 |
| 费用与数据 | Prompt、参考图、音频等可送 Tripo / Gemini / ElevenLabs；key 不放浏览器代码。checkpoint 和有限重试不是总费用硬上限，生成、rigging、动画与宿主模型费用分别核。 |
| 素材质量 | GLB 下载、骨骼 / 动画静态检查不等于真实 motion 通过；需看变形、脚滑、动作切换、接触时序与移动端表现。 |
| QA 可信度 | 状态 hook 的 acknowledgment 可能与真实玩法不符；当前 manifest 不替代真实输入、失败状态、帧时间和完整试听 / 观看。视觉基线也应先人工接受。 |
| 许可与商用 | 技能源码为 MIT；供应商生成内容、参考图、音乐、声音 / 肖像和第三方依赖分别核权利与服务条款，不因源码 MIT 自动获得素材商用许可。 |

凭据探测依据[固定脚本](https://github.com/majidmanzarpour/threejs-game-skills/blob/def2d5b2525bde4cfc1a4f4be33049f7a09c60c9/skills/threejs-game-director/scripts/probe_asset_credentials.sh)，付费恢复依据 [Tripo helper](https://github.com/majidmanzarpour/threejs-game-skills/blob/def2d5b2525bde4cfc1a4f4be33049f7a09c60c9/skills/threejs-3d-generator/scripts/threejs_3d_asset.py)。本轮未调用这些服务，也未评价演示的实际画面和手感。

## 补充建议

先用同一任务、seed、模型和预算做程序化素材小样，再单独比较付费素材带来的改进。验收至少记录构建、真实输入与胜负 / 重开路径、指定 viewport、帧时间、当前 active-play 截图；动态角色加未暂停 motion，音频加完整试听。不要把像素指标或“AAA”标签转成未经人工接受的成品结论。

付费生成前明确每阶段预算与停止点，保留 task ID / checkpoint / 文件指纹，重试前先对账。更新技能时同时保存项目约束和已有素材，避免换版本后重生成。技术 QA、完整视听和用户艺术接受分开登记。

## 参考资料

- [仓库 API](https://api.github.com/repos/majidmanzarpour/threejs-game-skills)、[固定 commit](https://github.com/majidmanzarpour/threejs-game-skills/commit/def2d5b2525bde4cfc1a4f4be33049f7a09c60c9)、[安装脚本](https://github.com/majidmanzarpour/threejs-game-skills/blob/def2d5b2525bde4cfc1a4f4be33049f7a09c60c9/install.sh)。
- [导演](https://github.com/majidmanzarpour/threejs-game-skills/blob/def2d5b2525bde4cfc1a4f4be33049f7a09c60c9/skills/threejs-game-director/SKILL.md)、[QA 技能](https://github.com/majidmanzarpour/threejs-game-skills/blob/def2d5b2525bde4cfc1a4f4be33049f7a09c60c9/skills/threejs-qa-release/SKILL.md)、[证据检查器](https://github.com/majidmanzarpour/threejs-game-skills/blob/def2d5b2525bde4cfc1a4f4be33049f7a09c60c9/skills/threejs-game-director/scripts/check_evidence.py)。
- [脚手架依赖 / 命令](https://github.com/majidmanzarpour/threejs-game-skills/blob/def2d5b2525bde4cfc1a4f4be33049f7a09c60c9/skills/threejs-gameplay-systems/assets/threejs-vite-game/package.json)、[MIT 许可](https://github.com/majidmanzarpour/threejs-game-skills/blob/def2d5b2525bde4cfc1a4f4be33049f7a09c60c9/LICENSE)。
- [作者 12-09 更新帖](https://x.com/majidmanzarpour/status/2130516370546721279)、[12-10 Kurohana 演示帖](https://x.com/majidmanzarpour/status/2130851204565483679)、[今日四平台记录](../../daily/2026-12-12/ai-hotspots.md)。

本轮核 main 与空 releases 列表、152 项非截断 tree 和指定文件；未安装运行上游、读取用户凭据、调用模型 / 素材 API、生成游戏、下载独立素材 / 媒体、打开可玩演示或做完整视听验收。
