<!-- markdownlint-disable MD013 -->

# zero-to-mastery-ml：从数据处理到分类、回归与迁移学习

## 定位

[mrdbourke/zero-to-mastery-ml](https://github.com/mrdbourke/zero-to-mastery-ml) 是 Daniel Bourke 的机器学习与数据科学课程材料，包括 Notebook、练习、图示、数据和在线书。它与已收录的同作者 `pytorch-deep-learning` 是两个不同仓库，不能把后者的课程播放量、PyTorch 环境或维护日期归给本项目。

2026-11-29 采样：Jupyter Notebook daily **+4**，API 累计 **7,687 stars / 4,258 forks / 45 open issues**（含 PR），repository ID `210267713`。默认 `master` SHA `81492352d12d7a52caef57bba7744cbdc34af33f`，最新所见提交是 **2024-10-30** 的链接修复；Releases 列表为空。README “updated for 2025 onwards”是作者对材料的描述，不代表 2026 年环境已被验证。本轮非截断 tree 未见通用 LICENSE / COPYING，也未见依赖锁文件。

## 用法

按 README 顺序学习六步建模框架、NumPy、pandas、Matplotlib、scikit-learn，再进入心脏病表格分类、推土机价格回归与狗品种迁移学习，最后学习如何报告工作。先固定源码，再自行配置与记录隔离环境：

```sh
git clone https://github.com/mrdbourke/zero-to-mastery-ml.git
cd zero-to-mastery-ml
git checkout 81492352d12d7a52caef57bba7744cbdc34af33f
cd docs
jupyter lab
```

以上假定已安装 Jupyter 与所选章节依赖，不是本轮已运行成功的命令记录。`docs/` 内 Notebook 的 `../data/` 相对路径指向仓库数据目录；源码章节目录也有 v1、v2、video、OLD 等并存文件，应按 README 链接选择，避免混接不同教学阶段。

[在线书](https://dev.mrdbourke.com/zero-to-mastery-ml/)适合阅读；公开材料与链接到的付费课程、第三方数据及模型授权需分开。狗品种 v2 以 Colab 为目标，示例会挂载 Google Drive、获取数据和预训练模型，授权前先确认工作目录与数据范围。本轮未登录课程、挂载 Drive、下载数据 / 权重或运行 Notebook。

## 原理

六步框架依次组织问题定义、数据、评估、特征、建模和实验。数据处理工具、模型与评价指标服务于这个流程，而不是单独追求把 Notebook 跑到最后。

- **心脏病分类**：从结构化特征预测标签，比较多个分类器，再用搜索和交叉验证调参。所见 Notebook 会多次使用 `X_test` 比较模型 / KNN 参数；工程上它已参与选择，不能再当作完全未参与开发的最终独立测试集。示例不构成临床效能或医疗使用证据。
- **推土机回归 v2**：先展示对训练数据自身打分的局限，再重新读取 Train / Valid，按销售时间划分，构建预处理并以 RMSLE、MAE、R² 等评估。不要把前面的演示高分当验证结果。后续 `RandomizedSearchCV(cv=3)` 默认回归折叠也不自动保证时间前向验证，应按预测部署时间重设划分。
- **狗品种 v2**：使用 `tf.keras.applications.efficientnet_v2.EfficientNetV2B0` 的预训练视觉特征，配自定义分类头和数据管线。不能把旧版 MobileNet / TensorFlow Hub 路径、教学插图中的 EfficientNetB0 与 v2 实际模型混为一谈；该 v2 标题仍写 work in progress。

## 价值

适合学习如何把原始数据、分析、模型、误差和沟通串成完整实验。练习与端到端项目有助于发现路径、数据类型、缺失值、划分与指标问题，比只调用模型 API 更能建立基础。

课程完整度、README 推荐和历史输出不是就业、泛化能力或研究结论的保证。可交付成果应包括重跑环境、数据来源、预处理、保留测试集和失败分析。

## 风险边界

| 议题 | 已核事实与边界 |
| --- | --- |
| 环境新鲜度 | 最新所见默认提交为 2024-10-30，tree 未见依赖锁；当前 Python / pandas / sklearn / TensorFlow / Keras 组合需重新运行验证。 |
| 文件版本 | docs、章节、v1 / v2 / video / OLD 并存；本页算法观察限定所链接的固定 docs Notebook，不声称全仓逐单元审计。 |
| 独立评价 | 反复查看 test、随机折叠的时间顺序、预处理拟合范围和多轮选择都会影响结论，应按问题留出最终独立评估。 |
| 数据与权限 | 公开数据不等于任意用途授权；Colab / Drive、Kaggle、预训练模型和云计算各有数据、账户与资源边界。 |
| 教学与部署 | 心脏病分类是教学任务，推土机价格是历史竞赛数据，犬种分类也不代表通用视觉能力；均不能外推真实业务效果。 |
| 许可 | API license 空，完整所见 tree 未见通用 LICENSE / COPYING；公开可读与商业再分发、素材 / 数据 / 模型复用授权应分别确认。 |

## 补充建议

1. 选定一个章节版本，记录 Python / 包版本、固定 SHA、数据哈希及完整重跑顺序，先清空旧输出再运行。
2. 表格分类保留最终 holdout，调参仅用训练 / 验证；时间预测按时间前向分割，并把预处理放入每折训练流程。
3. 分别报告基线、误差分布、类别 / 时间切片、成本和失败样本；将作者保存输出与本机重跑结果分开标注。
4. 复用课程、数据或素材前补齐许可；个人或敏感资料不要直接替换到会挂载云盘 / 调用外部资源的示例中。

## 参考资料

- [仓库 API](https://api.github.com/repos/mrdbourke/zero-to-mastery-ml)、[固定 README](https://raw.githubusercontent.com/mrdbourke/zero-to-mastery-ml/81492352d12d7a52caef57bba7744cbdc34af33f/README.md)、[完整 tree](https://api.github.com/repos/mrdbourke/zero-to-mastery-ml/git/trees/81492352d12d7a52caef57bba7744cbdc34af33f?recursive=1)、[六步框架](https://raw.githubusercontent.com/mrdbourke/zero-to-mastery-ml/81492352d12d7a52caef57bba7744cbdc34af33f/docs/a-6-step-framework-for-approaching-machine-learning-projects.md)。
- 固定 Notebook：[心脏病分类](https://raw.githubusercontent.com/mrdbourke/zero-to-mastery-ml/81492352d12d7a52caef57bba7744cbdc34af33f/docs/end-to-end-heart-disease-classification.ipynb)、[推土机回归 v2](https://raw.githubusercontent.com/mrdbourke/zero-to-mastery-ml/81492352d12d7a52caef57bba7744cbdc34af33f/docs/end-to-end-bluebook-bulldozer-price-regression-v2.ipynb)、[狗品种 v2](https://raw.githubusercontent.com/mrdbourke/zero-to-mastery-ml/81492352d12d7a52caef57bba7744cbdc34af33f/docs/end-to-end-dog-vision-v2.ipynb)。本轮抽取源码单元核读，没有运行嵌入的结果。
- [在线书](https://dev.mrdbourke.com/zero-to-mastery-ml/)、[README 链接的免费前十小时视频](https://www.youtube.com/watch?v=r67SfaiYaDI)、[该视频 oEmbed](https://www.youtube.com/oembed?url=https://www.youtube.com/watch?v=r67SfaiYaDI&format=json)。标题 / 作者已核，未完整观看，也未将其当本日传播证据。
