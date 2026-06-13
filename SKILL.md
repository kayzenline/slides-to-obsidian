---
name: slides-to-obsidian
description: >-
  Turn lecture slides (PDF, PPTX, or HTML/reveal.js exports) into clean,
  well-structured Obsidian study notes. Use this whenever the user uploads or
  points to course slides — COMP, MATH, or any university/UNSW lecture deck — and
  wants notes, study notes, a summary, or to "turn these slides into notes".
  Trigger even when phrased casually: "make notes from this lecture", "help me
  study this slide", "put this deck into my obsidian", "summarise this PDF into
  my vault", or when the user gives a slide file plus a target folder path in
  their Obsidian vault. The skill researches the course background once, caches
  it as a note, reads it before every slide, and writes a weekly note in the
  user's bilingual (Chinese + English-terms) style with proper LaTeX math and,
  where a concept is genuinely visual, Python-generated (matplotlib) figures.
metadata:
  short_name: slides→obsidian
---

# Slides → Obsidian Notes

Convert a lecture deck into a single, polished Obsidian note that helps the user
learn the material **faster and more clearly**. The note lives in the course
folder the user names, is titled by its week, and is written in the user's own
study-notes style.

The whole point is *learning*, not transcription. Slides are terse and
context-free; your job is to turn them into prose a tired student can read the
night before a quiz and actually understand — explaining the *why*, not just
copying bullets.

## Inputs (what the user gives you)

When this skill runs, the user provides:

1. **One or more slide files** — usually a PDF, sometimes a `.pptx`. Filenames
   often carry the week, e.g. `9.1 - Priority Queues and Heaps.pdf`.
2. **A target folder path** inside their Obsidian vault, e.g.
   `cs/MATH1081` or `cs/26T1`. The note **and** the course background note both
   live directly in this folder.

If the folder path is missing, ask for it once. If the course is ambiguous from
the path, infer it from the slide content and confirm in your summary.

## The two-pass architecture (read this first)

This skill works in two passes so it stays cheap and consistent across a whole
term:

- **Pass 1 — Background (once per course).** The first time you write a note for
  a course, research the course and cache a `_Course Background.md` note in the
  folder. This is the expensive step, paid once.
- **Pass 2 — Per slide (every time).** Read that background note *before* you
  summarise, so every note shares the same framing, vocabulary, and sense of
  where this lecture sits in the course. Then write the weekly note.

Always read the background before summarising — it's what makes the notes
coherent rather than 12 disconnected dumps.

---

## Step 1 — Read the slide

Extract the full text/structure from the deck, whatever its format:
- **PDF** → use the `pdf` skill (or `pdftotext -layout`).
- **`.pptx`** → use the `pptx` skill.
- **HTML** (reveal.js / RISE / Echo360 exports, often named `Week1_….html`) →
  these are common and the skill must handle them. Strip `<script>`/`<style>`
  blocks first (the file is mostly JS — a 5 MB HTML may be only ~30 KB of slide
  text), then pull text from the `<section>` slide elements. The math is usually
  raw LaTeX inside MathJax (e.g. `\mathbb{P}`, `\cup`) — it drops straight into
  `$...$`, so keep it.

Read the whole deck before writing anything — you need the arc of the lecture,
not just the first few slides. Lecture decks are often padded with admin/“thank
you” slides; skip those and spend the budget on the actual content.

While reading, note:
- The lecture's **title** and any slide/section numbers (for the week + filename).
- The **2–3 hardest concepts** — the ones a student is most likely to trip on.
  These get the deep treatment later (see *Adaptive depth*).
- Any **math** — formulas, complexity bounds, set/logic notation — to render in
  LaTeX.

## Step 2 — Locate the course folder & identify the course

Resolve the target folder to an absolute path inside the vault. To find the
vault root, read `~/Library/Application Support/obsidian/obsidian.json` (the
entry with `"open": true`) or use the `obsidian` skill; never hardcode a vault
path. The user's working vault is typically `~/Personal/Obsidian`, with course
folders under `cs/` (e.g. `cs/MATH1081`, `cs/26T1`).

Identify the course code (COMP2521, MATH1081, COMP2041, …) from the folder name
or the slide content — you need it for the background research and the tags.

## Step 3 — Course background (read-or-create)

Look in the target folder for an existing background note (glob case-insensitively
for `*ackground*`). 

**If it exists:** read it fully. That's your framing for Step 5. Done.

**If it does NOT exist:** build it now, then read it.

1. Research the course. The authoritative source is the **official UNSW course
   outline** — search the web for it (e.g. "UNSW COMP2521 course outline" or the
   handbook page) plus your own knowledge. If a course-outline PDF is available
   on disk (the user often has `CO_<COURSE>_..._Kensington.pdf` in
   `~/Documents/UNSW/...` or `~/Downloads`), read it too — it's ground truth for
   the syllabus, weekly schedule, and assessment.
2. Write `_Course Background.md` in the folder using the **Background template**
   below. Keep it tight — it's a map of the course, not a textbook.

The background exists so every weekly note can assume shared context: what the
course is about, the major themes, roughly what happens each week, and the key
vocabulary. That's what lets the per-slide notes stay concise without losing the
reader.

### Background template

```markdown
---
tags:
  - <COURSE_CODE>
  - course-background
course: <COURSE_CODE>
term: <e.g. 26T1>
updated: <YYYY-MM-DD>
---
# <COURSE_CODE> — 课程背景 (Course Background)

> 这是 <COURSE_CODE> 的总览笔记。每次做新的 slide 笔记前会先读它，确保所有笔记口径一致。

## 这门课在讲什么 (What this course is about)
<2–4 句话，说清楚这门课的核心问题和思维方式。>

## 主线主题 (Major themes)
- **<Theme>** — <one line>
- ...

## 周历概览 (Rough weekly map)
| Week | 主题 Topic | 备注 |
|---|---|---|
| 01 | ... | ... |

## 核心词汇 (Key vocabulary)
- **<Term>** — <plain-language gloss; keep the English term, explain in Chinese>

## 评估方式 (Assessment)
<labs / assignments / exams — brief, from the course outline.>
```

## Step 4 — Determine the week

Infer the week number, then bake it into the filename. In order of reliability:

1. **Slide/section number in the filename or first slides** — `9.1 - …` →
   `Week 09`, `2.3 …` → `Week 02`. This is the strongest signal and matches how
   the user's decks are named.
2. **The weekly map** in `_Course Background.md` (topic → week).
3. If still ambiguous, state your best guess and ask the user to confirm rather
   than silently picking wrong.

**Filename format:** `Week NN - <Lecture Title>.md` (zero-padded week, e.g.
`Week 09 - Priority Queues and Heaps.md`). Title-case the lecture title; drop the
numeric prefix and file extension from the slide name.

## Step 5 — Write the note

Create the note in the target folder using the **Note template** below.

### Language
Chinese explanatory prose, with **technical terms kept in English** (e.g.
"priority queue", "amortised", "BST"). This matches the user's existing notes.
Do **not** translate established CS/math terms into Chinese.

### Math
This is Obsidian — render math in LaTeX. Inline with `$...$`
(e.g. `$O(n \log n)$`, `$C(n,r) = \dfrac{n!}{r!(n-r)!}$`), display with `$$...$$`
for anything that deserves its own line. Use real notation — `\le`, `\times`,
`\cup`, `\Theta`, subscripts/superscripts — don't flatten it to ASCII.
(Note: this LaTeX rule is for Obsidian only. The user's Notion notes use plain
language instead — don't carry that habit here.)

**Pipes inside Markdown tables — a real footgun.** A raw `|` inside `$...$` (e.g.
absolute value `$|b|$`, set-builder `$\{x \mid P\}$`, or "divides" `$a|b$`) will
be read as a **table column separator** and shatter the whole table on the next
lint/reflow. Inside any table cell, never write a literal `|` in math — use
`\lvert x \rvert` for absolute value, `\mid` for "such that"/"divides", or escape
it as `\|`. Outside tables, plain `$|x|$` is fine.

### Adaptive depth — the core writing rule
Most slide content is simple and deserves one clean line. But **2–3 concepts per
lecture are the real hurdles** — go deep on those:

- For routine points: a tight bullet or short paragraph. Don't pad.
- For the hard concepts: a fuller explanation — the intuition, *why* it works,
  a worked mini-example, a common pitfall ("默会知识 / why this trips people up").
  This is where you spend the word budget, because it's where learning actually
  happens.

Decide which concepts are "hard" from the slide's emphasis, the background note,
and your judgement of what a student struggles with. When in doubt, the algorithm
or proof with the most moving parts is the one to expand.

### Capture the canonical statements — don't paraphrase them away
Adaptive depth says *expand* the hard concepts; this rule says *don't lose the
precise statements while you do it*. A note that only has your intuition-prose is
useless the night before an exam if the **exact definitions and theorems** a
student must reproduce got smoothed into a one-line gloss. Decks deliberately put
these in **named, boxed callouts** — and those are the load-bearing parts:

- **MATH / stats:** every **Definition, Theorem, Lemma, Result/Proposition,
  Corollary, Axiom**, plus any boxed **formula, identity, or inequality** and the
  conditions under which it holds (e.g. "only if $\mathbb{E}|X|<\infty$",
  "assuming independence"). Keep the proof's *key step* when the deck shows one.
- **COMP / CS:** the canonical equivalents — an algorithm's **specification /
  pre- and post-conditions, loop invariant, complexity bound**, an ADT's
  **interface contract**, a precise **rule of inference / type rule**, a protocol's
  **invariant**, a regex/grammar/command's exact **syntax**. Don't reduce
  `O(n \log n)` worst-case to "fast".
- **Any deck:** anything the slide presents as a *named, quotable fact* — the kind
  of thing that appears on a formula sheet or gets asked back verbatim.

How to do it well:
- **Record the statement, then explain it** — never one instead of the other. The
  formal statement is the anchor; your prose is the why.
- **Make them visually first-class and scannable.** Put each in its own Obsidian
  callout with the name preserved as the title, e.g. `> [!definition] Definition：
  Probability Function (PMF)`, `> [!theorem] Theorem：Chebyshev's Inequality`,
  `> [!check] Result：Variance Computational Formula`. (Custom callout types like
  `definition`/`theorem` render fine in Obsidian even without extra CSS.) This lets
  a student scan just the boxes to revise, separate from the explanatory text.
  Footgun: inside a callout, **every line** of a `$$…$$` block needs its own `>`
  prefix or the math breaks out of the box.
- **Stay faithful.** Keep the deck's notation and naming; don't silently rename a
  theorem or drop a hypothesis. If the slide labels something a "Definition" that
  is really a result (decks do this), keep their label but state it correctly.
- **This is not licence to transcribe.** Capture the *named/boxed* statements in
  full; everything else still follows adaptive depth. The goal is completeness of
  the canonical facts, not copying every slide.

### Structure & layout
Layout is part of the job — a wall of text doesn't get studied.

- Open with YAML frontmatter, then a one-line **TL;DR** of the lecture.
- A short **Table of Contents** for anything longer than ~4 sections.
- Numbered `##` / `###` sections, one per concept cluster.
- `---` dividers between major sections for visual breathing room.
- **Tables** for comparisons (e.g. operations × complexity, DFS vs BFS).
- **Bold** the term being defined; use callouts/blockquotes for key takeaways.
- End with a tiny **复习要点 (Quick review)** list — the 3–5 things to remember.
- Link back to the background with `[[_Course Background]]` and to sibling notes
  where relevant (`[[Week 08 - Hash Tables]]`).

### Figures — draw what words can't (encouraged, but adaptive)
Some ideas only click as a picture: a boxplot's anatomy, distribution shape /
skew, a Bayes base-rate breakdown, a Venn diagram, a recursion tree, an
algorithm's search path. For those, **generate a figure with Python (matplotlib)
and embed it** — don't try to describe a diagram in prose.

Be adaptive, exactly like depth: only draw the 2–4 concepts that are genuinely
*visual*. Don't illustrate formulas or tables — a figure there just dilutes the
note. If a deck already has a good figure the user pasted, leave it.

How to do it:
1. Find the vault's attachment folder: read `<vault>/.obsidian/app.json` →
   `attachmentFolderPath` (e.g. `sources/assets`). Save PNGs there, not next to
   the note. Prefix filenames with the course (e.g. `m2801_boxplot_anatomy.png`)
   so they don't collide.
2. Generate with matplotlib. If it isn't installed (PEP 668 / externally-managed
   Python), make a throwaway venv: `python3 -m venv /tmp/figvenv &&
   /tmp/figvenv/bin/pip install matplotlib numpy`, then run with that interpreter.
3. **Keep all text in the figure in English** (titles, labels) — matplotlib's
   default font has no CJK glyphs, so Chinese renders as tofu boxes. Put the
   Chinese explanation in the note prose around the image, not inside it. Match a
   clean style: white background, a consistent navy/red palette, no chartjunk.
4. Embed with `![[filename.png]]` right where the concept is explained.
5. **Verify the image actually rendered** by reading the PNG back (don't just
   trust that the script exited) — and confirm every `![[…]]` resolves to a file
   that exists in the attachment folder.

### Note template

```markdown
---
tags:
  - <COURSE_CODE>
  - week<NN>
  - <topic-slug>
topic: <Lecture Title>
source: <original slide filename>
week: <NN>
date: <YYYY-MM-DD>
---
# <COURSE_CODE> · Week <NN> — <Lecture Title>

> **TL;DR.** <一句话讲清这节课的核心。>

## 目录 (Contents)
- [概念一](#...)
- ...

---

## 1. <Concept>
<Plain-language explanation. Bold the **term**. Math in $…$ where needed.>

> [!definition] Definition：<name, preserved from the slide>
> <The exact statement, with its conditions. Each $$…$$ line needs its own `>`.>

> 💡 **重点：** <the one thing to remember from this section.>

---

## 2. <Harder concept — adaptive depth, go deeper here>
<Intuition first, then the mechanism / why it works, then a worked mini-example.>

**默会知识 (Why this trips people up):** <the subtle point textbooks skip.>

---

## 复习要点 (Quick review)
- <key point 1>
- <key point 2>

---
*背景：[[_Course Background]]*
```

## Step 6 — Verify before declaring done

Open the note you wrote and check:
- The math renders (balanced `$`/`$$`, valid LaTeX).
- **Every named/boxed statement on the slides is recorded** — go back through the
  deck and confirm each Definition / Theorem / Result (or the CS equivalent:
  invariant, complexity bound, contract, exact syntax) made it into a callout,
  with its conditions intact. This is the most common gap — a note that explains
  but doesn't state the canonical facts. Inside callouts, check each `$$…$$` line
  carries its own `>` prefix.
- **No table is broken by a stray `|`** — scan every table row for a literal `|`
  inside `$...$` (see the Math note above); fix with `\lvert\rvert` / `\mid`.
- Every `![[image.png]]` resolves to a file that exists in the attachment folder.
- The week number and filename are right.
- It reads like the user's existing notes — bilingual, sectioned, not a bullet dump.
- The background note exists and is linked.

Then give the user a 2–3 line summary: which note you created (path), the week
you inferred and why, and the 2–3 concepts you chose to go deep on. Keep it
short — the user values speed and will read the note itself for detail.

---

## Notes on judgement

- **Don't overfit to one deck.** These instructions describe a *way of working*,
  not a rigid form. A proof-heavy MATH lecture and a code-heavy COMP lecture
  should look different — let the material lead.
- **Concise is a feature.** The user explicitly wants simpler language and faster
  learning. If a section can be shorter without losing the idea, make it shorter.
- **One note per deck** unless the user asks otherwise. If a deck clearly spans
  two weeks, say so and ask whether to split.
