# Day 3 — Notes (one page)
## Supervised Learning in Depth: Classification vs Regression (concept-first, no formulas)

**The deciding test:** look at the **output column** (the answer you predict).
- Answer is a **category** from a fixed list → **Classification** ("which one?")
- Answer is a **number** on a scale, in-between values allowed → **Regression** ("how much?")
- Only the output decides — not the inputs, not the topic, not the dataset.

## Part A — Classification (sorting into labelled boxes)
**Definition:** supervised task where output is a category/class/label from a fixed list; learn from labelled past examples, assign a category to new examples.
- **Binary** = 2 categories (placed/not, spam/not, disease yes/no, churn, fraud, loan approve/reject).
- **Multiclass** = many categories (fruit, digit 0–9, email inbox/promo/social, sentiment pos/neg/neutral, language). More boxes ≠ regression.
- **Mechanism picture:** model divides the map into **regions** (one per category) separated by a **fence = decision boundary**. New example lands in a region → gets that label. (Fence maths: later; boundary shapes vary by algorithm.)
- **Confidence/probability:** "70% sure placed" ≈ 7 of 10 similar students placed. Far from fence = confident (95%); near fence = unsure (55%); on fence = coin toss. The % is trust, the **category is still the answer**.
- **Two mistakes:** **false alarm** (real mail → spam folder) vs **missed case** (spam → inbox). Costs differ: disease model fears missed cases; spam filter fears false alarms. Formal counting: Day 46+.
- **Accuracy (plain):** test on unseen examples, count correct — 9 of 10 right = 90%. Always ask: tested on fresh data? which mistake type?
- Limits: crude boxes, new kind forced into old category, borderline errors.

## Part B — Regression (reading a number off a trend)
**Definition:** supervised task where output is a **continuous number** (salary, price, marks, temperature, demand); in-between values allowed (₹6.05 lakh).
- **Mechanism picture:** scatter dots (CGPA vs salary) form a noisy rising cloud; model fits a **best-fit trend line** through the middle (training = line rotates/shifts/settles; maths Day 31). Predict: go up from input to line, across to axis, read number (CGPA 7.2 → ≈₹6 lakh/yr).
- **Error = vertical gap** between real dot and line, in real units. Small gaps good; **close is good, nearer is better** (unlike classification borders).
- Good line threads the cloud's middle; never chase every dot (pattern vs noise).
- Examples: house price, salary, marks, sales, power demand, rainfall, delivery minutes.
- Limits: pattern may bend (straight line is today's picture only), **extrapolation** outside training territory is blind, missing inputs still matter, precise-looking ≠ certain.
- Name "regression" is historical — it does **not** mean going backwards.

## Part C — Side by side & tricky cases
| | Classification | Regression |
|---|---|---|
| Output | category (fixed list) | number (scale) |
| Asks | which one? | how much / how many? |
| Picture | regions + fences | trend line through cloud |
| Mistake | false alarm / missed case | vertical gap (too high/low) |
| Close | borderline, confidence drops | near = good, nearer = better |

- **Same data, different question:** "What price?" → regression; "Above ₹50 lakh, yes/no?" → binary classification. The question defines the problem.
- **Star ratings 1–5:** fixed labels, off-by-one = wrong → classification; 3.7 allowed, closeness matters → regression. Choose deliberately, state why.
- Whole-number quantities (goals, customers) → regression thinking. 1000 categories → still classification. Numeric inputs prove nothing.
- **Both need:** labelled examples, enough variety, honest label quality. Garbage in, garbage out.
- **Decision flow:** exact question → category or number? → binary/multiclass or units/closeness → what do mistakes cost?
