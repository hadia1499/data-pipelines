# Purchasing star homework

Roll number: 111123

## Two stars sharing dim_product

- Sales star: fact_sales, dim_product, dim_sales_territory
- Purchasing star: fact_purchases, dim_product, dim_vendor

## Layers

- Bronze: three raw CSV files loaded as staging tables
- Silver: column names, types and quality filter applied
- Gold: fact_purchases with one row per purchase order line, 8845 rows

## Results

- Query 1: Front Brakes, Rear Brakes, HL Mountain Pedal, ML Road Tire and HL Road Pedal have the thinnest margin. All five sell below their purchase price.
- Query 2: 29 products sell faster than we restock them. AWC Logo Cap has the largest gap, with 8311 units sold and 630 purchased.
