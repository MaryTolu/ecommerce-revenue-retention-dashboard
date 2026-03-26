# E-commerce Revenue, Retention & Order Quality Dashboard

A BigQuery + Power BI portfolio project analyzing revenue trends, product performance, customer retention, and order quality using Google’s theLook eCommerce public dataset.

## Business Problem
E-commerce teams need more than basic sales totals. They need to understand:
- how revenue is trending over time
- which products and categories drive performance
- whether customers return after their first purchase
- where order quality issues may be hurting revenue

This project builds a business-ready analytics workflow that turns raw transactional data into a dashboard for decision-making.

## Objectives
- Build clean analytical tables from raw e-commerce data
- Track commercial KPIs such as revenue, orders, AOV, and unique customers
- Analyze product and category performance
- Measure retention through customer cohorts
- Evaluate order quality through item status trends

## Tools
- BigQuery
- SQL
- Power BI

## Data Source
Google BigQuery public dataset: `bigquery-public-data.thelook_ecommerce`

## Data Model
This project uses:
- `users` → customer attributes
- `products` → product attributes
- `order_items` → transactional sales records
- `orders` → order-level linkage

Cleaned views:
- `dim_customers`
- `dim_products`
- `fct_order_items`

Business marts:
- `mart_daily_kpis`
- `mart_product_performance`
- `mart_order_quality`
- `mart_retention`

## Dashboard Pages
1. Executive Overview
2. Product & Category Performance
3. Retention & Order Quality

## Repository Structure
- `sql/` → SQL scripts for modeling and marts
- `powerbi/` → Power BI file
- `images/` → dashboard screenshots
- `data/exports/` → optional exported result tables

## How to Reproduce
1. Create a BigQuery project and dataset in the US region
2. Query the `bigquery-public-data.thelook_ecommerce` dataset
3. Run the SQL scripts in order
4. Connect Power BI to the final mart tables
5. Build the dashboard pages shown above

## Status
In progress — dashboard and final business recommendations will be added after model validation.

## Next Steps
- Add final dashboard screenshots
- Summarize key insights
- Add 3–5 business recommendations
