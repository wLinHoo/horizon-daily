---
layout: default
title: "Horizon 中文日报 · 2026-12-13"
date: 2026-12-13
lang: zh
generated_by: horizon-pages
---

> 从 61 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [OpenAI 数学文稿声称证明 abc 猜想与扩展黎曼假设](#item-tech-news-1) ⭐️ 9.0/10
2. [联发科 Wi-Fi 驱动被指可绕过 WPA2/WPA3 认证](#item-tech-news-2) ⭐️ 8.0/10
3. [电磁故障注入提取博世智能家居设备固件](#item-tech-news-3) ⭐️ 7.0/10
4. [GPU 图像比对发现阿尔茨海默病论文重复用图](#item-tech-news-4) ⭐️ 7.0/10
5. [OpenAI 与 Anthropic 前安全员工推动立法放缓前沿 AI 开发](#item-tech-news-5) ⭐️ 7.0/10
6. [Datasette 推出 Bluesky 登录插件 0.1](#item-tech-news-6) ⭐️ 6.0/10
7. [陶哲轩警告 AI 依赖可能导致技能退化](#item-tech-news-7) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 数学文稿声称证明 abc 猜想与扩展黎曼假设](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

12 月 12 日，OpenAI 在其公开数学仓库新增 12 篇由内部模型生成的文稿，声称证明了 abc 猜想、Schanuel 猜想以及涵盖经典黎曼假设的扩展黎曼假设，并为这些命题给出 Lean 形式化证明。来源称麻省理工学院和滑铁卢大学的研究人员已公布独立核验结果，三项猜想的核心形式化证明通过检查，但部分扩展结论及完整代码库仍待进一步核验。社区评论援引仓库统计称，完整 Lean 证明约 10 万行（不含 mathlib），其中 abc 部分约 2.7 万行、超越性（Transcendence）部分约 7 万行；这些证明的最终有效性仍取决于完整代码和扩展结论的复核。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**「背景」** abc 猜想研究整数加法与质因数分解之间的关系；扩展黎曼假设则是对经典黎曼假设的推广，涉及质数分布。Lean 是形式化数学常用的交互式证明助手，它检查证明代码是否从公理和已形式化的引理推出给定陈述，因此“通过检查”不等同于外部数学家已确认该形式陈述忠实表达了原猜想。

**「核验边界」** 对打算引用或基于这批结果继续工作的研究者而言，目前可核验的边界是 Lean 代码而非整篇预印本：OpenAI 表示约 42% 的主要结论已完成形式化，并提醒未形式化部分可能存在问题，完整代码库也仍待复核。因此在独立同行评审完成前，应把未形式化的扩展结论视为待验证声明，并在复用 Lean 证明时核对具体文件与版本。

**「社区讨论」** HN 讨论中，有人质疑 Levent Alpöge 先预告结果却未发布的做法，并认为 OpenAI 这批文稿与 Alpöge 早前用 Claude 得到的相关结果可能构成三周内两套不同的黎曼假设证明；也有评论把“vibe-mathing”类比早期“vibe coding”，认为 AI 数学产出可能从结构古怪逐步变得更易读。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aiweekly.co/alerts/openai-posts-12-preprints-claiming-abc-schanuel-riemann-proofs">OpenAI Posts 12 Preprints Claiming abc, Schanuel, Riemann ...</a></li>
<li><a href="https://letsdatascience.com/news/openai-posts-unreviewed-manuscript-claiming-proof-of-abc-con-d93fa8be">OpenAI posts unreviewed manuscript claiming proof of abc ...</a></li>

</ul>
</details>

**标签**: `#mathematics`, `#Lean`, `#formal verification`, `#AI research`, `#OpenAI`

---

<a id="item-tech-news-2"></a>
### [联发科 Wi-Fi 驱动被指可绕过 WPA2/WPA3 认证](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

安全研究人员 Mohammed al-Ramadany 于 12 月 12 日在 oss-security 邮件列表称，他在 GL.iNet GL-MT6000 路由器上测试发现，联发科 mt\_wifi 驱动的漏洞可让攻击者无需密码接入 WPA2 或 WPA3 网络。他还声称，该漏洞可用于恢复 WPA3 会话密钥，或在认证前触发路由器重启；他检查过的固件均未修复。上述结论目前来自单一研究者的有限设备测试，尚缺独立确认、更广泛的影响范围评估以及厂商补丁细节。

telegram · zaihuapd · 12月12日 15:44

**「背景」** 联发科的 mt\_wifi 是集成在路由器固件中的 Wi-Fi 驱动，此次披露的漏洞和利用代码针对的正是这一组件。研究人员的实际测试平台为 GL.iNet GL-MT6000（Flint 2），运行固件 4.11.4 和 mt\_wifi 驱动 7.6.7.1；相关报道指出，该驱动也被部分华硕、TP-Link、小米和 GL.iNet 路由器采用，因此潜在影响范围可能不限于单一型号。

**「受影响路由器的直接风险」** 对使用存在漏洞的 MediaTek mt\_wifi 驱动的路由器（研究者实测 GL.iNet GL-MT6000 固件 4.11.4、mt\_wifi 7.6.7.1；报道还提到部分华硕、TP-Link 和小米型号），同一无线电范围内的攻击者可在不知道 Wi-Fi 密码的情况下接入 WPA2/WPA3 网络，且已有未修补漏洞的利用代码公开。在获得厂商补丁前，管理员应核查型号和固件版本，并把 WPA2/WPA3 口令视为不足以阻止邻近接入，不能仅依赖加密密码保护内网。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tproger.ru/news/na-routere-gl-inet-s-drajverom-mediatek-obowli-parol-wpa2-i-wpa">Уязвимости MediaTek mt _ wifi : вход в Wi - Fi без пароля</a></li>
<li><a href="https://www.notebookcheck.net/Wi-Fi-password-may-not-protect-some-MediaTek-powered-Asus-TP-Link-and-Xiaomi-routers.1476091.0.html">Wi - Fi password may not protect some MediaTek -powered Asus...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">oss-security - MediaTek mt _ wifi AP driver...</a></li>
<li><a href="https://www.notebookcheck.net/Wi-Fi-password-may-not-protect-some-MediaTek-powered-Asus-TP-Link-and-Xiaomi-routers.1476091.0.html">Wi - Fi password may not protect some MediaTek -powered Asus...</a></li>

</ul>
</details>

**标签**: `#Wi-Fi security`, `#MediaTek`, `#WPA2/WPA3`, `#vulnerability disclosure`, `#router firmware`

---

<a id="item-tech-news-3"></a>
### [电磁故障注入提取博世智能家居设备固件](https://github.com/vegantransistor/BoschSmartHome/blob/main/P2/README.md) ⭐️ 7.0/10

GitHub 仓库 vegantransistor/BoschSmartHome 的 P2/README.md 展示了一项硬件安全实践：利用电磁故障注入（EMFI）从博世智能家居设备中提取固件。该材料是一份技术 writeup，并非厂商公告或已整合的批量利用工具；当前可见信息没有给出具体设备型号、固件版本或成功率。因此，它更适合被理解为针对该类设备物理攻击面的演示，不能据此推断所有博世智能家居设备都受影响。

hackernews · flotwig · 12月13日 04:34 · [社区讨论](https://news.ycombinator.com/item?id=50872883)

**「背景」** 电磁故障注入（EMFI）是在芯片执行关键操作时用电磁脉冲扰动电路、诱发错误以绕过安全校验的手段；本例利用 EFM32 微控制器启动时读取 Flash 锁定位的时间窗口，使原本关闭的调试接口重新开放。PSA Certified Level 3 则将针对特定物理攻击的缓解列为强制要求，可作为衡量此类调试锁与故障防护是否达标的认证基准。

**「影响」** 对嵌入式开发者和设备厂商来说，直接的评估要点是把电磁故障注入纳入固件提取威胁模型，而不只检查软件层面的调试接口限制。评论中提到的安全启动流程、故障传感器和 PSA Level 3 认证可作为设计与选型核查项，但这些是社区建议，并非该 writeup 已给出的测试结论。

**「社区讨论」** 有评论者表示这是其早前的 EMFI 工作，并推荐了另一篇关于西门子 Logo 的类似 writeup；也有人询问能否从博世 Intuvia 自行车码表提取固件。另有评论指出部分设备会物理切断调试接口，并认为缺少安全启动流程或故障传感器的设备较易成为目标，建议核查 PSA Level 3 认证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zeli.app/story/50872883">Researcher cracks Bosch smart home · Hacker News | Zeli</a></li>
<li><a href="https://www.psacertified.org/getting-certified/silicon-vendor/overview/level-3/">Substantial IoT Security Assurance - PSA Certified Level 3 PSA Certified Attack Methods Physical attack mitigation in Trusted Firmware-M STM32U585xx security guidance for PSA Certified Level 3 with ... STM32H5 PSA L3 and SESIP3 Certified - STMicroelectronics Security isn&#x27;t a feature you add later: PSA, TF-M, and secure ... Base Boot Security Requirements - ARM architecture family</a></li>

</ul>
</details>

**标签**: `#hardware-security`, `#fault-injection`, `#firmware-extraction`, `#reverse-engineering`, `#IoT`

---

<a id="item-tech-news-4"></a>
### [GPU 图像比对发现阿尔茨海默病论文重复用图](https://science.caseyhandmer.com/alzheimers/) ⭐️ 7.0/10

Casey Handmer 在个人博客中报告，他用一套低成本的 GPU 图像匹配流程，在阿尔茨海默病研究论文中发现了重复使用的图像。该方法将同一研究者论文中的图像区域逐一比对，并允许裁剪、缩放、旋转、镜像、重新着色和对比度反转等变换。相关发现是个人调查而非同行评审结果，评论者则据此讨论期刊能否以低于 100 美元、单块 GPU 数天的成本对投稿做常规图像筛查。

hackernews · momentmaker · 12月12日 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**「背景」** 跨论文的图像复用很难靠人工逐篇阅读发现：据 Casey Handmer 文中引用的对比，10 月一个通用模型在 46 篇已撤稿论文中只识别出 1 篇存在图像问题，而专门针对重复面板的 GPU 图像检测在随机抽样论文中的命中率达到 59%。这解释了为何此前对阿尔茨海默病研究图像问题的质疑多停留在零散个案，而这次的关键差异在于把全量图像两两比对做成单块 GPU、成本不到 100 美元的流水线。

**「影响」** 对期刊和科研机构而言，一个可行的动作是把这类低成本跨论文比对纳入投稿筛查；但评论指出的限制是，撤稿论文常丢失图件，许多 NIH 作者手稿也从未包含图件，这会削弱对旧论文的追溯检查。

**「社区讨论」** 评论中一位自称有较高引用量的阿尔茨海默病研究者反驳了“少数造假论文把领域带偏到淀粉样蛋白方向”的常见说法，称淀粉样蛋白的致病作用是被大量重复验证的发现；另有读者批评文章明显依赖 AI 写作、阅读体验差。还有人追问，既然单块 GPU、不到 100 美元、几天就能跑完，期刊为何不在每篇投稿上做同类筛查。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://science.caseyhandmer.com/alzheimers/">I found dozens of re-used images in Alzheimer&#x27;s papers</a></li>

</ul>
</details>

**标签**: `#research-integrity`, `#image-forensics`, `#alzheimers-research`, `#gpu-computing`, `#reproducibility`

---

<a id="item-tech-news-5"></a>
### [OpenAI 与 Anthropic 前安全员工推动立法放缓前沿 AI 开发](https://techcrunch.com/2026/12/12/ex-openai-and-anthropic-safety-insiders-turn-to-lawmakers-to-rein-in-former-employers/) ⭐️ 7.0/10

前 OpenAI 和 Anthropic 的安全员工正在推动立法，以放缓前沿 AI 开发。他们表示，实验室内部的竞争压力削弱了确保 AI 安全的努力。目前可获得的报道未说明具体立法条款、适用条件或推进时间表。

rss · TechCrunch AI · 12月12日 18:00

**「背景」** 据 MENAFN 转述的报道，OpenAI 曾与 Anthropic 和 Google DeepMind 就 AI 安全进行讨论，OpenAI 政策负责人 Chris Lehane 提到行业正面临放缓前沿开发的压力。这表明实验室之间的安全协调此前已在进行，但仍属于企业层面的讨论，而非有约束力的外部规则。

**「实际影响」** 目前这只是倡导行动，尚无具体法案条款，因此开发者和使用前沿模型的企业短期内不会面临新的合规义务。若立法机关采纳其主张并引入发布前独立测试或事件报告要求，最直接的后果是模型发布节奏和企业的采购评估方式发生变化；而据报道在推进的行业资助标准机构 SAFA 即使建立统一基准，也仍属自愿机制，不能替代法定监管。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://menafn.com/1111668939/Openai-Anthropic-And-Google-Deepmind-Discuss-AI-Safety-As-Industry-Faces-Pressure-To-Slow-Frontier-Development-Report">Openai , Anthropic And Google Deepmind Discuss AI Safety As...</a></li>
<li><a href="https://thepromptinsider.com/news/frontier-ai-standards-body-safa/">Google, OpenAI , Anthropic Team Up on AI Standards</a></li>
<li><a href="https://www.winzheng.com/en/article/google-openai-anthropic-frontier-ai-standards-authority">Google, OpenAI , and Anthropic Push for an AI Safety ... | Winzheng</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#AI safety`, `#OpenAI`, `#Anthropic`, `#tech policy`

---

<a id="item-tech-news-6"></a>
### [Datasette 推出 Bluesky 登录插件 0.1](https://simonwillison.net/2026/Dec/12/sign-in-with-bluesky/) ⭐️ 6.0/10

Datasette 新增 datasette-auth-atproto 0.1 插件，可通过 Bluesky 或其他兼容 AT Protocol 的身份登录，并配合 Advent Day 12 视频介绍 Datasette 的权限机制。作者 Simon Willison 称，与 datasette-auth-github 不同，该插件无需先到第三方服务配置 OAuth 提供方，安装后即可开始工作。插件使用类似 URL 的 AT Protocol 句柄（例如 simonwillison.net）发起登录；来源未说明生产环境适用性、安全审计或兼容版本范围。

rss · Simon Willison · 12月12日 23:54

**「背景：AT Protocol 与 Datasette 认证」** AT Protocol 是一套用于去中心化社交数据发布与分发的开放协议，强调自认证数据；Bluesky 则是该协议的一个实现。Datasette 的认证层允许插件提供登录身份，再由权限规则决定该身份可以访问哪些数据；datasette-auth-atproto 正是把 Bluesky/AT Protocol 标识接入这一层，从而省去传统 OAuth 应用注册流程。

**「影响」** 对自建 Datasette 的运营者，这意味着启用登录不再需要先注册 GitHub 或 Google 的 OAuth 应用；但 0.1 版本属新发布，采用前应自行评估身份验证安全性与部署条件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/AT_Protocol">AT Protocol - Wikipedia</a></li>
<li><a href="https://astanahub.com/ru/blog/oauth-bez-registratsii-prilozheniia-vkhod-v-datasette-cherez-at-protocol">OAuth без регистрации приложения: вход в Datasette через AT...</a></li>

</ul>
</details>

**标签**: `#datasette`, `#at-protocol`, `#bluesky`, `#authentication`, `#developer-tools`

---

<a id="item-tech-news-7"></a>
### [陶哲轩警告 AI 依赖可能导致技能退化](https://www.cnbeta.com.tw/articles/tech/1590588.htm) ⭐️ 6.0/10

12 月 13 日的一则报道称，菲尔兹奖得主陶哲轩在世界科学节访谈中警告，过度依赖 AI 可能导致技能退化。他以程序员为例说，习惯让 AI 生成代码后，即便已有多年编程经验，独立编写代码的能力也可能迅速下降；学生若尚未掌握独立解题能力就直接求助 AI，也可能出现作业成绩好但基础概念测试表现差的情况。陶哲轩并不否定 AI 的价值，认为它可帮助理解论文、检验知识掌握程度，并可能改变数学研究的协作方式。报道还提到 Anthropic 一项针对 52 名软件工程师的随机对照实验：学习新编程技能后，AI 辅助组平均测试成绩为 50%，独立编程组为 67%，调试能力差距最明显；主动要求 AI 解释代码和原理的参与者掌握得更好。

telegram · AI\_News\_CN · 12月13日 08:37

**「背景：Anthropic 的随机实验」** 陶哲轩所引用的 Anthropic 研究并非长期职场追踪，而是一次短期随机对照评估：52 名主要处于初级水平、每周至少使用一次 Python 一年以上的工程师学习 Trio Python 后，接受理解与调试测试。结果显示，AI 辅助组平均得分约 50%，对照组为 67%；当参与者要求 AI 解释代码、追问原理而非直接代做时，理解表现才没有下降。

**「影响」** 对开发者而言，实验显示差距集中在调试环节，团队若把代码生成和调试都直接交给 AI，可能更快丧失独立定位与修复问题的能力；报道中的研究提示，更稳妥的做法是要求 AI 解释代码与原理，而不是只接收结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://diggingbeagle.com/sources/anthropic-randomized-experiment-on-ai-assistance-and-coding-skill-acquisition/">Anthropic : randomized experiment on AI assistance and coding-skill...</a></li>
<li><a href="https://www.anthropic.com/research/AI-assistance-coding-skills">How AI assistance impacts the formation of coding skills \ Anthropic</a></li>

</ul>
</details>

**标签**: `#AI reliance`, `#de-skilling`, `#software engineering`, `#AI education`, `#Terence Tao`

---
