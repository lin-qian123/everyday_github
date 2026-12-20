<!-- markdownlint-disable MD013 -->

# GNM：从参数化头部到单目视频表情重建

## 定位

[google/GNM](https://github.com/google/GNM) 是Google公开的参数化人体模型生态，目前包含 **GNM Head头部几何模型** 和 **GNM Prediction推断 / 拟合组件**。它输出网格、几何参数和表情系数，适用于数字人、动画与视觉研究；全身模型属于后续路线，不能把当前头部能力写成完整人体重建。

2026-12-21核查：repository ID **1189671154**，main为 `90ba15b0d4ab97c32414a363463f66e8e9215b18`；源码包 `google-gnm` 版本 **3.0.0**，几何 / 感知checkpoint使用 **v4** 命名，两者不是同一版本轴。README记录Prediction在12-17公开；当前GitHub发行列表仅有标为预发行的网站媒体和OpenXR avatar资产，不把它们当作Python稳定发行。[固定README](https://github.com/google/GNM/blob/90ba15b0d4ab97c32414a363463f66e8e9215b18/README.md)、[包配置](https://github.com/google/GNM/blob/90ba15b0d4ab97c32414a363463f66e8e9215b18/pyproject.toml)。

## 用法

先准备Python **3.12+** 的独立环境；文档测试版本为3.12 / 3.13。以下固定本轮源码并安装带渲染器的Prediction组件，本轮未执行：

```bash
git clone https://github.com/google/GNM.git
cd GNM
git checkout 90ba15b0d4ab97c32414a363463f66e8e9215b18
python -m venv .venv
source .venv/bin/activate
python -m pip install -e ".[predict-all]"
```

Mitsuba默认CPU渲染需要LLVM；macOS须另装LLVM并按上游设置 `DRJIT_LIBLLVM_PATH`，视频示例需要PATH中的ffmpeg。使用NVIDIA GPU渲染、JAX计算设备和GLR / GMR推断后端是不同配置项，不能凭安装torch推断整条管线已经GPU加速。

- 只生成平均头部或采样表情：按[Shape入门](https://github.com/google/GNM/blob/90ba15b0d4ab97c32414a363463f66e8e9215b18/gnm/shape/README.md)加载 `gnm_numpy.GNM.from_remote(...)`，再导出OBJ。
- 从授权人像 / 视频提取参数：按[Prediction入门](https://github.com/google/GNM/blob/90ba15b0d4ab97c32414a363463f66e8e9215b18/gnm/prediction/README.md)依次试GLR、GMR、Fitter，最后按需要映射OpenXR；先测一张单人脸，再扩展视频。
- `from_remote` 会在首次使用时下载权重；GLR大 / 小模型约1.6 GB / 33 MB，GMR约1.9 GB，另有几何和映射模型。Prediction默认缓存到 `~/.cache/gnm/prediction/`，Shape缓存独立；离线部署要先准备对应文件并使用本地加载接口。

## 原理

Head将identity、expression、颈部 / 眼球旋转和全局位移分开控制，提供皮肤、眼、牙齿与舌头的几何及NumPy、JAX、PyTorch、TensorFlow实现。

Prediction的 **GLR** 从裁剪脸部预测729个二维关键点及不确定性；**GMR** 从单帧预测初始头部参数；**JAX Fitter** 用关键点重投影、参数先验、解剖约束、碰撞和时间平滑细化，可在多图或整段视频中共享identity；**OpenXR Mapper** 输出68个表情参数。单帧回归、视频跟踪、离线优化和下游实时驱动是不同阶段。

模型卡原始GLR输出 `landmarks_variances` 是像素平方，Python预测接口的 `sigmas` 是其平方根；GMR原始旋转矩阵经接口转换为轴角，平移单位为米。读取输出必须连同接口层级和坐标系，不能只抄张量形状。[GLR模型卡](https://github.com/google/GNM/blob/90ba15b0d4ab97c32414a363463f66e8e9215b18/gnm/prediction/models/cards/glr_head_v4_0.md)、[GMR模型卡](https://github.com/google/GNM/blob/90ba15b0d4ab97c32414a363463f66e8e9215b18/gnm/prediction/models/cards/gmr_head_v4_0.md)。

## 价值

- 将几何模型、单目估计、优化和标准表情映射放进同一生态，减少跨模型拼接。
- 多框架Shape与可下载感知checkpoint便于做本地实验、比较初始化与优化收益。
- 参数输出比单纯渲染视频更便于接入可编辑动画和XR角色，但目标角色仍需合适rig和重定向。

本轮只核公开文档、模型卡和指定源码，未安装、推断、计时或制作可验收动画。

## 风险边界

1. **自报评价有特定分母。** 两张模型卡基于149名受试者、7,282段多视角工作室序列；GLR报告52,283帧上的frame-level MPPE 2D，GMR用sequence-level MPPE 2D。二维像素误差不能直接当作三维毫米误差，也不能直接跨两种聚合比较；人群切片不覆盖所有实际人群与拍摄条件。
2. **单脸与遮挡限制。** 回归器本身面向单张裁剪人脸，视频需检测 / 跟踪 / 平滑；远脸、侧背脸、遮挡、相机内参与域外角色要单独测。模型卡不支持生物识别监控或医学诊断。
3. **训练数据说明是上游声明。** 文档称仅用获同意或合成数据，并称参数不是唯一身份标识；本轮未审查原始训练数据或独立隐私测试。实际输入照片、视频及导出的头部仍须取得相应授权。
4. **演示素材不能代替实拍验收。** [Prediction展示页](https://google.github.io/GNM/prediction/)页脚注明其展示图片由Nano Banana 3生成、视频由Gemini Omni生成。画面漂亮和页面宣称域外泛化不能证明用户自己的真实素材已通过测试；Prediction专门技术报告仍标coming soon，不能用Head报告代替。
5. **开源与可复现分开。** 根代码及两张感知模型卡均标Apache-2.0；外部avatar、输入素材和下游资产仍核各自来源。固定源码不自动固定远程权重、未锁依赖或运行设备；本轮未下载模型、媒体、发行资产或验证其内容。

## 补充建议

用明确获授权的一张图和一段短视频建立记录：源码SHA、checkpoint版本 / 哈希、检测方式、裁剪与相机内参、设备、内存 / 磁盘、分阶段耗时、失败帧和输出坐标系。先核GLR关键点，再比较GMR与Fitter，最后人工检查口腔、眼睛、遮挡与角色重定向；把参数稳定性和最终动画观感分别验收。

作为自部署服务，另记录上传权限、素材保留与删除、缓存预热、并发 / 超时和费用。当前无本轮运行结果，不将文档的“本地运行”扩展成零网络或吞吐保证。

## 参考资料

- [仓库API](https://api.github.com/repos/google/GNM)
- [固定生态README](https://github.com/google/GNM/blob/90ba15b0d4ab97c32414a363463f66e8e9215b18/README.md)
- [固定Prediction指南](https://github.com/google/GNM/blob/90ba15b0d4ab97c32414a363463f66e8e9215b18/gnm/prediction/README.md)
- [固定Shape指南](https://github.com/google/GNM/blob/90ba15b0d4ab97c32414a363463f66e8e9215b18/gnm/shape/README.md)
- [GLR模型卡](https://github.com/google/GNM/blob/90ba15b0d4ab97c32414a363463f66e8e9215b18/gnm/prediction/models/cards/glr_head_v4_0.md)
- [GMR模型卡](https://github.com/google/GNM/blob/90ba15b0d4ab97c32414a363463f66e8e9215b18/gnm/prediction/models/cards/gmr_head_v4_0.md)
- [项目展示与报告状态](https://google.github.io/GNM/prediction/)
