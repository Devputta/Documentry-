

# Zippto Night Owl — Project Development Diary

**Project:** Zippto Night Owl Data Analyst Assessment  
**Developer:** DevPutta  
**GitHub:** https://github.com/Devputta/Zippto-Night-Owl  
**Live Dashboard:** https://zippto-night-owl-mp.streamlit.app  
**Technology:** Python, DuckDB, SQL, Streamlit, Plotly

---

## 1. Project Objective

The objective was to analyse late-night grocery delivery operations between midnight and 4 AM over eight weeks.

The business wanted to understand:

- Are late-night orders profitable?
- Does free delivery increase customer orders?
- Does increased order frequency improve profitability?
- Which cities perform poorly?
- What should the CFO recommend?

## 2. Daily Development Timeline

### Day 1 — 22 December 2026
**Project Setup and Data Cleaning**

Work completed:
- Selected Python, SQL, DuckDB and Streamlit.
- Set up the project in VS Code.
- Started analysing the raw CSV datasets.
- Identified duplicate records.
- Standardised 13 city-name variations into four cities.
- Handled UTC and IST timestamps.
- Identified test orders and refund records.
- Started SQL business questions.

Initial findings:
- Raw order rows: 340,249
- Delivered orders: 316,981
- Duplicate rows removed: 3,702
- Refunds matched: 10,005
- UTC timestamp rows: 102,224

What I learned:
Data quality is important because incorrect cleaning can affect every business metric.

### Day 2 — 23 December 2026
**SQL Analysis and Experiment Evaluation**

Work completed:
- Developed SQL queries for business questions.
- Calculated order volume and revenue.
- Analysed night and daytime performance.
- Started free-delivery experiment analysis.
- Compared treatment and control groups.
- Developed dashboard data processing.

Experiment groups:
- Free delivery: 21,098 users.
- Control: 20,902 users.

Initial experiment findings:
- Free-delivery night orders per user: 0.747
- Control night orders per user: 0.650
- Relative lift: 14.85%

What I learned:
An increase in order frequency does not automatically mean an increase in profitability.

### Day 3 — 24 December 2026
**Experiment Interpretation and Report Improvements**

Work completed:
- Reviewed statistical results.
- Improved experiment explanations.
- Corrected AOV interpretation.
- Improved business recommendations.
- Reviewed report calculations and documentation.
- Updated README explanations.

Important learning:

AOV among night buyers is descriptive because the treatment can influence who becomes a night buyer. It should not automatically be treated as a causal experiment result.

Business finding:

Free delivery increased night order frequency, but the additional frequency did not compensate for the contribution-margin reduction.

### Day 4 — 25 December 2026
**Store Cost Fix, Testing and AI Judgment**

Work completed:
- Corrected store-cost calculations.
- Updated Q6 and Q7 SQL calculations.
- Updated the hour-by-city margin calculation.
- Added automated tests.
- Expanded AI judgment documentation.
- Updated the final PDF report.

Store-cost correction:

The analysis covers 56 calendar nights. Store costs must be calculated using actual calendar nights rather than only dates containing orders.

Automated testing:

Created `tests/test_project.py` with eight tests:

1. Cleaning counts.
2. Unique delivered orders.
3. Refund matching.
4. Calendar-night calculations.
5. Margin queries.
6. Dashboard data consistency.
7. Experiment results.
8. Dashboard filtering and reset.

Reported result: All eight tests passed locally.

AI judgment:

Documented six AI-related mistakes and their corrections:

1. Incorrect refund matching.
2. Dashboard reset-button failure.
3. Hour-band chart formatting.
4. Missing experiment balance checks.
5. Incorrect AOV testing interpretation.
6. Incorrect store-cost calculation.

Also documented two incorrect review claims and how they were checked.

Latest recorded commit:

`709d607` — Add tests, unify store cost, expand AI judgment.

What I learned:

AI-generated code and review comments must be validated. Automated tests and manual browser checks are both important.

### Day 5 — 26 December 2026
**Final Project Review**

Focus:
- Reviewed SQL and dashboard consistency.
- Checked report explanations.
- Reviewed experiment conclusions.
- Prepared the final project materials.

### Day 6 — 27 December 2026
**Live Dashboard Verification**

Work completed:
- Opened the deployed Streamlit dashboard.
- Selected the night-only filters.
- Checked the final margin result.

Filters used:

| Filter | Selection |
|---|---|
| Since launch | ON |
| City | All cities |
| Time of day | 00-04 night |
| Experiment group | All groups |
| Week range | Full 8 weeks |

Verified dashboard results:

| Metric | Result |
|---|---:|
| Orders | 29,343 |
| GMV | ₹1.39 Cr |
| AOV | ₹475 |
| Margin per order | -₹21.52 |
| Repeat rate | 85.7% |
| On-time | 80.3% |

Important result:

**Night contribution margin = -₹21.52 per order.**

The live dashboard matched the key report finding.

### Day 7 — 28 December 2026
**Assessment Submission and AI Walkthrough Preparation**

Submission completed:
- GitHub repository submitted.
- Live dashboard link submitted.
- PDF report submitted.

Next assessment stage:

AccioMatrix AI walkthrough.

Instructions:
- 20-minute interview.
- Laptop or desktop required.
- Camera ON.
- Working microphone.
- Answer questions verbally.
- One uninterrupted session.
- Complete within 48 hours after receiving the walkthrough link.

Preparation topics:
- Project architecture.
- SQL and data cleaning.
- Python and DuckDB.
- Contribution margin.
- Experiment analysis.
- Statistical interpretation.
- Dashboard functionality.
- AI usage and validation.
- Business recommendations.

---

## 3. Project Architecture

```text
Raw CSV Datasets
       |
       v
SQL Data Cleaning
       |
       v
DuckDB Analysis
       |
       +-------------------+
       |                   |
       v                   v
Business Questions    Experiment Analysis
       |                   |
       +---------+---------+
                 |
                 v
          Dashboard Data
                 |
                 v
          Streamlit App
                 |
                 v
          Business Report
```

## 4. Important Project Results

| Metric | Result |
|---|---:|
| Raw rows | 340,249 |
| Delivered orders | 316,981 |
| Duplicate rows removed | 3,702 |
| Refunds matched | 10,005 |
| Night order share | 16.89% |
| Day AOV | ₹575.30 |
| Night AOV | ₹475.08 |
| Day margin per order | ₹97.17 |
| Night margin per order | -₹21.52 |
| Night repeat rate | 85.72% |
| Night refund rate | 2.72% |
| Free-delivery night orders/user | 0.747 |
| Control night orders/user | 0.650 |
| Relative order-frequency lift | 14.85% |

## 5. Main Business Recommendation

The analysis indicates that late-night delivery is currently unprofitable after including store costs.

Recommendations:

1. End the free night-delivery offer.
2. Reduce night-store exposure in Gurugram and Hyderabad.
3. Give Bengaluru and Mumbai four weeks for further profitability review.
4. Monitor contribution margin, refund rate and on-time delivery.

## 6. Important Files

| File | Purpose |
|---|---|
| `sql/01_clean.sql` | Data cleaning |
| `sql/02_questions.sql` | 12 business questions |
| `sql/03_unit_economics.sql` | Unit economics |
| `src/experiment.py` | Experiment analysis |
| `src/build_dashboard_data.py` | Dashboard data preparation |
| `dashboard/app.py` | Streamlit dashboard |
| `tests/test_project.py` | Automated testing |
| `reports/build_report.py` | PDF generation |
| `reports/report.pdf` | Final report |
| `README.md` | Project documentation |

## 7. AI Walkthrough Preparation Questions

1. What business problem did you solve?
2. Why did you select DuckDB?
3. How did you remove duplicates?
4. How did you match refunds?
5. Why did you convert UTC to IST?
6. How did you calculate contribution margin?
7. Why is night margin negative?
8. What is the difference between treatment and control?
9. What does 14.85% lift mean?
10. What is a p-value?
11. Why is AOV descriptive?
12. How does your dashboard work?
13. How did you test your project?
14. What mistakes did AI make?
15. What would you improve?

## 8. Future Improvements

- Add night-demand forecasting.
- Analyse daytime behaviour of night customers.
- Improve automated testing coverage.
- Make store-cost assumptions configurable.
- Add more detailed dashboard comparisons.

## 9. Final Learning

This project helped me understand the complete data analytics workflow:

- Data cleaning.
- SQL querying.
- Python programming.
- Statistical analysis.
- Experiment evaluation.
- Dashboard development.
- Business decision-making.
- AI-assisted development and validation.

**My main takeaway:**

A good data analyst does not only calculate numbers. They validate the data, understand the results and communicate what the business should do next.
