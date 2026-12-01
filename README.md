# 🍕 Pizza Sales Performance & Business Intelligence Report (Power BI)

## 📌 Problem Statement
### KPI's Requirement
We need to analyze key indicators for our pizza sales data to gain insights into our business performance. Specifically, we want to calculate the following metrics:

1. Total Revenue
2. Average Order Value
3. Total Pizza Sold
4. Total Order
5. Average Pizzas Per Order

### CHART Requirement
We would like to visualize various aspects of our pizza sales data to gain insights and understand key trends. We have identified the following requirements for creating charts:

1. Daily Trend for Total Order
2. Monthly Trend for Total Orders
3. Percentage of sales by Pizza Category
4. Percentage of sales by Pizza Size
5. Total Pizzas Sold by Pizza Category
6. Top 5 Best Sellers by Revenue, Total Quantity and Total Orders
7. Bottom 5 Best Sellers by Revenue, Total Quantity and Total Orders

## 📌 Project Overview
This interactive Power BI report analyzes full-year pizza sales data (January 2015 – December 2015) to uncover revenue drivers, customer ordering patterns, seasonal demand trends, and product-level performance. Designed as a two-page executive dashboard, it enables stakeholders to track core KPIs and identify top-performing and underperforming menu items.


---

## 🎯 Key Performance Indicators (KPIs)
* **Total Revenue:** $817.86K
* **Total Orders:** 21K
* **Total Pizzas Sold:** 50K
* **Average Order Value (AOV):** $38.31
* **Average Pizzas Per Order:** 2.32

---

## 📊 Dashboard Structure & Visuals

### Page 1: Executive Home & Sales Trends
![Home Dashboard](dashboard_home.png)
* **Daily Order Trend:** Column chart highlighting order volume across days of the week.
* **Monthly Order Trend:** Area/line chart tracking seasonal fluctuations across all 12 months.
* **Category & Size Breakdown:** Donut charts displaying revenue share by Pizza Category and Pizza Size.
* **Volume by Category:** Funnel chart comparing total units sold across Classic, Supreme, Veggie, and Chicken categories.
* **Interactive Slicers:** Filter dynamically by **Pizza Category** and **Order Date Range**.

### Page 2: Best & Worst Sellers Analysis
![Best and Worst Sellers](dashboard_best_worst.png)
* **Top 5 Pizzas:** Ranked horizontal bar charts comparing bestsellers across **Revenue**, **Quantity Sold**, and **Total Orders**.
* **Bottom 5 Pizzas:** Ranked horizontal bar charts identifying lowest-performing items across **Revenue**, **Quantity Sold**, and **Total Orders**.
* **Seamless Navigation:** Custom page navigation buttons (`Home` and `Best/Worst Seller`) for quick executive switching.

---

## 💡 Key Business Insights
1. **Peak Ordering Days:** Order volume builds steadily through the week and peaks on **Fridays (3.5K orders)** and **Saturdays (3.2K orders)**, particularly during evening hours.
2. **Seasonal Peaks:** **July (1,935 orders)** and **January (1,845 orders)** record the highest monthly order volumes, while February, September, October, and December see noticeable dips.
3. **Category Dominance:** The **Classic** category drives the highest share of sales (**26.91%**) and unit volume (**15K pizzas sold**), followed by Supreme (**25.46%**) and Chicken (**23.96%**).
4. **Size Preference:** **Large** pizzas account for nearly half of all revenue (**45.89%**), followed by Medium (**30.49%**) and Regular (**21.77%**), whereas XX-Large contributes minimally.
5. **Product Leaders:** **The Thai Chicken Pizza** generates the highest revenue (**$43K**), while **The Classic Deluxe Pizza** leads in both total quantity sold (**2.5K**) and total orders (**2.3K**).
6. **Underperformers:** **The Brie Carre Pizza** consistently ranks last across revenue (**$12K**), quantity sold (**490 units**), and total orders (**480 orders**), signaling an opportunity for menu optimization or promotional bundling.

---

## 🛠️ Tools & Techniques Used
* **Power Query:** Data cleaning, data type standardization, extracting day/month names from order dates, and handling null/duplicate records.
* **Data Modeling:** Structured relational schema optimized for fast slicer filtering and cross-filtering.
* **DAX (Data Analysis Expressions):** Created custom measures for Total Revenue, Total Orders, Total Pizzas Sold, Average Order Value, and Average Pizzas per Order.
* **UI/UX Design:** Custom canvas background, dynamic page navigation buttons, KPI cards with custom icons, and conditional color formatting to highlight top and bottom performers.

---

## 🚀 How to Use This Project
1. Download the `.pbix` file from this repository.
2. Open it in **Microsoft Power BI Desktop**.
3. Use the **Pizza Category** dropdown and **Date Range** slider in the top header to slice metrics, or toggle between the **Home** and **Best/Worst Seller** tabs on the left navigation pane.


![Home Dashboard](dashboard_home.png)
![Best and Worst Sellers](dashboard_best_worst.png)
