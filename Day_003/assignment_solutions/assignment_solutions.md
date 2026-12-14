# Day 3 — Assignment Solutions + Marking Guide
## Classification vs Regression (22 marks)

### Q1 (8 marks — 1 each: correct type + output-based reason)
a) **Binary classification** — output pass/fail, two categories.
b) **Regression** — output marks, a number on a scale, decimals/in-between allowed, closeness matters.
c) **Multiclass classification** — output one of four fixed labels.
d) **Regression** — output demand in megawatts, a quantity.
e) **Binary classification** — fraud/genuine, two categories.
f) **Regression** — output minutes, a quantity; near is good.
g) **Multiclass classification** — three fixed categories.
h) **Regression** — runs is a quantity; whole numbers still regress because closeness matters (47 vs 50 is good). *Common trap: answering classification because runs are whole — no mark without the closeness reason.*

### Q2 (4 marks)
a) e.g. "What price will this house sell for (in ₹ lakh)?" (1)
b) e.g. "Will this house sell for more than ₹50 lakh — yes or no?" Any yes/no threshold question (1).
c) Only the **question/output** changed; data and inputs are identical (2). The problem type is defined by the output the question demands.

### Q3 (3 marks)
a) Classification when output must be exactly one of five fixed labels (1–5 stars) and off-by-one counts as simply wrong (1).
b) Regression when in-between values like 3.7 stars are allowed and closer predictions are better (1).
c) Regression, because "close enough" means closeness matters and in-between values carry meaning (1). Accept classification only if justified by exact-label product behaviour — reasoning is what's marked.

### Q4 (4 marks)
a) **Missed case worse** (sick person told healthy); model should prefer rare misses even at the cost of more false alarms/extra tests (1.5).
b) **False alarm worse** (important real mail hidden in spam); opposite because the costs are reversed — one missed ad is cheap, one hidden admit card is not (1.5).
c) Accuracy hides the mistake mix: 90% could still mean missing most disease cases or hiding much real mail. Need false-alarm vs missed-case counts, and confirmation it was measured on fresh, unseen examples (1).

### Q5 (3 marks — 1 each, own words, no formulas)
a) Fence/regions: model divides the map into category territories; new example's side/region decides its label. 55% sure = barely leaning, near the border, low trust — candidate for human check.
b) Trend line: best-fit summary through the noisy cloud; prediction read off the line; error = vertical gap between real value and line, in real units.
c) Deciding test, e.g.: "Look at the output column — category means classification, number means regression."

**Marking notes:** award reasoning over labels; a correct label with a wrong reason (e.g. "inputs are numbers") earns half. Q1h and Q3 are the discriminators — they test closeness/in-between thinking, the core of Day 3.
