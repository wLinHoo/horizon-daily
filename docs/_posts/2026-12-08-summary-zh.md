---
layout: default
title: "Horizon 中文日报 · 2026-12-08"
date: 2026-12-08
lang: zh
generated_by: horizon-pages
---

> 从 87 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [Linux 内核 TCP 端口劫持漏洞影响 4.11 以来版本](#item-tech-news-1) ⭐️ 8.0/10
2. [研究人员称在 Zoom 自定义视频编解码器中发现零日 RCE](#item-tech-news-2) ⭐️ 8.0/10
3. [存在 21 年的 Linux 内核 IPv6 分片缺陷可绕过 Netfilter 防火墙](#item-tech-news-3) ⭐️ 8.0/10
4. [OpenAI、微软、英伟达与 Notion 发起 AI 代理互操作倡议](#item-tech-news-4) ⭐️ 8.0/10
5. [Cohere 发布 Transcribe 2 开源语音转写模型](#item-tech-news-5) ⭐️ 7.0/10
6. [Claude Code v2.1.339 新增 Haiku 5.5 与账户切换提示](#item-tech-news-6) ⭐️ 7.0/10
7. [Hugging Face Hub 推出后量子 SSH 支持](#item-tech-news-7) ⭐️ 6.0/10
8. [OpenAI 请求驳回枪击案诉讼，法官拒绝封存 ChatGPT 对话](#item-tech-news-8) ⭐️ 6.0/10
9. [Codex 推出 Capture 插件：录制并生成可分享视频演示](#item-tech-news-9) ⭐️ 6.0/10
10. [LLM CLI 演示推理、OpenAI 端点与 Datasette 集成](#item-tech-news-10) ⭐️ 5.0/10

**财经新闻**
1. [北方之星拒绝金田提高至 259 亿美元的收购报价](#item-finance-news-1) ⭐️ 7.0/10
2. [《纽约时报》据报起诉 Grok 开发方，索赔数十亿美元](#item-finance-news-2) ⭐️ 7.0/10
3. [英美烟草预计 2027 年增长持平，回购提高至 15 亿英镑](#item-finance-news-3) ⭐️ 6.0/10
4. [巴基斯坦发行首只海外卢比债券，票面利率 12.5%](#item-finance-news-4) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Linux 内核 TCP 端口劫持漏洞影响 4.11 以来版本](https://www.openwall.com/lists/oss-security/2026/12/07/3) ⭐️ 8.0/10

一项 Linux 内核 TCP 端口劫持问题被披露，影响自 4.11 起的内核版本：在特定套接字绑定条件下，无特权本地用户可接管某些 TCP 端口。该问题需要本地访问，并依赖具体绑定条件，并非可远程直接利用，因此可利用范围受限。

hackernews · acossta · 12月7日 21:06 · [社区讨论](https://news.ycombinator.com/item?id=50800677)

**「背景」** 问题出在 Linux 的 TCP 套接字绑定与 IPv4/IPv6 双栈交互：本地进程可在特定绑定条件下抢占同一端口，使原本发往合法服务的新连接被导向攻击者。该漏洞被公开跟踪为 CVE-2026-143532；不过 1024 以下端口需要 root 或相应 capability，因此 Web 服务和 SSH 等常见低端口服务通常不在无权限用户可直接劫持的范围内。

**「影响与处置」** 对共享主机、跳板机及运行不可信代码的沙箱而言，普通本地用户或进程可占用其他服务正在监听的 TCP 端口并接收其流量，破坏进程或租户之间的网络隔离。CVE-2026-143532 影响 4.11 至 7.4-rc3 的内核，应升级到包含修复的版本，并在补丁到位前限制不可信本地代码的执行。

**「社区讨论」** 评论者 Bender 认为，这类问题对堡垒机或跳板机等共享系统更值得关注；他称自己已更新到修复内核，但更新日志对此说明很简短，并建议用 auditd 规则检测相关行为。josephcsible 则指出利用条件较窄：若合法服务支持 IPv6，或攻击者因端口低于 1024 等权限限制而无法绑定，就不受影响；5G\_activated 提出 SELinux 的端口标记与策略可能缓解，gumbo 补充称反向场景也可通过 IPv4 与双栈 IPv6 绑定组合触发。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50800677">Unprivileged users can hijack TCP ports on Linux kernels since 4.11</a></li>
<li><a href="https://tproger.ru/news/uyazvimost-v-yadre-linux-pozvolyaet-perehvatyvat-chuzhie-tcp-porty">CVE - 2026 - 143532 : перехват TCP -портов в ядре Linux с 4.11</a></li>
<li>oss-security - CVE-2026-143532: Linux TCP port hijack by unprivileged users (4.11 to 7.4-rc3, any configuration)</li>
<li>TCP port hijack (CVE-2026-143532)</li>
<li>Linux TCP Port Hijack Steals Service Traffic (CVE-2026-143532) | Ostorlab</li>

</ul>
</details>

**标签**: `#Linux kernel`, `#security vulnerability`, `#TCP/IP networking`, `#local privilege boundary`, `#open source`

---

<a id="item-tech-news-2"></a>
### [研究人员称在 Zoom 自定义视频编解码器中发现零日 RCE](https://mrbruh.com/zoom/) ⭐️ 8.0/10

一名安全研究员发布文章，称在 Zoom 的自定义视频编解码器中发现了可远程执行代码的零日漏洞。现有材料只呈现了研究者的说法，尚看不到受影响版本、触发条件、利用限制或 Zoom 是否已回应的信息。因此，目前还不能据此确认漏洞的实际影响范围，也不能把它视为已经过独立验证的结果。

hackernews · mtlynch · 12月8日 01:32 · [社区讨论](https://news.ycombinator.com/item?id=50803168)

**「背景」** 零日指在厂商发布补丁前被公开或利用的漏洞；远程代码执行（RCE）则意味着攻击者可通过特制输入在目标进程或系统上运行代码。视频编解码器需要解析来自其他参会者的压缩视频流，是这类漏洞的潜在入口；此次报告称问题出在 Zoom 自研的视频编解码器，但现有材料未给出受影响版本、触发条件或修复状态。

**「社区讨论」** 一名评论者描述了与本次漏洞无直接关系的个人经历：非管理员用户在其电脑上参加 Zoom 通话后，Zoom 安装了每小时检查更新的计划任务，即使用户未登录也会运行，最终导致该电脑在监考考试中被测试软件判定为运行未授权程序。这是评论者的个人报告，未提供 Zoom 版本或复现细节。

**标签**: `#security`, `#zero-day`, `#Zoom`, `#video codec`, `#vulnerability research`

---

<a id="item-tech-news-3"></a>
### [存在 21 年的 Linux 内核 IPv6 分片缺陷可绕过 Netfilter 防火墙](https://orca.security/resources/blog/21-year-old-linux-kernel-flaw-enables-firewall-bypass-via-crafted-ipv6-packets/) ⭐️ 8.0/10

Orca Security 的一篇博客文章披露，Linux 内核中一个存在约 21 年的 IPv6 分片处理缺陷可被构造的数据包利用，绕过基于 Netfilter 连接跟踪的防火墙规则。文章将问题定位在 Netfilter conntrack 的分片重组路径，而非一般的 IPv6 实现。所给材料没有提供 CVE 编号、受影响内核版本范围、修复版本或厂商补丁状态，因此目前只能确认这是一项披露，尚不能确认修复或独立复现结果。

hackernews · talboren · 12月7日 21:20 · [社区讨论](https://news.ycombinator.com/item?id=50800830)

**「背景：IPv6 分片与 Netfilter 连接跟踪」** IPv6 只允许由发送端主机对数据包分片，传输路径上的路由器不再分片，目的端需要先重组这些分片，才能交给上层协议处理。Netfilter 的连接跟踪（conntrack）为了判断各分片属于哪条连接，必须先进行分片重组，而这次绕过就出在这部分重组代码上；由于该代码已存在很久，相关报道将其称为持续 21 年的内核缺陷。

**「实际影响」** 依赖 Netfilter 连接跟踪对 IPv6 流量做边界过滤的管理员，应把该路径视为可能被精心构造的分片绕过；在受影响版本范围和修复版本明确前，需要关注内核更新并评估对 IPv6 暴露面的额外限制。

**「社区讨论」** 评论者多把矛头指向分片机制本身：viraptor 认为几乎每次防火墙绕过都与分片有关，captainkrtek 则从嵌入式网络设备经历出发称 IPv4/IPv6 分片长期是“死亡数据包”类缺陷的来源。sleepy\_keita 指出 IPv6 只在发送主机分片、路由器不分片，landgenoot 则担心运行旧内核的路由器管理接口经 IPv6 暴露；这些是个人判断或经验，并非对漏洞范围的独立验证。CaliforniaKarl 还提到同一话题三天前已在另一个 Hacker News 帖子中出现。

**标签**: `#Linux`, `#IPv6`, `#firewall bypass`, `#security vulnerability`, `#Netfilter`

---

<a id="item-tech-news-4"></a>
### [OpenAI、微软、英伟达与 Notion 发起 AI 代理互操作倡议](https://www.theverge.com/ai-artificial-intelligence/1051371/nvidia-microsoft-openai-ai-agents-connect) ⭐️ 8.0/10

OpenAI、英伟达、微软和 Notion 周一宣布共同支持“可互操作上下文”（Interoperable Context）倡议，承诺采用并扩展现有标准，在标准缺失时联合开发，让不同 AI 代理共享技能、插件和指令。倡议提出共享知识库、跨代理复用配置，以及让一个代理生成的文档可被另一个代理理解等场景；MCP、AGENTS.md、Agent Skills 和 Agent Plugins 等现有标准将被采用或扩展。公开信同时限定，对话历史、记忆、个性化数据和内部状态可继续留在各代理或平台内，服务商也可保护专有信息。目前这只是一项行业承诺：Anthropic 和 Google 未加入，工作组尚未发布新技术标准或开发时间表。

rss · The Verge Tech · 12月7日 18:26

**「背景：已有的上下文标准格局」** 该倡议并非从零开始。据 cnBeta 的报道，模型上下文协议（MCP）、AGENTS.md、Agent Skills 和 Agent Plugins 等标准已被较广泛采用，已能在一定程度上让用户在不同智能体之间复用工具、指令和其他相关信息；新工作组的承诺是“采用并扩展现有标准，必要时再开发新标准”。值得注意的是，MCP 与 Agent Skills 的推出方 Anthropic、以及主推 Agent2Agent（A2A）智能体通信协议的 Google，均未出现在这份合作方名单中。

**「影响」** 对使用编程代理的团队来说，这一承诺若落地，意味着针对代码库积累的指令、技能和文档可在更换代理时复用，而不必从零重建；但当前没有新标准或时间表，短期内仍需按各代理现有格式分别维护配置。

**标签**: `#AI agents`, `#interoperability`, `#OpenAI`, `#Microsoft`, `#Nvidia`

---

<a id="item-tech-news-5"></a>
### [Cohere 发布 Transcribe 2 开源语音转写模型](https://simonwillison.net/2026/Dec/7/transcribe-2/) ⭐️ 7.0/10

Cohere 发布 Transcribe 2 语音转文本模型家族，包含完整版和 Nano 两个模型，均以 Apache 2.0 许可证开放权重；完整版为 4.32GB，Nano 为 933MB，并在 Hugging Face OpenASR 排行榜上得分良好。开发者 Simon Willison 用 Claude Opus 5.5 构建了一个本地 Web 应用，可上传音频、用麦克风录音，或同时调用两个模型进行转写并比较结果。该应用的实时转写并非模型原生支持：它通过检测音频中的短暂停顿，从起点反复处理不断增长的片段（上限 20 秒）来工作，因此界面偶尔会修正先前显示的词，例如把“ocean”改成“oceonography”。

rss · Simon Willison · 12月7日 21:46

**「背景」** 这类语音转文字模型通常以一整段音频为输入、一次性返回完整转写结果，本身并不提供流式输出接口，Cohere 的 Transcribe 2 同样如此。因此要实现“边说边出字”，必须在模型之外另加一层逻辑：检测说话中的短暂停顿、切分音频片段，并随着片段变长不断重新推理，这既带来延迟与算力上的取舍，也解释了实时界面为何有时会回头改写此前显示的词。

**「影响」** 对希望自托管语音转写的开发者来说，Apache 2.0 权重意味着可以在本地或自有基础设施上运行模型，而不必依赖托管 API；但若要实现低延迟实时字幕，需要自行搭建类似应用中的停顿检测和滚动重处理流程，并接受转写文本会随音频增长而被改写。

**标签**: `#speech-to-text`, `#open-weights`, `#cohere-transcribe`, `#model-release`, `#developer-tools`

---

<a id="item-tech-news-6"></a>
### [Claude Code v2.1.339 新增 Haiku 5.5 与账户切换提示](https://github.com/anthropics/claude-code/releases/tag/v2.1.339) ⭐️ 7.0/10

Claude Code v2.1.339 面向使用云端模型的开发者，在 /model 中为 Bedrock、Vertex 和 Foundry 增加 Haiku 5.5，并把 Remote Control、/background 和 /fork 引入 Code Mode。该版本会在会话切换到不同于开始时使用的账户或组织前弹出终端提示，提供退出、更改登录或在副本中继续，并可用 CLAUDE\_CODE\_DISABLE\_ACCOUNT\_DIALOG=1 关闭相关对话框。版本还警告：自动模式内置安全检查即将结束，直连 Anthropic 或经网关连接且未获得服务端替代检查的会话会看到提示；同时修复了工作树误删、混合 CRLF/LF 文件被整体重写、消息重复发送并重复计费等问题。

rss · Claude Code Releases · 12月7日 21:23

**「背景」** Claude Code 是 Anthropic 的终端编码代理，既可直接连接 Anthropic，也可通过 Bedrock、Vertex 和 Foundry 等云平台调用模型；用户在会话中用 \`/model\` 选择当前环境可用的模型。因此，这些云平台渠道的模型列表决定了用户能否在 Claude Code 中直接切换到 Haiku 5.5。

**「升级注意」** 升级后，Linux 和 macOS 的新预编译二进制要求栈上限至少 540 KB。Linux 用户若使用 \`vm.overcommit\_memory=2\`、部分低于 7 GB 的 \`ulimit -d\`，或以 x64 经 Rosetta 运行且启用缓存，可能无法启动，应在批量部署前验证环境。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Claude_%28AI%29">Claude (AI) - Wikipedia</a></li>

</ul>
</details>

**标签**: `#Claude Code`, `#AI coding agents`, `#model access`, `#developer tools`, `#release notes`

---

<a id="item-tech-news-7"></a>
### [Hugging Face Hub 推出后量子 SSH 支持](https://huggingface.co/blog/ssh-post-quantum) ⭐️ 6.0/10

Hugging Face 发布博文，介绍其 Hub 已支持后量子 SSH，即在与平台建立 SSH 连接时使用具备后量子安全性的密钥交换与加密方式，面向通过 SSH 访问 Hub 的开发者与开源基础设施用户。该文将这一改动定位为前瞻性的安全升级，但现有材料仅有博文标题与提要，未披露所采用的具体算法、协议版本、客户端兼容性要求或全面启用的时间表。因此目前尚不能确认这已是所有用户默认生效的完整能力，还是分阶段推进的部署，相关技术细节仍需以原文为准。

rss · Hugging Face Blog · 12月8日 00:00

**「背景」** SSH 向后量子迁移主要通过 OpenSSH 的混合密钥交换实现，例如 mlkem768x25519-sha256；OpenSSH 10.1 会对未启用后量子密钥交换的连接发出警告。GitHub 已于 2025 年 9 月为 SSH Git 访问启用 sntrup761x25519-sha512，表明代码托管平台已开始将这类混合密钥交换用于生产访问。

**「影响」** 对通过 SSH 访问 Hub 的开发者而言，客户端是否支持后量子密钥交换决定连接能否获得该保护：OpenSSH 自 9.0（2022 年）起默认启用后量子密钥交换，较旧或未启用的客户端需升级，并可用 \`ssh -v\` 查看 \`kex: algorithm\` 确认实际协商结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://imzye.com/DevSecOps/Post-Quantum-SSH-Key-Exchange/">Post - Quantum SSH : Enabling Quantum-Safe Key Exchange for Git...</a></li>
<li><a href="https://audiotale.net/articles/how-to-check-ssh-is-post-quantum-safe-openssh-ml-kem-the-10-1-warning-and-fixes">How to check SSH is post - quantum safe: OpenSSH ML-KEM, the...</a></li>
<li><a href="https://www.openssh.org/pq.html">OpenSSH : Post - Quantum Cryptography</a></li>
<li><a href="https://www.youtube.com/watch?v=mr-g11Nax9Y">GL.iNet Flint 2 and Beryl AX Already Use Post - Quantum SSH ...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#SSH`, `#Hugging Face`, `#security infrastructure`, `#open source`

---

<a id="item-tech-news-8"></a>
### [OpenAI 请求驳回枪击案诉讼，法官拒绝封存 ChatGPT 对话](https://techcrunch.com/2026/12/07/openai-moves-to-dismiss-school-shooting-lawsuits-after-judge-rejects-bid-to-seal-chatgpt-conversations/) ⭐️ 6.0/10

OpenAI 已请求法院驳回与 Tumbler Ridge 校园枪击案相关的诉讼，并否认承担法律责任。此举发生在联邦法官驳回其封存 ChatGPT 对话摘录请求的数天后。现有报道未披露 OpenAI 的具体法律论点，也未说明法院将何时裁决驳回动议。

rss · TechCrunch AI · 12月7日 15:47

**「背景」** 2026 年 4 月，已有七起诉讼代表 Tumbler Ridge 枪击案受害者家属提起，指控 OpenAI 未就枪手使用 ChatGPT 的情况向当局报告。不列颠哥伦比亚省此后也起诉 OpenAI，要求其为重建学校承担费用。

**「公开记录与应诉压力」** 法官驳回保密申请后，涉案的 ChatGPT 对话摘录可能被纳入公开法庭记录，这会让用户与聊天机器人的对话内容在诉讼中更难获得完整保密保护。据《卫报》报道，受害者方已提起 30 起新诉讼，原告除索赔外还要求更严格的安全保障措施，因此 OpenAI 在否认法律责任的同时，还必须应对这些诉讼请求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2026_Tumbler_Ridge_shooting">2026 Tumbler Ridge shooting - Wikipedia</a></li>
<li><a href="https://www.theguardian.com/technology/2026/apr/29/openai-tumbler-ridge-shooter-chatgpt-lawsuit">Families sue OpenAI over failure to report Canada... | The Guardian</a></li>
<li><a href="https://news.google.com/stories/CAAqNggKIjBDQklTSGpvSmMzUnZjbmt0TXpZd1NoRUtEd2lHcGUyQ0VoR0VUelF3YmdObm9pZ0FQAQ?hl=en-US&amp;gl=US&amp;ceid=US:en">British Columbia sues OpenAI over Tumbler Ridge mass shooting ...</a></li>
<li><a href="https://www.theguardian.com/world/2026/sep/02/openai-lawsuits-tumbler-ridge-mass-shooting">Tumbler Ridge mass shooting victims file 30 new lawsuits against...</a></li>
<li><a href="https://www.cnbctv18.com/world/canadian-mass-shooting-victims-families-sue-openai-ceo-sam-altman-in-us-court-chatgpt-ws-l-19896334.htm">Families of Canadian mass shooting victims sue OpenAI , CEO...</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#ChatGPT`, `#AI litigation`, `#privacy`, `#AI liability`

---

<a id="item-tech-news-9"></a>
### [Codex 推出 Capture 插件：录制并生成可分享视频演示](https://x.com/OpenAIDevs/status/2130036423755780118) ⭐️ 6.0/10

OpenAI Developers 宣布，Codex 新增 Capture 插件，可录制应用或项目的运行过程、剪辑素材，并生成可分享给评审者、队友或公开传播的视频演示。官方在 X 上将其定位为让“下一次 PR 自带视频走查”的工具，方便他人直接查看改动效果。该帖未说明插件的具体版本、可用平台、发布时间、价格或编辑能力限制，因此目前只能确认这是官方公布的插件功能，尚不能视为已广泛可用。

twitter · OpenAI Developers · 12月7日 20:27

**「背景」** Codex 是 OpenAI 面向开发者提供的 AI 编程工具，用于在代码库中生成和修改代码，其产出通常以 PR（拉取请求）的形式交给评审者审阅。传统的 PR 评审只呈现代码差异，评审者若要确认改动后的实际运行效果，往往需要把分支拉到本地启动项目。OpenAI Developers 此次正是针对这一环节推出 Capture 插件，让改动可以直接以视频形式呈现。

**「影响」** 对于需要评审代码改动的人，视频走查可补充 diff 之外的运行效果，降低仅凭代码判断行为的成本；但团队在依赖它之前应先确认自己的账户和环境是否已能使用该插件，因为公告未给出兼容性和开放范围。

**标签**: `#Codex`, `#OpenAI`, `#developer tools`, `#AI coding agents`, `#product announcement`

---

<a id="item-tech-news-10"></a>
### [LLM CLI 演示推理、OpenAI 端点与 Datasette 集成](https://simonwillison.net/2026/Dec/7/llm/) ⭐️ 5.0/10

在 Datasette Advent 系列第 7 天的视频中，Simon Willison 演示了 LLM CLI 两项今年已落地的功能，二者均来自 8 月发布的 LLM 0.32：推理支持会把模型的推理令牌以灰色文本输出到标准错误，同时记录日志并可通过 Python API 获取；\`llm openai endpoint\` 命令则可用一条命令对任意 OpenAI 兼容 API 端点执行提示，配合 \`uvx\` 甚至无需先安装 LLM。视频示例用本地 \`llama-server\` 上的 Qwen4-35B-A3B 和 \`--responses\` 参数描述一张鹈鹕照片。他还演示了当天为 \`datasette-llm\` 新增的界面，用于管理 LLM 中哪些模型可用于哪些用途。

rss · Simon Willison · 12月7日 23:57

**「背景」** LLM 是 Datasette 生态中的命令行工具和 Python 库，用来统一调用不同模型；2026 年 8 月发布的 0.32 版加入了 OpenAI Responses API 与推理 token 支持。正因如此，这期 Advent 视频演示的是已经落地的功能，而不是宣布新版本。

**「影响」** 对使用 LLM CLI 的开发者来说，\`llm openai endpoint\` 把对接本地 \`llama-server\` 或第三方 OpenAI 兼容服务简化为一条 \`uvx\` 命令；\`datasette-llm\` 的新界面则让在 Datasette 中按用途选择可用模型成为可配置操作。

**标签**: `#LLM CLI`, `#Datasette`, `#developer tools`, `#OpenAI API`, `#tutorial`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [北方之星拒绝金田提高至 259 亿美元的收购报价](https://www.investing.com/news/stock-market-news/australias-northern-star-rejects-revised-259-billion-gold-fields-takeover-bid-5071945) ⭐️ 7.0/10

澳大利亚金矿商北方之星（Northern Star）拒绝了金田（Gold Fields）提高后的收购报价，该报价对北方之星的估值为 259 亿美元。据路透社报道，这是金田修改后的新报价，但北方之星未予接受；报道未披露具体交易条款和拒绝理由。

rss · Investing.com Stock Market News · 12月8日 07:24

**「背景」** 这是南非金矿公司 Gold Fields 向澳大利亚最大金矿商 Northern Star 提出的第二份收购要约；Northern Star 表示，提高后的方案中现金部分仍不够有吸引力。

**「影响」** 对北星股东而言，拒绝修订后的现金加股票方案意味着继续持有这家澳大利亚最大金矿商的独立股权，而不是按要约退出；对金田而言，其整合西澳金矿资产的计划暂未获得目标公司支持。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-07/northern-star-rejects-sweetened-takeover-bid-from-gold-fields">Northern Star Rejects Latest Takeover Offer From Gold Fields</a></li>
<li><a href="https://ru.investing.com/news/stock-market-news/article-3496906">Northern Star отклонила предложение Gold Fields на $ 25 , 9 млрд...</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-07/northern-star-rejects-sweetened-takeover-bid-from-gold-fields">Northern Star Rejects Latest Takeover Offer From Gold Fields</a></li>
<li><a href="https://www.theage.com.au/business/companies/giant-gold-miner-eager-to-keep-38b-australian-mega-deal-alive-20261001-p611ol.html">Northern Star Resources takeover bid : Gold Fields chief executive...</a></li>

</ul>
</details>

**标签**: `#M&amp;A`, `#Gold mining`, `#Takeover bid`, `#Northern Star`, `#Gold Fields`

---

<a id="item-finance-news-2"></a>
### [《纽约时报》据报起诉 Grok 开发方，索赔数十亿美元](https://www.investing.com/news/stock-market-news/nyt-sues-spacexsi-over-grok-seeks-billions-for-alleged-copyright-infringement-5072658) ⭐️ 7.0/10

据 Investing.com 报道，《纽约时报》已起诉开发 Grok 的 AI 公司，指控其侵犯版权并寻求数十亿美元赔偿。报道仅提供标题级信息，未披露受理法院、确切索赔金额或被告回应，被告名称在标题中显示为“SpaceXSI”，尚无法确认。

rss · Investing.com Stock Market News · 12月8日 07:05

**「背景」** 被列为被告的是马斯克旗下开发 Grok 的 AI 公司（报道中写作“SpaceXSI”）；《纽约时报》称 Grok 会“逐字复述”其报道，并把原本流向该报网站的流量引向 Grok，而 AI 训练中使用受版权保护内容正是此类纠纷的核心。

<details><summary>参考链接</summary>
<ul>
<li>New York Times sues Musk&#x27;s SpaceXSI for copyright infringement over AI training | Reuters</li>
<li>New York Times sues Elon Musk’s AI company for copyright infringement | SpaceX | The Guardian</li>

</ul>
</details>

**标签**: `#AI copyright`, `#litigation`, `#Grok/xAI`, `#New York Times`, `#media`

---

<a id="item-finance-news-3"></a>
### [英美烟草预计 2027 年增长持平，回购提高至 15 亿英镑](https://www.investing.com/news/stock-market-news/bat-sees-2027-growth-in-line-with-2026-raises-buyback-to-15-bln-5072714) ⭐️ 6.0/10

英美烟草公司（BAT）预计 2027 年增长将与 2026 年持平，并将股票回购规模提高至 15 亿英镑。

rss · Investing.com Stock Market News · 12月8日 07:42

**「背景」** 英美烟草（British American Tobacco）是一家烟草集团；股票回购指公司用现金买回自家股票，从而减少流通在外的股份数量。公司给出的“指引”是管理层对未来的业绩预测，并非已实现的结果。

**标签**: `#British American Tobacco`, `#share buyback`, `#guidance`, `#2027 outlook`, `#capital return`

---

<a id="item-finance-news-4"></a>
### [巴基斯坦发行首只海外卢比债券，票面利率 12.5%](https://www.investing.com/news/stock-market-news/pakistan-launches-first-overseas-rupee-bond-with-125-coupon-93CH-5072685) ⭐️ 6.0/10

据 Investing.com 报道，巴基斯坦推出首只海外卢比计价债券，票面利率（债券承诺支付的利率）为 12.5%。

rss · Investing.com Stock Market News · 12月8日 07:21

**「背景」** 所谓“海外卢比债”，是指以巴基斯坦卢比计价、但以美元结算的债券；巴基斯坦计划通过首次发行这类主权债吸引外国投资者并充实外汇储备，此次发行期限为三年。

**「影响」** 据巴基斯坦财政部消息，此次发行从国际投资者处筹集了 1300 亿巴基斯坦卢比，在为本国政府开辟新的境外融资渠道的同时，也让债券持有人直接承担卢比汇率波动的风险。

<details><summary>参考链接</summary>
<ul>
<li>Pakistan plans its first rupee-denominated, dollar-settled ...</li>
<li>Bonds | Latest News | IFR</li>
<li>Pakistan has raised PKR 130 billion from international investors, in ...</li>

</ul>
</details>

**标签**: `#Pakistan`, `#sovereign debt`, `#rupee bond`, `#emerging markets`, `#financing`

---
