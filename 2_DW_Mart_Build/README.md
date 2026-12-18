
# Data Warehouse & Mart Build: End-to-End ETL Pipeline

![Data Pipeline Architecture](Images/1_2_Project2_Data_Pipeline.png)

## Project Overview

An end-to-end SQL-based ETL pipeline that transforms raw job-posting CSV files from Google Cloud Storage into a structured dimensional data warehouse and specialized analytical data marts using DuckDB.

This project demonstrates database architecture, dimensional modeling, SQL development, data transformation, incremental processing, data validation, and modular pipeline orchestration.

## Executive Summary

- **End-to-End ETL Pipeline:** Developed a complete SQL-based pipeline that transforms raw job-posting data into structured analytical datasets.
- **Dimensional Modeling:** Designed a star schema using fact, dimension, and bridge tables.
- **Data Quality:** Implemented repeatable data loading and validation processes to support consistency and reliability.
- **Analytical Data Marts:** Developed flat, skills, priority, and optional company marts for different analytical requirements.
- **Incremental Processing:** Implemented MERGE-based logic to update existing records and insert new records into the priority mart.
- **Pipeline Orchestration:** Organized the workflow into modular SQL scripts and a master build script.
- **Version Control:** Managed project development and documentation using Git and GitHub.

## Problem & Business Context

### Challenge

Working directly with raw job-posting CSV files can result in repetitive transformations, inconsistent reporting, and difficult-to-maintain analytical queries.

A structured data warehouse provides a centralized foundation for organizing job, company, and skills data. Specialized data marts simplify access to frequently used analytical datasets.

### Solution

I developed an end-to-end SQL pipeline that:

1. Extracts raw CSV data from Google Cloud Storage.
2. Loads and transforms source data using DuckDB.
3. Organizes data into a dimensional warehouse.
4. Builds specialized analytical data marts.
5. Supports incremental updates through MERGE operations.
6. Uses modular SQL scripts and validation queries to support repeatable execution.

## Technology Stack

| Technology | Purpose |
|---|---|
| DuckDB | OLAP database and analytical processing |
| SQL | Schema creation, transformation, loading, and analysis |
| Google Cloud Storage | Cloud-based source CSV files |
| DuckDB httpfs | Access to cloud-hosted source data |
| Star Schema | Dimensional data modeling |
| Visual Studio Code | SQL development and editing |
| DuckDB CLI | SQL execution and pipeline development |
| Git / GitHub | Version control and documentation |
| Master SQL Script | Pipeline orchestration |

## Repository Structure

```text
2_DW_Mart_Build/
├── Images/
├── 01_create_tables_dw.sql
├── 02_load_schema_dw.sql
├── 03_create_flat_mart.sql
├── 04_create_skills_mart.sql
├── 05_create_priority_mart.sql
├── 06_update_priority_mart.sql
├── 07_create_company_mart.sql
├── build_dw_marts.sql
└── README.md
```

### Quick Project Navigation

| SQL Script | Purpose |
|---|---|
| [01_create_tables_dw.sql](./01_create_tables_dw.sql) | Creates the dimensional warehouse schema |
| [02_load_schema_dw.sql](./02_load_schema_dw.sql) | Extracts and loads source data |
| [03_create_flat_mart.sql](./03_create_flat_mart.sql) | Builds the denormalized flat mart |
| [04_create_skills_mart.sql](./04_create_skills_mart.sql) | Builds the skills-demand mart |
| [05_create_priority_mart.sql](./05_create_priority_mart.sql) | Creates the priority roles mart |
| [06_update_priority_mart.sql](./06_update_priority_mart.sql) | Implements incremental MERGE updates |
| [07_create_company_mart.sql](./07_create_company_mart.sql) | Builds the optional company hiring mart |
| [build_dw_marts.sql](./build_dw_marts.sql) | Orchestrates the pipeline build |

## Pipeline Architecture

The pipeline follows a modular architecture:

1. **Source Layer:** Raw CSV files stored in Google Cloud Storage.
2. **Extraction and Transformation:** SQL-based data loading and transformation using DuckDB.
3. **Data Warehouse:** Structured fact, dimension, and bridge tables.
4. **Data Marts:** Specialized analytical datasets for different business requirements.
5. **Consumption Layer:** Analysis-ready datasets suitable for tools such as Excel, Power BI, Tableau, and Python.

## Data Warehouse Architecture

![Data Warehouse](Images/1_2_Data_Warehouse.png)

The data warehouse implements a star schema to organize job postings, companies, and technical skills.

### Database Structure

| Table | Type | Description |
|---|---|---|
| `job_postings_fact` | Fact | Central table containing job-posting information |
| `company_dim` | Dimension | Company information associated with job postings |
| `skills_dim` | Dimension | Technical skill names and categories |
| `skills_job_dim` | Bridge | Resolves the many-to-many relationship between jobs and skills |

### SQL Implementation

- [01_create_tables_dw.sql](./01_create_tables_dw.sql) — Defines the warehouse schema and four core tables.
- [02_load_schema_dw.sql](./02_load_schema_dw.sql) — Extracts source CSV data from Google Cloud Storage and loads warehouse tables.

**Purpose:** Provide a centralized and consistent foundation for analytical queries.

**Grain:** One row per job posting in `job_postings_fact`.

## Analytical Data Marts

### 1. Flat Mart

![Flat Mart](Images/1_2_Flat_Mart.png)

**SQL File:** [03_create_flat_mart.sql](./03_create_flat_mart.sql)

**Purpose:** Provide a denormalized analytical dataset for ad-hoc queries and reporting.

**Grain:** One row per job posting, as defined by the project design.

**Key Features:**

- Denormalized data structure
- Consolidated job and dimension information
- Simplified analytical queries
- Reduced need for repeated joins in downstream analysis

### 2. Skills Mart

![Skills Mart](Images/1_2_Skills_Mart.png)

**SQL File:** [04_create_skills_mart.sql](./04_create_skills_mart.sql)

**Purpose:** Support time-series analysis of technical skill demand.

**Grain:**

`skill_id + month_start_date + job_title_short`

**Key Features:**

- Monthly skill-demand analysis
- Aggregated job-posting measures
- Role-based skill comparisons
- Additive counts and sums for appropriate re-aggregation

### 3. Priority Mart

![Priority Mart](Images/1_2_Priority_Mart.png)

**SQL Files:**

- [05_create_priority_mart.sql](./05_create_priority_mart.sql)
- [06_update_priority_mart.sql](./06_update_priority_mart.sql)

**Purpose:** Track priority job roles and maintain job-posting snapshots through incremental updates.

**Grain:** One row per job posting with a priority-level assignment.

**Key Features:**

- Priority-role classification
- Initial mart creation
- Incremental data processing
- MERGE-based upsert logic
- Updating existing records and inserting new records

This implementation demonstrates incremental data maintenance without requiring a complete rebuild of the priority mart for every update.

### 4. Company Mart

![Company Mart](Images/1_2_Company_Mart.png)

**SQL File:** [07_create_company_mart.sql](./07_create_company_mart.sql)

**Purpose:** Analyze company hiring trends by job role, location, and month.

**Grain:**

`company_id + job_title_short_id + location_id + month_start_date`

**Key Features:**

- Company hiring trends
- Monthly hiring analysis
- Role and location-based reporting
- Bridge tables supporting many-to-many relationships
- Job-title hierarchy modeling

**Note:** This is an optional analytical mart that can be included according to reporting requirements.

## Incremental Processing

The priority mart uses SQL MERGE operations to support incremental data maintenance.

The incremental update process is designed to:

- Match incoming records against existing records.
- Update existing records when appropriate.
- Insert new records.
- Reduce the need for full mart rebuilds.

**SQL Implementation:**

[06_update_priority_mart.sql](./06_update_priority_mart.sql)

This project demonstrates transferable incremental loading and upsert concepts relevant to enterprise database and data engineering environments.

## Pipeline Orchestration

**Master Build Script:**

[build_dw_marts.sql](./build_dw_marts.sql)

The master SQL script organizes the pipeline into a repeatable execution workflow.

The modular design separates warehouse creation, data loading, mart development, and incremental maintenance into individual scripts.

This approach supports:

- Maintainability
- Repeatable execution
- Easier troubleshooting
- Separation of responsibilities
- Version-controlled database development

## Technical Skills Demonstrated

### ETL Pipeline Development

- Extracted raw CSV data from Google Cloud Storage.
- Transformed source data using SQL.
- Loaded structured warehouse and mart tables.
- Implemented incremental processing using MERGE.
- Organized pipeline execution using a master SQL script.

### Database Design & Dimensional Modeling

- Star schema architecture
- Fact and dimension table design
- Bridge tables and many-to-many relationships
- Analytical table grain definition
- Denormalized reporting structures
- Specialized analytical data marts

### SQL Development

| SQL Technique | Application |
|---|---|
| DDL | Schema and table creation |
| DML | Data loading and transformation |
| MERGE | Incremental updates and inserts |
| CTEs | Organization of transformation logic |
| JOINs | Combining related datasets |
| Conditional Logic | Data transformation and classification |
| Aggregations | Analytical measures and reporting datasets |

### Data Quality & Reliability

- Used validation queries to verify warehouse and mart results.
- Designed scripts with repeatable execution in mind.
- Organized database objects into logical schemas.
- Defined table grain to support consistent analytical results.
- Separated transformation and loading logic into modular scripts.

### Database Development Practices

- Version-controlled SQL scripts
- Modular database object management
- Structured schema development
- Incremental data maintenance
- Technical documentation
- Dedicated development branch: `develop/project-2`

## Relationship to Project 1

This project complements my exploratory SQL analysis project by demonstrating the data warehouse and pipeline architecture that supports analytical workloads.

- [Project 1 — Exploratory Data Analysis](../1_EDA/)
- [Project 2 — Data Warehouse & Mart Build](./)

Together, these projects demonstrate skills across data ingestion, database design, transformation, analytical modeling, and SQL-based reporting.

## Conclusion

This personal portfolio project demonstrates my hands-on application of SQL, database architecture, dimensional modeling, ETL development, incremental processing, and data quality practices.

Although implemented using DuckDB, the underlying database design, SQL development, data integrity, and maintainability concepts are transferable to enterprise database platforms, including Microsoft SQL Server.

## Author

**Medhin Nugusse**

Senior SQL Server Database Administrator | Data Engineering

- [LinkedIn](https://www.linkedin.com/in/medhinnugusse/)
- [GitHub Portfolio](https://github.com/MedhinYosan/SQL_Data_Engineering_Projects)
