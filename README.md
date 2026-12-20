# Databricks Sales Analytics Lakehouse

End-to-end data engineering project on **Databricks** that turns 200,000 raw sales records into trusted, business-ready datasets and an interactive dashboard. It uses the **Medallion architecture** (Bronze → Silver → Gold), **Delta Lake**, and **Unity Catalog** for governance and lineage.

![Sales Analytics Dashboard](Sales_dashboard.png)

---

## Architecture

```mermaid
flowchart LR
    A[Raw sales data<br/>200K records] --> B[Bronze<br/>workspace.bronze.sales_raw]
    B -->|02_silver_transformation| C[Silver<br/>workspace.silver.sales_cleaned]
    C -->|03_gold_analytics| D[Gold<br/>6 aggregated tables]
    D --> E[AI/BI Dashboard<br/>Sales Analytics Dashboard]
```

| Layer | Table(s) | Purpose |
|---|---|---|
| **Bronze** | `workspace.bronze.sales_raw` | Raw ingested data, stored as-is |
| **Silver** | `workspace.silver.sales_cleaned` | Cleaned, standardized, validated records |
| **Gold** | `sales_summary`, `regional_performance`, `category_performance`, `product_performance`, `customer_performance`, `monthly_performance` | Aggregated, business-ready datasets |

All tables are **managed Delta tables** registered in **Unity Catalog** (catalog: `workspace`).

---

## Tech Stack

- **Databricks** (Free Edition, serverless compute)
- **Python / PySpark** for transformations
- **Spark SQL** for querying and validation
- **Delta Lake** for storage, versioning, and time travel
- **Unity Catalog** for governance and lineage
- **Databricks AI/BI Dashboards** for visualization
- **Git folders + GitHub** for version control

---

## Pipeline

| Notebook | What it does |
|---|---|
| `01_bronze_ingestion` | Ingests the raw sales dataset into the Bronze Delta table |
| `02_silver_transformation` | Cleans and standardizes records, enforces schema and data types, runs data quality checks |
| `03_gold_analytics` | Aggregates Silver data into Gold tables using PySpark (`groupBy`, `sum`, `count`, `avg`) |
| `04_lineage_exploration` | Verifies Unity Catalog setup, inspects table metadata, and demonstrates Delta history, time travel, and restore |

**Dataset:** 200,000 synthetic sales transactions (Jan 2023 – Dec 2024) across four U.S. regions, with order, customer, location, product, quantity, price, revenue, and profit fields.

---

## Data Quality Checks

- Null value checks on key columns
- Duplicate `Order_ID` detection
- Schema and data type validation
- Cross-layer reconciliation: dashboard totals match Silver (`SUM(Revenue)` = **$142.41M**), and region row counts sum to exactly **200,000**

**Finding:** some products map to more than one category (e.g., *Instant Pot* appears under both *Home & Furniture → Kitchenware* and *Electronics → Home Appliances*). The Top 10 Products view aggregates by product name to avoid understating these products.

---

## Data Lineage (Unity Catalog)

Unity Catalog captures lineage automatically at runtime, with no extra code. In Catalog Explorer, the full chain is traceable at three levels:

- **Table level:** `bronze.sales_raw → silver.sales_cleaned → gold.sales_summary`
- **Notebook level:** which notebook produced each table
- **Column level:** e.g., `silver.sales_cleaned.Revenue → gold.sales_summary.Total_Revenue`

![Unity Catalog lineage](Data_Lineage.png)

---

## Delta Lake History & Time Travel

Demonstrated on a copy of the Silver table (to avoid affecting downstream Gold tables):

1. `DESCRIBE HISTORY` to audit every table version
2. Simulated an accidental `DELETE` of 55,428 rows (West region)
3. Queried the pre-delete snapshot with `VERSION AS OF 0`
4. Rolled back with `RESTORE TABLE ... TO VERSION AS OF 0`

The history log records the delete, an automatic `OPTIMIZE` run by Predictive Optimization, and the restore, giving a full audit trail.

---

## Dashboard

Built with Databricks AI/BI Dashboards, reading directly from Unity Catalog Gold tables:

- **KPIs:** Total Revenue ($142.41M), Total Profit ($31.55M), Total Orders (200K), Total Quantity Sold (370.8K), Avg Revenue per Order ($712.04)
- **Monthly Revenue Trend:** shows a recurring Q4 peak at roughly 3× baseline revenue
- **Revenue by Region**, **Profit by Category**, **Top 10 Products by Revenue**
- **Cross-filtering:** clicking a month filters all KPIs. Avg Revenue per Order is a dataset measure (`SUM(Total_Revenue) / SUM(Total_Orders)`), so it recalculates correctly for any filter instead of averaging daily averages.

---

## Known Limitations & Next Steps

- Region, category, and product Gold tables are pre-aggregated **without a date column**, so they don't respond to the dashboard's date filter. Next step: rebuild them at a finer grain (e.g., Region × Order_Date).
- Orchestrate notebooks as a scheduled Databricks Job.
- Add automated data quality tests (e.g., Delta constraints or expectations).

---

## How to Run

1. Create a Databricks workspace (Free Edition works) with Unity Catalog enabled.
2. Clone this repo as a **Git folder** in Databricks.
3. Upload the sales dataset and run the notebooks in order: `01` → `02` → `03`.
4. Explore lineage in **Catalog → workspace.gold.sales_summary → Lineage**.
5. Build or import the dashboard from the Gold tables.
