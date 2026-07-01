# 🏦 Banking Customer Credit Risk Analytics Dashboard

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Vijay%20Shah-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/vijayshah007)
[![GitHub](https://img.shields.io/badge/GitHub-ShahVjay-181717?style=flat&logo=github&logoColor=white)](https://github.com/ShahVjay)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-0078D4)
![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Transformation-217346)
![Data Modeling](https://img.shields.io/badge/Data%20Modeling-Star%20Schema-0F9D58)
![Business Intelligence](https://img.shields.io/badge/Business-Intelligence-1565C0)
![Dashboard](https://img.shields.io/badge/Interactive-Dashboard-FF6F00)
![Data Visualization](https://img.shields.io/badge/Data-Visualization-5E35B1)
![Banking Domain](https://img.shields.io/badge/Domain-Banking-1976D2)
![Dataset](https://img.shields.io/badge/Dataset-Kaggle-20BEFF?logo=kaggle&logoColor=white)


> **An End-to-End Business Intelligence Project built using Power BI to analyze customer demographics, loan decisions, credit scores, and credit risk for banking institutions.**

---

# 📌 Project Overview

Banks handle thousands of loan applications every day. Making informed lending decisions requires analyzing customer demographics, financial status, credit history, and repayment behavior.

This project transforms raw banking data into an interactive **Power BI Dashboard** that enables business users to monitor customer profiles, evaluate loan approvals, identify credit risk, and support data-driven lending decisions.

The solution follows an enterprise-style dashboard design with four dedicated analytical pages:

- 📊 Executive Overview
- 👤 Customer Analytics
- 💰 Loan Analytics
- ⚠️ Credit Risk Analytics

---

# 🎯 Business Objective

The objective of this project is to help bank managers and business analysts answer key business questions such as:

- Who are the bank's customers?
- Which customers are more likely to receive loan approvals?
- What customer characteristics influence loan decisions?
- Which customers have poor credit quality?
- Which customer groups represent higher lending risk?
- How does CIBIL score impact loan decisions?

---
# 🎥 Dashboard Walkthrough

A complete walkthrough of the interactive dashboard is available below.

[▶ Watch Dashboard Demo](Video/Dashboard%20Demo.mp4)

---
# 📊 Dashboard Preview

## 1️⃣ Executive Overview

![Executive Dashboard](Images/executive_dashboard.png)

### Business Questions Answered

- How many customers does the bank currently have?
- What is the overall average CIBIL score?
- How many customers are considered high risk?
- What is the average customer income?
- Which loan decision category dominates the portfolio?
- Which age groups form the largest customer base?
- How are customers distributed across different credit bands?

### Key KPIs

- Total Customers
- Average CIBIL Score
- High Risk Customers
- Average Monthly Income
- Average Active Tradelines

### Visualizations

- Loan Decision Distribution
- Average CIBIL Score by Credit Band
- Loan Decision by Gender
- Customer Distribution by Age Group

---

## 2️⃣ Customer Analytics

![Customer Dashboard](Images/customer_dashboard.png)

### Business Questions Answered

- Which education level has customers with better credit scores?
- Which education group earns the highest income?
- Which customer segment contributes the most customers?
- How are customers distributed by marital status and gender?
- How does customer segmentation vary across demographics?

### Key KPIs

- Average Customer Age
- Average Monthly Income
- Average CIBIL Score
- Male Customer Percentage
- Female Customer Percentage

### Visualizations

- Credit Band Distribution by Education
- Average Monthly Income by Education Level
- Customer Base by Customer Segment
- Customer Distribution by Marital Status and Gender

---

## 3️⃣ Loan Analytics

![Loan Dashboard](Images/loan_dashboard.png)

### Business Questions Answered

- What is the overall loan approval rate?
- How many customers were approved and rejected?
- Which income group receives more approvals?
- How do loan decisions vary by education level?
- Which customer segment has the highest approval rate?

### Key KPIs

- Total Customers
- Approved Customers
- Rejected Customers
- Approval Rate
- Average CIBIL Score

### Visualizations

- Customer Distribution by Loan Decision
- Loan Decision Distribution by Income Band
- Loan Decision Distribution by Education Level
- Loan Decision Distribution by Customer Segment

---

## 4️⃣ Credit Risk Analytics

![Credit Risk Dashboard](Images/risk_dashboard.png)

### Business Questions Answered

- How many customers are classified as high risk?
- Which credit bands contain the highest-risk customers?
- What is the relationship between missed payments and CIBIL score?
- How are customers distributed across different risk levels?
- Which credit bands have healthier customer portfolios?

### Key KPIs

- High Risk Customers
- High Risk Percentage
- Average Missed Payments
- Average Active Tradelines
- Poor Credit Customers

### Visualizations

- Customer Portfolio by Risk Level
- Customer Distribution by CIBIL Score
- Relationship Between Missed Payments and CIBIL Score
- Risk Level Distribution Across Credit Bands

---

# 🧹 Data Preparation

The raw datasets were cleaned and transformed using **Power Query**.

### Data Cleaning

- Removed invalid values (`-99999`)
- Corrected inconsistent data types
- Removed duplicates
- Renamed columns for readability
- Created derived columns
- Handled missing values

### Feature Engineering

Created additional business fields including:

- Age Group
- Income Band
- Credit Band
- Customer Segment
- Risk Level

---

# 📐 Data Model

The project follows a **Star Schema**.

### Dimension Table

**Credit_Bureau**

Contains customer demographic information:

- Customer ID
- Gender
- Age
- Education
- Marital Status
- Monthly Income
- CIBIL Score
- Loan Decision
- Customer Segment
- Income Band
- Credit Band

### Fact Table

**Bank_Internal**

Contains customer credit behaviour:

- Total Tradelines
- Active Tradelines
- Closed Tradelines
- Missed Payments
- Risk Level
- Loan Account Details

---

# 📈 DAX Measures

More than **20 business measures** were created including:

- Total Customers
- Approved Customers
- Rejected Customers
- Approval Rate
- Average CIBIL Score
- Average Income
- Average Customer Age
- High Risk Customers
- High Risk %
- Poor Credit Customers
- Average Missed Payments
- Average Active Tradelines
- Male %
- Female %

---

# 🎛 Interactive Features

The dashboard includes interactive filtering using slicers.

### Available Filters

- Gender
- Age Group
- Income Band
- Credit Band
- Customer Segment
- Loan Decision
- Risk Level
- Education

Users can dynamically explore customer behaviour across all dashboard pages.

---

# 📊 KPIs Delivered

- Total Customers
- Average Customer Age
- Average Monthly Income
- Average CIBIL Score
- Approval Rate
- Approved Customers
- Rejected Customers
- High Risk Customers
- High Risk Percentage
- Poor Credit Customers
- Average Active Tradelines
- Average Missed Payments

---

# 🛠 Tools & Technologies

- Power BI Desktop
- Power Query
- DAX
- Data Modeling
- Star Schema
- Data Visualization
- Microsoft Excel
- Git
- GitHub

---

# 📈 Business Insights

Some insights obtained from the dashboard include:

- Loan Decision **P2** represents the majority of customer outcomes.
- Customers with **Excellent Credit Bands** consistently maintain the highest average CIBIL scores.
- **Young Professionals** and **Working Professionals** form the largest customer segments.
- Higher missed payments are associated with lower credit quality and increased lending risk.
- Most customers belong to the **Fair Credit Band**, indicating opportunities for credit improvement initiatives.
- High-risk customers represent a relatively small portion of the overall customer base but require focused monitoring.

---

# 🚀 Skills Demonstrated

This project demonstrates practical skills in:

- Data Cleaning
- Data Transformation
- Power Query
- Data Modeling
- Star Schema Design
- DAX Calculations
- KPI Development
- Interactive Dashboard Design
- Business Intelligence
- Data Storytelling
- Credit Risk Analytics
- Banking Domain Analysis

---

# 📂 Repository Structure

```
Banking-Customer-Credit-Risk-Analytics-Dashboard
│
├── Dashboard
│   └── Banking Customer Credit Risk Analytics Dashboard.pbix
│
├── Dataset
│   ├── customer_dataset.csv
│   ├── cibil_dataset.csv
│   └── loan_dataset.csv
│
├── Images
│   ├── executive_dashboard.png
│   ├── customer_dashboard.png
│   ├── loan_dashboard.png
│   └── risk_dashboard.png
│
├── Video
│   └── Dashboard Demo.mp4
│
├── README.md
└── LICENSE
```


---
## 📂 Dataset

This project uses a publicly available dataset from **Kaggle**.

**Dataset Source:** [Leading Indian Bank & CIBIL Real-World Dataset — Kaggle](https://www.kaggle.com/datasets/saurabhbadole/leading-indian-bank-and-cibil-real-world-dataset)

The dataset is used only for educational and portfolio purposes.

All rights belong to the original dataset creator.

---

# 👨‍💻 Author

### Vijay Shah
Aspiring Data Analyst

[LinkedIn](https://linkedin.com/in/vijayshah007)    
[GitHub](https://github.com/ShahVjay)

---

## ⭐ If you found this project useful, consider giving it a Star.