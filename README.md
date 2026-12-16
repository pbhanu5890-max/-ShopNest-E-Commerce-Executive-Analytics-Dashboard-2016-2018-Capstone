# 🛒 ShopNest E-Commerce Executive Analytics Dashboard (2016–2018) PBIX in releases.

🛒 ShopNest E-Commerce Executive Analytics Dashboard (2016–2018)

**Tech Stack:** `Microsoft Power BI` • `Power Query (M)` • `DAX` • `Star Schema Modeling`

## 📌 Project Overview
An end-to-end Business Intelligence solution analyzing **100K+ e-commerce orders** across the **ShopNest Store (2016–2018)**. Designed with a modern glassmorphic executive UI, this dashboard tracks revenue scaling, last-mile delivery efficiency, payment preferences, customer satisfaction ratings, and regional demand across Brazil.

![ShopNest Dashboard Preview](dashboard_preview.png)

---

## 🏗️ Data Architecture & ETL Pipeline
* **Multi-Fact Star Schema:** Modeled 8 relational datasets (`Orders`, `Order_Items`, `Products`, `Payments`, `Order_Reviews`, `Customers`, `Sellers`, and `Geolocation`) with single-direction `1:*` filtering and hidden foreign keys to eliminate visual filter ambiguity.
* **Power Query (M) Transformations:** Resolved regional `DD-MM-YYYY` date parsing via Locale conversions, extracted chronological `Month Name` attributes, and engineered a conditional `Delivery Status` column (`On-Time`, `Delayed`, `In Transit / Cancelled`).

---

## 🧮 Key DAX Measures Engineered
```dax
// Core Revenue Aggregation
Total Revenue = SUM(Order_Items[price])

// Context-Filtered Delayed Orders Count
Delayed Order Count = 
CALCULATE(
    COUNTROWS(Orders),
    FILTER(Orders, Orders[order_delivered_customer_date] > Orders[order_estimated_delivery_date])
)

// Dynamic Delay Rate % (Excluding Undelivered/Cancelled Orders)
Delayed Order % = 
DIVIDE(
    [Delayed Order Count],
    CALCULATE(COUNTROWS(Orders), NOT ISBLANK(Orders[order_delivered_customer_date])),
    0
)

// Cross-Table Category Rating Bridge
Average Rating = 
CALCULATE(
    AVERAGE(Order_Reviews[review_score]),
    CROSSFILTER(Orders[order_id], Order_Items[order_id], BOTH),
    CROSSFILTER(Orders[order_id], Order_Reviews[order_id], BOTH)
)
