<p align="center">
  <img src="assets/project_banner.png" alt="Amazon US Marketplace Analytics Dashboard" width="100%">
</p>

---

## 👨‍💻 Author

**Shivansh Yadav**
Data Analyst / Analytics Engineer

🔗 LinkedIn:
[www.linkedin.com/in/the-venom](http://www.linkedin.com/in/the-venom)


---

# 📌 Project Overview

This project analyzes the **Amazon US Marketplace performance from 2014–2017** to determine whether the business is experiencing strong growth or signs of slowdown.

The analysis was conducted as part of a **business strategy evaluation** to help leadership understand:

* Revenue growth trends
* Department performance
* Buyer engagement patterns
* Merchant segment contributions
* Marketplace revenue efficiency

The goal is to provide **data-driven insights to support strategic decisions and marketing budget allocation.**

---

# 📂 Project Structure

```
amazon-us-marketplace-performance-analysis/
│
├── README.md
│
├── data/
│   └── amazon_us_marketplace_raw_data.csv
│
├── powerbi/
│   ├── amazon_us_marketplace_performance_analysis.pbix
│   └── amazon_us_marketplace_performance_analysis.pbit
│
├── dashboards/
│   ├── executive_dashboard.png
│   └── insights_dashboard.png
│
├── data_model/
│   └── powerbi_relationship_model.png
│
├── reports/
│   ├── amazon_us_marketplace_dashboard_report.pdf
│   ├── amazon_us_marketplace_business_insights_report.pdf
│   └── amazon_case_study_statement.pdf
│
└── assets/
    └── project_banner.png
```

---

# 🧩 Data Model

The Power BI model follows a **Star Schema** design.

### Fact Table

```
fact_amazon_sales
```

Contains quantitative metrics:

* Revenue
* Transactions
* Volume
* Avg Selling Price

### Dimension Tables

```
dim_year
dim_department
dim_buyer
dim_merchant
```

These tables provide categorical context for analysis.

---

### Power BI Relationship Model

![Relationship Model](data_model/powerbi_relationship_model.png)

This structure improves:

* Query performance
* Aggregation efficiency
* Model scalability

---

# 📊 Dashboard Pages

## 1️⃣ Executive Performance Overview

This dashboard provides a **high-level view of marketplace performance**.

### Key KPIs

* **Total US Marketplace Revenue**
* **Revenue Growth (YoY)**
* **Total Marketplace Transactions**
* **Average Revenue per Transaction**

### Key Visualizations

* Revenue Growth Trend
* Merchant Segment Contribution
* Revenue by Product Department
* Revenue vs Transactions Analysis
* Department Revenue Share

Dashboard preview:

![Executive Dashboard](dashboards/executive_dashboard.png)

---

## 2️⃣ Strategic Business Insights

The insights page summarizes **analytical findings and business implications**.

It answers key questions such as:

* Is US marketplace growth slowing?
* Which departments drive revenue?
* Which merchant segments contribute most?
* How does buyer engagement impact sales?

Insights preview:

![Insights Dashboard](dashboards/insights_dashboard.png)

---

# 📈 Key KPIs

The analysis uses the following core metrics:

* **Total Revenue**
* **Revenue Growth (YoY)**
* **Total Transactions**
* **Revenue per Transaction**
* **Department Revenue Share**
* **Merchant Segment Revenue Contribution**

---

# 🔍 Key Business Insights

### Revenue Growth Trend

Revenue increased from **$1.03B in 2014 to $1.59B in 2017**, indicating strong expansion in the US marketplace.

Growth slowed temporarily in **2016 (~8%)** before recovering again in **2017 (~18%)**.

---

### Department Revenue Concentration

The **Books department contributes nearly 49% of total marketplace revenue**, making it the dominant revenue driver.

---

### Merchant Segment Dependence

**High-volume merchants generate the largest revenue share**, highlighting reliance on large-scale sellers.

---

### Buyer Engagement Impact

Highly engaged buyers generate more transactions and contribute significantly more revenue than casual buyers.

---

# 📌 Strategic Recommendations

Based on the analysis:

• Expand high-performing departments such as **Books and Digital Games**
• Strengthen partnerships with **high-volume merchants**
• Increase customer engagement strategies to convert **casual buyers into repeat customers**
• Diversify revenue sources across departments

---

# 🛠 Tools & Technologies

* **Power BI**
* **DAX**
* **Excel**
* **Data Modeling**
* **Business Intelligence**

---

# 📄 Reports

This repository also includes detailed documentation:

* 📑 Case Study Problem Statement
* 📊 Power BI Dashboard Export
* 📄 Business Insights Analysis Report

Located in:

```
reports/
```

---

# 🚀 How to Explore the Project

1. Download the **PBIX file** from the `powerbi/` folder
2. Open using **Power BI Desktop**
3. Explore the interactive dashboards and insights

---

⭐ If you found this project useful, consider **starring the repository for reference**.
