# Teradata Customer Analytics & Revenue Intelligence Warehouse

## Overview
This project demonstrates an **enterprise-style data warehouse built on Teradata Vantage** using a real-world Kaggle **Online Retail** dataset.  
The goal is to showcase **Teradata SQL, data modeling, and performance optimization skills** that are directly relevant to Data Engineer / Analytics Engineer roles.

The implementation follows industry-standard warehouse design patterns and focuses on **defensible Teradata concepts**, not toy examples.

---

## Business Objective
Design and implement a scalable Teradata data warehouse to analyze:
- Customer behavior and lifetime value (LTV)
- Revenue trends over time
- Country-level and product-level performance

The warehouse is optimized for analytical workloads using Teradata-specific features.

---

## Dataset
- **Source:** Kaggle – Online Retail Dataset  
- **Rows:** ~500K  
- **Grain:** Invoice × Product  
- **Key Columns:**  
  - InvoiceNo  
  - StockCode  
  - Description  
  - Quantity  
  - UnitPrice  
  - InvoiceDate  
  - CustomerID  
  - Country  

Revenue is derived as:
```
Revenue = Quantity × UnitPrice
```

Negative quantities (returns) were filtered to focus on revenue analytics.

---

## Architecture & Data Model

### Schema Design
The warehouse follows a **Star Schema** design:

**Dimensions**
- `customer_dim` – SCD Type-2 ready customer dimension
- `product_dim` – Product master data
- `date_dim` – Calendar dimension

**Fact**
- `sales_fact` – Transaction-level fact table

### Table Design Highlights
- **PRIMARY INDEX (UPI)** on dimension keys for efficient joins
- **NO PRIMARY INDEX (NoPI)** on the large fact table (modern Teradata best practice)
- **Partitioned Primary Index (PPI)** on `invoice_date` for partition elimination
- Surrogate key design for historical tracking

---

## Teradata-Specific Features Demonstrated
- Teradata Vantage SQL
- PRIMARY INDEX (UPI)
- NO PRIMARY INDEX (NoPI)
- Partitioned Primary Index (PPI)
- COLLECT STATISTICS
- EXPLAIN plan analysis
- Star schema data modeling
- SCD Type-2–ready dimension design

These features are commonly required in enterprise Teradata environments.

---

## ETL & Data Loading
- Raw Kaggle CSV ingested via Python in a Teradata-hosted Jupyter environment
- Dimensions built from distinct source values
- Fact table loaded at transaction grain
- Large loads handled in chunks to avoid timeouts
- Optimizer statistics collected after data load

---

## Analytics Implemented
- **Revenue by Country**
- **Monthly Revenue Trends**
- **Customer Lifetime Value (LTV)**
- **Top Products by Revenue**

All analytics are implemented using Teradata SQL.

---

## Performance Optimization
- COLLECT STATISTICS applied on:
  - Dimension attributes used in joins and group-bys
  - Fact table measures and join keys
- Query behavior validated using **EXPLAIN plans**
- Partition pruning verified through date-based filters

Screenshots of EXPLAIN plans and query outputs are included as evidence.

---

## Repository Structure
```
teradata-customer-analytics-warehouse/
│
├── notebooks/
│   └── teradata_customer_analytics_dw.ipynb
│
├── sql/
│   ├── schema.sql
│   ├── scd_customer.sql
│   ├── collect_statistics.sql
│   ├── analytics_queries.sql
│   └── explain_plan.sql
│
├── screenshots/
│   ├── ddl_tables_created.png
│   ├── revenue_by_country.png
│   └── explain_plan.png
│
└── README.md
```

---

## Technologies Used
- Teradata Vantage
- Teradata SQL
- Python
- Jupyter Notebook
- Pandas
- Kaggle Dataset

---

## Implementation Environment
This project was implemented using **Teradata Vantage** via the **ClearScape Analytics
cloud-based Jupyter environment**.  
All data modeling, Teradata SQL, optimizer statistics collection, and EXPLAIN plan
analysis were executed on a real Teradata Vantage system.


---

## Key Takeaway
This project demonstrates **practical, interview-defensible Teradata experience**, covering:
- Data warehouse modeling
- Teradata indexing and partitioning strategies
- Optimizer tuning with statistics
- Performance analysis using EXPLAIN plans

It is designed to reflect real-world Teradata usage rather than tutorial-style examples.
