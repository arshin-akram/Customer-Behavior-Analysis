# 📊 Customer Shopping Behavior Analysis
Customer Shopping Behavior Analysis using Power BI. An interactive dashboard analyzing customer demographics, purchase patterns, revenue trends, subscriptions, discounts, and seasonal behavior to derive business insights and support data-driven decision-making.


### 🔍 Overview

This project analyzes customer shopping behavior for a retail business to uncover patterns that influence purchasing decisions, customer engagement, and revenue generation. The analysis focuses on understanding how factors such as demographics, product categories, discounts, subscriptions, and seasons impact customer behavior. The final insights are presented through an interactive Power BI dashboard and a business presentation.


### 📂 Dataset

The dataset contains customer-level transactional and behavioral data, including:
Customer ID, Age, Gender, Location, Item purchased, Category, Size, Color, Purchase amount, Season, Review rating, Subscription status, Shipping type, Discount applied, Promo code, Payment method, Previous purchases and Purchase frequency

The dataset was provided in CSV format and used as the primary data source for analysis.

### 🛠 Tools & Technologies

Python (Jupyter Notebook) – Data loading, cleaning, exploratory data analysis (EDA)

SQL (MySQL) – Data querying, aggregation, and customer behavior analysis

Power BI – Data modeling, DAX measures, interactive dashboard creation

Gamma (AI Tool) – Used for initial presentation structure and design, followed by manual edits and customization


### 🧪 Project Workflow / Steps

1. Data Loading:
Loaded the CSV dataset into Python using Pandas.

2. Data Cleaning & Preprocessing:
Handled missing values and inconsistencies.
Created derived columns (e.g., purchase frequency in days, customer segments).
Ensured data consistency for analysis.

3. Exploratory Data Analysis (EDA):
Analyzed customer demograrhics and purchase patterns.
Explored relationships between discounts, subscriptions, and spending.
Identified high-performing product categories and customer segments.

4. Data Modeling & SQL Analysis:
Loaded the cleaned dataset into a MySQL database.
Wrote SQL queries to answer key business questions such as:
Revenue by demographics and product categories, Impact of discounts and subscriptions on spending, Customer segmentation and repeat purchase behavior

5. Dashboard Development (Power BI):
Created KPI cards for high-level metrics.
Built interactive visuals for revenue, sales, and customer behavior.
Added slicers and bookmarks for dynamic analysis and better user experience.

6. Reporting & Presentation:
Summarized insights and recommendations in a business presentation and created a PPT using Gamma and refined it manually to align with analysis findings.


### 📊 Power BI Dashboard

The Power BI dashboard provides an interactive view of customer shopping behavior, featuring:

1. KPI cards (Total Customers, Total Revenue, Average Purchase Amount, Average Review Rating)

2. Revenue and sales analysis by product category and age group

3. Customer distribution by subscription status and gender

4. Interactive slicers (Category, Season, Subscription Status, Discount Applied

5. Bookmark navigation to toggle between Revenue and Sales views


### 📈 Key Results & Insights

1. Revenue is driven primarily by young and middle-aged customers, with express shipping users showing higher average purchase values.

2. High-spending customers continue to spend above average even when discounts are applied, indicating low price sensitivity and strong upsell potential.

3. Top-rated and best-selling products consistently generate higher demand, making them ideal candidates for featured promotions and inventory prioritization.

4. Non-subscribers currently generate higher total revenue due to volume, but repeat buyers present a strong opportunity for subscription conversion and recurring revenue.

5. Several products are highly discount-dependent, suggesting the need for optimized pricing strategies such as targeted discounts, bundling, or value-based offers.


### 📌 Conclusion

This project demonstrates an end-to-end data analytics workflow, from raw data processing to business-focused insights and visualization. It showcases skills in Python, SQL, Power BI, and data storytelling, with a strong emphasis on translating data into actionable business decisions.
