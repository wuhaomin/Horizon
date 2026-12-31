---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: "zh"
---

{% raw %}
> 从 27 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [BitterSecurity/Decepticon：面向红队作战的自主黑客智能体](#item-tech-news-1) ⭐️ 8.0/10
2. [RAGFlow：开源智能体原生数据库与 RAG 引擎](#item-tech-news-2) ⭐️ 8.0/10
3. [MinerU：将复杂文档转换为 LLM 就绪的 Markdown/JSON 的开源工具](#item-tech-news-3) ⭐️ 8.0/10
4. [obra/superpowers：面向 AI 编程助手的智能体技能框架](#item-tech-news-4) ⭐️ 8.0/10
5. [nv-uefi-unlocker：Rust 编写的 UEFI 预驱动工具，解锁 NVIDIA 消费级显卡功能](#item-tech-news-5) ⭐️ 8.0/10
6. [NousResearch 发布自改进型 AI 代理框架 hermes-agent](#item-tech-news-6) ⭐️ 8.0/10
7. [NIST 发布后量子密码迁移时间表：RSA 与椭圆曲线密码 2030 年前全面淘汰](#item-tech-news-7) ⭐️ 8.0/10
8. [Ladybird 浏览器引擎发布 Windows Alpha 版本](#item-tech-news-8) ⭐️ 8.0/10
9. [LLM 工作原理：直观可视化指南](#item-tech-news-9) ⭐️ 8.0/10
10. [Cursor 发布官方插件规范与插件仓库](#item-tech-news-10) ⭐️ 7.0/10
11. [Impeccable：为编码代理提供设计词汇与审查能力的 Rust 工具](#item-tech-news-11) ⭐️ 7.0/10
12. [Firecrawl：开源 TypeScript 网络抓取与知识基础设施](#item-tech-news-12) ⭐️ 7.0/10

**财经新闻**
1. [美联储会议纪要：多数官员支持 2027 年进一步加息，部分人考虑更大幅度](#item-finance-news-1) ⭐️ 9.0/10
2. [斯里兰卡将成全球首个用空中出租车载游客的国家](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [BitterSecurity/Decepticon：面向红队作战的自主黑客智能体](https://github.com/BitterSecurity/Decepticon) ⭐️ 8.0/10

BitterSecurity/Decepticon 是一个用 Python 编写的自主红队黑客智能体，目前已在 GitHub 上获得 32,218 颗星，其中今日新增 2,052 颗。该项目宣称能执行真实的攻击链——侦察、漏洞利用、权限提升、横向移动和命令与控制（C2）——而非像传统扫描器那样依赖静态清单。其核心设计是将侦察、初始访问和后渗透阶段交由基于 ATT&amp;CK 与 Skillogy 手册的专家子智能体分别处理，而非使用单一通用提示词。

github · BitterSecurity · 12月31日 02:38

**「背景」** 该项目定位为专业红队智能体，强调其与通用安全工具的区别：后者通常依赖静态检查清单来发现过时软件，而真实攻击者会模拟不可预测的、情境感知的攻击。Decepticon 的文档进一步说明，其各阶段由专家子智能体驱动，并允许用户实时观察每个子智能体的工作过程。

**「影响」** 对于安全工程团队而言，该工具可能提供一种更接近真实对手行为的自动化红队测试方式，但用户应注意到其描述仍较简略，且缺乏独立验证的详细技术能力或新颖性证据，因此实际效果尚待进一步评估。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/BitterSecurity/Decepticon">GitHub - BitterSecurity/Decepticon: Autonomous Hacking Agent ...</a></li>
<li><a href="https://docs.decepticon.red/en/introduction/overview">Overview - Decepticon by Bitter Security</a></li>
<li><a href="https://decepticon.red/">Decepticon</a></li>

</ul>
</details>

**标签**: `#security`, `#red team`, `#AI agent`, `#Python`, `#automation`

---

<a id="item-tech-news-2"></a>
### [RAGFlow：开源智能体原生数据库与 RAG 引擎](https://github.com/infiniflow/ragflow) ⭐️ 8.0/10

RAGFlow 是一个开源、智能体原生的数据库和检索增强生成（RAG）引擎，现已发展为 AI 应用提供上下文基础设施。该项目使用 Go 语言编写，在 GitHub 上累计获得 97,254 颗星，仅今日就新增 635 颗星，显示出强劲的社区关注度。

github · infiniflow · 12月31日 02:38

**「背景」** 检索增强生成（RAG）是一种将外部知识库与大型语言模型结合的技术，用于提升回答的准确性和时效性。RAGFlow 作为这一领域的开源实现，为 AI 智能体提供数据存储和上下文检索能力。

**「影响」** 对于需要为 AI 应用构建上下文管理层的开发者和组织，RAGFlow 提供了一个可自托管的开源选择，有助于降低对专有云服务的依赖。

**标签**: `#retrieval-augmented generation`, `#AI infrastructure`, `#open source`, `#database`, `#agents`

---

<a id="item-tech-news-3"></a>
### [MinerU：将复杂文档转换为 LLM 就绪的 Markdown/JSON 的开源工具](https://github.com/opendatalab/MinerU) ⭐️ 8.0/10

MinerU 是一个 Python 库，可将 PDF 和 Office 文档等复杂文件转换为适合 LLM 工作流的 Markdown 或 JSON 格式。该工具在 GitHub 上已获得 89,822 颗星，今日新增 403 颗星，显示出其在 AI 数据准备领域的广泛采用。它通过解析、布局分析和结构化输出，解决了将非结构化文档转化为代理工作流可用数据的关键工程瓶颈。

github · opendatalab · 12月31日 02:38

**「背景」** 在 AI 工作流中，将 PDF 和 Office 文档等复杂文件转换为机器可读格式（如 Markdown 或 JSON）是数据准备的关键步骤。MinerU 正是为此设计，通过自动化解析和布局分析，帮助开发者高效地将非结构化内容转化为 LLM 可用的结构化数据。

**「影响」** 对于需要处理大量文档的 AI 开发者和组织，MinerU 提供了一种开源解决方案，可减少手动数据转换的工作量，并支持代理工作流中的自动化数据处理。其高星数和持续增长表明社区认可其价值，但具体解析精度和性能基准尚未在描述中明确，用户应自行评估其适用性。

**标签**: `#document parsing`, `#LLM data preparation`, `#open source`, `#Python`, `#agentic workflows`

---

<a id="item-tech-news-4"></a>
### [obra/superpowers：面向 AI 编程助手的智能体技能框架](https://github.com/obra/superpowers) ⭐️ 8.0/10

obra/superpowers 是一个在 GitHub 上迅速走红的开源仓库（截至 2026 年 12 月 31 日已获 346,181 颗星，单日新增 541 颗），它提供了一套面向 AI 辅助编码的智能体技能框架和软件开发方法论。该框架由一组可组合的技能和初始指令构成，旨在让编码智能体遵循一套完整的开发流程。尽管社区关注度极高，但当前公开信息缺乏对框架架构、具体能力或示例的深入技术细节。

github · obra · 12月31日 02:38

**「背景」** 该仓库的核心概念是让 AI 编码智能体（如基于 Claude Code 等工具的代理）通过可组合的“技能”模块来执行标准化的软件开发任务，而非依赖零散的提示词。外部资料将其描述为“一套完整的软件开发方法论”，并提到它包含技能注册表等机制，用于指导智能体按既定流程工作。

**「影响」** 对于使用 AI 编码助手的开发者而言，该框架可能提供一种更结构化的方式，让智能体在项目中遵循一致的开发规范，从而减少因提示词不一致导致的行为偏差。不过，由于缺乏独立验证或详细文档，其实际效果仍有待确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/obra/superpowers">GitHub - obra/superpowers: An agentic skills framework ...</a></li>
<li><a href="https://hermesatlas.com/projects/obra/superpowers">obra/superpowers — Hermes Agent Skills &amp; Skill Registries ...</a></li>

</ul>
</details>

**标签**: `#agentic AI`, `#software development methodology`, `#developer tools`, `#AI-assisted coding`, `#open source`

---

<a id="item-tech-news-5"></a>
### [nv-uefi-unlocker：Rust 编写的 UEFI 预驱动工具，解锁 NVIDIA 消费级显卡功能](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 8.0/10

physicsdolphin 发布了 nv-uefi-unlocker，这是一个用 Rust 编写的 UEFI 预驱动工具，可在 Windows、Linux、Hackintosh 及所有支持 EFI 启动的系统上解锁 NVIDIA 消费级显卡的隐藏功能，包括 Resizable BAR 和额外的 GPC/TPC 单元。该工具通过 SEC2 擦除器、FWSEC/WPR2、签名引导器以及通用任意 PLM 攻击载荷（falcgen-payload）实现固件级操作，并已在大多数 RTX 20、30、40 系列和 GTX 16 系列显卡上验证。项目在一天内获得 1,170 颗星，总星数达 6,043 颗，显示出社区的高度关注。

github · physicsdolphin · 12月31日 02:38

**「背景」** NVIDIA 消费级显卡通常通过固件限制隐藏部分功能，如 Resizable BAR 和额外的 GPC/TPC 单元，以区分产品线。此工具通过 UEFI 预驱动在系统启动早期介入，绕过这些限制，为硬件爱好者和系统级工程师提供了一种在固件层面解锁功能的方法。

**「影响」** 对于使用受支持显卡（RTX 20/30/40 和 GTX 16 系列）的用户，此工具可能解锁额外的性能或功能，但需要用户具备 UEFI 固件操作经验，并承担潜在的系统稳定性风险。

**标签**: `#NVIDIA`, `#UEFI`, `#GPU`, `#Rust`, `#firmware`

---

<a id="item-tech-news-6"></a>
### [NousResearch 发布自改进型 AI 代理框架 hermes-agent](https://github.com/NousResearch/hermes-agent) ⭐️ 8.0/10

NousResearch 发布了 hermes-agent，一个基于 Python 的自改进型 AI 代理框架，其口号为“与你共同成长的代理”。该框架具备代理策划的记忆、周期性提示、复杂任务后的自主技能创建、技能在使用中的自我改进、基于 FTS5 的会话搜索与 LLM 摘要以实现跨会话回忆，以及 Honcho 辩证式用户建模等能力。项目在 GitHub 上迅速走红，24 小时内获得 7,450 颗星，目前总星数已达 278,277 颗，其中单日新增 776 颗。

github · NousResearch · 12月31日 02:38

**「背景」** 自改进型 AI 代理是当前 AI 工程领域的前沿方向，旨在让代理能够根据经验自主调整行为。NousResearch 此前在 AI 研究领域已有一定知名度，此次发布的 hermes-agent 通过技能自我改进和跨会话记忆等机制，试图在现有代理框架（如 Archon 和 Multica）的基础上提供更深入的适应性。

**「影响」** 对于使用 Python 的 AI 开发者而言，hermes-agent 提供了支持超过 200 种模型（包括 Claude、Nous Portal、OpenRouter 及直接 API 端点）的灵活接入方式，并引入了自主技能创建与自我改进机制，可能降低构建长期运行、需要跨会话记忆的代理系统的复杂度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/nousresearch/hermes-agent">GitHub - NousResearch / hermes - agent : The agent that grows with you</a></li>
<li><a href="https://agentconn.com/blog/nousresearch-hermes-agent-self-improving-framework-review/">hermes - agent : Is Self - Improving AI a Real... - AgentConn Blog</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#Python`, `#NousResearch`, `#machine learning`, `#open source`

---

<a id="item-tech-news-7"></a>
### [NIST 发布后量子密码迁移时间表：RSA 与椭圆曲线密码 2030 年前全面淘汰](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

美国国家标准与技术研究院（NIST）发布了新的密码算法过渡时间表，明确要求联邦机构在 2030 年前淘汰 RSA 和椭圆曲线密码（ECC），转而采用后量子密码算法。具体而言，2028 年 12 月 31 日后，RSA 和 P-384 及更大曲线的 ECC 将被弃用；2032 年 12 月 31 日后，这些量子脆弱的公钥算法计划被全面禁止。这一时间表比此前预期更为激进，直接影响了所有依赖传统公钥密码学的软件、硬件和基础设施。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「背景」** NIST 于 2026 年 10 月发布了过渡到后量子密码标准的报告（IR 8547），描述了联邦机构迁移到后量子数字签名和密钥建立方案的方法与时间线。该报告为技术提供商和组织制定量子就绪路线图提供了关键资源。此次新公布的时间表是对该报告的进一步细化，明确了具体的弃用和禁止日期。

**「影响」** 对于依赖 RSA 和 ECC 的软件开发者、系统管理员和基础设施运营者而言，这意味着必须在 2028 年底前完成向 NIST 批准的后量子算法（如 ML-KEM、ML-DSA 等）的迁移，否则将面临合规风险。NIST 的 IR 8547 报告可作为制定迁移路线的参考，但各组织应尽快评估其加密资产并规划迁移路径，因为 2032 年后量子脆弱算法将被全面禁止。

**「社区讨论」** 社区讨论中，有用户认为 2028 年的弃用时间表过长，因为如果算法已处于风险中，两年后的时间线显得不够紧迫；也有用户推测 NIST 可能是在为 1 月中旬的进一步公告做准备，而当前信息并未比上月透露更多细节。另有用户猜测，256 位椭圆曲线的破解可能源于经典攻击而非量子计算，NIST 正借此机会推动全面转向后量子算法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csrc.nist.gov/pubs/ir/8547/final">Transition to Post-Quantum Cryptography Standards</a></li>
<li><a href="https://www.nist.gov/news-events/news/2026/10/nist-report-provides-guidelines-transition-post-quantum-cryptography">NIST Report Provides Guidelines for Transition to Post ...</a></li>
<li><a href="https://csrc.nist.gov/projects/crypto-transitions/timelines">Cryptographic Algorithm Transitions | CSRC</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#post-quantum`, `#NIST`, `#security policy`, `#standards`

---

<a id="item-tech-news-8"></a>
### [Ladybird 浏览器引擎发布 Windows Alpha 版本](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

Ladybird，一个从零开始开发的独立浏览器引擎，已发布 Windows Alpha 版本，标志着该项目首次支持 Windows 平台。该版本面向开发者与早期用户，提供基础浏览功能，但作为 Alpha 版本，其成熟度有限，可能存在性能、兼容性和稳定性问题。此次发布使 Ladybird 成为少数非 Chromium 内核的浏览器之一，并为其在嵌入式 Web 渲染领域的应用提供了新的可能性。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是一个从零开始构建的独立浏览器引擎，不基于 Chromium 或 WebKit，此前主要支持 macOS 和 Linux。此次 Windows Alpha 发布是该项目的一个重要里程碑，表明其跨平台能力正在扩展，但距离生产级使用仍有距离。

**「影响」** 对于开发者而言，Ladybird 的 Windows 支持意味着它可能成为 Electron 或 Tauri 等桌面应用框架的替代渲染后端，尤其是其轻量级运行时和适合嵌入的 API 可能吸引寻求更小安装包和更低内存占用的项目。然而，作为 Alpha 版本，它尚不适合生产环境，开发者应谨慎评估其稳定性和兼容性。

**「社区讨论」** 社区评论中，有用户称赞 Ladybird 是首个适合嵌入的非 Chromium 引擎，并期待其被用于类似 Tauri 的框架；也有用户报告在 macOS 上遇到某些复杂 Canvas 和 WebAssembly 场景下性能略逊于 Chrome，但整体表现令人印象深刻。此外，有用户注意到 Ladybird 启动时不会立即发起外部网络请求，这被视为一个积极信号。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tech-insider.org/tauri-vs-electron-2026/">Tauri vs Electron: 101x Smaller Installers, Similar Memory</a></li>
<li><a href="https://github.com/sudhakar3697/awesome-electron-alternatives">GitHub - sudhakar3697/awesome-electron-alternatives: A ... Electron alternative written in Rust: Tauri - rustyard.store Taurine - Tauri + Node.js stater - Electron alternative - GitHub Why I Ditched Electron for Tauri - DEV Community Electron vs. Tauri | DoltHub Blog Tauri vs Electron: size, memory and verdict | Browser Developers</a></li>

</ul>
</details>

**标签**: `#browser engine`, `#Ladybird`, `#Windows`, `#open source`, `#web platform`

---

<a id="item-tech-news-9"></a>
### [LLM 工作原理：直观可视化指南](https://www.jonathanlhuang.com/llms/) ⭐️ 8.0/10

这是一篇面向技术读者的可视化指南，直观地解释了大型语言模型（LLM）的内部工作原理，涵盖从分词（tokenization）、嵌入（embeddings）、注意力机制（attention）到训练过程的完整流程。文章以具体细节和丰富的视觉化呈现为特色，在 Hacker News 上获得了 768 分和 166 条评论，受到技术社区的广泛好评。它旨在为工程师提供一个直观而准确的思维模型，但并非突破性的研究成果。

hackernews · jonathanhuang · 12月30日 16:38 · [社区讨论](https://news.ycombinator.com/item?id=51120884)

**「背景」** 大型语言模型的核心概念包括将文本分解为 token、将 token 映射为向量表示（嵌入）、通过注意力机制捕捉上下文关系，以及通过训练调整模型参数。这篇文章以可视化方式帮助读者理解这些概念，并特别强调了 token 通常不是完整的单词，而是单词的一部分、特殊字符或标点符号。

**「影响」** 对于希望理解 LLM 内部机制的工程师和开发者来说，这篇文章提供了一个直观且准确的学习资源，有助于建立对模型行为的正确认知。文章中的讨论也指出，在推理模型（reasoning models）时代，某些传统技巧（如重复指令）可能不再有效，因为推理 token 可以起到类似全局汇聚（global sink）的作用。

**「社区讨论」** 评论区的讨论集中在两个主题：一是关于 token 是否可能代表多个单词（如果这些单词组合频繁出现），以及这是否是字节对编码（Byte Pair Encoding）的工作方式；二是关于推理模型时代，重复指令是否仍能提高准确性的争议。有评论者认为，在推理模型出现后，这一技巧可能不再适用，因为推理 token 可以起到类似全局汇聚的作用。

**标签**: `#LLM`, `#machine learning`, `#explainer`, `#visualization`, `#tokenization`

---

<a id="item-tech-news-10"></a>
### [Cursor 发布官方插件规范与插件仓库](https://github.com/cursor/plugins) ⭐️ 7.0/10

Cursor 官方发布了插件规范与官方插件仓库 cursor/plugins，该仓库以 TypeScript 为基础，为 AI 代码编辑器 Cursor 提供扩展框架。截至发布时，该仓库已获得 32,876 颗星标，其中单日新增 2,574 颗，显示出社区的高度关注。这一发布为开发者提供了具体的扩展接口和官方插件集合，但属于规范与示例性质，而非独立验证过的重大性能或功能突破。

github · cursor · 12月31日 02:38

**「背景」** Cursor 是一款广泛使用的 AI 代码编辑器，其插件系统允许开发者通过 TypeScript 编写扩展来定制编辑器行为。此前 Cursor 的扩展能力主要依赖社区非官方方案，此次官方规范与插件仓库的发布为开发者提供了统一、受支持的扩展路径。

**「影响」** 对于 Cursor 用户和开发者而言，官方插件规范意味着可以基于受支持的接口构建扩展，而无需依赖非官方或易变的内部 API。开发者应关注该规范的具体接口定义和兼容性要求，以确保其插件在 Cursor 更新后仍能正常工作。

**标签**: `#cursor`, `#plugins`, `#ai-code-editor`, `#typescript`, `#developer-tools`

---

<a id="item-tech-news-11"></a>
### [Impeccable：为编码代理提供设计词汇与审查能力的 Rust 工具](https://github.com/pbakaus/impeccable) ⭐️ 7.0/10

Impeccable 是一个用 Rust 编写的开源工具，旨在为编码代理（coding agents）提供设计词汇、批评（critique）和审计（audit）能力，帮助开发者在 AI 生成的用户界面代码发布前发现并修复设计问题。该工具在 GitHub 上获得了 134,085 颗星，单日新增 1,065 颗星，显示出极高的社区关注度。它通过 \`npx impeccable install\` 命令将技能安装到编码工具中，从而在代理内部移除“AI 垃圾”（slop）、改进现有内容、创建新内容，并对结果进行审查。

github · pbakaus · 12月31日 02:38

**「背景」** 随着 AI 编码代理（如 Cursor、Claude Code 等）的普及，开发者面临的一个常见问题是 AI 生成的用户界面往往缺乏一致的设计语言，导致所谓的“AI 垃圾”（AI slop）——即视觉上不协调、不符合设计系统的界面。Impeccable 通过提供结构化的设计词汇和审查工具，试图在代码提交前自动识别并纠正这些问题。

**「影响」** 对于使用 AI 编码代理的开发者，Impeccable 提供了一种在开发流程中集成设计审查的方法，可能减少手动检查 UI 质量的时间。该工具通过 \`npx impeccable install\` 安装，表明其设计为与现有编码工具链兼容，但具体支持的代理类型和集成方式仍需进一步确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/pbakaus/impeccable">pbakaus / impeccable : The design vocabulary for your coding agent .</a></li>

</ul>
</details>

**标签**: `#rust`, `#coding-agents`, `#design-systems`, `#ai-code-review`, `#developer-tools`

---

<a id="item-tech-news-12"></a>
### [Firecrawl：开源 TypeScript 网络抓取与知识基础设施](https://github.com/firecrawl/firecrawl) ⭐️ 7.0/10

Firecrawl 是一个开源的 TypeScript 项目，为 AI 智能体提供网络抓取和知识基础设施，目前拥有 226,488 颗星，单日新增 515 颗星。它通过将智能体连接到网络以及 Alexandria 库（一个涵盖其他内容的库），使智能体能够获取更广泛的知识。该项目在 GitHub 上每日趋势榜中表现突出，反映了其在 AI 工程领域对可靠网络到 LLM 数据管道的需求。

github · firecrawl · 12月31日 02:38

**「背景」** Firecrawl 的核心功能是帮助 AI 智能体从网络获取数据并将其转化为可用的知识，这是 AI 工程中一个关键但常见的需求。它通过提供网络抓取工具和 Alexandria 库，解决了智能体在访问外部信息时面临的挑战，从而支持更智能的决策和响应。

**「影响」** 对于使用 Firecrawl 的开发者，该项目提供了现成的网络抓取和知识集成能力，减少了构建自定义数据管道的复杂性。其开源性质和 TypeScript 实现使得它易于集成到现有的 AI 智能体工作流中，但用户应关注其维护状态和与 Alexandria 库的兼容性。

**标签**: `#web scraping`, `#AI agents`, `#open source`, `#TypeScript`, `#data pipelines`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储会议纪要：多数官员支持 2027 年进一步加息，部分人考虑更大幅度](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

美联储 12 月 8 日至 9 日会议纪要显示，多数官员认为 2027 年需要进一步加息，部分官员对更大幅度加息持开放态度。

rss · CNBC Finance · 12月30日 19:43

**「背景」** 此次会议前，美联储已于 12 月 10 日将一级信贷利率上调 0.25 个百分点至 4.25%。

**「影响」** 若进一步加息，企业和家庭的借贷成本将上升，可能抑制消费和投资。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.federalreserve.gov/monetarypolicy/fomcminutes20261209.htm">The Federal Reserve Board of Governors in Washington DC.</a></li>

</ul>
</details>

**标签**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#central banking`

---

<a id="item-finance-news-2"></a>
### [斯里兰卡将成全球首个用空中出租车载游客的国家](https://www.cnbc.com/2026/12/31/sri-lanka-tourism-air-taxis-ehang-china.html) ⭐️ 7.0/10

中国空中出租车公司亿航智能（Ehang）周三获得斯里兰卡颁发的航空运营人证书，这是该公司在中国以外获得的首张此类证书，使斯里兰卡有望成为全球首个用空中出租车搭载游客的国家。

rss · CNBC Finance · 12月30日 23:13

**「背景」** 该证书是亿航智能继 2024 年 7 月向中国民航局提交航空运营人证书申请后，在海外监管审批上取得的最新进展，此前该公司已在中国获得关键认证以启动载客商业服务。

**「影响」** 这一监管里程碑为亿航智能的国际扩张和斯里兰卡旅游业开辟了新的可能性，但具体商业运营时间表和财务影响尚不明确。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.urbanairmobilitynews.com/air-taxis/caac-accepts-ehang-air-operator-certificate-applications/">CAAC accepts EHang Air Operator Certificate applications</a></li>
<li><a href="https://dronedj.com/guides/ehang/">EHang - DroneDJ</a></li>

</ul>
</details>

**标签**: `#air taxis`, `#Ehang`, `#Sri Lanka`, `#regulation`, `#tourism`

---
{% endraw %}
