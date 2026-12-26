# Retail Mart Analytics

An end-to-end SQL analytics project transforming three years of raw retail transactional data into KPIs, customer segments, and product insights surfaced through an interactive three-page Power BI dashboard.

**Tools used:** Microsoft SQL Server (SQL) · Power BI

---

## About This Project

End-to-end solo project covering exploratory data analysis, KPI calculations, advanced customer and product analytics, and dashboard design. SQL was executed in four structured phases across 17,975 customers, 130 products, and three years of sales data. Results from the SQL views were exported as CSV files and loaded into Power BI for reporting.

---

## Business Problem

A retail business operating across three product categories (Bikes, Accessories, Clothing) had three years of transactional data but no structured analytical framework to answer critical business questions:

1. **Revenue trends** — Is revenue growing year-over-year and which categories are driving growth?
2. **Customer behaviour** — Who are the most valuable customers and which ones are at risk of churning?
3. **Product performance** — Which products are performing above or below category average?
4. **Portfolio growth** — How has the product portfolio expanded over time across cost segments?

Without answers to these questions, leadership could not prioritize retention efforts, optimize product mix, or make informed investment decisions.

---

## Approach

The analysis was structured across four phases in Microsoft SQL Server:

- **Phase 1 — Exploratory Data Analysis** — validated dataset dimensions, confirmed date range (2011–2013, excluding incomplete years 2010 and 2014), identified 17,975 unique customers, and checked for null values, orphaned records, and referential integrity across fact and dimension tables
- **Phase 2 — KPI Calculations** — calculated total revenue, orders, and volume by year; monthly revenue with a 3-month moving average using rolling window functions; year-over-year revenue growth using `LAG()`; and category revenue share per year
- **Phase 3 — Advanced Analytics** — built product performance vs category average using `AVG() OVER(PARTITION BY)`; segmented 17,975 customers into 4 age bands and 4 status categories (Active, Churned, One-Time Buyer, Churned One-Time); classified products into 4 cost tiers; and identified top 10 customers by revenue
- **Phase 4 — SQL Views** — created 5 views holding the reporting logic behind the Power BI dashboard: `product_performance`, `customer_segmentation`, `revenue_monthly`, `category_annual`, and `product_cost_segment`

---

## Dashboard Preview

**Page 1 — Executive Overview**

> Total Revenue ($29.3M) · Total Orders (26.8K) · Total Customers (18K) · Avg Order Value ($1,093) · Revenue by Year · Revenue Share by Category · YoY Revenue by Category

![Executive Overview](PowerBI_Report/retail_mart_executive_overview.png)

**Page 2 — Customer Analysis**

> Customer Retention Funnel · Lifetime Spend vs Order Frequency · Customer Profiles Ranked by Total Spend · Customer Spend by Age and Gender

![Customer Analysis](PowerBI_Report/retail_mart_customer_analysis.png)

**Page 3 — Product Performance**

> Product Performance vs Category Average · Sub-Category Revenue Contribution · Product Portfolio by Cost Segment

![Product Performance](PowerBI_Report/retail_mart_product_performance.png)

Year and Product Category slicers enable dynamic cross-filtering across all three pages.

**Data Model**

![Retail Mart Data Model](PowerBI_Report/retail_model.png)

---

## Key Findings

**Revenue and Growth**
- $29.3M in total revenue tracked across 26,772 orders and 17,975 customers (2011–2013)
- Revenue grew 179.5% from 2012 to 2013 ($5.8M to $16.3M) — the strongest growth period in the dataset
- Average order value fell from $3,193 in 2011 to $768 in 2013 while orders grew from 2,216 to 21,287, so growth came from many more, smaller orders
- Bikes drove 93.9% of 2013 revenue ($15.4M of $16.3M total), with Road Bikes ($14.5M) leading all sub-categories

**Customer Insights**
- 11,333 customers (63%) placed only one order — the largest retention opportunity. 9,778 of them bought recently enough to target with re-engagement campaigns
- 6,228 Active customers generating repeat revenue — highest-value segment for loyalty and upsell programs
- Age group 30–44 drives the most revenue ($15.7M combined across genders). Primary target demographic for marketing investment
- 1,969 churned customers (1,555 Churned One-Time and 414 Churned) — candidates for win-back campaigns

**Product Insights**
- In 2013, 45 products were tagged Above Average and 57 Below Average for their category, supporting portfolio decisions
- High Cost products ($500–$1,499) grew from 9 to 63 between 2011 and 2013, while Premium products ($1,500 and above) grew from 13 to 21
- Mountain-200 Black-46 is the top individual product with 620 orders and $1.37M in revenue

---

## Repository Contents

| File / Folder | Description |
|---|---|
| `SQL Files/Phase 1 - EDA.sql` | Exploratory data analysis — shape, quality, and date range validation |
| `SQL Files/Phase 2 - KPIs Calculations.sql` | Core KPI calculations — revenue, YoY growth, category share, moving average |
| `SQL Files/Phase 3 - Advanced Analytics.sql` | Advanced analytics — product performance, customer segmentation, cost tiers |
| `SQL Files/Phase 4 - Views.sql` | SQL views holding the reporting logic behind the dashboard |
| `Final Output/Monthly Revenue.csv` | Monthly revenue with cumulative totals and moving average |
| `Final Output/Customer report.csv` | Full customer segmentation report with status and age group |
| `Final Output/Product_Report.csv` | Product performance report with above/below average tags |
| `Final Output/Category Share Report.csv` | Category revenue share and YoY growth by year |
| `Final Output/Product Segment.xlsx` | Product portfolio by cost segment with cumulative growth |
| `Raw Data/gold.fact_sales.csv` | Raw sales transactions fact table |
| `Raw Data/gold.dim_products.csv` | Raw product dimension table |
| `Retail Mart Report.pbix` | Interactive 3-page Power BI dashboard |
| `Retail_Mart_Analytics.pptx` | Project presentation with SQL walkthrough and key findings |

---

## Connect

[LinkedIn](http://www.linkedin.com/in/shobhitasohal)
