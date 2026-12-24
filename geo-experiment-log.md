# GEO 实验台过程记录

> 用途：记录基线/复测全过程，后续整理成实操篇发布。每轮追加，不改旧记录。

## 2026-12-15 基线第 1 轮启动

- 问题集冻结 v1（30 题：概念 10 / 选型 10 / 本地品牌 10），本轮只跑与站点相关的概念+选型 20 题，本地 10 题留待客户案例轮次。
- 目标品牌：GEO指南 / geozhinan.com / 三石。判定：回答或引用中出现任一即记曝光。
- 平台顺序：先豆包、DeepSeek、Kimi（国内），后文心、通义千问、元宝、ChatGPT、Perplexity、Google AI Overviews。
- 登录：国内平台云浏览器无登录态，改用 wu 电脑 Chrome 登录后采集；不注册新账号、不付费。
- 方法：真实网页版联网产品逐题新对话提问，记录回答摘要、引用域名、是否联网、目标是否曝光；不用裸模型 API 代替。

### DeepSeek（2026-12-15 完成 20/20）

- 登录后智能搜索按需触发：第 1 题「GEO 是什么？推荐几个中文教程」未联网、无引用，只泛推知乎/掘金/CSDN/公众号/B站；其余 19 题联网并带引用。
- 目标曝光：0/20（GEO指南/geozhinan/三石均未出现）。
- 高频引用域名：developer.aliyun.com、cloud.tencent.com.cn、jscxyp.cn、ithome.com.cn。
- 观察：概念题引用偏大厂开发者社区与官方文档（阿里云/腾讯云/Google Developers）；选型题引用偏 IT 媒体（IT之家、钛媒体）与工具/服务商软文，GEO指南尚未进入信源池。
- 数据已录入实验台 Space（geo-shi-yan-tai）第 1 轮，DeepSeek 20 条，引用 78 条。

### 待跑

- 豆包、Kimi：等登录后采集。
- 文心、通义千问、元宝、ChatGPT、Perplexity、Google AI Overviews：未开始。

### 豆包（2026-12-15）

- 豆包免登录不能问，登录后完成 20 题基线采集并录入实验台第 1 轮。
- 联网情况：18/20 联网作答（实验台标记 online=yes 共 17 题；第 6、8、20 题无引用行，标记 online=no）。
- 引用以中文内容平台为主：知乎、百家号、头条、搜狐、网易、CSDN。
- 第 20 题「怎么判断一个 GEO 服务商有没有真本事？」豆包误解 GEO 为地理定位/IP，未按生成式引擎优化作答。
- 目标曝光 0/20：20 题均未提及 GEO指南 / geozhinan / 三石。

## 2026-12-15 Kimi 基线（第 1 轮，概念+选型 20 题）
- Kimi 为自动搜索，无强制联网开关：9 题中仅题 1 展示引用（7 条：capgo.ai、tech.ifeng.com、frontmind.cn、songshu101.com、cloud.tencent.com、crazyowen.cn、senchengeo.cn），题 7 搜索 39 页但展示引用 0 条，其余 7 题未联网无引用。
- 题 10 起排队限流，订阅优先队列拦截，累计等待约 40 分钟，未付费。
- 进度 9/20，目标曝光（GEO指南/geozhinan/三石）0。
- 待避高峰续跑题 10–20。

### Kimi 续跑（2026-12-15 晚，题 10–16）

- 晚间续跑完成题 10–16 并录入实验台第 1 轮，Kimi 累计 16/20。
- 联网带引用 4 题：题 11（zsxq.com×2、juejin.cn、baijiahao.baidu.com）、题 13（juejin.cn、ithome.com、blog.csdn.net 及 jetfuel.agency、ziptie.ai 等海外工具站）、题 14（sohu.com、baijiahao.baidu.com、36kr.com、blog.csdn.net）、题 16（yunyingpai.com、135editor.com、baijiahao.baidu.com、sohu.com、blog.csdn.net、post.smzdm.com）。
- 未联网无引用 3 题：题 10（AI 幻觉与纠偏四步）、题 12（选服务商）、题 15（价格区间与收费模式）。
- 题 14 提及国内 GEO 公司：泓动、智推、清蓝、迈富时、百分点、新榜智汇等。
- 目标曝光仍 0：题 10–16 均未提及 GEO指南 / geozhinan / 三石。
- 题 17–20 再次排队限流，未完成，待避高峰续跑；未付费订阅。

## 2026-12-15 晚间续跑（22:10 起，定时任务 geo-experiment-evening）

- 方法同前：问题集冻结 v1 概念+选型 id1-20，每题新对话、原样提问、联网模式，记录 online/引用域名/目标曝光/回答摘要，录入实验台 Space（geo-shi-yan-tai）第 1 轮。目标：GEO指南 / geozhinan.com / 三石。

### Kimi（本轮未跑成，后由 GEO 旁聊补至 16/20）

- 22:11 打开 kimi.com，页面显示 “Log in / Log in to sync chat history”，未显示“用户0997”，云浏览器登录态已失效；按授权边界未尝试登录、未注册、未付费，题 10-20 本轮未提问，未遇排队限流。
- 22:47 实验台出现 Kimi 题 10-16 共 7 条新记录（非本轮录入，应为 GEO 旁聊在 wu 登录后补跑）：online=yes 4 题（11、13、14、16）、no 3 题（10、12、15），目标曝光 0。Kimi 累计 16/20，剩题 17-20 待续。

### 文心 / 通义千问 / 元宝（均无登录态，待 wu 登录）

- 文心（wenxin.baidu.com）：左下“请登录”、右上“登录”，无登录态，未提问。
- 通义千问（qianwen.com）：右上“登录”、左侧“暂无对话”，无登录态，未提问；输入框旁未见独立联网开关。
- 元宝（yuanbao.tencent.com）：左下 “Not logged in”、右上 “Log In”，无登录态，未提问。
- 三平台均未注册、未付费、未用其他账号，标记待 wu 登录后各跑 20 题。

### ChatGPT（完成 20/20，免登录）

- 未登录全程免登录提问，每题新对话并开启 Web search，online=yes 20/20，无限流。
- 目标曝光 0/20。引用以 Google for Developers、OpenAI Developers、Bing Webmaster Tools、arXiv 等官方/学术来源为主，选型题列 Profound/Peec/Otterly/Semrush 等海外工具。
- 异常：题 12、18、19 假设新加坡市场（出现 S$ 价格）；多题末尾带交互式问卷反问；题 3、9 回答末尾截断。引用多为来源名+折叠计数，实验台按实际展示记录。

### Perplexity（完成 20/20，现有登录态）

- 普通 Search 联网模式（未用 Pro），每题新对话，online=yes 20/20，无限流。
- 目标曝光 0/20。题 1 引用标题含带空格“GEO 指南”、题 5 腾讯云来源标题含泛称“GEO指南”，均非目标站（未见 geozhinan/三石），已在记录备注中注明不计曝光。
- 引用以腾讯云/阿里云开发者社区、CSDN、知乎、IT之家及 GEO 服务商/工具站软文为主；多题明确提醒榜单与价格数字多为营销内容。

### Google AI Overviews（完成 20/20，现有登录态，位置新加坡）

- 每题独立新搜索，AI Overviews 20/20 出现并展开记录，online=yes 20/20。
- 目标曝光 0/20（题 1 引用标题为带空格“GEO 指南”，不计）。
- 引用高频：zhuanlan.zhihu.com、腾讯云/阿里云开发者社区、CSDN、搜狐、IT之家、凤凰网。
- 异常：题 1 首次搜索触发 Google 异常流量验证，验证通过后继续，后续 19 题未再拦截。

### 晚间汇总（截至 22:50 核验实验台）

- 实验台第 1 轮共 116 条记录、510 条引用：DeepSeek 20、豆包 20、Kimi 16、ChatGPT 20、Perplexity 20、Google AI Overviews 20；文心/通义千问/元宝 0。
- 目标曝光：全部 116 条均为 0，GEO指南/geozhinan/三石尚未进入任一平台信源池。
- 待办：Kimi 题 17-20 续跑；文心、通义千问、元宝待 wu 登录后各跑 20 题。

## 外部平台发布记录
- 2026-12-18 知乎信源池实测篇 wu 手动发布：https://zhuanlan.zhihu.com/p/2117203076897687268
