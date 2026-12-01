<!-- markdownlint-disable MD013 -->

# Python-100-Days｜从 Python 基础到数据分析与机器学习

- 上游：[jackfrued/Python-100-Days](https://github.com/jackfrued/Python-100-Days)，repository ID `123458551`。
- 核验：2026-12-02（Asia/Shanghai）；Notebook daily **+41**；API 累计 **188,094 stars / 55,653 forks / 722 open issues**，issues 含 PR。本轮补建档案，不称今日新课程。
- 快照：master [`44b2575bf42a02d0a38d9dada3f60335c95c5ec2`](https://github.com/jackfrued/Python-100-Days/commit/44b2575bf42a02d0a38d9dada3f60335c95c5ec2)，2026-07-29 UTC；Releases 列表为空。分类：`AI 学习与教育资源`。

## 定位

这是中文 Python 学习材料，覆盖语言基础、办公文件、数据库、Web、采集、数据分析与机器学习。与本仓库 AI 主题直接相关的是 Day66–80 的数据处理及 Day81–90 的分类、回归、聚类、集成、神经网络和 NLP；不能将整个项目称为 LLM 训练课程。“100 天”是章节组织方式，不是学习效果或完成时长保证。[固定目录](https://github.com/jackfrued/Python-100-Days/blob/44b2575bf42a02d0a38d9dada3f60335c95c5ec2/README.md)

## 用法

零基础从 Day01–20 开始，已有 Python 基础者可转 Day66–80，再读 Day81–90。以下仅给出环境起点，本轮未安装依赖或执行课程：

```bash
git clone https://github.com/jackfrued/Python-100-Days.git
cd Python-100-Days
git checkout 44b2575bf42a02d0a38d9dada3f60335c95c5ec2
python -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab numpy pandas matplotlib scikit-learn
jupyter lab
```

激活命令适用于 macOS / Linux；Windows 按本机 shell 激活。这不是上游测试过的版本锁；XGBoost、数据库、Web 等章节另有依赖。课程是 Markdown、代码和资源集合，无统一应用入口；数据集按章节另行准备。[环境章节](https://github.com/jackfrued/Python-100-Days/blob/44b2575bf42a02d0a38d9dada3f60335c95c5ec2/Day66-80/67.环境准备.md)

## 原理

材料按“语言与工程基础 → 数组 / 表格 / 可视化 → 模型与评价 → 小项目”组织。kNN 章节先手写距离与投票，再切换到 scikit-learn，展示训练 / 测试划分、混淆矩阵及训练集上的五折 GridSearchCV，适合理解算法、接口与评价口径。[kNN 章节](https://github.com/jackfrued/Python-100-Days/blob/44b2575bf42a02d0a38d9dada3f60335c95c5ec2/Day81-90/82.k最近邻算法.md)

Titanic 实战串联缺失值、类别编码、特征工程、随机森林 / XGBoost、预测文件与 Web 接口。已有输出是上游示例，本轮没有重新得到其分数。[实战章节](https://github.com/jackfrued/Python-100-Days/blob/44b2575bf42a02d0a38d9dada3f60335c95c5ec2/Day81-90/90.机器学习实战.md)

## 价值

- 为 AI 初学者补齐 Python、数据清洗和经典 ML 基础，便于之后阅读训练代码。
- 手写实现与库接口并列，适合逐行解释、修改假设和对照结果。
- 数据到接口的连贯示例可作课程练习，生产化仍需完善环境、评价和服务。

## 风险边界

- **预处理与验证划分有具体问题。** Titanic 先对整个带标签表 `df` 做 `scaler.fit_transform`，再划分训练 / 验证集，使验证数据参与缩放参数估计；提交阶段又对 `test` 重新 `fit_transform`，推理不再沿用训练变换。应先划分，仅在训练集拟合填补、缩放与编码，再对验证 / 测试集应用相同变换；用 Pipeline 把预处理放进 CV。这是静态发现，未量化对示例分数的影响。
- **教程命令不是完整环境。** 环境章节保留 Python 3.7 等历史示例；完整非截断 tree 中未见统一 requirements / 环境锁。仓库可读不证明所有旧 API 和资源均可运行。
- **服务示例需独立完善。** 实战后半段 Flask `/predict` 用于演示调用关系，不能据此认定具备认证、输入约束、训练同款预处理或部署可靠性。
- **授权信息有缺口。** API license 为 null，当前完整 tree 未见通用 LICENSE，根说明也未给统一许可。公开可读不证明可任意复制、改编或商业再分发；使用具体内容前确认上游授权范围。[元数据](https://api.github.com/repos/jackfrued/Python-100-Days)

## 补充建议

以一个章节建立独立环境和可重复练习：固定源码、解释器与依赖，记录数据来源 / 哈希，先跑基线再修改。Titanic 应先重构预处理，再保留独立验证集；不要把反复 Kaggle 提交成绩当从未参与选择的最终评估。本轮只抽样核根说明、环境、kNN 和 Titanic，未完整审阅百章、下载数据、运行 notebook 或提交预测。

## 参考资料

- [官方 Notebook daily](https://github.com/trending/jupyter-notebook?since=daily)：本轮上榜信号。
- [发行列表 API](https://api.github.com/repos/jackfrued/Python-100-Days/releases?per_page=1)、[固定完整 tree](https://api.github.com/repos/jackfrued/Python-100-Days/git/trees/44b2575bf42a02d0a38d9dada3f60335c95c5ec2?recursive=1)：版本、结构与许可文件核对；技术原文见各节。
