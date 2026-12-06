<!-- markdownlint-disable MD013 -->

# icm-architect：用目录、契约与检查承载 Agent 工作流

- 上游：[RinDig/icm-architect](https://github.com/RinDig/icm-architect)，repository ID `1304957651`；分类：Agent 框架与技能生态。
- 核查：2026-12-07（Asia/Shanghai）；综合 / Python daily **+2,810**，API 累计 **7,217 stars / 633 forks / 16 open issues**，后者含 PR。
- 版本：无 GitHub Releases；main `8bc2f5610d3843b3ffa31a142effe6b6337fef3c`，最后提交 2026-10-24 UTC。本次关注上升不表示今天发布新版本。
- 证据：完整 29 项非截断 tree，固定 README、SKILL 与三个辅助脚本静态阅读；未安装技能、执行上游脚本或重组用户目录。

## 定位

这是遵循 Agent Skills 格式的技能包，用 ICM（Interpretable Context Methodology）组织可检查、可接续的文件工作流。核心资产是说明、模板和可选 Python 标准库脚本；它不内置模型服务、常驻调度器或权限隔离层。[固定 README](https://raw.githubusercontent.com/RinDig/icm-architect/8bc2f5610d3843b3ffa31a142effe6b6337fef3c/README.md)

适合重复的研究、内容、资料库和阶段性交付工作。README 所说“一个 Agent 完成多 Agent 框架的工作”是适用场景内的方法主张；上游也明确高并发、多用户实时协作与自动中途分支仍需程序框架。

## 用法

1. 从固定 commit 取完整 `icm-architect/`，保留目录名；按客户端规则放入项目级 skills 路径。例如 README 给 Codex 的路径是项目内 `.agents/skills/` 或用户级 `~/.agents/skills/`。
2. 先在新建测试目录描述重复单元、输入、稳定规则、交付物与检查点，让 Agent 选择最小结构。可以提示：“为每周文献整理建立三个阶段，明确输入、输出和人工检查。”
3. **Build** 根据流程建立编号阶段、资料架和导航；**Restructure** 先盘点已有文件与引用，再提出旧路径 → 新路径的迁移表。需要真的迁移时，按上游方法先备份、审查外部消费者和大小写冲突，再批准具体方案。
4. 用“无历史记忆也能找到输入、执行一步并说明状态”的 walk test 验收。若复制了相应脚本到 `_tools/`，可运行：

   ```sh
   python -I _tools/links.py
   ```

本轮只介绍该流程，没有把上游技能作为当前任务指令执行，也没有安装或迁移文件。

## 原理

方法使用三个构件：**sequence** 用编号表达先后，**shelf** 放同构记录，**catalog** 用小型导航指向内容。根 `AGENTS.md` 负责入口，阶段 `CONTEXT.md` 写清输入、过程、输出与检查；稳定规则和每次产物分开，避免把全部材料塞进一个上下文。[固定方法正文](https://raw.githubusercontent.com/RinDig/icm-architect/8bc2f5610d3843b3ffa31a142effe6b6337fef3c/SKILL.md)

每步通过人工、脚本或模型检查后继续；非人工检查写 `check.md`，首行标 `pass` 或失败原因。约 60 行入口、约 8,000 tokens 单步上下文是方法默认目标，可以解释例外，不是模型强制上限或性能保证。

脚本各有有限职责：`links.py` 检查部分相对链接与输入路径，`index.py` 生成索引，`quotes.py` 比对引句和来源文本。它们帮助检查结构或字面一致性，不能代替工作内容和结论的审查。

## 价值

- 状态和产物可直接打开、修改与版本控制，方便换模型、换客户端后接续。
- 用阶段输入 / 输出和明确检查点约束任务，便于定位哪一步产生错误。
- 对规模适中的重复工作，可先用目录与小脚本验证流程，再决定是否引入服务化调度。
- 只加载当前步骤材料有减少无关上下文的潜力，但本轮没有 token、成本、正确率或效率对照实验。

## 风险边界

1. **文件契约不是强制执行器。** 顺序、失败停止和上下文范围依赖宿主 Agent 遵守；目录本身不提供事务、锁、授权或 sandbox。多进程写同一文件还需另行治理。
2. **迁移的外部引用不能靠扫描树全部发现。** 上游要求检查相邻仓库、symlink、定时任务和硬编码配置；大小写不敏感文件系统上，`context.md` 与 `CONTEXT.md` 也可能冲突。旧内容被判为 dead 时提议归档，不据“没在树内被引用”直接删除。
3. **链接通过不等于结果正确。** [links.py](https://raw.githubusercontent.com/RinDig/icm-architect/8bc2f5610d3843b3ffa31a142effe6b6337fef3c/scripts/links.py)跳过 web 链接、页内 anchor、wikilinks、代码块及多个目录；非 reference 输入可仅要求父目录存在。`--graph` 还会写输出文件，不能把所有选项都称为只读。
4. **引文匹配不证明解释成立。** [quotes.py](https://raw.githubusercontent.com/RinDig/icm-architect/8bc2f5610d3843b3ffa31a142effe6b6337fef3c/scripts/quotes.py)按规定格式检查文本与位置；格式遗漏、ASR 错字、上下文断章和来源真实性仍需人工核验。模型写出的 `pass` 也不等于独立检查。
5. **维护和许可须按实际资产看。** 无发行版、统一运行环境锁或本轮跨客户端试验；辅助脚本可选且使用标准库，不应把 Python 写成所有使用方式的硬依赖。仓库 [MIT](https://raw.githubusercontent.com/RinDig/icm-architect/8bc2f5610d3843b3ffa31a142effe6b6337fef3c/LICENSE)不自动授权用户导入的论文、录音或商业资料。

## 补充建议

- 从一个真正重复、已有成功样例的流程开始；一次性小任务不必新增层级和模板。
- 用仓库副本演练重组，保存迁移清单、内容 hash、外部引用和回退方式；验收前后内容等价。
- 把检查写成具体标准：数字复算、源段核对、交付文件重开；不要只要求“审查质量”。
- 做一次无历史上下文的接续试验，并主动加入缺失输入、坏链接、失败检查和同名冲突，观察能否正确停下。

## 参考资料

- [仓库](https://github.com/RinDig/icm-architect)、[API 元数据](https://api.github.com/repos/RinDig/icm-architect)、[固定 README](https://raw.githubusercontent.com/RinDig/icm-architect/8bc2f5610d3843b3ffa31a142effe6b6337fef3c/README.md)。
- [方法正文](https://raw.githubusercontent.com/RinDig/icm-architect/8bc2f5610d3843b3ffa31a142effe6b6337fef3c/SKILL.md)、[链接脚本](https://raw.githubusercontent.com/RinDig/icm-architect/8bc2f5610d3843b3ffa31a142effe6b6337fef3c/scripts/links.py)、[索引脚本](https://raw.githubusercontent.com/RinDig/icm-architect/8bc2f5610d3843b3ffa31a142effe6b6337fef3c/scripts/index.py)、[引文脚本](https://raw.githubusercontent.com/RinDig/icm-architect/8bc2f5610d3843b3ffa31a142effe6b6337fef3c/scripts/quotes.py)。
