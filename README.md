## Tech Stack

- **Database / Warehouse:** Microsoft SQL Server
- **Query Language:** T-SQL
- **Architecture Pattern:** Medallion Architecture (Bronze, Silver, Gold)
- **Design & Diagramming:** draw.io (`data_architecture.drawio`)
- **Project Management:** Notion
- **Version Control:** Git & GitHub

## Data Engineering Pipeline (Bronze → Silver → Gold)

| Layer | Object Type | Load Strategy | Key Activities |
| :--- | :--- | :--- | :--- |
| **Bronze** | Tables | Full Load (`TRUNCATE` & `INSERT`) | Raw data ingestion as-is from CRM, ERP, and SQL Server sources for traceability |
| **Silver** | Tables | Full Load (`TRUNCATE` & `INSERT`) | Data cleaning, standardization, normalization, derived columns, and enrichment |
| **Gold** | Views | No separate load (virtual) | Data integration, aggregations, business logic, star schema, and flat/aggregated views |

## Naming Conventions

Consistent naming keeps SQL scripts and layers easy to navigate:

- **Schemas:** `bronze`, `silver`, `gold`
- **Bronze & Silver Tables:** `<source>_<entity>` (e.g., `crm_cust_info`, `erp_sales_details`)
- **Gold Views:** `dim_<entity>` for dimensions, `fact_<entity>` for facts, or `report_<name>` for aggregated views
- **Columns:** `snake_case` (e.g., `customer_id`, `order_date`, `sales_amount`)

## How to Run This Project

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/saifan30/sql-data-warehouse-project.git](https://github.com/saifan30/sql-data-warehouse-project.git)
