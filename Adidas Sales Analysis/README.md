# 👟 Adidas Sales Analysis (2020-2021)

## 📌 Project Overview
A comprehensive analysis of Adidas sales performance across the United States for the years 2020 and 2021. The goal was to evaluate year-over-year (YoY) growth, identify high-performing regions, and optimize sales strategies based on product categories and sales methods.

## 📂 File Structure
* **`Adidas sales analysis.pbix`**: The interactive Power BI report containing the Main Dashboard and two EDA pages (Retailer & Location Analysis).
* **`Adidas US Sales Datasets.xlsx`**: The raw Excel dataset used for the analysis.
* **`Images/`**: Static images of the dashboard and data story summary.
* **`Resources/`**: Adidas logo, wireframe and EDA notes.

## 🛠️ Tools & Technologies
* **Analysis & Visualization:** Power BI
* **Data Transformation:** Power Query
* **Data Modeling:** Star Schema 

## ⚙️ Data Transformation (Power Query)
Although the dataset was clean, several custom columns were engineered using **Power Query** to enable deeper analysis:
* **Operating Profit:** Calculated as `[Total Sales] * [Operating Margin]`.
* **Total Sales Verification:** Validated as `[Price per Unit] * [Units Sold]`.
* **Location ID:** Created a composite key for geospatial mapping:
    * `Text.Combine({[City], [State]}, " - ")`
* **Retailer Unique ID:** Created a unique identifier to distinguish retailer branches:
    * `Text.Combine({[Retailer], Text.From([Retailer Serial], "en-US"), [City], [State]}, " - ")`

## 📊 Key Findings
* **Explosive Growth:** 2021 saw a massive surge in performance compared to 2020:
    * **Units Sold:** +336% (2.02M units)
    * **Total Sales:** +295% ($95.93M)
    * **Operating Profit:** +323% ($38.21M)
* **Regional Dominance:** The **West Region** led all markets with **$36.4M** in sales, driven significantly by "West Gear" retailers.
* **Product Trends:** **Men's Street Footwear** was the highest-grossing product ($28M), followed closely by Women's Apparel.
* **Sales Method:** **Online Sales** proved most effective, accounting for **50.7%** of all transactions.

## 💡 Recommendations
* **Targeted Marketing:** Increase ad spend and promotions during historically slower quarters (**Q2 and Q4**) to flatten seasonality curves.

---
*Created by Moses Noah - [\[Link to Portfolio\]](https://www.linkedin.com/in/moses-noah-020432234/?originalSubdomain=ng)*