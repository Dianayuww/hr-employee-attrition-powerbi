# 📊 HR Employee Attrition & Retention Analysis (Power BI)

An end-to-end **People & HR Analytics** dashboard built in **Microsoft Power BI** using the IBM HR Analytics dataset (`N = 1,470` employees, `237` attrition cases). This project diagnoses the primary drivers of employee turnover and translates analytical findings into actionable HR retention strategies.

---

## 🖼️ Dashboard Preview

### Page 1: HR Executive Overview
Monitors overall workforce health, departmental turnover rates against the `16.1%` company baseline, demographic risk segments, and compensation disparities.

![HR Executive Overview](assets/dashboard_page1_overview.jpeg)

### Page 2: Root Cause Diagnostics & HR Action Plan
Features an interactive **Decomposition Tree** (attrition mind map), **AI Key Influencers** correlation analysis, and prioritized HR interventions.

![Root Cause & Recommendations](assets/dashboard_page2_insights.jpeg)

---

## 🎯 Business Questions
1. **Workforce Baseline:** What is the overall employee attrition rate, and which departments or job roles exceed the company benchmark?
2. **Workload & Wellbeing:** How strongly do overtime (`OverTime`) and `Work-Life Balance` scores impact employee turnover?
3. **Demographics & Tenure:** Which age groups, tenure brackets, marital statuses, and commute distances show the highest vulnerability to resigning?
4. **Compensation Gap:** Is there a measurable monthly income disparity between retained employees and those who left across departments?

---

## 📐 KPI & Metric Definitions
* **Total Employees:** Total headcount in the dataset (`1,470`).
* **Attrition Count:** Total number of employees with `Attrition = "Yes"` (`237`).
* **Active Employees:** `Total Employees - Attrition Count` (`1,233`).
* **Attrition Rate (%):** `Attrition Count ÷ Total Employees` (`16.1%` company-wide baseline).
* **Average Monthly Income:** Mean monthly salary across active and departed segments (`$6,503` overall).

---

## 🔍 Key Findings & Quantitative Insights

1. **Overtime & Burnout Are the Strongest Churn Multipliers (`3x` Risk):**
   * Employees working overtime (`OverTime = Yes`) resign at a **30.5%** rate—nearly **3x higher** than non-overtime staff (**10.4%**).
   * **AI Key Influencers** confirms that `OverTime = Yes` increases the likelihood of attrition by **2.93x**, while employees with the lowest Work-Life Balance (`Scale 1 = Bad`) record a **31.3%** attrition rate.
2. **High-Risk Roles & Departments (`Sales Representative` at `39.8%`):**
   * **Sales (`20.6%`)** and **Human Resources (`19.0%`)** exceed the `16.1%` company benchmark, whereas **R&D (`13.8%`)** remains below average.
   * **Sales Representatives** experience the highest role-level turnover at **39.8%**, surging to **58.3%** among those reporting low job satisfaction (`Scale 1`). **Laboratory Technicians** follow at **23.9%**.
3. **Early-Tenure & Young Talent Vulnerability:**
   * Nearly **1 in 3** new hires leave within their first year (`0–1 yr` tenure attrition: **34.9%**), dropping steadily to **8.1%** for employees staying `10+ years`.
   * Employees aged **`< 25` years** show a **39.2%** attrition rate (`2.70x` higher likelihood), and **Single** employees resign at **25.5%** (vs. `12.5%` Married and `10.1%` Divorced).
4. **Compensation Gap & Long-Distance Commute Friction:**
   * Departed employees earned substantially less than retained peers across every department—most notably in **HR (`$3.7K` vs `$7.3K`)** and **R&D (`$4.1K` vs `$6.6K`)**.
   * Employees commuting **`> 20 km` (Far)** exhibit a **21.4%** attrition rate compared to **14.1%** for those living near the office (`1–9 km`).

---

## 💡 Actionable HR Recommendations

| Focus Area | Strategic Action Plan | Target Segment |
| :--- | :--- | :--- |
| **1. Burnout & Overtime Control** | Conduct shift/workload audits, enforce monthly overtime caps, and trigger wellness check-ins for teams with recurring overtime. | Overtime Staff (`30.5%`) & WLB Score 1 (`31.3%`) |
| **2. Sales & 1st-Year Retention** | Restructure commission tiers and quota targets for junior sales staff; launch a structured 90-day onboarding & mentorship program. | Sales Reps (`39.8%`), Age `<25` (`39.2%`), Tenure `0–1 yr` (`34.9%`) |
| **3. Pay Equity & Commute Flexibility** | Perform entry-level salary benchmarking to close pay gaps and introduce hybrid work arrangements or commuter subsidies. | Entry-level HR/R&D & Commuters `>20 km` (`21.4%`) |

* **Projected Retention Impact:** Addressing top overtime and sales bottlenecks targets reducing overall attrition from **`16.1%` to `< 12.0%`**.

---

## 🛠️ Data Preparation & Technical Stack
* **Tools:** Microsoft Power BI Desktop (Power Query, DAX, Decomposition Tree, AI Key Influencers).
* **Data Cleaning & Feature Engineering (Power Query):**
  * Removed non-informative constant columns (`EmployeeCount`, `Over18`, `StandardHours`).
  * Engineered custom analytical groupings: **Age Group** (`<25`, `25–34`, `35–44`, `>44`), **Tenure Brackets** (`0–1 yr`, `2–5 yrs`, `6–10 yrs`, `10+ yrs`), and **Distance Group** (`Near 1–9 km`, `Medium 10–19 km`, `Far 20+ km`).
  * Implemented dynamic DAX conditional formatting (`#D97706` Burnt Orange for segments above the `16.1%` baseline vs. muted gray/green for below-baseline segments).

---

## ⚠️ Limitations & Scope
* **Training / Synthetic Dataset:** Sourced from Kaggle (*IBM HR Analytics Employee Attrition & Performance*). Patterns represent this sample dataset only and should not be generalized as universal industry benchmarks.
* **Correlation vs. Causality:** Visuals such as *AI Key Influencers* identify statistical associations with attrition rather than direct causal proof.
* **Small Segment Sizes:** Certain matrix intersections (e.g., *Research Director* at satisfaction scales `1` and `4`) contain zero records (`Blank = No data`).

---

## 📂 Repository Structure
```text
hr-employee-attrition-powerbi/
├── README.md
├── data/
│   └── WA_Fn-UseC_-HR-Employee-Attrition.csv
├── dashboard/
│   ├── Attrition_Employee_Analysis.pbix
│   └── Attrition_Employee_Analysis.pdf
└── assets/
    ├── dashboard_page1_overview.jpeg
    └── dashboard_page2_insights.jpeg
