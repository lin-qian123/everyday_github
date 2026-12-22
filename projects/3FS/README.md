<!-- markdownlint-disable MD013 -->

# 3FS 中文解读

> 主上游：[deepseek-ai/3FS](https://github.com/deepseek-ai/3FS) · 分类：模型、训练与推理基础设施 · 核查日期：2026-12-23。repository ID `940018401`；默认分支为 `vnext`，固定提交 `a17ef08a098acd5427c9179dbed7c3d82335e3f7`。发行列表为空，本页按该提交说明，不自造正式版本号。仅静态读取源码文档、配置与 API，未构建、挂载文件系统或运行性能测试。

## 定位

Fire-Flyer File System 是服务 AI 训练、数据准备、checkpoint 和推理 KVCache 的分布式存储系统。它将 SSD 与 RDMA 网络组成共享存储层，把计算节点访问数据的路径与具体数据位置分开；提供 FUSE、USRBIO、原生文件与 blob / KVCache 接口。

当前默认 `vnext` 相对旧 `main` 增加纠删码和专用 KVCache client，后者直接使用存储服务的 chunk API。已有文章中的“把 KVCache 当文件保存”不能概括这个分支的所有路径。

## 用法

先确认 Linux 主机、RDMA、可用于 `O_DIRECT` 的本地盘、FoundationDB 与 FUSE 条件。x86_64 要 SSE4.2 / AVX2，ARM64 要 ARMv8-A LSE。推荐 Ubuntu24.04构建环境；本机编译要求 Clang18、CMake3.25+、Rust1.95+ 等，构建镜像使用 Rust1.100.1。完整带测试8并发构建的上游预算约32GiB内存 / 60GiB空闲盘，还要另留镜像与缓存空间。

固定源码后再初始化 submodules。下面是上游手工构建流程的低并发示例，只供准备好的 Linux 环境参考，本轮未执行：

```bash
git clone https://github.com/deepseek-ai/3FS.git
cd 3FS
git checkout a17ef08a098acd5427c9179dbed7c3d82335e3f7
git submodule update --init --recursive
jobs=4
cmake -S . -B build \
  -DCMAKE_CXX_COMPILER=clang++-18 -DCMAKE_C_COMPILER=clang-18 \
  -DCMAKE_BUILD_TYPE=RelWithDebInfo \
  -DHF3FS_DEPENDENCY_BUILD_JOBS="$jobs" -DHF3FS_SHUFFLE_METHOD=g++10
cmake --build build -j "$jobs"
```

构建完成后按[单机文件系统 demo](https://github.com/deepseek-ai/3FS/blob/a17ef08a098acd5427c9179dbed7c3d82335e3f7/deploy/demo/fs/README.md)或[容器指南](https://github.com/deepseek-ai/3FS/blob/a17ef08a098acd5427c9179dbed7c3d82335e3f7/docker/README.md)，依次准备配置 / 盘目录、FoundationDB、管理与存储服务、用户 token 和挂载点。单机 demo 也需要 Linux RDMA 主机，不能据“Docker Compose”就推断普通笔记本可无条件运行。先用测试数据读写并检查恢复，再接训练或推理程序。

## 原理

- 存储与计算分离，利用多个 SSD 和网络链路聚合吞吐；metadata 服务以事务 KV 存储维护文件元数据。
- CRAQ 链式复制用于强一致数据访问；`vnext` 另有纠删码布局，布局、故障域与冗余配置需要共同设计。
- FUSE 提供文件系统入口，USRBIO / native client 减少高性能应用的接口开销；专用 KVCache client 管理 RDMA buffer、表和 chunk 访问。
- KVCache 复用推理过程中的 key / value，存储容量可换取更长复用窗口；端到端收益还取决于命中率、加载延迟和推理引擎的实际接入。

出处：[固定 README](https://github.com/deepseek-ai/3FS/blob/a17ef08a098acd5427c9179dbed7c3d82335e3f7/README.md)、[KVCache client](https://github.com/deepseek-ai/3FS/blob/a17ef08a098acd5427c9179dbed7c3d82335e3f7/src/client/kvcache/lib/README.md)、[数据布局](https://github.com/deepseek-ai/3FS/blob/a17ef08a098acd5427c9179dbed7c3d82335e3f7/deploy/data_placement/README.md)。

## 价值

对大规模训练，价值是共享随机读、并行 checkpoint 与数据准备的吞吐；对服务端推理，是将部分 KVCache 从昂贵内存层扩展到更大容量的 SSD 层。它提供完整存储路径供工程研究，但替换现有集群仍需评估维护成本、故障恢复与接入收益。

当前 README 的生产观察应分两组读：240存储节点的一天混合负载，聚合读平均0.96 / 峰值4.67 TiB/s；专用300节点、约100PiB KVCache 集群，读平均6.3 / 峰值10.8 TiB/s，请求读延迟中位14.7ms。前者每节点含20块30.72TB SSD、双400Gbps RDMA等明确硬件条件。两者都不是单机速度；中位延迟不能代替尾延迟，存储读带宽也不能直接换算模型 tokens/s。

## 风险边界

- 分布式强一致、复制与纠删码不替代独立备份。盘故障、网络分区、容量耗尽、重建流量与运维误操作需要分别验证。
- 容器中的 RDMA、`io_uring`、FUSE 与共享挂载有额外设备 / capability / 安全策略要求；示例包含放开 seccomp / AppArmor 的设置，生产应按所需调用和设备逐项配置。
- 构建会获取第三方依赖。容器内构建的二进制在宿主运行仍受 glibc / 系统库兼容性限制；组件镜像不附带 FoundationDB。文档对 x86_64 / ARM64 指定了不同 FDB 版本。
- `HF3FS_SHUFFLE_METHOD` 的不同实现可能导致兼容问题；旧集群升级要沿用原选择，不在重建时随意更改。
- 作者的生产指标受规模、硬件、工作负载和缓存命中率约束。2025年的“6TB/s”视频不能验证当前 `vnext` 的10.8TiB/s峰值或自己的集群表现。
- 根许可证为 MIT，第三方依赖及用于测试的数据保留各自条款；本页未做全仓库许可审计。

## 补充建议

先固定提交、submodule、构建参数、布局与 FDB 版本，完成单机测试，再设计跨故障域的小集群。验收同时记录冷 / 热数据、IO大小、并发、读写比例、平均 / P95 / P99延迟、数据校验、重建期间吞吐及资源成本；推理场景另外测命中率、首 token 延迟与端到端产出。使用[USRBIO fio 指南](https://github.com/deepseek-ai/3FS/blob/a17ef08a098acd5427c9179dbed7c3d82335e3f7/benchmarks/fio_usrbio/README.md)时保留完整配置，避免只截取峰值。

## 参考资料

- [固定源码 / README](https://github.com/deepseek-ai/3FS/blob/a17ef08a098acd5427c9179dbed7c3d82335e3f7/README.md)、[固定提交](https://github.com/deepseek-ai/3FS/commit/a17ef08a098acd5427c9179dbed7c3d82335e3f7)
- [容器与部署要求](https://github.com/deepseek-ai/3FS/blob/a17ef08a098acd5427c9179dbed7c3d82335e3f7/docker/README.md)、[文件系统 demo](https://github.com/deepseek-ai/3FS/blob/a17ef08a098acd5427c9179dbed7c3d82335e3f7/deploy/demo/fs/README.md)
- [MIT LICENSE](https://github.com/deepseek-ai/3FS/blob/a17ef08a098acd5427c9179dbed7c3d82335e3f7/LICENSE)、[GitHub API](https://api.github.com/repos/deepseek-ai/3FS)、[发行列表](https://github.com/deepseek-ai/3FS/releases)
