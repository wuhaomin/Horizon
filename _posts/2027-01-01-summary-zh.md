---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: "zh"
---

{% raw %}
> 从 21 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [Grok 5 发布：1.8 万亿参数循环 Transformer，闭测中](#item-tech-news-1) ⭐️ 8.0/10
2. [nv-uefi-unlocker：在 UEFI 阶段解锁 NVIDIA GPU 配置](#item-tech-news-2) ⭐️ 7.0/10
3. [Claude Desktop 被指经 Anthropic 子域向 Sift 发送明文对话标题](#item-tech-news-3) ⭐️ 7.0/10
4. [unkernel：将 Linux 内核编译为 WebAssembly](#item-tech-news-4) ⭐️ 7.0/10

**科技博客**
1. [大科技公司的道德迷宫：理解激励而非道德评判](#item-tech-blog-1) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Grok 5 发布：1.8 万亿参数循环 Transformer，闭测中](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

SpaceX Super Intelligence 宣布推出 Grok 5，称其为 1.8 万亿参数的循环 Transformer，使用 100 万亿 token 训练，并首次采用新的 C++ 训练栈，在 22 万块 NVIDIA GPU 上训练 11 天。公司称训练期间机架中位功耗达到额定功率的 86%，下一代模型已达 91%。该模型目前处于封闭测试，作者本人未能访问；文中引用的 Artificial Analysis 分数为 60，与 Gemini 4 Neon 持平，比 Grok 4.7 高 25 分，但相关基准与安全表述均来自厂商公告，尚无独立验证。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** Grok 是 SpaceXSI 自 2023 年 11 月起推出的生成式 AI 大模型系列，已集成到 X 平台、iOS/Android 应用和特斯拉车辆中。据外部报道，Grok 4.8 曾因公司用 C++ 重建训练栈而延迟数月，Grok 5 正是这一新栈的首个模型。

**「影响」** 由于 Grok 5 仅限封闭测试，外部开发者和企业目前无法直接评估其能力或接入使用；公告中的参数规模、训练时长和功耗数据可作为训练基础设施规划的参考，但需等待独立基准验证。

**「社区讨论」** Hacker News 评论者普遍认为，厂商公开参数规模、训练 token 数和功耗细节并不常见，并赞赏其重写 RL 栈以提升实验吞吐的做法。也有评论者质疑，各前沿实验室是否在收敛到相同算法与优化，还是各自找到不同路径却得到相近结果；另有用户表示，相比基准分数，他们更看重减少不必要的拒绝和更快的更新节奏。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Grok_%28chatbot%29">Grok (chatbot) - Wikipedia</a></li>
<li><a href="https://wccftech.com/elon-musk-teases-1-8t-parameter-looped-grok-model-as-bill-ackman-says-he-wouldnt-bet-against-elon-on-any-aspect-of-his-business/">Elon Musk Teases 1 . 8 T- Parameter Looped Grok Model As Bill...</a></li>

</ul>
</details>

**标签**: `#large language models`, `#reinforcement learning`, `#model architecture`, `#AI safety`, `#training infrastructure`

---

<a id="item-tech-news-2"></a>
### [nv-uefi-unlocker：在 UEFI 阶段解锁 NVIDIA GPU 配置](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

GitHub 项目 physicsdolphin/nv-uefi-unlocker 是一个用 Rust 编写的 UEFI 预驱动 NVIDIA GPU 解锁工具，可在 Windows、Linux、Hackintosh 及其他 EFI 启动系统上启用 SS、ReBAR 和 GPC/TPC 等配置。项目描述称其流程为 SEC2 scrubber → FWSEC/WPR2 → signed Booter → 通用任意 PLM 攻击 falcgen-payload，并称已在大多数 RTX 20/30/40 与 GTX 16 系列 GPU 上验证。项目页面显示总星数 7,874、当日新增 1,774 星；这些是项目自述与页面数据，并非独立测试结果。

github · physicsdolphin · 1月1日 02:43

**「背景」** 该项目通过修改操作系统和驱动加载前的 UEFI 寄存器来调整 NVIDIA GeForce GPU 的配置，其 README 将目标描述为解除 NVIDIA 的 tensor 计算性能限制。项目不捆绑 NVIDIA 固件，而是由安装脚本下载指定版本、校验后生成所需文件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker/blob/main/README.en.md">nv - uefi - unlocker /README.en.md at main...</a></li>
<li><a href="https://deepwiki.com/physicsdolphin/nv-uefi-unlocker">physicsdolphin / nv - uefi - unlocker | DeepWiki</a></li>

</ul>
</details>

**标签**: `#UEFI`, `#NVIDIA GPU`, `#Rust`, `#Hardware Hacking`, `#Systems Programming`

---

<a id="item-tech-news-3"></a>
### [Claude Desktop 被指经 Anthropic 子域向 Sift 发送明文对话标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 7.0/10

一名用户发布的本地缓存分析称，Claude Desktop 通过 Anthropic 自有子域 s-cdn.anthropic.com 向第三方欺诈检测服务 Sift 发送了明文私密对话标题、Claude 账户 ID、Mac 硬件指纹和具体对话 URL，其中标题涉及个人健康查询。该说法目前仅基于单一用户的缓存记录和其推文，所给材料中没有独立验证，也没有 Anthropic 或 Sift 的回应。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Sift 提供设备指纹与实时欺诈检测，通过收集设备信号和行为信号识别可疑访问。此次争议的焦点在于，这些数据由 Claude Desktop 经 Anthropic 域名发出，而用户称此前并不知情。

**「社区讨论」** 一名自称曾在 Sift 工作的评论者解释，Sift 的付费客户会设定欺诈标记阈值，触发后可能要求额外身份验证，但他明确表示不站队。另有评论者认为，只要存在遥测就应假定所有数据都会被收集，并建议对本地数据加密以降低泄露后的可用性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sift.com/blog/introducing-formulas-and-device-fingerprinting/">Introducing Sift Science Formulas and Device Fingerprinting - Sift</a></li>
<li><a href="https://www.consentstack.io/vendors/sift-science">Sift Science ( sift .com) - Device Fingerprint &amp; Fraud Consent Info</a></li>

</ul>
</details>

**标签**: `#AI privacy`, `#security`, `#Claude`, `#telemetry`, `#tracking`

---

<a id="item-tech-news-4"></a>
### [unkernel：将 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Pooya Parsa 发布了 unkernel，一个将真实 Linux 内核编译为 WebAssembly 的开源项目，系统调用由以原生 WASM 运行的内核直接处理。配套的 unkernel-rs 提供 Rust 和 Python 包，使用 Wasmtime 运行 Linux 7.x 微虚拟机；作者给出的示例在 aarch64 上返回 Linux 7.3.4+。项目于 11 月启动，目前仍处于早期阶段，作者称其在浏览器中运行良好，并看好其作为服务端代码沙箱的潜力。

rss · Simon Willison · 12月31日 23:47

**「背景」** 此前在 WebAssembly 中运行 Linux 的常见方案是 v86，它模拟整台计算机；unkernel 则让内核本身以原生 WASM 运行并直接处理系统调用，作者称这种机制更小、更快。外部资料显示，Steve Faulkner 的 computerplease 已使用 unkernel 在 Cloudflare Durable Objects 中运行 Linux 环境。

**「影响」** 对希望隔离不可信代码的开发者而言，unkernel-rs 提供了通过 Python 或 Rust 启动 Linux 微虚拟机的入口，作者也将其视为服务端沙箱的候选方案；但项目尚处早期，实际隔离强度和稳定性仍需验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ai.satyajit.si/articles/linux-in-a-browser-tab">Linux in a browser tab: unkernel compiles the kernel to wasm and...</a></li>
<li><a href="https://computerplease.dev/">Computer , please . — computerplease .dev</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Linux`, `#sandboxing`, `#virtualization`, `#open source`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [大科技公司的道德迷宫：理解激励而非道德评判](https://seangoedecke.com/moral-mazes/) ⭐️ 6.0/10

rss · Sean Goedecke · 1月1日 00:00

**「背景」** 作者认为，许多工程师误以为只要工作“正确”、符合公司价值观或技术上有难度，就会得到回报；但大型组织中的实际行为往往由管理者的激励、风险分配和沟通规范决定，而不是由抽象的道德原则决定。

**「方案」** 作者借用罗伯特·杰克尔的《道德迷宫》，主张先研究公司“实际如何运作”，再倒推个人策略。核心规则是“做经理想要的事”：与其问工作是否善良或技术是否漂亮，不如问经理及其上级被什么激励、自己的工作如何与之连接，以及经理是否理解这种连接。作者还指出，层级会“把细节向下推、把功劳向上拉”，这既让一线人员获得决策权，也把风险转移给他们；因此高级工程师常被期待在技术不确定时替管理者承担判断风险。与此同时，管理者需要不断使用“企业话术”包装项目，而熟悉这套话术的人能识别其真实含义，从而减少被欺骗感。杰克尔所说的“舒适感”则决定管理者是否信任某人、是否愿意直说或暗示；能理解共同激励的人更容易成为合作者，否则可能被视为工具或麻烦。作者承认这些动态并非完全支配一切，也认为道德迷宫无法彻底消除，但可以通过文化设计尽量减少。

**「启示」** 作者的核心结论是：大型组织中的“迷宫”是协调数千人时难以避免的副产品，与其道德化地谴责，不如理解激励、风险转移和沟通规范，并在此基础上尽量减少其负面影响。

**标签**: `#organizational behavior`, `#tech workplace`, `#management`, `#incentives`, `#corporate culture`

---
{% endraw %}
