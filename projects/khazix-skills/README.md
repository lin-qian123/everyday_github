<!-- markdownlint-disable MD013 -->

# khazix-skills：七项中文 Agent 技能与本机多助手协作

- 上游：[`KKKKhazix/khazix-skills`](https://github.com/KKKKhazix/khazix-skills)，ID `1202599845`；核读：2026-12-13（Asia/Shanghai）。
- 正式 [v1.4.3](https://github.com/KKKKhazix/khazix-skills/releases/tag/v1.4.3)，UTC 12-09 发布，tag `e9a59f44cf255b2397392a37433be78f524171bd`；main `d7d6b2b20e6372e9be012d57897b7113d49b4f96` 多一个首页文案提交。
- 官方 Python daily **+321**；[API 累计](https://api.github.com/repos/KKKKhazix/khazix-skills)为 **23,653 stars / 2,525 forks / 12 open issues**（含 PR）。热度不等于安装量或质量。

## 定位

数字生命卡兹克维护的七项 Agent Skills：`agent-cast` 多助手协作、`leader` 目标定义、`storage-analyzer` 磁盘分析、`aihot` 资讯、`neat-freak` 项目知识收尾、`hv-analysis` 横纵研究、`khazix-writer` 个人风格写作。指令、脚本和参考资料组成工作流，需要宿主具备文件、命令或联网工具。

它不提供新的底层模型。agent-cast 调用用户已安装、已登录的 CLI；aihot 调用独立资讯服务。旧教程的 skill-manage / 自演进管理器不在当前七项目录中。

## 用法

从固定 Release 选单项或完整包，保留整个技能目录的脚本与资源，不能只复制 SKILL.md。Claude Code 项目目录为 `.claude/skills/<skill-name>/`；Codex 等支持该约定的宿主用 `.agents/skills/<skill-name>/`，全局路径分别放在用户主目录下。

上游提供插件入口；以下是文档命令，实际支持取决于客户端版本，本轮未执行：

```bash
codex plugin marketplace add KKKKhazix/khazix-skills
codex plugin add khazix-skills@khazix-skills
codex plugin marketplace upgrade khazix-skills
```

Claude Code 用 `/plugin marketplace add KKKKhazix/khazix-skills`，再 `/plugin install khazix-skills@khazix-skills`。插件与手动复制只保留一种；上游称第三方 marketplace 默认不自动更新。

agent-cast 要求 Python >=3.9、无第三方 Python 依赖，以及目标 CLI 的本机登录。可用 `python <技能绝对目录>/cast.py show --me codex` 看安排；`test` / `run` 会真实调用助手，可能消耗额度。源码默认超时 60 分钟，不是费用上限。

## 原理

agent-cast 用方案、检查、实施、审查与问答五个场景组织直接 CLI / 轻量 ACP 调用，主助手负责最终核实。配置位于 `~/.config/agent-cast/`，可记录自管环境文件路径，凭据由工具或环境文件管理。

只读场景在提示中禁止改动，结束后比对 HEAD、改动 / 未跟踪文件的大小与时间等；写入场景检查目录是否干净，独立副本需主助手准备。递归标记、有限轮数、失败冷却与超时清理约束空转，不能证明结果正确。

storage-analyzer 分开扫描、Agent 分类与 HTML 报告，可选本地服务执行报告路径上的动作。aihot 固定 2.0.0 客户端只向 aihot.news 发 GET，查询能力与回答组织随服务端演进，不能当固定离线新闻库。

## 价值

适合已有多个 CLI、希望复用账户与工作界面的开发者，也适合把研究、文档收尾与磁盘分析变成可复查的中文流程。v1.4.3 主要清理安装包中的测试 / 假项目；v1.4.2 的 Windows 适配与三端离线测试属于上游报告，不能推断十五个真实账户在各平台都已独立联调通过。

## 风险边界

- **只读语义与权限**：固定 cast.py 为 Codex 各场景都配置 workspace-write；Claude 在 macOS / Linux 用 acceptEdits 加内置 sandbox，Windows 用 bypassPermissions；ACP 请求优先自动选 allow_once / allow_always。事后比对不能限制网络、外部账户或全部文件变化，上游明确不建议审陌生仓库。
- **输入与费用**：任务、方案、diff、新文件会进入被选工具及模型出口。配置不存密钥不代表工具无凭据、日志或上传；超时不能追回已发生费用。
- **扫描与删除**：扫描规则要求只读，清理须明确授权。本地服务绑定 127.0.0.1、随机端口 / token，校验 Host，并按报告路径白名单限制动作；绿灯可直接删、黄灯只可移废纸篓，另有受保护路径 / 链接检查。这是静态实现线索，未做攻击或恢复测试。父子目录不能直接累加，可释放量是估算。
- **知识与联网服务**：neat-freak 默认限当前项目，机器生成记忆只读；文档整理不自动授权删文件。aihot 的 MIT 只覆盖技能文件，服务、数据和第三方原文另有条款，外部商业用途须按其说明取得书面授权。回答提示不能扩张宿主权限。
- **发行与许可**：仓库 MIT，资源、引用、模型与外部服务分别核权利。Release 提供 SHA256，本轮未下载独立包或验包。

## 补充建议

先单装一项，在无敏感内容的可恢复目录检验。多助手实验固定客户端、模型、场景、输入和预算，比较正确性、遗漏与实扣费用，不把模型相互同意当独立证据。审不可信代码时另提供真正隔离环境。

磁盘报告先核路径归属、拒读范围和恢复；知识收尾先核未提交修改与允许写入的记忆入口。本轮仅公开资料和指定源码静态抽查，没有安装、调用助手、扫描用户磁盘或运行清理服务。

## 参考资料

- [固定 README / 安装](https://github.com/KKKKhazix/khazix-skills/blob/e9a59f44cf255b2397392a37433be78f524171bd/README.md)、[正式与主线差异](https://github.com/KKKKhazix/khazix-skills/compare/v1.4.3...d7d6b2b20e6372e9be012d57897b7113d49b4f96)。
- [agent-cast 说明](https://github.com/KKKKhazix/khazix-skills/blob/e9a59f44cf255b2397392a37433be78f524171bd/agent-cast/README.md)、[调用与权限实现](https://github.com/KKKKhazix/khazix-skills/blob/e9a59f44cf255b2397392a37433be78f524171bd/agent-cast/cast.py)。
- [磁盘分析规则](https://github.com/KKKKhazix/khazix-skills/blob/e9a59f44cf255b2397392a37433be78f524171bd/storage-analyzer/SKILL.md)、[本地服务](https://github.com/KKKKhazix/khazix-skills/blob/e9a59f44cf255b2397392a37433be78f524171bd/storage-analyzer/scripts/server.py)。
- [neat-freak](https://github.com/KKKKhazix/khazix-skills/blob/e9a59f44cf255b2397392a37433be78f524171bd/neat-freak/SKILL.md)、[aihot 规则与服务边界](https://github.com/KKKKhazix/khazix-skills/blob/e9a59f44cf255b2397392a37433be78f524171bd/aihot/SKILL.md)、[MIT](https://github.com/KKKKhazix/khazix-skills/blob/e9a59f44cf255b2397392a37433be78f524171bd/LICENSE)。
