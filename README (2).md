# Zomato Sales Dashboard (Power BI)

A Power BI analytics dashboard built on food-delivery sales data — 5,200 orders
across 8 cities, 20 restaurant partners, and 10 cuisines.

## What's in this repo

| File | What it is |
|---|---|
| `zomato_dashboard_Fi.pbix` | The Power BI report — 3 pages, custom DAX measures |
| `zomato_sales.csv` | The underlying dataset — 5,200 order-level records |

## Report structure (3 pages)

1. **Overview** — KPI cards (Total Revenue, Total Orders, Avg Order Value, Repeat Customer %), monthly revenue trend, city filter
2. **Geography & Cuisine** — revenue by city, revenue by cuisine
3. **Customers & Payments** — top restaurant partners table, payment method split, repeat customer rate

## DAX measures used

- Standard aggregates: `Total Revenue`, `Total Orders`, `Avg Order Value`
- **Repeat Customer %** — a two-step calculation using `SUMMARIZE` and `VAR` to count orders per customer before applying a repeat-purchase threshold
- **Month-over-Month Revenue Growth %** — uses `CALCULATE` + `DATEADD` for time-intelligence comparison against the prior month

## Key insights

- **₹49.5L total revenue** across 5,200 orders, averaging **₹952 per order**
- Revenue is fairly evenly spread across all 8 cities — no single city dominates
- **Street Food, Chinese, and Biryani** are the top-performing cuisines by revenue
- Payment methods are nearly evenly split across UPI, Card, Wallet, and Cash on Delivery
- **86.8% of customers placed 2+ orders**, indicating strong repeat-purchase behaviour in this dataset

## Data note

This dataset is synthetically generated for portfolio/practice purposes — it is
not real Zomato transaction data. The structure is modeled to resemble a
realistic food-delivery dataset, so the analysis techniques demonstrated here
are genuine and transferable to real data.

## Tech used

Power BI Desktop (DAX, Power Query, data modeling)
