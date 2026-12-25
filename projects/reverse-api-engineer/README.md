<!-- markdownlint-disable MD013 -->

# Reverse API Engineer：从已授权网页流量生成客户端

核查日期：2026-12-26（Asia/Shanghai）。上游 [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)，repository ID 1121759870；累计 stars / forks / open issues 为 **11,443 / 1,063 / 14**，MIT。本轮综合 / Python daily **+1,522**，不跨榜累加。本文以正式 **0.19.0 / 9aad47a** 为使用基线；main **3a4443a** 领先19次提交，源码重组和主线新选项不自动归给发行包。只做固定资料与源码抽查，未安装、抓包或调用模型。

## 定位

RAE把浏览器使用的请求整理成有类型的API客户端，适合为自有系统、授权测试站点或已有许可的数据接口制作集成原型。它组合流量观察、模型生成和执行验证，覆盖Python等十种输出语言；可选生成CLI及MCP封装。

“网页能打开”并不说明拥有批量调用、写入或再分发权限。选型应先确认目标接口和账户的授权范围、服务条款及可用的正式API，不能把该工具理解成访问控制的通行证。

## 用法

正式版的[PyPI元数据](https://pypi.org/pypi/reverse-api-engineer/0.19.0/json)确认Python >=3.11。以下是复现入口，本轮未执行：

~~~bash
pip install "reverse-api-engineer==0.19.0"
reverse-api-engineer --help
~~~

普通工作流有三种模式：manual由人操作浏览器；agent由模型操作；engineer从已有HAR重新生成。0.19.0新配置默认chrome-mcp，需Node.js20.19+；有界面模式还要求Chrome146+与人工接受连接。它使用真实Chrome登录态，**不保存HAR**，因此不能按run ID走engineer重建。auto使用Playwright MCP并保留HAR；两条路径的恢复能力不同。

敏感材料可先阅读[正式版隔离说明](https://github.com/kalil0321/reverse-api-engineer/blob/9aad47acc654b502f13d5b7aae16ad2d39e45bdd/README.md#isolated-runs)，配置isolated、本地已安装的Ollama模型和明确的allowed_origins。仅对已有、获授权的HAR使用：

~~~bash
reverse-api-engineer engineer --isolated RUN_ID --dry-run
~~~

RUN_ID须替换为自己的记录。这个dry-run检查记录、策略和模型条件，不启动生成；0.19.0隔离模式拒绝manual / agent抓取、恢复会话、交互会话和rae run，不能当成完整的隔离抓取方案。

## 原理

普通路径由浏览器记录请求，SDK模型理解端点、参数和响应，再写客户端并可能运行工具验证。generate_cli与generate_mcp默认关闭，real_time_sync默认开启；启用后Python / JavaScript / TypeScript可额外生成命令行和stdio MCP，文档要求MCP默认只读、显式环境变量才开放写操作。生成结果仍需按真实代码验收。

[隔离生成源码](https://github.com/kalil0321/reverse-api-engineer/blob/9aad47acc654b502f13d5b7aae16ad2d39e45bdd/src/reverse_api/isolated_engineer.py)则由程序自己读取HAR并归约为方法、路由、字段名和值类型，替换凭据及个人值，向本机Ollama发一次逻辑生成请求，没有Agent工具或托管模型回退；网络失败可能触发重试。源码禁用环境代理与重定向，并检查本地模型，文件通过secret scan后才整体替换isolated输出目录，不运行客户端、不复制到工作目录、不改原历史。

## 价值

工程价值是把“查看网络请求→整理参数→写SDK→验证返回结构”串起来，减少接口原型的手工整理。保留HAR的路径可重做生成；CLI / MCP可复用客户端，但接口稳定性、分页、错误处理、幂等性和授权必须另外测试。

隔离生成提供了较明确的数据处理路径；代价是本地模型资源、功能限制和人工核验。项目demo、成功生成文件和secret scan通过均不是目标接口长期可用或业务结果正确的证据。

## 风险边界

- **实际执行权限。** 普通生成会自行批准工具。[0.19.0 Codex后端](https://github.com/kalil0321/reverse-api-engineer/blob/9aad47acc654b502f13d5b7aae16ad2d39e45bdd/src/reverse_api/codex_engineer.py)明确设置full_access与不留交互批准的模式。独立配置目录、当前工作目录和不加载个人规则不等于操作系统沙箱；main新增sandbox相关代码不能直接作为0.19.0能力。
- **捕获与留存。** HAR可含Cookie、Token和响应正文；真实Chrome模式接触已有登录态。隔离生成不消除此前HAR、普通生成物或历史备份，且结构字段名 / 小写路径仍可能含个人信息。未设allowed_origins时，正式版engineer保留所有来源的脱敏结构。
- **自动安装与宿主配置。** 浏览器工具和SDK可能下载依赖；agent-browser路径会尝试全局npm安装再回退npx。agy运行时临时写入其MCP配置，其他agy会话也能看到，清理 / 崩溃恢复需另测。
- **费用与回执。** 普通模型、浏览器工具、重试和目标API均有独立成本。agy记账0表示使用订阅；未知模型价格也可能估算0，不能据此认定免费。运行生成客户端可能产生真实网络写入，应先审查代码。
- **许可证。** 根MIT只覆盖本项目代码，不授予目标数据、网站、品牌或SDK服务的使用权；本轮未核发行制品与PyPI文件的字节一致性。

## 补充建议

先在自有假数据站点固定0.19.0、模型、浏览器provider和依赖，用只读接口核字段、分页与失败行为。记录本地生成 / 托管调用、重试次数、真实账单和输出差异；以服务端回执判定写入成功，避免超时后重复执行。隔离方案另测拒绝远端模型、来源过滤、残留文件和恢复，验收通过后再扩大范围。

## 参考资料

- [正式发行0.19.0与变更](https://github.com/kalil0321/reverse-api-engineer/releases/tag/v0.19.0)
- [固定正式README](https://github.com/kalil0321/reverse-api-engineer/blob/9aad47acc654b502f13d5b7aae16ad2d39e45bdd/README.md)、[默认配置](https://github.com/kalil0321/reverse-api-engineer/blob/9aad47acc654b502f13d5b7aae16ad2d39e45bdd/src/reverse_api/config.py)
- [正式tag与main比较](https://github.com/kalil0321/reverse-api-engineer/compare/9aad47acc654b502f13d5b7aae16ad2d39e45bdd...3a4443a404ac90fe197e6cfadc04840a462d7c4c)
- [仓库API](https://api.github.com/repos/kalil0321/reverse-api-engineer)、[固定MIT许可](https://github.com/kalil0321/reverse-api-engineer/blob/3a4443a404ac90fe197e6cfadc04840a462d7c4c/LICENSE)
