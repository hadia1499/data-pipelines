# Power BI report

Roll number: 111123

The notebook builds the gold table report_sales_by_month for Power BI and previews the report page in Python. Run it after the Bronze silver gold pipeline.

## Report page: AdventureWorks2022 Executive Overview

- Cards: Total Sales, YoY Growth, Units Sold, Avg Selling Price
- Line chart: sales trend by month
- Bar chart: sales by category
- Slicers: year and category

## Result for 2024

| Measure | Value |
|---|---:|
| Total Sales | 43.7 million |
| YoY Growth | 38.2% |
| Units Sold | 131,936 |
| Avg Selling Price | 331 |

Road is the largest category with 16.7 million, followed by Mountain with 15.8 million.

There is no territory slicer, because the loaded sales data has no territory key.

Saved outputs come from a local Spark run on the same CSV files.
