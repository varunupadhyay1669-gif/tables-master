# Tables Master · MathEinstein

**See it. Feel it. Own it.** A self-contained, single-file browser app that helps students (Grade 1–10) own the multiplication tables 2–12 through visual learning, gamified testing, and research-backed spaced repetition.

> Math is not difficult, math is invisible — this tool makes multiplication visible.

## Run it

It's one HTML file with zero dependencies.

```
open index.html
```

Or drop it on Netlify / GitHub Pages / any static host.

## What's inside

Six modules, all accessible from the Home Hub:

| Module | What it does |
|---|---|
| 🔭  **Table Explorer** | Animated row-by-row reveal of a table, color-coded by even/odd, per-table fun-fact callouts, array view (dot grids) and chant mode (pulsing rhythmic display). |
| 🎯  **Test Yourself (MCQ)** | 5 / 10 / 20-question quiz with smart distractors (off-by-row, digit-swap, near-misses), streak system (🔥  3-in-a-row, ⚡  5-in-a-row), and per-round weak-spot feedback. |
| ⚡  **Speed Test** | Turtle / Rabbit / Lightning tiers (60 questions in 3 min / 2 min / 90 s), single-table / all-tables / custom range, conic-gradient countdown ring, optional on-screen numpad, personal-best tracker. |
| 🪄  **Fill the Blank** | Reverse and missing-number questions across 5 types — standard, missing left factor, missing right factor, word form, and true/false. Hint button costs −1 from score. |
| 🛡️   **Challenge Arena** | Table Boss (20 mixed questions with an HP bar that recovers on wrong answers) and a deterministic daily challenge (same 5 questions for everyone today). |
| 🧠  **Memory Lab** | Spaced repetition (Leitner-style boxes). Tracks each of the 121 facts individually, schedules each card on its own forgetting curve, includes a mastery map, hard-fact preset, and mnemonics for the killer facts. |

## The science behind Memory Lab

Three findings dominate the cognitive science literature on memorizing arithmetic facts:

1. **Spacing effect** (Ebbinghaus 1885; Cepeda et al. 2008 meta-analysis) — review a fact just before you'd forget it. Expanding intervals beat massed practice for every retention window > 1 day.
2. **Testing effect** (Roediger & Karpicke 2006) — active recall builds memory; re-reading barely does.
3. **Elaboration** (Pressley & Levin) — pairing tough facts with patterns/mnemonics dramatically boosts retention.

Memory Lab implements all three:

- **Per-fact tracking** — each of the 121 facts has its own `{box, ease, dueAt, reps, lapses, lastMs}`. The same fact can be in Box 5 (mastered) for one student and Box 1 (learning) for another.
- **5 boxes, expanding intervals** — 1 min → 10 min → 1 day → 3 days → 7 days. Correct + fast = promote up a box. Correct but slow (>5s) = hold. Wrong = drop a box, requeue 3 cards later for immediate retrieval practice.
- **Hard-facts preset** seeded with the research-identified "killer set" — every 6/7/8/9/11/12 cross-product. These ~36 facts cause the majority of recall errors.
- **Mnemonics shown on wrong or slow answers only** — when retrieval fails or hesitates is exactly when elaboration helps most.
- **Interleaving by default** — multi-table sessions mix facts rather than blocking one table, which the literature strongly favors for long-term transfer.

## Tech

- Single-file HTML, vanilla JS, CSS animations — no framework, no build step.
- localStorage for all progress (per-fact scheduling, badges, personal bests, name).
- Fonts: Fredoka + Nunito (Google Fonts).
- Offline-capable after first load.
- Fully responsive (desktop, tablet landscape, mobile portrait).

## Tutor mode

Toggle in the top bar to hide progress / badges / due counts during live screen-share sessions, so personal data doesn't bleed into demos.

## Reset

Top-right ↺  Reset wipes localStorage on the current device.

---

Built for [MathEinstein](#) — *math is not difficult, math is invisible.*
