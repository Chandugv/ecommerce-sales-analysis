# Power BI DAX Measures

Import `data/processed/online_retail_clean.csv` into Power BI. Rename the table to `Sales` (or adjust the table name below).

## Core measures

```dax
Total Revenue = SUM(Sales[Revenue])
Total Orders = DISTINCTCOUNT(Sales[InvoiceNo])
Total Customers = DISTINCTCOUNT(Sales[CustomerID])
Units Sold = SUM(Sales[Quantity])
Average Order Value = DIVIDE([Total Revenue], [Total Orders], 0)
Revenue per Customer = DIVIDE([Total Revenue], [Total Customers], 0)
```

## Customer measures

```dax
Repeat Customers =
COUNTROWS(
    FILTER(
        VALUES(Sales[CustomerID]),
        CALCULATE(DISTINCTCOUNT(Sales[InvoiceNo])) > 1
    )
)

Repeat Customer Rate =
DIVIDE([Repeat Customers], [Total Customers], 0)
```

## Date table and time intelligence

Create a calendar table and mark it as the date table:

```dax
Date =
CALENDAR(
    MINX(Sales, DATEVALUE(Sales[InvoiceDate])),
    MAXX(Sales, DATEVALUE(Sales[InvoiceDate]))
)
```

Add calculated columns to `Date`:

```dax
Year = YEAR('Date'[Date])
Month = FORMAT('Date'[Date], "MMM")
YearMonth = FORMAT('Date'[Date], "YYYY-MM")
MonthNumber = MONTH('Date'[Date])
```

Sort `Date[Month]` by `Date[MonthNumber]`. In Power Query, create a date-only column from `Sales[InvoiceDate]`, then relate it to `Date[Date]`.

```dax
Revenue MoM % =
VAR CurrentRevenue = [Total Revenue]
VAR PreviousRevenue =
    CALCULATE([Total Revenue], DATEADD('Date'[Date], -1, MONTH))
RETURN
    DIVIDE(CurrentRevenue - PreviousRevenue, PreviousRevenue)
```

Format revenue measures as GBP and percentage measures as percentages. Validate Power BI totals against `outputs/kpi_summary.csv` and `outputs/monthly_sales.csv`.
