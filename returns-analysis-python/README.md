# E-Commerce Returns Analysis (MeridianBasket Case)

Exploratory analysis of product returns and their profit impact for a fictional mid-sized e-commerce platform, completed for **BUSA 210 (Business Analytics II), DePauw University, Fall 2026**.

**Tools:** Python, pandas, NumPy, Matplotlib, Jupyter Notebook

## Business Question

MeridianBasket's return rate rose from about 14% to nearly 20% of orders over 18 months. Leadership wants to know whether specific products, customers, or operational factors help explain this, and what returns cost the business. The goal is not to "solve" returns but to find patterns worth investigating further.

## Data

- 1,500 orders and 19 columns covering order details, customer attributes, and shipping and delivery information
- The dataset is course material and is **not included** in this repository.

## Approach

1. **Data cleaning:** standardized inconsistent text labels, converted `price` and `discount` (mixed formats such as `0.11` and `11%`) to numeric, recoded `return_flag` and `delay_flag` to 0/1, parsed mixed-format dates, and filled missing `price`, `shipping_time`, and `avg_past_return_rate` with the category mean. Left missing `rating` values as they were.
2. **Distributions:** compared price, discount, and shipping time between Electronics and Clothing.
3. **Return patterns:** compared return rates by category, discount level, shipping time, and delivery delay using grouped bar charts. Also tested scatter plots against the 0/1 outcome and evaluated why they are less informative.
4. **Ratings:** compared return rates for missing vs. present ratings and across rating levels.
5. **Profitability:** built an order-level profit model (platform revenue minus fulfillment and return costs) and compared profit by return status, category, discount level, and shipping time.
6. **Recommendations:** translated the findings into actions, KPIs, and priorities.

## Key Findings

**Return patterns**

| Segment | Return rate |
|---|---|
| **Overall** | **19.5%** |
| Clothing | 32.6% |
| Sports | 22.0% |
| Home | 19.6% |
| Electronics | 14.1% |
| Beauty | 13.9% |

- **Discount:** return rates rise from 16.4% (0–10% discount) to 22.9% (10–20%) and 25.2% (20–30%).
- **Shipping time:** return rates rise from 14.0% (0–2 days) to 27.7% (6–8 days). Orders taking 8+ days show 61.2%, but there are only 49 of them.
- **Delivery delay:** delayed orders were returned more often (22.2% vs. 16.3%).
- **Scatter plots:** with a 0/1 outcome, points stack on two horizontal lines and overlap heavily, so they reveal little. Grouped return rates are far more informative.

**Ratings**

- Orders with a missing rating were returned at 34.0%, vs. 16.1% for orders with a rating (about 2.1 times as often).
- Return rates fall sharply as ratings rise: 39.2% at 3 stars, 9.8% at 4 stars, and 1.2% at 5 stars.

**Profitability**

- Returned orders lost $40.96 on average, vs. a $20.11 profit for non-returned orders.
- Clothing was the only category with negative average profit (-$3.10 per order); Electronics was highest at $23.79.
- Average profit falls as discounts rise (from $11.34 at 0–10% to $3.27 at 20–30%) and as shipping time rises (from $13.31 at 0–2 days to -$36.61 at 8+ days, a total loss of $1,793.66 across 49 orders).
- 28.9% of all orders were unprofitable. Every returned order lost money, as did 11.7% of non-returned orders.

## Recommendations

These are starting points for investigation and testing, not proven solutions.

| Function | Evidence | Suggested action | KPIs |
|---|---|---|---|
| **Finance** | 28.9% of orders are unprofitable, including 11.7% of non-returned orders | Set minimum profit thresholds; review handling cost on low-priced orders; monitor profit by category | Average profit per order; % unprofitable orders |
| **Marketing** | The 30–40% discount group lost $8.10 per order on average (only 7 orders) | Judge promotions by profit, not sales volume; test targeted discounts instead of broad ones | Promotion profitability; post-promotion return rate |
| **Product Quality** | Clothing has the highest return rate (32.6%) and is the only unprofitable category | Improve size guides, descriptions, and images; collect reasons for Clothing returns | Category return rate; category profit |
| **Operations** | Orders taking 8+ days: 61.2% return rate and a $1,793.66 total loss | Investigate slow shipping; monitor logistics partners; alert on at-risk orders | Average shipping time; on-time delivery rate |
| **Customer Experience** | Orders without ratings are about 2.1 times as likely to be returned | Improve feedback collection; ask for return reasons; track recurring complaints | Rating response rate; return rate |

**Priority:** Operations, Product Quality, and Finance are high; Customer Experience and Marketing are medium (the deep-discount result rests on a small sample).

**Next analytical step:** these factors overlap (e.g., Clothing may also receive deeper discounts), so multivariable methods such as logistic regression should be used to separate them before acting.

## Visuals

![Return rate by category](return_rate_by_category.png)
![Return rate by shipping time](return_rate_by_shipping.png)
![Average profit by category](profit_by_category.png)

## Caveats

- These are descriptive patterns, **not causal claims**. Higher discounts and higher return rates move together, but this analysis cannot say that discounts cause returns.
- Some segments are small (30–40% discount: 7 orders; 8+ days shipping: 49 orders), so those figures are unstable.
- Segments overlap, so single-variable comparisons can be confounded.
- Profit results depend on a simplified cost model given in the case, not real company financials.

## How to Run

1. Install Python 3 and the packages: `pip install pandas numpy matplotlib jupyter`
2. Obtain `Case_Data.csv` from the course and place it in the same folder as the notebook.
3. Open the notebook with `jupyter notebook returns_analysis.ipynb` and choose **Run All**.

## Files

- `returns_analysis.ipynb`: full analysis with code, charts, and written interpretation
- `images/`: charts used in this README

## Author

Han Luong Khanh Tran, DePauw University (B.A. Business Analytics & Psychology)
