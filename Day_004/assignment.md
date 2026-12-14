# Day 4 — Assignment
## Unsupervised + Reinforcement Learning in Depth
**Time: 20–25 minutes · No code · Write on paper or in a notebook**

Do this honestly before checking the solutions. Short, clear reasoning beats long answers.

---

### Q1. Group the customers by eye (5 marks)
Eight customers of a shop (spending per visit in rupees, visits per month):

| Customer | Spend | Visits |
|---|---|---|
| A | 200 | 2 |
| B | 250 | 3 |
| C | 300 | 14 |
| D | 180 | 16 |
| E | 2400 | 8 |
| F | 2600 | 10 |
| G | 220 | 15 |
| H | 2800 | 7 |

a) Sketch the dots (spending →, visits ↑) and draw the natural groups. How many groups did you choose, and why?
b) Name each group, the way a human would after seeing the pile.
c) A new customer spends 260 rupees and visits 13 times a month. Which group does she join, and what decided it?
d) Suggest one different offer for each of your groups.

### Q2. Count the bills (4 marks)
Out of 80 shopping bills: tea appears on 50 bills. Tea and sugar appear together on 40 bills. Tea and shampoo appear together on 3 bills.
a) Which pair is associated, and what counting convinced you?
b) Why must an association "beat background luck"? Give the trap in one line.
c) What could the shop do with this discovery?

### Q3. Walk the grid game (5 marks)
Same game as the lecture: 4×4 grid, start bottom-left, goal top-right (+10), pit in the middle (−10), every step −1.
a) An agent takes 9 steps, avoids the pit, and reaches the goal. What is its score? Show the counting.
b) Another agent takes 5 steps and falls in the pit, and the round ends. Score?
c) The shortest safe path is 6 steps. What is the best possible score?
d) The agent knows the safe 6-step path but sometimes tries an unknown shortcut. Name this tension, and say when trying the shortcut is wise.

### Q4. Name the pieces (3 marks)
A robot arm learns to pick up boxes. It gets +5 for a successful grip, −2 for dropping a box, and −1 for every move it makes.
Name the agent, the environment, one possible state, one possible action, and the reward. Then explain in one line why the reward here is not a label.

### Q5. Classify the scenario (6 marks)
For each, state supervised / unsupervised / reinforcement, with one line of justification.
a) A hospital groups 50,000 patients by symptoms and test results, with no diagnosis given, to plan wards.
b) A bank predicts loan default from 10 years of records marked repaid/defaulted.
c) A game character earns points for coins, loses points for falling, and improves over thousands of games.
d) A music app groups songs by how they sound, using no genre labels.
e) An email filter learns from messages users marked spam / not spam.
f) A shop finds that shoe buyers usually add socks, counted from past orders with no labels.

---
**Total: 23 marks.** Solutions + marking guide are in `assignment_solutions/`.
