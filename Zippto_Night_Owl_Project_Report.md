# Zippto Night Owl --- Project Report

> **Business question:** Are late-night orders making or losing money?\
> **Assessment:** Data Analyst (Gen AI), Build\
> **Author:** Mahadevu M P\
> **Date:** December 2026

------------------------------------------------------------------------

## Table of contents

1.  [CFO Memo](#1-cfo-memo)
2.  [About the Author and
    Repository](#2-about-the-author-and-repository)
3.  [Problem Statement and
    Objectives](#3-problem-statement-and-objectives)
4.  [Requirements](#4-requirements)
5.  [Solution Approach](#5-solution-approach)
6.  [Data Quality](#6-data-quality)
7.  [Unit Economics and Analysis](#7-unit-economics-and-analysis)
8.  [The 12 Business Questions](#8-the-12-business-questions)
9.  [Experiment Readout](#9-experiment-readout)
10. [Dashboard](#10-dashboard)
11. [Conclusion](#11-conclusion)
12. [AI Judgment](#12-ai-judgment)
13. [References](#13-references)
14. [Appendix: SQL Queries](#appendix-sql-queries)

------------------------------------------------------------------------

## 1. CFO Memo

**Question:** Should Zippto keep midnight-to-4 AM delivery?

**Decision:** Not in its current form. End free night delivery, reduce
night stores in Gurugram and Hyderabad, and give Bengaluru and Mumbai
four weeks to reach break-even.

### Evidence

-   Each night order loses **₹21.52**; a day order earns **₹97.17**.
-   Free delivery raised night orders per user by **14.9%**, but lowered
    night margin per assigned user by **₹12.48** (before store cost).
-   The order lift fell from approximately **37% in week 1 to 0% in week
    8**.

### Risks

Demand may fall when the delivery fee returns, fewer stores may slow
delivery, and eight weeks of data cannot establish whether a long-term
habit has formed.

### Limitation

Charging the delivery fee alone does not make nights profitable. The
margin calculation excludes refunds; deducting them in full gives
**−₹34.44 per night order**.

### Success criteria after four weeks

-   Night contribution margin of at least **₹0 per order**.
-   Refund rate no higher than **2.72%**.
-   On-time delivery no lower than **80.3%**.
-   Track repeat rate after the fee returns.

------------------------------------------------------------------------

## 2. About the Author and Repository

-   **Author:** Mahadevu M P (BE)
-   **Email:** mahadevump657@gmail.com
-   **Education:** BE
-   **Assessment track:** Data Analyst (Gen AI), Build

  Item                Link
  ------------------- ----------------------------------------------
  GitHub repository   https://github.com/Devputta/Zippto-Night-Owl
  Live dashboard      https://zippto-night-owl-mp.streamlit.app

The repository contains the cleaning SQL (`sql/`), analysis scripts
(`src/`), dashboard (`dashboard/`) and report (`reports/`).

------------------------------------------------------------------------

## 3. Problem Statement and Objectives

Zippto, a 10-minute grocery app, launched midnight-to-4 AM delivery in
four cities and waived the delivery fee for a randomly selected half of
users. The CFO believes night operations lose money; the Growth team
believes they build a habit. The task is to evaluate these claims using
data.

### 3.1 Objectives

-   Clean the order data and record every correction.
-   Measure contribution margin by hour band and city.
-   Answer the 12 business questions.
-   Test the effect of free delivery, including whether the effect fades
    over time.
-   Publish a dashboard and provide a recommendation to the CFO.

------------------------------------------------------------------------

## 4. Requirements

### 4.1 Project requirements

  ID   Requirement             Covered in
  ---- ----------------------- ------------
  M1   Data quality            Section 6
  M2   Unit economics          Section 7
  M3   12 business questions   Section 8
  M4   Experiment readout      Section 9
  M5   Live dashboard          Section 10
  M6   One-page CFO memo       Section 1
  M7   AI judgment             Section 12

### 4.2 Software requirements

  Tool                    Purpose
  ----------------------- -------------------------------------
  Python 3                Scripts and statistics
  DuckDB                  SQL on CSV files
  pandas, SciPy           Data handling and statistical tests
  Streamlit, Plotly       Interactive dashboard
  Matplotlib, ReportLab   Charts and report generation
  Git, GitHub             Version control

------------------------------------------------------------------------

## 5. Solution Approach

**Night** means an order placed from **00:00 up to 04:00 IST**. **Since
launch** means on or after **28 September 2026**.

The workflow starts with the raw CSV files supplied with the assessment.
DuckDB SQL cleans them into a consistent `orders` table. That table
feeds the 12 business questions, the margin calculation and the
experiment analysis. The resulting outputs are then used in the
dashboard and report to keep the analysis consistent.

### Workflow

1.  Read the supplied raw CSV and JSON files.
2.  Normalize timestamps to IST and standardize city names.
3.  Deduplicate orders and remove test orders.
4.  Match refund records to their original orders.
5.  Build the delivered-only `orders` table.
6.  Run the business-question and unit-economics SQL.
7.  Analyze the randomized free-delivery experiment.
8.  Publish the Streamlit dashboard and report.

------------------------------------------------------------------------

## 6. Data Quality

### 6.1 Issues found and fixes

  ------------------------------------------------------------------------
  Issue                                Rows affected Fix
  --------------------- ---------------------------- ---------------------
  UTC timestamps mixed                       102,224 Added 5 hours 30
  with IST                                           minutes to UTC
                                                     timestamps

  City spellings                        13 spellings Mapped to four
                                                     canonical cities

  Repeated orders       3,702 (including 1,133 exact Kept one row per
                                             copies) order ID and status

  Test orders                     917 raw; 900 after Removed
                                       deduplication 

  Refunds stored as            10,005 after cleaning Matched to original
  negative rows                                      orders and
                                                     represented as
                                                     positive refund
                                                     amounts
  ------------------------------------------------------------------------

### 6.2 Row counts

  Stage                             Rows
  ---------------------------- ---------
  Raw                            340,249
  After deduplication            336,547
  After removing test orders     335,647
  Delivered                      316,981
  Refunded                        10,005
  Cancelled                        8,661

The cleaned `orders` table contains **delivered orders only**. Refund
amounts are attached to the corresponding delivered orders as positive
values. The SQL appendix therefore does not need a status filter for
this table.

Delivery time is recorded for all **316,981 delivered orders** (zero
missing), so the on-time calculation uses all delivered orders. Blank
delivery-time values belong to refund and cancelled rows.

### 6.3 Refund example

Order `O0000008` has GMV of **₹270.16**. Its refund row, `O0000008-R`,
has GMV of **−₹213.43**. The refund sign is reversed to produce a
positive refund amount of **₹213.43**.

Therefore:

\[ `\text{Net GMV}`{=tex} = ₹270.16 - ₹213.43 = ₹56.73 \]

Refund rate is calculated as total positive refund amount divided by
total GMV.

### 6.4 Cleaning sequence

Timestamps are converted to IST before assigning day or night bands.
Removing 3,702 repeated rows and 900 test rows leaves 335,647 rows. Of
these, 316,981 are delivered orders used for the business-question
analysis.

------------------------------------------------------------------------

## 7. Unit Economics and Analysis

### 7.1 Contribution margin formula

\[ `\text{Margin per order}`{=tex} = 0.22
`\times `{=tex}(`\text{GMV}`{=tex} - `\text{Discount}`{=tex}) +
`\text{Delivery Fee}`{=tex} - `\text{Rider Cost}`{=tex} - ₹7
`\text{ Packaging}`{=tex} - `\text{Night Store Cost}`{=tex} \]

The full-period night store cost is based on **₹2,300 per night-enabled
store × 16 stores × 56 nights**.

### 7.2 Margin build-up per order

  Component                          Day         Night
  ------------------------- ------------ -------------
  GMV                            ₹575.30       ₹475.08
  Net revenue                    ₹138.99       ₹113.71
  Rider cost                      ₹34.81        ₹58.00
  Packaging                        ₹7.00         ₹7.00
  Store cost                       ₹0.00        ₹70.23
  **Contribution margin**     **₹97.17**   **−₹21.52**

### 7.3 Demand

Night orders appear only from the launch date, 28 September 2026. After
launch, night orders account for **16.89% of all delivered orders**.
Night volume is substantially smaller than day volume, so fixed store
costs are spread over relatively few orders.

### 7.4 Orders by hour

Each hourly count represents delivered orders placed in that hour since
launch. Night hours are 00:00--03:59 IST. Together, these hours account
for 16.89% of orders. Night stores must remain open throughout the
four-hour window, so volume in every hour affects the economics.

### 7.5 Rider cost by hour

The rider-cost data comes from the supplied cost sheet. Average rider
cost is **₹58.00 at night**, compared with **₹34.81 during the day**.
This reduces the margin of every night order before store cost is
included.

### 7.6 Night margin by city

  City          Night margin per order
  ----------- ------------------------
  Hyderabad                    −₹52.14
  Gurugram                     −₹50.65
  Mumbai                        −₹9.41
  Bengaluru                     −₹1.77

All four cities are below zero. Hyderabad and Gurugram lose the most,
while Mumbai and Bengaluru are closer to break-even. This supports
treating the two city pairs differently in the recommendation.

### 7.7 Margin per order by hour band and city

  Hour band     Bengaluru   Gurugram   Hyderabad   Mumbai
  ----------- ----------- ---------- ----------- --------
  00--04           −₹1.77    −₹50.65     −₹52.14   −₹9.41
  04--10           ₹98.01     ₹97.75      ₹97.38   ₹97.37
  10--16           ₹98.86     ₹98.79      ₹97.53   ₹98.29
  16--20           ₹96.97     ₹98.29      ₹97.89   ₹97.32
  20--24           ₹94.44     ₹95.43      ₹95.72   ₹95.52

### 7.8 Break-even

Before store cost, a night order earns **₹48.71**. A store therefore
needs approximately **47 orders per night** to cover the fixed
night-store cost. Current average volume is approximately **33 orders
per store-night**.

Refunds are not deducted in the main break-even calculation, following
the supplied cost-sheet treatment. Deducting refunds in full gives a
margin of **−₹34.44 per night order**.

#### Store cost allocation

The report calculates fixed night-store cost across the full 56-night
period, charging every night-enabled store ₹2,300 per night, whether or
not the store receives orders.

The dashboard uses a weekly city-level allocation: each city's
night-enabled-store cost for seven nights is spread across that city's
night orders during the week.

Both methods produce the same total fixed store cost for these eight
complete weeks. For a partial week, the dashboard must use the actual
number of calendar nights rather than automatically charging seven
nights. The full-period calculation must likewise use the actual number
of nights in the analysis period.

Spreading fixed cost across orders is an allocation method; it does not
change the underlying fixed cost.

------------------------------------------------------------------------

## 8. The 12 Business Questions

  ------------------------------------------------------------------------
                            \# Question              Answer
  ---------------------------- --------------------- ---------------------
                             1 Delivered orders      316,981

                             2 Net GMV by city       Bengaluru
                                                     ₹3,21,23,772; Mumbai
                                                     ₹2,91,64,027;
                                                     Gurugram
                                                     ₹1,70,17,373;
                                                     Hyderabad
                                                     ₹1,68,15,853

                             3 Night share of orders 16.89%

                             4 AOV, night / day      ₹475.08 / ₹575.30

                             5 On-time, night / day  80.31% / 66.58%

                             6 Margin, night / day   −₹21.52 / ₹97.17

                             7 Worst city at night   Hyderabad, −₹52.14

                             8 Night repeat rate     85.72%

                             9 Refund rate, night /  2.72% / 1.81%
                               day                   

                            10 Duplicates removed    3,702

                            11 UTC rows              102,224

                            12 Orders per user, free 0.747 / 0.650; lift
                               / control             14.85%
  ------------------------------------------------------------------------

The SQL for each answer is provided in the appendix.

------------------------------------------------------------------------

## 9. Experiment Readout

### 9.1 Randomization checks

The experiment groups contained:

-   **Free delivery:** 21,098 users
-   **Control:** 20,902 users

No statistically significant imbalance was found in:

  Check                 p-value
  ------------------- ---------
  Group size              0.339
  Pre-launch orders       0.826
  City                    0.492
  Signup month            0.089

### 9.2 Experiment results

  ---------------------------------------------------------------------------
  Measure          Free delivery        Control     Difference        p-value
                                                      (95% CI) 
  --------------- -------------- -------------- -------------- --------------
  Night                    21.5%          21.2%    +0.4 points          0.377
  conversion                                     (−0.4 to 1.1) 

  Night orders             0.747          0.650   0.097 (0.067        \<0.001
  per assigned                                       to 0.126) 
  user                                                         

  AOV per night          ₹473.89        ₹474.34         −₹0.45     Not tested
  buyer                                                        
  (descriptive)                                                

  Night margin            ₹27.82         ₹40.30        −₹12.48        \<0.001
  per assigned                                      (−14.16 to 
  user, before                                         −10.80) 
  store cost                                                   
  ---------------------------------------------------------------------------

### 9.3 Interpretation

Free delivery did not clearly increase the share of users who ordered at
night: night conversion was 21.5% versus 21.2%, with a p-value of 0.377.

However, assigned users in the free-delivery group generated more night
orders per user on average. The difference was statistically
significant.

AOV covers only users who placed a night order. Because ordering is a
behaviour that the treatment could influence, AOV is presented as a
**descriptive comparison among night buyers**, not as a clean causal
treatment effect. No p-value or confidence interval is reported for this
conditional AOV comparison.

Night margin per assigned user was ₹27.82 in the free-delivery group and
₹40.30 in the control group. The difference of **−₹12.48 per assigned
user** was statistically significant. The additional order frequency did
not compensate for the contribution-margin reduction associated with
waived delivery fees.

### 9.4 Weekly lift and novelty

Lift measures how much higher night orders per assigned user were in the
free-delivery group than in the control group.

The lift was **36.6% in week 1** and **27.2% in week 2**, then declined
and was approximately zero in week 8. This pattern is consistent with a
novelty effect. Week 8 represents a single week, so a small lasting
effect cannot be ruled out.

### 9.5 Night margin per assigned user

The measure is total night margin over eight weeks divided by all users
assigned to each group, before store cost:

-   Free delivery: **₹27.82 per assigned user**
-   Control: **₹40.30 per assigned user**
-   Difference: **−₹12.48 per assigned user**

The result indicates that the additional night-order frequency did not
compensate for the waived delivery fee.

------------------------------------------------------------------------

## 10. Dashboard

**Live dashboard:** https://zippto-night-owl-mp.streamlit.app

The dashboard shows:

-   Orders
-   GMV
-   AOV
-   Margin per order
-   Repeat rate
-   On-time rate

Filters are available for city, hour band, week and experiment group.
The drill-down supports navigation from city to store to hour.

The overview cards summarize delivered orders since launch. These totals
combine day and night orders, so the overall margin can be positive even
though the night-only margin is **−₹21.52 per order**. Selecting the
00:00--04:00 band isolates the night economics.

------------------------------------------------------------------------

## 11. Conclusion

Midnight delivery currently loses **₹21.52 per order**. The main causes
are higher rider cost and fixed store cost spread over relatively few
night orders.

Free delivery increased order frequency during the experiment, but
reduced margin per assigned user. The lift declined over the eight-week
period.

The recommendation is to end the free night-delivery offer, reduce night
stores where losses are largest, and review performance after four
weeks.

### 11.1 Future work

-   Check whether night users also increase their daytime ordering.
-   Forecast night demand for the next four weeks.

------------------------------------------------------------------------

## 12. AI Judgment

  -----------------------------------------------------------------------
  Area                                Detail
  ----------------------------------- -----------------------------------
  Where AI helped                     Claude produced first versions of
                                      the SQL, scripts, dashboard and
                                      report.

  How it was checked                  Code was run locally; outputs were
                                      compared; a second AI review was
                                      checked against the data.

  Where AI was wrong                  The first reset-filter button
                                      passed an automated test but failed
                                      in the browser.

  Second example                      A second AI claimed 8,769 delivered
                                      night orders since launch. A
                                      recount of the same measure from
                                      the raw file gave 29,343; the AI
                                      figure could not be reproduced.

  Missed at first                     City and signup balance checks were
                                      added only after the second review.
  -----------------------------------------------------------------------

The examples demonstrate why AI-generated code and analysis must be run,
checked against source data and validated in the actual application.

------------------------------------------------------------------------

## 13. References

1.  Zippto Night Owl assessment brief and dataset, version 1.1.
2.  DuckDB documentation: https://duckdb.org/docs
3.  Streamlit documentation: https://docs.streamlit.io
4.  SciPy documentation: https://docs.scipy.org
5.  ReportLab documentation: https://docs.reportlab.com
6.  B. L. Welch, "The generalization of 'Student's' problem when several
    different population variances are involved", *Biometrika* 34, 1947,
    pp. 28--35.
7.  R. Kohavi, D. Tang and Y. Xu, *Trustworthy Online Controlled
    Experiments*, Cambridge University Press, 2020.

------------------------------------------------------------------------

# Appendix: SQL Queries

The `orders` table is built by `sql/01_clean.sql`. It contains delivered
orders only (`status = DELIVERED`), with each refund attached as a
positive amount. The queries therefore do not need a status filter.

## Queries for Questions 1--6

``` sql
-- Q1: Delivered orders
SELECT count(*) AS delivered_orders
FROM orders;

-- Q2: Net GMV by city
SELECT
    city,
    round(sum(gmv - refund), 2) AS net_gmv
FROM orders
WHERE since_launch
GROUP BY city
ORDER BY net_gmv DESC;

-- Q3: Night share of orders
SELECT
    round(100.0 * avg((band = 'night')::INT), 2) AS night_share_pct
FROM orders
WHERE since_launch;

-- Q4: Average order value by band
SELECT
    band,
    round(avg(gmv), 2) AS aov
FROM orders
WHERE since_launch
GROUP BY band
ORDER BY band;

-- Q5: On-time percentage by band
SELECT
    band,
    round(
        100.0 * avg((delivered_minutes <= promised_minutes)::INT),
        2
    ) AS on_time_pct
FROM orders
WHERE since_launch
GROUP BY band
ORDER BY band;

-- Q6: Contribution margin per order by band
WITH rider AS (
    SELECT
        hour::INT AS hr,
        rider_cost_per_order AS rider
    FROM read_csv('data/raw/cost_rider_by_hour.csv')
),
cost AS (
    SELECT *
    FROM read_json_auto('data/raw/cost_sheet.json')
),
o AS (
    SELECT
        band,
        cost.gross_margin_on_goods * (gmv - discount)
            + delivery_fee
            - rider
            - cost.packaging_cost_per_order AS margin
    FROM orders
    JOIN rider ON hr = hour(ts_ist)
    CROSS JOIN cost
    WHERE since_launch
),
store_cost AS (
    SELECT
        (SELECT count(*)
         FROM read_csv('data/raw/stores.csv')
         WHERE night_enabled)
        *
        (SELECT count(DISTINCT ts_ist::DATE)
         FROM orders
         WHERE since_launch AND band = 'night')
        *
        (SELECT night_store_cost_per_store_per_night_inr
         FROM cost) AS total
)
SELECT
    band,
    round(
        (sum(margin)
         - CASE WHEN band = 'night' THEN any_value(total) ELSE 0 END)
        / count(*),
        2
    ) AS margin_per_order
FROM o
CROSS JOIN store_cost
GROUP BY band
ORDER BY band;
```

## Queries for Questions 7--12

``` sql
-- Q7: Night margin per order by city
WITH rider AS (
    SELECT
        hour::INT AS hr,
        rider_cost_per_order AS rider
    FROM read_csv('data/raw/cost_rider_by_hour.csv')
),
cost AS (
    SELECT *
    FROM read_json_auto('data/raw/cost_sheet.json')
),
o AS (
    SELECT
        city,
        count(*) AS orders,
        sum(
            cost.gross_margin_on_goods * (gmv - discount)
            + delivery_fee
            - rider
            - cost.packaging_cost_per_order
        ) AS margin
    FROM orders
    JOIN rider ON hr = hour(ts_ist)
    CROSS JOIN cost
    WHERE since_launch AND band = 'night'
    GROUP BY city
),
store_cost AS (
    SELECT
        city,
        count(*)
        *
        (SELECT count(DISTINCT ts_ist::DATE)
         FROM orders
         WHERE since_launch AND band = 'night')
        *
        (SELECT night_store_cost_per_store_per_night_inr
         FROM cost) AS total
    FROM read_csv('data/raw/stores.csv')
    WHERE night_enabled
    GROUP BY city
)
SELECT
    city,
    round((margin - total) / orders, 2) AS night_margin_per_order
FROM o
JOIN store_cost USING (city)
ORDER BY night_margin_per_order;

-- Q8: Night repeat rate among customers with at least one night order
WITH c AS (
    SELECT
        customer_id,
        count(*) AS n
    FROM orders
    WHERE since_launch AND band = 'night'
    GROUP BY customer_id
)
SELECT
    round(100.0 * avg((n >= 2)::INT), 2) AS night_repeat_pct
FROM c;

-- Q9: Refund rate by band
SELECT
    band,
    round(100.0 * sum(refund) / sum(gmv), 2) AS refund_rate_pct
FROM orders
WHERE since_launch
GROUP BY band
ORDER BY band;

-- Q10: Duplicate rows removed
SELECT
    (SELECT count(*) FROM typed)
    - (SELECT count(*) FROM dedup) AS duplicates_removed;

-- Q11: Raw UTC timestamp rows
SELECT
    count(*) AS utc_rows
FROM raw
WHERE ends_with(created_at, 'Z');

-- Q12: Night orders per assigned user by experiment group
WITH n AS (
    SELECT
        customer_id,
        count(*) AS n
    FROM orders
    WHERE since_launch AND band = 'night'
    GROUP BY customer_id
),
g AS (
    SELECT
        experiment_group,
        sum(coalesce(n, 0))::DOUBLE / count(*) AS per_user
    FROM read_csv('data/raw/experiment_assignment.csv')
    LEFT JOIN n USING (customer_id)
    GROUP BY experiment_group
)
SELECT
    round(f.per_user, 3) AS free_delivery,
    round(c.per_user, 3) AS control,
    round(100 * (f.per_user / c.per_user - 1), 2) AS lift_pct
FROM g f, g c
WHERE f.experiment_group = 'free_delivery'
  AND c.experiment_group = 'control';
```

------------------------------------------------------------------------

## Documentation notes

-   This Markdown document is a text-first version of the 20-page PDF
    report.
-   Original charts and diagrams are represented by their findings and
    captions; the PDF remains the visual source of record.
-   Keep the PDF alongside this Markdown file in the private
    documentation repository.
-   When updating the analysis, regenerate both the PDF and this
    Markdown document so that reported values and methodology stay
    aligned.
