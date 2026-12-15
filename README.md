
<p align="center">
  <img src="images/SQL Warehouse to Excel Insights.png" alt="data modeling" width = "100%" height="900">
</p>
# Sales & Customer Analytics in Excel

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Tool](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?logo=microsoftexcel&logoColor=white)](#)
[![Analysis](https://img.shields.io/badge/Analysis-PivotTables%20%26%20Charts-blue)](#)
[![Status](https://img.shields.io/badge/Status-Completed-brightgreen)](#)

An **Excel** data analysis project built on modeled sales, customer, and product data (`fact_sales`, customer, and product tables) to target **Data Analyst** roles. It uses PivotTables, KPI summaries, magnitude and ranking breakdowns, and time-series analysis to turn transactional records into actionable business insights.

---

## Key Metrics & Findings

* **Executive KPIs:** Tracked **Total Sales ($29,355,866)**, **Total Orders (60,398)**, **Total Quantity Sold (60,423)**, **Average Selling Price ($486)**, **Total Customers (18,484)**, and **Total Products (288)**.<br>
* **Category Count, Cost & Revenue:** `Components` has the highest product count (**127** items) followed by `Bikes` (**97**), `Clothing` (**35**), and `Accessories` (**29**), while `Bikes` leads with an average cost of **949.4** and **$28,316,272** in revenue (**96.5%** of total sales).<br>
* **Geographic Performance:** The **United States ($9,162,054)** and **Australia ($9,060,172)** generate the largest revenue, followed by the **United Kingdom ($3,391,328)**, **Germany ($2,894,016)**, **France ($2,643,788)**, and **Canada ($1,977,688)**.<br>
* **Top vs. Bottom Performers:** The top 10 products (`Mountain-200` and `Road-150` variants) total **$12,473,287** in sales compared to **$80,829** across the bottom 10 items.<br>
* **Temporal Trend & Data Hygiene:** Annual sales span **12/29/2010** to **1/28/2014**, peaking in **2013 ($16,344,494)** across **52,782** customer records, while flagging minor unmapped/blank rows (such as **19** blank-date entries totaling **$4,992** and small `N/A` slices).

---

## Workbook Walkthrough & Visuals

### 1. Fact Data Inspection (`Sheet2`)
Reviews transactional line items from `fact_sales` (`order_number`, `product_key`, `customer_key`, `order_date`, `shipping_date`, `due_date`, `sales_amount`, `price`, `quantity`) to verify schema structure and field values.


<p align="center">
  <img src="images/sheet2.jpg" alt="data modeling" width = "60%" height="600">
</p>

### 2. Executive KPIs & Category-Country Matrix (`Big Mesures`)
Presents high-level KPI cards alongside a PivotTable and column chart comparing order counts and sales across product categories and countries.



<p align="center">
  <img src="images/big_mea.jpg" alt="data modeling" width = "60%" height="600">
</p>

### 3. Data Exploration & Customer Magnitude + Product Category Count, Cost & Revenue (`Mangnitude Analysis`)
Establishes order date boundaries (**12/29/2010** to **1/28/2014**) and customer birthdate range (**2/10/1916** to **6/25/1986**), and breaks down customer counts by country and gender.


<p align="center">
  <img src="images/data_ex_ma_an.jpg" alt="data modeling" width = "60%" height="600">
</p>




### 4. Country Sales Distribution (`Mangnitude Analysis`)
Ranks `Sum of sales_amount` across countries, highlighting the near-tie at the top between the United States and Australia.



<p align="center">
  <img src="images/count_sale_dis.jpg" alt="data modeling" width = "60%" height="600">
</p>



### 5. Product Ranking Analysis (`Mangnitude Analysis`)
Contrasts the top 10 highest-revenue products (**$12,473,287** combined) against the bottom 10 lowest-revenue products (**$80,829** combined).

<p align="center">
  <img src="images/pro_rn_an.jpg" alt="data modeling" width = "60%" height="600">
</p>


### 6. Change Over Time (`Advanced Analytics`)
Tracks customer counts, `sales_amount`, and `quantity` by year from **2010** to **2014**, highlighting the **2013** surge.


<p align="center">
  <img src="images/ch_ov_t.jpg" alt="data modeling" width = "60%" height="600">
</p>



---

## Reference & Data Lineage

* **Warehouse & Modeling Reference:** Built following data warehousing concepts covered in Data with Baraa's *SQL Data Warehouse from Scratch* walkthrough (`https://youtu.be/9GVqKuTVANE`).

---

## Repository Contents

* `images/` — Exported/source tables used for Excel analysis.<br>
* `excel/` — Completed Excel workbook (`.xlsx`) containing PivotTables, KPIs, and charts.<br>
* `screenshots/` — Visual snapshots of workbook tabs and charts referenced in this `README.md`.
```[cite: 1, 2, 3, 4, 5, 6, 10, 11, 12]
