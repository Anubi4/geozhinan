---
title: "robots.txt 里谁在拦 AI 爬虫？86 个主流站实抓"
description: "2026 年 12 月 22 日实抓 93 个主流站的 robots.txt，86 个有效。41% 点名 AI 爬虫，28% 明确拦截；训练爬虫拦得多，搜索爬虫也没被放过，国内站多靠通配规则挡。附站长可直接用的放行/拦截清单。"
tldr: "86 个站里 24 个明确拦截至少一个 AI 爬虫。想被 AI 搜索引用，别拦 OAI-SearchBot、PerplexityBot、Claude-SearchBot；只想防训练，单独拦 GPTBot、ClaudeBot、Google-Extended、CCBot、Bytespider。"
short: "86 站 robots 实抓：谁在拦 AI 爬虫"
date: 2026-12-23T00:10:00+08:00
lastmod: 2026-12-23T00:10:00+08:00
author: ke-le
weight: __AUTO__
tags: ["robots.txt", "AI爬虫", "GEO", "GPTBot", "PerplexityBot"]
---

# robots.txt 里谁在拦 AI 爬虫？86 个主流站实抓

你的站，AI 能不能抓？很多站长答不上来。robots.txt 是几年前给百度、Google 写的，AI 爬虫这几年冒出来一堆，文件里没提过它们。

我把主流站的 robots.txt 抓了一遍，看大家现在到底怎么写的。2026 年 12 月 22 日实抓 93 个站，86 个拿到有效文件。结果一句话：国外新闻媒体在认真拦，国内大站大多没表态，AI 公司自己基本不拦同行。

86 个站里，35 个点名提到了至少一个 AI 爬虫，占 41%。明确写 `Disallow: /` 拦截的 24 个，占 28%。剩下的一多半，文件里压根没有 AI 爬虫的名字。

## 先分清两类爬虫，拦错了亏流量

AI 爬虫干的活不一样。

训练类抓回去喂模型，抓完不给你流量：GPTBot（OpenAI）、ClaudeBot（Anthropic）、Google-Extended（Gemini 训练）、CCBot（Common Crawl）、Bytespider（字节）。

搜索类是 AI 回答问题时实时抓的，抓完会在答案里标引用、给链接：OAI-SearchBot、PerplexityBot、Claude-SearchBot。

拦训练类，护的是内容。拦搜索类，等于自己退出 ChatGPT、Perplexity、Claude 的答案。这两件事别混着干。

实抓的拦截数（86 个站为分母）：

| 爬虫 | 类型 | 明确拦截 | 部分拦截 | 明确放行 |
|---|---|---|---|---|
| ClaudeBot | 训练 | 19 | 4 | 1 |
| Bytespider | 训练 | 19 | 3 | 0 |
| CCBot | 训练 | 17 | 2 | 1 |
| GPTBot | 训练 | 16 | 6 | 4 |
| Google-Extended | 训练 | 16 | 6 | 2 |
| PerplexityBot | 搜索 | 16 | 3 | 2 |
| Claude-SearchBot | 搜索 | 12 | 2 | 0 |
| OAI-SearchBot | 搜索 | 9 | 6 | 2 |
| DeepSeekBot | — | 4 | 2 | 0 |

几个数值得停一下。Bytespider 被拦 19 个，和 ClaudeBot 并列最多，明确放行它的站一个都没有。PerplexityBot 是纯搜索爬虫，被拦 16 个，跟 GPTBot 一样多。DeepSeekBot 几乎没人管，86 个站里 80 个没提它。

明确写放行的更少。GPTBot 只有 4 个站写了 `Allow: /`：Cloudflare、Apple、Netlify、The Verge。

嘴上说「拦训练、放搜索」的站长不少，文件里真这么写的只有一半。拦 GPTBot 的 16 个站，8 个把 OAI-SearchBot 一起拦了，另外 8 个只拦训练。

## 谁拦得最狠

新闻媒体。15 个国外新闻站（纽约时报、卫报、BBC、CNN、路透、彭博、华尔街日报、金融时报、经济学人、Wired、The Verge、TechCrunch、Ars Technica、Nature、Science）里，GPTBot 被 8 个明确拦截，PerplexityBot 被 10 个拦截。内容就是他们的货，态度最硬，不奇怪。

纽约时报最彻底：GPTBot、OAI-SearchBot、PerplexityBot、ClaudeBot、Claude-SearchBot、Google-Extended、Bytespider、CCBot，八个全 `Disallow: /`。BBC、CNN、彭博也差不多这个写法。

The Verge 有点意思。它明确放行 GPTBot，同时把 PerplexityBot、ClaudeBot、Google-Extended、Bytespider、CCBot、DeepSeekBot 全拦了。为什么单放 OpenAI，文件里没写，我不猜。

AI 公司自己呢？OpenAI、Anthropic、Perplexity、DeepMind、Mistral、Cohere、Hugging Face、xAI、Meta、NVIDIA 这 10 个站，GPTBot 一个都没被点名。做 AI 的不拦同行爬虫，至少明面上不拦。

开源社区里，GitHub 只明确拦截 Bytespider，GPTBot、OAI-SearchBot、PerplexityBot、ClaudeBot 都是部分拦截，跟普通爬虫一个待遇。Stack Overflow 干脆 `User-agent: *` 全拦，还加了一行 `Content-signal: search=no, ai-train=no`。

## 国内站：不点名，靠通配挡

国内组 31 个有效样本。点名拦 AI 爬虫的只有 5 个：知乎、微博、搜狐、爱奇艺、阿里巴巴。GPTBot 在国内被明确拦截 3 次，26 个站没提它。

没表态不等于放行。知乎、微博、小红书、搜狐、百度这 5 个站，`*` 规则是全拦，`Disallow: /` 写给所有爬虫，AI 爬虫自然被挡在外面，只是没被单独点名。

知乎的写法最典型：`*` 全拦，只留一个 `/tardis/jm`；再单独点名 Google-Extended，同样全拦。搜狐把 GPTBot、OAI-SearchBot、ClaudeBot、Claude-SearchBot、Google-Extended、CCBot、DeepSeekBot 编成一组整组拦截，只放行一批栏目页。爱奇艺只点名三个，GPTBot、PerplexityBot、ClaudeBot，全部全拦。

剩下的国内站，按 robots.txt 字面意思，AI 爬虫可以抓。能不能真抓到是另一回事，登录墙、验证码、反爬都不写在这个文件里。

## 三石点评

我看这组数，最大的感受是：多数站的 robots.txt 还停在 AI 爬虫出现之前的版本。41% 点名，听着不少，换个说法是 59% 的主流站从没认真想过这件事。国内更明显，31 个站只有 5 个点名。

新闻媒体拦搜索爬虫，我理解他们护内容，但代价是 AI 答案里没他们。以后用户问 AI 不点链接了，引用位就是流量入口。把 PerplexityBot 和 GPTBot 一起拦，短期护住了稿子，长期把自己从答案里删了。这笔账划不划算，各家自己算，我的判断是多数中小站不划算，你的内容没稀缺到 AI 非引不可。

还有个误会得说清。robots.txt 是君子协定，不是门锁。它只对自报家门、愿意守规矩的爬虫有效。换个 UA、不报名的抓取，它一点办法没有。真怕内容被搬，靠登录墙、付费墙、WAF 限速。robots.txt 能做的，是把态度写明白。

llms.txt 是另一回事，那是给 AI 看的目录，搜索型 AI 基本不读，我在站内另一篇测过 81 个站。robots.txt 不一样，它真有人执行，24 个站拿它明确拦了 AI 爬虫。两个文件别搞混，也别指望写了 llms.txt 就被引用。

## 站长照着改就行

想被 AI 搜索引用，搜索类三个放行，写进 robots.txt：

```
User-agent: OAI-SearchBot
Allow: /

User-agent: PerplexityBot
Allow: /

User-agent: Claude-SearchBot
Allow: /
```

只想防训练、不想被拿去喂模型，训练类单独拦：

```
User-agent: GPTBot
Disallow: /

User-agent: ClaudeBot
Disallow: /

User-agent: Google-Extended
Disallow: /

User-agent: CCBot
Disallow: /

User-agent: Bytespider
Disallow: /
```

两个坑。一是 Google-Extended 只管 Gemini 训练，不管 Google 搜索排名，拦它不伤 SEO，常有人搞混。二是规则匹配认最具体的那组：你写了 `User-agent: *` 全拦，又想放行某个搜索爬虫，必须给它单独写一组，只写 `*` 等于全拦，包括你想放行的那个。

改完自己验一下：浏览器打开 `你的域名/robots.txt` 看文件生效没有，再拿在线 robots 测试工具过一遍，别写错格式。

## 方法和样本

2026 年 12 月 22 日抓取，93 个站，86 个拿到有效 robots.txt，分母统一用 86。分组：国外 AI 公司 10、国外云与科技 12、国外新闻媒体 15、国外开源文档社区 22、国内 34（有效 31）。没抓到的 7 个剔除不算：Adobe、Intel 返回 403，Vercel、快手超时，Rust 官网、SegmentFault、腾讯官网 404 没有这个文件。Stack Overflow 返回 418 但文件内容拿到了，计入有效。

分类口径：明确拦截指该爬虫专属规则组里有 `Disallow: /`；部分拦截指只禁部分路径；明确放行指写了 `Allow: /` 或空 Disallow；未提及指文件里没出现这个爬虫名，只受 `*` 规则管辖。原始数据一站一爬虫一行，CSV 随稿留档。

样本是我挑的主流站，不是全网抽样，比例别往全网套。robots.txt 也会改，今天的数过几个月可能就不一样，隔段时间值得再抓一轮。
