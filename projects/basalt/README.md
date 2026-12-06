<!-- markdownlint-disable MD013 -->

# basalt：面向 NVIDIA Blackwell 的本地推理与兼容 API

- 上游：[jesdga95/basalt](https://github.com/jesdga95/basalt)，repository ID `1407972121`；分类：模型、训练与推理基础设施。
- 核查：2026-12-07（Asia/Shanghai）；综合 / C++ daily **+304**，API 累计 **3,381 stars / 608 forks / 306 open issues**，后者含 PR。
- 版本：最新 GitHub 正式发行 **v0.7.0**，tag commit `bf55f01d0fcaa512f683524e24eaae744f4209d8`，发布 2026-12-06 UTC；main `c12e85b59740e08b3ef54173d49669e72ff1420a` 已有日期为 12-06 的 0.7.1 changelog，本次未取得对应正式 Release。
- 证据：2,312 项非截断 tree，固定 README、平台、配置、security、基准 / 质量方法和 changelog 抽查；未编译、取模型、运行服务或复测数据。

## 定位

Basalt 是从 Strata 派生、针对 Blackwell 优化的本地推理引擎，支持多个指定模型、`.basalt` 文件和 OpenAI / Anthropic 兼容服务。其适用设备明显收窄，以换取专门的 CUDA 内核、内存布局与调度优化。[固定 README](https://raw.githubusercontent.com/jesdga95/basalt/c12e85b59740e08b3ef54173d49669e72ff1420a/README.md)

适合已有目标 NVIDIA 设备、能够固定软件与模型版本并自行回归的用户。它不是所有 NVIDIA 卡、Apple / AMD 设备或任意 GGUF 模型的直接替代品。

## 用法

1. 核对[平台说明](https://raw.githubusercontent.com/jesdga95/basalt/c12e85b59740e08b3ef54173d49669e72ff1420a/docs/platforms.md)：主要为 Linux / Windows x64 的 Blackwell `sm_120`，另有 DGX Spark / GB10 `sm_121` 路径；Windows on Arm 需源码构建。主线要求 CUDA 13、Python 3.12+、CMake 3.24+，Linux GCC 13+。
2. 先决定采用 [v0.7.0](https://github.com/jesdga95/basalt/releases/tag/v0.7.0)制品，还是为验证主线修复固定完整 SHA 编译；两条路径分别记录，勿把主线文档直接当发行能力。本次固定主线构建形状为：

   ```sh
   git clone https://github.com/jesdga95/basalt
   cd basalt
   git checkout c12e85b59740e08b3ef54173d49669e72ff1420a
   cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DBASALT_MODELS=all
   cmake --build build -j
   python -m venv .venv
   .venv/bin/python -m pip install -r requirements.txt
   ```

   该示例用于 Linux / 合适工具链，未在本轮执行；Windows 的 Ninja / VS 环境另按文档设置。
3. 单独取得支持的模型 pack，核模型许可、revision、hash、RAM 与显存。设置 `basalt_config.json` 的 `version: 2`、模型路径、可见 GPU 与服务端口，再运行 `bin/basalt serve --config basalt_config.json`。单卡可用 `gpu: "0"`；不要照抄 README 的双卡 `"0,1"`。
4. 先保留默认 `127.0.0.1`，以短请求检查输出与取消，再验证工具、长上下文、多会话和恢复。仅能连通接口还不足以认定客户端全部语义兼容。

## 原理

MoE 的路由 expert 可分布在主卡、受支持 peer GPU 与 RAM，冷 expert 的路径由模型与配置决定；dense 模型有另一种资源需求。`.basalt` 封装权重及相关元数据，量化、KV 和 drafter 的组合须按模型选，不是统一的“四位就等价”。

continuous batching 让多个请求按 KV pool 可用空间进入 slot，结合 prompt 读取、解码与抢占。0.7.0 将其推广到更多模型，但 ERNIE / GLM 仍单请求；主线还涉及更多修复。总 tok/s、单用户 tok/s 与最慢首 token 延迟必须分别报告。[调度说明](https://raw.githubusercontent.com/jesdga95/basalt/c12e85b59740e08b3ef54173d49669e72ff1420a/docs/architecture/continuous.md)

Python 层负责兼容 API 和配置，C++ / CUDA 层执行推理；代码、pack、driver 与 server 都影响可复现性。

## 价值

- 为 Blackwell 的多种模型提供统一服务与工具链，便于在既有 API 客户端中做受控替换。
- 公开社区 run 的 JSON、测量预设和质量方法，方便追问数据条件，而非只比较宣传数字。
- 提供 RAM / peer 分层与并发管理，对显存受限的设备有实验价值；不代表能避免系统 RAM、带宽和资源争用成本。

## 风险边界

1. **正式版和主线存在实质差异。** [0.7.1 主线说明](https://raw.githubusercontent.com/jesdga95/basalt/c12e85b59740e08b3ef54173d49669e72ff1420a/docs/changelog/0.7.1.md)记载 0.7.0 的旧 Qwen4 pack 长 prompt 丢尾、Inkling RAM expert 输出异常、64 请求崩溃等修复；旧 pack 与当前 pack 的触发条件不同。它们是上游报告，未由本轮复现，也不能写成 v0.7.0 已包含修复。
2. **有 CI build 不等于各平台质量通过。** Linux x64 是主要 GPU 测试 / benchmark 平台；Windows 质量未测，Windows on Arm 不在同一 CI 覆盖中。`PEER_ADA` 仅允许特定模型让 Ada 作副卡，不等于旧卡可独立作为主卡。预编译 Linux 包需要 glibc 2.38 / GCC 13 运行库，Ubuntu 22.04 不能直接运行；源码构建也需补工具链。
3. **官网摘要存在漂移。** [官网](https://basalt.jgulfo.com/)仍写 Python 3.10+，构建例未列主线必需的 `BASALT_MODELS`；以选定 commit 的 README / build 文档与实际制品要求核对，不混合拼装环境。
4. **性能和质量指标有分母。** [社区方法](https://raw.githubusercontent.com/jesdga95/basalt/c12e85b59740e08b3ef54173d49669e72ff1420a/docs/community.md)的 `decode_tps` 为三个 fixture 的 token 总数 / decode 总时长，不是三个速率的算术平均；要求足够 RAM，拒绝 expert 从 SSD 读取的 run。不同模型不可横比，署名未经身份核验。公开质量套件是对 BF16 分布的 KLD / top-1 / PPL 比较，teacher forcing 与概率截断有边界，不等于真实任务正确率或自由生成质量全面不变。
5. **本地服务不自动具备多租户隔离。** [主线配置](https://raw.githubusercontent.com/jesdga95/basalt/c12e85b59740e08b3ef54173d49669e72ff1420a/docs/configuration/index.md)默认 loopback、无 key；key 保护 `/v1/*`，可用 `--api-key-file` 避免明文命令行。Docker 示例则以 `0.0.0.0` 服务并映射端口，须另核 key、网络和反向代理。Host / Origin 检查与共享 key 不能代替每用户授权、配额和数据隔离；debug 会记录原始模型文本。[security 实现](https://raw.githubusercontent.com/jesdga95/basalt/c12e85b59740e08b3ef54173d49669e72ff1420a/serve/security.py)
6. **代码和模型许可分开。** 根代码 MIT，适配代码带 MIT / Apache 等第三方声明；pack、原始 checkpoint、drafter 和量化来源分别遵循模型卡条款。[第三方清单](https://raw.githubusercontent.com/jesdga95/basalt/c12e85b59740e08b3ef54173d49669e72ff1420a/THIRD_PARTY_LICENSES)

## 补充建议

- 先固定单卡、小上下文、同一 pack hash，再比较 release 与 main；加入长 prompt 末尾指令、多轮主题切换、取消和并发恢复用例。
- 对比引擎时固定模型、量化、精度、功耗、prompt / 输出长度、draft 和并发，分别报告延迟、吞吐、错误率与资源峰值。
- 独立保留任务级 holdout；不要把 KLD 更小直接翻译为“准确率提升多少”。
- 对公网或共享部署补充限流、身份、日志保留和隔离验证；先用无敏感信息的样本。

## 参考资料

- [仓库](https://github.com/jesdga95/basalt)、[API 元数据](https://api.github.com/repos/jesdga95/basalt)、[v0.7.0](https://github.com/jesdga95/basalt/releases/tag/v0.7.0)、[固定 README](https://raw.githubusercontent.com/jesdga95/basalt/c12e85b59740e08b3ef54173d49669e72ff1420a/README.md)。
- [构建](https://raw.githubusercontent.com/jesdga95/basalt/c12e85b59740e08b3ef54173d49669e72ff1420a/docs/building.md)、[平台](https://raw.githubusercontent.com/jesdga95/basalt/c12e85b59740e08b3ef54173d49669e72ff1420a/docs/platforms.md)、[配置](https://raw.githubusercontent.com/jesdga95/basalt/c12e85b59740e08b3ef54173d49669e72ff1420a/docs/configuration/index.md)、[质量方法](https://raw.githubusercontent.com/jesdga95/basalt/c12e85b59740e08b3ef54173d49669e72ff1420a/docs/precision/quality-suite.md)、[MIT](https://raw.githubusercontent.com/jesdga95/basalt/c12e85b59740e08b3ef54173d49669e72ff1420a/LICENSE)。
