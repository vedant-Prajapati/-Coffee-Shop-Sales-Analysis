# ☕ Coffee Shop Sales Analysis

> End-to-End Data Analytics & Business Intelligence Project completed during my Data Science Internship at Deets Digital.

## 📌 Project Overview

The **Coffee Shop Sales Analysis** project focuses on transforming raw transactional sales data into actionable business insights through Data Analytics, SQL, Python, Statistics, and Power BI.

The objective of this project is to analyze coffee shop sales performance, identify customer purchasing patterns, monitor revenue trends, and build interactive dashboards for data-driven decision-making.

---

## 🎯 Project Objectives

- Analyze sales transactions and business performance
- Identify top-selling products and categories
- Discover peak sales hours and customer behavior patterns
- Evaluate branch/store performance
- Create interactive Power BI dashboards
- Generate actionable insights for business growth

---

## 🏢 Internship Details

| Details | Information |
|----------|------------|
| Company | Deets Digital |
| Role | Data Science Intern |
| Duration | Jan 2026 – Mar 2026 |
| Domain | Data Analytics & Business Intelligence |
| University | Gujarat Technological University |
| Branch | Information Technology |

---

## 🛠️ Technology Stack

### Data Processing
- Microsoft Excel
- MySQL

### Programming
- Python
- Pandas
- NumPy

### Data Visualization
- Power BI
- Matplotlib

### Analytics
- Descriptive Statistics
- KPI Analysis
- Exploratory Data Analysis (EDA)

---

## 📂 Project Workflow

```text
Raw Dataset
      │
      ▼
Data Cleaning (Excel)
      │
      ▼
Data Storage (MySQL)
      │
      ▼
SQL Analysis & KPI Calculation
      │
      ▼
Python EDA & Visualization
      │
      ▼
Power BI Dashboard
      │
      ▼
Business Insights & Reports
```

---

## 📊 Key KPIs Analyzed

### Sales Metrics
- Total Sales
- Monthly Sales Growth
- Daily Sales Analysis
- Average Daily Sales

### Order Metrics
- Total Orders
- Monthly Order Growth

### Product Metrics
- Top Selling Products
- Product Category Performance
- Quantity Sold Analysis

### Store Metrics
- Sales by Store Location
- Branch Performance Comparison

### Time-Based Analysis
- Sales by Hour
- Sales by Weekday/Weekend
- Peak Business Hours
- Daily Revenue Trends

---

## 🗄️ SQL Analysis

Implemented multiple SQL queries for:

- Data Cleaning
- Data Transformation
- KPI Calculations
- Month-over-Month Growth Analysis
- Product Performance Analysis
- Sales Trend Analysis
- Store Performance Analysis
- Time-Series Analysis
- Window Functions (LAG)
- Aggregations and Reporting

### Example KPI Query

```sql
SELECT
MONTH(transaction_date) AS month,
ROUND(SUM(unit_price * transaction_qty)) AS total_sales
FROM coffee_shop_sales
GROUP BY MONTH(transaction_date)
ORDER BY MONTH(transaction_date);
```

---

## 🐍 Python Analysis

Used Python libraries for:

### Pandas
- Data Cleaning
- Data Manipulation
- Data Aggregation

### NumPy
- Numerical Computations
- Statistical Calculations

### Matplotlib
- Trend Visualization
- Business Charts
- KPI Reporting

---

## 📈 Power BI Dashboard Features

### Executive Dashboard
- Total Sales KPI
- Total Orders KPI
- Total Quantity Sold KPI
- Month-over-Month Growth

### Sales Analytics
- Revenue Trends
- Daily Sales Performance
- Monthly Analysis

### Product Analytics
- Product Category Analysis
- Top Products Dashboard

### Customer Insights
- Purchase Patterns
- Peak Sales Hours

### Store Performance
- Location-wise Revenue Analysis
- Branch Comparison

---

## 🔍 Key Insights Generated

✅ Identified top-performing products

✅ Determined peak sales hours

✅ Analyzed customer purchasing behavior

✅ Compared branch-wise sales performance

✅ Evaluated monthly revenue growth

✅ Improved business reporting and decision-making

---

## 📁 Repository Structure

```text
Coffee-Shop-Sales-Analysis/
│
├── Dataset/
│   └── Coffee Shop Sales.xlsx
│
├── SQL Queries/
│   └── coffee_shop_sales_queries.sql
│
├── Power BI Dashboard/
│   └── Coffee_Shop_Sales.pbix
│
├── Python Analysis/
│   └── sales_analysis.ipynb
│
├── Reports/
│   └── Internship_Report.pdf
│
└── README.md
```

---

## 📚 Skills Demonstrated

### Data Analytics
- Data Cleaning
- Data Transformation
- Exploratory Data Analysis

### SQL
- Joins
- Aggregations
- Window Functions
- KPI Queries

### Business Intelligence
- Dashboard Design
- KPI Monitoring
- Data Storytelling

### Python
- Pandas
- NumPy
- Matplotlib

### Statistics
- Mean
- Median
- Standard Deviation
- Trend Analysis
- Correlation Analysis

---

## 🚀 Future Enhancements

- Machine Learning-Based Sales Forecasting
- Customer Segmentation
- Demand Prediction
- Inventory Optimization
- Real-Time Dashboard Integration
- Automated Report Generation

---

## 👨‍💻 Author

**Vedant Prajapati**

Data Analyst | Data Science Enthusiast | Business Intelligence Learner

📧 Email: prajapativedant908@gmail.com 

💼 LinkedIn: www.linkedin.com/in/mr-vedant

⭐ If you found this project interesting, feel free to star the repository.
