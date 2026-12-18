# Exploratory Data Analysis with SQL: Job Market Analysis

![Project 1 Overview](Images/1_1_Project1_EDA.png)

## Project Overview

This project analyzes the data engineering job market using real-world job posting data. It demonstrates my ability to develop analytical SQL queries, work with relational data models, and translate business questions into data-driven insights.

## Executive Summary

- **Project Scope:** Developed three analytical SQL queries to answer key questions about the data engineering job market.
- **Data Modeling:** Used multi-table joins across fact, dimension, and bridge tables.
- **SQL Analytics:** Applied aggregations, filtering, conditional logic, and calculated metrics to evaluate skill demand and compensation.
- **Business Insights:** Identified trends in programming languages, cloud platforms, infrastructure tools, and salary patterns.
- **Version Control:** Organized and maintained SQL scripts and project documentation using Git and GitHub.

### Quick Project Navigation

| SQL Script | Description |
|---|---|
| [01_top_demanded_skills.sql](./01_top_demanded_skills.sql) | Identifies the most in-demand skills |
| [02_top_paying_skills.sql](./02_top_paying_skills.sql) | Analyzes the highest-paying skills |
| [03_optimal_skills.sql](./03_optimal_skills.sql) | Evaluates skills based on demand and compensation |

## Problem & Business Context

This project addresses three key business questions:

1. **Skill Demand:** Which skills are most in demand for data engineers?
2. **Compensation:** Which technical skills command the highest salaries?
3. **Optimal Skills:** Which skills offer the best balance between market demand and compensation?

The analysis provides insights that can help data professionals prioritize technical skill development and better understand job market trends.

## Data Warehouse Architecture

The project analyzes a relational data warehouse organized using a star schema with fact, dimension, and bridge tables.

![Data Warehouse](Images/1_2_Data_Warehouse.png)

### Database Structure

| Table | Type | Description |
|---|---|---|
| `job_postings_fact` | Fact | Contains job titles, locations, salaries, posting dates, and other job attributes |
| `company_dim` | Dimension | Stores company information associated with job postings |
| `skills_dim` | Dimension | Contains technical skill names and categories |
| `skills_job_dim` | Bridge | Resolves the many-to-many relationship between job postings and technical skills |

By querying these interconnected tables, I extracted insights into skill demand, salary patterns, and valuable skill combinations for data engineering roles.

## Technology Stack

| Technology | Purpose |
|---|---|
| DuckDB | OLAP-style analytical query processing |
| SQL | Data extraction, transformation, and analysis |
| Star Schema | Dimensional data modeling |
| Visual Studio Code | SQL development and editing |
| DuckDB CLI | Query execution and analysis |
| Git / GitHub | Version control and project documentation |

## SQL Analysis

### 1. Top Demanded Skills

**SQL File:** [01_top_demanded_skills.sql](./01_top_demanded_skills.sql)

Identifies the 10 most in-demand technical skills for remote data engineering positions.

**Technical techniques:**

- Multi-table INNER JOIN operations
- GROUP BY aggregations
- COUNT() for skill demand calculations
- WHERE clause filtering
- ORDER BY and LIMIT for ranking results

### 2. Top Paying Skills

**SQL File:** [02_top_paying_skills.sql](./02_top_paying_skills.sql)

Analyzes the 25 highest-paying technical skills using salary and demand metrics.

**Technical techniques:**

- Multi-table joins
- MEDIAN() for salary analysis
- ROUND() for numerical presentation
- NULL filtering
- Aggregate calculations
- Result ranking

### 3. Optimal Skills

**SQL File:** [03_optimal_skills.sql](./03_optimal_skills.sql)

Evaluates technical skills by combining market demand and median salary into an optimal skill score.

**Technical techniques:**

- Calculated metrics
- Conditional logic
- Logarithmic scaling using LN()
- Salary and demand analysis
- Aggregate filtering using HAVING

## Key Findings

Based on the job posting dataset analyzed:

- **Core Programming Languages:** SQL and Python each appeared in approximately 29,000 job postings, making them the most in-demand skills in the analysis.
- **Cloud Platforms:** AWS and Azure demonstrated strong relevance to data engineering roles.
- **Infrastructure and Tooling:** Kubernetes, Docker, and Terraform were associated with premium salaries.
- **Big Data Technologies:** Apache Spark demonstrated strong demand and competitive compensation.

These findings reflect the dataset used in this project rather than a live assessment of the current job market.

## SQL Skills Demonstrated

### Query Design

- **Complex Joins:** Used multi-table INNER JOIN operations across fact, dimension, and bridge tables.
- **Aggregations:** Applied COUNT(), MEDIAN(), and ROUND() to calculate demand and salary statistics.
- **Filtering:** Used WHERE clauses with multiple conditions, including job_title_short, job_work_from_home, and salary_year_avg IS NOT NULL.
- **Sorting and Ranking:** Applied ORDER BY DESC and LIMIT to identify top-ranked results.

### Analytical Techniques

- **Grouping:** Used GROUP BY to aggregate job postings by technical skill.
- **Conditional Logic:** Applied CASE WHEN to create calculated metrics.
- **Mathematical Functions:** Used LN() to apply logarithmic scaling to skill demand.
- **Calculated Metrics:** Combined scaled demand and median salary into an optimal skill score.
- **Aggregate Filtering:** Used HAVING to apply a minimum threshold of 100 job postings, reducing the influence of low-frequency skills.

### Data Quality

- Filtered records with missing salary information when performing salary analysis.
- Used relational joins to connect job postings with associated technical skills.
- Applied consistent filtering criteria to support meaningful comparisons.

### Data Modeling

- Fact and dimension table relationships
- Star schema architecture
- Many-to-many relationships
- Bridge table design
- Relational data analysis

## Project Structure

```text
1_EDA/
├── Images/
│   ├── 1_1_Project1_EDA.png
│   └── 1_2_Data_Warehouse.png
├── 01_top_demanded_skills.sql
├── 02_top_paying_skills.sql
├── 03_optimal_skills.sql
└── README.md
```

## Conclusion

This project demonstrates my hands-on experience with analytical SQL, relational data modeling, data quality, and business-driven analysis.

Although implemented using DuckDB, the project demonstrates transferable SQL and database concepts relevant to database administration, data engineering, data warehousing, and enterprise reporting environments.

## Author

**Medhin Nugusse**

Senior SQL Server Database Administrator | Data Engineering

- [LinkedIn](https://www.linkedin.com/in/medhinnugusse/)
- [GitHub Portfolio](https://github.com/MedhinYosan/SQL_Data_Engineering_Projects)
