readme_content = """# Target Brazil: E-Commerce Business Intelligence Analysis

An in-depth SQL and Python-based Business Intelligence analysis of Brazilian E-Commerce data (2016–2018). This project explores customer demographics, ordering trends, seasonality, regional delivery performance, freight dynamics, and payment methods to provide actionable recommendations for business growth and operational optimization.

---

## 📋 Project Overview
- **Project Domain:** Data Analytics | SQL | Business Intelligence
- **Dataset Span:** September 2016 – October 2018
- **Prepared By:** Utkarsh Arora
- **Mentored By:** Tarang Sir
- **Database Engine:** SQLite3

---

## ⚙️ Tech Stack & Libraries
- **Language:** Python 3
- **Database:** SQLite (embedded via `sqlite3`)
- **Data Manipulation:** `pandas`
- **Data Loading:** `google.colab.files`

---

## 🗺️ Database Schema & Architecture
The project operates on a relational database mapping 8 core entities:
- `customers`: Unique customer IDs, zip codes, cities, and states.
- `sellers`: Seller identifiers and geographic locations.
- `orders`: Order statuses, tracking timestamps (purchase, approval, delivery, estimation).
- `order_items`: Products purchased, quantities, unit prices, and freight costs.
- `products`: Product descriptions, categories, dimensions, and weights.
- `payments`: Payment methods (Credit Card, UPI, Debit Card, Voucher) and installment terms.
- `reviews`: Customer review ratings and timestamps.
- `geolocation`: Zip codes mapping to precise coordinates.

---

## 🔍 Key Insights & Analysis Steps

### 1. Initial Exploration
- **Dataset Scale:** Evaluated **99,441 unique orders** across **4,119 distinct cities** spanning **27 Brazilian states**.
- **Operational Timeline:** The dataset captures transactions starting from **2016-09-04** through **2018-10-17**.

### 2. Temporal & Seasonality Trends
- **Annual Growth:** Order volume surged from **329 orders in 2016** to **45,101 in 2017**, and reached **54,011 by late 2018**.
- **Daily Habits:** Customers primarily place orders during the **Afternoon (12:00 - 17:59)** with **38,361 orders**, closely followed by **Night (18:00 - 23:59)** with **34,100 orders**.

### 3. Economic Impact & Regional Breakdown
- **Top Revenue Driver:** São Paulo (`SP`) represents the largest share of transactional volume with over **5.06M BRL in total sales**, keeping the lowest average freight cost (**15.12 BRL**).
- **High-Cost Regions:** Northern states like Roraima (`RR`) and Paraíba (`PB`) suffer from the highest average freight costs (**43.09 BRL**).
- **Exceptional Growth:** Total order payment values between January–August grew by **136.98%** from 2017 to 2018.

### 4. Shipping & Delivery Logistics
- **Delivery Efficiency:** The overall average delivery time is **12.56 days**, arriving on average **11.18 days before the estimated date**.
- **Performance Extremes:** São Paulo (`SP`) holds the fastest delivery turnarounds (**8.76 days**), while Roraima (`RR`) experiences the slowest average delivery times (**29.39 days**).

### 5. Payment Preferences
- **Credit Dominance:** Credit Card is the most preferred payment type, with customers heavily utilizing **1-installment structures (49,060 orders)**, followed by **2, 3, and 10 installments** to finance purchases.

---

## 🚀 Key Business Recommendations
1. **Optimize Logistical Bottlenecks:** Direct regional supply partnerships to northern states (RR, AP, AM) to combat high delivery times (>24 days).
2. **Freight Subsidies / Localized Distribution:** Implement regional distribution hubs outside São Paulo to lower the steep freight costs (up to 43.09 BRL) currently experienced in states like RR, PB, and RO.
3. **Targeted Regional Campaigns:** Launch targeted marketing campaigns in states with minimal customer penetration to diversify revenue sources.
4. **Maintain SP Standards:** Benchmark SP’s highly efficient 8.76-day fulfillment system and standardize its best practices nationally.
"""

with open('README.md', 'w', encoding='utf-8') as f:
    f.write(readme_content)

print("README.md file written successfully!")
