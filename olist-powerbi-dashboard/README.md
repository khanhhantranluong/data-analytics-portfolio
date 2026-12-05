# Olist E-commerce Sales & Operations Dashboard

An interactive Power BI dashboard that helps e-commerce managers monitor **sales performance** and **operational efficiency** on the Olist marketplace.

![Dashboard](dashboard.png)

📥 [Download the .pbix file](https://drive.google.com/file/d/1fEP9g29JRiml1WdZn-auJK_vlsljocfx/view?usp=drive_link)

---

## Business Problem

Managers need a single view to answer three questions:

1. Is the business growing? (Revenue, Orders, AOV, YoY growth)
2. Where does growth come from? (Category, State, Seller, new vs returning customers)
3. Is operations healthy? (On-time delivery, delivery time, cancellations, review score)

## Dataset

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle): ~100K orders from 2016-2018 across 9 tables.

- **Analysis period:** Jan 2017 - Aug 2018 (earlier and later months have very sparse data and would distort growth rates)
- **Fact tables:** orders, order_items, order_payments, order_reviews
- **Dimension tables:** customers, products, sellers, geolocation, category translation, plus a custom Date table

## Data Model

![Data model](model_view.png)

Star-style schema centered on `orders` and `order_items`. Key relationships:

- `customers (1) → orders (*)`
- `orders (1) → order_items (*)`, `order_payments (*)`, `order_reviews (*)`
- `products (1) → order_items (*)`, `sellers (1) → order_items (*)`
- `Date (1) → orders (*)` on purchase date

## Metrics

| Metric | Definition |
|---|---|
| Total Revenue | Sum of `payment_value` |
| Total Orders | Distinct count of `order_id` |
| AOV | Total Revenue / Total Orders |
| YoY Growth | (Current - Same period last year) / Same period last year |
| Total Customers | Distinct count of `customer_unique_id` |
| New / Returning Customers | By whether a customer's first order falls in the selected period |
| On-time Delivery Rate | Delivered orders with delivery date ≤ estimated date / all delivered orders |
| Avg Delivery Days | Average days from purchase to customer delivery (delivered orders only) |
| Cancellation Rate | Canceled orders / all orders |

## Dashboard Features

- KPI cards with sparkline and color-coded YoY change (green up, red down)
- Filter panel: Year, Month, Customer State, Product Category, Order Status, Payment Type
- Revenue by payment type, top 5 categories, top 5 states, top 5 sellers (with highlighted top performer)
- New vs returning customers
- Revenue / Orders by month with metric toggle
- Review score distribution
- Cross-filtering between visuals and a one-click **Reset Filter** (bookmark)

## Key Insights (2018, Jan-Aug)

- **Revenue $8.7M, +68% vs same period 2017**, driven mainly by order volume (54K orders, +69%) while AOV stayed flat at ~$161.
- **Concentration:** `health_beauty` is the top category ($0.77M) and **SP** is the top state ($3.4M, ~39% of revenue).
- **Delivery risk:** on-time rate is 90.6%, down 4.9 pp vs last year, so logistics did not keep pace with growth.
- **Retention:** returning customers are ~45.8% of the base, which suggests an opportunity for retention campaigns.

## Tools

Power BI Desktop · DAX · Power Query
