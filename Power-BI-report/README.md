# Power BI report

Roll number: 111123

The notebook builds the gold table report_sales_by_month and previews the report page in Python. The report itself is built in Power BI from an import of that table.

<img src="report.png" alt="Power BI report page for 2024">

## Report page: AdventureWorks2022 Executive Overview

- Cards: sales, growth, units and price for the selected year
- Line chart: shows which months sell most
- Bar chart: shows which category earns most
- Slicers: filter the page by year and category
- Design principle: Proximity, the four cards are grouped at the top

## Result for 2024

| Measure | Value |
|---|---:|
| Total Sales | 43.7 million |
| YoY Growth | 38.2% |
| Units Sold | 131,936 |
| Avg Selling Price | 331 |

Road is the largest category with 16.7 million, followed by Mountain with 15.8 million.

There is no territory slicer, because the loaded sales data has no territory key.

Saved notebook outputs come from a local Spark run on the same CSV files.
