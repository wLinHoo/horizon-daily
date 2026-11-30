---
layout: default
title: "Horizon 中文日报 · 2026-11-30"
date: 2026-11-30
lang: zh
generated_by: horizon-pages
---

> 从 47 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [UT 达拉斯团队实现活细胞 DNA 加密存储](#item-tech-news-1) ⭐️ 8.0/10
2. [伊朗被指用 Starlink 袭击美军基地，SpaceX 收紧验证](#item-tech-news-2) ⭐️ 7.0/10
3. [中国电信称用 8192 颗华为升腾 910C 训练开放权重模型](#item-tech-news-3) ⭐️ 7.0/10
4. [谷歌承认误封开发者账号，承诺 AI 违规不连坐主账号](#item-tech-news-4) ⭐️ 7.0/10
5. [蚂蚁集团开源 60 亿参数视觉设计模型 Ming-Image-0.2-Design](#item-tech-news-5) ⭐️ 7.0/10
6. [ChatGPT 四周年周活 12 亿，Claude Code 企业渗透率达 58%](#item-tech-news-6) ⭐️ 6.0/10
7. [Simon Willison 谈编码智能体一年后的软件工程变化](#item-tech-news-7) ⭐️ 5.0/10
8. [印度 AI 编程工具 Rocket 因融资取消将关闭](#item-tech-news-8) ⭐️ 5.0/10
9. [用 AI 转录约会并生成报告，男子遭 Hinge 封号](#item-tech-news-9) ⭐️ 5.0/10

**财经新闻**
1. [据报 SpaceX 与特斯拉接近达成全股票合并](#item-finance-news-1) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [UT 达拉斯团队实现活细胞 DNA 加密存储](https://news.utdallas.edu/science-technology/data-storage-in-living-cells-2026/) ⭐️ 8.0/10

美国得克萨斯大学达拉斯分校团队开发出细胞内压缩混淆 DNA 编码技术（DNA CODEC），可将数字信息编码为 DNA 序列写入活体人体细胞基因组，并把存储与加密结合起来；相关论文发表于《自然·通讯》。实验中，团队把一首歌曲的 272 个字符写入人体肾细胞，细胞连续分裂 10 轮、历时约一个月，每轮分裂后均可准确读取。读取需要单独保存的遮蔽序列作为密钥；无密钥时，团队称信息可能存在超过 10 的 179 次方种还原结果。团队估算，不足一滴雨滴大小的细胞群体可存数百兆字节，多位点写入可达数吉字节，但当前验证规模仍仅 272 个字符。

telegram · zaihuapd · 11月30日 02:05

**「背景」** DNA 存储是把数字信息编码进 DNA 序列的高密度、耐久介质，但要在活细胞中规模化使用并防止未授权读取并不容易。此次的 DNA CODEC 属于基于 CRISPR 的多群体活体 DNA 存储平台：它在工程化人体细胞群体中写入数据，并借助分子混淆机制增加无密钥还原的难度。

**「影响」** 若该方法继续得到验证，其直接用途是为基因工程细胞建立可追溯的遗传档案；但当前仅验证了 272 个字符的写入，且密钥需独立保存，规模化写入和密钥管理仍是实际应用前要解决的问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nature.com/articles/s41467-026-78917-8.pdf">DNA CODEC: compressed obfuscated DNA encoding in cells for ...</a></li>
<li><a href="https://www.nature.com/subjects/dna-computing-and-cryptography/ncomms">DNA computing and cryptography | Nature Communications</a></li>

</ul>
</details>

**标签**: `#DNA存储`, `#生物技术`, `#加密`, `#数据存储`, `#科研`

---

<a id="item-tech-news-2"></a>
### [伊朗被指用 Starlink 袭击美军基地，SpaceX 收紧验证](https://www.theverge.com/science/1045688/iran-starlink-war) ⭐️ 7.0/10

据《华盛顿邮报》报道、The Verge 转述，伊朗在与美国的冲突初期使用 Starlink 卫星互联网协助对中东美军基地的打击，SpaceX 随后实施更严格的身份验证要求以遏制滥用；这些说法尚未得到独立证实。报道将限制措施与 3 月 1 日伊朗无人机袭击科威特一处美军设施、造成 6 名军人死亡的事件联系起来，并称此事令 SpaceX CEO 马斯克不满。报道还提到，马斯克对美军使用更便宜、面向地面行动的 Starshield 版本感到愤怒，但源文未展开相关细节。

rss · The Verge Tech · 11月29日 16:07

**「背景」** Starlink 是 SpaceX 运营的低轨卫星互联网服务，Starshield 则是其面向政府与军方的版本；两者的差异是理解此次“军用与民用终端边界”争议的前提。针对《华盛顿邮报》的报道，路透社称 SpaceX 已公开否认伊朗借助 Starlink 攻击美军，因此相关说法目前仍属于有争议的媒体报道。

**「终端用户面临更严身份核验」** 对使用者的直接影响是接入门槛提高：SpaceX 对 Starlink 实施更严格的身份验证，冲突地区或未完成登记的终端可能因此遭遇服务审核、地理围栏限制甚至停用；参议员沃伦就 Starlink 扩散致国防部的监督信曾指出，SpaceX 具备按地区限制服务以及彻底停用设备的能力。依赖 Starlink 的机构用户因此需要提前核对终端登记与身份信息，以免在紧张局势下被切断连接。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/business/media-telecom/iran-used-starlink-attacks-us-forces-washington-post-reports-2026-11-28/">SpaceX says report Iran used Starlink to attack US forces is ...</a></li>
<li><a href="https://www.usnews.com/news/world/articles/2026-11-28/iran-used-starlink-in-attacks-on-us-forces-washington-post-reports">Iran Used Starlink in Attacks on US Forces, Washington Post ...</a></li>
<li><a href="https://www.warren.senate.gov/wp-content/uploads/media/doc/warren_oversight_letter_to_dod_on_starlink_proliferation.pdf">Warren Oversight Letter to DoD on Starlink Proliferation</a></li>

</ul>
</details>

**标签**: `#Starlink`, `#SpaceX`, `#satellite internet`, `#military technology`, `#geopolitics`

---

<a id="item-tech-news-3"></a>
### [中国电信称用 8192 颗华为升腾 910C 训练开放权重模型](https://www.scmp.com/tech/tech-war/article/3376194/china-telecom-trains-ai-model-huawei-chips-us-tightens-export-curbs) ⭐️ 7.0/10

中国电信称，其最新开放权重模型 Xing4.1-Preview 完全基于华为升腾芯片完成预训练；旗下星辰 AGI 实验室的技术论文披露，训练集群由 8,192 颗华为升腾 910C 处理器组成。该模型采用混合专家（MoE）架构，此次披露正值美国收紧先进芯片对华出口限制、中国推动本土 AI 算力之际。目前来源未提供基准测试结果或完整技术评估，因此这仍是厂商自述的训练能力，而非独立验证的性能结论。

rss · SCMP Technology · 11月29日 12:58

**「背景」** 在美国收紧先进芯片出口的背景下，华为升腾（Ascend）910C 被视为替代英伟达算力的国产选择；其超节点集群具备统一内存寻址和高卡间通信带宽，但向量计算资源相对受限、矩阵（Cube）算力占比更高。据项目公开资料，Xing4.1-Preview 于 2026 年 11 月 23 日以 Apache 2.0 协议开放权重，总参数 285B、激活参数约 17B，支持 100 万 token 上下文，并依托 MindSpore 框架在 8,192 卡升腾 910C 集群上完成端到端训练。

**「对国产算力选型的影响」** 对受美国出口限制、需要评估国产加速器的中国开发者和企业来说，这个 8192 卡集群的预训练案例提供了少有的整机规模参考，可作为 Ascend 路线可行性评估的依据；但 Huawei Central 所称“接近 Nvidia 生态”仍是厂商说法，Tom&\#x27;s Hardware 引述的早期测试显示 910C 推理性能约为 H100 的 60%，且本次训练效率没有独立基准，选型时仍需用自身负载验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehype.news/china-telecom-xing4-1-preview/">Xing4.1-Preview: China Telecom&#x27;s 285B Open Model</a></li>
<li><a href="https://github.com/XingChen-AGI/Xing4.1-Preview">GitHub - XingChen-AGI/Xing4.1-Preview: Xing4.1-Preview is a ...</a></li>
<li><a href="https://codebumble.net/insights/china-telecom-xing4-1-preview-ascend-285b-moe">Xing4.1-Preview 285B MoE: Ascend Training &amp; Benchmarks ...</a></li>
<li><a href="https://www.huaweicentral.com/china-trains-another-ai-model-on-8192-huawei-chips/">China trains another AI model on 8192 Huawei chips amid ...</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/huawei-led-team-claims-it-post-trained-deepseeks-1-6-trillion-parameter-models-on-ascend-910c-chips">Huawei-led team claims it post-trained DeepSeek&#x27;s 1.6 ...</a></li>

</ul>
</details>

**标签**: `#Huawei Ascend`, `#China AI`, `#open-weight models`, `#AI chips`, `#export controls`

---

<a id="item-tech-news-4"></a>
### [谷歌承认误封开发者账号，承诺 AI 违规不连坐主账号](https://x.com/NewsFromGoogle/status/2127222026578563134) ⭐️ 7.0/10

谷歌官方账号发文承认，一名开发者在使用编程工具 Antigravity 时遭整号封禁属于误封，原因是自动化反劫持系统将长期休眠账号激活试用误判为风险，与 Gemini 或 Antigravity 无关。谷歌同时承诺，即使用户违反 AI 政策，常规做法也是在警告后停用对应的 AI 服务，而不会连带封禁主账号，并将逐步扩大短信自助解封的适用范围。

telegram · AI\_News\_CN · 11月30日 03:54

**「背景」** Antigravity 是谷歌的代理式编程工具；据 X 账号 AGTP 的整理，其条款此前规定违规可能导致 Antigravity 与 Gemini CLI 账户被暂停或终止，谷歌还在 11 月 20 日说明个人套餐用户通过第三方工具访问 Antigravity 可能被停用。另有报道称，Noah 的账号是在 Antigravity 要求其完成身份验证、他尝试验证时被封的，这与谷歌现在将此次封号归因于反劫持系统误报形成对照。

**「影响」** 对使用同一 Google 账号登录 AI 工具并绑定 Gmail、云盘或支付服务的开发者而言，这一表态明确了 AI 政策违规通常只影响对应 AI 服务而非整个账号；但此次误报说明，长期休眠账号激活试用仍可能触发自动化风控，而短信自助解封目前仅获承诺逐步扩大。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://x.com/AGTPinsights/status/2126870058513113463">AGTP on X: &quot;Google just banned another developer&#x27;s whole ...</a></li>
<li><a href="https://www.androidauthority.com/google-account-suspension-mistake-antigravity-gemini-3741096/">Google responds to viral account ban with a promise to make ...</a></li>

</ul>
</details>

**标签**: `#Google`, `#Antigravity`, `#developer accounts`, `#AI policy`, `#account bans`

---

<a id="item-tech-news-5"></a>
### [蚂蚁集团开源 60 亿参数视觉设计模型 Ming-Image-0.2-Design](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design) ⭐️ 7.0/10

蚂蚁集团旗下 inclusionAI 以 MIT 许可证开源了 60 亿参数的视觉设计模型 Ming-Image-0.2-Design。新版据称改进了复杂构图、光照和文字渲染，可生成电商主图、UI 设计稿和空间效果图。在 Artificial Analysis 文生图榜单的初步评测中，该模型以 1095 Elo 位列开放权重模型首位，但这一排名被明确为早期结果。配套分层模型计划下周开源，届时可将人物图像按部件拆分为独立图层，目前尚未发布。

telegram · zaihuapd · 11月29日 13:08

**「背景」** 这次发布是蚂蚁集团 inclusionAI 团队 Ming-Image 系列的一次版本更新，0.2 的版本号表明它承接了该系列此前的模型；官方称新版针对复杂构图、光照和文字渲染做了改进。与通用文生图模型不同，该系列面向设计场景，输出目标包括电商主图、UI 设计稿和空间效果图。能把人物图像按部件拆分为独立图层的配套分层模型尚未发布，按计划将于下周开源。

**「对设计与开发团队的影响」** 开发者现在可以下载 60 亿参数权重，并按 MIT 许可修改和商用部署，用于生成电商主图、UI 设计稿和空间效果图。但可按人物部件拆分层级的配套模型计划下周才开源，因此当前版本尚不能支撑这类分层编辑流程；1095 Elo 也只是初步评测结果，生产选型应等待完整评测。

**标签**: `#open-source`, `#image-generation`, `#AI model release`, `#Ant Group`, `#benchmark`

---

<a id="item-tech-news-6"></a>
### [ChatGPT 四周年周活 12 亿，Claude Code 企业渗透率达 58%](https://www.aibase.com/zh/news/32586) ⭐️ 6.0/10

ChatGPT 于 2026 年 11 月 30 日迎来上线四周年；据 OpenAI 披露，截至 2026 年 10 月 5 日其周活跃用户达 12 亿。市场调研机构 ETR 在 11 月对 200 位科技领袖的调查显示，58%的受访企业已部署 Claude Code，且该工具在受访产品中满意度居首。两组数据分别来自厂商披露和有限样本调查，文章据此描述 OpenAI 与 Anthropic 在消费级产品和企业级开发工具上的竞争加剧。

telegram · AI\_News\_CN · 11月30日 01:22

**「背景」** ChatGPT 于 2022 年 11 月 30 日以研究预览版形式向公众开放，基于生成式预训练变换器（GPT）模型生成文本、语音和图像，这使它在此后四年里从实验性聊天工具扩展为消费级产品。OpenAI 披露其周活跃用户已从 10 亿增至 12 亿，约 60 天内新增 2 亿，这一增速为理解四周年时的 12 亿周活提供了直接背景。

**「影响」** 对企业开发团队来说，Claude Code 在受访科技领袖中的 58%部署率意味着它应被纳入编程助手的采购、安全和合规评估；但该比例来自 200 人的 ETR 调查，不能直接外推为全市场渗透率。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/ChatGPT">ChatGPT - Wikipedia</a></li>
<li><a href="https://www.bigtechnology.com/p/openai-chatgpt-search-is-about-20">OpenAI : ChatGPT Search Is About 20% of Google’s, 250 Million...</a></li>

</ul>
</details>

**标签**: `#ChatGPT`, `#Claude Code`, `#enterprise adoption`, `#AI market`, `#OpenAI`

---

<a id="item-tech-news-7"></a>
### [Simon Willison 谈编码智能体一年后的软件工程变化](https://simonwillison.net/2026/Nov/29/lennys-podcast/) ⭐️ 5.0/10

Simon Willison 于 11 月 29 日发布了他第二次做客 Lenny Rachitsky 播客的节目，节目录制于 11 月 16 日，是今年 4 月对话的续集，主题是编码智能体在过去 12 个月被广泛采用后给软件工程带来的变化。他在文中引述自己的观点：工程师仍需判断什么值得做、权衡取舍，并保证性能与安全，唯一正在淡出的是亲手敲代码；他难以想象不深入技术细节的非专家能做出供他人使用的软件。节目在 Lenny&\#x27;s Newsletter 和 YouTube 上线，并附有 Claude 协助整理的主题索引，涵盖提示注入、智能体是否具有能动性以及对 2027 年的预测等。

rss · Simon Willison · 11月29日 23:58

**「背景：上一期对谈与“2025 年 11 月拐点”」** 这是 Simon Willison 第二次做客 Lenny&\#x27;s Podcast，上一期于 2026 年 4 月 2 日发布，主题同样是 AI 编码智能体的现状。他此前多次把 2025 年 11 月描述为一个拐点：新模型的发布让编码智能体从实验品变成生产工具，而 2025 年也基本是各家实验室集中押注编程的一年——Anthropic 的 Claude Code 早在 2025 年 2 月就已推出。新一期录制于 11 月 16 日，距上一期约七个半月，讨论的正是这十二个月里编码智能体被广泛采用后发生的变化。

**「影响」** 对开发者来说，Willison 的描述意味着日常工作中亲手写代码的比重下降，更多时间用于判断需求、权衡方案以及检查性能和安全；他也指出，敲代码曾是许多人最喜欢的工作环节，这种转变会直接改变岗位体验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://daniliants.com/insights/ai-state-of-the-union-simon-willison-lennys-podcast/">AI state of the union: we passed the inflection point</a></li>
<li><a href="https://bulletpointpodcast.com/lennyspodcast/an-ai-state-of-the-union-we-ve-passed-the-inflection-point-dark-factories-are-coming/">An AI state of the union: We’ve passed the inflection point &amp; dark...</a></li>

</ul>
</details>

**标签**: `#coding agents`, `#software engineering`, `#AI-assisted development`, `#Simon Willison`, `#podcast`

---

<a id="item-tech-news-8"></a>
### [印度 AI 编程工具 Rocket 因融资取消将关闭](https://techcrunch.com/2026/11/29/rocket-an-indian-rival-to-lovable-and-replit-is-shutting-down/) ⭐️ 5.0/10

印度 AI 编程工具 Rocket 宣布将关闭，直接影响其现有用户和依赖该平台的开发团队。该公司曾获 Accel 和 Salesforce Ventures 投资，并表示在一轮计划中的融资被投资者取消后，仅剩数月运营资金。Rocket 原本被视为 Lovable 和 Replit 的印度竞争对手；来源未披露具体关停日期或用户数据迁移安排。

rss · TechCrunch AI · 11月29日 15:36

**「背景：从 1500 万美元种子轮到关停」** Rocket（Rocket.new）由 Vishal Virani、Rahul Shingala 和 Deepak Dhanak 创立，主打用自然语言提示生成可投入生产的应用，被视为印度首批“vibe coding”创业公司之一。据 TechCrunch 与《经济时报》2025 年 9 月的报道，该公司当时完成了 1500 万美元种子轮，由 Salesforce Ventures 领投，Accel 和 Together Fund 参投，用于对标 Lovable 等同类工具并推进全球扩张。如今这轮计划中的新融资被投资人取消，公司只剩下数个月的现金储备。

**「影响」** 使用 Rocket 构建项目的开发者需要确认代码能否导出，并准备迁移到其他 AI 编程工具；目前来源未提供具体的关停时间表或迁移支持细节。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techcrunch.com/2025/09/22/rocket-new-one-of-indias-first-vibe-coding-startups-snags-15m-from-accel-salesforce-ventures/">Rocket.new, one of India&#x27;s first vibe-coding startups, snags ...</a></li>
<li><a href="https://economictimes.indiatimes.com/tech/funding/surat-based-rocket-raises-15-million-from-salesforce-ventures-accel-and-others/articleshow/124063863.cms">Surat-based Rocket raises $15 million from Salesforce ...</a></li>

</ul>
</details>

**标签**: `#AI coding tools`, `#startup shutdown`, `#venture funding`, `#developer tools`

---

<a id="item-tech-news-9"></a>
### [用 AI 转录约会并生成报告，男子遭 Hinge 封号](https://www.aibase.com/zh/news/32593) ⭐️ 5.0/10

据《纽约时报》11 月 29 日人物特写，纽约一名二十多岁的对冲基金经理凯尔在约会时将手机屏幕朝下放置，用 Granola 秘密转录对话，再让 Anthropic 的 Claude 生成“约会后情报报告”；他于 10 月被 Hinge 封号，Match 旗下的 Tinder 和 The League 也受到影响。报道称，他最初只是用 AI 优化 Hinge 照片以提高匹配率，后来因约会一两次后常被对方断联而转向录音分析。纽约属单方同意录音州，录音行为在当地不违反同意规定，但约会对象得知后仍强烈反对；Hinge 发言人未披露具体封号原因，仅表示大概率不只是因为使用 AI。这是一则单一用户案例报道，平台未公开完整风控依据。

telegram · AI\_News\_CN · 11月30日 02:26

**「背景」** Granola 是一款 AI 会议转录与笔记应用，并可通过 MCP 连接器与 Claude 集成，让 Claude 直接检索历史会议记录、提取行动项和决策。这一能力原本面向会议场景，本案则把它用于私下录制约会，并由 Claude 生成反馈报告。纽约州采用单方同意录音规则，因此凯尔的录音在当地不违反同意要求，但这并未消除约会对象对未经允许录音的反感。

**「对用户的实际影响」** 对使用同类工具的用户来说，这一案例说明“合法”与“被接受”并不等同：纽约州实行单方同意录音，凯尔的录音在当地不违法，但知情后的约会对象明确表示排斥，且封禁波及 Hinge、Tinder 与 The League 等 Match 旗下多个应用，代价落在账号而非仅停留在道德层面。不过 Hinge 发言人未披露具体封号原因，并称大概率不只源于 AI 使用，因此不能据此认定用 Granola 转录约会内容本身即构成违规，跨应用封禁的确切触发条件仍不明确。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.granola.ai/integrations/claude">Granola + Claude | Granola</a></li>

</ul>
</details>

**标签**: `#AI privacy`, `#AI transcription`, `#platform moderation`, `#consumer AI ethics`, `#dating apps`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [据报 SpaceX 与特斯拉接近达成全股票合并](https://www.investing.com/news/stock-market-news/spacex-and-tesla-near-allstock-merger-deal-wsj-reports-5054864) ⭐️ 6.0/10

据《华尔街日报》报道、Investing.com 转述，SpaceX 与特斯拉正接近达成一项全股票合并交易。该报道未披露交易条款、估值、换股比例，也未获得两家公司任何一方确认。

rss · Investing.com Stock Market News · 11月30日 03:02

**「背景」** 据《华尔街日报》报道，SpaceX 与特斯拉已就全股票合并展开谈判，并可能在今年年底或之后不久达成协议；该报称，若交易完成，将成为史上规模最大的企业合并（tool-1-1、tool-1-2）。此前有报道称，双方已各自派出高管组成交易团队，负责敲定全股票合并的具体细节（tool-1-3）。

**「影响」** 若交易达成，特斯拉现有股东将以换股方式持有合并后公司股份，Morningstar 指出他们可能面临对 SpaceX 估值及股权稀释的顾虑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.wsj.com/business/deals/spacex-and-tesla-close-in-on-merger-to-consolidate-musks-empire-3c294f3e">SpaceX and Tesla Close In on Merger to Consolidate Musk’s ...</a></li>
<li><a href="https://finance.yahoo.com/markets/stocks/articles/spacex-tesla-near-stock-merger-033230313.html?fr=sycsrp_catchall">SpaceX and Tesla near all-stock merger deal, WSJ reports</a></li>
<li><a href="https://www.fool.com/investing/2026/11/24/tesla-and-spacex-just-assembled-deal-teams-for-a-usd3-2-trillion-merger-here-s-what-investors-need-to-know/">Tesla and SpaceX Just Assembled Deal Teams for a $3.2 ...</a></li>
<li><a href="https://www.morningstar.com/stocks/what-happens-if-tesla-spacex-merge">What Happens If Tesla and SpaceX Merge? | Morningstar</a></li>

</ul>
</details>

**标签**: `#M&amp;A`, `#Tesla`, `#SpaceX`, `#Elon Musk`, `#unconfirmed report`

---
