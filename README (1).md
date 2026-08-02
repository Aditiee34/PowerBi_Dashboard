# Zomato Sales Dashboard

An analytics project on food-delivery sales data — 5,200 orders across 8 cities,
20 restaurant partners, and 10 cuisines — built two ways: as a live interactive
web dashboard, and as a native Power BI report with custom DAX measures.

**[View the live web dashboard →](dashboard.html)** *(enable GitHub Pages on this repo to make this link clickable, or download and open the file directly)*

![Dashboard preview](screenshot.png)

## What's in this repo

| File | What it is |
|---|---|
| `zomato_dashboard_Fi.pbix` | The native Power BI report — 3 pages, custom DAX measures, custom theme |
| `dashboard.html` | Interactive web version (Chart.js) — open directly in a browser or host via GitHub Pages |
| `zomato_sales.csv` | The underlying dataset — 5,200 order-level records |
| `PowerBI_Zomato_Theme_v2.json` | Custom Power BI theme file — import via View → Themes → Browse for themes |
| `Power_BI_Build_Guide.md` | Step-by-step guide covering how the `.pbix` was built, including the actual DAX formulas used |

## Power BI report structure (3 pages)

1. **Overview** — KPI cards (Total Revenue, Total Orders, Avg Order Value, Repeat Customer %), monthly revenue trend, city filter
2. **Geography & Cuisine** — revenue by city, revenue by cuisine
3. **Customers & Payments** — top restaurant partners table, payment method split, repeat customer rate

## DAX measures used

- Standard aggregates: `Total Revenue`, `Total Orders`, `Avg Order Value`
- **Repeat Customer %** — a two-step calculation using `SUMMARIZE` and `VAR` to count orders per customer before applying a repeat-purchase threshold
- **Month-over-Month Revenue Growth %** — uses `CALCULATE` + `DATEADD` for time-intelligence comparison against the prior month

Full explanations of each measure, including why each DAX function was chosen, are in `Power_BI_Build_Guide.md`.

## Key insights

- **₹49.5L total revenue** across 5,200 orders, averaging **₹952 per order**
- Revenue is fairly evenly spread across all 8 cities — no single city dominates
- **Street Food, Chinese, and Biryani** are the top-performing cuisines by revenue
- Payment methods are nearly evenly split across UPI, Card, Wallet, and Cash on Delivery
- **86.8% of customers placed 2+ orders**, indicating strong repeat-purchase behaviour in this dataset

## Data note

This dataset is **synthetically generated** for portfolio/practice purposes — it is
not real Zomato transaction data (Zomato does not publish transaction-level data
publicly). The structure is modeled to resemble a realistic food-delivery dataset,
so the analysis techniques — DAX measures, aggregation, trend analysis,
segmentation — are genuine and transferable to real data.

## Tech used

- Power BI Desktop (DAX, Power Query, data modeling)
- Python (data generation)
- Chart.js (web dashboard version)
