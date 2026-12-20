<!-- markdownlint-disable MD013 -->

# Mimik：将真实操作录成可编辑步骤指南

## 定位

[westpoint-io/mimik](https://github.com/westpoint-io/mimik) 是浏览器扩展与桌面录制工具，将点击、输入、导航和截图整理为步骤文档，适合SOP、产品教程、入职培训与故障复现。基础录制无需模型；可选AI描述、转写与视频配音需另设provider或自己的兼容服务。

2026-12-21核查：repository ID **1187304686**，默认分支是 **dev**，SHA `aafb84eb6595991cc4e9a97eaefef9bd0acc3a9c`。12-15正式扩展版 **v1.8.0** 对应 `3d907433a06184d0e4c00b1650e643672299390d`，桌面 **desktop-v1.4.0** 对应 `cf3bd11580b40b025df6b90f95ab58b00f4e16dd`。dev相对两tag分别ahead3 / behind50、ahead3 / behind46，均分叉；dev扩展包配置仍1.6.0，不能把默认分支版本号当作最新发行。[扩展发行](https://github.com/westpoint-io/mimik/releases/tag/v1.8.0)、[桌面发行](https://github.com/westpoint-io/mimik/releases/tag/desktop-v1.4.0)。

## 用法

从[官网](https://mimik.westpoint.io/)进入Chrome / Firefox / Edge商店；离线安装或桌面版按各自固定发行页选择。桌面本轮发行资产为Windows安装器和Linux x86_64的deb / AppImage / rpm，**没有macOS制品**；发行说明提macOS QA不等于已发布Mac版。Linux录制要求X11；Ubuntu24.04+按上游用deb，不能把AppImage失败写成整个平台不可用。

1. 在专用测试页面开始录制，按真实顺序完成操作，需要时Pause / Resume。
2. 扩展中如需遮挡敏感信息，主动进入Smart blur，确认各类匹配及手动区域，再继续录制；它不是默认常驻过滤器。
3. 停止后在编辑器检查每一步截图、文字、链接和顺序；需要时裁剪、遮挡、改写。
4. 分享PDF / DOCX / HTML / Markdown，或GIF / MP4；需要对方继续编辑与Guide Me回放时导出 `.mimik` 文件。普通导出文档不是可恢复备份。
5. AI描述、录音转写和导出配音分别启用、分别设置服务；不配置云provider仍可录制、编辑和导出。清浏览器数据或换机前先备份并验证导入。

Smart blur与Guide Me依赖网页DOM，仅扩展提供，桌面不能照搬。指南回放涉及真实网页动作，先用测试账号，尤其避免把提交、删除或付款流程作为无副作用演示。

## 原理

扩展监听页面动作，抽取元素及相邻控件上下文，合并快速重复操作，再与截图和标注组成步骤；桌面另使用原生捕获与窗口 / 可访问性元数据。共用core与UI负责编辑及导出。Guide Me利用页面目标引导 / 回放，不是任意网页都能稳定执行的通用Agent。

可选AI描述主要使用文本上下文而非截图。固定DOM实现含页面标题、路径、控件标签及普通字段最多50字符，密码 / 已遮挡字段有替换；桌面上下文另含应用、窗口标题及目标值最多120字符。**“不传截图”不等于“不传敏感信息”。** [DOM上下文](https://github.com/westpoint-io/mimik/blob/3d907433a06184d0e4c00b1650e643672299390d/packages/core/src/capture/dom/context.ts)、[桌面上下文](https://github.com/westpoint-io/mimik/blob/3d907433a06184d0e4c00b1650e643672299390d/packages/core/src/capture/ai/screen-context.ts)。

`.mimik` 是带manifest、截图和README的ZIP。固定bundle默认剔除输入值、将URL裁到origin + path，并将图像遮挡写入像素；选项可改变。剔除规则不能保证标题、正文、路径及所有截图都不含秘密。[bundle实现](https://github.com/westpoint-io/mimik/blob/3d907433a06184d0e4c00b1650e643672299390d/packages/core/src/transfer/bundle.ts)。

## 价值

- 将真实操作变成可继续编辑的步骤，便于持续修订培训资料与复现报告。
- 基础流程在本机处理，减少自建录屏后端和账户系统的成本。
- 文档、视频和可导入文件分别满足阅读、展示与维护需求，可选自托管AI服务提供数据出口控制。

README所称轻量上下文和相对视觉模型的节费是作者估算，本轮未做同任务费用 / 正确率比较。

## 风险边界

1. **权限范围。** 固定扩展配置声明tabs、scripting、webNavigation、storage等；Chromium使用 `<all_urls>` host权限，Firefox为可选host权限并声明websiteActivity。权限声明不是实际只读取目标页的证明；浏览器录制与桌面屏幕 / 输入权限分别批准。[固定配置](https://github.com/westpoint-io/mimik/blob/3d907433a06184d0e4c00b1650e643672299390d/apps/extension/wxt.config.ts)。
2. **Smart blur覆盖有限。** 顶层DOM扫描不涵盖iframe、Shadow DOM、画布 / 图片文字等，也不自动涵盖点击Done后新出现的数据；已录旧截图不会追溯遮挡。桌面截图与口述音频另查。
3. **本地存储与网络出口分开。** [隐私政策](https://mimik.westpoint.io/privacy/)披露默认favicon请求向Google发送站点域名，当前无关闭设置；AI发文本、转写发音频、配音发步骤文字给所选服务。密钥本地保存仍用于向provider鉴权，不代表密钥从不出机。
4. **标题与正文有额外信息。** 政策说明生成指南标题还发送步骤URL，重写发送已有文字及指令；Smart blur只挡部分页面信息，不是所有AI请求的通用脱敏。选择自有endpoint也应核日志、路由和费用；“15—30倍更便宜”不是账单承诺。
5. **分享须逐格式检查。** bundle默认裁掉query / fragment，但path本身也可能敏感；部分值通过文本匹配清理，有漏检可能。完整转写本地保留、不进分享bundle，但先前已发给转写服务。不同导出格式不能仅凭bundle源码推定同等清理。
6. **版本与验收。** 扩展 / 桌面独立发布，商店更新可能滞后；MIT适用于项目代码，服务费用、所录软件及素材权限另算。当前compare中README和本页所引功能源码无差异，不表示两发行与dev整体相同；本轮未装包、录屏、回放或核签名 / 运行流量。

## 补充建议

先做含测试邮箱、密码框、URL参数、iframe和动态页面的短流程，分别检查录制前后遮挡、AI请求内容、导出截图 / 文本 / 链接和导入还原。AI输出准确性、截图完整性、回放副作用与实际费用分开验收。

团队采用时明确谁持有录制文件、外发渠道、保留时间、浏览器 / 桌面权限和provider。若部署自有AI服务，另准备认证、网络范围、日志与费用控制；Mimik自身不要求搭建中央分享服务。

## 参考资料

- [仓库API](https://api.github.com/repos/westpoint-io/mimik)
- [固定README](https://github.com/westpoint-io/mimik/blob/3d907433a06184d0e4c00b1650e643672299390d/README.md)
- [扩展v1.8.0](https://github.com/westpoint-io/mimik/releases/tag/v1.8.0)
- [桌面v1.4.0](https://github.com/westpoint-io/mimik/releases/tag/desktop-v1.4.0)
- [扩展tag与dev比较](https://github.com/westpoint-io/mimik/compare/3d907433a06184d0e4c00b1650e643672299390d...aafb84eb6595991cc4e9a97eaefef9bd0acc3a9c)
- [桌面tag与dev比较](https://github.com/westpoint-io/mimik/compare/cf3bd11580b40b025df6b90f95ab58b00f4e16dd...aafb84eb6595991cc4e9a97eaefef9bd0acc3a9c)
- [隐私政策与外发字段](https://mimik.westpoint.io/privacy/)
