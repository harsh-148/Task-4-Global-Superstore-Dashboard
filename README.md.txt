# Global Superstore Dashboard – Power BI

## 📌 Project Overview
This project is part of my **Data Analyst Internship – Task 4**.  
The goal was to design an **interactive Power BI dashboard** for business stakeholders to analyze sales, profit, and discount trends across products, regions, and time.

The dashboard uses **KPIs, time-series analysis, and interactive filters** to provide clear business insights.

---

## 📊 Dataset Information
- **Dataset Name:** Global Superstore Dataset  
- **Source:** [Kaggle – Global Superstore Dataset](https://www.kaggle.com/datasets/fatihilhan/global-superstore-dataset)  
- **Time Frame:** From earliest to latest `Order.Date` in the dataset  
- **Key Columns:**
  - Order.Date, Ship.Date  
  - Category, Sub-Category  
  - Sales, Profit, Quantity, Discount  
  - Country, Region, Segment, Market  

---

## 🛠 Tools & Techniques Used
- **Tools:**
  - Microsoft Power BI Desktop
  - DAX for calculated columns and measures
- **Techniques:**
  - Data Cleaning (removed empty cells)
  - Created a custom Date Table using:
    ```DAX
    Date =
    ADDCOLUMNS(
        CALENDAR(
            MIN('superstore'[Order.Date]),
            MAX('superstore'[Order.Date])
        ),
        "Year", YEAR([Date]),
        "MonthNumber", MONTH([Date]),
        "MonthName", FORMAT([Date], "MMMM"),
        "MonthYear", FORMAT([Date], "MMM yyyy"),
        "Quarter", "Q" & FORMAT([Date], "Q")
    )
    ```
  - KPI Cards for Total Sales, Profit, Quantity, Orders
  - Visuals: Line Charts, Bar Charts, Donut Chart, Map, Tree Map, Scatter Plot
  - Interactive Slicers for Year, Month, Category, Region, Segment, Market

---

## 📈 Dashboard Features
- **KPI Cards:** Show overall Sales, Profit, Quantity, Orders
- **Sales Trend Over Time:** Monthly sales breakdown
- **Profit Trend Over Time:** Monthly profit performance
- **Sales by Category & Sub-Category:** Identify top-performing products
- **Regional Analysis:** Profit and sales distribution across regions
- **Top 10 Products by Sales:** Highest revenue generators
- **Discount vs Profit Analysis:** Impact of discounts on profitability
- **Segment-wise Sales:** Share of Consumer, Corporate, and Home Office segments
- **Map View:** Sales and profit by country

---

## 🔍 Key Insights
- **2013** recorded the highest total sales in the dataset.
- **Technology** category delivers the highest profit margins.
- **Phones** and **Chairs** are top-selling sub-categories.
- Some regions have **negative profit** despite high sales, often due to high discounts.
- **Consumer** segment generates the largest share of total sales.

---

## 📂 Project Files
- `Global_Superstore_Dashboard.pbix` – Power BI dashboard file
- `Global_Superstore_Dashboard_Summary.pptx` – Summary presentation
- `README.md` – Project documentation

---

## 🚀 How to Use
1. Download the `.pbix` file and open it in **Power BI Desktop**.
2. Use slicers to filter data by Year, Month, Category, Region, Segment, and Market.
3. Explore visuals to gain insights on sales, profit, and discounts.

---

## 📜 References
- Dataset: [Kaggle – Global Superstore Dataset](https://www.kaggle.com/datasets/fatihilhan/global-superstore-dataset)
- Tool: Microsoft Power BI Desktop

---

**Author:** Dagar  
**Date:** 10 August 2025
