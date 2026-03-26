# Executive KPI Performance Dashboard 📊

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)

## 📌 Project Overview
This project is an end-to-end Business Intelligence solution designed to provide C-level executives with real-time health and performance analytics. It consolidates data across Sales, Web Analytics, and Customer Support into a single, interactive control tower, enabling quick identification of revenue trends, profit margins, and operational bottlenecks.

**[Link to Live Interactive Dashboard]** *(Add NovyPro or Power BI Service public link here if you have one)* **[Download the PDF Version](./dashboard_screenshot.pdf)**

## 📸 Dashboard Preview
![Executive Dashboard Screenshot](./dashboard_screenshot.png)

## 🎯 Business Problems Addressed
1. **Siloed Data:** Executives previously lacked a unified view combining financial performance (Revenue/Profit) with customer satisfaction (CSAT) and web engagement (Bounce Rate).
2. **Margin Visibility:** Needed immediate visibility into which departments and regions were driving or dragging down the overall 34.7% profit margin.
3. **Target Tracking:** Required a clear visual tracking mechanism for regional sales target achievements.

## 📈 Key Performance Indicators (KPIs)
The dashboard tracks the following high-level metrics:
* **Financials:** Total Revenue ($57.46M), Total Profit ($19.99M), Profit Margin (34.79%), Total Cost ($37.47M).
* **Customer & Web:** Customer Growth (200), Avg Bounce Rate (49.90%), Avg Conversion Rate (5.03%).
* **Operations:** Sales Target Achievement (96.85%), CSAT Score (2.98), Avg Productivity Score (87.16).

## 🛠 Data Architecture & Modeling
The underlying data model follows a **Star Schema** optimized for VertiPaq compression and DAX performance. 

* **Fact Tables:** `Sales`, `WebAnalytics`, `Support`, `Targets`
* **Dimension Tables:** `Customers`, `Date`, `Employees`
* **Measures:** All DAX calculations are organized into a dedicated `_Measures` table for clean model management.

## 💡 Key Insights Generated
*(Note: You can update these based on actual interactions with your data)*
* **Seasonal Revenue Dip:** There is a notable drop in Revenue and Profit Margin during April, requiring further investigation into supply chain or marketing spend during Q2.
* **Regional Discrepancies:** While overall target achievement is strong (96.85%), the regional breakdown highlights specific areas underperforming against their distinct quotas.
* **Departmental Consistency:** Profit margins are remarkably consistent across departments (Apparel, Electronics, Food, Home, Services), all hovering around the 34.5% - 34.9% mark.

## 📂 Repository Contents
* `Executive_KPI_Dashboard.pbip`: The Power BI Project file (allows for version control of dataset and report metadata).
* `Report` & `Dataset`: Extracted JSON/XML definitions of the Power BI model.
* `dashboard_screenshot.png`: High-res preview image.

