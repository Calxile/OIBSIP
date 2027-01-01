# House Price Prediction Using Linear Regression

## OASIS INFOBYTE Internship – Data Analytics
**Level 2 | Task 1**

## Project Overview

This project focuses on predicting median house values using **Linear Regression**, a supervised machine learning algorithm.

The analysis uses the California Housing dataset to explore relationships between housing characteristics and median house prices. It covers data exploration, preprocessing, feature selection, model training, evaluation and visualisation.

## Objectives

- Explore and understand the California Housing dataset.
- Perform exploratory data analysis (EDA).
- Analyse correlations between input features and house prices.
- Prepare the dataset for machine learning.
- Build a Linear Regression model to predict house prices.
- Evaluate model performance using MSE, RMSE and R².
- Visualise actual vs. predicted values and analyse residuals.
- Interpret model coefficients and identify limitations.

## Dataset Description

The project uses the **California Housing dataset**, containing 20,640 observations and 8 numerical input features.

| Feature | Description |
|---|---|
| MedInc | Median income in the block group |
| HouseAge | Median house age |
| AveRooms | Average number of rooms |
| AveBedrms | Average number of bedrooms |
| Population | Block group population |
| AveOccup | Average household occupancy |
| Latitude | Geographical latitude |
| Longitude | Geographical longitude |

**Target Variable:** Median house value (`Price`), expressed in units of $100,000.

The dataset contains numerical input features, so one-hot encoding is not required.

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas – Data manipulation
- NumPy – Numerical computations
- Matplotlib – Data visualisation
- Seaborn – Statistical visualisation
- Scikit-learn – Data preprocessing, Linear Regression and model evaluation

## Project Workflow

1. **Data Loading and Inspection:** Loaded the California Housing dataset and examined its structure, data types and descriptive statistics.
2. **Exploratory Data Analysis:** Analysed target distribution, feature relationships and potential outliers.
3. **Correlation Analysis:** Used a correlation heatmap to understand relationships between input features and the target variable.
4. **Feature Selection:** Evaluated feature relationships and retained all eight numerical input features for modelling.
5. **Data Preprocessing:** Checked for missing values and standardised numerical features using StandardScaler.
6. **Train-Test Split:** Divided the dataset into 80% training data and 20% testing data.
7. **Model Training:** Trained a Linear Regression model using the prepared training data.
8. **Model Evaluation:** Evaluated predictions using Mean Squared Error, Root Mean Squared Error and R².
9. **Visualisation and Interpretation:** Compared actual and predicted prices, examined residuals and analysed model coefficients.

## Model Performance

The Linear Regression model achieved the following results:

| Evaluation Metric | Result |
|---|---:|
| Mean Squared Error (MSE) | 0.5125 |
| Root Mean Squared Error (RMSE) | 0.7159 |
| R² Score | 0.6055 |

The model explains approximately **60.55% of the variation** in median house values on the test dataset.

## Key Findings

- Median Income (`MedInc`) showed the strongest positive relationship with median house values.
- Geographical features, particularly latitude, also contributed to housing price predictions.
- The model produced both overpredictions and underpredictions, as observed through residual analysis.
- The dataset's upper house-value cap of approximately $500,000 limits the model's ability to learn from higher-value properties.

## Limitations and Future Improvements

- Linear Regression may not capture complex non-linear relationships in housing data.
- The upper price cap in the dataset can affect predictions for expensive properties.
- Ridge and Lasso Regression could be explored to compare regularised linear models.
- Non-linear algorithms such as Random Forest Regressor could be tested for potentially improved predictive performance.

## Repository Structure

```text
DataAnalytics-Level2-Task1-HousePricePrediction/
│
├── Lvl 2 Task 1 - Predicting House Prices with Linear Regression.ipynb
└── README.md
```

## Conclusion

This project demonstrates the application of exploratory data analysis, data preprocessing and supervised machine learning for house price prediction.

The Linear Regression model provides a baseline for understanding how demographic and geographical housing features relate to median house values. Model evaluation and residual analysis also highlight the importance of understanding prediction errors and dataset limitations.

---

**Internship:** OASIS INFOBYTE  
**Track:** Data Analytics  
**Task:** Level 2 – Task 1: House Price Prediction