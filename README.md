# Loans Analysis Project

## 1. Project Overview

This project focuses on analysing and cleaning loan application data using Python and Pandas.

The main objective is to identify data quality issues, clean the dataset, and generate useful insights from loan records.

## 2. Tools Used

- Python
- Pandas
- Jupyter Notebook
- VS Code
- Git and GitHub

## 3. Dataset Description

The dataset contains 12 loan application records with the following columns:

- loan_id
- member
- amount
- date

## 4. Data Cleaning Steps

The following cleaning activities were performed:

1. Loaded the CSV dataset using Pandas.
2. Checked dataset shape, data types and missing values.
3. Identified missing loan amounts.
4. Identified invalid text values.
5. Identified negative loan amounts.
6. Converted loan amounts into numeric format.
7. Standardized date formats.
8. Checked duplicate records and duplicate loan IDs.
9. Separated valid records from records requiring review.

## 5. Project Results

| Metric | Result |
|---|---:|
| Original records | 12 |
| Clean records | 9 |
| Records for review | 3 |
| Duplicate records | 0 |
| Total valid loan amount | ₹4,46,000 |
| Average loan amount | ₹49,555.56 |
| Minimum loan amount | ₹28,000 |
| Maximum loan amount | ₹75,000 |

## 6. Output Files

- `clean_loans.csv` – Contains 9 valid loan records.
- `rejects.csv` – Contains 3 records requiring review.
- `loan_cleaning.ipynb` – Contains the data profiling, cleaning and analysis steps.
- `check_loans.py` – Python validation script.

## 7. Key Findings

- The dataset contains 12 loan applications.
- Nine records have valid positive loan amounts.
- Three records require further review.
- No duplicate records or duplicate loan IDs were found.
- The total valid loan amount is ₹4,46,000.

## 8. Conclusion

This project demonstrates how Python and Pandas can be used to profile, clean and analyse loan application data.

The cleaned dataset is ready for further analysis, while records with data quality issues are retained separately for review.