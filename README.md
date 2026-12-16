# HR Performance & Compensation Analytics

![Excel](https://img.shields.io/badge/Excel-Data%20Cleaning%20%26%20Benchmarking-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-Interactive%20Dashboard-E97627?style=for-the-badge&logo=tableau&logoColor=white)

Workforce data preparation, compensation benchmarking, and performance analysis covering **996 employees** across **6 departments** and **6 regions**.

---

## 🔗 Project Links & Quick Access

* 📊 **Interactive Tableau Dashboard (HR Performance Dashboard):** [https://public.tableau.com/views/HR_Performance_Data_Visualization/HR-PerformanceDashboard?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link](https://public.tableau.com/views/HR_Performance_Data_Visualization/HR-PerformanceDashboard?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)
* 📂 **Cleaned Employee Dataset:** [`data/employee_cleaned_data.xlsx`](./data/employee_cleaned_data.xlsx)
* 📊 **Visualization Preparation Dataset:** [`data/HR_Performance_Data_Visualization.xlsx`](./data/HR_Performance_Data_Visualization.xlsx)
* 📄 **Project Report:** [`reports/HR_Performance_Compensation_Analytics_Report.docx`](./reports/HR_Performance_Compensation_Analytics_Report.docx)

---

## 📌 Executive Summary & Business Questions

Starting from **1,020 initial employee records**, **24 rows** with missing salary values were removed, resulting in a finalized analytical dataset of **996 employees** with an average salary of **$85,155**. Against the department salary reference table, **53.21% (530)** of employees fall within the **Standard** compensation band, **28.31% (282)** are classified as **Overpaid**, and **18.47% (184)** are classified as **Underpaid**. Cross-analysis of performance and compensation highlights **43 employees** with **Excellent** performance who are **Underpaid** and **61 employees** with **Poor** performance who are **Overpaid**.

### Key Business Questions
1. **Compensation Distribution:** How are employees distributed across **Standard**, **Overpaid**, and **Underpaid** categories across the organization, departments, and regions?
2. **Compensation Outliers by Department & Region:** Which departments and regions have the highest counts or rates of underpaid and overpaid employees?
3. **Performance vs. Compensation Alignment:** Where do high-performing (**Excellent**) employees appear in the **Underpaid** group, and where do lower-performing (**Poor**) employees appear in the **Overpaid** group?

> **Note:** Because compensation classifications depend on the provided salary reference table and performance analysis is descriptive, these findings serve as a screening and review guide rather than proof of pay inequity or direct cause-and-effect.

---

## 🛠️ Data Understanding & Cleaning Process

This project starts from two initial sheets—**`Raw_Data`** and **`SALARY`**—and expands into derived sheets created during analysis to document data preparation, summary metrics, and visualization inputs:

* **Source Sheets (`Raw_Data` & `SALARY`):** `Raw_Data` contains the initial employee records prior to cleansing (covering employee profiles, department-region assignments, hire dates, salaries, and performance ratings along with early data quality issues), while `SALARY` serves as the reference lookup table defining minimum and maximum salary bounds per department.
* **Derived Sheets:** Additional sheets created during the workflow (such as preprocessing, cleaned data, aggregation summaries, and audit/formula logs) trace intermediate transformations and provide clean structured outputs for EDA and Tableau.

| Column / Field | Audit Finding | Action / Formula | Purpose |
| :--- | :--- | :--- | :--- |
| Unnamed Index Column | Unlabeled index column not relevant for analysis | Deleted column | Keep dataset clean and focused on analytical attributes |
| Salary | 24 missing values out of 1,020 initial rows (2.35%) | Filtered and removed 24 rows | Ensure all analyzed records have valid salary values (996 final rows) |
| Age | 211 missing values before removing missing salaries | `=MEDIAN(...)`; imputed missing values with median age 30 | Preserve records with a neutral central age value |
| Phone | 1,020 negative phone numbers in raw data | `=ABS(...)` | Convert negative values into positive phone numbers |
| Join_Date | Date formatting needed standardization | Format cells to `DD/MM/YY` | Maintain consistent date formatting across records |
| Employee_ID & Email | No duplicate Employee_IDs; no missing Emails and all contain `@` | No further cleansing required | Confirm unique employee identifiers and basic email structure |
| Department_Region, Min/Max Salary & Status | Combined department-region string and missing compensation status labels | `=LEFT(...)`, `=MID(...)`, `=VLOOKUP(...)`, nested `=IF(...)` | Split Department and Region, look up salary bounds, and classify Underpaid / Standard / Overpaid |

---

## 🔍 Key EDA Findings

### Overall Compensation & Workforce Snapshot (`n = 996`)
* **Compensation Split:** **530 employees (53.21%)** are **Standard**, **282 employees (28.31%)** are **Overpaid**, and **184 employees (18.47%)** are **Underpaid**.
* **Performance Score Breakdown:** **Average** leads with **263 employees**, followed by **Excellent (260)**, **Good (260)**, and **Poor (213)**.
* **Department Headcount:** **DevOps** has the largest headcount (**184**), followed by **Sales (175)**, **Finance (168)**, **HR (167)**, **Admin (161)**, and **Cloud Tech (141)**.
* **Hiring Trend (2020–2024):** Annual hires were **202** in 2020, **186** in 2021, and **179** in 2022, peaking at **216** in 2023 before recording **213** in 2024.

### Compensation Distribution by Department
| Department | Total Employees | Standard | Overpaid | Underpaid |
| :--- | :---: | :---: | :---: | :---: |
| Admin | 161 | 55 (34.16%) | 106 (65.84%) | 0 (0.00%) |
| Cloud Tech | 141 | 78 (55.32%) | 0 (0.00%) | 63 (44.68%) |
| DevOps | 184 | 94 (51.09%) | 0 (0.00%) | 90 (48.91%) |
| Finance | 168 | 108 (64.29%) | 29 (17.26%) | 31 (18.45%) |
| HR | 167 | 82 (49.10%) | 85 (50.90%) | 0 (0.00%) |
| Sales | 175 | 113 (64.57%) | 62 (35.43%) | 0 (0.00%) |

* **Key Department Takeaways:** **DevOps** has the highest underpaid count and rate (**90 employees; 48.91%**), followed by **Cloud Tech (63 employees; 44.68%)**. **Admin** has the highest overpaid count and share (**106 of 161 employees; 65.84%**), followed by **HR (85 of 167 employees; 50.90%)**.

### Compensation Distribution by Region
| Region | Total Employees | Standard | Overpaid | Underpaid |
| :--- | :---: | :---: | :---: | :---: |
| California | 183 | 90 (49.18%) | 57 (31.15%) | 36 (19.67%) |
| Florida | 181 | 103 (56.91%) | 55 (30.39%) | 23 (12.71%) |
| Illinois | 163 | 84 (51.53%) | 47 (28.83%) | 32 (19.63%) |
| Nevada | 166 | 94 (56.63%) | 41 (24.70%) | 31 (18.67%) |
| New York | 158 | 77 (48.73%) | 47 (29.75%) | 34 (21.52%) |
| Texas | 145 | 82 (56.55%) | 35 (24.14%) | 28 (19.31%) |

* **Key Region Takeaways:** **New York** has the lowest share of **Standard** compensation (**77 of 158 employees; 48.73%**), with more than half of its workforce outside the standard salary band. **California** records the largest count of **Overpaid** employees (**57 of 183**), followed closely by **Florida (55 of 181)**.

### Performance Score vs. Compensation Status
| Performance Score | Overpaid | Standard | Underpaid |
| :--- | :---: | :---: | :---: |
| Excellent | 75 | 142 | 43 |
| Good | 81 | 129 | 50 |
| Average | 65 | 148 | 50 |
| Poor | 61 | 111 | 41 |

* **Excellent & Underpaid (43 Employees):** **43 employees** with an **Excellent** rating are classified as **Underpaid** (**23** in DevOps, **10** in Cloud Tech, and **10** in Finance), representing a notable retention risk among top performers.
* **Poor & Overpaid (61 Employees):** **61** of the **282** **Overpaid** employees have a **Poor** performance rating—led by **Admin (22)** and **HR (16)**, while **Finance** has the highest share within its overpaid group at **34.48% (10 of 29)**.

---

## 📊 Tableau Dashboard Screenshots & Architecture

### 1. HR Performance Dashboard (Overview)
![HR Performance Dashboard - Overview](./assets/dashboard_overview.png)

* **Top KPI Cards:** Total Employees (**996**), Average Salary (**$85,155**), Standard Compensation (**53.21%**), and Underpaid Employees (**184**).
* **Core Visuals:** Workforce Performance horizontal bar chart, Employee Recruitment line trend (**2020–2024**), Employees by Department horizontal bar chart, and Compensation Distribution horizontal bar chart, filterable by **Compensation Status**, **Region**, and **Department**.

### 2. Performance Analysis Dashboard (Analysis)
![Performance Analysis Dashboard - Analysis](./assets/dashboard_analysis.png)

* **Top KPI Cards:** Underpaid Employees (**184**), Standard Employees (**530**), Overpaid Employees (**282**), Excellent Performances Underpaid (**43**), and Poor Performances Overpaid (**61**).
* **Core Visuals:** Underpaid Rate by Department, regional map showing Underpaid Rate across states, Performance vs. Compensation Matrix, and Salary Distribution by Performance box plots, filterable by **Performance Score**, **Region**, and **Department**.

---

## 💡 Actionable Operational & Business Recommendations

1. **Prioritize Pay & Retention Reviews for Top Underpaid Talent:** Review compensation bands and market benchmarks for the **43 Excellent performers** in the **Underpaid** group—especially in **DevOps (23)**, **Cloud Tech (10)**, and **Finance (10)**—to protect key technical and analytical talent.
2. **Audit Compensation Structures in High-Overpaid & Non-Standard Segments:** Evaluate job levels, seniority, and responsibilities in **Admin (65.84% overpaid)**, **HR (50.90% overpaid)**, and **California (57 overpaid)**, as well as **New York** where **51.27%** of employees fall outside the **Standard** compensation range.
3. **Align Performance Management with Compensation Governance:** Review the **61 Poor performers** in the **Overpaid** group (notably in **Admin**, **HR**, and **Finance**) alongside role expectations and performance review processes before making compensation adjustments.
4. **Validate Against External Market & Role Level Data:** Before executing salary changes, cross-check the internal reference salary table against job titles, tenure, and external market benchmarks.

---

## 📁 Repository Structure

```text
hr-performance-compensation-analytics/
├── assets/
│   ├── dashboard_overview.png
│   └── dashboard_analysis.png
├── data/
│   ├── employee_cleaned_data.xlsx
│   └── HR_Performance_Data_Visualization.xlsx
├── reports/
│   └── HR_Performance_Compensation_Analytics_Report.docx
├── .gitignore
└── README.md
