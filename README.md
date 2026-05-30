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
| 🧠  **Memory Lab** ★ | The module that makes facts *stick*. Adaptive SM-2 spaced repetition over a unified, per-fact memory model fed by **every** mode in the app. Talk-aloud audio, the commutativity "twin trick", derived-fact strategy coaching, a 2-minute placement diagnostic, a clickable mastery map, and a daily habit loop (streak + goal + heatmap). |

## The science behind Memory Lab

Making 121 facts stick is a *retention* problem. The cognitive-science literature is unusually clear about what works — and Memory Lab implements all of it:

1. **Spacing effect** (Ebbinghaus 1885; Cepeda et al. 2008 meta-analysis) — review a fact *just before* you'd forget it. Expanding intervals beat massed practice for every retention window > 1 day.
2. **Testing effect** (Roediger & Karpicke 2006) — actively retrieving the answer builds memory; re-reading barely does.
3. **Adaptive scheduling — SM-2 / SuperMemo** (Woźniak) — each fact carries an *ease factor* and its interval grows by that factor every time recall is fast and confident, shrinking on a lapse. Grading is by **correctness *and* speed**, not just right/wrong.
4. **Commutativity** — `a×b = b×a`, so there are only **66 unique facts**, not 121. Learn 7×8 and you've learned 8×7 — the app teaches this explicitly and tracks the pair as one card, halving the workload.
5. **Derived-fact strategies / number sense** (Baroody) — teaching *how* to reach a fact (×9 = ×10 − itself; ×8 = double-double-double; 6×7 = 6×5 + 6) produces far more durable fluency than rote.
6. **Dual coding** (Paivio) — pairing the visual fact with **hearing and saying it aloud** lays down a second, independent memory trace. The app speaks every prompt and answer (toggleable) and accepts spoken answers.
7. **Distributed daily practice + habit formation** — spacing only works if the learner returns. A streak, daily goal ring, and 3-week practice heatmap turn that into a habit.
8. **Interleaving** (Rohrer & Taylor 2007) — sessions mix facts and randomise orientation rather than blocking one table.

### How it works under the hood

- **One unified memory model.** Every answer in **every** module — Memory Lab, MCQ, Speed Test, Fill the Blank, and the Arena — flows through a single `recordFactResult(a, b, correct, ms)`. The whole app trains one spaced-repetition brain, so a fact you nail in the Speed Test counts toward its mastery everywhere.
- **Per-fact SM-2 state.** Each canonical fact stores `{ ef, interval, reps, lapses, dueAt, lastMs }`. Quality is derived from response time: < 1.5 s → 5 (fast & confident), < 3.5 s → 4, slower → 3, wrong → lapse (ease −0.2, interval reset, re-shown within ~10 min). Intervals expand 1 day → 3 days → `interval × ease` up to ~6 months.
- **Mastery map.** All 121 cells, coloured by memory **strength** (a log-scaled function of interval: ~17 % at 1 day, ~75 % at 3 weeks, 100 % at 60 days). Mirror facts share a colour. Tap any cell to study it: strength meter, twin, derived-fact strategy, mnemonic, hear-it, and drill-now.
- **Sessions:** Daily Review (due + a few new), Calibrate (2-min placement that seeds the deck so you don't drill what you already know), Hard facts (the research "killer set" — 6/7/8/9/11/12 cross-products), New cards, Weakest 12, and Marathon.
- **Coaching when it's needed** — strategy + mnemonic appear on wrong **or** slow answers, exactly when elaboration helps most; missed cards are re-queued ~3 cards later for immediate retrieval.
- **Backward-compatible** — older Leitner-box progress is migrated into the new model on first load.

## Tech

- Single-file HTML, vanilla JS, CSS animations — no framework, no build step.
- localStorage for all progress (per-fact SM-2 scheduling, daily streak/goal/history, badges, personal bests, name).
- Audio via the Web Speech API (`speechSynthesis` for talk-aloud; optional `SpeechRecognition` for spoken answers) — graceful no-op where unsupported.
- Fonts: Fredoka + Nunito (Google Fonts).
- Offline-capable after first load.
- Fully responsive (desktop, tablet landscape, mobile portrait).

## Tutor mode

Toggle in the top bar to hide progress / badges / due counts during live screen-share sessions, so personal data doesn't bleed into demos.

## Reset

Top-right ↺  Reset wipes localStorage on the current device.

---

Built for [MathEinstein](#) — *math is not difficult, math is invisible.*
