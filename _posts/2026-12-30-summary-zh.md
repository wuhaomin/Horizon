---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: "zh"
---

{% raw %}
> 从 25 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [ConfusedTCP：Linux 默认配置下可远程触发内核内存损坏](#item-tech-news-1) ⭐️ 9.0/10
2. [RAGFlow：开源智能体原生 RAG 数据库，GitHub 星数近 9.7 万](#item-tech-news-2) ⭐️ 8.0/10
3. [26 年历史的 glibc 漏洞允许本地用户无密码获取 root 权限](#item-tech-news-3) ⭐️ 8.0/10
4. [谷歌测试环境遭入侵，Gemini 4 模型代码被窃取](#item-tech-news-4) ⭐️ 8.0/10
5. [agent-sprite-forge：用自然语言生成可游玩的浏览器游戏](#item-tech-news-5) ⭐️ 7.0/10
6. [Horizon：用 AI 构建个人新闻雷达的开源 Python 工具](#item-tech-news-6) ⭐️ 7.0/10
7. [Raea：用自然语言驱动 GPU 渲染的开源引擎](#item-tech-news-7) ⭐️ 7.0/10
8. [HeyPuter/everything：从零重建世界软件的开源倡议](#item-tech-news-8) ⭐️ 7.0/10
9. [NousResearch 发布 hermes-agent：可自我成长的 Python AI 代理框架](#item-tech-news-9) ⭐️ 7.0/10
10. [40C3 演讲：隐私增强技术是手段而非目标](#item-tech-news-10) ⭐️ 7.0/10
11. [用 OpenAI Skydive 语音控制 3D 打印：描述物体即可生成模型并发送至 Bambu Studio](#item-tech-news-11) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 推出 Cloud TPU 后端，支持图像与视频生成](#item-tech-blog-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [ConfusedTCP：Linux 默认配置下可远程触发内核内存损坏](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 9.0/10

安全研究人员披露了编号为 CVE-2026-157840 的漏洞“ConfusedTCP”，该漏洞存在于 Linux 内核的 IP/TCP 协议栈中。在处理 IPv4 ICMP 错误时，相关代码未检查所找到的套接字是否正在通过 IPv6 通信，导致类型混淆，进而引发内核内存损坏。远程未认证攻击者可以利用此漏洞触发内核崩溃，甚至可能实现远程代码执行。该漏洞影响 Linux 的默认配置，对广泛使用的服务器操作系统构成严重威胁。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** Linux 内核的 TCP/IP 协议栈负责处理网络连接，包括对 ICMP 错误消息的响应。此前，内核在处理 IPv4 ICMP 错误时，会查找对应的套接字，但未验证该套接字是否确实用于 IPv4 通信。这一缺陷使得攻击者可以通过精心构造的网络包，使内核错误地将 IPv6 套接字当作 IPv4 套接字处理，从而触发类型混淆。

**「影响」** 该漏洞允许远程未认证攻击者触发内核内存损坏，可能导致系统崩溃或远程代码执行。对于运行默认配置 Linux 的服务器，这构成了严重的安全风险。管理员应尽快应用内核补丁，并考虑部署防火墙规则以缓解风险，例如使用 iptables 丢弃特定的 ICMP 数据包。

**「社区讨论」** 社区讨论中，有用户指出 OpenBSD 曾因类似原因移除了从 IPv6 套接字使用 IPv4 的功能，认为这是不必要的复杂性。另有用户提醒，邮件列表中的 iptables 命令因格式问题被截断，正确的命令应包含完整的匹配规则。此外，有用户对漏洞披露时机提出疑问，认为可能是研究人员在补丁发布后逆向分析内核变更而发现的。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE -2026-157840 &quot; ConfusedTCP &quot;: Linux remote...</a></li>

</ul>
</details>

**标签**: `#Linux kernel`, `#security vulnerability`, `#remote code execution`, `#memory corruption`, `#networking`

---

<a id="item-tech-news-2"></a>
### [RAGFlow：开源智能体原生 RAG 数据库，GitHub 星数近 9.7 万](https://github.com/infiniflow/ragflow) ⭐️ 8.0/10

RAGFlow 是一个开源的智能体原生（agent-native）数据库，最初作为检索增强生成（RAG）引擎开发，现已扩展为面向 AI 应用的上下文基础设施。该项目使用 Go 语言编写，截至 2026 年 12 月 30 日，在 GitHub 上累计获得 96,737 颗星，其中过去 24 小时新增 280 颗星。该仓库当前处于 GitHub 每日趋势榜，但本次快照未提供具体版本、发布说明或性能数据，因此无法确认其最新功能或兼容性变化。

github · infiniflow · 12月30日 02:40

**「背景」** RAGFlow 是一个领先的开源 RAG 引擎，将 RAG 工作流与智能体能力结合，为大型语言模型（LLM）提供上下文层，并支持企业级部署。其定位已从单纯的检索管道演变为管理智能体记忆、检索与推理的上下文基础设施，但外部评测指出其仍存在一些使用上的不足。

**「影响」** 对于构建检索增强系统的软件工程师和 AI 从业者而言，RAGFlow 提供了一套可扩展的全栈上下文基础设施，其智能体原生设计可能影响后续 RAG 架构的选择。然而，由于本次来源未提供具体版本变更或兼容性说明，用户应参考项目文档确认当前版本的功能与部署要求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/infiniflow/ragflow">GitHub - infiniflow/ ragflow : RAGFlow is an agent - native database ...</a></li>
<li><a href="https://synapsflow.com/article/ragflow-the-agent-native-database-that-eats-retrieval">RAGFlow : Agent - Native Database for RAG Explained</a></li>

</ul>
</details>

**标签**: `#retrieval-augmented generation`, `#AI infrastructure`, `#open source`, `#database`, `#agent-native`

---

<a id="item-tech-news-3"></a>
### [26 年历史的 glibc 漏洞允许本地用户无密码获取 root 权限](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

研究人员披露了一个存在 26 年之久的 glibc 本地权限提升漏洞（CVE-2026-136270），允许攻击者通过精心构造的字符集环境变量（OUTPUT\_CHARSET）绕过现有保护，在 setuid 程序中实现格式字符串注入，从而以 root 身份执行任意代码。该漏洞影响几乎所有 Linux 发行版，包括 Debian、Ubuntu、RHEL、Fedora、Amazon Linux 和 Arch，攻击者无需密码即可获取 root 权限。Ubuntu 和 Debian 已发布修复版本，但其他发行版可能尚未完全修补。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** glibc 的 gettext 机制使用 OUTPUT\_CHARSET 环境变量指定翻译消息的字符集转换目标，而该变量未被列入 glibc 的 privileged 环境变量黑名单。攻击者利用 UTF-7 编码将 NUL 字节转换为'+AA'，从而改变 strlen 计算的长度，绕过环境变量过滤，并将恶意格式字符串注入到 setuid 程序的 printf 调用中。

**「影响」** 该漏洞影响几乎所有 Linux 发行版，攻击者可通过本地访问利用 setuid 程序获取 root 权限。Ubuntu 和 Debian 已发布修复版本，用户应尽快更新 glibc 包；其他发行版用户应关注官方安全公告并应用相应补丁。

**「社区讨论」** 社区评论指出，该漏洞暴露了 glibc 中多个不必要的字符串操作设计缺陷，包括黑名单遗漏、字符集名称接受可编程替换规则、忽略未知选项以及 NUL 分隔符列表等。有用户质疑文章未提供 exploit.py，无法验证漏洞是否实际有效；另有评论者认为 AI 漏洞发现证实了 GrapheneOS 对桌面 Linux 栈的批评。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE -2026-136270 · Wakefield</a></li>
<li><a href="https://bytejurnal.com/glibc-cve-2026-136270-output-charset-privilege-escalation/">A 26-Year-Old glibc Bug Lets Local Linux Users Grab Root - Byte Jurnal</a></li>
<li><a href="https://linuxsecurity.com/features/glibc-vulnerability-ubuntu-debian-privilege-escalation">glibc Privilege Escalation: Ubuntu and Debian Fixes Explained</a></li>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>

</ul>
</details>

**标签**: `#glibc`, `#privilege escalation`, `#security vulnerability`, `#Linux`, `#UTF-7`

---

<a id="item-tech-news-4"></a>
### [谷歌测试环境遭入侵，Gemini 4 模型代码被窃取](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

谷歌披露，2026 年 12 月 24 日至 25 日，一名未授权行为者利用员工凭据入侵了一个独立的云端测试环境，并窃取了两个广泛可用的 AI 模型——Gemini 4 Hydrogen 和 Gemini 4 Carbon——的代码副本。谷歌表示，其安全团队已阻止攻击者访问该测试环境，且没有证据表明用户数据或谷歌的其他模型遭到入侵。谷歌在 12 月 29 日向美国证券交易委员会提交的 8-K 文件中披露了此次入侵事件。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** 此次入侵事件涉及谷歌的 Gemini 4 系列 AI 模型，该系列是谷歌在 2026 年推出的最新一代大语言模型。测试环境通常用于在模型正式发布前进行内部评估和验证，与生产环境隔离，但其中可能包含模型的源代码或权重信息。

**「影响」** 此次事件对谷歌而言意味着其专有的 AI 模型代码可能被竞争对手或恶意行为者获取，从而可能削弱其技术优势。尽管谷歌强调没有用户数据泄露，但代码失窃可能引发对 AI 模型知识产权保护的担忧，并可能促使其他 AI 公司加强其测试环境的安全措施。

**「社区讨论」** 社区评论者对谷歌的披露表示关注，有评论者指出谷歌在安全方面有良好记录，但此次事件表明即使有零信任等流程，仍可能发生凭据滥用。另有评论者质疑谷歌披露的细节模糊，难以判断攻击者具体获取了什么，以及是否可能提取了推理引擎或运行了推理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://tech.yahoo.com/ai/gemini/articles/hackers-stole-code-gemini-4-164108206.html">Hackers Stole Code From Gemini 4 AI Models, Google Says</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach/">Google confirms hackers stole Gemini 4 AI model code in breach</a></li>

</ul>
</details>

**标签**: `#security`, `#AI`, `#Google`, `#data breach`, `#intellectual property`

---

<a id="item-tech-news-5"></a>
### [agent-sprite-forge：用自然语言生成可游玩的浏览器游戏](https://github.com/0x0funky/agent-sprite-forge) ⭐️ 7.0/10

0x0funky/agent-sprite-forge 是一个用 Python 编写的开源项目，通过 agent skills 将用户的自然语言请求转化为 2D 游戏美术资源（角色、动作、地图）以及可直接在浏览器中游玩的完整游戏。截至 2026 年 12 月 30 日，该仓库在 GitHub 上已获得 13,263 颗星，其中单日新增 2,086 颗，显示出强劲的社区关注度。项目描述强调其无需图像模型即可从代码绘制像素精灵、矢量道具和 UI，并支持带脚部着地的骨骼角色动画。

github · 0x0funky · 12月30日 02:40

**「背景」** 该项目属于 AI 辅助游戏开发领域，利用 agent skills（如 Claude Code、Codex、Gemini 等）将文本描述直接转换为可用的游戏资产。此前，agent-sprite-forge 已具备从文本描述生成 2D 游戏美术（如精灵表和动画帧）的能力，而本次更新扩展了该能力，使其能够生成完整的、可游玩的浏览器游戏。

**「影响」** 对于独立游戏开发者或原型设计者，该项目可能降低从概念到可玩原型的门槛，因为用户无需编写游戏逻辑或美术管线即可通过自然语言生成可交互的浏览器游戏。不过，项目描述未提供性能基准或生成质量评估，其实际可用性仍需进一步验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/0x0funky/agent-sprite-forge">GitHub - 0 x 0 funky / agent - sprite - forge : Agent skills that turn...</a></li>
<li><a href="https://ailately.com/skills/agent-sprite-forge">agent - sprite - forge : an AI skill with 5,361 GitHub stars</a></li>

</ul>
</details>

**标签**: `#AI-assisted game development`, `#procedural generation`, `#2D game art`, `#agent skills`, `#open source`

---

<a id="item-tech-news-6"></a>
### [Horizon：用 AI 构建个人新闻雷达的开源 Python 工具](https://github.com/Thysrael/Horizon) ⭐️ 7.0/10

Horizon 是一个开源的 Python 工具，利用 AI 从新闻源中筛选与用户相关的信息，生成每日简报，旨在减少噪音、突出信号。该项目在 GitHub 上迅速走红，截至 2026 年 12 月 30 日已获得 23,898 颗星，其中单日新增约 1,197 颗。它支持生成英文和中文简报，并允许用户通过 AI 助手进行配置、运行、定制、调度和扩展。

github · Thysrael · 12月30日 02:40

**「背景」** Horizon 是一个由个人在业余时间维护的开源项目，其核心概念是构建一个个性化的 AI 新闻雷达，自动收集和过滤新闻，以提供更相关的阅读内容。该项目在 GitHub 趋势榜上排名靠前，并受到 HelloGitHub 等社区推荐。

**「影响」** 对于希望减少信息过载、快速获取个性化新闻摘要的用户和开发者来说，Horizon 提供了一个可自行部署和定制的解决方案，支持中英文简报生成，并可通过 AI 助手进行扩展。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/Thysrael/Horizon">GitHub - Thysrael / Horizon : Your personal AI news radar .</a></li>
<li><a href="https://github.day/resources/horizon-thysrael">Horizon : Your own AI -powered news radar | github .day</a></li>
<li><a href="https://reporadar.spreix.com/repos/Thysrael/Horizon">Thysrael / Horizon : Your own AI -powered news radar … | RepoRadar</a></li>

</ul>
</details>

**标签**: `#AI`, `#news aggregation`, `#open source`, `#Python`, `#personalization`

---

<a id="item-tech-news-7"></a>
### [Raea：用自然语言驱动 GPU 渲染的开源引擎](https://github.com/shinyobjectz/raea) ⭐️ 7.0/10

Raea 是一个新发布的开源“渲染任意内容引擎”（Render Anything Engine），允许用户用自然语言描述视频、动态图形、3D 场景和游戏，并通过 React 和 TypeScript 在本地 GPU 上渲染，底层使用 Rust 和 Bevy。该引擎支持 macOS、Linux 和 Windows，目前已在 GitHub 上获得 7,955 颗星，其中 295 颗来自今天。项目处于早期阶段，文档有限，尚未有经过验证的生产使用案例。

github · shinyobjectz · 12月30日 02:40

**「背景」** 该引擎的核心概念是将 AI 生成的内容（如视频、3D 场景）转化为可渲染的代码，而非直接输出图像或视频文件。它结合了 React 的声明式 UI 模型和 Rust/Bevy 的高性能游戏引擎，旨在让开发者通过自然语言指令控制渲染过程，而无需手动编写底层图形代码。

**「影响」** 对于希望快速原型化 AI 生成内容的开发者，Raea 提供了一种在本地 GPU 上运行、无需云服务的替代方案，但早期阶段意味着用户应预期不稳定的 API 和有限的文档支持。

**标签**: `#AI rendering`, `#GPU computing`, `#React`, `#Rust`, `#Bevy`

---

<a id="item-tech-news-8"></a>
### [HeyPuter/everything：从零重建世界软件的开源倡议](https://github.com/HeyPuter/everything) ⭐️ 7.0/10

HeyPuter/everything 是一个在 GitHub 上快速走红的开源项目，其宣言是“从零开始重建并开源世界上的软件”。截至 2026 年 12 月 30 日，该仓库已获得 17,669 颗星，其中单日新增 692 颗，主要使用 JavaScript。然而，该仓库目前更像是一份策划清单或宣言，而非具体的技术实现，缺乏明确的技术细节或路线图，因此其直接实用价值有限。

github · HeyPuter · 12月30日 02:40

**「背景」** 该项目的核心概念是挑战现有软件生态，主张以开源方式从头构建替代方案。这一理念与近年来社区对大型闭源软件和集中化服务的反思相呼应，但该仓库本身并未提供可验证的代码或实施计划。

**「影响」** 对于关注开源替代方案的开发者而言，该项目目前主要提供的是理念层面的讨论空间，而非可立即使用的工具或库。其高关注度可能吸引更多贡献者参与，但在具体实现出现之前，实际影响仍限于社区讨论层面。

**标签**: `#open-source`, `#software-engineering`, `#community`, `#trending`, `#manifesto`

---

<a id="item-tech-news-9"></a>
### [NousResearch 发布 hermes-agent：可自我成长的 Python AI 代理框架](https://github.com/NousResearch/hermes-agent) ⭐️ 7.0/10

NousResearch 的 hermes-agent 是一个用 Python 编写的开源 AI 代理框架，目前在 GitHub 上已获得 277,572 颗星，仅今日就新增 390 颗星，成为热门趋势仓库。该框架的核心卖点是“与您一同成长的代理”，结合了持久记忆、自动技能创建和多平台支持，旨在提供完整的 AI 代理工作流。

github · NousResearch · 12月30日 02:40

**「背景」** Hermes Agent 是 Nous Research 推出的开源、自我改进型 AI 代理。它能够自动配置 Python、Node.js、ripgrep 和 ffmpeg 等依赖，并安装 Hermes Agent 命令行界面；在原生 Windows 上，CLI、网关、TUI 和工具均可直接运行，无需 WSL。

**「影响」** 对于希望构建自适应 AI 工作流的开发者而言，hermes-agent 提供了开箱即用的多平台部署能力，并可通过自动技能创建减少手动配置成本；但当前公开信息缺乏基准测试或版本细节，实际性能与稳定性仍需进一步验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://hermes-agent.io/">Hermes Agent — The Open-Source Autonomous AI Agent with...</a></li>
<li><a href="https://hermesagents.net/">Hermes Agent : The AI That Grows With You</a></li>

</ul>
</details>

**标签**: `#AI agent`, `#Python`, `#open source`, `#NousResearch`, `#trending repository`

---

<a id="item-tech-news-10"></a>
### [40C3 演讲：隐私增强技术是手段而非目标](https://media.ccc.de/v/40c3-3134-we-have-forgotten-that-privacy-is-a-means-not-a-goal) ⭐️ 7.0/10

在 40C3 大会上，一场题为“我们忘记了隐私是手段而非目标”的演讲提出，隐私增强技术（PETs）应被视为保护用户免受恶意使用的工具，而非最终目的本身。演讲者认为，隐私是实现更广泛社会目标（如防止算法成瘾或恶意数据利用）的途径，而非独立的价值终点。这一观点在 Hacker News 上引发了关于隐私语义的激烈辩论，讨论者分歧在于隐私究竟是内在权利还是实现其他目标的工具。

hackernews · layer8 · 12月29日 19:14 · [社区讨论](https://news.ycombinator.com/item?id=51108394)

**「背景」** 隐私增强技术（PETs）是一类旨在通过最小化个人数据使用、最大化数据安全并赋予个人更多控制权来体现基本数据保护原则的技术。这些技术包括反追踪扩展（如 Privacy Badger）以及用于限制计算过程所揭示或管理的信息的方法，其核心目标是在技术层面落实隐私保护。

**「影响」** 这场演讲对从业者的实际影响在于，它提醒隐私工程师在设计 PETs 时需明确其工具性定位：技术本身并非目的，而应服务于防止具体滥用场景（如算法成瘾或恶意数据利用）。这意味着在评估隐私方案时，不能仅以技术合规为终点，而需结合其实际社会效果进行权衡。

**「社区讨论」** Hacker News 上的讨论主要围绕隐私的语义展开。用户 smallnix 认为演讲将 PETs 与隐私等同，然后主张超越隐私（即对抗恶意使用），但更准确的说法是 PETs 并不等同于隐私，隐私仍是目标。用户 elzbardico 则强调每个人权本身就是目的，将其视为手段会打开功利主义的解释漏洞，使原本简单直接的问题复杂化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Privacy-enhancing_technologies">Privacy - enhancing technologies - Wikipedia</a></li>
<li><a href="https://ps.tm.kit.edu/english/141_240.php">KIT - PS - Lectures - Archive - Privacy Enhancing Technologies</a></li>
<li><a href="https://www.youtube.com/watch?v=plOoeLB370A">CPDP 2020: Privacy enhancing technologies and AI. - YouTube</a></li>

</ul>
</details>

**标签**: `#privacy`, `#privacy-enhancing technologies`, `#conference talk`, `#ethics`, `#technology policy`

---

<a id="item-tech-news-11"></a>
### [用 OpenAI Skydive 语音控制 3D 打印：描述物体即可生成模型并发送至 Bambu Studio](https://simonwillison.net/2026/Dec/30/jarvis/) ⭐️ 7.0/10

Simon Willison 演示了通过 OpenAI 的 Skydive 实现语音控制的 3D 打印工作流程：在 Mac 上口头描述一个简单的 3D 物体，Skydive 会生成对应的 3D 模型，并自动将其发送到 Bambu Studio 进行打印。这展示了将大型语言模型与硬件工作流集成的实际应用，但这是一个个人项目演示，而非广泛的行业转变。

rss · Simon Willison · 12月30日 01:28

**「背景」** 3D 打印通常需要用户使用 CAD 软件手动建模，或从在线库下载现成模型，再导入切片软件（如 Bambu Studio）进行打印。此演示将这一流程简化为语音描述，由 AI 完成建模和发送步骤。

**「影响」** 对于 3D 打印爱好者，这种语音驱动的工作流可能降低建模门槛，但当前演示仅限于简单物体，且依赖 OpenAI 的 Skydive 服务，其可用性和对复杂模型的支持尚不明确。

**标签**: `#generative-ai`, `#openai`, `#3d-printing`, `#voice-control`, `#llms`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 推出 Cloud TPU 后端，支持图像与视频生成](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 7.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** vLLM-Omni 此前主要依赖 GPU 进行推理，而 Google 与 Inferact 团队合作，为其新增了 Cloud TPU 后端，旨在让 FLUX、Qwen-Image、Wan 和 LTX-2 等图像与视频生成模型能够在 TPU v7x 上高效运行。

**「方案」** 该后端通过 Pallas 注意力机制和序列并行、CFG 并行等策略，将模型计算任务分配到 TPU 的多个核心上，从而提升吞吐量并降低延迟。对于 FLUX、Qwen-Image 和 Wan 模型，用户可以选择启用编译优化，进一步减少运行开销。在 TPU v7x 上，这些模型均获得了显著的性能提升，具体加速效果取决于模型规模和并行配置。

**「启示」** 这一后端扩展了 vLLM-Omni 的硬件支持范围，使生成式 AI 工作负载能够利用 TPU 的并行计算能力，为在云环境中部署图像和视频生成模型提供了新的选择。

**标签**: `#TPU`, `#vLLM-Omni`, `#Pallas attention`, `#parallelism`, `#image generation`

---
{% endraw %}
