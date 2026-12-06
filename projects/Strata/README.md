<!-- markdownlint-disable MD013 -->

# Strata：把本地模型、分层推理与桌面工作台接起来

- 上游：[Niko1221/Strata](https://github.com/Niko1221/Strata)，repository ID `1385946301`；分类：模型、训练与推理基础设施。
- 核查：2026-12-07（Asia/Shanghai）；综合 / C++ daily **+1,171**，API 累计 **53,705 stars / 6,197 forks / 2,389 open issues**，后者含 PR。
- 版本：最新正式应用 / Terminal **v0.2.28**，tag commit `e654c31512de7dce66cd767c210ffb28d8e26fb9`；主线 `209be8e612f987e3f1ccb76f74e2dd16368106eb` 的[合并说明](https://github.com/Niko1221/Strata/commit/209be8e612f987e3f1ccb76f74e2dd16368106eb)写明 Control 0.1.75.2 / engine 0.1.75.1 更新，不能与应用版本混称。
- 证据：9,694 项非截断 tree，固定 README、安装、隐私、Agent gate / runtime、模型与原理文档抽查；未安装、下载模型、启动服务或运行基准。

## 定位

Strata 是本地模型推理引擎与桌面 / Terminal 工作台，提供聊天、文件、Agent 工具及 OpenAI / Anthropic 兼容接口。它试图利用显存、系统内存和存储分担大模型的资源需求，降低本地使用门槛；“能启动”与交互速度、任务质量是不同指标。[固定 README](https://raw.githubusercontent.com/Niko1221/Strata/209be8e612f987e3f1ccb76f74e2dd16368106eb/README.md)

适合愿意按模型、量化与硬件组合做验证的本地 AI 用户。它不是让任意模型在所有设备上获得同等体验的通用保证；Basalt 虽源自该项目，但有不同平台与格式约束。

## 用法

1. 对照[安装说明](https://raw.githubusercontent.com/Niko1221/Strata/209be8e612f987e3f1ccb76f74e2dd16368106eb/docs/INSTALL.md)选择系统与后端，再从 [v0.2.28 发行页](https://github.com/Niko1221/Strata/releases/tag/v0.2.28)取得相应应用。首次启动还可能下载引擎和模型；安装包并不包含全部资源。
2. 先选已说明兼容的模型与量化，确认总下载、空闲 RAM / VRAM、上下文和额外视觉 / draft 文件。发行说明举例：Compact 的进度应统计所有文件约 34.5 GB，不能只按其中约 11.5 GB 文件估算。
3. 从短文本聊天开始，核对加载日志、首 token 延迟、持续输出和实际内存。Terminal 的常用入口为：

   ```sh
   strata launch
   strata downloads
   strata connect
   ```

4. `connect` 给出外部工具的接入指引；兼容协议不保证所有模型、工具调用、图像和长上下文行为等同于原云服务。Agent 先保持默认 Manual，在测试目录中验证每次工具批准。

上述为公开用法说明，本轮未执行。不要直接把 `latest` 安装脚本的成功执行当成制品来源、模型兼容或安全验收。

## 原理

以其 Flash-Next 说明为例，GPU 保留公共计算、KV 与常用 expert，RAM 保存其余 expert，CPU / GPU 按路由分工，SSD 承担特定查表数据；读取 prompt 和逐 token 解码可走不同调度。该结构中的 expert 数、表大小与内存分配属于具体模型，不能套用到每个支持模型。[原理说明](https://raw.githubusercontent.com/Niko1221/Strata/209be8e612f987e3f1ccb76f74e2dd16368106eb/docs/HOW_IT_WORKS.md)

MTP 等 speculative drafting 先猜 token，再由目标模型验证；Qwen4 的 Loop 按发行说明增加一次推理迭代，更慢且默认关闭，不能把精确 drafting 的结论推广到它。仓库[另有 Looped adapter 文档](https://raw.githubusercontent.com/Niko1221/Strata/209be8e612f987e3f1ccb76f74e2dd16368106eb/docs/LOOPED_ADAPTER.md)面向 Flash-Next，相关 CLI 参数不能直接当作当前 Qwen4 应用的设置。

应用、Control、模型目录、各后端引擎和下载 feed 分层更新。[引擎版本代码](https://raw.githubusercontent.com/Niko1221/Strata/209be8e612f987e3f1ccb76f74e2dd16368106eb/app/host/server/engine-version.mjs)还会检查模型最低引擎需求；只记录应用版本不足以复现实验。

## 价值

- 桌面与 Terminal 统一模型选择、下载、运行与监控，减少手工拼接多个入口。
- 分层计算可让超过显存的模型进入可试用范围，代价由 CPU、RAM 带宽、PCIe、存储与上下文共同决定。
- 可为既有 Agent 提供本地模型端点；是否减少外发取决于外部客户端、搜索、MCP 与所选 provider。
- 下载队列、续传、校验和自有模型识别具有工程便利性；作者测试和社区数据仍需在目标设备复核。

## 风险边界

1. **硬件支持必须落实到组合。** README 的广泛支持表不等于每个发行制品均做过 GPU 质量测试。v0.2.26 说明明确列出仅做包检查的部分平台；v0.2.28 仍列 Intel Arc 的 Compact / Balanced / Ultra 尚待后续、应用中这些 tier 的图片读取尚待后续，UD GGUF 另有支持。
2. **默认批准不构成目录隔离。** [隐私与权限说明](https://raw.githubusercontent.com/Niko1221/Strata/209be8e612f987e3f1ccb76f74e2dd16368106eb/docs/SAFETY.md)写明 Manual 默认对更改请求批准，Plan 拒绝更改及连接工具，Bypass 全权运行；聊天目录仅为起点，已批准动作可访问系统用户有权访问的其他位置。定时任务默认 Plan，没人回答时批准请求按拒绝处理。
3. **本地推理仍可能联网。** 作者声明无使用遥测；本地 `/metrics`、`/v1/telemetry` 是设备监控接口，不能仅按名字推断上传。Agent runtime 关闭其独立 telemetry，但下载、搜索、外部模型、MCP 和隧道各有数据出口。只做了[gate](https://raw.githubusercontent.com/Niko1221/Strata/209be8e612f987e3f1ccb76f74e2dd16368106eb/app/host/server/agent/plugins/strata-gate.mjs)与[runtime](https://raw.githubusercontent.com/Niko1221/Strata/209be8e612f987e3f1ccb76f74e2dd16368106eb/app/host/server/agent/harness-runtime.mjs)静态抽查，没有抓包证明。
4. **共享入口有不同保证。** 应用共享 / tunnel 要求 key，并限制共享 API；裸 engine server 对无 key 的网络开放可只是警告。不要把一个入口的保护推广到所有启动方式。[共享实现](https://raw.githubusercontent.com/Niko1221/Strata/209be8e612f987e3f1ccb76f74e2dd16368106eb/app/host/server/local-share.mjs)
5. **签名与许可有范围。** 更新 feed、应用和首次安装的信任路径不同；同一发行页取得的初始脚本、校验和与公钥仍信任发行者。根代码 MIT，不等于模型、字体和附带第三方数据均为 MIT；各模型卡条款另核。

## 补充建议

- 保存应用、Control、engine、模型文件 hash、量化、上下文、draft / Loop、驱动与硬件记录；更新前后用同一组输入回归。
- 分别测冷启动、首 token、单会话 decode、并发总吞吐、长上下文与答案正确率，避免只挑结构化输出的最高 tok/s。
- 对 Manual、Plan、定时任务、外部 MCP 和远程共享分别做权限试验；生产文件与凭据不作为首次验证样本。
- Loop 的“约 15% 质量提升”来自作者社媒表述，原帖未给统一指标或分母；需要任务级独立样本，不作为已证结论。

## 参考资料

- [仓库](https://github.com/Niko1221/Strata)、[API 元数据](https://api.github.com/repos/Niko1221/Strata)、[v0.2.28](https://github.com/Niko1221/Strata/releases/tag/v0.2.28)。
- [固定 README](https://raw.githubusercontent.com/Niko1221/Strata/209be8e612f987e3f1ccb76f74e2dd16368106eb/README.md)、[安装](https://raw.githubusercontent.com/Niko1221/Strata/209be8e612f987e3f1ccb76f74e2dd16368106eb/docs/INSTALL.md)、[原理及模型许可](https://raw.githubusercontent.com/Niko1221/Strata/209be8e612f987e3f1ccb76f74e2dd16368106eb/docs/HOW_IT_WORKS.md)、[隐私 / 权限](https://raw.githubusercontent.com/Niko1221/Strata/209be8e612f987e3f1ccb76f74e2dd16368106eb/docs/SAFETY.md)、[MIT](https://raw.githubusercontent.com/Niko1221/Strata/209be8e612f987e3f1ccb76f74e2dd16368106eb/LICENSE)。
