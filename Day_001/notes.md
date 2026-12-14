# Day 1 — Notes (one page)
## 100-Days Roadmap + What is Machine Learning?

## Part 0 — The 100-days roadmap (10 phases)

| Phase | Days | What | After it, you can… |
|---|---|---|---|
| P1 Fundamentals | 1–10 | What ML is, types, challenges, setup, first toy project | Explain ML clearly in your own words |
| P2 Data Handling & Preprocessing | 11–22 | Clean messy data: missing, scaling, encoding, outliers | Turn messy data into model-ready data |
| P3 EDA | 23–30 | Explore data with charts and questions | Tell any dataset's story in an hour |
| P4 Regression | 31–42 | Predict numbers; house price project | Predict numbers and judge the predictions |
| P5 Classification | 43–58 | Predict categories; churn project | Build classifiers and explain their errors |
| P6 Unsupervised | 59–68 | Find hidden groups without labels; segmentation | Discover structure when no labels exist |
| P7 Optimisation | 69–78 | Honest testing, tuning, pipelines, imbalance | Improve a model and defend the score |
| P8 Ensemble | 79–88 | Teams of models: Random Forest, XGBoost… | Build competition-level models |
| P9 Deployment / MLOps | 89–96 | API, app, Docker, monitoring, go live | Ship a model as a real product |
| P10 Capstone | 97–100 | Full project + deploy + present; interview prep | Show proof: projects, live links, clear explanations |

**How each day works:** why → everyday analogy → definition → animated mechanism → pause-and-think → assignment. Slides, notes, scripts, assignments, datasets free on GitHub, day-wise. ~1 hour/day. Concept first: maths only when needed, after intuition; code starts when concepts are ready. End goal: build + deploy real ML projects, interview-ready understanding.

## Part 1 — Why ML? Rules fail
- Normal programs = exact hand-written rules (calculator). Perfect when rules are known and stable.
- Rule-based spam filter works at first, then spammers change words (FREE → FR33): rules explode, conflict, always one step behind.
- A child learns dog vs cat from **examples**, no rule book — and recognises a brand-new dog.

## Part 2 — What is ML?
**One line:** Machine learning learns **patterns from data (examples)** instead of following explicit hand-written rules.

Running example — 6 students: S1 (8.5, 125) placed · S2 (7.5, 110) placed · S3 (6.5, 95) not · S4 (9.0, 130) placed · S5 (6.0, 90) not · S6 (8.0, 120) placed. (CGPA, IQ)

- **Data** = recorded information. Each row = one **example**.
- **Feature** = a clue column (CGPA, IQ; in spam: words, sender, links).
- **Label** = the known answer (placed / not placed; spam / not spam).
- **Pattern** = the tendency linking clues to answer (higher CGPA + IQ → placed).
- **Model** = the captured pattern, the learned summary we keep and use.
- **Training** = studying labelled examples to build the model. **Prediction** = using the model to guess the label for a new case.

**The flip:**
- Traditional programming: **rules + data → answers**
- Machine learning: **data + answers → model** (the human becomes the teacher)

## Part 3 — AI vs ML vs DL (nested circles)
- **AI** (outer): making computers do things that seem intelligent — includes hand-written rules.
- **ML** (middle): the approach where the computer learns patterns from examples. ← this course
- **DL** (inner): ML with very large layered networks; huge data/compute. Later, after foundations.

## Part 4 — ML around you
Recommendations (clicks → next video), spam filter (labelled emails → new mail), maps ETA (past journeys → arrival time), face unlock (face examples → match?), voice assistant (recorded speech → words), fraud watch, keyboard prediction. Always ask: *what examples did it learn from, and what is it predicting?*

## Part 5 — How learning happens (glimpse)
**Examples → find pattern → test on new examples → mistakes improve it.** Judge a model on unseen examples, never only on memorised ones. **Generalisation** = the pattern works on new, unseen cases — the real goal of ML.

## Part 6 — When ML is NOT the answer + myths
- Exact fixed rules (calculator, tax, fees) → rules win. Certainty required → rules/engineering.
- No (good) data → nothing to learn. Exact answer known → count it, don't predict.
- Ask: good examples? pattern too complex/changeable for rules? occasional wrong guesses OK? All yes → ML earns its place.
- Myths: not magic, not a robot brain (a pattern-spotter, can be confidently wrong), bias in → bias out, it creates work for humans (data, features, testing, deployment).
