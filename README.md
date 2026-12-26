# SQL Data Warehouse Project

A modern SQL Server data warehouse project that demonstrates the Medallion Architecture (Bronze, Silver, and Gold) for organizing raw, cleaned, and analytics-ready data.

![SQL Server](https://img.shields.io/badge/SQL%20Server-T--SQL-CC2927?logo=microsoftsqlserver&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-Medallion-blue)
![Status](https://img.shields.io/badge/Status-In%20Development-orange)
![License](https://img.shields.io/badge/License-Not%20Specified-lightgrey)

## Overview

This repository provides a structured foundation for building a data warehouse using CRM and ERP source data. It separates ingestion, transformation, and analytical modeling into clear layers, making the pipeline easier to understand, maintain, and test.

**The project demonstrates:**

- Bronze, Silver, and Gold medallion architecture
- Full-load staging with `TRUNCATE` and `INSERT`
- Data cleansing and standardization
- Dimension and fact modeling for analytics
- Consistent SQL naming conventions
- Separation of raw, transformed, and reporting objects
- A clear repository structure for scripts, datasets, documentation, and tests

## Architecture

The data flow follows a layered design:

```text
CRM / ERP sources
       |
       v
Bronze: raw data tables
       |
       v
Silver: cleaned and standardized tables
       |
       v
Gold: dimensions, facts, and reporting views
```

| Layer | Objects | Load Strategy | Responsibility |
| :--- | :--- | :--- | :--- |
| **Bronze** | Tables | Full load using `TRUNCATE` and `INSERT` | Preserve source data as closely as possible for traceability |
| **Silver** | Tables | Full load using `TRUNCATE` and `INSERT` | Clean, standardize, normalize, enrich, and derive fields |
| **Gold** | Views | Virtual; populated through queries | Integrate business data and expose star-schema models |

## Repository Structure

```text
sql-data-warehouse-project/
├── datasets/              # Source files and sample data
├── docs/                  # Architecture and implementation documentation
├── scripts/
│   └── placeholder        # Placeholder until SQL scripts are added
├── tests/                 # Data quality and validation checks
└── README.md
```

> The repository currently contains placeholder folders while implementation assets are being added.

## Data Model

The Gold layer is designed for reporting and analytics:

- `dim_<entity>` — dimension views, such as customers or products
- `fact_<entity>` — fact views, such as sales
- `report_<name>` — aggregated reporting views

All Gold views should reference Silver tables and apply final business definitions consistently.

## Naming Conventions

Consistent naming makes objects across all layers predictable:

| Object | Convention | Example |
| :--- | :--- | :--- |
| Schemas | Lowercase layer name | `bronze`, `silver`, `gold` |
| Bronze and Silver tables | `<source>_<entity>` | `crm_cust_info`, `erp_sales_details` |
| Dimension views | `dim_<entity>` | `dim_customer` |
| Fact views | `fact_<entity>` | `fact_sales` |
| Reporting views | `report_<name>` | `report_monthly_sales` |
| Columns | `snake_case` | `customer_id`, `order_date`, `sales_amount` |

## Prerequisites

- Microsoft SQL Server
- SQL Server Management Studio (SSMS), Azure Data Studio, or another SQL client
- Git
- Permissions to create databases, schemas, tables, and views

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/saifan30/sql-data-warehouse-project.git
cd sql-data-warehouse-project
```

### 2. Configure SQL Server

1. Connect to a SQL Server instance.
2. Create a dedicated database for the project.
3. Confirm that the account used to execute scripts can create schemas and database objects.

### 3. Add and run the pipeline scripts

Organize executable SQL in the `scripts/` directory once implementation begins:

```text
scripts/
├── bronze/                # Source table creation and data loading
├── silver/                # Cleaning and transformation procedures
├── gold/                  # Dimension, fact, and reporting views
└── init_database.sql      # Database and schema setup
```

Run scripts in this order:

```text
1. Database initialization
2. Bronze scripts
3. Silver scripts
4. Gold scripts
5. Data quality tests
```

## Data Quality Expectations

Validation checks should cover:

- Duplicate primary and business keys
- Null values in required fields
- Invalid or impossible dates
- Source-to-target row count differences
- Referential integrity between dimensions and facts
- Consistency of standardized codes and labels
- Reconciliation of key totals between layers

Add reusable checks under `tests/` and record their expected results.

## Roadmap

- [ ] Add database initialization scripts
- [ ] Add Bronze source table definitions and load procedures
- [ ] Add CRM and ERP datasets
- [ ] Implement Silver cleansing and transformation logic
- [ ] Create Gold star-schema views
- [ ] Add automated data quality tests
- [ ] Add architecture and lineage documentation

## Contributing

Contributions are welcome. For a change:

1. Create a feature branch.
2. Follow the repository naming conventions.
3. Keep each SQL script focused on one responsibility.
4. Test changes against sample data.
5. Open a pull request with a clear description of the data model or pipeline impact.

## License

No license has been specified for this project. A license should be added before the repository is used for redistribution or commercial purposes.

## Author

**Saifan Khalfe**

- GitHub: [@saifan30](https://github.com/saifan30)
