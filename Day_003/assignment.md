# Day 3 — Assignment
## Supervised Learning in Depth: Classification vs Regression
**Time: ~20 minutes · No code · Write on paper or in a notebook**

Do this honestly before checking the solutions. One clear line of justification beats a long vague answer. Use the deciding test every time: *look at the output column — category or number?*

---

### Q1. Classify the problem (8 marks)
For each, state **classification (binary/multiclass) or regression**, with one line of justification naming the output.

a) Predict whether a student will pass the DBMS exam (pass/fail) from attendance and past marks.
b) Predict the exact marks (0–100, decimals allowed) that student will score.
c) Label a photo as cat, dog, bird, or fish.
d) Predict tomorrow's electricity demand for a city, in megawatts.
e) Predict whether a bank transaction is fraud or genuine.
f) Predict how many minutes a food delivery will take.
g) Sort support tickets into billing, technical, or account.
h) Predict a cricketer's runs in the next match (closeness matters; 47 vs 50 is a good guess).

### Q2. Same data, both questions (4 marks)
Take house data (size, rooms, location, past selling prices).
a) Write one **regression** question for this data.
b) Write one **binary classification** question for the same data.
c) In one sentence: what changed between (a) and (b) — the data, the inputs, or the question?

### Q3. Argue the border case (3 marks)
A movie app predicts star ratings. Argue both sides in 2–3 lines each:
a) When is this classification?
b) When is this regression?
c) Which would you choose if being off by one star is "close enough" for recommendations? Why?

### Q4. Which mistake hurts more? (4 marks)
a) Disease screening model: false alarm vs missed case — which is worse, and what should the model prefer?
b) Spam filter: false alarm vs missed case — which is worse, and why is it the opposite of (a)?
c) A model is "90% accurate" on both problems. Why is that number alone not enough to trust it?

### Q5. Explain it back (3 marks)
In your own words, 4–6 lines total, no formulas:
a) What does the fence picture mean in classification, and what does "55% sure" tell you?
b) What does the trend line mean in regression, and what is the error?
c) State the deciding test in one sentence.

**Total: 22 marks.** Self-mark with `assignment_solutions/` only after attempting everything.
