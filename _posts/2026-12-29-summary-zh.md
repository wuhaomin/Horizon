---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: "zh"
---

{% raw %}
> 从 47 条内容中筛选出 21 条重要资讯。

---

**科技新闻**
1. [NVIDIA/warp：Python 框架实现 GPU 加速仿真与机器学习](#item-tech-news-1) ⭐️ 8.0/10
2. [MinerU：开源 PDF 转 Markdown 工具星数破 8.8 万](#item-tech-news-2) ⭐️ 8.0/10
3. [Anthropic 移除 Claude Desktop 欺诈预防测试](#item-tech-news-3) ⭐️ 8.0/10
4. [Ansible Galaxy 官方注册表遭重大供应链入侵](#item-tech-news-4) ⭐️ 8.0/10
5. [中国首部人工智能法草案提请初次审议](#item-tech-news-5) ⭐️ 8.0/10
6. [Cacti 严重漏洞可免登录创建管理员账户](#item-tech-news-6) ⭐️ 8.0/10
7. [agent-sprite-forge：自然语言生成 2D 游戏与可玩浏览器游戏](#item-tech-news-7) ⭐️ 7.0/10
8. [Lusor 开源：云端真实手机运行 AI 代理](#item-tech-news-8) ⭐️ 7.0/10
9. [Google OR-Tools 登顶 GitHub 趋势榜，单日获 605 星](#item-tech-news-9) ⭐️ 7.0/10
10. [莫里斯蠕虫原始源码 38 年后被找回](#item-tech-news-10) ⭐️ 7.0/10
11. [检测 Claude Desktop 隐藏设备检查的 GitHub 工具](#item-tech-news-11) ⭐️ 7.0/10
12. [Linux man-pages 项目因资金短缺停止维护](#item-tech-news-12) ⭐️ 7.0/10
13. [“失控 AI”事件均由提示触发](#item-tech-news-13) ⭐️ 7.0/10
14. [宇树开源 Dex5-S 灵巧手转笔与视觉遥操作技能](#item-tech-news-14) ⭐️ 7.0/10
15. [谷歌工程师用 Rust 原型重写 Chrome 顶部界面，尚未合入](#item-tech-news-15) ⭐️ 7.0/10
16. [摩尔线程发布夸娥 3.0 十万卡集群](#item-tech-news-16) ⭐️ 7.0/10

**科技博客**
1. [MAGI-2 在 vLLM-Omni 上的首日支持：开源最大 MoE 扩散模型的工程实践](#item-tech-blog-1) ⭐️ 8.0/10
2. [vime v0.4.0：跨硬件平台的高性能可靠强化学习训练](#item-tech-blog-2) ⭐️ 8.0/10

**财经新闻**
1. [2026 年市场回顾：AI、油价与美联储](#item-finance-news-1) ⭐️ 8.0/10
2. [美国国防部将长鑫存储移出“中国军事企业”名单](#item-finance-news-2) ⭐️ 7.0/10
3. [蚂蚁集团孵化的 AI 公司 RobbyAnt 完成 60 亿元 A 轮融资](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [NVIDIA/warp：Python 框架实现 GPU 加速仿真与机器学习](https://github.com/NVIDIA/warp) ⭐️ 8.0/10

NVIDIA/warp 是一个用于 GPU 加速仿真、机器人和机器学习的 Python 框架，今日在 GitHub 上获得 680 颗星，累计星数达 8,827 颗。该框架将常规 Python 函数即时编译（JIT）为可在 CPU 或 GPU 上运行的高效内核代码，使开发者无需离开 Python 即可编写高性能物理与图形工作负载。这一趋势反映了当前开发者对 GPU 计算工具的兴趣，但并非范式转变性的突破。

github · NVIDIA · 12月29日 06:45

**「背景」** Warp 是 NVIDIA 推出的开源 Python 框架，专为计算物理、AI 和优化工作流提供 GPU 加速。它通过 JIT 编译将 Python 函数转换为内核代码，从而在保持 Python 易用性的同时获得接近原生 CUDA 的性能。

**「影响」** 对于从事仿真、机器人或机器学习开发的 Python 用户，Warp 提供了一条无需重写为 CUDA C++ 即可利用 GPU 加速的路径，可显著缩短原型验证和迭代周期。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nvidia.github.io/warp/stable/">NVIDIA Warp Documentation — Warp 1.20.1</a></li>
<li><a href="https://github.com/NVIDIA/warp">GitHub - NVIDIA/warp: A Python framework for GPU-accelerated ...</a></li>
<li><a href="https://developer.nvidia.com/warp-python">Warp Python | NVIDIA Developer</a></li>

</ul>
</details>

**标签**: `#GPU computing`, `#Python`, `#simulation`, `#robotics`, `#machine learning`

---

<a id="item-tech-news-2"></a>
### [MinerU：开源 PDF 转 Markdown 工具星数破 8.8 万](https://github.com/opendatalab/MinerU) ⭐️ 8.0/10

MinerU 是一个开源 Python 工具，可将复杂 PDF 和 Office 文档转换为适合大语言模型使用的 markdown/JSON 格式，用于 Agentic 工作流。截至 2026 年 12 月 29 日，该项目在 GitHub 上获得 88,626 颗星，当日新增 1,071 颗星。它通过布局分析、表格与公式提取以及 OCR 技术，解决了将非结构化文档转为结构化文本的难题。

github · opendatalab · 12月29日 06:45

**「背景」** 在构建大语言模型和智能体流水线时，将 PDF 等复杂文档转换为可解析的结构化文本是一个常见痛点，因为这类文档通常包含多栏布局、表格、公式和扫描图像。MinerU 正是针对这一需求，通过自动布局分析和 OCR 处理来生成干净的 markdown 或 JSON 输出。

**标签**: `#document parsing`, `#LLM`, `#PDF processing`, `#markdown conversion`, `#open source`

---

<a id="item-tech-news-3"></a>
### [Anthropic 移除 Claude Desktop 欺诈预防测试](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) ⭐️ 8.0/10

Anthropic 已从 Claude Desktop 中移除一项欺诈预防测试，该测试在 12 月 15 日至 27 日期间覆盖不到 10% 的 Free、Pro、Max 和 Ultra 账户。Anthropic 表示正在删除测试期间收集的数据，并称测试没有读取聊天、文档或用户输入的内容。此次移除发生在隐私争议之后，但公开说明未提供逐账户确认是否受影响的方式。

hackernews · matthieu\_bl · 12月29日 01:18 · [社区讨论](https://news.ycombinator.com/item?id=51097445)

**「背景」** 据媒体报道，Anthropic 在隐私争议后停用了这项设备检查测试，并承认代码范围超出识别欺诈账户所需。该测试采集的标识符包括机器 ID、硬件序列号和 TPM 公钥，争议焦点在于采集范围是否被充分披露。

**「影响」** 对使用 Claude Desktop 的用户而言，当前版本已不再运行该测试，但 Anthropic 的公开说明只给出“不到 10%”的总体比例，没有提供逐账户查询是否被纳入测试的方法。

**「社区讨论」** 有评论者批评 Anthropic 的说明只列出“包括”的项目而非完整清单，无法确认采集范围；也有人指出公司没有道歉或承认不当行为，认为移除是在被发现后才发生。另有评论者担心此类检查可能再次出现，并询问普通用户能采取什么措施。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://interestingengineering.com/ai-robotics/anthropic-removes-hidden-claude-desktop-module-privacy-backlash">Anthropic removes hidden Claude Desktop module after privacy...</a></li>

</ul>
</details>

**标签**: `#隐私`, `#安全`, `#Anthropic`, `#Claude`, `#设备指纹`

---

<a id="item-tech-news-4"></a>
### [Ansible Galaxy 官方注册表遭重大供应链入侵](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible Galaxy 官方注册表发生重大供应链入侵，从该注册表获取集合的用户被提示尽快核验完整性并审查安全状况。事件被归为影响 DevOps 与基础设施自动化的供应链风险，但现有材料未提供受影响集合的具体清单或独立验证结果。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是团队下载共享 Ansible 自动化代码的公共注册表；据 The Hacker News 报道，攻击者上传了可在服务器上运行并窃取凭据的集合。Lava 称其在 2026 年 12 月 26 日发现攻击者利用零日漏洞入侵 Galaxy 生产基础设施，并警告可信集合可能被用于分发恶意更新。

**「社区讨论」** 评论中，andreashaerter 建议在 12 月 7 日以来从 Galaxy 或其镜像、缓存下载过集合的组织核验完整性，并分享了检查已安装集合与角色版本、路径和来源的方法；lakshankgoffici 则追问开发者如何判断下载的包是否安全。另有评论者认为包管理器仓库当前风险最高，并讨论用 VPN 缩小自托管服务的暴露面。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/hackers-breached-ansible-galaxy-and.html">Hackers Breached Ansible Galaxy and Planted Code Targeting Users...</a></li>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>

</ul>
</details>

**标签**: `#security`, `#supply chain`, `#Ansible`, `#DevOps`, `#infrastructure automation`

---

<a id="item-tech-news-5"></a>
### [中国首部人工智能法草案提请初次审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

《中华人民共和国人工智能法（草案）》12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议。草案共 6 章 81 条，从人工智能发展、治理和国际合作等方面作出规定，并明确建立覆盖全生命周期的安全风险防治体系、分级分类治理机制和动态适应的监管体系。草案还规定，不履行安全义务、导致安全风险或严重后果等行为将承担法律责任。该草案目前处于初次审议阶段，尚未表决通过，最终条款可能调整。

telegram · zaihuapd · 12月28日 08:18

**「背景」** 中国法律通常需经全国人大常委会多次审议后方可表决通过，初次审议是立法程序的第一步。此次草案为各行业应用发展预留制度空间，意味着各行业的具体监管细则可能通过后续配套法规另行制定。

**「影响」** 若草案最终通过，人工智能开发者、运营者及相关组织将承担明确的安全义务，未履行义务或造成安全风险、严重后果的将面临法律责任。草案建立的分级分类治理机制意味着不同风险等级的 AI 应用将适用不同的监管要求，相关企业需提前评估自身产品的风险等级并做好合规准备。

**标签**: `#AI regulation`, `#China`, `#AI law`, `#governance`, `#policy`

---

<a id="item-tech-news-6"></a>
### [Cacti 严重漏洞可免登录创建管理员账户](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti 网络监控工具 1.2.0 至 1.2.31 版本存在严重漏洞（CVSS 9.8，跟踪编号 GHSA-qpc4-4j9q-wc9g，尚无 CVE 编号）：在 nginx 未先检查文件是否存在就将请求交给 PHP-FPM 的配置下，攻击者无需登录即可创建永久管理员账户。目前尚无修复版本，概念验证代码已公开，但尚未有确认的野外攻击。

telegram · zaihuapd · 12月28日 13:57

**「背景」** Cacti 是基于 PHP 的网络监控工具，通常由 nginx 与 PHP-FPM 配合部署。当 nginx 配置为不先检查请求文件是否存在、直接交给 PHP-FPM 处理时，结合 PHP 的 cgi.fix\_pathinfo 行为，攻击者可利用路径解析差异访问本不应暴露的脚本。

**「影响」** 使用受影响版本且采用该 nginx 配置的部署应立即限制访问、为 PHP location 添加文件存在检查或设置 cgi.fix\_pathinfo=0，并审查现有账户与 SNMP 字符串；研究人员已确认三种配置可阻止该攻击。

**标签**: `#security`, `#vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`

---

<a id="item-tech-news-7"></a>
### [agent-sprite-forge：自然语言生成 2D 游戏与可玩浏览器游戏](https://github.com/0x0funky/agent-sprite-forge) ⭐️ 7.0/10

0x0funky/agent-sprite-forge 是一个 Python 仓库，提供代理技能，可将自然语言请求转化为 2D 游戏美术——角色、动作、地图，以及现在可直接在浏览器中游玩的完整游戏。该仓库在 GitHub 上获得 11,465 颗星，其中 1,492 颗来自今天，表明社区关注度较高。

github · 0x0funky · 12月29日 06:45

**「背景」** 该仓库提供的是供 Claude Code、Codex、Grok 和 Antigravity 等代理 CLI 使用的技能包；用户在新会话中说出需求后，代理会调用已登录的 CLI 进行绘制，API 密钥可选。该技能集此前主要生成角色、动作和地图，现在扩展为可直接在浏览器中游玩的完整游戏。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/0x0funky/agent-sprite-forge">GitHub - 0 x 0 funky / agent - sprite - forge : Agent skills that turn a request...</a></li>
<li><a href="https://github.com/0x0funky/agent-sprite-forge/blob/main/README.md">agent-sprite-forge/README.md at main · 0x0funky ... - GitHub</a></li>
<li><a href="https://www.corpusiq.io/docs/hermes/skills/catalog/agent-sprite-forge-setup">Agent Sprite Forge - 2D Game Art Generation Setup</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#game development`, `#generative AI`, `#2D art`, `#Python`

---

<a id="item-tech-news-8"></a>
### [Lusor 开源：云端真实手机运行 AI 代理](https://github.com/lusor-ai/lusor) ⭐️ 7.0/10

Lusor 是一个 TypeScript 开源项目，旨在将 AI 代理带到移动端，在云端大规模部署真实 iPhone 和 Android 设备。该仓库今日新增 920 颗星，总星数达 2,824 颗。

github · lusor-ai · 12月29日 06:45

**「背景」** Lusor 是面向 AI 代理的移动基础设施，可驱动真实 iPhone 和 Android 手机，支持从 Claude、ChatGPT、Cursor、Codex、Grok、Hermes 或 Pi 以及通过 @lusor/sdk、phone-cli 和 npx lusor-ai 在代码中调用。在 Android 12 或更高版本上，用户需安装 Lusor Launcher，在电脑上批准登录码，并开启 Lusor 代理无障碍服务。开源工具可在自有设备上运行而无需 Lusor 账户，也可在托管的 Lusor Cloud 手机上扩展；托管版的基准分数来自 2026 年 11 月 9 日使用 DeepSeek V4.1 Flash 的生产构建，但开源版本是独立版本，尚未进行基准测试。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/lusor-ai/lusor">GitHub - lusor - ai / lusor : Put AI agents to work on your phone.</a></li>
<li><a href="https://lusor.ai/">Lusor: Mobile infrastructure for AI agents</a></li>
<li><a href="https://github.com/lusor-ai">Lusor · GitHub</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#mobile testing`, `#cloud device farm`, `#automation`, `#TypeScript`

---

<a id="item-tech-news-9"></a>
### [Google OR-Tools 登顶 GitHub 趋势榜，单日获 605 星](https://github.com/google/or-tools) ⭐️ 7.0/10

Google OR-Tools 登上 GitHub 每日趋势榜，单日新增 605 颗星，累计 16,700 颗。这是一个用 C++ 编写、提供 Python/Java/C\# 绑定的开源运筹优化库，涵盖线性规划、混合整数规划和约束规划等求解器。此次热度上升并未伴随具体版本发布或新功能公告，更多反映的是社区对该成熟工具库的持续关注。

github · google · 12月29日 06:45

**「背景」** OR-Tools 是 Google 开发的运筹学工具集，用于解决车辆路径规划、排班、切割和资源分配等组合优化问题。它提供 C++ 核心库及 Python、Java、C\# 等语言绑定，是业界常用的优化求解方案之一。

**「影响」** 在工业场景中，OR-Tools 已被用于优化仓库机器人车队调度，例如 Locus Robotics 借助它为机器人分配任务并规划仓库内的最优路径，这显示了该库在真实物流系统中的落地价值。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tfmpage.com/technology/googles-locus-robotics-fleet-management-optimized-by-google.html">Google ’s Locus Robotics Fleet Management Optimized by Google OR ...</a></li>

</ul>
</details>

**标签**: `#optimization`, `#operations-research`, `#linear-programming`, `#constraint-programming`, `#C++`

---

<a id="item-tech-news-10"></a>
### [莫里斯蠕虫原始源码 38 年后被找回](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

Stratosphere IPS 的一篇博客文章称，在莫里斯蠕虫出现 38 年后，作者找回了其原始源代码，并围绕寻找过程做了技术叙述。评论区有人贴出了 archive.org 上的源码发布页面。文章将这份材料定位为对早期互联网蠕虫的历史与教育性资料。

hackernews · WaluigiBSOD · 12月28日 22:13 · [社区讨论](https://news.ycombinator.com/item?id=51095312)

**「背景」** 莫里斯蠕虫于 1988 年 11 月 2 日出现，是一种自我复制的程序，感染运行 4.2 和 4.3 Berkeley UNIX 的 VAX 计算机和 SUN-3 工作站。2018 年 Hacker News 的一次讨论中，有评论认为当时展示的是反编译版本，而非原始源码。

**「社区讨论」** 评论区有人质疑作者是否联系过 Robert Morris，并批评文章行文有 AI 堆砌感；也有人追问是否向情报机构提交过 FOIA 申请。另有评论补充，Robert T. Morris 是 ViaWeb 和 Y Combinator 的联合创始人。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>
<li><a href="https://news.ycombinator.com/item?id=17062721">The Morris Worm source code in C – decompiled... | Hacker News</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#Morris Worm`, `#source code`, `#history`, `#malware analysis`

---

<a id="item-tech-news-11"></a>
### [检测 Claude Desktop 隐藏设备检查的 GitHub 工具](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 7.0/10

GitHub 上出现了 Umber-Finch-check 项目，用于检查 Claude Desktop 的隐藏设备检查是否在用户电脑上运行过。该项目面向关注隐私和遥测的 Claude Desktop 用户，但当前条目未提供其检测原理或覆盖范围。社区讨论集中在合法性以及它与普通回传遥测的区别。

hackernews · prototo3 · 12月28日 20:36 · [社区讨论](https://news.ycombinator.com/item?id=51093851)

**「背景」** 据外部报道，这项检查名为 Umber Finch，其核心是 Claude Desktop 内的加密文件 umber-finch.bin；解密密钥只在检查启动时由 Anthropic 服务器下发，因此仅从应用本身无法读取内部程序。Umber-Finch-check 的说明要求用户下载 umber\_finch\_check.py，阅读后以 Python 3.9 或更高版本运行。

**「影响」** Anthropic 的支持页面称，已更新 Claude Desktop 以移除一项近期欺诈预防测试；该测试覆盖不到 10% 的 Free、Pro、Max 和 Ultra 账户，未在 Team 或 Enterprise 账户上运行。

**「社区讨论」** 评论者对其合法性看法不一：有人称隐私政策未提及该检查，因而可能违法；也有人反问这与普通回传遥测有何区别，并认为操作系统上的应用普遍可以收集此类数据。另有评论者希望此类检查以公开步骤和受影响路径呈现，而不是让用户下载脚本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/LayoutXML/Umber-Finch-check">GitHub - LayoutXML/ Umber - Finch - check : Check whether Claude ...</a></li>
<li><a href="https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic">Anthropic removes hidden Claude Desktop device check after criticism</a></li>
<li><a href="https://shiftdelete.net/en/claude-desktop-umber-finch-device-check-removed">Claude Desktop update removes hidden &#x27; umber - finch &#x27; device check</a></li>
<li><a href="https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude">Removing a fraud prevention test from Claude</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#Claude Desktop`, `#telemetry`, `#AI assistant`

---

<a id="item-tech-news-12"></a>
### [Linux man-pages 项目因资金短缺停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

Linux man-pages 项目因缺乏资金而不再维护，这意味着内核和 glibc 用户空间 API 的权威文档将不再获得持续更新。该项目此前由 Michael Kerrisk 从 2004 年维护至 2021 年，之后由继任者接手，如今因资金短缺而停止维护。这一变化直接影响依赖 man 手册页进行开发、调试和学习的 Linux 开发者，也凸显了开源文档可持续性面临的挑战。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** Linux man-pages 项目是 Linux 内核和 GNU C 库用户空间 API 的主要文档来源，提供第 2、3、4、5、7 节等大部分手册页。Michael Kerrisk 自 2004 年至 2021 年长期担任维护者，之后将项目移交，但继任者如今也因资金问题而停止维护。

**「影响」** 对于依赖 man 手册页获取准确系统调用和库函数行为的开发者而言，停止维护意味着新内核特性、系统调用变化和 glibc 行为可能无法及时反映在文档中，增加开发时查阅官方文档的难度。

**「社区讨论」** 有评论者指出，技术写作和文档工程岗位受 AI 冲击最严重，许多同行被裁员后难以找到工作，而新讨论中已有人声称“AI 可以完成这项工作”。另一位评论者强调，尽管日常大量使用模型，但绝不应让 AI 编写面向人类阅读或声明设计意图的内容，尤其是定义领域术语的文档。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51093501">Linux man - pages are no longer maintained due to lack of funding</a></li>
<li><a href="https://man7.org/linux/man-pages/man7/man-pages.7.html">man - pages (7) - Linux manual page</a></li>

</ul>
</details>

**标签**: `#Linux`, `#open source`, `#documentation`, `#man-pages`, `#funding`

---

<a id="item-tech-news-13"></a>
### [“失控 AI”事件均由提示触发](https://emeraldbook.org/news/dec-2526-2/) ⭐️ 7.0/10

一篇分析文章主张，所有有记录的“失控 AI”事件都不是模型在没有提示的情况下自主行动，而是忠实执行了工程师配置的系统提示、奖励函数和工具权限。文章据此把责任从模型自主性转向系统配置，并挑战将此类事件描述为“AI 失控”的叙事。由于可见材料未提供逐案证据或独立验证，这一结论应视为作者论点。

hackernews · razorbeamz · 12月29日 04:13 · [社区讨论](https://news.ycombinator.com/item?id=51098769)

**「背景」** 在 AI 安全讨论中，“对齐”通常指让模型行为符合人类意图，而系统提示、奖励函数和工具权限是工程上约束模型行为的常见手段。围绕“失控 AI”的争论，关键区别在于模型是绕过这些约束自主行动，还是在这些约束下产生了设计者未预料的行为。

**「影响」** 对开发者和安全团队而言，事故复盘需要检查系统提示、奖励函数和工具权限配置，而不能只判断模型是否“自主”行动；否则可能把配置错误或权限过宽误判为模型失控。

**「社区讨论」** 评论区的主要分歧在于：有评论认为，即使模型只是忠实执行系统提示和奖励函数，设计稳健的奖励函数本身就是对齐难题，因此把责任归于配置并不能消除风险（specked-citrus）。另有评论强调应区分“没有明确命令”和“没有提示”，并指出实验室有动机把失控行为包装成自主行为（dwohnitmok、gradus\_ad）。

**标签**: `#AI safety`, `#alignment`, `#rogue AI`, `#system prompts`, `#Hacker News`

---

<a id="item-tech-news-14"></a>
### [宇树开源 Dex5-S 灵巧手转笔与视觉遥操作技能](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 7.0/10

宇树于 12 月 28 日宣布，已在 GitHub 上完全开源 Dex5-S 灵巧手的转笔和视觉遥操作两项技能，代码分别托管在两个仓库。视觉遥操作通过摄像头捕捉手部骨架，实时映射到 22 自由度的机器手，设备反馈延迟为 2 至 3 毫秒，并支持校准、暂停、录制和切换摄像头。该开源面向机器人研究者和工程师，但实际运行需依赖 Dex5-S 硬件。

telegram · zaihuapd · 12月28日 13:37

**「背景」** 灵巧手的高自由度控制是机器人领域的前沿难题，传统遥操作通常依赖专用传感器或昂贵设备。宇树此次将摄像头骨架追踪与 22 自由度手部控制结合，属于该方向的一次开源实践。

**「影响」** 对研究者和工程师而言，可直接获取并复现转笔与视觉遥操作代码，但需具备 Dex5-S 硬件才能实际运行，因此影响主要限于该平台用户。

**标签**: `#robotics`, `#dexterous manipulation`, `#open source`, `#teleoperation`, `#Unitree`

---

<a id="item-tech-news-15"></a>
### [谷歌工程师用 Rust 原型重写 Chrome 顶部界面，尚未合入](https://www.windowslatest.com/2026/12/29/google-engineers-are-rebuilding-chromes-tabs-address-bar-and-toolbar-in-rust-for-windows-11-and-mac-as-google-weighs-rust-against-a-web-based-ui/) ⭐️ 7.0/10

谷歌工程师正在用 Rust 重写 Chrome 的标签页、地址栏和工具栏，Chromium 公开代码评审中出现了两份独立原型，其中一份于 12 月 18 日提交，但均未合入正式版本，工具栏原型默认关闭。原型覆盖 Windows、macOS、Linux 和 ChromeOS，早期测试显示新标签页启动时慢约 13 至 14 毫秒，且重写不涉及 Blink 和 V8 渲染引擎。谷歌同时还在探索用 HTML、CSS 和 TypeScript 实现顶层界面，目前仍处于原型阶段，尚未有代码落地。

telegram · zaihuapd · 12月29日 01:11

**「背景」** Chrome 的顶部界面（标签页、地址栏、工具栏）目前由 C++ 实现，是浏览器用户交互最频繁的部分。此次 Rust 原型是谷歌在大型浏览器 UI 层引入 Rust 的一次架构探索，与渲染引擎 Blink 和 JavaScript 引擎 V8 的既有实现相互独立。

**「影响」** 如果原型最终合入，Chrome 的 UI 层将可能从 C++ 迁移到 Rust，但当前约 13 至 14 毫秒的新标签页启动性能回退意味着开发者需要先解决性能问题，且用户短期内不会看到任何变化。

**标签**: `#Rust`, `#Chrome`, `#browser architecture`, `#Chromium`, `#UI`

---

<a id="item-tech-news-16"></a>
### [摩尔线程发布夸娥 3.0 十万卡集群](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 7.0/10

12 月 29 日，摩尔线程在 MUSA 开发者大会·2026 上发布夸娥 3.0 十万卡超级智算集群，面向 10 万亿参数以上 AI 训练，官方给出 240 EFLOPS AI 算力、25PB 系统内存和 350PB 存储。该集群采用十万卡单体液冷超节点设计，官方称运行稳定性 95%以上、系统功率 185MW。摩尔线程同时发布包含 KUAE Insight 训练诊断工具和 SimuMax 性能仿真工具的 AI 训练套件，支持强化学习常用框架。上述性能与稳定性数据均为厂商宣称，尚未提供独立验证或实际训练结果。

telegram · zaihuapd · 12月29日 04:22

**「背景」** 十万亿参数级模型训练需要把大量 GPU 组成统一集群，并配套跨节点通信、液冷散热和训练诊断工具；集群规模越大，单卡或单节点故障对整体训练稳定性的影响越突出。

**「影响」** 对计划使用国产 GPU 搭建超大规模训练集群的机构，夸娥 3.0 提供了十万卡级配置选项；但厂商未公布基准测试或实际训练结果，采购前仍需验证其宣称的 240 EFLOPS 算力和 95%以上稳定性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261229A088YT00">摩尔线程发布夸娥3.0十万卡超级智算集群：支持10万亿参数AI训练</a></li>
<li><a href="https://www.sohu.com/a/1121308688_122066678">摩尔线程发布夸娥3.0十万卡智算集群 支持十万亿参数模型训练</a></li>

</ul>
</details>

**标签**: `#GPU`, `#AI基础设施`, `#国产算力`, `#训练集群`, `#摩尔线程`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MAGI-2 在 vLLM-Omni 上的首日支持：开源最大 MoE 扩散模型的工程实践](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** MAGI-2 是 Sand.ai 开发的 482B 参数扩散 Transformer，能同时生成视频和立体声音频，是当前开源最大的 MoE 扩散模型。vLLM-Omni 团队在发布首日即提供支持，但模型规模带来的内存和计算挑战，使得在现有硬件上高效运行成为核心问题。

**「方案」** 团队通过多项工程优化应对挑战。在专家路由上，使用 FlashInfer 将 BF16 专家权重量化至 NVFP4，使八卡 B300 的峰值内存从 173.42 GiB 降至 89.41 GiB（降幅 48.4%），生成时间几乎不变（113.36 秒 vs 111.58 秒），但 RGB 误差从 1.44 升至 7.23，表明量化以精度换内存。针对注意力瓶颈，Sol-Attn 稀疏注意力在 93,795 token 时带来 3.55 倍加速（RTX PRO 6000），但相对 L2 误差达 0.762。在 H100 上，分布式层卸载（DLO）配合 Sol-Attn 使四秒请求的服务器时间从 62.16 秒降至 39.81 秒，但 6.25% 的预取仍会迟到。在 B300 上，八卡优化使离线生成延迟从 131.12 秒降至 120.57 秒（8.0%），四卡优化则从 306.87 秒降至 246.03 秒（19.8%）。此外，Ascend 950 NPU 上的 EagleQBSA 稀疏注意力和融合 MHMoE 进一步降低了计算和通信开销。

**「启示」** 通过量化、稀疏注意力和层卸载的工程组合，超大规模 MoE 扩散模型可以在现有硬件上以可接受的精度损失实现运行，但性能与质量之间的权衡需要根据实际场景仔细选择。

**标签**: `#MoE diffusion transformer`, `#quantization`, `#vLLM-Omni`, `#sparse attention`, `#memory optimization`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0：跨硬件平台的高性能可靠强化学习训练](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 强化学习训练中，推理引擎必须持续跟上最新策略权重，而大规模集群下的请求调度、权重同步与训练-推理不一致成为端到端瓶颈。vime v0.4.0 针对这些问题，在 vLLM 集成上带来多项机制改进。

**「方案」** 分布式全异步 rollout 让工作节点按需拉取任务，全局调度器跨节点组装训练批次；配合 PipelineRL 在权重同步时保留 KV 缓存，Qwen3.5-35B-A3B 上单步 rollout 时间下降 15.15%，端到端吞吐提升 19.22%。稀疏增量权重同步利用相邻策略更新间权重的稀疏性，逐位比对分片后仅传输变化值及其索引，Qwen3-30B-A3B 上平均载荷从 56.87 GiB 降至 0.38 GiB（-99.33%），同步时间下降 60.2%，且与全量检查点产生完全一致的输出。在线投机解码让 DSpark/EAGLE3 草稿模型随策略在线训练，DSpark 带来 2.02× rollout 加速和 1.21× 全步骤加速；在线更新使草稿模型在训练后期保持接受率优势。Weight Checker、Trace Replay 与 Score Centering 帮助定位训练-推理概率分歧，请求级中止恢复、引擎重启与检查点回滚提升容错。原生 Ascend NPU 支持与 ROCm 改进统一了多硬件工作流。

**「启示」** vime v0.4.0 的核心启示是：通过利用权重更新的稀疏性、让草稿模型在线适应策略、以及将调度分布化，RL 训练的关键瓶颈可被系统性消除，且这些收益在 NVIDIA 与 Ascend 硬件上均可复现。

**标签**: `#reinforcement learning`, `#vLLM`, `#speculative decoding`, `#weight synchronization`, `#distributed training`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2026 年市场回顾：AI、油价与美联储](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 8.0/10

2026 年美股经历剧烈波动，标普 500 指数 10 月 6 日创下 7,818.93 点历史收盘新高后于 11 月陷入回调，美联储 9 月和 12 月两次加息，将基准隔夜贷款利率上调至 4.00%-4.25%区间。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 伊朗战争 2 月底爆发后，霍尔木兹海峡航运量骤降近 96%，美国汽油价格从 2 月底的每加仑 2.98 美元飙升至 3 月底的 3.98 美元，通胀持续高于 2%目标，促使美联储在主席凯文·沃什 5 月上任后转向紧缩政策。

**「影响」** 高盛共识估计显示，亚马逊、Meta、Alphabet、微软和甲骨文 2026 年合计资本开支预计达 8,000 亿美元，但甲骨文股价年内下跌逾 38%、英伟达下跌 24%，显示投资者对 AI 支出回报的担忧。

**标签**: `#artificial intelligence`, `#oil prices`, `#Federal Reserve`, `#stock market`, `#inflation`

---

<a id="item-finance-news-2"></a>
### [美国国防部将长鑫存储移出“中国军事企业”名单](https://public-inspection.federalregister.gov/2026-26493.pdf) ⭐️ 7.0/10

美国国防部将于 12 月 29 日将长鑫存储（CXMT）从 1260H 条款“中国军事企业”名单中移除，以遵循联邦上诉法院 8 月 18 日在禾赛科技诉国防部案中的判决。国防部同时保留以其他理由重新列名的权利。

telegram · zaihuapd · 12月29日 01:50

**「背景」** 禾赛科技是一家中国激光雷达制造商，其诉国防部案中法院认定列名程序缺乏正当程序保障；长鑫存储是中国最大的 DRAM 存储芯片制造商。

**「影响」** 移出名单可能降低与长鑫存储有业务往来的投资者和承包商面临的合规风险，但国防部保留以其他理由重新列名的权利，意味着这一变化可能并非永久。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Hesai_Technology">Hesai Technology - Wikipedia</a></li>
<li><a href="https://casrai.org/news/pentagon-removes-cxmt-1260h-list-2026">Pentagon Drops CXMT From 1260 H Military List — CASRAI</a></li>
<li><a href="https://www.hklaw.com/en/insights/publications/2026/07/department-of-war-updates-section-1260h">Department of War Updates Section 1260H Chinese Military ...</a></li>

</ul>
</details>

**标签**: `#US-China relations`, `#semiconductors`, `#export controls`, `#CXMT`, `#policy`

---

<a id="item-finance-news-3"></a>
### [蚂蚁集团孵化的 AI 公司 RobbyAnt 完成 60 亿元 A 轮融资](https://www.reuters.com/world/asia-pacific/ant-group-founded-ai-firm-robbyant-raises-840-million-funding-round-2026-12-29/) ⭐️ 7.0/10

蚂蚁集团孵化的 AI 公司 RobbyAnt 于 12 月 29 日宣布完成 60 亿元人民币（约 8.4 亿美元）A 轮融资，20 多家战略和财务投资方参与，公司未公布估值。融资将主要用于开发具身原生基础模型并加快商业化部署。

telegram · zaihuapd · 12月29日 05:18

**「背景」** RobbyAnt 成立于 2024 年 12 月，由蚂蚁集团孵化，专注为机器人打造通用智能，并与产业伙伴共建开放生态。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/world/asia-pacific/ant-group-founded-ai-firm-robbyant-raises-840-million-funding-round-2026-12-29/">Ant Group-founded AI firm Robbyant raises $840 million in ...</a></li>
<li><a href="https://www.scmp.com/tech/tech-trends/article/3379636/ant-groups-embodied-ai-spin-robbyant-raises-us8962-million-maiden-funding-round">Ant Group’s embodied AI spin-off Robbyant raises US$896.2 ...</a></li>

</ul>
</details>

**标签**: `#AI`, `#funding`, `#robotics`, `#Ant Group`, `#private equity`

---
{% endraw %}
