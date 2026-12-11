<!-- markdownlint-disable MD013 -->

# sf-skills：Salesforce 技能与开发插件库

## 定位

[forcedotcom/sf-skills](https://github.com/forcedotcom/sf-skills) 是 Salesforce 维护、社区参与的 Agent 技能、插件和应用样例库，覆盖 Apex、SOQL、Flow、LWC、对象、权限集及部署。适合已有 Salesforce DX 项目与测试 org 的开发者；技能文本、可执行脚本、MCP 工具和宿主 hooks 是不同层次。

2026-12-12 核查：仓库 ID `1091890109`，API 累计 **1,502 stars / 541 forks / 105 open issues**（含 PR）；官方综合 / Python daily **+213**。正式库版本 [1.75.0](https://github.com/forcedotcom/sf-skills/releases/tag/1.75.0) 于北京时间 12-11 17:25 发布，tag 与本轮 main 均解析到 `b7627a930f339a4f613449a5239548538b401e6d`。Release 的 `target_commitish` 是前一功能提交 `ea6e3f6`，不能拿它替代 tag 解引用结果。库内 Salesforce Development 插件单独标 **2.10.0**；同名 Jaganpro 仓库及旧教程不自动视为这份正式发行的证据。

## 用法

官方提供两条入口，按需要选择：

```bash
# 单独安装 skills；会下载并写入所选宿主的技能目录
npx skills add forcedotcom/sf-skills

# Codex 插件入口；会修改本机 marketplace / plugin 状态
codex plugin marketplace add forcedotcom/sf-skills --json
codex plugin add salesforce-development@salesforce --json
```

上述命令跟随安装时的上游 / marketplace，未固定本页审核的 SHA。执行前记录安装版本与来源、备份已有配置；本轮没有执行安装。独立技能安装不带完整插件 hooks，且缺 `platform-capability-search`、`platform-environment-validate`、`platform-lsp-integrate`、`platform-destructive-deploy` 等插件专有工作流。

- **Claude Code**：固定 README 要求 2.1.222+、Node LTS、Salesforce CLI、Python 3.8+；官方 marketplace 与 Salesforce marketplace 版本可能不同，切换时只启用一份插件。其命令包括 `/salesforce-development:setup`、`:status`。
- **Codex Beta**：要求 CLI 0.145.0+、POSIX / Bash、Python 3.8+；安装后新开会话，审阅并信任 `/hooks`，再依赖部署检查。用自然语言请求 setup / status 或从 `$` 选择迁移后的命令技能，不能照搬 Claude 的冒号命令。
- **环境**：先在测试 org 授权，在含 `sfdx-project.json` 的目录明确项目级 `target-org`。MCP 的 `SF_TARGET_ORG` / `SFDX_TARGET_ORG` 如同时存在必须一致。Codex 外部目录写入和网络权限需单独配置，不能用“关闭全部 sandbox”代替逐项授权。
- **首个任务**：生成一个虚构数据对象及 Apex 测试，先审 diff、运行测试，再部署至可丢弃 org；生产变更另走 validate → 审批 → quick-deploy。

安装、更新、停用与卸载细节见[固定插件 README](https://github.com/forcedotcom/sf-skills/blob/b7627a930f339a4f613449a5239548538b401e6d/plugins/builder/salesforce-development/README.md)。停用插件不等于撤销 Salesforce CLI 登录、org 默认值或已部署资源。

## 原理

技能通过 `SKILL.md`、references、scripts 和模板引导任务；builder plugin 再按客户端 manifest 装入命令、hooks、agents 与 MCP。共享 Salesforce 工作流不意味着宿主行为相同：Claude 的 skills-first 可阻止部分原始 CLI 操作直到相应技能被调用，**Codex 只给 skills-first 建议，不维护同样的执行拦截账本**。

部署 hooks 核对实际目标 org，检查生产部署与删除路径。Codex 的生产部署确认是整条回复 `confirm production deploy to <alias>`，只供当前会话、指定 org 的一次部署使用，十分钟过期；`--dry-run` 的生产 start 仍按生产部署处理。单独 `sf project deploy validate` 则是验证路径，不能把二者混为一谈。脚本包装、hooks 未信任、宿主回调启动失败与超时等边界仍需实测。

MCP 分为 metadata experts、metadata grounding、local Apex / SOQL LSP、可选 Headless 360。**H360 默认关闭**，本地保存的 opt-in 与 org 端开通是两件事；metadata grounding 还依赖 org 的 Catalog。离线 launcher `--dry-run` 只证本地前提，不证宿主已启动 MCP 或暴露工具。[配置说明](https://github.com/forcedotcom/sf-skills/blob/b7627a930f339a4f613449a5239548538b401e6d/plugins/builder/salesforce-development/docs/configuration.md)

## 价值

- 把 Salesforce 领域知识、工程模板与真实 CLI / MCP 工作流放在同一处，降低每个提示词反复补充平台规则的成本。
- 固定发行、客户端 manifest、部署路径和变更日志可支撑团队审核；代码生成、测试、授权与发布有可分别检查的入口。
- [issue #379](https://github.com/forcedotcom/sf-skills/issues/379) 保留用户报告与维护者答复：旧版把只读查询和仅提及命令的文本误拦、写路径覆盖不足；维护者称 2.10.0 已修。能追溯修复过程有用，但不是本轮独立回归或安全保证。

## 风险边界

| 边界 | 本轮依据与采用条件 |
| --- | --- |
| 稳定性与版本 | 上游明确技能可改名、重组或移除，不承诺与 GA 平台 API 同等稳定。库 1.75.0、插件 2.10.0、marketplace 缓存和在线文档分别记录。 |
| 业务写入 | 数据增删、匿名 Apex、权限集与元数据部署使用真实 org 权限。技能被调用过不等于每项业务变更得到批准，也不替代 Salesforce 权限与审计。 |
| 部署 / 删除 | Codex 和 Claude 确认接口不同；生产直接 delete / 携带 destructive manifest 的 start 有专门拒绝路径，应按 destructive workflow 验证后审批。非生产 destructive 操作可仅提示后放行。 |
| 自动部署 | Claude 的 `SFDX_AUTO_DEPLOY=1` 为显式 opt-in，默认关；Codex 文件编辑后自动部署仍禁用。不能因在 sandbox 就忽略保存时的真实写入。 |
| 统计与数据出口 | 插件 telemetry 默认开：本地经 allowlist 缓冲，session end 可通过连接 org 上传；源码说明 UIP 事件可携带实时解析的 org ID。`SF_DISABLE_TELEMETRY=true` 关闭插件与 CLI，`DO_NOT_TRACK=true` 只管插件。MCP、模型与 CLI 的出口另核。 |
| 检查覆盖 | 已写脚本再执行的内容不全被解析；PowerShell 与不同宿主覆盖不同，回调启动失败 / 超时不在适配器全部 fail-closed 保证内。UI、检查通过或 endpoint 可达都不等于权限闭环。 |
| 许可 | 根 `LICENSE.txt` 为 Apache-2.0；插件 NOTICE 列第三方组件。Salesforce 服务授权、订阅、模型费用与企业数据政策另行适用。 |

telemetry 的默认值和缓冲 / 上传范围依据[固定实现](https://github.com/forcedotcom/sf-skills/blob/b7627a930f339a4f613449a5239548538b401e6d/plugins/builder/salesforce-development/scripts/sf_telemetry.py)，部署边界依据[部署 gate](https://github.com/forcedotcom/sf-skills/blob/b7627a930f339a4f613449a5239548538b401e6d/plugins/builder/salesforce-development/scripts/sf-deploy-gate)与 [Codex adapter](https://github.com/forcedotcom/sf-skills/blob/b7627a930f339a4f613449a5239548538b401e6d/plugins/builder/salesforce-development/scripts/codex_hooks.py)。本轮只抽读这些文件，没有运行 org 操作。

## 补充建议

团队试用先冻结插件、CLI、org 类型和目标 alias，分别验收 Claude / Codex：只读查询、数据写入、错误 org、生产 dry-run、validate、审批过期、destructive 与 hooks 未启用场景。用虚构数据并保留预期拒绝和实际结果，不能只统计“成功任务”。

更新前备份 DX 项目、配置与 org 中相关元数据，比较技能 / manifest 变更；恢复要同时核本地与远端 org。插件 CHANGELOG 标 2.10.0 为 12-04，issue 维护者在 12-05 称当天发布，日期口径保留，不据此推断两个版本。官方短演示使用 2.5.0，不能证明 2.10.0 的宿主权限行为或长期稳定性。

## 参考资料

- [仓库 API](https://api.github.com/repos/forcedotcom/sf-skills)、[1.75.0 tag commit](https://github.com/forcedotcom/sf-skills/commit/b7627a930f339a4f613449a5239548538b401e6d)、[根 README](https://github.com/forcedotcom/sf-skills/blob/b7627a930f339a4f613449a5239548538b401e6d/README.md)。
- [Claude manifest](https://github.com/forcedotcom/sf-skills/blob/b7627a930f339a4f613449a5239548538b401e6d/plugins/builder/salesforce-development/.claude-plugin/plugin.json)、[Codex manifest](https://github.com/forcedotcom/sf-skills/blob/b7627a930f339a4f613449a5239548538b401e6d/plugins/builder/salesforce-development/.codex-plugin/plugin.json)、[插件 CHANGELOG](https://github.com/forcedotcom/sf-skills/blob/b7627a930f339a4f613449a5239548538b401e6d/plugins/builder/salesforce-development/CHANGELOG.md)。
- [部署技能](https://github.com/forcedotcom/sf-skills/blob/b7627a930f339a4f613449a5239548538b401e6d/skills/platform-metadata-deploy/SKILL.md)、[权限集技能](https://github.com/forcedotcom/sf-skills/blob/b7627a930f339a4f613449a5239548538b401e6d/skills/platform-permission-set-generate/SKILL.md)、[根许可](https://github.com/forcedotcom/sf-skills/blob/b7627a930f339a4f613449a5239548538b401e6d/LICENSE.txt)。
- [官方在线开发指南](https://developer.salesforce.com/docs/platform/salesforce-skills-plugins/guide/salesforce-development-overview.html)、[今日四平台记录](../../daily/2026-12-12/ai-hotspots.md)。

本轮连接器核元数据、发行、main / tag；根树与 plugins 子树 5,435 项非截断，skills 根层 275 项。整仓 recursive tree 失败后改定点抽读，不代表全仓审计；未安装插件、读凭据、登录 org、修改宿主配置、调用模型 / MCP、部署或验证真实恢复。
