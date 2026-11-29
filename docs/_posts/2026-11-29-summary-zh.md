---
layout: default
title: "Horizon 中文日报 · 2026-11-29"
date: 2026-11-29
lang: zh
generated_by: horizon-pages
---

> 从 53 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [谷歌要求 AI 代理经 MCP 接入 Workspace](#item-tech-news-1) ⭐️ 8.0/10
2. [Audible 移除已购有声书下载选项，用户反弹](#item-tech-news-2) ⭐️ 7.0/10
3. [Gmail“Send as”将于 2027 年 1 月终止第三方地址支持](#item-tech-news-3) ⭐️ 7.0/10
4. [PocketBase 迁离 GitHub，改用维护者自建 BugStage](#item-tech-news-4) ⭐️ 6.0/10
5. [用代码生成图像的优势：可编辑性胜过专用图像模型](#item-tech-news-5) ⭐️ 6.0/10
6. [OpenAI 反诉苹果，指控其非法施压供应商](#item-tech-news-6) ⭐️ 5.0/10

**财经新闻**
1. [萨博获乌克兰 4.5 亿欧元雷达订单](#item-finance-news-1) ⭐️ 7.0/10
2. [大众汽车抗辩印度 12 亿美元税务要求](#item-finance-news-2) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [谷歌要求 AI 代理经 MCP 接入 Workspace](https://www.theinformation.com/articles/google-triggers-backlash-changes-agent-access-gmail-apps) ⭐️ 8.0/10

据报道，谷歌将从明年 2 月起要求开发者让 AI 代理通过其 MCP 服务器接入 Gmail 等 Workspace 应用，而不再直接调用 REST API。新规覆盖整个 Workspace 系列，AI 代理读取用户邮件和文档的入口将改到谷歌的 MCP 服务器。消息传出后，开发者中出现明显反对声音；目前披露的信息未说明迁移工具、兼容期限或具体技术限制。

telegram · zaihuapd · 11月29日 03:00

**「背景」** 此前，开发者可以让 AI 代理直接调用 Workspace 的 REST API 来读取 Gmail、Drive 等数据；Google 后来在 Workspace API 条款中新增“AI Tools Addendum”，将这类代理访问纳入单独约束。依据该调整，自 2027 年 2 月 1 日起，AI 代理须通过谷歌的 MCP 服务器或 CLI 接入 Gmail、Drive 等 Workspace 应用，而不是继续走原有 REST API 路径。

**「影响」** 对已用 Workspace REST API 构建 AI 代理的开发者而言，现有集成需要改为经谷歌 MCP 服务器调用 Gmail 等应用，代理的接入路径将随之改变；报道未说明谷歌是否提供过渡工具。

<details><summary>参考链接</summary>
<ul>
<li>Google Workspace terms now require AI agents to use its MCP servers - MLQ.ai</li>
<li>Google bans AI agents from Gmail APIs that ordinary apps can still use - MACCUS</li>

</ul>
</details>

**标签**: `#Google Workspace`, `#MCP`, `#AI agents`, `#API policy`, `#developer backlash`

---

<a id="item-tech-news-2"></a>
### [Audible 移除已购有声书下载选项，用户反弹](https://consumerrights.wiki/w/Audible_removes_download_option_for_purchased_audiobooks) ⭐️ 7.0/10

据 consumerrights.wiki 的条目，Audible 已移除已购有声书的下载选项，购买者因此无法使用该功能将书下载到本地。该条目把此举与数字所有权及平台锁定争议联系起来。由于没有 Audible 的原始公告、条款文本或生效日期，具体适用范围以及是否追溯影响既有购买仍不明确。

hackernews · DeepLogin · 11月28日 11:51 · [社区讨论](https://news.ycombinator.com/item?id=50676723)

**「此前的下载方式」** Audible 的美国网站此前提供已购有声书的直接下载入口；consumerrights.wiki 的记录显示该入口已被移除。Audible 的帮助文档现在把电脑端下载指向仅支持 Windows 10 和 11 的 AudibleSync，且通过该应用下载的内容只能传输到兼容的 MP3 播放器或无障碍设备，Mac 用户则被引导到另一套下载说明。

**「实际影响」** 对已经购买有声书并在第三方播放器里管理它们的用户来说，最直接的后果是：这些已购内容不再有官方途径导出到 Audiobookshelf 等自建书库，长期积累的书库迁移计划因此受阻。评论中多位长期会员表示正是出于这一原因取消了订阅，并提到会员积分在取消订阅后作废、一年后过期等限制，使已购内容更难随用户离开。这些后果来自用户自述，所提供的材料中没有 Audible 对是否保留任何导出方式或替代方案的说明。

**「社区讨论」** 在 Hacker News 讨论中，多名自称长期付费的用户表示已取消或准备取消 Audible 会员，理由是无法接受付费后不能永久下载，并提到仍通过 Audiobookshelf 管理本地书库。也有评论者称，Audible 会在取消会员后使用户已付费购买的 credits 失效，且 credits 还会在一年后过期，并把这视为锁定用户的手段。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://consumerrights.wiki/w/Audible_removes_download_option_for_purchased_audiobooks">Audible removes download option for purchased audiobooks</a></li>
<li><a href="https://gagadaily.com/forums/topic/432734-audibles-has-removed-download-button-for-purchased-audio-books/">Audibles Has Removed Download Button For Purchased Audio Books</a></li>

</ul>
</details>

**标签**: `#digital ownership`, `#DRM`, `#Audible`, `#Amazon`, `#consumer rights`

---

<a id="item-tech-news-3"></a>
### [Gmail“Send as”将于 2027 年 1 月终止第三方地址支持](https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing) ⭐️ 7.0/10

评论者引用的 Google 官方支持页面称，从 2027 年 1 月起，Gmail 网页版和移动应用将不再支持通过第三方邮箱地址发信，即取消面向工作别名或非 Gmail 账户的“Send as”功能。这是已宣布、尚未生效的计划；目前公告将变更范围限定为第三方邮箱账户。

hackernews · tombakerbuilds · 11月28日 20:07 · [社区讨论](https://news.ycombinator.com/item?id=50681509)

**「背景」** Gmail 的“Send as”功能长期允许用户通过 SMTP 以自己的外部地址发信，常见用途包括自定义域名邮箱和非 Gmail 账户。Google 帮助页面已将这项第三方邮箱支持列为 2027 年 1 月终止的功能，而迁移指南指出 Gmail 自有地址和 Workspace 别名不在此次调整范围内。

**「影响与应对」** 依赖 Gmail 以工作别名或自有域名地址发信的用户，从 2027 年 1 月起将无法再在 Gmail 网页版和移动应用中用这些第三方地址发信；需要在截止前把发信流程迁到其他邮件客户端或发信服务，否则将无法继续从 Gmail 以这些地址发信。把 Cloudflare Email Routing 的收信转发与 Gmail 的“Send as”搭配使用的用户尤其要重新检查发信路径，因为收信转发本身并不等于仍能以该地址发信。

**「社区讨论」** 有评论者表示，为此将首次改用 Thunderbird 等非网页邮件客户端；也有人询问 Cloudflare 免费邮件转发配合 Gmail“Send as”的方案应换成什么，并担心此举加强生态锁定。还有评论者称，通过“Send as”发出的邮件仍显示经由 Gmail 地址代发，可能暴露原 Gmail 地址。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://support.google.com/mail/answer/17101213?hl=en">Learn about changes to third-party email account support in Gmail</a></li>
<li><a href="https://shipmail.to/blog/gmail-send-as-ending-january-2027">Gmail &quot;Send as&quot; Ends in January 2027: Migration Guide</a></li>
<li><a href="https://dawid.dev/dev/ops/gmail-smtp-cloudflare-email-routing-complete-guide">Cloudflare Email Routing with Gmail: Send As over SMTP</a></li>
<li><a href="https://developers.cloudflare.com/email-service/get-started/route-emails/">Route emails · Cloudflare Email Service docs</a></li>

</ul>
</details>

**标签**: `#Gmail`, `#Google`, `#email`, `#product changes`, `#Cloudflare Email Routing`

---

<a id="item-tech-news-4"></a>
### [PocketBase 迁离 GitHub，改用维护者自建 BugStage](https://github.com/pocketbase/pocketbase/issues/7872) ⭐️ 6.0/10

PocketBase 已从 GitHub 迁移到 BugStage：这是由同一维护者开发、面向单人维护项目的自托管 Git 平台，PocketBase 目前托管在其自有实例上。维护者把 BugStage 定位为“副项目的副项目”，称其按个人需求定制、适用范围很窄，并提醒用户调低预期。现有材料没有说明迁移时间表，也未说明原 GitHub 仓库是否会保留镜像。

hackernews · p2detar · 11月28日 22:12 · [社区讨论](https://news.ycombinator.com/item?id=50682659)

**「背景：从 GitHub 迁往自建 git forge」** PocketBase 是一个以单文件形式分发的开源后端（内嵌 SQLite），采用 MIT 许可证，长期主要由单一维护者 Gani Georgiev 开发，其代码仓库与 issue 跟踪此前一直设在 GitHub 上。据检索到的页面快照，迁移消息通过 GitHub 上的一个 issue 公布，而该 GitHub 仓库的 Issues 区现已显示为只读（tool-1-1、tool-1-2）。接收方 BugStage 由同一位维护者开发；按社区评论者的介绍，它是为单人维护项目裁剪的简易 git forge，本身是 PocketBase 之外的个人副项目（tool-1-2）。

**「影响」** 对 PocketBase 用户和贡献者来说，迁移意味着协作入口转到维护者自建的 BugStage；后续代码可见性取决于维护者持续支付服务器和域名费用并修补 forge 软件。评论者指出，GitHub 仓库可免费归档后继续公开，而自托管实例在维护者失去兴趣后没有同样的零成本留存路径。

**「社区讨论」** 评论中有人赞赏 BugStage 把“请调低预期”的局限提示放在显眼位置，也有人担心自托管 forge 的长期可持续性：维护者一旦失去兴趣，仍需有人承担服务器、域名和补丁维护。另有开发者表示正考虑用 Gitea、k3s 和 Cloudflare Tunnel 自托管未来项目，反映出自托管方案在成本与运维之间的取舍。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/pocketbase/pocketbase/issues">Issues · pocketbase/pocketbase · GitHub</a></li>
<li><a href="https://github.com/pocketbase/pocketbase">GitHub - pocketbase/pocketbase: Open Source realtime backend ... Extend with Go - Migrations - Docs - PocketBase Extend with JavaScript - Migrations - Docs - PocketBase PocketBase deja GitHub y se muda a su propio dominio Andrew111 on X: &quot;PocketBase 从 GitHub 迁移至自建的 BugStage 平台 ... PocketBase has moved off GitHub - semasocial.com</a></li>

</ul>
</details>

**标签**: `#open-source`, `#github`, `#self-hosting`, `#developer-tools`, `#pocketbase`

---

<a id="item-tech-news-5"></a>
### [用代码生成图像的优势：可编辑性胜过专用图像模型](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 6.0/10

Simon Willison 在 11 月 28 日的文章中提出，2026 年下半年发布的前沿大模型（他举的例子包括 Gemini 4 Neon、Claude Opus 5.5 和 GPT-6 Astra）在视觉推理与设计上明显强于前代，让模型用代码定义图像（SVG、HTML/CSS、Canvas、Blender 脚本、WebGPU shader、PDF 等）比让它直接输出位图更实用。他用 Gemini 4 Neon 在 AI Studio 中多次迭代，生成了一张 1970 年代风格的鸮鹦鹉（kākāpō）保护海报 SVG；过程中 AI Studio 自己进行了 Google 搜索来填入种群数字，他核对后称这些数字均正确。因为 AI Studio 不渲染 SVG，模型看不到视觉错误，他只能截图并指出文字溢出等问题，才完成修正。成品可直接在 Inkscape、Adobe Illustrator 或 Boxy SVG 中打开，文字和元素可逐项编辑；他也承认专用图像模型在照片级真实感上仍有优势，并在文末更新中以 Ideogram 4.0 宣称可通过 JSON 提示实现“bounding-box layout control”作为反例。

rss · Simon Willison · 11月28日 17:45

**「背景」** 以 Stable Diffusion、DALL-E 和 Midjourney 为代表的图像模型直接输出位图；过去约 15 个月出现的 Google Nano Banana、OpenAI ChatGPT Images 等 LLM 驱动变体已能较好地在多轮对话中编辑并保留细节，但输出仍是扁平的像素，文字形状由模型直接生成，缺少真实字体系统的一致性保证，也无法单独选中某一图层来操控。代码定义的图像则把这些要素变成可编辑的源文件。作者还以“苦涩教训”自省：他原以为 Anthropic 缺少图像模型是明显产品缺口，但 Claude 如今靠代码生成演示文稿和网页设计，并以 Claude Design 设计系统平台补上了这一环。

**「实际影响」** 对需要图表、UI 组件、海报或游戏素材的团队而言，产出物是可纳入版本控制、可 diff 的文本，能交给现有矢量工具或代码流程接手，后续改动不必重新抽卡式生成；但工作流里必须自带渲染与检查环节（作者在 AI Studio 中就因不预览 SVG 而多走了几轮），并且需要精确排版或照片级素材时，仍应使用真实字体系统或专用图像模型。

**标签**: `#LLMs`, `#AI-generated images`, `#SVG`, `#Gemini`, `#code generation`

---

<a id="item-tech-news-6"></a>
### [OpenAI 反诉苹果，指控其非法施压供应商](https://techcrunch.com/2026/11/28/openais-new-countersuit-accuses-apple-of-unlawfully-pressuring-vendors/) ⭐️ 5.0/10

OpenAI 已对苹果提起反诉，指控苹果“非法施压供应商”。此举发生在苹果于今年夏天起诉 OpenAI 之后。现有报道仅确认了反诉和这一指控，未披露具体法律主张、所涉供应商、诉讼请求或审理法院等信息。

rss · TechCrunch AI · 11月28日 17:46

**「背景」** 今年夏天苹果起诉 OpenAI 后，OpenAI 提起反诉；据 TechCrunch 和 Bloomberg 报道，反诉称苹果不当施压供应商，使其回避 OpenAI 的设备，并指控苹果窃取 OpenAI 的商业秘密。苹果对《金融时报》称该反诉是“转移视线”的举动，并称法院已命令 OpenAI 停止使用苹果的机密信息。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcrunch.com/2026/11/28/openais-new-countersuit-accuses-apple-of-unlawfully-pressuring-vendors/">OpenAI ’s new countersuit accuses Apple of ‘ unlawfully pressuring ...</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-11-27/openai-says-apple-pressured-suppliers-to-shun-its-devices">OpenAI Says Apple Pressured Suppliers to Shun Its... - Bloomberg</a></li>

</ul>
</details>

**标签**: `#openai`, `#apple`, `#litigation`, `#tech-industry`, `#regulation`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [萨博获乌克兰 4.5 亿欧元雷达订单](https://www.investing.com/news/stock-market-news/saab-wins-450m-radar-order-from-ukraine-93CH-5054376) ⭐️ 7.0/10

瑞典防务企业萨博（Saab）宣布获得乌克兰一份价值 4.5 亿欧元的雷达订单。目前公开报道未披露雷达型号、交付时间表，也未说明该订单是否属于追加采购。

rss · Investing.com Stock Market News · 11月28日 18:52

**「背景」** 萨博（Saab）是瑞典防务企业，此次订单延续了它与乌克兰的合作：今年 6 月双方已签订价值 246 亿瑞典克朗（约 24 亿美元）的 16 架“鹰狮 E”（Gripen E）战斗机合同，交付期为 2029 至 2030 年。此次订购的 Giraffe 1X 是一种防空监视雷达，用于探测、跟踪和识别各类空中目标，并按计划在 2027 年交付。

**「影响」** 据 Saab 公告，这批 Giraffe 1X 雷达计划于 2027 年交付，届时将增强乌克兰探测、跟踪和识别空中目标的能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.saab.com/newsroom/press-releases/2026/saab-receives-order-from-ukraine-for-giraffe-1x">Saab receives order from Ukraine for Giraffe 1X</a></li>
<li><a href="https://www.reuters.com/business/aerospace-defense/swedens-saab-lands-492-million-radar-order-ukraine-2026-11-28/">Sweden&#x27;s Saab lands $492 million radar order from Ukraine ...</a></li>
<li><a href="https://tradersunion.com/news/companies/show/4455791-saab-ukraine-radar-europe-defence/">Saab secures $492 million Ukraine radar order as European ...</a></li>
<li><a href="https://www.saab.com/newsroom/press-releases/2026/saab-receives-order-from-ukraine-for-giraffe-1x">Saab receives order from Ukraine for Giraffe 1X</a></li>

</ul>
</details>

**标签**: `#Saab`, `#defense contract`, `#radar systems`, `#Ukraine`, `#aerospace &amp; defense`

---

<a id="item-finance-news-2"></a>
### [大众汽车抗辩印度 12 亿美元税务要求](https://www.investing.com/news/stock-market-news/volkswagen-stock-fights-12b-india-tax-demand-citing-rival-imports-reuters-reports-93CH-5054380) ⭐️ 6.0/10

大众汽车正抗辩印度提出的 12 亿美元税务要求，并据路透报道以竞争对手的进口做法作为依据。该报道未披露税务要求的具体依据、案件所处法律阶段或可能的财务影响。

rss · Investing.com Stock Market News · 11月28日 19:17

**「背景」** 这项追缴通知于 2024 年送达大众，大众随后在孟买法院提起诉讼；印度当局在庭上表示，奔驰、宝马等其他车企均按规定为进口零部件缴纳了关税。

**「影响」** 若印度税务部门关于大众以“整车散件”（CKD）形式进口、应按 30%–35%整车税率而非零部件税率纳税的主张成立，大众在印度的业务计划将直接受挫；这一进口归类争议的结果也会影响其他以散件方式在印度组装车辆的汽车制造商。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/world/india/volkswagen-drags-rivals-mercedes-bmw-into-12-billion-india-tax-fight-2026-11-27/">Volkswagen drags rivals Mercedes, BMW into $1.2 billion India ...</a></li>
<li><a href="https://www.business-standard.com/companies/news/govt-volkswagen-clash-in-court-over-record-1-2-billion-tax-dispute-126102901520_1.html">Govt, Volkswagen clash in court over record $1.2 billion tax ...</a></li>
<li><a href="https://auto.economictimes.indiatimes.com/news/industry/india-court-to-re-hear-volkswagens-challenge-to-1-4-billion-tax-demand/133527587">Indian Court Reopens Volkswagen &#x27;s $ 1 .4 Billion Tax Dispute , ETAuto</a></li>
<li><a href="https://auto.hindustantimes.com/auto/news/volkswagen-sues-india-to-quash-enormous-1-4-billion-tax-demand-legal-filing-shows-41738549600605.html">Volkswagen sues India to quash enormous $ 1 .4 billion tax ... | HT Auto</a></li>

</ul>
</details>

**标签**: `#Volkswagen`, `#India tax dispute`, `#import duties`, `#automotive industry`, `#regulatory risk`

---
