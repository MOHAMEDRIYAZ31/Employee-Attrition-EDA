# 👥 Employee Attrition & Workforce Analytics – EDA

Exploratory Data Analysis of the **IBM HR Analytics** dataset to uncover key drivers behind employee turnover, built with **Python** and prepared for **Power BI**.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-Analytics-150458?logo=pandas&logoColor=white) ![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4C72B0) ![Power BI](https://img.shields.io/badge/Power%20BI-Ready-F2C811?logo=powerbi&logoColor=black)

## 📌 Project Overview

* **Dataset:** [IBM HR Analytics Employee Attrition & Performance](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)
* **Size:** 1,470 employees × 35 columns → cleaned to **31 analytical columns**
* **Data Quality:** 0 missing values, 0 duplicates; dropped 4 non-informative columns (`EmployeeCount`, `Over18`, `StandardHours`, `EmployeeNumber`).
* **Overall Attrition Rate:** **16.1%** (237 left, 1,233 stayed)

---

## 📊 Key Findings & Visualizations

### 1. Attrition Breakdown (Stayed vs. Left)

```mermaid
pie showData
    title Overall Workforce Attrition
    "Stayed (83.9%)" : 1233
    "Left (16.1%)" : 237
```

### 2. Attrition Rate by Key Risk Factors (%)

Employees working **overtime**, aged **18–25**, in their **first 2 years**, or in **Sales Representative** roles leave at roughly **2–3× the company average**.

```mermaid
xychart-beta
    title "Attrition Rate by High-Risk Segment (%)"
    x-axis ["Overall", "No Overtime", "Overtime", "Sales Rep", "Age 18-25", "First 2 Yrs"]
    y-axis "Attrition Rate (%)" 0 --> 45
    bar [16.1, 10.4, 30.5, 39.8, 35.8, 34.9]
```

### 3. Attrition Rate by Department (%)

```mermaid
xychart-beta
    title "Attrition Rate by Department (%)"
    x-axis ["Sales", "Human Resources", "R&D"]
    y-axis "Attrition Rate (%)" 0 --> 25
    bar [20.6, 19.0, 13.8]
```

---

## 📈 Key Results Summary

| Measure | Value |
| --- | --- |
| Overall Attrition Rate | **16.1%** (237 of 1,470) |
| Overtime: Yes vs. No | **30.5%** vs. 10.4% |
| Highest-Risk Department | **Sales** (20.6%) |
| Highest-Risk Job Role | **Sales Representative** (39.8%) |
| Age 18–25 vs. 36–45 | **35.8%** vs. 9.2% |
| First 2 Years Tenure | **34.9%** |
| Median Income: Left vs. Stayed | **3,202** vs. 5,204 |

## 💡 Recommendations

1. **Manage Overtime & Workload:** Monitor and redistribute overtime, especially for junior employees.
2. **Early-Tenure Retention:** Strengthen onboarding, mentoring, and clear career paths during the first 2 years.
3. **Compensation & Incentives:** Extend stock options and retention perks to junior and Sales Rep roles.
4. **Commute Flexibility:** Offer hybrid or remote options for employees with longer commutes.
5. **Pulse Surveys:** Track job satisfaction and work-life balance regularly to flag attrition risks early.

## 🛠️ How to Run

1. Download `WA_Fn-UseC_-HR-Employee-Attrition.csv` from Kaggle and place it in this folder.
2. Install libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Run all cells in `Project2_Employee_Attrition_EDA.ipynb`. It generates `hr_attrition_clean.csv` for Power BI.

## 📂 Repository Files

* `Project2_Employee_Attrition_EDA.ipynb` — Full Python EDA notebook
* `hr_attrition_clean.csv` — Cleaned dataset for Power BI
* `PowerBI_Guide_Project2.md` — Dashboard layout steps and DAX measures

---

## Author

**Mohamed Riyaz** | [GitHub](https://github.com/MOHAMEDRIYAZ31) | [Email](mailto:riyaz312005@gmail.com)
