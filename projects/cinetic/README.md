<!-- markdownlint-disable MD013 -->

# Cinetic：让 Coding Agent 交付影片与可编辑代码

## 定位

[Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) 是面向Codex、Claude Code等Agent的动效与视频制作技能。**v3的`cinetic-studio`**将创意方向、脚本、字体、转场、配乐、局部预览与导出检查串联；交付目标是可播放影片及可重建源码。它不是自带文生视频模型或一套无需决策的成片模板。

2026-12-18约07时：repository ID `1393935935`；TypeScript daily **+670**，API累计 **2,980 stars / 214 forks / 9 open issues（含PR）**。12-16发布v3.0.0，tag与抽读main均为 `ba59853731b5c1a8053fcdc979120f62921ce040`。目录中也保留Cinetic 2 Remotion kit，不能把它的Node依赖与v3独立Studio混为一个安装要求。

## 用法

可从[v3发行](https://github.com/Leonxlnx/cinetic/releases/tag/v3.0.0)取得Studio目录，核对`SHA256SUMS.txt`后安装；`.skill`和`.zip`按上游打包说明是相同ZIP字节，二选一。普通安装命令如下，使用前记录实际解析的ref / 内容；命令本身未钉到v3.0.0，本轮未执行：

```bash
npx skills add Leonxlnx/cinetic --skill cinetic-studio
```

手动安装应保持`cinetic-studio`目录名及内容完整。Codex / Claude插件还包含旧`cinetic`技能，新片明确要求Studio；旧项目按原kit接续。内置本地工具需Python 3.10+、带libx264的FFmpeg及ffprobe，全部可选模块使用numpy、scipy、skia-python、uharfbuzz、opencv-python-headless；单纯指导方法也可配自己的渲染器。[安装与工作流](https://github.com/Leonxlnx/cinetic/blob/ba59853731b5c1a8053fcdc979120f62921ce040/README.md#install-studio)

给Agent一份包含观众、用途、时长、比例、音频和交付要求的brief。例如：“用cinetic-studio制作20秒功能片，用同一封邀请函展示正式与朋友语气变化，交MP4、音乐署名、源码和复建命令。”默认横屏1920×1080 / 60fps；竖屏应从构图开始指定。先做短动态proof，批准后再长渲染。[可改一个词的Jump示例](https://github.com/Leonxlnx/cinetic/tree/ba59853731b5c1a8053fcdc979120f62921ce040/examples/jump)

## 原理

技能提供导演与工程方法，Agent选择并编写具体影片代码。v3的字体 / 动效、八种合成效果、stage、sound / rhythm和review脚本用于测量与构建；剪辑地图按秒及整数帧描述段落。`tempo.py`定位低活动窗口，review检查解码帧、时间戳、色彩、声轨和指定段落，并生成本地交互检查页。

例如在已取得源码和本地影片的环境中：

```bash
python skills/cinetic-studio/scripts/review.py film.mp4 --edit edit.json --launch --html
python skills/cinetic-studio/scripts/tempo.py film.mp4 --out pace.json --tail 1.2
```

检查能力依赖选项：`--web`检查特定H.264 / AAC与色彩格式，`--strict-cadence`会因运动中的重复图像节奏失败，默认`--max-peak`为0 dBTP；技能对网络片建议编码后低于−1 dBTP，不能把默认命令当已按更严格目标验收。低活动值只是运动指标，艺术判断仍需人看。[脚本](https://github.com/Leonxlnx/cinetic/blob/ba59853731b5c1a8053fcdc979120f62921ce040/skills/cinetic-studio/scripts/review.py)、[方法](https://github.com/Leonxlnx/cinetic/blob/ba59853731b5c1a8053fcdc979120f62921ce040/docs/studio.md)

## 价值

- 代码让文案、颜色、出现时刻和单镜可以局部修改，适合产品更新、功能讲解与动效版式迭代。
- 把短proof、分段恢复、真实解码检查与素材署名写进制作方法，便于保存可复现交付。
- 同时提供完整影片与源码，便于换版；“一句提示生成宣传片”的作者展示不证明任意题材、中文排版或长片都一次成功。

## 风险边界

- **方法 / 脚本不是权限隔离。** Agent仍按宿主权限执行Python、FFmpeg和其他命令；耗时、并发、内存、磁盘与外部素材下载需要按项目约束。脚本和第三方依赖安装应先检查。
- 技能明确要求静音手机宽度检查、完整有声观看、单声道与安静播放检查、逐帧查转场及修后重验。技术QA通过、可播放、审美合格和人工试听是不同结论；本轮未制作或观看发行影片。
- MIT覆盖技能代码，**不覆盖全部音源和宣传片素材**。音乐目录链接录音各有条件，作品公版也不自动意味着录音可随意再分发；保留录音许可、署名、剪辑说明和素材来源。参考影片供研究，不等于允许复制其素材。[技能约束](https://github.com/Leonxlnx/cinetic/blob/ba59853731b5c1a8053fcdc979120f62921ce040/skills/cinetic-studio/SKILL.md)
- 发行校验清单、打包自测和媒体manifest各有作用。官方说明允许手动流程替换同名资产，下载时应记录实际SHA256与字节数，不能只记录版本标签；本轮只核资产元数据和打包说明，未下载或复建。
- 模型费用、人工挑片 / 听音及可能的第三方服务成本未有本轮实测，stars或X播放也不代表质量与总成本优势。

## 补充建议

先用一个词 / 色彩变化的短片检验本地字体、中文断行、60fps时间轴、音画同步及完整结尾，再扩成20秒片。把brief、素材授权、代码、依赖版本、edit map、渲染命令、技术QA、人工视听意见和最终master放在同一制作项目；输出保存在技能目录之外，保留上一份通过验收的导出直到替换版通过。

本轮只静态核读指定文件；未安装技能 / 插件、运行渲染 / 自测、生成图片或音视频、调用模型或下载独立媒体。v3发布原帖的影片演示不当作本轮复现实验。

## 参考资料

- [仓库API](https://api.github.com/repos/Leonxlnx/cinetic)、[固定版本README](https://github.com/Leonxlnx/cinetic/blob/ba59853731b5c1a8053fcdc979120f62921ce040/README.md)、[v3发行](https://github.com/Leonxlnx/cinetic/releases/tag/v3.0.0)。
- [发行打包与校验](https://github.com/Leonxlnx/cinetic/blob/ba59853731b5c1a8053fcdc979120f62921ce040/docs/release/README.md)、[旧kit依赖](https://github.com/Leonxlnx/cinetic/blob/ba59853731b5c1a8053fcdc979120f62921ce040/skills/cinetic/kit/package.json)。
- [作者v3原帖](https://x.com/LexnLin/status/2133244776971698626)、[当日日报](../../daily/2026-12-18/ai-hotspots.md)。
