<!-- markdownlint-disable MD013 -->

# Magnitude：跨 GPU、内存与 SSD 的本地推理引擎

## 定位

Magnitude 已从早期模型推荐与服务接入 CLI 演进为 Rust 推理引擎、桌面应用、CLI 和 Docker 服务。它按模型与设备调优 kernels，并将稀疏 MoE 专家分布在 GPU、RAM、SSD，适合研究消费级设备的大模型运行与 Agent 接入。[上游说明](https://github.com/magnitudedev/magnitude)

2026-12-09 综合 / Rust daily **+1,416**；API **12,992 stars / 1,091 forks / 78 open issues**，ID `1267145484`，Apache-2.0。最新正式 CLI Release 为 `@magnitudedev/cli@0.3.20`（12-08），tag `85dcc5a`；主线 `0cedf16` 比它领先 **40 commits**。`cli/package.json` 的 private source 版本 `0.0.1` 不是发行号，旧档案的 npm 路线不应继续当作当前首选。[发行](https://github.com/magnitudedev/magnitude/releases) / [版本差异](https://github.com/magnitudedev/magnitude/compare/85dcc5a8670583b4e03d831deba66f7184b13335...0cedf168bac7e534fed00c477a85c2c4c4a24219)

## 用法

桌面用户从[下载页](https://magnitude.dev/download)选系统与架构，服务器按 [CLI-only 文档](https://github.com/magnitudedev/magnitude/blob/85dcc5a8670583b4e03d831deba66f7184b13335/docs/installation/cli-only.mdx)安装。以下供审阅后执行，本轮没有安装：

```sh
curl -fsSL https://magnitude.dev/install.sh -o /tmp/magnitude-install.sh
less /tmp/magnitude-install.sh
sh /tmp/magnitude-install.sh --version 0.3.20
magnitude serve
```

在另一终端查看 `magnitude status`、`magnitude models recommend`、`magnitude models list`；选模型后才用 `magnitude models pull "MODEL_ID"` 下载。API 列表为 `http://127.0.0.1:10100/inference/v1/models`，客户端必须使用响应中的确切 ID。支持家族内的 GGUF / fine-tune 不等于任意 GGUF 都支持。[模型](https://github.com/magnitudedev/magnitude/blob/0cedf168bac7e534fed00c477a85c2c4c4a24219/docs/models.mdx) / [API](https://github.com/magnitudedev/magnitude/blob/0cedf168bac7e534fed00c477a85c2c4c4a24219/docs/api/overview.mdx)

先验证直接 API，再连接 harness。Codex 的 Connect 会写 `~/.codex/config.toml`、`~/.codex/magnitude.models.json`，清除旧 `magnitude.config.toml`，须先备份；接入期间托管模型请求也经过本机 gateway。脱离时先 Disconnect 并重启 Codex。[Codex 接入](https://github.com/magnitudedev/magnitude/blob/0cedf168bac7e534fed00c477a85c2c4c4a24219/docs/integrations/codex.mdx)

## 原理

- **分层专家存储**：常用专家驻留 VRAM / RAM，其余从 SSD 预取；仍须容纳活跃计算与状态，速度受稀疏性、量化、RAM / PCIe / NVMe 带宽影响。
- **硬件调优与推测解码**：可配 drafter，由目标模型验证草稿；接受率、调优开销和推荐速度不能替代任务实测。
- **服务与调度**：按需加载、共享 prefix cache、管理 KV / 内存，兼容端点接入多种 Agent。
- **版本分层**：0.3.20 Release 记录 Ergo 家族、多 GPU 放置、每模型上下文和 harness 同步等变化；主线另有 Anthropic stream 顺序、Vulkan、专家 bank 抖动修复，不能写成正式版已包含。[Release](https://github.com/magnitudedev/magnitude/releases) / [主线差异](https://github.com/magnitudedev/magnitude/compare/85dcc5a8670583b4e03d831deba66f7184b13335...0cedf168bac7e534fed00c477a85c2c4c4a24219)

## 价值

整合模型适配、放置、下载、服务和 Agent 接入，便于比较一台机器的不同资源配置。本地模型可降低对托管推理的依赖；实际价值需结合任务成功率、首 token 延迟、持续吞吐、内存与磁盘成本。

## 风险边界

- **本地与联网分开**：模型下载、更新检查、Hugging Face、托管 gateway 和 Agent 工具各有出口；模型在本机不证明完整工作流离线。
- **访问面分开**：普通安装默认本机可用，本机调用无需 key；开启 network 后默认要求 key，未指定 bind 会覆盖所有接口。普通远程入口只暴露 inference；SSH tunnel 同时可打开本机应用且无需 Magnitude key；Docker 的 network key 还授权容器网页中的下载 / 加载等管理动作。明文 HTTP 应限制拓扑或加 HTTPS。[网络文档](https://github.com/magnitudedev/magnitude/blob/85dcc5a8670583b4e03d831deba66f7184b13335/docs/api/network-access.mdx)
- **更新与恢复**：serve 默认检查、下载并在空闲时安装 / 重启；`autoDownloadUpdates: false` 仍跟踪更新，version pin 才暂停相关自动行为。重跑未指定版本的 installer 会清除 pin。[固定版本](https://github.com/magnitudedev/magnitude/blob/85dcc5a8670583b4e03d831deba66f7184b13335/docs/installation/cli-only.mdx#pinning-a-specific-version)
- **日志与遥测**：抽查 service telemetry 在配置 OTLP endpoint 或显式 `MAGNITUDE_OTEL=1` 等条件下启用导出；后者默认本机 `127.0.0.1:27686`，自定义 endpoint 可外发。这不是全应用隐私审计。[源码](https://github.com/magnitudedev/magnitude/blob/0cedf168bac7e534fed00c477a85c2c4c4a24219/inference/service/server/src/telemetry.rs)
- **性能与许可**：图表 / X tok/s 是上游主张；量化质量、长上下文、并发与冷启动分别测。只读权重流送也不等于下载 / 缓存完全没有磁盘写入。模型许可证独立于引擎 Apache-2.0。

## 补充建议

1. 固定发行 SHA、模型 revision / quant、drafter、上下文、设备与 SSD，记录冷 / 热启动和并发，比较质量及完整耗时。
2. 用独立 profile 和直接 API，保存 harness 配置 diff；验收 Disconnect、重启、失败请求与取消恢复。
3. 分别检查本机、LAN、SSH tunnel 与 Docker，测试错误 key / 轮换 / 主机名；服务可达不等于获得合适管理授权。
4. 正式版与主线修复分环境复测，保持 pin，观察长会话缓存、OOM、bank 抖动、断流和日志出口。

## 参考资料

- [REST 元数据](https://api.github.com/repos/magnitudedev/magnitude)、[0.3.20 固定 README](https://github.com/magnitudedev/magnitude/blob/85dcc5a8670583b4e03d831deba66f7184b13335/README.md)
- [配置字段](https://github.com/magnitudedev/magnitude/blob/0cedf168bac7e534fed00c477a85c2c4c4a24219/docs/reference/configuration-file.mdx)、[官方基准](https://magnitude.dev/benchmarks)、[模型目录](https://magnitude.dev/models)

核查范围：连接器核元数据、主线 / tag、Release、40-commit compare 和非截断 7,258 项 tree；固定文件抽查，未安装、下载权重、运行推理或独立验证性能。
