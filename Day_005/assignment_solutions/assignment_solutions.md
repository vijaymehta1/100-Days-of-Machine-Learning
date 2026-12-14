# Day 5 — Assignment Solutions + Marking Guide
## Batch vs Online + Instance vs Model-Based Learning (22 marks)

**Marking principle:** award the mark for the correct classification/answer; award the reasoning mark for any justification that names the deciding property (adaptation speed, staleness, storage, similarity, rule shape). Accept equivalent wording.

---

### Q1. Classify the system (6 marks — 1.5 each: ½ batch/online, ½ instance/model, ½ justification)
a) **Batch + model-based.** Retrained quarterly on all data, tested, then frozen until the next release; a fitted rule is what gets released.
b) **Online (mini-batch in practice) + model-based.** The recommendation rule updates continuously from the click stream; no scheduled retrain. (Accept "online" alone with justification if instance/model is argued either way — the deciding property is continuous updating.)
c) **Instance-based** (batch-refreshed memory is acceptable). No rule is fitted; stored records are searched by similarity and similar patients decide.
d) **Batch + model-based.** One rule fitted on all data at once; only the rule (parameters) ships, training data discarded — tiny storage, instant prediction.

### Q2. Neighbour vote by hand (5 marks)
Distances from S10 (6.8, 100), approximately (IQ gap dominates):
- S3 (6.5, 95): **≈5** · S2 (7.5, 110): **≈10** · S5 (6.0, 90): **≈10** · S6 (8.0, 120): ≈20 · S1 (8.5, 125): ≈25 · S4 (9.0, 130): ≈30
(2 marks: correct ordering of the three nearest; exact values not required.)

a/b) 3 nearest neighbours: **S3 (not placed), S2 (placed), S5 (not placed)** → votes: not placed 2, placed 1. (2 marks)
c) Prediction: **not placed**. With 5 neighbours, S6 (placed) and S1 (placed) join → placed 3, not placed 2 → **yes, the prediction flips to placed**. (1 mark — bonus insight: how many neighbours vote is a real design choice, which is why the famous neighbour algorithm later in the course treats it carefully.)

### Q3. Same student, rule instead (3 marks)
a) S10 (6.8, 100): CGPA < 7.0 and IQ < 105 → **not placed** (agrees with the 3-neighbour vote). S9 (7.2, 108): both conditions met → **placed**. (2 marks)
b) The numbers are the model's **parameters** (the "dials"). After training, the six students are **thrown away** — only the rule is kept. (1 mark)

### Q4. Design decision — staleness (3 marks)
a) **Online / mini-batch.** The pattern drifts weekly (concept drift) and staleness is expensive within days; a monthly frozen batch model would miss each new trick for weeks. (2 marks)
b) Any one safeguard: validate/filter incoming labelled cases before updating; cap the learning rate so single cases can't swing the model; monitor accuracy and keep a rollback version; run a stable batch model alongside as a check. (1 mark)

### Q5. Design decision — poisoned stream (3 marks)
a) It exploits online learning's core risk: **bad/poisoned data is learned instantly**, with no checkpoint — the model absorbs fake clicks as if they were genuine taste. (1 mark)
b) Any two: mini-batches instead of single clicks (one fake crowd must be bigger to matter); anomaly/bot filtering of the stream before updating; small learning rate so bursts move the model slowly; periodic batch retrain on cleaned data to reset drift; monitoring + rollback. (2 marks)

### Q6. Explain it back (2 marks)
Model answer: "Online" describes **timing, not connectivity**. An online model learns continuously from a stream of examples, updating after each one (or small group), instead of training once on everything and freezing. It can run on a machine with no internet at all — what matters is that learning never stops while data keeps arriving. (2 marks: 1 for rejecting the internet meaning, 1 for the stream/updating definition.)

---
**Score guide:** 19–22 excellent, ready for Day 6 · 14–18 good, re-read the two comparison tables in `notes.md` · below 14, rewatch Part A or B (whichever questions you missed) and redo Q1 + Q4.
