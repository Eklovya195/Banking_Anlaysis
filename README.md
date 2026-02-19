# 🏦 Banking Analytics Dashboard – Power BI Project

![Banking Dashboard](images/Banking_Dashboard.png)

---

## 📌 Project Overview

This project is an end-to-end **Banking Analytics Dashboard built using Power BI**, designed to analyze loan performance, deposit trends, client segmentation, and financial KPIs.

The project involved:

- Data extraction and preprocessing
- Exploratory Data Analysis (EDA)
- Data modeling
- KPI development using DAX
- Interactive dashboard design

The goal was to convert raw banking data into actionable business insights for strategic decision-making.

---

## 🎯 Business Objective

The dashboard enables stakeholders to:

- Monitor total loan and deposit volumes
- Track client growth across joining years
- Analyze customer demographics (Gender)
- Evaluate checking and savings account distribution
- Measure business lending performance
- Support executive-level financial reporting

---

## 🛠️ Tools & Technologies Used

- **Power BI Desktop**
- **Power Query (ETL & Data Cleaning)**
- **DAX (Data Analysis Expressions)**
- **SQL (Data Extraction & Querying)**
- Excel (Initial Data Review)
- Data Modeling (Star Schema)
- Interactive Visual Design

---

## 🔍 Data Cleaning & Preprocessing

Before building the dashboard, the following data preparation steps were performed:

- Removed duplicate client records
- Handled missing/null values
- Standardized categorical fields (Gender, Account Type)
- Converted date columns to proper datetime format
- Created calculated columns for:
  - Joining Year
  - Account Classification
- Verified data consistency across loan and deposit tables

Power Query was used for transformation and shaping of raw datasets.

---

## 📊 Exploratory Data Analysis (EDA)

EDA was conducted to understand patterns and trends:

- Distribution of loans vs deposits
- Year-wise client onboarding trends
- Gender-based segmentation analysis
- Account type frequency analysis
- Business lending contribution to total loan portfolio
- Outlier detection in financial amounts

These insights guided KPI selection and dashboard structuring.

---

## 📂 Data Modeling

A structured **Star Schema** model was created:

### Fact Table
- Financial Transactions (Loans, Deposits, Lending)

### Dimension Tables
- Client Information
- Gender
- Account Type
- Joining Year

Relationships were established to ensure accurate aggregation and dynamic filtering.

---

## 📊 Key Dashboard Components

### 1️⃣ KPI Summary

- **Total Clients:** 3000
- **Total Loan Amount:** 4.38 Billion
- **Total Deposit:** 3.77 Billion
- **Business Lending:** 2.60 Billion
- Checking Accounts Count
- Savings Accounts Count

These KPIs provide a consolidated financial snapshot.

---

### 2️⃣ Client Segmentation

- Gender Filter (Male / Female)
- Joining Year Filter (2013–2021)
- Fully dynamic cross-filtering visuals

---

### 3️⃣ Navigation Structure

Multi-page structured layout:

- 🏠 Home
- 📉 Loan Analysis
- 💵 Deposit Analysis
- 📑 Summary

Interactive buttons enhance user experience.

---

## 🧮 DAX Measures Used

Examples of analytical measures created:

- Total Loan = SUM(Loan_Amount)
- Total Deposit = SUM(Deposit_Amount)
- Client Count = DISTINCTCOUNT(Client_ID)
- Business Lending Share %
- Year-wise Growth Rate
- Loan-to-Deposit Ratio

These measures enable dynamic financial performance tracking.

---

## 📈 Key Insights Generated

- Loan portfolio slightly exceeds deposit base.
- Business lending contributes a significant share of total loans.
- Client onboarding shows variation across joining years.
- Gender distribution impacts account type distribution.
- Deposit and loan growth trends indicate operational stability.

---

## 💡 Skills Demonstrated

### 📊 Data Analysis
- Exploratory Data Analysis (EDA)
- Financial KPI analysis
- Trend identification
- Ratio analysis

### 🛠 Technical Skills
- Power BI
- Power Query (ETL)
- DAX Calculations
- SQL Querying
- Data Modeling
- Data Cleaning & Transformation
- Dashboard UI/UX Design

### 📈 Business Intelligence Skills
- KPI Framework Design
- Financial Reporting
- Client Segmentation
- Performance Monitoring
- Decision Support Analytics

---

## 🚀 How to Use

1. Open the `.pbix` file in Power BI Desktop.
2. Use slicers (Gender & Joining Year) to filter results.
3. Navigate across dashboard pages.
4. Analyze KPIs dynamically based on user selection.

---

## 📊 Business Impact

This dashboard provides:

- Faster executive-level financial reporting
- Clear loan vs deposit comparison
- Customer segmentation insights
- Data-driven decision support
- Scalable BI reporting framework

---

## 👨‍💻 Author

**Eklovya Sharma**  
B.Tech CSE  
Data Analyst | Power BI | SQL | Python | Excel  

---

## ⭐ Support

If you found this project useful, consider giving this repository a ⭐.
