---
layout: default
title: "Horizon 中文日报 · 2026-12-09"
date: 2026-12-09
lang: zh
generated_by: horizon-pages
---

> 从 99 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [Nano Banana 3 发布：支持图层与对象级编辑](#item-tech-news-1) ⭐️ 8.0/10
2. [欧盟将 AWS 与 Azure 指定为 DMA“守门人”，限六个月合规](#item-tech-news-2) ⭐️ 8.0/10
3. [Google 的 Anneal 拟用 Lean 4 验证 Rust 程序](#item-tech-news-3) ⭐️ 7.0/10
4. [OpenRouter 发布《State of AI 2026》报告](#item-tech-news-4) ⭐️ 7.0/10
5. [Earshot：把 Cohere 语音模型压到 290 MB 跑在浏览器里](#item-tech-news-5) ⭐️ 7.0/10
6. [Allen AI 发布 SPECTER3 科研与专利检索嵌入模型](#item-tech-news-6) ⭐️ 7.0/10
7. [Anthropic 禁止 Claude 用于破解加密研究](#item-tech-news-7) ⭐️ 7.0/10
8. [美司法部起诉三人，指其向 Megaspeed 转运英伟达 GPU](#item-tech-news-8) ⭐️ 7.0/10
9. [SemiAnalysis 据报下调 2028 年算力预测 12.5GW](#item-tech-news-9) ⭐️ 7.0/10
10. [OpenAI 称 Codex 协助发现微软.NET 漏洞](#item-tech-news-10) ⭐️ 7.0/10
11. [Datasette 1.0a48：新增自动补全筛选与可信查询 Web 创建](#item-tech-news-11) ⭐️ 6.0/10

**财经新闻**
1. [三星电子据报以 145 亿美元收购 Modexus，押注数据中心冷却](#item-finance-news-1) ⭐️ 8.0/10
2. [美方起诉书指中国籍高管为 Megaspeed 转运英伟达 AI 芯片至中国](#item-finance-news-2) ⭐️ 7.0/10
3. [纽约时报称英伟达客户 Megaspeed 与中国间谍机构多次接触](#item-finance-news-3) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Nano Banana 3 发布：支持图层与对象级编辑](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) ⭐️ 8.0/10

谷歌发布 Gemini 图像模型 Nano Banana 3，主打逐步编辑：可单独选中并替换、改色或删除画面对象，将场景拆成 3 至 6 层，生成透明背景，并支持导出可编辑的分层 SVG。谷歌称其在区分对象和多轮编辑一致性上优于前代；Gemini 应用同步更新，提供自定义“@ 风格名”以复用视觉规范。该模型支持 1K 至 8K 分辨率，输入定价为每百万 Token 1.5 美元、图像输出每百万 Token 30 美元，普通用户单次批量最多生成 4 张、Pro 和 Ultra 用户最多 10 张。输出附带不可见的 SynthID 水印和 C2PA 凭证；有实测称其单张成片质感仍逊于 ChatGPT Images 2.6，但精细改图与可控性更强。

hackernews · ollin · 12月8日 17:03 · [社区讨论](https://news.ycombinator.com/item?id=50810966)

**「背景」** Nano Banana 是 Google 在 Gemini 旗下提供的图像生成与编辑模型系列。Google 表示，Nano Banana 3 直接回应了过去一年用户对更细粒度控制、透明背景、角色一致性和高质量多轮编辑的反馈，因此这一代重点补强可编辑性，而不只是提升单张出图效果。

**「影响」** 对需要反复改稿的设计师和开发者来说，通过 API 或 Google Flow 导出的分层 SVG 可直接修改文字和元素，透明 PNG 也便于制作合成素材；但报道提醒，换机位等视角调整时文字和细节仍可能出错，需要人工核查。

**「社区讨论」** HN 评论中，一位用户称用 Nano Banana 3 生成拉链式并道示意图终于“说得通”，而此前模型常画出车辆相撞；另一位用户搭建了与 Nano Banana 2.1 的并排对比应用，称新模型仍出现与前代类似的怪癖。也有评论认为它仍未通过“帆船绳结”测试，同时有人更偏好用 Python、SVG 或 JavaScript 生成可复现素材。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/">Introducing Nano Banana 3 - The Keyword</a></li>

</ul>
</details>

**标签**: `#AI image generation`, `#Google Gemini`, `#model release`, `#Nano Banana`

---

<a id="item-tech-news-2"></a>
### [欧盟将 AWS 与 Azure 指定为 DMA“守门人”，限六个月合规](https://www.cnbc.com/2026/12/08/amazon-microsoft-eu-tech-gatekeeper-rules.html) ⭐️ 8.0/10

欧盟委员会 12 月 8 日将亚马逊 AWS 和微软 Azure 指定为《数字市场法》（DMA）下的“守门人”，要求两家在六个月内完成合规；此前 6 月的初步认定认为这两家应受该法约束。亚马逊称这一认定在事实和法律上都是错误的，将向欧盟法院上诉；微软则表示监管机构忽视了谷歌云和 Gemini 日益增强的实力。欧盟给出的理由是，这两家是欧洲最大的云服务商，企业对其依赖度高、难以转向其他供应商。该消息来自 Telegram 转发，所附 CNBC 链接的日期为 2026 年 12 月，具体细节尚待核实。

telegram · zaihuapd · 12月9日 02:53

**「背景」** 《数字市场法》是欧盟针对大型数字平台的事前监管规则，被认定的“守门人”必须履行该法列明的义务。欧盟委员会 12 月 8 日公告称，这是 DMA 首次将云计算服务纳入守门人指定范围，指定对象为 AWS 和 Azure。此前 6 月的初步认定已认为这两家云服务应受该法约束，本次决定将程序推进到正式指定阶段。

**「对企业云客户的影响」** 对使用 AWS 和 Azure 的欧洲企业客户来说，最直接的变化来自《数字市场法》第 5、6、7 条义务：一旦被正式指定，AWS 和 Azure 就不得要求企业用户为了使用某项云服务而必须同时接受其他产品或服务；与互操作和迁移相关的义务也会同步收紧（tool-3-1、tool-3-3）。不过，亚马逊已表示将向欧盟法院提起上诉，因此六个月的合规期限和具体义务范围在执行过程中仍可能被推迟或调整。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://digital-markets-act.ec.europa.eu/commission-designates-amazons-and-microsofts-cloud-services-under-digital-markets-act-2026-12-08_en">Commission designates Amazon &#x27;s and Microsoft &#x27;s cloud services ...</a></li>
<li><a href="https://qsentinel.com/knowledge-base/legal-exposure/dma-cloud-gatekeeper-designation-aws-azure-and-what-it-means/">DMA Cloud Gatekeeper Designation: AWS, Azure and What It ...</a></li>
<li><a href="https://yusmpgroup.com/news/aws-azure-dma-cloud-gatekeepers">EU to Name AWS and Azure DMA Gatekeepers | YuSMP</a></li>

</ul>
</details>

**标签**: `#EU DMA`, `#cloud computing`, `#AWS`, `#Microsoft Azure`, `#tech regulation`

---

<a id="item-tech-news-3"></a>
### [Google 的 Anneal 拟用 Lean 4 验证 Rust 程序](https://github.com/google/anneal) ⭐️ 7.0/10

Google 的 GitHub 项目 Anneal 提出用 Lean 4 对 Rust 程序进行形式化验证，面向需要程序正确性证明的 Rust 开发者和验证研究者。现有材料只表明存在这一项目，尚未披露其成熟度、支持的 Rust 子集、是否覆盖 unsafe Rust，以及实际使用流程；因此目前应将其视为有待进一步核实的项目，而非已经过独立验证的完整方案。

hackernews · droidjj · 12月9日 03:30 · [社区讨论](https://news.ycombinator.com/item?id=50818064)

**「背景」** Lean 4 是一个基于依赖类型的交互式定理证明器；要用它验证程序，必须先把语言的语法、类型规则和运行时行为编码成机器可检验的语义模型。Anneal 是 Google 放在 GitHub 上的开源 alpha 项目，按其仓库定位，它提供的是把 Rust 程序接入 Lean 4 进行形式化验证的路径。

**「选型影响」** 对需要验证 Rust 代码的团队来说，直接影响体现在选型上：Aeneas 已通过 Charon 将 Rust 编译为 LLBC 中间表示，再翻译为纯 lambda 演算，并提供 Lean、F\*、Coq 和 HOL4 后端。提供的材料没有说明 Anneal 支持哪些 Rust 子集、如何处理 unsafe 代码，以及是否兼容 Charon/LLBC 流程，因此在用于现有项目之前，开发者需要先确认这些范围，而不能假定它能与既有的 Aeneas 管线混用。

**「社区讨论」** 评论者围绕 Anneal 的适用范围提出疑问：有人追问它主要保障 unsafe Rust 的内存安全，还是一般意义上的程序正确性，并认为这两类目标不应被混为一谈；也有人提到 Aeneas 等同类 Lean/Rust 验证框架，希望看到对比。另有评论者设想将其与 Lean 4 的 SQL 验证结合，构造端到端经过验证的有状态 Rust 应用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/google/anneal">GitHub - google/anneal: Formal verification for Rust programs ...</a></li>
<li><a href="https://news.sulat.com/2026/12/09/google-anneal/">Google’s Anneal verifies Rust code in Lean 4 - Sulat AI ...</a></li>
<li><a href="https://github.com/AeneasVerif/aeneas">GitHub - AeneasVerif/aeneas: A verification toolchain for ...</a></li>
<li><a href="https://lean-lang.org/use-cases/aeneas/">Aeneas: Bridging Rust to Lean for Formal Verification</a></li>

</ul>
</details>

**标签**: `#formal verification`, `#Rust`, `#Lean 4`, `#program correctness`, `#developer tools`

---

<a id="item-tech-news-4"></a>
### [OpenRouter 发布《State of AI 2026》报告](https://openrouter.ai/state-of-ai/2026) ⭐️ 7.0/10

OpenRouter 发布了《State of AI 2026》报告，分析其平台上的 AI token 使用量、支出和模型切换趋势。现有材料未提供报告全文或独立核验数据，因此相关结论应理解为 OpenRouter 单一平台的观察，而非对整体 AI 市场的全面测量。

hackernews · vinhnx · 12月8日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=50810899)

**「背景」** OpenRouter 通过统一 API 提供对多家厂商模型的调用，开发者可在其间切换模型，因此这份年度报告衡量的是经由该平台自身的流量，而非整个 AI 市场。报告给出的一条时间基线是：2025 年 12 月第一周平台处理 5.4 万亿 token，当时智能体（agentic）API key 只占 token 总量的 19%，到 2026 年 2 月 6 日才首次超过人类 API key；这一轨迹是理解 11 月智能体 key 贡献 79% token 的参照。

**「实际影响」** 对于依据这份报告进行推理容量与预算规划的团队，直接影响是不能再用 token 总量线性外推支出：OpenRouter 报告称 11 月单周处理 250 万亿 token、智能体占 79%，而评论引用报告数据指出，57% 的企业 11 月用量高于 6 月，但近三分之一支出反而下降，说明更有用的跟踪指标是单位 token 价格与模型切换频率。同时应把 OpenRouter 视为单一平台样本而非全市场基准——评论按其引用的全球每日 490 万亿 token 估算，该平台仅占很小份额，可用 tokensperday 这类独立指数做交叉验证后再外推市场份额。

**「社区讨论」** 有评论者提醒，OpenRouter 只是整体 AI 市场的一小部分：按讨论中引用的数字，其峰值约 250 万亿 token/周，而全球流量约为 490 万亿 token/日，且大部分流量仍经 Anthropic 和 OpenAI，因此不宜直接外推。另有用户称，token 用量上升而支出持平或下降的现象在其他追踪闭源模型的来源中也存在，并感到模型切换正变得越来越快。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://stripe.com/blog/analyzing-quadrillions-of-tokens-processed-on-openrouter-2026">What 3.13 quadrillion tokens processed on OpenRouter show ...</a></li>
<li><a href="https://www.unite.ai/openrouter-reports-25-fold-token-growth-as-agent-use-surges/">OpenRouter Reports 25-Fold Token Growth as Agent Use ...</a></li>
<li>Tokens Per Day · the AI inference demand index</li>
<li>OpenRouter Report: Agents Drive 79% of AI Tokens in 2026</li>

</ul>
</details>

**标签**: `#AI industry`, `#OpenRouter`, `#token usage`, `#AI model economics`, `#enterprise AI`

---

<a id="item-tech-news-5"></a>
### [Earshot：把 Cohere 语音模型压到 290 MB 跑在浏览器里](https://simonwillison.net/2026/Dec/8/earshot/) ⭐️ 7.0/10

开发者 Robert Wittams 将 Cohere Transcribe 2 Nano 语音转文字模型移植到 ONNX 并做 4 位量化，体积从约 933 MB 压缩到约 290 MB，从而可以在浏览器 WebAssembly 环境中运行。该项目名为 Earshot，在 Hugging Face Spaces 上提供了演示页面。Simon Willison 称他在 iPhone 的 Mobile Safari 中打开该演示，模型成功加载并完成了实时转写。目前只有这一则个人测试记录，没有提供延迟、准确率或与其他模型的对比数据。

rss · Simon Willison · 12月8日 22:38

**「背景」** 此前 Simon Willison 测试过 Cohere Transcribe 2 Nano 在 Mac 上做实时转写，但该模型仍有 933MB，按他的判断难以在浏览器的 WebAssembly 环境中舒适运行。Robert Wittams 借助 Opus 5.5 将同一模型移植到 ONNX 并做 4 位量化，把体积降到约 290MB，这为后续浏览器端实时转写演示提供了前提。

**「影响」** 对希望在浏览器端做语音转写的开发者而言，这个约 290 MB 的 4 位 ONNX 权重意味着无需把音频上传到服务器，也不必依赖原生应用即可在页面内推理，移动端 Safari 也是可行目标。不过约 290 MB 的首次下载量仍然不小，且由于尚无公开的准确率与延迟基准，将其用于生产前需要自行验证量化后的转写质量。

**标签**: `#speech-to-text`, `#on-device-ai`, `#onnx`, `#webassembly`, `#browser-ml`

---

<a id="item-tech-news-6"></a>
### [Allen AI 发布 SPECTER3 科研与专利检索嵌入模型](https://huggingface.co/blog/allenai/specter3) ⭐️ 7.0/10

Allen AI 通过 Hugging Face 博客宣布推出 SPECTER3，这是一个面向科学文献检索与专利检索的嵌入模型，服务于需要做语义相似度匹配的科研检索和 NLP 工程团队。现有材料只包含发布公告的标题与简介，未给出模型参数规模、向量维度、训练数据、基准测试成绩、许可证或权重获取方式等关键信息。名称中的“3”暗示存在更早的 SPECTER 版本，但本次公告没有说明相对前代的具体改进幅度，也无法确认该模型是已发布的可下载权重，还是仅公布了计划。

rss · Hugging Face Blog · 12月8日 20:06

**「背景」** SPECTER 系列此前已有 SPECTER2，其模型既包含可生成通用嵌入的基础版本，也包含面向检索任务的专用适配器，用于在给定论文查询时从语料库中检索相关论文（tool-2-3）。此次 Allen AI 发布的 SPECTER 3 将覆盖范围扩展到科学论文与专利，并同时推出 SPECTER-Bench，即一套用于训练和评估科学搜索与专利检索系统的数据集与任务集合（tool-2-1）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/blog/allenai/specter3">SPECTER 3 : Embeddings for scientific search and patent retrieval</a></li>
<li><a href="https://link.springer.com/article/10.1134/S1064562424602178">SciRus: Tiny and Powerful Multilingual Encoder for Scientific Texts</a></li>

</ul>
</details>

**标签**: `#embeddings`, `#scientific search`, `#patent retrieval`, `#model release`, `#information retrieval`

---

<a id="item-tech-news-7"></a>
### [Anthropic 禁止 Claude 用于破解加密研究](https://techcrunch.com/2026/12/08/anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encryption/) ⭐️ 7.0/10

Anthropic 更新了 Claude 使用政策，即日起禁止用户借助 Claude 开发新的或改进的破解广泛使用的加密的方法，也禁止用它求解这些加密安全性所依赖的数学问题。公司称，新增护栏覆盖针对当前标准算法、其后量子替代方案以及安全通信协议设计的攻击研究。该限制适用于 Claude Opus 5.5、Fable 5.2 和 Mythos 5.2；Anthropic 表示，此举与近期模型在密码学中发现弱点的进展有关。

rss · TechCrunch AI · 12月8日 19:45

**「背景」** 密码分析是指寻找加密算法或其依赖的数学难题中的弱点，而不是正常使用加密来保护通信。Anthropic 在公告中称，此次修改使用政策是因为近期模型能力进展已使其模型发现密码学中的弱点；相关保障措施已在 Claude Opus 5.5、Fable 5.2 和 Mythos 5.2 上线。

**「合规研究可能被误拦」** Anthropic 自己说明，新防护可能拦截“部分并不违规的工作，包括新密码学的设计，以及与其重叠的数学研究（如数论）”。这意味着从事后量子算法、安全协议设计或相关数学研究的合规人员在 Claude Opus 5.5、Fable 5.2 和 Mythos 5.2 上提问时可能遭到拒绝，需为这类敏感但合法的密码学问题预先准备替代工具，或调整提问方式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://claude.com/changelog/cyber-safeguards-cryptanalysis">Updates to our Usage Policy and cyber ... | Claude by Anthropic</a></li>
<li><a href="https://www.cbsnews.com/news/anthropic-claude-encryption-cryptography-ban/">Anthropic bars Claude from being used to crack encryption</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude`, `#AI guardrails`, `#cryptography`, `#security research`

---

<a id="item-tech-news-8"></a>
### [美司法部起诉三人，指其向 Megaspeed 转运英伟达 GPU](https://techcrunch.com/2026/12/08/us-charges-three-men-with-diverting-nvidia-gpus-to-sell-to-megaspeed/) ⭐️ 7.0/10

美国司法部解封的替代起诉书指控三名男子违反出口管制，将英伟达 GPU 转运给总部位于新加坡的 Megaspeed。检方称，这三人面临违反《出口管制改革法》、共谋走私货物和共谋欺骗美国等指控。起诉书指称，Shuwei “Sam” Shao 帮助 Megaspeed 采购搭载英伟达 GPU 的服务器，并协调将这些服务器运往中国。该案扩展了此前针对其他人的联邦案件，其中包括被指违反美国出口法、将芯片输往中国的 Super Micro 联合创始人 Yih-Shyan “Wally” Liaw。

rss · TechCrunch AI · 12月8日 17:00

**「背景」** 美国对可用于 AI 训练的先进 Nvidia GPU 对华出口实施许可管制，因此经由第三地或中间商转售以规避管制的行为会成为刑事执法对象。此次公开的是“替代起诉书”，即在原有联邦案件中追加被告与指控；源报道指出，原有案件已指控 Super Micro 联合创始人 Yih-Shyan “Wally” Liaw 涉嫌违反出口法向中国输送芯片。

**「合规影响」** 对经新加坡等中转地采购 Nvidia 服务器的企业和渠道商而言，直接后果是更严格的最终用途与最终用户审查：司法部指控 Shao 参与一项涉案金额达数十亿美元的合谋，为 Megaspeed 及中国其他客户采购搭载 Nvidia 技术的服务器。该起诉书是在针对包括 Super Micro 联合创始人 Yih-Shyan “Wally” Liaw 在内的其他人的既有案件基础上扩展而来，显示调查正向上游服务器供应链的相关方延伸。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.justice.gov/opa/pr/three-defendants-charged-superseding-indictment-conspiring-divert-us-technology-china">Office of Public Affairs | Three Defendants Charged in Superseding ...</a></li>
<li><a href="https://finance.yahoo.com/technology/article/justice-department-indicts-chinese-executive-in-nvidia-chip-smuggling-case-174533464.html">Justice Department indicts Chinese executive in Nvidia chip...</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#export controls`, `#GPU smuggling`, `#semiconductors`, `#regulation`

---

<a id="item-tech-news-9"></a>
### [SemiAnalysis 据报下调 2028 年算力预测 12.5GW](https://www.aibase.com/zh/news/32799) ⭐️ 7.0/10

据 AIbase 转述，SemiAnalysis 将 2028 年全球（不含中国）新增 AI 算力部署预测从 50.5GW 下调至 38GW，削减约 12.5GW（约 25%），并将加速器资本开支预测从 7580 亿美元调低至 5900 亿美元。下调主因是 AI 实验室新增收入增速放缓：净新增年化经常性收入从二季度的 350 亿美元降至三季度的 330 亿美元，四季度可能进一步回落至 200 亿至 250 亿美元。按机构划分，OpenAI 相关需求被下调 6GW，包括 2GW 英伟达 GPU、1GW TPU、1GW Trainium 及 2GW 定制 ASIC；Meta 被削减 2GW，Google 直接需求调低约 1GW，另有 3.5GW 削减来自 neocloud 等买家，而 Anthropic 的预测维持不变。该报道属于二手汇总，原始报告未在材料中呈现，相关预测也尚未获独立确认；报告还提示，若 AI 服务收入增长未能重新加速，2029 年和 2030 年的算力需求预测也可能继续下调。

telegram · AI\_News\_CN · 12月9日 07:09

**「预测口径与先前基线」** SemiAnalysis 的预测以“新增 AI 算力部署”的电力容量（GW）和加速器资本开支为口径，后者涉及英伟达 GPU、TPU、Trainium 及定制 ASIC 等 AI 芯片相关投入。该机构此前对 2028 年全球（不含中国）新增部署的基线是 50.5GW，对应加速器资本开支 7580 亿美元，本次下调即以此为参照。

**「影响」** 对 GPU/ASIC 供应商和 neocloud 买家而言，最直接的影响是 2028 年需求情景较此前少了 12.5GW，其中 OpenAI 一家占 6GW；若按这份预测规划产能、订单和租约，应以 38GW 而非 50.5GW 为基准，并为后续预测继续下修留出余地。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.gate.com/news/detail/semianalysis-cuts-2028-ai-compute-forecast-to-38gw-trims-openai-by-6gw-26165722">SemiAnalysis Cuts 2028 AI Compute Forecast to 38GW, Trims ...</a></li>
<li><a href="https://www.aibase.com/news/32799">Compute Power Boom Hits the Brakes? SemiAnalysis Slashes 12 ...</a></li>

</ul>
</details>

**标签**: `#AI infrastructure`, `#data centers`, `#GPU`, `#OpenAI`, `#SemiAnalysis`

---

<a id="item-tech-news-10"></a>
### [OpenAI 称 Codex 协助发现微软.NET 漏洞](https://x.com/OpenAI/status/2130429982266843333) ⭐️ 7.0/10

OpenAI 表示，微软已修复 Windows 上 .NET Framework 的一个严重漏洞；该漏洞由 SLCyberSec 使用 Codex 和 OpenAI 的 Daybreak 模型发现，OpenAI 参与了协调响应。OpenAI 称，双方用 Codex 追踪该漏洞在 Microsoft Exchange 和 SharePoint 中的影响，在实验室验证后把结果报告给微软。上述说法来自 OpenAI 的宣传推文，未披露 CVE 编号或技术细节，也尚无独立确认。

twitter · OpenAI · 12月8日 22:31

**「背景」** .NET Framework 是微软 Windows 上的运行时和类库，许多既有企业应用仍依赖它运行。Exchange 和 SharePoint 作为 Windows 上的服务器产品会调用这些框架组件，因此一个底层缺陷可能同时波及多个产品，排查时需要分别确认其实际影响。

**「影响与处置」** 对仍运行受影响 .NET Framework 的 IIS、Exchange 和 SharePoint 部署，直接后果是必须尽快安装微软 2026 年 12 月 8 日发布的安全更新（CVE-2026-142748，CVSS 9.8）；测试显示 Exchange 可在登录前触发该漏洞，而 SharePoint 需要已认证访问，因此暴露在互联网上的 Exchange 应优先处置。管理员还应核对各产品对应的 KB 更新是否覆盖实际运行环境，避免只修补其中一环。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://windowsforum.com/news/nemesiis-cve-2026-142748-patch-critical-iis-and-net-framework-flaw-in-exchange-and-sharepoint.456022/">NemesIIS CVE-2026-142748: Patch Critical IIS and .NET ...</a></li>
<li><a href="https://cryptobriefing.com/microsoft-patches-critical-net-vulnerability-ai/">Microsoft patches critical .NET flaw found by Searchlight ...</a></li>
<li><a href="https://www.neoteo.com/en/cve-2026-142748-net-vulnerability-what-it-affects-and-which-microsoft-updates-apply">CVE-2026-142748 .NET Vulnerability: Scope and Updates | NeoTeo</a></li>

</ul>
</details>

**标签**: `#AI cybersecurity`, `#OpenAI Codex`, `#vulnerability discovery`, `#.NET Framework`, `#Microsoft`

---

<a id="item-tech-news-11"></a>
### [Datasette 1.0a48：新增自动补全筛选与可信查询 Web 创建](https://simonwillison.net/2026/Dec/9/datasette/) ⭐️ 6.0/10

Datasette 1.0a48 已发布，仍是 1.0 的 alpha 版本。此次更新新增带外键和常见值自动补全的表筛选表单，重做了受限 API 令牌创建界面，并允许拥有 trust-query 权限的用户直接在 Web UI 中创建可信存储查询——此前只能通过静态配置文件完成。用户还可将 CSV/TSV/JSON 文件拖放到数据库页启动导入，或拖放到表上追加数据；管理员可配置允许特定域名发起 CORS 请求。

rss · Simon Willison · 12月9日 05:52

**「背景」** Datasette 是一个把 SQLite 数据库发布为可浏览网页和 API 的开源工具，目前 1.0 版本仍处于 alpha 阶段，功能按增量发布。所谓“可信存储查询”是预先定义、允许用户在没有底层表访问权限时仍可执行的查询；在这次更新前，这类查询只能写在静态配置文件中。

**「影响」** 对拥有 trust-query 权限的管理员而言，可信存储查询的授权入口从静态配置迁移到 Web UI，部署时可少改配置文件；但这也意味着授予该权限的账户可直接在运行实例中新增对任何访问者都可执行的查询，需要更谨慎地控制权限。

**标签**: `#datasette`, `#open-source`, `#sqlite`, `#developer-tools`, `#release`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [三星电子据报以 145 亿美元收购 Modexus，押注数据中心冷却](https://www.investing.com/news/stock-market-news/samsung-electronics-to-buy-modexus-solutions-for-145-billion-in-its-biggest-acquisition-5075049) ⭐️ 8.0/10

据路透社报道，三星电子将以 145 亿美元收购数据中心冷却公司 Modexus，这是该公司迄今为止规模最大的一笔收购，交易金额为报道所述数字。

rss · Investing.com Stock Market News · 12月9日 06:00

**「背景」** Modexus Solutions 是一家美国热管理公司，前身为 Modine Manufacturing，自 1916 年起经营，其数据中心冷却业务涵盖风冷与液冷方案，用于应对 AI 计算功率密度上升。三星此前已通过旗下 FläktGroup 的 DX（数字体验）部门布局数据中心冷却，此次收购意在把该业务与 Modexus 整合为全球组合。

**「影响」** 交易完成后，Modexus 股东将以约 145 亿美元股权价值退出，其股价在相关报道后上涨 33%；Samsung 则从服务器存储芯片供应扩展到数据中心冷却设备，直接面向因 AI 服务器散热限制而放慢建设的数据中心运营商。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.samsung.com/global/samsung-electronics-to-acquire-modexus-solutions-expanding-ai-data-center-cooling-solutions-for-future-growth">Samsung Electronics To Acquire Modexus Solutions, Expanding ...</a></li>
<li><a href="https://www.modexussolutions.com/">Thermal Management Since 1916 | Modexus Solutions</a></li>
<li><a href="https://www.modexussolutions.com/about-us/">Modexus Solutions (Formerly Modine Manufacturing): Our Story ...</a></li>
<li><a href="https://247wallst.com/investing/2026/12/08/modexus-stock-jumps-33-as-samsung-nears-a-15-billion-deal/">Modexus Stock Jumps 33% as Samsung Nears a $15... - 24/7 Wall St.</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-08/samsung-to-buy-modexus-for-14-5-billion-in-data-center-push">Samsung to Buy Modexus for $14.5 Billion in Data Center Push</a></li>

</ul>
</details>

**标签**: `#Samsung Electronics`, `#acquisitions`, `#data center cooling`, `#AI infrastructure`, `#M&amp;A`

---

<a id="item-finance-news-2"></a>
### [美方起诉书指中国籍高管为 Megaspeed 转运英伟达 AI 芯片至中国](https://news.google.com/rss/articles/CBMiqwFBVV95cUxOanN1LWF4TzltU0tsRW1LaG5OcHNrOXN2dVlMcG8ta2JRS3NjalVSTk1Bc0xFS09sTVRPSVAyYUc5X2xxZkxaTGlfZzY5VndRZzlSYWVsOU1XeVVBRnhfUDFkekRtclVmSlJLTzN0YVZKaS1XeDFnWHBKZnUzS3JGTHNSRmxCM0V2Yzh3UDZVSkdfR2VyeE5UR3Vya1NhN1JJNFRRSmk2MExXWDg?oc=5) ⭐️ 7.0/10

据美联社报道，美国一份起诉书指认一名中国籍首席执行官（CEO）代表 Megaspeed 将英伟达人工智能芯片转运至中国。相关指控为起诉书中的指称，尚未经法院认定，报道未披露涉案芯片数量或金额。

google\_news · AP News · 12月8日 21:56

**「背景」** 美国司法部周二宣布起诉三人，指控他们合谋非法将搭载英伟达技术的高性能 AI 服务器转运至中国。其中，为 Megaspeed 工作的中国电子企业高管邵书伟（Shuwei “Sam” Shao）被指参与该计划；上述均为指控，尚未经法院判定。

**「影响范围」** 该案表明，美国对先进 AI 芯片的出口管制在很大程度上有赖于英伟达等销售方自行核查芯片的最终流向（据 tool-2-3），这意味着涉案指控可能使英伟达及其分销商面临更严格的合规审查，并波及依赖相关芯片供应的 AI 产业供应链。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.wbal.com/chinese-ceo-working-with-megaspeed-conspired-to-divert-nvidias-high-powered-ai-chips-to-china-a-us-indictment-alleges">Chinese CEO working on behalf of Megaspeed diverted Nvidia AI ...</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/08/chinese-ceo-accused-of-diverting-ai-chips-to-china">Chinese CEO accused of diverting AI chips to China ... | The Guardian</a></li>
<li><a href="https://www.abc.net.au/news/2026-12-09/us-megaspeed-indictment-chip-smuggling/107477716">US Justice Department indicts Chinese CEO over alleged Nvidia ...</a></li>
<li><a href="https://apnews.com/article/nvidia-megaspeed-justice-department-chips-china-67fe564c3127ff479cc61f6b170ee8e5">Chinese CEO working on behalf of Megaspeed diverted Nvidia AI ...</a></li>
<li><a href="https://moderndiplomacy.eu/2026/11/16/beyond-the-scandal-what-the-nvidia-case-reveals-about-how-chip-controls-really-work/">Beyond the Scandal: What the Nvidia Case Reveals About How ...</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#AI chips`, `#export controls`, `#US indictment`, `#China`

---

<a id="item-finance-news-3"></a>
### [纽约时报称英伟达客户 Megaspeed 与中国间谍机构多次接触](https://news.google.com/rss/articles/CBMijAFBVV95cUxORml6UEo0S1BTUlRpQ19KYkFzN2JiLThVX2tfWkdrajlrSmlxTi11cFMxQzhwV2JiVXU3Vm9WaFVOWEdiMXozS1FsN1BMVGVnc0lyRXFlUXZXa0N1VWRhSmh0SWVxeHBtYTdvb0lNMnpYN2FfMmNrSHNQT29oT2V5bDhxcTYyQ3FRd3pHQg?oc=5) ⭐️ 6.0/10

《纽约时报》报道称，英伟达（Nvidia）客户 Megaspeed 曾与中国间谍机构多次接触。所给材料只有标题，未提供接触的时间、性质、证据或已确认后果。

google\_news · The New York Times · 12月8日 14:48

**「背景」** 美国联邦检察官 12 月 8 日在纽约宣布，起诉一名代表新加坡科技公司 Megaspeed 工作的中国电子行业高管，指其非法将英伟达高性能人工智能芯片转往中国；Megaspeed 正处于这起英伟达芯片风波的焦点。此前《纽约时报》援引美国官员称，Megaspeed 多名高管与中国主要情报机构保持接触。

**「影响」** 相关调查聚焦 Megaspeed 是否借东南亚数据中心帮助中国绕过美国对先进 AI 芯片的限制，这使英伟达及其数据中心客户面临更严格的出口合规审查，并可能波及向中国公司提供算力的业务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/12/08/us/politics/nvidia-megaspeed-huang-china-mss.html">Megaspeed , an Nvidia Customer , Had Multiple Contacts With...</a></li>
<li><a href="https://www.newsmax.com/newsfront/nvidia-megaspeed-china/2026/12/08/id/1278816/">NY Times : Nvidia Customer Execs Had China Spy Contacts</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-08/megaspeed-executives-in-touch-with-chinese-spy-agency-nyt-says">Megaspeed Executives Contacted China Spy Agency , New York ...</a></li>
<li><a href="https://www.nytimes.com/2026/12/08/us/politics/nvidia-megaspeed-huang-china-mss.html">Megaspeed , an Nvidia Customer, Had Multiple Contacts With...</a></li>
<li><a href="https://knowyourmeme.com/memes/events/nvidia-ceo-jensen-huang-chinese-spy-cheating-controversy">Nvidia CEO Jensen Huang Chinese Spy Cheating... | Know Your Meme</a></li>
<li><a href="https://www.newsmax.com/newsfront/nvidia-megaspeed-china/2026/12/08/id/1278816/">NY Times: Nvidia Customer Execs Had China Spy ... | Newsmax.com</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#China`, `#semiconductors`, `#national security`, `#AI supply chain`

---
