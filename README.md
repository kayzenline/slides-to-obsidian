# slides-to-obsidian

A [Claude Code](https://docs.claude.com/en/docs/claude-code) **skill** that turns lecture slide decks into a single, polished [Obsidian](https://obsidian.md) study note — written to help you learn the material *faster*, not just transcribe it.

Point it at a slide file (PDF / PPTX / reveal.js HTML export) and a folder in your vault. It researches the course once, caches that context, and then writes a clean, sectioned, bilingual note with proper LaTeX math, scannable definition/theorem callouts, and — where a concept is genuinely visual — a Python-generated figure.

> Built for a UNSW workflow (Chinese explanatory prose + English technical terms), but the *way of working* generalizes to any course or language.

---

## What it does

- **Reads any common deck format** — PDF (`pdftotext` / the `pdf` skill), `.pptx`, or reveal.js/RISE/Echo360 HTML exports (strips the JS, keeps the MathJax LaTeX).
- **Two-pass architecture (cheap & consistent across a whole term):**
  - **Pass 1 — Background (once per course):** researches the course from the official outline + the web and caches a `_Course Background.md` in the folder.
  - **Pass 2 — Per slide (every time):** reads that background *first*, so every weekly note shares the same framing and vocabulary instead of being 12 disconnected dumps.
- **Adaptive depth:** routine points get one clean line; the 2–3 genuinely hard concepts per lecture get the intuition, the *why*, a worked mini-example, and the common pitfall.
- **Captures the canonical statements:** every named/boxed **Definition, Theorem, Lemma, Result** (or the CS equivalent — complexity bound, invariant, contract, exact syntax) lands in its own callout, with conditions intact, so you can revise the exam-critical facts at a glance.
- **Real LaTeX math** rendered for Obsidian (`$...$` / `$$...$$`), with care taken around the table-pipe footgun (`|` inside `$...$`).
- **Figures when words won't do:** generates matplotlib diagrams (boxplot anatomy, distribution skew, recursion trees, Venn diagrams, …) and embeds them — adaptively, only for the few concepts that are actually visual.
- **Weekly filename + bilingual, sectioned layout** with a TL;DR, table of contents, callouts, and a short "quick review" list, all linked back to the course background.

## Installation

This is a Claude Code skill. Clone the repo into your skills directory:

```bash
git clone https://github.com/kayzenline/slides-to-obsidian.git \
  ~/.claude/skills/slides-to-obsidian
```

(Or copy the repo contents into `~/.claude/skills/slides-to-obsidian/` so that `SKILL.md` sits at that path.)

Claude Code auto-discovers the skill on the next session. No further configuration is required — the skill locates your Obsidian vault automatically by reading Obsidian's own config.

## Usage

In Claude Code, give it a slide file and a target folder inside your vault:

```
/slides-to-obsidian ~/Downloads/9.1 - Priority Queues and Heaps.pdf  →  cs/COMP2521
```

or just ask in natural language:

> 把这份 MATH1081 的 slide 做成 obsidian 笔记，存到 cs/MATH1081。文件是 ~/Downloads/MATH1081-Topic-1.pdf

> make notes from this lecture and put them in my obsidian under cs/COMP3121 — deck is at ~/Downloads/2-greedy.pdf

If the target folder isn't given, it'll ask once. The week number is inferred from the filename/slide numbering (e.g. `9.1 …` → `Week 09`).

## Repository layout

```
SKILL.md          # the skill definition (instructions Claude follows)
evals/evals.json  # evaluation cases (background creation, math-heavy deck, existing-background reuse)
LICENSE           # MIT
README.md
```

## License

[MIT](./LICENSE) © 2026 Eddie
