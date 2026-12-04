# Customer Churn Analysis (Telecom Case)

Excel analysis for BUSA 110C (DePauw University, Spring 2026) of what drives customer churn at a telecom company.
The workbook is course material and is not included; charts are shown below.

## Data
7,043 customers with demographics, services, and account details. Churn rate overall: **26.5%**.

## Method
Created a 0/1 churn variable, built PivotTables and PivotCharts of churn rate by customer group.

## Key Findings
- Contract type: 42.7% (month-to-month), 11.3% (one-year), 2.8% (two-year)
- Services: 41.6% churn without tech support vs. 15.2% with it; 41.8% without online security vs. 14.6% with it
- Seniors churned at 41.7% vs. 23.6% for non-seniors; paperless billing customers at 33.6% vs. 16.3%
- Churned customers paid more per month on average ($74.44 vs. $61.27)

## Recommendations
Offer incentives for longer contracts, engage customers early, and bundle services such as tech support and online security.

## Caveats
These are descriptive comparisons of single variables, not causal claims; groups overlap.

![Churn by contract](churn_by_contract.png)
