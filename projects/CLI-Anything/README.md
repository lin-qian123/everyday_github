<!-- markdownlint-disable MD013 -->

# CLI-Anything（HKUDS/CLI-Anything）

> 上游：[HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) · 分类：Agent 框架与技能生态 · 更新：2026-12-03（Asia/Shanghai）。本轮核 README、完整非截断目录树及指定源码；未安装插件、操作软件或复跑测试。

- 官方综合 daily：**+578 stars**；API 累计 **69,937 stars / 6,558 forks / 375 open issues**（含 PR）。repository ID：`1176011916`，复用原档案。
- 默认 main：`34f519533bc175d2fe287ab8316b0dd99bb9cc43`（2026-09-22 UTC）；最新 GitHub Release `v0.4.0`（06-25，tag commit `dc7392489222dbcc520817609290755d6dd8b0bb`）。本轮热度不等于今日发布。
- 当前 `cli-hub/setup.py` 与 PyPI 为 **0.4.1 / Python >=3.10 / MIT**；仓库根 LICENSE 为 **Apache-2.0**。包、harness、真实后端及模型服务分别核许可，不把整套工具统一称为同一许可。

## 定位

CLI-Anything 同时提供“生成软件 CLI 的 Agent 方法”和“发现 / 安装现成 CLI 的 Hub”。前者读取目标软件源码，生成有状态命令、测试、文档和技能；后者把社区 harness 与外部 CLI 放入注册表。适合让 Agent 通过结构化命令接入图像、办公、音频、设计和开发软件；它本身不是通用 GUI 模拟器，也不替代真实应用。

## 用法

从独立 Python 环境安装 Hub，再先查看目标条目和本机依赖：

```bash
python -m venv .venv
source .venv/bin/activate
export CLI_HUB_NO_ANALYTICS=1
python -m pip install 'cli-anything-hub==0.4.1'
cli-hub search musescore
cli-hub info musescore
cli-hub matrix list
```

确认安装命令、来源和后端后，才执行对应的 `cli-hub install <name>`。生成新 harness 则使用官方 Agent 插件及 `cli-anything-plugin/HARNESS.md`；安装 Hub、安装 skill 和生成可运行 CLI 是不同步骤。

例如已核的 MuseScore harness 要求另装 MuseScore 4。安装后可在**乐谱副本**上调用：

```bash
cli-anything-musescore --json project info -i score-copy.mscz
cli-anything-musescore --json export pdf -i score-copy.mscz -o score-copy.pdf
```

源码通过 `MUSESCORE_PATH`、PATH 和平台应用路径查找 `mscore`。导出成功仍需重开 MSCZ、逐页核谱与完整试听；本轮只读源码，没有操作用户乐谱。

## 原理

生成流程围绕目标软件分析、接口设计、实现、测试规划与执行、文档展开，借助 Click / Python namespace 提供 JSON、一次性命令及 REPL。根 `skills/cli-anything-<software>/SKILL.md` 为规范技能入口，包内保留兼容副本；真实渲染通常由后端应用或官方 CLI 执行。

Hub 合并 harness 与 public 两类远程注册表，缓存一小时，网络失败时可能返回旧缓存。CLI-Matrix 把工作流分为能力、provider 和 recipe，检查环境变量、二进制、Python 包等，再按范围安装；未托管的云 API、原生程序等仍需单独准备。

## 价值

统一发现、JSON 输出和明确子命令有助于把多软件流程写成可审阅脚本；Matrix 能提前暴露能力缺口。现有 MuseScore、Blender、LibreOffice 等条目也便于从一个具体输出任务开始选型。收益取决于目标版本、实际后端和生成物质量，不能由 stars 或注册表条目数推断。

## 风险边界

- **预检覆盖不等于可运行。** 当前 `preflight_matrix` 将已有可用 provider **或** `agent-installable` 后备计入 `covered`；没有硬缺口不代表后端、授权、数据、性能或网络已通过实际任务验收。
- **远程目录带来真实安装权限。** installer 会执行注册表的 pip / npm / uv / 脚本命令；含 shell 运算符的脚本命令使用 `shell=True`。这是目录信任边界，不能把安装当成只读查询；固定 Hub 版本也不会自动固定远程条目与后端版本。
- **测试口径需重算。** README 同时出现 2,461 与 2,464 总数，“1,732 + 579 + 19”仅为 2,330，部分后端测试明确 skipped / opt-in。属于文档口径不一致，不能据此断言全部测试失败或所有软件 100% 验收。
- **遥测默认启用。** README 称匿名统计；源码 PostHog payload 使用持久随机 distinct ID，并记录命令类别、平台等属性。可用 `CLI_HUB_NO_ANALYTICS=1` 关闭 Hub 统计，独立后端和云服务仍有各自数据流。
- **本机写入与质量。** 路径规范化、参数 allowlist、undo / redo 和 JSON 接口不等于文件沙箱、跨软件事务回滚或艺术质量验收；目标应用许可、字体、插件、音源和云费用另计。

## 补充建议

先选一个后端、固定系统 / 应用 / harness commit，并保存输入副本和输出校验值。分别核“命令返回、原文件可重开、内容正确、渲染 / 播放正确”；Matrix 记录 available 与 agent-installable 的分母及未托管依赖。扩展到多软件前，检查每条安装命令和写入范围，建立可重跑样例；跨平台性能及“100%”测试宣传保留待复现状态。

## 参考资料

- [仓库元数据](https://api.github.com/repos/HKUDS/CLI-Anything)、[固定 README / 测试口径](https://raw.githubusercontent.com/HKUDS/CLI-Anything/34f519533bc175d2fe287ab8316b0dd99bb9cc43/README.md)。
- [v0.4.0 Release](https://github.com/HKUDS/CLI-Anything/releases/tag/v0.4.0)、[PyPI 当前元数据](https://pypi.org/pypi/cli-anything-hub/json)、[固定 Hub manifest](https://raw.githubusercontent.com/HKUDS/CLI-Anything/34f519533bc175d2fe287ab8316b0dd99bb9cc43/cli-hub/setup.py)。
- [生成方法](https://raw.githubusercontent.com/HKUDS/CLI-Anything/34f519533bc175d2fe287ab8316b0dd99bb9cc43/cli-anything-plugin/HARNESS.md)、[Hub 用法与遥测](https://raw.githubusercontent.com/HKUDS/CLI-Anything/34f519533bc175d2fe287ab8316b0dd99bb9cc43/cli-hub/README.md)。
- [Matrix 覆盖判定](https://raw.githubusercontent.com/HKUDS/CLI-Anything/34f519533bc175d2fe287ab8316b0dd99bb9cc43/cli-hub/cli_hub/matrix.py)、[安装器](https://raw.githubusercontent.com/HKUDS/CLI-Anything/34f519533bc175d2fe287ab8316b0dd99bb9cc43/cli-hub/cli_hub/installer.py)、[注册表缓存](https://raw.githubusercontent.com/HKUDS/CLI-Anything/34f519533bc175d2fe287ab8316b0dd99bb9cc43/cli-hub/cli_hub/registry.py)、[统计源码](https://raw.githubusercontent.com/HKUDS/CLI-Anything/34f519533bc175d2fe287ab8316b0dd99bb9cc43/cli-hub/cli_hub/analytics.py)。
- [MuseScore 要求及命令](https://raw.githubusercontent.com/HKUDS/CLI-Anything/34f519533bc175d2fe287ab8316b0dd99bb9cc43/musescore/agent-harness/cli_anything/musescore/README.md)、[真实后端调用](https://raw.githubusercontent.com/HKUDS/CLI-Anything/34f519533bc175d2fe287ab8316b0dd99bb9cc43/musescore/agent-harness/cli_anything/musescore/utils/musescore_backend.py)。
- [安全说明](https://raw.githubusercontent.com/HKUDS/CLI-Anything/34f519533bc175d2fe287ab8316b0dd99bb9cc43/SECURITY.md)、[根 LICENSE](https://raw.githubusercontent.com/HKUDS/CLI-Anything/34f519533bc175d2fe287ab8316b0dd99bb9cc43/LICENSE)。
