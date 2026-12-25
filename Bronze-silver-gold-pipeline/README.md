# Bronze silver gold pipeline

Roll number: 111123

One notebook loads six AdventureWorks CSV files, cleans them and builds the gold table sales_kpis_by_category_quarter.

- Bronze: six tables with column names and types
- Silver: trimmed text, row counts match bronze for all six tables
- Gold: total_revenue, order_count and avg_order_value per category and quarter, 53 rows

## Revenue by category

| Category | Total revenue |
|---|---:|
| Road | 48,295,262 |
| Mountain | 42,458,404 |
| Touring | 16,010,837 |
| Standard | 2,541,630 |
| Other | 540,249 |

Total revenue is 109,846,381 in both silver and gold. The best quarter is Road in 2023-Q2 with 5,492,957.

Saved outputs come from a local Spark run on the same CSV files.
