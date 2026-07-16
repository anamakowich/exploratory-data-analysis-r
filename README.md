# Exploratory Data Analysis and SQL Pipeline in R

This project was developed as part of my postgraduate studies in **Data Science and Applied Statistics**.

The objective was to build a complete data analysis workflow using **R** and **SQLite**, covering data import, cleaning, transformation, exploratory analysis, relational database operations, and SQL queries.

---

## Project Overview

The dataset simulates records of live births based on the Brazilian SINASC (Live Birth Information System), intentionally containing inconsistencies and missing values to reproduce real-world data quality issues.

The project focuses on preparing the dataset for analysis and extracting insights through both **R (dplyr)** and **SQL**.

---

## Objectives

- Import CSV datasets into R
- Perform data quality assessment
- Clean and standardize inconsistent data
- Handle missing values and duplicates
- Create derived variables
- Perform exploratory data analysis
- Generate summary statistics
- Query relational databases using SQL
- Compare SQL and R workflows

---

## Technologies

- R
- RStudio
- dplyr
- DBI
- RSQLite
- skimr
- visdat
- kableExtra

---

## Project Structure

```
.
├── data/
│   ├── nascimentos.csv
│   └── uf_referencia.csv
│
├── scripts/
│   └── analysis.R
│
├── report/
│   └── Atividade_Avaliativa_BancoDeDados.pdf
│
└── README.md
```

---

## Data Cleaning

The following preprocessing steps were performed:

- Imported multiple CSV files
- Inspected data structure
- Identified missing values
- Standardized categorical variables
- Converted inconsistent values
- Removed duplicated observations
- Created age group categories
- Validated primary and foreign keys

---

## Exploratory Analysis

The analysis includes:

- Missing value assessment
- Descriptive statistics
- Birth indicators
- Cesarean section rates by region
- Maternal age distribution
- Regional comparisons
- Summary tables

---

## SQL Operations

The project also demonstrates SQL integration using SQLite.

Implemented operations include:

- CREATE TABLE
- SELECT
- WHERE
- ORDER BY
- LIMIT
- GROUP BY
- HAVING
- INNER JOIN

This demonstrates how SQL and R can be combined in a complete data analysis workflow.

---

## Key Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Data Wrangling
- Relational Databases
- SQL
- Data Visualization
- Statistical Analysis
- R Programming

---

## Author

**Ana Flavia Filla Makowich**

Agronomist transitioning into Data Analytics through postgraduate studies in Data Science and Applied Statistics.
