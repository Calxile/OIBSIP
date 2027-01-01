# Customer Segmentation Analysis using RFM and K-Means Clustering

## Project Overview

This project performs customer segmentation on the Online Retail dataset using **RFM (Recency, Frequency, Monetary) Analysis** and **K-Means Clustering**.

The objective is to identify distinct customer groups based on their purchasing behaviour and derive actionable insights that can support targeted marketing strategies, customer retention and business growth.

## Dataset

- **Dataset:** Online Retail Dataset
- **Source:** UCI Machine Learning Repository
- **File:** `Online_Retail_Cleaned.csv`
- **Original dataset:** Online Retail.xlsx

**Dataset Reuse:** The cleaned dataset generated during OASIS INFOBYTE Data Analytics Task 3 (Data Cleaning) is reused in this project. The data-cleaning process was not repeated. Instead, the existing cleaned dataset was further prepared for customer-level RFM analysis.

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

1. **Data Loading and Inspection:** Loaded the previously cleaned dataset and examined its structure and columns.
2. **Data Preparation:** Filtered out cancellation invoices, non-positive quantities, non-positive prices and transactions with unknown customer IDs.
3. **RFM Analysis:** Calculated Recency, Frequency and Monetary values for each customer.
4. **Data Transformation:** Applied logarithmic transformation and StandardScaler to prepare the RFM features for clustering.
5. **Optimal Cluster Selection:** Used the Elbow Method to determine a suitable number of clusters.
6. **K-Means Clustering:** Applied K-Means with four clusters to group customers based on their purchasing behaviour.
7. **Cluster Profiling:** Analysed the RFM characteristics of each cluster and assigned meaningful customer segment labels.
8. **Business Insights:** Developed marketing recommendations based on the identified customer segments.

## Key Results

- **Transaction records analysed:** 392,692
- **Unique customers segmented:** 4,338
- **Number of clusters:** 4

### Identified Customer Segments

| Customer Segment | Customers | Description |
|---|---:|---|
| At-Risk Customers | 1,633 | Customers with relatively high recency and low purchasing activity. |
| Recent Low-Spending Customers | 817 | Customers who purchased recently but have relatively low frequency and spending. |
| Regular Customers | 1,194 | Customers with moderate purchasing frequency and monetary value. |
| High-Value Loyal Customers | 694 | Customers with recent activity, high purchase frequency and high monetary value. |

## Business Recommendations

- **At-Risk Customers:** Implement re-engagement campaigns and personalised offers to encourage repeat purchases.
- **Recent Low-Spending Customers:** Use personalised recommendations and repeat-purchase incentives to increase customer spending.
- **Regular Customers:** Introduce loyalty programmes and cross-selling campaigns to strengthen customer relationships.
- **High-Value Loyal Customers:** Prioritise customer retention through VIP rewards, exclusive offers and personalised experiences.

## Repository Contents

```text
DataAnalytics-Task2-CustomerSegmentation/
│
├── Task 2 Customer Segmentation Analysis.ipynb
├── Online_Retail_Cleaned.csv
└── README.md
```

## Conclusion

RFM analysis combined with K-Means clustering helped identify four distinct customer segments based on historical purchasing behaviour. The results provide useful insights into customer value and engagement, allowing businesses to develop more focused marketing and retention strategies.