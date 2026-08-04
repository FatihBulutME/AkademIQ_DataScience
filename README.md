# AkademiQ_DataScience_01

## 1 - Project Overview:
Design of the product-based data cleansing pipeline.

## 2 - Dataset: 
'github_top_repositories.csv' (Contains data on top 3,000 GitHub repositories across various software and AI domains).

## 3 - Pipeline Architecture:
  * Data Ingestion:** Uploaded the raw CSV dataset using Pandas (`pd.read_csv`).
  * Schema Inspection:** Explored structural metrics via `head()`, `tail()`, `shape`, and `info()`.
  * Missing Data Analysis:** Evaluated null counts and ratios (`isnull().sum()`, `isnull().mean()`) across all 21 features.
  * Column Standardization:** Lowercased header titles, stripped leading/trailing whitespaces, and replaced spaces/hyphens with underscores (`_`).
  * String Normalization:** Cleaned whitespace characters in object/string columns.
  * Type Conversion & Handling:** Enforced numeric data types (`pd.to_numeric`) with error handling (`coerce`) for metric fields.
  * Row Clean-up:** Removed missing entries based on critical repository identifier features (`dropna`).

## 4 - Key Feature (if it needs):
  * Automated Column Sanitization: Standardizes arbitrary dynamic column names to clean, Pythonic naming conventions.
    
  * Robust Type Enforcement: Dynamically verifies column existence before casting to prevent pipeline failures (`KeyError`).
    
  * Data Quality Checks: Scans and reports missing value distributions prior to cleansing operations.

## 5 - Usage:
Run the main notebook or script to execute the data cleansing pipeline:
[import pandas as pd

*Load dataset
dt = pd.read_csv("github_top_repositories.csv")

*Standardize column headers
dt.columns = dt.columns.str.strip().str.lower().str.replace(" ", "_").str.replace("-", "_")

*Safely convert numeric fields
numeric_cols = ['stars_count', 'watchers_count', 'open_issues_count', 'forks_count']
for col in numeric_cols:
    if col in dt.columns:
        dt[col] = pd.to_numeric(dt[col], errors='coerce')]

## 6 - System Design Philosophy:
  *Defensive Programming: Always check column existence in DataFrames before applying transformations to maintain pipeline stability.
  
  *Clean Code & Reproducibility: Clean headers and standardized data types build a reliable foundation for downstream machine learning and analytical tasks.
  
  *Data Integrity: Handle non-numeric outliers and invalid characters gracefully without corrupting structural integrity.

## 7 - Installation:
'Clone this repository:
   ```bash
   git clone [https://github.com/AkademiQ_DataScience.git](https://github.com/AkademiQ_DataScience.git)
1 - Install required Python packages:
  pip install pandas numpy]'
