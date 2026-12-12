---
layout: default
title: "Horizon 中文日报 · 2026-12-12"
date: 2026-12-12
lang: zh
generated_by: horizon-pages
---

> 从 78 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [OpenAI 发布 GPT-6.3 Astra：原生音视频与 24 小时持久推理](#item-tech-news-1) ⭐️ 9.0/10
2. [研究员称访问六国边境系统政要护照数据](#item-tech-news-2) ⭐️ 8.0/10
3. [TRACE 法案笔记：KYC 与权重发布限制冲击开放权重模型](#item-tech-news-3) ⭐️ 7.0/10
4. [Cosmopolitan Libc 5.0 支持执行内嵌 ZIP 并修正 errno](#item-tech-news-4) ⭐️ 7.0/10
5. [DeepMind 发布 CANOS-PST 与 CANOS-Switch 电网 AI 模型](#item-tech-news-5) ⭐️ 7.0/10
6. [context-mode：本地卸载编码代理的工具输出](#item-tech-news-6) ⭐️ 7.0/10
7. [Datasette GraphQL 插件 3.2a0 加入 Datasette Agent 查询辅助](#item-tech-news-7) ⭐️ 5.0/10
8. [Codex 0.177.3：GPT-6.3 Astra 成为默认模型](#item-tech-news-8) ⭐️ 5.0/10
9. [Claude Code v2.1.346 发布：macOS 沙箱与 OpenTelemetry 更新](#item-tech-news-9) ⭐️ 5.0/10
10. [Karman 融资 3.2 亿美元，推出数据中心热泵](#item-tech-news-10) ⭐️ 5.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 发布 GPT-6.3 Astra：原生音视频与 24 小时持久推理](https://openai.com/index/introducing-gpt-6-3-astra/) ⭐️ 9.0/10

OpenAI 发布旗舰模型 GPT-6.3 Astra，主打编程、专业工作和设计，并已在 Codex 与 API 上线。ChatGPT Plus、Pro、Business 用户的用量上限提升至 GPT-6.2 Astra 的 3 倍，API 的标准与快速模式服务速度提高 25%；模型还支持直接输入音频、通过视频理解工具读取录像，以及最长 24 小时的“持久推理”实验模式。OpenAI 自报其在 Terminal-Bench 4.1 上超过 Gemini 4 Neon 和 Claude Fable 5.2，且每任务成本为 Fable 的十分之一；Artificial Analysis 仍将 Claude Fable 5.2 Max 评为领先约 1 分，但指出其领先要多花约 23 万输出 token/任务。基准成绩与部分能力描述来自厂商自报及二手转述，尚待独立评测确认。

hackernews · OpenAI News · 12月11日 18:57 · [社区讨论](https://news.ycombinator.com/item?id=50857431)

**「背景」** GPT‑6.3 Astra 是 GPT‑6.2 Astra 的直接后继版本，前者延续了 OpenAI 在 2026 年的旗舰模型迭代节奏。OpenAI 的 API 文档将 persistent 模式标为 beta，提供 24 小时且可续期的截止时间，说明这种长时推理能力目前仍属于测试接口，而非常规稳定功能。

**「影响」** 对开发者而言，视频理解并非简单上传文件：要么先把视频交给 OpenAI，要么实现客户端 \`video\_read\_call\`，按请求返回 base64 帧和 \`audio/wav\` 音频；持久推理则通过 API 的 experimental persistent 设置指定最长 24 小时截止时间，并明确标记为实验性功能。

**「社区讨论」** HN 讨论中，支持者称 Astra 在写作清晰度、音视频相关任务、意图理解和减少偷懒上有明显提升，并认为直接按 token 处理声音是本次最重要的变化；批评者则集中抱怨推理轨迹几乎不可见、难以中途纠偏，认为这影响可控性。也有早期用户提醒，24 小时持久模式费用较高且并非总比普通模式更好，应只用于确实受益的任务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.testingcatalog.com/openai-launches-gpt-6-3-astra-with-persistent-mode/">OpenAI launches GPT - 6 . 3 Astra with Persistent mode</a></li>

</ul>
</details>

**标签**: `#openai`, `#gpt-6.3-astra`, `#model-release`, `#llm-capabilities`, `#benchmarks`

---

<a id="item-tech-news-2"></a>
### [研究员称访问六国边境系统政要护照数据](https://www.theverge.com/tech/1054819/cybersecurity-researcher-passport-immigration-system-flaws) ⭐️ 8.0/10

网络安全研究员 Eaton Zveare 称，他通过入侵尼日利亚、埃塞俄比亚、斐济、斯里兰卡、赞比亚和加纳的移民系统后端，访问了数百万条记录，其中包括 Sam Altman、比尔·盖茨、哈里王子及梅根·马克尔的护照信息。The Verge 援引美联社和 CNBC 报道了这一发现；Zveare 在 Black Hat 会议上展示了研究，并在博客文章《God Mode at the Border》中公开细节。现有报道摘录未说明这些漏洞是否已修复、受影响总人数或相关个人是否已获通知。

rss · The Verge Tech · 12月11日 16:40

**「背景」** 这项研究于 12 月 10 日以《God Mode at the Border》为题发表在 Zveare 的博客上，随后在 Black Hat Europe 2026 的安全简报中公开；会议日程将其归入应用安全（攻击）方向。Zveare 在演讲材料中说明，他此前最为人知的是汽车行业漏洞研究，并曾在 DEF CON 33（2025）展示相关成果，这次则将研究范围扩展到多国护照、签证和移民系统。

**「直接影响」** 这使得六国移民部门面临核查系统后端访问权限和日志、确认哪些记录曾被读取，以及评估是否通知受影响个人的具体工作。对旅客而言，护照号码等身份信息不像密码那样可以轻易更换，未授权访问的影响会更持久。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://i.blackhat.com/BH-EU-26/Presentations+and+Whitepapers/BHEU26-Zveare-God-Mode-at-the-Border-Slides-REV02.pdf">GOD MODE AT THE BORDER - i.blackhat.com</a></li>
<li><a href="https://eaton-works.com/2026/12/10/god-mode-at-the-border/">God Mode at the Border: Compromising Global Passport, Visa ...</a></li>
<li><a href="https://www.blackhat.com/europe/briefings/schedule/index.html">Black Hat Europe 2026 | Briefings Schedule</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#data breach`, `#vulnerability research`, `#border control systems`, `#privacy`

---

<a id="item-tech-news-3"></a>
### [TRACE 法案笔记：KYC 与权重发布限制冲击开放权重模型](https://neilmacintyre.com/posts/trace-act/) ⭐️ 7.0/10

Neil Macintyre 的这篇笔记分析的是美国拟议中的 TRACE Act：该提案拟对开放权重模型引入 KYC 身份核验、权重发布限制，以及记录留存与报告要求，直接波及开源模型的开发者与托管平台。文章将其定位为立法提案而非已生效法律，因此相关义务目前属于潜在的合规负担，还不是确定的合规要求。由于材料中没有条文原文，具体门槛、适用模型规模和生效时间无法确认。

hackernews · neil\_macintyre · 12月12日 05:16 · [社区讨论](https://news.ycombinator.com/item?id=50862859)

**「背景」** TRACE 法案出现在美国国会已就开放权重模型展开调查之后：2026 年 11 月 20 日，众议院中国问题特别委员会与国土安全委员会联合发布报告，聚焦美国企业使用中国开放权重模型的情况。开放权重模型指训练后的参数可被下载并在本地运行，区别于仅通过 API 提供的闭源模型，因此监管争议集中在权重发布和下载环节。

**「对托管平台与开发者的直接影响」** 按目前披露的提案内容，Hugging Face、GitHub 这类开放模型托管平台将被要求核验上传或下载受覆盖模型的用户身份并予以登记，开发者获取开放权重的路径会从直接下载变成经过平台身份与记录审查的流程。对预算有限的开发者而言，影响尤为直接：当自托管能以接近零的边际成本运行性能相近的模型时，按 token 计费、每月数百美元的 API 订阅就有了替代方案，而这类替代一旦受限，可选项会明显收窄。需要强调的是，这些义务来自一项尚在提案阶段的法案，条款仍可能修改，目前并不构成已生效的合规要求。

**「社区讨论」** 评论者 pr337h4m 认为，该法案的真正受益者可能是 Hugging Face 这类模型托管方，因为它们会获得合规护城河；但他同时指出，Hugging Face 创始人公开反对这一监管方向。dragonwriter 反驳“法案明确不阻止下载”的解读，认为记录留存与报告要求实际上会让托管方有理由限制下载；msdz 则担心排除低预算用户会使部分参与者被挤出市场，irusensei 认为该法案难以执行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ailerondaily.com/storylines/congress-open-weight-ai-bills/">Congress Open - Weight AI Bills : Timeline - Aileron Daily</a></li>
<li><a href="https://www.winzheng.com/en/article/trace-act-open-weight-ai-kyc-frontier-labs-lobbying">U.S. Bipartisan TRACE Act : Downloading Open - Source AI ... | Winzheng</a></li>
<li><a href="https://www.semafor.com/article/12/09/2026/bipartisan-duo-wants-to-trace-ai-model-use">Bipartisan duo wants to trace AI model use | Semafor</a></li>

</ul>
</details>

**标签**: `#TRACE Act`, `#open-weight AI`, `#AI regulation`, `#open source`, `#policy`

---

<a id="item-tech-news-4"></a>
### [Cosmopolitan Libc 5.0 支持执行内嵌 ZIP 并修正 errno](https://github.com/jart/cosmopolitan/releases/tag/5.0.0) ⭐️ 7.0/10

Cosmopolitan Libc 发布 5.0.0 版本，新增执行二进制内置 ZIP 文件系统中程序的能力，使依赖辅助工具的程序可以作为单个二进制交付，而不必假设宿主机已安装这些工具。该功能作者在评论中说明，Linux 上通过 memfd 运行内嵌程序，无需先解压到磁盘。此版本还修正了该项目长期用符号而非常量表示 errno 值的历史问题；评论提到，为此对 C/C++ 所做的一些特殊处理将不再必要，并计划在下一版本移除。

hackernews · rowbin · 12月11日 23:10 · [社区讨论](https://news.ycombinator.com/item?id=50860580)

**「背景」** Cosmopolitan Libc 的核心思路是改造 GCC 和 Clang，使其输出无需解释器或虚拟机、可在 Linux、macOS、Windows、FreeBSD、OpenBSD、NetBSD 和 BIOS 上原生运行的“一次构建、到处运行”二进制。该项目的发布记录中已有 v4.0.2 的说明，v5.0.0 是在这一跨平台 libc 基础上继续推进的大版本更新。

**「影响」** 对分发单文件静态工具的开发者而言，这允许把程序及依赖的辅助命令一起交付，降低对目标系统预装工具的依赖；在 Linux 上还避免了解压到磁盘的步骤。就 errno 修正而言，一位评论者称这是 Rust 支持的一大障碍，但这只是对支持条件的评价，并非宣布 Rust 已获完整支持。

**「社区讨论」** G4Vi 说明内嵌 ZIP 执行功能由他实现，Linux 下借助 memfd 无需落盘。zX41ZdbW 则分享了不同选择：ClickHouse 的完全静态构建仍使用打过补丁的 Musl，因为需要替换 memcpy 等字符串函数、分配器并修复 DNS 解析器等问题；Georgelemental 认为 errno 修正清除了 Rust 支持的一大障碍。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/jart/cosmopolitan">GitHub - jart/cosmopolitan: build-once run-anywhere c library</a></li>
<li><a href="https://github.com/jart/cosmopolitan/releases">Releases · jart/cosmopolitan · GitHub</a></li>

</ul>
</details>

**标签**: `#Cosmopolitan Libc`, `#systems programming`, `#static binaries`, `#open source release`, `#C/C++ tooling`

---

<a id="item-tech-news-5"></a>
### [DeepMind 发布 CANOS-PST 与 CANOS-Switch 电网 AI 模型](https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/) ⭐️ 7.0/10

Google DeepMind 发布 CANOS-PST 和 CANOS-Switch 两款基于物理原理的 AI 模型，面向电网运营方，目标是在毫秒级时间内缓解输电阻塞。DeepMind 称，这两款模型利用电网已有硬件，让电力绕开瓶颈改道，速度比传统工具更快。但公告未披露模型架构、性能基准、试点或部署细节，因此目前只能视为一项能力宣称，而非已证实可用的运行结果。

rss · Google DeepMind · 12月11日 14:59

**「背景：电网拥塞与既有调节设备」** 电网拥塞通常出现在部分输电线路接近容量上限、而相邻线路仍有余量的时刻，调度员需要重新分配潮流以避免过载。据 The Next Web 报道，CANOS-PST 与 CANOS-Switch 是 Google DeepMind 的研究模型，其思路是调度电网中已有的变压器和开关设备来绕开瓶颈，而非依赖新增硬件。

**「尚需真实电网验证」** 配套论文显示，CANOS-PST 在多种规模的真实感合成电网上均能在毫秒级给出接近最优的解，且方法使用的是电网既有的硬件（如移相变压器与开关），这意味着运营商理论上无需新增设备即可试点。不过现有证据仍限于合成电网实验，尚无实际电网部署或现场验证结果，运营商在依赖其调度决策前仍需在自有网络模型上完成校验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thenextweb.com/news/google-deepmind-canos-ai-power-grid-congestion">Google DeepMind ’s AI finds ways round grid bottlenecks in milliseconds</a></li>
<li><a href="https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/">Easing Power Grid Congestion with CANOS-PST &amp; CANOS-Switch</a></li>
<li><a href="https://arxiv.org/abs/2612.08029">[2612.08029] Fast, Data-driven Congestion Management using ...</a></li>

</ul>
</details>

**标签**: `#AI for energy`, `#power grids`, `#Google DeepMind`, `#optimization`, `#infrastructure`

---

<a id="item-tech-news-6"></a>
### [context-mode：本地卸载编码代理的工具输出](https://github.com/mksglu/context-mode) ⭐️ 7.0/10

GitHub 项目 mksglu/context-mode 提供一个免费、本地运行的插件，用于把编码代理的工具输出移出上下文窗口，并通过沙箱与 SQLite FTS5 搜索来保留检索能力。项目说明称其兼容 Claude Code、Codex、Pi、OMP、OpenCode、Gemini CLI、Copilot CLI 及另外 4 种代理，且不收集遥测数据。项目还宣称可将上下文中的字节数减少 99%，但仓库简介未给出基准测试或测量方法，因此该数字尚不能视为经过独立验证的结果。页面显示该项目有 37,346 个星标和 2,513 次 fork。

telegram · AI\_News\_CN · 12月12日 11:30

**「背景」** 编码智能体（如 Claude Code、Codex）通常把命令输出、文件内容和日志原样堆进上下文窗口，长会话中这些工具输出会迅速耗尽有限的 token 预算，引发截断或成本上升。SQLite 内置的 FTS5 全文检索则常被用作本地索引方案：context-mode 把工具输出留在本地沙箱与数据库中，只在需要时按关键词检索回片段，而不是让全部内容常驻上下文。

**「影响」** 对使用上述代理的开发者而言，这个插件试图让工具输出不再直接占用对话上下文，并在需要时通过本地全文检索取回；但兼容范围仅来自项目自述，99% 的降幅也缺少可复现基准，部署前应自行测量实际上下文节省和检索准确性。

**标签**: `#AI coding agents`, `#context management`, `#developer tools`, `#SQLite FTS5`, `#local-first`

---

<a id="item-tech-news-7"></a>
### [Datasette GraphQL 插件 3.2a0 加入 Datasette Agent 查询辅助](https://simonwillison.net/2026/Dec/11/adding-graphql-support-to-datasette/) ⭐️ 5.0/10

datasette-graphql 插件为 Datasette 增加 GraphQL 端点，使你能对 SQLite 中的数据执行 GraphQL 查询。该插件的最新版本 3.2a0 新增对 Datasette Agent 的支持，可在 AI 辅助下构造 GraphQL 查询。作者 Simon Willison 用视频演示了插件与 Datasette Agent 的配合，其中 GPT-6.3 Astra 针对他错误地进行反规范化处理的 pelican 数据给出了一个变通方案。该版本属于 alpha 预发布，博文没有提供性能或稳定性数据。

rss · Simon Willison · 12月11日 23:52

**「背景」** datasette-graphql 是一个为 Datasette 提供自动 GraphQL API 的插件，使 SQLite 数据库可以通过 GraphQL 查询表和关联对象。其 3.2a0 是带 Datasette Agent 可选集成的预发布版本；两者同时安装时，Agent 会获得检查生成的 GraphQL schema、运行候选查询并交给 GraphiQL 的工具。

**「影响」** 想使用这项 AI 查询辅助的 Datasette 用户需要安装 datasette-graphql 3.2a0 这一 alpha 预发布版；版本号中的 a0 表示它尚未进入稳定版，博文也未说明何时会稳定化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://simonwillison.net/2026/Dec/11/datasette-graphql/">Release: datasette-graphql 3.2a0 - simonwillison.net</a></li>
<li><a href="https://automater.ai/news/datasette-agent-graphql-sqlite-queries/">Datasette Agent can now draft and test GraphQL queries ...</a></li>
<li><a href="https://datasette.io/plugins/datasette-graphql">datasette-graphql - a plugin for Datasette</a></li>

</ul>
</details>

**标签**: `#Datasette`, `#GraphQL`, `#SQLite`, `#AI coding assistants`, `#open source`

---

<a id="item-tech-news-8"></a>
### [Codex 0.177.3：GPT-6.3 Astra 成为默认模型](https://github.com/openai/codex/releases/tag/rust-v0.177.3) ⭐️ 5.0/10

OpenAI Codex 发布 0.177.3 版本（对比区间为 rust-v0.177.1...rust-v0.177.3），在该版本自带的模型目录中把 GPT-6.3 Astra 设为默认模型，同时该模型已在 Amazon Bedrock 和 Google Vertex AI 上提供（PR \#67276）。同一 PR 还修复了选项显示问题：在 Bedrock 和 Vertex AI 上隐藏不受支持的 Persistent 推理选项，并在 Vertex AI 上隐藏 Fast 模式。发布说明未给出性能数据、上下文长度或定价等细节，因此上述变化应视为厂商公布的发布内容，而非独立验证的结果。

rss · OpenAI Codex Releases · 12月11日 23:28

**「背景」** AWS 的 Bedrock 模型卡将 GPT-6.3 Astra 定位为 GPT-6.2 Astra 的下一代模型。AWS 在 2026 年 9 月的一篇博客中已宣布 GPT-6 Astra 在 Bedrock 正式可用，说明该系列模型此前已进入这一云平台。

**「对 Bedrock/Vertex 用户的影响」** 对已把 Codex 部署在 AWS 环境中的团队来说，新默认模型 GPT-6.3 Astra 可直接经由 Bedrock 调用，沿用 AWS 凭证完成认证与计费，无需切换到 OpenAI 直连（tool-3-2 曾报道 Codex 通过 Bedrock 以 AWS 凭证运行推理）。但需留意平台能力差异：Bedrock 与 Vertex AI 上会隐藏不受支持的 Persistent reasoning 选项，Vertex AI 上还会隐藏 Fast mode，因此这两类用户可用的推理与速度配置少于直连 OpenAI 的用户。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-openai-gpt-6-3-astra.html">GPT-6.3 Astra - Amazon Bedrock</a></li>
<li><a href="https://aws.amazon.com/blogs/machine-learning/take-on-your-most-ambitious-work-with-gpt-6-astra-on-amazon-bedrock/">Take on your most ambitious work with GPT-6 Astra on Amazon ...</a></li>
<li><a href="https://aws.amazon.com/blogs/machine-learning/openai-models-and-codex-on-amazon-bedrock-are-now-generally-available/">OpenAI models and Codex on Amazon Bedrock are now generally ...</a></li>
<li><a href="https://aws.amazon.com/about-aws/whats-new/2026/04/bedrock-openai-models-codex-managed-agents/">Amazon Bedrock now offers OpenAI models, Codex, and Managed ...</a></li>

</ul>
</details>

**标签**: `#Codex`, `#release notes`, `#GPT-6.3 Astra`, `#Amazon Bedrock`, `#Google Vertex AI`

---

<a id="item-tech-news-9"></a>
### [Claude Code v2.1.346 发布：macOS 沙箱与 OpenTelemetry 更新](https://github.com/anthropics/claude-code/releases/tag/v2.1.346) ⭐️ 5.0/10

Claude Code 发布 v2.1.346，新增 macOS 的 sandbox.allowNewRepositories 选项，开启后受沙箱限制的命令可以在项目内克隆或创建 Git 仓库；claude plugin uninstall 和 /plugin 现在会在插件保存的选项或密钥可能未删除时给出警告及后续处理提示。可观测性方面，新增默认关闭的 OTEL\_LOG\_SYSTEM\_PROMPTS，可将自定义及追加的系统提示写入终端和 SDK 会话的 OpenTelemetry span，并为 span 增加 error.type、请求设置和工具名；失败的回合现在带 error 状态。该版本还修复了在 /compact、\! 命令或 /rewind 后按 Esc 时 Claude 经常忽略下一条消息的问题，以及若干会话、沙箱和平台兼容性问题。

rss · Claude Code Releases · 12月11日 19:54

**「背景」** OpenTelemetry 是一套厂商中立的可观测性标准，用 span 记录请求或操作的属性与耗时；Claude Code 通过它导出会话追踪数据，因此新增字段会直接影响依赖这些 span 的仪表盘和告警。macOS 沙箱则限制沙箱内命令的文件系统等访问，默认不允许创建新的 git 仓库，本次新增的是一个需要显式开启的放行选项。

**「监控影响」** 使用 OpenTelemetry 仪表盘或告警统计失败回合的用户需要检查基于状态的计数和告警，因为失败回合现在会被标记为 error 状态，可能改变现有图表和阈值。

**标签**: `#claude-code`, `#release-notes`, `#observability`, `#sandboxing`, `#developer-tools`

---

<a id="item-tech-news-10"></a>
### [Karman 融资 3.2 亿美元，推出数据中心热泵](https://techcrunch.com/2026/12/11/spacex-inspired-heat-pump-startup-raises-320m-to-cool-data-centers/) ⭐️ 5.0/10

Karman 已筹集 3.2 亿美元，用于推广其面向数据中心的 HPU 热泵机组。该公司称，单台 HPU 可搬运 10 兆瓦热量，并能替代 5 台传统冷水机组，同时少用 10% 的电力。上述性能和替换比例均为 Karman 的厂商说法，目前没有独立测试或技术验证数据可供核对。

rss · TechCrunch AI · 12月11日 16:10

**「背景」** Karman 原本是一家热泵初创公司，今年早些时候转向数据中心冷却，并推出了名为 HPU 的热处理单元；本轮融资发生在该产品线发布之后。传统数据中心通过液体回路把服务器热量带到室外的冷水机组，Karman 称散热占大型数据中心用电量的 20%–30%，且机械制冷区面积已达到机房的两倍——这些均为公司自己的说法。

**「对数据中心运营方的影响」** 对数据中心运营方而言，如果 Karman 的说法成立，单台 10 MW 的 HPU 可替代五台常规冷水机组，并通过液态 CO₂ 回路实现无水冷却。在缺少独立测试数据的情况下，采购评估应把实际制冷量、10% 节电幅度以及与现有冷却系统的兼容性列为现场验证和验收条件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.yahoo.com/technology/articles/spacex-inspired-heat-pump-startup-161027879.html">SpaceX-inspired heat pump startup raises $ 320 M to cool data centers</a></li>
<li><a href="https://siliconangle.com/2026/12/11/data-center-cooling-startup-karman-industries-closes-320m-round-backed-by-google-microsoft/">Data center cooling startup Karman Industries closes $ 320 M round...</a></li>
<li><a href="https://aglena.com/karman-industries-hpu-data-center-cooling-320-million/">Karman Industries Raises $ 320 M for Water-Free AI Cooling</a></li>
<li><a href="https://aglena.com/karman-industries-hpu-data-center-cooling-320-million/">Karman Industries Raises $320M for Water-Free AI Cooling</a></li>
<li><a href="https://ainewstodays.com/karman-industries-raises-320m-ai-data-center-cooling">Karman Industries raises $320M for AI cooling</a></li>

</ul>
</details>

**标签**: `#data centers`, `#cooling`, `#startup funding`, `#energy efficiency`, `#hardware`

---
