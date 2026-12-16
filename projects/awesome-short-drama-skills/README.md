<!-- markdownlint-disable MD013 -->

# awesome-short-drama-skills：按创作环节筛选短剧技能，并保留有限对照证据

## 定位

[UnderleveledBuilder/awesome-short-drama-skills](https://github.com/UnderleveledBuilder/awesome-short-drama-skills) 是短剧 / 漫剧 Agent 技能目录，附一个 `short-drama-skill-finder` 推荐技能和公开写作盲评记录。它帮助选择工具与流程，实际图像、视频、声音生成由收录项目与外部模型承担。

2026-12-17 固定 main **`bf92ab9`**（12-14 UTC），repository ID `1417945786`，GitHub releases / tags 均为空。README 与在线 data.json 标记数据更新日 **12-14**：**121 个 skill 项目 + 16 个完整平台**，不是 137 个可直接安装的 skill；121 项中上游称119项采用标准 SKILL.md。非截断 tree 5,722 项包含大量历史评测产出，本轮仅指定文件静态抽读。

## 用法

先在[官网目录](https://shortdramaskills.com)按“改编、人物、集纲、剧本、审稿、分镜、提示词、出片”等阶段找缺口，再按模型、客户端、语言与许可筛选。需要 Agent 推荐时可参考上游命令：

```bash
# 本轮未执行；安装的是 finder，不是清单全部项目或视频模型
npx skills add UnderleveledBuilder/awesome-short-drama-skills
```

例如描述：“我用 Codex，把已获授权的小说改成六集悬疑短剧，目前只要大纲和分镜，视频工具是可灵；推荐少量技能，给出来源、依赖与适用限制。”先查看推荐项目自己的 SKILL.md、脚本、许可和账户需求，再决定是否安装。

Finder 优先读在线 data.json，失败时读主线 README；因此已安装 finder 的推荐数据仍可能变化。归档项被排除，完整平台只在确有平台需求时选入。特定条目的安装命令仍以该项目当前说明为准；目录也明确默认命令未逐条运行验证。

## 原理

- 人工维护条目与说明，自动刷新 stars / 最近 push / 许可等元数据，生成 README 与网站；分类和“人工核对”针对说明、结构及分类，不能等同安全或成片测试。
- Finder 用 stage / model / agent / format 等字段匹配，倾向精选、客户端匹配、标准技能、近期更新及许可适配，以 stars 打破接近的选择。
- 三轮写作评测把 skill 与无 skill 对照放在同一生成模型条件下运行，固定仓库提交，每项三次，保存产出、日志、匿名映射和评判记录；后两轮作两两比较，并用第二种 AI 评审复核。
- 第三轮给同一女频悬疑复仇选题写60集竖屏剧骨架；20种 skill 加对照，共63次。它评的是骨架文本及 AI 裁判偏好，没有拍摄这些剧本或测真实观众留存。

## 价值

把小说改编到素材生成拆成可组合阶段，比只看 star 排名更便于定位工具。提供原始产出、失败限制和对照组，能帮助设计自己的小样本选型实验。对已有视频工作流，宜优先补缺失环节，并保留已有故事结构、资产与已验收镜头。

## 风险边界

| 边界 | 已核事实与含义 |
| --- | --- |
| 数量与更新日 | finder description 仍写90+，README / data.json 为121+16；读取时记录数据日期和具体项目 SHA，避免把旧推广帖数字当当前目录。 |
| 单模型与单题材 | 第三轮生成模型为 claude-opus-5-5、high、Claude Code 2.1.314；换模型 / 题材可能改排名。上游环境记录不代表本轮环境。 |
| 两个裁判不保证共识 | 第三轮最终成对结论仅 **332/630（52.7%）一致**，还存在篇幅偏好。AI判断不是观众实验，也不是商业收益。 |
| 超长处理 | 63份中10份超过3000字，按上限截断；上游另做去截断说明对照，不能忽略该处理直接引用排名。 |
| 成本分母 | 第三轮生成费在12-11更正为按API价折算 **$68.72**，原$238.77重复加了续跑累计数；Opus评审另计$212.08。旧 transcript 费用行保留，不能再相加或称实际实扣 / 全项目总价。 |
| 许可与素材 | 本目录 CC0 不改变下游 skill、脚本、字体、小说、肖像、声音和模型服务的各自授权范围。目录缺失许可的条目不因此获得商业许可。 |
| 服务与外发 | 部分条目只产提示词，部分调用付费生成 / 聚合API、抓取或下载素材；“支持某模型”不是含额度、可用接口或隐私保证。 |
| 推荐与商业入口 | 维护者关联的 dramawriter 提供三种技能盲选方案，README称后续按积分收费且不影响收录；本轮未验证其计费、数据保留或独立性。 |

本轮未运行任何 skill 或评测脚本，未核每项原始产出 / 全部指纹、生成媒体或实扣账单。evals/README 的“已完成轮次”仍只列前两轮，而当前主 README 与第三轮目录已列第三轮；复现应进入具体 round 的 run.md，而不只看总览。

## 补充建议

先用一段有权使用的短素材，选择一个编剧技能和一个分镜技能，与无 skill 对照在同模型、同需求、同预算下比较。记录剧情因果、钩子兑现、人物连续性、人工修改量，再做一集完整样片验收画面 / 声音 / 字幕 / 节奏。把生成、评审、失败重试、视频积分和人工时间分开记账；结构化清单检查与真人视觉试听分别完成。

## 参考资料

- [固定 README：目录、安装、测评局限与关联服务](https://github.com/UnderleveledBuilder/awesome-short-drama-skills/blob/bf92ab93d055a9bf9f6cfc3d49250c8d743c6162/README.md)、[Finder 源码说明](https://github.com/UnderleveledBuilder/awesome-short-drama-skills/blob/bf92ab93d055a9bf9f6cfc3d49250c8d743c6162/skills/short-drama-skill-finder/SKILL.md)
- [在线数据](https://shortdramaskills.com/data.json)、[固定元数据](https://github.com/UnderleveledBuilder/awesome-short-drama-skills/blob/bf92ab93d055a9bf9f6cfc3d49250c8d743c6162/data/meta.json)
- [评测方法总览](https://github.com/UnderleveledBuilder/awesome-short-drama-skills/blob/bf92ab93d055a9bf9f6cfc3d49250c8d743c6162/evals/README.md)、[第三轮环境、费用更正与偏差](https://github.com/UnderleveledBuilder/awesome-short-drama-skills/blob/bf92ab93d055a9bf9f6cfc3d49250c8d743c6162/evals/runs/003-skeleton/run.md)、[第三轮网站记录](https://shortdramaskills.com/evals/round-3/)
- [本目录 CC0](https://github.com/UnderleveledBuilder/awesome-short-drama-skills/blob/bf92ab93d055a9bf9f6cfc3d49250c8d743c6162/LICENSE)、[仓库 API](https://api.github.com/repos/UnderleveledBuilder/awesome-short-drama-skills)
