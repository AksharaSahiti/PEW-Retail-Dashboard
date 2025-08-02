# PEW-Retail-Dashboard
# 🛍️ PEW Retail Dashboard – Power BI Project

This Power BI project showcases an interactive dashboard for **PEW Retail Inc.**, designed to answer strategic retail business questions through data-driven insights.

---

## 📊 Overview

In this portfolio project, the dashboard enables stakeholders at PEW Retail Inc. to analyze key metrics across global operations:

- Tax payments across regions  
- Number of orders by product category  
- Top 5 customers by order volume  
- Regional volume of orders across categories and products  

---

## 🧠 Data Modeling

A star‑schema model was built using Power BI, pulling data from Excel sources:

- **Fact Table**: Transaction level data like order details, tax, discounts, due dates, and customer/product keys  
- **Dimension Tables**: Descriptive metadata for customers, products, subcategories, and regions  

This structure allows for efficient querying, filtering, and analysis :contentReference[oaicite:1]{index=1}.

---

## 📈 Dashboard /​Insights

Visual components and calculated measures offer actionable insights:

- **Tax by Region**: The U.S. leads with ~$751K paid (32% of revenue); Canada contributes ~$158K; total tax across regions: $2.35M :contentReference[oaicite:2]{index=2}  
- **Orders by Category**: Accessories dominate at ~59.8% of total orders (36,092), far ahead of Clothing (~9,101) and Bikes (~15,205) :contentReference[oaicite:3]{index=3}  
- **Top 5 Customers**: “Eduardo” ranked first with 338 orders, identified via a DAX ranking measure :contentReference[oaicite:4]{index=4}  
- **Regional Order Distribution**: U.S. leads with 21,344 orders, significantly higher than the next region (France — 5,558 orders) :contentReference[oaicite:5]{index=5}  

---

## 🔐 Row‑Level Security (RLS)

Implemented role-based row‑level security so that regional managers only see data relevant to their regions—critical for data privacy and personalized reporting interfaces :contentReference[oaicite:6]{index=6}.

---

## 🛠️ Tools & Technologies

- **Power BI Desktop** – for data modeling, creating visuals, and writing DAX measures  
- **Power Query** – for data extraction, transformation, and loading (ETL)  
- **DAX (Data Analysis Expressions)** – to calculate dynamic KPIs like top customer ranking and region-based tax metrics  
- **Excel / CSV files** – raw datasets for transactional, customer, product, and regional data sources  

---


