# ☕ Cafe Sales Performance Analysis

![Cafe Sales Dashboard](cafe%20sales/cafe_sales_dashboard.jpeg)

## 📌 Project Overview
This project analyzes 1,500 cafe transactions to uncover revenue drivers, product profitability, customer behavior, and peak sales periods using Python.

## 🛠️ Tools & Libraries Used
* **Python** (Pandas, NumPy) – Data cleaning, feature engineering, and statistical analysis
* **Matplotlib** – Data visualization and KPI dashboard creation

## 🧹 Data Cleaning & Preparation
* Removed 8 duplicate transaction records to prevent double counting (final dataset: 1,500 rows, 14 columns).
* Handled missing values in `Payment_Method` and `Customer_Type` by labeling them as `"Unknown"`.
* Engineered new features including `Total_Cost_INR`, `Profit_INR`, `Month_name`, and `Hour`.

## 📊 Key Business Insights
* **Overall Financials:** Generated **₹366,416** in total net revenue with **₹218,358** in net profit (**59.59%** profit margin).
* **Top Categories & Products:** **Coffee** is the highest-earning category (₹119,211), while **Paneer Sandwich** is the top-selling product by revenue (₹27,363).
* **Payment & Order Trends:** **UPI** dominates payments (49.61% of revenue), and **Dine-in** is the most popular order type (47.47% of orders).
* **Peak Timing:** Sales peak during the afternoon at **2:00 PM (Hour 14)**, with **Thursday** being the busiest day of the week and **February** the highest-grossing month (₹35,160.50).

## 🚀 How to Run
1. Download `cafe_sales_analysis.ipynb` and `Cafe_Sales_Dataset.csv` from the `cafe sales` folder into the same directory.
2. Open the notebook in Jupyter Notebook or VS Code and run all cells.

