# Verified Analysis Results

**Run status:** GitHub Actions completed successfully on 1 December 2026.  
**Workflow:** Run retail analysis · **Dataset:** UCI Online Retail  
**Source period:** 1 December 2010 to 9 December 2011

## Executive KPIs

| Metric | Result |
|---|---:|
| Source invoice lines | 541,909 |
| Retained invoice lines after documented cleaning | 397,884 |
| Excluded invoice lines | 144,025 |
| Revenue | £8,911,407.90 |
| Unique invoices (orders) | 18,532 |
| Unique customers | 4,338 |
| Average order value | £480.87 |
| Customers with more than one invoice | 2,845 (65.58%) |

Revenue is the sum of line-level `Quantity × UnitPrice` for retained records. AOV is revenue divided by distinct invoice numbers. Customer repeat rate is the percentage of retained-data customers with more than one distinct invoice.

## Findings for the dashboard

1. **Geographic concentration:** The United Kingdom generated £7,308,391.55, or 82.01% of retained revenue. The Netherlands was second at £285,446.34 (3.20%).
2. **Monthly performance:** November 2011 was the highest-revenue month at £1,161,817.38 across 2,657 orders. October 2011 contributed £1,039,318.79 and September £952,838.38.
3. **Customer repeat behaviour:** 2,845 of 4,338 customers (65.58%) placed more than one invoice in the cleaned dataset.
4. **Product data-quality caveat:** The highest-revenue grouped product row is StockCode 23843 (“PAPER CRAFT , LITTLE BIRDIE”) at £168,469.60, but it appears in only one invoice and has 80,995 units. Flag this record for validation before using it for product strategy; do not present it as a typical best-selling product without investigation.

## Cleaning impact

| Source condition | Rows flagged in source |
|---|---:|
| Missing CustomerID | 135,080 |
| Cancellation invoice lines (invoice number begins with C) | 9,288 |
| Non-positive quantity | 10,624 |
| Non-positive unit price | 2,517 |
| Invalid invoice dates | 0 |

These counts are **not additive**: a row may meet more than one condition. The final retained row count is 397,884. The pipeline excludes missing CustomerID records as well as cancellation invoices and non-positive quantity/price rows.

## Power BI dashboard recommendations

### Page 1 — Executive Overview
- KPI cards: Revenue, Orders, Customers, AOV.
- Monthly revenue line chart with a date hierarchy.
- Revenue by country bar chart.
- Add a callout: UK contributes 82.01% of revenue.

### Page 2 — Geographic Performance
- Revenue by country (bar chart, descending).
- Orders and customers by country (matrix).
- Country slicer and date slicer.

### Page 3 — Customer Behaviour
- KPI cards: Customers, Repeat Customers, Repeat Customer Rate.
- Customer order-frequency distribution.
- RFM table using recency, frequency and monetary value.

### Page 4 — Product Performance & Data Quality
- Top products by revenue and units sold.
- Add order count beside revenue.
- Include a data-quality flag for unusual one-invoice/high-quantity product rows.

## Interpretation notes

- The source dataset ends on 9 December 2011. December 2011 is a partial month and should not be compared directly with full months.
- The cleaning rules intentionally remove records with missing customer IDs. Customer-level metrics therefore describe only customers identifiable in the retained data.
- The dataset is historical and should be described as a portfolio analysis, not as current retail market performance.
- Validate the unusual product record before making business recommendations.
- The project code and calculations can be reproduced with the commands in the root README.

## Resume-ready wording

Use this only if you can explain the cleaning logic, SQL queries and dashboard design in an interview:

> Analyzed 541K+ retail transaction lines using Python (Pandas), SQL and Power BI; cleaned the data to 397K+ records and calculated £8.91M in revenue, 18.5K orders and a £480.87 average order value. Identified customer repeat behaviour (65.58%) and UK revenue concentration (82.01%).

The revenue and customer metrics above are calculated outputs from this project's documented filters. Do not imply that the analysis produced actual business savings or that the project was professional employment.
