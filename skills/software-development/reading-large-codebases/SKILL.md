---
name: reading-large-codebases
description: "Read a large unfamiliar file/module by mapping its skeleton first, then documenting it with numbered mermaid diagrams where every node has a matching paragraph."
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [reading, onboarding, documentation, mermaid, diagramming, explainer, exploration, architecture, learning, code-review-prep]
    related_skills: [spike, diagramming, writing-plans]
---

# Reading large codebases

Use this skill when the user wants to **understand a large unfamiliar file or module** (think: 1000+ lines, or any file where "just read top to bottom" fails) and wants a durable explainer document to come out of it. Typical triggers:

- "帮我读一下 run_agent.py / X.py" / "give me a walkthrough of …"
- "这个项目怎么入门 / where do I start with this repo"
- "写一个学习笔记 / write me a learning doc"
- "画个框架图讲清楚 X"

The output is a **learning doc with diagrams**, not a code change. If the user wants to refactor the file, use `plan` instead.

## When NOT to use this

- User only wants a one-sentence answer about what a function does → just answer, don't produce a doc
- File is small (< 300 lines) → read top-to-bottom, summarize inline, don't bother with diagrams
- User wants an architecture proposal, not an explainer → use `plan` / `spike`
- The task is "find where X is defined" → that's a lookup, use `Grep` / `Explore`

## Core method

Four phases. Each phase gates the next — skipping ahead produces diagrams that don't match reality.

```
  skeleton  →  hotspots  →  diagrams  →  prose
     ↑                                     ↓
     └── re-read code if diagrams drift ──┘
```

### 1. Skeleton first (don't read linearly)

For a large file, **never** start at line 1. Start by finding the landmarks:

```
wc -l target.py                                  # how big
grep -nE "^class |^def |^async def " target.py   # top-level structure
grep -nE "    def |    async def " target.py | head -200   # methods
grep -n "while |for .* in " target.py | head -40           # loops
```

Build a **skeleton table** in your head (and later in the doc):

| Region | Line range | Role |
|---|---|---|
| imports + module constants | 1–N | ... |
| helper classes / module functions | N–M | ... |
| the core class | M–… | the thing worth studying |
| `main()` / entrypoint | last | how it gets run |

This table becomes §2 of the output doc. Its purpose: give the reader coordinates so nothing they see later feels lost.

### 2. Identify the hotspots

Inside the core class, find the 3-5 methods that matter. Signals:

- **The main loop** (`while True`, `while budget > 0`, etc.) — almost always the entry point to understand
- **The dispatch method** (`_execute_*`, `handle_*`, `dispatch_*`) — usually where polymorphism / plugin-ness lives
- **The serialization boundary** (`_build_*_kwargs`, `to_dict`, `serialize`) — shows what the outside world sees
- **The persistence point** (`_persist_*`, `_save_*`) — shows where state leaves the process

Read only these hotspots deeply. Everything else is either (a) helper called from one of them, or (b) defensive patch code (retry/repair/sanitize) that you should skim and summarize as a table, not walk through line-by-line.

**Heuristic**: if a method name starts with `_sanitize_` / `_repair_` / `_recover_` / `_cleanup_`, it's almost certainly defensive. Put it in a "resilience layer" table, don't dedicate prose to it.

### 3. Draw diagrams — numbered, matched, cross-linked

This is where most explainers fail. The rule:

> **Every node in the diagram must have a matching numbered paragraph. Every function named in prose must appear as a diagram node.**

If a reader can point at a node and you have nothing to say about it, or point at a paragraph and can't find its node, the diagram is broken.

Produce 3-4 diagrams in this order (each builds on the last):

**Diagram A — overview / architecture (flowchart TB)**

- Caller box → internal methods (numbered ①②③…) → external dependencies (lettered ⒶⒷⒸ…)
- Solid lines = per-request / per-iteration paths; dashed lines = "done once"
- One paragraph per number/letter below

**Diagram B — main loop state machine (flowchart TD)**

- Every branch of the while loop as a node: condition check, failure recovery, success, exit
- Decision diamonds for `if tool_calls:` / `if error:` / `if budget < 0:`
- Exit nodes labeled with what the return value looks like
- Prose calls out how many exit paths exist and what invariant they share (e.g. "all paths hit `_persist_session`")

**Diagram C — dispatch / plugin layer (flowchart TD)**

- The fan-out inside the dispatcher: parallel vs sequential, hook interception, built-in fast-paths vs registry lookup
- This diagram exists because it's usually a different question from "what's the loop doing" and needs its own picture

**Diagram D — end-to-end sequence (sequenceDiagram, `autonumber`)**

- Pick the simplest realistic task as the example
- List participants in the order they're touched (user → agent → deps)
- Walk through round 1, round 2, … , finalize
- Mermaid's autonumber becomes your prose anchor

**Mermaid discipline:**

- Node labels carry the function name verbatim: `"⑨ _build_api_kwargs(messages)<br/>打包 messages + tools schema"`. Reader should be able to grep the source for that string.
- Use `<br/>` inside labels to stack short phrases — avoids wall-of-text nodes.
- Wrap parentheses / HTML-unsafe chars with double-quotes in node text: `A[⑧ "_invoke_tool(name, args)"]`.
- For `>` / `<` use `&gt;` / `&lt;` inside labels (mermaid HTML-decodes them). A raw `>` in an edge label breaks rendering.
- Cross-link diagrams: in Diagram B, you can say "see Diagram C node ⑤"; in Diagram D, "corresponds to Diagram B ⑨". This is what makes a multi-diagram doc cohesive instead of 4 disconnected pictures.

### 4. Prose — one paragraph per numbered node

For each diagram, below the mermaid block, write:

```markdown
**图解（每个编号对着图看）**：

**① <node label>** —— <1–3 sentences: what this node does, why it exists, how it relates to adjacent nodes>

**② <node label>** —— <…>
```

**Rules:**

- Lead with the node label so the reader can ctrl-F between diagram and prose
- Include the actual Python identifier (`_build_api_kwargs`, `iteration_budget`) so it's greppable
- Explain **why** (the constraint or past bug that shaped the design), not just **what** — the "what" is already in the code
- End each diagram's prose with one line of "**关键直觉** / key intuition" summarizing the invariant the whole diagram enforces

## Doc structure (the template)

```markdown
# 学习笔记：<file name> 做了什么

> 目的：<one sentence>. 全文 N 行，但骨架是 <N loops> + <M defensive patches>.

## 〇、一张图看全貌
<Diagram A overview>
<prose: one paragraph per numbered/lettered node>

## 一、它是什么
<2-3 sentences + minimal usage example>

## 二、文件骨架（先建立坐标系）
<skeleton table from phase 1>

## 三、<core class>：按职责分 N 层
### 3.1 构造与配置层
<params grouped, key decisions called out (e.g. api_mode detection)>

### 3.2 主循环层
<Diagram B + prose>
<pseudocode of the loop>

### 3.3 分发层
<Diagram C + prose>

### 3.4 韧性层（可先跳过）
<table: scenario → method name, no prose>

## 四、端到端走一个真实请求
<Diagram D + prose>

## 五、搞懂这个之后可以看什么
<3-5 bullets pointing to adjacent files with one line each>

## 六、读源码的几个提醒
<3 durable reminders the reader will thank you for>
```

**Put the doc under `docs/` in the repo**, named `learn-<filename>.zh-CN.md` or `-en.md` matching the user's language. Never create top-level `.md` unless the user asks.

## Calibration: depth vs. breadth

- **File < 500 lines**: skip Diagrams B and C; just Diagram A + end-to-end Diagram D is enough.
- **File 500–3000 lines**: full four-diagram treatment.
- **File > 3000 lines**: four diagrams, but consider splitting §3 into sub-sections per major method. For 10k+ lines (like `run_agent.py`), explicitly name a "resilience layer" section as a single table — do not try to narrate each defensive helper.
- **Whole module (multiple files)**: Diagram A should show file boundaries as subgraphs; make one end-to-end Diagram D that traverses file boundaries.

## Anti-patterns (things that feel right but waste the reader)

- **Wall of bullets instead of a diagram.** If you can draw it, draw it — text loses spatial relationships.
- **Diagrams with generic labels** (`Process`, `Handler`, `Call API`). Always use real function names. Generic labels tell the reader nothing they didn't already know.
- **Prose that restates what the code says** ("this function calls `foo()` and then calls `bar()`"). Explain **why** the two calls are in this order, or drop the paragraph.
- **Invented function names.** If you didn't read the line, don't name it. Use `grep -n` to confirm every identifier that appears in a diagram or paragraph.
- **One giant diagram with 40 nodes.** If Diagram B has more than ~15 nodes, split it: Diagram B1 = happy path, Diagram B2 = error recovery.
- **Separate "text version" and "diagram version" of the same thing.** Pick one. Usually the diagram + numbered prose replaces the need for a prose-only restatement.
- **Summaries without line numbers.** Every claim about the code should be checkable: name the function or cite `file.py:1234`.

## Verification pass (do this before declaring done)

After writing the doc, run through this checklist:

1. **Node coverage**: does every diagram node have a numbered paragraph? Does every function name mentioned in prose appear as a diagram node?
2. **Grep-ability**: pick 3 function names at random from the doc and `grep -n` them in the source. Should hit.
3. **Line number accuracy**: if you cited line numbers, the file may have shifted — re-run `grep -n "def <name>"` to confirm.
4. **Mermaid renders**: paste into `https://mermaid.live` (or any renderer) and check for parse errors — unescaped `<` / `>` / `|` in labels is the #1 cause of silent breakage.
5. **Reader test**: read only the diagrams (ignore prose). Can you tell the rough story? If no, the diagrams are too sparse. Then read only the prose (ignore diagrams). Can you follow? If no, the prose leans on the pictures too hard.

## Interacting with the user

- After phase 1 (skeleton), **show the reader your skeleton table and hotspot picks** before drawing anything. One short message: "Here's the skeleton I'm going to explain; I'll focus on X, Y, Z — want me to swap anything before I draw?" This prevents producing a doc that explains the wrong thing.
- If the first diagram comes back with feedback like "can't tell what A→B means" or "function name X isn't in the figure", the fix is almost always **add node numbers and matching paragraphs**, not more prose. Match the asymmetry that broke trust.
- When the user is learning the project (not the file), end the doc with §5 — a pointer list to the 3-5 files they should read next, with a one-line hook each. This is what makes an explainer a skill rather than just a report.

## Tool recipes

```bash
# Phase 1: skeleton
wc -l path/to/file.py
grep -nE "^class |^def " path/to/file.py
grep -nE "    def |    async def " path/to/file.py | head -200

# Phase 2: find hotspots
grep -n "while \|for api_call\|self\._execute" path/to/file.py
grep -n "_build_.*_kwargs\|_persist_\|handle_" path/to/file.py

# Phase 3: verify a function exists before naming it in a diagram
grep -n "def _swap_credential\|def _try_activate_fallback" path/to/file.py

# Phase 5: verify after writing
grep -n "_repair_tool_call\b" path/to/file.py   # confirm every named function
```

For really large files, spawn an `Explore` subagent with a narrow question ("list every method on AIAgent whose name starts with `_execute`") instead of dumping 15k lines into your context.

## Output location

- `docs/learn-<filename>.<lang>.md` — the explainer doc
- Do not create a companion README unless the user asks
- Do not modify the source file being documented

## Attribution

Method distilled from a real walkthrough of `run_agent.py` (hermes-agent) in May 2026, where three iterations of feedback converged on: numbered nodes, 1:1 prose matching, and cross-linked diagrams.
