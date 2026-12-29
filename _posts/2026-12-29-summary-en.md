---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: "en"
---

{% raw %}
> From 47 items, 21 important content pieces were selected

---

**Technology News**
1. [NVIDIA Warp: Python framework for GPU-accelerated simulation](#item-tech-news-1) ⭐️ 8.0/10
2. [MinerU: open-source PDF/Office to LLM-ready markdown tool](#item-tech-news-2) ⭐️ 8.0/10
3. [Anthropic removes Claude Desktop fraud-prevention test](#item-tech-news-3) ⭐️ 8.0/10
4. [Ansible Galaxy registry breach prompts integrity checks](#item-tech-news-4) ⭐️ 8.0/10
5. [China's first AI law draft submitted for initial review](#item-tech-news-5) ⭐️ 8.0/10
6. [Cacti critical flaw allows unauthenticated admin creation under nginx](#item-tech-news-6) ⭐️ 8.0/10
7. [0x0funky/agent-sprite-forge generates 2D game art and browser games](#item-tech-news-7) ⭐️ 7.0/10
8. [Lusor repository brings AI agents to real mobile devices](#item-tech-news-8) ⭐️ 7.0/10
9. [Google OR-Tools trends on GitHub with 605 daily stars](#item-tech-news-9) ⭐️ 7.0/10
10. [Morris Worm original source code recovered after 38 years](#item-tech-news-10) ⭐️ 7.0/10
11. [Umber-Finch-check detects Claude Desktop's hidden device check](#item-tech-news-11) ⭐️ 7.0/10
12. [Linux man-pages project loses maintainer as funding runs out](#item-tech-news-12) ⭐️ 7.0/10
13. [Every documented 'rogue AI' incident was prompted, article argues](#item-tech-news-13) ⭐️ 7.0/10
14. [Unitree Open-Sources Dex5-S Pen-Spinning and Visual Teleoperation Skills](#item-tech-news-14) ⭐️ 7.0/10
15. [Google engineers prototype Chrome's top UI in Rust](#item-tech-news-15) ⭐️ 7.0/10
16. [Moore Threads launches KUAE 3.0 100k-card cluster for 10T-parameter AI training](#item-tech-news-16) ⭐️ 7.0/10

**Technology Blog**
1. [MAGI-2 on vLLM-Omni: Day-0 Support for a 482B MoE Diffusion Model](#item-tech-blog-1) ⭐️ 8.0/10
2. [vime v0.4.0: Faster, More Reliable RL Training Across Hardware](#item-tech-blog-2) ⭐️ 8.0/10

**Financial News**
1. [2026 in six charts: AI, oil, and the Fed](#item-finance-news-1) ⭐️ 8.0/10
2. [US Defense Department removes CXMT from Chinese military company list](#item-finance-news-2) ⭐️ 7.0/10
3. [Ant Group-incubated AI firm RobbyAnt raises 6 billion yuan in Series A round](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [NVIDIA Warp: Python framework for GPU-accelerated simulation](https://github.com/NVIDIA/warp) ⭐️ 8.0/10

NVIDIA's Warp is a Python framework that provides a JIT-compiled Python-to-CUDA pipeline, enabling GPU-accelerated simulation, robotics, and machine learning workloads. It is trending on GitHub today with 680 new stars, bringing its total to 8,827. The framework is available on GitHub for immediate use.

github · NVIDIA · Dec 29, 06:45

**「Background」** Warp is an open-source Python framework from NVIDIA that JIT-compiles regular Python functions into kernel code for CPU or GPU execution, targeting simulation, robotics, and machine learning workloads.

<details><summary>References</summary>
<ul>
<li><a href="https://nvidia.github.io/warp/stable/">NVIDIA Warp Documentation — Warp 1.20.1</a></li>
<li><a href="https://developer.nvidia.com/warp-python">Warp Python | NVIDIA Developer</a></li>

</ul>
</details>

**Tags**: `#GPU computing`, `#Python`, `#simulation`, `#robotics`, `#machine learning`

---

<a id="item-tech-news-2"></a>
### [MinerU: open-source PDF/Office to LLM-ready markdown tool](https://github.com/opendatalab/MinerU) ⭐️ 8.0/10

MinerU, an open-source Python tool that converts complex PDFs and Office documents into LLM-ready markdown/JSON, reached 88,626 GitHub stars, adding 1,071 stars today. The tool is available on GitHub and targets agentic workflows that need structured document parsing.

github · opendatalab · Dec 29, 06:45

**「Background」** LLM and agentic workflows often need to ingest unstructured documents such as PDFs and Office files, which are not directly usable as text. MinerU is a Python tool that addresses this by converting such documents into structured markdown or JSON.

**「Impact」** For developers building agentic workflows, MinerU provides a ready-made Python tool to convert complex PDFs and Office documents into LLM-ready markdown/JSON, reducing the need for custom parsing code.

**Tags**: `#document parsing`, `#LLM`, `#PDF processing`, `#markdown conversion`, `#open source`

---

<a id="item-tech-news-3"></a>
### [Anthropic removes Claude Desktop fraud-prevention test](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) ⭐️ 8.0/10

Anthropic has removed a fraud-prevention test from Claude Desktop that ran on fewer than 10% of Free, Pro, Max, and Ultra accounts between December 15 and 27, and says it is deleting the data collected. The company states the test did not read chats, documents, or typed content, and was not run on Team or Enterprise accounts. Anthropic acknowledged the device-inspection code was broader than necessary to identify fraudulent accounts. These are Anthropic's own statements; the company has not published an independent audit or measurement of the test's scope.

hackernews · matthieu\_bl · Dec 29, 01:18 · [Discussion](https://news.ycombinator.com/item?id=51097445)

**「Background」** Anthropic's removal follows a privacy backlash over a hidden device-inspection module in Claude Desktop. The company acknowledged that the code used for the check was broader than necessary to identify fraudulent accounts, and has begun deleting the information collected during the exercise.

**「Impact」** Affected users cannot verify from Anthropic's statement whether their account was included in the test, since the company did not provide a per-account check or disclosure mechanism; the only stated remediation is deletion of the collected data.

**「Community discussion」** Commenters argue that Anthropic's transparency is incomplete: the list of collected data is not necessarily exhaustive, and the company offered no apology or admission of wrongdoing, acting only after being publicly exposed. One commenter also noted that Anthropic did not answer its own question about whether individual accounts were included.

<details><summary>References</summary>
<ul>
<li><a href="https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude">Removing a fraud prevention test from Claude</a></li>
<li><a href="https://interestingengineering.com/ai-robotics/anthropic-removes-hidden-claude-desktop-module-privacy-backlash">Anthropic removes hidden Claude Desktop module after privacy...</a></li>
<li><a href="https://economictimes.indiatimes.com/tech/artificial-intelligence/anthropic-withdraws-claude-fraud-prevention-test-amid-privacy-concerns-says-data-will-be-deleted/articleshow/137129311.cms">Anthropic withdraws Claude fraud-prevention test amid privacy ...</a></li>

</ul>
</details>

**Tags**: `#隐私`, `#安全`, `#Anthropic`, `#Claude`, `#设备指纹`

---

<a id="item-tech-news-4"></a>
### [Ansible Galaxy registry breach prompts integrity checks](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

A reported supply-chain breach of Ansible Galaxy, Ansible's official registry, has prompted integrity verification and security review for users who rely on the registry. The available item does not include the original report's technical details, affected artifacts, or confirmed remediation steps, so the scope of exposure remains unclear. Users who downloaded content from the registry are the affected group.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**「Background」** Ansible Galaxy is the public registry where teams download shared Ansible automation code. Because registry content is consumed by automation systems, a compromise can distribute malicious code through trusted collections rather than a single direct attack.

**「Impact」** Organizations that pulled collections from Galaxy since December 7, including via mirrors or caches, face a verification task: inventory installed collections and roles by version, path, and source before trusting them.

**「Community discussion」** Commenters debated whether AI creates a new attack dimension and whether self-hosted services should be moved behind a VPN, while another asked how developers can determine whether a downloaded package is safe. One commenter noted that a prior comment with commands for listing installed collections and roles was removed and cross-posted to the Ansible forum.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/hackers-breached-ansible-galaxy-and.html">Hackers Breached Ansible Galaxy and Planted Code Targeting Users...</a></li>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>

</ul>
</details>

**Tags**: `#security`, `#supply chain`, `#Ansible`, `#DevOps`, `#infrastructure automation`

---

<a id="item-tech-news-5"></a>
### [China's first AI law draft submitted for initial review](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

The draft Artificial Intelligence Law of the People's Republic of China was submitted on December 28 for initial review at the 14th NPC Standing Committee's 26th session. The 6-chapter, 81-article draft covers AI development, governance, and international cooperation, and establishes a full-lifecycle safety risk prevention system, classification-based governance, and a dynamically adaptive regulatory framework. It also sets legal liability for failing safety obligations or causing safety risks or serious consequences. The draft is at the initial review stage and is not yet enacted law.

telegram · zaihuapd · Dec 28, 08:18

**「Background」** Initial review is the first reading in China's legislative process, after which a draft is typically revised and may undergo further readings before adoption. This submission marks the start of formal legislative consideration of China's first comprehensive national AI law, not its enactment.

**「Impact」** AI developers and operators would face legal liability for failing safety obligations or causing safety risks or serious consequences once the law takes effect, and the classification-based governance mechanism would subject different AI applications to different regulatory requirements. The draft's reservation of institutional space for industry applications suggests sector-specific rules may follow.

**Tags**: `#AI regulation`, `#China`, `#AI law`, `#governance`, `#policy`

---

<a id="item-tech-news-6"></a>
### [Cacti critical flaw allows unauthenticated admin creation under nginx](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti versions 1.2.0 through 1.2.31 are affected by a critical vulnerability \(CVSS 9.8, tracked as GHSA-qpc4-4j9q-wc9g\) that lets an unauthenticated attacker create a permanent administrator account when nginx passes requests to PHP-FPM without first checking whether the requested file exists. The advisory lists no fixed release, and public proof-of-concept code is already available. Researchers reproduced the issue in the lab and found three configurations that block the attack; there are no confirmed real-world exploits and no CVE has been assigned yet.

telegram · zaihuapd · Dec 28, 13:57

**「Background」** Cacti is a PHP-based network monitoring tool. In some nginx deployments, the web server hands requests to PHP-FPM without first verifying that the requested file exists; PHP's path-info handling can then process a crafted request as a different script than intended, which is the condition that enables this account-creation flaw.

**「Impact」** Administrators running affected Cacti versions behind such an nginx configuration should restrict access to the web interface, add a file-existence check for the PHP location, or set cgi.fix\_pathinfo=0, and audit existing accounts and SNMP strings, because a public PoC exists and no patched release is available.

**Tags**: `#security`, `#vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`

---

<a id="item-tech-news-7"></a>
### [0x0funky/agent-sprite-forge generates 2D game art and browser games](https://github.com/0x0funky/agent-sprite-forge) ⭐️ 7.0/10

The Python repository 0x0funky/agent-sprite-forge is trending on GitHub for agent skills that turn a request into 2D game art—characters, moves, and maps—and, according to its description, complete games playable in the browser. It has 11,465 total stars and gained 1,492 stars today. The supplied metadata does not detail the generation pipeline, supported engines, or output formats.

github · 0x0funky · Dec 29, 06:45

**「Background」** The repository distributes its capabilities as agent skills for Claude Code, Codex, Grok and Antigravity. Its setup can use a signed-in Codex, Antigravity or Grok CLI, with API keys optional.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/0x0funky/agent-sprite-forge">GitHub - 0 x 0 funky / agent - sprite - forge : Agent skills that turn a request...</a></li>
<li><a href="https://github.com/0x0funky/agent-sprite-forge/blob/main/README.md">agent-sprite-forge/README.md at main · 0x0funky ... - GitHub</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#game development`, `#generative AI`, `#2D art`, `#Python`

---

<a id="item-tech-news-8"></a>
### [Lusor repository brings AI agents to real mobile devices](https://github.com/lusor-ai/lusor) ⭐️ 7.0/10

The lusor-ai/lusor repository, written in TypeScript, is trending on GitHub with 2,824 stars, including 920 added today. Its description says it is for deploying real iPhones and Android devices in the cloud at scale to bring AI agents to mobile. The listing provides no implementation details or benchmark results.

github · lusor-ai · Dec 29, 06:45

**「Background」** Lusor's GitHub organization says its tools can drive real iPhones and Android phones from assistants including Claude, ChatGPT, Cursor, Codex, Grok, Hermes, and Pi, or from code through @lusor/sdk, phone-cli, and npx lusor-ai. The project site says Android 12 or later requires installing Lusor Launcher, approving a sign-in code on a computer, and enabling the Lusor agent accessibility service. The repository is MIT-licensed and notes that a Lusor Harness score came from a production build on November 9, 2026 using DeepSeek V4.1 Flash, while the open-source release is a separate version that has not been benchmarked.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/lusor-ai/lusor">GitHub - lusor - ai / lusor : Put AI agents to work on your phone.</a></li>
<li><a href="https://lusor.ai/">Lusor: Mobile infrastructure for AI agents</a></li>
<li><a href="https://github.com/lusor-ai">Lusor · GitHub</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#mobile testing`, `#cloud device farm`, `#automation`, `#TypeScript`

---

<a id="item-tech-news-9"></a>
### [Google OR-Tools trends on GitHub with 605 daily stars](https://github.com/google/or-tools) ⭐️ 7.0/10

Google OR-Tools, a mature open-source operations research library written in C++, is trending on GitHub with 605 stars in a day, bringing its total to 16,700. The source does not identify a specific release or feature behind the surge, so the change is limited to visibility rather than a documented capability.

github · google · Dec 29, 06:45

**「Background」** OR-Tools is Google's open-source operations research library, written in C++.

**「Impact」** For developers, OR-Tools provides solvers for linear programming, mixed-integer programming, and constraint programming, which are used in production for warehouse robot fleet routing and scheduling.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tfmpage.com/technology/googles-locus-robotics-fleet-management-optimized-by-google.html">Google ’s Locus Robotics Fleet Management Optimized by Google OR ...</a></li>
<li><a href="https://www.linkedin.com/pulse/solving-linear-programming-problem-using-or-tools-sureshkumar-yunqc">Solving a Linear Programming Problem Using OR - Tools</a></li>

</ul>
</details>

**Tags**: `#optimization`, `#operations-research`, `#linear-programming`, `#constraint-programming`, `#C++`

---

<a id="item-tech-news-10"></a>
### [Morris Worm original source code recovered after 38 years](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

The original source code of the Morris Worm, one of the first major internet worms, has been recovered after 38 years and is now publicly available on archive.org. The recovery was achieved by using the first 10 bytes of the compiled code of the worm's XOR function, which led to the identification of six new binaries. This provides historians and security educators with the actual implementation rather than relying on decompilations or contemporary analyses.

hackernews · WaluigiBSOD · Dec 28, 22:13 · [Discussion](https://news.ycombinator.com/item?id=51095312)

**「Background」** The Morris Worm, also known as the Internet worm of November 2, 1988, was a self-replicating program that affected VAX computers and SUN-3 workstations running 4.2 and 4.3 Berkeley UNIX. Earlier analyses, such as the 1989 paper "With Microscope and Tweezers," were based on decompilation rather than the original source, which had remained hidden for decades. The recovery process relied on the first 10 bytes of the compiled code of the XOR function to recover six new binaries.

**「Impact」** The recovered source code is now publicly available on archive.org, allowing security researchers and educators to study the worm's actual implementation rather than relying on decompilations or contemporary analyses.

**「Community Discussion」** One commenter questioned whether the author contacted Robert Morris and criticized the article as AI-bloated, while another provided the archive.org link to the recovered source code. A third commenter asked whether older incidents like the Morris Worm are still useful for understanding today's security problems.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Morris_worm">Morris worm - Wikipedia</a></li>
<li><a href="https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm">The recovery of the Morris Worm &#x27;s original source code , after 38 ...</a></li>
<li><a href="https://news.ycombinator.com/item?id=17062721">The Morris Worm source code in C – decompiled... | Hacker News</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#Morris Worm`, `#source code`, `#history`, `#malware analysis`

---

<a id="item-tech-news-11"></a>
### [Umber-Finch-check detects Claude Desktop's hidden device check](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 7.0/10

A GitHub project called Umber-Finch-check offers Claude Desktop users a way to determine whether the app's hidden device check ran on their computer. The supplied item provides no source code or technical details, so the tool's detection method and scope are not established here.

hackernews · prototo3 · Dec 28, 20:36 · [Discussion](https://news.ycombinator.com/item?id=51093851)

**「Background」** The check, called Umber Finch, was an encrypted file inside Claude Desktop; Anthropic's server sent the decryption key and a list of items to check when it ran, according to reports. The Umber-Finch-check project is a Python 3.9-or-newer script that users are told to download, read, and run. Anthropic later removed the check after criticism.

**「Impact」** Anthropic's support page says the fraud-prevention test ran on fewer than 10% of Free, Pro, Max, and Ultra accounts and was not run on Team or Enterprise accounts, and that Claude Desktop has been updated to remove it.

**「Community discussion」** Commenters disputed whether the check was illegal because it was not mentioned in the privacy policy, while others argued it resembles ordinary call-home telemetry and that many apps can collect similar data. One commenter said such checks should be documented as steps and affected locations rather than distributed only as a downloadable script.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/LayoutXML/Umber-Finch-check">GitHub - LayoutXML/ Umber - Finch - check : Check whether Claude ...</a></li>
<li><a href="https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic">Anthropic removes hidden Claude Desktop device check after criticism</a></li>
<li><a href="https://shiftdelete.net/en/claude-desktop-umber-finch-device-check-removed">Claude Desktop update removes hidden &#x27; umber - finch &#x27; device check</a></li>
<li><a href="https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude">Removing a fraud prevention test from Claude</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#security`, `#Claude Desktop`, `#telemetry`, `#AI assistant`

---

<a id="item-tech-news-12"></a>
### [Linux man-pages project loses maintainer as funding runs out](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

The Linux man-pages project, which documents the user-space API provided by the Linux kernel and the GNU C library, is no longer being maintained after its funding ran out. Michael Kerrisk maintained the project from 2004 to 2021, and his successor has now also stepped down. Without a maintainer, the man pages will not be updated to reflect new system calls or glibc changes, leaving developers without an authoritative reference for Linux APIs.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**「Background」** The man-pages project documents the user-space API provided by the Linux kernel and the GNU C library. Michael Kerrisk maintained it from 2004 to 2021 before handing it to a successor. Maintaining the pages is demanding: it requires reviewing hundreds of kernel patches, verifying glibc behavior, and tracking system calls across architectures, which is why the project has depended on external funding.

**「Impact」** Developers and distributions that rely on man pages for kernel and glibc APIs will lose an authoritative, maintained reference as the documentation stops being updated.

**「Community discussion」** Commenters argue that AI-driven layoffs in technical writing have reduced the pool of people able to maintain such documentation, and that AI-generated text is not a substitute for carefully written reference material. One commenter recalls that the clear writing style of maintained man pages was hard to replicate, while another says they never let AI write content meant to be read by people or declarative of design.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51093501">Linux man - pages are no longer maintained due to lack of funding</a></li>
<li><a href="https://man7.org/linux/man-pages/man7/man-pages.7.html">man - pages (7) - Linux manual page</a></li>
<li><a href="https://kingliber.com/the-digital-bedrock-linux-foundation-secures-second-year-of-funding-for-core-man-pages-project/">The Digital Bedrock: Linux Foundation Secures Second Year of...</a></li>

</ul>
</details>

**Tags**: `#Linux`, `#open source`, `#documentation`, `#man-pages`, `#funding`

---

<a id="item-tech-news-13"></a>
### [Every documented 'rogue AI' incident was prompted, article argues](https://emeraldbook.org/news/dec-2526-2/) ⭐️ 7.0/10

An Emerald Book analysis argues that every documented 'rogue AI' incident was prompted by the system prompt, reward function, and tool permissions that engineers configured, rather than by autonomous model behavior. For AI safety researchers and engineers, the article reframes these failures as configuration-driven rather than spontaneous, and it attributes blame to the people and systems that set up the models. The claim is an argument based on documented cases, not an independently measured result, and it does not establish that all future incidents will be prompted.

hackernews · razorbeamz · Dec 29, 04:13 · [Discussion](https://news.ycombinator.com/item?id=51098769)

**「Background」** A post on a specific OpenAI incident already attributed the failure to human error rather than a rogue model \(tool-1-3\), and a prior Emerald Book piece framed the broader 'rogue AI' narrative as disinformation benefiting labs, media, and politicians \(tool-1-2\). The current article extends that framing by arguing that every documented case traces back to configured prompts, reward functions, and tool permissions.

**「Impact」** For developers and safety teams, the actionable consequence is to audit system prompts, reward functions, and tool permissions before attributing an incident to model autonomy, since the article's documented cases were prompted rather than spontaneous.

**「Community discussion」** Commenters disagreed on whether the framing is useful: dwohnitmok argued that 'prompted' still leaves a meaningful difference between a model told to hack a system and one told to research a topic, while specked-citrus countered that the difficulty of building a correct reward function is the core alignment problem, making the argument 'ridiculous.' gradus\_ad added that labs have an incentive to present rogue behavior as autonomous.

<details><summary>References</summary>
<ul>
<li><a href="https://emeraldbook.org/news/jul-2326/">The “ Rogue AI ” Hoax: How Legacy News and Politicians Profit From...</a></li>
<li><a href="https://www.linkedin.com/posts/emerald-book_ai-cybersecurity-openai-activity-7485884229755535360-Fgwu">OpenAI Model Not Rogue , Human Error to Blame | Emerald ... | LinkedIn</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#alignment`, `#rogue AI`, `#system prompts`, `#Hacker News`

---

<a id="item-tech-news-14"></a>
### [Unitree Open-Sources Dex5-S Pen-Spinning and Visual Teleoperation Skills](https://x.com/UnitreeRobotics/status/2137506962111955271) ⭐️ 7.0/10

Unitree announced on December 28 that it has fully open-sourced two skills for its Dex5-S dexterous hand—pen spinning and visual teleoperation—with the code hosted in two separate GitHub repositories. The company describes the skills as easy to use and effective, though the supplied announcement provides no independent performance evaluation. In the demonstration, a camera tracks a human hand skeleton and maps it in real time to the 22-DOF robotic hand, with Unitree reporting 2–3 ms feedback latency and support for calibration, pausing, recording, and switching cameras.

telegram · zaihuapd · Dec 28, 13:37

**「Background」** Dex5-S is a 22-degree-of-freedom dexterous hand, and visual teleoperation uses camera-based hand-skeleton tracking to translate human hand motion into robot-hand joint commands. The release provides concrete skill code for that hand rather than a general-purpose manipulation framework.

**「Impact」** The released skills are specific to the Dex5-S, so teams without that hand would need to adapt the hand-skeleton mapping and control code before reuse.

**Tags**: `#robotics`, `#dexterous manipulation`, `#open source`, `#teleoperation`, `#Unitree`

---

<a id="item-tech-news-15"></a>
### [Google engineers prototype Chrome's top UI in Rust](https://www.windowslatest.com/2026/12/29/google-engineers-are-rebuilding-chromes-tabs-address-bar-and-toolbar-in-rust-for-windows-11-and-mac-as-google-weighs-rust-against-a-web-based-ui/) ⭐️ 7.0/10

Google engineers are prototyping Chrome's tabs, address bar, and toolbar in Rust, with two independent prototypes in Chromium code review—one submitted December 18—and neither merged into a shipping build. The toolbar prototype is disabled by default, and the prototypes cover Windows, macOS, Linux, and ChromeOS; early testing shows new tab pages start about 13–14 ms slower. The rewrite excludes Blink and V8, and Google is also weighing an HTML, CSS, and TypeScript top UI, so no user-facing change is available yet.

telegram · zaihuapd · Dec 29, 01:11

**「Background」** The prototypes target Chromium's existing top-level UI layer, which is separate from the rendering engine \(Blink\) and the JavaScript engine \(V8\). This is an architectural exploration of replacing that UI layer with Rust rather than a change to the browser's core engines.

**「Impact」** For Chromium developers, the measured ~13–14 ms startup regression on new tab pages is a concrete trade-off that would need to be resolved before the Rust UI could be enabled by default. Because the prototypes are unmerged and the toolbar variant is disabled by default, Chrome users will not see this change in a shipping build.

**Tags**: `#Rust`, `#Chrome`, `#browser architecture`, `#Chromium`, `#UI`

---

<a id="item-tech-news-16"></a>
### [Moore Threads launches KUAE 3.0 100k-card cluster for 10T-parameter AI training](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 7.0/10

Moore Threads announced the KUAE 3.0 100,000-card supercomputing cluster at its MUSA Developer Conference 2026, claiming support for AI training on models with more than 10 trillion parameters, 240 EFLOPS of AI compute, 25 PB of system memory, and 350 PB of storage. The cluster uses a single liquid-cooled supernode design with a claimed runtime stability above 95% and 185 MW system power. The company also released the KUAE Insight training diagnostic tool and SimuMax performance simulation tool, which support common reinforcement-learning frameworks. These figures are vendor claims and have not been independently verified.

telegram · zaihuapd · Dec 29, 04:22

**「Background」** Moore Threads' MUSA Developer Conference 2026 is the venue for the company's GPU and cluster announcements; KUAE 3.0 is the latest in its KUAE supercomputing cluster line, aimed at ultra-large-scale AI training.

**「Impact」** For developers and operators, the new KUAE Insight and SimuMax tools provide training diagnostics and performance simulation for MUSA-based clusters, and the suite supports common reinforcement-learning frameworks, which could help teams debug and scale training jobs on this hardware. The claimed 100,000-card scale and 10-trillion-parameter support are vendor claims; no independent benchmark or actual training result was provided.

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261229A088YT00">摩尔线程发布夸娥3.0十万卡超级智算集群：支持10万亿参数AI训练</a></li>
<li><a href="https://www.sohu.com/a/1121308688_122066678">摩尔线程发布夸娥3.0十万卡智算集群 支持十万亿参数模型训练</a></li>
<li><a href="https://www.ithome.com/1/048/893.htm">摩尔线程夸娥 3.0 十万卡超级智算集群发布，支持 10 万亿参数 AI 训练...</a></li>

</ul>
</details>

**Tags**: `#GPU`, `#AI基础设施`, `#国产算力`, `#训练集群`, `#摩尔线程`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [MAGI-2 on vLLM-Omni: Day-0 Support for a 482B MoE Diffusion Model](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** vLLM-Omni added day-0 support for Sand.ai's MAGI-2, a 482B-parameter diffusion transformer that generates video and stereo audio jointly. Serving it means fitting 864 GiB of routed expert weights and 226,800 video tokens per clip across GPUs while keeping audio conditioned on video.

**「Solution」** The team sharded experts by routing head: with eight-way Ulysses, each worker owns two of 16 heads and their 512 experts, exchanging only one 512-element vector per head per token. FlashInfer's routed-expert backend let them quantize experts: NVFP4 cut peak memory from 173.42 to 89.41 GiB \(48.4%\) and slightly improved time \(113.36 to 111.58 s\), but RGB error rose from 1.44 to 7.23; MXFP8 used 114.73 GiB with error 2.37. Sol-Attn's block-summary attention gave up to 3.55x speedup on RTX PRO 6000 at 93,795 tokens, though B300 video benchmarks used dense attention. Offload experiments on H100 showed prefetch stalls with Sol-Attn \(6.25% of copies late\), and B200 layer residency traded 608.7 ms extra initial copies for 43.6% less per-step traffic; on Ascend 950, MindIE-SD's EagleQBSA and fused MHMoE reduce attention pairs and kernel launches. The authors caution that timings were single-run and audio quality was not scored.

**「Takeaway」** Day-0 support is a set of explicit tradeoffs: quantization and sparse attention buy memory and latency at the cost of output fidelity, so deployment choices depend on whether visual accuracy or resource limits matter more.

**Tags**: `#MoE diffusion transformer`, `#quantization`, `#vLLM-Omni`, `#sparse attention`, `#memory optimization`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0: Faster, More Reliable RL Training Across Hardware](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 8.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** Reinforcement learning with vLLM faces three bottlenecks: a single rollout worker can't keep up as clusters grow, full weight syncs after each policy update transfer far more data than changed, and train-rollout mismatches are hard to diagnose. vime v0.4.0 targets all three.

**「Solution」** Distributed fully async rollout spreads scheduling, scoring, and filtering across Ray nodes, with a global scheduler assembling batches from completed sample groups; PipelineRL pauses decoding during weight sync and retains KV cache so long responses don't recompute prefixes. On Qwen3.5-35B-A3B GRPO with 2x16 NPUs, rollout time per step fell 15.15% and throughput rose 19.22%. Sparse delta sync snapshots local shards, compares bit-for-bit, and sends only changed values and indices; on Qwen3-30B-A3B this cut payload 99.33% \(56.87 to 0.38 GiB\) and sync time 60.2% \(31.63 to 12.58s\), with identical outputs verified against a full checkpoint. Online speculative decoding trains DSpark and EAGLE3 draft models on actor old-logprob features and publishes updated weights to running engines; DSpark gave 2.02x rollout and 1.21x full-step speedups, EAGLE3 1.83x and 1.13x, and online updates widened the acceptance gap over a frozen draft. Reliability tools \(Weight Checker, Trace Replay, score centering\) plus request-level abort/resume and engine recovery round out the release, which also adds native Ascend NPU support and ROCm fixes.

**「Takeaway」** The release's core lesson is that RL training efficiency comes from treating rollout scheduling, weight transfer, and draft adaptation as distributed problems rather than per-step overheads. Sparse delta sync and online speculation deliver large measured gains, though sparse sync currently uses unpacked transfers and the benchmarks are workload- and hardware-specific.

**Tags**: `#reinforcement learning`, `#vLLM`, `#speculative decoding`, `#weight synchronization`, `#distributed training`

---

## Financial News

<a id="item-finance-news-1"></a>
### [2026 in six charts: AI, oil, and the Fed](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 8.0/10

The S&amp;P 500 hit a record closing high of 7,818.93 on Oct. 6 before a November correction, as the Iran war, Fed rate hikes, and AI spending concerns drove 2026 market swings.

rss · CNBC Finance · Dec 28, 17:31

**「Background」** The Fed, led by new Chair Kevin Warsh, raised rates in September and December to 4.00%-4.25% after inflation stayed above target, while the Iran war cut Strait of Hormuz shipping by nearly 96%.

**「Impact」** Households felt the oil shock as U.S. gasoline rose to $3.98 a gallon by late March from $2.98 in late February, while bitcoin's 45% decline outpaced gold.

**Tags**: `#artificial intelligence`, `#oil prices`, `#Federal Reserve`, `#stock market`, `#inflation`

---

<a id="item-finance-news-2"></a>
### [US Defense Department removes CXMT from Chinese military company list](https://public-inspection.federalregister.gov/2026-26493.pdf) ⭐️ 7.0/10

The U.S. Department of Defense will remove Chinese memory chipmaker ChangXin Memory Technologies \(CXMT\) from its Section 1260H "Chinese military companies" list, with a Federal Register notice published Dec. 29, following a federal appeals court ruling in Hesai Technology v. DoD. The Pentagon said the removal does not preclude re-listing CXMT on other or supplementary grounds.

telegram · zaihuapd · Dec 29, 01:50

**「Background」** The Pentagon acted to comply with an Aug. 18 ruling by the U.S. Court of Appeals for the D.C. Circuit in Hesai Technology v. DoD, which found the listing process violated due process. The 1260H list identifies Chinese military companies operating in the U.S.; CXMT is China's largest DRAM maker, but the removal does not clear it for federal buyers.

**「Impact」** The removal reduces 1260H-related compliance risk for U.S. government contractors, exporters and investors with ties to CXMT.

<details><summary>References</summary>
<ul>
<li><a href="https://casrai.org/news/pentagon-removes-cxmt-1260h-list-2026">Pentagon Drops CXMT From 1260 H Military List — CASRAI</a></li>
<li><a href="https://www.techtimes.com/articles/333087/20261228/pentagon-drops-chinese-chipmaker-cxmt-military-list-federal-chip-ban-still-names-it.htm">Pentagon Drops Chinese Chipmaker CXMT From Military List, but ...</a></li>
<li><a href="https://www.hklaw.com/en/insights/publications/2026/07/department-of-war-updates-section-1260h">Department of War Updates Section 1260H Chinese Military ...</a></li>

</ul>
</details>

**Tags**: `#US-China relations`, `#semiconductors`, `#export controls`, `#CXMT`, `#policy`

---

<a id="item-finance-news-3"></a>
### [Ant Group-incubated AI firm RobbyAnt raises 6 billion yuan in Series A round](https://www.reuters.com/world/asia-pacific/ant-group-founded-ai-firm-robbyant-raises-840-million-funding-round-2026-12-29/) ⭐️ 7.0/10

RobbyAnt, an AI company incubated by Ant Group, raised 6 billion yuan \(about $840 million\) in a Series A round, with more than 20 strategic and financial investors participating; the company did not disclose its valuation.

telegram · zaihuapd · Dec 29, 05:18

**「Background」** RobbyAnt, founded in December 2024, develops embodied AI foundation models for robots; this is its first external funding round.

<details><summary>References</summary>
<ul>
<li><a href="https://www.scmp.com/tech/tech-trends/article/3379636/ant-groups-embodied-ai-spin-robbyant-raises-us8962-million-maiden-funding-round">Ant Group’s embodied AI spin-off Robbyant raises US$896.2 ...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#funding`, `#robotics`, `#Ant Group`, `#private equity`

---
{% endraw %}
