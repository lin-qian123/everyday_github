<!-- markdownlint-disable MD013 -->

# Avoid AI Writing：写作规则、局部改写与保留检查

核查日期：2026-12-26（Asia/Shanghai）。上游 [conorbronsdon/avoid-ai-writing](https://github.com/conorbronsdon/avoid-ai-writing)，repository ID 1174224707；累计 stars / forks / open issues **7,053 / 602 / 16**，MIT。本轮JavaScript daily **+42**。正式 **3.43.0 / 4bb8904** 发布于12-24 00:18:42 UTC；固定main **31c6a9a** 领先3次提交，含语料结论范围、style脚本与文档修订。本文只核读公开资料，未安装、启用skill、处理用户草稿或复跑评测。

## 定位

项目用写作规则指导Agent删去空泛修饰、模糊来源和重复结构，同时提供本地确定性检测器、改写前后保留检查与差异报告。适用于英文README、文档和文章的编辑辅助；规则与检测器主要按英文校准，其他语言社区版本独立维护。

它提供rewrite、detect、edit与structure四种模式。rewrite默认最多两次编辑；detect只报告；edit局部修改散文文件并拒绝源码、配置及生成数据；structure只看文章组织，不给分、不改写，并跳过文档 / 发行说明的固定骨架。输出分数不能裁定作者身份。

## 用法

[安装说明](https://github.com/conorbronsdon/avoid-ai-writing/blob/31c6a9aab87c6dcb17a42d1769d351613b4e2751/README.md)区分完整skill目录、带脚本插件、仅规则移植和npm检测器。完整目录依赖规则引用，不能只复制入口。Cursor移植版不带检测脚本；插件目录版也可能只走模型人工判断，报告须说明检测器是否实际运行。

独立检测器要求Node.js18+；[npm元数据](https://registry.npmjs.org/avoid-ai-writing-detector/3.43.0)确认3.43.0。以下命令仅为可复现的固定版本入口，本轮未运行：

~~~bash
npx --package avoid-ai-writing-detector@3.43.0 avoid-ai-writing draft.md
~~~

该命令按需获取包并读取草稿，执行前应审查环境与材料。它输出JSON而不改写；npm包只包含运行时与CLI，不包含仓库scripts工具。想比较原稿和修改稿，需要完整源码中的validator；Agent的blog / docs等profile也不能直接当作检测器context参数，docs映射technical、blog映射general。

## 原理

人工可读规则表、模型编辑判断和确定性引擎分工不同。README列78个规则类别与引擎59种type，两者计数口径不同；部分规则只有编辑判断，不对应分数。引擎组合词汇、句式和文体信号，输出0–100分及分类字段；字段名看似概率也不代表对当前模型 / 语言校准过的作者概率。

[检测器文档](https://github.com/conorbronsdon/avoid-ai-writing/blob/31c6a9aab87c6dcb17a42d1769d351613b4e2751/detector/README.md)区分plain与rendered-markdown、context和gate。gate默认按每文件finding数量设阈值6，并不按作者概率判定；它不运行需要原稿与修改稿的保留检查。

## 价值

价值在于让编辑意见可定位、可比较：指出无来源推断、过度修饰或重复，保留原有论点与作者声音。确定性检测有助于复查同一规则是否仍触发，diff与保留检查有助于找出误改，人工仍需核事实和语义。

[语料页](https://github.com/conorbronsdon/avoid-ai-writing/blob/31c6a9aab87c6dcb17a42d1769d351613b4e2751/corpus/README.md)公开了效果限制：所列HC3 / RAID历史测量的文档级合并ROC-AUC为0.623，段落级为0.501；另一些模型切片的结果不同。这些是项目报告的特定语料、模型年代与预处理条件，既非本轮复现，也不能外推今天所有模型。main最新提交进一步限定了相关结论的范围。

## 风险边界

- **作者归因与误报。** 人也会写出这些句式，第二语言、文体和任务会改变分布。不能将分数、分类或某个词作为学术诚信、招聘或出版归因的单独证据；低分也不证明事实正确。
- **语料与统计。** HC3来自2022年ChatGPT，RAID来自2024年及更早机器文本；合并human类还含书籍和维护者文章。某些合并lift并非同题同来源对照；0.60–1.50的区间不支持明确方向，不应据旧词表宣称普遍识别能力。
- **保留检查有限。** [保留文档](https://github.com/conorbronsdon/avoid-ai-writing/blob/4bb8904c437c0cdaa54c40e40f37c4860a93b674/docs/preservation-validator.md)包含代码、链接、结构检查与数字 / 单位 / 条件等提示；后者依赖有限句式、匹配词和单位表，转换与新增 / 删除断言可漏过。通过检查不证明含义、否定、因果和不确定性都未变。
- **宿主与材料。** [隐私说明](https://github.com/conorbronsdon/avoid-ai-writing/blob/31c6a9aab87c6dcb17a42d1769d351613b4e2751/PRIVACY.md)称skills包没有开发者服务器、遥测或内置MCP，Node检查本地执行；但交给ChatGPT / Codex / Claude的文本仍按宿主政策处理。独立avoid-ai-writing-mcp是另一个仓库，不能与本包合并认定。
- **版本与风格。** npm3.43.0、主线规则和不同插件副本并非必然相同。统一删词可能伤害专业定义、引文和个人风格；英语校准也不直接证明中文效果。

## 补充建议

先用detect报告候选，再由作者选择修改。对同一语言和文体建立含人工原稿的盲评样本，分别记可读性、事实保留、误报与漏报；固定包、规则和宿主版本。对数字、单位、限定条件、否定、引文和URL逐项核对最终稿；需要留下可审查差异时使用原稿 / 最终稿与edit receipt，避免只保存分数截图。

## 参考资料

- [正式3.43.0](https://github.com/conorbronsdon/avoid-ai-writing/releases/tag/v3.43.0)、[tag与main比较](https://github.com/conorbronsdon/avoid-ai-writing/compare/4bb8904c437c0cdaa54c40e40f37c4860a93b674...31c6a9aab87c6dcb17a42d1769d351613b4e2751)
- [固定README](https://github.com/conorbronsdon/avoid-ai-writing/blob/31c6a9aab87c6dcb17a42d1769d351613b4e2751/README.md)、[package manifest](https://github.com/conorbronsdon/avoid-ai-writing/blob/31c6a9aab87c6dcb17a42d1769d351613b4e2751/package.json)
- [仓库API](https://api.github.com/repos/conorbronsdon/avoid-ai-writing)、[MIT](https://github.com/conorbronsdon/avoid-ai-writing/blob/31c6a9aab87c6dcb17a42d1769d351613b4e2751/LICENSE)
