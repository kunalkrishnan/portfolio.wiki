# Kunal Krishnan — Data Engineering Portfolio Wiki

Welcome to the technical documentation for my data engineering projects.

This wiki explains the architecture, technologies, and design decisions behind my Azure Data Engineering solutions.

---

## About Me

Azure Data Engineer with **5+ years of experience** designing scalable cloud data platforms and enterprise ETL pipelines.

**Current Role**
Consultant — Capgemini

**Previous Role**
Data Engineer — Infosys

**Clients**
- FedEx
- CSX Transportation
- Baker Hughes

---

## Technology Stack

| Category | Tools |
|--------|------|
| Data Ingestion | Azure Data Factory, Fivetran, HVR |
| Processing | Azure Databricks, PySpark |
| Storage | Azure Data Lake Gen2 |
| Data Lakehouse | Delta Lake |
| Warehouse | Azure Synapse |
| BI | Power BI |

---

## Projects

### 1️⃣ Azure Data Engineering Platform

End-to-end data engineering pipeline using:

- Azure Data Factory
- Azure Databricks
- Delta Lake
- Azure Synapse
- Power BI

Repository:
https://github.com/kunalkrishnan/azure-data-engineering-platform

---

### 2️⃣ Oracle → ADLS Medallion Migration

Enterprise migration architecture implementing:

Bronze → Silver → Gold architecture

Includes:

- Incremental load
- Upsert logic
- Delta Lake optimization
- Data quality checks

Repository:
https://github.com/kunalkrishnan/oracle-to-adls-medallion-migration

---

## Architecture

## Data Engineering Pipeline

```text
Source Systems
     │
     ▼
Azure Data Factory
     │
     ▼
Azure Data Lake (Bronze Layer)
     │
     ▼
Databricks Transformations
     │
     ▼
Delta Lake (Silver Layer)
     │
     ▼
Gold Layer Aggregations
     │
     ▼
Azure Synapse Analytics
     │
     ▼
Power BI Dashboards
```
## Wiki Navigation

- [Architecture](./Data-Engineering-Architecture)
- [Delta Lake Optimization](./Delta-Lake-Optimization-Wiki-Page)
- [Azure Data Engineering Platform](./Azure-Data-Engineering-Platform)
- [Oracle to ADLS Medallion Migration](./Oracle-ADLS-Medallion-Migration)

Typical pipeline used in my projects:
