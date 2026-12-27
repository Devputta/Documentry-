# My AI Walkthrough Experience: Zippto Night Owl

**Author:** Mahadevu M P · **Track:** Data Analyst (Gen AI), Build · **Date:** December 2026

---

## Contents

- [The project](#the-project)
- [The walkthrough](#the-walkthrough)
- [Why I used these tools](#why-i-used-these-tools)
- [What else I could use](#what-else-i-could-use)
- [What I learnt](#what-i-learnt)
- [Next time](#next-time)

## The project

I checked whether Zippto's midnight delivery makes or loses money. Each night order loses ₹21.52, while a day order earns ₹97.17. Free delivery increased night orders at first, but the increase faded to zero by week 8.

## The walkthrough

It was a good experience. The questions were mainly about Python, SQL and margin, including why I used them and what other techniques I could use. Two questions felt complicated.

## Why I used these tools

| Choice | Reason |
|---|---|
| SQL (DuckDB) | Cleans and counts lakhs of rows directly from CSV files |
| Python | Statistical tests, dashboard and automated tests |
| Contribution margin | Shows the money left after the costs of each order |

## What else I could use

These are ideas I did not build.

| Area | Option | Why it helps |
|---|---|---|
| Data | pandas or PostgreSQL | Another way to clean, or a proper database |
| Dashboard | Power BI or Tableau | Common drag-and-drop tools |
| Margin | What-if analysis | Shows the effect of changing fees or stores |
| Experiment | CUPED, regression or bootstrap | Checks the result more carefully |
| Demand | Time-series forecasting | Predicts night orders |

## What I learnt

1. **Clean the data first.** Mixed time zones, duplicates and refunds can change the answer.
2. **Look at the whole cost.** A night order earns ₹48.71 before store cost, but loses money after it.
3. **More orders do not mean more profit.** Free delivery raised orders but reduced margin.
4. **Watch results over time.** An average can hide a fading effect.
5. **Test on the real screen.** My reset button failed in the browser after an automated test had passed.
6. **Check AI output.** AI helped a lot, but it made mistakes and some review claims were wrong.
7. **Explain the "why".** Knowing what the code does is not enough.

## Next time

- Practise explaining each choice and one alternative to it.
- Learn SQL window functions and joins by writing them myself.
- Learn the statistics behind p-values and confidence intervals.
- Keep answers short, and say honestly when I do not know.
