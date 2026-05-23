# Superstore Europe - Data Visualization & Marketing Strategy (Tableau)

Interactive Tableau dashboard and story for data-driven decision making at a European retail company, developed as the final project for the Data Visualization course.

## Overview

The project delivers two interconnected Tableau deliverables:
1. **Operational Dashboard** - real-time monitoring of sales, profit and logistics across Europe
2. **Tableau Story** - marketing budget allocation strategy structured with the 3C framework (Context, Conflict, Conclusion)

## Dashboard 1 - Operational Monitoring

Interactive dashboard with dynamic filters (Country, Time Period, Shipping Class, Product) covering:

- **Sales Trend** - time series of sales performance to identify trends and seasonality
- **Profit by Country** - geographic breakdown of profit margins across European markets
- **Quantity by Shipping Class** - volume distribution across delivery modes (Standard, Express, etc.)

## Tableau Story - Marketing Budget Strategy

6-panel narrative structured with the 3C framework:

| Panel | Type | Content |
|---|---|---|
| 1 | Context | Steady growth 2019–2022, peak €150K in August 2022 - total margin 12.7% with strong variance across 15 European countries |
| 2 | Context | Performance varies by category: Tables is the only sub-category structurally losing money (−€21K) - analysis moves to product level |
| 3 | Conflict | Several products generate significant losses: Hoover Stove White (−€4,958) shows losses crossing all categories, not just Tables |
| 4 | Conflict | The 10 best-selling products hide very low margins: Novimex Leather (5.3%) and Motorola Smart Phone (7.7%) do not justify marketing investment |
| 5 | Conclusion | Same brand, opposite decisions: Hoover Stove Red (€272 profit/unit, keep) vs Hoover Stove White (−€4,958, eliminate) vs Breville Refrigerator (€228/unit, only 5 sales - invest) |
| 6 | Conclusion | Data-driven actions: eliminate Hoover Stove White, keep Hoover Stove Red, invest in Breville Refrigerator Black, reduce budget on high-volume low-margin products |

**Product classification logic:**
- **Increase budget** - high profit margin, underperforming in sales (growth potential)
- **Reduce budget** - low margin or saturated sales
- **Remove** - generating costs with no significant return

## Dataset

Superstore Europe dataset - orders, customers, products, shipping and financial data across European countries.

## Tech Stack

Tableau Public

## Live Dashboard

[View on Tableau Public](https://public.tableau.com/views/SuperstoreAnalysis_17783252525700/MarketingBudgetStrategy)

## Project Structure

```
superstore-data-visualization/
└── README.md   # Project documentation (dashboard hosted on Tableau Public)
```
