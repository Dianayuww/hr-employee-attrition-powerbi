# HR Employee Attrition & Retention Analysis (Power BI)

A two-page interactive **Power BI** dashboard built on the IBM HR Analytics dataset (`1,470` employees, `237` attrition cases). It shows which employee groups leave most often and which factors are associated with leaving, then turns the findings into HR actions worth testing. Built as a portfolio project to practice Power BI.

---

## Dashboard Preview

### Page 1: HR Executive Overview
Workforce health at a glance: department and segment attrition rates against the `16.1%` company baseline, demographic risk groups, and the income gap between leavers and stayers.

![HR Executive Overview](assets/dashboard_page1_overview.jpeg)

### Page 2: Attrition Drivers and HR Action Plan
An interactive **Decomposition Tree**, a **Key Influencers** analysis, and prioritized HR actions.

![Attrition Drivers and Recommendations](assets/dashboard_page2_insights.jpeg)

---

## Business Questions
1. **Baseline:** What is the overall attrition rate, and which departments and job roles are above it?
2. **Workload and wellbeing:** How are overtime and work-life balance related to turnover?
3. **Demographics and tenure:** Which age groups, tenure brackets, marital statuses, and commute distances show the highest attrition?
4. **Compensation:** Is there a visible income gap between employees who stayed and those who left, by department?

---

## KPI Definitions
- **Total Employees:** headcount in the dataset (`1,470`).
- **Attrition Count:** employees with `Attrition = "Yes"` (`237`).
- **Active Employees:** Total Employees minus Attrition Count (`1,233`).
- **Attrition Rate:** `Attrition Count / Total Employees` (`16.1%` overall). For a segment: `leavers in the segment / employees in the segment`.
- **Average Monthly Income:** mean monthly income across all employees (`$6,503`).

> **Color Coding:** Orange bars (`#D97706`) represent segments above the `16.1%` baseline; gray and green bars (`#1B4332`) are at or below it.

---

## Key Findings

1. **Overtime is the top-ranked factor.**
   - Employees working overtime leave at **30.5%**, about **3x** the rate of those who don't (**10.4%**).
   - **Key Influencers** ranks `"OverTime is Yes"` first (**2.93x** higher likelihood of attrition). Employees with the lowest work-life balance score (`1 = Bad`) show **31.3%** attrition.
2. **Sales roles and two departments sit above the baseline.**
   - **Sales (20.6%)** and **Human Resources (19.0%)** exceed `16.1%`; **Research & Development (13.8%)** is below it.
   - **Sales Representatives** have the highest role-level attrition (**39.8%**), reaching **58.3%** among those with job satisfaction `1`. **Laboratory Technicians** follow at **23.9%**.
3. **New hires and younger employees leave most.**
   - About 1 in 3 employees leave in their first year (**34.9%**), falling to **8.1%** after 10 years.
   - Employees under 25 show **39.2%** attrition (**2.70x**), and single employees **25.5%** (vs. **12.5%** married and **10.1%** divorced).
4. **Leavers earn less, and long commutes show higher attrition.**
   - Average monthly income of leavers is lower in every department: **HR `$3.7K` vs `$7.3K`**, **R&D `$4.1K` vs `$6.6K`**, **Sales `$5.9K` vs `$7.2K`**. Part of this gap likely reflects seniority, since leavers skew young and junior.
   - Employees commuting `20+ km` leave at **21.4%**, vs **14.1%** for those within `1–9 km`.

---

## Suggested HR Actions (Hypotheses to Test)

| Focus Area | Suggested Action | Target Segment |
| :--- | :--- | :--- |
| **Overtime and workload** | Audit workload and shift distribution; test monthly overtime caps and wellness check-ins for teams with recurring overtime | Overtime staff (`30.5%`), work-life balance score 1 (`31.3%`) |
| **Sales and first-year retention** | Review Sales role design and compensation structure *(the dataset has no commission data)*; pilot a structured 90-day onboarding and mentoring program | Sales Representatives (`39.8%`), age under 25 (`39.2%`), tenure `0–1 yr` (`34.9%`) |
| **Pay and commute** | Benchmark entry-level pay; test hybrid work or commuter support | Entry-level HR and R&D staff, commuters over `20 km` (`21.4%`) |

> **Illustrative goal (not modeled):** Reduce attrition from `16.1%` to below `12.0%`. This is a planning example only—the dataset has no cost or intervention data to project the real impact.

---

## Data Preparation and Tools
- **Tools:** Microsoft Power BI Desktop (Power Query, DAX, Decomposition Tree, Key Influencers).
- **Cleaning and feature engineering (Power Query):**
  - Removed constant columns (`EmployeeCount`, `Over18`, `StandardHours`).
  - Created groupings: **Age Group** (`<25`, `25–34`, `35–44`, `>44`), **Tenure** (`0–1 yr`, `2–5 yrs`, `6–10 yrs`, `10+ yrs`), and **Distance Group** (`Near 1–9 km`, `Medium 10–19 km`, `Far 20+ km`).
  - Applied DAX conditional formatting (orange for segments above the `16.1%` baseline, gray or green for those at or below it).

---

## Data Source
- **Source:** [IBM HR Analytics Employee Attrition & Performance (Kaggle)](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)
- **License:** See the dataset page on Kaggle.
- **Note:** This is a training dataset, not data from a real company.

---

## Limitations
- **Practice dataset:** Results describe this sample only and should not be read as industry benchmarks.
- **Correlation, not causation:** Charts and Key Influencers show associations, not proof of cause. Differences such as the income gap may be explained by other factors, for example age and seniority.
- **Single snapshot:** The data has no time dimension, so the tenure chart compares employees at different tenures at one point in time, not a trend.
- **Small segments:** Some groups are small, so their rates can swing widely. Some matrix cells are blank because they contain no records (for example *Research Director* at satisfaction `1` and `4`).
- **Missing context:** No cost-of-attrition, commission, or exit-interview data is available.

---

## How to Use the Dashboard
Open `dashboard/Attrition_Employee_Analysis.pbix` in Power BI Desktop. Use the **Age Group**, **Job Role**, and **Department** slicers to filter, and the **Reset** button to clear them. Use the page buttons to switch between **Overview** and **Key Insight**. On page 2, click the **`(+)`** nodes of the Decomposition Tree to drill into the `237` leavers.

---
## Author
Dian Ayu Fauziah

LinkedIn: linkedin.com/in/dian-fauziah

GitHub: github.com/Dianayuww

Portfolio: college-rust-five.vercel.app

## Repository Structure
```text
hr-employee-attrition-powerbi/
├── README.md
├── data/
│   └── HR-Employee-Attrition.csv
├── dashboard/
│   ├── Attrition_Employee_Analysis.pbix
│   └── Attrition_Employee_Analysis.pdf
└── assets/
    ├── dashboard_page1_overview.jpeg
    └── dashboard_page2_insights.jpeg
Author
Dian Ayu Fauziah

LinkedIn: linkedin.com/in/dian-fauziah

GitHub: github.com/Dianayuww

Portfolio: college-rust-five.vercel.app
