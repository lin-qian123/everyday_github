<!-- markdownlint-disable MD013 -->

# carla：自动驾驶仿真、传感器数据与 Agent 操作入口

## 定位

[carla-simulator/carla](https://github.com/carla-simulator/carla) 是自动驾驶研究模拟器，提供道路、车辆、行人、传感器与可控环境，用于生成数据、开发算法和闭环评估。它能让 AI Agent 操作仿真，但不是可直接部署到真实道路的自动驾驶系统。

2026-11-29 采样：C++ daily **+2**，API 累计 **14,724 stars / 4,760 forks / 976 open issues**（含 PR），repository ID `108102826`；作为低增星行业研究样本收录。默认 `ue58-dev` SHA `092dc61f6864f49a4b7d89aac96237a18dd24478`，11-28 提交；最新所见发行 **1.0** 于 11-17 发布，tag commit `3ea166118d2c3c094b13b15c5b7a66a9a279998d`。本页功能文档主要固定在 1.0 tag，后续默认分支修复不自动归入发行包。

## 用法

优先从 [1.0 发行页](https://github.com/carla-simulator/carla/releases/tag/1.0)选择预编译包，减少从源码构建 Unreal 的成本。当前 README 列 Ubuntu 22.04 / 24.04 或 Windows 11，建议 32 GB 以上 RAM、16 GB 以上 VRAM 与 NVIDIA RTX；这些是上游建议，未在本机实测，macOS 不在所列支持平台内。

1. 使用同一发行的服务器与 Python wheel，按 wheel 的平台及 `cpXY` 标签匹配解释器。包内路径为 `PythonAPI/carla/dist/`，不要把 UE4 的 0.9.x 客户端混接到 UE5 1.0 服务器。
2. Linux 包从根目录运行 `./CarlaUnreal.sh`；客户端先只核版本与地图：

   ```python
   import carla

   client = carla.Client("localhost", 2000)
   client.set_timeout(10.0)
   print(client.get_client_version(), client.get_server_version())
   print(client.get_world().get_map().name)
   ```

3. 保存服务器 / 客户端、地图、车辆、传感器、步长与种子，再逐步增加交通和数据采集。本轮未下载发行包、启动服务器或执行代码。

**已核文档差异：**1.0 tag 的 quick start 称可从 PyPI 安装 `carla==1.0`，但本轮两次查询版本 API 均为 **404**；通用 PyPI 元数据仍列 **0.9.16**、未列 `1.0`。因此不把文档命令视为已可用；优先使用发行包内匹配 wheel，安装前再核目标制品。这也不证明发行包内 wheel 已被本轮验收。

## 原理

服务器维护模拟时钟、物理状态、actor 和传感器，Python 客户端发命令、接收逐帧数据。1.0 使用 CARLA 的 Unreal Engine 5.8 分支，与 `ue4-dev` / 0.9.x 生态有明显版本边界。

默认采用可变步长。同步模式使服务器等待客户端 tick，固定 `fixed_delta_seconds` 才定义模拟时间分辨率；例如 0.05 秒是每模拟秒 20 步，**不是目标机器已能实时运行 20 FPS**。物理 substep 需满足 `fixed_delta_seconds <= max_substep_delta_time * max_substeps`。Traffic Manager 也要同步；重复实验需固定种子并重新加载世界，有碰撞时还要启用 `deterministic_collisions` 并保留设置重载。默认 map reload 可重置这些选项，不能只设置一次就宣称可复现。

Agentic CARLA 的固定文档列出 **64** 项程序化技能。`.mcp.json` 同时注册提供技能库的本地 stdio 服务和 `http://localhost:6256/mcp` 的 Unreal MCP。后者只在编辑器运行，打包服务器 / `-game` 不加载；默认工具入口为发现、描述和调用 toolset，可修改 actor、属性与资产，编辑会真实留在关卡中，需保存或丢弃。

NVIDIA 集成也要按阶段看：NuRec 把记录的真实场景引入仿真；Cosmos 则在采集完成后生成外观变化，不替代 CARLA 的物理时钟。1.0 tag 明确 Cosmos mock worker 只返回输入，真实 Cosmos 3 / Transfer 2.5 worker **仍待 GPU 硬件验证**；跑通 mock 队列不能证明已完成视频生成或真实感验证。

## 价值

适合在可控地图、天气、交通和传感器配置中比较感知、规划与控制方法，也便于把同一场景的真值、帧号和算法输出关联起来。Agent 技能库可减少安装、场景生成与评估中的重复接线，但作者的“vetted”描述仍需在目标版本与机器上复核。

对实验而言，价值取决于覆盖到的道路条件、传感器误差与失效模式，以及重复运行的指标稳定性；画面逼真、公开榜单分数或某次无碰撞不能单独证明真实道路安全。

## 风险边界

| 议题 | 已核事实与边界 |
| --- | --- |
| 版本与制品 | 1.0 / UE5.8、ue58-dev、旧 UE4 客户端、Scenario Runner / ROS 等组合需匹配；PyPI 差异已记录，未验证包内容或二进制。 |
| 时间与真值 | 模拟步长、实际耗时、传感器到达时间不同；同步、队列、frame ID、substep 与重复加载都需检查。 |
| 编辑器权限 | Unreal MCP 文档称绑定 loopback，仍能进行真实编辑；单调用阻塞游戏线程，实验插件的权限、确认与数据出口另核。 |
| 主机与凭据 | 源码构建需 Epic / GitHub 关联及大型依赖，setup 会申请提权、安装软件；不应把技能安装当作只读操作。 |
| 模型生成 | Cosmos mock 不是模型运行证据，生成图像是否保留标签几何、遮挡与物理含义需独立评估；模型及集成许可另核。 |
| 许可 | CARLA 代码 MIT，CARLA 自有资产 CC-BY，Unreal 与第三方集成各有条款；根 MIT 不覆盖整个环境。 |
| 实验边界 | 本轮只做静态文档 / 元数据核读，没有运行仿真、测 GPU 性能、做传感器标定或真实车辆测试。 |

## 补充建议

1. 记录发行 SHA、包哈希、wheel、UE、驱动与地图 / 资产版本，先做版本握手与单传感器逐帧小实验。
2. 保存同步 / substep / 碰撞选项、TM seed 与每帧数据；比较多次重载后的轨迹和碰撞指标，异常退出时恢复世界设置。
3. 在独立关卡副本中评估 Agent，只启用所需 MCP；先核编辑 diff、磁盘数据与回退，再扩大资产或场景权限。
4. 将物理仿真、神经重建、生成视频和真实道路验证分开报告；分别评估标签一致性、模型许可、算力与恢复行为。

## 参考资料

- [仓库 API](https://api.github.com/repos/carla-simulator/carla)、[默认分支 README](https://raw.githubusercontent.com/carla-simulator/carla/092dc61f6864f49a4b7d89aac96237a18dd24478/README.md)、[1.0 发行](https://github.com/carla-simulator/carla/releases/tag/1.0)、[11-17 官方公告](https://carla.org/2026/11/17/release-1.0/)。
- 1.0 固定文档：[quick start](https://raw.githubusercontent.com/carla-simulator/carla/3ea166118d2c3c094b13b15c5b7a66a9a279998d/Docs/start_quickstart.md)、[同步与步长](https://raw.githubusercontent.com/carla-simulator/carla/3ea166118d2c3c094b13b15c5b7a66a9a279998d/Docs/core_synchrony.md)、[Agent 技能与编辑器 MCP](https://raw.githubusercontent.com/carla-simulator/carla/3ea166118d2c3c094b13b15c5b7a66a9a279998d/Docs/agent_skills.md)、[MCP 配置](https://raw.githubusercontent.com/carla-simulator/carla/3ea166118d2c3c094b13b15c5b7a66a9a279998d/.mcp.json)、[Cosmos 阶段说明](https://raw.githubusercontent.com/carla-simulator/carla/3ea166118d2c3c094b13b15c5b7a66a9a279998d/Docs/nvidia_cosmos.md)。
- 注册表对照：[通用 PyPI 元数据](https://pypi.org/pypi/carla/json)、[1.0 版本 API（本轮两次 404）](https://pypi.org/pypi/carla/1.0/json)。当前[UE5 文档](https://carla-ue5.readthedocs.io/en/latest/)会变化，不等于 1.0 tag 的固定快照。
