<!-- markdownlint-disable MD013 -->

# artex-global（jiwoochris/artex-global）

> 2026-12-04 首次建档；归类：办公、商业与行业应用。Go daily **+129**；累计 **5,797 stars / 4,317 forks / 20 open issues**，含 PR。ID `1403307052`；是 ARTEX 多语言派生版，独立建档不表示独立原创或今日首次发布。仅阅读源码与防御资料，未安装或测试任何目标。

## 定位

将 ARTEX 多 Agent 研究系统改为默认英文、可切换韩 / 中 / 西 / 日文的版本，并增加防御检测资料。Go 后端内嵌 Next.js 前端，PostgreSQL 存储任务、资产与探索状态。项目要求自有或书面授权环境，强调防御、检测及本地隔离研究。[固定 README](https://raw.githubusercontent.com/jiwoochris/artex-global/06b36d7219244c5e2b6467394f60eca160c785cf/README.md)

main 为 `06b36d7219244c5e2b6467394f60eca160c785cf`（11-19 UTC）；最新正式 Release **v0.3.15-global.1**（10-13），tag commit `d6964594a0221cd921b85056d604bce9d8ce54df`。README 自述派生于 Autumn-27/ARTEX；原仓库 API 本轮 404，不能据此判断删除、私有化或本项目获得官方继承资格。[API](https://api.github.com/repos/jiwoochris/artex-global)、[Release](https://github.com/jiwoochris/artex-global/releases/tag/v0.3.15-global.1)、[ARTEX 历史档案](../ARTEX/README.md)

## 用法

源码学习先看架构，再从 `docs/defense-en.md` 和 `detections/` 区分目标侧流量证据与操作主机侧日志。项目提供 Sigma、Suricata、ATT&CK 映射及 triage 材料，适合用自有日志副本和隔离数据评估；规则命中不自动证明入侵，漏报率需独立测量。[防御指南](https://raw.githubusercontent.com/jiwoochris/artex-global/06b36d7219244c5e2b6467394f60eca160c785cf/docs/defense-en.md)、[检测目录](https://github.com/jiwoochris/artex-global/tree/06b36d7219244c5e2b6467394f60eca160c785cf/detections)

本地实验支持 Docker Compose 或 Go / 前端源码构建，依赖 PostgreSQL 和另配 LLM。Compose 默认镜像为 `ghcr.io/jiwoochris/artex-global:${ARTEX_TAG:-latest}`，应固定版本并核源码；初始管理员设置需要启动日志里的 setup token。宿主端口默认 loopback，数据库卷、`data/`、`skills/` 分别保存状态。使用阶段遵守项目规定的隔离研究及防御范围。[固定 Compose](https://raw.githubusercontent.com/jiwoochris/artex-global/06b36d7219244c5e2b6467394f60eca160c785cf/docker-compose.yml)

## 原理

目标分解、planner、workers 与人工对话角色协作；资产图描述发现对象，探索图记录尝试与证据，以锚点关联，状态变化触发后续规划。系统调用真实工具，截图里的“模拟目标”不能证明运行时隔离。[架构说明](https://raw.githubusercontent.com/jiwoochris/artex-global/06b36d7219244c5e2b6467394f60eca160c785cf/README.md)

多语言主要通过给角色 prompt 附加输出语言指令实现，内部推理 prompt 保留原语言。文档承认模型、角色和输出格式会造成漂移；五种语言可选不代表每段结果都有硬性语言保证或质量等价。

## 价值

- 适合研究自主 Agent 的状态积累、角色协作和人工介入设计。
- 防御材料区分网络、认证、主机与取证视角，便于形成可验证的检测问题。
- 多语言降低阅读门槛；有效性仍需证据复核与目标适用性支持，星标不能替代。

## 风险边界

- **书面范围与软件 guard 分别成立。** 工具和 LLM 可产生真实外部请求；管理面 loopback 绑定不等于 Agent 目标网络隔离。
- **主线修复未进入最新正式 tag。** 当前 `selfupdate/github.go` 已将更新源改为 `jiwoochris/artex-global`；最新 tag 同文件仍为 `Autumn-27/artex`，旧源 API 本轮 404。不能对 v0.3.15-global.1 宣称修复已随版交付，发行二进制也未验证。[main 文件](https://raw.githubusercontent.com/jiwoochris/artex-global/06b36d7219244c5e2b6467394f60eca160c785cf/selfupdate/github.go)、[tag 文件](https://raw.githubusercontent.com/jiwoochris/artex-global/d6964594a0221cd921b85056d604bce9d8ce54df/selfupdate/github.go)
- **检测规则有上下文。** 可变的 User-Agent / 静态特征不是完整防线，目标侧观测和主机侧取证不可混用；记录版本、环境、误报与遗漏。[防御证据边界](https://raw.githubusercontent.com/jiwoochris/artex-global/06b36d7219244c5e2b6467394f60eca160c785cf/docs/defense-en.md)
- 任务日志、流量、模型输入输出、数据库、挂载目录和外部 provider 各有数据路径，授权、预算及保留周期分别核对。
- API / LICENSE 为 AGPL-3.0，README 另述用途要求与免责声明；分别记录，不自行下法律结论。README 引用的外部案件未经本轮独立核实，不当作新闻结论。

## 补充建议

优先用防御材料和脱敏日志验证规则，以独立样本评估误报、漏报与证据定位。进入自有隔离实验前明确版本、网络、目标 allowlist、模型预算、人工停止、日志与恢复；逐条复核模型发现。先认清主线和发行差异，再选择版本。

本轮完整非截断 tree（906 项）只用于核结构，README、防御指南、Compose 与更新源为定点抽查；没有完整 guard / auth 审计或检测实验。

## 参考资料

- [仓库](https://github.com/jiwoochris/artex-global) / [main 提交](https://github.com/jiwoochris/artex-global/commit/06b36d7219244c5e2b6467394f60eca160c785cf)
- [LICENSE](https://github.com/jiwoochris/artex-global/blob/06b36d7219244c5e2b6467394f60eca160c785cf/LICENSE)
- [官方 Go daily](https://github.com/trending/go?since=daily)
