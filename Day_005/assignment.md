# Day 5 — Assignment
## Batch vs Online + Instance vs Model-Based Learning
**Time: 20–25 minutes · No code · Write on paper or in a notebook**

Do this honestly before checking the solutions. Short, clear reasoning beats long answers.

---

### Q1. Classify the system (6 marks)
For each system, state **batch or online** AND **instance-based or model-based** (where it applies), with **one line** of justification.

a) A bank retrains its loan-approval model every quarter on all past applications, tests it for two weeks, then releases it.
b) A video app reshuffles your recommendations within moments of every video you skip or finish.
c) A doctor's tool stores 50,000 past patient records and estimates a new patient's outcome from the most similar past patients.
d) A weather service fits one forecasting rule on 30 years of data, ships the rule to phones, and deletes the training data from the phones.

### Q2. Neighbour vote by hand (5 marks)
Stored students: S1 (8.5, 125) placed · S2 (7.5, 110) placed · S3 (6.5, 95) not placed · S4 (9.0, 130) placed · S5 (6.0, 90) not placed · S6 (8.0, 120) placed.

A new student **S10 (6.8, 100)** arrives.
a) Estimate the distance from S10 to each stored student (rough values are fine — use the IQ gap as your guide, as in the lecture).
b) Who are the 3 nearest neighbours, and what do they vote?
c) What is the prediction? Would using 5 neighbours change it?

### Q3. Same student, rule instead (3 marks)
A model-based system learned this rule from the same six students: *"Predict placed if CGPA ≥ 7.0 and IQ ≥ 105, otherwise not placed."*
a) What does the rule predict for S10 (6.8, 100)? For S9 (7.2, 108)?
b) The rule is only a few numbers. What are those numbers called, and what happened to the six students after training?

### Q4. Design decision — staleness (3 marks)
A payments company detects fraud. Fraudsters invent a new trick roughly every week; each undetected trick costs the company heavily within days. The team proposes retraining their model once a month on all data.
a) Batch or online — what do you recommend, and why?
b) Name one safeguard you would add because of your choice.

### Q5. Design decision — poisoned stream (3 marks)
A shopping site updates its recommendation model after every single click. A competitor starts sending thousands of fake clicks to push junk products.
a) What is this attack exploiting, in today's vocabulary?
b) Give two defences that keep the system adaptive but safer.

### Q6. Explain it back (2 marks)
In 3–4 lines, explain to a friend why "online learning" has nothing to do with the internet — and what it actually means.

---
**Total: 22 marks.** Solutions + marking guide are in `assignment_solutions/`.
