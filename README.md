# Olist E-commerce Analytics (PostgreSQL + Power BI)

End-to-end BI project on the Olist Brazilian e-commerce dataset (about 100K orders, 2016-2018).
Raw CSV files are loaded into PostgreSQL, modeled with SQL views, and visualized in a 9-page
Power BI report built with DAX measures.

## Dashboard Preview
![Overview]<img width="1507" height="803" alt="dashboard" src="https://github.com/user-attachments/assets/a62c5629-e676-4a99-9e7b-a69ec896798b" /> <img width="1490" height="733" alt="dashboard" src="https://github.com/user-attachments/assets/9268d1e4-063b-4ce2-9fa8-8409f56fa10e" />



## Architecture
```
Olist CSV files -> PostgreSQL (tables, keys, indexes) -> BI views -> Power BI (DirectQuery / Import) -> Report
```

## Key Metrics
- Revenue: **R$ 13.59M** from **98,666 orders**
- Average review rating: **4.1 / 5**
- On-time delivery: **93.2%**, average delivery time: **12.1 days**
- Top category by revenue: **health_beauty**, followed by watches_gifts and bed_bath_table
- Credit card is the dominant payment type
- Late deliveries are highest in northeastern states (AL about 21%)

## What I Built
- Relational schema with primary keys, foreign keys and indexes
- BI views: `bi_dim_product`, `bi_fact_review_latest`, `bi_fact_order`, `bi_fact_sales`, `bi_payments_order`
- DAX measures: Revenue, GMV, Orders, Customers, AOV, On-time %, YoY %, YTD, Rolling 30D Revenue,
  review sentiment, revenue per seller
- Date dimension (`DimDate`) for time intelligence
- Report pages: Overview, Sales Trends, Category and Product, Customer Geo, Delivery and Logistics,
  Reviews, Payments, Sellers, Drillthrough

## How to Reproduce
1. Download the dataset from Kaggle: **Brazilian E-Commerce Public Dataset by Olist**.
2. Create a PostgreSQL database, for example `olist_db`.
3. Run the scripts in `sql/` in number order. In `02_copy_csv.sql`, change the CSV folder path to your own.
4. Open `olist_ecom.pbix` in Power BI Desktop and set your server and database under
   **Transform data > Data source settings**.
5. Or simply open `olist_ecom.pbix`, which already contains the data.

## Tools
PostgreSQL, SQL, Power BI, DAX, HTML/CSS/JavaScript (preview dashboard)

## Dataset
Olist Brazilian E-Commerce Public Dataset (Kaggle).
