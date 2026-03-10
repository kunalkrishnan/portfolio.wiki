# Data Engineering Architecture

This page describes the architecture used in my data engineering platforms.

## Medallion Architecture

The platform follows a Medallion Architecture:

Bronze → Silver → Gold

### Bronze Layer

Raw ingestion layer.

Source systems include:

- Oracle
- SQL Server
- REST APIs

Data stored as raw Delta tables in ADLS.

---

### Silver Layer

Data transformation and cleansing.

Operations include:

- Data validation
- Deduplication
- Joins
- Incremental processing

Implemented using **PySpark in Azure Databricks**.

---

### Gold Layer

Business-level curated datasets used for analytics.

Includes:

- Aggregations
- Business metrics
- Optimized Delta tables

Used by **Power BI dashboards**.