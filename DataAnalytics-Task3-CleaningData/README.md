\# Task 3 – Data Cleaning



\## Project Overview

This project focuses on cleaning and preparing the Online Retail dataset as part of the Oasis Infobyte Data Analytics Internship.



The objective is to identify and handle data quality issues, standardise inconsistent values, investigate unusual records, and prepare a clean dataset suitable for further analysis.



\## Dataset Information

\- \*\*Dataset:\*\* Online Retail

\- \*\*Original Records:\*\* 541,909

\- \*\*Original Features:\*\* 8

\- \*\*Final Records:\*\* 536,641

\- \*\*Final Features:\*\* 8



The original Excel dataset (`Online Retail.xlsx`) is used as the input. The cleaned CSV is included in this project folder.



\## Tools and Technologies

\- Python

\- Jupyter Notebook

\- Pandas

\- NumPy

\- Matplotlib

\- Seaborn



\## Data Cleaning Workflow



The project covers the following steps:



1\. \*\*Data Inspection:\*\* Examined the dataset structure, dimensions, column names, data types, and initial data quality.

2\. \*\*Duplicate Removal:\*\* Identified and removed 5,268 duplicate records.

3\. \*\*Missing Value Treatment:\*\* Investigated missing values and handled missing descriptions and customer IDs.

4\. \*\*Data Type Correction:\*\* Converted columns to appropriate data types, including date and customer ID fields.

5\. \*\*Data Standardisation:\*\* Corrected inconsistent descriptions, removed unnecessary whitespace, and standardised StockCode values.

6\. \*\*StockCode and Description Consistency:\*\* Investigated products associated with multiple descriptions and applied corrections where sufficient evidence was available.

7\. \*\*Outlier Investigation:\*\* Used the Interquartile Range (IQR) method to identify potential outliers in Quantity and UnitPrice.

8\. \*\*Negative and Zero Value Analysis:\*\* Investigated negative quantities, negative prices, and zero-price transactions to understand unusual records.

9\. \*\*Final Validation:\*\* Compared the original and cleaned datasets, checking dimensions, missing values, duplicates, data types, and unusual values.



\## Key Results



| Metric | Result |

|---|---:|

| Original Records | 541,909 |

| Final Records | 536,641 |

| Duplicate Records Removed | 5,268 |

| Final Missing Values | 0 |

| Final Duplicate Records | 0 |

| Final Columns | 8 |



Potential IQR outliers were investigated rather than automatically removed or capped, preserving potentially meaningful retail transactions.



\## Project Files



\- `Task 3 Cleaning Data.ipynb` – Complete data cleaning workflow, analysis, and validation.

\- `Online\_Retail\_Cleaned.csv` – Final cleaned dataset exported from the notebook.



\*\*Note:\*\* The original `Online Retail.xlsx` dataset is not included in this repository folder. It is required as the input file to reproduce the notebook workflow. The input file path may need to be updated when running the notebook on another system.



\## Conclusion



The project demonstrates a structured approach to data cleaning, including missing value treatment, duplicate removal, standardisation, consistency checks, outlier investigation, and validation.



The resulting dataset contains 536,641 records across 8 columns, with no missing values or duplicate rows, and is ready for further exploratory data analysis.



\---



\*\*Internship:\*\* Oasis Infobyte  

\*\*Track:\*\* Data Analytics  

\*\*Task:\*\* Task 3 – Cleaning Data

