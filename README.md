# 🏨 Azerbaijan Hotel Industry: Financial Analytics & ML Forecasting

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Pandas](https://img.shields.io/badge/Pandas-Data_Manipulation-150458.svg)
![Scikit-Learn](https://img.shields.io/badge/Scikit_Learn-Machine_Learning-F7931E.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

## 📌 Project Overview
This project provides a comprehensive, data-driven analysis of the financial performance of the hospitality sector in Azerbaijan over a 24-year period (2001–2024). It explores revenue streams, operational expenses, and profitability margins. Furthermore, it leverages Machine Learning regression models to extrapolate and forecast total industry revenue through the year 2030.

## 📊 Dataset Context
The data utilizes macroeconomic financial indicators of hotels and similar facilities in Azerbaijan, measured in thousands of AZN. 
*   **Revenues:** Total Revenue, Room Sales, Food Services, Health Services, Miscellaneous.
*   **Expenses:** Total Expenses, Fuel & Energy, Food & Beverage, Salaries, Utilities, Rent, Taxes, and Maintenance.

## 🔍 Key Features & Workflow

### 1. Data Engineering & EDA
*   **Data Cleaning:** Translated local features to English, handled missing values (imputed NaNs), and standardized data types.
*   **Feature Engineering:** Engineered new financial KPIs including `Profit`, `Profit_Margin`, `Revenue_Growth`, and `Expense_Ratio` to analyze sector health.
*   **Visualizations:** Generated correlation heatmaps, year-over-year categorical bar charts, and revenue composition pie charts using `matplotlib` and `seaborn`.

### 2. Machine Learning Evaluation
To fit the historical data, multiple regression algorithms were evaluated using an 80/20 train-test split:
*   Linear Regression
*   Ridge & Lasso Regression
*   Random Forest Regressor
*   Gradient Boosting Regressor

🏆 **Historical Fit Result:** The **Gradient Boosting Regressor** achieved the highest $R^2$ score (~0.896), successfully explaining almost 90% of the historical variance.

### 3. Future Forecasting (2025–2030)
*   **The Extrapolation Problem:** While Gradient Boosting proved best for historical interpolation, tree-based models fundamentally struggle with time-series extrapolation outside of their training range.
*   **The Solution:** Implemented a **Polynomial Linear Regression (Degree=2)** pipeline to accurately capture the non-linear upward trajectory of the industry and project continuous revenue growth up to 2030.

## 📈 Key Insights
1. **Dominance of Room Sales:** Consistently constitutes the vast majority of revenue (e.g., 65.5% in 2024), followed by Food & Catering (24.5%).
2. **The 2020 Pandemic Dip:** A sharp, significant drop in all metrics is clearly visible in 2020, accurately reflecting the global impact of COVID-19.
3. **Robust Recovery:** Post-2020 data shows a V-shaped recovery with accelerated growth leading into a historical peak in 2024.
4. **Stable Margins:** Despite rising operational costs (salaries, food, energy), profit margins have remained relatively consistent, indicating proportional industry scaling.

## 🚀 How to Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/makoryne/Hotel-Industry-Financial-Analysis.git
   cd Hotel-Industry-Financial-Analysis

2. Install the required dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn

3. Open the Jupyter Notebook:
```bash
   jupyter notebook ML_Project.ipynb
