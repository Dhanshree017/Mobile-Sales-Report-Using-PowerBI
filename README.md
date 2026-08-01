# Mobile Sales Report — Power BI Dashboard

## 📌 Project Overview
This repository contains a comprehensive, multi-page interactive **Mobile Sales Report** created in **Power BI Desktop**. The report provides high-level executive insights, granular daily trend analysis, and YoY (Year-over-Year) growth metrics across top Indian cities and mobile phone brands.

Data transformation, schema structuring, and quality checks were completed using the **Power Query ETL engine**, confirming zero missing values or inconsistent data types across the dataset. Additionally, a dedicated **Custom Calendar Table** was built using DAX to support advanced time-intelligence capabilities (MTD and SPLY calculations).

---

## 📸 Page-by-Page Dashboard Breakdowns

### 1. Executive Dashboard Page (`Dashboard.png`)
*The primary overview tab designed for leadership to monitor business health, product performance, geographic reach, and payment preferences at a glance.*

![Executive Dashboard Overview](Mobile_Sales/Dashboard.png)

#### Detailed Visual Analysis:
* **KPI Header Cards:**
  * **Total Sales (₹769M):** Aggregates overall gross revenue generated across all recorded transactions.
  * **Total Quantity (19K):** Highlights total mobile units sold.
  * **Total Transactions (4K):** Tracks total unique purchase orders processed.
  * **Average Price (₹40.11K):** Represents average order value per unit sold across all price bands.
* **Geographic Distribution (Interactive Map Visual):**
  * Plots physical sales presence across primary Indian metro and Tier-1/Tier-2 hubs (including Delhi, Mumbai, Bangalore, Hyderabad, Kolkata, Lucknow, Jodhpur, Ranchi, etc.).
  * Allows users to click specific cities to filter all corresponding visual metrics across the board.
* **Total Quantity by Month (Line Chart):**
  * Displays monthly sales volume trajectories to identify seasonality. 
  * Volume peaks notably in **March (1,696 units)**, **July (1,700 units)**, and **December (1,609 units)**, providing inventory planning insights.
* **Total Sales by Mobile Model (Bar Chart):**
  * Ranks top-grossing smartphone models. High-end devices like the **iPhone SE (₹60M)**, **OnePlus series (₹58M)**, and **Galaxy series (₹56M)** lead total revenue generation.
* **Brand Breakdown Summary Table:**
  * Detailed tabular view listing gross revenue, total transaction counts, and unit volume per brand (**Apple**: ₹16.16 Cr / 783 transactions, **OnePlus**: ₹15.37 Cr / 768 transactions, **Samsung**: ₹16.00 Cr / 775 transactions, **Vivo**: ₹15.00 Cr / 766 transactions).
* **Customer Ratings (Funnel / Bar Breakdown):**
  * Categorizes customer sentiment scores into **Good**, **Average**, and **Poor** ratings (with ~1K ratings in Good and a 28% baseline across categories) to monitor post-purchase customer satisfaction.
* **Sales by Day Name (Area Chart):**
  * Tracks daily sales performance through the week. **Mondays (₹26.4M)** and **Fridays (₹26.4M)** generate peak sales revenue, with minor dips occurring toward midweek.
* **Total Transactions by Payment Method (Donut Chart):**
  * Analyzes customer checkout preferences. Shows a highly balanced channel split across **Credit Card (26.36%)**, **Cash (24.72%)**, **Debit Card (24.69%)**, and **UPI (24.22%)**.

---

### 2. Month-to-Date (MTD) Report Page (`MTD.png`)
*A specialized drill-down page dedicated to evaluating month-to-date sales momentum, tracking mid-month target pacing across specific brands, years, and models.*

![Month-to-Date Report](Mobile_Sales/MTD.png)

#### Detailed Visual Analysis:
* **Dynamic Filtered KPIs:**
  * Dynamically re-calculates KPI summaries based on multi-slicer selections (e.g., filtered to *Galaxy A51*, *2024*, and *Cash* shows **₹3M Total Sales**, **75 Units Sold**, and **14 Transactions** at an average unit cost of **₹35.93K**).
* **MTD Sales Trajectory (Step / Line Chart):**
  * Tracks day-over-day sales velocity across selected years, quarters, and months.
  * Captures daily spikes and performance lulls (e.g., sharp sales spikes in March 2024 and May 2024), helping business managers pinpoint exact days where sales conversion accelerated.
* **Interactive Slicer Panel:**
  * Top dropdown filters allow instant slicing by **Mobile Model**, **Year & Brand**, and **Payment Method**.
  * Left navigation panel supports rapid month switching (January through October).

---

### 3. Same Period Last Year (SPLY) Analysis Page (`Same Period Last Year.png`)
*An essential time-intelligence screen that benchmarks ongoing sales metrics directly against corresponding historical performance periods from prior years.*

![Same Period Last Year Analysis](Mobile_Sales/Same%20Period%20Last%20Year.png)

#### Detailed Visual Analysis:
* **Historical YoY Table Matrix:**
  * Compares quarterly current sales (`Total_Sales`) against historical benchmarks (`Same Period Last Year`).
  * Shows cumulative historical growth comparisons (e.g., comparing 2022 Qtr 4 sales of **₹6,45,00,226** against 2021 Qtr 4 baseline of **₹5,88,15,520**).
* **Total Sales & SPLY by Year (Clustered Column Chart):**
  * Provides a macro view comparing full-year sales totals against the previous year across **2021, 2022, 2023, and 2024**.
* **Total Sales & SPLY by Month (Clustered Column Chart):**
  * Displays month-by-month side-by-side bar comparisons (e.g., comparing January Current Sales vs. January Last Year Sales) to highlight consistent year-over-year gains.
* **Total Sales & SPLY by Quarter (Clustered Bar Visual):**
  * Aggregates YoY growth across **Qtr 1, Qtr 2, Qtr 3, and Qtr 4**, highlighting overall quarterly consistency across fiscal periods.

---

## 🛠️ Data Modeling, Custom Calendar & DAX Formulas

### 1. Custom Calendar Table Creation (DAX)
To perform accurate time-intelligence analysis (such as `TOTALMTD` and `SAMEPERIODLASTYEAR`), a dedicated contiguous **Calendar Table** was created in Power BI and linked via a 1-to-many relationship to the fact table:

```dax
Calendar = 
ADDCOLUMNS (
    CALENDAR(DATE(2021, 1, 1), DATE(2024, 12, 31)),
    "Year", YEAR([Date]),
    "Month Number", MONTH([Date]),
    "Month Name", FORMAT([Date], "MMM"),
    "Quarter", "Qtr " & FORMAT([Date], "Q"),
    "Year-Quarter", YEAR([Date]) & " Qtr " & FORMAT([Date], "Q"),
    "Day Name", FORMAT([Date], "DDD"),
    "Day of Week", WEEKDAY([Date])
)
