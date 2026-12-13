# 🚲 Bike Store Sales Analysis

![SQL Server](https://img.shields.io/badge/SQL%20Server-T--SQL-CC2927?logo=microsoftsqlserver&logoColor=white)
![Focus](https://img.shields.io/badge/focus-Business%20Intelligence-2AABEE)

A Business Intelligence project on **SQL Server** for a retail bike chain: a normalized sales database, KPI views
for management reporting, and parameterized stored procedures for repeatable analysis.

![Database schema](images/schema.png)

## Overview

The project follows a real analytics workflow, from schema design and data loading to KPI reporting and decision
support. It answers questions such as:

- Which stores bring the most revenue, and what is their average order value?
- Which products and categories sell best?
- Which items are about to run out of stock in each store?
- How does each staff member contribute to sales?
- How do sales compare year over year?

## Data model

Two schemas, normalized:

| Schema | Tables |
|---|---|
| `Sales` | `orders`, `order_items`, `customers`, `staffs`, `stores` |
| `Product` | `products`, `categories`, `brands`, `stocks` |

Data is loaded from CSV files with `BULK INSERT`. The repository includes a sample of the data
([`data/sample_sales_data.csv`](data/sample_sales_data.csv)) to show the format; the full dataset is not included.

## KPI views

| View | What it shows |
|---|---|
| `vw_StoreSalesSummary` | Revenue, number of orders and average order value (AOV) per store |
| `vw_TopSellingProducts` | Products ranked by total revenue (`DENSE_RANK`) |
| `vw_SalesByCategory` | Sales volume and margin by category |
| `vw_InventoryStatus` | Items running low on stock |
| `vw_StaffPerformance` | Orders handled and revenue per staff member |
| `vw_RegionalTrends` | Revenue trends by city and region |

Definitions and business use of every KPI: [docs/kpi_description.md](docs/kpi_description.md).

## Stored procedures

| Procedure | What it returns |
|---|---|
| `sp_CalculateStoreKPI @store_id` | Revenue and AOV, plus each staff member's revenue and share of the store's revenue |
| `sp_GenerateRestockList @StoreID` | Restocking list of low-stock items for a store |
| `sp_CompareSalesYearOverYear` | Revenue by year and the change from the year before (`LAG`) |
| `sp_GetCustomerProfile @customerid` | Total spend, order count and most purchased products of a customer |

## Techniques used

- Normalized relational schema with primary and foreign keys
- `BULK INSERT` for CSV ingestion
- CTEs, window functions (`DENSE_RANK`, `LAG`, `SUM … OVER (PARTITION BY …)`), joins and aggregations
- Reusable views and parameterized stored procedures for dashboards and reports

## Repository structure

```
sql/
  01_create_tables.sql       database, schemas and tables
  02_bulk_insert_data.sql    loading the CSV files
  03_views_kpi.sql           KPI views
  04_stored_procedures.sql   stored procedures
data/sample_sales_data.csv   sample of the data
docs/kpi_description.md      KPI definitions and business use
images/schema.png            database schema
```

## How to run

1. Open SQL Server Management Studio (SQL Server 2016 or later).
2. Run `sql/01_create_tables.sql` to create the `Bike_Store` database and its tables.
3. In `sql/02_bulk_insert_data.sql`, change the CSV paths to where your files are, then run it.
4. Run `sql/03_views_kpi.sql` and `sql/04_stored_procedures.sql`. Run each `CREATE VIEW` and
   `CREATE PROCEDURE` as its own batch (select it and press F5).
5. Query a view, for example `SELECT * FROM vw_StoreSalesSummary;`, or run a procedure:
   `EXEC sp_CalculateStoreKPI @store_id = 1;`

## Author

Eldor Ravshanov · [GitHub](https://github.com/Eldor0614)
