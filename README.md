# SQL Data Warehouse Project

Welcome! This repository showcases a complete, end-to-end data warehousing solution - from raw data ingestion to analytics-ready reporting - built using **SQL Server**.

This project demonstrates industry best practices in **data engineering** and **data architecture**, covering everything from requirements analysis to building a modern data warehouse using the **Medallion architecture (Bronze -> Silver -> Gold)**.

---

## Project Overview

**Objective:** Develop a modern data warehouse using SQL Server to consolidate sales data from multiple source systems, enabling analytical reporting and informed decision-making.

---

## Data Architecture

This project follows the **Medallion Architecture**, consisting of three layers:

![Data Architecture](docs/architecture_diagram.png)

| Layer | Purpose | Object Type | Load Method | Transformations |
|-------|---------|-------------|-------------|------------------|
|  **Bronze** | Raw, unprocessed data as-is from sources (for traceability & debugging) | Table | Full Load (Truncate & Insert) | None |
|  **Silver** | Cleaned and standardized data | Table | Full Load (Truncate & Insert) | Data cleansing, standardization, normalization, enrichment |
|  **Gold** | Business-ready data, modeled for analytics and reporting | View | N/A (virtual) | Business logic, aggregations, integrations |

---

##  ETL Process

- **Extract:** Pull-based, full extraction, via file-passing (CSV) from CRM & ERP
- **Transform:** Data cleansing, standardization, normalization, derived columns, enrichment, business rules, aggregations
- **Load:** Batch processing, full load using Truncate & Insert
- **Historization:** SCD Type 1 (overwrite — no history retained)

---

##  Tools & Technologies

- **SQL Server Express** — database engine
- **SQL Server Management Studio (SSMS)** — query & database management
- **Draw.io** — data architecture and data model diagrams
- **Git & GitHub** — version control
- **Notion** — project planning and task tracking

---

##  Repository Structure

```
data-warehouse-project/
│
├── datasets/                           # Raw datasets used for the project (ERP and CRM data)
│
├── docs/                               # Project documentation and architecture details
│   ├── etl.drawio                      # Draw.io file shows all different techniquies and methods of ETL
│   ├── data_architecture.drawio        # Draw.io file shows the project's architecture
│   ├── data_catalog.md                 # Catalog of datasets, including field descriptions and metadata
│   ├── data_flow.drawio                # Draw.io file for the data flow diagram
│   ├── data_models.drawio              # Draw.io file for data models (star schema)
│   ├── naming-conventions.md           # Consistent naming guidelines for tables, columns, and files
│
├── scripts/                            # SQL scripts for ETL and transformations
│   ├── bronze/                         # Scripts for extracting and loading raw data
│   ├── silver/                         # Scripts for cleaning and transforming data
│   ├── gold/                           # Scripts for creating analytical models
│
├── tests/                              # Test scripts and quality files
│
├── README.md                           # Project overview and instructions
├── LICENSE                             # License information for the repository
├── .gitignore                          # Files and directories to be ignored by Git
└── requirements.txt                    # Dependencies and requirements for the project
```
---

##  License

This project is licensed under the [MIT License](LICENSE) — feel free to use, modify, and share it.

---
