# Power BI Import Package

Prepared from the successfully executed UCI Online Retail analysis.

## Files
- `monthly_performance.csv` — 13 monthly rows: revenue, orders, customers and units sold.
- `country_performance.csv` — 37 countries with revenue, orders, customers and units.
- `product_performance.csv` — 3,894 product rows, including a manual-review flag for unusually high volume recorded in one invoice.
- `customer_rfm.csv` — 4,338 customer rows with recency (days), frequency (distinct invoices), monetary value and last order date.
- `date_dimension.csv` — 374 calendar dates with year, month, year-month and quarter.

## Import
1. In Power BI Desktop, choose **Get data → Text/CSV** and import all five files.
2. Set revenue and monetary fields to Decimal Number; counts and quantities to Whole Number; date fields to Date.
3. Use `date_dimension[Date]` as a calendar dimension if you also import the detailed Sales table. For aggregate monthly visuals, use `YearMonth` consistently.
4. Keep the customer-level RFM data private. Do not publish customer identifiers in public dashboards or screenshots.

## Suggested report pages
### Executive overview
KPI cards for revenue, orders and AOV; monthly revenue line chart; top-country bar chart.
### Geographic performance
Country revenue bar chart and matrix with orders, customers and units sold.
### Product performance
Top 10 products by revenue, with orders and units sold. Review flagged products before interpreting them.
### Customer insights
RFM analysis using recency, frequency and monetary value. Keep customer IDs private.

## DAX for aggregate monthly table
```dax
Total Revenue = SUM(monthly_performance[Revenue])
Total Orders = SUM(monthly_performance[Orders])
Units Sold = SUM(monthly_performance[UnitsSold])
Average Order Value = DIVIDE([Total Revenue], [Total Orders], 0)
```

**Important:** Do not sum monthly customer counts to calculate unique customers across the full period; the same customer can appear in multiple months. Use detailed Sales data or a distinct customer table for period-wide unique customers.

## Data notes
- Revenue is `Quantity × UnitPrice` for retained records.
- Cancellation invoices, non-positive quantity/price and missing CustomerID rows are excluded.
- RFM recency is measured against the day after the dataset's latest invoice date.
- The source period ends on 9 December 2011, so December is a partial month.
