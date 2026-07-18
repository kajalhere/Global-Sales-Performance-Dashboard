# Global Sales Performance Dashboard

This project is an interactive Power BI dashboard built using the Global Superstore dataset. It helps analyze sales performance, product profitability, customer behavior, and regional performance through interactive visualizations.

The dashboard is designed to help business users monitor key performance indicators (KPIs), identify trends, and make data-driven decisions.

---

# Dashboard Preview

## Executive Overview

![Executive Overview](images/Dashboard-Overview.png)

## Product Performance Analysis

![Product Performance Analysis](images/Product-Performance.png)

## Customer & Regional Analysis

![Customer & Regional Analysis](images/Customer-Regional-Analysis.png)

---

# Business Objectives

This dashboard answers important business questions such as:

- What are the overall Sales, Profit, Orders, and Profit Margin?
- How are sales changing over time?
- Which products generate the highest Sales and Profit?
- Which product sub-categories are the most and least profitable?
- Which customers contribute the highest Sales?
- Which regions perform best in terms of Sales and Profit?
- Is there a relationship between regional Sales and Profit?

---

# Dataset

- **Dataset:** Global Superstore
- **Rows:** 51,291
- **Fact Table:** Orders
- **Dimension Tables:**
  - Date
  - Customer
  - Product
  - Region

---

# Tools & Skills

- Power BI Desktop
- Power Query
- DAX
- Star Schema Data Modeling
- Interactive Dashboard Design
- Data Visualization
- Business Analysis

---

# Dashboard Pages

## 1. Executive Overview

This page provides a high-level summary of business performance.

**KPIs**
- Total Sales
- Total Profit
- Total Orders
- Profit Margin

**Visuals**
- Monthly Sales Trend
- Sales by Market
- Sales by Segment

---

## 2. Product Performance Analysis

This page focuses on product-level performance.

**Visuals**
- Top 10 Products by Sales
- Top 10 Products by Profit
- Profit by Sub-Category

---

## 3. Customer & Regional Analysis

This page analyzes customers and regional performance.

**KPIs**
- Total Customers
- Average Sales per Customer
- Average Profit per Customer

**Visuals**
- Top Customers by Sales
- Profit by Region
- Regional Sales vs Profit

---

# Key Metrics

- Total Sales
- Total Profit
- Total Orders
- Profit Margin
- Total Customers
- Average Sales per Customer
- Average Profit per Customer

---

# Key Business Insights

- Sales and profit vary significantly across product categories.
- Some product sub-categories generate low or negative profit despite generating sales.
- A small number of customers contribute a large share of total sales.
- Regional performance differs in both sales and profitability, helping identify high-performing and underperforming markets.

---

# Repository Structure

```
Global-Sales-Performance-Dashboard/
│
├── Global Sales Performance Dashboard.pbix
├── README.md
├── images/
│   ├── dashboard-overview.png
│   ├── product-performance.png
│   └── customer-regional-analysis.png
└── dataset/
    └── Global_Superstore.csv
```

---

# How to Open the Project

1. Download or clone this repository.
2. Open `Global Sales Performance Dashboard.pbix` using Power BI Desktop.
3. Interact with slicers and visuals to explore the dashboard.
