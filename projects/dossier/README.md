<!-- markdownlint-disable MD013 -->

# Dossier：自托管履历、定制简历与求职跟踪

## 定位

[AienTech/dossier](https://github.com/AienTech/dossier) 把个人履历、岗位搜索、定制简历 / 求职信、申请看板及可选邮箱 / 日历接入放在自己的服务器中。主要面向 **一个可信用户、一个实例 / 数据库**，不是企业多租户ATS；无AI provider时也可手工记录岗位与申请。

2026-12-21核查：repository ID **1403649056**；最新正式 **v1.16.0**（12-13发布）、main和源码manifest均对应 `4810ce947a132941817d8b5eedad8906f440cb2f` / 1.16.0。桌面发行有Windows与Linux制品；macOS可按文档使用容器 / 浏览器，不把它写成已有Mac桌面安装器。[正式发行](https://github.com/AienTech/dossier/releases/tag/v1.16.0)、[固定README](https://github.com/AienTech/dossier/blob/4810ce947a132941817d8b5eedad8906f440cb2f/README.md)。

## 用法

本机需要Docker / Compose和约2 GB可用内存；自部署服务器指南建议至少2 vCPU、2 GB。以下只获取固定Compose与生成登录密码哈希，本轮未执行：

```bash
mkdir dossier
cd dossier
curl -fsSL -o compose.yml https://raw.githubusercontent.com/AienTech/dossier/4810ce947a132941817d8b5eedad8906f440cb2f/compose.production.yml
docker run --rm -it ghcr.io/aientech/dossier:v1.16.0 hash-password
```

在同目录创建仅自己可读的 `.env`，填写独立随机 `POSTGRES_PASSWORD`、上一命令产生的 `DOSSIER_PASSWORD=argon2id:…`、足够长的随机 `DOSSIER_SECRET`；设置 `DOSSIER_IMAGE=ghcr.io/aientech/dossier:v1.16.0`、`TZ=Asia/Shanghai`，如不发送使用统计则设 `DOSSIER_TELEMETRY=off`。上述占位说明不能原样当密码使用。再启动：

```bash
docker compose up -d
```

固定Compose把app绑定到 `127.0.0.1:3000`，PostgreSQL18数据卷挂载父目录 `/var/lib/postgresql`，另有app的 `/data` 卷。先登录并导入 / 手填测试履历；配置本地Ollama / LM Studio或托管模型后粘贴岗位，审阅差距、简历与求职信，再导出PDF。容器中的localhost不是宿主模型地址，按指南配置服务网络。

SQLite可用单文件与持久卷，桌面自带；不要在无卷容器内保存真实资料。自部署到域名需HTTPS反向代理、正确public URL、访问限制与备份。升级先备份和试恢复，固定镜像tag后仍应记录digest。

## 原理

Next.js应用经Prisma存储履历、岗位、申请、文档版本和任务；选定模型负责文本读取 / 草拟，事实检查对名字、数字、年限和资质等做规则比对并标记需核项，Chromium在服务端生成PDF。[事实检查实现](https://github.com/AienTech/dossier/blob/4810ce947a132941817d8b5eedad8906f440cb2f/src/lib/ai/fact-guard.ts)。

1.16的定制简历先在代码中按岗位文本和技能对项目 / 自定义条目排序，默认选择3个项目、每自定义节5项，再交给模型；不是让模型看到全部条目后自由选择。工作经历默认不因此省略，求职信仍可使用全份履历。覆盖要求数量和fit估计是选型辅助，不能视作招聘方评价。

可选Job agent共享每日调度、评分 / 草稿限制和滚动24小时3次首分页来源请求预算，失败也计数；准备草稿后等待审核，不自动申请。可选MCP向Claude或其他客户端提供搜索、评分、读写草稿 / 跟踪功能；可选Gmail是真实发送接口，日历有双向同步，三条权限链分别启用。

## 价值

- 将一份可维护履历与多份岗位定制文档关联，保留人工编辑和版本历史。
- 服务器、数据库与模型可自行选择；没有模型也能先做申请台账。
- 把岗位匹配、草稿、人工审核和申请状态放在同一处，适合长期跟踪与复盘。

README演示使用虚构Jane Doe、即时回答的替代AI服务，并以1.2倍速播放；不是实际模型延迟或获得offer效果证明。本轮未安装、生成PDF、联系招聘方或连接Google。

## 风险边界

1. **“只用真实经历”不是语义保证。** fact guard使用词汇、数字等规则，且会读取岗位作为比对来源；它是提示网，不能替代逐句核实职责、年限、量化成果与证书。模型可被岗位 / 邮件文本误导，不能接受安全文档关于最坏影响的表述作为独立证明。
2. **自托管数据库仍有外发。** 托管模型接收岗位及相应履历；独立scoring provider或TypeSafe评分另有数据出口。即使用本地模型，启用MCP、Google、岗位门户、通知渠道仍有对应流量。[固定隐私说明](https://github.com/AienTech/dossier/blob/4810ce947a132941817d8b5eedad8906f440cb2f/PRIVACY.md)。
3. **关闭遥测不等于停止联网。** 当前usage ping需同意或显式on；另有可关闭的更新检查、使用时最多每小时的项目notice及每日portal catalog请求。旧版1.8之前的默认统计规则不同，不把今天的说明追溯到所有版本。
4. **MCP不等于只读。** 固定tools包含草稿、状态 / 岗位管理等写操作；只读token路径会移除未标readOnly的工具，但仍可读取其允许的数据。OAuth允许的客户端、个人token的权限 / 过期 / 撤销分别核；工具集没有邮件发送 / 删除，不代表整个Dossier产品不能发送或删除。[工具实现](https://github.com/AienTech/dossier/blob/4810ce947a132941817d8b5eedad8906f440cb2f/src/lib/connector/tools.ts)。
5. **发送与收据。** Google功能默认未接入，文档要求每次发送确认；固定发送实现先发Gmail再写本地记录。若发送后遇到超时 / 数据库失败，应先核邮箱与线程再决定重试，不能将本地报错当作未发送证明。[发送实现](https://github.com/AienTech/dossier/blob/4810ce947a132941817d8b5eedad8906f440cb2f/src/lib/google/send.ts)。日历同步也需独立确认影响范围。
6. **秘密、备份与恢复。** 密码为Argon2id哈希，保存的API / Google秘密依赖 `DOSSIER_SECRET`；数据库恢复还需保管环境配置。夜间备份为明文JSON，默认保留14天；删除应用资料不清除旧备份 / 已下载副本或原邮箱。导出不包含全部运行状态、个人token及Google邮箱数据，不能代替数据库和密钥恢复演练。
7. **单实例及授权。** PDF浏览器、队列和调度在进程内，README明确一库一个实例；固定Compose app上限1 GB也不能据此推断本地模型能放进去。代码manifest为AGPL-3.0-only，修改版向他人提供网络服务时须按许可提供相应源码；外部模型、岗位源和Google条件另核。

## 补充建议

先用虚构资料完整走一次“建履历 → 手动台账 → 单岗位草稿 → 人工改动 → PDF → 导出 / 恢复”，再测模型失效、队列中断及恢复是否重复。检查CJK排版、PDF文本提取、缺经历提醒与真实岗位匹配，不把fit分数当作承诺。

作为服务器运营者，固定应用 / PostgreSQL / 镜像digest，限制代理和出站目标，核日志、数据保留、备份加密与磁盘阈值；接Google或MCP前分别试权限撤销和失效。实际发信、日历写入及自动调度均需要单独运行验收，本页只做静态核查。

## 参考资料

- [仓库API](https://api.github.com/repos/AienTech/dossier)
- [v1.16.0发行](https://github.com/AienTech/dossier/releases/tag/v1.16.0)
- [固定README](https://github.com/AienTech/dossier/blob/4810ce947a132941817d8b5eedad8906f440cb2f/README.md)
- [固定生产Compose](https://github.com/AienTech/dossier/blob/4810ce947a132941817d8b5eedad8906f440cb2f/compose.production.yml)
- [隐私与保留期限](https://github.com/AienTech/dossier/blob/4810ce947a132941817d8b5eedad8906f440cb2f/PRIVACY.md)
- [安全与部署边界](https://github.com/AienTech/dossier/blob/4810ce947a132941817d8b5eedad8906f440cb2f/SECURITY.md)
- [安装 / 升级 / 恢复Wiki](https://github.com/AienTech/dossier/wiki)
