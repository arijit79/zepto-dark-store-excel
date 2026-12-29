# Zepto Dark Store Stockout and Wastage Analysis

## Overview

This is a learning portfolio project by Arijit Majumder, MBA Data Analytics graduate and fresher Data Analyst.
Industry: Quick commerce. Primary tool: Advanced Excel. Dashboard font: Century Gothic style geometric sans.

Business question: Which product groups lose sales to stockouts while also wasting stock?

## Data honesty note

The dataset is clearly labelled realistic synthetic data generated for learning.
It is not internal company data and it does not claim any real company performance.
Every insight below was computed from the included cleaned CSV with 2,580 records.

## Dashboard

![Dashboard](dashboard.png)

The dashboard uses a company inspired colour theme, KPI cards, a category bar chart,
a monthly trend, an outcome rate chart and a scatter view. It is not a plain white template.

## Key insights

| Metric | Value | Business meaning |
|---|---|---|
| Records analysed | 2,580 | Enough rows to compare categories and months with stable averages |
| Total daily sales inr | 14.82 crore INR | Overall scale of the analysed activity |
| Average daily sales inr | 57,450 INR | Typical value before skew is considered |
| Median daily sales inr | 54,990 INR | Midpoint record, useful beside the mean |
| Average stockout hours day | 4.5 | Operating level of the secondary driver |
| Wastage Flag rate | 13.9% | Share of records reaching the tracked outcome |
| Top category | Household | Largest contributor at 21.1% of total value |
| Top segment | Central | Largest segment at 20.6% of total value |
| Peak month | March 2025 | Highest monthly total at 1.43 crore INR |
| Correlation, value with secondary metric | 0.35 | Direction and strength of association, not causation |
| Average rating | 3.92 out of 5 | Experience quality signal in the synthetic records |

## Category summary

| Product Group | Records | Total value | Outcome rate |
|---|---|---|---|
| Household | 395 | 3.12 crore INR | 18.0% |
| Frozen | 402 | 2.85 crore INR | 13.7% |
| Personal Care | 391 | 2.48 crore INR | 14.3% |
| Dairy | 601 | 2.36 crore INR | 12.3% |
| Beverages | 395 | 2.13 crore INR | 14.4% |
| Snacks | 396 | 1.89 crore INR | 11.4% |

## Segment summary

| Store Zone | Records | Total value | Outcome rate |
|---|---|---|---|
| Central | 518 | 3.06 crore INR | 13.1% |
| West | 535 | 3.05 crore INR | 14.0% |
| East | 532 | 3.03 crore INR | 13.5% |
| South | 501 | 2.87 crore INR | 12.8% |
| North | 494 | 2.82 crore INR | 16.0% |

## Process, step by step

1. Framed the business question before touching the data, so every chart answers a decision.
2. Generated clearly labelled synthetic records with a fixed random seed for reproducibility.
3. Checked missing values, duplicates, date range and numeric ranges after generation.
4. Standardised category and segment labels so grouping does not split the same label twice.
5. Created the cleaned CSV with one row per record and typed columns for daily_sales_inr, stockout_hours_day and wastage_flag.
6. Aggregated by product_group to compare volume, total value, average value and outcome rate together.
7. Aggregated by store_zone to see whether segment mix explains category differences.
8. Built a monthly trend to separate steady movement from one month spikes.
9. Compared mean with median to spot skew from large records.
10. Measured correlation between daily_sales_inr and stockout_hours_day and treated it as association, not proof of cause.
11. Ranked categories and segments so recommendations start where impact is largest.
12. Designed the dashboard with KPI cards first, then category, trend, outcome and scatter views.
13. Used Century Gothic style geometric sans on the dashboard so this project has its own visual identity.
14. Wrote findings only from numbers computed in the included data file.
15. Added limitations and a short interview explanation so the work can be defended honestly.

## Findings and recommendations

### Finding 1: Household leads on total value

It contributes 3.12 crore INR, which is 21.1% of the total across 2,580 records.

Recommendation: Protect the drivers behind this category first, because small percentage gains here move the overall number most.

### Finding 2: Household has the strongest outcome rate

Its wastage flag rate is 18.0%, against 11.4% for Snacks.

Recommendation: Study what differs in process, mix and timing before copying the playbook to weaker categories.

### Finding 3: Central is the largest segment

It accounts for 20.6% of total value.

Recommendation: Segment level targets should reflect this weight instead of treating every segment as equal.

### Finding 4: Peak month was March 2025

Monthly value reached 1.43 crore INR in that month.

Recommendation: Check whether seasonality, campaigns or supply explain the peak before forecasting it forward.

### Finding 5: Average value sits above the median

Mean is 57,450 INR and median is 54,990 INR, so larger records pull the average up.

Recommendation: Report median beside mean in reviews so a few large records do not hide the typical experience.

### Finding 6: Secondary metric moves with value, correlation 0.35

Average stockout hours day is 4.5 across the dataset.

Recommendation: Treat this as association only. Test changes on a small cohort before claiming cause and effect.

### Finding 7: Overall outcome rate is 13.9%

Average rating is 3.92 out of 5 in the synthetic records.

Recommendation: Set the next improvement target from the best category rate, then track weekly with the same definition.

## Files

| File | Purpose |
|---|---|
| README.md | Project file described in the run section |
| dashboard.png | Project file described in the run section |
| data/zepto_dark_store_excel_cleaned.csv | Project file described in the run section |
| linkedin_draft.md | Project file described in the run section |
| zepto_dark_store_excel_tracker.xlsx | Project file described in the run section |

## How to run or recreate

1. Open the cleaned CSV in the data folder and confirm the column names.
2. Recreate the KPI cards from the key insights table definitions.
3. Build the category bar chart, monthly trend, outcome rate chart and scatter view in that order.
4. Apply the colour theme and the Century Gothic style geometric sans font family used on dashboard.png.
5. For SQL files, load the CSV into a table named records and run queries in order.
6. For Excel files, start on the Summary sheet, then inspect Data and Formulas Used.
7. For the Docker project, run docker compose up from the project folder, then open localhost port 8501.
8. Containers were not claimed as run during creation. The compose file is provided for local verification.

## Skills demonstrated

1. Business question framing for quick commerce analytics.
2. Data cleaning and typed CSV preparation.
3. Aggregation by category, segment and month.
4. KPI definition with mean, median, share and outcome rate.
5. Correlation reading with honest causation limits.
6. Dashboard storytelling with colour, hierarchy and a distinct font.
7. Tool specific work in Advanced Excel.
8. Recommendation writing tied to computed evidence.

## What I learned

1. Averages need medians beside them when large records skew the mean.
2. Category rank changes when volume, value and outcome rate are read together.
3. Monthly peaks need a seasonality check before they become forecasts.
4. A dashboard reads faster when KPI cards answer scale before charts explain mix.
5. Honest synthetic data labelling keeps a learning portfolio credible in interviews.

## Limitations

1. Synthetic data cannot prove real customer or company behaviour.
2. No cost, margin or competitor data is included, so profit conclusions are out of scope.
3. Correlation in this file does not establish cause and effect.
4. Category effects were built into generation, so real data may rank categories differently.
5. The next version should use a public dataset with a cited source and refresh the findings.

## Sixty second interview explanation

I built this quick commerce project to answer one question: Which product groups lose sales to stockouts while also wasting stock?
I prepared 2,580 clearly labelled synthetic records, cleaned them into one typed table,
then compared category, segment and monthly views. The headline result is that
Household contributes 21.1% of total value, while
Household reaches a 18.0% outcome rate.
I used Advanced Excel for the analysis layer and designed the dashboard in Century Gothic style geometric sans
so the story is readable in under a minute. My recommendation is to protect the
leading category, learn from the best outcome rate, and test changes on a small
cohort before scaling, because correlation here is not proof of causation.

## Author

Arijit Majumder, fresher Data Analyst. Strongest tools: Power BI, Advanced Excel and SQL.
