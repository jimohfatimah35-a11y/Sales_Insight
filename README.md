# **Sales & Customer Insight Analysis**

## **Table of Content**
1. [INTRO](#introduction)
2. [OBJECTIVE](#objective-of-my-analysis)
---

### **Introduction**
This project analyzes sales and customer data to uncover valuable insights that support better business decisions.
Using Excel and Python, it explores revenue patterns, customer segments, and product performance.
The analysis helps businesses understand sales trends, identify high-performing products, and make data-informed decisions to boost profitability and customer satisfaction.

The final deliverable includes an interactive Excel dashboard that displays KPIs such as total revenue, sales growth, top products, and regional performance.

### **Objective of my Analysis**
1. To clean and prepare sales & customer dataset for analysis.\
*`Pandas` will be used here.*

2. To determine business performance metrics.\
**These includes:**
    - Month-to-month Growth
    - Average Order Value(AOV)
    - Top 5 performing products
    - Regional Customer Distribution

3. To visualize key insights using charts.
    - `Matplotlib`

4. To summarize findings and KPIs then save and export cleaned data.
```Python
print("=== Key Insights ===")
print("Total Sales:", df['sales'].sum())
print("Average Order Value:", round(avg_order_value, 2))
print("Month-to-Month Growth Rates (%):")
print(growth_rate)
```

5. To design a dashboard that visualizes KPIs such as revenue growth, customer retention, and top-performing products.\
*`Microsoft Excel` will be used.*