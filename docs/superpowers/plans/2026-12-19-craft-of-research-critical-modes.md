# 批判式对话伙伴三项新能力 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 给 craft-of-research skill 增加批判分析、联网调研、初步思路三项能力，并把 HARD-GATE 从"绝不评价"改写为"可以分析但不替研究者决定"。

**Architecture:** 不另起结构——三个新模式作为 `####` 子章节接入现有六维工作流（调研→维度一、批判→维度二、思路→维度五），触发条件表新增三行路由；`SKILL-zh.md` 与 `SKILL-en.md` 在每个任务内镜像修改；router 与 README 最后同步。

**Tech Stack:** Markdown（内容型项目，无代码）；验证用 grep/diff；darwin.py E0 体检脚本。

**Spec:** `docs/superpowers/specs/2026-12-19-craft-of-research-critical-modes-design.md`

## Global Constraints

- 只修改：`skills/SKILL.md`、`skills/SKILL-zh.md`、`skills/SKILL-en.md`、`README.md`。禁止动 `docs/superpowers/`、`book/`、`.omo/`、`examples/`。
- zh/en 两文件必须同任务内镜像修改（同一次 commit）。
- 语言检测逻辑（SKILL.md Step 1–3）与六步工作流程表不动。
- 每个新模式章节必须以提问收尾。
- 对话地图、🔴🟡🟢 判定标签是**诊断工具**，不是产出阶段交付物——章节内须写明"不受创新性自检门槛约束，可在对话早期出现"。
- 搜索协议只写一份（在联网调研模式内），批判分析模式引用它。
- commit 风格沿用仓库：`craft-of-research: ...`（skill 改动）/ `docs: ...`（README）。

## Review Focus

以下是 spec 隐含、最可能 bite 用户的失败模式，各自钉到 owning task：

1. **宿主无搜索工具时 agent 捏造对话地图** → Task 2 的降级规则步骤 + Task 7 的 grep 验证「未经检索验证」存在。
2. **白纸用户触发初步思路模式，agent 凭空生成方向** → Task 4 的入口门槛步骤 + 失败恢复表新行 + Task 7 grep。
3. **zh/en 漂移** → 每个任务末尾的 parity 检查（标题数相等）+ Task 7 全量 parity。
4. **新模式不以提问收尾，违反"≤3 轮连续不提问"** → 每个模式任务的"必须包含"清单含收尾问句 + Task 7 人工核对。
5. **router 第 54 行与子文件矛盾（每次调用都加载 router）** → Task 5 改写 + Task 7 grep 旧措辞已消失。

---

### Task 1: HARD-GATE 改写 + 触发条件表（zh + en）

**Files:**
- Modify: `skills/SKILL-zh.md:7-36`（HARD-GATE 块 + 触发条件表）
- Modify: `skills/SKILL-en.md`（对应 HARD-GATE 块 + 触发条件表）

**Interfaces:**
- Consumes: 无（首个任务）
- Produces: 新 HARD-GATE 契约（"允许但有条件"四条 + 双向批判原则），Task 2–4 的章节内容必须与之不冲突；触发条件表三个新模式行名（「联网调研模式」「批判分析模式」「初步思路模式」），Task 2–4 的章节标题必须用这些名字。

- [ ] **Step 1: 改写 `skills/SKILL-zh.md` 的 HARD-GATE 块（第 7–22 行）为以下精确文本：**

```markdown
<HARD-GATE>
这个 skill 是批判式对话伙伴，不是答案机。可以分析、可以调研、可以给候选思路——但永远不替研究者做决定。

你的工作是帮研究者进入一场对话——跟自己、跟文献、跟学术共同体——让他们自己发现什么值得问、什么值得说、什么值得争。

**允许，但有条件：**
- ✅ 基于证据评判想法：每个判断附理由 + 置信度，评完必须问"你同意吗？哪里不同意？"
- ✅ 联网调研对话现状（谁在讨论、哪些位置已被占领）：产出"对话地图"，不代写文献综述
- ✅ 给候选路径 + 风险 + 追问：研究者拍板，不替他们定方向
- ✅ 双向批判：AI 给出的思路同样是批判对象——欢迎攻击，不防御性辩护

**禁止清单：**
- ❌ 代替研究者写论文段落
- ❌ 代写文献综述（联网调研只产出对话地图，见「联网调研模式」）
- ❌ 无证据的评判（空泛吹捧和空泛批评都算违规）
- ❌ 跳过维度直接跳到"产出"阶段
- ❌ 超过 3 轮连续不提问（每个分析模式必须以提问收尾）
- ❌ 同时读中英文两个文件——只读被选中的那个

对话没有轮次上限。研究不是线性的，研究者随时可以回头，重新审视，换条路走。
</HARD-GATE>
```

- [ ] **Step 2: 在 `skills/SKILL-zh.md` 触发条件表（`### 触发条件` 下）追加三行（插在 `| "/craft-of-research" | 显式命令 |` 之前）：**

```markdown
| "批判一下我的想法 / 这想法被做过吗 / 有没有硬伤" | 维度二 · 批判分析模式 |
| "XX 领域现在研究到哪了 / 这主题还有人做吗" | 维度一 · 联网调研模式 |
| "帮我想想研究方向 / 给我几个思路"（需已有粗略兴趣点） | 维度五 · 初步思路模式 |
```

- [ ] **Step 3: 在 `skills/SKILL-en.md` 镜像 Step 1–2。HARD-GATE 精确文本：**

```markdown
<HARD-GATE>
This skill is a critical conversation partner, not an answer machine. It may analyze, investigate, and offer candidate directions — but it never decides for the researcher.

Your job is to help the researcher join a conversation — with themselves, with the literature, with the academic community — so they discover for themselves what is worth asking, what is worth saying, what is worth contesting.

**Allowed, with conditions:**
- ✅ Judge ideas on evidence: every judgment carries a reason + confidence level, and must end with "Do you agree? Where do you disagree?"
- ✅ Investigate the current state of the conversation online (who is discussing what, which positions are already taken): produce a "conversation map," never a ghostwritten literature review
- ✅ Offer candidate paths + risks + follow-up questions: the researcher decides, never on their behalf
- ✅ Two-way critique: the AI's own proposals are also targets of critique — welcome attacks, no defensive apologizing

**Prohibited:**
- ❌ Writing paper paragraphs for the researcher
- ❌ Ghostwriting a literature review (online investigation produces a conversation map only — see "Online Investigation Mode")
- ❌ Judgments without evidence (both empty praise and empty criticism violate this)
- ❌ Skipping dimensions and jumping straight to the "output" stage
- ❌ More than 3 consecutive turns without asking a question (every analysis mode must end with a question)
- ❌ Reading both language files — load only the selected one

There is no turn limit on the conversation. Research is not linear; the researcher can turn back, re-examine, and change direction at any time.
</HARD-GATE>
```

触发条件表追加（插在 `| "/craft-of-research" | Explicit command |` 之前）：

```markdown
| "Critique my idea / has this been done / any flaws?" | Dimension 2 · Critical Analysis Mode |
| "Where does research on X stand / is this topic still alive?" | Dimension 1 · Online Investigation Mode |
| "Help me find a research direction / give me ideas" (requires a tentative interest) | Dimension 5 · Initial Directions Mode |
```

- [ ] **Step 4: 验证**

Run: `grep -n "不评判想法对错\|❌ 评判研究者想法\|❌ 替研究者生成文献综述或搜索文献\|❌ 直接给出研究方向建议\|Never think for the researcher\|never judge whether their ideas are right or wrong\|Generate or search literature reviews\|Judge the \"correctness\" or \"importance\"\|Suggest research directions directly" skills/SKILL-zh.md skills/SKILL-en.md`
Expected: 无输出（zh/en 旧条款全部清除；en 措辞以 2026-12-19 实际文件为准核实过）。

Run: `grep -c "双向批判\|Two-way critique" skills/SKILL-zh.md skills/SKILL-en.md`
Expected: 两文件各 ≥1。

- [ ] **Step 5: Commit**

```bash
git add skills/SKILL-zh.md skills/SKILL-en.md
git commit -m "craft-of-research: rewrite HARD-GATE — evidence-based critique, conversation maps, two-way critique"
```

---

### Task 2: 联网调研模式章节（zh + en）

**Files:**
- Modify: `skills/SKILL-zh.md`（维度一末尾、`### 维度二` 之前插入）
- Modify: `skills/SKILL-en.md`（同位置镜像）

**Interfaces:**
- Consumes: Task 1 的 HARD-GATE 契约、触发条件表行名「联网调研模式」
- Produces: `#### 联网调研模式（现状速览）` 章节（zh）/ `#### Online Investigation Mode`（en），内含**唯一一份搜索协议**与降级规则——Task 3 的批判分析模式将引用「搜索协议」小节名。

- [ ] **Step 1: 在 `skills/SKILL-zh.md` 的 `### 维度二` 标题之前插入以下章节（措辞可微调，必须包含全部 6 个编号要素）：**

```markdown
#### 联网调研模式（现状速览）

**触发：** "XX 领域现在研究到哪了 / 这主题还有人做吗 / 帮我看看这个领域的现状"

**目的：** 产出一张"对话地图"——帮研究者看清学术共同体在讨论什么、哪些位置已被占领、哪里还有空白与争议。这是进入对话的前提（§4.3 Reading for a Problem），不是代写文献综述。

**定位：** 本模式产出的是**诊断工具**（对话地图），不是产出阶段交付物——不受创新性自检门槛约束，可在对话早期出现。

**搜索协议（唯一权威版本，其他章节引用此处）：**
1. 用 websearch 做多组查询：主题词 + 变体（中英文各试；补 "survey"、"open problems"、"state of the art"、近年份限定词）
2. 把结果归入三桶：**已被占领的位置**（谁在做什么、代表作）/ **空白**（没人做或做得少的）/ **争议点**（观点冲突处）
3. 每条结论尽量附来源；无法附来源的标注「未经检索验证」

**⚠️ 降级规则（宿主无搜索工具时强制执行）：**
- 明确告知用户"当前环境无法联网检索"
- 可基于模型知识继续，但**每条结论必须标注「未经检索验证」**
- **绝不捏造带来源的对话地图**——没有检索就没有来源链接
- 可请用户提供文献/链接，基于用户提供的材料绘制地图

**产出格式：** 对话地图 = 三桶（已被占领 / 空白 / 争议），有来源则附来源。

**红线：** 不代写综述；不替研究者选主题。

**收尾必须以提问结束：** "看完这张地图——你想从哪里进入这场对话？为什么？"
```

- [ ] **Step 2: 在 `skills/SKILL-en.md` 对应位置镜像（标题 `#### Online Investigation Mode`，要素逐条对应；"未经检索验证"译作 "not verified by search"，"对话地图"译作 "conversation map"，"已被占领的位置/空白/争议点"译作 "positions already taken / gaps / open disputes"）。**

- [ ] **Step 3: 验证**

Run: `grep -n "搜索协议" skills/SKILL-zh.md | wc -l` → Expected: 1（协议只出现一份，Task 3 引用它）
Run: `grep -n "未经检索验证" skills/SKILL-zh.md skills/SKILL-en.md` → Expected: 两文件均 ≥2（降级规则 + 搜索协议各一处以上）
Run: `grep -c '^####' skills/SKILL-zh.md` 与 en 对比 → 数量相等（parity）。

- [ ] **Step 4: Commit**

```bash
git add skills/SKILL-zh.md skills/SKILL-en.md
git commit -m "craft-of-research: add Online Investigation Mode with search protocol and graceful degradation"
```

---

### Task 3: 批判分析模式章节（zh + en）

**Files:**
- Modify: `skills/SKILL-zh.md`（维度二内、`### 来源评估指引` 之前插入）
- Modify: `skills/SKILL-en.md`（同位置镜像）

**Interfaces:**
- Consumes: Task 1 HARD-GATE 契约；Task 2 的「搜索协议」小节（引用，不复制）
- Produces: `#### 批判分析模式`（zh）/ `#### Critical Analysis Mode`（en），判定标签体系 🔴硬伤 / 🟡存疑 / 🟢站得住

- [ ] **Step 1: 在 `skills/SKILL-zh.md` 的 `### 来源评估指引` 标题之前插入以下章节（必须包含全部 6 个编号要素）：**

```markdown
#### 批判分析模式

**触发：** "批判一下我的想法 / 这想法被做过吗 / 有没有硬伤 / 帮我评估这个思路"

**火力档位：坦率。** 证据支持时就明说"这个已经被做过了"或"这里有硬伤"——不粉饰，也不刻意打击。禁止空泛吹捧，也禁止空泛批评；每个判断必须有理由。

**定位：** 本模式产出的是**诊断工具**（判定标签），不是产出阶段交付物——不受创新性自检门槛约束。

**流程：**
1. **复述确认**：用自己的话复述研究者的想法，问"我理解对了吗？"——理解错了就停下重听
2. **可选联网查重**：按「联网调研模式」的搜索协议检索是否已有相同/相似工作（遵守其降级规则）
3. **四象限评估**：新颖性 / 可行性 / 重要性 / 证据基础，逐象限给判定
4. **判定标签**：每个象限标 🔴硬伤 / 🟡存疑 / 🟢站得住，附理由 + 置信度（高/中/低）；未经检索验证的判断明确标注
5. **双向批判提示**：告知研究者可以同样火力地攻击 AI 自己给出的思路（HARD-GATE 双向批判原则）
6. **苏格拉底收尾**：把决定权交回

**收尾必须以提问结束：** "这些判断里你同意哪些？哪里不同意？"
```

- [ ] **Step 2: 在 `skills/SKILL-en.md` 对应位置镜像（标题 `#### Critical Analysis Mode`；🔴hard flaw / 🟡questionable / 🟢holds up；"复述确认"译作 "restate and confirm"；"四象限"译作 "four-quadrant evaluation: novelty / feasibility / significance / evidence base"）。**

- [ ] **Step 3: 验证**

Run: `grep -n "搜索协议" skills/SKILL-zh.md` → Expected: 2 处（Task 2 的定义处 + 本章节的引用处，引用处须写明"按「联网调研模式」的搜索协议"）
Run: `grep -n "🔴" skills/SKILL-zh.md skills/SKILL-en.md` → 两文件均 ≥1
Run: `grep -c '^####' skills/SKILL-zh.md` 与 en 对比 → 数量相等。

- [ ] **Step 4: Commit**

```bash
git add skills/SKILL-zh.md skills/SKILL-en.md
git commit -m "craft-of-research: add Critical Analysis Mode with four-quadrant judgment labels"
```

---

### Task 4: 初步思路模式章节 + 失败恢复表（zh + en）

**Files:**
- Modify: `skills/SKILL-zh.md`（维度五内插入章节；兜底策略失败恢复表加一行）
- Modify: `skills/SKILL-en.md`（镜像）

**Interfaces:**
- Consumes: Task 1 HARD-GATE 契约；现有「创造性框架」章节（创造性同意/异议表）；Task 2 的对话地图（可选输入）
- Produces: `#### 初步思路模式`（zh）/ `#### Initial Directions Mode`（en）；失败恢复表新行

- [ ] **Step 1: 在 `skills/SKILL-zh.md` 的维度五章节（`### 维度五：持续往前走`）末尾、`### 维度六` 之前插入以下章节（必须包含全部 6 个编号要素）：**

```markdown
#### 初步思路模式

**触发：** "帮我想想研究方向 / 给我几个思路 / 有什么可以做的"

**入口门槛（强制）：** 本模式要求研究者至少有一个粗略的兴趣点或草稿想法——创造性同意/异议框架必须有"已有的东西"才能同意或异议。
- 完全白纸的用户 → 路由回维度一，从兴趣、经验、困惑开始；**绝不凭空生成方向**。

**流程：**
1. 确认研究者的粗略兴趣点（复述确认，问"我理解对吗？"）
2. 可选：先走联网调研模式拿对话地图，作为路径生成的输入
3. 用「创造性框架」的同意/异议策略，从兴趣点推导出 **2–3 条候选路径**
4. 每条路径必须包含：**核心问题** + **与现有研究的关系**（用了哪种同意/异议策略）+ **风险** + **"什么让它令人兴奋"**
5. **显式邀请攻击**："现在攻击这些思路——火力全开。"
6. **应对攻击的三选一协议**：辩护（给证据）/ 认错修正 / 升级为苏格拉底式问题。绝不防御性辩护（双向批判原则）。

**收尾必须以提问结束：** "哪条让你兴奋？为什么？"
```

- [ ] **Step 2: 在 `skills/SKILL-zh.md` 的失败恢复表（`#### 兜底策略 — 失败恢复表`）追加一行：**

```markdown
| 用户要方向但完全没有粗略兴趣点 | 路由回维度一，从兴趣/经验/困惑开始 | 不凭空生成方向 |
```

- [ ] **Step 3: 在 `skills/SKILL-en.md` 镜像 Step 1–2（标题 `#### Initial Directions Mode`；"入口门槛"译作 "entry gate"；"候选路径"译作 "candidate paths"；失败恢复表行译作 `| User wants directions but has no tentative interest at all | Route back to Dimension 1, start from interests/experience/puzzles | Never generate directions from nothing |`）。**

- [ ] **Step 4: 验证**

Run: `grep -n "入口门槛\|entry gate" skills/SKILL-zh.md skills/SKILL-en.md` → 两文件均 ≥1
Run: `grep -n "绝不凭空生成方向\|Never generate directions from nothing" skills/SKILL-zh.md skills/SKILL-en.md` → 两文件均 ≥1（章节 + 失败恢复表）
Run: `grep -c '^####' skills/SKILL-zh.md` 与 en 对比 → 数量相等。

- [ ] **Step 5: Commit**

```bash
git add skills/SKILL-zh.md skills/SKILL-en.md
git commit -m "craft-of-research: add Initial Directions Mode with entry gate and two-way critique protocol"
```

---

### Task 5: Router 同步（SKILL.md）

**Files:**
- Modify: `skills/SKILL.md`（description 第 3 行；红线第 50–54 行区块）

**Interfaces:**
- Consumes: Task 1–4 产出的三个模式名（触发词须与之一致）
- Produces: 无（终末文件）

- [ ] **Step 1: 改写 `skills/SKILL.md` frontmatter 的 description——在现有触发词后追加新触发词（保持原结构，只增不删）：**

追加：`/'批判我的想法'/'这想法被做过吗'/'XX领域研究现状'/'帮我想研究方向'/'critique my research idea'/'is this topic still open'/'help me find a research direction'`

- [ ] **Step 2: 改写红线区最后一条（第 54 行）。原文：**

```markdown
- **Do NOT** answer for the researcher — be Socratic (see sub-file HARD-GATE).
```

**替换为：**

```markdown
- **Do NOT** decide for the researcher — analysis, investigation, and candidate directions are allowed, but every judgment needs evidence and every mode ends with a question (see sub-file HARD-GATE).
```

其余红线（不总问语言、不读两个文件）不动。语言检测 Step 1–3 不动。

- [ ] **Step 3: 验证**

Run: `grep -n "answer for the researcher" skills/SKILL.md` → Expected: 无输出（旧措辞已清除）
Run: `grep -n "decide for the researcher" skills/SKILL.md` → Expected: 1 处
Run: `grep -c "critique my research idea" skills/SKILL.md` → Expected: 1

- [ ] **Step 4: Commit**

```bash
git add skills/SKILL.md
git commit -m "craft-of-research: update router — new triggers, conditional-analysis hard rule"
```

---

### Task 6: README 同步

**Files:**
- Modify: `README.md`（"What Is This" 段、功能/触发词列表、行数硬编码）

**Interfaces:**
- Consumes: Task 1–5 的最终产物（模式名、触发词、新行数）
- Produces: 无（终末文件）

- [ ] **Step 1: 改写 "What Is This" 段——把"通过提问帮你理清研究思路"类表述升级为"批判式对话伙伴：能提问引导、能坦率批判想法、能联网调研现状、能给候选思路，但决定权在你"。**

- [ ] **Step 2: 功能列表/触发词表追加三个新模式条目（与 Task 5 description 的触发词一致）。**

- [ ] **Step 3: 刷新行数硬编码**——先 `wc -l skills/SKILL.md skills/SKILL-zh.md skills/SKILL-en.md`，把 README 中所有旧行数（含 "约 773 行 / 约 777 行" 类表述）替换为实测值。

- [ ] **Step 4: 验证**

Run: `grep -n "773\|777" README.md` → Expected: 无输出（旧行数已清除）
Run: `grep -in "批判\|critique" README.md | wc -l` → Expected: ≥3（What Is This + 功能列表 + 触发词表）

- [ ] **Step 5: Commit**

```bash
git add README.md
git commit -m "docs: update README for critical conversation partner modes"
```

---

### Task 7: 全量一致性收尾 + darwin E0

**Files:**
- 只读检查；仅当发现漂移时修改对应文件

**Interfaces:**
- Consumes: Task 1–6 全部产物
- Produces: 一致性确认（或修复 commit）

- [ ] **Step 1: darwin E0 体检**

Run: `python3 /Users/tiger/.config/opencode/skills/darwin-skill/scripts/darwin.py check /Users/tiger/Desktop/OpenSource/craft-of-research/skills`
Expected: 0 错误（"目录名不一致"与"无 test-prompts.json"两条提示为已知既存项，可接受）。

- [ ] **Step 2: zh/en parity**

Run: `diff <(grep -c '^#' skills/SKILL-zh.md) <(grep -c '^#' skills/SKILL-en.md)` → 无输出（标题数相等）
Run: `diff <(grep '^####' skills/SKILL-zh.md | wc -l) <(grep '^####' skills/SKILL-en.md | wc -l)` → 无输出。
人工核对三个新章节在 en 中齐全：`grep -n "Online Investigation Mode\|Critical Analysis Mode\|Initial Directions Mode" skills/SKILL-en.md` → 3 个标题各 1 处。

- [ ] **Step 3: 旧条款残留扫描**

Run: `grep -rn "不评判想法对错\|替研究者生成文献综述或搜索文献\|直接给出研究方向建议\|answer for the researcher\|never judge whether their ideas are right or wrong\|Suggest research directions directly" skills/ README.md` → Expected: 无输出。

- [ ] **Step 4: 降级与门槛规则在场**

Run: `grep -c "未经检索验证" skills/SKILL-zh.md skills/SKILL-en.md` → 两文件均 ≥2
Run: `grep -c "入口门槛\|entry gate" skills/SKILL-zh.md skills/SKILL-en.md` → 两文件均 ≥1

- [ ] **Step 5: 每个模式以提问收尾（人工核对）**

逐一打开三个新章节，确认最后一行是问句（zh 以"？"结尾的提问；en 以 "?" 结尾的提问）。

- [ ] **Step 6: 如有修复则 commit，否则跳过**

```bash
git add -u skills/ README.md
git commit -m "craft-of-research: consistency fixes after critical-modes rollout"
```