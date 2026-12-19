<!-- markdownlint-disable MD013 -->

# Cloudroom：把多种编码Agent接到本机与云端

## 定位

[davidondrej/cloudroom](https://github.com/davidondrej/cloudroom) 以桌面GUI和Rust Core统一多个编码CLI的任务、队列、会话历史与恢复。Claude Code、Codex、Pi、OpenCode等继续使用各自的Agent循环和登录；Cloudroom负责运行管理，也提供本机与云端会话移动。

2026-12-20核查：repository ID **1374933474**；GUI最新非预发行 **gui-v212**（北京时间12-20 02:26发布），tag与本轮main均为 `a7f0f4e2386397655c42effe3c2a838d6ca1d277`，提交说明同时列Core0.1.169。GUI与Core有独立版本命名，不把GUI版本直接当Core安装参数。[v212发行](https://github.com/davidondrej/cloudroom/releases/tag/gui-v212)、[固定README](https://github.com/davidondrej/cloudroom/blob/a7f0f4e2386397655c42effe3c2a838d6ca1d277/README.md)。

## 用法

可下载GUI使用托管服务，也可在自己的服务器运行Core并用GUI连接。GUI发行支持Apple Silicon macOS13+、Linux x64和Windows11；Core自部署指南面向 **Ubuntu24.04新VM、一个可信用户**，需systemd、cgroup v2、sudo准备和足够磁盘。不能把桌面支持列表当作Core通用部署保证。

建议先阅读并固定源码，以下只构建Core，需已准备Rust1.89+和系统工具；本轮未执行：

```bash
git clone https://github.com/davidondrej/cloudroom.git
cd cloudroom
git checkout a7f0f4e2386397655c42effe3c2a838d6ca1d277
cd core
cargo build --locked --release
```

官方另提供以管理员权限运行的安装脚本；本页不把下载脚本等同审核完成。按[固定部署指南](https://github.com/davidondrej/cloudroom/blob/a7f0f4e2386397655c42effe3c2a838d6ca1d277/core/docs/setup.md)创建独立服务 / Agent账户，准备对应CLI登录，保留`CLOUDROOM_LISTEN=127.0.0.1:9840`，设置token与本地历史，再在GUI的“Connect your own Core”连接受保护URL。

`/v1/ready`、会话和prompt收据用于验收；HTTP202表示接受，必须继续检查最终状态和文件结果。停止查看流不等于停止后台任务，复用request ID仅用于同一请求重试。

## 原理

Core通过原生协议启动各harness，保存原生历史、任务收据和事件；GUI显示流式进度。文档所称Teleport会冻结并移动历史后恢复，会话 / 模型 / effort需要逐harness验收，不能仅凭聊天可见就判定工作目录与外部副作用全部恢复。[适配器文档](https://github.com/davidondrej/cloudroom/blob/a7f0f4e2386397655c42effe3c2a838d6ca1d277/core/docs/harnesses.md)。

自托管设置`CLOUDROOM_LOCAL_HISTORY=1`在本机journal留历史；托管沙箱另向网站API和对象存储上传历史。**自托管的各线程共享一台机器和账号文件；每线程独立sandbox是Cloudroom Cloud能力。** GUI、托管控制层和Core的数据范围因此不同。[部署与历史说明](https://github.com/davidondrej/cloudroom/blob/a7f0f4e2386397655c42effe3c2a838d6ca1d277/core/docs/setup.md)。

## 价值

- 对多个CLI统一队列、记录和恢复，减少终端睡眠或断线带来的任务中断。
- 自托管Core提供自己的服务器、日志与备份控制入口，无需把使用GUI等同购买托管计算。
- 保留原生harness模型 / 登录方式，便于比较运行环境而非重写Agent循环。

能否可靠移动、不中断恢复和降低费用需实际验收；本轮未登录、启动任务、迁移会话或测试云服务。

## 风险边界

1. **无审批提示不等于低权限。** README明确Agent无批准提示，建议可信用户独享机器；服务账户与Agent账户分离保护管理资料，但Agent仍可读自己的模型凭据和工作文件。不要给Agent sudo或Docker socket。
2. **登录复制有数据出口。** 文档描述Codex支持仅在目标缺文件时导入文件型登录；Pi在用户同意初始设置后同步缺失provider，动态key可在Mac解析后传入VM，extensions / packages也有同步流程。这不是“只搬聊天”；凭据撤销、更新与跨机续期冲突需验证。[适配器登录说明](https://github.com/davidondrej/cloudroom/blob/a7f0f4e2386397655c42effe3c2a838d6ca1d277/core/docs/harnesses.md)。
3. **API token与网络保护分开。** Core默认loopback、请求需token；放行非loopback HTTP的开关不会自动开启TLS或防火墙。自托管必须限制后端访问，避免公网明文token。
4. **遥测与业务历史分开。** README披露桌面发送启动、线程 / 消息数、token总量、插件使用和脱敏错误，可从Privacy设置或`CLOUDROOM_TELEMETRY=false` / `DO_NOT_TRACK=1`关闭；开发运行不发。抽读实现看到启用条件、持久ID和排队发送，但没有验证实际网络字段；关闭统计不等于关闭模型请求、同步或托管历史。[遥测实现](https://github.com/davidondrej/cloudroom/blob/a7f0f4e2386397655c42effe3c2a838d6ca1d277/gui/apps/server/src/services/system/telemetry.ts)。
5. **发行与收费边界。** v212的文件保存 / 云存储和内置浏览器Publish涉及付费方案；视频所称free / open-source不代表托管计算免费。发行说明称Mac签名公证、Windows尚未签名并提供SHA256SUMS，本轮未下载制品或验证签名；Linux故障建议`--no-sandbox`会关闭相关沙箱保护，不应作为默认启动参数。
6. **备份不等于文件恢复。** 文档说明自托管应停服务后备份state目录；托管历史可幸存于VM丢失，但工作区文件与未上传历史没有同等保证，从Cloud搬历史到自托管目前不支持。源码Apache-2.0与外部harness / 托管服务条件分别适用。

## 补充建议

用独立VM和测试仓库做“一条任务 → 收据完成 → 文件核对 → 断线 / 重启 → 不重复执行 → 备份还原”，再测试停止、取消、登录失效和配额中断。只有实际目标平台与harness通过后再扩展，避免自动化恢复重复触发发布或删除。

作为服务器运营者，应单独记录Core / GUI / CLI版本、认证、监听、出站目标、日志保留、磁盘阈值、备份与费用。托管与自托管分别验收。本页仅静态抽读源码、文档和发行元数据，未装软件、读用户凭据、配对设备、授权账号、调用模型或部署服务。

## 参考资料

- [仓库API](https://api.github.com/repos/davidondrej/cloudroom)
- [GUI v212发行](https://github.com/davidondrej/cloudroom/releases/tag/gui-v212)
- [固定README](https://github.com/davidondrej/cloudroom/blob/a7f0f4e2386397655c42effe3c2a838d6ca1d277/README.md)
- [Core自部署指南](https://github.com/davidondrej/cloudroom/blob/a7f0f4e2386397655c42effe3c2a838d6ca1d277/core/docs/setup.md)
- [Core存储说明](https://github.com/davidondrej/cloudroom/blob/a7f0f4e2386397655c42effe3c2a838d6ca1d277/core/docs/storage.md)
