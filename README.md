# Cafe-Sales-Data-Analysis
☕ Café Sales Data Analysis


📌 Project Overview

This project performs an end-to-end Exploratory Data Analysis (EDA) on a real-world café sales dataset (1,500+ transaction records across 18 attributes). The primary goal is to transform raw, messy transactional data into actionable business insights that help optimize staffing schedules, inventory management, and revenue growth.

🎯 Business Objectives

• Data Cleaning & Standardization: Resolve duplicate entries, missing values, zero/negative pricing anomalies, and inconsistent date formats.
• Peak Traffic & Sales Trends: Identify the busiest hours of the day and peak weekdays to align staff shifts with customer demand.
• Product & Category Performance: Determine top-selling items and highest-revenue products across categories (Coffee, Bakery, Sandwich, Tea, Dessert).
• Order Channel & Value Segmentation: Compare revenue shares across Dine-in, Takeaway, and Delivery orders, and classify transactions into Low, Medium, and High-value tiers.

🛠️ Tools & Technologies Used

• Python: Core programming language for data processing and analysis.
• Pandas & NumPy: Data cleaning, transformation, percentile-based order segmentation, and aggregation.
• Matplotlib: Custom visualizations including sales distribution histograms, boxplots, and trend charts.
• Jupyter Notebook: Interactive development and documentation.

🧹 Data Cleaning & Preprocessing Steps

1. Deduplication & Null Handling: Removed duplicate records and blank rows, and imputed or filtered missing values appropriately.
2. Data Type & Format Standardization: Fixed inconsistent date formats, resolved column mismatches, and standardized categorical text fields.
3. Anomaly Validation: Checked and corrected zero or negative values in selling price and cost columns.
4. Feature Engineering: Extracted hourly and weekday time features and segmented Net_Sales into Low, Medium, and High tiers using 33rd and 67th percentile thresholds.

📊 Key Insights & Findings

• Peak Business Hours: Customer traffic and revenue peak around [Insert Busiest Hour, e.g., 10:00 AM – 12:00 PM], with [Insert Busiest Weekday] generating the highest order volume.
• Top-Performing Products: [Insert Top Product] led overall revenue, while [Insert Top Category] contributed the largest share of total sales.
• Order Channel Breakdown: [Insert Top Channel, e.g., Dine-in / Takeaway] accounted for [X%] of total revenue, outperforming other order modes.
• Customer Spend Distribution: 25% of orders fell below ₹140 (Low Value), while high-value orders (top 33%) drove the majority of profit margins.

💡 Business Recommendations

• Staffing Optimization: Increase barista and counter staff during peak morning/afternoon rush hours and on high-traffic weekdays.
• Inventory Management: Prioritize stock levels for top-selling items ahead of peak days to prevent stockouts and reduce waste on slower-moving items.
• Promotional Bundling: Introduce combo offers (e.g., pairing Coffee with Bakery/Dessert items) during off-peak hours to boost Average Order Value (AOV).

📂 Repository Structure

Show Code

🚀 How to Run This Project

1. Clone the repository:bash
git clone https://github.com/yourusername/Cafe-Sales-Data-Analysis.git
Use code with caution.
2. Install required libraries:bash
pip install pandas numpy matplotlib jupyter
Use code with caution.
3. Launch Jupyter Notebook and open the files in the notebooks/ folder:bash
jupyter notebook
Use code with caution.

<img width="1361" height="736" alt="sales dashboard" src="https://github.com/user-attachments/assets/a86dc9bf-598c-4254-aa05-5b01321b73de" />
