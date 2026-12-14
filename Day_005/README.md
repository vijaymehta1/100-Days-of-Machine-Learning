# Day 5 — Batch vs Online + Instance vs Model-Based Learning

**100 Days of Machine Learning** · Day 5 of 100 · English · ~55 minutes · No code today.

## What Day 5 covers

- **Two new questions** — not *what type* of learning, but **when does a model learn?** and **what does it remember?** Every real system answers both.
- **Batch learning** — train on **all available data at once** (usually offline), then the model is **frozen**; new data waits outside. Updating means **retraining from scratch on old + new data**, typically scheduled. Metaphor: study the whole book, then sit the exam. Example: spam filter retrained monthly.
- **Batch trade-off** — stable, testable, versioned, uses all data — but **stale** between retrains, slow to adapt, and retrain cost grows with the data.
- **Online learning** — learn **continuously from a stream**, updating after each instance or small group. Metaphor: flashcards. Examples: recommendations per click, fraud/stock systems reacting live (labels still arrive — just quickly).
- **Learning rate** — the dial for how much each example changes the model: too big = jumpy/forgetful, too small = slow. **Concept drift**: the world changes (spam words change); online adapts, batch decays. Risks: poisoned data learned instantly, forgetting, harder testing. **Mini-batch** = the middle ground most real systems use.
- **Instance-based learning** — **memorise the examples**, predict by **similarity** (distance = similarity, Day 4). Same 6 students stored; S9 (7.2, 108) → nearest neighbours S2 (~2), S6 (~12), S3 (~13) vote **placed, 2–1**. Its famous algorithm comes later in the course.
- **Instance trade-off** — ~no training time, adapts by adding examples, explains itself ("similar students were placed") — but stores everything, prediction slows with data, sensitive to irrelevant columns.
- **Model-based learning** — fit a **general rule** (a line through the 6 students), keep only its **parameters** (the dials), **throw the data away**. S9 lands above the line → placed. Fast, tiny, generalises — but the rule shape is an assumption, and training takes effort.
- **Part C** — the **four combinations** grid (batch/online × instance/model) with real systems (spam, recommendations, fraud, medical case-matching), common confusions (online ≠ internet; batch size; instance-based still learns), a two-question decision flow, a 3-question quiz with answers, summary table, 30-second recap, and the assignment.
- **Teaser** — Day 6: challenges of ML + applications.

## Files in this folder

| File | What it is |
|---|---|
| `teaching_script.md` | The full narration script — 48 segments (s24a–s27l), ~7,190 words |
| `notes.md` | One-page summary of Day 5 (definitions, tables, decision rules) |
| `assignment.md` | Today's assignment (20–25 min, no code, 22 marks) |
| `assignment_solutions/` | Worked solutions + marking guide |
| `youtube/metadata.txt` | YouTube title, description, tags, chapters (timings TBD) |
| `final_video.mp4` | The Day 5 lecture (built) |
| `presentation.pptx` | The slides (built) |
| `subtitles.srt` | English subtitles (built) |

## Course resources

Slides, scripts, assignments and datasets for all 100 days:

https://github.com/vijaymehta1/100-Days-of-Machine-Learning
