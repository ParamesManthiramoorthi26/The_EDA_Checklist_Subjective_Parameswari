# The EDA Checklist - Subjective

**Student Name:** Parameswari Manthiramoorthi  

## Problem Statement
You are a data analyst at a retail company. Your manager has provided a dataset containing daily sales records across multiple product categories and cities. The goal of this assignment is to perform a basic Exploratory Data Analysis (EDA) to understand the dataset structure, handle missing values, identify outliers, and visualize key patterns before drawing any conclusions.  

---

## Steps Completed

### Task 1 — Inspect & Handle Missing Values
- Printed the shape of the DataFrame (200 rows, 6 columns).  
- Displayed data types of all columns.  
- Counted missing values in each column:  
  - `order_value` → 14 missing (7%)  
  - `delivery_days` → 10 missing (5%)  
  - `rating` → 32 missing (16%)  
- Calculated the percentage of missing values for each column.  

### Task 2 — Summarize & Visualize
- Generated summary statistics using `df.describe()`.  
- **Observations from summary:**  
  - `order_value` has a minimum of 204.0 and a maximum of 95,000.0, indicating potential outliers.  
  - `order_id` and `delivery_days` have relatively normal ranges and distributions.  
- Plotted a histogram for `order_value` showing a right-skewed distribution with a few extremely large orders.  
- Plotted a box plot for `delivery_days` confirming no significant outliers.  

### Task 3 — Correlation Analysis
- Computed the correlation matrix for numerical columns:  
  - `order_value` and `delivery_days` show a slight positive correlation (0.14), suggesting that higher-value orders may take slightly longer to deliver.  
  - Other column pairs show almost no correlation.  
- Plotted a heatmap of the correlation matrix with annotated values for better visualization.  

---

## Key Insights
1. `order_value` contains extreme outliers which may affect mean-based calculations; further inspection or outlier handling may be required.  
2. `delivery_days` is consistent across orders, with no extreme deviations.  
3. The slight positive correlation between `order_value` and `delivery_days` may indicate that larger orders require longer delivery times.  

---

**Tools & Libraries Used:**  
- Python (`pandas`, `numpy`)  
- Data Visualization (`matplotlib`, `seaborn`)  

**Note:** All cells in the notebook are fully executed and display output for clarity.
