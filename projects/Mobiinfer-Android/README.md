<!-- markdownlint-disable MD013 -->

# MobiInfer-Android：面向手机 NPU 的大 MoE 推理引擎与应用

## 定位

[IPADS-SAI/Mobiinfer-Android](https://github.com/IPADS-SAI/Mobiinfer-Android) 提供 Android 客户端与端侧推理引擎，重点是 Qualcomm Hexagon NPU 上的大规模 MoE / 多模态推理，也含 Vulkan GPU / CPU 路径。它是模型运行工具，模型权重、设备驱动与授权需另外核对。

2026-12-24 静态快照：repository ID **1420167679**，累计 **989 stars / 112 forks / 26 open issues**；C++ daily **+87**。最新正式 **v0.5.11** 于 2026-12-23 01:41:38 UTC 发布，tag [`750fcc2`](https://github.com/IPADS-SAI/Mobiinfer-Android/commit/750fcc23fda34a689eb69e36a123370c0b17b5d2)；main [`9613765`](https://github.com/IPADS-SAI/Mobiinfer-Android/commit/96137656151f2cf0cfd5306f5bafc95077b85a3d) 领先一次提交，仅改根 README。本轮只核发行元数据、许可与配置 / 代码抽样，未下载 APK、权重或跑真机。[发行](https://github.com/IPADS-SAI/Mobiinfer-Android/releases/tag/v0.5.11)、[版本比较](https://github.com/IPADS-SAI/Mobiinfer-Android/compare/750fcc23fda34a689eb69e36a123370c0b17b5d2...96137656151f2cf0cfd5306f5bafc95077b85a3d)

## 用法

建议从正式发行页选非 debug APK，先核设备 / ABI / 后端和签名身份，再安装；按模型管理页下载完整配套包，选择模型后进行文本 / 图片对话。发布页提供普通 APK、debug APK、`SHA256SUMS` 与更新元数据；本轮仅核清单，没有校验制品或签名。

固定根 README 的 Qwen4-35B-A3B Q2_K 整包约 **24.8 GB**，包括主模型、草稿和逐层专家；下载体积与运行 RAM 是不同资源。除成品体积外，还要为下载临时文件、其他模型和缓存预留空间，不能据“35B / 3B 激活”推算只需 3B 权重容量。[固定根 README](https://github.com/IPADS-SAI/Mobiinfer-Android/blob/96137656151f2cf0cfd5306f5bafc95077b85a3d/README.md)

| 条件 | 本轮核到的范围 |
| --- | --- |
| Android 构建 | app `versionName=0.5.11`、`versionCode=29`、`minSdk=24`、`targetSdk=36`；系统最低 API 不等于 NPU 支持保证。 |
| 加速设备 | 根 README 重点列 Snapdragon 8 Elite / Gen 5 / Gen 6；其他 SoC 的后端与模型性能须单独测。 |
| 模型组合 | GGUF / tiled experts / draft / mmproj 要按所选模型配套；模型管理中核下载完整性。 |
| 文档漂移 | App 子目录 README 仍写 Android API26、MiniCPM-V4.7 / v79 和旧模型条件；与当前构建、根文档分开，不能混成一套配置。 |

来源：[构建配置](https://github.com/IPADS-SAI/Mobiinfer-Android/blob/96137656151f2cf0cfd5306f5bafc95077b85a3d/Android-App/MobiInfer-Android/app/build.gradle.kts)、[App 旧说明](https://github.com/IPADS-SAI/Mobiinfer-Android/blob/96137656151f2cf0cfd5306f5bafc95077b85a3d/Android-App/README_zh.md)。

## 原理

专家权重保留在闪存，按路由需要流式加载到 HTP，并跨层预取；tiled 布局、量化与连续重排改善权重访问。DFlash2 / DSpark 草稿与验证推理协同，降低逐 token 解码开销；弹性专家缓存和 DMA 节流试图平衡模型吞吐、内存压力与 UI 响应。

v0.5.11 发行说明集中在长上下文内核、投机 / KV 协同、HTP 稳定性和恢复。根文档概括默认开启弹性缓存，但该版明确小米 / Redmi / POCO 默认关闭并提示 NPU mmap 限制，实际设备策略不能套用统一默认值。以上是实现设计与作者发行说明，不是本轮性能复现。

## 价值

- 为需要本地文本 / 图片推理的 Android 应用提供可研究的 NPU 与多后端实现。
- 把专家流式加载、预取、缓存和投机解码放到同一个手机工作负载中，便于分析算力、带宽与内存的瓶颈。
- 集成模型管理、对话和本地 API，适合先做受限设备验证，再评估与实际产品的集成成本。

## 风险边界

**许可证有商用附加条款。** API 虽识别为 Apache-2.0，固定 LICENSE 尾部明确商用需另签书面合作协议，包括商业内部使用；第三方组件仍按自身许可，模型另受其权重条款约束。不要仅依据 badge / API 宣称可以无条件商用。[固定 LICENSE](https://github.com/IPADS-SAI/Mobiinfer-Android/blob/96137656151f2cf0cfd5306f5bafc95077b85a3d/LICENSE)

**吞吐需保留完整分母。** 作者表中 Qwen4 Q2_K 的 767.8 tok/s 是 Gen6 的 `pp4096` prefill；76.7 tok/s 是 Gen5 的特定交互投机 decode，两者不是同机同场景结果。与游戏分屏的45.4 tok/s / 0%掉帧、4GB预算24.3 tok/s也各有条件。模型表的1M上下文、设置页最高128K与当前有效上下文不能互换，更不能据此推断低内存设备可完整使用所有上下文。

**本地推理不等于所有功能不联网。** `ModelPrefsStore` 中 LAN 默认 false，API 绑定127.0.0.1；开启 LAN 后绑定0.0.0.0，要另外核鉴权、可达性、并发和请求内容。Manifest 含网络、前台服务、唤醒、通知与安装包权限；网络 XML 默认禁明文，仅对 localhost / 127.0.0.1例外，不等同入站 API 的 TLS 保证。[偏好配置](https://github.com/IPADS-SAI/Mobiinfer-Android/blob/96137656151f2cf0cfd5306f5bafc95077b85a3d/Android-App/MobiInfer-Android/app/src/main/java/com/mobiinfer/demo/ModelPrefsStore.kt)、[Manifest](https://github.com/IPADS-SAI/Mobiinfer-Android/blob/96137656151f2cf0cfd5306f5bafc95077b85a3d/Android-App/MobiInfer-Android/app/src/main/AndroidManifest.xml)、[网络配置](https://github.com/IPADS-SAI/Mobiinfer-Android/blob/96137656151f2cf0cfd5306f5bafc95077b85a3d/Android-App/MobiInfer-Android/app/src/main/res/xml/network_security_config.xml)

**隐私文档与新功能须对读。** April 2026 的 PRIVACY 声称不上传个人数据，但当前代码提供崩溃后预览 / 用户同意的 HTTPS 诊断上传，目标为项目报告服务。不是静默上传的证据，也不能照抄旧文档的绝对不上传说法；上传前仍需核脱敏范围。[旧隐私说明](https://github.com/IPADS-SAI/Mobiinfer-Android/blob/96137656151f2cf0cfd5306f5bafc95077b85a3d/Android-App/PRIVACY.md)、[同意流程](https://github.com/IPADS-SAI/Mobiinfer-Android/blob/96137656151f2cf0cfd5306f5bafc95077b85a3d/Android-App/MobiInfer-Android/app/src/main/java/com/mobiinfer/demo/CrashReportCoordinator.kt)、[上传实现](https://github.com/IPADS-SAI/Mobiinfer-Android/blob/96137656151f2cf0cfd5306f5bafc95077b85a3d/Android-App/MobiInfer-Android/app/src/main/java/com/mobiinfer/demo/CrashReportUploader.kt)

## 补充建议

1. 固定 APK、签名、模型校验值、量化 / draft、SoC、系统、有效上下文与内存档；先小模型验证加载、恢复和数据存储。
2. 分别测冷启动、首 token、prefill / decode、端到端任务成功率及量化质量；增加持续运行的温度、耗电、闪存 IO 和系统回收测试。
3. 保持本机 API 范围直到鉴权 / LAN 访问验收通过；核诊断上传、取消、日志预览以及卸载 / 更新前的数据保留。
4. 跟进小米策略与旧隐私 / App 说明漂移；商业集成先明确代码、第三方组件和模型的授权范围。

## 参考资料

- [身份与累计指标 API](https://api.github.com/repos/IPADS-SAI/Mobiinfer-Android)、[发行列表 API](https://api.github.com/repos/IPADS-SAI/Mobiinfer-Android/releases)
- [固定源码树](https://github.com/IPADS-SAI/Mobiinfer-Android/tree/96137656151f2cf0cfd5306f5bafc95077b85a3d)
- [当日日报：榜单与四平台采样](../../daily/2026-12-24/ai-hotspots.md)
