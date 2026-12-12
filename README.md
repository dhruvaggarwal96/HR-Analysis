# HR Analytics — Employee Attrition Analysis

A Python and pandas portfolio project exploring employee attrition, compensation, job satisfaction, performance, tenure, demographics, and department-level patterns.

## Project overview

The notebook performs exploratory data analysis on the included HR dataset. It examines data quality, monthly income, attrition rates, departments, job roles, education fields, satisfaction measures, tenure, and employee demographics using pandas, NumPy, Matplotlib, and Seaborn.

> **Data disclaimer:** This is an educational/sample HR dataset. The findings are descriptive associations, not causal conclusions, and should not be used alone for employment decisions.

## Dataset

- **File:** `HR_Analytics.csv`
- **Raw rows:** 1,480
- **Columns:** 38
- **Duplicate rows found:** 7 exact duplicates
- **Rows analyzed after deduplication:** 1,473
- **Missing values:** 57, all in `YearsWithCurrManager`
- **Attrition records:** 238 Yes, 1,242 No

The notebook removes exact duplicate rows before analysis. Missing `YearsWithCurrManager` values are retained as missing; pandas excludes them from calculations that use that field. No unsupported values were found in the fixed-value fields `EmployeeCount`, `StandardHours`, or `Over18`.

## Key analysis areas

- Overall and department-level attrition rates
- Attrition by job role, education field, gender, age, income, and tenure
- Monthly income distributions and outlier inspection using the IQR method
- Correlations among numeric variables
- Department, job-role, and demographic comparisons
- Satisfaction, performance, work-life balance, promotion, and commute measures

## Tools and techniques

Python, pandas, NumPy, Matplotlib, Seaborn, exploratory data analysis, data cleaning, duplicate detection, missing-value profiling, groupby aggregations, filtering, correlation analysis, and IQR-based outlier inspection.

## How to run

1. Open `Day-55 & 56 HR Analysis.ipynb` in Jupyter Notebook, JupyterLab, or VS Code.
2. Keep `HR_Analytics.csv` in the same directory as the notebook.
3. Run the cells from top to bottom.

The `.ipynb_checkpoints` directory is generated automatically by Jupyter and is excluded through `.gitignore`.

## CV-ready summary

Performed exploratory HR analytics on 1,480 employee records using Python, pandas, NumPy, Matplotlib, and Seaborn. Cleaned duplicate records, profiled missing data, analyzed attrition by department, role, demographics, income, satisfaction, and tenure, and used grouped metrics, correlations, and IQR-based outlier analysis to identify workforce patterns.
