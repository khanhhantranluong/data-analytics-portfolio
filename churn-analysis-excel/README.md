# Telco Customer Churn Analysis

An Excel-based case study that evaluates churn rates across different customer groups in a telecom company and identifies the key variables that help managers predict whether a customer will stay or leave.

**Author:** Khanh Han Tran
**Tools:** Microsoft Excel (PivotTables, PivotCharts, `IF`, `AVERAGE`, `MIN`, `MAX`, `STDEV.S`)

---

## Business Problem

Identify the factors that drive customer loss and use those insights to design strategies that improve customer retention.

**Churn** = a customer stops using the company's services and cancels their subscription.

## Dataset

| Item | Detail |
|---|---|
| Rows | 7,043 (one row = one customer) |
| Columns | 21 |
| Unique ID | `customerID` (no duplicates) |
| Target | `Churn` (Yes / No), encoded as `Churn01` (1 / 0) |

**Feature groups**

- **Demographics:** `gender`, `SeniorCitizen`, `Partner`, `Dependents`
- **Services:** `PhoneService`, `MultipleLines`, `InternetService`, `OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, `TechSupport`, `StreamingTV`, `StreamingMovies`
- **Account:** `tenure`, `Contract`, `PaperlessBilling`, `PaymentMethod`, `MonthlyCharges`, `TotalCharges`

## Repository Structure

```
.
├── Khanh_Han_Tran_-_Telco_Churn_Case.xlsx   # Full analysis workbook
└── README.md
```

**Workbook sheets**

| Sheet | Content |
|---|---|
| `Instructions` | Case description |
| `S1 Questions` | Data overview and summary statistics |
| `S2 Demographic Factors` | Churn by gender, senior citizen, partner, dependents |
| `S3 Services Factors` | Churn by online security, tech support, streaming TV/movies |
| `S4 Cust. Account Factors` | Churn by contract, paperless billing, tenure and monthly charges |
| `Working Data` | Copy of raw data plus the `Churn01` column |
| `Raw Data` | Original dataset |

## Methodology

1. Copied the raw data into `Working Data` and created `Churn01` with `=IF(Churn="Yes",1,0)`.
2. Computed overall churn rate and monthly charge statistics with Excel functions.
3. Built PivotTables (average of `Churn01`) for each factor group.
4. Visualized results with grouped bar charts / PivotCharts.
5. Interpreted the findings and wrote recommendations for each group.

## Key Findings

**Overall**

- Churn rate: **26.54%**
- Monthly charges: min **$18.25**, max **$118.75**, std. dev. **$30.09**

**Demographics**

| Segment | Churn rate |
|---|---|
| Senior citizens | 41.68% (vs. 23.61% for non-seniors) |
| No partner | 32.96% (vs. 19.66% with partner) |
| No dependents | 31.28% (vs. 15.45% with dependents) |
| Gender | ~26–27% for both, no meaningful difference |

**Services**

| Service | Without | With |
|---|---|---|
| Online Security | 41.77% | 14.61% |
| Tech Support | 41.64% | 15.17% |
| Streaming TV | 33.52% | 30.07% |
| Streaming Movies | 33.68% | 29.94% |

Streaming services show only a small difference, so they have little influence on churn.

**Account**

| Factor | Churn rate |
|---|---|
| Month-to-month contract | 42.71% |
| One-year contract | 11.27% |
| Two-year contract | 2.83% |
| Paperless billing: Yes / No | 33.57% / 16.33% |

| | Avg. tenure (months) | Avg. monthly charge |
|---|---|---|
| Stayed | 37.57 | $61.27 |
| Churned | 17.98 | $74.44 |

## Conclusions and Recommendations

The strongest churn drivers are **contract type, tenure, monthly cost, and lack of value-added services** (tech support and online security). Customers on month-to-month plans with higher bills and short tenure are the most likely to leave.

**Recommended actions**

- **Push longer contracts** with incentives (discounts, perks) to move customers off month-to-month plans.
- **Invest in early engagement** during the first months, when churn risk is highest.
- **Bundle services**: offer online security and tech support through bundles, free trials, or discounts.
- **Target high-risk segments** (seniors, customers without partners/dependents) with personalized support and tailored promotions.

## How to Use

1. Clone or download this repository.
2. Open `Khanh_Han_Tran_-_Telco_Churn_Case.xlsx` in Microsoft Excel.
3. Browse the `S1`–`S4` sheets for analysis and charts; PivotTables read from the `Working Data` sheet.

## Data Source

The data follows the structure of the widely used IBM Telco Customer Churn dataset, provided here as part of a university case assignment.
