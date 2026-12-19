# Craft of Research

> A Socratic research-guide skill distilled from _The Craft of Research_ (5th Edition).

---

**Read this document in:**

- [**English**](#english)
- [**中文**](#中文)

---

<!-- ================================================================== -->
<!-- ENGLISH                                                                -->
<!-- ================================================================== -->

## <span id="english">English</span>

A Socratic research-guide skill derived from _The Craft of Research_ (5th Edition). **Research is not an assembly line for collecting facts — it is an invitation into an ongoing conversation.** The best answers do not end a dialogue; they give birth to new questions.

### What Is This

This is an AI skill — not a paper-writing tool, but a critical conversation partner. It guides with questions, critiques your ideas frankly when evidence supports it, investigates the current state of a field online, and offers candidate directions — but the decision is always yours:

- Who are you talking to, and what are they discussing?
- What can you contribute that no one else has?
- Does your argument hold? How do you convince your reader?
- What new questions does your research open up?

Three critical modes join the classic dialogue: **Online Investigation Mode** ("Where does research on X stand?" — produces a conversation map, never a ghostwritten review), **Critical Analysis Mode** ("Has this idea been done? Any hard flaws?" — four-quadrant judgment with evidence), and **Initial Directions Mode** ("Help me find candidate directions" — requires a tentative interest; never invents directions from nothing). Every mode ends with a question; every judgment carries a reason.

Works with any AI coding agent that supports custom skills — OpenCode, Claude Code, Codex, and similar tools.

![Craft of Research — English Poster](images/poster-en.png)

### The Six Dimensions

| # | Dimension | Core Question |
|---|-----------|---------------|
| 1 | **Entering the Academic Conversation** | Who are you talking to, and what are they discussing? |
| 2 | **Finding Your Creative Angle** | What can you contribute that no one else has? |
| 3 | **Building Your Argument** | Does your argument hold? How do you convince your reader? |
| 4 | **Ethics and Social Responsibility** | Who might your research affect, and what are your responsibilities? |
| 5 | **Keep Going** | What new questions does your research open up? |
| 6 | **Writing and Presenting Your Argument** | How do you make your argument meaningful to others? |

Researchers can switch freely between dimensions — no fixed order, no turn limit.

### Workflow: From Dialogue to a Research Memo

The skill guides you through three phases. Dialogue exploration builds clarity; the innovation self-check confirms readiness; a structured research memo captures the result.

![Craft of Research — Workflow (English)](images/workflow-en.png)

### How to Use

Invoke the skill with the trigger command:

```
/craft-of-research
```

Or describe your need directly. The skill activates automatically on trigger phrases:

| Trigger | What happens |
|---------|-------------|
| "I want to do research but don't know where to start" | Full dialogue, beginning at dimension 1 |
| "How do I formulate a good research question?" | Focus on dimensions 1 and 2 |
| "What's innovative about my research?" | Focus on dimension 2 |
| "Help me clarify my argument" | Focus on dimension 3 |
| "Is my research meaningful?" | "So What?" deep cascade |
| "Are there ethical issues in my research?" | Focus on dimension 4 |
| "What can I do next?" | Focus on dimension 5 |
| "I'm stuck on writing / presenting" | Focus on dimension 6 |
| "Critique my idea / has this been done / any flaws?" | Critical Analysis Mode — four-quadrant judgment with evidence |
| "Where does research on X stand / is this topic still alive?" | Online Investigation Mode — conversation map, not a ghostwritten review |
| "Help me find a research direction / give me ideas" | Initial Directions Mode — 2–3 candidate paths (needs a tentative interest) |

**Language:** Auto-detects from your input — English prompt → English mode, Chinese prompt → Chinese mode. Only asks when ambiguous.

### Project Structure

```
.
├── skills/
│   ├── SKILL.md               # Shell: auto-detect language (~54 lines)
│   ├── SKILL-zh.md            # Full Chinese version (~842 lines)
│   └── SKILL-en.md            # Full English version (~846 lines)
├── examples/
│   ├── humanities-en.md           # Sample dialogue — humanities (English)
│   ├── humanities-zh.md           # Sample dialogue — humanities (中文)
│   ├── science-en.md              # Sample dialogue — science (English)
│   └── science-zh.md              # Sample dialogue — science (中文)
├── docs/superpowers/
│   ├── plans/                     # Implementation plans
│   └── specs/                     # Design specifications
└── README.md                      # This file
```

### Examples

The `examples/` folder contains sample dialogues showing the skill in action. Each file walks through all six dimensions with a realistic researcher profile.

| Discipline | Dialogue |
|------------|----------|
| **Science** — Environmental Microbiology: "Effects of agricultural management on soil microbial communities and carbon sequestration" | [science-en.md](examples/science-en.md) |
| **Humanities** — Cultural Studies / Memory Studies: "How second-generation Chinese immigrants construct cultural identity on social media" | [humanities-en.md](examples/humanities-en.md) |

### Source

This skill is distilled from **_The Craft of Research_** (5th Edition, University of Chicago Press) by Wayne C. Booth, Gregory G. Colomb, Joseph M. Williams, Joseph Bizup, and William T. FitzGerald — one of the most widely used guides to academic research and writing ever published.

### License

This project is for educational and research purposes only.

---

<!-- ================================================================== -->
<!-- 中文                                                                   -->
<!-- ================================================================== -->

## <span id="中文">中文</span>

基于 _The Craft of Research_（第五版）的苏格拉底式研究引导技能。**研究不是收集事实的流水线，而是进入一场持续对话的邀请。** 最好的答案不是结束对话，而是催生新的问题。

### 这是什么

这是一个 AI 引导技能（skill），不是帮你写论文的工具，而是一个批判式对话伙伴。它能提问引导、能坦率批判想法、能联网调研领域现状、能给候选思路——但决定权永远在你：

- 你在和谁对话？他们在讨论什么？
- 你能贡献什么别人没有的东西？
- 你的论点站得住吗？你拿什么说服读者？
- 你的研究打开了什么新问题？

经典对话之外新增三个批判模式：**联网调研模式**（"XX 领域研究到哪了？"——产出对话地图，不代写综述）、**批判分析模式**（"这想法被做过吗？有没有硬伤？"——四象限判定，附证据与置信度）与**初步思路模式**（"帮我想想候选方向"——需要已有粗略兴趣点，绝不凭空生成方向）。每个模式都以提问收尾，每个判断都附理由。

适用于任何支持自定义技能的 AI 编程工具——OpenCode、Claude Code、Codex 等。

![Craft of Research — 中文海报](images/poster-zh.png)

### 六大对话维度

| # | 维度 | 核心问题 |
|---|------|---------|
| 一 | **进入学术对话** | 你在和谁对话？他们在讨论什么？ |
| 二 | **找到你自己的切入点** | 你能贡献什么别人没有的东西？ |
| 三 | **把论证搭起来** | 你的论点站得住吗？你拿什么说服读者？ |
| 四 | **研究的伦理与社会责任** | 谁可能受你的研究影响？你有什么责任？ |
| 五 | **持续往前走** | 这个研究打开了什么新问题？ |
| 六 | **把你的论证写出来、讲出来** | 怎么让你的论证对别人有意义？ |

研究者可以在六个维度之间自由切换，没有固定顺序，没有轮次上限。

### 工作流程：从对话到研究备忘录

技能通过三个阶段引导。对话探索建立思路清晰度；创新性自检确认就绪；结构化备忘录产出一份可归档的成果。

![Craft of Research — Workflow (中文)](images/workflow-zh.png)

### 怎么用

在支持的 AI 工具中触发命令：

```
/craft-of-research
```

或直接描述你的需求——技能会根据触发词自动激活：

| 触发 | 效果 |
|------|------|
| "我要做研究但不知道从何下手" | 完整对话，从维度一开始 |
| "如何提出好的研究问题" | 聚焦维度一、二 |
| "我的研究有什么创新点" | 聚焦维度二 |
| "帮我理清论证" | 聚焦维度三 |
| "我的研究有没有价值" | "所以呢"深度级联 |
| "我的研究有没有伦理问题" | 聚焦维度四 |
| "接下来还可以做什么" | 聚焦维度五 |
| "我的表达/写作卡住了" | 聚焦维度六 |
| "批判一下我的想法 / 这想法被做过吗" | 批判分析模式——四象限判定，附证据与置信度 |
| "XX 领域研究到哪了 / 这主题还有人做吗" | 联网调研模式——对话地图，不代写综述 |
| "帮我想想研究方向 / 给我几个思路" | 初步思路模式——2–3 条候选路径（需已有粗略兴趣点） |

**语言：** 根据你的输入自动检测——中文问题走中文，英文问题走英文。只在不确定时才弹选项。

### 项目结构

```
.
├── skills/
│   ├── SKILL.md               # 瘦壳：自动检测语言（约 54 行）
│   ├── SKILL-zh.md            # 中文完整版（约 842 行）
│   └── SKILL-en.md            # 英文完整版（约 846 行）
├── examples/
│   ├── humanities-en.md           # 示例对话 — 文科（英文）
│   ├── humanities-zh.md           # 示例对话 — 文科（中文）
│   ├── science-en.md              # 示例对话 — 理科（英文）
│   └── science-zh.md              # 示例对话 — 理科（中文）
├── docs/superpowers/
│   ├── plans/                     # 实现计划
│   └── specs/                     # 设计文档
└── README.md                      # 本文件
```

### 示例

`examples/` 文件夹包含技能的实际对话示例，每份示例围绕一个真实研究者画像跑通全部六个维度。

| 学科 | 对话 |
|------|------|
| **理科** — 环境微生物学："不同农业管理措施对土壤微生物群落与碳固定的影响" | [science-zh.md](examples/science-zh.md) |
| **文科** — 文化研究 / 记忆研究："中国移民二代如何在社交媒体上建构文化身份" | [humanities-zh.md](examples/humanities-zh.md) |

### 来源

本技能提炼自 **《The Craft of Research》**（第五版，芝加哥大学出版社），作者 Wayne C. Booth、Gregory G. Colomb、Joseph M. Williams、Joseph Bizup 和 William T. FitzGerald。这是学术界最经典的研究方法论之一，四十多年来帮助了无数研究者学会如何提出问题、构建论证、加入学术对话。

### 许可证

本项目仅用于教育和研究目的。

---

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=ctfysh/craft-of-research&type=date&legend=top-left)](https://www.star-history.com/#ctfysh/craft-of-research&type=date&legend=top-left)
