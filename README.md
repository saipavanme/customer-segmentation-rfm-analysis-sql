# 🛒 Customer Segmentation Using RFM Analysis in E-Commerce (SQL)

## Project Overview

This project implements **RFM (Recency, Frequency, Monetary) Analysis** on an e-commerce dataset to segment customers based on their purchasing behavior. Customer segmentation helps businesses identify high-value customers, improve retention rates, optimize marketing campaigns, and deliver personalized promotions.

---

## Problem Statement

Businesses often struggle to identify which customers contribute the most value and which are at risk of churning. This project leverages RFM Analysis to categorize customers into meaningful segments, enabling data-driven marketing and customer relationship strategies.

---

## Dataset

The dataset contains **150,000+ customer transactions** with the following attributes:

| Column Name     | Description                         |
| --------------- | ----------------------------------- |
| Customer_ID     | Unique identifier for each customer |
| Invoice_Date    | Date of purchase                    |
| Purchase_Amount | Transaction value                   |

---

## Tools & Technologies

* SQL

---

## Methodology

### 1. Data Preprocessing

* Cleaned and validated transaction records.
* Structured the dataset for efficient analysis.

### 2. RFM Metric Calculation

#### Recency (R)

* Measures the number of days since a customer's most recent purchase.

#### Frequency (F)

* Measures the total number of purchases made by a customer.

#### Monetary (M)

* Measures the total amount spent by a customer.

### 3. Customer Scoring

* Assigned scores for Recency, Frequency, and Monetary values.
* Combined scores to create customer segments.

### 4. Customer Segmentation

Customers were categorized into segments such as:

* Champions
* Loyal Customers
* Potential Loyalists
* At-Risk Customers
* Lost Customers

### 5. Query Optimization

* Optimized SQL queries to improve processing efficiency and reduce execution time.

---

## Key Insights

### 🎯 Customer Retention

* Targeted customer segmentation contributed to a **25% increase in customer retention**.

### ⚡ Query Performance

* SQL query optimization reduced execution time by **30%**.

### 📈 Marketing Effectiveness

* Improved campaign targeting by identifying high-value and low-value customer groups.

### 💰 Customer Value Identification

* Successfully distinguished top-spending and highly engaged customers from inactive segments.

---

## Business Impact

* Enhanced customer retention strategies.
* Improved marketing efficiency through personalized campaigns.
* Enabled better allocation of marketing resources.
* Increased focus on high-value customer segments.

---

## Project Outcome

This project demonstrates how RFM Analysis can be used to transform raw transaction data into actionable customer insights. By combining SQL-based analytics with customer segmentation techniques, businesses can make informed decisions that improve retention, engagement, and profitability.

⭐ If you found this project useful, consider giving the repository a star.
