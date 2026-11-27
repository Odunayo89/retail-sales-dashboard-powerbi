# Sales Performance Dashboard (Power BI)

An interactive Power BI dashboard that analyzes sales, profit, and profit margin across customer segments, products, and time, built on synthetic practice data.

![Dashboard](screenshots/dashboard.png)

## Business questions answered
- How do total sales, profit, and profit margin change month to month?
- Which product categories and products drive the most profit?
- How do the Consumer, Corporate, and Small Business segments compare?
- How does performance differ by year?

## Data
Two tables linked by a many-to-one relationship on the product key (`Products` is the "one" side, `Orders` is the "many" side):

| Table | Description |
|---|---|
| `Orders.csv` | Order-level records: date, customer segment, product, quantity, sales |
| `Products.csv` | Product details: category, unit cost |

The data is synthetic and was generated for practice. It does not represent a real company.

## What I did
1. **Cleaned the data in Power Query:** corrected column data types and checked for blanks and duplicates.
2. **Built the data model:** created a many-to-one relationship between `Orders` and `Products`.
3. **Wrote DAX measures:** total sales, total profit, and Profit Margin %, using `SUM`, `SUMX` with `RELATED`, and `DIVIDE`.
4. **Designed the report:** KPI cards, a monthly trend line chart, category and product breakdowns, and slicers for customer segment and year.

## Key DAX measures
```DAX
Total Sales = SUM(Orders[Sales])

Total Profit = SUMX(Orders, Orders[Sales] - Orders[Quantity] * RELATED(Products[UnitCost]))

Profit Margin % = DIVIDE([Total Profit], [Total Sales])
```

## Skills demonstrated
Power Query data cleaning, data modeling (relationships), DAX measures, data visualization, interactive slicers, and publishing to the Power BI Service.

## Files
- `SalesDashboard.pbix`: the Power BI report (open with Power BI Desktop)
- `data/Orders.csv`, `data/Products.csv`: source data
- `screenshots/dashboard.png`: image of the finished dashboard

## Author
Adekunle Ajiboye, Ph.D. | [GitHub](https://github.com/Odunayo89)
