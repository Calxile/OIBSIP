# Retail Sales Exploratory Data Analysis (EDA)

## About the Project

This project was completed as part of the **Oasis Infobyte Data Analytics Internship – Level 1, Task 1**.

The objective is to perform Exploratory Data Analysis (EDA) on an e-commerce sales dataset to identify sales trends, examine order-record demographics, analyze product performance, and understand relationships between numerical variables.

## Dataset Overview

- **Dataset:** Ecommerce_PowerBI_20000_Rows.csv
- **Records:** 20,000
- **Columns:** 18
- **Period:** January 2024 – December 2025
- **Missing Values:** No missing values were identified during initial inspection.

The dataset includes order dates, shipping dates, gender, age, product categories, product names, quantities, sales, profit, discounts, ratings, locations, payment modes, and order statuses.

## Tools and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Analysis Performed

1. Dataset loading and initial inspection.
2. Data type, missing value, and duplicate checks.
3. Additional data exploration and validation.
4. Descriptive statistics: mean, median, mode, and standard deviation.
5. Monthly and quarterly sales trend analysis.
6. Age-group and gender distribution analysis.
7. Top 10 and bottom 10 products based on units sold.
8. Recorded sales comparison across product categories.
9. Correlation analysis of numerical variables.
10. Order status distribution and recorded sales analysis by status.

## Key Findings

- Electronics recorded the highest sales among the product categories, while Books recorded the lowest.
- Sales and Profit showed a strong positive correlation (approximately 0.92645).
- Discount and Sales showed a very weak negative correlation (approximately -0.05147).
- Age and Rating showed a negligible linear relationship.
- Delivered orders accounted for the largest number of order records.
- Cancelled and returned orders also contained positive recorded sales values.

## Business Recommendations

- Review category-level performance when planning inventory allocation.
- Use monthly and quarterly sales trends to support demand forecasting.
- Consider product-level demand when planning stock replenishment.
- Investigate cancelled and returned orders to identify potential operational issues.
- Monitor customer ratings to identify opportunities to improve customer experience.

## Project Files

| File | Description |
|---|---|
| `Task 1 EDA on Sales Dataset.ipynb` | Jupyter Notebook containing the analysis, visualizations, and observations. |
| `Ecommerce_PowerBI_20000_Rows.csv` | Dataset used for the analysis. |

## Important Notes

Sales values are described as **recorded sales** because cancelled and returned orders also contain positive Sales values. They should not automatically be interpreted as confirmed realized revenue.

Age and gender visualizations represent order-record distributions and should not be interpreted as verified unique-customer demographics.

---

**Internship:** Oasis Infobyte – Data Analytics  
**Task:** Level 1 – Task 1: Retail Sales EDA
