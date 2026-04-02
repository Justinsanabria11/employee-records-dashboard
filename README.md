# Employee Records Dashboard

A data cleaning and analysis project using an HR employee dataset. The work covers cleaning raw data with Python/pandas, querying it with SQL, producing charts, and exporting a clean CSV ready for Excel pivot table dashboards.

## Dataset

[HR Employee Dataset — Kaggle](https://www.kaggle.com/datasets/justinlimyin/hr-employee-dataset)

- 3,400 employee records
- Columns include: Department, Job Role, Gender, Age, Monthly Income, Years at Company, Performance Rating, Attrition, Overtime, and more

## Tools Used

- Python 3
- pandas — data cleaning and transformation
- SQLite — SQL queries via Python's built-in `sqlite3` module
- matplotlib — charts
- Excel / Google Sheets — pivot table dashboard (using exported `hr_cleaned.csv`)
- Jupyter Notebook

## What I Did

**Data Cleaning**
- Removed duplicate rows
- Standardized text formatting across columns
- Filled missing salary values using job-role medians
- Created salary bands and an attrition flag column

**SQL Queries**
- Headcount and average salary by department
- Attrition rate by department
- Salary range summary by job role
- Overtime vs. attrition comparison
- Employees with no promotion in 5+ years

**Visualizations**
- Headcount by department
- Average salary by department and job role
- Attrition rate by department (with average benchmark line)
- Gender breakdown
- Overtime vs. attrition rate comparison

## Key Findings

1. Employees who work **overtime leave at a significantly higher rate** than those who don't.
2. **Sales has the largest headcount** but also carries one of the higher attrition rates.
3. Several departments have a high share of employees with **no promotion in 5+ years**.
4. Some mid-level roles show wide salary ranges, suggesting **pay inconsistency**.

## How to Run

```bash
pip install pandas matplotlib jupyter
jupyter notebook analysis.ipynb
```

The notebook also exports `data/hr_cleaned.csv` which can be opened directly in Excel to build pivot tables.

---

*Project by Justin Sanabria — [Portfolio](https://justinsanabria11.github.io/portfolio)*
