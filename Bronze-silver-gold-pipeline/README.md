# Bronze silver gold pipeline

Roll number: 111123

Run the notebooks in this order.

1. Raw to Bronze Full Load: loads six AdventureWorks CSV files with column names and types
2. Bronze to Silver Full Load: trims text columns and checks that row counts match
3. Silver to Gold KPIs: builds sales_kpis_by_category_quarter

## Gold table

- Grain: one row per product category and quarter, 53 rows
- KPIs: total_revenue, order_count, avg_order_value
- Category comes from ProductLine, and missing values become Other
- Quarter comes from ModifiedDate, because the loaded sales data has no order date

## Result

Road earns the most revenue with 48.3 million, followed by Mountain with 42.5 million. The best quarter is Road in 2023-Q2 with 5.5 million.
