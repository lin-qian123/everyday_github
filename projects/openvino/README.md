<!-- markdownlint-disable MD013 -->

# OpenVINO｜模型优化与异构推理工具链

## 定位

OpenVINO 是模型转换、图优化与推理运行工具链，通过统一 API 对接 CPU、GPU、NPU 等具体后端。适合已有模型的本地部署与硬件选型；运行时、量化工具、GenAI 管线和 Model Server 属于相关但不同的组件，不能把它们的能力和版本合并看待。

- 上游：[openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino)，仓库 ID `153097643`，创建于 2018 年；本轮原位刷新既有指南。
- 2026-12-02（Asia/Shanghai）：综合 daily **+165**；API 累计 stars / forks / open issues（含 PR）为 **13,465 / 4,024 / 1,278**。[API](https://api.github.com/repos/openvinotoolkit/openvino)
- 最新非预发行版：[2026.5.0](https://github.com/openvinotoolkit/openvino/releases/tag/2026.5.0)，2026-11-30 15:09:28 UTC；PyPI 同版要求 Python **3.11+**。[包元数据](https://pypi.org/pypi/openvino/2026.5.0/json)
- 本页源码例子改为 2026.5.0 tag commit `f36b4c17f38cabca6d928606a1a0c996698fa5eb`；master 另为 [`c890661014fc58be1fd088ae8dec142df74e4fdb`](https://github.com/openvinotoolkit/openvino/commit/c890661014fc58be1fd088ae8dec142df74e4fdb)，12-01 UTC。`2026` 文档站会更新，PyPI 元数据不是 wheel 内容验证。分类：`模型、训练与推理基础设施`。

## 用法

下面从已有本地模型开始；本轮没有安装依赖、下载权重或运行推理。

```bash
python -m pip install openvino==2026.5.0
```

```python
import numpy as np
import openvino as ov

core = ov.Core()
print(core.available_devices)
model = core.read_model("model.xml")  # 同目录准备匹配的权重文件
compiled = core.compile_model(model, "CPU")
input_data = np.load("input.npy")   # 事先按模型约定准备
outputs = compiled({0: input_data})
```

这是单输入模型示意；实际须核输入名、shape、dtype、布局、预处理与输出语义。ONNX 等格式可由相应 frontend 读取，PyTorch / TensorFlow 等模型按转换流程处理。先列出设备，再选确实可用的 CPU / GPU / NPU；`available_devices` 有设备不保证目标模型所有算子、精度和动态 shape 都可编译运行。[README](https://github.com/openvinotoolkit/openvino/blob/f36b4c17f38cabca6d928606a1a0c996698fa5eb/README.md)、[设备查询样例](https://github.com/openvinotoolkit/openvino/blob/f36b4c17f38cabca6d928606a1a0c996698fa5eb/samples/python/hello_query_device/hello_query_device.py)

## 原理

frontend 把框架格式读入统一模型表示，公共变换和低精度变换处理图，再由设备 plugin 编译、执行，runtime 以统一接口管理请求。CPU / GPU / NPU 是具体执行设备，AUTO、HETERO 与自动 batching 则是设备选择、异构分配或请求组织方式；它们不自动解决模型兼容与业务时延目标。[开发结构](https://github.com/openvinotoolkit/openvino/blob/f36b4c17f38cabca6d928606a1a0c996698fa5eb/docs/dev/index.md)、[设备与模式](https://docs.openvino.ai/2026/openvino-workflow/running-inference/inference-devices-and-modes.html)

2026.5 发行说明将缓存 / 推测解码、视觉编码器 LoRA 等列在 GenAI，将视频 / 音频端点列在 Model Server。量化、压缩与生成式应用另涉及 NNCF、Tokenizers、GenAI 等生态组件。通用推理 runtime 能加载模型，不代表已经拥有完整聊天模板、采样、KV-cache 调度和对外认证服务；要按实际组合固定版本。

## 价值

- 对 Intel 平台部署，提供同一模型在不同后端和执行策略间进行工程比较的入口。
- 将模型格式、图编译与应用调用分层，便于定位转换失败、算子缺失或运行误差。
- 成熟的样例、性能文档和生态集成降低起步成本；“可运行”“更快”和“满足精度 / P95 时延”仍应分项验收。

## 风险边界

- **升级与预览须分开。** 2026.5 不再发布 Python 3.10 包；2026 迁移项还含移除 `openvino.runtime`、`Type.undefined`，应改用 `openvino`、`Type.dynamic`。GGUF frontend、GPU BF16、NNCF U3 / QAD 和 genai-cli 被标为 Preview，不能因 runtime 装好便视为所有模型、后端与组件都可用。新增模型 / 缓存 / 推测解码是上游支持声明，本轮未复现实验。[2026.5 发行说明](https://github.com/openvinotoolkit/openvino/releases/tag/2026.5.0)
- **吞吐分母要对齐。** 官方性能页将 GenAI 吞吐定义为首 token 之后的 token 速率，不能当作端到端生成时间。比较时应另记模型加载、编译 / 缓存、TTFT、输入输出长度、batch、功耗和任务质量，不能只引用 tok/s。[性能口径](https://docs.openvino.ai/2026/about-openvino/performance-benchmarks.html)
- **量化与动态形状需要回归。** 相同模型名不代表相同权重、图变换和输入布局；先对照原框架数值及真实验证集，再比较速度。不能把 Intel 设备结果外推到任意 CPU / GPU，或把本机设备名称当作驱动可用性证明。
- **本地推理与遥测分开。** 官方遥测页写默认采集匿名使用 / 错误等数据，列出转换、下载与优化等工具，支持 `opt_in_out --opt_out`；这不证明每次 runtime 推理都会上传输入，也不代表关闭该开关就覆盖所有第三方组件。实际部署按所装组件和网络记录核验。[遥测说明](https://docs.openvino.ai/2026/about-openvino/additional-resources/telemetry.html)
- **软件许可不覆盖所有模型。** 本仓库为 Apache-2.0，第三方依赖、权重、数据集和服务仍需分别核；服务化还要配置自己的认证、配额和不可信模型输入边界。[LICENSE](https://github.com/openvinotoolkit/openvino/blob/f36b4c17f38cabca6d928606a1a0c996698fa5eb/LICENSE)、[安全报告入口](https://github.com/openvinotoolkit/openvino/blob/f36b4c17f38cabca6d928606a1a0c996698fa5eb/SECURITY.md)

## 补充建议

记录模型与权重哈希、OpenVINO / 驱动版本、设备、shape、精度、线程和缓存状态；对原框架 / OpenVINO 建立同输入数值及任务指标对照，再做冷 / 热启动、单请求延迟和并发吞吐测量。LLM 额外固定 tokenizer、聊天模板与采样条件。升级时先在独立环境迁移 Python、namespace 与模型格式，再按组件分别测量。本轮核 API、根目录与少量 tag 固定文件、文档和 PyPI 元数据，未审计全仓、下载 / 验签 wheel、安装、推理或服务化，不构成数值、性能或硬件适配验收。

## 参考资料

- [2026.5.0 发行说明](https://github.com/openvinotoolkit/openvino/releases/tag/2026.5.0)、[tag ref](https://api.github.com/repos/openvinotoolkit/openvino/git/ref/tags/2026.5.0)
- [发行列表](https://github.com/openvinotoolkit/openvino/releases)；固定源码、官方文档与包元数据见各节。
