# Day 5 — Notes (one page)
## Batch vs Online + Instance vs Model-Based Learning

Two questions every ML system must answer:
1. **When does it learn?** → Batch vs Online
2. **What does it remember?** → Instance-based vs Model-based

## Part A — When does it learn?

**Batch learning** — train on **all available data at once**, in one session (usually offline). The live model is **frozen**; new data waits outside. To update: **retrain from scratch on old + new data** (full data), typically scheduled (e.g. monthly, at night).
- Metaphor: study the whole book, then sit the exam.
- Example: spam filter retrained every month on all emails.
- Pros: stable/predictable, uses all data, easy to test & version, rollback possible.
- Cons: **stale** between retrains, slow to adapt, retrain cost grows with data.

**Online learning** — learn **continuously from a stream**, updating after each instance (or small group). Training and predicting happen together.
- Metaphor: flashcards — one card, small update, next card.
- **Learning rate** = dial for how much each example changes the model. Too big → jumpy/forgetful; too small → slow to adapt.
- Examples: recommendations updating per click; fraud/stock systems reacting live. (Labels still arrive — clicks, confirmed fraud — just quickly.)
- **Concept drift**: the world changes (spam words change), so old patterns decay. Online adapts; batch goes stale.
- Risks: bad/poisoned data learned instantly, forgetting old patterns, harder to test/version.
- **Mini-batch**: small groups at a time — the middle ground most real systems use.

| | Batch | Online |
|---|---|---|
| Data | all at once | stream |
| Update | retrain from scratch (full data) | nudge per instance/mini-batch |
| Adaptation | slow (scheduled) | immediate |
| Stability | frozen, predictable | always moving, can be jumpy |
| Cost | one big bill per retrain | tiny constant updates |

**Rule:** stable world / correctness first → batch. Fast drift / delay is costly → online (guard the stream).

## Part B — What does it remember?

Running example: S1 (8.5, 125) placed, S2 (7.5, 110) placed, S3 (6.5, 95) not, S4 (9.0, 130) placed, S5 (6.0, 90) not, S6 (8.0, 120) placed. New student **S9 (7.2, 108)**.

**Instance-based learning** — **memorise the training examples**; predict by **similarity** (distance = similarity, Day 4). S9's nearest neighbours: S2 (~2), S6 (~12), S3 (~13) → votes: placed, placed, not → **placed (2–1)**. (Its famous algorithm comes later in the course.)
- Pros: ~no training time, adapts by adding examples, explains itself ("similar students were placed").
- Cons: stores everything, prediction slows as data grows, sensitive to irrelevant/badly scaled columns.

**Model-based learning** — fit a **general rule** (e.g. a line separating placed/not), then **throw the data away**. The rule = a few numbers (**parameters** = dials); training = turning dials until the rule fits. S9 falls above the line → **placed**.
- Pros: fast prediction, tiny storage, generalises to unseen regions.
- Cons: rule shape is an assumption (wrong shape = wrong answers), training takes effort, thinner explanations.

| | Instance-based | Model-based |
|---|---|---|
| Storage | all examples | only parameters |
| Training | just store | fit the rule (dials) |
| Prediction | compare vs memory (slows with data) | apply rule (instant) |
| Explanation | similar past cases | the rule + where you fall |
| Adaptation | add examples | retrain / update dials |

**Rule:** modest data + must show reasoning → instance-based. Instant prediction / tiny model / far-from-training cases → model-based.

## Part C — Putting it together

|  | Model-based | Instance-based |
|---|---|---|
| **Batch** | spam filter retrained monthly | hospital case library, refreshed periodically |
| **Online** | recommendation rule nudged per click (mini-batch) | streaming memory of known fraud cases |

**Confusions:** online ≠ internet/online classes (it means learning from a stream); "batch size" in deep learning = mini-batch packet size; instance-based still learns (storage, distance, vote choices).

**Decision flow:** ① How fast must it adapt? (batch vs online) ② Memorise or rule? (instance vs model)

**One-liners:** Batch = learn everything at once, then freeze. Online = learn a little from each example, forever. Instance-based = memorise examples, neighbours vote. Model-based = learn one rule, discard data, calculate.
