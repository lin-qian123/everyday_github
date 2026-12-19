<!-- markdownlint-disable MD013 -->

# AiToEarn：内容生成、渠道发布与运营的统一入口

## 定位

[yikart/AiToEarn](https://github.com/yikart/AiToEarn) 将内容制作、素材 / 草稿、社媒账号、发布排期与互动操作放到一个工作台，并提供Agent技能与MCP。项目自称内容营销Agent；“变现”“一键多平台”属于产品目标，不是收入保证或所有账号的可用性承诺。

2026-12-20核查：repository ID **937970237**；主线 `13c893d103f98d1698ab12749072ff88c48c3995`。最新GitHub非预发行仍为 **v2.5.0**（06-24发布，tag `3140363cfafda60adbf932a882220505c3f16b27`），主线领先 **92提交**。以下以固定主线文档 / 配置为主，不将其全归给六月发行或当前Docker镜像。[版本比较](https://github.com/yikart/AiToEarn/compare/3140363cfafda60adbf932a882220505c3f16b27...13c893d103f98d1698ab12749072ff88c48c3995)。

## 用法

可选托管网页、Agent连接或自部署。首次建议只写稿 / 保存草稿，先确认站点与账号，再发布。

| 接入 | 本轮资料明确的入口 | 注意事项 |
| --- | --- | --- |
| 技能 / 插件 | 中国站`/api/ai/agent/mcp`或国际站同路径，OAuth | 当前连接指南要求使用OAuth；核实际URL与`list_channel_platforms`，绑定账号另查`list_channel_accounts`。 |
| API Key MCP | `/api/unified/mcp`，header `x-api-key` | README单列的另一入口；Key必须与中国 / 国际站匹配，不能拿来替代插件OAuth。 |
| Docker | Nginx统一入口8080，Web / Server / AI及MongoDB、Redis、RustFS | 先配置认证、服务间令牌和数据库 / 存储，再启动；默认自动登录适合隔离试用。 |

[固定README](https://github.com/yikart/AiToEarn/blob/13c893d103f98d1698ab12749072ff88c48c3995/README.md)、[OAuth连接说明](https://github.com/yikart/AiToEarn/blob/13c893d103f98d1698ab12749072ff88c48c3995/skills/aitoearn/references/connection.md)、[在线Docker部署](https://docs.aitoearn.ai/zh/use/installer)。

自部署的准备入口如下，**此处只检查Compose，不执行启动**：

```bash
git clone https://github.com/yikart/AiToEarn.git
cd AiToEarn
git checkout 13c893d103f98d1698ab12749072ff88c48c3995
# 先按部署指南配置两个config.yaml与同一JWT_SECRET环境变量
docker compose config --quiet
```

在线指南要求`auth.secret`与导出的`JWT_SECRET`一致，两个服务的`auth.internalToken`及Server的`aiClient.token`对应；密钥至少32字符且无空白。验证配置后才运行`docker compose up -d`。README提到的本地`DOCKER_DEPLOYMENT_CN.md`在此SHA不存在（原生404、tree未见），使用上面的在线指南，不能把缺失路径当作已读资料。

## 原理

Web管理草稿、素材与账号；Server负责渠道、授权和发布流程；AI服务编排生成；Redis用于缓存 / 队列，MongoDB保存业务信息，RustFS提供S3兼容存储。配置文件以可写卷挂入服务。[固定Compose](https://github.com/yikart/AiToEarn/blob/13c893d103f98d1698ab12749072ff88c48c3995/docker-compose.yml)。

**Server Relay**帮助完成发布平台授权；**AI Relay**接入平台提供的模型，两者不是同一个开关。自部署仍可向官方Relay、模型服务商和社交平台发送数据。具体渠道由运行站点的工具目录及平台元数据决定：某些渠道要走浏览器插件，不能承诺全部服务器端直发。[v2.5.0说明](https://github.com/yikart/AiToEarn/releases/tag/v2.5.0)、[发布指南](https://github.com/yikart/AiToEarn/blob/13c893d103f98d1698ab12749072ff88c48c3995/skills/aitoearn/references/publishing.md)。

## 价值

- 统一素材、文案、排期和发布记录，减少在多个渠道间复制内容。
- 为Agent提供可查询的渠道规则与状态回查入口，便于将生成和发布串成工作流。
- 自部署提供业务数据、配置、服务运维与备份的控制入口，适合需要自行运营的团队。

是否节省时间或带来收入，需要实测内容质量、授权稳定性、平台限制、审核通过率和全部费用；本轮没有接入业务账号或发布内容。

## 风险边界

1. **授权即涉及账号能力。** 配置示例中X包含发帖、点赞、关注写权限，Instagram包含发帖 / 管评论等scope；示例不证明真实获批范围，应逐账号核验并测试撤销。[Server配置](https://github.com/yikart/AiToEarn/blob/13c893d103f98d1698ab12749072ff88c48c3995/project/aitoearn-backend/apps/aitoearn-server/config/config.yaml)。
2. **不存在统一人工批准保证。** 技能发布指南要求在授权的发布请求中完成操作，省略`publishAt`默认立即发布；这是上游工作流约定，不能解释为每次都有产品级确认弹窗。请求超时先回查记录，避免重复发布；AI标记也需结合渠道规则核验。
3. **部署样例需收敛。** Compose使用多项`latest`与应用`pull_policy: always`；固定源码不等于固定镜像。MongoDB / Redis等有示例密码，端口映射未限定127.0.0.1；自动管理员token置共享卷并由Web读取。公网部署前需替换默认值、限制端口并独立验证认证与恢复，不能把“三条命令”当生产验收。
4. **费用与数据出口分层。** 模型生成、媒体探测、存储、Relay及平台操作可能分别收费；发布指南明确部分probe按次计费。MIT不意味着服务免费，`NEXT_TELEMETRY_DISABLED=1`仅是Next.js统计设置，不证明业务服务没有外发。
5. **许可存在不同标注。** 根LICENSE为MIT，但`skills/aitoearn/SKILL.md`元数据写`Proprietary`；再分发技能前应向维护者澄清适用范围。文稿、图片、音乐与第三方API另有授权条件。[根许可](https://github.com/yikart/AiToEarn/blob/13c893d103f98d1698ab12749072ff88c48c3995/LICENSE)、[技能入口](https://github.com/yikart/AiToEarn/blob/13c893d103f98d1698ab12749072ff88c48c3995/skills/aitoearn/SKILL.md)。

## 补充建议

先选单个测试账号，完成“渠道查询 → 草稿 → 人工审阅 → 一条发布 → 原平台核对 → 取消 / 删除 / 撤销授权”闭环。按站点记录任务ID、发布记录ID和目标账号；返回不明时只在原站回查。批量运营前设费用上限、重复发布控制和失败处理。

作为服务器运营者，还需固定镜像digest、备份MongoDB / 素材 / 配置与秘密，测试自动登录策略、密钥轮换和断线恢复。本页为静态资料解读；未安装插件、运行Compose、读取用户秘密、授权社媒、调用生成 / 付费工具或实际发帖。

## 参考资料

- [仓库API](https://api.github.com/repos/yikart/AiToEarn)
- [固定README](https://github.com/yikart/AiToEarn/blob/13c893d103f98d1698ab12749072ff88c48c3995/README.md)
- [v2.5.0发行](https://github.com/yikart/AiToEarn/releases/tag/v2.5.0)
- [在线Docker部署](https://docs.aitoearn.ai/zh/use/installer)
- [发布与回查指南](https://github.com/yikart/AiToEarn/blob/13c893d103f98d1698ab12749072ff88c48c3995/skills/aitoearn/references/publishing.md)
