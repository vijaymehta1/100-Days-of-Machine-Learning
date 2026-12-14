# Day 4 — Notes (one page)
## Unsupervised + Reinforcement Learning in Depth

Both types learn **with no answer key**. Unsupervised finds structure; reinforcement improves behaviour from a score.

## Part A — Unsupervised learning (no labels, discover structure)

**Clustering** = finding natural groups. Customers as dots (spending →, visits ↑): budget shoppers (low/low), bargain hunters (low spend, frequent visits), premium (high spend, regular).
- **Similarity = closeness** on the picture. Close dots = similar behaviour; far dots = different.
- Intuition: each group has a **heart (centre)**; a dot joins the **nearest heart**. (The famous method built on this comes in Phase 6 — no algorithm steps today.)
- **Number of groups is a judgement call**: 2 mixes different people, 3 tells a clean story, 5 may invent tiny meaningless pieces. Purpose decides (how many different treatments can you actually give?).
- Using clusters: different offer per group (budget = low prices, bargain = sale alerts, premium = early access).

**Association** = things that appear together ("people who bought X also bought Y"). Count by hand: 100 bills → bread on 60 → bread+butter on 45, bread+shampoo on 4. A real association must beat background luck (popular items meet often anyway).

**Squashing many columns into a map** (dimensionality reduction, intuition only): 50 columns → a 2-direction map you can see, like compressing a photo. Why: seeing patterns, dropping clutter/noise, speed later. Price: some detail is always lost — check what was lost. (Named methods + maths: later phase.)

**Limits:** no answer key → **no score**; the machine groups even pure noise (some groups are mirages); **naming groups is human work**; the columns you choose decide the groups.

## Part B — Reinforcement learning (learn behaviour from rewards)

Vocabulary, on the 4×4 grid game (step −1, pit −10, goal +10):
- **Agent** = the learner (player / dog / robot brain). **Environment** = the world that answers back (grid, pit, goal, rules).
- **State** = where am I now? **Action** = one choice (up/down/left/right). **Reward** = a number after each action (+ good, − penalty).
- **Policy** = learned habit: in this state, take this action.

The loop, counted by hand: Round 1 wanders 14 steps into the pit → **−24**. Round 2 takes a safe 11-step route → **−1**. Round 3 finds the 6-step path → **+4**. Trial → consequence → adjustment, repeated.

- **Explore vs exploit**: favourite restaurant (safe, known) vs new restaurant (unknown). Explore early, exploit later; information has value.
- **Delayed reward / credit assignment**: chess win arrives 30 moves after the brilliant move — which action deserves credit?
- Real uses: game AI, robot arms, recommendations (lightly). Works where practice is cheap and scoring is clear.
- **Reward ≠ label**: a label reveals the correct answer; a reward only grades the consequence.
- Limits: needs huge practice; mistakes can be costly; reward design is delicate (wrong reward → cleverly wrong behaviour).

## Part C — The three types

| | Input | Feedback | Output |
|---|---|---|---|
| Supervised | labelled examples | answer key | prediction |
| Unsupervised | unlabelled data | the data itself | groups / patterns / map |
| Reinforcement | actions in an environment | reward score | policy (behaviour) |

**Decision flow:** Labels + must predict? → Supervised. No labels, structure to discover? → Unsupervised. Agent learning behaviour from a score? → Reinforcement.

**Confusions buried:** unsupervised still learns (structure); clustering ≠ classification (no labels, groups invented); reward ≠ label.

**Next (Day 5):** when does a model learn, and what does it remember? Batch vs Online, Instance vs Model-Based.
