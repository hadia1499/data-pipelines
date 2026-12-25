# Job and semantic layer

Roll number: 111123

The notebook builds two gold KPI tables and one metric view per star from the silver tables. Run it after the Bronze silver gold pipeline.

| Star | Gold table | Metric view | Dimensions |
|---|---|---|---|
| Sales | sales_kpis | sales_metrics | category, quarter |
| Purchasing | purchasing_kpis | purchasing_metrics | vendor, quarter |

## Sales by category

| Category | Total revenue | Orders | Avg order value |
|---|---:|---:|---:|
| Road | 48,295,262 | 13,523 | 3,571.34 |
| Mountain | 42,458,404 | 12,766 | 3,325.90 |
| Touring | 16,010,837 | 4,014 | 3,988.75 |
| Standard | 2,541,630 | 19,163 | 132.63 |
| Other | 540,249 | 521 | 1,036.95 |

## Purchasing

- Total spend is 63,791,995 across 4,012 purchase orders and 86 vendors
- Superior Bicycles is the largest vendor with 4,555,898
- Average lead time is 9.0 days

The metric views read one row per order line, so an order is never counted twice when results are grouped differently.

## Job order

1. Bronze silver gold pipeline
2. Job and semantic layer
3. Power BI report table

Saved outputs come from a local Spark run on the same CSV files.
