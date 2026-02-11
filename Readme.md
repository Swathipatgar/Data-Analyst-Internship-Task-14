# Task 14: ETL Mini Pipeline (Python)

## 📌 Project Overview
This project demonstrates a complete ETL (Extract, Transform, Load) pipeline using Python and pandas.
A retail e-commerce dataset was extracted from a CSV file, cleaned, transformed, and loaded into a SQLite database
for analytics use.

---

## 🛠 Tools & Technologies
- Python (Google Colab)
- pandas
- SQLite
- CSV files
- GitHub

---
ETL Pipeline Steps

### 1️⃣ Extract
- Loaded raw CSV dataset downloaded from Kaggle.
- Verified data using `head()`, `shape()`, and column checks.

### 2️⃣ Transform
- Removed duplicates and handled missing values.
- Standardized column names (lowercase, underscores).
- Converted datatypes (date, numeric, boolean).
- Removed unwanted `unnamed` columns.
- Created derived columns:
  - order_year
  - order_month
  - is_b2b_order
  - high_value_order
  - sales_bucket
- Split data into normalized tables:
  - Customers
  - Orders
  - Products

### 3️⃣ Load
- Exported transformed datasets as CSV files.
- Loaded all tables into a SQLite database using `to_sql()`.
- Verified tables using SQL queries.

---

## ✅ Data Validation
- Compared row counts before and after transformation.
- Validated unique keys (order_id, sku).
- Ensured no data loss during ETL.

