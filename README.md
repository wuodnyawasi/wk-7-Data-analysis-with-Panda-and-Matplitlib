## README
## Assignment Overview

This project demonstrates data loading, cleaning, analysis, and visualization using Python’s pandas, matplotlib, and seaborn libraries. The goal is to explore an orders dataset (orders.csv), compute basic statistics, and visualize key insights through various plot types.

# Steps Performed
# 1. Data Loading and Cleaning

Loaded the dataset using pandas with error handling to catch missing files.

Dropped rows with missing essential fields (e.g., OrderID, CustomerName, Product, Category, Quantity, Price, OrderDate).

Converted the OrderDate column to datetime format, dropping rows where conversion failed.

# 2. Basic Data Exploration

Displayed the first few rows to inspect the dataset structure.

Checked data types and counted missing values in each column.

Added a new Total column, calculated as Quantity * Price.

# 3. Data Analysis

Computed descriptive statistics (mean, median, std, etc.) for numerical columns (Quantity, Price, Total).

Grouped data by Category to find the average order total per category.

Identified top countries by total sales.

# 4. Data Visualization

Created four main plots to visualize different aspects of the data:

Line Chart: Shows total sales over time (monthly), revealing trends and possible seasonality.

Bar Chart: Compares average order totals across product categories.

Histogram: Displays the distribution of order totals, highlighting common order sizes and outliers.

Scatter Plot: Examines the relationship between quantity ordered and price per unit, colored by category.

All plots include descriptive titles, axis labels, and legends for clarity.

# Key Findings

Total sales show a noticeable dip from June to July, suggesting potential seasonality or other factors affecting sales.

Electronics category has the highest average order total, followed by Furniture, while Stationery has lower average sales.

The order total distribution is right-skewed, with many small orders and some large outliers.

Scatter plots reveal that higher-priced items (Electronics, Furniture) are typically ordered in smaller quantities, indicating premium products.

# Notes

The code includes error handling to manage missing files or data issues gracefully.

Seaborn styling is used to enhance plot aesthetics.

The dataset (orders.csv) should be located in the same directory as the script/notebook for successful loading.

# How to Run

Ensure you have pandas, matplotlib, and seaborn installed (pip install pandas matplotlib seaborn).

Place the orders.csv file in the working directory.

Run the Jupyter notebook or Python script to execute the analysis and visualize the results.