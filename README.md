# 🏦 Consumer Lending & Credit Risk Analytics (MySQL & Power BI)

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Power Query](https://img.shields.io/badge/Power_Query-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)

---

## 📂 Repository Structure

    Consumer-Lending-and-Credit-Risk-analytics/
    ├── Bank_Loan_Report_Dashboard.pbix      # 3-page interactive Power BI report
    ├── sql/
    │   └── bank_loan_analysis.sql           # MySQL validation & KPI verification queries
    ├── data/
    │   └── financial_loan.csv               # Cleaned loan portfolio dataset (38,576 records)
    ├── images/
    │   ├── summary_dashboard.png            # Page 1: Executive Summary view
    │   ├── overview_dashboard.png           # Page 2: Portfolio Trends & Overview
    │   └── details_dashboard.png            # Page 3: Granular Loan Details table
    └── README.md                            # Complete project documentation

---

## 📌 Executive Summary
This end-to-end Credit Risk & Lending Analytics project evaluates **38,576 bank loan applications** representing **$435.8M in total funded capital** and **$473.1M in total repayments received**. Using **MySQL** for backend KPI validation and **Power BI** for a three-page executive dashboard, the solution enables lending and risk teams to monitor portfolio health, track Month-to-Date (MTD) and Month-over-Month (MoM) growth, isolate default exposure (Good vs. Bad Loans), and drill down into individual borrower profiles.

---

## 🎯 Business Problem & Objectives
Financial institutions must balance aggressive loan growth against credit default risk. Without a unified view of repayment behavior, interest rates, and borrower Debt-to-Income (DTI) ratios, risk teams struggle to identify where capital is leaking.

### Key Business Questions Solved
1. **Portfolio Health & Risk Exposure:** What proportion of issued loans are performing (**Good Loans**) versus defaulting (**Bad Loans / Charged Off**), and what is the net dollar impact?
2. **Growth & Momentum:** How are loan applications, funded volume, and repayments trending **MTD** and **MoM** across the year?
3. **Borrower Segmentation:** Which loan terms, employment tenures, home ownership statuses, states, and loan purposes drive the highest repayment volume?
4. **Operational Drill-Down:** How can analysts audit individual loan records by Grade, Sub-Grade, Interest Rate, and Installment?

---

## 🛠️ End-to-End Technical Contributions

### 1. SQL Data Validation & KPI Verification (MySQL)
- Loaded and queried **38,576 loan records** in MySQL to validate total applications, funded amounts, repayments, average interest rates, and DTI ratios before building Power BI visuals—ensuring 100% reconciliation between backend data and frontend reporting.
- Segmented loan statuses (`Fully Paid`, `Current`, `Charged Off`) in SQL to benchmark Good Loan vs. Bad Loan exposure.

### 2. Data Preparation & Modeling (Power Query)
- Cleaned raw lending records, standardized issue dates, formatted percentage fields (`Interest Rate`, `DTI`), and created a dedicated **Calendar Date Table** to enable accurate Time Intelligence (`MTD`, `PMTD`, `MoM`).

### 3. Time Intelligence & Credit Risk Engineering (DAX)
Engineered explicit DAX measures for core lending KPIs, Good/Bad loan classification, and dynamic MoM growth tracking:

    Total Loan Applications = COUNT(financial_loan[id])
    MTD Loan Applications = TOTALMTD([Total Loan Applications], 'Date Table'[Date])
    MoM Loan Applications = DIVIDE([MTD Loan Applications] - [PMTD Loan Applications], [PMTD Loan Applications], 0)

    Good Loan % =
    DIVIDE(
        CALCULATE([Total Loan Applications], financial_loan[loan_status] IN {"Fully Paid", "Current"}),
        [Total Loan Applications],
        0
    )

    Bad Loan % =
    DIVIDE(
        CALCULATE([Total Loan Applications], financial_loan[loan_status] = "Charged Off"),
        [Total Loan Applications],
        0
    )

### 4. Three-Page Dashboard Architecture & UX
- **Page 1 — Summary:** Executive KPI ribbon (Total, MTD, MoM), Good vs. Bad Loan donut breakdowns, and a comprehensive Loan Status grid.
- **Page 2 — Overview:** Dynamic `Select Measure` switcher paired with monthly trend area chart, US state choropleth map, term donut chart, employment length & purpose bar charts, and home ownership treemap.
- **Page 3 — Details:** Interactive, filterable loan-level audit table displaying `ID`, `Purpose`, `Home Ownership`, `Grade`, `Sub Grade`, `Issue Date`, `Funded Amount`, `Int Rate`, `Installment`, and `Amount Received`.

---

## 📈 Portfolio Performance Benchmarks

### Executive KPI Summary

| KPI | Overall Portfolio | MTD | MoM Growth |
| :--- | :---: | :---: | :---: |
| **Total Loan Applications** | **38.6K** (38,576) | 4.3K | +6.9% |
| **Total Funded Amount** | **$435.8M** ($435,757,075) | $54.0M | +13.0% |
| **Total Amount Received** | **$473.1M** ($473,070,933) | $58.1M | +15.8% |
| **Average Interest Rate** | **12.05%** | 12.36% | +3.47% |
| **Average DTI** | **13.33%** | 13.70% | +2.70% |

### Loan Status & Credit Risk Breakdown

| Loan Status | Applications | Funded Amount | Amount Received | Avg. Interest Rate | Avg. DTI |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Fully Paid** *(Good)* | 32,145 | $351,358,350 | $411,586,256 | 11.64% | 13.17% |
| **Current** *(Good)* | 1,098 | $18,866,500 | $24,199,914 | 15.10% | 14.72% |
| **Charged Off** *(Bad)* | 5,333 | $65,532,225 | $37,284,763 | 13.88% | 14.00% |
| **Grand Total** | **38,576** | **$435,757,075** | **$473,070,933** | **12.05%** | **13.33%** |

---

## 🔍 Deep-Dive Analytical Findings

### 1. Good Loan vs. Bad Loan Exposure
- **Good Loans (86.2%):** Accounted for **33K applications**, **$370.2M funded**, and **$435.8M received**—generating a strong positive return of **+$65.6M** above funded principal.
- **Bad Loans (13.8%):** Accounted for **5K Charged Off applications** with **$65.5M funded** and only **$37.3M recovered**, resulting in **$28.2M in unrecovered principal**. Notably, Charged Off loans carried a higher average interest rate (**13.88%**) and higher DTI (**14.00%**) than Fully Paid loans (**11.64%** interest, **13.17%** DTI).

### 2. Strong Monthly Growth Trajectory
- Total repayments received more than doubled across the year, climbing steadily from **$28M in January** to **$58M in December** (+15.8% MoM in the latest period), signaling accelerating portfolio expansion.

### 3. Borrower & Loan Term Profile
- **Loan Term:** **36-month loans** dominated repayment volume at **$295M (62.3%)**, compared to **$178M (37.7%)** for 60-month loans.
- **Employment Tenure:** Borrowers with **10+ years** of employment led repayment volume by a wide margin (**$126M**), more than 2.5x the next highest cohort (**2 years at $49M**).
- **Home Ownership:** **Mortgage holders ($238M)** and **Renters ($202M)** accounted for the vast majority of total repayments.

### 4. Purpose & Geographic Concentration
- **Debt Consolidation** was the #1 borrowing driver at **$250M ($0.25B)**—more than 3.5x the second-largest category (**Credit Card at $70M**), followed by **Home Improvement ($40M)**.
- Geographically, repayment volume concentrated heavily in **California**, followed by **Texas**, **New York**, and **Florida**.

---

## 💡 Strategic Risk & Business Recommendations

| Focus Area | Actionable Recommendation | Expected Business Impact |
| :--- | :--- | :--- |
| **Underwriting Tightening** | Introduce stricter DTI thresholds (flagging applications above **14.0% DTI**) and enhanced income verification for higher-interest segments (**>13.8%**). | Directly targets the primary risk profile of Charged Off loans, reducing the **13.8%** default rate. |
| **Product Focus** | Prioritize promotional offers for **36-month Debt Consolidation** loans targeting borrowers with **10+ years of employment** and **Mortgage** ownership. | Scales the highest-repayment, lowest-friction borrower segments. |
| **Regional Expansion** | Concentrate digital acquisition and retention campaigns in top-performing states (**CA, TX, NY, FL**) while auditing regional default rates. | Maximizes return on marketing and lending capital. |
| **Early Delinquency Monitoring** | Track the **Current** loan cohort (**15.10% avg. interest, 14.72% avg. DTI**) closely with proactive payment reminders. | Prevents high-DTI active loans from migrating into Charged Off status. |

---

## 🖼️ Dashboard Previews

## 📈 Dashboard Pages

### 1. Summary
<img width="1278" height="717" alt="image" src="https://github.com/user-attachments/assets/bce3645e-8b69-46e9-8b03-98610ea26394" />

### 2. Overview
<img width="1283" height="726" alt="image" src="https://github.com/user-attachments/assets/0020b813-1ad5-4ba2-9194-135c52365d52" />

### 3. Details
<img width="1281" height="717" alt="image" src="https://github.com/user-attachments/assets/1f816acf-79c3-482d-8590-eb97b4957752" />

---

## 🚀 How to Run This Project
1. Download `Bank_Loan_Report_Dashboard.pbix` from this repository.
2. Open the file in **Microsoft Power BI Desktop**.
3. Use the left navigation panel to switch between **Summary**, **Overview**, and **Details**, or filter dynamically by **State**, **Grade**, **Purpose**, and **Good Loan vs. Bad Loan**.

---

## 👤 Author
**Sharini G.**  
Aspiring Data Analyst | SQL • Python • Power BI • Tableau • Excel  
🔗 [GitHub Profile](https://github.com/sharini16173)

## 📬 Contact

## 👤 Author

**Sharini G**

- 💼 LinkedIn: [linkedin.com/in/sharini-g-571546382](https://www.linkedin.com/in/sharini-g-571546382)
- 📧 Email: [g.sharini1601@gmail.com](mailto:g.sharini1601@gmail.com)
- 🐙 GitHub: [github.com/sharini16173](https://github.com/sharini16173)

⭐ If you found this project useful, consider giving it a star!


