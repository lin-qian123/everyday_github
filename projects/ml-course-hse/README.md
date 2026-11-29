<!-- markdownlint-disable MD013 -->

# ml-course-hse：用理论、作业与校准实验学习机器学习

## 定位

[esokolov/ml-course-hse](https://github.com/esokolov/ml-course-hse) 是 HSE 计算机学院面向应用数学与信息学本科课程的机器学习资料，主要为俄文，包含讲义、研讨课 notebook、理论 / 编程作业和历史视频。

2026-11-30：Jupyter Notebook daily **+2**；API 累计 **4,047 stars / 1,260 forks / 28 open issues**（含 PR），repository ID `67353330`。默认 `master` SHA `17b411732aeb9a79c92c69451ea1c26bdb2ee57e`，提交日 11-27；Releases 空，API license 空。它是本轮新建档的低增星教学样本，不是本日新课发布或高热度证明。

## 用法

根 README 的主要资料链接仍指向 **2016-fall**，视频入口是 2020/21 与 2018/19；完整 tree 已有 **ml1-2026-fall** 与 **ml1-2026-spring**。先选定学期，保持讲义、研讨课、作业、数据和配套 `.py` 来自同一目录。

```sh
git clone https://github.com/esokolov/ml-course-hse.git
cd ml-course-hse
git checkout 17b411732aeb9a79c92c69451ea1c26bdb2ee57e
# 先读 ml1-2026-fall 下的讲义与 notebook 导入，再建立独立环境。
```

本轮非截断 tree 有 1,561 项，未见通用 LICENSE / COPYING、依赖 manifest 或环境锁。不能把以下学习顺序写成已验证的一键环境：

1. 从当前学期的 NumPy、pandas / Polars 与线性回归研讨课入手，逐步到梯度下降、分类、树和集成。
2. 梯度下降作业的 `descents.py`、`linear_regression.py` 多处为 `NotImplementedError` / TODO；这是待完成骨架，需按题意实现后再运行比较。
3. `sem07-calibration.ipynb` 还导入 KaggleHub、`sklearn.frozen.FrozenEstimator` 与多种校准 / 绘图库；旧 sklearn 或仅装基础四件套不保证可运行。根据导入检查兼容版本，保存解析环境与数据 hash。

KaggleHub 调用会下载数据；先核数据条款、网络 / 缓存位置及使用目的。本轮只读取 notebook 源码，未执行单元、下载独立数据集或复核原有输出。

## 原理

课程将损失函数、线性模型、优化算法、模型选择与集成拆开练习。梯度下降作业将学习率策略、优化器与模型 / 损失接口分离，适合自己实现 MSE 梯度、解析解和不同下降方法，并用有限差分或已知解核验。

当前秋季校准 notebook 使用 rice 分类数据，按 60% / 20% / 20% 分训练、校准和测试，使用分层抽样与固定种子；StandardScaler 只在训练集拟合。比较 ROC-AUC、LogLoss、Brier 与可靠性曲线，帮助区分排序能力和概率可信程度。

需要看懂具体代码路径：未校准 SVC 将测试 decision score 用该测试集的 min / max 缩放，仅是演示映射，不能当可部署概率校准。二分类 `CalibratedClassifierCV(model, cv=3).fit(X_cal, y_cal)` 会在校准集内部重新交叉训练，不是冻结训练集模型后仅校准；多分类段则显式使用 `FrozenEstimator(clf)`。两段实验训练方案不同，不能只按曲线高低比较算法。

多分类段把 one-hot 标签 / 预测展平后计算 Brier；跨类别平均的尺度应与报告定义一致。后续 Beta / Spline 等段还有在训练预测上拟合的路径，需重新设计独立校准和最终测试，不能把教学输出当严格可比的算法排名。

## 价值

适合愿意读俄文 / 核对译文、希望从推导到实现而非只调用 API 的学习者。多个学期可以观察教材演化，当前校准示例也适合建立“区分度好是否就能相信概率”的实作讨论。

本轮没有给整套课程打质量分，也没有重跑示例。旧视频、近期上传和 GitHub stars 分别证明资料存在、活动与关注，不能代替学习成效或业务泛化证据。

## 风险边界

| 议题 | 已核事实与限制 |
| --- | --- |
| 学期漂移 | README 默认旧入口与当前目录不同；旧视频不证明 2026 作业接口一致。 |
| 作业骨架 | `NotImplementedError` 是学生需实现的部分；公开仓库不等于交付了全部参考解。 |
| 环境 | 未见统一依赖 / 环境锁；FrozenEstimator、校准扩展包和 notebook 状态都需独立核。 |
| 评价 | 校准 notebook 有不同训练 / 校准路径及多方法 test 比较；反复据 test 选方法后，应另留最终 holdout。随机分层拆分也不能直接用于有时间或实体相关性的数据。 |
| 指标 | ROC-AUC 是排序指标；测试集 min-max 映射不是部署校准。Brier 的二分类 / 展平多分类尺度和 ECE 分箱也需注明。 |
| 数据与许可 | Kaggle 等外部数据另有条款；API 未识别许可且 tree 未见通用授权文件，不能默认可任意再分发讲义、代码或视频。 |

## 补充建议

1. 建当前学期的学习清单，先做最小数据上的梯度 / 解析解 / 优化收敛核验，再做完整作业。
2. 为单个 notebook 固定独立环境与数据版本，重启 kernel 后从头执行，保存真正重跑结果与失败记录。
3. 校准实验统一训练基模型、独立校准 / 验证 / 测试边界，记录模型是否冻结与指标定义；用额外 holdout 做最终评价。
4. 译文保留数学符号、假设和原文位置；发布改编材料前向作者核授权，不把公开可读当许可。

## 参考资料

- [仓库 API](https://api.github.com/repos/esokolov/ml-course-hse)、[Releases](https://github.com/esokolov/ml-course-hse/releases)、[固定 README / 视频入口](https://raw.githubusercontent.com/esokolov/ml-course-hse/17b411732aeb9a79c92c69451ea1c26bdb2ee57e/README.md)。
- 固定目录：[2026 秋季](https://github.com/esokolov/ml-course-hse/tree/17b411732aeb9a79c92c69451ea1c26bdb2ee57e/ml1-2026-fall)、[2026 春季](https://github.com/esokolov/ml-course-hse/tree/17b411732aeb9a79c92c69451ea1c26bdb2ee57e/ml1-2026-spring)。
- 固定作业：[descents.py](https://raw.githubusercontent.com/esokolov/ml-course-hse/17b411732aeb9a79c92c69451ea1c26bdb2ee57e/ml1-2026-fall/homework-practice/homework-practice-02-gd/descents.py)、[linear_regression.py](https://raw.githubusercontent.com/esokolov/ml-course-hse/17b411732aeb9a79c92c69451ea1c26bdb2ee57e/ml1-2026-fall/homework-practice/homework-practice-02-gd/linear_regression.py)、[校准 notebook 源码](https://raw.githubusercontent.com/esokolov/ml-course-hse/17b411732aeb9a79c92c69451ea1c26bdb2ee57e/ml1-2026-fall/seminars/sem07-calibration.ipynb)。
- [README 关联的 2020 入门视频](https://www.youtube.com/watch?v=HytWgel76rY)；本轮只核标题 / 作者、日期和累计播放，未完整观看。
