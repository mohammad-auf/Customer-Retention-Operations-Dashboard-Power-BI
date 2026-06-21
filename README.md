# 🌼 Marigold Meals Operations Dashboard

> A comprehensive Power BI analytics solution for tracking meal delivery operations, customer retention, route performance, and revenue insights for **Marigold Meals**.

---

## 📌 Project Overview

The **Marigold Meals Operations Dashboard** is a data analytics project built using **Microsoft Power BI** and **Python**. It transforms raw operational data into actionable business intelligence across three core areas:

- 📊 **Business Overview** – Revenue, subscribers, and average ratings
- 🔄 **Customer Retention** – Churn analysis and subscriber trends
- 🚚 **Route Performance** – Delivery efficiency and delay tracking

---

## 📸 Dashboard Screenshots

### 🏠 Page 1 — Overview
> KPIs: Active Subscribers, Revenue, Average Rating, Total Deliveries, Churn by Area, On-Time %, Avg Drop Time

![Overview Dashboard](screenshots/01_Overview.png)

---

### 🔄 Page 2 — Retention
> Churned subscribers by area & tenure, Subscriber status distribution (Active vs Churned)

![Retention Dashboard](screenshots/02_Retention.png)

---

### 🚚 Page 3 — Routes
> Worst routes by delay, On-time performance by route, Deliveries per route

![Routes Dashboard](screenshots/03_Routes.png)

---

## 📁 Repository Structure

```
📦 MarigoldMeals-PowerBI-Dashboard
├── 📄 MarigoldMeals_PowerBI.pbix           # Main Power BI dashboard file
├── 📄 MarigoldMeals_Dashboard.pdf          # Static PDF export of the dashboard
├── 📊 MarigoldMeals_CleanedData_v1.xlsx    # Cleaned dataset – Version 1
├── 📊 MarigoldMeals_CleanedData_v2.xlsx    # Cleaned dataset – Version 2 (updated)
├── 📘 MarigoldMeals_DataDictionary_v1.xlsx # Data dictionary – Version 1
├── 📘 MarigoldMeals_DataDictionary_v2.xlsx # Data dictionary – Version 2 (updated)
├── 📋 Validation_Report.xlsx               # Data quality validation report
├── 📝 Marigold Meals Insights Report.pdf   # Business insights & analysis report
├── 📸 screenshots/                         # Dashboard page screenshots
│   ├── 01_Overview.png
│   ├── 02_Retention.png
│   └── 03_Routes.png
└── 📄 README.md                            # Project documentation (this file)
```

---

## 🗂️ File Descriptions

### 1. 📊 Power BI Dashboard (`MarigoldMeals_PowerBI.pbix`)
The main interactive dashboard file. Open with **Microsoft Power BI Desktop** (free download).

**Dashboard Pages:**
| Page | Description |
|------|-------------|
| **Overview** | High-level KPIs – Active Subscribers, Revenue, Avg Rating, Churn Rate |
| **Retention** | Subscriber growth/loss trends, churn analysis over time |
| **Routes** | Delivery route performance, delay metrics, route efficiency |

---

### 2. 📄 Dashboard PDF (`MarigoldMeals_Dashboard.pdf`)
A static PDF export of the Power BI dashboard for quick viewing without Power BI Desktop.

---

### 3. 📊 Cleaned Datasets

| File | Description |
|------|-------------|
| `MarigoldMeals_CleanedData_v1.xlsx` | First version of cleaned operational data |
| `MarigoldMeals_CleanedData_v2.xlsx` | Updated version with additional cleaning and transformations |

Data cleaning was performed using **Python (pandas)** to:
- Remove duplicates and null values
- Standardize date and category formats
- Validate data consistency

---

### 4. 📘 Data Dictionary

| File | Description |
|------|-------------|
| `MarigoldMeals_DataDictionary_v1.xlsx` | Column definitions for v1 dataset |
| `MarigoldMeals_DataDictionary_v2.xlsx` | Updated column definitions for v2 dataset |

Each data dictionary includes:
- **Column Name** – Field identifier
- **Data Type** – (Text, Number, Date, etc.)
- **Description** – What the field represents
- **Example Values** – Sample data

---

### 5. ✅ Validation Report (`Validation_Report.xlsx`)
Documents the data quality checks performed on the dataset, including:
- Row counts before and after cleaning
- Null/missing value counts per column
- Data type validation results
- Duplicate detection summary

---

### 6. 📝 Insights Report (`Marigold Meals Insights Report.pdf`)
A business-facing PDF report summarizing:
- Key findings from the dashboard
- Subscriber and revenue trends
- Route performance analysis
- Recommendations for operational improvement

---

## 📈 Key Metrics Tracked

| Metric | Description |
|--------|-------------|
| **Active Subscribers** | Total customers currently subscribed |
| **Revenue** | Total income from meal deliveries |
| **Average Rating** | Customer satisfaction score |
| **Churn Rate** | % of customers who cancelled subscriptions |
| **Route Performance** | Efficiency score per delivery route |
| **Delivery Delays** | Count and % of late deliveries |

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Microsoft Power BI Desktop** | Dashboard creation & visualization |
| **Python (pandas, openpyxl)** | Data cleaning & transformation |
| **Microsoft Excel** | Data dictionary & validation reporting |
| **DAX** | Custom measures & calculated columns in Power BI |

---

## 🚀 How to Use

### Viewing the Dashboard
1. Download and install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
2. Open `MarigoldMeals_PowerBI.pbix`
3. Navigate between the **Overview**, **Retention**, and **Routes** pages
4. Use slicers and filters to explore specific time periods or routes

### Viewing Without Power BI
- Open `MarigoldMeals_Dashboard.pdf` in any PDF viewer

### Exploring the Data
1. Open `MarigoldMeals_CleanedData_v2.xlsx` in Excel (latest version)
2. Refer to `MarigoldMeals_DataDictionary_v2.xlsx` for column definitions

---

## 📋 Data Pipeline

```
Raw Data
   │
   ▼
Python (Data Cleaning & Validation)
   │
   ├──► MarigoldMeals_CleanedData_v1.xlsx
   ├──► MarigoldMeals_CleanedData_v2.xlsx
   └──► Validation_Report.xlsx
   │
   ▼
Power BI Desktop
   │
   ├──► Interactive Dashboard (.pbix)
   ├──► Dashboard Export (.pdf)
   └──► Insights Report (.pdf)
```

---

## 📌 Version History

| Version | File | Notes |
|---------|------|-------|
| v1 | `MarigoldMeals_CleanedData_v1.xlsx` + `DataDictionary_v1.xlsx` | Initial cleaned dataset |
| v2 | `MarigoldMeals_CleanedData_v2.xlsx` + `DataDictionary_v2.xlsx` | Updated with additional transformations |

---

## 👤 Author

**Mohammad Auf**
- Project: Marigold Meals Operations Analytics
- Tools: Power BI, Python, Excel

---

## 📄 License

This project is for portfolio/demonstration purposes.

---

*Prepared using Microsoft Power BI and Python.*
