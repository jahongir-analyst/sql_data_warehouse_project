# SQL Data Warehouse Project

A **SQL Server (T-SQL)** based Data Warehouse built using **Medallion Architecture** (Bronze, Silver, Gold). The project integrates CRM and ERP CSV data sources, performs data cleaning, standardization, and quality checks, and provides analytics-ready views.

![High Level Architecture](docs/high_level_data_warehouse_architecture.png)

## Architecture

The Data Warehouse consists of three layers:

- **Bronze** (`scripts/bronze/`) — Loads raw data from CRM and ERP CSV files into staging tables using `TRUNCATE` and `INSERT`, preserving the original source data.
- **Silver** (`scripts/silver/`) — Performs data cleaning, standardization, normalization, and data enrichment.
- **Gold** (`scripts/gold/`) — Organizes business-ready data using Star Schema principles and provides analytical views for reporting.

## Technologies

- Microsoft SQL Server
- T-SQL
- Medallion Architecture
- Star Schema
- Git & GitHub

## Data Quality

Data quality checks are implemented to validate the transformed data at both Silver and Gold layers:

- `tests/quality_checks_silver.sql`
- `tests/quality_checks_gold.sql`

## Getting Started

Execute the following scripts in the specified order:

1. `scripts/init_database.sql` — Creates the database and schemas.
2. `scripts/bronze/` — Creates Bronze tables and loads raw CRM and ERP data.
3. `scripts/silver/` — Transforms and loads cleaned data into the Silver layer.
4. `tests/quality_checks_silver.sql` — Validates Silver layer data quality.
5. `scripts/gold/` — Creates analytical views in the Gold layer.
6. `tests/quality_checks_gold.sql` — Validates Gold layer data quality.

## Project Results

- Integrated CRM and ERP data into a centralized Data Warehouse.
- Implemented a three-layer Medallion Architecture.
- Applied data cleaning, standardization, and transformation processes.
- Implemented data quality checks for Silver and Gold layers.
- Created analytics-ready views using Star Schema principles.

## Learning Resources

This project was developed through hands-on practice based on the **Data with Baraa** educational course, with independent implementation and customization.
