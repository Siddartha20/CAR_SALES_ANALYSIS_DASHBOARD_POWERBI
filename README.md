🚗 Car Sales Analysis Dashboard (Power BI)
📌 Project Overview

This project is an end-to-end Car Sales Analysis Dashboard built using Power BI.
The goal of the project is to analyze car sales performance using time-based metrics (YTD, MTD, YoY) and provide actionable insights across body style, color, company, dealer region, and customer data.

The dashboard is designed for business users and management to quickly monitor performance and identify trends.

🎯 Business Objectives

Track Year-To-Date (YTD) and Month-To-Date (MTD) sales

Monitor average selling price trends

Analyze cars sold volume

Compare performance year-over-year (YoY)

Identify top-performing companies, regions, and car types

Enable detailed transaction-level analysis

🛠 Tools & Technologies

Power BI Desktop

Microsoft Excel

DAX (Data Analysis Expressions)
📊 Dashboard Explanation
📄 Page 1: Sales Dashboard (Overview)

KPI cards showing YTD, MTD, YoY trends

Weekly YTD sales trend line

Donut charts for:

Sales by Body Style

Sales by Color

Dealer Region map

Company-wise performance table

Interactive slicers for:

Body Style

Dealer Name

Transmission

Engine

📄 Page 2: Details Page

Transaction-level table

Enables drill-down and validation

Shows each car sale with full details

📌 Key Business Insights

SUVs contribute the highest share of revenue

Pale White and Black are the most preferred colors

Certain companies generate higher revenue with fewer units

Sales show clear weekly and seasonal patterns

Dealer region plays a major role in sales performance


---
 📐 DAX Measures & Explanations (README Section)

 🔹 Base Measures (Foundation)

1️⃣ TOTAL SALES

```DAX
TOTAL SALES =
SUM ( car_data[Price ($)] )
```

**Explanation:**
Calculates total revenue generated from all car sales.
This is the **base measure** used in almost every other calculation.

---

 2️⃣ TOTAL CARS SOLD

```DAX
TOTAL CARS SOLD =
COUNT ( car_data[Car_id] )
```

**Explanation:**
Counts the total number of cars sold.
Each `Car_id` represents one completed sale.

---
 3️⃣ AVG PRICE

```DAX
AVG PRICE =
AVERAGE ( car_data[Price ($)] )
```

**Explanation:**
Calculates the average selling price of cars.
Useful to analyze pricing trends and customer purchasing power.

---

🔹 Time Intelligence – YTD (Year-To-Date)

 4️⃣ YTD TOTAL SALES

```DAX
YTD TOTAL SALES =
TOTALYTD (
    [TOTAL SALES],
    Calendar[Date]
)
```

**Explanation:**
Calculates cumulative sales from the **start of the year up to the selected date**.

---

 5️⃣ YTD CARS SOLD

```DAX
YTD CARS SOLD =
TOTALYTD (
    [TOTAL CARS SOLD],
    Calendar[Date]
)
```

**Explanation:**
Shows how many cars have been sold so far in the current year.

---

 6️⃣ YTD AVG PRICE

```DAX
YTD AVG PRICE =
TOTALYTD (
    [AVG PRICE],
    Calendar[Date]
)
```

**Explanation:**
Tracks how the average selling price behaves across the year.

---

 🔹 Time Intelligence – MTD (Month-To-Date)

 7️⃣ MTD TOTAL SALES

```DAX
MTD TOTAL SALES =
TOTALMTD (
    [TOTAL SALES],
    Calendar[Date]
)
```

**Explanation:**
Calculates total sales for the current month only.

---

 8️⃣ MTD CARS SOLD

```DAX
MTD CARS SOLD =
TOTALMTD (
    [TOTAL CARS SOLD],
    Calendar[Date]
)
```

**Explanation:**
Counts how many cars were sold in the current month.

---

9️⃣ MTD AVG PRICE

```DAX
MTD AVG PRICE =
TOTALMTD (
    [AVG PRICE],
    Calendar[Date]
)
```

**Explanation:**
Shows the average price of cars sold in the current month.

---
🔹 Previous Year (PYTD)

 🔟 PYTD TOTAL SALES

```DAX
PYTD TOTAL SALES =
CALCULATE (
    [TOTAL SALES],
    SAMEPERIODLASTYEAR ( Calendar[Date] )
)
```

**Explanation:**
Calculates total sales for the **same period in the previous year**.

---

1️⃣1️⃣ PYTD CARS SOLD

```DAX
PYTD CARS SOLD =
CALCULATE (
    [TOTAL CARS SOLD],
    SAMEPERIODLASTYEAR ( Calendar[Date] )
)
```

**Explanation:**
Used to compare current year performance with last year.

---

 1️⃣2️⃣ PYTD AVG PRICE

```DAX
PYTD AVG PRICE =
CALCULATE (
    [AVG PRICE],
    SAMEPERIODLASTYEAR ( Calendar[Date] )
)
```

**Explanation:**
Tracks average price for the same time period last year.

---

 🔹 YoY (Year-over-Year) Growth Measures

1️⃣3️⃣ YOY SALES GROWTH

```DAX
YOY SALES GROWTH =
DIVIDE (
    [YTD TOTAL SALES] - [PYTD TOTAL SALES],
    [PYTD TOTAL SALES]
)
```

**Explanation:**
Shows percentage growth or decline in sales compared to last year.

---

 1️⃣4️⃣ YOY CARS SOLD GROWTH

```DAX
YOY CARS SOLD GROWTH =
DIVIDE (
    [YTD CARS SOLD] - [PYTD CARS SOLD],
    [PYTD CARS SOLD]
)
```

**Explanation:**
Compares number of cars sold this year vs last year.

---

 1️⃣5️⃣ YOY AVG PRICE GROWTH

```DAX
YOY AVG PRICE GROWTH =
DIVIDE (
    [YTD AVG PRICE] - [PYTD AVG PRICE],
    [PYTD AVG PRICE]
)
```

**Explanation:**
Shows whether average car prices are increasing or decreasing YoY.

---

 🔹 KPI & Difference Measures

 1️⃣6️⃣ SALES DIFFERENCE

```DAX
SALES DIFFERENCE =
[YTD TOTAL SALES] - [PYTD TOTAL SALES]
```

**Explanation:**
Shows absolute difference between current year and last year sales.

---
1️⃣7️⃣ SALES DIFF COLOR

```DAX
SALES DIFF COLOR =
IF (
    [SALES DIFFERENCE] >= 0,
    "Green",
    "Red"
)
```

**Explanation:**
Used for conditional formatting:

* Green → Positive growth
* Red → Negative growth

---

 1️⃣8️⃣ MTD KPI

```DAX
MTD KPI =
IF (
    [MTD TOTAL SALES] >= [PYTD TOTAL SALES],
    1,
    0
)
```

**Explanation:**
Binary KPI logic used for icons or indicators.

---

 1️⃣9️⃣ MTD AVG PRICE KPI

```DAX
MTD AVG PRICE KPI =
IF (
    [MTD AVG PRICE] >= [PYTD AVG PRICE],
    1,
    0
)
```

---

2️⃣0️⃣ MTD CARS SOLD KPI

```DAX
MTD CARS SOLD KPI =
IF (
    [MTD CARS SOLD] >= [PYTD CARS SOLD],
    1,
    0
)
```


 📊 Key Insights from the Car Sales Dashboard

🔹 1. Overall Sales Performance

* **YTD Total Sales** are approximately **$371M**, showing **strong overall revenue generation**
* **YTD Cars Sold** is around **13.3K units**, indicating healthy sales volume
* **YTD Average Price** is around **$28K**, which means the company is operating in a **mid-to-premium price range**

📌 *Insight:*
The business is generating high revenue not just through volume but also through relatively higher-priced vehicles.

---

 🔹 2. Growth vs Previous Year (YoY)

* **YTD Total Sales show a positive YoY growth (~23%)**
* **YTD Cars Sold also increased (~19%)**
* **YTD Average Price shows a slight decline (~0.7%)**

📌 *Insight:*
Sales growth is mainly driven by **higher volume**, not by higher pricing.
This could indicate **discounting, competitive pricing, or a shift toward lower-priced models**.

---

 🔹 3. Weekly Sales Trend (Time Analysis)

* Weekly YTD sales show **fluctuations with multiple peaks**
* A major spike appears in the **mid-to-late weeks of the year**
* Toward the end, sales drop slightly

📌 *Insight:*
Sales are **seasonal and promotion-driven**, with strong mid-year performance and softer periods later, possibly due to market saturation or seasonal demand changes.

---

 🔹 4. Body Style Performance

From **YTD Total Sales by Body Style**:

* **SUVs contribute the highest share of total sales**
* Sedans and Hatchbacks follow
* Hardtop and Passenger cars contribute less

📌 *Insight:*
Customer preference is clearly skewed toward **SUVs**, suggesting:

* Higher demand for family and utility vehicles
* Opportunity to focus marketing and inventory on SUV models

---

 🔹 5. Color Preference Analysis

From **YTD Sales by Color**:

* **Pale White dominates sales**
* **Black** is the second most popular
* **Red** has the lowest contribution

📌 *Insight:*
Customers prefer **neutral and classic colors**, which:

* Have better resale value
* Appeal to a wider audience
  Dealers should stock more neutral colors to reduce inventory risk.

---

 🔹 6. Company-wise Performance

From the **Company-wise Sales Trend table**:

* Some companies generate **high revenue with fewer cars sold**
* Others sell more units but contribute relatively less revenue
* Average price varies significantly by company

📌 *Insight:*
There is a **clear segmentation**:

* Premium brands → fewer units, higher revenue per car
* Mass-market brands → higher volume, lower average price

This helps in **pricing strategy and brand positioning analysis**.

---

 🔹 7. Dealer Region Analysis

From the **Dealer Region map**:

* Sales are spread across multiple regions in the US
* Certain regions (large urban clusters) show higher concentration

📌 *Insight:*
Dealer performance is **region-dependent**.
High-performing regions could be:

* Prioritized for new launches
* Used as benchmarks for underperforming regions

---

 🔹 8. Monthly & MTD Performance Signals

* **MTD Sales and Cars Sold KPIs are positive**
* KPI indicators show **green (positive trend)** in most cases

📌 *Insight:*
The current month is performing **better than the same period last year**, indicating **short-term momentum**.

---

🔹 9. Pricing Behavior Insight

* Despite higher sales volume, **average price is slightly down YoY**
* Suggests:

  * Competitive pricing
  * Discounts or offers
  * Shift toward economical models

📌 *Business Recommendation:*
Monitor margins carefully and evaluate whether volume-driven growth is impacting profitability.

---

=🔹 10. Transaction-Level Observations (Details Page)

From the details table:

* Sales span multiple companies, models, and dealers
* Repeat dealers appear frequently
* Wide variation in price range ($14K–$60K+)

📌 *Insight:*
The dataset supports **both premium and budget segments**, enabling:

* Drill-down analysis
* Dealer-level performance review
* Model-wise optimization


