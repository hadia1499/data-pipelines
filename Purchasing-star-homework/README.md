# Purchasing star homework

Roll number: 111123

One notebook loads the CSV files, builds bronze, silver and gold, and answers both queries.

## Two stars sharing dim_product

- Sales star: fact_sales, dim_product, dim_sales_territory
- Purchasing star: fact_purchases, dim_product, dim_vendor

## Query 1: thinnest margin

| Product | Sales price | Purchase price | Margin |
|---|---:|---:|---:|
| Front Brakes | 63.75 | 82.83 | -19.08 |
| Rear Brakes | 63.90 | 82.83 | -18.93 |
| HL Mountain Pedal | 48.43 | 62.99 | -14.56 |
| ML Road Tire | 24.99 | 39.46 | -14.47 |
| HL Road Pedal | 48.59 | 62.99 | -14.40 |

All five sell below their purchase price.

## Query 2: sell faster than we restock

29 products sell faster than we restock them. The largest gaps:

| Product | Units sold | Units purchased | Gap |
|---|---:|---:|---:|
| AWC Logo Cap | 8311 | 630 | 7681 |
| Sport-100 Helmet, Black | 6532 | 25 | 6507 |
| Long-Sleeve Logo Jersey, L | 6592 | 100 | 6492 |

Saved outputs come from a local Spark run on the same CSV files.
