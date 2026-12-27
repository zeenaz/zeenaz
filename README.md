![Quantum Cat Wand · 量子逗猫棒 — Zeena Cat inspects a game inventory](assets/quantum-cat-wand.png)

# Zeena Zhang (Yujie Zhang)

**Full-stack maker working across AI, software, hardware, and games.** I build in public as **[Quantum Cat Wand](https://www.youtube.com/@quantumcatwand)** and study how people work with AI.

**我是 Zeena，全栈创作者，横跨 AI、软件、硬件与游戏。** 我在「量子逗猫棒」分享作品和开发过程，也研究人和 AI 如何协作。

Melbourne, Australia · [X](https://x.com/zeenazhangya) · [YouTube](https://www.youtube.com/@quantumcatwand) · [itch.io](https://zeenaz.itch.io) · [Hugging Face](https://huggingface.co/zeenaz) · [Website](https://zeenaz.github.io)

## Research · 代码跑通了，改得动吗？

While making [*The Worm’s Memoirs*](https://straychickenproductions.itch.io/the-worms-memoirs), our three-person team used AI to write code that worked. When a bug turned up, we had to ask AI to explain the state machines in our own game.

做[《虫君的回忆》](https://zeenaz.itch.io/the-worms-memoirs-zh)时，我们三个人借助 AI 写出了能跑的代码。可一出 bug，我们连游戏里的状态机都理不清，还得回头去问 AI。

I call the gap between what we can build with AI and what we can maintain on our own **comprehension debt**. I studied three months of our work, from 157 Jira tasks to 333 commits, and proposed [CIGDI](https://zeenaz.itch.io/the-cigdi-framework-an-ai-powered-workflow-for-indie-devs), a seven-stage workflow for small teams.

我把这种「做得出来，却没把握自己维护」的落差叫作**理解债务**。我复盘了三个月的开发记录，提出了 CIGDI 七阶段工作流，让团队在关键节点决定做什么、花多久、何时停下来检查。

**[Beyond Technical Debt: How AI-Assisted Development Creates Comprehension Debt in Resource-Constrained Indie Teams](https://arxiv.org/abs/2512.08942)**<br>
Yujie Zhang · arXiv:2512.08942 [cs.HC] · October 2025 · [Hugging Face Papers](https://huggingface.co/papers/2512.08942) · [Read the story / 通俗版](https://huggingface.co/blog/zeenaz/beyond-technical-debt)

<details>
<summary><strong>Selected citations · 三篇引用这项研究的文章</strong></summary>

- **Agentic loops · 智能体循环** — P. P. Ray, [*Loop Engineering for Agentic Software Systems*](https://doi.org/10.1111/exsy.70442), *Expert Systems* 43(11), 2026. The review identifies comprehension debt as a risk of running agents in loops. 综述把理解债务列为智能体循环的风险之一。
- **Accessible AI practice · 无障碍与 AI 协作** — S. Madan, S. Surabiyil Bindu, V. Pimenova, E. Seehorn & V. Potluri, [*Reflections and Recommendations on AI Adoption Practice from a Mixed-Ability Research Group*](https://arxiv.org/abs/2607.22886), [ACM ASSETS ’26](https://doi.org/10.1145/3797867.3832767). [Section 4](https://arxiv.org/html/2607.22886v1#S4) discusses how incentives to generate more code can overload teams. 第 4 节讨论鼓励多生成代码可能带来的技术和认知负担。
- **Readable optimization plans · 可读的优化方案** — J. Klepl, M. Brabec & M. Kruliš, [*Effect of Abstractions and Prompting Strategies on LLM-Guided High-Performance Optimizations*](https://arxiv.org/abs/2608.08085), preprint, 2026. [Section 3](https://arxiv.org/html/2608.08085v2#S3) asks whether a readable plan could help developers understand the changes an LLM makes. 第 3 节提出，先写出人能读懂的优化方案，或许有助于缓解理解债务。

</details>

## Games & prototypes · 游戏与原型

🥉 **[Fish-Dang Bot: Rolling Laud](https://zeenaz.itch.io/fish-dang-rolling-laud)** · [Hugging Face Open Source AI Game Jam 2023](https://huggingface.co/blog/game-jam-first-edition-results)

I produced this game about a mechanical fish that thinks it’s a dung beetle. Our team placed **[3rd overall out of 88 entries](https://itch.io/jam/open-source-ai-game-jam/rate/2162974)**.<br>
我担任这款游戏的制作人。玩家操控一条认定自己是蜣螂的机械鱼，捡球、扔球，再借球起跳。我们的作品在首届比赛的 88 款参赛游戏中获得 **综合第 3 名**。

- **[The Worm’s Memoirs · 虫君的回忆](https://straychickenproductions.itch.io/the-worms-memoirs)** — Look after a crumbling house and break out of a daily routine. 照料一栋日渐破败的房子，试着打破日常循环。[Gameplay / 实机录像](https://www.youtube.com/watch?v=nxi7KZRwzAk)
- **[Witch-Pot · 动物魔药店](https://zeenaz.itch.io/witch-pot)** — Your everyday keystrokes and mouse movements grow herbs for a desktop potion shop. 平时打字、移动鼠标就能攒药材，回来时挑个配方，熬一锅药。
- **[Scrum Meeting Simulation](https://zeenaz.itch.io/scrum-meeting-simulation)** — I turned a team stand-up into a playable prototype. 我把站会做成了游戏。

[More games / 更多游戏](https://zeenaz.itch.io) · [Free pixel cat / 免费像素猫素材](https://zeenaz.itch.io/free-pixel-animation-cat-6-loops)

## Software & open source · 软件与开源贡献

**Nous Research · Hermes Agent** · [PR #24318 (open)](https://github.com/NousResearch/hermes-agent/pull/24318) · [Issue #24319](https://github.com/NousResearch/hermes-agent/issues/24319)<br>
I proposed a converter that turns Markdown replies into native Feishu/Lark rich-text `post` messages and added regression tests.<br>
我提交了 Markdown 转飞书原生富文本的方案和回归测试，解决回复里直接显示格式标记的问题。

**OmniRoute** · [Issue #22613](https://github.com/cheaper-inference/OmniRoute/issues/22613) · [Proposed fix #22614](https://github.com/cheaper-inference/OmniRoute/pull/22614)<br>
I traced a dashboard crash to a missing `media.kinds.llm` key in all 67 locale files and proposed a fix.<br>
我排查了仪表盘崩溃的原因，发现 67 个语言包都缺少同一个翻译键，并提交了修复建议。

**[Cursor + GitHub + Unity Workshop](https://github.com/zeenaz/Workshop-Cursor-GitHub-01)**<br>
A starter project for learning Cursor and GitHub workflows while building a 2D Unity game.<br>
我把 Cursor 和 GitHub 协作流程放进一个 Unity 2D 游戏原型，供工作坊学员上手练习。

## Follow along · 主页与频道

[Hugging Face collection](https://huggingface.co/collections/zeenaz/zeenas-work) · Research & writing / 研究与文章<br>
[YouTube @quantumcatwand](https://www.youtube.com/@quantumcatwand) · Devlogs & demos / 开发日志与演示<br>
[X @zeenazhangya](https://x.com/zeenazhangya) · Work in progress / 开发动态<br>
[itch.io](https://zeenaz.itch.io) · Games, tools & free assets / 游戏、工具与免费素材
