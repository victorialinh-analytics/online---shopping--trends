# online---shopping--trends
online shopping trends
How Much Retail Spending Moved Online Since 2014?

## The question
Did the 2020 online shopping surge permanently pull U.S. retail spending away from physical stores, or did shoppers return to brick-and-mortar retail once stores reopened? Retail operators, commercial landlords, and analysts care whether post-2020 e-commerce gains represent a permanent structural shift.

## The data
- Source: [U.S. Census Bureau — E-Commerce Retail Sales as a Percent of Total Sales (FRED: ECOMPCTSA)](https://fred.stlouisfed.org/series/ECOMPCTSA)
- License or terms: Public domain (U.S. Government work)
- Size: 48 quarterly rows and 8 columns covering Q3 2014 through Q2 2026 (seasonally adjusted)

## Tools
Excel (summary tables using `AVERAGEIF`, `COUNTIF`, `MAX`, and `MIN`, quarter-over-quarter formulas, and line charts)

## What I did
1. Cleaned the quarterly FRED CSV export, standardized year and quarter columns, and labeled each row by period (`Pre-Pandemic`, `Pandemic Surge`, and `Reopening & Growth`).
2. Built summary tables on a separate tab to compare implied in-store share (`100 - online share`), annual averages, and year-over-year percentage-point changes.
3. Checked whether Q2 2020 was a one-time outlier by comparing the 2021–2022 reopening dip against the 2023–2026 trend and verifying that the series uses seasonally adjusted figures so holiday Q4 spikes do not distort quarter-to-quarter comparisons.

## What I found
- Online retail's share of total U.S. retail sales more than doubled over the 12-year period, rising **10.6 percentage points** from **6.5% in Q3 2014** to a record **17.1% in Q2 2026**.
- Online share spiked to **16.3% in Q2 2020** during lockdowns and dipped to **14.2% in Q2 2022** as shoppers returned to stores, but it never went back to its pre-pandemic average (**8.6%**) and resumed climbing by roughly **0.7 percentage points per year** after 2022.

![U.S. Online Share of Total Retail Sales (Q3 2014 – Q2 2026)](chart.png)

## Limits and next steps
This dataset tracks retail revenue shares rather than physical mall foot traffic, store closures, or vacancy rates. In addition, the Census denominator includes motor vehicle dealers and gas stations—categories mostly bought in person—which makes overall online share look lower than it actually is for traditional mall categories like apparel and electronics, and online pickup orders at chains like Walmart or Target count as e-commerce. With more time, I would break out category-level Census data (such as clothing and department stores) to isolate traditional mall tenants.

## Files in this repository
- `analysis.xlsx`: the workbook (`Summary_Analysis` tab with formulas/embedded chart and `Quarterly_Data` tab)
- `chart.png`: the main chart

https://spuonline-my.sharepoint.com/:x:/g/personal/nguyenv28_spu_edu/cQqk1eKYfoZLRIpZOLiBq6SFEgUCskrEJsYYZvv3qB4fmm13Qg

<img width="1139" height="704" alt="image" src="https://github.com/user-attachments/assets/8c8db060-19ea-48f2-bb82-c4d150a6d48e" />
