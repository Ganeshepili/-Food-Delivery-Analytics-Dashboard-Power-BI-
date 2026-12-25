# -Food-Delivery-Analytics-Dashboard-Power-BI-
End-to-end Power BI dashboard analyzing 200K+ food delivery orders across Bengaluru—covering sales KPIs, restaurant cost tiers, customer churn, and delivery delay impact using DAX, Star Schema modeling, and Python visuals.
# 🍔 Food Delivery Analytics Dashboard (Power BI)

## 📌 Project Overview
This end-to-end **Power BI Business Intelligence project** analyzes food delivery operations (modeled after platforms like Swiggy/Zomato) across **200,000 orders**, **56,250 restaurants**, and **20,000 registered customers** in Bengaluru[cite: 1, 2]. 

The primary goal was to track sales performance, order fulfillment, restaurant cost tiers, and customer retention—specifically testing whether **delivery delays directly drive customer churn**.

---

## 📂 Dataset & Data Model
The project uses a **Star Schema** data model built from a multi-sheet Excel dataset (`dataset.xlsx`) with a dedicated `DateTable` for Time Intelligence calculations:

| Table | Rows | Key Columns |
| :--- | :---: | :--- |
| **Orders** *(Fact)* | 200,000 | `OrderID`, `RestaurantID`, `CustomerID`, `OrderDate`, `OrderValue`, `DeliveryTimeMins`, `OrderStatus`, `Quantity` |
| **Restaurants** *(Dim)* | 56,250 | `RestaurantID`, `name`, `online_order`, `book_table`, `rate`, `votes`, `location`, `cuisines`, `approx_cost(for two people)` |
| **Customers** *(Dim)* | 20,000 | `CustomerID`, `CustomerName`, `City`, `SignupDate`, `CustomerType` |
| **DateTable** *(Dim)* | 1,000 | `Date`, `Year`, `MonthNo`, `MonthName`, `Quarter`, `Day` |

*(Includes an additional `Customer_Delay` analysis table, custom `Dimension Switcher` / `Metric Switcher` tables, and a centralized `ALL_MEASURES` folder organized into: Sales, Time Intelligence, Orders, Customers, Restaurants, Ranking, and Formatting.)*

---

## 📊 Dashboard Pages & Key Metrics

### 1. Orders Overview
* **Total Sales:** ₹165M | **Average Order Value (AOV):** ₹824.57
* **Total Orders:** 200K — **Delivered:** 160K (80.11%) | **Cancelled:** 20K (9.97%) | **Delayed:** 20K (9.91%)
* **Cancelled Revenue Loss:** ₹16M
* **Peak Period:** Q4 2024 (**Dec 2024**) with **MoM Sales Change** of ₹4M
* Tracks *Total Orders vs. PY* and *Total Sales vs. PY* alongside spend-tier revenue breakdowns[cite: 1].

### 2. Customer Analytics
* **Customer Churn Rate:** 16.5% | **Cancellation Rate:** 10.0%
* **PY Sales:** ₹105M | **QoQ Sales Growth:** 9.6% (₹14M change) | **MoM Order Growth:** 2.7%
* Compares **New, Premium, and Returning Customer Revenue**, online vs. offline order sales, and top cuisines using a **custom Python visual** (highlighting North Indian at ₹35.9M, South Indian at ₹14.7M, and Cafe at ₹12.8M)[cite: 3].

### 3. Restaurants Analysis
* **Top Cuisine by Sales:** North Indian | **Top Restaurant:** Cafe Coffee Day
* **Top Revenue Locality:** BTM | **YoY Order Growth:** 56.6%
* **Sales by Cost Tier:** Budget (₹79M / 47.93%), Mid-Range (₹49M / 29.5%), Premium (₹23M / 14.04%), Unknown/Blank (₹13M / 7.92%)
* Includes a monthly sales trend and a detailed restaurant performance table[cite: 4].

### 4. City & Customer Activity Breakdown
* **Top 5 Localities by Sales:** BTM, Koramangala 5th Block, HSR, Whitefield, and JP Nagar
* **Customer Activity Breakdown (Decomposition Tree):** 20,000 Total → **Active:** 11,947 | **At Risk:** 4,747 | **Churned:** 3,306 (8,053 combined At-Risk & Churned)
* **Customer Lifetime Value (CLV):** ₹8,246 | **Avg. Quantity per Order:** 2.50
* **Online Order Restaurant Share:** 58.9% (30K restaurants) | **Online vs. Offline Revenue Diff:** ₹27M[cite: 2].

---

## 💡 Key Business Insights
1. **Delivery Delays Do Not Significantly Drive Churn:** Analyzing customer delay patterns revealed that delivery delays alone had **no major direct impact on customer churn**—retention appears more closely tied to spend tier and overall engagement.
2. **Budget Restaurants Drive Nearly Half of Revenue:** Budget-tier restaurants generated **₹79M (47.93%)** of total sales, far outperforming Mid-Range (29.5%) and Premium (14.04%) segments[cite: 4].
3. **Significant Revenue Recovery Opportunity:** With a **~10% cancellation rate (20K orders)**, reducing cancellations directly addresses **₹16M in lost revenue**[cite: 1].
4. **High Concentration in Key Hubs:** **BTM** leads all localities by a wide margin (over ₹15M in sales), followed by Koramangala 5th Block and HSR[cite: 2].

---

## 🖼️ Dashboard Previews
*(Upload your screenshots to a `screenshots/` folder in your repo and link them here)*
- `screenshots/orders.png`
- `screenshots/customers.png`
- `screenshots/restaurants.png`
- `screenshots/city.png`

---

## 🛠️ Tools & Techniques Used
* **Power BI Desktop** (Data Modeling, Star Schema, Interactive Slicers, Decomposition Tree, KPI Cards)
* **DAX** (Time Intelligence: PY, YoY, QoQ, MoM; Dynamic Switchers; Churn & CLV Measures)
* **Power Query** (Data Cleaning & Transformation)
* **Python Visuals** (Custom KPI/Cuisine breakdown chart)
