# Day 2 — Notes (one page)
## Types of Machine Learning (4 types)

**The one deciding question:** Do we have **labelled answers** (answer tags on examples), or not? A **label** = the answer tag (e.g. placed / not placed). **Features** = the clues (e.g. CGPA, IQ).

## The 4 types

### 1. Supervised Learning — teacher with an answer key
Learn from **labelled examples**; find the clues→answer pattern; **predict** answers for new examples.
- Examples: placement prediction (6 students), spam filter.
- Two flavours (Day 3 in depth): **classification** = category answer (placed/not, spam/not); **regression** = number answer (salary, house price).
- Strengths: clear goal, measurable score (hidden test examples), fits business problems, most mature tools.
- Weakness: **labels are expensive** — experts tag slowly, labels arrive late, wrong labels teach errors.

### 2. Unsupervised Learning — sorting a mixed basket
Learn from **unlabelled examples**; no prediction — discover **hidden groups/structure**. **Clustering** = grouping by similarity.
- Examples: grouping students, customer groups (bargain hunters, loyal, window shoppers, premium), song playlists, odd-one-out fraud.
- No single right answer (colour vs size vs sweetness) — judge by **usefulness**, not accuracy.
- Strengths: no labels needed, discovers the unknown, great first exploration. Weaknesses: groups hard to interpret, no clear score, clue choice matters.

### 3. Semi-Supervised Learning — your photo gallery
**Few labelled + many unlabelled** examples. Labels give meaning; raw data gives structure. Tag 10 photos, phone groups thousands.
- **Self-training:** train on few labels → predict unlabelled → keep only confident predictions as new labels → retrain, repeat.
- Examples: medical scans (few doctor-marked), documents, speech, spam.
- Strengths: labelling cost drops, uses ignored data. Weaknesses: delicate; mistakes can amplify; harder to judge.

### 4. Reinforcement Learning — training a dog / learning a game
No labels. **Agent** (learner) takes **actions** in an **environment** (world), receives **rewards/punishments**, learns a **policy** (strategy) by **trial and error**.
- Examples: chess/Go, robot vacuum, warehouse robots, recommendations, traffic/energy.
- Difficulties: **delayed reward / credit assignment** (which move deserved credit?), **exploration vs exploitation** (try new vs use known), huge practice needed, reward design is tricky (reward the wrong thing → agent does the wrong thing cleverly).

## Side-by-side

| | Supervised | Unsupervised | Semi-supervised | Reinforcement |
|---|---|---|---|---|
| Labels? | all tagged | none | few tagged | none — rewards |
| Feedback | answer key | similarity | labels + structure | reward score |
| Example | spam filter | customer groups | photo gallery | chess, robots |
| Output | prediction | groups | prediction | strategy (policy) |

## Decision flow — which type is my problem?
1. Actions over time + score feedback? → **Reinforcement**
2. Labels for most data? → **Supervised**
3. Few labels + mountain of raw data? → **Semi-supervised**
4. No labels, want groups/structure? → **Unsupervised**

## Common confusions
- Unsupervised ≠ useless: groups are valuable; different question ("how is data organised?").
- Reward ≠ label: a label states the correct answer in advance; a reward only grades what you did.
- Semi-supervised ≠ half-hearted: deliberate strategy for few-labels + abundant-raw-data.

**Next (Day 3):** Supervised in depth — classification vs regression.
